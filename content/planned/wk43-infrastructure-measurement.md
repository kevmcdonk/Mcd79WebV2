---
title: "Infrastructure · Measurement: proving your guardrails work"
date: "25 October 2027"
published: "2027-10-25"
section: "thoughts"
order: 43
excerpt: "A guardrail you can't measure is a guardrail you are only hoping works."
tags: ["Infrastructure","Measurement","Security posture","Purview"]
---

The easiest way to measure AI security is to count the policies you have switched on. The harder question is whether those policies are doing anything—whether they cover the right people, catch the right content, and whether risk is going up or down.

Measurement in the Infrastructure layer is about indicators that guardrails work: policy coverage (label and DLP percentages), AI-related incidents and time to resolve, risky interactions blocked, over-privileged agents, audit completeness, compliance findings and red-team results.

These show that controls work and where risk is rising, before it becomes an incident. That second half is the point. Measurement is not a report for the sake of it. It is an early warning.

## Measure coverage, activity and outcome separately

The same mistake shows up in security measurement as in adoption measurement: mixing different kinds of number. I find it helps to keep three groups apart.

- **Coverage.** What share of users, content and agents is under a control? Label coverage, DLP scope, agents with their own identity and a sponsor.
- **Activity.** What are the controls doing? Prompts blocked, labelled files excluded from Copilot, jailbreak or injection detections, alerts raised.
- **Outcome.** Did anything bad happen, and how quickly did you deal with it? AI incidents, time to resolve, audit and compliance findings, red-team results.

Coverage without activity can mean a policy in simulation mode. Activity without outcome tells you the controls are busy but not whether they matter.

## Where the numbers come from

You don't need to build this from scratch. Most of the signals already exist.

**Purview Data Security Posture Management.** The current DSPM experience groups work into data security objectives—one is preventing data exposure in Microsoft 365 Copilot interactions—and each objective card shows metrics such as the percentage of data covered by policies and the number of risky sharing incidents. Its AI observability page lists agents with activity in the last 30 days, how many are high risk and how many had sensitive interactions. **[Verify: DSPM page names and metrics; Learn notes agent risk filters are temporarily unavailable]**

**Purview Audit.** Copilot and agent interactions are logged automatically as part of Audit (Standard) when auditing is on. Each record can include the resources Copilot accessed and their sensitivity labels, policy details where access was blocked or restricted, the agent involved, and flags for detected cross-prompt injection or jailbreak attempts. That makes "risky interactions blocked" something you can count rather than estimate. Audit for non-Microsoft AI apps uses pay-as-you-go billing.

**Defender for Cloud AI threat protection.** For apps and agents you build on Azure AI and Foundry, Defender for Cloud raises alerts for threats such as data leakage, data poisoning, jailbreak and credential theft, using Prompt Shields and Microsoft threat intelligence, and surfaces them in Defender XDR alongside other incidents. It currently scans text tokens only. **[Verify: supported services and pricing at publish date]**

**Microsoft Secure Score.** Secure Score gives a percentage across identity, device, apps and data, with recommended actions and a history you can trend. It's useful for the identity foundations that AI depends on. Be careful with it: marking an action as "resolved through third party" or "alternate mitigation" awards the points, and Microsoft notes it has no visibility of whether that is true. **[Verify: whether Secure Score now includes Copilot- or agent-specific recommendations]**

**Microsoft Security Dashboard for AI.** This pulls Entra, Defender and Purview signals into one view: an AI inventory, an AI risk page covering identity, data and cloud risks, and recommendations you can assign with due dates. Security Reader is the minimum role to see everything, which makes it practical for a CISO or risk lead.

## Compliance numbers need context

Compliance Manager produces scores against AI regulation templates. They are useful for tracking progress, but community practitioners have been clear about their limits. Roy Allan Hansen points out that Microsoft-managed actions add points the moment the AI Baseline appears, and Jasper Oosterveld notes that the score reflects what was recorded, not which agents actually exist. Report compliance findings and owners, not just the percentage.

## Build towards a posture view

At Level 3, the job is reporting coverage and incidents regularly. At Level 4, the job is combining identity, data and agent signals into one risk posture view with thresholds, so a rising trend triggers attention before it becomes an incident. The Security Dashboard for AI is a reasonable starting point; some organisations will extend it with Sentinel or Power BI.

At Level 5, scores drive automated responses, and risk appetite metrics sit on the board pack. Few organisations are there yet, and that's fine.

## Common traps

- **Vanity coverage.** 100% of users "in scope" of a DLP policy that is still in simulation.
- **Score gaming.** Marking actions as mitigated elsewhere to lift a percentage.
- **Counting alerts, not outcomes.** More alerts can mean better detection or worse security.
- **No baseline.** Without a starting point, trends mean nothing.

## Where are you today?

Find the row that sounds most like your organisation.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Guardrails are not measured. |
| 2 · Emerging | Incidents are logged when they happen. |
| 3 · Defined | Coverage metrics and AI incidents are reported regularly. |
| 4 · Managed | A risk posture dashboard combines identity, data and agent signals, with trend thresholds. |
| 5 · Frontier | Real-time risk scoring triggers automated responses, and risk appetite metrics go to the board. |

## Moving up a level

- **Ad hoc to Emerging:** tag AI-related incidents in your existing incident process so they can be counted.
- **Emerging to Defined:** publish a monthly one-page report with three coverage numbers (label coverage, enforced Copilot DLP scope, agents with an identity and sponsor) and AI incidents.
- **Defined to Managed:** use the Security Dashboard for AI as your posture view, agree thresholds for each metric, and assign recommendations with due dates.

## One measure to start with

**Number of AI-related incidents per month and median time to resolve.** Filter Defender XDR incidents for AI alerts (including Defender for Cloud AI threat protection), add anything raised through Purview DLP or insider risk involving Copilot or agents, and track both numbers over time. It connects every other metric to the thing leaders actually care about.

Separate coverage, activity and outcome. Use the signals you already have. Set a baseline. Agree thresholds. Report trends, not snapshots.

A guardrail you can't measure is a guardrail you are only hoping works.

## Further reading

- [Learn about Data Security Posture Management (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about) — objectives, policy coverage metrics and AI observability.
- [Audit logs for Copilot and AI applications (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/audit-copilot) — what each Copilot interaction record contains.
- [AI threat protection in Microsoft Defender for Cloud (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-threat-protection) — runtime alerts for AI apps and agents.
- [Assess your security posture with Microsoft Secure Score (Microsoft Learn)](https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score-improvement-actions) — score groups, trends and what each action status means.
- [Microsoft Security Dashboard for AI (Microsoft Learn)](https://learn.microsoft.com/en-us/security/security-for-ai/security-dashboard-for-ai) — a single AI risk view across Entra, Defender and Purview.
- [AI Baseline regulatory template (Roy Allan Hansen)](https://informasjonsbeskyttelse.no/en/ai-baseline-in-microsoft-purview) — a community view of what Compliance Manager's AI score does and doesn't tell you.
- [Managing EU AI Act compliance with Compliance Manager (Rencore, Jasper Oosterveld)](https://rencore.com/en/blog/managing-monitoring-eu-ai-act-compliance-manager/) — where compliance scores help and where they mislead.
