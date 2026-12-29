---
title: "Intelligence: turning business skills into AI capability"
date: "5 April 2027"
published: "2027-04-05"
section: "thoughts"
order: 14
excerpt: "Anyone can buy the interface; the difference comes from turning what your organisation knows how to do into skills, tools and agents that people can trust and reuse."
tags: ["Intelligence","Agents","MCP","A2A"]
---

The easiest part of an AI programme to buy is the interface. Copilot arrives in Outlook, Teams and Word, and everyone gets the same chat box on the same day. The harder question is what sits behind it—what that box can do for your organisation that it cannot do for anyone else.

That is the Intelligence layer. In this series it covers the skills, tools and agents that turn business capabilities into things AI can do. They are built with Copilot agents and skills, Copilot Studio, Microsoft Foundry or pro-code, and connected to systems through MCP (tools and data) and A2A (agent-to-agent collaboration).

It is also where most of the differentiation lives. This is where your organisation's know-how becomes reusable AI capability. Anyone can buy the UI, but nobody else has your skills.

## Skills, tools and agents are different things

"Agent" gets used for everything, so it helps to separate three building blocks.

**A skill is packaged know-how.** The Agent Skills format describes a skill as a folder containing a `SKILL.md` file—a name, a description and instructions—optionally bundled with scripts, templates and reference material that an agent loads only when the task needs it. Anthropic created the format, and in October 2026 it was donated to the Agentic AI Foundation under the Linux Foundation. Microsoft has adopted it widely. Copilot Chat supports the agentskills.io format, so users can create a skill from a conversation or upload one **[Verify: Microsoft Support currently limits this to "Microsoft Copilot (Premium)" users—confirm licence naming before publishing]**. Agent Builder lets you add up to eight skills to a declarative agent. Foundry stores skills centrally as versioned objects, and Microsoft Agent Framework can load them at runtime.

**A tool is a way to reach a system.** The Model Context Protocol (MCP) is the open standard for connecting AI applications to data, tools and workflows; its own documentation likens it to a USB-C port for AI. Anthropic donated MCP to the Agentic AI Foundation in December 2025, with Microsoft among the supporting members. Copilot Studio can connect an agent to an existing MCP server through an onboarding wizard, and Foundry agents can call remote MCP servers as tools.

**An agent reasons and acts, and sometimes delegates.** The Agent2Agent (A2A) protocol covers that last part: how one agent hands a task to another without either exposing its internals. Google announced it in April 2025 and transferred it to the Linux Foundation that June; version 1.0 followed in March 2026. The A2A project positions the two as complementary: MCP links an agent to tools and data, while A2A links it to other agents. In Copilot Studio you can add a remote A2A agent as a connected agent, and Foundry Agent Service has a generally available A2A tool for protocol version 1.0.

## Where you build matters less than how you choose

There is no shortage of places to build. Agent Builder and declarative agents sit closest to users. Copilot Studio is the low-code platform for process and action. Microsoft Foundry (renamed from Azure AI Foundry at Ignite in November 2025) is the pro-code platform. Underneath, Microsoft Agent Framework reached version 1.0 in April 2026 as the successor to Semantic Kernel and AutoGen, with .NET and Python support and interoperability through MCP and A2A.

I wrote about how to choose between these in [A practical map of agents in the Copilot space](https://www.mcd79.com/thoughts/2026/08/12/a-practical-map-of-copilot-agents/): they are choices about control, reach and responsibility, not a ladder to climb. The same applies to protocols. Microsoft's Cloud Adoption Framework makes a sensible point here. MCP and A2A can reduce integration effort, but requiring them for every agent adds constraints you may not need. Standardise where agents genuinely share tools or cross platforms.

## The four lenses

Each layer in this series is viewed through four lenses. For Intelligence, they look like this.

- **Preparation**—mapping business processes and expertise into skills and agents, so teams stop building one-off agents that duplicate effort and can't be combined.
- **Governance**—keeping agents and tools trustworthy over time with a registry, named owners, release checks and retirement. Agent sprawl is the new shadow IT, and unmanaged tools can take actions with real consequences.
- **Human value**—deciding where human judgement sits. Agents take actions, but people stay accountable, and that boundary protects quality, trust and meaningful work.
- **Measurement**—showing whether agents actually deliver outcomes, and at what cost, so you know where to invest.

## Common traps

**Building agents before skills.** If every agent carries its own copy of the expenses policy, every policy change means editing every agent. Foundry's documentation describes exactly this duplication as the reason skills exist.

**Treating any MCP server as safe.** Microsoft's Copilot Studio guidance says to connect only to servers you trust, review the tools they expose, confirm who operates them and make sure changes are controlled. A server's operator can change what it offers after you connect.

**Mistaking a protocol for a strategy.** MCP and A2A solve plumbing. They don't decide which capabilities matter. Simon Willison argues that MCP tools are easier to audit than open shell access—a design benefit, not a business case.

**Treating autonomy as the goal.** More autonomy means clearer boundaries, permissions, monitoring and ownership. It should be earned by the work, not assumed.

## Where are you today?

The full five-level rubrics follow in each lens post. For now, this is what Level 3 (Defined) looks like for each lens.

| Lens | Level 3 · Defined |
|---|---|
| Preparation | A business capability map shows prioritised skills, platform choices are standard, and the first reusable MCP servers cover core systems. |
| Governance | A registry records owners and risk tiers, releases are checked, and MCP servers are approved before use. |
| Human value | Human-in-the-loop patterns are defined for each risk tier, and experts help design skills. |
| Measurement | Key agents have evaluation sets, and task success and escalation are tracked. |

## Moving up a level

- **From Emerging to Defined (Preparation):** take your existing agent backlog and group it against your top ten business capabilities. Where three ideas need the same system, build one MCP server rather than three connectors.
- **From Ad hoc to Emerging (Governance):** start a simple register—agent, owner, purpose, systems touched, last review—before you buy any tooling. At team level this is a shared list; at organisation level it becomes the agent registry.
- **From Defined to Managed (Measurement):** add a small evaluation set to each production agent, so every change to instructions, model or tools is tested before release.

## One measure to start with

**Skill reuse rate:** the share of production agents that use at least one shared skill or approved MCP server rather than a private, embedded copy. Count it from your register: list each agent's skills and tools, then mark which come from a shared catalogue. A low number tells you the organisation is building agents, not capability.

Start with the work, not the platform. Name the capabilities that matter. Package the know-how once. Connect systems once. Decide who owns each agent before it ships.

Anyone can buy the interface; the difference comes from turning what your organisation knows how to do into skills, tools and agents that people can trust and reuse.

## Further reading

- [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/getting-started/intro) — the official introduction to MCP and its ecosystem.
- [A2A Protocol](https://a2a-protocol.org/latest/) — the official A2A documentation, including how it works alongside MCP.
- [Agentic AI Foundation announces four new projects](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) — Linux Foundation release covering Agent Skills joining MCP and A2A under neutral governance.
- [Microsoft Agent Framework Version 1.0](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/) — what shipped in the 1.0 release, including MCP, A2A and skills.
- [Operational standards for AI agents](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards) — Cloud Adoption Framework guidance, including a measured view on interoperability standards.
- [Stateless MCP has recaptured my interest](https://simonwillison.net/2026/Jul/31/stateless-mcp/) — Simon Willison on the 2026 MCP specification and why MCP is easier to reason about than open shell access.
- [A practical map of agents in the Copilot space](https://www.mcd79.com/thoughts/2026/08/12/a-practical-map-of-copilot-agents/) — my earlier post on choosing between Agent Builder, declarative agents, Copilot Studio and custom engine agents.
