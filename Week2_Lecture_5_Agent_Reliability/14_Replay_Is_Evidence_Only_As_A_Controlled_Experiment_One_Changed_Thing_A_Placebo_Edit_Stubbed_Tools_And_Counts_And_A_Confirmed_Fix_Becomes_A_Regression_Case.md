# 14. Replay is evidence only as a controlled experiment: one changed thing, a placebo edit, stubbed tools and counts, and a confirmed fix becomes a regression case

> Replaying a recorded step tests one hypothesis about one step. Tools offer replay for debugging and research uses it to attribute failures, but neither the model's own explanation nor one replay count is a verdict.

Related: [09 Flaky cases](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [W2L2 24 Pi durable recovery](../Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) · [W2L2 08 Mastra workflow mapped to LangGraph](../Week2_Lecture_2_Building_an_Agent/08_Mastra_Workflow_Mapped_To_LangGraph.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md)

Source: S02E05 lesson and transcript (step replay), the lecturer's [step-replay example repository](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) (replay.ts, api.ts, index.ts, README), LangGraph, Phoenix, Langfuse and Temporal docs, five arXiv abstracts. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Replay | Running a recorded step again from its saved input | Re-run | A replay attack |
| Replay attack | An attacker resends a captured message (the OWASP sense) | Message replay | Step replay |
| Durable replay | Rebuilding a workflow's state by re-running its code over the recorded history, reusing recorded results (Temporal) | Event-history replay | Step replay |
| Fork | A replay from a checkpoint with modified state | Branch | A rollback |
| Counterfactual edit | One change to the replayed input, to ask whether the outcome changes | Intervention | A fix |
| Placebo edit | An edit that should change nothing, such as removing an unrelated line | Control edit | The counterfactual edit |
| Self-report | The model's own answer to "why did you do that" | Explanation | Evidence |
| Span | One recorded step in a trace, such as one LLM call | Observation | A whole run |
| Stubbed tool | A tool replaced by its recorded result, so a replay causes no side effect | Recorded result | A behaviour mock |
| Regression case | A case added to the eval set after a fix, so the fault is detected if it returns | Eval case | A replay |

## 1. The problem

I know replay from the OWASP side only. **Is replay used to evaluate agents, how does industry use it, and what do I do with it?**

## 2. Four things called replay

| Meaning | What re-runs | Use |
|---|---|---|
| Replay attack | Nothing: an attacker resends a message | Security |
| Durable replay (Temporal) | The code re-runs, recorded results are reused, activities such as LLM calls are not redone | Recovery. It cannot test behaviour |
| Step replay | One step, or the nodes after a checkpoint, run again and the LLM is called again | Debugging and testing one hypothesis |
| Counterfactual replay (research) | A step is changed or resampled and the run continues, many times | Attributing a failure to a step |

## 3. How the tools do it

| Tool | What it replays | What the page does not say |
|---|---|---|
| LangGraph | Nodes after a checkpoint re-execute, LLM calls, API requests and interrupts included, and may differ. A fork branches with modified state | A determinism guarantee, an evaluation workflow |
| Phoenix | One LLM span in the Prompt Playground, with changed model parameters or prompt text | Whether tools or later steps rerun |
| Langfuse | A generation reopened in the playground and rerun | Experiments built from production traces |
| LangSmith | Unverified: its playground page returned 404 | |

I found no vendor page that presents replay as an evaluation metric. The closest is rerunning dataset cases through two versions of the application (Phoenix, Langfuse experiments).

## 4. The lecturer's experiment, and what I add

**The lesson's figure.** A thread of five steps (user message, model call, tool call, model call, response) with the first model call selected. The left box is the state at that step: the context (a system line, an edited line `+ Notes are files. Use files.read.`, the user message) and the settings (model and tools), with a Replay button. The right box shows the recorded action `web.search({ query: "Monday notes" })`, the replay with the edit `files.read({ path: "notes/monday.md" })`, and the question "Why did you call web.search?" answered "The instructions do not say where the notes are."

What matters: a replay starts from the saved state of one step, and the edit adds the fact the model says is missing. What does not matter: the tool names. The repository's default edit goes the other way and removes the search line, so both test the cause the model named. The figure shows one replay per side, so the counts below are what turn it into evidence.

```mermaid
flowchart TB
    R["Recorded run: web_search returned unrelated results"] --> W["Ask why with tools off"]
    W --> H["Hypothesis: the search line in the instructions caused the call"]
    H --> A["Replay step 1 five times as recorded"]
    H --> B["Replay step 1 five times with that line removed"]
    H --> P["Replay five times with an unrelated line removed"]
    A --> C["Count web_search as the first action"]
    B --> C
    P --> C
    C --> V["Compare counts: recorded, edited, placebo"]
    V --> F["A lead: fix, then rerun the whole case k times"]
    F --> G["Keep the case as a regression case"]
    classDef add fill:#2a7,stroke:#2a7,color:#fff
    class P,G add
```

Green is what I add. In the example a replay resends the saved request body and changes only the instructions. It uses no checkpoints. The "why" call runs with `tool_choice: none`, only the first output item is read, so no tool runs, and one check is 11 requests at about $0.0004. Its README reports that the "why" answer blamed the instructions in 8 of 10 runs, as recorded the search happened in 5 of 5 replays in each of 10 checks, and with the line removed in 0 of 5 each time (I did not re-run it). Its verdict rule says 0 of 5 edited means "the text you changed caused it".

## 5. What research says

| Paper | Claim | Limit |
|---|---|---|
| [Causal Agent Replay 2606.08275](https://arxiv.org/abs/2606.08275), 2026-06 | Answers "which step" by intervention: change a step and re-execute under the same policy. LLM-judge attribution is about 14% accurate on steps | Validated on synthetic setups only |
| [ReplayRCA 2610.41025](https://arxiv.org/abs/2610.41025), 2026-10 | Scores a diagnosis by repair: continuation success minus a paired placebo. The top eight of 13 models are indistinguishable | One generated environment |
| [2611.05650](https://arxiv.org/abs/2611.05650), 2026-11 | A claim about history needs an executed counterfactual from a frozen state. Snapshots identical by hash still diverged until the random-stream position was restored | Position paper, workshop, non-archival |
| [2609.06445](https://arxiv.org/abs/2609.06445), 2026-09 | Common estimands can credit an inert step like the decisive one | Abstract says no empirical result is claimed |
| [Who&When](https://arxiv.org/abs/2505.00212), 2025-04 | Best method: 53.5% on the responsible agent, 14.2% on the failing step (verify before presenting) | Read from a search listing |

## 6. What I recommend (my synthesis)

| # | Rule | Why |
|---|---|---|
| 1 | Replay the first divergent step ([09](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md)) with one change, and record model, parameters, tools and input | A second change makes the result unreadable |
| 2 | Add a placebo edit | The example has none, and ReplayRCA uses a placebo as its baseline |
| 3 | Report counts per condition and raise n before a decision, not the verdict sentence | 0 of 5 against 5 of 5 is a strong lead, 4 against 1 is weak |
| 4 | Run the LLM step live and stub the tools with their recorded results. A live replay sends the recorded input to the model, so use an in-network or approved deployment, or a sanitized trace ([09](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md)) | LangGraph replay re-fires API calls and interrupts. Temporal reuses recorded results |
| 5 | Treat the model's "why" as the hypothesis. Never let a judge name the root cause | It is a self-report, and judges reach 14.2% on steps |
| 6 | After a lead, fix and rerun the whole case k times ([07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md)), with isolated test resources or substitute tools for steps with side effects, then add it as a regression case | A step replay is local, and only the full case shows the fix holds |
| 7 | Pin the model version and seed where offered. The example reruns the recorded side because the chosen model may differ | A different model is a second change |

## 7. How this differs from my judge evaluation

| | My LLM judge | Self-explanation plus replay |
|---|---|---|
| Question | Is this result good? | Why did the agent take this step, and what changes it? |
| Input | A conversation or output and a rubric | One recorded step and one hypothesis |
| Output | A score per criterion: consistency, temporal consistency, helpfulness, correctness | Counts per condition and a cause to fix |
| Runs on | Every case | One failing case |
| Weak spot | Judge noise and bias | The explanation is a self-report, and 5 replays are coarse |
| Fits in | Campaign validation ([08](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md)) | Diagnosis after a failing case ([07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md), [09](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md)) |

The judge tells me what failed and replay tells me why. Replay does not score correctness, and it does not replace my temporal consistency criterion, because it measures only whether one step changes under one edit. The explanation is checked against the recorded inputs, tool results and code. What it points to is generalised into a prompt or logic change and a new eval case, and the loop returns to the judge.

## Cautions

- Reading only the first output item says nothing about later steps.
- A step whose output feeds a side effect must never reach a real tool, in a step replay or in a full-case rerun.

## Summary

- Replay is a controlled experiment on one step: one change, a placebo, counts, stubbed tools.
- A confirmed lead becomes a fix, a full rerun of the case and a regression case.
- The judge tells me what failed and replay tells me why, so they complement each other.

## Open questions

- Can Phoenix export a span's request body so I can replay it from my own script?
- Which of my steps are cheap enough to replay ten times per condition?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The figure is from the lesson. The example resends the saved request with only the instructions changed, 5 replays per condition, first item only. The 8 of 10 and 5 of 5 against 0 of 5 results | **Agrees** for the code. The results are the README's, not re-run | [step-replay](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) | 2026-12-07 |
| 2 | LangGraph replay re-executes nodes after a checkpoint, fork branches | **Agrees**, no date | [LangGraph time travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel) | 2026-12-07 |
| 3 | Phoenix Span Replay, Langfuse playground rerun | **Agrees**, no dates. Langfuse experiments from production traces **unverified** | [Phoenix](https://arize.com/docs/phoenix), [Langfuse](https://langfuse.com/docs/prompt-management/features/playground) | 2026-12-07 |
| 4 | LangSmith replay from a trace | **Unverified**: page 404 | [LangSmith](https://docs.langchain.com/langsmith/playground) | 2026-12-07 |
| 5 | Temporal replay reuses recorded activity results | **Agrees**, updated 2026-08-18 | [Temporal](https://docs.temporal.io/workflows) | 2026-12-07 |
| 6 | The four 2026 papers | **Agrees** for the abstracts. Full texts not read | arXiv ids in the table | 2026-12-07 |
| 6b | Who&When: 53.5% on the agent, 14.2% on the step | **Unverified**: search listing. Verify before presenting | [arXiv 2505.00212](https://arxiv.org/abs/2505.00212) | 2026-12-07 |
| 7 | The recommendation table and the comparison with my judge setup | **Unverified**: my synthesis | none | 2026-12-07 |

## Sources

- The pages in the table. My own reasoning: the placebo edit, stubbed tools and the regression-case step.
