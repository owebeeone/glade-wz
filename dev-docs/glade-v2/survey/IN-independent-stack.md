# Survey IN: independent CRDT stack and contract crates

Date: 2026-10-05. Read-only source survey for the Glade v2 function catalogue.

- **Source:** Glade `264884a` (clean tree). This includes IC-3 remediation round 1
  (R1, R4, R5 in part, R6, R7). Per the review ledger, R2, R3 and the R5 `Rejected`
  classification are still open
  (`dev-docs/GladeIndependentCrdtProductionIntegration-ReviewCycle.md`, D7).
- **Scope:** `glade/node/src/independent/**` and `glade/contracts/**`.
- **Context only, not re-reviewed:** `dev-docs/GladeEvidenceProviderClassification.md`
  and `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md`.
- **Method:** no builds or tests were run. A status of `implemented` means the code
  exists and the tree contains tests that exercise it (`records/tests/*`,
  `node/exchange/tests/*`, `glade/node/tests/ic3_*`, `glade/contracts/*/tests`). It
  does not mean the tests were run for this survey.

## 1. identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-001 | Validate signed resource namespace | Checks that the root-signed descriptor binds the exact creation intent, the identity binding and every fixed v1 profile literal before an open. | startup | implemented | glade/node/src/independent/namespace.rs:60-146 | reads provisioned descriptor/identity | sync, pure | Only one profile set is accepted: text, empty key, `full-history-no-gc/v1`, `LocalProcessRestart`. The same literals are repeated in the core's `supported` (glade/contracts/crdt-admission-core/src/admission.rs:21-27). Cross-ref DD. |
| IN-002 | Register origin certificates | Accepts root-signed per-origin writer certificates. Enforces a unique origin, a unique issuance and a unique (key, epoch), up to `max_origins`. | startup | implemented | glade/node/src/independent/auth/operations.rs:11-77 | none in the provider; certificates come from the provisioning file | sync | `register_certificate` is `pub`, but only the constructor calls it (operations.rs:35-38). There is no runtime enrollment. |
| IN-003 | Verify domain-separated signed records | Verifies an Ed25519 signature over a profile-encoded body under a per-type domain and the expected signer, then decodes it within bounds. | internal | implemented | glade/node/src/independent/namespace.rs:28-52; glade/contracts/crdt-recovery-codec/src/proofs.rs:23-34 | none | sync, pure | Calls node `signing::verify_in` directly. Challenge and response share the `local-session` domain, and HELLO and the inventory header share `inventory` (crdt-admission-data/src/proofs.rs:7-10). Only the in-body CONTEXT tag keeps them apart (crdt-recovery-codec/src/profile.rs:32). |
| IN-004 | Authenticate exchange peer (HELLO) | Runs a mutual four-message signed HELLO. It binds instance, identity, node keys, transport endpoint ids, the TLS exporter and echoed nonces, and maps the transport id to a node through the provisioned peers. | peer (dial/accept) | implemented | glade/node/src/independent/node/exchange.rs:47-140; glade/node/src/independent/records/node_exchange.rs:194-262 | none | async round; sync sign/verify under the session `std::Mutex`; each send/recv has a deadline that closes the link | The only capability check is equality of the whole `IdentityBinding`; no version or profile negotiation exists. Cross-ref CL. |
| IN-005 | Accept local writer append request | Checks that a writer-signed `local-append-request` binds this instance, this node and a registered certificate, then asks for a challenge. | client | implemented | glade/node/src/independent/records/node_ingress.rs:9-43; glade/node/src/accept.rs:312-337 | via IN-006 | sync under `std::Mutex` inside an async handler | Reachable only through the qualification dispatch (accept.rs:308-311). |
| IN-006 | Issue node-signed session challenge | Signs a local-append challenge after checking the current policy/time window, nonce uniqueness and session capacity, and keeps it as session custody. | client (via IN-005) | implemented | glade/node/src/independent/records.rs:110-122; glade/node/src/independent/auth/operations.rs:116-174 | image `sessions` (marker plus image write) | sync; observation barrier | Session custody is never pruned. Capacity is `guard_history` (node.rs:154). In GRR-001 barrier scope. |

