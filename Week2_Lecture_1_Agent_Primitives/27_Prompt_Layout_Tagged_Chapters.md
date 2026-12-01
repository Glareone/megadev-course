# 27. My prompt is a fixed set of tagged chapters, so each concern has one place, and tags are supported by vendors but not proven better than Markdown

> I lay out an agent's prompt as tagged chapters in a fixed order, so a problem has one location. Anthropic recommends XML tags, OpenAI uses Markdown for sections and XML for reference content, and no study shows tags beat Markdown for every model, so I test the format on my own golden set.

Related: [05 Instructions: five parts and what code must enforce](05_Instructions_Five_Parts_And_Enforcement.md) · [06 Context window and compaction](06_Context_Window_And_Compaction.md) · [16 Evals for agent changes](16_Evals_For_Agent_Changes.md) · [24 KV cache and prompt caching](24_KV_Cache_And_Prompt_Caching.md) · [W2L2 10 Cache and context window](../Week2_Lecture_2_Building_an_Agent/10_Cache_And_Context_Window.md) · [W2L3 11 How to adjust the system prompt](../Week2_Lecture_3_MCP_MCP+Resources_Skills/11_How_To_Adjust_System_Prompt_And_Make_It_Flexible.md)

Source: my own platform layout from note 05, split out of it. Vendor docs and one arXiv preprint read on 2026-11-15. See [Fact-check](#fact-check).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Archetype | The loop pattern an agent follows: ReAct or Deep Agent | `langchain.agents.create_agent`, `create_react_agent` (older), `create_deep_agent` | - |
| ReAct | A loop where the model reasons, calls a tool, reads the result and repeats | Paper: [ReAct, arXiv 2210.03629](https://arxiv.org/abs/2210.03629) | - |
| Deep Agent | A ReAct-style loop with planning, sub-agents and a filesystem added | LangChain Deep Agents (search summary: verify before presenting) | - |
| Tagged chapter | One prompt concern wrapped in an XML-like tag | Anthropic: XML tags per content type | - |
| Layering | The authored prompt: the author's domain prompt first, then an optional base and suffix from a profile. The final system prompt can hold more, such as memory files | Deep Agents: `system_prompt` placed first, then the profile's `base_system_prompt` and `system_prompt_suffix` | - |
| Loaded skill | The body of the single skill currently in context | A skill after invocation, as against the skill list with descriptions | - |
| Static prefix | The part of the prompt identical between calls | Cache prefix, see [24](24_KV_Cache_And_Prompt_Caching.md) | - |

## 1. The problem

Note 05 says what a prompt must cover. **Where does each part live in my agents, and what do vendors say about tags, layering and skills?**

## 2. My layout

My layout says where each part lives: one tagged chapter per concern, the same sections in every agent, so a problem has one location.

```mermaid
flowchart TB
    P["Agent prompt:\nfixed sections, same order"] --> B["behavior\narchetype: ReAct or Deep Agent"]
    P --> S["System prompt\nwritten by the agent's author"]
    P --> R["The rest: capabilities"]
    R --> T["tools\ninternal and MCP"]
    R --> A["a2a_sub_agents"]
    R --> K["skills\nbrief descriptions"]
    R --> L["loaded_skill\none at a time"]
    style B fill:#2a7,stroke:#2a7,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
    style R fill:#888,stroke:#888,color:#fff
```

| Chapter (XML-like tag) | Holds | What changes it per agent |
|---|---|---|
| `<behavior>` | How the loop behaves for the archetype | The archetype: ReAct or Deep Agent |
| System prompt | Personality, environment, boundaries | The sections the agent's author writes |
| `<tools>` | Internal tools and MCP tools, each with a brief description of what it does and when to call it | Which tools are enabled |
| `<a2a_sub_agents>` | Sub-agents reachable over A2A, brief descriptions | Which sub-agents are enabled |
| `<skills>` | The skill list, a brief description each | Which skills are enabled |
| `<loaded_skill>` | The body of the one skill in use, up to 5,000 characters (my platform's limit) | The task |

My mapping of the five parts: personality, environment and boundaries sit in the system prompt chapter, context and discovery sit in the capability chapters as short descriptions, and the loop's behaviour sits in `<behavior>`. The agents differ in three ways only: the author's sections, the archetype, and the enabled capabilities. Everything else is fixed.

## 3. What industry sources say

- **Tags.** Anthropic recommends XML tags for prompts that mix instructions, context, examples and inputs, with a separate tag per content type and consistent, descriptive names ([Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). It gives no comparison against Markdown. OpenAI's guide uses Markdown headers for sections and XML to mark where reference content starts and stops ([Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)). A format study finds large effects that vary by task and model, with no universal winner, on 2024 OpenAI models only ([arXiv 2411.10541](https://arxiv.org/abs/2411.10541)). So tags are well supported, and "tags beat Markdown" is not a vendor-neutral rule.
- **My own observation.** On a smaller model (GPT-5.4-mini) switching from Markdown headers to tags improved results. On GPT-6 Luna the difference is minor. I recorded no numbers, and the model names are as I use them. This is a practitioner observation, not a published result.
- **Layering.** The Deep Agents library places the author's `system_prompt` first and assembles the final prompt as author, then an optional profile base, then an optional profile suffix, with the base empty unless the profile sets one ([create_deep_agent](https://reference.langchain.com/python/deepagents/graph/create_deep_agent)). Memory loaded at startup is also added to the system prompt, so the authored prompt is not always the final one. In `create_react_agent` a `str` prompt becomes the leading `SystemMessage`, and a callable or runnable receives the full graph state and builds the messages itself ([reference](https://reference.langchain.com/python/langgraph.prebuilt/chat_agent_executor/create_react_agent), via Context7, 2026-12-02). My `<behavior>` chapter keeps a fixed base of its own, which a profile base would play in Deep Agents.
- **Skills.** One loaded skill at a time and 5,000 characters are my platform's choices. Claude Code differs: it can hold several skills and re-attaches them after compaction with a cap of 5,000 tokens per skill and 25,000 in total (see [06](06_Context_Window_And_Compaction.md)).

## Summary

The fixed chapters give every concern one place and make agents differ only by the author's sections, the archetype and the enabled capabilities. Tags are well supported by vendors, but "tags beat Markdown" is my own observation, so I test it before relying on it.

## Open questions

- Do the static chapters come before the per-run chapters so the cache prefix stays stable?
- Does an experiment of tags against Markdown on my golden set reproduce the gain I saw on the small model?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Anthropic recommends XML tags to structure prompts | **Agrees** | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), search summary of the page | 2026-11-15 |
| 2 | XML tags are slightly better than Markdown headers | **Unverified** as a general claim. Verify before presenting | OpenAI ([prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), section "Message formatting with Markdown and XML") presents Markdown headers and XML tags as complementary, not one preferred. Anthropic has no direct XML-versus-Markdown comparison in the pages read. My own observation on a small model, no recorded numbers | 2026-12-01 |
| 3 | The tag advice holds for every vendor | **Differs** | OpenAI uses Markdown for sections and XML for reference content ([guide](https://developers.openai.com/api/docs/guides/prompt-engineering), search summary). [arXiv 2411.10541](https://arxiv.org/abs/2411.10541): no universal best format, 2024 OpenAI models only, preprint, search summary | 2026-11-15 |
| 4 | The author's prompt is combined with an optional profile base and suffix | **Agrees** | [create_deep_agent](https://reference.langchain.com/python/deepagents/graph/create_deep_agent), read in full: "placed first in the system prompt", assembled as `USER` -> `BASE` -> `SUFFIX`, `BASE` empty unless the profile defines `base_system_prompt`. "Memory is loaded at agent startup and added into the system prompt". `create_react_agent` `prompt` accepts `str`, `SystemMessage`, a callable or a runnable (Context7 copy of the reference). Parameter names are changing: verify before presenting | 2026-12-02 |
| 5 | One loaded skill at a time, up to 5,000 characters | **Lecture-specific**: my platform's design | Not a vendor rule. Claude Code allows several skills, with a re-attach cap in tokens | 2026-11-15 |

## Sources

- [Anthropic: Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [OpenAI: Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), [arXiv 2411.10541](https://arxiv.org/abs/2411.10541), [LangChain create_deep_agent](https://reference.langchain.com/python/deepagents/graph/create_deep_agent).
- My own reasoning: the layout in section 2 and the observation on tags.
