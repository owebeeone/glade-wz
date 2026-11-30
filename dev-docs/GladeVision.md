# Glade Vision — where we are going, what we learned, how we get there

Date: 2026-11-30. Status: **DRAFT for owner review.** It synthesises existing
documents and the Glade v2 function catalogue. It is not a ruling, and it
changes no decision in [DecisionLog.md](DecisionLog.md).

Scope: `glade/*`, `glade-decl*`, `glade-discover` and the supplier repos, plus
what Grip (`grip-core`, `grip-react`) and `glial` must change to support them.
Storage engines are out of scope: Glade reaches durable domain storage only
through a supplier (adapter/producer), never through its own model.

Evidence base:
- [glade-v2/01-Functions.md](glade-v2/01-Functions.md) (435 functions, surveyed
  from code and documents on 2026-10-05) and its group files.
- [glade/GladeKernel.md](glade/GladeKernel.md),
  [glade/GladeRequirements.md](glade/GladeRequirements.md),
  [../glade/dev-docs/GladeSubstrateV1.md](../glade/dev-docs/GladeSubstrateV1.md).
- [glade/GladeAuthzModel.md](glade/GladeAuthzModel.md),
  [glade/GladeSupplierModel.md](glade/GladeSupplierModel.md),
  [glade/GladeP2PFirstTopology.md](glade/GladeP2PFirstTopology.md),
  [glade/GladeRecordEnvelope.md](glade/GladeRecordEnvelope.md).
- [IrohGladeMapping.md](IrohGladeMapping.md),
  [glade/GladeMetadataExposureTable.md](glade/GladeMetadataExposureTable.md),
  [GladeArchitectureDiscussion.md](GladeArchitectureDiscussion.md),
  [GladeProblemInventory.md](GladeProblemInventory.md),
  [KeyManagementProject.md](KeyManagementProject.md).

Code facts below come from the v2 catalogue unless marked otherwise. The
members have moved on since 2026-10-05, so each one should be re-checked
before work relies on it.

---

## 1. The vision

### 1.1 One sentence

**Glade brings Grip's declarative discipline to the distributed side.** A UI or
agent declares the surfaces it reads and writes. Suppliers declare the surfaces
they answer for. Glade carries changes between them live, between any contexts
on any machines, with identity, authority and integrity checked at every hop.

### 1.2 What that means in practice

1. **A Grip UI gets a live backend for free.** A tap declares a shared surface:
   `(share, glade_id, shape)` plus a key. Glial binds it to a local store and,
   if configured, to a Glade session. Remote changes appear in the tap as
   incremental events, and local changes leave as attributed ops. Components do
   not change when the tap moves from a mock to a supplier (the
   `tap.set('mock' | 'real')` seam).
2. **The same mechanism links contexts on different machines.** Two browsers,
   a browser and an agent, or two nodes in different places all exchange the
   same ops for the same `(share, glade_id, key)` stream. Whether a peer is
   "local" or "remote" is a matter of trust and placement, not a different
   protocol ([GladeAuthzModel §7a](glade/GladeAuthzModel.md)).
3. **Suppliers are the only server-side code.** Every endpoint is a declared
   surface backed by a supplier: files, terminals, gwz, gyld, chat, a database.
   A supplier owns its storage and its effects. Glade never sees a supplier's
   backing store, only the surfaces the supplier serves
   ([GladeSupplierModel §5](glade/GladeSupplierModel.md)).
4. **Nodes route, store op logs and resume; they never interpret payloads.**
   The node is "a replica with better uptime, plus a router" and must stay
   payload-agnostic ([GladeSubstrateV1 §6](../glade/dev-docs/GladeSubstrateV1.md)).
   This one property is what later allows encrypted payloads through
   untrusted nodes without a redesign (§3.5).
5. **iroh connects nodes; Glade does the rest.** iroh gives authenticated,
   NAT-traversing, relay-capable connections between node keys. Discovery of
   services, authority, scope and replication are Glade's
   ([IrohGladeMapping §1](IrohGladeMapping.md)).
