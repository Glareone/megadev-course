# 3. Risks of delegating work to an agent: it acts, asks or only advises, and code enforces the level

> I sort agent work into three levels by risk, write the levels down for the agent, and enforce the dangerous ones with permissions and credentials, because a written rule only guides.

Related: [01 Factory and ownership](01_A_Factory_Raises_The_Level_I_Work_At_Owning_The_Outcome_Is_A_Separate_Step.md) · [02 Connect the data](02_Connect_The_Agent_To_The_Data_And_Let_It_Fetch_What_Each_Step_Needs.md) · [W2L1 14 Tool approval](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L5 10 Four code checks](../Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) · [Lecture 5: 10 Fleet lab threat model](../Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) · [04 PR quality starts in the ticket](04_PR_Quality_Starts_In_The_Ticket_Because_Reviewers_Check_Only_The_Intent_They_Are_Given.md) · [05 What others recommend](05_Small_Changes_Short_Concrete_Comments_And_A_Real_Human_Gate_Are_What_Others_Recommend_For_Change_Quality.md)

Source: my own agent setup (a risk section in my AI workbook), Kent's talk, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| AI workbook | My written guidance for the agent, with a section on risks | AGENTS.md, CLAUDE.md | Enforced configuration |
| Autonomy level | What the agent may do with one kind of action | Allow, ask, deny | Model capability |
| One-way door | A change that is very hard to undo (Kent) | Irreversible action | A two-way door, which is easy to revert |
| Blast radius | How much breaks if the action is wrong | Impact | Likelihood |
| Permission rule | A harness setting that allows, asks or denies a tool call | `permissions` in Claude Code | A sentence in a prompt |
| Hook | My code that runs before a tool call and can block it | `PreToolUse` | A prompt instruction |
| Sandbox | An operating system limit on files and network for what the agent runs | Isolation | A permission rule |
| OWASP | An open security community. Its LLM list names Excessive Agency as a risk | LLM06 | A standard I certify against |

## 1. The problem

An agent with connections to real systems can also change them. Asking for approval on everything makes me the bottleneck. Approving nothing puts production at risk. I want a rule for which work is which, and something that holds when the model ignores the rule.

## 2. Three levels

| Level | The agent | Typical work |
|---|---|---|
| Act | Does it and reports | Read code and logs, run tests, edit on a branch |
| Ask | Prepares it and waits for my approval | Push, merge, change shared configuration, change a data model |
| Advise | Explains and proposes, runs nothing | Patch production, delete data, run scripts against production |

The level follows the factors of the action, not the tool name:

```mermaid
flowchart TD
    A["Action the agent wants to take"] --> P{{"Changes production<br/>or real data?"}}
    P -->|yes| V["ADVISE ONLY<br/>patch prod, delete data, run scripts there"]
    P -->|no| D{{"Hard to undo or<br/>wide blast radius?"}}
    D -->|yes| Q["ASK ME FIRST<br/>push, merge, shared config, data model"]
    D -->|no| C{{"Can the result<br/>be checked?"}}
    C -->|no| Q
    C -->|yes| T["ACT AND REPORT<br/>read logs, run tests, edit a branch"]
    V -->|"agent hands me"| H["Proposal, commands, way back"]
    Q -->|"after approval"| T2["Runs, then reports"]
    T -.->|"evidence over time can move<br/>an action from ask to act"| Q
    style V fill:#d44,stroke:#d44,color:#fff
    style T fill:#2a7,stroke:#2a7,color:#fff
```

## 3. A written rule guides, it does not block

The Claude Code docs say it directly: permission rules are enforced by Claude Code, not by the model, and instructions in a prompt or `CLAUDE.md` do not change them. My workbook tells the agent what I want. It cannot stop a wrong call.

| Layer | What it does | How far it holds |
|---|---|---|
| Workbook text | Shapes what the agent tries | Guidance only |
| Allow, ask, deny rules | The harness checks each call. Deny wins over ask, ask over allow | Command patterns can be bypassed |
| `PreToolUse` hook | My code blocks a call | As good as my check |
| Sandbox | Operating system limits on files and network | Does not depend on the command text |
| Credentials | The identity cannot write to production | The downstream system refuses |

A dangerous call has to get past every layer, and only some of them are code.

```mermaid
flowchart TD
    A["Agent decides to patch production"] --> W["1. Workbook says no"]
    W -->|"model ignores it"| R["2. Permission rule on the command"]
    R -->|"other spelling slips past"| K["3. Hook: my code inspects the call"]
    K -->|"my check misses it"| S["4. Sandbox: is production reachable?"]
    S -->|"network is open"| C["5. Credential: can this identity write?"]
    C -->|"no"| X["Production refuses"]
    R & K & S -->|"catches it"| B["Blocked earlier"]
    style W fill:#888,stroke:#888,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
    style X fill:#2a7,stroke:#2a7,color:#fff
```

An example of the middle layer (not run):

```json
{
  "permissions": {
    "allow": ["Bash(git log *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Bash(kubectl patch *)"]
  }
}
```

The docs warn that such a rule is not a security boundary: `Bash(git push *)` misses `git -C . push origin main`. So "never patch production" rests on the last row: the agent holds no credential that can do it. OWASP says the same for excessive agency: least permission, approval for high-impact actions, and authorization in the downstream system.

## My take

I already do the written part. The check I apply to each "advise only" line is: what stops the command if the model runs it anyway? If the answer is the text, I add a read-only identity first and a deny rule second.

It is the same as production access for a new engineer: the onboarding page says not to patch by hand, and the role also does not allow it.

## Cautions

- A level can be wrong in both directions. Too many approvals get clicked through.
- Reading is not harmless: see the lethal trifecta in [02](02_Connect_The_Agent_To_The_Data_And_Let_It_Fetch_What_Each_Step_Needs.md).
- Permission behavior differs between harnesses and versions. I checked Claude Code only.

## Summary

Act, ask, advise. Text sets the intent, and permissions, sandbox and credentials hold the line.

## Open questions

- Which actions have earned a move from ask to act, and what evidence moved them?
- Which "advise only" lines in my workbook have no enforcement behind them?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Prompt and `CLAUDE.md` text does not enforce restrictions | **Agrees** | [Permissions](https://code.claude.com/docs/en/permissions), [Memory](https://code.claude.com/docs/en/memory) | 2026-12-09 |
| 2 | Command deny rules are not a security boundary | **Agrees** | [Permissions](https://code.claude.com/docs/en/permissions) | 2026-12-09 |
| 3 | High-impact actions need approval and downstream authorization | **Agrees** | [OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | 2026-12-09 |
| 4 | One-way and two-way doors sort decisions (Kent) | **Lecture-specific** as used here | Kent's talk | 2026-12-09 |

## Sources

- [Claude Code, Permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code, Memory](https://code.claude.com/docs/en/memory)
- [OWASP, LLM06 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

The pages were read through a fetch agent. The three levels and my workbook practice are mine. The factor diagram, the example rules and the onboarding analogy are my own reasoning.
