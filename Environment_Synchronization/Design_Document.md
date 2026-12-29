# Collibra Environment Synchronization Tool — Design Document

| | |
|---|---|
| Status | Draft v2 — scope decisions of 2026-12-29 applied |
| Date | 2026-12-29 |
| Based on | [Collibra environment sync feasibility](../reports/Collibra%20environment%20sync%20feasibility.md) (docs state: release 2026.11) |
| Working name | `collibra-envsync` |

## 1. Summary

`collibra-envsync` makes the **operating model** and the **organizational structure** (communities and domains) of a **target** Collibra environment identical to a **source** environment, using Collibra's public Core REST API. Identical means **the same objects with the same UUIDs**, not merely the same names.

The purpose is to make Collibra's out-of-the-box Migration tool safe to use afterwards. Migration matches objects by ID first, then by public ID, then by name. When two environments have drifted apart, that fallback matching is what produces surprises: objects matched by name under a different UUID, objects renamed to `<name>-migration-<timestamp>`, and unexpected communities and domains created in the target. Once both environments share the same UUIDs for the operating model and structure, Migration matches everything by ID and only adds what it is meant to carry (workflows, views, dashboards, layouts).

The tool never applies a console export file and does nothing with Edge, so Edge sites are not affected.

## 2. Decision log

Decisions taken on 2026-12-29 that shape this version:

| # | Decision |
|---|---|
| D1 | **"Equal" means the operating model and the organizational structure are the same.** Synchronizing assets is an optional capability, not a requirement. The definition of "equal" may be widened later. |
| D2 | **UUID is the identity.** In the majority of cases two objects are equal only when their UUIDs match; the name is secondary. What to do with an object that matches by name but not by UUID is **decided when the comparison is run**, not fixed in advance. |
| D3 | **Edge is completely out of this project.** It will be a separate project. The tool does nothing regarding Edge. |
| D4 | **Users are not synchronized.** Most users come from SSO. |
| D5 | A test environment is available. Edge on it must not be broken under any circumstances. |

## 3. Scope

### In scope

| Area | Resource types |
|---|---|
| Operating model | Asset types, attribute types, relation types, complex relation types, domain types, statuses, scopes, global and resource roles with their permissions, assignments (characteristic types, statuses, domain types, articulation rules, linked data quality and validation rule IDs), in-platform data quality rules |
| Organizational structure | Communities (with hierarchy), domains |

### Optional module, off by default

| Area | Content |
|---|---|
| Assets, level `shells` | Asset name, display name, type, status, domain — created with the source UUID |
| Assets, level `full` | Shells plus attributes, relations, complex relations, and tags |

### Out of scope

| Item | Reason / where it goes |
|---|---|
| Edge sites, connections, capabilities, data source registration, ingestion, profiling, classification, technical lineage | D3 — separate project |
| Users, user groups, group membership, responsibilities, view permissions | D4 — users are not synchronized, so nothing that points to a user or group is either (assumption A1, section 13) |
| Workflows, views, dashboards, diagram views, search filters, asset page layouts, validation rules | Carried by the out-of-the-box Migration tool after the sync (assumption A2) |
| Comments, ratings, attachments, issues | Not part of D1 |
| Application features (Protect, Data Quality, Assessments, Data Notebook, Marketplace), settings, customizations | Not part of D1 |
| History, creators and timestamps, running workflows | Impossible through any API |

Everything the tool writes shows the tool's service identity as creator or last modifier, with the time of the run.

## 4. Equality and comparison rules

### 4.1 Identity is the UUID

An object in the source and an object in the target are **the same object** only when they have the same UUID and the same resource type. Name and public ID are used for one thing only: detecting that the target holds a *different* object occupying the place the source object needs.

### 4.2 Comparison outcomes

Every in-scope object ends up in exactly one state:

| State | Condition | What happens |
|---|---|---|
| `equal` | Same UUID on both sides, compared properties identical | Nothing |
| `changed` | Same UUID on both sides, properties differ | Update the target; the source wins |
| `missing` | UUID exists only in the source; no target object shares its public ID or logical key | Create in the target **with the source UUID** |
| `conflict` | UUID exists only in the source, and a target object with a **different UUID** has the same public ID or logical key | **Decision required** (section 5) |
| `target-only` | UUID exists only in the target and is not part of a conflict | **Decision required**: delete or keep |
| `protected` | The object is covered by the do-no-harm guard (section 8) | Reported, never changed |

