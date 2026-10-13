# G* Decision Log

Status: working draft

Purpose: record unresolved architecture decisions for the current authoritative
G* design work.

## Usage Rule

- Open decisions stay here until resolved.
- When resolved, record the chosen outcome and rationale here.
- Supporting detail MAY live in architecture documents, but the decision status
  MUST be visible here.

## Open Decisions

| ID | Topic | Current Question | Status |
| --- | --- | --- | --- |
| `GDL-001` | Share container | Is a `Share Scope` always exactly one `GraphSpace`, or can one share intentionally span multiple graph spaces? | open |
| `GDL-002` | Interest aggregation | How are contributions from multiple sessions combined into one effective `Interest Spec` for a mutable source? | open |
| `GDL-003` | Progressive delivery envelope | What is the canonical shared-state shape for progressive source delivery, including generation boundaries, partial values, loading, stale, and error state? | open |
| `GDL-004` | Delegated references | How are agent-visible references represented, narrowed, and revoked without exposing full private session state? | open |
| `GDL-005` | Primary ownership control | What exact control-state structure selects and transfers primary ownership for upstream registration and side-effectful taps? | open |
| `GDL-006` | Exchange observation and retention | How are response observation confirmation, attempt retention, and diagnostic garbage collection represented in the Glade exchange model? | open |
| `GDL-007` | Declaration validation | What canonical declaration envelope, signature scheme, policy reference, and capability proof format make declarations independently verifiable across JS/TS and Python peers? | open |
| `GDL-008` | Genesis authority | Who can create, update, rotate, or revoke genesis bundles for an environment or workspace in p2p-first Glade? | open |
| `GDL-009` | Capability revocation | What guarantees are required when revoking delegated or workspace capabilities, especially for offline peers and cached local replicas? | open |
| `GDL-010` | Metadata exposure | Which declaration-envelope fields, workspace ids, share ids, provider claims, and transport topics are allowed to be visible to relay-only peers? | open |
| `GDL-011` | P2P v1 topology | Which libp2p mechanisms are required for v1 declaration replication, live channels, provider discovery, and relay-only participation? | open |
| `GDL-012` | Instance retention | What retention defaults apply to ephemeral exchange instances, terminal live-channel logs, diagnostics, observations, and abandoned leases? | open |
| `GDL-013` | Bootstrap and self-provisioning | What exact bootstrap kernel, genesis format, system declaration versioning, and mandatory-feature negotiation are required before Glade can provision higher Glade behavior safely? | open |
| `GDL-014` | Provider placement and affinity | How are provider groups, provider instance leases, session affinity, work assignment, failover, and provider-local state migration declared and resolved? | open |
| `GDL-015` | Application definition sharing | How are application definition collections stored, versioned, imported, trusted, and shared across genesis or system declaration spaces? | open |
| `GDL-016` | Provisioning authority | Which principals may define services, deploy services, publish routes, assign sessions, and grant provider capabilities in a p2p-first system? | open |
| `GDL-017` | Application manager coordination | Can multiple application managers coordinate one environment, and if so what ownership, election, or partition behavior keeps provisioning decisions consistent? | open |
| `GDL-018` | Scale modes and hot paths | Which runtime views, queues, indexes, and sharding boundaries are allowed at each scale mode while preserving declaration semantics? | open |
| `GDL-019` | Declaration package format | What exact source layout, canonical signed representation, generated binding strategy, and package dependency model should declaration packages use? | open |
| `GDL-020` | Definition schema language | Which schema language, canonical runtime form, and code-generation pipeline should define Glade declarations across Python and TypeScript? | open |
| `GDL-021` | Declaration DSL | What grammar, canonical IR, import model, comment/hash behavior, and generated binding conventions should the Glade declaration DSL use? | open |
| `GDL-022` | Distributed control plane | What controller partitioning, owner-term, lease, admission, placement, quota, health, route-index, and split-brain rules make the cluster-control problem safe as a distributed Glade application? | open |
| `GDL-023` | Control-plane console | What projection schema, metadata redaction policy, operator-intent model, and UI/service boundary make provisioning visible without making the console a hidden source of truth? | open |
| `GDL-024` | Developer golden path | What exact GripLab vertical slice proves mock tap to generated Glade endpoint to provider-backed tap to console visibility without UI rewrite? | open |
| `GDL-025` | Frankenapp silver path | What minimum connector, identity, consent, audit, and cross-app link model proves application composition without blocking the GripLab golden path? | open |
| `GDL-026` | Source handles and view binding | What canonical handle shape binds a source instance to its commands, live channels, logs, materialized views, route keys, replay cursors, provider instance, and owner term? | open |
| `GDL-027` | Legacy-to-Glade adapters | How do legacy snapshot streams, request methods, and service subscriptions declare whether they are canonical Glade flows or compatibility adapters into target flow semantics? | open |
| `GDL-028` | Terminal output cursor and ordering | Which cursor forms are allowed for terminal output logs across provider-sequenced, byte-offset, content-id, and causal-head substrates, and how are they exposed to generated taps? | open |
| `GDL-029` | Grip share advertisement format | What exact canonical record kind, DSL syntax, source-map metadata, and generated binding behavior should represent Grip Share advertisements? | open |
| `GDL-030` | Shared versus session-local inputs | How should an advertised input Grip distinguish personal session state from shared collaboration focus without forcing UI rewrites? | open |
| `GDL-031` | Node trust and placement | Is node trust the operator relation (node keys chain to operator principals; `replica.hold`/`session.host` as placement verbs in share policy)? Proposed in `glade/GladeAuthzModel.md` §7a; demonstrated by ggg-viz s-tenant / s-local-guest / INV-5. | **ratified 2026-07-07** |
| `GDL-032` | Discovery layering and session placement | Are the layers fixed as: session placement (web bootstrap) → service discovery (folds over shares) → node discovery (iroh), never merged? Proposed in `glade/GladeWorkspaceDirectory.md` §7b; demonstrated by ggg-viz s-roam. | **ratified 2026-07-07** |
| `GDL-033` | Authn-method policy ownership | Is the set of acceptable authn methods (and the attenuation of operator-vouched sessions) the USER's replicated data rather than operator config? Proposed in `glade/GladeAuthzModel.md` §7b. | **ratified 2026-07-07** |
| `GDL-034` | Ownership and administration | Creation-mints-the-root (no revocable record), ancestry-based admin revocation (no sibling removal; quorum opt-in), and the governance/access split (`admin.revoke` cooperative over user grants, hierarchical over admin chains). Proposed in `glade/GladeAuthzModel.md` §3a; demonstrated by ggg-viz s-admin. | **ratified 2026-07-07** (spelled out 2026-07-05) |
| `GDL-035` | Glial client runtime | Is glial the client-side kernel: local persistence FIRST (glade optional, configured-in), taut-shape-aware assembly inside glial, rich incremental change events (consumer chooses delta vs whole-refresh against live UI state), taps as thin declared conduits with no direct tap→glade coupling, and `glade-decl` as the shared leaf module? Stated by Gianni 2026-07-05; proposed in `glial/GlialClientRuntime.md` + `glade/GladeDeclSurface.md`; stack traces s-stack-*. | **ratified 2026-07-07** |
| `GDL-036` | System-data storage seam | Defer registry/gryth-data storage design behind two seams: RegistryApi (queries-over-fold + record appends with origin attribution — NEVER get/set-config-object) and StoreApi (whole-state taut-message blob now → SQLite engine later; SQLite is a store engine, never the replication mechanism — replication stays ops). Stated by Gianni 2026-07-06; pinned in `glade/GladeSystemDataSeam.md`; the atlas is the regression net (no rung may change a trace). | **ratified 2026-07-07** |
| `GDL-037` | App/substrate split + `.glade` re-scope | Base glade is app-agnostic (transport, endpoint discovery, ephemeral endpoint management, ACL enforcement, `~/.glade/sys` persistence — all runtime-record-driven); applications (grazel = gryth's) declare endpoint productions in `<app>.glade` — data-only cross-language declarations (glade ids, shapes, key types) + ACL seeds that COMPILE TO grant records (fold stays the only runtime authority). Dynamic grip-context-graph sharing deferred as a glial-grip mechanism (rides BindingDecl-as-record; enables headless AI clients; GDL-004/GDL-030). Stated by Gianni 2026-07-06; pinned in `glade/GladeDeclSurface.md`. | **ratified 2026-07-07** |
| `GDL-038` | Management surface = ordinary bindings | Glade-specific management endpoints (ACLs, users, node CRUD) are NOT a privileged plane: reads = subscriptions to system shares, writes = the same record-appends, effects = admin/lifecycle verbs — all through glade→glial→grip, declared in base glade's own `glade-sys.glade`. Management UIs are ordinary grip apps holding grants (GDL-023 collapsed to user scale). Confirmed with Gianni 2026-07-06; pinned in `glade/GladeDeclSurface.md`. | **ratified 2026-07-07** |
| `GDL-040` | Supplier vocabulary + endpoint repo naming | **RULED 2026-07-11**: a **supplier** is the authority-side module standing behind one or more declared surfaces and answering for them — the counterpart of a tap (drip-irrigation register: suppliers feed the mainline, taps draw at the ends); registered as "glade suppliers". Distinct from `ServiceDefinition` (dynamic instantiated computations). Repos say WHAT, terminology says ROLE: `glade-terminal`, `glade-chat`, … (never `supplier-*`). Attachment model (wire-attached session, R4's provider mechanism) is GLP-0006 P00-a's working assumption to confirm. | ruled |
| `GDL-041` | Canonical Taut shape catalogue | Adopt the canonical catalogue pinned by `TautShapeCatalogAdoption.md`: engines are `value`, `atom`, `log`, `stream`, `swmr`, and `crdt`; `snapshot_delta` and `text_crdt` are profiles over SWMR and CRDT; `unary` is an interaction kind; Glade `exchange` remains a separate correlated service path; `message` is unsupported; `window` is an application projection over an explicit base shape. Recognition MUST NOT imply runtime support, and unsupported paths MUST fail closed before mutation. This supersedes D8/H-P4 category wording while preserving their file-view and collaborative-editing guarantees. | **ratified 2026-08-28** |
| `GDL-039` | Zones vocabulary (domain/zone/surface) | Adopt `glade/dev-docs/GladeZones.md` (implemented+verified 2026-06-14, rediscovered during repo reconciliation 2026-07-06): domain→`share`, zone→`key` (commons \| private(self) + future axes), surface→`glade_id`; grants gate commons joins, privacy is a key (AZ §4a); D8 refined — each zone is its own chain. `BindingDecl` carries domain/zone (`GladeDeclSurface.md`). Open sub-items (from its §Open): axis vocabulary, account-domain shape, domain anchoring, wire field naming. Code status: grip-core ShareDecl +domain/zone and glade client-ts changes are UNCOMMITTED — commit adjudication pending (Gianni). | open (implemented, pending ratify) |

## Package and registry discussion decisions (2026-09-05)

| ID | Topic | Outcome / remaining question | Status |
| --- | --- | --- | --- |
| `GDL-042` | Independent library contracts and fast feedback | Owner requires minimal library dependencies, interface/implementation separation for replaceable services, TDD/conformance checks, and fast isolated testing rather than a full-system run for every minor edit. The reusable policy is [LibraryBoundaryAndTestingPolicy.md](LibraryBoundaryAndTestingPolicy.md); the Glade-specific proposal is [GladePackageArchitecture.md](GladePackageArchitecture.md). Exact crate extraction, budgets, and wider CI adoption remain open. Explicit classifications preserve pure state-machine/data boundaries without meaningless marker traits. | **constraints adopted 2026-09-05; decomposition open** |
| `GDL-043` | Renewable registry advertisements and acceptance | Owner identifies ephemeral registry state. Proposed: renewable provider advertisements, local acceptance, asynchronous replication, idempotent retry and partition reconciliation. Exact receipt/freshness guarantees remain open. Existing discovery v3.1 persistence-before-acceptance/gossip remains mandatory; availability expiry does not discard authority history or source fencing. See [GladePackageArchitecture.md](GladePackageArchitecture.md) §5 and [GladeArchitectureDiscussion.md](GladeArchitectureDiscussion.md) GAD-06. | **proposal; receipt contract open** |
| `GDL-044` | Interface-only host tranche while lifecycle research proceeds | Owner authorizes trait contracts and canonical TDD tests now. Three independent opt-in contract crates cover transport, signatures, and canonical-operation storage, with no production adapters/demo changes. Generic Send futures and exact receipt/error semantics are draft review choices; lifecycle orchestration, public discovery receipts, trust policy, shard placement and atomic accepted-intent/clock transactions remain open. See [DraftHostContracts.md](../glade-discover/dev-docs/DraftHostContracts.md). | **draft contracts added; production implementation not authorized by this tranche** |
| `GDL-045` | Acceptance, registry, trust and placement draft contracts | Owner authorizes steps 1–3: atomic accepted-intent recovery, publish/renew/resolve, and independent trust/shard-location seams with canonical tests and adversarial review. Four new contract crates preserve the existing demo and implementations. Receipts mean durable local acceptance, not replication; authorization requires complete source scope and per-operation reevaluation. Namespace authority proof schema, real storage crash safety, lifecycle orchestration and implementation approval remain open. See [RegistryContractDraft.md](../glade-discover/dev-docs/RegistryContractDraft.md). | **draft contracts added; no production cutover** |
| `GDL-046` | Broader Glade contract-first tranche | Owner authorizes extending traits/tests beyond discovery without production implementation or demo cutover. The independent `glade/contracts` workspace now covers persistence, binding resolution, invocation, subscriptions, replica synchronization and resource lifecycle. Existing declarations are reused; other ports use associated binding/cursor types, with no node/runtime imports. Canonical tests, rejection witnesses and adversarial review cover the draft profile; wire/security integration, real durability, scheduling and schema decisions remain separate. See [ApplicationContractDraft.md](../glade/dev-docs/ApplicationContractDraft.md). | **draft interfaces/tests added; stable API ratification and production adapters remain open** |

## Notes

GDL-063 — Owner development-recovery selection, 2026-10-05: refine GDL-059's
proposed workaround into a bounded **fresh replica replacement and peer reseed**
path for explicitly disposable development state after an unresolved R6 authority
observation blocks normal reopen. Use existing qualified recovery first where
available. Do not ignore or clear the old marker and resume the old instance.
Replacement uses normal authorized provisioning/synchronization for the same
resource, with fresh local bookkeeping that cannot reuse old operation IDs.
R5's unfinished-item accounting is distinct: it does not require replacement,
and discarding the old replica does not classify its obligations as completed.
Peer-retained history keeps original identities/receipts; local-only edits may
be lost, and the replacement MUST NOT claim complete recovery of the old replica.
The [Replica Recovery Project](GladeReplicaRecoveryProject.md) captures scope and
the focused kill/reset/rejoin witness. Reuse existing protocol paths; dynamic
enrollment is out of scope. Proceed only as a prudent small workaround; if reuse
requires substantial protocol redesign, stop and report rather than expanding
this tranche. Proper non-destructive recovery remains deferred and release-blocking.
This selects direction, not implemented/qualified reset behavior, automatic
deletion on generic errors, live storage deletion or a closed review finding.
GDL-062's interface-first mainline sequencing remains unchanged.

GDL-062 — Owner delivery sequence, 2026-10-05: pause broader Glade mainline
development for a bounded authorization/key-provider interface extraction.
Implement the two interfaces with concrete adapters that preserve today's
development behavior, then resume mainline while the independent projects grow.
The [Authorization Project](GladeAuthorizationProject.md#owner-selected-sequencing-interfaces-before-broader-glade-work)
defines custody/pending-request/evidence/restart boundaries and exit criteria;
the [Key Management Subproject](KeyManagementProject.md) supplies the signing seam.
Actual Glade consumers and relevant conformance, authorization, persistence,
restart and exchange checks MUST pass through the adapters. Existing findings,
historical receipt guarantees and protected-observation behavior remain binding.
Full lifecycle services, production keystores and robust recovery are not needed
to complete this tranche. Review the changed boundary once; reuse unchanged
evidence without treating later contract changes as preapproved. Recorded in the
[active IC-3 plan](GladeIndependentCrdtProductionIntegrationPlan.md); no source
extraction, process interruption, completed test/review, commit or push is claimed.

GDL-061 — Owner project direction, 2026-10-05: document a separate
[Key Management Subproject](KeyManagementProject.md) within the independent
authorization effort. It owns private-key generation, protection, signing and
replacement/recovery/retirement mechanics behind a replaceable provider contract.
Authorization retains identity-binding approval and permission policy; Glade
retains operation enforcement and durable evidence integration. State-machine
logic uses explicit effects/results, not raw private-key state or ambient I/O.
The owner has now authorized writing down the API/state-machine/key-subproject
discussion after the earlier verbal-only pause. No API signatures, repository,
keystore, key ceremony, threshold algorithm or production extraction is selected
or implemented by this document. The related GDL-060 brief is updated accordingly.

GDL-060 — Owner architecture direction, 2026-10-05: make authorization and
permission lifecycle an independently owned project outside Glade core:
[Resource Authorization Project](GladeAuthorizationProject.md). It owns grant,
revoke, expiry/renewal, authority coordination, keys and provider recovery.
Glade supplies exact operation context, enforces provider outcomes and retains
request-bound evidence required for durable admission and historical receipts.
Existing evidence contracts provide a starting boundary, but the node's concrete
provider and Records custody remain coupled; no extraction is complete. A local
injected implementation remains possible; no online per-request oracle, generic
JWT replacement, new wire format or quorum-signing mechanism is selected.
The related storage recovery/reset work remains in the separate
[Replica Recovery Project](GladeReplicaRecoveryProject.md). Contracts, package
names, repository placement and release qualification remain open. No production
source, dependency, activation or review verdict is changed by this record.

GDL-059 — Owner direction, 2026-10-05: prioritize getting the unreleased Glade
development system working end to end. Track unresolved protected-observation
restart refusal as a separate, release-blocking **replica recovery project**:
[project brief and issue GRR-001](GladeReplicaRecoveryProject.md). A deliberately
disposable development reset/fresh provision/peer-reseed path is the proposed
near-term workaround, accepting loss of edits no surviving peer retained; it is
not yet implemented or qualified. Permanent journal/barrier/restricted-mode and
smaller-scope alternatives remain open. A live storage lock is not an automatic
deletion trigger. The related missed-revocation/freshness issue during downtime
or healthy disconnection is also captured; bounded offline windows versus fresh
authority requirements remain explicit selection questions. Deferral does not
repair authority uncertainty, close reviewer
findings, change old receipts or assert IC-3 acceptance. No production activation,
storage deletion or release follows from this decision record.

GDL-058 — Owner decision, 2026-10-04: **redesign** the independent CRDT
storage-outcome lifecycle after the review-loop's third-architectural-root stop,
rather than accepting the known defect. The
[new attempt-lifecycle design](GladeIndependentCrdtStorageAttemptDesign.md)
addresses preparation, commit, lookup, cancellation/fencing and restart as one
boundary. The accepted general CRDT semantics and failed IC-1 review history
remain intact. This authorizes the new design, fresh review and subsequent gated
contract/RED work; it does not accept the DRAFT, bypass TDD/review, qualify physical
storage or authorize live activation/push. See the
[escalation](GladeIndependentCrdtAdmissionContract-Escalation.md).

GDL-057 — Owner directive, 2026-10-04: proceed with a dedicated independent
CRDT admission design, review it, then implement under the accepted contracts.
The directive followed the recommendation to put this lane before the first
Raft production integration and was confirmed by "Go". The
[delivery plan](GladeIndependentCrdtAdmissionPlan.md) records the sequence.
Canonical/interface amendments, compiling behavioral RED consumers, applicable
reviews, genuine adapter evidence and legacy compatibility remain mandatory;
the directive does not activate running nodes or waive those gates.

GDL-056 — Owner near-term priority, 2026-10-04: put independent CRDT admission
and partition/reconnect reconciliation into the delivery timeline. The owner
asked whether to do it before or after the first Raft integration. The
[delivery plan](GladeIndependentCrdtAdmissionPlan.md) recommends IC-1–4 before
Q4-D/E, with carrier qualification independent and shared canonical contracts
reconciled early. This records the requested priority and proposed sequencing,
not owner ratification of that sequence, implementation completion or activation.

GDL-055 — Owner design direction, 2026-10-04: general CRDT resources MUST NOT
be restricted to preference or text use cases. Distinct resources/scopes require
independent instances with their own identity, causal history, authorization and
replication participation. [Resource-profile capture](GladeResourceConsistencyProfiles.md)
separates engine, exact payload/merge profile and admission/receipt contract.
Text is an implemented profile, not the general engine's product limit. New
profiles and independent admission still require contracts, tests and review;
this direction does not claim implementation or grant rights through discovery.

GDL-054 — Owner-confirmed requirement, 2026-10-03: shared browser preferences
such as theme color MAY accept competing edits during disconnection and resolve
conflicts when peers reconnect. Glade MUST support resource-specific consistency
expectations; a source supplied only by a missing provider may remain unavailable.
[Requirement capture](GladeResourceConsistencyProfiles.md) separates the proposed
multiwriter preference path from exclusive coordination. A timeout does not grant
rights, create identity or change Raft membership. Exact eligible fields, merge
rule, authorization freshness, receipt/read and storage-loss promises remain open;
per-field LWW is a candidate, not an owner-selected algorithm. The proposed use of
appearance as the first Raft consumer requires reconsideration. This records the
product direction, not implementation, a canonical-contract change or activation.

GDL-053 — Owner clarification and design direction, 2026-10-03: Glade MUST
support deployment with **one, two, three or more nodes**, including initially
disconnected participants that later discover each other and unstable networks.
Proceed with [authenticated bootstrap and safe growth design](GladeRaftBootstrapGrowthDesign.md).
Three complete-data voters remain a proposed resilience target, not a minimum
installation size. This authorizes design and review, not a membership policy,
production profile, wire/API freeze or activation. Bootstrap identity/custody,
learner admission and voter promotion, exact configuration recovery, independent
first starts and lost-quorum behavior require explicit contracts. Discovery MUST
NOT silently become group creation, membership or replacement authority.

GDL-052 — Owner direction, 2026-10-03: proceed with the recommended **Raft
adoption contract and bounded executable qualification** after the mechanism
comparison. [Contract](GladeRaftAdoptionContract.md),
[plan](GladeRaftQualificationPlan.md), and
[implementation evaluation](GladeRaftImplementationEvaluation.md) specify the
M3-D protected application-history direction. Three logical data-bearing voters
and raft-rs 0.7.0 are experiment choices, not production deployment/library rulings.
Exact canonical amendments, durable failure domains, cryptographic integration,
configuration/snapshot recovery, external sinks and legacy activation remain
review/qualification gates. This authorizes draft contracts, consumer tests,
review and the isolated proof; existing production contracts remain in force.

GDL-051 — Owner clarification and direction, 2026-10-03: the Chubby-like
coordination question remains open. GDL-050 authorized development of the H1
candidate and multiwriter evaluation; it did not accept home-dependent outage
behavior or select H1 for production. Proceed with the documented
[ownership-mechanism evaluation plan](GladeOwnershipMechanismEvaluationPlan.md)
and equal comparison of stable binding, cooperative transfer, consensus-ordered
operations, consensus-granted leases and common resource arbitration. Required
availability, independent authority/data domains, effect enforcement and
acknowledgement guarantees remain selection inputs. Review GO accepts decision
evidence only; implementation and canonical amendments require a selected profile.

GDL-050 — Owner direction, 2026-10-03: proceed with the recommended **H1 stable-home
design** and the suggested **multiwriter settings evaluation**, following the
[two-agent comparison](GladeResourceHomeComparison.md). The
[H1 design](GladeStableHomeDesign.md) specifies dynamic share creation, identity,
serialized naming/retry and admission under its declared home-outage profile;
the [multiwriter evaluation](GladeMultiwriterSettingsEvaluation.md) investigates
mergeable preferences separately from grants, SWMR and effects. This authorizes
design/evaluation and their review, not production implementation, H2/H3 adoption,
wire/API ratification, canonical-contract replacement or deployment. Metadata
durability, migration/activation, concrete authorization/schema mappings and the
preference merge/receipt profile remain design/contract gates.

GDL-049 — Owner direction, 2026-09-12: use **sdax-rs** as Glade's async orchestration
manager. sdax-rs is the owner's Rust declarative async lifecycle library (crates `sdax`
std-only core, `sdax-tokio` runtime adapter, `sdax-testkit`; stages 0–3 landed with
conformance, Monte Carlo and adversarial review; private at github.com/owebeeone/sdax-rs,
not yet on crates.io). It sits at the runtime host (Runtime services and NodeAssembly),
beside owner-selected Shaku; domain contracts and pure crates stay framework-free (arch1
A5 is unchanged: no domain API requires it). Consequences: the open async witness
(DI-E01..E04, AR-08) becomes the sdax-rs plus Shaku witness; the matrix row R28/Q10
lean "compose Tokio primitives in-house" is superseded by this direction; the frozen
research report `Rust Async Lifecycle Orchestration.md` predates sdax-rs and is stale on
its "no Rust equivalent exists" finding, kept unedited as the sdax program's input.
Publication posture is a shared blocker with garns-rust: Glade can consume it as a Git
dependency now, from crates.io only after publication. This records a direction, not a
completed integration or a lifecycle conformance result.

GDL-048 — Owner selection, 2026-09-09: use **Shaku** for Glade dependency injection
and record it in the Gyld architecture. Candidate 1 revision 3 adds the assembly-only
library dependency, with a regression witness that domain components/contracts do
not depend on it. This selects the technology, not a production Cargo installation,
public-trait change, completed async bridge or automatic lifecycle guarantee.
The [reading map](arch1/ReadingMap.md) separates product capabilities from wiring
and assurance views; its display grouping does not change package boundaries.

GDL-047 — Owner direction, 2026-09-09: evaluate Shaku and Dill, especially scoped
injection and testing. GWZ's AppContext was a rescue from uncontrolled wiring,
not the selected Glade pattern. [The evaluation](arch1/DependencyInjectionEvaluation.md)
records 23 runtime probes and four expected compile failures against pinned releases;
Shaku is the assistant's preferred next witness, not an adopted dependency.
[Graph revision 2](arch1/InjectionGraphRefinement.md) adds explicit bindings and
cleanup relationships and separates pure DirectoryRules from the live facade.
These are proposals; existing public async contracts, production manifests, demo
and dependency/test-selection policy are unchanged. Async bridging, complete wiring
and cancellation/partial-startup conformance remain unresolved.

- These decisions are derived from the current stack documents in this folder.
- No decision is considered closed until it is reflected in the future detailed
  architecture.
