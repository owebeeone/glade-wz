# F1: identity-trust, authorization and key-custody functions

Date: 2026-10-05. This merges the seven surveys in `../survey/` for the categories
identity-trust (IDT), authorization (AUZ) and key-custody (KEY), following
`README.md`. It is a read-only merge: no code, build, test, git or gwz operation.

- **Counts.** 90 merged entries: IDT 25, AUZ 49, KEY 16. They consume 177 source rows:
  171 filed under these categories and 6 re-filed from other categories (DD-051,
  DD-053, TD-098, TD-119, TD-129, TP-073).
- **Moves between these three categories.** Each row went to the entry whose
  behaviour it implements:
  - into IDT: IN-008 and TD-032 (from AUZ); IN-018, LN-024 and DD-015 (from KEY);
  - into AUZ: CL-003, DD-002 and TP-012 (from IDT); IN-019 and TD-044 (from KEY);
  - into KEY: IN-003, TP-010 and DD-004 (from IDT).
- **Reconciled status mix.** The first status in each *v1 status* cell is counted:
  implemented 29, partial 22, designed-only 26, future 13, deprecated 0.
- **Status rule.** Code (LN, IN, CL, CN and the code rows of DD) decides implemented
  or partial. TD and TP can add only designed-only or future. Where they disagree,
  both are given.
- **Variant names.** legacy = `glade/node` outside `independent/`; independent =
  the IC-3 stack; discover = `glade-discover`; client-rs and client-ts. Consumers
  (grazel, glade-gwz, glade-gyld) and glial are named when they carry a variant.
- **Citations.** Code locations are in the source survey rows. Notes cite a location
  only for a defect or a contradiction. Survey IDs outside the Sources column are
  "see also" pointers to rows merged by other groups.

