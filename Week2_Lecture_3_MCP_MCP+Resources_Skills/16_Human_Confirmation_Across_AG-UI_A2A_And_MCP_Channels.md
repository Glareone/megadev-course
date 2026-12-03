# 16. A confirmation is a server-held fact that every channel only fills in: one pending record, resolved from AG-UI, A2A, MCP elicitation or an MCP App button, and checked by the server before the action runs, and a high-impact one waits until my server has authenticated the human

> Hosts differ in how they ask a human, and some let hooks, autopilot or policy answer for the human, so a button or a host approval cannot be proof. I keep a server record for one action, bound to the tenant, the principal and a hash of the parameters. The record limits what can run. For a high-impact action it runs only after the approval arrives through a path where my server authenticates the human.

Related: [15 MCP Apps and the lecturer's preview tool](15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) · [20 Sandbox against jailbreak and prompt injection](20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [07 Policy resource from the check rules](07_MCP_Resource_Policy_Text_From_The_Check_Rules.md) · [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L1 04 HITL and execution isolation](../Week2_Lecture_1_Agent_Primitives/04_HITL_And_Execution_Isolation.md) · [14 MCP events in real systems](14_MCP_Events_In_Real_Systems.md) · [05 HATEOAS in MCP tool results](05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md) · [W2L4 01 Five reasons a task earns a subagent](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [W2L4 02 Worker and judge are two roles](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [W2L4 04 JSON-RPC envelope vs A2A contract](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [W2L4 05 Agent Card](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/05_Agent_Card.md) · [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) · [W2L4 17 Checkpointer and Redis](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md)

Source: S02E03 transcript (elicitation with Goose, `decide_exchange`). My setup as I describe it: a React card component that talks to my agent over AG-UI or A2A with HITL confirmation buttons, a stateless MCP server with external tools, users on Claude Code, Copilot and ChatGPT. MCP spec 2026-07-28 (elicitation, multi round-trip requests, tools), AG-UI docs, A2A 1.0 spec, LangGraph interrupts, host docs, read on 2026-11-24.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Pending record | A server-side record of one action waiting for a human | Approval request | A UI event |
| Channel | A way to ask and carry the answer | AG-UI interrupt, A2A input-required, elicitation | The proof |
| Interrupt | A paused run that waits for input | LangGraph `interrupt()`, AG-UI outcome `interrupt` | An error |
| Elicitation | The host shows a form from my schema and returns accept, decline or cancel | Input request | An MCP App |
| MRTR | Multi round-trip request: the server answers `InputRequiredResult`, the client retries with the input | Stateless elicitation | A session |
| `requestState` | An opaque string the server hands out and gets back on the retry | Signed state token | Server memory |
| Host approval | The host's own prompt for a tool call | Permission prompt | A fact the server can read |

## 1. The problem

My cards' buttons are HITL confirmations. **On Claude Code, Copilot and ChatGPT, through my stateless MCP server, what carries the confirmation, and what proves that a human decided?**

## 2. The channels

| Channel | How it pauses and resumes | Who draws it | Where it works |
|---|---|---|---|
| AG-UI | The run finishes with an `interrupt` outcome (reason `confirmation` is core). The next input carries a `resume` list with the interrupt id and a payload such as `approved`. All open interrupts must be answered together | My React card | My UI. The LangGraph adapter emits the outcome only when `emit_interrupt_outcome` is on, otherwise a legacy custom event |
| A2A | Task state `INPUT_REQUIRED`. The client continues with a new message on the same `taskId` and `contextId` | My UI or an agent | The spec defines no approval payload |
| MCP elicitation | `InputRequiredResult` with `elicitation/create` and `requestState`. The client retries with `inputResponses`. Answers: accept, decline, cancel | The host | Claude Code (interactive terminal), Copilot in VS Code (active turn). ChatGPT: not stated |
| MCP App button | The View calls an app-only tool | My HTML | ChatGPT, Copilot in VS Code (Experimental, inline). Claude Code: no rendering stated |
| Host approval | The host prompts for the tool call | The host | All three, and the server cannot see it |
| Chat text | The model asks and the user types yes | The model | Not proof |

## 3. Why a click is not proof

- Claude Code has an `Elicitation` hook, run "when an MCP server requests user input during a tool call". To answer without a dialog it exits 0 and prints a `hookSpecificOutput` with an `action` (accept with `content`, decline or cancel), and exit code 2 declines. I use `action: "decline"` or exit code 2, because a top-level `"decision": "block"` is listed in the current docs but is reported ignored in some Claude Code versions (see the fact-check). No output leaves the request to the dialog. An `ElicitationResult` hook runs after the user responds and can change or block the response before it returns to the server ([hooks reference](https://code.claude.com/docs/en/hooks)). Elicitation cancels in non-interactive sessions.
- Copilot cancels elicitation in Autopilot, declines it with no active turn, and says "Don't assume every call prompts the user".
- ChatGPT's annotations "only influence how ChatGPT or Codex frames the tool call... servers must still enforce their own authorization logic". The MCP spec says annotations are untrusted unless the server is trusted, and that a human SHOULD be able to deny tool calls.
- OWASP LLM06 says the same: authorization downstream, human approval for high-impact actions.

So `accept` shows that a client answered. It does not prove that a person did, and a valid pending record does not either: it proves which action is waiting. The MCP elicitation and round-trip pages give a server no way to verify that a human answered, and a model-callable "confirm" tool lets a hijacked model approve itself.

## 4. The design (my reasoning)

```mermaid
flowchart TB
    W["Write requested<br/>by the model or my UI"] --> P["Server mints a pending record<br/>tenant, principal, hash of parameters, short expiry"]
    P --> C1["AG-UI interrupt"]
    P --> C2["A2A input required"]
    P --> C3["MCP elicitation"]
    P --> C4["MCP App button, app-only tool"]
    C1 --> R["Resolve: approved or declined"]
    C2 --> R
    C3 --> R
    C4 --> R
    R --> H{"High impact: did my server<br/>authenticate the human?"}
    H -->|"no"| W2["Stays pending"]
    H -->|"yes, or low impact"| X["Execution check<br/>same tenant and principal, same hash,<br/>not expired, consumed once"]
    X --> A["Action runs"]
```

```mermaid
sequenceDiagram
    participant C as Client (host)
    participant S as My stateless MCP server
    participant R as Redis, tenant-scoped
    Note over C,R: Low-impact action answered by a form
    C->>S: tools/call write_action
    S->>R: mint pending p1 with hash and expiry
    S-->>C: InputRequiredResult: elicitation, requestState signed with p1, principal, TTL
    C->>C: user answers the form
    C->>S: retry with inputResponses and the same requestState
    S->>S: verify the signature, load p1, check hash, consume once
    S-->>C: result, action ran
```

- The first call never writes. It mints the record.
- `requestState` is attacker-controlled input. It carries only the id, principal, expiry and hash under HMAC or AEAD, and the record lives in Redis under the tenant key. The spec says single use "MUST" be enforced server-side.
- The confirm path is never a tool the model can call alone: elicitation, my UI, or an app-only tool (`visibility: ["app"]`).
- **High impact needs proof of the human:** my own UI with the user's authenticated session, or URL-mode elicitation to my page, where the spec requires me to verify who opens it. A form answer, an app button through a third-party host, an agent's A2A reply or a host approval only leaves the action pending.
- A decline or cancel closes the record. Expiry is short.
- Where a host offers only its own approval, a high-risk tool returns a proposal and does not commit.
- Every state change is logged with the tenant id (note 20).

## 5. My three hosts

| Host | Elicitation | MCP Apps | Host approval |
|---|---|---|---|
| Claude Code | Form and URL, interactive sessions only | Not stated as rendered | Permission rules (deny, ask, allow). A per-tool `_meta` flag `anthropic/requiresUserInteraction` forces a prompt (docs summary) |
| Copilot in VS Code | Form and URL during an active turn | Experimental, inline only | Depends on session permissions and organization policy |
| ChatGPT | Not stated | Yes: inline, fullscreen, picture-in-picture | `destructiveHint` helps frame approval. The Responses API asks per tool call by default |

Copilot CLI's MCP docs mention none of these, and I did not check the Copilot coding agent.

## 6. My take

- One pending record, several channels. For my own agent the pause is a LangGraph `interrupt()`, which needs a checkpointer and a thread id, and side effects before it must be idempotent. AG-UI projects it, and the interrupt id can be the pending id.
- For MCP the tool call is stateless, so the Redis record is the durable part and `requestState` only points to it.
- The card in a View shows the proposal. The button is not proof, and the record alone is not either.
- The lecturer's approach is elicitation: my server defines the question and the allowed answers, the host draws the form and controls the wait, the run id travels in the form's message, and the answer resumes the saved workflow. His words: "Elicitation handles collecting the answer through another client, and our workflow and database still manage the business process in its saved state." This is the same split as my pending record: the channel collects, the server holds the state.
- Two differences. His run id sits in a visible message, so the resume must check that the same principal answers, while the stateless spec carries the id in an integrity-protected `requestState`. A form holds only flat primitive fields, so a rich proposal needs an App.
- For a low-impact confirm or decline, his rule ("use elicitation when the client's form is enough") points to elicitation first, and an App for the rich card.

## 7. Cautions

- ChatGPT's elicitation support and Claude Code's app rendering are not stated. The Claude Code hook details came from summaries.
- AG-UI's concepts page and spec prose use different status words (`resolved` and `cancelled`, `answered` and `abandoned`). I need the schema before I code.
- Only part of the A2A spec was read. A host approval or an Autopilot setting can be changed by the user or an admin.

## Summary

Third-party hosts can ask a human in several ways and cannot prove it to me. A pending record per action fixes what may run, once. High-impact actions wait until my server has authenticated the human.

## Open questions

- Which actions need a server-verified confirmation, and which may rely on a host's approval?
- Does ChatGPT support elicitation, or must the button in a View carry it?
- Can my AG-UI interrupt id be the same as the pending record id?
- What does A2A's `INPUT_REQUIRED` message look like for an approval in my agent?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Stateless elicitation uses `InputRequiredResult`, `inputRequests`, `requestState` and a retry | **Agrees** | [MRTR](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr), [elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) | 2026-11-24 |
| 2 | `requestState` is attacker-controlled, protect it with HMAC or AEAD, enforce single use server-side | **Agrees** | MRTR page | 2026-11-24 |
| 3 | Elicitation answers are accept, decline, cancel. Secrets only through URL mode | **Agrees** | elicitation page | 2026-11-24 |
| 4 | A human SHOULD be able to deny tool calls. Annotations are untrusted unless the server is trusted | **Agrees**. The second part partly from a summary | [Tools spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | 2026-11-24 |
| 5 | AG-UI pauses with an `interrupt` outcome and resumes with a `resume` list | **Agrees** | [AG-UI interrupts](https://docs.ag-ui.com/concepts/interrupts.md) | 2026-11-24 |
| 6 | The LangGraph adapter emits the interrupt outcome only when enabled | **Agrees** | same page | 2026-11-24 |
| 7 | A2A has `INPUT_REQUIRED`, continued by a message on the same task, and no approval schema | **Agrees**, part of the spec read | [A2A spec](https://a2a-protocol.org/latest/specification/) | 2026-11-24 |
| 8 | LangGraph interrupts need a checkpointer and thread id, and earlier side effects must be idempotent | **Agrees** | [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-11-24 |
| 9 | Claude Code elicitation is form and URL, interactive sessions only | **Agrees**. Modes from a summary | [Claude Code MCP docs](https://code.claude.com/docs/en/mcp) | 2026-11-24 |
| 10 | A Claude Code `Elicitation` hook can answer the request | **Agrees**, verbatim from the hooks reference: "To answer, decline, or cancel, exit 0 and print a `hookSpecificOutput` object with an `action`."; exit code 2 counts as a decline; `ElicitationResult` hooks can change or block the response. The current hooks reference also lists a top-level `"decision": "block"` as a decline; a review reported it ignored in Claude Code 2.1.105 to 2.1.283 and fixed in 2.1.284, which I could not confirm in the changelog (read to 2.1.327 only). Exit code 2 for `ElicitationResult` is not confirmed. Verify before presenting | [Hooks reference](https://code.claude.com/docs/en/hooks), [MCP](https://code.claude.com/docs/en/mcp) | 2026-12-01 |
| 11 | Copilot: form and URL elicitation, cancelled in Autopilot. Apps Experimental, inline. Approval depends on policy | **Agrees** | [MCP developer guide](https://code.visualstudio.com/docs/copilot/guides/mcp-developer-guide) | 2026-11-24 |
| 12 | ChatGPT renders MCP Apps. Hints only frame approval. Elicitation not stated | **Agrees** | [ChatGPT UI](https://developers.openai.com/plugins/build/chatgpt-ui.md), [reference](https://developers.openai.com/plugins/reference.md) | 2026-11-24 |
| 13 | OWASP: authorization downstream, human approval for high impact | **Agrees** | [LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | 2026-11-24 |
| 14 | The lecturer's elicitation keeps the run id in the form's message and resumes the saved workflow, and the workflow and database hold the state | **Lecture-specific**, transcript quote | S02E03 transcript | 2026-11-24 |
| 15 | The pending-record design | **Unverified**, my reasoning. Verify before presenting | | 2026-11-24 |
| 16 | A server gets no proof from these pages that a human answered; user identity must be verified server-side, also in URL mode | **Agrees**, the absence is my reading | [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation), [MRTR](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr) | 2026-12-04 |

## Sources

- The pages linked above. Sections 4 and 6 are my reasoning. I read no blog posts for this note.
