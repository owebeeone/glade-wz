# Survey CN: Glade-facing interfaces of Glade's consumers

Surveyor scope: the Glade-facing interfaces of `grip-core`, `grip-react` (and
`grip-react-demo`), `glade-gyld`, `glade-gwz`, `grazel` (including `generated/` and
both copies of `grazel-app.glade`) and `ggg-viz`. Only what each consumer needs from
Glade and how it uses Glade is catalogued; consumers' internal functions are not.
Read-only survey, 2026-10-05. Actor in every row is the consumer named in the row.

Consumers with no Glade-facing surface:
- `grip-react`: no import of, or reference to, Glade, glade-decl or glial
  (`grep` over `grip-react/src`, `grip-react/package.json`). It reaches Glade only
  through `glade/demo`, which is Glade-side.
- `grip-react-demo`: no Glade usage (`grep` over `grip-react-demo/src`).

## 1. identity-trust

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-001 | Choose a writer origin | Each supplier names its client origin `glade-<gwz/gyld>:<share>:<glade_id>`, the same string in every process of a deployment. | glade-gwz, glade-gyld / startup | implemented | `glade-gwz/src/supplier.rs:102`; `glade-gyld/src/supplier/attach.rs:82`; `glade/client-rs/src/client.rs:381` | Node-side chains keyed by this origin | Sync construct, before `connect` | The origin is a self-chosen free string, not a key. A stable origin gives restarts the obligations in CN-007 and CN-011. No consumer test runs two processes with one origin; the outcome is unknown. |
| CN-002 | Present a supplier principal | Passes `--principal` (grazel passes `grazel`) to `SupplierConfig`, and the kit sends it in Hello. | glade-gwz, glade-gyld, grazel / startup | implemented | `glade-gwz/src/supplier.rs:105-111`; `glade-gyld/src/supplier/attach.rs:85-91`; `grazel/src/lib.rs:339-349,374-385`; `glade/client-rs/src/supplier.rs:231-241` | none | Async Hello, once per supplier; best effort | Unauthenticated. A Hello failure is ignored ("identity as data", `glade/client-rs/src/supplier.rs:236-238`). |
| CN-003 | Name the desk principal | grazel validates `--principal` against node Hello rules and serves it to browser tabs. | grazel / startup | implemented | `grazel/src/lib.rs:396-424,504-520` | none | Sync parse | Encodes node rules: an empty name binds no principal, and 64 lower-case hex digits read as a node id (`grazel/src/lib.rs:399-401`). This is an implicit contract with the node's Hello parser (LN). |

## 2. authorization

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-004 | Supply bootstrap grants as data | App files declare `seed <principal> <share> <verbs>` and `revoke <principal> <share>`, which compile to grant records at load. | grazel (app files); glade-gwz and glade-gyld test fixtures / node load | partial | `grazel/apps/grazel-app.glade:45-56`; `grazel/apps/gyld-app.glade:71-78`; `glade-gwz/tests/fixtures/gwz-test-app.glade:17-18`; `glade-gyld/tests/fixtures/gyld-test-app.glade:26-27` | Grant records on the home share (node) | Node startup | The fixtures say "data only — enforcement is stage-2". Seeds name `owner`, while suppliers Hello as `grazel` (CN-002). The `revoke` line is refused by a node built before Step 4.3 (`grazel-app.glade:52-55`). Cross-ref DD, LN. |
| CN-005 | Attribute a run to a requester | Takes attribution from the payload's `principal`, falling back to the configured principal; the wire carries no requester identity. | glade-gwz, glade-gyld / client exchange | implemented | `glade-gwz/src/supplier.rs:226-227`; `glade-gyld/src/supplier/exchange.rs:61-66`; `glade/wire-rs/src/generated.rs:479-484` | Stamped into log records | Sync, in the handler | The requester asserts the principal. `ExchangeReq` is `{share, glade_id, corr, payload}` only, so a provider cannot learn the authenticated requester. Friction for the authorization redesign. |
| CN-006 | Gate commands app-side | Allow-list of verbs plus argument and path guards is the only access check on the exchange surfaces. | glade-gwz, glade-gyld / client exchange | implemented | `glade-gwz/src/supplier.rs:229-240`; `glade-gwz/README.md` "Stage-1 allow-list"; `glade-gyld/README.md:298-314` | none | Sync | glade-gwz's README says stage 2 replaces the list with per-verb grants. No Glade authorization decision reaches the supplier. |

## 3. key-custody

No CN functions. No consumer holds, generates or uses a Glade key. glade-gyld's
model and GitHub keys are not Glade keys (`glade-gyld/README.md:425-432`).

