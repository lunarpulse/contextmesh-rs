---
title: "close_selection bounds critical additions"
source: "owner request 2026-12-24; _bmad-output/deferred-work.md (blocker fix pass)"
references:
  - _bmad-output/code-review-OC-AttentionLedger-result.md
  - _bmad-output/implementation-artifacts/spec-oc-04-selection.md
---

## Intent & Invariants

`close_selection` bounds the parent walk but not the critical candidates it adds
afterwards, so it can return a closure larger than the caller's
`ClosureLimits`. Bound the returned closure.

- INV-1: The system shall return no `ClosedSelection` with more than
  `limits.max_events` references.
- INV-2: The system shall return no `ClosedSelection` whose `total_bytes`
  exceeds `limits.max_exported_bytes`.

Out of scope: including the parents of critical additions; new error variants;
limit values.

Must not change: the public API of `close_selection`; the result for any
closure within limits; golden fixtures; Cargo files; gate scripts.

## Requirements

- REQ-01: IF the closed set after critical additions holds more than
  `max_events` events, THEN `close_selection` shall return
  `ClosureError::LimitExceeded`.
- REQ-02: IF the payload bytes of the closed set after critical additions
  exceed `max_exported_bytes`, THEN `close_selection` shall return
  `ClosureError::LimitExceeded`.
- REQ-03: WHEN the closed set equals a limit exactly, `close_selection` shall
  succeed.
- REQ-04: WHERE a caller of `close_selection` repeats these two checks,
  the repeated check shall be removed (`contextmesh-salience` `oc04_exec`).
- REQ-05: WHEN B3 limits are exceeded by a critical addition,
  `bind_execution` and `verify_execution` shall keep returning
  `HandoffError4E::Malformed`.

| Case (parent closure + 1 critical) | Result |
|---|---|
| `max_events` = closure size | Ok |
| `max_events` = closure size - 1 | `LimitExceeded` |
| `max_exported_bytes` = closure bytes | Ok |
| `max_exported_bytes` = closure bytes - 1 | `LimitExceeded` |

## Verification

- REQ-01..03, INV-1, INV-2: tests in `tests/ob03_closure.rs` (prior art:
  `closure_respects_event_limit`, `closure_respects_byte_limit`). The
  over-limit cases fail before the change.
- REQ-04, REQ-05: `contextmesh-salience/tests/oc04_exec.rs`
  `critical_pool_event_joins_closure_and_rest_is_omitted` passes after the
  salience check is removed.
- Regression: `cargo fmt --all -- --check`, `cargo clippy --workspace
  --all-targets --locked -- -D warnings`, `cargo test --workspace --locked`
  with `OC01_INNER_CURRENT_GATE=1` and `CARGO_TARGET_DIR="$PWD/target"`.
