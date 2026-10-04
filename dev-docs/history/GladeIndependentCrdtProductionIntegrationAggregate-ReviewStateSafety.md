# IC-3ABC independent CRDT production integration aggregate — STATE+SAFETY-AXIS REVIEW

**Review object:** The IC-3ABC aggregate. It is the actual C source delta from Glade `3bfdea5921d0e500476379557dc79813ca568c07` to `87d581fdd61d02050fab8eb07dbaff1516a6a96a`, which includes C3a, the gate fixes and the accept-loop correction `3c5466d`. The object also covers the affected production call graph and contracts, and the C and C3a evidence. The controlling DRAFT is `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md` at root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`. Status: frozen UNREVIEWED candidate.

**Baseline:**
- Tuple: root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`, Glade `87d581fdd61d02050fab8eb07dbaff1516a6a96a`, Glial `348eed97cd1ee4f677ea2866dfabe5a81cbebee1`, glade-discover `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69`, external Gyld `400cedcf1fff74128f366af758a0c389a23435d7`.
- START and END were identical. The member trees were clean. The brief's sha256 `1cbef108…` matched.
- Sources were read with `git show 87d581f:<path>` and `git diff 3bfdea5..87d581f`. Documents were read from the clean root working tree.
- During the review, two untracked generated files appeared (`…Aggregate-ReviewSurface.md` and `…TypedUsage-PromptSurface-1.md`). I did not open them, to keep the review blind.

**Date:** 2026-10-05

**Axis:** STATE (durable-state semantics, crash points, recovery grammar) plus SAFETY (degraded and mixed-version paths, stuck states, blast radius). Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: NO-GO.** Three P1 and two P2 findings block; there is one nonblocking P3. I pre-commit to GO on a revision that resolves P1-1, P1-2, P1-3, P2-1 and P2-2 as specified, with their closure witnesses recorded RED then GREEN, provided the revision introduces no new boundary.

---

## 0. Evidence base

**Process and authority**
- The brief.
- Ledger sections from "Combined B accepted" to "C finished and frozen".
- Plan C and C3a steps, and the efficiency-trial section.
- Design sections 4–8: IC3-DISK-001–006, IC3-GUARD-001–003 and the crash table, IC3-NODE, IC3-SYNC-001–004, IC3-CUT-001–003.
- `NodeUsage.md` (complete).
- `C-Evidence.md` and `C3a-Evidence.md` (complete).

**Production source at `87d581f`**
- `node/src/independent/node.rs` (all)
- `node/src/independent/node/exchange.rs` (all)
- `node/src/accept.rs:293-383`
- `node/src/server.rs:459-540`
- The `lifecycle.rs`, `bin/glade-node.rs`, `assembly/config.rs` and `iroh_carrier.rs` diffs, plus the carrier's accept, close and recv code (`iroh_carrier.rs:420-470, 575-620, 700-900`)
- In `records/`: `node_ingress.rs`, `node_exchange.rs`, `observations.rs` (full file and diff), `records.rs`, `persist.rs`, `loss.rs`, `guards.rs`, `reserves.rs:1-120`, `authentication.rs:1-80`, `bindings.rs` (`record`)
- `disk/paired.rs:69-96, 146-215`
- `contracts/crdt-recovery-api/src/ingress.rs`
- `contracts/crdt-admission-data/src/production.rs:195-206`
- sdax `ccf06e7`: stop-deadline abort (`cleanup.rs:300-330`)

**Tests read**
- `exchange/tests/interruption.rs`: `CutLink`, `witness`, quiescence, `held_accept`
- `records/tests/node_history.rs`: ancestry witness
- `records/tests/marker_cuts.rs`
- `tests/ic3_node_start.rs:445-518`
- `test_support/children.rs`, `independent/test_support/actual_binary.rs:1-200`
- The `disk.rs`, `floors.rs` and `legacy_seal.rs` edits, which are test-only

**Searches**
- `git grep` for `retry_ingress`, `retain_pending_ingress_loss` and `abandon_ingress`: no C production caller.
- `git grep` for `Rejected`: no node producer.
- `git grep` for `exchange_gate`, `exchange_active` and the quota fields across the fixtures.

Nothing was run. Coverage was not deep for the Rust/TS/Python vector negatives or the A2 typed surfaces (Code/Consistency domain).

## 1. Findings

### [P1-1] A refused post-receive settlement is never discharged; one invalid frame, or normal quota growth, wedges the replica permanently

