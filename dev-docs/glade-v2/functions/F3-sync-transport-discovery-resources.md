# F3: replication-sync, transport, discovery-membership, resource-model

Merged catalogue for category group F3, built from the seven surveys in `../survey/`
under the rules in `README.md`. Date 2026-10-05. Read-only merge: no code, build,
test or git/GWZ state was touched. Two facts were checked against sources to settle
merge questions: `SyncStart` occurs only under `glade-discover/crates` (not
`glade/node/src` or `glade/wire-rs/src`), and the word "credit" does not occur under
`glade/node/src/independent`.

**Conventions.**
- **v1 status** is reconciled: code (LN, IN, CL, CN, DD code rows) wins for
  implemented or partial; documents (TD, TP, design rows) add designed-only or
  future. Where they disagree both are given. "implemented (discover)" means the
  code exists only in the glade-discover crates, which no Glade crate depends on
  (DD-064).
- **Variants**: legacy (`glade/node` outside `independent`), independent (IC-3
  stack), discover (glade-discover), client-rs, client-ts, glial, consumer, or
  `—` when nothing is built.
- `F-AUZ`, `F-IDT`, `F-STO`, `F-CON`, `F-CLI`, `F-SRV`, `F-OPS`, `F-OBS`, `F-REC`,
  `F-ADM`, `F-DEV`, `F-KEY` in Notes point to the other groups' catalogues; the
  survey ID named beside them is the row they own.
- Rows re-filed into this group from another category, and rows kept here that
  another group may also claim, are marked in the coverage table.

