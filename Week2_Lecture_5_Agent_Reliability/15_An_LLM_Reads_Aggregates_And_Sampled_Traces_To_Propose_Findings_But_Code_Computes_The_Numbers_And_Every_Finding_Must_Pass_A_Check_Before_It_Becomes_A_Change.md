# 15. An LLM reads aggregates and sampled traces to propose findings, but code computes the numbers and every finding must pass a check before it becomes a change

> My judge scores one answer. A findings run reads many traces and proposes what failed, what it costs and what to try. I keep the model for reading and proposing, and I keep counting, ranking and verifying in code and in my experiments.

Related: [14 Replay as evidence](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [09 Flaky cases](09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [04 Local eval stack](04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) · [03 Jev as a first-stage judge](03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md) · [16 Multi-turn cases](16_Multi_Turn_Cases_Come_From_Generalized_Behaviors_Crossed_With_Environment_States_A_Selected_Grid_Not_A_Cross_Product_And_The_Late_Turn_Starts_From_A_Seeded_State.md) · [17 What an eval is](17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) · [W3L1 02 Connect the agent to the data](../Week3_Lecture_1_Product_Engineering/02_Connect_The_Agent_To_The_Data_And_Let_It_Fetch_What_Each_Step_Needs.md)

Source: S02E05 lesson (the observability dashboard figure and the text on self-reflection), Phoenix docs, LangSmith Insights, Braintrust Loop, Arize Alyx, Langfuse MCP server, Docent, Anthropic's Clio post, Hamel Husain's field guide and evals FAQ. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Finding | A claim about the data with its numbers, the panels or traces behind it, one proposed action and a status | Insight | A verified cause |
| Aggregate | A number computed over many traces: a rate, a median, a p95 (the 95th percentile, the value 95% of cases stay below) | Metric | A single score |
| Facet | One property pulled out of a trace, such as topic, language or failing tool | Attribute | A filter |
| Open coding, axial coding | Writing free notes on traces, then grouping the notes into failure categories | Error analysis | A judge score |
| Judge | An LLM that scores one output against a rubric | LLM-as-judge | A findings run |
| Span, annotation | One step in a trace, and a score or label attached to it (user feedback, eval result) | Observation, score | A trace |
| Confound | A third factor behind two things that move together | Hidden cause | A cause |
| Egress | Data leaving my network, here to the model that reads my traces | Outbound traffic | Ingress |

## 1. The problem

I use Arize Phoenix and run a judge per case. I never ask a model to read the production data and say what failed, why and what to change. **How do I use an LLM over my traces without trusting its arithmetic or its stories?**

## 2. What the lecture's figure shows

A 14-day production dashboard: a filter bar, six stat tiles and six panels. Each panel states one finding and names its source fields. A side column lists findings the model generated from this data. Each cites panels by number, gives one action and a status. All values are examples.

| Panel | Example finding | Source fields named |
|---|---|---|
| 1 Tokens per turn | Input tokens up 38% since version v2.3.1 | usage details, version |
| 2 Tool reliability | `files.read` 7.0% errors, the agent retries and the user never sees it | tool spans, level, name |
| 3 Steps per turn | 8% of turns exceed 12 steps, most include a `files.read` retry | observation count per trace |
| 4 Model fit | A small model matches 94% of plan decisions in an offline eval, est. 28% cheaper | generation model, eval scores |
| 5 Cost vs price | Free plan is 22% of model spend | cost details, plan metadata |
| 6 Feedback vs retrieval | Empty retrieval: 19% negative feedback, with results: 3% | retriever output, user feedback score |

Statuses in the figure: handed off to an agent with an experiment running, proposed, and eval created. Panels 2 and 3 merge into one finding with one fix. The lecture says to hand findings to cloud agents that run experiments, and not to send data I do not want a model to see.

- **Important:** every finding cites its panels, carries one action and a status, and each panel names its source fields.
- **Not important:** the numbers, the tool names and the chart styling. They are examples.

## 3. The pipeline I use

```mermaid
flowchart LR
    X["Export spans and annotations from Phoenix"] --> A["Code computes the aggregates and slices"]
    A --> P["Abstract or drop private fields"]
    P --> M["Model reads the table plus sampled traces per slice"]
    M --> F["Findings: claim, numbers, evidence ids, what would disprove it"]
    F --> V{"Check"}
    V -- "Replay or experiment confirms the cause" --> OK["Proposal with a status"]
    V -- "Does not hold" --> D["Dropped"]
    style A fill:#2a7,stroke:#2a7,color:#fff
    style V fill:#d44,stroke:#d44,color:#fff
```

| Step | Rule |
|---|---|
| Export | The Phoenix client returns spans as a pandas DataFrame, with annotations in a second call. The `px` command-line tool filters by span kind, status, time window and attribute, and can include annotations |
| Compute | Rates, medians, p95 and per-slice counts come from pandas or SQL. The model never does the arithmetic |
| Abstract | Drop user text, names and keys from what leaves my network. The model sees ids, counts, tool names, error classes and short abstracted excerpts |
| Read | One call per slice with its table plus a sample of failing and passing traces. Ask for at most five findings |
| Output shape | Each finding carries the claim, the numbers copied from my table, the trace ids, a confidence note and "what would disprove this" |
| Check | Every cause claim is tested before any change (section 5) |

## 4. What the industry does

| Product | What it does over traces | Reliability of my source |
|---|---|---|
| LangSmith Insights | Sorts traces into categories and subcategories, with error rate, P50 and P99 latency, tokens, cost and feedback per category. One category per trace. It does not read trace metadata. Plus and Enterprise plans | Documentation |
| Braintrust Loop | Queries logs, experiments and datasets with SQL, finds and records patterns, builds scorers and datasets, and asks approval before changing saved objects. The page says it starts using credits on 2026-12-07 | Documentation |
| Arize Alyx | An agent for investigating traces, with an example "find traces where the search tool failed, then group the error messages". Changes are proposed and reviewed unless auto-accept is on | Documentation |
| Arize Signal | Groups recurring failures into ranked issues with trace evidence and a proposed fix | Landing page only, verify before presenting |
| Langfuse | An MCP server gives a coding agent read and write access to traces, scores and datasets. I found no built-in clustering on the pages I read | Documentation |
| Docent (Transluce) | Rubric-based search over agent transcripts, then aggregation and filtering | Marketing page |
| Clio (Anthropic) | Extracts facets, clusters, describes clusters and builds a hierarchy, with anonymisation layers. It reports r = 0.71 agreement with Trust and Safety classifiers and says it is not used for automated enforcement | Blog and abstract, paper body not read |
| Phoenix | Export through the client and `px`. I found no built-in LLM analysis feature in the pages I read | Verify before presenting |

Common shape: cluster or query, cite the traces, propose, ask a human. None of the pages I read claim the findings are proven causes.

## 5. Where I do not trust the model

- **Arithmetic and ranking.** Code computes them. I found no vendor page that states this rule, so it is my rule.
- **Causes.** "Fails on paths with dates" and "empty retrieval drives negative feedback" are patterns. A confound is possible, for example empty retrieval may only mark hard questions. The check is a replay with one edit and a placebo ([14](14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md)) or an A/B test. A holdout window only shows that the pattern repeats, because a confound repeats too.
- **Small counts.** 31 sessions is a thin base. I ask for the interval and the count with every rate, as in [07](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md).
- **Many slices.** The more slices I cut, the likelier one looks odd by chance. A finding must repeat in the next 14-day window before I act on it.
- **Estimated savings.** "94% matched, est. 28% cheaper" comes from an offline eval on one decision type. The A/B on part of the traffic is the proof.
- **Bias from early suggestions.** Hamel Husain says to annotate at least 30 traces myself before reading an agent's suggestions, and that an LLM can help build the failure taxonomy afterward. I do the first pass by hand once, then let the model propose.

## 6. How I start

| Step | What I do |
|---|---|
| 1 | Annotate 30 failing traces by hand and write the categories |
| 2 | Export 14 days from Phoenix, compute my six panels in code |
| 3 | Run the findings call on the table and sampled traces, through my Azure judge deployment with private fields dropped |
| 4 | Compare its categories with mine. Keep the findings I can confirm in the traces |
| 5 | Check that the pattern repeats in a holdout window, test the cause by replay or a controlled experiment, then write a status: proposed, testing, adopted, dropped |
| 6 | Turn each confirmed failure into a regression case |

## Summary

- A findings run is a reading and proposing job over aggregates and sampled traces. It is not a judge and not a source of numbers.
- Products from LangSmith, Braintrust, Arize and Anthropic's research share one shape: cluster or query, cite, propose, approve.
- I keep my numbers in code and treat every finding as a hypothesis. A holdout shows it repeats; a replay or an A/B test confirms the cause.

## Open questions

- Which of my six panels does Phoenix give me directly: token counts, cost, model name, user feedback as an annotation?
- Which fields may leave my network for the Azure deployment under my data rules?
- Does Phoenix have a built-in LLM trace analysis feature that I missed?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The figure's findings, statuses and "hand findings to cloud agents". Values are examples | **Lecture-specific**, shown as examples | S02E05 lesson | 2026-12-07 |
| 2 | Phoenix exports spans and annotations as DataFrames, and `px` filters by span kind, status, time and attribute | **Agrees** | [Phoenix docs](https://arize.com/docs/phoenix/tracing/how-to-tracing/importing-and-exporting-traces/extract-data-from-spans) | 2026-12-07 |
| 3 | LangSmith Insights behaviour, limits and plans | **Agrees** | [Insights](https://docs.langchain.com/langsmith/insights) | 2026-12-07 |
| 4 | Braintrust Loop queries logs with SQL, asks approval before changes, and starts consuming credits on 2026-12-07 | **Agrees** | [Loop](https://docs.braintrust.dev/loop.md) | 2026-12-07 |
| 5 | Alyx investigates traces and proposes reviewed changes. Signal groups failures | Alyx **agrees**. Signal **unverified**, landing page | [Alyx](https://arize.com/docs/ax/alyx.md), [Arize docs landing page](https://arize.com/docs) | 2026-12-07 |
| 6 | Langfuse MCP server reads and writes traces. No built-in clustering found | **Agrees** for the server. The absence is **unverified**: the Halo page was not read | [Langfuse MCP](https://langfuse.com/docs/api-and-data-platform/features/mcp-server) | 2026-12-07 |
| 7 | Docent searches transcripts by rubric | **Unverified**, marketing page | [Docent](https://transluce.org/docent) | 2026-12-07 |
| 8 | Clio: facets, clusters, hierarchy, privacy layers, r = 0.71, no automated enforcement | **Agrees** for the blog and abstract. Paper body **unverified** | [Clio](https://www.anthropic.com/research/clio), [arXiv 2412.13678](https://arxiv.org/abs/2412.13678) | 2026-12-07 |
| 9 | Annotate 30 traces first, then an LLM can help with the taxonomy. Counts done outside the model | Taxonomy and 30 traces **agree**. The bias warning is from a summary, **unverified** | [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/), [Field guide](https://hamel.dev/blog/posts/field-guide/) | 2026-12-07 |
| 10 | The model must not do arithmetic or rank | **Unverified**: no primary source found. My rule | none | 2026-12-07 |
| 11 | The pipeline, the checks and the start plan | **Unverified**: my design | none | 2026-12-07 |

## Sources

- The pages in the table. My own reasoning: the pipeline, section 5 and the start plan.
