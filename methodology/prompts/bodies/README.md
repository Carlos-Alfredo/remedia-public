# Prompt bodies

Segment text for run `scottish_polypharmacy_full_20261014` (git `57014fe1`). Maps in the parent folder stay the index; this tree holds the full extraction and linking prompts and the wording the assembler emitted on the live PRM 1–7 path.

Placeholders such as `{health_problem}` and `{medication}` mark chart fields filled at call time. Case CONTEXT dumps are omitted.

| Path | Segment | Notes |
|------|---------|-------|
| [`extraction/`](extraction/README.md) | Full prompt | Collect and Check per bucket, demographics, prevention review, exam banding |
| [`linking/`](linking/README.md) | Full prompt | List prompt per pair type and the Handshake template |
| [`defaults/`](defaults/) | DEFAULT | One file per live detection / recommendation role |
| [`overlays/focus.md`](overlays/focus.md) | FOCUS | Condition / prevention / symptomatic / medication patterns |
| [`overlays/scope.md`](overlays/scope.md) | SCOPE | Pass-specific bounds |
| [`overlays/coord.md`](overlays/coord.md) | COORD | Pass-2 critic and recommendation triggers |
| [`prm_calibration/`](prm_calibration/) | PRM | Passes 1–7; pass 4 empty (segment omitted) |
| [`flag/`](flag/) | FLAG | Per-PRM `dtp_flag` focus copy |
| [`action/templates.md`](action/templates.md) | ACTION | Locked `v(f)` templates |
| [`output/detection.md`](output/detection.md) | OUTPUT | Detection JSON contract |
| [`output/recommendation.md`](output/recommendation.md) | OUTPUT | Phase-2 schema render per locked verb |

Not in this tree: enrichment-only actors, PRM 8, retired roles, per-case CONTEXT.
