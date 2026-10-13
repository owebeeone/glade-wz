# Glade v2: function list for review

A compact view of the 435 functions in `01-Functions.md`, one line each: ID, name, v1 status, then the description. Full detail (sources, durable state, notes) is in `functions/F1..F4`.

Review questions: is anything Glade must do **missing**? Is any **status** wrong? Is the **glial-as-client** line right?

## Identity and trust (IDT, 25)

- **F-IDT-001** Node identity key: *implemented*. Load `node.key` (a 32-byte Ed25519 seed) or mint it from OS randomness. The node id is the hex public key, so a peer checks it with no lookup.
- **F-IDT-002** Endpoint transport key: *implemented*. Load or mint `endpoint.key`, a second Ed25519 seed whose public key is the iroh endpoint id. Kept apart so node identity survives replacing the transport key.
- **F-IDT-003** Transport-key binding: *implemented*. At boot, sign and append a `NodeTransportBinding` for the current endpoint key and a revocation for every other bound key. Fold them into Live, NotYet, Revoked or Unbound per (endpoint, node) at the reader's clock. Refuse to boot if the current key is revoked.
- **F-IDT-004** Peer admission at accept: *implemented*. Admit an inbound endpoint key at the QUIC handshake, and a node at HELLO, only if a live binding names the pair or the operator configured the key (first contact). Report refusals.
- **F-IDT-005** Cut links on transport-key revocation: *implemented*. When a newly landed revocation names the endpoint key that a live link uses, end that link, even if its HELLO came before the revocation.
- **F-IDT-006** Peer node authentication (HELLO): *implemented*. Run the first exchange on each carrier link: a mutually signed HELLO that binds node ids, endpoint ids, roles and the TLS-exporter channel, verified within a deadline, then the binding check.
- **F-IDT-007** Known-node record gate (D9): *implemented*. Take a peer's `home` records only from this node or from nodes whose HELLO verified during this run; defer the rest to the next pull.
- **F-IDT-008** Record authorship (sign own, verify on ingest): *implemented*. Seal every own directory record with an origin signature over canonical bytes. Accept a record only with a valid origin signature and per-origin chain, whichever node delivered it.
- **F-IDT-009** Client session principal binding: *partial*. Bind a client session to a principal at `Hello`. The design requires proof by a root-certified device key or an operator-vouched session, and fails closed for unknown or revoked devices.
- **F-IDT-010** Self-asserted writer origin: *implemented*. The client or supplier picks its own origin string. It names `Hello.session`, every op's `origin` and its chains.
- **F-IDT-011** Certify writer origins: *implemented*. Accept root-signed per-origin writer certificates that bind a fresh canonical origin and epoch, the writer key, the original requester and the resource. Refuse reuse of an origin, an issuance or a (key, epoch).
- **F-IDT-012** Authenticate local writer possession: *implemented*. Check a writer-signed append request and issue a node-signed, single-use challenge bound to node, resource, requester, op and session. Then consume the signed response and authorize that op digest after re-checking grant, revocation and window.
- **F-IDT-013** Validate signed resource descriptor: *implemented*. Before an open, check that the root-signed descriptor binds the exact creation intent, the identity binding and every fixed v1 profile literal.
- **F-IDT-014** Validate genesis and trust roots: *designed-only*. Verify a signed genesis bundle (id and hash, trust anchors, signature schemes, policy version, mandatory features, initial issuers, allowed kinds), and check node, provider and capability chains against it.
- **F-IDT-015** Genesis ceremony and authority: *designed-only*. On the first device, create the user root key, genesis bundle, home share and first device certificate. Decide who may create, update, rotate or revoke genesis bundles.
- **F-IDT-016** Certify device keys: *designed-only*. The account root certifies a device or browser key as its subordinate with a device-cert record; devices can be added and removed.
- **F-IDT-017** First contact and adding a device: *designed-only*. Admit a new device or account through an independently obtained trust anchor or an authenticated invitation. An existing device mints an out-of-band ticket; the new device dials and syncs the home share.
- **F-IDT-018** Invite and onboard principal: *designed-only*. Mint an invite (record, exchange and URL). On accept, the users authority validates the token and device cert and appends `PrincipalRecord` and `IntroductionRecord`.
- **F-IDT-019** Principal directory fold: *partial*. Fold principal records by root fingerprint so introductions dedupe in any order.
- **F-IDT-020** Node-to-principal binding: *partial*. Chain every node key to an operator or plane principal, so node trust and claims follow the principal.
- **F-IDT-021** Authn-method policy and vouched sessions: *designed-only*. Keep the acceptable authentication methods as the user's replicated data, and attenuate operator-vouched sessions to match.
- **F-IDT-022** External identity adapters: *future*. Bind an OIDC, Kerberos/LDAP or SPIFFE assertion to a principal at the edge, as authentication input or an attribute only.
- **F-IDT-023** Identity split: *partial*. Keep transport, node, principal, session, provider, workspace and share identity distinct, and never authorize by transport peer id.
- **F-IDT-024** Stable share identity: *designed-only*. Keep a share's public identity unchanged across host move, primary transfer, reconnect, migration and takeover.
- **F-IDT-025** Print node and endpoint identity: *implemented*. `glade-node node-id` or `endpoint-id` with `--name N` prints the id, minting the key under the instance lock if it is absent, and starts no node.

## Authorization (AUZ, 49)

- **F-AUZ-001** Grant fold and pure check: *implemented*. Fold grant and revocation records into a policy (union of verbs per holder and share; revocation wins). Answer `check(holder, verb, share)` locally, failing closed when there is no fold.
- **F-AUZ-002** Replaceable authorization decision provider: *partial*. Return Allowed, Denied or Unavailable (with basis, validity or proof) for an authenticated subject, a canonical resource and action, and the request context, failing closed.
- **F-AUZ-003** Authorization management API: *future*. Grant, revoke, renew and enroll through a surface separate from the operation-decision API.
- **F-AUZ-004** Bootstrap grants from app files: *implemented*. Compile app-file `seed <principal> <share> <verbs>` lines to `CapabilityGrant` records and `revoke <principal> <share>` lines to `CapabilityRevocation` records under the registering node's chain, diffed.
- **F-AUZ-005** Issue a signed capability grant: *partial*. An admin or owner principal signs and appends a scoped grant (issuer chain, subject, resource, verbs, caveats, parent) to the resource's policy binding as an ordinary op.
- **F-AUZ-006** Revoke a grant: *implemented*. Append a revocation. The fold is a set union in which revocation wins whatever order the grant and revocation arrive in; revocation is forward-only.
- **F-AUZ-007** Authoritative issuer: *future*. Order grant, revocation and renewal at one logical decision point, so no replica renews after an acknowledged revocation. Choose single, independent-quorum or threshold issuance signatures.
- **F-AUZ-008** Permission lease issue and renewal: *future*. Issue and renew expiring, sender-bound permissions (issuer, principal or key, scope, actions, policy version, not-before, absolute expiry) after a current policy check, never extending a revoked one.
- **F-AUZ-009** Missed-revocation freshness profile: *future*. Declare, per resource and action, a bounded offline window, a fresh-authority requirement or a delayed-revocation profile.
- **F-AUZ-010** Observe trusted policy and time: *partial*. Read the injected policy and time source, check the policy chain (generation +1, previous digest) and the monotonic time floor, and advance the provider floors. Admit only when the whole clock-uncertainty interval fits the permit window.
- **F-AUZ-011** Authorize and seal a local operation: *implemented*. Verify a local candidate's certificate, permit, writer proof, current grant, windows and admitting node. Then sign a deterministic original admission record, and stage the acceptance through the pure admission core.
- **F-AUZ-012** Authorize the admitting node and re-check at durable start: *implemented*. Report whether this node is an unrevoked admitting node. At storage Begin, re-observe the trusted cut, start only if it equals the sealed precondition, and fence stale Reserved attempts.
- **F-AUZ-013** Verify historical evidence: *implemented*. Verify a peer-received candidate against its original cut: signatures, permit and policy binding, the signed admission record, the admitting node's authorization and the historical window. A revocation made today does not deny it retroactively.
- **F-AUZ-014** Authorize replica holders and placement: *implemented*. Allow a node to hold or host a share only if the signed policy, or a `replica.hold` or `session.host` grant to its operator, accepts it, unrevoked and within the policy window.
- **F-AUZ-015** Authorize reads at serving hops: *implemented*. Check read grants at SUBSCRIBE and at every fan-out, forward or cached delivery, and state the limit for revocations not yet seen.
- **F-AUZ-016** Authorize writes before fold: *implemented*. Require `write.append` at the accepting hop (the forwarding node at the claim holder; the session principal for a client write), and re-check validity in every folder before the op joins the op-set.
- **F-AUZ-017** Client grant enforcement switch: *partial*. `--enforce-client-grants` makes client subscribes and writes on non-`home` shares require a grant held by the bound principal.
- **F-AUZ-018** Authorize exchange effects at the authority: *partial*. Authorize an EXCHANGE effect verb at execution time on the claim holder, optionally narrowed by a machine-local overlay.
- **F-AUZ-019** Node-local signed overlay: *partial*. Sign node-private assertions in `local.json` with the node key on write and check them at load. On a failure, discard each to its fail-closed default.
- **F-AUZ-020** Re-evaluate on fold change: *partial*. When the grant fold changes, re-check every admitted subscription under the cut, and cut refused streams and cached deliveries. Revocation is forward-only.
- **F-AUZ-021** Client learns refusal and revocation: *implemented*. Treat an empty ack followed by a corr-less `Error` as a subscribe refusal (R6), and a later corr-less `Error` as revocation of every live zone of that share and stream (F13).
- **F-AUZ-022** Authority-authored privileged records: *partial*. Clients submit an intent; the authority validates it, performs the effect and appends the canonical record. Direct client appends of privileged kinds are refused.
- **F-AUZ-023** Browser origin admission: *implemented*. Refuse a WebSocket upgrade whose `Origin` is not a loopback http(s) origin (403). No `Origin` means a non-browser client.
- **F-AUZ-024** Caller context for provider calls: *partial*. Build an authenticated `ProviderCallContext` (principal, device, grant evidence, assurance, corr, forwarding provenance) and deliver it beside every provider request.
- **F-AUZ-025** Authorize provider attach: *designed-only*. Require an exact `provider.attach(share, glade_id)` grant before a supplier becomes the provider. Takeover and handoff advance a monotonic epoch that every call carries.
- **F-AUZ-026** Supplier-side command gating: *implemented*. Suppliers allow-list verbs and guard arguments and paths; this is the only access check on their exchange surfaces.
- **F-AUZ-027** Client-minted session grant (stub): *partial*. Build a `Grant` (identity, session params, allow list) from URL parameters to drive client scope resolution.
- **F-AUZ-028** Present capability evidence on the wire: *designed-only*. Carry a capability proof (lean: a chain of signed taut grants that only narrow) in `Hello.capability` and at Subscribe, so the node can enforce it.
- **F-AUZ-029** Attenuate and delegate: *designed-only*. Derive narrower rights through grant-chain links that may only narrow resource, verbs and caveats.
- **F-AUZ-030** Delegated references: *future*. Represent, narrow and revoke agent-visible references without exposing private session state.
- **F-AUZ-031** Share ownership root and ancestry administration: *partial*. The share's creator or configured owner is the root of serve, takeover, grant and revocation authority. Admin verbs follow ancestry, and an admin revocation is valid only from an ancestor.
- **F-AUZ-032** Quorum governance: *designed-only*. Opt-in M-of-N owner-admin revocation of non-root chains, declared at resource creation.
- **F-AUZ-033** Co-signed verbs: *designed-only*. Hold an op that needs a co-signature, publish a pending-approval record, and execute only when the approval op lands.
- **F-AUZ-034** Authorize record publication before fold: *implemented*. Before a signed governance, directory or declaration record is persisted or folded, check it against its kind's publish authority: owner root, bound signer, certified device, policy version, capability proof, expiry and revocation.
- **F-AUZ-035** Authorize discovery claims by grant: *implemented*. Route a workspace serve claim only with a live owner-issued `serve` grant (signer = origin = grant principal, bound to the node). Route a service-instance claim only with an execution grant scoped to `(def_ref, compute_key)`. Hold a claim pending proof until its grant folds.
- **F-AUZ-036** Authorize a consumer over the source closure: *partial*. Before revealing a node id, definition or instantiation, or delivering a derived surface, check that the consumer can read the whole source closure (INV-7, INV-D4). A replay re-evaluates.
- **F-AUZ-037** Declared-only runtime behaviour: *designed-only*. Providers and clients may use only declared, hash-referenced definitions; undeclared claims are rejected.
- **F-AUZ-038** Policy rides the share: *designed-only*. Keep a workspace's grants and revocations in its own policy binding, so any holder of its ops also holds its grant fold.
- **F-AUZ-039** Identity-bound private zones and commons membership: *partial*. Gate commons-zone joins by membership grant. Derive `self:` private-zone keys from the authenticated requester at every serving or forwarding hop, and reject caller-supplied literals.
- **F-AUZ-040** Owner access to account domain: *designed-only*. The owning principal reads and writes its own account domain by identity, with no grant record.
- **F-AUZ-041** Membership ceremony: *designed-only*. Invite, grant, revoke and report a share's members, each as an authority-appended grant record.
- **F-AUZ-042** Grant-request lifecycle: *designed-only*. Record access requests as grant-shaped records whose disposition goes requested → granted → revoked, or denied. Re-approval mints a new instance.
- **F-AUZ-043** Directed access request: *designed-only*. Deliver an authenticated access request to the target authority through a durable offline queue. Read access never implies append.
- **F-AUZ-044** Limit metadata exposure: *partial*. Offer a peer only the shares its operator is granted (`granted_shares_only`; the directory is exempt), so ungranted nodes and relays learn as little as possible.
- **F-AUZ-045** Fail-closed policy versioning: *partial*. Treat unparseable policy or enforcement records as fail-closed; roll out readers before writers.
- **F-AUZ-046** Path-scoped grants: *designed-only*. Scope read and write grants to workspace-relative paths through per-directory keys.
- **F-AUZ-047** Distinct host, voter and requester rights: *designed-only*. Authorize hosting, voting and requester verbs separately; a majority cannot mint root, admin or requester rights.
- **F-AUZ-048** Ordered governance frontier: *designed-only*. Validate signed governance and order it with protected commands through one identified evidence frontier.
- **F-AUZ-049** Provisioning authority: *future*. Decide which principals may define or deploy services, publish routes, assign sessions and grant provider capabilities.

