# Read what my agent cards expose and understand why and how they are used

Date: 2026-12-03
Topic: my A2A communication works, and I do not fully understand why there is a card or how it is used. Note 13 says everything in the card is published, and an SDK that builds it can include tool names and sub-agents
Lecture: S02E04 Multi-Agent Collaboration, the A2A agent card figure

Related: [W2L4 13 Agent Card is what I publish](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) · [W2L4 05 Agent Card](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/05_Agent_Card.md) · [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) · [Reminders index](README.md)

I want to come back to this and go through my own agents. For each: fetch the card, find out who builds it (the SDK or me), read it as a stranger would, and note tool names, sub-agent names, prompt text and internal hosts. Then check whether my caller reads the card at all, which fields it uses, and what breaks if I change one. After that, write a card by hand with only the offered skills, check the SDK version's builder, and add a test that compares the card with the code.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W2L4 13 Agent Card is what I publish](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) | Why and how, fields and exposure, ADK auto-built cards, the check |
| [W2L4 05 Agent Card](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/05_Agent_Card.md) | Discovery, caching, extended card, poisoning |
| [W2L4 11 Caller gets only its own tools](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) | Why the card alone limits nothing |

Open: what my cards show today, and whether anything outside my network can fetch them.
