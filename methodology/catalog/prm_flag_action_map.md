# PRM → dtp_flag → action
Access experiment freeze: code parent `57014fe1` (`scottish_polypharmacy_full_20261014`).
Source: `FLAG_TO_ACTIONS` / `FLAG_DEFER_TO_PRM` in `prm_dtp_catalog.py` at that revision. PRM 8 is omitted (not on the run schedule).
Machine-readable twin: [`flag_action_catalog.csv`](flag_action_catalog.csv).

## PRM 1 — unnecessary drug therapy
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `duplicate_same_ingredient_orders` | `discontinue` | `discontinue` | — |
| `multi_agent_regimen_simplification` | `combine` | `combine` | — |
| `no_valid_indication` | `discontinue` | `discontinue` | — |
| `non_drug_therapy_more_appropriate` | `discontinue` | `discontinue` | — |
| `redundant_distinct_agent` | `discontinue` | `discontinue` | — |
| `substance_abuse_causing_problem` | `discontinue` | `discontinue` | — |
| `temporary_safety_discontinue` | `discontinue` | `discontinue` | — |
| `treating_avoidable_adr_from_other_med` | `discontinue` | `discontinue` / `replace` | — |

## PRM 2 — additional drug therapy
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `additional_therapy_synergistic` | `add` | `add` | — |
| `condition_requires_initiation` | `add` | `add` | — |
| `escalation_belongs_on_existing_agent` | `none` | `none` | — |
| `needs_adjunct_escalation_add` | `add` | `add` | — |
| `needs_distinct_role_adjunct_add` | `add` | `add` | — |
| `no_safe_additional_therapy` | `none` | `none` | — |
| `preventive_therapy_required` | `add` | `add` | — |
| `problem_due_to_adverse_reaction` | `none` | `none` | — |
| `substitution_after_failure` | `add` | `add` | — |

## PRM 3 — ineffective drug
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `condition_refractory` | `replace` | `replace` / `discontinue` | — |
| `dose_or_exposure_inadequate` | `none` | `none` | 4 |
| `inappropriate_dosage_form` | `replace` | `replace` / `discontinue` | — |
| `not_effective_for_problem` | `replace` | `replace` / `discontinue` | — |
| `not_most_effective_for_indication` | `replace` | `replace` / `discontinue` | — |

## PRM 4 — dosage too low
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `dose_too_low` | `increase_dosage` | `increase_dosage` | — |
| `duration_too_short` | `increase_dosage` | `increase_dosage` | — |
| `interaction_reduces_active_drug` | `increase_dosage` | `increase_dosage` | — |
| `interval_too_infrequent` | `increase_dosage` | `increase_dosage` | — |

## PRM 5 — adverse drug reaction
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `allergic_reaction` | `replace` | `replace` / `discontinue` | — |
| `contraindicated_risk_factors` | `replace` | `replace` / `discontinue` | — |
| `dose_related_toxicity_belongs_in_prm6` | `none` | `none` | 6 |
| `interaction_undesirable_reaction` | `replace` | `replace` / `discontinue` | — |
| `non_dose_related_undesirable_reaction` | `replace` | `replace` / `discontinue` | — |
| `regimen_administered_too_rapidly` | `replace` | `replace` / `discontinue` | — |
| `safer_drug_required` | `replace` | `replace` / `discontinue` | — |
| `unsafe_multi_agent_association` | `replace` | `replace` / `discontinue` | — |

## PRM 6 — dosage too high
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `dose_administered_too_rapidly` | `reduce_dosage` | `reduce_dosage` | — |
| `dose_too_high` | `reduce_dosage` | `reduce_dosage` / `discontinue` | — |
| `duration_too_long` | `reduce_dosage` | `reduce_dosage` / `discontinue` | — |
| `frequency_too_short` | `reduce_dosage` | `reduce_dosage` / `discontinue` | — |
| `interaction_toxic_reaction` | `reduce_dosage` | `reduce_dosage` / `discontinue` | — |

## PRM 7 — non-adherence
| dtp_flag | primary_action | allowed_actions | defer_to_prm |
|----------|----------------|-----------------|--------------|
| `cannot_swallow_or_self_administer` | `replace` | `replace` | — |
| `drug_not_available` | `replace` | `replace` | — |
| `patient_does_not_understand` | `optimize` | `optimize` | — |
| `patient_forgets` | `optimize` | `optimize` | — |
| `patient_prefers_not_to_take_optimize` | `optimize` | `optimize` | — |
| `patient_prefers_not_to_take_replace` | `replace` | `replace` | — |
| `regimen_complexity_combine` | `optimize` | `optimize` | — |
| `too_expensive_optimize` | `optimize` | `optimize` | — |
| `too_expensive_replace` | `replace` | `replace` | — |
