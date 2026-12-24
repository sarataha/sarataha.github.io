---
layout: post
title: "What a Kubernetes restore forgets"
date: 2026-12-24
description: "After a clean Velero restore, agent-sandbox bound agents to empty sandboxes and KubeRay reran finished jobs. Both kept a fact only where a backup doesn't."
---

I restored two Kubernetes AI projects from a Velero backup. In [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox), agents came back `Ready` and bound to empty sandboxes. In [KubeRay](https://github.com/kuberay-project/kuberay), finished training jobs ran again. Both restores finished as `Completed` with no errors.

Velero drops owner references and UIDs, and leaves `status` out unless you ask for it. A controller that can work those out again from the cluster survives that. These two had each stored a fact that existed nowhere else.

## agent-sandbox: ownership

A `SandboxClaim` adopts a sandbox from a warm pool. The claim keeps the sandbox's name in an annotation, and the sandbox carries an owner reference to the claim. The controller trusts the owner reference.

With the controller running, the claim came back before its sandbox:

```
Sandbox recorded in claim metadata not found, removing stale reference   warm-mv2l9
creating sandbox from template
Created sandbox for claim                                                warm-1
```

Outside a restore that's right: the sandbox is gone, so replace it. Here `warm-mv2l9` arrived moments later with the user's files in it, and the claim had just deleted its only record of it.

Stopping the controller during the restore doesn't help. The sandbox is there when it starts, but has no owner, so the claim adopts another one.

| Four restores | Ready | Has its own files |
| --- | --- | --- |
| Claims from a warm pool | 12 of 12 | 0 of 12 |
| Claims started cold | 0 of 12 | 0 of 12 |
| StatefulSet pods (control) | 12 of 12 | 12 of 12 |

The cold claims failed loudly, but the error suggested deleting the sandbox. That deletes the restored volume with it.

## KubeRay: completion

A RayJob records that it finished in `status.jobDeploymentStatus`. Without it, the operator treats the job as new.

| Finished before the backup | Ran again |
| --- | --- |
| 16 succeeded RayJobs | 16 |
| 2 failed RayJobs, `backoffLimit: 0` | 2 |
| 2 Kubernetes Jobs (control) | 0 |

Velero skips completed Jobs and Pods. That check is hardcoded for those two types, so a custom resource that means "run this once" gets no protection.

`--status-include-resources rayjobs.ray.io` stops the reruns, but Velero writes the status in a second call, after it creates the object. In 1 of 15 restores the operator reconciled in between and created a RayCluster. The restored status then replaced its name, so nothing cleaned it up, even with `shutdownAfterJobFinishes: true`.

## Why reconnecting is the hard part

The obvious fix for agent-sandbox is to let a claim take back the sandbox it names. But whoever creates a claim writes its annotations. In a shared namespace, that lets one user name another user's sandbox and get their files.

The proof has to come from the side the user can't write. In my patch the controller records the claim's name on the sandbox, and reconnects them only if the sandbox names that claim. If it doesn't, the claim stays not ready and keeps its record.

With the patch, 18 of 18 claims got their own files back. Two forged claims, each naming someone else's sandbox, got empty ones.

It leaves one hole. Someone who creates a claim with the same name, in the same namespace, while the sandbox has no owner, can still take it. So finish the restore before you give people access again. Backups taken before the patch don't have the record either, and those claims need a person.

## Restoring these today

Scale the controller to zero first, in both cases.

- **KubeRay:** restore with `--status-include-resources rayjobs.ray.io`, then scale the operator back up.
- **agent-sandbox:** set each sandbox's controller owner reference to its claim, then scale up. The name is in the claim's `agents.x-k8s.io/sandbox-name` annotation. Cold claims don't have one, and their sandbox has the claim's own name.

## Testing your own

`Completed` tells you the objects were created. `Ready` tells you the controller is satisfied. Neither tells you the right data is behind them, or that something isn't running twice.

For each controller, find where it stores ownership and completion. If that's only an owner reference or `status`, a restore can lose it. Write a unique value into every volume before the backup and compare it after. Count executions somewhere outside the cluster.

Both are reported: [agent-sandbox #2777](https://github.com/kubernetes-sigs/agent-sandbox/issues/2777) and [KubeRay #5695](https://github.com/kuberay-project/kuberay/issues/5695). The patch isn't merged. This was on kind, with agent-sandbox v1.0.15, KubeRay v1.8.0 and Velero v1.19.0, with file system backup for the volumes. I haven't tested volume snapshots.
