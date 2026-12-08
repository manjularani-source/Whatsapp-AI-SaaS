# 05 — Authentication, Authorization and Role Management

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): implementation restated for **Spring Security 7** (§1.1, §1.3, §2, §2.4). Security requirements are unchanged.

## 1. Authentication approach (decision D-05)

| Option | Pros | Cons |
|---|---|---|
| **A. Built-in auth with Spring Security (RECOMMENDED)** | No per-user vendor cost; full control of tenant membership model; data stays in our DB; Spring Security provides the hardened building blocks (filter chain, CSRF, session fixation, method security, Argon2, MFA framework) | We own configuration and tests for password storage, reset, lockout, MFA |
| B. Managed IdP (Auth0 / Clerk / Cognito) | Offloads password/MFA/breach detection; SSO later | Monthly per-MAU costs; tenant/membership model still ours; vendor lock-in; data processor review |
| C. Self-hosted Keycloak | Free, feature-rich, SSO-ready | Another stateful service to run, patch and back up; heavy for MVP |

**RECOMMENDATION: A.** Enterprise SSO is out of scope (BRD §3.2). Option B can be added later behind the same `identity` module interface.

### 1.1 Mechanics

| Concern | Design |
|---|---|
| Password hashing | **argon2id** through Spring Security `DelegatingPasswordEncoder` with an explicitly tuned `Argon2PasswordEncoder` (salt 16 B, hash 32 B, parallelism 1, memory 19 MiB, iterations 2 — OWASP baseline, VERIFY current guidance; requires BouncyCastle `bcprov`). Stored with the `{argon2}` prefix so parameters can be upgraded on login (`UserDetailsPasswordService`). Min length 10; breached-password check (k-anonymity range API or offline list — D-05 sub-decision). |
| Sessions | **Opaque server-side sessions.** 256-bit random token in an `HttpOnly; Secure; SameSite=Lax; Path=/` cookie named `__Host-sid`. Only the SHA-256 hash is stored in `user_sessions`. Implemented as a custom Spring Security **`SecurityContextRepository`** (§1.3). Idle timeout 12 h; absolute 7 d; Super Admin 30 min idle / 8 h absolute. |
| Why not JWT | Revocation (FR-01) is immediate with server-side sessions. One DB lookup per request (cached ≤ 60 s in a local Caffeine cache, invalidated via Valkey pub/sub on revocation) is cheap at this scale. |
| CSRF | Spring Security CSRF protection with the documented **single-page-application pattern**: `CookieCsrfTokenRepository` (readable `XSRF-TOKEN` cookie) plus an `X-XSRF-TOKEN` header on every state-changing request, together with SameSite=Lax session cookies and an Origin/Referer check. CSRF is disabled **only** on `/webhooks/**`, which are authenticated by provider signatures. |
| Web ↔ API topology | Next.js rewrites `/api/*` to the Spring Boot `api` service on the same site, so cookies are first-party and no CORS is needed. Next.js server components call the API server-to-server, forwarding the user's cookie; they never hold secrets. |
| Email verification | Required before connecting WhatsApp or inviting users. Token (hashed) valid 24 h. |
| Password reset | Single-use hashed token, 30 min TTL. All sessions revoked on reset. Same response whether or not the email exists (no enumeration). |
| Lockout / throttling | Per-account and per-IP sliding window (e.g. 5 failures / 15 min → exponential backoff); CAPTCHA after threshold (D-05 sub-decision: Cloudflare Turnstile or hCaptcha, free tiers) |
| MFA | TOTP (RFC 6238) + 10 one-time recovery codes (hashed). **Mandatory for Platform Super Admins**; optional for tenant users in MVP; owners prompted. Spring Security 7 has a multi-factor framework (factor authorities, `@EnableMultiFactorAuthentication`, per-path factor requirements) but **no built-in TOTP**. TOTP verification uses a small library (D-29, VERIFY) and grants a custom `TOTP` factor authority. Passkeys (Spring Security WebAuthn) are a later option. |
| Session revocation | User can revoke sessions. Owner removing a member revokes that member's sessions for that tenant. Super Admin can force-logout. |
| Tenant switch | `POST /auth/switch-tenant {tenantId}` verifies active membership, rotates the session token, sets `active_tenant_id`, and records an audit entry. |

### 1.2 Registration flow (FR-01 "authorized flow")

