# 09. A flaky case is read at its first divergent step, and the model's own explanation is a hypothesis I test by replay

> A case that passes some repeats and fails others has one of five causes. I split them by checking whether the context at the divergent step is identical, then I replay that step with one edit at a time.

Related: [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [W2L1 16 Behaviour evals after every change](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [14 Replay as evidence](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md)

Source: S02E05 lesson and transcript (observability, replay, "ask the model why"), the lecturer's [step-replay example](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay), Anthropic's eval post, the nondeterminism post, Azure reproducibility docs, failure-taxonomy papers, LangGraph docs. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Flaky case | A case that passes some repeats and fails others | Unstable test | A case that always fails |
| Divergent step | The first step where a passing and a failing repeat differ | Diff point | The step that looks wrong |
| Context at a step | Everything the model received at that step: instructions, history, tool results | Request | The model's answer |
| Replay | Sending the recorded request of one step again | Re-run | Reading the trace |
| Fork | Replay from a saved checkpoint with a modified state | Branch | A rollback |
| Counterfactual edit | One change to the replayed context, such as removing a line | Ablation | Rewriting the prompt |
| Seed | A request value that asks the service to sample the same way | Random seed | A guarantee |
| System fingerprint | A value naming the backend configuration that served a call | Backend id | A model version |
| Batch invariance | The same output whatever the server load groups together | Deterministic kernel | Temperature 0 |
| Decisive error | An error whose correction would recover the outcome | Root cause | The first error |
| Grader failure | A low score from a rigid or wrong grader, not from the agent | Unfair grading | A flaky agent |
| Quarantine | Taking a flaky case out of the gate with an owner and an expiry | Muting | Deleting |
| LangGraph | A library that builds agents as graphs with state and checkpoints | Agent graph framework | LangChain |
| Phoenix | Arize Phoenix, an open-source tracing and evaluation tool | Observability tool | A model |
| pass^k | The share of cases that pass on all k repeats | All-k pass rate | pass@k |
| pass@k | The share of cases that pass at least once in k repeats | Any-of-k rate | pass^k |
| Foundry | Microsoft's Azure AI Foundry, a service to deploy and call models and agents | Azure AI Foundry | Azure OpenAI alone |
| MAST | A failure taxonomy for multi-agent systems from a paper | Failure taxonomy | A framework |

## 1. The problem

Some cases fail one repeat in three. **How does the industry handle that, how do I find the cause at the divergent step, and how do I spot logic, prompts or actions that make no sense?**

## 2. Five causes of "flaky"

| Cause | Sign | What the sources say |
|---|---|---|
| Sampling | Same context, different choice | The usual cause at temperature above 0 |
| Server nondeterminism | Differs even at temperature 0 | 1,000 samples at temperature 0 gave 80 distinct outputs, first differing at token 103. The cause is outputs that depend on server load, not only rounding. With load-independent kernels all 1,000 matched, at about 1.6 to 2.1 times the time in their test. They do not say whether hosted APIs use them |
| Azure seed | Same seed, different output | `seed` is preview and best effort. Watch `system_fingerprint` for backend changes. The page does not mention reasoning models, so I verify my judge deployment |
| Upstream variation | The context differs before the step | A tool, a clock or shared state changed. Shared state also makes failures correlated |
| Task or grader | Same trace, different score, or 0% everywhere | A 0% pass rate is most often a broken task. One benchmark went from 42% to 95% after grading fixes |

## 3. Find the divergent step

```mermaid
flowchart TD
    A["Case passes some repeats, fails others"] --> P{"Did the agent's trace differ between repeats?"}
    P -- "No" --> Q["Grader or judge noise: rerun the judge, fix the rubric"]
    P -- "Yes" --> C["Align a failing and a passing repeat, find the first differing step"]
    C --> D{"Is the context at that step identical?"}
    D -- "No" --> E["Upstream variation: tool, clock or state.<br/>Find where the context first differs"]
    D -- "Yes" --> F["Model sampling at that step"]
    F --> G["Replay the step n times as recorded"]
    G --> H["Ask the model why, keep it as a hypothesis"]
    H --> I["Replay n times with one counterfactual edit"]
    I --> J{"Did the counts move?"}
    J -- "Yes" --> K["Strong lead: fix the prompt, tool description or tool, then confirm with more replays"]
    J -- "No" --> L["Weak evidence: test the next hypothesis or raise n"]
    style K fill:#2a7,stroke:#2a7,color:#fff
    style Q fill:#888,stroke:#888,color:#fff
    style E fill:#888,stroke:#888,color:#fff
```

**The lecturer's method.** His [step-replay example](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) records one run, asks the agent why it took step 1 (tools stay in the request but are not run), then sends that step's request five times as recorded and five times with edited instructions, and compares the counts. In his run the "why" blamed the instructions in 8 of 10 answers. He says the explanation "isn't proof of the cause": I check it against recorded inputs and tool results, then generalize it into a prompt fix or a new eval.

**Replay is not a read.** In LangGraph a replay re-executes the nodes after a checkpoint, so LLM calls may give other results. A fork branches from a checkpoint with a modified state and keeps the original history.

## 4. Spot logic, prompt and action that make no sense

Failure taxonomies give names to look for. MAST groups multi-agent failures into system design issues, inter-agent misalignment and task verification. AgentErrorTaxonomy groups agent failures into memory, reflection, planning, action and system-level modules.

| Symptom at the divergent step | Likely class | Test |
|---|---|---|
| The model picks `web.search` when notes are files | Ambiguous instruction | Add one line saying where notes are, replay |
| Two tools both fit the request | Overlapping tool descriptions | Hide one tool, replay |
| A fact from turn two is missing from the tool input | Dropped context | Compare the tool input with the history |
| The tool returned a cached or stale result | Tool defect | Compare request ids across turns (note 07) |
| The reasoning says one thing and the action does another | Reasoning-action mismatch | Replay with the reasoning shown, read both |
| The run stops with no check of the result | Missing verification | Ask for a check step, replay |
| The same call repeats | Loop | Count calls per run |

**Do not hand the root cause to a judge.** On the Who&When benchmark the best method found the failing agent in 53.5% of cases and the failing step in 14.2%. So I let a model propose candidates and I confirm each by replay.

## 5. How I manage flaky cases

| Verdict | Action |
|---|---|
| Harness or environment | Fix and rerun. A clean environment per trial avoids shared state |
| Task or grader | Fix the case or rubric. A reference solution proves the task can pass |
| Agent | Keep the case, report the pass rate over k and `pass^k`, fix the prompt or tool |
| Accepted noise | Raise k, see [07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) |

I never retry until it passes, because the failure rate is the signal. A gap between `pass@k` and `pass^k` shows flakiness: a 0.75 success per trial gives about 42% over three if trials are independent. A harness or grader flake may be quarantined with an owner and an expiry.

## Summary

- A flaky case is read at its first divergent step, not at its final answer.
- The model's own explanation is a hypothesis I test by replay with one edit, and replay counts are leads, not proof.

## Cautions

- Counts from 5 replays are coarse. A step with 4 of 5 against 1 of 5 is a lead, not proof.
- Replays cost tokens, and the lecturer's own check cost about $0.0004 on a small model (lecture figure).
- A recorded trace holds user data, so it stays inside my network.

## Open questions

- Does my Azure judge deployment accept `seed` and return a fingerprint?
- Can I capture the exact request of every step in Phoenix?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Replay, "ask the model why", explanation not proof | **Lecture-specific** | S02E05 lesson | 2026-12-06 |
| 2 | Step-replay: 5 replays as recorded and 5 edited, 8 of 10 blamed the instructions | **Agrees**, README read | [step-replay](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) | 2026-12-06 |
| 3 | 80 distinct outputs in 1,000, token 103, load-dependent cause, cost | **Agrees**, one model, hardware not stated | [Thinking Machines](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) | 2026-12-06 |
| 4 | Seed best effort, preview, fingerprint, reasoning models not mentioned | **Agrees**, Foundry classic page | [Azure reproducible output](https://learn.microsoft.com/azure/ai-services/openai/how-to/reproducible-output) | 2026-12-06 |
| 5 | 0% pass rate means a broken task, 42% to 95%, clean environment, pass^k example | **Agrees** | [Anthropic evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2026-12-06 |
| 6 | LangGraph replay re-executes, fork branches | **Agrees** | [LangGraph](https://docs.langchain.com/oss/python/langgraph/use-time-travel) | 2026-12-06 |
| 7 | MAST: three categories | **Agrees**, abstract. Mode names **unverified** | [arXiv 2503.13657](https://arxiv.org/abs/2503.13657) | 2026-12-06 |
| 8 | AgentErrorTaxonomy modules | **Agrees**, abstract | [arXiv 2509.25370](https://arxiv.org/abs/2509.25370) | 2026-12-06 |
| 9 | Who&When 53.5% agent and 14.2% step | **Agrees**, abstract | [arXiv 2505.00212](https://arxiv.org/abs/2505.00212) | 2026-12-06 |
| 10 | Rerun, quarantine and track flaky tests in classic software | **Unverified**: the Google pages came without article bodies, the Microsoft page was not found | [Google Testing Blog](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html) | 2026-12-06 |
| 11 | Same-context test, symptom table, verdict actions, quarantine with expiry, no retry-until-pass | **Unverified**: my design | none | 2026-12-06 |

## Sources

- S02E05 lesson and transcript, the pages in the table above. My own reasoning: the five-cause split, the same-context test, the symptom table and the management policy.
