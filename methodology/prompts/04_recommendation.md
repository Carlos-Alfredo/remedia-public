# Recommendation prompts (phase 2)

Draft at most one change that resolves the locked phase-1 DTP under the stamped verb `a = v(f)`.

Assembler on that run (git `57014fe1`): `_assemble_locked_phase2_bundle`.

## `recommendation_actor`

| Segment | What is inserted |
|---------|------------------|
| **DEFAULT** | Phase-2 contract: do not re-hunt DTPs; verb must match ACTION |
| **FOCUS** | Same clinical target framing as detection |
| **SCOPE** | Pass / module bounds |
| **COORD** | O — `build_coord_trigger_segment` from history triggers; always non-empty on pass 2 |
| **PRM** | — not assembled in phase 2 |
| **ACTION** | Y — the single stamped verb `v(f)` for the locked flag (see [`../catalog/prm_flag_action_map.md`](../catalog/prm_flag_action_map.md)) |
| **FLAG** | O — flag addendum when catalog triggers fire |
| **CONTEXT** | Generation-actor blocks + phase-1 result facts |
| **OUTPUT** | Recommendation JSON schema |

## `recommendation_revision_actor`

Same clinical overlays; **DEFAULT** is the revision contract; **ACTION** re-embedded; **CONTEXT** inherited. COORD/PRM same as the actor (COORD optional; PRM unused).

## Recommendation critics

Share inherited **CONTEXT** and optional **FLAG**. They do not open FOCUS / SCOPE / COORD / PRM / ACTION as full overlays. Return contracts are unlabeled (not `## SEGMENT [OUTPUT]`).

| Role | DEFAULT owns | Fails on |
|------|--------------|----------|
| `recommendation_grounding_critic` | Chart identity / invention only | Invented meds, wrong line identity, hallucinated chart facts |
| `recommendation_coverage_critic` | Stakeholder coverage for the locked DTP | Missing coverage the locked flag requires |
| `recommendation_safety_critic` | Net clinical harm / safety checklist | Barrier contraindications, compounding harm, unsafe exposure |

## Always implied in phase 2

1. **Phase-1 result** — locked `dtp_flag` + four-field problem record.
2. **ACTION lock** — code-stamped verb(s) for that flag.
3. **Updated chart state** — earlier acceptances via chart / prior-rec blocks inside CONTEXT.

Deterministic ActionFit / format checks sit beside these critics in code (`Gate`); they are not LLM roles.

Bodies for these roles: [`bodies/defaults/`](bodies/defaults/), ACTION in [`bodies/action/templates.md`](bodies/action/templates.md), FLAG in [`bodies/flag/`](bodies/flag/), recommendation OUTPUT in [`bodies/output/recommendation.md`](bodies/output/recommendation.md).
