---
layout: post
title: "BF16 and FP8 for a 27B model"
date: 2026-12-19
description: "Qwen3.8-27B in BF16 and FP8 on vLLM v0.35: on vLLM's defaults FP8 was the slowest, on the recommended setup it was the fastest, with the same accuracy and 21 GiB less memory."
---

I served Qwen3.8-27B on one AMD MI300X with vLLM v0.35, once in BF16 and once from Qwen's own FP8 checkpoint. My first run used vLLM's defaults, and FP8 came out slower than BF16 at every load. Then I read vLLM's recipe for this model and GPU, ran both again with its settings, and the result flipped. FP8 was the fastest at every load, scored the same on my test and used 21 GiB less memory.

## The setup

Same machine as [my load test of LiteLLM in front of vLLM]({% post_url 2026-12-18-load-testing-litellm-in-front-of-vllm %}): one MI300X with 192 GB, k3s, vLLM v0.35 from the ROCm image. I swapped the production model for the 27B one and ran each version twice.

- Defaults: vLLM with no extra settings.
- Recommended: the settings from vLLM's [Qwen3.8-27B recipe](https://github.com/vllm-project/vllm/blob/main/recipes/models/Qwen/Qwen3.8-27B.yaml) for this GPU. On AMD that turns on AMD's own kernels (`VLLM_ROCM_USE_AITER=1`) and their attention backend, plus an FP8 KV cache for the FP8 model. The recipe only lists FP8 here, so BF16 got the same settings without the FP8 KV cache.

Two tests against each:

- Chat-shaped load with `vllm bench serve`: 512 tokens in, 256 out, 1 to 256 users at a time.
- Accuracy on the Banking77 test split, 3,080 messages, with the model given the list of 77 intents and no training.

## Speed

Output tokens per second, all users together:

| Users | BF16, defaults | BF16, recommended | FP8, defaults | FP8, recommended |
|---|---|---|---|---|
| 1 | 63 | 66 | 33 | 83 |
| 4 | 198 | 205 | 117 | 301 |
| 16 | 627 | 650 | 409 | 940 |
| 32 | 1,037 | 1,053 | 711 | 1,437 |
| 64 | 1,464 | 1,475 | 1,130 | 1,946 |
| 128 | 1,776 | 1,830 | 1,539 | 2,264 |
| 256 | 2,004 | 2,078 | 1,779 | 2,461 |

The `vllm bench serve` output for 1 and 256 users on the recommended setup:

```
BF16
== c=1 n=32
Output token throughput (tok/s):         66.08
P95 TPOT (ms):                           14.85
== c=256 n=2048
Output token throughput (tok/s):         2077.95
P95 TPOT (ms):                           115.95

FP8
== c=1 n=32
Output token throughput (tok/s):         83.34
P95 TPOT (ms):                           11.61
== c=256 n=2048
Output token throughput (tok/s):         2461.49
P95 TPOT (ms):                           97.81
```

One user waited 12 ms per token on FP8 and 15 ms on BF16. On the defaults it was 30 ms on FP8.

BF16 barely moved between the two setups, at most 5%. FP8 more than doubled for one user. The defaults run FP8 through a generic kernel, and the FP8 startup log says why that was slow:

```
WARNING [fp8_utils.py:968] Using default W8A8 Block FP8 kernel config. Performance might be sub-optimal! Config file not found at ...
```

The recommended setup swaps in AMD's FP8 kernel, which doesn't need that file.

## Memory

From vLLM's startup log:

| | BF16 | FP8 |
|---|---|---|
| Weights and runtime | 55.8 GiB | 34.7 GiB |
| KV cache, recommended setup | 722,358 tokens | 1,016,149 tokens |

On a 192 GB card the 27B model fits either way. FP8 with an FP8 KV cache leaves room for about 40% more context.

## Accuracy

I scored with greedy decoding, which takes the sampling randomness out:

| | BF16 | FP8 |
|---|---|---|
| Defaults | 77.21% | 77.11% |
| Recommended | 77.14% | 77.01% |

All four within 0.2 points, so FP8 cost nothing here. For comparison Claude Sonnet 5.5 with the same prompt scored 84.71%, and a 4B model fine-tuned on the training split scored 93.8%.

My first accuracy runs used the model's default sampling, temperature 1.0. Those moved by about 2 points from run to run: the same BF16 setup scored 75.10% sampled and 77.14% greedy. A small drop I saw for FP8 at first was that noise.

The raw output for every load and every scored answer is in underdog's [larger model results](https://github.com/sarataha/underdog/tree/main/experiments/large-model/results).

## What I'd pick

FP8 on the recommended setup: fastest at every load, same accuracy, less memory. Before comparing two setups, I now read the serving recipe for the model and GPU first and run with it, and score accuracy greedy. My first comparison was accurate for what ran, but what ran wasn't what anyone would deploy.
