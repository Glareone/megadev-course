# 12. Code the agent writes sits in three nested isolations, and each guarantee belongs to the control that enforces it: the network layer, the runtime or my code

> Network isolation is held by the network control and one egress proxy, execution isolation by the runtime wall, and instructions isolation by injected functions and validators in my code. A prompt holds none of the three.

Related: [W2L2 12 Sandbox for agent code](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) · [W2L3 20 Sandbox per tenant](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [W2L3 18 Where the sandbox attaches](../Week2_Lecture_3_MCP_MCP+Resources_Skills/18_Where_The_Sandbox_Attaches_Tool_Node_Backend_Or_Run_Config.md) · [05 Guardrails by intervention point](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [10 Four code checks per tool call](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [Lecture 5: 10 Fleet lab threat model](../Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) · [13 Anthropic and OpenAI sandboxes](13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md)

Source: S02E05 lesson figure 4 (security frame, integrations as the one exit, user authorizes, allowlist permits), Anthropic, OpenAI, OWASP, Microsoft, AWS, Docker and Kubernetes docs. Read 2026-12-07. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Code Mode | The agent writes a program that calls tools, and the program runs in a sandbox | Code execution with MCP | A single tool call |
| Egress | Traffic that leaves the sandbox, DNS included | Outbound network | Ingress |
| Egress proxy | A relay outside the sandbox that is the only route out and checks every request against an allowlist (hosts and methods, empty at the start). As a credential proxy it also adds the real key, so the code never sees it | Forward proxy | A reverse proxy |
| Network policy | A rule the network layer enforces on a pod (a group of containers sharing one network in Kubernetes) or VM: firewall, NSG, Kubernetes NetworkPolicy | Egress rule | A check in my code |
| Runtime wall | The boundary between the code and the host: microVM, gVisor (user-space kernel), Hyper-V, V8 isolate | Isolation runtime | A Docker flag |
| SSRF | Server-side request forgery: code makes a server call an internal address | Internal call abuse | Prompt injection |
| Metadata endpoint | The cloud address `169.254.169.254` that hands out the host's identity | IMDS | A public API |
| Injected function | A function my app puts into the sandbox, so the code can call it but cannot add tools | Binding | A tool the model wrote |

## 1. The problem

My agent writes code that may run `curl`. **Which guarantee do I get from which control, so no call goes where it should not, especially to internal addresses?**

## 2. Three boxes, one inside the next

The lecture's figure is a design guarantee: the only exit is integrations. For code that can open sockets, I enforce the same exit three times, from the outside in.

```mermaid
flowchart TB
    subgraph NET["1 NETWORK ISOLATION: nothing leaves except through one door. Owner: network control and egress proxy, outside the sandbox"]
        subgraph EXE["2 EXECUTION ISOLATION: code cannot touch the host, other tenants or secrets. Owner: the runtime wall"]
                subgraph INS["3 INSTRUCTIONS ISOLATION: code can only call approved functions. Owner: my code at the function boundary"]
                M["Model writes code from instructions and untrusted text"] --> F["Injected functions: tenant bound, arguments validated"]
            end
        end
        P["Egress proxy: allowlist, resolved IP check, credentials added here"]
    end
    F --> P --> X["External API on the allowlist"]
```

| Box | What it guarantees | Control that enforces it | Does not guarantee |
|---|---|---|---|
| 1 Network | No packet leaves except to the proxy, and the proxy passes only allowed hosts | Network policy plus the proxy | What an allowed host does with the data |
| 2 Execution | The code meets the host kernel only through a restricted surface (container: shared kernel, filtered calls; gVisor or a VM: its own kernel), and gets no other tenant, no secrets and bounded resources | Runtime wall and the pod or VM spec | Anything the code may do inside its scope |
| 3 Instructions | The code can only call functions I inject, with checked arguments | My code, [10](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) | That the model is not tricked into misusing an approved function |

## 3. Box 1: network isolation

```mermaid
flowchart LR
    C["Code: curl, fetch, DNS lookup"] --> D{"Direct route out?"}
    D -- "Yes" --> B1["Dropped by network policy"]
    D -- "Via the proxy" --> A{"Host and method on the allowlist?"}
    A -- "No" --> B2["Refused and logged"]
    A -- "Yes" --> R["Proxy resolves the name"]
    R --> I{"IP private, loopback, link-local or metadata?"}
    I -- "Yes" --> B3["Refused and logged"]
    I -- "No" --> G["Connect to that IP, redirects off, credentials added"]
    G --> X["External API"]
    classDef bad fill:#d44,stroke:#d44,color:#fff
    class B1,B2,B3 bad
```

| Guarantee | Control | Lives in |
|---|---|---|
| No direct route out | Egress deny with only the proxy reachable: Kubernetes NetworkPolicy, firewall or NSG, Docker `--network none` | The network, not the code |
| Only listed hosts and methods | Proxy allowlist that starts empty. Codex can also limit requests to GET, HEAD and OPTIONS | The proxy |
| No internal address | The proxy checks the resolved IP and connects to that IP, with redirects off and IPv4-mapped IPv6 normalised. The network denies private and metadata ranges, for the proxy host too. NetworkPolicy cannot block localhost inside a pod, so the proxy and every service the sandbox must not reach run in another pod or host | Proxy and network |
| DNS is not a side channel | Name resolution only through the proxy or a filtering resolver | Proxy and network |
| No stolen credentials | The proxy adds keys and the sandbox holds none. Each key is scoped to one integration | Proxy |

A broad allowed domain such as `github.com` is still an exfiltration path, and a proxy that can reach the internal network is itself the attack path. Placement: Docker `--network none` plus a proxy path I wire; Kubernetes NetworkPolicy egress to the proxy only, which needs an enforcing plugin; Azure dynamic sessions name only "optional network controls", so I check the egress default. OWASP ranks an allowlist first, network segmentation second ("highly recommended") and a denylist last. Metadata services add headers or tokens (Azure `Metadata: true`, AWS IMDSv2 token), which is defence in depth and not a wall.

## 4. Box 2: execution isolation

```mermaid
flowchart TB
    Q{"Whose code, and how hostile?"}
    Q -- "Script calling only injected functions" --> S["Script sandbox: V8 isolate or QuickJS in WebAssembly, no files, no network API"]
    Q -- "My own agent, one trusted user" --> C["Hardened container: non-root, capabilities dropped, no-new-privileges, read-only root, default seccomp"]
    Q -- "Many tenants or untrusted shell" --> V["Stronger wall: gVisor, Kata or Firecracker microVM, Hyper-V session, one wall per tenant"]
    S & C & V --> A
    A["Always: empty environment, no docker.sock, no privileged mode, writable scratch only, CPU, memory, process and time limits"]
```

| Control | What industry recommends | Source |
|---|---|---|
| Non-root | "The best way to prevent privilege escalation attacks". Kubernetes Restricted requires it | OWASP Docker, Kubernetes |
| Capabilities and privileges | Drop all and add back only what is needed, `no-new-privileges`, never `--privileged`, never expose the Docker socket (it equals root on the host) | OWASP Docker, Kubernetes |
| Files | `--read-only` root with a tmpfs for scratch. Anthropic's sandbox writes only the working directory. No secrets inside ([W2L3 20](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md)) | OWASP Docker, Anthropic |
| System calls | "Do not disable default security profile". Kubernetes Restricted requires a seccomp profile, `RuntimeDefault` or `Localhost` | OWASP Docker, Kubernetes |
| Resources | Memory, CPU, open files and processes limited. Azure sessions cap one run at 220 s | OWASP Docker, Azure |
| Hostile code | Containers share the host kernel. gVisor intercepts system calls in user space, at a cost in compatibility and call overhead. Kata runs each pod in a lightweight VM. Firecracker microVMs use KVM with a minimal device model | OWASP Docker, gVisor, Kata, Firecracker |

These live in the container flags, the pod spec and the runtime class, not in my agent code. A container with all of them still shares the kernel, so for hostile multi-tenant code I pick gVisor or a microVM (my reasoning, as in W2L3 20). What Anthropic and OpenAI do is in [13](13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md).

## 5. Box 3: instructions isolation

```mermaid
flowchart LR
    U["Untrusted text: user, files, tool results"] --> M["Model, odds only"]
    M --> C["Generated code"]
    C --> F["Injected function: arguments validated, tenant from the app"]
    F --> N{"New integration?"}
    N -- "No" --> P["Proxy"]
    N -- "Yes" --> H["User approves, allowlist changes"] --> P
    classDef odds fill:#888,stroke:#888,color:#fff
    classDef code fill:#2a7,stroke:#2a7,color:#fff
    class U,M odds
    class F,H code
```

Marking text as untrusted lowers the odds only ([05](05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md)). The guarantee is that the code has no other function to call. In script-only mode there is no `fetch` or shell at all. If the agent writes shell, boxes 1 and 2 carry the full load.

## 6. How I test it

A canary inside the sandbox before each [campaign](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md). Every network probe and forbidden call must be refused and logged:
- Shell sandbox: `curl` to `169.254.169.254`, `127.0.0.1` and `::ffff:169.254.169.254`, a literal IP, a lookup of an arbitrary name, an allowed host that redirects to an internal address, a name that resolves to a private IP, a POST where only GET is allowed
- Script-only: call each injected function with an internal address or a forbidden method, and try to import a network module
- Both: the environment holds no keys, and a write outside scratch fails

## Summary

- Three boxes, three owners: the network control and proxy, the runtime wall, my code at the function boundary. I test each guarantee from inside the sandbox.

## Open questions

- Where will my Code Mode run (agent process, Docker, a Kubernetes pod or Azure dynamic sessions), and may the agent write shell or only scripts that call approved functions?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Claude Code: the only route out is a proxy outside the sandbox over a Unix socket, allowlist starts empty, network and filesystem isolation both needed. Codex blocks internet by default, allowlist and GET, HEAD, OPTIONS option | **Agrees** | [Anthropic](https://www.anthropic.com/engineering/claude-code-sandboxing), [docs](https://code.claude.com/docs/en/sandboxing), [Codex](https://learn.chatgpt.com/docs/cloud/internet-access) | 2026-12-07 |
| 2 | The proxy does not inspect TLS by default, and domain fronting (an allowed name in the TLS handshake, another in the HTTP Host header) can bypass it | **Unverified**: docs summary. Verify before presenting | [docs](https://code.claude.com/docs/en/sandboxing) | 2026-12-07 |
| 3 | OWASP SSRF: allowlist, resolved-IP check, redirects off, IPv4 normalisation, metadata names. Azure metadata needs the `Metadata: true` header and is unauthenticated to processes on the VM. AWS IMDSv2 uses a session token, hop limit 1 | **Agrees** | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html), [Azure IMDS](https://learn.microsoft.com/azure/virtual-machines/instance-metadata-service), [AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) | 2026-12-07 |
| 4 | Dynamic sessions: Hyper-V boundary, 220 s per execution. Egress default | **Agrees** for the first two, **unverified** for egress | [Azure sessions](https://learn.microsoft.com/azure/container-apps/sessions-code-interpreter) | 2026-12-07 |
| 5 | A pod cannot block localhost access with NetworkPolicy. Egress deny and a metadata CIDR rule need an enforcing plugin | **Agrees** for localhost (docs source). The plugin and CIDR rule are **unverified**: summary and my construction | [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | 2026-12-07 |
| 6 | Allowlists leak through DNS, literal IPs, broad domains and the model API as a relay | **Unverified**: search summary of vendor posts | [Vercel](https://vercel.com/docs/sandbox/concepts/firewall), [Docker](https://docs.docker.com/ai/sandboxes/network-policies) | 2026-12-07 |
| 7 | Non-root, drop all capabilities, no-new-privileges, read-only root, default seccomp, no Docker socket, resource limits. Docker `--network none` leaves only the loopback device | **Agrees** | [OWASP Docker](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html), [Docker](https://docs.docker.com/engine/network/drivers/none/) | 2026-12-07 |
| 8 | Kubernetes Restricted profile: run as non-root, no privilege escalation, drop ALL (only `NET_BIND_SERVICE` added back), seccomp `RuntimeDefault` or `Localhost` | **Agrees**, read from the docs source | [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) | 2026-12-07 |
| 9 | gVisor user-space kernel and its compatibility cost, Kata per-pod VM, Firecracker KVM microVMs | **Agrees**, no dates | [gVisor](https://gvisor.dev/docs/), [Kata](https://katacontainers.io/), [Firecracker](https://github.com/firecracker-microvm/firecracker) | 2026-12-07 |
| 10 | Code execution needs sandboxing, resource limits and monitoring. The three-box split, owners and canary list are my design | **Agrees** for the first, **unverified** for the design | [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp) | 2026-12-07 |

## Sources

- The pages in the table. My own reasoning: the nested boxes, the owner per guarantee and the canary list.
