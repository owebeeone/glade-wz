# CL survey: wire protocol, clients, and glial as a Glade client

Survey prefix `CL`. Read-only; no builds or tests were run. Sources read at
glade `264884a`, glial `348eed9`, glade-wz `2a5907d` (all clean trees).

**Scope.** `glade/wire-rs` (generated and hand-written parts kept apart),
`glade/client-rs`, `glade/client-ts`, `glade/grip-share`, `glade/demo`,
`glade/apps`, and `glade/decl` and `glade-decl-ts` only as far as clients use
them. glial is covered only as a Glade client: its session/destination seam, its
supplier kit, and its replay of Glade history. glial's own functions (local
persistence in `store.ts`/`store_idb.ts`, value/log/SWMR/CRDT assembly, change
events, the grip adapter) are context only and are not catalogued.

**Path shorthands.** `wire/` = `glade/wire-rs/src/`; `crs/` =
`glade/client-rs/src/`; `cts/` = `glade/client-ts/src/`; `glial/` =
`glial/src/`; `demo/` = `glade/demo/src/`; `gs/` = `glade/grip-share/src/`;
`Substrate` = `glade/dev-docs/GladeSubstrateV1.md`; `SupplierModel` =
`dev-docs/glade/GladeSupplierModel.md`; `ClientWritesPlan` =
`glade/dev-docs/GladeClientWritesPlan.md`; `glial-DL` = `glial/dev-docs/DecisionLog.md`.

## 1. identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-001 | Choose a session origin | The client picks its own origin string, which names `Hello.session`, every op's `origin` and its chains. | client (construction) | implemented | `crs/client.rs:381-404,451`; `cts/client.ts:105-108,223`; `demo/glial.ts:66-77` | Demo: browser `sessionStorage` key `glade-origin`; otherwise none | Sync | Self-asserted; nothing proves it on the client path. The demo re-ships every op in its session, other origins' included (`demo/glade.ts:54-57`). Two tabs that share one origin fork their chain (glial-DL GAP-9 residual). `wire/swmr.rs:3` calls `Op.origin` "authenticated", but no client proof backs that. |
| CL-002 | Bind a principal by Hello | Send `Hello{session, protocol:1, principal}` and resolve on the node's `Welcome`. | client, supplier kit | implemented | `crs/client.rs:444-459`; `cts/client.ts:214-227`; node `server.rs:332-345` | Node appends a `dir.principals` record (node-owned) | Async. Rust: a FIFO of oneshots that fail when the connection ends. TS: the promise is never rejected on a drop. | The node takes the principal on the client's word (`server.rs:333-336`). Rust defect: a hello sent while disconnected leaves its waiter queued, because only `on_connection_end` clears the queue (`crs/client.rs:281`) and `establish` does not (`:430-442`). The next `Welcome` then answers the stale waiter. |
| CL-003 | Present a capability on the wire | Carry grant or capability evidence in `Hello.capability` (and at Subscribe) so the node can enforce it. | client | designed-only | `wire/generated.rs:255-260`; always `None`/`null` at `crs/client.rs:454` and `cts/client.ts:224`; SupplierModel §4 | none | n/a | The field exists in the wire schema, but no client fills it. The demo's `Grant` is minted client-side and never sent (see CL-008). |
| CL-004 | Prove writer possession for a client write | Sign a fresh node challenge that binds requester, op digest and session nonce before a write is admitted. | client, node challenge | designed-only | `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md:207-215`; `...Authentication.md:15` | none on clients | n/a | The provider side is the IN stack's. No frame for challenge or response exists in the glade wire (`wire/generated.rs:13-66`). Client and Glial enrollment are deferred to IC-4 (`...Design.md:657-660`). |
| CL-005 | Validate a trust root | Check node, provider and capability chains against signed workspace genesis material. | client | designed-only | `dev-docs/glial/GlialTrustAndCapabilityModel.md` (Trust Roots, Provider Trust) | none | n/a | Working draft. Clients accept any `ws://` endpoint today (`crs/ws.rs:49-69`). `NodeHello`/`NodeWelcome.sig` are peer-only and never read by clients. |

## 2. authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-006 | Learn a refused subscribe | Treat an ack naming no zone, then an `Error` with no `corr`, as a refusal with a code and reason (R6). | node frame | implemented | `crs/answers.rs:345-385`; `crs/client.rs:159-186`; `cts/answers.ts:265-301`; `cts/client.ts:173-190` | none | Async; settles the waiting subscribe | `subscribe` resolves a refusal as an empty zone. Kits diverge: Rust `subscribe_surface` errors (`crs/supplier.rs:283-291`), while the glial kit attaches anyway (`glial/supplier/index.ts:219-226`; ClientWritesPlan §10 records this). |
| CL-007 | Learn a zone revoked after its ack (F13) | An `Error` with no `corr` and no pending refusal ends every live zone of that share and stream, and listeners are told. | node frame (grant re-check, forward refusal) | implemented | `crs/answers.rs:387-430`; `crs/client.rs:577-597`; `cts/answers.ts:303-332`; `cts/client.ts:306-324,454-465` | none | Async fan-out | The wire `Error` has no key field, so one revocation refuses every key of the stream (`crs/answers.rs:522-526`). No glial or demo code listens; TS falls back to `console.warn`. |
| CL-008 | Mint a session grant on the client (stub) | Build a `Grant` (identity, session params, allow list) from URL parameters to drive scope resolution. | client startup | partial | `demo/manifest.ts:80-93`; `gs/manifest.ts:37-47` | none | Sync | Unenforced and never sent. `gs/manifest.ts:55-57` claims a private key is "never client-forgeable", but the stub grant is client-forged. |
| CL-009 | Attach a provider under an authorized, epoch-fenced grant (B1) | A supplier presents an exact `provider.attach` grant; takeover and handoff advance a monotonic epoch that every call carries. | supplier | designed-only | SupplierModel §8 B1 | none on clients | n/a | Today a Subscribe on a declared exchange is the whole attach (`crs/supplier.rs:171-173`; `glial/supplier/index.ts:219-226`). The kits expose no epoch and no authorized handoff, although B1's gates require them in the common kit. |
| CL-010 | Receive an authenticated caller context (B3) | Hand the supplier a node-built `ProviderCallContext` beside each request, not inside it. | node to supplier | designed-only | SupplierModel §8 B3 | none | n/a | `ExchangeReq` has no context slot (`wire/generated.rs:479-484`). Suppliers read a caller-supplied `principal` from the payload (`demo/gwz.ts:135-137`). |
| CL-011 | Renew an expiring client permission | Refresh a time-bounded, sender-bound permission without extending a revoked one. | client, timer | future | `dev-docs/GladeAuthorizationProject.md:158-164,216-221,262-272` | n/a | n/a | No client-side design. |

