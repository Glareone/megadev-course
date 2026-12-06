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
    style N01 fill:#2a7,stroke:#2a7,color:#fff
    style N02 fill:#d44,stroke:#d44,color:#fff
    style N05 fill:#2a7,stroke:#2a7,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01_GEval_Scores_Rubrics_Code_Checks_Come_First.md](01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) | G-Eval and the metrics around it | G-Eval and DeepEval's `GEval` score rubrics; code checks come first; ROUGE, BLEU and BERTScore need a reference text; my four criteria mapped to the right check | g-eval, deepeval, deterministic checks, rouge, bleu, bertscore, pass^k, logprobs |
| [02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) | Jev, the TypeSafe model | Jev is a US-hosted API only, cheap, fast and typed; it has no documented Docker, Azure or on-premises route, so I use it as a first-stage screen on abstracted data and keep an LLM judge for the rest | jev, typesafe, hosting, docker, azure, llm judge, residency, attacks |
| [03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) | Jev as a first-stage judge | Jev answers a rubric as yes/no probabilities, choices or ordered scores; it screens before G-Eval, plugs into DeepEval and Phoenix as a custom metric, needs kappa on my labels, and is hosted by TypeSafe | jev, decision model, noul, cascade, kappa, deepeval, phoenix, hosting |
| [04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) | Local eval stack | Phoenix, Langfuse, Opik, promptfoo and DeepEval run in my network and send only the judge call out; each telemetry, update and download default is switched off, and client data goes to a local judge | self-hosted, data residency, telemetry, judge endpoint, phoenix, langfuse, local judge, hugging face offline |
| [05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Guardrails by intervention point | Guardrails sit at input, tool call, tool response, output and render; I bind tool arguments and egress in code, keep cheap code checks on output, drop duplicate harm scans, and cut latency without cutting protection | guardrails, intervention points, content safety, prompt shields, spotlighting, egress, rule of two, latency |
| [06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md](06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) | Keeping users on topic | No mechanism guarantees topic scope; a small local classifier is the default gate, a decision model or LLM judge handles borderline cases, and capability scope carries the weight | topic scope, off-topic, decision model, classifier, task adherence, misuse, moderation |
