# Collibra Environment Synchronization Tool — Design Document

| | |
|---|---|
| Status | Draft for review |
| Date | 2026-12-29 |
| Based on | [Collibra environment sync feasibility](../reports/Collibra%20environment%20sync%20feasibility.md) (docs state: release 2026.11) |
| Working name | `collibra-envsync` |

## 1. Summary

`collibra-envsync` brings a **target** Collibra SaaS environment to parity with a **source** environment by writing through Collibra's public APIs instead of applying a console export file. Because it never replaces the platform-side Edge records (site records, site keys, Edge service accounts), the target's Edge sites stay installed and healthy.

The research shows that no single mechanism can do this. The tool is therefore an **orchestrator with four channels**:

1. **API channel** — everything Collibra exposes through a public read/write API (most of the operating model, all governance content, identity, workflows, Edge connections, data source registration, classification, and several application features).
2. **Guided manual channel** — steps only a person can do in the UI (a Migration `.cma` export/import, a few feature-specific exports, creating Edge capabilities). The tool prepares, sequences, and verifies them.
3. **Regenerate channel** — data that must be rebuilt natively in the target rather than copied (ingested physical assets, technical lineage, profiling results, search index).
4. **Report channel** — what cannot be equalised at all. The tool makes the remaining difference visible in a parity report.

The achievable outcome is "equal in current content and configuration", not "byte-identical to a restore". Section 3 defines that contract precisely; it needs sign-off before the build starts.

## 2. Goals and non-goals

### Goals

- Converge the target to the source: create what is missing, update what differs, **delete what exists only in the target**.
- Preserve source UUIDs wherever the public API allows it (16 resource types).
- Keep every Edge site in the target installed, healthy, and bound to its own environment.
- Be safe by default: dry-run first, an explicit reviewed plan, bounded deletes, resumable runs.
- Be re-runnable: a second run against an unchanged source produces an empty plan.
- Produce a parity report that states, per item, whether it is equal, different, or out of reach.

### Non-goals

- Replacing Collibra's disaster recovery. Console export files and Collibra's own point-in-time backups remain the recovery mechanism.
- Copying audit history, original authors and timestamps, running workflow instances and tasks, passwords, or secrets. These are impossible by design (class E in the research).
- Two-way or merge synchronization. The source always wins.
- Supporting different Collibra versions on the two sides.
- Calling internal or undocumented APIs in the core tool (see section 11 for the one optional exception).

## 3. Parity contract: what "equal" means

Each item falls into one of five classes from the research. The tool's promise differs per class.

| Class | Meaning | Tool behaviour | Result in target |
|---|---|---|---|
| **A** | Public API, caller can supply the UUID | Create with source UUID, update, delete | Same content, **same UUID** |
| **B** | Public API, no caller-supplied UUID | Match by natural key, create, update, delete | Same content, different UUID, tracked in the ID map |
| **C** | Only via Migration (`.cma`) or a UI export/import | Generate a checklist, wait at a manual gate, verify afterwards | Same content if the manual step was done; no automated pruning |
| **D** | No official transport | Report only (manual re-entry checklist) | Not synchronized |
| **E** | Impossible by design | Report only where readable | Never synchronized |

