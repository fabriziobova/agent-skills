# Catalog Manager NBI — endpoints, curl recipes, validation

Source: `internal/nbi/router.go`, `internal/nbi/handler.go`, `pkg/catalogcore/manager.go`, `pkg/auth/rbac.go`.
Base URL after `source demo/util/cm_env.sh <env>`: `$CM_BASE_URL` (port-forward, default `http://localhost:8080`).

## Routes

| Method | Path | Permission (RBAC) | Notes |
|---|---|---|---|
| POST | `/tmf-api/serviceCatalogManagement/v4/serviceSpecification` | `service:create` | 201 + `Location` |
| GET | `…/serviceSpecification` | `service:list` | filters below |
| GET | `…/serviceSpecification/{id}` | `service:read` | |
| PUT | `…/serviceSpecification/{id}` | `service:update` | full replace + lifecycle |
| PATCH | `…/serviceSpecification/{id}` | `service:update` | merge; `category`/`version` ignored (warning log) |
| DELETE | `…/serviceSpecification/{id}` | `service:delete` | |
| POST | `/tmf-api/resourceCatalogManagement/v4/resourceSpecification` | `resource:create` | 201; duplicate → 409 |
| GET | `…/resourceSpecification[/{id}]` | `resource:list` / `resource:read` | |
| PUT, PATCH | `…/resourceSpecification/{id}` | `resource:update` | **same handler** (full update) |
| DELETE | `…/resourceSpecification/{id}` | `resource:delete` | |
| POST | `/catalog-api/serviceSpecification/{id}/attachment` | `service:update` | multipart, form field `file` |
| GET | `/catalog-api/serviceSpecification/{id}/attachment` | `service:read` | downloads the attachment |
| POST | `/catalog-api/cache/clear[?scope=all\|cloudesire\|cloudesire-company]` | role ONBOARDER | |
| POST | `/catalog-api/purchase/deploy` | `service:purchase` (**ADMIN only**) | post-purchase action by `managementType`, called by C3OPMKP |
| POST | `/catalog-api/purchase/undeploy` | `service:purchase` | |
| GET | `/catalog-api/purchase/status?externalId=&userName=&companyId=` | `service:purchase` | LLO status (DEPLOY only) |
| GET | `/health`, `/status`, `/api-docs`, `/openapi.yaml`, `/swagger-ui`, `/` | none | |

### RBAC by permission (`pkg/auth/rbac.go`)

| Permission | Roles |
|---|---|
| service create / read / list / delete | ONBOARDER, VENDOR |
| service update | ADMIN, ONBOARDER, VENDOR (USER has no lifecycle permission) |
| service:purchase | ADMIN |
| resource:* | ONBOARDER, VENDOR |

No/invalid token → 401. Valid token without role → 403 `{"error":"Insufficient permissions"}`.
On top of `service:update`, each **service** state transition has its own role check (see `lifecycle-rbac.md`).

### List filters (both TMF633 and TMF634)

`name`, `category`, `lifecycleStatus` (repeatable → OR), `version`, `relatedPartyName`,
`productVisibility` (repeatable, matches specCharacteristic), `limit`, `offset`, `lastFileName`.
Observed on svil: `limit=2` still returned 10 items — verify paging before relying on it (possible finding).

## Request ID

Send `X-Request-ID: <id>`; the server logs it on every handler line (`requestId=…`) and echoes it in the
response. `cm_api.sh` generates `skilltest-<epoch>-<rand>` (override with `--rid`).

## curl recipes

`cm_api.sh` wraps these; use raw curl when you need something it doesn't do (e.g. multipart).

