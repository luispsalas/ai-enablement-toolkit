# Who answers for AI work: a responsibility record

*Part of the [AI Enablement Toolkit](../README.md).*

When an AI system does part of the work, the people around it can each assume that someone else is answering for the result. This page helps an organization say who answers for each system, on what authority, and whether that person can really act. It has a one-page record to fill in for each system, a check on every name, and a test that starts from something the AI already did and works back to a person.

> [!IMPORTANT]
> **Not yet tried with a real team.** The author found no standard that says how to record this for work that AI carries out, so the form is a practical choice. Adapt it before relying on it.

**Contents:** [What it does not do](#what-it-does-not-do) · [One rule](#one-rule) · [Fill in the record](#1-fill-in-the-record) · [Check that each person can act](#2-check-that-each-person-can-act) · [Work back from something it did](#3-work-back-from-something-it-did) · [Confirm it again](#4-confirm-it-again) · [When this stops being enough](#when-this-stops-being-enough) · [Example](#example-retention-offers) · [Sources](#sources)

## What it does not do

- **It does not decide who should hold which role.** The [operating model](operating-model.md) gives each decision an owner, and the [role limits](role-limits.md) say which roles to keep apart.
- **It does not settle legal liability.** Contracts and the law decide that. Take advice where harm to people is possible.
- **It does not cover every AI tool.** Someone who uses a chat assistant answers for what they do with its output. This record is for systems that act on their own or run without a person starting them, which the [inventory](ai-inventory.md) lists as `agent` or `automation`.

## One rule

**An AI system can do the work. Only a person can answer for it.** Answering means explaining what happened to someone who can question it, and living with the consequences ([Accountability](https://luispsalas.github.io/applied-ai-concepts/concepts/accountability-ai-systems.html)). A system can do neither, and a team name does not help, because each member can point to another.

**If you already use a responsibility chart** such as [RACI](https://luispsalas.github.io/applied-ai-concepts/concepts/raci.html), keep it for the work people do. A chart lists tasks known in advance, and an agent chooses its own steps, so its tasks cannot all be listed. That is why this record follows the system instead.

## 1. Fill in the record

One record per system. Every answer is a named person, and the third column says where their authority is written down, so that nobody has to rely on memory.

**System:** ID and name from the inventory · **Last confirmed:** date · **Confirm again by:** date

| Question | Person | Where it is written | Stands in when away |
|---|---|---|---|
| **Who allowed it to be used, and for what?** | | Decision log | |
| **Who set what it may do alone, with approval or never?** | | [Agent specification](agent-spec-template.md), section 4 | |
| **Who answers for its work day to day?** | | Inventory, `owner` | |
| **Who approves or checks single results?** | | [Oversight level](oversight-levels.md) | |
| **Who follows the outside parts it depends on,** such as the model's provider? | | Contract or provider notices | |
| **Who answers to a person it has harmed,** and to whom do they report it? | | Complaint or [incident](incident-playbook.md) route | |

One person can appear in several rows. An empty row is a finding, and so is a row that names a team.

## 2. Check that each person can act

A name on its own changes nothing. Ask each person in the record these four questions.

- **Can you see what it did?** They have access to its records and know how to read them.
- **May you act on it?** They can stop it, change it or refuse a result without asking permission first, or they know who can.
- **Do you have time for it?** The work is part of their job and not on top of it. For anyone who checks results, [work out the hours](oversight-levels.md#do-the-reviewers-have-the-hours).
- **Did you say yes?** They know they are named and agreed to it.

One "no" means the row is still empty. The European Union's AI Act asks for something close to this. Organizations that use a high-risk system must give its oversight to people *"who have the necessary competence, training and authority, as well as the necessary support"* ([Regulation (EU) 2024/1689, Article 26(2)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)). That duty applies from December 2027 at the earliest. It is a sensible test for any system that acts, whether or not the law applies to you.

## 3. Work back from something it did

A record can be complete and still wrong. To test it, pick three things the system did last month, and make one of them something that went badly or nearly did. For each one, answer from the records alone:

1. What did the system do, and when?
2. Which permission allowed it, and who gave that permission?
3. Did a person check it, and who?
4. Who would explain it to the person it affected?

| What you find | What it means | What to do |
|---|---|---|
| Nobody can say what the system did | There are no usable records, so nobody can answer for it | Fix the records before giving it more to do |
| No permission covers the action | It is doing more than anyone allowed | Limit it now, then decide whether to allow it |
| Two people each name the other | The handoff between them was never agreed | Settle it together and write down who does what |
| The person named did not know | The record was filled in without asking them | Go back to section 2 |
| Everyone relied on memory | It will fail when someone leaves | Write it where the third column says it should be |

## 4. Confirm it again

An owner agrees to answer for a system as it was on that day. Ask again when the system changes, because they may now be answering for something they never saw.

- It gains a new tool, new data or more freedom to act alone.
- It starts passing work to another AI system, or receiving work from one.
- Its provider changes the model or the terms.
- Something went wrong, or nearly did.
- The date in the record arrives.

**When a named person leaves,** their stand-in takes over the same day, and the sponsor names a replacement by an agreed date. If there is no stand-in, pause the system until there is one.

## When this stops being enough

The record works when the person named could reasonably have foreseen what the system might do. That gets harder as systems act more freely and work with each other. One preprint argues that beyond a certain degree of autonomy, no way of assigning responsibility can both cover everything that happened and hold people only to what they could have foreseen ([Tibebu and Shemtaga, 2026](https://arxiv.org/abs/2604.07778), not peer reviewed). It is a mathematical argument about a model of people and agents working together, so take it as a warning and not as a threshold you can measure.

The practical sign is an owner who can no longer say what the system might do next week. A better record will not fix that. Give the system less freedom, or split its work into parts that someone can answer for.

## Example: retention offers

*Illustrative only. The same made-up company as the other examples. The system is row A04 of the [example inventory](ai-inventory.md#example-a-customer-service-and-sales-team), an agent in pilot that drafts retention offers for account managers to approve. A real record names people, and this one uses roles.*

| Question | Person | Where it is written | Stands in when away |
|---|---|---|---|
| Who allowed it, and for what? | head of operations | Decision log, pilot approval | not needed, the decision is made |
| Who set what it may do? | account management lead | Agent specification, section 4 | head of operations |
| Who answers day to day? | account management lead | Inventory row A04 | **nobody** |
| Who approves single results? | the account manager for that customer | Oversight level, full review | another account manager |
| Who follows the outside parts? | CRM administrator | CRM provider's release notes | account management lead |
| Who answers to a customer it harmed? | account management lead, who reports to the head of operations | Complaint route | head of operations |

**What the record showed.** Nobody stood in for the lead day to day, and the lead had a two-week holiday coming. A senior account manager agreed to do it and was shown how to stop the agent.

**What working back showed.** They picked three offers. Two were easy to trace. The third had gone out with a discount above the usual limit. The account manager who approved it thought the agent checked the limit, and the lead thought the account managers did. The specification did not say. The limit is now set in the CRM, where the agent cannot exceed it, and the specification names the lead as the person who can change it.

## Sources

The NIST AI Risk Management Framework asks for the result this page aims at, *"Policies and procedures are in place to define and differentiate roles and responsibilities for human-AI configurations and oversight of AI systems"* (AI RMF 1.0, GOVERN 3.2, [NIST AI 100-1](https://doi.org/10.6028/NIST.AI.100-1)), and leaves the form open. Following a system from design to the person who answers for harm was informed by Dataiku's [Who is actually accountable?](https://www.dataiku.com/blog/building-authority-chain-agentic-ai) (November 2026), an opinion piece by a company that sells governance software.

*Related wiki concepts:* [Ownership](https://luispsalas.github.io/applied-ai-concepts/concepts/ownership-ai-systems.html) · [Human Responsibility in AI Use](https://luispsalas.github.io/applied-ai-concepts/concepts/human-responsibility-in-ai-use.html) · [Audit Trail](https://luispsalas.github.io/applied-ai-concepts/concepts/audit-trail-ai.html)
