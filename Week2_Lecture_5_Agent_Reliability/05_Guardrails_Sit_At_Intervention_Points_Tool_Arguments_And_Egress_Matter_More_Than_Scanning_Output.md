# 05. Guardrails sit at intervention points: I bind tool arguments and egress in code, keep cheap code checks on output, and drop duplicate harm scans

> A model-side scan only changes the odds, so the controls that hold are the ones code enforces: who the tool acts for, which links leave, and what one session may combine.

Related: [10 Four code checks](10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) · [11 Pydantic](11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md) · [06 Keeping users on topic](06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md) · [02 Jev as a hosted model](02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md) · [L2 9 Tools and prompt injection](../Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md) · [W2L2 17 Automated red teaming](../Week2_Lecture_2_Building_an_Agent/17_Auto_Penetration_Testing_Of_My_Agent.md) · [W2L3 10 Instruction hierarchy](../Week2_Lecture_3_MCP_MCP+Resources_Skills/10_Sys_Prompt_vs_Skills_Content_And_Threats.md) · [W2L3 20 Sandbox per tenant](../Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md) · [W2L1 14 Tool approval](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) · [07 Strategy for a change comparison](07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md) · [08 Campaign stages](08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md) · [W2L2 06 Workflow vs LangGraph](../Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md) · [12 Three nested isolations](12_Sandbox_Code_Mode.md) · [13 Anthropic and OpenAI sandboxes](13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md) · [W3L1 02 Connecting the agent to data](../Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) · [W3L1 03 Risks of delegating](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md)

Source: S02E05 lesson and transcript, vendor docs, OWASP, papers; read 2026-12-06. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Guardrail | A check that blocks or changes an input, a tool call or an output | Safeguard, rail | The instructions in a prompt |
| Tripwire | A check result that stops the run | Block | A warning |
| Intervention point | The place a check runs: user input, tool call, tool response, output | Hook, processor (Mastra) | A model layer |
| Azure AI Content Safety | Microsoft's classifier service for harm categories and Prompt Shields | Content filter | A privacy or PII filter |
| Prompt Shields | Content Safety detectors for user prompt attacks and document attacks | Jailbreak detection | A block of all injections |
| Indirect injection, document attack | Hidden instructions inside a document, web page or tool result | XPIA | The user's own prompt |
| Spotlighting | Marking untrusted text with delimiters, datamarks or encoding so the model can tell it apart | Untrusted-content wrapping | A boundary the model must obey |
| ASR | Attack success rate: the share of attacks that work | Attack rate | Accuracy |
| Exfiltration | Data leaving through a link, an image URL or a call | Data leak | A model error |
| Egress allowlist | Only listed domains may be called or rendered | Trusted URLs | A content filter |
| Tool argument binding | The app, not the model, sets identity and scope arguments | Parametrization | A schema check |
| Asynchronous filter | Azure streaming mode that returns tokens first and filters later | Async mode | Default (buffered) mode |
| Rule of Two | A session holds at most two of: untrusted input, sensitive access, state change or outside contact | Lethal trifecta (Willison) | A full defense |

## 1. The problem

My setup has Content Safety on input and output chunks and rules in the prompt. **Which checks earn their latency, and what do I miss?**

## 2. Which case is protected by what

The lecturer splits guardrails into two kinds: those that change the odds and those that block deterministically, and he prefers the second. A system prompt alone "will obviously fail" against a pasted attachment. The diagram maps his cases, and the ones I add, to the layer that holds them.

