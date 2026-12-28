# Connector review: before an AI tool reaches another system

*Part of the [AI Enablement Toolkit](../README.md).*

A connector lets an AI tool read from or act in another system: a CRM, a shared drive, email, a database. It may be an MCP server, an integration built into the product, a plugin or a browser extension. Each one opens a new path into that system, often with more access than the person who switched it on realizes. This page is the review to run before a connector is turned on, and the record to keep for each one.

> [!IMPORTANT]
> **Not yet tried with a real team.** The questions and the example are a starting draft. Adapt them to your organization's own systems and approval route before anyone relies on them.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why connectors need their own review](#why-connectors-need-their-own-review) · [The review](#the-review) · [Record it in the inventory](#record-it-in-the-inventory) · [Review it again when](#review-it-again-when) · [Example](#example-call-summaries-into-the-crm)

## What it does not do

- **It is not a technical security test.** Code review and testing a connector against attack are work for a security team. This page collects what a business owner, a data owner and the owner of the target system need to decide.
- **It does not build or configure connectors.** It decides whether one should be switched on, and on what terms.
- **It does not approve the AI tool itself.** The [operating model](operating-model.md) gives that decision to the sponsor. This page starts once the tool is approved, with its [provider reviewed](provider-assurance.md).
- **It does not find connections already in use.** The inventory's [finding what is already in use](ai-inventory.md#who-keeps-it) covers that. Run this review on each connection it turns up.

## Why connectors need their own review

The Model Context Protocol (MCP), an open standard for connectors, states that it cannot enforce its own security principles: *"MCP itself cannot enforce these security principles at the protocol level"* ([MCP specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)). Its principles include asking the person's consent before data is shared or a tool is used, but whether that happens depends on the product. The same specification makes authorization optional, and notes that a connector installed on a computer runs with the same privileges as the AI application that started it ([security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)). A connector can also change the list of actions it offers while it is connected ([tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#list-changed-notification)). So the limits have to live in your own settings, permissions and approvals, and someone has to check them before the connector is on.

## The review

Answer every question before the connector is switched on. A blank answer means the connector waits.

| Question | A good answer | Who answers |
|---|---|---|
| **1. What does it reach, and what can it do there?** | The system and each action it can take: read, create, change, send, delete. Only the actions the task needs are switched on, and an action added later stays off until someone reviews it | whoever requests it, checked by the owner of the target system |
| **2. What data comes back into the AI tool?** | The data classes from the [acceptable-use page](acceptable-use.md#what-data-may-go-in). Confidential and personal data need the data owner's clearance for this use | data owner |
| **3. Whose access does it use?** | An account of its own, or the person's own access narrowed to the task. Never an administrator account or a shared login | owner of the target system |
| **4. When does the access end?** | An expiry or review date, and how to revoke it in one step | owner of the target system |
| **5. Who wrote it, and where does it run?** | The supplier or project behind it, how it is updated, and whether it runs on someone's computer or on the supplier's servers. Check it as you would any software supplier ([agent safety practices](agent-safety-practices.md#security)) | whoever requests it |
| **6. Does a person confirm before it acts?** | Every action that changes, sends or deletes asks first, and shows the person what it is about to send. Reading may run without asking | owner of the target system |
| **7. Does it read outside content?** | Emails, web pages, shared documents and other tools' replies are untrusted, because they can carry instructions meant to steer the AI. If the tool can also read private data and send data out, a person approves each outbound step and sees where the data is going and where that address came from ([why](agent-safety-practices.md#check-each-action-before-it-runs)) | whoever requests it |
| **8. What is recorded?** | Each call logged with who, what and when, where the log is kept, and who reads it | owner of the target system |
| **9. What else relies on this, and who hears before it changes?** | The fields it reads and writes, what else uses them (reports, other tools, agents), and a named person who is told before a field, a definition or the system changes | owner of the target system |

**Why question 9.** A connection can stop being right without stopping. If the CRM starts using *closed* for something new, the connector keeps reading it and nobody sees an error. It goes the other way too: engineers at Google described systems *"silently using the output"* of a machine learning model without its owners knowing, so that improving the model could break them ([Sculley et al., 2015](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf)). When two systems use the same word, the [systems review](../assessment/systems-review.md#do-the-systems-mean-the-same-thing) checks that they mean the same thing.

The owner of the target system decides, once the data owner has cleared the data. Record the decision, with its date, in the operating model's [decision log](operating-model.md#3-what-each-review-checks). The outcome is one of three: switch it on as asked, switch it on with fewer actions or less data, or decline it with a permitted way to do the work. A "no" with no alternative sends people looking for one nobody can see.

## Record it in the inventory

Add each approved connection to the `connections` column of the AI tool's row in the [AI and agent inventory](ai-inventory.md), with what it may do there, for example `CRM (reads account names, writes call summaries)`. Put the connector's expiry in the row's `review_date` if it comes sooner. A connector used by an agent also belongs in section 3 of its [specification](agent-spec-template.md).

## Review it again when

- the connector is updated and offers new actions or asks for wider access;
- the connected system changes a field or a definition that the connector uses;
- the supplier changes its terms, or the AI tool's provider changes the model behind it;
- its expiry or review date arrives;
- the decision log shows the same question about it coming up again.

## Example: call summaries into the CRM

*Illustrative only. The same made-up company as the other pages' examples. The call summary assistant is row A02 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv).*

The sales lead asks to connect the call summary assistant to the CRM, so each summary lands on the right account without copying and pasting.

| Question | Answer |
|---|---|
| 1. Reach and actions | The CRM. Asked for: read accounts, write notes. Offered by default and switched off: create and delete accounts, send email |
| 2. Data back into the tool | Account names and contact names (internal, personal). Cleared by the data owner for this use, names only |
| 3. Whose access | Each salesperson's own CRM access, limited to their accounts |
| 4. When it ends | Review in six months. It can be revoked from the CRM's admin settings in one step |
| 5. Supplier and where it runs | The meeting tool's provider, on its servers, updated by the provider. Its terms were read at approval |
| 6. Confirmation | Each summary is shown to the salesperson, who saves it to the account |
| 7. Outside content | Call transcripts include what customers say, so they count as outside content. The connector can only write notes, so it cannot send anything out |
| 8. Records | The CRM logs every note with its author and time. The sales lead reviews a sample each month |
| 9. What relies on it | It writes to the notes field, which account managers read before a renewal call. The head of operations tells the sales lead before that field changes |

**Decision:** the head of operations, who owns the CRM, switched it on with fewer actions than asked and logged the decision. Row A02 of the inventory would then list `CRM (reads account and contact names, writes call notes)` under `connections`.

*Related wiki concepts:* [Tool Use](https://luispsalas.github.io/applied-ai-concepts/concepts/tool-use.html) · [Permission Model](https://luispsalas.github.io/applied-ai-concepts/concepts/permission-model-ai.html) · [Prompt Injection](https://luispsalas.github.io/applied-ai-concepts/concepts/prompt-injection.html) · [Supply Chain Risk](https://luispsalas.github.io/applied-ai-concepts/concepts/supply-chain-risk-ai.html)