## replication-sync (SYN)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-SYN-001 | Local fan-out | After each append, queue the op once to every session subscribed to its zone except its origin, after that session's ack. | internal (append) | implemented | legacy | LN-036 | none | async; holds the cut; per-session unbounded queues | The two-lane `OutQueue` has no production caller (see F-TRN-013). No backpressure anywhere on this path (LN observations). |
| F-SYN-002 | Resume a subscription from announced heads | On subscribe, send the zone's ops above the per-origin heads the subscriber announced or already holds, so it skips what it has. | client (subscribe, reconnect) | implemented (node); designed-only (clients never announce heads) | legacy node; client-rs and client-ts send `[]`/`None`; client-ts heads diff (tests only) | LN-035, CL-024, CL-023 | reads served store; client side would need a persistent client store | async, under the cut | Heads are taken on the client's word (LN-035). The node ignores `Subscribe.from` on the client path "until a client keeps its store" (Substrate R8). CL-023 keys heads by a chain-key string, not the wire `Head`. See also TD-146, LN-070 (F-CLI) and CL-074 (F-REC). |
| F-SYN-003 | Complete a subscribe's replay (client) | Match acks to subscribes in send order, then return once every acked origin head has been received or sent and answered. | node `Heads` and `Ops` frames | implemented | client-rs, client-ts | CL-019 | none | async; the subscribe waits | Ack matching relies on FIFO order; an ack for another zone abandons every waiting subscribe (CL-019). Consumers rely on this as an implicit contract (CN-011; CN observation 5). Conflicts with TD-103's rule that cursors are never inferred from delivery order (F-RES-031). |
| F-SYN-004 | Forward local interest to the claim holder | A local subscribe on a share a linked node holds opens one conversation per zone to the holder with local heads, ingests its ops locally and fans them out; the forward's end or refusal is told to subscribers. | client (subscribe) | implemented | legacy | LN-041, TD-063, TD-167 | served store | async task `ForwardInterest`; deduplicated per zone | TD-167 re-filed from TD serving-supplier. No redial when the link drops (LN-061). TD-063 records cross-node application writes to the holder as partial; forwarded writes are LN-049 (F-CON). GladeMetadataExposureTable C10 recorded no grant check on serve; code now checks peer reads (LN-013, F-AUZ). |
| F-SYN-005 | Serve a forwarded interest at the holder | At the claim holder, register the peer conversation as a subscriber, send ack and gap in chunks (64 ops or 1 MiB), then live fan-out until END. | peer | implemented | legacy | LN-042 | reads served store | async inbound-conversation task; per-stream queue unbounded | Read grant check is LN-013 (F-AUZ). The same conversation carries the peer's writes (LN-049, F-CON). |
| F-SYN-006 | Re-forward interest when a route returns | After a pull lands records, re-forward every locally subscribed zone that now routes to that peer. | internal | implemented | legacy | LN-043 | none | async | Fires only after a pull; dropped links are never redialed (LN-061). |
| F-SYN-007 | Connect-time home anti-entropy | After peer HELLO, each end pulls the other's `home` gap: send heads, ingest ops (checkpoints first) until END. | peer (connect) | implemented; one deprecated variant | legacy conversation pull (current); legacy `peer.rs` `serve_sync`/`pull_sync` over u32 framing (deprecated, tests only; successor is the conversation pull) | LN-037, LN-044, TD-064, TP-070, TP-074 | served store `home` journals; per-origin chains and checkpoints | async, link-owned tasks | Scoped to `home`; app shares move by interest (F-SYN-004). Rejected chains are reported but never re-fetched from another peer, though `SyncOutcome` says a caller should (LN-037); healing is TD-210 (F-REC). TP-070 (GladeBuyBuildMatrix R8) names this round `SyncStart/SyncOps/SyncEnd`, but those messages exist only in glade-discover (F-SYN-022). Chain checks and equivocation proofs are LN-028/LN-029 (F-STO); signed checkpoints ruled (AZ-12, TP-074). Peers can write directory records (TD-064, C25). |
| F-SYN-008 | Push minted home records | After each own directory write, send the new ops to every live link on a one-frame conversation; receivers ingest and never re-push. | internal (own directory write) | implemented | legacy | LN-038 | receiver's served store | async, queue-only, best effort | Transitive gossip deferred (LN-038; F-SYN-037). Unauthenticated client Hellos can mint `dir.principals` records that this push spreads to every peer (LN-009, F-IDT). |
| F-SYN-009 | Gap-triggered home pull | When a pushed record is refused as a gap, pull the pusher's `home` at once, one pull per pusher, repeating while chains stay short. | peer | implemented | legacy | LN-039 | served store | async task `GapPull` | — |
| F-SYN-010 | Seed the served home replica | Land the registry snapshot's ops in the served store so `home` is served as an ordinary share. | startup (adoption) | implemented | legacy | LN-040 | served store `home` journals | async | Creates the second copy of the directory beside records.json (LN observation 1; LN-032, F-STO). |
| F-SYN-011 | Mint a local op on the own chain | Validate shape and SWMR envelope, refuse a stopped chain, then build seq, prev hash, lamport+1 and CRDT refs from the stream heads. | client write | implemented | client-rs, client-ts | CL-016 | none | sync | Defect: CRDT `refs` are sorted by `localeCompare` in TS and by byte order in Rust, and the order feeds the op hash (CL-016). Store rules differ by language (CL-013, F-STO). glial's offline `mintLocal` gives 1-based seq and null prev and never ships (glial-DL GAP-11). |
| F-SYN-012 | Apply remote ops to a client session | Preflight a batch's shapes, append each op to the session store and advance lamport. | node `Ops` frame | implemented | client-rs, client-ts | CL-017 | none (memory) | sync inside the async read path | TS: when `onOps` is set the binder owns the session and the client does not apply the ops, a dual ownership mode (CL-017, CL-056). |
| F-SYN-013 | Compute the op identity hash | `sha256` of the canonical CBOR op (unsigned canonical bytes for discovery) serves as chain link, status `corr` and head hash. | internal | implemented | node (`chain.rs`), client-rs, client-ts (hand-rolled synchronous SHA-256), discover (`op_hash`, `RecordId{stream, origin, seq}`) | CL-018, DD-067 | none | sync, pure | Computed in four places. DD-067 matches taut's Op hash vectors and is recomputed on every call (CQ-02). DD-067 re-filed from DD transport. |
| F-SYN-014 | Resume own write chain from the node's replay | Before a first write, or after a refusal, learn the node's head of the own chain by subscribing, drop a refused op and its tail, and continue seq, prev and lamport. | client write, node refusal | implemented | client-rs (session stop and resume; kit `resume_surface`), client-ts (a binder-owned session is only told), glade-gyld writer (consumer copy) | CL-020, CN-011 | reads node chain heads | sync (client); async with a tokio Mutex held across the replay (glade-gyld) | glade-gyld duplicates the kit (CN-011); glade-gwz never resumes and loses the rest of a run after one refusal (CN-023, CN-044). glial never acts on refusals (CL-060). Root cause: a stable self-chosen origin plus persistent chains (CN-001; CN observation 2). Tab reload resume is CL-073 (F-REC). |
| F-SYN-015 | Keep and resend unplaced ops | Keep ops answered `UnknownShare`, hold their chain's later ops behind them, and resend per zone on a 1 s to 30 s backoff and after replay. | node status, timer | implemented | client-rs, client-ts | CL-021 | none (memory; lost on exit) | Rust: detached `resend_loop` per zone holding `Weak<Inner>`, stops on close or drop; TS: `setTimeout` per zone, cleared in `ended()` | Resume after reconnect is CL-072 (F-REC). |
| F-SYN-016 | Fold and deliver by shape | Fold value surfaces LWW by (lamport, origin) and logs by (lamport, origin, seq); deliver each shape by its semantics: value latest, log deltas after a cursor, swmr snapshot/delta/reset, crdt deltas, stream live-only. | client query, internal | implemented (value and log folds); partial (per-shape delivery) | client-rs, client-ts, glial `folds/` (three copies); glade-gyld reads by folding | CL-022, CN-013, TD-069 | none (client memory) | sync | Rust filters by shape; TS does not and throws on equivocation (CL-022). Atom and stream ride separate glial adapters, not Glade (TD-069, CL-071). Consumers depend on LWW semantics without a contract (CN observation 5). The only production consumer read is glade-gyld's transcript replay (CN-013). |
| F-SYN-017 | Release interest (Unsubscribe) | Tell the node to stop routing a zone to this connection. | glial unmount, supplier detach | designed-only (clients); node side partial | — | CL-025 | none | n/a | No client sends `Unsubscribe`, and the node decodes and ignores it (LN-071, F-CLI), so ops fan out to unmounted zones until disconnect (CL observation 7). |
| F-SYN-018 | Converge and project text CRDT history | Converge concurrent text edits (element ids, anchored inserts, tombstones, deterministic sibling order, idempotent replay), mapping Glade (origin, seq) refs to CRDT clocks with per-origin base offsets. | client (glial ingest, mount) | implemented (glial projection); partial (Glade transport and declaration integration) | glial | CL-026, TD-070 | CRDT op set (client) | sync | `text_crdt.profile/v1` is released; integration waits on the GSC-07 gate (TD-070). `Head.hash` is ignored, and a glial test maps seq to seq+1 instead of base offsets (CL-026). Independent admission validates the same profile (IN-057, F-RES-015). |
| F-SYN-019 | Replay SWMR history and range interest | Replay a zone's snapshot, delta and reset actions in (seq, lamport) order with the origin as writer; a `{from,len}` range refines interest and ships the window before the backfill, never mixing generations. | client (glial ingest, mount) | implemented (glial replay); partial (range interest) | glial | CL-027, TD-074 | snapshot generation | sync replay; priority-scheduled delivery (design) | The cross-origin sort assumes one writer, which the node enforces (LN-056, F-RES-011). TD-074 cites a built scheduler (SubstrateV1 §6), but `OutQueue` has no production caller (F-TRN-013). The SWMR envelope is CL-029 (F-CON). |
| F-SYN-020 | Absorb inbound ops and backfill late mounts (glial) | Feed every bus op to the session route-agnostically, deliver route-filtered ops to each instance, and hydrate an instance with session ops it lacks. | node `Ops`, mount | implemented | glial | CL-028 | none | sync callbacks; unsubscribe by returned closure | Echo suppression relies on store dedup, not origin (CL-028). |
| F-SYN-021 | Republish value surfaces at supplier attach | After serving starts, publish the latest build again (or run the first build), dropping stale publications by `latest.json`. | glade-gyld (startup, after a build) | implemented | consumer (glade-gyld) | CN-012 | node value chains; bundle `latest.json` | spawned task; resume all, then write | Correct only under value LWW by (lamport, origin) and (origin, seq) dedup. Surface serving is TD-162 (F-SRV). |
| F-SYN-022 | Directory anti-entropy round (discover) | The initiator sends `SyncStart(heads)`; the responder streams missing ops in byte-bounded chunks then `SyncEnd`; only the active correlated round folds; a timeout retries the same SyncId up to a budget, then marks the round Stale. | timer (gossip tick), peer | implemented (discover) | discover | DD-024, DD-025, TD-065 | retained set via ingest; rounds in memory | sync, pure kernel; retries via Schedule effects | Not wired into the node (DD-064). Completed and stale rounds are never evicted (CQ-03). A third anti-entropy protocol beside F-SYN-007 and F-SYN-024. |
| F-SYN-023 | Schedule anti-entropy rounds per peer | On a timer, start a round per configured peer: discover gossips to every peer; independent dials peers whose last synced snapshot differs from the current history digest (at most 16 tasks, one accept in flight). | timer | implemented (discover); partial (independent, R3) | discover, independent | DD-026, IN-051 | none | discover: Schedule effects; independent: JoinSet with a stop flag | Two schedulers for one need. Independent: R3 open, a failed round retries every tick with backoff only for busy collisions, and the whole history is encoded every tick (IN-051). Discover fan-out is a fixed BTreeSet prefix (CQ-09). |
| F-SYN-024 | Independent CRDT exchange round | On one link: a single trusted observation, signed HELLO, ready/busy, inventory, request, bundle exchange and classification; negotiate the independent channel and retry on reconnect. | timer (dial), peer (accept) | partial (IC-3 qualification only; aggregate NO-GO) | independent | IN-043, TP-076 | inbox and inventory obligations in Records images, via guards and observations | async; send and receive halves joined; link closed on failure; workers under sdax | TP-076 designs credit-based backpressure ("refuses credit/ack until input retained"); IN reports only busy refusal (IN-055) and a dial cap (IN-051). An interrupted guarded receive is permanent loss, open for IC-4 (TP-185). HELLO authentication is IN-004 (F-IDT). |
| F-SYN-025 | Exchange signed inventories | Build the own inventory (native history plus proven retained peer bundles, as bounded refs) and receive the peer's signed header and page under an inventory guard, checking manifest, counts and bounds. | peer round | implemented | independent | IN-044, IN-045 | reads image; observation retained | sync build and validate; async receive | One page only; everything re-encoded per call; the inventory number is tied to the local `guard_high_water` (IN-044; IN interface inventory). |
| F-SYN-026 | Determine and request missing records | Compute refs missing from the own inventory, send them as a request page, and check the peer's request against the own inventory. | peer round | partial (R5) | independent; core frontier anti-entropy (unused) | IN-046, IN-052 | `page` guard observation; kernel state | async | R5 open: rejected refs are never excluded, so a refused bundle is requested again (IN-046). The core's `ObserveFrontier`/`OfferMissing` are a parallel design that Records ignores (IN-052). |
| F-SYN-027 | Receive and offer requested bundles | Receive each requested bundle under a bundle guard, require it in an earlier full inventory, check receipt and facts, and offer it to the kernel. | peer round | implemented | independent | IN-047 | observation + kernel state | async receive; sync offer | — |
| F-SYN-028 | Serve history bundles to a peer | Send each peer-requested bundle from own history: native records plus proven retained peer originals. | peer round | implemented | independent | IN-070 | reads image | async send | Re-filed from IN serving-supplier: history serving is this category. Each request re-encodes the whole history (IN-070). Replica-holder authorization is IN-011 (F-AUZ). Legacy counterparts: F-SYN-005 (app shares), F-SYN-007 (home). |
| F-SYN-029 | Admit peer history (pure core) | Historically verify a received candidate, check dependencies and quarantine, keep fork evidence only when both rivals qualify, and stage accepted, candidate or security batches. | internal | implemented | independent (crdt-admission-core) | IN-048, IN-049 | kernel state | pure | `step` clones the whole State per event (IN-013). Historical verification itself is IN-010 (F-AUZ). |
| F-SYN-030 | Account obligations and completeness | Mark each expected ref Retained (native or proven peer custody) or Missing, and report combined completeness without clearing sticky kernel incompleteness. | internal | partial (R5) | independent | IN-050, TP-078 | image `obligations` | sync, at checkpoint | R5: `Rejected` and `Loss` are never produced, so a refused ref stays Missing (IN-050). "Complete" means a locally observed cut (IC3-CUT-003). Each settle re-classifies the whole inbox; obligation growth is roughly quadratic (IN observation 4; TP-060). Related rows: IN-066 (F-CLI), IN-089 (F-REC), TP-172 (F-OBS). |
| F-SYN-031 | Generic replica sync contract (draft) | Read pages of operations after a cursor and ingest operations. | — | partial (contract and volatile fixture only) | glade/contracts `sync-api` | IN-053 | none | async trait | No implementation or consumer. Overlaps F-SYN-024 and discover's drafts (GDL-044..046). |
| F-SYN-032 | Pre-consumption ingress guard | Durably establish a bounded receive guard before consuming any peer or client history, then settle it with the exact observation or as permanent loss. | internal (Records) | partial | independent | TP-077 | floor guard ledger; coupled images | begin, settle, abandon; join before abandon | Durable state belongs to F-STO, where IN-036..IN-041 implement the guard; kept here because TP files it as sync. Settlement of uncertainty (R2, R3) is deferred to one design (ReviewCycle D7). |
| F-SYN-033 | Admit locally authored CRDT edits while partitioned | Accept valid locally authored CRDT edits without connectivity, each resource an independent instance. | client via node | partial | independent | TP-075 | Records image | serialized per instance | Same capability as IN-013 (F-AUZ) and IN-065 (F-CLI); the lane owner may fold this row there. IC-3 aggregate NO-GO, R2/R3/R5 open (ReviewCycle D7). GDL-054..057. |
| F-SYN-034 | Verify-as-ingest | Reject malformed, unsigned, bad-chain or duplicate ops before folding; keep structural, publish-authority and live-capability verdicts separate; hold claims awaiting proof; quarantine evidence and re-request the gap. | peer | implemented (discover); partial (node) | discover (three-verdict ingest); legacy (home envelope and chain checks); independent (historical verify, F-SYN-029) | TD-066, TD-067 | quarantine; retained set and `unresolved` index | per op | The node uses the fail-open legacy codec except for policy streams (SP-R1), accepts an absent `prev` off `home` (LN-028), and does not re-request a rejected gap (LN-037). Related rows elsewhere: LN-024 (F-KEY), LN-028/LN-029 (F-STO), DD-009 (F-AUZ), DD-084 (F-OBS). |
| F-SYN-035 | CRDT compaction | Compact tombstones only behind a causal checkpoint acknowledged past the frontier. | internal | designed-only | — | TD-071 | CRDT history | n/a | IC-3 runs `full-history-no-gc/v1` (IN-001) with a finite lifetime (IN-077); GC is an IC-4 decision (TP-060). |
| F-SYN-036 | Mergeable preference profile | Let authorized replicas accept preference edits while disconnected and merge them under a declared rule on reconnect. | client | designed-only (TD-073); future (TP-079: merge rule open) | — | TD-073, TP-079 | per-replica state | n/a | RC-002, RC-003, GDL-054. Per-field LWW is only a candidate. |
| F-SYN-037 | Change-announcement overlay | Announce share changes between rounds on per-share gossip topics; the sync round stays the repair path. | peer | future | — | TD-075, TP-071 | none | unknown | Ruled out of v1 (`dissemination = sync_round_only`). iroh-gossip is 0.x and would make metadata exposure and traffic budgets live (TP-071). |
| F-SYN-038 | Dissemination scope and metadata exposure | Decide which nodes may receive a share's records, and limit what an ungranted node or relay learns (granted-shares filter, opaque ids or policy-zone split). | owner (policy), peer sync | future | — | TP-072, TP-073 | n/a | per sync round | Open: I-2 `scope_model` (lean node_trust), R8 `metadata_exposure`, GDL-010. Partial enforcement lives in F-AUZ rows TD-039 (`granted_shares_only`) and LN-013; the grant table still replicates whole. |

