# Shared context kit

*Part of the [AI Enablement Toolkit](../README.md).*

An AI tool answers from what it is given. In a team, that is usually a mix of saved instructions, uploaded documents and whatever each person remembers to type. This kit helps a team keep the lasting part of that material in one place, with an owner, so that everyone's AI tools work from the same current facts. It has a way to sort the material, a page to copy, rules for keeping it true and a test to show whether it works.

> [!IMPORTANT]
> **Not yet tried with a team.** The sorting and the upkeep rules come from how the author maintains context for their own AI tools. Start with one page on one subject and adapt from there.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why it needs an owner](#why-it-needs-an-owner) · [Sort what you have](#1-sort-what-you-have) · [Write the page](#2-write-the-page) · [Keep it true](#3-keep-it-true) · [Test whether it works](#4-test-whether-it-works) · [Example](#example-a-support-team) · [Where it fits](#where-it-fits)

## What it does not do

- **It does not guarantee right answers.** Good context lowers the chance of a wrong answer and does not remove it, so [reviewing the output](../literacy/reviewing-ai-output.md) still applies.
- **It does not make the tool obey.** A rule on the page can still be ignored. For one that matters, repeat it in the request, and have the system block what must never happen ([evidence](agent-safety-practices.md#risk-acknowledgment-and-management)).
- **It does not control access.** Anything in the shared context can appear in an answer to anyone who uses the tool. Who may see what is set in the systems themselves ([systems review](../assessment/systems-review.md)).
- **It does not replace your systems of record.** Prices, balances and customer details stay where they are kept today. The context says where to find them.
- **It is not technical design.** How a tool searches documents or remembers past conversations is for whoever builds it.

## Why it needs an owner

Context goes out of date quietly, and the tool keeps answering with the same confidence. Anthropic's data team described this in its own assistant for business questions. Accuracy on its test questions fell *"from ~95% at launch to ~65% over a month"* while the data behind the instructions kept changing. The team then moved the instructions next to the data definitions, so that one change updates both ([Anthropic, June 2026](https://claude.com/resources/articles/how-anthropic-enables-self-service-data-analytics-with-claude)). These are one company's own figures about its own product, and its data changes daily, so your context may age more slowly. The pattern is the useful part.

The same team let AI write its definitions of business terms and got worse results than with a smaller set curated by people. It now recommends that AI draft the documentation while a person owns each definition.

## 1. Sort what you have

For each fact or rule, ask **who needs it** and **how often it changes**. The answers say where it belongs.

| Kind | Example | Where it goes | Who owns it |
|---|---|---|---|
| **True for everyone** | What the company does, tone of voice, data that may never be used | One short company page, loaded every time | Enablement, with the data owner for the data rules |
| **True for one team** | What its terms mean, its policies, how its process works | One page per team, loaded for that team's work | The process owner |
| **True for one piece of work** | The goal, decisions so far, open questions | A page kept with the work and closed when it ends | Whoever leads the work |
| **True for one person** | Preferred format, writing habits | That person's own settings | That person |
| **Changes daily, or lives in a system** | Prices, stock, a customer's status | Stay in the system. The page says where to look | The system's owner |

**Each fact lives in one place.** When two pages need the same fact, one holds it and the other links to it. Two copies will disagree sooner or later, and the tool has no way to know which one is right.

**Keep the pages loaded every time short.** Models use long inputs less reliably, even when everything fits ([Context Rot](https://luispsalas.github.io/applied-ai-concepts/concepts/context-rot.html)). If a line would not change any answer, take it out.

## 2. Write the page

Copy this for each page. The questions are there because people who know a subject well leave out what seems obvious to them, and the tool rarely asks ([Curse of Knowledge](https://luispsalas.github.io/applied-ai-concepts/concepts/curse-of-knowledge-ai-context.html)).

```
# [Subject]
Owner: [a named person]     Last checked: [date]     Check again by: [date]
Used by: [which AI tools and which people]

Covers: [one sentence]
Does not cover: [what someone might expect to find here, and where it is]

What our words mean
- [Term]: [what it means here, and what it does not mean]

Rules
- [Rule]. Why: [reason]. Source: [the policy or decision it comes from]

Already decided
- [Decision], [date], [who decided]

Where to look for what changes
- [Prices, status, balances]: [system or link]

When this page has no answer
- Say so, and ask [person or channel]
```

A new colleague is a good first reader. If they need to ask what something means, the tool needed it too.

**What never goes in**

- Anything the [acceptable-use page](acceptable-use.md) keeps out of the tool, passwords and keys above all.
- Details about identifiable people, unless the data owner has cleared that use.
- Text from outside, such as a customer's email or a web page, that nobody has read. It can carry instructions the tool may follow ([Prompt Injection](https://luispsalas.github.io/applied-ai-concepts/concepts/prompt-injection.html)).
- Answers written by AI that nobody has checked. Once they are on the page, the tool will treat them as fact.

## 3. Keep it true

| When this happens | Do this |
|---|---|
| **A policy, price rule or process changes** | Whoever makes the change updates the page in the same step. The change is not finished until the page is right. |
| **Someone catches a wrong answer** | Look at the page first. If it was wrong, out of date or silent, fix it there, so nobody has to correct the same answer again. |
| **Something new needs adding** | Read the page, then merge the new line into what is there. If the two disagree, settle it with the owner and keep one. |
| **A new tool or team starts using the page** | Reread all of it. A line that was clear to its first readers may mislead the new ones. |
| **The owner leaves or changes role** | Name the new owner before the old one goes. |
| **The check date arrives** | The owner confirms each line or removes it, then sets the next date. |

**Limit who can edit.** Everyone may suggest a change, and the owner accepts it. Changing the page changes what the tool tells everyone, so keep earlier versions. They are how you find out what the tool was told on the day a wrong answer went out.

## 4. Test whether it works

1. **Write ten questions** the team really asks, with the right answers. Have someone who knows the subject write the answers without using the tool.
2. **Include two the page should not answer.** The right response is to say so. A confident answer to these is the failure to look for.
3. **Ask them without the page, then with it.** If the results are the same, the page is not helping or the tool is not reading it.
4. **Ask them again** after any significant change to the page and when the model behind the tool changes. Record the date and how many of the ten were right.

Ten questions will show a page that is badly wrong. They are too few to measure small improvements.

## Example: a support team

*Illustrative only. The same made-up company as the other examples in the toolkit.*

The reply assistant was telling customers they had 30 days to ask for a refund, after the policy had changed to 14. Agents corrected each draft by hand, and the next draft was wrong again.

**What they found.** The refund window was written in three places: the assistant's saved instructions, an old help article and the policy itself. Only the policy had been updated.

**What they did.** The support team lead became the owner of one page for the team. Its refund line reads *Customers have 14 days to ask for a refund. Why: policy change this autumn. Source: refund policy.* The saved instructions now point to that page, and the help article was withdrawn. Whoever changes the policy next updates the page in the same step.

**How they tested it.** Without the page, the assistant got 5 of the ten questions right. With it, 9. The miss was one of the two questions it should not have answered. It invented a delivery date, so the team added a line saying where delivery dates are kept.

## Where it fits

[Keep one current record](../PRINCIPLES.md#keep-one-current-record) is the principle behind this page. An agent that acts on its own keeps a record of the context behind each action ([agent specification](agent-spec-template.md)), and one person's notes on what worked belong in their [daily record](../literacy/daily-practice.md#what-to-keep-a-record-of). The wiki's [Governance & Observability Notes](https://luispsalas.github.io/applied-ai-concepts/notes/governance-and-observability.html) cover context in larger systems.

*Related wiki concepts:* [Context Engineering](https://luispsalas.github.io/applied-ai-concepts/concepts/context-engineering.html) · [Knowledge Base](https://luispsalas.github.io/applied-ai-concepts/concepts/knowledge-base.html) · [Tacit Knowledge](https://luispsalas.github.io/applied-ai-concepts/concepts/tacit-knowledge.html)
