# Code review: main...OC-AttentionLedger

**Code review complete.** 10 `decision-needed`, 35 `patch`, 3 `defer`, 2 rejected.

- Base: f338536d089a098703df9c7930d75c113bae1ab9
- Head: 5d4910e66b78074611cf8ebe7312b33c536aa597
- Level: high, change mode, sharded; 13 lenses, gap sweep, one extra coverage pass. Reviewer model: openai-codex/gpt-6.1-sol (differs from session model).
- No code edits, builds, tests or gates. Every finding was checked by reading live code; none was reproduced by execution.
- Verdict at review time: **NOT ready to merge.** Blocking: F1, F2, F3, F4, F5, F6, F7.

## Decisions (2026-12-24, owner)

- Frozen-spec changes are approved. Golden fixtures, manifest hashes and gate scripts are not covered by that approval.
- F4: option 1. F7: option 1. F8: option 1 (with F4). F9: option 2. F12: option 2. F13: option 2.
- F24: option 1. F25: option 1. F26: option 1.
- F27: option 1, redact at HEAD only; history is not rewritten.
- Fix scope: blockers F1-F7, the decisions above. Other patch and defer items stay open.

## Focus checks

- src/: additive only (new oc04_scored module, two visibility changes, one new scorer). No Option A/B behavior change found.
- Privacy: no credential or private-key pattern and no transcript corpus text found. Only session-ID-shaped string: F27. Exact HMAC-key comparison NOT done (no local key file).
- Claims: final evidence records P3 INCONCLUSIVE, P4 NOT-DETERMINED (Thorn disabled), P5-GO DEFERRED. README gaps: F6, F7.

## Findings

### F1 [high / CONFIRMED / patch] [BLOCKS MERGE] Real OC-02 reports cannot feed the OC-03 prior [FIXED]

- Location: `contextmesh-salience/src/prior.rs:925-931`
- Evidence: from_report_bytes reads adapter_tier as a string; attribution_report.rs:245-246 writes a JSON object.
- Fixed behavior / check: Parse the object. Update the string-tier inputs in tests/oc03_*.rs and tests/oc04_pilot_union.rs. Verify with a compute_attribution -> from_report_bytes round trip.

### F2 [high / CONFIRMED / patch] [BLOCKS MERGE] Valid unavailable / call-cap reports never verify [FIXED]

- Location: `contextmesh-salience/src/attribution_report.rs:408-412; judge.rs:294`
- Evidence: M3 cap is 8 calls, shortlist cap is 32: more than 8 entries yields an "unavailable" tier. verify_report rejects its transcript and rebuilds with judge=None, which produces different bytes.
- Fixed behavior / check: Replay the recorded partial execution. Verify compute -> verify for a >8 shortlist and for a mid-run judge failure.

### F3 [high / CONFIRMED / patch] [BLOCKS MERGE] Signed closed_count/closed_hash and event budget ignore the dependency closure [FIXED]

- Location: `contextmesh-salience/src/oc04_exec.rs:368,421-422,471`
- Evidence: closed.selected() is the input selection (src/closure.rs:311-315); closed.references() is the B3 output that spec-oc-04 line 136 requires. An oversized closure passes the event budget.
- Fixed behavior / check: Use references() in bind and replay. Verify with a descendant-only selection.

### F4 [high / CONFIRMED / decision] [BLOCKS MERGE] B3 critical-risk coverage can never add an event in the OC-04 chain [FIXED]

- Location: `contextmesh-salience/src/oc04_exec.rs:333-337`
- Evidence: b3_candidates must equal the influence entry set, so close_selection has no extra candidate from which to add a critical event.
- Options: (1) Separate the reranked-set check from the full candidate pool (changes spec-oc-04 section 8). (2) Record it as a limitation. Recommended: 1.

### F5 [medium / CONFIRMED / patch] [BLOCKS MERGE] Importer panics on multibyte whitespace at the truncation point [FIXED]

- Location: `contextmesh-salience/src/oc04_import.rs:226-230`
- Evidence: rfind returns the byte start of the character; "+ 1" lands inside it and &text[..cut] panics.
- Fixed behavior / check: Advance by len_utf8(). Test with an oversized U+3000 message.

