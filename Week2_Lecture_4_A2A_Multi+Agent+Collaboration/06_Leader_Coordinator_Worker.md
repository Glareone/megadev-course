# 06. A leader is the root position of a coordinator tree, and the evidence backs the tree more than the peer links between coordinators or a fixed third level

> A root that owns the whole goal, above agents that each own a scope and run workers, has real support: Cursor and Cognition describe it. I found no controlled study of two levels against three. Peer links between coordinators have the weakest support. In my A2A system the leader needs no new agent type: it is my General Agent coordinating coordinators.

Related: [01 Five reasons a task earns a subagent](01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [05 Agent Card](05_Agent_Card.md) · [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [W2L1 22 Threads vs A2A subagents](../Week2_Lecture_1_Agent_Primitives/22_Threads_Vs_A2A_Subagents.md) · [07 Team of agents](07_Team_Of_Agents.md) · [08 Swarm](08_Swarm.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [12 Client and server are roles](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [19 Agent manager as protector lacks confirmation](19_Resource_Protected_By_Agent_Manager_Has_No_Industry_Foundation.md)

Source: S02E04 lesson, "Hierarchy" and its figure 4, checked against vendor posts, docs and papers on 2026-12-03. My setup: a general-purpose General Agent that can become a Coordinator, talking over A2A.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Leader | The one agent at the root. It owns the whole goal, splits it into scopes and accepts the result | Cursor root planner, Claude Code team lead | A judge |
| Coordinator | An agent that owns one scope, splits it into tasks and manages workers | Cursor subplanner, manager Devin, supervisor | A router that only picks an agent |
| Worker | An agent that finishes one task and hands back | Subagent, executor | A coordinator |
| Scope | The slice of the goal, context and permissions a coordinator owns | Frame in the figure | A tool list |
| Peer link | A direct message between agents on the same level | Mesh, teammate message | A handoff up the tree |
| Handoff | The report an agent sends to whoever gave it the task | A2A task result | A shared transcript |

## 1. The problem

I know the coordinator and worker pair. **Is a third role above the coordinators well founded, do coordinators need to talk to each other, and what would it change in my A2A system?**

## 2. What the figure says

![A leader at the top connects to three coordinators. Each coordinator sits in its own frame and manages two workers. Red lines join neighbouring coordinators.](img/leader-coordinator-worker.png)

The lesson calls this a hierarchy that "can be deeply nested", with coordinators who manage workers "and collaborate with each other", and says leaders or coordinators "can assemble this hierarchy dynamically".

- **Important:** one root, a frame per coordinator (its scope), workers that report only to their own coordinator, and the red lines.
- **Not important:** three coordinators and two workers each. The lesson calls the numbers an example.

The figure holds three separate claims, and they have different evidence.

## 3. The evidence, claim by claim

| Claim | Support | Against or limit | My reading |
|---|---|---|---|
| A root above scope owners | [Cursor](https://cursor.com/blog/self-driving-codebases) (2026-02-05): "A root planner owns the entire scope", does no coding, and spawns subplanners that "fully own the delegated narrow slice", recursively. [Cognition](https://cognition.com/blog/multi-agents-working) (2026-04-22): a manager Devin spawns child Devins | Cursor builds a recursive tree, not three fixed roles. Both are vendors reporting their own systems | Well founded as a shape |
| Coordinator with workers | [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system): lead and parallel subagents. Cognition: "a manager splits work, children execute, the manager synthesizes" | One level. Subagents there "can't coordinate" | Well founded |
| Red lines between coordinators | [Huang et al.](https://arxiv.org/abs/2408.00989): a root over two agents that talk lost 5.5% with a faulty agent, against 10.5% flat and 23.7% linear. [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams): teammates message each other | The study is a small structure with injected errors. Agent teams allow no nested teams. Cursor workers talk to no one, and its posts describe no subplanner links. Cognition calls unstructured swarms "mostly a distraction" | Weakest. Add only for a named need |

## 4. What a level costs and what it buys

| Finding | Number | What it says about levels |
|---|---|---|
| A central orchestrator contains errors ([Google](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)) | Error amplification 4.4x against 17.2x for independent agents | A checking point helps. One level was tested |
| Task shape decides (same study) | +80.9% on a parallel finance task, 39 to 70% worse on sequential planning | A tree does not rescue sequential work |
| A manager that can send work back ([Agachan et al.](https://arxiv.org/html/2609.14767v2), 86 report runs) | 51.5% more tokens, 34% slower, utility slightly lower (d = 0.42) | Authority without a verifier can cost quality. One task, one domain |
| A flat fleet on a shared lock ([Cursor](https://cursor.com/blog/scaling-agents)) | "Twenty agents would slow down to the effective throughput of two or three" | At fleet size some structure is needed |
| One agent with too many roles (Cursor) | It would "do work itself" and "claim premature completion" | Splitting leader from executor is worth it |
| A single integrator gate (Cursor) | "hundreds of workers and one gate" | A leader must not approve every change |

[MAST](https://arxiv.org/abs/2503.13657) groups multi-agent failures into system design, misalignment between agents and task verification. A third level adds one more place for each.

## 5. Where the leader differs from a coordinator

```mermaid
flowchart TB
    U["User"] --> L["Leader: whole goal, budget, conflicts, final acceptance"]
    L -->|"scope A"| C1["Coordinator A"]
    L -->|"scope B"| C2["Coordinator B"]
    C1 --> W1["Worker"]
    C1 --> W2["Worker"]
    C2 --> W3["Worker"]
    C1 -->|"handoff"| L
    C2 -->|"handoff"| L
    C1 -.->|"peer link, only if a named need"| C2
    style L fill:#d44,stroke:#d44,color:#fff
    style C1 fill:#2a7,stroke:#2a7,color:#fff
    style C2 fill:#2a7,stroke:#2a7,color:#fff
```

| Duty (my reasoning) | Leader | Coordinator |
|---|---|---|
| Talks to the user | Yes | Only through the leader |
| Owns | The goal and the split into scopes | One scope |
| Resolves | Conflicts between scopes | Conflicts between its workers |
| Does the work | No | No. Workers do |
| Accepts | The final result | Its workers' results |

Cursor's subplanners are the same kind of agent as its root planner. So I read "leader" as a position, not a class.

## 6. What it changes in my A2A system

My General Agent already becomes a Coordinator. A leader is that same agent at depth 0, delegating scopes to others that coordinate. A2A carries each edge as an ordinary task. I found no delegation depth limit or cycle detection in the parts of the spec I read, so I would carry them myself (my reasoning):

| Guard | What travels with each delegation | Failure it stops |
|---|---|---|
| Depth | A counter and a maximum, three levels including workers | Runaway spawning. Claude Code subagents also default to a depth limit of 3 |
| Chain | Agent IDs so far. Refuse if I am already in it | A delegates to B, B back to A |
| Budget | Remaining tokens and a deadline, split among children | One scope eats the run |
| Authority | The originating user and the allowed actions, narrowed at each hop | A deep agent acting with the root's rights |
| Handoff | Result, what was not done, concerns | The leader guessing |

The authority row has research behind it. A [prototype study](https://arxiv.org/abs/2611.07050) of multi-hop A2A delegation rejected 14 of 15 attacks and found no semantic narrowing of authority along the path.

**Worked example.**
- *Bad:* the leader sends three coordinators "improve the checkout". All three edit the same files, then negotiate over peer links.
- *Good:* the leader assigns three scopes with separate write areas, each with a budget and a done test. A coordinator that hits another scope reports it up, and the leader re-splits.

## 7. When the third level earns itself (my reasoning)

- Each scope passes the [five gates](01_Five_Reasons_A_Task_Earns_A_Subagent.md) as a task of its own and can still be split.
- One coordinator can no longer hold all workers' handoffs. For agent teams, Anthropic's docs say to start with 3 to 5 teammates.
- Scopes need different context, permissions or owners.
- Otherwise one coordinator with more workers is cheaper and has one hop less to distort.

## Cautions

- The Cursor and Cognition accounts are self-reported. Cursor's work is code, with git as an implicit link between workers.
- The Google study did not describe a multi-level tree among its five architectures in the parts read. The Huang study used GPT-3.5 and GPT-4o.
- I read the A2A spec in parts for this question, not all of sections 7 and 13.

## Summary

The tree is credible: a root that owns the goal, scope owners below it, workers at the leaves. A fixed third level is not proven by any controlled comparison I found. Peer links are the part to justify case by case. For me the leader is a depth-0 role of the same General Agent, plus guards on depth, cycles, budget and authority.

## Open questions

- Which of my goals has two or more scopes that each need their own workers?
- What would a coordinator learn from a peer that a handoff to the leader cannot carry in time?
- Does a three-level run beat one coordinator on my tasks, at what token cost?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The lesson describes a nestable hierarchy with collaborating coordinators, assembled dynamically | Lecture-specific | S02E04 lesson, "Hierarchy" | 2026-12-03 |
| 2 | Cursor runs a root planner with recursive subplanners; workers talk to no planner or worker | Agrees | [Self-driving codebases](https://cursor.com/blog/self-driving-codebases), [scaling agents](https://cursor.com/blog/scaling-agents), read in full. Self-reported | 2026-12-03 |
| 3 | Cognition runs managers over child agents; managers over-prescribe and cross-agent messages do not happen by default | Agrees | [Cognition](https://cognition.com/blog/multi-agents-working), read in full. Self-reported | 2026-12-03 |
| 4 | Centralized 4.4x against independent 17.2x; +80.9% parallel, 39 to 70% worse sequential | Agrees | [Google Research blog](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/). [arXiv v3](https://arxiv.org/abs/2512.08296) reports 260 configurations, the blog 180 | 2026-12-03 |
| 5 | Hierarchy with sibling talk is most resilient to faulty agents | Agrees, narrow | [arXiv 2408.00989](https://arxiv.org/html/2408.00989), partly read | 2026-12-03 |
| 6 | A manager with send-back authority cost 51.5% more tokens and scored slightly lower | Agrees, one task | [arXiv 2609.14767v2](https://arxiv.org/html/2609.14767v2), preprint | 2026-12-03 |
| 7 | Claude Code agent teams have one lead, teammate messaging and no nested teams | Agrees | [Agent teams](https://code.claude.com/docs/en/agent-teams), experimental | 2026-12-03 |
| 8 | Claude Code subagents nest to a default depth of 3, configurable | Agrees | [Subagents](https://code.claude.com/docs/en/sub-agents), page summary for this section. May age | 2026-12-03 |
| 9 | A2A sets no delegation depth limit or cycle detection | Unverified | [A2A spec](https://a2a-protocol.org/latest/specification/), read in part. Verify before presenting | 2026-12-03 |
| 10 | Authority is not narrowed hop by hop in a studied A2A prototype | Agrees, abstract only | [arXiv 2611.07050](https://arxiv.org/abs/2611.07050), preprint | 2026-12-03 |
| 11 | MAST has three failure categories | Agrees | [arXiv 2503.13657](https://arxiv.org/abs/2503.13657), abstract | 2026-12-03 |
| 12 | No controlled study compares two against three levels | Unverified | My searches found none. Verify before presenting | 2026-12-03 |

## Sources

Read: the pages linked in the table and the S02E04 lesson. My own reasoning: the three-claim split, leader as a position, the duty table, the guards, the worked example and section 7.