## 3. key-custody

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-012 | Hold a requester or device signing key | Keep a client-side requester or device key and sign possession responses (CL-004) with it. | client | future | `dev-docs/KeyManagementProject.md:37-41` (separate device and requester keys) | n/a | n/a | No client holds key material today. Browser key storage is unknown. |

## 4. storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-013 | Keep the session's per-chain op store | Store ops by chain `(share, glade_id, key, origin)` with seq checks, and serve scans, zone listings and heads. | internal | implemented | `crs/session.rs:72-134`; `cts/store.ts:41-153` | none (memory) | Sync | The two languages validate differently. Rust silently drops duplicates and gaps and never checks `prev` (`crs/session.rs:83-96`). TS checks `prev` and throws `Equivocation`/`Gap`/`ChainBreak`, which `applyRemote` swallows (`cts/store.ts:55-76`, `cts/session.ts:71-79`). Both drop out-of-order ops (ClientWritesPlan §10). This duplicates the node store's rules (see LN). |
| CL-014 | Dump and restore the session (hydration) | Export the op set and rebuild a session from it with chain re-validation. glial replays persisted wire ops into the session at attach. | glial attach, app startup | implemented | `cts/session.ts:120-130`; `cts/store.ts:144-153`; `glial/session.ts:78-98`; `glial/instance.ts:114-119` | Reads glial's IndexedDB instance store (glial-owned) | Sync | TS only; client-rs has no hydration. Locally minted offline ops are skipped because they lack a glade address (glial-DL GAP-9 §2). |
| CL-015 | Keep an offline outbox | Mark stored ops unsent, re-mint them on the session chain at attach, and ship them. | glial attach | designed-only | glial-DL GAP-11; ClientWritesPlan §10 | Would add unsent marks to the glial store | n/a | Recorded but not fixed. Until then "an offline-first write is local-only durable, never replicated" (glial-DL GAP-11). |

## 5. replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-016 | Mint a local op on the own chain | Validate the shape and SWMR envelope, refuse a stopped chain, then build `seq`, `prev=op_hash(last)`, `lamport+1`, and CRDT `refs` from the stream heads. | client write | implemented | `crs/session.rs:154-189`; `cts/session.ts:36-61` | none | Sync | CRDT `refs` are sorted by `localeCompare` in TS (`cts/store.ts:128`) but by byte order in Rust (`crs/session.rs:131`). Locale-dependent ordering feeds the hashed op. |
| CL-017 | Apply remote ops | Preflight the whole batch's shapes, append each op to the store, and advance lamport. | node `Ops` frame | implemented | `crs/session.rs:223-236`; `crs/client.rs:142-158`; `cts/session.ts:64-80`; `cts/client.ts:140-172` | none | Sync inside the async read path | TS: when the `onOps` field is set, the binder owns the session and the client does not apply the ops (`cts/client.ts:77-79,158-162`). |
| CL-018 | Compute the op identity hash (GQ-9) | `sha256(canonical CBOR(op))`; it serves as the chain link, the status `corr` and the head hash. | internal | implemented | `crs/hash.rs:12-14`; `cts/hash.ts:9-11`; `cts/sha256.ts` | none | Sync | TS hand-rolls SHA-256 because the hash must be synchronous (`cts/sha256.ts:1-4`). The node computes it too (`chain.rs`, see LN). |
| CL-019 | Complete a subscribe's replay (R5, R7) | Match acks to subscribes in send order, then return once every acked origin head has been received or sent and answered `Ok`. | node `Heads` and `Ops` frames | implemented | `crs/answers.rs:339-511`; `cts/answers.ts:247-378` | none | Async; the subscribe waits | Matching depends on acks arriving in send order (FIFO). An ack for another zone abandons every waiting subscribe (`crs/answers.rs:366-369`). |
| CL-020 | Stop a refused chain and resume it (answer 4) | Drop a refused own op and its chain tail, refuse further appends, and resume when a subscribe of the zone completes. | node status, subscribe completion | implemented | `crs/session.rs:194-220`; `crs/answers.rs:183-187`; `crs/client.rs:260-274`; `cts/session.ts:85-96`; `cts/client.ts:428-433,502-505` | none | Sync | A TS session owned by a binder is only told (`cts/client.ts:429-431`). glial never acts on it (see CL-060). |
| CL-021 | Keep and resend unplaced ops (W5, F6) | Keep ops answered `UnknownShare`, hold later ops of their chain behind them, and resend per zone on a 1 s to 30 s backoff and after replay. | node status, timer | implemented | `crs/answers.rs:107-260,513-516`; `crs/client.rs:216-224,336-362`; `cts/answers.ts:43-198`; `cts/client.ts:467-491` | none (memory; lost on process exit) | Rust: one detached `resend_loop` task per zone, which holds `Weak<Inner>` and stops on close, connection end or a stale timer id. TS: one `setTimeout` per zone, cleared in `ended()`. | — |
| CL-022 | Fold value/log surfaces in the session | LWW value (max of lamport, origin) and an ordered log (lamport, origin, seq) over a zone's ops. | client query | implemented | `crs/session.rs:239-285`; `crs/client.rs:646-653`; `cts/fold.ts:22-62`; `cts/session.ts:99-108` | none | Sync | Rust filters by shape; TS does not, and throws on equivocation. glial folds separately (`glial/folds/`), so the same fold exists three times. |
| CL-023 | Exchange heads session-to-session | Compute chain-keyed heads, and the ops a peer with given heads is missing. | test harness | partial | `cts/session.ts:111-118`; `cts/store.ts:100-141` | none | Sync | Used only by in-process tests (`glade/client-ts/test/session.test.ts:63`). The heads map is keyed by a chain-key string, not the wire `Head`. |
| CL-024 | Announce resume heads | Send `Hello.heads` or `Subscribe.from` so the node skips what the client already holds. | client reconnect | designed-only | Clients send `[]` and `None`: `crs/client.rs:455,477`, `cts/client.ts:224,246`; Substrate R4, R7, R8 | Would need a persistent client store | n/a | The node ignores `from` on the client path "until a client keeps its store" (Substrate R8). |
| CL-025 | Release interest (Unsubscribe) | Tell the node to stop routing a zone to this connection. | glial unmount, supplier detach | designed-only | Wire `wire/generated.rs:404-407`; node arm `server.rs:241`; no client sender | none | n/a | `glial/instance.ts:188-191` only unhooks the bus. Detach in either kit sends nothing. Interest lasts until the connection ends. |
| CL-026 | Replay Glade causal refs into the CRDT text projection (glial) | Map Glade `(origin, seq)` refs to `CrdtNode` clocks with per-origin base offsets, and project `text_crdt` state. | glial ingest and mount | implemented | `glial/text_crdt.ts:176-233` | none | Sync | `Head.hash` is ignored. `glial/test/independent_admission_contract.mjs:22-30` maps seq to seq+1 instead, which differs from the base-offset mapping once history is truncated. |
| CL-027 | Replay Glade SWMR history (glial) | Sort the zone's ops by (seq, lamport) and replay snapshot, delta and reset actions through `SwmrNode`, with the origin as writer. | glial ingest and mount | implemented | `glial/swmr.ts:76-110` | none | Sync | The cross-origin sort by seq assumes a single writer (the node enforces it; see LN). |
| CL-028 | Absorb inbound ops and backfill late mounts (glial) | Feed every bus op to the session route-agnostically; route-filtered ops reach each instance; hydrate returns session ops the instance lacks. | node `Ops`, mount | implemented | `glial/session.ts:40-42,78-124`; glial-DL GAP-9 | none | Sync callbacks; unsubscribe via the returned closure | Echo suppression relies on store dedup ("appended"/"duplicate"), not on origin (`glial/store.ts:23-26`). |

