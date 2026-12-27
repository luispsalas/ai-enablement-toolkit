# Use-case intake and prioritization canvas

*Part of the [AI Enablement Toolkit](../README.md).*

One card per idea for using AI, filled in before anyone builds. It answers two questions in order: **can it be done**, and **should it be**. Ideas that fail a stop criterion are set aside early, before anyone has a stake in them. The ones that pass are ranked so the team starts with the most valuable thing it can actually deliver.

> [!IMPORTANT]
> **Not yet tried with a real team.** The example below is made up to show the canvas in use. Until a team has run real ideas through it, treat it as a starting draft to adapt.

**Where it sits:** ideas come from anyone, or from the [business AI needs assessment](needs-assessment.md), which also records today's cost for each. The process owner of the work decides whether an idea goes to a pilot, as the [operating model](../governance/operating-model.md) sets out. An accepted idea is then written up with the [agent specification template](../governance/agent-spec-template.md). If the idea depends on a tool you would buy or approve, test it with the [tool evaluation scorecard](tool-scorecard.md) first. How much human review the result needs is set by the [AI oversight levels](../governance/oversight-levels.md) page; this canvas only records the facts that page uses. Whether the expected value arrives is followed in the [value check](value-check.md).

**Contents:** [The idea](#1-the-idea) · [Stop check](#2-stop-check-answer-before-scoring) · [Score](#3-score) · [Decision](#4-decision) · [Example](#example-three-ideas-from-a-customer-service-and-sales-team)

## The canvas

### 1. The idea
- **Problem:** what goes wrong or takes too long today, in one or two sentences. Say what makes it hard: too **many** cases, too much **judgment** in each one, or too many **handoffs** between people. Handoffs are often fixed by removing one, without AI.
- **Who and how often:** the team, how many people, how many times a day or week.
- **Affected people:** who the output reaches or decides about beyond the people using the tool, such as customers, applicants or colleagues in another team.
- **Today's cost:** time, errors or delays, and whether that figure was measured, reported or estimated.
- **Data and systems:** what the AI would read, what it would write, and in which systems.
- **If it goes wrong:** what one wrong output would cost, and who would bear it.
- **Proposed by · process owner · date**

### 2. Stop check (answer before scoring)
Any *yes* sets the idea aside, with the reason written down. A set-aside idea can come back once the reason is fixed.

| Question | Yes means |
|---|---|
| Is there no process owner willing to own the result? | Nobody will act on it |
| Does it need data that may not go into an AI tool? | It conflicts with the team's [acceptable-use rules](../governance/acceptable-use.md) |
| Can nobody say what a correct output looks like? | It cannot be tested, and people and the AI will disagree while both seem right |
| Is the information it needs missing, or too patchy to rely on? | No tool will make up for it. Fix the data first |
| Would something simpler do the job, such as a fixed rule, a template, or a feature you already pay for? Ask it for each step of the work | Use that. Keep AI for the steps that need it |
| Could a wrong output reach a customer or move money before anyone sees it, with no way to undo it? | Redesign it so a person approves first, or stop |
| Is the real problem training, habit or a workflow step? | Fix that instead; the [adoption review kit](../adoption-kit/) helps tell which |
| Does the task come up too rarely to repay the setup? | Do it by hand |

### 3. Score

**Before scoring, put every idea on the table.** Include AI work that is already running and the ideas people mention but never submit, because they compete for the same people. Then agree what counts. The lines below weigh the same unless the sponsor writes down, in advance, that one matters more.

Score each line 1 (low), 2 or 3 (high), and write the evidence beside it. A value score without evidence counts as 1, and an effort score without evidence counts as 3.

| | Question | Who answers | Evidence |
|---|---|---|---|
| **Value** | How much time or error does it remove, across everyone who does the task? | process owner | |
| | Does it improve something a customer or a decision depends on? | process owner | |
| **Effort** | **Data:** what has to be cleaned, labeled or defined before it can work? | data owner | |
| | **Connections:** can the AI reach the systems it needs? The [systems review](systems-review.md) answers this once for every system | dev team | |
| | **Rules and review:** what has to be approved, and how many [review hours](../governance/oversight-levels.md#do-the-reviewers-have-the-hours) will it take each week? | process owner | |
| | **People:** who has to learn it or change how they work, and do they have room for it now? | the team's manager | |
| **Risk facts** | Can a wrong output be undone? How many people or records would one reach? Would anyone notice? What data is involved? | process owner | recorded for the oversight levels page, not scored |

**Ranking:** value first, then the lower effort. Risk does not lower an idea's rank. It raises how much review it needs, and that shows up in the effort. **Never give a rank without its scores and their evidence**, so anyone can check how it was reached.

**Count what the receiving team can take on.** Three good ideas that land on the same team in the same month are one idea too many, or two. Start the first and give the others a date.

**Keep the yardstick still.** If a score was wrong, correct it. If a question turns out to be the wrong one, change it for everyone at the next round. Never change it for one idea.

### 4. Decision

| Decision | When | What to write |
|---|---|---|
| **Pilot** | It passes the stop check and ranks high enough to start now | Start date and stop rules |
| **Pilot a smaller part** | Only part of the task is ready or safe | Which part, and what would let the rest follow |
| **Prepare first** | It is worth doing, and something is missing that the team can fix, including a stop-check answer | What is missing, who fixes it, and by when |
| **Park** | It waits for something the team does not control, or others come first | What would bring it back |
| **Stop** | It fails the stop check in a way nobody plans to fix, or the value is not there | The evidence, and what would have to change |

Add the reason, the process owner who decided, the date and the next review date. The decision goes in the team's decision log. A *prepare first* that misses its date becomes a *park*, so nothing stays half-decided.

**Fill in a new card when the scope changes:** new data, new users, a new team, or a new action the AI can take, such as writing where it used to only suggest. A changed idea is a new idea, and the earlier decision does not cover it.

## Example: three ideas from a customer service and sales team

*Illustrative only. A made-up mid-size company that runs sales and service in a CRM; the people, volumes and scores are invented to show the canvas in use.*

| | Service-ticket triage | Lead qualification | Automatic retention discounts |
|---|---|---|---|
| **Problem** | Agents read and route every incoming support email by hand | Sales reps work leads in arrival order, not by fit | Customers who look likely to cancel are offered nothing until they call |
| **Who and how often** | 12 agents, about 300 emails a day (estimated) | 6 reps, about 40 leads a day (reported) | Account managers, a few cases a week |
| **Affected people** | Customers waiting for a reply | Prospects, who may wait longer if scored low | Customers, and the company's revenue |
| **Data and systems** | Email text and the customer record; writes a category, urgency and queue in the CRM | Lead form fields and past won and lost deals | Usage history; would write and send an offer |
| **If it goes wrong** | A ticket waits in the wrong queue until an agent moves it | A good prospect is contacted late | A discount reaches the wrong customer, or the right one at the wrong price |
| **Stop check** | Passes | **Fails:** sales and marketing define a qualified lead differently, so nobody can say what a correct score is | **Fails:** a wrong offer reaches the customer and moves money, with no way to take it back |
| **Value** | 3 and 2: about 300 reads a day moved off agents; customers get an answer sooner | n/a | n/a |
| **Effort** | Data 2: categories need written definitions. Connections 1: the CRM already offers it. Rules and review 2: every ticket is checked at first. People 1: two agents volunteered | n/a | n/a |
| **Risk facts** | A misroute is undone by moving the ticket; affects one ticket; agents see it at once | n/a | n/a |
| **Decision** | **Pilot** with two agents for four weeks; write the category definitions first | **Prepare first:** the sales lead and marketing write one definition by the end of the quarter. If they do not, it is parked | **Stop as designed.** Redesign as a drafted offer that an account manager approves, then score again |

**What the example shows:** of three reasonable ideas, one goes ahead, one waits for a business decision that no model can make, and one comes back in a safer form. Someone also asked whether fixed rules could sort the tickets. They could for the few that arrive by web form, where the customer picks a category, so those never go through the AI. The triage pilot would next be written up with the [agent specification template](../governance/agent-spec-template.md), whose own example is a triage workflow of the same shape.

**A fourth idea, with regulated data.** A small clinic proposes that AI summarize patients' visit notes for the doctor. The **affected people** are patients, and **if it goes wrong**, a doctor could act on a summary that dropped an allergy or a dose. The stop check's data question decides first. Health records are *restricted* under the [acceptable-use page](../governance/acceptable-use.md), so the idea is set aside until the data owner names a system allowed to hold them, and the law that applies to health data is checked. If it comes back, the summary goes to the doctor for full review, never into the record on its own.

*Asking what a simpler tool could do, step by step, was informed by Anthropic's [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (December 2026), a vendor's account of its own practice.*