Packaged resources (UUIDs starting with `00000000-0000-0000-`) are expected on both sides. They can be `equal` or `changed`; they are never created, re-keyed, or deleted.

### 4.3 Logical keys

The logical keys mirror the ones the Migration tool uses, so the comparison predicts exactly where Migration would fall back from ID matching.

| Resource type | Logical key | Also checked |
|---|---|---|
| Asset type, domain type, complex relation type, scope | Name | Public ID (unique across these four types together) |
| Attribute type | Name + kind | Public ID |
| Relation type | Source type, role, co-role, target type | Public ID |
| Status, role, data quality rule | Name | — |
| Assignment | Asset type + scope | — |
| Community | Name (unique across all communities) | — |
| Domain | Community + name | — |
| Asset (optional module) | Domain + full name | — |

### 4.4 Compared properties

| Resource type | Properties compared and synchronized |
|---|---|
| Asset type | Name, public ID, description, parent, symbol/colour/icon/acronym, display-name and rating flags, applied traits |
| Attribute type | Name, public ID, description, kind (immutable), allowed values in order, integer flag, string type, statistics flag |
| Relation type | Source type, role, co-role, target type, description, public ID |
| Complex relation type | Name, public ID, description, symbol settings, attribute types, leg types |
| Domain type | Name, public ID, description, parent |
| Status | Name, description |
| Scope | Name, public ID, description, included communities and domains |
| Role | Name, description, global flag (create-only), permission set, disabled flag |
| Assignment | Asset type, scope, characteristic types with their settings and order, status list **in order** (the first is the default), domain types, articulation rules, linked rule IDs |
| Community | Name, description, parent |
| Domain | Name, description, community, domain type, hyperlinking flag |

