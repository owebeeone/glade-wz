# IC-3ABC aggregate — remediation plan 1

Date: 2026-10-05. Object: the frozen tuple, root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`
/ Glade `87d581fdd61d02050fab8eb07dbaff1516a6a96a`. This is remediation round 1 of at most
two. Every blocking finding maps to one disposition and one closure test below. All
of them land as **one merged patch**, never a series.

## Verdicts merged

| Reviewer | Perspective verdicts | Blocking | Report |
| --- | --- | --- | --- |
| A (fresh) | Code NO-GO, Consistency NO-GO | P1-1, P2-1, P2-2 | `Aggregate-ReviewCodeConsistency.md` |
| B (fresh) | State NO-GO, Safety NO-GO | P1-1, P1-2, P1-3, P2-1, P2-2 | `Aggregate-ReviewStateSafety.md` |
| Surface (cold) | Surface GO | none (P3-1 to P3-9) | `Aggregate-ReviewSurface.md` |

**A2 substitute closures.** Each was owner-authorized and filed after that
reviewer's blind verdict.

| A2 axis | Report | Verdict | Outcome |
| --- | --- | --- | --- |
| Surface | `TypedUsage-ReviewSurface-1.md` | GO | R5, R6 CLOSED. Residual = aggregate Surface P3-3. |
| Code (reviewer A) | `TypedContract-ReviewCode-1.md` | GO | R1, R2, R3 CLOSED. R4 CLOSED with a P3 residual on its root: an explicit empty argument at `check-vectors.sh`. |
| State (reviewer B) | `TypedContract-ReviewState-1.md` | NO-GO | R1, R3 CLOSED. **R2 OPEN** (blocking P2 residual on the R2 root; see R7). |

**Blind convergence.** The reviewers ran peer-blind, so findings they reached
independently are the highest-confidence class:

| Root | Found independently by |
| --- | --- |
| Refused settlement never discharged | A P1-1 and B P1-1 |
| Cancellation before the guard still yields a guard and loss | A P2-2 and B P2-1 |
| Failed rounds retried every tick, draining finite budgets | A P2-1 and B P2-2 |
| NodeUsage silent on the loss rule's reach | A P3-1, B P3-1 and Surface P3-2 |

**Classification.** The reviewers classified every blocking root as
nonarchitectural, except B's P1-3 option 2. No architectural cap is reached.

## Roots, dispositions and closure tests

### R1 — A refused ingress settlement is never discharged

- **Findings:** A P1-1; B P1-1 (a) and (c).
- **Disposition.** At both production call sites of `finish_node_input`:
  - `node/exchange.rs`, `guarded`;
  - `accept.rs`, local ingress.
  - **Refused:** discharge the parked continuation with
    `retain_pending_ingress_loss(guard)` and check its `PersistResult`. Exact
    rejection or loss is then retained and the guard is no longer Active.
  - **Unknown:** retry boundedly with `retry_ingress` before close. If that is
    still unresolved, keep the parked state, and close honestly reports Pending.
- **Closure tests:**
  1. **Actual listener.** The writer re-sends the Accepted bundle it got back, and,
     as a separate case, a presealed Candidate. Each case leaves exactly one Loss
     guard and no Active guard. The next valid append is admitted, and SIGTERM
     exits 0.
  2. **Lib exchange witness.** A test link rewrites one page entry off the signed
     manifest. The node retains loss, the next round proceeds, and the stop is
     clean.
  3. **B (a) and (c).** Both are witnessed on the actual binary.

### R2 — Admission begins guards the round cannot settle within the lifetime budgets

- **Findings:** B P1-1 (b); A P2-1, the part where ready is asserted without guard
  capacity.
- **Disposition.**
  - Before `begin_ingress`, and before a node answers `ready`, check under the
    session lock that the worst-case round fits the remaining lifetime capacity:
    - guard history;
    - observation items and bytes;
    - obligations;
    - the loss reservation.
  - There must also be no Active or parked guard.
  - Otherwise refuse a local append, or answer busy, before any guard exists.
  - Guard bounds come from the remaining capacity, not from the global limits.
- **Closure tests:**
  1. Normal growth to exhaustion on the actual binary refuses cleanly: no Active
     guard, a Closed stop, and a qualified reopen.
  2. Two actual nodes, one at `guard_history` and, as a separate case, one reopened
     with an orphan Active guard. Over N ticks the healthy node's guard count and
     `permanent_loss` do not change, and its local append succeeds.
- **Design note (owner ruling D2).** Each full-inventory settle retains one
  obligation per entry, and B's accepted persist contract requires exactly that.
  Nothing is pruned, so lifetime obligations grow roughly quadratically in edits.
  With the fixture limits (`inventory_items` 128), a replica exhausts after about a
  dozen edited rounds. R2 makes exhaustion a clean refusal. Compaction or GC is not
  part of IC-3.

### R3 — Failed rounds retry every tick with no backoff

- **Findings:** A P2-1, the retry part; B P2-2.
- **Disposition.**
  - Apply per-peer bounded exponential backoff after every failed round. It is
    derived from `deadline_ms` and `tick_ms`, and it is capped.
  - The existing collision symmetry breaker is kept.
  - A failing peer's unchanged manifest is not retained again.
- **Closure test.** A peer that fails repeatedly after its inventory. Guard and
  observation consumption per interval stays bounded, and the healthy node still
  accepts an append.

### R4 — Cancellation before any guard does not stop a later `begin_ingress`

- **Findings:** A P2-2; B P2-1.
- **Disposition.**
  - **Local ingress:** the wait on `exchange_gate` is bounded by the remaining
    deadline. A deadline or stop token is checked under the session lock
    immediately before `begin_ingress`; if it has fired, refuse with no guard.
  - **`serve`:** dial tasks check stop before `round`, and `finish_service` closes
    links registered after its snapshot.
  - Check the loss `PersistResult`.
- **Closure tests:**
  1. Hold `exchange_gate` across a local append's deadline, with a SIGTERM
     variant: no new guard, no loss, and the prior complete cut stays complete.
  2. Stop `serve` while a dial completes after the stop: no new guard.

### R5 — Definitive refusals are never classified, and resume fails fatally

- **Findings:** B P1-2.
- **Disposition.**
  - On a definitive verifier or native refusal, settle a coupled
    `Rejected(result)` classification in the same image.
  - Exclude rejected refs from `node_missing`.
  - `resume_node_inputs` classifies or skips, and never fails open. A transient
    Unavailable stays Missing and is not fatal.
  - Correct the expectation in `ic3_node_start.rs:508-512`.
- **Closure tests:**
  1. A local append is refused, then the node reopens. The obligation is
     `Rejected`, the cut is otherwise complete, and an exact retry after quota
     relief still returns the original receipt.
  2. Two actual nodes. The holder serves a bundle with a mutated receipt. The
     victim classifies it once, does not request it again, and restarts.

### R6 — The trusted-observation barrier runs on every exchange step

- **Findings:** B P1-3.
- **Disposition (owner ruling D1(b), 2026-10-05).**
  - C observes the trusted cut once per round, under the gate. The round's
    HELLO, ready, header and guard steps use that cut.
  - B's `persist_observed` reads the provider's cut first. When it equals the
    durable floor's cut (policy bytes, time, sessions, time floor, policy
    generation and digest), it returns that cut without writing the marker.
  - The marker is written only when the cut differs. The order of the marker,
    persistence and clear writes is then unchanged.
  - This hunk changes accepted B code. Reviewer B re-verifies it against B's
    crash table.
- **Closure test, whichever option is ruled.** SIGKILL the actual binary at each
  marker cut still reachable mid-round, from `node_hello`, `node_verify_hello`,
  `node_guard` and `begin_ingress`. Each must be followed by a qualified reopen
  with the exact guard state, or the window must no longer be reachable.

### R7 — The interpreted Operation budget is enforced on decode only (A2 R2 residual)

- **Findings:** B's A2 State closure P2-1, on the original A2 R2 root. It is not a
  new root.
- **Disposition (owner ruling D4, 2026-10-05: verify before selecting).**
  - Every durable writer decode-verifies the encoded image under the same limits
    before intent and selection. The writers are the disk pair's transact and
    reserve paths, and any other path that selects encoded bytes for a later
    reopen.
  - An image that would not decode is `Refused`, the prior image stays selected,
    and no `Committed` is reported.
  - The pinned codec and the B1 qualification record are not touched.
  - TypedUsage and TypedContract state that `encode` does not apply the
    interpreted budget, and that durable writers verify.
  - Codec encode/decode symmetry is logged for a later codec revision.
- **Closure test (B's B-level witness).** Grow an image whose interpreted count
  crosses `decode.items` while its outer count does not. The checkpoint is refused
  before intent and selection, the prior image reopens, and no `Committed` is
  reported. Show the RED first on the current writer.

## Nonblocking (P3), included in the same patch

- **NodeUsage revision.** This covers A P3-1, B P3-1 and Surface P3-2:
  - the status line;
  - the loss rule's reach, from the C3a table;
  - "a replica holding loss never prints `independent idle`";
  - the remedy is an open IC-4 question;
  - lifetime-budget exhaustion and its refusal (R2);
  - the stop and in-flight hazard (Surface P3-1).
- **Loss-rule citations** (A P3-6). Cite IC3-GUARD-002 (Design line 441),
  IC3-SYNC-004 and IC3-CUT-001 in the ledger and in C3a-Evidence.


**Tracked, not in this patch:**
- **A2 R4 residual** (A's A2 Code closure P3-1): `check-vectors.sh ""` selects
  candidate mode. The script is one of the 27 pinned codec files, so under D4 it
  waits for the next codec revision, alongside encode/decode symmetry.
- Surface P3-1 behaviour (drain versus abort on stop);
- Surface P3-3 to P3-9;
- A P3-2 to P3-5.

## Owner rulings (2026-10-05)

- **D1: option (b).** C observes once per round, and B's `persist_observed` skips
  the marker writes when the cut is unchanged (see R6). Options (a) and (c) were
  declined.
- **D2: log for IC-4.** Clean refusal at budget exhaustion is IC-3 (R2). Lifetime
  growth, compaction and GC are open IC-4 questions, beside the loss rule.
- **D4: R7, verify before selecting.** Durable writers decode-verify before
  selecting. The pinned codec and the B1 record stay untouched (see R7).
- **D3: go-ahead.** Remediation round 1 starts.
  - **Who:** a drafter agent works in chunks. Each root gets a RED and a GREEN.
  - **Checks:** three consecutive node gates, then the downstream suites and
    `crdt-production`.
  - **Re-verdicts:**
    - Reviewers A and B, context intact, re-check their own findings at the new
      settled tuple.
    - B also re-checks the R6 B hunk and the R7 residual.
    - The Surface reviewer re-checks the revised NodeUsage.
  - **Stop condition:** a third new architectural root identified by a reviewer
    stops the lane.

## Round 1 progress and owner rulings D6–D7 (2026-10-05)

**Chunk 1** (Glade `2aacbed`, `4c4c68d`, `d64121b`): the chunk-end gate passed 9/9,
with 661 tests per path. Downstream is green.

- **R7 done.** `PairStore::transact` and `create` decode-verify an image before
  intent and selection. RED, then GREEN.
- **R6 partly done.**
  - `persist_observed` skips the barrier when the cut is unchanged.
  - A round observes once, under the gate.
  - An unchanged-cut round dropped from 140 marker cuts to 0 outside
    `begin_ingress`.
- **R5 partly done.** A refused re-offer at resume no longer fails the open.
- **Two stops, both resolved below:**
  - the residual marker writes at `begin_ingress` and around Verify/Seal;
  - the Rejected classification, which IC3-CUT-002 does not define for refusals
    that depend on state.

**D6 — finish R6 by skipping the barrier for pure work.**
- The classification is in [GladeEvidenceProviderClassification](../GladeEvidenceProviderClassification.md).
- Historical verification is pure, and `begin_ingress`'s pre-write is redundant.
- Chunk 2 therefore skips:
  - `begin`/`retain_observed` around `Mode::Historical` Verify (`runtime.rs:121`);
  - `begin_ingress`'s redundant pre-write when the cut is unchanged.
- This extends D1(b) to those two B hunks. Each skip needs a test proving the work
  is pure (no `PolicyClock::current` call, no provider-field change).
- The barriers for Local verify, Seal, challenge, authenticate, the storage
  prestart and recovery are unchanged. Those are GRR-001's scope.

**D7 — round 1 scope and sequencing.** Round 1 lands R1, R4, R6 and R7, plus the
non-fatal resume from R5.
- **Deferred:** R2 (clean refusal when budgets run out), R3 (retry backoff and
  bounded re-requests) and R5's classification. They go to one later design for
  settling uncertainty, which also covers the loss rule, budgets/GC and GRR-001.
- **No re-verdict now.** After the GDL-062 extraction, one fresh Sonnet review
  covers round 1's remediation together with the changed authorization boundary.
- **Status meanwhile.** IC-3 stays formally NO-GO. The deferred roots and B's P1-2
  dispute (IC3-CUT-002) are carried as recorded open findings.