## 6. consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-029 | Encode and validate the SWMR action envelope | Prefix `[version 1][action tag]` to an opaque body; refuse short, unknown-version or unknown-action payloads before send or apply. | client write and receive | implemented | `wire/swmr.rs:7-60`; `cts/swmr.ts:3-37`; `glial/swmr.ts` (its own copy) | none | Sync | Three hand-written copies (Rust, client-ts, glial). Single-writer enforcement is the node's (Substrate R1: "a second SWMR writer"). glial adds a pre-send writer check (`glial/instance.ts:135-145`). |

## 7. resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-030 | Address a zone | Name every frame and op by `(share, glade_id, key)`; an empty or absent key is the commons. | client | implemented | `crs/client.rs:475-477`; `crs/answers.rs:31-36`; `cts/store.ts:37-39`; `cts/client.ts:246` | none | Sync | Empty-key normalization is repeated in five places (`crs/supplier.rs:57-62`, `glial/supplier/index.ts:50-52`, and others). |
| CL-031 | Gate op and fold shapes | Allow op shapes value, log, swmr and crdt; fold shapes value and log; exchange only as a service; refuse stream, message and window. | client write and receive | implemented | `crs/session.rs:19-61`; `cts/shapes.ts:21-29`; `glial/shapes.ts:71-103` | none | Sync | Four vocabularies exist: wire `Shape` has 5 values (`wire/generated.rs:121-127`), glade-decl has 9 (`glade-decl-ts/src/api.ts:3`), the clients use 4, and glial has 7 delivery shapes. `require_fold_shape` is unused in production (`crs/session.rs:53`, used only in the test at `:343`). |
| CL-032 | Resolve domain and zone to wire `(share, key)` | Fill manifest share and key templates from grant identity and session params. | client mount | implemented | `gs/manifest.ts:50-70`; `demo/glial.ts:86-87,141-151` | none | Sync | An unknown placeholder collapses to `""` silently (`gs/manifest.ts:50-52`), so a missing `{self}` would turn the private key `self:{self}` into a shared `self:`. |
| CL-033 | Consume typed surface declarations | Use glade-decl `BindingDecl`, `GladeId`, `Shape`, `ShapeProfileDecl` and `ChangeEvent` types, plus glial `defineManifest` handles, as the client's surface vocabulary. | app build | implemented | `demo/manifest.ts:26-58`; `glial/manifest.ts`; imports of `@owebeeone/glade-decl` in `glial/` | none | Compile time | Clients use glade-decl as types only. glade-decl-ts also ships its own CBOR codec (`glade-decl-ts/src/cbor.ts`, `codec.ts`); see DD. |
| CL-034 | Select a CRDT shape profile | When mounting a `crdt` decl, look up its declared `ShapeProfileDecl` and accept only `text_crdt`. | glial mount | implemented | `glial/binder.ts:97-116` | none | Sync | `MountConfig.crdtProfile` is kept as a back-compat fallback (`glial/binder.ts:19-23`). |
| CL-035 | Declare the demo app's surfaces in an app file | `glade-app v1` data with bindings, a service, seeds, a revoke and a workspace, which the node loads and the clients' tests boot with. | node startup (operator) | implemented | `glade/apps/grazel-app.glade` | Node registry records (node-owned) | n/a | Kept byte-identical by hand with `grazel/apps/grazel-app.glade` (`:9-13`). Format belongs to DD and LN. |
| CL-036 | Legacy declaration skeleton | A taut schema sketch of `BindingDecl` and related types. | none | deprecated | `glade/decl/README.md:3-7`; `glade/decl/glade_decl.taut.py` | none | n/a | Superseded by the `glade-decl` contract repository and its renderings. Nothing builds from it. |

## 8. discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-037 | Locate the node endpoint | Connect to a configured `ws://host:port`. Rust remembers the endpoint for reconnect. | client startup | implemented | `crs/client.rs:412-416,667-677`; `demo/bootstrap.tsx:13-19`; `glade/demo/vite.config.ts` | none | Async | Clients do no discovery. Which node serves a share is resolved node-side (forward or claim; see LN and DD). |