Class membership per item is in the [coverage matrix](../reports/Collibra%20environment%20sync%20feasibility.md#coverage-matrix-95-items-sorted-into-five-classes). The main groups:

- **A:** communities, domains, assets, complex relations, mappings, asset/attribute/relation/complex relation/derived relation/domain types, statuses, scopes, assignments, roles, in-platform data quality rules.
- **B:** attributes, relations, responsibilities, tags, comments, ratings, attachments, issues, view permissions, users, groups, workflow definitions and settings, Edge connections, drivers and artifacts, registered data sources, schema and profiling rules, capability configuration and schedules, data classes and rules, classification matches, Protect building blocks, cloud Data Quality jobs, Control Tower controls, data contracts, conducted assessments.
- **C:** public or role-shared views, dashboards, diagram views, search filters, published asset page layouts, validation rules (pending test), asset type groups, Page Editor pages, assessment templates.
- **D:** Edge capabilities (the object itself), JDBC synchronization schedules, vault integrations, Protect standards and rules, private views and dashboards, customizations, search and Data Marketplace settings, services configuration, technical lineage graph (regenerated instead).
- **E:** activity history, creator and timestamps, running workflow instances and tasks, passwords, Edge and OAuth secrets, Edge site records and keys, sample data, usage data, Collibra-held settings.

Known, accepted differences after a successful run:

- Everything the tool writes shows the tool's service user as creator/last modifier and the run time as timestamp.
- Comments and ratings are recreated as the tool's user. Optionally the original author and date are prepended to the comment text (config flag).
- Class B objects have different UUIDs; links that embed those UUIDs (for example a URL to a specific attribute) are not portable between environments.

## 4. Constraints the design must respect

These come straight from the verified research findings.

| # | Constraint | Design consequence |
|---|---|---|
| C1 | Applying a console export file forces reinstalling all Edge sites; the restore API cannot exclude Edge records. | The tool never applies an export file and never writes Edge site records. |
| C2 | Edge service accounts are ordinary platform users; a role carries the "Connect Edge to Collibra" permission. | A protected-resources guard (section 8) excludes them from user, group, and role sync. |
| C3 | Edge connections have no caller-supplied ID and cannot be renamed; ingested asset full names start with the connection name. | Connections are matched by `(site name, connection name)`; names must be identical on both sides. |
| C4 | Secrets are write-only (`ValueRedacted` on read). | Secrets come from a secret provider configured for the target; vault references are preferred. |
| C5 | Edge capabilities have no public API. | Manual gate plus a hand-maintained capability map. |
| C6 | Migration never deletes, has no public API, and needs identical versions. | Migration is a manual gate; pruning of class C items is a checklist. |
| C7 | Import API merges and replaces but never deletes; creation by a non-existent `id` is undocumented. | UUID-preserving creates go through Core REST; deletes are an explicit phase. |
| C8 | Users, groups, registered databases, connections, and workflow definitions get environment-local IDs. | A universal source→target ID map; every embedded ID is transformed, never copied blindly. |
| C9 | Registered databases cannot be re-pointed to another connection or deleted through the registration API; registration creates a new Database asset and domain. | Physical layer is ingested natively in the target, then overlaid (section 7.9). |
| C10 | Public API compatibility is promised only within the same major release. | Preflight refuses to run when versions differ. |
| C11 | OAuth tokens last 5 minutes from a pool of 100 per client (refill 30/min); page size is capped at 1,000; import jobs are recommended to stay under 50,000 resources and 500,000 characteristics. | Token cache with early refresh, cursor paging, import batching. |

## 5. Architecture

```mermaid
flowchart LR
    subgraph SRC[Source environment]
        SAPI[Public APIs]
    end
    subgraph TGT[Target environment]
        TAPI[Public APIs]
        TEDGE[Edge sites - untouched]
    end

    SAPI --> EX[Extractors]
    TAPI --> EX
    EX --> SNAP[(Snapshot store)]
    SNAP --> MAP[ID mapper]
    MAP --> DIFF[Diff engine]
    DIFF --> PLAN[Plan file]
    GUARD[Protected-resources guard] --> DIFF
    PLAN --> REVIEW{Human review}
    REVIEW --> APPLY[Appliers]
    APPLY --> TAPI
    APPLY --> GATE[Manual gates]
    APPLY --> STATE[(Run state and ID map)]
    SNAP --> REPORT[Parity report]
    STATE --> REPORT
```

### Components

- **API clients.** One thin client per Collibra API (Core REST, Import, Output Module, Jobs v1, Edge v1, Database Registration, Cloud Ingestions, Classification, Protect, Data Quality, Control Tower, Assessments v2, Data Product). Shared transport handles authentication, token refresh, cursor paging, retry with backoff, concurrency limits, and job polling.
- **Extractors.** Read a full, normalized snapshot of one environment per resource type. The same extractor runs against source and target.
- **Snapshot store.** A local SQLite database per run holding both snapshots in a normalized form (one table per resource type, natural key and content hash per row). Snapshots are immutable once taken.
- **ID mapper.** Resolves every source ID to a target ID (section 6).
- **Diff engine.** Compares the two snapshots through the ID map and emits operations: `create`, `update`, `delete`, `manual`, `regenerate`, `report`.
- **Protected-resources guard.** Removes or blocks any operation touching a protected resource (section 8). It runs inside the diff engine and again inside every applier.
- **Plan file.** The ordered list of operations with a content hash. `apply` only executes a plan whose hash matches the reviewed one and whose target snapshot is still current.
- **Appliers.** One per resource type; execute operations in dependency order, record results and newly created target IDs in the run state.
- **Manual gates.** Pause the run, print a precise checklist (what to export, what to import, what to create), and resume only after a verification query confirms the step.
- **Parity report.** Markdown and CSV: per resource type the counts of equal, created, updated, deleted, failed, manual-pending, and out-of-reach items.

### Resource handler plug-ins

Every resource type is a handler implementing one interface, so coverage grows without touching the engine:

```python
class ResourceHandler(Protocol):
    name: str                       # e.g. "asset_type"
    coverage_class: str             # "A" | "B" | "C" | "D" | "E"
    depends_on: tuple[str, ...]     # handlers that must be applied first

    def extract(self, env: Environment) -> Iterable[Record]: ...
    def natural_key(self, rec: Record, ids: IdMap) -> tuple: ...
    def comparable(self, rec: Record, ids: IdMap) -> dict: ...   # normalized, IDs translated
    def create(self, env: Environment, rec: Record, ids: IdMap) -> str: ...
    def update(self, env: Environment, target_id: str, rec: Record, ids: IdMap) -> None: ...
    def delete(self, env: Environment, target_id: str) -> None: ...
```

Class C, D, and E handlers implement only `extract` (where a read API exists) and a `checklist` method.

## 6. Identity mapping

The engine never assumes that IDs are equal. Every reference passes through the ID map, which is the identity function for aligned objects.

Resolution order for a source object:

1. **Same UUID exists in the target and has the same type** → mapped to itself.
2. **Reserved prefix `00000000-0000-0000-`** (packaged resources) → mapped to itself; reported if missing in the target.
3. **Natural-key match** → mapped to the target object's UUID.
4. **No match** → the object will be created; for class A the target ID is the source UUID, for class B it is recorded after creation.

### Natural keys

| Resource | Natural key |
|---|---|
| Asset type, attribute type (+ kind), domain type, complex relation type, status, scope, role, data quality rule, user group | Name |
| Relation type | Head type, role, co-role, tail type |
| Assignment | Asset type, scope |
| Community | Name |
| Domain | Community, name |
| Asset | Domain, full name |
| Attribute | Asset, attribute type, value hash, ordinal |
| Relation | Source asset, target asset, relation type |
| Responsibility | Resource, role, owner (user or group) |
| Tag | Asset, tag name |
| Comment | Resource, parent comment, content hash, ordinal |
| Attachment | Resource, file name, SHA-256 of content |
| User | Username (fallback: e-mail address) |
| Workflow definition | Process ID |
| Edge connection | Mapped site name, connection name |
| Driver / artifact | Name, version, checksum |
| Registered database | Mapped connection, database name |
| Capability | Entry in the capability map file |
| Data class / classification rule | Name |
| Cloud Data Quality job | Job name |

### UUID alignment of class A objects

When a class A object matches by name but its UUID differs, the tool can do one of two things, set per resource type in configuration:

- **`map`** (default): keep the target object, record the mapping, converge its content. Safe; UUIDs stay different for that object.
- **`rekey`** (opt-in): delete the target object and recreate it with the source UUID. Only attempted when the object has no dependants the tool cannot recreate; otherwise it falls back to `map` and reports it.

A `baseline` command reports how many objects are already UUID-aligned before any change. If the target was once created from a console export of the source, most class A objects are expected to be aligned already; this is unconfirmed (open question 5) and the baseline report will show it.

### Persistence

The ID map is stored in the run state and exported after each run as `idmap.sqlite`. It is always reconstructible from natural keys, so losing it costs time, not correctness.

## 7. Synchronization phases

```mermaid
flowchart TD
    P0[0 Preflight] --> P1[1 Snapshot both]
    P1 --> P2[2 Baseline, ID map, plan]
    P2 --> R{Plan reviewed}
    R --> P3[3 Identity: users, groups]
    P3 --> P4[4 Operating model]
    P4 --> G1[/5 Manual gate: Migration .cma/]
    G1 --> P6[6 Structure and assets]
    P6 --> P7[7 Content and collaboration]
    P7 --> P8[8 Workflows]
    P8 --> P9[9 Edge connections and drivers]
    P9 --> G2[/10 Manual gate: capabilities/]
    G2 --> P11[11 Registration, ingestion, overlay]
    P11 --> P12[12 Classification, lineage, profiling]
    P12 --> P13[13 Application features]
    P13 --> P14[14 Prune]
    P14 --> P15[15 Verify and report]
```

### 7.0 Preflight

- `GET /application/info` on both sides; abort if versions differ (C10).
- Check the tool's credentials and required permissions on both sides.
- Build the protected-resources list from the target (section 8).
- Recommend creating a console export file of the target as a fallback. Creating one is harmless; only applying one affects Edge.
- Optionally switch off platform notifications in the target for the duration of the run.

### 7.1–7.2 Snapshot, baseline, plan

Extract both environments, build the ID map, compute the diff, write the plan and a dry-run parity report. Nothing is written to the target before the plan is reviewed.

### 7.3 Identity

- Users: create missing, update profile fields and enabled state, disable (default) or delete target-only users. Match by username.
- Groups and memberships: match by name.
- Skipped by the guard: Edge service accounts, the tool's own user, configured keep-list.
- Passwords are not transferable. With SSO, users authenticate through the target's own identity provider. Whether `POST /users` sends an activation e-mail is untested (open question 6); until tested, user creation is off by default and can be delegated to SCIM/SSO provisioning.

### 7.4 Operating model (class A)

Dependency order: statuses → attribute types → asset types (parents first) → domain types → relation types → complex relation types → derived relation types → scopes → roles → data quality rules → assignments.

Notes for the handlers:

- Create with the source `id`; never use the reserved `00000000-…` prefix for new objects.
- Attribute type `kind` is immutable; a kind change means delete and recreate, which needs no instances. Otherwise report.
- Role `PATCH` replaces the whole permission set; `global` is create-only.
- Assignments have no list-all endpoint: iterate per asset type. The first entry of `statusIds` is the default status, so list order is part of the comparison. `scopeId` cannot be changed by `PATCH`; a scope change is delete and recreate.

### 7.5 Manual gate: Migration (`.cma`)

Purpose: carry what only Migration can carry — public or role-shared views, dashboards, diagram views, search filters, published asset page layouts, validation rules, asset type groups.

1. The tool lists exactly which objects to select in **source** Settings > Migration (all assignments, roles, workflows, and shareable views).
2. A person exports the `.cma`, imports it into the **target**, reviews the simulation, and confirms.
3. The tool verifies through read APIs that the expected objects now exist (search filters via `GET /search/views`, types and assignments via Core) and refreshes the target snapshot.

Running this gate after the operating-model phase means Migration matches by ID and only adds the class C objects. Target-only views, dashboards, and layouts cannot be pruned by the tool; they go on the manual checklist.

Feature-specific UI exports handled the same way: assessment templates (JSON) and Page Editor pages (`.zip`).

### 7.6 Structure and assets (class A)

- Communities parent-first, then domains, created through Core REST with source IDs.
- Assets created through Core bulk endpoints with source IDs, in batches.
- Complex relations and mappings with source IDs.
- Domains and assets inside system-owned domains (for example Issues) are handled by their own handlers, not the generic ones.
- Physical-layer assets that are produced by ingestion (Schema, Table, Column, BI assets under a registered data source) are **excluded here** and handled in 7.11.

### 7.7 Content and collaboration (class B)

- Attributes, relations, tags, responsibilities: written through the Import API with explicit `REPLACE` semantics and `continueOnError` set explicitly, batched to stay under the recommended job limits. Replace semantics make the asset's characteristics converge, including removal of extra values.
- Comments, ratings, attachments, view permissions: Core REST, matched by natural key. Attachment binaries are downloaded from the source and re-uploaded.
- Responsibilities reference users and groups through the ID map; an unmapped owner is reported, not silently dropped.

### 7.8 Workflows (class B)

- Download BPMN from the source (`GET /workflowDefinitions/{id}/xml`), deploy to the target, then `PATCH` settings (configuration variables, start events, start label, roles, enabled flag) and reconcile "Applies to" rules. Role, type, status, and user IDs inside settings go through the ID map.
- Deploying an existing process ID creates a new version; running instances keep the old version.
- The tool **never deletes a workflow definition that has running instances** unless explicitly allowed, because deletion removes instances and history.
- Running instances and tasks are not synchronized (class E). The report lists in-flight instance counts on both sides.
- Whether the XML endpoint includes form models is untested (open question 10). Until confirmed, workflows are also included in the `.cma` gate, which carries forms.

### 7.9 Edge connections, drivers, artifacts (class B)

Configuration maps each source site name to a target site name.

- **Connections:** read the source definition, replace secret fields from the target secret provider (or keep vault references with the vault ID remapped), create or update on the mapped target site by name, then call the connection test endpoint.
- **Drivers and artifacts:** the API exposes checksums but no content download. The tool compares by name, version, and SHA-256, and uploads missing files from a local artifact directory the operator maintains.
- **Never:** create, replace, or delete sites; download installers; touch vault setup.
- Connections present only in the target are reported, and deleted only with an explicit flag, because a delete returns 409 while capabilities use the connection.

### 7.10 Manual gate: Edge capabilities

Capabilities cannot be listed or created through a public API (C5).

1. The operator maintains `capabilities.yaml`: for each source capability its name, template, site, connection, and source ID.
2. At the gate the tool prints which capabilities are missing in the target according to that file.
3. A person creates them in the target UI and records the new target capability IDs in the file.
4. The tool then synchronizes each mapped capability's configuration and schedules through the Cloud Ingestions API.

### 7.11 Registration, ingestion, and overlay

Default strategy: **ingest natively, then overlay.**

1. Refresh database and schema connection lists in the target.
2. Register each source database that is missing in the target against the mapped connection (`POST /databases`).
3. Reconcile schema selection, synchronization rules, and profiling configuration, with IDs remapped by schema name.
4. Trigger `synchronizeMetadata` and wait for the jobs.
5. Build the ID map for ingested assets by `(domain, full name)`. Identical connection names yield identical full names.
6. Overlay governance metadata from the source onto the ingested assets: descriptions and other attributes, relations to business assets, tags, responsibilities, statuses, comments.

JDBC synchronization schedules have no public API; they go on the manual checklist (see section 11 for an optional read-only helper).

Alternative strategy, **copy with source UUIDs then register**, stays disabled until a sandbox test shows that a first synchronization adopts pre-existing assets instead of duplicating them (open question 2).

### 7.12 Classification, lineage, profiling

- Data classes, groups, classification rules: create/update/delete by name.
- Classification matches (accepted/rejected): reconciled by `(asset, data class)` after the overlay, so accepted and rejected decisions survive.
- Technical lineage: not copied. The tool triggers the mapped lineage capabilities; lineage stitches if full paths match exactly (case-sensitive). The source IDs configured in each capability must equal the source's.
- Profiling: re-run through the registration API triggers. Sample data is never copied.

### 7.13 Application features (class B)

Protect groups, custom maskings, data sources, and prescriptive paths; cloud Data Quality jobs, rule templates, and settings (jobs reference `edgeSiteName` and `edgeConnectionName`, which are remapped); Control Tower controls; data contracts; conducted assessments. Each is an independent handler that can be switched off. Protect standards and rules, and assessment templates, are checklist items.

### 7.14 Prune

Deletes run last, in reverse dependency order: content → assets → domains → communities → assignments → types → statuses → roles → groups → users.

- Community and domain removal uses removal jobs, not the deprecated `DELETE`.
- Type deletions return 400 while instances exist, so ordering is mandatory.
- Guard rails: protected resources are never deleted; a run aborts if the delete count for any resource type exceeds a configured threshold (default 5 % of the target's objects of that type, overridable per run after review).
- Users are disabled rather than deleted by default.

### 7.15 Verify and report

Take a fresh target snapshot, diff again, and write the parity report. A clean run ends with zero pending operations in classes A and B, a checklist for C and D, and the fixed list of class E exclusions.

## 8. Protected resources

Built at preflight from the **target** and enforced in the diff engine and in every applier. An operation on a protected resource is dropped and listed in the report.

| Protected | Why |
|---|---|
| Edge site records, keys, installers | Changing them breaks the site's trust with the platform (C1) |
| Edge service accounts (users created at installer download) | A naive user sync would delete or disable them (C2) |
| The global role carrying "Connect Edge to Collibra", and its assignments to Edge accounts | Same reason; permissions on that role are never reduced |
| The tool's own user / OAuth application and its roles | The run must not lock itself out |
| Resources with the reserved `00000000-0000-0000-` prefix | Packaged; never created, re-keyed, or deleted |
| The global scope | Cannot be migrated or recreated |
| SSO/SAML configuration, OAuth applications | Environment-specific; report only |
| Configured keep-list (users, groups, communities, domains, connections) | Target-only items the organization wants to keep, for example local admin accounts or a sandbox community |

Edge service accounts are identified by the role/permission they hold and by a configurable username pattern; the preflight report lists what was detected so the operator can confirm before the first apply.

## 9. Command-line interface and run model

```text
collibra-envsync preflight   --config sync.yaml
collibra-envsync snapshot    --config sync.yaml --env source|target|both
collibra-envsync baseline    --config sync.yaml            # UUID alignment report
collibra-envsync plan        --config sync.yaml [--only <handlers>] [--skip <handlers>]
collibra-envsync apply       --plan plan-<hash>.json [--phase <n>] [--resume]
collibra-envsync gate        --confirm <gate-name>          # resume after a manual step
collibra-envsync verify      --config sync.yaml
collibra-envsync report      --run <run-id> --format md|csv
```

- **Dry-run is the default.** `plan` writes nothing to the target. `apply` requires a plan file.
- **Plan binding.** `apply` refuses a plan whose target snapshot is older than a configured age or whose hash changed.
- **Scope selection.** `--only` and `--skip` select handlers; community or domain filters limit content scope for partial syncs and for testing.
- **Resumability.** Every operation's result is written to the run state before the next starts; `--resume` skips completed operations.
- **Idempotency.** Operations are derived from state, not from history; re-planning after a partial failure yields only the remaining work.

### Configuration sketch

```yaml
source:
  url: https://prod.example.collibra.com
  auth: { type: oauth_client_credentials, client_id_env: SRC_CLIENT_ID, client_secret_env: SRC_CLIENT_SECRET }
target:
  url: https://dev.example.collibra.com
  auth: { type: oauth_client_credentials, client_id_env: TGT_CLIENT_ID, client_secret_env: TGT_CLIENT_SECRET }

uuid_alignment:
  default: map            # map | rekey
  overrides: { asset_type: rekey }

edge:
  site_map: { "prod-edge-eu": "dev-edge-eu" }
  secrets: { provider: vault_reference }      # or: env, file
  artifact_dir: ./edge-artifacts
  capability_map: ./capabilities.yaml

users:
  create: false           # leave to SSO/SCIM until the activation e-mail test is done
  target_only: disable    # disable | delete | keep

protect:
  keep_users: ["local.admin"]
  keep_communities: ["Sandbox"]
  edge_account_pattern: "^edge-.*"

prune:
  enabled: true
  max_delete_ratio: 0.05

comments:
  prefix_original_author: true
```

## 10. Technology and operational design

- **Language:** Python 3.11+, consistent with the scripts already in this repository. Libraries: `httpx` (HTTP/2, connection pooling), `pydantic` (models and config validation), `typer` (CLI), `sqlite3` (snapshot and state), `tenacity` (retry).
- **Authentication:** OAuth client credentials with a token cache that refreshes before the 5-minute expiry and respects the per-client token pool. Basic authentication is a fallback for APIs that document only Basic (the Edge API spec; open question 13). No browser cookies.
- **Paging:** cursor paging wherever offered (assets, attributes, relations, communities, domains, complex relations); page size 1,000.
- **Bulk reads:** Core REST cursor paging is the system of record for extraction. The Output Module is optional for speed and only via export jobs, because synchronous queries can return partial results.
- **Bulk writes:** Core bulk endpoints for UUID-preserving creates; Import API jobs for characteristics, sized under 50,000 resources and 500,000 characteristics, with a small configurable number of concurrent jobs.
- **Jobs:** polling through Job API v1 (`/rest/jobs/v1/jobs`); the Core `/jobs` endpoints are deprecated.
- **HTTP verbs:** the transport can send `PATCH` as `POST` with `X-HTTP-Method-Override` if the environment rejects `PATCH` (open question 14).
- **Throttling:** client-side rate limiter (default well below the documented 100 requests/second default throttle) with backoff on 429 and 5xx.
- **Logging and audit:** structured JSON log per run; every write records method, path, target ID, and outcome. Secrets are never logged.
- **Secrets:** read from environment variables or a secret manager at run time; never stored in config, snapshots, plan files, or the repository.
- **Service identity:** a dedicated OAuth application per environment, so everything the tool writes is attributable to it.

### Proposed repository layout

```text
Environment_Synchronization/
  Design_Document.md
  envsync/
    cli.py
    config.py
    transport/        # auth, paging, retry, jobs
    clients/          # one module per Collibra API
    handlers/         # one module per resource type
    engine/           # snapshot, idmap, diff, plan, apply, guard, gates
    report/
  tests/
    unit/
    sandbox/          # tests that run against a non-production environment
```

## 11. Optional unsupported adapters

Collibra states that internal APIs "can break at any time" and that replaying a browser session cookie is not a supported integration pattern. The core tool therefore uses public APIs only.

A separate, **off-by-default, read-only** adapter tier may be offered for drift reporting on class D items. The existing `Report_Synchronization/get_database_synchronization.py` in this repository already reads JDBC synchronization schedules through an internal GraphQL endpoint with a browser session; it can serve as the first such adapter, so the parity report can show schedule differences instead of a blind checklist item. Adapters never write, are excluded from the support promise, and are clearly labelled in the report.

## 12. Validation plan: sandbox tests before and during the build

The research left 20 behaviours undocumented. Each has a design fallback, so none blocks the start, but the first five decide architecture and should be tested first on a non-production environment. Numbers refer to the open-questions table in the research report.

| # | Question | If yes | If no (fallback built in) |
|---|---|---|---|
| 1 | Does the Import API create a resource with a supplied, non-existent `id`? | Use Import for UUID-preserving bulk creates | Keep Core bulk creates (current design) |
| 2 | Does a first sync through a new registration adopt pre-existing assets by full name? | Enable "copy with source UUIDs" for the physical layer | Keep "ingest natively, then overlay" (current design) |
| 3 | Can the auto-created registration domain be moved/renamed, and a Database asset deleted, without breaking later syncs? | Align domain placement with the source | Accept target-side domain layout; map by full name |
| 4 | Where do Edge site records and keys live, and does any API write touch them? | — | Guard already blocks all site writes |
| 5 | Does a console export apply preserve UUIDs? | A one-time historic restore gives an aligned baseline; `map` mode rarely needed | `map` mode handles misaligned objects |
| 6 | Does `POST /users` send an activation e-mail; does SSO login adopt an API-created user? | Enable user creation | Leave creation to SSO/SCIM |
| 7 | Are packaged `00000000-…` resources identical and modifiable? | Sync their modifiable properties | Treat as read-only |
| 8 | Can validation rules be written as ordinary assets through Core? | Move to class A | Stay in the `.cma` gate |
| 10 | Does the workflow XML endpoint include forms? | Workflows fully automated | Keep workflows in the `.cma` gate too |
| 12 | Can capability IDs be enumerated by any supported means? | Automate capability drift detection | Hand-maintained capability map |
| 14 | Does the cloud gateway accept `PATCH`? | — | Method-override fallback in transport |
| 16 | Does synchronization finalize remove more than assets? | Could simplify pruning | Explicit prune phase (current design) |

The remaining questions (9, 11, 13, 15, 17–20 in the report) affect single handlers and are tested when those handlers are built. Sandbox tests live in `tests/sandbox/` and become the regression suite to re-run after each Collibra upgrade.

## 13. Delivery plan

| Milestone | Content | Outcome |
|---|---|---|
| **M0** Spikes | Sandbox tests 1–6; transport layer; authentication | Architecture decisions confirmed |
| **M1** Read-only | Extractors for classes A and B, snapshot store, ID map, diff, baseline and parity reports | A drift report between two environments — useful on its own, zero risk |
| **M2** Operating model | Class A appliers for types, statuses, scopes, roles, assignments; protected-resources guard; plan/apply; `.cma` gate | Operating model parity |
| **M3** Content | Communities, domains, assets, complex relations, mappings; characteristics through Import; collaboration content | Governance content parity |
| **M4** Identity and workflows | Users, groups, responsibilities mapping; workflow deploy and settings | Access model and workflows parity |
| **M5** Edge and ingestion | Connections, drivers, capability gate, registration, native ingestion, overlay, classification, lineage triggers | Catalog parity without Edge reinstall |
| **M6** Application features | Protect, Data Quality, Control Tower, contracts, assessments | Feature parity where an API exists |
| **M7** Prune and hardening | Prune phase, thresholds, resume, performance, upgrade regression suite | Production-ready full sync |

Each milestone ends with a run against a sandbox pair and a parity report.

## 14. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| A user or role sync removes an Edge service account or its permission | Edge site stops working — the very outcome the project must avoid | Guard in two layers; preflight lists detected Edge accounts for confirmation; sandbox test before first real run |
| Large unintended deletes from a bad mapping | Data loss in target | Dry-run default, reviewed plan, delete-ratio threshold, console export of target before apply |
| Capability step is forgotten or mapped wrongly | Ingestion, lineage, DQ, Protect not equal | Manual gate blocks later phases; capability map validated against registration and job results |
| Collibra changes an API or removes a deprecated endpoint | Handler breaks after an upgrade | Public APIs only; version check; sandbox regression suite after each upgrade; deprecations tracked (Core `/jobs`, Assessments v1, `PATCH /relations`, mapping properties) |
| Pre-created physical assets get duplicated by ingestion | Duplicate catalog | Default strategy ingests natively first; alternative is gated on test 2 |
| Runtime on large environments | Long sync windows | Content hashes for incremental diff, cursor paging, bounded concurrency, phase-level resume |
| Expectation gap versus a restore | Stakeholder dissatisfaction | Parity contract (section 3) signed off before build; parity report states exclusions every run |
| Mass activation e-mails on user creation | User confusion | User creation off by default until test 6 |

## 15. Decisions needed

1. **Parity contract.** Accept section 3 as the definition of "equal", including the class E exclusions.
2. **UUID alignment policy.** `map` everywhere (safe), or `rekey` for selected class A types.
3. **Target-only users.** Disable, delete, or keep.
4. **User provisioning.** Tool-created users, or SSO/SCIM only.
5. **Secrets.** Standardize Edge connections on vault references (recommended), or supply secrets per run.
6. **Unsupported adapters.** Allow the optional read-only tier of section 11, or public APIs only.
7. **Sandbox.** Which environment pair is available for the M0 tests, and whether it has an Edge site that may be broken and reinstalled during testing.
