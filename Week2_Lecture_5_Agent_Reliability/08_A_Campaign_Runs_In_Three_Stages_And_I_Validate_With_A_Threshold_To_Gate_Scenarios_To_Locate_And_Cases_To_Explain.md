# 08. An evaluation campaign runs in three stages, and I validate with a threshold to gate, scenarios to locate and cases to explain

> Prepare so a broken tool is never scored, run each case a few times for both versions, and judge the result at three levels: a gate for the decision, scenarios for where, cases for why.

Related: [09 Flaky cases](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [01 G-Eval and the metrics around it](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [W2L1 16 Behaviour evals after every change](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [10 Four code checks per tool call](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) · [14 Replay as evidence](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) · [17 What an eval is](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) · [12 Sandbox for Code Mode](12_Sandbox_Code_Mode.md)

Source: S02E05 lesson and transcript (fresh start per case, repeated runs, `pass^k`, scenario grid, deterministic checks first), the error-bar paper, Phoenix docs. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Campaign | One full evaluation of a candidate against a baseline | Eval run set | A single run |
| Frozen dataset | Cases and rubric that do not change during the campaign | Golden set | A set rebuilt from traces |
| Preflight canary | A few known-outcome cases and calls that prove the agent, tools, MCP servers, judge and tracing work | Smoke test | A live canary on users |
| Invalid run | A run where errors or outages, not behavior, caused the failures | Broken run | A failed case |
| Repeats (k) | How many times each case runs per version | Trials | More cases |
| `pass^k` | A case counts only if all k repeats succeed | Reliability metric | The average of k tries |
| Scenario | A group of cases that test one behavior, such as "follow-up in a later session" | Test category | One case |
| Absolute threshold | A fixed bar, such as correctness at least 0.8 | Quality bar | A comparison with the baseline |
| Margin | The loss I accept against the baseline, per criterion | Non-inferiority margin | The threshold |
| Must-pass case | A case that must pass every repeat, such as a security refusal | Zero-tolerance case | An ordinary case |
| Flip | A case that changed between pass and fail | Regression or fix | A score change |
| Paired difference | Candidate score minus baseline score on the same case | Per-case delta | A difference of averages |
| Confidence interval | Range around a difference that likely holds the true change | Interval | A guarantee |
| Phoenix | Arize Phoenix, an open-source tracing and evaluation tool | Observability tool | A model |
| Bootstrap | Resampling the cases many times to get an interval for a score | Bootstrap interval | A training step |

## 1. The problem

My campaign mixes preparation, running and judging in one report. **What happens at each stage, how many runs per case, and how do I decide: case by case, scenario by scenario, or against a threshold?**

## 2. Stage 1: prepare the campaign start

```mermaid
flowchart TD
    A["Freeze: dataset version, case ids, rubric, judge model"] --> B["Record versions: model, prompt, tools,<br/>MCP servers, agent build, baseline run id"]
    B --> C["Preflight canary: every part answers,<br/>a known-good and a known-bad case behave"]
    C --> D{"All checks pass?"}
    D -- "No" --> F["Stop: fix, rerun the canary"]
    D -- "Yes" --> E["Choose k, case count, margin per criterion"]
    E --> G["Start the campaign"]
    style F fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

The canary lists each tool and MCP server and makes one known-good call, pings the judge and checks that its scores parse, and checks that a trace reaches Phoenix. The known-bad case proves the eval can fail. Without this stage, an outage scores as an agent regression.

## 3. Stage 2: run and compare

```mermaid
flowchart TD
    A["Frozen cases"] --> B["Per case: reset to a fresh state"]
    B --> C["Baseline: k runs"]
    B --> D["Candidate: k runs"]
    C --> E["Trace every run: tool calls, answers, final state"]
    D --> E
    E --> F["Code checks first, then judge per criterion"]
    F --> G["Table: case, criterion, version, repeat,<br/>score, cost, steps, error"]
    G --> H["Per case: mean over repeats, pass^k, paired difference"]
```

**How many runs per case.** It follows the case count and the stakes: 5 at 100 cases or fewer and for must-pass cases, 3 above 100, 1 or 2 above about 1,000. The table and the reasoning are in [07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md). The bill is cases × k × 2 versions of agent runs plus runs × criteria judge calls: 100 cases, k = 5 and four criteria give 1,000 agent runs and 4,000 judge calls (my arithmetic).

## 4. Stage 3: validate the results

```mermaid
flowchart TD
    A["Table from stage 2"] --> V{"Run valid? Errors below my share"}
    V -- "No" --> X["Stop: invalid run, fix the cause"]
    V -- "Yes" --> T["Threshold view: paired difference per criterion,<br/>interval against the margin"]
    V -- "Yes" --> S["Scenario view: group the cases,<br/>compare each group"]
    V -- "Yes" --> K["Case view: list the flips, read their traces"]
    V -- "Yes" --> M["Must-pass cases: any failure blocks"]
    T --> G["Decision: ship, investigate or block"]
    S --> G
    K --> G
    M --> G
    style X fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
    style M fill:#d44,stroke:#d44,color:#fff
```

| View | Question | Strength | Weakness |
|---|---|---|---|
| Threshold | May I ship | One clear decision | An average hides a scenario falling or a case breaking. Without an interval, noise decides |
| Scenario | Where did it move | Shows a weak behavior, such as follow-ups after a rename | Few cases per scenario give a wide interval |
| Case | Why did it move | Traces show the cause: agent, tool, judge or a bad case | Slow, so I read flips only |

**My rule.** The threshold gates, scenarios locate and cases explain. An absolute bar says whether the candidate is good enough, and a margin against the baseline says whether it got worse. I use both per criterion, with the lower end of the interval compared to the margin. Must-pass cases get no tolerance, in the lecturer's spirit of rerunning security cases after every change. A bare above-or-below check on one average is the weakest option.

## Summary

- A campaign runs in three stages: prepare with a canary, run and compare, validate.
- I gate on a threshold, locate by scenario and explain by case.

## Cautions

- A scenario with few cases proves little. I read its flips, not only its interval.
- Passing the canary does not prove the cases are hard. The lecturer's "too easy" eval scored 100% on copied file names.

## Open questions

- What error share makes a run invalid for me?
- Which of my cases are must-pass, and which scenarios group the rest?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Fresh start per case, repeats, `pass^k`, scenario grid, code checks first, full trajectory | **Lecture-specific** | S02E05 lesson and transcript | 2026-12-06 |
| 2 | `pass^k`: success on every one of k trials | **Agrees** with [01](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) | [tau-bench](https://arxiv.org/abs/2406.12045) | 2026-12-06 |
| 3 | Paired and clustered SE, repeats cut only within-case variance | **Agrees**, HTML read, last part through a summary | [arXiv 2411.00640](https://arxiv.org/abs/2411.00640) | 2026-12-06 |
| 4 | Phoenix repetitions and a baseline compare view with deltas | **Agrees** for the pages read | [Repetitions](https://arize.com/docs/phoenix/datasets-and-experiments/how-to-experiments/repetitions) | 2026-12-06 |
| 5 | Paired bootstrap interval | **Unverified**: one article, thin reasoning | [MLflow](https://mlflow.org/articles/ab-testing-prompts/) | 2026-12-06 |
| 6 | Margin plus threshold, scenario view, must-pass rule, invalid-run share | **Unverified**: my design | none | 2026-12-06 |
| 7 | Preflight canary | **Unverified**: my design, no standard source found | none | 2026-12-06 |

## Sources

- S02E05 lesson and transcript, the pages in the table above. My own reasoning: the three stages, the canary contents, the k table, the cost arithmetic and the validation rule.
