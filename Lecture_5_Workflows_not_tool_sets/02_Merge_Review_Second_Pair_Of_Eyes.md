# 2. Before the merge: a second pair of eyes from a fast, cheap reviewer

> A PR bot such as CodeRabbit helps but guarantees nothing. A separate reviewer agent, on a fast and cheap model, with a clean context and a narrow brief, adds an independent check before the PR is filed and a bounded revise-and-recheck loop after it. It is a filter that makes my review easier, not a replacement for tests, bots, a human or a way back.

Related: [11 Reviewer agent and revision loop](11_Reviewer_Agent_And_Revision_Loop.md) · [12 The way back](12_The_Way_Back_After_The_Merge.md) · [01 Skill or agent for exploring](01_Skill_Or_Agent_For_Explore_Loops.md) · [03 The gap](03_The_Gap_Build_Speed_Vs_Keeping_Up.md) · [08 Skills as building blocks](08_Skills_As_Building_Blocks.md) · [Lecture 4: 08 Model routing and cost](../Lecture_4_Harness/08_Settings_Model_Routing_Cost.md) · [Lecture 4: 17 Cost per task](../Lecture_4_Harness/17_Cost_Per_Task.md) · [Lecture 2: 12 Subagents vs workers](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) · [W2L4 02 Worker and judge are two roles](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [W2L4 03 Fan-out, fan-in and judgement](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/03_Fan-Out_Fan-In_Judgement.md) · [W3L1 01 A factory raises the level I work at](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) · [W3L1 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [W3L1 05 Change quality](../Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md) · [13 Sol-loop history](13_How_The_Sol_Loop_Got_Here.md)

Source: S01E05 transcript (the sol-loop and the merge button with its sketch `img/merge-step-before-and-after-sketch.png`, with the PR reviewers named in the story). Papers, DORA and vendor docs checked on 2026-11-09 as search summaries, see [Fact-check](#fact-check).

## 1. The problem

The lecturer reviews with a second model family before he files the PR, then babysits the PR until the automated reviewers and CI are green. His first version stopped too early, and the PR bots still found things his agents missed. So no single check is enough.

Where does a sol-loop-style reviewer fit in the path to the merge button, does a second reviewer help, and can a fast, cheap model do the job?

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Where the reviewer sits"] ~~~ i2["Does a second reviewer help"] ~~~ i3["Which model tier"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Reviewer design and loop"] ~~~ o2["Sol-loop history"] ~~~ o3["The way back"] ~~~ o4["Ticket and PR quality"] ~~~ o5["What others recommend"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Reviewer design and loop](11_Reviewer_Agent_And_Revision_Loop.md) · [Sol-loop history](13_How_The_Sol_Loop_Got_Here.md) · [The way back](12_The_Way_Back_After_The_Merge.md) · [Ticket and PR quality](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [What others recommend](../Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md).

## 2. Words

| Term | Means here | Not to be confused with |
|---|---|---|
| **Second pair of eyes** | A reviewer that did not write the change and does not share the author's context | A second run of the author's own session |
| **Reviewer agent** | A read-only helper that gets a diff and a brief and returns findings | A bot installed on the repository |
| **Automated PR reviewer** | A product that reviews a PR after it is filed (CodeRabbit, Greptile and similar, as named in the lecture) | The reviewer agent. It runs before the PR, under my control |
| **Revision loop** | Review, fix, review again, until a stop rule fires | Open-ended polishing |
| **Independence** | The reviewer's mistakes are not the author's mistakes | A different prompt on the same model and context |

## 3. Where the reviewer sits

Each layer catches a different kind of problem. The reviewer agent is the one layer that runs before anyone else's time is spent.

```mermaid
flowchart LR
    A["Author agent: makes the change"] --> T["Tests and a real run"]
    T --> R["Reviewer agent: fast, cheap, clean context"]
    R -->|"findings"| A
    R -->|"clean, or cap reached"| PR["PR filed"]
    PR --> B["Automated PR reviewers and CI"]
    B --> H["Human: last look"]
    H --> M(["Merge"])
    M --> W["Way back: revert, flag, rollout"]
    style R fill:#d44,stroke:#d44,color:#fff
    style W fill:#2a7,stroke:#2a7,color:#fff
```

| Layer | Strong at | Weak at | Cost of a miss |
|---|---|---|---|
| Tests, CI | Exact, repeatable checks | Anything nobody wrote a test for | Caught late, or in production |
| **Reviewer agent (before the PR)** | Logic slips, missed cases, mismatches between intent and diff, fast and many times | Subtle bugs if the model is weak. Noise if the brief is loose | Cheap: one more loop |
| Automated PR reviewers | Wide context, repo conventions, a standing second opinion on every PR | Run after the PR exists. No guarantee. Comments can be noise | A PR round trip and my team's time |
| Human | Intent, risk, judgment | Volume | Expensive |
| Way back | Limiting the damage of what got through | Prevention | Small, if built ([note 12](12_The_Way_Back_After_The_Merge.md#2-the-other-side-of-the-button-the-way-back)) |

**Why run a reviewer agent when a PR bot exists:**
- **Order.** The agent runs before the PR. Findings are fixed before the team sees the change, which is the point of the sol-loop: "wasted my other code review agents and my team's time" if skipped.
- **Control.** I write its brief and its stop rule. A bot has its own settings and its own rate limits.
- **Different eyes.** Two different checkers disagree in useful ways, see section 4.
- **No guarantee from any single layer.** The lecturer's own history shows it: agreement between his agents did not stop the bots from finding more.

## 4. What the evidence says about a second reviewer

The idea is plausible. The size of the gain is not settled.

| Question | What I found |
|---|---|
| Do reviewers favor their own output? | Yes, to a degree. The paper [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) links the bias to how well a model recognizes its own text. A later paper, [Are LLM Evaluators Really Narcissists?](https://arxiv.org/pdf/2601.22548), argues that evaluator uncertainty inflates the measured bias |
| Does a second model find different defects? | Partly. One small preprint on a single team's reviews found [56.5% of confirmed defects were found by exactly one model](https://zenodo.org/records/20519585), and calls it directional |
| Does it improve the result? | Mixed. One paper finds cross-model reviewers differ partly (41.2% overlap in errors) but [not significantly better in F1 than same-model review](https://www.opentrain.ai/papers/when-does-a-second-model-help-cross-model-review-in-llm-verification--arxiv-2610.01471/). Another found that [unioning two models' findings hurt F1](https://arxiv.org/pdf/2606.15689) because the models mostly find the same bugs |

**What I take from it:**
- **Independence is the useful property**, more than raw model strength. A reviewer that sees only the diff and the intent cannot copy the author's wrong assumption.
- **Do not treat a second model as a guarantee.** The gain is real in some studies and absent in others.
- **Use the reviewer to narrow my attention, not to approve.** It points at lines worth a human look.

## 5. Fast and cheap: where it fits and where it does not

A cheap model makes the extra pass affordable, so I can run it on every change instead of only the risky ones. Prices change often, so I record cost per task instead of copying a price table ([Lecture 4: 17](../Lecture_4_Harness/17_Cost_Per_Task.md)).

| Tier | Job | Escalate when |
|---|---|---|
| Fast and cheap | Every change: the checklist pass, broad and shallow | A finding is high severity, or the diff touches a risky area (auth, data, money, migrations) |
| Strong, other family | High severity findings and risky areas: verify the finding, look for what the cheap pass missed | Still unresolved after round three |
| Human | Anything the strong model cannot settle, and every change that has no way back | |

This is the same shape as the lecturer's nightly triage: cheap models filter, strong models confirm ([04](04_Executable_Markdown_Skills_As_Programs.md), [Lecture 4: 08](../Lecture_4_Harness/08_Settings_Model_Routing_Cost.md)).

**Where a cheap reviewer fails:**
- It misses subtle logic and cross-file effects, so a clean result from it proves little.
- It over-reports when the brief is loose. The finding cap and evidence rule limit this.
- If it is the same family as the author, it can share the author's blind spots. Prefer a different family when the area is risky.

## My take

I would add the reviewer agent as a building block, not as a gate. Its output is a short list with evidence, plus a line saying what it did not check. That list goes into the PR text, next to the way back for the change ([note 12](12_The_Way_Back_After_The_Merge.md#2-the-other-side-of-the-button-the-way-back)). The human reading the PR then sees: what changed, what was tested, what a second reviewer found, what it did not look at, and how to undo it.

Two honest limits. The evidence for gains from a second model is mixed, so I should measure it on my own work before I rely on it: take a set of past PRs with known problems, run the reviewer, and count what it finds and what it invents. And a reviewer agent does not replace the bots: they see the repository at a different time and from a different angle, and running both costs little.

## Cautions

- The diff and the intent go to a model. For Aras code, check the [AI Solutions Catalog](http://aitools.aras.com/) before using any model or bot, and do not send Restricted Data.
- A reviewer can create false confidence: "the second model found nothing" is not "there is nothing". Keep the "did not check" line and the human gate.
- Findings from AI review need a human decision before use.
- Claims about CodeRabbit are limited to what its documentation summary says. I found no vendor statement on false positives.

## Summary

Put a read-only reviewer agent between the tests and the PR, on a fast and cheap model, and escalate risky or high-severity findings. It does not replace PR bots, tests, a human, or a way back. The design is in [11](11_Reviewer_Agent_And_Revision_Loop.md), the way back in [12](12_The_Way_Back_After_The_Merge.md).

## Open questions

- Which set of my past PRs, with known problems, can serve as a test for the reviewer?
- Which areas of my code count as risky and always go to the strong reviewer?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A PR bot does not guarantee that no problems remain | **Agrees (my reasoning, supported by the lecture)** | The lecturer's agents agreed, and the bots still found more. I found no vendor statement either way | 2026-11-09 |
| 2 | CodeRabbit reviews with several models and repository context, on every new PR by default | **Agrees (search summary)** | [CodeRabbit FAQ](https://docs.coderabbit.ai/faq/) and [pull request review](https://docs.coderabbit.ai/overview/pull-request-review.md). Pages not read in full | 2026-11-09 |
| 3 | Models favor their own output when judging | **Agrees, with a limit** | [Panickssery et al.](https://arxiv.org/abs/2404.13076). A later paper, [arXiv 2601.22548](https://arxiv.org/pdf/2601.22548), says evaluator uncertainty accounts for much of the measured effect. Search summaries | 2026-11-09 |
| 4 | A second model finds different defects | **Agrees, weakly** | [Single-team preprint](https://zenodo.org/records/20519585), not peer reviewed | 2026-11-09 |
| 5 | A second model improves review quality | **Differs: mixed** | [arXiv 2610.01471](https://www.opentrain.ai/papers/when-does-a-second-model-help-cross-model-review-in-llm-verification--arxiv-2610.01471/) found no significant F1 gain, and [arXiv 2606.15689](https://arxiv.org/pdf/2606.15689) found that unioning two models hurt F1. Search summaries, papers not read | 2026-11-09 |
| 6 | A cheap, fast model is good enough as a first-pass reviewer | **Unverified** | My design assumption. Test on my own PRs before relying on it | 2026-11-09 |
| 7 | Multi-model review catches 3 to 5 times more bugs | **Unverified** | Blog claims only. Not used in this note | 2026-11-09 |

## Sources

- S01E05 transcript (the sol-loop, the PR bots, the merge button)
- [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076), [Are LLM Evaluators Really Narcissists?](https://arxiv.org/pdf/2601.22548)
- [Cross-model review in LLM verification](https://www.opentrain.ai/papers/when-does-a-second-model-help-cross-model-review-in-llm-verification--arxiv-2610.01471/), [A comparative evaluation of LLMs for automated code review](https://arxiv.org/pdf/2606.15689), [single-team defect preprint](https://zenodo.org/records/20519585)
- [DORA metrics history](https://dora.dev/guides/dora-metrics/history/) and [DORA 2025 report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/)
- [CodeRabbit documentation](https://docs.coderabbit.ai/faq/)
- Section 5 and "My take" are my own reasoning
