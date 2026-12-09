# 1. Coder, engineer, product engineer: a factory raises the level, owning the outcome is my step

> A software factory moves me away from writing and reading code, but I become a product engineer only when I also own whether the thing should exist and whether the user can now do the job.

Related: [Lecture 5: 02 Merge review](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [Lecture 5: 05 Agents maintain the tools, I review](../Lecture_5_Workflows_not_tool_sets/05_Agents_Maintain_The_Tools_I_Review.md) · [Week 3, Lecture 1 README](README.md) · [02 Connect the data](02_Connecting_Agent_To_The_Data.md) · [03 Act, ask or advise](03_Risks_Of_Delegating_Work_to_Agent.md) · [04 PR quality starts in the ticket](04_PR_Quality_Starts_In_The_Ticket.md) · [06 A ticket is done when the user can do it](06_Done_Means_The_User_Can.md) · [09 Product engineer vs product manager](09_Product_Engineer_vs_Product_Manager.md) · [10 Mind map and explain it back](10_Mind_Map_And_Explain_It_Back.md) · [11 Books](11_Books_For_Product_Engineers.md)

Source: the S03E01 written lesson, the transcript of Kent's talk that opens the week, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Coder | The part of my work that answers "how do I write it?" | Implementer, ticket taker (Kent) | A person: one engineer does all three kinds of work |
| Engineer | The part that answers "is it built right, verified and safe to run?" | Software engineer | Coder |
| Product engineer | The part that answers "is it the right thing, and can the user now do the job?" | PE (the lesson) | Product manager, who picks the problem and why |
| Agent | A model that works in a loop with tools | Coding agent | A chat assistant that only answers |
| Harness | The specs, checks, tools and guidance around an agent | "Environment" (the lesson) | The model itself |
| Software factory | A setup where agents turn specs into shipped software | "The factory model" (Osmani) | AI factory |
| Dark factory | A software factory where no human reviews the code | Level 5 (Shapiro) | A factory with human review |
| AI factory | NVIDIA's term for compute infrastructure that trains and serves models | Not a software process | Software factory |
| Level of abstraction | What I read and steer: code, diffs, specs, outcomes | Layer of abstraction | Seniority |
| In, on, out of the loop | The human inspects each output, improves what produces it, or leaves the agent to it | Supervision modes (Morris) | The agent loop, which is the model calling tools |

## 1. The problem

The lecture says my job moves from writing code to deciding what gets built. Factory talk says the same thing in other words. I want to know what moves by itself when agents take over code, and what I have to take on myself.

## 2. The ladder: coder, engineer, product engineer

Each step adds to the one before. It does not replace it.

```mermaid
flowchart LR
    C["Coder<br/>how do I write it?<br/>output: code"] -->|"+ verify, run, roll back"| E["Engineer<br/>is it built right and safe?<br/>output: a working system"]
    E -->|"+ choose, cut, measure"| P["Product engineer<br/>is it the right thing?<br/>outcome: the user does the job"]
    A["Agents"] -.->|"take most of"| C
    A -.->|"help with"| E
    P -->|"what to build next"| C
    style C fill:#888,stroke:#888,color:#fff
    style E fill:#2a7,stroke:#2a7,color:#fff
    style P fill:#d44,stroke:#d44,color:#fff
```

| | Ticket: "add sign in with Discord" (Kent's example) |
|---|---|
| Coder | Writes the Discord login |
| Engineer | Tests it, secures it, plans how to roll it back |
| Product engineer | Asks which sign-in methods and data sources will follow, builds the part that makes adding them cheap, then checks that users get in |

The lesson says this is not a change of role: it is a shift in how I think and decide, and most codebases are not ready for autonomous development. Kent keeps product decisions, long-term architecture and responsibility for production with the human.

## 3. Two axes, not one

"Moving up" mixes two different moves.

```mermaid
quadrantChart
    title Two separate moves (positions are illustrative)
    x-axis "I work in code" --> "I work from outcomes"
    y-axis "I own how it is written" --> "I own whether it should exist"
    quadrant-1 "Product engineer with a factory"
    quadrant-2 "Product engineer by hand"
    quadrant-3 "Coder"
    quadrant-4 "Factory without ownership"
    "Writes every line": [0.15, 0.15]
    "Reviews every diff": [0.4, 0.3]
    "Spec-only team, no user check": [0.8, 0.2]
    "Founder who hand-codes": [0.2, 0.8]
    "Target": [0.82, 0.85]
```

A team can work only from specs and still build the wrong thing. The lesson puts it as the move from "is the ticket done?" to "can the user now do what they need?".

## 4. What others delegate, and where they work

| Source | Delegated | Kept by the human | Level of work |
|---|---|---|---|
| [Kief Morris, on Fowler's site](https://www.martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html) | The "how" loop | The "why" loop and the harness | On the loop: improve what produces the code |
| [OpenAI, harness engineering](https://openai.com/index/harness-engineering/) | Code, tests, CI, docs, reviews | Priorities, acceptance criteria, validating outcomes | "Humans steer. Agents execute." |
| [Addy Osmani, factory model](https://addyosmani.com/blog/factory-model/) | Long tasks run from specs | Requirements, architecture, tradeoffs, test design | "building the factory that builds your software" |
| [Dan Shapiro, five levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) | Grows level by level | Diffs, then specs and tests | The top level is the dark factory |
| [StrongDM factory](https://factory.strongdm.ai/) | All code and all review | Specs and scenarios | Code must not be written or reviewed by humans |
| [Anthropic, internal study](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) | Easy to verify, low stakes or boring work | Design and "taste" | Most can fully delegate only 0 to 20% of their work |

- **They agree on direction.** Humans move away from typing and toward intent, checks and judgment.
- **They differ on how much a human reads.** OpenAI keeps humans steering. StrongDM removes human review.
- **Practice is behind the vision.** The Anthropic survey (132 engineers and researchers, one company, self-reported, 2025) shows heavy use and little full delegation.
- **What engineers want is not measured here.** Most of these pages say where engineers should work.

Morris separates where the human stands. The "why" loop turns ideas into working software, and the "how" loop produces specs, code and tests.

```mermaid
flowchart LR
    subgraph WHY["Why loop: mine"]
        I["Idea"] --> O["Outcome for the user"] --> I
    end
    subgraph HOW["How loop: the agent's"]
        S["Spec"] --> C["Code"] --> T["Tests"] -->|"fail"| C
    end
    I -->|"intent and criteria"| S
    T -->|"pass: working software"| O
    T -->|"needs judgment"| M["Me"]
    M -->|"improve specs, checks, guidance"| S
    style WHY fill:none,stroke:#d44
    style M fill:#2a7,stroke:#2a7,color:#fff
```

## My take

I agree with the lecture: the move is coder, then engineer, then product engineer. The factory is the environment I build so that I can work higher. It is not the goal, and it does not make me a product engineer.

The infrastructure analogy: automated provisioning took away the manual server setup. Deciding which service should run, and answering for it, stayed with people.

## Cautions

- These are early 2026 pages in a field that changes within weeks. Re-check before presenting.
- OpenAI, StrongDM and Anthropic sell or use their own tools. Their results may not carry over to my codebase.
- I do not quote a speed-up number. [METR](https://metr.org/blog/2026-02-24-uplift-update/) says its newer data gives an unreliable signal of the current productivity effect.

## Summary

Factories raise the level I work at. Owning the outcome is a second step that I take myself. Both matter: a high level without ownership builds the wrong thing faster.

## Open questions

- Which of my daily tasks are easy enough to verify that I can delegate them fully?
- What proof would I need before I stop reading diffs for one kind of change?
- How do I measure that a user can now do the job, for a change I ship?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The role moves from writing code to deciding what is built (lecture) | **Agrees** as a direction | Morris, OpenAI and Osmani pages above | 2026-12-09 |
| 2 | Agents can run the whole development process (the lesson states it as an assumption) | **Differs** today: full delegation is a small share of work in the one survey read | [Anthropic study](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) | 2026-12-09 |
| 3 | Taking tickets is no longer the human's job (Kent) | **Lecture-specific** | Kent's talk | 2026-12-09 |
| 4 | "AI factory" means agent-run software development | **Differs**: NVIDIA uses it for compute infrastructure | [NVIDIA glossary](https://www.nvidia.com/en-us/glossary/data-science/ai-factory/), search summary, verify before presenting | 2026-12-09 |

## Sources

- [Kief Morris, Humans and agents in software engineering loops](https://www.martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html)
- [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/)
- [Addy Osmani, The factory model](https://addyosmani.com/blog/factory-model/)
- [Dan Shapiro, The five levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)
- [StrongDM AI, Software factories](https://factory.strongdm.ai/)
- [Anthropic, How AI is transforming work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic). The page was read in part: verify the figures there before presenting.
- [METR, uplift update](https://metr.org/blog/2026-02-24-uplift-update/)
- [NVIDIA, AI factory](https://www.nvidia.com/en-us/glossary/data-science/ai-factory/)

The pages from Morris to METR were read through a fetch agent. The two axes, the coder row of the Discord example, the ladder table wording and the infrastructure analogy are my own reasoning.
