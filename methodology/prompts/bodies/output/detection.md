# OUTPUT — detection

Git `57014fe1` · `DETECTION_OUTPUT_CONTRACT`

```text
## SEGMENT [OUTPUT]
Return ONLY JSON with four fields:
- fact_error (boolean): true if detection contradicts chart facts in context.
- fact_error_explanation (string)
- logic_error (boolean): true if dtp_flag/cause selection is inconsistent with
  dtp_explanation or evidence, the selected cause is wrong for the described problem,
  or a clear problem in this PRM category is missed when dtp_flag is "none"
  **and no PRM scope-exit/deferral or FLAG cause-fit overlay covers that case**.
  Do **not** set logic_error merely for reasons that a PRM or FLAG segment explicitly
  calibrates as acceptable (e.g. persistent symptoms under scope-exit; common empiric
  complementary stacks under covering-combine flags).
- logic_error_explanation (string)

When both errors are false, detection is accepted. Do not evaluate treatment recommendations.
```
