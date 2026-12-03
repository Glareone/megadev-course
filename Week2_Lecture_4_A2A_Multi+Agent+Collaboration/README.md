# Week 2, Lecture 4: A2A and multi-agent collaboration

> When a task deserves its own agent, who judges its result and with which model, how fan-out and fan-in work, how leaders, coordinators and workers stack, how a team works through a shared workspace, what makes a swarm, when parallel agents can take an open problem and recover from errors, and what the A2A contract and its Agent Card add to a plain call.

Source: the S02E04 written lesson and the audio transcript (a retail-agent demo with A2A and subagents), checked against vendor docs and the A2A spec from 2026-12-01 to 2026-12-03. Related: [Week 2, Lecture 3: MCP, resources and skills](../Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md) · [Lecture 2: 12 Subagents vs. workers](../Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md) · [root README](../README.md)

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
    end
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

## Related review reminders

All reminders for this episode, in note order. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | Name | What to review | Keywords |
|---|---|---|---|
| [2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md](../notes_for_later_use/2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md) | Test a cheap judge on seeded bugs | Measure catch rate and cost of a cheap other-family judge over a strong writer before I trust it | judge, seeded bugs, catch rate |
| [2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md](../notes_for_later_use/2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md) | Which agent links need A2A | List my agent links and mark each A2A, plain call or MCP, and re-check the spec inconsistencies | json-rpc, a2a, binding |
| [2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md](../notes_for_later_use/2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md) | Experiment with parallel execution | Try swarm, parallel search and recovery on one scorable problem and compare cost, pass rate and gaming | parallel execution, swarm, verifier, recovery |