1. `POST /auth/register` (email, password, name) creates a user (unverified) and sends a verification email.
2. After verification, the user either **creates a tenant** (`POST /tenants`, calling the `create_tenant_with_owner()` DB function: tenant + owner membership + trial subscription + industry template copy, in one transaction) or **accepts an invitation** (`POST /invitations/{token}/accept`, which requires the logged-in user's email to match the invite).
3. No other path creates a membership. A client cannot attach itself to a tenant by ID.

### 1.3 Spring Security configuration (design)

Three `SecurityFilterChain` beans, ordered:

| Order | Matcher | Authentication | CSRF | Session | Notes |
|---|---|---|---|---|---|
| 1 | `/webhooks/**` | None (permitAll at Security level) | Disabled | Stateless | Controllers verify `X-Hub-Signature-256` / `X-Razorpay-Signature` on the **raw body** before parsing. Body size limit. Rate-limited at edge. |
| 2 | `/api/v1/platform/**` | Session (hashed-token repository) | Enabled (SPA pattern) | Super Admin timeouts | Requires `ROLE_PLATFORM_ADMIN` **and** password + TOTP factors (Spring Security MFA). Optional IP allow-list (D-09). |
| 3 | `/api/**`, `/actuator/health/**` | Session | Enabled | Tenant-user timeouts | Health endpoints are permitAll and expose no details. All other Actuator endpoints are only on the internal management port. |

Components:

- **`HashedTokenSecurityContextRepository`** (implements `SecurityContextRepository`): reads `__Host-sid`, computes SHA-256, loads the `user_sessions` row (not revoked or expired), updates `last_seen_at` with throttling (≤ 1 write/min), and rebuilds the `Authentication` (`AppPrincipal(userId, activeTenantId, factors)`). On login it **creates a new token**, which gives session-fixation protection. On logout or revocation it deletes the row and clears the cookie.
  *Why not Spring Session JDBC/Redis:* it stores session IDs in plaintext, which would weaken the original "hash only" requirement (D-05c).
- **Login:** `POST /api/v1/auth/login` → `AuthenticationManager` (`DaoAuthenticationProvider` + Argon2 encoder) → Bucket4j throttle (per account and per IP) → lockout counter → if MFA enrolled, a **partial session** holding only the `PASSWORD` factor → `POST /auth/mfa/verify` adds the `TOTP` factor → full session.
- **`TenantMembershipFilter`** (after authentication): for tenant routes, loads the active membership for `(userId, activeTenantId)` (cached ≤ 60 s, evicted on role or membership change). No active membership → 403 and the active tenant is cleared. Otherwise it populates `GrantedAuthority` values `PERM_<permission>` from the role's permission set and binds `TenantContext` (04 §4.2).
- **Method security:** `@EnableMethodSecurity`. Controllers declare `@PreAuthorize("hasAuthority('PERM_conversation.reply')")`. Resource rules use policy beans, e.g. `@PreAuthorize("hasAuthority('PERM_conversation.reply') and @conversationAccess.canReply(#conversationId)")`.
- **Route coverage test:** a test enumerates every `@RequestMapping` handler and fails if it has neither `@PreAuthorize` nor an explicit `@PublicEndpoint` marker.
- **Headers:** HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'` on API responses. The CSP for the dashboard is set by Next.js (nonce-based).
- **Error handling:** an `AuthenticationEntryPoint` and `AccessDeniedHandler` return problem+json with no detail leakage. Cross-tenant resource IDs return 404 from the service layer.

## 2. Authorization model

**RBAC with fixed system roles** for the MVP (custom roles deferred). Permissions are fine-grained strings (constants in the `shared` module), mapped to Spring Security authorities `PERM_<key>` and checked with `@PreAuthorize`. Resource-level rules (e.g. "assigned conversation") are applied by **policy beans** in the service layer.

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
- Permissions are a Java enum/constant set in the `shared` module, seeded into `permissions`/`role_permissions` by a Flyway migration, and exported to the web client through the OpenAPI contract (08 §1.1) so the UI can hide unavailable actions. **The UI is never the enforcement point.** The route coverage test in §1.3 checks that every controller handler declares `@PreAuthorize` or `@PublicEndpoint`.

### 2.3 Platform Super Admin permissions

`platform.tenants.read/update_status`, `platform.plans.manage`, `platform.settings.manage`, `platform.feature_flags.manage`, `platform.ops.read` (webhooks, job queues/dead letters, AI errors, payments), `platform.support_session.start`, `platform.users.lock`. All of them are audited. Admin console requests are additionally IP-allow-listed where practical (D-09 sub-decision).

### 2.4 Tenant membership checks (where and how)

| Point | Check |
|---|---|
| Login | Loads the user's active memberships. If exactly one exists, it becomes the active tenant; if several, the user chooses (D-05b). |
| Every tenant-scoped request | `TenantMembershipFilter` verifies `(userId, activeTenantId)` is an **active** membership of an **active/trial/grace** tenant (suspended → owner read-only). The tenant ID comes **only** from the server-side session row. |
| Tenant switch | `POST /auth/switch-tenant` checks membership, **rotates the session token**, updates `user_sessions.active_tenant_id`, audits, and evicts the cached permissions. |
| Role or membership change | Evicts the membership cache for that user (local and through Valkey pub/sub). Removing a member deletes that user's sessions whose active tenant is the removed tenant. |
| Background work | No user membership is involved. Tenant context comes from the trusted event or task data (04 §6). Actions attributed to a user (e.g. a scheduled staff reply) re-check the user's membership at execution time. |
| Database | Even if a membership check were bypassed, RLS limits rows to the session's active tenant (04 §3). |

## 3. API key / machine access

Not in MVP. If added later (e.g. tenant integrations), use hashed, scoped, tenant-bound API keys with their own permission subsets.

## 4. Audit events (minimum set)

Login success/failure (rate-aggregated), MFA changes, password reset, session revoked, tenant created/status changed, member invited/role changed/removed, WhatsApp connected/disconnected/token rotated, AI config published, knowledge doc uploaded/deleted, workflow published/paused, data export requested/downloaded, takeover/return-to-AI, plan changed, payment state changed, support session started/ended plus each content view, feature flag changed.