6. **Humans and agents use the same door.** Both arrive as principals with
   attenuated capability chains. "The operator clicks a button" and "an agent
   does it on request" are one feature with one check and one audit trail
   ([EstateVision §1](EstateVision.md)).

### 1.3 The layers

```
  Grip / grip-react     taps, drips, contexts, components         (local graph)
        │  ShareDecl (opaque to grip-core)
  Glial                 binder, local-first store, shape assembly,  (client kernel)
        │               identity/keys, receipts, decrypt point
        │  session: HELLO · SUBSCRIBE/UNSUBSCRIBE · APPEND/OPS · HEADS · EXCHANGE · CHANNEL
  Glade node            route · op-log store · resume · enforce     (never folds payloads)
        │  same frames, node↔node
  iroh                  endpoint keys, QUIC, hole punching, relays, address lookup
        │
  Glade node(s) ──── suppliers (wire-attached authority sessions)
                       └─ adapters to storage, processes, external systems
```

The browser holds a full TypeScript session and folds locally. It talks to its
node over a WebSocket carrying the same frames iroh carries between nodes
(GQ-2). A supplier is an ordinary authority session over the wire (P00-a);
running it in-process is an optimisation with identical semantics.

### 1.4 Non-goals

- Glade does not run UI graphs, compose applications or decide session policy
  ([GladeKernel](glade/GladeKernel.md) non-goals).
- Glade does not pick a storage engine. Its own op-log retention sits behind a
  store port; domain data belongs to suppliers.
- Glade does not need a central server for validity. HTTP and a single hub are
  allowed as deployments, never as the authority model
  ([GladeP2PFirstTopology](glade/GladeP2PFirstTopology.md)).
- Consensus is not the default. Most state converges by fold over signed op
  sets. Ordered coordination is reserved for the few things that need
  exclusivity (§3.7).

---

## 2. The core model in brief

| Term | Meaning |
| --- | --- |
| Share (domain) | A replicated state domain with stable identity. Carries its own policy. |
| Zone (key) | Who converges inside a share: `commons`, or `private(self)` derived from the authenticated principal (GDL-039, AZ-16). |
| Surface | `BindingDecl (glade_id, shape, authority, domain, zone, retention)`, declared in `<app>.glade` and loaded as data (GDL-037). |
| Stream | `(share, glade_id, key)`: the replicated unit, with its own logs, heads and fold. |
| Op | `(origin, seq, prev_hash, causal_refs, payload)`. Origins append only to their own chain. |
| Shape | Payload type + fold + retention: `value`, `atom`, `log`, `stream`, `swmr`, `crdt`; `exchange` is a separate correlated path (GDL-041). |
| Supplier | The authority-side module behind one or more surfaces (GDL-040). |
| Session | One peer's identity + bindings + destinations; owns resume. |
| Grant | A signed, attenuable capability record held in the share's policy binding. |

**Convergence comes from folding the same op set the same way, not from
coordination.** Claims and leases choose who admits writes for a zone or who
runs an effect. They are fenced by epochs, but they never replace the fold as
the source of state.

---

## 3. Identity, trust and encryption, designed in now

The owner's direction: trust and encryption can be among the last things we
**build**, but the design must not make them impossible without a rewrite. This
section says what has to be in the bones from the first live slice, and what
can be added later as data and adapters.

### 3.1 Four questions, kept apart

From [GladeArchitectureDiscussion §3](GladeArchitectureDiscussion.md):

1. **Origin and integrity.** Which key signed this, and were the bytes altered?
2. **Authority.** Does the receiver accept a grant that lets this signer do this?
3. **Validity.** Do schema, shape, causal order and application checks accept it?
4. **Applicability.** Are grant, term, revocation knowledge and freshness good
   enough for this use, now?

Confidentiality is a fifth, separate question: **who can read the payload.** A
signature answers none of the other four on its own, and encryption answers
none of the first four at all.

