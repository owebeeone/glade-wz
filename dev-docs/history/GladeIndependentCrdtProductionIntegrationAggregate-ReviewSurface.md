# Glade IC-3ABC independent CRDT production integration, cold consumer surface: SURFACE-AXIS REVIEW

**Review object:** The full settled IC-3ABC cold consumer surface: typed contracts, physical host lifecycle, the configured-node, API and protocol surfaces, and the external Gyld capture help. Read only through the named consumer documents and the one permitted `--help`. The controlling node document describes itself as an "UNREVIEWED frozen candidate consumer surface". Date 2026-10-05.

**Baseline:**

| Repository | Commit |
|---|---|
| Glade workspace root | `118f0718cfe1f28320b31ad00108c03f8c0bf92a` |
| Glade | `87d581fdd61d02050fab8eb07dbaff1516a6a96a` |
| Glial | `348eed97cd1ee4f677ea2866dfabe5a81cbebee1` |
| Glade-discover | `1054cfbb6871f4e51c6d9e80bfa0a1fe77956d69` |
| External Gyld | `400cedcf1fff74128f366af758a0c389a23435d7` |

- The tuple was verified at the start and again at the end. It was identical both times.
- Every member tree was clean. The only untracked files were the three Aggregate prompt files.
- Documents were read with `git show HEAD:<path>` at those commits.

**Date:** 2026-10-05

**Axis:** Surface. This axis covers the interface as a cold consumer meets it: placement, names, lifecycle pairs, defaults, and a first-day walk-through using only the documentation and help. Independent, adversarial, read-only. The other axis runs in parallel and nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: GO.** There are nine P3 findings and no P0, P1 or P2 findings. Each finding can be fixed in documentation or with an additive change, without a compatibility break. Under this axis's severity rule, that makes each one P3. Together they mean the first-day walk-through of the node route cannot be completed from the consumer documentation alone. The lane owner should track them.

---

## 0. Evidence base

**Brief.** I read `dev-docs/history/GladeIndependentCrdtProductionIntegrationAggregate-PromptSurface.md` in full. Its sha256 is `6520dce9…bbe4`, which matches the stated value.

**Controlling documents.** All were read in full at the root SHA, with line numbers taken from `nl -ba`:

| Document | Lines | sha256 (prefix) |
|---|---|---|
| `dev-docs/GladeIndependentCrdtProductionIntegrationNodeUsage.md` | 68 | `0f8ba10a` |
| `…TypedUsage.md` | 125 | `2cc2675a` |
| `…Authentication.md` | 33 | `ac396ef5` |
| `…PersistenceUsage.md` | 95 | `1dbf7704` |

**Gyld documentation.** I read Gyld `examples/README.md` lines 1121–1190 at `400cedc`. That covers the IC-1 overlay section and the "IC3 production adapter allocation candidate" section.

**Command run.** From the gyld checkout, `PYTHONPATH=src:. python3 -B scripts/capture_glade_crdt_production.py --help` exited 0. It reports:
- One-line description: "IC3 allocation overlay; no runtime satisfaction or mutable sibling dependency."
- `--repository` defaults to the checkout that contains the script. A relative path resolves against the current directory.
- `--output` is required and must be a new directory "for generated snapshot.json". A relative path resolves against the current directory. Existing directories are refused.

**Not read.** I did not read any implementation source, tests, design or plan documents, evidence, sidecars, linked design documents, peer reports, A2 reports or other prompts.

**Not inspected: `glade-node` usage text.** The node binary has no `--help`, and running or building it is not permitted. NodeUsage line 13 says its no-argument usage output names the new form. I could not check that claim.

## 1. Findings

### [P3-1] The only stop verb cuts in-flight rounds, with no drain, no way to quiesce, and no in-flight indicator

**Location**
- NodeUsage line 17: SIGTERM is described as "stop fresh local/exchange work, close owned sockets/links, await the same receive futures … settle exact observation or conservative loss".
- NodeUsage line 64: "stopping during another started receive may honestly retain permanent loss".

