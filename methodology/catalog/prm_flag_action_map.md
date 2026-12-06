# PRM → dtp_flag → action

From git `57014fe1` (run `scottish_polypharmacy_full_20261014`). Each flag maps to one stamped verb `v(f)`. Phase 2 is locked to that verb; secondary catalog alternatives are not used on this run.

CSV: [`flag_action_catalog.csv`](flag_action_catalog.csv).

## PRM 1 — unnecessary drug therapy

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `duplicate_same_ingredient_orders` | `discontinue` | — |
| `multi_agent_regimen_simplification` | `combine` | — |
| `no_valid_indication` | `discontinue` | — |
| `non_drug_therapy_more_appropriate` | `discontinue` | — |
| `redundant_distinct_agent` | `discontinue` | — |
| `substance_abuse_causing_problem` | `discontinue` | — |
| `temporary_safety_discontinue` | `discontinue` | — |
| `treating_avoidable_adr_from_other_med` | `discontinue` | — |

## PRM 2 — additional drug therapy

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `additional_therapy_synergistic` | `add` | — |
| `condition_requires_initiation` | `add` | — |
| `escalation_belongs_on_existing_agent` | `none` | — |
| `needs_adjunct_escalation_add` | `add` | — |
| `needs_distinct_role_adjunct_add` | `add` | — |
| `no_safe_additional_therapy` | `none` | — |
| `preventive_therapy_required` | `add` | — |
| `problem_due_to_adverse_reaction` | `none` | — |
| `substitution_after_failure` | `add` | — |

## PRM 3 — ineffective drug

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `condition_refractory` | `replace` | — |
| `dose_or_exposure_inadequate` | `none` | 4 |
| `inappropriate_dosage_form` | `replace` | — |
| `not_effective_for_problem` | `replace` | — |
| `not_most_effective_for_indication` | `replace` | — |

## PRM 4 — dosage too low

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `dose_too_low` | `increase_dosage` | — |
| `duration_too_short` | `increase_dosage` | — |
| `interaction_reduces_active_drug` | `increase_dosage` | — |
| `interval_too_infrequent` | `increase_dosage` | — |

## PRM 5 — adverse drug reaction

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `allergic_reaction` | `replace` | — |
| `contraindicated_risk_factors` | `replace` | — |
| `dose_related_toxicity_belongs_in_prm6` | `none` | 6 |
| `interaction_undesirable_reaction` | `replace` | — |
| `non_dose_related_undesirable_reaction` | `replace` | — |
| `regimen_administered_too_rapidly` | `replace` | — |
| `safer_drug_required` | `replace` | — |
| `unsafe_multi_agent_association` | `replace` | — |

## PRM 6 — dosage too high

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `dose_administered_too_rapidly` | `reduce_dosage` | — |
| `dose_too_high` | `reduce_dosage` | — |
| `duration_too_long` | `reduce_dosage` | — |
| `frequency_too_short` | `reduce_dosage` | — |
| `interaction_toxic_reaction` | `reduce_dosage` | — |

## PRM 7 — non-adherence

| dtp_flag | action | defer_to_prm |
|----------|--------|--------------|
| `cannot_swallow_or_self_administer` | `replace` | — |
| `drug_not_available` | `replace` | — |
| `patient_does_not_understand` | `optimize` | — |
| `patient_forgets` | `optimize` | — |
| `patient_prefers_not_to_take_optimize` | `optimize` | — |
| `patient_prefers_not_to_take_replace` | `replace` | — |
| `regimen_complexity_combine` | `optimize` | — |
| `too_expensive_optimize` | `optimize` | — |
| `too_expensive_replace` | `replace` | — |