### 3.2 The identities

Every identity below must exist as a distinct type and record kind from the
start, even while enforcement is allow-all.

| Identity | Key | Certified by | Used for |
| --- | --- | --- | --- |
| Account / org root | Ed25519 root key | creation (creation mints the root, GDL-034) | anchoring every chain for resources it owns |
| Device | device key, non-exportable where possible | root, by device-cert record | authenticating sessions (key-signed session) |
| Operator | operator principal (a root) | itself | node trust and placement (GDL-031) |
| Node | `node.key` | operator principal, by node record | signing directory records, HELLO, claims |
| Transport endpoint | iroh `endpoint.key` | node, by `NodeTransportBinding` | connection admission only; never authorisation |
| Session | ephemeral | device proof at HELLO, or operator-vouched | binding a connection to a principal |
| Writer origin | per-origin key + epoch | principal, by origin certificate | signing ops on its chain |
| Agent / service | own key | sponsor, by attenuated grant chain (AZ-15) | acting on someone's behalf, narrowly |
| Share | stable id, opaque on the wire | the creating principal | naming the domain; never an endpoint id |

Rules that follow:
- **Never authorise by transport id.** iroh proves "this connection is endpoint
  K". The binding record turns that into "node N", and node trust turns it into
  placement rights. Each step is separate data
  ([GladeP2PFirstTopology, identity split](glade/GladeP2PFirstTopology.md)).
- **Nothing unauthenticated becomes replicated authority.** An unauthenticated
  session may read what policy allows anonymously. It may never append records
  that peers treat as identity or grants.
- **Agents are never free-standing users.** Their rights arrive by attenuation
  from sponsors, so revocation and attribution follow automatically
  ([GladeAuthzModel §7a](glade/GladeAuthzModel.md)).

### 3.3 Trust is a scoped relation, not a boolean

From GAD-01 and GladeAuthzModel §7a. A node can be trusted for exactly one or
more of these, per share:

| Responsibility | Granted by | What the node can do |
| --- | --- | --- |
| carry traffic (relay) | deployment admission (relay token, accept list) | forward bytes; sees ids, sizes, timing |
| hold replica (plaintext) | `replica.hold` to its operator, in the share's policy | store, fold, window and serve reads to authorised sessions |
| host sessions | `session.host` to its operator | admit and authenticate client sessions |
| serve a surface | `provider.attach(share, glade_id)` (B1) | be the authority for that surface, epoch-fenced |
| execute effects | grant on the effect verb, checked at execution | run commands, write sources |

A node can be trusted to carry a share without being trusted to read it. That
is the basis for the untrusted-node design below.

### 3.4 Passing data through untrusted nodes

**Integrity is end to end already, by design.** Ops are signed by their origin
and chained by `prev_hash`. Any node can verify any op without trusting the
path it arrived on. An untrusted node in the path can withhold or delay
(denial of service) and observe what it stores. **It cannot forge or reorder
an origin's chain undetectably**
([GladeAuthzModel §7a](glade/GladeAuthzModel.md), GQ-9). For this to hold:
- **application ops must be signed**, not only directory records (today they
  are not, §5.2);
- verification must not depend on who delivered a record. Judge the record on
  itself, then decide whether to keep it.

**Confidentiality needs a separate tier.** Three tiers per share
([GladeAuthzModel §7a](glade/GladeAuthzModel.md)):

1. **Operator-trusted plaintext (default).** Nodes whose operator the share
   accepts hold plaintext. Folds, windows, derived surfaces and services work
   on the node.
2. **Blind relay / end-to-end.** Payloads are encrypted under a share content
   key. Nodes without the key route and store ciphertext and still do resume,
   because heads are `(origin, seq, hash)` and need no plaintext. Node-side
   compute is forfeit on this tier.
3. **Confidential compute.** Named, not built.

