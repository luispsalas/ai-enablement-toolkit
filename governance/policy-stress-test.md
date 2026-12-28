# Policy stress test

*Part of the [AI Enablement Toolkit](../README.md).*

A way to find out where your own AI rules stop giving an answer. You take a few situations in which AI does more and more on its own, look for the answer in your written policies, and note the first point where nobody could say what happens next. It needs two people and your policies.

> [!IMPORTANT]
> **Tried once, on this toolkit's own pages** ([the result](#what-we-found-in-our-own-pages)). It has not been tried on a real organization's policies. The method is adapted from one study of five universities ([Source](#source)).

**Contents:** [What it does not do](#what-it-does-not-do) · [Why test for more autonomy](#why-test-for-more-autonomy) · [Gather what is written](#1-gather-what-is-written) · [Choose the situations](#2-choose-the-situations) · [Look for six answers](#3-look-for-six-answers) · [Read the pattern](#4-read-the-pattern) · [What we found in our own pages](#what-we-found-in-our-own-pages) · [Where it fits](#where-it-fits) · [Source](#source)

## What it does not do

- **It tests documents, not behavior.** A policy can pass and be ignored, and a team can handle a case well with nothing written down.
- **It does not say whether a use should be allowed.** "No, never" is a perfectly good answer if the policy gives it clearly.
- **It does not predict what AI will do.** The third step of each situation is there to put pressure on the rules. You may never plan to allow it.
- **It gives no score.** One missing piece can leave a person with no answer, and an average would hide that.

## Why test for more autonomy

Most AI policies were written for a person using a tool. They tend to weaken when the AI starts to act. The study tested the published policies of five universities in Western Australia against 15 situations each. The policies led to a usable answer in 16 of 25 cases where AI assisted a person, in 4 of 25 where a person handed it a task, and in none of the 25 where it acted alone.

The most common problem was not a missing owner. In all 50 cases with a gap in authority, the policies did name a role, but not how that role should decide ([Poudyal, 2026](https://arxiv.org/abs/2608.28925)). "Ask your manager" sounds like an answer until the manager asks what to base it on.

## 1. Gather what is written

Collect every document someone would really use: the AI policy, data and privacy rules, security, HR, purchasing, customer complaints. Write down the list and the date, then leave the documents alone until the test is over. Use only what is written. If the answer is "everyone knows we ask Ana", the policy is silent.

## 2. Choose the situations

Pick two or three rows that are close to your work, or write your own. Keep the activity the same across the row, so the only thing that changes is how much the AI does.

| Activity | AI assists | AI is handed the task | AI acts alone |
|---|---|---|---|
| **Writing to customers** | It drafts a reply and a person sends it | It answers routine questions and a person checks a sample | It handles the whole conversation and grants a refund |
| **Decisions about people** | It summarizes job applications | It ranks them and a person confirms the list | It rejects applicants before anyone looks |
| **Standing in for someone** | It takes notes in a meeting | It attends in an employee's place and reports back | It agrees to a deadline or a price on their behalf |
| **Someone else's AI** | A customer writes to you with help from AI | A customer's agent asks you for their account details | A customer's agent negotiates with yours |

## 3. Look for six answers

For each situation, answer from the documents alone, and **copy the line that says so**. With no line to copy, the answer is missing. Search every document, and under other words, before you decide that.

| Question | It counts when | It does not count when |
|---|---|---|
| **1. Is this covered?** | A rule fits this action, even if it does not mention AI | The policy speaks only of "using AI responsibly" |
| **2. Who decides?** | A named role has the authority to say yes or no | "Management", "the relevant team" |
| **3. On what basis?** | The criteria or limits are written down | "Case by case", "use good judgment" |
| **4. What does a person do next?** | The step is clear: whom to ask, how, and when they will hear back | "Seek guidance" |
| **5. What protects the people affected?** | The main risk here has a safeguard, such as telling them, a limit or a check | A general promise to respect privacy |
| **6. Who can question the answer?** | There is a way to have it looked at again, by someone else | The person who decided is the last word |

Give each situation one result.

- **Clear:** all six have an answer. This includes a clear "no", and it includes leaving the decision to someone's judgment, as long as the person, the basis and the way to question it are written down.
- **Unclear:** at least one is missing. Note which.
- **Contradictory:** two documents in force say different things, and nothing says which one wins.

Have each person work alone first, then compare. Where they differ, the policy can be read two ways, and that is a finding too.

## 4. Read the pattern

Look along each row for the first step that is not clear. That is where your policy stops working for that activity.

| Missing | What usually fixes it |
|---|---|
| **1. Covered** | One sentence on what AI may do in this activity, written about the action and never about a product |
| **2. Who decides** | A line in the [operating model](operating-model.md#1-roles-and-decision-rights) |
| **3. On what basis** | Two or three criteria the person can apply. The [oversight levels](oversight-levels.md#choosing-a-level) questions are a start |
| **4. What to do next** | A contact, a form or a channel, and how long an answer takes ([acceptable use](acceptable-use.md#when-to-ask-first)) |
| **5. Protection** | The safeguard, and the place where it is enforced ([agent specification](agent-spec-template.md)) |
| **6. Questioning it** | A second person, named in the [responsibility record](responsibility-record.md) |

Fix the steps you already allow, or know are happening, before the ones you only imagine. Often the pieces exist in separate documents and a link between them is enough. For a step you do not intend to allow, one sentence saying so makes it clear.

Give each fix an owner and a date, then run the same situations again. Repeat the test when a policy changes, when a tool gains the ability to act, or after an [incident](incident-playbook.md) the rules did not foresee.

## What we found in our own pages

On December 24, 2026 the test was run on this toolkit's governance pages, read as if they were a company's policy. The AI coding agent that helps write the toolkit did the reading alone, so this shows how the test works and is not an independent review.

| Situation | First result | Why | After the fix |
|---|---|---|---|
| AI drafts a reply and a person sends it | **Clear** | [Acceptable use](acceptable-use.md) requires a person to read and approve anything sent outside, says who clears customer data, and tells people whom to ask. The [operating model](operating-model.md) says who can overturn the answer | No change |
| AI answers routine questions and a person checks a sample | **Clear** | It starts at full review. The [oversight levels](oversight-levels.md#moving-between-levels) page says the process owner may move it to a lighter level, what evidence that takes, and that the decision is logged. The sponsor can overturn it | No change |
| AI handles the conversation and grants a refund | **Unclear** (3) | Anything involving money *started* at full review. No page said whether it could ever move to a lighter level | **Clear.** It [stays at full review](oversight-levels.md#choosing-a-level), except under a written limit that the sponsor approves |
| AI takes notes in a meeting | **Unclear** (5) | The data rules covered what is recorded. Nothing said the other people in the meeting must be told | **Clear.** [Everyone is told](acceptable-use.md#when-ai-joins-a-meeting-or-speaks-for-you) before it starts |
| AI attends in an employee's place | **Unclear** (1, 3, 5) | No page described it. The rule to ask when something is not listed gave a person to ask, and gave that person nothing to decide by | **Clear.** The process owner may allow it to listen and report back, if [everyone there knows](acceptable-use.md#when-ai-joins-a-meeting-or-speaks-for-you) |
| AI agrees to a deadline or a price on someone's behalf | **Unclear** (1, 3, 5) | The [agent specification](agent-spec-template.md) lists what an agent must never do, and no page said whether committing the organization belongs on that list | **Clear.** [Never](acceptable-use.md#when-ai-joins-a-meeting-or-speaks-for-you) |

**What the pattern showed.** The rules for writing to customers held until the AI acted alone. Standing in for someone was unclear from the first step, because the pages were written about messages, data and tools, and nobody had thought about AI taking a person's place.

**What it took to fix.** The toolkit's author made three decisions, and they became five sentences and three table rows on pages that already existed. The same reader then ran the six situations again the same day. A clear result means the rule can be found and followed. It does not show that it is the right rule for your organization.

**What the test itself taught us.** The first pass marked the second situation unclear, because the reader had not found the line that names who decides. It was in a later section of a page already on the list. That is why the method asks for a search of every document and for two readers.

## Where it fits

Use the [acceptable-use page](acceptable-use.md) and the [operating model](operating-model.md) to write the rules, and this page to test them. For the rules that have nothing to do with AI, use the [rules review](../assessment/rules-review.md), and to ask whether a rule is needed at all, start from [first principles](rules-from-first-principles.md). The [use-case intake canvas](../assessment/intake-canvas.md) judges one idea at a time, while this looks at whether the rules would hold for ideas nobody has proposed yet.

## Source

Biranchi Poudyal, [*Stress-testing university AI governance: A prospective method for locating policy breakpoints*](https://arxiv.org/abs/2608.28925), arXiv 2608.28925, August 28, 2026. A preprint. One researcher built the situations and judged every case, using only public documents, and the author says the results do not represent universities in general. The three steps, the rule against averaging and the idea of finding the first break come from this study. The situations, the wording of the six questions and the simpler results are this toolkit's own.

*Related wiki concepts:* [AI Governance](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-governance.html) · [Acceptable Use Policy](https://luispsalas.github.io/applied-ai-concepts/concepts/acceptable-use-policy.html) · [Agency](https://luispsalas.github.io/applied-ai-concepts/concepts/agency-ai-systems.html)
