# Put the "can the user do it" question on every ticket

Date: 2026-12-09
Topic: Outcome per ticket. Note 06 asks every ticket for two lines: what the user can do, checked before merge, and how I will know, checked after release
Lecture: S03E01 Mechanics behind product engineering, part "The Shift"

Related: [W3L1 06 A ticket is done when the user can do it](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) · [W3L1 05 What others recommend](../Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md) · [W3L1 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [Reminders index](README.md)

I want to come back to this and try it on real tickets. Take the next five tickets, add the two lines to each, and set a check date and an owner. Then see how many lines I could not write, whether CodeRabbit and my Superpowers review use the "user can" line, and what the check dates showed.

```mermaid
flowchart LR
    T["Five tickets"] --> L["Add the two lines"]
    L --> M["Merge with a check date"]
    M --> C{{"On the date: do users do it?"}}
    C --> D["Keep, change the template, or drop it"]
    style C fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W3L1 06](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) | The two checks, the three states, tickets without an end user |
| [W3L1 04](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) | Ticket criteria that the reviewers read |
| [W3L1 05](../Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md) | Measuring my own repository |

Open: which tickets are too small for the two lines, and where the check date lives.