**"Trusted nodes bypass" is the tier rule applied per node.** A node granted
`replica.hold` receives the share key (or plaintext over an authenticated
channel) and can do node-side work. Every other node in the path is a blind
relay for that share. The same share can be plaintext on its owner's node and
on an accepted data-centre operator's nodes, and ciphertext everywhere else.

### 3.5 What must be in the bones now

These are cheap now and very expensive later. None of them requires turning on
enforcement or encryption.

| # | Put in now | Why it prevents a redesign |
| --- | --- | --- |
| B-1 | **Envelope split: routing header vs payload.** The header carries only what a router needs: opaque share/stream ids, origin, seq, `prev_hash`, causal refs, key epoch, signature. The payload is opaque bytes. | Encrypting the payload later changes nothing a router reads. |
| B-2 | **Opaque ids on the wire.** Share and stream ids are hashes or random ids; human names live in declarations that only authorised parties hold. | Metadata leakage to relays is bounded without re-keying every stream (GDL-010). |
| B-3 | **`enc` and `key_epoch` fields on every op**, with `enc = none` today. | The encrypted tier is a new value in an existing field, and mixed plaintext/ciphertext histories stay readable. |
| B-4 | **Sign every op**, with a domain-separated signature over header + payload hash. | End-to-end integrity through untrusted nodes; equivocation is provable. |
| B-5 | **Folds run only where keys are.** Glial and suppliers fold; the node never needs payload plaintext for routing, resume or claims. | Keeps the node valid as a blind relay. Any node-side fold (a derived surface, a window) is declared as a placement that requires the plaintext tier. |
| B-6 | **Caller context beside every request** (`ProviderCallContext`, B3): principal, device, evidence, assurance, correlation, forwarding provenance. | Authorisation and attribution can be enforced later without changing supplier APIs. |
| B-7 | **Capability reference slot on HELLO, SUBSCRIBE, APPEND and EXCHANGE**, carrying the hash of the claimed chain. | Turning on `check()` is a hook change, not a wire change. |
| B-8 | **Protocol version and feature negotiation on every link** (client and node), using ALPN between nodes and HELLO fields on the WebSocket. | Every later change in this list is a negotiated feature, not a flag day. |
| B-9 | **Policy lives in the share's own policy binding** and replicates exactly as far as the data (closure property, GladeAuthzModel §4). | Any node holding a share can check reads locally; key distribution (§3.6) can hang off the same records. |
| B-10 | **Placement consulted at dissemination**: a node sends a share's records only to peers whose operator holds `replica.hold`, or sends ciphertext only. | This is the switch between tiers. Without it, encryption is the only control. |
| B-11 | **A development trust root that exercises real signatures** (GAD-03): automatic scoped grants for known development identities, verified for real. | Allow-all becomes a policy setting, not missing code. |

### 3.6 Encryption, when we build it

A sketch for the later phase, so the bones above are checked against something
concrete. It is not a selection.

- **Share content key per epoch.** Each share (or zone) has a symmetric key.
  The epoch advances whenever the set of principals or operators entitled to
  plaintext shrinks. Ops record the epoch they were sealed under (B-3).
- **Key distribution as grants.** A key-wrap record wraps the epoch key to each
  entitled device or operator key. It lives in the policy binding next to the
  grants, so it reaches exactly the nodes that hold the share (B-9).
- **Revocation is forward-only.** A removed member keeps what they already
  decrypted. The new epoch stops new reads, the same honest limit grants have
  (GDL-009).
- **Private zones** are encrypted to the owning principal's devices. That turns
  "privacy is an identity-bound key" (B4) from routing privacy into
  cryptographic privacy on untrusted hops (AZ-10).
- **Bulk data** (files, checkpoints) is content-addressed and encrypted before
  addressing, so a blob store or `iroh-blobs` port only ever sees ciphertext.
- **Key custody** stays in the key-management subproject: handles, not raw keys,
  in every state machine ([KeyManagementProject](KeyManagementProject.md)).
  In the browser, glial holds device keys as non-exportable WebCrypto keys.

