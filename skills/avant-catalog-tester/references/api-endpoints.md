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
| GET | `/health`, `/status`, `/api-docs`, `/openapi.yaml`, `/swagger-ui`, `/` | none | |

### RBAC by permission (`pkg/auth/rbac.go`)

| Permission | Roles |
|---|---|
| service create / read / list / delete | ONBOARDER, VENDOR |
| service update | USER, ADMIN, ONBOARDER, VENDOR |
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

**TMF633 service create**
- each attachment `attachmentType` ∈ {`TOSCA Service Template`, `LLO-K8S Service Template`,
  `Fulcrum Service Template`} → else 400 `INVALID_ATTACHMENT_TYPE`.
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
