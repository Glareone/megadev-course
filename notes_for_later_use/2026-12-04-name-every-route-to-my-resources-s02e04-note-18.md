# Name every route to my resources

Date: 2026-12-04
Topic: access hygiene for agents. Note 18 says a resource is protected only where code owns the only route to it, and contracts give that code fields it can check
Lecture: S02E04 Multi-Agent Collaboration, the structure and contracts texts and figures

Related: [W2L4 18 Code owns the only way in](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) · [W2L1 05 Instructions and enforcement](../Week2_Lecture_1_Agent_Primitives/05_Instructions_Five_Parts_And_Enforcement.md) · [Reminders index](README.md)

I want to come back to this and review it. Take one resource an agent of mine can reach, with business details abstracted. List every route to it, including shell, files, direct credentials, copies and summaries. Check which route skips the gate, whose rights apply, who sets the identity fields and who can write the log. Then pick the first fix.

```mermaid
flowchart LR
    R["Pick one resource"] --> L["List every route to it"]
    L --> Q{"Does a route skip the gate?"}
    Q -->|"yes"| F["Close it or move the credential"]
    Q -->|"no"| C["Check rights, identity fields and log"]
    F --> C
    C --> H["Add a health check"]
    style Q fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 18 Code owns the only way in](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) | Seven principles, where the gate sits, effective rights, contracts and identity fields |
| [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) | The tool boundary per caller |
| [W2L1 05 Instructions and enforcement](../Week2_Lecture_1_Agent_Primitives/05_Instructions_Five_Parts_And_Enforcement.md) | What code must enforce |

Open: which resource has two routes today, how the originating user survives a chain of calls, and what permissions a derived document gets.