Open choices for that phase: group-key protocol (simple re-wrap per epoch versus
an MLS-style tree), how a node with `replica.hold` but no user present gets
epoch keys, and what survives of resume on store-and-forward relays (AZ-10).

### 3.7 Exclusive authority, separately

Effects (run a command, save a file, write a database row) need one authority
at a time, fenced by a monotonic epoch that the **source itself** checks
([GladeProblemInventory GPI-10](GladeProblemInventory.md)). Registry
leadership or a lease in a fold cannot stop an obsolete provider from writing a
file. So:
- claims and attach epochs pick the authority (B1);
- the supplier's adapter enforces the fence at the source;
- consensus (Raft) is used only where a resource genuinely needs ordered,
  exclusive decisions, and never for ordinary shared state.

---

## 4. Live updates: UI and cross-machine contexts

### 4.1 The path of one change

1. A component calls a tap. The tap's `ShareDecl` names the surface.
2. Glial mints an op on the local origin chain, writes it to the local store
   first, folds it and emits an event to the tap.
3. The session sends `APPEND`. The node checks the session (B5), the grant
   (`check()`), and the zone key derivation (B4), then appends and fans out
   `OPS` to subscribers, and to peer nodes in the share's placement set over
   iroh.
4. Each receiver verifies the signature and chain, folds and emits incremental
   events. Grip re-renders only what changed.
5. On reconnect, `HEADS` exchange ships the gaps in both directions. Taps see
   pending, confirmed, stale or unavailable as explicit states.

Effects take the exchange path instead. The client submits intent, the
authority validates and performs it, then appends the canonical result with
the caller's context preserved (H-R3).

### 4.2 Sharing parts of a context between machines

The target is that any part of a Grip context graph can be shared with another
context: a second browser, a phone, or an agent. That requires:
- **Stable glade ids from declared inputs**, never from runtime artefacts such
  as class names or context paths (GQ-6), pinned in a checked-in manifest.
- **Canonical keys**: deterministic CBOR of the declared parameter shape, so the
  same parameters on two machines name the same stream.
- **Shared versus session-local inputs** made explicit per input (GDL-030), so
  "my cursor" and "our document" are different zones, not different code.
- **Dynamic sharing at runtime**: appending a `BindingDecl` plus the grants for
  it as ordinary records (GDL-037), so a context can offer a surface to a named
  principal while running. This is also the hook for headless agents and for
  joining a new supplier to a running app (EstateVision T2).
- **Delegated references** (GDL-004): an agent receives a narrow, revocable
  capability for one surface, not the whole session.

### 4.3 What Grip and Glial must provide

| Package | Needed for the vision |
| --- | --- |
| `grip-core` | Keep `ShareDecl` opaque (it is). Expose mount/unmount so interest can be released. Surface request state for pending, stale and unavailable (the async request-state work already in the repo). |
| `grip-react` | Render receipt and availability states without component rewrites. |
| `glial` | Hold the only session reference (GDL-035). Hold device keys and sign ops. Send `UNSUBSCRIBE` when the last mount goes. Announce real heads on resume. Expose receipt states. Fail closed on decode (B2). Be the decrypt point for the encrypted tier. Generate, rather than hand-write, the wire codec from the taut corpus. |
| `glade-decl*` | Be the one declaration source for clients **and** the node, with one shape vocabulary (GDL-041) and derived glade ids and keys. |

---

## 5. Where we are (as of the v2 catalogue, 2026-10-05)

### 5.1 What works

- **The substrate spine.** Per-origin op logs with `prev_hash` chains, browser
  folds, value/log/swmr/crdt shapes, zones (commons/private) end to end
  through the Rust node and the browser (GladeZones, M-LIMP).
- **The stack composes.** taut → grip-core/react → glial (0.1.0 released) →
  glade node → suppliers. A six-repo collaborative-text demo landed as one gwz
  commit ([EstateVision §4](EstateVision.md)).
- **Suppliers as the endpoint unit.** `glade-gwz`, `glade-gyld` and `glade-chat`
  attach over the wire, serve exchange and log surfaces, reattach on drop and
  answer failure as data.
