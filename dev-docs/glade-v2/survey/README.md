# Glade v2 function survey: shared format

Each survey writes one file in this directory and follows this format exactly, so
the lane owner can merge the surveys into `../01-Functions.md`. The surveys are
**read-only**: they change no code and run no builds or tests.

## What counts as a function

A function is a capability the system provides or must provide, stated as
**behaviour**, not as code structure. Each one should be one sentence an operator,
client or peer could recognise. Some examples:
- admit a locally authored CRDT operation under current authorization;
- serve a resource's history to an authorized peer;
- recover a replica after a process crash;
- discover the nodes that host a resource;
- renew an expiring permission.

**Granularity.** Pick the level a module boundary would care about:
- Split a function when its parts own different durable state or have different
  actors.
- Merge helpers that only exist to implement one function.

## Table format

One table per category, in the category order below. Columns:

| Column | Content |
| --- | --- |
| ID | The survey prefix plus a number, e.g. `LN-014`. Prefixes: LN legacy node, IN independent stack, CL wire/clients/glial-as-client, CN consumer interfaces, DD declaration/discovery, TD top-down designs, TP top-down program/decisions. |
| Function | A short name. |
| Description | One line of behaviour. |
| Actor / trigger | Who or what starts it: client, peer, operator, timer, startup, shutdown or internal. |
| Status | One of the status values below. |
| Where | The code location (`repo/path:line` or a module path), or the source document and section for a top-down function. |
| Durable state | What it reads or writes durably, or `none`. |
| Lifecycle / async | Sync or async; owned tasks; cancellation and stop behaviour if known. |
| Notes | Friction, duplication, defects, and cross-references to other surveys' IDs where you know them. |

### Categories (fixed vocabulary, in this order)

1. `identity-trust`: node, principal and device identity; trust roots; certificates.
2. `authorization`: grants, permits, policy, revocation, expiry and renewal, decisions.
3. `key-custody`: key generation and storage, signing, rotation.
4. `storage-durability`: durable stores, images, floors, journals, crash consistency.
5. `replication-sync`: CRDT exchange, inventories, anti-entropy, history serving.
6. `consensus-exclusive`: holder, claims, Raft, single-writer and exclusive resources.
7. `resource-model`: declarations, resources and shares, instances, schemas and profiles.
8. `discovery-membership`: finding nodes and resources, membership, bootstrap.
9. `transport`: carriers, connections, framing, wire protocol, sessions.
10. `client-api`: what clients call, and what glial needs from Glade.
11. `serving-supplier`: providers and suppliers, serving data to clients.
12. `lifecycle-ops`: start, stop, configuration, provisioning, upgrade and migration.
13. `observability`: status, metrics, logs, operator signals.
14. `recovery`: restart recovery, repair, reset and reseed.
15. `admin-control-plane`: control-plane and console functions.
16. `dev-tooling`: test harnesses and development-only paths. Keep these brief.

### Status values

| Status | Meaning |
| --- | --- |
| `implemented` | Present and exercised by tests. |
| `partial` | Present but incomplete, or with known defects. Say which in Notes. |
| `designed-only` | Specified in a document; no code. |
| `future` | Owner-stated need with no design yet (DecisionLog, project briefs). |
| `deprecated` | Present but superseded. Name the successor. |

## Required sections after the tables

1. **Production LOC.** Approximate non-blank production lines by directory or file.
   Exclude tests (including inline `#[cfg(test)]` modules, where you can estimate
   them), generated code and scripts.
2. **Interface inventory.** Each public interface you saw, whether a trait, wire
   message, API or CLI. Give a one-line verdict on fit for a redesign (fits,
   friction or unknown) and the reason.
3. **Observations.** Up to ten bullets, each with a reference: duplication,
   tangles, missing lifecycle, synchronous calls that should be async, hidden
   global state.

## Rules

- Cite a location for every claim.
- Don't speculate about intent. Write "unknown" instead.
- Keep descriptions to one line.
- Return to the lane owner only a short summary (300 words at most): the function
  count by category, the three biggest structural observations, and your file
  path.
