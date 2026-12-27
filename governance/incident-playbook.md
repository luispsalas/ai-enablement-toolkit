# When an AI agent goes wrong: an incident playbook

*Part of the [AI Enablement Toolkit](../README.md).*

What a small team does when an AI agent or automation causes harm, or nearly does. It has five steps, a table of reporting deadlines, a one-page record to copy, and an example. Read it and fill in *Before anything happens* now, because nobody reads a new document well during an incident.

> [!IMPORTANT]
> **Not yet tried with a real team.** The steps are adapted from two published sources written for much larger organizations ([Sources](#sources)). Treat this page as a starting draft, and run the [practice](#practice-it) before relying on it.

**Contents:** [What it does not do](#what-it-does-not-do) · [What counts](#what-counts) · [Before anything happens](#before-anything-happens) · [The five steps](#the-five-steps) · [Deadlines to check](#deadlines-to-check) · [The record](#the-record) · [Example](#example-urgent-tickets-nobody-saw) · [Practice it](#practice-it) · [Where it fits](#where-it-fits) · [Sources](#sources)

## What it does not do

- **It is not legal advice.** The deadlines were read in the official texts on December 24, 2026. Whether one applies to you is a question for whoever advises you on the law.
- **It does not replace your security team or its process.** If you have one, call it first and use this page for the parts that are specific to AI.
- **It does not cover a wrong answer that a person caught in normal use.** That goes on a [feedback page](../adoption-kit/feedback-template.md). Use this playbook when a system that acts on its own did something it should not have.

## What counts

- **An incident** is when the system caused harm, or did something nobody allowed. Sending customer data to the wrong person counts, and so does failing to act when it should have.
- **A near miss** is when that almost happened, and luck or a second check prevented it. Record it the same way, because it shows which control failed before anyone is hurt.

If you are not sure, treat it as an incident until you know. Whether anyone intended it makes no difference.

## Before anything happens

Fill this in for each agent or automation in the [inventory](ai-inventory.md), and keep it where the team can open it if the system is down. Most answers are already in the [specification](agent-spec-template.md#5-when-something-goes-wrong) and the [responsibility record](responsibility-record.md).

| Question | Answer |
|---|---|
| Who can stop it, and how? When was the stop last tried? | |
| Who leads during an incident, and who stands in? | |
| How does the work get done while it is off? | |
| Where are its records, and how long are they kept? | |
| Who must be told: customers, the data owner, the provider, an authority? | |
| Where can a customer or colleague report a problem, and who reads it? | |

**Two roles stay apart, even in a team of three.** Whoever built or fixed the system does not confirm that the fix works. Whoever drafts a message to the people affected does not approve it alone. Anyone with a stake in the answer says so. If there are not enough people, ask someone outside the team ([role limits](role-limits.md)).

## The five steps

### 1. Notice it, and write down the time

Write down when it happened, if you know, and when someone first had good reason to suspect it. Reporting deadlines run from one or the other.

Some failures give no sign. The system reports success, and its output looks right, because an earlier step went wrong or its data was out of date. Look at the results where they land, such as the records it changed or the messages it sent. Its own report is not evidence.

### 2. Contain it

Stop the harm before looking for the cause.

- **Choose what can be undone.** Hold the queue, pause the system or remove its write access before deleting or reversing anything.
- **Save the evidence before you change it.** Keep the logs, the instructions and settings in force, what it read, what it did, and who approved it. Leave passwords and keys out of the record.
- **Replace any password or key it may have exposed.**
- **Check its relatives.** Another system with the same connector, instructions or model may be failing in the same way.
- **Tell the people directly affected** as soon as you can, with what you know so far. Correct it later if you need to.
- **Move the work back to people,** using the answer from the table above.

### 3. Find the cause

Ask what allowed it, and leave who is to blame out of it. People hide mistakes that get them punished.

| What happened | How to tell | Where the fix usually is |
|---|---|---|
| **It went beyond its task** without being told to | Nothing it was given or had read asked for the action | Permissions and [checks on each action](agent-safety-practices.md#check-each-action-before-it-runs) |
| **Someone steered it** through content it read | The instruction appears in an email, a page or a file | What it may do after reading outside content |
| **It followed bad instructions or data** | It did what it was told, and what it was told was wrong or out of date | The instructions, the source and [its owner](shared-context.md) |
| **Something around it changed** | It worked until a new model, tool or setting arrived | Tests after each change |
| **The check on it failed** | Someone approved it, or an alert reached nobody | [Oversight](oversight-levels.md) and the hours it needs |

More than one can be true. If the records cannot settle it, write that down. Missing evidence does not show that nothing happened, and the gap is itself something to fix.

### 4. Confirm the fix, then restart

- Repeat what went wrong, on test data, and see it blocked or caught.
- Try the stop, the alerts and the limits again. Assume nothing survived the incident intact.
- Have someone who did not work on the fix confirm both.
- The process owner decides whether to restart, and writes down the reason and what risk remains ([operating model](operating-model.md#2-the-cycle)).
- Start small, with a few cases and closer review, and set the date to look again.

Not restarting is also a decision. Record it in the same place.

### 5. Report it and learn from it

- **Finish telling people.** Those affected should know what happened, what it means for them and what you did. Tell the provider too if its product played a part.
- **Meet the deadlines** in the next section.
- **Change something.** Every incident and near miss ends with at least one change that has an owner, a date and a way to check that it worked. Add the case to the system's tests.
- **Update** the inventory, the specification, the [risk record](risk-record.md) and the responsibility record if any of them turned out to be wrong.

## Deadlines to check

Laws differ on what counts, who must report and when the clock starts. Work out which of these apply to you now, and add your own contracts and sector rules.

| Source | Applies when | Deadline | The clock starts |
|---|---|---|---|
| **EU data protection** ([GDPR, Articles 33 and 34](https://eur-lex.europa.eu/eli/reg/2016/679/oj)) | Personal data was lost, exposed or changed | The authority within 72 hours where feasible, unless a risk to people is unlikely. The people affected without undue delay, if the risk to them is high | When you become aware |
| **Costa Rica data protection** ([Decree 37554-JP, Articles 38 and 39](https://sinalevi.go.cr/ResultadosNormativa/Informacion?param1=74352&param2=115361&param3=1), in Spanish) | Personal data was lost, destroyed or mislaid, among other cases, through a security failure | The people affected within five working days. Article 39 lists what they and the agency must be told | **When it happened** |
| **EU AI Act** ([Article 73](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)) | A high-risk AI system leads to a serious incident, as Article 3(49) defines it | The provider tells the authority within 15 days at most, 10 if someone died, and 2 for a widespread infringement or a serious and irreversible disruption of critical infrastructure | When the provider becomes aware, or in some cases the organization using the system |
| **SAFE** ([version 1.0](https://github.com/OpenSecureAIAlliance/wg-safe/blob/ba76bac/SAFE.md)), voluntary for its members | An AI system touches someone else's systems or data without permission, or causes serious harm or nearly does | The organization directly affected at once, exposed customers within 72 hours, a first report within four business days | When you have reasonable grounds to suspect it |

If you use a high-risk system that someone else provides, the AI Act asks you to tell the provider of a serious incident immediately (Article 26(5)). That duty applies from December 2027 at the earliest. An amendment to the GDPR has been proposed, so check its current text.

A first report can be incomplete. The GDPR, the AI Act and SAFE all let you send what you know and add the rest later.

## The record

One page per incident or near miss. Start it in step 1 and keep it with the decision log.

```
Incident [number]: [one line on what happened]
System: [inventory ID and name]     Incident or near miss: [which]
Led by: [name]     Status: [contained, fixed, closed]

Happened: [date, time]     First suspected: [date, time, by whom]
Stopped: [date, time, by whom]

What it did: [actions, from the records and not from its own account]
Who or what was affected: [people, systems, how badly, can it be undone]
What we kept as evidence, and where: [list]
What we could not find out: [gaps]

Cause: [from the table in step 3]
Which control should have caught it, and why it did not: [answer]

Who was told, when, and how: [list]
Deadlines that apply: [list, or "none" and why]

Fix: [what changed]     Confirmed by: [someone who did not make the fix]
Restart: [yes or no], decided by [name], [date]     Risk that remains: [answer]
What we changed so it does not repeat: [change, owner, date, how we will check]
```

## Example: urgent tickets nobody saw

*Illustrative only. The same made-up company as the other pages' examples. The ticket triage automation is row A03 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv).*

On Monday a support agent noticed that the urgent queue had been empty since Friday, which never happens. The automation showed no errors, and its log said every ticket had been sorted.

| Step | What they did |
|---|---|
| **Notice** | The service manager wrote down Monday, 9:10 as the time they first suspected it. The CRM showed the last urgent ticket arriving on Friday at 16:00 |
| **Contain** | They paused the automation at 9:15 and sorted by hand. They saved its log and settings, then found 14 urgent tickets in a queue nobody read, and called those customers first |
| **Find the cause** | On Friday the CRM had been updated, and the name of the urgent queue changed. The automation kept writing the old name, and the CRM put those tickets in a default queue. Something around it had changed, and no check compared the result with what was expected |
| **Confirm and restart** | The administrator corrected the name. A support agent who had not worked on the fix sent five test tickets through and saw each one arrive. The service manager restarted it on Tuesday, with a person checking every urgent ticket for a week |
| **Report and learn** | No personal data had been lost or exposed, so they recorded that no legal deadline applied, and why. An alert now warns the service manager if the urgent queue stays empty for four working hours, and they tested it by emptying the queue |

The log had said "sorted" the whole time, and it was a person who noticed the empty queue.

## Practice it

Once before an agent goes live and then once a year, take 30 minutes and an invented incident. Someone who did not write the answers uses the table from *Before anything happens* to stop the system, find its records and name who must be told. Whatever they cannot find is what to fix. Do the stop for real if you can do so safely.

## Where it fits

The [safety practices](agent-safety-practices.md) and the [connector review](connector-review.md) are there to prevent incidents. The [specification](agent-spec-template.md) plans for the failures you can foresee, and this page is for the ones you did not. Bring open incidents and near misses to the regular review in the [operating model](operating-model.md#3-what-each-review-checks).

## Sources

1. Open Secure AI Alliance, [*Shared AI Findings Exchange (SAFE)*](https://github.com/OpenSecureAIAlliance/wg-safe/blob/ba76bac/SAFE.md), version 1.0, October 21, 2026. An agreement among its members to report AI incidents. Used for near misses, evidence, conflicts of interest and its deadlines.
2. NIST, NSA and CISA, [*Key Practices for Incident Readiness and Response in Super Intelligence Training and Evaluation*](https://www.nist.gov/document/keypracticesforincidentreadinessandresponseinsuperintelligence-trainingandevaluation), version 1.0, October 2026. Voluntary, and written for organizations that train or test highly capable agents. Used for the order of the steps and the checks before restarting.

*Related wiki concepts:* [Agency](https://luispsalas.github.io/applied-ai-concepts/concepts/agency-ai-systems.html) · [Audit Trail](https://luispsalas.github.io/applied-ai-concepts/concepts/audit-trail-ai.html) · [Accountability](https://luispsalas.github.io/applied-ai-concepts/concepts/accountability-ai-systems.html)
