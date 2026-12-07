# 02. Jev is a typed decision model with no documented self-hosted route: cheap, fast and typed, so I use it as a first-stage screen and not as a replacement for an LLM judge

> TypeSafe's Jev answers typed questions in one pass at $0.042 per million input tokens with free output, but the sources I read document only TypeSafe's US-hosted API and no Docker or on-premises route (Azure can only call it through an OpenAPI tool), and independent studies find it wording-sensitive and attackable.

Related: [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [04 Local eval stack](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) · [01 G-Eval and the metrics around it](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [W2L2 04 Jev and Microsoft-Decision-1](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) · [W2L2 01 LLM vs classification](../Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [06 Keeping users on topic](06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md)

Source: S02E05 lesson and transcript (Jev as a guardrail and as a rubric judge). TypeSafe's models page, data-processing page, OpenAPI file, launch post and pricing and enterprise pages, plus the Telnyx, TrueFoundry, LLM Gateway and Cloudflare pages, read through fetch agents on 2026-12-06. Preprints as abstracts or search summaries. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Jev | TypeSafe's hosted decision model, ids `jev-1.14.0` and `jev-1.13.0`, alias `jev-latest` | System One model | An open-weight model |
| LLM judge | A generative model that scores a reply with a rubric, such as G-Eval on gpt-5.4-mini | Generative judge | A decision model |
| `state`, question | The text to judge and the typed questions about it. Types: `noul` (yes/no probability), `choice`, `score`, `box` (1.14 only) | Request body | The prompt |
| RLCD | Reinforcement Learning for Calibrated Decisions, TypeSafe's stated training method | Calibration training | A proven calibration result |
| Long-context mode | Header that lifts limits from 64k per request and 32k per question to 262k | Danger-zone header | A different model |
| Zero data retention | The provider keeps no copy of my inputs after the call | ZDR | Not training on my data |
| Standard contractual clauses | EU-approved terms for sending personal data outside the EU | SCCs | A residency guarantee |
| Gateway | A proxy that gives several models one API: TrueFoundry, LLM Gateway | Router | The model host |
| Prompt injection | Input that smuggles in instructions, here an opinion or a command inside the judged text | Context attack | A type error |
| Docker | Software that runs an app in an isolated container | Container runtime | A virtual machine |
| OpenAPI tool | A tool an agent calls through an OpenAPI file, the standard description of a web API | API tool | A tool the model wrote |
| VPC | Virtual private cloud: a private network section inside a cloud provider | Private cloud | On-premises |
| CPU, GPU | The general processor and the graphics processor that runs models fast | Compute | Memory |

## 1. The problem

I want to know what Jev offers over my LLM judge, and what I must accept to run it. **Why choose it, and can it run in Docker, in Azure or in my network?**

## 2. What Jev is, as documented

| Item | Value | Source |
|---|---|---|
| Models | `jev-1.14.0`, `jev-1.13.0`. `jev-latest` and `jev-preview` both point to 1.14.0 | [Models page](https://docs.typesafe.ai/models) |
| Limits | 64k tokens per request, 32k per question, 262k with the long-context header, no separate question cap, up to 255 choice options and 10 score levels | same, [OpenAPI](https://api.typesafe.ai/openapi.json) |
| Input | Text and PNG or JPEG images | same |
| Price | $0.042 per million input tokens, output free | [Pricing](https://typesafe.ai/pricing) |
| Speed | 70 to 500 ms per decision, a vendor claim | [Launch post](https://typesafe.ai/blog/introducing-system-one-models-and-jev) |
| Endpoints | `POST /v1/systemone` and `GET /v1/models` on `https://api.typesafe.ai` only, Bearer key | OpenAPI |

## 3. Why Jev over an LLM judge, and why not

| Dimension | LLM judge | Jev |
|---|---|---|
| Output | Text I parse. G-Eval's weighted score needs logprobs ([01](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md)) | A typed answer with probabilities on every output |
| Cost | Output tokens too | 1,000 cases of 1,500 input tokens cost about $0.06 (my arithmetic from the price) |
| Reason in words | Yes | No string generation |
| Accuracy | Stronger on logical and instruction inconsistency | Matched a large judge on some failure types ([03](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md)) |
| Robustness | Also injectable | One unverified opinion in the input flips 12.1% of decisions in [JevAdvBench](https://arxiv.org/abs/2609.31142) (abstract fragment, unverified) |

```mermaid
flowchart TD
    Q["A rubric to score at scale"] --> R{"Do I need a reason in words?"}
    R -- "Yes" --> L["LLM judge"]
    R -- "No" --> D{"May the text leave my network?"}
    D -- "No" --> O["Local decision model or local judge"]
    D -- "Yes" --> J["Jev as a first stage"]
    J --> U{"Unsure or flagged?"}
    U -- "Yes" --> L
    U -- "No" --> V["Record the verdict"]
    style J fill:#2a7,stroke:#2a7,color:#fff
    style D fill:#d44,stroke:#d44,color:#fff
```

## 4. Hosting options

```mermaid
flowchart LR
    A["My app"] --> T["TypeSafe API, US"]
    A --> F["Foundry agent<br/>OpenAPI tool"] --> T
    A --> G["Gateway: TrueFoundry"] --> T
    A --> O["Ollama in Docker<br/>open decision model"]
    A --> M["Decision-1 in Foundry<br/>Datazone"]
    style T fill:#d44,stroke:#d44,color:#fff
    style O fill:#2a7,stroke:#2a7,color:#fff
    style M fill:#888,stroke:#888,color:#fff
```

| Route | Who runs the model | What I know |
|---|---|---|
| TypeSafe API | TypeSafe | Hosted in the US per the privacy policy. The data-processing page adds EU standard contractual clauses and a UK addendum, and refers to a trust center for subprocessors and hosting cloud, which I did not read. No regional endpoint |
| Enterprise plan | TypeSafe | Zero data retention, a BAA (a HIPAA data agreement), single sign-on, higher limits, a SOC 2 Type II report on request. Not trained on customer requests, and no per-customer fine-tuning |
| Azure | TypeSafe | A Foundry agent calls Jev as an OpenAPI tool pointing at `api.typesafe.ai`, so the data leaves Azure for TypeSafe. Jev is not in the Foundry catalog. Decision-1 is Microsoft's own model ([W2L2 04](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md)) |
| Gateways | TrueFoundry forwards to TypeSafe. LLM Gateway implies it. Telnyx says it "manages the underlying models" and does not say where they run | Telnyx exposes `decision-flash` and `decision-pro` aliases and warns of different predictions. A claim that Jev runs on Cloudflare Workers AI is unconfirmed, as Cloudflare's listing shows its own Clef models |
| Docker or on-premises | Nobody documented | No page offers weights, a VPC or a container. "The same weights serve every account." The enterprise FAQ asks about a VPC and its answer did not reach me |

**Local Docker with an open model.** Ollama has a System One API at `localhost:11434/v1/systemone` for models such as `nimble` and `Tev`, which are not Jev. CPU: `docker run -d -v ollama:/root/.ollama -p 11434:11434 ollama/ollama`. GPU adds `--gpus=all` and the NVIDIA container toolkit, and Docker Desktop on macOS has no GPU passthrough. PayPal.AI describes an in-house judge on a rank-16 LoRA adapter over a frozen backbone that judged 1,000 sessions in about 3 minutes on one GPU ([arXiv 2610.29052](https://arxiv.org/abs/2610.29052)).

**CPU or GPU.** The decision runs in one pass and returns one token. No source gives CPU latency. My estimate: weights take about parameters times bytes per weight, so a 9B model is about 4.5 GB at 4-bit and 18 GB at 16-bit, before context. I would measure latency on my cases.

**Azure with an open model.** Foundry managed compute runs open and custom-weight models on dedicated GPUs, with quota per accelerator family (H100_80GB, A100_80GB, MI_300_192GB), in preview without an SLA (search summary of [Microsoft docs](https://learn.microsoft.com/en-gb/azure/foundry/how-to/deploy-models-managed)).

## 5. Risks I accept

- **Attacks.** An abstract fragment reports that a single unverified opinion flips 12.1% of decisions and pushes 38% of confident answers below 0.8 ([JevAdvBench](https://arxiv.org/abs/2609.31142); unverified, verify before presenting). A schema-valid choice can still cause a policy-violating state change ([Poisoned into Action](https://arxiv.org/abs/2610.15537)). Jev stays vulnerable to security and privacy threats despite typed outputs ([Hidden Risks of Jev](https://arxiv.org/abs/2610.04985)). So a Jev verdict never triggers an action alone.
- **Wording.** Models follow option names over definitions ([03](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md)).
- **Marketing claims.** "Zero hallucinations" and "193.6x faster, 444.6x cheaper" come from TypeSafe. Its reference answers are two large models, not human labels.

## Summary

- Jev is cheap, fast and typed, and it cannot explain itself.
- It runs only as TypeSafe's US API, also through Azure and gateways. A local Docker route needs an open decision model.
- I use it as a screen on abstracted data, with an LLM judge for the rest.

## Open questions

- Who are TypeSafe's subprocessors and where do they host, per the trust center?
- Will TypeSafe run Jev in my own VPC or tenant, and under which terms?
- What latency does a 4B to 9B decision model reach on my CPU and on one GPU?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Ids, limits, price and question types as in section 2 | **Agrees**, read through a fetch agent. Release date conflicts: October 14 in the changelog, September 15 in an example | [Models](https://docs.typesafe.ai/models), [OpenAPI](https://api.typesafe.ai/openapi.json) | 2026-12-06 |
| 2 | Jev can run in Docker, in Azure or on-premises | **Unverified**: nothing documented. Verify before presenting | TypeSafe pages above, enterprise FAQ unanswered | 2026-12-06 |
| 3 | Hosted in the US, EU clauses, zero retention on enterprise | **Agrees** for the pages read. Trust center and zero-retention terms not read | [Privacy](https://typesafe.ai/legal/privacy-policy), [data processing](https://typesafe.ai/legal/data-processing) | 2026-12-06 |
| 4 | Azure calls TypeSafe through an OpenAPI tool | **Agrees** | [Microsoft post](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/using-jev-with-agents-in-microsoft-foundry-for-model-evaluation/4559851) | 2026-12-06 |
| 5 | TrueFoundry forwards to TypeSafe. Telnyx and LLM Gateway host or forward | **Agrees** for TrueFoundry, **unverified** for the others | [TrueFoundry](https://www.truefoundry.com/docs/ai-gateway/typesafe), [Telnyx](https://developers.telnyx.com/docs/inference/decision-models.md), [LLM Gateway](https://docs.llmgateway.io/features/system-one) | 2026-12-06 |
| 6 | Jev runs on Cloudflare Workers AI | **Unverified**: TrueFoundry says so, Cloudflare's listing does not show it | [Cloudflare models](https://developers.cloudflare.com/workers-ai/models/) | 2026-12-06 |
| 7 | 12.1% flips and 38% below 0.8 under one injected opinion | **Unverified**: abstract fragments via search summary | [arXiv 2609.31142](https://arxiv.org/abs/2609.31142) | 2026-12-06 |
| 8 | Typed outputs do not remove attacks | **Agrees** with two abstracts, results not read | [2610.04985](https://arxiv.org/abs/2610.04985), [2610.15537](https://arxiv.org/abs/2610.15537) | 2026-12-06 |
| 9 | "Zero hallucinations", 193.6x faster, 444.6x cheaper | **Unverified**: vendor claims, no independent measurement read | TypeSafe launch post | 2026-12-06 |
| 10 | Ollama Docker commands and the System One route | **Agrees** | [Ollama Docker](https://github.com/ollama/ollama/blob/main/docs/docker.mdx), [System One API](https://docs.ollama.com/api/systemone.md) | 2026-12-06 |
| 11 | Foundry managed compute hosts custom weights | **Unverified**: search summary, in preview | Microsoft deploy page above | 2026-12-06 |

## Sources

- S02E05 lesson and transcript. TypeSafe: [models](https://docs.typesafe.ai/models), [OpenAPI](https://api.typesafe.ai/openapi.json), [pricing](https://typesafe.ai/pricing), [launch post](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [privacy](https://typesafe.ai/legal/privacy-policy), [data processing](https://typesafe.ai/legal/data-processing).
- Integrators: TrueFoundry, Telnyx, LLM Gateway, Cloudflare (links in the table). Preprints: 2609.31142, 2610.15537, 2610.04985, 2610.29052.
- My own reasoning: the cost arithmetic, the CPU and GPU estimate and the decision diagram in section 3.
