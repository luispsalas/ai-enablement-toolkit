<p>
  <img src="assets/banner.svg" alt="AI Enablement Toolkit: Practical tools for adopting AI, from first pilot to proven value." width="760">
</p>

**Reusable material for bringing AI tools into a team: finding out why people stop using them, building the literacy to use them well, and reporting what changed.**

> [!NOTE]
> **Work in progress.** 47 of 48 items are available today. The other one is listed below with its status, so you can see where the toolkit is going. Each available item stands on its own.

## At a glance

| | |
|---|---|
| **Goal** | Help organizations adopt AI tools in ways that last: choose the right uses, prepare people, govern what AI may do, and confirm the value. |
| **What was done** | A growing set of practical guides and templates for adoption reviews, AI literacy, governance and assessment, each usable on its own. |
| **Governance** | Every decision has a named owner, AI actions are authorized before they happen, people interviewed stay anonymous, and limits are stated up front. |
| **Measurement** | Adoption reported as n of N, value measured against a baseline, review skill tracked through drills; so far the evidence is one trial. |

## What's in the toolkit

**New here? [How the toolkit fits together](MAP.md)** shows the stages one use of AI goes through and the pages for each, with five to start from and one case followed the whole way.

Status: **available** · **next** (the next batch being built) · **planned**. Nothing marked next or planned exists yet.

### Adoption

| Item | What it does | Status |
|---|---|---|
| [**Adoption review kit**](adoption-kit/) | Interview, four-way diagnosis (tool, workflow, training, habit), feedback page and usage tracker, with a check script | **available** |
| [**Structured reporting**](adoption-kit/REPORTING.md) | Priority block on feedback pages, status report and one-page leadership brief, written by hand or drafted by the report generator | **available** |
| [**Report generator**](tools/build_reports.py) | Builds the status report and a draft leadership brief from the CSV files and feedback pages, lists what changed since the last report, and writes nothing if the files fail the checks · [synthetic sample →](examples/synthetic-rollout/) | **available** |
| [**Usage-log guide**](adoption-kit/usage-log-guide.md) | How to read a tool's own usage report, so tracker figures come from logs and not memory: its definitions, the traps, and keeping a history | **available** |
| [**Interview guide in Spanish**](adoption-kit/es/guia-de-entrevista.md) | The adoption kit's interview guide and consent script in Spanish, not yet tried in an interview | **available** |
| **Rest of the kit in Spanish** | The [diagnosis sheet](adoption-kit/es/hoja-de-diagnostico.md), [feedback page](adoption-kit/es/reporte-de-problema.md) and [usage tracker](adoption-kit/es/registro-de-uso.md), with the English column names and values explained in Spanish, not yet tried with a team | **available** |
| Second trial | Interviews with other people, which lifts *n* above 1 | planned |

### Literacy

