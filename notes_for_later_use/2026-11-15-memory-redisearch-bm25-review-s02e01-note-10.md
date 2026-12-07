# Revisit my memory design

Date: 2026-11-15
Topic: my agent memory, flat-structured with RediSearch BM25, against modern techniques: document relations, information placement, search, readable pieces, immutable and append-only pieces
Lecture: S02E01 Agentic Primitives, part "Context and Memory"

Related: [10 Memory](../Week2_Lecture_1_Agent_Primitives/10_Memory.md) · [12 Audit ledger](../Week2_Lecture_1_Agent_Primitives/12_Memory_Audit_Ledger_In_Memory_Or_State.md) · [25 Tool execution instead of tool calls](../Week2_Lecture_1_Agent_Primitives/25_Tool_Execution_Instead_Of_Tool_Calls.md) · [Reminders index](README.md)

I have already built the memory for our agent. I want to revisit it later and organize it with the most modern techniques.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [10 Memory](../Week2_Lecture_1_Agent_Primitives/10_Memory.md) | The five principles against Zep, Hindsight, Mem0, Claude Code and others, eight review questions for my store |
| [12 Audit ledger](../Week2_Lecture_1_Agent_Primitives/12_Memory_Audit_Ledger_In_Memory_Or_State.md) | Why an audit log is not memory |
| [25 Tool execution instead of tool calls](../Week2_Lecture_1_Agent_Primitives/25_Tool_Execution_Instead_Of_Tool_Calls.md) | Reading a result by reference and in chunks |
