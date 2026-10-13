# F4: client API, serving, lifecycle-ops, observability, admin and dev tooling

Merged function catalogue for category group F4: `client-api` (CLI),
`serving-supplier` (SRV), `lifecycle-ops` (OPS), `observability` (OBS),
`admin-control-plane` (ADM) and `dev-tooling` (DEV). It is built from the seven
surveys in `../survey/` under the merge rules in `README.md`. It is a read-only
merge, done 2026-10-05; no code, build, test, git or gwz command was run.

**Scope.** glial is catalogued only as a Glade client: what it needs from Glade and
how it talks to Glade. glial-internal persistence, folds and the grip adapter are
named only where they shape a Glade-facing need. Consumer rows (CN) describe the
Glade interfaces consumers depend on.

**Conventions.**
- **v1 status** is reconciled. Code wins for implemented or partial; documents can
  only add designed-only or future. Where they disagree, both are given.
- **Variants:**
  - `legacy`: `glade/node` outside `src/independent`.
  - `independent`: `glade/node/src/independent` and the IC-3 contract crates.
  - `discover`: `glade-discover`.
  - `client-rs`, `client-ts`.
  - `glial`: as a client only.
  - `contracts draft`: the draft application contracts in `glade/contracts`.
  - Consumer names: glade-gwz, glade-gyld, grazel, demo, grip-core, ggg-viz.
- **Group abbreviations** in Notes: IDT, AUZ, KEY, STO, REC, CON, SYN, TRN, DSC,
  RES, as in the README.
- **Re-filed into F4** from another category: CL-025 (CL replication-sync, now
  F-CLI-003) and TP-134 (TP transport, now F-CLI-006). Both are the client half of
  a capability whose other half is filed in F4.
- **Regrouped within F4** (the source row stayed in this group but sits under a
  different F4 category):
  - IN-066 (CLI) is in F-OBS-007.
  - TP-171 (OBS) is in F-CLI-005.
  - TP-156 (SRV) is in F-CLI-008.
  - TP-146 (CLI) is in F-OPS-030.
  - CN-038 (OPS) is in F-SRV-007.
  - TD-179 (SRV) is in F-ADM-001.
  - TP-151 (SRV) is in F-ADM-004.
  - DD-074 and DD-075 (OPS) are in F-DEV-011.
  - TP-205 (DEV) is in F-OPS-022.

**Size.** 128 merged entries from 243 source rows: 241 filed in these six
categories, plus the 2 re-filed rows.

| Category | Entries | Source rows |
| --- | --- | --- |
| client-api (CLI) | 25 | 52 |
| serving-supplier (SRV) | 29 | 51 |
| lifecycle-ops (OPS) | 30 | 58 |
| observability (OBS) | 12 | 24 |
| admin-control-plane (ADM) | 14 | 20 |
| dev-tooling (DEV) | 18 | 38 |
| **Total** | **128** | **243** |

Source rows are counted where they were merged, after regrouping.

**Status mix.** Entries are counted by the leading reconciled status: the code
status where code exists, otherwise the document status.

| Category | implemented | partial | designed-only | future |
| --- | --- | --- | --- | --- |
| CLI | 9 | 6 | 8 | 2 |
| SRV | 10 | 5 | 10 | 4 |
| OPS | 14 | 11 | 4 | 1 |
| OBS | 5 | 3 | 4 | 0 |
| ADM | 1 | 1 | 11 | 1 |
| DEV | 15 | 1 | 2 | 0 |
| **Total** | **54** | **27** | **39** | **8** |

No entry is deprecated as a whole. Deprecated parts sit inside F-SRV-001 (TD-163)
and F-SRV-025 (TD-187).

