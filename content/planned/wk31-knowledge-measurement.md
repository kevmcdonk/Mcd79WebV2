---
title: "Knowledge · Measurement: is your knowledge healthy?"
date: "2 August 2027"
published: "2027-08-02"
section: "thoughts"
order: 31
excerpt: "You can't improve answers you don't measure, so connect the health of your sources to the quality of your AI—not storage totals and site counts."
tags: ["Measurement","Microsoft Purview","Copilot Studio","knowledge management"]
---

The easiest way to report on knowledge is storage used and sites created. The harder question is whether any of it is helping people get the right answer.

Storage totals tell you how much you have. They tell you nothing about whether it is current, owned, safe or useful. Measurement makes knowledge health visible and connects it directly to AI quality. That connection is the point. When an agent gives a poor answer, you want to be able to trace it back to a stale page, a missing owner or an overshared library—and fix that, not just the prompt.

This week is about the Measurement lens: indicators of knowledge health such as grounding and citation rates, answer accuracy, content freshness, the share of content with owners and labels, oversharing exposure, search success and data quality scores.

## Measure exposure and coverage

The safety side of knowledge health is the most mature, because the tooling is there.

**Microsoft Purview Data Security Posture Management (DSPM)** runs a default data risk assessment every week across your top 100 SharePoint sites by usage, and you can add custom assessments for specific sites or users. For each site it shows how much has been scanned for sensitive information, how much is labelled, and how many items are shared with anyone, the whole organisation or external people. It also offers remediation options, from DLP by label to auto-labelling and retention for content that hasn't been accessed for three years. Microsoft has since replaced DSPM for AI with a newer DSPM experience built around security objectives. **[Verify: current DSPM naming and where data risk assessments sit]**

**Data access governance reports** in SharePoint admin centre give you the baseline: permission snapshots across all sites and activity reports for risky sharing in the last 28 days. Microsoft suggests snapshots quarterly and activity reports monthly, which is a sensible reporting rhythm.

**SharePoint Advanced Management** adds ownership and lifecycle data through the site ownership, inactive site and attestation policy reports. The content management assessment is designed to be rerun every 30 days so you can track progress.

Together these give you three of the rubric's Level 3 indicators: oversharing, label coverage and ownership.

## Measure answer quality

The harder part is linking sources to answers.

For agents built in Copilot Studio, the analytics are now genuinely useful. The knowledge source use panel shows how often each source is used, along with response quality, user reactions and error rates. You can drill into the questions that referenced a source, see sampled response quality marked good or poor with a reason, and see which sources were cited. The themes feature, currently in preview, groups related user questions and shows the answered rate and response quality for each theme. **[Verify: themes preview status]** That last one is the closest thing I've seen to a "which topics are our knowledge gaps?" report.

For Microsoft 365 Copilot itself, the main signal is user feedback. People can give a thumbs up or thumbs down with comments, and admins can review feedback in the Microsoft 365 admin centre. Microsoft recommends enabling the feedback policies so this signal exists at all. It is coarse, but a cluster of thumbs-down responses on one topic is a lead worth following.

For structured data, quality scores matter. Purview Unified Catalog offered rule-based data quality scoring, including freshness rules, but it is being retired. The Fabric OneLake catalog's Govern experience reports on label coverage and on whether data is fresh, curated, described and endorsed. **[Verify: OneLake catalog Govern report metrics]**

## Freshness is the forgotten metric

Most organisations can tell you how much content they have. Few can tell you how much of their authoritative content was reviewed in the last year.

Freshness doesn't need special tooling. If your priority content types have a review date field, a simple view or report shows what is overdue. Inactive site policies catch the larger problem of whole sites going quiet. The combination gives you a freshness SLA that means something: "every policy page reviewed within 12 months", not "the intranet feels a bit old".

There is a cost case too. At Ignite 2026, Microsoft's SharePoint team argued that good file names, structure and metadata mean fewer tool calls for agents, as Daniel Anderson (MVP) reported. Microsoft also reports that, in early internal testing, agents using a SharePoint knowledge base responded up to four times faster and were 30% more token-efficient. **[Verify: internal test figures and context]** Healthy knowledge isn't only more accurate. It may be cheaper to run.

## Common traps

- **Reporting volume as value.** More sites and more files are usually a symptom, not an achievement.
- **Measuring safety only.** Oversharing metrics are necessary, but a perfectly locked-down tenant full of stale content still gives poor answers.
- **Ignoring feedback.** Feedback that nobody reads is worse than none, because people notice.
- **No owner for the number.** APQC's 2026 research lists the difficulty of measuring KM impact among the biggest barriers to success. A metric without an accountable owner won't fix that.

## Where are you today?

Use the rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Knowledge health is not measured. |
| 2 · Emerging | Only storage and site counts are tracked. |
| 3 · Defined | Oversharing, label coverage and ownership are tracked, and feedback on AI answers is collected. |
| 4 · Managed | Answer quality is linked to source quality, with freshness SLAs and data quality KPIs. |
| 5 · Frontier | A knowledge health score drives investment, and gaps are spotted before they cause problems. |

## Moving up a level

- **From Emerging to Defined:** add three numbers to your monthly report—broadly shared sites from the DAG snapshot, label coverage from DSPM, and sites below your ownership threshold—and turn on Copilot feedback.
- **From Defined to Managed:** for your main knowledge agents, review Copilot Studio knowledge source analytics monthly with the source owners, and set a freshness SLA for each priority content type.
- **From Managed to Frontier:** combine exposure, ownership, freshness and answer quality into a single knowledge health score per domain, and use it to decide where to invest curation effort.

## One measure to start with

**Healthy source rate:** the share of knowledge sources behind your main agents that are owned, labelled and reviewed within your freshness SLA. List the sources from each agent's knowledge configuration. Check ownership in the SAM site ownership report, labels in the DAG sensitivity label report, and review dates in the library itself. Then put the number next to the agent's response quality in Copilot Studio. When one moves, watch the other.

Measure the sources, not just the usage. Link sources to answers. Give every number an owner. Act on what you find.

You can't improve answers you don't measure, so connect the health of your sources to the quality of your AI—not storage totals and site counts.

## Further reading

- [Prevent oversharing with data risk assessments](https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing) — DSPM default and custom assessments, and remediation options.
- [Data access governance reports](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports) — the SharePoint baseline for exposure and sharing.
- [Monitor conversational agent effectiveness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-improve-agent-effectiveness) — Copilot Studio outcomes, reactions and knowledge source use.
- [Monitor user questions by theme (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-themes) — answered rate and response quality by topic.
- [Manage Microsoft feedback for your organization](https://learn.microsoft.com/en-us/privacy/microsoft-365/feedback/feedback-manage) — the policies that control Copilot feedback.
- [From oversharing to enforcement: a practical guide to AI data security with Microsoft Purview](https://techcommunity.microsoft.com/blog/microsoft-purview-blog/from-oversharing-to-enforcement-a-practical-guide-to-ai-data-security-with-micro/4513727) — how the newer DSPM objectives and metrics fit together.
- [Ignite 2026: four ways Copilot in SharePoint puts your content to work](https://www.danielanderson.io/articles/copilot-in-sharepoint-ignite-2026/) — Daniel Anderson (MVP) on why structure is now a cost decision.
- [The 2026 Knowledge Management Playbook (APQC)](https://pages.apqc.org/rs/159-OVJ-322/images/2026%20Knowledge%20Management%20Playbook.pdf?version=0) — why KM impact is hard to measure, and what leaders do differently.
