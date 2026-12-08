# 05 — Authentication, Authorization and Role Management

Stage 0 deliverable · Status: **Draft for owner review**

## 1. Authentication approach (decision D-05)

| Option | Pros | Cons |
|---|---|---|
| **A. Built-in auth in NestJS (RECOMMENDED)** | No per-user vendor cost; full control of tenant membership model; data stays in our DB; simple for email/password | We own security of password storage, reset, lockout, MFA. Mitigated by well-known libraries and tests. |
| B. Managed IdP (Auth0 / Clerk / Cognito) | Offloads password/MFA/breach detection; SSO later | Monthly per-MAU costs; tenant/membership model still ours; vendor lock-in; data processor review |
| C. Self-hosted Keycloak | Free, feature-rich, SSO-ready | Another stateful service to run, patch and back up; heavy for MVP |

**RECOMMENDATION: A.** Enterprise SSO is out of scope (BRD §3.2). Option B can be added later behind the same `identity` module interface.

### 1.1 Mechanics

| Concern | Design |
|---|---|
| Password hashing | **argon2id** (memory ≥ 19 MiB, iterations ≥ 2, parallelism 1, per OWASP guidance — VERIFY current values); min length 10; check against a breached-password list (k-anonymity range API or offline list — D-05 sub-decision) |
| Sessions | **Opaque server-side sessions.** 256-bit random token in an `HttpOnly; Secure; SameSite=Lax; Path=/` cookie named `__Host-sid`. Only the SHA-256 hash is stored in `sessions`. Idle timeout 12 h; absolute 7 d; Super Admin 30 min idle / 8 h absolute. |
| Why not JWT | Revocation (FR-01) is immediate with server-side sessions. One DB lookup per request (Redis-cached ≤ 60 s) is cheap at this scale. |
| CSRF | SameSite=Lax + required custom header (`x-requested-with`) on state-changing requests + Origin check |
| Web ↔ API topology | Next.js proxies `/api/*` to NestJS through rewrites on the same site, so cookies are first-party and no CORS is needed. |
| Email verification | Required before connecting WhatsApp or inviting users. Token (hashed) valid 24 h. |
| Password reset | Single-use hashed token, 30 min TTL. All sessions revoked on reset. Same response whether or not the email exists (no enumeration). |
| Lockout / throttling | Per-account and per-IP sliding window (e.g. 5 failures / 15 min → exponential backoff); CAPTCHA after threshold (D-05 sub-decision: Cloudflare Turnstile or hCaptcha, free tiers) |
| MFA | TOTP (RFC 6238) + 10 one-time recovery codes. **Mandatory for Platform Super Admins**; optional for tenant users in MVP; owners prompted. |
| Session revocation | User can revoke sessions. Owner removing a member revokes that member's sessions for that tenant. Super Admin can force-logout. |
| Tenant switch | `POST /auth/switch-tenant {tenantId}` verifies active membership, rotates the session token, sets `active_tenant_id`, and records an audit entry. |

### 1.2 Registration flow (FR-01 "authorized flow")