### F6 [medium / CONFIRMED / patch] [BLOCKS MERGE] README kappa range mixes 5-label and binary values [FIXED]

- Location: `README.md:46-51`
- Evidence: "0.42-0.54 against a required 0.60 binary": 0.419 is attempt-1 5-label (threshold 0.5); 0.5362 is attempt-2 binary A6-B6. A6-C6 passed both thresholds.
- Fixed behavior / check: Report per-attempt, per-metric values.

### F7 [medium / CONFIRMED / decision] [BLOCKS MERGE] README conclusions are wider than the recorded dispositions [FIXED]

- Location: `README.md:30-59`
- Evidence: It states a general negative ("does not form a gold standard at production scale") and reports OC-05 ALL PASS without P3 INCONCLUSIVE, P4 NOT-DETERMINED or P5-GO DEFERRED in that section.
- Options: (1) Scope the conclusion to the tested panels and state the three dispositions. (2) Keep the wording. Recommended: 1.

### F8 [medium / CONFIRMED / decision] B7 repair always fails on NeedsSource [FIXED]

- Location: `contextmesh-salience/src/oc04_exec.rs:387-416`
- Evidence: Handoff::from_delta has no omissions; challenge() accepts only listed omissions (src/handoff.rs:417-421). Fails closed.
- Options: (1) Record pool-minus-selection as omissions (with F4). (2) Document success/fail only. Recommended: 1.

### F9 [medium / CONFIRMED / decision] Influence scores and prior_id are not verified at bind or replay [DOCUMENTED]

- Location: `contextmesh-salience/src/oc04_exec.rs:333-337,815-825`
- Evidence: Only EventIds are compared; replay copies prior_id and influence_id from the record. Spec 7.5 says mismatching entries are an error.
- Options: (1) Pass VerifiedPrior and recompute (spec section 8 change). (2) Document both IDs as caller assertions. Recommended: 2.

### F10 [medium / CONFIRMED / patch] Replay judge ignores which event a recorded answer belongs to [PARTLY FIXED]

- Location: `contextmesh-salience/src/attribution_report.rs:475-520`
- Evidence: ablate/coalition ignore the request and unused entries are accepted.
- Fixed behavior / check: Match event/target; reject unconsumed entries.

### F11 [medium / CONFIRMED / patch] Nomination universe omits input-ref heads

- Location: `contextmesh-salience/src/attribution_report.rs:593-617`
- Evidence: Spec-oc-02 lists input refs as eligible; referenced_events does not collect them.
- Fixed behavior / check: Include them; confirm the OC-02 golden bytes do not change, else ask.

### F12 [medium / CONFIRMED / decision] M2 gets empty metadata and summary inputs [DOCUMENTED]

- Location: `contextmesh-salience/src/attribution_report.rs:313`
- Evidence: m2_extract(payload, refs, &[], &[]): provider-linkage and summary structures can never fire.
- Options: (1) Extend EventSource. (2) Document 3 of 5 structures active. Recommended: 2.

### F13 [medium / CONFIRMED / decision] Nomination edges are not serialized in the report [DOCUMENTED]

- Location: `contextmesh-salience/src/attribution_report.rs:640`
- Evidence: Spec-oc-02 section 7.5 puts edges in deterministic_tier; only the shortlist is written.
- Options: (1) Serialize edges (new frozen golden; needs approval). (2) Record an erratum. Recommended: 2.

### F14 [medium / CONFIRMED / patch] Frozen 256-token bound is skipped in M2 and on evidence payloads

- Location: `contextmesh-salience/src/attribution.rs:309,498-503,696`
- Evidence: These paths use split_whitespace over the whole payload instead of extract_tokens.
- Fixed behavior / check: Apply the bounded extraction everywhere.

### F15 [medium / CONFIRMED / patch] verify/issue succeed for artifacts that to_wire or from_wire then reject

- Location: `contextmesh-salience/src/outcome.rs:320-345`
- Evidence: verify does not check envelope byte length or depth under the supplied limits.
- Fixed behavior / check: Enforce envelope limits in verify.

### F16 [medium / CONFIRMED / patch] Nested bound violations become Malformed

