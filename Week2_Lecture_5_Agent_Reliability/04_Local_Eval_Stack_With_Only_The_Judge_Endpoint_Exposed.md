# 04. A local eval stack keeps traces, datasets and scores in my network and exposes only the judge endpoint, if I switch off telemetry and downloads

> Phoenix with PostgreSQL, Langfuse, Opik, promptfoo and DeepEval run inside my network and send only the judge call out (Opik and promptfoo rest on search summaries and one telemetry page each); each still has default telemetry, update or download calls to turn off, except that a Langfuse Enterprise license key always reports telemetry, and the judge endpoint itself is where client data can leave. The switches are a first layer: an egress allowlist is the control that enforces it.

Related: [01 G-Eval and the metrics around it](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [02 Jev as a hosted model](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [W2L2 04 Jev and Microsoft-Decision-1](../Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) · [W2L2 13 LLM adapters and gateway](../Week2_Lecture_2_Building_an_Agent/13_LLM_Adapters_And_Gateway.md) · [W2L1 16 Evals for agent changes](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [15 Findings from production data](15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md)

Source: S02E05 lesson (observability, one gateway, Langfuse and Braintrust, "careful not to include data we don't want to send to the model"). Phoenix, Langfuse, DeepEval and Ollama docs through Context7, other tools as search summaries, 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Judge endpoint | The HTTP address my evals call to reach the judge model | LLM connection, provider | The eval tool itself |
| Self-hosted | I run the tool on my own servers and keep its data | On-premises | A vendor's private cloud |
| Air-gapped | A network with no outside connection at all. My stack is not, because the judge call leaves | Isolated network | Self-hosted |
| Telemetry | Usage events a tool sends to its maker | Analytics | My traces |
| Backing store | A database, cache or file store a tool needs: PostgreSQL, ClickHouse (analytics database), Redis (cache), S3-compatible blob storage | Dependency | The eval dataset |
| Control plane, data plane | The vendor's management layer and the part that holds my data | Hybrid deployment | A Kubernetes node |
| OpenAI-compatible endpoint | A server that accepts OpenAI-style requests, such as vLLM or Ollama | Custom base URL | OpenAI's own service |
| Offline mode | A switch (`HF_HUB_OFFLINE=1`) that stops Hugging Face Hub calls | Local files only | A model on my disk by default |
| Abuse monitoring | Azure OpenAI's storage and review of prompts to detect misuse | Content filtering log | Training on my data |
| Data residency | Where my data is stored and processed | Data location | Encryption |
| Phoenix | Arize Phoenix, an open-source tracing and evaluation tool | Observability tool | A model |
| DeepEval | A Python evaluation library with G-Eval metrics | Eval library | A judge model |
| Docker | Software that runs an app in an isolated container | Container runtime | A virtual machine |

## 1. The problem

My stack is Phoenix in Docker with PostgreSQL and an Azure OpenAI judge. Client conversations must not reach outside services. **Which eval tools can run fully inside my network, what still leaves by default, and where does the judge run?**

## 2. Where data goes

```mermaid
flowchart LR
    subgraph IN["Inside my network"]
        A["Agent traces"] --> P["Phoenix + PostgreSQL"]
        P --> E["Eval runner: DeepEval, Phoenix evals"]
        E --> L["Local scorers: code checks, BERTScore"]
    end
    E --> J["Judge endpoint:<br/>Azure OpenAI or a local model"]
    subgraph OUT["Leaves unless I switch it off"]
        T["Telemetry, update checks"]
        H["Hugging Face model downloads"]
        C["Vendor cloud: Confident AI, hosted Jev"]
    end
    E -.-> T
    L -.-> H
    E -.-> C
    style IN fill:#2a7,stroke:#2a7,color:#fff
    style J fill:#888,stroke:#888,color:#fff
    style OUT fill:#d44,stroke:#d44,color:#fff
```

The judge endpoint is the one deliberate exit. Everything in red is a default I check per tool.

## 3. The tools side by side

| Tool | Runs in my network | Backing stores | Judge endpoint | Source |
|---|---|---|---|---|
| Phoenix OSS | Docker Compose with PostgreSQL | PostgreSQL | `base_url`, `api_key`, `api_version` | [Docker](https://arize.com/docs/phoenix/self-hosting/deployment-options/docker), [judge](https://arize.com/docs/phoenix/evaluation/tutorials/customize-your-llm-endpoint) |
| Langfuse OSS | Docker Compose or Helm | PostgreSQL, ClickHouse, Redis, blob storage | LLM connection: Azure OpenAI or custom base URL | [self-hosting](https://langfuse.com/self-hosting) |
| Opik | Docker Compose or Helm, Apache-2.0 | Not read | Not read | Search summary |
| MLflow | Yes, Apache-2.0 | Not read | Built-in judges default to a Databricks-hosted model, others via LiteLLM | Search summary |
| DeepEval | A library in my process | None, results local | Custom `DeepEvalBaseLLM`, Azure example in the docs | [custom LLMs](https://github.com/confident-ai/deepeval/blob/main/docs/content/guides/guides-using-custom-llms.mdx) |
| promptfoo | A local CLI | Local files | Any configured provider | Search summary |
| Braintrust | Hybrid: data plane in my cloud through Terraform, control plane at Braintrust, Enterprise plan | In my cloud | Not read | Search summary |

Braintrust and Langfuse are the lecture's two examples for production observability. Braintrust fails my test of keeping everything local, since its control plane stays hosted.

## 4. What I switch off

| Tool | Setting | Effect |
|---|---|---|
| Phoenix | `PHOENIX_TELEMETRY_ENABLED=false`, `PHOENIX_ALLOW_EXTERNAL_RESOURCES=false` | No analytics, fonts, update or price checks. Providers I configure still work |
| Langfuse | `TELEMETRY_ENABLED=false` on every app container, `LANGFUSE_DISABLE_SIGNUP_ONBOARDING=true` | Stops usage reports and the newsletter step. An Enterprise license key always reports telemetry |
| DeepEval | `DEEPEVAL_TELEMETRY_OPT_OUT=1` | Stops PostHog events (event and metric names, anonymous ID, IP). Confident AI cloud is a separate opt-in |
| Opik | `OPIK_USAGE_REPORT_ENABLED=false` on the server | Stops the daily usage report. The page names no setting for the Python SDK, so I treat SDK traffic as unchecked |
| promptfoo | `PROMPTFOO_DISABLE_TELEMETRY=1`, `PROMPTFOO_DISABLE_UPDATE=1`, `PROMPTFOO_DISABLE_REMOTE_GENERATION=true`, my own judge key, no sharing or Cloud sync | The remote-generation switch is not network isolation: it does not stop telemetry, account checks, sharing, Cloud sync or red-team target requests, and remote-only plugins still call hosted inference. I would block `api.promptfoo.app`, `api.promptfoo.dev` and `a.promptfoo.app` at egress |
| Hugging Face models | `HF_HUB_OFFLINE=1` after caching the model | No Hub calls. For BERTScore I infer it works and have not tested it |

## 5. Where the judge runs

| Judge | Data leaves my network | Note |
|---|---|---|
| gpt-5.4-mini on Azure OpenAI | To my Azure tenant | Microsoft says prompts are not used for training (unverified). A Q&A answer says they are kept up to 30 days for abuse monitoring unless Modified abuse monitoring is approved. Official wording not confirmed |
| A local model behind Ollama or vLLM | No | Weaker judges and no logprobs: DeepEval's TypeScript README says Ollama falls back to integer scores |
| Prometheus 2 (7B or 8x7B open evaluator) | No | On FLASK the 8x7B reaches 0.555 correlation with humans against 0.679 for GPT-4 (search summary, unverified) |
| Hosted Jev | Yes, to TypeSafe in the US | See [02](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) |

My take, not a vendor claim: I split by data. Abstracted or synthetic cases can go to Azure or hosted Jev. Real client conversations get a local judge or an Azure setting my security team approved. The lecture's gateway idea helps here: one place where context is redacted before it reaches the trace store or the judge.

## Cautions

- Nothing here was installed or run. The MLflow and Braintrust rows and the Opik and promptfoo tool-comparison rows are search summaries; only the telemetry pages named in the fact-check were read.
- `PROMPTFOO_DISABLE_SHARING` appeared only in a third-party fork's FAQ, so I did not list it.
- A local judge changes the score. I re-measure agreement with human labels after any judge swap, as in [03](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md).

## Summary

- Tools run inside my network, and the judge call is the exit.
- I switch off telemetry, update checks and downloads per tool, then watch outbound traffic.
- Client data goes to a local judge. Abstracted data may go to Azure or hosted Jev.

## Open questions

- What does my Azure OpenAI deployment retain, and is Modified abuse monitoring approved for it?
- How close does a local judge on my hardware get to gpt-5.4-mini on my labels?
- Does `bert_score` stay silent with `HF_HUB_OFFLINE=1` and a cached model?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Phoenix runs in Docker with PostgreSQL, takes a custom judge `base_url` and has the switches above | **Agrees** | Phoenix docs through Context7 | 2026-12-06 |
| 2 | Langfuse reports telemetry unless `TELEMETRY_ENABLED=false`, Enterprise key always reports, and LLM connections take Azure or a custom base URL | **Agrees** | [Telemetry](https://langfuse.com/self-hosting/security/telemetry), docs through Context7 | 2026-12-06 |
| 3 | DeepEval sends PostHog events unless opted out | **Agrees** | [Data privacy](https://github.com/confident-ai/deepeval/blob/main/docs/content/docs/data-privacy.mdx) | 2026-12-06 |
| 4 | promptfoo: the remote-generation switch is not network isolation and does not stop telemetry, sharing, Cloud sync or target requests; hosted domains listed | **Agrees**, page read. The telemetry and update variables remain a search summary, verify before presenting | [Data handling](https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/), [Telemetry docs](https://www.promptfoo.dev/docs/configuration/telemetry/) | 2026-12-07 |
| 4b | Opik usage report is on by default and `OPIK_USAGE_REPORT_ENABLED=false` stops it. No SDK setting on the page | **Agrees**, page read | [Opik usage statistics](https://www.comet.com/docs/opik/self-host/configure/anonymous_usage_statistics) | 2026-12-07 |
| 5 | Braintrust hybrid needs Terraform and the Enterprise plan | **Unverified**: search summary. Verify before presenting | [Self-hosting](https://www.braintrust.dev/docs/admin/self-hosting) | 2026-12-06 |
| 6 | Opik is Apache-2.0 and self-hostable, and MLflow judges default to Databricks | **Unverified**: search summaries | [Opik](https://github.com/comet-ml/opik), [MLflow judges](https://docs.databricks.com/gcp/mlflow3/genai/eval-monitor/concepts/judges) | 2026-12-06 |
| 7 | Prometheus 2: 0.555 correlation with humans against 0.679 for GPT-4 on FLASK | **Unverified**: search summary | [arXiv 2405.01535](https://arxiv.org/abs/2405.01535) | 2026-12-06 |
| 8 | Azure OpenAI does not train on prompts and keeps them up to 30 days for abuse monitoring | **Unverified**: community answers, official wording unconfirmed | [Abuse monitoring](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/abuse-monitoring) | 2026-12-06 |
| 9 | `HF_HUB_OFFLINE=1` stops Hub calls, and so for `bert_score` | **Agrees** for transformers, **unverified** for `bert_score` | [Transformers installation](https://huggingface.co/docs/transformers/installation) via search summary | 2026-12-06 |
| 10 | Production observability needs one gateway and platforms such as Langfuse and Braintrust | **Lecture-specific** | S02E05 lesson | 2026-12-06 |

## Sources

- S02E05 lesson. Docs read through Context7: [Phoenix](https://arize.com/docs/phoenix/self-hosting), [Langfuse](https://langfuse.com/self-hosting), [DeepEval](https://github.com/confident-ai/deepeval), [Ollama](https://github.com/ollama/ollama).
- Search summaries: promptfoo, Opik, MLflow, Braintrust, Prometheus 2, Azure OpenAI abuse monitoring, Hugging Face offline mode.
- My own reasoning: the data-split recommendation in section 5.
