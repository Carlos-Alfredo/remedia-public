# COORD segment patterns

Git `57014fe1` · `build_coord_trigger_segment`

Detection actors on this run do not get COORD. The detection critic can on pass 2. Recommendation actors get COORD when triggers fire.

## Pass 2 detection

```text
## SEGMENT [COORD]
LATER-PRM COORDINATION (PRM 2 is last HP-scoped wave — never reopen earlier PRMs; do not defer missing acquisition to med-scoped PRMs 3–8):
- Multi-agent N→1 regimen simplification belonged to PRM 1 and already ran — it is not a problem for this PRM to detect.
- Prefer an add-oriented cause when «{health_problem}» has an uncovered initiation, adjunct, synergistic, or post-failure coverage need — even if a linked agent is also weak (med-scoped PRMs may later replace/discontinue/intensify that line).
- Prefer dtp_flag "none" / stop causes only when no uncovered acquisition need remains for «{health_problem}» (not merely because a linked agent looks wrong or underdosed).
```

## Pass 2 recommendation with prior PRM1

```text
## SEGMENT [COORD]
PRM 1 COORDINATION (do not duplicate or counteract prior PRM 1 actions for «{health_problem}»):
- Review PRM 1 recommendations in context before proposing an add.
- Do not re-add medications PRM 1 discontinues or merges.
- An add is valid only when it resolves the phase-1 DTP flag — not to reopen indication gaps already ruled out.

LATER-PRM COORDINATION (PRM 2 is last HP-scoped wave — never reopen earlier PRMs; do not defer missing acquisition to med-scoped PRMs 3–8):
- When «{health_problem}» has an uncovered class, combination role, or synergistic need, **add** that therapy here. Linked agents that are wrong, weak, or toxic may be cleaned up by later med-scoped PRMs — do not skip the add to wait for replace/discontinue/intensify.
- Multi-agent N→1 regimen simplification belonged to PRM 1 and already ran — prefer action "none" for that consolidation gap only; do not invent a backward deferral.
- Prefer action "none" only when no true missing/synergistic class remains for «{health_problem}» (not merely because a linked agent is imperfect).

DUPLICATE CHECK:
- Do not recommend medications already on the patient's chart for any indication.
- Check the new drug name against the accepted-recommendations list for this run as well: if an earlier PRM already introduced that agent, it is a duplicate even though it is not on the original chart.
```

## Pass 5 recommendation replace + history

```text
## SEGMENT [COORD]
APPLIED-ACTION STATE:
- The chart pharmacotherapy context reflects actions already accepted this run — treat them as applied and judge the CURRENT state, not the original order.

PRM 1 COORDINATION (do not duplicate or counteract prior PRM 1 actions for «{health_problem}»):
- Review PRM 1 recommendations in context before proposing an add.
- Do not re-add medications PRM 1 discontinues or merges.
- An add is valid only when it resolves the phase-1 DTP flag — not to reopen indication gaps already ruled out.

DUPLICATE CHECK:
- Do not recommend medications already on the patient's chart for any indication.
- Check the new drug name against the accepted-recommendations list for this run as well: if an earlier PRM already introduced that agent, it is a duplicate even though it is not on the original chart.
```

## Pass 1 recommendation

```text
(empty — no triggers)
```
