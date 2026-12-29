---
title: "Infrastructure · Human value: people as part of the guardrail"
date: "18 October 2027"
published: "2027-10-18"
section: "thoughts"
order: 42
excerpt: "The strongest AI guardrail is a person who understands the risk and feels safe to speak up."
tags: ["Infrastructure","Human value","Prompt injection","Security culture"]
---

The easiest way to think about AI security is as a technical problem: configure the right policies and the risk goes away. The harder question is what happens when a perfectly configured Copilot is asked to summarise an email that was written to manipulate it.

That is where people come in. Human value in the Infrastructure layer is about people as part of the guardrail: awareness of AI-specific risks such as prompt injection and oversharing, responsible AI training, clear escalation routes, psychological safety to report issues, and upskilling for IT and security teams.

Most incidents start with human behaviour. People follow guardrails they understand. Both halves of that matter. The first is a reason to invest in people; the second tells you how.

## A risk that technology can't fully remove

Prompt injection is the clearest example. It sits at the top of the OWASP Top 10 for LLM Applications 2025 as LLM01. Microsoft's Security Response Center describes indirect prompt injection as one of the most widely used techniques in AI vulnerabilities reported to it. The attacker hides instructions in content the AI will read—an email, a shared document, a web page, a tool's output—sometimes as white text on a white background.

The NCSC's Dave Chismon put it bluntly in a December 2025 blog: unlike SQL injection, prompt injection may never be fully mitigated, because current models don't separate instructions from data. He suggests treating an LLM as an "inherently confusable deputy" and reducing likelihood and impact rather than hoping for a fix.

Microsoft's own defences follow the same logic: prevention techniques like Spotlighting, detection with Prompt Shields, and impact limits through data governance and user consent. That last one is a human control. When Copilot in Outlook drafts an email, a person still chooses to send it.

So technology narrows the risk. People close the gap.

## What awareness looks like in practice

Generic "be careful with AI" messages don't change behaviour. Specific, role-relevant examples do. A good awareness baseline covers:

- **Oversharing.** Copilot works within each user's permissions, so a badly shared folder is now easier to find. People who own sites and teams need to know that.
- **Untrusted content.** Asking an AI to summarise an external email or web page is asking it to read something you didn't write. Treat surprising outputs or suggested actions with suspicion.
- **Approvals.** If an agent asks for confirmation, that is the guardrail. Read it.
- **Sensitive prompts.** Know what not to paste in—and why a DLP block might appear.
- **Excessive agency.** For makers, OWASP's LLM06 is the one to learn. It traces the root cause to excessive functionality, permissions or autonomy—and recommends human approval for high-impact actions.

The NCSC's Guidelines for secure AI system development recommend giving users guidance on AI-specific security risks as part of standard information security training, and training developers in secure and responsible AI practices. That is a reasonable floor.

## Upskill the people who run the platform

IT and security teams need more than awareness. Admins should understand agent identities and sponsors, DLP for the Copilot location, environment routing and what the audit logs contain. Purview's Copilot audit records, for example, include fields that flag whether a cross-prompt injection was detected in a resource Copilot accessed and whether a jailbreak attempt was detected in a prompt. That is only useful if someone knows to look. **[Verify: XPIADetected and JailbreakDetected audit fields still present and populated]**

## Make it safe to report

The most valuable signal you'll get is a person saying "this looked odd". That only happens when people believe reporting is welcome and won't backfire.

The NCSC's cyber security culture principles describe security culture as the shared understanding of what is normal and valued, and emphasise conditions where people feel safe to engage with security. Applied to AI, that means:

- one obvious route to report an AI concern, from inside Teams or Copilot where possible;
- a fast, human response that thanks the reporter;
- treating incidents and near misses as learning, not blame;
- sharing what changed as a result, so people see the point.

At team level, a champion who knows where to send things is often enough. At department level, security champions embedded in the business make the difference between a report and a shrug.

## Common traps

- **Annual training only.** AI features change faster than the training cycle.
- **Fear-led messaging.** It drives AI use underground rather than making it safer.
- **Assuming the vendor has it covered.** Microsoft is explicit that defences are layered and some injections may still get through.
- **Forgetting admins.** The people configuring agents often get the least AI-specific training.

## Where are you today?

Find the row that sounds most like your organisation.

| Level | What it looks like |
|---|---|
| 1 · Ad hoc | There is no AI-specific awareness. |
| 2 · Emerging | General security training includes generic AI guidance. |
| 3 · Defined | Responsible AI and security training is role-based, and there is an easy way to report concerns. |
| 4 · Managed | Security champions work in the business, incidents are treated as learning, and admins are trained on agent security. |
| 5 · Frontier | There is a safety culture: everyone sees themselves as a steward of safe AI, and people who report issues early are celebrated. |

## Moving up a level

- **Ad hoc to Emerging:** add a short AI module to existing security training covering oversharing, prompt injection and what not to paste into prompts.
- **Emerging to Defined:** split training by role—users, makers, admins—and publish one easy route to report an AI concern, with a named team behind it.
- **Defined to Managed:** recruit security champions in each business area, run blameless reviews of AI incidents, and train admins on agent identities, DLP and audit.

## One measure to start with

**AI concerns reported per month, and median time to first human response.** Tag AI-related reports in your service desk or security inbox and track both numbers. A rising report count with a falling response time usually means the culture is working—people are noticing, and they trust you to act.

Teach the risks people actually face. Train by role. Make reporting easy. Respond quickly. Thank the reporter.

The strongest AI guardrail is a person who understands the risk and feels safe to speak up.

## Further reading

- [How Microsoft defends against indirect prompt injection attacks (MSRC)](https://www.microsoft.com/en-us/msrc/blog/2025/07/how-microsoft-defends-against-indirect-prompt-injection-attacks) — prevention, detection and impact limits, including human-in-the-loop.
- [OWASP Top 10 for LLM Applications 2025 (OWASP GenAI Security Project)](https://genai.owasp.org/llm-top-10/) — prompt injection, sensitive information disclosure and excessive agency.
- [Prompt injection is not SQL injection (NCSC blog)](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection) — why this risk needs managing, not fixing.
- [Cyber security culture principles (NCSC)](https://www.ncsc.gov.uk/collection/cyber-security-culture-principles) — building a culture where people feel safe to engage.
- [Guidelines for secure AI system development (NCSC)](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) — includes raising staff awareness of AI threats.
- [Audit logs for Copilot and AI applications (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/audit-copilot) — what admins can see, including injection and jailbreak flags.
