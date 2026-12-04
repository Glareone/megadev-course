# 03. Judgement sits at both ends of a fan-out: code filters before it, each subagent judges one item in isolation, and the parent compares the results

> In the shoe demo the fan-out is not data collection. Each subagent is a pointwise judge of one offer, and the retail agent is the comparative judge over all of them. The risks sit in the seams: isolated scores that cannot be compared, the order in which the parent reads results, a failed branch, and cost that grows with the number of items.

Related: [01 Five reasons a task earns a subagent](01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [02 Worker and judge are two roles](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [04 JSON-RPC envelope vs A2A contract](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) · [Lecture 5: 02 Second pair of eyes](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [W2L2 22 Long-horizon runs, concurrency, durability](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [06 Leader, coordinator, worker](06_Leader_Coordinator_Worker.md) · [07 Team of agents](07_Team_Of_Agents.md) · [08 Swarm](08_Swarm.md) · [09 Open-ended problems need a checkable answer](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [22 HITL as a DAG](22_HITL_As_DAG_Directed_Acyclic_Graph.md)

Source: S02E04 transcript (the supplier offers, the per-product assessment, the recommendation) and the written lesson. Vendor posts, docs, MDN and paper abstracts read on 2026-12-01, listed in [Sources](#sources).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Fan-out | Code starts one subagent per item, in parallel | Map step, `Send` in LangGraph | The model deciding to spawn |
| Fan-in | Code collects the results and hands them to the parent | Reduce step, gather | Merging into one message |
| Pointwise judgement | One item judged alone against the requirement | Single-answer grading | A ranking |
| Comparative judgement | Items judged against each other | Pairwise comparison | The same score applied twice |
| Position bias | The verdict depends on where an item sits in the prompt | Order effect | A preference for quality |
| Reducer | A rule that merges parallel writes to one state key | LangGraph `Annotated` reducer | The reduce step of the pattern |
| Sectioning, voting | Different subtasks in parallel, or the same task several times | Anthropic's two parallelization forms | Each other |

## 1. The problem

The supplier agent returns offers. My first thought was that the fan-out only collects data and judgement matters less. **Where does judgement sit in a fan-out, and what goes wrong at its seams?**

## 2. The isolated case

```mermaid
flowchart TB
    S["Supplier agent returns offers"] --> F["Code filter: size, price, arrival date"]
    F --> M1["Subagent 1: assess product 1"]
    F --> M2["Subagent 2: assess product 2"]
    F --> M3["Subagent N: assess product N"]
    M1 --> G["Code gathers results, keeps product ID with each"]
    M2 --> G
    M3 --> G
    G --> R["Retail agent compares and recommends"]
    R --> H["Customer reviews terms and confirms"]
    style M1 fill:#d44,stroke:#d44,color:#fff
    style M2 fill:#d44,stroke:#d44,color:#fff
    style M3 fill:#d44,stroke:#d44,color:#fff
    style R fill:#d44,stroke:#d44,color:#fff
    style F fill:#888,stroke:#888,color:#fff
    style G fill:#888,stroke:#888,color:#fff
```

| Step | Who | Judgement | Why |
|---|---|---|---|
| Filter | Code | None | "Is the size right? Is the price within the customer's budget?" are things "that we can compare directly" |
| Assess one product | Subagent, one per item | Pointwise, fuzzy | "Flexible sole" does not say "cushioning". It gets one product and the preferences, nothing else |
| Gather | Code | None | The product ID stays with each result, "so that we know which assessment belongs to which product" |
| Recommend | Retail agent | Comparative | It sees all assessments and explains trade-offs |

The lecture's claim, as I read it: the subagents are independent, so they run in parallel, and the model does not decide when to fan out, because "our code starts the subagents in parallel". My view: the red boxes are judgement, the grey boxes are plumbing.

## 3. Benefits

| Benefit | Evidence |
|---|---|
| Speed | Anthropic cut research time "by up to 90% for complex queries" with 3 to 5 parallel subagents and parallel tool calls (2025-06-13). The demo's gain is the customer's shorter wait |
| Focus | "Each consideration is handled by a separate LLM call, allowing focused attention" (Anthropic, 2024-12-19, sectioning) |
| Clean context per item | Each assessor sees one product, so it is not swayed by the other offers or the delivery story |
| Read-only work | Cognition says multi-agent works best "when writes stay single-threaded". Assessing writes nothing, so the fan-out is the safe shape (2026-04-22) |
| A shape the parent can use | Structured output with fixed fields lets the retail agent compare options |

## 4. Risks and what I do

| # | Risk | What the sources say | What I do |
|---|---|---|---|
| 1 | Isolated scores do not compare | Single-answer grading "may become unstable, as absolute scores are likely to fluctuate more than relative pairwise results" (MT-Bench) | A fixed schema: an enumerated verdict, an `unknowns` list, cited evidence, the item ID. No free 1 to 10 score |
| 2 | The parent reads results in a biased order | "Most LLM judges favor the first position". GPT-4 kept its verdict in 65.0% of order swaps (MT-Bench). Order alone changed rankings: Vicuna-13B beat ChatGPT on 66 of 80 queries (Wang et al., abstract) | I shuffle the order of the results, or run the comparison twice in swapped order and keep what both agree on. This is my inference to the reduce step, not tested on agents |
| 3 | Long result lists | Models use the middle of a long context worst (Lost in the Middle, abstract). The effect is shown for documents | I cap the list and send the top candidates only |
| 4 | Splitting loses links between items | A map-reduce over a long text can lose "inter-chunk dependency and inter-chunk conflict". The paper adds a structured protocol and a confidence calibration (LLM×MapReduce, abstract) | The schema carries the facts a comparison needs. A `confidence` field is a second one to test |
| 5 | One branch fails | `Promise.all` "will reject immediately upon any of the input promises rejecting" and does not cancel the rest. `Promise.allSettled` waits and returns each status (MDN). In LangGraph a failed node retries only when a `retry_policy` is set on it or through `set_node_defaults()`. The policy default is 3 attempts counting the first, and the default `retry_on` skips errors such as `ValueError`, `TypeError` and `RuntimeError`. A retried node may repeat its effects. Its pages I read do not say what happens to the sibling branches' updates when one fails | I collect with `allSettled`-like logic, retry the failed item alone, and tell the parent "N of M assessed". The transcript does not show which one the demo uses |
| 6 | Parallel writes to one state key | Two parallel nodes writing one key with no reducer raise `INVALID_CONCURRENT_GRAPH_UPDATE`. A reducer such as `operator.add` merges them (LangGraph docs). A shared dict under one key is still one key | Each result goes under its own item ID, or through a reducer |
| 7 | Vague delegation duplicates work | "Without detailed task descriptions, agents duplicate work, leave gaps" (Anthropic). The fix is an objective, an output format, tools and boundaries | The assessor prompt is fixed code, with the item as the only variable |
| 8 | Cost grows with the item count | Multi-agent systems use about 15 times a chat's tokens. Early versions spawned "50 subagents for simple queries" (Anthropic) | The code filter runs first. I cap the fan-out width |
| 9 | Synchronous wait | The lead "waiting for each set of subagents to complete", so one slow branch blocks all (Anthropic) | A per-item timeout, and the policy in row 5 |
| 10 | The parent trusts a remote result | The transcript: "We don't know what kind of logic that agent is using", so code re-checks before the customer sees it | The final constraint check runs on the recommended offer too |

**Worked example, row 1.**
- *Bad:* each subagent returns "fit: 8/10" in free text. Two products both get 8, one from a strict run and one from a loose run. The parent picks the cheaper.
- *Good:* each returns `{"id": "p7", "suitable": "yes|partly|no", "meets": ["formal","black"], "missing": ["cushioning"], "unknown": ["sole material"]}`. The parent compares `missing` and `unknown` across items.

## 5. What the industry says

| Source | Finding | Fit to this case |
|---|---|---|
| Anthropic, building effective agents | Parallelization has two forms: sectioning (independent subtasks) and voting (the same task, several times) | The demo is sectioning |
| Anthropic, research system | Errors compound. Systems resume from where they failed instead of restarting | Row 5 |
| Cognition, 2026-04-22 | "Map-reduce-and-manage": a manager splits, children execute. Managers "default to being overly prescriptive", and agents "assume they share state with their children when they don't" | The parent's prompt must say what the children do not know |
| MT-Bench | Pairwise comparison grows quadratically with the number of items. Single-answer grading scales but is less stable | Why the map is pointwise and the reduce is comparative |
| Pairwise versus pointwise papers | Pairwise protocols are more prone to distraction and amplify biases. Pointwise is more robust (search summary, not read) | Supports pointwise at the map. Verify before presenting |

## My take

- The judgement is not less relevant. It is split: pointwise in the map, comparative in the reduce, none in the filter.
- The map judges are only as good as the schema, because they cannot see each other.
- The strong model belongs where the fuzzy reading is. Here that is the map. If the final trade-off were hard, I would move it to the reduce (note 02).

## Cautions

- Paper results are from abstracts, plus MT-Bench read to section 4.2. The effect sizes come from 2023 judge models.
- I have not tested position bias in an agent's recommendation. Row 2 applies the judge findings by analogy.
- Pairwise versus pointwise rests on a search summary of two papers I did not open.
- LLM×MapReduce splits one document, and Devin's pattern splits work. They share a shape, not a problem.

## Summary

A fan-out judges per item, and the parent compares. Code filters first, a fixed schema makes isolated results comparable, and the parent needs a policy for order, failures and width. Cost and the failed branch are the two risks I would test first.

## Open questions

- Does shuffling the result order change my agent's recommendation on a fixed set of offers?
- How wide can a fan-out go before cost, not accuracy, decides?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Code starts the subagents in parallel, one per product, with the ID kept with each result | Lecture-specific | Transcript demo. Its failure handling is not shown | 2026-12-01 |
| 2 | Sectioning means independent subtasks in parallel, voting the same task several times | Agrees | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19 | 2026-12-01 |
| 3 | Parallel subagents and tool calls cut research time by up to 90%. The lead waits synchronously | Agrees | [Anthropic research system](https://www.anthropic.com/engineering/multi-agent-research-system), 2025-06-13 | 2026-12-01 |
| 4 | Single-answer grading is less stable. GPT-4 kept 65.0% of verdicts when order swapped | Agrees | [MT-Bench](https://arxiv.org/abs/2306.05685), HTML read to section 4.2 | 2026-12-01 |
| 5 | Order of appearance can change a ranking. Vicuna-13B beat ChatGPT on 66 of 80 queries | Agrees | [arXiv 2305.17926](https://arxiv.org/abs/2305.17926), abstract only | 2026-12-01 |
| 6 | Models use information in the middle of a long context worst | Agrees | [arXiv 2307.03172](https://arxiv.org/abs/2307.03172), abstract only | 2026-12-01 |
| 7 | Splitting loses inter-chunk dependency and conflict. A structured protocol and calibration help | Agrees | [arXiv 2410.09342](https://arxiv.org/abs/2410.09342), abstract only | 2026-12-01 |
| 8 | `Promise.all` rejects at the first rejection, `Promise.allSettled` waits for all | Agrees | MDN [Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all), [allSettled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled) | 2026-12-01 |
| 9 | LangGraph fans out with `Send` and merges with reducers. Retries need a `retry_policy` (3 attempts by default), and unreduced parallel writes to one key raise `INVALID_CONCURRENT_GRAPH_UPDATE` | Agrees | [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api), [fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance.md), [the error page](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE). Sibling updates on failure are not stated | 2026-12-02 |
| 10 | Manager-child delegation has prescriptive managers and wrong shared-state assumptions | Agrees | [Cognition](https://cognition.com/blog/multi-agents-working), 2026-04-22 | 2026-12-01 |
| 11 | Pairwise protocols amplify bias, pointwise is more robust | Unverified | arXiv 2504.14716 and 2406.12319, search summary only. Verify before presenting | 2026-12-01 |
| 12 | The retail demo shows the parent's order or failure policy | Unverified | Not shown in the transcript. My rows 2 and 5 are my own policy | 2026-12-01 |

## Sources

Read: the pages linked in the table and the S02E04 files. My own reasoning: the judgement map in section 2, the application of judge-bias findings to the reduce step, the schema example and the policies in section 4.
