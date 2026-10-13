# Glade replica recovery project

Date: 2026-10-05.
Status: **bounded development replacement direction selected; implementation/qualification pending; robust recovery design queued**.

## Owner direction and delivery priority

The owner wants the unreleased development system working end to end before
solving the interrupted-authority recovery problem methodically. Robust recovery
is deferred to this separate project and is a release-blocking qualification
issue. This document creates the project brief and issue record, not a completed
design, implementation, independent review or new Codex chat.

Development MAY use a deliberately disposable replica replacement path, accepting
loss of edits that no surviving peer retained. That path is separate from this
project's non-destructive recovery goal. Its bounded direction is selected in
GDL-063, but it is not yet implemented
or qualified by this document. No storage deletion, live activation, commit or
push is performed by this documentation task.

## Issue GRR-001: interrupted authority observation blocks replica reopen

The physical host stores a protected observation marker while learning and
persisting trusted policy/time or associated evidence custody. A crash can leave
the marker unresolved without a complete authenticated next image. Current
reopen refuses the affected replica instance; it does not merely defer the
individual operation. Data need not be deleted for the instance to be unavailable.
An intact, fully validated pending Observation image already has a recovery path;
the unresolved-marker case is the gap.

Skipping redundant markers for an exactly unchanged, already durable cut reduces
exposure. It does not resolve the remaining interrupted-observation windows.
Verify/Seal calls also need separate analysis of repeatable computation versus
current-authority consultation and retained provider/session state.

This is an availability/recovery defect around a security boundary. The existing
refusal prevents silently restoring potentially obsolete permissions. Deferring
the defect MUST NOT be represented as repairing that boundary or closing a
reviewer's counterexample.

Sources:

- [General authorization model](glade/GladeAuthzModel.md) — signed narrowing
  capability chains; grant/revocation records in the resource share's policy
  binding; revocation-wins fold and local enforcement at every serving hop.
  This is a governing design source, not a claim that IC-3 implements the full
  dynamic policy path: IC-3 uses its narrower injected direct-root signed policy.
- [Persistence contract](GladeIndependentCrdtProductionIntegrationPersistence.md)
  — protected observations, exact next-image recovery and unresolved-marker refusal.
- [Authentication](GladeIndependentCrdtProductionIntegrationAuthentication.md)
  — current versus historical authority and original admission sealing.
- [Active integration plan](GladeIndependentCrdtProductionIntegrationPlan.md)
  and [review ledger](GladeIndependentCrdtProductionIntegration-ReviewCycle.md).
- Implementation: `glade/node/src/independent/records/authentication.rs`,
  `records/observations.rs`, `auth/provider.rs` and `disk/paired.rs`.

## Separate development workaround

The selected small development direction is: first use normal qualified recovery
where available; otherwise identify the exact unrecoverable
observation condition, stop and join the affected replica's work, discard or
quarantine its paired disposable storage, provision a genuinely fresh replica,
then synchronize retained history from authorized surviving peers of the same
resource.

Do not ignore/clear an unresolved authority marker and reopen the old instance.
Replacement SHOULD reuse existing authorized fresh provisioning and peer
synchronization, retaining the same resource and applicable authenticated peer
relationships. It MUST establish fresh local bookkeeping rather than reset old
operation identifiers in the old scope. Dynamic enrollment and a new wire
protocol are not part of this workaround. Exact rejoin mechanics still need the
focused witness below; if they require substantial protocol redesign, report
that limit rather than expanding this development tranche.

R5's unresolved received-item accounting is a separate issue and does not itself
require a replica reset. The replacement can discard those local obligations,
but MUST NOT record them as completed/rejected or claim repair of the old replica.
Authenticated peer history retains original operation identities and receipts.

The eventual implementation MUST distinguish an unresolved observation from a
lock owned by a live process, permission errors, unrelated corruption and ordinary
transient unavailability. A generic `Unavailable` or lock failure is not a safe
automatic destruction trigger. It MUST restrict replacement to explicitly
disposable development roots and coordinate data/trusted-floor lifecycle without
reusing old origin/incarnation operation counters or creating an unrelated
resource. The exact supported identity/rejoin procedure remains an implementation
decision to verify against existing provisioning contracts.

Peer reseeding restores only history peers actually retained. Missing local-only
acknowledged edits remain lost; a reset MUST NOT claim complete recovery of the
old instance. With no suitable peer, the outcome is a fresh empty replica or a
visible inability to reseed, according to an explicit development policy.

A focused actual-process test MUST demonstrate the selected fault, precise
detection, replacement, restart and peer synchronization. Negative controls MUST
prove that a live owner and an unrelated open failure cannot trigger deletion.
No broad recovery architecture is required merely to build this disposable path.

