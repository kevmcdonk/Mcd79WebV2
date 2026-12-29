---
title: "Four lenses, five levels: how to judge your AI maturity"
date: "11 January 2027"
published: "2027-01-11"
section: "thoughts"
order: 2
excerpt: "A maturity score is only useful if it is honest, backed by evidence and tells you which single step to take next."
tags: ["maturity","assessment","Measurement","Governance"]
---

The easiest way to judge AI maturity is to count things: licences assigned, active users, agents built. The harder question is whether any of it is repeatable, owned and getting better.

Counting tells you about activity. Maturity is about whether the organisation could do it again tomorrow, without the three people who made it work last time.

Last week I introduced the four layers of the Intelligent Frontier Organisation. This week is about the tool you use on every one of them: four lenses, five levels, and a way of scoring that does not flatter you.

## Four lenses, one question each

Each lens asks a different question of the same layer.

- **Preparation:** what needs to be in place before you can deliver? Licences, configuration, scenarios, content, controls.
- **Governance:** what keeps it supported, safe and current once it is live? Owners, approvals, release management, support, retirement.
- **Human value:** what role do people play—their judgement, confidence and wellbeing? This is where accountability lives.
- **Measurement:** what indicators show it is working? Use and outcome, measured separately.

It is worth comparing this with Microsoft's own framing. Copilot controls organises admin work into three pillars: security and governance, management controls, and measurement and reporting **[Verify: pillar names as on the Microsoft Learn page last updated November 2026]**. That maps well onto three of the lenses. There is no pillar for human value, and that is reasonable for an admin framework. But it is a reminder that the vendor's control plane will not tell you whether people trust the output or know when not to use it. You have to look for that yourself.

## Five levels, and where they come from

The five levels are deliberately familiar:

1. **Ad hoc** — individual and unplanned.
2. **Emerging** — early structure, mostly reactive.
3. **Defined** — documented, repeatable and owned.
4. **Managed** — data-driven, automated where possible.
5. **Frontier** — continuously optimised and embedded in how the organisation runs.

They borrow from a long line of maturity models. The CMMI Institute's maturity levels run from Initial (unpredictable and reactive) through Managed, Defined and Quantitatively Managed to Optimizing. MITRE's AI Maturity Model uses Initial, Adopted, Defined, Managed and Optimized across six pillars, from strategy and data to ethical use **[Verify: MITRE's publication page is dated November 2023; check for a newer version of the model]**.

Two ideas from that literature matter most. CMMI says each level builds on the one before, and that organisations benefit from a level only when improvement is focused on business results. MITRE is blunter about targets: "Not all organizations will need or want to attain a level 5." I agree. Frontier describes a cell that is continuously optimised. It is not an instruction to optimise every cell.

## How to score

Use the rubric for each cell and apply four rules.

**Score what is consistent, not what is best.** Give the highest level the organisation meets consistently—not the level your most advanced team reached. One brilliant department does not make the organisation Defined.

**Score with evidence.** Every score needs at least one artefact you could show a sceptical colleague: a dashboard, a policy with a date on it, an agent registry, a set of evaluation results, meeting notes from a review. If the evidence is "we're planning to", the score is the level below.

**Score in a group.** Ask the layer owner, someone from the business and someone from security or risk to score separately, then compare. Disagreement is a finding, not a nuisance. It usually means the practice exists in one place and not another.

**Do not average.** The lowest-scoring cell in a layer usually limits the value of the whole layer. A Managed measurement dashboard sitting on Ad hoc preparation produces confident numbers about the wrong thing. Record the profile, not a single number.

## Pick one level to move

Once you have a profile, resist the urge to fix everything. CMMI's experience is that organisations do best when they work on a small, prioritised number of practice areas at a time.

So pick one cell. Usually it is the weakest one in the layer that matters most this quarter. Move it up one level, not two. Skipping a level rarely works, because each level relies on what the one below put in place. Defined needs owners and documentation before Managed can automate anything.

This is also where my AI Productivity Framework helps. Ask whether the constraint sits at personal, team, department or organisation level. A team-level coaching gap will not be fixed by an organisation-wide policy.

## Common traps

**Scoring the plan.** A roadmap is not a capability. Score what happens today.

**Letting the tool decide the score.** A readiness report from an admin centre is good evidence for Preparation. It says little about Human value.

**Assessing once.** Products, release channels and regulations move every quarter. A score from last spring is history, not a baseline.

**Using the score as a target.** If teams are rewarded for higher numbers, the numbers will go up. Reward the evidence instead.

## Where are you today?

Score each cell against the level definitions below, at the highest level you meet consistently, with one piece of evidence for each.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | individual and unplanned |
| 2 · Emerging | early structure, mostly reactive |
| 3 · Defined | documented, repeatable and owned |
| 4 · Managed | data-driven, automated where possible |
| 5 · Frontier | continuously optimised and embedded in how the organisation runs |

Each cell has its own wording. Here is one to practise on—Experience · Measurement:

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Only licence assignment is tracked. |
| 2 · Emerging | Active-user counts are reported, with occasional surveys. |
| 3 · Defined | A dashboard brings together usage depth, retention and sentiment by persona and department. |
| 4 · Managed | Usage is linked to business outcomes for each scenario, with baselines, comparison groups and targets. |
| 5 · Frontier | Continuous measurement drives product decisions, leading indicators predict value, and results are published openly. |

## Moving up a level

- **From Ad hoc to Emerging (in how you assess):** score one layer this month, with the layer owner and one colleague from outside IT. Write the evidence next to each score, even if it is thin.
- **From Emerging to Defined:** score all four layers with a small cross-functional group, record disagreements, and agree one cell per layer to move by one level this quarter.
- **From Defined to Managed:** re-score every quarter, keep the evidence in one place, and track how many cells moved—and how many slipped back—alongside the business outcomes they were meant to support.

## One measure to start with

**Evidence coverage: the share of scored cells backed by a current artefact.** After each assessment, count the cells with a dated piece of evidence less than three months old, and divide by the cells you scored. It is a simple check on honesty. A rising score with falling evidence coverage is a warning, not a win.

Score what is consistent. Bring evidence. Argue about the gaps. Pick one cell. Move it one level. Score again next quarter.

A maturity score is only useful if it is honest, backed by evidence and tells you which single step to take next.

## Further reading

- [CMMI levels of capability and performance — CMMI Institute](https://cmmiinstitute.com/learning/appraisals/levels) — the original five-level maturity scale and the case for improving a few practice areas at a time.
- [The MITRE AI Maturity Model and Organizational Assessment Tool Guide — MITRE](https://www.mitre.org/news-insights/publication/mitre-ai-maturity-model-and-organizational-assessment-tool-guide) — an AI-specific model with six pillars and five assessment levels.
- [Copilot controls overview — Microsoft Learn](https://learn.microsoft.com/en-us/copilot/implement/copilot-controls-overview) — Microsoft's security, management and measurement pillars, useful evidence for three of the lenses.
- [Copilot Success Kit — Microsoft Adoption](https://adoption.microsoft.com/en-us/copilot/success-kit/) — readiness, enablement and scenario resources that make good Preparation evidence.
- [2025: The year the Frontier Firm is born — Microsoft Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born) — why organisations sit in several phases at once.
- [Why AI productivity needs a framework — Mcd79](https://www.mcd79.com/thoughts/2026/08/12/why-ai-productivity-needs-a-framework/) — finding the level at which a constraint really sits.
