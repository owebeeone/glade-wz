# Resource authorization and permission lifecycle project

Date: 2026-10-05.
Status: **owner-selected separate project direction; interface and extraction design pending**.

## Purpose and owner direction

The owner wants permission issuance, expiry, renewal, revocation, authority
coordination and key-management complexity outside Glade's core. Build an
independently testable, reusable authorization project. Glade asks whether the
specific caller may perform the specific action, enforces the result, and retains
the evidence needed for its own durable operations. This brief establishes scope;
it does not move production code, create a repository/chat, select a wire protocol
or claim a completed extraction.

Private-key custody and cryptographic operations belong to the separate
[Key Management Subproject](KeyManagementProject.md). Authorization owns the
policy approval and key-to-principal trust relationship, not raw secret storage.

Authorization is independently owned but has a real integration contract with
Glade. A bare reusable boolean cannot stand in for the existing request-bound
proof, current-versus-historical decision and durable-start requirements.

## Current code structure: separated contracts, coupled implementation

| Location | Current responsibility / coupling |
| --- | --- |
| `glade/contracts/crdt-evidence-api` | Independent contract crate: `EvidencePort::verify`, `seal`, `observe`, `BoundQuery`, `EvidenceObservation`. |
| `glade/contracts/crdt-admission-core` | Pure admission state machine; consumes explicit evidence replies/effects rather than running a renewal service. |
| `glade/node/src/independent/auth/` | Concrete `GenuineEvidence`: keys, current policy/time, proof checks, challenge/session custody and original admission sealing. It is a module in the node crate, not an independent project. |
| `glade/node/src/independent/records.rs` | `DiskHost`/`DiskSession` own concrete `GenuineEvidence<P>`. Generic parameter P substitutes the policy/clock source, not the whole authorization provider. |
| `glade/node/src/independent/records/runtime.rs` | Calls concrete evidence verification/sealing; also accesses concrete provider custody. |
| `glade/node/src/independent/records/authentication.rs` | Couples observed policy/time and sessions to physical floors/images and native callbacks. This is where the interrupted-marker problem crosses into storage. |
| `glade/node/src/independent/node.rs` | Current development source returns a configured fixed trusted cut. It is not a running expiry/renewal/policy-distribution service. |

The existing trait is a useful starting seam, not proof that the concrete
implementation is currently replaceable throughout Records. Folder movement
alone would not remove direct concrete-state and recovery dependencies.

## Responsibility boundary to design

| Authorization project owns | Glade owns |
| --- | --- |
| Identity/key trust, signed grant/revoke semantics and capability evaluation | Authenticated caller/request context and canonical resource/action identity supplied to the provider |
| Permission issuance, expiry, renewal and authority freshness/ordering | Applying Allow/Deny/Unavailable outcomes to its operations; unavailable is not an implicit grant |
| Provider policy/session custody and authority recovery guarantees; approved signing through the key-management interface | Admission, CRDT payload/structural validity, immutable history, storage receipts and original operation identity |
| Clock/issuer adapters and selected authority ordering; quorum-signing coordination with the key subproject | Node lifecycle/composition, transport and durable operation/recovery coordination |
| Independent conformance and failure tests | Focused adapter and actual durable-start/restart consumer tests |

The evidence adapter MAY combine authorization results with Glade-specific
payload validation and admission evidence. Do not move CRDT merge/ancestry/fork
logic into a generic permission engine merely because today's EvidencePort covers
more than a simple permission query.

The proposed decision contract MUST bind subject, resource/action, exact relevant
request context, authority scope/version and validity/freshness evidence. It MUST
separate current permission from historical validity, expose unavailable/unknown,
and define expiry, consumption, retry and lifecycle where applicable. Names and
signatures remain proposals; this task introduces no new public interface.

Glade MUST NOT turn a previously successful check into unlimited later authority
or remove the current persistence barrier just because the checker was extracted.
The adapter must reconcile the existing protected Started/callback/receipt
contract with the new provider's custody and recovery guarantees. Existing core
interfaces/representations remain controlling until an explicit amendment.

