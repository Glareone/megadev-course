# 08. A swarm is many replaceable agents that decide for themselves who acts, so small actors suit it, but many products called swarm keep an orchestrator or one active agent

> The classic definition asks for many simple agents, local interaction and no central control. That supports reading a swarm as tiny actors and a team as a few heavy players. Size is not the test, though. I ask two things: who decides who takes the task, and whether any member can replace another.

Related: [07 Team of agents](07_Team_Of_Agents.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [09 Open-ended problems need a checkable answer](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md)

Source: S02E04 lesson, "Swarm" with figure 7, checked against papers and vendor pages on 2026-12-03. My starting idea: swarm means tiny agent actors, team means heavy, advanced players.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Swarm | Agents decide who takes part, within roles, rules, permissions, scope and objective; no lead agent controls the flow | Swarm intelligence, self-orchestration | A large fan-out under an orchestrator |
| Self-selection | An agent puts itself forward for a task | Claim, bid | Assignment by a parent |
| Local rule | What one agent does from what it sees nearby | Boids rule | A global plan |
| Auction | Agents bid for the next turn and the highest bid acts | Market-based coordination | A router model |
| Handoff swarm | One active agent passes control to another | LangGraph swarm | Many agents working at once |
| Replaceable | Any member can take any task, so losing one costs capacity and not a skill | Anonymous, homogeneous agents | Identical prompts only |

## 1. The problem

Team and swarm both have peers and no required lead. **Is there a real difference, and is it about the size of the actors?**

## 2. What the figure says

![Five agents in a row inside a frame labelled roles, rules, permissions, scope and objective. Dashed lines join neighbours. Two of the agents point to a task.](img/swarm.png)

The lecturer: "within these limits, the agents decide who does the work, and no lead agent controls the flow." He calls it "not yet common in production" and expects it may grow as models improve.

- **Important:** the frame, which is where control lives. Only some agents take the task. They chose it themselves. Dashed links reach neighbours only.
- **Not important:** five agents and two active ones.

The control moves from a leader into the frame: rules, permissions and a stop condition do what a lead would do.

## 3. My idea checked: tiny actors against heavy players

| Source | What it says | For my idea |
|---|---|---|
| Swarm robotics definition, quoted in a [survey](https://arxiv.org/html/2101.00671v1) | "large number of relatively simple physically embodied agents", with behaviour that "emerges from the local interactions" | Supports: many and simple |
| Beni's properties, same survey | Robots are "simple, identical and self-organizing", with only local communication | Supports, and adds identical |
| [Self-orchestration swarms](https://arxiv.org/abs/2610.22322) (2026) | 3 agents of about 4B to 8B bid for turns and beat round-robin | Supports small, not many |
| [Waggle](https://arxiv.org/abs/2609.34136) (2026) | One shared local rule on a 4B model, no roles, 16 to 128 agents | Supports small and replaceable |
| [Kimi Agent Swarm](https://www.kimi.com/help/agent/agent-swarm) | Up to 300 sub-agents, all under an orchestrator | Against: many is not a swarm in the lecture's sense |
| [LangGraph swarm](https://reference.langchain.com/python/langgraph-swarm) | One active agent hands off to another | Against: another meaning of the word |

## 4. Team against swarm

```mermaid
flowchart TB
    T["Peers, no required lead"] --> Q1{"Can any member<br/>replace another?"}
    Q1 -->|"no: distinct roles and skills"| TEAM["Team: few, heavier players<br/>losing one loses a skill"]
    Q1 -->|"yes"| Q2{"Who picks who acts?"}
    Q2 -->|"an orchestrator"| FAN["Large fan-out"]
    Q2 -->|"the agents, by claim, bid or local rule"| SW["Swarm: many, lighter actors<br/>losing one costs capacity"]
    style SW fill:#d44,stroke:#d44,color:#fff
    style TEAM fill:#2a7,stroke:#2a7,color:#fff
```

| | [Team](07_Team_Of_Agents.md) | Swarm |
|---|---|---|
| Members | Few, known, own roles | Many, interchangeable |
| Model | Often strong ones | Often small ones (my reasoning, with the research above) |
| Coordination | Task list, workspace, messages | Local view, claims, bids |
| A failed member | A gap to fill | Others take the task |
| I debug it by | Reading each member's work | Measuring the population |

The line stays soft. The [C compiler agents](07_Team_Of_Agents.md#31-anthropics-c-compiler-no-orchestrator-no-messages) had roles like a team and picked tasks like a swarm, with a strong model.

## 5. How agents decide who acts

| Mechanism | How | Evidence |
|---|---|---|
| Claim | Take a lock on a task in a shared store | The C compiler's lock files |
| Auction | Each agent bids, the highest acts | MPT: reward 41.5 against 23.8 for round-robin on a crafting task. The bids are trained |
| Local rule | Each reacts to a bounded view | Waggle: 58.2% success at 64 agents, against about 15% for fixed rules. Trained from a GPT-4o teacher |
| Forwarding | Execute, reject or pass to a neighbour | [DecArena](https://arxiv.org/abs/2611.15521): decentralized routing is hard, central access is the upper bound |

## 6. What it costs

| Finding | Number |
|---|---|
| [LLM boids against classic boids](https://arxiv.org/html/2506.14496v2) | 3 boids: 1054 s against 3.53 s, about 300 times |
| LLM ant colony against classic, same paper | Best path chosen 100% against 72.8%, at 54 s against 0.33 s per trial |
| Authors' verdict | LLM swarms "are not yet ready to replace traditional swarms" in real-world use |
| Dropout, MPT | At 90% dropout, 12 agents scored about 33 and 3 agents about 19 |

An LLM actor is small only next to a bigger LLM. Next to a coded rule it is heavy. Where a rule in code can do the move, I use code.

## 7. When I would try one (my reasoning)

- Many similar, independent tasks, where losing some work is acceptable.
- A cheap automatic check per task.
- Hard limits in the frame: permissions, budget, step count, a stop condition.
- My General Agents are heavy and few, so for them a [team](07_Team_Of_Agents.md) or a [coordinator tree](06_Leader_Coordinator_Worker.md) fits first.

## Cautions

- The decentralized results come from 2026 preprints on games, benchmarks and simulations, with trained policies. A prompt alone does not reproduce them.
- DecArena reports that three adversarial agents cut success from 53.7% to 3.2% (from a summary of the paper).

## Summary

Swarm and team differ most in replaceability and in who picks the actor. Small replaceable actors are a good picture of a swarm. The word is also used for orchestrated fan-outs and for handoff chains, so I ask for the mechanism before I accept the name.

## Open questions

- Do I have any workload with many similar tasks and a cheap check?
- What stops a swarm of mine: a budget, a quorum or a done test?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A swarm has no lead agent, is not yet common in production and may grow | Lecture-specific | S02E04 lesson, "Swarm" | 2026-12-03 |
| 2 | Swarm robotics: many simple agents, local interaction, no central entity | Agrees | [Survey](https://arxiv.org/html/2101.00671v1) quoting the definition and Beni. The original Şahin paper was not read | 2026-12-03 |
| 3 | Kimi's swarm runs up to 300 sub-agents under an orchestrator | Agrees, vendor claim | [Kimi help](https://www.kimi.com/help/agent/agent-swarm). May age | 2026-12-03 |
| 4 | LangGraph swarm hands control between agents, one active | Agrees | [Reference](https://reference.langchain.com/python/langgraph-swarm), search summary. Verify before presenting | 2026-12-03 |
| 5 | Auction-based small-model swarms beat round-robin | Agrees, preprint | [arXiv 2610.22322](https://arxiv.org/abs/2610.22322), partly read | 2026-12-03 |
| 6 | Waggle's shared local rule works at 64 agents on 4B models | Agrees, preprint | [arXiv 2609.34136](https://arxiv.org/abs/2609.34136), partly read | 2026-12-03 |
| 7 | Decentralized routing stays below central access | Unverified | [arXiv 2611.15521](https://arxiv.org/abs/2611.15521), numbers from a summary. Verify before presenting | 2026-12-03 |
| 8 | LLM boids cost about 300 times the computation of classic boids | Agrees | [arXiv 2506.14496v2](https://arxiv.org/html/2506.14496v2) | 2026-12-03 |
| 9 | Small models make a swarm | Differs in part | Classic definitions ask for simple agents; products named swarm differ, rows 3 and 4 | 2026-12-03 |

## Sources

Read: the pages linked in the table and the S02E04 lesson. My own reasoning: the replaceability test, the comparison table, the choice in section 7.
