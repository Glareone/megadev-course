# 21. I set control per step: votes pick an answer, a quorum shows agreement, approval grants release, and the agent's plan may change only inside rights it cannot change

> Each step gets its own lane, human, agent or background, by what a mistake costs; the agent starts with a rough plan, moves, re-reads the situation and replans, while permissions, approvals and stop limits stay in code outside that plan.

Related: [18 Code owns the only way in](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [09 Open problems need a check](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [20 Loop counter and outside check](20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) · [01 When a task earns a subagent](01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [W2L1 14 Tool approval, durable waits](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [W2L2 07 Workflows on the fly and todo lists](../Week2_Lecture_2_Building_an_Agent/07_Workflows_On_The_Fly_And_Todo_Lists.md) · [W2L2 26 Million steps without error](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) · [22 HITL as a DAG](22_HITL_As_DAG_Directed_Acyclic_Graph.md)

Source: S02E04 lesson, the video publishing example and its figure, checked against papers, vendor posts and product docs on 2026-12-04.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Lane | Who performs a step: human, agent or background job | Swimlane | An agent |
| Autonomy level | How much the user must take part | Operator to observer | Model capability |
| Vote | Pick one answer from several samples | Ensemble, self-consistency | Permission |
| Quorum | Accept when enough independent voters agree | Majority rule | Proof that it is right |
| Approval | A named person's yes to a specific action | Dual authorization when two are needed | A vote among agents |
| Verifier | A test or rule that checks the result | Outside check | A judge's opinion |
| Replanning | Revising the remaining steps after seeing results | Plan, act, observe | Restarting |
| Gate | Code that holds the credential and allows the action | Policy enforcement point | A prompt rule |

## 1. The problem

A real job mixes steps an agent can do alone, steps a person must decide and steps that run unattended. **Who controls what, and how does control hold when the agent's plan keeps changing?**

## 2. What the figure says

![Swimlanes for human, agent and background across produce, package, release and learn. The agent edits, writes captions and a title and makes thumbnails; a human accepts; release waits at a gate; stats run in the background, feed back to the agent and call the human when needed; code blocks the agent from the comment step.](img/supervision-lanes-human-agent-background.png)

The lecturer: some steps depend on each other, dependencies may come from business decisions "including the need to physically block an agent from certain actions", and some actions run in the background "without direct supervision".

- **Important:** the bar before release waits for thumbnails and acceptance; the lock in code; the red feedback arrow.
- **Not important:** the video business and the product names.
- **Not drawn:** a reject path, what exactly is approved, and a threshold for "when needed".

## 3. Who controls what

[Feng and others](https://arxiv.org/html/2506.12469) name five levels by the user's role (operator, collaborator, consultant, approver, observer) and treat autonomy as a design choice. Setting it per step is my reading.

| Question about a step | If yes | Example |
|---|---|---|
| Can a fixed rule do it? | Plain code | Collect stats |
| Is a mistake private and cheap to undo? | Agent alone | Draft captions |
| Is it public, costly or hard to undo? | Human approves, gate enforces | Release |
| Does it speak as a person? | That person writes or approves it | Comment |
| Does it need no other step's output? | Run in parallel | Thumbnails |

**The lock must sit where the credential is.** YouTube's [`thumbnails.set`](https://developers.google.com/youtube/v3/docs/thumbnails/set) accepts the upload scope, and [privacy is a request field](https://developers.google.com/youtube/v3/docs/videos/insert) that defaults to public. I found no scope for upload without publishing, so a service of mine holds the token and publishes only the approved files, identified by their hashes.

## 4. Voting, quorum, approval, verifier

| Mechanism | Answers | Strength | Fails when |
|---|---|---|---|
| Vote | Which sample do I take? | Removes random slips, see [W2L2 26](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) | All samples share the error |
| Quorum | Do enough independent voters agree? | A signal to look closer, see [09](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) | Voters are copies of one model |
| Verifier | Is it right? | Tests the result itself | The check is weak or editable |
| Approval | May it happen? | An accountable person | Approval is not bound to the exact action |

A quorum of people is an old control: [NIST AC-3(2)](https://raw.githubusercontent.com/usnistgov/oscal-content/main/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog-min.json) requires two authorized individuals for chosen actions. [GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) can require a number of approvals, drop them when the diff changes and require approval from someone other than the last pusher; admins are exempt unless bypass is switched off. **My rule: agents that agree never add up to a permission.**

## 5. A plan that is rough at the start

The agent does not need a detailed plan up front. It acts, reads what really happened and revises.

| Source | What it shows |
|---|---|
| [ReAct](https://arxiv.org/abs/2210.03629) | Reasoning helps "induce, track, and update action plans" between actions |
| [ADaPT](https://arxiv.org/html/2311.05772) | Split a task further only when the executor fails it: ALFWorld 71.6% against 43.3% for ReAct (older models, partly read) |
| [Anthropic, agents](https://www.anthropic.com/engineering/building-effective-agents) | "Ground truth" from the environment at each step, human checkpoints, stop conditions |
| [Anthropic, research system](https://www.anthropic.com/engineering/multi-agent-research-system) | The lead saves its plan to memory, then decides whether to research more or refine |

```mermaid
flowchart TB
    G["Goal and done test"] --> P["Rough plan: next steps only"]
    P --> Q{"Gate in code:<br/>is this move allowed?"}
    Q -->|"needs approval"| H["Human approves or rejects"]
    Q -->|"allowed"| M["Make the move"]
    H -->|"yes"| M
    H -->|"no, with reason"| P
    M --> O["Observe the real result"]
    O --> R{"Done, stuck<br/>or plan wrong?"}
    R -->|"plan wrong"| P
    R -->|"stuck or limit"| S["Stop and report"]
    R -->|"done"| V["Verify"]
    style Q fill:#d44,stroke:#d44,color:#fff
    style V fill:#2a7,stroke:#2a7,color:#fff
```

| May change on replanning | Stays fixed for the run |
|---|---|
| Order, number and content of steps | Goal and done test |
| Choice of tool among granted ones | Granted tools and rights |
| Splitting a failed step | Approval rules, budget and stop limits |

A changed plan can invalidate an earlier yes: if the approved action differs, I ask again. How a model-written plan fits a durable workflow is in [W2L2 07](../Week2_Lecture_2_Building_an_Agent/07_Workflows_On_The_Fly_And_Todo_Lists.md).

## My take

- **Separate concerns by lane, not by agent.** This flow needs no A2A: one workflow, an approval step and a scheduled job carry it. A2A fits when a lane has another owner.
- **Outside text is data.** Stats and comments that feed back into the agent can carry injected instructions.
- **Infrastructure analogy:** a deployment pipeline. Stages adapt to test results, and the production gate does not move because a stage asks.

## Cautions

- Frequent replanning costs tokens and can wander; the done test and limits hold it.
- Many approvals turn into automatic clicking. I keep them for the steps in the third and fourth rows of section 3.

## Summary

Place each step by its cost of error. Votes and quorum improve a choice; a verifier checks it; approval and code grant the action. Plans change, rights do not.

```mermaid
flowchart LR
    S["Each step"] --> L{"Cost of a mistake?"}
    L -->|"fixed rule"| C["Code"]
    L -->|"cheap, private"| A["Agent replans freely inside its rights"]
    L -->|"public, hard to undo"| H["Human approves, gate enforces"]
    V["Vote or quorum"] -.->|"better choice, no permission"| A
    style H fill:#d44,stroke:#d44,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my steps need two people rather than one?
- What counts as a changed action that voids an approval?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Video editing can run through a DaVinci MCP and an agent | Agrees, through a [community server](https://github.com/samuelgursky/davinci-resolve-mcp) with version and edition limits | README, partly from a summary | 2026-12-04 |
| 2 | Titles can be iterated by an agent and accepted by a human; stats can run unattended | Lecture-specific | S02E04 lesson; YouTube's [Test & compare](https://support.google.com/youtube/answer/13861714) tests up to 3 options in Studio | 2026-12-04 |
| 3 | Thumbnails can come from Replicate or a custom tool | Unverified | Replicate's docs were seen only in a search summary. Verify before presenting | 2026-12-04 |
| 4 | Some actions must be physically blocked for the agent | Agrees | [OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) item 7, see [18](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) | 2026-12-04 |
| 5 | YouTube `thumbnails.set` accepts the upload scope, and upload privacy is a request field that defaults to public | Agrees; that no scope allows upload without publishing is from the pages read only, verify before presenting | [thumbnails.set](https://developers.google.com/youtube/v3/docs/thumbnails/set), [videos.insert](https://developers.google.com/youtube/v3/docs/videos/insert) | 2026-12-04 |
| 6 | NIST AC-3(2) requires the approval of two authorized individuals for chosen actions | Agrees | [NIST OSCAL catalog](https://raw.githubusercontent.com/usnistgov/oscal-content/main/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog-min.json), `ac-3.2`, version 5.2.0 | 2026-12-04 |
| 7 | GitHub can require approvals, dismiss stale ones and require approval from someone other than the last pusher; admins are exempt by default | Agrees | [Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | 2026-12-04 |
| 8 | Reasoning between actions helps update plans | Agrees, abstract only | [ReAct](https://arxiv.org/abs/2210.03629) | 2026-12-04 |
| 9 | Splitting a task only on failure scored 71.6% against 43.3% for ReAct on ALFWorld | Agrees, older models, partly read | [ADaPT](https://arxiv.org/html/2311.05772) | 2026-12-04 |
| 10 | Agents need ground truth at each step, checkpoints and stop conditions; a lead agent saves its plan and refines it | Agrees | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [research system](https://www.anthropic.com/engineering/multi-agent-research-system) | 2026-12-04 |
| 11 | Five autonomy levels are named by the user's role, and the level is a design choice separate from capability | Agrees, partly read; setting it per step is my reading | [Feng and others](https://arxiv.org/html/2506.12469) | 2026-12-04 |

## Sources

Read: the linked pages; ReAct abstract only, ADaPT partly, NIST AC-3(2) from the NIST OSCAL catalog, partly read. The S02E04 text and figure. My own reasoning: the placement table, the mechanism comparison, the replanning loop, the fixed and changing table, the take and the cautions.
