# AI adoption brief, period ending 2026-11-16

*Example data (synthetic), not a real rollout. This is the [generated draft](reports/brief-2026-11-16-draft.md) for the same date after a person finished it, following the [brief template](../../adoption-kit/leadership-brief-template.md).*

**Decision asked for:** By 2026-11-30, the sponsor is asked to approve saving call summaries directly in the CRM record.

**Evidence base:** 11 interviews, 3 teams, sources: interview, usage log. **n = 11.** The three sales reps interviewed were chosen by the sales lead, so their reasons may not be those of the whole team.

## 1. What is working

- Reply assistant, on support team: 10 of 12 use it regularly (usage log).

## 2. What stalled, and why

| Team · tool | Status | Class | Evidence (one line) | Diagnosis row |
|---|---|---|---|---|
| sales team · call summary assistant | trying | workflow, with habit second | 2 of 6 reps use it regularly. Each summary has to be copied into the CRM record by hand. | `S03` |
| account management · call summary assistant | not started | not diagnosed | 0 of 4 use it regularly. The walkthrough is planned to go with the CRM change. | none yet |
| account management · reply assistant | trying | training, with habit second | 1 of 4 uses it regularly. Nothing in the renewal checklist prompts people to use it. | `S02` |
| support team · reply assistant | regular | tool | Refund drafts stated a 30-day window after the policy changed to 14 days. A fix has shipped and is not checked yet. | `S01` |

## 3. Decisions needed

1. **Should call summaries be saved directly in the CRM record?** Decided by the sponsor, by 2026-11-30.
   - a. Make the change: it needs the CRM administrator's time, and it removes the copy step described in `S03`.
   - b. Pause the assistant for the sales team: it needs no CRM work, and the reps who use it regularly lose it.
   - c. Leave it as it is: reps keep copying each summary by hand, and account management starts with the same extra step.
   - Recommended by the enablement lead: a, because the summaries are accurate and the copy step is what reps avoid.

## 4. Fixes shipped, and whether they landed

| Fix | Shipped | Checked | Result |
|---|---|---|---|
| `feedback-01` (refund window) | 2026-11-10 | not yet | not checked yet |
| `feedback-02` (summaries to the CRM record) | not yet | not yet | waits on decision 1 |
| `feedback-03` (replies to Spanish-speaking customers drafted in English) | not yet | not yet | cause not known yet |

## 5. Next review

2026-11-30. Overdue items: Tracker: sales team · call summary assistant, review date 2026-11-12; `feedback-02`, follow-up date 2026-11-12.
