# 02. The worker and the judge are two roles, so I choose their models separately, and A2A fits when a role needs an agreed contract, most often because someone else owns that role

> A strong judge over cheap workers, a cheap judge over a strong writer and a cheap executor with a strong advisor are three different bets. Each has evidence and each fails in a known way. Picking models per role needs a subagent with a `model` setting, not A2A. A2A fits when a role needs an agreed contract with another team or vendor, and it can also serve discovery and tenancy inside one organization.

Related: [01 Five reasons a task earns a subagent](01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [Lecture 5: 02 Second pair of eyes](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [Lecture 4: 08 Model routing and cost](../Lecture_4_Harness/08_Settings_Model_Routing_Cost.md) · [Lecture 4: 17 Cost per task](../Lecture_4_Harness/17_Cost_Per_Task.md) · [W2L2 11 Model routing in LangGraph](../Week2_Lecture_2_Building_an_Agent/11_Model_Routing_In_LangGraph.md) · [W2L3 16 Human confirmation across channels](../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [07 Team of agents](07_Team_Of_Agents.md) · [09 Open-ended problems need a checkable answer](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [W2L5 01 G-Eval and the metrics around it](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [W2L5 03 Jev as a first-stage judge](../Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md)

Source: S02E04 transcript (the shoe-assessment subagent, the supplier's agent) and written lesson. My idea from the discussion: orchestrator and worker may differ in strength in either direction. Vendor posts, docs and paper abstracts read on 2026-12-01, listed in [Sources](#sources).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Worker | The agent or model that produces the artifact (code, research, an assessment) | Generator, executor | A long-lived worker instance from the lesson |
| Judge | The agent, model or code that decides if the artifact is acceptable | Verifier, evaluator, reviewer | The orchestrator, which may also judge but need not |
| Advisor | A stronger model the executor consults mid-task and that returns guidance only | Anthropic advisor tool | A reviewer of the finished result |
| Self-preference | A judge scores its own family's output higher | Self-enhancement bias | A legitimate preference for better answers |
| Independence | The judge has not seen the worker's reasoning, and its errors overlap less with the worker's, though not by zero | Fresh-context review | Model strength |

## 1. The problem

Gate 3 of note 01 hides a second question: **who judges, and how strong must that model be?** The lecture has no answer. I want to know when a cheap judge is enough, when the judge must be the strong one, and whether this needs A2A.

## 2. Three role splits

```mermaid
flowchart TB
    subgraph A["A: strong judge, cheap workers"]
        direction LR
        A1["Strong orchestrator"] -->|"split, delegate"| A2["Cheap workers x N"]
        A2 -->|"findings"| A1
    end
    subgraph B["B: cheap judge, strong writer"]
        direction LR
        B1["Strong writer"] -->|"diff"| B2["Cheap judge + tests"]
        B2 -->|"findings"| B1
    end
    subgraph C["C: cheap executor, strong advisor"]
        direction LR
        C1["Cheap executor"] -->|"stuck?"| C2["Strong advisor"]
        C2 -->|"advice only"| C1
    end
    style B2 fill:#d44,stroke:#d44,color:#fff
```

| Split | Who decides | Evidence | Fails when |
|---|---|---|---|
| A | The strong orchestrator reads all results | Anthropic: an Opus lead with Sonnet subagents beat single-agent Opus by 90.2% on its research eval | Tasks share context or have many dependencies |
| B | The cheap judge, plus tests | Verification is easier than generation, and a judge that has not seen the author's reasoning does not inherit its assumptions | The strong writer's errors are subtle, so the judge cannot see them |
| C | The cheap executor, which calls the advisor | Haiku with an Opus advisor scored 41.2% on BrowseComp against 19.7% for Haiku alone | The task is single-turn, or every turn needs the strong model |

Your two ideas are A and B. C is a third, and Anthropic ships it.

## 3. A: strong judge over cheap workers

Claude Code documents it: a subagent's `model` can be `haiku`, and the docs suggest it for simple work, such as collecting the files that import a module. The orchestrator keeps the heavy model because it must merge results and decide. Cognition (2026-04-22) notes that most multi-agent setups in the world use read-only subagents like search, which are "more like tool calls". That is the safe case: cheap workers gather, one strong model decides and writes.

## 4. B: cheap judge over a strong writer

This is your SDLC idea. Evidence for it and against it:

| Point | What the source says |
|---|---|
| For | A judge from another family and a clean context has not seen the worker's reasoning, and its errors overlap less with the worker's. They still share some misses: [Lecture 5: 02](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md#4-what-the-evidence-says-about-a-second-reviewer) cites 41.2% error overlap and 56.5% of defects found by one model only, from small studies. Self-preference is real: models rate outputs familiar to them higher (Wataoka 2024). A reviewer who "hasn't seen your reasoning" helps (Claude Code best practices) |
| For | In one study, strong verifiers gave "limited advantage over weak ones" in some cases (arXiv 2509.17995) |
| Against | The same paper says weak generators' errors are easier to detect than strong generators' errors. A strong writer's errors are the hard ones |
| Against | "Stronger models struggle more to recognize when they are wrong" (arXiv 2504.03846), so a strong judge is no cure either |
| Against | A cheap reviewer misses subtle logic and cross-file effects, so a clean result proves little (my [Lecture 5: 02](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md#5-fast-and-cheap-where-it-fits-and-where-it-does-not)) |

**The judge should be the cheapest thing that can see the error.** My ladder: tests, types and linters first (external feedback, which "intrinsic" self-correction lacks, arXiv 2310.01798). Then a cheap model with a narrow checklist. Then a strong model only for risky areas. Then a human. Anthropic names the condition for a separate evaluator: "clear evaluation criteria".

**Worked example.** Opus writes, `gpt-6-luna` reviews.
- *Bad:* luna gets the whole session and "review this". It finds something, because "a reviewer that's asked to find problems will always find something".
- *Good:* luna gets the diff and the intent, a five-line checklist, a cap on findings and a rule to cite a line. Tests run first.

The transcript shows the mirror case: the retail agent runs on a cheaper model, and the subagent that reads product descriptions runs on a stronger one, because the weaker one "didn't perform as well". Code judges what it can compare (size, price, date), the strong subagent judges the fuzzy part. One presenter's test, not a rule.

## 5. C: the advisor

Anthropic's advisor tool (beta, 2026-04-09) inverts the orchestrator pattern. The cheap executor drives and decides when to call. The advisor sees the full transcript, returns about 400 to 700 text tokens and never calls tools. Reported results, Anthropic's own: Sonnet with an Opus advisor gained 2.7 points on SWE-bench Multilingual at 11.9% lower cost per task, and Haiku with an Opus advisor trails Sonnet alone by 29% in score at 85% lower cost. It is a weaker fit for single-turn questions. It is a judge before the work ends.

## 6. Where A2A comes in

Choosing a model per role needs none of A2A. A subagent's `model` field, the advisor tool or a router does it inside one system. A2A adds something when a role needs an agreed contract: tasks, a question back, streams, discovery. Another team or vendor owning the role makes that likely. Inside one organization it also serves discovery and tenancy: the spec has a `tenant` field, role-based authorization and curated registries.

| Need | Use | A2A? |
|---|---|---|
| Cheap workers, strong orchestrator, one codebase | Subagent with `model: haiku` | No |
| Cheap writer, other-family reviewer, one harness | A second session or reviewer subagent | No |
| A worker I do not own (the supplier's sourcing agent) | A2A, then my code and model judge the result | Yes, the contract is the point |
| A judge I do not own (a vendor's audit or compliance agent) | A2A, with its verdict treated as input | Yes (my reasoning) |
| Two agents of mine that need discovery, tasks or tenants | A2A, or plain calls if both sides share my SDK | Optional (my reasoning) |

The A2A project says it "crosses the boundary between agents; MCP stays within one agent", keeps internals opaque and supports long-running work. Its examples are trip planning, a customer-service agent delegating to billing, and an auto shop talking to a parts supplier. The transcript shows the rule that matters here: the supplier's agent returned offers, and my code checked them, because "we don't know what checks it has".

## My take

- Size the judge by what a missed error costs and how visible it is. Visible errors go to code. Subtle ones go to a strong or other-family model.
- A cheap judge is a filter that narrows human attention. It does not approve.
- I would measure it: seed known bugs into past changes, run each judge, and compare catch rate and cost per task.

## Cautions

- Code-specific evidence for a weak judge over a strong writer is thin. A search summary named a single preprint, which I did not read. Treat B as a hypothesis to test.
- The paper results are from abstracts. Several use 2023 to 2025 models.
- The advisor and Anthropic research numbers are Anthropic's own. The advisor tool is in beta.
- No A2A page says when not to use A2A. My table in section 6 is my own reasoning.

## Summary

Worker and judge are separate roles with separate model choices. A strong judge fits breadth work, a cheap judge fits narrow, test-backed checks, and an advisor fits long tasks. Independence matters as much as strength. A2A fits when a role needs an agreed contract, most often when someone else owns it.

## Open questions

- What catch rate does a cheap judge reach on my own past bugs, and at what cost per task?
- Which of my reviews can tests replace before any model looks?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The retail agent runs on a cheaper model, the assessing subagent on a stronger one | Lecture-specific | Transcript, one presenter's test. Verify before presenting | 2026-12-01 |
| 2 | Opus lead with Sonnet subagents beat single-agent Opus by 90.2% | Agrees | [Anthropic research system](https://www.anthropic.com/engineering/multi-agent-research-system), 2025-06-13, internal eval | 2026-12-01 |
| 3 | A subagent can run on `haiku`, advised for simple work | Agrees | [Subagents](https://code.claude.com/docs/en/sub-agents), [best practices](https://code.claude.com/docs/en/best-practices) | 2026-12-01 |
| 4 | Advisor: executor decides, advisor sees the transcript, returns advice only, 400 to 700 tokens | Agrees | [Advisor tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool), first 40K of 110K characters verbatim, rest from a summary | 2026-12-01 |
| 5 | Haiku with Opus advisor 41.2% against 19.7%. Sonnet with Opus advisor +2.7 points, 11.9% lower cost | Agrees | [The advisor strategy](https://claude.com/resources/articles/the-advisor-strategy), 2026-04-09, Anthropic's own evals | 2026-12-01 |
| 6 | Judges favor familiar, own-family output | Agrees | [arXiv 2410.21819](https://arxiv.org/abs/2410.21819), abstract only. [arXiv 2504.03846](https://arxiv.org/abs/2504.03846) says much of it is legitimate | 2026-12-01 |
| 7 | Weak generators' errors are easier to detect. Strong verifiers sometimes add little over weak ones | Agrees | [arXiv 2509.17995](https://arxiv.org/abs/2509.17995), abstract only, ICLR 2026 | 2026-12-01 |
| 8 | Models cannot reliably self-correct reasoning without external feedback | Agrees | [arXiv 2310.01798](https://arxiv.org/abs/2310.01798), abstract only, 2023 models | 2026-12-01 |
| 9 | A fresh-context reviewer helps. A reviewer asked to find problems always finds something | Agrees | [Best practices](https://code.claude.com/docs/en/best-practices), the first quote verbatim, the rest from a summary | 2026-12-01 |
| 10 | Clean context gives a better generator-verifier loop. Cognition's review figures are its own | Agrees | [Cognition](https://cognition.com/blog/multi-agents-working), 2026-04-22 | 2026-12-01 |
| 11 | A separate evaluator works with clear evaluation criteria | Agrees | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19 | 2026-12-01 |
| 12 | A2A crosses the agent boundary, MCP stays within one agent. Production use is broad | Unverified | [A2A and MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/) agrees on the boundary. The [Linux Foundation release](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) names no customers. Verify before presenting | 2026-12-01 |
| 13 | A2A is meant only for agents of different organizations | Differs | [A2A spec](https://a2a-protocol.org/latest/specification/) 13.1 (roles, tenant boundaries), 4.4.6 (`tenant`), and the [discovery page](https://a2a-protocol.org/latest/topics/agent-discovery/) (enterprise registries, private discovery) | 2026-12-02 |
| 13 | A weak judge reliably checks a strong writer's code | Unverified | One preprint from a search summary, not read. Verify before presenting | 2026-12-01 |

## Sources

Read: the pages linked in the table and the S02E04 files. My own reasoning: the three-split framing, the judge ladder, the table in section 6, the seeded-bug measurement and the cautions.
