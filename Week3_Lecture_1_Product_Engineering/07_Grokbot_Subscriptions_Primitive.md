# 7. Grok Bot Subscriptions primitive

> An agent subscribes to a trigger, and one layer decides who may, which agent gets the event, whether it is new and relevant, and then wakes it. New sources become data, not new code.

Related: [02 Connect the data](02_Connecting_Agent_To_The_Data.md) · [06 Done means the user can](06_Done_Means_The_User_Can.md) · [W2L3 13 MCP Events and hooks](../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md) · [Lecture 2: 3 Lifecycle hooks](../Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md) · [W2L1 20 Loop hooks](../Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) · [W2L2 16 Events and memory](../Week2_Lecture_2_Building_an_Agent/16_Memory_Centric_Approach_With_Events.md) · [08 Primitive against adapters](08_Primitive_vs_Adapters.md) · [W2L2 21 Engagement signals](../Week2_Lecture_2_Building_an_Agent/21_Engagement_Signals_And_Proactive_Agents.md) · [W2L2 22 Long-horizon runs](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [W2L2 23 Wake and reflect](../Week2_Lecture_2_Building_an_Agent/23_Wake_And_Reflect_Agents_On_The_Market.md) · [Lecture 4: 10 Automation](../Lecture_4_Harness/10_Automation_Repository_Agents.md)

Source: the S03E01 written lesson and its figure, the talk by Jediah Katz as written up by AI Engineer, and the Grok Bot docs. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Primitive | One general building block that many features are built from | Core abstraction | A feature |
| Subscription | A standing request: wake me when this happens | Trigger and routine (Grok Bot docs), subscription (MCP Events) | A paid plan |
| Event | One thing that happened, with data | Webhook payload | An instruction |
| Wake | Start or resume the agent loop with the event | Trigger a run | A notification to a person |
| Lifecycle hook | My code at a fixed point inside the loop | `PreToolUse` and similar | An event source |
| Dedupe | Handle the same event once | Idempotency | Noise filtering |
| Webhook | A call another system makes to my URL when something happens | Callback | Polling |
| MCP | Model Context Protocol, a standard way to offer tools and data to an agent | Connector | The data itself |

## 1. The problem

An agent that only answers prompts waits for me. To work as a colleague it must react to mail, mentions, reviews, alerts and time. One integration per source grows without end, and each one repeats the same hard parts.

## 2. The picture

![Five triggers on the left lead into one Subscriptions box that holds permissions, routing, dedupe, noise filtering and waking; the agent sends subscribe(trigger) and receives wake(event)](img/grok-bot-subscriptions-concept.png)

**The story.** Five unlike sources enter one box. The agent talks to the box with two operations: `subscribe(trigger)` and, coming back, `wake(event)`.

**Important:**
- The agent never talks to a source directly to wait.
- The five duties in the box are written once, for every source.
- Time ("weekday 9am") is a source like any other.

**Not important:** the five particular products and the icons around the agent.

## 3. The primitive against one adapter per source

The primitive keeps the five duties in one place, so a new source adds a thin connector or only data. When that is worth its higher first cost is in [08](08_Primitive_vs_Adapters.md).

## 4. Subscriptions and lifecycle hooks

They answer different questions. A subscription says when the agent starts. A hook says what happens while it runs.

```mermaid
flowchart LR
    W["World: mail, PR,<br/>alert, time"] --> S["Subscription layer<br/>starts the loop"]
    S -->|"duplicate or noise"| X["Dropped and logged"]
    S -->|"wake"| M["beforeModel"] --> T["beforeTool"] --> A["afterTool"] --> M
    T -->|"blocked"| B["Ask me or stop"]
    style S fill:#d44,stroke:#d44,color:#fff
    style T fill:#2a7,stroke:#2a7,color:#fff
```

| | Lifecycle hook | Subscription |
|---|---|---|
| Fires on | The agent's own step | Something outside |
| Can | Block or change the step | Start or wake the agent |
| Who sets it | Me, in configuration | The agent or me, at run time |

My [W2L3 13](../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md) event layer (verify, dedupe, authorize, persist, route) is the same shape, shaped like MCP events.

## 5. What Grok Bot documents today

The docs speak of **routines** with **triggers**. "Subscriptions" is the name Katz uses for the design in the talk.

| Duty | [Documented](https://docs.grok.com/grok-bot/routine-triggers) |
|---|---|
| Sources | Schedule, Slack, GitHub, Teams, Linear, Sentry, PagerDuty, mail, webhook, watching an app or page |
| Noise | Events that do not match do not start a run. Narrow triggers are advised |
| Dedupe | Only new activity counts. No event-level dedupe is described |
| Permissions | Ask-first actions still need approval. Text from an email or web page [does not count as my request](https://docs.grok.com/grok-bot/approvals-security-and-privacy) |
| Limits | 50 routines per Bot, 300 runs an hour in total, 200 for one routine |
| Failure | A run past an hourly limit fails and is not retried |
| Cost | Each run spends usage |

## 6. What I have to design if I build it

```mermaid
sequenceDiagram
    participant Agent
    participant Subs as Subscription layer
    participant Source
    Agent->>Subs: subscribe(PR review on my branch)
    Subs->>Subs: may this agent see it?
    Source-->>Subs: event
    Subs->>Subs: verify, dedupe, filter, rate limit
    Subs-->>Agent: wake(event as untrusted data)
    Agent->>Agent: act, ask or advise
```

- An event is **data, not an instruction**. It carries no right to act ([03](03_Risks_Of_Delegating_Work_to_Agent.md)).
- A loop guard: the agent's own action must not wake it again without end.
- A budget per subscription, and a way to list and remove them.
- A time trigger can run the check date from [06](06_Done_Means_The_User_Can.md).

## My take

This is the primitive I would copy, not the product. The value is that the hard parts live in one place, so a new source costs little and gets the same controls. The risk is the same: one weak check there is weak for every source.

## Cautions

- The business value is the lecture's reading. I found no figures for it.
- Dedupe, retries and ordering are not documented for Grok Bot. I would not assume them.
- An agent that creates its own subscriptions can create cost and noise.

## Summary

Hooks control the loop from inside. Subscriptions start it from outside. One primitive keeps permissions, routing, dedupe, filtering and waking in one place.

## Open questions

- Which of my agent's tasks wait for me today only because nothing wakes it?
- Who may create a subscription, and who reviews the list?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | One subscriptions primitive covers mail, messaging, reviews, alerts and schedules | **Agrees** as a described design | [Talk write-up](https://ai.engineer/talks/7Y4sbZgBdnc-is-agent-harness-dead), a summary and not a transcript | 2026-12-09 |
| 2 | Grok Bot offers these triggers | **Agrees** | [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers) | 2026-12-09 |
| 3 | The primitive handles dedupe | **Unverified**: not in the docs read | Same page, verify before presenting | 2026-12-09 |
| 4 | 50 routines per Bot, 300 runs an hour in total, 200 per routine | **Agrees** | [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers) | 2026-12-09 |
| 5 | A run past an hourly limit fails and is not retried | **Agrees** | Same page | 2026-12-09 |
| 6 | Each run spends usage | **Agrees** | Same page | 2026-12-09 |

## Sources

- [AI Engineer, Is the agent harness dead? (Jediah Katz)](https://ai.engineer/talks/7Y4sbZgBdnc-is-agent-harness-dead)
- [Grok Bot, routine triggers](https://docs.grok.com/grok-bot/routine-triggers) and [approvals, security and privacy](https://docs.grok.com/grok-bot/approvals-security-and-privacy)
- Figure: [lesson figure 3](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-3/frame.html) (`s03e01-mechanics-behind-product-engineering.md`), copied to `img/`

The pages were read through a fetch agent. The comparison with hooks, the diagrams, the build list and "My take" are my own reasoning.
