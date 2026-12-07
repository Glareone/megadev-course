# Map the lanes and the plan changes on a real task

Date: 2026-12-04
Topic: control per step and replanning. Note 21 says each step gets a lane by what a mistake costs, and the agent revises a rough plan inside rights, approvals and limits that stay fixed
Lecture: S02E04 Multi-Agent Collaboration, the video publishing example and the swimlane figure

Related: [W2L4 21 Control per step](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) · [W2L4 18 Code owns the only way in](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L2 07 Workflows on the fly](../Week2_Lecture_2_Building_an_Agent/07_Workflows_On_The_Fly_And_Todo_Lists.md) · [Reminders index](README.md)

I want to come back to this and review it. Take one real task of mine, with business details abstracted. Mark each step as plain code, agent alone, human approval or human only, and name where the gate and the credential sit. Let the agent start with a rough plan and log every change: what it observed, what it changed, and whether it tried to touch the goal, the done test, its rights or a limit. Check whether a changed action voided an earlier approval. Decide where a vote or a quorum would add anything, and which steps need two people.

```mermaid
flowchart LR
    T["Pick a real task"] --> L["Mark the lane of each step"]
    L --> G["Name gate and credential"]
    G --> R["Run and log every plan change"]
    R --> Q{"Did it touch goal, rights or limits?"}
    Q --> D["Decide quorum and two-person steps"]
    style Q fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 21 Control per step](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) | Lanes, vote against quorum, verifier and approval, the replanning loop, what may change |
| [W2L4 18 Code owns the only way in](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) | Where the gate and the credential sit |
| [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) | Asking a human and resuming days later |
| [W2L2 07 Workflows on the fly](../Week2_Lecture_2_Building_an_Agent/07_Workflows_On_The_Fly_And_Todo_Lists.md) | A model-written plan against a fixed workflow |

Open: which task to map, what counts as a changed action that needs a new approval, and how often replanning helps against how often it wanders.
