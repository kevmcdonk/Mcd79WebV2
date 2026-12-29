---
title: "Experience · Preparation: getting people, devices and apps Copilot-ready"
date: "1 February 2027"
published: "2027-02-01"
section: "thoughts"
order: 5
excerpt: "A good first week with Copilot is designed, not discovered: the right people, on current apps, with a clear reason to open it."
tags: ["Copilot","Adoption","Champions","Deployment"]
---

The easiest way to start a Copilot rollout is to assign licences and send an announcement. The harder question is what happens in the first ten minutes after someone opens it.

If the button is missing because their apps are on the wrong update channel, if the agents on offer have nothing to do with their job, or if nobody has shown them a single useful scenario, that first impression sets the tone. A poor first experience kills adoption, and it is hard to win people back.

Preparation is the unglamorous work that prevents that. It covers a licensing strategy, current app update channels, Teams and Outlook configuration, pinning Copilot, deciding which agents are available, persona-based scenarios, a champions network and onboarding journeys.

## Start with personas, not licences

A persona-led rollout matches licences to the places where value is highest. The public evidence supports being deliberate. The Home Office began its 10,000-licence pilot by allocating licences in proportion to staffing, then redistributed them towards business priorities. Inactive users were offered help first; continued inactivity meant the licence went to someone who wanted it. The same report found that roles with clear, repeatable pain points—drafting, summarising, coordination—saw value sooner than specialist roles such as policy or science, which needed more tailoring.

Microsoft's own tooling points the same way. The readiness report in the Microsoft 365 admin center is designed to help decide who should get licences, both at first and as assignments change. The Copilot Dashboard suggests heavy users of the free Copilot Chat as candidates for a full licence. And the adoption site's Scenario Library offers example outcomes and success measures by industry and role, which is a better starting point for a persona than a feature list.

At team level, the question is simple: what are the three tasks this group does every week that are worth doing better?

## Get the plumbing right first

Nothing undermines confidence faster than a feature one colleague has and another doesn't.

- **Update channels.** Copilot in the desktop apps needs Microsoft 365 Apps on Current Channel or Monthly Enterprise Channel. Since July 2026, Semi-Annual Enterprise Channel receives feature and security updates monthly, on the same basis as Monthly Enterprise Channel **[Verify: how this change affects Copilot eligibility for devices still reporting as Semi-Annual]**. Microsoft recommends Cloud Update in the Microsoft 365 Apps admin center for moving and keeping devices current.
- **Network and app.** Microsoft Learn notes that the Copilot app is now called Microsoft Copilot and that its primary address is moving to copilot.cloud.microsoft, so check that proxies, firewalls and Conditional Access do not block it **[Verify: naming and endpoint guidance at publication]**.
- **Entry points.** Admins can pin the Copilot app to the Windows taskbar and pin Copilot Chat in Microsoft 365 apps.
- **Meetings.** Copilot can work during a Teams meeting without a saved transcript, but using it after the meeting needs transcription. Decide this deliberately with your records and privacy teams.

Microsoft's own configuration guidance makes an important point: these settings are not universal recommendations to switch everything on. Review each against your security, compliance and regulatory requirements.

## Decide what people will see on day one

Some agents are already there. Microsoft preinstalls and pins agents such as Researcher and Analyst for licensed users. Admins can then shape the rest.

In the Microsoft 365 admin center, availability and installation are separate. You can make an agent *available to* one group, so they can find and add it, and *install* it for another group, so it is simply there. Admins can also pin deployed agents and rank the pinned list.

Preinstall the two or three agents each persona genuinely needs. Make a wider set available. Leave the rest for later. Finance should not scroll past an HR agent to find month-end help.

## Champions and onboarding

Microsoft's adoption guide for IT admins ends its five steps with a welcome email and the in-product Copilot onboarding experience. That experience can include a link to your AI usage policy, and completion can be tracked through Viva Learning reporting.

Champions turn that into something human. Microsoft's champions guidance suggests a role charter so the role has clear boundaries, a 30-day Copilot Activation Sprint, a prompt-a-thon toolkit and a Viva Engage community template.

