# How the roles fit together, and what each cannot do

*Part of the [AI Enablement Toolkit](../README.md).*

The [AI operating model one-pager](operating-model.md) says who decides what. This page shows how those roles fit together, sets a limit on each one so that nobody both makes a decision and checks it, and says which roles one person can hold in a small team.

> [!IMPORTANT]
> **Not yet tried with a real team.** Treat it as a starting draft to adapt.

## How they fit together

![Diagram of three layers of roles. The first sets direction: the sponsor, with an optional council that hears conflicts between teams and advises the sponsor. The second decides, each for one part: the process owner, the data owner, the system owner and the manager. The third keeps it working: the data steward, the dev team and enablement. Below them are the people doing the work, with AI tools and agents. An agent can do a task, but it cannot hold a role, and a named person answers for what it does. Direction flows down and problems go up. Beside every layer, partners advise: security, privacy, legal, HR and records.](../assets/role-structure.svg)

- **Direction goes down and problems go up.** A problem goes to the owner of that part first, and to the sponsor when owners disagree. Stopping an agent waits for nobody.
- **Two roles do quiet work that is easy to leave to nobody.** The **data steward** keeps the data's definitions and quality current. The **system owner** runs a system that AI connects to, such as the CRM, and decides [what may connect to it](connector-review.md).
- **A council is optional.** It can help when several teams want the same people or data. It advises the sponsor, because a decision needs one person who answers for it.
- **Partners advise, and the owner decides.** Where a law or your own policy gives one of them the final word, write down on which decisions.

**If your organization already has a data governance program,** these are probably the same jobs under other names. Match them by what the person does, because titles vary.

| Here | Often called | Watch for |
|---|---|---|
| **Sponsor** | Executive sponsor, or a chief data or AI officer | The title matters less than being able to say yes and no |
| **Process owner** | Business owner, AI owner, use-case owner | It is whoever runs the work, even if someone else built the system |
| **Data owner** | Data owner, data sponsor, information owner | |
| **Data steward** | Data steward, data manager | |
| **System owner** | System owner, system administrator, data custodian | *Custodian* has more than one meaning. In the UK government's model it is a technical expert on the system<sup>1</sup>. In New South Wales it is usually a director responsible for the data<sup>2</sup> |
| **Dev team** | Engineers, IT, the vendor | |

## The limits

| Role | Cannot |
|---|---|
| **Sponsor** | Approve a tool before the data owner has cleared its data, or overturn that decision without logging the reason |
| **Process owner** | Approve a tool for wider use, clear data for it, or change a pilot's baseline or stop rules once it has started |
| **Data owner** | Clear data for a use they asked for themselves, or decide whether a pilot goes ahead |
| **System owner** | Connect an AI tool before the data owner has cleared its data, or approve the tool itself |
| **Data steward** | Decide who may use the data or which tool it may go into |
| **Enablement** | Decide whether a pilot stops or continues, or change another owner's inventory row without asking them |
| **Dev team** | Approve what it built, sign off its own test results, or restart an agent after an emergency stop |
| **Manager** | Use adoption figures or interview answers to judge one person's work |
| **Whoever stops an agent** | Start it again, unless they are also the process owner |

## When one person holds several roles

Some combinations are safe and others remove the check.

- **Fine together:** process owner and manager, enablement with either of them, or data steward with the data owner or the process owner.
- **Together with care:** sponsor and data owner. Their data decisions then answer to the leadership team, because nobody can review their own.
- **Keep apart:** building a tool and approving it, asking to use data and clearing it, and fixing an agent and confirming that the fix works.

If the team is too small to keep those apart, ask someone outside it to do the check, and log who did.

The [example team](../examples/operating-model-example.md) shows these limits where two people hold most of the roles. To check who answers for one AI system, fill in its [responsibility record](responsibility-record.md). For a deeper check, use the wiki's [accountability checklist](https://luispsalas.github.io/applied-ai-concepts/notes/governance-and-observability.html#accountability-checklist).

## Sources

1. UK Government, [*Data ownership model*](https://www.gov.uk/government/publications/data-ownership-in-government/data-ownership-model), April 2026. *"Data custodians should be technical SMEs for the system containing their assigned data"* (SMEs are subject matter experts).
2. New South Wales Government, [*NSW Data Governance Toolkit*, "Assigning roles and responsibilities"](https://data.nsw.gov.au/sites/default/files/inline-files/DGT%20-%20Module%206.pdf), version 1.1, February 2021. It describes roles by what they do and not by title, because titles vary between agencies.
