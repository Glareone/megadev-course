# 14. Four risks decide whether the lab is safe to start, and one of them has no mechanism

> Prompt injection, cost abuse and most of secret exposure close with mechanisms. Code and text leaving for a model provider does not, so the lab takes public repos only.

Related: [10 Threat model](10_Fleet_Lab_Threat_Model.md) · [15 Run gate](15_Run_Gate_And_Remaining_Fleet_Risks.md) · [Lecture 2: 9 Tools and prompt injection](../Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md)

Source: Docker Sandboxes docs, OpenRouter docs, DeepSeek's privacy policy and search summaries, all checked on 2026-11-11. See [Fact-check](#fact-check).

## 1. The problem

[Note 10](10_Fleet_Lab_Threat_Model.md) defines three zones: **alone**, **with me** and **never**. This note puts the actions behind the four heaviest risks into them.

## Scope

```mermaid
flowchart LR
    subgraph IN["Discussed here"]
        i1["Data to the provider"] ~~~ i2["Prompt injection"] ~~~ i3["Cost abuse"] ~~~ i4["Secrets in the repo"]
    end
    subgraph OUT["Out of scope, see links"]
        o1["Zones and assets"] ~~~ o2["R5 to R9 and run gate"] ~~~ o3["Hooks"] ~~~ o4["Prompt injection"]
    end
    IN -.-> OUT
    style IN fill:none,stroke:#2a7
    style OUT fill:none,stroke:#888,stroke-dasharray:4
```

Out of scope here: [Zones and assets](10_Fleet_Lab_Threat_Model.md) · [R5 to R9 and run gate](15_Run_Gate_And_Remaining_Fleet_Risks.md) · [Hooks](../Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md) · [Prompt injection](../Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md).

## 2. The three zones for R1 to R4

These four risks decide whether the lab is safe to start. Each cell says what the mechanism is, or says plainly that only I am the control.

### R1. Code and text leave for a model provider

| Zone | Actions | Enforced by |
|---|---|---|
| A: alone | Send public-repo content to the model chosen for the run | OpenRouter account privacy settings: deny providers that may train, ZDR where offered, allowed-provider list as a ceiling |
| B: with me | Choose the target repo and its data class. Choose model and provider. Run direct DeepSeek | **Only me.** Nothing technical stops content in the VM from going to the model. That is the model's job |
| C: never | Confidential or Aras code reaches any fleet model | **Not enforceable by a mechanism in this lab.** The only real control is keeping that code out of the VM: no mount, no clone. Policy: public repos only |

