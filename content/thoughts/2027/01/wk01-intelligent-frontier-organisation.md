---
title: "The Intelligence Framework: a four-layer model for 2027"
standfirst: "A Frontier organisation is not one that just bought the most AI but is one that built the layers underneath it to work together."
week: 1
publish_date: 2027-01-04
layer: "All layers (series introduction)"
lens: "All four lenses"
tags: [frontier-firm, framework, maturity, copilot]
---

The easiest way to describe an AI programme is by what it has switched on. The harder question is what has to be true underneath for any of it to keep working.

Most organisations now have Copilot in some form, a handful of agents and a governance deck. Far fewer can say how those pieces fit together, or which one is holding the others back.

So this year I am writing one post a week on a single model: the Intelligence Framework. It is a way of seeing the whole system that is needed to get the most from AI, especially in the world of Copilot.

## Why a framework and why now

Microsoft's 2025 Work Trend Index described a journey to the "Frontier Firm" in three phases: AI as an assistant, then agents joining teams as digital colleagues, then people setting direction for agents that run whole processes. The detail I keep coming back to is that Microsoft calls it "not a strictly linear progression". Most organisations will be in all three at once.

You cannot manage a mixed picture like that with one adoption percentage. You need to see where the constraint sits.

My AI Productivity Framework looks at the same challenge by level of the organisation—personal, team, department, organisation. This model looks at it by layer of the stack. They are meant to be used together.

## Four layers

### Experience

Experience is the Copilot surface where people work: Microsoft Copilot, Copilot Chat, Copilot in Teams, Outlook and the Office apps, and the agents that appear in the flow of work. Value is won or lost here, because it is the only layer most people ever see. Microsoft now releases changes to Copilot, Teams and other Microsoft 365 services through three audiences:
- Frontier (opt-in preview)
- Standard release (the default)
- Deferred release (roughly 30 days later for major updates)

