# Glade v2 functions F2: storage-durability, recovery, consensus-exclusive

Merged catalogue for categories STO (storage-durability), REC (recovery) and CON
(consensus-exclusive), built from `../survey/{LN,IN,CL,CN,DD,TD,TP}-*.md` under the
rules in `README.md`. Date 2026-10-05. Read-only merge: no code, build, test, git or
gwz operation.

**How the merge rules were applied.**
- **Merged** rows that describe one behaviour, including the same rule implemented
  twice in different stacks (for example SP-L1 durable acceptance in the legacy
  registry and in glade-discover). The parallel implementations are named in
  *Variants in v1* and flagged as duplication.
- **Kept separate** rows whose behaviour, actor or durable-state role differs (for
  example the legacy op journal, the IC-3 paired image host and the Raft voter
  store).
- **Status** is reconciled with code winning for implemented and partial. Where a
  design document disagrees, both are given.
- **Re-filed** rows (taken from another category because they own durable state in
  this group, or are the same capability as a row here) are marked in Notes and in
  the coverage table: IN-066, IN-077, TP-077, TP-078, DD-054, DD-080, TD-115,
  TD-117, TD-121.
- Rows from these categories that were moved between STO, REC and CON are noted
  where they land: TD-053 and CN-007 went to REC, and TD-055 went to CON.

Abbreviations: legacy = `glade/node` outside `independent/`; independent = IC-3
stack (`glade/node/src/independent`, `glade/contracts/crdt-*`); discover =
`glade-discover`; Raft proof = `proofs/raft-*` (not Glade production).

