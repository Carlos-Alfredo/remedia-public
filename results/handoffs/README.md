# Handoffs

A handoff is a later RemedIA change whose text uses an earlier acceptance in the same note as a chart fact (product added/replaced, or stopped and stated as stopped).

| File | Contents |
|------|----------|
| `handoff_candidates.csv` | String-match candidates. `kind=a`: later text uses an added/replaced product; `kind=b`: uses a stopped product. One later row can have more than one product link. |
| `handoff_decisions.csv` | Keep (`yes`/`no`) and a one-line reason per product link. |
| `handoff_classes.csv` | One class for each kept later recommendation. |
| `handoff_summary.csv` | Locked counts. |

**Article count (20 in 14 notes):** unique `(case,order)` with `kept=yes` in `handoff_decisions.csv`. Product-link rows are more numerous than 20 when one later draft cites two earlier products.

The article groups those 20 recommendations by how the later recommendation used the earlier acceptance:

| Class | Occurrences |
|-------|------------:|
| `stop_removes_reason`: an earlier stop removes the reason for another medication, and the later recommendation stops that medication | 3 |
| `duplicate_or_covered_role`: the new medication duplicates another medication or already covers its role, and the later recommendation changes that other medication | 5 |
| `regimen_fit`: the later recommendation fits the regimen to the medication just added or switched in | 9 |
| `risk_or_interaction`: the new medication creates a risk or an interaction, and the later recommendation responds to it | 3 |

`scot_09_10` order 7 is in `duplicate_or_covered_role` and also states that duloxetine was stopped.

The count does not separate the rewritten chart from the acceptance list in the prompt.
