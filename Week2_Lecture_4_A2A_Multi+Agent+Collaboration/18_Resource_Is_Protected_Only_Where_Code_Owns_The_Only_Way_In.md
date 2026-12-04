# 18. A resource is protected only where code owns the only way to it

> Agents may ask for anything. The code that owns a resource decides from an authenticated identity, no other path leads around it, and contracts give that code fields it can check without a model.

Related: [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [07 Team of agents](07_Team_Of_Agents.md) · [05 Agent Card](05_Agent_Card.md) · [W2L1 05 Instructions, five parts and what code must enforce](../Week2_Lecture_1_Agent_Primitives/05_Instructions_Five_Parts_And_Enforcement.md) · [W2L1 04 HITL and execution isolation](../Week2_Lecture_1_Agent_Primitives/04_HITL_And_Execution_Isolation.md) · [Lecture 3: 05 Knowledge as files](../Lecture_3_Simplify_Codebase_&_Knowledge_Base/05_Knowledge_As_Files_For_Agents.md) · [19 Agent manager as protector lacks confirmation](19_Resource_Protected_By_Agent_Manager_Has_No_Industry_Foundation.md) · [20 Loop counter and outside check](20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) · [21 Control per step and replanning](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) · [22 HITL as a DAG](22_HITL_As_DAG_Directed_Acyclic_Graph.md)

Source: S02E04 lesson, "Structure" and "Contracts" with two figures, checked against vendor docs, specs, OWASP and NIST on 2026-12-04.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Resource | A document, folder, message, record or log an agent can reach | Object, asset | An MCP resource, which is one way to expose it |
| Gate | Code that decides whether this identity may do this action on this resource | Policy enforcement point | A prompt rule, a model judge |
| Permission | The right to do an action | Authorization | Authentication, which says who is asking |
| Contract | The required shape of a message, folder or document | Schema | A permission |
| Validator | Code that accepts or rejects a write against the contract | Schema check | A review by a model |
| Health check | A scheduled scan of the whole store | Lint, reconciliation | A validator, which sees one write |
| Effective rights | What the user, the agent and the task all allow | Intersection | The agent's own rights |
| Confused deputy | An agent uses its own rights to do what the caller could not | Authority misuse | A stolen password |

## 1. The problem

Agents become the main readers and writers of a shared workspace. **What keeps access safe and the content well formed without relying on the model?**

## 2. Structure: every path crosses the permission code

![People reach a workspace of documents, knowledge and skills mostly through agents, and agents pass a permission layer written in code. A dashed line marked rarely goes from people to that layer.](img/agents-reach-structure-through-permissions.png)

The lecturer: keep the structure "as simple as possible and agentic-first", and handle security and permissions by "deterministic logic, and not agents alone".

- **Important:** the red box. People who go direct also cross it.
- **Not important:** the three folder names.

## 3. Seven principles

| # | Principle | Bad case | Good case | Source |
|---|---|---|---|---|
| 1 | The owner of the resource decides, not the model | "Never open HR files" in the prompt | The document service refuses the read | [OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) item 7, [Claude Code](https://code.claude.com/docs/en/permissions) |
| 2 | No other way in | An MCP gate, plus a shell with the files on disk | No disk or credential access outside the service | [Claude Code](https://code.claude.com/docs/en/permissions) |
| 3 | Least privilege in tools, functions and rights | One `files` tool with read, write and delete | `read_report(task_id)` | [OWASP](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) items 1, 2, 4 |
| 4 | Act for the user, with the agent still visible | One service account for everyone | A delegated token that names user and agent | [OWASP](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) item 5, [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html) 1.1 |
| 5 | Tokens are bound to one service and short-lived | The user's token is forwarded downstream | A separate token per service | [MCP security](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations) |
| 6 | Decide per session, by policy | Access granted once, kept forever | A task-scoped grant that expires | [NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) tenets 3, 4 |
| 7 | High-impact actions wait, and everything is logged and limited | An agent deletes, and writes its own report of it | A human approves; the gate logs and rate-limits | [OWASP](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) item 6 and logging, rate limits |

OWASP says logging and rate limiting do not prevent excessive agency. They limit the damage.

```mermaid
flowchart LR
    U["User rights"] --> E{"Gate in code:<br/>allowed by all three?"}
    A["Agent rights"] --> E
    T["Task scope, expires"] --> E
    E -->|"yes"| R[("Resource")]
    E -->|"no"| X["Refuse and log"]
    S["Agent shell or direct credential"] -.->|"must not exist"| R
    style E fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
```

## 4. Where the gate can sit

| Gate | Holds when | Weak spot |
|---|---|---|
| Harness permission rules | The agent uses built-in tools | Claude Code Read deny rules do not stop a script that opens the file itself |
| OS sandbox, mounts | The file is not reachable | Coarse, per path or host |
| Tool, MCP server or API that owns the data | The agent has no other route | I build and run it. MCP says servers MUST validate resource URIs, while access controls and permission checks are SHOULD ([spec](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)) |
| Authorization service | Many users and shared folders | One more system to keep in sync. In [OpenFGA](https://openfga.dev/docs/modeling/agents/rag-authorization) documents can inherit folder viewers, and search results are filtered before the model sees them |

## 5. Contracts: give the gate something to check

![Three contracts side by side: a JSON message with from, to, task, type and body; a task folder with brief, report and log; a document with frontmatter id, type, owner and status. All feed deterministic lookups and validators.](img/contracts-message-folder-document.png)

The lecturer: "Following A2A, we may want unified contracts for documents, folders, communication, reports and activity logs. This structure opens the way to deterministic lookups, validators and health checks. In some cases, we may want to consider graph databases."

- **Important:** one task ID (`t-42`) ties message, folder and document together.
- **Not important:** the field values and file names.

**A valid field is not a true field.** `from: research` and `owner: research` are text a writer can type. My rule:

| Field | Who sets it | The check |
|---|---|---|
| `from`, `owner` | The gate, from the authenticated identity | A supplied value is overwritten or rejected |
| `id`, `task` | The gate or orchestrator | The caller holds a grant for this task |
| `type`, `status` | The writer | Allowed values and allowed transitions per role |
| `body` | The writer | Size and format. Read as data, never as instructions |
| `log.jsonl` | The gate only | Append-only for agents |

A health check then finds what single writes cannot: a `done` task with no report, an unknown owner, a broken link, a grant that outlived its task. No standard I read does this for me: [OKF 0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) requires only `type`, treats trust tiers as advisory and tells consumers to tolerate broken links.

## My take

- **My test for any resource:** name every route to it. If one skips the gate, it is unprotected.
- **Start order:** one gate that owns the store, identity set by it, a validator on write, a log, then health checks.
- **Graph database:** only when real questions need several hops, such as who can reach a document through groups, folders and delegations.
- **Infrastructure analogy:** an application never trusts a `user_id` in the request body. It reads it from the validated token.

## Cautions

- A gate does not stop misuse inside granted rights. An agent that may read and may send can still leak.
- A summary or copy of a protected document needs the source's permissions, or it becomes the way around.
- Not built or tested by me.

## Summary

Code owns the resource and the only route to it. Rights are the overlap of user, agent and task. Contracts make writes checkable, identity fields come from the gate, and health checks watch the whole store.

```mermaid
flowchart LR
    A["Agent asks"] --> G{"Gate owns the only route"}
    I["Identity set by the gate"] --> G
    C["Contract: shape checked"] --> G
    G -->|"user, agent and task allow"| R[("Resource")]
    G -->|"otherwise"| X["Refuse and log"]
    H["Health checks"] -.-> R
    style G fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my resources can an agent reach by two routes today?
- How does the originating user's identity survive a chain of A2A calls?
- What permissions does a document derived from two sources get?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Security and permissions need deterministic logic, not agents alone | Agrees | [OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), read; [Claude Code](https://code.claude.com/docs/en/permissions): rules are enforced "not by the model" | 2026-12-04 |
| 2 | Agents easily navigate complex structures | Unverified | Verify before presenting | 2026-12-04 |
| 3 | Most people interact with content through agents | Unverified | A forecast, see [Lecture 3: 05](../Lecture_3_Simplify_Codebase_&_Knowledge_Base/05_Knowledge_As_Files_For_Agents.md). Verify before presenting | 2026-12-04 |
| 4 | A2A is a model for unified document, folder and log contracts | Lecture-specific | An analogy. I know of no such schemas in the [A2A spec](https://a2a-protocol.org/latest/specification/). Verify before presenting | 2026-12-04 |
| 5 | Contracts enable deterministic lookups, validators and health checks | Agrees, as design reasoning | [OKF 0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) gives a minimal shape; the checks are mine | 2026-12-04 |
| 6 | Graph databases may help in some cases | Lecture-specific | No source checked | 2026-12-04 |
| 7 | Limit tools, functions and rights, act in the user's context, require approval and authorize downstream; logging and rate limits only limit damage | Agrees | [OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | 2026-12-04 |
| 8 | Claude Code Read deny rules do not stop a script that opens the file itself | Agrees, partly read | [Permissions](https://code.claude.com/docs/en/permissions) | 2026-12-04 |
| 9 | MCP servers MUST validate resource URIs; access controls and permission checks are SHOULD | Agrees | [Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) | 2026-12-04 |
| 10 | MCP forbids token passthrough, requires audience validation and recommends short-lived tokens | Agrees | [Security considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations) | 2026-12-04 |
| 11 | Access is granted per session with least privilege, by dynamic policy | Agrees | [NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf), tenets 3 and 4 | 2026-12-04 |
| 12 | Delegation keeps the agent's own identity, unlike impersonation | Agrees | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html) 1.1 | 2026-12-04 |
| 13 | OpenFGA documents can inherit folder viewers, and results are filtered before the model | Agrees | [RAG authorization](https://openfga.dev/docs/modeling/agents/rag-authorization) | 2026-12-04 |
| 14 | OKF 0.2 requires only `type`, treats trust tiers as advisory and tells consumers to tolerate broken links | Agrees | [OKF spec](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) | 2026-12-04 |

## Sources

Read: the S02E04 text and figures I quote, OWASP LLM06:2025, NIST SP 800-207 (text extracted from the PDF, tenets 3 and 4), RFC 8693 section 1.1, MCP resources and authorization security pages (2026-07-28), Claude Code permissions (partly), OpenFGA RAG authorization, OKF spec 0.2. My own reasoning: the choice and wording of the seven principles, the examples, the effective-rights overlap, the field table, the health checks, the take and the cautions.