## storage-durability (STO)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-STO-001 | Legacy served op journal store | Keep every chain `(share, glade_id, key, origin)` as per-(share, origin) journals of length-prefixed `Op` CBOR, held whole in memory, and serve scans and heads from them. | internal (client, peer, replay) | implemented (code); appends not fsynced | legacy | LN-027 | `<store>/<hex share>/<hex origin>.log` | sync file I/O run inside async tasks under one tokio `Mutex` for all shares; no `spawn_blocking` | Ops are answered `Ok` before any fsync (store.rs:713-719; accept.rs:157). That contradicts SP-L1 and TP-052 durable acceptance (F-STO-006) and RC-004 honesty (F-STO-020). One file holds several zones' chains. Retirement by seal is in OPS (see also LN-087, TP-164). Client-side chain stores are F-STO-024; the lost-tail resend is F-REC-024. |
| F-STO-002 | Chain-verified append | Admit an op only if it extends its chain: a same-hash repeat is Duplicate, below-retained is BelowRetained, a seq gap or `prev` mismatch is refused, and a different op at a held seq is equivocation. | client, peer, internal | implemented (code) | legacy node store; weaker client copies in F-STO-024 | LN-028 | as F-STO-001 | sync | An absent `prev` is accepted unverified off `home` (store.rs:290-293). Peer-side verify-as-ingest is in SYN (see also TD-066). Consumers rely on the equivocation refusal as an implicit contract (glade-gyld writer.rs:5-22; CN Obs. 5); see F-REC-021. |
| F-STO-003 | Equivocation proof retention | Persist each fork or checkpoint rewrite as a pair of conflicting ops and reload the pairs at open. | internal | implemented (code) | legacy | LN-029 | `<store>/proofs/equivocations.log` | sync | Proofs are recorded and returned, but nothing ships or acts on them (store.rs:405-417; peer.rs:393-395). The independent analogue is fork qualification in SYN (see also IN-049); chain sync with proofs is TP-074 (SYN). |
| F-STO-004 | System-records snapshot store | Persist the node's own system records as one canonical-CBOR snapshot with a revision, by compare-and-swap under a lock: temp file, fsync, rename, directory sync. | internal | implemented (code, LN-030); TD-051 and TP-050 record partial | legacy: sync `StoreApi`/`BlobStore` in production; async `SnapshotStore` port (`persistence-api`) used only by tests | LN-030, TD-051, IN-042, TP-050 | `<instance>/records.json`, `.json.lock`, `.json.tmp` | sync in production; the async `SnapshotStore` impl (records_file.rs:203-241) is tests-only | The whole file is rewritten on every change, including every lease renewal (registry.rs:748; claims.rs:491). `StoreApi` duplicates `SnapshotStore` (LN inventory). The independent stack does not use it (IN-042). TD-051 ("temp file and rename", JSON rendering) understates the code. GDL-036: the engine is never the replication mechanism. Engine replacement is F-STO-022. |
| F-STO-005 | Directory registry fold and queries | Hold this node's `home` records as an op set with per-(stream, origin) tips and a checkpoint register, append sealed records as the node, and answer whoServes, replicasOf, grantsFor and nodesOf over the fold. | internal | implemented (code: fold and sealed appends); TD-052 partial (four `RegistryApi` queries have no production caller, LN-057) | legacy | LN-032, TD-052 | records.json | sync; linear scans per query | The directory exists twice: this registry holds the node's own chain authority, and the served store's `home` journals hold every node's records and drive routing (LN Obs. 1; SYN LN-040 seeds one into the other). The whole registry is cloned per change (registry.rs:735-737). The claim-holder fold is F-CON-004. |
| F-STO-006 | Durable local acceptance (SP-L1) | Persist the exact accepted change or signed op before acknowledging, folding or gossiping it; a refused or unsaved change leaves nothing behind. | internal (client write, peer ingest, own append) | implemented (code: legacy registry; discover against fixture hosts); TD-057 and TP-052 record partial | legacy registry (stage a clone, save records.json, then swap the fold); discover (persist exact signed bytes before `OpAccepted`, gossip only those bytes, INV-D5). **Duplication**: one rule, two implementations. The legacy served store does not apply it (F-STO-001). | LN-031, DD-018, TD-057, TP-052 | records.json (legacy); host accepted-op store (discover) | sync; legacy runs under the directory tokio `Mutex` (claims.rs:155-157) | Discover's `AppendHost` has no production implementation (DD-015), and the node does not depend on discover crates (TP-052), so discover durability is fixture-only. Receipt meaning is F-STO-020; the draft contracts are F-STO-018. GDL-043 (receipt and freshness contract) is open. |
| F-STO-007 | Durable step commit before effects | After each functional-core event, durably commit the new state (watermark, outbox or effect floors) before running any effect, then run each effect at least once and acknowledge it durably. | internal (each kernel event) | partial (code): implemented in independent (IN-034); discover logic implemented against fixtures only (no production `DurableCommit` or `EffectExecutor`, DD-019, DD-080); TD-056 records implemented | discover (`NodeDriver` + `DurableSnapshot` + outbox); independent (`DiskSession` checkpoint per event over F-STO-012). **Duplication**: two hosts with the same commit-before-effect rule. | DD-019, TD-056, DD-080, IN-034, IN-035 | discover `DurableSnapshot` (kernel state, watermark, outbox); independent image + floor (effect-id, attempt, invocation floors) | sync; one whole-state write per event in both stacks | DD-080 is re-filed from DD lifecycle-ops (durable acknowledgement of the outbox). Both stacks rewrite the whole state per event (CQ-06; IN Obs. 3). Discover `mine` entries and sync rounds are never pruned (CQ-01, CQ-03). IN-035 (`ReplicaRecoverySession::checkpoint`) can only re-select an identical kernel and has no production caller (IN Obs. 2). |
| F-STO-008 | Checkpoint compaction | Re-append live records, append an origin-signed checkpoint, and drop everything at or below its base so a long-lived chain can be trimmed. | timer | partial (code: only `dir.claims` compacts, LN-033); future in TD-059 and DD-023 | legacy (claims only, after 1,000 superseded own claims); discover (deferred, R2-11) | LN-033, TD-059, DD-023 | records.json; served-store journal rewrite; discover retained chain | sync, inside the renewal tick | Doc and code disagree: TD-059 lists compaction as future, but the legacy node builds it for claims. AZ-12 rules signed checkpoints. Other legacy chains, app shares and all IC-3 history have no compaction (F-STO-010). CRDT tombstone compaction is in SYN (see also TD-071). |
| F-STO-009 | Checkpoint floors on ingest | Place received checkpoints (newest per origin and stream), treat ops at or below a floor as covered and a different op at the base as a fork, and rewrite that origin's journal. | peer, internal | implemented (code) | legacy, applied by two implementations (registry and served store). **Duplication.** | LN-034 | records.json; `home` journals (`.rewrite` temp) | sync | Shared pure rules in checkpoint.rs, applied separately in registry.rs:570-608 and store.rs:354-374,529-598. Restart completes covered rewrites (F-REC-001). |
| F-STO-010 | Bounded retained capacity | Account retained bytes and lifetime budgets against explicit ceilings, keep room for the one in-flight attempt, and refuse new work at the limit instead of evicting accepted history. | internal, peer | partial (code): discover ceiling implemented (DD-017); independent fixed capacity, reserve and budgets implemented, but the R2 pre-check is open (IN-029, IN-077); TD-058 designed-only; TP-060 future | discover (`MAX_RETAINED_BYTES`: serve but stop publish and renew); independent (fixed `image_bytes`, critical-region reserve, finite guard, inbox, obligation and session budgets); legacy: no ceiling recorded | DD-017, TD-058, TP-060, IN-029, IN-077 | discover `retained_bytes`; independent floor + image | sync; IN-029 re-runs the pure core several times per check | IN-077 is re-filed from IN lifecycle-ops (it owns the image and floor budgets). IC-3 has no GC or compaction; the remediation plan estimates exhaustion after about a dozen edited rounds, and obligation growth is roughly quadratic (IC-3 plan C3a, ruling D2, deferred to IC-4). GDL-012, R22 and RA-009 are open. TD-058 ("frozen in v3.1", designed-only) lags DD-017 (built). |
| F-STO-011 | Retention policy and cleanup | Enforce declared per-class retention (max bytes, max age, pins, terminal behaviour) and collect instance records and content only when policy allows, never rewriting authoritative history. | timer, storage pressure, controller | designed-only (retention is declared and stored as a string, but nothing enforces it: GC-4) | none | TD-060, TD-061, DD-054, CN-008 | all retained classes; instance records; consumer logs such as `gyld.ask` | timer- or pressure-driven; otherwise not specified | DD-054 is re-filed from DD resource-model; it cites the same source as TD-061 (GladeDeclarationModel §Cleanup). CN-008: glade-gyld keeps conversation transcripts only in a Glade log and depends on `from-cursor` retention it never states (CN Obs. 10). Declaring retention is RES (see also DD-037). TD-060 allows per-class eviction while TP-060 says "refuse rather than evict"; they are compatible only if eviction never touches authoritative classes, which is open (GDL-012). |
| F-STO-012 | Paired image/floor transaction | Commit a Records image by durably writing a floor intent, then the image into the alternate fixed-capacity slot, then the selection, so reopen selects exactly the validated old or next image. | internal | implemented (code); TP-058 partial (B accepted for Unix LocalProcessRestart) | independent | IN-025, IN-026, IN-027, TP-058 | `replica.floor`, `image.0`, `image.1` | sync and blocking; three fsynced writes per transaction; an error poisons the session as `uncertain` | Each transaction re-encodes the whole image, and capacity is fixed at creation (F-STO-010). Unix only. Encode/decode symmetry is deferred (D4). Crash-cut hooks are in production code (see also DEV IN-090). The evidence covers process death only, not power loss (GladeReplicaRecoveryProject.md). |
| F-STO-013 | Replica root provisioning and custody check | Create separate data and floor roots with root locks, an identity marker and a legacy-store refusal marker, sync them, and re-verify paths, lock-inode identity and markers before every operation. | startup (fresh); internal (every operation) | implemented (code) | independent | IN-023, IN-024 | `ic3-records.v1`, `root.lock`, `legacy-store.sealed` on both roots | sync; several stat/read syscalls per operation | It refuses existing paths, so first start and restart need different provisioning files (disk.rs:172-175). Unix only. `legacy-store.sealed` is the same artifact as the legacy seal (see also OPS LN-087, TP-164). Genesis and provisioning flow are in OPS (see also IN-073, TP-163). Exclusive ownership is F-CON-014. |
| F-STO-014 | Trusted anti-rollback floor | Refuse a valid but older image using a revision or cut floor kept outside the files it protects. | startup | partial (code: separate IC-3 floor root); designed-only for Raft (RP-007, QC-005) | independent; Raft proof | TP-057 | floor directory | sync at open | IC-3's trusted `expected_floor` is read from the floor root itself (IN-082; records.rs:176), so nothing anchors the floor root against its own rollback. RA-011 rollback is open, and GRR-007 names trusted-floor ownership. Reopen is F-REC-004. |
| F-STO-015 | Authority-observation barrier | Durably mark `observing` before consulting authority, persist what was learned (policy, time floors, session custody), then clear the mark; skip the mark when the cut equals the durable one. | internal (each authority interaction) | partial (code; GRR-001: a crash with the mark set refuses every later open) | independent | IN-028, IN-033 | floor `observing`, floor `issuance`; image `sessions` | sync | Recovery is F-REC-010. Custody placement, (A) Records or (B) the provider, is an open owner decision (TP Obs.; GladeEvidenceProviderClassification). In production the cut is a fixed provisioned value (IN-007), so the policy-advance path never runs. |
| F-STO-016 | Storage-attempt lifecycle | Prepare an exactly issued request (verify its binding, reserve an AttemptId and footprint, persist Reserved), start only if the re-observed cut matches, publish Committed, fence to NonCommit, and answer Inspect. | internal (core Prepare, Begin, Lookup, Fence) | implemented (code); TP-059 partial (IC-3 aggregate NO-GO) | independent | IN-030, IN-031, IN-032, TP-059 | image `recovery.attempts`, `revisions` | sync; at most one non-terminal attempt per instance | Absence never means NonCommit. Batch-binding verification (IN-032) repeats cryptographic checks on every prepare, terminal and validate call. The lifecycle was redesigned after the third architectural root stop (GDL-058). The Begin authority re-check is AUZ (see also IN-014). Resume after restart is F-REC-007. |
| F-STO-017 | Guarded ingress custody | Before consuming peer or client bytes, record a durable guard; let only its issuer drain the receive; settle the bytes as an observation, abandon an unstarted permit, or retain a loss marker; retry parked settlements. | peer round, client, internal | partial (code: R2 lifetime pre-check open; one Active guard at a time; R1 closure landed) | independent | IN-036, IN-037, IN-038, IN-039, IN-040, IN-041, TP-077 | floor `guards`, `guard_high_water`; image `observations`, `obligations`, `permanent_loss` | sync issue and settle; async guarded receive future; up to three settle attempts | TP-077 is re-filed from TP replication-sync (it owns the floor guard ledger). Loss is permanent, and `complete_local` stays false afterwards (guards.rs:140-155). Whether loss can be repaired is F-REC-012. Dropping a pending receive is not evidence of a drain (ingress.rs:217-221). Each settle re-validates the whole inbox. |
| F-STO-018 | Draft operation-store and acceptance-journal contracts | Store canonical ops by `op_hash` (the first canonical variant wins), and journal accepted intents per stream and origin with scope, recover, lookup, CAS commit and acknowledge. | internal | partial (code: contract crates and conformance only, no implementer); TP-053 designed-only | discover drafts. **Duplication**: overlaps `glade/contracts/persistence-api` (F-STO-004) and the Raft proof stores (F-STO-021). | DD-021, DD-022, TP-053 | operation store; acceptance journal (contracts) | async, lazy `Send` futures | GDL-044, GDL-045, GDL-046. OS-005 durability evidence is pending. Per GladeFirstSliceProfile §6, `DurableCommit` alone cannot meet the append/restart boundary. |
| F-STO-019 | Forward-only wall watermark | Advance a persisted wall watermark monotonically from a Ready clock, and commit it with each state delta and at restore. | timer, startup | implemented (code; fixture backend) | discover only | DD-020 | watermark cell | sync | Restore is F-REC-016. `ClockPort` is wall-only, while the kernel needs mono+wall time (SP-C3). The independent stack uses a fixed provisioned cut (IN-007), and the legacy node reads `now_ms()` directly (LN Obs.). Only discover has restart-safe time. |
| F-STO-020 | Honest receipt classes | Name what each acknowledgement survives (memory, local process restart, durable quorum) and never imply more. | internal, reported to client | partial (code: each stack has its own meaning; no shared taxonomy) | legacy `Ok` (process-crash retention without fsync; a forwarded `Ok` covers two nodes); independent `LocalProcessRestart`; discover durable local acceptance; Raft data-quorum receipt (designed). Four meanings. | TP-054 | n/a | n/a | See also CLI (TD-154 honest receipts and reads; CL-052 answers as data) and OBS (TP-171 frontier labels). RC-004, GPI-13, LBT-006 and GDL-043 are open. TP Obs.: v2 needs one owner for the receipt taxonomy. |
| F-STO-021 | Raft voter durable store | Persist term, vote, commit, log, checkpoint, configuration and suffix as checksummed coherent images with genesis/open separation, a file lock, sync before success and poison after an uncertain write. | internal (voter) | designed-only (proof: Q2 and Q3 accepted; not Glade production) | Raft proof: `DurableStore` (Q2) and `CheckpointStore`/`StoreLifecycle` (Q3). **Duplication**: two store contracts for one voter. | TP-055, TP-056 | per-voter V1 and V2 journals | sync; poisoned until reopen | Compaction means omitting the suffix; there is no physical reclamation, and records are capped at 16 MiB. TP's interface inventory rates both contracts "fits". Snapshot semantics are F-CON-022; the lock pattern is shared with F-CON-014. |
| F-STO-022 | Storage engine replacement | Move from the whole-state blob to SQLite (or redb) and then to op-granular home sync behind StoreApi and RegistryApi, with no consumer or trace change. | operator | future (TP-051, gated by store_pressure); TD-062 designed-only | legacy seam | TD-062, TP-051 | engine files | n/a | SQLite is never the replication mechanism (GDL-036). redb has embedded-DB-in-async friction (R19). Q8. |
| F-STO-023 | Discardable derived caches | Keep cached folds and indexes rebuildable, each carrying heads and a hash, so deleting `cache/` is always correct. | internal | designed-only | none | TD-054 | `cache/` | n/a | Trust class 4 of GladeSystemDataSeam; the future SQLite home. Today folds are recomputed on every call (LN-048; DD-055 CQ-02), so no cache exists. |
| F-STO-024 | Client session op store | Keep a client session's ops by chain with seq checks, and serve scans, zone listings and heads. | internal (client) | implemented (code), with divergent validation | client-rs (silently drops duplicates and gaps; never checks `prev`); client-ts (checks `prev` and throws `Equivocation`/`Gap`/`ChainBreak`, which `applyRemote` swallows). **Duplication** of F-STO-002. | CL-013 | none (memory) | sync | Both drop out-of-order ops (ClientWritesPlan §10). Chain rules exist three times with different strictness: node, Rust and TS (CL Obs. 1). |
| F-STO-025 | Client session dump and hydrate | Export a session's op set and rebuild a session from it with chain re-validation; glial replays persisted wire ops into the session at attach. | glial attach, app startup | implemented (code; TS only) | client-ts + glial; client-rs has none | CL-014 | reads glial's IndexedDB instance store (glial-owned) | sync | Locally minted offline ops are skipped because they lack a glade address (GAP-9 §2). See also CLI (TD-153 local client persistence; TP-148 local-first). The rejoin requirement is F-REC-025. |
| F-STO-026 | Client offline outbox | Mark stored ops unsent, re-mint them on the session chain at attach, and ship them. | glial attach | designed-only | glial | CL-015 | would add unsent marks to the glial store | n/a | GAP-11: an offline-first write is durable locally but never replicated. See also CLI (TP-145 pending offline intents; TD-153). Related: F-REC-024. |
| F-STO-027 | Application storage kept outside Glade | Consumers keep their own state outside Glade, with only the node's directory under `GLADE_HOME` and Glade addresses held in app storage, so Glade sees only declared surfaces. | consumer (grazel) / startup | implemented (consumer code) | grazel | CN-009, CN-010 | `<data>/sys` (node), `<data>/files` (suppliers), `<data>/state/grazel.sqlite3` | sync, before spawn | grazel passes no store path, so the node chooses its own location under the instance (grazel/src/lib.rs:267-271). The `(share, glade_id, key)` columns are generated and mostly unused in production (CN-010). The share name is duplicated between the sqlite row and the app file. Instance naming is OPS (see also LN-085, TD-191). |

