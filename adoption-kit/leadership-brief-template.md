# Leadership brief: template

One page, for a reader with two minutes. Copy the part between the two lines to `brief-YYYY-MM-DD.md` and fill every section. The notes after it help with the decision, and a [finished sample](../examples/synthetic-rollout/leadership-brief-2026-11-16.md) with made-up data shows the result. If a section has nothing to report, write "nothing this period" rather than deleting it. Every figure must come from the usage tracker or the diagnosis sheet (`REPORTING.md`).

---

**AI adoption brief — [period, e.g. 2026-10-01 to 2026-10-14]**

**Decision asked for:** By [date], [role] is asked to approve [what]. [Or: "No decision needed this period."]

**Evidence base:** [n] interviews, [N] teams, sources: [interview / self-report / usage log / estimate]. [One sentence on any limit the reader must know first, e.g. "n = 3, all volunteers".]

## 1. What is working

- [Tool] on [team]: [users_regular] of [users_with_access] use it regularly ([source]).

## 2. What stalled, and why

State an unwelcome finding once, here, in plain words and with its figure. Elsewhere in the brief, point to its row ID.

| Team · tool | Status | Class | Evidence (one line) | Diagnosis row |
|---|---|---|---|---|
| | stalled · dropped · not started | tool · workflow · training · habit · undetermined | | `S..` |

## 3. Decisions needed

At most three, the one named at the top first. Each is a question the reader can answer, with at least two options the reader could really choose. One of them is doing less: a smaller step, a pause, or leaving things as they are.

1. **[Question]** Decided by [role], by [date].
   - a. [Option]: [what it takes, and what follows]
   - b. [Doing less]: [what follows]
   - Recommended by [role]: [a or b], because [one line]

## 4. Fixes shipped, and whether they landed

| Fix | Shipped | Checked | Result |
|---|---|---|---|
| `feedback-NN` | YYYY-MM-DD | YYYY-MM-DD | fixed · partly fixed · not fixed · not checked yet |

## 5. Next review

[Date], or the event it waits on. Overdue items: [list, or "none"].

---

## Writing the decision

**Write the opening sentence before the rest of the brief.** It names who approves, what they approve and by when. If it will not fit in one sentence, the request is not settled yet. If it joins two approvals with "and", it holds two decisions, so give each its own sentence.

**A named role owns the recommendation.** An AI tool can help list the options and what each one costs. Do not ask it to choose, and check what it lists against the tracker and the diagnosis sheet like any other AI output.
