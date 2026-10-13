# DD survey: declaration and discovery

Survey prefix **DD**. Date 2026-10-05. Read-only: no code changed, no builds or
tests run. Format: `README.md` in this directory.

**Scope.** `glade-decl` (contract), `glade-decl-rs`, `glade-decl-ts`,
`glade-decl-py` (renderings), `glade/decl` (superseded skeleton), the node's
declaration consumers (`glade/node/src/appdecl.rs`, `appdecl/tail.rs`, and only
the call sites that read what they register), and `glade-discover` (crates,
protocol, tools, scenarios). The one Rust consumer of `glade-decl-rs`,
`glade/contracts/binding-api`, is listed as a cross-reference. Designs were read
only far enough to classify status: `dev-docs/glade/GladeDeclSurface.md`,
`GladeDeclarationModel.md`, `GladeDeclarationDSL.md`, `GladeDeclarationPackage.md`,
`GladeDeclReconciliation.md` (outline and rulings index), `GladeDiscoveryDesign.md`
(v3.1, body hash identical to the vendored copy), `GladeDiscoveryModel.md`.
`taut` and `taut-shape` appear only as an external dependency: the schema DSL,
`tautc` code generator and the Python reference codec.

**Pinned heads (all clean):** glade-decl `3d10917` (contract last changed at
`7d18cd3`, which every rendering's `CONTRACT_VERSION` pins), glade-decl-rs
`b85044e`, glade-decl-ts `a393ecb`, glade-decl-py `ee2f960`, glade `264884a`,
glade-discover `1054cfb`.

**Path abbreviations in `Where`.**
- `node/` = `glade/node/src/`
- `gd/core/`, `gd/adapter/`, `gd/protocol/`, `gd/sim/` = `glade-discover/crates/glade-discover-{core,node-adapter,protocol,sim}/src/`
- `gd/<x>-api` = `glade-discover/crates/glade-discover-<x>-api/src/lib.rs`

**Generated code.** Marked **(GEN)** in Where. It is the `tautc` output committed
in the rendering repos (`api.*`, `cbor.*`, `ext.*`, `vectors.rs`, the vendored TS
runtime) and the exported IR and corpus JSON. `glade-discover` has no generated
code: its codec is hand-written.

---

## 1. identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-001 | Bind nodes to principals per plane | The discovery kernel accepts a claim only from a principal configured as bound to the claim's node on the Workspace or Derived plane. | startup (config) | partial | `gd/core/model.rs:22-48`; `gd/core/authority.rs:24-44` | none (immutable `KernelConfig`) | sync, pure | Static configuration only: no record kind, update or rotation path. Node identity itself is covered by the IN and LN surveys. |
| DD-002 | Configure share owner roots | Each share's owner principal is a static config entry. It roots serve, takeover and revocation authority. | startup (config) | partial | `gd/core/model.rs:39`; `gd/core/authority.rs:20-23` | none | sync, pure | Ownership is a config lookup, not the E-users-1 ownership chain that the design names (`GladeDiscoveryDesign.md` §4 R2-07). Cross-ref TD. |
| DD-003 | Consume host-supplied signature verdicts | The kernel never verifies signatures. The host supplies one `Valid{signer}` or `BadSignature` per op, and a batch of the wrong length rejects the event before folding. | peer (Deliver), internal (OpAccepted) | implemented | `gd/core/model.rs:195-201,360-375`; `gd/core/ingest.rs:54` | none | sync, pure | No production verifier exists: the tests use fixtures, and the slice-profile host is explicitly non-cryptographic (`glade-discover/crates/glade-discover-node-adapter/tests/slice_profile.rs:6-9`). |
| DD-004 | Verify signature and origin binding (contract) | Async `Verifier::verify` checks a signed op's signature against its envelope origin. It distinguishes unavailable from invalid. | internal | partial | `gd/signature-api:27-33` | none | async (lazy `Send` futures) | Contract and conformance probes only, no implementer (GDL-044). |

## 2. authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-005 | Authorize directory record publication by kind | Rules by kind: grants come only from the share's owner root; serve claims from a Workspace-plane-bound signer; instance claims on `svc` from a Derived-plane signer; revocations from the owner of the revoked grant's share. | peer, internal | implemented | `gd/core/authority.rs:10-101`; `gd/core/ingest.rs:54-178` | retained set (read) | sync, pure | `PublishUnauthorized` is permanent (Design §3). The `"svc"` literal is repeated across crates (review CQ-05, `glade-discover/dev-docs/GladeDiscoverCode-ReviewF5.md:148`). |
| DD-006 | Verify owner-rooted serve grant at projection | A workspace claim routes only if its `grant_ref` is a live owner-issued `serve` grant, with signer == origin == grant principal, bound to the node. | internal (each projection) | implemented | `gd/core/projection.rs:21-126`; `gd/core/claims.rs:314-366` | retained set (read) | sync, pure | The node's own `ServeClaim` has no `grant_ref`, and node home-share kinds are not discovery records (SP-R4, `slice_profile.rs:477-510`). Cross-ref LN. |
| DD-007 | Verify derived-service execution authority | An instance claim needs a D5 execution grant scoped to exactly `(def_ref, compute_key)` and a Derived principal bound to the serving node. | internal | implemented | `gd/core/claims.rs:450-488`; `gd/core/projection.rs` | retained set | sync, pure | — |
| DD-008 | Apply grant revocations | An authorized revocation removes the grant's effect at projection, whatever order the grant and revocation arrive in. | peer | implemented | `gd/core/authority.rs:60-101`; `gd/core/projection.rs:66-96` | retained set | sync, pure | Revocation is re-checked by rescanning all records for each claim: O(claims × records) per projection (CQ-02). |
| DD-009 | Hold claims pending proof | A claim whose grant has not yet arrived is retained in a pending-proof index and becomes live when the grant folds. | peer | implemented | `gd/core/ingest.rs:240-277,372-386`; `gd/core/model.rs:81` | `unresolved` map (persisted) | sync, pure | — |
| DD-010 | Authorize a route consumer before exposure | The trusted ingress evaluates consumer policy over the source closure before resolving. Replays reauthorize under the original closure, and `Denied` is cached without a closure. | client (route request) | partial | `gd/adapter/ingress.rs:38-55,162-228` | none | sync, `&mut self` | `ConsumerPolicy` has test fixtures only, no production policy. Cross-ref the authorization surveys (INV-7). |
| DD-011 | Evaluate trust policy (contract) | Async `TrustPolicy::evaluate(subject, action, resource)` returns Permit (with basis and validity), Deny or an error, and fails closed. | internal | partial | `gd/trust-api:1-71` | none | async, lazy | Contract only (GDL-045). |
| DD-012 | Compile app-file seeds to grants | Each `seed` line registers a `CapabilityGrant(principal, share, verbs)` under the registrant's chain. Odd spellings are warned. | operator (startup) | implemented | `node/appdecl.rs:467-498,782-844` | `dir.grants` (append) | sync | A bootstrap shortcut: the fold stays the authority. A seed on a share that no workspace line declares is only warned (`appdecl.rs:737-755`). |
| DD-013 | Withdraw grants from an app file | Each `revoke` line registers a `CapabilityRevocation(principal, share)`. Seeds it cancels are warned, across all files of the start. | operator (startup) | implemented | `node/appdecl.rs:499-517,689-735` | `dir.revocations` (append) | sync | The revocation covers the whole pair and is permanent. |
| DD-014 | Enforce declared-only runtime behaviour | Providers and clients may use only declared, hash-referenced definitions; undeclared claims are rejected. | peer, client | designed-only | `dev-docs/glade/GladeDeclarationPackage.md` §Runtime Enforcement | — | — | Closest code: the node routes directed exchanges only for declared glade ids and otherwise echoes (`node/exchange.rs:1-16,207-215`). There is no definition-hash check. Cross-ref TD. |

## 3. key-custody

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-015 | Sign own directory records through the host | The adapter allocates the record id, has the host sign the unsigned canonical bytes, re-verifies, and persists the exact bytes before acceptance. | internal (Append effect) | partial | `gd/adapter/append.rs:32-48,59-166` | host accepted-op store | sync, `&mut self` | `AppendHost` has no production implementation. Keys never enter kernel state (Design §1 R2-03). |
| DD-016 | Sign canonical bytes (contract) | Async `Signer::{principal, sign}` signs unsigned canonical bytes under a stable principal. | internal | partial | `gd/signature-api:6-26` | none | async, lazy | Contract only. It overlaps `glade/contracts/signer-api` (`lib.rs:7-11` mirrors SG-001..003 without depending on it) and `AppendHost::sign`. |

## 4. storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-017 | Bound retained directory bytes | An op that would exceed `MAX_RETAINED_BYTES` is rejected as `StorageExhausted`. While exhausted the node serves but does not publish or renew. | peer, internal | implemented | `gd/core/ingest.rs:288-297`; `gd/core/model.rs:47`; `gd/protocol/codec.rs:10-14` | `retained_bytes` (persisted) | sync, pure | Record, message and key sizes are capped at 16 KiB, 1 MiB and 4 KiB. |
| DD-018 | Persist own record, then gossip it | An own claim is gossiped only after the host has persisted its exact signed bytes and returned `OpAccepted`. Gossip forwards those bytes without re-encoding (INV-D5). | internal | implemented | `gd/core/append.rs:36-133`; `gd/adapter/append.rs:59-166`; `gd/adapter/transport.rs:33-47` | host op store | sync | — |
| DD-019 | Commit state, watermark and outbox before effects | `NodeDriver` commits a versioned `DurableSnapshot` (revision CAS) before executing any effect, then acknowledges each executed effect durably. | internal (each event) | partial | `gd/adapter/driver.rs:71-245,490-598` | `DurableSnapshot`: kernel persisted state, watermark, outbox | sync | Logic is tested against fixtures only: `DurableCommit` has no production backend. The whole snapshot is rewritten per event (CQ-06). `mine` and sync rounds are never pruned (CQ-01, CQ-03 open: no removal in `gd/core`). |
| DD-020 | Persist a forward-only wall watermark | A Ready clock advances the watermark monotonically. It is committed with each state delta and at restore. | timer, startup | implemented | `gd/core/clock.rs:21-62`; `gd/adapter/clock.rs:22-61`; `gd/adapter/driver.rs:831` | watermark cell | sync | — |
| DD-021 | Store canonical operations (contract) | Async `DurableOperationStore::{load, persist}` keyed by `op_hash`. The first canonical variant wins and later variants conflict. | internal | partial | `gd/operation-store-api:1-75` | (contract) | async, lazy | Contract only. Durability evidence (OS-005) is marked pending in `glade-discover/dev-docs/DraftHostContracts.md`. |
| DD-022 | Journal accepted intents atomically (contract) | Async per-stream/origin journal: `scope`, `recover`, `lookup`, CAS `commit(proposal)`, and `acknowledge` of the downstream handoff. | internal | partial | `gd/acceptance-api:1-116` | (contract) | async, lazy | Contract only (GDL-045). |
| DD-023 | Compact the directory chain | Signed checkpoints or snapshots so a long-lived retained chain can be trimmed safely. | timer | future | `dev-docs/glade/GladeDiscoveryDesign.md` §9 (R2-11 deferred) | — | — | v1 retains the full chain up to the byte ceiling. |

## 5. replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-024 | Run an anti-entropy sync round | The initiator sends `SyncStart(heads)`. The responder streams the missing ops in byte-bounded chunks, then `SyncEnd`. Only the active correlated round folds ops. | timer (gossip tick), peer | implemented | `gd/core/sync.rs:23-72,89-176,316-327` | retained set via ingest; rounds in memory | sync, pure | Discovery directory only. Completed and stale rounds are never evicted (CQ-03). |
| DD-025 | Retry or abandon a timed-out round | A `SyncTimeout` wake retries the same `SyncId` up to `SYNC_RETRIES`, then marks the round Stale. | timer | implemented | `gd/core/sync.rs:73-88,221-265` | none | sync, pure | — |
| DD-026 | Schedule periodic gossip per peer | Each configured peer gets a periodic `GossipTick` that starts a fresh round. | timer | implemented | `gd/core/sync.rs:205-220,266-315`; `gd/core/model.rs:204-240` | none | Schedule effects | The fan-out is a fixed `BTreeSet` prefix (CQ-09). |

## 6. consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-027 | Advertise a workspace serve claim | The kernel validates `Advertise{Initial}` (slot matches draft, Mint identity, authority, local node), emits an `Append` draft, and records it Pending in `mine`. | operator or node (command) | implemented | `gd/core/claims.rs:33-95,167-179,260-282` | `mine` (persisted) | sync, pure | No production issuer of commands: glade-discover is not wired into the node (DD-064). |
| DD-028 | Advertise a derived-service instance claim | The same lifecycle for a `ServiceInstanceClaim` on the `svc` share, carrying `def_ref`, `exec_grant_ref` and `compute_key`. | service manager | implemented | `gd/core/claims.rs:33-95,450-488` | `mine` | sync, pure | — |
| DD-029 | Renew a claim | Renewal reuses the `claim_id`, epoch and lineage with a strictly later expiry. A `ClaimRenew` wake is only an inert notification. | timer → host | partial | `gd/core/claims.rs:97-120,180-216,519-591` | `mine` | sync, pure | Kernel side done. The renewal policy and timer belong to the trusted node and are absent from the adapter (no `Renew` command is issued in `gd/adapter`). Each renewal adds a `mine` entry that is never removed (CQ-01). |
| DD-030 | Take over a slot | Takeover requires a live grant with verb `takeover` scoped to `(slot, supersedes)`, issued by the owner (or the exec-grant issuer for a service), with epoch = winner + 1 and Mint identity. | operator | implemented | `gd/core/claims.rs:217-259` | `mine` | sync, pure | — |
| DD-031 | Select a slot winner | The winner is the maximum `(epoch, claim_id)` among live authorized claims; renewal cannot oscillate it (INV-D3). | internal | implemented | `gd/core/routing.rs:6-14`; `gd/core/model.rs:480-515` | retained set | sync, pure | — |
| DD-032 | Tear down losing local service instances | Each Ready-clock step marks losing, expired or revoked local `svc` claims Lost and emits a `Teardown`. | internal (every step, restore) | implemented | `gd/core/claims.rs:122-166`; `gd/core/model.rs:480-515` | `mine` | sync, pure | One Teardown covers many generations (CQ-08). A full projection runs on every step (CQ-02). |
| DD-033 | Judge lease expiry | A claim expires when `W ≤ effwall + SKEW`. It is rejected at ingest when `W > effwall + MAX_LEASE + SKEW`. Under an uncertain clock it is deferred. | internal | implemented | `gd/core/clock.rs:98-122`; `gd/core/ingest.rs:422-451` | none | sync, pure | Defaults: 5 s, 1 h, 30 s (Design §2). |

## 7. resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-034 | Define the declaration vocabulary | Six enums: `Shape` (9 members), `Authority`, `DomainAnchor`, `ZoneKind`, `RetentionPolicy` and `ChangeKind`, with fixed wire numbers. | contract | implemented | `glade-decl/ir/glade_decl.taut.py:86-131`; renderings `glade-decl-rs/src/api.rs:6-190` (GEN) | none | n/a | Recognising a shape does not mean supporting it. The `Shape` numbering conflicts with glade-wire and discovery (Obs. 2). |
| DD-035 | Declare a binding surface | `BindingDecl(glade_id, shape, authority, source?, domain, zone, retention)` is inert data that a binder mounts. | client author | partial | `glade-decl/ir/glade_decl.taut.py:151-158`; `glade-decl-rs/src/api.rs:243-290` (GEN) | none | n/a | `source`/`external` and `domain` cannot be written in app files (R5(b), N8). The node does not use this type (Obs. 1). |
| DD-036 | Declare a surface's shape profile | `ShapeProfileDecl(glade_id, profile)`, keyed by glade id (`snapshot_delta` over swmr, `text_crdt` over crdt). | client author, operator | partial | `glade-decl/ir/glade_decl.taut.py:166-168`; `node/appdecl/tail.rs:28-36,140-175` | none | — | The node validates `shape-profile=` and records nothing. glial takes the profile from `MountConfig.crdtProfile` (`glade-decl/README.md` §BindingDecl). |
| DD-037 | Declare retention and TTL | `Retention{policy, ttl_ms?}`. The node stores the policy (`from-cursor` becomes `from_cursor`), validates `ttl=`, and drops the duration. | operator | partial | `glade-decl/ir/glade_decl.taut.py:144-147`; `node/appdecl.rs:562-569`; `node/appdecl/tail.rs:116-138` | `dir.bindings` (retention string) | — | Nothing enforces retention (GC-4 open). The schema comment on `ttl` is stale (OpenNotes N10). |
| DD-038 | Carry the change-event shell | `ChangeEvent{glade_id, shape, kind, base_seq?, origin_meta?, payload}` with an opaque per-shape payload. | client | implemented | `glade-decl/ir/glade_decl.taut.py:175-193` | none | n/a | Consumed by `glial/src/events.ts:9` (cross-ref CL). |
| DD-039 | Encode and decode declarations canonically | Deterministic CBOR, byte-identical across Rust, TS and Python, gated by 26 golden vectors. | client, build | implemented | `glade-decl-rs/src/cbor.rs` (GEN, fail-closed); `glade-decl-ts/src/codec.ts` (GEN, vendored); `glade-decl/corpus/decl.v1.json` (GEN) | none | sync | Only Rust exports a codec. The TS codec ships but is unreachable from the public entry (`glade-decl-ts/tsconfig.build.json:2-4`). Python has no codec and needs the external taut runtime. |
| DD-040 | Derive and pin glade ids | `derive_glade_id(package_id, grip_key)` plus a pinned `GladeIdManifest`; renames become alias records. | build | designed-only | `glade-decl/README.md` §Interfaces; `glade-decl/dev-docs/OpenNotes.md` N4; record `glade_decl.taut.py:195-198` | — | — | Deferred past v1 (R6(a)). Every id is authored today, with no syntax rule (`glade-decl/README.md` §GladeId). |
| DD-041 | Compute canonical parameter keys | `canonical_key(param_shape_ir, params) -> BYTES`. | client, node | designed-only | `glade-decl/dev-docs/OpenNotes.md` N4 | — | — | Owner: Gianni. Four ad-hoc key conventions are live in consumers (N4). |
| DD-042 | Advertise sharable taps | `AdvertisementRecord` emitted by grok enumeration. | client | future | `glade-decl/dev-docs/OpenNotes.md` §Retired names; DecisionLog GDL-029 (open) | — | — | The name is retired and may return only with its v0 shape. |
| DD-043 | Parse and validate an app file | Requires a `glade-app v0` or `v1` header and exactly one `app` line; errors carry line numbers; each glade id is unique within the file. | operator (startup) | implemented | `node/appdecl.rs:347-544,628-637` | none | sync | Uniqueness is checked per file only. Across apps, the fold silently picks one declaration (`node/registry.rs:963-977`). |
| DD-044 | Validate binding lines | Checks the shape against `KNOWN_SHAPES` and `BINDING_SHAPES`, plus authority, zone, retention and tail keys. v0 files only warn; v1 files warn, then refuse after the flip. | operator (startup) | implemented | `node/appdecl.rs:97-170,390-452,546-626`; `node/appdecl/tail.rs:45-175` | none | sync | The vocabulary is hard-coded strings, not the glade-decl IR. |
| DD-045 | Declare services | `service <name> <exchange-glade-id>` registers a `ServiceDefinition`. | operator (startup) | implemented | `node/appdecl.rs:453-466` | `dir.services` | sync | No retraction: deleting a line retracts nothing (`appdecl.rs:58-60`), and every registered service stays declared (DD-062). |
| DD-046 | Declare the workspace an app serves | `workspace <share> <name>` registers a `WorkspaceEntry` with the registrant as eligible host. | operator (startup) | implemented | `node/appdecl.rs:518-528,812-830` | `dir.workspaces` | sync | The claims minted afterwards are covered by the LN survey. |
| DD-047 | Register app declarations idempotently | Bindings are diffed per `(app, glade_id)` against the fold: changed ones append, missing ones get retractions. Other lines use a plain byte diff. All writes go under the registrant's chain. | startup | implemented | `node/appdecl.rs:757-844` | `dir.bindings`, `dir.binding-retractions`, `dir.services`, `dir.grants`, `dir.revocations`, `dir.workspaces` | sync, `&mut dyn RegistryApi` | Called from two start roots (DD-072). |
| DD-048 | Fold live binding declarations | Per `(app, glade_id, origin)` the newest record wins, and a retraction only affects its own origin. Per glade id, the highest standing declaration across apps is the surface. | internal | implemented | `node/registry.rs:874-1004`; `RegistryApi::bindings_of` `node/registry.rs:351-354,822-824` | reads the `dir.bindings` family | sync, pure | `bindings_of` has no production caller, only tests. No client reads `dir.bindings` (Obs. 1). The sysdata comment saying retractions take down every node's declaration is stale (`glade/node/ir/sysdata.taut.py:100-111` vs `registry.rs:904-916`). |
| DD-049 | Resolve a declaration into share, key and capability | Async `BindingResolver::resolve(BindRequest)` returns a `BoundBinding` (exact share/key/capability) or a typed `BindError`. | client (via ingress) | partial | `glade/contracts/binding-api/src/lib.rs:1-57` | none | async (`impl Future + Send`) | Contract only, with a test-fixture implementer. It is the only Rust consumer of `glade-decl-rs`. Cross-ref the contracts survey (GDL-046). |
| DD-050 | Declaration skeleton (superseded) | An early `glade_decl.taut.py` sketch with string zone, domain and retention. | — | deprecated | `glade/decl/README.md:3-7`; `glade/decl/glade_decl.taut.py:1-4` | none | n/a | Successor: `glade-decl/ir/glade_decl.taut.py`. Nothing builds from it. |
| DD-051 | Root declarations in a genesis | A signed genesis holds trust anchors, allowed kinds and the initial policy. Peers validate declarations against it without a central server. | operator | designed-only | `dev-docs/glade/GladeDeclarationModel.md` §Genesis | — | — | Cross-ref TD. |
| DD-052 | Declare definitions, instances and claims in a declaration space | A replicated control space carries Definition, Instance and Claim records with actions: propose, accept, reject, supersede, revoke, claim, release, observe, delegate and expire. | client, provider | designed-only | `dev-docs/glade/GladeDeclarationModel.md` §§DeclarationSpace–Declaration Actions | — | — | Today's closest code is the app-file records (DD-043 to DD-048) and discovery claims (DD-027 to DD-030). Cross-ref TD. |
| DD-053 | Validate declarations against policy | Every declaration is checked against genesis, policy version, principal, capability proof, kind, workspace, expiry and revocation. | peer | designed-only | `dev-docs/glade/GladeDeclarationModel.md` §Policy Validation | — | — | Cross-ref TD and the authorization surveys. |
| DD-054 | Clean up instances by retention | Every instance has explicit retention, covering completed, failed and abandoned instances, diagnostics, payloads, logs and observations. | timer | designed-only | `dev-docs/glade/GladeDeclarationModel.md` §Cleanup | — | — | Retention enforcement (GC-4) is open. |

## 8. discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-055 | Project live authorized claims | Retained claims are filtered by expiry, by their plane's authority and by revocation, giving the routable set. | internal (Route, every step) | implemented | `gd/core/projection.rs:21-126` | retained set (read) | sync, pure | Every retained op is fully decoded on each call (CQ-02). |
| DD-056 | Resolve a route query | An exact-slot match answers `Matched{node}` or `NoClaim`: one `Reply` per `Route`, and no consumer authorization inside the kernel. | node (trusted ingress) | implemented | `gd/core/routing.rs:6-31`; `gd/core/model.rs:387-399` | none | sync, pure | The match is exact slot equality (Design §6). Model §6's fallback to a less specific claim is not in the core, and whether the caller retries a less specific slot is unknown. Node counterpart: `node/registry.rs:769` `who_serves` (LN). |
| DD-057 | Suppress duplicate route requests | A bounded cache keyed by `(IngressId, Corr)` replays the first terminal answer. Admission errors are not cached, and `close_ingress` evicts an ingress's entries. | client | implemented | `gd/adapter/ingress.rs:107-160,162-228` | none (memory) | sync | Not durable across restart (CQ-13). |
| DD-058 | Instantiate a service on an authorized NoClaim | After an authorized `NoClaim`, `ServiceManager::match_candidate` and `place` run, with a source-closure equality check. | internal | partial | `gd/adapter/ingress.rs:69-99,230-268` | none | sync | Trait only, no implementation. D5 and placement live outside discovery (Design §7). |
| DD-059 | Publish and renew registry advertisements (contract) | Async `RegistryWriter::{publish, renew}`, backed by the acceptance journal; an identical retry returns the original bytes. | provider | partial | `gd/registry-api:1-94` | (contract) | async, lazy | Contract only (GDL-043, GDL-045). |
| DD-060 | Resolve registry claims (contract) | Async `RegistryReader::resolve` returns partial local knowledge, bounded and with truncation reported. It never asserts global absence. | client | partial | `gd/registry-api:78-94` | (contract) | async, lazy | Contract only. |
| DD-061 | Locate the registry shard for a key (contract) | Async `ShardLocator::locate(namespace, key)` returns a shard, its authority, a mapping epoch and candidate registries, within a referral budget. | internal | partial | `gd/placement-api:1-72` | (contract) | async, lazy | Contract only. The namespace proof schema is open (`glade-discover/dev-docs/RegistryContractDraft.md:75-81`). |
| DD-062 | Decide whether a glade id is a declared exchange | Any registered `ServiceDefinition`, or a live exchange-shaped binding, makes subscribes attach providers and routes requests to the claim holder. Otherwise the request is echoed. | client (subscribe, exchange) | implemented | `node/exchange.rs:72-94`; `node/server.rs:355-363`; `node/exchange.rs:207-215` | reads `dir.services` and the `dir.bindings` family | async callers; sync full scan under the store mutex | Exchange-shaped bindings come only from pre-amendment records, because the parser refuses them (`appdecl.rs:546-560`). Service records are never retracted. Cross-ref LN. |
| DD-063 | Configure the discovery peer set | Peers are a static `KernelConfig.peers`, and `SyncStart` is answered only for configured peers. | startup | partial | `gd/core/model.rs:38`; `gd/core/sync.rs:23-72` | none | sync | No membership, join or bootstrap protocol. Bootstrap and growth design is GDL-053 (cross-ref TD). |
| DD-064 | Route node traffic through glade-discover | The node would drive the kernel through explicit adapters in place of its own registry fold. | node | designed-only | `glade-discover/dev-docs/GladeDiscoverPlan.md:15-23` | — | — | The adapter crate exists, but nothing in the workspace depends on any glade-discover crate. The node discovers through `node/registry.rs:769` (`who_serves`) (Obs. 3). |
| DD-065 | Rendezvous by locality | Locality-aware rendezvous clusters over the same fold. | — | future | `dev-docs/glade/GladeDiscoveryModel.md` §5 (DEFERRED; WD-6) | — | — | By construction the kernel does not see topology. |

## 9. transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-066 | Encode and decode the discovery protocol, failing closed | Canonical CBOR for `SignedOp` (Op fields 1–10 plus signature field 11), `DirectoryRecord` v1, `StreamHead` and `WireMsg`. Non-canonical, unknown or oversize input is rejected. | peer | implemented | `gd/protocol/codec.rs:1-1111`; `gd/protocol/records.rs`; `gd/protocol/wire.rs` | none | sync, pure | Hand-written. `glade-discover/protocol/glade-discover.taut.py` is neither its generator nor bound to it by any gate. It rejects Glade ops without field 11 and swmr/crdt ops (SP-P3, `slice_profile.rs:454-470`). |
| DD-067 | Compute record identity and op hash | `RecordId{stream, origin, seq}`. `op_hash` is the SHA-256 of the unsigned canonical bytes and matches taut's Op hash vectors. | internal | implemented | `gd/protocol/codec.rs:50-69`; `slice_profile.rs:387-431` | none | sync, pure | Recomputed on every call (CQ-02). |
| DD-068 | Dispatch gossip and deliver inbound messages | `Gossip` effects map to `Transport::send`, and inbound messages are wrapped as `Deliver` events. | internal, peer | partial | `gd/adapter/transport.rs:1-47` | none | sync trait | No production transport. Duplicates the async `gd/transport-api`. |
| DD-069 | Send a wire message (contract) | Async `Transport::send(to, msg)` reports local acceptance only, with `Unavailable`, `Rejected` or `OutcomeUnknown` on failure. | internal | partial | `gd/transport-api:1-47` | none | async, lazy | Contract only (GDL-044). |

## 10. client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-070 | Provide declaration types to client stacks | A types-only TS package, a Rust crate and Python dataclasses, each pinning `CONTRACT_VERSION`. | client build | implemented | `glade-decl-ts/src/index.ts:14-18`; `glade-decl-rs/src/lib.rs:20-38`; `glade-decl-py/src/glade_decl/__init__.py:17-21` | none | n/a | TS consumers include `grip-core/src/core/share_decl.ts:17`, `glial/src/binder.ts:9` and `glial/src/manifest.ts:26` (cross-ref CN, CL). No Python consumer was found. The discovery route API is internal and not exposed to clients (Design §7). |

## 11. serving-supplier

No DD-owned serving function. Exchange-surface routing that reads declarations is
DD-062 (category 8); the node's provider attachment and forwarding is LN territory.

## 12. lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-071 | Preload all app files before boot | `load_all` reads every `--app` file, refuses two that name one app, and adds cross-file warnings. A refused start writes nothing. | startup | implemented | `node/appdecl.rs:639-687`; `node/bin/glade-node.rs:370-373,540-548` | none | sync `std::fs` inside the async start | — |
| DD-072 | Register declarations at boot | For each file: print warnings, register under the node id, persist, print a summary. | startup | implemented | `node/bin/glade-node.rs:413-428`; `node/lifecycle.rs:524-555`; `node/assembly/providers.rs:185-191` | registry plus records store | sync, inside the async root or an sdax step | The logic is duplicated in the hand-written and assembled roots. Files load only at start: there is no reload or runtime registration. |
| DD-073 | Version the app-file language and schedule the refusal flip | v0 files load with warnings. v1 files warn now and are refused from the next release. A test ties the flip constant to `CARGO_PKG_VERSION`. | operator, release | partial | `node/appdecl.rs:133-170,306-320,1772` | none | — | The flip is undecided: `V1_WARNING_RELEASE` is `None` and the node version is still 0.0.0. |
| DD-074 | Pin renderings to the contract version | Each rendering's `CONTRACT_VERSION` must equal the last contract commit, and the contract must be clean. `build.py --check` verifies this. | dev | partial | `glade-decl/corpus/build.py:328-389`; `glade-decl-rs/src/lib.rs:38` | git history | — | glade-decl, -rs and -py have no CI, though the design states a CI lockstep (`dev-docs/glade/GladeDeclSurface.md` §Repo structure). |
| DD-075 | Prove contract compatibility across versions | `--compat` proves v1 is a byte superset of v0 (read from git at `bbce73d`) minus the declared deletions. | dev | implemented | `glade-decl/corpus/build.py:258-296,540-563` | git history | — | — |
| DD-076 | Publish the TS rendering | A release-triggered workflow tests, packs, smoke-installs a consumer, and publishes only if the version is absent. | operator (release) | partial | `glade-decl-ts/.github/workflows/publish.yml:1-89` | npm registry | — | Publication status is unknown. The Rust crate is `publish = false`; the Python package installs from a checkout only. |
| DD-077 | Distribute app declaration files | Files are passed to the node by `--app` path. `grazel-app.glade` is kept byte-identical by hand in two repos. | operator | partial | `glade/apps/grazel-app.glade:10-13` | none | — | No package, registry, hash or signature. |
| DD-078 | Compile, sign and generate declaration packages | `glade-decl validate`, `plan`, `estimate`, `sign` and `generate`; TS build-time and Python module-load bindings. | dev, operator | designed-only | `dev-docs/glade/GladeDeclarationPackage.md` §Compilation, §Generated Bindings; `dev-docs/glade/GladeDeclarationDSL.md` | — | — | The brace-nested DSL examples are unimplemented (`glade/docs/AppFileFormat.md:10-13`). Cross-ref TD. |
| DD-079 | Overlay environments and validate infrastructure policy | Swappable environment imports covering admission, ingress and TLS references; infrastructure-side package acceptance and estimation. | operator | designed-only | `dev-docs/glade/GladeDeclarationPackage.md` §Environment Overlays, §Infrastructure Policy Validation | — | — | Cross-ref TD. |
| DD-080 | Execute discovery effects at least once | The driver executes each outbox effect independently, acknowledges each success durably, and keeps failures replayable. | internal | implemented | `gd/adapter/driver.rs:512-557` | outbox | sync | `EffectExecutor` has no production implementation. |
| DD-081 | Schedule wall-clock timers | A wall-time target becomes a monotonic deadline. Scheduling is refused while the clock is uncertain. | internal | implemented | `gd/core/model.rs:332-353`; `gd/adapter/driver.rs:500-510`; `gd/core/clock.rs:77-97` | watermark | sync | — |

## 13. observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-082 | Report app-file warnings | Non-fatal warnings with line numbers and path prefixes go to stderr at boot. | startup | implemented | `node/appdecl.rs:257-304`; `node/bin/glade-node.rs:417-421`; `node/lifecycle.rs:538-541` | none | sync | — |
| DD-083 | Report the registration outcome | A boot line reads `app X registered (+N record(s), M unchanged)`. | startup | implemented | `node/bin/glade-node.rs:425`; `node/lifecycle.rs:545-548` | none | sync | — |
| DD-084 | Classify ingest verdicts | Ingest returns typed Structural, Governance and LiveCapability verdicts. `step` deliberately emits no diagnostic for hostile input. | internal | implemented | `gd/core/ingest.rs:12-53`; Design §3 (P1-B08) | none | sync, pure | Operators get no signal for quarantined discovery input. |
| DD-085 | Expose discovery state to operators | A routing-table and claim-health supplier surface. | operator | future | `dev-docs/glade/GladeDiscoveryModel.md` §1, §9 (open) | — | — | — |

## 14. recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-086 | Restore kernel state with clock certainty | A readable watermark at or behind the wall restores Ready. A backward wall gives `Uncertain{floor}`. An unreadable watermark gives `Uncertain{None}`, which fails closed. | startup | implemented | `gd/core/model.rs:124-185`; `gd/adapter/clock.rs:41-61` | persisted state, watermark | sync, pure | `restore_fresh` asserts and panics if recovery work exists (`model.rs:131-134`). |
| DD-087 | Recover an uncertain clock | Uncertain becomes Ready once `wall ≥ floor + CLOCK_RESYNC`, or on a trusted `ClockReseed`; time-deferred claims are then revalidated. | timer, operator | implemented | `gd/core/clock.rs:21-76`; `gd/core/ingest.rs:180-219`; `gd/core/model.rs:400-416,458-478` | `time_deferred` | sync, pure | The source of a trusted reseed is unknown, and the runbook is missing (CQ-12). |
| DD-088 | Resume pending appends after restart | Pending `mine` entries schedule `AppendRetry`. The host replays accepted bytes idempotently by `(slot, generation, intent)`. | startup | implemented | `gd/core/model.rs:160-176`; `gd/core/append.rs:7-35`; `gd/adapter/append.rs:66-84` | `mine`; host accepted store | sync | — |
| DD-089 | Restore the driver from an authenticated snapshot | Restore authenticates and integrity-checks the snapshot, recomputes byte accounting, rebases monotonic schedules, merges recovery effects, and drains the backlog or returns `RecoveryBlocked`. | startup | implemented | `gd/adapter/driver.rs:365-485` | `DurableSnapshot` | sync | Exercised only against a fixture store. |

## 15. admin-control-plane

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-090 | Ship a system declaration package | `glade-sys.glade` would declare bindings over the system shares (`dir.*`, `node.status`, claims) plus the admin and lifecycle verbs. | node | designed-only | `dev-docs/glade/GladeDeclSurface.md` §The `<app>.glade` file; DecisionLog GDL-038 | — | — | No such file exists: `glade/apps/` holds only `grazel-app.glade`. |
| DD-091 | Declare surfaces at runtime | An authorized session appends `BindingDecl` and grant records at runtime, for example an AI client inserting taps. | client | future | `dev-docs/glade/GladeDeclSurface.md` (final paragraph); DecisionLog GDL-004, GDL-030 (open) | — | — | The node registers declarations only from files read at start (DD-072). |

## 16. dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DD-092 | Generate per-language renderings | `tautc gen` plus `build.py` write the generated API, runtime, vectors, IR and corpus copies into the sibling repos. | dev | implemented | `glade-decl/README.md` §Rendering; `glade-decl/corpus/build.py:429-495` | committed generated files | — | A manual multi-step process. `rustfmt` is required. Both scripts bootstrap `../taut/src` by `sys.path` (`build.py:107`, `glade_decl.taut.py:57`). |
| DD-093 | Gate contract drift | `build.py --check` covers the IR, corpus, renderings, mirror page and pins, and requires every `Shape` member to have a vector. | dev | implemented | `glade-decl/corpus/build.py:226-389,496-539`; `glade-decl/corpus/test_build.py` | none | — | — |
| DD-094 | Check byte parity per rendering | Each rendering decodes and re-encodes all 26 vectors and must reproduce them exactly. | dev | implemented | `glade-decl-rs/src/vectors.rs` (GEN); `glade-decl-ts/src/corpus.test.ts`; `glade-decl-py/tests/test_corpus.py` | none | — | — |
| DD-095 | Simulate discovery deterministically | Typed scenario JSON (27 scenarios), seeded link faults, an invariant oracle and quiescence detection. | dev | implemented | `gd/sim/lib.rs:1-18`; `glade-discover/scenarios/` | none | — | — |
| DD-096 | Gate architecture and provenance | An architecture check over `architecture-policy.json`, the design-snapshot hash, the requirement trace, contract checks and fuzz targets, all run in CI. | dev, CI | implemented | `glade-discover/tools/architecture-check/src`; `glade-discover/scripts/*.sh`; `glade-discover/fuzz/`; `glade-discover/.github/workflows/ci.yml` | none | — | — |
| DD-097 | Pin Glade interop blockers | Slice-profile tests assert that node ops and home-share records cannot be represented as discovery records. | dev | implemented | `glade-discover/crates/glade-discover-node-adapter/tests/slice_profile.rs:439-510` | none | — | Evidence for Obs. 2 and 3. |
| DD-098 | Ratchet process-global state | A vendored checker plus an allowlist that may only shrink. | dev | implemented | `glade-decl-rs/scripts/checks/check_process_globals.py`; `glade-decl-rs/tests/process_globals.rs` | none | — | — |

**Count by category:** identity-trust 4; authorization 10; key-custody 2;
storage-durability 7; replication-sync 3; consensus-exclusive 7; resource-model
21; discovery-membership 11; transport 4; client-api 1; serving-supplier 0;
lifecycle-ops 11; observability 4; recovery 4; admin-control-plane 2; dev-tooling
7. **Total 98.** By status: implemented 55, partial 26, designed-only 11,
future 5, deprecated 1.

---

## Production LOC

Non-blank lines. Tests (including inline `#[cfg(test)]` modules and the
feature-gated `conformance` modules) and scripts are excluded. Generated code is
listed separately.

| Repo / path | Hand-written production | Generated (GEN) | Excluded (tests / scripts / tooling) |
| --- | ---: | ---: | --- |
| `glade-decl/ir/glade_decl.taut.py` (the schema; about 90 of these lines are not comments) | 185 | — | `corpus/build.py` 521 (gate script); `corpus/test_build.py` 235 |
| `glade-decl/ir/glade_decl.ir.json`, `corpus/decl.v1.json` | — | 722 (JSON data) | — |
| `glade-decl-rs/src/lib.rs` | 33 | — | — |
| `glade-decl-rs/src/{api,cbor,ext}.rs` | — | 1,027 | `vectors.rs` 90 (GEN, test-only); `scripts/checks` 589 (vendored); tests 40 |
| `glade-decl-ts/src/index.ts` | 16 | — | `corpus.test.ts` ≈40 |
| `glade-decl-ts/src/api.ts` + vendored runtime (`codec`, `cbor`, `schema`, `ext`, `taut_client`) | — | 44 + 788 | IR and corpus copies 722 (GEN); `dist/` build output |
| `glade-decl-py/src/glade_decl/__init__.py` | 16 | — | tests ≈50 |
| `glade-decl-py/src/glade_decl/api.py` | — | 68 | IR and corpus copies 722 (GEN) |
| `glade/decl/glade_decl.taut.py` (deprecated) | 40 | — | — |
| `glade/node/src/appdecl.rs` lines 1–844 (511 of them not comments) | 811 | — | inline tests at 845–2079, ≈1,235 lines |
| `glade/node/src/appdecl/tail.rs` lines 1–175 | 162 | — | inline tests at 176–415 |
| *Node consumers, cross-ref only:* `registry.rs:874-1004` (`BindingFold`) 122; `exchange.rs:72-94` 23 | (145) | — | — |
| *Cross-ref:* `glade/contracts/binding-api/src/lib.rs:1-58` | (55) | — | conformance module and tests |
| `glade-discover` protocol (`codec` 1,111, `ids` 96, `records` 124, `wire` 31, `lib` 26) | 1,388 | — | tests 792; corpus hex vectors |
| `glade-discover` core (`model` 476, `claims` 566, `ingest` 426, `sync` 385, `append` 220, `projection` 126, `clock` 118, `authority` 94, `routing` 28, `lib` 23) | 2,462 | — | tests 4,537 |
| `glade-discover` node-adapter (`driver` 783, `ingress` 258, `append` 167, `clock` 54, `transport` 42, `lib` 11) | 1,315 | — | tests 3,296 |
| `glade-discover` seven contract crates, without their conformance modules (acceptance 115, registry 93, placement 71, trust 70, store 67, signature 59, transport 42) | 517 | — | conformance modules 1,093; tests 1,270 |
| `glade-discover/protocol/glade-discover.taut.py` (descriptive schema, not a generator source) | 223 | — | — |
| `glade-discover` sim (harness: `runner` 1,439, `schema` 859, `network` 161, `queue` 97, `faults` 77, `oracle` 41, `lib` 15) | — | — | 2,689 (harness) + tests 1,989; 27 scenario JSON files |
| `glade-discover` tools, fuzz, scripts | — | — | architecture-check 410; fuzz 21; scripts 121 |

**Totals.** Declarations, hand-written: about 1,263. That is the glade-decl
schema 185, rendering entry points 65, the superseded skeleton 40 and the node
appdecl modules 973; the 200 cross-referenced lines are not included. Generated
declaration code: about 1,927 lines of source (Rust 1,027, TS 832, Python 68),
plus JSON contract artifacts copied four times. glade-discover, hand-written:
5,682 Rust, plus the 223-line descriptive taut schema; no generated code.

---

## Interface inventory

| Interface | Kind | Where | Verdict | Reason |
| --- | --- | --- | --- | --- |
| `glade-decl` taut schema (`BindingDecl`, `ShapeProfileDecl`, `ChangeEvent`, `GladeIdManifest`, enums) | data contract | `glade-decl/ir/glade_decl.taut.py` | friction | The node does not use it. Its domain and source fields cannot be written. `ShapeProfileDecl` and `GladeIdManifest` are never registered or produced, and its `Shape` numbering conflicts with glade-wire. |
| Golden corpus `decl.v1.json` and the `CONTRACT_VERSION` pin | conformance oracle | `glade-decl/corpus/decl.v1.json`; each rendering's entry file | fits | A cheap cross-language lockstep that is independent of generation tooling. |
| `glade-decl` Rust crate (generated types, `encode`/`decode`, `Cbor`) | Rust API | `glade-decl-rs/src/lib.rs` | fits | A leaf crate with no dependencies and a fail-closed codec. Minor: the generated `ext.rs:12-16` panics on a tag below the extension band. |
| `@owebeeone/glade-decl` (types and `CONTRACT_VERSION` only) | TS package | `glade-decl-ts/src/index.ts` | fits | Type-only imports keep grip-core free of glade. The vendored codec is unreachable from the public entry, so a TS binder that needs bytes has no supported path. |
| `glade_decl` Python dataclasses | Python package | `glade-decl-py/src/glade_decl` | unknown | No consumer was found, and there is no codec without the external taut runtime. |
| `build.py` (`--check`, `--compat`, `--ts-from`) | dev CLI | `glade-decl/corpus/build.py:565-609` | friction | Hard-codes the gwz sibling layout and bootstraps `../taut/src` through `sys.path`. Regeneration is a manual multi-repo procedure. |
| The `<app>.glade` line format (`glade-app v0`/`v1`) | file format | `glade/docs/AppFileFormat.md`; `node/appdecl.rs:12-24` | friction | Unrelated to the DSL and package designs. Tail keys are parsed and dropped. There are two language versions with an undecided flip, and no service retraction. |
| `appdecl::{parse, load, load_all, register}`, `AppDecl`, `Registered` | Rust API (node-internal) | `node/appdecl.rs:257-844` | friction | Synchronous, with `String` errors, `&mut dyn RegistryApi`, and types tied to the node's sysdata. Runs only at process start. |
| `sysdata` records `BindingDecl`, `BindingRetraction`, `ServiceDefinition` on `dir.bindings`, `dir.binding-retractions` and `dir.services` | stored record and stream | `glade/node/ir/sysdata.taut.py:73-122` | friction | String-typed shape, authority, zone and retention, diverging from the contract. No retraction for services. |
| `RegistryApi::bindings_of` and `BindingFold` | Rust trait and fold | `node/registry.rs:351-354,874-1004` | fits | A pure fold that does not depend on arrival order, and the right shape for declarations. It refolds the whole op set on each call and has no production caller. |
| `exchange::declared_exchange` | Rust fn | `node/exchange.rs:72-94` | friction | A full scan of the services and bindings streams, under the store mutex, on every subscribe and exchange. Any service ever registered stays declared. |
| `RecordHostPort::register` and `Directory::register` | Rust trait (assembly port) | `node/assembly/ports.rs:30-32`; `node/assembly/participants.rs:27` | friction | Synchronous and using node-local types. They duplicate the hand-written root's direct `appdecl::register` call. |
| `BindingResolver::resolve` | async Rust trait | `glade/contracts/binding-api/src/lib.rs:52-57` | unknown | Its semantics fit (exact share, key and capability; not a bearer grant), but it has no implementer and nothing produces registered `glade_decl::BindingDecl`s. |
| `step`, `restore_with_recovery`, `prepare_wall_schedule` | pure Rust core API | `gd/core/model.rs:124-357` | fits | Matches the functional core inside an async shell targeted by `03-LifecycleAndAsync.md`. Friction is internal only: whole-state clones and full rescans. |
| `Event` and `Effect` enums | Rust types | `gd/core/model.rs:259-319` | fits | Typed inputs and outputs, tokened wakeups, and no hidden callbacks. |
| `KernelConfig` | Rust struct | `gd/core/model.rs:35-48` | friction | Peers, owner roots and node-principal bindings are immutable, with no runtime membership or authority update path. |
| Discovery protocol (`SignedOp`, `DirectoryRecord` v1, `WireMsg`, `decode_*`/`encode_*`) | wire messages and codec | `gd/protocol/lib.rs:1-24`; `gd/protocol/codec.rs` | friction | Not interoperable with Glade wire ops: field 11 is required and `Shape` has only value, log and stream. Its `CapabilityGrant` is a separate kind from the node's, and the codec is hand-written beside an unused taut schema. |
| Adapter host traits (`AppendHost`, `ClockHost`, `DurableCommit`, `EffectExecutor`, `ConsumerPolicy`, `DiscoveryRouter`, `ServiceManager`, sync `Transport`) | Rust traits | `gd/adapter/*.rs`; `glade-discover/architecture-policy.json:58-73` | friction | Synchronous `&mut self`. They duplicate the async contract crates. Policy marks the crate's placement "transitional". |
| `NodeDriver` | Rust struct | `gd/adapter/driver.rs:309-598` | fits | Commit-before-effect durable outbox semantics are right. It is synchronous and rewrites the whole snapshot per event. |
| `TrustedIngress` | Rust struct | `gd/adapter/ingress.rs:127-270` | fits | Correct INV-7 ordering. Its cache is in memory and bounded. |
| Seven async contract traits (`Transport`, `Signer`/`Verifier`, `DurableOperationStore`, `AcceptanceJournal`, `RegistryWriter`/`RegistryReader`, `TrustPolicy`, `ShardLocator`) | async Rust traits | `gd/*-api` | unknown | Closest to the target async conventions, with explicit cancellation and unknown-outcome semantics. No implementer, owner approval of implementation is pending, and they overlap the adapter traits and `glade/contracts/signer-api`. |
| Scenario JSON schema | test data format | `gd/sim/schema.rs`; `glade-discover/scenarios/` | fits | Strict, typed and seed-reproducible. Reusable as a model for other modules' failure tests. |
| `architecture-policy.json` and `architecture-check` | dev CLI and policy | `glade-discover/architecture-policy.json`; `glade-discover/tools/architecture-check` | fits | Enforces declared crate roles, dependency edges and conformance targets. |

---

## Observations

1. **There are two declaration models, and nothing connects them.** Clients
   (grip-core, glial) type surfaces with the `glade-decl` `BindingDecl`, which
   has typed enums plus `domain` and `source`. The node instead registers its
   own string-typed, app-scoped `sysdata.BindingDecl` from `.glade` files and
   never depends on `glade-decl-rs` (`glade/node/Cargo.toml` dependency list;
   `glade/node/ir/sysdata.taut.py:88-98`). No client reads `dir.bindings`, and
   `bindings_of` has only test callers. Node-registered bindings therefore
   reach consumers only through exchange routing (`node/exchange.rs:93`).
2. **`Shape` is defined at least four times, with conflicting numbers.**
   - glade-decl: stream=3, swmr=6, crdt=7 (`glade_decl.taut.py:86-89`).
   - glade-wire `Op.shape`: stream=2, swmr=3, crdt=4 (`glade/wire-rs/src/generated.rs:121-135`).
   - glade-discover: value, log and stream only (`glade-discover.taut.py:21`).
   - The node: string lists (`node/appdecl.rs:97-102`).

   Discovery cannot carry swmr or crdt ops (`slice_profile.rs:454-470`).
3. **glade-discover is isolated.** Nothing outside its workspace depends on any
   of its crates; only the proofs' evidence files pin its commit. The node
   discovers through its own registry fold (`node/registry.rs:769`
   `who_serves`) with a `ServeClaim` that has no grant reference. The two
   `CapabilityGrant` kinds are mutually unrepresentable (`slice_profile.rs:477-510`).
   So there are two discovery implementations and two grant models.
4. **There are three generations of host seam for the same capabilities.** The
   adapter has synchronous `&mut self` traits (`gd/adapter/transport.rs:6-12`,
   `gd/adapter/append.rs:32-48`). There are seven async contract crates
   (`gd/*-api`). There is also `glade/contracts/signer-api`, which mirrors the
   discovery signature contract without depending on it (`lib.rs:7-11`).
   None of these has a production implementer.
5. **Costs scale with total state on every event.**
   - The driver clones the whole `State` per event (`gd/adapter/driver.rs:495`).
   - Every `step` re-projects all claims (`gd/core/model.rs:454,480-515`).
   - The whole snapshot is committed per event (`driver.rs:559-598`).
   - `mine` and sync rounds are never pruned (CQ-01 and CQ-03, still open).
   - In the node, `declared_exchange` scans all records under the store mutex
     on every subscribe and exchange (`node/server.rs:357-360`).
6. **Much of the contract is declared but inert.**
   - Tail keys are validated and dropped (`node/appdecl.rs:326-338`).
   - Retention is unenforced (GC-4).
   - `domain` and the `external` source cannot be written in app files.
   - `derive_glade_id` and `canonical_key` are unimplemented (N4).
   - glial does not honour `private` (N9; `glade-decl/README.md` §DomainAnchor).

   Consumers can write declarations that no runtime acts on.
7. **Declaration lifecycle is start-time only and asymmetric.**
   - Files register only at boot, in two duplicated roots
     (`node/bin/glade-node.rs:413-428`, `node/lifecycle.rs:536-546`).
   - Services can never be retracted (`node/appdecl.rs:58-60`;
     `node/exchange.rs:79-86`).
   - Glade-id uniqueness is checked per file. A collision across apps is
     resolved silently by fold order (`node/registry.rs:963-977`).
8. **Tooling depends on the workspace layout.**
   - Schema files, `build.py` and `conftest.py` reach `../taut/src` through
     `sys.path` (`glade_decl.taut.py:57`, `build.py:107`,
     `glade-decl-py/tests/conftest.py:16`, `glade-discover.taut.py:15`).
   - Regeneration is a manual copy across four repos.
   - glade-decl, -rs and -py have no CI, although the design describes a CI
     lockstep.
   - `grazel-app.glade` is kept identical in two repos by hand
     (`glade/apps/grazel-app.glade:10-13`).
9. **Codec handling is uneven.** Rust exports the declaration codec. TS ships it
   but does not export it (`glade-decl-ts/tsconfig.build.json:2-4`). Python has
   none. The discovery codec is hand-written (1,111 lines) beside a taut schema
   that neither generates it nor is checked against it (no reference from
   crates, scripts or CI).
10. **The kernel hard-codes deployment facts.** The derived-service share
    `"svc"` is a literal in `gd/core/authority.rs`, `claims.rs` and `model.rs`
    (CQ-05). Peers, owner roots and node-principal bindings are immutable
    `KernelConfig` (`gd/core/model.rs:35-48`). There is no membership, join or
    authority-update path, while GDL-053 now requires that initially
    disconnected nodes can discover each other.
