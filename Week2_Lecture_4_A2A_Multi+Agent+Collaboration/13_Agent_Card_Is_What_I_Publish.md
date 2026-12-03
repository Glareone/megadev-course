# 13. An Agent Card is what I publish so another agent can call mine, and an SDK that builds it for me can publish my tool names

> The card answers four questions a caller has before the first message: who is this, where and how do I connect, what do I send, and what can I ask for. A hand-written card holds only what I choose. An auto-built one is made from my agent's code, and in ADK that includes tool names, tool descriptions and sub-agents.

Related: [05 Agent Card](05_Agent_Card.md) · [11 Caller gets only its own tools](11_Caller_Gets_Only_Its_Own_Tools.md) · [12 Client and server are roles](12_A2A_Client_And_Server_Are_Roles_Per_Task.md) · [14 JSON-RPC and the weight of A2A](14_JSON-RPC_Carries_A2A_And_Weight_Depends_On_What_I_Use.md) · [15 A2A behind Front Door](15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md) · [16 Several pods need shared state](16_Several_Pods_Need_Shared_A2A_State_Not_Sticky_Routing.md)

Source: S02E04 lesson, "Agent2Agent" with figure 11, the A2A proto file, ADK's card builder and quickstart, checked on 2026-12-03. [05](05_Agent_Card.md) covers discovery, caching, the extended card and card poisoning. This note covers why the card exists and what it exposes.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Agent Card | The JSON document an agent publishes about itself | Service descriptor | The agent's system prompt |
| Skill (card) | A kind of work a caller may ask for | Advertised capability | A tool, or a SKILL.md file |
| Capabilities | Which protocol features the endpoint supports | Feature flags | What the agent can do for a user |
| Binding | How messages travel: JSON-RPC, gRPC or HTTP+JSON | Transport mapping | The URL |
| Auto-built card | A card the SDK generates from my agent object | Reflection | A card I wrote and reviewed |

## 1. The problem

My agents already talk over A2A. **Why is there a card, how is it used, and what do I expose with it?**

## 2. What the figure says

![An example agent card with its parts labelled: which agent this is, where and how to connect, what the connection supports, what it accepts and returns, and what the agent can do. A line below says internal tools, memory and implementation details are not in the card.](img/a2a-agent-card-example.png)

- **Important:** the card is an interface. The last line, "Not in the card: internal tools, memory, implementation details", is the goal. Section 5 shows it is not automatic.
- **Not important:** the scheduling example.

## 3. Why and how

Without a card I write the URL, the transport, the auth and the list of abilities into every caller, and I change each caller when the agent changes. With a card the caller reads them.

```mermaid
sequenceDiagram
    participant C as Caller
    participant A as My agent
    C->>A: GET /.well-known/agent-card.json
    A-->>C: Card
    Note over C: Choose an interface, check capabilities, pick a skill, get credentials
    C->>A: Message with credentials to the interface URL
    A-->>C: Task or message
```

The card is a description. It grants nothing and limits nothing: my server does that ([11](11_Caller_Gets_Only_Its_Own_Tools.md)).

## 4. The fields, and what each one tells a stranger

Required in the proto file: all rows marked yes.

| Field | Required | The caller learns | What I expose |
|---|---|---|---|
| `name`, `description`, `version` | Yes | Who this is | Product and release hints |
| `supportedInterfaces[]`: `url`, `protocolBinding`, `protocolVersion` | Yes | Where and how to connect | Host names, possibly internal |
| `capabilities` | Yes, its own flags optional | Streaming, push, extended card | Little |
| `defaultInputModes`, `defaultOutputModes` | Yes | Content types | Little |
| `skills[]`: `id`, `name`, `description`, `tags` | Yes | What to ask for | **The most: my abilities in words** |
| `skills[].examples` | No | Sample requests | Real data, if I copy it in |
| `securitySchemes`, `securityRequirements` | No | How to authenticate | The method, never a secret |
| `provider`, `documentationUrl`, `iconUrl`, `signatures` | No | Publisher and proof | Organization details |

The figure's card leaves out two required fields: `protocolVersion` in the interface and `tags` in the skill. This excerpt, not a whole card, shows the two parts with them:

```json
{
  "supportedInterfaces": [
    { "url": "https://agent.example.com/a2a", "protocolBinding": "JSONRPC", "protocolVersion": "1.0" }
  ],
  "skills": [
    { "id": "schedule-meeting", "name": "Schedule a meeting",
      "description": "Proposes a meeting time that suits both sides.", "tags": ["calendar"] }
  ]
}
```

## 5. What an auto-built card exposes (Google ADK)

`to_a2a()` builds the card at startup when I pass none.

| In my code | In the card |
|---|---|
| Agent `description` | Card description and the main skill |
| Agent `instruction` | Not used by the current builder |
| **Each tool** | A skill with the tool's name and description |
| **Each sub-agent** | Its skills, including its tools, prefixed with its name |
| Planner or code executor | A skill saying the agent plans or runs code |

So a `delete_event` tool becomes a public line saying my agent can delete events. The ADK quickstart's sample card also carries instruction-like text in a skill description, in an older card format.

```mermaid
flowchart TB
    Q{"Who wrote my card?"}
    Q -->|"the SDK"| R["Read it as a stranger would:<br/>tool names, sub-agents, hosts"]
    Q -->|"I did"| T["Test in CI that it matches my offered skills"]
    R --> W["Pass my own card with only offered skills"]
    W --> T
    style R fill:#d44,stroke:#d44,color:#fff
    style T fill:#2a7,stroke:#2a7,color:#fff
```

## 6. The check on my own agent

```bash
curl -s https://<my-agent-host>/.well-known/agent-card.json
```

| I look for | If found |
|---|---|
| Tool names or sub-agent names | Replace with a hand-written card |
| Text from prompts or internal systems | Remove it |
| Internal host names | Publish only on the network that needs them, or move to the extended card |
| Skills I do not want strangers to ask for | Drop them and drop the tools for that caller |
| No authentication on a sensitive card | Require it ([05](05_Agent_Card.md), section 4) |

## Cautions

- The ADK behavior is from the main branch. My installed version may differ, and other SDKs build cards their own way.
- Passing my own card to ADK drops the security settings given for the auto-built one, so they go into my card.
- Removing a skill from the card hides it. The tool still runs unless my server withholds it.

## Summary

The card exists so a caller can connect and ask without hard-coded knowledge. Everything in it is published. I write it myself, keep it to the skills I offer, and enforce those in code.

## Open questions

- Who builds the cards of my agents today, and what is in them?
- Does my caller read the card, or are the settings still written by hand?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The card tells identity, connection, features, content types and skills | Agrees | [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto) | 2026-12-03 |
| 2 | The figure's example is a complete card | Differs: `protocolVersion` and `tags` are required | Same file | 2026-12-03 |
| 3 | Internal tools are not in the card | Differs for ADK auto-built cards | [agent_card_builder.py](https://github.com/google/adk-python/blob/main/src/google/adk/a2a/utils/agent_card_builder.py) | 2026-12-03 |
| 4 | `to_a2a()` auto-builds a card when none is passed | Agrees | [agent_to_a2a.py](https://github.com/google/adk-python/blob/main/src/google/adk/a2a/utils/agent_to_a2a.py), [quickstart](https://adk.dev/a2a/quickstart-exposing/) | 2026-12-03 |

## Sources

Read: the files and pages in the table and the S02E04 lesson. My own reasoning: the exposure column, the check list and the diagrams.
