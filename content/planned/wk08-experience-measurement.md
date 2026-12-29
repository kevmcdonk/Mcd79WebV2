---
title: "Experience · Measurement: from active users to meaningful use"
date: "22 February 2027"
published: "2027-02-22"
section: "thoughts"
order: 8
excerpt: "Active users tell you Copilot is being opened; meaningful use tells you it has become part of how the work gets done."
tags: ["Copilot","Measurement","Copilot Analytics","Viva Insights"]
---

The easiest number to report about Copilot is the percentage of licensed people who are active. The harder question is what "active" actually tells you.

In the Copilot Dashboard, an active Copilot user is someone who took at least one Copilot action in the previous 28 days. One action. It shows presence, not progress, and it tends to rise in almost any rollout with decent communications.

Licence counts do not show value either. Good measurement does two jobs: it points enablement at the right people, and it justifies continued investment. This lens is about the indicators of successful use in the flow of work—active-user percentage, actions per active user, four-week retention, agent sessions, sentiment and time saved—and how to read them honestly.

## Know what your tools measure

Microsoft groups its reporting under Copilot Analytics. Microsoft Learn describes six areas: the readiness and adoption report in the Microsoft 365 admin center, the Copilot Dashboard and Agent Dashboard in Viva Insights, a Consumption Dashboard for Copilot Credits, ready-made Copilot Analytics reports, and Advanced Reporting with more than 100 Copilot metrics and the option to upload your own business data.

The Copilot Dashboard organises its metrics into readiness, adoption, impact and sentiment. Microsoft's wider Copilot controls guidance frames measurement as readiness and adoption, productivity impact, and business value and ROI—the same separation I referred to in [The value of Copilot is in the work](https://www.mcd79.com/thoughts/2026/08/12/the-value-of-copilot-is-in-the-work/).

Two details matter before you put any of this in front of leaders. Data covers the previous 28 days with up to a six-day delay. And metrics are hidden for groups smaller than your minimum group size, which is a privacy protection, not a bug.

## Move from breadth to depth and habit

The dashboard now gives you better ways to see depth.

- **Usage levels.** Over a rolling 12 weeks, *Power users* average 15 or more actions a week and used Copilot in at least nine of those weeks. *Habitual users* average 1 to 14 actions a week with the same consistency. *Novice users* have used it but not consistently.
- **Returning users.** The share of people who took at least one action in both the current and the preceding period, weekly or monthly. This is your retention measure.
- **App breadth.** Which apps and features each group actually uses.

The Home Office's 2026 evaluation shows why this matters. Weekly active use held at about 80% of deployed licences, which looks steady. Underneath, habitual users grew from 2% to 21% of users between June and December 2025, while the share using Copilot broadly across many apps fell as people settled into one to three preferred apps. A flat headline hid a real shift towards habit.

For agents, the Activity tab in the Microsoft 365 admin center shows active users, sessions (a new session starts after 30 minutes of inactivity), exceptions and run-time per agent. Microsoft notes that these figures will not match the separate Copilot agents usage report, because each covers different surfaces **[Verify: agent metrics in the Copilot Dashboard are marked as public preview]**.

## Treat sentiment and time saved carefully

The impact page includes a satisfaction rate based on thumbs-up and thumbs-down reactions, shown only when there are at least 30 responses from five or more people. Sentiment can also come from Viva Pulse, Viva Glint or an uploaded survey using four standard statements about quality, effort, speed and productivity.

Then there is *Copilot assisted hours*. Microsoft is clear that it is a general estimate: actions are multiplied by research-based assistance factors, such as six minutes for many search, summary and creation actions. *Copilot assisted value* multiplies those hours by an hourly rate that defaults to US$72 and can be changed. Microsoft MVP Samir Daoudi's advice is sound: treat assisted hours as a directional indicator, and pair it with your own before-and-after task timings.

Self-reported time saved needs the same care. The cross-government experiment reported an average of 26 minutes a day, but the figures were self-reported. The Department for Business and Trade found no evidence that time savings had led to improved productivity, and colleagues outside the pilot had not noticed a difference. Both can be true at once.

