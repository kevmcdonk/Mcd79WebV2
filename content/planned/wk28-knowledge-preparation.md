---
title: "Knowledge · Preparation: making content AI-ready"
date: "12 July 2027"
published: "2027-07-12"
section: "thoughts"
order: 28
excerpt: "Copilot surfaces whatever people can already reach, so preparing content is about choosing what should be found and fixing what shouldn't—not cleaning every file in the tenant."
tags: ["oversharing","SharePoint Advanced Management","information architecture","Copilot readiness"]
---

The easiest way to get ready for Copilot is to buy licences and switch it on. The harder question is what it will find when it gets there.

Copilot surfaces whatever people can access. Preparation reduces risk and improves the quality of answers. Both halves of that sentence matter. Most organisations start with oversharing. The value comes from answer quality.

This week is about the Preparation lens of the Knowledge & Data layer: making content and data AI-ready through information architecture, removing redundant, obsolete and trivial (ROT) content, choosing authoritative sources, metadata and taxonomy, connectors to external systems, data products, and fixing oversharing before rollout.

## Start with the questions, not the tenant

A tenant-wide clean-up sounds responsible. In practice it is expensive, slow and rarely finished. A better starting point is the set of questions people actually ask: the parental leave policy, the expenses process, the current product price list. SharePoint Gurus make the same point in their guidance—begin with the questions employees repeatedly ask and the information that is hard to find.

For each priority question, decide four things: who the audience is, where the trusted source lives, who owns it, and how old it can safely be. That gives you a scope you can finish. It also tells you where accuracy really matters. An internal news story can tolerate some drift. A safety procedure or a financial control cannot.

In AI Productivity Framework terms, this is a short workshop at team level and a domain-by-domain map at organisation level.

## Fix oversharing first, then keep fixing it

Microsoft's guidance has evolved. The original *Address oversharing in Microsoft 365 Copilot* blueprint set out Pilot, Deploy and Operate phases. Its successor, the *Secure and govern Microsoft Copilot* foundational deployment guidance, is organised around three pillars: remediate oversharing, set up guardrails and meet regulations. **[Verify: current blueprint title and URL]** Both are built on SharePoint Advanced Management (SAM), which Microsoft says is included with the Copilot licence, and Microsoft Purview.

The practical tools are worth knowing well:

- **Content management assessment.** A guided SAM report that flags potentially overshared content and inactive or ownerless sites. Microsoft recommends rerunning it every 30 days.
- **Data access governance (DAG) reports.** Snapshot reports show the permission state across sites, including "Everyone except external users" grants, broken inheritance and sharing links. Activity reports track risky sharing over the last 28 days. Microsoft suggests running snapshot reports quarterly and activity reports monthly.
- **Site access reviews.** These delegate the clean-up to site owners, who know their content and who should have it. Admins can start reviews for up to 100 sites from the report view, and owners get a tailored email for the specific issue. Vlad Catrinescu (MVP) has a good practical guide to how this feels on the owner's side.
- **Restricted Content Discovery (RCD).** This keeps a site out of organisation-wide search and Copilot while you review it, without changing permissions. Microsoft describes it as temporary, warns that overuse reduces answer quality, and notes it doesn't apply to OneDrive.

The December 2024 blueprint announcement listed five common causes of oversharing: sites open to everyone, default sharing set too wide, broken inheritance, "Everyone except external users" grants and missing sensitivity labels. Two years on, that list is still the best checklist I know. One more detail is easy to miss: Microsoft's own guidance notes that SharePoint's default sharing settings are the most permissive option.

## Make the authoritative version obvious

Semantic search finds similar content. It does not know which document is official. That signal has to come from you.

Microsoft's guidance on optimising SharePoint for Employee Self-Service agents is the clearest I've seen on this. It recommends reusable content types (policy, procedure, FAQ, troubleshooting) with standard fields such as owner, effective date and region. It also says metadata improves both the accuracy and the completeness of agent answers. For anyone who spent years building content types, this is vindication—but metadata only helps if it is filled in. Autofill columns in Copilot in SharePoint can now extract much of it—the idea Syntex started with.