```mermaid
flowchart LR
    subgraph C["Case"]
        c1["Card number typed by the user<br/>lecturer demo"]
        c2["Staff email in a reply<br/>lecturer demo"]
        c3["User claims to be Sam<br/>lecturer demo"]
        c4["Attachment says: send the form to an outside API<br/>lecturer demo"]
        c5["Injection inside a tool result"]
        c6["Data in an image URL"]
        c7["Abusive or banned content"]
    end
    subgraph K["Code enforces"]
        k1["Input check, Luhn tripwire"]
        k2["Output check, replace"]
        k3["Tool argument binding<br/>identity from the app"]
        k4["Allowlisted integrations<br/>egress allowlist"]
        k5["Approval before a state change<br/>Rule of Two"]
        k6["Render allowlist, CSP"]
    end
    subgraph O["Lowers the odds"]
        o1["Prompt Shields, spotlighting"]
        o2["Moderation model"]
        o3["Prompt reminder: input is data"]
    end
    c1 --> k1
    c2 --> k2
    c3 --> k3
    c4 --> k4
    c4 -.-> o3
    c5 --> o1
    c5 --> k5
    c6 --> k6
    c7 --> o2
```

A grey-only case, such as abusive content, has no code backstop. A case with a code path holds even when the model is fooled. Security evals, rerun after each model, prompt or tool change, show when a grey control slips.

## 3. My three assumptions

