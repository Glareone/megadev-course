# Should my own cards also live on my MCP server as an MCP App?

Date: 2026-11-23
Topic: my project shows cards in my own UI; I want to think about shipping the same cards as an MCP App (a `ui://` HTML resource linked to a tool) so that third-party clients can show them, with a text fallback for hosts that cannot
Lecture: S02E03 Agentic Capabilities, transcript part on elicitation and MCP Apps (the `preview_exchange` tool, the `decide_exchange` tool, the branded proposal)

Related: [15 MCP Apps and the lecturer's preview tool](../Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) · [01 MCP resources](../Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) · [20 Sandbox against jailbreak and prompt injection](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [Reminders index](README.md)

I want to get back to this a little later and think about it again. The sound base looks like one data contract for the cards, with my UI and a bundled View as two renderers. My users run Claude Code, Copilot and ChatGPT. My cards are a React component that talks to the agent over AG-UI or A2A, and the buttons are HITL confirmations, so the proof of a confirmation matters more than the card (see the entry on note 16).

Where the topic already appears:

| Where | What it holds |
|---|---|
| [15 MCP Apps and the lecturer's preview tool](../Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) | How an MCP App works, the fallback, security, the market, four options for my cards |
| [01 MCP resources](../Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) | `ui://` as a resource form, and Claude Code hiding it from its list |
| [20 Sandbox against jailbreak and prompt injection](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) | Tenant checks stay behind the server when a View calls tools |

Open: whether the React renderer fits one self-contained HTML file, whether Claude Code renders apps or only shows text, and whether elicitation for confirmations is enough.
