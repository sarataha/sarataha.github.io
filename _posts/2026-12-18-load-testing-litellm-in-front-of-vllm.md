---
layout: post
title: "Load testing LiteLLM in front of vLLM"
date: 2026-12-18
description: "A load test of a self-hosted model on one AMD MI300X: vLLM served about 600 requests a second, the LiteLLM gateway in front of it 44."
---

I load tested a small model on one AMD MI300X. vLLM served about 600 requests a second. The LiteLLM gateway in front of it served 44, because one gateway pod runs one Python worker and that worker fills a CPU core first.

## The setup

[underdog](https://github.com/sarataha/underdog) runs on one GPU machine with k3s. vLLM v0.35 serves Qwen3.5-4B with a LoRA adapter that sorts banking support messages into 77 intents. Apps call LiteLLM v1.114. It checks the API key and budget, forwards to vLLM and falls back to Claude if vLLM fails. Postgres stores keys and spend.

The requests are short: about 41 tokens in and 5 out, an intent name.

## The test

I used `vllm bench serve` from a pod inside the cluster, sending all 3,080 test messages at a fixed number of requests in flight, from 1 up to 2,048. A run from my laptop would have measured the SSH tunnel.

Straight to vLLM, throughput kept climbing past 500 in flight. Through the gateway it stopped at 16:

```
== gateway c=16   Request throughput (req/s): 41.58   P95 E2EL (ms):  365.66
== gateway c=32   Request throughput (req/s): 44.72   P95 E2EL (ms):  646.38
== gateway c=64   Request throughput (req/s): 43.77   P95 E2EL (ms): 1123.64
== gateway c=128  Request throughput (req/s): 43.25   P95 E2EL (ms): 1773.99
```

Past 16 in flight, more load only added waiting. The gateway pod sat at one full core on a 20-core machine with no CPU limit, because it runs one process.

## What I got wrong on the way

My load generator needed to reach vLLM directly, and a NetworkPolicy only lets the gateway in. So I gave the bench pod the gateway's label, `app=litellm`. That label is also the gateway Service's selector, so the bench pod joined the gateway's endpoints:

```
$ kubectl -n gateway get endpointslices -l kubernetes.io/service-name=litellm ...
bench
litellm-68c46ff5ff-82nnl
```

Real gateway traffic could have been routed to a pod with nothing listening. I moved the bench pod to its own namespace with a temporary policy for it alone and reran everything.

Then I suspended the gateway's Flux Kustomization to try a few replica counts by hand. The parent Kustomization manages that object and put `suspend` back to false on its next run, so Flux rolled my changes back halfway through a test. Suspending the parent as well held.

And my first vLLM number, 450 a second, was my load generator running out of CPU. Four of them in parallel got about 600.

## The fix

[LiteLLM's production guide](https://docs.litellm.ai/docs/proxy/prod) says to run one worker per pod on Kubernetes and scale with replicas, at 1 CPU and 4 GiB each. I did that, with a HorizontalPodAutoscaler on CPU from 2 to 12 pods.

| Gateway pods | Requests/s | p95 |
|---|---|---|
| 1 | 44 | 0.37 s |
| 4 | ~157 | 1.6 s |
| 8 | ~255 | 1.2 s |

A continuous run through the gateway while the autoscaler added pods. vLLM had 99 requests running and none waiting:

![Grafana during a 30,000 request run through the gateway: about 225 requests a second, 99 running and 0 queued in vLLM](/assets/load-testing-litellm-in-front-of-vllm/grafana-gateway-scaled.png)

Without Redis each pod enforces its own rate limits, and budgets sync through Postgres with a lag of about 20 seconds ([LiteLLM docs](https://docs.litellm.ai/docs/proxy/per_model_budgets)). So I added Redis.

Each pod also opens its own Postgres connection pool. At 4 pods Postgres hit its 512 MiB limit and was OOM-killed mid-test. It now has 2 GiB and room for 200 connections.

The 1-CPU limit per pod cost no throughput in an A/B run, and it keeps the gateway off the core that vLLM's scheduler needs.

## Where vLLM stops

At about 600 requests a second, vLLM's engine process is at 100% of one core, with 850 requests running, 850 waiting, the KV cache 36% full and the GPU mostly idle. The GPU waits on the scheduler. Four API server processes and async scheduling didn't move it. More engines would, but splitting the MI300X into slices isn't possible from inside this cloud VM.
