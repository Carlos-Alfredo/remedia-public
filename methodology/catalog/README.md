# Flag → action catalog

Taken from git `57014fe1`, the revision that produced run `scottish_polypharmacy_full_20261014`.

| File | Contents |
|------|----------|
| [`prm_flag_action_map.md`](prm_flag_action_map.md) | By PRM: each `dtp_flag`, primary verb, and any other allowed verbs |
| [`flag_action_catalog.csv`](flag_action_catalog.csv) | Same rows as CSV (`allowed_actions` separated by `|`; `defer_to_prm` when the flag only points to a later pass) |

Pulled from `FLAG_TO_ACTIONS` / `FLAG_DEFER_TO_PRM` in `prm_dtp_catalog.py` at that revision. PRM 8 is left out because that run never scheduled it. Phase 2 may use any verb in `allowed_actions`; the first one is what detection stamps.
