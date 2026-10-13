# Glade v2, stage 1: the function catalogue

Date: 2026-10-05. Status: **complete for owner review**. No module boundaries are drawn yet.

## How it was built

**Seven read-only surveys** (`survey/`): five bottom-up from code and two top-down
from documents. They produced 792 raw function rows.

| Survey | Area | Rows |
| --- | --- | --- |
| LN | legacy node | 101 |
| IN | independent stack | 94 |
| CL | wire and clients, with glial only as a client | 80 |
| CN | consumer interfaces | 47 |
| DD | declaration and discovery | 98 |
| TD | core designs | 230 |
| TP | program, decisions, Raft and project briefs | 142 |

**Four merges** (`functions/`), one per category group, deduplicated across all
surveys:
- code took precedence over documents when setting status;
- parallel v1 variants are named;
- every survey row is cited.

**Coverage was checked by script.** All 792 rows land in the catalogue. 21 rows sit
on group boundaries and contribute to a function in each of two groups; they are
listed below. Merged files:

| File | Category group |
| --- | --- |
| `functions/F1-trust-authz-keys.md` | identity and trust, authorization, key custody |
| `functions/F2-storage-recovery-consensus.md` | storage and durability, recovery, consensus and exclusive resources |
| `functions/F3-sync-transport-discovery-resources.md` | replication and sync, transport, discovery and membership, resource model |
| `functions/F4-clients-serving-ops-tooling.md` | client API, serving and suppliers, lifecycle and ops, observability, admin and control plane, dev tooling |

## Counts: 435 functions

| Category | ID | Total | Implemented | Partial | Designed only | Future | Deprecated |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Identity and trust | IDT | 25 | 13 | 4 | 7 | 1 | 0 |
| Authorization | AUZ | 49 | 14 | 15 | 14 | 6 | 0 |
| Key custody | KEY | 16 | 2 | 3 | 5 | 6 | 0 |
| Storage and durability | STO | 27 | 14 | 8 | 4 | 1 | 0 |
| Recovery | REC | 30 | 12 | 8 | 7 | 3 | 0 |
| Consensus and exclusive resources | CON | 27 | 11 | 0 | 14 | 2 | 0 |
| Replication and sync | SYN | 38 | 27 | 6 | 3 | 2 | 0 |
| Transport | TRN | 23 | 10 | 9 | 2 | 2 | 0 |
| Discovery and membership | DSC | 27 | 12 | 6 | 7 | 2 | 0 |
| Resource model | RES | 45 | 14 | 10 | 18 | 2 | 1 |
| Client API | CLI | 25 | 9 | 6 | 8 | 2 | 0 |
| Serving and suppliers | SRV | 29 | 10 | 5 | 10 | 4 | 0 |
| Lifecycle and ops | OPS | 30 | 14 | 11 | 4 | 1 | 0 |
| Observability | OBS | 12 | 5 | 3 | 4 | 0 | 0 |
| Admin and control plane | ADM | 14 | 1 | 1 | 11 | 1 | 0 |
| Dev tooling | DEV | 18 | 15 | 1 | 2 | 0 | 0 |
| **Total** | | **435** | **183** | **96** | **120** | **35** | **1** |

**Where v1 is weakest:**
- **Implementation:** authorization, keys, consensus and admin are mostly
  partial, designed-only or future. Consensus exists in code only through the
  legacy holder and claims.
- **Correctness:** sync and dev tooling are the most fully implemented, but
  sync's implementations duplicate one another.

## Cross-cutting findings

These are the facts the modularization has to answer. Each group file holds the
detailed findings with references.

### 1. The same capability is built several times over

| Capability | v1 variants |
| --- | --- |
| Authorization | 3 incompatible models: legacy string-verb grants, IC-3 signed-policy evidence, glade-discover owner-rooted grants. There is no shared decision seam, and the record kinds cannot represent each other (F1). |
| Anti-entropy | 3 protocols: legacy home pull, discover `SyncStart/SyncOps/SyncEnd`, IC-3 inventory and bundles. Plus an unused core design and a draft contract (F3). |
| Who serves, and claims | 2 record families named `ServeClaim`, `CapabilityGrant` and `CapabilityRevocation`, with different encodings. Three different winner rules. Takeover exists only in glade-discover (F2, F3). |
| Exchange | 3 models: the built node-forwarded request/response; GladeExchangeSemantics' records-based planes, which reject request/response; the draft `Invoker`. None carries the caller's identity (F4). |
| Declarations | 2 unconnected models: the clients' `BindingDecl` and the node's string-typed registration. At least five conflicting `Shape` vocabularies (F3). |
| Persistence | 5 unreconciled persistence contracts, each rewriting its whole state on every change, and 4 different meanings of a receipt or acknowledgement (F2). |
| Signing | 4 signer interfaces. The legacy one is bound but bypassed, and discover's has no implementation (F1). |
| Composition | 2 node composition roots. Only the sdax one stops in order; the desk's does not (F4). |
| Clients | 2 hand-written clients that have drifted apart in their disconnect, reconnect and validation behaviour (F4, CL). |

### 2. Identity and authorization are not enforced end to end

- **Client identity is self-asserted.** Origin and principal are taken on the
  client's word, `Hello.capability` is never filled, and an unauthenticated Hello
  can append signed principal records that propagate to every peer (F1).
