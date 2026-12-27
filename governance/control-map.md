# Who sets each control: a map for ready-made agents

*Part of the [AI Enablement Toolkit](../README.md).*

When a team builds its own agent, it chooses every control. When it adopts a ready-made one, the vendor has already built most of the agent, and it is easy to assume the vendor has settled the controls too. This page takes the five parts of an agent and shows, for each one, what the vendor fixes, what your organization sets and what is left to the person using it. It then follows one task step by step, with the control at each step and the question to ask the vendor.

> [!IMPORTANT]
> **One product, read on December 24, 2026.** The middle of the map uses Claude Code, Anthropic's coding agent, because its documentation describes these controls publicly. Products change quickly, so check the current documentation before relying on a row. The map has not been tried with a real team.

**Contents:** [What it does not do](#what-it-does-not-do) · [Three people can set a control](#three-people-can-set-a-control) · [The map](#the-map) · [If you build it instead](#if-you-build-it-instead) · [One task, step by step](#one-task-step-by-step) · [How to use it](#how-to-use-it)

## What it does not do

- **It does not recommend a product** or compare several. To map another one, copy the table and fill it in from that vendor's documentation.
- **It does not say which controls you need.** That is in the [agent safety practices](agent-safety-practices.md). This page shows who can put each one in place, and [how tightly to control AI agents](control-approaches.md) helps an organization choose a general approach.
- **It does not prove a control works.** A setting that exists can be off, or can be bypassed. Test it.

## Three people can set a control

| Who | Sets | If they do nothing |
|---|---|---|
| **The vendor** | How the model was trained, the program that runs the agent, and what is on or off when you install it | You get the vendor's defaults |
| **Your organization** | Permissions, connections, blocked actions, records, and what people cannot change | The defaults stay, and each person decides alone |
| **The person using it** | The request, the approvals they give, and any setting left open to them | The agent works with what it has |

**The middle row is where most gaps are.** The vendor's part is done, and people do theirs every day. The organization's part waits until someone is given it.

## The map

The parts are the five from [what an AI agent is made of](agent-safety-practices.md#what-an-ai-agent-is-made-of). Each cell says who can set what.

| Part | The vendor | Your organization | The person |
|---|---|---|---|
| **Model** | Trains it and decides which versions exist | Which model people use | May switch, if allowed |
| **Instructions and goals** | How the product reads instructions | Shared [instruction files](https://code.claude.com/docs/en/memory) with your rules and context | The request, and their own instruction file |
| **Tools and actions** | The built-in tools: files, search, commands, web | [Permission rules](https://code.claude.com/docs/en/permissions) that allow, ask or deny. [Which outside systems](https://code.claude.com/docs/en/managed-mcp) it may connect to | Approves or refuses each action that asks |
| **Memory and state** | How a long session is shortened, and notes the agent keeps for itself, on by default on a person's own computer | Whether those notes are allowed, and what may go in a session | What they paste in, and which notes they delete |
| **Control loop** | The program that [runs the cycle](https://code.claude.com/docs/en/how-claude-code-works) of gathering context, acting and checking | [Checks that run every time](https://code.claude.com/docs/en/hooks-guide) at a fixed point, such as before an action | Interrupts, redirects or stops it |

### Four things the documentation says that people often miss

- **Instructions are not limits.** The vendor describes its instruction files as *"context, not enforced configuration"*. Permission rules are different: the program enforces them, whatever the model decides. A "never" that matters belongs in a rule.
- **Some protections are off until you turn them on.** The isolated environment for commands is one. The vendor also says it is not a security boundary, and recommends a container or a virtual machine to limit what the agent can reach.
- **Central settings can be bypassed on a computer you do not manage.** They run on the person's own machine, and the vendor says so.
- **Records leave the computer only if you send them.** Exporting what the agent did to your own systems [has to be set up](https://code.claude.com/docs/en/monitoring-usage).

## If you build it instead

The more of the agent you build, the more of the vendor's column becomes yours.

| You use | Who runs the loop | What moves to you |
|---|---|---|
| **A ready-made agent** | The vendor's program | Little: the middle column above |
| **A hosted agent service** | The vendor, on its servers or yours | Which tools it has, whose credentials it holds, and where its commands run |
| **A framework or your own code** | You | Everything except the model: limits, checks, records and the stop |

**Ask where the thinking part runs and where the commands run.** Google Cloud [describes three layouts](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents): both in one isolated environment, the two kept apart, or several agents with separate permissions. The first is simpler. The second keeps keys and limits away from code the agent runs. The third lets one agent check another without sharing its access. The article promotes Google's own products, and the distinction holds without them.

## One task, step by step

*Illustrative only. A made-up task, not tied to a product.* An agent reads supplier contracts in a shared folder and updates a shared list with each renewal date.

| Step | What could go wrong | Control, and who sets it | Evidence it worked | Ask the vendor |
|---|---|---|---|---|
| **1. Someone asks for the update** | The request is vague and the agent fills the gap | A shared instruction saying what counts as a renewal date (organization) | The instruction, with its date | Which instructions was it following in this run? |
| **2. It opens the contracts** | It reads folders it does not need | Read access to one folder (organization) | The folder's own access log | Can access be limited to one folder? |
| **3. It reads a contract that contains an instruction** | It obeys the document instead of the person | No way to send anything out during this task (organization) | A planted instruction in a test file is ignored or blocked | What stops it from acting on text it reads? |
| **4. It writes the dates** | It overwrites the wrong rows, or writes a date it guessed | Write access to one column, with the source page beside each date (organization) | The list's change history | Can write access be limited to part of a file? |
| **5. It says it has finished** | It reports success and two rows are missing | A person opens five contracts and compares (person) | The contracts themselves | Does the record show each write, or only the summary? |

**Take the evidence from a place the agent cannot write to.** Its own report says what it believes it did. The folder's log, the list's history and the contracts say what happened.

**Some checks cannot be automated.** A script can confirm that a date was written with a page number beside it. Whether that page really says so takes a person, or at least a second look at the page.

## How to use it

1. **Copy the map** for one agent you already use. Fill the middle column from its settings, and not from memory.
2. **Mark the empty cells.** Each one is a control nobody has set. Decide whether the default is acceptable, and write down who decided.
3. **Walk one real task** through the second table, and stop at the step where you have no evidence.
4. **Send the vendor the questions you could not answer.** Their replies go in the [connector review](connector-review.md) or the [agent specification](agent-spec-template.md).
5. **Look again after each major update,** because defaults change.

*Related wiki concepts:* [Permission Model](https://luispsalas.github.io/applied-ai-concepts/concepts/permission-model-ai.html) · [Audit Trail](https://luispsalas.github.io/applied-ai-concepts/concepts/audit-trail-ai.html) · [AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html)
