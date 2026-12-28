# Systems review: where AI tools would reach

*Part of the [AI Enablement Toolkit](../README.md).*

A review of the systems an AI tool might read from or act in, such as the CRM, shared drives, email, the finance system and the sign-in service. For each one it records what the system holds, who owns it, whether AI can reach it, and whether the controls governance relies on are there. It then checks whether systems that share information mean the same thing by it. The result tells a team where AI can start soon, where it needs limits first, and where it should stay out.

> [!IMPORTANT]
> **Not yet tried with a real organization.** The worksheet and the example are a starting draft. Adapt the columns to your own systems before anyone relies on the verdicts.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why review the systems](#why-review-the-systems-not-only-the-tools) · [How to run it](#how-to-run-it) · [The worksheet](#the-worksheet) · [Do they mean the same thing?](#do-the-systems-mean-the-same-thing) · [Example](#example-a-customer-service-and-sales-team) · [Sources](#sources)

## What it does not do

- **It does not cover the whole technology stack.** Only systems that hold data or run work an AI tool might touch. Networks, servers and development tools are out unless an AI tool would reach them.
- **It does not list AI tools.** Those go in the [AI and agent inventory](../governance/ai-inventory.md). This page lists the systems they would connect to.
- **It does not approve a connection.** Each one still goes through the [connector review](../governance/connector-review.md). This page shows which connections are worth asking for.
- **It is not a security audit.** It records whether a control exists and who can say so. Whether the control works is a question for the security team.

## Why review the systems, not only the tools

Most of what governance needs happens in the systems, not in the AI tool. Who can see a record is set by the system's access rules. Whether anyone can tell later what happened depends on the system's logs. Whether a vendor's new assistant is on or off is a setting in the system's admin console. A team that reviews only the AI tools finds these gaps one idea at a time, usually in the middle of a pilot.

The same table helps adoption. AI that is already built into a system people use every day can be the quickest place to start, and a system AI cannot reach rules out every idea that depends on it, however good the idea is.

## How to run it

1. **List the systems.** Start from the answers to the [needs assessment's](needs-assessment.md#3-data-and-systems) *Data and systems* questions, then add what IT knows: the list of applications people sign in to, software purchases, and any system named in an idea on the [intake canvas](intake-canvas.md).
2. **Fill one row per system** with its owner. The owner answers for access and settings, and IT can usually answer for logs and sign-in.
3. **Give each row a verdict** from the list below, with the reason in a few words.
4. **Compare what they share.** If an idea needs two or more systems, fill in the [second table](#do-the-systems-mean-the-same-thing) for the information they have in common.
5. **Use it.** The canvas's effort questions read from it, each connection worth asking for goes to the connector review, and rows marked *not yet* become work for their owners. Review the table when a system is added, replaced or gains an AI feature.

## The worksheet

| Column | What goes in it |
|---|---|
| **System** | The name people use for it |
| **Holds or does** | The work it supports and the data in it, in one line |
| **Data classes** | From the [acceptable-use page](../governance/acceptable-use.md#what-data-may-go-in): public, internal, confidential, personal, restricted |
| **Owner** | The named person who decides about access and settings |
| **AI already inside** | Any assistant or AI feature the vendor has built in, and whether it is on |
| **How AI can reach it** | *built-in only*, *connector or API*, *export only* or *none* |
| **Access per person** | Whether each person signs in with their own account, and whether access can be limited to what their role needs |
| **Records** | Whether it logs who did what and when, and how long the log is kept |
| **AI settings** | Whether an administrator can switch AI features off or limit them, and who holds that role |
| **Verdict** | One of the four below, with the reason |

**Verdicts:**

| Verdict | Means |
|---|---|
| **ready** | AI can reach it, and access, records and settings are in place. Ideas that need it can go ahead to the canvas |
| **ready with limits** | Usable for some data or some actions only. Write the limit in the reason, such as *read only* or *no personal data* |
| **not yet** | A control governance relies on is missing, such as shared logins or no log. Name the fix and its owner |
| **keep AI out** | The data or the system's role rules AI out for now, such as restricted data with no cleared use. Record who decided and when to look again |

## Do the systems mean the same thing?

A connection can work perfectly and still pass on a wrong answer. In 1999 NASA lost a spacecraft on its way into orbit around Mars. One program had written its figures in English units, and the people using them took them for metric, as the written specification required ([NASA, 1999](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf)). The file arrived. The numbers in it meant something else.

Business systems do this with ordinary words. *Customer* may be a company in one system and whoever pays the invoice in another. Someone who has used both for years usually allows for the difference. An AI tool that reads both may add them together and write the result with full confidence.

Fill in one row for each thing that two or more systems share and an idea depends on, such as customer, order, active or closed. Three to five rows are enough to start.

| Column | What goes in it |
|---|---|
| **Shared thing** | The word people use for it |
| **What each system means by it** | One line per system, taken from the system or the person who runs it, and not from memory |
| **How records are matched** | The number or code both systems hold. Write *by name* or *nothing* if that is the truth |
| **Which one wins** | The system to believe when they disagree, and for what |
| **Who keeps the definition** | A named person, usually the [data steward](../governance/role-limits.md) |
| **Until it is fixed** | What AI may not do with it |

**Then test it.** Take five real records and look each one up in both systems. NASA's written specification was correct and had not been followed, so a definition on paper does not show that the systems use it.

A mismatch here does not change a system's verdict. It limits the ideas that combine the two. Put the agreed meaning where the AI reads it, in the team's [shared context](../governance/shared-context.md), and give the correction to the owner of the system that has to change.

## Example: a customer service and sales team

*Illustrative only. The same made-up company as the other pages' examples. The systems, settings and owners are invented to show the worksheet in use, and the* Holds or does *column is left out to fit the page.*

| System | Data classes | Owner | AI already inside | How AI can reach it | Access per person | Records | AI settings | Verdict |
|---|---|---|---|---|---|---|---|---|
| CRM (accounts, tickets) | internal, personal | head of operations | reply assistant and ticket triage, on | built-in, connector | own accounts, role-based | every change logged, kept two years | admin can switch features off | **ready** |
| Meeting tool | internal, confidential, personal | sales lead | call summaries, on | built-in, connector | own accounts | meetings logged, transcripts kept 90 days | admin can turn summaries off per team | **ready with limits:** no recording of calls about pay or staff |
| Shared drive | internal, confidential | head of operations | none | connector | team folders shared by link | file access logged | none for AI | **not yet:** replace shared links with named access before any connector |
| Billing system | personal, restricted (payment cards) | finance lead | none | export only | own accounts | logged | none | **keep AI out:** payment data has no cleared use. Review in a year |

**What the example shows:** the CRM is where AI work can start, and it already has two approved assistants (rows A01 and A03 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv)). The shared drive blocks any idea that needs documents until its sharing is fixed. That is work for its owner, and the idea waits for it. The billing system stays out, and the decision has a date, so it gets looked at again.

**What the systems share.** Leadership wants to ask the AI which customers are growing. That would mean using the CRM together with a monthly list of totals per customer from billing, with no card details in it and cleared by the data owner first.

| Shared thing | What each system means by it | How records are matched | Which one wins | Who keeps the definition | Until it is fixed |
|---|---|---|---|---|---|
| **Customer** | *CRM:* a company with an account. *Billing:* whoever pays the invoice | By name, typed by hand | CRM for who the customer is, billing for what they paid | head of operations | No totals per customer that combine the two |
| **Active** | *CRM:* any contact in the last 90 days. *Billing:* an invoice in the last 12 months | Does not apply | Neither. They answer different questions | head of operations | The AI says which meaning it used |
| **Qualified lead** | *CRM:* sales ticks a box. *Marketing's list:* the person filled in a form | Email address | Not agreed yet | sales lead, with marketing | No scoring of leads ([why](intake-canvas.md)) |

Of five customers looked up in both systems, one appeared in billing as three payers. The answer to leadership's question would have shown one growing customer as three small ones. Both systems were right. Adding the CRM's account number to each payer in billing fixes it, and the finance lead took that on.

## Sources

- NASA, [*Mars Climate Orbiter Mishap Investigation Board Phase I Report*](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf), November 10, 1999. The board also lists other causes that contributed.
- European Commission, [*European Interoperability Framework: Implementation Strategy*](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52017DC0134), COM(2017) 134, March 23, 2017, section 3.5 of its second annex. It calls this *semantic interoperability*: *"what is sent is what is understood"*. The framework is for public services.

*Related wiki concepts:* [Operational Readiness](https://luispsalas.github.io/applied-ai-concepts/concepts/operational-readiness-ai.html) · [Permission Model](https://luispsalas.github.io/applied-ai-concepts/concepts/permission-model-ai.html) · [Audit Trail](https://luispsalas.github.io/applied-ai-concepts/concepts/audit-trail-ai.html) · [Data Quality](https://luispsalas.github.io/applied-ai-concepts/concepts/data-quality.html) · [Data Leakage](https://luispsalas.github.io/applied-ai-concepts/concepts/data-leakage-ai-systems.html)
