---
title: "Intelligence · Governance: taming agent sprawl"
date: "19 April 2027"
published: "2027-04-19"
section: "thoughts"
order: 16
excerpt: "Agent governance is not about stopping people building—it is about always knowing what exists, who owns it, what it can do and when it should stop."
tags: ["Intelligence","Agent governance","Agent 365","Copilot Studio"]
---

The easiest way to govern agents is to stop people building them. It is also the quickest way to push them towards tools you can't see. The harder question is how to let people build and still know what exists, who owns it and what it is allowed to do.

Agent sprawl is the new shadow IT. The difference is that an unmanaged spreadsheet sits there; an unmanaged agent can send, update and approve.

Governance for the Intelligence layer is about keeping agents and tools trustworthy over time: a registry, named owners, approval and certification, version control, evaluation before release, tool permissions and retirement.

## Sprawl is an ownership problem first

Microsoft's Cloud Adoption Framework puts it plainly: agents fail more often from unclear ownership than from technical problems. Its operating model gives the business function that relies on an agent ownership of its outcomes and its residual risk. Platform teams manage the shared platform; they do not own every agent built on it. And an employee-created agent that becomes business-critical needs formal ownership and operational accountability.

That last point is where sprawl really starts. Microsoft MVP Samir Daoudi describes the pattern well: an agent built by an enthusiast, shared through Teams, still running months after its builder has moved on, connected to content nobody has reviewed since. His remedy is deliberately light—a register, a short checklist before sharing and a quarterly review. That is a good Level 2, not yet a system.

Microsoft's own Copilot Studio blog cites a figure that should focus minds: 29% of employees have used unsanctioned AI agents for work **[Verify: the blog attributes this to Microsoft research but doesn't link the underlying study—find the primary source or drop the figure]**.

## Zones, not a single gate

A single approval gate for every agent fails both ways. Too strict, and makers go elsewhere; the Cloud Adoption Framework warns that standards that restrict too much push creators towards unapproved tools. Too loose, and risk goes unmanaged.

Microsoft's Copilot Studio guidance offers a zoned model instead:

- **Zone 1, citizen development.** Personal and team agents over content people can already access, with read-only permissions, kept private.
- **Zone 2, partnered development.** IT-approved makers building for other teams, with IT-managed review and secure, managed environments.
- **Zone 3, professional development.** Mission-critical agents built by professional developers with organisational ALM and the strongest controls.

The platform controls map onto those zones. Environment routing gives makers personal developer environments rather than the default one. Data policies in the Power Platform admin center govern authentication, knowledge sources, connectors, HTTP requests, channels and triggers—and since early 2025 they apply to every agent in scope, with no per-agent exemptions. Because MCP access in Copilot Studio runs through Power Platform connectors, those same data policies also regulate which MCP servers and tools agents can reach.

## One registry, many control planes

Visibility is the second job. The Cloud Adoption Framework is careful here: centralised visibility doesn't require central approval of every agent. Every agent should be discoverable, and every inventory entry should name an accountable owner and a risk classification.

Microsoft Agent 365 is Microsoft's answer to the visibility question. Its agent registry in the Microsoft 365 admin center lists agents from Microsoft, partners and your own teams, with ownership, usage and risk signals from Entra, Purview and Defender. It shows agents without owners and lets you reassign them, controls which plugins, skills and MCP servers agents can use, and applies policy templates to new agents. Developers can also register their own MCP servers through the Agent 365 CLI for admin review and approval before they appear in Copilot Studio **[Verify: BYO MCP server registration is marked preview]**.

Read the licensing carefully: Microsoft Learn describes Agent 365 as per-user, included in Microsoft 365 E7 and available as an add-on to E5 and some other plans **[Verify: confirm current plans and pricing before publishing]**. Agents outside its coverage still need their platform's own inventory, merged into one view.

Identity is the third piece. Microsoft Entra Agent ID gives agents their own identities, created from blueprints, with a human sponsor accountable for each one. Conditional Access, ID Protection and lifecycle workflows can then apply to agents as they do to people. The Cloud Adoption Framework's example is worth repeating: an agent that summarises support tickets needs read access to the ticketing system, not write access.

## Govern change, not just creation

Sprawl accumulates through small changes. The Cloud Adoption Framework's operational standards suggest re-evaluating an agent when its model, instructions or permissions change; keeping enough version history to restore an approved configuration; and defining retirement conditions such as loss of business ownership, unacceptable risk or insufficient value. Retirement should disable execution and revoke permissions, not just hide the agent.

MCP servers need the same treatment. Microsoft's guidance is to connect only to servers you trust, confirm who operates them and make sure changes to them are controlled—because the tools on the other end can change after you approve them.

## Common traps

- **Counting agents instead of risk.** A hundred personal agents matter less than one autonomous agent with write access to finance.
- **Treating the registry as the control.** A list records; it doesn't prevent. Data policies, identities and permissions do that.
- **Forgetting tools.** Governing agents while ignoring the MCP servers they call leaves the door open.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Nobody knows how many agents exist, and none have owners. |
| 2 · Emerging | A partial inventory exists, and approvals are manual. |
| 3 · Defined | A registry records owners and risk tiers, releases are checked, and MCP servers are approved before use. |
| 4 · Managed | Evaluation gates are automated, ALM pipelines are in place, agents are recertified regularly, and unused agents are retired. |
| 5 · Frontier | Governance is built into the platform through policy-as-code and real-time oversight of agent actions, with trust agreements for A2A across organisations. |

## Moving up a level

- **Ad hoc to Emerging:** export what the admin centres already show you and build a single register with owner, purpose, systems touched and last review date. At team level, a shared list is fine.
- **Emerging to Defined:** agree three risk tiers based on autonomy and the impact of a wrong action, record a tier for every agent, and require approval before any new MCP server is used.
- **Defined to Managed:** move releases into ALM pipelines with an evaluation gate, schedule recertification by tier, and retire agents with no owner or no use for a full quarter.

## One measure to start with

**Owned-agent coverage:** the percentage of agents in your registry with a named, active owner and a recorded risk tier. Agent 365's registry reports agents without owners; for other platforms, compare owner names against your directory each month. If this number isn't close to 100%, nothing else in your governance model is reliable.

Let people build. Make every agent visible. Give every one an owner and a risk tier. Grant the least access that does the job. Retire what nobody owns.

Agent governance is not about stopping people building—it is about always knowing what exists, who owns it, what it can do and when it should stop.

## Further reading

- [Architecture and governance for AI agents](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/architecture-governance) — Cloud Adoption Framework guidance on risk-based governance, inventory, identity and least privilege.
- [Implement a zoned governance strategy](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase2) — Microsoft's three-zone model for Copilot Studio and the controls at each level.
- [Overview of Microsoft Agent 365](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) — the registry, governance, security and business value capabilities.
- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) — agent identities, blueprints and how Entra controls extend to agents.
- [Where do I govern my Copilot Studio agents?](https://techcommunity.microsoft.com/blog/copilot-studio-blog/where-do-i-govern-my-copilot-studio-agents/4572592) — Copilot Studio team blog mapping governance outcomes to the admin who owns each one.
- [Who is responsible for governing Microsoft 365 Copilot agents?](https://www.copilot-365.com/blog/governing-copilot-studio-agents.html) — Samir Daoudi (MVP) on orphaned agents and a lightweight register-and-review approach.
- [Operational standards for AI agents](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards) — change management, versioning and retirement standards for agents.
