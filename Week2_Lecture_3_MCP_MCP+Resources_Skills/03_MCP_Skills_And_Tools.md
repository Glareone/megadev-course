# 03. A tool is a capability and a skill is how to use it well: the Skills extension serves both but links them only by convention, so I map them by what the model cannot guess, make the tool work alone, and pilot it on one tool

> The MCP Skills extension (SEP-2640, Final, spec at Beta) lets a server serve skills next to tools, and a host lists their names and descriptions. The spec has no field that ties a skill to a tool, so the link is text on both sides. The lecturer's own small test suggests the link decides whether the agent loads the skill, and independent evals show skills often go unloaded. Claude Code supports it in public beta (its docs) and the other hosts are unverified, so the tool must still work without the skill.

Related: [02 MCP resources and plugins](02_MCP_Resources_Plugins.md) · [10 Sys prompt vs skills content and threats](10_Sys_Prompt_vs_Skills_Content_And_Threats.md) · [11 How to adjust the system prompt and make it flexible](11_How_To_Adjust_System_Prompt_And_Make_It_Flexible.md) · [08 MCP server instructions and harness support](08_MCP_Server_Instructions_And_Harness_Support.md) · [09 MCP tools loading and code mode with many servers](09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md) · [Lecture 1: 12 MCP resources and skills](../Lecture_1_Mechanics_Behind_Generative_AI/12_mcp_resources_and_skills.md) · [04 Router skill across MCP, MCP skills and the harness](04_Router_Skill_Across_MCP_Server_Skills_And_Harness.md) · [06 Search over skills](06_Search_Over_Skills_Instead_Of_Listing_Them.md)

Source: S02E03 lesson, "Skills & Tools" (figures 10 to 12). The lecturer's `tool-skill-links` example (README read, code not run). The Skills extension overview, the `ext-skills` repository and SEP-2640, the client matrix, Anthropic, OpenAI and Agent Skills docs, Claude Code skills docs, read on 2026-11-25. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Tool | A capability the server runs | MCP tool | A skill |
| Skill | Instructions, and files, for using capabilities well | `SKILL.md` folder | A tool that returns text |
| Link | Text that makes the pair findable from either side | Tool-skill link | A protocol field |
| Router skill | A skill that points to other skills | Index skill | A tool router |

## 1. The problem

My team resists adding skills to MCP servers, and I think it may pay. **How do I map skills and tools, and what is the case for a pilot?**

## 2. The two figures

