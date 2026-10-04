# IC-3C3a directed interruption and gate-closure evidence

Date: 2026-10-05. Status: **frozen UNREVIEWED candidate** for the IC-3ABC aggregate
review. This is not acceptance. It adds to
`history/GladeIndependentCrdtProductionIntegrationC-Evidence.md`, which stays as
written except for the two corrections in the last section.

- **Range.** Glade `1be9be62bbd743b9fe30cca529204f9edcdbd822` (the C handoff
  candidate) to `87d581fdd61d02050fab8eb07dbaff1516a6a96a`: 14 commits, 26 files.
- **Controlling entries.** Plan step C3a (`GladeIndependentCrdtProductionIntegrationPlan.md`)
  and three ledger sections (`GladeIndependentCrdtProductionIntegration-ReviewCycle.md`):
  - "Owner rulings at pickup — fresh A2 closers, push, finish C";
  - "Owner ruling — three reviewers, each closing one A2 finding after its verdict";
  - "Owner rulings — fix C's accept loop; the loss rule is an IC-4 question".
- **What was not done.** No push, tag, live or desk activation, IC-4 work, Raft, or
  change to the permanent-loss rule.
- **Files with this one.** `C3a-SourcePins.json` and `C3a-RunLog.md.gz` (the full
  chronology, every failure included).

## What changed

**One production change.** `serve` in `node/src/independent/node/exchange.rs`,
+7/−1, commit `3c5466d`. Everything else is test-only:
- `#[cfg(test)]` modules inside braced test modules;
- the `tests/ic3_node_start.rs` integration binary;
- the node gate's rustfmt baseline, lowered from 252 to the measured 251.

| Glade commit | Kind | Change |
| --- | --- | --- |
| `e4cd7ca` | test harness | Runs the glade-node binary built beside the test executable, refusing a missing or stale one. The harness is shared (`independent/test_support/actual_binary.rs`). |
| `31909aa` | witnesses | The nine directed actual-peer cuts (`independent/node/exchange/tests/interruption.rs`). |
| `4c33471` | witnesses | Exact heal assertions: exactly the cut's loss survives retry, the peer loses nothing, a lossless heal reports a settled `complete=true` idle cut. |
| `a882177`, `3c19c7e` | test harness | Binary staleness check when plain `cargo test` wrote no `glade-node.d`. Each fix has a RED/GREEN. |
| `f46566c` | gate baseline | rustfmt baseline 252 → 251, the measured count. |
| `8288614` | test robustness | A test-only spawn fence (`src/test_support/children.rs`); see Gate findings. |
| `88e8b50` | test robustness | Ancestry witness profile deadline 5000 ms. |
| `3c5466d` | **production** + test | The accept-loop correction and its `held_accept` witness. |
| `920d68a` | witnesses | C3a deterministic quiescence before the clean stops. |
| `3a11f38`, `9ec63c5` | witnesses | Settle bounds derived from the profile deadline, for the busy backoff. |
| `2572948` | test robustness | Spawn settle after the refused open in the registered-roots test. |
| `87d581f` | test robustness | Witness ports from a per-process block below every OS ephemeral range; see Gate findings. |

## C3a — directed actual-peer interruptions

**Setup.**
- **Node under test:** the actual `glade-node` binary, run with `env_clear`,
  `--independent-config`, real Iroh and real disk.
- **Peer:** an in-process actual replica, opened as the binary opens one. It drives
  the node's own exchange `round`.
- **Cut:** the peer's link is the real Iroh link wrapped by a test-only `CutLink`.
  `CutLink` closes it before the peer's frame `send` (0-based), once the node's
  first `after` frames have arrived. The cut adds no production code.

**After each cut,** the witness:
1. stops the binary cleanly;
2. reopens its disk exactly as the next start would;
3. asserts the durable outcome;
4. restarts the binary and lets exchange heal automatically.

**Heal assertions (exact).** The healed replica keeps exactly the cut's loss and its
`permanent_loss`. The peer loses nothing. Then either:
- **Lossy cut:** `loss && !complete`, and no idle report;
- **Lossless cut:** a settled `complete=true` idle report.

