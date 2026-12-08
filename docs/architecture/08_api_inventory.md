# 08 — API Inventory (OpenAPI outline)

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): contract generation pipeline for Spring Boot → TypeScript (§1.1). Endpoint inventory unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): WhatsApp endpoints that need a tenant token became asynchronous (`202 Accepted`), because only the worker can decrypt tokens (§4); idempotency-key semantics clarified (§1).

## 1. Conventions

- Base path `/api/v1`. JSON. OpenAPI 3.1 generated from the Spring Boot code by springdoc-openapi and committed to `contracts/openapi/openapi.json` (§1.1).
- Auth: `__Host-sid` session cookie plus the CSRF token header `X-XSRF-TOKEN` on state-changing requests (05 §1.1). The **tenant comes from the session's active tenant and is never a path or body parameter.** Platform admin routes live under `/api/v1/platform/*`.
- Errors: RFC 9457 `application/problem+json` with a stable `code`. 404 is used for "not found or not yours".
- Pagination: cursor-based (`?cursor=&limit=` ≤ 100), response `{ data, nextCursor }`.
- Idempotency: `Idempotency-Key` header **required** on POSTs that send messages, create exports or start payments. Stored 24 h, unique per (tenant, user, key) (03 §5.6). Same key with a different request → `422`; same key while the first request is still running → `409`; same key after completion → the stored response is replayed.
- Asynchronous operations: endpoints whose work runs in the worker return `202 Accepted` with the ID of a status resource. Completion is pushed over SSE and can be polled.
- Rate limits: per IP for public endpoints; per user and per tenant for authenticated ones. `429` with `Retry-After`.
- Each route declares a permission (see 05 §2.2). "Perm" below lists it.

### 1.1 OpenAPI generation and TypeScript client pipeline

```mermaid
flowchart LR
    J[Spring controllers + DTO records\n+ Bean Validation + @Schema] --> T[OpenApiContractExportTest\nboots context with Testcontainers,\nGET /v3/api-docs]
    T --> O[contracts/openapi/openapi.json\ncommitted]
    O --> D[oasdiff: breaking-change check vs main]
    O --> G[openapi-typescript → contracts/typescript/src/schema.d.ts\n+ openapi-fetch typed client]
    G --> W[web imports @contracts/api\ntsc --noEmit]
```

| Step | Design |
|---|---|
| Source of truth | Spring controllers and **Java record DTOs** (never JPA entities) with Bean Validation (`@NotNull`, `@Size`, `@Pattern`…) and `@Schema` annotations. Every operation has an explicit `operationId`. |
| Spec generation | **springdoc-openapi 3.x** (02 §6.2). Generated in a dedicated **integration test** (`OpenApiContractExportTest`) that starts the app context against Testcontainers, fetches `/v3/api-docs`, normalises it (sorted keys, stable ordering) and writes `contracts/openapi/openapi.json`. This needs no running server and is deterministic in CI. |
| Spec conventions | OpenAPI 3.1; problem+json `ProblemDetail` schema on all 4xx/5xx; enums as strings; `nullable` explicit; UUID `format: uuid`; timestamps `date-time`; cookie auth security scheme; CSRF header documented; pagination envelope schema; `Idempotency-Key` header parameter where required. Permission keys exported as an enum schema (05 §2.2). |
| Drift check (CI) | The backend job regenerates the spec and **fails if it differs from the committed file**, so contract changes are always explicit in PRs. |
| Breaking-change check (CI) | **oasdiff** (Apache-2.0, VERIFY) compares the PR spec with `main`. Breaking changes fail unless the PR carries a `contract-breaking` label approved by the owner. |
| TS generation | `contracts/typescript` (pnpm package `@contracts/api`): **openapi-typescript** generates `schema.d.ts`; **openapi-fetch** provides a tiny typed `fetch` client (both MIT, VERIFY versions). The web job regenerates and **fails on diff**, then runs `tsc --noEmit` on `web/`, so any backend contract change that breaks the UI fails CI. |
| Why not orval/hey-api | More generated code and dependencies. Considered as an option if typed React Query hooks or generated Zod schemas become valuable. Zod form schemas in the web, if needed, are hand-written or generated from the spec (UX only; the server stays authoritative). |
| Client behaviour | Shared wrapper: base URL `/api/v1` (same-site via Next.js rewrite), `credentials: 'include'`, CSRF header from the `XSRF-TOKEN` cookie, problem+json error mapping, `Idempotency-Key` generation for flagged operations. |
| Production exposure | `/v3/api-docs` and Swagger UI are **disabled in production** (`springdoc.api-docs.enabled=false`) and enabled only in local/staging. |

## 2. Public & auth