## 2. authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-007 | Observe trusted policy/time cut | Reads the injected `PolicyClock`, checks the policy chain (generation +1, previous digest) and the monotonic time floor, and advances the provider floors. | internal (every authority decision) | partial | glade/node/src/independent/auth/operations.rs:90-115; glade/node/src/independent/auth/provider.rs:8-16 | provider floors, persisted by IN-033 | sync, `&mut` | In production the source is a fixed provisioned cut (node.rs:123-130), so policy and time never advance in a running node. Revocation or renewal needs reprovisioning. `ClockPort` is not used. |
| IN-008 | Authenticate writer possession | Consumes a signed challenge response bound to channel and session nonce, re-checks grant, revocation and window, and authorizes that operation digest. | client | implemented | glade/node/src/independent/records.rs:123-137; glade/node/src/independent/auth/operations.rs:175-225 | image `sessions` (consumed + response); `authorized` is memory only | sync; barrier | `authorized` lives only in provider memory and is rebuilt at open (IN-086). |
| IN-009 | Verify local candidate under current authority | Checks certificate, permit, writer proof, current grant, windows, admitting node and possession, then moves the operation from `authorized` to `sealable`. | internal (core Verify, `Mode::Local`) | implemented | glade/node/src/independent/auth/provider.rs:65-86; glade/node/src/independent/auth/operations.rs:229-371,404-450; glade/node/src/independent/records/runtime.rs:120-138 | result checkpointed by IN-034 | sync; barrier kept | Records also removes provider map entries directly (runtime.rs:95-96). |
| IN-010 | Verify historical candidate (pure) | Verifies signatures, permit/policy binding, the signed admission record, admitting-node authorization and the historical window, without consulting current authority. | internal (peer offer, recovery, binding checks) | implemented | glade/node/src/independent/auth/operations.rs:229-403; glade/node/src/independent/records/bindings.rs:151-174 | none | sync, pure; no barrier (runtime.rs:121-126) | Repeated for every retained record on load, open and settle (Observation 4). |
| IN-011 | Authorize replica holders | Requires both node keys in the signed policy's `replica_holders`, neither revoked and the time inside the policy window. A guard's source must also be a holder. | peer round / ingress | implemented | glade/node/src/independent/records/node_exchange.rs:220-238; glade/node/src/independent/records.rs:310-319 | none | sync | Membership comes from the signed policy plus static routes (IN-060). |
| IN-012 | Observe admitting-node authorization | Reports whether this node is an unrevoked admitting node under the current policy and time. | internal (genesis, storage start) | implemented | glade/node/src/independent/auth/provider.rs:159-181 | none | sync | `EvidencePort::observe`. |
| IN-013 | Admit locally authored operation (pure core) | Offers a candidate, requests Verify, requires a current policy match, requests Seal, stages the acceptance and plans a commit. | client (`submit_local`) | implemented | glade/contracts/crdt-admission-core/src/admission.rs:53-427; glade/contracts/crdt-admission-core/src/staging.rs:6-230; glade/node/src/independent/records/runtime.rs:73-98 | kernel `State` in image | pure `step`; host drains effects synchronously | `step` clones the whole `State` for every event (crdt-admission-core/src/lib.rs:14). |
| IN-014 | Re-check authority at storage start | At Begin, re-observes the trusted cut. The attempt starts only if the cut equals the sealed precondition and all permit windows fit; otherwise it is NonCommit. | internal (core Begin) | implemented | glade/node/src/independent/records/storage.rs:164-243 | image `recovery.attempts` | sync; barrier | `Begin.current` from the caller is never trusted (storage.rs:187). |
| IN-015 | Install observed policy and fence stale attempts | Installs an observed policy/time in kernel state and fences Reserved attempts whose start precondition no longer matches. | internal | implemented | glade/contracts/crdt-admission-core/src/lifecycle.rs:245-293; glade/node/src/independent/records/authentication.rs:44-102 | kernel state + floor `issuance` | pure, then sync persist | |
| IN-016 | Decide legacy grant (`GrantPort`) | Answers whether a holder holds a verb on a share, as one decision. | internal (legacy node) | implemented | glade/contracts/grant-api/src/lib.rs; glade/node/src/grants.rs:150 | none | sync | The independent stack does not use it; it uses signed policy grants instead, so two authorization models exist. Cross-ref LN. |

## 3. key-custody

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-017 | Hold node signing seed | Keeps the node's Ed25519 seed as raw bytes in `EvidenceConfig`, read from the provisioning file. | startup | partial | glade/node/src/independent/auth/provider.rs:17-25; glade/node/src/independent/node.rs:30-45,81 | provisioning file (plaintext seed) | process lifetime | No key provider, rotation or zeroization. Bypasses `SignerPort`, which has only three legacy purposes (glade/contracts/signer-api/src/lib.rs:20-27). In KeyManagement brief scope. |
| IN-018 | Sign session challenge | Signs `LocalChallengeBody` with the node seed. | client | implemented | glade/node/src/independent/auth/operations.rs:149-163 | signed record kept in image `sessions` | sync | |
| IN-019 | Seal original admission record | Signs a deterministic `OriginalAdmissionBody` for a verified local candidate: operation, certificate, permit, policy, time, admitting node and storage class. | internal (core Seal) | implemented | glade/node/src/independent/auth/provider.rs:87-158; glade/node/src/independent/records/runtime.rs:139-147 | sealed bytes kept in batch/image | sync; barrier | Needs `sealable` custody, which is held only in memory. |
| IN-020 | Sign exchange control records | Signs HELLO, confirmed, ready/busy and inventory headers; each header gets a fresh random nonce. | peer round | implemented | glade/node/src/independent/records/node_exchange.rs:194-219,292-319 | none (the receiver keeps the header) | sync | Ambient `random_seed` is called inside Records (node_exchange.rs:308). |
| IN-021 | Endpoint transport key | Derives the iroh endpoint key from a provisioned seed. | startup | implemented | glade/node/src/lifecycle.rs:235-248; glade/node/src/independent/node.rs:35,82 | provisioning file | process lifetime | Owned by transport. Cross-ref CL. |
| IN-022 | Legacy node signer port | Signs and verifies under the node key for PeerHello, OriginOp and LocalOverlay. | internal (legacy) | implemented | glade/contracts/signer-api/src/lib.rs; glade/node/src/signing.rs:143 | none | sync | IC-3 signing (IN-018..IN-020) does not use it. Cross-ref LN. |

