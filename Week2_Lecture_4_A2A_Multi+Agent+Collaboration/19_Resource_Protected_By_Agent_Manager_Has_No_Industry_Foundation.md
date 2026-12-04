# 19. An agent manager as the protector of resources lacks industry confirmation, so I do not consider it

> I found insufficient industry confirmation for protecting resources with a manager agent, so I have no foundation to consider it: access, queue and limits stay in code, and the separate idea of an agent that ranks competing requests rests on thin, early evidence.

Related: [18 Code owns the only way in](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [07 Team of agents](07_Team_Of_Agents.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md)

Source: S02E04 figure "Managers", checked against papers and vendor posts on 2026-12-04.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Manager agent | A model that stands between agents and resources or tools, with a queue and rules | Agent mediator, coordinator agent | A policy engine in code |
| Gate | Code that decides who may do what | Policy enforcement point | A model's opinion |
| Arbitration | Ranking requests that compete for one scarce resource | Prioritization | Authorization |
| Coordinator | One agent that acts for all users | Orchestrator | A manager between separate agents |
| Global context | Project knowledge the managers receive | Shared goal and priorities | Permission data |

## 1. The problem

The figure puts managers in front of resources and tools. **Is there a foundation for letting an agent protect them?**

## 2. What the figure says

![Global project context feeds a box of managers. A manager of resources queues agents A and B, a manager of tools queues agent C, each has rules, the two managers resolve conflicts, and a human joins when needed.](img/agent-managers-gate-resources-and-tools.png)

- **Important:** every request goes through a manager, and the managers resolve conflicts between themselves.
- **Not important:** the agent names and the count of rules.
- **Not shown:** whether the rules run as code, how a conflict between managers ends, and what happens on a timeout.

## 3. Four jobs in one box

| Job | Who does it in my design | Why |
|---|---|---|
| Decide who may access | Code ([18](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md)) | [OWASP](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/): authorize in downstream systems, not in the model |
| Queue, lock, limit | Code | Same input, same result |
| Rank competing needs | Possibly a model, as advice | Unproven, see section 5 |
| Handle exceptions | A human | Accountability |

```mermaid
flowchart LR
    A["Agent request"] --> G{"Gate in code:<br/>allowed?"}
    G -->|"no"| X["Refuse"]
    G -->|"yes"| Q["Queue, locks, limits in code"]
    Q -->|"free"| R[("Resource or tool")]
    Q -.->|"conflict rules cannot rank"| M["Model advice: a ranking"]
    M -.-> H["Rule or human decides"]
    H --> Q
    style G fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
    style M fill:#888,stroke:#888,color:#fff
```

## 4. Evidence against the manager as protector

| Source | Finding | Limit |
|---|---|---|
| [Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) | A model classifier gates tool calls and missed 17% of 52 real overeager actions. The post says it does not replace careful human review on high-stakes infrastructure | A per-call filter with no queue or global context |
| [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) | Adaptive attacks bypassed 12 defenses, most with over 90% success | Abstract read; not a test of manager agents |
| [Cursor](https://cursor.com/blog/scaling-agents) | An integrator role for quality control and conflicts "created more bottlenecks than it solved" | One company's report, no controlled comparison |
| [AIOS](https://arxiv.org/html/2403.16971v4) | The closest design: tool and access managers that use hashmaps for conflicts and privilege groups | The paper does not say they are not agents. Reading them as plain code is my inference |

## 5. The nearby idea: an agent that coordinates or ranks

This is a different job from protection, and no source tests the figure's design.

| Source | Finding | Limit |
|---|---|---|
| [Worse Together](https://arxiv.org/html/2610.00583) | One coordinator for all users beat per-user agent teams in all four environments; merge queue 92 to 93% of the best value against 78 to 81% | Preprint. The coordinator replaces the agents. Added leads and instructions let some teams beat it |
| [CoAgent](https://arxiv.org/html/2606.15376v1) | No central manager: code orders writes and each affected agent repairs its conflict | Preprint, partly read, small tests |
| [Power grid study](https://arxiv.org/html/2604.09823) | A model mediator, direct negotiation and a deterministic method gave mixed results | One test case |

## My take

- **I do not build a manager agent to protect resources.** The confirmation I need is not there.
- **What would reopen it:** a production report or controlled test where a manager agent between separate agents beats code rules plus a human, with attack testing.
- **Infrastructure analogy:** a firewall and a lock manager are not asked for their opinion. A change board ranks competing changes, and still cannot grant itself rights.

## Cautions

- My search was limited to one day and public sources. Missing confirmation is not proof that no one runs this.
- A manager holds global context and broad access, which makes it a prime target and a single queue for everyone. This is my reasoning.

## Summary

Protection stays in code. A manager agent as protector lacks industry confirmation. Agent coordination of scarce resources is a separate, early research topic.

```mermaid
flowchart LR
    M["Manager agent in the figure"] --> P{"Protect resources?"}
    P -->|"confirmation insufficient"| C["Access, queue, limits stay in code"]
    M --> Q{"Rank competing needs?"}
    Q -->|"early research"| A["Advice only"]
    A --> H["Rule or human decides"]
    style P fill:#d44,stroke:#d44,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my conflicts cannot be written as a priority rule?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Manager agents with queues and rules guard resources and tools | Lecture-specific; insufficient industry confirmation | S02E04 figure; the sources in sections 4 and 5, none of which tests it | 2026-12-04 |
| 2 | Managers resolve conflicts between themselves | Unverified | No source found. Verify before presenting | 2026-12-04 |
| 3 | Global project context improves the managers' decisions | Unverified | [Worse Together](https://arxiv.org/html/2610.00583) tests a coordinator, not this. Verify before presenting | 2026-12-04 |
| 4 | A human joins when needed | Agrees, as a general practice | [OWASP](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) item 6 | 2026-12-04 |
| 5 | A model classifier gating Claude Code tool calls missed 17% of 52 real overeager actions | Agrees, vendor's own measurement | [Auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) | 2026-12-04 |
| 6 | Adaptive attacks bypassed 12 defenses, most with over 90% success | Agrees, abstract only | [arXiv 2510.09023](https://arxiv.org/abs/2510.09023) | 2026-12-04 |
| 7 | Cursor's integrator role created more bottlenecks than it solved | Agrees, one company's report | [Cursor](https://cursor.com/blog/scaling-agents) | 2026-12-04 |
| 8 | AIOS tool and access managers use hashmaps for conflicts and privileges | Agrees; reading them as plain code is my inference | [AIOS](https://arxiv.org/html/2403.16971v4) | 2026-12-04 |
| 9 | One coordinator beat per-user agent teams; merge queue 92 to 93% against 78 to 81% | Agrees, preprint | [Worse Together](https://arxiv.org/html/2610.00583) | 2026-12-04 |
| 10 | CoAgent orders writes in code and lets each affected agent repair its conflict | Agrees, preprint, partly read | [CoAgent](https://arxiv.org/html/2606.15376v1) | 2026-12-04 |
| 11 | A model mediator gave mixed results against negotiation and a deterministic method | Agrees, preprint, one test case | [Power grid study](https://arxiv.org/html/2604.09823) | 2026-12-04 |
| 12 | In some settings, added leads or instructions let teams beat the coordinator | Agrees, preprint | [Worse Together](https://arxiv.org/html/2610.00583) | 2026-12-04 |

## Sources

Read: the Claude Code auto mode and Cursor posts, Worse Together (HTML), AIOS v4 (all but the end), the power grid paper (HTML), CoAgent (partly), the abstract of The Attacker Moves Second, OWASP LLM06:2025. My own reasoning: the four jobs, the design diagram, the take and the cautions.
