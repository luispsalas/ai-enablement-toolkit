# Do your existing rules still work? A rules review

*Part of the [AI Enablement Toolkit](../README.md).*

Every team works under rules that have nothing to do with AI, such as approval limits, sign-offs, procedures and what gets written down. Most were written for work that people do from start to finish. When AI takes over a step, a rule can still be followed to the letter and stop protecting anyone. This page takes one accepted idea and checks the rules it meets, before the pilot starts.

> [!IMPORTANT]
> **Not yet tried with a real team.** The questions and the example are a starting draft to adapt.

**Contents:** [What it does not do](#what-it-does-not-do) · [Find the rules the idea meets](#1-find-the-rules-the-idea-meets) · [Ask what each rule takes for granted](#2-ask-what-each-rule-takes-for-granted) · [Give each rule one result](#3-give-each-rule-one-result) · [Send it to the rule's owner](#4-send-it-to-the-rules-owner) · [Example](#example-retention-offers) · [Where it fits](#where-it-fits)

## What it does not do

- **It does not review your rules about AI.** The [policy stress test](../governance/policy-stress-test.md) does that.
- **It does not cover every rule you have.** It looks only at the ones this idea touches, so one session is usually enough to start.
- **It does not change any rule.** It sends a proposal to whoever owns the rule.
- **It is not legal advice.** Some rules come from a law or a contract, and your team cannot reword those. Take them to whoever advises you on legal matters.

## 1. Find the rules the idea meets

Sit down with two or three people who do the work. Go through it one step at a time, as it happens today, and mark the steps AI would do or change. For each marked step, and the one right after it, ask:

- Who has to approve this, and up to what amount?
- What has to be checked, and by whom?
- What has to be written down, and where?
- Who is not allowed to do this?
- **What does everyone do here that is not written anywhere?**

The last question often matters most. An unwritten habit protects people too, and AI will not know about it. Write it down as if it were a rule, and mark it *unwritten*.

## 2. Ask what each rule takes for granted

A rule rarely says what it assumes. Read each one next to this table.

| The rule takes for granted that | With AI doing the step | Ask |
|---|---|---|
| **Someone sees the case while doing the work** | The person first meets it when it is finished | What would they have noticed along the way? |
| **A signature means someone checked** | The approver may think the AI checked, while the builder thinks the approver does | What exactly does the approver check, and against what? |
| **Cases arrive at the speed people work** | There may be far more to approve in a day | Are there [hours for it](../governance/oversight-levels.md#do-the-reviewers-have-the-hours)? |
| **Two people are involved** | One person with AI can do both parts, or the same AI drafts and checks | Are there still two independent looks? |
| **Whoever does it has the experience** | Someone new can produce work that looks expert | Could this person tell if it were wrong? |
| **The record shows who did it and why** | It shows an account name, or a reason the AI wrote | Could you explain this case in a year? |

## 3. Give each rule one result

| Result | When | What happens next |
|---|---|---|
| **Holds** | It protects as well as before | Write down that you checked, and the date |
| **Reword** | The purpose is right, and the words assume a person did the step | Propose new words that name who does what |
| **Move the check** | The check comes at the wrong moment, or nobody does it | Say where it goes. If a system can apply it, such as a spending limit, [put it there](../PRINCIPLES.md#a-policy-needs-a-place-to-act) |
| **In the way** | It forbids the step, or makes it pointless | Ask its owner whether the reason still applies. The answer may be to leave AI out of that step |

Start by asking **what the rule is for**. If nobody knows, find out before you propose removing it. A rule that looks useless may be there because of something that went wrong.

## 4. Send it to the rule's owner

| Rule, and where it is written | Step | What it takes for granted | Result | Proposed words | Rule's owner | Answer and date |
|---|---|---|---|---|---|---|
| | | | | | | |

**The old rule stands until its owner changes it in writing.** The owner may be in finance, HR or another team, and the process owner cannot set the rule aside for them. While you wait, leave that step to people or start the pilot without it. If the team quietly works around a rule, nobody can tell later which rules are real.

When the answers are in:

- Log each change in the [decision log](../governance/operating-model.md#3-what-each-review-checks), and update the procedure itself in the same step.
- Put the new wording wherever the AI reads its rules: the [agent specification](../governance/agent-spec-template.md) or the team's [shared context](../governance/shared-context.md).
- Tell the people who follow the rule, even if the change is small.
- Bring any rule still waiting to the [readiness check](readiness-check.md), with a date.

Do it again when the AI starts doing a new step, or when an [incident](../governance/incident-playbook.md) shows that a rule was followed and did not help.

## Example: retention offers

*Illustrative only. The same made-up company as the other pages' examples. The AI drafts an offer for a customer who may leave, and an account manager approves it.*

The company skipped this review and started its pilot. Then an offer went out with a discount above the usual limit. The [responsibility record](../governance/responsibility-record.md#example-retention-offers) shows how that happened: the account manager who approved it thought the agent checked the limit, and the account management lead thought the account managers did. Afterwards the lead went through the rules with two account managers.

| Rule | What it took for granted | Result |
|---|---|---|
| Any discount needs an account manager's approval | The account manager had worked out the offer and knew the customer | **Reword:** the approver opens the customer's record and checks the reason for the offer before approving it |
| Discounts stay within the usual limit | Whoever wrote the offer knew the limit | **Move the check:** the limit is now set in the CRM, and the agent cannot exceed it |
| Note on the customer's record why a discount was given | The person who chose it writes the reason | **Reword:** the approver writes the reason in their own words, and the AI's text does not count |
| Tell a colleague before making an offer to a customer with an open complaint (*unwritten*) | Everyone on the team knows to do it | **Move the check:** it goes into the written procedure and the agent's instructions. Until then, the agent drafts nothing for customers with an open complaint |

**What the example shows:** nobody broke a rule on purpose, and the limit had been written down all along. The rule did not say who should check it once the person who wrote the offer was not a person. The unwritten rule was the one nobody would have found by reading documents.

## Where it fits

The [intake canvas](intake-canvas.md) accepts the idea, this page checks the rules around it, and the [readiness check](readiness-check.md) decides whether it can start. To look at a team's rules without an AI idea in hand, start from [first principles](../governance/rules-from-first-principles.md). For the skills behind the work, see [keep, practice or hand over](../literacy/keep-practice-hand-over.md).

*Related wiki concepts:* [AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html) · [Tacit Knowledge](https://luispsalas.github.io/applied-ai-concepts/concepts/tacit-knowledge.html) · [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html) · [Accountability](https://luispsalas.github.io/applied-ai-concepts/concepts/accountability-ai-systems.html)
