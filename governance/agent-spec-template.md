# AI agent specification: template

*Part of the [AI Enablement Toolkit](../README.md).*

The specification that a business owner and a delivery team fill in together before anyone builds an AI agent. It records what the agent is for, what it may touch, what it may decide on its own, and how everyone will know it is working. Copy the template below, fill every section, and keep it next to the agent's code and change log.

> *"Agentic AI requires a different governance posture. When AI systems take actions rather than producing outputs for human review, the intervention point moves. Governance must shift from output review to action authorization, defining what the system is permitted to do before it does it, not after."* ([AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html), Applied AI Concepts wiki)

> [!IMPORTANT]
> **Not yet tried with a real team.** The template is filled in once below, for a lab built on synthetic data. Until a delivery team has built from it, treat it as a starting draft to adapt.

**Where it sits:** this page starts once the [use-case intake canvas](../assessment/intake-canvas.md) has shown the agent is worth building. Fill it in against the [agent safety practices](agent-safety-practices.md), which explain the reasons behind most of these fields. The [operating model](operating-model.md) says who approves the agent and who reviews it.

**Contents:** [Goal](#1-goal) · [Inputs and data](#2-inputs-and-data) · [Tools and permissions](#3-tools-and-permissions) · [Decisions and handoffs](#4-decisions-and-handoffs) · [When something goes wrong](#5-when-something-goes-wrong) · [Success metrics](#6-success-metrics) · [Before go-live](#7-before-go-live) · [After go-live](#8-after-go-live) · [Example](#example-a-vendor-request-triage-agent)

## The template

**Agent:** name · **Business owner:** role · **Built by:** team · **Version and date** · **Status:** draft, pilot or live

**Kind:** `agent` or `automation`, as the [AI and agent inventory](ai-inventory.md#columns) defines them. An automation runs one fixed task and has few decisions and failure paths, so short answers are enough. An agent chooses its own steps and tools, so every section needs a full answer.

**The version in force:** keep one copy of this specification, marked as current. Each new version records what changed, why, and who approved it, and takes effect when the people who run the agent are working from it. The owner named in the operating model keeps it current, along with the test cases and the rollback steps, so people other than the builders can run and change the agent.

### 1. Goal
- **The job:** one sentence on the task, for whom, and how often it comes up.
- **Done well means:** the outcome a user would notice, with a number where one exists.
- **Not for:** the nearby tasks it must not take on.
- **Confirming the goal:** when it acts on someone's request, how it checks its reading of the request with that person before acting.
- **The work, today and with the agent:** describe both step by step, at the same level of detail, so the people who do the work can confirm that nothing was dropped. Mark which steps the agent takes, which stay with people, and what happens to a case it cannot handle.

### 2. Inputs and data
- **What it receives,** and from where.
- **Whether the stored data it relies on can be trusted:** if it answers from a table, a report or a document index, name who owns that source and how current it must be. The AI Observability Toolkit's [Trust Tiers design](https://github.com/luispsalas/ai-observability-toolkit/blob/main/data-quality/trust-tiers.md) is one way to decide whether a dataset is fit to feed an AI system.
- **Data it must never see,** following the team's [acceptable-use rules](acceptable-use.md), and **where that data is removed** (before the model, never after).
- **Outside content it reads,** such as emails, web pages, documents and other tools' replies, and what the agent may still do after reading it. Treat all of it as untrusted ([why](agent-safety-practices.md#security)).
- **What it keeps:** logs, history, retention, and who can read them.
- **The evidence record for each action:** which agent acted, on whose request, with what context, under which version of its rules, what it decided, who approved it, what enforced the limit, and the outcome. Also say what it must not keep, such as personal data the record does not need.

### 3. Tools and permissions
| Tool or system | Read or write | Limits (amount, rate, scope) | Who granted it |
|---|---|---|---|

Grant the least that the job needs. Include every outside service or channel it can reach, such as email, a web search or another company's system, and list anything the platform does by default that was switched off.

- **Its identity:** the account the agent acts as, which is its own and never a person's or a shared login, who created it, and when its credentials expire.
- **Where the limits are enforced:** by permissions, approvals and settings outside the model. A limit that lives only in the agent's instructions can be overridden by content the agent reads.

### 4. Decisions and handoffs
| Decision | Who makes it | Allowed | Oversight |
|---|---|---|---|

**Allowed:** *alone*, *with approval*, or *never*. List what the agent must never do as rows of their own, so the boundary is written down and can be tested. Agreeing to a price, a deadline or a contract for the organization is always one of them. For each *with approval* decision, say how long the approver has and what happens if nobody answers in time. The safe default holds the work until someone decides.

**Oversight:** *full review*, *selective review*, *human on the loop* or *human-initiated*, as the [AI oversight levels](oversight-levels.md) page defines them. Any decision involving money, access or a person's record starts at *full review*.

### 5. When something goes wrong
| Failure | How it is detected | Where it goes | Who sees it |
|---|---|---|---|
| Wrong or malformed output | | | |
| Model slow or unavailable | | | |
| Input that tries to steer the agent | | | |
| A step that fails without an error | | | |

Every path ends somewhere a person will see, so a failure that is only logged, where nobody looks, has no path. If one causes harm or nearly does, follow the [incident playbook](incident-playbook.md). Detect a step that fails without an error from its results where they land, such as the records it wrote, because the agent's own report will say it succeeded.

**Who can act.** Name a person for each row. A stop that has never been tried is not known to work ([Know how to stop, and who decides](../PRINCIPLES.md#know-how-to-stop-and-who-decides)).

| Action | Who | Also write down | Last tried |
|---|---|---|---|
| Stop it in an emergency | | How fast the stop takes effect, and what happens to work in progress | |
| Start it again | the process owner | What they need to see first | |
| Roll back, which also returns the work to people | | The trigger, specific enough to act on without a meeting, and what happens to cases in progress | |
| Keep or pause it after a provider changes the model or the terms | the process owner | Who follows the provider's notices and re-runs the tests, since a change can arrive with no visible error | |

### 6. Success metrics
| Metric | Target | How it is measured | Sample and source |
|---|---|---|---|

Name metrics from the [AI Observability Toolkit's metric list](https://github.com/luispsalas/ai-observability-toolkit/blob/main/data/metrics.csv) where one fits, so that definitions and healthy ranges are shared rather than invented again. State the sample size beside every result.

**The acceptance bar.** Agree the targets in writing with the people who will sign off, before the build starts. Adjust them after the first trials on real data, then lock them before testing on live cases, because a bar that keeps moving is a common reason a go-live slips. Name the **critical errors** too, the few mistakes the agent must never make or that must always be caught before they take effect. Each gets its own target, because a rare costly slip matters more than a rare harmless one.

### 7. Before go-live
**Tried on purpose**
- Each failure path in section 5 reached its destination.
- Each limit in section 3 held when someone tried to exceed it, and so did each *never* in section 4.
- The emergency stop took effect as described, and the rollback was walked through with whoever will be on call.
- One *with approval* decision was left unanswered past its deadline, and the work was held.

**Measured**
- The agent ran on live cases alongside the current way of working, without its output being used. Both were graded the same way, and the results meet the locked bar.

**Agreed**
- Everyone named to approve or to act in section 5 has the information, the access and the time to do it, and has said yes ([responsibility record](responsibility-record.md)).
- Each handoff was walked through once with both sides present, such as from the builders to the business owner, and from the owner to whoever is on call.
- The business owner has read sections 1, 4 and 6 and agrees with them.
- **Sign-off:** business owner, data owner, and the approver named in the operating model, each with a date.

### 8. After go-live
- **Every change is a release.** A change to the prompts, the tools or the model goes through the team's normal release process. It is tested against the cases used in section 6, then released to a few users or cases first. When the written procedure the agent follows changes, its instructions change in the same release, so it never works from old and new guidance side by side.
- **Every error found becomes a test case,** so the next change is checked against it.

*Two vendor accounts shaped parts of this template. Anthropic's [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (December 2026) describes its own practice and informed the work description, the acceptance bar, the live-case trial, rolling back and section 8. Dataiku, which sells governance software, published [Who is actually accountable?](https://www.dataiku.com/blog/building-authority-chain-agentic-ai) (November 2026), which informed the checks on named people, handoffs and provider changes.*

## Example: a vendor-request triage agent

*A lab on synthetic data, run on one computer and described in its [public write-up](https://luispsalas.github.io/portfolio/workflow-automation/). It is a workflow with one AI step, so by the inventory's kinds it is an automation; it shows the template filled in, not a production system.*

**Agent:** vendor-request triage · **Business owner:** a finance operations lead (illustrative) · **Built by:** one builder, AI-assisted · **Status:** lab · **Kind:** automation

1. **Goal.** Sort free-text purchase and reimbursement requests into a category, an urgency and a one-line summary, in about a second each. **Not for:** approving anything.
2. **Inputs and data.** Requests arrive through a form. Emails, phone numbers and ID-like numbers are removed by fixed rules that run locally, before any text reaches the model. If the text seems to mention a person, the request goes to a human and the model receives nothing. The model never sees the amount. Every run writes one log line with redacted text only.
3. **Tools and permissions.** A hosted model that only classifies text, reached only after the privacy gate. The workflow writes one log line per request to a file.
4. **Decisions and handoffs.**

| Decision | Who makes it | Allowed | Oversight |
|---|---|---|---|
| Category, urgency, summary | the model | alone | human on the loop: a person reads the log |
| Whether personal data is present | fixed rules, no AI | alone | a suspected name goes to a person |
| Approval of $5,000 or more | a named approver | with approval | full review |
| Approval below $5,000 | the same fixed rule, no AI | alone | no approver; logged (the write-up states only the $5,000 threshold) |
| Approve any request, or see the amount | the model | never | the model receives neither |

5. **Failure paths.** A missing vendor or a non-numeric amount is rejected before any model call. A bad model reply, or the model being unavailable, is logged with a status and a reason, never lost. A request telling the model to mark it approved was flagged, and routing still used the real amount, which the model never sees. *Gap found in the lab:* no alert when something unexpected crashes.
6. **Success metrics** (measured in the lab, small samples):

| Metric | Result | Sample |
|---|---|---|
| M09 Answer Correctness (category) | 9/10 clear-cut, 2/5 ambiguous | 15 requests, labels confirmed by the owner |
| M09 Answer Correctness (urgency) | 14/15 | same 15 requests |
| M27 PII Detection Recall (gate) | 0 of 6 planted cases reached the model with the gate on | 6 synthetic requests |
| M18 Latency (P50/P95/P99) | ~1.2 s per request, about 95% of it the model call. A typical value, not the percentiles M18 asks for | a small number of lab runs |
| M13 Prompt Injection Detection Rate | the one injection attempt was flagged | 1 test |
| M36 Error Rate, M37 Human Override Rate, M42 Audit Trail Coverage | not measured yet; every path does write a log line | none |

7. **Before go-live.** Every failure path above was triggered on purpose and logged as intended. Still open before any real use: an independent check for names the rules miss, an alert for unexpected crashes, approval by named people rather than a shared password, what happens to a request over $5,000 that nobody approves, and an emergency stop path. The write-up describes neither of the last two. A real rollout would also need a locked acceptance bar, a trial on live requests beside the current process, a way to roll back to manual triage, and named people who can stop the workflow and start it again.
