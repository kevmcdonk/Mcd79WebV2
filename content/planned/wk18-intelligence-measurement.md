---
title: "Intelligence · Measurement: do your agents actually do the job?"
date: "3 May 2027"
published: "2027-05-03"
section: "thoughts"
order: 18
excerpt: "Usage tells you an agent is busy; evaluation, outcomes and cost per successful task tell you whether it is worth keeping."
tags: ["Intelligence","Agent evaluation","Copilot Credits","Measurement"]
---

The easiest thing to measure about an agent is how often it is used. Every platform gives you that number for free. The harder question is whether the agent did the job—correctly, safely and at a cost the work can justify.

A busy agent can be a failing one. People may be retrying because the first answer was wrong, or sessions may quietly end in escalation.

Measurement for the Intelligence layer is about indicators of whether agents do the job: task completion, accuracy and evaluation scores, escalation and hand-off rates, tool-call success and latency, skill reuse, cost per task in Copilot Credits, and process KPIs such as cycle time. These show whether agents actually deliver outcomes, and at what cost, so you can decide where to invest.

## Measure use and outcome separately

Start by keeping two questions apart. Is the agent being used? Is it succeeding? The first is about adoption. The second is about quality and value, and it needs a definition of success that the business owner signs off.

Microsoft's Cloud Adoption Framework is helpful here. It asks that every production agent has defined acceptance thresholds approved by the business owner, and it suggests cost per successful task as a measure where outcomes are comparable. It also asks for a business baseline before the agent arrives—without one, improvement claims lack credibility.

## Evaluate before release

Evaluation is the agent equivalent of testing. In Copilot Studio, agent evaluation runs a test set of questions or conversations against an agent and scores each case. Methods include answer quality (relevance, groundedness, completeness and abstention), meaning match against an expected answer, tool use, keyword and exact match, content safety and custom criteria. Each case passes or fails, the run gets a pass rate, and you can compare runs over time. Copilot Studio also warns you when the agent's model has changed since the last evaluation.

Microsoft Foundry takes a similar approach for pro-code agents, with built-in agent evaluators split into two families. System evaluators look at the end-to-end outcome—task completion, task adherence, intent resolution. Process evaluators look at the steps—tool selection, tool input accuracy, tool call accuracy and tool call success **[Verify: several of these evaluators are marked preview]**.

The wider community has useful practice to add. Anthropic's engineering guidance on agent evals separates capability evals, which start with a low pass rate and give you something to improve, from regression evals, which should sit near 100% and catch backsliding. It suggests 20 to 50 tasks drawn from real failures is a good start. It also makes a point every business owner will recognise: grade the outcome, not the transcript. An agent saying "your flight is booked" is not the same as a booking existing. And because agents vary between runs, it suggests measuring consistency—how often all of several attempts succeed—for customer-facing agents where reliability matters.

## Monitor outcomes and escalations in production

Evaluation tells you what happens in test. Production tells you what happens in reality.

Copilot Studio's Monitor page classifies engaged sessions as resolved, escalated or abandoned. Escalations are split into system intended (a business rule handed off, as designed), system unintended (the user got stuck) and user requested. That distinction matters: a rising intended-escalation rate may be the agent working well, while a rising unintended rate means it is failing. The same page shows tool use and tool success, answer rate and sampled answer quality, and lets you define up to three custom business metrics in natural language **[Verify: custom metrics were in preview]**.

Foundry's observability combines continuous evaluation of sampled production traffic, scheduled evaluation against test sets to detect drift, and tracing built on OpenTelemetry. At estate level, Microsoft Agent 365 shows how many people use agents, how many hours agents run and Copilot Credit consumption by user, group, agent and service.

## Put a price on each task

Copilot Credits make cost visible, which is a gift if you use it. Copilot Studio's published billing rates for the standard harness include 2 credits for a generative answer, 5 for an agent action and 10 for tenant graph grounding. Reasoning models add a premium charge of 10 credits per 1,000 billed tokens, which Microsoft's own worked example shows can turn a single answer into well over a hundred credits **[Verify: rates change—check the current billing rates page and Copilot Credits Guide before publishing]**.

Two cautions. First, employee-facing use by Microsoft 365 Copilot-licensed users is often included at no extra charge, so credits alone understate the true cost—include licences when you compare. Second, the newer Microsoft Copilot harness bills differently from the standard harness, including credits consumed while building, testing and evaluating **[Verify: confirm current harness names and billing model]**.

Then divide. Credits consumed by an agent over a period, divided by the tasks it completed successfully, gives cost per successful task. Set that against the baseline cost of doing the task without the agent.

## Common traps

- **Counting sessions as success.** Usage without outcome is activity, not value.
- **Trusting an uncalibrated judge.** Anthropic's guidance stresses that model-based graders need calibrating against human experts before you trust their scores.
- **Testing once.** Instructions, models and tools change; evaluation should run on every material change.
- **Measuring cost without success.** A cheap agent that fails half the time is expensive.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Success is judged on anecdotes. |
| 2 · Emerging | Each agent has basic usage counts. |
| 3 · Defined | Key agents have evaluation sets, and task success and escalation are tracked. |
| 4 · Managed | Cost per outcome and process KPIs are measured, evaluation runs continuously in production, and versions are A/B tested. |
| 5 · Frontier | Agents are managed as a portfolio, and each one is invested in, improved or retired based on measured outcomes. |

## Moving up a level

- **Ad hoc to Emerging:** turn on and review the built-in analytics for every agent, and record active users and sessions monthly in your agent register.
- **Emerging to Defined:** for each of your top five agents, agree a definition of success with the business owner, build a 20–50 case test set from real failures, and track pass rate and unintended escalation monthly.
- **Defined to Managed:** connect evaluation to your release process, run scheduled evaluation in production, and report cost per successful task alongside a process KPI such as cycle time.

## One measure to start with

**Cost per successful task:** Copilot Credits (or model and hosting cost) consumed by an agent in a month, divided by the number of tasks it completed successfully in that month. Take consumption from the agent's Monitor page or the Power Platform admin center, and successful tasks from resolved sessions or a task-completion evaluator. Track it next to the pre-agent baseline. It is the number that tells you whether to invest, improve or retire.

Define success first. Test before you ship. Watch outcomes, not just sessions. Price every task. Retire what doesn't earn its keep.

Usage tells you an agent is busy; evaluation, outcomes and cost per successful task tell you whether it is worth keeping.

## Further reading

- [About agent evaluation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-intro) — how Copilot Studio test sets and evaluation work.
- [Monitor conversational agent effectiveness](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-improve-agent-effectiveness) — conversation outcomes, escalation types, tool use and answer quality.
- [Agent evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/agent-evaluators) — Foundry's system and process evaluators for agents.
- [Observability in generative AI](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability) — evaluation, monitoring and tracing across the agent lifecycle in Foundry.
- [Billing rates and management](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management) — Copilot Credit rates and worked examples for Copilot Studio.
- [Operational standards for AI agents](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards) — Cloud Adoption Framework guidance on acceptance criteria and cost per successful task.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — Anthropic's practical guide to capability and regression evals, graders and non-determinism.
