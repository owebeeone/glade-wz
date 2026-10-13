# Key management subproject

Date: 2026-10-05.
Status: **owner-requested project brief; API, providers and extraction pending**.

## Goal and placement

Provide independently testable private-key custody and cryptographic operations
behind a small replaceable interface. This is a subproject of the
[Resource Authorization Project](GladeAuthorizationProject.md), not permission
policy inside Glade. A project boundary need not be a separate process; actual
repository/package placement remains open.

The owner requested this document after discussing the separation verbally.
No production code, dependency, keystore, key material or deployment is changed
by this brief. Existing configured development keys remain the current mechanism.

## Responsibility split

| Boundary | Owns |
| --- | --- |
| Key management | Generate/protect keys, expose public metadata and nonsecret handles, perform permitted cryptographic operations, and implement custody/replacement/recovery/retirement mechanics. |
| Authorization | Authenticate key-to-principal bindings; approve enrollment/replacement; decide grants, scope, revocation, expiry/renewal and which signing operations are authorized. |
| Glade integration | Supply authenticated operation context, enforce authorization outcomes and preserve request-bound evidence, original receipts and durable-start ordering. |

Key generation does not enroll a principal. Possession of a key or handle does
not grant access. Creation of a replacement key does not transfer ownership
without an authenticated approval/recovery procedure.

Permission renewal normally retains the principal's key and issues new expiring
permission. Key rotation changes key material/bindings. These are separate
workflows. Revoking a grant does not necessarily retire a key used for other
resources; retiring a signing key must not silently invalidate earlier qualified
history that still needs its public verification evidence.

## Initial scope and open choices

Start with the signing keys used for principal/node identity and authorization
evidence. Separate purpose/ownership metadata for owner-authority, device,
requester and transport keys; do not distribute one owner's private key to every
participant as an enrollment shortcut. Existing transport integration is a
consumer to map, not authority to replace Iroh's key lifecycle now.

Initial provider candidates are a development implementation, an OS keystore,
and hardware-backed signing. None is selected by this brief. Unsupported
capabilities MUST be explicit: a nonexportable key cannot be promised ordinary
file backup/export, and providers need not support identical algorithms or key
recovery. No generalized data-encryption/key-escrow system is added to the first
slice merely because it also uses keys.

Quorum signing remains a separate selection within this project. Independent
signatures can use distinct node keys; threshold signing requires a different
key-setup/share/nonce lifecycle. Raft majority agreement does not automatically
create cryptographic quorum evidence. Neither construction is implemented or
selected here.

## API responsibilities to design

These are behavioral requirements, not accepted method signatures or a new
production trait:

- Create or open an owned key and return its stable handle and authenticated
  public metadata. Private bytes MUST NOT enter the authorization state machine,
  decision API, Glade receipts or ordinary logs merely to perform signing.
- Sign the exact bound bytes/purpose using the designated key through an
  appropriately restricted caller interface. Crypto success is not proof that
  a grant/renewal was authorized or durably committed.
- Report locked, unavailable, unsupported, denied and failed operations explicitly.
  A fake signature or missing-key-as-empty-state outcome MUST NOT substitute.
- Define lifecycle, concurrency, cancellation, retry and lost-reply outcomes.
  A retry after uncertain key creation MUST NOT silently mint another identity.
- Support public-key lookup/verification needs without exposing private-key
  custody. Verification of a signature alone does not authenticate the claimed
  principal/resource trust chain.
- Define replacement/recovery/retirement and any supported backup/import/export
  as explicit operations with capabilities and failure guarantees. Provider
  recovery MUST NOT automatically reenroll a revoked principal or restore rights.

Caller approval and cryptographic execution MUST be separated without creating
an unrestricted signing oracle for untrusted users. Exact service isolation and
key-use enforcement remain part of the provider threat model. A local handle is
not automatically a secure cross-process capability.

## State machine and adapters