## Link use to outcomes

To move beyond adoption, measure outcomes for specific scenarios:

- **Agree the outcome first.** Shorter preparation cycle, fewer missed actions, faster case closure—whatever "better" means for that task.
- **Take a baseline before rollout.** A baseline taken after training is not a baseline, as trainer Josh Igoe puts it in his measurement guide.
- **Use a comparison.** The Home Office ran A/B sessions with independent assessors alongside its surveys. Even a simple comparison between a pilot team and a similar team helps.
- **Bring in business data.** Advanced Reporting lets you upload organisational metrics, so Copilot usage can sit next to the measures your leaders already track.
- **Report at group level.** Agree with HR and your data protection lead how usage data will be used.

## Common traps

- **Celebrating active users.** It is the start of the story, not the end.
- **Quoting assisted value as ROI.** A finance director will ask where the hourly rate and multipliers came from.
- **Extrapolating surveys.** Multiplying an average from engaged respondents across everyone licensed overstates the result.
- **Measuring individuals.** It erodes trust faster than any metric can build it.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Only licence assignment is tracked. |
| 2 · Emerging | Active-user counts are reported, with occasional surveys. |
| 3 · Defined | A dashboard brings together usage depth, retention and sentiment by persona and department. |
| 4 · Managed | Usage is linked to business outcomes for each scenario, with baselines, comparison groups and targets. |
| 5 · Frontier | Continuous measurement drives product decisions, leading indicators predict value, and results are published openly. |

## Moving up a level

- **From Ad hoc to Emerging:** move from licence counts to the active-user and returning-user views in the Copilot Dashboard, and run a short sentiment survey every quarter.
- **From Emerging to Defined:** upload organisational data so you can see usage levels, retention and sentiment by persona and department on one page.
- **From Defined to Managed:** pick two scenarios, agree outcome measures and baselines, add a comparison group, and bring the business data into Advanced Reporting.

## One measure to start with

**Habitual-plus-power share of licensed users, by persona.** In the Copilot Dashboard adoption page, use the usage levels insight to count Power and Habitual users as a share of licensed employees, filtered by your persona or job function attribute. Track it monthly. It combines frequency and consistency in one number and is far harder to inflate with a launch email than active users.

Stop reporting licences. Look past active users to habit. Treat estimates as estimates. Agree outcomes before you measure them. Report what did not work as well as what did.

Active users tell you Copilot is being opened; meaningful use tells you it has become part of how the work gets done.

## Further reading

- [Copilot Analytics introduction (Microsoft Learn)](https://learn.microsoft.com/en-us/viva/insights/copilot-analytics-introduction) — the six areas of Copilot Analytics and which to use when.
- [Connect to the Microsoft Copilot Dashboard (Microsoft Learn)](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard) — definitions for usage levels, returning users, assisted hours and satisfaction rate.
- [Copilot controls measurement and reporting (Microsoft Learn)](https://learn.microsoft.com/en-us/copilot/implement/copilot-controls-measurement-reporting) — readiness and adoption, productivity impact, business value.
- [M365 Copilot evaluation report (Home Office, GOV.UK)](https://www.gov.uk/government/publications/m365-copilot-evaluation-report/m365-copilot-evaluation-report) — telemetry, surveys, diaries and A/B tests used together.
- [Microsoft 365 Copilot Experiment: Cross-Government Findings Report (GDS)](https://www.gov.uk/government/publications/microsoft-365-copilot-experiment-cross-government-findings-report/microsoft-365-copilot-experiment-cross-government-findings-report-html) — 20,000 staff and the limits of self-reported time.
- [How to measure whether Microsoft 365 Copilot is actually working (Samir Daoudi, MVP)](https://www.copilot-365.com/blog/measuring-microsoft-365-copilot-usage-value.html) — what assisted hours does and does not mean.
- [Measuring Microsoft Copilot adoption and value (IGOE AI)](https://www.igoe.ai/insights/measuring-copilot-adoption/) — a four-level framework and honest reporting principles.
