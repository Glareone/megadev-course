# Get back to run strategy and campaigns

Date: 2026-12-06
Topic: Strategy and campaigns. Note 07 sets runs per case by case count, pairs cases by version and condition inside scenarios and diagnoses a failing case. Note 08 splits a campaign into prepare, run and compare, and validate
Lecture: S02E05 Agent Reliability, part "Evals" (baseline and fixed run, repeated runs, scenarios)

Related: [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [W2L5 08 Campaign stages](../Week2_Lecture_5_Agent_Reliability/08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [W2L5 03 Jev as a first-stage judge](../Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [W2L1 16 Behaviour evals](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [Reminders index](README.md)

I want to come back to this and apply it to one real campaign. Write the preflight canary first: one known-good and one known-bad case, a call per tool and MCP server, a judge ping and a trace check, so a broken part is fixed and not scored. Then count my cases and scenarios, set k from the table in note 07, and decide the margin per criterion and which cases are must-pass. Run the old and new versions, build one table by case id, and read the threshold, scenario and case views as note 08 describes. Check whether Phoenix gives me per-repeat scores for the interval, and what error share makes a run invalid.

```mermaid
flowchart LR
    C["Preflight canary"] --> K["Count cases, set k, margin, must-pass"]
    K --> R["Run baseline and candidate"]
    R --> T["One table by case id"]
    T --> V["Threshold, scenario and case views"]
    V --> D{"Does the interval clear my margin?"}
    style D fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L5 07 Strategy for a change comparison](../Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) | The k table, version and condition pairs, the diagnosis flow |
| [W2L5 08 Campaign stages](../Week2_Lecture_5_Agent_Reliability/08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) | Preflight canary, the three stages, the validation views |
| [W2L5 03 Jev as a first-stage judge](../Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) | Agreement checks against my labels |
| [W2L1 16 Behaviour evals](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) | Rerun after every change, the prompt-eval loop |

Open: the invalid-run error share, which cases are must-pass, and whether the Phoenix export keeps every repeat.