## 9. transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-038 | Encode and decode typed frame messages (Rust, generated) | Native structs and enums for 15 frame types, with a bounded, fail-closed CBOR decode (depth 32, 16 MiB). | client and node | implemented | **Generated** by taut v0.10.0: `wire/generated.rs`, `wire/cbor.rs:1-2` | none | Sync | Byte parity with taut's corpus (`wire/lib.rs:28-125`). `from_cbor` reads named keys and drops unknown ones (`wire/generated.rs:235-248`). |
| CL-039 | Encode and decode frame messages (TS) | A hand-written IR-driven runtime codec that loads `glade.ir.json` at runtime. | client | partial | `cts/taut/cbor.ts`, `codec.ts`, `schema.ts:107` | none | Sync; throws | Not fail-closed. It has no depth bound (recursive `dec`, `cts/taut/cbor.ts:91-137`) and no truncation checks. Ints above 2^53 lose precision (`:84-87`). A missing field becomes `null` (`codec.ts:73`). Unknown tags are kept (`codec.ts:39-41,76-79`), unlike Rust. Taut ruled "client-ts moves later" (`taut/dev-docs/TautCheckedDecode.md:122`). |
| CL-040 | Frame a message | `[FrameType tag byte][CBOR body]`, built and split by each endpoint. | client | implemented | `crs/client.rs:57-62`; `crs/inbound.rs:31-44`; `cts/client.ts:22-40` | none | Sync | wire-rs owns no frame encode or decode; each client and the node re-implement it. The TS tag table omits tags 13 and 14. |
| CL-041 | Bound a frame's size | Refuse a frame header that claims more than 16 MiB before allocating, which ends the connection. | inbound frame | partial | `wire/frame.rs:16-30` (hand-written); `crs/ws.rs:92` | none | Sync | Rust only. client-ts has no limit, so it can send a frame the node refuses. No client chunks (see CL-049). |
| CL-042 | Decode an inbound frame whole before touching state (CD-G4) | Decode tag and message fully; a frame the client cannot take fails the waiting subscribes, and the read loop continues. | node frame | implemented | `crs/inbound.rs:31-44`; `crs/client.rs:121-137`; `cts/client.ts:129-153,510-514` | none | Async read loop | Channel frames and node-only frames are ignored (`crs/inbound.rs:19-21,42`). |
| CL-043 | Carry frames over a minimal WebSocket (Rust) | RFC 6455 client upgrade, masked binary send, unmasked binary read; ping and pong skipped. | client | partial | `crs/ws.rs:49-133` | none | Async (tokio); the writer is behind a `Mutex` | Port of the node's `ws.rs`. Uses a fixed all-zero `Sec-WebSocket-Key` and a fixed masking key (`:52,127`), whereas RFC 6455 §5.3 requires an unpredictable masking key per frame. Does not verify `Sec-WebSocket-Accept`; any response containing "101" is accepted (`:65`). Continuation frames are dropped (`:107`), so a fragmented message is corrupted. Pings are not answered. `ws://` only. |
| CL-044 | Carry frames over the platform WebSocket (TS) | Browser or Node `WebSocket` with binary arraybuffer frames. | client | implemented | `cts/client.ts:110-127,380-392` | none | Event callbacks | The node admits only loopback `Origin`s (node `ws.rs:8,154-170`; see LN). |
| CL-045 | Own the connection lifecycle | Connect, run a background read loop, fail waiters at connection end, signal a drop unless closing, and close deliberately. | client | partial | `crs/client.rs:276-298,364-372,430-442,655-663`; `cts/client.ts:110-127,375-378,519-526` | none | Rust: one spawned read task, aborted on re-establish or close; 15 separately locked fields (`crs/client.rs:90-114`). TS: `onclose`. | TS `ended()` does not fail `exWaiters` or `welcomeAcks`, so `exchange` and `hello` hang across a drop. `closing` is never reset in either client, so a closed client cannot be reused. |
| CL-046 | Reconnect to the remembered endpoint | Re-establish the socket to the last endpoint; prior waiters are answered `Unknown` or failed. | supplier reattach | partial | `crs/client.rs:419-442` | none | Async | Rust only: the TS `GladeClient` has no reconnect. Tested by `reattaches_after_node_restart` (`glade/client-rs/tests/integration.rs:282`). |
| CL-047 | Handshake the protocol version | Send `protocol: 1` in Hello. | client | partial | `crs/client.rs:452`; `cts/client.ts:223` | none | Async | Neither client checks `Welcome.protocol`, and a pre-Phase-2 node looks the same (Substrate R1 "Fails"). |
| CL-048 | Prioritize frames (`Ops.pri`) | A per-batch priority (control, interactive, bulk) for a scheduler. | client | deprecated | `wire/generated.rs:69-87,432-435`; clients send `None` (`crs/client.rs:323`, `cts/client.ts:400,411`) | none | n/a | Superseded by the FIFO session outbound that R4 and R7 require (Substrate §6, amended 2026-09-24). |
| CL-049 | Chunk large payloads | Split a payload across `Chunk{corr, index, total}` frames. | client | designed-only | `wire/generated.rs:622-627`; Substrate §6 ("chunked frames (size-capped)") | none | n/a | The wire message exists, but no client sends or reassembles chunks. |
| CL-050 | Open live channels | Directed `ChannelOpen`, `ChannelData` and `ChannelClose` streams. | client | designed-only | `wire/generated.rs:541-605`; clients ignore them (`crs/inbound.rs:19-21`); node echo only (`server.rs:300-311`) | none | n/a | Listed as P3 work in code comments (`crs/client.rs:212`). B1 covers the channel-to-authority attach (SupplierModel §8). |

