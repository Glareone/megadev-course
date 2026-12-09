# 12. The way back: before an agent merges on its own, I name how its change is undone

> The merge is a point on a line, and what I owe after it is as long as what I do before it: revert, flag, rollout, rollback or a log of agent actions.

Related: [02 Before the merge](02_Merge_Review_Second_Pair_Of_Eyes.md) · [11 Reviewer agent](11_Reviewer_Agent_And_Revision_Loop.md) · [03 The gap](03_The_Gap_Build_Speed_Vs_Keeping_Up.md)

Source: S01E05 transcript and the lecturer's sketch, and the pages in Sources. Checked 2026-11-09.

## 1. The problem

Tests and reviewers lower the chance of a bad merge. They do not remove it. This note is about limiting what gets through.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Ways back by change type"] ~~~ i2["Where a merge needs a human"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Review before the merge"] ~~~ o2["Autonomy by risk"] ~~~ o3["Done after release"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Review before the merge](02_Merge_Review_Second_Pair_Of_Eyes.md) · [Autonomy by risk](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [Done after release](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md).

## 2. The other side of the button: the way back

"Merge button itself is just a button, but there's a lot that goes into the before and after of that button." Notes [02](02_Merge_Review_Second_Pair_Of_Eyes.md) and [11](11_Reviewer_Agent_And_Revision_Loop.md) are the before. The lecturer's sketch adds the after.

![The merge step as a box between two dashed arrows: what comes before, and what comes after](img/merge-step-before-and-after-sketch.png)

**The story.** One solid box labelled **Merge**. A dashed arrow runs into it from the left and a dashed arrow runs out of it to the right. The box is the only fixed thing. The two dashed lines are everything that leads to it and follows it, and they are where the work of a workflow goes.

**Important:**
- **The merge is a point on a line, not an end.** The change still has to live in production.
- **The right-hand arrow is as long as the left one.** Whatever I build before the merge, I owe an equal amount after it.
- **Both lines are dashed:** each team fills them with its own steps (tests, review, flags, rollout, revert).
- **Mistakes break through** "even if you have the best engineers in the world obsessively reviewing things". The lecturer's frustration after the click: "What if the changes were broken? ... How do I undo the damage?"

**Not important:** the drawing tool's selection marks at the top right of the picture.

**Speed raises the price of having no way back.** Agents push more changes to the button each day. If the chance of a bad change per merge stays the same, bad changes grow with volume. The reviewer and the tests lower the chance. The way back limits the cost of each change that still gets through. DORA, the research programme behind the most used delivery metrics, splits them into **throughput** (change lead time, deployment frequency, failed deployment recovery time) and **instability** (change fail rate, deployment rework rate). Failed deployment recovery time is the way back measured in minutes. The 2025 DORA report calls AI an **amplifier** of what a team already does well or badly and links AI adoption to higher throughput.

**Ways back, by what I can undo.** These are common practice, and I have not checked them against a source here.

| Way back | What it undoes | What it needs from me |
|---|---|---|
| Revert one commit | Code of one change | Small, single-purpose changes. A squash merge makes one change one commit |
| Switch a flag off | Behavior in production, without a deploy | The change shipped behind a flag |
| Stop a staged rollout | Reach of the change, while few users see it | A rollout in steps with a health check at each step |
| Roll back a release | Everything in one release | A previous release that still runs |
| Undo a data change | Data, only if planned | A migration that can go back, a backup, or expand-then-contract steps. Often the hardest |
| Undo what an agent did outside the repo | Messages sent, tickets changed, files moved | A log of agent actions, and tools that can reverse them. Not covered by git |

**Rule for AI-heavy work:** before an agent may merge on its own, I can name the way back for that kind of change. If I cannot, the change stops at the human gate.

**When this does not fit.** The lecturer says it himself: "You don't have to think the way I think ... if I was writing code for a pacemaker, I would probably be fired."

| Domain | Can I revert cheaply? | Where to put the effort |
|---|---|---|
| Web app with staged rollout | Yes | After side is strong. Agents can go far on their own |
| Internal tools | Yes | Light before, light after |
| On-premise product with customer-run upgrades | Hard | Heavy before, careful release gates |
| Safety-critical or regulated software | No | Human sign-off before. Agents prepare evidence, they do not merge |

His closing rule: "You should adjust your workflows based on how you work and what is and isn't working for you ... and be willing to adjust them as things change" ([the seven edits](13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits)).

## My take

The pacemaker remark is the useful part of the merge sketch. The degree of autonomy comes from how revertable a change is, not from how good the model is. Where AI is heavily involved, I treat "what is the way back for this change?" as a required field of the change, next to "what does it do?" and "how was it tested?". The same question applies to my agentic platform: before an agent acts, what evidence does it produce, and after it acts, what is the undo? High-risk uses need approval under the AI governance rules.

## Summary

Autonomy follows how revertable a change is. If I cannot name the way back, the change stops at the human gate.

## Open questions

- Where does the review record live: the PR text, a file, or both?
- For my platform, which agent actions are revertable and which are not, and who owns the way back for each (code, data, messages, tickets)?
- Do I record the way back in the PR text, so a person on call finds it fast?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Staged rollouts, nightlies and QA make a bad merge cheaper | **Lecture-specific** | The lecturer's experience at his employers. Standard release-engineering practice, but no source was read for this note. Verify before presenting | 2026-11-09 |
| 2 | DORA splits delivery metrics into throughput and instability, and instability holds change fail rate and deployment rework rate | **Agrees** | [DORA metrics history](https://dora.dev/guides/dora-metrics/history/), via a search summary. Page not read in full | 2026-11-09 |
| 3 | "Failed deployment recovery time" replaced "mean time to recover" | **Agrees** | Same DORA page, via a search summary | 2026-11-09 |
| 4 | The 2025 DORA report calls AI an amplifier and links AI adoption to higher throughput | **Agrees** | [DORA 2025 report page](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) and [Google's summary](https://blog.google/technology/developers/dora-report-2025/), via search. Report not read | 2026-11-09 |
| 5 | AI adoption raises instability (more failed changes) | **Unverified** | No change-fail-rate figure found for AI. Read the DORA report before presenting this as fact | 2026-11-09 |
| 6 | More changes per day means more bad changes reach production if the per-change rate stays the same | **My interpretation** | Arithmetic from volume. Not a measured result | 2026-11-09 |
| 7 | Autonomy should match how revertable a change is | **My interpretation** | Reasoning from the pacemaker remark. Not from a source | 2026-11-09 |
| 8 | The table of ways back (revert, flag, staged rollout, release rollback, data undo, agent actions) | **My interpretation** | Common practice, no source read. Verify before presenting | 2026-11-09 |

## Sources

- S01E05 transcript (the sol-loop, the PR bots, the merge button)
- [DORA metrics history](https://dora.dev/guides/dora-metrics/history/) and [DORA 2025 report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/)
- The merge sketch is the lecturer's slide, copied to `img/`
- The tables of ways back and domains, and "My take", are my own reasoning