## Key custody (KEY, 16)

- **F-KEY-001** Node key file custody: *implemented*. Create key files 0600, and refuse files that are group- or world-accessible or not 32 bytes. Never ship or snapshot them.
- **F-KEY-002** Provisioned seed custody: *partial*. Hold the node signing seed and the iroh endpoint seed as raw bytes read from the qualification provisioning file.
- **F-KEY-003** Purpose-tagged signing and strict verification: *implemented*. Sign and strictly verify Ed25519 over a purpose or domain tag followed by canonical bytes. Used for HELLO, origin ops, overlays, transport bindings, challenges, admission seals and exchange headers.
- **F-KEY-004** Signer and verifier port: *partial*. Sign exact bound bytes for a designated purpose through a restricted, replaceable interface that reports locked, unavailable or denied explicitly, and verify for known signers.
- **F-KEY-005** Key custody posture: *future*. Decide who holds root, device, node and operator keys, and what happens when every device is lost.
- **F-KEY-006** Generate, open and hold owned keys: *future*. Create or open a key and return a stable handle and authenticated public metadata. Keep private bytes out of decisions, receipts and logs, and restore the same key after restart. An uncertain retry never mints a second identity.
- **F-KEY-007** Key replacement and rotation: *designed-only*. Rotate key material by certifying the new key with the old one and appending an alias record. The new key becomes a principal only after authorization approves the binding transition.
- **F-KEY-008** Key compromise and retirement: *future*. Stop new use of a retired or compromised key while keeping its public evidence for historical verification.
- **F-KEY-009** Recovery keys and key-loss recovery: *partial*. Mint a recovery key whose secret goes only to an operator path outside GLADE_HOME and whose public half is committed on `dir.recovery-keys`. Later, use it to recover from a lost root or node key, so that no fresh key masquerades as the lost identity.
- **F-KEY-010** Account root key via ssh-agent: *designed-only*. Use an SSH Ed25519 key as the account root, signing through ssh-agent without extracting the key.
- **F-KEY-011** Client device and requester keys: *future*. Keep a client-side device or requester key, separate from owner-authority keys, and sign possession responses with it.
- **F-KEY-012** Agent key enrollment: *designed-only*. Mint an agent keypair at install and have the sponsor approve its public key.
- **F-KEY-013** Genesis custody lane: *designed-only*. Serialize unique genesis issuance per namespace: durably retain one exact signed intent, plus an external anti-rollback floor.
- **F-KEY-014** Threshold or quorum signing: *future*. Multi-party signing (independent signatures or FROST shares), with its own key ceremony.
- **F-KEY-015** Secret references: *designed-only*. Environment overlays reference TLS keys and secrets by id, and node agents hand those references to authorized processes. Keys are never inline.
- **F-KEY-016** Per-share payload encryption: *future*. Encrypt share payloads with owner keys, so relays and untrusted nodes only route and store ciphertext.

## Storage and durability (STO, 27)

- **F-STO-001** Legacy served op journal store: *implemented*. Keep every chain `(share, glade_id, key, origin)` as per-(share, origin) journals of length-prefixed `Op` CBOR, held whole in memory, and serve scans and heads from them.
- **F-STO-002** Chain-verified append: *implemented*. Admit an op only if it extends its chain: a same-hash repeat is Duplicate, below-retained is BelowRetained, a seq gap or `prev` mismatch is refused, and a different op at a held seq is equivocation.
- **F-STO-003** Equivocation proof retention: *implemented*. Persist each fork or checkpoint rewrite as a pair of conflicting ops and reload the pairs at open.
- **F-STO-004** System-records snapshot store: *implemented*. Persist the node's own system records as one canonical-CBOR snapshot with a revision, by compare-and-swap under a lock: temp file, fsync, rename, directory sync.
- **F-STO-005** Directory registry fold and queries: *implemented*. Hold this node's `home` records as an op set with per-(stream, origin) tips and a checkpoint register, append sealed records as the node, and answer whoServes, replicasOf, grantsFor and nodesOf over the fold.
- **F-STO-006** Durable local acceptance (SP-L1): *implemented*. Persist the exact accepted change or signed op before acknowledging, folding or gossiping it; a refused or unsaved change leaves nothing behind.
- **F-STO-007** Durable step commit before effects: *partial*. After each functional-core event, durably commit the new state (watermark, outbox or effect floors) before running any effect, then run each effect at least once and acknowledge it durably.
- **F-STO-008** Checkpoint compaction: *partial*. Re-append live records, append an origin-signed checkpoint, and drop everything at or below its base so a long-lived chain can be trimmed.
- **F-STO-009** Checkpoint floors on ingest: *implemented*. Place received checkpoints (newest per origin and stream), treat ops at or below a floor as covered and a different op at the base as a fork, and rewrite that origin's journal.
- **F-STO-010** Bounded retained capacity: *partial*. Account retained bytes and lifetime budgets against explicit ceilings, keep room for the one in-flight attempt, and refuse new work at the limit instead of evicting accepted history.
- **F-STO-011** Retention policy and cleanup: *designed-only*. Enforce declared per-class retention (max bytes, max age, pins, terminal behaviour) and collect instance records and content only when policy allows, never rewriting authoritative history.
- **F-STO-012** Paired image/floor transaction: *implemented*. Commit a Records image by durably writing a floor intent, then the image into the alternate fixed-capacity slot, then the selection, so reopen selects exactly the validated old or next image.
- **F-STO-013** Replica root provisioning and custody check: *implemented*. Create separate data and floor roots with root locks, an identity marker and a legacy-store refusal marker, sync them, and re-verify paths, lock-inode identity and markers before every operation.
- **F-STO-014** Trusted anti-rollback floor: *partial*. Refuse a valid but older image using a revision or cut floor kept outside the files it protects.
- **F-STO-015** Authority-observation barrier: *partial*. Durably mark `observing` before consulting authority, persist what was learned (policy, time floors, session custody), then clear the mark; skip the mark when the cut equals the durable one.
- **F-STO-016** Storage-attempt lifecycle: *implemented*. Prepare an exactly issued request (verify its binding, reserve an AttemptId and footprint, persist Reserved), start only if the re-observed cut matches, publish Committed, fence to NonCommit, and answer Inspect.
- **F-STO-017** Guarded ingress custody: *partial*. Before consuming peer or client bytes, record a durable guard; let only its issuer drain the receive; settle the bytes as an observation, abandon an unstarted permit, or retain a loss marker; retry parked settlements.
- **F-STO-018** Draft operation-store and acceptance-journal contracts: *partial*. Store canonical ops by `op_hash` (the first canonical variant wins), and journal accepted intents per stream and origin with scope, recover, lookup, CAS commit and acknowledge.
- **F-STO-019** Forward-only wall watermark: *implemented*. Advance a persisted wall watermark monotonically from a Ready clock, and commit it with each state delta and at restore.
- **F-STO-020** Honest receipt classes: *partial*. Name what each acknowledgement survives (memory, local process restart, durable quorum) and never imply more.
- **F-STO-021** Raft voter durable store: *designed-only*. Persist term, vote, commit, log, checkpoint, configuration and suffix as checksummed coherent images with genesis/open separation, a file lock, sync before success and poison after an uncertain write.
- **F-STO-022** Storage engine replacement: *future*. Move from the whole-state blob to SQLite (or redb) and then to op-granular home sync behind StoreApi and RegistryApi, with no consumer or trace change.
- **F-STO-023** Discardable derived caches: *designed-only*. Keep cached folds and indexes rebuildable, each carrying heads and a hash, so deleting `cache/` is always correct.
- **F-STO-024** Client session op store: *implemented*. Keep a client session's ops by chain with seq checks, and serve scans, zone listings and heads.
- **F-STO-025** Client session dump and hydrate: *implemented*. Export a session's op set and rebuild a session from it with chain re-validation; glial replays persisted wire ops into the session at attach.
- **F-STO-026** Client offline outbox: *designed-only*. Mark stored ops unsent, re-mint them on the session chain at attach, and ship them.
- **F-STO-027** Application storage kept outside Glade: *implemented*. Consumers keep their own state outside Glade, with only the node's directory under `GLADE_HOME` and Glade addresses held in app storage, so Glade sees only declared surfaces.