## client-api

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-CLI-001 | Client session handshake | Open a client session with `Hello{session, protocol, principal, capability, heads}` and receive `Welcome`; the session then carries subscribe, append and exchange. | client | implemented (code). Protocol check, capability and authenticated principal are not built. | legacy node (server.rs); client-rs and client-ts send Hello (CL-002, CL-047, filed IDT/TRN) | LN-069, TD-145 | none here; a named principal may append `dir.principals` (LN-009) | async; principal binding is session-scoped | `Hello.protocol` and `capability` are ignored (LN-069; CL-003, CL-047). The principal is self-asserted (LN-009, CL-002, TD-006). Rust leaves a stale Welcome waiter; TS never rejects hello on a drop (CL-002). See also IDT LN-009, CL-002, TD-006; TRN CL-047, TD-142, TD-144. |
| F-CLI-002 | Subscribe to a zone | Subscribe to `(share, glade_id, key)`: ack `Heads` per origin (R5), then the gap, then live ops. A refusal is an empty ack plus `Error` (R6). A late joiner replays the full history. | client | implemented (code: legacy wire, both clients). partial: draft `Subscriber` contract with no consumer. designed-only: honoured cursor `from`, explicit gaps, bounded fan-out (TP-140). | legacy node; client-rs and client-ts `subscribe`/`subscribe_outcome`; contracts draft `Subscriber` (IN-069). Two unreconciled API shapes. | LN-070, CL-054, TD-146, IN-069, TP-140 | reads the served store | async under the node's cut. client-rs holds its subscribes lock across the send to keep ack order (CL-054). The draft is a bounded pull (next/close). | TD-146 calls cursor replay implemented. But the node ignores `Subscribe.from` on the client path and clients send `[]`/None (CL-024; Substrate R8): late joiners get full history only because they send no heads. Ack matching relies on FIFO order (CL-019). A Subscribe on a declared exchange doubles as provider attach (F-SRV-001). TP-140 and IN-069 are the same GDL-046 draft. See also SYN LN-035, CL-019, CL-024. |
| F-CLI-003 | Release interest (Unsubscribe) | Tell the node to stop routing one zone to this session. | client (unmount, supplier detach) | partial (code: decoded, then ignored); no client sender | legacy node arm only | LN-071, CL-025 | none | n/a | The node drops `Unsubscribe` into `_ => {}`; zones end only with the session (LN-071). No client or kit sends it, so the node fans ops to unmounted zones until disconnect (CL-025). CL-025 re-filed from CL replication-sync: it is the client half of LN-071. |
| F-CLI-004 | Append ops and learn each op's fate | Mint an op on the own chain and send `Ops`. The node answers each op in order with `Error{corr = op hash}`: Ok, Retention, Equivocation, Protocol, Unauthorized or UnknownShare. Clients offer fire-and-forget or an awaited outcome (Accepted, Retained, NotPlaced, Refused, Unknown). | client, supplier | implemented (code); partial for client-ts disconnected append (CL-051) | legacy node. client-rs `append`, `append_outcome`, 4096-entry status table. client-ts `append`, `appendOutcome`. Consumers: glade-gwz fire-and-forget (CN-023); glade-gyld awaits, then resumes and retries once (CN-024). Rust and TS duplicate the logic. | LN-072, CL-051, CL-052, CL-053, CN-023, CN-024 | served store (node); node chains for consumers | async; the client resolves on status or on connection end | `Ok` is sent before any fsync (LN-027; TP-054). The `Error` frame is overloaded: op status, subscribe refusal and revocation (CL-053). Disconnected append diverges: Rust fails fast; TS advances the chain and discards the frame (CL-051). glade-gwz loses the rest of a run after one refusal (CN-023). The consumer recovery policies diverge (CN-044, REC). See also SYN CL-016, CL-020, CL-021. |
| F-CLI-005 | Honest receipts and read labels | Tell the client what each acceptance survives: memory, process restart or durable quorum. Label reads as local or current, with frontier, cut, quorum rule and persistence promise. | client | designed-only | none. Each stack means something different by a receipt: legacy `Ok` without fsync, IC-3 `LocalProcessRestart`, Raft data quorum, discover durable local acceptance (TP-054). | TD-154, TP-171 | none | n/a | No shared receipt taxonomy exists (TP observations). Today's `Ok` and client `Accepted` imply more durability than the node gives (LN-027). TP-171 was filed OBS. See also STO TP-054; CON TP-098, TP-099. |
| F-CLI-006 | Directed exchange call | Send `ExchangeReq{share, glade_id, corr, payload}` and receive the matching `ExchangeRes` as data. The answer comes from the attached provider (locally or through the claim holder), an echo, or `ok:false`. The draft adds attempt identity, outcome lookup and an honest Unknown. | client | implemented (code: legacy node, client-rs). partial: client-ts hangs on a drop; draft `Invoker` has no consumer (IN-068, TP-134). | legacy node; client-rs; client-ts; contracts draft `Invoker` (IN-068) | LN-073, CL-055, TD-147, IN-068, TP-134 | none; the design adds supplier idempotency records (TP-134) | async. Node bound: 10 s local, 12 s forwarded (LN-075, LN-077). No client timeout (CL-055). | Contradicts GladeExchangeSemantics' "no send-request/await-response" (TD observation 1; F-CLI-007). `corr` is client-chosen (`cN`). No slot for caller context or attach epoch (CL-009, CL-010; F-SRV-001). TS `ended()` never fails `exWaiters` (CL-045). TP-134 re-filed from TP transport: it is the GDL-046 `Invoker`, the same contract as IN-068. Consumers: demo, grazel, glade-gyld, glade-gwz. |
| F-CLI-007 | Request intent and attempts as records | Write an immutable `RequestIntent` (operation, target, input, reply_to, requester, ttl) into a share the provider can see. Retry with a new, superseding `RequestAttempt`; the request's identity never changes. | client, controller | designed-only | none | TD-148, TD-149 | exchange bundle: intent and attempt records | n/a | GLA-035..038. Not reconciled with the correlated RPC that was built (F-CLI-006; TD observation 1). See also CON TD-081 (attempt claim); F-SRV-015. |
| F-CLI-008 | Requester observation and attempt retention | Record what the requester definitely saw (generation, seq). Confirm response observation, retain attempts and collect diagnostics under retention. | client, supplier, timer | designed-only (TD-150); future (TP-156: GDL-006, GDL-012 open) | none | TD-150, TP-156 | ObservationRecord; attempt records | n/a | The representation is open, and minimal deployments may omit it (TD-150). Only GladeExchangeSemantics defines this plane (TD observation 10). TP-156 was filed SRV. |
| F-CLI-009 | Observe inbound ops, refusals and zone liveness | Fan out inbound ops, op refusals, unplaced ops, zone refusals, drops and exchange requests to many listeners. Report whether an acked zone is still live. | client | implemented | client-rs (a fresh unbounded mpsc per call); client-ts (callback sets plus a single `onOps` owner field). Rust and TS duplicate the logic. | CL-056, CL-057 | none | Rust receivers outlive a reconnect; TS uses synchronous callbacks; no backpressure on either side | Setting TS `onOps` transfers session ownership to the caller, a second ownership mode. Nothing in the demo or glial reads liveness (CL-057). glial never listens for refusals (F-CLI-013). See also AUZ CL-006, CL-007; F-OBS-004. |
| F-CLI-010 | Possession-challenged local append (independent) | The client sends a writer-signed request, receives a node-signed challenge, answers it, sends an unsealed Candidate bundle and receives the Accepted bundle. | client | partial | independent only: the qualification dispatch over u32-LE TCP frames | IN-065 | image `sessions`, floor guards, observations (IN-006, IN-036, IN-038) | async handler; sync session calls under a `std::Mutex` with fsyncs (IN observation 3) | No glial or browser path; enrollment is IC-4 (F-OPS-030). The client must assemble a full `TransferBundle` with evidence. A failed admission after settle leaves the obligation Missing (R5). Kept apart from F-CLI-004: different durable state and admission model. See also IDT IN-005, CL-004, TP-009; AUZ IN-008, TP-022; TRN IN-062. |
| F-CLI-011 | Resolve a declared binding | Resolve a declaration to a source or provider: an exact share, key and capability, or a typed error. | client | partial (draft contract plus fixture; no implementer or consumer) | contracts draft `BindingResolver` (glade/contracts/binding-api) | IN-067, TP-141 | none | async trait | Same crate as DD-049 (filed RES): one capability is catalogued in two groups (finding 9). Nothing produces registered `glade_decl::BindingDecl`s (DD inventory). GDL-046. |
| F-CLI-012 | Mount a binding onto a Glade destination (glial) | A glial mount whose config carries a `GladeDestination` attaches once, then hydrates, subscribes and backfills. Several instances of one decl may be live; domain hints should resolve to concrete shares. | glial mount | implemented (code, CL-058); partial per TD-151 (domain hints unresolved; private zone dropped on the glial path) | glial (`SessionLike`, `OpBus` seams); the production `OpBus` is demo glue | CL-058, TD-151 | reads the glial instance store (glial-owned) | sync; the unmount closure detaches the bus | glial depends on structural seams, not the client class. The private-zone drop is a disclosure risk (AUZ TD-029; RES CL-032, CL-034). |
| F-CLI-013 | Write through a Glade destination and act on refusals (glial) | Preflight SWMR or CRDT, append through the session, publish on the bus and fold locally. A binder-owned session should drop, retry or surface refused and unplaced ops. | glial instance write; node status | implemented (write); designed-only (refusal handling) | glial | CL-059, CL-060 | glial store append (glial-owned) | sync, fire-and-forget | The bus publish returns no outcome, so glial never learns of a refusal or a non-placement, and a refused op stays in the instance store (CL-059, CL-060; ClientWritesPlan §10). |
| F-CLI-014 | Bind tap values to Glade surfaces | Capture and apply a tap's shared value. Deliver refresh and delta `ChangeEvent`s to taps as identity deltas that tolerate reordering and conflate. | binder, glial | partial | grip-core tap hooks (`getShareValue`, `applyShareValue`, `subscribeShare`), now orphaned; glial grip adapter | CN-026, TD-152 | none | sync listeners; conflation and backpressure (GC-2) incomplete | The binder that called the grip-core hooks was deleted, and they have no production caller (CN-026). See also RES DD-038 (ChangeEvent shell); SYN CL-028. |
| F-CLI-015 | Advertise shareable taps | List the taps that declare a share so a binder can walk them; represent grip share advertisements and separate session-local from shared inputs. | binder | implemented (code: `listSharedTaps`, no production caller); future (advertisement record, TP-144) | grip-core | CN-025, TP-144 | none | sync | Its only caller, `collectGladeIds`, is test-only (CN-025). The advertisement record is retired pending GDL-029 (RES DD-042). GDL-030 is open. |
| F-CLI-016 | Resume and ship a local-first client's writes | Keep the client replica locally and resume the own chain after a reload. Hold authenticated pending intents, ship locally minted ops and recover their outcome after reconnect. Glade stays optional. | client (glial) | partial: chain resume implemented (CL-073); outbox and outcome recovery designed-only | glial (IndexedDB); client-ts session dump and hydrate (CL-014) | TD-153, TP-145, TP-148 | client store (glial-owned) | async, at attach | glial's own persistence is out of scope. What Glade must supply is resume heads and acceptance of re-minted ops. Outbox gap: offline writes stay local (CL-015; glial-DL GAP-11). IndexedDB write errors are swallowed (TP-148). Client durable intent is IC-4 (TP-145). See also STO CL-014, CL-015; REC CL-073, CL-074. |
| F-CLI-017 | Mock-to-real provider promotion | Switch a tap from a mock to a Glade-backed provider without rewriting the UI, and run fake sources locally. | developer | partial (per the research document; Grip and glial side) | grip-core, glial | TD-155 | none | n/a | RDE-010..013. No Glade code was identified. See F-DEV-018. |
| F-CLI-018 | Declaration vocabulary for client stacks | Ship types-only TS, Rust and Python renderings of glade-decl, each pinning `CONTRACT_VERSION`. | client build | implemented | glade-decl-ts, glade-decl-rs, glade-decl-py | DD-070 | none | n/a | The TS codec ships but is unreachable from the public entry (DD-039). No Python consumer. Clients use 4 shapes, the decl 9 and the wire 5 (CL-031; DD observation 2). |
| F-CLI-019 | Generated typed exchange client | Call declared exchanges through generated typed helpers (`glade.exchange(Def).request`). | client | designed-only | none | TD-156 | none | async | Would sit on F-CLI-006. See RES TD-109. |
| F-CLI-020 | Link capture and restore | Capture mounted portable refs and local atom values into a content-addressed `LinkRecord`, rejecting private refs; restore by mounting. | client | designed-only | none | TD-157 | link record in the carrying share | n/a | E-share-2. At share time the access closure mints membership-snapshot grants (AUZ). |
| F-CLI-021 | Attributed agent participation | Admit an agent through the same protocol door as a headless session, with delegated capabilities and `(principal, on_behalf_of)` attribution. It proposes an action, optionally waits for approval, acts and records an audit entry. | agent | designed-only ("designed and stubbed", TP-147) | none | TD-158, TP-147 | audit records | async | Grants are unenforced (EstateVision §4 T2). Depends on AUZ TD-017, TD-021, TP-034. |
| F-CLI-022 | Discover application declarations | Read the available bundles, facets, templates, provider capabilities and policy from the system declaration space. | client (glial) | designed-only | none | TD-159 | none | n/a | The system declaration space does not exist (RES TD-101; F-ADM-003). No client reads `dir.bindings` today (DD-048). |
| F-CLI-023 | Render principal identity | Show principals as `name·fp6`; viewer-local petnames override self-asserted names. | client UI | designed-only | none | TD-160 | petnames (account domain) | n/a | The handle registry is deferred (E-users-3). |
| F-CLI-024 | Aggregate interest | Combine several sessions' interests into one effective interest specification. | internal | future | none | TP-142 | interest state | unknown | GDL-002 is open. See RES TD-107. |
| F-CLI-025 | Source handles | A canonical handle that binds a source instance to its commands, channels, logs, views, cursors, provider and owner term. | client | future | none | TP-143 | unknown | unknown | GDL-026. For diff it is resolved as compute key = handle (RES TD-096). |

