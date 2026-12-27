# Ready to start? A readiness check

*Part of the [AI Enablement Toolkit](../README.md).*

An idea can be worth doing and still have to wait. This page is a short check for one accepted idea, just before a pilot or a wider rollout. It asks which decisions someone has already made, what is in place, and how you know. The result is a start date, a smaller start, or a short list of what to fix first.

> [!IMPORTANT]
> **Not yet tried with a real team.** The check and the example are a starting draft to adapt.

**Contents:** [What it does not do](#what-it-does-not-do) · [Five decisions someone has to have made](#1-five-decisions-someone-has-to-have-made) · [Five things that have to be in place](#2-five-things-that-have-to-be-in-place) · [Ask the frontline managers](#3-ask-the-frontline-managers) · [Write down how you know](#4-write-down-how-you-know) · [Decide](#5-decide) · [Example](#example-ticket-triage-before-going-from-two-agents-to-twelve)

## What it does not do

- **It gives no score or maturity level.** A level is easy to argue about and hard to act on. Every line here is a decision that was made or a thing that exists, and each gap has an owner.
- **It does not judge the idea.** The [intake canvas](intake-canvas.md) does that first.
- **It does not review systems again.** It reads the verdict from the [systems review](systems-review.md).
- **It does not last.** Each finding has a date. People leave, tools change, and an old *yes* is a guess.

## 1. Five decisions someone has to have made

Readiness is mostly decisions. For each one, ask **who decided, and when**. "We talked about it" counts as not decided.

| Decision | A real answer sounds like | Who decides |
|---|---|---|
| **How the work changes.** Which steps go, which stay, which are new? | "Agents stop sorting and start checking the sorting" | process owner |
| **What each person must be able to do first,** and how they will show it | "Each agent corrects ten sample tickets before getting access" | process owner, with enablement |
| **How work passes between people and the tool.** Who gets the cases it cannot handle? | "Anything it marks *unsure* goes to the team lead" | process owner |
| **Where a person's judgment stays** | "Complaints are always sorted by hand" | process owner, using the [oversight levels](../governance/oversight-levels.md) |
| **What the time saved is for** | "Longer calls with the hardest cases" | sponsor, with the team's manager |

The last one is skipped most often. If nobody decides, the time fills up with other tasks and the gain cannot be found later ([value check](value-check.md#where-the-effort-went)).

## 2. Five things that have to be in place

| Thing | In place means |
|---|---|
| **Systems** | The systems review says *ready* or *ready with limits*, and access has been granted |
| **Know-how in writing** | The procedure, the rules for deciding and the odd cases people handle by instinct are written down, and someone who does the work has read them. The [rules review](rules-review.md) has gone through the rules the idea touches |
| **Data** | The people running the pilot have opened the real data, not a description of it |
| **People's time** | Named people, with hours a week that their manager has agreed to, including one who settles disputed cases |
| **Security and legal review** | Under way. Start it on the first day, because it depends on other teams and often takes longer than the setup |

Something that is missing can have a **firm date** instead: a name and a day. "Soon" is a gap.

## 3. Ask the frontline managers

Sponsors describe the plan. The team's direct manager decides what a normal Tuesday looks like. Ask two or three of them, separately:

1. What have you told your team to expect?
2. Do you use the tool yourself? When did they last see you do it?
3. When someone uses it well, or finds a problem with it, what happens?
4. What will your team stop doing to make room for this?

If their answers differ from the sponsor's, believe the managers. It is a finding, and it belongs on the list.

## 4. Write down how you know

Give every finding a label, a date and a consequence.

| Label | Means |
|---|---|
| **checked** | You saw it or tried it yourself |
| **read** | It is in a document, and you have not seen it in practice |
| **told** | Someone said so |

- **Ask "what did you check it against?"** when a team rates itself ready. A *told* that everything depends on is worth ten minutes to turn into a *checked*.
- **Say what follows.** "The guide is from 2024" is an observation. "The guide is from 2024 and leaves out two of the six categories, so new agents will sort them wrong" is a finding.
- **When you check again, use the same questions.** If a question has to change, change it first and answer it again for the old date, or the comparison means nothing.

These labels say how you know that something is *in place*. For *figures*, keep using measured, reported and estimated, as in the [needs assessment](needs-assessment.md#2-work-and-where-time-goes).

## 5. Decide

| Result | When |
|---|---|
| **Start** | All ten lines are decided, in place or have a firm date before the start. The ones everything depends on are *checked* |
| **Start smaller** | The gaps affect only some people, data or steps. Leave those out and say so |
| **Prepare first** | A gap blocks the whole thing. Give it an owner and a date, and record it on the canvas |

The process owner decides, and the decision goes in the decision log with the list.

## Example: ticket triage, before going from two agents to twelve

*Illustrative only. The same made-up company as the other pages' examples. The pilot with two agents went well ([value check](value-check.md#example-ticket-triage)). This check comes before the wider rollout.*

| Line | Finding | Known by |
|---|---|---|
| How the work changes | Decided by the service manager: agents check the sorting and correct it | read |
| What people must be able to do | **Not decided.** The two pilot agents volunteered and learned on their own | checked |
| How work passes | Decided: tickets it cannot place go to the shared queue | checked, with a test ticket |
| Where judgment stays | Decided: selective review, set for the rollout | read |
| What the time is for | **Not decided.** The sponsor says faster replies. The team lead expected a smaller team | told, and the two answers differ |
| Systems | CRM *ready* | read, in the systems review |
| Know-how in writing | Category definitions exist, and the team lead keeps them current | checked: a colleague sorted 20 tickets with them and agreed on 18 |
| Data | Same mailbox as the pilot | checked |
| People's time | About five hours a week of checking, shared by the 12 agents and already in their schedule ([worked out here](../governance/oversight-levels.md#example-a-customer-service-and-sales-team)) | checked, in the schedule |
| Security and legal | Same tool and same data as the pilot, nothing new to review | read |

**Result: start smaller.** Each agent joins once they have corrected ten sample tickets, so the group grows over a week or two instead of on one day. The sponsor has a week to say what the saved time is for, and tells the whole team.

**What the example shows:** the technology was ready. What was missing were two decisions, and only asking the team lead brought out the disagreement about staffing.

*That a use case can be valuable and still not ready to build, and that access and security reviews should start on day one, come from Anthropic's [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (December 2026), a vendor's account of its own practice.*

*Related wiki concepts:* [Operational Readiness](https://luispsalas.github.io/applied-ai-concepts/concepts/operational-readiness-ai.html) · [Value Realization](https://luispsalas.github.io/applied-ai-concepts/concepts/value-realization-ai.html)
