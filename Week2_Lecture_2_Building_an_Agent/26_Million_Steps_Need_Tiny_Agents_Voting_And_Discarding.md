# 26. A million steps without error came from tiny one-step agents, voting and discarding bad answers, on a task whose strategy was already written down

> MAKER solved a 1,048,575-step Towers of Hanoi by giving each model call one move, sampling until one answer led by 3 votes and throwing away malformed answers; I take these mechanics for long, repetitive, exactly checkable work, not as proof that an agent can run a million steps of open work.

Related: [22 Long-horizon runs](22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [20 Repair tool calls before a step](20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) · [24 pi-durable](24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) · [W2L1 03 Agent loop, limits and recovery](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) · [W2L4 09 Open-ended problems](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [W2L4 20 Loop counter and outside check](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) · [W2L4 21 Control per step and replanning](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md)

Source: [Solving a Million-Step LLM Task with Zero Errors](https://arxiv.org/html/2511.09030) (Meyerson and others, Cognizant AI Lab, v1, 2025-11-12), which came up in the S02E04 A2A lecture. Sections 1 to 6 and appendices E and F read on 2026-12-04; appendices A to D mostly not read, apart from the parsers in appendix C.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| MAKER | The paper's system: tiny steps, voting, red flags | - | A single long-running agent |
| Microagent | One model call that does exactly one step | A map step, a stateless worker | A subagent with tools and a long task |
| Maximal decomposition | One step per agent | MAD in the paper | Splitting into a few big subtasks |
| First-to-ahead-by-k | Sample until one answer leads all others by k votes | Sequential voting | Majority of a fixed number |
| Red flag | A sign the answer is unreliable: too long or badly formatted. It is discarded | Rejection sampling | Repairing the answer |
| Correlated error | Several samples wrong in the same way | Systematic error | Random slips |
| Long-horizon execution | Very many dependent steps | - | Durability across crashes |

## 1. The problem

A single agent that must take a million dependent steps will fail. **How did the paper reach zero errors, and what can my harness take from it?**

## 2. The task, and what was given

| Point | Fact (paper section) |
|---|---|
| Task | Towers of Hanoi, 20 disks, so 2^20 − 1 = 1,048,575 moves (2.3, 4) |
| Strategy | "the overall strategy is provided in the prompt for each agent" (4.1). The paper tests execution, not insight |
| Input of a microagent | Current disk state and the previous move (4.1) |
| Output | `move` and `next_state` in a fixed format (4.1) |
| Result | "the full system solved the problem perfectly" (4.4) |
| Model | gpt-4.1-mini, temperature 0 for the first sample, 0.1 for the rest (4.4) |
| Cost | $3.5K is a projection (figure 6); I found no measured total, call count or run time |

A few lines of ordinary code solve this puzzle. **The value is the method for making unreliable calls reliable, not the solution.**

## 3. The mechanism

```mermaid
flowchart TB
    S["State and previous action"] --> C["Sample one answer"]
    C --> F{"Too long or<br/>bad format?"}
    F -->|"yes: discard"| C
    F -->|"no"| V["Parse move and next state,<br/>count the vote"]
    V --> K{"One answer ahead<br/>by k votes?"}
    K -->|"no"| C
    K -->|"yes"| A["Apply it, pass the new state on"]
    A --> S
    style F fill:#d44,stroke:#d44,color:#fff
    style K fill:#d44,stroke:#d44,color:#fff
    style A fill:#2a7,stroke:#2a7,color:#fff
```

| Part | How | Evidence |
|---|---|---|
| Decomposition | Small context per call keeps per-step reliability | 3.1 |
| Voting | The parsed move and next state must match exactly, so different wording gives the same vote; samples of one step can run in parallel; the final run used k = 3 | 3.2, 4.4, algorithm 3, appendix C |
| Red flags | A 750-token cap and a strict parser; flagged answers are resampled, not repaired | 3.3, 4.4 |
| Why discard | Error rose to about 10% past roughly 700 response tokens; a repairing parser had more cases where both first votes were wrong | 4.5, figure 9 |
| Scaling | With MAD, expected cost grows as s·ln s in the number of steps s | 3.2, equation 18 |
| Hard steps | A few steps had much higher error for no visible reason; one needed 18 rounds | 5, figure 11 |

## 4. Why voting changes the result (my calculation)

With the paper's per-step error of 0.22% for the chosen model, and independent errors with one competing wrong answer (equation 9):

| Setup | Chance of a wrong step | Expected wrong steps in 1,048,575 | Chance of a clean run |
|---|---|---|---|
| One sample | 0.22% | about 2,300 | about zero |
| Ahead by 2 | about 0.0005% | about 5 | under 1% |
| Ahead by 3 | about 0.000001% | about 0.01 | about 99% |

**The table holds only for independent errors.** If the model is reliably wrong on a step, voting agrees on the wrong answer. The paper calls decorrelation "an open foundational problem" (5).

## 5. Choosing the model (paper, figure 6, projected at 95% success)

| Model | Per-step error | k | Projected cost |
|---|---|---|---|
| gpt-4.1-mini, temperature 0.1 (chosen) | 0.22% | 3 | $3.5K |
| o3-mini, low | 0.18% | 3 | $9.4K |
| gpt-oss-20B | 3.6% | 6 | $1.7K |
| haiku-4.5 | 18% | 12 | $71.2K |

These are figures for this puzzle in late 2025, not a ranking. The cheapest projection lost to API reliability (4.3, 4.4).

## 6. What I take into my harness (my reasoning)

| Insight | In my harness | Where it does not fit |
|---|---|---|
| Code first | If the rule is known, I write the code and use no model | - |
| One step, minimal state | Each call gets the state and the last action, not the history | Steps that need the whole picture |
| Typed state hand-off | The next state is a checked structure | Free prose results |
| Discard suspicious output | Length cap and strict parser before accepting | A cheap syntax slip I can fix safely, see [20](20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) |
| Vote on risky steps | Only where an answer parses into a value that compares exactly | Code and prose, which rarely parse into comparable values |
| Measure before building | Sample thousands of representative steps, hard ones included, and pick k and model from the upper bound on the error rate. Zero errors in 300 samples still allows about 1%, where ahead-by-3 finishes 1M steps cleanly about one time in three | A short run, where a small sample is enough |
| Prefer a verifier when one exists | Tests or a rule beat voting, see [W2L4 20](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) | No checkable result |
| Add durability separately | Checkpoints and safe replay, see [24](24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) | - |

Fitting work: migrating many records, converting many files by one rule that needs reading, long lists of independent checks. A coding task that needs design decisions does not fit.

## Cautions

- One task family in the main result, from one lab. I found no independent replication in my search.
- At least k samples per step multiply calls and cost.
- I ran nothing.

## Summary

Make each step tiny, give it only the state, reject bad-looking answers, vote until one leads, and measure the error rate first. This makes execution reliable where the plan is known and answers compare exactly. On each step the right answer must also be more likely than any single wrong one, and samples must not share errors: a wrong answer the model keeps repeating wins the vote.

```mermaid
flowchart LR
    K["Known plan, comparable answers"] --> T["Tiny step, minimal state"]
    T --> F{"Suspicious answer?"}
    F -->|"yes: discard"| T
    F -->|"no"| V{"Ahead by k votes?"}
    V -->|"no: sample again"| T
    V -->|"yes"| N["Next state"]
    E["Shared errors"] -.->|"voting cannot fix"| V
    style V fill:#d44,stroke:#d44,color:#fff
    style N fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my long tasks has steps with exactly comparable answers?
- How correlated are my model's errors, and would a second model family lower that?
- What stands in for voting in a coding task?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | An agent system passed over a million steps with zero errors | Agrees, as the authors' report, with the strategy given, on one puzzle; no replication found | [Paper](https://arxiv.org/html/2511.09030) 4.1, 4.4. Verify before presenting | 2026-12-04 |
| 2 | Voting plus red flags makes it possible | Agrees, for this task | Same, 3.2, 3.3, 4.5 | 2026-12-04 |
| 3 | The method transfers to coding or open-ended work | Unverified | Not tested; appendix F has only preliminary multiplication results | 2026-12-04 |
| 4 | Errors are independent enough for voting | Differs in part | Two runs on 10,000 sampled steps shared no errors (4.3), yet some steps are much harder (5) | 2026-12-04 |
| 5 | Model error rates, k and projected prices in section 5 | Agrees, as projections for this experiment: the 20-disk run at t = 0.95, late 2025, not measured bills | [Paper](https://arxiv.org/html/2511.09030) figure 6(b) | 2026-12-04 |
| 6 | The final run capped answers at 750 tokens; error rose to about 10% past roughly 700 response tokens; cost grows as s ln s; one hard step needed 18 rounds | Agrees, as the authors' report | [Paper](https://arxiv.org/html/2511.09030) 3.2, 4.4, figures 9 and 11 | 2026-12-04 |

## Sources

Read: the [paper](https://arxiv.org/html/2511.09030) as stated above. My own reasoning: the section 4 table, section 6, the fitting work and the cautions beyond the paper.