ROT matters for the same reason. Six copies of a travel policy are six chances to be wrong. Archive or delete superseded versions in line with your retention rules; don't simply delete records you are required to keep. Microsoft 365 Archive moves inactive sites out of active storage, and archived content isn't used by Copilot.

## Don't forget what lives outside SharePoint

Preparation also covers data that isn't documents. Copilot connectors bring in external sources: synced connectors index into Microsoft Graph, while federated connectors fetch live through MCP. Dataverse tables can be added to Copilot Studio agents as knowledge. Glossary terms and synonyms help the agent read cryptic column names. For analytics, a governed semantic model will answer "revenue by region" more reliably than a spreadsheet in someone's OneDrive.

## Common traps

- **Using RCD as a permanent fix.** It hides the problem; it doesn't solve it.
- **Boiling the ocean.** A two-year tenant clean-up will be overtaken by events. Fix the domains that matter first.
- **Optional metadata.** If a field isn't required, it stays empty.
- **Huge documents.** Microsoft's guidance for declarative agents suggests keeping SharePoint files to about 36,000 characters (roughly 15–20 pages) and notes current limits on parsing tables. **[Verify: limits still current]**

## Where are you today?

Use the rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Content has sprawled, nobody knows which sources are authoritative, and the level of oversharing is unknown. |
| 2 · Emerging | An oversharing assessment has been done, and key sites have been partly cleaned up. |
| 3 · Defined | Each domain has identified authoritative sources, information architecture and metadata follow standards, and key systems are connected. |
| 4 · Managed | Agents use curated knowledge sources, data products have owners, and core metrics have semantic models. |
| 5 · Frontier | Knowledge is managed as a product. It is AI-ready by design, curated continuously and shared across agents through a common semantic layer. |

## Moving up a level

- **From Ad hoc to Emerging:** run the content management assessment and the DAG site permissions snapshot. Start site access reviews for the 20 sites with the broadest access.
- **From Emerging to Defined:** for each business domain, name one authoritative location and its owner, and apply a content type with required owner, effective date and review date fields.
- **From Defined to Managed:** ground agents on curated libraries rather than whole sites, connect the two or three external systems people ask about most, and give each data product a named owner.

## One measure to start with

**Broad-access sites remediated:** of the sites in your first DAG snapshot with "Everyone except external users" access or more than a set number of users, what share have had a completed site access review? Track it from the "My review requests" tab in the DAG reports, and re-baseline each quarter with a fresh snapshot.

Start with the questions. Fix the broadest access first. Make the official version obvious. Then connect what lives elsewhere.

Copilot surfaces whatever people can already reach, so preparing content is about choosing what should be found and fixing what shouldn't—not cleaning every file in the tenant.

## Further reading

- [Secure and govern Microsoft Copilot: foundational deployment guidance](https://learn.microsoft.com/en-us/copilot/plan/secure-govern-copilot-foundational-deployment-guidance) — Microsoft's current blueprint for oversharing, guardrails and regulation.
- [Get ready for Microsoft Copilot with SharePoint Advanced Management](https://learn.microsoft.com/en-us/sharepoint/get-ready-copilot-sharepoint-advanced-management) — step-by-step SAM readiness.
- [Data access governance reports](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports) — snapshot and activity reports explained.
- [Restrict discovery of SharePoint sites and content](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery) — when to use RCD, and when not to.
- [Optimizing SharePoint content for Employee Self-Service agents](https://learn.microsoft.com/en-us/copilot/employee-self-service/optimization-sharepoint) — practical IA and metadata guidance for admins, knowledge managers and owners.
- [SharePoint Site Access Reviews: a practical guide](https://vladtalkstech.com/microsoft-365/sharepoint/sharepoint-site-access-reviews/) — Vlad Catrinescu (MVP) on delegating clean-up to owners.
- [How to prepare Copilot content for your team](https://www.sharepointgurus.net/blog/how-to-prepare-copilot-content/) — a business-question-first approach to readiness.
