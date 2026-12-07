# Self-evolving applications and "everything is a plugin"

Date: 2026-11-15
Topic: software that changes its own components at runtime, and the "everything is a plugin" architecture behind it (OpenCode, the DeepSeek paper)
Lecture: S02E01 Agentic Primitives, part "Configuration"

Related: [23 Self-configuring harness](../Week2_Lecture_1_Agent_Primitives/23_Self_Configuring_Harness.md) · [19 Pi, LangGraph and the DeepSeek paper](../Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) · [17 Extend, adjust or leave the framework](../Week2_Lecture_1_Agent_Primitives/17_Extend_Adjust_Or_Leave_The_Framework.md) · [Reminders index](README.md)

I want to come back and review this idea: applications that evolve themselves, built so that every part is a plugin.

What the sources say so far:

| Source | What it holds |
|---|---|
| [OpenCode Reloaded](https://anoma.ly/notes/opencode-reloaded/) | The author says OpenCode's environment (models, tools, agents, skills) "is assembled by plugins" and changes take effect at once. Read in part |
| [arXiv 2608.25512](https://arxiv.org/abs/2608.25512) | A composability paper. Self-evolving agent harnesses are a motivating example and future validation, not shown |

Where the topic already appears:

| Where | What it holds |
|---|---|
| [23 Self-configuring harness](../Week2_Lecture_1_Agent_Primitives/23_Self_Configuring_Harness.md) | What Claude Code, OpenCode and Pi let the agent change, the documented guards, a change-class design |
| [19 Pi, LangGraph and the DeepSeek paper](../Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) | What the DeepSeek paper is and is not, the composition layer, revertible effects |
| [17 Extend, adjust or leave the framework](../Week2_Lecture_1_Agent_Primitives/17_Extend_Adjust_Or_Leave_The_Framework.md) | The three moves for an agent I already run |
