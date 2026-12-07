# 06. Keeping users on topic is a classifier gate plus scoped tools, not a guarantee, and a small local classifier is my default for privacy and cost, until I compare it with a decision model on my labels

> No mechanism guarantees that a user only talks about allowed topics. I can gate the message cheaply, limit what the agent can do off topic, and watch the rate of misuse.

Related: [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [02 Jev as a hosted model](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [W2L2 01 LLM vs classification](../Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md) · [W2L2 04 Jev and Microsoft-Decision-1](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) · [W2L2 06 Workflow vs LangGraph](../Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md)

Source: S02E05 lesson and transcript, Microsoft Learn (Foundry Task Adherence), OpenAI Guardrails, NVIDIA NeMo Guardrails, and papers on off-topic detection. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Topic scope | The subjects my agent may discuss | Off-topic or scope guardrail, topical rail | Capability scope |
| Capability scope | The tools and data the agent can reach | Least privilege | A conversation rule |
| Topic gate | A check that labels a message on topic or off topic before the agent runs | Topic control, intent gate | A harm filter |
| Decision model | A model that answers a closed question in one pass with a probability, such as Jev | System One model | A chat model |
| Embedding classifier | A small model on text vectors, trained on my labeled examples | Intent classifier | A zero-shot LLM |
| Task adherence | Foundry's flag for a tool call that does not match the user's intent | Task misalignment | A topic check |
| False positive | An on-topic message blocked | Over-refusal | A missed attack |
| False negative | An off-topic message let through | Miss | A false alarm |
| Multi-turn drift | A talk that slides off topic over several turns | Topic drift | One bad message |
| Moderation | Checks for policy-violating content, such as omni-moderation | Content safety | Topic scope |

## 1. The problem

How does industry find and limit inappropriate use of an agent, and can I **guarantee** users stay on topic? Is a decision model the right gate?

## 2. Four things hide in "inappropriate use"

| Problem | Example | What holds it |
|---|---|---|
| Off-topic talk | A support bot asked for poems | A topic gate. Odds only |
| Out-of-scope action | A bot asked for another customer's order | Capability scope in code: [05](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) |
| Policy-violating content | Abuse that can get the provider account banned | Moderation model. The lecturer calls it critical |
| Cost abuse | A long loop of free-form requests | Rate limits and budgets per user (mine) |

Only the second is enforceable. In the lecturer's demo a user claims to be someone else, and the tool refuses because it uses the identity from the app. The topic itself is natural language, so a gate gives a rate of misses and not a guarantee. A decision model, a small classifier and an LLM judge all misclassify some inputs.

## 3. Options the industry uses

| Option | How it works | What I know |
|---|---|---|
| Prompt scope rule | "Only discuss X" in the system prompt | Odds only. The lecturer reminds the model each turn that input is data |
| Embedding or cross-encoder classifier | Trained on on-topic and off-topic examples | A GovTech paper fine-tunes these on synthetic data and reports fewer false positives than heuristics |
| Topic-control model | A small model reads the topic rules and the message and answers `on-topic` or `off-topic` | NVIDIA NemoGuard 8B Topic Control checks input only and a blocked message gets a fixed refusal (search summary) |
| LLM judge | An LLM compares the message with the scope | OpenAI Guardrails ships an Off Topic Prompts check with a confidence threshold (reference page) |
| Decision model | Jev with a `choice` question: allowed topics plus "other" | Cheap and typed. See [02](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) |
| Task adherence | Compares the proposed tool call with the user's intent | Foundry preview. It guards actions and does not judge the topic |

A routing benchmark found an MLP on embeddings reached about 88% at under 4 ms, an LLM about 91% at 62 ms locally and 669 ms through a remote API (search summary, a routing task and not topic control).

## 4. Is a decision model the right choice?

| Criterion | Decision model (Jev) | Small local classifier | LLM judge |
|---|---|---|---|
| Fits a closed label set | Yes | Yes | Yes |
| Data stays in my network | **No**: TypeSafe API in the US | Yes | Only with a local model |
| Cost per check | $0.042 per million input tokens | My hardware | Output tokens too |
| Needs my labeled examples | No | Yes | No |
| Handles new topics | By rewriting the question | Needs retraining | By rewriting the rule |
| Known weakness | Option names outweigh definitions. One unverified opinion flips 12.1% of decisions (abstract fragment, unverified) | Narrow to its training data | Slower, wording drift |

**My answer.** The shape fits, because "on topic or not" is a closed question. The hosting does not: user messages are the most sensitive text I handle, and Jev has no documented local route. So the default is a small local classifier with my labeled examples, a decision model or an LLM judge for borderline scores, and a human sample for the rest. I found no study of Jev on topic control, so I measure it on my own cases.

```mermaid
flowchart TD
    M["User message"] --> D["Code checks<br/>card numbers, allowlists"]
    D --> C["Local topic classifier"]
    C -- "clear on topic" --> A["Agent with scoped tools"]
    C -- "clear off topic" --> R["Refuse or redirect"]
    C -- "borderline" --> J["Decision model or LLM judge"]
    J --> A
    J --> R
    A --> L["Log rule, user, verdict"]
    R --> L
    L --> S["Sampled review and evals"]
    style C fill:#2a7,stroke:#2a7,color:#fff
    style J fill:#888,stroke:#888,color:#fff
```

## 5. How I identify misuse over time

- **Log every verdict** with user, rule and score. The lecturer wants each input tied to a user.
- **Classify with the conversation, not only the last message.** The lecturer's card check reads the latest message. Drift needs the history, and NVIDIA trained its topic model on multi-turn dialogs (search summary).
- **Track the off-topic rate** per user and per day, and sample flagged and passed cases for an offline judge. [Note 03](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) holds the agreement checks.
- **Build a test set** of on-topic, off-topic and borderline messages plus rewordings, and report false positives and false negatives per threshold. Rerun it when the model or prompt changes, as the lecturer does with security evals.
- **Decide the refusal.** Refuse, redirect or hand over to a person. A wrong refusal costs a real user.

## Summary

- No mechanism guarantees topic scope, so capability scope in code carries the weight.
- A small local classifier gates the message, a decision model or LLM judge handles borderline cases, and I watch the misuse rate.

## Cautions

- A topic gate is a probabilistic filter. Adaptive attackers broke 12 published defenses above 90% for most ([05](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md)), and those were injection and jailbreak defenses, not topic gates. I assume a determined user gets through, so capability scope carries the weight.
- Off-topic questions that touch no tool or data cost tokens and nothing else. Spending on a gate for them can exceed the harm.

## Open questions

- How many of my real messages are borderline, and what does a miss cost?
- Does Jev beat a small embedding classifier on my labeled set?
- Do I need a moderation call at all, or does the provider filter cover the account-ban risk?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Moderation and decision models check input and output. Moderation protects the account | **Lecture-specific** | S02E05 lesson | 2026-12-06 |
| 2 | Tool identity from the app, not the chat | **Agrees**, OWASP LLM06 | S02E05 transcript, [LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | 2026-12-06 |
| 3 | Task adherence flags misaligned tool calls, preview | **Agrees** through a search summary. Page not read | [Task adherence](https://learn.microsoft.com/azure/foundry/guardrails/task-adherence) | 2026-12-06 |
| 4 | OpenAI Guardrails has an Off Topic Prompts check with a threshold | **Agrees** through a search summary. Verify the current options | [Reference](https://guardrails.openai.com/docs/ref/checks/off_topic_prompts) | 2026-12-06 |
| 5 | NemoGuard 8B Topic Control: input only, on-topic or off-topic | **Unverified**: search summary. Verify before presenting | [NVIDIA tutorial](https://docs.nvidia.com/nemo/guardrails/latest/get-started/tutorials/nemoguard-topiccontrol-deployment) | 2026-12-06 |
| 6 | Fine-tuned embedding and cross-encoder models cut false positives | **Unverified**: abstract through a search summary | [arXiv 2411.12946](https://arxiv.org/abs/2411.12946) | 2026-12-06 |
| 7 | MLP 88% under 4 ms against LLM 91% at 62 ms or 669 ms | **Unverified**: search summary, a routing task | [arXiv 2505.14524](https://arxiv.org/abs/2505.14524) | 2026-12-06 |
| 8 | Jev hosting, price and weaknesses | **Unverified** for the attack and wording figures, as in [02](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) | TypeSafe pages, JevAdvBench abstract | 2026-12-06 |
| 9 | No guarantee for a natural-language topic scope | **Unverified**: my inference from classifier error rates and adaptive attacks | [arXiv 2510.09023](https://arxiv.org/abs/2510.09023) | 2026-12-06 |

## Sources

- S02E05 lesson and transcript. The pages in the table above. Dataset for topic following: CantTalkAboutThis, [arXiv 2404.03820](https://arxiv.org/abs/2404.03820) (search summary).
- My own reasoning: the four problem types, the default of a local classifier and the cost-abuse row.
