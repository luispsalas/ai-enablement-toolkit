# How the toolkit fits together

*Part of the [AI Enablement Toolkit](README.md).*

The README lists the pages by type. This one puts them in the order you would use them: the stages a single use of AI goes through, which page helps at each one, and what that page hands to the next. It ends by following one case the whole way.

![Diagram of six stages in a loop. One, idea: needs assessment, intake canvas, systems review and running the sessions. Two, limits: oversight levels, tool scorecard, provider assurance, connector review, agent specification, who sets each control, risk record and who answers for it. Three, pilot: value check, rules review, readiness check and usage tracker. Four, rollout: readiness check again, change pack, walkthrough, training check and office hours. Five, review: value check again, adoption review kit, usage-log guide, status report and brief, and incident playbook. Six, change or retire: release briefings, policy stress test, keep, practice or hand over, and retiring the inventory row. A changed use goes back to stage one as a new idea. At every stage: the operating model, role limits and how tightly to control agents, acceptable use, the inventory, the safety practices, rules from first principles, the shared context kit and the literacy pages. Yellow numbers mark a first route: needs assessment, intake canvas, operating model, oversight levels and value check.](assets/toolkit-map.svg)

> [!IMPORTANT]
> **Nobody has used the whole toolkit from start to finish.** The order comes from how the pages refer to each other, and from one made-up case. The adoption review kit has been tried with one person ([the trial](examples/trial-n1/)), and most other pages have not been tried with a team.