## serving-supplier

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-SRV-001 | Attach a provider to a declared surface | A supplier session sends Hello, then Subscribes a declared surface. On a value/log surface it is the claim-holding authority; on an exchange surface it becomes THE provider for `(share, glade_id)`. The ruled design checks a grant, never replaces an attachment implicitly, and advances a monotonic epoch on handoff. | supplier | implemented (code: implicit last-writer-wins attach, LN-074). That form is deprecated by ruled B1 (TD-163); the authorized epoch-fenced attach is designed-only (TD-164). | legacy node; client-rs kit and glial TS kit attach through it (F-SRV-003) | LN-074, TD-161, TD-163, TD-164, TP-150 | node in-memory `providers` map; the design adds attachment records | released at session end (server.rs:437-438) | B1 is RULED for stage-1 (GladeSupplierModel §2, §8), yet the code still silently replaces the earlier provider (exchange.rs:101). The kits expose no epoch (AUZ CL-009). The three attach paths (claim, provider map, channel) differ (TD inventory). Two instances exist, chat and gwz (TP-150). |
| F-SRV-002 | Route calls to the attached provider, failure as data | Hand each call to the provider under a node-minted correlation and relay `ExchangeRes` 1:1, bounding each call. Answer no-provider, timeout, absent claim and malformed input as typed data, and answer pending callers when the provider leaves. | node (client or peer call) | implemented | legacy node; client-rs and client-ts provider receive paths | LN-075, CL-061, TD-165 | none | one `LocalCallBound` task per call, 10 s | The node never hangs, but client-ts callers do hang on a drop (F-CLI-006). No caller context travels beside the request (AUZ CL-010, TD-035). The TS `GladeClient`-to-`SupplierSession` adapter exists only in a test (CL-061). |
| F-SRV-003 | Serve a declared exchange through the supplier kit | The kit subscribes the surface to become its provider, runs a handler per request and answers failure as data. The design calls for one shared kit with typed response wrappers, fail-closed decode, an events log and a closing result. | supplier | partial (code kits); designed-only (shared kit, TD-174) | client-rs `serve_exchange` (detached task, sync `Fn` handler); glial TS kit (async handler); used by glade-gwz and glade-gyld. Rust and TS kits duplicate the logic. | CL-062, CN-027, TD-174 | none | The sync handler blocks a tokio task: gwz for up to 30 s, gyld for up to 600 s (CN-027) | Requests are filtered by `(share, glade_id)` but not by key (CL-062). The TS kit attaches even when the subscribe was refused (AUZ CL-006). Wire `ok` is always true; success travels in the payload by convention. Each supplier re-implements run ids, environment snapshot, signal handling and the boot harness instead of the kit (CN observation 1). |
| F-SRV-004 | Serve value/log surfaces by publishing ops | As claim holder, append ops into a surface's streams, where they fold and replicate to subscribers. Consumers publish whole documents or `{path, digest, bytes}` pointers. | supplier | implemented | client-rs `ShareController` (resumes a refused chain; accepts swmr and crdt); glial TS kit (value and log only); glade-gyld raw `append_outcome` instead of the kit | CL-063, TD-162, CN-029 | node surface chains; gyld bundle `latest.json` | Rust: detached task per surface. TS: listener. gyld: spawned publication task. | Neither supplier uses `ShareController` (CN observation 2). Documents over 256 KiB are skipped, and large objects go out of band (F-SRV-013). See also SYN CN-011, CN-012. |
| F-SRV-005 | Stream long operations to a run-keyed log with a closing result | Answer a streamed request at once with `{run_id, done:false}`, append event records keyed by run or conversation, and close with a final result record that survives a provider restart. | supplier | implemented (glade-gwz, glade-gyld); designed-only (shared closing-result contract, C-gwz-4) | glade-gwz and glade-gyld share one record shape; glade-gyld also streams conversations | CN-028, CN-030, TD-173 | node `*.output` and `gyld.ask` log chains | spawned tokio task per run, best effort; model calls in `spawn_blocking` | Run ids must be unique across restarts (STO CN-007). Records of record live only in these logs, so their durability rests on Glade retention and chain integrity, which no consumer states as a requirement (CN observation 10). A `.result` view is derived (TD-173). |
| F-SRV-006 | Supplier reattach after a drop | On disconnect the node drops the provider entry and the claim lapses. The supplier backs off (250 ms doubling to 10 s), sends Hello again, reconnects and re-subscribes every serving. | supplier, link drop | partial | client-rs kit (watcher task); glial TS kit cannot reconnect | CL-064, TD-166 | claims (lapse at the lease clock) | Rust: one detached watcher per supplier. TS: injectable scheduler. | TS `SupplierSession` has no connect or reconnect, and its hello waits for a Welcome that never comes (CL-064). Rust sets `helloed` before the hello completes, so a serve during backoff can skip the principal. Reattach is only a SHOULD (GladeSupplierModel §2 item 5). It retries forever (REC CN-043). |
| F-SRV-007 | Detach and shut down a supplier | Stop reattaching and close or unhook servings. On SIGTERM or SIGINT a supplier calls `detach_all`, ends its host process trees and exits. | supplier owner, operator signal | implemented | client-rs kit; glial TS kit (per-serving detach; the session stays open); glade-gwz (`tokio::signal`); glade-gyld (`sigwait`, 5 s bound on host processes) | CL-065, CN-038 | none | `detach_all` leaves the answer and op loops to drain and does not wait for them | Neither kit sends Unsubscribe (F-CLI-003). Rust has no per-surface detach. The two suppliers handle signals differently (CN observation 1). CN-038 was filed OPS. |
| F-SRV-008 | Decide whether a glade id is a declared exchange | A glade id is an exchange surface if any `ServiceDefinition` names it or a live exchange-shaped binding exists. Then subscribes attach providers and calls route to the holder; otherwise calls are echoed. | internal (each subscribe and exchange) | implemented | legacy node | LN-076 | reads `dir.services` and `dir.bindings` (directory-owned) | sync full scan under the store mutex on every request | Same capability as DD-062 (filed DSC); it is catalogued in two groups (finding 9). App files cannot bind `exchange`, so only `service` lines create surfaces, and services are never retracted (RES DD-045). |
| F-SRV-009 | Forward an exchange to the claim holder | A call on a share held elsewhere goes on its own conversation to the holder, which answers through a synthetic session; the result is relayed back. | client, peer | implemented | legacy node | LN-077, TD-168 | none | async task `ForwardExchange`, 12 s bound | The holder checks a peer's exchange grant (AUZ LN-015); client exchanges are never checked. TD-168's "no grant check" comes from the 2026-09-21 table, which the code has since passed (TD observation 7). |
| F-SRV-010 | Forward subscriptions to the claim holder | Forward a keyed subscribe, with local heads, to the holder and relay its ops back. | node | implemented (code rows in SYN: LN-041..043) | legacy node | TD-167 | none here (the served store, under SYN) | async | The code rows are interest forwarding (LN-041), the holder serving (LN-042) and returning forwards (LN-043), all filed SYN. A dropped link is never redialed (DSC LN-061). Only TD-167 is consumed here; the lane owner may fold it into the SYN entry. |
| F-SRV-011 | Echo provider | Echo undeclared exchanges and all channel frames back to the caller. | client | partial (legacy fallback) | legacy node | LN-078 | none | sync | The code calls it the legacy echo. Channel frames have no other handler, so routing channels to the attached provider is not built (TRN TD-138, CL-050). |
| F-SRV-012 | Serve history to an authorized peer (independent) | Send each peer-requested bundle from own history: native records plus proven retained peer originals. | peer round | implemented | independent | IN-070 | reads the Records image | async send | Each request re-encodes the whole history. History serving is replication-sync vocabulary, and the image is STO/SYN state; kept here because IN filed it SRV. Lane owner may move it beside SYN IN-043..047. |
| F-SRV-013 | Deliver large objects outside surfaces | Fetch content by `BlobRef` through a declared exchange that re-authorizes at delivery and dedupes by hash. Today large values travel as pointers to an HTTP path instead. | client | partial: only a consumer side-channel exists; Glade blob fetch is designed-only | grazel `GET /gyld/<path>` serving glade-gyld pointers | CN-031, TD-180 | grazel serves `<data>/files/gyld` | blocking tiny_http thread | The side-channel bypasses Glade authorization; a hash proves integrity, not authority (TD-180). The `/gyld` base must agree in two repos. See also TRN TD-141; SYN TP-080. |
| F-SRV-014 | Provider placement records | Declare provider definitions, leased provider instances and capability-checked provider claims that follow from allocations. Notify a provider only of instances it can derive. Covers groups, affinity, failover and migration. | provider, controller | designed-only (TD-169, TD-170); future (TP-154, GDL-014) | none | TD-169, TD-170, TP-154 | provider records, leases | leased | This model never met the supplier model's attach-by-Subscribe (TD observation 6). See also F-ADM-007, F-ADM-008. |
| F-SRV-015 | Publish exchange progress and results | Publish `ProviderProgress` and `PublicationRecord`, keyed by attempt, owner term, generation and seq. | provider | designed-only | none | TD-171 | exchange bundle | n/a | The exchange-semantics plane (F-CLI-007, F-CLI-008). Only `ExchangeRes` is built. |
| F-SRV-016 | Progressive projection envelope | Publish a runtime-neutral progressive projection with generation boundaries and explicit loading, partial, stale, complete and error states. Derived outputs track pending, ready, stale, absent, denied and error per generation, and revalidate before delivery. | provider, service instance | designed-only (TD-172, TD-177); future (TP-155, GDL-003) | none | TD-172, TP-155, TD-177 | projection state; derived instances hold none | n/a | Only GladeRequirements and GladeKernel define the envelope (TD observation 10). D4 (TD-177) is its later form. A stale generation is never relabelled current. |
| F-SRV-017 | Demand-instantiated services | On an authorized routing miss, match a definition and spawn one instance per compute key; refcount viewers and tear down after a grace period at zero interest. | service manager | designed-only | none (discover has only the `ServiceManager` trait, DD-058) | TD-175 | `ServiceInstanceClaim` (global dedup) | spawn and teardown tasks; grace timer | "Traced, not yet built". See also DSC DD-058; CON TD-086, DD-028, DD-032. |
| F-SRV-018 | Sandboxed service execution | Run a service program with declared read-only inputs and no ambient filesystem, network, clock, randomness, environment or child processes; resources are bounded and errors typed. | service manager | designed-only | none | TD-176 | sandbox policy record | bounded wall time | Defining a service and authorizing its execution are separate grants (D5; AUZ DD-007). |
| F-SRV-019 | Path-free requests | Resolve a stable workspace id to a root server-side, normalise every path through safe-open, and fail closed on a mismatched root. | supplier | designed-only | none | TD-178 | id-to-root map (app-owned) | n/a | C-gwz-3, D14, E-ws-1. |
| F-SRV-020 | Compare-and-replace write | Apply coarse writes only against an expected base revision and lock, returning conflicts explicitly. | client | designed-only | none | TD-181 | workspace files | exchange | D12; `doc.save` delegates to it. |
| F-SRV-021 | Live-edit marker | Mark live editing sessions; consumers read the last saved revision unless they ask for the live generation. | supplier | designed-only | none | TD-182 | `doc.editing` | n/a | D13. |
| F-SRV-022 | Terminal session broker | Open or attach to a terminal by an unguessable session id. Output goes down the live channel and into a scrollback log with cursors and ordering. Adapters carry legacy snapshots and requests into target flows. | client, supplier | designed-only (TD-183); future (TP-157: GDL-027, GDL-028) | none | TD-183, TP-157 | `term.sessions`, `term.scrollback` | process outlives the disconnect (proposed) | Driver handoff cannot migrate a PTY (GPI-17). See CON TD-084 (driver epoch) and REC TD-211 (lossless reattach). TP-157's legacy-adapter half (GDL-028) has no other home. |
| F-SRV-023 | Chat groups | Post attributed lines to a group log. Groups are shares declared through home `dir.bindings`; edits are signed tombstone or supersede records. | client | partial (stage-1 keyed-commons groups built) | chat supplier (in-UI TS supplier, RES CN-017) | TD-184 | group log, `dir.bindings` | n/a | Group-as-share, quota and edits are design only. |
| F-SRV-024 | Quota-admitted creation | Admit and create atomically under an immutable, composition-pinned quota record, for example 50 groups per principal. | client to authority | designed-only | none | TD-185 | `ChatQuotaSettingsV1`, live-owned count | atomic | The only quota designed below the control plane (TD observation 10; F-ADM-011). |
| F-SRV-025 | gwz supplier surface grain | Derive one supplier surface per (method, capability class) from a protocol IR, with closed op enums, in place of the multiplexed `{verb,args}` allow-list exchange. | supplier, tooling | implemented (code: multiplexed allow-list, deprecated by design, TD-187); designed-only (capability-class grain, TD-186) | glade-gwz `gwz.ops` allow-list; called by the demo Gwz tab | TD-186, TD-187 | none | build time | The deprecated form is what runs (AUZ CN-006; CN-027; CL-075). The `ws.ops` façade and the `chat.decl` append are deprecated too (TD-187). |
| F-SRV-026 | Razel surfaces | Expose razel build and events as supplier surfaces. | supplier | future | none | TD-188 | n/a | n/a | Deferred until the gwz family passes its gate. |
| F-SRV-027 | External connectors | Represent CRM, messaging and similar systems as providers with source-backed content and bounded exchanges. | provider | future | none | TD-189 | n/a | n/a | Silver path; does not block the golden path. |
| F-SRV-028 | Commit and publication recovery | Recover publication after a source commit without repeating its effects. | supplier | future | none | TP-152 | supplier outbox | unknown | GPI-12; R18 is open. See CON TP-102 (external effect sinks). |
| F-SRV-029 | Source versus replica adaptation | Keep source operations and replica ingest separate; ingest never implies writeback to the source. | supplier | future | none | TP-153 | unknown | unknown | The GPI-16 split is unratified. |

