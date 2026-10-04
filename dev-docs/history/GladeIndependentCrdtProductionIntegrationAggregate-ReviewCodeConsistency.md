# IC-3ABC aggregate acceptance (Glade independent CRDT production integration) — CODE + CONSISTENCY AXIS REVIEW

**Review object:** The IC-3ABC aggregate at the frozen tuple. It covers the C source delta from Glade `3bfdea5921d0e500476379557dc79813ca568c07` to `87d581fdd61d02050fab8eb07dbaff1516a6a96a` (41 files), including C3a and the accept-loop correction `3c5466d`. It also covers the negative-qualification-fixture correction (`9cc4ac3`/`a0e1cb7`/`3bfdea5`) and the A2 R1–R6 surfaces as properties of this tuple. The controlling DRAFT is `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md` at root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`. Status: frozen and unreviewed. Date: 2026-10-05.

**Baseline:** Root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`, Glade `87d581fdd61d02050fab8eb07dbaff1516a6a96a`, Glial `348eed97cd1ee4f677ea2866dfabe5a81cbebee1`, Glade-discover `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69`, external Gyld `400cedcf1fff74128f366af758a0c389a23435d7`. I verified all five at START and END and they were unchanged. The only untracked files were prompts and reports, which I did not open. I read sources from the working tree, verified them hash-equal to the committed blobs, and used `git show`/`git diff` for history.

**Date:** 2026-10-05

**Axis:** Code (architecture, interfaces, call graphs, error paths, compatibility) plus Consistency (documents against their controlling graph). Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: NO-GO** — one P1 and two P2 findings block. There are six non-blocking P3 findings. I pre-commit to GO on a revision that resolves P1-1, P2-1 and P2-2 as specified, with their closure tests at a new settled tuple.

---

## 0. Evidence base

**Tuple and pins.** Each was checked with read-only Python and `git show`:
- The brief's SHA-256 matched.
- C3a-SourcePins: all 26 files match the working tree and `87d581f` blobs. The set equals `git diff --name-only 1be9be6 87d581f`.
- C-SourcePins: the 62 unchanged pins match. The 21 superseded pins are a subset of C's 83.
- All 41 files changed since `3bfdea5` are pinned.
- Codec `vectors/pins.json`: all 27 file hashes match working bytes and `9cc4ac3`.
- The `crypto_qualification` blob at `a0e1cb7` matches its SHA-256 and equals the current `node/qualification/ic3-b1.json`.
- The `ic3_auth.rs`, fixture and `auth.rs` hashes equal the B1 record. `a47691598..3bfdea5` touches only `test_gate.py`, `pins.json` and `ic3-b1.json`.

**Production source, read in full or by complete changed hunk:**
- `node/src/independent/node.rs`, `node/exchange.rs`
- `records/node_exchange.rs`, `records/node_ingress.rs`, the `observations.rs` diff, `records.rs` (lines 1–140 and 270–380)
- `accept.rs:293–383`, `server.rs:462–538`
- Diffs of `lifecycle.rs`, `assembly/config.rs` and `bin/glade-node.rs`
- Supporting code: `iroh_carrier.rs` (380–470, 560–620, 738–900), `records/persist.rs:93–200`, `records/guards.rs:3–33`, `records/loss.rs:79–120`
- sdax `plan.rs` (Stop means signal, wait `stop_within`, then abort) and `cleanup.rs:215–240`

**Test and harness:**
- `exchange/tests/interruption.rs`, in full
- `test_support/actual_binary.rs` and `test_support/children.rs`, in full
- `node_history.rs:143–560`
- `ic3_node_start.rs`: `partition_case`, the orphan SIGKILL witness, the X/Y witness, `Process` and `free_port`
- `contracts/crdt-recovery-codec/compat/{gate.py,test_gate.py}`
- `source_boundaries.rs` diff; all `#[cfg]` sites in the changed `.rs` files