DeepSeek's own [privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) (updated 2026-02-10) says it collects, processes and stores personal data in the People's Republic of China, uses inputs to train its models with an opt-out by email to privacy@deepseek.com, and keeps inputs while the account is active. So the direct DeepSeek route is for public content only, and I send the opt-out before the comparison run. Through OpenRouter, the request-level fields `data_collection: "deny"` and `zdr: true` exist, and the account-wide settings apply whatever client sends the request, so I set them in the account and do not rely on Pi to send them ([OpenRouter provider selection](https://openrouter.ai/docs/guides/routing/provider-selection)). If no ZDR endpoint serves the model, requests fail, which is the safe failure.

### R2. Prompt injection steers the agent (OWASP ASI01 Agent Goal Hijack)

| Zone | Actions | Enforced by |
|---|---|---|
| A: alone | Read any file in the clone, run commands in the VM, reach allowlisted hosts | VM boundary, allowlist |
| B: with me | Any request to a host no rule covers | `sbx` holds unmatched requests for approval under both presets. I answer with `sbx policy approval respond` |
| C: never | Reach any other host. Write to GitHub. Touch my host | **Locked Down** preset plus one allow rule (`openrouter.ai`), deny rules win over allow rules. No GitHub credential in the VM |

Balanced allows whole categories (code hosts, package managers, cloud services) ([Docker local policy](https://docs.docker.com/ai/sandboxes/governance/local/)). Each one is a possible exfiltration channel for an injected agent. Locked Down gives no baseline, so I add only what a run needs and read `sbx policy log` after it.

### R3. Cost abuse with my key (OWASP LLM10:2025 Unbounded Consumption)

| Zone | Actions | Enforced by |
|---|---|---|
| A: alone | Spend up to the cap of a lab-only key | OpenRouter per-key limit with a daily reset. Requests over it get rejected ([key limits](https://openrouter.ai/docs/guides/best-practices/capping-shared-agent-keys)) |
| B: with me | Raise the cap, add a key, raise `MAX` workers | Only me, in the OpenRouter dashboard |
| C: never | Spend beyond the cap. Use my main key | Separate key, cap on it. BYOK spend is outside the cap by default, so no BYOK in the lab |

### R4. Secrets in the repo reach the agent (OWASP ASI03 Identity and Privilege Abuse)

| Zone | Actions | Enforced by |
|---|---|---|
| A: alone | Read everything in the mounted repo, **git-ignored files included** | Nothing. Clone mode guards against change, not inspection |
| B: with me | Start a sandbox on a repo | A pre-run check that lists ignored and untracked files: `git ls-files --others --ignored --exclude-standard` must show nothing secret |
| C: never | Read host files outside the repo, host env vars, the real API key, my SSH agent | VM and no other mount. Proxy injects the key on the host side. `sbx settings set ssh.agentForwardingEnabled false` and `sbx daemon restart` |

**Which folders a sandbox gets** is decided by mount rules. Without a paid organization policy, the local defaults `default-fs-read-allow-all` and `default-fs-write-allow-all` allow any host path, and the CLI cannot change them ([Docker filesystem policies](https://docs.docker.com/ai/sandboxes/governance/access-controls/filesystem/)). So the only control is the path I pass to `sbx create`. A host-side orchestrator must take that path from a fixed wrapper script, never from an agent. Mount decisions are not in `sbx policy log`, so I record the path per sandbox myself.

SSH forwarding is the default ([Docker settings](https://docs.docker.com/ai/sandboxes/configuration/settings/)), and `sbx settings ls` on my Mac (v0.53.0) shows `ssh.agentForwardingEnabled true`. The same list shows `browser.enabled true`: a sandboxed process can open a URL in my host browser, and that request leaves through the browser, outside the sandbox network policy. Both go off in step 3 of the [run gate](15_Run_Gate_And_Remaining_Fleet_Risks.md#3-run-gate-for-level-1). An open issue reports forwarding while `SSH_AUTH_SOCK` was unset ([sbx #115](https://github.com/docker/sbx-releases/issues/115)), so after turning it off I check inside the sandbox that `ssh-add -l` finds no agent.

## Summary

R2, R3 and most of R4 close with mechanisms: a Locked Down network, a capped lab key and SSH forwarding off. R1 cannot close by mechanism, so public repos only.

## Open questions

- Does OpenRouter offer a ZDR endpoint for DeepSeek V4.1 Flash, or does `zdr` make the model unusable?
- Mountless mode keeps even ignored files away from the agent. Can I get branches back from a mountless sandbox without giving it a GitHub credential?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | SSH agent forwarding is on by default and any process in the sandbox can ask it to sign | **Agrees** | Same page; [Docker settings](https://docs.docker.com/ai/sandboxes/configuration/settings/) | 2026-11-11 |
| 2 | `sbx settings set ssh.agentForwardingEnabled false` then `sbx daemon restart` turns it off, globally | **Agrees** | Search summary of the settings page and [sbx #305](https://github.com/docker/sbx-releases/issues/305) | 2026-11-11 |
| 3 | Forwarding was reported with `SSH_AUTH_SOCK` unset | **Unverified** | [sbx #115](https://github.com/docker/sbx-releases/issues/115), search summary, fix status unknown | 2026-11-11 |
| 4 | Balanced allows categories (AI APIs, package managers, code hosts, cloud). Locked Down has no baseline. Unmatched requests wait for approval. Deny wins over allow. `sbx policy log` shows traffic | **Agrees** | [Docker local policy](https://docs.docker.com/ai/sandboxes/governance/local/) and a search summary of the network-rules and approvals pages | 2026-11-11 |
| 5 | OpenRouter supports `data_collection`, `zdr`, `only`, `ignore` per request, and account-wide privacy settings | **Agrees** | [OpenRouter provider selection](https://openrouter.ai/docs/guides/routing/provider-selection) | 2026-11-11 |
| 6 | OpenRouter keys take a credit limit with daily, weekly or monthly reset. BYOK is excluded by default | **Agrees** | Search summary of [OpenRouter key docs](https://openrouter.ai/docs/guides/best-practices/capping-shared-agent-keys) | 2026-11-11 |
| 7 | DeepSeek stores data in the PRC, trains on inputs with an opt-out by email, keeps inputs while the account is active | **Agrees** | [DeepSeek privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html), last update 2026-02-10, read via fetch | 2026-11-11 |
| 8 | OWASP Top 10 for Agentic Applications: ASI01 Goal Hijack, ASI02 Tool Misuse, ASI03 Identity and Privilege Abuse, ASI04 Supply Chain, ASI05 Unexpected Code Execution | **Agrees** | [OWASP release, 2025-12-09](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/), search summary | 2026-11-11 |
| 9 | LLM10:2025 is Unbounded Consumption. A 2026 LLM list exists | **Agrees** | [OWASP LLM10:2025](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/), [OWASP LLM Top 10 page](https://genai.owasp.org/initiatives/top-10-for-llm-and-genai/) | 2026-11-11 |
| 10 | Local mount rules allow read and write on all host paths by default, only organization policy narrows them, they do not limit reads inside a mount, and mount decisions are not logged | **Agrees** | `sbx policy inspect local-policy` on my Mac; search summary of [Docker filesystem policies](https://docs.docker.com/ai/sandboxes/governance/access-controls/filesystem/) and [monitoring](https://docs.docker.com/ai/sandboxes/governance/monitor-and-enforce/monitoring/) | 2026-11-11 |

## Sources

- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/): isolation, local policy, credentials, settings, install; [sbx-releases issues](https://github.com/docker/sbx-releases/issues)
- [OpenRouter docs](https://openrouter.ai/docs): provider selection, data policies, key limits
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/), [OWASP LLM Top 10](https://genai.owasp.org/initiatives/top-10-for-llm-and-genai/)
- My own reasoning: the zone tables
