---
title: "Knowledge · Governance: keeping knowledge fresh and safe"
date: "19 July 2027"
published: "2027-07-19"
section: "thoughts"
order: 29
excerpt: "Knowledge decays the moment you stop looking after it, so governance for AI is about owners, lifecycles and labels that run every month—not a clean-up you did once before go-live."
tags: ["Microsoft Purview","site lifecycle management","sensitivity labels","data governance"]
---

The easiest way to pass a Copilot readiness review is a big clean-up the month before launch. The harder question is what the tenant looks like a year later.

Knowledge decays. Stale or overshared content produces wrong answers and data leaks. Policies get superseded, owners leave, projects finish and their sites stay open. None of that stops because Copilot arrived. If anything, it matters more, because the gap between "technically accessible" and "actually found" has closed.

This week is about the Governance lens: ongoing stewardship of content lifecycle and retention, ownership, access reviews, sensitivity labels, data quality rules, lineage and keeping knowledge fresh.

## Ownership comes first

Every other control depends on someone being accountable. Access reviews need a reviewer. Attestations need someone to attest. Labels need someone who understands the content.

SharePoint Advanced Management now covers this with site lifecycle management policies, which come in three types:

- **Site ownership policies** check that sites have a minimum number of owners or site admins. Microsoft recommends a minimum of two, so single-owner sites are caught before that person leaves.
- **Inactive site policies** look at activity across SharePoint, Teams, Viva Engage and Exchange, notify owners when a site goes quiet, and can make it read-only or archive it if nobody responds.
- **Site attestation policies** ask owners to confirm on a schedule that a site is still needed and that its members, permissions and sharing settings are right.

All three can run in simulation mode first, which produces a report without taking action. In active mode they run monthly. They don't delete sites directly; they notify, then take whatever enforcement action you have configured. That makes them a sensible place to start for organisations nervous about automation.

Site access reviews from the data access governance reports complete the picture. They let admins hand oversharing decisions to the owners who actually understand the content, rather than guessing centrally.

## Labels and retention are the guardrails Copilot respects

Microsoft's data protection architecture for Copilot is clear on how labels work. Permissions come first: Copilot only uses content the person can already open. For encrypted content, the person needs both VIEW and EXTRACT usage rights before Copilot will summarise it. When an answer draws on labelled items, Copilot Chat can show the highest-priority label, and new content created from labelled sources can inherit it. There are limits worth knowing: Copilot can't use content protected by Double Key Encryption, and it doesn't currently recognise labels on Teams meetings and chats. **[Verify: Teams label behaviour still current]**

Retention plays two roles. First, it reduces stale content. Microsoft's guidance for securing agents recommends retention policies on the SharePoint sites that agents use as knowledge sources, with retention and deletion periods set by how fresh that knowledge needs to be. Second, Copilot interactions are now a retention location in their own right, separate from Teams chats, so you can retain and delete prompts and responses to meet your own obligations. **[Verify: list of supported AI app locations]**

Data loss prevention adds a third layer. A DLP policy with Microsoft 365 Copilot as the location can stop Copilot processing files with specific labels. Run it in simulation mode first to see what it would affect.

## Structured data needs lineage and quality

For data in Fabric, Dataverse and line-of-business systems, governance means knowing where a number came from and whether it can be trusted.

This is where the landscape has shifted. In November 2026 Microsoft announced that Purview Data Governance—including the Unified Catalog, Data Map and Workflows—is being retired. Support ends on 12 November 2027, and existing capabilities are in maintenance mode until then. Data governance is moving to the OneLake catalog in Microsoft Fabric, with Explore, Govern and Secure experiences. Purview stays focused on security and compliance: labels, DLP, audit and insider risk. **[Verify: retirement dates and transition guidance before publishing]**

If you built glossaries, data quality rules or curated lineage in the Unified Catalog, the practical advice from early commentators, including DataHub Consulting, is to inventory what lives only in Purview and plan the move. Some of it—manually curated descriptions, approval workflows and quality scores—has no like-for-like home yet. The principle doesn't change, though. Every data product needs an owner, quality rules that run on a schedule, and lineage that someone looks at.

## Common traps

- **Policies without owners.** An inactive site notification sent to someone who left two years ago achieves nothing. Fix ownership first.
- **Retention as a filing cabinet.** Retention is for compliance and for reducing stale content. It isn't a substitute for archiving superseded guidance.
- **Treating labels as a project.** Label coverage drifts as new content arrives. Auto-labelling and default library labels make it sustainable.
- **Governing documents, ignoring data.** Agents increasingly answer from Dataverse and Fabric. They need the same discipline.

The knowledge management world has a standard for this—ISO 30401, currently being revised. It treats knowledge management as a management system with roles, objectives and regular review, not a one-off project. That framing fits AI well.

## Where are you today?

Use the rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | There is no lifecycle, and owners are unknown. |
| 2 · Emerging | Retention policies exist, but reviews are occasional. |
| 3 · Defined | Priority areas have site and data owners, access reviews and labelling. |
| 4 · Managed | Lifecycle and inactive-site policies are automated, and data quality and lineage are monitored. |
| 5 · Frontier | Knowledge largely governs itself. Owners get alerts before problems grow, agents flag stale or conflicting sources, and quality feedback goes back to authors. |

## Moving up a level

- **From Ad hoc to Emerging:** run a site ownership policy in simulation mode and fix every site with fewer than two owners. Put a basic retention policy on your priority knowledge sites.
- **From Emerging to Defined:** for each priority domain, schedule site access reviews and attestations, and apply default sensitivity labels to the libraries that agents use.
- **From Defined to Managed:** switch inactive site and ownership policies to active mode, add DLP for Copilot on your most sensitive labels, and give each data product quality rules and a named steward—wherever your catalog ends up after the Purview transition.

## One measure to start with

**Owned and attested priority sites:** the share of your priority knowledge sites with at least two owners and an attestation completed in the last 12 months. The site ownership policy report gives you the first half; the site attestation policy report gives you the second. Report it monthly by domain, so each leader can see their own number.

Name the owners. Automate the reminders. Label the libraries agents use. Plan the catalog move now.

Knowledge decays the moment you stop looking after it, so governance for AI is about owners, lifecycles and labels that run every month—not a clean-up you did once before go-live.

## Further reading

- [SharePoint site lifecycle management](https://learn.microsoft.com/en-us/sharepoint/site-lifecycle-management) — ownership, inactive site and attestation policies in one place.
- [Data protection and auditing for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/architecture-data-protection-auditing) — how labels, encryption and SharePoint controls affect Copilot.
- [Learn about retention for Copilot and AI apps](https://learn.microsoft.com/en-us/purview/retention-policies-copilot) — retention for prompts, responses and AI app interactions.
- [Protect sensitive info in grounding data](https://learn.microsoft.com/en-us/purview/deploymentmodels/depmod-sc-agents-step2) — labels, retention and DLP for agent knowledge sources.
- [From Purview Data Governance to the Fabric OneLake catalog](https://techcommunity.microsoft.com/blog/analyticsonazure/from-purview-data-governance-to-the-fabric-onelake-catalog/4573422) — Microsoft architects on what changes and how to transition.
- [From Purview to the OneLake catalog](https://www.datahubconsulting.co.uk/articles/from-purview-to-the-onelake-catalog/) — a UK practitioner's transition guide, with a data protection lens.
- [ISO 30401 Knowledge management systems](https://www.iso.org/standard/68683.html) — the international standard for managing knowledge as a system.
