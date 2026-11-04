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
| `🔔 [lifecycle] …` | hooks (Cloudesire create/delete, cleanup) | spec id |
| `🧭 [lifecycle router] … redirected`, `lifecycle_router_audit` | Deploying routing (TOSCA→Orchestratable…) | spec id |
| `🚀 [k8s] Async deploy started`, `✅ [k8s] Deploy SUCCEEDED`, `❌ [k8s] Deploy FAILED` | LLO-K8S deploy | spec id |
| `📊 AMQ Publishing decision: true\|false`, `📤 Resource attachment content published…`, `🚫 AMQ publishing skipped…` | TMF634 AMQ | spec id |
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
| 403 on Published→Deploying/Delivered | caller lacks USER | expected for VENDOR/ONBOARDER-only users |
| 409 `transition … not allowed` | illegal transition | expected if the graph forbids it |
| 502/500 on Draft→Available (service) | Cloudesire (`CLOUDESIRE_*`) unreachable or rejecting | environment issue; quote the 🔔/❌ Cloudesire log line |
| Fulcrum Deploying fails | `FULCRUM_CORE_BASE_URL` misconfigured (svil shows port `80081`) | environment issue |
| `AMQ publishing skipped … attachment content is empty` | resource PUT without attachment content | send full payload on PUT |
| 400 `'attachment[0].attachmentType' is mandatory` | TMF634 needs a non-empty attachmentType | set one |
| 500 whose details say "not found" | error→status mapping is case-sensitive | report as bug |
| Name/attachment collision 409 | same `type__category__version__filename` id | use unique attachment names |

Check env config of the pod when in doubt (don't print secrets):
`kubectl --context $CM_CONTEXT -n $CM_NS get deploy $CM_DEPLOY -o json | jq -r '.spec.template.spec.containers[0].env[] | select(.value) | "\(.name)=\(.value)"' | grep -Ev 'PASS|SECRET|TOKEN|KEY'`
(useful: `AUTH_ENABLED`, `AMQ_ENABLED`, `AMQ_TOPIC`, `K8S_ENABLED`, `LOG_LEVEL`, `VALIDATION_LEVEL`, `CLOUDESIRE_*` URLs, `FULCRUM_CORE_BASE_URL`).