```bash
H=(-H "Authorization: Bearer $CM_TOKEN" -H "Content-Type: application/json" -H "X-Request-ID: skilltest-$(date +%s)")
SVC=$CM_BASE_URL/tmf-api/serviceCatalogManagement/v4/serviceSpecification
RES=$CM_BASE_URL/tmf-api/resourceCatalogManagement/v4/resourceSpecification

curl -s "${H[@]}" "$SVC?lifecycleStatus=Draft&name=skilltest-alida" | jq '.[] | {id,name,lifecycleStatus}'
curl -s -w '\nHTTP %{http_code}\n' "${H[@]}" -X POST "$SVC" -d @/tmp/spec.json
curl -s -w '\nHTTP %{http_code}\n' "${H[@]}" -X PATCH "$SVC/$ID" -d '{"lifecycleStatus":"Available"}'
curl -s -o /dev/null -w '%{http_code}\n' "${H[@]}" -X DELETE "$SVC/$ID"
# attachment upload (multipart: drop the JSON content-type)
curl -s -H "Authorization: Bearer $CM_TOKEN" -F file=@alida.yaml "$CM_BASE_URL/catalog-api/serviceSpecification/$ID/attachment"
```

Building a minimal service payload from a template file:

```bash
jq -n --arg c "$(base64 -w0 alida.yaml)" '{
  name:"skilltest-alida", version:"v1", category:"service/templates", lifecycleStatus:"Draft",
  "@type":"ServiceSpecification",
  attachment:[{name:"skilltest-alida.yaml", "@type":"Attachment", mimeType:"application/x-yaml",
               attachmentType:"TOSCA Service Template", content:$c}]}' > /tmp/spec.json
```

## IDs

`id` = base64 RawURL of `<type>__<category-dir>__<version>__<filename-without-ext>`, e.g.
`c2VydmljZV9fdGVtcGxhdGVzX192MV9fYWxpZGE` → `service__templates__v1__alida`. Decode with
`echo "$ID==" | tr '_-' '/+' | base64 -d`. The filename comes from the **attachment name**, so two specs
with the same attachment name/category/version collide (→ 409 or overwrite). Make names unique in tests.

## Validation rules

**TMF633 service create** (spec `managementtype-onboarding-purchase`, R1–R3; code `internal/catalogdb/
management_type.go`, `attachment_validation.go`, `application_info.go`)
- `specCharacteristic` `managementType` (string value) ∈ `NONE|QUEUE|DEPLOY|EXTERNAL_SERVICE|FULCRUM`
  (uppercase); missing → stored as `NONE`; other value → 400. Immutable outside Draft (TMF error on change).
  Shape: `{"name":"managementType","valueType":"string","characteristicValueSpecification":[{"valueType":"string","value":"DEPLOY"}]}`.
- **exactly one** attachment (0 or ≥2 → 400); `attachmentType` ∈ {`TOSCA Service Template`,
  `LLO-K8S Service Template`, `Fulcrum Service Template`, `Infrastructure Service Template`} else 400.
- coherence: `QUEUE` ⇔ `Infrastructure Service Template` (either alone → 400).
- `mimeType` must match the bytes: zip mimeType (`application/zip`) without `PK` magic → 400; YAML mimeType
  with a zip → 400. The zip is stored unchanged. Body > `MAX_JSON_BODY_BYTES` (10 MB) → 413.
- `DEPLOY`/`QUEUE` + zip: `application_info.yaml` (name = `APPLICATION_INFO_FILENAME`) must be at the zip root and
  conformant, else 400 with details (no template created). Zip-slip (`../`, absolute), nested archives or
  over-limit extraction → 400. `DEPLOY` + zip additionally goes to aid-transformer `POST /v1/validate`:
  KO/422 → 400 with diagnostics, unreachable/503 (or `AID_BASE_URL` unset) → 503; warnings only in log.
  `NONE`/`QUEUE` or single YAML → no LLO validation. `NONE` accepts a TOSCA YAML as before.
- Draft→Available creates the product on C3OPMKP incl. `placeholders.json` (if present) and `managementType`.
- Fulcrum attachment requires category `service/fulcrum` (or `service/fulcrum/*`) → else 400.
- category is `service/<dir>` (e.g. `service/templates`, `service/csar`, `service/other`, `service/fulcrum`);
  the `service/` prefix is stripped for storage.
- attachment content read from `content` (base64) → `data` → `url`.

**TMF634 resource create** (`pkg/catalogcore/manager.go`)
- `@type` = `ResourceSpecification`, `name`, valid category:
  `resourceInv/{templates,csar,other}`, `component/{types,profiles,artifacts,other}`, `resourceCat/{templates,csar,other}`.