**Documents:**
- Design §4.1, §5, §6, §8 and line 236–243 (E1)
- Plan C1–C3a and the trial section
- NodeUsage, in full
- C-Evidence and C3a-Evidence, in full
- Ledger lines 221–368 and 618–821
- Handoff lines 170–236
- PreRemoteQualificationEvidence, in full
- C and C3a RunLogs: section index, the mutant sections (lines 2917–3004), and the accept-loop RED/GREEN and final runs (857–972)
- Gyld `scripts/capture_glade_crdt_production.py` and the overlay ledger

**Metadata only:** the owner's target directory shows `glade-node.d` at 22:18:39, older than `glade-node` at 22:24:50.

**Not run:** no build or test was run. Writer GREEN is taken from the run logs and treated as testimony, not as proof.

## 1. Findings

### [P1-1] A rejected but decodable ingress input leaves an Active guard and parked custody that no production caller ever discharges

**Root:** nonarchitectural. It is a call-site error path, and the remedy uses the existing accepted Records API.

**Location:**
- `exchange.rs:188–190` (`guarded` → `finish_node_input(...)?`) and `accept.rs:369`, which make the same call.
- Combined with B's `persist.rs:149–166`: a settle that is Refused or Unknown parks the permit in `pending_ingress`, and the floor guard stays Active.
- `guards.rs:12–17`: `fresh` refuses with Ownership while any guard is Active.
- `records.rs:53–56`: close returns Pending while `pending_ingress` is non-empty.
- A grep finds no production caller of `retain_pending_ingress_loss` or `retry_ingress`.

**Violated invariants:**
- IC3-GUARD-002: "A rejected or oversize/partial message … retain bounded rejection/loss status".
- IC3-SYNC-004: "retain permanent loss when possible".
- IC3-GUARD-003 / NODE-002: close only after the guard is retained or settled.
- NodeUsage §Start and stop.

**Sequence (local path):**
1. A certified writer completes possession.
2. It sends a TransferBundle that decodes but that `observations::checked` rejects. Two natural examples: re-sending the Accepted bundle (with receipt) it got back as a "retry", or a Candidate carrying `evidence.admission`, which NodeUsage says it MUST NOT send.
3. `checked` returns Integrity (`observations.rs:22–37`), so `settle_ingress` is Refused and the permit is parked. The client sees only "independent local refused: Integrity".
4. From then on, every `begin_ingress` fails Ownership: all local appends and every exchange round.
5. SIGTERM: `IndependentReplica::close` returns "independent receive/storage custody remains pending", and the exit is unsuccessful.
6. After restart the guard is a generic orphan. The existing witness `actual_binary_receive_sigkill_reopen_preserves_orphan…` shows new appends are then refused.

**Peer path:** the receive closure (`exchange.rs:247–291`) only partly pre-validates. An authenticated peer can pass it and still fail `checked`/`retained`, wedging the node the same way. Examples:
- page entries that do not hash to the signed `header.manifest` (`observations.rs:72`)
- duplicate entries, or `header.number` ≠ `inventory.number`
- an inventory with entries but zero total bytes
- a bundle missing from the peer's advertised manifest (`observations.rs:363`)

**Testimony mismatch:** the Records witnesses for exactly these refusals (`node_history.rs:161–205` and `365–407`) discharge the parked permit by calling `retain_pending_ingress_loss(&id)` manually. The actual consumer never does this.

**Impact:** one malformed authenticated input permanently disables the replica's ingress and its clean stop. Within this profile it is unrecoverable, and it also triggers P2-1 on the node's peers.

**Remedy:** at both call sites, when `finish_node_input` returns Refused, discharge the parked continuation with `retain_pending_ingress_loss(guard_id)` before returning. This retains exact rejection/loss. For Unknown, keep the conservative parked state but retry it boundedly before close.

**Closure tests:**
- Actual listener: the writer sends the returned Accepted bundle, and separately a presealed Candidate. Each case must leave exactly one Loss guard and no Active guard, the next valid append must be admitted, and SIGTERM must exit 0.
- Lib exchange witness: a test link rewrites one page entry so it no longer matches the manifest. The node must retain loss, the next round must proceed, and the stop must be clean.

