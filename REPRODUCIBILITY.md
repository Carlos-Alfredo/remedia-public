# Numeric checks

Locked evaluation values cited in the Access article.

| Claim | Where to check |
|-------|----------------|
| 305 RemedIA rows; 213 changes / 92 keeps | `results/rows_remedia.csv` (`action_class`) |
| Baseline 306 rows; 259/305 medication-tied accepted | `results/rows_baseline.csv`; drop `scot_09_15` order 1 (`Target Medication: None`) |
| Keep\|discontinue 51.5% vs 72.8% | Same row files |
| 20 handoffs in 14 notes | `results/handoffs/handoff_summary.csv` and `handoff_decisions.csv` |
| Flag→verb map | `methodology/catalog/flag_action_catalog.csv` |
| Raw per-case care plans | `results/care_plans/remedia.xlsx`, `results/care_plans/baseline.xlsx` |
| Dataset notes | `dataset/clinical_notes/` |

Share denominators use medication-tied baseline rows as in the article.