| Method | Path | Purpose | Perm |
|---|---|---|---|
| POST | `/auth/register` | Create user, send verification | public (rate-limited, CAPTCHA) |
| POST | `/auth/verify-email` | Verify token | public |
| POST | `/auth/login` | Password login → session (+MFA challenge) | public |
| POST | `/auth/mfa/verify` | Complete MFA | partial session |
| POST | `/auth/logout` | Revoke current session | auth |
| POST | `/auth/password/forgot` · `/auth/password/reset` | Reset flow | public |
| GET | `/auth/me` | User, memberships, active tenant, permissions | auth |
| POST | `/auth/switch-tenant` | Change active tenant | auth + membership |
| GET/DELETE | `/auth/sessions` · `/auth/sessions/{id}` | List/revoke own sessions | auth |
| POST/DELETE | `/auth/mfa/totp` | Enrol/remove TOTP | auth |

## 3. Tenancy & onboarding

| Method | Path | Purpose | Perm |
|---|---|---|---|
| POST | `/tenants` | Create tenant (owner = caller, trial plan, industry template) | verified user |
| GET/PATCH | `/tenant` | Active tenant details/settings | `tenant.profile.read` / `tenant.settings.update` |
| GET/PUT | `/tenant/business-profile` | Profile, hours, contacts | `tenant.profile.*` |
| GET | `/tenant/onboarding` | Checklist progress | `tenant.profile.read` |
| GET | `/industry-templates` | Available templates | auth |
| GET | `/members` · PATCH/DELETE `/members/{id}` | Manage members | `members.*` |
| POST/GET/DELETE | `/invitations` · `/invitations/{id}` | Invite / list / revoke | `members.invite` |
| GET/POST | `/invitations/token/{token}` · `/invitations/token/{token}/accept` | View / accept invite | public view, auth accept |

## 4. WhatsApp

| Method | Path | Purpose | Perm |
|---|---|---|---|
| POST | `/whatsapp/signup-sessions` | Start Embedded Signup (state nonce, app/config IDs) | `whatsapp.connection.manage` |
| POST | `/whatsapp/signup-sessions/{state}/complete` | Accept the authorisation code, **seal it for the worker** and queue `wa-signup-complete` → `202` (06 §3) | same |
| GET | `/whatsapp/signup-sessions/{id}` | Signup status (`code_received` / `exchanging` / `connected` / `failed` + error code) | same |
| GET | `/whatsapp/accounts` | Connected WABAs, numbers, quality, tier, health | `tenant.profile.read` |
| POST | `/whatsapp/accounts/{id}/sync` · `/disconnect` | Re-sync / disconnect → `202`; executed by the worker | `whatsapp.connection.manage` |
| GET/POST | `/whatsapp/templates` | List / create template (POST stores the draft and queues submission → `202`) | `whatsapp.templates.manage` |
| GET/DELETE | `/whatsapp/templates/{id}` | Detail / delete (DELETE queues deletion at Meta → `202`) | same |

## 5. AI assistant

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET/POST | `/assistants` | List / create assistant | `ai.config.*` |
| GET/PATCH | `/assistants/{id}` | Detail / update (draft) | `ai.config.*` |
| GET/POST | `/assistants/{id}/versions` | Versions / create draft | `ai.config.update` |
| POST | `/assistants/{id}/versions/{v}/publish` | Publish | `ai.config.publish` |
| POST | `/assistants/{id}/test` | Test console (no WhatsApp send) | `ai.test_console` |
| GET | `/ai-runs?conversationId=` | AI run metadata & citations | `conversation.read.*` |

## 6. Knowledge base

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET/POST/PATCH/DELETE | `/knowledge/collections[/{id}]` | Collections CRUD | `knowledge.manage` (read: `knowledge.read`) |
| POST | `/knowledge/documents` | Create document/version → presigned upload URL | `knowledge.manage` |
| POST | `/knowledge/documents/{id}/versions/{v}/uploaded` | Confirm upload → start pipeline | same |
| GET | `/knowledge/documents[/{id}]` | List / status / errors | `knowledge.read` |
| POST | `/knowledge/documents/{id}/reprocess` | Re-run pipeline | `knowledge.manage` |
| DELETE | `/knowledge/documents/{id}` | Delete incl. derived chunks | `knowledge.manage` |
| GET | `/knowledge/documents/{id}/download` | Presigned GET | `knowledge.manage` |
| GET/POST/PATCH/DELETE | `/knowledge/quick-facts[/{id}]` | Quick facts CRUD | `knowledge.manage` |

## 7. Inbox / conversations

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET | `/conversations` | List with filters (status, owner, assignee, tag, search, date) | `conversation.read.*` (visibility applied) |
| GET/PATCH | `/conversations/{id}` | Detail / status change | same / `conversation.status` |
| GET | `/conversations/{id}/messages` | Message history (cursor) | same |
| POST | `/conversations/{id}/messages` | Manual reply: text, media, template (Idempotency-Key) | `conversation.reply` |
| POST | `/conversations/{id}/media-uploads` | Presigned upload for outbound media | `conversation.reply` |
| POST | `/conversations/{id}/takeover` · `/return-to-ai` | Ownership change | `conversation.takeover` |
| POST | `/conversations/{id}/assign` | Assign / unassign | `conversation.assign` |
| GET/POST | `/conversations/{id}/notes` | Internal notes | `conversation.notes` |
| PUT | `/conversations/{id}/tags` | Set tags | `conversation.tags` |
| GET | `/conversations/{id}/events` | Audit trail | `conversation.read.*` |
| GET/POST/PATCH/DELETE | `/tags[/{id}]` | Tag admin | `leads.config` |
| GET | `/events/stream` | SSE: tenant- and user-scoped realtime events | auth |

