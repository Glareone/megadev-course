# Week 2, Lecture 4: A2A and multi-agent collaboration

> When a task deserves its own agent, who judges its result and with which model, how fan-out and fan-in work, how leaders, coordinators and workers stack, how a team works through a shared workspace, what makes a swarm, when parallel agents can take an open problem and recover from errors, what the A2A contract and its Agent Card add to a plain call, which tools an agent may use for a caller, why client and server are roles in one task, how code and contracts protect the resources agents reach, what keeps a long coding run recoverable, who controls each step while the plan changes, and how approval fits a dependency graph.

Source: the S02E04 written lesson and the audio transcript (a retail-agent demo with A2A and subagents), checked against vendor docs and the A2A spec from 2026-12-01 to 2026-12-04. Related: [Week 2, Lecture 3: MCP, resources and skills](../Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md) · [Lecture 2: 12 Subagents vs. workers](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) · [root README](../README.md) · [Week 2, Lecture 5: Agent reliability](../Week2_Lecture_5_Agent_Reliability/README.md)

## What this lecture covered

```mermaid
flowchart LR
    subgraph SJ["Subagents and judgement"]
        N1["01 When a task earns a subagent"] --> N2["02 Worker and judge models"]
        N2 --> N3["03 Fan-out and fan-in"]
        N3 --> N6["06 Leader, coordinator, worker"]
        N6 --> N7["07 Team of agents"]
        N7 --> N8["08 Swarm"]
        N8 --> N9["09 Open problems need a check"]
        N9 --> N10["10 Parallel recovery"]
    end
    subgraph AP["A2A protocol"]
        N4["04 JSON-RPC envelope vs A2A contract"] --> N5["05 Agent Card"]
        N5 --> N11["11 Caller gets only its own tools"]
        N11 --> N12["12 Client and server are roles"]
        N5 --> N13["13 What my card exposes"]
        N4 --> N14["14 JSON-RPC and the weight of A2A"]
        N14 --> N15["15 A2A behind Front Door"]
        N15 --> N16["16 Several pods"]
        N16 --> N17["17 Checkpointer and Redis"]
    end
    subgraph AC["Access to resources"]
        N18["18 Code owns the only way in"]
        N18 --> N19["19 Agent manager lacks confirmation"]
    end
    N11 --> N18
    subgraph LR2["Long runs"]
        N20["20 Outside check says it worked"]
    end
    N10 --> N20
    N18 --> N21["21 Control per step, plan changes"]
    N20 --> N21
    N21 --> N22["22 HITL as a DAG"]
    N7 -.->|"the shared workspace needs a gate"| N18
    N1 -.->|"the same test across a business boundary"| N4
    N2 -.->|"a worker or judge that needs a contract"| N4
    style N2 fill:#d44,stroke:#d44,color:#fff
    style N5 fill:#d44,stroke:#d44,color:#fff
```

## Notes

### Subagents and judgement

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01_Five_Reasons_A_Task_Earns_A_Subagent.md](01_Five_Reasons_A_Task_Earns_A_Subagent.md) | Five reasons a task earns a subagent | A task goes to a subagent when it is complete, has its own context, needs judgment, runs alone or in parallel and returns a clear result | subagent, handoff, judgment, parallel, structured result |
| [02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) | Worker and judge are two roles | A strong judge over cheap workers, a cheap judge over a strong writer and an advisor are three bets, and A2A fits when a role needs an agreed contract, most often because someone else owns it | judge, verifier, advisor, self-preference, model per role, a2a use cases |
| [03_Fan-Out_Fan-In_Judgement.md](03_Fan-Out_Fan-In_Judgement.md) | Judgement in a fan-out | Code filters, each subagent judges one item in isolation and the parent compares, with risks at the seams: scores, order, failed branches, cost | fan-out, fan-in, pointwise, position bias, schema, map-reduce |
| [06_Leader_Coordinator_Worker.md](06_Leader_Coordinator_Worker.md) | Leader, coordinator, worker | A leader is the root position of a coordinator tree; the tree is better supported than peer links or a fixed third level, and A2A delegation needs my own depth, cycle, budget and authority guards | leader, coordinator, hierarchy, peer links, delegation depth |
| [07_Team_Of_Agents.md](07_Team_Of_Agents.md) | Team of agents | Near-equal agents hold together through a shared workspace with safe task claiming; messages are optional, and talk-and-vote teams can trail their best member | team, shared workspace, task claim, lock files, stigmergy, swarm |
| [08_Swarm.md](08_Swarm.md) | Swarm | A swarm is many replaceable agents that pick who acts themselves; small actors suit it, and many products called swarm keep an orchestrator or one active agent | swarm, self-selection, auction, local rule, replaceable agents, small models |
| [09_Open_Ended_Problems_Need_A_Checkable_Answer.md](09_Open_Ended_Problems_Need_A_Checkable_Answer.md) | Open-ended problems | Parallel agents handle an open problem only as far as the environment can check the answer; a quorum measures agreement and is not verification | open-ended, verifier, parallel search, quorum, reward hacking |
| [10_Parallel_Recovery_Needs_Independence_And_Selection.md](10_Parallel_Recovery_Needs_Independence_And_Selection.md) | Parallel recovery | A parallel agent rescues a run only if it stays independent of the error and the lead selects by check; a retry from the same place mostly repeats the fault | error propagation, recovery, loop, restart, rewind, selection |

