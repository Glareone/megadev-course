# 13. Hooks in practice: a self-improving loop, several agents, and letting the agent write them

Related: [3 Lifecycle hooks](3_lifecycle_hooks.md)

> Hooks pay off in a loop that proposes improvements behind a human gate, and in a multi-agent setup where they carry rules and reports. The agent can write them, and I read what it wrote.

The events, handler types and cautions are in [note 3](3_lifecycle_hooks.md).

## Scope

**Problem here:** what hooks do for me once they run: a self-improving loop and several agents.

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Self-improving loop"] ~~~ i2["Hooks across agents"] ~~~ i3["Agent writes the hook"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Events and handlers"] ~~~ o2["Fleet coordination"] ~~~ o3["Harness changes on events"] ~~~ o4["Measuring a change"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Events and handlers](3_lifecycle_hooks.md) · [Fleet coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md) · [Harness changes on events](../Week2_Lecture_3_MCP_MCP+Resources_Skills/12_Self_Evolution_Of_Harness_On_Event.md) · [Measuring a change](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md).

## Hooks in real life: the self-improving loop

![Self-improving loop](img/self-improving-loop.png)

**The story behind the picture.** The harness doesn't have to wait for us to notice what is wrong. It reads two inputs, our past conversations and its stored memory, on a schedule. Because it also knows its own capabilities (hooks, skills, tools, settings), it can compare "what we keep doing by hand" with "what it could already do for us" and propose a fix. Accepted fixes change those capabilities, so the next scan starts from a better harness. Repeated, this is a self-improving system.

**Important:**
- The loop closes on the **capabilities**, not on history. The system learns about itself, not only about us.
- The red dashed arrow (*improves itself*) is the step where proposals become changes. That is where a human review belongs, and nothing in the picture runs it for us.
- History and memory are **inputs**, outside the harness. The scan reads them, it does not own them.

**Not important:**
- The exact boxes and layout.
- Who triggers the scan. The picture doesn't say. In practice it is a schedule (`/loop`, cron) and us as reviewer.

We can use what we learned earlier and **talk with the agent about how to improve our workflow**. To make it personal, ask it to review our recent conversation history and see how we actually work. Then automate it: have the agent **scan history periodically** and **suggest what we could do better with the features it already has**.

The loop in the diagram:
1. **Inputs:** *history* (past conversations) and *memories and context* (memory, knowledge base).
2. **Periodic scan** runs on a schedule inside the harness.
3. **Self-awareness of capabilities:** the scan knows what the harness can do (hooks, skills, tools, settings), so it suggests improvements using those features.
4. **Suggestions** come out as proposals.
5. **It improves itself:** accepted suggestions change the harness (a new rule, skill, hook or setting), which feeds the next scan.

This is **the beginning of a self-improving system**. As our understanding grows and models get better, it moves toward autonomy through simple but powerful mechanics.

**Our role: keep it simple.** The loop must not make the system more complicated than before. Each suggestion should remove friction, not add moving parts.

### How to wire it in Claude Code

| Step | Mechanism |
|---|---|
| **Capture** what happened | `SessionEnd`, `Stop` and `PreCompact` hooks can save a short note or summary to a file or memory. Session transcripts are already stored under `~/.claude/projects/`. |
| **Bring it back** into a new session | `SessionStart` hook (matcher `startup`, `resume` or `compact`) injects `additionalContext`: recent notes, a pointer to the knowledge base, open tasks. Use it so the agent can "get back to the conversation". |
| **Run on a schedule** | the `/loop` skill, scheduled routines (`/schedule`), or an external cron job running `claude -p "..."` |
| **Scan** | a prompt or skill such as: "Review my last 20 sessions. List repeated corrections, repeated manual steps and rules I had to restate. For each, propose the simplest fix: memory note, AGENTS.md line, skill, hook or permission rule." |
| **Apply** | we review the proposals, then accept or reject. The agent edits files; we read the diff. |
| **Audit** | `ConfigChange` hook logs or blocks unwanted changes to settings and skills. |

Start with the manual version (ask once a week). Add the schedule and hooks only after the manual version proves useful.

### Why it matters for agents we build for clients