| Cut (`name`) | Phase (design row) | `send`/`after` | Guards opened by the cut | Healed node |
| --- | --- | --- | --- | --- |
| `hello-before-peer-hello` | HELLO | 0/1 | none: nothing consumed | complete, 0 loss |
| `hello-before-peer-confirmation` | HELLO confirmation | 1/2 | none | complete, 0 loss |
| `readiness-before-peer-ready` | ready/busy | 2/3 | none | complete, 0 loss |
| `inventory-before-header` | full inventory header | 3/5 | inventory → loss | 1 loss, `complete=false` |
| `inventory-after-header-before-page` | full inventory page | 4/5 | inventory → loss | 1 loss, `complete=false` |
| `request-before-header` | missing-request header | 5/7 | inventory settled, page → loss | 1 loss, `complete=false` |
| `request-after-header-before-page` | missing-request page | 6/7 | inventory settled, page → loss | 1 loss, `complete=false` |
| `bundle-before-first` | peer bundle receive | 7/8 | inventory, page settled; bundle → loss | 1 loss, `complete=false` |
| `bundle-after-first-of-two` | peer bundle receive | 8/8 | inventory, page, one bundle settled; bundle → loss | 1 loss, `complete=false` |

**Cuts before any guard** (HELLO, readiness). The floor guards, observations,
obligations, `permanent_loss` and history all stay equal to their values before the
cut. That is the IC3-GUARD table: no permit, no consumption.

**Guarded cuts.** The witness asserts:
- the exact new guard statuses, by role;
- no full cut is invented;
- obligations are kept.

The loss persists after an otherwise complete heal. That is IC3-SYNC-004 as designed
(see "The permanent-loss rule" below).

**Lane owner's runs on 87d581f.** `--lib independent::node::exchange` passed 10 of 10
three times (24.8 s, 24.2 s, 23.3 s). One more run with `--nocapture` printed each
cut's healed outcome:
```text
c3a heal=hello-before-peer-hello history=3 accepted=3 node_complete=true node_losses=0 peer_losses=0 node_idle=Some("3d6f96840599e9ed3116fa4c401e69fc630d22537c9ce6f71e8047d520985fb8 complete=true")
c3a heal=hello-before-peer-confirmation history=3 accepted=3 node_complete=true node_losses=0 peer_losses=0 node_idle=Some("3d6f96840599e9ed3116fa4c401e69fc630d22537c9ce6f71e8047d520985fb8 complete=true")
c3a heal=readiness-before-peer-ready history=3 accepted=3 node_complete=true node_losses=0 peer_losses=0 node_idle=Some("3d6f96840599e9ed3116fa4c401e69fc630d22537c9ce6f71e8047d520985fb8 complete=true")
c3a heal=inventory-before-header history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
c3a heal=inventory-after-header-before-page history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
c3a heal=request-before-header history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
c3a heal=request-after-header-before-page history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
c3a heal=bundle-before-first history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
c3a heal=bundle-after-first-of-two history=3 accepted=3 node_complete=false node_losses=1 peer_losses=0 node_idle=None
test result: ok. 10 passed; 0 failed; 0 ignored; 0 measured; 433 filtered out; finished in 24.13s
```

**First runs.** The witnesses' first runs exposed fixture and harness defects, never
a production change:
- a HELLO fixture's certificate epoch;
- a deadline calibrated to 5000 ms;
- live-custody convergence;
- quiescence.

Each is recorded in the run log. A passing first run is qualification evidence, not
a RED.

**Coverage against C's "remaining work" table.**
- **Closed by C3a:** HELLO/confirmation/ready-busy, the full inventory header and
  page, the missing-request header/page, and bundle receive.
- **Not changed:** the "Selected inbox / native dispatch" row. No transport-coupled
  cut at the dispatch boundary was added. The existing retained-inbox witness
  (an OS kill after selection, before dispatch, then a real restart with the peer
  absent) remains its evidence.

## Gate findings

