# AI adoption brief, period ending 2026-11-02 (draft)

*Draft built by `tools/build_reports.py`. Write the decision sentence, section 3 and the limit sentence, edit the evidence lines, then save as `brief-<date>.md`.*

*Example data (synthetic), not a real rollout.*

**Decision asked for:** *TO WRITE by hand: who is asked to approve what, by when, in one sentence, or "No decision needed this period."*

**Evidence base:** 9 interview(s), 3 team(s), sources: interview, usage log. **n = 9.** *TO WRITE: one sentence on any limit the reader must know first.*

## 1. What is working

Nothing this period.

## 2. What stalled, and why

| Team · tool | Status | Class | Evidence (one line) | Diagnosis row |
|---|---|---|---|---|
| support team · reply assistant | trying | tool | Drafts for refund emails state a 30-day refund window; the policy changed to 14 days, so agents rewrite the paragraph or stop using the assistant for refunds. | `S01` |
| account management · reply assistant | stalled | training | Account managers write renewal emails by hand; neither interviewee knew the assistant could start from the team's reply templates. | `S02` |
| sales team · call summary assistant | trying | workflow, with habit second | Call summaries are saved as a separate document, so reps copy each one into the CRM record by hand, and most stop using the assistant after a few calls. | `S03` |

## 3. Decisions needed

*TO WRITE by hand: at most three, each a question the reader can answer, with at least two options, one of them doing less (question · decided by, by date · options · recommended by, because).*

## 4. Fixes shipped, and whether they landed

| Fix | Shipped | Checked | Result |
|---|---|---|---|
| `feedback-01` | not yet | not yet | not checked yet |
| `feedback-02` | not yet | not yet | not checked yet |

## 5. Next review

2026-11-09. Overdue items: none.