**Location**
- `records/node_ingress.rs:77-114`: `finish_node_input` → `settle_ingress`.
- Callers: `independent/node/exchange.rs:188-190` and `accept.rs:369`.
- `records/persist.rs:153-166` parks every non-Committed settlement of an owned permit in `pending_ingress`, leaving the floor guard `Active`. No C production path calls `retain_pending_ingress_loss` or `retry_ingress`.
- The guard bounds (`node_ingress.rs:65-70`) and the in-flight header check (`exchange.rs:255-259`) use the global `inbox_bytes` and `inventory_items`, not the remaining retained capacity.

**Violated**
- IC3-GUARD-002: a rejected or partial message must "retain bounded rejection/loss status … settle permanent observation loss instead".
- IC3-GUARD-001: "capacity … prevents new consumption entirely".
- IC3-DISK-006: clean close.
- NodeUsage: "capacity is a refusal boundary".

**Deterministic sequences**
- **(a) Local writer.** A certified writer, not necessarily a replica holder, authenticates and then sends a decodable `TransferBundle` that is not a plain Candidate. That means kind Accepted, a receipt, fork or admission, or a foreign share/glade/key. `persist::settle` → `observations::checked` (`observations.rs:21-40`) returns Integrity, the settle is Refused, and the permit is parked.
- **(b) Normal growth.**
  - `observations::retained` (`observations.rs:317-339`) caps lifetime totals: obligations ≤ `inventory_items`, observations ≤ `inbox_items`, bytes ≤ `inbox_bytes`.
  - Every settled inventory adds one obligation per peer entry, and nothing is ever pruned.
  - With the node fixture limits (`inventory_items` 128, `guard_history` 64) and a history of about 10 entries, the settle is refused after about a dozen rounds, well before `guard_history` runs out.
  - Any history above `inventory_items`/2 is refused on the second round.
- **(c) Authorized peer frame.** The in-flight checks do not verify the header signature, target, channel, nonce or manifest. A frame that passes them but fails `checked` is refused the same way.

**Result**
- `guards::fresh` (`guards.rs:12-17`) refuses every later `begin_ingress`, so the node accepts no local append and no exchange receive.
- `close_owned` (`records.rs:51-84`) returns Pending, `Storage::release` fails, and the process exits uncleanly.
- On restart the guard is a generic orphan `Active`, so the replica stays wedged and incomplete forever.

**Impact:** Unrecoverable (no reset exists by design). It is reachable from a writer bug, a faulty holder, or the profile's own finite quotas.

**Remedy**
- For a drained permit whose settlement is Refused, call `retain_pending_ingress_loss`; its critical reserve exists for exactly this. Retain the bounded rejection result.
- On Unknown, keep the continuation and retry it.
- Size `max_bytes`/`max_items` from the remaining retained capacity, and refuse before `begin_ingress` when that capacity cannot hold a maximal frame.
- Correct NodeUsage.

**Closure test:** Actual-binary witnesses for each of (a), (b) and (c). Each asserts: no `Active` guard, Loss or pre-consumption refusal as specified, a `Closed` clean stop, and a qualified reopen. For (a) and (c), a later append within capacity must succeed.

**Root:** Nonarchitectural (C call sites; existing B API).

### [P1-2] Definitively refused observations are never classified; they stay Missing forever and are re-offered fatally at startup

**Location**
- `observations.rs:96-183` never yields `Classification::Rejected`, although the variant exists (`production.rs:198`).
- `node_exchange.rs:358-377`: `node_offer` returns `Err(Integrity)` for an invalid receipt after the observation has already settled.
- `node_exchange.rs:112-173`: `resume_node_inputs` re-offers every non-Retained bundle and propagates failure with `?` (L167).
- `node.rs:179-181` makes that failure fatal to open.

**Violated**
- IC3-CUT-002: every observed input classifies as accepted, pending, security, fork or "genuinely invalid attributed bytes with retained verifier result".
- IC3-SYNC-003: changed bytes fail; they do not brick the node.
- IC3-CUT-003.
- Qualified reopen.

**Sequences**
- **(a) Local refusal.** A local append is refused after its guarded receive (Capacity, permit range, invalid payload). Its obligation stays Missing unless that exact operation later commits. The writer's own test, `tests/ic3_node_start.rs:508-512`, asserts this state after reopen. `complete_local` is then false forever, with no loss marker and outside the IC-4 loss rule.
- **(b) Peer-served bad bundle.**
  - An authorized holder, or a future build issuing another storage class (a mixed-version peer), advertises a genuine operation wrapped as Accepted with `receipt.storage ≠ LocalProcessRestart` (or `stable_id ≠ operation`).
  - The victim requests it. The settle commits, because `remote_custody` returns false and the obligation stays Missing. `node_offer` then refuses and the round fails.
  - The same ref is requested and retained again on every tick (see P2-2).
  - At the next start, `resume_node_inputs` fails with "independent inbox recovery: Integrity". The node can never start again.

