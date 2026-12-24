# Deferred work

## Deferred from: code review (2026-12-24)

- import check-then-open race (`contextmesh-salience/src/io.rs:119-125`): Needs a concurrent writer in the import directory. Settle by deciding the threat model; open with no-follow and check the handle.
- Packets are matched to events by index against a live DB (`oc04-gold/build_packets_prod.py:35-50`): Drift between union and packet builds would mis-bind labels. Settle: re-import the source snapshot and compare EventIds (DB not available here).
- Replay prior seeds can use outcomes later than the query (`_bmad-output/implementation-artifacts/oc-real-data-replay/replay.py:332,359-371`): Possible only when another family's episode overlaps the query. Settle: count overlapping episodes in the source snapshot.
