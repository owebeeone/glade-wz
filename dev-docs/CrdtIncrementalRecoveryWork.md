# Incremental CRDT processing and recovery

Owner authorization: 23 October 2026, accepted test plan across Taut, Glial,
Glade and GARNS Workbench. Implementation and regression tests are authorized.

## Boundary

- Taut TypeScript shape implementation: incremental delivery/projection and deterministic work counters; preserve canonical shape semantics and corpus compatibility.
- Glial: retained text engine, batched application, durable recovery state and cursor consistency.
- Glade node/client: fragmented message reassembly and supported resume behavior.
- GARNS Workbench: consume the shared mechanisms and exercise two-editor recovery.
- GRIP, Gryth and unrelated suppliers remain reference-only. No release or push.

Existing local changes MUST be preserved. This task does not approve unrelated
architecture changes or relaxed validation. Taut algorithms remain pure;
Glial and Workbench own integration; Glade owns transport and delivery.

## Acceptance and sequence

1. Reproduce fragmented-message failure, implement bounded reassembly, test invalid/truncated sequences and control-frame interleaving.
2. Reproduce repeated historical work with counters. Retain incremental CRDT state; compare with full reconstruction and the existing independent oracle corpus.
3. Integrate Glial without changing edit identity, causal validation, or cursor anchoring. Test duplicates, reordered earlier operations, batch edits and partial failures.
4. Persist a consistent recovery baseline and pending edits, resume with missing operations, and fault-test refresh boundaries. Full replay MUST remain an explicit fallback.
5. Exercise real delivery and two editors, then verify browser editing and recovery. Record measured bounds and residual limitations.

Counters MUST distinguish historical replay from materializing the current
visible text. Correct final strings alone do not satisfy the efficiency tests.
Tests MUST precede implementation. Each stage records RED/GREEN evidence here.

## Evidence

Initial assessment: a retained Taut engine applied 100 new operations after 2,000
historical operations in roughly 17 ms, versus 150 ms for a full reconstruction.
This disposable measurement is directional, not a latency guarantee. Existing
Taut drain scans historical operations; text projection decodes them again.
Glial also reconstructs its identity projection. Glade's WebSocket reader ignores
FIN and skips continuation frames. The earlier Workbench small-message workaround
recovered retained edits, but did not repair the transport itself.

### Implementation evidence

- WebSocket RED: a 300 KB fragmented message returned only its first fragment;
  malformed continuation sequences were accepted. GREEN: full reassembly,
  interleaved controls, EOF/malformed failures, aggregate size bound, and 40
  seeded fragment schedules. No wire schema change or new dependency.
- Taut: a retained pending set avoids visiting integrated history during apply;
  projection caches decode only newly integrated operations. Equivocation resets
  the projection explicitly. The existing oracle corpus remains the semantic
  reference. A 12,000-element chain exposed recursive stack exhaustion; iterative
  traversal now handles it. Local structured-clone checkpoints preserve engine
  state and projection metadata; they are not a new wire bootstrap format.
- Glial: retained assembly with an explicit rebase fallback for late earlier
  sequences or newly known reference origins. Periodic checkpoints (256 applied
  operations, plus orderly unmount) commit with their operation baseline in one
  IndexedDB transaction. Refresh restores the checkpoint and applies the tail.
  Tests cover an aborted checkpoint transaction and incompatible-checkpoint
  fallback. This retains history; it is not log compaction.
- Network resume uses the existing Hello heads path (R4/R7), derived exclusively
  from Session's retained contiguous chains. Subscribe.from remains untouched
  (R8). A real-node test transferred one missing operation instead of thirteen,
  and retained an unconfirmed local operation for resend. Workbench checks the
  acknowledged head hash before treating its local prefix as server-confirmed.
- Randomized suites: seed and delivery trace identify failures; fast defaults
  are 40 Taut and 30 Glial seeds. An extended Taut run passed 400 seeds including
  checkpoint/restore between batches. The extended Glial run also passed 400
  seeds. Random testing is not exhaustive proof, and automatic shrinking is not
  implemented; seed plus delivered-operation trace reproduces a failure.

### Verification results

- Taut: 313 tests, including existing cross-language oracle cases; build and
  type-check pass. The bootstrap-floor regression reduced fresh read work from
  100,001 sequence visits to one retained tail operation.
- Glial: 140 full-suite tests passed, then the additional checkpoint/causal-ref
  mismatch regression and checkpoint suite passed (6 focused tests). Type-check
  passed. Blocked IDB upgrades now fail explicitly and allow a retry.
- Glade client: 61 tests pass, including the real-node missing-tail resume test.
- Glade node: all 9 architecture gate components pass; 684 node tests pass in
  each of the hand-written and assembled configurations. The gate's existing
  documented platform/formatting/CI limitations remain unchanged.
- Workbench: 120 tests and production build pass. The existing large Monaco
  bundle warning remains. Live browser paste of six lines reached the second
  tab, undo removed the test text from both, and reload recovered the original
  module draft with Shared draft connected and Save Checkpoint enabled.
  No discussion checkpoint was posted during testing.
- AST control-body check passes for the modified TS implementations and new
  regression/fuzz tests; diff whitespace checks pass. This is not a repository-
  wide migration of existing control-flow style.

Local benchmark (`taut-shape-ts/bench/crdt_incremental.ts`): with 10,000 prior
operations, adding 100 and projecting took about 7 ms versus 60 ms rebuilding.
Both small and large histories visited/decoded exactly 100 new operations.
Restoring the matching checkpoint decoded/applied no old operations. The saved
checkpoint was about 2.3 MB; restore took about 32 ms. Timing and heap numbers
vary by run and are not CI thresholds.

### Limits and follow-up observations

A local checkpoint still serializes retained
metadata/history and materializing the current document traverses its elements;
we claim avoided operation replay/decoding, not constant-time full-text output.
Existing IDB write-through remains best-effort on storage failure; these changes
must not be described as a guarantee that an edit survives before its local
transaction commits. Bounded network batches remain in Workbench.

The development dependency now explicitly uses the adjacent Taut checkout;
these APIs have not been published. Vite required dependency re-optimization
after that change. A previously persisted workbench notice can still display
an old runtime error after recovery; clearing stale notices is a separate UI
follow-up, not evidence of failed current CRDT convergence. It does not block
the tested paste/undo/reload path. No shared draft history was reset.
