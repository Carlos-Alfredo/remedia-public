# Linking — medication → exam

Git `57014fe1` · `chart_links._list_prompt` · pair `medication_exam`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- treats: the focus medication is given to correct the abnormality this exam measures.
- prevents: the focus medication is used to prevent the abnormality this exam measures.
- manages: the focus medication is titrated or monitored with this exam.
- worsens: the focus medication makes the measured abnormality worse.
- causes: the focus medication causes or contributes to the measured abnormality.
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
| `treats` | `treats` | the focus medication is given to correct the abnormality this exam measures |
| `prevents` | `prevents` | the focus medication is used to prevent the abnormality this exam measures |
| `manages` | `manages` | the focus medication is titrated or monitored with this exam |
| `worsens` | `worsens` | the focus medication makes the measured abnormality worse |
| `causes` | `causes` | the focus medication causes or contributes to the measured abnormality |