## transport (TRN)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-TRN-001 | Peer carrier port | Bind, dial, accept and close an endpoint; send, receive and close a link carrying remote transport id, channel binding and bounds. | internal | implemented (code); designed-only (TD-137 records a components gap) | glade/contracts `carrier-api`, implemented by the iroh adapter | IN-064, TD-137 | none | async `PortFuture`; cancellation stated; close by value | Used by the legacy mesh and the IC-3 rounds. Discovery has two other send traits (F-TRN-017); which one the carrier implements is undecided (TD interface inventory). |
| F-TRN-002 | iroh QUIC peer carrier | Carry frames node to node over iroh QUIC: bind configured sockets, dial every address, accept with a 10 s first-word bound, u32-length frames on one bidi stream, TLS-exporter channel binding, close with a 3 s drain. | peer | implemented | shared by legacy and independent | LN-065, TD-133, TP-130 | none | async; links tracked weakly | Code uses ALPN `glade/carrier/1` and preamble `gcl1`; TD-133 (IrohGladeMapping) designs `glade/node/1` with a stream per interest or sync round, while code multiplexes conversations on one stream (F-TRN-004). Portmapper and address lookup are off. Version pin open (TP-130 lean 1.2). |
| F-TRN-003 | Relay posture | Fall back to relays when direct paths fail; `relay n0` opts into n0's production relays and relay-URL peer addresses. | operator | partial (code: n0 opt-in); future (posture decision) | legacy | LN-066, TD-134, TP-132 | configuration | n/a | No automated relay crossing test (LN-066). Documents disagree: TD-134 says n0 relays were ruled for the first slice (2026-09-22); TP-132 leans self-hosted (Q1 `relay_posture`); IrohGladeMapping recommends self-hosting. Path and relay notes are LN-093 (F-OBS). |
| F-TRN-004 | Peer-link framing and conversations | Frame messages on a peer link: legacy multiplexes numbered conversations (5-byte header with FRAME, END, RESET; one writer and one reader task; at most 100 peer-opened); independent rounds send bounded frames with per-call deadlines on the whole link. | peer | implemented | legacy (conversations); independent (whole-link round framing) | LN-067, IN-061 | none | async; legacy tasks via the caller's Spawn; independent timeout closes the link | Two framings over one `CarrierLink`, plus F-TRN-023 and the deprecated `peer.rs` driver (LN-044). Legacy writer queue is unbounded and the no-lock-across-receive rule is comment-only (LN-067). Conversation kind is implied by the first frame and unknown openers are silently reset (LN interface inventory). |
| F-TRN-005 | Peer link table | Keep the newest link per peer node id, unlink at its end unless replaced, and poll the selected path every 250 ms. | peer | implemented | legacy | LN-068 | none | async reader task | Lost links are never redialed (LN-061). |
| F-TRN-006 | Bind the channel into the peer handshake | Derive the TLS exporter under a fixed label and sign it into each HELLO. | peer round | implemented | independent (`glade/ic3/node-exchange/v1`); legacy signs exporter bytes in `NodeHello` (LN-007, F-IDT) | IN-063 | none | sync | HELLO authentication itself is F-IDT (LN-007, IN-004, TD-007, TP-003). |
| F-TRN-007 | Client WebSocket carrier | Carry client frames over WebSocket: the node runs a hand-rolled RFC 6455 server on 127.0.0.1, client-rs ports it, client-ts uses the platform WebSocket, and suppliers connect over loopback. | client | implemented (node, client-ts); partial (client-rs RFC gaps; no TLS or authentication) | legacy node server; client-rs; client-ts; consumers glade-gwz and glade-gyld | LN-063, CL-043, CL-044, CN-022, TD-135, TP-131 | none | async; node writer task per session, aborted at end; client-rs writer behind a Mutex | Hand-rolled twice. client-rs: fixed all-zero key and masking key, `Sec-WebSocket-Accept` unchecked, continuation frames dropped, pings unanswered (CL-043). Node: FIN and continuation ignored, no ping/pong (LN-063). The `CarrierPort` WS adapter is a fail-closed stand-in (LN-063). Origin check is LN-020 (F-AUZ). Plaintext and loopback-only (TD-135, C13). The only carrier consumers use (CN-022). |
| F-TRN-008 | Client connection lifecycle | Connect, run a background read loop, fail waiters at connection end, signal a drop, close deliberately and, in Rust, re-establish to the remembered endpoint. | client | partial | client-rs (with reconnect); client-ts (no reconnect) | CL-045, CL-046 | none | client-rs: one spawned read task, aborted on re-establish or close, 15 separately locked fields; TS: `onclose` | TS `ended()` leaves `exchange` and `hello` waiters hanging, and `closing` is never reset (CL-045). Without TS reconnect, the demo (CL-066) and the TS supplier kit (CL-064) cannot recover. Session resume after reconnect is CL-072 (F-REC). |
| F-TRN-009 | Typed wire message codec | Encode and decode the 15 frame message types with bounded, fail-closed CBOR. | client, node | implemented (Rust, generated); partial (TS) | wire-rs generated by taut (node, client-rs); client-ts hand-ported runtime codec | CL-038, CL-039 | none | sync | The TS codec is not fail-closed: no depth bound or truncation checks, ints above 2^53 lose precision, missing fields become null, and unknown tags are kept while Rust drops them (CL-039). TS loads `glade.ir.json` at runtime across repos (CL-080). |
| F-TRN-010 | Frame envelope and fail-closed frame decode | Build and split `[tag byte][CBOR body]` frames, and decode each inbound frame whole before touching state; never panic or partly fold. | client, peer | implemented (node, client-rs); partial (client-ts; B2 gate unmet) | node `frame.rs`; client-rs; client-ts | LN-064, CL-040, CL-042, TD-068 | none | sync; client async read loop | No module owns the envelope; each endpoint re-implements it, and the TS tag table omits tags 13 and 14 (CL-040). The node drops an undecodable client frame without a reply (LN-064). TD-068 (B2) also covers persisted and replayed input and requires one malformed-input corpus against Rust and TS. TD-068 re-filed from TD replication-sync. |
| F-TRN-011 | Bound frame and message sizes | Refuse a frame claiming over 16 MiB before allocating, and enforce record, message, key, chunk, fan-out and per-ingress bounds with typed rejects. | inbound frame | partial | node and client-rs (16 MiB); client-ts none | CL-041, TD-140 | none | sync | client-ts can send a frame the node refuses (CL-041). Discovery's 16 KiB/1 MiB/4 KiB caps are DD-017 (F-STO). GLA-072, R2-12. |
| F-TRN-012 | Protocol version handshake and negotiation | Send a protocol version at Hello and negotiate among several protocol versions (ALPNs) on one endpoint. | client, peer connect | partial (version 1 sent, never checked); designed-only (negotiation) | client-rs, client-ts | CL-047, TD-142 | none | async | No endpoint checks `Welcome.protocol`; the node ignores `Hello.protocol` (LN-069, F-CLI); peer HELLO carries one global number with no negotiation (LN-007, IN-004). Wire evolution rules are CL-067 (F-OPS); declaration feature negotiation is F-RES-029. |
| F-TRN-013 | Traffic lanes, priority and budgets | Schedule control, interactive and bulk lanes with strict priority, and allocate queues, bandwidth and decode budget under hostile peers. | internal | partial (two-lane `OutQueue` unit-tested, no production caller); deprecated wire field | legacy `router::OutQueue`; wire `Ops.pri` (deprecated, always None) | CL-048, TD-139, TP-133 | none | async queue | Contradiction: CL-048 records `Ops.pri` superseded by the FIFO session outbound (Substrate §6 amendment 2026-09-24); TD-139 says the scheduler is built; TP-133 and LN-036 say it is not wired. Every node and client queue is unbounded (LN observations; CL-056). QUIC does not prioritise streams. GPI-03, R5. |
| F-TRN-014 | Chunk large frames | Split a payload across `Chunk{corr, index, total}` frames. | client | designed-only | — | CL-049 | none | n/a | The wire message exists, the node refuses `Chunk` (LN-064), and no client sends or reassembles it. The FIFO amendment contradicts the chunking design (CL observation 7). See F-TRN-015. |
| F-TRN-015 | Bulk content transfer | Move verified, resumable, content-addressed large payloads (iroh-blobs behind a port), admitting each request through `check()`. | provider, client, peer | future | — | TD-141, TP-080 | blob store | async, resumable | Gated on the first bulk supplier (Q5). Today large objects bypass Glade through grazel's HTTP path with digest pointers (CN-029, CN-031, F-SRV). TP-080 re-filed from TP replication-sync. |
| F-TRN-016 | Live channel routing | Route `ChannelOpen`, `ChannelData` and `ChannelClose` by (share, glade_id, key) one-to-one to the attached authority provider and back; never replicated. | client to provider | partial (node echoes only); designed-only (clients) | legacy echo | CL-050, TD-138 | none (never replicated) | async stream | The node routes channel frames only to the echo provider (LN-078, F-SRV), and clients ignore them. Channel-to-authority attach is B1 (TD-164, F-SRV). |
| F-TRN-017 | Discovery transport send with typed outcome | Map gossip effects to sends and inbound messages to Deliver events, reporting each send as LocalAcceptance, Unavailable, Rejected or OutcomeUnknown. | internal, peer | partial (adapter and contract only; no production transport) | discover adapter `Transport` (sync); discover `transport-api` (async) | DD-068, DD-069, TD-136 | durable outbox (retry) | sync `&mut self` adapter vs async lazy contract | Two traits named `Transport` for one need. The adapter's `GossipSend{Sent, Failed}` cannot express OutcomeUnknown (TD-136). TR-001..004, GDL-044. |
| F-TRN-018 | Discovery protocol codec | Encode and decode `SignedOp` (Op fields 1–10 plus signature 11), versioned `DirectoryRecord` `{1:1, 2:kind, 3:body}`, `StreamHead` and `WireMsg` as canonical CBOR, rejecting non-canonical, unknown or oversize input. | peer, internal | implemented (discover) | discover | DD-066, TD-122 | directory records | sync, pure | Hand-written (1,111 lines) beside a taut schema that neither generates nor checks it. Not interoperable with node sysdata or Glade wire ops: field 11 is required and `Shape` has only value, log and stream (DD-066, DD-097, SP-R4). TD-122 re-filed from TD discovery-membership. |
| F-TRN-019 | Network class mapping | Declare class of service and network class as policy, which environment overlays map to ports, relays and QoS. | operator | designed-only | — | TD-143 | overlay | n/a | GladeDistributedControlPlane only. |
| F-TRN-020 | Wire security slots | Carry principal, capability_ref and policy_ref on SUBSCRIBE, APPEND, HEADS, EXCHANGE and CHANNEL, and a transport-binding slot on HELLO. | client, peer | partial (only `Hello{principal, capability}`, never filled) | — | TD-144 | none | n/a | `Hello.capability` is always null (CL-003, F-IDT). No slot exists for the possession challenge (CL-004), caller context (CL-010, TD-035) or attach epoch (CL-009), and `Op` has no signature field (SP-P3). IC-4 and B1–B3 imply a wire change. D26. |
| F-TRN-021 | Directed invocation with attempt identity | Invoke a correlated EXCHANGE with attempt identity, outcome lookup and an honest Unknown. | client to supplier | partial (correlated exchange without attempt identity) | legacy `ExchangeReq`/`ExchangeRes`; draft `Invoker` | TP-134 | supplier idempotency records | async | Belongs with LN-073, CL-055, TD-147 and IN-068 (F-CLI); the lane owner may fold it there. GladeExchangeSemantics forbids transport reply routing while GladeSupplierModel specifies it (TD observation 1). GPI-11, R17, GDL-046. |
| F-TRN-022 | Raft message carrier | Carry Raft protocol messages over an authenticated transport. | peer | future | — | TP-135 | none | unknown | The proofs use controlled in-memory delivery (Q4-D). |
| F-TRN-023 | Local-append client framing | Send and receive u32-LE length-prefixed frames on a raw TCP stream for the local-append protocol. | client | implemented (qualification dispatch only) | independent | IN-062 | none | async | A third framing beside F-TRN-004's two. The protocol on top is IN-065 (F-CLI). |