## 4. storage-durability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-007 | Mint run ids unique across restarts | Run ids are `run-<base36 ms>-<n>` (and `boot-<session>`) because the node keeps output logs across a supplier restart. | glade-gwz, glade-gyld / client exchange | implemented | `glade-gwz/src/supplier.rs:147-209`; `glade-gyld/src/supplier/run_ids.rs:1-60` | Node's `gwz.output` / `gyld.output` chains keyed by run id | Clock read once per process | Workaround for CN-001: a reused key lands on an earlier run's chain and the node refuses it. The code is duplicated in both suppliers. Tested by glade-gwz integration test 6. |
| CN-008 | Keep conversation transcripts in a Glade log | Uses the `gyld.ask` log, keyed by conversation, as the only transcript store, and reads it back to replay prior turns. | glade-gyld / client exchange (`explain`) | implemented | `glade-gyld/src/supplier/consultation.rs:69-93`; `glade-gyld/README.md:650-660` | Node `gyld.ask` chains | Async; resume before the read | The transcript's durability depends on Glade retention `from-cursor` (`gyld-app.glade:52`) and on chain integrity. Tested: `a_restarted_supplier_keeps_writing_an_open_conversation`. |
| CN-009 | Keep app storage outside Glade | grazel lays out `<data>/{sys,files,config,state}`, runs the node with `GLADE_HOME=<data>/sys`, and points supplier roots under `files/`. | grazel / startup | implemented | `grazel/src/lib.rs:259-265,307-313,353-359,468-480`; `grazel/README.md` "App-owned storage seam" | `<data>/sys` (the node's), `<data>/files` (suppliers'), `<data>/state` (grazel) | Sync, before spawn | The "data seam" rule: Glade sees only declared surfaces. grazel passes no store path, so the node picks its own store location under its instance cache (`grazel/src/lib.rs:267-271`). |
| CN-010 | Hold Glade addresses in app state | grazel's generated store has `(share, glade_id, key)` columns (`surface_ref`, `environ_window.facet_*`). | grazel / startup | implemented | `grazel/generated/p8_grazel_gryth_application_state/src/lib.rs:123-146,180-184,215-217`; `grazel/src/lib.rs:486-493` | `<data>/state/grazel.sqlite3` | Sync rusqlite | Production calls only `workspace_create_if_absent("ws-razel", …)`. The share name is duplicated between the sqlite row and the app file (`grazel/src/lib.rs:20-21`). This code is generated. |

## 5. replication-sync

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-011 | Resume own chain before writing | Subscribes each `(glade_id, key)` once per process so the next append continues seq, prev and lamport after the stored head. | glade-gyld / internal (first write per chain) | implemented | `glade-gyld/src/supplier/writer.rs:1-111` | Reads node chain heads | Async; a tokio Mutex is held across the replay | Relies on the subscribe ack naming heads and on the replay finishing before return (writer.rs cites GladeSubstrateV1 §6 R5/R7), and on the node's equivocation refusal (`node/src/store.rs`). This duplicates the kit's `resume_surface` (`glade/client-rs/src/supplier.rs:114-117,296`). glade-gwz does not resume. Cross-ref CL, LN. |
| CN-012 | Republish value surfaces at attach | After serving starts, publishes the build already in the bundle root, or runs the first build. Stale publications are dropped by checking `latest.json`. | glade-gyld / startup, after a build | implemented | `glade-gyld/src/supplier/attach.rs:117-136`; `glade-gyld/src/supplier/publication.rs:10-72`; `glade-gyld/README.md:1140-1167` | Node value chains; bundle `latest.json` | Spawned task; resume all, then write | Correctness rests on value LWW by `(lamport, origin)` and on `(origin, seq)` dedup (`README.md:1160-1167`). Tested: `a_restarted_supplier_republishes_over_its_own_earlier_value`. |
| CN-013 | Read a surface by folding locally | Folds a log, or a value in tests, from the client's session after subscribing. | glade-gyld; tests of all three / internal | implemented | `glade-gyld/src/supplier/consultation.rs:82-87`; `glade-gwz/tests/integration.rs:416-445`; `glade/client-rs/src/client.rs:646-654` | none (client memory) | Async | The only production read of Glade data by a consumer is glade-gyld's transcript replay. |

## 6. consensus-exclusive

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-014 | Declare the serving workspace | `workspace ws-razel razel` makes the loading node register a WorkspaceEntry and mint and renew the ServeClaim, so exchanges route Local. | grazel (app files); test fixtures / node load | implemented | `grazel/apps/grazel-app.glade:57-64`; `grazel/apps/gyld-app.glade:80-84`; `glade-gwz/tests/fixtures/gwz-test-app.glade:20-21` | WorkspaceEntry and ServeClaim (node) | Node startup; renewal is node-owned | Deployment chooses the holder: whichever node loads the file (`grazel-app.glade:59-62`). Both app files declare it, and registration is idempotent by diff (`grazel/README.md` "App declarations"). Cross-ref LN. |

