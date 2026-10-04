# IC-3A2 typed contract: substitute closure of the original A2 Code findings — CODE-AXIS REVIEW

**Review object:** This is an owner-authorized substitute closure, not originator verification. It closes the deferred initial A2 Code findings R1–R4, as recorded in `history/GladeIndependentCrdtProductionIntegrationTypedContract-ReviewCode.md` and dispositioned by `TypedContract-RemPlan-1.md`. The check is made against the final settled IC-3ABC tuple:
- Glade range: `8b0595551dd90f32da4698fff9358aa30dbf2548` → `87d581fdd61d02050fab8eb07dbaff1516a6a96a`.
- External Gyld range: `03428fb36649d71541fd76f2471533e384be8209` → `400cedcf1fff74128f366af758a0c389a23435d7`.
- Controlling DRAFT: `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md` at root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`.

The original A2 Code reviewer ran in an earlier LLM session and cannot be reached. I am the fresh aggregate reviewer A (Code+Consistency). I act on the owner's ruling of 2026-10-04: "three reviewers, each closing one A2 finding after its verdict". My blind aggregate report is already filed separately as `…Aggregate-ReviewCodeConsistency.md`. This record does not revise that report, and that report does not substitute for this one.

**Baseline:**

| Repository | Commit |
| --- | --- |
| Root | `118f0718cfe1f28320b31ad00108c03f8c0bf92a` |
| Glade | `87d581fdd61d02050fab8eb07dbaff1516a6a96a` |
| Glial | `348eed97cd1ee4f677ea2866dfabe5a81cbebee1` |
| Glade-discover | `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69` |
| External Gyld | `400cedcf1fff74128f366af758a0c389a23435d7` |

I verified the tuple identically at START and END; all member working trees were clean. I read sources from the working tree and compared them against `git show <rev>:path` and scoped `git diff`.

**Date:** 2026-10-05.

**Axis:** Code — architecture, interfaces, call graphs and compatibility, applied to each original A2 Code counterexample on the frozen tuple. Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: GO** — R1, R2 and R3 are closed on their original counterexamples. R4 is closed on its original counterexamples, but one P3 residual of the same root remains (P3-1); it does not block. Nothing at P0, P1 or P2 is open on these roots.

This closure is limited to the A2 Code roots R1–R4. It is not aggregate IC-3ABC acceptance. The separately filed aggregate Code+Consistency verdict (NO-GO: P1-1, P2-1, P2-2) remains open and unaffected.

---

## Prior-finding closure table

| ID | Disposition claimed | Original counterexample verified | Status |
| --- | --- | --- | --- |
| R1 = A2 Code P2-1: generic physical envelopes erase the contained type identity (architectural typed root) | **Claim:** recursively concrete identity tree. Exact identity is checked before typed construction; placeholder roots are refused (correction `3bf66ef`).<br>**Source unchanged since:** `git diff 3bf66ef 87d581f -- codec/src` is empty. | **The counterexample now fails as required.** `encode(Vec<PlanKey>)` decoded as `Vec<GuardId>` is refused:<br>• `lib.rs:66` compares `envelope[0]` with `T::root_identity()` before preflight or decode.<br>• `values.rs:109–228` yields `["Vec","PlanKey"]` ≠ `["Vec","GuardId"]`.<br>• Box, Option, Tuple2 (both positions), BTreeMap (key and value) and deep nesting bind their arguments the same way.<br>**No placeholder identity left:** every generic `Canonical` impl overrides `root_identity`; record and enum KINDs are unique.<br>**Regression is exact:** `remediation1.rs:29–76` asserts every substitution and same-type roundtrips. RED is in the run log (lines 25–89); GREEN at line 156.<br>**Compatibility:** documented at TypedContract line 82. Named-root and profile bytes are unchanged (27 pins match). | **CLOSED** |
| R2 = A2 Code P2-2: embedded operations bypass the caller's decode limits | **Claim:** shared per-call budget. `Operation::preflight_value` scans the op bytes at depth+1 before `Op::decode`; batch operations join the aggregate counter. | **The counterexample now fails as required.**<br>• **Name:** a 33-byte origin with `name_bytes: 32` returns Capacity at the inner text head (`bounds.rs:78`). Remediation1 line 125 fails at 32 and passes at 33.<br>• **Items and depth:** bounded cumulatively (lines 135–155).<br>• **Nested paths:** Candidate and remote `TransferBundle` are covered through `decode_profile`, which preflights (`profile.rs:61`); see lines 156–175. Repeated operations share one budget (lines 176–195).<br>• **Every Operation-bearing type preflights:** all schema enum impls and the node disk metadata impls override `preflight_value`.<br>• **Batch:** `batch.rs:275–277` scans before `Op::decode`.<br>• **C introduces no bypass:** no `decode_value`/`Op::decode` on untrusted bytes in node production code.<br>RED at run-log line 25; GREEN at lines 156 and 347. | **CLOSED** |
| R3 = A2 Code P3-1: node boundary assertions discard the assembled providers (merged shared root, State P2 severity) | **Claim:** consumers drive the returned providers; standalone tests are relabelled; a selection mutant is detected; success follows the assembled open. | **The counterexample now fails as required.**<br>• `ic3_boundary.rs:189–213` calls `open_replica` on `independent_adapters().recovery` and asserts no downstream work. The `WrongRecoverySelection` mutant flips that result.<br>• Lines 215–255 drive the returned evidence provider's `observe`/`verify`/`seal`.<br>• Standalone tests are labelled `standalone_*`.<br>**Future-success path:** now GREEN through `NodeAssembly::independent_configured` (B `9dbc677`, lines 46–66). The default composition still refuses, which matches B's explicit-provisioning design.<br>**Production consumer:** the actual node uses the same configured route (`independent/node.rs:169–175`).<br>RED at run-log line 177; GREEN at line 225. | **CLOSED** |
| R4 = A2 Code P3-2: unknown qualification options silently select candidate mode | **Claim:** closed argument sets at the Python and shell entries, usage exit 2.<br>**Source unchanged since `3bf66ef`;** the test was preserved through the `9cc4ac3` fixture correction. | **The counterexample now fails as required.**<br>• Python: `gate.py:101–104` returns usage/exit 2 for `ROOT --pre-remote EXTRA` and for unknown options.<br>• Shell: `check-vectors.sh:4–12` refuses `--pre-remtoe` and surplus arguments.<br>• `test_gate.py:70–90` covers six Python and shell cases.<br>RED at run-log line 116; GREEN at line 246.<br>**Residual:** an explicit empty argument still takes the shell entry into candidate mode with exit 0 (P3-1). | **CLOSED** for the original counterexamples. **P3-1 residual, same root, does not block.** |

## Changed-range analysis

**Glade, `8b05955..87d581f` (26 commits).**
- The R1, R2 and R4 surfaces are `contracts/crdt-recovery-codec/{src,check-vectors.sh,compat/gate.py}`. They changed only in `3bf66ef`; later commits touch only `vectors/pins.json` (`c69e641`, `0990a6c`, `3bfdea5`) and `compat/test_gate.py` (`9cc4ac3`).
  - The `9cc4ac3` correction constructs absence explicitly in each negative fixture, recomputes the copy's hashes, and keeps the refusal assertions. It does not touch the R4 test.
- All 27 codec pins match both the working bytes and `9cc4ac3`.
- The R3 surface changed in B (`9dbc677`: `assembly.rs` adds `independent_configured`; `ic3_boundary.rs` turns the ignored success test into configured success). It changed only in module wiring in C (`1be9be6`, `e4cd7ca`).
  - The default refusal and the mutant-sensitivity tests are byte-preserved.
- C adds no codec type and no unbounded decode path. Its new physical roots get distinct recursive identities, so a mis-typed provisioning field or observation is refused by R1's own check. These roots are `(SignedRecord, Inventory)`, `Vec<Bytes>`, `(Option<TimeInterval>, u64)`, `Vec<(Digest, (Digest, String))>` and `(u64, u64)`.

**External Gyld, `03428fb..400cedc`.** The changes are R6 (Surface) help/README, a pins refresh, and an architecture test. None is an R1–R4 surface.
- The overlay's 59 implementation pins match Glade `3bf66ef` exactly, so their provenance is valid.
- Eleven of those files differ at HEAD because of B and C. This is consistent with the overlay being a pinned typed-candidate fixture that claims "no runtime satisfaction".

**Context retention and classification.** The original reviewer cannot be reached. I re-derived every original counterexample from its source trace rather than from writer GREEN. No new root is established:
- P3-1 is a residual of the existing nonarchitectural R4 root.
- The aggregate findings (P1-1 settle-refusal parking, P2-1 readiness/backoff, P2-2 cancellation) are distinct C roots, filed and counted once in the aggregate report.
- No third architectural root arises, and the cumulative caps are unchanged.

## 0. Evidence base

- **Original findings:** the A2 Code report (all 137 lines), RemPlan-1 (59 lines) and TypedRemediation1Evidence (55 lines).
- **Run log:** the TypedRemediation1 run log. Its compressed SHA-256 `5739628c…` and raw SHA-256 `ae3e2588…` match the recorded values. I read the section index and the R1–R4 RED/GREEN entries (lines 2–135 and 156–347).
- **Codec source:** `lib.rs:1–107`, `bounds.rs` (all), `values.rs:100–304`, `profile.rs` (all), `proofs.rs` (all), `batch.rs:262–292`, and the `schema/admission.rs` Event preflight.
- **Preflight coverage:** a read-only Python survey found that every `Canonical` impl that can carry an Operation overrides `preflight_value`.
- **Tests and entry points:** `tests/remediation1.rs` and `node/tests/ic3_boundary.rs` (all), `assembly.rs:314–332`, `independent/mod.rs:7–44`, `disk/metadata.rs:1–120`, `check-vectors.sh`, `gate.py` and `test_gate.py`.
- **Documents:** TypedContract lines 82, 86 and 102.
- **Changed-range scans:** `git log` and `git diff` over the codec, boundary and assembly surfaces from `3bf66ef` to `87d581f`.
- **Pin checks:** Gyld overlay pins against `3bf66ef` blobs, and codec pins against working bytes and `9cc4ac3`.
- **Final-tuple GREEN:** the C3a run log's gate runs at `87d581f` (`crdt-production`: 189 tests; the node gate passed 9/9 three times). I treat these as testimony.
- Nothing was built, tested or written.

## 1. Findings

### [P3-1] An explicit empty argument still selects candidate mode at the shell qualification entry

**Location:** `glade/contracts/crdt-recovery-codec/check-vectors.sh:8–9`. The pattern `case "${1:-}" in "") set -- ;;` treats a supplied empty argument the same as no argument.

**Violated invariant:** R4's closed argument set, with parity between the two entry points. Python's `gate.py ROOT ""` returns usage/exit 2.

**Reproduction:** run `sh check-vectors.sh ""`, for example automation invoking `check-vectors.sh "$MODE"` with `MODE` unset. Candidate validation runs and the script exits 0. The six-case matrix in `test_gate.py:85` does not include `[""]`.

**Impact:** a strict-mode invocation that was meant but misconfigured gets the candidate success status. This is the original R4 consequence, reduced to one input.

**Remedy:** use `if [ "$#" -eq 1 ] && [ "$1" != --pre-remote ]` as the refusal, so that only zero arguments selects candidate mode.

**Closure test:** add `[""]` to both command forms in `test_python_and_shell_options_are_closed_before_qualification`.

**Root:** nonarchitectural; a residual of R4, not a new root.

## 2. Invariant analysis

- **Identity is checked before typed construction.** Equality is enforced at `lib.rs:66`, ahead of both preflight and `decode_value`.
- **No collisions.**
  - Scalar KINDs are distinct (`u64`, `usize`, `u8`, `i64`, `bool`, `String`, `Digest`, `Bytes`).
  - Record KINDs come from `stringify!` with no duplicates.
  - Node-local KINDs are versioned (`Ic3DiskFloor/v2`).
  - Profile bodies are bound by CONTEXT, so the generic-substitution attack against `decode_profile` fails.
- **Budget is cumulative.**
  - The outer allocation-free scan runs before `try_decode_with`.
  - Embedded Operation interpretation charges the same `DecodeBudget` before `Op::decode`.
  - Depth starts one level below the containing byte string.
  - The batch decoder joins the item counter with a fixed depth origin, as documented at TypedContract line 86. The batch decoder is not part of the original counterexample.
- **Refusal is caused by the injected limit.** Each R2 regression pairs an at-cap acceptance with a below-cap Capacity on the same bytes.
- **R3 consumers are sensitive to selection.** The mutant flips the downstream observation. The configured success fails if `independent_configured` returns a refuser.
  - `independent_configured` ignores `&self`: it is a constructor namespaced under the assembly, and the seam its tests guard is the method itself. This is accepted B shape and was not demonstrated as a defect.
- **Fixture correction.** The negative tests construct missing or uncommitted qualification explicitly. Live accepted pins cannot hide a mismatch, and B1 stays tied to `434df3f` with unchanged authentication sources.

## 3. Risks and next action

**Residual risks below the finding bar:**
- `gate.py --pre-remote` with ROOT omitted treats the option as the root path and exits 1 with a traceback rather than usage. It fails closed.
- `Canonical::decode_value` remains an unbounded internal primitive by documented design.
- The Gyld overlay describes A2 bytes only.

**Next action:** record R1, R2 and R3 as closed and R4 as closed with the P3-1 residual (owner-authorized substitute closure). Fold the one-line P3-1 shell fix into the merged aggregate remediation; the aggregate NO-GO findings remain the gating work.
