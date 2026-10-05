# Evidence provider call classification

Date: 2026-10-05. Status: **analysis of the current source at Glade `d64121b`**.

This document is an input to three pieces of work:
- the GDL-062 authorization and key-provider extraction;
- [Replica Recovery](GladeReplicaRecoveryProject.md) GRR-001;
- IC-3 remediation root R6 (`history/GladeIndependentCrdtProductionIntegrationAggregate-RemPlan-1.md`).

It changes no contract. It classifies each interaction between Records and the
concrete evidence provider `GenuineEvidence<P>` (`glade/node/src/independent/auth/`).
The question for each is whether it needs the durable observation barrier, the
`observing` marker that a crash can leave unresolved.

## Why it matters

B's barrier sets the `observing` marker durably before a provider interaction. It
persists what was learned, then clears the marker. A reopen that finds the marker
still set refuses with `Unavailable`, permanently (`disk/paired.rs` `open_checked`).
That refusal is correct when the interaction consulted current authority or changed
provider custody, because a crash could otherwise hide an observation that was acted
on but never recorded. When the interaction is a pure function of retained inputs,
the barrier protects nothing, and every crash inside it bricks the replica for no
benefit.

The classification uses three properties:
- **Consults authority:** calls `GenuineEvidence::current()` (`auth/operations.rs:90`).
  That reads the injected `PolicyClock` source and advances `observed_policy` and
  `observed_time_floor`, which are monotonic provider state.
- **Custody:** reads or changes session custody in `authorized` (writer
  authorization after authenticate) or `sealable` (verified, awaiting seal).
- **Pure:** depends only on the query's own signed bytes, the static
  configuration and the certificate registry, and mutates nothing. A pure call is
  safe to repeat after a crash with the same result.

The certificate registry is filled once, in the constructor (`auth/operations.rs:37`),
and is never changed afterwards. `policy()` (`operations.rs:78`) is a `&self`
signature and shape check. Neither makes a call impure.

## Classification

| Interaction | Call site | Consults authority | Custody | Signs | Pure | Barrier needed |
| --- | --- | --- | --- | --- | --- | --- |
| Observe current cut (`persist_observed`, `node_holder`, HELLO/ready/header/guard) | `records/authentication.rs`, `records/node_exchange.rs` | yes | — | — | no | only when the cut differs from the durable floor's (D1(b), done in `4c4c68d`) |
| `begin_ingress`: its own `authentication::begin` + `current()` before `persist_observed` | `records.rs:296-298` | yes (same observation) | — | — | no | the same unchanged-cut skip as `persist_observed`; the explicit pre-write is redundant |
| **Verify, `Mode::Historical`**: every peer-received candidate (`crdt-admission-core` `admission.rs:151-158`) | `records/runtime.rs:121` → `provider.rs:65` → `operations.rs:229` | **no** | **no**: `authorized.remove` runs only in Local mode | no | **yes** | **no** |
| Verify, `Mode::Local`: local append | `runtime.rs:121` | yes (`operations.rs:408`) | moves `authorized` → `sealable` (`provider.rs:69-74`) | no | no | yes |
| Seal: local admission only (`Mode::AdmissionSeal` over Local) | `runtime.rs:130` → `provider.rs:87` | yes (through `checked(.., for_seal=true)`) | reads `sealable` | node key signs `OriginalAdmissionBody` (deterministic) | no | yes |
| `issue_challenge` | `records.rs:118` | yes (`operations.rs:117`) | issues a session challenge | node key signs the challenge | no | yes |
| `authenticate` | `records.rs:133` | yes (`operations.rs:204`) | consumes the challenge, then sets `authorized` | no | no | yes |
| Storage prestart precondition (`observe`) | `records/storage.rs:188` | yes (`provider.rs:159`) | — | — | no | yes |
| Retained admission recovery at open | `records/evidence_recovery.rs:15` | yes for Local entries; Historical entries re-verify purely | rebuilds `authorized` / `sealable` | through seal | mixed | yes for Local; Historical could skip, but this runs only at open |

## Consequences

**1. The exchange path can be made barrier-free when the cut is unchanged.**
- Exchange rounds only receive peer history. In the core, that is Historical
  verification, which is pure.
- Two changes would leave an unchanged-cut round with no `observing` write at all,
  so B's P1-3 window would be unreachable during exchange:
  - skip `begin` and `retain_observed` around Historical Verify (`runtime.rs:121`);
  - skip `begin_ingress`'s redundant pre-write.
- Both are hunks in accepted B code. Their justification is checkable by test: a
  Historical verify makes no `PolicyClock::current` call and changes no provider
  field.

**2. GRR-001's real scope is the local-append path.**
- These calls genuinely consult authority or move custody: challenge, authenticate,
  Local verify, Seal, the storage prestart observation, and Local recovery.
- They run once per local append or attempt, not on every exchange tick.
- B's accepted crash table already accepts them.
- They are what the recovery project, and GDL-063's development replacement, have
  to address.

**3. `GenuineEvidence` is two components, and that is the extraction seam.**
- **Pure historical verifier:** query evidence, trust configuration and the
  certificate registry go in; `Facts` come out.
  - It has no custody, persistence or clock.
  - It can move first into an independent authorization contract and implementation
    crate, with fast conformance tests, with Glade consuming it through an adapter.
- **Stateful authority/session service:** current cut and observed floors,
  challenge/`authorized`/`sealable` custody, and admission sealing (which needs the
  key provider).
  - Its custody is serialized into Records images, so it is coupled to floors and
    markers.
  - The extraction must first decide where that custody lives: in Records images
    behind a narrower interface, or behind the provider with its own persistence
    and recovery contract.
  - That decision is shared with GRR-001.

**4. The first key-provider consumer is the node signing seed** in `Provision` (`node.rs`). It signs:
- challenges (`issue_challenge`);
- original admission records (`seal`);
- exchange HELLO and inventory headers.

Writer keys are client-side. The Iroh endpoint seed stays with transport.

## Limits

- This is a source reading, not a qualified result.
- The Historical-verify purity claim must be proven by the test named above before
  any barrier is removed.
- No production change, extraction or recovery behaviour is claimed here.