## 7. resource-model

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-015 | Declare surfaces in app files | Supplies `glade-app v1` files with `app`, `binding <id> <shape> <authority> <zone> <retention>`, `service <name> <exchange-id>`, seeds and workspace lines. | grazel; test fixtures / node load | implemented | `grazel/apps/grazel-app.glade`; `grazel/apps/gyld-app.glade`; `glade/apps/grazel-app.glade`; `glade-gwz/tests/fixtures/gwz-test-app.glade`; `glade-gyld/tests/fixtures/gyld-test-app.glade` | Declaration records (node home share) | Loaded at node start | `grazel-app.glade` is kept byte-identical in two repos by hand (`grazel-app.glade:10-13`; a `diff` confirms they match today). The gyld fixture lacks `gyld.file`, `gyld.appearance` and `gyld.desk`, which `gyld-app.glade:45-66` declares. Cross-ref DD. |
| CN-016 | Load several app files | Passes `--app` repeatedly (grazel's, then gyld's when the gyld leg is on, then each `--node-app`). | grazel / startup | implemented | `grazel/src/lib.rs:276-299`; unit test `grazel/src/lib.rs:596-635` | Declaration records | Node startup | Relies on the node registering files in order with idempotent-by-diff registration (`grazel/README.md` "App declarations"). |
| CN-017 | Pre-declare surfaces for other providers | Declares surfaces that grazel itself never serves, so they exist node-side before any provider. | grazel / node load | implemented | `grazel/apps/grazel-app.glade:24-38`; `grazel/apps/gyld-app.glade:56-66` | Declaration records | Node startup | Covers `chat.*` (an in-UI TS supplier), `ws.tree`, `ws.files` (swmr), `ws.diff` (private), `term.log`, and `gyld.appearance` / `gyld.desk` (private, key `self:<principal>`, which the client builds). No provider for `ws.*` or `term.log` was found in the consumer repos. |
| CN-018 | Declare a tap as a share surface | grip-core taps carry an optional `ShareDecl {gladeId, shape, authority?, domain?, zone?}` typed by the glade-decl enums. | grip-core / app construction | implemented | `grip-core/src/core/share_decl.ts:17-40`; `grip-core/src/core/tap.ts:21-26,54-55`; `grip-core/src/core/atom_tap.ts:67-68,81-86` | none | Sync, plain data | Only `AtomValueTap` carries it. `ShareDecl` is not exported from the package root (`grip-core/src/index.ts:34`). glade/grip-share re-declares it structurally with `string` fields (`glade/grip-share/src/decl.ts:18-26`). |
| CN-019 | Key a surface by consumer convention | Picks keys within one surface: run id, conversation id, stream id, `<stream>/<perspective>`, `<stream>/<file>`, and the reserved `_bundle/<file>`. | glade-gwz, glade-gyld / internal | implemented | `glade-gyld/src/publish.rs:47-84`; `glade-gyld/README.md:1093-1102`; `glade-gwz/src/supplier.rs:367-382` | Node chains per `(glade_id, key)` | n/a | Keys are opaque bytes to Glade. Readers depend on key conventions, such as `_bundle`, that are documented only in the supplier README. |

## 8. discovery-membership

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-020 | Publish node placement to browsers | `GET /bootstrap.json` returns `{node_ws, mode, name, principal?}` (the GDL-032 session-placement seam). | grazel / client HTTP request | implemented | `grazel/src/lib.rs:495-520`; `grazel/src/main.rs:179-194,421-424`; `grazel/tests/integration.rs:133-140` | none | Blocking tiny_http thread | `node_ws` is hard-coded `ws://127.0.0.1:<port>`, which assumes the browser and node share a host. "Grant-handoff fields arrive with P2" (`grazel/src/lib.rs:495-496`). |
| CN-021 | Forward private network config | Forwards `--node-config ABS` as the node's `--config`, and extra `--node-app` grant files, for private peer admission. | grazel / startup | implemented | `grazel/src/lib.rs:136-139,204-213,289-296`; `grazel/README.md` "App declarations" | File owned by the operator | Startup | grazel checks only that the path is absolute; validation is Glade's. The content format is outside this survey (DD/LN). |

## 9. transport

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-022 | Connect over loopback WebSocket | Suppliers `connect(ws://127.0.0.1:<port>)` using the port grazel passes, which it read from the node. | glade-gwz, glade-gyld / startup | implemented | `glade-gwz/src/supplier.rs:102-103`; `glade-gyld/src/supplier/attach.rs:82-83`; `grazel/src/lib.rs:325-326,375-377` | none | Async connect; fails startup on error | The WS carrier is the only carrier consumers use. The iroh mesh is used only by the node itself. |