## 4. storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-023 | Provision fresh replica roots | Creates separate data and floor directories with root locks, an identity marker and a legacy-store refusal marker, then syncs them. | startup (fresh) | implemented | glade/node/src/independent/disk.rs:97-144 | `ic3-records.v1`, `root.lock`, `legacy-store.sealed` | sync | Refuses existing paths (disk.rs:172-175), so first start and restart need different provisioning files (`fresh`, node.rs:39). Unix only (disk.rs:225-252). |
| IN-024 | Verify root custody before every operation | Re-checks canonical paths, lock-file inode identity and the marker on both roots. | internal (every operation) | implemented | glade/node/src/independent/disk.rs:39-62; glade/node/src/independent/disk/paired.rs:29-34 | reads markers | sync | Several stat/read syscalls on every call. |
| IN-025 | Atomic floor replacement | Writes the floor to a temp file, fsyncs, checks identity, renames and syncs the directory, with crash-cut hooks. | internal | implemented | glade/node/src/independent/disk/floors.rs:13-90 | `replica.floor` | sync, blocking | |
| IN-026 | Fixed-capacity image slots | Reserves zero-filled twin slots at creation, writes header, digest, image and a zero tail, and checks them on read. | internal | implemented | glade/node/src/independent/disk/slots.rs:5-170 | `image.0`, `image.1` | sync | Capacity is fixed at creation (paired.rs:165-176), so total history is bounded by `image_bytes`. |
| IN-027 | Paired image/floor transaction | Writes a durable intent, then the image to the alternate slot, then the selection. An error poisons the session as `uncertain`, and active guards are kept until selection. Each image is decode-checked first (R7). | internal | implemented | glade/node/src/independent/disk/paired.rs:261-377; glade/node/src/independent/disk/paired/validation.rs:10-127 | floor envelope + slot | sync; three fsync'ed writes | The whole image is re-encoded for every transaction. Encode/decode symmetry is deferred (D4). |
| IN-028 | Observation barrier marker | Sets the `observing` marker durably before an authority interaction and clears it after persisting what was learned. It is skipped when the cut equals the durable floor's. | internal | partial | glade/node/src/independent/disk/paired.rs:69-96; glade/node/src/independent/records/authentication.rs:5-127 | floor `observing` | sync | A crash with the marker set makes every later open fail permanently (paired.rs:157-164). GRR-001. |
| IN-029 | Capacity reservation | Keeps ordinary data out of the critical region, and simulates every future frame of the single in-flight attempt plus worst-case loss expansion. | internal | implemented | glade/node/src/independent/records/reserves.rs:5-203; glade/node/src/independent/records/loss.rs:19-44 | none (computation) | sync | Each check re-runs the pure core several times (reserves.rs:113-200). |
| IN-030 | Prepare storage attempt | Validates the exact issued request and its full binding, reserves an AttemptId and footprint, and persists Reserved. | internal (core Prepare/RecoverPlan) | implemented | glade/node/src/independent/records/storage.rs:3-117 | image `recovery.attempts` | sync | Only one non-terminal attempt is allowed (reserves.rs:49-51). |
| IN-031 | Start, publish, inspect or fence attempt | At Begin, moves Reserved to Started or NonCommit; publishes Committed with the next revision; fences to NonCommit; answers Inspect. | internal (core Begin/Lookup/Fence) | implemented | glade/node/src/independent/records/storage.rs:134-331 | `recovery.attempts`, `revisions` | sync | |
| IN-032 | Verify original batch binding | Decodes batch v1 and checks owner, namespaces, charges, receipts and start precondition, plus every record's facts, the acceptance proofs and any forks. | internal | implemented | glade/node/src/independent/records/bindings.rs:5-274 | none | sync | Repeats cryptographic verification on every prepare, terminal and validate call. |
| IN-033 | Persist trusted observation | Applies ObservePolicy, keeps session custody, raises the floor's time and policy, then drains any Fence the step issued. | internal | implemented | glade/node/src/independent/records/authentication.rs:21-104 | image + floor `issuance` | sync; barrier | |
| IN-034 | Checkpoint kernel step | After each core event, writes the new state with raised effect-id, attempt and invocation floors, after the reserve checks. | internal | implemented | glade/node/src/independent/records/runtime.rs:5-72 | image + floor | sync | One full-image transaction per kernel event (Observation 3). |
| IN-035 | Explicit contract checkpoint | Re-selects an image whose kernel, inbox and obligations equal the current ones. | caller (contract) | implemented | glade/node/src/independent/records/persist.rs:19-92 | image | sync | Cannot change state, and nothing in production calls it (Observation 2). |
| IN-036 | Reserve receive guard | Before consuming peer or client bytes, records a durable Active guard bound to lease, base image, source, channel, role and bounds, and issues an owned permit. | peer round / client | partial | glade/node/src/independent/records.rs:280-336; glade/node/src/independent/records/guards.rs:3-40; glade/node/src/independent/disk/paired.rs:35-65 | floor `guards`, `guard_high_water` | sync | R2 is open: there is no lifetime-capacity check before a guard or `ready`. One Active guard at a time. |
| IN-037 | Guarded receive custody | Wraps the receive future so only the issuer can start it, and records the drain with length and digest. | peer round / client | implemented | glade/contracts/crdt-recovery-api/src/ingress.rs:17-178; glade/node/src/independent/records.rs:337-354 | none (memory) | async future; sync issue and retire | Dropping a pending receive is not evidence of a drain (ingress.rs:217-221). |
| IN-038 | Settle ingress observation | Keeps the received bytes as an observation with Missing obligations, marks the guard Settled and re-validates the inbox. | internal | implemented | glade/node/src/independent/records/persist.rs:93-168; glade/node/src/independent/records/node_ingress.rs:82-119 | image `observations`/`obligations`, floor `guards` | sync | Every retained observation is re-validated on each settle. |
| IN-039 | Abandon unstarted ingress | Retires a permit that never started as Abandoned. | internal | implemented | glade/node/src/independent/records/persist.rs:169-213 | floor `guards` | sync | |
| IN-040 | Retain ingress loss | Records a conservative loss marker (digest only), coupled to a Loss guard, for failed or undecodable receives. | internal | implemented | glade/node/src/independent/records/loss.rs:79-195 | image `permanent_loss`, floor `guards` | sync | The loss is permanent, and `complete_local` stays false from then on (guards.rs:140-155). |
| IN-041 | Discharge parked settlement | Retries an Unknown settlement up to three times and turns a certain refusal into loss. Otherwise it stays parked, so close reports Pending. | internal | implemented | glade/node/src/independent/records/node_ingress.rs:120-156; glade/node/src/independent/records/persist.rs:215-277 | as IN-038/IN-040 | sync; three attempts | R1 closure. |
| IN-042 | Legacy snapshot store port | Loads and compare-exchanges an opaque snapshot. | internal (legacy) | implemented | glade/contracts/persistence-api/src/lib.rs; glade/node/src/records_file.rs:212 | `records.json` | async trait | The independent stack does not use it. Cross-ref LN. |