## Recovery (REC, 30)

- **F-REC-001** Served-store restart replay: *implemented*. Reopen the served store by replaying journals into chains, cutting torn tails, applying checkpoints first, completing rewrites a crash left covered, and reloading proofs.
- **F-REC-002** Registry restart load with verify-as-ingest: *implemented*. Rebuild the registry from records.json with disk treated as untrusted: verify each record, quarantine bad records and their chain suffix, disable grants on a quarantined policy record, refuse a damaged file.
- **F-REC-003** Post-restart reconvergence: *implemented*. After a restart, renew the `home` and served claims before any peer or client connects, re-pull `home` on each link, and let suppliers reattach and renew.
- **F-REC-004** Independent replica reopen: *partial*. Reopen from floor and slots: check digest, owner and namespaces, complete or record pending intents, refuse a stranded marker, raise the lease, and replay retained terminals so exact retries recover after SIGKILL.
- **F-REC-005** Full image validation: *implemented*. Check sessions, loss, guards, observations, kernel state and reserves, re-verify every batch cryptographically, and replay committed batches through `step`.
- **F-REC-006** Restore evidence-provider custody: *implemented*. Reload signed session custody and observed policy/time floors into the provider, then rebuild `authorized` and `sealable` for each retained query and re-verify or re-seal it.
- **F-REC-007** Resume in-flight storage attempts: *implemented*. Rebase counters from floors, mark recovery incomplete for unmaterialized intents, re-issue RecoverPlan and Inspect from the core, then re-resolve outstanding storage invocations and resume.
- **F-REC-008** Replay settled remote inbox: *partial*. Re-offer bundles that are settled but not yet retained, if they appear in an earlier full inventory, then re-classify obligations.
- **F-REC-009** Reconstruct and report the replica's full cut: *partial*. Build a manifest-bound reconstruction request, combine the kernel read cut with guards, loss and obligations, and report combined completeness without clearing sticky incompleteness.
- **F-REC-010** Recover an interrupted authority observation: *future*. Recover from a crash inside an authority observation without destroying the replica or trusting an older cut, or report a defined restricted outcome.
- **F-REC-011** Disposable replica replacement: *designed-only*. Quarantine an unrecoverable development replica, provision a fresh one and reseed it from authorized peers, without claiming complete recovery.
- **F-REC-012** Decide interrupted-receive loss: *future*. Decide whether an interrupted guarded receive stays permanent loss or can be repaired.
- **F-REC-013** Quarantine instead of repair: *partial*. Quarantine torn, corrupt, conflicting or rolled-back history; never truncate, reset or create a genesis from empty storage.
- **F-REC-014** Raft voter recovery: *designed-only*. Validate every voter image and replay the committed prefix and outcomes before serving; never apply the uncommitted suffix.
- **F-REC-015** Lost-quorum handling: *designed-only*. Stay pending after quorum loss and rejoin only as a new incarnation; never shrink or reset unilaterally.
- **F-REC-016** Restore with clock certainty: *implemented*. Restore kernel state at restart against a forward-only watermark: at or behind the wall gives Ready; a backward wall or unreadable watermark gives Uncertain, with no publish, renew or expiry until resync.
- **F-REC-017** Recover an uncertain clock: *implemented*. Move from Uncertain to Ready once the wall clock passes the floor plus the resync interval, or on a trusted reseed, then revalidate time-deferred claims.
- **F-REC-018** Restore discovery driver from an authenticated snapshot: *implemented*. Authenticate and integrity-check the snapshot, recompute byte accounting, rebase monotonic schedules, merge recovery effects and drain the backlog, or return RecoveryBlocked.
- **F-REC-019** Resume pending appends after restart: *implemented*. Rebuild pending own appends from durable state and retry idempotently by `(slot, generation, intent)`, dropping stale-generation acceptances.
- **F-REC-020** Resume a client session after reconnect: *partial*. Answer `Unknown` for ops sent on the dead connection and fail its subscribes, then resend unplaced ops and resume stopped chains as replays complete.
- **F-REC-021** Resume own writer chain after restart: *implemented*. A restarting writer with a stable self-chosen origin continues seq, prev and lamport from its stored or replayed head, or writes to keys unique across restarts, so the node does not refuse it.
- **F-REC-022** Reattach suppliers after a link drop: *implemented*. Re-Hello and re-subscribe every serving after a drop, backing off from 250 ms doubling to 10 s; claims lapse at their lease and are renewed.
- **F-REC-023** Recover after a refused write: *partial*. On a refused op, either resume the chain from the node's head and retry once, or drop the rest of the chain.
- **F-REC-024** Re-send a tail the node lost: *designed-only*. After a node OS crash loses acknowledged ops, push the client's copies back to the node.
- **F-REC-025** Rejoin from snapshot plus increments: *partial*. Rejoin a share from a snapshot plus incremental ops, without re-registering upstream sources.
- **F-REC-026** Heal corrupt records from replicas: *partial*. Reject tampered or corrupt records with their chain suffix, quarantine the evidence, and fetch replacements from peers.
- **F-REC-027** Takeover and host migration: *designed-only*. Survive disconnect, reconnect, takeover and host migration while preserving identity and effective interest, including primary loss mid-stream and generation rollover.
- **F-REC-028** Lossless stream reattach: *designed-only*. Reattach to a live stream by replaying from a cursor and splicing onto the live tail by offset and generation, with no duplicates or gaps.
- **F-REC-029** System-level revocation recovery: *future*. Handle revoked roots, issuers, provider and facet definitions, compromised policy versions and conflicting system declarations, keeping diagnostics.
- **F-REC-030** Share fork escape: *designed-only*. When governance of a share is lost, copy the ops you hold into a new share with new policy.

## Consensus and exclusive resources (CON, 27)

- **F-CON-001** Mint a workspace serve claim: *implemented*. To serve a workspace, append a WorkspaceEntry and a leased ServeClaim at a new epoch and join the renewal set; follow instead when another owner is known.
- **F-CON-002** Home claim: *implemented*. Serve `home` from adoption at the epoch of the node's first-boot claim, and renew it with the other claims.
- **F-CON-003** Renew a claim lease: *implemented*. Renew each held claim before expiry with the same identity and epoch and a later expiry; otherwise let it lapse by the reader's clock.
- **F-CON-004** Select the claim holder: *implemented*. Name the single live claim that holds a share or slot.
- **F-CON-005** Judge lease expiry: *implemented*. Treat a claim as expired once the effective wall clock plus skew passes its lease, reject leases beyond the maximum at ingest, and defer judgement while the clock is uncertain; rollback never resurrects a claim.
- **F-CON-006** Grant-authorized slot takeover: *implemented*. Take over a slot only with a live `takeover` grant scoped to `(slot, supersedes)` from the owner or exec-grant issuer, at epoch = winner + 1 with a fresh identity.
- **F-CON-007** Forward writes to the claim holder: *implemented*. Send a client op on a share held elsewhere to the holder, which decides it only while its fold names it holder; relay the answer, land an accepted op locally, and answer `UnknownShare` after 12 s.
- **F-CON-008** Derived-service instance claim and loser teardown: *implemented*. Advertise a leased, monotonic-epoch `ServiceInstanceClaim` on `svc` per `(def_ref, compute_key)` for global dedup; mark losing, expired or revoked local claims Lost and emit Teardown.
- **F-CON-009** Exchange instance and attempt claims: *designed-only*. Claim one request attempt under an owner term (claimed, released, stale, uncertain) and renew leased instances; on expiry mark the claim stale, reopen the instance and record possible side effects.
- **F-CON-010** Controller partition ownership: *designed-only*. Hold an owner term or lease per controller partition; only the owner publishes decisions, and others take over when the lease expires.
- **F-CON-011** Epoch-fenced driver slot handoff: *designed-only*. Fence a 1:1 input channel by `driver_epoch`; a handoff advances it atomically, stale-epoch input fails closed, and the host does not migrate.
- **F-CON-012** Fence external effects by workspace lock: *designed-only*. Publish a serve claim only while holding the local workspace lock, and fence an old provider at the resource by epoch using supplier-host epochs and takeover grants.
- **F-CON-013** Fenced single ownership per resource: *designed-only*. Give side-effectful execution one owner at a time under a monotonic ownership term, detect stale and duplicate owners, and choose the ownership mechanism per resource.
- **F-CON-014** Exclusive process ownership of durable roots: *implemented*. Hold an exclusive OS lock on an instance or replica root for the process lifetime, so one process owns it and later state is bound to that lease.
- **F-CON-015** Serialize independent exchange and local append: *implemented*. Admit one exchange round or one local append at a time per replica; others are answered busy.
- **F-CON-016** Single-writer (SWMR) surface: *implemented*. Accept one origin per `(share, glade_id, key)` on a swmr surface, validating a versioned `[version][action]` envelope before send or apply; an advanced epoch alone admits no other writer.
- **F-CON-017** Protected ordering through consensus: *designed-only*. Serve exclusively coordinated resources through a selected consensus authority: order protected commands and outcomes through Raft, and give a receipt only after a data-bearing quorum and ordered application.
- **F-CON-018** Exact retry and outcome recovery: *designed-only*. Bind retry identity to scope, principal, request id and command digest, and return the original outcome before any current-state rejection; a lost reply stays unknown.
- **F-CON-019** Resource home movement: *designed-only*. Move a resource's home through ordered BeginMove/Activate with a committed cut and verified successor readiness.
- **F-CON-020** Retirement fence: *designed-only*. Retire an incarnation with an ordered durable fence: later writes are refused, and exact retries still recover.
- **F-CON-021** Raft membership change: *designed-only*. Admit a learner by authorized intent, catch it up completely, promote it via joint consensus and leave separately, with at most one pending transition.
- **F-CON-022** Complete snapshots: *designed-only*. Checkpoint all application, policy, outcome and configuration history, and validate it by replay before install.
- **F-CON-023** Automatic election with owned sources: *designed-only*. Run the upstream election algorithm driven only by instance-owned entropy, clock and work, with explicit advance, drive and stop.
- **F-CON-024** Raft bootstrap and cardinality: *designed-only*. Create a group from one retained signed genesis and support 1, 2, 3 or more voters, each with named receipt and failure profiles.
- **F-CON-025** Current-state read barrier: *future*. Serve a read that claims current state only after a quorum-confirmed log barrier and local apply.
- **F-CON-026** Frontier-labelled cached reads: *designed-only*. Serve permitted cached reads without a quorum, labelled with their application frontier.
- **F-CON-027** External effect sinks (M3-E): *future*. Atomically enforce generation and sequence at an external effect sink, deduplicate, and retain outcomes.

