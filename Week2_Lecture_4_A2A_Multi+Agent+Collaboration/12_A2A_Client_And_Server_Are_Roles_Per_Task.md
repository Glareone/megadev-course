# 12. A2A client and server are roles in one task, so the same agent can ask in one task and answer in another

> The side that sends the request is the A2A client. In my system it is also the orchestrator and the other side its worker, but the protocol only says who starts a task. Two peers can each be both, if each runs a server and calls the other. That makes trust, tools and loop limits a question for both directions.

Related: [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [05 Agent Card](05_Agent_Card.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [W2L1 22 Threads vs A2A subagents](../Week2_Lecture_1_Agent_Primitives/22_Threads_Vs_A2A_Subagents.md) · [13 Agent Card is what I publish](13_Agent_Card_Is_What_I_Publish.md) · [14 JSON-RPC and the weight of A2A](14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) · [16 Several pods need shared state](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md)

Source: S02E04 lesson, "Agent2Agent" with figure 10, the A2A spec (main branch, release 1.0.0) and key concepts page, two A2A issues and four arXiv papers, checked on 2026-12-03.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| A2A client | The agent that sends the request in this task | Caller | The orchestrator |
| A2A server | The agent that exposes an endpoint and processes the task | Remote agent | A worker I control |
| Orchestrator | The agent that owns the goal and assembles the result | Coordinator | Whoever opened the connection |
| Peer | An agent with its own owner, data and policy | Partner agent | A sub-agent of mine |
| Reverse delegation | The answering agent starts its own task on the first one | Callback task | A question inside a task |

## 1. The problem

In my system the orchestrator calls and the sub-agents answer. **Is that a rule of A2A, or only my design?**

## 2. What the figure says

![Your agent sends an A2A request for a meeting to my agent. Each agent uses its own calendar through MCP: yours adds an event, mine reads events.](img/a2a-client-and-server-are-roles.png)

- **Important:** each side keeps its own calendar behind its own agent, over MCP. Only A2A crosses the line between the sides.
- **Not important:** the direction of the arrow. It shows this one request. The lesson says that "depending on the configuration, this may work both ways, with each agent acting as both a client and a server".

## 3. Two pairs of words

| Pair | Answers | Lasts |
|---|---|---|
| Client and server | Who started this task and who processes it | One task |
| Orchestrator and worker | Who owns the goal and who does a part of it | My design |

The spec defines a client as an "application or agent that initiates requests to an A2A Server on behalf of a user or another system" (2.2). In the figure my agent is a server and no worker of yours: it has its own owner and may refuse.

## 4. Three things that look two-way

| What happens | Do roles swap? | Needs |
|---|---|---|
| The server asks a question: the task enters `TASK_STATE_INPUT_REQUIRED`, the client answers with the same `taskId` | No | A client that handles the state |
| The server posts updates to the client's webhook | No. A notification tied to the task | A webhook the client protects |
| My agent later asks yours for something, as a new task | **Yes** | My agent knows your card and endpoint, and you run a server |

In the spec the one request a server sends on its own is the webhook post for a task the client created (3.5.1). It defines no operation by which a server starts a new task on its client. To do that, the agent acts as a client. An agent that is already processing a task may also delegate further (7.6.2). Appendix B describes agents that "communicate and collaborate with each other as peers".

```mermaid
sequenceDiagram
    participant Y as Your agent
    participant M as My agent
    Y->>M: Task 1: find a slot on Friday (Y is client)
    M-->>Y: Input required: how long?
    Y->>M: Same task: 30 minutes
    M-->>Y: Completed: free after 16:00
    M->>Y: Task 2: please confirm the agenda (M is client)
    Y-->>M: Completed
```

## 5. What changes when both directions are open (my reasoning)

| Question | One direction | Both directions |
|---|---|---|
| Who authenticates whom | The server checks the client | Each side checks the other, with separate credentials |
| Which tools a request gets | Set for one kind of caller | Set on each side ([11](11_Caller_Gets_Only_Its_Own_Tools.md)) |
| Loops | Bounded by my plan | A asks B, B asks A. The spec has no cycle, depth or hop rule, so I carry depth, agent chain and budget ([06](06_Leader_Coordinator_Worker.md)) |
| Waiting | One side waits | Both can wait on each other, so every task needs a timeout |
| Who decides for the user | My orchestrator | Each side asks its own user before it writes |

For my sub-agents the first row of section 4 is usually enough: a question back inside the task. I open a real second direction only when the other side has its own reason to start work.

## 6. What researchers and maintainers say

| Question | Finding | Weight |
|---|---|---|
| Can one agent be both? | Asked in [A2A issue 87](https://github.com/a2aproject/A2A/issues/87) (April 2025). The one maintainer reply says version 0.2 changed client and server dynamics and "should address these concerns", with no plain yes | Old and indirect |
| Do papers model both roles? | [A2ABreak](https://arxiv.org/html/2609.10871v3) (ACSAC 2026) lets an attacker sit "as an intermediary occupying both roles within a multi-agent delegation chain". In [Donno and others](https://arxiv.org/abs/2611.07050) each downstream call is a new request, so the middle agent is the next one's direct caller | Chains in one direction |
| Cycles and loops | A2ABreak lists "Circular Delegation Deadlock" as a denial of service (spec 7.6.2, 4.1.3) in a table, with no explanation or demonstration. It says the interruption loop "may repeat unboundedly" | A named risk, not a measured one |
| Loops in agent code | [IAL-Scan](https://arxiv.org/html/2607.01641) confirmed 68 unbounded-loop failures in 47 projects, with multi-agent delegation among the paths | Static analysis of frameworks, not A2A traffic |
| Authority across hops | [AgentThread](https://arxiv.org/html/2606.28690v1): the spec "does not define delegation-scope constraints, so transitive re-delegation can amplify authority across hops". The authors call it a design gap, not a spec violation | Model checking, with SDK tests |
| Can a chain be checked? | Donno and others: 14 of 15 attacks rejected, and scope widening on one path test accepted. Path checks do not show that authority only narrows | One fixed healthcare chain |
| What is proposed | [Issue 2028](https://github.com/a2aproject/A2A/issues/2028), open: an actor chain in message metadata, as "Audit, not authorization" | A proposal, not the spec |

I found no study of two peers that each start tasks on the other. The research covers chains, so the two-way risks in section 5 are my own extension of it.

```mermaid
flowchart LR
    A["Agent A"] -->|"task 1"| B["Agent B"]
    B -->|"task 2, B is now client"| A
    A -->|"task 3, and again"| B
    G{"My guard in code:<br/>depth, agent chain, budget, scope only narrows"} -.->|"checks each new task"| A
    G -.-> B
    style G fill:#d44,stroke:#d44,color:#fff
```

- **Important:** nothing in the protocol stops task 3, so the guard is mine. **Not important:** which agent started first.

## Cautions

- That one agent may be both client and server rests on the lesson, the definitions in 2.2, the chain in 7.6.2 and Appendix B. No sentence in the spec states it outright.
- The task states and message fields are defined in the spec's proto file, which I did not read.
- A2ABreak and AgentThread are preprints or fresh work. AgentThread tested an older SDK (0.3.25), and its text and tables label the delegation gap differently.

## Summary

Client and server describe one task. Orchestrator and worker describe my design. A question back needs no second direction. A new task the other way does, and then each side needs its own server, trust rules and limits, because the spec bounds neither cycles nor delegated scope.

## Open questions

- Would any of my sub-agents ever need to start a task on the orchestrator, or is a question back enough?
- How do two peers share a depth and budget limit that neither fully controls?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Each agent can act as both client and server | Agrees, by inference | Lesson; [spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 2.2, 7.6.2, Appendix B; [issue 87](https://github.com/a2aproject/A2A/issues/87) | 2026-12-03 |
| 2 | A server asks back through input-required on the same task | Agrees | Spec 3.4.3, 6.3 | 2026-12-03 |
| 3 | Push notifications are server posts to a client's webhook, tied to a task | Agrees | Spec 2.2, 3.1.7, 3.5.1, [key concepts](https://a2a-protocol.org/latest/topics/key-concepts/) | 2026-12-03 |
| 4 | The spec has no server-initiated task and no cycle, depth or hop rule | Agrees | Spec text read in full; proto file not read | 2026-12-03 |
| 5 | Circular delegation is a denial-of-service risk | Unverified | [A2ABreak](https://arxiv.org/html/2609.10871v3), a table row without demonstration. Verify before presenting | 2026-12-03 |
| 6 | Re-delegation can widen authority across hops | Agrees, model and SDK tests | [AgentThread](https://arxiv.org/html/2606.28690v1) 6.2, tables 5 and 6; [Donno and others](https://arxiv.org/html/2611.07050) | 2026-12-03 |
| 7 | Unbounded loops occur in real agent projects, including through delegation | Agrees, partly read | [IAL-Scan](https://arxiv.org/html/2607.01641) abstract and introduction | 2026-12-03 |

## Sources

Read: the pages linked in the tables and the S02E04 lesson. A2ABreak, AgentThread and IAL-Scan were read in parts. My own reasoning: the two pairs of words, the three cases, the sequence and guard diagrams and the both-directions table.
