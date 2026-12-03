# 15. Behind Azure Front Door an A2A agent can offer polling, push, WebSocket as a custom binding or gRPC in preview, but not SSE, so long work must survive a closed channel

> Front Door states that it does not support Server-Sent Events, which carry streaming in the JSON-RPC and HTTP+JSON bindings. A long task therefore returns an ID at once, and the caller learns the rest by push or by reading the task. Every channel that stays open has a time limit, WebSocket included.

Related: [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [14 JSON-RPC and the weight of A2A](14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) · [13 Agent Card is what I publish](13_Agent_Card_Is_What_I_Publish.md) · [16 Several pods need shared state](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md) · [17 Checkpointer and Redis](17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md)

Source: S02E04 lesson, "Agent2Agent", the A2A spec and proto file (main branch, release 1.0.0), A2A proposal 1864 and Microsoft Learn pages on Front Door, checked on 2026-12-03. My setup: the HTTP+JSON binding, `POST /message:send`.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Polling | The caller reads the task with `GetTask` | Status check | Retrying the send |
| Streaming | Events on an open response: SSE, or a gRPC stream | Server stream | WebSocket |
| Push | The agent posts task updates to the caller's webhook | Callback | A new task toward the caller |
| Return immediately | The send answers with a task before the work ends | Asynchronous send | Streaming |
| Custom binding | A transport of my own, declared by URI in the card | Extension of A2A | A standard binding |
| Origin timeout | How long Front Door waits on my agent | Backend timeout | Task duration |

## 1. The problem

The lesson: "An interaction can be handled in a few ways: polling, server-sent events, or push notifications. The pattern we choose here depends mostly on our needs for responsiveness and persistence." **My agent sits behind Front Door and some work is long. What can I offer a caller?**

## 2. The options

| Option | Standard A2A | Behind Front Door | Condition |
|---|---|---|---|
| Polling: `GET /tasks/{id}` | Yes | **Works** | Back off between reads |
| Push to the caller's webhook | Yes | **Works** | The caller is reachable. The post leaves my agent outbound |
| Blocking `POST /message:send` | Yes | Short work only | First byte within the origin timeout: 60 s by default, 240 s at most |
| SSE: `POST /message:stream`, task subscribe | Yes | **Not supported** | Microsoft's statement |
| WebSocket | No, custom binding | Works on Standard and Premium | Closed after 5 minutes idle and after 2 hours. Caching off on the route |
| gRPC streaming | Yes, gRPC binding | Public preview | HTTP/2 and HTTPS to the origin, every origin in the group gRPC-enabled, no Private Link in preview |

A send waits by default until the task ends or is interrupted. For long work behind Front Door that default fails, so the caller asks to return at once, and registers its webhook in the same send if it has one:

```json
{
  "message": { "messageId": "msg-1", "role": "ROLE_USER", "parts": [{ "text": "Analyse the file." }] },
  "configuration": {
    "returnImmediately": true,
    "taskPushNotificationConfig": {
      "url": "https://caller.example.com/a2a/webhook",
      "authentication": { "scheme": "Bearer", "credentials": "<webhook-token>" }
    }
  }
}
```

## 3. The design

```mermaid
sequenceDiagram
    participant C as Caller
    participant F as Front Door
    participant A as My agent
    C->>F: POST /message:send, returnImmediately, webhook config
    F->>A: forward
    A-->>C: Task ID, working
    alt caller has a webhook
        A->>C: push update, outbound
    else no webhook
        C->>F: GET /tasks/id, backing off
    end
    C->>F: GET /tasks/id
    A-->>C: current state and artifacts
```

A caller can also register the webhook later with `POST /tasks/{id}/pushNotificationConfigs`.

- **Important:** push is the signal and `GetTask` is the truth. **Not important:** which of the two wakes the caller.

| Rule | Why |
|---|---|
| Card for the Front Door route: HTTP only, `capabilities.streaming` false | A standard client then does not try SSE |
| Streaming over gRPC or WebSocket gets its own card and host name | The flag covers the whole card, false makes streaming operations fail (3.3.4), and all bindings of one agent must offer the same operations (5.1) |
| Card: `pushNotifications` true only if I built it | The flag is a promise |
| Read the task after any reconnect or quiet period | A reconnecting client may miss updates, and push guarantees one delivery attempt |
| Make sends safe to repeat | A timeout does not say whether the work started |
| With several instances, share the task store first | A later `GetTask` may reach another instance ([16](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md)) |
| Reuse connections when polling | A new connection per read is what wastes sockets |

## 4. If I also offer WebSocket

The spec shows WebSocket as a custom-binding example: an entry in `supportedInterfaces` with its own URI as `protocolBinding` (5.8). Only callers that implement it can use it, so I keep the standard HTTP route for everyone else, on its own card when the two differ in streaming. Such a binding documents its streaming, errors and authentication. A [proposal](https://github.com/a2aproject/A2A/issues/1864) for a WebSocket binding is open. Behind Front Door I send heartbeats more often than every 5 minutes and plan for reconnection.

## 5. Choosing

| Situation | Choice |
|---|---|
| Answer in seconds | Blocking send |
| Long job, caller reachable | Return at once, push, read the task |
| Long job, caller not reachable | Return at once, poll |
| A user watches progress, my own client | WebSocket, then read the task after reconnecting |
| Real SSE is required | A route that bypasses Front Door, which changes my security and network design |

## Cautions

- Front Door's origin timeout also cancels a response that pauses longer than it in mid-body. Its client keep-alive of 90 seconds cannot be changed.
- The WebSocket and gRPC rows are Standard and Premium. gRPC is a preview.
- A push webhook is an address my agent will call. I validate it against internal targets.

## Summary

Behind Front Door I plan for a channel that closes. The send returns a task ID, push or polling brings the caller back, and the task holds the truth. SSE is out, and WebSocket is mine alone.

## Open questions

- What happens in my system today when `POST /message:send` runs longer than the origin timeout?
- Which of my callers can receive a webhook?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | There are three ways: polling, SSE, push | Agrees for the HTTP bindings; gRPC streams natively, custom bindings may add more | Lesson; [spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 3.5, 5.8, 9.1 | 2026-12-03 |
| 2 | Front Door does not support SSE, and supports WebSocket with these limits | Agrees | [Front Door WebSocket](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/websocket) | 2026-12-03 |
| 3 | Origin timeout 16 to 240 s, 60 s default, pauses cancel the response | Agrees | [Service limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits), Front Door sections | 2026-12-03 |
| 4 | gRPC on Front Door is in public preview with server streaming | Agrees, may age | [Front Door gRPC](https://learn.microsoft.com/en-us/azure/frontdoor/grpc) | 2026-12-03 |
| 5 | A send blocks by default and can return immediately | Agrees | [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto) | 2026-12-03 |
| 6 | A send can carry the webhook config; streaming is one card flag and bindings must be equivalent | Agrees | [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto), [spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 3.3.4, 5.1. The separate card is my design | 2026-12-04 |

## Sources

Read: the pages linked in the table and the S02E04 lesson. My own reasoning: the design, the rules, the choice table, polling and socket use, and the webhook caution.
