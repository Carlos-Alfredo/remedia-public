# Detection prompts (phase 1)

Identify a drug-therapy problem (DTP) and cause flag for the current focus. No treatment verb.

Builders on that run (git `57014fe1`): `build_prm1_hp_detection_prompt`, `build_prm2_health_problem_detection_prompt`, `build_prm_detection_prompt`, `_build_detection_critic_prompt`.

## `detection_actor`

| Segment | What is inserted |
|---------|------------------|
| **DEFAULT** | Phase-1 detection contract: cause only |
| **FOCUS** | Target framing for this focus |
| **SCOPE** | Pass bounds for this cause class |
| **COORD** | — not called on these builders |
| **PRM** | O — `build_prm_detection_calibration_segment`; omitted when the body is empty (pass 4) |
| **ACTION** | — |
| **FLAG** | — |
| **CONTEXT** | Chart + enrichment blocks (see [`05_context_blocks.md`](05_context_blocks.md)) |
| **OUTPUT** | Detection JSON schema |

## `detection_revision_actor`

Same clinical overlays as the first actor; **DEFAULT** swaps to the revision contract. **CONTEXT** inherited. Still no COORD.

## `detection_critic`

| Segment | What is inserted |
|---------|------------------|
| **DEFAULT** | Phase-1 critic contract |
| **FOCUS** / **SCOPE** | Same pattern as actor |
| **COORD** | O — `build_coord_trigger_segment(..., phase="detection")`; non-empty only on pass 2 on this path |
| **PRM** | O — same calibration source as the actor; empty on pass 4 |
| **FLAG** | O — cause-fit nuance when the locked flag has critic text |
| **ACTION** | — |
| **CONTEXT** | Inherited first-actor CONTEXT when available |
| **OUTPUT** | Critic JSON: `fact_error` / `logic_error` |

Critic instruction order: `DEFAULT → FOCUS → SCOPE → COORD → PRM → FLAG → OUTPUT`.

## Pass-dependent content

| Pass | Typical CONTEXT emphasis | PRM calibration on this path |
|------|--------------------------|------------------------------|
| 1 | Linked problems, sibling lines, history | Non-empty |
| 2 | Regimen coverage, prior adds | Non-empty; critic COORD can fire |
| 3 | Indications, sibling lines | Non-empty |
| 4 | Current dose, organ limits | Empty → PRM segment omitted |
| 5 | Adverse-effect profile | Non-empty |
| 6 | Dose intensity vs risk | Non-empty |
| 7 | Adherence barriers | Non-empty |

## Hard exclusions

- No **ACTION** segment.
- Critic must not invent treatment recommendations.

Bodies for these roles: [`bodies/defaults/`](bodies/defaults/), overlays under [`bodies/overlays/`](bodies/overlays/), calibration in [`bodies/prm_calibration/`](bodies/prm_calibration/), detection OUTPUT in [`bodies/output/detection.md`](bodies/output/detection.md).
