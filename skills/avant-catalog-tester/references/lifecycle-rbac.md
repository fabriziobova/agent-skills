# Lifecycle state machine, RBAC and side effects

Source of truth: `internal/catalogdb/lifecycle.go` (`lifecycleTransitions`, `transitionRoles`),
`internal/catalogdb/core_service.go` (update flow, Deploying router), `internal/catalogdb/lifecycle_hooks.go`.
`demo/util/cm_lifecycle_test.py::expected_outcome()` mirrors these tables — keep them in sync if the code changes.

## Allowed transitions (services and resources)

```
Draft ──► Available ──► Published ──► Delivered ──► Cancelled
  │           │             │
  │           │             ├──► Deploying ──► Deployed ──► Cancelled
  │           │             │        ├──► Failed ──► Deploying | Published
  │           │             │        └──► Orchestratable ──► Cancelled
  └──► Cancelled ◄──────────┴── (from Draft, Available, Published)
```

| From | To |
|---|---|
| Draft | Available, Cancelled |
| Available | Published, Cancelled |
| Published | Delivered, Deploying, Cancelled |
| Delivered | Cancelled |
| Deploying | Deployed, Failed, Orchestratable |
| Deployed | Cancelled |
| Failed | Deploying, Published |
| Orchestratable | Cancelled |
| Cancelled | — (terminal) |

Same state → same state is a no-op update (not a transition). Anything else → **409 Conflict**
(`transition from "X" to "Y" is not allowed (allowed: [...])`).

## Per-transition roles (services only)

| Transition | Roles (case-insensitive) |
|---|---|
| Draft→Available | ONBOARDER, VENDOR |
| Available→Published | ONBOARDER, VENDOR, ADMIN |
| Published→Delivered, Published→Deploying | USER |
| Deploying→Deployed / Failed / Orchestratable | none — system only (always 403 from the API) |
| any →Cancelled | ONBOARDER |
| Failed→Deploying, Failed→Published | not in the role table → only the endpoint RBAC applies |

Resources have **no** per-transition role check (`ApplyTransition(nil)`); only `resource:update`
(ONBOARDER, VENDOR).

## Service update — order of checks (`core_service.go`)

1. Per-transition RBAC → 403 (`🚫 [lifecycle] transition … rejected by RBAC`). Only pairs listed in the
   role table are checked (unlisted pairs go straight to graph validation → 409). RBAC also runs only when
   `AUTH_ENABLED=true`.
2. `Draft→Cancelled` → **hard delete**, HTTP **204**, subsequent GET → 404.
3. `Published|Failed → Deploying` routing by attachmentType:
   - `TOSCA Service Template` → persisted as **Orchestratable** (response 200, state ≠ requested!).
   - `LLO-K8S Service Template` → stays **Deploying**, async K8s apply; later becomes **Deployed** or
     **Failed** (poll GET; `🚀 [k8s] Async deploy started`, `✅ [k8s] Deploy SUCCEEDED` / `❌ … FAILED`).
   - `Fulcrum Service Template` → creates a Fulcrum Core instance, stays **Deploying**.
   - other → 400.
4. Graph validation + hooks → 409 on illegal transition.

Resource update: same graph and `Draft→Cancelled` hard delete (204), no RBAC, no Deploying router.
Use a **full PUT with attachment content**: a body without content makes AMQ publishing skip
(`attachment content is empty`).

## Hooks / side effects

| Transition | Kind | Effect | Failure |
|---|---|---|---|
| Draft→Available | service | create Cloudesire product, store `productId` in `specCharacteristic` | blocking → 502/500, state unchanged |
| any→Cancelled | service | DELETE Cloudesire product; from Deployed also delete K8s manifests; delete Fulcrum instance | logged |
| →Available | resource | publish attachment content on AMQ (`onboarding-topic`), e.g. cluster **registration** | error → request fails |
| →Cancelled | resource | publish deregistration on AMQ | non-fatal |

AMQ is only used for TMF634. Log lines: `📊 AMQ Publishing decision: true|false`,
`📤 Resource attachment content published for resource creation|update: <id>`, `🚫 AMQ publishing skipped …`.

## Expected outcome cheat-sheet (caller with VENDOR+ONBOARDER, no USER — the svil `fabbova` user)

| Step (service) | Expected |
|---|---|
| POST Draft | 201, Draft |
| Draft→Available | 200 Available (+Cloudesire productId) — or 502 if Cloudesire is down |
| Draft→Published | 409, stays Draft |
| Available→Published | 200 Published |
| Published→Deploying / Delivered | **403** (needs USER) |
| Deploying→Deployed (manual) | 403 |
| Draft→Cancelled | 204, deleted |
| Available/Published→Cancelled | 200 Cancelled (ONBOARDER) |
| Cancelled→anything | 409 (terminal) |

| Step (resource) | Expected |
|---|---|
| POST Draft | 201, Draft |
| Draft→Available | 200 Available + AMQ publish |
| Available→Published | 200 Published |
| Draft→Cancelled | 204, deleted |
| X→Cancelled (non-Draft) | 200 Cancelled + AMQ deregistration |

To test USER-only transitions you need a token with the USER role; ask the user for one rather than
assuming the call should pass.