## lifecycle-ops

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-OPS-001 | Parse invocation and configuration at entry | Read arguments and environment once, validate them into a node profile, and dispatch a serve form or a one-shot command. The design calls for a declared `NodeConfiguration` with no ambient vendor defaults. | operator, startup | implemented (code dispatch, LN-079); partial (the validated profile is still build residue, TP-162); designed-only (declarative configuration, TD-198) | legacy binary: legacy serve, booted profile, independent qualification and four one-shots; `GLADE_NODE_ASSEMBLED` picks the root | LN-079, TP-162, TD-198 | none | async `main`; sync parse | `Settings` is a bag of raw CLI strings that the root half-parses (LN inventory). The port is positional (CN inventory). See also DSC LN-060 (network config file); IDT LN-010 (id print commands). |
| F-OPS-002 | Launch profiles and instance naming | Launch the one node binary as profile local, peer or server; `--name` and `GLADE_HOME` resolve `<home>/sys/<name>` under the name rule. | operator | implemented (naming); partial (a profile is only a deployment label) | legacy; grazel maps `local` and `both` to local, `peer` to peer | LN-085, TD-191, CN-033 | none | sync | A profile selects only a default name. grazel assumes every profile serves WebSocket clients and meshes (CN-033), an implicit contract with the node. |
| F-OPS-003 | Start a node instance (composition root) | Load app files, boot, register apps, open the store, adopt, bind iroh, enable the mesh, dial peers, serve workspaces, bind the client listener and print `listening <port>`. | startup | implemented, duplicated | hand-written root (used by the desk, demo and grazel); sdax assembled root (`GLADE_NODE_ASSEMBLED=1`) | LN-080, LN-081 | all instance state | Hand-written: tasks detached, no stop signal, renewal never ends. Assembled: FailFast, 30 s shutdown budget, 10 s per owner. | Two copies of one start sequence and its output lines; check.sh runs every test under both roots (LN observations). The root that production users run has no orderly stop. `Server` is a set of order-dependent `OnceLock` mutators with no `stop` (LN inventory). |
| F-OPS-004 | Own spawned work and stop in order | Route every spawned task to an owner; at stop, close admission, cancel and join, release in reverse order and report a truthful outcome. | startup, shutdown | partial: implemented in the assembled root and the independent exchange service; the hand-written root detaches its tasks; the draft contract has no consumer | legacy assembled root (Sessions and Records owners, tasks.rs); independent (JoinSet plus stop flag); contracts draft `ManagedResource` | LN-082, LN-089, TP-160, IN-076, IN-078 | none | async; 14 spawn sites; inboxes unbounded (tasks.rs:103-107) | GDL-049 directs sdax-rs, an unpublished git dependency; the async DI witness DI-E01..E04 is open (TP-161). `ManagedResource` is not dyn-compatible (TP inventory). Storage is released only when no other owner remains (LN-089). client-rs has no lifecycle owner (CL observations). Conventions are for `03-LifecycleAndAsync.md`. |
| F-OPS-005 | Assemble components by dependency injection | Build the node assembly with Shaku, confined to NodeAssembly. Production resolves only `Config` and `Directory`; the independent path builds `GenuineEvidence` and `DiskHost`. | startup | partial | legacy Shaku `NodeAssembly` with fail-closed stand-ins; independent configured adapters (the default refuses) | LN-083, TP-161, IN-072 | none | sync construction; dropped after registration | `Admission`, `Sessions` and `TransportPort::push` have no production consumer. The module's `PolicyView` and `NodeSigner` are separate instances from the ones the server uses (LN observations). `DiskHost` consumes its evidence on the first open. GDL-048. |
| F-OPS-006 | Boot an instance by verifying before use | Open the instance in class order: name check, lock, keys, records set-aside and verify-as-ingest, overlay, presence, endpoint binding, one save. The design starts from a minimal bootstrap kernel that loads genesis and enters the system declaration space. | startup | implemented (boot ladder); designed-only (bootstrap kernel, TD-190); future (bootstrap and self-provisioning, TP-166) | legacy | LN-084, TD-190, TP-166 | instance directory | sync | The code has no genesis; GDL-013 is open. Bad names are refused before any write. See also STO TD-053; REC LN-094, LN-095; RES TD-099, TD-100. |
| F-OPS-007 | Migrate durable record formats | Set aside unsigned pre-4.1b records and unverifiable `home` journals, and refuse unknown formats. Changed semantics become a v2 kind beside v1; v1 is never reinterpreted. | startup, developer | implemented (set-aside); designed-only (kind-versioning rule) | legacy | LN-086, TD-197 | instance and store directories | sync | The storage-engine ladder is STO TD-062. |
| F-OPS-008 | Seal a legacy store root | Guard store opens and appends with `legacy-store.lock`. A durable `legacy-store.sealed` marker refuses all later replay and writes. | operator | implemented (only tests call it) | legacy store; independent fresh roots also write the refusal marker (STO IN-023) | LN-087, TP-164 | `legacy-store.lock`, `legacy-store.sealed` | sync; an OS file lock per append | `seal_legacy` has no production caller. Unix only. Old binaries that ignore the marker can still write (TP-164). |
| F-OPS-009 | Migrate and activate a protected store | Reconcile legacy copies, verify a baseline cut, exclude every old writer and binary, and keep a rollback fence. | operator | designed-only | none | TP-165 | baseline cut, fences | unknown | RA-012, Q4-E, BG-014. F-OPS-008 is its writer fence. |
| F-OPS-010 | Decode dry run | `decode-dry-run DIR...` decodes every op and `home` record with the fail-closed codec and reports refusals, writing nothing. | operator | implemented | legacy | LN-088 | reads only | sync one-shot | For codec upgrades. See F-DEV-016. |
| F-OPS-011 | Start the independent replica service | `--independent-config` runs the plan on the independent stack. It opens or provisions the disk session, requires a Validated load, replays the inbox before serving, accepts clients under a deadline and dials fixed peers. | operator, startup | partial (qualification only) | independent, hosted in the legacy binary and plan | LN-090, IN-074 | Records image and floor | sync open inside an async sdax acquire; JoinSet and watch-based stop | A private qualification entry; freezing it needs Surface review (TP inventory). About 190 lines of qualification dispatch sit in accept.rs and server.rs (LN LOC). |
| F-OPS-012 | Provision an independent replica | Decode the closed 12-field provisioning file (request, policy, certificates, seeds, roots, time, peers, bounds), and provision fresh data and floor roots, keys and descriptors. | operator (harness), startup | partial (development scratch provisioner; only tests write the file) | independent | IN-071, TP-163 | provisioning file (plaintext seeds) | sync | First start and restart need different files (STO IN-023). The seeds are raw (KEY IN-017). There is no operator provisioner. |
| F-OPS-013 | Genesis of a fresh independent replica | Require this node to be an allowed admitting node, then write the empty kernel state and a floor at lease 1. | startup (fresh) | implemented | independent | IN-073 | `image.0`, floor | sync | The durable state is storage-owned (STO IN-023..027). |
| F-OPS-014 | Close an independent replica | Refuse to close while any permit, parked settlement, marker, pending intent, Active guard, query, plan or non-terminal attempt remains. | shutdown | implemented | independent | IN-075 | none | sync; Pending surfaces as an I/O error at release | Close must join workers before releasing locks (IC3-DISK-006). |
| F-OPS-015 | Replica lifetime budgets | Keep guard history, inbox items and bytes, obligations and sessions finite. Exhaustion refuses, and nothing is compacted. | internal | partial (R2 open) | independent | IN-077 | floor and image | n/a | Exhaustion is estimated after about a dozen edited rounds, and obligation growth is roughly quadratic (IN observation 5). See STO IN-026, IN-029, TP-060. |
| F-OPS-016 | Wall-clock port | Provide one injected epoch-millisecond source. | internal | implemented | contracts `ClockPort`; legacy `SystemClock` | IN-079 | none | sync | Three time models exist. The legacy node bypasses the port with `sysdir::now_ms()` (LN inventory). The independent stack uses a frozen `TrustedCut` (AUZ IN-007). Discover needs mono plus wall time (TD inventory). |
| F-OPS-017 | Execute discovery effects at least once | Execute each outbox effect independently, acknowledge each success durably and keep failures replayable. | internal | implemented (logic tested against fixtures only) | discover adapter | DD-080 | outbox | sync | `EffectExecutor` has no production implementation. Discovery-internal: see DSC and STO DD-019. |
| F-OPS-018 | Schedule discovery wall-clock timers | Turn a wall-time target into a monotonic deadline; refuse scheduling while the clock is uncertain. | internal | implemented | discover | DD-081 | watermark | sync | Discovery-internal. See REC DD-086, DD-087. |
| F-OPS-019 | Preload and register app files at boot | Read every `--app` file, refuse two that name one app, and add cross-file warnings. Register each under the node id, persist, and print a summary. A refused start writes nothing. | startup | implemented, duplicated | legacy hand-written and assembled roots | DD-071, DD-072 | registry plus records.json | sync `std::fs` inside the async start | No reload and no runtime registration (F-ADM-004). Parsing and registration semantics are RES (LN-051, LN-052, DD-043, DD-047, TD-088). |
| F-OPS-020 | Version the declaration language | Load v0 app files with warnings; warn on v1 and refuse after a scheduled flip. The design versions policies, schemas, content models, exchanges, facets and bundles with compatibility, migration and rollback rules. | operator, release | partial (the flip is undecided); designed-only (system declaration versioning) | legacy app-file grammar | DD-073, TD-196 | none | n/a | `V1_WARNING_RELEASE` is `None` and the node version is 0.0.0. A node built before Step 4.3 refuses `revoke` lines (AUZ CN-004). |
| F-OPS-021 | Evolve the wire compatibly | Add enum values and fields additively, handle unknown tags and carry a protocol version. | release | partial | wire-rs drops unknown keys; client-ts keeps unknown tags | CL-067 | none | n/a | There is no version negotiation (TRN CL-047, TD-142). Rust and TS treat unknown tags differently. |
| F-OPS-022 | Release and publish packages | Publish a package once its contract stops moving, with immutable tags and a smoke-installed consumer; publish nothing before an end-to-end app exists. | operator, owner | partial (TS rendering workflow; publication status unknown); future (extraction plan) | glade-decl-ts workflow; Rust crate `publish = false`; Python installs from a checkout | DD-076, TP-205 | npm registry | n/a | The owner rule of 2026-09-24 bars publishing before an end-to-end app (TP-205), yet the TS publish workflow exists (DD-076). TP-205 was filed DEV. |
| F-OPS-023 | Package and distribute declarations | Pass app files to the node by `--app` path. The design compiles, validates, plans, estimates, signs and generates declaration packages. | operator, developer | partial (by path, hand-copied); designed-only (packages) | legacy `--app` path | DD-077, DD-078 | none | n/a | `grazel-app.glade` is hand-copied in two repos, with no hash or signature. The package toolchain's name collides with the glade-decl repo (TD inventory). See RES TD-108. |
| F-OPS-024 | Environment overlays | Apply swappable overlays for admission, ingress listeners, TLS references and join routing, and validate infrastructure policy, without changing app semantics. | operator | designed-only | none | DD-079, TD-195 | overlay records | n/a | Secret distribution is open (KEY TD-049). See TRN TD-143. |
| F-OPS-025 | Scale-mode topology | Run every plane in one process (mode 0) or split the trust, semantic-control, operational-control and data planes, without changing semantics. | operator | designed-only | none | TD-192 | n/a | n/a | The first slice targets mode 1. See RES TD-114. |
| F-OPS-026 | Service and deployment declarations | Declare `ServiceDefinition`s and versioned `DeploymentPlan`s covering instance counts, rollout, drain, rollback, placement and affinity. | operator | designed-only | none | TD-193 | system declaration space | n/a | Not the node's `ServiceDefinition{app,name,glade_id}`; the name collides. See F-ADM-010. |
| F-OPS-027 | Supervise node and supplier processes on a host | Spawn the node with a cleared environment, wait for `listening <port>`, spawn suppliers, treat node exit as fatal and stop everything on a signal. The design calls for a node agent that publishes claims, capacity and health, runs allocated processes and withdraws leases on shutdown. | host application, operator | partial: consumer-side only (grazel), and suppliers are never respawned; node agent designed-only | grazel is the only supervisor; consumer test harnesses parse the same readiness line | CN-032, CN-034, CN-035, CN-036, CN-037, TD-194 | the node writes under `GLADE_HOME` | child processes; a readiness reader thread; a 100 ms supervise tick; one `sigwait` thread | Glade owns no supervisor and no typed readiness. `listening <port>` is parsed in three places (CN-034). Suppliers spawn on that line, which assumes the app files are registered (unknown). Shutdown is neither ordered nor awaited (CN-037). A supplier that exits is never respawned, despite the log line (CN-036). The defaults reach into a sibling build tree. |
| F-OPS-028 | Configure a supplier's node and surface ids | Take the node URL and every surface id from flags whose defaults mirror the app files. | supplier, startup | implemented | glade-gwz, glade-gyld | CN-039 | none | sync parse | Nothing checks, before the first write, that a flag's id is declared or what shape it has. |
| F-OPS-029 | Start the demo's Glade sync | Connect, send Hello, subscribe every manifest surface and chat group, re-ship `session.dump()` and mark the status live. | app startup | partial | demo (client-ts) | CL-066 | none | async, run once | There is no reconnect. The status stays `live` after a drop, and writes after a drop are lost (F-OBS-005). No tests. |
| F-OPS-030 | Enroll, migrate and activate clients for independent resources (IC-4) | Client and glial durable intent, compatibility rollout, enrollment, migration, activation and readiness for the independent stack. | operator, client | future | none | CL-068, TP-146 | unknown | unknown | Deferred out of IC-3, including the browser DTO freeze (TP-146, filed CLI). Until it lands, F-CLI-010 has no browser path. |

