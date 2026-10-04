# IC-3A2 typed API consumer guide (TypedUsage), substitute closure of original Surface findings P3-1/R5 and P3-2/R6: SURFACE-AXIS REVIEW

**Review object:** Closure of the two original A2 Surface findings at the final settled IC-3ABC tuple.
- **Findings under closure:**
  - P3-1/R5: the unresolved-session handoff had no documented shutdown and reopen sequence.
  - P3-2/R6: the capture helper did not state its input default or the workflow for its generated output.
  - Both come from `dev-docs/history/GladeIndependentCrdtProductionIntegrationTypedUsage-ReviewSurface.md`, sha256 `761d5c6f…9122`, filed in commit `934bf93`.
- **Documents checked:**
  - `dev-docs/GladeIndependentCrdtProductionIntegrationTypedUsage.md` (sha256 `2cc2675a…`).
  - The linked `dev-docs/GladeIndependentCrdtProductionIntegrationPersistenceUsage.md` (sha256 `1dbf7704…`).
  - Gyld `examples/README.md`, IC3 capture section (file sha256 `0312c301…`).
  - The `--help` output of `capture_glade_crdt_production.py`.
- **Nature of this record:**
  - This is a substitution authorized by the owner, not verification by the originator. The original A2 Surface author ran in an earlier LLM session and cannot be reached.
  - The owner's ruling of 2026-10-04 assigns this closure to the cold aggregate Surface reviewer. That reviewer is the author of this record.
  - This record is separate from that reviewer's blind aggregate report, `…Aggregate-ReviewSurface.md`, which stands unchanged.
- **Date:** 2026-10-05.

**Baseline:**

| Repository | Commit |
|---|---|
| Glade workspace root | `118f0718cfe1f28320b31ad00108c03f8c0bf92a` |
| Glade | `87d581fdd61d02050fab8eb07dbaff1516a6a96a` |
| Glial | `348eed97cd1ee4f677ea2866dfabe5a81cbebee1` |
| Glade-discover | `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69` |
| External Gyld | `400cedcf1fff74128f366af758a0c389a23435d7` |

- All five HEADs matched at the start and at the end.
- All member trees were clean. The only untracked files at root were generated prompts and verbatim reports.
- Documents were read with `git show HEAD:<path>`. Changed ranges were taken with a scoped `git diff` from the original A2 baselines: root `c3608e28…` and Gyld `03428fb3…`.

**Date:** 2026-10-05

**Axis:** Surface: whether a cold consumer can follow the failure, shutdown and reopen recipes and the capture helper's create, inspect and discard steps from the documentation and help alone. Independent, adversarial, read-only. The other axis runs in parallel and nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: GO.** There are no P0, P1 or P2 findings. Both original findings are closed by this substitute closure. One P3 residual is restated below. It is the same root already filed as aggregate Surface P3-3, so it is not a new root and should be counted once.

---

## Prior-finding closure table

| ID | Disposition claimed | Original counterexample verified | Status |
|---|---|---|---|
| P3-1 / R5: unresolved-session handoff lacks a shutdown and reopen sequence | Writer added TypedUsage §"Failure, shutdown and reopen handoff" (lines 92–107): a B loss pointer, a no-forced-disposal rule, and a six-row table from each outcome to the next action, plus the supervisor and unclean-restart boundary. The B lifecycle is in PersistenceUsage. | **Steps 1, 3 and 4 no longer reproduce.** Every path now ends at a named operation or an explicit stop, and none erases an obligation (retrace in §2). **Step 2 still reproduces exactly as written**: the example's `Err` arms (lines 61–71) still return `Refused` and drop the drained permit. On the now-qualified B provider, that permit is what PersistenceUsage's named loss operation `retain_ingress_loss(permit, observed_bytes)` (line 61) requires. Following the sample therefore reaches only the lost-capability stop (TypedUsage line 104), which is still an explicit stop. | **CLOSED** (owner-authorized substitute) on R5's root. The step-2 residual is a different root, already filed as aggregate P3-3 and restated below as P3-1. |
| P3-2 / R6: capture helper omits its input default and generated-output workflow | Help now describes both options. README lines 1167–1190 add the meaning, default and path resolution of `--repository`, how `--output` resolves, the requirement for a new directory, `snapshot.json` as the inspection entry, an inspect command, and how to discard only the generated directory. | **Every step is resolved.** Step 2: both option descriptions are now present in the observed help. Step 3: meaning, default and relative resolution are stated in both help and README, and the two agree. Step 4: README names the principal entry `snapshot.json`, gives `python3 -m json.tool …/snapshot.json`, and gives `rm -r -- /tmp/gyld-ic3-capture`, the same path as the create command at line 1156, with an explicit "do not remove" list for source files. | **CLOSED** (owner-authorized substitute). The original closure check also asked for a regression test asserting the help text. That test was not inspected, because tests are outside this cold mandate. Closure rests on the owner's doc-and-help criterion for this step. |

