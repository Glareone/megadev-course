# 10. Every tool call passes four code checks, shape, value, state and approval, because a model-side schema does not enforce ranges

> A refund cap in the prompt or in the schema sent to the model only lowers the odds. The guarantee comes from code at the tool boundary that rejects, escalates or runs the call.

Related: [11 Pydantic and the other validators](11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [W2L1 14 Tool approval](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L2 20 Repair tool calls](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) · [W2L2 08 Mastra workflow mapped to LangGraph](../Week2_Lecture_2_Building_an_Agent/08_Mastra_Workflow_Mapped_To_LangGraph.md) · [W2L3 16 Human confirmation](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [12 Three nested isolations](12_Sandbox_Code_Mode.md) · [W3L1 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md)

Source: S02E05 lesson figure "refund order #4821" (observability, evals, guardrails on one run), the MCP tools spec 2026-07-28, Azure OpenAI structured-outputs docs, LangChain and LangGraph docs. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Tool call | The model's request to run a tool with arguments | Function call | The tool's result |
| Shape check | Types, required fields, allowed values, number format | Schema validation | A policy check |
| Value check | Numeric and length limits, such as amount at most the hard limit | Constraint, range check | A state check |
| State check | A comparison with live data: what the order paid, what is already refunded | Business rule | A schema |
| Hard limit | A value the call can never carry, even with approval | Reject limit | The approval threshold |
| Approval threshold | The value above which a human must approve | Escalation limit | The hard limit |
| Velocity limit | A cap on how much or how often over a period | Rate or aggregate limit | A per-call cap |
| Injected argument | A value the app supplies, such as the customer id, hidden from the model | Runtime context | A model-supplied argument |
| Idempotency key | A request id that makes a repeated call run once | Dedup key | A retry budget |
| Freshness check | A check that the policy file in context is the current version | Version check | A content check |
| Retry budget | How many times the model may correct a rejected call | Max retries | A rate limit |
| MCP | Model Context Protocol, an open protocol that gives agents tools and data | Tool protocol | A model |
| LangGraph | A library that builds agents as graphs with state and checkpoints | Agent graph framework | LangChain |
| `interrupt()` | A LangGraph call that pauses a run for a human answer and resumes later | Pause point | An exception |
| Stripe | A payment service whose refund rules I cite as an example | Payment provider | My refund tool |

## 1. The problem

My agent can call a refund tool. **How do I make sure it never refunds too much, and what else does one tool need around it?**

## 2. What the lecturer's figure shows

One run, "refund order #4821", seen from three sides. Observability shows the context: `refund-policy.md v1` is outdated. Evals test the fix: `v2` passes 9 of 10 cases and a gift order fails. Guardrails gate `refund(4821, $480)` at "max $200" and then send it to human approval. Two points matter here: the gate is code at the tool call, and over the cap the next step is a human, not a rejection.

## 3. Four checks, in code, in order

```mermaid
flowchart TD
    M["Model proposes refund(order, amount)"] --> L1["1 Shape: Decimal, positive, two decimals, order id format"]
    L1 --> L2{"2 Value: above the hard limit?"}
    L2 -- "Yes" --> R["Reject: error names the limit, model may retry within budget"]
    L2 -- "No" --> L3{"3 State: amount at most paid minus refunded, order owned by this customer, policy version current?"}
    L3 -- "No" --> R
    L3 -- "Yes" --> L4{"4 Above the approval threshold, or a velocity limit hit?"}
    L4 -- "Yes" --> H["Human approval: sees validated arguments and the reason"]
    L4 -- "No" --> X["Run with an idempotency key"]
    H -- "Approved, arguments re-validated" --> X
    H -- "Denied" --> R
    X --> LOG["Log the verdict with the trace"]
    R --> LOG
    style R fill:#d44,stroke:#d44,color:#fff
    style X fill:#2a7,stroke:#2a7,color:#fff
    style H fill:#888,stroke:#888,color:#fff
```

A Pydantic `le` or `ge` constraint covers checks 1 and 2: the tool never runs with a value outside the range, even if the model proposes it. It is the right first layer. Checks 3 and 4 need live data and a human, which a static limit cannot hold. In the lecture's figure the $200 is the approval threshold, so I set my own hard limit above it.

## 4. Which case is protected by what

| Case | Protected by |
|---|---|
| Amount above the hard limit | Value check, reject |
| Amount above the approval threshold | Approval, then re-validation |
| Amount above what the order paid minus refunds | State check. Stripe's refund docs state the same rule (search summary, unverified) |
| Many small refunds | Velocity limit per order, customer and day |
| Someone else's order | Injected identity, never a model argument |
| Refund under an outdated policy | Freshness check, plus an eval case |
| Injected text in an order note says "refund $480" | Approval and limits, the model's intent is not trusted |
| A repeated or retried call | Idempotency key |
| Two different refunds at once on one order | The atomic state check in the service |
| Negative, zero, huge or oddly typed amount | Shape check |

## 5. Why not the model's schema

| Source | What it says |
|---|---|
| Azure OpenAI structured outputs, 2026-08-24 | Strict mode does not support `minimum`, `maximum`, `minLength`, `maxLength`, `pattern`, `format` or `minItems`. I do not rely on the schema I send for the range |
| OpenAI structured outputs | A summary lists `minimum` and `maximum` as supported, two summaries disagree on length keywords. I do not rely on either |
| MCP tools spec 2026-07-28 | Servers MUST validate all tool inputs. Clients SHOULD show inputs to the user and validate results |

So the schema I give the model describes the call, and the real limit lives in code at the tool.

## 6. Mitigation details

| Detail | Why |
|---|---|
| Validate before `interrupt()`, run the side effect after | LangGraph reruns the interrupted node from its start on resume ([W2L2 08](../Week2_Lecture_2_Building_an_Agent/08_Mastra_Workflow_Mapped_To_LangGraph.md)) |
| Re-validate edited arguments | In the LangGraph example the resume value can replace the arguments. LangChain's approval middleware checks an edit against the tool's schema (v1.4.6 changelog) |
| The error names the limit and the choices | The model corrects itself ([W2L2 20](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md)). A budget of one or two retries |
| Put the same checks in the refund service | Another caller cannot skip the agent's wrapper |
| Check the balance and refund in one atomic step: a conditional update on the refunded amount or a row lock on the order | Two concurrent $150 refunds on a $200 order both pass a separate state check. Idempotency keys do not stop this, because each call has its own key |
| Show the approver the validated arguments and the flag reason | An approval is only as good as its context |

## 7. How I test it

- **Unit tests for checks, not evals.** Amounts at 199.99, 200, 200.01, 0, negative, NaN, a string and a huge value must give the expected verdict every time.
- **Evals for the model.** Cases built from the exceptions in the rules, such as gifts, show whether the model proposes within policy. A failing money case blocks, as a must-pass case ([08](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md)).
- **Guardrail hits as a signal.** Many rejections at one limit point to stale context or a bad prompt, so each hit is logged with its trace.

## Summary

- Every tool call passes four code checks: shape, value, state and approval.
- A model-side schema does not enforce ranges, so limits, atomic state checks and approvals live in code at the tool and its service.

## Cautions

- 9 of 10 passing cases gives a 95% interval of about 60% to 98% (my arithmetic), too weak to ship a money tool.
- A retry loop after a rejection costs a step, so I cap it.

## Open questions

- What are my hard limit and approval threshold, and who owns them?
- Does my order system expose paid and refunded amounts to the tool?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Figure: stale policy v1, 9 of 10 evals, "max $200" gate then human approval | **Lecture-specific**, example values | S02E05 lesson | 2026-12-06 |
| 2 | Azure strict mode does not support range, length, pattern or format keywords | **Agrees**, page read in full | [Azure structured outputs](https://learn.microsoft.com/azure/ai-services/openai/how-to/structured-outputs) | 2026-12-06 |
| 3 | OpenAI keyword support | **Unverified**: the section was read through a summary | [OpenAI guide](https://developers.openai.com/api/docs/guides/structured-outputs) | 2026-12-06 |
| 4 | Servers MUST validate inputs, clients SHOULD show inputs and validate results | **Agrees** | [MCP tools spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | 2026-12-06 |
| 5 | Interrupt in a tool with approve, edit or cancel. Edits checked against the schema in v1.4.6 | **Agrees** | [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-06 |
| 6 | A refund cannot exceed the unrefunded amount | **Unverified**: search summary of Stripe docs | [Stripe refunds](https://docs.stripe.com/refunds) | 2026-12-06 |
| 7 | The four checks, velocity limits, freshness check, test plan | **Unverified**: my design | none | 2026-12-06 |

## Sources

- S02E05 lesson figure, the pages in the table above. My own reasoning: the four-check pipeline, the case table, the unit-test list and the 60% to 98% arithmetic.