## 8. CRM

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET | `/customers` · GET/PATCH `/customers/{id}` | Customers | `customers.*` |
| POST | `/customers/{id}/merge` | Merge duplicates | `customers.update` (Owner/Manager) |
| GET/PUT | `/customers/{id}/consents` | View / record consent (with evidence) | `customers.update` |
| GET/POST | `/leads` · GET/PATCH `/leads/{id}` | Leads | `leads.*` |
| GET/POST/PATCH | `/leads/{id}/follow-ups` · `/follow-ups/{id}` | Follow-ups | `followups.manage` |
| GET/PUT | `/lead-stages` · `/lead-fields` | Config | `leads.config` |
| GET/POST/PATCH | `/appointments[/{id}]` | Appointments | `leads.update` |
| POST | `/exports` · GET `/exports/{id}` | Async export (customers/leads/conversations) → presigned link | `data.export` (audited) |

## 9. Workflows

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET | `/workflow-templates` | Initial templates (welcome, ack, follow-up, reminder, staff notify) | `workflows.read` |
| GET/POST/PATCH | `/workflows[/{id}]` | Workflows | `workflows.manage` |
| POST | `/workflows/{id}/versions/{v}/publish` · `/pause` · `/resume` | Lifecycle | `workflows.manage` |
| GET | `/workflows/{id}/executions` · `/workflow-executions/{id}` | History, step logs | `workflows.read` |
| POST | `/workflow-executions/{id}/cancel` · `/retry` | Operator controls (safe replay) | `workflows.manage` |

## 10. Billing & usage

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET | `/plans` | Public plan catalog | public |
| GET | `/billing/subscription` · `/billing/invoices` · `/billing/payments` | Status, history | `billing.read` |
| POST | `/billing/checkout` | Server-side Razorpay order for plan/period (Idempotency-Key) | `billing.manage` |
| POST | `/billing/checkout/{orderId}/confirm` | Client hint only; server verifies signature **and** waits for webhook — never trusted alone | `billing.manage` |
| POST | `/billing/change-plan` · `/cancel` | Upgrade/downgrade/cancel | `billing.manage` |
| GET | `/usage` | Usage vs limits (current period) | `analytics.read` |

## 11. Analytics, notifications, audit, support

| Method | Path | Purpose | Perm |
|---|---|---|---|
| GET | `/analytics/overview` · `/analytics/timeseries?metric=` | Dashboards (tenant tz) | `analytics.read` |
| GET/PATCH | `/notifications` · `/notifications/{id}` | In-app notifications | auth |
| GET | `/audit-logs` | Tenant audit trail (incl. support access) | `audit.read` |
| GET/POST | `/support/tickets[/{id}/comments]` | Support tickets | `support.tickets` |
| GET/POST | `/support/access-requests[/{id}/approve]` | Approve support sessions | `support.session.approve` |

## 12. Platform admin (`app_platform` pool, Super Admin + MFA)

| Method | Path | Purpose |
|---|---|---|
| GET | `/platform/tenants` · `/platform/tenants/{id}` | Tenant list/metadata (no content) |
| POST | `/platform/tenants/{id}/status` | Suspend / reactivate / archive (reason required) |
| GET/POST/PATCH | `/platform/plans[/{id}]` | Plan & limits management |
| GET/PATCH | `/platform/feature-flags` · `/platform/settings` | Flags and settings |
| GET | `/platform/ops/webhooks` · `/ops/jobs` (scheduled/overdue tasks, event publications) · `/ops/ai-errors` · `/ops/payments` | Operational dashboards |
| POST | `/platform/ops/webhooks/{id}/replay` · `/ops/dead-letters/{id}/replay` · `/ops/dead-letters/{id}/discard` (note required) | Safe replay |
| POST | `/platform/support-sessions` · DELETE `/platform/support-sessions/{id}` | Start/end time-boxed support session |
| GET | `/platform/metrics` | Platform aggregates |

## 13. Webhooks & health (no session)

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/webhooks/meta/whatsapp` | Verification challenge | verify token |
| POST | `/webhooks/meta/whatsapp` | Events | `X-Hub-Signature-256` |
| POST | `/webhooks/razorpay` | Payment/subscription events | `X-Razorpay-Signature` (HMAC-SHA256, webhook secret); dedupe on event ID header (VERIFY header name) |
| GET | `/actuator/health/liveness` · `/actuator/health/readiness` | Spring Boot Actuator probes (readiness includes PostgreSQL; Valkey reported but non-fatal) | none; no details exposed; other Actuator endpoints only on internal management port |
