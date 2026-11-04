# Demo payloads and how to use them

All paths relative to `/home/fabrizio/progetti/IPCEI/code/catalog-manager`.
With `cm_lifecycle_test.py --template FILE` the script wraps the file into a TMF payload (base64 content,
unique `skilltest-<name>-<MMDDHHMMSS>` name and attachment name) and infers `attachmentType`:

| File content | Service attachmentType | Resource attachmentType (free text) |
|---|---|---|
| YAML with `tosca_definitions_version` | `TOSCA Service Template` | `TOSCA Resource Template` |
| YAML with `apiVersion:` + `kind:` | `LLO-K8S Service Template` | `Resource Template` |
| JSON with `agentId` | `Fulcrum Service Template` (category `service/fulcrum`) | `Resource Onboarding Message` |
| other JSON | — (use `--attachment-type`) | `Resource Onboarding Message` |

Default categories: `service/templates`, `service/fulcrum` (Fulcrum), `resourceInv/other` (resources).
Override with `--attachment-type` / `--category`. Use `--payload FILE` to send a full TMF JSON as-is
(name still made unique).

## Catalogue

| Scenario | File | Kind | Notes |
|---|---|---|---|
| TOSCA service (ALIDA) | `demo/onbording/test_demo_alida_giu26/alida.yaml` | service | Deploying → **Orchestratable**. Also `alida.csar` / `alida.zip` (binary, not for `--template`) |
| TOSCA service (DTM) | `demo/onbording/test_demo_dtm_giu26/tosca-dtm.yaml`, `historical_weather_data_db.yaml` | service | |
| LLO-K8S service | `demo/onbording/test_demo_dtm_giu26/app-dtm.yaml`, `LowDeployerDebug.yaml` | service | `DeploymentMapper` (`deployment-mapper.it.eng/v1alpha1`). Deploying → real async K8s apply → Deployed/Failed. **Not** `catalog-manager-deployer-rbac.yaml` (ClusterRole, not a payload) |
| Fulcrum service | `demo/test_demo_fulcrum/catalog-fulcrum-service-spec.json` | service | full TMF633 payload → use `--payload`. Has productVisibility/productId/productType/marketplaceCategory characteristics |
| K8s cluster registration | `demo/onbording/test_demo_cluster_giu26/onboard-demo-{3,7,10,7-node2-3}.json` | resource | AMQ registration message (`Payload.Operation.type=registration`, `itemType K8s_Cluster`). Resource →Available **publishes it on AMQ** — real cluster registration! |
| TOSCA cluster template | `demo/onbording/test_demo_cluster_giu26/ipcei-demo-3.yaml`, `cluster_demo_7_10.yaml` | resource or service | |

## Picking a scenario

- **Safe smoke test (no external side effects):** service or resource, `--steps Published,Cancelled`
  (Draft→Published = 409, then Draft→Cancelled = hard delete).
- **Catalog onboarding happy path (Cloudesire involved):** service TOSCA,
  `--steps Available,Published,Cancelled`.
- **Orchestration routing:** service TOSCA, `--steps Available,Published,Deploying,Cancelled` — Deploying
  needs the USER role (403 otherwise); with USER it ends in Orchestratable.
- **K8s deploy:** service LLO-K8S, `--steps Available,Published,Deploying` — needs USER, really deploys,
  ask first; `--deploy-timeout` for slow clusters; then `Cancelled` from Deployed removes the manifests.
- **Resource / AMQ:** resource onboarding JSON, `--steps Available,Cancelled` — publishes registration
  then deregistration on AMQ; confirm with the user first.
- **Validation negatives (with `cm_api.sh`):** wrong `attachmentType` (400), Fulcrum attachment outside
  `service/fulcrum` (400), resource without `attachmentType` or with invalid category (400), duplicate
  resource (409), missing token (401).
