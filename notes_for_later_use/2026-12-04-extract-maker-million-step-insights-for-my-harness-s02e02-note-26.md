# Take the million-step mechanics into my harness

Date: 2026-12-04
Topic: long-horizon execution. Note 26 says MAKER reached 1,048,575 steps without error with one-step agents, voting and discarding bad answers, on a puzzle whose strategy was given
Lecture: filed under S02E02 Building an agent, as it fits long-running agents; the paper came up in the S02E04 A2A lecture

Related: [W2L2 26 Million steps](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) · [W2L2 22 Long-horizon runs](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [W2L2 20 Repair tool calls](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) · [Reminders index](README.md)

I want to come back to this, learn more and decide what goes into my harness. Pick one long, repetitive task of mine with exactly comparable answers. Sample representative steps, thousands if I can afford it and hard ones included, and record the per-step error rate with its upper bound, the share of malformed or overlong answers and where errors repeat. Compare one sample, ahead-by-2 and ahead-by-3 voting on errors, calls and cost. Try discard against repair for malformed answers. Read the paper's appendices A to D for the derivations and prompts, and search again for replications or use on coding work.

```mermaid
flowchart LR
    T["Pick a repetitive task"] --> S["Sample steps, hard ones included"]
    S --> E["Error rate with upper bound"]
    E --> C{"One sample, ahead by 2, ahead by 3"}
    C --> M["Compare errors, calls, cost, discard against repair"]
    M --> D["Decide what enters my harness"]
    style C fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L2 26 Million steps](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) | Mechanism, voting arithmetic, model costs, insights for my harness |
| [W2L2 22 Long-horizon runs](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) | Concurrency, durability and watchers |
| [W2L2 20 Repair tool calls](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) | Repairing a bad call, the other side of discarding |
| [Paper](https://arxiv.org/html/2511.09030) | The source |

Open: which task qualifies, how correlated my errors are, and what replaces voting where answers are code or prose.