### [P2-1] "ready" is asserted without checking that the round's guards can be established, and failed rounds retry every tick: a stuck peer drains a healthy replica's finite guard quota

**Root:** nonarchitectural. It is internal to the C exchange driver and uses the existing busy role.

**Location:**
- `exchange.rs:320–334`: `try_lock` alone decides ready or busy.
- `exchange.rs:378` and `247`: each side opens its inventory guard right after its own sends, before it can see the peer's failure.
- `exchange.rs:533`: backoff happens only on Capacity, and only for the larger key.
- `guards.rs:9–17`: `fresh` refuses on Capacity or Active.

**Violated invariants:**
- NodeUsage: "negotiate local receive ownership… A busy link refuses before any history guard".
- IC3-SYNC-004: backpressure / "fair bounded scheduler".
- Design table: "X … held → functional independent Y remains able to receive/admit".
- Mandate: no unbounded retry.

**Sequence:**
1. Peer X holds an Active guard. That happens through SIGKILL during a receive (the accepted, documented orphan state) or through P1-1. Alternatively, X's `guard_history` is exhausted.
2. Each tick, X and Y dial each other. X's gate is free, so X answers "ready".
3. X signs and sends its header and page, then `begin_ingress` refuses, X's round fails, and the link closes.
4. Y has already opened its inventory guard. It either settles X's inventory (one more retained guard plus Missing obligations) or retains permanent loss.
5. Y's result is Unavailable, so no `retry_after` is set and Y dials again next tick. X's own outbound dial repeats the same thing on Y's inbound side.

**Impact:** Y's guard history has no garbage collection (`guard_history: 64` in the fixtures). It is consumed at up to two guards per tick; at the witnesses' 50 ms tick that takes seconds. After that, Y refuses every local append and every receive. One peer's local failure permanently disables a healthy replica. The C3a quiescence itself relies on "busy before any guard"; production never answers busy when guards are unavailable.

**Remedy:**
- Answer busy (before any guard) unless the session can begin this round's guards now: no Active or parked guard, capacity for the worst-case round plus its loss reservation, and an inventory it can produce. Evaluate this under the session lock.
- Apply bounded backoff to every failed round.

**Closure test:** two actual nodes, one reopened with an orphan Active guard (existing recipe) and, separately, one at `guard_history`. Over N ticks the healthy node's floor-guard count and `permanent_loss` must stay unchanged, and its local append must succeed.

### [P2-2] Cancellation that happens before any guard exists does not stop a later `begin_ingress`, so timeouts and clean stops manufacture permanent loss

**Root:** nonarchitectural. It is a missing cancellation check.

**Location:**
- `accept.rs:325`: `exchange_gate.lock().await` runs after challenge/response and is not bounded by the caller's deadline. Lines 330–347 then authenticate, call `node_guard` and `begin_ingress`, and read.
- `server.rs:506–510` and `527`: the deadline or stop shuts the socket, then awaits `consume` to completion.
- `exchange.rs:494–509` with `550–563`: a dial that completes after stop starts a fresh round, and `finish_service` closes only the links present in its snapshot.

**Violated invariants:**
- IC3-GUARD-003: cancellation/shutdown "first closes the permit's gate against future reads".
- Guard table row: "Before begin_ingress … no permit… Prior complete image may reopen complete".
- NodeUsage: SIGTERM "stop[s] fresh local/exchange work".

**Sequence:**
1. An exchange round holds the gate from `try_lock` through `round_history`. Each phase may wait up to `deadline_ms` for a slow peer; C3a recorded stalls of more than a second under load.
2. A local client finishes challenge/response and waits on the gate.
3. Its server deadline fires, or SIGTERM arrives, and the socket is shut down.
4. When the gate is released, the task authenticates (consuming the possession), opens a guard and reads the closed socket.
5. The read gets EOF, `retain_ingress_loss` records permanent loss, and the client receives no reply.

