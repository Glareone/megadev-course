# Decide when an agent link of mine should work both ways

Date: 2026-12-03
Topic: I describe A2A as an orchestrator that opens the communication and a worker that answers. Note 12 says client and server are roles in one task, so two agents can each be both
Lecture: S02E04 Multi-Agent Collaboration, the A2A meeting figures

Related: [W2L4 12 Client and server are roles per task](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) · [W2L4 06 Leader, coordinator, worker](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/06_Leader_Coordinator_Worker.md) · [W2L4 07 Team of agents](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md) · [Reminders index](README.md)

I want to come back to this idea. Take my link from the orchestrator to a sub-agent and find a case where the sub-agent has its own reason to start a task: a long job that learns something new later, or a peer owned by someone else. Compare it with a question back inside the same task. If a real second direction stays, sketch it: a card and endpoint on both sides, separate credentials, tools per caller, a shared depth and budget limit, a timeout, and who asks which user before a write. The spec has no cycle, depth or delegated-scope rule, so I also want to follow the actor-chain proposal (A2A issue 2028), read the spec's proto file and look again for a study of two peers calling each other.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 12 Client and server are roles per task](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/12_A2A_Client_And_Server_Are_Roles_Per_Task.md) | The two pairs of words, three things that look two-way, what changes with both directions, what researchers say |
| [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) | Tools built from the caller |
| [W2L4 06 Leader, coordinator, worker](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/06_Leader_Coordinator_Worker.md) | Delegation guards: depth, agent chain, budget |
| [W2L4 07 Team of agents](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md) | Agents with similar standing that share work |

Open: which of my links would gain from a second direction, and what stops two peers from calling each other without end.
