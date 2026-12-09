# 4. PR quality starts in the ticket

> I write testable acceptance criteria in the ticket, hand the same text to both reviewers, show evidence per criterion in a small PR, and keep for myself the question of whether the ticket was right.

Related: [01 Factory and ownership](01_Coder_Engineer_Product_Engineer.md) · [03 Act, ask or advise](03_Risks_Of_Delegating_Work_to_Agent.md) · [Lecture 5: 02 Before the merge](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [Lecture 5: 02, the way back](../Lecture_5_Workflows_not_tool_sets/12_The_Way_Back_After_The_Merge.md#2-the-other-side-of-the-button-the-way-back) · [05 What others recommend](05_Change_Quality_Recommendations.md) · [06 A ticket is done when the user can do it](06_Done_Means_The_User_Can.md) · [09 Product engineer vs product manager](09_Product_Engineer_vs_Product_Manager.md) · [11 Books](11_Books_For_Product_Engineers.md) · [Reminder: get back to this](../notes_for_later_use/2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md)

Source: my own review setup (CodeRabbit, plus Claude Code on a Haiku model with the Superpowers review skill), Kent's talk, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Ticket | The Jira issue that states what the change is for | Issue, story | The PR description, which says what was done |
| Acceptance criteria | Statements I can check as pass or fail | Definition of done for one ticket | The implementation plan |
| Coverage of the ticket | Which criteria the PR meets, and with what evidence | Traceability | Test code coverage |
| PR | Pull request: the change offered for merge | CL (Google) | A commit |
| CodeRabbit | A review product that comments on a filed PR | PR bot | The reviewer agent |
| Superpowers | A public set of agent skills. Its `requesting-code-review` skill sends a reviewer subagent | Skill | A model |
| Subagent | A helper agent with its own context | Reviewer agent | A second run of the author's session |
| Haiku | Anthropic's small, fast Claude model | Cheap tier | The Superpowers skill, which names no model |
| CI | Continuous integration: automated build and tests on each change | Pipeline checks | A review |

## 1. The problem

I want better PRs, not only more review comments. My two reviewers work well together in my experience, which I have not measured. A reviewer can compare code with intent only if the intent reaches it, so I need to know what each one reads.

## 2. The process: quality in, catch, contain

Kent gives the order: get quality in, catch what is bad before production, contain what gets through.

```mermaid
flowchart LR
    T["Ticket: outcome, criteria,<br/>out of scope, way back"] --> Q["Agent lists what is<br/>missing or untestable"]
    Q -->|"I fix the ticket"| T
    T --> A["Author agent:<br/>small PR"] --> S["Superpowers review<br/>on Haiku"]
    S -->|"findings"| A
    S --> P["PR: evidence<br/>per criterion"] --> C["CodeRabbit and CI"]
    C -->|"findings"| A
    C --> H["Me: right thing?<br/>acceptable risk?"]
    H -->|"ticket was wrong"| T
    H --> M(["Merge, with a way back"])
    style T fill:#d44,stroke:#d44,color:#fff
    style M fill:#2a7,stroke:#2a7,color:#fff
```

## 3. What each reviewer reads

| | Superpowers review | CodeRabbit |
|---|---|---|
| Runs | Before the PR, when I ask | On the filed PR |
| Intent it gets | What I pass as plan or requirements, plus a description | Linked Jira issue: title, description, readable named custom fields |
| Not read | My session history | Issue comments and discussion |
| Code it gets | A range between two commits | The PR, with repository context |
| Result | Critical, Important, Minor, and a merge verdict | Comments, and per issue: Addressed, Not addressed or Unclear |
| Model | Chosen by me: the skill names none | Chosen by the vendor |

What reaches each reviewer:

```mermaid
flowchart LR
    subgraph J["Jira ticket"]
        D["Title, description,<br/>named custom fields"]
        C["Comments"]
    end
    D -->|"I pass it in, with two commits"| S["Superpowers review<br/>before the PR"]
    D -->|"key in title, branch or Closes line"| R["CodeRabbit<br/>on the PR"]
    C -.-x|"not assessed"| R
    C -->|"I copy decisions up"| D
    S --> V1["Critical, Important, Minor"]
    R --> V2["Addressed, Not addressed, Unclear"]
    style D fill:#2a7,stroke:#2a7,color:#fff
    style C fill:#d44,stroke:#d44,color:#fff
```

So a decision that lives only in a Jira comment reaches neither reviewer unless I copy it into the description or the requirements.

Details that decide whether CodeRabbit checks the ticket at all:
- The Jira key goes in the PR title, in the branch name, or in a line starting `Closes`, `Fixes`, `Resolves` or `Refs`. Any other mention adds no requirements.
- An underscore next to the key in a branch name stops the match, and a closed issue counts as background only.
- Pre-merge checks default to `warning`, which does not block. Built-in checks also depend on the configuration version.

## 4. A ticket a reviewer can check

| Part | Bad | Good |
|---|---|---|
| Outcome | "Add Discord login" | "A new user can create an account with Discord" |
| Criteria | "Works correctly" | "A user who denies consent returns to sign in with a message" |
| Out of scope | Silent | "No account linking in this change" |
| Failure cases | Silent | "Provider timeout shows retry, creates no account" |
| Way back | Silent | "Behind a flag, off by default" |
| Job done | "Merged" | "Sign-ups through Discord appear in analytics" |

The PR then answers criterion by criterion:

```text
AC1 new user signs up with Discord   test: signup_discord_new_user     pass
AC2 consent denied returns to sign in test: signup_discord_denied      pass
AC3 provider timeout                  not covered, reason and follow-up
```

CodeRabbit also flags changes outside the linked issue, so an explicit "out of scope" line gives it something to hold the PR to.

## 5. Size and the model

| Rule | Example | Basis |
|---|---|---|
| **Small PRs**: file count matters too | Split a refactor from the sign-in change | Google: 100 lines is usually reasonable, 1000 too large. Applying it to agent reviewers is my assumption |
| **Haiku first**, stronger model for auth, data, money, migrations | A text change stays on Haiku, a migration escalates | [Lecture 5: 02](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) |
| **Same family** shares blind spots | Claude writes, Claude and CodeRabbit review | My reasoning, no guarantee |

## My take

Two good reviewers fed by a vague ticket agree on the wrong thing. The ticket is where I act as a product engineer: I decide the outcome and the cases, and the agent can draft them for me to correct.

I would add one step before any code: ask the agent to read the ticket and list what is untestable, missing or contradictory. Fixing a sentence is cheaper than fixing a PR.

## Cautions

- A criterion that is "Addressed" is a model's judgment, not a passing test.
- The ticket text and the diff go to external services. Only approved tools get them, and no restricted data.
- More review comments are not more quality. Noise gets ignored.

## Summary

Quality in: a testable ticket. Catch: the same intent given to two reviewers, evidence per criterion, small PRs. Contain: a way back. The judgment on the ticket stays mine.

## Open questions

- How many findings from each reviewer do I accept, and how many are noise?
- How often does a defect escape because the ticket never named the case?
- Which criteria should be a blocking check and which a warning?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | CodeRabbit assesses a PR against linked Jira issues, not their comments | **Agrees** | [Linked issues](https://docs.coderabbit.ai/guides/linked-issues), [Jira](https://docs.coderabbit.ai/integrations/jira) | 2026-12-09 |
| 2 | Pre-merge checks warn by default and block only in `error` mode with Automatic Approvals | **Agrees** | [Pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks) | 2026-12-09 |
| 3 | The Superpowers review takes requirements and two commits, and names no model | **Agrees** | [SKILL.md](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md), [reviewer prompt](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/code-reviewer.md) | 2026-12-09 |
| 4 | Small changes are reviewed more thoroughly | **Agrees** for human review | [Google, small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html) | 2026-12-09 |
| 5 | Quality in, catch, contain is the order of work (Kent) | **Lecture-specific**, verify before presenting | `s03e01-transcript.md`, the closing part on the week's three phases | 2026-12-09 |
| 6 | My two-reviewer setup improves PR quality | **Unverified**: my experience, not measured | Own observation | 2026-12-09 |

## Sources

- [CodeRabbit, linked issues](https://docs.coderabbit.ai/guides/linked-issues), [Jira integration](https://docs.coderabbit.ai/integrations/jira), [pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks)
- [Superpowers, requesting-code-review](https://github.com/obra/superpowers/blob/main/skills/requesting-code-review/SKILL.md)
- [Google engineering practices, small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)

The pages were read through a fetch agent. The process diagram, the ticket table, the example block, the ticket check before code and "My take" are my own reasoning.
