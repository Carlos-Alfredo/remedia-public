# Linking — medication → medication

Git `57014fe1` · `chart_links._list_prompt` · pair `medication_medication`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- duplicate: the two medications overlap in indication or effect enough to be therapeutic duplicates.
- combination_candidate: the two medications are a recognized useful combination for the same problem.
- interaction_risk: using them together creates a clinically important interaction or additive harm.
- synergistic: together they produce a greater therapeutic effect than either alone.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (medication): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake values

Inserted into the [Handshake template](handshake.md).

| `{relation}` | `{inverse}` | `{inverse_meaning}` |
|---|---|---|
| `duplicate` | `duplicate` | this medication duplicates the focus medication's indication or effect |
| `combination_candidate` | `combination_candidate` | this medication is a recognized useful combination with the focus medication |
| `interaction_risk` | `interaction_risk` | using this medication with the focus medication creates a clinically important interaction or additive harm |
| `synergistic` | `synergistic` | this medication and the focus medication produce a greater therapeutic effect together than either alone |