## Replication and sync (SYN, 38)

- **F-SYN-001** Local fan-out: *implemented*. After each append, queue the op once to every session subscribed to its zone except its origin, after that session's ack.
- **F-SYN-002** Resume a subscription from announced heads: *implemented*. On subscribe, send the zone's ops above the per-origin heads the subscriber announced or already holds, so it skips what it has.
- **F-SYN-003** Complete a subscribe's replay (client): *implemented*. Match acks to subscribes in send order, then return once every acked origin head has been received or sent and answered.
- **F-SYN-004** Forward local interest to the claim holder: *implemented*. A local subscribe on a share a linked node holds opens one conversation per zone to the holder with local heads, ingests its ops locally and fans them out; the forward's end or refusal is told to subscribers.
- **F-SYN-005** Serve a forwarded interest at the holder: *implemented*. At the claim holder, register the peer conversation as a subscriber, send ack and gap in chunks (64 ops or 1 MiB), then live fan-out until END.
- **F-SYN-006** Re-forward interest when a route returns: *implemented*. After a pull lands records, re-forward every locally subscribed zone that now routes to that peer.
- **F-SYN-007** Connect-time home anti-entropy: *implemented*. After peer HELLO, each end pulls the other's `home` gap: send heads, ingest ops (checkpoints first) until END.
- **F-SYN-008** Push minted home records: *implemented*. After each own directory write, send the new ops to every live link on a one-frame conversation; receivers ingest and never re-push.
- **F-SYN-009** Gap-triggered home pull: *implemented*. When a pushed record is refused as a gap, pull the pusher's `home` at once, one pull per pusher, repeating while chains stay short.
- **F-SYN-010** Seed the served home replica: *implemented*. Land the registry snapshot's ops in the served store so `home` is served as an ordinary share.
- **F-SYN-011** Mint a local op on the own chain: *implemented*. Validate shape and SWMR envelope, refuse a stopped chain, then build seq, prev hash, lamport+1 and CRDT refs from the stream heads.
- **F-SYN-012** Apply remote ops to a client session: *implemented*. Preflight a batch's shapes, append each op to the session store and advance lamport.
- **F-SYN-013** Compute the op identity hash: *implemented*. `sha256` of the canonical CBOR op (unsigned canonical bytes for discovery) serves as chain link, status `corr` and head hash.
- **F-SYN-014** Resume own write chain from the node's replay: *implemented*. Before a first write, or after a refusal, learn the node's head of the own chain by subscribing, drop a refused op and its tail, and continue seq, prev and lamport.
- **F-SYN-015** Keep and resend unplaced ops: *implemented*. Keep ops answered `UnknownShare`, hold their chain's later ops behind them, and resend per zone on a 1 s to 30 s backoff and after replay.
- **F-SYN-016** Fold and deliver by shape: *implemented*. Fold value surfaces LWW by (lamport, origin) and logs by (lamport, origin, seq); deliver each shape by its semantics: value latest, log deltas after a cursor, swmr snapshot/delta/reset, crdt deltas, stream live-only.
- **F-SYN-017** Release interest (Unsubscribe): *designed-only*. Tell the node to stop routing a zone to this connection.
- **F-SYN-018** Converge and project text CRDT history: *implemented*. Converge concurrent text edits (element ids, anchored inserts, tombstones, deterministic sibling order, idempotent replay), mapping Glade (origin, seq) refs to CRDT clocks with per-origin base offsets.
- **F-SYN-019** Replay SWMR history and range interest: *implemented*. Replay a zone's snapshot, delta and reset actions in (seq, lamport) order with the origin as writer; a `{from,len}` range refines interest and ships the window before the backfill, never mixing generations.
- **F-SYN-020** Absorb inbound ops and backfill late mounts (glial): *implemented*. Feed every bus op to the session route-agnostically, deliver route-filtered ops to each instance, and hydrate an instance with session ops it lacks.
- **F-SYN-021** Republish value surfaces at supplier attach: *implemented*. After serving starts, publish the latest build again (or run the first build), dropping stale publications by `latest.json`.
- **F-SYN-022** Directory anti-entropy round (discover): *implemented*. The initiator sends `SyncStart(heads)`; the responder streams missing ops in byte-bounded chunks then `SyncEnd`; only the active correlated round folds; a timeout retries the same SyncId up to a budget, then marks the round Stale.
- **F-SYN-023** Schedule anti-entropy rounds per peer: *implemented*. On a timer, start a round per configured peer: discover gossips to every peer; independent dials peers whose last synced snapshot differs from the current history digest (at most 16 tasks, one accept in flight).
- **F-SYN-024** Independent CRDT exchange round: *partial*. On one link: a single trusted observation, signed HELLO, ready/busy, inventory, request, bundle exchange and classification; negotiate the independent channel and retry on reconnect.
- **F-SYN-025** Exchange signed inventories: *implemented*. Build the own inventory (native history plus proven retained peer bundles, as bounded refs) and receive the peer's signed header and page under an inventory guard, checking manifest, counts and bounds.
- **F-SYN-026** Determine and request missing records: *partial*. Compute refs missing from the own inventory, send them as a request page, and check the peer's request against the own inventory.
- **F-SYN-027** Receive and offer requested bundles: *implemented*. Receive each requested bundle under a bundle guard, require it in an earlier full inventory, check receipt and facts, and offer it to the kernel.
- **F-SYN-028** Serve history bundles to a peer: *implemented*. Send each peer-requested bundle from own history: native records plus proven retained peer originals.
- **F-SYN-029** Admit peer history (pure core): *implemented*. Historically verify a received candidate, check dependencies and quarantine, keep fork evidence only when both rivals qualify, and stage accepted, candidate or security batches.
- **F-SYN-030** Account obligations and completeness: *partial*. Mark each expected ref Retained (native or proven peer custody) or Missing, and report combined completeness without clearing sticky kernel incompleteness.
- **F-SYN-031** Generic replica sync contract (draft): *partial*. Read pages of operations after a cursor and ingest operations.
- **F-SYN-032** Pre-consumption ingress guard: *partial*. Durably establish a bounded receive guard before consuming any peer or client history, then settle it with the exact observation or as permanent loss.
- **F-SYN-033** Admit locally authored CRDT edits while partitioned: *partial*. Accept valid locally authored CRDT edits without connectivity, each resource an independent instance.
- **F-SYN-034** Verify-as-ingest: *implemented*. Reject malformed, unsigned, bad-chain or duplicate ops before folding; keep structural, publish-authority and live-capability verdicts separate; hold claims awaiting proof; quarantine evidence and re-request the gap.
- **F-SYN-035** CRDT compaction: *designed-only*. Compact tombstones only behind a causal checkpoint acknowledged past the frontier.
- **F-SYN-036** Mergeable preference profile: *designed-only*. Let authorized replicas accept preference edits while disconnected and merge them under a declared rule on reconnect.
- **F-SYN-037** Change-announcement overlay: *future*. Announce share changes between rounds on per-share gossip topics; the sync round stays the repair path.
- **F-SYN-038** Dissemination scope and metadata exposure: *future*. Decide which nodes may receive a share's records, and limit what an ungranted node or relay learns (granted-shares filter, opaque ids or policy-zone split).

## Transport (TRN, 23)