## 5. replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-043 | Run exchange round | On one link: a single trusted observation, then HELLO, ready/busy, inventory, request, bundle exchange and classification. | timer (dial) / peer (accept) | implemented | glade/node/src/independent/node/exchange.rs:322-508 | via guards and observations | async; send and receive halves joined; link closed on failure | |
| IN-044 | Build own inventory | Lists native history plus proven retained peer bundles as bounded refs, numbered by `guard_high_water`. | peer round | implemented | glade/node/src/independent/records/node_exchange.rs:8-108,263-291 | reads image | sync | One page only (`pages` is 0 or 1). Everything is re-encoded on each call. |
| IN-045 | Receive peer inventory | Receives the signed header and page under an `inventory` guard, and checks manifest, counts and bounds. | peer round | implemented | glade/node/src/independent/node/exchange.rs:243-321; glade/node/src/independent/records/observations.rs:5-92 | observation retained | async receive; sync validate | |
| IN-046 | Request missing records | Computes refs missing from the own inventory and sends them as a request page; checks the peer's request against the own inventory. | peer round | partial | glade/node/src/independent/records/node_exchange.rs:320-338; glade/node/src/independent/node/exchange.rs:428-442 | `page` guard observation | async | R5 is open: rejected refs are never excluded, so a refused bundle is requested again. |
| IN-047 | Receive and offer bundle | Receives each requested bundle under a `bundle` guard, requires it in an earlier full inventory, checks receipt and facts, and offers it to the kernel. | peer round | implemented | glade/node/src/independent/node/exchange.rs:461-485; glade/node/src/independent/records/node_exchange.rs:339-414 | observation + kernel state | async receive; sync offer | |
| IN-048 | Admit peer history (pure core) | Runs Historical Verify on a received candidate, checks dependencies and quarantine, and stages accepted, candidate or security batches. | internal | implemented | glade/contracts/crdt-admission-core/src/admission.rs:53-427; glade/contracts/crdt-admission-core/src/projection.rs:13-176 | kernel state | pure | |
| IN-049 | Qualify fork evidence | Keeps a fork only when both rivals for the same slot qualify independently. | peer | implemented | glade/contracts/crdt-admission-core/src/admission.rs:429-464; glade/node/src/independent/records/bindings.rs:110-136 | kernel state | pure | |
| IN-050 | Classify obligations | Marks each expected ref Retained when native custody or proven peer custody holds it, and Missing otherwise. | internal | partial | glade/node/src/independent/records/observations.rs:96-281; glade/node/src/independent/records/node_ingress.rs:157-196 | image `obligations` | sync | R5 is open: `Rejected` and `Loss` are never produced, so a refused ref stays Missing. |
| IN-051 | Schedule exchange rounds | On every tick, dials each peer whose last successful snapshot differs from the current history digest (at most 16 tasks), and keeps one accept in flight. | timer | partial | glade/node/src/independent/node/exchange.rs:509-598 | none | async; JoinSet; stop flag | R3 is open: a failed round is retried on every tick, with backoff only for busy collisions (exchange.rs:587). The whole history is encoded on every tick. |
| IN-052 | Frontier anti-entropy (core) | Compares offered heads with accepted operations, requests missing slots and offers newer ones. | internal | implemented | glade/contracts/crdt-admission-core/src/lib.rs:53-142 | kernel state | pure | Nothing in production calls it. Records ignores `OfferMissing` and `ProjectionChanged` (runtime.rs:166). |
| IN-053 | Draft replica sync contract | Reads pages of operations after a cursor and ingests operations. | — | partial | glade/contracts/sync-api/src/lib.rs | none | async trait | Contract plus volatile fixture only; no production implementation or consumer. Overlaps IN-043. |

## 6. consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-054 | Exclusive replica ownership | Holds `flock` on both roots, raises the floor lease on every open, and binds guards to that lease. | startup | implemented | glade/node/src/independent/disk.rs:151-188; glade/node/src/independent/records.rs:232-238; glade/node/src/independent/records/guards.rs:22 | `root.lock`, floor `lease` | process lifetime | Single process on one host. Independent mode has no holder or cross-node exclusivity. |
| IN-055 | Serialize exchange and local append | `exchange_gate` admits one round or one local append at a time; others answer busy. At most one Active guard exists. | peer round / client | implemented | glade/node/src/independent/node.rs:137; glade/node/src/independent/node/exchange.rs:332-370; glade/node/src/accept.rs:345-351; glade/node/src/independent/records/guards.rs:12-18 | none (memory) | `tokio::Mutex`, `try_lock` | `exchange_active` is written but never read (node.rs:138; exchange.rs:371,405). |

## 7. resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-056 | One resource instance per process | Hosts exactly one provisioned instance per replica and process. | startup | implemented | glade/node/src/independent/records/validation.rs:17; glade/node/src/independent/node.rs:131-140 | — | — | More resources need more processes and roots. |
| IN-057 | Validate text payload | Accepts only the released `text_crdt.profile/v1` JSON insert/delete shape. | internal (Verify) | implemented | glade/node/src/independent/text_profile.rs:221-244 | none | sync, pure | Hand-written JSON scanner. A second payload profile would need code. |
| IN-058 | Structural and profile admission check (core) | Checks descriptor mode/profile literals and operation structure: scope, seq, prev, refs, bounds. | internal | implemented | glade/contracts/crdt-admission-core/src/admission.rs:21-52 | none | pure | Duplicates IN-001's literals. |
| IN-059 | Identity, descriptor and limits model | Defines owned values for instance, descriptor, identity binding, creation intent, bounds and replica limits. | — | implemented | glade/contracts/crdt-admission-data/src/lib.rs:26-58; glade/contracts/crdt-admission-data/src/production.rs:4-53; glade/contracts/crdt-admission-data/src/proofs.rs:151-199 | — | — | One flat crate also holds kernel, wire and physical types (interface inventory). |

## 8. discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-060 | Static peer routes | Reads up to 16 (node key, endpoint key, address) peers from provisioning, excluding self, with unique keys. | startup | implemented | glade/node/src/independent/node.rs:83-104 | provisioning file | process lifetime | No discovery and no runtime membership change. Holder membership is the signed policy (IN-011). Cross-ref DD. |