- **Node identity over iroh.** Separate `node.key` and `endpoint.key`, a signed
  `NodeTransportBinding` with revocation, accept-time admission against the
  binding fold, and a mutually signed peer HELLO bound to the TLS exporter.
  Directory (`home`) records are origin-signed and chain-verified.
- **Function count.** 435 functions: 183 implemented, 96 partial, 120
  designed only, 35 future ([01-Functions](glade-v2/01-Functions.md)).

### 5.2 What does not work yet

| Area | State |
| --- | --- |
| Client identity | Self-asserted. `Hello.capability` is never filled (client-ts sends `capability: null`, checked 2026-11-30). An unauthenticated HELLO can append signed principal records that reach every peer. |
| Application ops | Unsigned: the wire `Op` has no signature field, and `share`/`glade_id` travel as readable strings (checked 2026-11-30). Only directory records are signed. |
| Caller identity at suppliers | Absent. Suppliers allow-list verbs and take the principal from the payload. |
| Authorisation | Three incompatible models (legacy string verbs, IC-3 signed evidence, discover owner-rooted grants), no shared seam, grants fixed at startup. |
| Dissemination scope | Content flows to any accepted peer that asks; the whole grant table reaches every peer ([MetadataExposure §6](glade/GladeMetadataExposureTable.md)). |
| Membership | Static configuration in three places; no join, growth or address lookup; lost links not redialled. Relays and address lookup are off. |
| Sync | Three anti-entropy protocols. Client resume is half-built: client-ts can now announce heads on an opt-in `resume`, but the default HELLO announces none; the node now handles `UNSUBSCRIBE`, but no client sends it (checked in code 2026-11-30). |
| Declarations | Two models (client `BindingDecl`, node string records); five shape vocabularies. |
| Wire | No version negotiation; no slots for proof, caller context or attach epochs; four framings. |
| Lifecycle | Detached tasks; readiness parsed from stdout; unbounded queues; blocking I/O under async locks. |
| Encryption | Transport only (iroh QUIC/TLS). No payload encryption design beyond the tier sketch. |

### 5.3 Parallel work that is paused

- **IC-3** (independent CRDT production integration) is frozen as it stands.
- **Raft** exists only in proofs.
- **Authorisation, key management and replica recovery** are briefs, not
  settled designs (GDL-060 to GDL-063).
- **Glade v2** stage 1 (the function catalogue) awaits owner review; stages 2
  to 4 (modules, lifecycle conventions, interface friction log) are pending.

---

## 6. What we have learned

These are lessons for the next design, not a list of defects.

1. **Deferring enforcement is fine; deferring identities and wire slots is
   not.** Substrate V1 allowed "signatures and capability proofs" to be
   deferred. The consequence was a wire with no room for proof, caller context
   or epochs, so every security step became a wire change. Keep enforcement
   allow-all as long as needed, but make every identity real and every slot
   present from the first live slice (§3.5).
2. **The door is the trust boundary.** Self-asserted identity at HELLO
   propagated into signed, replicated records on every peer. Whatever crosses
   the session boundary unauthenticated must stay local and unprivileged.
3. **Authority is data that changes while running.** Grants, policy, owner
   roots and bindings were all fixed at startup, so revocation needed a
   restart. Everything that confers authority must be a folded record, with
   decisions re-evaluated when the fold changes.
4. **Where policy lives decides who can check it.** Grants ended up in the home
   share and were replicated everywhere, contrary to the "policy rides the
   share" design. Place authorisation state first, then build replication
   around it.
5. **Parallel variants multiply cost.** Legacy, discover and IC-3 each grew
   their own authorisation, anti-entropy, claims, signing and framing. None
   could replace the others, and none was finished. One seam, evolved and
   migrated, beats three clean starts.
