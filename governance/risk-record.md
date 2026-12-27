# What could go wrong, and how you would know: a risk record

*Part of the [AI Enablement Toolkit](../README.md).*

A short record for one use of AI. It lists the few things that could really go wrong, the early signs of each one, and what someone will do when a sign appears. You write it before the pilot, while there is time to think, and read it at every review.

> [!IMPORTANT]
> **Not yet tried with a real team.** The method for the signs comes from a paper written for large companies ([Sources](#sources)), cut down here for one team and one system.

**Contents:** [What it does not do](#what-it-does-not-do) · [Three words](#three-words) · [List what could go wrong](#1-list-what-could-go-wrong) · [Decide which come first](#2-decide-which-come-first) · [Find the sign, and agree on the trigger](#3-find-the-sign-and-agree-on-the-trigger) · [The record](#4-the-record) · [Keep it useful](#5-keep-it-useful) · [Example](#example-ticket-triage) · [Sources](#sources)

## What it does not do

- **It gives no risk score.** A new use of AI rarely has figures for how likely something is, and a guess turned into a number looks more certain than it is.
- **It does not set how much a person checks.** The [oversight levels](oversight-levels.md) do that. This record watches whether that level still fits.
- **It does not cover the whole organization.** Each record is about one system. Reading several together is a job for the regular [review](operating-model.md#3-what-each-review-checks).
- **It does not handle an incident.** When harm has happened, or nearly has, go to the [incident playbook](incident-playbook.md).

## Three words

- **A risk** is something that could go wrong and would matter to someone.
- **A warning sign** changes *before* the harm, or early enough to limit it. Risk teams call it a **key risk indicator**, or KRI.
- **A trigger** is the point, agreed beforehand, where the sign makes someone act.

A result is different from a warning sign. The number of complaints last month tells you what already happened. Reviewers skipping their checks this week tells you what may happen next. You need both, and the [value check](../assessment/value-check.md) keeps the results.

## 1. List what could go wrong

Ask three or four people who know the work, separately, before they compare notes: **"It is a year from now, and we had to switch this off. What happened?"** Most answers fall under one of these.

| What could happen | An early sign | Where to look |
|---|---|---|
| **It gets worse slowly,** and nobody sees it | People correct it more often | [Human Override Rate](https://github.com/luispsalas/ai-observability-toolkit/blob/main/data/metrics.csv) (M37), or a simple count |
| **It fails without an error** | Something that arrives every day stops arriving | Where its work lands, and never its own report |
| **The checking becomes a signature** | Checks take much less time, or almost nothing is corrected | [Is the review real?](oversight-levels.md#is-the-review-real) |
| **Private data goes where it should not** | People ask how to get around a limit, or turn to other tools | [Office hours](../rollout/office-hours-and-release-briefings.md) log, and tools marked `found` in the [inventory](ai-inventory.md) |
| **Something around it changes** | The provider or a connected system announces an update | Release notes and provider notices |
| **There is more work than people can check** | Cases waiting for a check pile up | [The hours](oversight-levels.md#do-the-reviewers-have-the-hours) you planned |
| **Nobody could do the work without it** | People who can still do it by hand leave, or stop practicing | [Keep, practice or hand over](../literacy/keep-practice-hand-over.md) |

Keep three to five risks. A long list feels thorough and nobody reads it twice.

## 2. Decide which come first

Answer three questions about each one, in words. The intake canvas already recorded most of the answers as *risk facts*.

1. **Can it be undone?** By whom, and at what cost?
2. **How far would it reach?** One case, or everyone it touched since it started?
3. **Would anyone notice?** Who, and how soon?

**Handle first whatever cannot be undone and nobody would notice.** After that, take the risks that reach the most people. For each one, choose what to do about it:

- **Reduce it:** add a control, such as a check, a limit in the system or less access.
- **Avoid it:** leave that step to people.
- **Accept it:** go ahead and watch it. The sponsor accepts what remains, in writing, with a date to look again.

## 3. Find the sign, and agree on the trigger

Work backward from the harm. What would have happened just before it? And before that? The closer a sign is to the cause, the more time it gives you. Then test each sign with four questions.

- **Does it move early enough to act?** If it only changes once the harm is done, it is a result.
- **Can someone read it in a few minutes,** from something that already exists?
- **What will we do when it reaches the trigger?** If the answer is "discuss it", choose a clearer action or drop the sign.
- **Have we seen it work?** Cause the problem on purpose in a safe way, such as holding back a few test cases, and see whether the sign appears and reaches the right person.

**Silence is not good news.** A sign that never moves may mean that all is well, that it is broken, or that nobody is reading it. Only a test can tell you which.

## 4. The record

**System:** ID and name from the inventory · **Owner:** the process owner · **Last read:** date · **Read again by:** date

| What could go wrong | Undone? Reach? Noticed? | What we do about it | Warning sign | Trigger | Who reads it, how often | What they do then |
|---|---|---|---|---|---|---|
| | | | | | | |

**What remains, accepted by:** the sponsor, with the date and the reason.

The process owner owns the record. Each sign has **one named person** who reads it, and a stand-in. Anyone who may [stop the system](operating-model.md#2-the-cycle) can do so on a sign alone, without waiting for proof.

## 5. Keep it useful

Read it at each regular review, and ask three things. Did any sign reach its trigger, and did the action happen? Did something go wrong that no sign showed? Is any sign ignored because it cries wolf?

Change the trigger when it is wrong, and write down why. **Never move it because it was reached.** Go through the whole record again when the system gains a new action, new data or new users, when its provider changes the model, and after any incident.

## Example: ticket triage

*Illustrative only. The same made-up company as the other pages' examples, with the triage automation in row A03 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv). This is the record after the [incident with the urgent tickets](incident-playbook.md#example-urgent-tickets-nobody-saw).*

| What could go wrong | Undone? Reach? Noticed? | Warning sign | Trigger | Who reads it | What they do then |
|---|---|---|---|---|---|
| Urgent tickets land where nobody looks | Not once a customer has waited. Every urgent ticket. **Nobody noticed for a weekend** | The urgent queue is empty | Four working hours | service manager, by automatic alert | Pause triage and sort by hand |
| A CRM update breaks the sorting | Yes. Every ticket. Slowly | An update is announced that touches queues or categories | Any | CRM administrator, each release | Send five test tickets through on the day of the update |
| The sorting gets worse as products change | Yes. One ticket at a time. Agents see it | Share of checked tickets that agents correct | Above 5% in a week | service manager, weekly | Back to full review, and the team lead updates the categories |
| Agents stop really checking | Yes. Any ticket sorted wrong. Hardly | Checks done, against about 350 planned | Below 300 in a week | team lead, weekly | Ask the agents why, and make time or lower the volume |

**What remains.** A single ticket may still wait in the wrong queue until an agent moves it. The head of operations accepted that, because moving it takes a moment, and will look again in January.

**What the example shows.** Before the incident the team watched only the correction rate, and it looked fine all weekend, because nobody corrects a ticket they never see. The second sign is the earliest of the four, since it comes before anything breaks. The alert was tested by emptying the queue.

## Sources

1. Committee of Sponsoring Organizations of the Treadway Commission (COSO), [*Developing Key Risk Indicators to Strengthen Enterprise Risk Management*](https://www.coso.org/_files/ugd/3059fc_6b2928dffbdf481dbf32971b3e9b9c85.pdf), 2011. It defines them as *"metrics used by organizations to provide an early signal of increasing risk exposures in various areas of the enterprise"*. Used for working back to the cause and for agreeing on triggers and actions in advance.
2. NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1), 2023. It asks organizations to track AI risks regularly after launch (MEASURE 3.1) and lists the possible responses to a risk (MANAGE 1.3). This page leaves out *transferring*, such as insurance, which is rarely one team's decision.

*Related wiki concepts:* [Observability](https://luispsalas.github.io/applied-ai-concepts/concepts/observability.html) · [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html) · [Accountability](https://luispsalas.github.io/applied-ai-concepts/concepts/accountability-ai-systems.html)