## 10. client-api

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-023 | Append without awaiting the verdict | `client.append(share, id, "log", bytes, Some(run_id))` per output record; errors are dropped. | glade-gwz / internal (streamed run) | implemented | `glade-gwz/src/supplier.rs:367-382` | Node log chain | Async, inside a spawned run task | A refused op stops its chain until a subscribe, and glade-gwz never subscribes, so the rest of that run's output is lost (`supplier.rs:384-389`). The kit's `ShareController` is not used. |
| CN-024 | Append and await the verdict | `append_outcome` returns `OpOutcome`; on `Refused` the writer forgets the chain, resumes, retries once, then drops. | glade-gyld / internal | implemented | `glade-gyld/src/supplier/writer.rs:113-172`; `glade/client-rs/src/client.rs:505` | Node chains | Async | Every glade-gyld write goes through this one path (`writer.rs:85-87`). Tested: `a_write_the_node_refuses_is_reported`. |
| CN-025 | Advertise shared taps | `Grok.listSharedTaps()` lists the registered taps that declare a `share`, for a binder to walk. | grip-core / binder call | implemented | `grip-core/src/core/grok.ts:346-365`; `grip-core/tests/share_decl.spec.ts:18-38` | none | Sync | No production caller in the workspace. Its only caller, `collectGladeIds` (`glade/grip-share/src/decl.ts:68-70`), is itself called only from a test. |
| CN-026 | Capture and apply a shared value | `getShareValue`, `applyShareValue` and `subscribeShare` hooks on a tap; echo control is left to the binder. | grip-core / binder call | implemented | `grip-core/src/core/tap.ts:57-64`; `grip-core/src/core/atom_tap.ts:154-172`; `grip-core/tests/share_decl.spec.ts:40-70` | none | Sync listener | The binder that called these hooks was deleted; bindings are now glial mounts (`glade/grip-share/src/decl.ts:3-5`). No production caller was found. Cross-ref CL (glial grip adapter `glial/src/grip/index.ts:19-20` extends grip-core `BaseTap`). |

## 11. serving-supplier

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-027 | Serve an exchange surface as its provider | Attaches through the kit, subscribes the declared exchange id as the provider, answers every request with a structured payload, and keeps wire `ok` always true. | glade-gwz, glade-gyld / client exchange | implemented | `glade-gwz/src/supplier.rs:96-145`; `glade-gyld/src/supplier/attach.rs:73-143`; `glade-gyld/src/supplier/exchange.rs:7-37`; `glade/client-rs/src/supplier.rs:161-188` | none | `serve` resolves on the Subscribe ack. The handler is a sync `Fn` called inside the kit's tokio task (`client-rs/src/supplier.rs:185`) | Synchronous verbs block that task: gwz `run_blocking` up to 30 s (`supplier.rs:255`), gyld `runner.run` up to 600 s (`exchange.rs:213`). glade-gyld adds a `WriteGate` and `stream_output` to work around this (`README.md:204-210,386-388`). No consumer test covers a second provider. |
| CN-028 | Stream long-op output to a log | A streamed request answers `{run_id, done:false}` at once, then appends `{run_id, seq, principal, stream, line}` records keyed by run id, closed by `{done:true, exit}`. | glade-gwz, glade-gyld / client exchange (`stream:true`) | implemented | `glade-gwz/src/supplier.rs:268-362`; `glade-gyld/src/supplier/stream.rs:1-174`; `glade-gyld/README.md:1042-1087` | Node `*.output` log chains | Spawned tokio task per run; best effort | Both suppliers share one record shape so one desk fold reads both. glade-gyld adds `overlay_file` and `refusal` to the terminal record. |
| CN-029 | Publish build results to value surfaces | Writes `streams.json`, `stream.json` and `decide-now.json` whole; lens, projection, validation and sources files go as `{path, digest, bytes}` pointers. | glade-gyld / after a build, at attach | implemented | `glade-gyld/src/publish.rs:1-126,215-273`; `glade-gyld/src/supplier/publication.rs:10-72` | Node value chains | Spawned task, off the exchange thread; failures are logged, not fatal | Documents over 256 KiB are skipped (`publish.rs:42`). Large objects bypass Glade through grazel's HTTP static path (CN-031). The test fixture declares no `gyld.file`. |
| CN-030 | Stream an agent conversation to a log | Appends question, citation, answer, note, tool_call, tool_result, draft and end records, keyed by conversation and carrying a per-turn `run_id`. | glade-gyld / client exchange (`explain`) | implemented | `glade-gyld/src/supplier/consultation.rs:60-273`; `glade-gyld/README.md:702-734` | Node `gyld.ask` chains | Async; the model call runs in `spawn_blocking` (`consultation.rs:123`) | Keying one log by conversation is chosen so that a conversation is one mount (`gyld-app.glade:38-45`). |
| CN-031 | Serve the pointer side-channel | `GET /gyld/<path>` serves the gyld bundle root, so the pointers in CN-029 resolve; the consumer checks the digest. | grazel / client HTTP request | implemented | `grazel/src/main.rs:395-443`; `grazel/src/lib.rs:23-27` | `<data>/files/gyld` (read) | Blocking tiny_http thread | The `/gyld` constant must agree in two repos (`grazel/src/lib.rs:27`, `glade-gyld/src/publish.rs:62`). |