## Permanent project goal

Recover from interrupted trusted-authority work without routinely destroying an
entire replica, restoring obsolete permissions, rewriting committed history or
inventing success/completeness. Keep verified stored data recoverable internally
while unresolved authority-dependent actions remain restricted. Public reads and
peer serving still need their own applicable authorization; internal recovery is
not a new public read grant.

## Authorization work is a separate project

Expiry, renewable permissions, missed revocation, authoritative issuance and
quorum-signing choices now belong to the
[Resource Authorization Project](GladeAuthorizationProject.md), per the owner's
separation direction. Earlier GRR-008..010 discussion/requirements moved there;
they are not automatically part of this storage recovery implementation.
This recovery project retains the integration obligations around provider custody,
original receipts and safely reopening interrupted observations.

## Alternatives to evaluate

| Candidate | Benefit | Question to resolve |
| --- | --- | --- |
| Exact intent/result authority journal | Gives each unfinished consultation an identity and replayable custody | Can the provider recover its original result, and how are lost replies and partial persistence resolved? |
| Authenticated recovery barrier | Can supersede uncertain earlier consultations | What attested freshness and fencing proof covers an answer learned but never durably recorded? A fresh call alone is insufficient. |
| Restricted recovery mode | Loads verified history without resuming all authority-dependent work | Which operations remain unavailable, and what evidence permits each to resume? |
| Smaller authority/recovery scopes | Reduces the impact of one unresolved consultation | Can scopes separate shared authority without violating coupling, ownership or original receipt semantics? |
| Pure replayable verification over retained inputs | Avoids treating every signature calculation as a new authority observation | Which provider calls are actually pure, and which consume sessions, advance floors or consult current policy/time? |

These are possibilities, not adopted contracts. The journal and restricted mode
are a starting hypothesis; neither is mandated before comparison. Irrecoverable
or externally unavailable cases MAY remain explicitly blocked. No guarantee of
unconditional recovery or disconnected current-authority freshness is implied.

## Work stages and acceptance

1. **Capture the exact failures.** Preserve accepted contracts and identify marker,
   pending-image, provider, floor and native-attempt boundaries. Reproduce genuine
   process deaths around each relevant boundary with existing public consumers.
2. **Compare and select.** State authority/provider assumptions, recovery states,
   fault scope, migration and receipt semantics. Use focused independent review
   of the changed contracts; reuse unchanged accepted evidence. Do not restart
   the complete Glade architecture evaluation.
3. **Implement through TDD.** Write compiling behavioral RED witnesses, then the
   smallest selected implementation. New provider/interface or wire changes MUST
   follow library-boundary policy and applicable independent representation gates.
4. **Qualify before release/activation.** Execute actual process restart and
   repeated-crash recovery, lost replies, partial/torn next images, policy
   revocation/expiry/advancement, stale providers, unavailable sources and capacity
   refusal. Verify original callbacks, receipts and identities, honest pending
   results and independently owned replica progress. Record exact evidence and
   residual limits.

| Requirement | Required acceptance witness |
| --- | --- |
| GRR-001 | Interrupted observation either recovers through the selected authenticated path or reports a defined restricted outcome, without silently trusting an older cut. |
| GRR-002 | Complete prior committed history and original receipts retain their meaning; unresolved attempts never become fabricated Commit/NonCommit. |
| GRR-003 | Repeated crash during recovery is idempotent; authority floors, request identities and issuance counters do not roll back or duplicate. |
| GRR-004 | Revoked/expired or stale authority cannot be restored by reopening, fresh consultation alone, peer absence or timeout. |
| GRR-005 | Unavailable authority, partial recovery and missing evidence remain visible; completeness and public access are not invented. |
| GRR-006 | Failure scope and lifecycle are explicit; independent replica Y progresses while X recovers or remains restricted. |
| GRR-007 | Existing-store compatibility, migration, trusted-floor ownership and final release qualification are documented and tested where changed. |

Implementation and acceptance are pending. Process-death evidence MUST NOT be
described as power-loss, machine-loss or arbitrary simultaneous-rollback proof.

## Adjacent work and open decisions

The current IC-4 questions about interrupted receive loss, capacity/refusal
obligations, compaction and GC are related but distinct. A solution here MUST NOT
be claimed to resolve them automatically. Raft integration and general CRDT
payload profiles are outside this project's initial scope.

GDL-059 in [DecisionLog](DecisionLog.md) records the owner priority and open
selection. Exact recovery-provider guarantees, recovery-state permissions, fault scopes
and migration remain unresolved. Permission management is owned by the separate
authorization project. The current review owner still
records applicable finding dispositions; this brief does not change historical
review caps or declare IC-3 accepted.
