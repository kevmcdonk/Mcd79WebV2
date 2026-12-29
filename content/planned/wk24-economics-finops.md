---
title: "The economics of agents: Copilot Credits and AI FinOps"
standfirst: "Agents turn AI from a licence you buy once into a meter that keeps running, so cost has to be designed, watched and tied to outcomes—not discovered on the invoice."
week: 24
publish_date: 2027-06-14
layer: Recommended (applies to every layer)
lens: Economics & FinOps
tags: [FinOps, Copilot Credits, Copilot Studio, Measurement]
---

The easiest way to budget for Copilot used to be simple arithmetic: licences multiplied by people. The harder question now is what an agent costs when it runs at 3am on an event trigger, calls five tools and reasons over a long document—and whether that was worth it.

That shift is why I've added Economics & FinOps as a recommended fifth lens on the four-layer model. The Measurement lens tells you whether AI is being used and whether it is working. It doesn't tell you what each outcome costs, or whether the cost is growing faster than the value. Economics applies to every layer: licences in Experience, consumption in Intelligence, retrieval and grounding in Knowledge & Data, and the platform and control costs in Infrastructure.

Agentic AI moves spend from fixed licences to consumption. Without unit economics, costs grow faster than value.

## Know what is metered

In the Microsoft stack, the unit for agent consumption is the Copilot Credit. Microsoft's Copilot Credits guide describes it as a common currency pooled at tenant level, used across Copilot Studio agents and a growing list of other experiences. There are several ways to buy it **[Verify: all prices and tiers at publication; USD list prices]**:

- **Pay-as-you-go** through an Azure subscription, billed monthly in arrears at USD 0.01 per credit.
- **Capacity packs** of 25,000 credits at USD 200 per pack per month, with capacity counted monthly rather than rolling over **[Verify: no rollover]**.
- **Pre-purchase plans**, a one-year prepaid commitment with tiered discounts that Microsoft's pricing page describes as up to 20%.

What consumes credits depends on how the agent is built. For agents on Copilot Studio's standard harness, Microsoft Learn publishes per-feature rates: a classic (authored) answer is 1 credit, a generative answer 2, an agent action 5, tenant graph grounding 10, and agent flow actions 13 per 100 actions **[Verify: rates]**. When a reasoning model orchestrates the agent, a premium token rate is added on top—Microsoft's own worked example reaches 141 credits for a single follow-up message. Agents on the newer Microsoft Copilot harness are billed differently, consuming credits from the moment you start building, including previews, tests and evaluations.

## Understand what the licence covers—and what it doesn't

Microsoft 365 Copilot (listed at USD 30 per user per month **[Verify: price and billing terms]**) includes employee-facing use of standard-harness Copilot Studio agents at no extra charge, when the agent runs under that licensed user's identity and within fair-use limits. Three exceptions matter for budgeting:

- **Autonomous runs are billed.** When an event trigger or flow starts the agent, the work consumes credits at the standard rate, even if everyone in the organisation is licensed.
- **The inclusion doesn't apply to the Microsoft Copilot harness.**
- **Unlicensed users are billed** to the agent's environment.

Then there is the control plane. Agent 365 is available standalone at USD 15 per user per month or within Microsoft 365 E7 **[Verify: price and what counts as a licensed user]**. And for pro-code agents in Microsoft Foundry, model tokens, tracing storage in Application Insights and evaluations are all separate consumption lines. A full cost picture crosses at least three bills.

## Borrow the FinOps discipline

None of this needs a new discipline. The FinOps Foundation's AI FinOps overview makes that point directly: most existing practice carries over, and what changes is tokens, volatile pricing and new stakeholders. It reports that 98% of respondents to the State of FinOps 2026 manage AI spend, up from 31% two years earlier.

Three ideas from that guidance are worth adopting as they are:

- **"Measure the use case, not the token."** Track cost per successful outcome, and report it as a range because AI costs vary run to run.
- **Quality is part of cost.** The right model is the cheapest one that meets the quality bar for the task—so model choice is a finance decision as much as a technical one.
- **Show before you charge.** Start with showback so teams see their own AI costs; visibility alone often changes behaviour.

