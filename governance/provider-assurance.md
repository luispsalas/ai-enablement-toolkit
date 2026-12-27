# Provider assurance review

*Part of the [AI Enablement Toolkit](../README.md).*

Before an AI tool holds your data, someone should find out how its provider looks after it, and how anyone would know. Providers answer with reports and certificates that few people outside security ever open. This page says how deep to look, what to ask for, how to read what comes back and what to do when nothing does.

> [!IMPORTANT]
> **Not yet tried with a real provider.** The questions and the example are a starting draft. The descriptions of each report and certificate come from the organizations that publish them, read on December 25, 2026.

**Contents:** [What it does not do](#what-it-does-not-do) · [How deep to look](#1-how-deep-to-look) · [Who does what](#2-who-does-what) · [What to ask for](#3-what-to-ask-for) · [Reading what comes back](#4-reading-what-comes-back) · [The data terms](#5-the-data-terms) · [When there is no report](#6-when-there-is-no-report) · [Record the result](#7-record-the-result) · [Example](#example-the-call-summary-assistant) · [Sources](#sources)

## What it does not do

- **It does not prove a provider is safe.** A report describes some controls over some period. A provider with a good report can still have a breach.
- **It does not test the tool.** Whether it works for the task is the [tool scorecard's](../assessment/tool-scorecard.md) question, and one connection to another system has its own [review](connector-review.md).
- **It is not legal advice.** A contract that covers personal data needs a lawyer, and health, payment card and government work add requirements this page leaves out.
- **It does not help you earn a certificate** for your own organization.

## 1. How deep to look

Start from the most sensitive data the tool will hold, using the classes on the [acceptable-use page](acceptable-use.md#what-data-may-go-in).

| Most sensitive data | Depth | What it takes |
|---|---|---|
| Public | **Short** | Read the data terms (section 5) |
| Internal | **Standard** | The same, and ask for a report or certificate. Check its dates and what it covers |
| Confidential or personal | **Full** | The same, and read the whole report. The data owner clears the terms before any data goes in |

**Go one step deeper if the tool connects to another system or acts on its own.** Restricted data has no row, because it does not go into these tools.

One review can serve several tools from the same provider, if the report covers each of them.

## 2. Who does what

| Step | Who |
|---|---|
| Collect the documents and keep them | Whoever owns the relationship with the provider |
| Read the reports and certificates | IT or security, or an outside adviser if you have neither |
| Clear the data terms | Data owner |
| Approve the tool | Sponsor, as in the [operating model](operating-model.md#1-roles-and-decision-rights) |

One person may do two of these in a small team. Whoever asked for the tool does not clear its data ([role limits](role-limits.md#when-one-person-holds-several-roles)).

## 3. What to ask for

Copy this, and take out the lines your depth does not need:

> We are considering *[tool]* for *[task]*. It would hold *[kinds of data]*. Please send us:
>
> 1. Your latest SOC 2 report, and whether it is type 1 or type 2. We can sign a confidentiality agreement.
> 2. Any ISO/IEC 27001 or ISO/IEC 42001 certificate, with its scope and the body that issued it.
> 3. Your data processing agreement and the list of other companies that would handle our data, including whoever supplies the AI model.
> 4. Whether these documents cover *[tool]* and its AI features. If they do not, what does?

The last question matters most for AI. A feature added after a report was written is not in it.

## 4. Reading what comes back

### A SOC 2 report

An independent accountant's opinion on the controls a provider describes. It is a long document, and it is not a pass or a certificate. Look for these in order:

| Look for | Why |
|---|---|
| **Type 1 or type 2** | Type 1 looks at how controls were designed at a point in time. Type 2 also tests whether they worked over a period, and lists the tests and results ([AICPA guide](https://catalogimages.wiley.com/images/db/pdf/9781945498602.excerpt.pdf), 1.05 and table 1-1). Prefer type 2 |
| **The dates** | Nothing after the last day of the period was examined |
| **The system described** | It should name the product you are buying, and its AI features |
| **Which categories** | The provider chooses among security, availability, processing integrity, confidentiality and privacy (1.31). If you will send personal data and privacy is missing, the contract has to carry more |
| **The opinion, then the exceptions** | Read the auditor's conclusion first, then every test that found a problem and what the provider said about it |
| **Companies left out** | A provider may leave another company's controls out of its report (1.08). The company behind the AI model or the hosting may be one of them. Ask for its report too |
| **What it expects of you** | The report can list controls the customer has to run, such as removing the accounts of people who leave. If nobody on your side does them, the protection has a hole |

**Check that it was written for this provider.** In 2026 the AICPA, which sets the rules for these reports, [alerted its reviewers](https://www.journalofaccountancy.com/issues/2026/may/aicpa-guides-peer-reviewers-to-address-soc-2-risks/) to the risk of firms issuing identical reports, with the same tests and sample sizes for different clients. A report that never mentions what the product does is a reason to ask who the auditor is and how the work was done.

**A SOC 3 report** is the public version. It leaves out the tests and their results (1.56), so it supports a standard review and not a full one.

### An ISO certificate

| Certificate | What it is about |
|---|---|
| [ISO/IEC 27001](https://www.iso.org/standard/27001) | How the organization manages information security |
| [ISO/IEC 42001](https://www.iso.org/standard/42001) | How the organization manages its AI work |

Both certify a way of managing, and neither one tests a product. ISO says that 42001 offers a way to manage AI risks across an organization rather than *"looking at the details of specific AI applications"*. It does not tell you that a tool's answers are right.

- **Read the scope.** A certificate can cover one office or one service. Look for the one you will use.
- **See who issued it.** ISO [does not issue certificates](https://www.iso.org/certification.html). Independent bodies do, and an accredited one has had its own competence checked. Accreditation is not compulsory, so its absence is a question to ask and not proof of a problem.
- **Confirm it is still valid,** in the [IAF CertSearch](https://www.iafcertsearch.org/) database or with the body that issued it.

### What is changing

The AICPA [proposed new SOC 2 criteria](https://www.aicpa-cima.com/resources/download/aicpa-exposure-drafts-proposed-2027-soc-2-trust-services-criteria-and-description-criteria) in November 2026. It is also [developing a review](https://www.journalofaccountancy.com/news/2026/oct/aicpa-partners-on-new-offering-that-assures-ai-systems-and-agents/) that adds tests of how AI agents behave to a SOC 2 report, with a full launch expected in early 2027. Neither had settled when this page was written.

## 5. The data terms

Reports and certificates may not answer these. Find each answer in the contract or the data processing agreement, because a web page or a sales email can change without telling you.

| Question | A good answer |
|---|---|
| **Is our data used to train models?** | No, or only if you turn it on, and it covers what people type, the files they add and the answers they get |
| **How long is it kept?** | A number of days, for the content and for the logs, and who can read them |
| **Who else receives it?** | A named list, with notice before a company is added and a way to object |
| **Where is it stored and processed?** | Named countries |
| **What happens when we leave?** | Your data is returned or deleted by a date, copies included |
| **When will you tell us about a breach?** | A number of hours or days, and who gets the call |
| **When will you tell us the model changed?** | Before it happens, so you can run your [ten cases](../assessment/tool-scorecard.md#2-run-the-cases) again |

Where the EU's data protection law applies, some of these are duties. A provider handling personal data for you needs a binding contract and your authorization before it brings in another company, and has to delete or return the data at the end, as you choose ([GDPR, Article 28](https://eur-lex.europa.eu/eli/reg/2016/679/oj)). Other countries have their own rules.

## 6. When there is no report

Many small and new providers have none, and some will not share theirs. **Limit the data instead of giving up on the tool:**

- It may be approved for public or internal data, with the missing evidence written down and a review date.
- Confidential and personal data wait until there is independent evidence.
- A questionnaire the provider fills in helps you ask better questions. It is still the provider describing itself, so it does not lift the limit.

## 7. Record the result

Put one value in the `assurance` column of the [AI and agent inventory](ai-inventory.md#columns), and the reason in the [decision log](operating-model.md#3-what-each-review-checks).

| Value | Meaning |
|---|---|
| `checked` | Reviewed at the depth its data needs, with nothing left open |
| `checked with gaps` | Reviewed, and something is missing or still to be done. The log says what, who has it and what data is held back until then |
| `not checked` | Nobody has looked. An honest entry, and a reason to look |

**Look again** when the contract renews, when a report or certificate runs out, when the provider has a breach or changes its terms, or when the tool starts to hold more sensitive data. Use the earliest date you know as the row's `review_date`.

## Example: the call summary assistant

*Illustrative only. The same made-up company as the other pages' examples. The tool is row A02 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv), and everything about its provider is invented.*

**Depth: full.** Sales calls hold confidential and personal data.

| What they found | What they did |
|---|---|
| A SOC 2 type 2 report covering January to June 2026. It describes the meeting tool and names the summary feature | Accepted, and noted that nothing after June was examined |
| The company that supplies the AI model is left out of the report | Asked for that company's own report, and read it |
| Two of the tests found accounts that were removed late. The provider explained the fix | Logged it, to look for in the next report |
| The report expects customers to remove the accounts of people who leave | Nobody was doing it. **This is the gap** |
| The contract says calls are not used for training, and are deleted 30 days after the contract ends | The data owner cleared the terms |

**Result:** `checked with gaps`. The sponsor approved the tool. The sales lead has until the review date, December 1, to have IT remove leavers' accounts within a day. The provider had done its part, and the hole was on the company's own side.

## Sources

1. AICPA, [*SOC 2 Reporting on an Examination of Controls at a Service Organization*](https://catalogimages.wiley.com/images/db/pdf/9781945498602.excerpt.pdf), 2018, chapter 1, the publisher's free excerpt. The paragraph numbers above refer to it. Later editions are for sale.
2. T. Kindem, [*AICPA guides peer reviewers to address SOC 2 risks*](https://www.journalofaccountancy.com/issues/2026/may/aicpa-guides-peer-reviewers-to-address-soc-2-risks/), Journal of Accountancy, May 14, 2026. The AICPA's own magazine.
3. ISO, pages on [ISO/IEC 27001:2022](https://www.iso.org/standard/27001), [ISO/IEC 42001:2023](https://www.iso.org/standard/42001) and [certification](https://www.iso.org/certification.html). Read in copies the Internet Archive saved in December 2026. The standards themselves are for sale and were not read.
4. European Union, [Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Article 28.

*Related wiki concepts:* [Supply Chain Risk](https://luispsalas.github.io/applied-ai-concepts/concepts/supply-chain-risk-ai.html) · [Third-Party Audit](https://luispsalas.github.io/applied-ai-concepts/concepts/third-party-audit.html) · [AI Management System (ISO 42001)](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-management-system-iso-42001.html) · [Data Minimization](https://luispsalas.github.io/applied-ai-concepts/concepts/data-minimization.html)