- **F-TRN-001** Peer carrier port: *implemented*. Bind, dial, accept and close an endpoint; send, receive and close a link carrying remote transport id, channel binding and bounds.
- **F-TRN-002** iroh QUIC peer carrier: *implemented*. Carry frames node to node over iroh QUIC: bind configured sockets, dial every address, accept with a 10 s first-word bound, u32-length frames on one bidi stream, TLS-exporter channel binding, close with a 3 s drain.
- **F-TRN-003** Relay posture: *partial*. Fall back to relays when direct paths fail; `relay n0` opts into n0's production relays and relay-URL peer addresses.
- **F-TRN-004** Peer-link framing and conversations: *implemented*. Frame messages on a peer link: legacy multiplexes numbered conversations (5-byte header with FRAME, END, RESET; one writer and one reader task; at most 100 peer-opened); independent rounds send bounded frames with per-call deadlines on the whole link.
- **F-TRN-005** Peer link table: *implemented*. Keep the newest link per peer node id, unlink at its end unless replaced, and poll the selected path every 250 ms.
- **F-TRN-006** Bind the channel into the peer handshake: *implemented*. Derive the TLS exporter under a fixed label and sign it into each HELLO.
- **F-TRN-007** Client WebSocket carrier: *implemented*. Carry client frames over WebSocket: the node runs a hand-rolled RFC 6455 server on 127.0.0.1, client-rs ports it, client-ts uses the platform WebSocket, and suppliers connect over loopback.
- **F-TRN-008** Client connection lifecycle: *partial*. Connect, run a background read loop, fail waiters at connection end, signal a drop, close deliberately and, in Rust, re-establish to the remembered endpoint.
- **F-TRN-009** Typed wire message codec: *implemented*. Encode and decode the 15 frame message types with bounded, fail-closed CBOR.
- **F-TRN-010** Frame envelope and fail-closed frame decode: *implemented*. Build and split `[tag byte][CBOR body]` frames, and decode each inbound frame whole before touching state; never panic or partly fold.
- **F-TRN-011** Bound frame and message sizes: *partial*. Refuse a frame claiming over 16 MiB before allocating, and enforce record, message, key, chunk, fan-out and per-ingress bounds with typed rejects.
- **F-TRN-012** Protocol version handshake and negotiation: *partial*. Send a protocol version at Hello and negotiate among several protocol versions (ALPNs) on one endpoint.
- **F-TRN-013** Traffic lanes, priority and budgets: *partial*. Schedule control, interactive and bulk lanes with strict priority, and allocate queues, bandwidth and decode budget under hostile peers.
- **F-TRN-014** Chunk large frames: *designed-only*. Split a payload across `Chunk{corr, index, total}` frames.
- **F-TRN-015** Bulk content transfer: *future*. Move verified, resumable, content-addressed large payloads (iroh-blobs behind a port), admitting each request through `check()`.
- **F-TRN-016** Live channel routing: *partial*. Route `ChannelOpen`, `ChannelData` and `ChannelClose` by (share, glade_id, key) one-to-one to the attached authority provider and back; never replicated.
- **F-TRN-017** Discovery transport send with typed outcome: *partial*. Map gossip effects to sends and inbound messages to Deliver events, reporting each send as LocalAcceptance, Unavailable, Rejected or OutcomeUnknown.
- **F-TRN-018** Discovery protocol codec: *implemented*. Encode and decode `SignedOp` (Op fields 1–10 plus signature 11), versioned `DirectoryRecord` `{1:1, 2:kind, 3:body}`, `StreamHead` and `WireMsg` as canonical CBOR, rejecting non-canonical, unknown or oversize input.
- **F-TRN-019** Network class mapping: *designed-only*. Declare class of service and network class as policy, which environment overlays map to ports, relays and QoS.
- **F-TRN-020** Wire security slots: *partial*. Carry principal, capability_ref and policy_ref on SUBSCRIBE, APPEND, HEADS, EXCHANGE and CHANNEL, and a transport-binding slot on HELLO.
- **F-TRN-021** Directed invocation with attempt identity: *partial*. Invoke a correlated EXCHANGE with attempt identity, outcome lookup and an honest Unknown.
- **F-TRN-022** Raft message carrier: *future*. Carry Raft protocol messages over an authenticated transport.
- **F-TRN-023** Local-append client framing: *implemented*. Send and receive u32-LE length-prefixed frames on a raw TCP stream for the local-append protocol.

## Discovery and membership (DSC, 27)

- **F-DSC-001** Discover what exists through the home-share directory: *implemented*. Clients and peers learn workspaces, claims, services and principals by subscribing to or pulling `home` like any share, and list workspaces with claim, liveness and eligible hosts.
- **F-DSC-002** Node presence: *implemented*. First boot appends a `NodeRecord` (node id, operator) and a `home` `ServeClaim` at epoch 1.
- **F-DSC-003** Decide where a share's traffic goes (legacy who-serves): *implemented*. Fold `home` claims (highest live epoch, then lower node id, expiry at the reader's clock) and decide Local, Forward(holder) or Absent(reason) for a subscribe; absence is answered as data.
- **F-DSC-004** Authorized route query (discover): *implemented*. Project live claims filtered by expiry, plane authority and revocation, then answer each Route with exactly one Reply: Matched{node} for the exact slot's winner, or NoClaim.
- **F-DSC-005** Cut node routing over to glade-discover: *designed-only*. Drive the discovery kernel through explicit adapters in place of the node's own registry fold.
- **F-DSC-006** Suppress duplicate route requests: *implemented*. Replay the first terminal answer for a repeated (IngressId, Corr) from a bounded cache; admission errors are not cached; `close_ingress` evicts.
- **F-DSC-007** Authorize the consumer before exposure: *implemented*. Run consumer authorization before revealing a node id, definition or instantiation; a replay re-evaluates under its original closure.
- **F-DSC-008** Deterministic discovery kernel: *implemented*. Compute discovery state and effects as a pure function of state, clock context and event, with no I/O, topology knowledge or keys in state.
- **F-DSC-009** Judge lease expiry at the reader's clock: *implemented*. Treat a claim as expired when lease ≤ effwall + skew, reject leases beyond the maximum at ingest, and never resurrect a claim after a clock rollback.
- **F-DSC-010** Configure the static peer set: *implemented*. Accept peers only from configuration: legacy `--config` and `--peer` (with bind and relay lines), independent provisioning (up to 16 peers), discover `KernelConfig.peers`; grazel forwards the node config file.
- **F-DSC-011** Dial configured peers: *implemented*. At start, dial each configured peer that names an address, run HELLO, register the link and converge `home`.
- **F-DSC-012** Accept peer links: *implemented*. Hand each inbound link to its own task for HELLO and then link driving.
- **F-DSC-013** Place a client session on an entry node: *partial*. A UI or supplier finds its entry node (a configured `ws://` endpoint, or `GET /bootstrap.json` from grazel); the design selects an eligible host and reconnects after a network change.
- **F-DSC-014** Advertise and renew availability claims: *implemented*. Advertise initial, renewed or takeover claims as Append drafts that the host signs and persists, then gossip the exact bytes; registry writers publish and renew idempotently from an acceptance journal.
- **F-DSC-015** Resolve with partial knowledge: *partial*. Return bounded local knowledge of eligible candidates with coverage, truncation and uncertainty, never asserting global absence and never conferring authority.
- **F-DSC-016** Locate registry shards and follow referrals: *partial*. Map a namespace key to a shard, its authority, mapping epoch and candidate registries within a referral budget, toward a ~1M-machine target.
- **F-DSC-017** Instantiate a service on an authorized NoClaim: *partial*. After an authorized NoClaim, match a candidate definition and place an instance, with a source-closure equality check.
- **F-DSC-018** Locality-aware rendezvous: *future*. Converge through rendezvous clusters chosen by proximity and bridged by relays.
- **F-DSC-019** Cold-start ladder: *partial*. Find the directory from the local replica, else by genesis ceremony, invite ticket or re-rendezvous from keys.
- **F-DSC-020** Accept-time peer admission: *partial*. Reject connections by remote key and ALPN before any frame, using a revision-identified view of the binding and placement fold; fail closed while the clock is uncertain.
- **F-DSC-021** Resolve node addresses: *designed-only*. Resolve node ids to dialable addresses through iroh pkarr, DNS or mDNS; `NodeHint` records only cache.
- **F-DSC-022** Join a declaration space or known scope: *designed-only*. Obtain and authenticate genesis, mapping, bootstrap peers and capability material, connect, subscribe and open only authorized shares; an empty view never authorizes genesis or reset.
- **F-DSC-023** Home node role: *designed-only*. Run a durable replica that is also relay and ticket target, holds no special keys and owns the under-replication repair loop.
- **F-DSC-024** Replica-count policy: *designed-only*. Declare a minimum replica count in share policy and repair under-replication.
- **F-DSC-025** Namespace authority: *future*. Prove namespace authority for shares and packages beyond the one configured namespace.
- **F-DSC-026** Keep discovery layers separate: *designed-only*. Keep session placement, service discovery and node discovery as separate layers.
- **F-DSC-027** Automatic growth policy: *designed-only*. A signed creation-rooted policy delegates learner admission and promotion proposals to hosts.

## Resource model (RES, 45)