## 9. transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-061 | Exchange framing on `CarrierLink` | Sends and receives bounded frames with per-call deadlines; a timeout closes the link. | peer round | implemented | glade/node/src/independent/node/exchange.rs:24-46,141-151 | none | async | |
| IN-062 | Local-append framing | Sends and receives u32-LE length-prefixed frames on a raw TCP stream. | client | implemented | glade/node/src/independent/node.rs:208-238 | none | async | A third framing, alongside `peer.rs` and `CarrierLink`. |
| IN-063 | Bind channel into HELLO | Derives the TLS exporter under `glade/ic3/node-exchange/v1` and signs it into each HELLO. | peer round | implemented | glade/node/src/independent/node/exchange.rs:12,72 | none | sync | |
| IN-064 | Carrier contract | Bind/dial/accept/close an endpoint; send/recv/close a link, with remote transport id and channel binding. | internal | implemented | glade/contracts/carrier-api/src/lib.rs; glade/node/src/iroh_carrier.rs:538,820 | none | async (`PortFuture`), cancellation stated | Cross-ref CL. |

## 10. client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-065 | Local append protocol | The client sends a signed request, gets a challenge, sends a response and an unsealed Candidate bundle, and receives the Accepted bundle. | client | partial | glade/node/src/accept.rs:312-416; glade/node/src/independent/records/node_ingress.rs:197-234 | as IN-006/IN-036/IN-038 | async handler; sync session calls | Qualification dispatch only; no glial or browser path (design §1, IC-4). If admission fails after settle, the obligation stays Missing (R5). |
| IN-066 | Expose replica read cut | Combines the kernel `ReadCut` with guards, loss and obligations into `complete_local`. | internal | partial | glade/node/src/independent/records/guards.rs:87-166; glade/node/src/independent/records.rs:139-148,373-384 | reads image + floor | sync | Only the serve loop's idle console line uses it (exchange.rs:536-544). No client read or subscription surface. |
| IN-067 | Draft binding contract | Resolves a declared binding. | — | partial | glade/contracts/binding-api/src/lib.rs | none | async trait | Contract plus fixture only; no production implementation or consumer. Cross-ref CN. |
| IN-068 | Draft invocation contract | Makes a directed call with an explicit outcome. | — | partial | glade/contracts/invocation-api/src/lib.rs | none | async trait | As IN-067. |
| IN-069 | Draft subscription contract | Opens a bounded pull subscription (next/close). | — | partial | glade/contracts/subscription-api/src/lib.rs | none | async trait | As IN-067. |

## 11. serving-supplier

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-070 | Serve history to an authorized peer | Sends each peer-requested bundle from own history: native records plus proven retained peer originals. | peer round | implemented | glade/node/src/independent/node/exchange.rs:443-460; glade/node/src/independent/records/node_exchange.rs:68-108 | reads image | async send | Each request is resolved by re-encoding the whole history (exchange.rs:445-453). |

## 12. lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-071 | Read provisioning file | Decodes the closed 12-field `glade/ic3/node-qualification/v1` file: request, policy, certificates, seeds, roots, time, peers and scheduling bounds. | startup | implemented | glade/node/src/independent/node.rs:46-122 | provisioning file | sync | Only tests write it (glade/node/tests/ic3_node_start.rs:231). There is no operator provisioner. |
| IN-072 | Assemble adapters | The default assembly refuses. The configured path builds `GenuineEvidence` plus `DiskHost`. | startup | implemented | glade/node/src/independent/mod.rs:1-44; glade/node/src/independent/evidence.rs; glade/node/src/independent/recovery.rs; glade/node/src/assembly.rs:314-331 | none | sync | `DiskHost` takes its evidence on the first open; a failed open leaves the host unusable (records.rs:184). |
| IN-073 | Genesis of fresh replica | Requires this node to be an allowed admitting node, then writes the empty kernel state and a floor at lease 1. | startup (fresh) | implemented | glade/node/src/independent/records/genesis.rs:28-144; glade/node/src/independent/records.rs:186-201 | image.0 + floor | sync | |
| IN-074 | Open replica service | Opens or provisions the disk session, requires a Validated load and replays the inbox before serving. | startup | implemented | glade/node/src/independent/node.rs:141-190; glade/node/src/lifecycle.rs:342-358 | as IN-075 | sync, inside an async lifecycle acquire | |
| IN-075 | Close replica | Refuses to close while any permit, parked settlement, marker, pending intent, Active guard, query, plan or non-terminal attempt remains. | shutdown | implemented | glade/node/src/independent/records.rs:51-84; glade/node/src/independent/node.rs:191-205; glade/node/src/lifecycle.rs:422-425 | none | sync | Pending is surfaced as an I/O error at release. |
| IN-076 | Stop exchange service | Sets the stop flag, closes every owned link and joins all round tasks. | shutdown | implemented | glade/node/src/independent/node/exchange.rs:596-630 | none | async; JoinSet drained | R4 closure for dials that complete after stop. |
| IN-077 | Lifetime budgets | Guard history, inbox items and bytes, obligations and sessions are finite and never compacted. Exhaustion refuses. | internal | partial | glade/node/src/independent/records/guards.rs:9-11; glade/node/src/independent/auth/operations.rs:119-121; glade/node/src/independent/records/observations.rs:317-319 | floor + image | — | R2 is open. No GC or compaction (owner D2: IC-4). The remediation plan estimates exhaustion after about a dozen edited rounds. |
| IN-078 | Draft resource lifecycle contract | Reports phase and performs shutdown with a report. | — | partial | glade/contracts/lifecycle-api/src/lib.rs | none | async trait | Contract plus fixture only; not used by the independent stack. |
| IN-079 | Wall-clock port | Provides one shared epoch-millisecond source. | internal | implemented | glade/contracts/clock-api/src/lib.rs; glade/node/src/assembly/providers.rs:33 | none | sync | Not used by the independent stack, whose time is the frozen `TrustedCut` (IN-007). |

