---
title: "Intelligence · Human value: keeping people in the loop"
date: "26 April 2027"
published: "2027-04-26"
section: "thoughts"
order: 17
excerpt: "A human in the loop only counts if that person has the context, time and authority to change the outcome—so design the checkpoint, not just the box on the diagram."
tags: ["Intelligence","Human-in-the-loop","Agent boss","Responsible AI"]
---

"Human in the loop" is easy to write on an architecture diagram. The harder question is whether the human can actually do anything useful when the loop reaches them.

An approval request with no context gets approved. A reviewer with fifty requests an hour stops reading. A checkpoint at the end can't undo a decision made at the start. Each looks like oversight. None of it is.

The human value lens for the Intelligence layer is about deciding where human judgement sits: human-in-the-loop checkpoints, escalation, explainability, the "agent boss" role that manages digital workers, and subject experts as skill authors. Agents take actions, but people stay accountable. Getting that boundary right protects quality, trust and meaningful work.

## Agents act; people stay accountable

Microsoft's 2025 Work Trend Index introduced the idea of the agent boss: a person who builds, delegates to and manages agents. It describes a journey in three phases—AI as an assistant, then agents as digital colleagues taking on tasks at human direction, then agents running whole processes with people setting direction and checking in. It also proposes a new metric, the human-agent ratio, to balance human oversight with agent efficiency.

The report is candid that the readiness gap is real. In its survey of 31,000 workers across 31 countries, 67% of leaders said they were familiar with agents, compared with 40% of employees. And it draws on economist Daniel Susskind's argument that human work persists for reasons of efficiency, preference and moral judgement—society expects people to be responsible for consequences.

That last point is the heart of this lens. Delegating a task to an agent doesn't delegate the accountability.

## Place checkpoints by consequence, not by habit

Microsoft's Cloud Adoption Framework treats agent risk as a function of two things: how autonomous the agent is and how much damage an incorrect action would do. That gives a useful design rule. Put human checkpoints where a wrong action is costly or hard to reverse, and let the rest run.

Copilot Studio's guidance on workflows makes the same point in practical terms. It distinguishes two patterns:

- **Human-in-the-loop by design.** The maker places a human step at a known point, and every run pauses there.
- **Human-in-the-loop by judgement.** An inline agent asks for help when it can't confidently continue.

It suggests adding a gate when a decision is irreversible and costly, when sign-off is required, when judgement is needed to resolve ambiguity, or when the four-eyes principle applies. And it warns that without enough context, evidence and decision criteria, the gate may not give meaningful oversight.

The building blocks are already there. The request for information action pauses an agent flow, collects structured input from a named person through Outlook and feeds it into later steps. Approvals run through the Teams approval hub. Multistage approvals can combine AI stages—where a model proposes approve or reject with a rationale—with human stages that review that recommendation **[Verify: multistage and AI approvals were in preview at the time of writing]**. Microsoft Agent Framework supports human-in-the-loop approvals and pause-and-resume in its orchestration patterns for pro-code teams.

## Make the oversight meaningful

Microsoft's Responsible AI Standard (v2, June 2022) is a useful yardstick here, even though it was written for Microsoft's own teams. Its human oversight goal asks that the people overseeing a system understand its intended uses, how to interpret its behaviour, when and how to override or interrupt it, and how to stay alert to over-reliance on its outputs. It also asks that oversight be evaluated under realistic conditions, not assumed.

The UK Information Commissioner's Office says something similar from a regulatory angle. Its AI audit toolkit expects human reviewers to have the knowledge, experience, authority and independence to challenge decisions, a manageable caseload, and a log of when and why they override the system. It names automation bias as a cause of human review that isn't meaningful **[Verify: the ICO notes this toolkit is under review following the Data (Use and Access) Act—check for updated guidance before publishing]**.

Put simply: if reviewers never disagree with the agent, you don't have oversight. You have a delay.

## Experts as skill authors

There is a more positive side to this lens. The people who understand the work best are usually the right people to teach it to agents. Skills make that practical. In Microsoft Copilot, a user can describe a repeatable workflow in a conversation, refine it in a skill builder and save it as a reusable skill; Microsoft's guidance is to keep each skill focused on one clear job so it stays predictable.

That changes the role of subject experts. They stop being a source of tickets for an IT team and become authors of organisational capability. At team level, that might be one person turning the monthly reporting routine into a skill. At organisation level, it means recognising skill authorship and agent stewardship as real contributions.

## Common traps

- **Rubber-stamping.** A checkpoint with no context and a queue of hundreds is theatre.
- **Gates everywhere.** Too many approvals create fatigue and train people to click through.
- **Late review.** A human check at the end can't repair a significant automated decision earlier in the chain.
- **No feedback loop.** If reviewers' corrections never reach the agent's owner, the same mistakes come back.

## Where are you today?

Use this rubric to place your organisation honestly.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | Agents are built without approval or escalation points. |
| 2 · Emerging | People review outputs informally. |
| 3 · Defined | Human-in-the-loop patterns are defined for each risk tier, and experts help design skills. |
| 4 · Managed | Roles are redesigned around managing agents, accountability is clear, and human feedback improves the agents. |
| 5 · Frontier | Human-agent teams are the normal operating model, and people are recognised for building and looking after agents. |

## Moving up a level

- **Ad hoc to Emerging:** for every agent that takes actions, name the person accountable for its outcomes and the point at which a human sees its work.
- **Emerging to Defined:** write one human-in-the-loop pattern per risk tier—what triggers a gate, who reviews, what context they receive and how quickly they must respond—and pair each high-risk agent with a subject expert who helps write its skills.
- **Defined to Managed:** log every override and escalation, route them to the agent's owner each month, and update job descriptions where people now spend real time directing agents.

## One measure to start with

**Override rate at human checkpoints:** the share of agent recommendations that reviewers change or reject. Pull it from approval and request-for-information outcomes in your flow history, or from a simple review log. A rate near zero is not proof of a perfect agent; it is a prompt to check whether reviewers have the time, context and authority to disagree.

Decide where judgement matters. Put the checkpoint there. Give the reviewer what they need to decide. Log what they change. Feed it back.

A human in the loop only counts if that person has the context, time and authority to change the outcome—so design the checkpoint, not just the box on the diagram.

## Further reading

- [Work Trend Index 2025: The year the Frontier Firm is born](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born) — Microsoft WorkLab on human-agent teams, the agent boss and the human-agent ratio.
- [Add human-in-the-loop gates to workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-human-in-the-loop) — Copilot Studio guidance on when and how to pause for a person.
- [Request information from human review in agent flows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-request-for-information) — how the request for information action works.
- [Multistage and AI approvals in agent flows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-advanced-approvals) — combining AI and human approval stages.
- [Microsoft Responsible AI Standard v2: General Requirements](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Microsoft-Responsible-AI-Standard-General-Requirements.pdf) — see Goal A5 on human oversight and control.
- [ICO AI audit toolkit: human review](https://ico.org.uk/for-organisations/advice-and-services/audits/data-protection-audit-framework/toolkits/artificial-intelligence/human-review/) — the UK regulator's expectations for meaningful human review.
- [Create and edit skills with Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot) — how subject experts can turn a repeatable task into a skill.