References between objects (a parent type, a domain's community, a status in an assignment) are compared by UUID. They are therefore only `equal` once the referenced objects themselves are aligned, which is why conflicts are resolved in dependency order.

## 5. Decisions at comparison time

Per D2, the tool does not guess what to do with a UUID mismatch. The comparison produces a list of open decisions, a person decides, and only then is a plan built.

### 5.1 Workflow

```mermaid
flowchart LR
    A[compare] --> B[comparison report]
    A --> C[decisions.yaml with open items]
    C --> D{Operator decides}
    D --> E[plan]
    E --> F{Plan reviewed}
    F --> G[apply]
    G --> H[verify and Migration readiness]
```

1. `compare` writes a comparison report and adds every `conflict` and `target-only` object to `decisions.yaml` as **undecided**, with the options allowed for it and the facts needed to choose (both UUIDs, names, number of dependants such as assets in a domain or instances of a type).
2. The operator sets a decision per item, or writes rules that decide many items at once (by resource type, name pattern, or community subtree).
3. `plan` includes only operations whose decisions are made. Undecided items, and everything that depends on them, are held back and listed as blocked.
4. `decisions.yaml` is kept under version control and reused in later runs. A decision is bound to the exact pair of source UUID and target UUID, so it can never silently apply to a different object.

### 5.2 Options for a conflict

| Option | Effect | When to use |
|---|---|---|
| `rekey` | The target object is replaced by one carrying the **source UUID**; its contents and references are moved to the new object (section 5.4) | The normal case under D2: both objects are meant to be the same thing |
| `keep-both` | The target object is renamed out of the way with a suffix and the source object is created under its own UUID | The two objects only share a name and are really different things |
| `accept` | The pair is treated as equal despite the UUID mismatch. Recorded as an exception and shown in every later report | Exception only; for objects that cannot or must not be re-keyed |
| `skip` | Nothing is done; dependants stay blocked | Not yet decided |

### 5.3 Options for a target-only object

| Option | Effect |
|---|---|
| `delete` | Removed in the final prune phase, in reverse dependency order |
| `keep` | Left in place and added to the keep-list, so it is not raised again |
| `skip` | Nothing is done this run |

### 5.4 How re-keying works

A UUID cannot be changed in place, so re-keying means: move the old object out of the way, create the new one with the source UUID, move everything that pointed to the old one, then delete the old one. The Core API fields that make this possible were checked against the November 2026 specification: an asset's domain, type, and status can be changed; a domain's community and type can be changed; a community's parent can be changed; a relation type's source and target types can be changed. An attribute's type cannot be changed.

| Resource type | Procedure | Cost and risk |
|---|---|---|
| Assignment | Delete and recreate with the source UUID | Low — pure configuration |
| Status | Rename old → create new → switch assets to the new status → update assignments → delete old | Low |
| Domain type | Rename old (name and public ID) → create new → switch domains to the new type → update assignments → delete old | Low |
| Scope | Rename old → create new with the same communities and domains → recreate the assignments bound to it → delete old | Low |
| Role | Rename old → create new with the same permissions → recreate the target's own responsibilities under the new role → delete old | Medium — responsibilities are recreated |
| Community | Rename old → create new under the same parent → move child communities and domains → carry over the target's own responsibilities and scope membership → delete old | Medium |
| Domain | Rename old → create new in the same community → move assets in bulk → carry over responsibilities and scope membership → delete old | Medium — proportional to the number of assets |
| Asset type | Rename old → create new → re-parent child types → switch assets to the new type → recreate assignments → re-point relation types and complex relation legs → delete old | High — touches every instance |
| Relation type | Create new → recreate relations under it → update assignments → delete old | High — relations are recreated |
| Attribute type | Rename old → create new → replace in assignments → recreate every attribute value under the new type → delete old | High — attribute values are recreated and get new IDs |
| Complex relation type | Create new → recreate complex relations → delete old | High |

Rules that apply to every re-key:

- Responsibilities carried over belong to the **target's own** users and groups. This is housekeeping inside one environment, not user synchronization.
- The old object's history and creation data are lost.
- Anything the tool cannot see or update still points at the old UUID. That means views, dashboards, and workflow configuration in the target. Running the Migration tool after the sync replaces those with the source's versions, which reference the source UUIDs.
- The `compare` output shows the number of dependants per conflict, so the operator sees the cost before choosing `rekey`.
- Each procedure is validated on the test environment before it is enabled (section 11). Until then the option is not offered for that resource type.

## 6. Relationship to the out-of-the-box Migration tool

The two tools are complementary and run in a fixed order.

| Step | Tool | What it does |
|---|---|---|
| 1 | `collibra-envsync` | Aligns operating model and structure by UUID; removes what should not be in the target |
| 2 | `collibra-envsync verify` | Confirms parity and runs the Migration readiness check |
| 3 | Collibra Migration (UI) | Carries workflows, public or role-shared views, dashboards, diagram views, search filters, published page layouts, validation rules |

What each one contributes that the other cannot:

- Migration **never deletes** and has no public API; the sync tool deletes and is scriptable.
- Migration falls back to name matching and renames on clashes; the sync tool makes UUIDs equal so no fallback happens.
- Migration is the only supported way to move views, dashboards, and layouts; the sync tool does not touch them.

### Migration readiness check

After a sync, `verify` replays Migration's documented matching order (ID, then public ID, then logical key) for every in-scope source object and reports what Migration would do:

| Predicted result | Meaning | Severity |
|---|---|---|
| Matched by ID | Aligned | OK |
| Matched by public ID or name under a different UUID | Migration would update a different object | Warning (expected only for `accept`ed pairs) |
| ID matches one object, public ID another | Migration import would fail | Error |
| Name clash with an unrelated object | Migration would rename the target object | Error |
| No match | Migration would create it | Error for in-scope types |

**Acceptance criterion for a run:** every in-scope source object is matched by ID, except pairs explicitly marked `accept`. Migration additionally requires both environments to be on the same version, which preflight checks.

## 7. Architecture

```mermaid
flowchart LR
    SRC[Source: Core REST API] --> EX[Extractors]
    TGT[Target: Core REST API] --> EX
    EX --> SNAP[(Snapshot store)]
    SNAP --> CMP[Comparison engine]
    GUARD[Do-no-harm guard] --> CMP
    CMP --> REP[Comparison report]
    CMP --> DEC[decisions.yaml]
    DEC --> PLAN[Planner]
    SNAP --> PLAN
    PLAN --> PF[Plan file]
    PF --> APPLY[Appliers]
    GUARD --> APPLY
    APPLY --> TGT
    APPLY --> STATE[(Run state)]
    STATE --> VER[Verify and Migration readiness]
```

- **Extractors** read one resource type from one environment into a normalized record. The same extractor serves both sides.
- **Snapshot store** is a local SQLite file per run with both snapshots; immutable once taken.
- **Comparison engine** assigns each object a state from section 4.2 and counts dependants for conflicts.
- **Do-no-harm guard** (section 8) marks protected objects during comparison and blocks operations again inside every applier.
- **Planner** turns states plus decisions into an ordered list of operations and writes a plan file with a content hash.
- **Appliers** execute operations, one resource type at a time, recording every result before starting the next.
- **Verify** takes a fresh target snapshot, compares again, and runs the readiness check.

### Resource handlers

Each resource type is one handler behind a common interface, so widening the definition of "equal" later (D1) means adding handlers, not changing the engine.

```python
class ResourceHandler(Protocol):
    name: str                         # e.g. "asset_type"
    depends_on: tuple[str, ...]       # handlers applied before this one

    def extract(self, env: Environment) -> Iterable[Record]: ...
    def logical_key(self, rec: Record) -> tuple: ...
    def comparable(self, rec: Record) -> dict: ...          # normalized properties
    def dependants(self, env: Environment, rec: Record) -> int: ...
    def create(self, env: Environment, rec: Record) -> None: ...   # with rec.id
    def update(self, env: Environment, rec: Record) -> None: ...
    def delete(self, env: Environment, target_id: str) -> None: ...
    def rekey(self, env: Environment, old_id: str, rec: Record) -> None: ...  # optional
```

### Order of operations in `apply`

1. **Operating model**, in dependency order: statuses → attribute types → asset types (parents first) → domain types → relation types → complex relation types → scopes (definition) → roles → data quality rules → assignments.
2. **Organizational structure:** communities (parents first) → domains → scope membership.
3. **Assets** (only if the optional module is enabled).
4. **Prune:** deletes in reverse dependency order.

Within each resource type the sequence is: resolve decided conflicts → create missing → update changed.

Handler notes from the API research:

- New objects are created with the source `id`; the reserved `00000000-0000-0000-` prefix is never used for new objects.
- An attribute type's kind is immutable. A kind difference on the same UUID is reported as a conflict to be decided, not updated.
- Updating a role replaces its whole permission set; the `global` flag can only be set at creation.
- Assignments have no list-all endpoint and are read per asset type. An assignment's scope cannot be changed by update; a scope difference means delete and recreate.
- Communities and domains are removed through removal jobs; the plain delete calls are deprecated.
- Deleting a type fails while instances exist, which is why prune runs last and in reverse order.

## 8. Do-no-harm guard

Edge and users are out of scope, but role and structure synchronization could still damage them by accident. The guard exists so that cannot happen. A protected object is reported and never created, updated, re-keyed, or deleted.

| Protected | Why |
|---|---|
| Any role that holds the "Connect Edge to Collibra" permission | Edge sites authenticate through it. It is never deleted or re-keyed, and its permissions are never reduced (D3, D5) |
| Communities and domains used by data source ingestion | Edge synchronization writes into them; their UUIDs are local to the target by design. Configured as community subtrees and domain types; preflight proposes candidates by finding domains that contain Database assets |
| Resources with the reserved `00000000-0000-0000-` prefix | Packaged; never created, re-keyed, or deleted |
| The global scope | Cannot be recreated |
| System-owned domains such as the Issues domains | Managed by the platform |
| Roles held by the tool's own service identity | The run must not lock itself out |
| The configured keep-list | Target-only objects the organization wants to keep, for example a sandbox community |

Users, groups, and Edge resources are never written at all. The only time the tool reads responsibilities is to carry them over during a re-key inside the target.

For protected communities and domains that conflict with a source object, the only options offered are `accept` and `skip`.

## 9. Optional assets module

Off by default; enabled per run and limited by community or domain filters.

| Level | What is synchronized | Identity |
|---|---|---|
| `shells` | Name, display name, type, status, domain | UUID, same rules as section 4 |
| `full` | Shells plus attributes, relations, complex relations, tags | Assets and complex relations by UUID; attributes, relations, and tags have no settable UUID and are compared by content (asset, type, value / source, target, type) |

- Asset conflicts (same domain and full name, different UUID) go through the same decision step. The options are `replace` (delete the target asset and create the source one), `keep-both`, `accept`, and `skip`.
- Shells and complex relations are created through Core REST bulk calls so the source UUID is kept. Characteristics are written through the Import API with explicit replace semantics.
- Assets in protected domains are never touched. Responsibilities, comments, and attachments are not included.

## 10. Operation

### Commands

```text
collibra-envsync preflight   --config sync.yaml
collibra-envsync compare     --config sync.yaml [--only <handlers>]   # writes report + decisions.yaml
collibra-envsync decisions   --check decisions.yaml                    # validate, show what is still open
collibra-envsync plan        --config sync.yaml --decisions decisions.yaml
collibra-envsync apply       --plan plan-<hash>.json [--resume]
collibra-envsync verify      --config sync.yaml                        # parity + Migration readiness
```

### Safety properties

- **Nothing is written before a plan is reviewed.** `compare` and `plan` are read-only.
- **Plan binding.** `apply` runs only a plan whose hash is unchanged and whose target snapshot is recent; otherwise it asks for a new comparison.
- **Delete threshold.** `apply` stops if deletes for one resource type exceed a configured share of the target's objects of that type.
- **Resumable.** Each operation's result is stored before the next begins; `--resume` continues after a failure.
- **Repeatable.** Operations are derived from current state. A second run against an unchanged source yields an empty plan.
- **Fallback.** Preflight recommends creating a console export file of the target before the first apply. Creating one is harmless; it is only *applying* one that affects Edge, and that remains a last resort outside this tool.

### Configuration sketch

```yaml
source:
  url: https://prod.example.collibra.com
  auth: { type: oauth_client_credentials, client_id_env: SRC_CLIENT_ID, client_secret_env: SRC_CLIENT_SECRET }
target:
  url: https://dev.example.collibra.com
  auth: { type: oauth_client_credentials, client_id_env: TGT_CLIENT_ID, client_secret_env: TGT_CLIENT_SECRET }

scope:
  operating_model: true
  structure: true
  assets: off                 # off | shells | full
  asset_filter: { communities: [] }

protect:
  ingestion_communities: ["Data Catalog"]        # subtrees never re-keyed or deleted
  ingestion_domain_types: ["Physical Data Dictionary"]
  keep_communities: ["Sandbox"]
  keep_roles: []

prune:
  max_delete_ratio: 0.05
```

```yaml
# decisions.yaml (generated by compare, completed by the operator)
rules:
  - match: { type: assignment, state: conflict }
    decision: rekey
items:
  - type: domain
    name: "Business Glossary"
    community: "Finance"
    source_id: 3f2c…
    target_id: 9a71…
    dependants: { assets: 1240 }
    options: [rekey, keep-both, accept, skip]
    decision: null            # to be decided
```

### Technology

- **Language:** Python 3.11+, in line with the existing scripts in this repository. Libraries: `httpx`, `pydantic`, `typer`, `tenacity`, standard-library `sqlite3`.
- **API surface:** Core REST API v2 only for the mandatory scope, plus Job API v1 for removal jobs and the Import API for the optional `full` asset level. Public, documented endpoints only.
- **Authentication:** OAuth client credentials with a dedicated application per environment. Tokens last five minutes, so the client caches and refreshes them early. No browser session cookies.
- **Paging and limits:** cursor paging where offered, page size 1,000, a client-side rate limiter, and retry with backoff.
- **Logging:** a structured log per run recording every write (method, path, object, result). Credentials are read from environment variables and never logged or stored.

### Repository layout

```text
Environment_Synchronization/
  Design_Document.md
  envsync/
    cli.py
    config.py
    transport/      # auth, paging, retry, jobs
    handlers/       # one module per resource type
    engine/         # snapshot, compare, decisions, plan, apply, guard, verify
    report/
  tests/
    unit/
    sandbox/        # run against the test environment
```

## 11. Validation on the test environment

These behaviours are not settled by the documentation and are tested before the feature that depends on them is enabled. No test touches Edge (D5); the do-no-harm guard is active from the first write.

| # | Test | Why it matters |
|---|---|---|
| T1 | Each re-key procedure of section 5.4 on objects with real dependants, including name and public-ID uniqueness during the temporary rename | Decides which resource types get the `rekey` option |
| T2 | End to end: after a sync, the Migration tool's own simulation shows no creates or renames for in-scope types | The project's acceptance test |
| T3 | Are packaged `00000000-…` resources identical in both environments, and which of their properties can be updated? | Defines how packaged resources are compared |
| T4 | Creating each in-scope type with a supplied `id`, including articulation rules inside assignments | Confirms UUID preservation in practice |
| T5 | Does the environment accept `PATCH`, or require `POST` with a method-override header? | One documentation page says `PATCH` is unsupported in cloud |
| T6 | Moving communities and domains with scopes attached (`removeScopeOverlapOnMove`) | Side effects of re-keying structure |
| T7 | Re-keying a domain inside an ingestion-managed community on a disposable data source | Only to learn; such domains stay protected regardless |
| T8 | Can validation rules be written as ordinary assets, and how do traits relate to asset type groups? | Candidates for widening the scope later |
| T9 | Does the Import API create an asset under a supplied, non-existent `id`? | Only relevant to the optional assets module |

## 12. Delivery plan

| Milestone | Content | Outcome |
|---|---|---|
| **M0** Spikes | Transport and authentication; tests T3–T5 | Foundations confirmed |
| **M1** Compare | Extractors for all in-scope types, snapshot store, comparison engine, decisions file, comparison report, Migration readiness check | A read-only tool that shows exactly how the two environments differ and what Migration would do — useful on its own, zero risk |
| **M2** Apply: model | Create and update for the operating model, do-no-harm guard, plan and apply, resume | Operating model parity where no conflicts exist |
| **M3** Conflict resolution | `keep-both`, `accept`, and `rekey` per resource type as T1 validates them | Full UUID alignment of the operating model |
| **M4** Structure | Communities and domains including re-key with content move | Structure parity |
| **M5** Prune and hardening | Delete phase, thresholds, performance, test T2 | Production-ready for the mandatory scope |
| **M6** Assets (optional) | `shells`, then `full` | Optional capability |

Later candidates for widening "equal" (D1): validation rules, workflow definitions through the API, responsibilities by role and group.

## 13. Assumptions to confirm

| # | Assumption made in this version |
|---|---|
| A1 | "Users are not synchronized" also covers user groups, group membership, responsibilities, and view permissions, because all of them point to users or groups. Role *definitions* and their permissions are synchronized as part of the operating model; who holds a role is not. |
| A2 | Workflows, views, dashboards, and page layouts stay with the out-of-the-box Migration tool and are not handled by this tool in the first version. |
| A3 | Target-only objects follow the same rule as UUID conflicts: delete or keep is decided when the comparison is run, with no automatic deletion. |
| A4 | Communities and domains used by data source ingestion in the target are protected and never re-keyed or deleted, even when the same names exist in the source under other UUIDs. |

## 14. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| A role change removes the permission Edge relies on | Edge site stops connecting | Guard protects any role holding that permission; checked in comparison and again in apply; tested before the first real run |
| A re-key moves or drops content incorrectly | Data loss in the target | Procedures enabled only after T1; dependant counts shown before deciding; console export of the target as fallback |
| Re-keyed objects leave views or workflow settings pointing at old UUIDs | Broken views in the target until Migration runs | Documented order: sync, verify, then Migration |
| Large unintended deletes | Data loss in the target | Explicit decision per item or rule; delete threshold; reviewed plan |
| Ingestion-managed domains are re-keyed by mistake | Catalog synchronization breaks | Protected by configuration and preflight detection; only `accept` or `skip` offered |
| Collibra changes an API after an upgrade | A handler fails | Public APIs only; version check in preflight; sandbox tests re-run after each upgrade |
| Many conflicts make the decision step tedious | Slow adoption | Rules in the decisions file; decisions reused across runs |
