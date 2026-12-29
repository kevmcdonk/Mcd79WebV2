---
title: "Intelligence · Preparation: mapping your business capabilities to skills"
date: "12 April 2027"
published: "2027-04-12"
section: "thoughts"
order: 15
excerpt: "Agents built from a capability map become reusable organisational skill; agents built from a list of ideas become a pile of one-offs."
tags: ["Intelligence","Capability mapping","Agent Skills","MCP"]
---

The easiest way to start with agents is to ask people what they would like to build. You will get a long list within a week. The harder question is what the organisation actually does—and which of those things deserve to become reusable AI capability.

Without that second question, teams build one-off agents that duplicate effort and can't be combined. Three departments each wire up their own connection to the same finance system. Five agents each carry a slightly different copy of the travel policy. Nothing is wrong with any single agent. The problem is the pile.

Preparation for the Intelligence layer is about mapping business processes and expertise into skills and agents: a capability inventory, prioritised use cases, a reusable skills catalogue, MCP servers for key systems, A2A patterns, platform choices and development environments.

## Start with capabilities, not agent ideas

Business architects have a well-tested tool for this. A business capability is what the organisation does—"Claims Management", "Supplier Onboarding"—described without saying how, by whom or with which system. The TOGAF Series Guide to Business Capabilities and the BIZBOK Guide share that definition, and both warn against copying the org chart onto the map. Structures change; capabilities rarely do.

You don't need a six-level enterprise model to use the idea. Practitioner guidance, such as Dotwork's walkthrough of the TOGAF and BIZBOK material, suggests building levels one and two across the business and only going deeper where a decision needs it. Then rate each capability on two things: how important it is and how well it works today.

Once agent ideas are placed against that map, patterns appear. Three ideas cluster on the same capability. Two teams want the same system. A high-importance, poorly performing capability has no ideas at all. That is the conversation you want.

## Decide whether it needs an agent at all

Not every capability gap needs an agent. Microsoft's Cloud Adoption Framework is refreshingly direct about this. Structured, predictable tasks fit rule-based automation such as Power Automate or Copilot Studio workflows. Questions over organisational knowledge fit retrieval-augmented generation. Agents earn their place where AI must reason about information and decide or coordinate actions.

The same guidance offers a sensible prioritisation lens: business impact, user desirability and technical feasibility. Feasibility includes a question too many backlogs skip—what happens when the agent gets it wrong? A reversible, contained mistake is a very different proposition from a payment or a customer commitment.

## Package expertise as skills, systems as tools

This is the step that turns a map into capability.

**Expertise becomes skills.** A skill packages procedural know-how—instructions, plus any scripts, templates or reference files—so agents load it when relevant. Microsoft now supports the open Agent Skills format across Copilot Chat, Agent Builder, Copilot Studio, Foundry and Agent Framework. Foundry's documentation puts the case well: when every agent embeds the same escalation policy in its own prompt, a policy change means updating and redeploying every one of them. A shared, versioned skill fixes that.

**Systems become tools.** For each core system on your map, aim for one well-described MCP server, not one connector per agent. In Copilot Studio, the MCP onboarding wizard asks for a server name, description and URL, and the orchestrator uses that description to decide when to call the server—so write it as carefully as you would an API contract. Copilot Studio supports the Streamable transport, and no longer supports SSE for MCP after August 2025. In Foundry, toolboxes can bundle tools, including MCP servers and A2A connections, behind a single MCP-compatible endpoint for reuse across agents **[Verify: check toolbox release status before publishing]**.

**Agents you don't own become A2A connections.** Where a partner or another platform already has a capable agent, connect to it over A2A rather than rebuilding it. Microsoft's guidance is clear that you remain responsible for reviewing what those external agents do with your data.

## Choose the route from the work backwards

With capabilities, skills and tools in view, platform choice becomes simpler. In [A practical map of agents in the Copilot space](https://www.mcd79.com/thoughts/2026/08/12/a-practical-map-of-copilot-agents/) I suggested four questions—knowledge, action, control and consequence—and starting with the least complex agent that can safely deliver the outcome.

Microsoft's own comparison of declarative and custom engine agents lines up with that. Declarative agents use Copilot's orchestrator and models and inherit Microsoft 365's security, compliance and responsible AI requirements. Custom engine agents suit custom orchestration, your own models, proactive behaviour or reach beyond Microsoft 365—but you take on compliance, security and responsible AI yourself. The Cloud Adoption Framework frames the build options similarly: Copilot Studio as SaaS low-code, Microsoft Foundry as PaaS pro-code.

Whatever you choose, decide the environments and lifecycle up front: where makers experiment, how agents move to test and production, and who approves the move.

## Common traps

- **A map that mirrors the org chart.** It will be wrong after the next restructure, and it hides duplication across departments.
- **A catalogue nobody can find.** A skills library only works if builders can discover it from the tools they already use.
- **One MCP server per agent.** That rebuilds the integration sprawl MCP was meant to remove.
- **Vague tool descriptions.** Copilot Studio's orchestrator uses the server description to decide whether to call it, so a vague one undermines every agent that depends on it.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Individuals experiment, and there is no inventory of use cases or skills. |
| 2 · Emerging | A use case backlog exists, and each team builds a few agents with different tools. |
| 3 · Defined | A business capability map shows prioritised skills, platform choices are standard, and the first reusable MCP servers cover core systems. |
| 4 · Managed | A shared catalogue of skills and tools is reused across agents, A2A patterns are defined, and environments and ALM are in place. |
| 5 · Frontier | Capabilities are designed to be agent-ready by default. New systems ship with MCP interfaces, and agents combine skills across the organisation and its partners. |

## Moving up a level

- **Ad hoc to Emerging:** collect every agent idea and experiment into one backlog, with an owner and a one-line outcome for each. At team level, a shared list is enough.
- **Emerging to Defined:** run a half-day workshop with business leaders to draft level-one and level-two capabilities, place the backlog against them, and pick the two core systems that most ideas depend on. Build those MCP servers first.
- **Defined to Managed:** publish a skills and tools catalogue, require new agents to check it before building, and agree a standard path from development to production environments.

## One measure to start with

**Capability coverage:** the share of your top 20 prioritised capabilities that have at least one approved, reusable skill or MCP server in the catalogue. Take the list from your capability map and check each against the catalogue each quarter. It shows whether you are building capability or just building agents.

Map what the business does. Rate what matters. Package the know-how once. Connect each core system once. Then let agents combine them.

Agents built from a capability map become reusable organisational skill; agents built from a list of ideas become a pile of one-offs.

## Further reading

- [Organizational readiness for AI agents](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organizational-readiness) — Cloud Adoption Framework guidance on ownership, prioritisation and ROI for agents.
- [Compare declarative and custom engine agents](https://learn.microsoft.com/en-us/plugins/agents-overview) — Microsoft's comparison of the two approaches and when to use each.
- [Connect your agent to an existing MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent) — how Copilot Studio connects to MCP servers, including transport and trust guidance.
- [Use skills with Microsoft Foundry agents](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/skills) — why versioned skills reduce duplication across agents.
- [Business capability map: how to build one](https://dotwork.com/enterprise-architecture/capability-map) — a practitioner walkthrough of TOGAF and BIZBOK guidance on capability maps.
- [Agent Skills specification](https://agentskills.io/specification) — the open format for packaging skills.
- [A practical map of agents in the Copilot space](https://www.mcd79.com/thoughts/2026/08/12/a-practical-map-of-copilot-agents/) — my earlier post on choosing the right kind of agent.
