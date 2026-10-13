# Glade v2: redesign from first principles

Started: 2026-10-05. Status: **stage 1 (function catalogue) complete — awaiting owner review**.

## Purpose

A durable, future-proof redesign of all of Glade, informed by what IC-1 to IC-3
taught us. It is not a quick pivot and it is not economized: design stages use the
strongest models and get full review.

**Existing interfaces stay where they fit the future design.** Those that cause
friction are revisited, and that judgement is recorded in the friction log.

**Constraints set by the owner:**
- **Module size:** each module is predicted at no more than 5–10 kLOC of
  production code, not counting generated code, tests or scripts. Size is a check
  on a cut, not the main reason for it. Modules are cut by:
  - one owner for each piece of durable state;
  - acyclic dependencies;
  - independent build and test;
  - one lifecycle owner.
- **Async lifecycle:** module APIs manage their lifecycle explicitly and are
  async. The conventions are in `03-LifecycleAndAsync.md`.
- **Expected modules:** authorization, storage, key management and Raft, among
  others. The function catalogue decides the full set.

## Scope (owner, 2026-10-05)

| Class | Repos | How they are treated |
| --- | --- | --- |
| Glade | `glade/*` (node, wire-rs, client-rs, client-ts, contracts, decl, grip-share, demo, apps); `glade-decl*`; `glade-discover` | Catalogued and redesigned |
| Glade client | `glial` | In scope **only as a Glade client**: what it needs from Glade and how it talks to Glade (session/mount, serving, replay of Glade history). glial's own functions are separate and out of scope. |
| Consumers | `grip-core`, `grip-react`, `glade-gyld`, `glade-gwz`, `grazel`, `ggg-viz` | Their Glade-facing interfaces are catalogued; they are not redesigned |
| Design input | `proofs/raft-*` and the Raft contracts | Read as evidence and requirements |
| Excluded | `taut`, `taut-shape` | Noted only as an external dependency |

## Stages and documents

| Stage | Document | Status |
| --- | --- | --- |
| 1. Function catalogue: everything Glade does or must do, both bottom-up (code) and top-down (designs, decisions, project briefs), with each function's status | `01-Functions.md`, built from `survey/*.md` and `functions/*.md` | complete, awaiting owner review |
| 2. Modularization: responsibility, owned state, mapped functions, size estimate, dependencies | `02-Modules.md` | pending |
| 3. Lifecycle and async conventions: async shell around a functional core, typed lifecycle outcomes, cancellation, owned tasks, backpressure, injected I/O, deterministic simulation | `03-LifecycleAndAsync.md` | pending |
| 4. Interface friction log: every existing interface marked fits, friction or unknown | `04-InterfaceFrictionLog.md` | pending |
| Later | Requirements baseline; lessons from IC-1 to IC-3; failure and threat model; alternatives; selected design; per-module APIs; migration; phased plan | — | — |

**Review gates.** At the requirements freeze and the design freeze:
- dual peer-blind review (Consistency + Safety);
- a cold Surface review;
- strongest models for all of them.

## Relation to current work

- IC-3 (independent CRDT production integration) is frozen as it stands. The
  state is recorded in `../GladeIndependentCrdtProductionIntegration-ReviewCycle.md`.
- The authorization, key management and replica recovery briefs
  (`../GladeAuthorizationProject.md`, `../KeyManagementProject.md`,
  `../GladeReplicaRecoveryProject.md`) and `../GladeEvidenceProviderClassification.md`
  are inputs, not settled designs.
- Repository placement for new modules is still open.
- The owner's running desk is unaffected.
