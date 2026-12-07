# 17. An eval is target, dataset, cases, scorer and result, and a good one measures a whole category, so its score is evidence about cases I have not written

> Four lecture examples (a skill, an MCP tool, an agent, a benchmark) show what each eval measures and why its scorer fits. The goal I keep for every eval is generalization: a score that says something about the category, not only about the cases I wrote.

Related: [01 G-Eval and metrics](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md)

Source: S02E05 lesson (the five-part eval definition and the figure of four example evals), Anthropic's agent evals post and infrastructure-noise post, the lecturer's too-easy-eval example. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Eval | A repeatable test that runs a model or agent on defined cases and scores the outputs | Evaluation | A one-off check |
| Target | What I evaluate: a skill, tool, MCP (Model Context Protocol) server, agent or multi-agent system, plus the environment, model and harness | System under test | The model alone |
| Harness | The code around the model that runs the loop, tools and context. An eval harness is separate: it runs the evals | Scaffold | The eval runner |
| Dataset | The collection of cases. The lecture's text also calls everything that goes into the context a dataset | Test set | The prompt |
| Case | One input with its expected result and optional limits: steps, budget, allowed tools, forbidden behavior | Task, golden | A scenario |
| Scorer | The check that decides success: a code check, a model-graded check or a metric | Grader | The result |
| Result | Pass or fail, score, reason, aggregates, side-by-side comparison | Outcome report | The environment's final state |
| pass@1, pass^k | pass@1: one run succeeds. pass^k: all k runs succeed | Reliability metric | Average score |
| recall@3 | The share of the relevant items that appear in the top 3 results. With one correct note per query it equals a top-3 hit rate | Recall at 3 | Precision |
| Saturated eval | An eval that nearly everything passes, so it shows no room to improve | Ceiling | A good eval |
| Generalization | The score is evidence about behavior on cases of the same category that I have not written | Coverage of a category | Memorizing the dataset |

## 1. The problem

Each lecture example fills the same five parts. **What does each one measure, why was that scorer chosen, and what makes a score trustworthy?**

## 2. The five parts

| Part | Lecture definition | My reading |
|---|---|---|
| Target | Skill, tool, MCP server, agent or multi-agent system, and the environment, model and harness | Anthropic says evaluating an agent means evaluating the harness and the model together |
| Dataset | Everything that goes into the context: system prompt, skills, history, tools, attachments | In the figure the dataset is a set of cases (30 transcripts, 60 queries). I use that meaning, and call the context "the setup" |
| Cases | Inputs and expected outputs, with optional limits on steps, budget, allowed tools, forbidden behavior | The limits make cost and safety part of the pass rule |
| Score | Deterministic checks, model-graded checks, quantitative metrics | Deterministic first. Schema validation, then application state, then keywords for something that must appear, then an LLM |
| Results | Pass or fail, score, reason, aggregates, side-by-side comparison | The reason matters most, since a bare number cannot be debugged |

## 3. The four examples

![Four example evals around a central label, what we test. Each is a chain of target, dataset, case, scorer and result. Skill meeting-summary: 30 transcripts, each with 2 decisions and 1 action item, scored by a checklist plus an LLM judge, result pass@1 92% and pass^3 78%. MCP tool search_notes: 60 queries on a fixed notes folder, the query Monday meeting expects the correct note in the top 3, scored by a code check recall@3, v1 gives 100% and is too easy because queries copy file names, v2 with real phrasing from traces gives 81%. Agent notes assistant: 25 multi-session scenarios in a simulated workspace, session 1 saves a note, the file is renamed, session 2 asks about it, scored by a tool-call sequence check plus an LLM judge on the answer, result pass^3 64%, 7.2 steps, $0.03 per case. Benchmark long-horizon tasks: 40 tasks of 20 or more steps, 3 models times 2 harnesses, scored by the final state of the workspace, pass^5 from 22% to 62%.](img/evals-four-examples.png)

```mermaid
flowchart LR
    T["Target"] --> D["Dataset"] --> C["Case"] --> S["Scorer"] --> R["Result"]
    T -.-> E1["skill: meeting-summary"]
    T -.-> E2["MCP tool: search_notes"]
    T -.-> E3["agent: notes assistant"]
    T -.-> E4["benchmark: long-horizon tasks"]
    style E2 fill:#d44,stroke:#d44,color:#fff
```

- **Important:** the five parts repeat for every target, the scorer changes with what the target can prove, and the v1 against v2 result.
- **Not important:** the exact percentages, counts and prices. They are examples.

| Eval | What it measures | Why this scorer | How it can lie | Reading of the numbers |
|---|---|---|---|---|
| Skill `meeting-summary`, 30 transcripts | Does the skill find every decision and each action item with its owner | A checklist covers the fixed facts, and a judge reads the wording | A checklist misses a wrong but plausible summary. The judge needs calibration against human labels | 92% on one run, 78% on three in a row: consistency is the weak part |
| MCP tool `search_notes`, 60 queries | Does search rank the right note in the top 3 | A code check is cheap and objective, because the answer is a known note | v1 queries copy file names, so any keyword match passes | v1 100% is saturated and shows no signal. v2 81% on real phrasing is the usable number |
| Agent `notes assistant`, 25 multi-session scenarios | Reliability over sessions in a changing workspace, and the cost of it | The tool-call sequence is checkable in code. A judge reads the final answer | Grading the path can punish a valid different route | pass^3 64%, 7.2 steps, $0.03 per case, so quality, length and price in one line |
| Benchmark, 40 tasks, 3 models x 2 harnesses | Which model and which harness handle 20-step tasks | The final state of the workspace is the outcome, whatever the path | 40 tasks is a small base, and a harness change moves the score | pass^5 from 22% to 62%, so the harness matters as much as the model |