![The lesson's figure 10. Inside a harness the agent decides and calls the tool through an MCP client that presents both a tool and a skill. The tool, a capability, runs on the MCP server. The skill, labeled personalization, is marked in red as not loaded, and it guides the use of the tool.](img/mcp-skills-and-tools-harness-client-server.png)

![The lesson's figure 11. An MCP server holds an image generation tool and a group of style skills: concept art, pixel art, realistic photos and cartoons. Red arrows go both ways. The tool says it can be used with a style skill, and each skill says it can be used with the image generation tool. The agent may start from the tool or from a skill.](img/mcp-tool-and-style-skills-name-each-other.png)

Source: S02E03 article, figures 10 and 11.

- **Story:** the client shows both, a skill loads only when chosen, and the two name each other so either entry finds the other. **Important:** the red "not loaded" line and the two red arrows. **Not important:** the style names.

## 3. What the extension specifies

- **Host handling:** a tool is a schema and a callback that runs on the server, with its definition up front or deferred (note 09). A skill runs nowhere, shows its name and description up front and its body on demand, and sits below the system prompt (note 10).
- **Methods:** a server declaring `io.modelcontextprotocol/skills` implements `skills/list` and `skills/get`. Files come through `resources/read`. `skills/list` returns each skill's URI, frontmatter and a manifest of files with digest and size. Servers should not exceed 512 files or 16 MiB per skill. Hosts must support skills up to those limits and may support larger ones, and a larger skill is not guaranteed to load.
- **Hosts:** "Host applications determine how skills are exposed to the model and user." Reading `SKILL.md` does not activate it. Same-name skills must not replace each other silently. Code execution and `allowed-tools` need per-skill user approval, and digests are unsigned and come from the same server.
- **No tool link:** I found no field that lets a skill require tools or a tool name a skill. The stated use is "reusable workflows that combine several tools". SEP-2640 is Final (created 2026-04-23, merged 2026-09-13), motivated by fragmented distribution, instruction size limits (an 875-line skill) and ad-hoc solutions.

## 4. Support

| Host | Status |
|---|---|
| Claude Code | Public beta from v2.1.331, up to 100 skills per server, server skills run as `/<server>:<skill>`. Not in cloud sessions, `claude -p`, GitHub Actions or the Agent SDK. Its docs say it ignores `allowed-tools` and `hooks` for MCP skills (Claude Code docs, checked) |
| VS Code | Reported beta since 1.147 with per-server consent. Verify before presenting |
| ChatGPT, Codex | The client matrix marks ChatGPT "Partial". Codex "planned" is from the community list. Verify before presenting |
| SDKs | TypeScript and C# v2.4.0 beta, Python merged and unreleased, Go in progress, from the community list. Verify before presenting |

Apart from the Claude Code row, the rows come from a community-maintained list, and the client matrix shows blanks for Claude Code and VS Code, so the two disagree.

## 5. Mapping skills and tools

```mermaid
flowchart LR
    subgraph A["N skills to 1 tool"]
        T1["image tool"] --- S1["pixel art"]
        T1 --- S2["blueprint"]
    end
    subgraph B["1 skill to N tools"]
        K1["triage skill"] --- U1["search"]
        K1 --- U2["comment"]
        K1 --- U3["label"]
    end
    subgraph C["Router skill"]
        R["router"] --> RS1["image skills"]
        R --> RS2["video skills"]
    end
```

| Content | Where it belongs |
|---|---|
| A parameter's type and range | The tool schema and its validation |
| What the tool does and when to use it, and which skill pairs with it | The tool description |
| Order across tools, in a few lines | Server instructions (note 08) |
| House style, exact presets, long workflows, what the model cannot guess | The skill |
| Reference text | A resource (note 01) |
| A rule that must hold | Code |

- **Link both ways in text**, as the figure shows: the tool names the skill, and the skill names the tool with a fully qualified name (`Server:tool_name`, Anthropic's advice) and its arguments.
- **Do not force the link.** The lecturer's tool description says a plain image needs no skill.
- **The tool works alone.** Hosts without skills support still get the tool, and the skill only adds quality.
- **Ship them together** in one server version, so a skill cannot outlive the tool it describes.
- **Who owns what:** the server's skill says how the tool works well, and my agent-side skills hold how I like things done.

## 6. What the lecturer's test shows

- **Setup:** an image tool and three style skills with exact arguments the model cannot guess (96 by 96 and 12 colors for pixel art). Five requests, default OpenAI model, effort `low`.
- **Without links:** 0 of 3 styled images passed in 8 of 8 runs, because the agent never looked for a skill. **With links:** 3 of 3 in 4 of 4 runs. A plain photo and a question passed in both modes. One pass of both modes cost about $0.0011 (estimated).
- **Limits:** with the skill list in the instructions, the model loaded the right skill in both modes in 2 of 2 runs. The word "paint" made the linked agent skip the skill in 6 of 6 runs. The example serves skills through `list_skills` and `load_skill` tools, not through the extension, and the runs are small and the lecturer's own.

## 7. Industry adoption and standards

The standard exists and is backed by the maintainers. The evidence that skills get loaded when needed is weak, and none of it tests the tool-to-skill link.

| Position | Who, when | What the source says |
|---|---|---|
| For | MCP Skills-over-MCP working group, SEP-2640 Final 2026-09-13 | Leads from Nordstrom and Bloomberg, members from Google, GitHub, AWS, Databricks, Stacklok, Arcade. The charter says it documents patterns and does not require client behavior |
| For | Anthropic, 2025-10-16 | Skills complement MCP servers by teaching complex workflows over external tools |
| For, with a limit | OpenAI | A skill may require an MCP server, but a dependency "does not replace clear workflow instructions" |
| For | Speakeasy, 2026-02-19 (sells MCP infrastructure) | "Skills teach agents how to do things. MCP servers give agents the ability to do things." |
| For, on maintenance | Ronacher, 2025-12-13 | He moved his MCPs to skills, because MCP servers change tool descriptions at will. A practitioner view, not a measurement |
| Against | Vercel, 2026-01-27 | In 56% of cases the skill was never invoked. Pass rate: none 53%, skill 53%, skill with explicit wording 79%, always-present `AGENTS.md` index 100%. Next.js docs, not MCP |
| Against | LlamaIndex, 2026-02-03 | Skills "were rarely invoked". For fast-changing docs they chose MCP as the single source |
| Against | arXiv 2604.04323, 2026-04-06 (abstract only) | Skill benefits "are fragile" with 34k skills to choose from |
| Caution | Cloud Security Alliance, 2026-09-29 | Instructions in a skill can persuade an agent to run bad code. A cited study of 3,984 skills found 534 with critical issues and 76 malicious |
| Caution | Speakeasy | Skills are "invisible to your central systems", unlike logged MCP calls |

**Where the lecturer goes past the industry (to revisit):**
- **Link as the fix.** Vercel and LlamaIndex show skills often go unloaded, and always-present context did better. His own run with the skill list in the instructions agrees. A tool description that names the skill is one more way to make it visible, and I found no vendor recommending it.
- **Evidence size and exact arguments.** His 0-to-3 result is small, on one default model, through tools and not the extension. I found no vendor or study on putting preset arguments for a tool in a skill instead of its schema.

## 8. Worth a pilot, and the resistance

| Objection | Answer |
|---|---|
| One more artifact to maintain | It ships in the same server version, and a test pairs it with the tool |
| Hosts do not support it | Partly true. Claude Code has public beta support (its docs), the other hosts are unverified, and the tool works alone. Check my hosts |
| Instructions from a server are a risk | The spec needs per-skill approval, ignores `allowed-tools` by default and digests are unsigned. Treat it as supply chain (note 10) |
| Put it in the tool description | Descriptions are cut (Claude Code at 4,096 and 16,384 characters), and a skill loads only on demand |
| Skills drift from the tool | Same repository, same release, same eval |

**Pilot (my reasoning):** one tool with arguments the model cannot guess, two or three skills, links both ways, and a deterministic grader like the lecturer's. Measure the pass rate with and without links, tokens, and behavior on each host. Stop if hosts ignore the skills or the pass rate does not move.

## Summary

A tool keeps the capability and its checks, and a skill holds the house style, the exact presets and the workflow, loaded on demand. The Skills extension has no link field, so I write the link in both texts, keep the tool usable alone and run a small pilot.

## Open questions

- Which of my tools has arguments the model cannot guess?
- Who approves a skill that a server serves, and which of my hosts load one today?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | SEP-2640 is Final, the spec is Beta, with `skills/list`, `skills/get`, limits and host duties | **Agrees** | [Skills overview](https://modelcontextprotocol.io/extensions/skills/overview), [ext-skills](https://github.com/modelcontextprotocol/ext-skills) | 2026-11-25 |
| 2 | No field links a skill and a tool. Reading does not activate. Same-name rule. `allowed-tools` needs approval. Digests unsigned | **Agrees**, by absence for the link. Spec read in part, `allowed-tools` from a summary | same pages | 2026-11-25 |
| 3 | Claude Code supports MCP skills in public beta from v2.1.331, up to 100 per server | **Agrees**, verbatim | [Claude Code MCP docs](https://code.claude.com/docs/en/mcp) | 2026-11-25 |
| 4 | Implementations: VS Code beta since 1.147, Codex planned, SDK versions. The client matrix lists only ChatGPT, fast-agent and the Inspector as Partial, which conflicts with the list | **Unverified**, community list. Verify before presenting | [implementations](https://github.com/modelcontextprotocol/ext-skills/blob/main/docs/implementations.md) | 2026-11-25 |
| 5 | Vercel figures, Ronacher, Speakeasy, LlamaIndex, CSA, working group members, arXiv 2604.04323 (abstract only, paper not read) | **Agrees**, read 2026-11-25. Ronacher and Speakeasy are opinion, Vercel's model is not named | [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), [Ronacher](https://lucumr.pocoo.org/2025/12/13/skills-vs-mcp/), [Speakeasy](https://speakeasy.com/blog/skills-vs-mcp), [LlamaIndex](https://www.llamaindex.ai/blog/skills-vs-mcp-tools-for-agents-when-to-use-what), [CSA](https://cloudsecurityalliance.org/blog/2026/09/29/from-models-to-mcp-servers-skills-and-plugins-rethinking-trust-in-the-ai-supply-chain), [charter](https://modelcontextprotocol.io/community/working-groups/skills-over-mcp) | 2026-11-25 |
| 6 | Claude Code ignores `allowed-tools`, `hooks` for MCP skills | **Agrees** | [Claude Code skills](https://code.claude.com/docs/en/skills) | 2026-11-25 |
| 7 | Skills complement MCP. Fully qualified `ServerName:tool_name`. OpenAI `dependencies.tools` | **Agrees** | [Anthropic, 2025-10-16](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [OpenAI skills](https://developers.openai.com/plugins/build/skills.md) (`dependencies.tools` with `type: "mcp"` in `agents/openai.yaml`) | 2026-11-25 |
| 8 | The Agent Skills spec has no MCP field. `allowed-tools` is experimental | **Agrees** | [agentskills.io](https://agentskills.io/specification) | 2026-11-25 |
| 9 | 0 of 3 in 8 of 8 runs against 3 of 3 in 4 of 4 runs, about $0.0011. The example serves skills through tools, not the extension | **Agrees** as the lecturer's README, not run | [tool-skill-links](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/tool-skill-links) | 2026-11-25 |
| 10 | OpenAI rolled back skill import in November 2026 | **Unverified**, community claim. Verify before presenting | implementations list | 2026-11-25 |
| 11 | The mapping table, the pilot and the ownership split | **Unverified**, my reasoning. Verify before presenting | | 2026-11-25 |

## Sources

- The pages linked above. Sections 4, 5 and 8 are my own reasoning.
