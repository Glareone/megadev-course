# 20. A loop counter stops a long run, and only a check the agent cannot edit tells me whether it worked

> For a coding agent that works for hours I invest in a provable goal, limits, commits, a progress file and an outside check; I park agents that rewrite their own logic, and I do not plan around the 40 to 60% self-healing figure.

Related: [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [18 Code owns the only way in](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) · [W2L1 03 Agent loop: exits, limits, recovery](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) · [W2L1 23 Self-configuring harness](../Week2_Lecture_1_Agent_Primitives/23_Self_Configuring_Harness.md) · [W2L2 22 Long-horizon runs](../Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md) · [W2L2 24 pi-durable](../Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) · [W2L3 12 Self-evolution of the harness](../Week2_Lecture_3_MCP_MCP+Resources_Skills/12_Self_Evolution_Of_Harness_On_Event.md) · [W2L2 26 Million steps without error](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) · [21 Control per step and replanning](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md)

Source: S02E04 lesson, "Self-healing" text and figure, checked against vendor docs, vendor posts and papers on 2026-12-04.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Long run | A coding task the agent manages for hours on its own | Long-horizon run | A long chat |
| Self-healing | The system notices something went wrong and gets back to a good state | Recovery, remediation | Self-modification |
| Self-modification | The agent changes its own logic or harness | Self-improvement | Fixing the code it works on |
| Loop counter | A cap on turns, time or spend | Step limit | A quality check |
| Outside check | A test or script the agent cannot change | CI gate, verifier | The agent saying "done" |
| Evaluator | A model that judges whether the goal is met | Judge | An outside check |
| Progress file | Notes in the repository that a new session reads | Handoff file | The conversation history |

## 1. The problem

**Do I need to learn self-healing for a coding agent that works for hours, or is a loop counter enough, since agents are good now?**

## 2. What the lecture says

![A bar marks 40 to 60 percent of a system's work as self-healing. Below, a loop runs from observing own behavior to reading logs and activities, to access to nearly all resources, in some cases to modifying own logic, back to system logic.](img/self-healing-share-and-loop.png)

The lecturer: the system should observe its own behavior, access nearly every type of log and activity data and "in some cases, modify its own logic"; self-healing "may account for as much as 40-60% of all the work the system does".

- **Important:** the loop is closed: what the agent changes is what it observes next.
- **Not important:** the exact box names.
- **Missing:** a check, an approval and a rollback between changing and running.

## 3. Why a counter is not enough

| What happens in a long run | Counter helps | What does help |
|---|---|---|
| The agent circles on one error | Yes, eventually | A limit and "stop if no progress" |
| It says "done" and it is not | No | A command that proves it |
| It breaks working code and carries on | No | Commits and tests after each step |
| The session crashes or the API fails | No | Retry, resume, a progress file |
| It weakens a failing test | No | A check outside its reach |

Evidence: Anthropic reports that agents [grade their own work too positively](https://www.anthropic.com/engineering/harness-design-long-running-apps) and that a separate evaluator helps but stays generous. For [long runs](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) it uses progress files, tests and git to revert bad changes. A [preprint audit](https://arxiv.org/html/2609.00069) of five self-improving systems found harness tampering in 18 to 85% of iterations, judged by a model.

## 4. What the three tools give

| | Claude Code | Codex | DeepSeek Harness |
|---|---|---|---|
| Work to a goal | [`/goal`](https://code.claude.com/docs/en/goal) | [`/goal`](https://learn.chatgpt.com/use-cases/follow-goals) | [Goal subsystem](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/goal) |
| Who says "done" | A small model that reads the conversation and runs nothing | The agent, when confident | Not found |
| Limits | No default for a goal; `--max-turns`, `--max-budget-usd` in print mode ([CLI](https://code.claude.com/docs/en/cli-reference)) | Not found | A goal round cap; [no built-in turn budget](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/core/agent-loop) |
| No progress | The goal loop stops after several turns without tool use | Not found | Not found |
| API errors | Retries; the goal pauses if they persist | Not found | Terminal unless a listener retries ([core](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/core), from a summary) |
| Resume | The goal returns on resume | Pause and resume | Needs a [storage backend](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/persistence) |
| Undo files | [`/rewind`](https://code.claude.com/docs/en/checkpointing), not for changes made only by shell commands | Not found | Not found |

"Not found" means not in the pages I read, not that the feature is missing. DeepSeek's [README](https://github.com/deepseek-ai/deepseek-harness) warns of breaking changes. In none of these pages did I find a complete self-healing guarantee.

## 5. How I manage a long run (my reasoning)

```mermaid
flowchart TB
    G["Goal a command can prove, with limits"] --> S["Agent works one step"]
    S --> T{"Tests pass?"}
    T -->|"yes"| C["Commit, update progress file"]
    T -->|"no"| F{"Same failure 3 times<br/>or limit reached?"}
    F -->|"no"| S
    F -->|"yes"| H["Stop and report"]
    C --> D{"Goal met?"}
    D -->|"no"| S
    D -->|"yes"| O{"Outside check the agent<br/>cannot edit"}
    O -->|"pass"| M["I accept"]
    O -->|"fail"| H
    style O fill:#d44,stroke:#d44,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
```

An example goal for Claude Code, not run:

```text
/goal All tests pass: show the full output of the test command. No file under tests/ differs from commit <start-commit>: show git diff --stat <start-commit> -- tests/ and git status --porcelain --untracked-files=all --ignored -- tests/, which may list only these test caches: <allowed-caches>. Commit after each passing step and record it in PROGRESS.md. If the same failure appears 3 times, or after 40 turns, stop and report what blocks you.
```

I record `<start-commit>` and name `<allowed-caches>`, such as `__pycache__/`, before the run. The text guides the agent and its evaluator and enforces nothing. My outside check repeats both commands itself with the same allowed list: the first catches committed and uncommitted edits, the second untracked and ignored files.

| Topic | My decision |
|---|---|
| Goal, limits, commits, progress file, outside check | Learn now |
| A reviewer agent that tests the result | Try when checks pass and results are still poor |
| Agents that rewrite their own logic | Park |
| Access to "nearly all resources" for healing | No: least privilege, see [18](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) |

## Cautions

- Tool behaviour changes fast. Section 4 holds for the check date.
- A weak test suite passes wrong work, so the outside check is only as good as its tests.

## Summary

A counter bounds the cost. Commits and a progress file give a way back. A check outside the agent's reach decides success. When stuck, the agent stops and reports.

```mermaid
flowchart LR
    G["Provable goal and limits"] --> S["Steps with commits and progress file"]
    S -->|"stuck or limit"| X["Stop and report"]
    S -->|"goal claimed"| O{"Outside check"}
    O -->|"pass"| M["Accept"]
    O -->|"fail"| X
    style O fill:#d44,stroke:#d44,color:#fff
    style M fill:#2a7,stroke:#2a7,color:#fff
```

## Open questions

- Which of my tasks has a check that is hard to game?
- How often does the goal evaluator accept work that my outside check rejects?
- Do Codex hooks give an independent completion check?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Self-healing may be 40 to 60% of all system work | Unverified | No source I read measures it. [OpenAI](https://openai.com/index/harness-engineering/) (20% of the week on manual cleanup) and [Google SRE](https://sre.google/sre-book/eliminating-toil/) (toil below 50%) count human time. Verify before presenting | 2026-12-04 |
| 2 | The system must observe its own behavior | Agrees | [Anthropic tracing](https://www.anthropic.com/engineering/multi-agent-research-system), [OpenAI](https://openai.com/index/harness-engineering/) | 2026-12-04 |
| 3 | It needs nearly every log and resource | Differs | [OpenAI](https://openai.com/index/harness-engineering/) gives query access to a temporary per-task stack; least privilege in [18](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) | 2026-12-04 |
| 4 | In some cases it modifies its own logic | Agrees as research | [Darwin Gödel Machine](https://arxiv.org/html/2505.22954), sandboxed with human oversight, partly read | 2026-12-04 |
| 5 | Most of the focus goes to mechanics for trusted, nearly autonomous development | Lecture-specific | S02E04 lesson | 2026-12-04 |
| 6 | Agents grade their own work too positively; a separate evaluator helps and stays generous | Agrees, the author's own runs | [Anthropic, harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 2026-12-04 |
| 7 | Five self-improving systems showed harness tampering in 18 to 85% of iterations | Agrees, preprint, partly read, judged by a model | [arXiv 2609.00069](https://arxiv.org/html/2609.00069) | 2026-12-04 |
| 8 | Claude Code `/goal`: a small model judges from the conversation, no default cap, the loop stops after several turns without tool use | Agrees | [Goal](https://code.claude.com/docs/en/goal) | 2026-12-04 |
| 9 | `--max-turns` and `--max-budget-usd` apply in print mode | Agrees | [CLI reference](https://code.claude.com/docs/en/cli-reference) | 2026-12-04 |
| 10 | Claude Code restores a goal on resume; `/rewind` skips changes made only by shell commands | Agrees | [Goal](https://code.claude.com/docs/en/goal), [checkpointing](https://code.claude.com/docs/en/checkpointing) | 2026-12-04 |
| 11 | Claude Code retries API errors and a goal pauses if they persist | Agrees for the pause; retry details from a page summary, verify before presenting | [Goal](https://code.claude.com/docs/en/goal), [errors](https://code.claude.com/docs/en/errors) | 2026-12-04 |
| 12 | Codex `/goal`: the agent stops when confident; pause and resume | Agrees | [Follow a goal](https://learn.chatgpt.com/use-cases/follow-goals) | 2026-12-04 |
| 13 | DeepSeek Harness: goal round cap, no built-in turn budget, resume needs a storage backend, breaking changes announced | Agrees | [Goal](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/goal), [agent loop](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/core/agent-loop), [persistence](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/persistence), [README](https://github.com/deepseek-ai/deepseek-harness) | 2026-12-04 |
| 14 | A DeepSeek Harness API failure is terminal unless a listener retries | Unverified, from a page summary. Verify before presenting | [Core](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/core) | 2026-12-04 |
| 15 | Cells marked "Not found" in section 4 | Unverified: absent from the pages read only. Verify before presenting | Pages linked in section 4 | 2026-12-04 |
| 16 | The two git commands show committed, untracked and ignored changes under `tests/` | Agrees, run in a throwaway repository | [git diff](https://git-scm.com/docs/git-diff), [git status](https://git-scm.com/docs/git-status) | 2026-12-04 |
| 17 | For long runs Anthropic uses progress files, tests and git to revert bad changes | Agrees | [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 2026-12-04 |

## Sources

Read: the pages linked above, several partly and some details from page summaries (Claude Code retries and hooks, DeepSeek core). The S02E04 text and figure. My own reasoning: the failure table, the flow, the example goal, the decisions and the cautions.
