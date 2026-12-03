# 17. A checkpointer lets any pod continue the agent from its last saved step, and separate Redis records must say which task it is and who may run it

> A shared Redis checkpointer is why a pause for a human can resume on another instance. It saves graph state by thread. It is not the A2A task, a lock or a record of messages already handled. I keep those beside it, and I write every side effect so that running a node twice is safe.

Related: [16 Several pods need shared state](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md) · [15 A2A behind Front Door](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) · [W2L1 03 Agent loop, stop limits, recovery](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) · [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md)

Source: my setup (A2A with a human in the loop, several instances, Redis and checkpointers, no WebSocket on this path), LangGraph docs, the `langgraph-redis` README and Redis docs, checked on 2026-12-03. I assume LangGraph checkpointers. Not tested.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Checkpoint | Saved graph state of a thread after a step | Snapshot | The A2A task |
| `thread_id` | The key under which a run is saved and resumed | Session key | A pod or a socket |
| Interrupt | A pause that saves state and waits for input | Human in the loop | A crash |
| Lock | A key with an expiry that one pod holds while running | Lease | A checkpoint |
| Fencing token | A growing number that makes an old owner's writes rejectable | Epoch | The lock value |

## 1. The problem

My requests reach different instances. **What do I store in Redis so that any of them can continue the work safely?**

## 2. Why my human-in-the-loop already works

An interrupt saves the graph state and waits without a time limit. A later request resumes it with the same `thread_id`, from any process that shares the saver. No open connection is needed, so no WebSocket either.

## 3. What the checkpointer does and does not do

| It does | It does not (from what I read) |
|---|---|
| Keep graph state per thread, across pods with a shared saver | Store the A2A task that `GetTask` reads |
| Keep finished nodes' writes when another node of the step fails | Resume a crashed run by itself: someone invokes again |
| Let a drained or failed run continue with `invoke(None, config)` | Stop two pods running one thread: queue or reject of a second input is a feature of the LangSmith server, not the open-source framework |
| Pause and resume for a human | Make side effects happen once |

**Resume is not "continue at the next line".** The node restarts from its beginning, and code before an interrupt runs again. The docs say: "Side effects called before `interrupt` must be idempotent."

| Durability mode | Written | After a crash |
|---|---|---|
| `exit` | When the run ends, fails or interrupts | Mid-run progress is lost |
| `async` | While the next step runs | A small risk of a missing checkpoint |
| `sync` | Before the next step starts | Resume from the last step, at some speed cost |

## 4. How I organize the state (my reasoning)

| Key | Holds | Rule |
|---|---|---|
| Checkpointer keys | Graph state by `thread_id` | Let the saver own them |
| `a2a:task:{taskId}` | State, `contextId`, `thread_id`, owner, version, artifacts | Update by compare-and-set |
| `a2a:msg:{caller}:{messageId}` | `pending`, or `accepted` or `done` with the task | `SET NX` with a short expiry. Accepted in one write that saves the input and lists the task as running, if the claim is still mine. Removed if rejected |
| `a2a:lock:{threadId}` | Random owner value | `SET NX PX`, renew while running, release only my own value |
| `a2a:fence:{threadId}` | Counter, increased on each take | Task writes and side effects carry it |
| `a2a:cancel:{taskId}` | Cancel request | The runner checks between steps |
| `a2a:running` | Task IDs with last heartbeat | A sweeper resumes or fails stale ones |
| `a2a:events:{taskId}`, `a2a:push:{taskId}` | Event stream, webhook settings | Any pod can stream or notify |

**One mapping to choose:** `thread_id` from `contextId` shares conversation history across tasks, so the lock is on the thread. From `taskId`, tasks stay independent and history must travel another way. Either way the task record stores it, and the caller's identity is part of the access check.

## 5. One request, step by step

