# What each role cannot do

*Part of the [AI Enablement Toolkit](../README.md).*

The [AI operating model one-pager](operating-model.md) says who decides what. This page sets the limits on each role, so that nobody both makes a decision and checks it, and says which roles one person can hold in a small team.

> [!IMPORTANT]
> **Not yet tried with a real team.** Treat it as a starting draft to adapt.

## The limits

| Role | Cannot |
|---|---|
| **Sponsor** | Approve a tool before the data owner has cleared its data, or overturn that decision without logging the reason |
| **Process owner** | Approve a tool for wider use, clear data for it, or change a pilot's baseline or stop rules once it has started |
| **Data owner** | Clear data for a use they asked for themselves, or decide whether a pilot goes ahead |
| **Enablement** | Decide whether a pilot stops or continues, or change another owner's inventory row without asking them |
| **Dev team** | Approve what it built, sign off its own test results, or restart an agent after an emergency stop |
| **Manager** | Use adoption figures or interview answers to judge one person's work |
| **Whoever stops an agent** | Start it again, unless they are also the process owner |

## When one person holds several roles

Some combinations are safe and others remove the check.

- **Fine together:** process owner and manager, or enablement with either of them.
- **Together with care:** sponsor and data owner. Their data decisions then answer to the leadership team, because nobody can review their own.
- **Keep apart:** building a tool and approving it, asking to use data and clearing it, and fixing an agent and confirming that the fix works.

If the team is too small to keep those apart, ask someone outside it to do the check, and log who did.

The [example team](../examples/operating-model-example.md) shows these limits where two people hold most of the roles. To check who answers for one AI system, fill in its [responsibility record](responsibility-record.md). For a deeper check, use the wiki's [accountability checklist](https://luispsalas.github.io/applied-ai-concepts/notes/governance-and-observability.html#accountability-checklist).
