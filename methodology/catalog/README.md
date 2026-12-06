# Flag → action catalog

Access experiment freeze: code parent `57014fe1` (`scottish_polypharmacy_full_20261014`).

| File | Contents |
|------|----------|
| [`prm_flag_action_map.md`](prm_flag_action_map.md) | PRM → each `dtp_flag` → primary and allowed verbs |
| [`flag_action_catalog.csv`](flag_action_catalog.csv) | Same map as CSV (`allowed_actions` pipe-separated; `defer_to_prm` when the flag only points to a later pass) |

Source at that revision: `FLAG_TO_ACTIONS` / `FLAG_DEFER_TO_PRM` in `prm_dtp_catalog.py`. PRM 8 is omitted (not on the run schedule). Phase 2 may emit any verb in `allowed_actions`; the first entry is the stamped primary.