- Location: `contextmesh-salience/src/outcome.rs:473-477`
- Evidence: parse_nested maps every serde error to Malformed.
- Fixed behavior / check: Keep LimitExceeded.

### F17 [medium / CONFIRMED / patch] Input-ref snapshot has no byte-total check

- Location: `contextmesh-salience/src/verify.rs:82-111`
- Evidence: Spec-oc-01 7.3 requires counts and checked byte totals; only counts are checked.
- Fixed behavior / check: Add the checked byte bound.

### F18 [medium / CONFIRMED / patch] Duplicate sources make rerank reject a valid union

- Location: `contextmesh-salience/src/oc04_union.rs:137-141; oc04_rerank.rs:144`
- Evidence: entries are deduplicated, lexical_ids are not.
- Fixed behavior / check: Deduplicate the lexical arm.

### F19 [medium / CONFIRMED / patch] Gold loader accepts labels for sessions outside the frozen manifest

- Location: `contextmesh-salience/src/oc04_gold_realdata.rs:329-345`
- Evidence: Coverage loops over the manifest only; gold_set includes every judgment.
- Fixed behavior / check: Reject unknown sessions.

### F20 [medium / CONFIRMED / patch] Influence ppm values are not range-checked

- Location: `contextmesh-salience/src/oc04_selection.rs:193-220`
- Evidence: No 0..=1_000_000 check in the entry constructor.
- Fixed behavior / check: Reject out-of-range values.

### F21 [medium / CONFIRMED / patch] Prior graph materializes all entity pairs before the edge cap

- Location: `contextmesh-salience/src/prior.rs:838-849`
- Evidence: 1,024 entities give 523,776 cloned String pairs.
- Fixed behavior / check: Use indices; output bytes unchanged.

### F22 [medium / CONFIRMED / patch] Storage-immutability test compares two empty snapshots

- Location: `contextmesh-salience/tests/oc01_io.rs:252-261`
- Evidence: File names are matched against an absolute-path prefix.
- Fixed behavior / check: Match the basename; assert the DB file is present.

### F23 [medium / CONFIRMED / patch] OC-02 evaluation strata are labels only

- Location: `contextmesh-salience/tests/oc02_evaluation.rs:224-239`
- Evidence: "unterminated" falls to a terminal ledger.
- Fixed behavior / check: Build the declared states.

### F24 [medium / CONFIRMED / decision] Pilot and production binary kappa use different mappings [DOCUMENTED]

- Location: `oc04-gold/kappa.py; oc04-gold/compile_consensus_prod.py:80-81`
- Evidence: Pilot: required+supporting vs rest. Production: required vs rest. Verdict unaffected (5-label gate fails anyway).
- Options: (1) Disclose the difference. (2) Recompute (not possible from tracked files). Recommended: 1.

### F25 [medium / CONFIRMED / decision] OC-05 privacy scan is narrower than its spec [DOCUMENTED]

- Location: `scripts/verify-oc05.sh:131; _bmad-output/implementation-artifacts/spec-oc-05-release-gate.md:381-393`
- Evidence: Two files scanned instead of the five artifacts; Bearer and generic credential patterns are missing.
- Options: (1) State the real coverage in README. (2) Widen the frozen gate and re-pin. Recommended: 1.

### F26 [medium / CONFIRMED / decision] OC-03 spec calls the prior "signed"; it has no signature [DOCUMENTED]

- Location: `_bmad-output/implementation-artifacts/spec-oc-03-prior.md:17; contextmesh-salience/src/prior.rs`
- Evidence: SaliencePriorV1 carries a content hash only.
- Options: (1) Record an erratum outside the frozen spec. (2) Amend the spec. Recommended: 1.

### F27 [medium / CONFIRMED / decision] Planning doc holds an un-keyed session locator, a message ID and a short quoted instruction [FIXED]

- Location: `_bmad-output/planning-artifacts/oc04-gold-preparation-plan.md:143`
- Evidence: Only session-ID-shaped string found in 278 range blobs. Commit 45eb96a is already on origin.
- Options: (1) Redact at HEAD. (2) Also rewrite history and force-push. (3) Accept. Recommended: 1.

### F28 [medium / CONFIRMED / patch] HMAC key is passed on the command line

