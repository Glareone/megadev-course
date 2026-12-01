# Week 2, Lecture 4: A2A and multi-agent collaboration

> When a task deserves its own agent, how agents discover and call each other, and how a team of them is delegated to and orchestrated.

Source: the S02E04 written lesson and the audio transcript (a retail-agent demo with A2A and subagents), checked against vendor docs and the A2A spec on 2026-12-01. Related: [Week 2, Lecture 3: MCP, resources and skills](../Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md) · [Lecture 2: 12 Subagents vs. workers](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    SA["When to use a subagent (01)"] --> A2A["A2A: agents as services"]
    A2A --> D["Delegation and orchestration"]
    style SA fill:#d44,stroke:#d44,color:#fff
```

## Notes

### Subagents

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01_Five_Reasons_A_Task_Earns_A_Subagent.md](01_Five_Reasons_A_Task_Earns_A_Subagent.md) | Five reasons a task earns a subagent | A task goes to a subagent when it is complete, has its own context, needs judgment, runs alone or in parallel and returns a clear result | subagent, handoff, judgment, parallel, structured result |
| [02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) | Worker and judge are two roles | A strong judge over cheap workers, a cheap judge over a strong writer and an advisor are three bets, and A2A is needed only across an ownership boundary | judge, verifier, advisor, self-preference, model per role, a2a use cases |

## Related review reminders

All reminders for this episode, in note order. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | Name | What to review | Keywords |
|---|---|---|---|
| [2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md](../notes_for_later_use/2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md) | Test a cheap judge on seeded bugs | Measure catch rate and cost of a cheap other-family judge over a strong writer before I trust it | judge, seeded bugs, catch rate |
