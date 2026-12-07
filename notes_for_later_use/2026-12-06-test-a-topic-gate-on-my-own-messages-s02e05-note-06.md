# Test a topic gate on my own messages

Date: 2026-12-06
Topic: Keeping users on topic. Note 06 says no mechanism guarantees topic scope, and a small local classifier is the default gate with a decision model or LLM judge for borderline cases
Lecture: S02E05 Agent Reliability, part "Guardrails"

Related: [W2L5 06 Keeping users on topic](../Week2_Lecture_5_Agent_Reliability/06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) · [W2L5 05 Guardrails by intervention point](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [W2L5 02 Jev as a hosted model](../Week2_Lecture_5_Agent_Reliability/02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [Reminders index](README.md)

I want to come back to this and measure it. Take a set of my real user messages with business details abstracted, label each on topic, off topic or borderline, and run three gates on it: a small local classifier, a decision model and my LLM judge. Compare false positives and false negatives per threshold, and add reworded variants of the off-topic ones. Check whether my Azure deployment already filters output before I pay for a second scan.

```mermaid
flowchart LR
    L["Label my messages<br/>on, off, borderline"] --> G["Run three gates"]
    G --> M["False positives and negatives per threshold"]
    M --> R["Add reworded off-topic cases"]
    M --> D{"Does the decision model beat the local classifier?"}
    style D fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L5 06 Keeping users on topic](../Week2_Lecture_5_Agent_Reliability/06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) | Four kinds of inappropriate use, the options, the decision-model comparison |
| [W2L5 05 Guardrails by intervention point](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Which case is protected by what, and the latency levers |
| [W2L5 02 Jev as a hosted model](../Week2_Lecture_5_Agent_Reliability/02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) | Hosting, price and weaknesses of the decision model |

Open: how many of my real messages are borderline, and what a miss costs.