6. **Integration is the risk, not algorithms.** Leader election, CRDT merge and
   signing are commodity. What failed was joining the parts: two declaration
   models, three "who serves" folds, two hand-written clients that drifted.
   Generate shared code from the taut corpus, and make one declaration source
   serve clients and the node.
7. **Contracts and review outran working software.** The IC-3 cycle produced
   careful contracts and dual reviews and then froze, while the development
   system still could not run end to end. Documents lagged the code in both
   directions. A thin vertical slice that runs, with documents derived from it,
   would have surfaced the integration failures earlier.
8. **iroh is a carrier and node finder, nothing more.** It gives authenticated
   connections, NAT traversal, relays and address lookup. `iroh-docs` does not
   fit Glade's record model (last-writer-wins, namespace secrets, no
   revocation, time in the merge). Use iroh fully at its layer and keep
   everything above it in Glade.
9. **Say what "accepted" means at each boundary.** Acknowledging before
   durability, and one receipt word with four meanings, made every recovery
   question ambiguous. Each boundary (memory, local replica, remote node,
   source) needs its own receipt type.
10. **Lifecycle is part of the API.** Detached tasks, stdout readiness parsing
    and unbounded queues made shutdown, backpressure and testing hard. Owned
    tasks, typed lifecycle outcomes and bounded queues belong in the module
    contract (sdax, GDL-049).

---

## 7. Shortcomings and how to avoid them

| Shortcoming | Design rule that prevents it |
| --- | --- |
| Unauthenticated sessions append replicated records | HELLO proves device possession (or is marked vouched and attenuated). Unauthenticated sessions cannot author records peers treat as authority. Negative test: a forged HELLO cannot change any peer's fold. |
| Unsigned application ops | Every op is signed by its certified origin key; verification is independent of the delivering peer. |
| No caller context at suppliers | `ProviderCallContext` is built by the node and delivered beside the request; a payload principal never overrides it. |
| Three authorisation models | One `check(chain, grant_fold, resource, verb)` pure function with golden vectors in Rust and TS, behind one replaceable provider (GDL-060). Old record kinds are read as history only. |
| Authority fixed at startup | Grants, revocations, bindings and placement are records; live streams are re-checked when the fold changes. |
| Grants replicated everywhere | Grants live in each share's policy binding; dissemination checks placement (B-9, B-10). |
| Three anti-entropy protocols and two claim families | One sync protocol (heads + gap shipping) and one claim family, owned by one module. Variants are migrated or deleted, not kept beside. |
| Two declaration models, five shape vocabularies | `glade-decl` is the single source; the node depends on `glade-decl-rs`; shape ids come from GDL-041 only. |
| Hand-written, drifting clients | Codecs and folds generated from, or conformance-tested against, the taut corpus. One fold implementation per language. |
| No wire versioning | ALPN versions between nodes, HELLO feature negotiation on WebSocket; unknown features fail closed. |
| Static membership | Invite tickets (iroh-tickets carrying a signed grant), address lookup against self-hosted DNS, self-hosted relays, automatic redial. |
| Resume and interest half-built | Clients announce heads and send `UNSUBSCRIBE`; the node honours both; tests cover reconnect without duplicates. |
| Unbounded queues, detached tasks | Bounded queues with explicit overload answers; owned tasks under sdax; readiness as a typed signal, not stdout. |
| Docs and code disagree | Status is derived from code and tests; documents cite code locations; one status table per area. |
| Review loops stall delivery | Review gates apply to frozen interfaces and release candidates; vertical slices run end to end before their contracts are frozen. |

---

## 8. The path from here

Each phase ends with something that runs. Enforcement and encryption come late,
but phase 1 puts in every identity and slot they need.

### Phase 0 — Decide and consolidate

- Owner review of the v2 function catalogue; stage 2 module cut.
- Settle the blocking decisions in
  [01-Functions §Open decisions](glade-v2/01-Functions.md): authorisation
  custody, key custody, record visibility, exchange model, Raft scope,
  discovery (adopt `glade-discover` or replace it).
- Pick the one surviving variant for authorisation, anti-entropy, claims,
  signing and framing. Mark the others as history.