**Why these appeared now.** A, B and C evidence each used targeted selections, and
no earlier IC-3 evidence records a full node gate run. The 9-component node gate
(`node/check.sh`, both the hand-written and the `GLADE_NODE_ASSEMBLED=1` paths)
first ran over IC-3 here. Lane-owner attempts 1–3 failed. In order:

1. **Actual-binary lookup.** Plain `cargo test` writes no `glade-node.d`, and
   rustc's `deps/` dep-info names only the bin crate's own file.
   - **Fix:** without `glade-node.d`, staleness is judged against every non-test
     `.rs` under `node/src`.
   - **Evidence:** a882177 and 3c19c7e, each RED then GREEN.
   - **Residual:** a change confined to a dependency crate is not seen by a
     `--lib`-only run. A full `cargo test` rebuilds the binary first.
2. **Lock reopen during child spawns (B paired tests, `Ownership`).**
   - **Cause:** a `posix_spawn` child holds a copy of every parent descriptor until
     exec, close-on-exec ones included. A root lock released in that window was
     refused on immediate reopen.
   - **Measured:**

     | Condition | Failures | Reopens |
     | --- | --- | --- |
     | no spawners | 0 | 1.70M |
     | concurrent spawners | 3,460 | 1.24M |
     | spawners with the fence | 0 | — |
   - **Fix (`8288614`), test-only:** the test executable spawns one child at a time
     (one `RwLock`). Each in-process reopen of a released root first waits out a
     spawn in flight.
   - **Evidence:** RED 10/10 with the fence stubbed, GREEN 10/10. `2572948` adds the
     settle the fence missed after a refused open (RED 2/500, GREEN 0/1500 under 4
     fenced spawners).
   - **Not production behaviour:** the binary spawns no children while it holds a
     root.
3. **Ancestry witness deadline (`88e8b50`).** Under full-suite load, a 1000 ms
   control receive expired. The peer's in-flight guarded receive became permanent
   loss, by design, so no idle cut could settle. The witness now uses 5000 ms, as
   the interruption witnesses do.
4. **The accept loop (production; next section).** The gate passed, failed in the
   `ic3_node_start` automatic-exchange witness, then passed. Diagnosis traced the
   failure to `serve`.
5. **Witness port race (`87d581f`).** The lane owner's final run on 2572948 failed
   on the assembled path. The C test
   `corrupt_x_node_recovery_and_wrong_scope_do_not_block_independent_y` got
   `Address already in use (os error 48)`.
   - **Cause:** both witness port pickers bound `127.0.0.1:0` over TCP and released
     the port; the node binds it, as its TCP listener and its Iroh UDP door, some
     time later. macOS hands out ephemeral ports sequentially (51683, 51684, … were
     observed), so any socket's own `bind(0)` in that window can take the port. A
     parallel witness's carrier is one such socket.
     - lib: `actual_binary::port`;
     - `ic3_node_start`: `free_port`.
   - **Fix:** ports now come from a per-process block below every default
     ephemeral range: 32 blocks of 384 starting at 20000, all below 32768 and above
     every desk port, checked at compile time.
     - They are never repeated within the process (a test-only atomic counter).
     - Each port is checked free over both TCP and UDP when handed out.
   - **Evidence:** RED: both new tests failed on the old pickers with ephemeral
     ports. GREEN: both pass. The affected suites passed three times each on both
     paths.

## Accept-loop correction (owner ruling 2026-10-05)

**Defect.** `serve` wrote `accepted=replica.carrier.accept(),if tasks.len()<16` inside
`tokio::select!`. That created a new accept future on every loop iteration. Each
tick, or each finished task, dropped an inbound attempt still in its handshake, and
its connection was closed. Rounds starved under load.

**Fix (`3c5466d`).**
- `let mut accepting=replica.carrier.accept();` is created once, inside the loop's
  async block.
- The branch polls `&mut accepting` and re-creates it first thing in its handler.
- The `tasks.len()<16` precondition still only stops polling. The pending attempt
  is kept, not dropped.
- At stop, the one pending accept is dropped once, with the block, before
  `finish_service`, whose drain is unchanged.

