# Experiment with parallel execution: swarm, open-ended problems and recovery

Date: 2026-12-03
Topic: parallel work of several agents on one problem interests me. Note 08 says a swarm is many replaceable agents that pick who acts. Note 09 says they handle an open problem only as far as the environment can check the answer. Note 10 says a parallel path rescues a run only if it stays independent and the lead selects by check
Lecture: S02E04 Multi-Agent Collaboration, the swarm, open-ended problem and error propagation figures

Related: [W2L4 08 Swarm](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/08_Swarm.md) · [W2L4 09 Open-ended problems need a checkable answer](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/09_Open_Ended_Problems_Need_A_Checkable_Answer.md) · [W2L4 10 Parallel recovery needs independence and selection](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [W2L4 07 Team of agents](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md) · [Reminders index](README.md)

I want to come back to this and try it on one problem of mine that code can score. Compare, on the same budget: one agent that continues, one that rewinds and continues, several fresh paths with different hints, and the same paths with a shared forum. Record pass rate, time, tokens, how simple the winning solution is, whether paths fail the same way, and whether any of them games the score. Then decide whether claiming, bidding or an orchestrator should pick who acts.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 08 Swarm](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/08_Swarm.md) | Swarm against team, ways agents decide who acts, cost against coded rules |
| [W2L4 09 Open-ended problems need a checkable answer](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/09_Open_Ended_Problems_Need_A_Checkable_Answer.md) | Evidence for and against, parallel search against quorum, the five-step design, readiness questions |
| [W2L4 10 Parallel recovery needs independence and selection](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/10_Parallel_Recovery_Needs_Independence_And_Selection.md) | Error propagation, loops, restart against rewind, the recovery design |
| [W2L4 07 Team of agents](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md) | The C compiler run: git and lock files, and the failure on one shared task |

Open: which problem of mine has a score that is hard to game, how many paths pay for themselves, and what I pass to a fresh path about what already failed.
