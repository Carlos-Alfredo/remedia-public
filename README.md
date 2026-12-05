# RemedIA public archive

Supplementary materials for the IEEE Access article on RemedIA (cause-locked pharmacotherapy workup).

**Arms:** RemedIA vs an Ong-inspired per-medication baseline.  
**Cite:** `https://github.com/Carlos-Alfredo/remedia-public` (`remediapublic` in the article bibliography).

Private pipeline source is not included.

## Folders

| Folder | Role |
|--------|------|
| [`methodology/`](methodology/) | Prompt-sheet maps and flag→verb catalog used by RemedIA |
| [`results/`](results/) | Graded recommendation rows, handoffs, and raw per-case care-plan outputs |
| [`dataset/`](dataset/) | Teaching notes used as evaluation input (not authored here) |

## Methodology

| Path | Contents |
|------|----------|
| [`methodology/prompts/`](methodology/prompts/) | Structural map of agent roles, prompt segments, and CONTEXT blocks (not full prompt bodies) |
| [`methodology/catalog/flag_action_catalog.csv`](methodology/catalog/flag_action_catalog.csv) | Detection flag → locked action |

## Results

| Path | Contents |
|------|----------|
| [`results/rows_remedia.csv`](results/rows_remedia.csv) | Graded RemedIA recommendations (four specialist labels) |
| [`results/rows_baseline.csv`](results/rows_baseline.csv) | Graded baseline recommendations |
| [`results/handoffs/`](results/handoffs/) | Handoff candidates, keep/reject decisions with reasons, summary |
| [`results/care_plans/remedia.xlsx`](results/care_plans/remedia.xlsx) | Raw RemedIA care-plan output; one sheet per case (`scot_09_01`–`26`) |
| [`results/care_plans/baseline.xlsx`](results/care_plans/baseline.xlsx) | Raw baseline care-plan output; one sheet per case |

## Dataset

Teaching notes under [`dataset/clinical_notes/`](dataset/clinical_notes/) are from the Scottish Government *Polypharmacy Guidance* (Open Government Licence). This archive redistributes only the vignette texts used in the evaluation. See [`dataset/DATA_NOTICE.md`](dataset/DATA_NOTICE.md). We are not the data publisher.
