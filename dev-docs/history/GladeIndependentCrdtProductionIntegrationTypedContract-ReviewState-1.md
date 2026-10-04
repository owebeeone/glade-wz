# IC-3A2 original typed State findings — substitute closure at the IC-3ABC frozen tuple — STATE-AXIS REVIEW

**Review object:** Owner-authorized substitute closure of the three original A2 State findings, P2-1, P2-2 and P2-3, from `history/GladeIndependentCrdtProductionIntegrationTypedContract-ReviewState.md` (SHA256 `dd4645bb…`).
- Closure is checked on the final settled IC-3ABC tuple.
- Glade range: initial typed implementation `8b0595551dd90f32da4698fff9358aa30dbf2548` to final `87d581fdd61d02050fab8eb07dbaff1516a6a96a`.
- External Gyld range: `03428fb36649d71541fd76f2471533e384be8209` to `400cedcf1fff74128f366af758a0c389a23435d7`.
- Controlling DRAFT: `dev-docs/GladeIndependentCrdtProductionIntegrationDesign.md` at root `118f0718…`.
- Typed status: owner accepted, independent closure deferred.

**This is an owner-authorized substitution, not originator verification.** The original State author ran in an earlier LLM session and cannot be reached. I am aggregate reviewer B (State+Safety). This closure is my second step, made after my blind aggregate report (`…Aggregate-ReviewStateSafety.md`) was filed. That report stands as written; this is a separate record.

**Baseline:**
- Tuple: root `118f0718cfe1f28320b31ad00108c03f8c0bf92a`, Glade `87d581fdd61d02050fab8eb07dbaff1516a6a96a`, Glial `348eed97cd1ee4f677ea2866dfabe5a81cbebee1`, glade-discover `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69`, external Gyld `400cedcf1fff74128f366af758a0c389a23435d7`.
- START and END were identical, and the member trees were clean.
- The brief's SHA256 `09bccd46…` matched.
- Sources were read with `git show <sha>:<path>` and scoped `git diff`.
- Nothing was built, run or written.

**Date:** 2026-10-05

**Axis:** STATE: durable-state semantics, restart legality, fail-closed decoding and consumer-witness credibility. Each original State counterexample was rechecked against the exact final source. Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: NO-GO.** One P2 blocks: a residual on the original P2-2 (R2) root. P2-1 (R1) and P2-3 (R3) are closed. I pre-commit to GO on a revision that resolves P2-1 below as specified.

---

## Prior-finding closure table

| ID | Disposition claimed | Original counterexample verified | Status |
| --- | --- | --- | --- |
| A2 State **P2-1** (RemPlan R1, architectural): generic physical envelopes erase the concrete identity type | Recursively concrete identity tree for Vec, Option, Box, tuple and map, checked before typed construction (`3bf66ef`) | **Yes.** `values.rs:109-279` overrides `root_identity` for every generic impl: `["Box",T]`, `["Vec",T]`, `["Option",T]`, `["Tuple2",A,B]`, `["BTreeMap",K,V]`. `lib.rs:66` compares the whole tree before preflight and `decode_value`. The original trace now fails: Box\<PlanKey\> bytes carry `["Box","PlanKey"]` and refuse as Box\<GuardId\> (`tests/remediation1.rs:30-76` also covers Vec, Option, both tuple positions, map key and value, and nested `Option<Vec<Box<_>>>`). No other generic `Canonical` impl exists in the codec or the node. The only duplicate identity string is the test-only legacy floor fixture. Codec `src/` is unchanged from `3bf66ef` to `87d581f`. | **CLOSED** (substitute) |
| A2 State **P2-2** (RemPlan R2, nonarchitectural): embedded Operation decoding bypasses injected name and item limits | Schema-aware preflight scans Operation CBOR inside the same per-call budget; batch operation nodes join the aggregate counter | **The decode side is verified.** `Operation::preflight_value` (`values.rs:280-291`) runs `budget.scan` at depth+1 with the shared item counter and name cap (`bounds.rs:53-104`). Records (`lib.rs:77-83`), containers and every hand-written enum (e.g. `Event` with Box\<Candidate\>, `Outcome` with ReadCut) propagate the budget. `decode_profile` preflights too (`profile.rs:61`). The batch path uses `DecodeBudget::with_used` (`batch.rs:275-277`). The root origin(256)/name 128 trace and the refs-over-items trace both refuse; tests `remediation1.rs:125-196` and `batch_decode.rs:127-143` cover them. **However**, the finding's required "valid bounded roundtrips" fails at the boundary: `encode` and `encode_profile` do not apply the interpreted budget that `decode` enforces (P2-1 below). | **OPEN**: residual on the same root (P2-1 below) |
| A2 State **P2-3** (RemPlan R3, nonarchitectural): node boundary witnesses do not consume the assembled adapters | Tests invoke providers returned by NodeAssembly; standalone refusers are relabelled; a selection mutant; future success follows the assembled open | **Yes.** In `tests/ic3_boundary.rs`, the former discarded-`_adapters` tests are now plainly `standalone_refuser_*` (L6-45, L68-100) and build no assembly. `consumer_detects_recovery_selection_mutant_instead_of_discarding_host` (L205-218) calls `open_replica` on `node.independent_adapters().recovery`, asserts Unavailable and that no downstream load/close runs. Returning a non-refusing assembled host would fail it, and the `WrongRecoverySelection` control proves the probe can tell the two apart. Assembled evidence verify, seal and observe refuse with exact query echo (L220-267). The former future-success RED now runs `node.independent_configured(..).recovery.open_replica` to a Validated genuine B image (L46-66). The production consumer uses the same assembled route (`independent/node.rs:169-175`). `assembly.rs:314-316` still returns refusing adapters by default. | **CLOSED** (substitute) |