## 12. lifecycle-ops

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-032 | Launch glade-node | Spawns `glade-node --profile <p> --name <n> --app F [--app F]… [--config ABS] <port>`, with `env_clear` plus the start-up environment snapshot and `GLADE_HOME=<data>/sys`. | grazel / startup | implemented | `grazel/src/lib.rs:267-299`; `grazel/src/main.rs:99-120,218-239` | Node writes under `GLADE_HOME` | Child process. SIGINT and SIGTERM are unblocked in the child before exec | The defaults bind to sibling build trees: `../glade/node/target/debug/glade-node` and port 9099 (`lib.rs:175-179`). The port is positional. |
| CN-033 | Map run mode to node profile | Maps `local` and `both` to node profile `local`, and `peer` to `peer`. | grazel / startup | implemented | `grazel/src/lib.rs:29-76` | none | Sync | Assumes every booted profile serves WS and meshes, with no serve-only or mesh-only lever (`lib.rs:31-37`). This is an implicit contract with the node. |
| CN-034 | Wait for node readiness | Reads node stdout for the first `listening <port>` line; a stdout closed before that line is fatal. | grazel; consumer tests / startup | implemented | `grazel/src/main.rs:122-167`; `glade-gwz/tests/integration.rs:104-124`; `glade-gyld/tests/integration.rs:130-150` | none | Reader thread sends to an mpsc channel | An untyped stdout line is the only readiness signal, and it is parsed in three places. Suppliers are spawned on it, which assumes the app files are already registered (whether the node guarantees that order is unknown; LN). |
| CN-035 | Supervise the node | Treats any node exit as fatal: SIGTERM to the suppliers, then exit non-zero with the last 20 node stderr lines. | grazel / node exit | implemented | `grazel/src/main.rs:141-155,196-213` | none | 100 ms supervise tick | No test of the node-exit path was found in `grazel/tests/integration.rs`. |
| CN-036 | Compose suppliers | After readiness, spawns glade-gwz (default on, skipped if the binary is absent) and glade-gyld (default off; `--gyld-supplier-bin` also loads `gyld-app.glade`). | grazel / startup | partial | `grazel/src/main.rs:169-177,241-366`; `grazel/src/lib.rs:315-385` | none | Child processes, supervised without being fatal | Defect: a supplier that exits is reaped and never respawned, although the log says "until respawn" (`main.rs:357`). Argv is `--node ws://127.0.0.1:<port> --share ws-razel --principal grazel …`. |
| CN-037 | Stop the composition | On SIGINT or SIGTERM (blocked, then taken by `sigwait`), sends SIGTERM to the node and every supplier and exits 130. | grazel / operator signal | implemented | `grazel/src/main.rs:368-384,449-486`; `grazel/tests/integration.rs:588-696` | none | One `sigwait` thread | It does not wait for children and does not order supplier detach before node stop. |
| CN-038 | Shut a supplier down cleanly | On SIGTERM or SIGINT, calls `detach_all` (stop reattaching, close the session). glade-gyld first ends its host process trees (5 s bound), then gives the runtime 1 s. | glade-gwz, glade-gyld / operator signal | implemented | `glade-gwz/src/bin/glade-gwz.rs:52-86`; `glade-gyld/src/bin/glade-gyld.rs:63-143`; `glade-gyld/src/supplier/attach.rs:18-39`; `glade/client-rs/src/supplier.rs:222-229` | none | gwz uses `tokio::signal`; gyld blocks signals and uses `sigwait` (`glade-gyld/src/signals.rs`) | `detach_all` leaves the answer and op loops to drain (`client-rs/src/supplier.rs:222-224`). The two suppliers handle signals differently. |
| CN-039 | Bind supplier to surfaces by flag | The node URL and every surface id come from flags (`--share`, `--glade-id`, `--output-id`, `--ask-id`, `--streams-id`, …) whose defaults mirror the app files. | glade-gwz, glade-gyld / startup | implemented | `glade-gwz/src/bin/glade-gwz.rs:91-133`; `glade-gyld/src/bin/glade-gyld.rs:148-257`; `glade-gwz/src/supplier.rs:38-43`; `glade-gyld/src/supplier/config.rs:3-9` | none | Sync parse | Nothing checks that a flag's id is declared, or with what shape, before the first write. A wrong shape in an `append` is unknown until the node answers. |

## 13. observability

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-040 | Report node refusals | Prints each refused op's chain, seq, code and message on stderr. | glade-gwz, glade-gyld / node refusal | implemented | `glade-gwz/src/supplier.rs:113-116,384-403`; `glade-gyld/src/supplier/writer.rs:25-41,138-148`; `glade/client-rs/src/client.rs:560` | none | gwz: spawned task on `on_refused()`; gyld: inline | Two mechanisms for the same need (a stream subscription vs per-op verdicts). |
| CN-041 | Forward child logs | Forwards node and supplier stdout and stderr with `[node]`, `[gwz]` or `[gyld]` prefixes. App-file warnings arrive as `<file>: warning: line N: …`. | grazel / always | implemented | `grazel/src/main.rs:122-155,331-344`; `grazel/README.md` "App declarations" | none | One thread per pipe | Node diagnostics are unstructured text. |
| CN-042 | Replay real node traces | ggg-viz is to become a trace replayer once the node has a diagnostics log shape. | ggg-viz / operator | future | `ggg-viz/README.md:72-75` | n/a | n/a | No design for the node diagnostics log was found. |

