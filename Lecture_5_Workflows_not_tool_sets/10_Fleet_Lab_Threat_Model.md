# 10. Fleet lab threat model: what an agent may do alone, with me, and never

> I split every action of the [fleet lab](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) into three zones: **alone** (inside the sandbox, on its own branch), **with me** (an approval I give per action), and **never** (the agent has no credential, mount or network path to do it). An action belongs in "never" only when a mechanism blocks it. A rule written in a skill is guidance, not a control. Two defaults are wrong for this lab and change before the first run: SSH agent forwarding (on) and the Balanced network preset.

Related: [14 Four risks](14_Four_Risks_Before_The_First_Run.md) · [15 Run gate](15_Run_Gate_And_Remaining_Fleet_Risks.md) · [09 A local fleet lab](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [06 Run the fleet on a remote seat](06_Run_The_Fleet_On_A_Remote_Seat.md) · [07 Herdr or Orca](07_Herdr_Or_Orca_For_My_Fleet.md) · [02 Before the merge](02_Merge_Review_Second_Pair_Of_Eyes.md) · [05 Agents maintain the tools](05_Agents_Maintain_The_Tools_I_Review.md) · [Lecture 4: 14 What agent fleets need](../Lecture_4_Harness/14_What_Agent_Fleets_Need_Beyond_Spawning.md) · [Lecture 2: 9 Tools and prompt injection](../Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md) · [Lecture 2: 3 Lifecycle hooks](../Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md) · [W2L5 12 Sandbox for Code Mode](../Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md) · [W3L1 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md)

Source: Docker Sandboxes docs (isolation) and my own reasoning, checked on 2026-11-11. Nothing was run for this note. See [Fact-check](#fact-check).

## 1. The problem

Note 09 gives me a working design. Before anything runs, I want to know what an agent in this setup can reach, what it can do without me, and what it must be unable to do. I am investigating the area, so the output is a threat model I can reuse for any agent fleet, not only a list of settings.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Zones and words"] ~~~ i2["Assets and boundaries"] ~~~ i3["Rules are not controls"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["R1 to R4"] ~~~ o2["R5 to R9 and run gate"] ~~~ o3["Lab design"] ~~~ o4["Act, ask or advise"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [R1 to R4](14_Four_Risks_Before_The_First_Run.md) · [R5 to R9 and run gate](15_Run_Gate_And_Remaining_Fleet_Risks.md) · [Lab design](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md).

## 2. Words

| Term | Means here | Not to be confused with |
|---|---|---|
| **Zone A: alone** | The agent acts without asking. Damage stays inside the VM, its clone and its branch | Unrestricted |
| **Zone B: with me** | One explicit approval per action, and I see what I approve | A permission prompt I click through by habit |
| **Zone C: never** | No credential, mount, socket or network path exists. The agent cannot do it even if it tries | A "never" line in a skill. That is Zone A guidance |
| **Mechanism** | A control outside the model: VM boundary, read-only mount, missing key, network rule, spend cap, branch protection | An instruction the model may ignore under prompt injection |
| **Return path** | Everything that leaves the sandbox: git branches I fetch, logs I read, the clipboard | The model call, which is an outbound data path (R1) |

## 3. Assets, boundaries, data flows

```mermaid
flowchart LR
    subgraph HOST["My Mac (trusted)"]
        REPO["Target repo (read-only into VM)"]
        KC["Keychain: OpenRouter key"]
        SSH["SSH agent: GitHub identity"]
        CC["Claude Code: review, my login"]
    end
    subgraph VM["sbx microVM (untrusted: runs model-written commands)"]
        PI["Pi workers, sudo inside VM"]
        CL["Private clone + worktrees"]
    end
    PX["Host proxy: network policy + key injection"]
    OR["OpenRouter, then the upstream provider"]
    GH["GitHub"]
    REPO --> CL
    PI --> PX
    KC --> PX
    PX --> OR
    SSH -.->|"forwarded by default: turn off"| PI
    CL -->|"git fetch: return path"| CC
    CC -->|"PR opened by me"| GH
    style SSH fill:#d44,stroke:#d44,color:#fff
    style PX fill:#2a7,stroke:#2a7,color:#fff
    style CL fill:#888,stroke:#888,color:#fff
```

| Asset | Worst outcome | Boundary that protects it |
|---|---|---|
| My host files and other repos | Read or changed by an agent | VM, no mount outside the target repo |
| Target repo on the host | Changed behind my back | Clone mode: read-only mount |
| OpenRouter key | Stolen or overspent | Proxy keeps it out of the VM. Spend cap on the key |
| GitHub identity (SSH key, `gh` token) | Push, PR or comment as me | **No GitHub secret in `sbx`, SSH forwarding off** |
| Repo content | Sent to a provider that keeps or trains on it | Provider choice and account privacy settings (R1) |
| My Mac after review | Runs code an agent wrote | Path guard before checkout (R6) |

**What matters:** the VM runs model-written commands with `sudo` inside, so I treat everything in it as hostile. Docker says the hypervisor boundary is the control, not privilege separation inside the VM ([Docker isolation](https://docs.docker.com/ai/sandboxes/security/isolation/)).

## 4. Rules in my skills are not controls

| Skill rule | Mechanism that backs it | Zone it really is |
|---|---|---|
| Worker: "never `git push`" | No GitHub credential in the VM, SSH forwarding off | C, once both are in place |
| Worker: "change only paths in scope" | `fleet-guard --scope` on the host fails any path outside it | B: the branch cannot reach my checkout without passing |
| Worker: "never read secrets" | None. Clone mode exposes ignored files | A. The pre-run check makes it B |
| Runner: "never merge" | Branch protection on GitHub, no credential | C |
| Planner: "do not edit code" | None | A. Its output is only a plan I approve, so low impact |

## My take

The useful question for any agent setup is not "is it sandboxed" but "which column is each action in, and what puts it there". Most agent docs answer with instructions. The answers that hold are a missing credential, a read-only mount, a deny rule and a spend cap. R1 is the one risk this lab cannot close with a mechanism, so data classification stays my decision, and Aras code stays out of the lab entirely.

## Summary

Three zones: alone inside the VM, with my approval per action, and never because no path exists. An action is in "never" only when a mechanism blocks it. The four risks that decide whether the lab is safe to start are in [note 14](14_Four_Risks_Before_The_First_Run.md), the other five and the run gate in [note 15](15_Run_Gate_And_Remaining_Fleet_Risks.md).

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Clone mode protects the host repo from change, not inspection. Ignored files are readable | **Agrees** | [Docker isolation](https://docs.docker.com/ai/sandboxes/security/isolation/) | 2026-11-11 |
| 2 | Credential values never enter the VM. The proxy injects them for AI services | **Agrees** | [Docker isolation](https://docs.docker.com/ai/sandboxes/security/isolation/), [credentials](https://docs.docker.com/ai/sandboxes/configuration/credentials/) | 2026-11-11 |
| 3 | The host Docker socket is not exposed. Local stdio MCP servers run on the host | **Agrees** | [Docker isolation](https://docs.docker.com/ai/sandboxes/security/isolation/) | 2026-11-11 |

## Sources

- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/): isolation, local policy, credentials, settings, install; [sbx-releases issues](https://github.com/docker/sbx-releases/issues)
- My own reasoning: the three zones, "rules are not controls" and "My take"
