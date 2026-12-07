# Review which of my agent links need A2A and which need only a call

Date: 2026-12-02
Topic: I have bound agents with A2A, and other teams use plain RPC with their own SDK. Note 04 says JSON-RPC is an envelope and A2A is a contract, so the question is per link: does it need a task lifecycle, a question back, streaming, push, auth and discovery, or is it one short call between two services of mine
Lecture: S02E04 Multi-Agent Collaboration, the A2A part (cards, messages, tasks, `INPUT_REQUIRED`)

Related: [W2L4 04 JSON-RPC envelope vs A2A contract](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [W2L4 01 Five reasons a task earns a subagent](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [Reminders index](README.md)

I want to come back to this and list every agent-to-agent link I run or plan. For each: who owns the other side, how long the work runs, whether the callee ever asks a question back, and whether the result must survive a disconnect. Then mark it A2A, plain call, or MCP tool. I also want to read the live A2A spec again for the three inconsistencies I found (method naming, which transport carries all requests, security field names), check which binding my A2A SDK exposes and how it handles the version header, and re-check the claims I marked unverified: the IBM ACP merger and the adoption numbers.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 04 JSON-RPC envelope vs A2A contract](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/04_JSON-RPC_Envelope_Vs_A2A_Contract.md) | The layers, what each defines, contract against SDK, the choice table, the spec inconsistencies |
| [W2L4 01 Five reasons a task earns a subagent](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md) | The same test at a business boundary: the supplier's agent |
| [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) | A2A `INPUT_REQUIRED` as a confirmation channel |
| [S02E01 reminder: what an orchestrator passes to an A2A peer](2026-11-15-a2a-peer-context-and-cancel-s02e01-note-22.md) | Decision summary or full trace for a peer, and cancellation |

Open: whether any of my links is one call dressed up as a protocol, what a plain-RPC link costs me when a partner team joins, and whether A2A's Agent Card helps me more than a registry I already have.