**Remedy**
- On a definitive verifier or native refusal, settle a coupled `Rejected(result)` classification in the same image.
- Exclude rejected refs from `node_missing`.
- Make resume classify or skip rather than fail open. Transient Unavailable stays Missing but must not be fatal.
- Correct the Capacity test's expectation.

**Closure tests**
- (a) Refused append → reopen → obligation `Rejected`, and the cut is otherwise complete. An exact retry after quota relief still returns the original receipt.
- (b) Two actual nodes. The holder serves a receipt-mutated bundle. The victim classifies it once, does not re-request it, and restarts.

**Root:** Nonarchitectural.

### [P1-3] The durable trusted-observation barrier runs on every exchange step, so an ordinary SIGKILL during exchange is likely to leave the replica permanently un-openable

**Location**
- `node_exchange.rs:206`: `node_holder` → `authentication::persist_observed`. It is reached from `node_hello` (L188), `node_verify_hello` (L243) and `node_inventory_header` (L280).
- `node_ingress.rs:48` (`node_guard`) and `begin_ingress` (`records.rs:296-298`) also enter it.
- `authentication.rs:17-42`: even when the cut is unchanged, the barrier durably sets `observing=true` (L20) and then clears it (L38-40), which is two floor replacements.
- `disk/paired.rs:157-164`: reopening with `observing` set and no Observation pending returns `Unavailable`.
- B's `marker_cuts.rs:152-170` accepts that state as permanent ("cannot reset"), and NodeUsage forbids removing the marker.

**Exposure**
- A round runs at least 12 of these windows: 4 handshake hello/verify calls, 2 ready hello/verify calls, and header, guard and begin for each of the two inventory phases. Each bundle adds 2.
- A busy round runs 6, and failed rounds repeat every tick.
- About half of a round's synchronous I/O falls inside a window.
- No C or C3a kill lands inside a round. The existing kills cover a peer-absent node, a local receive, the inbox child and clean SIGTERM.

**Violated:** IC3-DISK-006 and IC3-GUARD-003 (a SIGKILL must leave a qualified reopen with the guard pending), and therefore the LocalProcessRestart qualification itself.

**Sequence:** SIGKILL a node while it is exchanging or retrying. If the kill lands between the two marker writes, `IndependentReplica::open` fails with "independent replica recovery unavailable" forever.

**Remedy:**
- **Option 1 (C-local):** authorize the HELLO, ready, header and guard steps against the already-selected floor issuance cut. Enter the barrier only when the provider's cut differs, at most once per round under the gate.
- **Option 2:** a separately reviewed B change that makes an interrupted unchanged-cut marker recoverable. That would be a boundary change.

**Closure test:** Actual-binary SIGKILL at each marker cut reachable from `node_hello`, `node_verify_hello` and `node_guard` mid-round, each followed by a qualified reopen with the exact guard state.

**Root:** Nonarchitectural with option 1; architectural if B's marker semantics change.

### [P2-1] Local ingress opens a durable guard after its own deadline or stop already cancelled the connection, creating permanent loss

**Location**
- `server.rs:506-510` shuts the socket at the deadline or stop, then awaits `consume`.
- `accept.rs:325` waits on `exchange_gate.lock()` before `begin_ingress` (L340).
- On EOF the code retains loss (L356) and ignores the `PersistResult`.

**Violated**
- IC3-GUARD-003 ordering: a cancel closes the gate against future reads.
- Guard-table row 1: a cancel before begin means no permit, and the prior complete state reopens complete.
- IC3-DISK-006: "close stops fresh input".

**Sequence:** A writer completes possession while an exchange round holds the gate past the remaining `deadline_ms`, or SIGTERM arrives in that window. The server shuts the socket. When the gate frees, the task authenticates, begins a guard, reads the dead socket and retains a Loss. Nothing was consumed, and the guard post-dates the server's own cancellation. This loss is outside the interrupted-receive rule and spends a lifetime guard.

**Remedy:** Set a cancellation flag before the shutdown and check it under the session lock before `begin_ingress`, refusing without a guard. Alternatively, bound the gate wait by the remaining deadline. Check the loss `PersistResult`.

**Closure test:** Hold `exchange_gate` past the deadline (and separately send SIGTERM) during a local possession exchange. Assert a refusal, no new guard or loss, and that the prior complete cut stays complete.

**Root:** Nonarchitectural.

### [P2-2] Failed rounds are retried every tick without backoff, and each guarded attempt spends lifetime budget that local writes share

**Location**
- `exchange.rs:494-510` and `529-536`: the only backoff is for Capacity, and only for the larger key.
- `node_ingress.rs:84-108`: each received full inventory is retained as a new observation.