- Location: `oc04-gold/run_sample.py:40`
- Evidence: --key-hex exposes it in the process list.
- Fixed behavior / check: Pass the key file path.

### F29 [medium / CONFIRMED / patch] kappa.py passes on an incomplete pair set

- Location: `oc04-gold/kappa.py:52-58`
- Evidence: Unpaired keys only warn; the production plan requires non-zero exit.
- Fixed behavior / check: Exit non-zero.

### F30 [medium / CONFIRMED / patch] Dispatchers check row count, not event indices

- Location: `oc04-gold/dispatcher_v6.py:74-78; prod_dispatcher.py:43-45`
- Evidence: Substituted or duplicate indices are accepted.
- Fixed behavior / check: Require the exact index set.

### F31 [medium / CONFIRMED / patch] Consensus compile does not check the manifest universe

- Location: `oc04-gold/compile_consensus_prod.py:30-32`
- Evidence: A session missing from all annotators disappears. Recorded totals (3,979) are consistent.
- Fixed behavior / check: Compare with the manifest.

### F32 [medium / CONFIRMED / patch] Label verifier reports OK for missing files or directories

- Location: `oc04-gold/verify_labels.py:10-27`
- Evidence: An empty glob reaches "integrity OK".
- Fixed behavior / check: Require the expected file set.

### F33 [medium / CONFIRMED / patch] Union wrappers exit 0 when cargo fails

- Location: `oc04-gold/run_union_prod.py:37-43; run_union.py:35-42`
- Evidence: Return code is never propagated.
- Fixed behavior / check: Exit with the child status.

### F34 [medium / CONFIRMED / patch] Determinism verifier exits 0 on digest mismatch

- Location: `oc04-gold/verify_determinism.py:27`
- Evidence: It only prints FAIL.
- Fixed behavior / check: Exit non-zero.

### F35 [medium / CONFIRMED / patch] Sampling snapshot digest covers session IDs only

- Location: `oc04-gold/sample.py:270-272`
- Evidence: Changes to sampling fields keep the digest.
- Fixed behavior / check: Hash the sampling inputs for future runs; do not rewrite the frozen manifest.

### F36 [medium / CONFIRMED / patch] Replay snapshot of the raw transcript DB is readable during creation

- Location: `_bmad-output/implementation-artifacts/oc-real-data-replay/replay.py:60-66`
- Evidence: The file is created with the process umask; permissions are tightened later.
- Fixed behavior / check: Create it 0600 first.

### F37 [medium / CONFIRMED / patch] Replay lexical arm drops repeated query terms

- Location: `_bmad-output/implementation-artifacts/oc-real-data-replay/replay.py:290-293`
- Evidence: set() removes multiplicity that src/selection.rs counts.
- Fixed behavior / check: Disclose next to the historical numbers.

### F38 [low / CONFIRMED / patch] import adds 1 to an unvalidated limit

- Location: `contextmesh-salience/src/io.rs:66`
- Evidence: Overflow panic for usize::MAX before validate().
- Fixed behavior / check: Validate first.

### F39 [low / CONFIRMED / patch] Importer panics on a duplicate order key

- Location: `contextmesh-salience/src/oc04_import.rs:117-119`
- Evidence: A Result-returning public function calls panic.
- Fixed behavior / check: Return an error.

### F40 [low / CONFIRMED / patch] Positive agreement uses a non-standard average

- Location: `oc04-gold/kappa.py:75-80`
- Evidence: Recomputed 2a/(2a+b+c): required 0.9216, supporting 0.6619; pilot verdict unchanged.
- Fixed behavior / check: Note or correct.

### F41 [low / CONFIRMED / patch] Codebook precedence contradicts its dead_end rule

- Location: `oc04-gold/codebook.md:35-37`
- Evidence: supporting > dead_end, yet used-then-rejected is dead_end.
- Fixed behavior / check: Disclose; do not edit the frozen codebook.

### F42 [low / CONFIRMED / patch] Packet files are created with default permissions

- Location: `oc04-gold/build_packets.py:62; build_packets_prod.py:50`
- Evidence: Raw text, umask-dependent mode.
- Fixed behavior / check: Use 0700/0600.

