# 08 — API Inventory (OpenAPI outline)

Stage 0 deliverable · Status: **Draft for owner review**

## 1. Conventions

- Base path `/api/v1`. JSON. OpenAPI 3.1 is generated from code in Stage 1 onward and published to `docs/api/openapi.json`.
- Auth: `__Host-sid` session cookie. The **tenant comes from the session's active tenant and is never a path or body parameter.** Platform admin routes live under `/api/v1/platform/*`.
- Errors: RFC 9457 `application/problem+json` with a stable `code`. 404 is used for "not found or not yours".
- Pagination: cursor-based (`?cursor=&limit=` ≤ 100), response `{ data, nextCursor }`.
- Idempotency: `Idempotency-Key` header **required** on POSTs that send messages, create exports or start payments. Stored 24 h, scoped per tenant and user.
- Rate limits: per IP for public endpoints; per user and per tenant for authenticated ones. `429` with `Retry-After`.
- Each route declares a permission (see 05 §2.2). "Perm" below lists it.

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
| POST | `/whatsapp/signup-sessions/{state}/complete` | Exchange code server-side, connect | same |
| GET | `/whatsapp/accounts` | Connected WABAs, numbers, quality, tier, health | `tenant.profile.read` |
| POST | `/whatsapp/accounts/{id}/sync` · `/disconnect` | Re-sync / disconnect | `whatsapp.connection.manage` |
| GET/POST | `/whatsapp/templates` | List / create & submit template | `whatsapp.templates.manage` |
| GET/DELETE | `/whatsapp/templates/{id}` | Detail / delete | same |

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
| GET | `/platform/ops/webhooks` · `/ops/queues` · `/ops/ai-errors` · `/ops/payments` | Operational dashboards |
| POST | `/platform/ops/webhooks/{id}/replay` · `/ops/dead-letters/{id}/retry` | Safe replay |
| POST | `/platform/support-sessions` · DELETE `/platform/support-sessions/{id}` | Start/end time-boxed support session |
| GET | `/platform/metrics` | Platform aggregates |

## 13. Webhooks & health (no session)

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/webhooks/meta/whatsapp` | Verification challenge | verify token |
| POST | `/webhooks/meta/whatsapp` | Events | `X-Hub-Signature-256` |
| POST | `/webhooks/razorpay` | Payment/subscription events | `X-Razorpay-Signature` (HMAC-SHA256, webhook secret); dedupe on event ID header (VERIFY header name) |
| GET | `/health/live` · `/health/ready` | Liveness / readiness (DB, Redis) | none; no internals exposed |
