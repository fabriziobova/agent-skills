# Catalog Manager logs and troubleshooting

## Reading logs

```bash
demo/util/cm_logs.sh --last                      # lines with the requestId of the last cm_api.sh call
demo/util/cm_logs.sh --rid skilltest-1793810839-1129
demo/util/cm_logs.sh --since 10m --grep <specId> --grep '\[lifecycle'   # --grep is repeatable (OR)
demo/util/cm_logs.sh --since 30m --errors        # level=error|warning|fatal|panic only
demo/util/cm_logs.sh --follow --grep '\[k8s\]'   # live, e.g. during async deploy
demo/util/cm_logs.sh --previous --tail 200       # previous container after a restart/crash
```

Equivalent raw command: `kubectl --context $CM_CONTEXT -n $CM_NS logs deploy/$CM_DEPLOY --since=10m`.
Pod health: `kubectl --context $CM_CONTEXT -n $CM_NS get pods -l app.kubernetes.io/name=catalog-manager`
(or `get pods | grep catalog-manager`); look at RESTARTS and `describe pod` events.

Format is logrus text: `time=… level=info msg="…" remoteAddr=… requestId=… roles="[…]" user=…`
(`LOG_LEVEL=debug` on svil).

## Patterns

| Pattern | Meaning | Correlate by |
|---|---|---|
| `📨 METHOD /path from …` / `📤 METHOD /path -> CODE (dur)` | access in/out | requestId |
| `📨 Received TMF633 CREATE…`, `✅ Send response TMF633 …` | handler | requestId |
| `❌ TMF63x <OP> failed: …` | handler error with root cause | requestId |
| `🔑 [lifecycle] caller roles: […]` | roles used for transition RBAC | time |
| `🚫 [lifecycle] transition … rejected by RBAC` | per-transition 403 | spec id |
| `🗑️  [lifecycle] Draft→Cancelled: hard-deleting …` | hard delete | spec id |
| `🔔 [lifecycle] …` | hooks (Cloudesire create/delete product, Fulcrum service type) | spec id |
| `❌ Purchase action failed for template "<id>": …` | purchase deploy/undeploy/status error (error text starts with the HTTP code) | requestId |
| `placeholders` / AID `validate`/`transform` lines, `kubectl apply`/`delete` lines | DEPLOY action steps | requestId, appName |
| `🚫 AMQ …`, `📤 … published` | TMF634 events and the `QUEUE` purchase message (same `AMQ_TOPIC`) | spec id / requestId |
| `📊 AMQ Publishing decision: true\|false`, `📤 Resource attachment content published…`, `🚫 AMQ publishing skipped…` | TMF634 AMQ | spec id |
| attachment content / manifest / placeholder values in any line | **leak** (R1.AC14, R6.AC11) — report as security finding | grep |
| `Passed http: panic serving …` | informational wording, **not** a real panic | requestId |

Hook lines usually have **no requestId**: search by spec id and time window. When several testers use
the same environment, filter strictly on your ids.

## Known problems

| Symptom | Likely cause | Action |
|---|---|---|
| kubectl `You must be logged in to the server` | kubeconfig credentials expired for that cluster (seen on `ipcei-demo`, `ipcei-sviluppo-2`) | ask the user to refresh the kubeconfig; don't test that env |
| `contesto '…' non presente nel KUBECONFIG` | KUBECONFIG not exported (non-interactive shell) | export it (see SKILL.md) |
| `/health` unreachable | port-forward died / port busy | `CM_LOCAL_PORT=18080`, re-source `cm_env.sh`, check `/tmp/cm-pf-<env>.log` |
| 401 on every call | token expired (short TTL) | re-`source cm_env.sh --no-pf` |
| 403 `Insufficient permissions` | endpoint RBAC (role missing in token) | check `cm_token_roles` |
| 403 on any purchase call | token lacks ADMIN (`service:purchase`) | expected for VENDOR/ONBOARDER/USER; ask for an ADMIN token |
| 409 on PATCH to Deploying/Delivered/Deployed/Failed/Orchestratable | states removed from the template lifecycle | expected |
| 409 `transition … not allowed` | illegal transition | expected if the graph forbids it |
| 502/500 on Draft→Available (service) | Cloudesire (`CLOUDESIRE_*`) unreachable or rejecting | environment issue; quote the 🔔/❌ Cloudesire log line |
| 503 on create of DEPLOY zip / purchase deploy | `AID_BASE_URL` unset or aid-transformer down | environment issue (check `AID_BASE_URL`, `AID_TIMEOUT`) |
| 400 `the company_id of the caller is required to validate the package` on create of DEPLOY zip | caller's JWT has no `company_id` claim (sent to AID as `FMID`) | test-account problem: use a user whose token carries `company_id` (decode claims, never print the token) |
| 400 `filename NOT VALID - contains '.' besides the extension` (CoreLib) | attachment name like `app-0.1.1.zip` | payload problem: no dots in the stem (the runner replaces them with `-`) |
| 503 `Kubernetes deploy is not enabled` / `LLO status API is not configured` / `Fulcrum Core client is not configured` | `K8S_ENABLED` off, `LLO_STATUS_BASE_URL` / `FULCRUM_CORE_*` missing | environment issue |
| 422 `tenant not ready` | namespace `companyId` missing or without nodes (`K8S_TENANT_NODE_LABEL`) | use a real tenant/company id |
| 422 on QUEUE deploy | zip has zero/many JSON or no top-level `tenant` | payload problem |
| 502 `kubectl apply/delete failed` | RBAC of the catalog-manager service account on the tenant namespace or bad manifest | quote the log line |
| 501 on undeploy of single YAML / FULCRUM status | not implemented by design | expected |
| `AMQ publishing skipped … attachment content is empty` | resource PUT without attachment content | send full payload on PUT |
| 400 `'attachment[0].attachmentType' is mandatory` | TMF634 needs a non-empty attachmentType | set one |
| 500 whose details say "not found" | error→status mapping is case-sensitive | report as bug |
| Name/attachment collision 409 | same `type__category__version__filename` id | use unique attachment names |

Check env config of the pod when in doubt (don't print secrets):
`kubectl --context $CM_CONTEXT -n $CM_NS get deploy $CM_DEPLOY -o json | jq -r '.spec.template.spec.containers[0].env[] | select(.value) | "\(.name)=\(.value)"' | grep -Ev 'PASS|SECRET|TOKEN|KEY'`
(useful: `AUTH_ENABLED`, `AMQ_ENABLED`, `AMQ_TOPIC`, `K8S_ENABLED`, `K8S_TENANT_NODE_LABEL`, `AID_BASE_URL`, `AID_TIMEOUT`, `LLO_STATUS_BASE_URL`, `MAX_JSON_BODY_BYTES`, `APPLICATION_INFO_FILENAME`, `LIFECYCLE_CONFIG_PATH`, `LOG_LEVEL`, `VALIDATION_LEVEL`, `CLOUDESIRE_*` URLs, `FULCRUM_CORE_BASE_URL`).
