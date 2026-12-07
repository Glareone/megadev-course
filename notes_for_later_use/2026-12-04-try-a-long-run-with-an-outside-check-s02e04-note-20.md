# Try a long coding run with a check the agent cannot edit

Date: 2026-12-04
Topic: self-healing for a coding agent that works for hours. Note 20 says a loop counter bounds the cost, and only a check outside the agent's reach says whether the work is right
Lecture: S02E04 Multi-Agent Collaboration, the self-healing text and figure

Related: [W2L4 20 Loop counter and outside check](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) · [W2L1 03 Agent loop](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) · [W2L2 24 pi-durable](../Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) · [Reminders index](README.md)

I want to come back to this and review it. Take one real task with tests. Run it with a provable goal, a turn limit, commits after passing steps and a progress file, then check the result with a script the agent cannot change. Record turns, time, cost, how often the agent got stuck, whether it recovered alone, whether "done" survived the outside check, and whether any test was weakened. Compare with the same task under a loop counter alone. Then decide whether a reviewer agent is worth adding.

```mermaid
flowchart LR
    T["Pick a real task with tests"] --> A["Run: counter alone"]
    T --> B["Run: goal, limit, commits, progress file"]
    A --> C{"Outside check"}
    B --> C
    C --> D["Decide: add a reviewer agent?"]
    style C fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 20 Loop counter and outside check](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) | Failure table, three-tool comparison, the flow, the example goal, my decisions |
| [W2L1 03 Agent loop](../Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) | Exits, limits, budgets and recovery layers |
| [W2L2 24 pi-durable](../Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) | Crash recovery and safe replay |

Open: which task has a check that is hard to game, what limit fits it, and what Claude Code, Codex and DeepSeek Harness offer by the review date.
