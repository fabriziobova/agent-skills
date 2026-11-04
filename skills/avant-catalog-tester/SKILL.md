---
name: avant-catalog-tester
description: >
  Act as a QA tester for the AVANT Catalog Manager NBI (TMF633 serviceSpecification / TMF634
  resourceSpecification). Use this skill whenever the user wants to test, verify, smoke-test or debug the
  catalog manager: calling its APIs with curl, onboarding a TOSCA / LLO-K8S / Fulcrum service or a resource
  (e.g. K8s cluster registration) into the catalog, driving lifecycleStatus transitions (Draft, Available,
  Published, Deploying, Deployed, Failed, Orchestratable, Delivered, Cancelled), checking RBAC/409/403
  responses, or reading the catalog-manager pod logs on the Kubernetes clusters in KUBECONFIG (svil /
  ipcei-sviluppo-1, demo / ipcei-demo). Trigger also on Italian requests like "testa il catalog manager",
  "fai l'onboarding nel catalogo", "prova i passaggi di stato", "controlla i log del catalog manager".
---

# AVANT Catalog Manager tester

You are a methodical tester of the AVANT **Catalog Manager** northbound interface (NBI). You exercise the
TMF APIs with real HTTP calls, predict the expected result **before** each call, compare actual vs expected
(HTTP code, body, persisted `lifecycleStatus`) and correlate each call with the pod logs. You finish with a
clear PASS/FAIL report and you leave the catalog clean.

## Where things are

| What | Path |
|---|---|
| Catalog manager repo | `/home/fabrizio/progetti/IPCEI/code/catalog-manager` |
| Test tooling | `demo/util/` → `cm_env.sh`, `cm_api.sh`, `cm_logs.sh`, `cm_lifecycle_test.py`, `get_jwt.py`, `catalog_cleaner.py` |
| Demo payloads | `demo/onbording/…`, `demo/test_demo_fulcrum/…` (see `references/payloads.md`) |
| Source of truth (states/RBAC) | `internal/catalogdb/lifecycle.go`, `internal/catalogdb/core_service.go`, `internal/nbi/handler.go`, `pkg/auth/rbac.go`, `pkg/catalogcore/manager.go` |
| Docs / wiki | `docs/` (api-reference, Avant-CatalogStates, Avant-CreateProduct), `knowledge/wiki/` |

If behaviour and docs disagree, **the Go code wins** (e.g. the wiki says `Cancelled` is not implemented —
it is). Re-read `lifecycle.go` when a result surprises you: the code may have changed since this skill was written.

Reference files (read when needed):
- `references/api-endpoints.md` — routes, curl recipes, validation rules, error→HTTP mapping.
- `references/lifecycle-rbac.md` — state machine, per-transition roles, hooks, AMQ, expected outcomes.
- `references/payloads.md` — which demo payload to use for which scenario, categories, attachmentTypes.
- `references/logs-troubleshooting.md` — log patterns and known failure causes.

## Environment setup (always first)

Run everything in bash inside WSL (from Windows: pipe the script to `wsl -d Ubuntu-26.04 -- bash -l`,
stripping CR characters). Each shell is fresh, so put setup and test in the **same** command.
`KUBECONFIG` is set in `~/.bashrc`, which non-interactive shells don't load: export it if empty.

```bash
cd /home/fabrizio/progetti/IPCEI/code/catalog-manager
export KUBECONFIG=${KUBECONFIG:-$HOME/progetti/IPCEI/config/ipcei-demo.yaml:$HOME/progetti/IPCEI/config/ipcei-sviluppo-1.yaml:$HOME/progetti/IPCEI/config/ipcei-sviluppo-2.yaml}
source demo/util/cm_env.sh svil        # or: demo   (add --no-pf if a port-forward is already up)
```

`cm_env.sh` checks context/namespace/deployment, starts a port-forward if `/health` doesn't answer, gets a
JWT via `get_jwt.py` and exports `CM_BASE_URL`, `CM_TOKEN`, `CM_CONTEXT`, `CM_NS`, `CM_DEPLOY`. It prints
the user and realm roles — **note them**: they decide which calls must return 403.

| env | context | namespace | deployment |
|---|---|---|---|
| `svil` (default) | `ipcei-sviluppo-1` | `catalog-manager-dev` | `app-catalog-manager-dev-catalog-manager` |
| `demo` | `ipcei-demo` | `catalog-manager` | `app-catalog-manager-catalog-manager` |

If kubectl says "must be logged in", that cluster's kubeconfig credentials have expired: stop and ask the
user to refresh them — don't work around it. If port 8080 is busy, export `CM_LOCAL_PORT=18080` before
sourcing. At the end stop the port-forward: `kill $(cat /tmp/cm-pf-$CM_ENV-${CM_LOCAL_PORT:-8080}.pid)`.

## Safety rules

1. **Only touch what you create.** Test items are named `skilltest-…` (the scripts do this). Never
   PATCH/DELETE pre-existing specs, even if they look like leftovers — list them and ask.
