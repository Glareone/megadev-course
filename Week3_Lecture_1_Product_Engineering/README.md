# Week 3, Lecture 1: Mechanics behind product engineering

> When agents write the code, my work moves toward deciding what to build, owning it, and checking that the user can do the job.

Source: the S03E01 written lesson and the transcript of Kent's talk that opens the week. Related: [Week 2, Lecture 5: Agent reliability](../Week2_Lecture_5_Agent_Reliability/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    S["Shift: output to outcome"] --> W["Ownership"]
    W --> J["Judgment"]
    J --> T["Systems thinking:<br/>primitives"]
    T --> L["Leverage:<br/>telemetry, feedback, environment"]
    S --> N01["01 Factory and ownership"]
    L --> N02["02 Connect the data"]
    N01 --> N03["03 Act, ask or advise"]
    N02 --> N03
    L --> N04["04 PR quality and the ticket"]
    N03 --> N04
    N04 --> N05["05 What others recommend"]
    style N01 fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_A_Factory_Raises_The_Level_I_Work_At_Owning_The_Outcome_Is_A_Separate_Step.md) | A factory raises the level I work at, owning the outcome is a separate step | Coder to engineer to product engineer, the two axes of "moving up", what industry sources delegate and keep | product engineer, software factory, dark factory, delegation, abstraction, harness |
| [02](02_Connect_The_Agent_To_The_Data_And_Let_It_Fetch_What_Each_Step_Needs.md) | Connect the agent to the data and let it fetch what each step needs | Four moments of data, access against context, the lethal trifecta | connections, context, just-in-time, telemetry, production data, lethal trifecta |
| [03](03_Risks_Of_Delegating_Work_to_Agent.md) | Risks of delegating work to an agent: it acts, asks or only advises, and code enforces the level | Three autonomy levels, the factors that set them, what actually blocks an action | risk, autonomy levels, approval, permissions, hooks, sandbox, credentials |
| [04](04_PR_Quality_Starts_In_The_Ticket_Because_Reviewers_Check_Only_The_Intent_They_Are_Given.md) | PR quality starts in the ticket, because reviewers check only the intent they are given | Ticket criteria, what each reviewer reads, evidence per criterion, PR size | pull request, code review, CodeRabbit, Superpowers, Haiku, Jira, acceptance criteria |
| [05](05_Small_Changes_Short_Concrete_Comments_And_A_Real_Human_Gate_Are_What_Others_Recommend_For_Change_Quality.md) | Small changes, short concrete comments and a real human gate are what others recommend for change quality | Review guidance, studies of AI review, vendor measurements, a loop to measure my own | code quality, small batches, DORA, review comments, churn, human gate |