## 10. client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-051 | Append and ship an op | Mint an op on the own chain and send it in an `Ops` frame, without waiting for its status. | client | partial | `crs/client.rs:495-497,511-531`; `cts/client.ts:252-256,398-413` | none | Rust async; TS sync | Rust fails fast when disconnected, without advancing the chain (`crs/client.rs:516-518`). TS advances the chain, and `ship` with no open socket hands the frame to `ws?.send`, so the op is never kept or resent (`cts/client.ts:399-402`). |
| CL-052 | Write and return the node's answer as data | `append_outcome`/`appendOutcome` and `send_ops_outcome`/`sendOpsOutcome` resolve `Accepted`, `Retained`, `NotPlaced`, `Refused` or `Unknown`. | client | implemented | `crs/client.rs:505-509,541-555`; `crs/answers.rs:40-56`; `cts/client.ts:268-286`; `cts/answers.ts:17-30` | none | Async; resolves on status or connection end | Rust uses an enum and TS a record (`ok`, `code` string). Rust consumers: glade-gyld and glade-gwz (see CN). Unused by glial and the demo. |
| CL-053 | Match op statuses by hash (R1) | Keep sent ops by hash in a bounded table (4096) until an `Error` names them by `corr`. | node `Error` frame | implemented | `crs/answers.rs:29,143-199`; `cts/answers.ts:107-161` | none | Sync | The `Error` frame is overloaded: per-op status, subscribe refusal reason and post-ack revocation, told apart only by `corr` and order. |
| CL-054 | Subscribe a zone | `subscribe`/`subscribe_outcome` send `Subscribe` and return after ack and replay, or with the refusal. | client | implemented | `crs/client.rs:466-487`; `cts/client.ts:234-249` | none | Async | Rust holds the subscribes lock across the send to keep ack order (`crs/client.rs:479-485`). A subscribe on a declared exchange registers the session as provider (see CL-061). |
| CL-055 | Request a directed exchange | Send `ExchangeReq` with a per-client `corr` (`cN`) and resolve with `ExchangeRes` as data. | client | partial | `crs/client.rs:599-608`; `cts/client.ts:362-369` | none | Async; no client timeout | Rust fails on a drop. TS hangs on a drop (`ended()` never clears `exWaiters`). Used by the demo gwz tab, grazel, glade-gyld and glade-gwz. |
| CL-056 | Listen to inbound ops and events | Fan out inbound ops, refusals, unplaced ops, zone refusals, drops and exchange requests to many listeners. | node frames | implemented | `crs/client.rs:557-636` (unbounded mpsc); `cts/client.ts:288-360` (callback sets plus the single `onOps` field) | none | Rust: a fresh `UnboundedReceiver` per call, which outlives a reconnect. TS: synchronous callbacks that return an unsubscribe. | There is no backpressure on either side. TS has two modes: setting the `onOps` field transfers session ownership to the caller (`cts/client.ts:77-79,428-433`). |
| CL-057 | Query zone liveness | Report whether an ack named the zone and nothing has refused it since. | client | implemented | `crs/client.rs:593-597`; `cts/client.ts:322-324` | none | Sync or async read | No consumer in the demo or glial. |
| CL-058 | Mount a binding onto a Glade destination (glial) | A mount whose config carries a `GladeDestination` attaches connectivity once; hydrate, subscribe and backfill run at attach. | glial mount (grip tap `gladeFor`) | implemented | `glial/binder.ts:60-95`; `glial/instance.ts:51-66,114-119`; `glial/grip/index.ts:117-119,287-289` | Reads the glial instance store | Sync; the unmount closure detaches the bus | glial depends on structural seams (`SessionLike`, `OpBus`), not on the client class (`glial/session.ts:26-49`). The production `OpBus` is demo glue (`demo/glial.ts:97-111`). |
| CL-059 | Write through a Glade destination (glial) | Preflight SWMR or CRDT, append via the session, publish on the bus and fold locally. | glial instance write | implemented | `glial/instance.ts:135-151`; `glial/session.ts:100-104` | glial store append (glial-owned) | Sync; fire-and-forget | The bus publish (`client.sendOps`) has no outcome, so glial never learns of a refusal or a non-placement. |
| CL-060 | Decide on refusals in a binder-owned session (glial) | A binder that owns its session reacts to refused and unplaced ops (drop, retry, surface). | node status | designed-only | Substrate "The client libraries" ("glial decides"); ClientWritesPlan §10 (`:890-894`) | n/a | n/a | No glial code subscribes to `onRefused`, `onUnplaced` or `onZoneRefused` (they go to the console). A refused op stays in the instance store. |

## 11. serving-supplier

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-061 | Receive and answer directed requests as the attached provider | Surface inbound `ExchangeReq` to provider handlers, and ship `ExchangeRes` with `corr` preserved. | node relays a request | implemented | `crs/client.rs:202-206,610-629`; `cts/client.ts:193-203,334-353` | none | Async | The node delivers requests only after a Subscribe on a declared exchange (`exchange.rs`, see LN). The production adapter from the TS `GladeClient` to the glial `SupplierSession` exists only in a test (`glade/client-ts/test/supplier_seam.test.ts:66-95`). |
| CL-062 | Serve a declared exchange surface | The supplier kit subscribes the surface (becoming provider), runs a handler per request, and answers failure as data. | supplier | partial | `crs/supplier.rs:161-193`; `glial/supplier/index.ts:209-257,360-363` | none | Rust: a detached task per surface with a synchronous `Fn` handler. TS: an async handler on a promise chain. | Requests are filtered by `(share, glade_id)` but not by key. The TS kit attaches even when the subscribe was refused (CL-006). |
| CL-063 | Serve a value/log surface by publishing ops | `ShareController.set` or `append` appends into the surface; inbound ops of the surface reach the source. | supplier | implemented | `crs/supplier.rs:98-120,199-221`; `glial/supplier/index.ts:259-325,369-372` | none | Rust: a detached task per surface. TS: a listener. | Rust re-subscribes a refused-stopped chain before writing (`crs/supplier.rs:296-302`); TS does not. Rust accepts swmr and crdt (`shape_of`); TS accepts only value and log (`requireFoldShapeAdapter`). |
| CL-064 | Reattach a supplier after a drop | On a drop, back off (250 ms doubling to 10 s), re-hello, reconnect and re-subscribe every serving. | link drop | partial | `crs/supplier.rs:242-278`; `glial/supplier/index.ts:419-445` | none | Rust: one detached watcher task per supplier. TS: an injectable scheduler. | The TS kit cannot reconnect: `SupplierSession` has no connect or reconnect, and its `hello` awaits a `Welcome` that never comes on a closed socket (`cts/client.ts:219-227`). Rust `ensure_hello` sets `helloed` before the hello completes (`crs/supplier.rs:231-240`). |
| CL-065 | Detach a supplier | Stop reattaching and close or unhook servings. | supplier owner | implemented | `crs/supplier.rs:226-229`; `glial/supplier/index.ts:375-393` | none | Rust closes the client and leaves spawned loops to drain (`:223-225`). TS detaches per serving and does not close the session. | Neither sends `Unsubscribe` (CL-025). Rust has no per-surface detach. |

## 12. lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-066 | Start the demo's Glade sync | Connect, hello, subscribe every manifest surface and chat group, re-ship `session.dump()`, and mark the status `live`. | app startup | partial | `demo/glade.ts:39-64`; `demo/bootstrap.tsx:19` | none | Async, run once | There is no reconnect: a later drop leaves the page `live` and stops sync for good. The re-ship is one-shot, so writes after a drop are lost to the node (CL-051). Not covered by tests (`glade/demo/test/` holds only `files.test.ts`). |
| CL-067 | Evolve the wire compatibly | Additive enum values and fields, unknown-tag handling, and protocol version. | release | partial | `wire/lib.rs:105-110` (crdt additive); `cts/taut/codec.ts:39-41,76-79`; `wire/generated.rs:235-248` | none | n/a | TS preserves unknown tags and Rust drops them. An unknown enum value is refused by both. There is no version negotiation (CL-047). |
| CL-068 | Enroll, migrate and activate clients and glial (IC-4) | Client and Glial intent, compatibility, enrollment, migration, activation and readiness for the independent stack. | operator, client | future | `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md:657-660` | n/a | n/a | Deferred out of IC-3. |