Separate project does not require a remote call for every operation. A local
injected implementation may check authenticated cached capabilities under a
selected offline profile. Renewal/management may communicate with authorities.
No new mandatory centralized login service or online read oracle is selected.

## Concepts, API and deterministic logic

The working concepts are principals (users/devices/agents/services), nodes,
resources, actions, authorities, grants, scope/conditions, credentials, policies
and request-bound decisions. Ownership, membership and delegation are relationships.
Authority is an empowered role; a node does not acquire it by merely existing.

Separate two consumer surfaces: Glade's operation-decision API, and the
management API for grant/revoke/renew/enrollment. The first supplies authenticated
subject, canonical resource/action and relevant request context; it receives
Allowed, Denied or Unavailable with the applicable validity/proof and lifecycle
contract. An unsigned cached boolean is insufficient for durable admission.
Exact public signatures are not selected.

Authorization logic SHOULD be deterministic state transitions over explicit
requests, authenticated observations, time and effect results. It emits requests
for required network information, persistence, clocks or signing; adapters
execute them and return explicit outcomes. The host MUST NOT turn arbitrary
peer information into current authoritative policy or pretend an effect was
durably completed because the state machine requested it. Key management is a
replaceable adapter/subproject; Glade-specific payload and storage semantics stay
in Glade's adapter/core.

The authorization contract and implementations MUST have independent compilation
and fast conformance boundaries. A separately named module that still depends on
the Glade executable does not satisfy the owner's separation direction.

## Sources and library roles

Follow [BuildEntry](GladeBuildEntry.md),
[LibraryBoundaryAndTestingPolicy](LibraryBoundaryAndTestingPolicy.md),
[GladePackageArchitecture](GladePackageArchitecture.md), the existing
[authorization model](glade/GladeAuthzModel.md), and the current
[typed evidence/admission contract](GladeIndependentCrdtProductionIntegrationTypedContract.md).
The package architecture already proposes an independent trust contract/core
boundary. Exact crate/repository names and actual graph adoption remain open.

Proposed roles: a small contract/data boundary; a deterministic policy evaluator;
replaceable provider implementations; and composition/I/O adapters. Contracts
MUST NOT depend on Glade's node executable, concrete storage/transport or the
permission implementation. Pure/data classifications need meaningful rationale,
not artificial marker traits. Concrete dependencies, roles, budgets and conformance
are reviewed under the existing library policy before implementation.

## Permission lifecycle requirements captured during owner discussion

The following material moved from the initial replica-recovery brief. It is
owned here from this point; current production behavior is not changed.

## Related issue GRR-008: revocation freshness while absent or disconnected

The owner also identified that a healthy or restarted replica can miss a
revocation that occurs while it is disconnected. This is independent of an
observation marker. A marker addresses a possibly learned but unpersisted cut;
it cannot reveal a remote policy change the replica never received.

The current design explicitly permits an unaware authorized replica to admit
within its remaining finite offline window; learned revocation or expiry stops
new admission. A valid earlier Started and original historical receipt retain
their meaning. This project MUST state whether that bounded lag is acceptable
for each relevant resource/action, rather than imply immediate global revocation.

Evaluate trusted-time-bounded offline permits, fresh authority requirements for
selected actions, and explicit delayed-revocation profiles. Restart MUST NOT
renew a permit or restart its expiry clock. Requiring current authority can reduce
disconnected availability; allowing cached authority admits a declared revocation
lag. No policy is selected here, and no production claim follows from the fixed
development policy/time provider.

### Owner direction: peer ownership and renewable external access

The durable owner grant and the temporary permission lease are distinct. In the
general design, the owner signs/appends the grant to the resource share's policy
binding; resource replicas, including authorized external holders, retain the
authenticated grant/revocation history and derive its policy fold. Storage on B's
node does not make B an issuer or permit B to rewrite A's signed authority. Renewal
derives from the owner's still-active grant, subject to freshness requirements.
Specify the grant-write acknowledgement/failure domain instead of assuming all
owner nodes persisted it simultaneously.

The owner described two relationship classes: long-lived membership among their
own nodes, and expiring, renewable access granted to other owners for particular
resources. Node membership and resource/action permissions MUST remain distinct.
Long-lived membership is not irrevocable trust in a compromised/lost device or
blanket access to another owner's resources.