### A2A protocol

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [04_JSON-RPC_Envelope_Vs_A2A_Contract.md](04_JSON-RPC_Envelope_Vs_A2A_Contract.md) | JSON-RPC envelope vs A2A contract | JSON-RPC only frames a call, A2A defines the agent contract on top with three bindings, and an SDK can hide a plain-RPC contract | json-rpc, a2a, binding, agent card, sdk, acp |
| [05_Agent_Card.md](05_Agent_Card.md) | Agent Card | The card is a sub-agent's published contract for connection facts, and its free text stays out of the planning prompt | agent card, discovery, extended card, signature, card poisoning |
| [11_Caller_Gets_Only_Its_Own_Tools.md](11_Caller_Gets_Only_Its_Own_Tools.md) | Caller gets only its own tools | An agent talking to another agent gets only the tools that caller may use; a prompt rule does not hold | privacy, oversharing, confused deputy, authorization, tool boundary |
| [12_A2A_Client_And_Server_Are_Roles_Per_Task.md](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) | Client and server are roles | One agent can ask in one task and answer in another; a question back is not a second direction | client, server, peer, input-required, two-way, loops |
| [13_Agent_Card_Is_What_I_Publish.md](13_Agent_Card_Is_What_I_Publish.md) | What my card exposes | Why the card exists, what each field tells a stranger, and how an auto-built card publishes tool names | agent card, exposure, ADK, auto-built, well-known |
| [14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md](14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) | JSON-RPC and the weight of A2A | One SendMessage request, three bindings over one data model, what a small agent must carry and what the complexity claim rests on | json-rpc, binding, message, parts, complexity, capabilities |
| [15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) | A2A behind Front Door | Which update options work behind Front Door, their limits, and how long work survives a closed channel | front door, SSE, websocket, polling, push, gRPC, timeout |
| [16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md) | Several pods need shared state | Inside the cluster and from outside, any request may reach any pod: task store, run lock, callbacks and shutdown | kubernetes, replicas, redis, task store, idempotency, lease |
| [17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md](17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md) | Checkpointer and Redis | What a checkpointer restores, what it does not, and the Redis records that let any pod continue safely | checkpointer, LangGraph, interrupt, HITL, lock, durability |

### Access to resources

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md](18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md) | Code owns the only way in | The code that owns a resource decides from an authenticated identity, no path leads around it, and contracts give it fields to check | permissions, least privilege, access hygiene, gate, effective rights, contracts, validator, health check |
| [19_Resource_Protected_By_Agent_Manager_Has_No_Industry_Foundation.md](19_Resource_Protected_By_Agent_Manager_Has_No_Industry_Foundation.md) | Agent manager as protector | Protecting resources with a manager agent lacks industry confirmation; access, queue and limits stay in code | manager agent, arbitration, coordinator, queue, conflicts |

