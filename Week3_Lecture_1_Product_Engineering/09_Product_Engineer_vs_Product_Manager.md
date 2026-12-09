# 9. Product engineer vs product manager: which problem and why, against what the product must do

> The product manager decides which problem to solve and why. The product engineer decides what the product must do to solve it. Value, scope, user impact and tradeoffs are shared.

Related: [01 Coder to product engineer](01_Coder_Engineer_Product_Engineer.md) · [04 PR quality and the ticket](04_PR_Quality_Starts_In_The_Ticket.md) · [06 Done means the user can](06_Done_Means_The_User_Can.md) · [10 Mind map and explain it back](10_Mind_Map_And_Explain_It_Back.md) · [11 Books](11_Books_For_Product_Engineers.md) · [Reminder: get back to this](../notes_for_later_use/2026-12-09-read-the-product-engineer-books-s03e01-note-11.md)

Source: the S03E01 written lesson and its figure, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| PM | Product manager: decides which problem to solve and why | Product owner in some teams, with a narrower backlog role | Project manager |
| PE | Product engineer: decides what the product must do and builds it | Product-minded engineer | A PM who codes |
| Overlap | An area both own to some degree | Shared responsibility | Nobody owning it |
| Value risk | Whether people will use or buy it | SVPG | Business value as revenue only |
| Viability risk | Whether it works for the business | SVPG | Feasibility, which is whether it can be built |
| Operational impact | What running the change costs and can break | Operability | User impact |

## 1. The problem

When agents write code, engineers decide more about the product. That can look like turning into a PM. I want to know what stays with the PM, what is mine, and what we share.

## 2. The picture

![Heatmap of ownership across eleven areas for a product manager and a product engineer, with five overlapping areas marked in red](img/product-manager-vs-product-engineer.png)

**The story.** The PM column is strong at the top (clients, problem), the PE column at the bottom (architecture, dependencies, operations). Five rows in the middle belong to both.

**Important:**
- The split is a gradient, not a wall: the PE still has some part in clients and in the choice of problem.
- Each shared row has a stronger owner: the PM for business value, the PE for scope and for assumptions and tradeoffs. User impact is equal.
- Architecture, dependencies and operational impact have no PM share at all.

**Not important:** the exact shades. The lesson calls the levels illustrative.

## 3. The split

```mermaid
flowchart LR
    subgraph PM["PM leads"]
        A["Clients and users"]
        B["Which problem and why"]
    end
    subgraph S["Shared"]
        C["Business value (PM more)"]
        D["User impact (equal)"]
        E["Scope (PE more)"]
        F["Assumptions and tradeoffs (PE more)"]
    end
    subgraph PE["PE leads"]
        G["What the product must do"]
        H["Edge cases"]
        I["Architecture, dependencies,<br/>operations"]
    end
    PM --> S --> PE
    style S fill:none,stroke:#d44
```

Example, "sign in with Discord":

| Question | Who answers |
|---|---|
| Is losing sign-ups at registration the problem to solve now? | PM |
| Do we add one provider or make providers easy to add? | Both, PE leads |
| What happens when consent is denied or the provider is down? | PE |
| Did sign-ups improve, and what next? | Both |

## 4. Where the shared rows meet

```mermaid
sequenceDiagram
    participant PM
    participant PE
    participant Users
    PM->>PE: problem and why, with evidence
    PE->>PM: what the product must do, scope and tradeoffs
    PM->>PE: agree or cut scope
    PE->>Users: ship
    Users-->>PM: feedback
    Users-->>PE: usage and failures
    PM->>PE: decide together: done, improve or remove
```

## 5. Against other models

[Marty Cagan (SVPG)](https://www.svpg.com/four-big-risks/) splits by risk, across three roles:

| Role | Risk | Accountable for |
|---|---|---|
| Product manager | Value and viability | Outcomes |
| Product designer | Usability | Experience |
| Lead engineer | Feasibility | Delivery |

- **Design is missing from the lesson's figure.** Usability needs an owner, whether a designer or the PE.
- **SVPG makes the PM accountable for outcomes.** The lecture asks the PE to care about outcomes too. I read that as shared, not moved.
- [PostHog](https://posthog.com/blog/product-engineer-vs-product-manager) goes further: product engineers own features and ship on their own, and PMs supply context. It is one company's model.

## My take

I do not want to replace the PM. I want to arrive with the second half answered: what the product must do, the edge cases, the cost to run it and how I will know it worked. In a team without a PM, the first half is still a job, and it needs a named person.

## Cautions

- Titles differ between companies. I agree the rows per team before relying on them.
- A shared row with no named lead tends to be skipped.

## Summary

PM: which problem and why. PE: what the product must do. Shared rows need a named lead, and usability needs an owner.

## Open questions

- Who leads each shared row in my team?
- Who owns usability where there is no designer?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | PM decides which problem and why, PE decides what the product must do (lesson) | **Differs** in part: SVPG gives the PM outcome accountability and splits by risk, with a designer | [SVPG](https://www.svpg.com/four-big-risks/), 2017 | 2026-12-09 |
| 2 | Engineers can take on much of product work | **Agrees** as one company's practice | [PostHog](https://posthog.com/blog/product-engineer-vs-product-manager), 2023 | 2026-12-09 |
| 3 | The ownership levels in the figure | **Lecture-specific**: examples | [lesson figure 5](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-5/frame.html) | 2026-12-09 |

## Sources

- [SVPG, The four big risks](https://www.svpg.com/four-big-risks/)
- [PostHog, Product engineer vs product manager](https://posthog.com/blog/product-engineer-vs-product-manager)
- Figure: [lesson figure 5](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-5/frame.html) (`s03e01-mechanics-behind-product-engineering.md`), copied to `img/`

The pages were read through a fetch agent. The grouped diagram, the Discord example, the sequence and "My take" are my own reasoning.