## 13. observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-080 | Console status lines | Prints `independent ready`, `local receive N`, `local committed`, `exchanged N` and refusal lines. | internal | implemented | glade/node/src/lifecycle.rs:349-351; glade/node/src/accept.rs:374-376,408-411; glade/node/src/independent/node/exchange.rs:425-433,505,589 | none | — | Text only, with no metrics. Tests use these strings as their oracle. |
| IN-081 | Idle completeness report | When every peer is synced to the current digest, runs load plus reconstruct and prints `idle <digest> complete=<bool>`. | timer | implemented | glade/node/src/independent/node/exchange.rs:536-544 | reads image | sync, inside the async loop | Triggers a full validation (Observation 4). |

## 14. recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-082 | Open existing replica | Checks the floor digest, owner and namespaces. Completes or records as unmaterialized any pending pair intent, refuses a stranded marker, then raises the lease. | startup | partial | glade/node/src/independent/records.rs:167-259; glade/node/src/independent/disk/paired.rs:146-245 | floor + slots | sync | A stranded `observing` marker means Unavailable forever (GRR-001). The trusted `expected_floor` is read from the floor root itself (records.rs:176). |
| IN-083 | Validate full image | Checks sessions, loss, guards, observations, kernel state and reserves, re-verifies every batch cryptographically, and replays committed batches through `step`. | startup, `load`, `recover`, `reconstruct_cut` | implemented | glade/node/src/independent/records/genesis.rs:145-208; glade/node/src/independent/records/validation.rs:4-364 | reads image + floor | sync | Cost grows with history and is paid many times per open (Observation 4). |
| IN-084 | Restore provider custody | Reloads signed session custody and the observed policy/time floors into the provider. | startup | implemented | glade/node/src/independent/auth/custody.rs:8-72; glade/node/src/independent/records.rs:241-247 | reads image `sessions`, floor `issuance` | sync | Records assigns provider fields directly. |
| IN-085 | Reattach retained host requests | Rebases counters from floors, marks recovery incomplete when intents are unmaterialized, refreshes the observation, then re-resolves outstanding storage invocations and resumes. | startup | implemented | glade/node/src/independent/records/runtime.rs:176-275 | image + floor | sync | |
| IN-086 | Re-drive retained evidence queries | Rebuilds `authorized` and `sealable` from signed custody for each retained query, then re-verifies or re-seals it. | startup | implemented | glade/node/src/independent/records/evidence_recovery.rs:4-81 | image | sync; barrier per query | Reaches into provider maps (Observation 1). |
| IN-087 | Replay settled remote inbox | Re-offers bundles that are settled but not yet retained, provided they appear in an earlier full inventory, then re-classifies. | startup | partial | glade/node/src/independent/records/node_exchange.rs:113-181 | image | sync | R5 part: a refused re-offer leaves the obligation Missing and does not block startup. |
| IN-088 | Kernel resume recovery | Re-issues RecoverPlan for preparing plans and Inspect for non-terminal attempts. | internal | implemented | glade/contracts/crdt-admission-core/src/lifecycle.rs:127-168; glade/contracts/crdt-admission-core/src/lib.rs:36-45 | kernel state | pure | |
| IN-089 | Reconstruction request and cut | Builds a manifest-bound reconstruction request and refuses mismatched generation, watermark or manifest. | caller (contract) | implemented | glade/node/src/independent/records.rs:139-148; glade/node/src/independent/records/guards.rs:87-166 | reads image + floor | sync | No repair, reseed or reset path exists for a replica that will not open. |

## 15. admin-control-plane

No functions in IN scope. The independent stack has no console, admin RPC or control-plane surface; operator input is the provisioning file (IN-071).

## 16. dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IN-090 | Crash-cut injection | Typed cut points for floor, slot and pair writes, plus a per-session observer hook. | test | implemented | glade/node/src/independent/disk/floors.rs:3-12; glade/node/src/independent/disk/slots.rs:12-19; glade/node/src/independent/disk/paired.rs:7-15; glade/node/src/independent/records.rs:39-40 | — | — | The hook is in production code (boxed `FnMut`; no-op by default). |
| IN-091 | Actual-binary witnesses | Spawns the freshly built glade-node and avoids the desk ports. | test | implemented | glade/node/src/independent/test_support/actual_binary.rs | temp roots | — | |
| IN-092 | Contract conformance kits | Feature-gated conformance suites, and a bounded development storage-attempt host. | test | implemented | glade/contracts/*/src/lib.rs (`conformance`); glade/contracts/crdt-storage-attempt-api/tests/support/mod.rs | — | — | |
| IN-093 | Text admission trace | An example that drives the core over the released text rows. | dev | implemented | glade/contracts/crdt-admission-core/examples/text_admission_trace.rs | — | — | |
| IN-094 | Architecture and source-boundary gates | Checks per-crate roles, dependencies and trait-method lists, plus source-boundary tests. | dev | implemented | glade/contracts/architecture-policy.json; glade/contracts/check.sh; glade/contracts/*/tests/source_boundaries.rs | — | — | The checker comes from the sibling `glade-discover` (contracts/README.md). |

## Production LOC

These are approximate non-blank lines at Glade `264884a`. Tests, inline
`#[cfg(test)]` modules, feature-gated `conformance` kits and examples are excluded.
Doc comments are included.

**`glade/node/src/independent`: about 7,460 lines.** Tests add about 7,630 lines in
separate files and about 580 inline.

| Directory | LOC | Largest files |
| --- | --- | --- |
| top level: `mod`, `evidence`, `recovery`, `namespace`, `text_profile` | 548 | `text_profile.rs` 244, `namespace.rs` 146 |
| `auth/` | 712 | `operations.rs` 453, `provider.rs` 181 |
| `disk.rs` + `disk/` | 1,160 | `paired.rs` 375, `disk.rs` 249 |
| `records.rs` + `records/` | 4,173 | `records.rs` 444, `observations.rs` 418, `node_exchange.rs` 414, `validation.rs` 364, `bindings.rs` 353 |
| `node.rs` + `node/` | 863 | `exchange.rs` 628 |

**`glade/contracts`: about 6,440 lines.** Conformance kits add about 1,075 lines,
and tests and examples about 12,000.