- `version` mandatory if versioning enabled; `latest` forbidden on create.
- ≥1 attachment; each needs `name`, **non-empty `attachmentType`** (any string), valid `mimeType`,
  `@type: Attachment`, and `content`/`data` or `url`.
- `lifecycleStatus` defaults to `Draft`.

## Error → HTTP mapping (`sendTMF633ErrorStatus` / `sendTMF634ErrorStatus`)

Based on substrings of the internal error message:

| contains | HTTP |
|---|---|
| `not found` | 404 |
| `403 Forbidden` | 403 |
| `409 Conflict` | 409 |
| `502 Bad Gateway` | 502 |
| validation errors (`400 Bad Request…`) | 400 |
| anything else | 500 |

Error body: `{"code":"…","reason":"…","details":"…","statusCode":N}`. A 500 whose `details` reads like a
404/409 is a mapping bug worth reporting (case-sensitive substring matching).

## Purchase API (post-purchase, called by C3OPMKP; ADMIN token)

Spec R5–R9, code `internal/nbi/handler_purchase.go`, `internal/catalogdb/{purchase_service,deploy_action,queue_action,fulcrum_action}.go`.
Base: `$CM_BASE_URL/catalog-api/purchase/{deploy|undeploy}` (POST JSON) and `/status` (GET query
`externalId`, `userName`, `companyId`). Body:
`{"externalId":"<template id>","userName":"…","companyId":"…","placeholderValues":{…},"retry":false,"serviceId":"…"}`
(`serviceId` only for FULCRUM undeploy). Response 200 `{appName, managementType, status[, serviceId]}`;
`status` is never persisted, the template `lifecycleStatus` never changes, requests are not deduplicated.
Check order: 401 → 403 (no ADMIN) → 400 (missing `externalId`/`userName`/`companyId`) → 404 (template) → action.

| managementType | deploy | undeploy | status |
|---|---|---|---|
| `NONE`, `EXTERNAL_SERVICE` | 200 `Ignored` | 200 `Ignored` | 200 `Ignored` |
| `DEPLOY` + zip | appName = `userName-companyId-templateName` (DNS-1123 normalized); `placeholderValues` validated by `placeholders.json` type (bad type / YAML-breaking chars / missing or invalid `fqdn` → 400); AID `POST /v1/transform` (`fmid`=`namespace`=companyId); `kubectl apply` in namespace companyId → 200 `Deploying`. `retry:true` repeats transform+apply, no delete | `kubectl delete deploymentmapper <appName>` → 200 `Undeployed` | LLO status API (`LLO_STATUS_BASE_URL`): `Deployed`/`Failed`/… (503 if not configured) |
| `DEPLOY` + single YAML | `kubectl apply`, no validation/placeholders → `Deploying` | 501 | as above |
| `QUEUE` | publish the zip's single JSON (not `placeholders.json`) on `AMQ_TOPIC` with `tenant`=companyId → 200 `Published`; zero/many JSON or no top-level `tenant` → 422; AMQ off/failing → error | — | — |
| `FULCRUM` | participant + service-group resolved from companyId (cached), `CreateService` with the `propertySchema` `default`s (placeholders ignored) → 200 `Created` + `serviceId` | `serviceId` required (else 400) → `DeleteService` → 200 `Deleted` | 501 |

Error → HTTP (prefix of the internal error): `400`, `404`, `422`, `501`, `503`, anything else → **502**.
Typical: AID rejects the package → 422; AID/K8s/Fulcrum/LLO not configured or AID down → 503; tenant
namespace missing or without nodes (`K8S_TENANT_NODE_LABEL`) → 422; `kubectl`/Fulcrum failure → 502.
Manifests, placeholder values and attachment `content` must **never** appear in logs (R6.AC11, R1.AC14):
grep the logs for a known placeholder value and a base64 prefix; any hit is a security finding.

`cm_api.sh` shortcuts don't cover purchase — use absolute paths:
`demo/util/cm_api.sh POST /catalog-api/purchase/deploy /tmp/dep.json` (file with the body above;
`--expect 403|400|404|…` for negatives). deploy has real side effects (kubectl apply / AMQ publish /
Fulcrum service): ask first and always undeploy afterwards.
