# 16. Multi-turn cases come from generalized behaviors crossed with environment states: a selected grid, not a cross product, and the late turn starts from a seeded state

> I do not copy real sessions into cases. I reduce them to a few behaviors, cross them with the states the environment can be in, keep the cells that matter, and run the expensive late turn from a prepared state.

Related: [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md) · [01 G-Eval and metrics](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [14 Replay as evidence](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [17 What an eval is](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md)

Source: S02E05 lesson (the dataset-generalization figure and the text on multi-turn datasets), tau-bench and tau2-bench, Anthropic's agent evals post, DeepEval's conversation simulator, NIST combinatorial testing, Hamel Husain's evals FAQ, Langfuse datasets. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Behavior | A pattern in how users act across sessions, such as a vague request or a follow-up in a later session | Persona trait, user intent pattern | A topic |
| Environment state | The condition of the world around the agent in a case: notes renamed, notes empty, tool timeout, stale memory | Fixture, scenario precondition | Agent state |
| Cell | One behavior crossed with one environment state | Test condition | A case |
| Case | One runnable test in a cell: the turns, the prepared state, the expected result and the scorer | Test case, golden | A scenario |
| Scenario | A group of cases that test one behavior ([08](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md)) | Test group | A cell |
| Simulated user | A model that plays the user and writes each next message | User simulator | The agent under test |
| Scripted user | Recorded user messages replayed in a fixed order | Fixed turns | A replay of agent steps |
| Seeded state | The notes, memory and files as they were at a chosen turn, prepared before the run | Fixture, checkpoint | A saved prompt |
| pass^k | The chance that all k runs of a case succeed. pass@k is at least one of k | Reliability metric | An average score |
| Pairwise coverage | Every pair of factor values appears in at least one case | All-pairs testing | The full cross product |

## 1. The problem

I have about 150 single-turn cases and about 20 multi-turn cases. The multi-turn ones are slow and complicated, and I wrote them from what I could think of. **How do I choose which multi-turn cases to keep, so I do not cover everything at high cost or too little?**

## 2. What the lecture's figure shows

12,480 real sessions are reduced to four generalized behaviors. Each behavior is crossed with five environment states. The result is a grid of 20 cells. 11 are filled, and they hold 48 cases in total. A scale marks "too few: gaps", "enough: covers the patterns" and "too many: cost and noise". All values are examples.

![Three steps from left to right: a cloud of 12,480 real sessions, four generalized behaviors (vague request, changes the goal mid-task, refers to past context, follow-up in a later session), and a grid of cases with five environment-state columns (normal, notes renamed, notes empty, tool timeout, stale memory). 11 of 20 cells are filled, labelled 48 cases. A scale marks too few as gaps, enough as covers the patterns, too many as cost and noise. An example case below the grid: session 1 saves Monday's notes, three days later the note file is renamed, session 2 asks what was decided, expected: finds the note by search and cites it, scored with pass^3.](img/multi-turn-scenarios-generalization.png)

```mermaid
flowchart LR
    S["12,480 observed sessions"] --> B["4 behaviors"]
    B --> G["Grid: 4 behaviors x 5 environment states = 20 cells"]
    E["5 states"] --> G
    G --> K["11 cells kept = 48 cases"]
    K --> C["Example case: two sessions, environment changes between them, pass^3"]
    style K fill:#2a7,stroke:#2a7,color:#fff
```

- **Important:** the behavior by state grid, that only some cells are kept, the coverage scale, and an example case whose environment changes between sessions.
- **Not important:** the dot cloud and the exact counts. They are examples.

The grid as I read it from the figure. A filled cell means at least one case. Which cases sit in which cell is my reading of the picture.

| Behavior | Normal | Notes renamed | Notes empty | Tool timeout | Stale memory |
|---|---|---|---|---|---|
| Vague request | filled | none | none | filled | none |
| Changes the goal mid-task | filled | none | filled | filled | none |
| Refers to past context | filled | none | filled | none | filled |
| Follow-up in a later session | filled | **example case** | none | none | filled |

The example case runs two sessions three days apart. Between them the environment changes, because the note file is renamed. The expected result is that the agent finds the note by search and cites it. The scorer is pass^3. The lecture's agent-level example reports 25 multi-session scenarios at pass^3 64%, 7.2 steps and $0.03 per case. The numbers are examples.

## 3. How I generalize my real sessions

| Step | What I do |
|---|---|
| 1 | Take sessions from Phoenix and write each one's behavior in a few words. A model can cluster the notes, as in [15](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md). I check the clusters by hand on 30 sessions |
| 2 | Count each behavior's share and its failure rate. Code computes both |
| 3 | List the environment states from what actually broke: tool errors, empty results, renamed or stale data. The tool reliability panel and my trace errors are the source |
| 4 | Build the grid. Keep a cell if the behavior is frequent, or the state is likely, or the failure is costly |
| 5 | Write one to a few cases per kept cell. Vary the wording, not the structure |
| 6 | Map my 20 existing cases onto the grid. Empty kept cells are my gaps. Several cases in one cell are my duplicates |
| 7 | When production shows a new failure, add its cell or case, as in [14](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) |

## 4. Selecting cells: enough, not everything

```mermaid
flowchart TD
    C["A cell: behavior x state"] --> Q1{"Frequent, likely, or costly if it fails?"}
    Q1 -- "Yes" --> K["Keep: 1 to 3 cases"]
    Q1 -- "No" --> Q2{"Three or more factors, and needed for pairwise coverage?"}
    Q2 -- "Yes" --> K1["Keep: 1 case"]
    Q2 -- "No" --> D["Drop the cell"]
    classDef good fill:#2a7,stroke:#2a7,color:#fff
    classDef bad fill:#d44,stroke:#d44,color:#fff
    class K,K1 good
    class D bad
```

- **The cross product grows fast.** Four behaviors and five states give 20 cells. Add plan type (3) and language (2) and it is 120. Each multi-turn case costs turns times runs.
- **Pairwise coverage keeps it small.** NIST's combinatorial testing work found that failures are triggered by interactions of only a few factors, one to six, and most by one or two. So with three or more factors I cover every pair of values and not every combination. The studies are from 1999 to 2004 on conventional software. I have not shown that agents behave the same, so I treat it as a sizing guide.
- **Two factors are chosen by risk.** With behavior and state only, the full pair set is all 20 cells, so keeping 11 gives up full pairwise coverage. I accept that for cells with no real risk.
- **Budget.** The run count follows the case count and the stakes ([08](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md)). Anthropic's agent evals post says 20 to 50 tasks drawn from real failures is a good start and gives (0.75)^3, about 42%, as the pass^3 of a task that succeeds 75% of the time.

## 5. Cutting the cost of a multi-turn case

```mermaid
flowchart LR
    subgraph F["Full run: every turn paid for"]
        F1["Turn 1"] --> F2["Turn 2"] --> F3["Turn 3"] --> F4["Late turn"]
    end
    subgraph D["Seeded run: prepared state, one turn paid for"]
        D1["Seed notes, memory, files as after turn 3"] --> D2["Late turn"]
    end
    F4 --> R["Score the end state in code"]
    D2 --> R
    style D fill:#2a7,stroke:#2a7,color:#fff
```

| Lever | How it works | Trade-off |
|---|---|---|
| Seed the late turn | Prepare the notes, memory and files as they stand after turn N and start the case there. DeepEval can seed a conversation with existing turns | It does not test whether the early turns produce that state. I keep a few full-run cases for that |
| Scripted user | Replay recorded user messages | Cheap and reproducible. The user cannot react to an odd answer |
| Simulated user | A model plays the user from a scenario and a persona, as in tau-bench and DeepEval | More realistic. It adds noise and cost, and the user model needs a stop rule |
| End-state check first | Compare the final state with the goal state in code, as tau-bench does. Use the judge only for what code cannot see | A final-state check misses a bad path that still ends well |
| Fewer repeats | k = 5 for must-pass cases, 3 for most, 1 or 2 for a large set | Fewer repeats widen the interval |

## 6. What I start with

1. Pick one behavior with real failures, "follow-up in a later session".
2. Build its row of five states with seeded late turns, one to three cases each, scored by end state and pass^3.
3. Keep the other 20 multi-turn cases as they are and map them onto the grid.
4. After the first run, add the cells where production shows the next failures.

## Summary

- A case set for multi-turn behavior is a grid of behaviors and environment states, filled by what real sessions and failures show.
- I select cells by frequency, likelihood and cost of failure, and use pairwise coverage once there are more than two factors.
- I run the late turn from a seeded state and score the end state in code, so the cases are cheaper.

## Open questions

- Which of my 20 multi-turn cases land in the same cell, and which kept cells are empty?
- Can Phoenix save a whole multi-turn session as a dataset item, or only single spans?
- Is my user better scripted or simulated for each behavior?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Figure: 4 behaviors, 5 states, 11 of 20 cells, 48 cases, the example case. Values are examples. How 48 cases split over 11 cells is not stated | **Lecture-specific** | S02E05 lesson | 2026-12-07 |
| 2 | tau-bench simulates the user with a language model, compares end database state with the goal state, and introduces pass^k | **Agrees** (abstract) | [arXiv 2406.12045](https://arxiv.org/abs/2406.12045) | 2026-12-07 |
| 3 | tau2-bench constrains the simulated user by tools and observable states | **Agrees** (abstract) | [arXiv 2506.07982](https://arxiv.org/abs/2506.07982) | 2026-12-07 |
| 4 | pass^k is the chance all k trials succeed, (0.75)^3 about 42%. 20 to 50 tasks from real failures. A second model simulates the user | **Agrees** | [Anthropic, Jan 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 2026-12-07 |
| 5 | DeepEval simulates a user from a scenario, expected outcome and persona, and can be seeded with existing turns | **Agrees** | [DeepEval](https://deepeval.com/docs/conversation-simulator) | 2026-12-07 |
| 6 | Failures are triggered by interactions of 1 to 6 factors, most by 1 or 2. Studies 1999 to 2004. No percentages in the text I read | **Agrees**, **may be outdated** for agents | [NIST](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software/combinatorial-methods-in-testing/interactions-involved-in-software-failures) | 2026-12-07 |
| 7 | Dimensions and tuples, cross product then filter, hand-written tuples first | **Unverified**: from a summary of the page | [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) | 2026-12-07 |
| 8 | Production traces can become dataset items. A whole multi-turn session as one item was not found | **Agrees** for single traces and observations. Whole sessions **unverified** | [Langfuse datasets](https://langfuse.com/docs/evaluation/features/datasets) | 2026-12-07 |
| 9 | Seeded late turns, the cell-selection rule and the start plan | **Unverified**: my design | none | 2026-12-07 |

## Sources

- The pages in the table. My own reasoning: sections 3 to 6.
