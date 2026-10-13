# Glade v2 function catalogue: merge rules

These files merge the seven surveys in `../survey/` into one deduplicated catalogue.
The surveys and their ID prefixes:

| Survey | Prefix | Area |
| --- | --- | --- |
| `LN-legacy-node.md` | LN | Legacy node |
| `IN-independent-stack.md` | IN | Independent stack |
| `CL-wire-clients.md` | CL | Wire and clients |
| `CN-consumer-interfaces.md` | CN | Consumer interfaces |
| `DD-decl-discovery.md` | DD | Declaration and discovery |
| `TD-core-designs.md` | TD | Core designs |
| `TP-program-decisions.md` | TP | Program and decisions |

There is one file per category group. `../01-Functions.md` is the index and
summary.

## What a merged entry is

One capability of Glade, stated as behaviour, whatever code or documents
mention it.
- **Merge** entries from different surveys that describe the same capability,
  for example LN's implemented grant check and TD's designed grant model.
- **Keep separate** variants that own different durable state or serve different
  actors, for example legacy single-writer append and independent CRDT
  admission. Cross-reference them.

## Columns

| Column | Content |
| --- | --- |
| ID | `F-<CAT>-NNN`. CAT: IDT identity-trust, AUZ authorization, KEY key-custody, STO storage-durability, REC recovery, CON consensus-exclusive, SYN replication-sync, TRN transport, DSC discovery-membership, RES resource-model, CLI client-api, SRV serving-supplier, OPS lifecycle-ops, OBS observability, ADM admin-control-plane, DEV dev-tooling. |
| Function | A short name. |
| Description | One line of behaviour, the merged best wording. |
| Actor / trigger | As in the surveys. |
| v1 status | The **reconciled** status. Code wins for implemented or partial; documents can only add designed-only or future. If they disagree, give both, e.g. "partial (code); designed-only (TD claims gap)". |
| Variants in v1 | The parallel implementations or designs: legacy, independent, discover, client-rs or client-ts. Name each, and flag duplication. |
| Sources | Every contributing survey ID, e.g. `LN-014, TD-033, TP-071`. **Every survey row must appear in exactly one merged entry's Sources**, so nothing is lost. |
| Durable state | The union of the survey entries. |
| Lifecycle / async | The union; note any conflicts. |
| Notes | Defects, contradictions between documents or between code and documents, open decisions (cite GDL or Q ids), and friction. |

## Rules

- Read every survey row in your categories. Also take rows filed under another
  category when they plainly belong to yours, and say so in Notes ("re-filed
  from CL authorization").
- A row that fits two groups goes to the group that owns its durable state. Add
  a "see also" in the other group.
- At the end of your file, add a **coverage table**: survey ID, then the merged
  ID, listing every source row you consumed. That lets the lane owner check that
  nothing was lost and nothing was duplicated.
- Then add up to ten **cross-survey findings** for your categories. A finding is a
  contradiction, a duplication, or a capability that is designed but missing
  from code or vice versa. Each one needs references.
- Read-only everywhere else. Write only your own file. No builds or tests, and no
  git or gwz operations.
- Return a summary of at most 250 words: merged count, source rows consumed,
  status mix, and the top three findings.
