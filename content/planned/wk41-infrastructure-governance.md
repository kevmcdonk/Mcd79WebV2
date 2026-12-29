---
title: "Infrastructure · Governance: continuous AI assurance"
date: "11 October 2027"
published: "2027-10-11"
section: "thoughts"
order: 41
excerpt: "AI governance is not a policy you publish once—it is evidence you keep producing."
tags: ["Infrastructure","Governance","Compliance","Responsible AI"]
---

The easiest way to govern AI is to write a policy, publish it on the intranet and point to it when someone asks. The harder question is whether you could show a regulator, a customer or your own staff that the policy is being followed—this month, for the agents that went live last week.

Governance in the Infrastructure layer is continuous assurance: AI policies, risk and compliance management (the EU AI Act, UK GDPR and sector rules), audit and eDiscovery, incident response, access reviews, model and vendor reviews, and a governance board.

Regulations and threats keep changing. Governance proves to regulators, customers and staff that AI is safe. The word that matters there is *proves*. Intentions are not evidence.

## The regulatory ground keeps moving

The EU AI Act timetable has already moved once. The Digital Omnibus on AI, published in the Official Journal on 24 July 2026, set fixed later dates for high-risk obligations: 2 December 2027 for stand-alone high-risk systems and 2 August 2028 for high-risk AI embedded in products. It also pushed the duty to mark AI-generated content to 2 December 2026 for systems already on the market before 2 August 2026. **[Verify: EU AI Act dates and any further amendments at publish date]** Transparency obligations under Article 50 still applied from 2 August 2026. **[Verify: Article 50 scope and dates]**

By the time this post goes live, the December 2027 deadline is two months away. If any of your AI use could fall into the Act's stand-alone high-risk categories, that is not a future problem.

In the UK, the ICO's guidance on AI and data protection is itself under review following the Data (Use and Access) Act. In October 2026 the ICO launched a call for evidence on agentic AI and confirmed a forthcoming statutory code of practice on AI and automated decision-making. Its message to organisations was direct: "the fact AI agents act with autonomy is not an excuse for poor compliance." The regulator is now formally the Information Commission, still known as the ICO. **[Verify: status of the ICO AI and ADM code of practice and updated AI guidance]**

## Use a framework so you don't start from scratch

You don't need to invent an AI management system. Three references do most of the heavy lifting:

- **ISO/IEC 42001:2023** is the international standard for AI management systems. It is a management system standard, built on Plan-Do-Check-Act, and ISO describes it as the world's first for AI.
- **The NIST AI Risk Management Framework** organises activity into four functions—Govern, Map, Measure and Manage—and is voluntary. NIST has published a draft 2.0 update for comment. **[Verify: NIST AI RMF 2.0 draft title, status and comment deadline]**
- **Microsoft's Responsible AI Standard** turns six principles—fairness, reliability and safety, privacy and security, inclusiveness, transparency and accountability—into requirements. It is written for Microsoft's own product teams, but it is a useful model for what "operationalised principles" look like.

These overlap heavily. Pick one as your spine and map the others to it.

## What Microsoft gives you for evidence

Purview Compliance Manager has four premium AI regulation templates: the EU AI Act, ISO/IEC 23894:2023, ISO/IEC 42001:2023 and NIST AI RMF 1.0. Microsoft also provisions a baseline assessment for Microsoft 365 Copilot and Copilot Chat when those licences are bought, and says built-in assessments for key AI regulations are free for six months with Copilot or agent licences. **[Verify: AI template licensing and the six-month offer at publish date]**

Purview Audit captures Copilot and agent interactions as part of Audit (Standard), and Microsoft's Zero Trust guidance suggests pairing eDiscovery with those audit logs for investigations. Those are the raw materials for incident response and access reviews.

Community voices are useful here. Jasper Oosterveld, writing for Rencore, makes the point that a completed assessment records what people say they did and can't tell you which agents exist. Roy Allan Hansen notes something similar about Compliance Manager's AI Baseline: Microsoft-managed actions add points immediately, which says nothing about your own governance work. A rising score is not the same as being governed.

## What a working governance board does

A governance board earns its place by making decisions, not by meeting. In practice it:

- owns the AI policy and the risk register;
- decides risk tiers for AI use cases and agents, and what each tier needs before release;
- reviews incidents and near misses, and checks the incident process covers AI (the NCSC's secure deployment guidance explicitly includes incident management);
- runs model and vendor reviews, including what changed in the product since last quarter;
- signs off compliance mapping against the frameworks above.

At department level this may be a standing agenda item. At organisation level, it needs its own cadence and a named chair.

## Common traps

- **Policy without inventory.** You can't govern agents you don't know about.
- **Score-chasing.** Compliance Manager points are a guide, not an outcome.
- **Treating red-teaming as optional.** At Level 4 it is expected for agents, not just models.
- **Governance as a blocker.** If the only answer is "no", people route around you.

## Where are you today?

Find the row that sounds most like your organisation.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | There is no AI policy and no owner. |
| 2 · Emerging | An AI policy is published, and governance runs through existing committees. |
| 3 · Defined | An AI governance board is in place, with a risk register, compliance mapping and an incident process that covers AI. |
| 4 · Managed | Compliance is monitored continuously, audits are regular, and agents are red-teamed. |
| 5 · Frontier | Governance adapts and is automated, reporting is transparent, and the organisation helps shape industry standards. |

## Moving up a level

- **Ad hoc to Emerging:** publish a short AI policy and name an accountable owner. One page is better than none.
- **Emerging to Defined:** stand up an AI governance board with a risk register, create a Compliance Manager assessment against the framework you chose, and add AI explicitly to your incident process.
- **Defined to Managed:** move to continuous monitoring—scheduled audit log reviews, quarterly exports of assessment evidence—and red-team your highest-risk agents before each major change.

## One measure to start with

**Percentage of production AI systems and agents in the risk register with a current risk tier and named owner.** Compare your agent inventory (Agent 365, Entra or Power Platform admin center) with the register each month. Gaps either side are findings.

Name an owner. Pick a framework. Map it once. Keep the inventory current. Export the evidence on a schedule.

AI governance is not a policy you publish once—it is evidence you keep producing.

## Further reading

- [Digital Omnibus on AI (European Parliament Legislative Train)](https://www.europarl.europa.eu/legislative-train/package-digital-omnibus/file-digital-omnibus-on-ai) — the adopted changes to EU AI Act timelines.
- [Guidance on AI and data protection (ICO)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/guidance-on-ai-and-data-protection/) — the UK GDPR baseline, now under review.
- [ICO scrutiny extends to AI agents (ICO, October 2026)](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/10/ico-secures-changes-from-leading-ai-developers-as-scrutiny-extends-to-ai-agents/) — the agentic AI call for evidence and code of practice plans.
- [ISO/IEC 42001:2023 (ISO)](https://www.iso.org/standard/42001) — the AI management system standard.
- [NIST AI Risk Management Framework (NIST AIRC)](https://airc.nist.gov/airmf-resources/airmf/) — Govern, Map, Measure, Manage.
- [Build and manage assessments in Compliance Manager (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/compliance-manager-assessments) — the AI regulation templates and Copilot baseline assessment.
- [Managing EU AI Act compliance with Compliance Manager (Rencore, Jasper Oosterveld)](https://rencore.com/en/blog/managing-monitoring-eu-ai-act-compliance-manager/) — a practitioner view of where the score helps and where it misleads.
- [Microsoft Responsible AI principles and approach](https://www.microsoft.com/en/ai/principles-and-approach) — the six principles and the Responsible AI Standard.
