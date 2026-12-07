# 11. Pydantic validates the tool boundary and PydanticAI is not needed; it protects tool search, code execution, memory and MCP tools only as the first layer

> LangGraph and FastMCP already validate tool arguments with Pydantic models. What I add is constraints on those models and a service layer behind them. Adding the PydanticAI framework would replace my agent loop, not add a check.

Related: [10 Four code checks per tool call](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [W2L2 20 Repair tool calls](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) · [W2L2 15 Tool navigation](../Week2_Lecture_2_Building_an_Agent/15_Tool_Navigation_And_Flexibility.md) · [W2L2 12 Sandbox for agent code](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) · [W2L3 17 Workspaces and sandboxes](../Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md) · [W2L3 10 Instruction hierarchy](../Week2_Lecture_3_MCP_MCP+Resources_Skills/10_Sys_Prompt_vs_Skills_Content_And_Threats.md)

Source: Pydantic, PydanticAI, LangChain, LangGraph and FastMCP docs through Context7, the MCP tools spec 2026-07-28, Azure structured-outputs docs. Read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Pydantic | A Python library that validates data against typed models and generates JSON Schema | Validation library | An agent framework |
| PydanticAI | An agent framework built by the Pydantic team, with its own tools, retries and approvals | Agent framework | The Pydantic library |
| JSON Schema | The language tool schemas are written in, for models and for MCP | `inputSchema` | A validator |
| `args_schema` | A LangChain tool option that takes a Pydantic model as the tool's arguments | Tool schema | The tool body |
| Field constraint | A limit on a field, such as `gt`, `le`, `max_length`, `pattern`, `max_digits` | Range check | A state check |
| Lax and strict mode | Lax coerces `"2"` to `2`, strict rejects it | Coercion | A type hint |
| Injected argument | A value the app supplies at call time and hides from the model, such as `ToolRuntime` in LangChain | Runtime context | A model argument |
| FastMCP | A Python framework for MCP servers that validates arguments before the tool body | MCP server framework | The MCP protocol |
| Tool boundary | The point where model-written arguments enter my code | Tool entry | The service behind it |
| Service layer | The code that owns the resource and checks state and authorization | Backend | The agent wrapper |
| Egress policy | Which hosts and paths running code may reach | Network policy | A schema |
| LangGraph | A library that builds agents as graphs with state and checkpoints | Agent graph framework | LangChain |
| `interrupt()` | A LangGraph call that pauses a run for a human answer and resumes later | Pause point | An exception |
| ToolNode | LangGraph's prebuilt node that runs the tools the model called | Tool executor | A tool |
| Zod | A TypeScript validation library, the counterpart of Pydantic | Schema validator | Pydantic |
| Instructor | A library that validates model output and retries | Output validator | An agent framework |
| MCP | Model Context Protocol, an open protocol that gives agents tools and data | Tool protocol | A model |

## 1. The problem

I use LangGraph and never used Pydantic or PydanticAI on purpose. **Why use Pydantic, where exactly, and how does it protect my internal tools and MCP tools?**

## 2. The names that sound alike

| Name | What it is | Do I need it |
|---|---|---|
| Pydantic | The validation library. `Decimal` accepts `gt`, `ge`, `lt`, `le`, `max_digits`, `decimal_places`. `validate_call` checks function arguments | Yes, as the validator |
| LangChain and LangGraph tools | `args_schema` takes a Pydantic model. A `ToolRuntime` argument is injected and hidden from the model's schema | Already underneath my tools |
| FastMCP | Validates arguments with a Pydantic type adapter before the body runs. `Field` supports `ge`, `le`, `min_length`, `pattern` | If my MCP servers are Python |
| PydanticAI | An agent framework. `args_validator` can raise `ModelRetry` for bad arguments or `ApprovalRequired` to defer a call | No. LangGraph has `interrupt` and checkpoints already |
| Instructor | Validates model output with retries, per [W2L2 20](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) | Only for extracting typed output |
| JSON Schema validators, Zod | The same job without Python, such as in a TypeScript server | If a server is not Python |

My W2L2 15 note records a docstring and a Pydantic annotation on each parameter of my MCP tools, so some of this may exist already. What I add is constraints and a second layer.

## 3. Why Pydantic, and when

| Need | Why Pydantic |
|---|---|
| Enforce a range | Azure strict mode does not support `minimum`, `maximum`, `minLength` or `pattern`, and the page does not say whether such a request fails or drops them, so I strip them from the schema I send and the limit runs in my code ([10](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md)) |
| One source for two jobs | The same model gives the schema the model sees and the validation my code runs |
| Control coercion | Lax mode repairs harmless slips, and `Field(strict=True)` rejects them. I would use strict for amounts (my choice) |
| An error the model can use | LangChain's example returns "Input should be less than or equal to 5" and the model corrects itself |

It is not enough for state, authorization, meaning or prompt injection. A valid amount can still be the wrong one.

```python
# Not run. Verify against my installed versions.
from decimal import Decimal
from typing import Annotated
from pydantic import BaseModel, Field

class RefundArgs(BaseModel):                       # used as args_schema of the tool
    order_id: Annotated[str, Field(pattern=r"^\d{1,10}$")]
    amount: Annotated[Decimal, Field(gt=0, le=1000, max_digits=8, decimal_places=2)]

APPROVAL_ABOVE = Decimal("200")

def decide(args: RefundArgs, paid: Decimal, refunded: Decimal) -> str:
    if args.amount > paid - refunded:              # state, from the order system
        return "reject"
    return "needs_approval" if args.amount > APPROVAL_ABOVE else "allow"
```

## 4. Where validation sits for my tools

```mermaid
flowchart LR
    M["Model"] --> B["Tool boundary<br/>Pydantic model: shape, value"]
    I["Injected context<br/>user, tenant, from the app"] --> S
    B --> S["Service layer<br/>state, authorization, limits"]
    S --> Y["Store, sandbox, search index, MCP server"]
    Y --> R["Result model<br/>size cap, untrusted wrapper"]
    R --> M
    style B fill:#2a7,stroke:#2a7,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
    style R fill:#888,stroke:#888,color:#fff
```

| Tool | What Pydantic checks | What it cannot do, so another control does |
|---|---|---|
| Tool search | `query` length, `limit` between 1 and 20, `kind` as a `Literal`. Results: names must exist in the registry, count and size capped | Which tools a user may see: permissions in the registry, tools off by default ([W2L1 09](../Week2_Lecture_1_Agent_Primitives/09_Tool_Search_And_Proxy_Gateway.md)) |
| Code generation and execution | `language` as a `Literal`, `code` length, `timeout_s` with an upper cap. No parameter that lets the model turn on network or raise limits: those come from the app | What the code does: sandbox, egress policy, credential proxy ([W2L2 12](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md), [W2L3 17](../Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md)). An AST scan only lowers the odds |
| Memory | `kind` and `source` as `Literal`, `content` length, `ttl_days` with a cap. User and tenant are injected | Whether the text is a poisoned instruction: approval for persistent writes, an untrusted mark on read, expiry |
| My MCP servers | `Field` constraints on each parameter, validated before the body. `strict_input_validation` is off by default | State and identity checks in the service |
| Third-party MCP servers | A client wrapper validates arguments against my own stricter model before forwarding, and results against `outputSchema` | Whether the server is honest: approvals, sandbox, a pinned hash of the whole tool definition (OWASP MCP cheat sheet, search summary) |

**MCP rules.** The spec says servers MUST validate all tool inputs, and clients SHOULD show inputs to the user and validate results before they reach the model. Invalid values are reported as an `isError` result, so the model can correct itself.

## Summary

- Pydantic already validates tool arguments in LangChain, LangGraph and FastMCP, and PydanticAI is not needed.
- It is the first layer for tool search, code execution, memory and MCP tools; state, identity and sandboxing need other controls.

## Cautions

- A constraint on the model that I author is not a limit on a third-party server. My wrapper is the control.
- Strict mode can reject harmless slips and cost a retry step. I use it where an error is expensive.
- I verify how `ToolNode` in my version handles a validation error before relying on its default.

## Open questions

- Which of my tools carry constraints today, and which only descriptions?
- Are my MCP servers Python, and is `strict_input_validation` on?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Decimal constraints, `Field(strict=...)`, `validate_call` | **Agrees** | [Pydantic docs](https://docs.pydantic.dev) through Context7 | 2026-12-06 |
| 2 | PydanticAI is an agent framework with `args_validator`, `ModelRetry`, `ApprovalRequired` | **Agrees** | [PydanticAI docs](https://ai.pydantic.dev) through Context7 | 2026-12-06 |
| 3 | LangChain `args_schema`, hidden `ToolRuntime`, ge/le error returned to the model | **Agrees** | [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools) | 2026-12-06 |
| 4 | FastMCP validates with a Pydantic type adapter first, `strict_input_validation` default off | **Agrees** | [FastMCP](https://gofastmcp.com) through Context7 | 2026-12-06 |
| 5 | Azure strict mode lists range, length and pattern keywords as unsupported; fail or drop behaviour is not stated | **Agrees** for the list, **unverified** for the behaviour | [Azure structured outputs](https://learn.microsoft.com/azure/ai-services/openai/how-to/structured-outputs) | 2026-12-06 |
| 6 | MCP: servers MUST validate, `isError` for value errors, clients SHOULD validate results | **Agrees** | [MCP tools spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | 2026-12-06 |
| 7 | `ToolNode` default handling of a validation error | **Unverified**: not found in the docs read | [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/workflows-agents) | 2026-12-06 |
| 8 | Zod, Instructor, JSON Schema validators as alternatives | **Unverified** except Instructor, which [W2L2 20](../Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) read | none | 2026-12-06 |
| 9 | Per-tool control table, strict mode for amounts, no PydanticAI | **Unverified**: my design | none | 2026-12-06 |

## Sources

- The docs in the table above. My own reasoning: the per-tool table, the choice against PydanticAI and the code sketch.
