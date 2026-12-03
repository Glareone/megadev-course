# 16. With several pods any A2A request, from inside or outside, may reach any pod, so task state, run ownership and callbacks must be shared

> A blocking send works on any number of pods because one pod handles the whole request. Polling, follow-ups, cancel, streams and incoming webhooks are later requests that may land elsewhere. I keep balancing as it is and share what those requests need. Shared agent memory alone does not cover it.

Related: [15 A2A behind Front Door](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) · [12 Client and server are roles](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [13 Agent Card is what I publish](13_Agent_Card_Is_What_I_Publish.md) · [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [W2L1 22 Threads vs A2A subagents](../Week2_Lecture_1_Agent_Primitives/22_Threads_Vs_A2A_Subagents.md) · [17 Checkpointer and Redis](17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md)

Source: my setup (several FastAPI pods with `POST /message:send`, agent memory in Redis), the A2A Python SDK source and cluster-mode pull request, a2a-samples, and Kubernetes docs, checked on 2026-12-03. From code and docs; not tested.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Agent memory | What the model needs to continue | Session, history | The A2A task |
| A2A task store | Task ID, state and artifacts that `GetTask` reads | Job table | Agent memory |
| Run ownership | Which pod may execute a task now | Lease, lock | Having read access |
| Idempotency | A repeated message does not repeat the work | Dedupe by `messageId` | Saving history once |
| Sticky routing | Sending one client to one pod | Session affinity | Shared state |

## 1. The problem

Three pods answer one address and I cannot change how requests are spread. **How do agents talk reliably, inside the cluster and from outside?**

## 2. Why it works today, and when it stops

| Request after the first | Pod memory only |
|---|---|
| None: a blocking send with its answer | Works |
| `GET /tasks/{id}` | Fails when it lands on another pod |
| Follow-up with a `taskId`, cancel, resubscribe | Same |
| Resend after a timeout | The work can run again |

In Kubernetes, kube-proxy in iptables and nftables mode picks a backend at random by default; round robin is an IPVS or load-balancer setting. Long-lived HTTP/2 connections stick to one pod, as gRPC shows. Either way I may not rely on which pod I get.

## 3. The two entry paths

```mermaid
flowchart TB
    I["Agent inside the cluster"] --> S["Kubernetes Service"]
    E["Outside agent"] --> G["Gateway: TLS, authentication, limits"]
    G --> S
    S --> P1["Pod 1"]
    S --> P2["Pod 2"]
    S --> P3["Pod 3"]
    P1 --> R["Shared state:<br/>tasks, run lock, events, push settings, memory"]
    P2 --> R
    P3 --> R
    style R fill:#d44,stroke:#d44,color:#fff
```

- **Important:** both paths end in the same shared state. **Not important:** the number of pods.

| Concern | Inside the cluster | From outside |
|---|---|---|
| Address in the card | Service DNS name | Public URL; the card must show the one the caller can reach |
| Who is calling | Service identity | Authentication on every request, tools per caller ([11](11_Caller_Gets_Only_Its_Own_Tools.md)) |
| Task access | Scoped to the caller | The same, strictly: a task ID is not a permission |
| Streaming | SSE or gRPC, no Front Door | Depends on the gateway ([15](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md)) |
| Card content | What my agents need | Offered skills only ([13](13_Agent_Card_Is_What_I_Publish.md)) |

**Callbacks cut both ways.** When my agent calls out and asks for push, the webhook arrives at any of my pods. The caller's side needs the same shared state: store the task I am waiting for, accept the notification on any pod, check it, then read the task.

## 4. What must be shared

| Need | With Redis and my own code | With `a2a-sdk` cluster mode (1.2.0 on) |
|---|---|---|
| Read from any pod | Tasks in Redis | `VersionedDatabaseTaskStore`, SQL |
| No lost update | Versioned compare-and-set | Included |
| One run per task | Lock with expiry and a fencing version | **Mine to add** |
| One run per message | Claim `messageId`, accept it only once its input is saved | **Mine to add** |
| Pod dies mid-task | Heartbeat, then fail or rerun | **Mine to add**, open issue 1324 |
| Cancel | A signal the running pod checks | Takes effect at the owner's next save |
| Streams from another pod | Redis Streams | `DatabaseTaskEventStream`, polls the table |
| Push settings and delivery | Stored in Redis, retried | A database push-config store exists; I have not read it |

The SDK has no Redis backend that I found. Its cluster pull request promises that any pod can serve send, get, resubscribe and cancel; it promises no single execution. In the code, a follow-up on a second pod starts a second run while the first is active, and a resent `messageId` runs again.

## 5. How I would build it (my reasoning)

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as Any pod
    participant R as Shared state
    C->>P: send, messageId, returnImmediately
    P->>R: claim messageId as pending, with expiry
    Note over P,R: A known messageId returns its task, or busy while pending
    P->>R: take the run lock
    alt lock busy
        P->>R: remove my claim
        P-->>C: busy, retry
    else lock taken
        P->>R: if the claim is still mine: save input, accept, list as running
        P-->>C: task ID
        P->>R: heartbeat, state, artifacts
        P->>R: mark message done, release lock
    end
    C->>P: GET task, may be another pod
    P->>R: read
    P-->>C: state
```

A claim is not an acceptance. A rejected message loses its claim, so the retry counts. A pod that dies while the claim is pending lets it expire, and the retry starts clean. After acceptance the input is saved, so the sweeper can finish the work. [17](17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md) has the records.

| Order | Step |
|---|---|
| 1 | Tasks in shared storage, read by `GetTask` |
| 2 | `messageId` claim and per-task lock before any side effect |
| 3 | Heartbeat and a sweeper for abandoned tasks |
| 4 | Graceful shutdown: stop taking work, finish or hand over. Kubernetes allows 30 seconds by default before `SIGKILL` |
| 5 | Only then `returnImmediately`, polling and push |

Sticky routing is not my fix: it does not survive a pod restart, and outside callers often arrive through shared addresses.

## 6. The test before I trust it

With three pods: send and read until each pod has answered; resend one `messageId`; send a follow-up during a run and retry it after the rejection; approve twice with different `messageId`s; cancel a run that writes nothing; kill the owner mid-task; deliver a webhook to a pod that did not start the work.

## Cautions

- SDK behavior comes from reading main-branch code. My version, or my own implementation, may differ.
- The a2a-samples I browsed show no multi-pod or Redis setup; I did not read all their code.
- The Kubernetes quotes come from summaries of the pages.

## Summary

I do not route a task back to its pod. I make every pod able to answer, allow only one to run, and expect a pod to die. Inside and outside differ in trust and address, not in this state.

## Open questions

- Does my service use `a2a-sdk` or my own `message:send` handler, and where is the task kept?
- Which of my agents write or call something that must not happen twice?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The SDK's cluster mode serves send, get, resubscribe and cancel from any replica, on SQL stores | Agrees, not tested | [PR 1281](https://github.com/a2aproject/a2a-python/pull/1281), [cluster source](https://github.com/a2aproject/a2a-python/tree/main/src/a2a/server/cluster) | 2026-12-03 |
| 2 | Nothing there prevents a second run or reruns of a message; a silent run is not stopped by remote cancel | Agrees by code reading. Verify before presenting | [agent_execution](https://github.com/a2aproject/a2a-python/tree/main/src/a2a/server/agent_execution) | 2026-12-03 |
| 3 | Abandoned tasks are not recovered | Agrees, may age | [Issue 1324](https://github.com/a2aproject/a2a-python/issues/1324) | 2026-12-03 |
| 4 | Backend choice is random by default in iptables and nftables; HTTP/2 connections pin to a pod | Agrees, from summaries. Verify before presenting | [Virtual IPs](https://kubernetes.io/docs/reference/networking/virtual-ips/), [gRPC balancing](https://kubernetes.io/blog/2018/11/07/grpc-load-balancing-on-kubernetes-without-tears/) | 2026-12-03 |
| 5 | The default grace period is 30 seconds | Agrees, from a summary | [Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) | 2026-12-03 |
| 6 | The samples settle the multi-replica design | Differs: none found | [a2a-samples](https://github.com/a2aproject/a2a-samples/tree/main/samples) | 2026-12-03 |

## Sources

Read: the pages linked in the table. My own reasoning: the inside and outside table, the callback rule, the Redis column, the build order and the test list.
