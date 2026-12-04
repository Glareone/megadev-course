# 07. A team of agents holds together through a shared workspace with safe task claiming, and direct messages help but are not required

> A team is a set of near-equal agents with own roles, one goal and a shared place to read and write. Anthropic ran 16 such agents with no orchestrator and no messages, coordinated by a git repository and lock files. It stalled when all of them faced the same task, so the split of work matters more than the talk.

Related: [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [02 Worker and judge are two roles](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [W2L2 22 Long-horizon runs, concurrency, durability](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [08 Swarm](08_Swarm.md) · [09 Open-ended problems need a checkable answer](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [18 A resource is protected only where code owns the way in](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [19 Agent manager as protector lacks confirmation](19_Resource_Protected_By_Agent_Manager_Has_No_Industry_Foundation.md)

Source: S02E04 lesson, "Team" and "Swarm" with figure 5, checked against vendor posts, docs and papers on 2026-12-03. My interest: general-purpose agents with near-equal capabilities and shared knowledge.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Team | Known members with own roles who work to one goal through a shared workspace | Claude Code agent team | Orchestrator with workers |
| Shared workspace | The place every member reads and writes: goal, tasks, results. Coordinating only through it is stigmergy | Repository, blackboard, task list | A shared context window, or a mailbox |
| Task claim | A mark that one agent has taken a task, so no other takes it | Lock file, file lock | A task assigned by a parent |
| Swarm | Agents decide among themselves who takes part, within rules, with no agent controlling the flow | | LangGraph swarm, where one active agent hands off to another |

## 1. The problem

Orchestrator and worker put one agent in charge. **What holds a group of near-equal agents together without that agent, and when is it better?**

## 2. What the figure says

![A shared workspace at the top holds the goal. Agents A, B and C, each with an own role, read from and write to it, and exchange messages with each other.](img/team-pattern.png)

The lesson: a team has "specific roles, working toward a goal through a shared workspace. Every worker can communicate with the others, so there is no need for coordinators or leaders, although they may exist as well."

- **Important:** the goal lives in the workspace and not in one agent. The workspace is drawn in red. Messages are a second channel.
- **Not important:** three agents. Their number and roles are examples.

## 3. Two real teams

### 3.1 Anthropic's C compiler: no orchestrator, no messages

[Nicholas Carlini, 2026-02-05](https://www.anthropic.com/engineering/building-c-compiler): 16 agents, nearly 2,000 Claude Code sessions, just under $20,000 in API cost over two weeks, and a Rust compiler of about 100,000 lines.

| Mechanism | How it worked |
|---|---|
| Shared state | A bare git repository. Each agent works in its own container, clones it and pushes back |
| Task claim | A text file in `current_tasks/`. If two agents claim one task, git forces the second to pick another |
| Roles | Specialized agents: one merges duplicate code, one works on compiler speed, one on output efficiency, one critiques design, one writes documentation |
| Messages and leader | "I haven't yet implemented any other method for communication between agents", and "I don't use an orchestration agent" |
| Conflicts | "Merge conflicts are frequent, but Claude is smart enough to figure that out" |

**Where it broke.** Compiling the Linux kernel is one big task: "Every agent would hit the same bug, fix that bug, and then overwrite each other's changes." Sixteen agents did not help. **The fix** was GCC as a reference compiler: it built most files, so each agent could work on a failure in a different file.

### 3.2 Claude Code agent teams: messages and a fixed lead

| Mechanism | What the [docs](https://code.claude.com/docs/en/agent-teams) say |
|---|---|
| Shared task list | Pending, in progress, completed, with dependencies. Members claim the next free task or the lead assigns it |
| Task claim | "Task claiming uses file locking to prevent race conditions" |
| Messages | A direct message goes to one teammate by name. To reach all, one message each |
| Lead | One session is the lead for its lifetime. No nested teams |
| Warning | "Two teammates editing the same file leads to overwrites." Each teammate should own different files. For sequential or dependent work the docs point to one session or subagents. The feature is experimental |
| Cost and size | "Significantly more tokens than a single session". Start with 3 to 5 teammates |

## 4. What holds a team together

```mermaid
flowchart TB
    G["Goal and done test"] --> W[("Shared workspace: tasks, claims, results")]
    A["Agent A, own role and write area"] <--> W
    B["Agent B, own role and write area"] <--> W
    C["Agent C, own role and write area"] <--> W
    W --> V["Verifier: tests or a reference"]
    V -->|"failures become separate tasks"| W
    A -.->|"message, only for what cannot wait"| B
    style W fill:#d44,stroke:#d44,color:#fff
    style V fill:#2a7,stroke:#2a7,color:#fff
```

| Need (my reasoning) | Why | If it is missing |
|---|---|---|
| Goal with a done test | No agent holds the whole picture for the others | Members declare success early |
| Atomic task claim | Two agents must not take one task | Double work |
| Separable tasks | Parallel agents need different problems | The kernel case |
| Own write area per member | Edits do not collide | Overwrites |
| A verifier | Near-equals need something outside them to settle disputes | A compromise answer |

## 5. Weak spot: teams can dilute the best member

[Multi-Agent Teams Hold Experts Back](https://arxiv.org/abs/2602.01011) (Pappu and others, ICML 2026) tested self-organizing teams that discuss for four rounds and vote.

```mermaid
flowchart LR
    A["Each member answers alone"] --> D["4 discussion rounds, random order"]
    Z["More members (group decision tasks)"] -.->|"worse against the expert"| M
    D --> M["Compromise instead of deference to the expert"]
    M --> Q{"Best member for<br/>this question named?"}
    Q -->|"no"| N["Vote: below the best member on 5 of 5"]
    Q -->|"yes"| Y["Vote: above the best member on 4 of 5"]
    style M fill:#d44,stroke:#d44,color:#fff
    style Y fill:#2a7,stroke:#2a7,color:#fff
```

| Accuracy, % | MMLU Pro | GPQA Diamond | SimpleQA | HLE text | MATH-500 |
|---|---|---|---|---|---|
| Best individual member | 86.5 | 78.0 | 52.0 | 29.0 | 73.5 |
| Team, expert not named | 86.0 | 76.0 | 51.0 | 28.0 | 63.0 |
| Team, expert named per question | 86.0 | 83.0 | 60.0 | 36.0 | 75.0 |

The comparison with the best member is mine, from the paper's table, on 100 problems per benchmark. Its headline gap of 6.3% to 41.1% is against "at least one member was right". "Named" means told for each question which agent was best informed, judged on the answers given before discussion (the most accurate model if none was right), in prompts optimized per benchmark; one says that answer is known to be correct. This is far more than a name. The link between compromise and the gap is a correlation. Teams still matched or beat the average member. This tests talking and voting, not work through a shared workspace.

## 6. Team, swarm and hierarchy

| | [Hierarchy](06_Leader_Coordinator_Worker.md) | Team | Swarm |
|---|---|---|---|
| Members | Spawned by a parent | A known set with own roles | A pool, agents decide who joins |
| Who assigns work | The parent | A lead, or members claim | The group, within rules and permissions |
| Lead | Required | Optional | None controls the flow |

The line between team and swarm is thin. The compiler agents have roles like a team and pick their own work like a swarm. In drone terms there is a third way besides a coordinator and talking: in the [boids model](https://en.wikipedia.org/wiki/Boids) each bird reacts only to its neighbours, and a flock appears. For agents, watching neighbours means reading the shared workspace.

## My take

- **For near-equal general agents** I would start with claims, separate write areas and a verifier, and add messages when a real case needs them.
- **Over A2A** I read the contract as a client and a server around a task. A shared task list and claiming would be a service of my own.
- **Infrastructure analogy:** competing consumers on a work queue. The queue gives the claim, and it helps only when the messages are independent.

## Cautions

The compiler is one experiment by its vendor, with a strong test suite and a reference compiler. Most business work has neither. A [blackboard system](https://arxiv.org/abs/2507.01701) with no direct messages did slightly better than other multi-agent methods on knowledge and math tasks, but a central model picked who acted.

## Summary

The workspace carries the team: goal, claims, results. Messages are optional. Parallel agents pay off only on separable work with a check outside the team, and talk-and-vote teams can lose to their best member.

## Open questions

- Would my team members be copies of one General Agent, or agents with different tools and knowledge?
- What is my verifier where there is no test suite or reference system?
- Which store gives me an atomic claim: git, a database row or a queue?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A team has roles and a shared workspace, and may have no leader | Lecture-specific | S02E04 lesson, "Team" | 2026-12-03 |
| 2 | 16 agents, no orchestrator, no other messaging, git and lock files, about $20,000, about 100,000 lines | Agrees | [Anthropic engineering](https://www.anthropic.com/engineering/building-c-compiler), read. One experiment | 2026-12-03 |
| 3 | The kernel task made agents overwrite each other, and GCC as a reference split the work | Agrees | Same post | 2026-12-03 |
| 4 | Claude Code teams have a shared task list, file-locked claims, direct messages and a fixed lead | Agrees | [Agent teams](https://code.claude.com/docs/en/agent-teams), experimental. May age | 2026-12-03 |
| 5 | Self-organizing teams can trail their best member; larger teams do worse | Agrees, narrow | [arXiv 2602.01011](https://arxiv.org/abs/2602.01011) v4 (sections 3.1, 3.3, 4.2, appendix G) | 2026-12-04 |
| 6 | A blackboard-only design competes with other multi-agent methods | Agrees | [arXiv 2507.01701](https://arxiv.org/html/2507.01701v1): 81.68 against 80.56 average for the next multi-agent method | 2026-12-03 |
| 7 | LangGraph swarm keeps one active agent that hands off, and boids flock from local rules | Agrees | [Reference](https://reference.langchain.com/python/langgraph-swarm), [Boids](https://en.wikipedia.org/wiki/Boids), search summaries. Verify before presenting | 2026-12-03 |
| 8 | A2A defines no shared task list or claiming between peers | Unverified | My reading of the [A2A spec](https://a2a-protocol.org/latest/specification/). Verify before presenting | 2026-12-03 |

## Sources

Read: the pages linked in the table and the S02E04 lesson. My own reasoning: the list of needs, the A2A reading, the analogy, and the swarm and drone comparison.