## Identity-trust (IDT)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-IDT-001 | Node identity key | Load `node.key` (a 32-byte Ed25519 seed) or mint it from OS randomness. The node id is the hex public key, so a peer checks it with no lookup. | startup | implemented (code); partial (TD-010) | legacy only. The independent stack holds its node seed in the provisioning file instead (F-KEY-002): **duplication** | LN-001, TD-010 | `<instance>/node.key` | sync, inside boot; `Boot` and `NodeIdentity` keep the seed in memory | **Contradiction:** earlier documents derive the id as `hex(sha256(node.key))` (SP-P4; IrohGladeMapping §2), but the code and the 2026-09-24 decision use the public key (TD-010). TD-010's load-time check against the node's own `NodeRecord` is not confirmed by LN. Replacing the key loses the identity; it cannot forge one (LN-001). File protection is F-KEY-001. See also LN-058 (DSC node presence). |
| F-IDT-002 | Endpoint transport key | Load or mint `endpoint.key`, a second Ed25519 seed whose public key is the iroh endpoint id. Kept apart so node identity survives replacing the transport key. | startup | implemented | legacy (`endpoint.key`). The independent stack derives it from a provisioned seed (F-KEY-002). | LN-002 | `<instance>/endpoint.key` | sync, inside boot | Realizes the identity split (F-IDT-023). See also LN-065 (TRN carrier). |
| F-IDT-003 | Transport-key binding | At boot, sign and append a `NodeTransportBinding` for the current endpoint key and a revocation for every other bound key. Fold them into Live, NotYet, Revoked or Unbound per (endpoint, node) at the reader's clock. Refuse to boot if the current key is revoked. | startup (append); internal (fold) | implemented (code); designed-only (TD-008); future (TP-004) | legacy only | LN-003, LN-004, TD-008, TP-004 | records.json `dir.transport-bindings`, `dir.transport-revocations` | sync; the fold is pure | **Documents lag the code.** TD-008 cites GladeMetadataExposureTable C18 ("unbuilt") and SP-R2 ("no ruling fixes the fields"). TP-004 says the binding waits on key_custody (Q11, open). The record has its own signature domain besides the envelope's (LN-003). A revocation wins permanently; records that do not prove themselves are counted as `ignored` (LN-004). A clock at or below 0 mints no binding. |
| F-IDT-004 | Peer admission at accept | Admit an inbound endpoint key at the QUIC handshake, and a node at HELLO, only if a live binding names the pair or the operator configured the key (first contact). Report refusals. | peer connect | implemented (code); designed-only (TD-129) | legacy only. The independent stack maps transport ids through static provisioned peers (IN-060, DSC). | LN-005, TD-129 | reads the binding fold in served store `home`, loaded at `enable_mesh` | sync check inside the async accept hook | Re-filed TD-129 from TD discovery-membership. **Defects:** it reads the wall clock directly (`transport.rs:368,374`), not `ClockPort`, and `Door` also carries the report and status sinks (two concerns in one type). TD-129 also wants ALPN filtering, a revision-identified view of the fold, and fail-closed behaviour while the clock is uncertain. Its source (GladeMetadataExposureTable C17, "no EndpointHooks") predates LN-005. See also LN-060 and CN-021 (operator-configured peer keys). |
| F-IDT-005 | Cut links on transport-key revocation | When a newly landed revocation names the endpoint key that a live link uses, end that link, even if its HELLO came before the revocation. | internal (peer record ingest) | implemented | legacy only | LN-006 | none | async, under the cut | The grant counterpart is F-AUZ-020. |
| F-IDT-006 | Peer node authentication (HELLO) | Run the first exchange on each carrier link: a mutually signed HELLO that binds node ids, endpoint ids, roles and the TLS-exporter channel, verified within a deadline, then the binding check. | peer (dial, accept) | implemented | **Duplicated:** legacy `NodeHello` and `NodeWelcome`, protocol 4 (`peer.rs`); independent four-message IC-3 HELLO (`independent/node/exchange.rs`) with its own exporter label (IN-063) | LN-007, IN-004, TD-007, TP-003 | none. The independent stack maps transport ids through provisioned peers. | async. Legacy `HELLO_WITHIN` is 10 s. The independent stack has a deadline per send and receive that closes the link; sign and verify run synchronously under the session `std::Mutex`. | Neither variant negotiates version or capability. The legacy variant has one global protocol number, and a mismatch fails. IC-3 checks only equality of the whole `IdentityBinding` (IN-004; TP-003). HELLO authenticates the forwarding node, not the original requester (TP-003). TD-007 cites C4 (`verify_peer` accepts any id), and TD's interface inventory calls the signature a stub digest; both predate LN-007's signed transcript. See also IN-063 (TRN). |
| F-IDT-007 | Known-node record gate (D9) | Take a peer's `home` records only from this node or from nodes whose HELLO verified during this run; defer the rest to the next pull. | internal (record ingest) | implemented | legacy only | LN-008 | none (in memory, per run) | sync | Not persisted: after a restart, records of nodes not yet linked are deferred. This conflicts with TD-014 and TD-123 (DSC), which judge a record on itself, not on who delivered it. |
| F-IDT-008 | Record authorship (sign own, verify on ingest) | Seal every own directory record with an origin signature over canonical bytes. Accept a record only with a valid origin signature and per-origin chain, whichever node delivered it. | internal (append); peer, startup (ingest) | implemented (legacy `home` records; discover kernel with host-supplied verdicts); partial (TD-014: application `Op` is unsigned) | **Three schemes:** legacy `SignedRecord` envelope on `home`; discover `SignedOp` field 11, with host verdicts (DD-003) and host signing through `AppendHost` (DD-015); independent signed proof bodies (F-KEY-003) | LN-024, TD-014, DD-003, DD-015 | records.json; served store `home` journals; discover host accepted-op store | sync | Only `home` records are signed. The application `Op` has no signature field (SP-P3a; TP interface inventory). The legacy per-stream field table is copied by hand from the IR (`envelope.rs:252-277`). The discover kernel never verifies, and no production verifier or `AppendHost` exists (DD-003, DD-015). Node and discover signed records cannot represent each other (DD-097). See also LN-086 (OPS set-aside of unsigned records) and TD-102 (RES envelope). |
| F-IDT-009 | Client session principal binding | Bind a client session to a principal at `Hello`. The design requires proof by a root-certified device key or an operator-vouched session, and fails closed for unknown or revoked devices. | client, supplier kit, grazel | partial (code binds on the client's word); designed-only (device-cert authentication: TD-006, TP-005) | node `server.rs`; client-rs and client-ts `hello`; Rust supplier kit; grazel name validation, which re-implements the node's Hello rules | LN-009, CL-002, CN-002, CN-003, TD-006, TP-005 | records.json and served store `dir.principals`: an unknown principal auto-appends a `PrincipalRecord` | async; the binding is session-scoped. Rust keeps a FIFO of waiters; the TS promise is never rejected on a drop. | **Security gap:** there is no client authentication, and `Hello.protocol` and `capability` are ignored (LN-009). Any client can grow the signed directory, which is pushed to every peer (LN-009), against H-R3 (F-AUZ-022). Rust defect: a stale waiter after a hello is sent while disconnected (CL-002). A supplier's Hello failure is ignored (CN-002). grazel encodes the node's rules as an implicit contract: an empty name binds nothing, and 64 hex digits read as a node id (CN-003). Vouched-session policy is F-IDT-021; see CN-020 (DSC `bootstrap.json` principal). |
| F-IDT-010 | Self-asserted writer origin | The client or supplier picks its own origin string. It names `Hello.session`, every op's `origin` and its chains. | client, supplier (construction) | implemented | client-rs, client-ts, demo (`sessionStorage`), glade-gwz and glade-gyld (`glade-<gwz/gyld>:<share>:<glade_id>`) | CL-001, CN-001 | demo `sessionStorage` key `glade-origin`; node chains keyed by origin | sync, before `connect` | Nothing proves the origin on the client path, although `wire/swmr.rs:3` calls `Op.origin` "authenticated" (CL-001). Two tabs that share an origin fork the chain (GAP-9). A stable origin forces consumers to resume chains or mint keys unique across restarts (CN-001, CN-007, CN-011). Certified origins exist only in IC-3 (F-IDT-011). |
| F-IDT-011 | Certify writer origins | Accept root-signed per-origin writer certificates that bind a fresh canonical origin and epoch, the writer key, the original requester and the resource. Refuse reuse of an origin, an issuance or a (key, epoch). | owner or root via provisioner (startup) | implemented (code); partial (TP-008) | independent only | IN-002, TP-008 | certificates come from the provisioning file; the provider persists none | sync, at provision | Direct-root profile only; delegated ancestry is refused (TP-008). `register_certificate` is `pub`, but only the constructor calls it: there is no runtime enrollment (IN-002). Client and glial enrollment is deferred to IC-4 (CL-068, TP-146). |
| F-IDT-012 | Authenticate local writer possession | Check a writer-signed append request and issue a node-signed, single-use challenge bound to node, resource, requester, op and session. Then consume the signed response and authorize that op digest after re-checking grant, revocation and window. | client (local ingress) | implemented (independent, qualification dispatch only); designed-only for clients (CL-004) | independent only. The glade client wire has no frame for it. | IN-005, IN-006, IN-008, IN-018, CL-004, TP-009 | image `sessions` (challenge, then consumed with response); `authorized` held only in provider memory | sync under `std::Mutex` inside an async handler; inside the GRR-001 observation barrier | Session custody is never pruned; capacity is `guard_history` (IN-006; IN-077 lifetime budget). Reachable only through the qualification dispatch at `accept.rs:308-311` (IN-005). `authorized` is rebuilt at open (IN-086, REC). A crash inside the barrier makes the replica unopenable (TP-009; GladeEvidenceProviderClassification §Consequences 2; TP-181). Client key custody is F-KEY-011. |
| F-IDT-013 | Validate signed resource descriptor | Before an open, check that the root-signed descriptor binds the exact creation intent, the identity binding and every fixed v1 profile literal. | startup | implemented | independent only | IN-001 | reads the provisioned descriptor and identity | sync, pure | Only one profile set is accepted, and its literals are repeated in `crdt-admission-core` `supported` (IN-001, IN-058). Creation is TP-112 (RES); the broader namespace proof is TD-132 (DSC, future). |
| F-IDT-014 | Validate genesis and trust roots | Verify a signed genesis bundle (id and hash, trust anchors, signature schemes, policy version, mandatory features, initial issuers, allowed kinds), and check node, provider and capability chains against it. | startup, peer join, client | designed-only | none; clients accept any `ws://` endpoint | TD-003, DD-051, CL-005 | reads the genesis bundle | sync | Re-filed DD-051 from DD resource-model. The field lists differ: GladeDeclarationModel adds allowed claim kinds, default retention and key distribution to GladeBootstrapModel's list (TD-003). CL-005's source is a working draft (GlialTrustAndCapabilityModel). See also TD-128, TD-190, TP-127, TP-166. |
| F-IDT-015 | Genesis ceremony and authority | On the first device, create the user root key, genesis bundle, home share and first device certificate. Decide who may create, update, rotate or revoke genesis bundles. | operator, owner | designed-only (TD-004); future (TP-002; GDL-008 open) | none | TD-004, TP-002 | root key, genesis, home share | not specified | Root custody is open (WD-1; F-KEY-005). Overlaps the Raft genesis custody lane (F-KEY-013; TP-097, CON). |
| F-IDT-016 | Certify device keys | The account root certifies a device or browser key as its subordinate with a device-cert record; devices can be added and removed. | client (owner) | designed-only | none | TD-005 | device-cert records (home share) | not specified | E-users-1, B5. A prerequisite for authenticating sessions (F-IDT-009). Browsers use device keys because they cannot reach ssh-agent (F-KEY-010). |
| F-IDT-017 | First contact and adding a device | Admit a new device or account through an independently obtained trust anchor or an authenticated invitation. An existing device mints an out-of-band ticket; the new device dials and syncs the home share. | client (new device), owner | designed-only (TD-013); future (TP-001; GDL-013 open) | none | TP-001, TD-013 | genesis bundle, device-cert grant, home share replica | not specified | "Nothing exists for trust" (GladeBuyBuildMatrix R4). `GladeInviteTicket` on iroh-tickets is untrusted input and needs iroh ≥ 1.1.0 (TD-013). |
| F-IDT-018 | Invite and onboard principal | Mint an invite (record, exchange and URL). On accept, the users authority validates the token and device cert and appends `PrincipalRecord` and `IntroductionRecord`. | client → users authority | designed-only | none | TD-011 | `users.invite.records`, `dir.principals`, `users.introductions` | not specified | A supplier-level function (glade-users); E-users-2, H-R3. Today principals appear through an unauthenticated Hello (F-IDT-009). |
| F-IDT-019 | Principal directory fold | Fold principal records by root fingerprint so introductions dedupe in any order. | internal (fold) | partial | legacy `dir.principals` | TD-012 | `dir.principals` | n/a | `PrincipalRecord{principal: str}` is a string stub. Changing the fold key needs a v2 kind beside v1 (TD-012; TD-197). |
| F-IDT-020 | Node-to-principal binding | Chain every node key to an operator or plane principal, so node trust and claims follow the principal. | node (first boot), operator (config) | partial (code: legacy `NodeRecord{node_id, operator}` is written but not used for trust; discover has static per-plane bindings) | **Duplicated:** legacy `NodeRecord` on `dir.nodes` (LN-058); discover `KernelConfig` node-to-principal bindings per Workspace or Derived plane (DD-001) | TD-009, TP-007, DD-001 | `dir.nodes`; discover none (immutable config) | sync, pure (discover) | The discover bindings have no record kind and no update or rotation path (DD-001). GDL-031 makes placement a granted verb (TP-007; F-AUZ-014). Demonstrated only in ggg-viz scenarios (TP-007). See also TD-123 (DSC). |
| F-IDT-021 | Authn-method policy and vouched sessions | Keep the acceptable authentication methods as the user's replicated data, and attenuate operator-vouched sessions to match. | owner, client session | designed-only | none | TP-006, TD-032 | authn-method policy records (home share) | n/a | GDL-033 is ratified; the record shape is open (AZ-9). Borrowed-browser sessions need it before protected paths (TP-006). The two session strengths must be visible to policy (TD-006). |
| F-IDT-022 | External identity adapters | Bind an OIDC, Kerberos/LDAP or SPIFFE assertion to a principal at the edge, as authentication input or an attribute only. | client (edge) | future | none | TD-015, TP-011 | none | unknown | Ruled out of v1: `identity_adapters = none_in_v1` (SP-T2; DecisionIndex Q7). Blocked by key custody (TP-040). |
| F-IDT-023 | Identity split | Keep transport, node, principal, session, provider, workspace and share identity distinct, and never authorize by transport peer id. | internal | partial | none | TD-002 | none | n/a | Realized for node and endpoint keys (F-IDT-002, F-IDT-003). Principal and session identity are unauthenticated (F-IDT-009, F-IDT-010). |
| F-IDT-024 | Stable share identity | Keep a share's public identity unchanged across host move, primary transfer, reconnect, migration and takeover. | internal | designed-only | none | TD-001 | share id in records | n/a | Arguably resource-model; see TP-114 (RES canonical scope identity). An iroh EndpointId can never be a share's identity. |
| F-IDT-025 | Print node and endpoint identity | `glade-node node-id` or `endpoint-id` with `--name N` prints the id, minting the key under the instance lock if it is absent, and starts no node. | operator | implemented | legacy only | LN-010 | `<instance>/node.key` or `endpoint.key` | sync, one-shot | Tests: `glade/node/tests/endpoint_id.rs`. See also LN-079 (OPS CLI dispatch). |

## Authorization (AUZ)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-AUZ-001 | Grant fold and pure check | Fold grant and revocation records into a policy (union of verbs per holder and share; revocation wins). Answer `check(holder, verb, share)` locally, failing closed when there is no fold. | internal | implemented (code); partial (TD-023); designed-only (TP-020) | legacy `PolicyView` and `GrantPort` (`grants.rs`, `contracts/grant-api`). Parallel decision models: discover projection (F-AUZ-035) and IC-3 signed policy (F-AUZ-011). **Three models.** | LN-011, LN-012, IN-016, TD-023, TP-020 | reads registry records.json `dir.grants`, `dir.revocations` | sync, `RwLock`; must not block | Only this node's own registry grants count; peers' grants never enter (LN-011). A decision carries no evidence, expiry or reason (LN-012; LN interface inventory). Verbs are strings (`read.subscribe`, `write.append`, an exchange's glade id), and the verb taxonomies disagree (GladeMetadataExposureTable §9.4). TD-023 wants identical verdicts in Rust, TS and Python, but no `check()` corpus exists (TD-227). TP-020 cites "stage-1 allow-all" and "nothing in the node checks a grant" (DecisionIndex, 2026-09-21), which LN-013 to LN-016 contradict. A quarantined policy record makes grants unavailable (LN-095, REC). `grants_for` has no production caller (LN-057). |
| F-AUZ-002 | Replaceable authorization decision provider | Return Allowed, Denied or Unavailable (with basis, validity or proof) for an authenticated subject, a canonical resource and action, and the request context, failing closed. | internal (Glade adapter) | partial (discover `TrustPolicy` is a contract with no implementer); future (TP-024) | **Four seams:** discover `TrustPolicy::evaluate` (async); discover adapter `ConsumerPolicy`; legacy `GrantPort`; IC-3 `EvidencePort` | DD-011, TP-024 | provider state (custody placement open) | async, lazy (contract); proposed as a deterministic state machine that emits effects | GDL-060 and GDL-062 call for behaviour-preserving adapters before mainline work resumes; no signatures are selected (TP-024; AUTH-P-001 to AUTH-P-003). `ConsumerPolicy`'s `None` merges deny with cannot-decide (TD interface inventory). The management side is F-AUZ-003. |
| F-AUZ-003 | Authorization management API | Grant, revoke, renew and enroll through a surface separate from the operation-decision API. | owner, operator | future | none | TP-037 | policy state | unknown | GDL-038 makes management ordinary bindings (TP-190, TD-224, ADM); the two must be reconciled. Today grants change only by editing app files and restarting (F-AUZ-004). See also DD-091 (ADM runtime grant append). |
| F-AUZ-004 | Bootstrap grants from app files | Compile app-file `seed <principal> <share> <verbs>` lines to `CapabilityGrant` records and `revoke <principal> <share>` lines to `CapabilityRevocation` records under the registering node's chain, diffed. | operator (startup); consumers supply the files | implemented | legacy only. Inputs: grazel app files and the glade-gwz and glade-gyld fixtures. | LN-018, DD-012, DD-013, CN-004 | records.json `dir.grants`, `dir.revocations` | sync, at boot | The only grant-management path: a change needs edited files and a restart (LN-018; `claims.rs:559-563`). Odd spellings warn but still register, and a seed on an undeclared share only warns (DD-012). A revocation covers the whole (principal, share) pair permanently and cancels later seeds (DD-013). Seeds name `owner`, while suppliers Hello as `grazel`; the fixtures say "enforcement is stage-2" (CN-004). A node built before Step 4.3 refuses `revoke`. See also LN-052 (RES). |
| F-AUZ-005 | Issue a signed capability grant | An admin or owner principal signs and appends a scoped grant (issuer chain, subject, resource, verbs, caveats, parent) to the resource's policy binding as an ordinary op. | admin or owner principal (runtime) | partial (code has the record kinds only; no runtime issuance, LN-017) | legacy `CapabilityGrant{principal, share, verbs}` with no issuer or signature; discover v1 grant with id, issuer and scope (SP-R4). The two kinds **cannot represent each other**. | TD-016, TP-025 | grant records (policy binding) | not specified | The grant-write acknowledgement and failure domain are unspecified (TP-025). The grant schema is not pinned (SP-P1). Where grants live is contested (F-AUZ-038). |
| F-AUZ-006 | Revoke a grant | Append a revocation. The fold is a set union in which revocation wins whatever order the grant and revocation arrive in; revocation is forward-only. | admin principal; peer (discover) | implemented (discover projection; legacy fold through app-file revoke); partial (TD-018) | legacy (principal, share) revocation, which clears every grant including later ones; discover revokes one `GrantId` | TD-018, DD-008 | revocation records; discover retained set | sync, pure | The two semantics differ (TD-018). Discover re-checks revocation by rescanning all records for each claim: O(claims × records) per projection (DD-008; CQ-02). GDL-009. The live effect of a revocation is F-AUZ-020. |
| F-AUZ-007 | Authoritative issuer | Order grant, revocation and renewal at one logical decision point, so no replica renews after an acknowledged revocation. Choose single, independent-quorum or threshold issuance signatures. | owner, authority | future | none | TP-026, TP-036 | authority policy state; node keys or key shares | unknown | Raft is named as a candidate for the authoritative revocation issuer; the topology is unselected (TP-026; GRR-010). A quorum choice would change IC-3's single-signature, direct-root profile (TP-036). The threshold key ceremony is F-KEY-014. |
| F-AUZ-008 | Permission lease issue and renewal | Issue and renew expiring, sender-bound permissions (issuer, principal or key, scope, actions, policy version, not-before, absolute expiry) after a current policy check, never extending a revoked one. | authority (on request); client, timer | future | none | TP-027, CL-011 | issued leases, policy version | unknown; a restart must not renew a permission or restart its countdown | GRR-009. Durations and skew are unselected; OS time is the owner's starting point for coarse dev expiry (GladeAuthorizationProject). No client-side design exists (CL-011). IC-3 permit windows are only a primitive. |
| F-AUZ-009 | Missed-revocation freshness profile | Declare, per resource and action, a bounded offline window, a fresh-authority requirement or a delayed-revocation profile. | owner | future | none | TP-029 | n/a | n/a | GRR-008; GDL-059, GDL-009; RA-006 asks for an "honest freshness boundary". The fail direction for a stale fold is open (U6; TD-024). |
| F-AUZ-010 | Observe trusted policy and time | Read the injected policy and time source, check the policy chain (generation +1, previous digest) and the monotonic time floor, and advance the provider floors. Admit only when the whole clock-uncertainty interval fits the permit window. | internal (every authority decision) | partial | independent only (`PolicyClock`) | IN-007, TP-028 | provider floors, persisted with floor `issuance` (IN-033, STO) | sync, `&mut`; it consults authority, so it needs the observation barrier | In production the source is a fixed provisioned cut, so policy and time never advance in a running node; revocation or renewal needs reprovisioning (IN-007; GladeAuthorizationProject). `ClockPort` is not used (IN-079). Recovery from an interrupted observation is TP-181 (REC). |
| F-AUZ-011 | Authorize and seal a local operation | Verify a local candidate's certificate, permit, writer proof, current grant, windows and admitting node. Then sign a deterministic original admission record, and stage the acceptance through the pure admission core. | client via node (`submit_local`) | implemented (code, qualification path); partial (TP-022) | independent only | IN-009, IN-013, IN-019, TP-022 | kernel `State` and sealed bytes in the Records image; `sealable` custody in memory only | the pure core `step` runs and the host drains effects synchronously; provider calls are sync under the barrier | Records removes provider map entries directly (IN-009), and `GenuineEvidence` is coupled to Records (TP-022; GladeEvidenceProviderClassification). `step` clones the whole `State` for every event (IN-013). An interrupted marker refuses reopen (GRR-001). This entry owns kernel state that STO and SYN also touch; see also TP-075 (SYN independent local admission) and IN-034 (STO checkpoint). |
| F-AUZ-012 | Authorize the admitting node and re-check at durable start | Report whether this node is an unrevoked admitting node. At storage Begin, re-observe the trusted cut, start only if it equals the sealed precondition, and fence stale Reserved attempts. | internal (genesis, core Begin) | implemented | independent only | IN-012, IN-014, IN-015 | image `recovery.attempts`; kernel state plus floor `issuance` | sync; inside the barrier | The `Begin.current` a caller supplies is never trusted (IN-014). Durable-start ordering is a responsibility Glade keeps (GladeAuthorizationProject "Responsibility boundary"). See also IN-030 and IN-031 (STO), IN-073 (OPS genesis). |
| F-AUZ-013 | Verify historical evidence | Verify a peer-received candidate against its original cut: signatures, permit and policy binding, the signed admission record, the admitting node's authorization and the historical window. A revocation made today does not deny it retroactively. | internal (peer offer, recovery, binding checks) | implemented (code); partial (TP-023) | independent only | IN-010, TP-023 | none (pure) | sync, pure; no barrier needed | Repeated for every retained record on load, open and settle (IN Observation 4; IN-032, IN-083). Owner ruling D6: skip the barrier, guarded by a purity test. The first extraction candidate (GladeEvidenceProviderClassification §Consequences 1 and 3). See also IN-048 (SYN). |
| F-AUZ-014 | Authorize replica holders and placement | Allow a node to hold or host a share only if the signed policy, or a `replica.hold` or `session.host` grant to its operator, accepts it, unrevoked and within the policy window. | peer round, ingress; admin principal | implemented (independent `replica_holders`); designed-only (TD-031 grants) | independent signed-policy `replica_holders` (IN-011); designed operator grants (TD-031) | IN-011, TD-031 | signed policy (provisioning file); policy binding | sync | INV-5. The default owner-operator placement is open (AZ-8). IC-3 membership is the signed policy plus static routes (IN-060). The node-operator binding is F-IDT-020, and TP-031 separates host, voter and requester rights (F-AUZ-047). |
| F-AUZ-015 | Authorize reads at serving hops | Check read grants at SUBSCRIBE and at every fan-out, forward or cached delivery, and state the limit for revocations not yet seen. | peer, client subscribe | implemented (legacy peer read check; client read check is opt-in, F-AUZ-017); partial (TD-024); designed-only (TP-021) | legacy `mesh/serve.rs` for peers; IC-3 checks `replica.hold` before sending its inventory (IC3-SYNC-001) | LN-013, TD-024, TP-021 | none (reads the grant fold) | async, under the cut; per frame | `home` is always exempt (LN-013). No check is reported at local fan-out or cached delivery. TD-024 notes that GladeMetadataExposureTable (2026-09-21) records no check anywhere, which GladeCapabilitiesForApplicationResearch (2026-10-01) and the code contradict. TD-167 (SRV) also records no grant check on a forwarded subscribe; that is stale. The fail direction for a stale fold is open (U6). |
| F-AUZ-016 | Authorize writes before fold | Require `write.append` at the accepting hop (the forwarding node at the claim holder; the session principal for a client write), and re-check validity in every folder before the op joins the op-set. | client, peer | implemented (accepting hop); designed-only (re-check in every folder) | legacy only | LN-014, TD-025 | none (op-set via STO) | async | Client writes are checked only while client grants are enforced (LN-014; F-AUZ-017); otherwise they are unchecked (GladeCapabilitiesForApplicationResearch). No re-check by folders was found. |
| F-AUZ-017 | Client grant enforcement switch | `--enforce-client-grants` makes client subscribes and writes on non-`home` shares require a grant held by the bound principal. | operator (startup); client | partial | legacy only | LN-016 | none | sync flag (`AtomicBool`) | Off by default. The principal it checks is unauthenticated (F-IDT-009), and client exchanges are not checked (F-AUZ-018). |
| F-AUZ-018 | Authorize exchange effects at the authority | Authorize an EXCHANGE effect verb at execution time on the claim holder, optionally narrowed by a machine-local overlay. | peer (forwarded exchange), authority | partial (code checks forwarded peer exchanges only); designed-only (TD-026) | legacy peer check (`exchange.rs:412-444`) | LN-015, TD-026 | none | async; at dispatch | Client exchanges are never checked (LN-015; `server.rs:119-125`), so suppliers gate access themselves (F-AUZ-026). The verb is the exchange's glade id. TD-168 (SRV) records no grant check on forwarded exchanges, which LN-015 shows is stale. The overlay is F-AUZ-019. |
| F-AUZ-019 | Node-local signed overlay | Sign node-private assertions in `local.json` with the node key on write and check them at load. On a failure, discard each to its fail-closed default. | startup, node | partial (only the load-side check exists; nothing writes the file); designed-only (TD-044) | legacy only | LN-021, TD-044 | `<instance>/local.json` | sync, at boot | This build knows no assertion (LN-021). The design puts the authority overlay, suspect marks, trust-plug config and resume vectors here (TD-044). Signs under the purpose `local-overlay` (F-KEY-003). |
| F-AUZ-020 | Re-evaluate on fold change | When the grant fold changes, re-check every admitted subscription under the cut, and cut refused streams and cached deliveries. Revocation is forward-only. | internal (fold change) | partial (code re-checks only at adoption); designed-only (TD-027) | legacy only | LN-017, TD-027 | none | async, holds the cut; needs cancellable streams | Production replaces the fold only at adoption, and the runtime grant-change routes are "neither built" (LN-017). A refused zone gets a lone `Error` with no key, so a revocation acts per stream (CL-007; F-AUZ-021). |
| F-AUZ-021 | Client learns refusal and revocation | Treat an empty ack followed by a corr-less `Error` as a subscribe refusal (R6), and a later corr-less `Error` as revocation of every live zone of that share and stream (F13). | node frame | implemented | client-rs and client-ts (`answers`); the kits diverge | CL-006, CL-007 | none | async; settles the waiting subscribe and fans out to listeners | On a refusal, Rust `subscribe_surface` errors but the glial kit attaches anyway (CL-006; ClientWritesPlan §10). No glial or demo code listens, and TS falls back to `console.warn` (CL-007). The `Error` frame is overloaded for op status, refusal and revocation (CL interface inventory). |
| F-AUZ-022 | Authority-authored privileged records | Clients submit an intent; the authority validates it, performs the effect and appends the canonical record. Direct client appends of privileged kinds are refused. | client → authority | partial (code refuses every client op on `home` and every stream-shaped op); designed-only (intent ceremony) | legacy refusal (`accept.rs`) | TD-034, LN-019 | privileged record kinds | async ceremony | H-R3. **Contrast:** an unknown principal in `Hello` still auto-appends a `PrincipalRecord` (F-IDT-009). The stream refusal is a shape rule (see LN-056, RES). |
| F-AUZ-023 | Browser origin admission | Refuse a WebSocket upgrade whose `Origin` is not a loopback http(s) origin (403). No `Origin` means a non-browser client. | client | implemented | legacy only | LN-020 | none | async | Together with the 127.0.0.1-only bind, this is the only default client admission control (LN-020). The carrier is plaintext and unauthenticated (TD-135). |
| F-AUZ-024 | Caller context for provider calls | Build an authenticated `ProviderCallContext` (principal, device, grant evidence, assurance, corr, forwarding provenance) and deliver it beside every provider request. | node → supplier | partial (code: suppliers take a self-asserted `principal` from the payload); designed-only (B3) | glade-gwz and glade-gyld attribute runs from the payload; the demo gwz tab puts the principal in the payload | TD-035, CL-010, CN-005 | none (attribution is stamped into supplier log records) | per call; forwarders must preserve it | `ExchangeReq{share, glade_id, corr, payload}` has no context slot (CN-005; `wire/generated.rs:479-484`). The requester asserts the principal (CN-005; CL-075). See also TD-144 (TRN security slots). |
| F-AUZ-025 | Authorize provider attach | Require an exact `provider.attach(share, glade_id)` grant before a supplier becomes the provider. Takeover and handoff advance a monotonic epoch that every call carries. | supplier | designed-only | none. Today a Subscribe on a declared exchange is the whole attach, and the last writer wins. | CL-009 | none on clients | n/a | B1. The epoch-fenced attachment and its records belong to SRV (TD-164; deprecated last-writer-wins attach TD-163; LN-074). The kits expose no epoch and no authorized handoff (CL-009). |
| F-AUZ-026 | Supplier-side command gating | Suppliers allow-list verbs and guard arguments and paths; this is the only access check on their exchange surfaces. | glade-gwz, glade-gyld (client exchange) | implemented | glade-gwz stage-1 allow-list; glade-gyld guards | CN-006 | none | sync | No Glade authorization decision reaches the supplier. glade-gwz's README says stage 2 replaces the list with per-verb grants (CN-006). See also TD-187 (SRV, deprecated multiplexed gwz exchange) and F-AUZ-018. |
| F-AUZ-027 | Client-minted session grant (stub) | Build a `Grant` (identity, session params, allow list) from URL parameters to drive client scope resolution. | client startup | partial | demo and grip-share manifests | CL-008 | none | sync | Unenforced and never sent. `gs/manifest.ts:55-57` claims the grant is "never client-forgeable", but the stub is forged by the client (CL-008). It feeds zone resolution (CL-032, RES). |
| F-AUZ-028 | Present capability evidence on the wire | Carry a capability proof (lean: a chain of signed taut grants that only narrow) in `Hello.capability` and at Subscribe, so the node can enforce it. | client, peer | designed-only (the wire field exists and is always null); future (TP-030, proof family Q6) | none | CL-003, TP-030 | none | n/a | The node ignores `Hello.capability` (LN-009). The proof family waits on key custody, Q11 (TP-030; TP-040). Frame slots for principal, capability and policy refs are TD-144 (TRN). |
| F-AUZ-029 | Attenuate and delegate | Derive narrower rights through grant-chain links that may only narrow resource, verbs and caveats. | sponsor principal | designed-only | none | TD-017 | grant chain | n/a | Neither record family has a parent link (SP-P1). Agent sponsorship is open (AZ-5, AZ-15, WD-2). See F-AUZ-030 and F-KEY-012. |
| F-AUZ-030 | Delegated references | Represent, narrow and revoke agent-visible references without exposing private session state. | client (agent) | future | none | TP-034 | unknown | unknown | GDL-004 is open. Related to F-AUZ-029; see also TP-147 and TD-158 (CLI agent participation). |
| F-AUZ-031 | Share ownership root and ancestry administration | The share's creator or configured owner is the root of serve, takeover, grant and revocation authority. Admin verbs follow ancestry, and an admin revocation is valid only from an ancestor. | admin principal; startup (config) | partial (discover: static owner-root config); designed-only (ancestry, TD-019; GDL-034 ratified) | discover `KernelConfig` owner roots; the node has no equivalent | DD-002, TD-019, TP-033 | discover none (immutable config); designed: grant chain, evidence records | sync, pure | Ownership is a config lookup, not the E-users-1 ownership chain (DD-002). Invalid admin revocations are kept as evidence, and revoking an admin severs the subtree (TD-019). When governance is lost, the escape is a share fork (TD-213, REC). |
| F-AUZ-032 | Quorum governance | Opt-in M-of-N owner-admin revocation of non-root chains, declared at resource creation. | admin principals | designed-only | none | TD-020 | governance policy record | n/a | The record shape is open (AZ-13). Found only in GladeAuthzModel §3a. |
| F-AUZ-033 | Co-signed verbs | Hold an op that needs a co-signature, publish a pending-approval record, and execute only when the approval op lands. | authority, co-signer | designed-only | none | TD-021 | pending-approval record | waits for approval; lifetime open | The motivating case is agent `term.write` (AZ-14). |
| F-AUZ-034 | Authorize record publication before fold | Before a signed governance, directory or declaration record is persisted or folded, check it against its kind's publish authority: owner root, bound signer, certified device, policy version, capability proof, expiry and revocation. | peer, internal | implemented (discover kernel); partial (TD-022); designed-only (declarations) | discover `authority.rs`, per kind; the legacy node checks signatures only (F-IDT-008); declaration space designed | DD-005, TD-022, DD-053, TD-098 | discover retained set; governance logs, quarantine | sync, pure | Re-filed DD-053 and TD-098 from resource-model. `PublishUnauthorized` is permanent (DD-005). The `"svc"` literal is repeated across crates (CQ-05). The node side is not built: any client can append a `PrincipalRecord` (LN-009). Legacy unsigned records are history only (TD-022). See also DD-084 (OBS verdicts) and TD-099 (RES). |
| F-AUZ-035 | Authorize discovery claims by grant | Route a workspace serve claim only with a live owner-issued `serve` grant (signer = origin = grant principal, bound to the node). Route a service-instance claim only with an execution grant scoped to `(def_ref, compute_key)`. Hold a claim pending proof until its grant folds. | internal (projection), peer | implemented (discover kernel; not wired into the node) | discover only. The node's `ServeClaim` has no `grant_ref`, and its holder fold consults no grant (LN-048; TD-115). | DD-006, DD-007, DD-009 | discover retained set; `unresolved` pending-proof map (persisted) | sync, pure | The node's home-share kinds are not discovery records (SP-R4; DD-097). See also TD-116 (DSC authorized routing), TD-067 (SYN three-verdict ingest), DD-030 and TD-080 (CON takeover grant), and DD-055 (DSC projection). |
| F-AUZ-036 | Authorize a consumer over the source closure | Before revealing a node id, definition or instantiation, or delivering a derived surface, check that the consumer can read the whole source closure (INV-7, INV-D4). A replay re-evaluates. | client (route request, subscribe) | partial (discover ingress, with fixture policy only); designed-only (per-hop delivery of derived surfaces) | discover `TrustedIngress` | DD-010, TD-119, TD-033 | none | sync, `&mut self` | Re-filed TD-119 from discovery-membership. `ConsumerPolicy` has only test fixtures (DD-010). GladeDiscoveryModel §6 puts the check inside discovery, while the frozen design makes discovery authorization-blind (TD Observation 8). The earlier ⊇ relation was retracted (TD-033). |
| F-AUZ-037 | Declared-only runtime behaviour | Providers and clients may use only declared, hash-referenced definitions; undeclared claims are rejected. | peer, client | designed-only | none | DD-014 | none | not specified | The closest code routes directed exchanges only for declared glade ids and echoes the rest (`exchange.rs`); there is no definition-hash check (DD-014). |
| F-AUZ-038 | Policy rides the share | Keep a workspace's grants and revocations in its own policy binding, so any holder of its ops also holds its grant fold. | internal | designed-only | none; the code keeps all grants in home `dir.grants` | TD-028 | per-share policy binding | n/a | **Contradiction:** the code puts every grant in home `dir.grants` (GladeMetadataExposureTable C8; LN-011), and GladeDiscoveryDesign §4 puts serve-grants on the home share. TP-025 agrees with TD-028. |
| F-AUZ-039 | Identity-bound private zones and commons membership | Gate commons-zone joins by membership grant. Derive `self:` private-zone keys from the authenticated requester at every serving or forwarding hop, and reject caller-supplied literals. | client subscribe and append; each hop | partial (zones built 2026-06-14); designed-only (B4 derivation) | IC-3 applies the derivation on its own route only (TP-012) | TD-029, TP-012 | none | per frame | Mounting through glial puts a private zone in commons (GladeDeclSurface). Clients build `self:<principal>` keys themselves (CN-017), and an unknown placeholder collapses to a shared key (CL-032). AZ-16. |
| F-AUZ-040 | Owner access to account domain | The owning principal reads and writes its own account domain by identity, with no grant record. | client | designed-only | none | TD-030 | none | n/a | AZ-17. Access by anyone else stays grant-gated. |
| F-AUZ-041 | Membership ceremony | Invite, grant, revoke and report a share's members, each as an authority-appended grant record. | client → share authority | designed-only | none | TD-036 | policy binding | exchanges | E-share-1. A revoke cuts commons and private zone together (AZ-16). Share creation is TD-113 (RES). |
| F-AUZ-042 | Grant-request lifecycle | Record access requests as grant-shaped records whose disposition goes requested → granted → revoked, or denied. Re-approval mints a new instance. | grantor, requester | designed-only | none | TD-037 | target share's policy binding | n/a | Expiry and withdrawal are open. |
| F-AUZ-043 | Directed access request | Deliver an authenticated access request to the target authority through a durable offline queue. Read access never implies append. | client | designed-only | none | TD-038 | durable request queue | async; survives an offline authority | D11. The queue's location is not specified. |
| F-AUZ-044 | Limit metadata exposure | Offer a peer only the shares its operator is granted (`granted_shares_only`; the directory is exempt), so ungranted nodes and relays learn as little as possible. | peer sync | partial (TD: ruled, with peer grant enforcement recorded); future (TP-073 alternatives) | none | TD-039, TP-073 | none | per sync round | Re-filed TP-073 from replication-sync. Ruled 2026-09-22 (SP-T3). The grant table itself still replicates whole (GladeMetadataExposureTable §6.2). TP-073's alternatives are live only under node_trust or gossip. The dissemination-scope decision is TP-072 (SYN). |
| F-AUZ-045 | Fail-closed policy versioning | Treat unparseable policy or enforcement records as fail-closed; roll out readers before writers. | startup, ingest | partial | legacy policy streams fail closed; other kinds use the fail-open legacy codec | TD-040 | policy streams | n/a | AZ-11; SP-R1. A quarantined policy record makes grants unavailable (LN-095, REC). See also TD-099 (RES self-provisioning transitions). |
| F-AUZ-046 | Path-scoped grants | Scope read and write grants to workspace-relative paths through per-directory keys. | client | designed-only | none | TD-041 | none | n/a | AZ-1. The structure (D7, D14) lands now; enforcement is stage 2. |
| F-AUZ-047 | Distinct host, voter and requester rights | Authorize hosting, voting and requester verbs separately; a majority cannot mint root, admin or requester rights. | owner, operator | designed-only | none | TP-031 | grants | n/a | RA-006, BG-005. See F-AUZ-014. |
| F-AUZ-048 | Ordered governance frontier | Validate signed governance and order it with protected commands through one identified evidence frontier. | internal | designed-only | none (proof only) | TP-032 | ordered log | sync, inside apply | Proof only, with fixture policy values (GladeRaftQualificationPlan §2). See F-AUZ-007. |
| F-AUZ-049 | Provisioning authority | Decide which principals may define or deploy services, publish routes, assign sessions and grant provider capabilities. | owner, operator | future | none | TP-035 | grants | unknown | GDL-016 is open. See also TD-215 and TD-223 (ADM). |

## Key-custody (KEY)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-KEY-001 | Node key file custody | Create key files 0600, and refuse files that are group- or world-accessible or not 32 bytes. Never ship or snapshot them. | startup | implemented (code); partial (TD-042) | legacy `node.key` and `endpoint.key` | LN-025, TD-042 | `node.key`, `endpoint.key` | sync | **Defects:** no fsync on create, and no mode check off Unix (LN-025). Layout ruled 2026-07-06 (class-1 secret). The independent seeds bypass this (F-KEY-002). |
| F-KEY-002 | Provisioned seed custody | Hold the node signing seed and the iroh endpoint seed as raw bytes read from the qualification provisioning file. | startup | partial | independent only | IN-017, IN-021 | provisioning file (plaintext seeds) | process lifetime | No key provider, rotation or zeroization (IN-017). It duplicates F-IDT-001, F-IDT-002 and F-KEY-001 with weaker custody. Only tests write the file (IN-071). In the KeyManagement brief's scope (GDL-062). |
| F-KEY-003 | Purpose-tagged signing and strict verification | Sign and strictly verify Ed25519 over a purpose or domain tag followed by canonical bytes. Used for HELLO, origin ops, overlays, transport bindings, challenges, admission seals and exchange headers. | internal | implemented | legacy free functions `signing::{sign_in, verify_in}` (5 purposes); the independent stack calls them under 8 IC-3 domains and signs HELLO, ready and inventory headers with fresh nonces | LN-022, TD-043, TP-010, IN-003, IN-020 | none | sync | Uses `verify_strict` (LN-022). **The ports are bypassed:** peer, envelope, transport and IC-3 code call the free functions directly (LN-022; IN Observation 7). Two domain pairs are shared (challenge and response under `local-session`; HELLO and inventory header under `inventory`) and kept apart only by an in-body CONTEXT tag (IN-003). Records calls the ambient `random_seed` (IN-020). Browser Web Crypto is async-only (TP-010; GladeBuyBuildMatrix R11). |
| F-KEY-004 | Signer and verifier port | Sign exact bound bytes for a designated purpose through a restricted, replaceable interface that reports locked, unavailable or denied explicitly, and verify for known signers. | internal | partial (the legacy port is bound with no production consumer; the discover contracts have no implementer); future (KM-003 key provider) | **Four seams:** `contracts/signer-api` `SignerPort` with `NodeSigner` (3 legacy purposes); discover `Signer` and `Verifier` async contracts; discover `AppendHost::sign`; the proposed key-provider sign (KM-003) | LN-023, IN-022, DD-004, DD-016, TP-042 | none | sync (`SignerPort`); async, lazy (discover) | `NodeSigner` is bound in the Shaku module, but nothing resolves it, and the mesh builds its own instance (LN-023). The discover `signature-api` mirrors SG-001 to SG-003 without depending on signer-api (DD-016). The drafts are not dyn-safe, so `SignerPort` went local (TD interface inventory). GDL-062: extract behind a key-provider interface that keeps dev behaviour (TP-042). |
| F-KEY-005 | Key custody posture | Decide who holds root, device, node and operator keys, and what happens when every device is lost. | owner | future | none | TP-040 | keys | n/a | DecisionIndex key_custody (Q11) is an open root question that blocks Q3 transport binding, Q6 proof family and identity adapters (GladeDecisionGraph §2). **Yet** the Q3 binding is built (F-IDT-003). OS keychain and hardware are "not evaluated" (R15). An owner ruling names recovery keys (F-KEY-009). |
| F-KEY-006 | Generate, open and hold owned keys | Create or open a key and return a stable handle and authenticated public metadata. Keep private bytes out of decisions, receipts and logs, and restore the same key after restart. An uncertain retry never mints a second identity. | internal, operator; startup | future | none (candidates: dev, OS keystore, hardware; none selected) | TP-041, TP-043 | keystore | explicit lost-reply semantics required (KM-007) | KM-001, KM-002, KM-007. Today's mechanisms are F-KEY-001 (legacy files) and F-KEY-002 (raw provisioned seeds). KM-008 (provider substitution conformance) has no survey row. |
| F-KEY-007 | Key replacement and rotation | Rotate key material by certifying the new key with the old one and appending an alias record. The new key becomes a principal only after authorization approves the binding transition. | principal, owner | designed-only (TD-047); future (TP-044) | none. The legacy node rotates only the endpoint key, through transport bindings (F-IDT-003). | TD-047, TP-044 | identity records, key bindings | n/a | KM-004. Distinct from permission renewal (F-AUZ-008). Account merge and root transition must land before governance depends on them (TD-047). |
| F-KEY-008 | Key compromise and retirement | Stop new use of a retired or compromised key while keeping its public evidence for historical verification. | owner | future | none | TP-045 | public key history | unknown | KM-005. Interacts with F-AUZ-013 (historical verification). See also TD-212 (REC system-level revocation recovery). |
| F-KEY-009 | Recovery keys and key-loss recovery | Mint a recovery key whose secret goes only to an operator path outside GLADE_HOME and whose public half is committed on `dir.recovery-keys`. Later, use it to recover from a lost root or node key, so that no fresh key masquerades as the lost identity. | operator, owner | partial (code: commitment only); future (recovery mechanism) | legacy only | LN-026, TD-048, TP-046 | operator out file (0600, synced); records.json `dir.recovery-keys`; backups | sync, one-shot (`recovery` on a stopped instance, or `--recovery-out` at first boot) | **Write-only:** nothing reads the key, and rotation is "Plan Step 5.1's gap" (LN-026). Each start warns while no key is committed (LN-092). An owner ruling sets `key_custody = recovery_keys` (GladeMetadataExposureTable preamble), but no document designs the mechanism (TD-048; WD-1, AZ-7). KM-006. |
| F-KEY-010 | Account root key via ssh-agent | Use an SSH Ed25519 key as the account root, signing through ssh-agent without extracting the key. | client (CLI) | designed-only | none | TD-045 | none | n/a | Browsers cannot reach ssh-agent, so they use device keys (F-IDT-016). |
| F-KEY-011 | Client device and requester keys | Keep a client-side device or requester key, separate from owner-authority keys, and sign possession responses with it. | client | future | none | CL-012 | n/a | n/a | No client holds key material today, and browser key storage is unknown (CL-012). KeyManagementProject keeps device and requester keys separate. The client path of F-IDT-012 needs it. |
| F-KEY-012 | Agent key enrollment | Mint an agent keypair at install and have the sponsor approve its public key. | operator, sponsor | designed-only | none | TD-046 | agent key storage | n/a | AZ-15. UX and storage are open. See F-AUZ-029. |
| F-KEY-013 | Genesis custody lane | Serialize unique genesis issuance per namespace: durably retain one exact signed intent, plus an external anti-rollback floor. | owner (creator device) | designed-only | none | TP-047 | retained genesis intent, trusted floor | unknown | BG-001, BG-013. Losing custody blocks issuance or recovery under the same identity. See TP-097 (CON Raft bootstrap), F-IDT-015 and TP-057 (STO anti-rollback floor). |
| F-KEY-014 | Threshold or quorum signing | Multi-party signing (independent signatures or FROST shares), with its own key ceremony. | authority | future | none | TP-048 | key shares | unknown | A Raft majority does not create cryptographic quorum evidence (KeyManagementProject). The decision is F-AUZ-007. |
| F-KEY-015 | Secret references | Environment overlays reference TLS keys and secrets by id, and node agents hand those references to authorized processes. Keys are never inline. | operator, node agent | designed-only | none | TD-049 | external secret store | n/a | Secret distribution is open (GladeProvisioningModel §Open Issues). See also TD-195 and DD-079 (OPS overlays). |
| F-KEY-016 | Per-share payload encryption | Encrypt share payloads with owner keys, so relays and untrusted nodes only route and store ciphertext. | owner | future | none | TD-050 | share keys | n/a | "Named, not built" (AZ-10; IrohGladeMapping model C). Node-side folds are lost on this tier. TP-072 (SYN) lists encryption as one dissemination-scope alternative. |

## Pointers to other groups

These rows sit on a boundary. The **kept** ones are merged here, and their owning
group should add a "see also". The **left** ones belong to another group, which owns
their durable state or main behaviour, and an entry here points to them.

| Row | Disposition | Other group | Reason |
| --- | --- | --- | --- |
| IN-013 | kept in F-AUZ-011 | SYN (TP-075), STO | Filed AUZ by IN; owns kernel `State` in the Records image. The lane owner may re-file it with TP-075. |
| IN-014, IN-015 | kept in F-AUZ-012 | STO (IN-030, IN-031) | Write `recovery.attempts` and floor `issuance`. |
| LN-024, DD-015 | kept in F-IDT-008 | STO | Signing envelope on records the registry stores. |
| CL-009 | kept in F-AUZ-025 | SRV (TD-164) | Here only the grant decision; SRV owns epoch-fenced attachment records. |
| DD-051, DD-053, TD-098, TD-119, TD-129, TP-073 | re-filed here | RES, DSC, SYN | Plainly authorization or trust; noted in each entry. |
| IN-033, IN-028, IN-084, IN-086, TP-181 | left | STO, REC | Persist or recover provider custody and floors. |
| IN-063, TD-144, TD-142 | left | TRN | HELLO channel binding, wire security slots, version negotiation. |
| TD-116, TD-123, TD-132, DD-055, LN-058, LN-060, CN-020, CN-021, IN-060 | left | DSC | Routing, membership, node presence and configured peers. |
| TD-163, TD-164, TD-167, TD-168, TD-187 | left | SRV | Attach, forwarding and supplier surfaces. |
| DD-030, TD-080, TP-097, TP-100 | left | CON | Takeover grants, Raft genesis, fencing. |
| TD-067, TP-072, TP-075, IN-048 | left | SYN | Ingest verdicts, dissemination scope, CRDT admission. |
| TD-102, TD-099, TP-112, TP-114, CL-032, CN-017, LN-052, LN-056 | left | RES | Envelope, versioning, creation root, scope identity, zone keys. |
| TD-212, TD-213, LN-095 | left | REC | System revocation recovery, share fork, quarantined policy. |
| TD-190, TD-195, DD-079, LN-079, LN-086, IN-071, IN-073, IN-077, IN-079 | left | OPS | Bootstrap, overlays, CLI, migration, provisioning, budgets, clock port. |
| TP-190, TD-215, TD-223, TD-224, DD-091 | left | ADM | Management bindings, admission, operator intents. |
| TD-158, TD-160, TP-146, TP-147, CL-068 | left | CLI | Agent participation, principal rendering, client enrollment. |
| DD-084, LN-092 | left | OBS | Ingest verdicts, refusal and recovery-key reports. |

## Coverage

Every source row consumed, in survey order. 177 rows: 171 filed under IDT, AUZ or
KEY, plus 6 re-filed (marked *).

| Survey ID | Merged ID |
| --- | --- |
| LN-001 | F-IDT-001 |
| LN-002 | F-IDT-002 |
| LN-003 | F-IDT-003 |
| LN-004 | F-IDT-003 |
| LN-005 | F-IDT-004 |
| LN-006 | F-IDT-005 |
| LN-007 | F-IDT-006 |
| LN-008 | F-IDT-007 |
| LN-009 | F-IDT-009 |
| LN-010 | F-IDT-025 |
| LN-011 | F-AUZ-001 |
| LN-012 | F-AUZ-001 |
| LN-013 | F-AUZ-015 |
| LN-014 | F-AUZ-016 |
| LN-015 | F-AUZ-018 |
| LN-016 | F-AUZ-017 |
| LN-017 | F-AUZ-020 |
| LN-018 | F-AUZ-004 |
| LN-019 | F-AUZ-022 |
| LN-020 | F-AUZ-023 |
| LN-021 | F-AUZ-019 |
| LN-022 | F-KEY-003 |
| LN-023 | F-KEY-004 |
| LN-024 | F-IDT-008 |
| LN-025 | F-KEY-001 |
| LN-026 | F-KEY-009 |
| IN-001 | F-IDT-013 |
| IN-002 | F-IDT-011 |
| IN-003 | F-KEY-003 |
| IN-004 | F-IDT-006 |
| IN-005 | F-IDT-012 |
| IN-006 | F-IDT-012 |
| IN-007 | F-AUZ-010 |
| IN-008 | F-IDT-012 |
| IN-009 | F-AUZ-011 |
| IN-010 | F-AUZ-013 |
| IN-011 | F-AUZ-014 |
| IN-012 | F-AUZ-012 |
| IN-013 | F-AUZ-011 |
| IN-014 | F-AUZ-012 |
| IN-015 | F-AUZ-012 |
| IN-016 | F-AUZ-001 |
| IN-017 | F-KEY-002 |
| IN-018 | F-IDT-012 |
| IN-019 | F-AUZ-011 |
| IN-020 | F-KEY-003 |
| IN-021 | F-KEY-002 |
| IN-022 | F-KEY-004 |
| CL-001 | F-IDT-010 |
| CL-002 | F-IDT-009 |
| CL-003 | F-AUZ-028 |
| CL-004 | F-IDT-012 |
| CL-005 | F-IDT-014 |
| CL-006 | F-AUZ-021 |
| CL-007 | F-AUZ-021 |
| CL-008 | F-AUZ-027 |
| CL-009 | F-AUZ-025 |
| CL-010 | F-AUZ-024 |
| CL-011 | F-AUZ-008 |
| CL-012 | F-KEY-011 |
| CN-001 | F-IDT-010 |
| CN-002 | F-IDT-009 |
| CN-003 | F-IDT-009 |
| CN-004 | F-AUZ-004 |
| CN-005 | F-AUZ-024 |
| CN-006 | F-AUZ-026 |
| DD-001 | F-IDT-020 |
| DD-002 | F-AUZ-031 |
| DD-003 | F-IDT-008 |
| DD-004 | F-KEY-004 |
| DD-005 | F-AUZ-034 |
| DD-006 | F-AUZ-035 |
| DD-007 | F-AUZ-035 |
| DD-008 | F-AUZ-006 |
| DD-009 | F-AUZ-035 |
| DD-010 | F-AUZ-036 |
| DD-011 | F-AUZ-002 |
| DD-012 | F-AUZ-004 |
| DD-013 | F-AUZ-004 |
| DD-014 | F-AUZ-037 |
| DD-015 | F-IDT-008 |
| DD-016 | F-KEY-004 |
| DD-051* | F-IDT-014 |
| DD-053* | F-AUZ-034 |
| TD-001 | F-IDT-024 |
| TD-002 | F-IDT-023 |
| TD-003 | F-IDT-014 |
| TD-004 | F-IDT-015 |
| TD-005 | F-IDT-016 |
| TD-006 | F-IDT-009 |
| TD-007 | F-IDT-006 |
| TD-008 | F-IDT-003 |
| TD-009 | F-IDT-020 |
| TD-010 | F-IDT-001 |
| TD-011 | F-IDT-018 |
| TD-012 | F-IDT-019 |
| TD-013 | F-IDT-017 |
| TD-014 | F-IDT-008 |
| TD-015 | F-IDT-022 |
| TD-016 | F-AUZ-005 |
| TD-017 | F-AUZ-029 |
| TD-018 | F-AUZ-006 |
| TD-019 | F-AUZ-031 |
| TD-020 | F-AUZ-032 |
| TD-021 | F-AUZ-033 |
| TD-022 | F-AUZ-034 |
| TD-023 | F-AUZ-001 |
| TD-024 | F-AUZ-015 |
| TD-025 | F-AUZ-016 |
| TD-026 | F-AUZ-018 |
| TD-027 | F-AUZ-020 |
| TD-028 | F-AUZ-038 |
| TD-029 | F-AUZ-039 |
| TD-030 | F-AUZ-040 |
| TD-031 | F-AUZ-014 |
| TD-032 | F-IDT-021 |
| TD-033 | F-AUZ-036 |
| TD-034 | F-AUZ-022 |
| TD-035 | F-AUZ-024 |
| TD-036 | F-AUZ-041 |
| TD-037 | F-AUZ-042 |
| TD-038 | F-AUZ-043 |
| TD-039 | F-AUZ-044 |
| TD-040 | F-AUZ-045 |
| TD-041 | F-AUZ-046 |
| TD-042 | F-KEY-001 |
| TD-043 | F-KEY-003 |
| TD-044 | F-AUZ-019 |
| TD-045 | F-KEY-010 |
| TD-046 | F-KEY-012 |
| TD-047 | F-KEY-007 |
| TD-048 | F-KEY-009 |
| TD-049 | F-KEY-015 |
| TD-050 | F-KEY-016 |
| TD-098* | F-AUZ-034 |
| TD-119* | F-AUZ-036 |
| TD-129* | F-IDT-004 |
| TP-001 | F-IDT-017 |
| TP-002 | F-IDT-015 |
| TP-003 | F-IDT-006 |
| TP-004 | F-IDT-003 |
| TP-005 | F-IDT-009 |
| TP-006 | F-IDT-021 |
| TP-007 | F-IDT-020 |
| TP-008 | F-IDT-011 |
| TP-009 | F-IDT-012 |
| TP-010 | F-KEY-003 |
| TP-011 | F-IDT-022 |
| TP-012 | F-AUZ-039 |
| TP-020 | F-AUZ-001 |
| TP-021 | F-AUZ-015 |
| TP-022 | F-AUZ-011 |
| TP-023 | F-AUZ-013 |
| TP-024 | F-AUZ-002 |
| TP-025 | F-AUZ-005 |
| TP-026 | F-AUZ-007 |
| TP-027 | F-AUZ-008 |
| TP-028 | F-AUZ-010 |
| TP-029 | F-AUZ-009 |
| TP-030 | F-AUZ-028 |
| TP-031 | F-AUZ-047 |
| TP-032 | F-AUZ-048 |
| TP-033 | F-AUZ-031 |
| TP-034 | F-AUZ-030 |
| TP-035 | F-AUZ-049 |
| TP-036 | F-AUZ-007 |
| TP-037 | F-AUZ-003 |
| TP-040 | F-KEY-005 |
| TP-041 | F-KEY-006 |
| TP-042 | F-KEY-004 |
| TP-043 | F-KEY-006 |
| TP-044 | F-KEY-007 |
| TP-045 | F-KEY-008 |
| TP-046 | F-KEY-009 |
| TP-047 | F-KEY-013 |
| TP-048 | F-KEY-014 |
| TP-073* | F-AUZ-044 |

## Cross-survey findings

1. **Three authorization models, no shared decision seam.**
   - The three models:
     - legacy string-verb `GrantPort` over this node's unsigned `dir.grants` (LN-011, LN-012, IN-016);
     - IC-3 signed policy, permits and certificates behind `EvidencePort` (IN-007 to IN-015);
     - discover owner-rooted signed `CapabilityGrant` with `TrustPolicy` and `ConsumerPolicy` (DD-005 to DD-011).
   - The node and discover grant kinds cannot represent each other (DD-097; TD interface inventory "Node sysdata records").
   - Revocation semantics differ: a (principal, share) revocation clears even later grants, while discover revokes one GrantId (TD-018).
   - The target is one replaceable provider (TP-024; GDL-060, GDL-062).
   - Entries: F-AUZ-001, -002, -006, -011, -034, -035.
2. **Client identity is entirely self-asserted; authentication exists only on the IC-3 qualification path.**
   - The node takes origin and principal on the client's word (LN-009, CL-001, CL-002, CN-001, CN-002).
   - `Hello.capability` is always null and is ignored (CL-003, LN-009).
   - Grants are minted in the browser (CL-008), and providers learn no requester (CN-005, CL-010).
   - An unauthenticated `Hello` appends signed `PrincipalRecord`s that are pushed to every peer (LN-009), contrary to H-R3 (TD-034).
   - The possession challenge built in IN-005 to IN-008 has no client frame (CL-004) and no client key (CL-012). Device-cert authentication is designed only (TD-005, TD-006, TP-005).
   - So the client grant switch checks an unauthenticated name (LN-016).
   - Entries: F-IDT-009, -010, -012, F-AUZ-017, -027, -028.
3. **Documents lag the code on trust functions.**
   - Transport-key binding is built and enforced (LN-003 to LN-006), but TD-008 says designed-only (C18), and TP-004 says future, "waits on key_custody" (TP-040).
   - Grant enforcement:
     - TP-020 says "stage-1 allow-all", and TD-024's 2026-09-21 table says no check exists;
     - TD-167 and TD-168 record no check on forwards;
     - all of these are contradicted by LN-013 to LN-016.
   - Peer HELLO: TD-007 cites `verify_peer` accepting any id (C4), against LN-007.
   - Node id derivation: `hex(sha256(node.key))` (SP-P4) against the public key (LN-001, TD-010).
   - The requirements baseline must re-derive these from code.
   - Entries: F-IDT-001, -003, -006, F-AUZ-001, -015, -018.
4. **Signing is fragmented, and the ports are bypassed.**
   - There are four signer seams:
     - `SignerPort` and `NodeSigner`, bound but unused (LN-023, IN-022);
     - free `sign_in` and `verify_in`, called directly by peer, envelope, transport and IC-3 code (LN-022, IN-003, IN-020);
     - discover `Signer`, `Verifier` and `AppendHost::sign`, with no implementer (DD-004, DD-015, DD-016);
     - the proposed key-provider sign (TP-042, KM-003).
   - `SignerPort` knows 3 purposes, while the code uses 5 legacy and 8 IC-3 domains, and two IC-3 domain pairs rely on an in-body tag (IN-003).
   - Entries: F-KEY-003, F-KEY-004.
5. **Key custody is weak and duplicated, and the recovery key is write-only.**
   - Legacy key files are 0600 but not fsynced (LN-001, LN-025).
   - IC-3 keeps plaintext seeds in a provisioning file that only tests write, with no zeroization (IN-017, IN-021, IN-071).
   - The recovery key is committed but never read (LN-026), and recovery is undesigned (TD-048, TP-046).
   - The custody posture (Q11) is open (TP-040), and every key-provider workflow from KM-001 to KM-008 is future (TP-041 to TP-046).
   - Entries: F-KEY-001, -002, -005, -006, -009.
6. **Authority never changes in a running node.**
   - Legacy grants change only at adoption, through app files and a restart (LN-017, LN-018, DD-013).
   - IC-3 policy and time are a fixed provisioned cut (IN-007, TP-028), and its certificates register only at construction (IN-002).
   - Discover owner roots and node bindings are immutable config (DD-001, DD-002).
   - Leases, renewal and authoritative revocation are future (TP-026, TP-027, TP-029, CL-011).
   - A revocation reaches the client as a keyless `Error` that refuses the whole stream (CL-007).
   - Entries: F-AUZ-004, -007, -008, -010, -020.
7. **Where grants live is contradictory.**
   - GladeAuthzModel §4 and the authorization brief put grants in each share's policy binding (TD-028, TP-025).
   - GladeDiscoveryDesign §4 puts serve-grants on the home share.
   - The code keeps every grant in home `dir.grants`, counts only the local registry's grants, and replicates the whole table to peers (LN-011; TD-039; GladeMetadataExposureTable C8 and §6.2).
   - Placing authorization state precedes the v2 authorization and storage module cut.
   - Entries: F-AUZ-005, -038, -044.
8. **The evidence provider is tangled with Records.** This blocks the authorization cut and causes GRR-001.
   - `EvidencePort` joins a pure historical verifier (IN-010) with stateful session custody (`authorized`, `sealable`). Records mutates that custody through fields (IN-008, IN-009, IN-086; TP-022; GladeEvidenceProviderClassification "Custody map").
   - Challenge, authenticate, Local verify, Seal and the storage-start observation all run under the observation barrier, so a crash leaves the replica unopenable (IN-028, TP-009, TP-181).
   - Historical verification is pure and is the first extraction candidate (TP-023; D6).
   - Entries: F-IDT-012, F-AUZ-011, -012, -013.
9. **Two peer HELLOs and three record-signing schemes, with no negotiation.**
   - The legacy protocol-4 HELLO and the IC-3 four-message HELLO each bind the TLS exporter and node keys in their own way (LN-007, IN-004, IN-063). Neither negotiates version or capability (TP-003; TD-142).
   - Record authorship:
     - legacy `SignedRecord` covers `home` only;
     - discover uses `SignedOp` field 11;
     - IC-3 signs proof bodies under its own domains;
     - the application `Op` is unsigned (LN-024, DD-003, IN-003, TD-014).
   - Entries: F-IDT-006, F-IDT-008.
10. **Provider-side authorization is done app-side, because nothing reaches suppliers.**
    - Client exchanges are never grant-checked (LN-015).
    - `ExchangeReq` carries no caller context (CN-005, CL-010).
    - So suppliers allow-list verbs (CN-006) and attribute runs to a principal taken from the payload (CN-005, CL-075).
    - Provider attach is last-writer-wins, with no `provider.attach` grant (CL-009; TD-163, TD-164).
    - B1 and B3 are designed only (TD-035, TD-164).
    - Entries: F-AUZ-018, -024, -025, -026.
