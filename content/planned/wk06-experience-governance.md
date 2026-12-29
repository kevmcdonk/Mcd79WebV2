---
title: "Experience · Governance: curating what people see"
date: "8 February 2027"
published: "2027-02-08"
section: "thoughts"
order: 6
excerpt: "People trust the Copilot experience when it is curated: fewer, better agents, predictable change and a clear place to get help."
tags: ["Copilot","Governance","Agents","Agent 365"]
---

The easiest way to govern the Copilot experience is to leave the defaults on and react when something goes wrong. The harder question is what people should see when they open Copilot—and who decided.

Governance at the Experience layer is not mainly about security—that comes later, in the Infrastructure layer. Here it is about curation: which agents are published, pinned or blocked, how new features are released, where feedback goes, how people get support, and what the acceptable use policy actually says.

Without curation the surface becomes cluttered, inconsistent and risky. People trust it when they know what has been approved and where to get help.

## Curation is a user experience decision

Every agent on the Plugins page—what used to be the Agent Store—competes for attention **[Verify: Plugins naming is current]**. Allowing everything does not give people more choice. It gives them a harder search, duplicate agents that disagree, and no way to tell which ones the organisation stands behind.

My earlier [map of Copilot agents](https://www.mcd79.com/thoughts/2026/08/12/a-practical-map-of-copilot-agents/) argued for choosing agents from the work backwards. The same principle applies to the catalogue. Ask of every agent: who is it for, who owns it, what does it touch, and what happens when it is wrong?

## The controls you already have

Most of the levers now sit in the Microsoft 365 admin center.

- **Which kinds of agent are allowed.** Agent settings let admins allow agents and plugins built by Microsoft, by your organisation and by external publishers—separately. If a category is switched off, those items don't appear in the store, although Microsoft-built ones stay visible but cannot be installed.
- **Who can use and share them.** User access can be set to all users, no users or specific groups. Sharing controls apply to Agent Builder agents.
- **Approval before publishing.** Makers submit Agent Builder and Copilot Studio agents to the organisational catalogue; admins review the details and either publish or reject them. One detail is easy to miss: changes a maker publishes in Agent Builder do not flow automatically to the catalogue version. They must be resubmitted and approved again.
- **Available versus installed versus pinned.** Admins can make an agent available to one group, preinstall it for another, pin it, and rank the pinned list. Blocking an agent also removes it from people who already installed it.
- **Housekeeping at scale.** Agent management rules can reassign ownerless Agent Builder agents to the previous owner's manager, block ownerless agents with no usage, and reject publishing requests that have sat too long.

For organisations that need a broader control plane, Microsoft Agent 365 is now generally available on a per-user licence. Microsoft describes it as an observability platform that brings agent ownership, usage and risk signals into one registry, including agents from other platforms **[Verify: licensing, plan inclusion and feature availability at publication]**. Some registry views, such as the Risks column and Security tab, need a Microsoft E7 or Agent 365 licence.

As Microsoft MVP Samir Daoudi argues, the gap is rarely the tools; it is whether anyone has configured them and kept using them. His lightweight answer is an agent register, a short publishing checklist, admin controls switched on and a quarterly review.

## Release change on purpose

The Copilot surface changes every month. Governance means deciding how that change reaches people.

Microsoft's release model for Microsoft 365 services, including Copilot, now has three audiences. **Frontier** is opt-in preview access before general availability. **Standard release** is the default, with features arriving at general availability. **Deferred release** delays eligible major updates by around 30 days for people who need more preparation. Targeted release is being retired in January 2027 for commercial clouds **[Verify: retirement completed as planned]**. Microsoft 365 Apps on the desktop still follow their own update channels.

A sensible ring pattern follows from that:

- a small Frontier group of champions and IT staff to evaluate what is coming;
- most people on Standard release;
- business-critical teams on Deferred release where the extra 30 days helps support and communications catch up.

Pair that with roadmap triage. Significant changes appear on the Microsoft Copilot Roadmap and then in Message center, where major updates are tagged. Someone should own both and decide: switch on, hold, or prepare people first.

## Support, feedback and acceptable use

Curation fails if people do not know where to go.

The public sector evidence is consistent. The Department for Business and Trade found that uncertainty about security and acceptable use made some users cautious. The Home Office pointed to unclear guidance on data protection impact assessments and called for clearer governance. In the same evaluation, only 24% of Copilot Chat users knew where to get support, compared with 69% of licensed users.

Three steps help:

- **Put the policy where people work.** Microsoft's onboarding experience can link to your AI usage policy.
- **Close the feedback loop.** Admins control whether people can send feedback, and whether agent feedback is shared with the agent's developer. Decide both, then review what comes in.
- **Write support runbooks.** The helpdesk should know the difference between "not licensed", "wrong channel", "agent blocked" and "agent wrong".

The UK government's AI Playbook frames this well: users should be able to report issues and prompt a human review.

## Common traps

- **Approval without ownership.** An agent approved once, with no named owner, becomes an orphan when its maker moves on.
- **Pinning everything.** If every agent is pinned, none is.
- **A policy nobody reads.** Acceptable use written for lawyers, not for users.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Defaults are switched on, and nobody can see which agents users have or can install. |
| 2 · Emerging | An acceptable use policy is published, and admins respond to new features as they arrive. |
| 3 · Defined | There is a defined process for publishing and approving agents, roadmap triage and support runbooks. |
| 4 · Managed | Each persona has a curated catalogue, features are released in rings, and feedback is reviewed every month. |
| 5 · Frontier | The experience is managed like a product, with a named owner, a roadmap and user councils. Data decides what is surfaced or retired. |

## Moving up a level

- **From Ad hoc to Emerging:** export the agent registry, set agent and plugin access deliberately, and publish a plain-English acceptable use policy linked from onboarding.
- **From Emerging to Defined:** agree an approval checklist (purpose, owner, knowledge sources, audience), a monthly roadmap and Message center triage, and helpdesk runbooks.
- **From Defined to Managed:** curate pinned agents per persona, place people in Frontier, Standard and Deferred audiences deliberately, and review feedback and agent usage every month.

## One measure to start with

**Share of available agents with an active owner and recent use.** In the agent registry in the Microsoft 365 admin center, list every agent available to users. Count those with a named owner and at least one active user in the last 30 days (the Activity tab shows this per agent). Report the percentage monthly. Agents that fail either test are candidates for reassignment or retirement.

Decide what belongs on the front door. Give every agent an owner. Release change in rings. Make help easy to find. Then retire what nobody uses.

People trust the Copilot experience when it is curated: fewer, better agents, predictable change and a clear place to get help.

## Further reading

- [Agent settings in Microsoft 365 admin center (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings) — access, sharing, feedback, tags and management rules.
- [Understand agent details in Microsoft 365 admin center (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/agent-details) — availability versus installation, pinning, certification and activity.
- [Configure Standard and Deferred release options (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options) — the Frontier, Standard and Deferred release model.
- [Overview of Microsoft Agent 365 (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) — the registry and control plane for agents.
- [Administering and Governing Agents whitepaper v3.2 (Microsoft Tech Community)](https://techcommunity.microsoft.com/blog/copilot-studio-blog/new-updates-administering-and-governing-agents-whitepaper-v3-2/4517044) — zoned governance from personal to enterprise agents.
- [Who is responsible for governing Microsoft 365 Copilot agents? (Samir Daoudi, MVP)](https://www.copilot-365.com/blog/governing-copilot-studio-agents.html) — a lightweight register-and-review approach.
- [Discover DBT's M365 Copilot evaluation report (GOV.UK blog)](https://digitaltrade.blog.gov.uk/2025/09/25/discover-dbts-m365-copilot-evaluation-report/) — how policy uncertainty shaped user behaviour.
- [AI Playbook for the UK Government (GDS)](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government/artificial-intelligence-playbook-for-the-uk-government-html) — principles on human control and reporting issues.
