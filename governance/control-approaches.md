# How tightly to control AI agents

*Part of the [AI Enablement Toolkit](../README.md).*

An organization with several AI agents has to choose a general approach. It can put a checkpoint in front of everything they do, or set limits beforehand and let them work. This page draws both, shows what each one costs, and recommends a mix in which the kind of action decides the control. It is for whoever sets the direction, usually the sponsor with the people responsible for systems and data.

![Diagram of three ways a request from an agent reaches your systems. Tightly controlled: one gateway sees every request, a person approves every change, and people read most of the record. Low-friction: limits are set beforehand, the agent acts at once inside them, and people read alerts and a sample. A mix by risk: the system checks what kind of action it is, so reading and changes that are easy to undo go through limits, actions that are hard to undo or affect people wait for a person, and some are always blocked. The same in all three: the agent has its own account, limits sit outside the model, the agent cannot change its record, and a named person can stop it.](../assets/control-approaches.svg)

> [!IMPORTANT]
> **A model to think with, not yet tried with a real team.** The three approaches are simplified, and they do not describe any real organization. The example company is made up.

**Contents:** [What it does not do](#what-it-does-not-do) · [What each approach gives and costs](#what-each-approach-gives-and-costs) · [The mix: let the kind of action decide](#the-mix-let-the-kind-of-action-decide) · [The same in all three](#the-same-in-all-three) · [An add-on: software that watches the agents](#an-add-on-software-that-watches-the-agents) · [From today to where you want to be](#from-today-to-where-you-want-to-be) · [Example](#example-a-customer-service-and-sales-team) · [Sources](#sources)

## What it does not do

- **It does not set the review for one task.** The [oversight levels](oversight-levels.md) do, with the hours it takes. This page sets the general approach those levels sit in.
- **It does not list every control.** Those are in the [agent safety practices](agent-safety-practices.md), and the [control map](control-map.md) shows who can set each one in a ready-made agent.
- **It is not legal advice.** Where a law or a contract requires a person's approval, that comes first.

## What each approach gives and costs

| | Tightly controlled | Low-friction |
|---|---|---|
| **Who says yes to an action** | A person, each time, before it happens | Whoever set the limits, once, beforehand |
| **What you gain** | One place to see everything, and to stop it | Speed, and people's time for the work that needs them |
| **What it costs** | Waiting, and hours of review for every agent you add | A mistake takes effect before anyone sees it |
| **How it fails** | People approve without looking. If the gateway goes down, everything behind it stops | A limit nobody thought of, or an alert nobody reads |
| **Where it fits** | New agents with no record yet, and actions that cannot be undone | Work that is easy to undo, on data cleared for it, with a measured record |

**More approval is not always more safety.** NIST, the US standards institute, warns of *"consent fatigue"*, when requests come so often that people approve out of habit. Anthropic studied how people use its own coding agent. New users let it run without approving each step in about 20% of sessions, and experienced users in more than 40%. The experienced users also interrupted it more often, in about 9% of turns against 5%. That is one product, measured by the company that sells it, but it shows that watching and stepping in is also a form of control.

**One gateway is also one thing that can break.** NIST's guidance on zero trust, an approach to security that checks every request, says that losing the central component could stop a whole organization from working. If you use one, decide beforehand what agents do when it is down. The safe answer is that they wait.

## The mix: let the kind of action decide

Singapore's framework for AI agents includes the case of a coding agent whose default permissions depend on the project: looser for a prototype, stricter where it could reach sensitive data or live systems. The table applies the same idea to each action.

| Kind of action | Examples | Control |
|---|---|---|
| **Look something up** | Read a ticket, search a folder | Limits: only the places it needs, with data the data owner has cleared |
| **Change something easy to undo** | Move a ticket, label a file | Limits, with people checking a sample and an alert when something looks wrong |
| **Do something hard to undo, or that affects people** | Write to a customer, spend money, change access or someone's record | A named person approves each one |
| **Never** | Delete the backups, change its own permissions | Blocked in the system, so nobody can approve it by mistake |

- **When you are not sure of the kind,** use the stricter row.
- **A new agent starts with a person approving every change.** It earns the lighter rows with a measured record, under the rules for [moving between levels](oversight-levels.md#moving-between-levels).
- **Look at the steps together.** Two harmless actions can add up to a serious one, such as reading customer records and then posting to a website.
- **The system sorts the actions, never the agent.** An agent that decides which of its actions are risky can be talked out of it by a text it reads.

## The same in all three

Lighter control is only reasonable when these four are in place. If one is missing, fix it before you choose an approach.

1. **Each agent has its own account,** recorded in one list, so you can tell what it did and switch it off. The [inventory](ai-inventory.md) is that list.
2. **Limits sit outside the model.** NIST asks for the part that decides what an agent *tries* to do to be separate from the part that decides what it *may* do, and adds: *"Guardrails alone are insufficient."* An instruction in a prompt is a request. A permission in the system is a limit.
3. **The agent cannot change its own record.** The log is kept somewhere the agent has no access to.
4. **A named person can stop it,** and has tried it. The [incident playbook](incident-playbook.md) says how to practice.

## An add-on: software that watches the agents

With many agents, nobody can read every record. A separate program can read them and pass people only what looks wrong. It works with any of the three approaches, and it never replaces a person's approval for actions that are hard to undo.

- **It has its own account,** separate from the agents it watches, and reads the systems' own logs. The agents' reports are not evidence.
- **It takes no instructions from the agents,** and treats whatever they write as data.
- **It starts with fixed rules,** such as a count, a limit or an empty queue. If a second AI also judges, it can make mistakes of its own.
- **It can pause an agent.** It cannot approve, delete or widen access.
- **People test it.** Cause a harmless problem on purpose and see whether it arrives. Read a sample of what it did *not* flag as well.

If nobody has time to answer what it flags, it adds nothing. Count those hours along with the [others](oversight-levels.md#do-the-reviewers-have-the-hours).

## From today to where you want to be

Fill in one row for each kind of action your agents take. Write what really happens today, from the settings and the logs, and not what the policy says.

| Kind of action | Today | Where we want to be | What is missing | First step, who and by when |
|---|---|---|---|---|
| Look something up | | | | |
| Change something easy to undo | | | | |
| Hard to undo, or affects people | | | | |
| Never | | | | |
| **Outside any control** | | | | |

**Start with the last row.** An agent or a tool nobody approved has no control at all, so making the approved ones stricter does not help there. Then take the actions that are hard to undo. Loosen something only after both are settled.

The sponsor approves the result, and it goes in the [decision log](operating-model.md) with a date to look again.

## Example: a customer service and sales team

*Illustrative only. The same made-up company as the other examples. The systems are the rows of its [inventory](ai-inventory.md#example-a-customer-service-and-sales-team).*

| Kind of action | Today | Where we want to be | What is missing | First step, who and by when |
|---|---|---|---|---|
| Change something easy to undo | Ticket triage moves tickets. Agents check urgent ones and one in ten of the rest, and an alert warns if the urgent queue is empty | The same | Nothing | Read the results at the January review, service manager |
| Hard to undo, or affects people | An account manager approves every retention offer | The same. Money stays with a person | Nothing in the approval itself | Keep it when the pilot grows, account management lead |
| Never | The offer agent is told not to send anything itself | It has no way to send | The limit is only an instruction | Remove its access to outgoing email, CRM administrator, before the pilot grows |
| **Outside any control** | Some agents reword replies in a free chat tool, on personal accounts | They use the approved reply assistant | Knowing that it can do this too | Show it at the next office hours, service manager, before the January review |

**What the example shows.** The company was already using a mix without having called it one. Two of the four rows needed no change, and neither of the others called for more approvals. One needed a limit moved out of the instructions and into the system. The other needed people to know what the approved tool could already do.

## Sources

- National Institute of Standards and Technology (NIST), [*Design Tenets for Agent Identity Management Systems*](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems), October 27, 2026. An initial proposal on NIST's blog, not a standard. It also asks for monitoring and for a record kept apart from the agent.
- NIST, [*Zero Trust Architecture*](https://doi.org/10.6028/NIST.SP.800-207), SP 800-207, August 2020, section 5.2.
- Infocomm Media Development Authority, Singapore, [*Model AI Governance Framework for Agentic AI*](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf), version 1.5, May 20, 2026. It also asks for agent identities to be issued and tracked in one place.
- Anthropic, [*Measuring AI agent autonomy in practice*](https://www.anthropic.com/research/measuring-agent-autonomy), February 18, 2026.

The three approaches, the table of actions and the rules for the watching software are this toolkit's own.

*Related wiki concepts:* [Permission Model](https://luispsalas.github.io/applied-ai-concepts/concepts/permission-model-ai.html) · [Human-in-the-Loop](https://luispsalas.github.io/applied-ai-concepts/concepts/human-in-the-loop.html) · [Scalable Oversight](https://luispsalas.github.io/applied-ai-concepts/concepts/scalable-oversight.html) · [Audit Trail](https://luispsalas.github.io/applied-ai-concepts/concepts/audit-trail-ai.html)
