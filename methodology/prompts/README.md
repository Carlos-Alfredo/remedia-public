# Prompt sheet

Segment map for RemedIA LLM calls on run `scottish_polypharmacy_full_20261014` (git `57014fe1`). Full prompt bodies are not in this repo.

| File | Topic |
|------|-------|
| [`00_architecture.md`](00_architecture.md) | The nine `## SEGMENT […]` layers |
| [`01_role_matrix.md`](01_role_matrix.md) | Role × segment matrix for that run |
| [`02_chart_construction.md`](02_chart_construction.md) | Extract / link calls before the workup |
| [`03_detection.md`](03_detection.md) | Phase-1 detection roles |
| [`04_recommendation.md`](04_recommendation.md) | Phase-2 recommendation roles |
| [`05_context_blocks.md`](05_context_blocks.md) | CONTEXT block IDs |

Read in that order. Marks: **Y** = used on this run, **O** = only when the assembler has content, **—** = not wired on this path. There is no documented rule here for undoing an accepted draft.