## discovery-membership (DSC)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-DSC-001 | Discover what exists through the home-share directory | Clients and peers learn workspaces, claims, services and principals by subscribing to or pulling `home` like any share, and list workspaces with claim, liveness and eligible hosts. | client, peer | implemented; partial against design (selection by stable id) | legacy | LN-057, TD-131 | served store; `dir.workspaces` | async | No registry RPC. `RegistryApi` queries `replicas_of`, `nodes_of` and `grants_for` have no production caller (LN-057). Selection by stable id is ruled (E-ws-1) but not built (TD-131). |
| F-DSC-002 | Node presence | First boot appends a `NodeRecord` (node id, operator) and a `home` `ServeClaim` at epoch 1. | startup | implemented | legacy | LN-058 | records.json `dir.nodes`, `dir.claims` | sync | Operator binding is TD-009 (F-IDT). |
| F-DSC-003 | Decide where a share's traffic goes (legacy who-serves) | Fold `home` claims (highest live epoch, then lower node id, expiry at the reader's clock) and decide Local, Forward(holder) or Absent(reason) for a subscribe; absence is answered as data. | client, internal | implemented | legacy | LN-059, TD-115 | reads served store `dir.claims` | async decision over a sync fold | Consults no grant (SP-R4). Reads the wall clock directly (LN-059). The claim-holder fold exists three times (LN-048, F-CON). Answers the same question as F-DSC-004 with different rules; cutover is F-DSC-005. |
| F-DSC-004 | Authorized route query (discover) | Project live claims filtered by expiry, plane authority and revocation, then answer each Route with exactly one Reply: Matched{node} for the exact slot's winner, or NoClaim. | node trusted ingress | implemented (discover); not wired into the node | discover | DD-055, DD-056, TD-116, TD-118, TP-120 | retained set (read) | sync, pure; one Reply per Route | NoClaim is also the answer while the clock is uncertain (SP-C2). Matching is exact slot equality (Design §6); GladeDiscoveryModel §6's most-specific fallback is not in the core and whether a caller retries a less specific slot is unknown (DD-056). Every op is fully decoded per call and revocation rescans all records (CQ-02). `discovery_fold` decided. |
| F-DSC-005 | Cut node routing over to glade-discover | Drive the discovery kernel through explicit adapters in place of the node's own registry fold. | node | designed-only | — | DD-064 | — | — | Nothing in the workspace depends on a glade-discover crate, and the two `CapabilityGrant` kinds are mutually unrepresentable (DD observation 3, DD-097). |
| F-DSC-006 | Suppress duplicate route requests | Replay the first terminal answer for a repeated (IngressId, Corr) from a bounded cache; admission errors are not cached; `close_ingress` evicts. | client | implemented (discover, memory only) | discover | DD-057 | none (memory) | sync | Not durable across restart (CQ-13). |
| F-DSC-007 | Authorize the consumer before exposure | Run consumer authorization before revealing a node id, definition or instantiation; a replay re-evaluates under its original closure. | node ingress | implemented (discover; fixture policy only) | discover `TrustedIngress` | TD-119 | none | per request | Same capability as DD-010 (F-AUZ), whose `ConsumerPolicy` has no production policy. GladeDiscoveryModel §6 puts this check inside discovery; the frozen design keeps discovery authorization-blind (TD observation 8). INV-D4, INV-7. |
| F-DSC-008 | Deterministic discovery kernel | Compute discovery state and effects as a pure function of state, clock context and event, with no I/O, topology knowledge or keys in state. | internal | implemented (discover) | discover | TD-120 | persisted kernel state | sync step inside an async host | The functional-core shape v2 targets. The driver clones the whole state and commits the whole snapshot per event (DD observation 5). |
| F-DSC-009 | Judge lease expiry at the reader's clock | Treat a claim as expired when lease ≤ effwall + skew, reject leases beyond the maximum at ingest, and never resurrect a claim after a clock rollback. | internal | implemented (discover) | discover; legacy judges expiry inside LN-048 | TD-121 | watermark | n/a | Same capability as DD-033 (F-CON). The legacy node reads the wall clock directly (LN-048, LN-059). INV-D1, SP-C1..C3. |
| F-DSC-010 | Configure the static peer set | Accept peers only from configuration: legacy `--config` and `--peer` (with bind and relay lines), independent provisioning (up to 16 peers), discover `KernelConfig.peers`; grazel forwards the node config file. | operator (startup) | implemented | legacy, independent, discover; consumer (grazel) | LN-060, IN-060, DD-063, TD-123, CN-021 | config file; provisioning file; immutable `KernelConfig` | sync; process lifetime | Three static mechanisms and no membership, join or growth protocol, while GDL-053 requires initially disconnected nodes to discover each other (DD observation 10). Independent holder membership is the signed policy (IN-011, F-AUZ). A pushed DirOp is judged by the record, not the deliverer (TD-123); the legacy known-node set is LN-008 (F-IDT). Declarative node configuration is TD-198 (F-OPS). |
| F-DSC-011 | Dial configured peers | At start, dial each configured peer that names an address, run HELLO, register the link and converge `home`. | startup | implemented | legacy (independent dials per round, F-SYN-023) | LN-061 | none | async; a failure is reported and the start continues | Only start-time callers: a lost link is unlinked and never redialed (LN-061). |
| F-DSC-012 | Accept peer links | Hand each inbound link to its own task for HELLO and then link driving. | peer | implemented | legacy | LN-062 | none | async tasks `AcceptLoop`, `AcceptedLink` | Pre-frame admission is F-DSC-020. |
| F-DSC-013 | Place a client session on an entry node | A UI or supplier finds its entry node (a configured `ws://` endpoint, or `GET /bootstrap.json` from grazel); the design selects an eligible host and reconnects after a network change. | client | partial (static endpoint and bootstrap.json); designed-only (TD-127); future (TP-122) | client-rs, client-ts, demo; consumer (grazel bootstrap) | CL-037, CN-020, TD-127, TP-122 | none | async connect; blocking tiny_http thread | Clients do no discovery. `node_ws` is hard-coded to 127.0.0.1, and grant-handoff fields "arrive with P2" (CN-020). GDL-032 layer 1; GPI-02. |
| F-DSC-014 | Advertise and renew availability claims | Advertise initial, renewed or takeover claims as Append drafts that the host signs and persists, then gossip the exact bytes; registry writers publish and renew idempotently from an acceptance journal. | node (service owner), supplier | implemented (discover kernel); partial (registry contract only) | discover kernel `Advertise`; discover `registry-api` `RegistryWriter` | TD-117, DD-059, TP-124 | `mine`, signed ops; advertisements | async effects; draft async traits | The kernel claim lifecycle is DD-027..DD-030 (F-CON). The node, not the kernel, owns the renewal timer, and the adapter issues no Renew (DD-029). Receipt and freshness contract open (GDL-043, GDL-045). |
| F-DSC-015 | Resolve with partial knowledge | Return bounded local knowledge of eligible candidates with coverage, truncation and uncertainty, never asserting global absence and never conferring authority. | client | partial (contract only) | discover `registry-api` `RegistryReader` | DD-060, TP-125 | (contract) | async, lazy | The kernel answers one winner with no truncation flag or ClockUncertain answer (TD interface inventory). GPI-05. |
| F-DSC-016 | Locate registry shards and follow referrals | Map a namespace key to a shard, its authority, mapping epoch and candidate registries within a referral budget, toward a ~1M-machine target. | internal, peer | partial (contract only); future (TP-126) | discover `placement-api` | DD-061, TP-126 | shard maps | async, lazy | Namespace proof schema open. Q12 `registry_growth` gated; lean trusted mapping only. The kernel is topology-blind. |
| F-DSC-017 | Instantiate a service on an authorized NoClaim | After an authorized NoClaim, match a candidate definition and place an instance, with a source-closure equality check. | internal | partial (trait only) | discover adapter `ServiceManager` | DD-058 | none | sync | Demand-instantiated services are TD-175 (F-SRV); placement and D5 live outside discovery (Design §7). |
| F-DSC-018 | Locality-aware rendezvous | Converge through rendezvous clusters chosen by proximity and bridged by relays. | internal | future | — | DD-065, TD-076 | rendezvous records | n/a | Deferred (WD-6); the kernel stays topology-blind. TD-076 re-filed from TD replication-sync. |
| F-DSC-019 | Cold-start ladder | Find the directory from the local replica, else by genesis ceremony, invite ticket or re-rendezvous from keys. | startup | partial (local replica only) | legacy | TD-124 | home share | not specified | Tickets and lookup are not built. Genesis ceremony TD-004 and invite ticket TD-013 are F-IDT. |
| F-DSC-020 | Accept-time peer admission | Reject connections by remote key and ALPN before any frame, using a revision-identified view of the binding and placement fold; fail closed while the clock is uncertain. | peer connect | partial (code: endpoint-key check in the accept hook, LN-005); designed-only (TD-129) | legacy door | TD-129 | reads binding fold | at accept | LN-005 (F-IDT) implements the key check at the QUIC handshake; TD-129's source (GladeMetadataExposureTable C17, "no EndpointHooks") predates it. The code door reads the wall clock directly and has no revision-identified view or clock-uncertainty rule. |
| F-DSC-021 | Resolve node addresses | Resolve node ids to dialable addresses through iroh pkarr, DNS or mDNS; `NodeHint` records only cache. | node, peer | designed-only (code has none); partial (TP-123 claims: layer decided) | — | TD-126, TP-123 | NodeHint cache | async | Peers and addresses come from the CLI, and address lookup is off (LN-060, LN-065). Provider open (R3); publish only the bound endpoint key. |
| F-DSC-022 | Join a declaration space or known scope | Obtain and authenticate genesis, mapping, bootstrap peers and capability material, connect, subscribe and open only authorized shares; an empty view never authorizes genesis or reset. | client, peer (startup) | designed-only | — | TD-128, TP-127 | replica; genesis, mapping | stays pending or quarantined | BG-002, RA-001. Genesis validation is TD-003 (F-IDT). |
| F-DSC-023 | Home node role | Run a durable replica that is also relay and ticket target, holds no special keys and owns the under-replication repair loop. | operator | designed-only | — | TD-125 | home share replica | long-running | Availability, not authority (WD-4, WD-8). |
| F-DSC-024 | Replica-count policy | Declare a minimum replica count in share policy and repair under-replication. | owner, home node | designed-only | — | TD-130 | policy, ReplicaHint | repair loop | Declaration shape open (WD-7, AZ-8). Placement grants are TD-031 (F-AUZ). |
| F-DSC-025 | Namespace authority | Prove namespace authority for shares and packages beyond the one configured namespace. | admission | future | — | TD-132 | n/a | n/a | SP-N1, GDL-045. IC-3 accepts one fixed namespace (IN-001, F-IDT). |
| F-DSC-026 | Keep discovery layers separate | Keep session placement, service discovery and node discovery as separate layers. | internal | designed-only (constraint) | — | TP-121 | n/a | n/a | GDL-032 ratified. |
| F-DSC-027 | Automatic growth policy | A signed creation-rooted policy delegates learner admission and promotion proposals to hosts. | owner policy | designed-only | — | TP-128 | growth policy | ordered | Raft membership change itself is TP-094 (F-CON). Discovery must not create a group or grant membership (GDL-053). |

