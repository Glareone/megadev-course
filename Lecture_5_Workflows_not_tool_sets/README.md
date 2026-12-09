# Lecture 5: Workflows, not tool sets

> Skills and agents are workflows I design and review, not tool sets: I decide where a loop lives, add a second pair of eyes before the merge, run the fleet on a remote seat or a safe local lab, and keep up by checks and ways back.

Source: S01E05 transcript (audio), S01E05 article (text) and web research. Pictures are in `img/`. Related: [Lecture 4: Working with AI harnesses](../Lecture_4_Harness/README.md) · [Week 2, Lecture 1: Agent primitives](../Week2_Lecture_1_Agent_Primitives/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    SA["Skill or agent for explore loops"] --> SB["Skills as building blocks"]
    EM["Executable Markdown"] --> AM["Agents maintain tools, I review"]
    SB --> RS["Remote seat fleet"]
    RS --> HO["Herdr or Orca"]
    HO --> LAB["Local fleet lab"]
    LAB --> TM["Fleet lab threat model"]
    TM --> FR["Four risks"]
    TM --> RG["Run gate"]
    GAP["Gap: build speed vs keeping up"] --> MR["Merge review, second pair of eyes"]
    GAP --> EM
    MR --> RA["Reviewer agent and loop"]
    MR --> WB["The way back"]
    RA --> SL["Sol-loop history"]
    style GAP fill:#d44,stroke:#d44,color:#fff
    style TM fill:#d44,stroke:#d44,color:#fff
```

## Notes

### Skills and agents as workflows

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01_Skill_Or_Agent_For_Explore_Loops.md](01_Skill_Or_Agent_For_Explore_Loops.md) | Skill or agent for explore loops | The loop, stop rule and answer shape go in a skill, and the agent file keeps separate context, tool limits and model | skill, agent, explore loop, isolation |
| [04_Executable_Markdown_Skills_As_Programs.md](04_Executable_Markdown_Skills_As_Programs.md) | Executable Markdown, skills as programs | Markdown for judgment, scripts for exact repeated steps, and tests with synthetic scenarios | executable markdown, scripts, synthetic scenarios |
| [05_Agents_Maintain_The_Tools_I_Review.md](05_Agents_Maintain_The_Tools_I_Review.md) | Agents maintain the tools, I review them | I build the system once, agents create and maintain tools and skills, and I review a standing report on each | knowledge base, primitives, standing report, review |
| [08_Skills_As_Building_Blocks.md](08_Skills_As_Building_Blocks.md) | Skills as building blocks | Small single-job skills compose into workflow skills, and where a skill lives depends on how it helps | workflow skills, full send, full stop, global, repository |

### Review and keeping up

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [02_Merge_Review_Second_Pair_Of_Eyes.md](02_Merge_Review_Second_Pair_Of_Eyes.md) | Merge review, a second pair of eyes | A separate reviewer agent on a cheap model with clean context adds an independent check around the PR | reviewer agent, coderabbit, clean context, pr |
| [11_Reviewer_Agent_And_Revision_Loop.md](11_Reviewer_Agent_And_Revision_Loop.md) | The reviewer agent and the revision loop | Read-only reviewer with a clean context, a fixed checklist, at most three rounds, and reconciling with PR bots | reviewer agent, sol-loop, revision loop, PR bots |
| [12_The_Way_Back_After_The_Merge.md](12_The_Way_Back_After_The_Merge.md) | The way back after the merge | What undoes each kind of change, and where a merge needs a human | revert, feature flag, staged rollout, rollback, DORA |
| [13_How_The_Sol_Loop_Got_Here.md](13_How_The_Sol_Loop_Got_Here.md) | How the sol-loop got here | Seven edits to the lecturer's review skill and what each one fixed | sol-loop, skill editing, finish line, round limit |
| [03_The_Gap_Build_Speed_Vs_Keeping_Up.md](03_The_Gap_Build_Speed_Vs_Keeping_Up.md) | The gap: build speed vs keeping up | Building gets faster but understanding and review do not, so keeping-up moves to checks and ways back | gap, build speed, review, checks, ways back |

### Fleet control planes and setup

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [06_Run_The_Fleet_On_A_Remote_Seat.md](06_Run_The_Fleet_On_A_Remote_Seat.md) | Running the fleet on a remote seat | The lecturer's VPS seat on Tailscale runs Pi agents under Limen and Herdr and reaches GitHub only through PRs | remote seat, vps, tailscale, pi, limen, herdr |
| [07_Herdr_Or_Orca_For_My_Fleet.md](07_Herdr_Or_Orca_For_My_Fleet.md) | Herdr or Orca for my fleet | Two alternative control planes: terminals kept alive or a git worktree per task | herdr, orca, control plane, git worktree |

### Fleet lab safety

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) | Local fleet lab, sandboxes and worktrees | Each Pi agent runs in a Docker Sandbox microVM in clone mode, each work item in its own worktree | sbx, docker sandbox, microvm, clone mode, worktree |
| [10_Fleet_Lab_Threat_Model.md](10_Fleet_Lab_Threat_Model.md) | Fleet lab threat model | Every action falls in three zones: alone in the sandbox, with my approval, or never because a mechanism blocks it | threat model, zones, assets, boundaries, data flows |
| [14_Four_Risks_Before_The_First_Run.md](14_Four_Risks_Before_The_First_Run.md) | Four risks before the first run | Data leaving for a provider, prompt injection, cost abuse and secrets in the repo, each put into the three zones | OWASP, prompt injection, key cap, privacy settings |
| [15_Run_Gate_And_Remaining_Fleet_Risks.md](15_Run_Gate_And_Remaining_Fleet_Risks.md) | Run gate and the remaining risks | Supply chain, the poisoned return path and the steps to run before Level 1, each with undo and risk | run gate, path guard, return path, sbx |
