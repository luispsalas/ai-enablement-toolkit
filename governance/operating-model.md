# AI operating model: one page

*Part of the [AI Enablement Toolkit](../README.md).*

Who decides what about AI tools in a team, how an idea becomes a tool people use, and what gets checked. It fits on one page so a team can agree on it in one meeting and pin it up.

> [!IMPORTANT]
> **Not yet tried with a real team.** Treat it as a starting draft to adapt. A [filled-in example](../examples/operating-model-example.md) shows it in a made-up team of five.

## 1. Roles and decision rights

Each decision has one owner, who decides after consulting others and writes the decision down. Each owner answers to someone who can ask for the evidence and overturn it. The sponsor is a leader who can say yes and no, and the process owner runs the work an AI tool changes. The [role limits](role-limits.md) page has a diagram of all the roles.

| Decision | Owner | Consulted | Answers to |
|---|---|---|---|
| Fund and prioritize AI work | **sponsor** | process owners | leadership |
| Accept an idea for a pilot | **process owner** | enablement, data owner | sponsor |
| What [data](acceptable-use.md) may go into which tool | **data owner** | dev team, sponsor | sponsor |
| Approve a new tool for wider use | **sponsor** | data owner, dev team, process owner | leadership |
| Connect an approved tool to [another system](connector-review.md) | **system owner** | data owner, dev team | sponsor |
| Stop, extend or roll out a pilot | **process owner** | pilot group, enablement | sponsor |
| Pause, limit, restart or retire a live agent | **process owner** | dev team, data owner | sponsor |
| Change or remove a role AI takes over | **sponsor** | HR, process owner | leadership |
| Fix what the diagnosis finds | the **fix owner** (below) | whoever raised it | process owner |

Fix owners follow the [diagnosis sheet](../adoption-kit/diagnosis-sheet.md): a **tool** problem goes to the dev team, a **workflow** problem to the process owner, a **training** problem to enablement, and a **habit** problem to the manager. In a small team one person may hold several roles. Name the role anyway, and make sure nobody approves a tool they built, clears data they asked for, or confirms their own fix.

## 2. The cycle

| Stage | Starts when | What happens | Ends when |
|---|---|---|---|
| **Idea** | Anyone proposes a use for AI | The process owner writes down the problem, who it affects and what success looks like | The [canvas](../assessment/intake-canvas.md) is scored, and the idea accepted or declined |
| **Pilot** | A small group, a start date, a **baseline** and **stop rules** are agreed | The group uses the tool on real work, recorded in the [usage tracker](../adoption-kit/usage-tracker.md) | The pilot's end date, or a stop rule fires |
| **Rollout** | The process owner extends it and the sponsor approves the tool | Access, a short [walkthrough](../rollout/walkthrough.md), and a named person to ask | Most people with access use it when the task comes up |
| **Review** | On the team's review date | [Interviews](../adoption-kit/interview-guide.md) where usage stalls, and one [feedback page](../adoption-kit/feedback-template.md) per issue | Each finding has an owner and a follow-up date |

**Stop rules and the baseline are fixed before a pilot starts**, while nobody has a stake in continuing. The baseline is how the work performs today, recorded in the [value check](../assessment/value-check.md) and not changed afterwards.

**A short route for low-risk ideas.** An idea needs no further review if it uses an approved tool, touches only public or internal data, and has a person [check every output](oversight-levels.md) before use. The process owner logs it with its date and one stop rule, and it can start the same week. Anything else, or any doubt, takes the full route.

**Emergency stop and escalation.** Any tool or agent that acts on its own has a stop that named people can trigger, tried before it goes live (see its [specification](agent-spec-template.md)). Those people can stop it without asking first, and the [incident playbook](incident-playbook.md) says what happens next. Only the process owner can start it again, once the cause is understood and the fix has been tested. The process owner also decides whether it keeps running when its provider changes the model or the terms. When stopping is not your call, send what you saw and what you recommend to the process owner, or to the sponsor if they cannot be reached, and log the decision with its date. Work waiting on it stays on hold, even when nobody answers.

## 3. What each review checks

Pick a cadence and keep it ([`REPORTING.md`](../adoption-kit/REPORTING.md) suggests every two weeks during a rollout, then monthly). Each review checks:

- Adoption for each team and tool, as *n of N* with its source, and stalls by class;
- Open feedback pages by priority, any follow-up past its date, and pilots against their stop rules;
- The [AI and agent inventory](ai-inventory.md): systems found, added or retired, and rows past their review date (enablement keeps the file);
- Warning signs that reached their trigger in a [risk record](risk-record.md), open incidents and near misses, and whether the change each one led to was made;
- Decisions needed, which go into the [leadership brief](../adoption-kit/leadership-brief-template.md) for the sponsor.

Every decision goes into a short log with its date and owner, so a settled question is not reopened. When AI starts to act in a new kind of work, the [policy stress test](policy-stress-test.md) shows whether these rules still give an answer.