Deterministic lifecycle logic consumes explicit requests/results and maintains
public metadata/request status. It emits effects for secure generation, signing,
storage and provider access. Adapters perform those effects and return explicit
outcomes; secret generation uses the appropriate cryptographic randomness, not
deterministic test randomness in production.

The state machine MUST NOT manufacture successful generation, durable custody,
recovery or retirement from a timeout/canceled waiter. Shared semantic checks
stay independent of OS/runtime/Glade implementation dependencies. Secret provider
state, effect completion and backup/recovery guarantees need their own documented
ownership; moving files alone does not establish them.

## Workflow qualification

| ID | Workflow / required witness |
| --- | --- |
| KM-001 | Generate/open: correct public key and purpose; wrong ownership, duplicate/uncertain creation, unsupported algorithm and capacity refusal remain explicit. |
| KM-002 | Custody: ordinary decision/state serialization and logs contain no private key; restart returns the correct owned key under the selected provider guarantee. |
| KM-003 | Sign: exact bytes/purpose/key; altered bytes, wrong handle, locked provider and unauthorized invocation cannot produce a claimed successful operation. |
| KM-004 | Replacement: new key material does not become an approved principal until authorization validates the binding transition. |
| KM-005 | Compromise/retirement: new use stops under the selected policy, while retained public evidence still supports original historical verification where valid. |
| KM-006 | Recovery: backup absence, nonexportable hardware loss, partial restore and unavailable recovery authority have honest outcomes; no fresh key masquerades as the lost identity. |
| KM-007 | Cancellation/lost reply: original request custody and operation result remain retrievable or explicitly uncertain; no fabricated completion or accidental second identity. |
| KM-008 | Provider substitution: shared conformance covers a development provider and any adopted OS/hardware provider; unsupported capability differences are visible to consumers. |

Tests MUST cover success, failure and edges through TDD. Pure tests use injected
effects and deterministic schedules. Concrete providers require actual signature,
custody/restart and affected-consumer tests; mock success is not provider
qualification. Architecture gates and explicit library roles follow
[LibraryBoundaryAndTestingPolicy](LibraryBoundaryAndTestingPolicy.md) and
[GladePackageArchitecture](GladePackageArchitecture.md). Fast/cold timing and
selection are measured before claiming a budget; no unrelated selector or
allowlist is relaxed.

## Delivery sequence and decisions

The owner's 2026-10-05 sequencing decision (GDL-062) puts the authorization and
key-provider interfaces ahead of broader Glade mainline development. The initial
key adapter MUST preserve current development signing behavior and run in the
actual Glade authorization path; an unused interface or mock-only provider does
not complete the tranche. Its custody, retry and failure contract MUST be explicit.
After shared conformance and affected authorization/persistence/restart/exchange
checks pass, Glade mainline resumes while later lifecycle and OS/hardware work
proceed independently. This brief records that sequence; no code is extracted.

1. Inventory existing signing/provider/config consumers and their required
   algorithms, purposes, public verification and custody guarantees.
2. Specify the narrow contract, lifecycle and compiling consumer/conformance
   tests. Keep principal enrollment/permission semantics in authorization.
3. Build the smallest development provider and adapter without moving unrelated
   policy or CRDT logic. Check actual Glade consumers when extracting its provider.
4. Adopt an OS or hardware provider only after its capabilities and recovery
   semantics pass the contract's relevant conformance.
5. Evaluate quorum/threshold signing if the authority project selects that threat
   model; then qualify its key ceremony and membership-change behavior separately.

Repository/package names, secret storage mechanism, key-to-identity binding
format, recovery authority, algorithm profile, cryptographic quorum and initial
fast-test budget remain open. GDL-061 records project ownership, not completion.

Standards references: [NIST key-management lifecycle guidance](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
and, if threshold signing is selected,
[FROST](https://www.rfc-editor.org/rfc/rfc9591.html). These are design inputs,
not claims of implementation conformance or adoption.