- **F-RES-001** Parse and validate an app file: *implemented*. Parse `<app>.glade` (header v0 or v1, exactly one `app`, `binding` with keyword tail, `service`, `seed`, `revoke`, `workspace`) with line-numbered errors and warnings; validate shape, authority, zone, retention and tail keys; glade ids unique per file.
- **F-RES-002** Register declarations as home records: *implemented*. Append bindings (diffed per (app, glade_id), with retractions), services, grants, revocations and workspace entries as ordinary `home` records under the registrant's chain, idempotently and in file order.
- **F-RES-003** Author app declaration files: *implemented*. Consumers supply `glade-app v1` files declaring bindings, services, seeds and workspaces, including surfaces they never serve.
- **F-RES-004** Fold live binding declarations: *implemented*. Per (app, glade_id, origin) the newest record wins by (lamport, origin, retraction, seq); a retraction affects only its own origin; per glade id the highest standing declaration is the surface.
- **F-RES-005** Declare services: *implemented*. `service <name> <exchange-glade-id>` registers a `ServiceDefinition`.
- **F-RES-006** Decide whether a glade id is a declared exchange: *implemented*. A registered `ServiceDefinition` or a live exchange-shaped binding makes subscribes attach providers and routes requests to the claim holder; otherwise the request is echoed.
- **F-RES-007** Workspace directory entry: *implemented*. `workspace <share> <name>` registers a `WorkspaceEntry` with the registrant as eligible host; the design records name, gwz manifest identity and `eligible_hosts` as an OR-set.
- **F-RES-008** System declaration space and directory schema: *implemented*. Hold system records in a system-band space: today 13 `home` streams (`dir.nodes` to `dir.checkpoints`), each a taut-generated kind; designed also to hold trust, policy, schema, provider, facet, bundle, template and exchange definitions.
- **F-RES-009** Canonical, stable resource identity and zone addressing: *implemented*. Name every frame, op and resource by (share, glade_id, key), an empty key being the commons, never by labels, origins or tab ids; keep a share's identity stable across host move, transfer, reconnect, migration and takeover.
- **F-RES-010** Resolve domain and zone templates to (share, key): *implemented*. Fill manifest share and key templates from grant identity and session params.
- **F-RES-011** Enforce the shape catalogue: *partial*. Recognise shapes and profiles but fail closed before mutation on unsupported ones; refuse SWMR/CRDT mixing in a zone, a second SWMR writer and an invalid SWMR envelope; clients gate op and fold shapes.
- **F-RES-012** Declaration vocabulary: *implemented*. Six enums (`Shape` with 9 members, `Authority`, `DomainAnchor`, `ZoneKind`, `RetentionPolicy`, `ChangeKind`) with fixed wire numbers.
- **F-RES-013** Declare a binding surface: *partial*. Declare an inert `BindingDecl` (glade id, shape, authority as share or external source, domain, zone, retention) that a tap carries and a binder mounts.
- **F-RES-014** Declare and select a shape profile: *partial*. Declare `ShapeProfileDecl(glade_id, profile)` (`snapshot_delta` over swmr, `text_crdt` over crdt); at mount, accept only the declared `text_crdt` for a crdt surface.
- **F-RES-015** Validate payloads against the resource profile: *implemented*. Check descriptor mode and profile literals and operation structure (scope, seq, prev, refs, bounds), and accept only the released `text_crdt.profile/v1` JSON shape.
- **F-RES-016** Declare retention: *partial*. Declare retention per binding (`Retention{policy, ttl_ms?}`) and per instance (completed, failed and abandoned instances, diagnostics, payloads, logs).
- **F-RES-017** Change-event shell: *implemented*. `ChangeEvent{glade_id, shape, kind, base_seq?, origin_meta?, payload}` with an opaque per-shape payload.
- **F-RES-018** Canonical declaration codec: *implemented*. Deterministic CBOR, byte-identical across Rust, TS and Python, gated by 26 golden vectors.
- **F-RES-019** Derive and pin glade ids: *designed-only*. `derive_glade_id(package_id, grip_key)` with a pinned `GladeIdManifest`; ids frozen once shared and renamed by alias record.
- **F-RES-020** Canonical parameter keys: *designed-only*. `canonical_key(param_shape_ir, params) -> BYTES`; today consumers key surfaces by private conventions (run id, conversation id, `<stream>/<file>`, `_bundle/`).
- **F-RES-021** Advertise sharable taps: *future*. Emit an `AdvertisementRecord` by grok enumeration.
- **F-RES-022** Resolve a declaration into share, key and capability: *partial*. Async `BindingResolver::resolve(BindRequest)` returns an exact `BoundBinding` or a typed `BindError`.
- **F-RES-023** Legacy declaration skeleton: *deprecated*. An early taut sketch of `BindingDecl` with string zone, domain and retention.
- **F-RES-024** Root declarations in a genesis: *designed-only*. A signed genesis holds trust anchors, allowed kinds and initial policy, so peers validate declarations without a central server.
- **F-RES-025** Declaration space and actions: *designed-only*. A replicated control space carries Definition, Instance and Claim records with the actions propose, accept, reject, supersede, revoke, claim, release, observe, delegate and expire.
- **F-RES-026** Declared instances: *designed-only*. Keep durable definitions separate from instances (durable, leased, ephemeral, completed-and-retained); validate creation (definition current, capability, policy, lifetime, retention, payload schema); track states through collection, with completion records.
- **F-RES-027** Validate declarations against genesis and policy: *designed-only*. Check each declaration against genesis, policy version, principal, capability proof, kind, workspace and expiry or revocation; reject well-formed but unauthorized ones.
- **F-RES-028** Self-provisioning transitions: *designed-only*. Validate policy, schema and trust updates under the previously accepted version; a peer that cannot understand a mandatory update fails closed or enters compatibility mode.
- **F-RES-029** Feature negotiation: *designed-only*. Advertise bootstrap and system feature sets; reject or quarantine declarations with unknown mandatory features and ignore unknown optional ones.
- **F-RES-030** Control-record envelope: *partial*. Carry id, kind, schema version, genesis, workspace and space refs, principal, capability and policy refs, timestamps, supersede and revoke refs, causal refs, payload hash and signature on every control record.
- **F-RES-031** Ordering scopes and cursors: *designed-only*. Order records only within declared scopes; append logs declare their cursor semantics; never infer cursors from delivery order.
- **F-RES-032** Source-kind semantics: *designed-only*. Define reduction, hydration, replay and invalidation per source kind: snapshot, stream, windowed-query, mutable-object.
- **F-RES-033** State classes: *designed-only*. Treat durable share state, source-interest state, source-derived projections and control state as separate classes with different semantics.
- **F-RES-034** Shared interest: *designed-only*. Represent interest in external data as shared state, reduce participant contributions deterministically, and define teardown and retention when interest is withdrawn.
- **F-RES-035** Declaration package format and compilation: *designed-only*. Define a canonical signed declaration envelope, schema language, DSL and package; parse, validate, resolve imports, check scale modes and infrastructure policy, produce canonical hashed records and sign them.
- **F-RES-036** Generate bindings: *partial*. Generate TS (build time) and Python (module load) bindings, provider stubs and client helpers with embedded package and definition hashes, and detect drift.
- **F-RES-037** Demand service definition: *designed-only*. Declare a versioned `DemandServiceDefinition`: match, program digest, sandbox, emits, and dedup, placement, recompute and teardown policy.
- **F-RES-038** Consistency profile binding: *partial*. Bind each resource to an engine, a payload/merge profile and an admission/receipt contract (strong or partition-available) under its authenticated identity; refuse unsupported or conflicting profiles; keep profile changes separate from edits.
- **F-RES-039** Independent CRDT resource instances: *partial*. Run each CRDT resource under its own canonical identity, history and policy, with no shared admission home.
- **F-RES-040** Resource creation root: *partial*. Create a fresh incarnation from a signed creation intent and descriptor binding declaration, schema, profiles and bounds, as owned values for instance, descriptor, identity binding and limits.
- **F-RES-041** Share creation: *designed-only*. Mint a share with its commons and policy binding through an authority exchange.
- **F-RES-042** Dynamic resource-to-group mapping: *designed-only*. Map resources to consensus groups by an authenticated retained mapping, resolving concurrent creates by ordered Create.
- **F-RES-043** Share container and definition sharing: *future*. Decide whether a share spans one or several GraphSpaces, and how application definitions are stored, versioned and shared.
- **F-RES-044** Scale-mode declarations: *designed-only*. Declare the scale modes a package supports, so infrastructure can reject incompatible packages.
- **F-RES-045** Source handle binding: *designed-only*. Return a stable handle when a source is created, so its live channel, log and materialized views bind to it.

## Client API (CLI, 25)

- **F-CLI-001** Client session handshake: *implemented*. Open a client session with `Hello{session, protocol, principal, capability, heads}` and receive `Welcome`; the session then carries subscribe, append and exchange.
- **F-CLI-002** Subscribe to a zone: *implemented*. Subscribe to `(share, glade_id, key)`: ack `Heads` per origin (R5), then the gap, then live ops. A refusal is an empty ack plus `Error` (R6). A late joiner replays the full history.
- **F-CLI-003** Release interest (Unsubscribe): *partial*. Tell the node to stop routing one zone to this session.
- **F-CLI-004** Append ops and learn each op's fate: *implemented*. Mint an op on the own chain and send `Ops`. The node answers each op in order with `Error{corr = op hash}`: Ok, Retention, Equivocation, Protocol, Unauthorized or UnknownShare. Clients offer fire-and-forget or an awaited outcome (Accepted, Retained, NotPlaced, Refused, Unknown).
- **F-CLI-005** Honest receipts and read labels: *designed-only*. Tell the client what each acceptance survives: memory, process restart or durable quorum. Label reads as local or current, with frontier, cut, quorum rule and persistence promise.
- **F-CLI-006** Directed exchange call: *implemented*. Send `ExchangeReq{share, glade_id, corr, payload}` and receive the matching `ExchangeRes` as data. The answer comes from the attached provider (locally or through the claim holder), an echo, or `ok:false`. The draft adds attempt identity, outcome lookup and an honest Unknown.
- **F-CLI-007** Request intent and attempts as records: *designed-only*. Write an immutable `RequestIntent` (operation, target, input, reply_to, requester, ttl) into a share the provider can see. Retry with a new, superseding `RequestAttempt`; the request's identity never changes.
- **F-CLI-008** Requester observation and attempt retention: *designed-only*. Record what the requester definitely saw (generation, seq). Confirm response observation, retain attempts and collect diagnostics under retention.
- **F-CLI-009** Observe inbound ops, refusals and zone liveness: *implemented*. Fan out inbound ops, op refusals, unplaced ops, zone refusals, drops and exchange requests to many listeners. Report whether an acked zone is still live.
- **F-CLI-010** Possession-challenged local append (independent): *partial*. The client sends a writer-signed request, receives a node-signed challenge, answers it, sends an unsealed Candidate bundle and receives the Accepted bundle.
- **F-CLI-011** Resolve a declared binding: *partial*. Resolve a declaration to a source or provider: an exact share, key and capability, or a typed error.
- **F-CLI-012** Mount a binding onto a Glade destination (glial): *implemented*. A glial mount whose config carries a `GladeDestination` attaches once, then hydrates, subscribes and backfills. Several instances of one decl may be live; domain hints should resolve to concrete shares.
- **F-CLI-013** Write through a Glade destination and act on refusals (glial): *implemented*. Preflight SWMR or CRDT, append through the session, publish on the bus and fold locally. A binder-owned session should drop, retry or surface refused and unplaced ops.
- **F-CLI-014** Bind tap values to Glade surfaces: *partial*. Capture and apply a tap's shared value. Deliver refresh and delta `ChangeEvent`s to taps as identity deltas that tolerate reordering and conflate.
- **F-CLI-015** Advertise shareable taps: *implemented*. List the taps that declare a share so a binder can walk them; represent grip share advertisements and separate session-local from shared inputs.
- **F-CLI-016** Resume and ship a local-first client's writes: *partial: chain resume implemented*. Keep the client replica locally and resume the own chain after a reload. Hold authenticated pending intents, ship locally minted ops and recover their outcome after reconnect. Glade stays optional.
- **F-CLI-017** Mock-to-real provider promotion: *partial*. Switch a tap from a mock to a Glade-backed provider without rewriting the UI, and run fake sources locally.
- **F-CLI-018** Declaration vocabulary for client stacks: *implemented*. Ship types-only TS, Rust and Python renderings of glade-decl, each pinning `CONTRACT_VERSION`.
- **F-CLI-019** Generated typed exchange client: *designed-only*. Call declared exchanges through generated typed helpers (`glade.exchange(Def).request`).
- **F-CLI-020** Link capture and restore: *designed-only*. Capture mounted portable refs and local atom values into a content-addressed `LinkRecord`, rejecting private refs; restore by mounting.
- **F-CLI-021** Attributed agent participation: *designed-only*. Admit an agent through the same protocol door as a headless session, with delegated capabilities and `(principal, on_behalf_of)` attribution. It proposes an action, optionally waits for approval, acts and records an audit entry.
- **F-CLI-022** Discover application declarations: *designed-only*. Read the available bundles, facets, templates, provider capabilities and policy from the system declaration space.
- **F-CLI-023** Render principal identity: *designed-only*. Show principals as `name·fp6`; viewer-local petnames override self-asserted names.
- **F-CLI-024** Aggregate interest: *future*. Combine several sessions' interests into one effective interest specification.
- **F-CLI-025** Source handles: *future*. A canonical handle that binds a source instance to its commands, channels, logs, views, cursors, provider and owner term.

