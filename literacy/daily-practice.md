# Daily practice guide: working with AI, one person at a time

*Part of the [AI Enablement Toolkit](../README.md).*

A working routine for one person who uses AI tools most days. It covers three decisions that nobody else can make for you: whether to give a task to AI, what to write down, and when in the day to check. Good habits matter here because everyday AI work often has no formal reviewer. The person who asked for it may be the only one who sees it before it is used.

> [!IMPORTANT]
> **Not yet tried with a team.** The record and the checking habits come from the author's own daily work with AI tools. The handover test applies the toolkit's team rules to one person. Try it for two weeks and keep what helps.

## What it does not do

- **It does not decide what your organization allows.** The [acceptable-use page](../governance/acceptable-use.md) says which data and uses are permitted, and it comes first.
- **It does not teach prompting or reviewing.** The [prompt card](prompt-card.md) and [reviewing AI output](reviewing-ai-output.md) do that.
- **It does not replace the team's decision about skills.** This page is about one task on one day. [Keep, practice or hand over](keep-practice-hand-over.md) is the team version, and it covers skills over months.

## Before you hand over a task

Ask these five questions. They take a minute the first time and seconds after that.

| Question | If the answer is no |
|---|---|
| **May this data go into this tool?** | Take the data out, or use a tool that is allowed to have it. |
| **Could I tell a good answer from a bad one?** | Ask AI to help you learn the subject or find sources, and have someone who knows it check the result. |
| **Can a mistake be caught before it does harm?** | Let AI draft, and do the sending, paying, publishing or deleting yourself. |
| **Is asking and checking quicker than doing it?** | Do it yourself. Checking is part of the cost, and it is easy to forget. |
| **Am I willing to lose practice at this?** | Do some of it by hand, on purpose and on a regular day. |

Five yes answers mean hand it over. The answers belong to the task and not to the tool, so ask again when the task changes.

## Where checking fits in the day

Checking left for the end of the day is easy to skip. Tie it to moments that already happen.

| Moment | What to do |
|---|---|
| **Before you ask** | Write one line on what a finished answer must contain. You will judge the draft against it. |
| **When the draft arrives** | Read it whole before asking for changes, and mark the facts your next step depends on. |
| **After three rounds of changes** | Stop and compare with your line. If it is still not there, start a new conversation with a better request, or do the task yourself. |
| **Before it leaves your hands** | Check the marked facts against their sources, and say what AI did and what you checked. |
| **Before you stop for the day** | Add to your record anything worth keeping. Most days that is one line or none. |
| **Once a week** | Read the week's lines and act on anything that appears twice. |

**Why three rounds.** The number is a judgment, so change it if another works better for you. The point is to have a limit. In a long exchange it is easy to start accepting what is there because of the effort already spent, and the model may be [agreeing with you](https://luispsalas.github.io/applied-ai-concepts/concepts/sycophancy-llms.html) more than it is improving the work.

## What to keep a record of

Keep one file or note, wherever you already write things down. Three kinds of entry are enough.

| Entry | What to write | What it is for |
|---|---|---|
| **Taken on trust** | The claim, where it was used, and that nobody has checked it | You can find it again when someone asks, or when it turns out to be wrong |
| **Worked** | The request and the background you gave, with the task and the date | Reuse. After a model update, try it again before relying on it |
| **Went wrong** | What the answer got wrong, how you noticed, and whether you have seen it before | A repeated error needs a fix, not more care |

**When an error comes back,** change something. Add a line to your saved instructions, move that task back to yourself, or take it to [office hours](../rollout/office-hours-and-release-briefings.md) if other people are likely to meet it too.

**Keep the record short and safe.** Delete lines that no longer apply, and combine those that say the same thing. Leave out client names, personal data and anything the tool itself was not allowed to have. The record is yours. If a team wants to learn from it, people should choose what to share, for example in [office hours](../rollout/office-hours-and-release-briefings.md#passing-on-what-works), because a record that is used to judge them will stop being honest.

## Example: a support team lead

*Illustrative only. The same made-up company as the other examples in the toolkit.*

Every Friday the lead of a support team writes a half-page summary of the week's tickets for the head of operations.

**The test.** The approved assistant is cleared for ticket text, the lead knows the week well enough to spot a wrong theme, and nothing goes out until they send it. Checking takes less time than writing. They are less sure about the last question, because reading tickets is how they notice new problems. They decide to read twenty tickets themselves before looking at the draft.

**The day.** Their line says *three themes, a count for each, one thing to decide*. The first draft has five themes, and the second has three. Before sending, they recount the largest theme and find 41 tickets where the draft says 58.

**The record.** They add one line, *counts wrong in the ticket summary, second time*. At the weekly read they act on it. From then on the counts come from the ticketing system's own report, and the assistant only describes the themes.

*Related wiki concepts:* [Verification](https://luispsalas.github.io/applied-ai-concepts/concepts/verification.html) · [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html) · [Cognitive Offloading & Deskilling](https://luispsalas.github.io/applied-ai-concepts/concepts/cognitive-offloading-deskilling.html)
