---
title: "Knowledge & Data: the fuel for intelligence"
date: "5 July 2027"
published: "2027-07-05"
section: "thoughts"
order: 27
excerpt: "Copilot and agents are only as good as what they are grounded on, so treat knowledge as something you prepare, govern, share and measure—not a pile of files you hope the index will sort out."
tags: ["knowledge management","SharePoint","Microsoft Graph","data governance"]
---

The easiest way to improve a Copilot answer is to change the prompt. The harder question is what Copilot was reading when it gave the wrong one.

For most organisations the answer is SharePoint, OneDrive and Teams, plus whatever connectors, Dataverse tables and Fabric data have been wired in along the way. In March 2026 Jeff Teper described SharePoint as "the number one grounding source for Microsoft 365 Copilot". That is a compliment and a warning. Twenty years of content sprawl, broken inheritance and "Final_v7" documents are now the raw material for answers that sound very sure of themselves.

This is the third layer of the Intelligent Frontier Organisation framework: Knowledge & Data, what powers the intelligence. Over the next five weeks I'll work through its four lenses. This week is the map.

## What sits in this layer

The layer covers the content, data and context that ground AI: SharePoint, OneDrive and Teams content, Microsoft Graph, connectors, Dataverse, Fabric and OneLake, semantic models, taxonomies and memory. In practice that breaks into a few distinct parts.

- **Microsoft Graph and the semantic index.** Microsoft describes the semantic index as being built from content in Microsoft Graph, adding vector-based understanding on top of keyword search so Copilot can match meaning, not just words. It only returns results to people who already have access to the content.
- **Copilot connectors.** These bring in content from outside Microsoft 365. Synced connectors index external content into Microsoft Graph. Federated connectors use the Model Context Protocol (MCP) to fetch data live without indexing it. Microsoft lists more than 100 prebuilt connectors, including ServiceNow, Salesforce, Confluence and Jira.
- **Dataverse.** Copilot Studio agents can ground on Dataverse tables, up to 15 tables per knowledge source, but only where Dataverse search is turned on. Glossary terms and synonyms help the agent read cryptic column names.
- **Fabric and OneLake.** Microsoft now positions the OneLake catalog as the main place to find and govern data in OneLake, with Purview handling protection, audit and compliance. Support for Purview Data Governance (Unified Catalog and Data Map) ends on 12 November 2027. **[Verify: retirement timeline and OneLake catalog scope before publishing]**
- **The "IQ" framing.** Microsoft now groups this context under Microsoft IQ: Work IQ (how people work), Fabric IQ (business data), Foundry IQ (curated knowledge) and Web IQ (the public web). **[Verify: Microsoft IQ naming and packaging, which has changed several times]**

Note the naming too. Microsoft Learn now refers to Microsoft 365 Copilot as Microsoft Copilot. **[Verify: product naming at publication]**

## Why it matters

AI is only as good as what it is grounded on. Poor, stale or overshared content produces confident wrong answers and data exposure.

Copilot does not give anyone extra permissions. It does make existing permissions far easier to use. A site shared with "Everyone except external users" years ago was safe only because nobody went looking. Now people don't have to go looking.

The knowledge management community has been saying this for a while. APQC's 2026 KM Playbook puts it bluntly: "AI doesn't fix KM. It amplifies whatever foundation you already have." This is a stewardship problem, not a storage problem.

## Four lenses, one layer

Each lens gets its own post over the coming weeks.

- **Preparation**—making content AI-ready. Information architecture, removing redundant, obsolete and trivial (ROT) content, choosing authoritative sources, metadata, and fixing oversharing before rollout. SharePoint Advanced Management (SAM) is included with the Copilot licence and does much of the heavy lifting.
- **Governance**—keeping knowledge fresh and safe. Ownership, lifecycle policies, access reviews, sensitivity labels and retention, and lineage for structured data.
- **Human value**—everyone is a knowledge curator. Tacit knowledge, communities of practice and writing for both people and AI.
- **Measurement**—is your knowledge healthy? Oversharing exposure, label and owner coverage, freshness and the quality of grounded answers.

Preparation without governance decays within a year. Governance without measurement is guesswork. None of it works if the people who hold the knowledge don't see curation as part of their job.

