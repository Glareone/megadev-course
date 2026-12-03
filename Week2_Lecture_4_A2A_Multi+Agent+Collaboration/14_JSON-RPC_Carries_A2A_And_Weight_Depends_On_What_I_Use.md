# 14. JSON-RPC is one of three ways to carry an A2A message, and A2A is only as heavy as the parts I use

> A2A is defined as a data model and a set of operations. JSON-RPC, gRPC and HTTP+JSON are bindings that carry them. The full surface is large: 11 operations, eight task states, streaming, push, signed cards. A small agent needs far less, because it may answer with a plain message and switch streaming, push and the extended card off.

Related: [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [13 Agent Card is what I publish](13_Agent_Card_Is_What_I_Publish.md) · [05 Agent Card](05_Agent_Card.md) · [12 Client and server are roles](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [15 A2A behind Front Door](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md)

Source: S02E04 lesson, "Agent2Agent" with figure 12, the A2A proto file and spec (main branch, release 1.0.0), two measurement preprints and one opinion post, checked on 2026-12-03. [04](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) covers the contract against a plain call. This note covers one request and the weight of the protocol.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Data model | The objects: Message, Part, Task, Artifact, card | Schema | A wire format |
| Operation | An action such as `SendMessage` | Method, endpoint | A card skill |
| Binding | How operations travel on the wire | Transport mapping | The data model |
| Part | One piece of a message: `text`, `raw`, `url` or `data` | Content block | A file only |
| Task | Work with an ID and a state | Job | One reply |

## 1. The problem

JSON-RPC can lie behind A2A, and I hear that A2A is too complex. **How do the two relate, and what of A2A do I have to carry?**

## 2. What the figure says

![A JSON-RPC request calling SendMessage. Its message has a unique ID, a role, three parts holding text, structured data and a file URL, and optional context ID, task ID, metadata and extensions.](img/a2a-json-rpc-send-message-request.png)

| Layer in the request | Whose it is |
|---|---|
| `jsonrpc`, `id`, `method`, `params` | JSON-RPC: the envelope |
| The name `SendMessage` and everything inside `message` | A2A: operation and data model |

- **Important:** `parts`. One message carries words, structured data and a file reference together.
- Required in the proto file: `messageId`, `role`, `parts`. The figure's optional fields are right. It leaves out `referenceTaskIds`, a fourth part kind (`raw` bytes) and the request's `configuration` (accepted output types, history length, push settings, return immediately).
- The `A2A-Version` header travels in HTTP, outside this JSON.

## 3. How the two relate

```mermaid
flowchart TB
    D["A2A data model (a2a.proto)"] --> O["A2A operations"]
    O --> J["JSON-RPC binding:<br/>method SendMessage"]
    O --> G["gRPC binding:<br/>rpc SendMessage"]
    O --> R["HTTP+JSON binding:<br/>POST /message:send"]
    style D fill:#d44,stroke:#d44,color:#fff
    style J fill:#2a7,stroke:#2a7,color:#fff
```

JSON-RPC is not the foundation. The spec names the proto file as the authoritative definition, and JSON-RPC is one binding on top. An agent declares each binding it supports in its card, and all of them must behave the same (spec 5.1, 5.2). A custom binding is possible with its own error mapping.

## 4. How much of A2A I have to carry

| Part | Needed for a small agent? | Gate |
|---|---|---|
| Agent Card | Yes | Servers must make one available (8.1) |
| One binding | Yes, in practice | The card lists it |
| `SendMessage` | Yes | May return a `Message` with no task (3.1.1) |
| `GetTask`, `ListTasks`, `CancelTask` | With tasks | No capability flag |
| Two streaming operations | No | `capabilities.streaming` |
| Four push operations | No | `capabilities.pushNotifications` |
| Extended card | No | `capabilities.extendedAgentCard` |
| Signatures, extensions, extra bindings | No | Optional |

Seven of the 11 operations are behind a capability flag. Section 3.1 also calls the listed operations ones that all implementations must support, so the text pulls two ways. A gated operation answers with a defined error.

## 5. Is A2A too complex?

| Claim | What I found | Weight |
|---|---|---|
| The surface is large | 11 operations, 8 task states besides unspecified, three bindings, push, auth, signatures | From the proto and spec |
| It is heavy on the wire | A cold start takes one round trip, 61 ms at 50 ms round-trip time, against 230 ms for legacy MCP and 122 ms for 2026 MCP | [Handshake preprint](https://arxiv.org/html/2610.30151), one-capability toys on loopback |
| A large card costs context | 24 to 107 tokens per advertised capability | Same preprint |
| It performs worse than other agent protocols | In [ProtocolBench](https://arxiv.org/html/2510.17149v3) A2A had the highest task quality of four and kept 98.85% under failure, with latency close to the fastest | Preprint, older SDK, read in part |
| It is overbuilt for most projects | "overhyped when people present it as mandatory infrastructure for every AI project" | [Opinion post](https://www.glukhov.org/ai-systems/comparisons/a2a-protocol-2026-adoption/) |
| It needs much more code than MCP | A pilot study's figure | Unverified. Verify before presenting |

**My reading:** the complexity is in what I must build and operate when I use long tasks: task storage, states, cancellation, versions, auth. The wire cost is small. A question and an answer between two services of mine does not need it ([04](04_JSON-RPC_Envelope_Vs_A2A_Contract.md), section 6).

## 6. How I would adopt it (my reasoning)

| Step | I add | When |
|---|---|---|
| 1 | Card, one binding, `SendMessage` with a message reply | A first partner or a second team |
| 2 | Tasks, `GetTask`, `ListTasks`, `CancelTask`, input required | Work outlives a request or needs a question back |
| 3 | Streaming | A user watches progress |
| 4 | Push, extended card, signatures | Long disconnected work, sensitive skills, strangers |

`ListTasks` has its own rules (3.1.4): it returns only the tasks the authenticated client may see, pages by cursor, sorts by status time with the newest first, and leaves artifacts out unless asked.

## Cautions

- The spec disagrees with itself on `SubscribeToTask`: the proto maps it to GET, the method table to POST. Its `A2A-Version` examples show both 0.3 and 1.0. I test against my SDK.
- The handshake preprint found a card claiming version 99.0.0 accepted, since the version is checked per request.
- None of the studies compares A2A with a plain REST call on the same work.

## Summary

JSON-RPC wraps the call; A2A defines what is called and what travels. I can use gRPC or HTTP+JSON instead. I judge the weight by the features I switch on, and I start with the smallest set.

## Open questions

- Which binding and which capabilities do my agents declare today?
- Which of the eight task states does my caller handle?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The message fields and optional marks in the figure | Agrees, with omissions in section 2 | [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto) | 2026-12-03 |
| 2 | JSON-RPC is one of three bindings over one data model | Agrees | [Spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 1.4, 5, 9 | 2026-12-03 |
| 3 | A server may answer with a message and no task; streaming, push and extended card are gated | Agrees | Spec 3.1.1, 3.3.4 | 2026-12-03 |
| 4 | A2A is unreasonably complex | Opinion | Section 5 | 2026-12-03 |
| 5 | Handshake and benchmark numbers | Agrees as reported, preprints, not reproduced | [2610.30151](https://arxiv.org/abs/2610.30151), [2510.17149](https://arxiv.org/html/2510.17149v3) | 2026-12-03 |
| 6 | A2A needs much more code than MCP | Unverified | [2603.22823](https://arxiv.org/abs/2603.22823), figure from a search summary. Verify before presenting | 2026-12-03 |
| 7 | `ListTasks` returns only visible tasks, with cursor paging | Agrees | [Spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 3.1.4 | 2026-12-04 |

## Sources

Read: the pages linked above and the S02E04 lesson; the two benchmark preprints in part. My own reasoning: the layer table, the reading on complexity and the adoption steps.