*Done when:* one module map with one owner per capability, and a list of
variants to delete.

### Phase 1 — Identity bones and wire v2

- Envelope split, opaque ids, `enc`/`key_epoch` fields, op signatures (B-1 to
  B-4).
- Caller context, capability slots, version negotiation (B-6 to B-8).
- Device certificates and key-signed client sessions; operator-vouched
  sessions marked as such.
- Development trust root with automatic scoped grants, verified for real (B-11).
- Glial holds device keys and signs ops; the codec is generated and fails
  closed.

*Done when:* every op and session in the development system carries a real,
verifiable identity, with enforcement still allow-all.

### Phase 2 — The live UI golden path on one node

- Grip tap → glial → node → supplier → back to every subscribed tab, with
  resume (real heads), `UNSUBSCRIBE`, bounded queues and receipt states.
- Suppliers receive caller context; storage is reached only through a supplier
  adapter.
- One declaration source (`glade-decl`) for clients and node.

*Done when:* the GripLab terminal and one CRUD surface run end to end, survive
reconnect without duplicates, and show pending/confirmed/unavailable in the UI.

### Phase 3 — Many machines over iroh

- Dynamic membership: invite tickets, address lookup, self-hosted relay,
  redial.
- One anti-entropy protocol between nodes.
- Placement checked at dissemination (scope model N, as ruled 2026-09-21):
  records go only to nodes whose operator holds `replica.hold`.
- Two machines sharing parts of one context live (§4.2), including one
  initially disconnected node that later joins (GDL-053).

*Done when:* a laptop and a remote node share a live surface across NAT, and a
third node without placement never receives that share's records.

### Phase 4 — Authorisation enforcement

- `check()` at HELLO, SUBSCRIBE, fan-out, APPEND and EXCHANGE, re-evaluated on
  fold change.
- Grants in share policy bindings, runtime revocation, attach epochs (B1),
  derived-surface closure (D3), co-signed verbs for agents.
- Agent enrolment by sponsor attenuation.

*Done when:* the authz negative tests pass (forged HELLO, forged DTO principal,
out-of-scope verb, revoked device, stale attach epoch), and allow-all is only a
configuration.

### Phase 5 — Dynamic sharing and live extension

- Runtime `BindingDecl` + grant appends to share a context surface with a named
  principal or agent.
- Hot join of a new supplier into a running node (EstateVision T2).
- Delegated references for agents (GDL-004).

*Done when:* an agent, given a narrow grant, reads and drives one surface of a
running app, attributed, and loses access on revocation.

### Phase 6 — Confidentiality through untrusted nodes

- Share content keys per epoch, key-wrap records in the policy binding,
  rotation on membership loss.
- Blind-relay nodes store and forward ciphertext and still resume.
- Private zones encrypted to the owner's devices.
- Optional topology scoping (model T) if share ids and heads must not reach
  unplaced nodes.

*Done when:* a share replicates through a node that holds no key, the node
cannot read it, and a trusted node in the same mesh still folds and serves it.

### Later

- Sharded registries and distributed indexes for large deployments (GAD-04).
- Raft only for resources that need exclusive ordered decisions.
- OS and hardware key providers; quorum or threshold signing if a threat model
  requires it.
- Confidential compute.

---

## 9. Questions for the owner

1. **Phase order.** Is the golden path (phase 2) more urgent than multi-node
   (phase 3), or should one live cross-machine surface come first?
2. **Which v1 variant survives** for authorisation, sync and discovery? This
   document assumes one of each but does not pick.
3. **Encrypted tier scope.** Is "blind relay" required for a first external
   deployment, or is operator-trusted plaintext enough until phase 6?
4. **Opaque ids now.** Should phase 1 switch share and stream ids to opaque
   values, accepting the migration cost now rather than later?
5. **Glade v2 relationship.** Should this vision become the "requirements
   baseline" and "lessons" stages of the v2 redesign, or stay separate?
