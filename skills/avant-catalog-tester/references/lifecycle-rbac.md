# Lifecycle state machine, RBAC and side effects

Source of truth: `internal/catalogdb/lifecycle_default.json` (embedded default, or the file in
`LIFECYCLE_CONFIG_PATH`), `internal/catalogdb/lifecycle.go`, `internal/catalogdb/lifecycle_hooks.go`,
`internal/catalogdb/core_service.go`.
Spec: `.walden/specs/managementtype-onboarding-purchase` (R10 = lifecycle of the **template** only).

> Since the managementType feature the lifecycle only describes the **template**. The instance states
> `Orchestratable`, `Delivered`, `Deploying`, `Deployed`, `Failed` and the `Lifecycle Router` (routing by
> `attachmentType`) **no longer exist**: a PATCH to them is rejected (409). Instances/purchases are
> owned by C3OPMKP; the catalog manager acts on them only through the purchase API
> (see `api-endpoints.md` → *Purchase API*).

## Active configuration

State names depend on the active config. **Check which one the pod uses** before predicting results:
look for `LIFECYCLE_CONFIG_PATH` in the deployment env (empty = embedded default below).
`config/lifecycle-c3catalog.json` is an alternative config with different names (`InDesign`, `InTest`,
`Approved`, `Deprecated`, `Archived`, `Canceled`) — if it is mounted, translate the tables.
A config referencing removed hooks or transitions to undeclared states makes the pod fail at startup (R10.AC7).

## Allowed transitions (default config; services and resources)

```
Draft ──► Available ──► Published ──► Deprecated ──► Archived
  │           │             │  ▲            │
  │           │             │  └────────────┤ (Deprecated→Published)
  └──► Cancelled ◄──────────┴───────────────┘  (from Draft, Available, Published, Deprecated)
```

| From | To | Roles (service) | Hook |
|---|---|---|---|
| Draft | Available | ONBOARDER, VENDOR | `serviceAvailable` (create product on C3OPMKP/Cloudesire) |
| Draft | Cancelled | ONBOARDER | none — **hard delete** (204, no C3OPMKP call) |
| Available | Published | ONBOARDER, VENDOR, ADMIN | `servicePublished` (FULCRUM: register serviceType + agent) |
| Available | Cancelled | ONBOARDER | `serviceCancelled` (single DeleteProduct) |
| Published | Deprecated | ONBOARDER, ADMIN | — |
| Published | Cancelled | ONBOARDER | `serviceCancelled` |
| Deprecated | Archived | ONBOARDER, ADMIN | — |
| Deprecated | Published | ONBOARDER, ADMIN | — |
| Deprecated | Cancelled | ONBOARDER | `serviceCancelled` |
| Archived, Cancelled | — | terminal | |

Same state → same state is a no-op update. Anything else (also to/from the removed instance states,
e.g. `Published→Deploying`, `Draft→Delivered`) → **409 Conflict** (`transition … is not allowed`).
The **USER role has no lifecycle permission at all** (R10.AC9).

Resources have **no** per-transition role check; only `resource:update` (ONBOARDER, VENDOR). Same graph,
same `Draft→Cancelled` hard delete.

## Service update — order of checks (`core_service.go`)

1. `managementType` / attachment immutability outside `Draft` → TMF error (R1.AC4/5/12).
2. Per-transition RBAC → 403 (`🚫 [lifecycle] transition … rejected by RBAC`), only when `AUTH_ENABLED=true`.
3. `Draft→Cancelled` → **hard delete**, HTTP **204**, subsequent GET → 404, Cloudesire not called.
4. Graph validation + hooks → 409 on illegal transition; blocking hook failure → 502, state unchanged.

Purchase calls (deploy/retry/undeploy/status) never change `lifecycleStatus` (R10.AC12): GET the template
before and after to assert it.

## Hooks / side effects

| Transition | Kind | Effect | Failure |
|---|---|---|---|
| Draft→Available | service | create product on C3OPMKP/Cloudesire with the fields of `application_info.yaml`, `placeholders.json` (if in zip) and `managementType`; store `productId` | blocking → 502, state unchanged |
| →Published | service | FULCRUM only: Fulcrum Core `CreateServiceType` + agent wiring (`serviceTypeId`, `agentId` on the template) | blocking |
| Available/Published/Deprecated→Cancelled | service | **one** `DeleteProduct` on Cloudesire. No k8s delete, no Fulcrum `DeleteService`, instances untouched | logged |
| →Available | resource | publish attachment content on AMQ (`AMQ_TOPIC`, default `onboarding-topic`), e.g. cluster **registration** | error → request fails |
| →Cancelled | resource | publish deregistration on AMQ | non-fatal |

No instance identifiers (`serviceId`) are ever stored on the template (R8.AC8, R10.AC14).
Log lines: `📊 AMQ Publishing decision: true|false`, `📤 Resource attachment content published …`,
`🚫 AMQ publishing skipped …` (TMF634). The `QUEUE` purchase action reuses the same AMQ destination.

## Expected outcome cheat-sheet (caller VENDOR+ONBOARDER, no ADMIN, no USER — the svil `fabbova` user)

| Step (service) | Expected |
|---|---|
| POST Draft | 201, Draft, `managementType` echoed (default `NONE`) |
| Draft→Available | 200 Available (+product on C3OPMKP) — or 502 if Cloudesire is down |
| Draft→Published / Draft→Deprecated | 409, stays Draft |
| Available→Published | 200 Published |
| Published→Deprecated | 200 with ONBOARDER or ADMIN; 403 otherwise |
| →Deploying / Delivered / Deployed / Failed / Orchestratable | **409** (states removed) |
| Draft→Cancelled | 204, deleted |
| Available/Published/Deprecated→Cancelled | 200 Cancelled (ONBOARDER only) |
| Cancelled→anything, Archived→anything | 409 (terminal) |
| Purchase deploy/undeploy/status | **403** (needs ADMIN) |

| Step (resource) | Expected |
|---|---|
| POST Draft | 201, Draft |
| Draft→Available | 200 Available + AMQ publish |
| Available→Published | 200 Published |
| Draft→Cancelled | 204, deleted |
| X→Cancelled (non-Draft) | 200 Cancelled + AMQ deregistration |

Purchase calls need an **ADMIN** token. If the user's token has no ADMIN role, run the 401/403 negatives
and ask for an ADMIN token for the positive paths rather than assuming they should pass.
