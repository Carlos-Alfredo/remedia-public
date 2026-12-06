# Claim → path map

How to check the Access article’s archive claims against this tree.

| Manuscript claim | Path / how to check | Status |
|------------------|---------------------|--------|
| Three folders: methodology, results, dataset | Root layout | Present |
| Prompt-sheet maps | `methodology/prompts/` | Present; structural maps, not full prompt bodies |
| Flag→verb catalog \(v(f)\); flags per PRM | `methodology/catalog/prm_flag_action_map.md` and `flag_action_catalog.csv` (freeze `57014fe1`, PRMs 1–7) | Present; every graded RemedIA `flag` is in the map and its `action_class` is in `allowed_actions` |
| Prompt sheet names critics; no policy for undoing an accepted draft | Critics in `methodology/prompts/03_detection.md`, `04_recommendation.md`; no undo procedure in those sheets | Critics present; undo policy absent |
| COORD / PRM used on experiment path | `methodology/prompts/00_architecture.md` and `01_role_matrix.md` (freeze `57014fe1`) | COORD on recommendation (+ detection critic pass 2); PRM on detection (omit pass 4); not swapped across phases |
| Four specialist labels before Correct∪Acceptable fusion | `results/rows_*.csv` column `rec_evaluation` (Correct / Acceptable / Debatable / Incorrect). RemedIA also has `dtp_evaluation` | Present |
| 305 RemedIA rows; 213 changes / 92 keeps | `results/rows_remedia.csv` (`action_class`) | 305 rows; 25 cases (no graded RemedIA rows for `scot_09_15`; article: 25 notes with RemedIA output) |
| 306 baseline rows; case 15 untied keep excluded from share denominators | `results/rows_baseline.csv`; drop `scot_09_15` order 1 | Present |
| Handoff decisions with reasons; 20 later recommendations in 14 notes | `results/handoffs/`: count unique `(case,order)` with `kept=yes` in `handoff_decisions.csv` (see that folder’s README) | 20 rows / 14 notes |
| Case 4 linagliptin → gliclazide handoff | `rows_remedia.csv` `scot_09_04` orders 11–12; also `care_plans/remedia.xlsx` sheet `scot_09_04` | Present |
| Raw per-case care plans, both arms | `results/care_plans/remedia.xlsx`, `baseline.xlsx` (sheet = case id) | 26 sheets each |
| Teaching notes under OGL; authors not the publisher | `dataset/clinical_notes/`, `dataset/DATA_NOTICE.md` | 26 notes |

Case-ID join: `dataset/clinical_notes/scot_09_XX.txt` ↔ care-plan sheet names ↔ `case` in the row CSVs (RemedIA graded rows omit `scot_09_15`).