**Witness:**
`independent::node::exchange::tests::interruption::held_accept::inbound_attempt_in_flight_across_serve_iterations_completes_its_round`.

- **Setup.** It runs against the peer's actual `serve`, with real Iroh, real disk
  and the peer's configured door. A raw dialer holding the node's endpoint key
  completes its QUIC handshake. It then withholds the carrier's first word for 20 of
  the peer's 50 ms ticks, then runs `round` as the dialer.
- **Stop-time check.** A second attempt is held in the accept at stop, and its
  connection must close once `serve` returns.
- **RED.** On the old loop: `Err("Transport(\"closed by peer: 0\")"); dialer [];
  peer []`. The peer closed the attempt, and its serve never saw it.
  - The agent: 5 of 5, before the stop-time check was added.
  - The lane owner, on the committed test: 3 of 3. This was a scratch copy at
    2572948 with only the `exchange.rs` hunk reversed.
- **GREEN.** With the hunk restored byte-identical: 5 of 5 by the agent, 3 of 3 by
  the lane owner, ~9.3 s each. The time is dominated by the existing stop and
  carrier-close linger.

**Consequences, all test-side.**
- **Simultaneous dials.** With accepts kept, simultaneous dials now both complete
  as busy. The larger key backs off one `deadline_ms`; this symmetry breaker is
  existing and unchanged. One backoff was measured at 5.9 s of an 8 s window.
- **Settle bounds.** Witness settle bounds are now 8 s plus the profile deadline,
  derived from that deadline and not merely widened:
  - the ancestry witness, `3a11f38`;
  - the authorized `ic3_node_start` automatic-exchange case, `9ec63c5`, with a
    5000 ms deadline. Its refused case keeps 1000 ms, which bounds its 5 s
    shutdown drain.
- **C3a quiescence (`920d68a`).** The old fixed 1 s drain could let a
  backoff-delayed confirming round be cut by the clean stop. A stop inside a round
  is permanent loss by design. The witness now holds the peer's `exchange_gate`: a
  round in flight finishes, and every later round answers busy before any guard.
  It then waits until the node's durable floor has settled every guard of the
  peer's last round, which is 2 plus the node's request size on that round's
  channel. The exact heal assertions are unchanged.

## Gate and check results

### At Glade 2572948 (the accept-loop tree, before the port fix)

**Gate, three consecutive runs (agent).** `verify.sh gate` (`node/check.sh`): g1,
g2 and g3 each `GATE: PASS -- all 9 components passed`.
- Tests: 653 across 26 test binaries on both paths. The lib alone has 431.
- Wall times: 504 s, 492 s and 484 s.
- Baselines: rustfmt 251 hunks (at baseline), clippy 9 (at baseline). glade-wire is
  at 1 hunk and 7 warnings, its baselines.
- process-globals: nothing new.

**C3a selection (agent).** `--lib independent::node::exchange`: 10 of 10, three times
(26.5 s, 24.1 s, 24.4 s).

**Lane owner final run (attempt 4): FAIL.** The hand-written path passed (653
tests). The assembled path failed only on the port race (Gate findings 5).
- Downstream: all six suites green:
  - client-rs 37+13+1;
  - client-ts 60;
  - grip-share 19;
  - glade-gwz 10+1+10+1;
  - grazel 32+3+5+1;
  - glade-gyld 251 (1 ignored)+1+1+41+1.
- `contracts/check.sh crdt-production`: exit 0, 189 tests.

### At Glade 87d581f (frozen)

Three consecutive `verify.sh gate` runs by the lane owner (`node/check.sh`, both
paths); the first was `verify.sh all`, so the downstream suites ran too.

| Run | Gate | Hand-written | Assembled | lib (hand-written / assembled) |
| --- | --- | --- | --- | --- |
| 1 (`all`) | `GATE: PASS -- all 9 components passed` | 656 / 26 binaries | 656 / 26 | 433 passed, 10 ignored; 167.6 s / 174.3 s |
| 2 | `GATE: PASS -- all 9 components passed` | 656 / 26 | 656 / 26 | 152.8 s / 153.1 s |
| 3 | `GATE: PASS -- all 9 components passed` | 656 / 26 | 656 / 26 | 149.7 s / 166.6 s |