## Serving and suppliers (SRV, 29)

- **F-SRV-001** Attach a provider to a declared surface: *implemented*. A supplier session sends Hello, then Subscribes a declared surface. On a value/log surface it is the claim-holding authority; on an exchange surface it becomes THE provider for `(share, glade_id)`. The ruled design checks a grant, never replaces an attachment implicitly, and advances a monotonic epoch on handoff.
- **F-SRV-002** Route calls to the attached provider, failure as data: *implemented*. Hand each call to the provider under a node-minted correlation and relay `ExchangeRes` 1:1, bounding each call. Answer no-provider, timeout, absent claim and malformed input as typed data, and answer pending callers when the provider leaves.
- **F-SRV-003** Serve a declared exchange through the supplier kit: *partial*. The kit subscribes the surface to become its provider, runs a handler per request and answers failure as data. The design calls for one shared kit with typed response wrappers, fail-closed decode, an events log and a closing result.
- **F-SRV-004** Serve value/log surfaces by publishing ops: *implemented*. As claim holder, append ops into a surface's streams, where they fold and replicate to subscribers. Consumers publish whole documents or `{path, digest, bytes}` pointers.
- **F-SRV-005** Stream long operations to a run-keyed log with a closing result: *implemented*. Answer a streamed request at once with `{run_id, done:false}`, append event records keyed by run or conversation, and close with a final result record that survives a provider restart.
- **F-SRV-006** Supplier reattach after a drop: *partial*. On disconnect the node drops the provider entry and the claim lapses. The supplier backs off (250 ms doubling to 10 s), sends Hello again, reconnects and re-subscribes every serving.
- **F-SRV-007** Detach and shut down a supplier: *implemented*. Stop reattaching and close or unhook servings. On SIGTERM or SIGINT a supplier calls `detach_all`, ends its host process trees and exits.
- **F-SRV-008** Decide whether a glade id is a declared exchange: *implemented*. A glade id is an exchange surface if any `ServiceDefinition` names it or a live exchange-shaped binding exists. Then subscribes attach providers and calls route to the holder; otherwise calls are echoed.
- **F-SRV-009** Forward an exchange to the claim holder: *implemented*. A call on a share held elsewhere goes on its own conversation to the holder, which answers through a synthetic session; the result is relayed back.
- **F-SRV-010** Forward subscriptions to the claim holder: *implemented*. Forward a keyed subscribe, with local heads, to the holder and relay its ops back.
- **F-SRV-011** Echo provider: *partial*. Echo undeclared exchanges and all channel frames back to the caller.
- **F-SRV-012** Serve history to an authorized peer (independent): *implemented*. Send each peer-requested bundle from own history: native records plus proven retained peer originals.
- **F-SRV-013** Deliver large objects outside surfaces: *partial: only a consumer side-channel exists*. Fetch content by `BlobRef` through a declared exchange that re-authorizes at delivery and dedupes by hash. Today large values travel as pointers to an HTTP path instead.
- **F-SRV-014** Provider placement records: *designed-only*. Declare provider definitions, leased provider instances and capability-checked provider claims that follow from allocations. Notify a provider only of instances it can derive. Covers groups, affinity, failover and migration.
- **F-SRV-015** Publish exchange progress and results: *designed-only*. Publish `ProviderProgress` and `PublicationRecord`, keyed by attempt, owner term, generation and seq.
- **F-SRV-016** Progressive projection envelope: *designed-only*. Publish a runtime-neutral progressive projection with generation boundaries and explicit loading, partial, stale, complete and error states. Derived outputs track pending, ready, stale, absent, denied and error per generation, and revalidate before delivery.
- **F-SRV-017** Demand-instantiated services: *designed-only*. On an authorized routing miss, match a definition and spawn one instance per compute key; refcount viewers and tear down after a grace period at zero interest.
- **F-SRV-018** Sandboxed service execution: *designed-only*. Run a service program with declared read-only inputs and no ambient filesystem, network, clock, randomness, environment or child processes; resources are bounded and errors typed.
- **F-SRV-019** Path-free requests: *designed-only*. Resolve a stable workspace id to a root server-side, normalise every path through safe-open, and fail closed on a mismatched root.
- **F-SRV-020** Compare-and-replace write: *designed-only*. Apply coarse writes only against an expected base revision and lock, returning conflicts explicitly.
- **F-SRV-021** Live-edit marker: *designed-only*. Mark live editing sessions; consumers read the last saved revision unless they ask for the live generation.
- **F-SRV-022** Terminal session broker: *designed-only*. Open or attach to a terminal by an unguessable session id. Output goes down the live channel and into a scrollback log with cursors and ordering. Adapters carry legacy snapshots and requests into target flows.
- **F-SRV-023** Chat groups: *partial*. Post attributed lines to a group log. Groups are shares declared through home `dir.bindings`; edits are signed tombstone or supersede records.
- **F-SRV-024** Quota-admitted creation: *designed-only*. Admit and create atomically under an immutable, composition-pinned quota record, for example 50 groups per principal.
- **F-SRV-025** gwz supplier surface grain: *implemented*. Derive one supplier surface per (method, capability class) from a protocol IR, with closed op enums, in place of the multiplexed `{verb,args}` allow-list exchange.
- **F-SRV-026** Razel surfaces: *future*. Expose razel build and events as supplier surfaces.
- **F-SRV-027** External connectors: *future*. Represent CRM, messaging and similar systems as providers with source-backed content and bounded exchanges.
- **F-SRV-028** Commit and publication recovery: *future*. Recover publication after a source commit without repeating its effects.
- **F-SRV-029** Source versus replica adaptation: *future*. Keep source operations and replica ingest separate; ingest never implies writeback to the source.

## Lifecycle and ops (OPS, 30)

- **F-OPS-001** Parse invocation and configuration at entry: *implemented*. Read arguments and environment once, validate them into a node profile, and dispatch a serve form or a one-shot command. The design calls for a declared `NodeConfiguration` with no ambient vendor defaults.
- **F-OPS-002** Launch profiles and instance naming: *implemented*. Launch the one node binary as profile local, peer or server; `--name` and `GLADE_HOME` resolve `<home>/sys/<name>` under the name rule.
- **F-OPS-003** Start a node instance (composition root): *implemented, duplicated*. Load app files, boot, register apps, open the store, adopt, bind iroh, enable the mesh, dial peers, serve workspaces, bind the client listener and print `listening <port>`.
- **F-OPS-004** Own spawned work and stop in order: *partial: implemented in the assembled root and the independent exchange service*. Route every spawned task to an owner; at stop, close admission, cancel and join, release in reverse order and report a truthful outcome.
- **F-OPS-005** Assemble components by dependency injection: *partial*. Build the node assembly with Shaku, confined to NodeAssembly. Production resolves only `Config` and `Directory`; the independent path builds `GenuineEvidence` and `DiskHost`.
- **F-OPS-006** Boot an instance by verifying before use: *implemented*. Open the instance in class order: name check, lock, keys, records set-aside and verify-as-ingest, overlay, presence, endpoint binding, one save. The design starts from a minimal bootstrap kernel that loads genesis and enters the system declaration space.
- **F-OPS-007** Migrate durable record formats: *implemented*. Set aside unsigned pre-4.1b records and unverifiable `home` journals, and refuse unknown formats. Changed semantics become a v2 kind beside v1; v1 is never reinterpreted.
- **F-OPS-008** Seal a legacy store root: *implemented*. Guard store opens and appends with `legacy-store.lock`. A durable `legacy-store.sealed` marker refuses all later replay and writes.
- **F-OPS-009** Migrate and activate a protected store: *designed-only*. Reconcile legacy copies, verify a baseline cut, exclude every old writer and binary, and keep a rollback fence.
- **F-OPS-010** Decode dry run: *implemented*. `decode-dry-run DIR...` decodes every op and `home` record with the fail-closed codec and reports refusals, writing nothing.
- **F-OPS-011** Start the independent replica service: *partial*. `--independent-config` runs the plan on the independent stack. It opens or provisions the disk session, requires a Validated load, replays the inbox before serving, accepts clients under a deadline and dials fixed peers.
- **F-OPS-012** Provision an independent replica: *partial*. Decode the closed 12-field provisioning file (request, policy, certificates, seeds, roots, time, peers, bounds), and provision fresh data and floor roots, keys and descriptors.
- **F-OPS-013** Genesis of a fresh independent replica: *implemented*. Require this node to be an allowed admitting node, then write the empty kernel state and a floor at lease 1.
- **F-OPS-014** Close an independent replica: *implemented*. Refuse to close while any permit, parked settlement, marker, pending intent, Active guard, query, plan or non-terminal attempt remains.
- **F-OPS-015** Replica lifetime budgets: *partial*. Keep guard history, inbox items and bytes, obligations and sessions finite. Exhaustion refuses, and nothing is compacted.
- **F-OPS-016** Wall-clock port: *implemented*. Provide one injected epoch-millisecond source.
- **F-OPS-017** Execute discovery effects at least once: *implemented*. Execute each outbox effect independently, acknowledge each success durably and keep failures replayable.
- **F-OPS-018** Schedule discovery wall-clock timers: *implemented*. Turn a wall-time target into a monotonic deadline; refuse scheduling while the clock is uncertain.
- **F-OPS-019** Preload and register app files at boot: *implemented, duplicated*. Read every `--app` file, refuse two that name one app, and add cross-file warnings. Register each under the node id, persist, and print a summary. A refused start writes nothing.
- **F-OPS-020** Version the declaration language: *partial*. Load v0 app files with warnings; warn on v1 and refuse after a scheduled flip. The design versions policies, schemas, content models, exchanges, facets and bundles with compatibility, migration and rollback rules.
- **F-OPS-021** Evolve the wire compatibly: *partial*. Add enum values and fields additively, handle unknown tags and carry a protocol version.
- **F-OPS-022** Release and publish packages: *partial*. Publish a package once its contract stops moving, with immutable tags and a smoke-installed consumer; publish nothing before an end-to-end app exists.
- **F-OPS-023** Package and distribute declarations: *partial*. Pass app files to the node by `--app` path. The design compiles, validates, plans, estimates, signs and generates declaration packages.
- **F-OPS-024** Environment overlays: *designed-only*. Apply swappable overlays for admission, ingress listeners, TLS references and join routing, and validate infrastructure policy, without changing app semantics.
- **F-OPS-025** Scale-mode topology: *designed-only*. Run every plane in one process (mode 0) or split the trust, semantic-control, operational-control and data planes, without changing semantics.
- **F-OPS-026** Service and deployment declarations: *designed-only*. Declare `ServiceDefinition`s and versioned `DeploymentPlan`s covering instance counts, rollout, drain, rollback, placement and affinity.
- **F-OPS-027** Supervise node and supplier processes on a host: *partial: consumer-side only*. Spawn the node with a cleared environment, wait for `listening <port>`, spawn suppliers, treat node exit as fatal and stop everything on a signal. The design calls for a node agent that publishes claims, capacity and health, runs allocated processes and withdraws leases on shutdown.
- **F-OPS-028** Configure a supplier's node and surface ids: *implemented*. Take the node URL and every surface id from flags whose defaults mirror the app files.
- **F-OPS-029** Start the demo's Glade sync: *partial*. Connect, send Hello, subscribe every manifest surface and chat group, re-ship `session.dump()` and mark the status live.
- **F-OPS-030** Enroll, migrate and activate clients for independent resources (IC-4): *future*. Client and glial durable intent, compatibility rollout, enrollment, migration, activation and readiness for the independent stack.

