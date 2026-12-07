# 01. G-Eval scores rubrics, so code checks come first and overlap metrics only fit when a reference text exists

> G-Eval turns a plain-language rubric into a 0 to 1 judge score, which suits helpfulness and temporal consistency; facts, formats and states are cheaper and stricter in code, and ROUGE, BLEU and BERTScore only compare against a reference text.

Related: [W2L1 16 Evals for agent changes](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [W2L2 04 Jev and Microsoft-Decision-1](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) · [W2L4 02 Worker and judge](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [04 Local eval stack](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) · [02 Jev, the TypeSafe model](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) · [17 What an eval is](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md)

Source: S02E05 written lesson (Evaluation part) and transcript (the retail-agent eval demo), read 2026-12-06. DeepEval docs through Context7, the G-Eval, BERTScore, ROUGE and tau-bench papers as search summaries, 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| G-Eval | The paper's method: rubric, generated reasoning steps, a form-filled score weighted by token probabilities | LLM-as-judge with a rubric | Any judge prompt |
| `GEval` | DeepEval's class: `criteria` or `evaluation_steps`, `evaluation_params`, a threshold | Phoenix LLM evaluator | A deterministic metric |
| `ConversationalGEval` | The same for a whole conversation, with `MultiTurnParams` | Multi-turn judge | `GEval` run once per turn |
| DAG (directed acyclic graph) metric | A fixed decision tree: edges have a direction and never loop back. An LLM answers each node, the path and score values are mine | Decision-tree rubric | A code check, or the DAG of approvals in [W2L4 22](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/22_HITL_As_DAG_Directed_Acyclic_Graph.md) |
| Deterministic check | Code over output or state: schema, regex, field, tool-call list | Code evaluator (Phoenix), assertion | A keyword hunt for meaning |
| ROUGE, BLEU | Word-sequence overlap with a reference text. ROUGE is recall-oriented, BLEU precision-based | n-gram metrics | Measures of meaning |
| BERTScore | Token similarity from contextual embeddings, against a reference text | Embedding metric | An LLM judge |
| BLEURT | A BERT model fine-tuned on human ratings that scores a candidate against a reference | Learned metric | BERTScore, which needs no training on ratings |
| pass^k | Chance that all k runs of a task succeed. pass@k is at least one of k | Reliability metric | Average score |
| Judge | The model that scores another model's output | LLM-as-judge, evaluator | The model under test |
| Rubric | The written criteria the judge applies | `criteria`, `evaluation_steps` | The score |
| `criteria` / `evaluation_steps` | A plain-language goal, from which DeepEval generates the steps, or the steps I write myself | Rubric, chain of thought | `evaluation_params` |
| `evaluation_params` | Which fields of the test case the judge sees (input, actual output, expected output, context) | Judge inputs | The steps |
| Threshold | The score at or above which a case passes | Pass mark | The score itself |
| Reference text | A known-good answer to compare against | Expected output, gold answer | The input |
| Logprobs | The log of the probability the model gave each candidate token. The API returns them with `logprobs`, and `top_logprobs` asks for the N best alternatives per position (0 to 20 on Azure) | Token probabilities | Confidence that the answer is correct |
| Probability-weighted score | Each candidate score times its probability, summed, so the judge gives 3.7 instead of 4 | Expected score | An average over runs |
| Embedding | A vector of numbers for a text's meaning. Closer vectors mean more similar text | Sentence vector | Token probabilities |
| Temporal consistency | Facts and claims stay compatible across turns and sessions as time passes | Cross-turn consistency | Latency |
| Trajectory | The tool calls, intermediate steps and final state of a run | Trace | The final answer alone |

## 1. The problem

I score single-turn and multi-turn chats for consistency, temporal consistency, helpfulness and correctness, now with G-Eval on an Azure OpenAI judge. **Which of these checks belong to G-Eval, and which are cheaper and more reliable as code, overlap or embedding metrics?**

## 2. What G-Eval is and what DeepEval's `GEval` adds

The paper combines three parts: a task prompt with criteria, reasoning steps the model generates, and a score computed as a probability-weighted sum of the discrete scores ([arXiv 2303.16634](https://arxiv.org/abs/2303.16634)). The weighting gives a finer score than one integer.

```mermaid
flowchart TD
    A["1. I write the rubric:<br/>criteria, or my own evaluation_steps"] --> B["2. DeepEval builds the judge prompt<br/>from the rubric and the evaluation_params fields"]
    B --> C["3. The judge model answers with an integer score"]
    C --> D{"4. Does the API return<br/>logprobs for that score?<br/>(TypeScript path read, Python not read)"}
    D -- "Yes" --> E["Weighted score:<br/>fine-grained, e.g. 0.67"]
    D -- "No" --> F["Plain integer:<br/>coarse steps of 0.1"]
    E --> G{"5. Score at or above<br/>the threshold?"}
    F --> G
    G -- "Yes" --> H["Case passes"]
    G -- "No" --> I["Case fails"]
    style D fill:#d44,stroke:#d44,color:#fff
    style E fill:#2a7,stroke:#2a7,color:#fff
```

Illustrative numbers, not a measurement: the judge's answer is 7 with 70% probability and 6 with 30%. The weighted sum is 0.7 × 7 + 0.3 × 6 = 6.7, so the score is 0.67. Without logprobs I only see the answer "7", so the score is 0.7. The weighted score carries the judge's doubt (0.67), while the integer hides it, and a judge that was 99% sure of a 7 gets the same 0.7.

| DeepEval feature | What it does | Source |
|---|---|---|
| `criteria` or `evaluation_steps` | One of the two, never both. Prototype with `criteria`, move to fixed `evaluation_steps` when the metric gates CI | [docs](https://github.com/confident-ai/deepeval/blob/main/docs/content/docs/(custom)/metrics-llm-evals.mdx) |
| `evaluation_params` | Which fields the judge sees: input, actual output, expected output, retrieval context | same |
| `ConversationalGEval` | Scores a whole conversation. Params such as `MultiTurnParams.CONTENT` and `EXPECTED_OUTCOME` | same |
| Logprob weighting | Used only when the judge model returns logprobs, otherwise the plain integer. Strict mode skips it | [TypeScript README](https://github.com/confident-ai/deepeval/blob/main/typescript/src/metrics/README.md) |
| DAG and conversational DAG | A fixed tree of judgement nodes ending in verdict scores I define | [guide](https://github.com/confident-ai/deepeval/blob/main/docs/content/guides/guides-multi-turn-evaluation-metrics.mdx) |

## 3. Metric families side by side

| Family | Needs a reference | Catches | Misses | Cost per case |
|---|---|---|---|---|
| Deterministic (schema, regex, state, tool calls) | No, only a rule | Wrong format, wrong state, missing tool call, leaked string | Anything phrased differently | Near zero |
| ROUGE, BLEU | Yes | A template or summary that drifted from the reference | Paraphrase, synonyms. ROUGE compares surface n-grams | Near zero |
| BERTScore | Yes | Meaning close to the reference despite other words | A fluent answer that is wrong in one fact | Small model run |
| `GEval` | Optional | Helpfulness, tone, rubric fit, contradiction | Stable scores. It is a model call and it can favor LLM-written text | One judge call |
| DAG (directed acyclic graph) metric | Optional | A rubric with branches and fixed score values | Needs design work up front | Several judge calls |

I pick the family by the question I am asking, not by the tool. Each leaf gives an example. The deterministic one comes from the lecture's retail demo and the DAG one from the DeepEval docs, the others are mine.

```mermaid
flowchart TD
    Q["What am I checking?"] --> A{"Can a rule or a fixed value<br/>decide it?"}
    A -- "Yes" --> D["Deterministic check<br/>e.g. one exchange saved, no card number in the reply, tool X called"]
    A -- "No" --> B{"Is there a reference text<br/>to compare with?"}
    B -- "Yes, wording must stay close" --> R["ROUGE or BLEU<br/>e.g. a template, a summary"]
    B -- "Yes, meaning must match" --> E["BERTScore<br/>e.g. a reworded answer"]
    B -- "No, it needs reading" --> C{"One overall question,<br/>or branching questions?"}
    C -- "One" --> G["GEval<br/>e.g. helpfulness, tone"]
    C -- "Branching" --> M["DAG metric<br/>e.g. did it answer, then how was the tone"]
    G --> H["Check against human labels"]
    M --> H
    style D fill:#2a7,stroke:#2a7,color:#fff
    style H fill:#d44,stroke:#d44,color:#fff
```

Overlap metrics date from machine translation and summarization: BLEU is a precision measure and ROUGE-N an n-gram recall ([ROUGE, Lin 2004](https://aclanthology.org/W04-1013/)). BERTScore replaces exact matching with contextual embeddings and reports better agreement with human judgments on translation and captioning ([arXiv 1904.09675](https://arxiv.org/abs/1904.09675)). BLEURT is a third kind: a BERT model fine-tuned on human ratings ([arXiv 2004.04696](https://arxiv.org/abs/2004.04696)). The measured case for a judge is summarization: on SummEval, ROUGE-L and BERTScore reach average Spearman correlations with human ratings of about 0.17 and 0.23 against 0.51 for G-Eval with GPT-4 (the baseline averages are quoted by a secondary site). Those ratings are coherence, consistency, fluency and relevance, not agreement with a fixed reference. DeepEval's FAQ and Arize's docs say the same for chat, as vendor positions without a measurement. Outside summarization the evidence is thin: a legal summarization study found ROUGE-L and a judge tied at 0.26.

## 4. How my four criteria map

This table is my reasoning, not a lecture or vendor claim.

| Criterion | First check | Then | Why |
|---|---|---|---|
| Correctness | Code: compare facts, store state or tool results to known data | `GEval` with `evaluation_steps` and an expected output for the free-text part | The lecture's demo checks what the app saved before judging the wording |
| Helpfulness | `GEval` on a short rubric | Human labels on a sample | No reference text exists for "useful" |
| Consistency (same answer again) | Compare runs: fixed fields by code, wording by embedding similarity | `pass^k` over repeated runs | Needs no judge for the stable part |
| Temporal consistency (no contradiction across turns or sessions) | Code for values that must not change (dates, amounts, ids) | `ConversationalGEval` or a conversational DAG for claims | Contradiction needs reading, but a fixed value is a lookup |

The lecture agrees on the order: use deterministic graders where possible (a schema, the application state, keywords only for something specific that must appear), then an LLM when that is "not possible or too fragile", and score the full trajectory because outcome-only scoring hides problems.

## Cautions

- **Logprobs on my judge.** DeepEval weights the score only if the judge model returns logprobs. My judge is gpt-5.4-mini on Azure. Azure documents `top_logprobs` as 0 to 20, but community and third-party reports say GPT-5.x reasoning models accept `logprobs` only at reasoning effort `none`, and one report found no logprobs even then on GPT-5.1. I found no Azure page that settles it for gpt-5.4-mini, so the check on my deployment has not been run.
- **Repeated runs cost money.** `pass^k` needs k runs per case. The lecture says evals must be optimized because they cost time and money.
- **BERTScore between runs hides changed facts.** It screens wording drift, and it can score a wrong date or a negated sentence as close. I pair it with a code check on fixed values. It runs on a local embedding model, so the cost is compute and no judge tokens leave my network.
- **A weak eval can lie.** The lecture links a "too easy eval" example. A judge that agrees with itself says nothing about humans, so I keep a labelled sample.

## Summary

- `GEval` fits rubric questions (helpfulness, contradiction across turns). `evaluation_steps` make it steadier than `criteria`.
- Code checks go first for facts, state and fixed values. ROUGE, BLEU and BERTScore are a cheap screen when a reference text exists.
- I measure reliability with `pass^k` and check the judge against human labels.

## Open questions

- Does my gpt-5.4-mini deployment return logprobs at the reasoning effort I use, so the weighted score is in use?
- On my own conversations, what BERTScore threshold separates harmless rewording from a changed answer, and how much cheaper is a BERTScore per case than one judge call?
- How many labelled cases make a judge-agreement check worth trusting?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | G-Eval = prompt, generated reasoning steps, score weighted by token probabilities | **Agrees** | [arXiv 2303.16634](https://arxiv.org/abs/2303.16634), abstract through a search summary | 2026-12-06 |
| 2 | `criteria` and `evaluation_steps` cannot be combined | **Agrees** | DeepEval docs through Context7 (code comment and parameter text) | 2026-12-06 |
| 3 | The weighted score needs logprobs, else an integer | **Agrees** for TypeScript; Python path not read. Verify before presenting | [TypeScript README](https://github.com/confident-ai/deepeval/blob/main/typescript/src/metrics/README.md), [metrics page](https://github.com/confident-ai/deepeval/blob/main/docs/content/docs/(custom)/metrics-llm-evals.mdx) | 2026-12-06 |
| 4 | gpt-5.4-mini on Azure returns logprobs | **Unverified**: the Azure chat reference lists `logprobs` and `top_logprobs`, but community and third-party reports limit GPT-5.x reasoning models to reasoning effort `none`. Verify before presenting | Search summaries of [Microsoft Learn](https://learn.microsoft.com/en-us/rest/api/microsoft-foundry/azureopenai/chat) and OpenAI community threads | 2026-12-06 |
| 5 | DeepEval has no built-in ROUGE metric, only a custom `BaseMetric` over its `Scorer` | **Agrees** | DeepEval FAQ and custom-metric page through Context7 | 2026-12-06 |
| 6 | An LLM judge correlates better with human ratings than ROUGE or BLEU | **Agrees** on summarization (SummEval: G-Eval 0.514, ROUGE-L about 0.165, BERTScore about 0.225, baselines from a secondary site, check Table 1). **Unverified** for chat: DeepEval and Arize claim it without a measurement, and a legal summarization study tied ROUGE-L with a judge. Verify before presenting | [arXiv 2303.16634](https://arxiv.org/abs/2303.16634), DeepEval FAQ, Arize docs, search summaries | 2026-12-06 |
| 7 | BERTScore tracks human judgment better than earlier metrics | **Agrees** on translation and captioning only | [arXiv 1904.09675](https://arxiv.org/abs/1904.09675), abstract through a search summary | 2026-12-06 |
| 8 | pass^k is the chance that all k runs succeed | **Agrees** | [arXiv 2406.12045](https://arxiv.org/abs/2406.12045), search summary | 2026-12-06 |
| 9 | Deterministic graders first, LLM when not possible, score the full trajectory | **Lecture-specific**, matches the Phoenix split into code and LLM evaluators (search summary) | S02E05 lesson, Evaluation part | 2026-12-06 |
| 10 | BERTScore between runs is a usable consistency screen | **Agrees** for wording drift: SelfCheckGPT has a BERTScore variant that compares a response with sampled responses ([arXiv 2303.08896](https://arxiv.org/abs/2303.08896)); a consistency protocol and a repeatability metric use BERTScore and embedding cosine across runs. Search summaries only, verify before presenting | Search summaries of the SelfCheckGPT abstract, a PMC consistency protocol and a medRxiv preprint | 2026-12-06 |
| 11 | BERTScore catches changed facts | **Differs**: the BERTScore paper says it struggles with factual errors (a swapped language, a wrong weekday), and a negation study finds BERT-based metrics insensitive to negation | [arXiv 1904.09675](https://arxiv.org/abs/1904.09675) through a search summary; negation study not read | 2026-12-06 |

## Sources

- S02E05 written lesson and transcript. [DeepEval metrics](https://github.com/confident-ai/deepeval/blob/main/docs/content/docs/(custom)/metrics-llm-evals.mdx) and [data privacy](https://github.com/confident-ai/deepeval/blob/main/docs/content/docs/data-privacy.mdx) pages, read through Context7.
- [G-Eval](https://arxiv.org/abs/2303.16634) · [BERTScore](https://arxiv.org/abs/1904.09675) · [ROUGE](https://aclanthology.org/W04-1013/) · [tau-bench](https://arxiv.org/abs/2406.12045)
- My own reasoning: the criteria mapping in section 4 and the order-of-use diagram.
