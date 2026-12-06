# FOCUS segment patterns

Git `57014fe1` · `_detection_focus_body` (via `build_focus_trigger_segment`)

PRM 1–2 pick condition / prevention / symptomatic from the health-problem label. PRM 3–7 use medication focus. Emitted as `## SEGMENT [FOCUS]`.

## Focus type: `condition`

```text
## SEGMENT [FOCUS]
Analysis focus: HP
Focus on the TARGET MEDICATION: {medication} for the **health problem**: {health_problem}.
- Identify DTPs against the target health problem and its linked regimen as a whole.
- Judge whether the health problem is controlled, refractory, or undertreated using symptoms, associated exams/labs, and disease enrichment — not MAR presence alone.
- Weigh medication adverse-effect / interaction enrichment when it affects suitability of linked agents for this condition.
FOCUS states clinical criteria only — it never selects or ranks action verbs. The verb and its field mechanics belong to the ACTION segment (and the ACTION LOCK when present); PRM category boundaries and flag nuance belong to the PRM / FLAG segments. If a criterion here seems to point at a different verb, apply it as clinical reasoning inside the locked action rather than changing the action.
```

## Focus type: `prevention`

```text
## SEGMENT [FOCUS]
Analysis focus: Prevention
Focus on the TARGET MEDICATION: {medication} for **preventive pharmacotherapy** in the domain: {health_problem}.
- Identify DTPs against protocol eligibility, risk reduction, and prophylaxis goals.
- Judge whether the current prophylactic agent remains appropriate for this patient's risk–benefit (including bleeding/toxicity risk and relevant exams) — not merely whether a prevention drug is present.
- A safer or more appropriate agent for the **same prevention-protocol goal** is in scope; do not require the same pharmacologic mechanism.
FOCUS states clinical criteria only — it never selects or ranks action verbs. The verb and its field mechanics belong to the ACTION segment (and the ACTION LOCK when present); PRM category boundaries and flag nuance belong to the PRM / FLAG segments. If a criterion here seems to point at a different verb, apply it as clinical reasoning inside the locked action rather than changing the action.
```

## Focus type: `symptomatic`

```text
## SEGMENT [FOCUS]
Analysis focus: Symptomatic
Focus on the TARGET MEDICATION: {medication} for **symptomatic pharmacotherapy** ({health_problem}).
- Identify DTPs against the documented target symptom(s) and symptom-control goal.
- Use associated exams and adverse-effect enrichment when they explain persistent symptoms or drug-related symptom burden.
- A failed procedure or an abnormal exam for these lines is uncontrolled evidence. It still needs a drug role when no linked agent addresses it.
FOCUS states clinical criteria only — it never selects or ranks action verbs. The verb and its field mechanics belong to the ACTION segment (and the ACTION LOCK when present); PRM category boundaries and flag nuance belong to the PRM / FLAG segments. If a criterion here seems to point at a different verb, apply it as clinical reasoning inside the locked action rather than changing the action.
```

## Focus type: `medication`

```text
## SEGMENT [FOCUS]
Analysis focus: Medication
Focus on the TARGET MEDICATION: {medication} (medication-level DTP; documented indications are supporting context).
- Identify DTPs for the target medication line; treat indications as supporting facts.
- Weigh associated labs for safety **and** effectiveness: cultures / organism results,
  inflammatory response markers (e.g. WBC trend, fever), and drug-level monitoring —
  not monitoring chemistries alone when culture or response evidence is present.
- Weigh adverse-effect research and interaction context for this line.
FOCUS states clinical criteria only — it never selects or ranks action verbs. The verb and its field mechanics belong to the ACTION segment (and the ACTION LOCK when present); PRM category boundaries and flag nuance belong to the PRM / FLAG segments. If a criterion here seems to point at a different verb, apply it as clinical reasoning inside the locked action rather than changing the action.
```
