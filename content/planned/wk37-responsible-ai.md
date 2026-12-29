---
title: "Responsible AI and ethics in practice"
standfirst: "Responsible AI is not a set of values on a wall; it is a few habits done every time the stakes rise."
week: 37
publish_date: 2027-09-13
layer: "Cross-cutting (most visible in Infrastructure)"
lens: "Responsible AI & Ethics (recommended theme)"
tags: [responsible-ai, ethics, impact-assessment, transparency]
---

The easiest way to "do" responsible AI is to publish a set of principles. The harder question is what changes on the day a team wants to put an agent in front of customers.

Most organisations now have AI principles. Far fewer can show what those principles did: which use was redesigned, which was paused. Trust is fragile. Ethical failures damage reputation faster than technical ones, and regulators increasingly expect evidence rather than intent.

That is why Responsible AI & Ethics is a recommended theme across the four-layer model, rather than a line inside one layer.

## Why it sits across the model, not inside Infrastructure

In the original model, the Governance lens of the Infrastructure layer covers policy, risk registers, compliance and audit. That is necessary, but it mostly asks "is this allowed and secure?" Responsible AI asks wider questions: is it fair, is it transparent, who could be harmed, and would the people affected think it reasonable?

Those questions show up in every layer: whether people know AI is involved (Experience), how much autonomy an agent has (Intelligence), whose data is used (Knowledge & Data). A theme keeps responsible AI in each conversation instead of leaving it to one committee at the end.

## Start with an impact assessment, early

Microsoft's Responsible AI Standard (v2, published externally in June 2022) is still one of the clearest public examples of turning principles into requirements. It asks teams to complete an impact assessment early—typically while defining the product vision—and to review it at least annually, when new intended uses are added and before moving to a new release stage. It also requires teams to design for human oversight, including awareness of "automation bias", and to tell people when they are interacting with an AI system unless that is obvious from context.

You do not need Microsoft's full process. You do need a short assessment asking: what is this for, who is affected, what happens when it is wrong, who can override it, and how will people know?

The UK public sector has its own version. The *AI Playbook for the UK Government* (February 2025) sets out ten principles, including meaningful human control at the right stages and being open with the public about where AI is used. The government's AI Knowledge Hub summary goes further: humans must validate high-risk decisions influenced by AI, and teams should record their use in the Algorithmic Transparency Recording Standard. Private organisations can borrow both ideas.

## Deployers have responsibilities too

Most readers of this blog deploy AI rather than build models. That matters. Microsoft's 2026 Responsible AI Transparency Report describes a re-engineered Responsible AI Standard with, for the first time, a separate Deployer Chapter covering how Microsoft itself deploys third-party AI applications. Its four steps are a useful checklist for anyone rolling out Copilot or agents:

- **Assess** the provider's documentation on capabilities, limitations and safeguards.
- **Deploy** with mitigations and oversight for risks specific to your use.
- **Detect and respond** by monitoring performance, feedback and incidents.
- **Inform** users about intended uses, limitations and safeguards.

The report also notes that agentic systems shift risk towards access, permissions, memory and use over time. **[Verify: the 2026 report was published on 1 September 2026; check whether a 2027 edition has superseded it before publishing.]**

## Fairness and transparency are evidence, not adjectives

For most organisations using Copilot and agents, fairness questions are practical: does this agent work equally well for colleagues who write in a second language or use assistive technology? Does it shape decisions about people—hiring, performance, eligibility—where unequal treatment matters most?

That last category is where UK regulators are focusing. The ICO published final guidance on automated decision-making in December 2026, reflecting the new UK GDPR rules introduced by the Data (Use and Access) Act. Its *Recruitment Rewired* work found that many employers using automated recruitment were likely making solely automated decisions without meaningful human involvement. The ICO also said it planned to consult on a statutory AI and automated decision-making code of practice in spring 2027, and to publish guidance on agentic AI. **[Verify: status of the ICO AI and ADM code of practice and agentic AI guidance by September 2027; also confirm the regulator's current name, as the ICO's functions were due to transfer to a new Information Commission.]**