| Item | What it does | Status |
|---|---|---|
| [**Skills for working with AI**](literacy/skills-overview.md) | A one-page diagram of the skills a person needs, from understanding a tool to deciding with its help, with the toolkit page for each and what the organization provides around them | **available** |
| [**Skills for working with AI in Spanish**](literacy/es/habilidades-para-trabajar-con-ia.md) | The same page and diagram in Spanish | **available** |
| [**AI literacy deck** (Spanish - Costa Rica)](literacy/deck/) | 19 slides for non-technical teams: governance, blind spots, security, tools, prompting, glossary · [open the deck →](https://luispsalas.github.io/ai-enablement-toolkit/literacy/deck/alfabetizacion-ia-deck.html) | **available** |
| [**AI literacy deck** (English - General)](literacy/deck/) | The same 19 slides for a general, international audience, framed by OECD sources, with EU, NIST and ISO references · [open the deck →](https://luispsalas.github.io/ai-enablement-toolkit/literacy/deck/ai-literacy-deck.html) | **available** |
| [**Reviewing AI output**](literacy/reviewing-ai-output.md) | Where AI errors hide in fluent output, a short routine for checking what matters, and a drill to build the skill | **available** |
| [**English–Spanish glossary**](literacy/glossary.md) | 38 governance, literacy and adoption terms in five groups, with both usages recorded where they differ; the deck and the toolkit's pages share it | **available** |
| [**AI and data architecture terms for business**](literacy/architecture-terms.md) | One-paragraph explanations of 36 architecture, data, development and organization terms business people meet in AI projects and vendor pitches, such as ontology, knowledge graph and medallion architecture | **available** |
| [**Why governance helps**](literacy/why-governance-helps.md) | A plain-language case for AI governance, for people new to it: what it means, why it lets teams move faster and more safely, and what it is not | **available** |
| [**Keep, practice or hand over**](literacy/keep-practice-hand-over.md) | A team exercise sorting the skills the work depends on into keep, practice or hand to AI, revisited at each model release, with what to establish before AI takes over a role | **available** |
| [**Prompt quick-reference card**](literacy/prompt-card.md) | One page for any AI chat tool, for non-technical users: how to ask, and what to check before relying on the answer | **available** |
| [**Prompt card in Spanish**](literacy/es/tarjeta-de-prompts.md) | The same card in Spanish, with the wording of the Spanish deck | **available** |
| [**Daily practice guide**](literacy/daily-practice.md) | One person's routine with AI: five questions before handing over a task, when in the day to check, and a short record of what worked and what went wrong | **available** |
| [**Training check**](literacy/training-check.md) | Whether a session changed what people can do and what they do at work: one task before, after and weeks later, compared with how sure people felt, and a separate record of who is prepared for which responsibility | **available** |
| [**AI skills by level**](literacy/skill-levels.md) | What a person can be seen doing at four levels, from using a tool safely to answering for a system, for planning training and describing roles | **available** |
| [**When someone uses AI against you**](literacy/ai-enabled-threats.md) | For organizations that hold personal data: five situations where criminals use AI, one habit that answers most of them, what to settle beforehand and a ten-minute practice | **available** |

### Governance one-pagers

| Item | What it does | Status |
|---|---|---|
| [**Acceptable use of AI tools**](governance/acceptable-use.md) | What data may go into which kind of AI tool, what the output may be relied on for, and when to ask first, with a permitted route for every "no" | **available** |
| [**Policy stress test**](governance/policy-stress-test.md) | Where your own AI rules stop giving an answer: situations in which AI does more and more on its own, six questions to ask of each, and the result of trying it on this toolkit's pages | **available** |
| [**AI and agent inventory**](governance/ai-inventory.md) | One row per AI system or agent: owner, data it touches, oversight level and status, in a CSV the check script validates. Holds the approved-tool list, and records tools found in use without approval | **available** |
| [**AI oversight levels**](governance/oversight-levels.md) | How much human review an AI task needs, from full review to human-initiated, how to choose a level for each task, whether the reviewers have the hours for it, and how to tell whether the review is real | **available** |
| [**AI operating model one-pager**](governance/operating-model.md) | Who decides what: roles, decision rights and limits for AI tools, the cycle from idea to pilot to rollout, and what each review checks · [how the roles fit together, and their limits](governance/role-limits.md) · [example team](examples/operating-model-example.md) | **available** |
| [**Who answers for AI work**](governance/responsibility-record.md) | A record per AI system of who allowed it, who set its limits and who answers for it, with a check that each person can act and a test that works back from something it did | **available** |
| [**Shared context kit**](governance/shared-context.md) | How a team keeps the facts and rules its AI tools work from: where each one belongs, a page to copy, when to update it, and a ten-question test | **available** |
| [**Connector review**](governance/connector-review.md) | Eight questions to answer before an AI tool is connected to another system, such as a CRM or a shared drive: what it can do there, whose access it uses, when that access ends and what is recorded, with a worked example | **available** |
| [**Provider assurance review**](governance/provider-assurance.md) | How an AI tool's provider looks after your data: how deep to look, what to ask for, how to read a SOC 2 report or an ISO certificate, and what to do when there is none | **available** |
| [**How tightly to control AI agents**](governance/control-approaches.md) | For whoever sets the direction: a diagram of three approaches, from a checkpoint on everything to limits set beforehand, what each one costs, and a worksheet for moving from today's setup to the one you want | **available** |
| [**Who sets each control**](governance/control-map.md) | For ready-made agents: which controls the vendor fixes, which your organization sets and which are left to the person, with one task followed step by step and the questions to ask the vendor | **available** |
| [**Governing AI agents: safety practices**](governance/agent-safety-practices.md) | Practices for any AI agent or automation that acts on its own, from design to use: defined outcomes, risk, security, traceability, timeliness, human control, privacy, cost, incidents and skills, with a pre-run checklist and sources | **available** |
| [**Risk record**](governance/risk-record.md) | For one use of AI: what could go wrong, which risks come first, the early warning signs of each (key risk indicators), and who does what when a sign appears | **available** |
| [**Incident playbook**](governance/incident-playbook.md) | What a small team does when an agent or automation causes harm or nearly does: five steps from noticing it to learning from it, the reporting deadlines to check, a one-page record and an example | **available** |
| [**AI agent specification template**](governance/agent-spec-template.md) | What a delivery team builds from: goal and owner, data it must never see, tools and permissions, what it may do alone, with approval or never, failure paths with an emergency stop and a way to roll back, success metrics with a locked acceptance bar, and how changes are handled after go-live, with an example | **available** |

### Assessment

| Item | What it does | Status |
|---|---|---|
| [**Business AI needs assessment**](assessment/needs-assessment.md) | Where AI could help across the organization: a questionnaire on goals, work, data, skills and risk, or a wireframe of a hypothetical use case when goals are unclear, ending in ideas for the intake canvas and a baseline to measure value against | **available** |
| [**Use-case intake and prioritization canvas**](assessment/intake-canvas.md) | For each idea: can it be done, and should it be (value, effort, risk), with stop criteria to disqualify early and five possible decisions | **available** |
| [**AI tool evaluation scorecard**](assessment/tool-scorecard.md) | Whether an AI tool works in *your* workflow, before you buy it: about ten of your own cases, a way to tell broken from confusing or a poor fit, what the tool is good and bad at, and a decision | **available** |
| [**Systems review**](assessment/systems-review.md) | The systems an AI tool might reach, one row each: owner, data, whether AI can reach it, and whether access, records and AI settings are in place, ending in a verdict from ready to keep AI out, with an example | **available** |
| [**Rules review**](assessment/rules-review.md) | Whether a team's ordinary rules, such as approval limits and sign-offs, still work once AI does a step: what each rule takes for granted, four possible results, and a proposal to its owner | **available** |
| [**Readiness check**](assessment/readiness-check.md) | Whether an accepted idea can start now: five decisions someone has to have made, five things that have to be in place, what the frontline managers say, and how you know each one | **available** |
| [**Value baseline and check**](assessment/value-check.md) | One record per use case from idea to decision: measures and thresholds fixed before the pilot, a labeled baseline, where the effort went, who confirmed the gain, how sure each claim is, and what waiting costs | **available** |
| [**Running the sessions**](assessment/running-the-sessions.md) | Notes for whoever leads the assessments: agreeing on words, reading a folder of documents, and checking your own write-up before you send it | **available** |

### Rollout templates

| Item | What it does | Status |
|---|---|---|
| [**Change-communication pack**](rollout/change-pack.md) | What to tell people before a new tool arrives: what to settle first, an announcement, a "what changes for you" note for each group, answers to hard questions, and notes for managers | **available** |
| [**Walkthrough script and quick reference**](rollout/walkthrough.md) | A short guided session on one tool and task, and the card for that tool that people keep afterwards | **available** |
| [**Office hours and release briefings**](rollout/office-hours-and-release-briefings.md) | A standing session for questions and for passing on what works, with a log that routes each question to whoever can act on it, and a short note for each later change to a tool already in use | **available** |

## What this does not do (read first)

- **The adoption kit is a method, tried once.** One trial, n = 1, and the person interviewed set up the tool being studied. It produced 2 diagnosis rows, 2 tracker rows and 1 feedback page ([the trial](examples/trial-n1/)), which shows the method runs end to end, not how common any finding is.
- **It does not measure usage automatically.** The tracker records what people report or what a usage log shows, and every row says which.
- **The Spanish deck is written for a Costa Rican audience, and the English deck for a general one.** The references in both were checked on each publisher's own page in October 2026.
- **Little research behind it so far.** A few pages cite a study or a survey, each read at its source and labeled as what it is. The methods themselves have not been tested against alternatives.

## Why it matters

Teams are given AI tools faster than they are shown how to use them. When usage stays low, the usual reactions are to blame the tool or to run another training session, and both can be wrong. Low usage has at least four causes (the tool, the workflow, training, habit), and each needs a different person to fix it. The adoption kit decides which is which and checks that the fix reached the people who were stuck; the literacy material covers the training cause before it happens. Details: [adoption kit](adoption-kit/), [deck](literacy/deck/). The working principles behind all of it are in [PRINCIPLES.md](PRINCIPLES.md).

Two passages from the [Applied AI Concepts](https://luispsalas.github.io/applied-ai-concepts/) wiki frame the toolkit:

> *"Literacy is what makes AI adoption durable: when users understand the technology at a working level, the organization can set appropriate expectations, catch failures, and course-correct."* ([AI Literacy](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-literacy.html))

> *"Agentic AI requires a different governance posture. When AI systems take actions rather than producing outputs for human review, the intervention point moves. Governance must shift from output review to action authorization, defining what the system is permitted to do before it does it, not after."* ([AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html))

## Quick start

```bash
python3 tools/test_check_lists.py
```

This proves the checker works: each of its 33 rules must catch a planted error, and miss it when switched off. It should end with `ALL PASSED`. Then check your own files before sending anything on:

```bash
python3 tools/check_lists.py adoption-kit/diagnosis-sheet.csv adoption-kit/usage-tracker.csv
```

Once your copies of the two files have rows, build the status report and a draft leadership brief from them and the feedback pages in the same folder. It runs the checks first and writes nothing if they fail; `python3 tools/test_build_reports.py` tests it.

```bash
python3 tools/build_reports.py my-rollout/diagnosis-sheet.csv my-rollout/usage-tracker.csv my-rollout
```

Python 3, standard library only. The documents are plain Markdown and CSV, so they work in any editor or spreadsheet.

## Repository map

```
MAP.md          the stages of one AI use, the pages for each, and where to start
PRINCIPLES.md   the working principles behind the toolkit
adoption-kit/   interview guide, diagnosis sheet, feedback template, usage tracker, usage-log guide,
                REPORTING.md, leadership brief template, and the two CSV templates; es/ holds the interview guide, diagnosis sheet, feedback page and usage tracker in Spanish
literacy/       the skills overview, the guide to reviewing AI output, the English–Spanish glossary, why governance helps, the AI and data architecture terms, the prompt quick-reference card, the daily practice guide, the training check, the skill levels, the page on AI-enabled threats and the keep, practice or hand over map; es/ holds the prompt card and the skills overview in Spanish; deck/ holds the AI literacy decks (Spanish - Costa Rica and English - General, one HTML file each)
governance/     the AI operating model one-pager and its role limits, the responsibility record, the AI agent specification template, the AI oversight levels page, the agent safety practices, the acceptable-use page, the AI and agent inventory (with its CSV template), the shared context kit, the connector review, the provider assurance review, the risk record, the incident playbook, the policy stress test, the control map and the page on how tightly to control agents
assessment/     the business AI needs assessment, the use-case intake and prioritization canvas, the tool evaluation scorecard, the systems review, the rules review, the readiness check, the notes on running the sessions and the value baseline and check
rollout/        the change-communication pack, the walkthrough script and card, and the office hours and release briefing templates
tools/          check_lists.py (33 rules), build_reports.py (the report generator) and their tests
examples/       trial-n1/: the first trial (n = 1, real, anonymized); synthetic-rollout/: made-up data, two reports apart, and an AI inventory; operating-model-example.md: a made-up team of five
assets/         the banner and the diagrams
```

## How it was built

Written in plain Markdown and CSV, with short Python scripts that check the lists and build the reports. The toolkit is **AI-assisted**: an AI coding agent drafted most of its pages, templates and scripts from my briefs and decisions, and I reviewed them and approved each release. The adoption kit's trial interview was also run by an AI agent, in a chat, following the guide as written; I answered as the interviewee.

## Companion projects

This toolkit covers how people and teams adopt AI and decide what it may do. Three other projects cover what it leaves out:

- [Applied AI Concepts](https://luispsalas.github.io/applied-ai-concepts/) explains the terms in full. The [glossary](literacy/glossary.md) here gives each one a line.
- [AI Observability Toolkit](https://github.com/luispsalas/ai-observability-toolkit) says how to measure an AI system: metrics with their formulas and traps, the records to keep, and links to NIST and EU texts.
- [Autonomous AI Casebook](https://github.com/luispsalas/autonomous-ai-casebook) reconstructs real security incidents where an AI system acted on its own.

## Related concepts

From the [Applied AI Concepts](https://luispsalas.github.io/applied-ai-concepts/) wiki: [AI Literacy](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-literacy.html) · [Shadow AI](https://luispsalas.github.io/applied-ai-concepts/concepts/shadow-ai.html) · [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html) · [Human-in-the-Loop](https://luispsalas.github.io/applied-ai-concepts/concepts/human-in-the-loop.html) · [Continuous Feedback & Improvement](https://luispsalas.github.io/applied-ai-concepts/concepts/continuous-feedback-improvement.html)

## License

Code (`tools/`): [MIT](LICENSE). Documents, templates, examples and the decks: [CC BY 4.0](LICENSE-docs). © 2026 Luis P. Salas.
