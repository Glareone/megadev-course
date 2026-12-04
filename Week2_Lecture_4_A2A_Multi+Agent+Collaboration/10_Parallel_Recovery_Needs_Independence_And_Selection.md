# 10. A parallel agent rescues a run only if it stays independent of the error and the lead selects by check instead of merging

> In the lesson's timeline one agent recovers and the final result is still wrong, because the lead takes the bad paths too. Parallel execution helps against errors and loops when the paths differ, share only checked facts and are chosen by a check. Retrying the same context mostly repeats the fault.

Related: [09 Open-ended problems need a checkable answer](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [08 Swarm](08_Swarm.md) · [07 Team of agents](07_Team_Of_Agents.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [W2L1 03 Agent loop, stop limits, recovery](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [16 Several pods need shared state](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md) · [20 Loop counter and outside check](20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md)

Source: S02E04 lesson, "errors can propagate across agents", with figure 8, checked against papers and a vendor post on 2026-12-03. My reading: running several agents on one problem is also a way out when some of them fail or loop.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Error propagation | A wrong step enters the input of later steps or other agents | Cascade, contagion | A crash that is visible at once |
| Latent error | A wrong value that looks valid | Semantic fault | A tool error with a message |
| Recovery | A path reaches a correct state after receiving or making an error | Self-correction | Retry |
| Re-grounding | Giving a later step the original problem or a trusted value again | Re-derivation | Passing the whole transcript |
| Selection | The lead takes the paths that pass a check and drops the rest | Best-of-N | Merging or averaging |
| Loop | The agent repeats a failing action | Repetition | A long task that progresses |

## 1. The problem

My idea: parallel agents on one problem both produce a result and get me past a failure. **When is that true, and what does a lead have to do?**

## 2. What the figure says

![A timeline of a lead agent and agents A, B and C. Agent A makes an error. Its later steps and agent B's steps after A's handoff are affected. Agent C receives the bad output and recovers. The lead's final result is still affected.](img/agent-parallel-execution-recovery.png)

The lesson: "errors can propagate across agents. We need to pay special attention to the quality of the system, including error handling and reporting, and provide recovery paths."

| What happens | What it teaches |
|---|---|
| A errs, and A's later steps carry it | One bad step spoils its own path |
| B takes A's output and turns bad | A handoff spreads the error |
| C receives the bad output and recovers | A path can resist it |
| **The lead's result is still bad** | One recovery does not save a merge |

- **Important:** the last box. **Not important:** three agents and the number of steps.

## 3. What the studies found

| Finding | Evidence | Limit |
|---|---|---|
| Errors spread along handoffs | [From Spark to Fire](https://arxiv.org/abs/2603.04474): one seeded false notice infected the final output fully in five of six frameworks. A layer that traces claims and rolls back prevented it in at least 89% of runs | Small samples, error injected at the start |
| Retry does not fix a latent error | [OrchestraBench](https://arxiv.org/abs/2608.05263): retry "reproduces the fault". Latent recovery 0.08 under fixed and retry policies, 0.83 for a router that was given a trusted upstream value. Tool errors recovered fully | One agent simulating the roles, Claude only |
| Give the step its source again | [Re-derivability](https://arxiv.org/abs/2609.32802): accuracy under a fault rose by 0.23 to 0.39 on four open models when later stages got the original problem | One math task family |
| A reviewer needs something to check against | Same paper: a reviewer without grounding did not help | Differs from the next row in setup |
| Challengers and inspectors recover loss | [Huang et al.](https://arxiv.org/abs/2408.00989): added agents that challenge or inspect recovered up to 96.4% of lost performance | Older models, injected errors |
| A central check contains errors | [Google](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/): amplification 17.2x for independent agents, 4.4x with an orchestrator | One level tested |

## 4. Loops: a fresh start is not enough

| Finding | Evidence |
|---|---|
| Deleting the failed step and restarting restores the context that caused it, and repeated worst | [Feedback That Backfires](https://arxiv.org/abs/2608.23651), small models, greedy decoding |
| Banning the failed action and abstracting history cut loops from 29% to 4% | Same paper, summary of one 0.5B model |
| A failed attempt left in context raises later errors, so in theory a clean restart wins | [Why Retrying Fails](https://arxiv.org/abs/2605.08563), a model, not an agent experiment |
| Restart with notes from earlier tries scored below simply continuing on one benchmark (70.8 against 78.7). Rewinding context and environment together scored 83.1 | [AgentRewind](https://arxiv.org/abs/2608.14380) |
| Cleaning the history while the world still holds the error can be worse than no edit | [Pakhomov and others](https://arxiv.org/abs/2611.14654), abstract |
| 16 agents on one task hit the same bug and overwrote each other | [C compiler](07_Team_Of_Agents.md#31-anthropics-c-compiler-no-orchestrator-no-messages) |

The papers measure different things and do not settle restart against continue. They agree on one point: running the same thing again from the same place is a poor escape.

## 5. How I would build it (my reasoning)

```mermaid
flowchart TB
    L["Failure repeats or a check fails"] --> W["Reset or reconcile the world state"]
    W --> F["Start paths that differ: hint, model, tool or split"]
    F --> P["Each gets the original problem, verified facts, and what failed as a banned move"]
    P --> I["Paths stay apart until checked"]
    I --> V{"Check each path"}
    V -->|"passes"| S["Lead selects it, drops the rest"]
    V -->|"all fail the same way"| H["Split differently, or ask a person"]
    style V fill:#d44,stroke:#d44,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
```

| Rule | Bad case | Good case |
|---|---|---|
| Differ | Five copies of one prompt fail together | Different hints, models or sub-problems |
| Share checked facts only | B reads A's raw output | B reads what passed a check, with its source |
| Select | The lead summarizes all three results | The lead takes the passing one |
| Re-ground | The step sees only the last message | The step sees the original task again |
| Fix the world | New context, half-written files remain | Revert files or record the true state |
| Bound it | Restart forever | A maximum number of rounds and a budget |

Two kinds of loop need different fixes: one agent repeating a step needs a banned move and a changed approach, and agents passing a mistake around need a cut in the sharing and a re-ground.

## Cautions

- Almost all numbers come from preprints on narrow tasks, some read in part.
- Without a check there is no selection, only another opinion. See [09](09_Open_Ended_Problems_Need_A_Checkable_Answer.md).
- More paths cost more tokens, and each can have side effects. Writes need isolation.

## Summary

Parallel paths are a recovery tool under four conditions: they differ, they stay apart until checked, the lead selects, and the world state is known. A retry from the same place is the weakest option.

## Open questions

- What is my check between steps where no test exists?
- Which is cheaper on my tasks: rewind and continue, or several fresh paths?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Errors propagate across agents and recovery paths are needed | Agrees | Lesson, and rows 2 and 3 | 2026-12-03 |
| 2 | A seeded error spreads to the final output in most tested frameworks | Agrees, preprint | [arXiv 2603.04474](https://arxiv.org/abs/2603.04474), partly summarized | 2026-12-03 |
| 3 | Retry reproduces latent faults; re-grounding recovers part | Agrees, preprints | [2608.05263](https://arxiv.org/abs/2608.05263), [2609.32802](https://arxiv.org/abs/2609.32802), partly summarized | 2026-12-03 |
| 4 | Inspectors recover up to 96.4% of lost performance | Agrees, narrow | [arXiv 2408.00989](https://arxiv.org/abs/2408.00989), partly read | 2026-12-03 |
| 5 | A restart from the same context raises repetition | Unverified beyond small models | [arXiv 2608.23651](https://arxiv.org/abs/2608.23651), rates from a summary. Verify before presenting | 2026-12-03 |
| 6 | Restart, continue and rewind results | Agrees in part | [2608.14380](https://arxiv.org/abs/2608.14380), [2605.08563](https://arxiv.org/abs/2605.08563), [2611.14654](https://arxiv.org/abs/2611.14654) abstract only | 2026-12-03 |
| 7 | Parallel agents get me past a failure | Differs without conditions | Figure 8 and section 4 | 2026-12-03 |
| 8 | Errors are amplified 17.2x by independent agents and 4.4x with an orchestrator | Agrees, vendor research | [Google Research](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/), 2026-01-28 | 2026-12-04 |

## Sources

Read: the pages linked in the tables and the S02E04 lesson. My own reasoning: the recovery design, the rules table and the two kinds of loop.
