---
title: "AgentOps: the lifecycle of a digital worker"
standfirst: "An agent is not finished when it is published—it is a service that has to be released, watched, improved and, one day, retired."
week: 22
publish_date: 2027-05-31
layer: Recommended (applies to every layer)
lens: Lifecycle & Operations (AgentOps)
tags: [AgentOps, Copilot Studio, Microsoft Foundry, Agent 365]
---

The easiest part of an agent's life is the day it is built. The harder question is what happens on day 90, when the model underneath it has changed, the policy it quotes has been rewritten and the person who made it has moved team.

Most organisations have a launch process for agents. Far fewer have an operating process. That gap is why I've added Lifecycle & Operations—AgentOps—as a recommended sixth lens on the four-layer model. The original four lenses (Preparation, Governance, Human value, Measurement) tell you whether a layer is ready and safe. They don't tell you whether anyone is running it. AgentOps applies to every layer: the agents in Intelligence, the knowledge sources they depend on, the connectors in Infrastructure and the experiences people actually use.

Agents degrade as models, data and processes change. An agent that is built and then forgotten becomes a liability.

## Treat every change as a release

Microsoft's own Copilot Studio guidance makes the point plainly. It describes lifecycle management as running from the first idea right through to the agent being retired, and notes that agents change more often than traditional apps because instructions, knowledge, tools, skills and the underlying model can all alter behaviour. Its advice is to treat each of those changes as a release: make it in development, prove it with evaluations, then promote the same tested version to production.

That reframe matters. A prompt tweak is not "just a wording change". The community has been showing this for a while. LangWatch ran a small test in November 2026 in which swapping one rule in a support agent's prompt for a friendlier line caused the agent to fail four of six test attempts by promising follow-ups that never happened. The code didn't change. The behaviour did.

## What the lifecycle looks like in practice

Think of five stages: design, test, release, monitor, retire. The Microsoft tooling now covers most of them, if you choose to use it.

**Design and release.** In Copilot Studio, the baseline is three environments (development, test, production) with changes flowing one way, agents packaged in solutions, environment variables and connection references for anything that differs by stage, and automated deployment through pipelines in Power Platform, Azure DevOps or GitHub Actions. Pro-code teams can also work on agent definitions as files with the Visual Studio Code extension or the Copilot Studio CLI **[Verify: CLI still in preview at publication]**. Microsoft's Copilot Studio team blog has a good plain-English walkthrough of this foundation, including the warning that a managed solution is not truly sealed if people can still edit in test or production.

**Test.** Agent Evaluation in Copilot Studio lets you build regression test sets and rerun them after each change. Two operational details are easy to miss: evaluation results are kept in Copilot Studio for a limited period, so export them with the release record **[Verify: 89-day retention]**, and evaluations themselves consume Copilot Credits. Quality evidence has a cost, so plan for it.

**Monitor.** For pro-code agents, Microsoft Foundry groups observability into evaluation, monitoring and tracing. Tracing is built on OpenTelemetry and integrated with Application Insights, and Foundry supports continuous evaluation of responses as they complete as well as scheduled evaluation against recent traces or a fixed test set **[Verify: tracing GA for prompt, hosted and external agents; workflow agents still preview]**. One caution from the same documentation: traces can capture user inputs and outputs, so content recording should be switched off in production.

**Model changes.** This is the one that catches people out. When Copilot Studio moves an agent to a new default model, the guidance says you can hold the agent on its current model for a short window and use that time to run evaluations against the new one **[Verify: 30-day window]**. If you have no regression set, that window is wasted.

**Retire.** This is where most organisations have nothing. Microsoft Agent 365, generally available for commercial customers since 1 May 2026, provides a registry of agents with owner, permissions and activity, and its overview dashboard surfaces actions such as assigning owners to unclaimed agents. Microsoft Mechanics has also demonstrated automated rules that hand ownerless agents to a departing employee's manager, and the ability to block agents you no longer want in production **[Verify: feature availability and licensing in your tenant]**.

## Borrow from operations, not just development

AgentOps is not only a DevOps problem. A 2025 academic survey frames it around four stages—monitoring, anomaly detection, root cause analysis and resolution—which will feel familiar to anyone who has run a service desk. An agent in production needs what any service needs: an owner, a support route, an incident process and a definition of "working".

At team level in the AI Productivity Framework, that might be a named owner and a monthly check. At organisation level, it means service management: agents in the catalogue, tickets routed to owners, and service levels for the agents that matter.

## Common traps

- **Launching without an owner.** If nobody is named, nobody fixes it.
- **Testing once.** A single pass before release says nothing about next quarter's model.
- **Editing in production.** It feels quicker until the next deployment silently overwrites the fix.
- **Measuring usage, not health.** Sessions going up can hide answers getting worse.
- **No exit plan.** Agents outlive their purpose. Decide in advance what triggers retirement.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 Ad hoc | Agents are built and forgotten. |
| 2 Emerging | Owners fix issues when someone reports them. |
| 3 Defined | A defined lifecycle (design, test, release, monitor, retire) is backed by a support model. |
| 4 Managed | Pipelines are automated, with production monitoring, ongoing evaluation and versioning. |
| 5 Frontier | The agent fleet is run as a product portfolio, with SLOs and self-healing. |

## Moving up a level

- **1 → 2:** Run an inventory (the Agent 365 registry or your Power Platform admin data) and put a named owner against every agent that real people use. Anything without an owner after 30 days gets reviewed for retirement.
- **2 → 3:** Write a one-page lifecycle standard: three environments, solutions, a minimum regression test set, a support route and retirement criteria. Apply it to new agents first.
- **3 → 4:** Wire evaluations into your pipeline as a gate, keep evaluation evidence with each release, and switch on production monitoring for your most-used agents.

## One measure to start with

**Percentage of production agents with a named owner and a passing regression test in the last 30 days.** Take the agent list from the Agent 365 registry or Power Platform admin center, check ownership against your records, and pull the last evaluation date from Copilot Studio or Foundry. It tells you more about operational health than any usage chart.

Name the owner. Write the test set. Treat every change as a release. Decide how agents end.

An agent is not finished when it is published—it is a service that has to be released, watched, improved and, one day, retired.

## Further reading

- [Establish an application lifecycle management strategy (Copilot Studio)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm) — Microsoft's current ALM guidance, including model changes and quality gates.
- [ALM for Copilot Studio Agents: The Foundation](https://microsoft.github.io/mcscatblog/posts/alm-copilot-studio-agents-foundation/) — practical baseline from Microsoft's Copilot Studio team blog, with a pre-promotion checklist.
- [Observability in generative AI (Microsoft Foundry)](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability) — evaluation, monitoring and tracing across the lifecycle.
- [Microsoft Agent 365, now generally available](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/) — what the control plane covers and what is still preview.
- [New Agent 365 controls for Microsoft admins](https://techcommunity.microsoft.com/blog/microsoftmechanicsblog/new-agent-365-controls-for-microsoft-admins/4552315) — Microsoft Mechanics demo of registry, ownership handoff and blocking.
- [A Survey on AgentOps (arXiv)](https://arxiv.org/abs/2508.02121) — academic framing of agent operations: monitoring, anomaly detection, root cause, resolution.
- [What is LLMOps? (LangWatch)](https://langwatch.ai/blog/what-is-llmops) — community example of one prompt change breaking an agent, and testing that caught it.
