# 11. Four books for product engineers, each answering a different question

> The lesson names four books written before the ChatGPT era. I pick each one by the question I have: what to cut, how to shape work, how to talk to users, and how a product team works.

Related: [09 Product engineer vs product manager](09_Product_Engineer_vs_Product_Manager.md) · [06 Done means the user can](06_Done_Means_The_User_Can.md) · [01 Coder to product engineer](01_Coder_Engineer_Product_Engineer.md) · [Reminder: read them](../notes_for_later_use/2026-12-09-read-the-product-engineer-books-s03e01-note-11.md) · [04 PR quality and the ticket](04_PR_Quality_Starts_In_The_Ticket.md) · [10 Mind map and explain it back](10_Mind_Map_And_Explain_It_Back.md)

Source: the S03E01 written lesson (takeaways) and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Shaping | Defining a piece of work well enough to bet on it, before a team builds it | Shape Up's word | A detailed specification |
| Appetite | How much time the problem is worth | Time box | An estimate |
| Feature team | A team that is handed features to build | | An empowered team |
| Empowered team | A team that is given a problem to solve | | A team without direction |
| Biased feedback | Answers people give to be polite | | Honest facts about past behavior |

## 1. The problem

Building got cheap, so choosing what to build matters more. The lesson's author says they have read all four books and that they still carry lessons for engineers.

## 2. Which book for which question

```mermaid
flowchart TD
    Q["My question"] --> A{{"What can I leave out?"}} --> B1["Getting Real"]
    Q --> C{{"How do I frame the work?"}} --> B2["Shape Up"]
    Q --> E{{"Is the problem real?"}} --> B3["The Mom Test"]
    Q --> F{{"How should the team decide?"}} --> B4["Empowered"]
    style Q fill:#d44,stroke:#d44,color:#fff
```

| Book | Author | Core idea | Free online | Linked note |
|---|---|---|---|---|
| [Getting Real](https://basecamp.com/gettingreal) | Basecamp (37signals) | Less software, start with the real screens | Yes | [06](06_Done_Means_The_User_Can.md) |
| [Shape Up](https://basecamp.com/shapeup) | Ryan Singer | Shape work first, then give a small team six weeks and full responsibility | Yes | [04](04_PR_Quality_Starts_In_The_Ticket.md) |
| [The Mom Test](https://www.momtestbook.com/) | Rob Fitzpatrick | Learn whether an idea is good although people answer politely | No | [10](10_Mind_Map_And_Explain_It_Back.md) |
| [Empowered](https://www.svpg.com/books/empowered-ordinary-people-extraordinary-products/) | Marty Cagan, Chris Jones | Give teams problems to solve, not features to build | No | [09](09_Product_Engineer_vs_Product_Manager.md) |

## 3. The line the lesson quotes

Getting Real, in the chapter [It Just Doesn't Matter](https://basecamp.com/gettingreal/05.2-it-just-doesnt-matter): "The best designers and the best programmers aren't the ones with the best skills, or the nimblest fingers", they are the ones who "can determine what just doesn't matter."

With agents, building the unneeded thing is fast, and removing something users already rely on stays slow. The lesson's point is that their trust is at stake.

## 4. A reading order

```mermaid
flowchart LR
    R1["Getting Real<br/>free, cut first"] --> R2["The Mom Test<br/>check the problem"]
    R2 --> R3["Shape Up<br/>frame the work"]
    R3 --> R4["Empowered<br/>change the team"]
    style R1 fill:#2a7,stroke:#2a7,color:#fff
```

## My take

I read for one change at a time, not cover to cover. After each book I change one thing in how I write a ticket or talk to a user, and I run the [note 10](10_Mind_Map_And_Explain_It_Back.md) loop on it.

## Cautions

- These describe particular companies. Six-week cycles are Basecamp's choice, not a rule.
- The core ideas here come from the books' web pages, not the full books: for Getting Real two chapters, for Shape Up the introduction, for the other two the publisher or sales page.

## Summary

Cut with Getting Real, check the problem with The Mom Test, frame the work with Shape Up, and look at the team with Empowered.

## Open questions

- Which one answers the problem I have this month?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The Getting Real quote | **Agrees** | [Chapter page](https://basecamp.com/gettingreal/05.2-it-just-doesnt-matter) | 2026-12-09 |
| 2 | Getting Real is from 2006 (lesson) | **Unverified**: the pages read state no year, verify before presenting | `s03e01-mechanics-behind-product-engineering.md`, "Takeaways" | 2026-12-09 |
| 3 | The books still help engineers in the AI era | **Lecture-specific**, verify before presenting | `s03e01-mechanics-behind-product-engineering.md`, "Takeaways" | 2026-12-09 |

## Sources

The book links above. The question-per-book mapping, the reading order, the note links and "My take" are my own reasoning.