The 656 tests are 653 plus the three port tests.

**Every run.**
- rustfmt: glade-node 251 and glade-wire 1, both at baseline.
- clippy: glade-node 9 and glade-wire 7, both at baseline.
- process-globals: `160 files, 3 allowlisted items (0 debt, 3 permanent); nothing new`.

The new test-only statics, like `children.rs`'s lock, are outside the guard's
production scope.

**Downstream (run 1).** All six suites green:
- client-rs 37+13+1;
- client-ts 60;
- grip-share 19;
- glade-gwz 10+1+10+1;
- grazel 32+3+5+1 (32 is C's growth over the lane script's 30);
- glade-gyld 251 (1 ignored)+1+1+41+1.

**crdt-production.** `contracts/check.sh crdt-production` on 87d581f: exit 0, 189
tests.

## The permanent-loss rule — open for IC-4, unchanged here

Every interrupted guarded receive is retained as permanent loss, and later successful
full inventories do not clear it (design IC3-SYNC-004). C3a and the gate showed three
ways to reach it:
- a dropped connection;
- a peer slow to bind under a short deadline;
- a stop during a round.

The replica's history converges, but it never again reports a complete cut. IC-3 is
reviewed against the rule as designed. Before live activation, IC-4 MUST decide:
- whether a receive that consumed no input, or whose obligations a later complete
  exchange re-observes, may settle without permanent loss;
- what an operator does with a permanently incomplete replica.

## Known residuals (recorded, not closed)

1. **Unfenced integration binaries.** `ic3_disk`, `ic3_node_inbox` and
   `ic3_node_start` run as separate processes, so they cannot use the lib's
   test-only fence. They can meet the same spawn/lock-reopen hazard; no failure has
   been seen. Closing it needs a fence in `tests/ic3_disk_fixture` and settles at
   their reopens.
2. **Fixed initial wait.** Under heavier-than-gate artificial load (a full lib suite
   alongside), the `ic3_node_start` automatic-exchange witness failed 1 of 10 by its
   fixed 5 s initial wait. The exchange still happened. Nothing in the profile
   justifies a longer bound. Not seen under gate load.
3. **Fork-proof witness bounds.** The fork-proof two-binary witness in
   `ic3_node_start` keeps its 1000 ms deadline and 8 s settle. No failure has been
   seen.
4. **Duplicated carrier details.** `held_accept` duplicates the carrier's private
   preamble (`gcl1`) and frame layout in test code. A carrier change would fail it
   loudly, not pass it silently.
5. **No dispatch-boundary cut.** The selected-inbox/native-dispatch boundary has no
   transport-coupled directed cut (above).
6. **Duplicated port allocator.** The integration binary `ic3_node_start` repeats
   the library's port allocator, since it cannot use the lib's test-only module.
   Two test processes whose ids are equal mod 32 and that run at the same time
   share a block. The TCP/UDP check then skips ports held at hand-out time, but
   not a port the other process is about to bind. Cargo runs one test binary at a
   time.

## Corrections to the C evidence

- **Binary lookup.** C-Evidence says the actual ancestry/security lib consumer
  "requires the actual binary built at `node/target/debug/glade-node` first". Since
  `e4cd7ca`, actual-binary tests locate glade-node in their own target directory
  and refuse a missing or stale one. The old hardcoded path was the owner's desk
  binary path, and under a scratch target it ran a stale or foreign binary.
- **Remaining-work table.** C-Evidence's "Directed interruption phase coverage —
  remaining work" table is discharged by C3a for every row except "Selected inbox /
  native dispatch", whose evidence is unchanged.

## Source pins

`C3a-SourcePins.json` pins the 26 files changed in the range: the SHA-256 of their
committed bytes at `87d581f`.
- 21 of C's 83 pins are superseded by it.
- The other 62 were re-hashed at `87d581f` and are byte-equal to C's pins.
- `accepted_review_record` stays null until independent acceptance.