### F43 [low / CONFIRMED / patch] Hostnames, home paths and a private IP in artifacts and a commit message

- Location: `_bmad-output/implementation-artifacts/oc01-heavy-delegation-task.md:3; spec-oc-05-release-gate.md:392; commit 2c1d4f0`
- Evidence: Infrastructure identifiers, no credentials.
- Fixed behavior / check: Optional cleanup.

### F44 [low / CONFIRMED / patch] Prototype counts terminal answers as noise

- Location: `_bmad-output/implementation-artifacts/oc-prototype-validation/prototype.py:311-314`
- Evidence: Inflates the 69.5 s / 52.6% figures.
- Fixed behavior / check: Disclose.

### F45 [low / CONFIRMED / patch] Archived prototype cannot run in place

- Location: `_bmad-output/implementation-artifacts/oc-prototype-validation/Cargo.toml:1-8`
- Evidence: Neither workspace member nor excluded; reuses the name contextmesh-salience (not run; Cargo rule).
- Fixed behavior / check: Add an empty [workspace] table.

### F46 [medium / PLAUSIBLE / defer] import check-then-open race

- Location: `contextmesh-salience/src/io.rs:119-125`
- Evidence: Needs a concurrent writer in the import directory.
- Fixed behavior / check: Settle by deciding the threat model; open with no-follow and check the handle.

### F47 [medium / PLAUSIBLE / defer] Packets are matched to events by index against a live DB

- Location: `oc04-gold/build_packets_prod.py:35-50`
- Evidence: Drift between union and packet builds would mis-bind labels.
- Fixed behavior / check: Settle: re-import the source snapshot and compare EventIds (DB not available here).

### F48 [medium / PLAUSIBLE / defer] Replay prior seeds can use outcomes later than the query

- Location: `_bmad-output/implementation-artifacts/oc-real-data-replay/replay.py:332,359-371`
- Evidence: Possible only when another family's episode overlaps the query.
- Fixed behavior / check: Settle: count overlapping episodes in the source snapshot.

## Rejected

- orphan_prior_entities counts positive-prior entries, not orphans (6 lenses): Recorded, founder-approved limitation: spec-oc-04 change log v14. The signed marker name stays misleading.
- Scratch-history reservation race (oc04_selection.rs:636): Low impact; needs an attacker with write access to the caller's scratch directory.

## Frozen surfaces a fix can touch

- F4, F9 option 1, F26 option 2: frozen specs. F13 option 1: OC-02 golden fixture and its pinned digest. F25 option 2: gate script. F11: confirm golden bytes. F35: frozen sampling manifest must not change.

## Fix pass (2026-12-24)

Baseline: 5d4910e66b78074611cf8ebe7312b33c536aa597.

F10 is partly fixed: unused transcript entries are now rejected. Matching each answer to its event and target stays open.

### Verification & AC Proof

| ID | Implementation | Executed test / command | Observed result |
|---|---|---|---|
| F1 | `contextmesh-salience/src/prior.rs:926` | computed_report_feeds_prior_contribution | failed before, passes |
| F2 | `contextmesh-salience/src/attribution_report.rs:412` | call_cap_report_verifies; judge_failure_report_verifies | failed before, pass |
| F3 | `contextmesh-salience/src/oc04_exec.rs:357` | closed_members_and_budget_cover_dependency_closure | failed before (1 vs 4), passes |
| F4 | `contextmesh-salience/src/oc04_exec.rs:258` | critical_pool_event_joins_closure_and_rest_is_omitted | passes |
| F5 | `contextmesh-salience/src/oc04_import.rs:229` | truncation_after_multibyte_whitespace_keeps_char_boundary | panicked before, passes |
| F6, F7 | `README.md:51` | values read from the two attempt reports | no test |
| F8 | `contextmesh-salience/src/oc04_exec.rs:395` | repair_reincludes_an_omission_within_budget | passes |
| F9, F12, F13, F24, F26 | `_bmad-output/verification-artifacts/oc-review-errata.md` | document only | no test |
| F25 | `README.md:72` | scripts/verify-oc05.sh OC05-09 read | no test |
| F27 | `_bmad-output/planning-artifacts/oc04-gold-preparation-plan.md:143` | git grep for the locator and message IDs | no match at HEAD; history unchanged |
| R1 (build review) | `contextmesh-salience/src/oc04_exec.rs:364` | critical_pool_event_joins_closure_and_rest_is_omitted | failed before, passes |
| R2 (build review) | `contextmesh-salience/src/attribution_report.rs:482` | refusals_contradicted_by_transcript_rejected | failed before, passes |

