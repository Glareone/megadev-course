# 04. JSON-RPC is an envelope and A2A is a contract: the choice is not one against the other, but whether I need an agreed agent contract or only a call

> JSON-RPC 2.0 frames a call and its error, and says nothing about discovery, auth, streaming or task state. A2A 1.0 defines all of those as a shared spec, and uses JSON-RPC as one of three bindings. A plain-RPC design with an SDK can look just as complete, but its rules live in the SDK and in my own spec, not in a standard another team can implement without my code.

Related: [01 Five reasons a task earns a subagent](01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [02 Worker and judge are two roles](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [05 Agent Card](05_Agent_Card.md) · [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [W2L1 22 Threads vs A2A subagents](../Week2_Lecture_1_Agent_Primitives/22_Threads_Vs_A2A_Subagents.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [07 Team of agents](07_Team_Of_Agents.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [12 Client and server are roles](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [14 JSON-RPC and the weight of A2A](14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) · [15 A2A behind Front Door](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md)

Source: S02E04 lesson (A2A messages "often follow the JSON-RPC format") and the transcript (the official A2A SDK handlers behind a Mastra agent). The A2A 1.0.0 spec read in full, plus JSON-RPC 2.0, MCP 2026-07-28 and two project pages, checked on 2026-12-02. My idea from the discussion: JSON-RPC with an SDK behind it may be enough, and A2A is self-sufficient with its own rules and events.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| JSON-RPC 2.0 | A stateless message format: method, params, id, result or error | The envelope MCP also uses | A protocol for agents |
| Binding | How a protocol's operations map onto a wire format | Transport binding | The data model |
| A2A | The agent-to-agent contract: card, tasks, messages, streaming, push, auth | Agent2Agent | A transport |
| Agent Card | A JSON description of an agent at `/.well-known/agent-card.json` | Service descriptor | An MCP tool list |
| Plain RPC | My own methods over JSON-RPC, gRPC or REST, with my SDK | Custom protocol | A standard |
| ACP | Two things: Agent Client Protocol (editor to agent) and IBM's Agent Communication Protocol, now merged into A2A | | Each other |

## 1. The problem

I bind agents with A2A. Other teams use RPC and "other principles". **Are these the same level of thing, and what does A2A give me that a JSON-RPC call with an SDK does not?**

## 2. The layers

```mermaid
flowchart TB
    subgraph W["Wire"]
        W1["HTTP, SSE, stdio, gRPC"]
    end
    subgraph E["Envelope"]
        E1["JSON-RPC 2.0: method, params, id, result, error"]
    end
    subgraph C["Contract"]
        C1["A2A 1.0: card, tasks, states, streaming, push, auth, versions"]
        C2["MCP: tools, resources, lifecycle"]
        C3["My own methods and my SDK"]
    end
    W1 --> E1
    E1 --> C1
    E1 --> C2
    E1 --> C3
    W1 -.->|"gRPC and REST bindings"| C1
    style C1 fill:#d44,stroke:#d44,color:#fff
    style C3 fill:#888,stroke:#888,color:#fff
```

| Concern | JSON-RPC 2.0 | A2A 1.0.0 | Plain RPC (mine) |
|---|---|---|---|
| Message framing, errors | Yes. Codes -32700 to -32603, notification, batch | Reuses it, adds -32001 to -32009 | Reuses it |
| Method names and data model | No | 11 operations and a Protocol Buffers model | I define them |
| Discovery | No | Agent Card, well-known URI, optional signed card | I define it |
| Task state, input needed | No | Task states, `TASK_STATE_INPUT_REQUIRED`, optional `contextId` | I define it |
| Streaming, async | No | SSE or gRPC streams, push webhooks, at least one delivery attempt | I define it |
| Auth | No | Security schemes in the card, every request authenticated | I define it |
| Versioning | No | `A2A-Version` header, `VersionNotSupportedError` | I define it |

## 3. What JSON-RPC is, and is not

The spec calls it "a stateless, light-weight remote procedure call (RPC) protocol", "transport agnostic". A request has `jsonrpc`, `method`, `params` and `id`. A request without `id` is a notification, and the server must not reply. Reserved error codes run from -32700 (parse error) to -32603 (internal error). The page defines no discovery, auth, streaming or task state. MCP builds on it the same way: "All messages ... MUST follow the JSON-RPC 2.0 specification", over stdio or Streamable HTTP, with its own rules on top (spec 2026-07-28).

## 4. What A2A adds

- **Operations.** `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask`, four push-config methods and `GetExtendedAgentCard`. The names are identical in JSON-RPC and gRPC. REST uses paths such as `POST /message:send`.
- **Tasks across turns.** A task has a state and usually a `contextId`. The Task table marks `contextId` optional, yet a server must provide it on its messages and include one it generates (spec 4.1.1, 4.1.4, 3.4.1). `INPUT_REQUIRED` pauses it, and the next message carries the same task ID. This is the shape in the lesson's Weather Agent example and the transcript's shipping agent.
- **Streams and push.** A stream that carries a task must start with the Task object, and events arrive in order. A stream for a plain reply is exactly one Message, then it closes (spec 3.1.2). A reconnecting client "MAY not receive all status update messages". Push is an HTTP POST. The agent must attempt delivery at least once. Retries are optional (MAY in 4.3.3, SHOULD in 13.2), so delivery is not guaranteed, and clients should handle duplicates.
- **Cards.** Required fields: `name`, `description`, `supportedInterfaces`, `version`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`. A card may be signed (JWS over a canonical form).

**Not tied to JSON-RPC.** The lesson says A2A "often" follows JSON-RPC. The 1.0.0 spec says it has "three standard bindings (JSON-RPC, gRPC, and HTTP+JSON/REST)", and the card names each in `supportedInterfaces`. An agent need not offer more than one.

## 5. My hypothesis, refined

I thought: JSON-RPC with an SDK behind it handles it, and A2A is self-sufficient with its own rules. Both are right, and they differ in where the rules live.

| | A2A | Plain RPC with my SDK |
|---|---|---|
| Who defines tasks, errors, streaming | The spec, for any vendor | My code, and my own doc |
| A new partner team | Reads the card, uses any A2A SDK | Needs my SDK or my spec |
| A change | A version header and negotiation | My release process |
| Cost | A card, task storage, versions, bindings | Only what I build |

The transcript is the second case that looks like the first: an official A2A SDK supplies the request handler and the JSON-RPC transport handler, and the app supplies the card, task storage and the executor. The SDK is what makes it feel self-sufficient. The standard is what lets a stranger's SDK talk to it. This also holds inside one company: two services sharing my SDK need no A2A, and a third team outside it does.

## 6. When I pick which (my reasoning)

| Situation | Choice |
|---|---|
| A tool or data source for one agent | MCP, not an agent protocol |
| Two services of mine, one stack, short request and reply | Direct call, REST or plain RPC |
| Long tasks, a question back, streaming, or another team or vendor | A2A |
| An editor driving a coding agent | Agent Client Protocol (JSON-RPC over stdio, modelled on LSP) |

## 7. What others say

Forum posts (lower trust) say A2A is "REST APIs with extra steps", that a single-agent app gets no value from it, and that REST suffices for a fixed workflow. One post cites about 10.9 million A2A SDK downloads against 257 million for MCP. Defenders point to long-running tasks and cross-organization delegation. I found no benchmark and no official statement on when not to use it. The lesson itself says A2A "isn't as popular as" MCP and that it is "hard to tell if it ever will be".

## Cautions

- The spec text disagrees with itself in several places: section 9.1 says PascalCase method names while the 9.3 example shows `category/action`, the key-concepts page says JSON-RPC carries all requests, `security` against `securityRequirements`, push retries (MAY in 4.3.3, SHOULD in 13.2), task-ID validation (MUST in 4.3.3, SHOULD in 13.2) `contextId` (optional in 4.1.1, required on server messages in 4.1.4) and `SubscribeToTask` (GET in the proto file, POST in the method table). I check the live page and the SDK before I build.
- I did not read the SDK code. Which binding the SDK in the demo exposes is not stated.
- The adoption figure and the criticisms are forum posts.

## Summary

JSON-RPC is the envelope and A2A is the contract. A plain-RPC design with an SDK hides that contract inside the SDK. I choose A2A when the other side is not mine or the work needs tasks, questions back, streams or push, and plain calls when both sides are mine and the work is short.

## Open questions

- Which of my agent links need a task lifecycle, and which are one call?
- Which binding does my A2A SDK expose, and does it version the way the spec says?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | JSON-RPC 2.0 is stateless and transport agnostic, and defines no discovery, auth, streaming or task state | Agrees | [JSON-RPC 2.0](https://www.jsonrpc.org/specification), the absences are my reading of the page | 2026-12-02 |
| 2 | A2A 1.0.0 has three layers and three standard bindings: JSON-RPC, gRPC, HTTP+JSON. The lesson says A2A "often" uses JSON-RPC | Agrees | [A2A spec](https://a2a-protocol.org/latest/specification/) 1.3, 12. The [key-concepts page](https://a2a-protocol.org/latest/topics/key-concepts/) says JSON-RPC for all, which conflicts | 2026-12-02 |
| 3 | The 11 operations carry the same names in JSON-RPC and gRPC | Agrees | A2A spec 3.1, 9.4, 10.3 | 2026-12-02 |
| 4 | A2A errors use -32001 to -32099 (nine defined) | Agrees | A2A spec 5.4 | 2026-12-02 |
| 5 | Cards sit at `/.well-known/agent-card.json` and may be signed | Agrees | A2A spec 4.4, 8.2, 8.4 | 2026-12-02 |
| 6 | Push guarantees at least one delivery attempt, not delivery. Retries are optional or recommended, clients should handle duplicates. A reconnecting stream client may miss events | Agrees | A2A spec 3.7, 4.3.3, 13.2, read verbatim | 2026-12-02 |
| 7 | Clients send an `A2A-Version` header, unsupported versions return `VersionNotSupportedError` | Agrees | A2A spec 3.6 | 2026-12-02 |
| 8 | The spec text is inconsistent in several places | Agrees | A2A spec 9.1 against 9.3, 4.4.1 against 7.3, 4.3.3 against 13.2, 4.1.1 against 4.1.4. Re-check the live page before presenting | 2026-12-02 |
| 9 | MCP messages are JSON-RPC 2.0 over stdio or Streamable HTTP | Agrees | [MCP basic](https://modelcontextprotocol.io/specification/2026-07-28/basic.md), [transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/index.md) | 2026-12-02 |
| 10 | Agent Client Protocol uses JSON-RPC over stdio, modelled on LSP | Agrees | [agentclientprotocol.com](https://agentclientprotocol.com/). The page names no maintainer | 2026-12-02 |
| 11 | IBM's Agent Communication Protocol merged into A2A in August 2025 | Unverified | Search summary of an LF post. Verify before presenting | 2026-12-02 |
| 12 | A2A is "REST with extra steps". 10.9M against 257M downloads | Unverified | Forum posts. Verify before presenting | 2026-12-02 |
| 13 | A2A is less popular than MCP and may not last | Lecture-specific | The lesson's opinion | 2026-12-02 |
| 14 | The demo uses an official A2A SDK handler, JSON-RPC transport handler, task storage and executor | Lecture-specific | Transcript. The SDK code was not read | 2026-12-02 |
| 15 | A reply stream may be a single Message, and `contextId` is optional on a Task | Agrees | A2A spec 3.1.2, 4.1.1, 4.1.4, 3.4.1, verbatim | 2026-12-02 |

## Sources

Read: the pages linked in the table and the S02E04 files. Search summaries: the ACP merger and the criticisms. My own reasoning: the layer split, the contract-against-implementation table, the choice table and the cautions.
