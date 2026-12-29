# Linking — diagnosis → diagnosis

Git `57014fe1` · `chart_links._list_prompt` · pair `diagnosis_diagnosis`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- causes: the focus diagnosis is a cause of the target diagnosis.
- complicates: the focus diagnosis makes the target diagnosis worse or harder to treat, and is not simply its cause.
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
| `causes` | `caused_by` | this diagnosis is caused by the focus diagnosis |
| `complicates` | `complicated_by` | this diagnosis is made worse or harder to treat by the focus diagnosis |
