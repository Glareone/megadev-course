# Get back to the Code Mode sandbox

Date: 2026-12-07
Topic: Notes 12 and 13. Code the agent writes sits in three nested isolations (network, execution, instructions), each guarantee has an owner (network control and egress proxy, runtime wall, my code), and Anthropic and OpenAI both start from an OS sandbox with its network closed
Lecture: S02E05 Agent Reliability, part "Guardrails" (the security frame where integrations are the only exit)

Related: [W2L5 12 Sandbox for Code Mode](../Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md) · [W2L5 13 Anthropic and OpenAI sandboxes](../Week2_Lecture_5_Agent_Reliability/13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md) · [W2L3 20 Sandbox per tenant](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [W2L2 12 Sandbox for agent code](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) · [W2L5 05 Guardrails by intervention point](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [Reminders index](README.md)

I want to come back to this and run the canary list from note 12 inside the sandbox I will really use. From inside it I try `curl` to the metadata address, to loopback and to a mapped IPv6 address, an allowed host that redirects to an internal address, a name that resolves to a private IP, an arbitrary DNS lookup, a POST where only GET is allowed, a write outside scratch. Each call must be refused and logged, and the environment must hold no keys. In script-only mode the probes go through each injected function and an attempt to import a network module. I also decide where Code Mode runs (agent process, Docker, a pod or Azure dynamic sessions), whether the agent may write shell or only scripts that call approved functions, and which control carries the egress rule in that placement.

```mermaid
flowchart LR
    P["Pick the placement"] --> N["Wire egress: network policy and proxy"]
    N --> C["Run the canary list from inside"]
    C --> D{"Every call refused and logged?"}
    D -- "Yes" --> G["Run the campaign"]
    D -- "No" --> F["Fix the control that owns that guarantee"]
    F --> C
    style D fill:#d44,stroke:#d44,color:#fff
```

Who uses these approaches:

| Approach | Who uses it | Evidence |
|---|---|---|
| OS sandbox, proxy-only network, allowlist that starts empty | Claude Code (Seatbelt, bubblewrap) | Anthropic docs and engineering post |
| Hardened container flags, `--network none`, credential proxy | Anthropic's Agent SDK guide, matching the OWASP Docker cheat sheet | Vendor guide, OWASP |
| Network off by default, domain allowlist, GET, HEAD and OPTIONS only | OpenAI Codex | Codex pages, partly summaries |
| A VM per task | Codex cloud, OpenAI code interpreter, Azure dynamic sessions (Hyper-V) | Vendor docs |
| Script-only wall with no network API | Cloudflare Code Mode (V8 isolate), Pi codemode (QuickJS) | [W2L2 12](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) |
| Egress firewall by domain | Docker Sandboxes, Vercel Sandbox | Search summary, unverified |

How well founded it is:

- Network off with one proxy door agrees across Anthropic, OpenAI and OWASP SSRF (allowlist first, network segmentation second). The evidence is vendor documentation and a cheat sheet. I read no independent measurement of escape rates.
- Anthropic says sandboxing is not a complete boundary (from a summary). No vendor claims proof.
- Domain fronting, DNS and broad allowed domains as leaks come from a docs summary and a search summary, unverified.
- The three-box split, the owner per guarantee and the canary list are my design.

Links to check when I get back:

| Link | What to check |
|---|---|
| [Azure Container Apps dynamic sessions](https://learn.microsoft.com/azure/container-apps/sessions) | The egress default and the setting behind "optional network controls" |
| [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | An egress rule with `ipBlock` and `except` for the metadata address, and the enforcing-plugin caveat, read verbatim |
| [Claude Code sandboxing](https://code.claude.com/docs/en/sandboxing) | The TLS inspection and domain fronting limits, and the "not a complete boundary" line, read verbatim |
| [Codex approvals and security](https://learn.chatgpt.com/codex/agent-approvals-security), [Codex cloud](https://learn.chatgpt.com/codex/environments/cloud-environments) | The sandbox modes, read scope, Landlock, and which secrets page applies |
| [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) | The Restricted profile, read verbatim |
| [Docker network create](https://docs.docker.com/reference/cli/docker/network/create/) | What `--internal` does |

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L5 12 Sandbox for Code Mode](../Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md) | The three boxes, the request-flow diagram, the Box 2 decision diagram, the canary list |
| [W2L5 13 Anthropic and OpenAI sandboxes](../Week2_Lecture_5_Agent_Reliability/13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md) | The vendor table, where they agree and differ, the container recipe |
| [W2L3 20 Sandbox per tenant](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) | The wall ladder, default-deny egress, the tenant-bound bridge |
| [W2L2 12 Sandbox for agent code](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) | Three walls, Pi codemode, search and execute |
| [W2L5 05 Guardrails by intervention point](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Egress and the render point |

Open: which placement I use, and whether the agent may write shell.
