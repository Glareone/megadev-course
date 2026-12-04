# 22. HITL as a DAG (directed acyclic graph): a human approval is a node, and it holds only for the version I approved

> I draw approval as a node that other steps depend on, so only what needs my yes has to wait; an edit creates a new version that needs a new approval, and code that holds the credential enforces what the graph only describes.

Related: [21 Control per step and replanning](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) · [18 Code owns the only way in](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [03 Fan-out and fan-in](03_Fan-Out_Fan-In_Judgement.md) · [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L1 04 HITL and execution isolation](../Week2_Lecture_1_Agent_Primitives/04_HITL_And_Execution_Isolation.md) · [W2L2 07 Workflows on the fly](../Week2_Lecture_2_Building_an_Agent/07_Workflows_On_The_Fly_And_Todo_Lists.md) · [W2L2 06 Workflow vs LangGraph](../Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md)

Source: S02E04 lesson, "Dependencies", checked against product docs and one paper on 2026-12-04.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| HITL | Human in the loop: a person decides inside the process | Approval step | A chat reply |
| DAG | Directed acyclic graph: steps and one-way dependencies, no loops | Job graph | A state machine |
| Node | One step, done by code, an agent or a human | Task, job | An agent |
| State machine | The states a thing is in and the allowed moves, loops included | Draft, approved, published | A DAG |
| Gate | Code that allows an action now, for exactly this content | Policy enforcement point | An edge in a graph |
| Version | The exact content, identified by a hash | Commit | A file name |
| Superstep | A LangGraph round of nodes that run together | - | A node |

## 1. The problem

A process has steps that can run side by side, steps that wait for others and steps that wait for me. **How do I express that, so approval blocks the right thing and cannot be slipped past?**

## 2. What the lecture says

The lecturer: agents or code control the process "by defining which steps can run in parallel and which depend on each other"; publishing a comment can be blocked until a human approves it, and then it "cannot be edited without additional approval". "One way to achieve this kind of logic is a directed acyclic graph (DAG)."

## 3. Approval as a node

```mermaid
flowchart LR
    D["Draft comment v1"] --> A{"Human approves v1"}
    D --> S["Other work that needs no approval"]
    A -->|"yes"| G{"Gate in code:<br/>hash equals approved v1?"}
    G -->|"yes"| P["Publish v1"]
    G -->|"no"| X["Refuse"]
    A -->|"no, with reason"| N["Stop this pass"]
    style A fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

| A pause in the conversation | An approval node |
|---|---|
| Everything waits | Only dependent steps need to wait, if the engine schedules per node |
| The yes is a sentence in history | The yes is a record: who, which version, when |
| Order lives in the model's head | Order is data that code can check |

## 4. The twist: no edits after approval

A DAG cannot loop back. The edit rule needs approval tied to a version, and a state machine for the life of the item.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Waiting: submit version
    Waiting --> Approved: human approves this hash
    Waiting --> Draft: reject with reason
    Approved --> Draft: any edit makes a new version
    Approved --> Published: gate checks the hash
    Published --> [*]
```

It works like a build: change an input, and everything downstream is stale. Each pass through the graph is one version.

| Question | Answered by |
|---|---|
| What can run in parallel, what waits | The DAG |
| What state is this item in | The state machine |
| May this exact content go out now | The gate, see [18](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) |

## 5. What engines give

| Engine | What the docs say | Watch out |
|---|---|---|
| [Airflow 3.1](https://airflow.apache.org/docs/apache-airflow/3.1.0/tutorial/hitl.html) | `ApprovalOperator` and other HITL operators inside a DAG, with assigned users, a default answer and a timeout | A default answer decides when nobody does. I default to reject |
| [GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) | A job waits for a required reviewer and cannot read environment secrets before approval; self-review can be prevented | One of up to six reviewers is enough, so it is not a quorum. Admins can bypass by default. On Free, Pro and Team plans required reviewers work for public repositories only. [`needs`](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions) defines job order (from a summary) |
| [LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts) | `interrupt` pauses; parallel interrupts are resumed by ID; cycles are allowed | On resume "the runtime restarts the entire node from the beginning", so side effects before the interrupt must be idempotent |

In LangGraph nodes run in supersteps, so I expect a branch beside a waiting interrupt not to move past that superstep until I resume. I have not tested it; verify before presenting.

**GitHub's secrets rule is the pattern I want:** before approval the job does not even hold the means to act.

## 6. When a model draws the graph

[LLMCompiler](https://arxiv.org/html/2312.04511v2) has a model plan tool calls as a DAG, runs each as soon as it is ready, and on replanning produces a new set of tasks and dependencies. It reports up to 3.7 times lower latency (older models). The planner can wire dependencies wrongly (appendix, from a summary).

| My rule (my reasoning) | Why |
|---|---|
| The model proposes steps and edges | It adapts, see [21](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) |
| Code adds required approval nodes, or rejects the plan | The model must not plan the approval away |
| Code checks for cycles and unknown steps before running | A bad graph fails early |
| A new graph keeps only approvals whose version is unchanged | An old yes does not cover new content |

## My take

- **Start fixed.** A graph in code with one approval node covers most flows. A model-drawn graph comes when the steps really differ per request.
- **Infrastructure analogy:** a release pipeline. Tests run side by side, production waits for a sign-off on one build, and a new commit needs a new run.

## Cautions

- The graph protects nothing if the agent holds the publishing credential and can call the target directly.
- Many approval nodes turn into automatic clicking.

## Summary

The DAG says what waits for what. Approval is a node bound to one version. Edits and rejects live in a state machine. The gate in code enforces it.

```mermaid
flowchart LR
    D["DAG: what waits for what"] --> A{"Approval node for one version"}
    A -->|"approved hash"| G["Gate in code"]
    G --> P["Publish"]
    E["Any edit"] -.->|"new version, new approval"| A
    style A fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my flows pause the whole run where only one branch needs to wait?
- What counts as an edit: any byte, or only fields a reader sees?
- What happens when nobody answers in time?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Agents or code can define parallel and dependent steps | Agrees | [LLMCompiler](https://arxiv.org/html/2312.04511v2) 3.2, 3.4, partly read | 2026-12-04 |
| 2 | Actions can be blocked until a human approves | Agrees | [Airflow](https://airflow.apache.org/docs/apache-airflow/3.1.0/tutorial/hitl.html), [GitHub](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), [LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-04 |
| 3 | A DAG can achieve "approved content cannot be edited without new approval" | Differs in part | A DAG gives order only. Version binding and a gate are needed. My reasoning | 2026-12-04 |
| 4 | Airflow 3.1 has approval and other HITL operators with assigned users, defaults and timeouts | Agrees | [Airflow HITL](https://airflow.apache.org/docs/apache-airflow/3.1.0/tutorial/hitl.html) | 2026-12-04 |
| 5 | A GitHub environment job waits for one of up to six reviewers and gets no environment secrets before; self-review can be prevented, admins bypass by default, and plan limits apply | Agrees | [Environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) | 2026-12-04 |
| 6 | GitHub `needs` defines job order | Unverified, from a page summary. Verify before presenting | [Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions) | 2026-12-04 |
| 7 | LangGraph restarts the whole node on resume, and parallel interrupts resume by ID | Agrees | [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-04 |
| 8 | A LangGraph branch beside a waiting interrupt does not pass that superstep | Unverified, my expectation, not tested. Verify before presenting | [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 2026-12-04 |
| 9 | LLMCompiler reports up to 3.7 times lower latency and builds new tasks on replanning | Agrees, older models, partly read | [arXiv 2312.04511](https://arxiv.org/html/2312.04511v2) | 2026-12-04 |
| 10 | LLMCompiler's planner can wire dependencies wrongly | Unverified, from a page summary of the appendix. Verify before presenting | [arXiv 2312.04511](https://arxiv.org/html/2312.04511v2) | 2026-12-04 |

## Sources

Read: the linked pages; LLMCompiler and the GitHub workflow syntax partly. The S02E04 text. My own reasoning: sections 3 and 4, the superstep expectation, the rules in section 6, the take and the cautions.