## Common traps

- **Expecting the index to judge.** Semantic search finds similar content. It does not know which of six near-identical travel policies is the current one. That signal has to come from you, through structure, metadata and clear ownership.
- **Locking everything down.** Restricted Content Discovery can hide high-risk sites from organisation-wide search and Copilot while you review them. Microsoft's own guidance warns that overuse reduces the completeness and relevance of answers. Hiding content is a holding action, not a strategy.
- **Making it an IT project.** APQC's advice for 2026 is that IT should not drive AI alone, and that KM teams are needed to make sure content structure and relevance are sound.
- **Forgetting structured data.** Many of the questions people actually ask—sales by region, open cases, stock levels—live in Dataverse, Fabric and line-of-business systems, not in documents.

Readers with a SharePoint background will recognise most of this. Content types, managed metadata, site ownership and lifecycle were always good practice. If you lived through the Syntex content understanding years, you will also recognise autofill columns, now part of Copilot in SharePoint. What has changed is the cost of ignoring them.

## Where are you today?

Score each lens using its Level 3 ("Defined") descriptor. If you can't honestly say yes, you're at Level 1 or 2 for that lens. The full five-level rubrics follow in each lens post.

| Lens | Level 3 · Defined |
|---|---|
| Preparation | Each domain has identified authoritative sources, information architecture and metadata follow standards, and key systems are connected. |
| Governance | Priority areas have site and data owners, access reviews and labelling. |
| Human value | Knowledge roles (owners and curators) are defined, with guidance on writing AI-friendly content. |
| Measurement | Oversharing, label coverage and ownership are tracked, and feedback on AI answers is collected. |

## Moving up a level

- **From Ad hoc to Emerging:** run an oversharing baseline. The data access governance site permissions report in SharePoint admin centre, or the weekly default data risk assessment in Microsoft Purview, will show where to start. Clean up the ten broadest sites first.
- **From Emerging to Defined:** for each business domain, name the authoritative source and its owner. Give policy, procedure and FAQ content a content type with owner and review date fields.
- **From Defined to Managed:** point agents at curated knowledge sources instead of the whole tenant, give every data product an owner, and put core metrics into governed semantic models.

## One measure to start with

**Authoritative source coverage:** the share of your top 20 business questions that have a named, owned and current source. Build the list from service desk tickets, intranet search logs or Copilot Studio question themes. Then check each source against the SAM site ownership report and its last review date. The first number is usually low. It moves fast once someone is accountable.

Start with the questions. Name the sources. Give them owners. Clean up before you scale.

Copilot and agents are only as good as what they are grounded on, so treat knowledge as something you prepare, govern, share and measure—not a pile of files you hope the index will sort out.

## Further reading

- [Semantic indexing for Microsoft Copilot](https://learn.microsoft.com/en-us/microsoftsearch/semantic-index-for-copilot) — how the index is built from Microsoft Graph and respects permissions.
- [Copilot connectors overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview) — synced versus federated (MCP) connectors explained.
- [What is SharePoint Advanced Management?](https://learn.microsoft.com/en-us/sharepoint/advanced-management) — the sprawl, lifecycle and oversharing controls in one place.
- [Microsoft IQ documentation](https://learn.microsoft.com/en-us/microsoft-iq/) — Microsoft's current framing of Work IQ, Fabric IQ, Foundry IQ and Web IQ.
- [SharePoint at 25: putting knowledge to work in the AI era](https://www.microsoft.com/en-us/copilot/blog/2026/03/02/sharepoint-at-25-how-microsoft-is-putting-knowledge-to-work-in-the-ai-era/) — Jeff Teper on SharePoint as Copilot's main grounding source.
- [The 2026 Knowledge Management Playbook (APQC)](https://pages.apqc.org/rs/159-OVJ-322/images/2026%20Knowledge%20Management%20Playbook.pdf?version=0) — research on why KM foundations decide AI outcomes.
- [Why your SharePoint needs an information architecture before AI](https://www.danielanderson.io/articles/sharepoint-information-architecture-before-ai/) — Daniel Anderson (MVP) on the three foundations to fix first.
