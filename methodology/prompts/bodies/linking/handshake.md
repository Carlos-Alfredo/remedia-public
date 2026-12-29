# Linking — Handshake

Git `57014fe1` · `chart_links._handshake_prompt`

One call for each proposed link. `{relation}` and `{reason}` come from the List call. `{inverse}` and `{inverse_meaning}` are in the table of each pair file. The link is kept only when `confirm` is `true`.

## `link.handshake`

```text
You are the target. Confirm the proposed link only if this target's chart line supports the inverse label. Do not invent a different relation.
Proposed focus relation: {relation}. Inverse you must accept: {inverse}.
Inverse meaning: {inverse_meaning}.
Proposed reason: {reason}
Target ({target_kind}): {target_name}. {target_detail}
Focus ({focus_kind}): {focus_name}. {focus_detail}
Return JSON: {"confirm": true|false, "reason":"one sentence from this chart line"}
```
