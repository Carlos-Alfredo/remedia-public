# Handoffs

A handoff is a changed RemedIA row (after the first acceptance in its note) whose text uses an earlier acceptance as a chart fact.

| File | Contents |
|------|----------|
| `handoff_candidates.csv` | Proposed handoffs from string match on graded rows |
| `handoff_decisions.csv` | Keep/reject with a one-line reason |
| `handoff_summary.csv` | Counts from kept candidates |

The summary count does not separate the rewritten chart from the acceptance list in the prompt.
