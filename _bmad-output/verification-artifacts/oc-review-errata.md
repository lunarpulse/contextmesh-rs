# OC-01..OC-05 errata

Recorded 2026-12-24 from the merge-readiness review
(`_bmad-output/code-review-OC-AttentionLedger-result.md`). Frozen specs and
historical evidence are left as written; where they differ from this file,
this file describes the implementation.

## E1 (F9): influence provenance is caller-asserted

`bind_execution` compares only the influence entry EventIds with
`reranked_ids`. Entry scores, `prior_id` and `influence_id` are not
recomputed, and `verify_execution` copies `prior_id` and `influence_id` from
the recorded body. A signed execution does not prove which verified prior
produced the ranking.

## E2 (F12): three of five M2 structures are active

`compute_attribution` passes no provider metadata and no summary enumeration
to `m2_extract`. Only EventId citations, receipt references and artifact
references can fire; provider linkage and summary coverage cannot.

## E3 (F13): nomination edges are not serialized

`spec-oc-02-attribution.md` section 7.5 places nomination edges in
`deterministic_tier`. The emitted report carries the shortlist only.

## E4 (F24): two binary kappa mappings

The pilot (`oc04-gold/kappa.py`) counts `required` and `supporting` as
relevant. The production gates and `compile_consensus_prod.py` count only
`required`. Pilot and production binary values are not comparable. Both
production attempts also fail the 5-label gate, so no verdict changes.

## E5 (F26): the OC-03 prior is not signed

`spec-oc-03-prior.md` calls the prior "signed". `SaliencePriorV1` carries a
content-derived `prior_id` and no signature; `verify_prior` establishes it by
rebuilding from the inputs.
