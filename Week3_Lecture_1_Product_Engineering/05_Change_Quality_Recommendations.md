# 5. Change quality: what others recommend

> Across the sources I read, the recurring advice is to keep changes small, fix quality while the code is written, make review comments short and actionable, and not to count agent review as human oversight.

Related: [04 PR quality starts in the ticket](04_PR_Quality_Starts_In_The_Ticket.md) · [03 Risks of delegating](03_Risks_Of_Delegating_Work_to_Agent.md) · [Lecture 5: 02 Before the merge](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [06 A ticket is done when the user can do it](06_Done_Means_The_User_Can.md) · [Reminder: get back to this](../notes_for_later_use/2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md)

Source: the pages in Sources, read through a fetch agent. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| PR | Pull request: a change offered for merge | CL (Google) | A commit |
| Code health | How easy the code base stays to understand and change | Maintainability | Test pass rate |
| Churn | Code rewritten or removed soon after it was written | Rework | Refactoring on purpose |
| Resolved comment | A review comment the author acted on or closed | Adoption | A correct comment |
| DORA | Google Cloud's research programme on software delivery | "State of DevOps" reports | A product |
| Preprint | A paper not yet peer reviewed | arXiv paper | A published study |
| Telemetry report | Figures measured from tool data, here by a vendor | Engineering analytics | A controlled experiment |

## 1. The problem

Agents produce changes faster than I can read them. I want to know what others measured and what they recommend, and how strong each piece of evidence is.

## 2. Where quality is lost and what answers it

```mermaid
flowchart LR
    V["More and bigger<br/>agent changes"] --> P1["Review gets shallow"]
    V --> P2["Duplication and rework"]
    V --> P3["No human looks"]
    V --> P4["Noisy bot comments"]
    P1 --> A1["Small batches"] --> M1["measure: change size"]
    P2 --> A2["Quality while writing"] --> M2["measure: churn, duplicates"]
    P3 --> A3["Human gate for risky changes"] --> M3["measure: escaped defects"]
    P4 --> A4["Short comment, suggested fix"] --> M4["measure: accepted against noise"]
    style V fill:#d44,stroke:#d44,color:#fff
    style A1 fill:#2a7,stroke:#2a7,color:#fff
    style A2 fill:#2a7,stroke:#2a7,color:#fff
    style A3 fill:#2a7,stroke:#2a7,color:#fff
    style A4 fill:#2a7,stroke:#2a7,color:#fff
```

## 3. Recommendations

| Source | Kind | Recommendation or finding |
|---|---|---|
| [Google, standard of review](https://google.github.io/eng-practices/review/reviewer/standard.html) | Company guidance | Approve when a change "definitely improves the overall code health", even if not perfect. Mark minor points `Nit:` |
| [Bacchelli and Bird, 2013](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/) | Study at Microsoft, abstract read | Review is less about defects than expected. Understanding the change is the key part |
| [DORA, small batches](https://dora.dev/capabilities/working-in-small-batches/) | Research programme guidance | Large changes are hard to review, test and integrate safely. Over a week to complete and check is too big |
| [DORA, change approval](https://dora.dev/capabilities/streamlining-change-approval/) | Same, citing 2019 data | Peer review plus automated checks. No evidence that a formal external approval lowers change fail rates |
| [Review effort of agent PRs](https://arxiv.org/abs/2601.00753) | MSR 2026, 33,707 PRs, abstract | Patch size and file types predict review effort. 28.3% of agent PRs merge instantly |
| [Humans reviewing AI PRs](https://arxiv.org/abs/2605.02273) | EASE 2026, abstract | Most AI-generated PRs get no review, and agents dominate the reviews that happen |

## 4. What AI review comments are worth

| Source | Finding |
|---|---|
| [Industrial case, one company](https://arxiv.org/abs/2412.18531) | 73.8% of automated comments were resolved. Average PR closure time rose from 5 h 52 min to 8 h 20 min. Drawbacks included faulty and irrelevant comments |
| [54,791 agent comments, preprint](https://arxiv.org/abs/2607.21997) | A comment with an inline code suggestion is most likely to be resolved. Long comments are acted on less. Incorrect suggestions and intentional design are common reasons to leave one open |

"Resolved" does not mean correct. Both are abstract-level reads.

## 5. Vendor measurements

| Source | What it reports | How I read it |
|---|---|---|
| [Faros, 2026](https://www.faros.ai/research/ai-acceleration-whiplash) | From 22,000 developers: under high AI use, PR size up 51%, bugs per PR up 28%, median review time 5 times higher | Landing page only. The vendor sells analytics |
| [GitClear, 2026](https://www.gitclear.com/the_ai_code_quality_maintainability_gap) | 623 million changes, 2023 to 2026: more duplicated blocks and error masking, less refactoring | Trend data, baselines differ between figures, vendor source |

I use them as warnings to measure my own repository, not as numbers to quote.

## 6. A loop for my own repository

```mermaid
flowchart TD
    A["Set limits: change size,<br/>criteria per ticket"] --> B["Review: comments<br/>with a suggested fix"]
    B --> C["Count: accepted, noise,<br/>escaped defects, time to merge"]
    C --> Q{{"What got worse?"}}
    Q -->|"noise"| N["Tighten reviewer instructions"]
    Q -->|"escaped defects"| E["Add the case to ticket and tests"]
    Q -->|"time to merge"| S["Split changes, drop weak checks"]
    N & E & S --> A
    style C fill:#d44,stroke:#d44,color:#fff
```

## My take

I add three rules to my setup. A change that cannot be reviewed in one sitting is split. Each reviewer comment carries a suggested fix or is dropped. A merge that only agents looked at is labelled that way, and risky areas need me.

I also count time to merge next to accepted comments, because more comments can slow delivery.

## Cautions

- Most findings were read as abstracts or landing pages. Open the full text before presenting a number.
- The studies use other tools, languages and teams than mine.

## Summary

Small changes, quality at writing time, concrete comments, honest labelling of human review, and my own counts.

## Open questions

- What size limit fits my repositories?
- Which changes may merge with agent review only?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Small changes are easier to review and roll back | **Agrees** | [DORA small batches](https://dora.dev/capabilities/working-in-small-batches/), [Google](https://google.github.io/eng-practices/review/developer/small-cls.html) | 2026-12-09 |
| 2 | AI review improves PR quality | **Differs: mixed**: comments get resolved, closure time rose, noise reported | [arXiv 2412.18531](https://arxiv.org/abs/2412.18531) | 2026-12-09 |
| 3 | High AI use goes with more bugs per PR | **Unverified**: vendor telemetry, verify before presenting | [Faros](https://www.faros.ai/research/ai-acceleration-whiplash), landing page | 2026-12-09 |
| 4 | Duplicated code rose from 2023 to 2026 | **Unverified**: vendor trend data, cause not shown, verify before presenting | [GitClear](https://www.gitclear.com/the_ai_code_quality_maintainability_gap) | 2026-12-09 |

## Sources

The links in sections 3 to 5. The diagrams, "My take" and the reading of the vendor data are my own reasoning.