## observability

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-OBS-001 | Operator status lines | Print start and run lines on stdout and stderr: instance, node, leases, app registered, peer, link, workspace, listening and checkpoint; for the independent stack, ready, local receive, committed and exchanged. | internal | implemented | legacy (`Console` seam); independent. Two separate line sets. | LN-091, IN-080, DD-083 | none | sync writes | Text only: no metrics, health or status query (LN-091, IN-080). Tests and grazel use the strings as an oracle. `listening <port>` doubles as a readiness protocol (F-OPS-027). |
| F-OBS-002 | Report refusals and warnings as text | Report refused peers, deferred or refused `home` chains, gap pulls, over-limit ops, a missing recovery key, a discarded `local.json` and app-file warnings with line numbers. Hosts forward child logs with prefixes. | internal, startup | implemented | legacy node; grazel forwards logs as `[node]`, `[gwz]`, `[gyld]` | LN-092, DD-082, CN-041 | none | sync; one thread per pipe in grazel | Library code also writes to stderr directly with `eprintln!` (LN observations). All of it is unstructured. |
| F-OBS-003 | Structured diagnostics | Emit diagnostics with source plane, kind, certainty and a hard, soft or ambiguous class, keeping uncertainty rather than collapsing it. Includes typed ingest verdicts and replay of node traces. | provider, internal, operator | partial: typed discovery verdicts exist but are never emitted; diagnostics plane designed-only; trace replay future | discover (`Structural`, `Governance`, `LiveCapability` verdicts) | TD-201, DD-084, CN-042 | diagnostic records | n/a | Discovery deliberately emits nothing for hostile input, so operators get no quarantine signal (DD-084). No node diagnostics log shape exists for ggg-viz to replay (CN-042). How much is core and how much provider-contributed is open (GladeExchangeSemantics §11). |
| F-OBS-004 | Client-side refusal reporting | Tell listeners of refused ops, unplaced ops and zone refusals, warning on the console when nobody listens. Suppliers print chain, seq, code and message. | client, supplier | implemented | client-rs (drops a report when no receiver exists); client-ts (console fallback); glade-gwz (stream subscription); glade-gyld (per-op verdicts) | CL-069, CN-040 | none | sync | `Answers::waiting()` is not exposed, so there are no pending-op or resend metrics (CL-069). The suppliers use two mechanisms for one need (CN-040). |
| F-OBS-005 | Connection status for the app | Expose connecting, live or offline to UI listeners. | client | partial | demo | CL-070 | none | sync listeners | Set only from the startup outcome; a drop is never reflected. |
| F-OBS-006 | Link path and relay notes | Poll each link's selected path every 250 ms and watch home-relay states through `LinkNotes`. | internal | implemented | legacy (iroh carrier) | LN-093 | none | async tasks `RelayWatch` and the link reader | `LinkNotes` fits: it is status-only and no iroh type crosses it. |
| F-OBS-007 | Report replica completeness | Combine the kernel read cut with guards, loss and obligations into `complete_local`, and report it with the outstanding obligations rather than a kernel-only flag. | timer, operator, client | partial | independent | IN-066, IN-081, TP-172 | reads image and floor | sync, inside the async serve loop | Only the idle console line uses it; there is no client read or subscription surface (IN-066, filed CLI). Every report runs a full validation (IN observation 4). "Complete" means a locally observed cut (IC3-CUT-003). |
| F-OBS-008 | Node and system status surfaces | Publish a redacted `node.status` (interest, owner, term, generation, rejoin, lag, pending versus confirmed, transport metrics, path events), plus discovery routing-table and claim-health views, as ordinary bindings. | operator, client | designed-only (TD-199, TD-202, TP-170); future (DD-085) | none | TD-199, TD-202, TP-170, DD-085 | status surfaces | periodic | `glade-sys.glade` does not exist (F-ADM-003). Transport facts would come from iroh-metrics and tracing (TP-170). |
| F-OBS-009 | Liveness and readiness | Keep node liveness, process liveness, provider readiness and health, route health and workload health separate, using leases and samples. | controller | designed-only | none | TD-203 | health samples | lease-based | Today readiness is the untyped `listening <port>` line (F-OPS-027). |
| F-OBS-010 | Cost bounds | Bound or control projection size, replay cost and upstream subscription cardinality. | internal | designed-only | none | TD-200 | none | n/a | The discovery bounds realise part of this (STO TD-058; TRN TD-140). In code, work grows with history (IN observation 4; DD observation 5). |
| F-OBS-011 | Audit to declarations | Trace every runtime execution and hot-path structure back to the declarations and decision records that caused it. | operator | designed-only | none | TD-204 | decision records | n/a | Signed admin ops form the audit log (GladeAuthzModel §3a). |
| F-OBS-012 | Provider status and metrics surfaces (glial) | A single-writer `atom.oracle/v1` status and a bounded `stream.oracle/v1` metrics surface, with loss and reconnect. | provider, reader | implemented (glial-local, no Glade path) | glial | CL-071 | none | sync | The wire `Shape` has no atom and the node refuses stream ops, so these cannot ride Glade today. Whether they should is unknown. |