The expiring object is the signed permission associated with a principal/key,
not necessarily the cryptographic key itself. Three or five minutes were examples,
not a selected duration. Receiving nodes MUST enforce scope, signature, key
possession and expiry independently of what a sender claims its local state says.
A receiver that knows revocation denies applicable new requests immediately;
an unaware receiver can accept only within the declared remaining lease window
and clock assumptions. Sender restart or reconstructed state does not extend
that window.

Renewal MUST consult authoritative owner policy. Owner policy/revocation state
and any renewal-serving owner replicas need explicit durable recovery and
freshness rules; updating one owner node is not proof that an unaware owner peer
cannot renew a revoked grant. If no authorized issuer can establish current
policy, it cannot claim a valid renewal from stale state. Expiry bounds the stale
access window only if that stale state cannot keep issuing fresh permissions.

This direction applies to current requests, including receiving-node reads,
writes and serving as profiled. Previously valid durable writes can still arrive
as historical CRDT evidence after expiry/revocation under the existing contract.
Historical import is not a fresh grant. Any desired change to those import rules
or to which nodes may issue original admission receipts needs a separate explicit
selection. Revocation also cannot erase data a peer already received.

### Owner requirement: one authoritative revocation/renewal decision

Owner clarification: the concern is not disclosure or copying of the grant.
Independent eventually replicated copies MUST NOT each renew from their local
view after another node has acknowledged revocation. Grant, revoke and renewal
need one logical authoritative decision point for the relevant permission domain.

Once that authority durably acknowledges revocation, subsequent issuance MUST
observe it and refuse renewal unless there is a later explicitly authorized
regrant. Revocation and issuance MUST have a defined order. Retrying delivery of
a permission genuinely issued earlier MUST NOT move its original expiry forward.
An ordinary replica's cached grant fold or long-lived owner membership alone is
not evidence that it may issue a fresh permission.

A single designated physical issuer is the simplest candidate; it must persist
policy before acknowledging changes, and unavailable/uncertain authority stops
renewal. Fault-tolerant replication is another candidate only if it implements
the same logical ordering and prevents stale or isolated copies from issuing
independently. Physical topology, failover/fencing and acknowledged durability
class remain unselected. This is a consensus-controlled-resource candidate for
the later Raft work, not approval or completion of Raft production integration.

One acknowledged revocation immediately blocks subsequent renewal at the logical
authority. Already issued offline permissions can remain usable at unaware
receivers until their original deadline and declared clock tolerance. Immediate
rejection at every disconnected receiver would require a different availability
contract. Policy history can still replicate for local checks; its eventual
replication alone is insufficient authority for fresh issuance. This requirement
must be reconciled with the existing local-check/capability-chain design rather
than silently treating an ordinary policy replica as a current issuer.

### Authority expiry and renewal work item

Owner direction: define an expiry system for authority. Existing finite permit
windows are a primitive, not a production issuance/renewal/clock service. The
project MUST specify expiring permissions separately from stable principal and
resource identity; lease expiry need not destroy either identity or stored data.

The proposed contract to evaluate is:

- An authenticated permission lease binds issuer, principal/key, resource/scope,
  allowed actions, policy version, not-before time and absolute expiry. Exact
  representation and compatibility remain unselected.
- Only the applicable authorized issuer may renew the lease, after checking
  current policy and revocation. A holder MUST NOT renew itself merely because
  it is disconnected, restarted or cannot reach the issuer.
- Each authority-dependent action checks its applicable lease and the complete
  trusted time uncertainty interval. Unknown or unsafe time MUST NOT extend a
  permission. Restart, clock rollback, timer reset and delayed delivery MUST NOT
  extend expiry.
- Resource/action profiles select a maximum offline authorization window and
  refresh policy. Sensitive actions MAY require fresh authority instead of
  cached offline permission. No duration is selected by this brief.
- Failed renewal after expiry blocks the relevant new actions. Any queued edits
  remain explicitly pending/unauthorized for that action; they are not silently
  acknowledged as accepted. Reads and serving have their own applicable profiles.