| Crate group | LOC | Crates |
| --- | --- | --- |
| CRDT family | 5,581 | admission-core 1,838; recovery-codec 2,424; admission-data 800; storage-attempt-api 263; recovery-api 229; evidence-api 27 |
| Assembly ports | 429 | carrier 174, signer 105, grant 91, clock 59 |
| Draft application contracts | 433 | subscription 110, sync 73, invocation 68, persistence 62, lifecycle 61, binding 59 |

The two groups together are about 13,900 lines. Records and disk make up about 5.3k
of that, and core, data and codec about 5.1k.

## Interface inventory

| Interface | Kind | Where | Verdict | Reason |
| --- | --- | --- | --- | --- |
| `EvidencePort` (`verify`, `seal`, `observe`) | trait | glade/contracts/crdt-evidence-api/src/lib.rs:19-27 | friction | Sync `&mut`. It joins a pure historical verifier with stateful session custody, and that custody is hidden in the implementation and mutated by Records. Records also bypasses the trait through concrete `GenuineEvidence` methods. |
| `PolicyClock::current` → `TrustedCut` | node-local trait | glade/node/src/independent/auth/provider.rs:8-16 | friction | Injecting a trusted source is the right seam. But the trait is sync, and its only production implementation is a frozen cut; it does not reuse `ClockPort`. |
| `GenuineEvidence` concrete API (`issue_challenge`, `authenticate`, `register_certificate`, `session_custody`, `source_mut`, `pub(crate)` fields) | struct API | glade/node/src/independent/auth/{provider,operations,custody}.rs | friction | Mutable state is shared with Records through fields; see the custody map in GladeEvidenceProviderClassification. |
| `ReplicaRecoveryHost` / `ReplicaRecoverySession` | trait | glade/contracts/crdt-recovery-api/src/lib.rs:23-52 | friction | It is a supertrait of `StorageAttemptSession`, so `close` is duplicated. It is sync `&mut`. `checkpoint` and `record_observation` cannot change state. The node actually works through concrete `DiskSession` `pub(crate)` methods. |
| `IngressAuthority` / `IngressPermit` / `GuardedReceive` | concrete capability types | glade/contracts/crdt-recovery-api/src/ingress.rs | fits | An owned, issuer-only, drain-evidenced receive is a good cancellation primitive. Placement is a minor friction: concrete `std::Mutex` code sits in a contract crate. |
| `StorageAttemptHost` / `StorageAttemptSession` | trait | glade/contracts/crdt-storage-attempt-api/src/lib.rs:251-267 | friction | It fits as the core's request/reply callback protocol. But the crate also owns the base vocabulary for the whole family (`Bytes`, `Digest`, `Instance`, `Fault`, times). The node implementation mostly calls itself from `drain`. |
| `crdt-admission-core::step(&State, Event) -> Transition` | pure function | glade/contracts/crdt-admission-core/src/lib.rs:13-58 | fits | A deterministic functional core with explicit effects, which is the target shape. Friction points: it clones the full `State` per event, hardcodes text-profile literals, and owns the batch encoder while the decoder lives in the codec. |
| `crdt-admission-data` owned values | data crate | glade/contracts/crdt-admission-data/src/{lib,production,proofs}.rs | friction | One flat namespace mixes kernel state, wire DTOs (`TransferBundle`, `Inventory`, `ExchangeHello`), physical floor types (`ReplicaFloor`, `FloorIntent`, `Selection`) and proof bodies. It re-exports storage-attempt-api. `OriginCustody` and `IssuanceFloor.origins` are always empty. |
| `crdt-recovery-codec` (`encode`/`decode`, `encode_profile`/`decode_profile`, `decode_batch`, `ProofBody`/`decode_signed_body`, `DecodeBudget`) | codec | glade/contracts/crdt-recovery-codec/src/{lib,profile,proofs,batch,bounds}.rs | fits | Bounded canonical decoding that fails closed. Friction: three formats (recovery envelope, profile map, batch v1), encode/decode asymmetry (D4), and private node types that implement `Canonical` (disk/metadata.rs). |
| Proof bodies and signature domains | data + constants | glade/contracts/crdt-admission-data/src/proofs.rs:3-10,151-152 | fits | Typed, versioned bodies. Two domain pairs are shared and kept apart only by the CONTEXT tag. |
| IC-3 exchange wire protocol (HELLO ×3 roles, `InventoryHeaderBody` + `InventoryPage`, `TransferBundle` frames) | wire | glade/node/src/independent/node/exchange.rs; glade/node/src/independent/records/node_exchange.rs | friction | Role strings, a single page, implicit sequencing, no version negotiation beyond identity equality, and an inventory number tied to the local `guard_high_water`. |
| Local append wire protocol (u32-LE frames: request, challenge, response, bundle, accepted) | wire | glade/node/src/accept.rs:312-416; glade/node/src/independent/node.rs:208-238 | friction | Ad hoc framing, qualification-only dispatch, and the client must assemble a full `TransferBundle` with evidence. |
| Provisioning file `glade/ic3/node-qualification/v1` | file format | glade/node/src/independent/node.rs:15,46-122 | friction | Carries raw node and endpoint seeds, a fixed policy and time, and static peers. First start and restart need different files. Only tests write it. |
| Physical disk format (`ic3-records.v1`, `root.lock`, `image.{0,1}`, `replica.floor` / `Ic3DiskFloor/v2`) | on-disk | glade/node/src/independent/disk.rs; glade/node/src/independent/disk/{slots,metadata,paired}.rs | friction | The crash-consistency semantics are explicit and tested. But each transaction rewrites the whole image with a fixed capacity, and the format is Unix only. |
| `DiskHost` / `DiskSession` concrete Records API (`submit_local`, `issue_challenge`, `authenticate`, `node_*`, `local_*`, `retain_*`, `retry_ingress`) | struct API | glade/node/src/independent/records.rs; glade/node/src/independent/records/{node_exchange,node_ingress}.rs | friction | This is the real module boundary, and it is not a contract. The host is single-shot (it takes its evidence on open), and `observe_cut` is a test hook carried in production. |
| `ConfiguredIndependentAdapters` / `NodeAssembly::independent_configured` | assembly | glade/node/src/independent/mod.rs:30-44; glade/node/src/assembly.rs:321-331 | friction | Generic over `P` and builds a concrete `DiskHost`. The refusing scaffold (`IndependentAdapters`) runs alongside it. |
| `CarrierPort` / `CarrierLink` | trait | glade/contracts/carrier-api/src/lib.rs | fits | Async, dyn-safe, with explicit close, cancellation, bounds, transport identity and channel binding. The IC-3 rounds already use it. |
| `ClockPort` | trait | glade/contracts/clock-api/src/lib.rs | fits | Small and sufficient; the independent stack should use it instead of a frozen cut. |
| `GrantPort` | trait | glade/contracts/grant-api/src/lib.rs | friction | A string verb/share decision over the legacy fold; independent authorization is signed policy, so the two do not meet. |
| `SignerPort` | trait | glade/contracts/signer-api/src/lib.rs | friction | It has three fixed legacy purposes. IC-3 signs with the raw seed under its eight domains instead. |
| `SnapshotStore` | trait | glade/contracts/persistence-api/src/lib.rs | unknown | An opaque-snapshot CAS. The independent stack uses its own paired store. |
| `BindingResolver`, `Invoker`, `Subscriber`/`Subscription`, `ReplicaSync`, `ManagedResource` | traits | glade/contracts/{binding,invocation,subscription,sync,lifecycle}-api/src/lib.rs | unknown | Draft async contracts with volatile fixtures and no production consumer. `ReplicaSync` overlaps the IC-3 exchange. |

