# 13. How the sol-loop got here: seven edits, each answering something observed

> The lecturer's review skill began as three sentences and changed seven times, mostly by moving the finish line and adding limits.

Related: [11 The reviewer agent](11_Reviewer_Agent_And_Revision_Loop.md) · [02 Before the merge](02_Merge_Review_Second_Pair_Of_Eyes.md) · [08 Skills as building blocks](08_Skills_As_Building_Blocks.md)

Source: S01E05 transcript and the lecturer's two slides. Checked 2026-11-09.

## 1. The problem

A workflow skill is rarely right the first time. This note follows how one review skill changed, to see which kinds of edit mattered.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Seven edits"] ~~~ i2["Kinds of fix"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Reviewer design and loop"] ~~~ o2["Does it help, which tier"] ~~~ o3["Workflow skills"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Reviewer design and loop](11_Reviewer_Agent_And_Revision_Loop.md) · [Does it help, which tier](02_Merge_Review_Second_Pair_Of_Eyes.md) · [Workflow skills](08_Skills_As_Building_Blocks.md).

## 2. How the sol-loop got here: seven edits

Why a second family at all: the lecturer found that one model family "might not be my favorite for writing code, but they were incredibly thorough for reviewing it". So he writes with his preferred model and brings the other in before the PR. The skill began as three sentences and changed seven times, each time because he watched the agent do something he did not want.

![The lecturer's slide: sol-loop as three sentences, a model name and one CLI call](img/sol-loop-first-version-slide.png)

The first slide holds the whole skill: "Use gpt-5.6-sol to review your work. Keep asking for feedback and addressing it until you have code that both you and Sol agree on. You can call Sol using the Codex CLI: `codex -p (prompt)`". One instruction, one stop condition ("both agree"), one example call.

![The lecturer's later slide: the same skill with a loop limit, a pull request step and a babysit step added](img/sol-loop-second-version-slide.png)

The later slide has five paragraphs: review until "both you and Sol agree on" the code, "Stop after 3 loops if you can't agree. Push back on nits and don't let these reviews bloat your scope.", how to call Sol, "When you both agree, file a pull request with your changes.", "Babysit the PR until all automated reviewers and CI are green."

| Edit | What he saw | The line he changed or added | Type of fix |
|---|---|---|---|
| v1 | Nothing yet | The three sentences above | Starting idea |
| v2 | The agent stops once both agree | "When you both agree, file a pull request with your changes" | **Goal moved to the real finish line** |
| v3 | PR reviewers catch what the agents missed | "Babysit the PR until all automated reviewers and CI are green" | **Finish line moved again** |
| v4 | Loops run long, scope creeps | "Stop after three loops if you can't agree. Push back on nits" | **A limit and a stance** |
| v5 | A subagent calling the CLI reads the whole CLI history and bloats context and bill | The model made available as a subagent inside the harness (see [Lecture 4: 06](../Lecture_4_Harness/06_Self_Management_Pi_Herdr.md)) | **Capability change** |
| v6 | Claude cannot start a subagent on a model outside its list | A custom, hard-coded subagent, the "sol agent". The skill says: call Sol with the custom agent through the subagent tool | **A capability moved from text into an agent** ([01](01_Skill_Or_Agent_For_Explore_Loops.md)) |
| v7 | A better tool appeared in the harness | "Use the delegate tool", with the tool descriptions fixed in the open source project | **New tool, and fixing the tool** |

**Important:**
- **Every edit answers something he observed.** He audits what agents do and writes the fix as a sentence.
- **The finish line moved three times** (agree, then PR, then green PR). A skill's end condition is the first thing to check.
- **Limits go in the text as numbers.** "Three loops" is something the agent can follow.
- **Cost showed up as a side effect** (a subagent reading a long history). Look at the bill, not only the result.
- **Open source helped:** "if you rely on open source tools, you can fix these things when they break."

**Not important:** which two model families, which GUI, the cursor mark on the slides. The pattern fits any pair.

## Summary

Check the end condition first, put limits in the text as numbers, and fix the tool when the tool is the problem.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The reviewer model is `gpt-5.6-sol` | **Agrees (search summary)** | Listed as the flagship of OpenAI's GPT-5.6 family (with Terra and Luna), released July 2026: [OpenRouter](https://openrouter.ai/models/openai/gpt-5.6-sol), [Box model card](https://developer.box.com/guides/box-ai/ai-models/openai-gpt-5-6-sol-model-card). OpenAI's own page not read. The transcript's "Soul" is "Sol" | 2026-11-09 |
| 2 | `codex -p (prompt)` calls the model with a prompt | **Unverified** | Third-party Codex CLI references describe `-p` as `--profile`, and OpenAI's docs describe `codex exec` for non-interactive runs ([docs](https://developers.openai.com/codex/noninteractive), via search). Check `codex --help` before presenting | 2026-11-09 |
| 3 | T3 Code has a delegate tool and a new-thread tool | **Unverified** | Not found in a search. [T3 Code README](https://github.com/pingdotgg/t3code) not read for tools. Verify before presenting | 2026-11-09 |
| 4 | The later slide caps only the agreement loop. The babysit step has no limit on it | **My reading of the slide** | `img/sol-loop-second-version-slide.png`. The text may continue below the cut | 2026-11-09 |
| 5 | The writing model "Fable Five" and the PR reviewers "Macroscope", "Code Rabbit", "Greptile" | **Unverified** | Names as spoken in the transcript. Code Rabbit and Greptile are PR review products. Not checked individually | 2026-11-09 |

## Sources

- S01E05 transcript and slides, copied to `img/`
- The type-of-fix column and "Important / Not important" are my own reading
