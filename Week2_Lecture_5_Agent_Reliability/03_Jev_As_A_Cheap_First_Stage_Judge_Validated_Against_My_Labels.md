# 03. Jev works as a cheap first-stage rubric judge, but I validate it against my labels first and it is hosted outside my network

> Jev answers a rubric as typed yes/no probabilities, choices or ordered scores, so it can sit before my G-Eval judge as a cheap screen; early evidence says it matches a large judge on some failure types and trails on others, and the service is hosted by TypeSafe outside my network, so I send it only abstracted or synthetic cases.

Related: [01 G-Eval and the metrics around it](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [02 Jev as a hosted model](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [04 Local eval stack](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) · [W2L2 04 Jev and Microsoft-Decision-1](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) · [W2L1 16 Evals for agent changes](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [W2L4 02 Worker and judge](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [06 Keeping users on topic](06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [09 Flaky cases](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md)

Source: S02E05 transcript (the exchange-judging demo) and lesson (Jev named as a guardrail model). The Microsoft Jev post and TypeSafe's launch post, read through a fetch agent, Phoenix and DeepEval docs through Context7, and preprint abstracts as search summaries, all on 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Decision model, System One model | A model that returns typed answers with probabilities, not free text | Typed decision model | A classifier trained on my labels |
| Jev | TypeSafe's hosted decision model. API details are in [W2L2 04](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) | `jev-latest` | An open-weight model |
| `noul`, `choice`, `score` | Question types: a yes/no probability, one option from a set, a level on an ordered scale | Binary, multiclass, ordinal | The judge's free-text reason |
| Cascade | A cheap model decides what it is sure of and passes the rest to a stronger one | Two-stage judge | Running both on everything |
| Cohen's kappa | Agreement between two labelers, corrected for chance | Inter-rater agreement | Accuracy |
| Spearman correlation | Agreement of two rankings of ordered scores | Rank correlation | Pearson correlation on raw values |
| Bootstrap interval | A range from resampling my labelled pairs, showing how stable a kappa is | Confidence interval | The model's own confidence |
| Name-invariance flip rate | Share of answers that change when option names change and definitions stay | Label sensitivity | The type-error rate |
| Span annotation | A score attached to one traced step in Phoenix | Evaluation result | A human comment |
| Data residency | Where my data is stored and processed | Data location | Encryption |
| Datazone | Microsoft's deployment scope for Decision-1, US or EU, wider than one Azure region | US or EU Datazone | A single region |
| DeepEval | A Python evaluation library with G-Eval metrics | Eval library | A judge model |
| Docker | Software that runs an app in an isolated container | Container runtime | A virtual machine |
| OpenAPI tool | A tool an agent calls through an OpenAPI file, the standard description of a web API | API tool | A tool the model wrote |
| Foundry | Microsoft's Azure AI Foundry, a service to deploy and call models and agents | Azure AI Foundry | Azure OpenAI alone |

## 1. The problem

My judge is gpt-5.4-mini on Azure, scoring with G-Eval. **Where would Jev fit next to it, what would it add, how do I plug it into Phoenix and DeepEval, and where does it run?**

## 2. How the lecture uses Jev and how I would map my criteria

The transcript's demo writes a rubric with two criteria, "does the explanation match the evidence" and "does it give the right next step". Jev marks each pass or fail, and code turns that into a score of 100, 50 or 0. Jev failed the baseline reply on both and passed the fixed one. The lecturer then checked four saved responses by hand and found his labels and Jev's agreed. The lesson also names decision models as guardrails for inputs and outputs.

| My criterion | Question type | What comes back | Metric I derive |
|---|---|---|---|
| Correctness against evidence | `noul`: "Does the answer match the evidence?" | Probability 0 to 1 | Pass rate at a threshold |
| Helpfulness | `score` with ordered levels | One value on the legend, e.g. 1.81 on a 0 to 2 scale | Mean score, share at the top level |
| Temporal consistency | `noul` per pair of turns: "Does turn B contradict turn A?" | Probability | Contradiction rate |
| Consistency across runs | Not Jev | | Code and BERTScore from [01](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) |

The mapping is my design. The answer shapes (`noul`, `choice` with probabilities and confidence, `score` with a legend) come from [Microsoft's post](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/using-jev-with-agents-in-microsoft-foundry-for-model-evaluation/4559851).

## 3. What the evidence says about Jev as a judge

| Finding | Source | Reading |
|---|---|---|
| Decision models matched a large judge on context inconsistency, came within 3 points on factual errors, trailed by 4 to 8 on logical and instruction inconsistency | [Decision models as judges](https://arxiv.org/abs/2610.37229) | Failure type decides. Unverified, verify before presenting |
| A confidence cascade matched or beat the generative judge at about 1 to 3% of its cost | same | Supports a first stage. Unverified, verify before presenting |
| Hosted Jev is wording-sensitive and underconfident | [TypedBench](https://arxiv.org/abs/2610.11392) | Test my wording |
| Models follow the option name more than its definition, with 0% type errors | [Type-safe is not error-free](https://arxiv.org/abs/2609.26758) | Name options neutrally. Unverified, verify before presenting |
| No general accuracy gain from the typed readout, best use is a cheap first stage | [Early evidence audit](https://arxiv.org/abs/2609.32160) | Same conclusion |

Calibration points both ways: TypedBench finds underconfidence, the judge paper finds overconfidence in its five decision models. TypeSafe's launch post says "calibrated" without a curve, and its reference answers are the average of two large models, not human labels. I treat calibration as unknown until I measure it.

```mermaid
flowchart LR
    C["Case: reply + evidence"] --> J["Jev: noul, choice, score"]
    J --> S{"Confident and<br/>clear pass or fail?"}
    S -- "Yes" --> R["Record the verdict"]
    S -- "No" --> G["G-Eval on gpt-5.4-mini"]
    G --> R
    R --> H["Human check on a sample"]
    style S fill:#d44,stroke:#d44,color:#fff
    style J fill:#2a7,stroke:#2a7,color:#fff
```

## 4. How it plugs into my stack

| Where | How | Source |
|---|---|---|
| DeepEval | A custom `BaseMetric` that calls Jev. It sets `self.score` and `self.success` in `measure()` and `a_measure()`, and `is_successful()` returns the result | [custom metrics](https://github.com/confident-ai/deepeval/blob/main/docs/content/guides/guides-building-custom-metrics.mdx) |
| Phoenix | `@create_evaluator` returns a `Score` (score, label, explanation). Pass it to `run_experiment(evaluators=[...])` or `evaluate_dataframe` | [code evaluators](https://arize.com/docs/phoenix/evaluation/how-to-evals/code-evaluators) |
| Phoenix results | `log_span_annotations_dataframe` attaches each score to its span | [Azure evaluation example](https://arize.com/docs/phoenix/integrations/evaluation-integrations/azure-ai-evaluation) |

Phoenix's built-in LLM judge takes `base_url`, `api_key` and `api_version` for an OpenAI-compatible endpoint ([docs](https://arize.com/docs/phoenix/evaluation/tutorials/customize-your-llm-endpoint)). Jev uses `/v1/systemone`, a different shape, so I wrap it as a custom evaluator. I have not run any of this.

## 5. Validating it on my own cases

1. Label at least 30 cases per criterion by hand. One preprint sets 30 as a floor and a practitioner post suggests about 50 stratified ones, both heuristics.
2. Run Jev and G-Eval on the same cases. Report kappa for pass/fail and Spearman for ordered scores, each with a bootstrap interval.
3. Rename the options and rewrite the definitions two ways. If answers move, the rubric is fragile.
4. Pin the model version and re-run after any provider change.

## 6. Where it runs

Hosted Jev is TypeSafe's US-hosted API, also reached through a Foundry OpenAPI tool or a gateway. It has no documented Docker or on-premises route. The options, terms and local alternatives are in [02](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md). For client data I send abstracted or synthetic cases to hosted Jev and keep real conversations on a model I host. Note 04 compares that setup.

## Cautions

- Most evidence is 2026 preprints seen through abstracts or search summaries, and several come from groups that built the benchmark they report.
- Price, speed (70 to 500 ms) and early-access status are vendor statements "subject to change". The launch post carries two different dates.
- Jev returns no explanation, so a failed case still needs G-Eval or a person to say why.

## Summary

- Jev fits as a first stage on pass/fail rubrics, with G-Eval and humans on the unsure cases.
- I accept it only after kappa and a wording check on my own labels.
- Hosted Jev is for abstracted data only.

## Open questions

- Does a Jev verdict agree with my human labels as well as my G-Eval judge does?
- What do TypeSafe's data-processing page and trust center say about retention and region?
- Which Jev-style model can I host myself, and on what hardware? See [W2L2 04 section 6](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md).

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Jev has `noul`, `choice` and `score` questions with criteria and a probability output | **Agrees** | Microsoft post, read through a fetch agent | 2026-12-06 |
| 2 | The demo scores two criteria pass/fail, maps them to 100, 50, 0 and checks four responses by hand | **Lecture-specific** | S02E05 transcript | 2026-12-06 |
| 3 | Jev's probabilities are calibrated | **Differs**: no curve in TypeSafe's post, TypedBench finds underconfidence, the judge paper finds overconfidence in its models | [TypeSafe post](https://typesafe.ai/blog/introducing-system-one-models-and-jev), arXiv abstracts via search summaries | 2026-12-06 |
| 4 | A decision model matches a large judge | **Unverified**: depends on failure type, preprint abstract only. Verify before presenting | [arXiv 2610.37229](https://arxiv.org/abs/2610.37229) | 2026-12-06 |
| 5 | A cascade costs 1 to 3% of a generative judge | **Unverified**, same source | same | 2026-12-06 |
| 6 | Typed models follow option names over definitions | **Unverified**, abstract via search summary | [arXiv 2609.26758](https://arxiv.org/abs/2609.26758) | 2026-12-06 |
| 7 | TypeSafe's evals use model answers, not human labels, as reference | **Agrees** | TypeSafe post | 2026-12-06 |
| 8 | A DeepEval custom metric needs `measure`, `a_measure`, `is_successful`, score and success | **Agrees** | DeepEval custom-metrics guide via Context7 | 2026-12-06 |
| 9 | Phoenix takes custom evaluators in experiments and logs span annotations | **Agrees** | Phoenix docs via Context7 | 2026-12-06 |
| 10 | At least 30 labels, kappa with a bootstrap interval | **Unverified**: preprint and blog heuristics | [arXiv 2609.35815](https://arxiv.org/abs/2609.35815), search summary | 2026-12-06 |
| 11 | Jev is hosted in the US with zero retention only on the enterprise plan | **Agrees** for the pages read. Data-processing page and trust center not read. Verify before presenting | [Privacy policy](https://typesafe.ai/legal/privacy-policy), [pricing](https://typesafe.ai/pricing) | 2026-12-06 |

## Sources

- S02E05 transcript and lesson. [TypeSafe launch post](https://typesafe.ai/blog/introducing-system-one-models-and-jev) · [Microsoft: Jev with Foundry agents](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/using-jev-with-agents-in-microsoft-foundry-for-model-evaluation/4559851)
- [DeepEval](https://github.com/confident-ai/deepeval) and [Phoenix](https://arize.com/docs/phoenix) docs through Context7. Preprints: [2610.37229](https://arxiv.org/abs/2610.37229), [2610.11392](https://arxiv.org/abs/2610.11392), [2609.26758](https://arxiv.org/abs/2609.26758), [2609.32160](https://arxiv.org/abs/2609.32160).
- My own reasoning: the criteria mapping in section 2, the cascade diagram and the validation steps.
