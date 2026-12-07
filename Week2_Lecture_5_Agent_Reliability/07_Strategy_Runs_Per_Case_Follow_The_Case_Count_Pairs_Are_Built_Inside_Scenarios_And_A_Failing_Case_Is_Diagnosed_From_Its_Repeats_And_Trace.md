# 07. Runs per case follow the case count, pairs are built inside scenarios, and a failing case is diagnosed from its repeats and its trace

> The strategy for a change comparison: choose k from the number of cases and the stakes, pair cases by version and by condition inside each scenario, and read a failing case from its pattern across repeats and the first step where traces differ.

Related: [09 Flaky cases](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [01 G-Eval and the metrics around it](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [W2L1 16 Behaviour evals after every change](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [14 Replay as evidence](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) · [17 What an eval is](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md)

Source: S02E05 lesson and transcript (the broken-zipper case, repeated runs, the scenario grid), the error-bar paper, Phoenix docs. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Case | One input, its fresh starting state and the expected result | Test case | A scenario |
| Scenario | A group of cases that test one behavior | Test category | One case |
| Repeats (k) | How many times each case runs per version | Trials | More cases |
| Version pair | The same case run on the baseline and on the candidate | Paired comparison | Two averages |
| Condition pair | The same case under two conditions, such as a normal and a changed environment | Matched pair, counterfactual | A version pair |
| Flaky case | A case that passes some repeats and fails others | Unstable case | A regression |
| Deterministic failure | A case that fails every repeat | Hard failure | Bad luck |
| Trace | The recorded model calls, tool inputs and results of one run | Run log | The final answer |
| First divergent step | The earliest step where a baseline trace and a candidate trace differ | Diff point | The step that looks wrong |
| Harness error | A timeout or outage that stops a run, not a behavior result | Infrastructure error | A failed case |
| Judge noise | The spread when the same saved output is judged twice | Judge variance | Model spread |
| Confidence interval | Range around a difference that likely holds the true change | Interval | A guarantee |
| Phoenix | Arize Phoenix, an open-source tracing and evaluation tool | Observability tool | A model |
| pass^k | The share of cases that pass on all k repeats | All-k pass rate | pass@k |
| Bootstrap | Resampling the cases many times to get an interval for a score | Bootstrap interval | A training step |

## 1. The problem

I compare old and new runs. **Which strategy do I pick for the run count, how do I pair cases inside scenarios, and how do I find what is wrong inside one case?**

## 2. Choose the strategy

Repeats remove only the model's spread inside a case. With many cases that spread averages out, so cases buy more than repeats. The bill is cases × k × 2 versions of agent runs, plus runs × criteria judge calls. All rows are my design.

| Cases | k | What I may claim | What I do |
|---|---|---|---|
| Under 30 | 5 | Nothing about averages. Only large changes show | Read every case and every flip |
| 30 to 100 | 5 | A change if the paired interval clears zero | Paired difference with a bootstrap interval, grouped by conversation |
| Over 100 | 3 | The same, plus per-scenario views where a scenario has about 10 cases or more | The default: three runs per case |
| Over about 1,000 | 1 or 2 | Small changes, the paper's rule of thumb is 1,000 questions for a 3-point effect under its assumptions | Spend on cases, not repeats |
| Must-pass cases | 5 | Zero failures | Any failure blocks, at any case count |
| Preflight canary | 1 | The harness works | Not a behavior result |

To see a change d when per-case differences have spread s, I need about 7.84 × s² / d² cases at 80% power and 95% confidence. For scores from 0 to 1, s = 0.3 and d = 0.05, that is about 280 (my derivation).

## 3. Pairs inside scenarios

Two pairings answer different questions. A **version pair** runs the same case on baseline and candidate and asks if the change helped. A **condition pair** runs the same case in a normal and a changed state and asks if the behavior survives the change. The lecturer's grid crosses four behaviors with five environment states: normal, notes renamed, notes empty, tool timeout, stale memory.

```mermaid
flowchart TD
    S["Scenario: follow-up in a later session"] --> N["Case, normal state"]
    S --> R["Case, notes renamed"]
    N --> NB["Baseline, k runs"]
    N --> NC["Candidate, k runs"]
    R --> RB["Baseline, k runs"]
    R --> RC["Candidate, k runs"]
    NB --> V1["Version delta, normal"]
    NC --> V1
    RB --> V2["Version delta, renamed"]
    RC --> V2
    V1 --> G["Condition gap: does the fix survive the change?"]
    V2 --> G
    style G fill:#2a7,stroke:#2a7,color:#fff
```

**How I run them:**
- Same case id, same fresh state, same rubric and the same judge for both versions.
- A pair id on every row, so a result joins back to its twin.
- One factor differs per condition pair, or I cannot tell the cause.
- Baseline and candidate runs interleaved in one time window, so an endpoint change in the middle does not look like my change.

| Pattern | Reading |
|---|---|
| Normal improves, renamed does not | A partial fix. The scenario stays open |
| Both improve | The fix holds under that change |
| Normal holds, renamed gets worse | The change broke handling of that state |

## 4. Identify the problem inside a case

```mermaid
flowchart TD
    A["Case failed or flipped"] --> B{"Result across the k repeats"}
    B -- "Error or timeout" --> H["Harness error: fix, rerun, do not score"]
    B -- "Fails every repeat" --> C["Deterministic failure"]
    B -- "Fails some repeats" --> D["Flaky case"]
    C --> F["Find the first divergent step against the baseline trace"]
    D --> F
    F --> G{"What differs there?"}
    G --> G1["Tool input: a fact was dropped"]
    G --> G2["Tool result: the tool or service returned wrong data"]
    G --> G3["Plan or tool choice"]
    G --> G4["Same trace, different score: judge or rubric"]
    style H fill:#d44,stroke:#d44,color:#fff
```

| Across versions and repeats | Meaning | Action |
|---|---|---|
| Baseline passes k of k, candidate fails k of k | Deterministic regression | Diff the traces |
| Baseline passes k of k, candidate fails some | Reliability dropped | Compare a failing and a passing repeat |
| Both fail some, similar failure rate | Unchanged flakiness | Not my change, but a weak spot |
| Both fail some, candidate rate higher (1 of 5 vs 4 of 5) | Reliability dropped | Compare the rates with their interval, then read a failing repeat |
| Same output, scores move on a judge rerun | Judge noise | Fix the rubric or the judge, see [03](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) |
| Passes every time, but the case copies file names | A case too easy | Rebuild the case from real phrasing |

**The lecturer's case.** A customer asks for a larger jacket and, in turn two, mentions a broken zipper. Policy says a quality review, but the store holds an exchange. The code checks fail and say what. The trace says why: the tool's request id in turn two equals the id from turn one, so it reused the earlier proposal without checking the new message. He saves the input with each proposal and declines the old one when the input changes. Rerun three times: all failed before, all passed after. He then checks the cases that already worked and tracks latency, tokens and tool calls, which dropped.

## 5. How it improves my framework

| Today | With this note |
|---|---|
| The same k for every set | k follows the case count and the stakes |
| Cases compared only by version | Version pairs and condition pairs inside scenarios |
| A fail is read from the final answer | The first divergent step and the pattern across repeats |
| A flaky pass hides a reliability drop | `pass^k` per version beside the mean |

## Summary

- Runs per case follow the case count: 5 up to 100 cases and for must-pass cases, 3 above 100, 1 or 2 above about 1,000.
- Pairs are built inside scenarios, and a failing case is read from its repeats and its first divergent step.

## Cautions

- After a ship decision, shadow runs and a small live canary add live evidence. The guidance is vendor-written.
- Phoenix shows repetitions and a baseline compare view with deltas, and the pages I read give no interval. I compute it from exported results and verify the export call.

## Open questions

- How many cases does each of my scenarios hold, and is it enough for a scenario view?
- Which environment states do I perturb first?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Broken-zipper case: state checks, trace, request id, three runs before and after, regression check, lower latency, tokens and tool calls | **Lecture-specific** | S02E05 transcript | 2026-12-06 |
| 2 | Grid of behaviors and environment states, repeats from a fresh start | **Lecture-specific**, example values | S02E05 lesson | 2026-12-06 |
| 3 | Paired and clustered SE, repeats cut within-case variance only, power formula, 1,000-question rule under its assumptions | **Agrees**, HTML read, last part through a summary | [arXiv 2411.00640](https://arxiv.org/abs/2411.00640) | 2026-12-06 |
| 4 | Phoenix repetitions, baseline compare view, deltas, no interval | **Agrees** for the pages read | [Repetitions](https://arize.com/docs/phoenix/datasets-and-experiments/how-to-experiments/repetitions), [Compare](https://arize.com/docs/phoenix/release-notes/11-2026/11-25-2026-two-lane-experiment-compare) | 2026-12-06 |
| 5 | k by case count, condition pairs, interleaving, repeat-pattern table, first divergent step | **Unverified**: my design | none | 2026-12-06 |
| 6 | The 7.84 reduction of the power formula | **Unverified**: my derivation | the paper's formula | 2026-12-06 |
| 7 | Shadow and live canary sequence | **Unverified**: vendor posts | [Arize shadow testing](https://arize.com/glossary/shadow-testing-llms-agents/) | 2026-12-06 |

## Sources

- S02E05 lesson and transcript, the pages in the table above. My own reasoning: the k table, the pairing design, the diagnosis flow and the sample-size reduction.
