# RemedIA public archive

Supplementary materials for the IEEE Access article on RemedIA (cause-locked pharmacotherapy workup).

**Arms:** RemedIA vs an Ong-inspired per-medication baseline.  
**Cite:** `https://github.com/Carlos-Alfredo/remedia-public` (`remediapublic` in the article bibliography).

Private pipeline source is not included.

## Layout

| Folder | Contents |
|--------|----------|
| [`methodology/`](methodology/) | Prompt-sheet maps and flag→verb catalog |
| [`results/`](results/) | Graded recommendation rows and handoff decisions |
| [`vignettes/`](vignettes/) | Teaching notes used as evaluation input (not authored here) |

## Methodology

| Path | Role |
|------|------|
| [`methodology/prompts/`](methodology/prompts/) | Structural map of agent roles, prompt segments, and CONTEXT blocks (not full prompt bodies) |
| [`methodology/catalog/flag_action_catalog.csv`](methodology/catalog/flag_action_catalog.csv) | Flag → allowed action assignment |

## Results

| Path | Role |
|------|------|
| [`results/rows_remedia.csv`](results/rows_remedia.csv) | 305 RemedIA rows with four-label specialist grades |
| [`results/rows_baseline.csv`](results/rows_baseline.csv) | 306 baseline rows with specialist grades |
| [`results/handoffs/`](results/handoffs/) | Handoff candidates, keep/reject decisions with reasons, and summary counts |

## Dataset notes

Teaching vignettes under `vignettes/clinical_notes/` come from the Scottish Government Polypharmacy Guidance (Open Government Licence). This archive redistributes only the vignette texts used in the evaluation. See [`vignettes/DATA_NOTICE.md`](vignettes/DATA_NOTICE.md). The guidance itself is cited in the article; we are not the data publisher.