The evidence for investing here is consistent. In the Home Office pilot, trained users recorded 25 Copilot actions a week against 18 for untrained users, and training was among the factors most strongly linked to confidence. The UK government's cross-department experiment found that people less familiar and confident with AI saw lower benefits, and concluded that training was essential. The Department for Business and Trade added a useful nuance: self-led training and experimentation did more for satisfaction than formal departmental sessions, which people often found too introductory.

Onboarding should be role-based: a five-minute walkthrough of the task someone does every Monday beats a generic list of prompts.

## Common traps

- **Licences to enthusiasts only.** Early adopters are useful, but they are not representative. Mix volunteers with a deliberate sample.
- **Apps behind the licence.** Licences arrive before devices are on a supported channel. Users see nothing and assume it is broken.
- **Every agent on by default.** A cluttered surface on day one teaches people to ignore it.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Licences go to enthusiasts on request. There are no defined scenarios, and people find features by chance. |
| 2 · Emerging | A pilot group has basic training. Some app and device readiness checks are done, but scenarios are generic. |
| 3 · Defined | There is a persona-based rollout plan, apps are on supported channels, a champions network is active and each role has onboarding content. |
| 4 · Managed | Licence allocation is driven by usage and value data. Each function has a scenario library, and relevant agents are deployed to roles in advance. |
| 5 · Frontier | The experience is tuned continuously for each persona. New capabilities launch with ready-made scenarios within weeks of release, and Copilot is the default way of working. |

## Moving up a level

- **From Ad hoc to Emerging:** run a pilot with a mixed group of volunteers and randomly selected staff, and check app channel and network readiness before licences go out.
- **From Emerging to Defined:** define three to five personas, write two or three scenarios for each, recruit champions from those teams and give each persona its own onboarding content.
- **From Defined to Managed:** review licence allocation every quarter using usage data, reallocate inactive licences after offering support, and preinstall the agents each role needs before people arrive.

## One measure to start with

**Four-week activation rate per rollout wave.** For each wave of newly licensed people, track the share who are active in each of their first four weeks. Use the Copilot Dashboard in Viva Insights with weekly aggregation and the Returning users insight, filtered by the group or organisation attribute for that wave. If activation drops after week one, the problem is usually scenarios or support, not the technology.

Pick your personas. Fix the channels before the licences land. Decide what appears on day one. Give every group a champion and a reason to come back.

A good first week with Copilot is designed, not discovered: the right people, on current apps, with a clear reason to open it.

## Further reading

- [Microsoft Copilot adoption and onboarding guide for IT admins (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/adopt/enablement-resources) — the five-step path from readiness to welcome email.
- [Optimize Microsoft Copilot configuration settings (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/implement/optimize-copilot-configuration-settings) — configuration areas to review, with the caveat that they are not universal defaults.
- [Change the Microsoft 365 Apps update channel (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365-apps/updates/change-update-channels) — Cloud Update and the July 2026 channel changes.
- [Microsoft Copilot for Champions (Microsoft Adoption)](https://adoption.microsoft.com/en-us/copilot/champions/) — role charter, activation sprint and community templates.
- [M365 Copilot evaluation report (Home Office, GOV.UK)](https://www.gov.uk/government/publications/m365-copilot-evaluation-report/m365-copilot-evaluation-report) — licence reallocation and the effect of training in a 10,000-licence pilot.
- [Microsoft 365 Copilot Experiment: Cross-Government Findings Report (GDS)](https://www.gov.uk/government/publications/microsoft-365-copilot-experiment-cross-government-findings-report/microsoft-365-copilot-experiment-cross-government-findings-report-html) — 20,000 staff, and why familiarity and training mattered.
- [Deploy Microsoft 365 Apps on Current or Monthly Enterprise Channel with Intune (Tenant Recipes)](https://tenantrecipes.com/recipes/intune-deploy-m365-apps-channel.html) — a practical community checklist with known pitfalls.
