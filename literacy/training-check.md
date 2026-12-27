# Training check: did it change what people do?

*Part of the [AI Enablement Toolkit](../README.md).*

A short check to run before a training session, right after it, and again a few weeks later. It shows whether people can do something they could not do before, and whether they do it at work. It ends with a decision about what to fix. A separate one-page record shows who is prepared for which responsibility.

> [!IMPORTANT]
> **Not yet tried with a real team.** The example is made up. Adapt the tasks and the timings before relying on them.

**Contents:** [What it does not do](#what-it-does-not-do) · [Why feeling confident is not enough](#why-feeling-confident-is-not-enough) · [The three moments](#the-three-moments) · [Reading the result](#reading-the-result) · [Who is prepared for what](#who-is-prepared-for-what) · [Example](#example-checking-ai-drafts) · [Sources](#sources)

## What it does not do

- **It does not grade people.** Results are read for the group and never by name. A manager does not see one person's answers.
- **It does not ask whether people liked the session.** That is worth knowing, and it says nothing about what they can do.
- **It does not prove that the training caused the change.** People also learn from each other and from using the tool. A second group trained later makes the comparison fairer.
- **It does not measure use or value.** The [usage tracker](../adoption-kit/usage-tracker.md) and the [value check](../assessment/value-check.md) do that.

## Why feeling confident is not enough

**People who feel they know AI can still misread it.** In an experiment with 410 HR managers in Germany, those who rated their own AI knowledge higher also found AI dashboards more helpful and trustworthy. In two of the three tests, they also began with a weaker understanding of what the dashboards said, though they gained the most when explanations were added ([Kalff & Simbeck, 2026](https://arxiv.org/abs/2612.06582), a preprint). So this check asks people to do a task, and compares the result with how sure they felt.

**Doing well with the tool is not the same as learning.** In a field experiment with nearly a thousand high school students, those who practiced with an ordinary AI chat did 48% better while they had it. When it was taken away, they did 17% worse than students who never had it. A version built to give hints and hold back answers avoided most of that harm ([Bastani et al., 2025](https://doi.org/10.1073/pnas.2422633122)). Students are not employees, but the lesson holds for any skill people must keep. Check that skill without the tool.

## The three moments

| When | What people do | Time |
|---|---|---|
| **Before,** at the start of the session | The task, then one question on confidence | 10 minutes |
| **After,** at the end of it | The same kind of task with new material, then the same question | 10 minutes |
| **At work,** four to six weeks later | The task once more with new material, then two questions about the last time they did it for real | 15 minutes |

**Choose the task from the work the session is about.** For a session on checking AI output, use the [judgment drill](reviewing-ai-output.md#the-judgment-drill): short AI outputs with planted errors, and some with none. For a session on asking well, give a real situation and see whether a colleague could act on the request. Prepare three sets of equal difficulty before the first session.

**If it is a skill the team decided to [keep or practice](keep-practice-hand-over.md),** have people do one item without AI each time.

**The confidence question:** *How many of these do you think you got right?*

**The two questions at work:** *Think of the last time you did this at work. What did you do, step by step?* And: *What got in the way?* Ask about the last time and never about what people usually do.

**Keep it anonymous.** Each person picks a code word and writes it on all three sheets, so the answers can be matched without a name. With fewer than five people, report only what the group did.

## Reading the result

Count only the people who did all the moments you compare, and report *n of N*.

| What you see | What it suggests | What to do |
|---|---|---|
| Better after, still better weeks later, and they do it at work | It worked | Record it, and check again after a major change to the tool |
| Better after, and back to the start weeks later | They learned it and had no chance to use it | Put it into the work: a card, a checklist, a short repeat |
| Better at the task, and not doing it at work | The training is fine. Time, habit or the workflow is in the way | Read what got in the way, then use the [diagnosis sheet](../adoption-kit/diagnosis-sheet.md) |
| No better after | The session did not teach it, or people already knew it | Look at the first scores. If they were low, change the session |
| More confident, and no better | The most risky result, because people will check less | Show the group its own results, and practice again before wider use |

## Who is prepared for what

Some responsibilities need more than general training. Whoever approves an AI system's output must understand that system. This record is separate from the check above. It names people, because someone has to be able to ask "who can approve this today?"

| Responsibility | Person | What they showed they can do | Checked by | Date | Check again |
|---|---|---|---|---|---|
| *Approves the triage tool's changes* | | *Explained what it gets wrong, found the planted errors, and paused it in a test* | | | |

- **Write what the person showed,** not the course they attended.
- **Keep scores out of it.** It says *prepared* or *not yet*, with the date.
- **The process owner keeps it,** and each person can see and correct their own line.
- **Never use it to judge performance.** The [role limits](../governance/role-limits.md) say the same about adoption figures.
- **Check again** when the system changes in a way that matters, or once a year.

Start with whoever approves outputs, whoever can pause the system, and whoever leads when [something goes wrong](../governance/incident-playbook.md). If nobody is prepared for one of them, the system is not ready.

## Example: checking AI drafts

*Illustrative only. The same made-up company as the other pages' examples. The people and figures are invented.*

Twelve support agents took a one-hour session on checking what the reply assistant writes. Each set had three planted errors, so the group could find 36.

| | Before | After | Five weeks later |
|---|---|---|---|
| **Errors found** | 14 of 36 | 27 of 36 | 22 of 33 (11 people, one on leave) |
| **People who thought they found all three** | 9 of 12 | 5 of 12 | 4 of 11 |
| **People who did find all three** | 1 of 12 | 5 of 12 | 4 of 11 |

**What it showed.** People found more errors, and their confidence came closer to what they could do. Some of the gain had faded after five weeks. At work, 7 of 11 had opened the policy the last time they checked a refund reply. The other four said the policy page takes too long to find.

**What they did.** More training would not fix that. The process owner added a link to the policy beside the draft, and the group will repeat the check in January.

## Sources

1. Yannick Kalff and Katharina Simbeck, [*From Trust to Understanding: How AI Literacy Mediates Explainable AI effectiveness*](https://arxiv.org/abs/2612.06582), arXiv, December 2026. People rated their own AI knowledge, and the dashboards were still images.
2. Hamsa Bastani and others, [*Generative AI without guardrails can harm learning: Evidence from high school mathematics*](https://doi.org/10.1073/pnas.2422633122), PNAS, 2025.

*Related wiki concepts:* [AI Literacy](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-literacy.html) · [Cognitive Offloading & Deskilling](https://luispsalas.github.io/applied-ai-concepts/concepts/cognitive-offloading-deskilling.html) · [Automation Bias](https://luispsalas.github.io/applied-ai-concepts/concepts/automation-bias.html)