### Long runs

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md](20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md) | Loop counter and outside check | A counter bounds a long run; a provable goal, commits, a progress file and a check the agent cannot edit make it recoverable | self-healing, long-running, goal, rollback, resume, claude code, codex, deepseek |
| [21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md) | Control per step | Lanes by cost of error; vote, quorum, verifier and approval answer different questions; a rough plan is revised inside fixed rights | autonomy level, human in the loop, voting, quorum, approval, replanning |
| [22_HITL_As_DAG_Directed_Acyclic_Graph.md](22_HITL_As_DAG_Directed_Acyclic_Graph.md) | HITL as a DAG (directed acyclic graph) | Approval is a node bound to one version; edits need a new approval; a gate in code enforces the graph | hitl, dag, directed acyclic graph, approval node, dependencies, interrupt, airflow |

## Related review reminders

All reminders for this episode, in note order. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | Name | What to review | Keywords |
|---|---|---|---|
| [2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md](../notes_for_later_use/2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md) | Test a cheap judge on seeded bugs | Measure catch rate and cost of a cheap other-family judge over a strong writer before I trust it | judge, seeded bugs, catch rate |
| [2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md](../notes_for_later_use/2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md) | Which agent links need A2A | List my agent links and mark each A2A, plain call or MCP, and re-check the spec inconsistencies | json-rpc, a2a, binding |
| [2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md](../notes_for_later_use/2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md) | Experiment with parallel execution | Try swarm, parallel search and recovery on one scorable problem and compare cost, pass rate and gaming | parallel execution, swarm, verifier, recovery |
| [2026-12-03-when-should-my-a2a-links-work-both-ways-s02e04-note-12.md](../notes_for_later_use/2026-12-03-when-should-my-a2a-links-work-both-ways-s02e04-note-12.md) | When a link should work both ways | Find a case where a sub-agent starts its own task, and what it needs | two-way, client, server, peer |
| [2026-12-03-read-what-my-agent-cards-expose-s02e04-note-13.md](../notes_for_later_use/2026-12-03-read-what-my-agent-cards-expose-s02e04-note-13.md) | Read what my cards expose | Fetch my own cards, find who builds them and what the caller uses | agent card, exposure, why and how |
| [2026-12-03-expose-my-a2a-agent-behind-front-door-s02e04-note-15.md](../notes_for_later_use/2026-12-03-expose-my-a2a-agent-behind-front-door-s02e04-note-15.md) | Expose my agent behind Front Door | Revisit the lecture record and check timeouts, push, polling and WebSocket in my setup | front door, polling, push, SSE, websocket |
| [2026-12-04-name-every-route-to-my-resources-s02e04-note-18.md](../notes_for_later_use/2026-12-04-name-every-route-to-my-resources-s02e04-note-18.md) | Name every route to my resources | List every route to one resource, find any that skips the gate and check rights, identity fields and log | access, gate, routes, permissions |
| [2026-12-04-recheck-evidence-for-an-agent-manager-s02e04-note-19.md](../notes_for_later_use/2026-12-04-recheck-evidence-for-an-agent-manager-s02e04-note-19.md) | Recheck the agent manager evidence | Search for tested evidence and for conflicts that rules cannot rank before I change my verdict | manager agent, evidence, arbitration |
| [2026-12-04-try-a-long-run-with-an-outside-check-s02e04-note-20.md](../notes_for_later_use/2026-12-04-try-a-long-run-with-an-outside-check-s02e04-note-20.md) | Try a long run with an outside check | Run one real task with a provable goal and a check the agent cannot edit, and compare with a counter alone | self-healing, long run, verifier, goal |
| [2026-12-04-map-lanes-and-plan-changes-on-a-real-task-s02e04-note-21.md](../notes_for_later_use/2026-12-04-map-lanes-and-plan-changes-on-a-real-task-s02e04-note-21.md) | Map lanes and plan changes | Mark the lanes of one real task, log every plan change and check that rights, approvals and limits stayed fixed | lanes, replanning, approval, quorum |
| [2026-12-04-hitl-as-dag-on-one-of-my-flows-s02e04-note-22.md](../notes_for_later_use/2026-12-04-hitl-as-dag-on-one-of-my-flows-s02e04-note-22.md) | HITL as a DAG on my flow | Redraw one approval flow as a graph, check version binding and the credential, and test branches beside a waiting interrupt | hitl, dag, approval node, interrupt |
