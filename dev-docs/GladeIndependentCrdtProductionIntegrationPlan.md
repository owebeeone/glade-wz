# Glade independent CRDT production integration — IC-3ABC plan

Date: 2026-10-04. Status: **DRAFT; owner authorized IC-3ABC, gates below remain open**.
The [design](GladeIndependentCrdtProductionIntegrationDesign.md) is this packet's
source of requirements. The [review ledger](GladeIndependentCrdtProductionIntegration-ReviewCycle.md)
records exact pins, prompts, verbatim reports, merged findings and caps. Completed
new review/evidence files go under dev-docs/history. Existing/archive files and
references MUST remain unchanged; this is not a repair of the documentation move.

## Owner sequencing update — 2026-10-05

Broader Glade mainline development is paused in the delivery sequence for a
bounded interface extraction: implement replaceable authorization and key
providers with adapters preserving today's development behavior. The
[Authorization Project](GladeAuthorizationProject.md#owner-selected-sequencing-interfaces-before-broader-glade-work)
defines the tranche and exit criteria; the
[Key Management Subproject](KeyManagementProject.md) owns the signing/custody seam.
GDL-062 in the [Decision Log](DecisionLog.md) records the owner selection.

Resume mainline after actual Glade consumers use those providers and relevant
conformance, authorization, persistence, restart and exchange checks pass.
Existing findings, qualification gates and recovery limitations remain open;
this changes sequencing, not current runtime guarantees or review verdicts.
Full renewal/revocation services, production keystores and robust recovery stay
separate later work. This document update does not stop any running process.

GDL-063 selects the separate, bounded
[development replica replacement/reseed direction](GladeReplicaRecoveryProject.md#separate-development-workaround)
for unrecoverable R6 observations. It reuses authorized fresh startup and peer
sync, does not ignore old markers or resolve R5 by inventing rejection labels,
and remains unimplemented/unqualified. This does not reorder the interface-first
tranche or close existing findings.

## Outcome and exclusions

Deliver genuine scoped authorization, owned LocalProcessRestart custody/recovery
and automatic duplex exchange in two actual glade-node processes using the same
production-bound node runtime. One fresh authenticated resource and released text
profile is the bounded initial witness. Each authorized node accepts while partitioned;
reconnect heals exact history/proof identities and text without client ferrying.
Core105/API34 and unchanged text/corpus witnesses remain protected.

This is local development qualification, not live browser activation. IC-4 remains
client/Glial durable intent, compatibility rollout, enrollment, migration and
readiness. No push, desk rebuild/restart, live key/store/launcher change, seal or
existing-resource profile switch is included. Explicit scratch config/keys/floors
are provisioned by the harness. Production values need not block this bounded work.

## IC-3A — accepted semantics, typed boundaries and RED witnesses

### A1. Semantic freeze

Inspect instructions/build entry/boundary and package policy plus canonical sources
and actual signing/clock/Records/carrier/assembly seams. Draft exact profile, source
allocation, process ownership, complete floor/slot transaction schedule, original
receipt strength, current vs historical authorization, automatic exchange and
narrow reconstruction eligibility. Parent owns ledger; sole drafter owns design/plan.

Freeze one committed root/member/external-Gyld tuple. Run fresh independent,
peer-blind Consistency/Safety through the review-loop canonical template, read-only,
start/end pins. File full reports verbatim in history. Merge all findings once;
originators verify closure. Historical caps remain unchanged; this new object's
architectural count started zero. Initial review found four IDs across two unique
architectural roots and one nonarchitectural root; this semantic revision is
remediation1 of the SAME object. Material guard/identity boundary changes require
fresh full Consistency/Safety plus originating closure verification. No cap reset.

Done: both semantic axes GO, exact requirements/replacement table/allocation accepted,
no unresolved approval assumption needed for disposable dev witness. Review may
require an explicit design amendment; do not build around a blocker secretly.

### A2. Compiler-facing contract freeze

After semantic GO, implement only the reviewed contract/data/codec tranche and
refusing concrete provider seams, with tests first:

- Extract admission-data while keeping core public re-exports and canonical bytes;
  protect original behavioral assertions/loops. Any source-check path update is an
  explicit affected gate change, not removal of checks.
- Add meaningful evidence/recovery ports and complete bounded image/observation/
  reconstruction values, complete IdentityBinding and ReceiveGuard/owned IngressPermit
  begin/settle/abandon lifecycle. Use actual required methods and negative compiler probes;
  no dummy trait or implementation-type leakage.
- Add bounded canonical outer encoder/decoder and complete v1 batch decoder.
  Every State/Recovery/request/terminal/floor/inbox field and identity must survive
  round-trip or reject mismatch. Structural decoder development begins RED;
  semantic restoration validation stays Pure. Codec GREEN does not prove disk.
- Add mandatory IC3-CANON-001 pinned independent Rust/TS/Python canonical bytes/
  SHA256 vectors and negatives for every new remotely used identity/proof/transfer
  value plus frozen inner Op control. Missing language/category/pin/assertion MUST
  fail the prerequisite checklist. Each language derives from inputs independently;
  copying expected bytes or delegating another encoder is not a consumer witness.
- Add actual typed producers/consumers exercising genuine-query binding, trusted
  start observation, full owned recovery, exact recorded digest obligations and
  pre-consumption guard. Assert no recv after failed/unknown establishment and
  paired no-input/observed-all-writes-failed cuts; separate declaration hash/version
  and schema identity/hash/version mutations refuse with equal names/key bytes.
  Refusing adapters produce compiling behavioral RED for success/failure/edge
  guarantees before implementation. Compile failure is not behavior RED.
- Add reviewed package/dependency classifications and targeted selectors in contracts
  and node gates. Keep existing selectors/negative architecture fixtures/source
  checks and process-global allowlists. Record separate fast paths and impact sets.
- Extend the external app-owned Gyld declaration with frozen source-qualified IC-3
  responsibility overlay, preserving prior allocations and running its affected
  capture/conformance budget; no engine or optimization work.

Run fresh peer-blind Code/State on one settled tuple, including affected consumers
and the exact normative data/ownership/wire allocation. Done: both GO; original
Pure/API/text tests GREEN; new real-provider witnesses compiling RED; codec and
contract conformance appropriate to the refusing stage pass. Evidence separates
trusted fixture assumptions from actual crypto/disk/network execution. Remote C
use remains BLOCKED until all pinned three-language vectors/negative consumers are
GREEN; two Rust processes or browser deferral cannot waive the accepted prerequisite.

## IC-3B — genuine auth, Records host and restart

### B1. Genuine evidence provider

RED tests real strict signatures/domain separation/canonical envelopes; certified
writer possession/local challenge; exact scope/permit/sequence; current trusted
policy/clock interval; local seal and independent Begin observation; historical
validity after expiry/revocation; security rival vs genuinely qualified fork and
fresh E1. Implement smallest production node provider against EvidencePort.
Signing uses existing custom-domain functions/pinned library; no legacy-purpose
reuse or Facts synthesized by the process harness. Measure focused fast path.

### B2. Complete physical host

RED real temporary roots, trusted floor, stable lifetime lock, finite slot images,
bounded per-instance floor receive guards and owned consume/settle/abandon gate,
all-four-kind prepare/start/commit/fence/inspect, coupled custody/original receipts,
request issuance/cardinality/high-water, quotas and per-instance independence.
Implement actual StorageAttemptHost/Session plus RecoveryHost/Session without
altering accepted semantics. No successful MemoryHost fallback.

Use actual child processes with env_clear and explicitly supplied environment.
New entry-point/child-spawn checker entries follow repository instruction/owner
standing exception; no non-entry allowlist expansion. Parent controls scratch
paths; never reuse live data/key/floor roots. Actual termination witnesses require
OS process death (SIGKILL where qualified), not Drop or waiter cancellation.

Enumerate every begin-ingress floor guard write/sync/rename/ack, no-input and first
recv/partial-decode cut, joined cancellation, full observation/loss settlement and
all-writes-failed recovery with peer absent. Guard failure prevents application
consumption, not merely dispatch; post-guard failed observation AND failed marker
write must retain guard across restart. Test normal nonempty/empty round and live
never-started abandon; after restart never infer never-started from absent inbox.

Enumerate every before/after floor-intent write/sync/rename, inactive-slot write/
sync, floor-select replacement/directory sync, Started/publication/reply boundary.
Reopen can select only exact validated old or next image, preserve reserved IDs
AND active floor guards (old-slot fallback never restores guard-free earlier floor),
resolve original lost PlanKey/reply and replay terminal ahead of cached core using
genuinely retained request. Test both fence winners and late authentic/contrary
callbacks. Read before recovery completion fails unavailable.

Test data-only rollback, cloned data at foreign path, missing/wrong floor and
concurrent owner. Do not claim protection against simultaneous data+trusted-floor
rollback. Bounded external-floor trust is part of named receipt profile. Test
truncation/corruption/duplicate fields/oversized lengths/counter exhaustion/physical
allocation or sync failure and close/drain ownership. X's held worker cannot hold
Y's independent session/floor/slot; shared-device outage is not Y availability.

Done: reusable real-provider conformance, actual fault/restart/exact-retry and
unchanged affected consumers GREEN; measured focused commands and genuine mutants
filed; fresh dual component Code/State GO. No process-restart durability claim is
made before provider/format/floor tests qualify it.

## IC-3C — actual node assembly and automatic two-node witness

### C1. Production routing, startup and lifecycle

RED actual node profile dispatch and construction/release order. Extend the same
Settings/NodeStart, NodeAssembly and node_plan so exact fresh independent profile
selects owned IndependentReplica runtime instead of holder/home/legacy Store path.
Private signed qualification ingress calls that same runtime, providers and
persistent methods. Absence preserves default legacy path. The process harness
cannot inject Facts/receipts or instantiate an alternative successful admission model.

Recovery/open before append/exchange; a single injected scope owns policy/clock,
signer, Records and carrier. sdax drains owned runtime/disk tasks before resources.
Test partial start, missing provider, wrong root/tuple and canceled waiters.

### C2. Duplex and reconstruction

RED real CarrierLink/TLS HELLO capability negotiation, current scoped replica.hold,
full immutable inventory (including candidates/security/forks/original receipts),
exact bundle requests, replay/dedup and finite backpressure. Use actual Iroh transport,
not simulated transport as final evidence. Both nodes independently advertise/request/
serve; reconnect derives work from committed images/retained inventory obligations.

Before any history-bearing receive, establish Records guard and acquire owned
IngressPermit. Fixed capability negotiation may carry only already-provisioned
identity/tuple, no histories. Bound exact round/end grammar, pause application
receives between rounds and settle guard with coupled observation image. An idle
connection need not leave a guard active; a started timed-out read cannot be
silently discharged. Empty exact round settles only itself, never older uncertainty.
Join/drain before abandon/loss; Y uses independent floor/guard/worker.

Retain exact manifests and inbox entries before dispatch, park busy B/verification
reply behind A, and checkpoint classifications coupled to State/attempt history.
Combined cut exposes unresolved inventory even if core alone reports complete.
Reconstruction checks exact generation/watermark/provenance/requests/receipts/digests;
it can complete only retained adapter obligations, never clear kernel sticky state
or unresolved guard/loss. The first C remote run is gated on pinned Rust/TS/Python
vector agreement and malformed negative controls from A2/B1, not on UI activation.
Test stale cut, same-coordinate wrong hash, omitted rival/proof and old sticky image.

### C3. Actual two-process acceptance and aggregate review

Launch two independently owned actual glade-node binaries through production
bindings, scratch keys/data/floors and direct local Iroh addresses. Partition real
peer exchange, independently submit genuine signed local edits, terminate/reopen
either process while peer absent, retry lost acknowledgment with identical bytes,
heal automatically, then compare exact historical op/evidence/receipt identities
and released-engine text in both directions. No test manually posts missing peer
operations through client ingress. Repeat arrival orders for ancestry, bare rival,
genuine fork, E1 and two instances. Verify unauthorized peer/session/expired permit,
wrong tuple, quota/corruption and shutdown failures refuse honestly.

Guard the actual source/call graph so final consumer cannot substitute a fixture,
legacy holder or head-only inventory. At least one real consumer assertion rejects
each meaningful new-seam mutant (signature-domain bypass, uncoupled terminal/custody,
forgotten digest/head-only inventory and independent route through holder).

Run affected contracts/data/codec/core/API tests; unchanged ten text rows/corpus;
node targeted auth/disk/assembly/duplex/process witnesses; architecture, disabled-cfg
source checks, formatting/Clippy/type and process-global/whitespace gates. Do not
replace normal minor-edit loops with whole-workspace tests. Record selected check
commands, machine/toolchain, warm execution/build separately and unmeasured cold
context honestly; no arbitrary budget relaxation.

Freeze aggregate production tuple. Two fresh peer-blind technical reviewers cover
all four perspectives: reviewer A covers Code and Consistency; reviewer B covers
State and Safety. Both inspect the actual changed call graph, exact physical/network
evidence and every relevant ID in the design matrix, and report an explicit verdict
for each assigned perspective. Surface
is required for any actual operator/user-facing CLI/settings/config-file/API/protocol
or product promise introduced/frozen, even if named private qualification. Browser
activation deferral is not a Surface or canonical-vector waiver. Done: all required
axes GO, all findings independently closed, exact requirement coverage filed and local tree
settled. Completion says bounded actual-node qualification, not IC-4 activation.

### C3a. Directed actual-peer interruptions (added 2026-10-04)

Added at the owner's "finish C". The design's IC3-SYNC-003 row requires a
disconnect in every transfer phase. C's successful runs, B's disk cuts and carrier
conformance do not discharge it (C evidence, "Directed interruption phase coverage
— remaining work"). This step closes it before the review tuple freezes.

- **Node under test:** the actual glade-node binary, `env_clear`,
  `--independent-config`, real Iroh and disk.
- **Peer:** an in-process actual replica, opened as `lifecycle` opens it (real
  profile, `IrohCarrier`, disk session), driving the node's own exchange `round`.
  Its link is the real Iroh link wrapped by a test-only `CarrierLink` that closes
  it at an exact frame. The cut adds no production code.
- **Cut points, by the peer's frame position:** HELLO (before its hello; after
  its hello, before confirmation); readiness (before ready/busy); full inventory
  header (before the header); full inventory page (after a non-empty header,
  before its page); missing-request header and page (the same, in the request
  phase); bundle receive (before the first bundle; after one of two).
- **Each witness** stops the binary cleanly, opens its disk state and asserts the
  exact durable outcome the design requires (IC3-SYNC-003/004 and the guard
  table): no consumption in unguarded phases; in guarded phases the guard or
  qualified loss is retained, no full cut is invented, obligations are kept.
  Retry then heals automatically to equal history in both directions, without
  resetting sticky incompleteness, orphan guards or permanent loss.
- **Binary lookup:** the actual-binary library tests locate glade-node in their
  own target directory and refuse one older than the source. The previous
  hardcoded `CARGO_MANIFEST_DIR/target/debug/glade-node` ran a stale or foreign
  binary under a scratch target, and it is the owner's desk binary path.
- **Evidence:** a witness that passes on its first run is qualification evidence.
  Only a compiling assertion failure that a source change then fixes is a RED.
- **Open for IC-4 (owner, 2026-10-05):** every interrupted guarded receive is
  permanent loss, so a dropped connection, a slow peer or a stop mid-round leaves
  a converged replica permanently incomplete. IC-3 is reviewed against that rule as
  designed; IC-4 decides before live activation whether it changes (ledger, "Owner
  rulings — fix C's accept loop; the loss rule is an IC-4 question").
- **Open for IC-4 (owner, 2026-10-05, ruling D2):** every full-inventory settle
  retains one obligation per entry, and B's persist contract keeps every one, so
  lifetime obligations, observations and guard history grow roughly quadratically
  with edits. IC-3 refuses cleanly when a budget runs out (remediation R2). IC-4
  MUST decide on growth, compaction and GC before live activation.

## Glade-only review efficiency trial

The owner authorized this local trial on 2026-10-04. It changes review dispatch
and evidence preparation, not resource contracts, test requirements or acceptance
criteria. The shared review-loop skill MUST remain unchanged during the trial.

- The lane owner MUST prepare one compact packet naming the exact settled tuple,
  changed files and impacted contracts, requirement-to-test evidence, known limits,
  prior accepted checkpoints and unresolved findings. Prior acceptance MUST be
  referenced by exact source/evidence pins rather than copying whole reports into
  every prompt. Reviewers MUST retain access to controlling sources and prior
  evidence; a compact packet is not permission to omit an affected dependency.
- The two technical reviewers and the separate cold Surface reviewer MUST run
  concurrently on that same frozen tuple. Canonical role mandates and report
  sections remain in force. Each technical report MUST distinguish its two
  perspectives and give both verdicts. No reviewer may read a current peer report.
  Aggregate acceptance still requires Code, State, Consistency, Safety and Surface
  GO, plus all required original-finding closures.
- Accepted work SHOULD reuse its pinned evidence when its code and assumptions
  remain unchanged. Changed interfaces, call graphs, wire or mutation boundaries,
  compatibility rules and platform assumptions MUST receive fresh inspection of
  their affected context. Original A2 finding owners MUST verify their own deferred
  counterexamples; the consolidated reviewers cannot substitute for those closures.
- During fixes, the writer MUST run the regression and affected focused gates.
  The complete required affected matrix MUST run at the final implementation
  checkpoint. A passing check MUST NOT be repeated on unchanged inputs without a
  failure, intervening change or unresolved concern that justifies the repetition.
  Existing test selection, architecture gates and budgets are not relaxed.
- The lane owner MUST merge blocking findings into one remediation patch. Original
  reviewers SHOULD recheck their own counterexamples with retained context. A
  material boundary change still requires fresh independent coverage; historical
  remediation caps, STOP rules and nonblocking P3 treatment remain unchanged.
- Scripts SHOULD perform mechanical pin/hash checks, prompt generation and verbatim
  report filing. Reports SHOULD be compact and evidence-linked; brevity MUST NOT
  remove a concrete finding, required closure or explanation of a verdict.

The review ledger MUST record the actual reviewer dispatches, distinct blocking
root causes, repeated checks and their reasons, and available review elapsed time
and token usage. Unavailable measurements MUST be marked unavailable. The owner
will judge the trial after this gate; no cross-project skill change follows from it.

## Evidence and cap discipline

Each stage records requirement ID -> exact test/assertion -> actual RED/GREEN
command -> source tuple -> limitation. Preserve source hashes for original tests,
consumer/corpus and unchanged seams. File chronological output without rewriting
failed attempts into successful tests. Current writer never self-closes reviewer
findings. Material interface/wire/ownership changes require fresh axes.

Review-loop permits two remediation rounds per object, and only its explicitly
confined third nonarchitectural correction; any architectural issue in that third
round stops for owner decision. Cumulative roots and older stops remain recorded.
Current semantic remediation1 retains two architectural roots plus one
nonarchitectural root and all historical caps. A reviewer-classified third new
architectural root on this object triggers STOP for owner decision; no further
semantic patch may bypass it. A new filename is not a reset. Do not stop at A/B
when remaining authorized C work is feasible; do not bypass a genuine reviewed stop to meet the requested schedule.
