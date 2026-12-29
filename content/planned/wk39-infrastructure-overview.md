---
title: "Infrastructure: guardrails that let AI run safely"
date: "27 September 2027"
published: "2027-09-27"
section: "thoughts"
order: 39
excerpt: "Guardrails are not the brakes on AI adoption—they are what lets you keep your foot on the accelerator."
tags: ["Infrastructure","Security","Governance","Zero Trust"]
---

The easiest way to talk about AI security is to list products. Purview, Entra, Defender, a dashboard or two. The harder question is whether those controls let people keep working with AI safely when something changes—a new agent, a new regulation, a new kind of attack.

That is what this layer of the framework is about. Infrastructure is the guardrails that let AI keep working safely: identity (including agent identities), Purview labelling and DLP, Defender, audit, environment strategy, regulatory compliance and platform operations. It is the least glamorous of the four layers. It is also the one that can stop everything else.

Strong guardrails let you innovate faster and with confidence. A failure here can pause everything above it. If a Copilot pilot is paused because someone finds a salary spreadsheet in a response, that is an infrastructure failure showing up in the experience layer.

## Guardrails, not gates

It is tempting to treat this layer as a set of gates: things IT must sign off before anyone gets a licence. That framing tends to produce long delays followed by a rushed launch. A better framing is guardrails—controls that let people move at speed because the edges are clear.

Microsoft's own guidance leans the same way. Its Zero Trust guidance for Microsoft Copilot describes seven layers of protection—data protection, identity and access, app protection, device management, threat protection, secure collaboration in Teams and user permissions to data—and suggests applying protections and deploying Copilot in parallel rather than waiting for perfection. If you are not using a protection yet, it recommends piloting it before assigning licences; if you are, use the step as a checklist.

## What sits in the layer

Microsoft groups much of this under what it now calls Copilot controls **[Verify: naming—Learn pages use "Copilot controls"; earlier marketing used "Copilot Control System"]**. It has three pillars: security and governance, management controls, and measurement and reporting. The security and governance pillar focuses on data security, AI security, and compliance and privacy.

In practice, the main building blocks are:

- **Identity.** Conditional Access, MFA and least privilege for people, and now for agents too. Microsoft Entra Agent ID extends Entra's identity, access, governance and audit capabilities to AI agents, including agents built outside Microsoft. **[Verify: Agent ID / Agent 365 licensing—Learn says Agent ID is available to all Entra customers, while extending security features to agents requires Microsoft 365 E7 or the Agent 365 add-on]**
- **Data protection.** Sensitivity labels, Purview DLP and data security posture management. DLP now has a dedicated location for Microsoft 365 Copilot and Copilot Chat that can stop labelled content being processed, or stop prompts containing sensitive information types from being answered or sent to web search.
- **Threat protection.** Defender for the tenant, and Defender for Cloud's AI threat protection for apps you build on Azure AI and Foundry.
- **Audit and compliance.** Purview Audit records Copilot and agent interactions automatically when auditing is on, and Compliance Manager offers AI regulation templates.
- **Platform operations.** A Power Platform environment strategy, so agents and apps are built and released somewhere governed.

The Microsoft Security Dashboard for AI pulls signals from Entra, Defender and Purview into one view for security leaders. It is a useful place to see whether the layer is joined up.

## The four lenses on this layer

Over the next four weeks I'll take each lens in turn.

**Preparation** is the baseline you need before you scale: identity, agent identities, labels and DLP, environments, audit, data residency, a threat model for agents (including MCP and A2A connections) and an AI risk assessment. The NCSC's guidelines for secure AI system development are a good outside reference here.

**Governance** is continuous assurance. Policies, risk and compliance management, audit and eDiscovery, incident response, access reviews, vendor reviews and a governance board. The regulatory picture has shifted: the EU's Digital Omnibus on AI moved the high-risk obligations to December 2027 and August 2028. **[Verify: EU AI Act dates at time of publishing]**

**Human value** is people as part of the guardrail. Most AI-specific risks—prompt injection, oversharing—are made worse or better by what people do and whether they feel safe reporting it.

**Measurement** is proving the guardrails work: label and DLP coverage, AI incidents and time to resolve, risky prompts blocked, over-privileged agents and audit findings.

## Common traps

A few patterns come up again and again:

- **Buying the tool and calling it the control.** A DLP policy in simulation mode is a report, not a guardrail. Microsoft's default Copilot DLP policy starts in simulation mode for exactly this reason—it is designed to be reviewed and then switched on.
- **Securing people but not agents.** If an agent runs with a shared service account or a borrowed user identity, none of your human-focused policies apply properly.
- **Treating compliance as a one-off.** Regulations, threats and the products themselves are moving every quarter.
- **Leaving the business out.** Security teams can't decide what is "Highly Confidential" on their own.

At team level, this often looks like one admin quietly holding the whole thing together. At organisation level, it needs to be someone's job.

## Where are you today?

Use the Level 3 "Defined" descriptor for each lens as a quick test. If you can say yes to all four, you have a solid foundation.

| Lens | Level 3 · Defined looks like |
|---|---|
| Preparation | Baseline AI controls are documented (labels, DLP, environments, audit), and agents have a threat model. |
| Governance | An AI governance board is in place, with a risk register, compliance mapping and an incident process that covers AI. |
| Human value | Responsible AI and security training is role-based, and there is an easy way to report concerns. |
| Measurement | Coverage metrics and AI incidents are reported regularly. |

## Moving up a level

- **From Emerging to Defined (Preparation):** write down your baseline—which labels, which DLP rules, which environments, which audit settings—and check it against Microsoft's Zero Trust steps for Copilot.
- **From Defined to Managed (Preparation):** give agents their own identities with least privilege rather than borrowed user or service accounts, using Entra Agent ID where your licensing allows.
- **From Emerging to Defined (Governance):** set up a small AI governance board with a risk register and an incident process that explicitly covers AI.

## One measure to start with

**Percentage of Copilot-licensed users covered by an enforced (not simulated) Copilot DLP policy.** Pull the policy scope and mode from Purview DLP, compare it with Copilot licence assignment in the Microsoft 365 admin center, and track it monthly. It is a simple number that shows whether your guardrails exist on paper or in practice.

Start with the baseline. Give agents their own identities. Switch policies from simulation to enforcement. Name an owner. Measure one thing.

Guardrails are not the brakes on AI adoption—they are what lets you keep your foot on the accelerator.

## Further reading

- [Copilot controls overview (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/implement/copilot-controls-overview) — Microsoft's three-pillar framework for securing, managing and measuring Copilot and agents.
- [Apply principles of Zero Trust to Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/security/zero-trust/copilots/zero-trust-microsoft-365-copilot) — the seven layers of protection, with E3 and E5 paths.
- [What is Microsoft Entra Agent ID? (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) — identity, access and governance for AI agents.
- [Microsoft Security Dashboard for AI (Microsoft Learn)](https://learn.microsoft.com/en-us/security/security-for-ai/security-dashboard-for-ai) — one view of AI risk across Entra, Defender and Purview.
- [Guidelines for secure AI system development (NCSC)](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) — the four-stage lifecycle view from the UK's NCSC and international partners.
- [Digital Omnibus on AI (European Parliament Legislative Train)](https://www.europarl.europa.eu/legislative-train/package-digital-omnibus/file-digital-omnibus-on-ai) — the current state of EU AI Act timelines.