## admin-control-plane

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-ADM-001 | Create a workspace | The reserved `workspace.create` exchange writes the entry and claim at the target, forwards if the target is linked, and otherwise refuses as data. The design is a durable ceremony (intent, materialized, registered, claimed, complete) that recovers forward-only from home-share logs. | client to host authority | implemented (code: records only); partial per TD-179 (the disk leg is not built) | legacy node | LN-097, TD-179 | records.json and served store (`WorkspaceEntry`, `ServeClaim`); the design adds a home-share create log | async; designed long-running and resumable | The only runtime control operation; everything else is app files plus a restart (LN-097). Repository materialization is external. Refused when a remote owner is known. TD-179 was filed SRV. |
| F-ADM-002 | Run workspace commands from a client (demo) | Send a gwz verb as a JSON exchange, then subscribe to and mount the run-keyed `gwz.output` log. | user (Gwz tab) | partial | demo | CL-075 | none | async | The principal travels in the payload (AUZ CL-010, CN-005). No demo tests. The supplier side is F-SRV-005 and F-SRV-025. |
| F-ADM-003 | Management as ordinary bindings | Ship `glade-sys.glade`, declaring bindings over the system shares (`dir.*`, `node.status`, claims) and the admin and lifecycle verbs. Operators read by subscribing, write by appending and act through admin verbs; there is no privileged plane. | operator (grip app), node | designed-only | none | DD-090, TD-224, TP-190 | home share and system shares | n/a | GDL-038 is ratified, but the file does not exist (DeclRecon A6). Client ops on `home` are refused (H-R3, AUZ LN-019), so writing by append has no path yet. Must be reconciled with a separate authorization management API (AUZ TP-037). |
| F-ADM-004 | Add declarations and suppliers to a running node | An authorized session appends `BindingDecl` and grant records at runtime and launches a supplier live, gated and attributed. This includes an operator directing an AI through a console. | client (AI), operator | future | none | DD-091, TP-151, TP-192 | declarations | unknown | The node registers only from files read at start (F-OPS-019). GladeSupplierModel §3 and GladeDeclSurface already describe runtime registration by record appends, which the code cannot do. GDL-004 and GDL-030 are open, and T2 still needs a charter (TP-192). TP-151 was filed SRV. |
| F-ADM-005 | Control-plane record families and partitioning | Model the control plane as desired records, leased observed records and decision records carrying controller, partition, term, epoch, policy version and source hashes; partition controllers with split-brain rules. | controller | designed-only (TD-214); future (TP-191: GDL-022, GDL-017) | none | TD-214, TP-191 | system declaration space | async reconcile | The kernel supplies records, leases and checks and embeds no scheduler. This model never met the supplier model (TD observation 6). See CON TD-083. |
| F-ADM-006 | Admission | Accept or reject packages, deployments, sessions and provider claims on trust, namespace, quota and infrastructure policy. | controller | designed-only | none | TD-215 | decision records | async | Related: AUZ TP-035 (provisioning authority); DSC TD-132 (namespace authority). |
| F-ADM-007 | Placement and allocation | Choose eligible nodes and publish `ServiceAllocation`, `SessionAssignment` and `ResourceAssignment`. | controller | designed-only | none | TD-216 | decision records | async | Overlaps the provider claims of F-SRV-014 and the placement grants of AUZ TD-031. |
| F-ADM-008 | Session affinity and work assignment | Declare session affinity (cache versus correctness), assignment policy and work assignments to provider instances or groups. | controller, client | designed-only | none | TD-217 | assignment records | leased | Split-brain resolution is open. |
| F-ADM-009 | Route publication | Publish and withdraw expiring routing publications and resource routes derived from assignments and claims. | controller | designed-only | none | TD-218 | route records | expiry | Separate from discovery's who-serves fold (DSC TD-115; TD inventory). |
| F-ADM-010 | Rollout, drain and rollback | Run canaries, rolling updates, drains and rollbacks from versioned plans and intents. | controller | designed-only | none | TD-219 | intent and decision records | async | The plans come from F-OPS-026. |
| F-ADM-011 | Fleet and quota control | Grow and shrink node pools, account tenant, user and package quotas, and have nodes enforce hard resource limits. | controller, node agent | designed-only | none | TD-220 | quota records | async | The quota accounting model is open. The only quota designed lower down is chat's (F-SRV-024). |
| F-ADM-012 | Compiled derived indexes | Maintain hot-path route, assignment and capability indexes derived from declarations, invalidated when they change. | internal | designed-only | none | TD-221 | derived indexes | async | The invalidation protocol is open. |
| F-ADM-013 | Console projections | Build console read surfaces (inventory, controllers, nodes, deployments, allocations, claims, routes, leases, health, decisions, quota), each referring back to its source records. | operator | designed-only | none | TD-222 | derived views | streams or snapshots | GDL-038 reduces this, at user scale, to F-ADM-003. The minimal dev target is in GladeControlPlaneConsole §Minimal Dev Target (F-DEV-018). |
| F-ADM-014 | Operator intents | Publish capability-checked, auditable intents (reconcile, drain, rollback, scale, route refresh, acknowledge diagnostic) instead of mutating state directly. | operator | designed-only | none | TD-223 | intent records | n/a | Capability groups `control.read.*` and `control.operate.*`. |

