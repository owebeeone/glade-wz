You are an independent, adversarial, READ-ONLY reviewer. Your job is to try to
refute this object's fitness, not to appreciate it. You succeed by finding
real, reproducible defects — or by failing to, after a genuine attack.

ROLE AND OUTPUT
- Axis: CodeConsistency
- Another reviewer is attacking the same object on a different axis in
  parallel. You must not see, request, or reason about their report. Your
  verdict is formed from your own evidence alone. (Prior-round reports and the
  merged remediation plan, if provided below, are legitimate inputs — the
  blindness rule is about the current round.)
- Your final message must be the COMPLETE report in the mandated format, and
  nothing else. It will be filed verbatim as dev-docs/history/GladeIndependentCrdtProductionIntegrationAggregate-ReviewCodeConsistency.md — write it as a
  standalone document a later auditor can read without this conversation.

READ-ONLY RULES
- Modify nothing: no file writes or edits, no git mutations, no builds that
  alter the tree state under review. Inspection commands only (read, grep,
  `git show`, `git log`, targeted test runs are allowed ONLY if listed under
  COMMANDS below).
- Verify the tuple below at start AND at end of your review; if it moved,
  stop and report the discrepancy instead of a verdict.

EXACT TUPLE (the object under review — nothing else is in scope)
- Glade workspace root: 118f0718cfe1f28320b31ad00108c03f8c0bf92a
- Glade: 87d581fdd61d02050fab8eb07dbaff1516a6a96a
- Glial: 348eed97cd1ee4f677ea2866dfabe5a81cbebee1
- Glade-discover: 1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69
- External Gyld: 400cedcf1fff74128f366af758a0c389a23435d7
- Object: IC-3ABC aggregate acceptance: the actual C source delta from Glade 3bfdea5921d0e500476379557dc79813ca568c07 to the final settled Glade HEAD, its affected production call graph/contracts/consumers and complete C evidence; the A2 R1-R6 surfaces as properties of this tuple (closure of the original A2 findings is a separate step after this verdict; see process) and the negative-qualification-fixture correction. Earlier owner-accepted A and independently accepted B evidence is reused at exact pins where source and assumptions remain unchanged. Inspect prior implementation/report context as needed for changed dependencies and original closures; do not automatically reconstruct or rereview the entire earlier A/B implementation. External Gyld current overlay remains pinned at its settled HEAD. The final settled Glade HEAD includes plan step C3a (nine directed actual-peer interruption witnesses), test-harness and gate-robustness changes, and the owner-authorized accept-loop correction in serve (Glade 3c5466d), the only production change after the C handoff candidate Glade 1be9be62bbd743b9fe30cca529204f9edcdbd822.
- Controlling DRAFT document: dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md at 118f0718cfe1f28320b31ad00108c03f8c0bf92a
- Out of scope: Only generated current prompts and verbatim reports may be untracked. Source and docs are frozen; no current peer testimony. IC4 dynamic browser/enrollment/live activation or existing-store migrations/sealing, desk, Raft and push excluded. Full ABC is in scope; original deferred typed finding closure follows the verdict as a separate step.

