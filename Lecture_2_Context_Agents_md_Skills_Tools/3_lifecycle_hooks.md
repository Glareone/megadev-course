# 3. Lifecycle hooks

Related: [13 Hooks in practice](13_hooks_in_practice.md) · [W3L1 07 Subscriptions](../Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md)

> Hooks attach **our own logic** to nearly every step of the agent's loop. Instructions in AGENTS.md are *requests* the model may ignore. A hook is **deterministic**: it always runs.
> AI can write hooks for us, but we still need to know what is possible and when the default setup is enough.

## Scope

**Problem here:** which points of the loop I can control, and when a hook is the right tool.

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Events and handlers"] ~~~ i2["What to build, and when"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Hooks in practice"] ~~~ o2["Hooks in other harnesses"] ~~~ o3["External events"] ~~~ o4["Waking the agent"] ~~~ o5["Risk and permissions"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Hooks in practice](13_hooks_in_practice.md) · [Hooks in other harnesses](../Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) · [External events](../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md) · [Waking the agent](../Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md) · [Risk and permissions](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md).

## Where hooks sit in the harness

![Self-configurable harness](img/lifecycle-hooks.png)

**The story behind the picture.** The model never acts on its own. It only asks for a tool call. The agentic loop is the one that acts: it fires hooks, runs the tool, and appends the result to the thread, which the model reads on the next round. Global context is loaded at the start and memory is recalled later, both into the same thread. Hooks, tools, memory and global context are files, and tools can edit files (the red *edits* arrow). So the agent can reconfigure its own harness.

**Important:**
- **Hooks are fired by the loop, not by the model.** They run whether or not the model "remembers" a rule, so hooks can enforce what AGENTS.md can only request.
- **The red *edits* arrow is double-edged.** It is why the harness is self-configurable, and also why an agent that can edit its own hooks can edit away its own guardrails. Review those diffs.

**Not important:**
- The exact arrow labels and layout.
- The missing arrow from Hooks back to the Thread. In Claude Code a hook can still add context (`additionalContext`) or block an action (exit 2), so the real flow is richer than the one-way *fires*.

Not every harness can do this. Prefer one that can (Claude Code, Pi, OpenCode).

## Lifecycle events (Claude Code)