**Violated invariant.** A routine clean stop should be safe to use on a healthy pair. If it cannot be, the hazard and the way to avoid it must be visible to the operator.

**Sequence**
1. Nodes A and B are a healthy pair. A local append on B starts a content-triggered round, and A begins a guarded receive.
2. The operator sends SIGTERM to A, or to B.
3. In either case links close before the round finishes, so the receive is interrupted.
4. Under the IC3-SYNC-004 rule (every interrupted guarded receive is retained as permanent loss), the receiving node keeps that loss permanently.

**Impact**
- The documented guard, "wait for matching settled idle snapshots on both nodes", is a snapshot in time. Any new edit after it reopens the window.
- No log line shows that a round is in flight.
- The docs never say that stopping one node can permanently degrade its peer.
- The profile offers no reset (line 68).

**Remedy.** Either:
- drain started rounds within the configured deadline before closing links, and document the bound; or
- keep the abort behaviour, but document the race and the effect on the peer, and add an operator-visible quiesce step or an in-flight indicator.

**Closure test.** Send SIGTERM to A while B is part-way through receiving an inventory. Restart A. Both nodes should reach matching `idle … complete=true`. If abort is kept instead, the documentation must state this outcome.

**Classification.** New root, non-architectural. C-coordinator stop shape. This concerns how the stop verb behaves, not the deferred loss rule itself.

### [P3-2] Permanent loss and every other unsuccessful exchange state show only as a missing `idle` line, and the docs do not state the consequence

**Location.** NodeUsage lines 15, 52, 64, 66 and 68.

**Violated invariant.** The consumer documentation must state the operator-visible consequence of the loss rule accurately. A brief requirement says reporting the rule is in scope.

**What a replica with permanent loss reports**
- Line 64 prints `idle` only for a cut with "no Active guard, permanent loss, …".
- So a replica holding loss never prints `idle` again, true or false. Its only report is the API-level `complete_local=false` (line 66).
- By contrast, sticky kernel incompleteness does print `idle complete=false`.
- So two permanently incomplete states look different to the operator, and the one presented as "settled" is not the loss case.

**What the docs fail to say**
- Line 64's "normal healed pair" implies that healing restores `idle`. It does not if the partition interrupted a round.
- The docs never list what triggers loss:
  - a stop or crash of either node during a round;
  - a partition longer than the deadline during a round;
  - malformed or oversized input.
- None of the following has an output line: an unreachable peer, what "retry tick" retries, a refusal of the peer's authorization (`replica.hold`), the simultaneous-dial busy backoff, exhaustion of the re-base retry budget, and an orphan Active guard. Exit status values are not specified either.

**What an operator can do now.** The docs say only "preserve roots and report the exact stop" (line 68, in the SIGKILL context). The remedy is an open IC-4 question, and the docs should say so.

**Impact**
- A replica holding loss looks the same as one that is converging slowly, one whose peer is down, or one in busy backoff.
- The documented condition for stopping qualification then never completes.
- Operators are pushed toward wrong remedies, such as deleting roots.

**Remedy**
- State plainly: "loss means no `idle` line, indefinitely; there is no remedy in this profile; the remedy is IC-4".
- List the triggers.
- Add documented lines or exit codes for the unsuccessful states above.

**Closure test.** Interrupt a round on purpose. The documentation should predict exactly which lines the operator then sees.

**Classification.** New root, non-architectural.

### [P3-3] The generic receive example drops a drained permit on its error paths, and its safety premise is now out of date

**Location**
- TypedUsage lines 61–71, the `Err` arms that `return PersistResult::Refused(fault)`.
- TypedUsage line 76: "The actual current provider refuses before it invokes make."

**Violated invariant**
- TypedUsage line 96: "Keep the session and every still-live continuation."
- PersistenceUsage step 5 (line 61): a drained partial or unclassifiable result calls `retain_ingress_loss(permit, …)`.
- `retain_pending_ingress_loss` applies only after `settle_ingress` has been refused (PersistenceUsage line 64). Nothing is documented that can rebuild a permit once it has been dropped.