## Changed-range analysis

**Glade, `8b05955` to `87d581f`**
- `3bf66ef`/`c69e641` is the typed correction plus vector pins. Its source diff touches the codec `lib`, `values`, `bounds`, `batch`, `profile`, the three schema files, `tests/remediation1.rs`, `batch_decode.rs` and `node/tests/ic3_boundary.rs`.
- After `c69e641`, the codec changes only in `compat/test_gate.py` and `vectors/pins.json`, which are B and C pin and negative-fixture work. So the R1/R2 correction bytes I inspected are the final bytes.
- The `test_gate.py` negatives now build absence explicitly (`crypto_qualification=None`, uncommitted status) and recompute file hashes. The first case asserts that non-strict validation passes before strict refusal; the second asserts the specific "nonexistent committed source pin" error. An unrelated hash mismatch cannot masquerade as the refusal.
- B then added `independent_configured`, genuine DiskHost/evidence and the real success test. C added the actual-node consumer.
- No later commit reverted or bypassed R1/R3.
- R2's decode coverage reaches every node decode root I traced: images, floor envelope (`disk/metadata.rs:73-84`), inventories and bundles.

**External Gyld, `03428fb` to `400cedc`.** Four files: the capture README, the capture script, the sources sidecar and an architecture test. These carry R4/R6 Surface/Code dispositions and have no State bearing.

**New-root classification**
- The residual below is **not a new root**. It is the original R2 root, "apply the caller's budget to embedded Operation syntax", enforced on only one side of the representation.
- It is nonarchitectural, so no cap increment follows from it.
- It does not duplicate any of my aggregate roots (aggregate P1-1 through P3-1 are C runtime and ingress roots), so nothing is counted twice.

## 0. Evidence base

**Testimony and process**
- Brief `…TypedContract-PromptState-1.md`.
- Original A2 State report.
- `TypedContract-RemPlan-1.md`.
- `TypedRemediation1Evidence.md`.
- Ledger sections from "IC-3A2 typed implementation" to "IC-3A2 corrected checkpoint".
- Design §§4-8.
- TypedContract L60 and L86-88; TypedUsage L119.

**Source at `87d581f`**
- Codec `src/lib.rs` (all), `values.rs` (all), `bounds.rs` (all), `profile.rs:1-63`.
- Schema KIND/preflight inventory (`admission.rs`, `production.rs`, `storage.rs`), `Outcome` (L225-278), `Event` (L346-410).
- `batch.rs` diff.
- Tests `remediation1.rs` (all) and the `batch_decode.rs` diff.
- `node/tests/ic3_boundary.rs` (all).
- `node/src/assembly.rs:312-332`, `independent/mod.rs`, `independent/node.rs:142-190`.
- `disk/metadata.rs:1-130`.
- `disk/paired.rs:35-130` (encode sites), `246-330`.
- `records/persist.rs:40-72`, `reserves.rs:1-35`, `storage.rs:21`, `bindings.rs:5-30`.
- wire `generated.rs:206-252` (Op layout).

**Diffs**
- `8b05955..3bf66ef --stat`.
- `c69e641..87d581f` (codec and admission-data).
- Gyld `03428fb..400cedc --stat`.

**Process**
- A duplicate-identity scan across record names and KIND strings.
- I did not open any other reviewer's report or prompt.

## 1. Findings

### [P2-1] R2 residual: the interpreted Operation budget is enforced only by `decode`, so `encode` accepts values its own limits cannot decode, including durably selected images

**Location**
- `contracts/crdt-recovery-codec/src/lib.rs:39-50`: `encode` calls `bounds::check` on the outer bytes only.
- `bounds.rs:76-82`: in the outer scan, a byte string (major type 2) is skipped opaquely.
- By contrast, `lib.rs:56-70` (`decode`) and `profile.rs:39-61` (`decode_profile`) add `T::preflight_value`, which scans every embedded Operation into the same item, name and depth budget (`values.rs:282-291`).
- `profile.rs:28-36` (`encode_profile`) has the same asymmetry.
- Writer consumers that select bytes without decode-verifying them: `node/src/independent/disk/paired.rs:288` and `:115`, plus `reserves.rs:11-17`. Each reopen decodes them through `paired.rs:255`.