After the last edit, with `OC01_INNER_CURRENT_GATE=1` and `CARGO_TARGET_DIR="$PWD/target"`:

- `cargo fmt --all -- --check`: pass.
- `cargo build --workspace --locked`: pass.
- `cargo clippy --workspace --all-targets --locked -- -D warnings`: pass.
- `cargo test --workspace --locked --no-fail-fast`: 64 suites, 518 passed, 0 failed, 9 ignored.
- README greps from `verify-oa06.sh` and `git diff --check`: pass.
- Golden fixtures, gate scripts and Cargo files: unchanged.
- NOT VERIFIED: commit-pinned release gates, demo scripts.

## Review

Level medium, one independent reviewer (openai-codex/gpt-6.1-sol). Two findings (R1, R2), both confirmed and fixed; none rejected. No second review ran after those two fixes.

## Re-review (2026-12-24)

- Base f338536d089a098703df9c7930d75c113bae1ab9 (equals `main` and `origin/main`), reviewed head b3c069eedcdf635a420c3121897255741356019a.
- Level high. Six lenses on the delta since 5d4910e66b78074611cf8ebe7312b33c536aa597 and its callers; one gap sweep on the whole `main...HEAD` diff. Files unchanged since 5d4910e rest on the first review. Reviewer model: openai-codex/gpt-6.1-sol.
- No code edits, builds or tests in this review. No failed layers.
- **Verdict: no merge blocker.** F1-F7 and the closure-limit fix raised no finding.

**Code review complete.** 1 `decision-needed`, 5 `patch`, 0 `defer`, 0 rejected.

- [x] [Review][Decision] Post-repair selection is checked less strictly than the initial one [medium, `contextmesh-salience/src/oc04_exec.rs:704`] — the initial check counts the whole B3 closure; after a repair only the delta is checked, so `selected_known` is not counted and `b3_limits` is not reapplied to the driver-supplied closure. Matches the v16 spec text ("final post-B7 delta"). Options: 1) count `events() + selected_known()` against `max_selected_events`; 2) keep and document. Recommended: 1 — same meaning before and after repair.
- [ ] [Review][Patch] No test rejects an influence that differs from `reranked_ids` while both stay inside the pool [`contextmesh-salience/tests/oc04_adversarial.rs`]
- [ ] [Review][Patch] No test for the post-repair byte budget [`contextmesh-salience/tests/oc04_exec.rs:1274`]
- [ ] [Review][Patch] The B3-limit refusal asserts `is_err()`, not `Malformed`, and only for bind [`contextmesh-salience/tests/oc04_exec.rs:1219`]
- [ ] [Review][Patch] No replay test where M3 completes and M4 refuses [`contextmesh-salience/tests/oc02_reports.rs`]
- [ ] [Review][Patch] HMAC key file is written with default permissions before `chmod` [`oc04-gold/run_sample.py:19-21`]

Still open from the first review, non-blocking: F10 (partly), F11, F14-F23, F28-F45, deferred F46-F48.

Merge notes:

- `git merge --ff-only` is possible.
- Plain `cargo test --workspace --locked` fails on this head through the commit-pinned planned-surface test; `OC01_INNER_CURRENT_GATE=1` skips it. After the merge `main` has the same behavior.
- The F27 line stays in history. The exact HMAC key value was not compared (no local key file).

Post-repair budget (option 1, fixed 2026-12-24): `max_selected_events` now counts `references() + selected_known()` in bind and replay; spec-oc-04 v17. `repaired_selection_budget_counts_recipient_known_events` failed before and passes. fmt, build, clippy `-D warnings` and `cargo test --workspace --locked` (525 passed, 0 failed, 9 ignored, `OC01_INNER_CURRENT_GATE=1`) pass. One independent medium review: no findings. `b3_limits` is still not reapplied to the driver-supplied closure.