**Impact:** a cancellation that happened before any guard becomes permanent loss, so the replica is never complete again. This is loss reached outside the rule's own boundary (receives interrupted after they start), and a clean stop can manufacture it.

**Remedy:**
- Bound the gate wait by the remaining deadline. Pass a deadline/stop token and check it under the session lock immediately before `begin_ingress`; if cancelled, return with no guard.
- In `serve`, have dial tasks check the stop token before `round`, and close any link registered after stop.

**Closure tests:**
- Hold `exchange_gate` across a local append's deadline, and run a SIGTERM variant: no new guard, no loss, and completeness unchanged.
- Stop `serve` while a dial completes after stop: no new guard.

### [P3-1] NodeUsage was not revised after C3a and the 2026-10-05 rulings

**Root:** nonarchitectural (documentation).

**Location and defect:**
- The hash `0f8ba10a…` is identical to the handoff pin.
- Line 3 still says directed interruption qualification "remain[s] pending".
- Line 64 attributes loss only to stopping. The guide never says that a dropped connection or a deadline expiry in any guarded exchange receive leaves a converged replica permanently incomplete; C3a shows five such lossy cuts.
- It never says that such a replica never prints `independent idle`, so an operator has no safe-stop signal.
- It never says the operator remedy is open in IC-4.

**Remedy:** revise the guide against the C3a table and the ruling. **Closure:** document diff check.

### [P3-2] The independent carrier binds loopback only, while the closed profile accepts any peer address

**Location:** `lifecycle.rs:711` binds UDP `127.0.0.1:<port>`; the listener at `448` also binds loopback. `node.rs:86–99` validates only the form of peer addresses.

**Impact:** a non-loopback peer passes provisioning and then fails every tick with "independent exchange refused: Unavailable". The placement constraint is stated nowhere.

**Remedy:** refuse non-loopback peers in `Provision::read`, or document the constraint. **Test:** a profile with a `192.0.2.1` peer refuses before the data root is opened.

### [P3-3] The actual-binary staleness check trusts an out-of-date `glade-node.d`

**Location:** `actual_binary.rs:54–58`. A dep-info file that exists is used as the complete input list even when it is older than the binary; the owner's target directory is in exactly that state. Source files added after the `.d` was written are never checked, so a `--lib` run can execute a stale binary. This residual is not recorded.

**Remedy:** when the `.d` is older than the binary, use the union of its inputs and a source scan. **Test:** a `.d` older than the binary plus an unlisted newer source must be refused.

### [P3-4] The mutant evidence cannot be reproduced

**Location:** C-Evidence lines 88–99 rely on `/tmp/ic3-c-mutants.py`. Neither the script nor the mutant patches are filed; RunLog lines 2917–3004 hold outcomes only.

**Impact:** an auditor cannot re-execute the mutants or check that they are meaningful.

**Remedy:** file the mutant diffs with hashes.

### [P3-5] Plan C3's arrival-order matrix has unmapped rows

**Location:** Plan C3 requires repeated arrival orders for "…E1 and two instances". C-Evidence maps only ancestry/security and fork. The RunLog header "C3 actual ancestry security E1 both node arrival orders" names E1, but `node_history.rs:410–560` contains no fresh-epoch certificate. The C3a writer-e1 ops travel one way only, from an in-process peer.

**Remedy:** add the witnesses, or declare an explicit gap.

### [P3-6] The loss rule is cited to the wrong design ID

**Location:** Ledger lines 776–777 and C3a-Evidence lines 86 and 295–296 cite "Once lost, later successful full inventories do not clear that loss" as IC3-SYNC-004. That sentence is Design line 441, inside the IC3-GUARD-002 block. IC3-CUT-001 (lines 550–552) restates the rule.

**Impact:** an IC-4 change that amends only IC3-SYNC-004 would leave two controlling clauses in force.