## Changed-range analysis

**TypedUsage, `c3608e28` to `118f0718`**
- 28 lines inserted and 6 deleted, from four commits: `400f597`, `db29535`, `c8d778e`, `f0b1c32`.
- Changed hunks:
  - the status line (line 3) and the B update (line 5);
  - the key and floor ownership sentence (line 12);
  - the open and load wording (lines 18 and 20);
  - step 5's rule that only a successful result may settle (line 32);
  - the new handoff section (lines 92–107);
  - the container-identity and limits sentence (line 119);
  - the `IngressAuthority` retirement order (line 125).
- The range fully covers R5's required correction. That correction asked for a table, the disposal and reopen boundary, retention of bindings, the steps owned by the host, and an explicit stop at the A2 stage.
- **Context left untouched has become partly invalid:**
  - The example code (lines 43–73) and the line 76 sentence, "The actual current provider refuses before it invokes make", were not changed. B's configured `DiskSession` does invoke `make`, so line 76 now reads as out of date, and the example's dropped permit now matters. This is the P3-1 residual below.
  - Line 3 says "no new binary flag, configuration file … or peer route in this checkpoint", and line 123 says the gate "currently refuses". Both conflict with the C node guide at the same tuple. This is aggregate P3-9 and is not related to R5 or R6.

**PersistenceUsage**
- The file is new since `c3608e28`, so the whole file is in the changed range. It was read in full as the B lifecycle that TypedUsage links to.

**Gyld README, `03428fb3` to `400cedc`**
- 27 lines inserted and 2 deleted at lines 1159–1190.
- The pin sentence was updated. The new paragraphs exactly cover R6's required correction.
- Unchanged context, "Those remain IC3B/C qualification work" (line 1164), is out of date with respect to B acceptance. That is already covered by aggregate P3-9.

**Root classification**
- No new roots.
- R5 and R6 were two of the recorded typed non-architectural roots. Both are now closed by substitution.
- The residual counts once, under aggregate P3-3, as a non-architectural root in the typed guide.
- No typed architectural root was found, so the STOP cap is not triggered.

## 0. Evidence base

**Brief.** I read `…TypedUsage-PromptSurface-1.md` in full. Its sha256 is `ed968e88…5700`, which matches the stated value.

**Original A2 Surface report.** I read it in full, lines 1–131. This report is its successor.
- R5 is at lines 65–86.
- R6 is at lines 88–109.
- The baseline is at lines 7–13.

**TypedUsage at `118f0718`.** Read in full, lines 1–125. The lines relied on most are:
- 3–5 (status and B pointer);
- 26–34 (receive rules);
- 43–76 (example and premise);
- 80–90 (abandonment and persistence results);
- 92–107 (handoff section and table);
- 115 (close).

**PersistenceUsage.** Read in full, lines 1–95. The lines relied on most are:
- 41 (reopen floor digest);
- 57–64 (receive lifecycle; `retain_ingress_loss` at 61; `retain_pending_ingress_loss` at 64);
- 72–79 (results, `retry_ingress`, `record_observation`);
- 85–91 (close, drop, SIGKILL, marker stops).

**NodeUsage, for the C retrace only.** Lines 17 and 68 (sha256 `0f8ba10a…`). This consumer guide was read at the same tuple during the aggregate step. It is not linked from TypedUsage.

**Gyld README.** Lines 1146–1190.

**Commands**
- Scoped `git diff` of TypedUsage, PersistenceUsage (stat only) and the Gyld README between the A2 baselines and the frozen tuple. Results are summarised above.
- `PYTHONPATH=src:. python3 -B scripts/capture_glade_crdt_production.py --help` exited 0. Its option text says:
  - `--repository`: "Gyld application fixture checkout (default: the application checkout containing this script); a relative path is relative to the current working directory".
  - `--output`: "required new directory for generated snapshot.json; relative paths are relative to the current working directory; existing directories refuse".

**Not read or run.** No source, tests, design or plan documents, evidence, sidecars, other prompts or peer reports. Capture was not executed and nothing was built.

## 1. Findings

### [P3-1] On a qualified provider, the typed guide's failure recipe does not keep the drained permit or route it to B's named loss operation

This is the same root as aggregate Surface P3-3. It is restated here as R5's residual and is **not a new root**.

**Location**
- TypedUsage lines 61–71: the `Err` arms return `PersistResult::Refused` and drop `permit`.
- TypedUsage line 76: "The actual current provider refuses before it invokes make."
- TypedUsage line 94: the B pointer names only `retain_pending_ingress_loss`, which applies after a refused settle, and describes its link as covering "observation-marker and … reopen stops".
- TypedUsage line 102: the row for a cancelled continuation says "then settle with an honest observation/checkpoint".