- Learned revocation stops applicable new actions promptly; disconnected expiry
  bounds stale use according to the declared time/issuer assumptions. Expiry is
  not a promise of instantaneous revocation across a partition.
- Earlier valid Started outcomes and original historical receipts keep their
  meaning. Expiry does not retroactively rewrite those facts or erase data.

Design evaluation MUST include issuer unavailability, missed revocation,
revocation followed by regrant, renewal races, duplicate/lost renewal replies,
clock uncertainty/rollback and process death before/after renewal persistence.
This captures the required work without selecting a new wire format, TTL,
provider implementation or production security profile.

Owner-selected starting clock approach: use OS system time for coarse expiry in
the development profile. Store absolute deadlines and inject the clock through
the existing provider boundary; do not introduce ambient process-global clock
reads throughout domain code. Restart MUST NOT start a new countdown. Specify
clock-skew tolerance and behavior on detected backward movement during design;
those values are not selected yet. Monotonic elapsed time MAY supplement checks
within one process but does not alone carry expiry across restart. Recorded time
floors can detect some regressions, not prove a dishonest or rolled-back system
clock correct. This choice assumes an ordinarily maintained OS clock and does
not establish adversarial clock/rollback protection for release.

### Established standards as the evaluation baseline

The permission lifecycle need not be invented from scratch:

- [OAuth authorization and renewal](https://www.rfc-editor.org/rfc/rfc6749.html)
  defines scoped access-token lifetimes and validated renewal. Glade still needs
  an explicit current-policy/revocation check at its issuer; a refresh credential
  does not grant indefinite renewal despite revocation.
- [OAuth security best current practice](https://www.rfc-editor.org/rfc/rfc9700.html)
  and [proof of possession](https://www.rfc-editor.org/rfc/rfc9449.html) provide
  client authentication and sender-bound credential references. Retain Glade's
  existing writer-possession guarantee rather than silently substituting bearer
  possession alone.
- [Token introspection](https://www.rfc-editor.org/rfc/rfc7662.html) specifies
  online active/expired/revoked status checks. Offline validation has a different
  freshness/availability contract; cached status is not instantaneous revocation.
- [JWT expiry claims](https://www.rfc-editor.org/rfc/rfc7519.html) and
  [CBOR Web Tokens](https://www.rfc-editor.org/rfc/rfc8392.html) are absolute-time
  and representation references. Current signed canonical Glade permits are not
  claimed to conform to those formats or the OAuth protocol.

Recommendation: start with the established short-lived scoped-credential and
authenticated-reissue pattern, retaining existing permit/proof semantics where
practical. This is not adoption of a new wire format or a single global identity
service. Resource authorities, issuer reachability and renewal flows remain
Glade-specific choices. The standards do not implement the physical marker
recovery or development reset path.

The existing general authorization model explicitly rejects JWT as internal
Glade authorization and rejects an online per-request policy oracle for local
reads. Its signed, narrowing capability-chain and resource-local replicated
policy design governs this project. OAuth/introspection are comparative lifecycle
references, not authority to replace that design. Any proposed change to those
contracts needs explicit selection; TTL/renewal should first be evaluated within
the existing capability semantics and canonical encoding.

### Open decision: protocol quorum versus cryptographic quorum

Raft orders operations under its crash/partition failure assumptions; it does
not split an issuer key or make a verifier's signature check prove quorum
approval. The release design MUST say whether trusted software gating signing
on committed issuance is sufficient, or whether receivers require cryptographic
approval from multiple authorized issuer nodes.

Evaluate three constructions: a single signature released only after Raft
commit; independent node signatures over the exact same committed permission
with a receiver-enforced quorum; or threshold signing using distributed key
shares. [Raft's paper](https://raft.github.io/raft.pdf) defines its non-Byzantine
failure model; [FROST](https://www.rfc-editor.org/rfc/rfc9591.html) is an existing
threshold-signature protocol. Threshold signing combines signature shares; it
need not reconstruct the complete private key at an issuer.

Quorum signers MUST validate the committed issuance and authenticated issuer
membership/configuration, not merely their independent cached grants. Multiple
signatures prove approval under the selected trust model; they do not by
themselves solve malicious-node agreement, revocation ordering or stale signing
rules. Losing or compromising a full issuer key is a different threat from
ordinary process failure. No construction is selected here. Additional signature
envelopes or key ceremonies would change current IC-3's single-signature
direct-root profile and need explicit contract/representation qualification.


## Delivery stages

### Owner-selected sequencing: interfaces before broader Glade work

On 2026-10-05 the owner selected a bounded pause in broader Glade mainline
development: implement the authorization and key-provider interfaces first,
with concrete adapters preserving what the current development implementation
does today. Resume mainline development after that extraction qualifies; the
larger authorization and key-management projects then evolve behind those seams.
This records the next implementation tranche, not an implemented interface or
a claim that other running work has been stopped.

The tranche MUST cover the actual Glade consumer, not merely introduce unused
traits. Define ownership of pending requests, session custody, request-bound
evidence, signing effects and restart coordination before extracting code.
Current permission/historical validity, durable-start ordering, original receipts
and protected-observation behavior MUST be preserved. Existing open findings and
the separate recovery/reset issue are not closed by this sequencing decision.

Review the changed interface/custody contract once under the existing library
policy, then use TDD and focused conformance/consumer tests. Reuse unchanged
evidence; changes to that reviewed contract still require explicit review.

Exit when Glade's affected paths use replaceable authorization and key providers,
the independent contracts/providers compile and pass meaningful conformance,
and existing relevant authorization, persistence, restart and exchange checks
pass through the adapters. No broader test selector or dependency allowance may
be relaxed to achieve the exit. Renewal services, distributed revocation,
production keystores, quorum signing and robust recovery are later project work,
not prerequisites for this behavior-preserving tranche. See GDL-062.

### Implementation stages

1. Map the current consumers, concrete field accesses, custody and crash barriers.
   Define the narrow authorization contract and a Glade adapter without weakening
   existing accepted evidence or storage semantics.
2. Review the changed boundary and write compiling consumer/conformance RED
   witnesses before implementation. Pure policy tests use injected time/delivery;
   affected-consumer and architecture checks follow actual impact.
3. Extract the smallest useful provider/evaluator into an independent build/test
   boundary. Keep an explicit development implementation so Glade integration can
   proceed without implementing every production-management feature first.
4. Implement selected grant/revoke/expiry/renewal workflows and their authority
   failure model. Raft/quorum signatures remain candidates until selected.
5. Qualify lifecycle, restart, issuer failure and actual Glade admission integration
   before release. Reuse unchanged evidence rather than repeating complete reviews.

The separate [Replica Recovery Project](GladeReplicaRecoveryProject.md) owns
non-destructive recovery of Glade's unresolved observations and the disposable
reset/reseed workaround. Provider recovery and storage recovery must agree at
that boundary; this project does not automatically fix the disk marker.

## Requirements and open selection

| ID | Required behavior / witness |
| --- | --- |
| AUTH-P-001 | A Glade consumer accepts only the exact authorized subject/resource/action/context; Deny and Unavailable cannot become successful admission. |
| AUTH-P-002 | Contract/evaluator/provider can build and run meaningful fast conformance without Glade node/CRDT/transport implementation dependencies. |
| AUTH-P-003 | Current and historical decisions, original receipts, session custody and durable-start ordering survive the selected extraction/restart tests. |
| GRR-008 (moved) | Missed revocation during healthy partition/downtime has explicit outcomes before/after expiry and reconnect; restart does not renew authority. |
| GRR-009 (moved) | Issuance/renewal and clock rules cover rollback, issuer outage and duplicate/lost replies under the selected coarse-time profile. |
| GRR-010 (moved) | After acknowledged authoritative revocation, subsequent issuance cannot use stale grant state; old response redelivery does not extend expiry. |

Issuer topology, grant acknowledgement strength, durations, skew handling,
provider custody contract, key compromise model and cryptographic quorum remain
open. Existing general capability-chain semantics and local enforcement are
inputs; this project is not an unreviewed replacement with generic OAuth/JWT.
GDL-060 records the independent ownership direction, not a completed code move.