## recovery (REC)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-REC-001 | Served-store restart replay | Reopen the served store by replaying journals into chains, cutting torn tails, applying checkpoints first, completing rewrites a crash left covered, and reloading proofs. | startup | implemented (code) | legacy | LN-094 | store directory | sync | Cutting torn tails conflicts with the "no truncation" rule of F-REC-013 (RP-006, QC-004, LS-005). The scopes differ, but no document reconciles them. Ops acknowledged but lost in an OS crash are not recovered (F-REC-024). |
| F-REC-002 | Registry restart load with verify-as-ingest | Rebuild the registry from records.json with disk treated as untrusted: verify each record, quarantine bad records and their chain suffix, disable grants on a quarantined policy record, refuse a damaged file. | startup | implemented (code); TD-053 designed-only | legacy | LN-095, TD-053 | records.json (per TD-053 also key files, `local.json` and caches) | sync at boot | TD-053 is filed under STO and moved here. It is broader ("the load path IS the sync path"); its key-permission, self-signature and cache parts are LN-025 (KEY), LN-021 (AUZ) and F-STO-023. TD-053's designed-only status lags the code. Quarantined records are not re-fetched (F-REC-026). Boot ordering is OPS (see also LN-084). |
| F-REC-003 | Post-restart reconvergence | After a restart, renew the `home` and served claims before any peer or client connects, re-pull `home` on each link, and let suppliers reattach and renew. | startup | implemented (code); TD-207 partial | legacy | LN-096, TD-207 | records.json; `~/.glade/sys/` | async | Deferred chains wait for the next connect-time pull, and lost links are never redialed (see also DSC LN-061). Supplier reattach is F-REC-022. |
| F-REC-004 | Independent replica reopen | Reopen from floor and slots: check digest, owner and namespaces, complete or record pending intents, refuse a stranded marker, raise the lease, and replay retained terminals so exact retries recover after SIGKILL. | startup | partial (code: a stranded `observing` marker means Unavailable forever, GRR-001); TP-180 partial (B accepted, Unix LocalProcessRestart) | independent | IN-082, TP-180 | floor + slots | sync; reopen completes before any append or exchange | The trusted floor is read from the floor root itself (F-STO-014). A failed open consumes `DiskHost`'s evidence (records.rs:184; IN Obs. 9). The service-level open is OPS (see also IN-074). |
| F-REC-005 | Full image validation | Check sessions, loss, guards, observations, kernel state and reserves, re-verify every batch cryptographically, and replay committed batches through `step`. | startup, `load`, `recover`, `reconstruct_cut` | implemented (code) | independent | IN-083 | reads image + floor | sync | Cost grows with history and is paid several times per open (IN Obs. 4). The idle report also triggers it (see also OBS IN-081). |
| F-REC-006 | Restore evidence-provider custody | Reload signed session custody and observed policy/time floors into the provider, then rebuild `authorized` and `sealable` for each retained query and re-verify or re-seal it. | startup | implemented (code) | independent | IN-084, IN-086 | image `sessions`, floor `issuance` | sync; a barrier per query | Records assigns provider fields directly (IN Obs. 1). Custody placement (A)/(B) is open. GRR-002, GRR-003. |
| F-REC-007 | Resume in-flight storage attempts | Rebase counters from floors, mark recovery incomplete for unmaterialized intents, re-issue RecoverPlan and Inspect from the core, then re-resolve outstanding storage invocations and resume. | startup, internal | implemented (code) | independent (core + host) | IN-085, IN-088 | image + floor; kernel state | sync host; pure core | GRR-002: unresolved attempts must never become a fabricated Commit or NonCommit. |
| F-REC-008 | Replay settled remote inbox | Re-offer bundles that are settled but not yet retained, if they appear in an earlier full inventory, then re-classify obligations. | startup | partial (code; R5: a refused re-offer leaves the obligation Missing) | independent | IN-087 | image | sync | R5 is open: `Rejected` and `Loss` are never produced (IN Obs. 10). |
| F-REC-009 | Reconstruct and report the replica's full cut | Build a manifest-bound reconstruction request, combine the kernel read cut with guards, loss and obligations, and report combined completeness without clearing sticky incompleteness. | caller (contract), internal | partial (code): reconstruction implemented (IN-089); `complete_local` is used only by an idle console line (IN-066); TP-078 partial | independent | IN-089, IN-066, TP-078 | reads image + floor | sync | IN-066 is re-filed from IN client-api and TP-078 from TP replication-sync; both compute over Records images. "Complete" means a locally observed cut, not global enumeration (IC3-CUT-003). Reporting is OBS (see also IN-081, TP-172). |
| F-REC-010 | Recover an interrupted authority observation | Recover from a crash inside an authority observation without destroying the replica or trusting an older cut, or report a defined restricted outcome. | startup | future (today reopen refuses permanently) | independent | TP-181 | marker, floors, provider custody | unknown | Release-blocking (GDL-059; GRR-001..007). The candidates are an intent/result journal, an authenticated recovery barrier, a restricted recovery mode, smaller scopes and pure replayable verification; none is adopted (GladeReplicaRecoveryProject.md). The marker is F-STO-015. |
| F-REC-011 | Disposable replica replacement | Quarantine an unrecoverable development replica, provision a fresh one and reseed it from authorized peers, without claiming complete recovery. | operator (dev) | designed-only (direction selected in GDL-063; not implemented) | independent | TP-182 | fresh root | stop and join the old work first | Local-only edits may be lost. IN Obs. 9: no repair, reseed or reset path exists today. |
| F-REC-012 | Decide interrupted-receive loss | Decide whether an interrupted guarded receive stays permanent loss or can be repaired. | peer | future (an IC-4 decision before live activation) | independent | TP-185 | guard and loss records | unknown | Today loss is permanent (F-STO-017). Related to GRR-001 but distinct (GladeReplicaRecoveryProject.md). |
| F-REC-013 | Quarantine instead of repair | Quarantine torn, corrupt, conflicting or rolled-back history; never truncate, reset or create a genesis from empty storage. | startup | partial (code: IC-3 refuses and the legacy registry quarantines, but the legacy store cuts torn tails, LN-094); TP-184 designed-only | Raft proof; independent; legacy registry | TP-184 | journals | n/a | Conflicts with F-REC-001. A known-scope join never authorizes a genesis or reset (see also DSC TP-127). |
| F-REC-014 | Raft voter recovery | Validate every voter image and replay the committed prefix and outcomes before serving; never apply the uncommitted suffix. | startup | designed-only (proof implemented) | Raft proof | TP-183 | voter journals | before the RawNode serves | — |
| F-REC-015 | Lost-quorum handling | Stay pending after quorum loss and rejoin only as a new incarnation; never shrink or reset unilaterally. | operator | designed-only | Raft design | TP-186 | configuration | unknown | Preference availability must not authorize voter changes (GladeResourceConsistencyProfiles). |
| F-REC-016 | Restore with clock certainty | Restore kernel state at restart against a forward-only watermark: at or behind the wall gives Ready; a backward wall or unreadable watermark gives Uncertain, with no publish, renew or expiry until resync. | startup | implemented (code) | discover only | DD-086, TD-208 | persisted state, watermark | sync, pure | `restore_fresh` asserts and panics if recovery work exists (model.rs:131-134). The reseed source and first-boot behaviour are undecided. The legacy and independent stacks have no equivalent. Watermark persistence is F-STO-019. |
| F-REC-017 | Recover an uncertain clock | Move from Uncertain to Ready once the wall clock passes the floor plus the resync interval, or on a trusted reseed, then revalidate time-deferred claims. | timer, operator | implemented (code) | discover | DD-087 | `time_deferred` | sync, pure | The source of a trusted reseed is unknown, and the runbook is missing (CQ-12). |
| F-REC-018 | Restore discovery driver from an authenticated snapshot | Authenticate and integrity-check the snapshot, recompute byte accounting, rebase monotonic schedules, merge recovery effects and drain the backlog, or return RecoveryBlocked. | startup | implemented (code; exercised only against a fixture store) | discover | DD-089 | `DurableSnapshot` | sync | There is no production `DurableCommit` (F-STO-007). |
| F-REC-019 | Resume pending appends after restart | Rebuild pending own appends from durable state and retry idempotently by `(slot, generation, intent)`, dropping stale-generation acceptances. | startup | implemented (code) | discover | DD-088, TD-209 | `mine`; host accepted store | retries via Schedule effects | The other stacks have their own retry keys: IC-3 exact retry (F-REC-004) and Raft retry identity (F-CON-018). There is no shared retry identity. |
| F-REC-020 | Resume a client session after reconnect | Answer `Unknown` for ops sent on the dead connection and fail its subscribes, then resend unplaced ops and resume stopped chains as replays complete. | reconnect | partial (code): Rust only; TS has the state machine but no reconnect; ops of unknown fate are not resent, though R7 says to resend them | client-rs; client-ts (state machine only) | CL-072 | none | async | Reconnect itself is TRN (see also CL-046). Supplier-kit reattach is F-REC-022. |
| F-REC-021 | Resume own writer chain after restart | A restarting writer with a stable self-chosen origin continues seq, prev and lamport from its stored or replayed head, or writes to keys unique across restarts, so the node does not refuse it. | glial page reload; consumer supplier restart | implemented (code, per writer) | glial (resume from IndexedDB plus replay, GAP-9); glade-gwz and glade-gyld (run ids unique across restarts, duplicated code); glade-gyld also resumes by subscribing (see also SYN CN-011) | CL-073, CN-007 | glial IndexedDB and the `sessionStorage` origin; node `*.output` chains keyed by run id | sync at attach; the clock is read once per process | CN-007 is filed under STO and moved here. Root cause: a self-asserted stable origin plus persistent chains (CN Obs. 2; CL-001; CN-001). Two tabs sharing one origin fork the chain (GAP-9 residual). See also SYN CL-020. |
| F-REC-022 | Reattach suppliers after a link drop | Re-Hello and re-subscribe every serving after a drop, backing off from 250 ms doubling to 10 s; claims lapse at their lease and are renewed. | link drop | implemented (consumer reliance on the Rust kit) | client-rs supplier kit, as consumers use it | CN-043 | none | the kit's drop-watcher task; retries forever | This is the consumer view of the supplier-kit capability catalogued in SRV (see also CL-064, TD-166); the lane owner may fold it into that entry. A refused first subscribe makes the supplier exit, and grazel never respawns it (CN-036). |
| F-REC-023 | Recover after a refused write | On a refused op, either resume the chain from the node's head and retry once, or drop the rest of the chain. | node refusal | partial (code; two divergent policies) | glade-gyld (resume, one retry); glade-gwz (drops the rest of the run) | CN-044 | node chains | async | Client chain stop and resume is SYN (see also CL-020). glial never acts on refusals (CL-060). |
| F-REC-024 | Re-send a tail the node lost | After a node OS crash loses acknowledged ops, push the client's copies back to the node. | node restart | designed-only (explicitly not built) | none | CL-074 | would need a persistent client store | n/a | With F-STO-001 (no fsync before `Ok`) this is a live loss path: the client's next op is refused as a gap and the chain stops (CL-020). |
| F-REC-025 | Rejoin from snapshot plus increments | Rejoin a share from a snapshot plus incremental ops, without re-registering upstream sources. | client, peer | partial (TD-205: whole-blob shipping is "degenerate sync") | legacy resume gap from heads (see also SYN LN-035); client-ts hydration (F-STO-025) | TD-205 | snapshot | async | GLA-041, GLA-042. |
| F-REC-026 | Heal corrupt records from replicas | Reject tampered or corrupt records with their chain suffix, quarantine the evidence, and fetch replacements from peers. | startup, peer | partial (code: quarantine at load, LN-095; rejected chains are reported but not re-fetched, LN-037); TD-210 designed-only | legacy | TD-210 | quarantine | async | `SyncOutcome` says a caller should re-fetch from another peer, but none does (peer.rs:384-388). |
| F-REC-027 | Takeover and host migration | Survive disconnect, reconnect, takeover and host migration while preserving identity and effective interest, including primary loss mid-stream and generation rollover. | internal | designed-only (requirement only) | none beyond ServeClaim epochs | TD-206 | control records | n/a | GLA-040, GLA-043, GLA-044. Candidate mechanisms: F-CON-006 and F-CON-019. |
| F-REC-028 | Lossless stream reattach | Reattach to a live stream by replaying from a cursor and splicing onto the live tail by offset and generation, with no duplicates or gaps. | client | designed-only | none | TD-211 | scrollback log | n/a | Terminal design (D9). A truncation appears as a generation bump. |
| F-REC-029 | System-level revocation recovery | Handle revoked roots, issuers, provider and facet definitions, compromised policy versions and conflicting system declarations, keeping diagnostics. | operator | future | none | TD-212 | n/a | n/a | GladeBootstrapModel lists what must be defined but gives no mechanism. |
| F-REC-030 | Share fork escape | When governance of a share is lost, copy the ops you hold into a new share with new policy. | owner | designed-only | none | TD-213 | new share | n/a | The old identity stays behind (GladeAuthzModel §3a). |

