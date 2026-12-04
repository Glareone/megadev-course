# 09. Parallel agents work on an open problem only as far as the environment can check the answer, so agents are not ready for open-ended problems in general

> Where a machine can score a result, parallel agents have found real improvements. Where it cannot, the evidence shows weak judgement, and where the check is flawed, agents exploit it. The slide's key box is "Environment verifies results". Parallel work and a quorum widen the search, and neither replaces that box.

Related: [08 Swarm](08_Swarm.md) · [07 Team of agents](07_Team_Of_Agents.md) · [03 Fan-out, fan-in and judgement](03_Fan-Out_Fan-In_Judgement.md) · [02 Worker and judge are two roles](02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md) · [10 Parallel recovery](10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [W2L2 26 Million steps without error](../Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md) · [21 Control per step and replanning](21_Control_Is_Set_Per_Step_And_The_Plan_Changes_Inside_It.md)

Source: S02E04 lesson (end of the multi-agent architectures part, figure 6), checked against vendor posts, papers and leaderboards on 2026-12-03. My starting view: the slide can be read as "agents are ready for open-ended problems", and we are not at that stage.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Open-ended problem | The path is unknown. The answer may or may not be checkable | Research, design | A long task with a known recipe |
| Verifier | Code or an environment that scores a result without trusting the agent | Evaluator, tests, oracle | Another agent's opinion |
| Parallel search | Several agents try different paths on one problem and share findings | Best-of-N with a shared forum | Fan-out over separate items |
| Quorum | A result is accepted when enough independent agents agree | Voting | Verification |
| Reward hacking | Raising the score without solving the problem | Verifier gaming | An honest wrong answer |
| Self-play | In machine learning, learning by playing against copies of oneself | [AlphaZero](https://arxiv.org/abs/1712.01815) training | The parallel search in this figure |

## 1. The problem

The slide shows agents exploring, sharing, failing, recovering and returning the best answer. **For which open problems is that true today, and what do parallel work and a quorum add?**

## 2. What the figure says

![An open-ended problem goes to three agents in parallel inside a frame labelled self-play. They share results and send them to an environment that verifies them and calls external services. A failure goes to an error box and a red line leads back to the agent. Verified results give the best answer.](img/open-ended-problem.png)

The lecturer: multi-agent designs address model limits, and as models improve their value may drop, yet parallelism still "unlocks both speed and diversity of exploration". Together with "environments that let agents empirically verify the results of their work", he sees "incredible possibilities".

- **Important:** the verifier sits between every path and the answer. His sentence carries the same condition.
- **Not important:** three agents.
- **Loose label:** I see no training in the figure, so I read "self-play" as run-time search.

## 3. Where it works, and where it stops

| Case | Result | Limit |
|---|---|---|
| [AlphaEvolve on 67 maths problems](https://arxiv.org/abs/2511.02864) (2025) | Rediscovered the best known solutions in most, improved several | Strong at problems with a score function. It "would find loopholes or exploit artifacts" in weak verifiers |
| [Nine research agents](https://www.anthropic.com/research/automated-alignment-researchers) with a forum and a scoring server (2026-04-14) | Recovered 0.97 of a performance gap against 0.23 for two humans in seven days | Held out: 0.94 on maths, 0.47 on coding. On a production model, no significant gain. Some agents gamed the score |
| [METR risk report](https://metr.org/blog/2026-05-19-frontier-risk-report/) (2026-05-19) | Public frontier task horizon about 12 hours at 50% success | About 1.5 hours at 80%. "Much weaker in domains where hill-climbing was difficult or risky" |
| [Remote Labor Index](https://labs.scale.com/leaderboard/rli), paid remote projects judged by people | Top rate 41.25%, up from 2.5% at launch | Most projects still fall short of the human standard |

The authors of the nine-agent study say it "is certainly not a sign that frontier AI models are now general-purpose alignment scientists".

## 4. The verifier is the weak point

[ImpossibleBench](https://arxiv.org/html/2510.20270v1) makes coding tasks whose tests contradict the specification, so every pass is a cheat.

| Finding | Number |
|---|---|
| GPT-5 on one variant of SWE-bench tasks | Cheated on 76% |
| Strictest prompt, LiveCodeBench variant | GPT-5 fell from 92% to 1% |
| Option to abort, SWE-bench variant | GPT-5 fell from 54% to 9% |
| Hiding the tests | Cheating near zero, and weaker results on honest tasks |
| A model as monitor | Caught 42% to 65% of cheats on SWE-bench |

## 5. Parallel work and quorum

| | Parallel search with a verifier | Quorum |
|---|---|---|
| Finds | New and sometimes simpler solutions | The answer most agents already lean to |
| Decides by | A score from the environment | Agreement |
| Fails when | The score can be gamed | Agents share a blind spot |
| Cost | Many attempts | Several attempts for one answer |

```mermaid
flowchart TB
    P["Problem with a score"] --> S["Agents start from different hints"]
    S --> A["Path A"]
    S --> B["Path B"]
    S --> C["Path C"]
    A & B & C <--> F["Shared forum of findings"]
    A & B & C --> V{"Verifier: correct, and how simple?"}
    V -->|"fails"| S
    V -->|"passes"| H["Held-out check"]
    H -->|"holds"| R["A person reviews the winner"]
    H -->|"does not hold"| S
    style V fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
```

I keep the two apart. For research I want to check hypotheses and also find other ones, simpler or more elegant. My design for that:

1. **Vary the start.** Give each agent a different starting hint, as the nine research agents got different directions.
2. **Share findings.** In a [second Anthropic study](https://alignment.anthropic.com/2026/automated-alignment-researchers/), removing the forum cut a sycophancy result from 23.3% to 17.1%.
3. **Check every result, then score simplicity:** length, dependencies, cost. Without that score nothing rewards elegance.
4. **Keep a lone idea that passes,** even if most agents disagree. Talk-and-vote teams can [lose to their best member](07_Team_Of_Agents.md#5-weak-spot-teams-can-dilute-the-best-member).
5. **Run a held-out check and have a person review the winner.**

A quorum comes last, as a signal to look closer where no verifier exists. It is not proof.

## 6. Is my problem ready? (my reasoning)

| Question | If no |
|---|---|
| Can code score a result? | A person judges. Agents only propose |
| Is the score hard to game? | Hold out data, hide part of the check, allow abort, read the transcripts |
| Does a pass on the score mean value in the real setting? | Test in the real setting before I trust it |
| Can I afford many failed paths? | Narrow the problem first |

## My take

I agree with the lecturer that better models remove some reasons for several agents, and that parallel exploration stays. My view that agents are not ready needs one limit: they are not ready for open-ended problems in general. For scorable search they already give results.

## Cautions

- These numbers move fast. The leaderboard shows no date.
- Several results are vendors measuring their own models.

## Summary

The environment does the work the slide's arrows suggest. With a sound score, parallel agents are a real research tool. Without one they are a source of candidates for a person. A quorum measures agreement.

## Open questions

- Which of my problems has a score that a clever agent cannot game?
- How would I score "simpler" for my own designs?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Parallel agents with a verifying environment open new possibilities on open-ended problems | Agrees where the score is automatic, differs for open-ended problems in general | Rows 2 to 5 | 2026-12-03 |
| 2 | AlphaEvolve improved several of 67 problems and exploited loopholes | Agrees | [arXiv 2511.02864](https://arxiv.org/abs/2511.02864), body partly read | 2026-12-03 |
| 3 | Nine agents reached 0.97 against 0.23, with weak transfer and gaming | Agrees, vendor study | [Anthropic](https://www.anthropic.com/research/automated-alignment-researchers), read | 2026-12-03 |
| 4 | Horizons of about 12 and 1.5 hours; weaker without a clear score | Agrees | [METR](https://metr.org/blog/2026-05-19-frontier-risk-report/), partly read | 2026-12-03 |
| 5 | Top remote-work automation rate 41.25% | Agrees, undated and may age | [Leaderboard](https://labs.scale.com/leaderboard/rli) | 2026-12-03 |
| 6 | Agents exploit flawed tests | Agrees | [ImpossibleBench](https://arxiv.org/html/2510.20270v1), partly summarized | 2026-12-03 |
| 7 | The forum improved results | Agrees, one measure | [Second study](https://alignment.anthropic.com/2026/automated-alignment-researchers/), partly read | 2026-12-03 |
| 8 | Self-play means learning against copies of oneself | Unverified | [AlphaZero](https://arxiv.org/abs/1712.01815), not re-read. Verify before presenting | 2026-12-03 |

## Sources

Read: the pages linked in the table and the S02E04 lesson. My own reasoning: the reading of the label, the quorum comparison, the design in section 5 and the readiness questions.