**Sequence**
1. A consumer copies the "actual generic call shape" and uses it with the B `DiskSession`. That provider does invoke `make`.
2. The peer sends malformed bytes, so `classify` returns `Err`.
3. The example drops the permit.
4. The guard is now an orphan. Close stays Pending, and same-instance rounds are parked (lines 57 and 62).

**Remedy**
- Return the drained permit from the error arms, or route them explicitly to the host's loss operation.
- Remove or qualify the line-76 premise, since the default provider still refuses but B's configured provider does not.

**Closure test.** Do a documentation re-read. Also run the example against `DiskSession` with a classification failure. Close should reach Closed with loss committed.

**Classification.** New root in the typed guide, non-architectural.

### [P3-4] There is no contract for configuring the second node of a pair

**Location**
- NodeUsage line 11 (PORT), line 35 (field 10), line 38, line 44 ("Never … reuse a creation identity for a new store"), line 62.

**Violated invariant.** The documented two-node route must be configurable from the docs.

**Guess points**
- Which profile fields must be identical on A and B: resource, declaration, policy cut, writer certificates, creation identity, namespaces.
- Which fields must differ: registration, plan and invocation namespaces, and possibly the creation identity. Line 44 suggests each node's store needs its own identity. Line 62 says "independent instances have separate … issuance namespaces".
- How to derive A's node key "Digest" and endpoint key from its seeds for B's field 10, including whether the "Digest" is the key itself or a hash of it.
- Which interface and protocol the node's own peer-facing endpoint binds, and how that relates to PORT. Only "Supply an explicit fixed port when configuring a direct peer address" hints at this.
- Port 0 (an ephemeral port) is still accepted when peers are configured. Peers then cannot dial this node at any fixed address.
- Whether `independent peer <endpoint>@<address>` reports the local endpoint or a remote peer.

**Impact**
- Copying the shared fields to both nodes may reuse a creation identity or issuance namespace across replicas. The docs do not say whether that would be refused or recorded as a rival.
- Writing field 10 correctly requires guessing.

**Remedy.** Add a pair recipe to NodeUsage that covers the points above. Decide whether port 0 should be refused when peers are configured.

**Closure test.** A cold reader configures A and B from the docs alone, and both print matching `idle`.

**Classification.** New root, non-architectural.

### [P3-5] The node route uses unstated values for inputs that the Rust contract makes explicit with no default

**Location**
- Authentication line 13 and PersistenceUsage line 11: `EvidenceConfig` requires a trusted root key and a finite session capacity.
- NodeUsage lines 21–38: the closed "twelve ordered fields" include neither.
- Authentication line 7 claims there is "no default trusted root, key, clock, resource or capacity".
- NodeUsage line 60: "configured retained-history/guard quotas".

**Other unstated values**
- The node's guard re-base retry budget. PersistenceUsage line 58 gives only the qualification witness's figure of three.
- The busy-backoff bound and which node yields (NodeUsage line 58).
- The value of `ReplicaOpen.expected_floor` in a `fresh=false` profile. Line 42 says the node takes it from the floor file.

**Impact**
- An operator cannot audit which root key the node trusts.
- An operator cannot predict when session capacity will stop local appends, because the profile does no garbage collection.
- Raising field 11's deadline may silently lengthen the collision backoff.

**Remedy**
- State the source of each value: which field it is derived from, or its fixed constant and value.
- Expose a value if it is truly fixed. That can be done additively.

**Closure test.** Each provider input traces to a profile field or to a documented constant.

**Classification.** New root, non-architectural. If any value proves to be a hidden constant, the decision to add a field or flag is the owner's.

### [P3-6] The store lifecycle has create but no documented dispose, and creation is a profile field

**Location**
- NodeUsage line 15 (startup order), line 33 (field 8 `fresh`), line 42 and line 44.
- PersistenceUsage line 39: "Existing/partial roots refuse fresh provisioning".

