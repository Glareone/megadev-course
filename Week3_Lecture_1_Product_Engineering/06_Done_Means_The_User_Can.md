# 6. Done means the user can do what they need

> Every feature or ticket states what someone can do after it, and how I will know. I check the first before merge and the second after release.

Related: [05 What others recommend](05_Change_Quality_Recommendations.md) · [04 PR quality starts in the ticket](04_PR_Quality_Starts_In_The_Ticket.md) · [01 Factory and ownership](01_Coder_Engineer_Product_Engineer.md) · [Reminder: get back to this](../notes_for_later_use/2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md) · [07 Subscriptions](07_Grokbot_Subscriptions_Primitive.md) · [08 Primitive against adapters](08_Primitive_vs_Adapters.md) · [09 Product engineer vs product manager](09_Product_Engineer_vs_Product_Manager.md) · [11 Books](11_Books_For_Product_Engineers.md) · [Reminder: get back to this](../notes_for_later_use/2026-12-09-read-the-product-engineer-books-s03e01-note-11.md)

Source: the S03E01 written lesson, Kent's talk and the page in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Output | What I produce: code, tickets closed | Throughput | Outcome |
| Outcome | What a person can now do, and does | Job to be done | Output |
| Verified | Tests and a walk through the flow show the user can do it | Acceptance | Proof that users do it |
| Merged | The code is in the main branch | Landed | Done |
| Done | Users do it, or I learned why not and acted | Outcome reached | The ticket being closed |
| Telemetry | Data the running product sends | Analytics events | Opinion |
| DORA | Google Cloud's research programme on software delivery | "State of DevOps" reports | A product |

## 1. The problem

A closed ticket says the work was handed over. It does not say that anyone can do something new. The lesson puts the change as: from "is the ticket done?" to "can the user now do what they need?". I treat this as the real transformation, so it has to be on every ticket.

## 2. Two checks on every ticket

| In the ticket | Example: sign in with Discord | Checked |
|---|---|---|
| **The user can...** | A new user can create an account with Discord | Before merge: tests and a walk through the flow |
| **I will know because...** | New accounts through Discord appear, and few people drop out at consent | After release, on a set date, by a named owner |

```mermaid
flowchart LR
    T["Ticket:<br/>user can... / I will know..."] --> B["Build"]
    B --> V{"Can the user<br/>do it?"}
    V -->|no| B
    V -->|yes| M["Merge and release<br/>(not done yet)"]
    M --> D{"On the check date:<br/>do they do it?"}
    D -->|yes| X(["Done"])
    D -->|"no, or nobody knows"| L["Find out why:<br/>telemetry, feedback"]
    L -->|"improve"| T
    L -->|"nobody needs it"| R["Remove it"]
    style T fill:#d44,stroke:#d44,color:#fff
    style X fill:#2a7,stroke:#2a7,color:#fff
```

Kent's version: closing a ticket does not mean the job is done, and the design has to help answer whether users use it.

A ticket moves through three states, and only the last one is the goal.

```mermaid
stateDiagram-v2
    [*] --> Verified: tests show the user can
    Verified --> Merged: code is in
    Merged --> Done: users do it
    Merged --> Learning: they do not, or I cannot tell
    Learning --> Verified: improve
    Learning --> Removed: nobody needs it
    Done --> [*]
    Removed --> [*]
```

## 3. Tickets without an end user

A refactor or an upgrade still helps someone. I name who and what they can now do.

| Ticket | "Can now" line |
|---|---|
| Extract the sign-in providers | A developer can add a provider without changing core code |
| Upgrade the runtime | The operator receives security fixes again |
| "Clean up the module" | No line yet. Ask whether the ticket should exist |

## 4. Who does what

```mermaid
sequenceDiagram
    participant Me
    participant Agent
    participant Product as Product data
    Agent->>Me: drafts the two lines
    Me->>Agent: corrects and accepts
    Agent->>Me: change with evidence that the user can do it
    Note over Me: merge and set the check date
    Agent->>Product: reads usage on that date
    Product-->>Agent: events and feedback
    Agent-->>Me: what happened
    Me->>Me: decide: done, improve or remove
```

The agent drafts and gathers. The decision and the ownership of the check date stay with me.

## My take

The two lines are cheap to write and hard to fake. If I cannot write the first, I do not understand the ticket. If I cannot write the second, I will never learn whether it worked. This is where the move from engineer to product engineer shows up in daily work.

## Cautions

- Usage is not the same as value. A forced flow shows high use.
- Low-traffic features may need a conversation with a user instead of a metric.
- A check date that nobody owns will be skipped.

## Summary

State what someone can do, verify it before merge, and look after release.

## Open questions

- How long after release do I check, for each kind of change?
- Who owns the check when the team, not one person, shipped the change?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The question moves from ticket done to what the user can do (lesson) | **Lecture-specific**, verify before presenting | `s03e01-mechanics-behind-product-engineering.md`, "The Shift" | 2026-12-09 |
| 2 | Without a user-centric focus, AI adoption can hurt team performance | **Agrees** | [DORA AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model) | 2026-12-09 |

## Sources

- [DORA, AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model)

The two checks, the three states, the tables, the diagrams and "My take" are my own reasoning on the lecture's question.
