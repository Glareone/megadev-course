# 01. A task earns a subagent when it is complete, has its own context, needs judgment, runs alone and returns a clear result

> I hand a task to a subagent only when all five hold: it is a whole task with a stopping point, it needs its own slice of context, it needs a model's judgment, it can run on its own or in parallel, and its result has a shape the parent can use. If one fails, a tool call, plain code or the main loop does it better.

Related: [02 Worker and judge are two roles](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [05 Agent Card](05_Agent_Card.md) · [Lecture 2: 12 Subagents vs. workers](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) · [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [W2L2 01 LLM vs classification](../Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md) · [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [21 Control per step and replanning](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md)

Source: S02E04 audio transcript (the retail-agent demo: shoe assessment by subagents, supplier agent over A2A) and the S02E04 written lesson (`s02e04-transcript.md`, `s02e04-multi-agent-collaboration.md`). The five criteria are my reading of how the demo decides; the demo never lists them as five. Checked against vendor docs and posts on 2026-12-01.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Subagent | A short-lived agent the parent starts for one task. It returns a result and ends | Claude Code subagent, Mastra sub-agent, worker (in the lesson's sense) | A worker that lives on and emits events |
| Handoff | The parent passes one task and the context it needs | Delegation | Sharing the whole thread |
| Decision model call | One typed, fast model call that picks an option | Classifier call | A subagent with a loop and tools |
| Judgment | Reading fuzzy input against a requirement and explaining the trade-off | Reasoning step | A value that code can compare |
| MCP tool | A capability the parent calls and then reasons about itself | Function call | An agent that owns a whole task |
| A2A agent | A remote agent I hand a whole task to, without seeing its internals | Remote agent | An MCP server |

## 1. The problem

My agent has work it could do itself, with a tool, with code or in a subagent. **When does the work deserve its own agent?** Spawning has a price: more tokens, more latency and a result I must check. The transcript gives one worked case, and the docs give general advice. I join them into five gates.

## 2. The five gates

```mermaid
flowchart TB
    T["A piece of work"] --> G1{"1. Complete task<br/>with a stopping point?"}
    G1 -->|no| M["Main loop, or split it"]
    G1 -->|yes| G2{"2. Needs its own<br/>context and knowledge?"}
    G2 -->|no| M
    G2 -->|yes| G3{"3. Needs a model's judgment?"}
    G3 -->|no| C["Code or a tool call"]
    G3 -->|yes| G4{"4. Can run alone<br/>or in parallel?"}
    G4 -->|no| M
    G4 -->|yes| G5{"5. Result has a clear shape?"}
    G5 -->|no| M
    G5 -->|yes| S["Subagent"]
    style S fill:#2a7,stroke:#2a7,color:#fff
    style C fill:#888,stroke:#888,color:#fff
    style M fill:#888,stroke:#888,color:#fff
```

| # | Gate | The question I ask | In the shoe demo | If it fails |
|---|---|---|---|---|
| 1 | Completeness | Can I state the task and know when it is done? | "A very specific task that has a clear stopping point", a sub-task of the bigger work | Keep it in the main loop, or cut it into a complete piece |
| 2 | Own context | What does it need, and what must it not carry? | Product details and customer preferences only, "not the entire conversation about the missing delivery" | If it needs the whole thread, a subagent starts blind |
| 3 | Judgment | Does it read fuzzy text against a need? | "Interpreting descriptions and explaining trade-offs": "flexible sole" does not say "cushioning" | Code compares size, price, date. A tool fetches data |
| 4 | Independence | Does one run wait on another? | "Assessing one shoe doesn't require the result for another", so the runs go in parallel | Sequential steps stay in one loop |
| 5 | Clear result | Do I know how I will use the answer? | A schema: why it fits, trade-offs, what it could not determine, suitable or not. The product ID travels with it | A vague answer makes the parent guess |

## 3. Gate by gate

### 3.1 Completeness

A subagent is a handoff of one task that ends. The lesson says the same: a subagent is "a mechanism, not an architecture pattern", whose core is a handoff to a short-lived agent that "comes back with the results". Claude Code's docs add the test: use one for "a side task [that] would flood your main conversation with search results, logs, or file contents you won't reference again". Work that needs "frequent back-and-forth" stays in the main conversation (docs summary, see the fact-check).

### 3.2 Own context and knowledge

The subagent gets what it needs and nothing else. The transcript's input is one product and the preferences, plus one line: code already checked size, price and arrival, so that is not its job. In Claude Code a fresh subagent does not see the conversation. It gets a delegation message the parent writes. A fork is the exception and inherits everything.

Anthropic's research system shows what goes wrong when this message is thin. Short instructions like "research the semiconductor shortage" made subagents "misinterpret the task or perform the exact same searches". Each one needs "an objective, an output format, guidance on the tools and sources to use, and clear task boundaries".

### 3.3 Benefit from judgment

This gate is the one I had not thought about, and it hides two ideas. They have their own note: [02](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md).

| Reading | What it says | Source |
|---|---|---|
| Judgment as a need | The task is fuzzy, so a function call is not enough. Code does what it can compare directly, the model does the rest | The transcript |
| Judgment as independence | A clean context gives a verdict that the parent's own story has not shaped | Cognition's review loop (section 5) |

In the demo, a decision model call was faster and a focused model with its own instructions was more accurate. The presenter paid about three extra seconds, and used a stronger model for the subagent than for the main agent, because the main agent's model did not do well on this task. That is one test on one task, so I read it as a method (try both, measure), not as a rule.

### 3.4 Independent, or parallel

Independent runs can go side by side, which cuts the customer's wait. In the demo the code maps over the products and starts one subagent each. The retail agent only chooses the tool, so the model does not decide when to fan out. Claude Code says to spawn several subagents for independent investigations and warns that each spends its own tokens. Anthropic reports that multi-agent systems "excel especially for breadth-first queries", and that tasks with shared context or many dependencies "are not a good fit".

### 3.5 A result the parent can use

The parent needs a shape, not a story. In the demo, structured output gives fields the application can compare, and the product ID stays with each result. Anthropic notes a second way for big outputs: the subagent stores its work and passes back "lightweight references". The result is the contract, so it comes first when I design the handoff.

## 4. The same test at a business boundary

The supplier example is the same decision one level up. The supplier publishes MCP servers (stock, delivery) and an agent. With the MCP tools my retail agent would "piece together these results and control this entire flow". With the agent I give the goal and the constraints (size 9, budget, deadline) and get offers back. Gates 1, 2 and 5 hold, so I delegate. The A2A spec says agents collaborate "without needing to share their internal thoughts, plans, or tool implementations". Code still checks size, price and date on the result, because I answer for what the customer sees.

## 5. My take

- **Order of choice (my reasoning):** code first, then a tool call, then a decision model call, then a subagent. Each step costs more and is more flexible. A subagent has to beat the step before it on accuracy for this task.
- **Gate 2 has a cost.** Cognition's first post says to "share full agent traces, not just individual messages". Isolation is the price I pay for a small context, so I keep the handoff rich and the task small.
- **Gate 3 is the one I would test.** I run the task with a decision model, then with a focused model, and compare.

## 6. Cautions

- **Cost.** Anthropic measured about 4 times the tokens of chat for agents and about 15 times for multi-agent systems (2025-06-13, Opus 4 and Sonnet 4 era), so the task must be worth it.
- **Writes.** Cognition's follow-up (2026-04-22) says multi-agent works best when "writes stay single-threaded". My five gates fit read-only and assessing work. A subagent that writes needs a separate decision.
- **Errors spread.** A wrong subagent result flows into the parent's answer. The lesson says errors propagate across agents, so I validate the result in code (as the demo does).

## 7. Summary

Five gates decide: complete, own context, judgment, independent, clear result. Fail one and the work goes back to code, a tool or the main loop. Gate 3 has two meanings (need and independence), and note 02 follows it.

## Open questions

- Which of my agent's tasks pass all five gates today?
- Does a focused model beat a decision model on my own fuzzy checks, and by how much time?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A subagent suits a side task that would flood the main context and returns only a summary | Agrees | [Claude Code subagents](https://code.claude.com/docs/en/sub-agents), read about 40k of 114k characters, rest from a summary | 2026-12-01 |
| 2 | A fresh subagent has its own context window and does not see the conversation. A fork inherits it | Agrees | Same page, the "does not see the conversation" part from a summary | 2026-12-01 |
| 3 | A subagent can run on another model than the parent | Agrees | Same page, `model` field: `sonnet`, `opus`, `haiku`, `fable`, a model ID or `inherit` | 2026-12-01 |
| 4 | Independent runs go in parallel, each spends its own tokens | Agrees | Same page (summary). [Anthropic multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), read in full | 2026-12-01 |
| 5 | Multi-agent excels at breadth-first work and does not fit shared context or many dependencies | Agrees | Anthropic post (published 2025-06-13). Models and numbers may age | 2026-12-01 |
| 6 | Agents use about 4 times and multi-agent systems about 15 times the tokens of chat | Agrees | Anthropic post. Approximate, from 2025 | 2026-12-01 |
| 7 | A vague delegation makes subagents duplicate work. A good one has objective, output format, tools and boundaries | Agrees | Anthropic post | 2026-12-01 |
| 8 | Subagents can hand back references to stored work instead of full text | Agrees | Anthropic post, appendix | 2026-12-01 |
| 9 | A decision model call was faster, a focused model more accurate, about 3 seconds more. The main agent's model did worse on this task | Lecture-specific | Transcript, one presenter's test, not reproduced. Verify before presenting | 2026-12-01 |
| 10 | Multi-agent works best when writes stay single-threaded, and a review agent with clean context improves a generator-verifier loop | Agrees | [Cognition, Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) (2026-04-22). The bug numbers are Cognition's own | 2026-12-01 |
| 11 | Agents should share full traces, since actions carry implicit decisions | Agrees | [Cognition, Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) (2025-06-12). Its "fragile systems" verdict for 2025 is narrowed by the 2026 follow-up | 2026-12-01 |
| 12 | A2A agents collaborate without sharing internal thoughts, plans or tool implementations | Agrees | [A2A spec 1.0.0](https://a2a-protocol.org/latest/specification/), section 1.2, verbatim | 2026-12-01 |
| 13 | MCP connects an agent to tools, A2A connects agents as peers | Agrees | [A2A spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md), Appendix B | 2026-12-03 |

## Sources

Read: the two S02E04 files, the pages linked in the table. My own reasoning: the five-gate framing, the order of choice, the two readings of judgment, and the cautions on writes and isolation.