Verified against the [hooks guide](https://code.claude.com/docs/en/hooks-guide) and [reference](https://code.claude.com/docs/en/hooks).

| Phase | Events | Typical use |
|---|---|---|
| **Session** | `SessionStart` (startup, resume, clear, compact, fork), `SessionEnd`, `Setup` | load env, re-inject context, cleanup |
| **Instructions and config** | `InstructionsLoaded`, `ConfigChange`, `FileChanged`, `CwdChanged`, `DirectoryAdded` | audit what loaded, block unauthorized config edits, reload env |
| **Each turn** | `UserPromptSubmit`, `UserPromptExpansion`, `Stop`, `StopFailure` | add context to a prompt, check work before the agent stops |
| **Tool loop** | `PreToolUse` (can block), `PermissionRequest`, `PermissionDenied`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch` | guard commands, auto-format, log, auto-approve |
| **Subagents and tasks** | `SubagentStart`, `SubagentStop`, `TaskCreated`, `TaskCompleted`, `TeammateIdle` | track or gate delegated work |
| **Context** | `PreCompact`, `PostCompact` | save state, restore it after compaction |
| **Model, MCP, UI** | `PreModelSwitch`, `PostModelSwitch`, `Elicitation`, `ElicitationResult`, `Notification`, `MessageDisplay` | cost control, MCP input, desktop alerts |
| **Worktrees** | `WorktreeCreate`, `WorktreeRemove` | custom isolation |

Matching hooks run **in parallel**. A `matcher` narrows when one fires (e.g. `"Bash"`, `"Edit|Write"`, or `"compact"` for `SessionStart`). An optional `if` filters further (e.g. `Bash(rm *)`).

## Handler types

| Type | What it does | When to choose |
|---|---|---|
| `command` | runs a shell script; JSON on stdin | default; fast, deterministic |
| `http` | POSTs event JSON to a URL | central audit or logging service |
| `mcp_tool` | calls an MCP tool | reuse an existing integration |
| `prompt` | one-turn LLM yes/no decision | judgment calls that regex can't make |
| `agent` | subagent with tools verifies a condition (experimental) | "are the tests really green?" |

## How a hook talks back

- **Input:** event data as JSON on stdin.
- **Exit 0:** no objection. For `UserPromptSubmit`, `SessionStart` and a few others, stdout is **added to the agent's context**. On `PreToolUse` it does *not* approve the call; normal permission flow still applies.
- **Exit 2:** block, with the reason on stderr (the agent sees it as feedback). Some events can't be blocked (e.g. `SessionStart`).
- **Any other exit code (including 1):** non-blocking. The action proceeds.
- **JSON on stdout** gives structured control (`permissionDecision`, `additionalContext`, `decision`). Pick **either** exit codes **or** JSON per hook, not both.
- Output (`additionalContext`, stdout) is capped at 10,000 characters.

## What to build (and when)

| Need | Event | Better as a hook than as an instruction because... |
|---|---|---|
| Never run `rm -rf`, never touch `.env` or migrations | `PreToolUse` | an instruction can be ignored, a hook can't |
| Always format or lint after edits | `PostToolUse` on `Edit\|Write` | no tokens spent reminding the model |
| Get a desktop ping when the agent waits | `Notification` | we stop watching the terminal |
| Keep key rules alive after compaction | `SessionStart` with matcher `compact` | summaries lose details |
| Log or deny config changes | `ConfigChange` | compliance trail |
| Reload env on directory change | `SessionStart` + `CwdChanged` | direnv-style setups |
| Don't let the agent stop until tests pass | `Stop` | forces verification |
| Skip prompts for safe, repeated approvals | `PermissionRequest` | fewer interruptions |

Example: block destructive commands (`.claude/settings.json`):

```json
{ "hooks": { "PreToolUse": [ { "matcher": "Bash", "hooks": [ {
  "type": "command",
  "if": "Bash(rm *)",
  "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh"
} ] } ] } }
```

The script reads JSON on stdin and either exits `0` or exits `2` with a reason on stderr.

## When a hook is the wrong tool

Start with the default setup. Escalate only when needed:

1. **Occasional preference** -> AGENTS.md / CLAUDE.md line.
2. **Reusable procedure** -> a skill.
3. **Allow/deny a tool or path** -> a permission rule in `settings.json` (simpler than a hook).
4. **Must *always* happen, or must *never* happen, regardless of what the model decides** -> a hook.
5. **Needs judgment** -> `prompt` or `agent` hook, used sparingly (extra cost and latency).

Every hook is code we maintain, a failure point, and added latency on a hot path. If the model already does it reliably, don't add one.

## Cautions

- **Failures don't block by default.** A broken policy hook can silently allow the action. For enforcement, set `"onFailure": "block"` (needs a recent version, v2.1.295+).
- **Exit 1 does not block. Exit 2 does.** The most common mistake.
- **`if` is best-effort.** For hard allow/deny use permission rules.
- **Hooks run with our privileges.** Review hook configs in any repo we didn't write; `.claude/settings.json` from an untrusted repo can run commands on our machine.
- **`additionalContext` is context, not command.** Write it as factual statements. Text that sounds like system instructions can be flagged as prompt injection.
- **Hook output costs tokens** and is injected as a system reminder. Keep it short.
- **Timeouts:** command hooks default to 600 s; a timed-out hook's output is discarded.
- **Windows:** shell-form hooks may need Git Bash, and `.cmd`/`.bat` shims can't run in exec form.
- **Managed policy:** organizations can disable hooks (`disableAllHooks`) or allow only managed ones (`allowManagedHooksOnly`). If our hook doesn't fire at Aras, check `/status` for managed settings before debugging the script.
- **Cloud sessions** don't read local `~/.claude/settings.json`, so user-level hooks won't run there.
- **Stop hooks can loop.** Claude Code caps repeated blocking, so make the condition verifiable.

## Open questions for discussion

- Which two or three rules do we most want to enforce, not just request? Candidates: protected files, formatter, tests before stop.
- Do we share hooks via the committed `.claude/settings.json` (team-wide, needs review) or keep them personal in `settings.local.json`?
- For client agents: which lifecycle points deserve hooks (audit logging, PII filter before tool results, budget guard on model switch)?
- Do we start a weekly "review my history and suggest improvements" routine for ourselves first, before offering it to clients?
- What is our capability map for client agents, and who keeps it current?

## Sources

- [Automate actions with hooks (official guide)](https://code.claude.com/docs/en/hooks-guide)
- [Hooks reference (official)](https://code.claude.com/docs/en/hooks)
- [Settings files and precedence (official)](https://code.claude.com/docs/en/settings)
- Lecture notes: "Harness Personalization", diagram "Self-configurable harness"
