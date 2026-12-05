# Role × segment matrix

Access experiment path only (`scottish_polypharmacy_full_20261014`, code parent `57014fe1`): PRM passes 1–7 after chart extract/link. Marks: **Y** usual, **O** optional/trigger-gated or empty-omitted, **—** not wired on this path, **U** unlabeled prose (not a `## SEGMENT` wrapper).

## Chart construction (outside PRM `ROLE_*` set)

See [`02_chart_construction.md`](02_chart_construction.md).

## Detection (phase 1)

| Role | DEFAULT | FOCUS | SCOPE | COORD | PRM | ACTION | FLAG | CONTEXT | OUTPUT |
|------|:-------:|:-----:|:-----:|:-----:|:---:|:------:|:----:|:-------:|:------:|
| `detection_actor` | Y | Y | Y | — | O | — | — | Y | Y |
| `detection_revision_actor` | Y | Y | Y | — | O | — | — | Y† | Y |
| `detection_critic` | Y | Y | Y | O‡ | O | — | O | Y† | Y |

† Prefer inherited first-actor CONTEXT.  
‡ COORD on the critic is non-empty only for pass 2 on this path (`build_coord_trigger_segment`, `phase="detection"`).

Detection never receives **ACTION**. Live detection actors use `build_prm1_hp_detection_prompt` / `build_prm2_health_problem_detection_prompt` / `build_prm_detection_prompt` — none of those call COORD.

## Recommendation (phase 2)

| Role | DEFAULT | FOCUS | SCOPE | COORD | PRM | ACTION | FLAG | CONTEXT | OUTPUT |
|------|:-------:|:-----:|:-----:|:-----:|:---:|:------:|:----:|:-------:|:------:|
| `recommendation_actor` | Y | Y | Y | O§ | — | Y | O | Y | Y |
| `recommendation_revision_actor` | Y | Y | Y | O§ | — | Y | O | Y† | Y |
| `recommendation_grounding_critic` | Y | — | — | — | — | — | O | Y† | U |
| `recommendation_coverage_critic` | Y | — | — | — | — | — | O | Y† | U |
| `recommendation_safety_critic` | Y | — | — | — | — | — | O | Y† | U |

§ COORD from `_assemble_locked_phase2_bundle` → `build_coord_trigger_segment` (always non-empty on pass 2). **PRM** is not assembled in phase 2.

## Role → job

| Role | Job |
|------|-----|
| `detection_actor` | Decide whether a DTP in this pass applies; pick cause flag; no treatment verb |
| `detection_revision_actor` | Rewrite detection after critic rejection |
| `detection_critic` | Fact/logic check on detection JSON only |
| `recommendation_actor` | Draft one action under the stamped verb for the locked flag |
| `recommendation_revision_actor` | Rewrite draft after critic rejection |
| `recommendation_grounding_critic` | Chart identity / invention only |
| `recommendation_coverage_critic` | Stakeholder coverage for the locked DTP only |
| `recommendation_safety_critic` | Net clinical harm / safety checklist |
