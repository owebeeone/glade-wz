# Survey LN: the Glade node outside the independent CRDT stack

Surveyor area: everything under `glade/node/src` except `glade/node/src/independent/**`
(surveyed as IN), plus `glade/node/Cargo.toml`, `glade/node/check.sh`,
`glade/node/architecture-policy.json`, `glade/node/arch002-fixture.sh` and
`glade/node/ir`. Read-only: no build, test, git or GWZ command was run, and the
owner's desk was not touched. Where this code calls into the independent stack, the
row points at the IN survey.

Paths below are relative to the `glade` repository (`glade/node/...`). Tests cited
as evidence are the inline `#[cfg(test)]` modules of the named file, `src/mesh/tests/`,
or `glade/node/tests/`.

## identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-001 | Node identity key | Load `node.key` (32-byte Ed25519 seed) or mint it 0600 from OS randomness; the node id is the hex public key. | startup | implemented | glade/node/src/sysdir.rs:316-319,394-413,486-491; glade/node/src/peer.rs:73-93 | `<instance>/node.key` | sync, inside boot | Seed held in memory by `Boot` and `NodeIdentity` (sysdir.rs:182-184). New key file is not fsynced (sysdir.rs:522-530). Replacing the key is identity loss, never forgery (sysdir.rs:486-488). |
| LN-002 | Endpoint (transport) key | Load or mint `endpoint.key`, a second Ed25519 seed whose public key is the iroh endpoint id. | startup | implemented | glade/node/src/sysdir.rs:318; glade/node/src/transport.rs:25-55 | `<instance>/endpoint.key` | sync, inside boot | Kept apart from `node.key` so node identity survives transport-key replacement (sysdir.rs:39-42). |
| LN-003 | Bind endpoint key to node | At boot append a signed `NodeTransportBinding` for the current endpoint key and a `NodeTransportRevocation` for every other key the node had bound; refuse the boot if the current key is revoked. | startup | implemented | glade/node/src/transport.rs:413-446; glade/node/src/sysdir.rs:369-375 | records.json `dir.transport-bindings`, `dir.transport-revocations` | sync | Record carries its own signature domain besides the envelope's (transport.rs:88-123; signing.rs:31-36). A clock at or below 0 mints no binding (transport.rs:430). |
| LN-004 | Transport-binding fold | Fold binding and revocation records (registry's or served store's `home`) into Live / NotYet / Revoked / Unbound per (endpoint, node) at the reader's clock. | internal | implemented | glade/node/src/transport.rs:128-270,448-478 | reads records | sync, pure | Revocation wins for good; records that do not prove themselves are counted in `ignored` (transport.rs:152-153,181-184). |
| LN-005 | Peer door | Admit an inbound endpoint key at the QUIC handshake, and a node at HELLO, only if a live binding names the pair or the operator configured the key (first contact); report refusals. | peer | implemented | glade/node/src/transport.rs:302-393; glade/node/src/iroh_carrier.rs:147-177; glade/node/src/peer.rs:187-198 | reads served store `home` (fold loaded at `enable_mesh`, mesh/link.rs:38-40) | sync check inside the async accept hook | Reads the wall clock directly (`now_ms()`, transport.rs:368,374), not `ClockPort`. The `Door` also carries the mesh's report and status sinks (transport.rs:308-313): two concerns in one type. |
| LN-006 | Close revoked link | When a newly landed revocation names the endpoint key a live link rides, end that link. | internal (peer record ingest) | implemented | glade/node/src/mesh/home.rs:336-341,353-363; glade/node/src/transport.rs:358-363 | none | async, under the cut | Covers links whose HELLO preceded the revocation (mesh/home.rs:353-356). |
| LN-007 | Peer HELLO authentication | First frame each way on a carrier link: `NodeHello` / `NodeWelcome` signed over {protocol 4, role, node id, both endpoint ids, TLS-exporter bytes}, verified within 10 s, then the door's binding check. | peer (dial, accept) | implemented | glade/node/src/peer.rs:39-45,104-185,200-363 | none | async; `HELLO_WITHIN` 10 s (peer.rs:206-209) | The node id is the key, so first contact needs no lookup (peer.rs:158-160). One global protocol number, no negotiation: a mismatch fails the connect (peer.rs:39-45,174-176). |
| LN-008 | Known-node set (D9) | Take a peer's `home` records only from this node or from nodes whose HELLO verified during this run; defer others to the next pull. | internal | implemented | glade/node/src/signing.rs:115-140; glade/node/src/mesh/link.rs:137-140; glade/node/src/mesh/home.rs:89-158 | none (in memory, per run) | sync | Not persisted: after a restart, records of nodes not yet linked are deferred (signing.rs:126-131; mesh/home.rs:89-95). |
| LN-009 | Client principal binding | A client `Hello` naming a principal binds the session to it on the client's word; node-id-shaped names bind nothing; an unknown principal auto-appends a `PrincipalRecord`. | client | partial | glade/node/src/server.rs:321-348; glade/node/src/claims.rs:378-418; glade/node/src/grants.rs:52-58 | records.json and served store `dir.principals` | async; binding is session-scoped (server.rs:442-443) | No client authentication; `Hello.protocol` and `Hello.capability` are ignored (server.rs:321-348). Any client can grow the signed directory, which is then pushed to every peer (claims.rs:397-404,506-516). |
| LN-010 | Identity print commands | `glade-node endpoint-id --name N` or `node-id --name N` prints the endpoint or node id, minting the key under the instance lock if absent; starts no node. | operator | implemented | glade/node/src/endpoint_id.rs:36-93; glade/node/src/bin/glade-node.rs:250-262 | `<instance>/endpoint.key` or `node.key` | sync one-shot | Tests: glade/node/tests/endpoint_id.rs. |

## authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-011 | Grant fold | Fold this node's own `dir.grants` / `dir.revocations` into a `Policy` (verb union per (principal, share), revocation wins); none if a policy record was quarantined at load. | internal (adoption) | implemented | glade/node/src/registry.rs:475-501; glade/node/src/grants.rs:60-93 | reads the registry (records.json) | sync | Peers' grants never enter it: only the local registry counts (grants.rs:6-10). |
| LN-012 | Grant check port | `PolicyView` answers `GrantPort::check(holder, verb, share)`: node holders by hex id, principals by name, `p.*` patterns, `Unavailable` (fail closed) with no fold. | internal | implemented | glade/node/src/grants.rs:95-161 | none | sync, `RwLock`; must not block (grants.rs:11-14) | Verbs: `read.subscribe`, `write.append`, an exchange's glade id (grants.rs:18-24,33-39). A generation counter exists (grants.rs:141-147); decisions carry no evidence or expiry. |
| LN-013 | Peer read check | A peer's forwarded subscribe to a non-`home` share is served only if the fold grants its node `read.subscribe`; otherwise refused (R6 frames) and ended. | peer | implemented | glade/node/src/mesh/serve.rs:73-120 | none | async, under the cut | `home` is always exempt (mesh/serve.rs:110). Tests: src/mesh/tests/grants.rs. |
| LN-014 | Write grant check | A forwarded write needs `write.append` on the forwarding node's id at the claim holder; a client write needs it on the session principal only while client grants are enforced. | peer, client | implemented | glade/node/src/accept.rs:105-110,219-242 | none | async | Unchecked client sessions write as before (accept.rs:240). |
| LN-015 | Peer exchange grant check | A forwarded exchange on a non-`home` share is answered only if the fold grants the node the exchange's glade id as a verb. | peer | implemented | glade/node/src/exchange.rs:412-444 | none | async | Client exchanges are never checked (server.rs:119-125). |
| LN-016 | Client grant enforcement switch | `--enforce-client-grants` makes client subscribes and writes on non-`home` shares require a grant held by the bound principal. | operator (startup), client | partial | glade/node/src/server.rs:119-128,250-267,388-403; glade/node/src/bin/glade-node.rs:452-455; glade/node/src/lifecycle.rs:372-375 | none | sync flag (`AtomicBool`) | Off by default; the principal is unauthenticated (LN-009); exchanges unchecked. |
| LN-017 | Re-check on fold change | Replacing the grant fold re-checks every admitted subscription under the cut; a refused peer or client zone gets a lone `Error` and leaves; revocation is forward-only. | internal | partial | glade/node/src/server.rs:181-248 | none | async, holds the cut | Production replaces the fold only at adoption (claims.rs:265); runtime grant-change routes are "neither built" (claims.rs:559-563). |
| LN-018 | Seed and revoke from app files | Compile app-file `seed` lines to `CapabilityGrant` and `revoke` lines to `CapabilityRevocation` records under the node's chain, diffed. | operator (startup) | implemented | glade/node/src/appdecl.rs:467-517,809-842 | records.json `dir.grants`, `dir.revocations` | sync | The only grant-management path: a change needs edited files and a restart (claims.rs:559-563). Odd spellings warn but register (appdecl.rs:197-244). |
| LN-019 | Home and stream write refusal | Refuse any client op on the `home` share (H-R3) and any `stream`-shaped op before keeping it. | client | implemented | glade/node/src/accept.rs:91-104,269-284 | none | async | |
| LN-020 | Browser origin check | Refuse a WebSocket upgrade whose `Origin` is not a loopback http(s) origin (403); no `Origin` means a non-browser client. | client | implemented | glade/node/src/ws.rs:98-175 | none | async | With the 127.0.0.1-only bind (bin/glade-node.rs:503; lifecycle.rs:447-454) this is the only default client admission control. |
| LN-021 | Local overlay check | Verify `local.json` (a `SignedRecord` under the node key) at boot; on failure discard to fail-closed defaults with a line. | startup | partial | glade/node/src/overlay.rs:1-88; glade/node/src/sysdir.rs:330-333 | reads `<instance>/local.json` | sync | This build knows no assertion and nothing writes the file (overlay.rs:11-13). |

## key-custody

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-022 | Purpose-tagged signing | Sign and strictly verify Ed25519 over a purpose tag (`peer-hello`, `origin-op`, `local-overlay`, `transport-binding`, `transport-revocation`) followed by the message. | internal | implemented | glade/node/src/signing.rs:19-94 | none | sync | `verify_strict` (signing.rs:63-94). Free functions are called directly by peer, envelope and transport code, bypassing `SignerPort` (envelope.rs:73-77; transport.rs:101-123; peer.rs:89-92). |
| LN-023 | Signer port adapter | `NodeSigner` implements `SignerPort` over the node key, verifying only for known nodes (else `Unavailable`) and refusing both ways without a key. | internal | partial | glade/node/src/signing.rs:96-165; glade/node/src/assembly/providers.rs:355-378 | none | sync | Bound in the Shaku module but no production consumer resolves it (providers.rs:364-366); the mesh builds its own instance (mesh/link.rs:52). |
| LN-024 | Seal and verify home records | Every `home` op the registry appends carries a `SignedRecord` envelope signed by its origin over the op's fields; every `home` ingest checks form, prev, stream, kind, origin and signature. | internal | implemented | glade/node/src/envelope.rs:70-91,213-244; glade/node/src/registry.rs:647-685; glade/node/src/store.rs:600-612 | records.json, served store `home` journals | sync | The per-stream field table is hand-copied from the IR (envelope.rs:252-277 vs node/ir/sysdata.taut.py). |
| LN-025 | Key file custody | Refuse key files that are group/world-accessible or not 32 bytes; create new ones 0600. | startup | implemented | glade/node/src/sysdir.rs:394-413,500-563 | `node.key`, `endpoint.key` | sync | No fsync on create; no mode check off Unix (sysdir.rs:544-563). |
| LN-026 | Recovery key commitment | Mint a recovery key, write its secret only to an operator path outside GLADE_HOME (0600, synced) and commit its public half on `dir.recovery-keys`, via `recovery` on a stopped instance or `--recovery-out` at first boot. | operator | partial | glade/node/src/recovery.rs:58-206; glade/node/src/sysdir.rs:357-368; glade/node/src/bin/glade-node.rs:243-249 | operator's out file; records.json `dir.recovery-keys` | sync one-shot | Nothing reads the key: rotation is "Plan Step 5.1's gap" (recovery.rs:5-6). Each start warns while none is committed (recovery.rs:215-232). |

## storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-027 | Served op store | Per-chain `(share, glade_id, key, origin)` append log, persisted as per-(share, origin) journals of length-prefixed `Op` CBOR, held whole in memory. | internal | implemented | glade/node/src/store.rs:136-164,285-352,709-719 | `<store>/<hex share>/<hex origin>.log` | sync file I/O run from async tasks under one tokio `Mutex` for all shares (server.rs:38; accept.rs:153) | Appends are not fsynced (store.rs:713-719) though ops are answered `Ok` (accept.rs:157). |
| LN-028 | Chain-verified append | On append: same-hash repeat is `Duplicate`, below retained is `BelowRetained`, a seq gap or `prev` mismatch is refused, a different op at a held seq is equivocation. | client, peer, internal | implemented | glade/node/src/store.rs:285-352,638-666 | same | sync | An absent `prev` is accepted unverified off `home` (store.rs:290-293). |
| LN-029 | Equivocation proofs | Persist each fork or checkpoint rewrite as a pair of ops and replay them at open. | internal | implemented | glade/node/src/store.rs:54-70,405-417,668-707 | `<store>/proofs/equivocations.log` | sync | Recorded and returned, but nothing ships or acts on them (store.rs:405-417; peer.rs:393-395). |
| LN-030 | records.json snapshot file | Persist the registry snapshot as canonical CBOR with a revision: compare-and-swap under `records.json.lock`, temp file, fsync, rename, directory sync. | internal | implemented | glade/node/src/records_file.rs:92-201,243-431; glade/node/src/registry.rs:197-288 | `<instance>/records.json`, `.json.lock`, `.json.tmp` | sync | Also implements the async `SnapshotStore` port (records_file.rs:203-241), used only by tests (tests/durable). The whole file is rewritten on every change (registry.rs:748). |
| LN-031 | Durable acceptance (SP-L1) | Apply a registry change to a staged clone, save it, and only then make it the fold; refused or unsaved changes leave nothing. | internal | implemented | glade/node/src/registry.rs:728-751; glade/node/src/claims.rs:165-176 | records.json | sync, under the directory's tokio `Mutex` (claims.rs:155-157) | Clones the whole registry per change (registry.rs:735-737). |
| LN-032 | Directory registry | In-memory op set of this node's `home` records with per-(stream, origin) tips and a checkpoint register; sealed appends as the node. | internal | implemented | glade/node/src/registry.rs:366-752 | records.json | sync | The node's own chain authority; peers' records go only to the served store (grants.rs:6-10), so the directory exists twice (LN-027). |
| LN-033 | Claims checkpoint compaction | On a renewal tick once 1,000 own claims are superseded, re-append live claims, append a signed `ChainCheckpoint`, and drop everything at or below its base. | timer | implemented | glade/node/src/checkpoint.rs:152-261; glade/node/src/claims.rs:464-496 | records.json; served store journal rewrite | sync, inside the renewal | Only `dir.claims` compacts (checkpoint.rs:38-41). |
| LN-034 | Checkpoint floors on ingest | Place checkpoints (newest per origin and stream), treat ops at or below a floor as covered and a different op at the base as a fork, in registry and served store; rewrite the origin's journal. | peer, internal | implemented | glade/node/src/checkpoint.rs:26-150; glade/node/src/registry.rs:570-608; glade/node/src/store.rs:354-374,529-598 | records.json; `home` journals (`.rewrite` temp) | sync | Shared pure rules, applied by two separate implementations (registry and store). |

## replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-035 | Client resume gap | On subscribe, send the zone's ops above the heads the client announced in `Hello` or already holds, per origin. | client | implemented | glade/node/src/session.rs:21-36; glade/node/src/server.rs:321-331,384-418; glade/node/src/accept.rs:31-44 | reads the store | async, under the cut | Announced heads are taken on the client's word (server.rs:322-323). |
| LN-036 | Local fan-out | After each append, queue the op to every session subscribed to its zone except the origin, holding the cut so each subscriber sees each op once, after its ack. | internal | implemented | glade/node/src/accept.rs:144-187; glade/node/src/router.rs:1-66; glade/node/src/mesh/home.rs:322-351; glade/node/src/server.rs:39-44 | none | async; per-session unbounded queues (server.rs:272) | The two-lane priority `OutQueue` exists but has no production caller (router.rs:68-96). |
| LN-037 | Connect-time home anti-entropy | After HELLO each end pulls the other's `home` gap on a conversation (send heads, ingest `Ops` until END), checkpoints first. | peer link | implemented | glade/node/src/mesh/link.rs:124-180; glade/node/src/mesh/home.rs:52-87; glade/node/src/mesh/serve.rs:189-237; glade/node/src/session.rs:38-45 | served store `home` journals | async, link-owned tasks | Scoped to `home` only; app shares move by interest (mesh.rs:14-18). Rejected chains are reported (mesh/home.rs:160-187) but not re-fetched from another peer, as `SyncOutcome` says a caller should (peer.rs:384-388). |
| LN-038 | Push minted home records | After each own directory write, send the new ops to every live link on a one-frame conversation; receivers ingest, never re-push. | internal | implemented | glade/node/src/mesh/home.rs:21-50; glade/node/src/claims.rs:498-516 | receiver's served store | async, queue-only | Best effort; transitive gossip deferred (mesh/home.rs:24-25). |
| LN-039 | Gap-triggered pull | When a pushed record is refused as a gap, pull the pusher's `home` share at once, one pull per pusher, repeating while chains stay short. | peer | implemented | glade/node/src/mesh/home.rs:189-320; glade/node/src/mesh.rs:176-214; glade/node/src/mesh/serve.rs:48-67 | served store | async task `GapPull` | |
| LN-040 | Seed served replica | Land the registry snapshot's ops in the served store so `home` is served as an ordinary share. | startup (adoption) | implemented | glade/node/src/server.rs:130-144; glade/node/src/claims.rs:250 | served store `home` journals | async | |
| LN-041 | Interest forwarding | A local subscribe on a share a linked node holds opens one conversation per zone to the holder (with local heads), ingests its ops locally and fans them out; the forward's end or refusal is told to subscribers. | client (subscribe) | implemented | glade/node/src/mesh/route.rs:108-142,166-302; glade/node/src/server.rs:419-422 | served store | async task `ForwardInterest` | Deduplicated per zone (mesh/route.rs:126-135); ingest limited to the zone (mesh/route.rs:268-277). No redial when the link drops (LN-059). |
| LN-042 | Holder serves forwarded interest | At the claim holder, register the peer conversation as a subscriber, send ack and gap in chunks (64 ops or 1 MiB), then live fan-out until END; take its writes (LN-049). | peer | implemented | glade/node/src/mesh/serve.rs:73-187,239-259 | reads the store | async inbound-conversation task | Per-stream queue is unbounded (mesh/serve.rs:122). |
| LN-043 | Forwards return | After a pull lands records, re-forward every locally subscribed zone that now routes to that peer. | internal | implemented | glade/node/src/mesh/route.rs:70-93; glade/node/src/mesh/link.rs:173-178; glade/node/src/mesh/serve.rs:58-60 | none | async | Tests: src/mesh/tests/returning.rs. |
| LN-044 | Legacy stream sync driver | `serve_sync` / `pull_sync` over a raw read/write pair with u32 framing: all granted zones, verify-as-ingest, rejected and deferred chains. | peer | deprecated | glade/node/src/peer.rs:47-69,365-499 | served store | async | No production caller (only peer.rs tests). Successor: the conversation-based `home` pull (mesh/home.rs:60-87; mesh/serve.rs:196-237). |

## consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-045 | Serve a workspace (claim) | Mint a `WorkspaceEntry` (diffed) and a `ServeClaim` at epoch = highest seen + 1 and join the renewal set; mint nothing and follow when another node is the last known owner, even with an expired lease. | startup (app `workspace` lines), client (LN-097) | implemented | glade/node/src/claims.rs:273-347 | records.json and served store `dir.workspaces`, `dir.claims` | async, under the directory lock | Not a quorum election; cannot see an owner absent from the local view (claims.rs:273-278). No ownership-transfer protocol (claims.rs:20-23). |
| LN-046 | Lease renewal loop | Every tick (at most 2 s) renew all served shares' claims when the wall clock says the renewal is due (default lease 5 min, renew 100 s; `--lease-ms` 3 s to 1 h). | timer | implemented | glade/node/src/claims.rs:60-135,420-496 | records.json and served store `dir.claims` | async task `Renewal` (Records owner); never ends on the hand-written root | Each renewal rewrites records.json (registry.rs:748). Wall clock for expiry, tokio only for sleeping (claims.rs:420-429). |
| LN-047 | Home claim | Serve `home` from adoption at the epoch of the node's first-boot claim and renew it with the rest. | startup, timer | implemented | glade/node/src/claims.rs:29-36,252-267,518-531; glade/node/src/sysdir.rs:344-356 | records.json | async | The epoch never moves (claims.rs:32-34). |
| LN-048 | Claim-holder fold | Name a share's holder: highest live epoch, then lower node id, with expiry judged at the reader's clock. | internal | implemented | glade/node/src/registry.rs:754-776; glade/node/src/mesh/route.rs:389-408; glade/node/src/claims.rs:533-557 | reads registry or served store | sync, linear scan per call | Three implementations: registry fold, served-store fold, and last-claim ignoring expiry. `Server::serves` reads the registry; routing reads the served store (claims.rs:288-292; mesh/route.rs:52-55). |
| LN-049 | Forwarded writes to holder | A client op on a share another node holds goes up that zone's forward; the holder decides it (only while its fold names it holder, only that zone); the answer is relayed and an accepted op landed locally; no answer in 12 s is `UnknownShare`. | client, peer | implemented | glade/node/src/accept.rs:46-137,189-255; glade/node/src/mesh/route.rs:95-164,207-387; glade/node/src/mesh/serve.rs:146-179 | both nodes' served stores | async; a pending queue per forward | Timeout shared with exchanges (exchange.rs:47-50). Tests: src/mesh/tests/crossing.rs, writes.rs, holder.rs; tests/cross_node_writes.rs. |
| LN-050 | Instance lock | Hold an exclusive OS lock on `instance.lock` for the instance's life, recording the pid; removed on clean release. | startup | implemented | glade/node/src/sysdir.rs:109-161 | `<instance>/instance.lock` | held by `Boot` (sysdir.rs:188) | Off Unix the path-identity check is a named gap (sysdir.rs:558-562). |

## resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-051 | App declaration file | Parse `<app>.glade` (header v0 or v1, `app`, `binding` with keyword tail, `service`, `seed`, `revoke`, `workspace`) with line-numbered errors and warnings; load all files before boot, one file per app. | operator (startup) | implemented | glade/node/src/appdecl.rs:1-71,345-753; glade/node/src/appdecl/tail.rs:1-174 | reads app files | sync | The v1 refusal flip waits for a node release (appdecl.rs:137-162). `exchange` is not a bindable shape (appdecl.rs:97-99,546-556). |
| LN-052 | Register declarations | Append bindings (diffed per (app, glade_id), with retractions), services, grants, revocations and workspace entries as ordinary `home` records under the node's chain. | startup | implemented | glade/node/src/appdecl.rs:755-843; glade/node/src/bin/glade-node.rs:412-428; glade/node/src/lifecycle.rs:524-555 | records.json | sync | Re-encodes the whole snapshot to diff (appdecl.rs:787). The binding tail (ttl, shape-profile) is parse-only, never stored (appdecl.rs:319-324). |
| LN-053 | Binding fold | Fold `dir.bindings` and `dir.binding-retractions`: newest per (app, glade_id, origin) by (lamport, origin, retraction, seq); a retraction only takes down its own origin's declaration. | internal | implemented | glade/node/src/registry.rs:873-1004 | reads records | sync, pure | Used by `register` and exchange routing (exchange.rs:87-93). `RegistryApi::bindings_of` has no production caller. |
| LN-054 | Directory record schema | Thirteen `home` streams (`dir.nodes` to `dir.checkpoints`), each a taut-generated record kind carried in the wire `Op` payload. | internal | implemented | glade/node/src/registry.rs:43-146; glade/node/src/sysdata.rs; glade/node/ir/sysdata.taut.py | records | n/a | Generated code (sysdata.rs) is 465 non-blank lines. |
| LN-055 | Zone-surface model | Subscriptions, chains and fan-out are keyed by `(share, glade_id, key)`; the key separates private zones from commons. | internal | implemented | glade/node/src/router.rs:3-25; glade/node/src/store.rs:1-11,136-143 | none | n/a | |
| LN-056 | Surface shape contract | Refuse an op whose shape conflicts with its zone's (SWMR and CRDT never mix), a second SWMR writer, or an invalid SWMR envelope. | client, peer | implemented | glade/node/src/store.rs:376-403 | none | sync | Scans every chain on each append (store.rs:382). CRDT-shaped ops are otherwise stored opaquely. |

## discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-057 | Directory as an ordinary share | Clients and peers discover workspaces, claims, services and principals by subscribing to or pulling the `home` share like any share. | client, peer | implemented | glade/node/src/server.rs:130-135; glade/node/src/mesh.rs:14-18; glade/node/src/registry.rs:43-73 | served store | async | No registry RPC (server.rs:132-133). `RegistryApi` queries `replicas_of`, `nodes_of`, `grants_for` have no production caller (registry.rs:348-360). |
| LN-058 | Node presence | First boot appends a `NodeRecord` (node id, operator) and a `home` `ServeClaim` at epoch 1. | startup | implemented | glade/node/src/sysdir.rs:335-368 | records.json `dir.nodes`, `dir.claims` | sync | |
| LN-059 | Subscribe routing decision (C2) | Decide Local, Forward(holder) or Absent(reason) for a share: no mesh or `home` is local; a live claim by self is local, by a linked peer forward; an unlinked holder, or a known share with no live claim, is absent; an unknown share is local. | client, internal | implemented | glade/node/src/mesh/route.rs:27-68,409-432 | reads served store | async | Absence is answered as data (server.rs:366-375). Reads the wall clock directly (mesh/route.rs:54). |
| LN-060 | Network configuration | Load the `--config` file (absolute, mode-checked; `relay off` or `relay n0`, `bind ip:port` at most one per family, `peer id[@addr]`) and merge `--peer` flags; default 127.0.0.1:0, relays off. | operator (startup) | implemented | glade/node/src/netconf.rs:1-286 | reads the config file | sync | Refusals never print an id (netconf.rs:12-13). |
| LN-061 | Dial configured peers | At start, dial each configured peer that names an address, run HELLO, register the link and converge `home`. | startup | implemented | glade/node/src/mesh/link.rs:94-108; glade/node/src/bin/glade-node.rs:486-491; glade/node/src/lifecycle.rs:557-572 | none | async; a failure is reported and the start continues | Only these two start-time callers of `connect_peer`: a lost link is unlinked (mesh/link.rs:255-257) and never redialed. |
| LN-062 | Accept peer links | The accept loop hands each inbound link to its own task for HELLO and then link driving. | peer | implemented | glade/node/src/mesh/link.rs:24-92,110-122 | none | async tasks `AcceptLoop`, `AcceptedLink` | |

## transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-063 | WebSocket client carrier | Hand-rolled RFC 6455 server (upgrade with own sha1/base64, binary frames, masked client frames, frame limit), one session per TCP connection on 127.0.0.1. | client | implemented | glade/node/src/ws.rs:1-285; glade/node/src/server.rs:153-172,269-283 | none | async; a writer task per session, aborted at the end (server.rs:444) | No ping/pong; FIN and continuation frames ignored (ws.rs:250-254). The `CarrierPort` WebSocket adapter is a fail-closed stand-in (assembly/providers.rs:327-345). |
| LN-064 | Frame codec | Encode and decode frames as a tag byte plus glade-wire CBOR with taut's fail-closed decode and a 16 MiB limit; `Chunk` refused. | client, peer | implemented | glade/node/src/frame.rs:1-104 | none | sync | An undecodable client frame is dropped without a reply (server.rs:295-298). |
| LN-065 | iroh QUIC carrier | `CarrierPort` over iroh: bind configured sockets (portmapper off, no address lookup), dial every address, accept with a 10 s first-word bound, u32-length frames on one bidi stream, close with a 3 s drain and a socket-release wait, TLS-exporter channel binding. | peer | implemented | glade/node/src/iroh_carrier.rs:67-914 | none | async; tracks links weakly; close by value | ALPN `glade/carrier/1`, preamble `gcl1` (iroh_carrier.rs:240-247). Receive reads only the current frame (iroh_carrier.rs:859-870). Conformance CA-001..006 in its tests (architecture-policy.json). |
| LN-066 | Relay opt-in | With `relay n0`, use n0's production relays (named explicitly) and accept relay-URL peer addresses. | operator | partial | glade/node/src/iroh_carrier.rs:107-130,528-536; glade/node/src/netconf.rs:26-34,257-273 | none | n/a | Only recipe and line-format tests found (iroh_carrier.rs:985; src/mesh/tests/link.rs:99); no automated relay crossing. |
| LN-067 | Conversation multiplexing | Multiplex conversations on one link with a 5-byte header (u32 LE number, odd for dialer, even for acceptor; FRAME, END, RESET), one writer and one reader task, 16-frame queues, at most 100 peer-opened. | peer | implemented | glade/node/src/conversation.rs:1-461 | none | async writer and reader via the caller's `Spawn` | The writer queue is unbounded (conversation.rs:160). Handlers must not hold a node lock across a receive (conversation.rs:38-41): a comment-only rule. |
| LN-068 | Link table | Keep the newest link per peer node id, numbered; unlink at its end unless replaced; poll the selected path every 250 ms. | peer | implemented | glade/node/src/mesh.rs:71-112,161-174; glade/node/src/mesh/link.rs:124-258 | none | async reader task | |

## client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-069 | Session handshake | Client `Hello` is answered `Welcome{session, protocol 1, heads []}`; Hello heads raise the session's resume vector; a principal binds (LN-009). | client | implemented | glade/node/src/server.rs:321-348 | none | async | `Hello.protocol` is not checked. |
| LN-070 | Subscribe | Subscribe to a zone: ack `Heads` naming each origin's head by seq and hash (R5), then the gap, then live ops; a refused subscribe gets an empty `Heads` and an `Error` (R6). | client | implemented | glade/node/src/server.rs:349-425; glade/node/src/session.rs:47-82 | reads the store | async, under the cut | |
| LN-071 | Unsubscribe | Leave one zone. | client | partial | glade/node/src/frame.rs:28,48,92; glade/node/src/server.rs:431,435-436 | none | n/a | `Unsubscribe` is decoded but falls to `_ => {}`; zones are left only at session end. |
| LN-072 | Submit ops | Send `Ops`; each op is answered in order by an `Error` frame whose `corr` is the op hash: Ok ("appended" or "already held"), Retention, Equivocation, Protocol, Unauthorized or UnknownShare. | client | implemented | glade/node/src/accept.rs:71-187; glade/node/src/session.rs:84-129 | served store | async | The `Ok` precedes any fsync (LN-027). |
| LN-073 | Exchange call | Send `ExchangeReq{share, glade_id, corr, payload}` and receive `ExchangeRes` on the same corr: from the attached authority (local or through the holder), an echo for undeclared ids, or `ok: false` with a reason. | client | implemented | glade/node/src/exchange.rs:193-285,357-367 | none | async; 10 s provider bound | |

## serving-supplier

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-074 | Attach authority provider | A client subscribe to a declared exchange surface registers that session as the provider for (share, glade_id), acked with empty heads. | client (provider) | implemented | glade/node/src/exchange.rs:96-106; glade/node/src/server.rs:355-364 | none (in-memory map) | released at session end (server.rs:437-438) | A later attach silently replaces the earlier provider (exchange.rs:101). |
| LN-075 | Route calls to provider | Hand calls to the attached provider under node-minted correlations, answer 1:1, bound each at 10 s, and answer pending callers when the provider leaves. | client, peer | implemented | glade/node/src/exchange.rs:108-191,234-285 | none | one `LocalCallBound` task per call | |
| LN-076 | Declared exchange surfaces | Decide whether a glade id is an exchange surface from `dir.services` records or live `exchange`-shaped bindings in the served store. | internal | implemented | glade/node/src/exchange.rs:72-94 | reads the store | sync scan under the store lock, per request and per subscribe (server.rs:357-360) | App files cannot bind `exchange` (appdecl.rs:97-99), so from files only `service` lines create surfaces. |
| LN-077 | Forward exchange to holder | A call on a share held elsewhere goes on its own conversation to the holder, which answers through a synthetic session; 12 s bound. | client, peer | implemented | glade/node/src/exchange.rs:369-467 | none | async task `ForwardExchange` | |
| LN-078 | Echo provider | Echo undeclared exchanges and all channel frames back to the caller. | client | partial | glade/node/src/echo.rs:1-52; glade/node/src/server.rs:300-311; glade/node/src/exchange.rs:211-217 | none | sync | The code calls it the legacy echo (exchange.rs:14-15). Channel frames have no other handler: no channel routing to providers. |

## lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-079 | CLI dispatch | Read args and env once at entry and dispatch `recovery`, `endpoint-id`, `node-id`, `decode-dry-run`, legacy serve, booted profile or independent qualification; `GLADE_NODE_ASSEMBLED` picks the root. | operator | implemented | glade/node/src/bin/glade-node.rs:183-332 | none | async `main` | Three serve forms and four one-shot commands in one binary. |
| LN-080 | Hand-written root | Straight-line start: load files, boot, register apps, open store, adopt, bind iroh, enable mesh, dial, serve workspaces, bind the listener, print `listening <port>`, accept forever. | startup | implemented | glade/node/src/bin/glade-node.rs:334-508 | all | tasks detached (tasks.rs:4-7); no stop signal; runs until the listener errors or the process is killed | The demo and grazel use it (bin/glade-node.rs:144-145). |
| LN-081 | Assembled root (sdax plan) | The same start as an sdax plan (Instance, Assembly, Storage, PeerCarrier, ClientCarrier, Records, Sessions, Peers, Workspaces, Listening) with reverse-order release; SIGTERM or SIGINT stops it. | startup, shutdown | implemented | glade/node/src/lifecycle.rs:1-898; glade/node/src/bin/glade-node.rs:510-621 | all | FailFast; 30 s shutdown budget; 10 s per owner (lifecycle.rs:84-89) | Duplicates LN-080's sequence and output lines. Tests: tests/lifecycle.rs, release_order.rs, stop_signal.rs, assembled_path.rs. |
| LN-082 | Task ownership seam | Route every spawned task by `Site` to the Sessions or Records owner (a `JoinSet`; close admission, abort, join at stop), or detach it when unowned. | internal | implemented | glade/node/src/tasks.rs:1-211 | none | async | 14 spawn sites (tasks.rs:35-75); inboxes unbounded (tasks.rs:103-107). |
| LN-083 | Shaku assembly | Build `NodeAssembly` bindings (clock, two carrier roles, record host, profile and transport, grants, signer, config); production resolves only `Config` and `Directory` to register app files. | startup | partial | glade/node/src/assembly.rs:162-332; glade/node/src/assembly/providers.rs:1-378; glade/node/src/lifecycle.rs:502-555 | none | built once per node scope, dropped after registration | Client-carrier and grant bindings are fail-closed stand-ins (providers.rs:280-353); `Admission`, `Sessions` and `TransportPort::push` have no production consumer. |
| LN-084 | Boot ladder | Open the instance in class order: name check, lock, keys, records.json set-aside and verify-as-ingest, overlay, presence, endpoint binding, one save. | startup | implemented | glade/node/src/sysdir.rs:228-392 | instance directory | sync | Refuses bad names and paths before any write (sysdir.rs:250-276; recovery.rs:140-168). |
| LN-085 | Instance naming | Resolve `<GLADE_HOME or $HOME/.glade>/sys/<name>`, profile default names and the name rule (including Windows device names). | operator | implemented | glade/node/src/sysdir.rs:66-107,244-288 | none | sync | Profiles are deployment labels only (sysdir.rs:66-67). |
| LN-086 | Legacy record migration | Set aside unsigned pre-4.1b records to `records.legacy-<date>.json` and unverifiable `home` journals to `*.legacy-<date>`; refuse records of an unknown format. | startup | implemented | glade/node/src/sysdir.rs:415-456; glade/node/src/store.rs:211-256; glade/node/src/envelope.rs:93-141 | instance and store directories | sync | |
| LN-087 | Legacy store lock and seal | Guard each store open and append with `legacy-store.lock`; a durable `legacy-store.sealed` marker refuses all later replay and writes (Q4-A retirement). | operator (no production caller) | implemented | glade/node/src/store/legacy_seal.rs:1-111; glade/node/src/store.rs:201-203,274-278,306-308 | `<store>/legacy-store.lock`, `legacy-store.sealed` | sync; an OS file lock per append | `seal_legacy` is called only by tests (tests/legacy_store_seal.rs). Unix only (legacy_seal.rs:101-111). |
| LN-088 | Decode dry run | `decode-dry-run DIR...` decodes every op and `home` record with the fail-closed codec and reports refusals, writing nothing. | operator | implemented | glade/node/src/dry_run.rs:1-301 | reads only | sync | For codec upgrades (dry_run.rs:1-15). Tests: tests/decode_dry_run.rs. |
| LN-089 | Orderly stop | Owners close admission, cancel and join tasks; links are released; the carrier port closes (3 s drain, socket-release wait); storage is released only if no other owner of the node state remains. | shutdown | implemented | glade/node/src/lifecycle.rs:418-437,574-646,732-744; glade/node/src/mesh/link.rs:281-305; glade/node/src/iroh_carrier.rs:593-620; glade/node/src/tasks.rs:200-211 | none | async | Assembled root only. |
| LN-090 | Independent qualification host | `--independent-config` runs the plan with the independent stack: provisioning, `IndependentReplica`, deadline-bounded client accept with socket shutdown, fixed peers. | operator | partial | glade/node/src/bin/glade-node.rs:49-56,275-277; glade/node/src/lifecycle.rs:141-170,235-250,337-359,701-718; glade/node/src/server.rs:462-543; glade/node/src/accept.rs:293-416; glade/node/src/assembly.rs:312-332 | see IN survey | async `JoinSet`, watch-based stop | Qualification only (bin/glade-node.rs:193). The admitted functions belong to the IN survey. |

## observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-091 | Operator status lines | Print start and run lines on stdout and stderr (instance, node, leases, set aside, quarantined, app registered, registry ready, peer, peer-connected, workspace, listening, link, home round, relay, checkpoint). | internal | implemented | glade/node/src/bin/glade-node.rs:383-505; glade/node/src/lifecycle.rs:91-116,276-309; glade/node/src/mesh.rs:114-153; glade/node/src/mesh/link.rs:141-178,224-279 | none | sync writes | `listening <port>` is a parent-process protocol (bin/glade-node.rs:132-133). No metrics, health or status-query surface was found. |
| LN-092 | Refusal and record reports | Report refused peers, deferred or refused `home` chains, gap pulls, over-limit ops, the missing recovery key and a discarded `local.json`. | internal | implemented | glade/node/src/transport.rs:384-387; glade/node/src/mesh/home.rs:160-187,290-311; glade/node/src/mesh.rs:146-153; glade/node/src/recovery.rs:215-232; glade/node/src/overlay.rs:59-67 | none | sync | Library code also prints to stderr directly (envelope.rs:166-174; store.rs:744-748; registry.rs:445; mesh.rs:120). |
| LN-093 | Path and relay notes | Poll each link's selected path every 250 ms and watch home-relay states through the `LinkNotes` port. | internal | implemented | glade/node/src/assembly/ports.rs:58-90; glade/node/src/iroh_carrier.rs:179-236,622-645; glade/node/src/mesh/link.rs:59-71,224-258 | none | async tasks `RelayWatch` and the link reader | |

## recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-094 | Store restart replay | Reopen the served store: replay journals into chains, cut torn tails, take checkpoints first, rewrite journals a crash left covered, reload proofs. | startup | implemented | glade/node/src/store.rs:187-272,721-759 | store directory | sync | |
| LN-095 | Registry restart load | Rebuild the registry from records.json with verify-as-ingest: quarantine unreadable or unverified records and their chain suffix; a quarantined policy record makes grants unavailable; a damaged file refuses the boot. | startup | implemented | glade/node/src/registry.rs:238-288,414-473; glade/node/src/sysdir.rs:321-328 | records.json | sync | |
| LN-096 | Post-restart reconvergence | Renew the `home` (and served) claims at adoption before any peer or client connects, then re-pull `home` at each link. | startup | implemented | glade/node/src/claims.rs:217-271; glade/node/src/mesh/link.rs:168-179 | records.json | async | Deferred chains wait for the next connect-time pull (mesh/home.rs:198-200); no redial (LN-061). |

## admin-control-plane

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-097 | Create workspace | The reserved `workspace.create` exchange with `WorkspaceCreateReq{workspace, name, target}`: performed at the target (entry and claim), forwarded if the target is linked, else refused as data. | client | implemented | glade/node/src/exchange.rs:40-43,287-355,398-410; glade/node/src/claims.rs:349-376 | records.json and served store | async | Refused when a remote owner is known (claims.rs:362-370). Repository materialization is external (claims.rs:351-354). The only runtime control operation; all other control is app files plus a restart. |

## dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LN-098 | Node gate | `check.sh`: architecture checker against the policy, ARCH-002 fixture, framework confinement, tests under both roots, contracts gate, process-globals ratchet, fmt and clippy ratchets. | developer | implemented | glade/node/check.sh:1-773; glade/node/architecture-policy.json; glade/node/arch002-fixture.sh | none | n/a | No CI runs it (check.sh:746-747). fmt gap 251 hunks, clippy 9 warnings (check.sh:110-113). |
| LN-099 | Test compositions | In-memory record host (`Records::in_memory`, `Records::over`, `MemStore`), construction observer, compile_fail doctests for missing, cyclic and ambiguous bindings, port conformance suites. | developer | implemented | glade/node/src/assembly.rs:33-160,210-243; glade/node/src/assembly/providers.rs:103-143; glade/node/src/registry.rs:312-329; glade/node/Cargo.toml (dev-dependencies) | none | n/a | |
| LN-100 | Two-node harness | In-memory link pair, `mesh::testing::meshed` and `on_carrier`, `claims::testing` fold changes, and the mesh test suites. | developer | implemented | glade/node/src/conversation.rs:463-617; glade/node/src/mesh.rs:272-335; glade/node/src/claims.rs:559-600; glade/node/src/mesh/tests/ | none | n/a | Node tests start real iroh endpoints on loopback (check.sh:749-751). |
| LN-101 | IR regeneration | Regenerate `sysdata.rs` from `ir/sysdata.taut.py` with taut. | developer | implemented | glade/node/ir/sysdata.taut.py:1-30; glade/node/src/lib.rs:36-40 | none | n/a | Needs the sibling taut checkout (sysdata.taut.py:36-37). |

## Production LOC

Non-blank lines before each file's first top-level `#[cfg(test)]` (or
`#[cfg(all(test, ...))]`); comment-only lines in parentheses are excluded from the
second figure. Measured with `awk` over the sources; no build was run.

| Area | Files | Non-blank | Without comment lines |
| --- | --- | --- | --- |
| Entry point | bin/glade-node.rs | 593 | 345 |
| Lifecycle and assembly | lifecycle.rs 848, assembly.rs + assembly/ 978, tasks.rs 193 | 2,019 | 1,443 |
| Client serving | server.rs 514, accept.rs 396, session.rs 117, router.rs 80, ws.rs 267, frame.rs 98, echo.rs 46, exchange.rs 437 | 1,955 | 1,481 |
| Peer fabric | mesh.rs + mesh/ 1,537, conversation.rs 424, peer.rs 458, iroh_carrier.rs 839, transport.rs 440, netconf.rs 293, endpoint_id.rs 85 | 4,076 | 3,056 |
| Directory and claims | registry.rs 931, claims.rs 528, checkpoint.rs 245, grants.rs 163, appdecl.rs + appdecl/ 973 | 2,840 | 1,830 |
| Storage | store.rs + store/ 817, records_file.rs 402, envelope.rs 349, chain.rs 11 | 1,579 | 1,203 |
| Instance and keys | sysdir.rs 525, signing.rs 148, overlay.rs 81, recovery.rs 303, dry_run.rs 282, lib.rs 53 | 1,392 | 1,077 |
| **Total (excluding generated)** | | **14,454** | **10,436** |
| Generated | sysdata.rs (taut) | 465 | 460 |

- About 110 of accept.rs's and 80 of server.rs's production lines are the
  independent qualification dispatch (accept.rs:293-416; server.rs:462-543).
- About 200 of assembly.rs's lines are doc comments that hold compile_fail doctests
  (assembly.rs:33-160).
- Tests outside `src/independent`: about 14,480 non-blank lines inline (11,754 in
  `#[cfg(test)]` modules, 2,723 in `src/mesh/tests/` and `src/test_support/`), and
  13,403 in `glade/node/tests/`, of which about 6,290 are IC3 files that belong to IN.
- For comparison, `src/independent/**` holds 15,671 non-blank lines (tests included).

**Crate structure.** One crate, `glade-node`, classified `integration`
(architecture-policy.json). Normal dependencies: `glade-wire`; the contracts
`glade-carrier-api`, `glade-clock-api`, `glade-grant-api`, `glade-signer-api`,
`glade-persistence-api` and five `glade-crdt-*` crates (for IN); `sha2`; `tokio`;
`iroh` 1.2; `shaku =0.6.3`; `ed25519-dalek =3.0.0`; `getrandom =0.4.3`; `sdax` and
`sdax-tokio` pinned to one git revision (glade/node/Cargo.toml). The gate confines
iroh, shaku, sdax, ed25519-dalek and getrandom to `glade-node` (check.sh:73-89), but
only by crate: iroh names appear outside `iroh_carrier.rs` (check.sh:335-340).
`glade/node/ir` holds one taut schema, `sysdata.taut.py`, for the system-data records.

## Interface inventory

**Traits (node-local).**
- `RegistryApi` (registry.rs:337-364): friction. It is synchronous; most queries
  (`replicas_of`, `nodes_of`, `grants_for`, `bindings_of`) have no production caller;
  every query is a linear scan.
- `StoreApi` (registry.rs:186-195), with `BlobStore` and `MemStore`: friction. It is
  synchronous and rewrites the whole blob per change; it duplicates `SnapshotStore`.
- `RecordHostPort`, `RecordProfilePort`, `TransportPort` (assembly/ports.rs:10-56):
  friction. They are synchronous, carry node-local types, and `TransportPort` has no
  production consumer.
- `LinkNotes` (assembly/ports.rs:58-90): fits. It is status-only, async, and no
  iroh type crosses it.
- `ConfigPort` with `Settings` (assembly/config.rs:9-127): friction. `Settings` is a
  bag of raw CLI strings (`lease_ms`, `config`) that the root half-parses.
- `Directory`, `Admission`, `Sessions` (assembly/participants.rs): unknown.
  `Directory` is used to register app files; `Admission` and `Sessions` are unused in
  production.
- `Constructions` (assembly.rs:210-243): fits as a test-only observer.
- `Console` (lifecycle.rs:91-116): fits. It is a narrow output seam.

**Contract ports implemented here.**
- `CarrierPort` and `CarrierLink` by `IrohCarrier` (iroh_carrier.rs:538-914): fits.
  They are async, close by value and give a channel binding.
- `GrantPort` by `PolicyView` (grants.rs:150-161): friction. It is synchronous, uses
  string verbs, and returns no decision evidence or expiry.
- `SignerPort` by `NodeSigner` (signing.rs:143-165): friction. It is bypassed by the
  free signing functions.
- `ClockPort` by `SystemClock` (assembly/providers.rs:30-47): friction. It is
  bypassed by direct `sysdir::now_ms()` calls (mesh/route.rs:54; accept.rs:249;
  transport.rs:368,374; sysdir.rs:351,371).
- `SnapshotStore` by `RecordsFile` (records_file.rs:203-241): fits (async,
  revisioned compare-and-swap), but production uses the synchronous path.

**Library surface.**
- `Server` (server.rs:85-157; claims.rs:196-293; mesh/link.rs:24-109): friction.
  `open`, `enforce_client_grants`, `seed_registry`, `set_aside`, `adopt_boot(_tuned)`,
  `enable_mesh`, `connect_peer`, `serve_workspace`, `serves` and `run` are
  order-dependent mutators over `OnceLock`s ("call once, before run"), and there is no
  `stop`.
- `node_plan` and `conclude` (lifecycle.rs:648-898): fits. The lifecycle is explicit.
- `Linked` and `Conversation` (conversation.rs:98-461): fits as a multiplexer.
  Friction: the writer queue is unbounded, and the lock rule is enforced only by a
  comment.

**Client wire (WebSocket, binary frames, glade-wire messages; frame.rs).**
- `Hello` / `Welcome`: friction. `protocol` and `capability` are ignored, and the
  principal is unauthenticated.
