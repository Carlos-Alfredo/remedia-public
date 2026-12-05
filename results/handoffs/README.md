# Handoffs

A handoff is a later RemedIA change whose text uses an earlier acceptance in the same note as a chart fact (product added/replaced, or stopped and stated as stopped).

| File | Contents |
|------|----------|
| `handoff_candidates.csv` | String-match candidates. `kind=a`: later text uses an added/replaced product; `kind=b`: uses a stopped product. One later row can have more than one product link. |
| `handoff_decisions.csv` | Keep (`yes`/`no`) and a one-line reason per product link. |
| `handoff_summary.csv` | Locked counts. |

**Article count (20 in 14 notes):** unique `(case,order)` with `kept=yes` in `handoff_decisions.csv`. That matches the Access handoff table. Product-link rows are more numerous than 20 when one later draft cites two earlier products.

The count does not separate the rewritten chart from the acceptance list in the prompt.
