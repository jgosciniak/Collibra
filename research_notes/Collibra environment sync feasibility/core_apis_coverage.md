# Collibra core public APIs — read/write coverage for an environment "even-out" tool (state as of December 2026)

> **Revision 2 (2026-12-29): verified against the live developer documentation.** The first version of these notes relied on a July-2025 GitHub copy of the specs plus search snippets. The Collibra doc hosts were then allowed, and the findings below were re-checked against the live sources.
>
> **Evidence labels used on every finding**
>
> - **VERIFIED** — I read the full spec or full page. Sources and versions:
>   - Core REST API spec [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json): OpenAPI 3.0.3, `info.version` 2.0, HTTP `Last-Modified` 12 Nov 2026, 188 paths / 303 operations. This is the file the developer-portal reference is generated from ("generated from the OpenAPI specifications shipped with the newest release" — [APIs page](https://developer.collibra.com/api)).
>   - Import API spec [`dgc-importer-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-importer-rest.json): `info.version` 2.0, `Last-Modified` 26 Oct 2026, 16 paths.
>   - Other specs read: [`dgc-search-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-search-rest.json) (26 Oct 2026), [`job-api.yaml`](https://productresources.collibra.com/docs/downloads/developer/job-api.yaml) (1.0.0), [`edge-public-api.yaml`](https://productresources.collibra.com/docs/downloads/developer/edge-public-api.yaml) (1.4.0), [`iam-client-management.yaml`](https://productresources.collibra.com/docs/downloads/developer/iam-client-management.yaml) (1.2.0), [`iam-oauth-v2-authorization.yaml`](https://productresources.collibra.com/docs/downloads/developer/iam-oauth-v2-authorization.yaml) (1.0.0).
>   - Guide pages on developer.collibra.com and docs.collibra.com, read as Markdown (append `.md` to the page URL).
> - **SNIPPET-ONLY** — known only from a search-engine summary of an official page; not read in full.
> - **COMMUNITY** — community forum post.
> - **UNKNOWN** — not documented in the sources read; needs a test on a real environment.
>
> The July-2025 baseline used for the diff is the copy in Collibra's GitHub repo: [`core.json`](https://github.com/collibra/pypi-python-package-index/blob/main/collibra-core_2.0.0/core.json), [`import.json`](https://github.com/collibra/pypi-python-package-index/blob/main/collibra-import_2.0.0/import.json).

---

## Objective — Coverage matrix (one row per resource type)

### Takeaway
Core REST API v2 gives full CRUD for almost the whole operating model and for governance content, and 16 create bodies accept a caller-supplied `id`. The hard gaps are unchanged after verification: (a) resources whose create body has no `id`, (b) resources with no public CRUD endpoint at all (views, diagram views, dashboards, navigation/menus, validation-rule definitions, translations, configuration), and (c) audit metadata, which is read-only everywhere.

### Cited Findings

Every row is **VERIFIED** against the live Core spec [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (12 Nov 2026) unless a cell says otherwise. Paths are relative to `/rest/2.0`. "UUID on create" = the `Add…Request` schema has an `id` property documented as the ID of the new resource.

| Resource type | Read | Create | Update | Delete | Caller-supplied UUID on create | Bulk | Notable limits / gaps |
|---|---|---|---|---|---|---|---|
| **Communities** | `GET /communities` (cursor paging), `/{id}`, `/{id}/breadcrumb` | `POST /communities` | `PATCH /{id}`; `POST /{id}/root` | `DELETE` single/bulk deprecated → `POST /communities/removalJobs` (async) | **YES** — "The ID of the new community. Should be unique within all communities… UUID… should not start with 00000000-0000-0000- which is a reserved prefix" (`AddCommunityRequest`) | add/change bulk | Name 1–255 chars, unique across all communities. Also via Import API. |
| **Domains** | `GET /domains` (cursor), `/{id}`, breadcrumb | `POST /domains` (`typeId` or `typePublicId`) | `PATCH` | `DELETE` deprecated → `POST /domains/removalJobs` | **YES** (`AddDomainRequest`) | add/change bulk | Also via Import API. |
| **Domain types** | `GET /domainTypes`, `/{id}`, `/publicId/{publicId}`, `/{id}/subTypes` | `POST` | `PATCH` | `DELETE` (400 if it has instances or is used in derived-relation-type filters) | **YES** (`AddDomainTypeRequest`) | add/change/delete bulk | `publicId` settable (must end in `_C`). |
| **Assets** | `GET /assets` (cursor), `/{id}`, breadcrumb; preview: `GET /assets/{id}/relations/{relationTypePublicId}/{direction}` | `POST /assets` | `PATCH` (name, displayName, type, status, domain) | `DELETE` | **YES** (`AddAssetRequest`) | add/change/delete bulk | `GET /assets` defaults to `excludeMeta=true`. `articulationScore`, `avgRating` are computed. Also via Import API. |
| **Asset types** | `GET /assetTypes`, `/{id}`, `/publicId/{publicId}`, `/parents`, `/subTypes` | `POST` | `PATCH` (now also `traitIds`) | `DELETE` (400 if it has instances or is referenced by relation / derived relation types) | **YES** (`AddAssetTypeRequest`) | add/change/delete bulk | `publicId`, symbol, colour, parent settable. "system-applied Traits can not be removed". |
| **Attributes** (string, numeric, boolean, date, single/multi-value list, script) | `GET /attributes` (cursor; filter `assetId`, `typeIds`), `/{id}` | `POST /attributes` (`assetId`, `typeId` or `typePublicId`, `value`) | `PATCH` (value only); `PUT /assets/{id}/attributes` | `DELETE` | **NO** (`AddAttributeRequest` has no `id`) | add/change/delete bulk | From 2027.1 values over 1,000,000 characters are rejected ([Announcements](https://docs.collibra.com/releases)). Also via Import API. |
| **Attribute types** | `GET /attributeTypes`, `/{id}`, `/name/{name}`, `/publicId/{publicId}` | `POST` (`kind`: BOOLEAN, STRING, NUMERIC, DATE, SINGLE_VALUE_LIST, MULTI_VALUE_LIST, SCRIPT) | `PATCH` (name, description, `stringType`, isInteger, allowedValues with order preserved) | `DELETE` (400 if used in DQ rules or derived-relation-type filters) | **YES** (`AddAttributeTypeRequest`) | add/change/delete bulk | `kind` cannot be changed after creation; `stringType` now can (new since 2025). `statisticsEnabled` and `language` are deprecated; "Metric/Statistics enabled" is removed in 2027.1 ([Announcements](https://docs.collibra.com/releases)). |
| **Relations** | `GET /relations` (cursor), `/{id}` | `POST /relations` (`sourceId`, `targetId`, `typeId` or `typePublicId`) | `PATCH` single and bulk are now **deprecated** ("use removeRelation with addRelation instead") | `DELETE` | **NO** (`AddRelationRequest`) | add/delete bulk; `PUT /assets/{id}/relations` | `startingDate`/`endingDate` deprecated. Also via Import API. |
| **Relation types** | `GET /relationTypes`, `/{id}`, `/publicId/{publicId}` | `POST` | `PATCH` (not for complex-relation leg types) | `DELETE` (400 if used in DQ rules or derived relation types) | **YES** (`AddRelationTypeRequest`) | add/change/delete bulk | — |
| **Derived relation types** (new, public preview) | `GET /derivedRelationTypes`, `/{id}`, `/publicId/{publicId}` | `POST` | `PATCH` | `DELETE` | **YES** — "The id of the Derived Relation Type. If not specified, a unique id will be generated" (`AddDerivedRelationTypeRequest`) | none | "public preview… subject to change… only available in commercial environments"; API body differs from the UI editor JSON. A breaking change to its filter structure is announced ([Announcements](https://docs.collibra.com/releases)). |
| **Traits / trait assignments** (new) | `GET /traits`, `/{id}`, `/publicId/{publicId}`; `GET /traitAssignments/trait/{traitId}`, `/trait/publicId/{publicId}` | **none** | `PATCH /traits/{id}` (name, description); apply to asset types via `ChangeAssetTypeRequest.traitIds` | **none** | n/a | none | Traits cannot be created or deleted via API; trait assignments are read-only. |
| **Complex relations** | `GET /complexRelations` (cursor), `/{id}`; `POST /complexRelations/export/{csv,csv-file,csv-job,excel-file,excel-job}` | `POST` | `PATCH` (`partialAttributesUpdate` option) | `DELETE` | **YES** — "unique within all complex relations **and assets**" (`AddComplexRelationRequest`) | none in Core; Import API is the bulk path | `attributes` keyed by type ID deprecated in favour of `attributesForTypePublicId`. |
| **Complex relation types** | `GET /complexRelationTypes`, `/{id}`, `/publicId/{publicId}` | `POST` | `PATCH` | `DELETE` | **YES** (`AddComplexRelationTypeRequest`) | none | — |
| **Assignments** (characteristic assignments with min/max and relation direction/restriction, articulation rules, DQ-rule IDs, validation-rule IDs, domain-type IDs, statuses, scope) | `GET /assignments/assetType/{assetTypeId}`, `/asset/{assetId}`, `/forResource`, `/domain/{id}/assetTypes`, `/asset/{id}/{attributeTypes,relationTypes,complexRelationTypes}` | `POST /assignments` | `PATCH /assignments/{id}` | `DELETE` (400 if it is the last unscoped assignment while scoped ones exist, or the asset type has applied traits) | **YES** (`AddAssignmentRequest`); 400 "An assignment with the given ID already exists" | none | No list-all endpoint — iterate per asset type. `defaultStatusId` is now deprecated and ignored: "The first element in the list is used as default status id". `scopeId` is ignored on `PATCH`. Read field `characteristicTypes` is deprecated in favour of `assignedCharacteristicTypeReferences` ([Announcements](https://docs.collibra.com/releases)). |
| **Scopes** | `GET /scopes`, `/{id}`, `/publicId/{publicId}` | `POST` (domainIds, communityIds) | `PATCH` | `DELETE` | **YES** (`AddScopeRequest`) | none | Global scope cannot be migrated by the Migration feature (SNIPPET-ONLY — [Migration export logic](https://productresources.collibra.com/docs/collibra/latest/Content/Settings/Migration/co_migration-export-logic.htm)). |
| **Statuses** | `GET /statuses`, `/{id}`, `/name/{name}` | `POST` | `PATCH` | `DELETE` (400 if in use by assets, derived-relation-type filters or smart check definitions) | **YES** (`AddStatusRequest`) | add/change/delete bulk | — |
| **Roles (resource + global) and permissions** | `GET /roles` (`type`=ALL/GLOBAL/RESOURCE), `/{id}` → `permissionList` | `POST /roles` (`name`, `global`, `description`, `permissions[]`, `disabled`) | `PATCH /roles/{id}` (name, description, `disabled`, `permissions` — "the current permissions are replaced with the given ones") | `DELETE /roles/{id}` | **YES** (`AddRoleRequest`) | none | `global` is create-only. Permission enum now has 169 values (112 in July 2025). Whether system roles can be changed: UNKNOWN. |
| **Responsibilities** | `GET /responsibilities` (`resourceIds`, `ownerIds`, `roleIds`, `includeInherited`, `type`), `/{id}` | `POST` (`roleId`, `ownerId`, `resourceId`, `resourceDiscriminator` Community/Domain/Asset; null resource ⇒ global) | none | `DELETE` | **NO** (`AddResponsibilityRequest`) | add/delete bulk; `PUT /assets/{id}/responsibilities` | Owner is a user or group ID. Use `includeInherited=false` when reading for copy. Also via Import API. |
| **Users** | `GET /users` (`includeDisabled`), `/{id}`, `/current`, `/current/globalPermissions`, `/{id}/effectiveLicenseType`, `/{id}/avatar` | `POST /users` (`userName`, `emailAddress` required; names, `title`, `department`, language, `userGroupIds`, contact details) | `PATCH /{id}` (incl. `enabled`, `username`, `email`); `PATCH /{id}/avatar` | `DELETE /{id}` | **NO** (`AddUserRequest`) | `POST /users/bulk` only | No password, `userSource`, `activated` or e-mail-suppression field. See Users section. |
| **User groups + membership** | `GET /userGroups`, `/{id}`; members via `GET /users?groupId=` | `POST /userGroups` (`name`) | `PATCH` (name) | `DELETE` | **NO** (`AddUserGroupRequest`) | `POST`/`DELETE /userGroups/{id}/users`; `PUT`/`POST`/`DELETE /users/{id}/userGroups` | All users are in system-managed groups **Everyone** and **Users** ([Create a user account](https://docs.collibra.com/platform/admin/collibra-settings/users-and-subscriptions-settings-page/users/create-a-user-account)). |
| **Tags** | `GET /tags`, `/{id}`, `/asset/{assetId}`, `/exists/{name}` | Only implicitly by name: `POST`/`PUT /assets/{id}/tags` | `PATCH /tags/{id}` (name only) | `DELETE /tags/{id}`, `/tags/bulk`; `POST /tags/merge` | **NO** (no create body) | per-asset set; Import API `tags[]` | Tags are name-keyed; UUIDs will differ. Tag `description` is readable but not writable. |
| **Comments** | `GET /comments` (`baseResourceId`, `userId`, `parentId`, `rootComment`, `resolved`), `/{id}` | `POST /comments` (`content`, `commentableResourceId` + `commentableResourceDiscriminator`, `parentId`) | `PATCH` (`content`, `resolved`) | `DELETE` | **NO** (`AddCommentRequest`) | none | Commentable resources: Asset, Domain, Community, Rating. No author/timestamp fields. "replying to a reply will cause an illegal argument exception". Mentions embed user UUIDs. |
| **Attachments / files** | `GET /attachments` (`baseResourceId`, `userId`, …), `/{id}`, **`GET /attachments/{id}/file`** (binary); `GET /files/{id}`, `/files/{id}/info` | `POST /attachments` (multipart: `file`, `fileName`, `resourceId`, `resourceDiscriminator`); `POST /files` | none | `DELETE /attachments/{id}`; `DELETE /files/{id}` | **NO** | none | Attachable resource types now: User, Community, Domain, Asset (the July-2025 spec also listed Role, ValidationRule, Workflow). `DELETE /files/bulk` deprecated. |
| **Mappings** | `GET /mappings`, `/{id}`, by external entity, by mapped resource | `POST /mappings` | `PATCH` (3 forms) | `DELETE` (3 forms); `POST /mappings/removalJobs`, `/mappings/externalSystem/{sys}/removalJobs` | **YES** (`AddMappingRequest`) | add + 3 change bulks | `externalEntityUrl`, `description`, `lastSyncDate`, `syncAction` are deprecated in the spec and "will be removed after an 18-month deprecation period" (announced with 2026.05); from 2026.10 imports no longer update `lastSyncDate` by default ([Announcements](https://docs.collibra.com/releases)). |
| **Issues** | `GET /issues` | `POST /issues` | only `PATCH /issues/{id}/community/{communityId}` (move) | none specific | **NO** (`AddIssueRequest`) | none | Issues are assets; generic asset endpoints apply for edit/delete (inference). |
| **Ratings** | `GET /ratings`, `/{id}` | `POST` (`assetId`, `rating`, `review`) | `PATCH` | `DELETE` | **NO** (`AddRatingRequest`) | none | No user field → recorded for the calling user. |
| **Validation rules (definitions)** | **No endpoint.** Only `validationRuleIds` in assignments; `GET /validation` returns validation results | — | — | — | n/a | `POST /validation/bulk`, `POST /validation/{assetId}` (run validation) | Confirmed absent from the Nov-2026 spec and from the developer-portal API catalogue. |
| **Data quality rules + metrics** | `GET /dataQualityRules`, `/{id}` — all deprecated | `POST` (deprecated) | `PATCH` (deprecated) | `DELETE` (deprecated) | **YES** (`AddDataQualityRuleRequest`) | none | Metrics are embedded (`countOperation`, `attributeTypeId`), no own ID. |
| **Articulation score rules** | Embedded in assignment (`articulationRules[]`) | via `POST/PATCH /assignments` | same | by omission | **UNKNOWN** — `ArticulationRuleRequest.id` is described only as "The ID of the articulation rule" | none | No standalone endpoint. |
| **View permissions** | `GET /viewPermissions`, `/{id}` | `POST` (user or group + community/domain) | none | `DELETE` | **NO** | none | Community/Domain only. |
| **Views (asset-table views, saved filters, hierarchies)** | `GET /outputModule/tableViewConfigs/viewId/{viewId}` (EXPERIMENTAL, "should not be used in any kind of automatic processing"); Search API `GET /search/views`, `/search/views/{viewId}` (search filters, read-only — [search spec](https://productresources.collibra.com/docs/downloads/developer/dgc-search-rest.json)) | **none** | **none** | **none** | n/a | — | No views API in any spec or in the portal catalogue. UI Migration feature handles public / role-shared views (SNIPPET-ONLY — [Export model objects](https://productresources.collibra.com/docs/collibra/latest/Content/Settings/Migration/ta_export-model-objects.htm)). |
| **Diagram views** | none | none (`POST /diagramPictures` only snapshots a diagram) | none | none | n/a | — | UI Migration feature only. |
| **Dashboards** | none | none | none | none | n/a | — | UI Migration feature only. |
| **Navigation / menus** | `GET /navigation/most_viewed`, `/recently_viewed` (statistics only) | none | none | none | n/a | — | — |
| **Activity history / audit** | `GET /activities` (offset paging, max 1000, total not counted) | **none** | **none** | **none** | n/a | — | Read-only. |
| **Workflow definitions** | `GET /workflowDefinitions`, `/{id}`, `/process/{processId}`, `/{id}/xml`, `/{id}/diagram`, form data, `/startEvents` | `POST /workflowDefinitions` (multipart `file`, `fileName`) | `PATCH /{id}`; assignment-rule sub-resources | `DELETE /{id}`, `POST …/removalJobs` | **NO** | removalJobs | See workflow researcher's notes. |
| **Workflow instances / tasks** | `GET /workflowInstances`, `GET /workflowTasks`, … | `POST /workflowInstances`, `/startJobs` | message events; task `completed` / `reassign` | `…/canceled` | NO | start job | In-flight state cannot be recreated. |
| **Application / licence** | `GET /application/info`; new `GET /license/capabilities` | none | none | none | n/a | — | No languages/translations or configuration endpoints. |
| **Jobs** | `GET /jobs`, `/jobs/{id}` (deprecated) | n/a | `POST /jobs/{id}/canceled` (deprecated) | — | n/a | — | Replacement: Job REST API v1 (`/rest/jobs/v1`). See Key question 6. |
| **Reporting** | `GET /reporting/insights/directDownload` | none | none | none | n/a | — | Read-only. |
| **Auth / sessions, SAML** | `GET /auth/sessions/current`, `/heartbeat`; `GET /security/saml` | `POST /auth/sessions`; `POST /security/saml/certificate/{type}` | — | `DELETE /auth/sessions/current`; `DELETE /security/saml/certificate/{type}` | n/a | — | Sessions are not transferable. |

### Inferences
- The metamodel and the community/domain/asset/complex-relation skeleton can be made UUID-identical through Core REST alone. Every leaf object (attribute, relation, responsibility, comment, rating, tag, attachment) gets a new UUID in the target and must be matched by natural key.
- Users and user groups cannot be created with a chosen UUID, so everything that references them needs a source-UUID → target-UUID map keyed by username/e-mail and group name.
- Assignment default status now depends on list order, so the tool must preserve the order of `statusIds`.

### Gaps
- Whether `GET /comments`, `/attachments` or `/ratings` can be listed without a resource filter at scale is not documented.
- Whether system/out-of-the-box roles, statuses or the global scope can be modified or deleted through the API is not documented (see Key question 1).

---

## Spec diff — live November-2026 Core and Import specs versus the July-2025 snapshot

### Takeaway
Nothing was removed from the Core API. It grew from 170 to 188 paths (281 → 303 operations), mostly lookups by `publicId` plus two new operating-model resources (traits, derived relation types). The Import API has the same 16 endpoints, with a new `attributesAction` parameter.

### Cited Findings
All **VERIFIED** by programmatic diff of [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (12 Nov 2026) against the [July-2025 `core.json`](https://github.com/collibra/pypi-python-package-index/blob/main/collibra-core_2.0.0/core.json), and [`dgc-importer-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-importer-rest.json) (26 Oct 2026) against [`import.json`](https://github.com/collibra/pypi-python-package-index/blob/main/collibra-import_2.0.0/import.json).

- **Removed operations: none.**
- **Added operations (22):**
  - `GET …/publicId/{publicId}` for asset types, attribute types, complex relation types, domain types, relation types, scopes, traits, derived relation types.
  - Derived relation types: `GET /derivedRelationTypes`, `GET`/`PATCH`/`DELETE /derivedRelationTypes/{id}`, `POST /derivedRelationTypes` (public preview).
  - Traits: `GET /traits`, `GET`/`PATCH /traits/{id}`; `GET /traitAssignments/trait/{traitId}` and `/trait/publicId/{publicId}`.
  - `GET /assets/{assetId}/relations/{relationTypePublicId}/{relationDirection}` (public preview, pre-production only).
  - `GET /license/capabilities`, `GET /users/current/globalPermissions`, `GET /users/{userId}/effectiveLicenseType`.
- **Newly deprecated operations:** `GET /jobs`, `GET /jobs/{jobId}`, `POST /jobs/{jobId}/canceled`; `PATCH /relations/{id}` and `PATCH /relations/bulk`; `GET /users/current/permissions`; `DELETE /files/bulk`.
- **Request-schema changes:** `typePublicId` accepted alongside `typeId` on assets, domains, attributes, relations; `AddRoleRequest`/`ChangeRoleRequest.disabled`; `AddUserRequest`/`ChangeUserRequest.title` and `.department`; `ChangeAttributeTypeRequest.stringType`; `ChangeAssetTypeRequest.traitIds`; `ChangeCommentRequest.resolved`; comments use `commentableResourceId`/`commentableResourceDiscriminator`; `defaultStatusId` on assignments deprecated and ignored; four mapping properties deprecated; `StartWorkflowInstancesRequest.guestUserId` deprecated.
- **Security schemes:** the live specs declare `basicAuth` and `jwtAuth` (July 2025: `basicAuth` only).
- **Create bodies with `id` — re-confirmed, 16 in total:** `AddAssetRequest`, `AddAssetTypeRequest`, `AddAssignmentRequest`, `AddAttributeTypeRequest`, `AddCommunityRequest`, `AddComplexRelationRequest`, `AddComplexRelationTypeRequest`, `AddDataQualityRuleRequest`, `AddDerivedRelationTypeRequest` (new), `AddDomainRequest`, `AddDomainTypeRequest`, `AddMappingRequest`, `AddRelationTypeRequest`, `AddRoleRequest`, `AddScopeRequest`, `AddStatusRequest`.
- **Create bodies without `id` — re-confirmed:** `AddAttributeRequest`, `AddRelationRequest`, `AddResponsibilityRequest`, `AddUserRequest`, `AddUserGroupRequest`, `AddCommentRequest`, `AddRatingRequest`, `AddIssueRequest`, `AddViewPermissionRequest`; plus tags (no create body), attachments and workflow definitions (multipart without `id`).
- **Import API:** same 16 paths, no schema added or removed; `attributesAction` now sits next to `relationsAction` on the JSON import and synchronization requests.
- **Still absent in November 2026:** any path for views, dashboards, diagram views (other than `/diagramPictures`), validation-rule definitions, translations/languages, configuration, navigation menus.

### Inferences
- The July-2025 snapshot was a reliable basis; no earlier conclusion is reversed by the diff. The main additions a sync tool must now handle are derived relation types and trait assignments on asset types.

### Gaps
- The specs carry no release label, only `info.version` 2.0; I dated them by HTTP `Last-Modified`.

---

## Catalogue of public APIs on developer.collibra.com (December 2026)

### Takeaway
The portal lists 28 REST API references, one GraphQL API reference and four API guides (Import API, Output Module, SCIM, Knowledge Graph). There is still no public API for views, dashboards, diagram views, validation rules, translations or the Migration feature. A public **Edge REST API v1** now exists.

### Cited Findings
**VERIFIED** from the full portal index [`/api/llms.txt`](https://developer.collibra.com/api/llms.txt). Status is as labelled by the portal; where no label is shown I wrote "no label". Base paths are from the specs I downloaded; "not checked" means I did not open that spec.

| API (portal name) | Base path | Status label | Relevance to environment sync |
|---|---|---|---|
| Core REST API (version 2) | `/rest/2.0` | no label (some endpoints deprecated / public preview) | Main CRUD API (matrix above) |
| Import REST API (version 2) | `/rest/2.0/import` | no label | Bulk create/update, synchronization |
| Output Module (part of Core) | `/rest/2.0/outputModule` | no label; actively updated | Bulk read/export |
| Search REST API (version 2) | `/rest/2.0/search` | no label | `POST /search`; `GET /search/views` lists search filters (read-only) |
| Job REST API (version 1) | `/rest/jobs/v1` | no label | Replaces `/rest/2.0/jobs` |
| Knowledge Graph API (GraphQL) | `/graphql/knowledgeGraph/v1` | no label | Read-only queries |
| OAuth 2.0 Authorization REST API (version 1) | `/rest/oauth/v2` | no label | `POST /token` (client credentials) |
| OAuth 2.0 Client Management REST API (version 1) | `/rest/auth/v1` | no label | Register / read / update / delete OAuth clients (JWT auth) |
| SCIM API (guide only, no reference pages) | not checked | no label | IdP-driven user and group provisioning |
| Edge REST API (version 1) | `/rest/edge/v1` | no label | Sites (list/create/get/replace/delete, installer download, versions), connections (CRUD, test), vaults (list), Edge artifacts, driver jars, native libraries |
| Management Console REST API (version 1) | not checked | no label | Backup, Backup Schedule, Restore, Console Export, DGC configuration, licence, SAML, console users |
| Catalog REST API (version 1) | not checked | no label | Job server config, JDBC schema ingestion |
| Catalog Data Classification REST API (versions 1 and 2) | not checked | no label | Classification |
| Catalog Database Registration REST API (version 1) | not checked | no label | Database, metadata, profiling, connections |
| Data Class Management REST API (version 1) / Data Class Import REST API (version 1) | not checked | no label | Data classes, rules, groups |
| Catalog Sampling / Cloud Ingestions / External Profiling Upload / Technical Lineage / Popularity REST APIs (version 1) | not checked | no label | Catalog features |
| Assessments REST API (versions 1 and 2) | not checked | no label | Assessments, templates |
| Protect REST API (version 1) | not checked | no label | Groups, prescriptive paths, maskings |
| Protect Partner REST API | not checked | **beta** | — |
| Data Quality REST API (version 1) | not checked | no label | DQ jobs, rule templates, settings |
| Collibra DQ Classic API | not checked | no label | DQ Classic |
| Data Product REST API (version 1) | not checked | no label | Data contracts |
| Control Tower Management REST API (version 1) / Control Execution REST API (version 1) | not checked | no label | Controls |

- No catalogue entry or spec exists for: views, dashboards, diagram views, validation rules, translations, workflow definitions outside Core, or the Migration feature — [`/api/llms.txt`](https://developer.collibra.com/api/llms.txt) (VERIFIED)
- Core REST reference tags, in full: Trait Assignments, Traits, Activities, Application, Assignments, Scopes, Diagram Pictures, Files, Assets, Attachments, Attributes, Comments, Communities, Complex Relations, Domains, Issues, JDBC Driver, Ratings, Relations, Responsibilities, Tags, Jobs, License, Mappings, Asset Types, Attribute Types, Complex Relation Types, Derived Relation Types, Domain Types, Relation Types, Statuses, Navigation Statistics, Data Quality Rules, Output Module, Reporting, Roles, SAML, Authentication (Sessions), Users, User Groups, Validation, View Permissions, Workflow Definitions, Workflow Instances, Workflow Tasks — [`/api/llms.txt`](https://developer.collibra.com/api/llms.txt) (VERIFIED)
- Edge API description: "Public API for managing data source connections, driver artifacts, edge and connection artifacts, and external secret vaults"; deleting a site "removes the site's record from Edge Management; tear down the Edge cluster itself before deleting" — [`edge-public-api.yaml`](https://productresources.collibra.com/docs/downloads/developer/edge-public-api.yaml) (VERIFIED)

### Inferences
- The Edge REST API is outside my assigned scope but matters to the project's core motivation: Edge sites and connections now have a public read/write API, which may allow Edge configuration to be compared or re-pointed without a backup/restore. This deserves its own check.

### Gaps
- I did not open the specs marked "not checked", so their base paths and any per-endpoint status are unrecorded.
- Whether the Management Console REST API (backup/restore) is callable by customers on SaaS was not checked.

---

## Key question 1 — UUID preservation

### Takeaway
Sixteen Core REST create bodies accept a caller-chosen UUID that must not start with `00000000-0000-0000-`. The Import API can identify a resource by `id`, but what happens when that `id` does not exist is not documented anywhere I read, so id-preserving creation should go through Core REST.

### Cited Findings
- The 16 create bodies with `id` and the 12 resource types without are listed in the spec-diff section — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Wording of the rule: "It should have a format of universally unique identifier (UUID) and should not start with 00000000-0000-0000- which is a reserved prefix" — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json), also rendered on the [Communities reference](https://developer.collibra.com/api/references/data-governance/communities) (VERIFIED)
- Complex relation ids share the asset ID space ("unique within all complex relations and assets") — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Import identifiers: "You must identify each resource by exactly one of the following: `id`… `name`… `externalSystemId` and `externalEntityId`"; identifiers are used "in the identifier resolving stage of the import to: Check if the resources exists. Get the UUIDs of the resources." — [Import commands](https://developer.collibra.com/api/guides/import-api/import-commands) (VERIFIED)
- MERGE: "If the resource does not exist, it is created with all the properties provided in the input." For a new asset "the following fields must be provided… `name`, `type`, `domain`". Neither page says which UUID a resource created from an `id` identifier receives — [Import commands](https://developer.collibra.com/api/guides/import-api/import-commands); [Importing assets](https://developer.collibra.com/api/guides/import-api/import-commands/importing-assets) (VERIFIED)
- The community example only describes creation when identified by name ("If a community with the name Technical Community does not exist, the import API performs an insert operation") — [Importing communities](https://developer.collibra.com/api/guides/import-api/import-commands/importing-communities) (VERIFIED)
- Error `importCommandResourceNotFound` ("No {0} matches the specified criteria") is documented for a missing *dependency* (e.g. the asset type), not for a missing target id — [Troubleshooting](https://developer.collibra.com/api/guides/import-api/troubleshooting) (VERIFIED)
- "UUIDs that start with 00000000 are out-of-the-box resources." — [Find the UUID of a metamodel element](https://docs.collibra.com/platform/admin/troubleshooting/finding-resource-ids/find-the-uuid-of-a-metamodel-element) (VERIFIED)
- Collibra's own guides hard-code such UUIDs for packaged users, groups, relation types, domains and assets (e.g. user `00000000-0000-0000-0000-000000900001`, relation type `00000000-0000-0000-0000-000000007030`, domain `…000000006019`) — [Importing assets](https://developer.collibra.com/api/guides/import-api/import-commands/importing-assets); [Find the UUID of a metamodel element](https://docs.collibra.com/platform/admin/troubleshooting/finding-resource-ids/find-the-uuid-of-a-metamodel-element) (VERIFIED)
- The only documented restrictions on system resources in the Core spec: "system-applied Traits can not be removed", a complex-relation leg property that "cannot be changed on system legs", and every resource carries a read-only `system` flag — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)

### Inferences
- The `00000000-…` UUID space is very likely identical across environments, because Collibra's documentation hard-codes these values in examples meant to run on any environment. No page states it outright.
- A packaged resource missing from the target cannot be recreated with its original UUID, because the prefix is reserved on create.
- Use Core REST `POST /assets` / `/assets/bulk` (and equivalents) when a UUID must be preserved; use the Import API only for resources that already exist in the target or where a new UUID is acceptable — until id-based creation through import is proven by test.

### Gaps
- **UNKNOWN (documented nowhere):** Import API behaviour when the identifier `id` does not exist — create with that UUID, create with a new UUID, or error. Pages read in full: Import commands, Importing assets, Importing communities, Operation identifier validation, Troubleshooting. Needs a sandbox test.
- **UNKNOWN:** whether system (`00000000-…`) roles, statuses, types and the global scope can be modified or deleted via API, and no explicit statement that they are identical in every environment.
- **UNKNOWN:** whether `ArticulationRuleRequest.id` is honoured for new rules.

---

## Key question 2 — Import API and export side (Output Module)

### Takeaway
The Import API handles five command types (community, domain, asset, complex relation, mapping) and by default replaces attributes, relations, tags and responsibilities. It never deletes resources except through synchronization finalization, which is documented in terms of assets. The Output Module is actively maintained and not deprecated.

### Cited Findings
- "By importing, you can create and edit communities, domains, assets, mappings, or complex relations and their characteristics such as attributes, relations, responsibilities, and tags." — [Working with the Import API v2](https://developer.collibra.com/api/guides/import-api) (VERIFIED)
- Operation table: communities, domains, assets, complex relations, mappings = `MERGE`; attributes, relations, tags, and responsibilities for communities, domains and assets = `SET` — [Import commands](https://developer.collibra.com/api/guides/import-api/import-commands) (VERIFIED)
- `SET` on multi-valued properties: "the values provided in the input file are updated and the rest of the existing values are deleted" — [Import commands](https://developer.collibra.com/api/guides/import-api/import-commands) (VERIFIED)
- `relationsAction` and `attributesAction`: `REPLACE` (default) or `ADD_OR_IGNORE` ("only adds new") — [Working with the Import API v2](https://developer.collibra.com/api/guides/import-api); both parameters are in [`dgc-importer-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-importer-rest.json) (VERIFIED)
- Relations: "With the default `relationsAction=REPLACE`, existing relations for the imported asset that are not listed are removed." Tags: "Sets or deletes the asset tags. The operation does not add or update a list of tags." — [Importing assets](https://developer.collibra.com/api/guides/import-api/import-commands/importing-assets) (VERIFIED)
- "The resource roles, users and user groups that define the imported responsibilities must already exist in Collibra." — [Importing assets](https://developer.collibra.com/api/guides/import-api/import-commands/importing-assets) (VERIFIED)
- "The Import API does not support importing nested communities in a single request. Parent communities… must exist" — [Importing communities](https://developer.collibra.com/api/guides/import-api/import-commands/importing-communities) (VERIFIED)
- Consecutive commands with the same identifier are merged; otherwise "the last command in the file can override the results of the previous commands" — [Import commands](https://developer.collibra.com/api/guides/import-api/import-commands) (VERIFIED)
- "The import operation only updates and creates new assets. It does not delete them." Import is idempotent; synchronization stores a hash per asset and "will delete all the assets not present in the last input" — [Differences between import and synchronization](https://developer.collibra.com/api/guides/import-api/differences-between-import-and-synchronization) (VERIFIED)
- Synchronization cycle: assets from the previous cycle start inactive, touched ones become active, and at finalization "all assets that are still inactive are either deleted or have their status changed". The page speaks only of assets. — [About the synchronization component](https://developer.collibra.com/api/guides/import-api/synchronization/about-the-synchronization-component) (VERIFIED)
- "the finalization step doesn't check for failed import commands in the same cycle"; a failed import "may lead to assets being deleted by mistake" — [About the synchronization component](https://developer.collibra.com/api/guides/import-api/synchronization/about-the-synchronization-component) (VERIFIED)
- "No resources are removed on an initial synchronization as there is no previous state" — [Synchronization of existing resources](https://developer.collibra.com/api/guides/import-api/synchronization/synchronization-of-existing-resources) (VERIFIED)
- Finalization strategies `REMOVE_RESOURCES`, `CHANGE_STATUS` (with `missingAssetStatusId`), `IGNORE`; `simulation` "does not apply to synchronization requests" — [`dgc-importer-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-importer-rest.json) (VERIFIED)
- Limits: "Restrict import jobs to a maximum of 50,000 resources… and 500,000 additional characteristics (attributes, relations or tags)"; disable indexing and hyperlinking for large loads; the single-call synchronization endpoint is "only for small payloads under 50,000 resources" — [Working with the Import API v2](https://developer.collibra.com/api/guides/import-api); [About the synchronization component](https://developer.collibra.com/api/guides/import-api/synchronization/about-the-synchronization-component) (VERIFIED)
- Name limits: asset 1–2,000 characters, domain and community 1–255, external system ID 1–36, external entity ID 1–255 — [Operation identifier validation](https://developer.collibra.com/api/guides/import-api/validation/operation-identifier-validation) (VERIFIED)
- "Later this year, the default value of the Import API `continueOnError` parameter changes from `false` to `true`" (announced with 2026.04); the guide still documents `false` as the default — [Announcements](https://docs.collibra.com/releases); [Working with the Import API v2](https://developer.collibra.com/api/guides/import-api) (VERIFIED)
- New `extendedSummary=JSON` option lists every asset and complex relation the job adds or changes — [Working with the Import API v2](https://developer.collibra.com/api/guides/import-api) (VERIFIED)
- Up to 8 concurrent imports; ≤10,000 assets per file advised when concurrent; 512 MB upload cap on cloud — [Concurrent import](https://developer.collibra.com/api/guides/import-api/concurrent-import); [About import](https://productresources.collibra.com/docs/collibra/latest/Content/ImportAndExport/co_about-importing.htm) (SNIPPET-ONLY)
- **Output Module** endpoints: `/rest/2.0/outputModule/export/{format}` (XML, JSON, CSV), `{format}-file` and `{format}-job` (also Excel) — [Endpoints and formats](https://developer.collibra.com/api/guides/output-module/api-endpoints-and-query-formats/endpoints-and-formats) (VERIFIED)
- Changelog runs to July 2026 ("Added BaseRelationType and DerivedRelationType entities"); the only deprecations listed are Relation `startingDate`/`endingDate` (March 2023) and removed references to REST API v1 — [Output Module What's new](https://developer.collibra.com/api/guides/output-module/whats-new) (VERIFIED)
- Paging: `displayStart`, `displayLength` (default -1 = unlimited), `maxCountLimit`; the Console can cap results between 10,000 and 100,000, and a larger `displayLength` then throws an exception; keyset paging by ID with page size ~10,000 is recommended for bulk export — [Page the results](https://developer.collibra.com/api/guides/output-module/the-output-module-query-language/page-the-results) (VERIFIED)
- Graph query limits: root-node limiting is disabled by default (default value 100,000 when enabled); max 1 million nodes per page; query timeout default 480 minutes, max 1,440 — [DGC service configuration options](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/data-governance-center-service-configuration-options) (VERIFIED)
- From 2026.03 that timeout is enforced for Output Module queries — [Announcements](https://docs.collibra.com/releases) (VERIFIED)
- Internal page size of 5,000 and partial results returned with HTTP 200 when a limit is reached — [CSV output format](https://developer.collibra.com/api/guides/output-module/api-endpoints-and-query-formats/csv-output-format) (SNIPPET-ONLY)
- "not intended to replace our existing Output Module API" (2023 Knowledge Graph beta blog) — [Collibra blog](https://www.collibra.com/blog/knowledge-graph-api-beta-simplifying-data-retrieval-with-graphql) (SNIPPET-ONLY)

### Inferences
- Default REPLACE semantics are what a mirror needs, but responsibilities, relations and tags listed for one asset must all be in one command, or later commands will delete what earlier ones set.
- Finalization only knows resources previously imported under the same synchronization ID, and nothing is removed on the first run, so pre-existing target-only resources must be deleted through Core REST.
- Set `continueOnError` explicitly; its default is changing.

### Gaps
- Not stated whether finalization also removes communities, domains, mappings or complex relations; the guide speaks only of assets.
- I did not read the full Output Module entity list, so whether Role, Attachment, Tag or View are queryable is unconfirmed.

---

## Key question 3 — Knowledge Graph GraphQL API

### Takeaway
The Knowledge Graph API is read-only with no mutations, uses offset paging, and rejects any query whose limits could yield more than 100,000 nodes. It cannot write anything.

### Cited Findings
- "As it's a query engine, it only provides read capabilities and no mutations are involved." It can query "most of the Collibra entities, such as assets, communities, domains and types" — [Knowledge Graph common concepts](https://developer.collibra.com/api/guides/knowledge-graph) (VERIFIED)
- "you can retrieve a maximum of 100,000 nodes in a single query"; the count "is calculated before executing the query and is based on limit parameters"; default limit is 10 — [Knowledge Graph limits](https://developer.collibra.com/api/guides/knowledge-graph/limits) (VERIFIED)
- Portal summary: "Retrieve communities, domains, assets, and complex relations through a single GraphQL endpoint"; the full schema is available through introspection — [APIs page](https://developer.collibra.com/api) (VERIFIED)
- Throttling settings exist separately for "GraphQL" and "Knowledge Graph"; both are disabled by default — [DGC service configuration options](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/data-governance-center-service-configuration-options) (VERIFIED)
- Endpoint `/graphql/knowledgeGraph/v1`; root queries take `limit: Int = 10`, `offset: Int = 0`, `order`, `where` — [API endpoint](https://developer.collibra.com/api/guides/knowledge-graph/api-endpoint); [assets query](https://developer.collibra.com/api/graphql/knowledge-graph/queries/assets) (SNIPPET-ONLY; the endpoint is also used in Collibra's own [collibra/chip](https://github.com/collibra/chip) code)
- "The Collibra Knowledge Graph API is now generally available" — [Release 2024.02](https://productresources.collibra.com/docs/collibra/latest/Content/ReleaseNotes/Archive/ref_release-202402.htm) (SNIPPET-ONLY)

### Inferences
- Useful for fast reads of assets with nested attributes and relations, but offset paging and the pre-execution node estimate make full extracts awkward; Core REST cursor paging or Output Module jobs are safer for completeness.

### Gaps
- I did not read the GraphQL object-type reference, so the exact fields available for attributes, relations and types are unrecorded.

---

## Key question 4 — What has no public API or is read-only

### Takeaway
Confirmed against the November-2026 spec and the full API catalogue: views, diagram views, dashboards, navigation/menus, validation-rule definitions, translations and instance configuration have no public CRUD API. Activity history and creation/modification metadata are read-only.

### Cited Findings
- No path for views, dashboards, diagrams (other than `/diagramPictures`), validation rules, translations or configuration in the live Core spec — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- No such API in the developer-portal catalogue either — [`/api/llms.txt`](https://developer.collibra.com/api/llms.txt) (VERIFIED)
- Search filters ("search views") can be listed and read but not written: `GET /search/views`, `GET /search/views/{viewId}` — [`dgc-search-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-search-rest.json) (VERIFIED)
- `GET /outputModule/tableViewConfigs/viewId/{viewId}` is EXPERIMENTAL and "should not be used in any kind of automatic processing" — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- `createdBy`, `createdOn`, `lastModifiedBy`, `lastModifiedOn`, `system` appear on response models and on no `Add…`/`Change…` request schema; `/activities` has only `GET` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Role permissions are writable (`permissions[]` on create; on `PATCH` "the current permissions are replaced with the given ones"), and roles can be `disabled` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Statuses can be created with an `id` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Attachment binaries can be downloaded (`GET /attachments/{id}/file`) and re-uploaded (`POST /attachments`); the copy gets a new id — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Comment create body has no author or timestamp field — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Traits can be renamed but not created or deleted; trait assignments are read-only — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- With OAuth, "the actions performed are attributed to an application-specific system user" — [OAuth Applications settings page](https://docs.collibra.com/platform/admin/collibra-settings/oauth-applications-settings-page) (VERIFIED)
- Views, dashboards, diagram views and search filters move via the UI Migration feature, only if public or shared with a role; the migration user becomes creator and source timestamps are not kept — [Export model objects](https://productresources.collibra.com/docs/collibra/latest/Content/Settings/Migration/ta_export-model-objects.htm); [Migration import logic](https://productresources.collibra.com/docs/collibra/latest/Content/Settings/Migration/co_migration-import-logic.htm) (SNIPPET-ONLY)
- Migration covers the operating model "including roles, workflows, assignments, and views" but not assets, attributes and relations — [Community thread](https://community.collibra.com/forum/product-qa-29/topic/migration-feature-and-assets-3301/) (COMMUNITY, SNIPPET-ONLY)

### Inferences
- Everything the tool writes will show the tool's identity (basic-auth user or the OAuth application's system user) as creator/modifier with the time of the run. Source authorship, timestamps and activity history cannot be reproduced; this is an unavoidable difference from backup/restore.
- Private views, and dashboards not shared with a role, have no supported transfer path other than backup/restore.

### Gaps
- Whether the Migration feature has any public API: none appears in the catalogue; the Migration pages themselves were not re-read in full (owned by another researcher).

---

## Key question 5 — Users

### Takeaway
Users can be created, updated, disabled and deleted via Core REST, but never with a chosen UUID or password. Nothing documents whether REST-created users receive the activation e-mail or how to suppress it.

### Cited Findings
- `POST /users`: `userName`, `emailAddress` required; optional names, `title`, `department`, gender, language, `userGroupIds`, contact details; `licenseType` deprecated. No `id`, password or notification flag. The operation description says only "Adds a new user." — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- `PATCH /users/{id}` can set `enabled`, `username`, `email`; `GET /users` has `includeDisabled`; `DELETE /users/{id}` exists — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Read-only user fields: `activated`, `enabled`, `ldapUser`, `guestUser`, `userSource` (enum INTERNAL, LDAP, SSO) and `userSourceString` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- UI flow: "New user accounts are enabled, but inactive and their password status is Unset. To activate the accounts, new users receive an email to set their password". Administrators can set or reset passwords manually. New users have no global permissions by default — [Create a user account](https://docs.collibra.com/platform/admin/collibra-settings/users-and-subscriptions-settings-page/users/create-a-user-account) (VERIFIED)
- SCIM supports user and group provisioning, deprovisioning and updates from an IdP, authenticated with basic authentication or JWT. If the SAML assertion lacks the full group list, enable "Groups DGC managed", otherwise "Collibra removes the group memberships that are missing from the assertion when users sign in, including memberships that SCIM provisioned" — [SCIM guide](https://developer.collibra.com/api/guides/scim) (VERIFIED)
- OAuth clients can be listed, registered, updated and deleted via `/rest/auth/v1/clients`; the client secret is shown only once at registration — [`iam-client-management.yaml`](https://productresources.collibra.com/docs/downloads/developer/iam-client-management.yaml); [OAuth Applications settings page](https://docs.collibra.com/platform/admin/collibra-settings/oauth-applications-settings-page) (VERIFIED)
- For SSO-provisioned users, activation and password e-mails do not apply; Bearer JWT does not create users — [Choosing your Collibra identity integration](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/security-configuration/single-sign-on-sso/choosing-your-collibra-identity-integration) (SNIPPET-ONLY)
- Roles cannot be assigned through SCIM — [SCIM guide](https://developer.collibra.com/api/guides/scim) (SNIPPET-ONLY; not in the part of the page I read)

### Inferences
- User and group UUIDs will differ between environments unless the target was once seeded from a backup of the source; map by username/e-mail and group name.
- If both environments share an IdP with SCIM or JIT, let the IdP provision users in both and have the tool sync only DGC-managed group membership, responsibilities and `enabled` state.
- Password hashes, sessions and OAuth client secrets are not exposed and cannot be copied; OAuth clients must be re-registered in the target.

### Gaps
- **UNKNOWN (not documented):** whether `POST /users` sends the activation e-mail and whether it can be suppressed. The spec has no flag; only the UI flow is documented. Test on a non-production environment.
- **UNKNOWN:** whether an API-created user is matched to a later SSO login by username/e-mail without duplication.

---

## Key question 6 — Limits, pagination, async patterns, authentication, deprecations

### Takeaway
There is no published, enforced request-rate limit for the Core REST API: throttling for REST v2, GraphQL and Knowledge Graph is disabled by default. Plan for 1,000 items per page with cursor paging, async jobs, and OAuth tokens valid for five minutes. Basic authentication is still documented and no deprecation of it is announced.

### Cited Findings
- Throttling: "By default, the throttling limit is 100 API requests per second." Separate switches exist for REST API 1.0, REST API 2.0, SCIM, GraphQL and Knowledge Graph, each "False (default)… throttling is disabled"; a default-on mode only collects metrics "without actual throttling". The settings require the SUPER role — [DGC service configuration options](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/data-governance-center-service-configuration-options) (VERIFIED)
- Paging cap: "True (default for new environments): The maximum paging limit is set to 1,000 data elements per API call. Once the maximum paging limit has been enabled, it cannot be disabled." — [DGC service configuration options](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/data-governance-center-service-configuration-options) (VERIFIED)
- Spec: "The maximum allowed limit is 1000" on list endpoints. Cursor paging now on `GET /assets`, `/attributes`, `/relations`, `/communities`, `/domains`, `/complexRelations`; `offset` is deprecated there and cannot be combined with `cursor` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- **Jobs:** `GET /jobs`, `GET /jobs/{jobId}` and `POST /jobs/{jobId}/canceled` are still present in the 12 Nov 2026 spec, flagged deprecated with the text "This endpoint will be removed in 2026.06. Please use `GET /rest/jobs/v1/jobs`" (and `…/jobs/:jobId`, `DELETE …/jobs/:jobId`) — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Job REST API v1 (`/rest/jobs/v1`, spec 1.0.0): `GET /jobs`, `GET /jobs/{jobId}`, `DELETE /jobs/{jobId}` ("Soft deletes the Job"); auth basic or JWT — [`job-api.yaml`](https://productresources.collibra.com/docs/downloads/developer/job-api.yaml) (VERIFIED)
- **Authentication:** Core, Import and Job specs declare `basicAuth` and `jwtAuth` (Bearer JWT) — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- The official authentication tutorial still teaches basic authentication (`Authorization: Basic <Base64>`) and links to JWT guides — [Collibra REST API authentication](https://developer.collibra.com/tutorials/collibra-rest-api-authentication) (VERIFIED)
- OAuth: integration applications use the client-credentials flow, user applications use the authorization-code flow (MCP clients); "Using access tokens for your applications does not require a license"; token endpoint `POST /rest/oauth/v2/token` with `client_secret_basic` or `client_secret_post`; "Collibra assigns all scopes to your client" — [OAuth Applications settings page](https://docs.collibra.com/platform/admin/collibra-settings/oauth-applications-settings-page); [`iam-oauth-v2-authorization.yaml`](https://productresources.collibra.com/docs/downloads/developer/iam-oauth-v2-authorization.yaml) (VERIFIED)
- OAuth rate limit: "Collibra issues tokens from a pool of 100 per client. The pool renews at a rate of 30 tokens per minute. Tokens are valid for 5 minutes." Exceeding it returns 429 — [OAuth Applications settings page](https://docs.collibra.com/platform/admin/collibra-settings/oauth-applications-settings-page) (VERIFIED)
- **Announcements page (read in full, entries from 2024 to December 2026):** contains no deprecation of basic authentication, no removal date for REST API v1 and no entry about `/rest/2.0/jobs` — [Announcements](https://docs.collibra.com/releases) (VERIFIED)
- REST Core API v1 is labelled "(deprecated)" in the console settings and still has its own logging and throttling switches — [DGC service configuration options](https://docs.collibra.com/platform/admin/collibra-console/data-governance-center-service-configuration/data-governance-center-service-configuration-options) (VERIFIED)
- Other announced changes relevant to a sync tool — [Announcements](https://docs.collibra.com/releases) (VERIFIED):
  - Mapping properties `externalEntityUrl`, `description`, `lastSyncDate`, `syncAction` removed after an 18-month deprecation period (announced with 2026.05).
  - Import API `continueOnError` default changing from `false` to `true` (announced with 2026.04).
  - Attribute values limited to 1,000,000 characters from 2027.1 (announced with 2026.09).
  - "Metric / Statistics enabled" on numeric and boolean attribute types removed in 2027.1.
  - Output Module query timeout enforced from 2026.03 (default 480 minutes).
  - Log access through Collibra Console reaches end of life.
  - Derived relation types (preview): breaking change to the API filter structure.
  - From January 2027 weekly patches on commercial platforms are mandatory.
- Deprecated in the Core spec: `DELETE` on communities and domains (use `removalJobs`), all `/dataQualityRules` operations, `GET /jdbc`, `GET /reporting/insights/download`, `GET /users/email/{email}`, `GET /users/{id}/licenseType`, `GET /users/current/permissions`, `PATCH /relations`, `DELETE /files/bulk` — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Async pattern: import/sync/finalize, Output Module `*-job`, `removalJobs`, `validation/bulk`, `workflowInstances/startJobs` return a Job with states WAITING, RUNNING, CANCELING, COMPLETED, CANCELED, ERROR — [`dgc-rest.json`](https://productresources.collibra.com/docs/downloads/developer/dgc-rest.json) (VERIFIED)
- Serial requests reportedly unthrottled; parallel calls made the server "too busy" — [Community thread](https://community.collibra.com/conversations/developers/maximum-amount-of-rest-api-call/65cf5f68544e3e9582a72e5a?commentId=65cf6201544e3e9582c2f9c6) (COMMUNITY, SNIPPET-ONLY)

### Inferences
- With throttling off by default, the practical limit is environment capacity. Keep concurrency low, back off on 429/5xx, and ask Collibra Support whether throttling is enabled on the specific environments, since customers cannot see SUPER-role settings.
- Build job polling against Job REST API v1. The v2 job endpoints are documented for removal in 2026.06 yet still ship in the November-2026 spec, so their availability on a given environment must be tested.
- Cache OAuth tokens for their five-minute life; a token per call exhausts the pool of 100.
- Because patches become mandatory weekly from January 2027, source and target will drift less in version, but the tool should check `GET /application/info` on both sides before each run.

### Gaps
- Whether `/rest/2.0/jobs` actually responds on current SaaS environments (documented removal 2026.06, still in the spec) — test needed.
- No source states whether Collibra enables REST v2 throttling on SaaS environments in practice.
- I fetched about 47 URLs for this verification pass, above the ~30 requested; several were unavoidable HTML-to-Markdown re-fetches after redirects.