- **Callers are invisible to providers.** Providers never learn who calls them.
  Attribution is a payload field the caller fills in (F4, CN).
- **Authority is fixed at startup.** Grants change only at startup, and IC-3's
  time and policy source is fixed. Revocation therefore needs a restart (F1, IN).
- **The wire cannot carry proof.** It has no slots for possession proofs, caller
  context or attach epochs, so the security work implies a wire change (CL).

### 3. Durability and growth

- **Writes are acknowledged before they are durable.** The legacy store answers
  `Ok` before fsync, and a forwarded `Ok` covers two nodes (F2).
- **Every change rewrites the whole state.** This applies to legacy, discover and
  IC-3 alike. Nothing is pruned in IC-3, image slots are fixed in size, and so a
  replica has a finite lifetime (F2, IN).
- **IC-3 recovery can only refuse.** An unresolved crash marker, or an
  interrupted receive, is permanent. There is no repair path (F2).

### 4. Lifecycle and async discipline

- **Tasks are detached, and the desk can't stop the node.** The desk's
  composition root spawns detached tasks and has no shutdown. Supplier exits are
  never respawned, and node readiness is detected by parsing stdout in three
  places (F4, CN, LN).
- **Blocking I/O runs under async.** fsync and file I/O sit under tokio mutexes,
  with one store mutex for all shares and a `std::sync::Mutex` held across IC-3
  kernel steps. Exchange handlers block for 30–600 s (LN, IN, CN).
- **Queues are unbounded and locking is implicit.** Queues have no backpressure,
  locks are ordered only by comments (about 13 locks in one struct on the server,
  15 in client-rs), and the wall clock and randomness are read directly (LN, CL,
  IN).

### 5. Built but not integrated

- **glade-discover is wired into nothing.** Its wire format cannot carry Glade's
  operations (DD, F3).
- **Raft exists only in proofs.** The buy/build matrix still says "no Raft cell"
  (TP, F2).
- **Contract drafts are unimplemented.** The glade/contracts and discover host
  traits have no production implementations (TP, DD).
- **Membership is static.** It is configured in three places, and GDL-053
  requires initially disconnected nodes to find each other (F3).

### 6. The documents disagree with each other and with the code

- **Designs conflict.** The exchange semantics and the supplier model disagree,
  and so do the control-plane documents and the supplier model. GDL-038 relies on
  a `glade-sys.glade` that does not exist (TD, F4).
- **Documents lag the code.** Transport-key binding, grant checks and checkpoint
  compaction are built, but the documents list them as gaps (F1, TD).

## Open decisions that block module cuts

Recorded in the surveys and the DecisionLog:
1. **Authorization custody.** (A) Records keeps the provider's durable custody,
   or (B) the provider owns its own persistence. See
   `../GladeEvidenceProviderClassification.md`.
2. **Key custody** (Q11), and whether the new projects get their own repositories.
3. **Record visibility.** Which nodes may receive which records, and what
   ungranted nodes can learn.
4. **The exchange model.** Request/response, records-based planes, or both.
5. **Raft.** The library choice, the production profile, and which resources are
   Raft-ordered.
6. **Discovery.** Adopt glade-discover or replace it.
7. **Settling uncertainty.** The IC-4 interrupted-receive loss rule,
   obligation growth and GC, and the recovery model (GRR-001).

## Boundary rows: where module ownership must be decided

Twenty-one survey rows contribute to a function in each of two groups:

| Row | First group's function | Second group's function |
| --- | --- | --- |
| CL-025 | F-SYN-017 | F-CLI-003 |
| DD-051 | F-IDT-014 | F-RES-024 |
| DD-053 | F-AUZ-034 | F-RES-027 |
| DD-054 | F-STO-011 | F-RES-016 |
| DD-080 | F-STO-007 | F-OPS-017 |
| IN-066 | F-REC-009 | F-OBS-007 |
| IN-070 | F-SYN-028 | F-SRV-012 |
| IN-077 | F-STO-010 | F-OPS-015 |
| LN-076 | F-RES-006 | F-SRV-008 |
| TD-001 | F-IDT-024 | F-RES-009 |
| TD-098 | F-AUZ-034 | F-RES-027 |
| TD-115 | F-CON-004 | F-DSC-003 |
| TD-117 | F-CON-001 | F-DSC-014 |
| TD-119 | F-AUZ-036 | F-DSC-007 |
| TD-121 | F-CON-005 | F-DSC-009 |
| TD-129 | F-IDT-004 | F-DSC-020 |
| TD-167 | F-SYN-004 | F-SRV-010 |
| TP-073 | F-AUZ-044 | F-SYN-038 |
| TP-077 | F-STO-017 | F-SYN-032 |
| TP-078 | F-REC-009 | F-SYN-030 |
| TP-134 | F-TRN-021 | F-CLI-006 |

Each pair is either the same capability seen from two sides, or a real split
between modules. Stage 2 decides which.

## Next: stage 2, modularization

The next stage draws modules by these criteria:
- one owner for each piece of durable state;
- acyclic dependencies;
- independent build and test;
- one lifecycle owner;
- a predicted 5–10 kLOC of production code at most.

Every one of the 435 functions maps to exactly one owning module. The decisions
above are either taken first or modelled as explicit alternatives. Stage 2 starts
only after owner review of this catalogue.
