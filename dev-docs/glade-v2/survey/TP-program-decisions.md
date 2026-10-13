# TP survey: top-down functions from program, decision and project documents

Survey prefix **TP**. Read-only survey of `glade-wz/dev-docs` program, decision and
project documents, with `proofs/raft-adoption` and `proofs/raft-carrier-comparison` read
as evidence of what was prototyped. No code, build, test or git/gwz state was changed.

Sources read in full: `DecisionLog.md` (GDL-001..063), `GladeDecisionIndex.md`,
`GladeDecisionGraph.md`, `GladeProblemInventory.md`, `EstateVision.md`,
`GladeArchitectureDiscussion.md`, `GladePackageArchitecture.md`,
`LibraryBoundaryAndTestingPolicy.md`, `PackageExtractionPlan.md`,
`Rust Async Lifecycle Orchestration.md`, `GladeBuyBuildMatrix.md`, the nine Raft
documents named in the brief, `GladeIndependentCrdtProductionIntegrationDesign.md`
(functions only), `GladeAuthorizationProject.md`, `KeyManagementProject.md`,
`GladeReplicaRecoveryProject.md`, `GladeEvidenceProviderClassification.md` and
`GladeIndependentCrdtProductionIntegrationPlan.md`. For the status of IC-3 code, the
ledger `GladeIndependentCrdtProductionIntegration-ReviewCycle.md` was consulted
(sections "Combined B accepted", "Aggregate review at the frozen tuple", "Round 1
chunk 1 landed").

Conventions used in this file:
- **Status describes Glade, not the proofs.** A function that only the private
  `proofs/raft-*` workspaces execute is `designed-only`, marked "proof:" in Notes.
  These workspaces sit outside production dependency paths (`GladeRaftQualificationPlan.md`
  §1; `GladeRaftCarrierComparisonContract.md` §8).
- `partial` or `implemented` is used only where a surveyed document records Glade code.
  For IC-3, Component B was accepted ("genuine authentication and bounded Unix
  LocalProcessRestart persistence only"). Component C was implemented and frozen, but the
  aggregate review is NO-GO with findings R2, R3 and R5 open. Source: ReviewCycle
  "Combined B accepted" and "Round 1 chunk 1 landed; owner rulings D6–D7".
- **Where** names files relative to `glade-wz/dev-docs/`. Requirement IDs (RA-, RP-,
  QC-, QM-, QS-, BC-, B0-, LS-, BG-, IC3-, KM-, GRR-, AUTH-P-, LBT-, GPI-, GAD-, R/Q/D
  matrix rows) name their own document.
- The **Lifecycle / async** column states the designed obligation. It says "unknown"
  where the documents are silent.

## 1. identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-001 | First authenticated contact | Admit a new device or account through an independently obtained trust anchor or authenticated invitation, not an existing directory | client (new device) | future | GladeProblemInventory.md GPI-01; GladeBuyBuildMatrix.md R4 (LEAN); DecisionLog.md GDL-013 (open) | genesis bundle, device-cert grant (unbuilt) | unknown | iroh-tickets fit only as an untrusted out-of-band carrier; "nothing exists for trust" (R4) |
| TP-002 | Genesis authority | Decide who may create, update, rotate or revoke genesis bundles for an environment or workspace | owner, operator | future | DecisionLog.md GDL-008 (open) | genesis bundles | unknown | Overlaps TP-047 (custody lane) and TP-097 (Raft genesis) |
| TP-003 | Peer node authentication | Mutually authenticate node connections by endpoint key (raw-public-key TLS) plus a signed HELLO | peer (connect) | implemented | GladeBuyBuildMatrix.md D-02, R1; GladeIndependentCrdtProductionIntegrationDesign.md §2 (peer.rs, iroh_carrier.rs) | configured node key | async, per connection | HELLO authenticates the forwarding node, not the original requester (GladeRaftProductionIntegrationPlan.md "Source-audit conclusions"); peer protocol4 has no capability negotiation (IC-3 design §2) |
| TP-004 | Transport-key to node binding | Record under the node's own chain which iroh endpoint key is that Glade node's transport | node (startup), peer (lookup) | future | GladeDecisionIndex.md transport_key_binding (Q3, lean binding_record); GladeBuyBuildMatrix.md R1, R3 | binding record (new kind) | unknown | Waits on key_custody (Q11); blocks dissemination and relay posture (GladeDecisionGraph.md §2) |
| TP-005 | User/device session authentication | Authenticate key-signed user/device sessions with device certificates validated to the user root | client | designed-only | GladeRaftProductionProfileDecisions.md "Authority and login"; GladeBuyBuildMatrix.md R13 | device certs, user root | unknown | Client Hello principal is development input today (GladeRaftProductionIntegrationPlan.md source audit) |
| TP-006 | Authn-method policy as user data | Keep acceptable authentication methods, and attenuation of operator-vouched sessions, as the user's replicated data | owner (user) | designed-only | DecisionLog.md GDL-033 (ratified) | user policy records | n/a | Not operator config; borrowed-browser sessions need it before protected paths (GladeRaftProductionProfileDecisions.md "What each alternative changes") |
| TP-007 | Node trust as operator relation | Chain node keys to operator principals; placement is a granted verb (`replica.hold`, `session.host`) | operator | designed-only | DecisionLog.md GDL-031 (ratified); GladeBuyBuildMatrix.md D-09 | grant records | n/a | Demonstrated only in ggg-viz scenarios (GDL-031) |
| TP-008 | Writer-origin certification | Root signs a certificate binding a fresh canonical origin/epoch, writer key, original requester and resource; origin reuse refuses | owner/root via provisioner | partial | GladeIndependentCrdtProductionIntegrationDesign.md §3.3, IC3-AUTH-001 | certificate registry in node profile | sync, at provision | Direct-root profile only; delegated ancestry refuses (IC-3 design §3.3) |
| TP-009 | Local writer possession challenge | Prove certified writer possession with a fresh, single-use signed challenge bound to node, resource, requester, op and session | client (local ingress) | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-AUTH-002; GladeEvidenceProviderClassification.md table (issue_challenge, authenticate) | session/challenge custody in Records image | sync; nonce consumed once | Consults authority and moves custody, so it sits inside the GRR-001 barrier scope (GladeEvidenceProviderClassification.md §Consequences 2) |
| TP-010 | Signatures and canonical bytes | Sign and verify ops, grants, descriptors and checkpoints with strict Ed25519 over domain-separated canonical bytes | internal | implemented | GladeBuyBuildMatrix.md R11; GladeIndependentCrdtProductionIntegrationDesign.md §2 (signing.rs sign_in/verify_in), IC3-AUTH-001 | none | sync | SignerPort has only three legacy purposes (IC-3 design §2); browser Web Crypto is async-only (R11) |
| TP-011 | External identity adapters | Accept OIDC, Kerberos/LDAP or SPIFFE assertions at the edge behind a trust-provider interface | client (edge) | future | GladeDecisionIndex.md identity_adapters (Q7, lean none_in_v1); GladeArchitectureDiscussion.md GAD-03 | none | unknown | The trust provider answers only "is this assertion real" (DecisionIndex identity_adapters) |
| TP-012 | Private `self` derivation | Derive private scope from the authenticated requester at every serving or forwarding hop, never from caller-supplied text | internal (each hop) | designed-only | GladeRaftAdoptionContract.md RA-006; GladeRaftBootstrapGrowthDesign.md §2; GladeIndependentCrdtProductionIntegrationDesign.md IC3-AUTH-002 | none | sync | IC-3 applies it on its own route only |

## 2. authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-020 | Grant-fold permission check | Give one pure `check()` verdict over grant/revocation records (revocation wins), identical in Rust, TS and Python | internal | designed-only | GladeDecisionIndex.md grants_as_data (Decided); GladeBuyBuildMatrix.md D-08, R12 | grant/revocation records in the share | sync, pure | Node enforcement absent: "stage-1 allow-all" (EstateVision.md §4 T1); "nothing in the node checks a grant before serving a share" (DecisionIndex metadata_exposure, 2026-09-21) |
| TP-021 | Serve-hop disclosure check | Check locally known disclosure policy before serving any read, retry outcome or history, and state the unseen-revocation limit | peer, client | designed-only | GladeRaftAdoptionContract.md RA-006, RA-007; GladeRaftProductionProfileDecisions.md "Reads"; GladeProblemInventory.md GPI-08 | policy fold | sync per request | IC-3 checks scoped replica.hold before inventory (IC3-SYNC-001) |
| TP-022 | Current local-append authorization | Verify a local append against current policy/time and session custody, then seal the original admission | client via node | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-AUTH-003, IC3-AUTH-004; GladeEvidenceProviderClassification.md (Verify Local, Seal rows) | observed policy/time floors, sessions, sealable custody (Records image and floor) | sync; durable observation barrier before provider call | `GenuineEvidence` is concrete and coupled to Records (GladeAuthorizationProject.md "Current code structure"); an interrupted marker refuses reopen (GRR-001) |
| TP-023 | Historical evidence verification | Verify peer-received evidence against its original admission, policy and cut, with no retroactive denial from today's revocation | peer | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-AUTH-005; GladeEvidenceProviderClassification.md (Verify Historical: pure) | none (pure) | sync, pure | Owner ruling D6: barrier to be skipped with a purity test (ReviewCycle "D6–D7"); first extraction candidate (Classification §Consequences 3) |
| TP-024 | Replaceable authorization provider | Return Allowed/Denied/Unavailable for an authenticated subject, canonical resource/action and request context, with validity/proof | internal (Glade adapter) | future | GladeAuthorizationProject.md "Responsibility boundary", "Concepts, API"; DecisionLog.md GDL-060, GDL-062; AUTH-P-001..003 | provider state (custody placement open) | proposed deterministic state machine emitting effects | GDL-062 tranche: behaviour-preserving adapters before mainline resumes; no signatures selected |
| TP-025 | Grant issuance | Owner signs and appends a scoped grant to the resource share's policy binding; replicas derive the policy fold | owner | designed-only | GladeAuthorizationProject.md "Owner direction: peer ownership and renewable external access"; GladeArchitectureDiscussion.md GAD-03; GladeBuyBuildMatrix.md R12 | policy binding records | unknown | Grant-write acknowledgement and failure domain unspecified (AuthorizationProject same section) |
| TP-026 | Authoritative revocation | Order revocation against issuance at one logical decision point, so no replica renews after an acknowledged revocation | owner, authority | future | GladeAuthorizationProject.md "Owner requirement: one authoritative revocation/renewal decision"; GRR-010 | authority policy state | unknown | Named a consensus-controlled-resource candidate for Raft; topology unselected |
| TP-027 | Permission lease issue and renewal | Issue and renew expiring permissions (issuer, principal/key, scope, actions, policy version, not-before, absolute expiry) after a current policy check | authority (on request) | future | GladeAuthorizationProject.md "Authority expiry and renewal work item"; GRR-009 | issued leases, policy version | unknown; restart must not renew or restart a countdown | Durations and skew unselected; OS time for coarse dev expiry (AuthorizationProject "Owner-selected starting clock approach") |
| TP-028 | Offline permit time check | Admit only when the whole trusted clock-uncertainty interval fits the permit's window and sequence range | internal (admission) | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-AUTH-003 | policy/time floors | sync; injected clock | The dev source returns a configured fixed trusted cut (GladeAuthorizationProject.md table, node.rs) |
| TP-029 | Missed-revocation freshness profile | Declare per resource/action a bounded offline window, a fresh-authority requirement or a delayed-revocation profile | owner | future | GladeAuthorizationProject.md GRR-008; DecisionLog.md GDL-059, GDL-009 | n/a | n/a | RA-006 also demands an "honest freshness boundary" |
| TP-030 | Capability proof encoding | Encode a presented capability on the wire (lean: chain of signed taut grants that only narrow) | client, peer | future | GladeDecisionIndex.md proof_family (Q6, lean taut_grants); GladeBuyBuildMatrix.md R12 | none | n/a | Waits on key_custody (Q11) |
| TP-031 | Distinct host, voter and requester rights | Authorize hosting, voting and requester verbs separately; a majority cannot mint root, admin or requester rights | owner, operator | designed-only | GladeRaftAdoptionContract.md RA-006; GladeRaftBootstrapGrowthDesign.md BG-005 | grants | n/a | — |
| TP-032 | Ordered governance frontier | Validate signed governance and order it with protected commands through one identified evidence frontier | internal | designed-only | GladeRaftAdoptionContract.md RA-006; GladeRaftProductionProfileDecisions.md "Authorization and ordering"; GladeRaftProductionIntegrationPlan.md Q4-C | ordered log | sync inside apply | proof: fixture policy values only (GladeRaftQualificationPlan.md §2) |
| TP-033 | Creation-rooted administration | Creation mints the root; admin revocation follows ancestry; governance and access are split | owner | designed-only | DecisionLog.md GDL-034 (ratified) | grant records | n/a | — |
| TP-034 | Delegated references | Represent, narrow and revoke agent-visible references without exposing private session state | client (agent) | future | DecisionLog.md GDL-004 (open) | unknown | unknown | Relevant to AI participants (EstateVision.md §4 T2) |
| TP-035 | Provisioning authority | Decide which principals may define or deploy services, publish routes, assign sessions and grant provider capabilities | owner, operator | future | DecisionLog.md GDL-016 (open) | grants | unknown | — |
| TP-036 | Cryptographic issuance quorum | Choose between a single post-commit signature, independent signatures with a receiver quorum, and threshold signing | authority | future | GladeAuthorizationProject.md "Open decision: protocol quorum versus cryptographic quorum" | node keys or key shares | unknown | Would change IC-3's single-signature direct-root profile |
| TP-037 | Authorization management API | Grant, revoke, renew and enroll as a surface separate from the operation-decision API | owner, operator | future | GladeAuthorizationProject.md "Concepts, API and deterministic logic" | policy state | unknown | GDL-038 makes management ordinary bindings (TP-190); the two must be reconciled |

## 3. key-custody

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-040 | Key custody posture | Decide who holds root, device, node and operator keys, and what happens when every device is lost | owner | future | GladeDecisionIndex.md key_custody (Q11, Open, a root question); GladeBuyBuildMatrix.md R15 | keys | n/a | Blocks Q3 and Q6 (GladeDecisionGraph.md §2); OS keychain/hardware "not evaluated" (R15) |
| TP-041 | Generate or open an owned key | Create or open a key, returning a stable handle and authenticated public metadata; an uncertain retry never mints a second identity | internal, operator | future | KeyManagementProject.md KM-001, KM-007 | keystore | unknown; explicit lost-reply semantics required | Provider candidates (dev, OS keystore, hardware) none selected |
| TP-042 | Sign by purpose | Sign exact bound bytes for a designated purpose through a restricted interface; report locked/unavailable/denied explicitly | internal | partial | KeyManagementProject.md KM-003; GladeEvidenceProviderClassification.md §Consequences 4 (node seed signs challenges, seals, HELLO, inventory headers) | configured dev node seed | sync today | GDL-062: extract behind a key-provider interface that preserves dev behaviour |
| TP-043 | Key custody across restart | Keep private bytes out of decisions, receipts and logs, and restore the same owned key after restart | startup | future | KeyManagementProject.md KM-002 | keystore | unknown | — |
| TP-044 | Key replacement | Rotate key material; the new key becomes a principal only after authorization approves the binding transition | owner | future | KeyManagementProject.md KM-004, "Responsibility split" | key bindings | unknown | Distinct from permission renewal |
| TP-045 | Key compromise and retirement | Stop new use of a retired or compromised key while keeping public evidence for historical verification | owner | future | KeyManagementProject.md KM-005 | public key history | unknown | — |
| TP-046 | Key recovery | Handle missing backups, nonexportable hardware loss and partial restore; no fresh key masquerades as a lost identity | owner | future | KeyManagementProject.md KM-006; GladeDecisionIndex.md key_custody alternatives | backups | unknown | — |
| TP-047 | Genesis custody lane | Serialize unique genesis issuance per namespace: durably retain one exact signed intent, plus an external anti-rollback floor | owner (creator device) | designed-only | GladeRaftBootstrapGrowthDesign.md §3, BG-001, BG-013 | retained genesis intent, trusted floor | unknown | Losing custody blocks same-identity issuance or recovery (§3) |
| TP-048 | Threshold or quorum signing | Multi-party signing (independent signatures or FROST shares) with its own key ceremony | authority | future | KeyManagementProject.md "Initial scope and open choices"; GladeAuthorizationProject.md quorum decision | key shares | unknown | — |

## 4. storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-050 | System-data store seam | Persist system data through RegistryApi (fold queries and attributed appends) and StoreApi (whole-state taut blob now) | internal | partial | DecisionLog.md GDL-036; GladeBuyBuildMatrix.md D-10, R19 ("current BlobStore") | whole-state blob | unknown | The engine may change behind the seam but is never the replication mechanism |
| TP-051 | Store engine replacement | Put SQLite (or redb) behind StoreApi once pressure is measured | internal | future | GladeDecisionIndex.md store_engine (Q8, gated by store_pressure) | engine files | unknown | redb has embedded-DB-in-async friction (R19) |
| TP-052 | Durable local acceptance | Persist the exact canonical signed operation before returning acceptance or gossiping it | client, peer | partial | GladePackageArchitecture.md §5; GladeArchitectureDiscussion.md GAD-06; DecisionLog.md GDL-043 | operation store | sync before acknowledgement | glade-discover v3.1 rule; `glade/node` does not depend on the discovery crates (GladePackageArchitecture.md §2) |
| TP-053 | Operation-store and acceptance-journal contracts | Store canonical ops and recover atomic accepted intents behind draft contracts with canonical tests | internal | designed-only | DecisionLog.md GDL-044, GDL-045, GDL-046; GladeBuyBuildMatrix.md R19 | journal, operation store | async traits (draft) | Draft crates and canonical tests exist; no production adapter |
| TP-054 | Honest receipt classes | Name what each acknowledgement survives (memory, local process restart, durable quorum) and never imply more | internal to client | partial | GladeProblemInventory.md GPI-13; LibraryBoundaryAndTestingPolicy.md LBT-006; GladeRaftAdoptionContract.md RA-003, §3 | n/a | n/a | Legacy `Ok` means process-crash retention without fsync (RA §3); IC-3 has `LocalProcessRestart`; Raft proposes a data-quorum receipt; no shared taxonomy |
| TP-055 | Raft hard-state and log store | Persist term, vote, commit and log as checksummed full images, with genesis/open separation, a file lock, sync before success and poison after an uncertain write | internal (voter) | designed-only | GladeRaftPersistenceContract.md RP-001..012 | per-voter journal | sync; poisoned until reopen | proof: Q2 accepted (`proofs/raft-adoption/disk`) |
| TP-056 | Raft checkpoint and suffix store | Publish checkpoint, configuration and suffix as one coherent image; compaction means omitting the suffix | internal (voter) | designed-only | GladeRaftConfigurationSnapshotContract.md §2, QC-001..009 | V2 journal | sync | proof: Q3 accepted; no physical reclamation; 16 MiB record cap |
| TP-057 | Trusted anti-rollback floor | Refuse a valid older image using an externally trusted revision/cut floor that is not derived from the same files | startup | partial | GladeRaftPersistenceContract.md RP-007; GladeRaftConfigurationSnapshotContract.md QC-005; GladeIndependentCrdtProductionIntegrationDesign.md IC3-DISK-002 | floor directory | sync at open | IC-3 has an external floor (B accepted); Raft RA-011 rollback stays open |
| TP-058 | IC-3 Records physical host | Two reserved image slots plus a floor-intent transition; reopen selects only the exact validated old or next image | internal (Records) | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-DISK-001, IC3-DISK-003 | `ic3-records/v1` root, slots, floor | serialized per instance; owned workers | B accepted for Unix LocalProcessRestart (ReviewCycle "Combined B accepted") |
| TP-059 | Storage-attempt lifecycle | Prepare, start, commit, fence and inspect with coupled custody and original receipts; absence never means NonCommit | internal | partial | DecisionLog.md GDL-058; GladeIndependentCrdtProductionIntegrationDesign.md IC3-DISK-004, IC3-DISK-005 | selected image | one unresolved plan per instance | Redesigned after the third architectural root stop (GDL-058) |
| TP-060 | Retention, compaction and ceilings | Keep accepted work, retry outcomes and revocation evidence under explicit capacity limits; refuse rather than evict | internal | future | GladeProblemInventory.md GPI-15; GladeBuyBuildMatrix.md R22 (OPEN); GladeRaftAdoptionContract.md RA-009; DecisionLog.md GDL-012 | all durable history | n/a | IC-3 keeps full history with no GC; obligation growth is roughly quadratic, an IC-4 decision (IC-3 plan C3a, ruling D2) |

## 5. replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-070 | Connect-time sync round | On connect, exchange missing records with SyncStart/SyncOps/SyncEnd: one pull each way plus a best-effort home push | peer (connect) | implemented | GladeBuyBuildMatrix.md R8 ("built"); GladeDecisionIndex.md dissemination (lean sync_round_only) | record store | async per connection | The repair path under every dissemination alternative |
| TP-071 | Change announcement overlay | Announce changes between rounds on a per-share iroh-gossip topic; the sync round stays the repair path | peer | future | GladeDecisionIndex.md dissemination (gossip_overlay); GladeBuyBuildMatrix.md R8 | none | unknown | 0.x, outside iroh's wire promise; makes metadata exposure and traffic budgets live |
| TP-072 | Dissemination scope | Decide which nodes may receive a share's records: node trust, topology (ALPN) or per-share encryption | owner | future | GladeDecisionIndex.md scope_model (I-2, lean node_trust); GladeProblemInventory.md GPI-06; DecisionLog.md GDL-010 | n/a | n/a | Each branch opens different follow-up work (GladeDecisionGraph.md §3) |
| TP-073 | Metadata exposure control | Limit what an ungranted node or relay learns: granted-shares filter, opaque ids or a policy-zone split | peer | future | GladeDecisionIndex.md metadata_exposure (R8); DecisionLog.md GDL-010 | n/a | n/a | Live only under node_trust or gossip |
| TP-074 | Heads, gaps and chain sync | Reconcile heads and gaps with per-origin chain verification and equivocation proofs | peer | partial | GladeBuyBuildMatrix.md D-05, R20 ("built for peers") | per-origin chains, checkpoints | async | Signed checkpoints ruled (AZ-12) and planned later |
| TP-075 | Independent CRDT local admission | Accept valid locally authored CRDT edits while partitioned, each resource an independent instance | client via node | partial | DecisionLog.md GDL-054..057; GladeIndependentCrdtProductionIntegrationPlan.md "Outcome and exclusions" | Records image | serialized per instance | IC-3 aggregate NO-GO; R2/R3/R5 open (ReviewCycle D7) |
| TP-076 | Independent CRDT automatic duplex | Negotiate the independent channel, exchange signed full inventories, diff digests, request and serve bundles, retry on reconnect | peer (timer, connect) | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-SYNC-001..004; GladeIndependentCrdtProductionIntegrationPlan.md C2, C3a | inbox and inventory obligations in Records images | async under sdax; credit-based backpressure | C frozen at Glade `87d581f`; an interrupted guarded receive is permanent loss (C3a, open for IC-4) |
| TP-077 | Pre-consumption ingress guard | Durably establish a bounded receive guard before consuming any history; settle it with the exact observation or permanent loss | internal (Records) | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-GUARD-001..003 | floor guard ledger, coupled images | begin/settle/abandon; join before abandon | Settling uncertainty (R2/R3) deferred to one design (ReviewCycle D7) |
| TP-078 | Full-cut reconstruction | Account every observed obligation and report combined completeness; never clear sticky kernel incompleteness | internal | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-CUT-001..003 | Records images | sync at checkpoint | "Complete" means a locally observed cut, not global enumeration (IC3-CUT-003) |
| TP-079 | Mergeable preference profile | Accept competing preference edits while disconnected and merge them on reconnect | client | future | DecisionLog.md GDL-054 | unknown | unknown | Merge rule open; per-field LWW is only a candidate |
| TP-080 | Bulk content transfer | Move verified, resumable, content-addressed large objects under the same admission and budget rules | peer, supplier | future | GladeDecisionIndex.md bulk_transfer (Q5, gated by first_bulk_supplier); GladeBuyBuildMatrix.md R23 | blobs | unknown | Lean: iroh-blobs behind a port, with a per-request hash-to-share check |

## 6. consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-090 | Protected application ordering (M3-D) | Order complete protected commands and outcomes through Raft; receipt only after a data-bearing quorum and ordered application | client via leader | designed-only | GladeRaftAdoptionContract.md §1, RA-002, RA-003; DecisionLog.md GDL-052 | Raft log, application state | async; persist before messages or receipts (RP-008) | proof: Q1a–Q3 accepted; Q4-B..E open (GladeRaftQualificationPlan.md status) |
| TP-091 | Exact retry and outcome recovery | Bind retry identity to scope, principal, request ID and command digest; recover the original outcome before current-state rejection | client | designed-only | GladeRaftAdoptionContract.md RA-004; GladeRaftConfigurationSnapshotContract.md QM-002; GladeRaftBootstrapGrowthDesign.md BG-007 | retained outcomes | a lost reply stays unknown | proof: implemented |
| TP-092 | Resource home movement | Move a home through ordered BeginMove/Activate with a committed cut and verified successor readiness | operator, internal | designed-only | GladeRaftAdoptionContract.md RA-005; GladeRaftCarrierComparisonContract.md §4 (B1 extension) | home, generation | ordered | The proof has only an atomic fixture Move (GladeRaftQualificationPlan.md §3) |
| TP-093 | Retirement fence | Retire an incarnation as an ordered durable fence: later writes refuse, exact retries still recover | owner | designed-only | GladeRaftAdoptionContract.md RA-009 | tombstones | ordered | proof: implemented |
| TP-094 | Raft membership change | Admit a learner by authorized intent, catch it up completely, promote via joint consensus, leave separately; HomeInUse refusals | operator, growth policy | designed-only | GladeRaftAdoptionContract.md RA-010; GladeRaftConfigurationSnapshotContract.md QM-001..008; GladeRaftBootstrapGrowthDesign.md §4 | configuration intents and receipts | ordered; at most one pending transition | proof: Q3a accepted |
| TP-095 | Complete snapshots | Checkpoint all application, policy, outcome and configuration history; validate by replay before install | internal (voter) | designed-only | GladeRaftAdoptionContract.md RA-011; GladeRaftConfigurationSnapshotContract.md QS-001..007 | checkpoint images | publish before serving | proof: Q3b accepted |
| TP-096 | Automatic election with owned sources | Run the upstream election algorithm driven only by instance-owned entropy, clock and work | internal (timer) | designed-only | GladeRaftCarrierComparisonContract.md §2–3, B0-01..10, BC-001..003 | none | explicit advance/drive/stop | B0 scaffold only: refusing providers, 20 RED cases (GladeRaftQualificationPlan.md "Q4-B0"); both carriers need source patches |
| TP-097 | Raft bootstrap and cardinality | Create a group from one retained signed genesis; support 1, 2, 3 or more voters with named receipt and failure profiles | owner | designed-only | DecisionLog.md GDL-053; GladeRaftBootstrapGrowthDesign.md §3, §5, BG-001..014 | genesis intent, configuration | unknown | 14 test obligations are future; three voters is a resilience recommendation, not a minimum |
| TP-098 | Current-state read barrier | Serve a read claiming current state only after a quorum-confirmed log barrier and local apply | client | future | GladeRaftAdoptionContract.md RA-007; GladeRaftProductionProfileDecisions.md "Reads"; GladeRaftBootstrapGrowthDesign.md BG-012 | none | waits or refuses | The owner decides whether the first profile needs it |
| TP-099 | Frontier-labelled cached reads | Serve permitted cached reads without a quorum, labelled with their application frontier | client | designed-only | GladeRaftAdoptionContract.md RA-007; GladeRaftBootstrapGrowthDesign.md BG-012 | local state | sync | — |
| TP-100 | Exclusive source authority and fencing | Fence an old provider at the resource by epoch, using supplier-host epochs and takeover grants | supplier | partial | GladeProblemInventory.md GPI-10; GladeBuyBuildMatrix.md R16; DecisionLog.md GDL-005 (open) | filesystem lock (`workspace.lock`) | unknown | Raft does not make filesystem or build effects safe (GladeRaftAdoptionContract.md §3) |
| TP-101 | Single-writer address (SWMR) | Accept one origin per `(share, glade_id, key)`; an advanced epoch alone admits no other writer | supplier | implemented | GladeProblemInventory.md §2.D ground [S5] (GSA-03) | records | unknown | — |
| TP-102 | External effect sinks (M3-E) | Atomically enforce generation/sequence, deduplicate and retain outcomes for external effects | supplier | future | GladeRaftAdoptionContract.md RA-008; GladeBuyBuildMatrix.md R18 | outbox, sink state | unknown | Excluded from every current Raft profile |
| TP-103 | Ownership mechanism selection | Choose per resource between stable binding, cooperative transfer, consensus ordering, consensus leases and common arbitration | owner | future | DecisionLog.md GDL-050, GDL-051 | n/a | n/a | Raft is selected only as the qualification direction (GDL-052) |

## 7. resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-110 | Shape catalogue enforcement | Recognize the value, atom, log, stream, swmr and crdt engines and their profiles; fail closed before mutation on unsupported paths | internal | partial | DecisionLog.md GDL-041; GladeDecisionIndex.md shape_catalogue | none | sync | The glade-decl IR still lists `message`/`window` and lacks `atom` (PackageExtractionPlan.md §2, step 1.1) |
| TP-111 | Resource consistency profiles | Bind each resource to an engine, a payload/merge profile and an admission/receipt contract (strong or partition-available) | owner (declaration) | future | DecisionLog.md GDL-054, GDL-055 | declaration | n/a | Appearance as the first Raft consumer needs reconsideration (GladeRaftProductionProfileDecisions.md header) |
| TP-112 | Resource creation root | Create a fresh incarnation from a signed creation intent/descriptor binding declaration, schema, profiles and bounds | owner via provisioner | partial | GladeIndependentCrdtProductionIntegrationDesign.md §3, IC3-ID-001; GladeRaftAdoptionContract.md RA-001 | descriptor, retained intent | sync at provision | IC-3 is direct-root only; Raft genesis is designed-only |
| TP-113 | Dynamic resource-to-group mapping | Map resources to groups by an authenticated retained mapping; resolve concurrent creates by ordered Create | client | designed-only | GladeRaftAdoptionContract.md RA-002; GladeRaftBootstrapGrowthDesign.md BG-004 | ordered mapping | ordered | — |
| TP-114 | Canonical scope identity | Identify resources by domain/zone/surface (`share`/`key`/`glade_id`), never by labels, origins or tab IDs | internal | partial | DecisionLog.md GDL-039 (open, implemented, ratification pending); GladeBuyBuildMatrix.md R14; GladeProblemInventory.md GPI-09 | n/a | n/a | grip-core and client-ts changes were recorded as uncommitted (GDL-039) |
| TP-115 | Declarations compile to records | Load `.glade` declaration files as runtime data that compiles to grant and endpoint records; base glade stays app-agnostic | application author | designed-only | DecisionLog.md GDL-037 (ratified); GladeBuyBuildMatrix.md D-12 | records | n/a | Implementation status not stated in the surveyed documents |
| TP-116 | Declaration validation and packaging | Define a canonical signed declaration envelope, schema language, DSL and package format across languages | application author | future | DecisionLog.md GDL-007, GDL-019, GDL-020, GDL-021 | declarations | n/a | The taut encoding is fixed (GladeBuyBuildMatrix.md D-03) |
| TP-117 | Share container and definition sharing | Decide whether a share spans one or several GraphSpaces, and how application definitions are stored, versioned and shared | owner | future | DecisionLog.md GDL-001, GDL-015 | unknown | unknown | — |

## 8. discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-120 | Discovery fold | Work out what exists and who holds it by folding signed records locally, with no consensus on the read path | internal | partial | GladeDecisionIndex.md discovery_fold (Decided); GladeBuyBuildMatrix.md D-06, R7 | records | pure `step(state, ctx, event)` | glade-discover v3.1 kernel is built and frozen but not a node dependency (GladePackageArchitecture.md §2) |
| TP-121 | Discovery layering | Keep session placement, service discovery and node discovery as separate layers | internal | designed-only | DecisionLog.md GDL-032 (ratified); GladeBuyBuildMatrix.md D-07 | n/a | n/a | A constraint rather than a capability |
| TP-122 | Session placement | Select an eligible host for a session and reconnect after a network change | client | future | GladeProblemInventory.md GPI-02; DecisionLog.md GDL-032 | placement grants | unknown | Session resume is build residue (GladeBuyBuildMatrix.md R2) |
| TP-123 | Node address resolution | Resolve a node key to addresses through iroh DNS, mDNS or DHT lookup | peer | partial | GladeBuyBuildMatrix.md R3 (layer decided, provider OPEN) | none | async | Publish only the bound endpoint key; retire `NodeHint` (R3) |
| TP-124 | Advertisement publish, renew and resolve | Publish renewable availability claims with durable local acceptance, async replication, idempotent renewal and partition reconciliation | supplier | designed-only | DecisionLog.md GDL-043, GDL-045; GladeArchitectureDiscussion.md GAD-06; GladePackageArchitecture.md §5 | advertisements | async (draft traits) | Receipt and freshness contract open (GDL-043) |
| TP-125 | Partial-knowledge results | Return eligible candidates with coverage and uncertainty; a candidate never confers authority | client | designed-only | GladeProblemInventory.md GPI-05, §3; GladeRaftBootstrapGrowthDesign.md §2 | none | n/a | — |
| TP-126 | Sharded registries and referrals | Map namespaces to shards, follow authenticated referrals and bound indexes toward a ~1M-machine target | peer | future | GladeArchitectureDiscussion.md GAD-04, GAD-05; GladeDecisionIndex.md registry_growth (Q12, gated); GladeBuyBuildMatrix.md R9 | shard maps | unknown | Lean: trusted mapping only |
| TP-127 | Known-scope join | Authenticate and recover the existing genesis/mapping before joining; an empty view never authorizes genesis or reset | peer (startup) | designed-only | GladeRaftBootstrapGrowthDesign.md BG-002; GladeRaftAdoptionContract.md RA-001 | genesis, mapping | stays pending or quarantined | — |
| TP-128 | Automatic growth policy | A signed creation-rooted policy delegates learner admission and promotion proposals to hosts | owner policy | designed-only | GladeRaftBootstrapGrowthDesign.md §4 | growth policy | ordered | Defaults and target size are provisional |

## 9. transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-130 | Node-to-node carrier | Carry Glade frames between nodes over iroh QUIC | peer | implemented | GladeBuyBuildMatrix.md D-02; GladeDecisionIndex.md iroh_transport (Decided) | none | async | Minimum iroh version not pinned (version_pin lean 1.2) |
| TP-131 | Browser WebSocket carrier | Carry the same frames between a browser and a node over WebSocket | client | implemented | GladeBuyBuildMatrix.md D-02, R6 | none | async | Browser peer-to-peer was dropped |
| TP-132 | Relay and DNS posture | Choose self-hosted, paid or community relays and DNS for real routes | operator | future | GladeDecisionIndex.md relay_posture (Q1, lean self_hosted) | none | n/a | The discovery model still assumes a public relay |
| TP-133 | Traffic budgets and priority | Allocate queues, bandwidth and decode budget across control, interactive and bulk lanes under hostile peers | internal | partial | GladeProblemInventory.md GPI-03; GladeBuyBuildMatrix.md R5 | none | unknown | The unit-tested `OutQueue` is not wired (R5) |
| TP-134 | Directed invocation | Invoke a correlated EXCHANGE with attempt identity, outcome lookup and an honest Unknown | client to supplier | partial | GladeProblemInventory.md GPI-11; GladeBuyBuildMatrix.md R17; DecisionLog.md GDL-046 | supplier idempotency records | async | `Invoker` is a draft; the gwz supplier runs allow-listed verbs (EstateVision.md §4 T2) |
| TP-135 | Raft message carrier | Carry Raft protocol messages over an authenticated transport | peer | future | GladeRaftProductionIntegrationPlan.md Q4-D | none | unknown | The proofs use controlled in-memory delivery |

## 10. client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-140 | Subscriptions with explicit gaps | Open subscriptions and deliver with cursors, explicit gaps and bounded fan-out | client | designed-only | GladeBuyBuildMatrix.md R26; DecisionLog.md GDL-046 | cursors | async (draft) | — |
| TP-141 | Binding resolution | Resolve a declared binding to a source or provider | client | designed-only | DecisionLog.md GDL-046 | none | async (draft) | — |
| TP-142 | Interest aggregation | Combine the interests of several sessions into one effective interest spec | internal | future | DecisionLog.md GDL-002 | interest state | unknown | — |
| TP-143 | Source handles | A canonical handle binding a source instance to its commands, channels, logs, views, cursors, provider and owner term | client | future | DecisionLog.md GDL-026 | unknown | unknown | — |
| TP-144 | Grip share advertisements and inputs | Represent Grip Share advertisements; separate session-local from shared inputs | client | future | DecisionLog.md GDL-029, GDL-030 | unknown | unknown | — |
| TP-145 | Pending offline intents | Clients keep authenticated exact pending intents and recover their outcome after reconnect | client | designed-only | GladeRaftBootstrapGrowthDesign.md §5; GladeProblemInventory.md GPI-18 | client store | unknown | Client durable intent belongs to IC-4 (IC-3 plan "Outcome and exclusions") |
| TP-146 | Client enrollment and compatibility | Client/Glial durable intent, compatibility rollout, enrollment and readiness for independent resources | client | future | GladeIndependentCrdtProductionIntegrationPlan.md "Outcome and exclusions" (IC-4); IC-3 design §9 | unknown | unknown | Browser DTO freeze deferred to IC-4 |
| TP-147 | Attributed AI participant | Humans and agents enter through the same protocol door with capability checks and `(principal, on_behalf_of)` attribution | client (agent) | designed-only | EstateVision.md §1, §4 T2 ("designed and stubbed") | audit records | unknown | Grants unenforced (EstateVision.md §4 T2) |
| TP-148 | Local-first client, Glade optional | glial persists locally first and mounts Glade only when configured; `glade-decl` is the shared leaf | client | partial | DecisionLog.md GDL-035 (ratified); GladeBuyBuildMatrix.md D-11, R24 | browser IndexedDB | unknown | IndexedDB swallows write errors (GladeProblemInventory.md GPI-13 ground; R24); glial's own functions are out of scope |

## 11. serving-supplier

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-150 | Supplier attachment | Attach an authority-side supplier behind declared surfaces through a wire-attached session | supplier | partial | DecisionLog.md GDL-040; EstateVision.md §4 T2 | none | unknown | Two instances exist (chat, gwz) |
| TP-151 | Hot join of a new supplier | Add a supplier or surface to a running node and launch it live, gated and attributed | client (AI), operator | future | EstateVision.md §4 T2, §5 V-5, §7 item 3 | declarations | unknown | — |
| TP-152 | Commit and publication recovery | Recover publication after a source commit without repeating its effects | supplier | future | GladeProblemInventory.md GPI-12; GladeBuyBuildMatrix.md R18 (OPEN) | supplier outbox | unknown | — |
| TP-153 | Source versus replica adaptation | Keep source operations and replica ingest separate; ingest never implies writeback to the source | supplier | future | GladeProblemInventory.md GPI-16 | unknown | unknown | The proposed split is unratified (GPI §2.F ground) |
| TP-154 | Provider placement and affinity | Provider groups, instance leases, session affinity, failover and state migration | operator | future | DecisionLog.md GDL-014 | leases | unknown | — |
| TP-155 | Progressive delivery envelope | A canonical state shape for progressive delivery: generations, partial values, loading, stale and error | supplier | future | DecisionLog.md GDL-003 | none | unknown | — |
| TP-156 | Exchange observation and retention | Confirm response observation, retain attempts and garbage-collect diagnostics | supplier, timer | future | DecisionLog.md GDL-006, GDL-012 | attempt records | unknown | — |
| TP-157 | Terminal and legacy adapters | Terminal output cursors and ordering; adapters from legacy snapshots and requests into target flows | supplier | future | DecisionLog.md GDL-027, GDL-028; GladeProblemInventory.md GPI-17 | logs | unknown | Driver handoff cannot migrate a PTY (GPI-17) |

## 12. lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-160 | Async lifecycle orchestration | Own work, admission, drain, reverse-order cleanup, cancellation and truthful shutdown reports | startup, shutdown | partial | DecisionLog.md GDL-049; GladeDecisionIndex.md lifecycle_composition (Q10, Directed); GladeBuyBuildMatrix.md R28 | none | sdax-rs at the runtime host; Tokio primitives as fallback | IC-3 uses sdax for runtime and disk workers (IC3-NODE-002; design §2); sdax-rs is an unpublished Git dependency |
| TP-161 | Dependency injection at assembly | Wire components with Shaku at NodeAssembly only; domain contracts never import it | startup | partial | DecisionLog.md GDL-048; GladeDecisionIndex.md shaku_injector; GladeBuyBuildMatrix.md R27 | none | sync construction | The async witness DI-E01..E04 is open (async_witness, R27) |
| TP-162 | Node configuration | Parse explicit settings once at binary entry into a validated profile; record-driven behaviour, no ambient reads | startup | partial | GladeBuyBuildMatrix.md R29; IC-3 design IC3-NODE-001; glade-wz `AGENTS.md` "No process globals" | settings | sync, at entry | The `NodeConfiguration` profile is still build residue (R29) |
| TP-163 | Fresh replica provisioning | Provision disposable fresh data/floor roots, keys and descriptors for an independent resource | operator (harness) | partial | GladeIndependentCrdtProductionIntegrationDesign.md §1; GladeIndependentCrdtProductionIntegrationPlan.md C3 | data root, floor | sync | Development scratch provisioner only |
| TP-164 | Legacy Store seal | Durably and irreversibly close a whole legacy Store root to open and append, under a root lock | operator | implemented | GladeRaftLegacyStoreSealContract.md LS-001..007 | `legacy-store.sealed`, `legacy-store.lock` | sync; lock held through publication | Old binaries that ignore the marker can still write (RLS "Scope limits") |
| TP-165 | Migration and activation | Reconcile legacy copies, verify a baseline cut, exclude every old writer and binary, and keep a rollback fence | operator | designed-only | GladeRaftAdoptionContract.md RA-012; GladeRaftProductionIntegrationPlan.md Q4-E; GladeRaftBootstrapGrowthDesign.md BG-014 | baseline cut, fences | unknown | Store writers are enumerated in the IntegrationPlan source audit |
| TP-166 | Bootstrap and self-provisioning | Define the bootstrap kernel, genesis format, system declaration versioning and mandatory-feature negotiation | startup | future | DecisionLog.md GDL-013 | genesis | unknown | — |

## 13. observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-170 | Node status system share | Expose interest, owner, term, generation, rejoin and lag through a redacted `node.status` system share | operator, client | designed-only | GladeBuyBuildMatrix.md R30; DecisionLog.md GDL-038 | none | unknown | Transport facts come from iroh-metrics/tracing (R30) |
| TP-171 | Honest receipt and frontier labels | Label reads and receipts with membership version/cut, quorum rule, frontier and persistence promise | client | designed-only | GladeRaftBootstrapGrowthDesign.md §5; GladeRaftAdoptionContract.md RA-007 | none | n/a | — |
| TP-172 | Replica completeness reporting | Report combined completeness and outstanding obligations rather than a kernel-only flag | client, operator | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-CUT-003 | Records | n/a | — |

## 14. recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-180 | Independent replica restart | Reopen a replica from floor and slots, replay retained terminals through core, and recover exact retries after SIGKILL | startup | partial | GladeIndependentCrdtProductionIntegrationDesign.md IC3-DISK-002, IC3-DISK-006 | floor, slots | reopen before append or exchange | B accepted (Unix LocalProcessRestart) |
| TP-181 | Interrupted authority observation recovery | Recover from a crash inside an authority observation without destroying the replica or trusting an older cut | startup | future | GladeReplicaRecoveryProject.md GRR-001..007; DecisionLog.md GDL-059 | marker, floors, provider custody | unknown | Release-blocking; today reopen refuses permanently (GladeEvidenceProviderClassification.md "Why it matters") |
| TP-182 | Disposable replica replacement | Quarantine a disposable dev replica, provision a fresh one and reseed it from authorized peers | operator (dev) | designed-only | DecisionLog.md GDL-063; GladeReplicaRecoveryProject.md "Separate development workaround" | fresh root | stop and join the old work first | Local-only edits may be lost; never claims complete recovery |
| TP-183 | Raft voter recovery | Validate every voter image and replay the committed prefix and outcomes before serving; never apply the uncommitted suffix | startup | designed-only | GladeRaftPersistenceContract.md RP-009, RP-010; GladeRaftConfigurationSnapshotContract.md QC-008 | voter journals | before the RawNode serves | proof: implemented |
| TP-184 | Quarantine instead of repair | Quarantine torn, corrupt, conflicting or rolled-back history: no truncation, reset or genesis from empty storage | startup | designed-only | GladeRaftPersistenceContract.md RP-006; GladeRaftConfigurationSnapshotContract.md QC-004; GladeRaftBootstrapGrowthDesign.md BG-013; GladeRaftLegacyStoreSealContract.md LS-005 | journals | n/a | The proof and IC-3 implement it for their own scopes |
| TP-185 | Interrupted-receive loss handling | Decide whether an interrupted guarded receive stays permanent loss or can be repaired | peer | future | GladeIndependentCrdtProductionIntegrationPlan.md C3a "Open for IC-4" | guard and loss records | unknown | An IC-4 decision before live activation |
| TP-186 | Lost-quorum handling | Stay pending after quorum loss; rejoin only as a new incarnation; never shrink or reset unilaterally | operator | designed-only | GladeRaftBootstrapGrowthDesign.md §5, BG-011, BG-013; GladeRaftAdoptionContract.md RA-010 | configuration | unknown | — |

## 15. admin-control-plane

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-190 | Management as ordinary bindings | Read system shares, write through record appends, and act through admin verbs, all declared in `glade-sys.glade` | operator (grip app) | designed-only | DecisionLog.md GDL-038 (ratified) | system shares | n/a | Collapses the GDL-023 console to user scale |
| TP-191 | Distributed control plane | Controller partitioning, owner terms, admission, placement, quota, health and split-brain rules; application manager coordination | operator | future | DecisionLog.md GDL-022, GDL-017 | unknown | unknown | — |
| TP-192 | AI-directed build-and-launch console | The operator directs an AI to add declarations and providers to the running app through a gryth console | operator | future | EstateVision.md §2 T2/T3, §7 item 3 | n/a | n/a | No design yet: T2 still needs a charter (§7) |

## 16. dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TP-200 | Architecture gates | Check library classification, declared edges, named traits and conformance targets per adopting workspace | developer, CI | partial | LibraryBoundaryAndTestingPolicy.md §5–6; GladeBuyBuildMatrix.md R32 | policy JSON | n/a | Adopted in glade-discover, glade/contracts and the proofs; not the legacy glade crates (GladePackageArchitecture.md §2) |
| TP-201 | Process-global checker | Reject statics with interior mutability, thread-locals, ambient env reads, process hooks and env-inheriting spawns | developer, CI | implemented | glade-wz `AGENTS.md` "No process globals" | allowlist JSON | n/a | The plan link points to `dev-docs/ProcessGlobalsPlan.md`, which now lives in `dev-docs/history/` |
| TP-202 | Deterministic simulation | Run scenarios as data under virtual time and fault schedules (madsim/turmoil not adopted) | developer | implemented | GladeBuyBuildMatrix.md R31; GladeDecisionIndex.md simulator_tooling (Q13) | none | n/a | glade-discover-sim |
| TP-203 | Process-kill witness harness | Kill owned workers at exact cuts and compare fresh recovery with originals held by the parent | developer | implemented | GladeRaftPersistenceContract.md "Q2 crash-oracle amendment"; GladeIndependentCrdtProductionIntegrationPlan.md B2 | scratch roots | external process | Proof-local and IC-3 harnesses |
| TP-204 | Three-language canonical vectors | Rust, TS and Python independently reproduce exact bytes and digests for identity, proof and transfer values | developer | designed-only | GladeIndependentCrdtProductionIntegrationDesign.md IC3-CANON-001 | vector artifact | n/a | Gate for remote use; its execution state is not stated in the surveyed text (ReviewCycle "strict pre-remote") |
| TP-205 | Package extraction and release | Publish a package once its contract stops moving; tags are immutable; no publish until an end-to-end app exists | owner | future | PackageExtractionPlan.md §1, §3 (owner, 2026-09-24), §4 | registries | n/a | — |
| TP-206 | Developer golden path | A GripLab vertical slice from mock tap to provider-backed tap with console visibility | developer | future | DecisionLog.md GDL-024 | n/a | n/a | — |

## Production LOC

Documents: **n/a (documents)**.

`proofs/raft-*`: non-blank Rust lines under `src/`, excluding tests. Both workspaces are
private experiments outside Glade production dependency paths
(GladeRaftQualificationPlan.md §1; GladeRaftCarrierComparisonContract.md §8). None of
this code is Glade production.

| Location | Role (from `architecture-policy.json` or README) | Approx. LOC |
| --- | --- | --- |
| `proofs/raft-adoption/api` | contract (`CommittedMachine`) | 133 |
| `proofs/raft-adoption/durability-api` | contract (`DurableStore`) | 149 |
| `proofs/raft-adoption/q3-api` | contract (`CheckpointStore`, `StoreLifecycle`, `QualificationSession`); about 900 of the lines are reusable conformance functions | 1,124 |
| `proofs/raft-adoption/disk` | implementation (Q2 store and V2 store) | 1,109 |
| `proofs/raft-adoption/proof` | harness (raft-rs RawNode driver, application machine, recovery, Q3 session) | 3,038 |
| `proofs/raft-adoption/q3-spec` | harness | 51 |
| **raft-adoption subtotal** | | **~5,600** |
| `proofs/raft-carrier-comparison/api` | contract (B0) | 409 |
| `proofs/raft-carrier-comparison/spec` | harness (fixtures, oracle, scenarios), after removing ~900 lines of inline `#[test]` items | ~2,160 |
| `proofs/raft-carrier-comparison/{raft-rs,openraft}` | refusing providers | 80 |
| **carrier-comparison subtotal** | | **~2,650** |
| **Total** | | **~8,250** |

What was excluded:
- About 7,800 non-blank test lines: `tests/` directories, `*_tests.rs` modules, inline
  `mod tests` blocks and inline `#[test]` items.
- About 440 lines of Python scripts.
- Evidence logs.

The proof test modules are declared without `#[cfg(test)]`, because the local source
check rejects all conditional attributes (`proofs/raft-adoption/README.md`;
`check-source.py:22`). They were therefore excluded by file name and block, not by cfg.

## Interface inventory

| Interface | Kind | Where | Verdict | Reason |
| --- | --- | --- | --- | --- |
| `CommittedMachine::apply/lookup` | Rust trait (proof contract) | `proofs/raft-adoption/api/src/lib.rs:131`; GladeRaftQualificationPlan.md §1 | friction | It is a trusted committed-log boundary with no Raft types, which fits. But `lookup` returns `Option` with no error/unknown, and it carries the fixture atomic Move rather than BeginMove/Activate (QualificationPlan §3) |
| `DurableStore::load/persist` | Rust trait (proof contract) | `proofs/raft-adoption/durability-api/src/lib.rs:55`; GladeRaftPersistenceContract.md §3 | fits | Dyn-compatible, with local revision compare, poison-on-uncertain-write and quarantine semantics: the lifecycle discipline v2 wants. It covers fixed configuration only |
| `CheckpointStore::load/publish`, `StoreLifecycle::create/open` | Rust traits (proof contract) | `proofs/raft-adoption/q3-api/src/lib.rs:191-209`; GladeRaftConfigurationSnapshotContract.md §2 | fits | Coherent single-writer image with explicit create/open separation. Friction: a second store contract beside `DurableStore`, and append-only full images with no reclamation (16 MiB cap) |
| `QualificationSession` (13 methods) | Rust trait (proof composition) | `q3-api/src/lib.rs:228`; GladeRaftConfigurationSnapshotContract.md §1 | friction | Mixes membership, application, replay and harness `control` in one session; explicitly "not a production service design" |
| B0 `ElectionSources`, `ScheduledWork`, `TransportEndpoint`, `MemoryProtocolStore`, `InstanceLogger`, `ElectionNode` | Rust traits (proof contract) | `proofs/raft-carrier-comparison/api/src/lib.rs:78-414`; GladeRaftCarrierComparisonContract.md §3 | fits | Instance-owned entropy, clock and work with explicit drive/stop match the v2 deterministic-simulation and injected-I/O conventions. Cost: both upstream carriers need constructor/API patches (Contract §2). The accepted API adds methods beyond the §3 table (`ScheduledWork::advance/poll/inventory/stop`) |
| B1/B2 `ApplicationNode`, persistence port, `ConfigurationNode`, snapshot/replay | proposed Rust traits | GladeRaftCarrierComparisonContract.md §4 | unknown | Proposed signatures only; "not present implemented APIs" |
| `Store::seal_legacy` | internal Rust method | GladeRaftLegacyStoreSealContract.md "Allocation and contract" | friction | Fits as a one-way interlock, but whole-store scope, advisory locks and old binaries can bypass it |
| `EvidencePort::verify/seal/observe` | Rust trait (`glade/contracts/crdt-evidence-api`) | GladeAuthorizationProject.md "Current code structure"; GladeEvidenceProviderClassification.md | friction | One trait combines a pure historical verifier with a stateful authority/session service. Records reads and writes provider fields directly, and `DiskSession` holds the concrete `GenuineEvidence<P>` |
| `ReplicaRecoveryHost::open_replica`; `ReplicaRecoverySession` (load, checkpoint, begin/settle/abandon_ingress, record_observation, reconstruct_cut, close) | Rust traits (IC-3) | GladeIndependentCrdtProductionIntegrationDesign.md §2 | friction | It gives Records one owner for recovery, which is good. But authority-observation markers live in the same storage transaction, which causes GRR-001; settlement of uncertainty (R2/R3) is open |
| Storage-attempt Host/Session | Rust traits (accepted contract) | GladeIndependentCrdtProductionIntegrationDesign.md §2; DecisionLog.md GDL-058 | fits | Accepted after redesign, with explicit unknown/terminal semantics. Its recovery is not a complete kernel image (§2) |
| Authorization decision API and management API | proposed | GladeAuthorizationProject.md "Concepts, API" | unknown | No signatures selected (GDL-060/062) |
| Key-provider API (create/open, sign, lifecycle) | proposed | KeyManagementProject.md "API responsibilities to design" | unknown | Behavioural requirements only |
| RegistryApi / StoreApi | Rust seam | DecisionLog.md GDL-036 | fits | Engine-agnostic, and "never get/set-config-object" keeps the replication semantics in ops |
| discover draft contracts: transport, signature, operation-store, acceptance, registry, trust-policy, shard-location | Rust traits (draft) | DecisionLog.md GDL-044, GDL-045; GladePackageArchitecture.md §2 | friction | Draft-only, not used by `glade/node`; overlaps the `glade/contracts` persistence and replica-sync drafts (GDL-046) |
| `glade/contracts` drafts: persistence, binding resolution, invocation, subscriptions, replica sync, resource lifecycle | Rust traits (draft) | DecisionLog.md GDL-046 | unknown | Canonical tests exist; stable API and production adapters remain open |
| discover node-adapter seams (`AppendHost`, `ClockHost`, `DurableCommit`, `EffectExecutor`, `ConsumerPolicy`, `DiscoveryRouter`, `ServiceManager`, `Transport`) | Rust traits | GladePackageArchitecture.md §2 | friction | Consumer-owned seams colocated with orchestration; no live node integration |
| discover core `step(state, ctx, event) -> (state, effects)` | pure function | GladePackageArchitecture.md §2 | fits | A functional core with explicit clocks and verification inputs: the v2 target pattern |
| Shaku at NodeAssembly | DI technology | DecisionLog.md GDL-048; GladeBuyBuildMatrix.md §3 | friction | Synchronous construction, not a lifecycle supervisor, and `ManagedResource` is not dyn-compatible; the async witness is open |
| sdax-rs lifecycle | library | DecisionLog.md GDL-049; GladeBuyBuildMatrix.md R28 | unknown | Owner-directed, but an unpublished Git dependency whose witness against `ManagedResource` and Shaku is not yet run |
| Peer protocol4 HELLO | wire message | GladeRaftProductionIntegrationPlan.md source audit; IC-3 design §2 | friction | Authenticates the forwarding node, not the requester; no capability, proof or format negotiation |
| Application `Op` | wire message | GladeRaftProductionIntegrationPlan.md source audit | friction | Unsigned; lacks protected group, root, generation, request ID, evidence and result fields |
| `Ok` acknowledgement | wire/receipt | GladeRaftAdoptionContract.md §3 | friction | Means process-crash retention without fsync, and a forwarded `Ok` covers two nodes; collides with the new receipt classes |
| SyncStart/SyncOps/SyncEnd | wire messages | GladeBuyBuildMatrix.md R8 | fits | Kept as the repair path under every dissemination option |
| IC-3 independent channel: HELLO capability transcript, signed inventory pages, bundles, `glade/ic3/v1/*` signature domains | wire messages | IC3-SYNC-001..003, IC3-AUTH-001 | friction | Canonical and domain-separated, but the loss rule and quadratic obligation growth are open for IC-4 (IC-3 plan C3a) |
| `--independent-config` CLI | CLI | GladeIndependentCrdtProductionIntegrationPlan.md C3a | unknown | Private qualification entry; Surface review is required if it is frozen (IC-3 design §9) |

## Observations

- **Authority stays in records, never in a module.** Every v2 boundary must honour these
  constraints:
  - The fold over signed records is the only runtime authority (GDL-037).
  - Grants are data with one pure check (GladeDecisionIndex.md grants_as_data).
  - Node trust is the operator relation (GDL-031); authn-method policy is user data
    (GDL-033); ownership is creation-rooted (GDL-034).
  - The three discovery layers never merge (GDL-032).
  - The node MUST NOT become a hidden policy source (GladePackageArchitecture.md §4).
  - Discovery MUST NOT create a group, grant membership or authorize replacement
    (GDL-053; RA-001/010).
  - The store engine is never the replication mechanism (GDL-036).
  - Unsupported shapes fail closed before mutation (GDL-041).
- **Owner-fixed separations and sequence.**
  - Authorization (GDL-060) and key management (GDL-061) are independent projects
    outside the core. Glade keeps request-bound evidence, durable-start ordering and
    original receipts (GladeAuthorizationProject.md "Responsibility boundary").
  - Replica recovery is a separate, release-blocking project (GDL-059, GDL-063).
  - The authorization and key-provider interfaces come before broader mainline work
    (GDL-062).
  - Deployment must work with 1, 2, 3 or more nodes, including disconnected first
    starts (GDL-053).
  - General CRDT resources are independent instances, not limited to text (GDL-055).
    Partition-available preferences are a requirement (GDL-054).
  - Nothing is published until an end-to-end app exists (PackageExtractionPlan.md §3,
    owner 2026-09-24).
- **Async lifecycle.**
  - sdax-rs is the orchestration manager at the runtime host, beside Shaku, which is
    allowed only at NodeAssembly (GDL-048, GDL-049).
  - Pure and contract crates import neither Tokio nor any lifecycle framework
    (GladeBuyBuildMatrix.md D-15, arch1 A5).
  - Required semantics: owned work, admission, drain, reverse cleanup and truthful
    shutdown (GladeBuyBuildMatrix.md R28). Close must join workers before releasing
    locks (IC3-DISK-006, IC3-NODE-002).
  - The async witness DI-E01..E04 is still open (GladeDecisionIndex.md async_witness).
  - `Rust Async Lifecycle Orchestration.md` is frozen and stale on its
    "no Rust equivalent" finding (GDL-049).
- **Library boundaries and test policy (LBT-001..012, adopted by GDL-042).**
  - Every library has a reviewed role, and contracts never depend on implementations.
  - No global "common" types package (LBT-004).
  - Each package has a small measured fast-test command, separate from system suites
    (LBT-010), and contract changes test affected consumers (LBT-011).
  - Work is RED-first (LBT-007), and every implementation runs shared conformance
    (LBT-009).
  - Gates: dual Consistency/Safety review before implementing a boundary, dual
    Code/State after (GladeRaftQualificationPlan.md §1; IC-3 plan A1/A2). Surface review
    is required for any user-facing freeze (IC-3 design §9).
- **Process-global and determinism rules.**
  - Production Rust holds no static interior mutability, thread-locals, ambient env
    reads, process hooks or env-inheriting spawns. Allowlist additions need owner
    approval (glade-wz `AGENTS.md` "No process globals").
  - Both Raft carriers read ambient randomness and time, so v2 must inject
    instance-owned entropy, clock and work rather than waive the rule
    (GladeRaftProductionIntegrationPlan.md "Source-audit conclusions";
    GladeRaftCarrierComparisonContract.md BC-003).
  - The global rule also applies: explicit `cfg` boundaries and braced bodies, checked
    in disabled branches too (RCC §9).
- **Three overlapping contract families, none reconciled.** Each has its own
  persistence/storage traits and receipts:
  - glade-discover draft hosts (GDL-044, GDL-045);
  - `glade/contracts` application drafts (GDL-046);
  - IC-3 `crdt-*-api` crates (IC-3 design §2);
  - the proof APIs (`DurableStore`, `CheckpointStore`).

  Receipt meaning is equally fragmented: legacy `Ok`, IC-3 `LocalProcessRestart`, the
  Raft data-quorum receipt and discovery's durable local acceptance (TP-054). v2 needs
  one owner for the receipt taxonomy. Without one, modules will duplicate storage
  contracts.
- **Records is overloaded and the evidence provider is tangled with it.** Records is the
  proposed host for both Raft M3-D ordered history (GladeRaftAdoptionContract.md §4) and
  IC-3 independent custody, floors and ingress guards (IC-3 design §2).
  - The concrete `GenuineEvidence` custody (sessions, `authorized`, `sealable`, observed
    floors) is serialized into Records images, and Records mutates provider fields
    directly (GladeEvidenceProviderClassification.md "Custody map").
  - The step-0 choice, (A) Records keeps custody and the provider becomes an explicit
    state machine, or (B) the provider owns its persistence, is an open owner decision.
  - That choice blocks the authorization/storage module cut, and GRR-001 depends on it.
- **Stated non-consensus versus adopted Raft.**
  - GladeBuyBuildMatrix.md D-06 still says "no Paxos/Raft cell; consensus libraries not
    on the critical path".
  - Raft M3-D adds an ordered authority dependency for protected writes, but the
    amendment to D-06, R7, R9, R16, SubstrateV1 and the Authz model is only proposed
    (GladeRaftAdoptionContract.md §3).
  - The authorization project also names Raft as a candidate for the authoritative
    revocation issuer (GladeAuthorizationProject.md "Owner requirement").
  - v2 must decide whether consensus is one module serving several "strong" resources,
    or several.
- **Open decisions that block modularization.**
  - Key custody (Q11) is the root that blocks proof family (Q6), transport-key binding
    (Q3) and identity adapters (GladeDecisionGraph.md §2).
  - Scope model (I-2) and metadata exposure (R8).
  - Raft carrier choice (B3) and production profile selection before Q4-C
    (GladeRaftProductionProfileDecisions.md).
  - Issuer topology and cryptographic quorum (GladeAuthorizationProject.md).
  - Evidence custody placement (A)/(B).
  - IC-4 loss rule and obligation growth/GC (IC-3 plan C3a).
  - GDL-039 zone vocabulary ratification; GDL-043 receipt contract.
  - Repository placement for new modules (glade-v2 README "Relation to current work").
- **Stale or inconsistent records to clean before the requirements freeze.**
  - GDL-011 still asks which libp2p mechanisms v1 needs, but iroh was ruled (D-02, GQ-2).
  - GDL-039 sits after GDL-041 with "uncommitted" code.
  - The glade-decl IR catalogue still diverges from GDL-041 (PackageExtractionPlan.md
    step 1.1).
  - GladeBuyBuildMatrix.md R28's earlier lean is superseded by GDL-049.
  - `AGENTS.md` links `dev-docs/ProcessGlobalsPlan.md`, which now lives in
    `dev-docs/history/`.
  - Many GDL-001..030 entries (interest aggregation, source handles, placement,
    retention) are still open with no design. They appear above as `future` functions.