**Remedy:** cite all three (IC3-GUARD-002 at line 441, IC3-SYNC-004 at 544–545, IC3-CUT-001 at 550–552).

## 2. Invariant analysis

These attacks failed, and the GO-relevant properties held:

- **Accept loop (`exchange.rs:473–542`).**
  - The `&mut` of a pinned, boxed `PortFuture` survives other branches completing, and it is re-created only inside its own handler.
  - `tasks.len()<16` only stops polling it, and it is dropped with the block before `finish_service`.
  - `held_accept` discriminates: on the reversed hunk it failed 3/3 with "closed by peer: 0", and it passed 3/3 with the hunk restored.
  - Simultaneous dials: the link whose handshake finishes first usually wins both gates, and the larger-key backoff breaks symmetry when `deadline_ms > tick_ms`. I found no strict livelock or starvation.
  - The stop-time check discriminates weakly, because its 5 s window equals the accept's own first-word bound.

- **Consumption ordering.**
  - Every history frame is read inside `guarded`; HELLO and ready/busy carry no history.
  - The Iroh `recv` reads exactly one frame (`iroh_carrier.rs:848–890`).
  - The deadline path closes the link, then awaits the receive.

- **C3a witnesses.**
  - The node-side outcomes are exact. Whether CutLink's close lands before or after the node's `begin_ingress`, the node made an invoked read on a closed link, so loss follows by rule. No production code is cut.
  - The quiescence fails closed (a 30 s `eventually`) and never hides loss.
  - "Peer loses nothing" is a property of the one-sided synthetic cut, not of a real symmetric disconnect.

- **Fixture correction.** The tests explicitly construct absence (`crypto_qualification=None`, recomputed copy hashes), keep their names and refusal assertions, and cannot hide an unrelated mismatch. B1 is tied to `434df3f` and the authentication sources are unchanged.

- **Shape and boundaries.**
  - Absence of the flag keeps legacy behaviour. Mixed or ambiguous forms refuse before any data is opened (`lifecycle.rs:146–170`, `glade-node.rs:531–539`).
  - Every `#[cfg]` sits on a braced module.
  - The new statics are test-only.

- **A2 R1–R6 at this tuple.**
  - R1: generic identities bind their arguments recursively (`values.rs:109–228`), and C's new tuple and vector encodings inherit them.
  - R2: the pinned budget code is unchanged, and C adds no type that carries an Operation.
  - R3: the actual node route is `independent_configured`, and the holder-route mutant is recorded.
  - R4: gate argv parsing is closed.
  - R5: close surfaces Pending, but P1-1 creates a Pending that no consumer can drain.
  - R6: `--output` is required and refuses an existing directory, though only through an uncaught `FileExistsError`; the default and CWD semantics are in the help text.

## 3. Risks and next action

These residual risks are below the finding bar:
- `exchange_active` is written but never read (`node.rs:138`).
- `finish_service` closes links sequentially, at up to 3 s linger each, so several unresponsive peers can exceed `STOP_WITHIN` (10 s), at which point sdax aborts `serve`.
- If the endpoint closes, `accept` returning `Ok(None)` would spin. This predates C.
- The lib actual-binary witnesses use `/bin/kill` without a `cfg(unix)` gate.
- The node gate's recorded fmt (251) and Clippy (9) baselines stand as debt, not as GREEN.

**Next action:** one merged nonarchitectural remediation for P1-1, P2-1 and P2-2 with the listed regression witnesses, plus the documentation fixes for P3-1 and P3-6, then a re-verdict at a new settled tuple.

## Assigned-perspective verdicts
| Perspective | GO / NO-GO | Blocking finding IDs or evidence |
| --- | --- | --- |
| Code | NO-GO | P1-1, P2-1, P2-2 |
| Consistency | NO-GO | P1-1 and P2-2: the tuple breaks design IC3-GUARD-002/003 and IC3-SYNC-004 and the guide's stop promise. P3-1, P3-4, P3-5 and P3-6 do not block. |