## 14. recovery

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-043 | Reattach after link drop | Consumers rely on the kit to re-Hello and re-subscribe every serving, with backoff 250 ms × 2^n up to 10 s. | glade-gwz, glade-gyld (via kit) / link drop | implemented | `glade/client-rs/src/supplier.rs:66-84,242-260`; `glade-gwz/README.md` "Run" | none | Kit's drop-watcher task | It retries forever. grazel kills the suppliers when the node exits (`main.rs:205-210`). A refused subscribe at first attach fails `serve`, the process exits, and nothing respawns it (CN-036). |
| CN-044 | Recover after a refused write | glade-gyld resumes the chain and retries once; glade-gwz drops the rest of the chain. | glade-gwz, glade-gyld / node refusal | partial | `glade-gyld/src/supplier/writer.rs:113-150`; `glade-gwz/src/supplier.rs:384-389` | Node chains | Async | glade-gwz has no recovery (see CN-023). The two policies diverge. |

## 15. admin-control-plane

No CN functions. No consumer exposes or calls a Glade control-plane or console
surface. App registration is the node's own function (CN-015 supplies its input).

## 16. dev-tooling

| ID | Function | Description | Actor / trigger | Status | Where | Durable state | Lifecycle / async | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CN-045 | Boot a real node in consumer tests | Builds `../glade/node` with cargo if absent, then runs `--profile local --name X --app FIXTURE 0 STORE` under a temp `GLADE_HOME` and `HOME`. | Consumer tests / test start | implemented | `glade-gwz/tests/integration.rs:40-145`; `glade-gyld/tests/integration.rs:76-170`; `grazel/tests/integration.rs:25-55` | Temp dirs; writes `glade/node/target` | tokio child with `kill_on_drop` | Three copies of the harness. The build output goes into the sibling repo's `target`. |
| CN-046 | Probe a node as a requester | Tests use `GladeClient` `exchange`, `subscribe` and `fold_log` to act as the desk. | Consumer tests / test | implemented | `glade-gwz/tests/integration.rs:183-196`; `grazel/tests/integration.rs:320,370-392`; `glade-gyld/tests/integration.rs:490-520` | none | Async | The production requesters (gryth-ui and the desk) are outside this workspace. |
| CN-047 | Model the protocol as an executable spec | Authored traces over a catalog of named protocol states, plus invariants INV-1 to INV-7, checked by vitest. There is no runtime link to Glade. | ggg-viz / developer | implemented | `ggg-viz/src/scenario/catalog.ts:1-80`; `ggg-viz/src/scenario/invariants.ts`; `ggg-viz/src/scenario/register.ts:1-30` | `ggg-viz/comments.json` | n/a | `grazel-app.glade:15` cites it ("Executable spec: ggg-viz s-app-register"). It mirrors the frame vocabulary and a narrower `Shape` by hand (`types.ts:32-71`). |

## Production LOC

Non-blank lines, excluding tests (inline `#[cfg(test)] mod tests` stripped), generated
code and scripts.

| Consumer | Glade-facing integration | Whole production tree (context) |
| --- | --- | --- |
| grip-core | ~95: `share_decl.ts` 38, `tap.ts` ~13, `atom_tap.ts` ~28, `grok.ts` listSharedTaps ~21 | 10,207 (`src/`) |
| grip-react | 0 | 1,380 |
| grip-react-demo | 0 | 1,244 |
| glade-gwz | 674: `supplier.rs` 371, `envelope.rs` 153 (payload contract), `bin/glade-gwz.rs` 122, `lib.rs` 28 | 877 |
| glade-gyld | ~2,780 in files that touch Glade (`supplier.rs` 73, `supplier/attach.rs` 154, `writer.rs` 171, `publication.rs` 82, `stream.rs` 167, `run_ids.rs` 93, `config.rs` 118, `exchange.rs` 264, `consultation.rs` 263, `first_build.rs` 175, `envelope.rs` 534, `publish.rs` 273, `signals.rs` 171, `bin/glade-gyld.rs` 245). Of these, ~0.6k are calls into Glade and chain handling (attach, writer, publication, run ids, the append paths). | 14,514 |
| grazel | ~900 of 983 (`lib.rs` 528, `main.rs` 455): node launch, supervision, supplier composition, bootstrap and static path. App files: `grazel-app.glade` 14 and `gyld-app.glade` 15 directive lines; `glade/apps/grazel-app.glade` is a byte-identical copy. | 983. The generated `p8` crate (357 lines) is excluded. |
| ggg-viz | 0 runtime. The protocol model (authored traces, catalog, invariants) is 12,111 lines in `src/scenario` (non-test). | 13,363 (`src/`, non-test) |

## Interface inventory