## 13. observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-069 | Report refusals, unplaced ops and zone refusals | Tell listeners; with no TS listener, warn on the console; warn on a frame not taken. | node frames | implemented | `cts/client.ts:440-465,510-514`; `crs/client.rs:228-255` | none | Sync | Rust drops a report silently when no receiver exists. `Answers::waiting()` (`crs/answers.rs:103`) is not exposed, so there are no client metrics (pending ops, resend counts). |
| CL-070 | Show connection status to the app | Expose `connecting`, `live` or `offline` to UI listeners. | client startup | partial | `demo/glade.ts:26-64` | none | Sync listeners | Set only by the startup outcome; a drop is never reflected (no `onDrop` use in the demo). |
| CL-071 | Provider status and live metrics surfaces (glial) | A single-writer `atom.oracle/v1` status and a bounded `stream.oracle/v1` metrics surface with loss and reconnect. | provider, reader | implemented | `glial/provider_status_atom.ts:71-125`; `glial/live_metrics_stream.ts` | none | Sync | glial-local only, with no Glade path: the wire `Shape` has no atom (`wire/generated.rs:121-127`) and the node refuses stream ops (Substrate R1, F3). Whether they should ride Glade is unknown. They do not reflect Glade connectivity. |

## 14. recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-072 | Resume a session after reconnect | Answer `Unknown` to ops sent on the dead connection, fail its subscribes, then resend unplaced ops and resume chains as new replays complete. | reconnect | partial | `crs/client.rs:430-442,260-274`; `crs/answers.rs:204-207`; `cts/answers.ts:192-197`; `cts/client.ts:519-526` | none | Async | TS has the state machine but no reconnect (CL-046). Ops in flight with an unknown fate are not resent automatically; R7 says to resend them to learn their fate. |
| CL-073 | Resume a reloaded tab's own chain (GAP-9) | A fresh session with a stable origin resumes seq, prev and lamport from persisted ops and the node's replay instead of forking at seq 0. | page reload | implemented | `glial/session.ts:68-98,106-124`; `demo/glial.ts:66-77,116,130`; glial-DL GAP-9 | Reads glial IndexedDB and `sessionStorage` (origin) | Sync at attach | Depends on per-tab origin identity (CL-001). |
| CL-074 | Re-send a tail the node lost | After a node OS crash loses `Ok`'d ops, push them back to the node. | node restart | designed-only | Substrate §6 "Resume ... both directions" and its 2026-09-24 amendment; R2 "Fails"; ClientWritesPlan §10 | Would need a persistent client store | n/a | Explicitly not built. Today the client's next op is refused as a gap and the chain stops (CL-020). |

## 15. admin-control-plane

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-075 | Run workspace commands and stream their output (demo) | Send a gwz verb as a JSON exchange, then subscribe and mount the run-keyed `gwz.output` log. | user (Gwz tab) | partial | `demo/gwz.ts:133-172` | none | Async | The principal travels in the payload (CL-010). Not covered by demo tests. The supplier side is glade-gwz (see CN). |

## 16. dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CL-076 | Check wire, hash and fold conformance | Golden CBOR vectors byte-for-byte, refusal tests, the op-hash oracle and the fold oracle. | test | implemented | `wire/lib.rs:28-355`; `wire/frame.rs:32-131`; `crs/hash.rs:16-40`; `glade/client-ts/test/oracle.test.ts` | none | n/a | Corpus `VECTORS` is generated (`wire/generated.rs:712-754`). |
| CL-077 | Spawn a node for integration tests | Boot the `glade-node` binary under a temporary `GLADE_HOME` or `HOME`, legacy or app form, and drive the clients over WebSocket. | test | implemented | `glade/client-rs/tests/integration.rs:44-160`; `glade/client-ts/test/integration.test.ts`, `supplier_seam.test.ts:45-63`; `glade/grip-share/test/helpers.ts` | Temporary dirs | Child processes killed in `finally` | client-ts tests import `glial/src/supplier` (a test-time cycle). |
| CL-078 | Drive a client session line by line (route probe) | A stdin and stdout CLI: subscribe, append, resend-last, log, reconnect, quit; prints events. | test, operator | implemented | `glade/client-rs/examples/route_probe.rs` | none | Async, current-thread runtime | Tested by `the_route_probe_answers_each_command_on_a_line` (`tests/integration.rs:790`). |
| CL-079 | Run the demo | Build grip-core and the node, start the node and vite, and refuse to start on a foreign port holder. | developer | partial | `glade/demo/run_demo.py`, `start-demo.sh`, `stop-demo.sh`; `glade/demo/README.md` | `.demo/` state | Foreground or detached | No tests. Default ports are 9099 and 5175. |
| CL-080 | Regenerate wire-rs | Re-render `cbor.rs` and `generated.rs` from `taut/ir/glade.taut.py` at the pinned taut. | developer | implemented | `wire/lib.rs:4-9`; `wire/cbor.rs:1-2` | none | n/a | The TS client does not regenerate; it loads `taut/corpus/glade.ir.json` at runtime, reached across repos by relative path (`demo/glial.ts:14`). |

## Production LOC

Non-blank lines including comments; inline `#[cfg(test)]` modules excluded.