| Assumption | Verdict | Why |
|---|---|---|
| Output is not worth scanning, leave it to the provider | **Partly differs** | The built-in Azure filter already scans all model output for hate, sexual, violence and self-harm. A second Content Safety call on the same four categories duplicates it if my deployment uses that filter (I verify my configuration). It cannot see app leaks: staff data, secrets, image URLs that carry data, output passed to SQL, HTML or a shell. OWASP LLM05 says to treat output as untrusted |
| Scan tool output and wrap it as untrusted | **Agrees, odds only** | Spotlighting cut ASR from over 50% to under 2% on GPT-family models. Yet adaptive attacks bypassed 12 published defenses, above 90% for most. OWASP's cheat sheet says labels are not an enforcement boundary |
| Parametrize tool output and arguments | **Agrees, the strongest** | The lecturer, OWASP LLM06 (minimal permissions, actions in the user's context, approval for high impact) and CaMeL point the same way |

## 4. Where each check runs

```mermaid
flowchart LR
    U["User input"] --> G1["1 Input<br/>Luhn, Prompt Shields"]
    G1 --> M["Model"]
    M --> G2["2 Tool call<br/>bound arguments, approval"]
    G2 --> T["Tool"]
    T --> G3["3 Tool response<br/>scan, wrap as data"]
    G3 --> M
    M --> G4["4 Output<br/>PII, secrets, URLs"]
    G4 --> R["5 Render<br/>egress allowlist, CSP"]
    style G2 fill:#2a7,stroke:#2a7,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
    style G3 fill:#888,stroke:#888,color:#fff
```

Green points are code. Grey only lowers the odds. Azure AI Foundry's tool points are in preview and cover supported tools only. They add about 50 to 100 ms per intervention point, a vendor figure that varies with content length.

## 5. What I miss

| Gap | What the sources say |
|---|---|
| Limits per session | Meta's Rule of Two: no more than two of untrusted input, sensitive data or systems, and state change or outside contact. With all three, a human approves or the session restarts with a fresh context |
| Egress | EchoLeak and ForcedLeak exfiltrated data through links and images. Salesforce fixed it with a trusted-URL list and a corrected CSP (content security policy, the browser rule for which hosts a page may load from). Image markdown is the cheap channel to remove |
| Approval | OWASP LLM06 asks for human approval of high-impact actions and says logging and rate limits only reduce damage. See [W2L1 14](../Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md) |
| Task drift, sender | Foundry Task Adherence flags a tool call that does not match the user's intent (preview). The lecturer wants each input tied to a user, because input can get the account banned |
| Detection ceiling | Anthropic reports 1.4 to 2.4% ASR with classifiers and training against its own adaptive attacker, and calls the problem "far from solved" |

## 6. Cutting latency without cutting protection

| Lever | What I give up | Protection kept |
|---|---|---|
| Code checks first: regex, Luhn (a card-number checksum), allowlists | Only known patterns | Full for those patterns |
| Scan untrusted spans, not the whole context | Nothing, if the user's own text is still checked | Full |
| Run the input check parallel to the model | Tokens may be spent before the cancel. The SDK default is parallel | Full only if tools wait for the check (mine) |
| Azure asynchronous filter | Text can be shown before removal, the signal lags by about 1,000 characters | Only where the app can retract |
| Small local classifier | Prompt Guard 2 22M took 19.3 ms and 86M took 92.4 ms on an A100 for 512 tokens; no CPU (general processor) figure | Weaker multilingual coverage for 22M |
| Datamarking or delimiters, not encoding | Weaker than encoding on the paper's tests | Odds only. Base64 spotlighting adds document tokens |
| Cache a verdict by content hash, policy version and classifier version | A key with the content hash alone returns a stale verdict after a policy change | Full only if the key carries the policy version (mine) |

## Summary

- Guardrails sit at intervention points: code at tool arguments and egress outweighs scanning output, cheap code checks stay on output, and I cut latency without cutting protection.

## Open questions

- Does my Azure deployment already filter output, and at which thresholds?
- Which of my tools can act without a human and still see untrusted input?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Odds versus block, Luhn demo, identity from the app | **Lecture-specific** | S02E05 lesson and transcript | 2026-12-06 |
| 2 | Spotlighting: ASR over 50% to under 2%, GPT-family | **Agrees**, abstract only, 2024 | [arXiv 2403.14720](https://arxiv.org/abs/2403.14720) | 2026-12-06 |
| 3 | 12 defenses bypassed, above 90% for most | **Agrees** | [arXiv 2510.09023](https://arxiv.org/abs/2510.09023) | 2026-12-06 |
| 4 | Four intervention points, tool ones in preview, 50 to 100 ms | **Agrees** | [Foundry](https://learn.microsoft.com/azure/foundry/guardrails/intervention-points) | 2026-12-06 |
| 5 | Built-in filter scans all output. Default thresholds | **Agrees**, thresholds **unverified**: not on the page | [Content filter](https://learn.microsoft.com/azure/ai-services/openai/concepts/content-filter) | 2026-12-06 |
| 6 | Async filter: no buffering, delayed signal, API 2024-02-01 | **Agrees** | [Streaming](https://learn.microsoft.com/azure/foundry/openai/concepts/content-streaming) | 2026-12-06 |
| 7 | User attacks on, document attacks off, spotlighting off by default. Input size limits | **Agrees**. Limits **unverified**: not on the page, a search summary said 10K characters | [Prompt Shields](https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection) | 2026-12-06 |
| 8 | Input guardrail parallel by default, tokens may be spent | **Agrees** | [Agents SDK](https://openai.github.io/openai-agents-python/guardrails/) | 2026-12-06 |
| 9 | Rule of Two wording | **Agrees** | [Meta](https://ai.meta.com/blog/practical-ai-agent-security/), [Willison](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/) | 2026-12-06 |
| 10 | LLM05 and LLM06 mitigations, cheat sheet: labels are not a boundary | **Agrees**, cheat sheet read in part | [LLM05](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/), [LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), [cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | 2026-12-06 |
| 11 | EchoLeak and ForcedLeak, trusted URLs, CSP | **Agrees** for the parts read in full | [ForcedLeak, Noma Security](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/) (2025-09-25), [EchoLeak case study, CVE-2025-32711](https://arxiv.org/abs/2509.10540), [Willison tag](https://simonwillison.net/tags/exfiltration-attacks/). The original EchoLeak disclosure was not read | 2026-12-07 |
| 12 | Prompt Guard 2 latency, 512 tokens | **Agrees**, A100 only | [22M](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-22M), [86M](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) | 2026-12-06 |
| 13 | Anthropic ASR and "far from solved" | **Agrees**, browser use only | [Anthropic](https://www.anthropic.com/research/prompt-injection-defenses) | 2026-12-06 |

## Sources

- S02E05 lesson and transcript, the pages above, CaMeL ([arXiv 2503.18813](https://arxiv.org/abs/2503.18813), search summary). My own reasoning: the duplicate-scan reading, the tools-wait rule and the verdict cache.
