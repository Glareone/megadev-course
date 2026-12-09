# 2. Connecting the agent to the data: access to much, context for one step

> I give the agent access to past, present, user and business data, let it load on demand, and limit what it can change or send out.

Related: [01 Factory and ownership](01_Coder_Engineer_Product_Engineer.md) · [03 Act, ask or advise](03_Risks_Of_Delegating_Work_to_Agent.md) · [W2L5 15 Findings from production data](../Week2_Lecture_5_Agent_Reliability/15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md) · [Lecture 2: 9 Tools and prompt injection](../Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md) · [07 Subscriptions](07_Grokbot_Subscriptions_Primitive.md) · [W2L5 05 Guardrails by intervention point](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [10 Mind map and explain it back](10_Mind_Map_And_Explain_It_Back.md)

Source: the S03E01 written lesson, Kent's talk, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Connection | The agent can reach a system | Tool, MCP server, integration | Context |
| Context | What the model reads for the current step | Context window | Everything the agent can reach |
| Knowledge | What I wrote down so it lasts, such as ADRs and docs | Knowledge base | Live data |
| Just-in-time retrieval | The agent keeps pointers (paths, queries, links) and loads data with tools when needed | On-demand loading | Loading everything up front |
| Telemetry | Data a running product sends about what happens | Observability data | Product analytics, which is about user behavior |
| Lethal trifecta | Private data, untrusted content and a way to send data out, all in one agent | Willison's term | Prompt injection alone |
| ADR | Architectural decision record: a short file saying what was decided and why | Decision log | Documentation of how to use something |
| MCP | Model Context Protocol, a standard way to offer tools and data to an agent | Connector | The data itself |
| DORA | Google Cloud's research programme on software delivery | "State of DevOps" reports | A product |

## 1. The problem

The information a decision needs sits in many systems and was written at different moments: production, documentation, reports, issues, git history. An agent that sees only the codebase decides without most of it. I want to know how to connect it without drowning it or opening a leak.

## 2. Four moments of data

| Moment | Example sources | What the agent learns |
|---|---|---|
| Past | Git history, ADRs, old issues, incidents | Why it is this way |
| Now | Production logs, error tracker, telemetry | What is happening |
| Users | Bug reports, analytics, feedback, call transcripts | Whether the job gets done |
| Intent | Roadmap, business goals | What should happen next |

The lesson lists telemetry, user feedback, business context and product analytics as foundations for leverage. Kent's "Review and Recommend" skill gathers production and usage data, issues, code and git history before it proposes options.

## 3. Access is not context

```mermaid
flowchart LR
    P["Past<br/>git, ADRs, incidents"] --> C
    N["Now<br/>logs, errors, telemetry"] --> C
    U["Users<br/>reports, analytics, calls"] --> M["Mask personal data"] --> C
    I["Intent<br/>roadmap, goals"] --> C
    C["Connections<br/>read-only tools"] -->|"query for this step"| X["Context for this step"]
    K["Short index and rules<br/>loaded up front"] --> X
    X --> A["Agent"]
    A -->|"needs more"| C
    A --> O["Answer with evidence"]
    style X fill:#d44,stroke:#d44,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
    style M fill:#2a7,stroke:#2a7,color:#fff
```

Anthropic advises "the smallest possible set of high-signal tokens" and describes a hybrid: some data up front for speed, the rest fetched at run time. Runtime exploration is slower than reading prepared data. A large set of overlapping tools is a common failure.

Worked example for "why did checkout errors rise?":

| Bad | Good |
|---|---|
| Paste a week of logs, the whole wiki and all open issues into the prompt | The agent queries the error tracker for the window, reads the commits that touched the failing path, then opens the one related ADR |

The same question as a sequence: the context grows only by what each step asks for.

```mermaid
sequenceDiagram
    participant Me
    participant Agent
    participant Errors as Error tracker
    participant Git as Git history
    participant ADR as ADR folder
    Me->>Agent: Why did checkout errors rise?
    Agent->>Errors: errors in this time window
    Errors-->>Agent: one failing path
    Agent->>Git: commits touching that path
    Git-->>Agent: two commits
    Agent->>ADR: open the related decision
    ADR-->>Agent: why it was built this way
    Agent-->>Me: likely cause, evidence, proposed fix
```

## 4. The limit: the lethal trifecta

Production data is private. User feedback is untrusted content. Web access or messaging is a way out. An agent with all three can be tricked into sending my data to an attacker.

```mermaid
flowchart LR
    U["Untrusted content<br/>a bug report with hidden instructions"] --> A["Agent"]
    P["Private data<br/>production, customers"] --> A
    A --> E["Way to send out<br/>web request, message, link"]
    E --> L["Data reaches the attacker"]
    A -.->|"my control: cut here"| X["No outbound path<br/>when untrusted text is in"]
    style L fill:#d44,stroke:#d44,color:#fff
    style X fill:#2a7,stroke:#2a7,color:#fff
```

- Connections are read-only by default. This limits damage, but does not stop a leak.
- Where untrusted text enters, I cut the outbound path.
- Personal data is masked before the agent reads it.

## My take

An agent is only as good as what it can reach and check. I expect good connections to speed up diagnosis and improve resilience. I measure that, for example as time to find the cause of an incident, before I claim it.

## Summary

Many connections, little context per step, and no open path from untrusted text to the outside.

## Open questions

- Which source would change my agent's decisions the most if I connected it first?
- How do I measure the effect of one connection on time to find a cause?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Access to internal data makes AI help more | **Agrees**: DORA links it to individual effectiveness and code quality | [DORA AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model) | 2026-12-09 |
| 2 | Data connections improve resilience and delivery speed | **Unverified**: the DORA page does not say it. Verify before presenting | Same page | 2026-12-09 |
| 3 | Agents need detailed information about user activity (lesson) | **Lecture-specific** | S03E01 lesson | 2026-12-09 |

## Sources

- [DORA, AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model)
- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Simon Willison, The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)

The pages were read through a fetch agent. The four moments, the worked example and the three limits are my own reasoning.
