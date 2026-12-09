# 8. Primitive against adapters: build the general block on evidence

> Adapters answer today's request fastest, and their cost grows with every source. A primitive costs more first and pays back when new sources keep coming and behave alike.

Related: [07 Subscriptions](07_Grokbot_Subscriptions_Primitive.md) · [06 Done means the user can](06_Done_Means_The_User_Can.md) · [W2L3 13 MCP Events and hooks](../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md)

Source: the S03E01 written lesson and its figure, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Gateway | One entry point that holds the integrations | Integration layer | A primitive: it can still know every source |
| Adapter | Code that connects one source to my system | Channel Adapter (Enterprise Integration Patterns) | The contract it implements |
| Primitive | A general building block with one contract that sources plug into | Publish-subscribe, event layer | A large generic framework |
| Contract | What every source must provide: how to verify, an event id, a payload | Interface | An implementation |
| YAGNI | "You aren't gonna need it": do not build for a presumed feature | Simple design | Writing code that is hard to change |
| MCP | Model Context Protocol, a standard way to offer tools and data to an agent | Connector | The data itself |

## 1. The problem

The request is "integrate our app with email and calendar". A gateway with adapters works. The lecture calls it a trap, because it locks out other kinds of composition. I want to know when that is true.

## 2. The picture

![One request splits into two lanes over four months: a gateway grows to six adapters and 16 days, while one Subscriptions primitive takes 5 days](img/subscriptions-vs-adapters.png)

**The story.** The same request, two questions. "Is the ticket done?" produces a gateway that grows to six adapters. "Can the user do what they need?" produces one primitive that absorbs the later sources.

**Important:**
- The primitive is **slower in week 1** (4 days against 3).
- Each adapter step costs more than the one before: 3, then 5, then 8 days.
- In the end a new source is a ticket in one lane and a subscription in the other.

**Not important:** the exact days. The lesson says all values are examples.

```mermaid
xychart-beta
    title "Total days, from the lesson's example values"
    x-axis ["week 1", "month 2", "month 4"]
    y-axis "days" 0 --> 18
    line "adapters" [3, 8, 16]
    line "primitive" [4, 5, 5]
```

Adapters start lower (3 days against 4). From month 2 they are the upper line.

## 3. Adapters do not disappear

Each source still has its own protocol, authentication and payload. The primitive moves that part behind a contract, so it shrinks to a small connector or to configuration. A source is added at run time only if a generic mechanism already reaches it, such as a webhook, polling or MCP.

```mermaid
flowchart LR
    M["Email"] --> A1["thin connector"]
    G["GitHub"] --> A2["thin connector"]
    T["Time"] --> A3["thin connector"]
    A1 & A2 & A3 -->|"contract: verify, event id, payload"| P["Primitive: permissions,<br/>dedupe, filter, route, wake"]
    P --> AG["Agent"]
    style P fill:#2a7,stroke:#2a7,color:#fff
```

Enterprise integration has both names: a Channel Adapter connects an application to the messaging system, and a Publish-Subscribe Channel delivers an event to every receiver. The mistake is not an adapter. It is an adapter that repeats permissions, dedupe and routing.

## 4. When to choose which

```mermaid
flowchart TD
    Q{"Will more sources come,<br/>with evidence?"}
    Q -->|no| A["Adapters. Keep them thin<br/>and easy to change"]
    Q -->|yes| C{"Do they share<br/>one contract?"}
    C -->|no| A
    C -->|yes| P["Build the primitive"]
    A -->|"third similar source"| C
    P -->|"flags and special cases pile up"| W["Wrong abstraction:<br/>inline it and rethink"]
    style P fill:#2a7,stroke:#2a7,color:#fff
    style W fill:#d44,stroke:#d44,color:#fff
```

- [Fowler on YAGNI](https://martinfowler.com/bliki/Yagni.html): do not build for a presumed feature. Effort that makes software easier to change is a different thing.
- [Sandi Metz](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction): "prefer duplication over the wrong abstraction". Shared code that collects parameters and conditions is the sign.

| Signal | Leans to |
|---|---|
| One or two sources, the future unknown | Adapters |
| A roadmap or users already ask for unlike sources with the same shape | Primitive |
| Each source needs different delivery rules, such as ordering or transactions | Adapters, or a primitive with explicit variants |
| Agents or users should add sources themselves | Primitive |

## My take

In the lecture's case I would build the primitive, because an agent product will clearly meet more sources, and "something happened, wake me" is one shape. The product engineer's work is finding that out before coding: I ask what comes after email and calendar. Without that answer, building the general thing is a guess.

## Cautions

- The figure compares a well-chosen primitive with a gateway that gets harder over time. A badly chosen primitive can cost more than six adapters.
- One shared layer is one shared point of failure and of security mistakes.

## Summary

Ask what comes next, find the shared contract, and keep source code thin. Build the general block on evidence, not on hope.

## Open questions

- Where in my systems do adapters each repeat permissions, retries or dedupe?
- What evidence is enough to say more sources will come?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Adapters work short term and become a trap (lesson) | **Lecture-specific**: true when many sources of one shape follow | Fowler and Metz above give the counter case | 2026-12-09 |
| 2 | The day counts show the saving | **Unverified**: the lesson calls them examples | [lesson figure 4](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-4/frame.html) | 2026-12-09 |
| 3 | Connecting sources and broadcasting events are separate, known patterns | **Agrees** | [Channel Adapter](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ChannelAdapter.html), [Publish-Subscribe](https://www.enterpriseintegrationpatterns.com/patterns/messaging/PublishSubscribeChannel.html), summaries of each pattern | 2026-12-09 |

## Sources

The links in sections 3 and 4, read through a fetch agent. The figure is [lesson figure 4](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-4/frame.html) (`s03e01-mechanics-behind-product-engineering.md`), copied to `img/`. Sections 3 and 4, the chart and "My take" are my own reasoning.
