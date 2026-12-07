# 13. Anthropic and OpenAI both sandbox agent code with the OS and keep the sandbox network closed by default, and differ on reads, secrets and when a VM is needed

> I take Anthropic's hardened-container recipe and Codex's sandbox modes with approvals as my reference for Box 2 of note 12. Neither vendor calls its sandbox a complete boundary, and the docs I read disagree with each other in places.

Related: [12 Three nested isolations for agent code](12_Sandbox_Code_Mode.md) · [W2L3 20 Sandbox per tenant](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [W2L2 12 Sandbox for agent code](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md)

Source: Anthropic's Agent SDK secure-deployment guide, Claude Code sandboxing and security pages, the code execution tool page, OpenAI's Codex approvals and sandboxing pages, the Codex cloud pages and the code interpreter guide. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| OS sandbox | Restrictions the operating system applies to a process: macOS Seatbelt, Linux bubblewrap (namespaces) with seccomp (a system-call filter) | Sandbox runtime | A VM |
| Container | A process group with its own filesystem and network view, sharing the host kernel | Docker container | A VM |
| gVisor | A user-space kernel that intercepts system calls | Application kernel | A syscall filter |
| VM, microVM | A guest with its own kernel on virtualised hardware. Firecracker builds small ones | Virtual machine | A container |
| Sandbox mode | Codex's setting for what a command may touch: read-only, workspace-write, danger-full-access | Permission level | An approval policy |
| Approval policy | When Codex or Claude Code asks a human before leaving the sandbox | Permission prompt | A sandbox mode |
| tmpfs | A memory-backed scratch filesystem, wiped when the container ends | Scratch space | A mounted volume |
| Credential proxy | A proxy outside the boundary that adds the real key, so the agent holds a placeholder or nothing | Secret injection | A secret manager |

## 1. The problem

Anthropic and OpenAI run agent code every day. **What do they do and recommend for execution isolation, and what do I take for Box 2?**

## 2. Where each product sits

```mermaid
flowchart LR
    subgraph L["Wall strength, low to high (Anthropic Agent SDK guide)"]
        direction LR
        S["OS sandbox: shares the host kernel, very low overhead"] --> C["Container: setup dependent"] --> G["gVisor: user-space kernel, medium to high overhead"] --> V["VM, Firecracker: high overhead, no outside NIC"]
    end
    A["Claude Code sandbox, Codex local"] -.-> S
    B["Claude code execution tool (technology not stated)"] -.-> C
    D["Codex cloud task, OpenAI code interpreter (called a VM)"] -.-> V
```

| Product | Wall and scope | Defaults |
|---|---|---|
| Claude Code sandbox | Seatbelt on macOS, bubblewrap on Linux and WSL2, none on native Windows. Shell commands only: file tools, hooks and local MCP servers run outside | Off until enabled. Once enabled: writes to the working directory and temp, no direct network route, an allowlist that starts empty. Reads: "most of the machine", credential files included |
| Claude Agent SDK guide | A table: OS sandbox "Good", containers "setup dependent", gVisor and VMs "Excellent (with correct setup)". "VMs aren't automatically 'more secure'" than gVisor | `--network none` plus a proxy socket in the recipe below |
| Claude code execution tool | "A secure, sandboxed container", new per request unless an id is passed back | No internet access |
| Codex local | Seatbelt on macOS, bubblewrap with seccomp on Linux, MXC on Windows (per-OS wall: verify before presenting). Modes read-only, workspace-write, danger-full-access ("not recommended") | Network off. `.git`, `.agents`, `.codex` and `.aws` are write-protected inside writable roots. `on-request` asks before leaving the sandbox (verify before presenting) |
| Codex cloud | Each task runs in a VM. The legacy page: secrets removed before the agent phase. The current page: a proxy swaps placeholders for real values | Agent internet off by default (legacy page) |
| OpenAI code interpreter | "A fully sandboxed virtual machine", memory 1 to 64 GB, expires after 20 minutes idle | Network default not stated |

## 3. Where they agree and where they differ

- **Agree:** once sandboxed, the network is off or goes through a proxy, writes stay in a workspace, and leaving the sandbox needs a human or a policy.
- **Credentials depend on the control, not on the vendor.** A credential proxy keeps the real key away from the agent (the Agent SDK guide, the Codex cloud current page). The Codex cloud legacy page removes secrets before the agent phase. The Claude Code sandbox reads credential files by default unless I add a read block. Codex protects `.aws` against writes, which does not stop reads.
- **Agree on the limits:** Anthropic says sandboxing "is not a complete isolation boundary". The Codex page says to use caution when enabling network access.
- **Differ on reads:** Claude Code's default read scope is wide, so I add a read block or a container. The Codex read scope is not stated in the pages I read.
- **Differ on the wall:** Anthropic says to run the whole Claude Code process in a container, VM or the sandbox runtime for one boundary. OpenAI runs its cloud tasks in VMs.
- **Differ on secrets:** the Codex legacy and current pages contradict each other, and I could not tell which one applies.

## 4. Anthropic's hardened container recipe

```text
docker run --cap-drop ALL --security-opt no-new-privileges
  --security-opt seccomp=<profile> --read-only
  --tmpfs /tmp:rw,noexec,nosuid,size=100m
  --network none --memory 2g --cpus 2 --pids-limit 600
  --user 1000:1000 -v <code>:/workspace:ro
  (plus a read-only proxy.sock mount)
```

The guide adds: do not mount `~/.ssh`, `~/.aws` or `~/.config`, and read-only code mounts can still expose `.env` or kube config files. It matches the OWASP and Kubernetes controls in note 12.

## 5. What I take for Box 2 (my choices)

| Need | I take |
|---|---|
| Script-only Code Mode | An OS-level or isolate wall and no shell |
| One trusted user | The recipe above, with a read block for credential paths |
| Many tenants or hostile code | gVisor or a microVM per tenant. gVisor has a cost: the guide says file I/O can be up to 10 to 200 times slower for heavy open and close patterns |
| Leaving the wall | An approval step, as in Codex `on-request` or Claude Code's prompts |

## Summary

- Both vendors use an OS sandbox with the network closed (Claude Code only once the sandbox is enabled) and approvals, and neither presents the sandbox as a complete answer.
- I use the Anthropic recipe for containers and a VM or gVisor for hostile multi-tenant code.

## Open questions

- Does the Codex cloud proxy-secret page replace the legacy page, or do both apply?
- Which isolation level does my own deployment need once the tenant model is fixed?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The isolation table, the container flags, the proxy pattern, the VM and gVisor remarks | **Agrees**, page read, no date shown | [Agent SDK secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment) | 2026-12-07 |
| 2 | Claude Code sandbox scope, defaults and what runs outside it | **Agrees** for the first 40k characters. The "not a complete boundary" line is from a summary | [Sandboxing](https://code.claude.com/docs/en/sandboxing) | 2026-12-07 |
| 3 | Claude Code starts read-only and asks first. A Bash command you approve can write anywhere your account can | **Agrees** | [Security](https://code.claude.com/docs/en/security) | 2026-12-07 |
| 4 | The code execution tool: sandboxed container, no internet. Limits and expiry | **Agrees** for the first two. Limits **unverified**, summary | [Code execution tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool) | 2026-12-07 |
| 5 | Codex sandbox modes, network off by default, protected paths are read-only (write protection; the page does not say reads are blocked) | **Agrees** | [Approvals and security](https://learn.chatgpt.com/codex/agent-approvals-security) | 2026-12-07 |
| 5b | Codex per-OS wall and the `on-request` approval policy | **Unverified**: page summary. The two Codex pages differ on Landlock | [Sandboxing](https://learn.chatgpt.com/codex/sandboxing) | 2026-12-07 |
| 6 | Codex cloud: a VM per task, secrets removed before the agent phase (legacy), proxy placeholders (current) | **Legacy page agrees**, current page is a summary. The two conflict | [Legacy](https://learn.chatgpt.com/docs/environments/cloud-environment), [Current](https://learn.chatgpt.com/codex/environments/cloud-environments) | 2026-12-07 |
| 7 | Code interpreter: a sandboxed VM, 1 to 64 GB, 20 minutes idle | **Agrees** | [Code interpreter](https://developers.openai.com/api/docs/guides/tools-code-interpreter) | 2026-12-07 |
| 8 | What I take for Box 2 | **Unverified**: my choices | none | 2026-12-07 |

## Sources

- The pages in the table. My own reasoning: the product placement on the strength ladder and the choices in section 5.
