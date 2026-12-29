# Linking — medication → issue

Git `57014fe1` · `chart_links._list_prompt` · pair `medication_issue`

## List — `link.list`

```text
Assign one relation to every target from the chart lines below. Return one row per target id.
The relation is the link from the focus to that target. Do not use a label outside the list.
Relations:
- treats: the focus medication is used to treat this issue.
- prevents: the focus medication is used to prevent this issue.
- manages: the focus medication is used to control or support this issue.
- worsens: the focus medication makes this issue worse.
- causes: the focus medication causes or contributes to this issue.
- unrelated: none of the relations above apply. A true statement about only one item, or a generic description that does not tie these two items together, is unrelated.
Focus (medication): {focus_name}. {focus_detail}
Targets:
- {target_id}: {target_name} {target_detail}
Return JSON: {"rows":[{"id":"<target id>","relation":"<label>","reason":"one sentence from these chart lines, or empty when unrelated"}]}
```

## Handshake

None. Links proposed by the List call are stored as they are.
