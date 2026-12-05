# Prompt sheet

Map of RemedIA LLM calls: agent family → role → which labeled segments are inserted → which blocks fill `CONTEXT`.

Full prompt bodies are not here.

| File | Topic |
|------|-------|
| [`00_architecture.md`](00_architecture.md) | Nine `## SEGMENT […]` layers |
| [`01_role_matrix.md`](01_role_matrix.md) | Role × segment matrix |
| [`02_chart_construction.md`](02_chart_construction.md) | Extract / link calls before the workup |
| [`03_detection.md`](03_detection.md) | Phase-1 detection roles (includes `detection_critic`) |
| [`04_recommendation.md`](04_recommendation.md) | Phase-2 recommendation roles (includes the three recommendation critics) |
| [`05_context_blocks.md`](05_context_blocks.md) | CONTEXT block IDs |
| [`06_special_and_retired.md`](06_special_and_retired.md) | Dose proposal, DTP validity, retired roles |

Read in that order. Matrix marks: Y = usual, O = optional, — = unused. These sheets do not define a policy for undoing an accepted draft.