## consensus-exclusive (CON)

| ID | Function | Description | Actor / trigger | v1 status | Variants in v1 | Sources | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F-CON-001 | Mint a workspace serve claim | To serve a workspace, append a WorkspaceEntry and a leased ServeClaim at a new epoch and join the renewal set; follow instead when another owner is known. | startup (app `workspace` lines), client (`workspace.create`), node command | implemented (code: legacy; discover kernel with fixture host) | legacy (epoch = highest seen + 1, no grant, local view only); discover (`Advertise{Initial}` with `grant_ref`, `Append` draft, Pending in `mine`). **Duplication**: the record families share names but not encodings (SP-R4). | LN-045, CN-014, DD-027, TD-117 | legacy records.json and served store `dir.workspaces`, `dir.claims`; discover `mine` and signed ops | legacy async under the directory lock; discover pure kernel plus host effects | TD-117 is re-filed from TD discovery-membership. It is not a quorum election: it cannot see an owner absent from the local view, and there is no ownership-transfer protocol (claims.rs:20-23, 273-278). CN-014: deployment chooses the holder by which node loads the app file. Discover has no production command issuer (DD-064). See also RES (DD-046, TD-111) and ADM (LN-097). |
| F-CON-002 | Home claim | Serve `home` from adoption at the epoch of the node's first-boot claim, and renew it with the other claims. | startup, timer | implemented (code) | legacy | LN-047 | records.json | async | The epoch never moves (claims.rs:32-34). The first-boot claim is DSC (see also LN-058). |
| F-CON-003 | Renew a claim lease | Renew each held claim before expiry with the same identity and epoch and a later expiry; otherwise let it lapse by the reader's clock. | timer | implemented (code, legacy); partial (discover: kernel only, with no renewal timer or `Renew` command in the adapter); TD-078 partial | legacy (`Renewal` task: default lease 5 min, renew 100 s, `--lease-ms` 3 s to 1 h); discover (kernel renewal, host policy absent) | LN-046, DD-029, TD-078 | legacy records.json and served store `dir.claims`; discover `mine` | async task; never ends on the hand-written root; wall clock for expiry | Docs disagree with code: GladeSupplierModel §6 records the F1 gap (no production renewal), but the code renews; SP-C2 cites 30 s renewed every 10 s, but the code defaults to 5 min and 100 s (TD Obs. 7). Each legacy renewal rewrites records.json (F-STO-004). Each discover renewal adds a `mine` entry that is never removed (CQ-01). Exhausted discover storage stops renewal (F-STO-010). |
| F-CON-004 | Select the claim holder | Name the single live claim that holds a share or slot. | internal (routing, serving, every kernel step) | implemented (code) | legacy (highest live epoch, then lower node id; expiry at the reader's clock; three implementations: registry fold, served-store fold, last claim ignoring expiry); discover (max `(epoch, claim_id)` over live, grant-authorized claims; INV-D3). **Duplication.** | LN-048, DD-031, TD-080, TD-115 | reads registry or served store `dir.claims`; discover retained set | legacy sync linear scan per call; discover pure | TD-115 is re-filed from TD discovery-membership (it folds `dir.claims`). The documents give three winner rules: highest epoch (node), `(epoch, claim_id)` with a grant (discovery), and conflicts surfaced as MV data (GladeWorkspaceDirectory §4) (TD Obs. 2). `Server::serves` reads the registry, while routing reads the served store (claims.rs:288-292; mesh/route.rs:52-55). Routing is DSC (see also LN-059, DD-055, DD-056, TD-116). |
| F-CON-005 | Judge lease expiry | Treat a claim as expired once the effective wall clock plus skew passes its lease, reject leases beyond the maximum at ingest, and defer judgement while the clock is uncertain; rollback never resurrects a claim. | internal | implemented (code: discover); the legacy node judges expiry with direct `now_ms()` and has no uncertain state | discover; legacy inline in F-CON-004 | DD-033, TD-121 | none (reads the watermark) | sync, pure | TD-121 is re-filed from TD discovery-membership. Defaults are 5 s, 1 h and 30 s (GladeDiscoveryDesign §2). While the clock is uncertain the answer is `NoClaim`, with no distinct answer (SP-C2; see also DSC TD-118). |
| F-CON-006 | Grant-authorized slot takeover | Take over a slot only with a live `takeover` grant scoped to `(slot, supersedes)` from the owner or exec-grant issuer, at epoch = winner + 1 with a fresh identity. | operator | implemented (code: discover kernel only) | discover; the legacy node has no takeover or transfer (claims.rs:20-23) | DD-030 | `mine` | sync, pure | There is no production issuer (DD-064). The takeover requirement is F-REC-027. GladeWorkspaceDirectory pairs takeover with lock fencing (F-CON-012). |
| F-CON-007 | Forward writes to the claim holder | Send a client op on a share held elsewhere to the holder, which decides it only while its fold names it holder; relay the answer, land an accepted op locally, and answer `UnknownShare` after 12 s. | client, peer | implemented (code) | legacy | LN-049 | both nodes' served stores | async; a pending queue per forward (unbounded) | A forwarded `Ok` covers two nodes and neither fsyncs (RA §3; F-STO-020). TD-063 records cross-node writes as partial, which lags the code. The write grant check is AUZ (see also LN-014). |
| F-CON-008 | Derived-service instance claim and loser teardown | Advertise a leased, monotonic-epoch `ServiceInstanceClaim` on `svc` per `(def_ref, compute_key)` for global dedup; mark losing, expired or revoked local claims Lost and emit Teardown. | service manager; internal (every step, restore) | implemented (code: discover kernel); TD-086 partial (spawning not built) | discover | DD-028, DD-032, TD-086 | `mine`; retained set | sync, pure; Teardown effect | One Teardown covers many generations (CQ-08), and every step runs a full projection (CQ-02). `ServiceManager` has no implementation (see also DSC DD-058; SRV TD-175). Execution authority is AUZ (see also DD-007). |
| F-CON-009 | Exchange instance and attempt claims | Claim one request attempt under an owner term (claimed, released, stale, uncertain) and renew leased instances; on expiry mark the claim stale, reopen the instance and record possible side effects. | provider, timer | designed-only | none | TD-081, TD-082 | ClaimRecord; lease records | lease; renewal timer | Conflicts with the built correlated `ExchangeReq`/`ExchangeRes` contract (TD Obs. 1). |
| F-CON-010 | Controller partition ownership | Hold an owner term or lease per controller partition; only the owner publishes decisions, and others take over when the lease expires. | controller | designed-only | none | TD-083 | decision records | lease | The election protocol and owner-term format are open. See also ADM (TD-214..TD-223). |
| F-CON-011 | Epoch-fenced driver slot handoff | Fence a 1:1 input channel by `driver_epoch`; a handoff advances it atomically, stale-epoch input fails closed, and the host does not migrate. | client (owner session) | designed-only | none | TD-084 | session record | atomic handoff | It reuses the takeover shape. The B1 provider attach epoch is the same pattern (see also SRV TD-164, CL-009). |
| F-CON-012 | Fence external effects by workspace lock | Publish a serve claim only while holding the local workspace lock, and fence an old provider at the resource by epoch using supplier-host epochs and takeover grants. | node, supplier | designed-only (no code row in the LN, CL or CN surveys); TP-100 records partial from GPI-10/R16 (unverified) | unknown | TD-079, TP-100 | `workspace.lock` | lock held while serving | GDL-005 is open. Raft does not make filesystem or build effects safe (GladeRaftAdoptionContract §3). |
| F-CON-013 | Fenced single ownership per resource | Give side-effectful execution one owner at a time under a monotonic ownership term, detect stale and duplicate owners, and choose the ownership mechanism per resource. | owner, internal | designed-only (TD-077); future (TP-103); only `ServeClaim.epoch` realizes any of it today | legacy epoch only | TD-077, TP-103 | control records | n/a | The mechanism choices are stable binding, cooperative transfer, consensus ordering, consensus leases and common arbitration (GDL-050, GDL-051). Exclusive-owner failover must not be applied to every resource (GladeResourceConsistencyProfiles). |
| F-CON-014 | Exclusive process ownership of durable roots | Hold an exclusive OS lock on an instance or replica root for the process lifetime, so one process owns it and later state is bound to that lease. | startup | implemented (code); TD-055 designed-only | legacy `instance.lock` (records the pid); independent `flock` on both roots plus a floor lease raised on every open. **Duplication** with `legacy-store.lock` (OPS) and the Raft proof file lock (F-STO-021). | LN-050, TD-055, IN-054 | `<instance>/instance.lock`; `root.lock`, floor `lease` | held by `Boot`, or for the process lifetime | TD-055 is filed under STO and moved here. Single host only: the independent stack has no holder or cross-node exclusivity (IN-054). Off Unix the path-identity check is a named gap (sysdir.rs:558-562); IC-3 is Unix only. The per-operation re-check is F-STO-013. |
| F-CON-015 | Serialize independent exchange and local append | Admit one exchange round or one local append at a time per replica; others are answered busy. | peer round, client | implemented (code) | independent | IN-055 | none (memory) | `tokio::Mutex` with `try_lock` | `exchange_active` is written but never read (node.rs:138). Busy backoff is SYN (see also IN-051). |
| F-CON-016 | Single-writer (SWMR) surface | Accept one origin per `(share, glade_id, key)` on a swmr surface, validating a versioned `[version][action]` envelope before send or apply; an advanced epoch alone admits no other writer. | client write and receive, supplier, node | implemented (code: node enforcement in store.rs:376-403, LN-056) | node enforcement; envelope copies in wire-rs, client-ts and glial; glial adds a pre-send writer check. **Duplication** (three envelope copies). | TP-101, CL-029 | records (chains) | sync | The enforcing code is LN-056, which is filed under RES and not consumed here. SWMR writer identity is "the authenticated `Op.origin`" (wire/swmr.rs:3), but the client origin is unauthenticated (CL-001). Delivery is SYN (see also TD-074, CL-027). |
| F-CON-017 | Protected ordering through consensus | Serve exclusively coordinated resources through a selected consensus authority: order protected commands and outcomes through Raft, and give a receipt only after a data-bearing quorum and ordered application. | client via leader | designed-only (proof: Q1a–Q3 accepted; Q4-B..E open) | Raft proof only | TP-090, TD-085 | Raft log; application state | async; persist before messages or receipts (RP-008) | GDL-052 selects Raft only as the qualification direction. BuyBuildMatrix D-06 still says no Raft on the critical path; the amendment is only proposed (TP Obs.). Appearance as the first consumer must be reconsidered (GladeResourceConsistencyProfiles). Raft is also a candidate for authoritative revocation (see also AUZ TP-026). |
| F-CON-018 | Exact retry and outcome recovery | Bind retry identity to scope, principal, request id and command digest, and return the original outcome before any current-state rejection; a lost reply stays unknown. | client | designed-only (proof implemented) | Raft proof | TP-091 | retained outcomes | a lost reply stays unknown | RA-004, QM-002, BG-007. The analogues F-REC-004 and F-REC-019 use different retry keys. |
| F-CON-019 | Resource home movement | Move a resource's home through ordered BeginMove/Activate with a committed cut and verified successor readiness. | operator, internal | designed-only | Raft proof (atomic fixture Move only) | TP-092 | home; generation | ordered | See also F-REC-027. |
| F-CON-020 | Retirement fence | Retire an incarnation with an ordered durable fence: later writes are refused, and exact retries still recover. | owner | designed-only (proof implemented) | Raft proof | TP-093 | tombstones | ordered | The legacy store seal is the legacy analogue (see also OPS LN-087, TP-164). |
| F-CON-021 | Raft membership change | Admit a learner by authorized intent, catch it up completely, promote it via joint consensus and leave separately, with at most one pending transition. | operator, growth policy | designed-only (proof Q3a accepted) | Raft proof | TP-094 | configuration intents and receipts | ordered; one pending transition | HomeInUse refusals apply. Growth delegation is DSC (see also TP-128); separate host, voter and requester rights are AUZ (see also TP-031). |
| F-CON-022 | Complete snapshots | Checkpoint all application, policy, outcome and configuration history, and validate it by replay before install. | internal (voter) | designed-only (proof Q3b accepted) | Raft proof | TP-095 | checkpoint images | publish before serving | Image storage is F-STO-021. |
| F-CON-023 | Automatic election with owned sources | Run the upstream election algorithm driven only by instance-owned entropy, clock and work, with explicit advance, drive and stop. | internal (timer) | designed-only (B0 scaffold: refusing providers, 20 RED cases) | Raft carrier comparison (raft-rs, openraft) | TP-096 | none | explicit advance, drive and stop | Both carriers read ambient randomness and time and need source patches (BC-003; TP Obs.). The carrier choice (B3) is open. |
| F-CON-024 | Raft bootstrap and cardinality | Create a group from one retained signed genesis and support 1, 2, 3 or more voters, each with named receipt and failure profiles. | owner | designed-only | Raft design | TP-097 | genesis intent; configuration | unknown | GDL-053; 14 test obligations are future. Genesis custody is KEY (see also TP-047); known-scope join is DSC (see also TP-127). |
| F-CON-025 | Current-state read barrier | Serve a read that claims current state only after a quorum-confirmed log barrier and local apply. | client | future | Raft | TP-098 | none | waits or refuses | The owner decides whether the first profile needs it. See also CLI TD-154 and OBS TP-171. |
| F-CON-026 | Frontier-labelled cached reads | Serve permitted cached reads without a quorum, labelled with their application frontier. | client | designed-only | Raft | TP-099 | local state | sync | RA-007, BG-012, RC-006. |
| F-CON-027 | External effect sinks (M3-E) | Atomically enforce generation and sequence at an external effect sink, deduplicate, and retain outcomes. | supplier | future | none | TP-102 | outbox; sink state | unknown | Excluded from every current Raft profile (RA-008). Publication recovery is SRV (see also TP-152). |

## Coverage table

Every source row consumed by this file. "Re-filed" marks rows taken from a category
outside this group; "moved" marks rows moved between STO, REC and CON.

| Survey ID | Merged ID | Note |
| --- | --- | --- |
| LN-027 | F-STO-001 | |
| LN-028 | F-STO-002 | |
| LN-029 | F-STO-003 | |
| LN-030 | F-STO-004 | |
| LN-031 | F-STO-006 | |
| LN-032 | F-STO-005 | |
| LN-033 | F-STO-008 | |
| LN-034 | F-STO-009 | |
| LN-045 | F-CON-001 | |
| LN-046 | F-CON-003 | |
| LN-047 | F-CON-002 | |
| LN-048 | F-CON-004 | |
| LN-049 | F-CON-007 | |
| LN-050 | F-CON-014 | |
| LN-094 | F-REC-001 | |
| LN-095 | F-REC-002 | |
| LN-096 | F-REC-003 | |
| IN-023 | F-STO-013 | |
| IN-024 | F-STO-013 | |
| IN-025 | F-STO-012 | |
| IN-026 | F-STO-012 | |
| IN-027 | F-STO-012 | |
| IN-028 | F-STO-015 | |
| IN-029 | F-STO-010 | |
| IN-030 | F-STO-016 | |
| IN-031 | F-STO-016 | |
| IN-032 | F-STO-016 | |
| IN-033 | F-STO-015 | |
| IN-034 | F-STO-007 | |
| IN-035 | F-STO-007 | |
| IN-036 | F-STO-017 | |
| IN-037 | F-STO-017 | |
| IN-038 | F-STO-017 | |
| IN-039 | F-STO-017 | |
| IN-040 | F-STO-017 | |
| IN-041 | F-STO-017 | |
| IN-042 | F-STO-004 | |
| IN-054 | F-CON-014 | |
| IN-055 | F-CON-015 | |
| IN-066 | F-REC-009 | re-filed from IN client-api |
| IN-077 | F-STO-010 | re-filed from IN lifecycle-ops |
| IN-082 | F-REC-004 | |
| IN-083 | F-REC-005 | |
| IN-084 | F-REC-006 | |
| IN-085 | F-REC-007 | |
| IN-086 | F-REC-006 | |
| IN-087 | F-REC-008 | |
| IN-088 | F-REC-007 | |
| IN-089 | F-REC-009 | |
| CL-013 | F-STO-024 | |
| CL-014 | F-STO-025 | |
| CL-015 | F-STO-026 | |
| CL-029 | F-CON-016 | |
| CL-072 | F-REC-020 | |
| CL-073 | F-REC-021 | |
| CL-074 | F-REC-024 | |
| CN-007 | F-REC-021 | moved from STO |
| CN-008 | F-STO-011 | |
| CN-009 | F-STO-027 | |
| CN-010 | F-STO-027 | |
| CN-014 | F-CON-001 | |
| CN-043 | F-REC-022 | |
| CN-044 | F-REC-023 | |
| DD-017 | F-STO-010 | |
| DD-018 | F-STO-006 | |
| DD-019 | F-STO-007 | |
| DD-020 | F-STO-019 | |
| DD-021 | F-STO-018 | |
| DD-022 | F-STO-018 | |
| DD-023 | F-STO-008 | |
| DD-027 | F-CON-001 | |
| DD-028 | F-CON-008 | |
| DD-029 | F-CON-003 | |
| DD-030 | F-CON-006 | |
| DD-031 | F-CON-004 | |
| DD-032 | F-CON-008 | |
| DD-033 | F-CON-005 | |
| DD-054 | F-STO-011 | re-filed from DD resource-model |
| DD-080 | F-STO-007 | re-filed from DD lifecycle-ops |
| DD-086 | F-REC-016 | |
| DD-087 | F-REC-017 | |
| DD-088 | F-REC-019 | |
| DD-089 | F-REC-018 | |
| TD-051 | F-STO-004 | |
| TD-052 | F-STO-005 | |
| TD-053 | F-REC-002 | moved from STO |
| TD-054 | F-STO-023 | |
| TD-055 | F-CON-014 | moved from STO |
| TD-056 | F-STO-007 | |
| TD-057 | F-STO-006 | |
| TD-058 | F-STO-010 | |
| TD-059 | F-STO-008 | |
| TD-060 | F-STO-011 | |
| TD-061 | F-STO-011 | |
| TD-062 | F-STO-022 | |
| TD-077 | F-CON-013 | |
| TD-078 | F-CON-003 | |
| TD-079 | F-CON-012 | |
| TD-080 | F-CON-004 | |
| TD-081 | F-CON-009 | |
| TD-082 | F-CON-009 | |
| TD-083 | F-CON-010 | |
| TD-084 | F-CON-011 | |
| TD-085 | F-CON-017 | |
| TD-086 | F-CON-008 | |
| TD-115 | F-CON-004 | re-filed from TD discovery-membership |
| TD-117 | F-CON-001 | re-filed from TD discovery-membership |
| TD-121 | F-CON-005 | re-filed from TD discovery-membership |
| TD-205 | F-REC-025 | |
| TD-206 | F-REC-027 | |
| TD-207 | F-REC-003 | |
| TD-208 | F-REC-016 | |
| TD-209 | F-REC-019 | |
| TD-210 | F-REC-026 | |
| TD-211 | F-REC-028 | |
| TD-212 | F-REC-029 | |
| TD-213 | F-REC-030 | |
| TP-050 | F-STO-004 | |
| TP-051 | F-STO-022 | |
| TP-052 | F-STO-006 | |
| TP-053 | F-STO-018 | |
| TP-054 | F-STO-020 | |
| TP-055 | F-STO-021 | |
| TP-056 | F-STO-021 | |
| TP-057 | F-STO-014 | |
| TP-058 | F-STO-012 | |
| TP-059 | F-STO-016 | |
| TP-060 | F-STO-010 | |
| TP-077 | F-STO-017 | re-filed from TP replication-sync |
| TP-078 | F-REC-009 | re-filed from TP replication-sync |
| TP-090 | F-CON-017 | |
| TP-091 | F-CON-018 | |
| TP-092 | F-CON-019 | |
| TP-093 | F-CON-020 | |
| TP-094 | F-CON-021 | |
| TP-095 | F-CON-022 | |
| TP-096 | F-CON-023 | |
| TP-097 | F-CON-024 | |
| TP-098 | F-CON-025 | |
| TP-099 | F-CON-026 | |
| TP-100 | F-CON-012 | |
| TP-101 | F-CON-016 | |
| TP-102 | F-CON-027 | |
| TP-103 | F-CON-013 | |
| TP-180 | F-REC-004 | |
| TP-181 | F-REC-010 | |
| TP-182 | F-REC-011 | |
| TP-183 | F-REC-014 | |
| TP-184 | F-REC-013 | |
| TP-185 | F-REC-012 | |
| TP-186 | F-REC-015 | |

**Left in their own groups on purpose (see also, not consumed here):** LN-056
(RES; SWMR enforcement code), LN-087 and TP-164 (OPS; legacy store seal), IN-073,
IN-074, IN-075 and TP-163 (OPS; provisioning, open, close), LN-084 and LN-086
(OPS), DD-037 (RES; retention declaration), TD-066, TD-071, TP-074, IN-049, LN-040,
CL-020 and CN-011 (SYN), TD-154, TD-153, TP-145, TP-148 and CL-052 (CLI), TP-171,
TP-172 and IN-081 (OBS), CL-064, TD-166 and TP-152 (SRV), LN-059, DD-055, DD-056,
TD-116, TP-124, DD-059, TP-127 and TP-128 (DSC), TP-026 and TP-031 (AUZ), and
TP-047 and LN-026 (KEY).

## Cross-survey findings

1. **The acknowledgement rule is broken on the hot path.** Durable local
   acceptance is required (SP-L1; TD-057, TP-052, GDL-043) and implemented for
   records.json (LN-031) and discover (DD-018). The legacy served store, however,
   answers `Ok` before any fsync (LN-027, LN-072; store.rs:713-719), and a forwarded
   `Ok` covers two nodes (LN-049; RA §3). The client recovery that would make up
   for it, re-sending a tail the node lost, is designed but not built (CL-074).
   Merged: F-STO-001, F-STO-006, F-CON-007, F-REC-024.
2. **Receipts mean four different things, and no module owns the taxonomy.** They
   are legacy `Ok`, IC-3 `LocalProcessRestart`, discover durable acceptance and the
   Raft data-quorum receipt (TP-054). RC-004 requires honest disclosure (TD-154),
   and consumers already depend on the legacy meaning (CN Obs. 5). Merged:
   F-STO-020.
3. **Persistence is implemented through five unreconciled contracts, and all of
   them rewrite whole state.** They are `StoreApi`/`SnapshotStore` (LN-030,
   IN-042), discover `DurableCommit` and its draft
   `DurableOperationStore`/`AcceptanceJournal` (DD-019, DD-021, DD-022), the IC-3
   paired image host (IN-027, IN-034), and the Raft `DurableStore` and
   `CheckpointStore` (TP-055, TP-056). Every one writes the whole state per
   change: records.json on every renewal (registry.rs:748), the IC-3 image per
   kernel event (IN Obs. 3), and the discover snapshot per event (CQ-06). Merged:
   F-STO-004, 007, 012, 018, 021.
4. **Claim ownership has two record families and three winner rules.** The legacy
   node picks the highest epoch, then the lower node id, with no grant and in three
   implementations (LN-048). Discover uses `(epoch, claim_id)` with an
   owner-rooted grant (DD-031, TD-080). GladeWorkspaceDirectory surfaces conflicts
   as MV data (TD Obs. 2). The two `ServeClaim` encodings cannot represent each
   other (SP-R4; DD-006). Takeover exists only in discover (DD-030), which no
   production code depends on (DD-064). Merged: F-CON-001, 004, 006.
5. **Design documents lag the code in this area.** Claim renewal is called
   unbuilt (GladeSupplierModel §6 F1) and given 30 s/10 s timing (SP-C2), while
   LN-046 renews at 5 min/100 s (TD-078). Compaction is called future (TD-059),
   but claims compaction is built (LN-033). The instance lock, load validation
   and retained-byte ceiling are designed-only in TD-055, TD-053 and TD-058, but
   built in LN-050, LN-095 and DD-017. Merged: F-CON-003, F-STO-008, F-CON-014,
   F-REC-002, F-STO-010.
6. **Most durable history can never be compacted, and retention is unenforced.**
   IC-3 budgets are finite, with fixed image capacity and no GC (IN-077, IN-026,
   TP-060). Discover `mine` entries and rounds are never pruned (DD-019, DD-029;
   CQ-01, CQ-03). The legacy node compacts only `dir.claims` (LN-033). Retention is
   declared but not enforced (TD-060, DD-054; GC-4), yet consumers keep their
   records of record only in Glade logs (CN-008). TP-060 ("refuse rather than
   evict") and TD-060 (per-class eviction) are not reconciled. Merged: F-STO-008,
   010, 011.
7. **Independent-stack recovery only refuses, and the legacy store truncates
   instead of quarantining.** A stranded `observing` marker makes the replica
   unavailable forever (IN-028, IN-082; GRR-001). An interrupted receive is
   permanent loss (IN-040, TP-185). No repair, reseed or reset path exists (IN-089;
   IN Obs. 9). The designed replacements are still future or designed-only
   (TP-181, TP-182). Meanwhile the legacy store cuts torn tails at restart
   (LN-094), against the quarantine-not-truncate rule (TP-184; RP-006, LS-005).
   Merged: F-STO-015, F-STO-017, F-REC-001, 004, 010, 011, 012, 013.
8. **The IC-3 anti-rollback floor anchors itself.** TP-057 requires a trusted floor
   that is not derived from the files it protects, but IC-3 reads
   `expected_floor` from the floor root itself (IN-082; records.rs:176). Floor
   ownership is GRR-007, and RA-011 is open. Merged: F-STO-014, F-REC-004.
9. **Exclusive local ownership is implemented three times, all single-host.** The
   locks are `instance.lock` (LN-050), `root.lock` with a floor lease (IN-054) and
   `legacy-store.lock` (LN-087, TP-164); the Raft proof adds a fourth (TP-055). Each
   has Unix-only or named portability gaps (sysdir.rs:558-562; IN-023). No stack
   has cross-node exclusivity; that is left to Raft (TP-090), which has no Glade
   code. BuyBuildMatrix D-06 still says no Raft on the critical path (TP Obs.).
   Merged: F-CON-014, F-CON-017.
10. **Only discover has restart-safe time.** It has a forward-only watermark and
    an Uncertain clock state (DD-020, DD-086, DD-087, TD-208). The legacy node
    judges lease expiry and peer bindings with direct `now_ms()` reads (LN-046,
    LN-005, LN-059). The independent stack runs on a fixed provisioned cut (IN-007).
    Neither can detect clock rollback across a restart. Merged: F-STO-019,
    F-REC-016, F-CON-003, F-CON-005.
