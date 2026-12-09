# 11. The reviewer agent: read-only, a clean context, a fixed checklist and at most three rounds

> The procedure is a skill and the limits are an agent file: the reviewer gets the diff and the intent, returns findings with evidence, and the loop stops after three rounds.

Related: [02 Before the merge](02_Merge_Review_Second_Pair_Of_Eyes.md) · [12 The way back](12_The_Way_Back_After_The_Merge.md) · [01 Skill or agent for exploring](01_Skill_Or_Agent_For_Explore_Loops.md) · [13 Sol-loop history](13_How_The_Sol_Loop_Got_Here.md)

Source: S01E05 transcript (the sol-loop), and the pages in Sources. Checked 2026-11-09.

## 1. The problem

[Note 02](02_Merge_Review_Second_Pair_Of_Eyes.md) places a second reviewer before the PR. This note says how to build it, and how its loop ends.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Reviewer agent design"] ~~~ i2["Revision loop"] ~~~ i3["Reconciling with PR bots"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Does it help, which tier"] ~~~ o2["Sol-loop history"] ~~~ o3["Skill or agent"] ~~~ o4["What an agent may do"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Does it help, which tier](02_Merge_Review_Second_Pair_Of_Eyes.md) · [Sol-loop history](13_How_The_Sol_Loop_Got_Here.md) · [Skill or agent](01_Skill_Or_Agent_For_Explore_Loops.md) · [What an agent may do](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md).

## 2. Designing the reviewer agent

Same split as in [note 01](01_Skill_Or_Agent_For_Explore_Loops.md): the **procedure** is a skill, the **isolation and limits** are the agent file.

```markdown
---
name: review-second-eyes
description: Review a diff for correctness against the stated intent. Read-only. Use before filing a PR.
tools: Read, Grep, Glob
model: <fast, cheap model>
---
You get: the diff, the intent in two sentences, and the acceptance checks.
You do not get the author's reasoning. Do not ask for it.
Check, in this order:
1. Does the diff do what the intent says, and nothing else?
2. Cases the change misses: empty input, failure paths, concurrency, old data.
3. Anything the change breaks outside the diff (callers, config, migrations).
4. Tests: do they test the behavior or only the code path?
Return at most 8 findings. Each: severity, file:line, evidence, a fix hint.
List what you did not check. If clean, say "no findings" and why.
Skip style nits.
```

| Design choice | Reason |
|---|---|
| **Read-only tools** | A reviewer that edits becomes a second author. Isolation is lost |
| **Clean context: diff, intent, acceptance checks** | Independence from the author's assumptions. Smaller and cheaper too |
| **Fixed checklist, ordered** | A cheap model follows a short list better than "review this" |
| **Capped findings and "skip nits"** | The sol-loop learned to "push back on nits" so reviews do not bloat the scope |
| **"What you did not check"** | The human sees the holes in the review, not only its findings |
| **Evidence with file and line** | I can verify a finding in seconds, so noise is cheap to discard |

A runnable version of this design is in [`.claude/review-loop/`](../.claude/review-loop/README.md): the procedure as a skill, the reviewer as an agent with its model in the header, git history and PR comments read through `git` and `gh`. It is not enabled and has not been run.

### The revision loop

```mermaid
flowchart TD
    S["Author: change ready, tests green"] --> R1["Reviewer: round 1"]
    R1 --> C{"Findings?"}
    C -->|"None"| DONE["File PR, attach the review record"]
    C -->|"Some"| TR["Author triages each: fix, push back with a reason, or defer"]
    TR --> R2["Reviewer: next round on the new diff"]
    R2 --> N{"Round 3 reached?"}
    N -->|"No"| C
    N -->|"Yes"| ESC["Stop. Open items go to a stronger model or to me"]
    style N fill:#d44,stroke:#d44,color:#fff
    style DONE fill:#2a7,stroke:#2a7,color:#fff
```

- **Stop after three rounds.** The lecturer's number, added after loops "way longer than they should" caused scope creep.
- **The author may push back.** A finding is a claim to check, not an order. Each pushback is one line with a reason.
- **The loop lives in the parent.** The author agent calls the reviewer each round, as the sol-loop does. Only the reviewer runs isolated.

### After the PR: reconciling the reviewer with the bots

The lecturer's later version keeps going after the PR is filed: "Babysit the PR until all automated reviewers and CI are green" ([the seven edits](13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits)). Two reviewers now judge one change, and the author has to reach one decision.

```mermaid
flowchart TD
    PR["PR filed with the review record"] --> BOT["Bot comments and CI result"]
    BOT --> F["Fresh helper: list open findings from the bots, mark which my reviewer already raised"]
    F --> T["Author triages each: fix, push back with a reason, defer"]
    T --> FIX["Fixes, one commit per finding"]
    FIX --> BOT
    T -->|"round limit or only nits left"| H["Stop. Open items to me"]
    style T fill:#d44,stroke:#d44,color:#fff
    style H fill:#2a7,stroke:#2a7,color:#fff
```

| Case | Decision |
|---|---|
| My reviewer and a bot raise the same finding | Fix it. Two independent hits are the strongest signal I get |
| Only a bot raises it | Check the evidence. Fix if it ties to the intent or a failing check, otherwise push back or defer |
| Only my reviewer raised it, the bot is silent | Keep it. The bot sees the PR from another angle and is not a veto |
| A bot asks for a change that undoes another finding | The intent decides. Record the reason in the PR |
| A nit | Push back in one line. This is how the loop stays small |

**Two guards, because this loop has no natural end:** a round limit (the slide caps the sol-loop at three, and the same cap fits here) and a fresh helper for each round, so the bot comments do not fill the author's thread ([the seven edits](13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits): the lecturer's reports of scope creep and context bloat).

## My take

For an agentic platform, the reviewer is a worker with a very small contract: input is a diff and an intent, output is findings with evidence, tools are read-only. That is easy to describe, to cap and to log.

## Summary

Clean context, read-only tools, capped findings, a round limit, and the author may push back.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Running the reviewer before the PR saves the team's time | **Lecture-specific** | The lecturer's stated reason for the sol-loop | 2026-11-09 |
| 2 | Stop after three rounds | **Lecture-specific** | The lecturer's rule, added after scope creep. See [the seven edits](13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits) | 2026-11-09 |
| 3 | The reviewer should be read-only with a clean context | **My interpretation** | Design reasoning from independence and from [Lecture 2: 12](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) (a fresh subagent sees only what I give it) | 2026-11-09 |
| 4 | A later round with the bots needs its own round limit and a fresh helper | **My interpretation** | The lecturer's slide caps only the agreement loop and has no limit on the babysit step ([the seven edits](13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits)). The guard is my design reasoning | 2026-11-09 |
| 5 | A harness can run a custom subagent on a chosen model | **Agrees (search summary)** | [Claude Code subagents](https://code.claude.com/docs/en/subagents): `.claude/agents/` files with a `model` field | 2026-11-09 |

## Sources

- S01E05 transcript (the sol-loop, the PR bots, the merge button)
- [GitHub CLI manual: gh pr view](https://cli.github.com/manual/gh_pr_view) for the commands in the example skill. Section 2 and "My take" are my own reasoning, apart from the lecturer's steps
