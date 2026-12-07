# Test a cheap judge on seeded bugs before I trust it over a strong writer

Date: 2026-12-01
Topic: I want a cheap, other-family model (for example `gpt-6-luna`) to review code that a strong model writes (for example `claude-opus-4-8`), so I do not spend strong-model tokens on every check. The sources do not settle it: verification is often easier than generation, but a strong writer's errors are harder to detect, and I found no code-specific study of a weak judge over a strong writer
Lecture: S02E04 Multi-Agent Collaboration, the shoe-assessment subagent and the remark that code judges what it can compare

Related: [W2L4 02 Worker and judge are two roles](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [Lecture 5: 02 Second pair of eyes](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [Lecture 4: 17 Cost per task](../Lecture_4_Harness/17_Cost_Per_Task.md) · [W2L4 01 Five reasons a task earns a subagent](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md) · [Reminders index](README.md)

I want to come back to this and measure it on my own changes. Take past changes with known bugs, or seed bugs into clean ones (off-by-one, a missed null case, a cross-file effect, a wrong permission check). Run each judge setup on the same set and compare the catch rate and the cost per task. Setups to compare: tests and linters alone, a cheap other-family model with a five-line checklist and a finding cap, the same model with the whole session, a strong model, and the cheap model first with a strong model only for risky areas. The result decides where a cheap judge is enough and where I escalate.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 02 Worker and judge are two roles](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) | Three role splits, the judge ladder (tests, cheap model, strong model, human), the evidence for and against a cheap judge |
| [Lecture 5: 02 Second pair of eyes](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) | My reviewer agent design, finding cap and evidence rule, where a cheap reviewer fails |
| [Lecture 4: 17 Cost per task](../Lecture_4_Harness/17_Cost_Per_Task.md) | Recording cost per task instead of copying a price table |
| [W2L4 01 Five reasons a task earns a subagent](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md) | Gate 3, judgment as a need and as independence |

Open: whether a cheap model sees cross-file effects from a diff alone, how much a seeded bug differs from a real one, and whether Anthropic's advisor tool (beta) beats a separate reviewer on my tasks. Running the models calls paid APIs, so it needs my explicit yes.