| Area | Hand-written production | Generated | Tests (excluded) | Notes |
| --- | --- | --- | --- | --- |
| `glade/wire-rs` | ~104 (`lib.rs` 24, `frame.rs` 27, `swmr.rs` 53) | ~1,408 (`cbor.rs` 679, `generated.rs` 729, of which `VECTORS` 43) | ~407 inline (`lib.rs` 309, `frame.rs` 98) | Generated by taut v0.10.0. |
| `glade/client-rs/src` | ~1,854 (`client.rs` 622, `answers.rs` 486, `supplier.rs` 276, `session.rs` 260, `ws.rs` 123, `inbound.rs` 42, `lib.rs` 33, `hash.rs` 12) | 0 | ~1,054 inline, plus 792 in `tests/` | `examples/route_probe.rs` 271 (dev tooling). |
| `glade/client-ts/src` | ~1,611 (`client.ts` 480, `answers.ts` 348, `store.ts` 136, `taut/cbor.ts` 136, `session.ts` 118, `taut/schema.ts` 91, `taut/codec.ts` 88, `sha256.ts` 70, `fold.ts` 64, `swmr.ts` 31, `shapes.ts` 24, `bytes.ts` 16, `hash.ts` 9) | 0 (the taut runtime is a hand port) | 1,353 | |
| `glade/grip-share/src` | ~144 (`decl.ts` 62, `manifest.ts` 82) | 0 | 822 | `collectGladeIds`, `surfaceDecl`, `manifestCodecs` and `SharableTap` are used only by its tests. |
| `glade/demo/src` | ~1,276 TS/TSX (+189 CSS) | 0 | 26 | Scripts ~209 (excluded); `ir/workspace.taut.py` 28. |
| `glade/apps` | 1 data file (`grazel-app.glade`) | — | — | |
| `glade/decl` | 0 (deprecated sketch) | — | — | |
| glial, Glade-facing only (context) | ~509 (`session.ts` 114, `supplier/index.ts` 395), plus the Glade seam within `instance.ts` (~40) and the refs mapping in `text_crdt.ts` (~45) | 0 | n/a | glial total is ~2,792; the rest is glial-owned and out of scope. |

**Totals (hand-written client-side production, excluding glial and demo):**
about 3,710 (wire 104 + client-rs 1,854 + client-ts 1,611 + grip-share 144).
Generated: about 1,408.

## Interface inventory

| Interface | Kind | Verdict | Reason |
| --- | --- | --- | --- |
| `[FrameType tag][CBOR]` frame envelope | Wire framing | friction | No module owns it: it is rebuilt in `crs/client.rs:57-62`, `crs/inbound.rs`, `cts/client.ts:34-40` and the node. One byte of tag and a whole-frame decode leave no room for chunking or per-frame metadata. |
| `Hello` / `Welcome` | Wire message | friction | `capability` and `heads` are never sent, `protocol` is never checked, and `principal` is self-asserted. It cannot carry the possession challenge or response (CL-004). |
| `NodeHello` / `NodeWelcome` | Wire message (peer) | unknown | Peer-only and outside client scope (see LN). |
| `Subscribe` / `Unsubscribe` | Wire message | friction | `from` is unread on the client path (R8), and no client sends `Unsubscribe`. A Subscribe doubles as provider attach on exchange surfaces. |
| `Ops` / `Op` / `Head` / `StreamHeads` | Wire message | fits | Chain identity (origin, seq, prev hash, lamport, refs) and opaque payload hold up for value, log, swmr and crdt. `Ops.pri` is dead (CL-048). |
| `Heads` (as ack) | Wire message | friction | Ack meaning relies on FIFO order; a refusal is encoded as an empty list. |
| `Error` / `ErrorCode` | Wire message | friction | Overloaded across op status (`corr` = hash), subscribe refusal reason and revocation after ack. It has no key, so revocations are over-broad. `UnknownShare` means "not placed" for ops. |
| `ExchangeReq` / `ExchangeRes` | Wire message | friction | `corr` is client-chosen (`cN`). There is no slot for the B3 caller context or B1 attach epoch, and no timeout semantics on the wire. |
| `ChannelOpen` / `ChannelData` / `ChannelClose`, `Chunk` | Wire message | unknown | Defined but unused by clients (CL-049, CL-050). |
| `glade.swmr.adapter/v1` envelope | Payload adapter | fits | Two-byte versioned header; small and exact. It is copied three times, though. |
| `glade_wire::{cbor, generated}` | Rust API (generated) | fits | Fail-closed and bounded, with typed `DecodeError`; regenerated from IR. |
| `glade_wire::frame::{MAX_FRAME_BYTES, frame_len}` | Rust API | fits | A single shared limit; TS lacks it. |
| `glade_client::GladeClient` | Rust API | friction | A broad async surface (23 public methods) over one `Inner` with 15 locks. It spawns detached tasks, uses unbounded channels, offers no lifecycle handle or `close().await` join, and `closing` is permanent. |
| `glade_client::{OpOutcome, SubscribeOutcome, ZoneRefusal, OpStatus, ExchangeOutcome}` | Rust types | fits | Answers as data match Substrate R1 to R7. |
| `glade_client::answers::{Answers, Subscribes}` | Rust API (pure) | fits | Pure state machines with no socket or clock (LBT-008), and a good candidate for a functional core. They are `pub` although they are internals. |
| `glade_client::session::Session` | Rust API | friction | Duplicates node and TS store rules with weaker validation (no `prev` check). Folds are mixed into the session. |
| `glade_client::ws::{connect, WsReader, WsWriter}` | Rust API | friction | `pub` hand-rolled WebSocket with RFC gaps (CL-043). It duplicates the node's carrier. |
| `glade_client::supplier::{Supplier, SupplierConfig, SupplierSurface, ShareController, Backoff}` | Rust API | friction | No per-surface detach, a synchronous handler, stringly `shape`, detached tasks, and the hello race (CL-064). |
| `route_probe <url> <principal>` line protocol | CLI | fits | Small, line-oriented, and fit for journey tests. |
| `@glade/client-ts` `GladeClient` | TS API | friction | No reconnect, and promises that hang on a drop. The `onOps` field versus listeners is a dual ownership mode. It needs a runtime `SchemaIndex`, and has no package exports (consumers import `../../client-ts/src/*`). |
| `@glade/client-ts` `Session` / `Store` / folds / `Answers` / `Replays` | TS API | friction | Behaviour diverges from Rust (CL-013, CL-016, CL-022). |
| client-ts `taut/{cbor,codec,schema}` | TS API | friction | Not fail-closed (CL-039), a third TS codec copy (taut runtime, glade-decl-ts), and loaded from IR at runtime. |
| glial `GladeDestination` / `SessionLike` / `OpBus` / `SessionDestination` / `feedSession` | TS seam | fits | Structural and injectable; keeps glial off the carrier. There is no outcome channel back (CL-059, CL-060), and `hydrate` is optional, so behaviour varies. |
| glial `MountConfig.glade` / `glialTap({gladeFor})` | TS seam | fits | Connectivity as config per mount, which matches GDL-035. |
| glial `SupplierSession` / `Supplier` / `attachSupplier` / `ExchangeHandler` / `ShareSource` | TS seam | friction | No connect or reconnect member, so reattach cannot recover a connection. It is shape-mismatched with `GladeClient`, and the adapter lives only in a test. |
| grip-share `Scope` / `Addr` / `Manifest` / `Grant` / `manifestScope` | TS API | friction | The client-minted grant contradicts its own trust comment, and unknown placeholders collapse silently. Three exports are test-only, and `PayloadCodec`/`JSON_CODEC` are duplicated in `glial/grip/index.ts:61-66`. |
| `@owebeeone/glade-decl` types (`BindingDecl`, `GladeId`, `Shape`, `ShapeProfileDecl`, `ChangeEvent`) | TS types | fits | Clients use declaration types only; the `Shape` vocabulary is wider than the wire's (see DD). |
| `glade-app v1` file (`apps/grazel-app.glade`) | Data format | unknown | Owned by DD and LN; the demo copy is hand-synced. |

