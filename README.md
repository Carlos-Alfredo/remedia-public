# RemedIA — public evaluation artifacts

Companion archive for the IEEE Access manuscript on RemedIA (cause-locked pharmacotherapy workup).

**Repository:** [github.com/Carlos-Alfredo/remedia-public](https://github.com/Carlos-Alfredo/remedia-public)

**Compared arms:** RemedIA vs an Ong-inspired per-medication single-prompt baseline.

**Not published here:** private RemedIA source (`med-agents`) and full per-run `llm_io.jsonl` trees.

---

## Manuscript → file index (Access)

Every `\cite{remediapublic}` / Supplementary Materials / Data availability pointer maps here:

| Manuscript claim | Path |
|------------------|------|
| Graded recommendation rows (four labels) | [`evaluation/derived/rows_remedia.csv`](evaluation/derived/rows_remedia.csv) · [`rows_baseline.csv`](evaluation/derived/rows_baseline.csv) |
| Evaluation tables | [`evaluation/tables/`](evaluation/tables/) |
| Specialist workbooks | [`specialist_workbooks/`](specialist_workbooks/) |
| Flag → action catalog | [`methods/catalog/flag_action_catalog.csv`](methods/catalog/flag_action_catalog.csv) |
| Prompt sheet (roles × segments) | [`methods/prompts/`](methods/prompts/) |
| Handoff script, candidates, decisions | [`evaluation/handoffs/`](evaluation/handoffs/) |
| Figure sources used in the Access PDF | [`figures/`](figures/) (chart construction, PW overview/loop, Correct/Unaccepted pairs, case-4 handoff) |
| Teaching vignettes (`scot_09_01`–`26`) | [`vignettes/clinical_notes/`](vignettes/clinical_notes/) |

---

## Layout

```
specialist_workbooks/     Graded Excel returned by the specialist
evaluation/derived/       One CSV row per recommendation
evaluation/handoffs/      Later recommendations that use an earlier acceptance
evaluation/tables/        Aggregates backing Results
vignettes/clinical_notes/ Input notes scot_09_01–26
methods/catalog/          Flag → verb catalog
methods/prompts/          Prompt sheet: roles, segments, CONTEXT blocks
figures/                  Manuscript figure sources
```

---

## Citation

Cite `https://github.com/Carlos-Alfredo/remedia-public` (`remediapublic` in the manuscript bibliography).