**Violated invariant**
- The original finding's own closure requirement: "exact name-limit acceptance, one-byte excess refusal … and valid bounded roundtrips".
- TypedUsage L119: "Limits cover the outer syntax and the interpreted operation syntax together".
- TypedContract L60: the next image is "validated" before selection.
- Design IC3-DISK-001/006: a selected LocalProcessRestart image is restorable under its own signed limits.

**Reproduction** (exact arithmetic from the writer's own tests, `remediation1.rs:136-155`)
- **Items.** Let `L.items = 3 + count(inner) − 1`. Then `encode(&op, &L)` succeeds, because the outer `[identity, bytes]` costs 3 items. `decode(that, &L)` returns `Capacity`.
- **Names.** With `name_bytes = 32`, `encode(&operation(33,0), …)` succeeds, because the origin sits inside opaque bytes; `decode` refuses.
- **Depth.** With `depth = 3`, encode succeeds and decode refuses.
- **Production path.**
  - Each Operation embedded in a ReplicaImage adds roughly 20+ interpreted items (Op map plus refs). These come from Accepted/Candidate rows, pending queries, and staged acceptances whose verified and seal queries each carry the Operation.
  - None of those items are counted when `PairStore::transact` encodes and selects the image. The selection is reported `Committed`, and the receipt is returned.
  - The live process never re-decodes the image.
  - When a replica grows into the band where outer items fit `decode.items` but outer plus interpreted items do not, the last acknowledged image is durably selected. Every later reopen then fails at `PairStore::read`, and the replica becomes permanently unopenable under its signed limits.
  - Reaching that band depends on configuration: `decode.items` must bind before the image-byte, inventory and obligation quotas. I did not establish that the qualification fixture (items 20,000) reaches it first; the closure test must.
- The batch path is **not** affected: `storage.rs:21` decode-validates the binding before Prepared is persisted.

**Impact:** Under its own signed limits, a writer can make acknowledged state unrecoverable at the next restart. This contradicts the R2 boundary guarantee and LocalProcessRestart restartability. It fails in the losing direction (refusal, not invention), but there is no reset path once it happens.

**Remedy:** Make the budget a property of the representation.
- `encode` and `encode_profile` run the same `T::preflight_value`, with the budget continuing from the outer scan, and refuse (`Capacity`) exactly where `decode` would.
- Or, at minimum, every durable writer decode-verifies under identical limits before intent/selection, so the old image stays selected and the result is `Refused`.
- Document the encode side in TypedUsage and TypedContract.

**Closure tests**
- A codec property: for the root Operation item, name and depth boundaries, nested Candidate/TransferBundle and repeated-operation fixtures, `encode(v, L)` is `Ok` if and only if `decode(encode(v, L), L)` is `Ok`. Run a RED first on the current encoder.
- A B-level witness: grow an image whose interpreted count crosses `decode.items` while its outer count does not. The checkpoint must be refused before intent/selection, the prior image must reopen, and no `Committed` may be reported for the unrestorable image.

**Root:** The original R2 root (nonarchitectural, enforcement placement), not a new root.

## 2. Invariant analysis

- **R1 identity is unambiguous.** Head tags are distinct per container, and named record and enum identities are unique (the only duplicate is a test-only legacy fixture describing the same layout). Box\<T\> and T have different identities. Every production root I traced uses a concrete or recursive identity: tuple roots in exchange and image decodes, and `Vec<Bytes>` profiles. Nested field types are fixed by named record schemas, which is the remedy the original finding allowed.
- **R2 decode coverage.**
  - It reaches every enum variant that carries a Candidate, Query or ReadCut, and every record, container and profile.
  - Opaque payload, proof, intent and observation bytes stay uninterpreted, consistent with TypedContract L86.
  - Name caps apply only to the Op's text fields (share, glade_id, origin, head origins). The payload is a CBOR byte string, so there is no over-refusal of long text payloads.
  - The full generic CBOR tree is still materialized before preflight, but the allocation-free outer scan bounds it first. Interpreted fields are scanned before any `Op::decode` allocation.
- **R3 wiring sensitivity.** The default assembled refusal prevents downstream session work. A mis-wired default would fail the assembled assertion. A mis-wired configured route would fail the genuine-Validated test and C's recorded nodeplan mutant (not rerun here). Production composes only through `NodeAssembly::independent_configured`.
- **Negative qualification fixtures** construct absence explicitly and pin the expected refusal message. Live accepted pins cannot make them pass vacuously.
- **Batch symmetry holds**, because the writer validates through `bindings::check` before persistence.

## 3. Risks and next action

**Residual risks**
- I did not compute the exact reachability of the image-path band for the qualification limits.
- The node `FloorEnvelope` contains no Operations, so the floor path is unaffected.
- Remote bundles also have the encode/decode asymmetry, but are far below item caps in practice.
- My aggregate State+Safety findings (P1-1 to P3-1) remain separate open C roots and are not re-counted here.

**Next action:** A confined nonarchitectural correction of the R2 encode-side enforcement with the closure tests above. Then a substitute re-verification of this row on the new tuple. R1 and R3 stay closed unless their bytes change.