## Observations

- **Two hand-maintained clients drift.** client-rs (~1.85k) and client-ts (~1.6k) mirror one choreography with behavioural differences:
  - disconnected append (`crs/client.rs:516-518` against `cts/client.ts:399-402`);
  - waiters on a drop (`crs/client.rs:279-287` against `cts/client.ts:519-526`);
  - store validation (`crs/session.rs:83-96` against `cts/store.ts:55-76`);
  - fold shape filtering (`crs/session.rs:259-285` against `cts/fold.ts:41-62`);
  - CRDT ref ordering (`crs/session.rs:131` against `cts/store.ts:128`);
  - reconnect (Rust only);
  - supplier shapes (`crs/supplier.rs:203` against `glial/supplier/index.ts:370`).

  glial adds a third copy of folds and SWMR handling.
- **The wire contract has no owning module beyond codegen.** wire-rs owns only the generated codec, a length check and the SWMR header. Frame envelope, dispatch, op hash and the WebSocket carrier are each re-implemented per endpoint: `crs/client.rs:57-62`, `crs/inbound.rs:31-44`, `crs/hash.rs`, `crs/ws.rs` (a port of node `ws.rs`), and `cts/client.ts:22-40`. The TS side uses a hand-ported, unbounded codec (`cts/taut/cbor.ts:91-137`; `TautCheckedDecode.md:122` "client-ts moves later"). Unknown tags are handled differently in Rust and TS (`wire/generated.rs:235-248` against `cts/taut/codec.ts:76-79`).
- **No lifecycle owner in client-rs.** `GladeClient` is one `Arc<Inner>` with 15 independent `tokio::Mutex` fields and an implicit lock order ("Taken after `session`", `crs/client.rs:107-109`). Its tasks are spawned detached and never joined: the read loop (`:439`), per-zone resend loops (`:222`), the supplier watcher (`crs/supplier.rs:153`) and per-surface serve loops (`:178,210`). Fan-out uses unbounded channels (`:104-112`), and `close()` is not awaitable for completion. `abort()` on re-establish can stop `take()` between two lock scopes (`crs/client.rs:432-434,140-214`).
- **Disconnected and offline writes behave three different ways, and none reaches the node reliably.**
  - glial `mintLocal` gives 1-based seq and `prev: null`, and the op never ships (glial-DL GAP-11, `glial/instance.ts:195`).
  - TS `append` advances the chain and the frame is discarded; only the demo's one-shot `session.dump()` re-ship helps (`demo/glade.ts:54-57`).
  - Rust refuses (`crs/client.rs:516-518`).

  The demo has no reconnect, and its status stays `live` after a drop (`demo/glade.ts:39-64`).
- **The answer APIs are built but unconsumed on the TS side.** R1 to R7 and F13 exist in both clients, yet glial and the demo never call `onRefused`, `onUnplaced`, `onZoneRefused`, `*Outcome` or `live` (search of `glial/src` and `demo/src`). The glial kit treats a refused subscribe as attached (`glial/supplier/index.ts:224`), and a binder-owned session keeps building on a refused op (ClientWritesPlan `:890-894`).
- **Client identity is entirely self-asserted.**
  - Origin and principal are taken on the client's word (node `server.rs:333-336`).
  - `Hello.capability` is always null (`crs/client.rs:454`).
  - The grant is minted in the browser (`demo/manifest.ts:83-93`).
  - SWMR writer identity is "the authenticated `Op.origin`" (`wire/swmr.rs:3`), which is unauthenticated on the client path.

  The frames have no slots for possession (CL-004), caller context (CL-010) or attach epoch (CL-009), so IC-4 and B1 to B3 imply a wire change.
- **The `Error` frame and ack-order semantics are overloaded.** One `Error` shape carries per-op status (`corr` = op hash), the subscribe refusal reason and post-ack revocation. These are told apart only by `corr` presence and pending-subscribe order (`crs/answers.rs:374-424`; `cts/client.ts:179-190`). Acks are matched purely by send order (`crs/answers.rs:351-372`). The missing key makes revocation per stream rather than per zone (`crs/answers.rs:522-526`).
- **Dead or contradicted wire surface.** `Ops.pri` (always None), `Chunk`, `Channel*` (node echo only), client `Heads`, `Subscribe.from` and `Unsubscribe` are all unused by clients (CL-024, CL-025, CL-048 to CL-050). Substrate §6's 2026-09-24 amendments require FIFO and one connection per session, which contradicts the priority and chunking design these fields were added for. Because no client ever releases interest, the node keeps fanning ops to unmounted zones until disconnect.
- **The supplier reattach path is unreliable in TS and racy in Rust.**
  - TS `SupplierSession` has no reconnect, and `hello` awaits a `Welcome` that never arrives on a closed socket (`glial/supplier/index.ts:405-417,434-445`; `cts/client.ts:219-227`).
  - Rust leaves a stale `Welcome` waiter after a hello fails to send (`crs/client.rs:447-458` with `:281` against `:430-442`).
  - Rust marks `helloed` before the hello completes (`crs/supplier.rs:231-240`), so a serve during backoff can skip the principal on the new connection.
- **Packaging and dependency direction are tangled.**
  - `@glade/client-ts` has no exports; the demo and grip-share import `../../client-ts/src/*` (`demo/glial.ts:16-19`, `gs/decl.ts:12`).
  - client-ts tests import `glial/src/supplier` (`supplier_seam.test.ts:28-35`), and glial tests import `glade/client-ts/src` (`glial/test/supplier.test.ts:28-29`).
  - The demo imports `taut/corpus/glade.ir.json` across repos (`demo/glial.ts:14`).
  - The `GladeClient`-to-`SupplierSession` adapter exists only inside a test (`supplier_seam.test.ts:66-95`).