1. `POST /auth/register` (email, password, name) creates a user (unverified) and sends a verification email.
2. After verification, the user either **creates a tenant** (`POST /tenants`, calling the `create_tenant_with_owner()` DB function: tenant + owner membership + trial subscription + industry template copy, in one transaction) or **accepts an invitation** (`POST /invitations/{token}/accept`, which requires the logged-in user's email to match the invite).
3. No other path creates a membership. A client cannot attach itself to a tenant by ID.

## 2. Authorization model

**RBAC with fixed system roles** for the MVP (custom roles deferred). Permissions are fine-grained strings checked by a NestJS `@RequirePermission()` guard. Resource-level rules (e.g. "assigned conversation") are applied by **policy functions** in the service layer.

### 2.1 Roles

| Role | Scope | Notes |
|---|---|---|
| `platform_super_admin` | Platform | Flag on `users`; separate admin console route; MFA required; no tenant content without a support session |
| `platform_support` (optional, D-06) | Platform | Read-only operational view; support sessions require Super Admin approval |
| `owner` | Tenant | At least one active owner per tenant (DB-enforced trigger) |
| `manager` | Tenant | Operations lead |
| `agent` | Tenant | Staff handling conversations |
| Customer | — | WhatsApp only, no dashboard identity |

### 2.2 Permission matrix (tenant roles)

| Permission | Owner | Manager | Agent |
|---|:-:|:-:|:-:|
| `tenant.profile.read` | ✓ | ✓ | ✓ |
| `tenant.profile.update` (business details, hours) | ✓ | ✓ | – |
| `tenant.settings.update` (visibility, retention, AI on/off) | ✓ | – | – |
| `members.read` | ✓ | ✓ | – |
| `members.invite` / `members.role.update` / `members.remove` | ✓ | – (D-06) | – |
| `whatsapp.connection.manage` | ✓ | – | – |
| `whatsapp.templates.manage` | ✓ | ✓ | – |
| `ai.config.read` | ✓ | ✓ | – |
| `ai.config.update` / `ai.config.publish` | ✓ | – (D-06) | – |
| `ai.test_console` | ✓ | ✓ | – |
| `knowledge.read` | ✓ | ✓ | ✓ (titles only) |
| `knowledge.manage` (upload, delete, reprocess, quick facts) | ✓ | – (D-06) | – |
| `conversation.read.all` | ✓ | ✓ | per `staff_visibility` |
| `conversation.read.assigned` | ✓ | ✓ | ✓ |
| `conversation.reply` | ✓ | ✓ | ✓ (assigned/permitted) |
| `conversation.assign` | ✓ | ✓ | self-assign from queue only |
| `conversation.takeover` / `conversation.return_to_ai` | ✓ | ✓ | ✓ (assigned) |
| `conversation.notes` / `tags` / `status` | ✓ | ✓ | ✓ (assigned) |
| `customers.read` / `customers.update` | ✓ | ✓ | ✓ (linked to permitted conversations) |
| `leads.read` / `leads.update` / `followups.manage` | ✓ | ✓ | ✓ (owned/assigned) |
| `leads.config` (stages, fields) | ✓ | ✓ | – |
| `data.export` (customers, leads, conversations) | ✓ | – (D-06) | – |
| `workflows.read` | ✓ | ✓ | – |
| `workflows.manage` (create, publish, pause) | ✓ | ✓ | – |
| `billing.read` / `billing.manage` | ✓ | – | – |
| `analytics.read` | ✓ | ✓ | own stats only |
| `audit.read` | ✓ | – | – |
| `support.tickets` | ✓ | ✓ | – |
| `support.session.approve` | ✓ | – | – |

Guard rules:

- Nobody can grant a role higher than their own. Only Owners grant `owner`. The last owner cannot be removed or demoted.
- Tenant suspension: read-only access for owners (to export data and pay). All other roles are blocked. Outbound messaging and AI are disabled.
- Permissions are constants in `packages/shared`, seeded into `permissions`/`role_permissions` by migration. A unit test checks that every controller route declares a permission (or is explicitly `@Public()`).

### 2.3 Platform Super Admin permissions

`platform.tenants.read/update_status`, `platform.plans.manage`, `platform.settings.manage`, `platform.feature_flags.manage`, `platform.ops.read` (webhooks, queues, AI errors, payments), `platform.support_session.start`, `platform.users.lock`. All of them are audited. Admin console requests are additionally IP-allow-listed where practical (D-09 sub-decision).

## 3. API key / machine access

Not in MVP. If added later (e.g. tenant integrations), use hashed, scoped, tenant-bound API keys with their own permission subsets.

## 4. Audit events (minimum set)

Login success/failure (rate-aggregated), MFA changes, password reset, session revoked, tenant created/status changed, member invited/role changed/removed, WhatsApp connected/disconnected/token rotated, AI config published, knowledge doc uploaded/deleted, workflow published/paused, data export requested/downloaded, takeover/return-to-AI, plan changed, payment state changed, support session started/ended plus each content view, feature flag changed.
