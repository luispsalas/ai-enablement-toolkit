# What rules do we really need? Rules from first principles

*Part of the [AI Enablement Toolkit](../README.md).*

Most governance starts from a framework and asks whether you comply with it. This page starts earlier, with seven plain questions about any rule a team lives by, written or not, about AI or not. It gives you a card to fill in for each rule, a one-hour session to sort the ones you have, and a way to notice when a rule has stopped fitting the work.

> [!IMPORTANT]
> **Not yet tried with a real team.** Most of the research behind it studied other settings, such as shared forests and day-care centers. The card and the session are the author's own starting draft.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why ask now](#why-ask-now) · [Seven questions](#seven-questions) · [The rule card](#the-rule-card) · [Keep it moving](#keep-it-moving) · [A one-hour session](#a-one-hour-session) · [Example](#example-a-support-team) · [Where it fits](#where-it-fits) · [Sources](#sources)

## What it does not do

- **It does not let you drop a rule that is not yours.** Some rules come from a law, a contract or another team. You can ask their owner about them, and they stand until the owner changes them.
- **It is not legal or HR advice.** Someone's job, pay or record is never decided with this page.
- **It does not aim for fewer rules.** A team can finish the session with more than it had, if something important was protected by luck.

## Why ask now

A rule fits the work it was written for, and the work is changing. In one US government survey, the share of firms using AI grew by 68% in the year to September 2025, although from a small base ([Federal Reserve, 2026](https://www.federalreserve.gov/econres/notes/feds-notes/monitoring-ai-adoption-in-the-u-s-economy-20260403.html)). When AI takes over a step, budgets shrink or a team is reorganized, the reason behind a rule can disappear while the rule stays. The opposite happens too: a new risk arrives, and no rule mentions it.

## Seven questions

### 1. What is a rule?

A shared understanding of who must, must not or may do something, with a consequence if they do not. That is close to how Elinor Ostrom, who won a Nobel prize for studying how communities govern what they share, described [rules in use](#sources). Two things follow:

- **A rule nobody knows about is only a document.** A habit that everyone follows and defends is a rule, even if nobody ever wrote it down.
- **Not everything called a rule is one.** *Advice* can be set aside for a good reason. A *control* is built into the system, such as a spending limit that nobody can exceed. If it can be ignored and nobody would mind, it is advice, so call it that.

### 2. Why is it needed?

Finish this sentence: *without this rule, ____ would happen to ____.* If nobody can, find out where it came from before you touch it, because it may be there after something that went wrong.

Then ask whether a rule is the right answer. A setting, a clearer form, a short lesson or one person's judgment may do the job with less to remember.

### 3. What does it take to make one?

A name for who decides, and an answer to each line of the [card](#the-rule-card). The line most often left out is time: when the rule starts, and what would make you change it. Ask the people who will live with the rule before it is written. In the groups Ostrom studied that lasted, most of the people affected could take part in changing the rules.

### 4. Who is the arbiter?

Two different people:

- **The owner** says what the rule means in a case it did not foresee.
- **Someone else** hears a disagreement with the owner. They should be easy to reach and quick to answer, or people will settle it by working around the rule.

When two rules collide, the person both owners answer to decides. Until they do, follow the choice that is easier to undo.

### 5. What happens when someone does not follow it?

First find out why. The answer usually says what to fix.

| Why it happened | What to do |
|---|---|
| **They did not know it,** or read it another way | Fix the wording or where it is kept. Nobody is at fault |
| **They could not follow it** and do the work | Fix the rule, or the work. The workaround shows you where |
| **It was a mistake** | Put it right together, without blame. People who expect blame [stop reporting](incident-playbook.md) |
| **They knew, could have followed it, and chose not to** | A conversation the first time. More follows only if it goes on, in steps everyone knew beforehand |
| **They meant to cause harm** | Out of the team's hands. It goes to HR, legal or security the same day |

If someone was seriously harmed, start with the [incident playbook](incident-playbook.md), whatever the reason. An honest mistake with a bad result is still an honest mistake.

Small first steps are what Ostrom found in lasting groups: consequences *"start very low but become stronger if a user repeatedly violates a rule"*. Harsher or more automatic is not always better. When a group of day-care centers began to fine parents who came late, more of them came late, and it stayed that way after the fine was dropped ([Gneezy and Rustichini, 2000](https://doi.org/10.1086/468061)). The authors' explanation is that a penalty can change what people think the rule means. In two studies of employees, people's own reasons for following rules counted for more than rewards and punishments did ([Tyler and Blader, 2005](https://doi.org/10.5465/amj.2005.19573114)).

### 6. How is the decision recorded?

In the same [decision log](operating-model.md#3-what-each-review-checks) as every other decision, on the day it is made: the rule, the reason, who decided, and **what you believed at the time**. That last part is what lets someone reopen the question later without guessing. Write down what you decided against as well.

### 7. What rules do we really need?

The ones that still have an answer to question 2. Give each rule one result:

| Result | When |
|---|---|
| **Keep** | The harm is real, and the rule still prevents it |
| **Change** | The harm is real, and the rule misses it or gets in the way |
| **Merge** | Two rules protect the same thing |
| **Make it a control** | A system could apply it every time, so nobody has to remember |
| **Drop** | The harm is gone, or something else now prevents it. Its owner decides, and you tell everyone who followed it |
| **Missing** | A harm has no rule, or is prevented only because one careful person is there |

## The rule card

One per rule. If a line stays blank, you have found the next thing to talk about.

| Line | Your rule |
|---|---|
| **The rule,** in one sentence: who must, must not or may do what | |
| **What it protects** | |
| **Who decides, and who hears a disagreement** | |
| **What it takes for granted** about how the work is done today | |
| **The sign that this has changed,** and who watches for it | |
| **What happens if it is not followed** | |
| **Starts on, and look again by** | |

## Keep it moving

**A date is not enough.** Some US states make agencies and regulations end on a set date unless they are renewed. Earlier studies found that agencies tended to be renewed out of inertia, while a 2025 study does find economic gains, clearest in one state ([Jones and Quandt, 2025](https://doi.org/10.1007/s11149-025-09498-5)). A date gets a rule looked at. It does not make anyone think.

So give each rule two things: **a sign** that would show it has stopped fitting, and **a latest date** in case nobody sees the sign.

- **Start new rules as trials.** Say what you expect to see and by when. On that date, keeping the rule takes a decision with a reason, as much as dropping it does.
- **When the date passes and nobody decided,** a trial rule ends. If it protects people's safety, money or personal data, it stays, and its owner has to explain the delay.
- **In a hurry,** the owner can set a rule the same day, with a date no more than a month away.
- **When the sign appears,** go back to the last arrangement you trusted while you decide.
- **Do not change rules every week.** If nobody can say which version applies, you have none. Tell people [before it changes](../rollout/office-hours-and-release-briefings.md#release-briefings).

## A one-hour session

For the people who do the work and whoever can decide.

1. **Ten minutes, alone.** Each person writes down five rules they really follow, including unwritten ones, and one they work around. Say first that nobody will be in trouble for the last one, and mean it.
2. **Ten minutes, together.** Group them. The rules only one person listed, and those written two different ways, are the interesting ones.
3. **Twenty-five minutes.** Take the six that cause the most trouble or protect the most. Ask question 2 of each, and give it a result.
4. **Ten minutes.** Fill in a card for one rule that is changing, and ask what is missing.
5. **Five minutes.** Who takes which rule to its owner, and by when.

Do it again when the work changes, such as a new tool, a new team or an incident that no rule foresaw.

## Example: a support team

*Illustrative only. The same made-up company as the other pages' examples. The first and third rules are told in full on other pages, and the rest were invented for this one.*

| Rule | Without it | Result |
|---|---|---|
| An agent checks urgent tickets, and one in ten of the rest, after the AI sorts them | An urgent customer waits in the wrong queue | **Keep.** Card below |
| Copy each ticket's category into the weekly spreadsheet | The monthly report had no figures | **Drop.** The CRM counts them now |
| Only approved AI tools for customer emails | Customers' data sits in accounts the company cannot see | **Keep, and fix why it was not followed** |
| Copy the team lead on replies to angry customers (*unwritten*), and report every complaint the same day | A complaint grows before anyone senior sees it | **Merge** into one written rule |

**The card for the first rule:**

| Line | Their rule |
|---|---|
| **The rule** | An agent checks every ticket marked urgent and one in ten of the others |
| **What it protects** | Customers with an urgent problem |
| **Who decides, and who hears a disagreement** | The service manager. The sponsor |
| **What it takes for granted** | The categories stay the same, and fewer than 5% of tickets need correcting |
| **The sign that this has changed** | More than 5% corrected, or a new category. The service manager compares the figures every week |
| **What happens if it is not followed** | The agent and the team lead look at why. If there was no time for the check, the shift plan changes |
| **Starts on, and look again by** | The end of the pilot. Three months after the rollout |

This rule has already moved. In the [pilot](oversight-levels.md#example-a-customer-service-and-sales-team) every ticket was checked. The results earned a lighter rule. Then a returns queue was added, which was one of the signs on the card, and every ticket was checked again until the new results were in.

**The third rule was being broken.** Some agents used a free chat tool to reword replies. Punishing them would probably have ended the reports and not the habit. When the company asked why, it turned out they did not know that the approved assistant could do it too. The rule was right and the way to follow it was missing, so the answer is to [show them](control-approaches.md#example-a-customer-service-and-sales-team).

## Where it fits

This is the widest of three pages about rules. To check the ordinary rules that one AI idea meets, use the [rules review](../assessment/rules-review.md). To find where your AI policy gives no answer, use the [policy stress test](policy-stress-test.md). Who may decide what is in the [operating model](operating-model.md), and a rule that AI has to follow goes in the [shared context](shared-context.md).

## Sources

1. E. Ostrom, [*Beyond Markets and States: Polycentric Governance of Complex Economic Systems*](https://www.nobelprize.org/uploads/2018/06/ostrom_lecture.pdf), Nobel Prize lecture, December 8, 2009. She studied people sharing forests, fisheries and water, and not office teams. A [review of 91 studies](https://doi.org/10.5751/es-03704-150438) found her principles well supported in that field.
2. U. Gneezy and A. Rustichini, [*A Fine Is a Price*](https://doi.org/10.1086/468061), The Journal of Legal Studies, 2000. Read in summary.
3. T. Tyler and S. Blader, [*Can Businesses Effectively Regulate Employee Conduct?*](https://doi.org/10.5465/amj.2005.19573114), Academy of Management Journal, 2005. Read in summary.
4. T. Jones and R. Quandt, [*An Iridescent Sunset: An Empirical Analysis of Sunset Legislation*](https://doi.org/10.1007/s11149-025-09498-5), Journal of Regulatory Economics, 2025. Read in summary, including what it reports of earlier studies.
5. Federal Reserve Board, [*Monitoring AI Adoption in the U.S. Economy*](https://www.federalreserve.gov/econres/notes/feds-notes/monitoring-ai-adoption-in-the-u-s-economy-20260403.html), FEDS Notes, April 3, 2026. The survey's question changed in late 2025, so later figures do not continue this one.

*Related wiki concepts:* [AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html) · [Accountability](https://luispsalas.github.io/applied-ai-concepts/concepts/accountability-ai-systems.html) · [Persistent Synthesis](https://luispsalas.github.io/applied-ai-concepts/concepts/persistent-synthesis.html) · [Shadow AI](https://luispsalas.github.io/applied-ai-concepts/concepts/shadow-ai.html)