**Sequence**
1. The first start with `fresh=true` succeeds.
2. Re-running the same command line to restart is refused. The operator must re-encode the private, seed-bearing file with `fresh=false`, and no tool exists for that.
3. If a fresh start fails after the disk is opened (for example, the client listener cannot bind its port), the roots are already provisioned or partly provisioned. Nothing tells the operator which.
4. The docs say only "Do not delete roots … to make close succeed". They never document disposing of a disposable store.
5. The natural reset is to delete the roots and rerun the same profile. That silently reuses the creation identity, which line 44 forbids and which the node cannot detect locally. Peers keep the earlier store's history under that identity.

**Remedy.** Document:
- disposal (both roots, plus retiring the profile and identity, and what peers keep);
- which profile fields change between start and restart;
- the next step after a failed start, with a log signal that provisioning committed.

**Closure test.** Do the cold walk-through: create, restart, fail-retry, dispose.

**Classification.** New root, non-architectural.

### [P3-7] Nothing documents how to produce the route's signed inputs, how to send a local append, or how to read state back

**Location.** NodeUsage line 21 ("no shipped profile-generator"), lines 26–28, line 48 and lines 52–54.

**Gaps**
- No consumer document names the API, the signature domains or the policy grammar needed to produce:
  - the root-signed creation intent, policy cut (including `replica.hold` grants) and writer certificates;
  - the writer-signed append request.
- The local ingress framing is unspecified: length-prefix width, how a connection selects the independent instance, and response layout.
- There is no client.
- There is no documented read-back path from the node.
- The two guides describe the first message differently:
  - NodeUsage line 48: the client first sends a writer-signed `LocalChallengeBody` with role `local-append-request`.
  - Authentication line 15: `issue_challenge(SessionRequest)` returns a node-signed `LocalChallengeBody`.
  - A client author cannot tell which body is signed first, or by whom.
- It is also undocumented whether a retained local intent that the writer never retries (line 54) blocks close.

**Impact.** The "use it once" step is unreachable from the docs.

**Remedy**
- Either document the producer APIs, domains and wire format, or state that this route is driven only by the qualification harness and name that harness.
- Reconcile the message naming between the two guides.

**Closure test.** A cold client author completes one append from the docs alone.

**Classification.** New root, non-architectural. Key provisioning remains deferred as an outcome. This finding concerns only whether the configuration and protocol can be consumed.

### [P3-8] A root created through the narrow host cannot, per the docs, be reopened through the full host or the node route

**Location**
- PersistenceUsage line 43: narrow `open` derives a plan namespace.
- PersistenceUsage line 41 and NodeUsage line 42: full and node reopen require "the same … plan/invocation namespaces".

**Violated invariant.** The brief requires the narrow and full paths to interoperate in both directions, and requires that to be documented.

**Gap**
- The derivation of the plan namespace is not documented.
- The docs do not say how to read the retained namespace back, for example from Validated recovery.
- The reverse direction (full-created root, narrow reopen) is documented.

**Impact.** A narrow-created root that is opened through `open_replica` with a guessed namespace is refused ("does not silently replace an explicitly wrong logical namespace").

**Remedy.** Document how to obtain the retained namespace, or state that such roots can only be reopened through the narrow host.

**Closure test.** Narrow create, close, then `open_replica` using the documented namespace, then `load`, which should return Validated.

**Classification.** New root, non-architectural.

### [P3-9] The guides contradict each other on current status, and none links to the node route

**Location**
- TypedUsage line 3: "no new binary flag, configuration file … or peer route".
- TypedUsage line 5: "Binary routing/peer exchange remains C-pending".
- TypedUsage line 123: "currently refuses … no permission to enable automatic remote exchange".
- Authentication line 27: "pre-remote gate continues to refuse".
- PersistenceUsage line 95: "remains a candidate", although the brief records combined B as accepted.
- Gyld README line 1164: "remain IC3B/C qualification work".

**Gap**
- None of the TypedUsage, Authentication or PersistenceUsage guides links to NodeUsage.

**Impact**
- A consumer who starts from the typed guide or the persistence guide is told that the route documented in NodeUsage does not exist and is not permitted.

**Remedy.** Add one current-status statement and cross-links. Mark statements tied to a checkpoint as historical.

