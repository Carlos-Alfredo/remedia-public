# Linking — diagnosis → exam

Git `57014fe1` · `chart_links._list_prompt` · pair `diagnosis_exam`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- evidence_uncontrolled: the result shows the focus diagnosis is active or not controlled.
- evidence_controlled: the result shows the focus diagnosis is present and currently controlled.
- risk_marker: the result marks risk for the focus diagnosis and is not direct evidence that it is active.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (diagnosis): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake values

Inserted into the [Handshake template](handshake.md).

| `{relation}` | `{inverse}` | `{inverse_meaning}` |
|---|---|---|
| `evidence_uncontrolled` | `uncontrolled_evidence_for` | this result shows the focus diagnosis is active or not controlled |
| `evidence_controlled` | `controlled_evidence_for` | this result shows the focus diagnosis is present and currently controlled |
| `risk_marker` | `risk_marker_for` | this result marks risk for the focus diagnosis and is not direct evidence that it is active |