## Observability (OBS, 12)

- **F-OBS-001** Operator status lines: *implemented*. Print start and run lines on stdout and stderr: instance, node, leases, app registered, peer, link, workspace, listening and checkpoint; for the independent stack, ready, local receive, committed and exchanged.
- **F-OBS-002** Report refusals and warnings as text: *implemented*. Report refused peers, deferred or refused `home` chains, gap pulls, over-limit ops, a missing recovery key, a discarded `local.json` and app-file warnings with line numbers. Hosts forward child logs with prefixes.
- **F-OBS-003** Structured diagnostics: *partial: typed discovery verdicts exist but are never emitted*. Emit diagnostics with source plane, kind, certainty and a hard, soft or ambiguous class, keeping uncertainty rather than collapsing it. Includes typed ingest verdicts and replay of node traces.
- **F-OBS-004** Client-side refusal reporting: *implemented*. Tell listeners of refused ops, unplaced ops and zone refusals, warning on the console when nobody listens. Suppliers print chain, seq, code and message.
- **F-OBS-005** Connection status for the app: *partial*. Expose connecting, live or offline to UI listeners.
- **F-OBS-006** Link path and relay notes: *implemented*. Poll each link's selected path every 250 ms and watch home-relay states through `LinkNotes`.
- **F-OBS-007** Report replica completeness: *partial*. Combine the kernel read cut with guards, loss and obligations into `complete_local`, and report it with the outstanding obligations rather than a kernel-only flag.
- **F-OBS-008** Node and system status surfaces: *designed-only*. Publish a redacted `node.status` (interest, owner, term, generation, rejoin, lag, pending versus confirmed, transport metrics, path events), plus discovery routing-table and claim-health views, as ordinary bindings.
- **F-OBS-009** Liveness and readiness: *designed-only*. Keep node liveness, process liveness, provider readiness and health, route health and workload health separate, using leases and samples.
- **F-OBS-010** Cost bounds: *designed-only*. Bound or control projection size, replay cost and upstream subscription cardinality.
- **F-OBS-011** Audit to declarations: *designed-only*. Trace every runtime execution and hot-path structure back to the declarations and decision records that caused it.
- **F-OBS-012** Provider status and metrics surfaces (glial): *implemented*. A single-writer `atom.oracle/v1` status and a bounded `stream.oracle/v1` metrics surface, with loss and reconnect.

## Admin and control plane (ADM, 14)

- **F-ADM-001** Create a workspace: *implemented*. The reserved `workspace.create` exchange writes the entry and claim at the target, forwards if the target is linked, and otherwise refuses as data. The design is a durable ceremony (intent, materialized, registered, claimed, complete) that recovers forward-only from home-share logs.
- **F-ADM-002** Run workspace commands from a client (demo): *partial*. Send a gwz verb as a JSON exchange, then subscribe to and mount the run-keyed `gwz.output` log.
- **F-ADM-003** Management as ordinary bindings: *designed-only*. Ship `glade-sys.glade`, declaring bindings over the system shares (`dir.*`, `node.status`, claims) and the admin and lifecycle verbs. Operators read by subscribing, write by appending and act through admin verbs; there is no privileged plane.
- **F-ADM-004** Add declarations and suppliers to a running node: *future*. An authorized session appends `BindingDecl` and grant records at runtime and launches a supplier live, gated and attributed. This includes an operator directing an AI through a console.
- **F-ADM-005** Control-plane record families and partitioning: *designed-only*. Model the control plane as desired records, leased observed records and decision records carrying controller, partition, term, epoch, policy version and source hashes; partition controllers with split-brain rules.
- **F-ADM-006** Admission: *designed-only*. Accept or reject packages, deployments, sessions and provider claims on trust, namespace, quota and infrastructure policy.
- **F-ADM-007** Placement and allocation: *designed-only*. Choose eligible nodes and publish `ServiceAllocation`, `SessionAssignment` and `ResourceAssignment`.
- **F-ADM-008** Session affinity and work assignment: *designed-only*. Declare session affinity (cache versus correctness), assignment policy and work assignments to provider instances or groups.
- **F-ADM-009** Route publication: *designed-only*. Publish and withdraw expiring routing publications and resource routes derived from assignments and claims.
- **F-ADM-010** Rollout, drain and rollback: *designed-only*. Run canaries, rolling updates, drains and rollbacks from versioned plans and intents.
- **F-ADM-011** Fleet and quota control: *designed-only*. Grow and shrink node pools, account tenant, user and package quotas, and have nodes enforce hard resource limits.
- **F-ADM-012** Compiled derived indexes: *designed-only*. Maintain hot-path route, assignment and capability indexes derived from declarations, invalidated when they change.
- **F-ADM-013** Console projections: *designed-only*. Build console read surfaces (inventory, controllers, nodes, deployments, allocations, claims, routes, leases, health, decisions, quota), each referring back to its source records.
- **F-ADM-014** Operator intents: *designed-only*. Publish capability-checked, auditable intents (reconcile, drain, rollback, scale, route refresh, acknowledge diagnostic) instead of mutating state directly.

## Dev tooling (DEV, 18)

- **F-DEV-001** Architecture and boundary gates: *implemented*. Check library classification, declared dependency edges, named traits, conformance targets and source boundaries per workspace.
- **F-DEV-002** Process-global ratchet: *implemented*. Reject statics with interior mutability, thread-locals, ambient environment reads, process hooks and environment-inheriting spawns, against an allowlist that may only shrink.
- **F-DEV-003** Cross-language conformance vectors: *implemented*. Golden vectors for canonical encoding, op hash, folds, signatures, tamper rejection and declaration encodings, reproduced byte for byte in each language.
- **F-DEV-004** Contract conformance kits: *implemented*. Feature-gated conformance suites for each contract, plus a bounded development storage-attempt host.
- **F-DEV-005** In-memory test compositions: *implemented*. An in-memory record host (`Records::in_memory`, `MemStore`), a construction observer, compile_fail doctests for missing, cyclic and ambiguous bindings, and port conformance suites.
- **F-DEV-006** Boot a real node for integration tests: *implemented, duplicated*. Build or spawn the glade-node binary under a temporary `GLADE_HOME` and `HOME`, in legacy or app form, away from the desk ports, and drive clients over WebSocket.
- **F-DEV-007** Two-node in-memory harness: *implemented*. An in-memory link pair, `mesh::testing::meshed` and `on_carrier`, `claims::testing` fold changes, and the mesh suites.
- **F-DEV-008** Probe a node as a requester: *implemented*. Drive a client session from a line protocol (subscribe, append, resend-last, log, reconnect, quit), or from tests that act as the desk.
- **F-DEV-009** Run the demo: *partial*. Build grip-core and the node, start the node and vite, and refuse to start on a foreign port holder.
- **F-DEV-010** Regenerate code from taut IR: *implemented*. Regenerate the node's sysdata, wire-rs and the glade-decl renderings from their taut IR.
- **F-DEV-011** Gate the declaration contract: *implemented*. `build.py --check` covers the IR, corpus, renderings, mirror page and pins. Each rendering's `CONTRACT_VERSION` must equal the last contract commit, and `--compat` proves v1 is a byte superset of v0.
- **F-DEV-012** Deterministic simulation: *implemented*. Run typed, seeded scenarios as data under virtual time, with link faults, clock drift, restarts, an invariant oracle and quiescence detection.
- **F-DEV-013** Crash-cut and process-kill witnesses: *implemented*. Typed cut points for floor, slot and pair writes plus an observer hook; kill owned workers at exact cuts and compare fresh recovery with originals.
- **F-DEV-014** Slice-profile and interop pins: *implemented*. Pin first-slice profile statements with tests that must reject deliberately wrong fixtures, including tests that node ops and home records cannot be discovery records.
- **F-DEV-015** Executable protocol model: *implemented*. Authored traces over named protocol states, with invariants INV-1..7 on routing and authorization structure, checked by vitest; no runtime link to Glade.
- **F-DEV-016** Malformed-input corpus: *designed-only Glade-wide*. Fuzz and property-test the decoders to show no panic and no partial fold, against both the Rust and TS codecs.
- **F-DEV-017** Text admission trace: *implemented*. An example that drives the admission core over the released text rows.
- **F-DEV-018** Developer golden path and local dev server: *designed-only*. A GripLab slice from a mock tap to a provider-backed tap with console visibility, on a local dev server with in-memory or file-backed records, mock taps and a console.
