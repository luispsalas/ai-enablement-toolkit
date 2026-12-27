# AI tool evaluation scorecard

*Part of the [AI Enablement Toolkit](../README.md).*

A short trial that shows whether an AI tool works in *your* workflow, run before you buy it or approve it for wider use. You test it on your own cases, sort what goes wrong into broken, confusing or a poor fit, and write down what the tool is good and bad at. It ends in one of four decisions.

> [!IMPORTANT]
> **Not yet tried with a real purchase.** The example below is made up. Treat this page as a starting draft to adapt.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why test it yourself](#why-test-it-yourself) · [Prepare before anyone opens the tool](#1-prepare-before-anyone-opens-the-tool) · [Run the cases](#2-run-the-cases) · [Broken, confusing or a poor fit?](#3-broken-confusing-or-a-poor-fit) · [Write what the tool can do](#4-write-what-the-tool-can-do) · [The scorecard](#5-the-scorecard) · [Example](#example-summaries-of-sales-calls) · [Sources](#sources)

## What it does not do

- **It does not clear the tool to hold your data.** The data owner does that first, following the [acceptable-use page](../governance/acceptable-use.md) and the [provider assurance review](../governance/provider-assurance.md). Until then, use invented or public cases.
- **It does not show that the tool is worth its price.** A tool can work well and change nothing. The [value check](value-check.md) follows that during a pilot.
- **It does not prove the tool is reliable.** Ten cases are enough to find a serious problem and too few to rule one out. A tool that fails one time in five would still get ten out of ten about one time in nine.
- **It does not test an agent's safety.** A tool that acts on its own also needs a [specification](../governance/agent-spec-template.md) and the checks in it.

**Where it sits:** the [intake canvas](intake-canvas.md) has already shown that the task is worth doing with AI. This page tests a particular tool for it. A pilot comes next.

## Why test it yourself

A demonstration uses cases the seller chose, and a tool that does well in one place can do badly in another. Hundreds of hospitals in the United States used the same tool to predict sepsis. When one university health system checked it on its own patients, it had missed 1,709 of 2,552 with sepsis, about two in three ([Wong et al., 2021](https://doi.org/10.1001/jamainternmed.2021.2626)). At another hospital it caught 86% of them ([Cull et al., 2023](https://doi.org/10.1097/cce.0000000000000941)). The two studies counted sepsis differently and set the alert at different levels, so the figures do not compare exactly. Neither result would have told a third hospital what to expect.

## 1. Prepare before anyone opens the tool

**Write down the task** in one sentence, who does it, and what happens to the result afterwards.

**Collect about ten cases** from real work, with names and identifiers removed or changed. For each, someone who knows the task writes what a good result contains, **before seeing what the tool produces**. Include:

- five ordinary cases;
- three hard ones, such as a long document, a mix of languages or missing information;
- two where the right response is to say it cannot do it, or to ask.

**Do the same cases the current way,** and note how long they take and what goes wrong. The tool is competing with that, and not with perfection.

**Agree what would rule it out.** Name the few mistakes that must never happen, and the lowest result you would accept. Write both down now, because it is easy to lower the bar once people like a tool.

**Choose who tests.** Two people who would use it every day, at least one of them new to it. Whoever proposed the tool can help, but does not grade it.

## 2. Run the cases

Give the tool the same input a person would really give it. Write down each result:

| Result | Meaning |
|---|---|
| **Works** | Usable as it is, compared with what you wrote beforehand |
| **Works after fixing** | Usable once someone corrects it. Note the minutes |
| **Fails and shows it** | An error, a refusal or an obviously wrong answer |
| **Fails and looks right** | Wrong, and easy to miss. This is the one that costs most |

Then run three of the cases again the next day. If the answers differ in a way that matters, note it. Keep the tool's version and the settings you used, because a later update can change the result.

## 3. Broken, confusing or a poor fit?

For everything that did not work, find out which kind of problem it is before blaming the tool. Have the second tester repeat the same steps.

| What you see | It is | What to do |
|---|---|---|
| It fails for both testers with the same steps | **Broken** | Send the steps to the vendor. If it touches a mistake that must never happen, stop here |
| It works for one and not the other, and showing the step fixes it | **Confusing** | Count the cost of teaching it to everyone. If people cannot tell from the screen what went wrong, ask the vendor for a change |
| It works, and the result still has to be copied, reformatted or moved | **A poor fit** | Look for a connection or a change to the workflow. More training will not fix this |
| Nobody can test it, for lack of access or suitable data | **Unknown** | Get what is missing. Do not guess |

The [diagnosis sheet](../adoption-kit/diagnosis-sheet.md) uses the same test for tools already in use.

## 4. Write what the tool can do

Three lists, one line each. Take the first draft from the vendor's own documentation, which is often more careful than its marketing. Then mark each line with what your trial showed. Where they disagree, trust the trial.

| Good at | Unreliable at | Bad at |
|---|---|---|
| | | |

Give this to everyone who will use the tool. It tells them where to look twice.

## 5. The scorecard

Fill in one per tool. Each line needs its evidence, and one failed line can be enough to say no, so there is no total.

| Question | Answer and evidence | Pass? |
|---|---|---|
| **Right often enough?** Works, or works after fixing, as *n of N* | | |
| **No mistakes that must never happen?** | | |
| **Do people notice when it is wrong?** How many failures looked right | | |
| **Better than today?** Time and errors on the same cases, with checking and fixing included | | |
| **Does it fit the steps before and after?** | | |
| **Can a new person use it** after a short [walkthrough](../rollout/walkthrough.md)? | | |
| **Same answer the next day?** | | |
| **Can you leave?** How to get your work and data out, and what happens to them when the contract ends | | |

**Tool and version:** · **Task:** · **Tested by:** · **Dates:** · **Cases:** *how many, and how many were invented*

**Decision,** by the owner the [operating model](../governance/operating-model.md#1-roles-and-decision-rights) names, with the reason and the date:

- **Pilot it,** with this scorecard as the starting point.
- **Pilot it for less:** only the part of the task where it did well.
- **Wait** for a named change from the vendor, then run the failed cases again.
- **No.** Keep the scorecard, so the question is not reopened without new facts.

**Comparing two tools?** Use the same cases, testers and bar for both. Compare them line by line.

## Example: summaries of sales calls

*Illustrative only. The same made-up company as the other pages' examples. The tool is the call summary assistant, row A02 of the [example inventory](../examples/synthetic-rollout/ai-inventory.csv), as it might have been tested before approval.*

Two sales reps tested it on ten recorded calls, which the data owner had cleared for the trial. Before the test, the sales lead listed what each summary had to contain. One mistake was ruled out in advance: a price or a date that nobody said.

| Question | Answer and evidence | Pass? |
|---|---|---|
| Right often enough? | 9 of 10. Six worked as they were and three needed a correction | Yes |
| No mistakes that must never happen? | None in 10 calls | Yes, so far |
| Do people notice when it is wrong? | The one failure looked right. The call was half in Spanish, and the summary left out what the customer said in Spanish | **No**, for mixed-language calls |
| Better than today? | About 4 minutes a call with checking, against 11 by hand | Yes |
| Does it fit the steps before and after? | The summary had to be copied into the CRM by hand | **Partly** |
| Can a new person use it? | The new rep could not find how to share a summary. It took one minute to show | Yes |
| Same answer the next day? | Three of three, with different wording | Yes |
| Can you leave? | Summaries can be exported as text | Yes |

**Broken, confusing or a poor fit?** Both reps got the same gap on the mixed-language call, so that is broken. The sharing step was confusing. The copying is a poor fit.

**What it can do.** *Good at:* listing next steps in calls in English. *Unreliable at:* who promised what, when several people speak. *Bad at:* calls in two languages, although the documentation lists both as supported.

**Decision:** pilot it for calls in English only. The reps write their own notes for the others. The sales lead sent the vendor the steps for the language problem and asked about a [connection to the CRM](../governance/connector-review.md#example-call-summaries-into-the-crm).

**What the test would have saved.** In the toolkit's [example rollout](../examples/synthetic-rollout/), the same company skipped this step. Four of its six reps stopped using the tool within weeks, because of the copying.

## Sources

1. A. Wong and others, [*External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients*](https://doi.org/10.1001/jamainternmed.2021.2626), JAMA Internal Medicine, 2021. One health system.
2. J. Cull and others, [*Epic Sepsis Model Inpatient Predictive Analytic Tool: A Validation Study*](https://doi.org/10.1097/cce.0000000000000941), Critical Care Explorations, 2023. One hospital.

*Related wiki concepts:* [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html) · [AI Literacy](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-literacy.html) · [Shadow AI](https://luispsalas.github.io/applied-ai-concepts/concepts/shadow-ai.html)
