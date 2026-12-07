# Week 2, Lecture 5: Agent reliability

> How I make an agent dependable in production: guardrails that block or steer, observability that shows the exact context, and evals that score behavior, with the judge metrics I can use and where they run.

Source: the S02E05 written lesson and the audio transcript (the retail-agent eval demo), plus web research from 2026-12-06. Related: [Week 2, Lecture 4: A2A and multi-agent collaboration](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/README.md) · [Week 2, Lecture 2: Building an agent](../Week2_Lecture_2_Building_an_Agent/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    G["Guardrails<br/>block or steer"] --> O["Observability<br/>exact context"]
    O --> E["Evals<br/>score behavior"]
    E --> G
    G --> N05["05 Guardrails by intervention point"]
    N05 --> N06["06 Keeping users on topic"]
    E --> N01["01 G-Eval and metrics"]
    N01 --> N02["02 Jev, the hosted model"]
    N02 --> N03["03 Jev as a first-stage judge"]
    N03 --> N04["04 Local eval stack"]
    N04 --> N07["07 Strategy for a change"]
    N07 --> N08["08 Campaign stages"]
    N08 --> N09["09 Flaky cases"]
    N05 --> N10["10 Tool call checks"]
    N10 --> N11["11 Pydantic and tool boundary"]
    N05 --> N12["12 Sandbox isolations for agent code"]
    N12 --> N13["13 Anthropic and OpenAI sandboxes"]
    N09 --> N14["14 Replay as evidence"]
    N14 --> N15["15 Findings from production data"]
    N08 --> N16["16 Multi-turn cases"]
    N15 --> N16
    N16 --> N17["17 What an eval is"]
    N01 --> N17
    style N01 fill:#2a7,stroke:#2a7,color:#fff
    style N02 fill:#d44,stroke:#d44,color:#fff
    style N05 fill:#2a7,stroke:#2a7,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01_GEval_Scores_Rubrics_Code_Checks_Come_First.md](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) | G-Eval and the metrics around it | G-Eval and DeepEval's `GEval` score rubrics; code checks come first; ROUGE, BLEU and BERTScore need a reference text; my four criteria mapped to the right check | g-eval, deepeval, deterministic checks, rouge, bleu, bertscore, pass^k, logprobs |
| [02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) | Jev, the TypeSafe model | Jev is cheap, fast and typed; the sources I read document only TypeSafe's US-hosted API and no Docker or on-premises route, and Azure can route a call to it but does not host it, so I use it as a first-stage screen on abstracted data and keep an LLM judge for the rest | jev, typesafe, hosting, docker, azure, llm judge, residency, attacks |
| [03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) | Jev as a first-stage judge | Jev answers a rubric as yes/no probabilities, choices or ordered scores; it screens before G-Eval, plugs into DeepEval and Phoenix as a custom metric, needs kappa on my labels, and is hosted by TypeSafe outside my network, so I send it only abstracted or synthetic cases | jev, decision model, noul, cascade, kappa, deepeval, phoenix, hosting |
| [04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) | Local eval stack | Phoenix, Langfuse, Opik, promptfoo and DeepEval run in my network and send the judge call out; telemetry and update switches are documented for Phoenix, Langfuse, DeepEval and Opik (promptfoo rests on search summaries), the Hugging Face offline mode for BERTScore is untested, an egress allowlist enforces the rest, and client data goes to a local judge | self-hosted, data residency, telemetry, judge endpoint, phoenix, langfuse, local judge, hugging face offline |
| [05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Guardrails by intervention point | Guardrails sit at input, tool call, tool response, output and render; I bind tool arguments and egress in code, keep cheap code checks on output, drop duplicate harm scans, and cut latency without cutting protection | guardrails, intervention points, content safety, prompt shields, spotlighting, egress, rule of two, latency |
| [06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md](06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) | Keeping users on topic | No mechanism guarantees topic scope; a small local classifier is my default gate for privacy and cost until I compare it with a decision model on my labels, a decision model or LLM judge handles borderline cases, and capability scope carries the weight | topic scope, off-topic, decision model, classifier, task adherence, misuse, moderation |
| [07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) | Strategy for a change comparison | Runs per case follow the case count (3 above 100 cases), pairs are built by version and by condition inside scenarios, and a failing case is read from its repeats and its first divergent trace step | k per case, paired cases, scenarios, condition pairs, flaky case, trace diff, judge noise |
| [08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) | Campaign stages | A campaign runs in three stages: prepare with a preflight canary, run each case k times for both versions, and validate with a threshold to gate, scenarios to locate and cases to explain | campaign, preflight canary, repeats, pass^k, scenarios, thresholds, margin, must-pass cases |
| [09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) | Flaky cases | A flaky case has five causes; a same-context test at the first divergent step separates sampling from upstream variation, and the model's own explanation is a hypothesis I test by replay with one edit | flaky case, divergent step, replay, seed, system fingerprint, nondeterminism, failure taxonomy |
| [10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) | 10 Four code checks per tool call | Shape, value, state and approval checks on a refund tool, which case is protected by what | tool call guardrails, refund, hard limit, approval threshold, velocity limit |
| [11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md](11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md) | 11 Pydantic and the tool boundary | Pydantic vs PydanticAI vs LangGraph and FastMCP validation, applied to tool search, code execution, memory and MCP tools | pydantic, pydanticai, args_schema, fastmcp, mcp tools |
| [12_Sandbox_Code_Mode.md](12_Sandbox_Code_Mode.md) | 12 Three nested isolations for agent code | Network, execution and instructions isolation as nested boxes: which control (network policy, egress proxy, runtime wall, my code) guarantees what, SSRF and metadata endpoint, canary tests | code mode, sandbox, egress proxy, network policy, ssrf, metadata endpoint, runtime wall, injected functions |
| [13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md](13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md) | 13 Anthropic and OpenAI sandboxes | What Claude Code, the Agent SDK guide, the code execution tool, Codex local and cloud and the code interpreter do for execution isolation: wall strength ladder, per-product table, where they agree and differ, the hardened container recipe | claude code sandbox, codex sandbox, bubblewrap, seatbelt, gvisor, firecracker, hardened container, approvals |
| [14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) | 14 Replay as evidence | Replay as a controlled experiment on one step: four meanings of replay, how LangGraph, Phoenix, Langfuse and Temporal do it, the lecturer's step-replay example, research on counterfactual replay, my rules (one change, placebo edit, stubbed tools, counts, regression case) | replay, counterfactual, placebo edit, span replay, time travel, failure attribution, regression case |
| [15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md) | 15 Findings from production data | Using an LLM over Phoenix traces to propose findings: the lecture figure, the export-compute-abstract-read-check pipeline, what LangSmith, Braintrust, Arize and Anthropic do, and where I do not trust the model | findings, trace analysis, phoenix export, insights, hypothesis, error analysis, clio |
| [16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) | 16 Multi-turn cases | Generalizing real sessions into behaviors crossed with environment states, the lecture grid (11 of 20 cells, 48 cases), pairwise selection, and cheaper multi-turn cases with seeded late turns and end-state checks | multi-turn, scenarios, generalization, environment states, pass^k, pairwise, user simulator, seeded state |
| [17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) | 17 What an eval is | The five parts (target, dataset, cases, scorer, results), the four lecture examples with what each measures, why its scorer fits and how it can lie, and generalization as the goal of a good eval | eval, target, dataset, case, scorer, generalization, saturated eval, pass^k, harness, recall@3 |

## Related review reminders

All reminders for this episode, in note order. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | Name | What to review | Keywords |
|---|---|---|---|
| [2026-12-06-test-a-topic-gate-on-my-own-messages-s02e05-note-06.md](../notes_for_later_use/2026-12-06-test-a-topic-gate-on-my-own-messages-s02e05-note-06.md) | Test a topic gate on my own messages | Label my real messages, run a local classifier, a decision model and my judge, and compare false positives and negatives | topic gate, off-topic, decision model, classifier |
| [2026-12-06-get-back-to-run-strategy-and-campaigns-s02e05-note-07-08.md](../notes_for_later_use/2026-12-06-get-back-to-run-strategy-and-campaigns-s02e05-note-07-08.md) | Get back to run strategy and campaigns | Apply the preflight canary, the k table and the three validation views to one real campaign | campaign, preflight canary, k per case, paired comparison, scenarios |
| [2026-12-06-get-back-to-flaky-cases-and-step-replay-s02e05-note-09.md](../notes_for_later_use/2026-12-06-get-back-to-flaky-cases-and-step-replay-s02e05-note-09.md) | Get back to flaky cases and step replay | Align a failing and a passing trace, test the context at the divergent step, replay with one edit | flaky case, divergent step, replay, seed, fingerprint |
| [2026-12-07-get-back-to-the-code-mode-sandbox-s02e05-note-12-13.md](../notes_for_later_use/2026-12-07-get-back-to-the-code-mode-sandbox-s02e05-note-12-13.md) | Get back to the Code Mode sandbox | Run the canary list from inside the sandbox I will use, decide the placement and whether shell is allowed | code mode, sandbox, egress proxy, canary, ssrf, metadata endpoint |
| [2026-12-07-get-back-to-replay-as-evidence-s02e05-note-14.md](../notes_for_later_use/2026-12-07-get-back-to-replay-as-evidence-s02e05-note-14.md) | Get back to replay as evidence | Run the whole replay experiment on one failing step with a placebo edit and stubbed tools | replay, placebo edit, counterfactual, regression case |
