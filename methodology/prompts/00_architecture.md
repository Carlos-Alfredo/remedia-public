# Prompt architecture

Every PRM workup model call on the Access experiment path is one template whose labeled parts appear in a fixed order. Empty parts are omitted. The manuscript names these as Default, Focus, Scope, Coordination, PRM (DTP-fields calibration), Action, Flag, Context, and Output.

In the live assembler each part is emitted as:

```text
## SEGMENT [<NAME>]
<body>
```

`DEFAULT` is chosen by **agent role**. Other segments are overlays that must not restate another layer’s domain. A role may leave a segment unwired (never inserted), even though the nine names exist in the architecture.

## The nine segments

| Segment | Owns | Must not restate |
|---------|------|------------------|
| **DEFAULT** | Process contract for this role | FOCUS criteria, SCOPE bounds, COORD history, PRM calibrations, FLAG nuance |
| **FOCUS** | Clinical target framing | Action verbs, preferred `none` outcome, PRM calibrations, FLAG nuance |
| **SCOPE** | Module/wave bounds | FOCUS prioritization, COORD history, cause menus, verbs |
| **COORD** | Cross-pass / same-wave sequencing | FOCUS, SCOPE, PRM menus, verbs |
| **PRM** | Category calibration (e.g. scope-exit on passes 1–2) | FOCUS criteria, ACTION mechanics, OUTPUT schema |
| **ACTION** | Locked verb and field mechanics (`v(f)`) | FOCUS, SCOPE, COORD, PRM, OUTPUT schema |
| **FLAG** | Cause-fit nuance for the locked `dtp_flag` | Preferred `none` outcome, PRM calibrations, ACTION mechanics |
| **CONTEXT** | Clinical and enrichment evidence | Process contracts, ACTION locks, OUTPUT schemas |
| **OUTPUT** | Return contract | DEFAULT process, FOCUS, SCOPE, COORD, PRM, ACTION |

## Assembly rules (experiment path)

1. **First actor builds `CONTEXT` once** for an attempt. Critics and revision actors inherit that `## SEGMENT [CONTEXT]` string.
2. **Empty overlay → omitted.** A missing COORD or PRM header is normal when the builder returns an empty body.
3. **Chart construction** (extract, linking) uses a lighter labeling pattern — see [`02_chart_construction.md`](02_chart_construction.md).
4. **Pass number** (causes 1–7) changes FOCUS / SCOPE / PRM / ACTION / CONTEXT *bodies*. Which segment *slots* are wired is role-specific (see [`01_role_matrix.md`](01_role_matrix.md)): detection actors never get COORD; recommendation actors never get PRM; PRM calibration is omitted on pass 4 when the body is empty.

## COORD and PRM on this run

| Segment | Used? | Where |
|---------|-------|-------|
| **COORD** | Yes | Recommendation actor/revision when history triggers fire (always on pass 2); detection critic on pass 2 only. Not on detection actors. |
| **PRM** | Yes | Detection actor/revision/critic when calibration text is non-empty (empty on pass 4). Not on recommendation roles. |