**Contents:** [New here? Start with five pages](#new-here-start-with-five-pages) · [Stage by stage](#stage-by-stage) · [One case, the whole way](#one-case-the-whole-way) · [Keeping the map true](#keeping-the-map-true)

## New here? Start with five pages

Each one leaves you with something useful, so you can stop after any of them.

| | Page | You leave with | If you stop here |
|---|---|---|---|
| **1** | [Needs assessment](assessment/needs-assessment.md) | A goal, a few ideas, and how the work performs today | You know what the problem is, with figures |
| **2** | [Intake canvas](assessment/intake-canvas.md) | A decision for each idea, with its reason | You have dropped the weak ideas before spending on them |
| **3** | [Operating model](governance/operating-model.md) | A name beside each decision | Everyone knows who can say yes, and who can say stop |
| **4** | [Oversight levels](governance/oversight-levels.md) | How much a person checks, and the hours it takes | You know whether you have the people to run it |
| **5** | [Value check](assessment/value-check.md) | What will count as success, written before the pilot | You can tell later whether it worked |

Then run the pilot, and use the rest of the map when you need it. A low-risk idea can take the operating model's [short route](governance/operating-model.md#2-the-cycle) and skip most of it.

**Practice first, without a real case.** Read the needs assessment's [example](assessment/needs-assessment.md#example-a-customer-service-and-sales-team). Then fill in a canvas card for its second idea, ranking sales leads, and decide what happens to it. Compare yours with the [finished card](assessment/intake-canvas.md#example-three-ideas-from-a-customer-service-and-sales-team). If you scored it, look at the stop check again.

## Stage by stage

Move on when the last line of each stage is true, and someone who was not involved could confirm it.

### 1. Idea

| Page | What it hands on |
|---|---|
| [Needs assessment](assessment/needs-assessment.md) | Ideas for the canvas, and starting figures for the value check |
| [Systems review](assessment/systems-review.md) | Which systems AI can reach, for the canvas's effort score |
| [Intake canvas](assessment/intake-canvas.md) | One decision per idea, and the risk facts for the oversight level |
| [Running the sessions](assessment/running-the-sessions.md) | Notes for whoever leads the meetings |

**Move on when** the idea has a process owner, passes the stop check, and its decision is in the log with a date.

### 2. Limits

Use the lines that fit. A tool people use directly needs fewer than an agent.

| Page | Use it when | What it hands on |
|---|---|---|
| [Tool scorecard](assessment/tool-scorecard.md) | You would buy or approve a tool | Whether it works on your own cases, and what it is bad at |
| [Provider assurance](governance/provider-assurance.md) | The tool will hold your data | What data it may hold, and a value for the inventory |
| [Connector review](governance/connector-review.md) | It reaches another system | What it may do there, and when the access ends |
| [Agent specification](governance/agent-spec-template.md) | It acts on its own | What the builders build, and what it may never do |
| [Who sets each control](governance/control-map.md) | The agent is ready-made | Which settings are still nobody's job |
| [Oversight levels](governance/oversight-levels.md) | Always | How much a person checks, and the hours to set aside |
| [Risk record](governance/risk-record.md) | It acts on its own, or a mistake could go unnoticed | The warning signs to watch, and what each one leads to |
| [Who answers for it](governance/responsibility-record.md) | It acts on its own, or several people share it | A name for each question, and who stands in |

**Move on when** the data owner has cleared the data, the oversight level is written down, and a named person can stop it.

### 3. Pilot

| Page | What it hands on |
|---|---|
| [Value check](assessment/value-check.md) | The measures and thresholds, fixed before the start, and the result at the end |
| [Rules review](assessment/rules-review.md) | Which ordinary rules need new words before AI does a step, sent to their owners |
| [Readiness check](assessment/readiness-check.md) | A start date, a smaller start, or what to fix first |
| [Usage tracker](adoption-kit/usage-tracker.md) | Who really used it, so a poor result can be read correctly |

**Move on when** the result has been compared with the threshold you wrote beforehand, and the decision is in the log.

### 4. Rollout

| Page | What it hands on |
|---|---|
| [Readiness check](assessment/readiness-check.md), again | What two volunteers managed and a whole team may not |
| [Change pack](rollout/change-pack.md) | The announcement, and a note for each group |
| [Walkthrough](rollout/walkthrough.md) | A first use, and a card people keep |
| [Training check](literacy/training-check.md) | Whether people can now do it, and who is prepared for which responsibility |
| [Office hours](rollout/office-hours-and-release-briefings.md) | A log of questions, which shows where people get stuck |

**Move on when** most people with access use it when the task comes up.

### 5. Review

| Page | What it hands on |
|---|---|
| [Adoption review kit](adoption-kit/) | Why people stopped, and who can fix it |
| [Usage-log guide](adoption-kit/usage-log-guide.md) | Tracker figures taken from the tool's own records |
| [Structured reporting](adoption-kit/REPORTING.md) and the [report generator](tools/build_reports.py) | A status report, and a one-page brief for the sponsor |
| [Value check](assessment/value-check.md), again | Whether the gain is still there with the whole group |
| [Incident playbook](governance/incident-playbook.md) | What went wrong, and the one thing that changed because of it |

**Stay here** for as long as the tool is in use. Each finding has an owner and a follow-up date.

### 6. Change or retire

| Page | Use it when |
|---|---|
| [Release briefings](rollout/office-hours-and-release-briefings.md#release-briefings) | Something people will notice is about to change |
| [Policy stress test](governance/policy-stress-test.md) | AI starts to act in a new kind of work |
| [Keep, practice or hand over](literacy/keep-practice-hand-over.md) | A new model arrives, or a role is about to change |
| [Inventory: retiring a system](governance/ai-inventory.md#retiring-a-system) | It meets the retirement criteria you wrote at the start |

**A changed use is a new idea.** New data, new users or a new action goes back to stage 1 with its own card, and its oversight gets stricter until there are results.

### At every stage

- **Who decides:** the [operating model](governance/operating-model.md), a diagram of [how the roles fit together](governance/role-limits.md) with the limits on each, and a filled-in [example team](examples/operating-model-example.md). Once you have several agents, [how tightly to control them](governance/control-approaches.md) sets the general approach.
- **The rules and the list:** [rules from first principles](governance/rules-from-first-principles.md), for any rule the team follows, then [acceptable use](governance/acceptable-use.md), the [AI and agent inventory](governance/ai-inventory.md) and the [agent safety practices](governance/agent-safety-practices.md).
- **What AI works from:** the [shared context kit](governance/shared-context.md).
- **What people know:** start with the [skills overview](literacy/skills-overview.md), which has its own diagram, and [reviewing AI output](literacy/reviewing-ai-output.md).
  - *To teach:* the [literacy decks](literacy/deck/), the [prompt card](literacy/prompt-card.md) ([Spanish](literacy/es/tarjeta-de-prompts.md)), the [daily practice guide](literacy/daily-practice.md) and [AI skills by level](literacy/skill-levels.md).
  - *To explain:* [why governance helps](literacy/why-governance-helps.md), the [glossary](literacy/glossary.md), the [architecture terms](literacy/architecture-terms.md) and [when someone uses AI against you](literacy/ai-enabled-threats.md).

**In Spanish:** the adoption kit's [interview guide](adoption-kit/es/guia-de-entrevista.md), [diagnosis sheet](adoption-kit/es/hoja-de-diagnostico.md), [feedback page](adoption-kit/es/reporte-de-problema.md) and [usage tracker](adoption-kit/es/registro-de-uso.md), and the [skills overview](literacy/es/habilidades-para-trabajar-con-ia.md).

**Still planned:** a second trial.

## One case, the whole way

*Illustrative only. This is the made-up company used in every page's example. Each row links to the page that tells that part in full.*

A customer service team of 12 reads and routes about 300 emails a day by hand.

| Stage | Who | What happened |
|---|---|---|
| **1. Idea** | team lead, service manager | Leadership had asked for AI with no goal. A sketch of the agents' first hour gave one: faster replies. The team lead counted misrouted tickets for two weeks ([needs assessment](assessment/needs-assessment.md#example-a-customer-service-and-sales-team)) |
| | service manager | Three ideas went on the canvas and one went ahead: a four-week pilot of ticket triage with two agents, after writing down what each category means ([canvas](assessment/intake-canvas.md#example-three-ideas-from-a-customer-service-and-sales-team)) |
| **2. Limits** | service manager | Mistakes were easy to undo, and it still started at full review, as pilots do. Triage may decide where a ticket goes first, and nothing else ([oversight levels](governance/oversight-levels.md#example-a-customer-service-and-sales-team)) |
| **3. Pilot** | two agents | They corrected 38 of 1,012 routings, under the 5% agreed beforehand. First replies were about 22% faster than the other ten agents' ([value check](assessment/value-check.md#example-ticket-triage)) |
| **4. Rollout** | sponsor, team lead | The readiness check found two decisions nobody had made. One was what the saved time was for, and the sponsor and the team lead gave different answers. Agents joined one by one ([readiness check](assessment/readiness-check.md#example-ticket-triage-before-going-from-two-agents-to-twelve)) |
| | process owner, team lead | Review moved to urgent tickets and one in ten of the rest. Adding up the hours showed that nobody was keeping the category definitions current, so the team lead took it on ([oversight levels](governance/oversight-levels.md#example-a-customer-service-and-sales-team)) |
| **5. Review** | support agent, service manager | An update to the CRM renamed a queue, and 14 urgent tickets went where nobody looked. An agent noticed the empty queue, and the service manager paused triage within minutes ([incident playbook](governance/incident-playbook.md#example-urgent-tickets-nobody-saw)) |
| **6. Change** | support agents, team lead | Two agents asked for a returns queue. It was added with a short briefing, and every ticket was checked again until the results were in ([office hours](rollout/office-hours-and-release-briefings.md#example-a-customer-service-and-sales-team)) |
| **Next** | service manager | The figures are measured again three months after the rollout. The row in the [inventory](governance/ai-inventory.md#example-a-customer-service-and-sales-team) says what would end it: corrections above 5% for a month |

The pages do not say whether the incident or the new queue came first.

**What the case shows.** The technology worked from the pilot on. What the pages caught was everything around it: a missing goal, unwritten categories, two people with different ideas about the saved time, a task nobody owned, and a renamed queue.

## Keeping the map true

When a page is added, give it one stage and say what it hands on. If you cannot, it may repeat a page that is already here.