**Violated invariant**
- TypedUsage line 96: "Keep the session and every still-live continuation."
- PersistenceUsage line 61: a drained partial or unclassifiable result, or a drained `Err` result, uses `retain_ingress_loss(permit, observed_bytes)`.
- PersistenceUsage line 60: an `Err` or over-bound result "cannot settle normally".

**Sequence**
1. A consumer runs the generic helper over B's `DiskSession`.
2. A peer's bytes fail classification.
3. The helper drops the drained permit.
4. `retain_pending_ingress_loss` refuses, because no settle continuation was ever refused.
5. `retain_ingress_loss` cannot be called, because the permit is gone.
6. The guard is now an orphan. Close stays Pending (PersistenceUsage line 85), and the path ends at TypedUsage line 104's lost-capability stop.

**Impact**
- No obligation is erased, and the path ends at an explicit stop. That is why R5 closes.
- But a failure that could have been settled through the named loss operation becomes a session that can never be closed cleanly.

**Remedy**
- Return the drained permit from both error arms, or route them explicitly to the host's loss operation.
- Name `retain_ingress_loss` in line 94 and in the cancellation row.
- Qualify line 76 as applying only to the default assembled provider.

**Closure test**
- Re-read the guide: a cold reader following the TypedUsage sample on B after a classification failure should reach `retain_ingress_loss`, then a Committed result, then close returning Closed.
- Add an executable check of the same path.

**Classification.** Non-architectural, in the typed guide. Count it once, under aggregate P3-3. It does not block.

## 2. Invariant analysis

### R5 retrace using the corrected B and C lifecycle, without design knowledge (held)

- **Receive `Err` or classification failure, with the permit kept.**
  1. Call `retain_ingress_loss` (PersistenceUsage line 61).
  2. A Committed result allows a clean close but completeness stays false (TypedUsage line 94, PersistenceUsage line 64).
  3. Close returns Closed (PersistenceUsage line 85).
  4. Reopen with the exact floor digest (line 41), then call `load`, which returns Validated.
  - If loss publication fails, the original continuation stays owned and close stays Pending (line 64). The floor guard survives restart (line 79).
- **Cancellation.**
  - If the work is still owned: cooperate with cancellation, join until Ready, then settle, or retain loss if settling is refused (TypedUsage line 102, PersistenceUsage lines 64 and 85).
  - If the capability was lost: dropping it is not proof that work drained (PersistenceUsage line 87). The guard is an orphan and close stays Pending, which is an explicit stop (TypedUsage line 104). The docs never claim that dropping the permit resolves the obligation (TypedUsage line 96).
- **Unknown.**
  - The host keeps the exact intent (TypedUsage line 87, PersistenceUsage line 76).
  - `retry_ingress` applies only while physical custody is still usable (PersistenceUsage line 79).
  - An Unavailable result from `load` or `recover` means stop and preserve custody (line 77).
  - Termination leads to an unclean restart that keeps the old guards and floors (TypedUsage line 107). An unresolved marker is an explicit stop that cannot be bypassed (PersistenceUsage line 91).
  - Replacement guards and attempts are forbidden (TypedUsage line 103).
- **Close Pending.**
  - Keep the session and both locks, drive only work that is already owned, then call close again. A forced dispose is not available, and dropping the session is forbidden as a substitute (TypedUsage lines 96 and 104, PersistenceUsage lines 85–87).
- **A2 default provider.** `open_replica` returns Unavailable, and the guide says stop (TypedUsage line 100).
- **C node route.**
  - SIGTERM waits for the same receive futures to finish and settles either an exact observation or conservative loss. A close error or Pending close is reported as an unsuccessful stop that keeps its obligations, and the docs forbid deleting roots (NodeUsage line 17).
  - After SIGKILL, the orphan Active guard stays pending (line 68). That is an accepted limitation.
- **Erasure checks.** In every path I attacked, neither a timeout, a dropped permit, a session replacement nor a fresh guard erases an obligation.

### R6 (held)

- Help and README agree on:
  - the meaning of `--repository` (the Gyld fixture checkout, not a Glade checkout);
  - its default (the checkout containing the script, regardless of the current directory);
  - relative paths resolving against the current directory;
  - `--output` being required, new and resolved against the current directory, with existing directories refused.
- The README names `snapshot.json` as the principal entry.
- Its create, inspect and discard commands all use the same path.
- Disposal is limited to the exact generated directory, with an explicit list of what must not be removed.
- Neither help nor README makes any runtime or activation claim.

## 3. Risks and next action

**Residual risks below the finding bar**
- The help-text regression test asked for by R6's original closure check was not inspected. If the help text regressed, a cold reader would not see it.
- The README does not say whether `--output` creates missing parent directories.
- The docs' stale status statements, aggregate P3-9, remain.
- This closure is a substitution and cannot stand in for verification by the original author.

**Next action.** The lane owner should file this report verbatim as the substitute closure of R5 and R6. It should be kept separate from the aggregate Surface verdict, and the residual should be counted once, under aggregate P3-3.
