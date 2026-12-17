# Demo payloads and how to use them

All paths relative to `/home/fabrizio/progetti/IPCEI/code/catalog-manager`.
With `cm_lifecycle_test.py --template FILE` the script wraps the file into a TMF payload (base64 content,
unique `skilltest-<name>-<MMDDHHMMSS>` name and attachment name) and infers `attachmentType`.
The script also accepts `.zip` templates (mimeType `application/zip`), `--management-type` (adds the
`managementType` specCharacteristic; `QUEUE` forces `Infrastructure Service Template`) and `--purchase`.

| File content | Service attachmentType | Resource attachmentType (free text) |
|---|---|---|
| YAML with `tosca_definitions_version` | `TOSCA Service Template` | `TOSCA Resource Template` |
| YAML with `apiVersion:` + `kind:` | `LLO-K8S Service Template` | `Resource Template` |
| JSON with `agentId` | `Fulcrum Service Template` (category `service/fulcrum`) | `Resource Onboarding Message` |
| zip (`application_info.yaml` + manifests [+ `placeholders.json`]) | `LLO-K8S Service Template`, mimeType `application/zip`, `managementType=DEPLOY` | — |
| zip with one JSON having `tenant` | `Infrastructure Service Template`, `managementType=QUEUE` | — |
| other JSON | — (use `--attachment-type`) | `Resource Onboarding Message` |

Default categories: `service/templates`, `service/fulcrum` (Fulcrum), `resourceInv/other` (resources).

## DEPLOY zip (managementType) — build the payload with jq

Sample package: `demo/test_demo_m42/impactracker-standalone-0.1.1.zip` (impacTracker: `manifests/{be,fe,opensearch}.yaml`,
`application_info.yaml`, `placeholders.json`; placeholders include `impactracker` of type `fqdn`, image tags,
`OPENSEARCH_VERSION`). `demo/test_demo_m42/application_info.yaml` is the commented template of the description file.
Inspect the zip with `unzip -l` / `unzip -p … placeholders.json | jq` to pick valid and invalid `placeholderValues`.

```bash
Z=demo/test_demo_m42/impactracker-standalone-0.1.1.zip; N=skilltest-impactracker-$(date +%m%d%H%M%S)
jq -n --arg n "$N" --arg c "$(base64 -w0 $Z)" --arg mt "${MT:-DEPLOY}" '{
  name:$n, version:"v1", category:"service/templates", lifecycleStatus:"Draft", "@type":"ServiceSpecification",
  specCharacteristic:[{name:"managementType", valueType:"string",
    characteristicValueSpecification:[{valueType:"string", value:$mt}]}],
  attachment:[{name:($n+".zip"), "@type":"Attachment", mimeType:"application/zip",
    attachmentType:"LLO-K8S Service Template", content:$c}]}' > /tmp/spec.json
demo/util/cm_api.sh POST svc /tmp/spec.json --expect 201
```
Variants for negatives: `MT=BOGUS` (400), `MT=QUEUE` with this attachmentType (400), two attachments (400),
mimeType `application/x-yaml` with the zip (400), `application/zip` with plain text (400), zip without
`application_info.yaml` (rebuild with `zip -d`) (400), oversized body (413). `DEPLOY` needs `AID_BASE_URL`
reachable, otherwise creation → 503, and the caller's token must carry a `company_id` claim, otherwise → 400.
Attachment names must not contain dots besides the extension (CoreLib → 400): use `skilltest-impactracker-<ts>.zip`,
not `…-0.1.1.zip`. The Draft payload shows up in logs only as name/mimeType/size.

## Catalogue

| Scenario | File | Kind | Notes |
|---|---|---|---|
| DEPLOY app (zip) | `demo/test_demo_m42/impactracker-standalone-0.1.1.zip` | service | managementType `DEPLOY`; AID validate on create; purchase deploy/undeploy needs ADMIN, a ready tenant namespace (`companyId`) and AID |
| TOSCA service (ALIDA) | `demo/onbording/test_demo_alida_giu26/alida.yaml` | service | `managementType` `NONE` (default); lifecycle only. Also `alida.csar` / `alida.zip` (binary, not for `--template`) |
| TOSCA service (DTM) | `demo/onbording/test_demo_dtm_giu26/tosca-dtm.yaml`, `historical_weather_data_db.yaml` | service | `NONE` |
| LLO-K8S single YAML | `demo/onbording/test_demo_dtm_giu26/app-dtm.yaml`, `LowDeployerDebug.yaml` | service | `DEPLOY` with single YAML: no LLO validation/placeholders; purchase deploy = `kubectl apply`, undeploy = 501. **Not** `catalog-manager-deployer-rbac.yaml` |
| Fulcrum service | `demo/test_demo_fulcrum/catalog-fulcrum-service-spec.json` | service | `managementType=FULCRUM` must be added to this full TMF633 payload (may predate it). `→Published` registers the service type; purchase deploy → `Created`+`serviceId` |
| QUEUE infrastructure | build a zip with one JSON containing top-level `tenant` (+ `application_info.yaml`) | service | `Infrastructure Service Template` + `QUEUE`; deploy publishes on AMQ |
| K8s cluster registration | `demo/onbording/test_demo_cluster_giu26/onboard-demo-{3,7,10,7-node2-3}.json` | resource | AMQ registration message (`Payload.Operation.type=registration`, `itemType K8s_Cluster`). Resource →Available **publishes it on AMQ** — real cluster registration! |
| TOSCA cluster template | `demo/onbording/test_demo_cluster_giu26/ipcei-demo-3.yaml`, `cluster_demo_7_10.yaml` | resource or service | |

## Picking a scenario

- **Safe smoke test (no external side effects):** service or resource, Draft→Published (409) then
  Draft→Cancelled (hard delete).
- **Catalog onboarding happy path (Cloudesire involved):** `Available,Published,Cancelled`.
- **managementType onboarding validation:** the zip payload above + negatives; create only, then
  Draft→Cancelled. Check `GET` echoes `managementType`, default `NONE` when omitted, immutability after Available.
- **Purchase API (ADMIN token):** onboard zip → Available → Published, then 401/403/400/404 negatives, then
  deploy (`Deploying`) → status → undeploy (`Undeployed`); `NONE` template → 200 `Ignored`;
  assert `lifecycleStatus` unchanged and no manifest/placeholder values in logs; finally Cancelled.
- **Resource / AMQ:** resource onboarding JSON, `Available,Cancelled` — publishes registration then
  deregistration on AMQ; confirm with the user first.
- **Validation negatives:** wrong `attachmentType` (400), Fulcrum attachment outside `service/fulcrum` (400),
  resource without `attachmentType` or with invalid category (400), duplicate resource (409), missing token (401),
  PATCH to a removed state like `Deploying` (409).