## Observations

1. **Hidden provider state, coupled in both directions.** Records mutates
   `GenuineEvidence` fields directly: `authorized`, `sealable`, `observed_*` and
   `sessions`.
   - Sites: evidence_recovery.rs:22-48, runtime.rs:80-96, records.rs:241-247.
   - `DiskSession` holds the concrete provider type (records.rs:33).
   - The provider cannot be replaced, and its custody cannot be reasoned about
     separately.
2. **The contract surface is not the real seam.** The serve loop and the local-append
   handler call concrete `pub(crate)` `DiskSession` methods.
   - Call sites: exchange.rs:76-485, accept.rs:330-407. Examples: `node_hello`,
     `node_offer`, `local_request`, `settle_node_input`, `submit_local`.
   - `ReplicaRecoverySession::checkpoint` and `record_observation` can only
     re-select an identical kernel (persist.rs:19-39,73-92, 237-277).
   - `StorageAttemptSession` is driven mostly by the session's own `drain`
     (runtime.rs:148-157).
3. **Blocking durable I/O in async code.** Every session call holds a
   `std::sync::Mutex` and performs fsyncs on a tokio task (exchange.rs:17-23,
   accept.rs:330-338).
   - Each kernel event is a full-image encode plus three fsync'ed writes
     (runtime.rs:57-72; paired.rs:261-369).
   - A local append crosses many such events.
4. **Work grows with history on every operation.**
   - `genesis::validate` re-verifies every retained batch's signatures and replays
     the kernel (validation.rs:44-327). It runs in `load`, `recover` and
     `reconstruct_cut`, and several times per open (records.rs:226-241;
     runtime.rs:178,274; evidence_recovery.rs:6).
   - Each settle re-classifies the whole inbox (persist.rs:139-144).
   - The serve loop re-encodes the history on every tick (exchange.rs:534).
   - `step` clones `State` (crdt-admission-core/src/lib.rs:14).
5. **A replica has a finite lifetime.** Guards, observations, obligations, sessions
   and `permanent_loss` are never removed; the source has no removal site for any of
   them.
   - Capacity refusals: guards.rs:9-11, operations.rs:119-121,
     observations.rs:317-319.
   - The image has a fixed capacity (paired.rs:165-176).
   - R2 (no pre-check) is open. The remediation plan notes quadratic obligation
     growth.
6. **Ambient and frozen inputs block deterministic simulation and real operation.**
   - Time and policy come from a fixed provisioned `CurrentSource`
     (node.rs:123-130), so the policy-chain advance logic (operations.rs:100-113)
     never runs in production.
   - `random_seed` is called inside Records and the handlers
     (node_exchange.rs:308; exchange.rs:73; accept.rs:327-329).
7. **Key custody is raw seeds.** The node and endpoint seeds sit in the provisioning
   file and in memory (node.rs:34-35,81-82; provider.rs:21). Signing calls
   `signing::sign_in` directly (namespace.rs:11-24) and bypasses `SignerPort`
   (signer-api lib.rs:20-27).
8. **Representation knowledge is split and duplicated.**
   - The batch v1 encoder is in the core (encoder.rs:182) and its decoder in the
     codec (batch.rs:14).
   - Profile literals appear in both the core (admission.rs:21-27) and the node
     (namespace.rs:80-141).
   - The base types (`Bytes`, `Fault`, `Instance`) belong to storage-attempt-api and
     are re-exported through data, codec and node (admission-data lib.rs:4; codec
     lib.rs:2).
   - Physical floor types live both in data (production.rs:93-123) and privately in
     the node (disk/metadata.rs).
9. **Lifecycle gaps at open.**
   - A crash that leaves the `observing` marker set refuses every later open
     (paired.rs:157-164; GRR-001).
   - A failed open consumes `DiskHost`'s evidence (records.rs:184).
   - First start and restart need different provisioning files (disk.rs:172-175).
   - There is no repair, reseed or reset path.
10. **Dead or never-produced state.**
    - `exchange_active` is written and never read (node.rs:138; exchange.rs:371,405).
    - `Classification::Rejected` and `Loss` are never produced (R5).
    - `image.origins` and `IssuanceFloor.origins` are always empty
      (genesis.rs:89,135,169).
    - Core `ObserveFrontier`, `OfferMissing` and `ProjectionChanged` are unused in
      production (runtime.rs:166).