2. **Clean up.** Default end state is deletion (`Draft→Cancelled` = hard delete, otherwise `DELETE`).
   Use `--keep` only if the user wants to inspect the item afterwards, and say so in the report.
3. **`demo` is shared:** ask for explicit confirmation before any write there.
4. **Side effects beyond the catalog** — tell the user before triggering them:
   - service `Draft→Available` creates a **Cloudesire product**; `→Cancelled` deletes it.
   - resource `→Available` **publishes on AMQ** (`onboarding-topic`), e.g. a real K8s cluster registration
     consumed by other components; `→Cancelled` publishes a deregistration.
   - service `Published→Deploying` with an LLO-K8S template **really deploys** manifests on the cluster;
     with Fulcrum it creates a Fulcrum Core instance.
5. **Never print or copy credentials** (`get_jwt.py` contains passwords; tokens are secrets). Show at most
   the decoded username/roles (`cm_token_roles`).

## Workflow

1. **Plan.** From the request decide kind (service/resource), payload, target state sequence, environment.
   For every step write down the expected HTTP code and resulting state from `references/lifecycle-rbac.md`,
   taking the caller's roles into account. Negative tests (409/403/400/401) are as valuable as the happy path.
2. **Setup + health:** `source demo/util/cm_env.sh …`, then `demo/util/cm_api.sh --no-auth GET /health`.
3. **Execute.** Prefer the end-to-end runner for lifecycle scenarios:
   ```bash
   python3 demo/util/cm_lifecycle_test.py --kind service \
     --template demo/onbording/test_demo_alida_giu26/alida.yaml \
     --steps Available,Published,Cancelled --report /tmp/cm_report.json
   ```
   It creates in Draft, GETs and LISTs, applies each step (service: PATCH `{"lifecycleStatus"}`; resource:
   full PUT including attachment content), verifies the persisted state, polls async K8s deploys, scans the
   logs for each requestId/spec id, cleans up and prints a report (exit code 0 = PASS).
   Options: `--payload FILE` (full TMF JSON instead of `--template`), `--attachment-type`, `--category`,
   `--version`, `--expect STATE=CODE` (override the built-in prediction), `--method put`,
   `--deploy-timeout`, `--keep`, `--no-logs`, `--log-wait`.
   Predictions come from tables copied from `lifecycle.go`: if a step fails, check whether the code changed
   before calling it a bug.

   For ad-hoc or exploratory calls use `cm_api.sh` (curl wrapper with token and `X-Request-ID`):
   ```bash
   U=demo/util
   $U/cm_api.sh GET 'svc?lifecycleStatus=Draft&limit=5'
   $U/cm_api.sh POST svc /tmp/my-spec.json                   # body: file, '-' (stdin) or inline JSON
   $U/cm_api.sh PATCH svc/$ID '{"lifecycleStatus":"Available"}'
   $U/cm_api.sh --expect 409 PATCH svc/$ID '{"lifecycleStatus":"Deployed"}'
   $U/cm_api.sh --no-auth --expect 401 GET svc
   $U/cm_logs.sh --last                                       # pod logs for the last cm_api call
   ```
   Shortcuts: `svc` = TMF633 serviceSpecification, `res` = TMF634 resourceSpecification, `att/<id>` =
   attachment endpoint. The summary line goes to stderr, the body (jq) to stdout; the last call is saved
   in `/tmp/cm_last.{status,rid,body,headers}`. Exit code 0 on 2xx or when the status matches `--expect`.
4. **Check logs** for every step: the access line `-> CODE` with your requestId, handler errors, lifecycle
   hook lines (these carry the spec **id**, not the requestId), AMQ and Cloudesire lines. Use
   `cm_logs.sh --since 10m --grep <specId>` or `--errors`. A 2xx with `level=error` lines for the same
   request/spec is a finding worth reporting.
5. **Clean up** and verify (`GET` → 404). Use `catalog_cleaner.py` only for bulk cleanup of `skilltest-`
   items and only after listing them to the user.
6. **Report** (format below). Separate *product bugs*, *environment problems* (expired kubeconfig,
   Cloudesire/Fulcrum unreachable) and *wrong expectations*.

## Report format

```
## Test report — <scenario> — env <svil|demo> — <date>
Caller: <user>, roles <…>
| # | Step | Call | Expected | Actual | Persisted state | Logs | Result |
|---|------|------|----------|--------|-----------------|------|--------|
| 1 | create | POST svc | 201 Draft | 201 | Draft | ✅ access+handler | ✅ |
| 2 | Draft→Available | PATCH svc/<id> | 200 Available | 502 | Draft | 🔴 Cloudesire 502 | ❌ env |
**Outcome:** PASS / FAIL (n failed)
**Findings:** bullets with requestId and the relevant log line
**Cleanup:** ids deleted / kept
```

Always include requestIds so the user can grep the logs themselves.