The Microsoft 365 Apps stay on their own update channels, and Targeted release retires for commercial clouds in January 2027 - see (Microsoft Learn announcement)[https://learn.microsoft.com/en-us/microsoft-365/change-management/targeted-release-retirement?view=o365-worldwide].

### Intelligence

Intelligence is the skills, tools and agents that turn what your organisation knows how to do into something AI can do. They are built with Copilot agents, Copilot Studio, Microsoft Foundry or pro-code, and connected through open standards. MCP connects an agent to tools and data; A2A lets independent agents discover each other and delegate work. Both now sit under the Linux Foundation's Agentic AI Foundation (AAIF)—MCP since December 2025, A2A since August 2026—alongside Agent Skills. This is the layer competitors cannot buy - anyone can license the interface, but nobody else has your skills.

### Knowledge and data

Knowledge & Data is what powers the intelligence - SharePoint, OneDrive and Teams content, Microsoft Graph, connectors, Dataverse, Fabric, semantic models and memory. AI is only as good as what it is grounded on. Stale content produces confident wrong answers.

### Infrastructure

Infrastructure is the guardrails: 
- Identity (including agent identities)
- Purview labelling and DLP
- Defender, audit, environments and regulatory compliance. 

Microsoft's Copilot controls framework is a useful anchor here, with three pillars - security and governance, management controls, and measurement and reporting. Strong guardrails are what let you go faster.

## Four lenses and five levels

Every layer is viewed through the same four lenses: 
- **Preparation** (what needs to be in place to deliver)
- **Governance** (what keeps it supported over time)
- **Human value** (why the human element matters) 
- **Measurement** (the indicators of successful use)

Each of the sixteen cells has a five-level rubric:
- Ad hoc
- Emerging
- Defined
- Managed
- Frontier

Next week's post explains how to score them honestly.

## What I have added

Four layers and four lenses cover the core. Looking at where AI programmes commonly stall, I have added:

- **Strategy & Leadership**, a layer above Experience. It is the "why" that directs the other four.
- **Economics & FinOps** and **Lifecycle & Operations (AgentOps)**, two extra lenses for every layer. Agents move spend from licences to consumption, and agents that are built and then forgotten become liabilities.
- **Four cross-cutting themes**: Work & Process Redesign; Skills, Culture & Change; Responsible AI & Ethics; and Interoperability & Resilience.

## The year ahead

Each quarter focuses on one layer, with the recommended areas spread through the year and a self-assessment checkpoint at the end of each quarter.

- **Q1 · Foundations & Experience (weeks 1–13).** The model, the rubrics, strategy and leadership, the Experience layer and its lenses, accessibility, human-agent teams and AI fluency.
- **Q2 · Intelligence (weeks 14–26).** Capability mapping, agent sprawl, keeping people in the loop and evaluation, plus deep dives on MCP, A2A, platform choice, AgentOps, AI FinOps and interoperability. Week 26 is the half-year checkpoint.
- **Q3 · Knowledge & Data (weeks 27–38).** AI-ready content, freshness, curation and knowledge health, then structured data, connectors, taxonomy, memory and responsible AI.
- **Q4 · Infrastructure and bringing it together (weeks 39–52).** Baseline controls, continuous assurance, people as part of the guardrail, agent identity, securing MCP and A2A, regulation and incident response—then an end-to-end scenario, a combined scorecard, a review of the year and a look at 2028.

## Common traps

**Treating the layers as teams.** Experience is not "the adoption team" and Infrastructure is not "security". Each layer needs owners, but the value is in the joins.

**Starting at the top of the stack.** A polished Experience on overshared content is a faster route to an incident.

**Chasing level five everywhere.** Frontier is a description of a mature cell, not a target for every one.

## Where are you today?

For a first pass, read the Preparation lens for each layer. If the Ad-hoc column sounds familiar, that layer is your starting point; the Defined column is a sensible first target. The full rubrics follow in each layer's posts.

| Layer | 1 · Ad hoc | 3 · Defined |
|---|---|---|
| Experience | Licences go to enthusiasts on request. There are no defined scenarios, and people find features by chance. | There is a persona-based rollout plan, apps are on supported channels, a champions network is active and each role has onboarding content. |
| Intelligence | Individuals experiment, and there is no inventory of use cases or skills. | A business capability map shows prioritised skills, platform choices are standard, and the first reusable MCP servers cover core systems. |
| Knowledge & Data | Content has sprawled, nobody knows which sources are authoritative, and the level of oversharing is unknown. | Each domain has identified authoritative sources, information architecture and metadata follow standards, and key systems are connected. |
| Infrastructure | Tenant settings are on defaults, and there is no AI-specific risk assessment. | Baseline AI controls are documented (labels, DLP, environments, audit), and agents have a threat model. |

## Moving up a level

- **From Ad hoc to Emerging:** name one owner for each layer this month, even if they are part-time. A layer without an owner stays at level one.
- **From Emerging to Defined:** check your release preferences before Targeted release goes. Decide who sits in Frontier, who stays on Standard release and who needs Deferred release, and write down why.
- **From Defined to Managed:** hold one quarterly review that looks at all four layers together, so a Knowledge & Data gap is seen as a reason Experience scores are stuck—not as someone else's problem.

## One measure to start with

**Number of layers with a named owner and a current score.** List the four layers (five, with Strategy & Leadership). For each, record an owner and a 1–5 score for each lens with one line of evidence. Count how many are complete. Most organisations start at one or two, and that number alone starts the right conversation.

Pick an owner for each layer. Score one lens honestly. Find the weakest join. Fix that before adding anything new. Follow along each week.

A Frontier organisation is not one that bought the most AI; it is one that built the layers underneath it to work together.

## Further reading

- [2025: The year the Frontier Firm is born — Microsoft Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born) — the three phases, the "agent boss" and why the journey is not linear.
- [Copilot controls overview — Microsoft Learn](https://learn.microsoft.com/en-us/copilot/implement/copilot-controls-overview) — Microsoft's three pillars for securing, managing and measuring Copilot and agents.
- [Configure Standard and Deferred release options for Microsoft 365 — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options?view=o365-worldwide) — the Frontier, Standard and Deferred release model and the Targeted release retirement.
- [What is Microsoft Foundry? — Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) — the pro-code end of the Intelligence layer, and how the platform was renamed.
- [Linux Foundation announces the Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) — MCP's move to neutral governance, with Microsoft among the platinum members.
- [A2A joins AAIF's open agentic stack — Agentic AI Foundation](https://aaif.io/blog/a2a-joins-aaif) — how A2A and MCP fit different layers of the agent stack.
- [AAIF announces Agent Skills, Open Responses, OpenEnv and OpenSandbox — Linux Foundation](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) — Agent Skills as an open format for portable know-how.
- [Why AI productivity needs a framework — Mcd79](https://www.mcd79.com/thoughts/2026/08/12/why-ai-productivity-needs-a-framework/) — the personal, team, department and organisation levels this model sits alongside.
