# 10. Map the topic to find what I miss, explain it back to check what I know

> A live mind map shows me the branches I did not know to ask about. Explaining a branch in plain words, so that my granny would follow, shows whether I understand it.

Related: [01 Coder to product engineer](01_Coder_Engineer_Product_Engineer.md) · [02 Connecting the agent to data](02_Connecting_Agent_To_The_Data.md) · [09 Product engineer vs product manager](09_Product_Engineer_vs_Product_Manager.md) · [11 Books](11_Books_For_Product_Engineers.md)

Source: the S03E01 written lesson and its figure, my own learning habit, and the pages in Sources. Checked 2026-12-09.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Unknown unknowns | Things I do not know that I do not know | Blind spots | Open questions I can already name |
| Mind map | One topic in the middle, branches of keywords | Topic tree | Concept map, where each link says how two ideas relate |
| Explain it back | Saying the idea in my own plain words | Self-explanation, "Feynman technique" | Repeating the text |
| Proof of concept | A small build that shows one risk can be handled | Spike | A product |
| Wireframe | A rough layout of what users see | Mock-up | Final design |
| CRDT | Conflict-free replicated data type: data that merges parallel edits | Used in collaborative editors | A lock |
| Crutch effect | Doing better with the tool and worse without it | Over-reliance | Using a tool well |

## 1. The problem

A new topic is hard when I do not know what to ask. An LLM can answer questions, and it can also suggest them. A long answer, though, feels like learning without being it.

## 2. The picture

![Mind map of offline mode with nine branches; Conflicts and Sync status are highlighted, dashed branches are not explored yet](img/learning-mind-map.png)

**The story.** The topic is in the middle. Solid lines were explored, dashed ones not yet. Red marks where the signal is high, and an artifact hangs on it: a proof of concept for conflicts, a wireframe for sync status.

**Important:**
- The dashed branches make the gaps visible.
- I do not explore everything: I pick the branches that carry risk or user impact.
- An artifact turns a branch into something I can try.

**Not important:** the offline-mode content and the exact branch names.

## 3. My loop

```mermaid
flowchart LR
    M["Map: agent suggests<br/>branches and questions"] --> P["Pick one high-signal branch"]
    P --> R["Read"]
    R --> Re["Repeat<br/>without looking"]
    Re --> Rp["Rephrase<br/>in my own words"]
    Rp --> S["Say something else:<br/>new example, link, objection"]
    S --> G{{"Would my granny<br/>follow it?"}}
    G -->|"no: here is the gap"| R
    G -->|yes| N["Mark explored,<br/>next branch"]
    N --> M
    style M fill:#2a7,stroke:#2a7,color:#fff
    style G fill:#d44,stroke:#d44,color:#fff
```

| Step | What it tests | If I get stuck |
|---|---|---|
| Read | Nothing yet | |
| Repeat | Can I recall it? | I only recognized it |
| Rephrase | Do I know what it means? | I was copying words |
| Say something else | Can I use it somewhere new? | I know the sentence, not the idea |
| Granny test | Can I say it without jargon? | A term hides a gap |

The map and the explanation do different jobs:

```mermaid
mindmap
  root((Learning<br/>a topic))
    Map
      finds unknown unknowns
      shows what is unexplored
      attaches a proof or wireframe
    Explain it back
      finds false understanding
      forces plain words
      ends with a new example
```

## 4. What a skill can do

The lecture names a skill that keeps the AI's messages short. [unknown-unknowns](https://github.com/overment/skills/blob/main/skills/unknown-unknowns/SKILL.md) (MIT) does this: replies of about 120 words at most, one closing question each, and a live mind map. The map needs Node.js or Bun and starts a local server. I have read its instructions, not its scripts, and I have not run it.

I would add one rule to such a skill: before a branch is marked explored, the agent asks me to explain it, and it does not explain it for me first.

## 5. What the evidence says

| Finding | Source |
|---|---|
| Studying and building concept maps helps, a moderate effect (g = 0.58, 142 effect sizes) | [Schroeder et al., 2017](https://summit.sfu.ca/item/17789), search summary |
| Prompting people to explain to themselves helps (g = 0.55, 64 reports) | [Bisra et al., 2018](https://doi.org/10.1007/s10648-018-9434-x), search summary |
| With a plain GPT-4 chat, high school students did 48% better in practice and 17% worse on a later exam without it. A tutor with safeguards largely removed the harm | [Bastani et al., 2025](https://www.pnas.org/doi/10.1073/pnas.2422633122), search summary |

The map studies are about **concept** maps, with labelled links. I do not carry the number over to keyword mind maps.

## My take

I already do this without thinking about it. Naming the steps helps me notice when I stop at "read". The agent is a good map maker and a good listener. If it does the explaining too, I get the crutch effect.

## Cautions

- A model can invent branches and studies. I check the ones I act on.
- A large map feels like progress. Only explored and explained branches count.
- The method is named after Richard Feynman. I found no text by Feynman that describes it, so I call it by what it does.

## Summary

Map to find the gaps, explain to test the knowledge, and keep the explaining mine.

## Open questions

- Which topic do I run this loop on first, and how do I check a week later what stayed?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | LLMs can suggest questions I did not know to ask (lesson) | **Lecture-specific**: a skill does it, no study read | [unknown-unknowns](https://github.com/overment/skills/blob/main/skills/unknown-unknowns/SKILL.md) | 2026-12-09 |
| 2 | Mind maps help learning | **Unverified**: the evidence found is for concept maps. Verify before presenting | Schroeder et al. | 2026-12-09 |
| 3 | The "Feynman technique" is Feynman's own | **Unverified**: popular name, no primary text found | [Learning by teaching](https://en.wikipedia.org/wiki/Learning_by_teaching) | 2026-12-09 |

## Sources

The links in sections 4 and 5. The three study figures come from search summaries, so verify them before presenting. The figure is [lesson figure 8](https://hq.mega.dev/figures/s03e01/artifacts/lesson/figure-8/frame.html) (`s03e01-mechanics-behind-product-engineering.md`), copied to `img/`. The loop (read, repeat, rephrase, say something else, granny test) is my own practice.