## 4. The goal I keep: generalization

An eval answers "how will this behave on the next case of this kind?". A held-out score is evidence for that, only as good as the held-out set is representative, and never a guarantee. The lecture says to start with 10 to 20 well-chosen cases that are general enough to cover the whole category and not only the planned scenarios. The `search_notes` v1 is the failure case: it scored 100% on cases that told me nothing.

The lecture links a runnable example for it, [too-easy-eval](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/too-easy-eval). Six fixed policy notes are searched by two versions, title-only and text-aware, on two datasets: exact-title queries and natural user questions. Code scores all four combinations with no model and no paid API. The README says both versions find all six notes on title queries, so a perfect score on copied titles does not show that users can find the notes. I read the README and did not run the example.

```mermaid
flowchart TD
    N["Narrow cases: copy file names, one phrasing, one state"] --> H["High score"]
    H --> X["Score says nothing about the next case"]
    G["General cases: real phrasing, varied states, a held-out part"] --> L["Lower, honest score"]
    L --> P["Score is evidence about the category"]
    style X fill:#d44,stroke:#d44,color:#fff
    style P fill:#2a7,stroke:#2a7,color:#fff
```

| Habit | What it protects against |
|---|---|
| Write the category first ("find a note from how users ask"), then the cases | Cases that define the goal by accident |
| Take wording and failures from real traces ([15](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md)) | Queries that copy the answer |
| Vary wording and state inside each behavior ([16](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md)) | Passing one phrasing |
| Hold out a part of the cases and do not tune on it | Fixing the prompt until my cases pass |
| Report per behavior, not only one average | An average that hides a weak behavior |
| A 100% score triggers a harder dataset, not a celebration | A saturated eval |
| Anthropic's rule: a 0% score over many trials usually means a broken task | Blaming the agent for a broken case |

## 5. Reading the example numbers (my arithmetic on example values)

- **0.92 cubed is 0.78.** The skill's pass^3 equals what independent runs at 92% would give. That is a comparison, not a diagnosis. For example, of 100 cases run three times, 78 can pass every run, 20 fail once and 2 fail twice: that also gives 92% of runs and 78% pass^3, with all failures in 22 cases. Only the failure counts per case show where they sit.
- **The harness table.** Each model gains from harness 2: A +14, B +9, C +17 points. The model order A, B, C holds in both harnesses. With 40 tasks, 48% has a 95% interval of about 33% to 62% (Wilson), and 62% about 47% to 76%. Unpaired intervals overlap, so I compare on the same tasks with paired differences, as in [07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md).
- **The run count.** The benchmark is 6 configurations x 40 tasks x 5 runs = 1,200 runs of 20 or more steps. The agent eval is 25 x 3 = 75 runs if each scenario is one case. The figure prices per case and does not give cases per scenario or the price per run, so I do not compute a total.

## 6. How I apply it

| My target | Scorer I start with | Check on generalization |
|---|---|---|
| A skill or prompt | Schema check, then a checklist, then my judge calibrated on my labels | Cases from different users and wording |
| A tool such as search | A code check on the returned item | Queries from real traces, not from titles |
| My agent, multi-turn | End-state check, tool-call sequence, judge on the answer | The grid in [16](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) |
| A model or harness choice | Final workspace state, pass^k, same tasks for each configuration | Paired comparison and the interval |

## Summary

- Every eval is a chain of target, dataset, case, scorer and result, and the result must carry a reason.
- The four examples show a scorer chosen for what the target can prove: a checklist for fixed facts, code for a known answer, a sequence check for an agent, final state for a benchmark.
- The goal that decides quality is generalization. A saturated or narrow eval gives a number that predicts nothing.

## Open questions

- Which of my evals are saturated, and which cases copy their answers?
- Which part of my case set do I hold out?
- Is the lecture's "dataset is the context" meaning used anywhere else in the course?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The five parts and "dataset is everything in the context". The figure uses dataset for a set of cases | **Lecture-specific**, and it differs from the figure and from common use | S02E05 lesson | 2026-12-07 |
| 2 | Evaluating an agent evaluates the harness and the model together. Code, model and human graders and their trade-offs. Outcome is the final environment state | **Agrees** | [Anthropic, Jan 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 2026-12-07 |
| 3 | An eval at 100% gives no signal for improvement. A 0% pass rate usually means a broken task | **Agrees** | same | 2026-12-07 |
| 4 | Harness and setup move scores. The post measured resource configuration, a 6 point gap on Terminal-Bench 2.0, and did not swap harness code | **Agrees** in direction. The 14 point example gap is **unverified** | [Anthropic, Feb 2026](https://www.anthropic.com/research/infrastructure-noise) | 2026-12-07 |
| 5 | Start with 10 to 20 general cases. Deterministic graders first | **Lecture-specific**. Anthropic suggests 20 to 50 tasks from real failures | S02E05 lesson, Anthropic post | 2026-12-07 |
| 6 | A query set that copies titles makes a weak search look reliable | **Lecture-specific**: shown by the lecturer's six-note example, README read, not run | [too-easy-eval](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/too-easy-eval) | 2026-12-07 |
| 6b | recall@3 as the share of relevant items in the top 3, a top-3 hit rate when one item is relevant | **Unverified**: the standard definition as I know it, no primary source read | none | 2026-12-07 |
| 7 | The arithmetic in section 5 uses example values | **Unverified**: my calculation | none | 2026-12-07 |
| 8 | The generalization habits | **Unverified**: my design | none | 2026-12-07 |

## Sources

- The pages in the table, and the lecturer's too-easy-eval example. My own reasoning: sections 4 to 6.