## resource-model (RES)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-RES-001 | Parse and validate an app file | Parse `<app>.glade` (header v0 or v1, exactly one `app`, `binding` with keyword tail, `service`, `seed`, `revoke`, `workspace`) with line-numbered errors and warnings; validate shape, authority, zone, retention and tail keys; glade ids unique per file. | operator (startup) | implemented | legacy node | LN-051, DD-043, DD-044, TD-090 | reads app files | sync | The v1 refusal flip is undecided (DD-073, F-OPS). The vocabulary is hard-coded strings, not the glade-decl IR (DD-044). `exchange` is not bindable. A glade-id collision across apps is resolved silently by fold order (DD-043). Two dialects exist: the example files and the node grammar (TD interface inventory). Preloading all files is DD-071 (F-OPS). |
| F-RES-002 | Register declarations as home records | Append bindings (diffed per (app, glade_id), with retractions), services, grants, revocations and workspace entries as ordinary `home` records under the registrant's chain, idempotently and in file order. | startup | implemented | legacy node (two start roots) | LN-052, DD-047, TD-088, TP-115, CN-016 | records.json `dir.bindings`, `dir.binding-retractions`, `dir.services`, `dir.grants`, `dir.revocations`, `dir.workspaces` | sync, `&mut dyn RegistryApi` | Re-encodes the whole snapshot to diff; the binding tail (ttl, shape-profile) is parsed and never stored (LN-052). Files load only at start; boot orchestration is DD-072 (F-OPS) and runtime declaration DD-091 (F-ADM). GDL-037 ratified; TP-115 says its documents do not state status, and the code implements it. Seed and revoke compilation is LN-018, DD-012, DD-013 (F-AUZ). |
| F-RES-003 | Author app declaration files | Consumers supply `glade-app v1` files declaring bindings, services, seeds and workspaces, including surfaces they never serve. | operator; grazel; test fixtures | implemented | consumers (grazel, glade-gwz and glade-gyld fixtures); glade demo | CN-015, CN-017, CL-035 | declaration records (node `home`) | loaded at node start | `grazel-app.glade` is kept byte-identical by hand in two repos, and the gyld fixture lacks surfaces the shipped file declares (CN-015). No provider for `ws.*` or `term.log` was found (CN-017). Distribution is DD-077 (F-OPS). |
| F-RES-004 | Fold live binding declarations | Per (app, glade_id, origin) the newest record wins by (lamport, origin, retraction, seq); a retraction affects only its own origin; per glade id the highest standing declaration is the surface. | internal | implemented | legacy node | LN-053, DD-048, TD-089 | reads the `dir.bindings` family | sync, pure | `bindings_of` has no production caller and no client reads `dir.bindings` (DD observation 1). The sysdata comment on retraction scope is stale (DD-048). Deleting a service or workspace line retracts nothing (TD-089). |
| F-RES-005 | Declare services | `service <name> <exchange-glade-id>` registers a `ServiceDefinition`. | operator (startup) | implemented | legacy node | DD-045 | `dir.services` | sync | No retraction: a service stays declared forever. Not the designed DemandServiceDefinition (F-RES-037) or the provisioning ServiceDefinition (TD-193, F-OPS). |
| F-RES-006 | Decide whether a glade id is a declared exchange | A registered `ServiceDefinition` or a live exchange-shaped binding makes subscribes attach providers and routes requests to the claim holder; otherwise the request is echoed. | client (subscribe, exchange) | implemented | legacy node | DD-062, LN-076 | reads `dir.services` and the `dir.bindings` family | sync full scan under the store mutex, per request and per subscribe | LN-076 re-filed from LN serving-supplier (same code, `exchange.rs:72-94`); the durable state is declarations. Exchange-shaped bindings come only from pre-amendment records. No definition-hash check (DD-014, F-AUZ). Provider attach and call routing are LN-074, LN-075 (F-SRV). |
| F-RES-007 | Workspace directory entry | `workspace <share> <name>` registers a `WorkspaceEntry` with the registrant as eligible host; the design records name, gwz manifest identity and `eligible_hosts` as an OR-set. | operator (startup), authority | implemented (code); partial against design | legacy node | DD-046, TD-111 | `dir.workspaces` | sync | Built as LWW with no manifest identity (TD-111). Claims minted afterwards are LN-045, CN-014 (F-CON); runtime creation is LN-097 (F-ADM). |
| F-RES-008 | System declaration space and directory schema | Hold system records in a system-band space: today 13 `home` streams (`dir.nodes` to `dir.checkpoints`), each a taut-generated kind; designed also to hold trust, policy, schema, provider, facet, bundle, template and exchange definitions. | internal | implemented (13 home streams); partial (system declaration space) | legacy node | LN-054, TD-101 | records | n/a | The kind table is hand-copied from the IR into envelope.rs (LN-054). Names match the discovery v1 records but encoding and semantics differ (TD observation 2). `glade-sys.glade` does not exist (DD-090, F-ADM). |
| F-RES-009 | Canonical, stable resource identity and zone addressing | Name every frame, op and resource by (share, glade_id, key), an empty key being the commons, never by labels, origins or tab ids; keep a share's identity stable across host move, transfer, reconnect, migration and takeover. | client, internal | implemented (zone addressing); partial (GDL-039 ratification pending); designed-only (stability across moves) | node, client-rs, client-ts, glial | LN-055, CL-030, TP-114, TD-001 | share id in records | sync | TD-001 re-filed from TD identity-trust (share identity is a resource property). Empty-key normalization is repeated in five places (CL-030). GLA-001..004; GLA-003 fixes one Share = one GraphSpace for the first slice (F-RES-043). An iroh EndpointId is never share identity. |
| F-RES-010 | Resolve domain and zone templates to (share, key) | Fill manifest share and key templates from grant identity and session params. | client mount | implemented | grip-share, demo | CL-032 | none | sync | An unknown placeholder collapses to `""` silently, turning private `self:{self}` into shared `self:` (CL-032). glial does not resolve domain or honour private zones (TD-151, F-CLI; B4 identity-bound keys TD-029, F-AUZ). |
| F-RES-011 | Enforce the shape catalogue | Recognise shapes and profiles but fail closed before mutation on unsupported ones; refuse SWMR/CRDT mixing in a zone, a second SWMR writer and an invalid SWMR envelope; clients gate op and fold shapes. | client write and receive, peer, startup | partial | node (store and appdecl), client-rs, client-ts, glial | LN-056, CL-031, TD-091, TP-110 | none | sync | At least five vocabularies with conflicting numbers: glade-decl 9 shapes, wire 5, clients 4, glial 7 delivery shapes, discover 3 (CL-031; DD observation 2). The IR still lists `message`/`window` and lacks `atom` (TP-110, GDL-041). The node scans every chain per append (LN-056). `require_fold_shape` is unused in production. SWMR single-writer is TP-101 (F-CON). |
| F-RES-012 | Declaration vocabulary | Six enums (`Shape` with 9 members, `Authority`, `DomainAnchor`, `ZoneKind`, `RetentionPolicy`, `ChangeKind`) with fixed wire numbers. | contract | implemented | glade-decl IR and Rust/TS/Python renderings | DD-034 | none | n/a | Recognising a shape is not supporting it. `Shape` numbering conflicts with glade-wire (stream 3 vs 2, swmr 6 vs 3, crdt 7 vs 4; DD observation 2). |
| F-RES-013 | Declare a binding surface | Declare an inert `BindingDecl` (glade id, shape, authority as share or external source, domain, zone, retention) that a tap carries and a binder mounts. | app author, client build | partial | glade-decl contract (types used by grip-core, glial, demo); grip-core `ShareDecl`; grip-share structural copy; node sysdata `BindingDecl` is a separate string-typed type | DD-035, TD-087, TD-104, CL-033, CN-018 | none (contract); the node's `dir.bindings` holds a different type | n/a | Two unconnected declaration models: the node never depends on glade-decl-rs (DD observation 1), and TD-087's "implemented, `dir.bindings`" conflates them. `source`/`external` and `domain` cannot be written in app files (R5(b), N8). grip-core `ShareDecl` has no production caller and is not exported (CN-018). GLA-005. |
| F-RES-014 | Declare and select a shape profile | Declare `ShapeProfileDecl(glade_id, profile)` (`snapshot_delta` over swmr, `text_crdt` over crdt); at mount, accept only the declared `text_crdt` for a crdt surface. | client author, operator, glial mount | partial | glade-decl; node `shape-profile=` tail; glial binder | DD-036, CL-034 | none | sync | The node validates `shape-profile=` and records nothing; glial keeps `MountConfig.crdtProfile` as a fallback (CL-034). |
| F-RES-015 | Validate payloads against the resource profile | Check descriptor mode and profile literals and operation structure (scope, seq, prev, refs, bounds), and accept only the released `text_crdt.profile/v1` JSON shape. | internal (Verify) | implemented | independent | IN-057, IN-058 | none | sync, pure | Hand-written JSON scanner; a second profile needs code (IN-057). The literals are duplicated in IN-001's namespace validation (F-IDT). |
| F-RES-016 | Declare retention | Declare retention per binding (`Retention{policy, ttl_ms?}`) and per instance (completed, failed and abandoned instances, diagnostics, payloads, logs). | operator, timer | partial (policy stored, TTL dropped, nothing enforced) | legacy node; glade-decl | DD-037, DD-054 | `dir.bindings` retention string | n/a | GC-4 open; the `ttl` schema comment is stale (N10). Consumers keep records of record in Glade logs with no stated retention requirement (CN observation 10). Enforcement designs are TD-060, TD-061 (F-STO). |
| F-RES-017 | Change-event shell | `ChangeEvent{glade_id, shape, kind, base_seq?, origin_meta?, payload}` with an opaque per-shape payload. | client | implemented | glade-decl; glial | DD-038 | none | n/a | Delivery to taps is TD-152 (F-CLI). |
| F-RES-018 | Canonical declaration codec | Deterministic CBOR, byte-identical across Rust, TS and Python, gated by 26 golden vectors. | client, build | implemented (Rust); partial (TS unexported, Python none) | glade-decl-rs, glade-decl-ts, glade-decl-py | DD-039 | none | sync | The TS codec is unreachable from the public entry; Python needs the external taut runtime. A third TS CBOR copy (CL interface inventory). |
| F-RES-019 | Derive and pin glade ids | `derive_glade_id(package_id, grip_key)` with a pinned `GladeIdManifest`; ids frozen once shared and renamed by alias record. | build, app author | designed-only (DD-040); future (TD-092: deferred past contract v1) | — | DD-040, TD-092 | id manifest | n/a | Every id is hand-authored today (R6(a), N4). TD-092 also names the canonical-key interface (F-RES-020). Owner: Gianni. |
| F-RES-020 | Canonical parameter keys | `canonical_key(param_shape_ir, params) -> BYTES`; today consumers key surfaces by private conventions (run id, conversation id, `<stream>/<file>`, `_bundle/`). | client, node, consumer | designed-only (`canonical_key`); ad hoc conventions implemented | consumers (glade-gwz, glade-gyld) | DD-041, CN-019 | node chains per (glade_id, key) | n/a | Four ad hoc conventions are live (N4); readers depend on conventions documented only in supplier READMEs (CN-019). Run-id uniqueness across restarts is CN-007 (F-STO). |
| F-RES-021 | Advertise sharable taps | Emit an `AdvertisementRecord` by grok enumeration. | client | future | — | DD-042 | — | — | Name retired; may return only with its v0 shape (GDL-029 open). Partial seams elsewhere: `Grok.listSharedTaps` (CN-025) and TP-144 (F-CLI). |
| F-RES-022 | Resolve a declaration into share, key and capability | Async `BindingResolver::resolve(BindRequest)` returns an exact `BoundBinding` or a typed `BindError`. | client (via ingress) | partial (contract and fixture only) | glade/contracts `binding-api` | DD-049 | none | async | Same draft as IN-067 and TP-141 (filed client-api); the lane owner may fold. The only Rust consumer of glade-decl-rs (GDL-046). |
| F-RES-023 | Legacy declaration skeleton | An early taut sketch of `BindingDecl` with string zone, domain and retention. | none | deprecated (successor: `glade-decl/ir/glade_decl.taut.py`) | `glade/decl` | CL-036, DD-050 | none | n/a | Nothing builds from it. |
| F-RES-024 | Root declarations in a genesis | A signed genesis holds trust anchors, allowed kinds and initial policy, so peers validate declarations without a central server. | operator | designed-only | — | DD-051 | genesis | — | Genesis validation and ceremony are TD-003, TD-004 (F-IDT); genesis authority GDL-008 (TP-002). |
| F-RES-025 | Declaration space and actions | A replicated control space carries Definition, Instance and Claim records with the actions propose, accept, reject, supersede, revoke, claim, release, observe, delegate and expire. | client, provider | designed-only | — | DD-052, TD-097 | declaration records | — | Only in GladeDeclarationModel. Closest code: app-file records (F-RES-002) and discovery claims (DD-027..DD-030, F-CON). |
| F-RES-026 | Declared instances | Keep durable definitions separate from instances (durable, leased, ephemeral, completed-and-retained); validate creation (definition current, capability, policy, lifetime, retention, payload schema); track states through collection, with completion records. | client, provider | designed-only | — | TD-093, TD-094, TD-095 | definition and instance records | n/a | Completion is not observation and not GC (TD-095). Instance leases are TD-082 (F-CON). |
| F-RES-027 | Validate declarations against genesis and policy | Check each declaration against genesis, policy version, principal, capability proof, kind, workspace and expiry or revocation; reject well-formed but unauthorized ones. | peer, internal | designed-only | — | DD-053, TD-098 | none | per record | Declared-only runtime enforcement is DD-014 (F-AUZ). |
| F-RES-028 | Self-provisioning transitions | Validate policy, schema and trust updates under the previously accepted version; a peer that cannot understand a mandatory update fails closed or enters compatibility mode. | internal | designed-only | — | TD-099 | system declarations | n/a | AZ-11. Bootstrap and self-provisioning is GDL-013 (TP-166, F-OPS). |
| F-RES-029 | Feature negotiation | Advertise bootstrap and system feature sets; reject or quarantine declarations with unknown mandatory features and ignore unknown optional ones. | peer | designed-only | — | TD-100 | none | n/a | In glade-decl an unknown mandatory field makes the binding unusable, not the process fatal. Wire version negotiation is F-TRN-012. |
| F-RES-030 | Control-record envelope | Carry id, kind, schema version, genesis, workspace and space refs, principal, capability and policy refs, timestamps, supersede and revoke refs, causal refs, payload hash and signature on every control record. | internal | partial | discover (Op fields 1–10 plus signature 11); legacy `SignedRecord` on `home` records | TD-102 | all records | n/a | Neither implemented envelope has genesis, workspace or policy refs. The node's home envelope is LN-024 (F-KEY). Canonical form is contested: JSON Schema and canonical JSON vs taut CBOR (TD observation 5). |
| F-RES-031 | Ordering scopes and cursors | Order records only within declared scopes; append logs declare their cursor semantics; never infer cursors from delivery order. | internal | designed-only | — | TD-103 | n/a | n/a | Clients match acks by FIFO send order today (F-SYN-003), the inference this rule forbids. |
| F-RES-032 | Source-kind semantics | Define reduction, hydration, replay and invalidation per source kind: snapshot, stream, windowed-query, mutable-object. | internal | designed-only | — | TD-105 | n/a | n/a | Another data-kind vocabulary beside shapes (TD observation 4). GLA-060..062. |
| F-RES-033 | State classes | Treat durable share state, source-interest state, source-derived projections and control state as separate classes with different semantics. | internal | designed-only | — | TD-106 | n/a | n/a | GladeKernel only. |
| F-RES-034 | Shared interest | Represent interest in external data as shared state, reduce participant contributions deterministically, and define teardown and retention when interest is withdrawn. | client | designed-only | — | TD-107 | interest records | n/a | Same need as TP-142 interest aggregation (F-CLI; GDL-002 open). Only in GladeRequirements and GladeKernel. |
| F-RES-035 | Declaration package format and compilation | Define a canonical signed declaration envelope, schema language, DSL and package; parse, validate, resolve imports, check scale modes and infrastructure policy, produce canonical hashed records and sign them. | developer (CLI) | designed-only (TD-108); future (TP-116) | — | TD-108, TP-116 | package, signed records | CLI | `glade-decl validate/plan/estimate/sign/generate` predates, and is not, the current glade-decl repo; DD-078 (F-OPS) is the same toolchain. GDL-007, -019, -020, -021. taut encoding is fixed (D-03), but the package documents choose JSON Schema and canonical JSON. |
| F-RES-036 | Generate bindings | Generate TS (build time) and Python (module load) bindings, provider stubs and client helpers with embedded package and definition hashes, and detect drift. | developer | partial (only glade-decl's own renderings) | glade-decl renderings | TD-109 | generated code | CLI | Rendering generation and gates are DD-092..DD-094 (F-DEV); the typed client is TD-156 (F-CLI). |
| F-RES-037 | Demand service definition | Declare a versioned `DemandServiceDefinition`: match, program digest, sandbox, emits, and dedup, placement, recompute and teardown policy. | app author | designed-only | — | TD-110 | `home` record | n/a | The legacy `ServiceDefinition{app,name,glade_id}` is F-RES-005. Instantiation is TD-175 (F-SRV) and F-DSC-017. |
| F-RES-038 | Consistency profile binding | Bind each resource to an engine, a payload/merge profile and an admission/receipt contract (strong or partition-available) under its authenticated identity; refuse unsupported or conflicting profiles; keep profile changes separate from edits. | owner (declaration), internal | partial (code: the IC-3 descriptor binds one fixed profile set); designed-only (TD-112); future (TP-111) | independent | TD-112, TP-111 | declaration | n/a | IN-001 and IN-058 accept only text, `full-history-no-gc/v1` and `LocalProcessRestart`. Shape alone does not choose consistency (RC-001, RC-007). GDL-054, GDL-055. Appearance as the first Raft consumer needs reconsideration (TP-111). |
| F-RES-039 | Independent CRDT resource instances | Run each CRDT resource under its own canonical identity, history and policy, with no shared admission home. | startup, client, authority | partial (code: exactly one provisioned instance per process) | independent | IN-056, TD-072 | per-instance history | — | More resources need more processes and roots (IN-056). General, not only text, CRDT instances are near-term (GDL-055). TD-072 re-filed from TD replication-sync. |
| F-RES-040 | Resource creation root | Create a fresh incarnation from a signed creation intent and descriptor binding declaration, schema, profiles and bounds, as owned values for instance, descriptor, identity binding and limits. | owner via provisioner | partial | independent (direct-root only); Raft genesis designed-only | TP-112, IN-059 | descriptor, retained intent | sync, at provision | IC3-ID-001, RA-001. IN-059's flat crate mixes kernel, wire and physical types (IN interface inventory). Namespace validation is IN-001 (F-IDT). |
| F-RES-041 | Share creation | Mint a share with its commons and policy binding through an authority exchange. | client to authority | designed-only | — | TD-113 | share, policy binding | exchange | A chat group is a share (E-chat-1). Membership is TD-036 (F-AUZ). The built `workspace.create` (LN-097, F-ADM) is a different path. |
| F-RES-042 | Dynamic resource-to-group mapping | Map resources to consensus groups by an authenticated retained mapping, resolving concurrent creates by ordered Create. | client | designed-only | — | TP-113 | ordered mapping | ordered | RA-002, BG-004. |
| F-RES-043 | Share container and definition sharing | Decide whether a share spans one or several GraphSpaces, and how application definitions are stored, versioned and shared. | owner | future | — | TP-117 | unknown | unknown | GDL-001 and GDL-015 open; GLA-003 fixes one Share = one GraphSpace for the first slice (F-RES-009). |
| F-RES-044 | Scale-mode declarations | Declare the scale modes a package supports, so infrastructure can reject incompatible packages. | developer, infrastructure | designed-only | — | TD-114 | package manifest | n/a | Scale-mode topology is TD-192 (F-OPS). |
| F-RES-045 | Source handle binding | Return a stable handle when a source is created, so its live channel, log and materialized views bind to it. | provider | designed-only | — | TD-096 | handle records | n/a | Same need as TP-143 (F-CLI; GDL-026). For diff, the compute key is the handle. |

## Coverage

Every source row consumed, in survey order. "Re-filed" means the row came from a
category outside this group. "Shared" flags a row kept here that another group may
also claim; the lane owner should check that group's coverage for a duplicate.

| Survey ID | Merged ID | Note |
| --- | --- | --- |
| LN-035 | F-SYN-002 | |
| LN-036 | F-SYN-001 | |
| LN-037 | F-SYN-007 | |
| LN-038 | F-SYN-008 | |
| LN-039 | F-SYN-009 | |
| LN-040 | F-SYN-010 | |
| LN-041 | F-SYN-004 | |
| LN-042 | F-SYN-005 | |
| LN-043 | F-SYN-006 | |
| LN-044 | F-SYN-007 | deprecated variant |
| LN-051 | F-RES-001 | |
| LN-052 | F-RES-002 | |
| LN-053 | F-RES-004 | |
| LN-054 | F-RES-008 | |
| LN-055 | F-RES-009 | |
| LN-056 | F-RES-011 | |
| LN-057 | F-DSC-001 | |
| LN-058 | F-DSC-002 | |
| LN-059 | F-DSC-003 | |
| LN-060 | F-DSC-010 | |
| LN-061 | F-DSC-011 | |
| LN-062 | F-DSC-012 | |
| LN-063 | F-TRN-007 | |
| LN-064 | F-TRN-010 | |
| LN-065 | F-TRN-002 | |
| LN-066 | F-TRN-003 | |
| LN-067 | F-TRN-004 | |
| LN-068 | F-TRN-005 | |
| LN-076 | F-RES-006 | re-filed from LN serving-supplier; shared with SRV |
| IN-043 | F-SYN-024 | |
| IN-044 | F-SYN-025 | |
| IN-045 | F-SYN-025 | |
| IN-046 | F-SYN-026 | |
| IN-047 | F-SYN-027 | |
| IN-048 | F-SYN-029 | |
| IN-049 | F-SYN-029 | |
| IN-050 | F-SYN-030 | |
| IN-051 | F-SYN-023 | |
| IN-052 | F-SYN-026 | |
| IN-053 | F-SYN-031 | |
| IN-056 | F-RES-039 | |
| IN-057 | F-RES-015 | |
| IN-058 | F-RES-015 | |
| IN-059 | F-RES-040 | |
| IN-060 | F-DSC-010 | |
| IN-061 | F-TRN-004 | |
| IN-062 | F-TRN-023 | |
| IN-063 | F-TRN-006 | |
| IN-064 | F-TRN-001 | |
| IN-070 | F-SYN-028 | re-filed from IN serving-supplier; shared with SRV |
| CL-016 | F-SYN-011 | |
| CL-017 | F-SYN-012 | |
| CL-018 | F-SYN-013 | |
| CL-019 | F-SYN-003 | |
| CL-020 | F-SYN-014 | |
| CL-021 | F-SYN-015 | |
| CL-022 | F-SYN-016 | |
| CL-023 | F-SYN-002 | |
| CL-024 | F-SYN-002 | |
| CL-025 | F-SYN-017 | shared with CLI (LN-071) |
| CL-026 | F-SYN-018 | |
| CL-027 | F-SYN-019 | |
| CL-028 | F-SYN-020 | |
| CL-030 | F-RES-009 | |
| CL-031 | F-RES-011 | |
| CL-032 | F-RES-010 | |
| CL-033 | F-RES-013 | |
| CL-034 | F-RES-014 | |
| CL-035 | F-RES-003 | |
| CL-036 | F-RES-023 | |
| CL-037 | F-DSC-013 | |
| CL-038 | F-TRN-009 | |
| CL-039 | F-TRN-009 | |
| CL-040 | F-TRN-010 | |
| CL-041 | F-TRN-011 | |
| CL-042 | F-TRN-010 | |
| CL-043 | F-TRN-007 | |
| CL-044 | F-TRN-007 | |
| CL-045 | F-TRN-008 | |
| CL-046 | F-TRN-008 | |
| CL-047 | F-TRN-012 | |
| CL-048 | F-TRN-013 | |
| CL-049 | F-TRN-014 | |
| CL-050 | F-TRN-016 | |
| CN-011 | F-SYN-014 | |
| CN-012 | F-SYN-021 | |
| CN-013 | F-SYN-016 | |
| CN-015 | F-RES-003 | |
| CN-016 | F-RES-002 | |
| CN-017 | F-RES-003 | |
| CN-018 | F-RES-013 | |
| CN-019 | F-RES-020 | |
| CN-020 | F-DSC-013 | |
| CN-021 | F-DSC-010 | |
| CN-022 | F-TRN-007 | |
| DD-024 | F-SYN-022 | |
| DD-025 | F-SYN-022 | |
| DD-026 | F-SYN-023 | |
| DD-034 | F-RES-012 | |
| DD-035 | F-RES-013 | |
| DD-036 | F-RES-014 | |
| DD-037 | F-RES-016 | |
| DD-038 | F-RES-017 | |
| DD-039 | F-RES-018 | |
| DD-040 | F-RES-019 | |
| DD-041 | F-RES-020 | |
| DD-042 | F-RES-021 | |
| DD-043 | F-RES-001 | |
| DD-044 | F-RES-001 | |
| DD-045 | F-RES-005 | |
| DD-046 | F-RES-007 | |
| DD-047 | F-RES-002 | |
| DD-048 | F-RES-004 | |
| DD-049 | F-RES-022 | shared with CLI (IN-067, TP-141) |
| DD-050 | F-RES-023 | |
| DD-051 | F-RES-024 | |
| DD-052 | F-RES-025 | |
| DD-053 | F-RES-027 | |
| DD-054 | F-RES-016 | |
| DD-055 | F-DSC-004 | |
| DD-056 | F-DSC-004 | |
| DD-057 | F-DSC-006 | |
| DD-058 | F-DSC-017 | |
| DD-059 | F-DSC-014 | |
| DD-060 | F-DSC-015 | |
| DD-061 | F-DSC-016 | |
| DD-062 | F-RES-006 | moved within group (DSC to RES) |
| DD-063 | F-DSC-010 | |
| DD-064 | F-DSC-005 | |
| DD-065 | F-DSC-018 | |
| DD-066 | F-TRN-018 | |
| DD-067 | F-SYN-013 | moved within group (TRN to SYN) |
| DD-068 | F-TRN-017 | |
| DD-069 | F-TRN-017 | |
| TD-001 | F-RES-009 | re-filed from TD identity-trust; shared with IDT |
| TD-063 | F-SYN-004 | |
| TD-064 | F-SYN-007 | |
| TD-065 | F-SYN-022 | |
| TD-066 | F-SYN-034 | |
| TD-067 | F-SYN-034 | |
| TD-068 | F-TRN-010 | moved within group (SYN to TRN) |
| TD-069 | F-SYN-016 | |
| TD-070 | F-SYN-018 | |
| TD-071 | F-SYN-035 | |
| TD-072 | F-RES-039 | moved within group (SYN to RES) |
| TD-073 | F-SYN-036 | |
| TD-074 | F-SYN-019 | |
| TD-075 | F-SYN-037 | |
| TD-076 | F-DSC-018 | moved within group (SYN to DSC) |
| TD-087 | F-RES-013 | |
| TD-088 | F-RES-002 | |
| TD-089 | F-RES-004 | |
| TD-090 | F-RES-001 | |
| TD-091 | F-RES-011 | |
| TD-092 | F-RES-019 | |
| TD-093 | F-RES-026 | |
| TD-094 | F-RES-026 | |
| TD-095 | F-RES-026 | |
| TD-096 | F-RES-045 | |
| TD-097 | F-RES-025 | |
| TD-098 | F-RES-027 | |
| TD-099 | F-RES-028 | |
| TD-100 | F-RES-029 | |
| TD-101 | F-RES-008 | |
| TD-102 | F-RES-030 | |
| TD-103 | F-RES-031 | |
| TD-104 | F-RES-013 | |
| TD-105 | F-RES-032 | |
| TD-106 | F-RES-033 | |
| TD-107 | F-RES-034 | |
| TD-108 | F-RES-035 | |
| TD-109 | F-RES-036 | |
| TD-110 | F-RES-037 | |
| TD-111 | F-RES-007 | |
| TD-112 | F-RES-038 | |
| TD-113 | F-RES-041 | |
| TD-114 | F-RES-044 | |
| TD-115 | F-DSC-003 | |
| TD-116 | F-DSC-004 | |
| TD-117 | F-DSC-014 | shared with CON (DD-027..DD-030) |
| TD-118 | F-DSC-004 | |
| TD-119 | F-DSC-007 | shared with AUZ (DD-010) |
| TD-120 | F-DSC-008 | |
| TD-121 | F-DSC-009 | shared with CON (DD-033) |
| TD-122 | F-TRN-018 | moved within group (DSC to TRN) |
| TD-123 | F-DSC-010 | |
| TD-124 | F-DSC-019 | |
| TD-125 | F-DSC-023 | |
| TD-126 | F-DSC-021 | |
| TD-127 | F-DSC-013 | |
| TD-128 | F-DSC-022 | |
| TD-129 | F-DSC-020 | shared with IDT (LN-005) |
| TD-130 | F-DSC-024 | |
| TD-131 | F-DSC-001 | |
| TD-132 | F-DSC-025 | |
| TD-133 | F-TRN-002 | |
| TD-134 | F-TRN-003 | |
| TD-135 | F-TRN-007 | |
| TD-136 | F-TRN-017 | |
| TD-137 | F-TRN-001 | |
| TD-138 | F-TRN-016 | |
| TD-139 | F-TRN-013 | |
| TD-140 | F-TRN-011 | |
| TD-141 | F-TRN-015 | |
| TD-142 | F-TRN-012 | |
| TD-143 | F-TRN-019 | |
| TD-144 | F-TRN-020 | |
| TD-167 | F-SYN-004 | re-filed from TD serving-supplier; shared with SRV |
| TP-070 | F-SYN-007 | |
| TP-071 | F-SYN-037 | |
| TP-072 | F-SYN-038 | |
| TP-073 | F-SYN-038 | shared with AUZ (TD-039) |
| TP-074 | F-SYN-007 | |
| TP-075 | F-SYN-033 | shared with AUZ (IN-013) and CLI (IN-065) |
| TP-076 | F-SYN-024 | |
| TP-077 | F-SYN-032 | shared with STO (IN-036..IN-041) |
| TP-078 | F-SYN-030 | |
| TP-079 | F-SYN-036 | |
| TP-080 | F-TRN-015 | moved within group (SYN to TRN) |
| TP-110 | F-RES-011 | |
| TP-111 | F-RES-038 | |
| TP-112 | F-RES-040 | |
| TP-113 | F-RES-042 | |
| TP-114 | F-RES-009 | |
| TP-115 | F-RES-002 | |
| TP-116 | F-RES-035 | |
| TP-117 | F-RES-043 | |
| TP-120 | F-DSC-004 | |
| TP-121 | F-DSC-026 | |
| TP-122 | F-DSC-013 | |
| TP-123 | F-DSC-021 | |
| TP-124 | F-DSC-014 | |
| TP-125 | F-DSC-015 | |
| TP-126 | F-DSC-016 | |
| TP-127 | F-DSC-022 | |
| TP-128 | F-DSC-027 | |
| TP-130 | F-TRN-002 | |
| TP-131 | F-TRN-007 | |
| TP-132 | F-TRN-003 | |
| TP-133 | F-TRN-013 | |
| TP-134 | F-TRN-021 | shared with CLI (LN-073, CL-055, TD-147) |
| TP-135 | F-TRN-022 | |

Totals: 242 rows consumed (238 filed in these four categories plus 4 re-filed:
LN-076, IN-070, TD-001, TD-167) into 133 merged entries (SYN 38, TRN 23, DSC 27,
RES 45). Rows deliberately left with other groups and cross-referenced instead:
LN-005, LN-007, LN-008, LN-048, LN-071, LN-073, LN-074, LN-078, IN-004, IN-011,
IN-013, IN-036..IN-041, IN-065, IN-066, IN-067, IN-089, CL-003, CL-029, CL-067,
CL-072, CL-073, DD-010, DD-014, DD-027..DD-033, DD-071..DD-073, DD-078, DD-090,
DD-091, TD-039, TD-146, TD-151, TD-162, TD-175, TD-198, TP-141, TP-142, TP-143,
TP-172.

## Cross-survey findings

1. **Three anti-entropy protocols, no shared module, and a vocabulary
   contradiction.** The legacy node pulls `home` with `Heads`/`Ops` conversations
   (LN-037..LN-039; F-SYN-007..009). glade-discover runs
   `SyncStart/SyncOps/SyncEnd` rounds (DD-024..DD-026, TD-065; F-SYN-022). IC-3
   exchanges signed inventories and bundles (IN-043..IN-047, IN-070; F-SYN-024..028).
   An unused core frontier anti-entropy (IN-052) and a draft `ReplicaSync` (IN-053)
   add two more designs, and two schedulers exist (DD-026, IN-051). TP-070
   (GladeBuyBuildMatrix R8) calls the node's built connect-time round
   `SyncStart/SyncOps/SyncEnd`, but that name occurs only in glade-discover code.
2. **Two "who serves" implementations, and the newer one is unwired.** The node folds
   claims by highest epoch with no grant at its wall clock (LN-059, LN-048, TD-115).
   glade-discover projects owner-rooted, grant-checked claims and routes by exact
   slot and (epoch, claim_id) (DD-055, DD-056, TD-116). The cutover (DD-064) has no
   dependents, and the same-named record kinds are mutually unrepresentable (DD-097;
   TD observation 2). The documents also disagree: GladeDiscoveryModel §6 has a
   most-specific fallback, but the Design §6 core matches the exact slot (DD-056);
   the Model authorizes consumers inside discovery, but the Design keeps discovery
   authorization-blind (TD-119 against DD-010).
3. **Membership is static configuration in three places; the requirements are
   dynamic.** Peers come from `--config`/`--peer` (LN-060), the provisioning file
   (IN-060) and `KernelConfig` (DD-063). There is no join, growth or address-lookup
   code (TD-126, TD-128, TP-127, TP-128), although GDL-053 requires initially
   disconnected nodes to find each other. Lost links are never redialed (LN-061,
   LN-041). TP-123 rates address resolution partial, but address lookup is off in
   code (LN-065).
4. **Two declaration models and at least five shape vocabularies.** Clients type
   surfaces with glade-decl `BindingDecl` (DD-035, CL-033, CN-018). The node
   registers its own string-typed sysdata `BindingDecl` (LN-052, LN-053, DD-047,
   DD-048), never depends on glade-decl-rs, and no client reads `dir.bindings`.
   TD-087 rates the glade-decl type "implemented" in `dir.bindings`, which conflates
   the two. `Shape` numbering conflicts between glade-decl and the wire, and clients,
   glial and discover each have their own subset (DD-034, CL-031, TP-110; DD
   observation 2).
5. **Much of the declaration contract is accepted but inert.** Retention is stored
   but unenforced and TTL is dropped (DD-037, LN-052). `shape-profile=` is validated
   and discarded (DD-036). `domain` and `external` cannot be authored (DD-035).
   Glade-id derivation and canonical keys are unimplemented while consumers invent
   four key conventions (DD-040, DD-041, CN-019). Services can never be retracted
   (DD-045, DD-062), and declarations load only at boot (DD-072, DD-091).
6. **Client resume and interest release are half-built on each side.** The node
   computes the resume gap from announced heads (LN-035), but clients always announce
   none (CL-024). No client sends `Unsubscribe`, and the node ignores it (CL-025,
   LN-071), so ops fan out to unmounted zones until disconnect. Own-chain resume is
   duplicated in the kit and glade-gyld and absent in glade-gwz (CL-020, CN-011,
   CN-023). Unplaced-op resend lives only in memory (CL-021).
7. **Client replication rules diverge between implementations.** CRDT refs are
   ordered by `localeCompare` in TS and by bytes in Rust, and the order feeds the op
   hash (CL-016). The op hash is computed in four places (CL-018, DD-067), folds exist
   in three copies with different shape filtering (CL-022, CN-013), and the TS codec
   is not fail-closed (CL-039) although B2 requires it (TD-068). The WebSocket is
   hand-rolled twice, and the client-rs copy breaks RFC 6455 (LN-063, CL-043).
8. **Priority and backpressure are contradicted in documents and absent in code.**
   CL-048 records `Ops.pri` superseded by FIFO (Substrate §6 amendment 2026-09-24),
   TD-139 says the lane scheduler is built, and TP-133 and LN-036 say `OutQueue` has
   no production caller. Every legacy and client queue is unbounded (LN observations,
   CL-056). TP-076 designs credit-based backpressure for IC-3, but IN reports only
   busy refusal and a dial cap (IN-055, IN-051). TD-133 designs a stream per
   interest, while code multiplexes conversations on one bidi stream (LN-065, LN-067).
9. **Framings and transport traits multiply, and nothing negotiates versions.** The
   code has four peer and client framings: conversations (LN-067), whole-link rounds
   (IN-061), raw-TCP local append (IN-062) and the deprecated `peer.rs` driver
   (LN-044). There are three send seams: `CarrierPort` (IN-064) and two discover
   `Transport` traits with incompatible outcome vocabularies (DD-068, DD-069,
   TD-136). No link negotiates a protocol version (CL-047, TD-142, LN-007, IN-004).
10. **Document status lags code in this group, and IC-3 sync defects stay open.**
    TD-129 rates accept-time admission designed-only, citing "no EndpointHooks"
    (C17), while LN-005 implements the accept-hook door. TD-133 records relays off and
    TD-134 says n0 was ruled, while code offers n0 opt-in (LN-066) and TP-132 leans
    self-hosted. On the IC-3 side, R3 (IN-051) and R5 (IN-046, IN-050, IN-087) remain
    open under an aggregate NO-GO (TP-075, TP-076).
