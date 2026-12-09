# 15. Code that runs on my Mac after review is held by a path guard, and every setup step waits for my yes

> An agent branch can carry hooks or scripts that run when I check it out, so a guard runs on the fetched ref first. The run gate lists each setup step with what it changes and how to undo it.

Related: [10 Threat model](10_Fleet_Lab_Threat_Model.md) · [14 Four risks](14_Four_Risks_Before_The_First_Run.md) · [09 A local fleet lab](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [Lecture 2: 3 Lifecycle hooks](../Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md)

Source: Docker, Claude Code and Pi docs, and runs on my Mac, checked on 2026-11-11. See [Fact-check](#fact-check).

## 1. The problem

[Note 14](14_Four_Risks_Before_The_First_Run.md) covers what leaves the sandbox and what an agent can reach. This note covers what comes back, the weaker risks, and the steps before the first run.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Supply chain and return path"] ~~~ i2["Host-side agents and audit"] ~~~ i3["Run gate for Level 1"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Zones and assets"] ~~~ o2["R1 to R4"] ~~~ o3["Lab design"] ~~~ o4["Hooks"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Zones and assets](10_Fleet_Lab_Threat_Model.md) · [R1 to R4](14_Four_Risks_Before_The_First_Run.md) · [Lab design](09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [Hooks](../Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md).

## 2. R5 to R9 in one table

| # | Risk | OWASP | A: alone | B: with me | C: never (mechanism) |
|---|---|---|---|---|---|
| R5 | Supply chain: `pi-kit:latest`, the `docker/tap` Homebrew tap, Pi packages, skills | ASI04 | Use pinned images and read skills | Every install and version bump | An unpinned image: pin `pi-kit` by digest |
| R6 | **Poisoned return path:** an agent branch adds `.claude/settings.json` hooks, `.vscode/tasks.json`, git hooks or npm scripts that run on my Mac | ASI05 | Write such files in its own branch | Checkout on the host, only after the path guard passes and I read the diff | Running them unseen: [`fleet-guard`](../.agents/fleet-lab/guard/fleet-guard.sh) fails a branch that touches agent config, CI, editor tasks, git hooks, scripts or build files, or adds a link, submodule or executable |
| R7 | Level 0 and host-side Pi have no execution isolation | ASI02 | Nothing on the host | Level 0 as plan-only, with Claude Code asking per tool | Host Pi runs: not used in this lab |
| R8 | A cheap model reports "done" with a weak check, or hides a change in a large diff | ASI09 (title unverified) | Commit on its branch | Review with another model family, human merge | Push or merge: no GitHub credential, branch protection on `main` |
| R9 | No audit trail | — | Logs in `.fleet/logs/` | Read `sbx policy log` after each run | Losing them: keep logs before `sbx rm` |

R6 deserves its own line. Claude Code's trust dialog gates project hooks in interactive sessions, but in `-p` and SDK runs the folder counts as trusted, and committed project hooks run ([Claude Code hooks](https://code.claude.com/docs/en/hooks)). My target repo is a folder I already trust. So an agent branch that adds a hook runs on my Mac the moment I check it out and start a headless review. So the guard runs on the fetched ref, before checkout, and it runs from megadev-course, not from the target repo: a guard inside the target could be changed by the branch it checks. `git fetch` itself only adds refs and runs nothing from the branch. The guard is a path list, not a content review. A harmful change inside an allowed file (a link rewritten to another domain in a `.md`) passes it, so I still read every diff.

## 3. Run gate for Level 1

Each step needs my yes. Nothing on this list has run yet.

| # | Step | Changes | Undo | Risk |
|---|---|---|---|---|
| 1 | `brew trust docker/tap`, `brew install docker/tap/sbx` | Trusts Docker's tap, installs `sbx` | `brew uninstall sbx`, untrust the tap | R5 |
| 2 | `sbx login` | Docker account session on this Mac | `sbx logout` (verify) | Low |
| 3 | `sbx settings set ssh.agentForwardingEnabled false`, `sbx settings set browser.enabled false`, `sbx daemon restart` | Global: no SSH agent in any sandbox, and no sandbox can open URLs in my host browser | `sbx settings unset <key>` | Closes R4, and an R2 exfiltration path that bypasses the network policy |
| 4 | `sbx policy init deny-all` (the Locked Down preset. v0.53.0 offers `allow-all`, `balanced`, `deny-all`), then `sbx policy allow network openrouter.ai` | Global network policy | `sbx policy` reset | Closes R2 |
| 5 | OpenRouter: new lab key with a daily limit. Account privacy: deny training, ZDR where offered | Account settings | Delete key, revert settings | Closes R3, narrows R1 |
| 6 | `sbx secret set openrouter`, then paste the key at the hidden prompt. Never `-t` (shell history). Check with masked output only: `sbx secret ls \| awk 'NR>1{print $1, $2}'` | Key in the macOS Keychain | `sbx secret rm openrouter` | Medium: `sbx` v0.53.0 accepts any string as the service name. A key typed in that position (`sbx secret set <key> --sandbox …`) is stored as a name, and `sbx secret ls` displays it. A key that is ever displayed gets revoked |
| 7 | In the target repo: `git ls-files --others --ignored --exclude-standard`, then tracked files with secret-like names (`.env`, `appsettings*.json`, `*.pem`, `*.pfx`) **and every past version of them** (`git log --follow`), printing only key names and value lengths | Nothing. Read-only | — | Checks R4. The clone carries the full history, so a secret removed in a later commit is still readable |
| 8 | `sbx create --clone --skills=off --name fleet-azure --deny-network registry.npmjs.org --deny-network api.anthropic.com --deny-network platform.claude.com -e OPENROUTER_API_KEY=proxy-managed docker.io/sbx/pi-kit@sha256:24a914ece97d30c04806befcae79e2aee4b4a3780d6f750cb39520a051fa6e36 .` (Pi is not a built-in agent in v0.53.0, the kit is the first argument. The kit adds allow rules for those three hosts, so they are denied per sandbox) | Creates the VM and clone | `sbx rm fleet-azure` (deletes unfetched work) | R2, R5: the kit pins its spec, not Pi. It runs `sbx/pi-image:latest`, rebuilt nightly |
| 9 | Inside: `ssh-add -l` must fail, `sbx policy check network github.com` must deny | Nothing | — | Verifies 3 and 4 |
| 10 | After: `sbx policy log`, `git fetch sandbox-fleet-azure`, `fleet-guard` on each branch, read the diff, only then check out | Refs under `sandbox-fleet-azure/` | `git remote remove`, delete the refs | R6, R9 |

## Summary

R6, code that runs on my Mac after review, is held by a host-side path guard between fetch and checkout, plus my reading of the diff. Every setup step has a command, an undo and a risk.

## Cautions

- **Search summaries carry part of the fleet lab notes:** the two `sbx` issues, the OpenRouter key limits, the ASI09 title. I read the Docker, OpenRouter and Claude Code pages through a fetch tool, not in full.
- **The guard checks paths, not content,** and its PowerShell twin is untested.
- **On a Windows work laptop** enabling Windows Hypervisor Platform needs an elevated prompt, which is IT's decision, and work data rules apply before anything else.
- **`sbx` changes fast.** The SSH setting arrived in a recent CLI version (search summary). I check `sbx version` and the settings page before the run.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Claude Code `-p` and SDK runs treat the folder as trusted, so committed project hooks run | **Agrees** | Search summary of [Claude Code hooks](https://code.claude.com/docs/en/hooks) and [permissions](https://code.claude.com/docs/en/permissions) | 2026-11-11 |
| 2 | ASI09 covers misplaced human trust in agent output | **Unverified** | Title not seen in the pages read | 2026-11-11 |
| 3 | `sbx` installs on macOS 14+ Apple silicon with `brew trust docker/tap` and `brew install docker/tap/sbx`, and on Windows 11 with `winget install -h Docker.sbx`. Docker Desktop is not needed | **Agrees** | [Docker Sandboxes install](https://docs.docker.com/ai/sandboxes/install/) | 2026-11-11 |
| 4 | In `sbx` v0.53.0 the defaults are `ssh.agentForwardingEnabled true`, `browser.enabled true`, `skills.defaultMode readonly`. Built-in agents are claude, codex, copilot, cursor, devin, docker-agent, droid, kiro, opencode, shell (no Pi). `--kit` takes mixins only. `create` has `--clone` and `--deny-network` | **Agrees** | `sbx settings ls`, `sbx create --help`, `sbx skills --help` on my Mac, read-only | 2026-11-11 |
| 5 | The `sbx` CLI and local sandboxes are free, including for commercial work. A free Docker account signs in. Cloud sandboxes are pay-as-you-go and organization governance is a paid subscription. When signed in, CLI telemetry includes the Docker username | **Agrees** | [Docker Sandboxes FAQ](https://docs.docker.com/ai/sandboxes/faq/), read via fetch | 2026-11-11 |
| 6 | After run gate steps 3 and 4: SSH forwarding and browser off, `deny-all` with one allow rule; `sbx policy check network` allows `openrouter.ai:443` and denies `api.deepseek.com`, `github.com`, `registry.npmjs.org`, `pastebin.com` | **Agrees** | `sbx settings get`, `sbx policy ls`, `sbx policy check` on my Mac | 2026-11-11 |
| 7 | `sbx secret set` takes the service as its first argument and does not check it against its 13 known services. `--sandbox` names a sandbox scope. The value stays masked in `sbx secret ls`, but a key given as the service name is shown in full | **Agrees** | `sbx secret set --help` and two runs on my Mac, checked with masked output | 2026-11-11 |
| 8 | `sbx/pi-kit` (digest `sha256:24a914ec…`, created 2026-10-26) is a `kind: sandbox` kit. It allows `api.anthropic.com`, `registry.npmjs.org` and `platform.claude.com:443`, declares only an Anthropic credential, and runs `docker.io/sbx/pi-image:latest`, rebuilt nightly | **Agrees** | The kit's manifest and YAML spec, read from Docker Hub without pulling | 2026-11-11 |
| 9 | In `fleet-azure` after creation: runs as `agent` (uid 1000), on `fleet/setup` in a private clone; the host source at `/run/sandbox/source` is read-only (write refused); `SSH_AUTH_SOCK` is set but `ssh-add -l` cannot reach an agent (exit 2); `OPENROUTER_API_KEY` and `ANTHROPIC_API_KEY` are 13-character placeholders; `GH_TOKEN` is a 40-character `gho_` sentinel containing `sbx` and `proxy` with no GitHub credential behind it; Pi is 1.5.2; per-sandbox checks allow only `openrouter.ai` | **Agrees** | `sbx exec` and `sbx policy check --sandbox` on my Mac, values masked | 2026-11-11 |
| 10 | The pilot repo's history holds one real-looking app-registration secret (2023). Its tenant ID differs from my current directory, and that directory no longer exists, so the secret cannot authenticate | **Agrees** | Comparison printing only same/different, and the Entra admin center on 2026-11-11 | 2026-11-11 |
| 11 | E1a: `pi -p` through `sbx exec` waits for stdin until it is closed (`</dev/null`). Pi 1.5.2 requests the model's maximum output (938,712 tokens for DeepSeek V4.1 Flash) unless `maxTokens` is set in `~/.pi/agent/models.json`, and OpenRouter then refuses with 402 against the key limit. With both fixed the call returned `pong`, and `sbx policy log` showed two requests, both to `openrouter.ai:443` | **Agrees** | Runs on my Mac, process inspection inside the sandbox, `sbx policy log`; [Pi models configuration](https://pi.dev/docs/latest/models-configuration.md) for `modelOverrides` and `maxTokens` | 2026-11-11 |
| 12 | Micro fleet run: `fleet-plan` wrote 3 one-file items and touched nothing else; its done-checks only tested that the old string was gone, which a deleted line also passes (R8), so I added a pure-replacement check before approval; 3 Pi workers ran in parallel in separate worktrees, each made 1 commit with 1 line added and 1 removed in its own file; on the host, `fleet-guard` passed all 3 and each change was only the repository name. The `sandbox-<name>` remote appeared in the host's git config only after the sandbox started; before that, fetching by its `127.0.0.1` URL worked. Network: only `openrouter.ai` | **Agrees** | Runs on my Mac (`run-pi-workers.sh`, `fleet-guard.sh`, `git diff`), `sbx policy log` | 2026-11-11 |
| 13 | Each sandbox start makes `sbx` re-create the `sandbox-<name>` remote on the host with a new port, which deletes the fetched `refs/remotes/sandbox-<name>/*`; the `refs/sandboxes/<name>/*` namespace keeps them. A read-only reviewer from another family (`openai/gpt-6-sol`, tools `read,grep,find,ls`) approved all 3 one-line branches, and they were pushed from the host with my GitHub login, never from the VM | **Agrees** | Runs on my Mac (`git for-each-ref`, `git config`, `git push`), the reviews in `.fleet/reviews/` | 2026-11-11 |

## Sources

- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/): isolation, local policy, credentials, settings, install; [sbx-releases issues](https://github.com/docker/sbx-releases/issues)
- [Claude Code docs](https://code.claude.com/docs/en/): hooks, permissions
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/), [OWASP LLM Top 10](https://genai.owasp.org/initiatives/top-10-for-llm-and-genai/)
- [Pi models configuration](https://pi.dev/docs/latest/models-configuration.md)
- My own reasoning: the R6 attack path through trusted-folder hooks and the run gate