The same pattern makes a **harness and ecosystem of our own**, not just a tuned personal setup:
- **Recall hooks:** on session start, load the user's recent history, memory and the relevant knowledge-base pages, so the agent returns to the conversation instead of starting cold.
- **Capture hooks:** at session end, store decisions and open items in memory or the knowledge base.
- **Periodic scan:** review conversations across a client's usage to find failure patterns (missing tool, stale note, unclear rule) and propose fixes, in the spirit of [the context self-report](2_agent_context_self_report.md).
- **Capability map:** the scan only helps if the agent knows its own features, so keep an accurate description of tools, skills and settings available to it.
- **Human gate:** proposals go to a reviewer before changing a client's production harness.

### Cautions for this loop

- **History contains sensitive content.** It may include restricted data (customer data, credentials, PII). Aras policy: no restricted data in AI tools unless the AI Solutions Catalog permits it. For client agents, define retention, access and redaction before scanning, and get explicit client consent.
- **Self-modification needs a gate.** Never let the scan change production config unreviewed. Keep changes in git so they can be reverted.
- **Complexity creep.** Each accepted suggestion adds something to maintain. Reject any that cost more than the friction they remove, and prune old ones.
- **Suggestions are only as good as the history and the capability map.** Verify claims such as "you always do X" against the actual transcripts.
- **Token and cost.** Scanning long history is expensive. Summarize per session first, then scan the summaries.

## Hooks across several agents: a worked example

Hooks are not only for one agent. The lecture's limen setup runs a coordinator, several workers and a supervisor. The picture shows who does what, in five stages:

![Swimlane diagram with five stages from left to right: Ask, Hand off, Work, Finish, Land, and four lanes from top to bottom: You, Coordinator, Workers, Supervisor. You ask for an outcome and the Coordinator writes the ticket. At hand-off the Coordinator starts a Worker, the Worker gets its own space, and the Supervisor starts with the Worker. During work the Coordinator stays with you, the Worker does the task, and the Supervisor watches. At finish the Coordinator gets a job-ended notice, the Worker commits and reports, and the Supervisor records the outcome. At land, you decide what lands and the Coordinator merges and closes. The Workers are drawn as a small stack because several run side by side.](../Lecture_4_Harness/img/pi-lifecycle-hooks-job-states-swimlane.png)

**How to read it for hooks:** each lane is one role. I am in the top lane only at the start (ask for an outcome) and at the end (decide what lands). The hooks below run inside the Coordinator and Worker lanes. The Supervisor lane is plain code outside the agents.

What makes it work is a handful of hooks:

- the global rules (`vision.md`, `styleguide.md`, the board) added to every prompt, in every agent (all stages)
- the coordinator's corrections delivered to a worker between tool calls (Work stage)
- a final report at the end of a worker's job (Finish stage, the Worker's "Commits and reports"). The lecture says a tool. In the limen code I read, the worker's last message is saved into the job record
- a notification to the coordinator when a job ends (Finish stage, the Coordinator's "Gets 'job ended'")

The supervisor that records how a worker ended is **not** a hook. A hook only fires while the agent loop is alive, so it cannot record a crash. The swimlane picture, the job lifecycle as a state machine, and the mapping to Claude Code events are in [Lecture 4: 07 Multi-agent coordination](../Lecture_4_Harness/07_Multi_Agent_Coordination.md#where-the-lifecycle-hooks-attach). The mechanism underneath (Pi's events, files, file watchers, Herdr and the supervisor) is in [Lecture 4: 15 Pi and limen behind the scenes](../Lecture_4_Harness/15_Pi_Limen_Behind_The_Scenes.md).

## Workflow: let the agent build it

1. Describe the rule in plain words and the event ("block edits to `migrations/` before the tool runs").
2. Ask the agent to write the hook script and settings entry.
3. **Read the script and the settings diff.** It runs with our privileges.
4. Run `/hooks` to confirm it is registered.
5. Test both paths: one case that should pass, one that should block.
6. Debug with `claude --debug-file <path>` or `/debug`; the log shows exit codes, stdout and stderr.

## Sources

- [Automate actions with hooks (official guide)](https://code.claude.com/docs/en/hooks-guide)
- [Hooks reference (official)](https://code.claude.com/docs/en/hooks)
- Lecture notes: "Harness Personalization", diagram "Self-configurable harness"