The public expect this. The Ada Lovelace Institute and Alan Turing Institute's 2025 survey of 3,513 UK residents found that 72% said laws and regulation would increase their comfort with AI. Around two-thirds (65%) said procedures for appealing decisions would help, and 61% wanted more information about how AI was used in a decision. Appeal routes and explanations are not optional extras. They are what trust looks like in practice.

## Common traps

**Principles with no process.** If nothing in your delivery lifecycle references them, they are decoration.

**One-off assessments.** An assessment done at approval and never revisited misses the new uses that cause most problems.

**Rubber-stamp oversight.** A human who cannot realistically challenge an output is not oversight. The ICO's guidance on meaningful human involvement is a good test.

**Silent AI.** If customers or colleagues discover AI involvement after the fact, you have lost trust you did not need to lose.

**Treating responsible AI as the brake.** Done early, it shapes better design. Done late, it only says no.

## Where are you today?

Place yourself against the rubric using evidence from real deployments, not policy documents.

| Level | What it looks like |
|---|---|
| 1 Ad hoc | There are no principles. |
| 2 Emerging | Principles are published. |
| 3 Defined | Higher-risk uses get impact assessments, and users are told when AI is involved. |
| 4 Managed | Bias and fairness are tested, oversight standards are set, and an external body reviews the work. |
| 5 Frontier | Responsible AI is built into design, reporting is public, and stakeholders are involved. |

## Moving up a level

- **From 1 to 2:** Adopt a short set of principles, ideally mapped to an existing framework such as Microsoft's six AI principles or the UK AI Playbook, and name an accountable owner.
- **From 2 to 3:** Introduce a one-page impact assessment for any use that affects decisions about people, customers or the public, and agree a standard disclosure line for AI-assisted interactions and content.
- **From 3 to 4:** Test higher-risk uses with the groups most likely to be affected, define what meaningful human oversight means for each, and invite an external reviewer—an ethics panel, internal audit or an academic partner—to challenge a sample each year. The Alan Turing Institute's *AI Ethics and Governance in Practice* workbooks are a free, practical starting point for building that capability.

## One measure to start with

**Share of higher-risk AI uses with an in-date impact assessment and a user disclosure in place.** From your AI inventory (if you lack one, start there), flag uses that inform decisions about people or face the public. Record whether each has an impact assessment reviewed in the last twelve months and a disclosure to users. Report the percentage meeting both.

Write it down early. Revisit it when the use changes. Tell people. Keep humans able to say no. Show your working.

Responsible AI is not a set of values on a wall; it is a few habits done every time the stakes rise.

## Further reading

- [Microsoft Responsible AI Standard v2: General Requirements (PDF)](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf) — a detailed public example of principles turned into requirements.
- [2026 Responsible AI Transparency Report — Microsoft](https://www.microsoft.com/en-us/corporate-responsibility/topics/responsible-ai/reports/transparency-report/) — the re-engineered Standard and the new Deployer Chapter.
- [AI Playbook for the UK Government — GOV.UK](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government) — ten principles for safe, responsible AI use in the public sector.
- [10 principles for using AI — AI Knowledge Hub](https://ai.gov.uk/knowledge-hub/how-to/principles/) — the playbook principles in short, practical form.
- [AI and biometrics strategy update, December 2026 — ICO](https://ico.org.uk/about-the-ico/our-information/our-strategies-and-plans/artificial-intelligence-and-biometrics-strategy/ai-and-biometrics-strategy-update-december-2026/) — the regulator's work on automated decisions, recruitment and agentic AI.
- [How do people feel about AI? 2025 — Ada Lovelace Institute](https://www.adalovelaceinstitute.org/press-release/ada-turing-survey-2025/) — what the UK public expect from AI governance.
- [AI Ethics and Governance in Practice — The Alan Turing Institute](https://www.turing.ac.uk/research/research-projects/ai-ethics-and-governance-practice) — free workbooks for putting AI ethics into practice.