| Consumer | Glade surface depended on | Verdict | Reason |
| --- | --- | --- | --- |
| grip-core | `@owebeeone/glade-decl` types `Shape`, `Authority`, `DomainAnchor`, `ZoneKind` (type-only import) | fits | A leaf contract with a compile-time drift check in one file (`share_decl.ts:1-17`). It is listed under `dependencies`, although the import is type-only (`package.json:40-41`). |
| grip-core | `Tap.share` / `ShareDecl` and the capture, apply and subscribe hooks | friction | No production caller (CN-026). Only `AtomValueTap` implements them. Not exported from the package root. A structural duplicate exists in grip-share. |
| grip-core | `Grok.listSharedTaps()` | friction | Its only callers are tests (CN-025). |
| glade-gwz, glade-gyld | `glade_client::GladeClient::new(origin)` and `connect(url)` | friction | The origin is a free, self-chosen string. A stable origin forces consumers to resume chains (CN-011) or mint keys unique across restarts (CN-007). |
| glade-gwz, glade-gyld | `glade_client::supplier::{Supplier::attach, SupplierConfig, SupplierSurface::new, serve_exchange, detach_all}` | friction | The handler is a sync `Fn` that blocks a runtime task (CN-027). Hello failure is ignored. `detach_all` does not await the answer loops. |
| glade-gwz, glade-gyld | `glade_client::supplier::serve_share` / `ShareController` | unknown | Unused by both suppliers, which call raw `append` / `append_outcome` instead (CN-023, CN-024). |
| glade-gwz | `GladeClient::append` and `on_refused()` | friction | A refusal silently stops the chain until a subscribe the supplier never makes (`supplier.rs:384-389`). |
| glade-gyld | `GladeClient::subscribe_outcome`, `append_outcome`, `fold_log` | fits | Typed outcomes. The resume and retry policy built on them is consumer-side and duplicates the kit (CN-011). |
| glade-gwz, glade-gyld | Wire `ExchangeReq {share, glade_id, corr, payload}` / `ExchangeRes {ok, payload, error}` | friction | No requester principal on the request (CN-005). The wire `ok` is always true and success is carried in the payload by convention. |
| glade-gwz, glade-gyld | Shapes `exchange`, `log` and `value`, and the fold semantics (value LWW by `(lamport, origin)`, `(origin, seq)` dedup, equivocation refusal, subscribe ack heads and replay-complete) | friction | Implicit. Consumers rely on node internals they cite by file (`glade-gyld/src/supplier/writer.rs:5-22`; `README.md:1160-1167`). |
| glade-gwz, glade-gyld | Value size and the large-object path | friction | Glade has no blob path. glade-gyld caps values at 256 KiB and sends pointers to grazel's HTTP path (CN-029, CN-031). |
| glade-gwz, glade-gyld | Retention `from-cursor` / `latest` on declared surfaces | unknown | Transcripts and run outcomes are kept only in Glade logs (CN-008). No consumer states what it requires of retention. |
| grazel | `glade-node` CLI: `--profile local/peer`, `--name`, repeatable `--app`, `--config ABS`, positional port (tests also pass a positional store dir); env `GLADE_HOME` | friction | Positional arguments. A profile selects only a default name (`grazel/src/lib.rs:31-37`). The defaults reach into a sibling build tree. |
| grazel, tests | Node stdout `listening <port>` line | friction | An untyped readiness protocol parsed in three places (CN-034). |
| grazel | Node stderr app-file warnings `<file>: warning: line N:` | unknown | Text only. grazel only forwards it. |
| grazel | Node SIGTERM handling and exit status | fits | One signal, and every exit is fatal. Shutdown is unordered (CN-037). |
| grazel, fixtures | App file format `glade-app v1` (`app`, `binding`, `service`, `seed`, `revoke`, `workspace`) | fits | Declarations as data map cleanly onto a declaration module. Friction to note: the hand-maintained twin copy, fixture drift, and node version gating of `revoke` (CN-015, CN-004). |
| grazel | `/bootstrap.json` `{node_ws, mode, name, principal?}` | friction | The loopback URL is hard-coded, and it carries no grants or trust material yet ("arrive with P2"). |
| grazel | Glade addresses `(share, glade_id, key)` stored in the generated sqlite schema | unknown | Declared but unused in production (CN-010). |
| ggg-viz | Hand-mirrored frame vocabulary (`HELLO`, `SUBSCRIBE`, `OPS`, `EXCHANGE`, …) and `Shape` | friction | A hand copy that has already drifted: `ggg-viz/src/scenario/types.ts:71` lacks `swmr`, `crdt` and `atom`, which `glade-decl-ts/src/api.ts:3` has. |

## Observations