## dev-tooling

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-DEV-001 | Architecture and boundary gates | Check library classification, declared dependency edges, named traits, conformance targets and source boundaries per workspace. | developer, CI | implemented (node, contracts, glade-discover); partial (only glade-discover runs in CI; the legacy crates lack the role model) | glade/node `check.sh` (its own checker, fmt and clippy ratchets, both roots); glade/contracts `check.sh` (glade-discover's checker); glade-discover CI (also the design hash, requirement trace and fuzz) | LN-098, IN-094, DD-096, TP-200 | policy JSON | n/a | Two checkers; one CI. No CI runs the node gate, which carries a 251-hunk fmt gap and 9 clippy warnings (LN-098). LBT-001..012 (GDL-042). |
| F-DEV-002 | Process-global ratchet | Reject statics with interior mutability, thread-locals, ambient environment reads, process hooks and environment-inheriting spawns, against an allowlist that may only shrink. | developer, CI | implemented | glade/node (in check.sh); glade-decl-rs (vendored checker) | DD-098, TP-201 | allowlist JSON | n/a | The `AGENTS.md` link to ProcessGlobalsPlan.md is stale (TP-201). The legacy node still reads the wall clock and writes stderr ambiently (LN observations). |
| F-DEV-003 | Cross-language conformance vectors | Golden vectors for canonical encoding, op hash, folds, signatures, tamper rejection and declaration encodings, reproduced byte for byte in each language. | developer | implemented (wire corpus, decl corpus, hash and fold oracles); designed-only (IC-3 three-language canonical vectors, authorization `check()` corpus) | wire-rs and client-ts oracles; glade-decl renderings (26 vectors); IC-3 vectors (execution state unstated) | CL-076, DD-094, TD-227, TP-204 | corpus files | n/a | The client-ts codec is not fail-closed, so the corpus cannot show refusal parity (CL-039). There is no `check()` corpus (TD-227). |
| F-DEV-004 | Contract conformance kits | Feature-gated conformance suites for each contract, plus a bounded development storage-attempt host. | test | implemented | glade/contracts | IN-092 | none | n/a | glade-discover's seven async contracts carry their own conformance modules (DD LOC). See F-DEV-001. |
| F-DEV-005 | In-memory test compositions | An in-memory record host (`Records::in_memory`, `MemStore`), a construction observer, compile_fail doctests for missing, cyclic and ambiguous bindings, and port conformance suites. | developer | implemented | legacy | LN-099 | none | n/a | About 200 lines of doc comments carry the doctests (LN LOC). |
| F-DEV-006 | Boot a real node for integration tests | Build or spawn the glade-node binary under a temporary `GLADE_HOME` and `HOME`, in legacy or app form, away from the desk ports, and drive clients over WebSocket. | test | implemented, duplicated | glade/node actual-binary witnesses; client-rs and client-ts tests; glade-gwz, glade-gyld and grazel harnesses | IN-091, CL-077, CN-045 | temporary dirs; consumers build into `glade/node/target` | child processes killed in `finally` or by `kill_on_drop` | At least five copies. client-ts tests import `glial/src/supplier`, a test-time cycle (CL-077). Consumer builds write into the sibling repo (CN-045). |
| F-DEV-007 | Two-node in-memory harness | An in-memory link pair, `mesh::testing::meshed` and `on_carrier`, `claims::testing` fold changes, and the mesh suites. | developer | implemented | legacy | LN-100 | none | n/a | Node tests start real iroh endpoints on loopback. |
| F-DEV-008 | Probe a node as a requester | Drive a client session from a line protocol (subscribe, append, resend-last, log, reconnect, quit), or from tests that act as the desk. | test, operator | implemented | client-rs `route_probe`; consumer tests using `GladeClient` | CL-078, CN-046 | none | async, current-thread runtime | The production requesters (gryth-ui and the desk) are outside this workspace (CN-046). |
| F-DEV-009 | Run the demo | Build grip-core and the node, start the node and vite, and refuse to start on a foreign port holder. | developer | partial (no tests) | glade/demo scripts | CL-079 | `.demo/` state | foreground or detached | Default ports 9099 and 5175; 9099 is also grazel's default node port (CN-032). |
| F-DEV-010 | Regenerate code from taut IR | Regenerate the node's sysdata, wire-rs and the glade-decl renderings from their taut IR. | developer | implemented (manual) | node `sysdata.rs`; wire-rs; glade-decl Rust, TS and Python | LN-101, CL-080, DD-092 | committed generated files | n/a | Every path needs a sibling taut checkout, reached by relative path or `sys.path`. client-ts does not regenerate: it loads `glade.ir.json` at runtime across repos (CL-080). The node's record-kind table is hand-copied from the IR (KEY LN-024). |
| F-DEV-011 | Gate the declaration contract | `build.py --check` covers the IR, corpus, renderings, mirror page and pins. Each rendering's `CONTRACT_VERSION` must equal the last contract commit, and `--compat` proves v1 is a byte superset of v0. | developer | implemented (checks); partial (glade-decl, -rs and -py have no CI) | glade-decl `build.py` | DD-074, DD-075, DD-093 | git history | n/a | The design describes a CI lockstep that does not exist (DD-074). The script hard-codes the gwz sibling layout (DD inventory). DD-074 and DD-075 were filed OPS. |
| F-DEV-012 | Deterministic simulation | Run typed, seeded scenarios as data under virtual time, with link faults, clock drift, restarts, an invariant oracle and quiescence detection. | developer | implemented (code, glade-discover-sim); TD-225 records designed-only (the document lags) | discover | DD-095, TD-225, TP-202 | none | virtual time | 27 scenarios. Only discovery has a simulator; the node, the independent stack and the clients have none. madsim and turmoil were not adopted. |
| F-DEV-013 | Crash-cut and process-kill witnesses | Typed cut points for floor, slot and pair writes plus an observer hook; kill owned workers at exact cuts and compare fresh recovery with originals. | test | implemented | independent (the hook lives in production code); Raft proofs | IN-090, TP-203 | scratch roots | external process | The cut hook is a boxed `FnMut` carried in production (IN-090). |
| F-DEV-014 | Slice-profile and interop pins | Pin first-slice profile statements with tests that must reject deliberately wrong fixtures, including tests that node ops and home records cannot be discovery records. | developer | implemented | discover (`slice_profile.rs`, 14 tests) | TD-226, DD-097 | none | sync tests | Evidence that the legacy and discover record families cannot interoperate (DD observations 2, 3). |
| F-DEV-015 | Executable protocol model | Authored traces over named protocol states, with invariants INV-1..7 on routing and authorization structure, checked by vitest; no runtime link to Glade. | developer | implemented | ggg-viz (consumer repo) | CN-047, TD-228 | `ggg-viz/comments.json` | n/a | Its hand-mirrored frame vocabulary and narrower `Shape` have drifted (CN inventory). It proves structure, not computation. |
| F-DEV-016 | Malformed-input corpus | Fuzz and property-test the decoders to show no panic and no partial fold, against both the Rust and TS codecs. | developer | designed-only Glade-wide; discover has fuzz targets (DD-096) | discover fuzz only | TD-230 | none | n/a | The B2 gate. The client-ts codec is not fail-closed (CL-039) and would fail it. The operator-side counterpart is F-OPS-010. |
| F-DEV-017 | Text admission trace | An example that drives the admission core over the released text rows. | developer | implemented | contracts | IN-093 | none | n/a | Nothing to add. |
| F-DEV-018 | Developer golden path and local dev server | A GripLab slice from a mock tap to a provider-backed tap with console visibility, on a local dev server with in-memory or file-backed records, mock taps and a console. | developer | designed-only (TD-229); future (TP-206, GDL-024) | none; the closest is F-DEV-005 | TD-229, TP-206 | memory or files | n/a | The console's minimal dev target is GladeControlPlaneConsole §Minimal Dev Target. See F-CLI-017. |

## Hand-offs to other groups

These rows stay in F4 so that coverage is guaranteed. Their capability or durable
state also lives in another group, so the lane owner should add a "see also" there or
move the row.

| F4 entry | Row(s) | Other group | Reason |
| --- | --- | --- | --- |
| F-SRV-008 | LN-076 | DSC (DD-062) or RES | The same declared-exchange decision is filed under discovery by DD. Its state (`dir.services`, `dir.bindings`) is directory-owned. |
| F-SRV-010 | TD-167 | SYN (LN-041..043) | The forwarding code rows are in SYN, which owns the served store. |
| F-SRV-012 | IN-070 | SYN (IN-043..047) | Serving history is replication-sync vocabulary; the state is the Records image. |
| F-CLI-011 | IN-067, TP-141 | RES (DD-049) | The same `BindingResolver` crate is filed under resource-model by DD. |
| F-OPS-013 | IN-073 | STO (IN-023..027) | Genesis writes the image and floor that storage owns. |
| F-OPS-015 | IN-077 | STO (IN-026, IN-029, TP-060) | Capacity and retention limits. |
| F-OPS-017, F-OPS-018 | DD-080, DD-081 | DSC, STO (DD-019), REC (DD-086, DD-087) | Discovery-driver internals filed as lifecycle-ops. |
| F-OPS-019 | DD-071, DD-072 | RES (LN-051, LN-052, DD-043, DD-047, TD-088) | The boot step belongs here; the parsing and registration semantics are RES. |
| F-CLI-003 | CL-025 | SYN | Re-filed from CL replication-sync. |
| F-CLI-006 | TP-134 | TRN | Re-filed from TP transport. |

Rows outside F4 that relate to F4 entries but were **not** consumed: CL-024, CL-045,
CL-046, CL-047, CN-012, CN-043, CN-044, DD-049, DD-058, DD-062, TD-138 and LN-041..043.
They are cited in Notes as see-also.

## Coverage table

| Survey ID | Merged ID | Note |
| --- | --- | --- |
| LN-069 | F-CLI-001 |  |
| LN-070 | F-CLI-002 |  |
| LN-071 | F-CLI-003 |  |
| LN-072 | F-CLI-004 |  |
| LN-073 | F-CLI-006 |  |
| LN-074 | F-SRV-001 |  |
| LN-075 | F-SRV-002 |  |
| LN-076 | F-SRV-008 |  |
| LN-077 | F-SRV-009 |  |
| LN-078 | F-SRV-011 |  |
| LN-079 | F-OPS-001 |  |
| LN-080 | F-OPS-003 |  |
| LN-081 | F-OPS-003 |  |
| LN-082 | F-OPS-004 |  |
| LN-083 | F-OPS-005 |  |
| LN-084 | F-OPS-006 |  |
| LN-085 | F-OPS-002 |  |
| LN-086 | F-OPS-007 |  |
| LN-087 | F-OPS-008 |  |
| LN-088 | F-OPS-010 |  |
| LN-089 | F-OPS-004 |  |
| LN-090 | F-OPS-011 |  |
| LN-091 | F-OBS-001 |  |
| LN-092 | F-OBS-002 |  |
| LN-093 | F-OBS-006 |  |
| LN-097 | F-ADM-001 |  |
| LN-098 | F-DEV-001 |  |
| LN-099 | F-DEV-005 |  |
| LN-100 | F-DEV-007 |  |
| LN-101 | F-DEV-010 |  |
| IN-065 | F-CLI-010 |  |
| IN-066 | F-OBS-007 | filed client-api; regrouped |
| IN-067 | F-CLI-011 |  |
| IN-068 | F-CLI-006 |  |
| IN-069 | F-CLI-002 |  |
| IN-070 | F-SRV-012 |  |
| IN-071 | F-OPS-012 |  |
| IN-072 | F-OPS-005 |  |
| IN-073 | F-OPS-013 |  |
| IN-074 | F-OPS-011 |  |
| IN-075 | F-OPS-014 |  |
| IN-076 | F-OPS-004 |  |
| IN-077 | F-OPS-015 |  |
| IN-078 | F-OPS-004 |  |
| IN-079 | F-OPS-016 |  |
| IN-080 | F-OBS-001 |  |
| IN-081 | F-OBS-007 |  |
| IN-090 | F-DEV-013 |  |
| IN-091 | F-DEV-006 |  |
| IN-092 | F-DEV-004 |  |
| IN-093 | F-DEV-017 |  |
| IN-094 | F-DEV-001 |  |
| CL-025 | F-CLI-003 | re-filed from replication-sync |
| CL-051 | F-CLI-004 |  |
| CL-052 | F-CLI-004 |  |
| CL-053 | F-CLI-004 |  |
| CL-054 | F-CLI-002 |  |
| CL-055 | F-CLI-006 |  |
| CL-056 | F-CLI-009 |  |
| CL-057 | F-CLI-009 |  |
| CL-058 | F-CLI-012 |  |
| CL-059 | F-CLI-013 |  |
| CL-060 | F-CLI-013 |  |
| CL-061 | F-SRV-002 |  |
| CL-062 | F-SRV-003 |  |
| CL-063 | F-SRV-004 |  |
| CL-064 | F-SRV-006 |  |
| CL-065 | F-SRV-007 |  |
| CL-066 | F-OPS-029 |  |
| CL-067 | F-OPS-021 |  |
| CL-068 | F-OPS-030 |  |
| CL-069 | F-OBS-004 |  |
| CL-070 | F-OBS-005 |  |
| CL-071 | F-OBS-012 |  |
| CL-075 | F-ADM-002 |  |
| CL-076 | F-DEV-003 |  |
| CL-077 | F-DEV-006 |  |
| CL-078 | F-DEV-008 |  |
| CL-079 | F-DEV-009 |  |
| CL-080 | F-DEV-010 |  |
| CN-023 | F-CLI-004 |  |
| CN-024 | F-CLI-004 |  |
| CN-025 | F-CLI-015 |  |
| CN-026 | F-CLI-014 |  |
| CN-027 | F-SRV-003 |  |
| CN-028 | F-SRV-005 |  |
| CN-029 | F-SRV-004 |  |
| CN-030 | F-SRV-005 |  |
| CN-031 | F-SRV-013 |  |
| CN-032 | F-OPS-027 |  |
| CN-033 | F-OPS-002 |  |
| CN-034 | F-OPS-027 |  |
| CN-035 | F-OPS-027 |  |
| CN-036 | F-OPS-027 |  |
| CN-037 | F-OPS-027 |  |
| CN-038 | F-SRV-007 | filed lifecycle-ops; regrouped |
| CN-039 | F-OPS-028 |  |
| CN-040 | F-OBS-004 |  |
| CN-041 | F-OBS-002 |  |
| CN-042 | F-OBS-003 |  |
| CN-045 | F-DEV-006 |  |
| CN-046 | F-DEV-008 |  |
| CN-047 | F-DEV-015 |  |
| DD-070 | F-CLI-018 |  |
| DD-071 | F-OPS-019 |  |
| DD-072 | F-OPS-019 |  |
| DD-073 | F-OPS-020 |  |
| DD-074 | F-DEV-011 | filed lifecycle-ops; regrouped |
| DD-075 | F-DEV-011 | filed lifecycle-ops; regrouped |
| DD-076 | F-OPS-022 |  |
| DD-077 | F-OPS-023 |  |
| DD-078 | F-OPS-023 |  |
| DD-079 | F-OPS-024 |  |
| DD-080 | F-OPS-017 |  |
| DD-081 | F-OPS-018 |  |
| DD-082 | F-OBS-002 |  |
| DD-083 | F-OBS-001 |  |
| DD-084 | F-OBS-003 |  |
| DD-085 | F-OBS-008 |  |
| DD-090 | F-ADM-003 |  |
| DD-091 | F-ADM-004 |  |
| DD-092 | F-DEV-010 |  |
| DD-093 | F-DEV-011 |  |
| DD-094 | F-DEV-003 |  |
| DD-095 | F-DEV-012 |  |
| DD-096 | F-DEV-001 |  |
| DD-097 | F-DEV-014 |  |
| DD-098 | F-DEV-002 |  |
| TD-145 | F-CLI-001 |  |
| TD-146 | F-CLI-002 |  |
| TD-147 | F-CLI-006 |  |
| TD-148 | F-CLI-007 |  |
| TD-149 | F-CLI-007 |  |
| TD-150 | F-CLI-008 |  |
| TD-151 | F-CLI-012 |  |
| TD-152 | F-CLI-014 |  |
| TD-153 | F-CLI-016 |  |
| TD-154 | F-CLI-005 |  |
| TD-155 | F-CLI-017 |  |
| TD-156 | F-CLI-019 |  |
| TD-157 | F-CLI-020 |  |
| TD-158 | F-CLI-021 |  |
| TD-159 | F-CLI-022 |  |
| TD-160 | F-CLI-023 |  |
| TD-161 | F-SRV-001 |  |
| TD-162 | F-SRV-004 |  |
| TD-163 | F-SRV-001 |  |
| TD-164 | F-SRV-001 |  |
| TD-165 | F-SRV-002 |  |
| TD-166 | F-SRV-006 |  |
| TD-167 | F-SRV-010 |  |
| TD-168 | F-SRV-009 |  |
| TD-169 | F-SRV-014 |  |
| TD-170 | F-SRV-014 |  |
| TD-171 | F-SRV-015 |  |
| TD-172 | F-SRV-016 |  |
| TD-173 | F-SRV-005 |  |
| TD-174 | F-SRV-003 |  |
| TD-175 | F-SRV-017 |  |
| TD-176 | F-SRV-018 |  |
| TD-177 | F-SRV-016 |  |
| TD-178 | F-SRV-019 |  |
| TD-179 | F-ADM-001 | filed serving-supplier; regrouped |
| TD-180 | F-SRV-013 |  |
| TD-181 | F-SRV-020 |  |
| TD-182 | F-SRV-021 |  |
| TD-183 | F-SRV-022 |  |
| TD-184 | F-SRV-023 |  |
| TD-185 | F-SRV-024 |  |
| TD-186 | F-SRV-025 |  |
| TD-187 | F-SRV-025 |  |
| TD-188 | F-SRV-026 |  |
| TD-189 | F-SRV-027 |  |
| TD-190 | F-OPS-006 |  |
| TD-191 | F-OPS-002 |  |
| TD-192 | F-OPS-025 |  |
| TD-193 | F-OPS-026 |  |
| TD-194 | F-OPS-027 |  |
| TD-195 | F-OPS-024 |  |
| TD-196 | F-OPS-020 |  |
| TD-197 | F-OPS-007 |  |
| TD-198 | F-OPS-001 |  |
| TD-199 | F-OBS-008 |  |
| TD-200 | F-OBS-010 |  |
| TD-201 | F-OBS-003 |  |
| TD-202 | F-OBS-008 |  |
| TD-203 | F-OBS-009 |  |
| TD-204 | F-OBS-011 |  |
| TD-214 | F-ADM-005 |  |
| TD-215 | F-ADM-006 |  |
| TD-216 | F-ADM-007 |  |
| TD-217 | F-ADM-008 |  |
| TD-218 | F-ADM-009 |  |
| TD-219 | F-ADM-010 |  |
| TD-220 | F-ADM-011 |  |
| TD-221 | F-ADM-012 |  |
| TD-222 | F-ADM-013 |  |
| TD-223 | F-ADM-014 |  |
| TD-224 | F-ADM-003 |  |
| TD-225 | F-DEV-012 |  |
| TD-226 | F-DEV-014 |  |
| TD-227 | F-DEV-003 |  |
| TD-228 | F-DEV-015 |  |
| TD-229 | F-DEV-018 |  |
| TD-230 | F-DEV-016 |  |
| TP-134 | F-CLI-006 | re-filed from transport |
| TP-140 | F-CLI-002 |  |
| TP-141 | F-CLI-011 |  |
| TP-142 | F-CLI-024 |  |
| TP-143 | F-CLI-025 |  |
| TP-144 | F-CLI-015 |  |
| TP-145 | F-CLI-016 |  |
| TP-146 | F-OPS-030 | filed client-api; regrouped |
| TP-147 | F-CLI-021 |  |
| TP-148 | F-CLI-016 |  |
| TP-150 | F-SRV-001 |  |
| TP-151 | F-ADM-004 | filed serving-supplier; regrouped |
| TP-152 | F-SRV-028 |  |
| TP-153 | F-SRV-029 |  |
| TP-154 | F-SRV-014 |  |
| TP-155 | F-SRV-016 |  |
| TP-156 | F-CLI-008 | filed serving-supplier; regrouped |
| TP-157 | F-SRV-022 |  |
| TP-160 | F-OPS-004 |  |
| TP-161 | F-OPS-005 |  |
| TP-162 | F-OPS-001 |  |
| TP-163 | F-OPS-012 |  |
| TP-164 | F-OPS-008 |  |
| TP-165 | F-OPS-009 |  |
| TP-166 | F-OPS-006 |  |
| TP-170 | F-OBS-008 |  |
| TP-171 | F-CLI-005 | filed observability; regrouped |
| TP-172 | F-OBS-007 |  |
| TP-190 | F-ADM-003 |  |
| TP-191 | F-ADM-005 |  |
| TP-192 | F-ADM-004 |  |
| TP-200 | F-DEV-001 |  |
| TP-201 | F-DEV-002 |  |
| TP-202 | F-DEV-012 |  |
| TP-203 | F-DEV-013 |  |
| TP-204 | F-DEV-003 |  |
| TP-205 | F-OPS-022 | filed dev-tooling; regrouped |
| TP-206 | F-DEV-018 |  |

## Cross-survey findings

1. **The ruled supplier attach is not in the code.**
   - B1 overturns last-writer-wins attach for stage-1. It requires a grant check and an
     epoch-fenced handoff (GladeSupplierModel §2, §8; TD-164).
   - The node still silently replaces the provider (LN-074; exchange.rs:101). The kits
     expose no epoch (CL-009), and channels reach only the echo provider (LN-078,
     TD-138).
   - TD-163 marks the running form deprecated, while its successor is designed-only.
   - Entries: F-SRV-001, F-SRV-011.
2. **There are three exchange models, and none is reconciled.**
   - **Built:** a correlated RPC with node-bounded failure as data (LN-073, LN-075,
     CL-055, TD-147, TD-165).
   - **Designed:** GladeExchangeSemantics record planes (intent, attempts,
     observation, progress, publication), with an explicit "no
     send-request/await-response" (TD-148..150, TD-171, TP-156; TD observation 1).
   - **Drafted:** the GDL-046 `Invoker`, with attempt identity and an honest Unknown
     (IN-068, TP-134).
   - None carries a caller context or attach epoch (CL-009, CL-010, TD-035, CN-005).
   - Entries: F-CLI-006 to F-CLI-008, F-SRV-015.
3. **Client-api behaviour is duplicated, and the copies diverge.**
   - client-rs, client-ts and the two supplier kits differ on:
     - disconnected append (CL-051);
     - waiters on a drop (CL-055, CL-045);
     - reconnect, which is Rust-only (CL-046);
     - supplier reattach (CL-064);
     - attaching after a refused subscribe (CL-062, CL-006);
     - supplier shapes (CL-063).
   - Consumers re-implement scaffolding the kit lacks (CN observation 1) and choose
     opposite write disciplines (CN-023 against CN-024).
   - The synchronous exchange handler blocks a runtime task for up to 600 s (CN-027).
   - Entries: F-CLI-004, F-CLI-006, F-SRV-003, F-SRV-006.
4. **Wire surface exists but the node ignores it, and a document says it works.**
   - `Unsubscribe` is decoded and dropped (LN-071), and no client sends it (CL-025).
   - `Subscribe.from` and `Hello.heads` are ignored on the client path (CL-024;
     Substrate R8), yet TD-146 records cursor replay as implemented.
   - `Hello.protocol` and `capability` are never checked (LN-069, CL-047, CL-003).
   - Entries: F-CLI-001 to F-CLI-003.
5. **The production start path owns its lifecycle least.**
   - Two composition roots duplicate one start sequence (LN-080, LN-081). The
     hand-written root, which the desk, demo and grazel run, detaches its tasks and has
     no stop.
   - Only the assembled root and the independent exchange service meet TP-160's
     owned-work and orderly-stop obligation (LN-089, IN-076). The `ManagedResource`
     draft has no consumer (IN-078).
   - client-rs has no lifecycle owner (CL observations). grazel stops children
     without ordering or waiting, and never respawns a supplier (CN-036, CN-037).
   - Entries: F-OPS-003, F-OPS-004, F-OPS-027.
6. **Observability is untyped text, and every structured design is unbuilt.**
   - Status and refusals are stdout and stderr lines (LN-091, LN-092, IN-080, DD-082).
     Tests and grazel parse them as an oracle and as the readiness protocol; the
     readiness line is parsed in three places (CN-034).
   - There is no metric, health or status query (LN-091, CL-069). Discovery
     deliberately emits nothing for hostile input (DD-084).
   - `node.status`, kernel-state exposure, health and the diagnostics plane are all
     designed-only (TD-199, TD-201..203, TP-170).
   - Entries: F-OBS-001 to F-OBS-003, F-OBS-008, F-OBS-009.
7. **Management is ruled as bindings, but it is absent from the code and contradicted
   by the write path.**
   - The only runtime control operation is `workspace.create` (LN-097). Grants,
     declarations and services change only through edited files and a restart (LN-018,
     DD-072).
   - GDL-038 makes management ordinary bindings in `glade-sys.glade` (DD-090, TD-224,
     TP-190). The file does not exist, and the node refuses client ops on `home`
     (LN-019), so writing through appends has no path.
   - GladeSupplierModel §3 and GladeDeclSurface describe runtime registration by
     appends, while DD-091 records it as future.
   - The full control-plane design (TD-214..223) never meets the supplier model (TD
     observation 6).
   - Entries: F-ADM-001, F-ADM-003 to F-ADM-005.
8. **Receipts over-promise, and the word means four things.**
   - The node answers `Ok` before any fsync (LN-072, LN-027), and clients surface it as
     `Accepted` (CL-052).
   - IC-3 means `LocalProcessRestart`, Raft means a data quorum, and discover means
     durable local acceptance (TP-054).
   - Honest receipts and read labels are designed-only (TD-154, TP-171).
   - Entries: F-CLI-004, F-CLI-005.
9. **Five capabilities are catalogued in two groups.**
   - LN-076 (SRV) and DD-062 (DSC) are the same declared-exchange decision.
   - IN-067 and TP-141 (CLI) and DD-049 (RES) are the same `BindingResolver`.
   - TD-167 (SRV) restates LN-041..043 (SYN).
   - IN-070's history serving is filed SRV, but it is SYN by vocabulary.
   - CN-043 (REC) is the consumer view of CL-064 and TD-166 (SRV).

   The lane owner should keep each pair once; see the hand-off table.
10. **Two client write models exist, with no bridge between them.**
    - Legacy clients append over `Ops` with a self-asserted origin and principal
      (F-CLI-004; CL-001, LN-009).
    - The independent stack admits only possession-challenged appends. They use a
      separate u32 TCP framing and are reached only through the qualification dispatch
      (IN-065, IN-062).
    - The wire has no challenge frame (CL-004), and client and glial enrollment is
      deferred to IC-4 (CL-068, TP-146).
    - So glial, the only real client, cannot reach an independent resource.
    - Entries: F-CLI-010, F-OPS-030.