```mermaid
flowchart TB
    M["Request on any pod"] --> D{"messageId known?"}
    D -->|"accepted or done"| T["Return the task"]
    D -->|"pending"| Q["Answer busy: retry"]
    D -->|"new: claim as pending"| L{"Take lock on thread"}
    L -->|"busy"| X["Remove claim, answer busy"]
    L -->|"taken"| K{"Task state"}
    K -->|"new"| N["Save input, accept, invoke"]
    K -->|"waiting for a human"| A{"Approval names the<br/>pending action?"}
    A -->|"no"| Z["Remove claim, reject as stale"]
    A -->|"yes"| H["Save answer, accept,<br/>invoke with resume value"]
    K -->|"stale running"| C["Sweeper: resume from checkpoint<br/>and saved input"]
    N --> W["Each step: checkpoint, task record, heartbeat, check cancel"]
    H --> W
    C --> W
    W --> E["Save result, mark done,<br/>release lock, notify"]
    style L fill:#d44,stroke:#d44,color:#fff
    style E fill:#2a7,stroke:#2a7,color:#fff
```

- **Important:** the checks before any invoke. **Not important:** which pod runs them.
- A double click on "approve" can carry two `messageId`s, so the message record and the lock do not stop a late second click from answering the **next** pause. Each approval names the action it approves, and I consume it once, in the same write that accepts the message.
- An approval of a high-impact action also has to come from a human my server authenticated ([W2L3 16](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md)). An answer from another agent over A2A is not that.
- I put my own action ID into the interrupt payload, created in an earlier step so a re-run node keeps it. LangGraph also gives interrupts IDs and resumes by an ID-to-value map.
- A pending claim expires if its pod dies, and the retry starts clean. After acceptance the sweeper finishes from the saved input.
- A lock can expire during a slow model call. I renew it, and I send an idempotency key to external systems that write. That key does not guard graph state: the `langgraph-redis` savers do not check my fencing token. `ShallowRedisSaver` keeps one key per thread and overwrites it unconditionally, so a late owner can replace a newer checkpoint. `RedisSaver` writes a key per checkpoint and moves the latest pointer without a check.

## 6. Redis settings I check

| Setting | Why |
|---|---|
| RedisJSON and RediSearch present (Redis 8, or Redis Stack) | The `langgraph-redis` saver needs them |
| Persistence on | Default fsync each second can lose a second of writes, a lock included |
| `noeviction` for this data | Evicted tasks or locks break the rules above |
| A TTL for checkpoints and tasks | Without one the saver keeps them forever. It must outlive the longest human wait |

## Cautions

- I did not test any of this, and my saver or framework may differ.
- A Redis lock is weaker than a database transaction. Money-like actions need their own protection at the target.

## Summary

Yes, Redis is the place, and the checkpointer is one part. It restores the agent. Task, message, lock, heartbeat and cancel records coordinate the pods. Nodes with side effects are safe to run twice.

## Open questions

- Which durability mode and saver do I run today?
- How do I guard checkpoints against a late lock owner: a fencing check around the saver, a store with conditional writes, or stopping the run when lock renewal fails?
- Which of my nodes write before an interrupt or without an idempotency key?
- What resumes a run whose pod died?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Interrupt saves state and resumes by the same thread; the node restarts from its beginning | Agrees | [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-03 |
| 2 | Durability modes and task-level writes | Agrees, read through Context7 | [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers), [fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) | 2026-12-03 |
| 3 | Concurrent input handling is not in the open-source framework | Agrees | [Double texting](https://docs.langchain.com/langsmith/double-texting) | 2026-12-03 |
| 4 | No automatic resume after a crash | Unverified: not stated on the pages read. Verify before presenting | Same pages | 2026-12-03 |
| 5 | Redis saver modules and no expiry without a TTL | Agrees | [langgraph-redis](https://github.com/redis-developer/langgraph-redis) | 2026-12-03 |
| 6 | Lock with expiry needs fencing; fsync each second can lose a lock | Agrees | [Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/), [persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), [eviction](https://redis.io/docs/latest/develop/reference/eviction/) | 2026-12-03 |
| 7 | The savers write checkpoints without an ownership or version check; interrupts have IDs | Agrees for the code read; `RedisSaver` file read in part | [shallow.py](https://github.com/redis-developer/langgraph-redis/blob/main/langgraph/checkpoint/redis/shallow.py), [saver](https://github.com/redis-developer/langgraph-redis/blob/main/langgraph/checkpoint/redis/__init__.py), [interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-04 |

## Sources

Read: the pages linked in the table. My own reasoning: the key layout, the thread mapping, the request flow, the eviction and TTL choices.