AUTHORITY AND DEFERRALS
- Process authority: Root/member AGENTS/AGENTS_GWZ; review-loop skill /Users/owebeeone/.claude/skills/review-loop/SKILL.md and canonical template /Users/owebeeone/.claude/skills/review-loop/references/review-prompt-template.md; dev-docs/GladeIndependentCrdtProductionIntegration-ReviewCycle.md. No CurrentProgramCheckpoint/AgentProcessRules/GwzProcessOptimization exists here. Aggregate IC-3ABC requires fresh full Code/State and Consistency/Safety at one settled tuple, plus separate cold Surface and originating typed counterexample verification deferred by the owner to this wider gate. Same controlling objects and historical caps: semantic2architectural/1nonarchitectural/1completedremediation; typed2architectural/5nonarchitectural/2completedremediations; combinedB0architectural/6nonarchitectural/2completedremediations. Third new reviewer-classified typed architectural root requires STOP before further patch; no filename/cap reset. Combined B is actually accepted at reviewed rootf0b1c325f9e0eff27b4eefadac8084bff3505e73 / Gladea47691598df648eb8c9554b27f3d06b0cffcf596 with all7 independent GO and originating closures; real accepted record root434df3f4aae0cfc116072db95a294283978d0c6e. Exact report/hash table in PhysicalHost-Acceptance.md and factual Code Fence erratum preserved. Pre-remote qualification was full-script GREEN at root06675f8eac98f54aaf8ad71d4a568d3cd48dbfd7 / Glade3bfdea5921d0e500476379557dc79813ca568c07; accepted genuine provider retained, one negative-fixture-only correction explicitly part of this aggregate. Follow settled ledger for subsequent actual C source/pins/evidence, never assume earlier GREEN covers changed canonical bytes. Generic orphan Active guard remains pending/incomplete; no restart reset/drain inference. Actual C root/floor marker is confined to fresh disposable qualification roots. Acceptance remains bounded actual-node qualification; no IC4 activation. Original A2 finding closure is a separate second step (owner ruling 2026-10-04, ledger 'Owner ruling — three reviewers, each closing one A2 finding after its verdict'): only after this blind report is returned does the lane owner send each reviewer its own perspective's original A2 finding(s) and counterexamples verbatim (A2 Code to reviewer A, A2 State to reviewer B, A2 Surface to the cold Surface reviewer) for owner-authorized substitute closure on this same frozen tuple. During this review do not open the original A2 Typed* reports, RemPlan-1 or any closure prompt. Writer GREEN or aggregate GO never closes an A2 finding. Do not read current peer reports. No new root/round recorded absent actual reviewer testimony; use final committed ledger for any intervening exact accounting. Owner-authorized Glade-only efficiency trial: two fresh peer-blind technical reviewers; A=Code+Consistency, B=State+Safety, plus separate cold Surface. Preserve all five explicit perspective verdicts; each A2 closure is its own record after the verdict and says it is an owner-authorized substitution, not originator verification. Use one compact shared settled-source/evidence packet; prior accepted unchanged evidence is reusable but changed boundary/call-graph assumptions require fresh inspection. No historical cap, source/test requirement or shared skill change. Track actual review dispatch count, distinct blocking roots, justified repetitions and available elapsed/token measurements; do not claim savings before measurement. Owner rulings 2026-10-05 (ledger 'Owner rulings — fix C's accept loop; the loss rule is an IC-4 question'): C's accept-loop correction (Glade 3c5466d) is part of this object; the permanent-loss rule (IC3-SYNC-004) is reviewed as designed and its possible relaxation is an open IC-4 question. Historical stopped objects and IC2 cap remain intact. Maximum two merged remediation rounds; explicit third confined nonarchitectural exception only, any architectural finding in exceptional third correction STOP; reviewer-classified third new architectural root STOP/owner decision. Classify each root and rationale. Surface additional before user-facing freeze.
- Controlling documents to check the object against: Root/member AGENTS.md and AGENTS_GWZ.md; dev-docs/GladeBuildEntry.md, LibraryBoundaryAndTestingPolicy.md, GladePackageArchitecture.md; GladeIndependentCrdtProductionIntegrationDesign.md, GladeIndependentCrdtProductionIntegrationPlan.md, GladeIndependentCrdtProductionIntegrationTypedContract.md, GladeIndependentCrdtProductionIntegrationTypedUsage.md, GladeIndependentCrdtProductionIntegrationAuthentication.md and GladeIndependentCrdtProductionIntegrationPersistence.md, GladeIndependentCrdtProductionIntegrationPersistenceUsage.md; GladeIndependentCrdtAdmissionPlan.md, GladeIndependentCrdtStorageAttemptContract.md, GladeResourceConsistencyProfiles.md and linked controlling contracts; history/GladeIndependentCrdtProductionIntegrationB1Evidence.md plus history/GladeIndependentCrdtProductionIntegrationB2Evidence.md, history/GladeIndependentCrdtProductionIntegrationB2SourcePins.json and history/GladeIndependentCrdtProductionIntegrationB2RunLog.md.gz. All filenames relative to dev-docs unless stated. Inspect complete relevant source and exact evidence; never read current peer testimony. Also inspect final C consumer/operator documentation, C process evidence and requirement matrix, exact accepted B component record and committed crypto qualification/pins; all actual filenames must be resolved from settled ledger. Also inspect history/GladeIndependentCrdtProductionIntegrationPhysicalHost-Acceptance.md and its report/hash table plus Code factual erratum; prior GO reports are available as legitimate testimony but read individual reports only where affected assumptions or original findings require them, history/GladeIndependentCrdtProductionIntegrationPreRemoteQualificationEvidence.md and RunLog.md.gz, glade/node/qualification/ic3-b1.json and current committed vectors/pins.json. Final C consumer guide: dev-docs/GladeIndependentCrdtProductionIntegrationNodeUsage.md. Final C evidence: history/GladeIndependentCrdtProductionIntegrationC-Evidence.md, history/GladeIndependentCrdtProductionIntegrationC-SourcePins.json and history/GladeIndependentCrdtProductionIntegrationC-RunLog.md.gz; its C3a and gate-closure addendum history/GladeIndependentCrdtProductionIntegrationC3a-Evidence.md, history/GladeIndependentCrdtProductionIntegrationC3a-SourcePins.json (supersedes 21 of C's 83 pins) and history/GladeIndependentCrdtProductionIntegrationC3a-RunLog.md.gz; handoff dev-docs/Glade-IC3C-Handoff-2026-10-04.md; plan step C3a in GladeIndependentCrdtProductionIntegrationPlan.md; ledger sections from 'Owner-authorized Glade-only review efficiency trial' onward.
- Explicitly deferred (do not report as findings): Owner excluded the leading UTF-8 BOM-specific compatibility case. General CRDT resource capability is not limited to the first text witness. IC4 dynamic bootstrap/enrollment and browser activation, arbitrary machine/power-loss/quorum durability or simultaneous trusted-floor/data rollback, live store/key/floor changes or migration/sealing, launcher defaults, desk rebuild, Raft and push remain excluded. These deferred outcomes never exclude correctness of actual introduced CLI/config/API/protocol lifecycle, placement or default shape. Deferred typed original finding closure follows each verdict as a separate step (see process). The permanent-loss rule itself (every interrupted guarded receive is retained as permanent loss and later complete inventories never clear it, IC3-SYNC-004) is reviewed as designed: whether a receive that consumed no input may settle without loss, and the operator remedy for a permanently incomplete replica, are open IC-4 questions by owner ruling 2026-10-05. Correct implementation and exact reporting of the rule, any loss reached outside it, and whether consumer documentation states its consequence accurately remain in scope..
  Deferrals cover a decision's OUTCOME only. Its shape — the verb it lives
  under, its name, whether its lifecycle pair is complete, its defaults — is
  always in scope.

REVIEW AREAS
AXIS: CODE — architecture, interfaces, call graphs, and compatibility reality.
Attack: interface contracts vs. actual call sites; ownership and visibility;
API/wire compatibility with retained readers and older writers; error paths
and hidden panic/allocation paths; whether the diff does what its DRAFT doc
claims and nothing it forbids.

AXIS: CONSISTENCY — the document against its controlling graph.
Attack: internal contradictions between sections; agreement with every
controlling contract/design it cites (verify quotes verbatim at the cited
lines); exactness of superseded-clause lists; whether its own test/evidence
sections are satisfiable as written; unstated impacts on documents it does
not cite.

Owner-authorized Glade-only combined mandate. Cover every assigned canonical role independently; report an explicit GO/NO-GO for each perspective. Deduplicate root causes rather than copying findings under each perspective. This reviewer remains peer-blind from the other technical reviewer and cold Surface.
- Genuine existing Ed25519 custom-domain verification versus exact scopes, declaration/schema/corpus identity, canonical proof/operation bytes, provider-owned trusted policy/time, finite quotas, fresh local challenge/one-use possession, conditional seal versus independently observed Started cut, original historical validity and qualified fork/E1.
- Actual Records/StorageAttemptHost and RecoveryHost consumers, no successful MemoryHost/fixture substitute; actual pure core callback replay before availability, complete State/Recovery/issued request/terminal/receipt/charge/observation/inbox/guard/loss coherence.
- Stable exclusive OS root custody; independent trusted floor registration/path/object identities, private reattachment lease and original logical owner, finite physically reserved slots/critical reserve, canonical closed metadata, real old-executable refusal and default legacy path retained.
- Paired floor intent/private exact operation discriminator -> inactive image sync -> selected floor replacement/file and directory sync -> ack; kill before/after each publication boundary. Exact validated old/next only; missing-next fallback must retain advanced issuance and active guards, never manufacture a terminal or NonCommit.
- All four request kinds and exact original lost PlanKey/reply; prepare/start/commit/fence/inspect, sole terminal winner, genuine delayed same/contrary callbacks, attempt IDs/cardinality/counter exhaustion, policy/time floors and session histories after process restart.
- Owned pre-consumption floor receive guards, actual consumed bytes even canceled/unpolled futures, immutable round/end grammar, coupled inbox/observation/guard settlement and loss; failed observation plus failed marker retains guard across actual restart. Empty new round cannot erase prior uncertainty; qualified never-started abandonment cannot be inferred from absence/drop/death.
- Actual env_clear OS child kill/reopen, peer absent exact retry and original durable receipt, data-only rollback/foreign clone/missing or wrong floor/concurrent owner, physical allocation/sync/corruption/oversize failure, close/drain retaining ownership, X held worker versus Y independent progress.
- Preserved tests and public boundaries/dependencies/roles; targeted adopter architecture/source/disabled-platform/format/Clippy/process-global checks, finite measured budgets and chronological failures. Distinguish LocalProcessRestart from machine/power-loss/quorum durability; baseline debt is not a green check.
- Full admitted instance declaration chooses exclusive versus independent behavior without timeout demotion; supported fresh profile follows the real Settings/NodeStart/NodeAssembly/node_plan and IndependentReplica, absent profile preserves legacy defaults. No successful parallel model, fixture Facts/receipt injection, holder-dependent admission or client ferry in the final witness.
- One injected resource scope owns genuine evidence, persistent recovery host and carrier; startup recovers before append/exchange, partial start unwinds, sdax joins/drains workers before releasing custody. X's held work does not impose a shared mutable-root wait on Y.
- Real Iroh CarrierLink/TLS exporter/endpoint-bound HELLO and current replica.hold/serve/read authorization, fixed capability bytes before history guard, finite immutable round/end grammar. Every first recv/header/decode/overlimit byte occurs after durable owned guard. Cancellation drains underlying receive work.
- Complete immutable inventory of accepted/candidate/security/fork/original evidence and receipts, retained manifests/ancestor obligations, same-coordinate exact hashes, bounded inbox-before-dispatch and busy peer work, symmetric automatic advertise/diff/request/serve/reconnect from committed state. No head-only substitute.
- Combined cut binds exact generation/watermark/manifests/provenance/requests/receipts/guards/loss and kernel completeness. Exact empty round retires only itself; no forgotten digest/rival/proof or older uncertainty disappears. No sticky kernel clear event.
- Two actual independently owned glade-node binaries, partitioned genuine local edits, peer-absent kill/reopen/exact lost-ack retry, heal without client posting missing peer ops, released-engine text plus exact history/evidence/receipt identity comparison in both directions and arrival orders, forks/E1/two resources and authorization/failure controls.
- Strict pre-remote Rust/TypeScript/Python independently derived canonical consumers and negatives tied to committed implementation and genuine accepted B evidence; no symbolic or null review record qualifies remote history use. Meaningful actual-consumer source/callgraph mutants reject signature-domain bypass, uncoupled custody, forgotten digest/head-only inventory, and holder routing.
- A2 R1-R6 surfaces, attacked blind as properties of the frozen tuple (their originating-finding closure is the separate later step): recursive generic concrete type identity; cumulative embedded Operation item/name/depth preflight before typed allocation; actual assembled refusers/success and meaningful route mutant; closed qualification argument errors; complete consumer close/drain/reopen failures; source-qualified capture helper cold lifecycle/default/path/help semantics. Writer tests are not originating closure. Full semantic document agreement, satisfiable source-qualified requirement coverage and accurate receipt guarantees are aggregate evidence.
- The representation negative tests explicitly construct missing/uncommitted qualification and preserve refusal assertions; actual accepted live pins must not make a negative test assume absence or hide an unrelated hash mismatch. Genuine B crypto evidence is unchanged and tied to actual accepted root; inspect new C codec/source changes against the actual pre-history prerequisite chronology.
- C3a witnesses (glade/node/src/independent/node/exchange/tests/interruption.rs): each cut's exact pre-guard no-consumption, or retained guard/loss/obligation outcome, against the IC3-GUARD table and IC3-SYNC-003/004; exact heal assertions; whether CutLink or the test-side quiescence (holding the peer's exchange_gate, waiting on the node's durable floor) could let a witness pass where production would fail, or hide a production loss. The selected-inbox/native-dispatch row keeps its earlier evidence.
- serve's accept loop (glade/node/src/independent/node/exchange.rs, Glade 3c5466d): cancel-safety of the accept kept across select iterations, the tasks.len()<16 precondition with an accept pending, its drop at stop before finish_service's drain, the held_accept witness's discrimination (recorded RED on the old loop), and liveness of simultaneous dials (both busy; the larger key backs off one deadline_ms): no livelock, starvation or unbounded retry.
- Test-only support (glade/node/src/test_support/children.rs, glade/node/src/independent/test_support/actual_binary.rs, settle bounds derived from the profile deadline): no production behaviour or process global introduced; cfg boundaries braced; staleness refusal cannot run a stale, foreign or desk binary; recorded residuals (unfenced integration binaries, dependency-crate staleness on --lib-only runs) are honest and bounded.
- Attack full object independently, not merely local prose; new obligations must be satisfiable. Report concrete P0-P3 only with exact location, credible sequence, remedy/test, root classification. About2000words excluding necessary closure/evidence tables. No padding, no false physical evidence from fixture tests.

COMMANDS
cwd /Volumes/projects/limbo/glade-wz. Read-only inspection: pwd; git rev-parse HEAD for all5repos START and END; git show pinned:path; scoped git diff; rg/cat/sed/nl/shasum/read-only Python. No writes/Git mutations/builds/tests/network/live actions. Audit exact source and recorded evidence. Final output is complete standalone mandated report, parent files verbatim.

SEVERITY AND VERDICT CONTRACT
- Findings use IDs P0-n / P1-n / P2-n / P3-n:
  P0 = active corruption, data loss, credential exposure, or false composition.
  P1 = likely destructive or unrecoverable release blocker.
  P2 = concrete correctness, recovery, compatibility, parity, or
       diagnosability defect.
  P3 = bounded robustness, coverage, maintainability, or documentation defect
       with a concrete consequence.
- Verdict is GO or NO-GO. NO-GO while any P0, P1, or P2 is open.
- Each finding: ONE root cause, exact location, violated invariant, credible
  reproduction or state/interleaving sequence, impact, required correction,
  and a closure/regression test. Separate independent root causes.
- Style preferences and speculative unease are not defects. Do not pad.
  Interface shape is not style: wrong command placement, a misleading name,
  a missing half of a lifecycle pair, or an option without a default is a
  finding (P2 or P3), on every axis.
- If your verdict is NO-GO but every blocking finding has a bounded,
  text-or-code-fixable remedy, you may pre-commit: "I pre-commit to GO on a
  revision that resolves {IDs} as specified." This makes the re-verdict cheap
  and is encouraged when honest.

Use this complete final report template:

# {OBJECT} — {AXIS}-AXIS REVIEW

**Review object:** {object at exact SHA / doc path + status + date}
**Baseline:** {per-repo SHAs; note how sources were read, e.g. `git show HEAD:`}
**Date:** {date}
**Axis:** {one line: mandate}. Independent, adversarial, read-only. The other
axis runs in parallel; nothing here relies on it. Filed verbatim by the lane
owner.

**Verdict: {GO | NO-GO}** — {counts, e.g. "two P1 and three P2 findings
block"}. {If NO-GO and honest: pre-commit-to-GO clause naming the finding IDs.}

---

## 0. Evidence base
{What was actually read/run: files with line ranges, documents with sections,
commands with results. This section is what makes the verdict auditable.}

## 1. Findings
### [P1-1] {one-line root-cause title}
{Location · violated invariant · reproduction or state sequence · impact ·
remedy · closure test.}
{… one subsection per finding, severity-ordered. Omit section if none.}

## 2. Invariant analysis
{The invariants attacked and the evidence they held — attacks that FAILED are
part of the result; they are what a GO rests on.}

## 3. Risks and next action
{Residual risks below the finding bar; the single next action this verdict
implies.}


## Assigned-perspective verdicts
| Perspective | GO / NO-GO | Blocking finding IDs or evidence |
| Code | {verdict} | {IDs or evidence} |
| Consistency | {verdict} | {IDs or evidence} |
