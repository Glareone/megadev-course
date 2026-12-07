# Come back to the lecture record and decide how my agent is exposed behind Front Door

Date: 2026-12-03
Topic: the lecture names polling, server-sent events and push notifications, chosen by responsiveness and persistence. I use the HTTP+JSON binding with `POST /message:send`. Note 15 says Front Door does not support SSE, so long work must survive a closed channel
Lecture: S02E04 Multi-Agent Collaboration, the A2A interaction part

Related: [W2L4 15 A2A behind Front Door](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) · [W2L4 14 JSON-RPC and the weight of A2A](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) · [W2L4 04 JSON-RPC envelope vs A2A contract](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [W2L4 13 Agent Card is what I publish](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) · [Reminders index](README.md)

I want to come back to this part of the lecture record and then check my own setup. What does my send do when the work runs longer than the origin timeout? Does the caller set return immediately? What is the timeout on the route? Which callers can receive a webhook, and how do I protect it? How do I poll, and do I reuse connections? What do my WebSockets do on a 5-minute silence and at the 2-hour limit? What does my Agent Card declare for streaming and push? I also want to watch the gRPC preview and the WebSocket binding proposal.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 15 A2A behind Front Door](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) | The options, limits, design and choice table |
| [W2L4 14 JSON-RPC and the weight of A2A](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) | The three bindings and what is optional |
| [W2L4 04 JSON-RPC envelope vs A2A contract](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/04_JSON-RPC_Envelope_Vs_A2A_Contract.md) | Streams, push delivery and reconnection |
| [W2L4 13 Agent Card is what I publish](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) | What the card declares |

Open: whether any long task of mine fails today at the origin timeout, and whether I need real streaming for a partner.