- `Subscribe` (ack `Heads` R5, refused R6): fits.
- `Unsubscribe`: friction. It is ignored.
- `Ops`, with per-op status as `Error{corr = op hash}`: friction. Statuses overload
  the error frame.
- `ExchangeReq` / `ExchangeRes` (minted correlations): fits.
- `ChannelOpen`, `ChannelData`, `ChannelClose`: friction. They are echo only.
- `Chunk`: refused (frame.rs:74).
- `ErrorCode` values used: Ok, Equivocation, UnknownShare, Unauthorized, Protocol,
  Retention, Internal (session.rs:97-129).

**Peer wire.**
- Carrier framing (u32 LE length plus bytes, ALPN `glade/carrier/1`, preamble
  `gcl1`; iroh_carrier.rs:240-247,804-815): fits.
- Conversation header (5 bytes; conversation.rs:1-24): fits.
- `NodeHello` / `NodeWelcome`, protocol 4, signed transcript (peer.rs:39-45,122-138):
  friction. It has a single global version and no negotiation.
- Conversation kind is chosen by its first frame (`Heads`, `Subscribe`, `ExchangeReq`,
  `Ops`; mesh/serve.rs:22-71): friction. The typing is implicit, and an unknown
  opener is silently reset.

**Durable formats.**
- `SignedRecord{1: record, 2: sig}` envelope and 13 `home` record kinds (envelope.rs;
  sysdata.rs): fits. Friction: the kind table is duplicated (envelope.rs:262-277).
- records.json, a canonical CBOR map {1 records, 2 heads, 3 revision}
  (records_file.rs:1-14): fits.
- Store journals, `<hex share>/<hex origin>.log` of u32-LE-framed `Op` CBOR
  (store.rs:684-719): friction. Appends are not fsynced and one file holds several
  zones' chains.
- `local.json` (overlay.rs): unknown. No assertion is defined.
- App file `glade-app v0/v1` (appdecl.rs:12-71): fits as an operator surface.
- Network file with `relay`, `bind` and `peer` lines (netconf.rs:1-15): fits.

**CLI and environment** (bin/glade-node.rs:1-193): unknown fit (deployment surface).
- `glade-node <port> <store_dir>` (legacy form).
- `--profile local|peer|server`, `--name`, `--operator`, `--app`, `--config`,
  `--peer`, `--enforce-client-grants`, `--recovery-out`, `--lease-ms`, `[port]`,
  `[store_dir]`.
- `--independent-config <path> [port]`.
- `recovery --name --out`; `endpoint-id --name`; `node-id --name`;
  `decode-dry-run DIR...`.
- Environment: `GLADE_NODE_ASSEMBLED` (unset or `1`), `GLADE_HOME`, `HOME`.
- Stdout protocol: `listening <port>`.

## Observations

- **The directory exists twice, and its folds are duplicated.** The boot registry
  (records.json) holds this node's chain authority and grant fold. The served store's
  `home` journals hold every node's records and drive routing (grants.rs:6-10;
  claims.rs:6-18; mesh/route.rs:47-68). Claim-holder logic exists three times
  (registry.rs:769-776; mesh/route.rs:394-408; claims.rs:538-557). Directory scans
  are also repeated in exchange.rs:78-94, claims.rs:408-418 and
  transport.rs:188-197.
- **Two composition roots duplicate one start sequence.** The hand-written root
  (bin/glade-node.rs:334-508), which the desk, demo and grazel use
  (bin/glade-node.rs:144-145), has detached tasks, no stop signal and a renewal loop
  that never ends. The sdax root (lifecycle.rs:648-874) repeats the same steps and
  lines and is the only one with orderly stop (LN-089). check.sh runs every test
  under both roots (check.sh:367-379).
- **`Shared` is a god object.** It is one struct of about 13 locks and cells
  (server.rs:37-83): store, cut, router, out, mesh, providers, pending, dir,
  principals, policy, admitted, client_grants and tasks. Their lock order exists only
  in comments: directory, then cut, then store, router or out (claims.rs:155-157;
  server.rs:39-44), and no node lock may be held across a receive
  (conversation.rs:38-41).
- **Blocking I/O runs inside async tasks.** Journal appends and rewrites
  (store.rs:354-374,713-719) and records.json fsync and rename
  (records_file.rs:148-179) run under tokio mutexes (accept.rs:152-153;
  claims.rs:172-175) with no `spawn_blocking`. A single store mutex serialises every
  share (server.rs:38).
- **Durability is uneven.** Served-store appends are acknowledged `Ok` without fsync
  (store.rs:713-719; accept.rs:157), and key files are written without fsync
  (sysdir.rs:522-530). records.json, by contrast, gets fsync, rename and a directory
  sync (records_file.rs:168-178). Every renewal rewrites the whole records.json
  (claims.rs:491; registry.rs:748).
- **There is no backpressure.** These queues are all unbounded: session outbound
  (server.rs:272), the conversation writer (conversation.rs:160), forwarded-stream
  queues (mesh/serve.rs:122), forward write queues (mesh/route.rs:106,131) and task
  inboxes (tasks.rs:103-107). The two-lane priority queue is never used
  (router.rs:68-96).
- **Global wall-clock reads and stderr writes are hidden.** `sysdir::now_ms()` is
  read directly in routing, acceptance, the door and boot (mesh/route.rs:54;
  accept.rs:249; transport.rs:368,374; sysdir.rs:351,371), although a `ClockPort` is
  injected for claims (claims.rs:151). Library code writes to stderr with `eprintln!`
  (envelope.rs:170; store.rs:747; registry.rs:445; mesh.rs:120).
- **Some surfaces have no production caller.** `peer::serve_sync` / `pull_sync`
  (peer.rs:398-499), `router::OutQueue` (router.rs:68-96), four `RegistryApi` queries
  (registry.rs:348-360), `Store::seal_legacy` (store.rs:276) and the `SnapshotStore`
  impl (records_file.rs:212) are tests-only. So are the assembly's
  `Admission` / `Sessions` / `TransportPort`: production resolves only `Config` and
  `Directory` (lifecycle.rs:530-531). The module's `PolicyView` and `NodeSigner` are
  separate instances from the ones the server uses (providers.rs:350-378;
  server.rs:105; mesh/link.rs:52).
- **CBOR reading is implemented three times.** There are `envelope::parse`/`head`
  (envelope.rs:303-372), the `records_file::Map::walk`/`skip` walker
  (records_file.rs:290-387) and glade-wire's `cbor::try_decode`. The record-kind
  table is hand-copied from the IR (envelope.rs:262-277 vs ir/sysdata.taut.py).
- **Peer and client lifecycles have gaps.**
  - Lost links are never redialed; only start-time dials exist
    (mesh/link.rs:94-108,255-257).
  - Rejected chains are reported but not re-fetched (peer.rs:384-388;
    mesh/home.rs:160-187).
  - Grants change only at adoption, so runtime revocation needs a restart
    (claims.rs:265,559-563).
  - A client cannot unsubscribe one zone (server.rs:431).
  - Unauthenticated client `Hello`s can append signed directory records that
    replicate to every peer (claims.rs:384-405).
