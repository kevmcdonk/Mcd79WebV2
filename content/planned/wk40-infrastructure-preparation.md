---
title: "Infrastructure · Preparation: baseline controls before you scale"
date: "4 October 2027"
published: "2027-10-04"
section: "thoughts"
order: 40
excerpt: "Build the guardrails while the road is still quiet—retrofitting them at full speed costs more and protects less."
tags: ["Infrastructure","Preparation","Zero Trust","Agent identity"]
---

The easiest way to prepare for AI is to run a security review of Copilot, tick it off and move on. The harder question is what happens when the hundredth agent arrives, built by someone you have never met, connected to a system you didn't know it could reach.

Preparation in the Infrastructure layer is about baseline controls before scaling: identity and conditional access, agent identities, DLP and sensitivity labels, a Power Platform environment strategy, audit logging, data residency, a threat model for agents, MCP and A2A, and an AI risk assessment.

Adding guardrails after rollout is slower, costlier and riskier than building them first. It is also politically harder. Taking something away from people who already use it is a very different conversation from setting expectations up front.

## Start with identity, for people and agents

Microsoft's Zero Trust guidance for Copilot is a sensible starting checklist. For identity it recommends, at E3 level, Conditional Access policies requiring MFA for administrators and all users and blocking legacy authentication; at E5 level, risk-based policies and Privileged Identity Management for admin roles. None of that is new. What is new is that Copilot makes weak identity hygiene more expensive, because a compromised account can now ask questions of everything that account can see.

Agents need the same treatment. Microsoft Entra Agent ID gives agents purpose-built identities, created from reusable blueprints, with Conditional Access, risk detection, lifecycle management and audit. Each agent identity can have a sponsor—the human or group accountable for it. Microsoft's own key concepts page is blunt about the alternatives: traditional service principals lack enforced sponsorship and agent-aware audit, and giving agents regular user accounts undermines Conditional Access and identity governance. **[Verify: Agent ID feature availability and licensing at publish date—Learn states extending security features to agents requires Microsoft 365 E7 or the Agent 365 add-on]**

## Protect the data the AI can reach

Copilot works within the user's permissions. That is reassuring and alarming in equal measure. The Zero Trust guidance suggests starting with oversharing controls—data access governance reports, Restricted Content Discovery—while you do the slower work of labelling.

Purview DLP now has a dedicated location for Microsoft Copilot, Copilot Chat and Cowork. A policy there can:

- stop Copilot processing files and emails with chosen sensitivity labels;
- stop Copilot answering prompts that contain chosen sensitive information types **[Verify: Learn lists this as preview; an April 2026 Tech Community post described it as GA]**;
- stop prompts with sensitive information types being sent to external web search;
- exclude email from external senders from grounding, to reduce prompt injection risk (preview).

Two details matter for planning. Some of these controls need E5, and DLP can't scan files uploaded directly into a prompt—only the text typed. Microsoft also provides a default Copilot DLP policy that starts in simulation mode; it logs but doesn't block until you switch it to enforce. **[Verify: licensing for each DLP control]**

## Decide where agents are built and released

A Power Platform environment strategy sounds like plumbing. It is actually where most agent governance lives. Microsoft's environment strategy guidance recommends securing the default environment first, routing makers to their own managed developer environments, grouping environments so rules apply consistently, and promoting work through pipelines to production. Copilot Studio's own guidance says to use a non-default production environment for agents going to production.

This is also where data residency shows up in practice. Each environment is created in a chosen region, and Copilot Studio's guidance lists separate environments as one way to meet data residency requirements. Check that against your own obligations rather than assuming.

## Threat model the agents, not just the app

The NCSC's Guidelines for secure AI system development break the lifecycle into secure design, development, deployment, and operation and maintenance. The design section asks you to raise staff awareness, model threats to the system, and restrict what AI components can do when they trigger actions. That last point is the heart of an agent threat model.

For each agent, ask four questions:

- **Reach.** What data and systems can it touch, through which connectors, MCP servers or other agents?
- **Authority.** Whose identity does it act as, and with what permissions?
- **Input.** What untrusted content can reach it—email, web pages, shared documents, tool outputs?
- **Consequence.** What is the worst action it could take if that content steered it?

MCP and A2A connections deserve particular care because they extend reach quietly. Entra Agent ID supports OAuth 2.0, MCP and A2A, which gives you a way to put identity on those connections rather than shared secrets.

## Common traps

- **One big security review, then nothing.** A review is a snapshot. Preparation should leave you with a documented baseline you can re-test.
- **Policies left in simulation.** Useful for learning, useless as protection.
- **Default environment as production.** Everyone has access to it, by design.
- **No AI risk assessment.** Without one, every new agent is a fresh debate.

## Where are you today?

Find the row that sounds most like your organisation.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Tenant settings are on defaults, and there is no AI-specific risk assessment. |
| 2 · Emerging | Copilot has had a security review, and basic DLP is in place. |
| 3 · Defined | Baseline AI controls are documented (labels, DLP, environments, audit), and agents have a threat model. |
| 4 · Managed | Agents have their own identities with least-privilege access, controls are tested, and secure MCP and A2A patterns are standard. |
| 5 · Frontier | Zero trust applies to people and agents alike, and guardrails are provisioned automatically for every new agent or tool. |

## Moving up a level

- **Ad hoc to Emerging:** work through steps 1 and 2 of Microsoft's Zero Trust guidance for Copilot—oversharing controls, MFA, blocking legacy authentication—and switch on the Copilot DLP location.
- **Emerging to Defined:** write the baseline down in one page—labels, DLP rules, environments, audit—and add a one-page threat model template using the four questions above for every new agent.
- **Defined to Managed:** move production agents onto their own identities with named sponsors, and publish approved patterns for MCP and A2A connections.

## One measure to start with

**Percentage of production agents with their own identity and a named sponsor.** Export your agent inventory (Entra admin center or Agent 365, depending on licensing), mark which agents use an agent identity versus a user account or shared service principal, and which have a sponsor. Track it monthly. It tells you quickly whether "least privilege for agents" is real.

Secure identity first. Label what matters. Route makers away from the default environment. Threat model every agent. Write it down.

Build the guardrails while the road is still quiet—retrofitting them at full speed costs more and protects less.

## Further reading

- [Apply principles of Zero Trust to Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/security/zero-trust/copilots/zero-trust-microsoft-365-copilot) — the step-by-step baseline, with E3 and E5 paths.
- [Microsoft Purview DLP for Microsoft 365 Copilot and Cowork (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about) — what the Copilot DLP location can and can't do, and licensing.
- [What is Microsoft Entra Agent ID? (Microsoft Learn)](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) — agent identities, blueprints and governance.
- [Develop a tenant environment strategy (Power Platform guidance)](https://learn.microsoft.com/en-us/power-platform/guidance/adoption/environment-strategy) — routing, environment groups and pipelines.
- [Guidelines for secure AI system development (NCSC)](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) — secure design, development, deployment and operation.
- [Prompt injection is not SQL injection (NCSC blog)](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection) — why agent design must limit what untrusted input can trigger.
