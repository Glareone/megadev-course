# Redraw one of my approval flows as a DAG

Date: 2026-12-04
Topic: HITL as a directed acyclic graph. Note 22 says approval is a node that holds only for the approved version, and a gate in code enforces it
Lecture: S02E04 Multi-Agent Collaboration, dependencies and the DAG

Related: [W2L4 22 HITL as a DAG](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/22_HITL_As_DAG_Directed_Acyclic_Graph.md) · [W2L4 21 Control per step](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) · [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [Reminders index](README.md)

I want to come back to this and review it. Take one approval flow of mine, with business details abstracted. Draw its steps, what runs in parallel and what waits. Find where the whole run pauses although only one branch needs to. Check what an edit after approval does today, whether the approval is tied to a hash, and who holds the credential. Test in LangGraph whether a branch beside a waiting interrupt moves on, and that nothing before the interrupt runs twice with an effect. Testing means running code, so I decide on that first.

```mermaid
flowchart LR
    F["Pick an approval flow"] --> D["Draw it as a DAG"]
    D --> W["Find needless whole-run pauses"]
    D --> H{"Is approval bound to a hash?"}
    H --> C["Check who holds the credential"]
    W --> T["Test branches and re-run in LangGraph"]
    style H fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 22 HITL as a DAG](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/22_HITL_As_DAG_Directed_Acyclic_Graph.md) | Approval node, version binding, state machine, engines, rules for model-drawn graphs |
| [W2L4 21 Control per step](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) | Lanes, quorum, approval and replanning |
| [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) | The long wait and the resume |

Open: what counts as an edit, what happens when nobody answers, and whether a model may draw the graph for any of my flows.
