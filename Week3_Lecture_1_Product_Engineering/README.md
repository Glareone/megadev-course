# Week 3, Lecture 1: Mechanics behind product engineering

> When agents write the code, my work moves toward deciding what to build, owning it, and checking that the user can do the job.

Source: the S03E01 written lesson and the transcript of Kent's talk that opens the week. Related: [Week 2, Lecture 5: Agent reliability](../Week2_Lecture_5_Agent_Reliability/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart TB
    S["The shift: from output to outcome"] --> N01["01 Coder, engineer,<br/>product engineer"]
    subgraph D["Delegating safely"]
        direction LR
        N02["02 Connect the data"] --> N03["03 Act, ask or advise"]
    end
    subgraph Q["Quality of changes"]
        direction LR
        N04["04 Start in the ticket"] --> N05["05 What others recommend"] --> N06["06 Done means the user can"]
    end
    subgraph P["Building blocks"]
        direction LR
        N07["07 Subscriptions"] --> N08["08 Primitive vs adapters"]
    end
    N01 --> N09["09 Product engineer<br/>vs product manager"]
    N01 --> N10["10 Map the topic,<br/>explain it back"]
    N09 --> N11["11 Books"]
    N01 --> D
    N01 --> Q
    N01 --> P
    N06 -.->|"time trigger for the check date"| N07
    style N01 fill:#d44,stroke:#d44,color:#fff
    style N06 fill:#2a7,stroke:#2a7,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_Coder_Engineer_Product_Engineer.md) | Coder, engineer, product engineer: a factory raises the level, owning the outcome is my step | Coder to engineer to product engineer, the two axes of "moving up", what industry sources delegate and keep | product engineer, software factory, dark factory, delegation, abstraction, harness |
| [02](02_Connecting_Agent_To_The_Data.md) | Connecting the agent to the data: access to much, context for one step | Four moments of data, access against context, the lethal trifecta | connections, context, just-in-time, telemetry, production data, lethal trifecta |
| [03](03_Risks_Of_Delegating_Work_to_Agent.md) | Risks of delegating work to an agent: act, ask or advise | Three autonomy levels, the factors that set them, what actually blocks an action | risk, autonomy levels, approval, permissions, hooks, sandbox, credentials |
| [04](04_PR_Quality_Starts_In_The_Ticket.md) | PR quality starts in the ticket | Ticket criteria, what each reviewer reads, evidence per criterion, PR size | pull request, code review, CodeRabbit, Superpowers, Haiku, Jira, acceptance criteria |
| [05](05_Change_Quality_Recommendations.md) | Change quality: what others recommend | Review guidance, studies of AI review, vendor measurements, a loop to measure my own | code quality, small batches, DORA, review comments, churn, human gate |
| [06](06_Done_Means_The_User_Can.md) | Done means the user can do what they need | Two checks per ticket, merged against verified against done, tickets without an end user | outcome, definition of done, ticket, user can, check date |
| [07](07_Grokbot_Subscriptions_Primitive.md) | Grok Bot Subscriptions primitive | The Grok Bot idea, primitive against adapters, subscriptions against hooks, what is documented | subscriptions, triggers, wake, events, routines, hooks, primitive, Grok Bot |
| [08](08_Primitive_vs_Adapters.md) | Primitive against adapters: build the general block on evidence | Cost over time, why connectors remain, when generalizing is premature | primitive, adapters, gateway, publish-subscribe, YAGNI, wrong abstraction |
| [09](09_Product_Engineer_vs_Product_Manager.md) | Product engineer vs product manager: which problem and why, against what the product must do | The ownership figure, shared rows, comparison with SVPG and PostHog | product manager, product engineer, ownership, scope, user impact, usability |
| [10](10_Mind_Map_And_Explain_It_Back.md) | Map the topic to find what I miss, explain it back to check what I know | Live mind map, read-repeat-rephrase loop, granny test, evidence and the crutch effect | mind map, unknown unknowns, explain it back, Feynman, learning, skill |
| [11](11_Books_For_Product_Engineers.md) | Four books for product engineers, each answering a different question | Getting Real, Shape Up, The Mom Test, Empowered, a reading order | books, Getting Real, Shape Up, Mom Test, Empowered, reading |

## Related review reminders

All reminders for this episode. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | What to review | Note |
|---|---|---|
| [2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md](../notes_for_later_use/2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md) | Add the two outcome lines to real tickets and check them after release | 06 |
| [2026-12-09-read-the-product-engineer-books-s03e01-note-11.md](../notes_for_later_use/2026-12-09-read-the-product-engineer-books-s03e01-note-11.md) | Read the four books and make one change after each | 11 |
