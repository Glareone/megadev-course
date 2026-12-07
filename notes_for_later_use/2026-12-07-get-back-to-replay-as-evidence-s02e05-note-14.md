# Get back to replay as evidence

Date: 2026-12-07
Topic: Note 14. Replay is evidence only as a controlled experiment (one changed thing, a placebo edit, stubbed tools, counts), and the judge tells me what failed while replay tells me why
Lecture: S02E05 Agent Reliability, part "Observability" (time travel, ask the model why)

Related: [W2L5 14 Replay as evidence](../Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [W2L5 09 Flaky cases](../Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [Reminders index](README.md)

I want to come back to this and run the whole experiment on one real failing step. I replay the step as recorded, ask the model why with tools off, replay with the cause it names edited, and replay with a placebo edit that should change nothing. I count the outcome in each condition, fix the prompt or logic, rerun the whole case k times and keep it as a regression case. I also check whether Phoenix can export a span's request body so I can replay from my own script, whether my Azure deployment accepts `seed`, and which of my tools I must stub so a replay causes no side effect.

```mermaid
flowchart LR
    F["A failing step"] --> W["Ask why, tools off"]
    W --> A["Replay as recorded"]
    W --> B["Replay with the named cause edited"]
    W --> P["Replay with a placebo edit"]
    A --> C["Compare counts"]
    B --> C
    P --> C
    C --> R["Fix, rerun the case k times, keep a regression case"]
    style P fill:#2a7,stroke:#2a7,color:#fff
```

Who uses these approaches:

| Approach | Who uses it | Evidence |
|---|---|---|
| Step or span replay in a UI | Phoenix (Span Replay), Langfuse (playground rerun), LangGraph (replay and fork) | Product docs |
| History replay for recovery | Temporal. It reuses recorded results, so it is not a behaviour test | Temporal docs |
| Counterfactual replay for attributing a failure | Research only: Causal Agent Replay, ReplayRCA and a position paper | arXiv abstracts, 2026 |
| Ask why, then replay with an edit | The lecturer's step-replay example, 5 replays per side | The example repository |

How well founded it is:

- The tools document replay as debugging. I found no vendor page that presents it as an evaluation metric.
- The research is preprints from 2026 read as abstracts. Causal Agent Replay is validated on synthetic setups and ReplayRCA on one generated environment, so I treat it as promising and not established.
- The lecturer's example reports that the "why" answer blamed the instructions in 8 of 10 runs and the replays agreed. Those numbers are from its README and I did not re-run them.
- Judge-based attribution of the failing step is weak: 14.2% on Who&When.
- The placebo edit, the stubbed tools and the regression-case step are my synthesis.

Links to check when I get back:

| Link | What to check |
|---|---|
| [Causal Agent Replay 2606.08275](https://arxiv.org/abs/2606.08275), [ReplayRCA 2610.41025](https://arxiv.org/abs/2610.41025), [2611.05650](https://arxiv.org/abs/2611.05650) | The full texts, since only the abstracts were read |
| [Who&When 2505.00212](https://arxiv.org/abs/2505.00212) | The paper page, since the figures came from a search listing |
| [LangSmith playground](https://docs.langchain.com/langsmith/playground) | Whether a trace can be reopened and rerun (the page returned 404) |
| [Langfuse docs](https://langfuse.com/docs) | Whether experiments can be built from production traces |
| [Phoenix Span Replay](https://arize.com/docs/phoenix) | Whether tools or later steps rerun |
| [step-replay example](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) | The README, `trace.json` and the `ui` folder, which I did not read |

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L5 14 Replay as evidence](../Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) | Four meanings of replay, the tools, the figure, the papers, seven rules, the comparison with my judge |
| [W2L5 09 Flaky cases](../Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) | The divergent-step flow and the first version of the replay test |
| [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) | The k table for the full rerun |

Open: how many replays per condition are enough, and whether a recorded trace may leave my network for a replay.
