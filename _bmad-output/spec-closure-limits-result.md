---
title: "close_selection bounds critical additions"
ticket: ""
source: "_bmad-output/spec-closure-limits.md"
status: built
interactive: true
review: "medium"
review_model: "openai-codex/gpt-6.1-sol"
baseline_revision: "4c0805d"
---

## Verification & AC Proof

| ID | Implementation | Executed test / command | Observed result |
|---|---|---|---|
| REQ-01, INV-1 | `src/closure.rs:404` | `tests/ob03_closure.rs:554` | failed before, passes |
| REQ-02, INV-2 | `src/closure.rs:428` | `tests/ob03_closure.rs:607` | failed before, passes |
| REQ-03 | `src/closure.rs:390` | `tests/ob03_closure.rs:332`, both `_at_..._succeeds` tests | the hidden-member case failed before its fix, all pass |
| REQ-04, REQ-05 | `contextmesh-salience/src/oc04_exec.rs` (recheck removed) | `critical_pool_event_joins_closure_and_rest_is_omitted` | passes |

After the last edit, with `OC01_INNER_CURRENT_GATE=1` and `CARGO_TARGET_DIR="$PWD/target"`:
`cargo fmt --all -- --check`, `cargo build --workspace --locked`,
`cargo clippy --workspace --all-targets --locked -- -D warnings`,
`cargo test --workspace --locked --no-fail-fast` (64 suites, 524 passed,
0 failed, 9 ignored), `scripts/demo-ob.sh` and `git diff --check`: pass.
NOT VERIFIED: commit-pinned release gates.

## Review

Level medium, one independent reviewer. One finding, confirmed and fixed: the
critical loop searched an unsorted vector, so an already-closed candidate could
be counted twice (false `LimitExceeded`, wrong `added_critical`; the wrong
`added_critical` predates this change). None rejected. An unreachable
post-loop check was then removed. The branch re-review covers both edits.