1. **Duplicated supplier scaffolding.** glade-gwz and glade-gyld each carry the
   pieces any wire-attached supplier needs, and the Glade client kit does not provide them:
   - run ids with a session tag and base36 (`glade-gwz/src/supplier.rs:147-209`;
     `glade-gyld/src/supplier/run_ids.rs`);
   - an environment snapshot, in three copies (`glade-gwz/src/environment.rs`,
     `glade-gyld/src/environment.rs`, `grazel/src/lib.rs:433-466`);
   - hand-rolled argument parsers;
   - signal handling, done two different ways (`glade-gwz/src/bin/glade-gwz.rs:70-86`
     against `glade-gyld/src/signals.rs` and `grazel/src/main.rs:449-486`);
   - the node-boot test harness, in three copies (CN-045).
2. **Divergent chain-write discipline.**
   - glade-gyld resumes each chain before its first write and retries once after a
     refusal (`glade-gyld/src/supplier/writer.rs`).
   - glade-gwz fires and forgets, and loses the rest of a run after one refusal
     (`glade-gwz/src/supplier.rs:384-389`).
   - Neither uses the kit's `ShareController`, which already resumes
     (`glade/client-rs/src/supplier.rs:98-118`).

   The root is an implicit contract: a stable, self-chosen origin plus persistent
   chains means every writer must learn the node's head before writing (CN-001,
   CN-011).
3. **The synchronous exchange-handler contract blocks the runtime.** `serve_exchange`
   calls a sync `Fn` inline in a tokio task (`glade/client-rs/src/supplier.rs:185`).
   Synchronous verbs run for up to 30 s (gwz, `supplier.rs:255`) or 600 s (gyld,
   `exchange.rs:213`) and serialize every request on the surface. glade-gyld works
   around this with a `WriteGate` refusal and `stream_output` (`README.md:204-210`).
4. **No authenticated requester reaches a provider.**
   - `ExchangeReq` carries no principal (`glade/wire-rs/src/generated.rs:479-484`).
   - Suppliers attribute runs from a field the requester asserts in the payload
     (CN-005).
   - Seeds are "data only" (fixtures, line 17 or 26).
   - Seeds name `owner`, while grazel's suppliers Hello as `grazel`
     (`grazel/src/lib.rs:343-344,382-383`).

   An authorization redesign must define what a provider learns about the caller.
5. **Consumers encode node internals as implicit contracts.**
   - Equivocation, `ChainId` and the replay semantics of the subscribe ack
     (`glade-gyld/src/supplier/writer.rs:5-22`).
   - Value LWW by `(lamport, origin)` (`glade-gyld/README.md:1160-1167`).
   - "Every booted profile meshes" (`grazel/src/lib.rs:29-37`).
   - The Hello rules for principal names (`grazel/src/lib.rs:396-405`).

   A redesign must keep each of these or break it explicitly.
6. **Large objects bypass Glade.** Values over 256 KiB and lens files travel as
   `{path, digest, bytes}` pointers to an HTTP path that grazel serves
   (`glade-gyld/src/publish.rs:14-42`; `grazel/src/main.rs:395-443`). The two repos
   must keep the `/gyld` base in agreement (`grazel/src/lib.rs:27`;
   `glade-gyld/src/publish.rs:62`).
7. **Glade and its consumers are coupled through paths in both directions.**
   - Consumers default to `../glade/node/target/debug/glade-node`
     (`grazel/src/lib.rs:178`), and their tests build into `glade/node/target`
     (CN-045).
   - Glade's own tests read consumer files (`glade/node/tests/shipped_app_files.rs:24-31`;
     `glade/node/tests/binding_census.rs:26-28`).
   - `grazel-app.glade` is maintained by hand in two repos (`grazel-app.glade:10-13`).
   - The gyld fixture already lacks `gyld.file`, which the shipped `gyld-app.glade`
     declares.
8. **Gaps in the composition lifecycle.**
   - Readiness is an untyped stdout line (CN-034).
   - Suppliers are spawned on that line, which assumes the node has already
     registered the app files (unknown).
   - Shutdown sends SIGTERM to every child and exits without waiting or ordering
     (`grazel/src/main.rs:371-377`).
   - A supplier that exits, including after a refused first subscribe, is never
     respawned, despite the "until respawn" log line (`grazel/src/main.rs:357`).
9. **grip-core's share seam is orphaned.**
   - `ShareDecl`, the capture, apply and subscribe hooks, and `listSharedTaps` have
     no production caller in the workspace.
   - The binder that used them was deleted (`glade/grip-share/src/decl.ts:3-5`).
   - The share vocabulary exists in three diverging forms: the grip-core enums typed
     by glade-decl, grip-share's `string` fields, and ggg-viz's narrower `Shape`
     (`ggg-viz/src/scenario/types.ts:71`).
10. **Application records of record live in Glade logs.**
    - glade-gyld's conversation transcripts (`consultation.rs:69-87`) are kept only on
      `gyld.ask`.
    - Its write outcomes (the terminal record's `overlay_file` / `refusal`,
      `README.md:1069-1087`) are kept only on `gyld.output`.

    Their durability therefore depends on Glade's retention, chain integrity and
    replica recovery, none of which the consumer states as a requirement (cross-ref
    the replica-recovery brief).
