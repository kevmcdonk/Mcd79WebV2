---
title: "Open by design: interoperability, model choice and resilience"
standfirst: "The AI stack will keep changing under you, so design for swapping parts and for the day a service is unavailable—not for the vendor you happen to use today."
week: 25
publish_date: 2027-06-21
layer: Recommended (cross-cutting theme)
lens: Interoperability & Resilience
tags: [Interoperability, MCP, A2A, Resilience]
---

The easiest way to build an AI capability is to pick one platform, one model and one way of connecting things, and go. The harder question is what happens when that model is retired, a better one appears, a regulator asks where your data is processed, or the service simply isn't there on a Monday morning.

That is why I've added Interoperability & Resilience as a recommended cross-cutting theme on the four-layer model. It doesn't belong to one layer. It shows up in Intelligence (how agents connect to tools and each other), Knowledge & Data (where processing happens), Infrastructure (continuity and exit plans) and Experience (what people do when the AI isn't available). The four lenses would cover pieces of it in each layer; pulling it out as a theme makes the joins visible.

The AI stack changes every quarter. A composable, standards-based design keeps options open and operations running.

## Standards are the cheapest exit plan

Two open protocols now do most of the heavy lifting.

**Model Context Protocol (MCP)** is an open-source standard for connecting AI applications to data, tools and workflows. The project's own description is a good one: "Think of MCP like a USB-C port for AI applications." In December 2025 Anthropic donated MCP to the Agentic AI Foundation, a directed fund under the Linux Foundation co-founded by Anthropic, Block and OpenAI, with support from Microsoft, Google, AWS and others. At that point Anthropic reported more than 10,000 active public MCP servers.

**Agent2Agent (A2A)** handles a different job: agents talking to other agents. Google launched it in April 2025, and the Linux Foundation took it on as a project that June, explicitly framing it as a way to reduce vendor lock-in. The project site describes the split simply: MCP connects an agent to tools and data; A2A connects it to other agents **[Verify: A2A specification version at publication]**.

Both are usable in the Microsoft stack today. Copilot Studio can connect agents to MCP servers (using the Streamable transport) and to external agents over A2A, and Foundry agents can use MCP tools. That means a tool you expose once through MCP can, in principle, serve Copilot Studio, Foundry and other hosts without a rebuild.

Open doesn't mean safe by default. Microsoft's guidance is blunt: only connect MCP servers you trust, confirm who operates them, and make sure changes to them are controlled. For A2A, the maker is responsible for the connected agent's data handling, quality and oversight. In Copilot Studio, MCP access runs through Power Platform connectors, so your existing data policies apply—and Agent 365 can act as the approval route for registering your own MCP servers **[Verify: Agent 365 MCP registration still preview]**.

## Model choice is now a governance decision

Model choice has arrived in the Microsoft 365 estate. Microsoft offers Claude models from Anthropic as a subprocessor in Microsoft Online Services, on by default for most commercial customers, and available across Microsoft Copilot, Researcher and Copilot Studio. Admins can restrict them to specific users or switch them off. There are boundaries worth knowing: only some Claude models are covered by EU Data Boundary processing, and none are available in sovereign clouds such as GCC High **[Verify: covered models and regions at publication]**.

In Copilot Studio, agents on the Microsoft Copilot harness can use Auto, which picks from Microsoft's recommended list and respects your provider settings, or a specific model. Microsoft suggests running the same conversations against both and comparing task completion, response time and credit use. In Microsoft Foundry, model router goes further: one endpoint that routes each request across dozens of models from several providers and, if the chosen model returns a retryable error, fails over to the next-best model automatically **[Verify: model count and preview features]**.

The practical point: model choice is no longer only about quality. It's also about data residency, cost and what you fall back to.

## Plan for the day it isn't there

Resilience is the less glamorous half of this theme. Microsoft's own documentation is clear that Foundry does not provide automatic failover or disaster recovery; it sets out multi-region patterns, warm standby, and a gateway with circuit breakers in front of model endpoints. That is the technical half.

The business half matters more. WTW's recent guidance on AI resilience puts it well: map the models, tools and systems each critical workflow depends on, agree who takes over and what they need, and let people practise taking the work back. One point deserves emphasis—check that an alternative model can actually complete the whole workflow accurately before you rely on it as a fallback. An untested fallback is a hope, not a plan.

At team level in the AI Productivity Framework, this can be as simple as writing down "if the agent is down, here's how we do it by hand". At organisation level, it means AI dependencies in the business continuity plan and tested exercises.

## Common traps

- **Hard-wiring one model** into prompts, evaluations and budgets.
- **Treating "open" as "trusted"**—an MCP server is code someone else controls.
- **Fallbacks nobody has tested**, or manual processes nobody remembers.
- **Ignoring data boundaries** when switching providers.
- **Forgetting the exit**: no record of what you'd need to move.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 Ad hoc | The organisation assumes a single vendor, with no fallback plans. |
| 2 Emerging | Dependencies are documented. |
| 3 Defined | Open standards are preferred, and manual fallback processes exist for AI outages. |
| 4 Managed | Models are routed to fit each task, and continuity plans are tested. |
| 5 Frontier | The architecture is composable, so models and tools can be swapped with little disruption. |

## Moving up a level

- **1 → 2:** For your five most-used agents, list the model, platform, connectors, MCP servers and data sources each relies on, plus the business owner. Store it with your agent inventory.
- **2 → 3:** Make MCP and A2A the default integration choice for new tools and agent hand-offs, and write a one-page manual fallback for every agent that supports a business-critical process.
- **3 → 4:** Run each critical agent's evaluation set against a second approved model, record the results, and hold a tabletop exercise where the primary service is assumed unavailable for a day.

## One measure to start with

**Percentage of business-critical agents with a documented and tested fallback in the last six months.** Take the critical agents from your inventory, check for a written fallback (manual or alternative model), and count only those exercised or evaluated recently. It exposes the gap between "we could" and "we have".

Map the dependencies. Prefer open standards. Test a second model. Practise the manual route.

The AI stack will keep changing under you, so design for swapping parts and for the day a service is unavailable—not for the vendor you happen to use today.

## Further reading

- [What is the Model Context Protocol?](https://modelcontextprotocol.io/docs/getting-started/intro) — the official introduction to MCP.
- [Donating MCP to the Agentic AI Foundation (Anthropic)](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) — why MCP moved to neutral governance.
- [A2A Protocol](https://a2a-protocol.org/latest/) — specification, SDKs and how A2A complements MCP.
- [Linux Foundation launches the Agent2Agent Protocol project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents) — the vendor-neutral home for A2A.
- [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor) — admin controls, defaults and data boundary exclusions.
- [What is model router in Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router) — routing, routing modes and automatic failover.
- [High availability and resiliency for Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/high-availability-resiliency) — shared responsibility and multi-region patterns.
- [AI resilience: how to manage the risks when AI does more (WTW)](https://www.wtwco.com/en-gb/insights/2026/11/ai-resilience-how-to-manage-the-risks-when-ai-does-more) — practical continuity planning for AI-supported work.