**Closure test.** Re-read the guides together. No current-tense statement contradicts NodeUsage.

**Classification.** New root, non-architectural.

## 2. Invariant analysis

### First-day walk-through, using documentation and help only

| Step | Result | Where it failed or needed a guess |
|---|---|---|
| Build | Passed | — |
| Write the profile | Stuck | P3-5, P3-7 |
| Configure the peer | Guessed | P3-4 |
| Start | Passed: refusing forms, absolute path and port range are documented | — |
| Append | No client | P3-7 |
| Observe | Only success lines | P3-2 |
| Stop | Racy | P3-1 |
| Restart | Requires re-authoring the profile | P3-6 |
| Undo or dispose | No documented command | P3-6 |

### Attacks that failed (these are what the GO rests on)

- **Opt-in and refusing defaults.** These hold.
  - The default assembly still refuses (TypedUsage line 3, PersistenceUsage line 3).
  - Default starts keep legacy behaviour.
  - Mixed, relative, repeated or unknown forms and invalid ports are refused before either route opens.
  - An invalid environment setting is refused.
  - There is no fallback to legacy after a failed start (NodeUsage lines 13–15).
- **No inferred key, path or migration.** This holds, apart from P3-5.
  - Absolute owned paths are required.
  - There are no default seeds or clock.
  - The legacy store is not migrated or sealed.
  - Floor format v1 is refused rather than migrated (PersistenceUsage line 91).
- **Utility eligibility does not mutate; retirement happens only after a Committed selection; Unknown retains the exact capability.** All three are consistent across TypedUsage lines 5, 87–90 and 125 and PersistenceUsage lines 66, 76 and 79.
  - Naming `can_settle` / `can_settle_received` was attacked. Each check mirrors its retirement verb (`can_X` with `X`), and the docs are explicit, so this is not filed.
- **Failure domain.** "LocalProcessRestart" is stated each time. Nothing claims quorum or power-loss durability (TypedUsage line 86, PersistenceUsage lines 51 and 74, NodeUsage line 52).
- **Close lifecycle.**
  - Pending and Closed are documented, there is no forced disposal, and the duplicate `close` traits are disambiguated explicitly (TypedUsage line 115, PersistenceUsage line 85).
  - Recovering from Unknown by process exit followed by an unclean reopen is documented (TypedUsage line 107).
- **Exchange safety.**
  - A busy link never preempts a receive that has started.
  - A timeout never demotes a holder, and nothing restarts the drained permit (NodeUsage lines 58 and 68).
  - Later inventories never clear incompleteness (TypedUsage line 113, PersistenceUsage line 81, NodeUsage line 66). IC3-SYNC-004 is stated consistently.
- **Lost-reply retry** returns the original receipt after a fresh possession exchange (NodeUsage line 52, Authentication line 17).
- **Gyld capture helper.** The input default, relative path resolution, requirement for a new output directory, the `snapshot.json` inspection entry, and deleting only the generated directory all hold. Help and README agree. Neither claims runtime satisfaction (README lines 1151 and 1162–1164; the help description).
- **`--independent-config` placement and name.** It is a flag that selects a mode and is mutually exclusive with the legacy forms. It uses the same "independent" vocabulary as the log lines and points to a version-tagged profile. Not filed.

## 3. Risks and next action

**Residual risks below the finding bar**
- The `glade-node` no-argument usage text was not inspected (no permitted command), so the cold check of the flag's one-line summary is unverified.
- The README's typed source pin, `3bf66efe…`, was not verified.
- The capture help's one-line description does not use a verb and does not say what it captures.
- `BeginRequest.current` is a caller field that the host ignores.
- Behaviour with zero configured peers (whether `idle` can print) is unstated.

**Next action.** Surface GO is recorded. Under the 2026-10-04 owner ruling, the lane owner may now send the original A2 Surface finding to this reviewer for the separate, owner-authorized substitute closure step on this same frozen tuple. The nine P3 documentation corrections should be tracked against NodeUsage, TypedUsage, PersistenceUsage and Authentication.
