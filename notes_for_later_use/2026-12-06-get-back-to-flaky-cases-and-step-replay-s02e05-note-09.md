# Get back to flaky cases and step replay

Date: 2026-12-06
Topic: Flaky cases. Note 09 splits a flaky case into five causes, finds the first divergent step with a same-context test, and treats the model's own explanation as a hypothesis to test by replay
Lecture: S02E05 Agent Reliability, part "Observability" (time travel, ask the model why) and "Evals" (repeated runs)

Related: [W2L5 09 Flaky cases](../Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [W2L5 03 Jev as a first-stage judge](../Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [Reminders index](README.md)

I want to come back to this and try it on one real flaky case. Pick a case that passes some repeats, align a failing and a passing trace, and find the first step that differs. Check whether the context at that step is identical. If it is, record that step's exact request, replay it five times as recorded, ask the model why, then replay five times with one edit and compare the counts. Check whether my Azure judge deployment accepts `seed` and returns a fingerprint, and whether Phoenix can keep the exact request of every step.

```mermaid
flowchart LR
    F["Flaky case"] --> A["Align a failing and a passing trace"]
    A --> D{"Same context at the first differing step?"}
    D --> R["Replay 5 times as recorded"]
    R --> W["Ask why, keep a hypothesis"]
    W --> E["Replay 5 times with one edit"]
    E --> C["Compare counts"]
    style D fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L5 09 Flaky cases](../Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) | Five causes, the divergent-step flow, the symptom table, the management policy |
| [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) | The diagnosis flow for a failing case and the repeat-pattern table |
| [W2L5 03 Jev as a first-stage judge](../Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) | Judge noise and agreement checks |

Open: how many replays are enough for a step, and whether a recorded trace may leave my network for a replay.