## Use the controls you already have

Microsoft has put real FinOps controls in the admin centres. In Power Platform admin center you can allocate credits to environments, view consumption by environment and agent, and set monthly limits per agent. Agent 365 cost management, demonstrated by Microsoft Mechanics, adds spending policies with monthly limits, per-user caps and threshold alerts for usage-based services such as Copilot Cowork **[Verify: which services are covered]**.

Know how enforcement behaves. On prepaid capacity, Microsoft documents enforcement at 125% of capacity, at which point the environment's agents stop responding—mid-conversation. Linking a pay-as-you-go plan avoids the block but removes the ceiling, so set limits alongside it. That is a design choice between continuity and cost control, and it should be made deliberately for each agent.

## Common traps

- **Assuming "included" means free.** Autonomous triggers and unlicensed users are not covered.
- **Reasoning models by default.** Many tasks don't need them, and token-based charges add up fast.
- **Ignoring test and evaluation costs**, which on some harnesses consume credits.
- **Reporting spend without outcomes.** A falling bill can mean an agent nobody uses.
- **Chargeback too early.** It encourages people to hide experiments rather than improve them.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 Ad hoc | Costs beyond licences are unknown. |
| 2 Emerging | Licence and consumption spend is tracked centrally. |
| 3 Defined | Each agent and scenario has a known cost, with budgets and alerts for consumption. |
| 4 Managed | Unit economics (cost per outcome) drive build-or-buy and licensing decisions, with showback or chargeback. |
| 5 Frontier | Model choice, licensing and consumption are optimised continuously against value. |

## Moving up a level

- **1 → 2:** Bring licence data, Copilot Credit consumption from Power Platform admin center and Azure AI costs into one monthly view with a named owner. At team level in the AI Productivity Framework, a shared spreadsheet is fine.
- **2 → 3:** Estimate every new agent with Microsoft's agent usage estimator before build, then set an environment allocation, a monthly agent limit and an alert at 80% of budget.
- **3 → 4:** Pick one outcome per high-volume agent (a resolved request, a processed claim), calculate cost per successful outcome monthly, and use it in the next build, buy or licence decision.

## One measure to start with

**Cost per successful outcome for your top three agents by consumption.** Take credits consumed from each agent's Monitor page or Power Platform admin center, convert at your effective rate, add any Foundry costs, and divide by outcomes that met your quality bar (from evaluations or a sampled review). Report it as a range, not a single number.

Find the meter. Name an owner. Set a limit. Tie every cost to an outcome.

Agents turn AI from a licence you buy once into a meter that keeps running, so cost has to be designed, watched and tied to outcomes—not discovered on the invoice.

## Further reading

- [Billing rates and management (Copilot Studio)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management) — current per-feature rates, the Microsoft 365 Copilot inclusion and enforcement rules.
- [Overview of usage-based billing (Copilot Studio)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/billing-credit-overview) — how billing differs across harnesses.
- [Copilot Credits licensing guidance](https://www.microsoft.com/licensing/guidance/CopilotCreditsGuide) — purchase options, pre-purchase tiers and admin controls.
- [Microsoft Copilot Studio plans and pricing](https://www.microsoft.com/en/copilot/pricing/copilot-studio) — list prices and pack sizes.
- [New Agent 365 controls for Microsoft admins](https://techcommunity.microsoft.com/blog/microsoftmechanicsblog/new-agent-365-controls-for-microsoft-admins/4552315) — demo of spending policies, limits and alerts.
- [AI FinOps Overview (FinOps Foundation)](https://www.finops.org/wg/finops-for-ai-overview/) — the community playbook: crawl-walk-run, KPIs and cost per outcome.
- [FinOps for AI technology category (FinOps Foundation)](https://www.finops.org/framework/technology-categories/ai/) — why AI often merits its own FinOps scope.