**Violated**
- NodeUsage: "do not cause endless rounds".
- IC3-SYNC-004: fair bounded scheduling.
- The finite no-GC budgets: `guard_history` counts every guard forever, and local appends need guards.

**Sequence:** Peer P fails after sending its inventory, for example because P is wedged by P1-1 and fails at its own `begin_ingress`, or its link drops. Each tick (`tick_ms` may be 1), healthy node N:
- settles P's full inventory, adding |history| obligations and one guard;
- often adds a Loss in the request phase;
- retries on the next tick.

N reaches P1-1's obligation refusal within about 128/|history| rounds, or exhausts `guard_history` and can never accept a local write. Each retry also opens 6 or more P1-3 windows. One failing peer therefore exhausts healthy peers within seconds.

**Remedy:** Per-peer bounded exponential backoff after every failed round, and no re-retention of an unchanged manifest from a failing peer.

**Closure test:** A peer that fails repeatedly after inventory. Assert bounded guard and observation consumption per interval, and that N still accepts an append afterwards.

**Root:** Nonarchitectural.

### [P3-1] The consumer guide understates the loss rule's reach and has a stale status line

`NodeUsage.md:3` still says directed interruption qualification and the review "remain pending". Lines 64-68 describe loss only for a stop or SIGKILL mid-receive. The guide does not say that a dropped connection or deadline expiry in any guarded phase (C3a's six lossy cuts) leaves a converged replica permanently incomplete and never again reporting `independent idle`, which Plan C3a and the ledger both state.

**Remedy:** State this consequence with the open IC-4 question, and update the status line.

**Root:** Nonarchitectural.

## 2. Invariant analysis (attacks that failed)

- **Accept loop (`3c5466d`).**
  - One accept future is kept across `select!` iterations and re-created only after it completes. While `tasks.len()≥16`, the future is not polled but is retained; on resumption it reaches its `first_word` deadline and refuses before any guard.
  - It is dropped once, at the end of the block, before `finish_service`'s drain, and it never touches Records.
  - Accept returns `Ok(None)` only for an unbound port, and the port stays bound for the service's lifetime, so there is no hot spin.
  - On simultaneous dials, `try_lock` makes each node ready on at most one link. The cross-busy case resolves through the larger key's one-deadline backoff. No livelock or starvation was found.
  - The `held_accept` witness's recorded RED reproduces the dropped handshake, and its stop check covers the drop.
- **No consumption before the guard.** Iroh `recv` reads only the current frame (`iroh_carrier.rs:859-870`). HELLO and ready are fixed control bodies. Every history read is inside `receive_ingress`. On timeout the link closes and the drained future is awaited (`exchange.rs:151-157`). C3a's three pre-guard cuts leave floor, image and history unchanged.
- **Completeness is never invented.** `guards::reconstruct` blocks on Active, Loss, unmaterialized transitions and Missing/Loss obligations, and the idle line excludes them. Loss markers survive heal exactly; there is no sticky-clear event.
- **Retained classification is stable when a candidate is promoted.** The core keeps the original Candidate custody, and the ancestry witness classifies successfully after promotion.
- **C3a test-side mechanisms.**
  - `CutLink` reads ahead only on the peer side and only once its own send has failed, so a production peer would likewise begin no guard. The node under test is the unmodified binary.
  - The quiescence step avoids the designed stop loss without masking a production failure.
  - Lossy nodes are asserted to report no idle line.
- **Worker draining.** `JoinSet`s are joined, and the sender/receiver pair is joined with `tokio::join!`. Close failure retains custody. Startup recovers before Listening. Partial startup releases with `Closed`.
- **Test support.** The `cfg(test)` modules are braced and the statics are test-only. The binary is located beside the test executable, and a missing or stale binary is refused. The recorded residuals are honest and bounded. The `disk.rs`, `floors.rs` and `legacy_seal.rs` edits are test-only. The only production change after `1be9be6` is the accept hunk.

## 3. Risks and next action

**Residual risks below the finding bar**
- sdax `stop_within` is 10 s, while `finish_service` closes links sequentially with a 3 s LINGER each. With 4 or more links to unresponsive peers at stop, the service would be aborted mid-receive (P1-1's end state). This is not reachable in the two-node qualification.
- Every exchange step forces durable floor writes.
- The witness limits never reach the lifetime quotas.

**Next action:** One merged remediation for P1-1 through P2-2 carrying the listed witnesses, then a fresh State+Safety review on the new tuple.

## Assigned-perspective verdicts
| Perspective | GO / NO-GO | Blocking finding IDs or evidence |
| --- | --- | --- |
| State | NO-GO | P1-1, P1-2, P1-3, P2-1 |
| Safety | NO-GO | P1-1, P1-2, P1-3, P2-2 (P3-1 nonblocking) |
