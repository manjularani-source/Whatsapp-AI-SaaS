# 04 — Tenant Isolation Design (PostgreSQL RLS and every other layer)

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): application-side controls restated for Spring Boot (§1, §4, §6, §7). Database design (§2, §3) unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): separate `app_runtime` (api) and `app_worker` (worker) roles, pools and minimum grants (§2); explicit policies for SECURITY DEFINER owner roles (§3); RLS and grants for audit, support and evaluation tables (§3.1); pre-tenant webhook routing (§3.2); same-connection and first-statement guarantees for the tenant transaction manager (§4.2a, §4.3); transaction tests (§4.5); pre-tenant routing exception for jobs (§6). · Revision 3.1 (8 Dec 2026, final Stage 0 corrections C-08, C-09 in [16](16_architecture_corrections.md)): tenant-scoped event wording in §3.2, §4.4 and §6; column-level SELECT grant for `app_platform` on `audit_logs` (§2.2, §3.1) with negative tests (§4.5 i, §11).

Principle (CONFIRMED, BRD §10 / playbook §2): isolation is enforced in **several independent layers**, so no single bug exposes another tenant's data. Tenant context is **derived from the authenticated session or a trusted server event, never from client input**.

## 1. Layers at a glance

| # | Layer | Control | Fails safe because… |
|---|---|---|---|
| 1 | Authentication | Session → user → **active membership** → tenant_id + role | No membership → 403 before any query |
| 2 | API authorization | Spring Security method security (`@PreAuthorize`) checks permissions; resource lookups are tenant-scoped; cross-tenant IDs return **404** | Route params never include tenant_id |
| 3 | Data access layer | `TenantAwareJpaTransactionManager` sets context at every transaction begin; ArchUnit forbids DB access outside `@Transactional` services (§4) | Unset context → RLS returns zero rows |
| 3b | ORM filter | Hibernate `@TenantId` adds the tenant predicate to JPA queries and inserts (§4.6) | Independent of RLS; mismatch fails closed |
| 4 | **PostgreSQL RLS** | `ENABLE` + `FORCE ROW LEVEL SECURITY` on every tenant table; runtime role is not owner and has `NOBYPASSRLS` | Even a buggy query cannot read other tenants |
| 5 | Referential integrity | Composite FKs `(tenant_id, x_id)` | Cannot link a row to another tenant's parent |
| 6 | Jobs | Job payload has tenant_id written by trusted server code; worker wrapper sets DB context. The only exception is the restricted pre-tenant routing task (§3.2, 09 §4.3), which can reach tenant data only through one routing function | Job without tenant cannot touch tenant tables |
| 6b | Process privileges | api and worker connect as different DB roles (`app_runtime`, `app_worker`); only the worker holds the token-decryption grant and key (§2) | A compromised api process cannot read WhatsApp tokens |
| 7 | Cache / pub-sub | Key builder enforces `t:{tenant_id}:` prefix | Raw Valkey client not injectable outside `platformcore` |
| 8 | Files | Object keys `tenants/{tenant_id}/…`; private bucket; short-lived presigned URLs issued after authz | Client never supplies storage keys |
| 9 | Vector retrieval | RLS + explicit tenant/collection filter + collection allowlist from assistant config | Two independent filters |
| 10 | AI context | Prompt assembled from one tenant's data only; no cross-tenant memory or fine-tuning | Builder accepts a single TenantContext |
| 11 | Analytics / exports | Tenant rollups under RLS; platform metrics only through aggregate views without content | Export jobs run under tenant context |
| 12 | Observability | Logs include tenant_id but not message content or secrets; log access restricted | Redaction at logger level |

## 2. Database roles, credentials and connection pools

Revision 3 (correction C-02, decision **D-31, pending**) splits the former shared runtime role. The api and worker processes run the same artifact but connect as **different roles with different credentials**. The API cannot decrypt WhatsApp credentials: it has neither the database grant nor the key.

| Role | Login | Owns tables | BYPASSRLS | Used by (pool) | Purpose and limits |
|---|---|---|---|---|---|
| `app_migrator` | yes (CI/CD only) | **yes** | no | Flyway migrate job | DDL, grants, functions. Never used at runtime. Credentials held only by the deployment pipeline. |
| `app_runtime` | yes | no | **no** | **api process only**: `tenantDataSource` | Tenant DML for API use cases under RLS; webhook ingest functions; task scheduling (client only). **No SELECT on token secret columns; no EXECUTE on the token or routing functions.** |
| `app_worker` | yes | no | **no** | **worker process only**: `tenantDataSource` | Tenant DML for job handlers under RLS; db-scheduler execution tables; routing functions; the **only** role with EXECUTE on `app.get_wa_token_material()`. |
| `app_platform` | yes | no | no | api process, `platformadmin` module only: `platformDataSource` | Cross-tenant SELECT on **operational** tables (tenants, subscriptions, usage_counters, webhook_events metadata, event_publication, scheduled_tasks, task_dispatches, job_dead_letters, ai_runs metadata) via explicit policies. Tenant **content** only during an active support session (§5). |
| `app_routing` | NOLOGIN | no | no | Owner of routing `SECURITY DEFINER` functions (§3.2) | Narrow column grants on `wa_phone_numbers`, `wa_business_accounts`, `webhook_events`, `webhook_event_routes` and the payment lookup columns of `payments`/`subscriptions`. |
| `app_secrets` | NOLOGIN | no | no | Owner of `app.get_wa_token_material()` | SELECT on `wa_credentials` secret columns only. |
| `app_retention` | NOLOGIN | no | no | Owner of purge functions | DELETE on append-only tables (audit logs) by age only. |
| `app_support_check` | NOLOGIN | no | no | Owner of `app.support_session_valid()` | SELECT on `support_sessions`. |
| `app_readonly_analytics` | optional later | no | no | BI | Not in MVP. |

All login roles: `NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS NOINHERIT`, a `CONNECTION LIMIT`, and a per-role `statement_timeout` default. NOLOGIN owner roles exist only to own SECURITY DEFINER functions. They are not owners of the tables, so `FORCE ROW LEVEL SECURITY` applies to them and each needs an **explicit narrow policy** (§3). Database superuser / managed admin credentials: break-glass only, stored in the secrets manager, use audited.

### 2.1 Connection pools and credential distribution

| Process | DataSource bean | DB role | Initial pool size | Transaction manager | Used for |
|---|---|---|---|---|---|
| api | `tenantDataSource` | `app_runtime` | 10 | `TenantAwareJpaTransactionManager` | JPA + `JdbcClient`; Modulith event registry writes; db-scheduler **client** (schedule/cancel) |
| api | `platformDataSource` | `app_platform` | 3 | `PlatformTransactionManager` (JDBC) | `platformadmin` read models, support sessions, dead-letter replay |
| worker | `tenantDataSource` | `app_worker` | executor threads + 5 (initially 25) | `TenantAwareJpaTransactionManager` | Handlers, listeners, event resubmission, and db-scheduler (wrapped in `TransactionAwareDataSourceProxy` so its operations can join Spring transactions; 09 §2.2) |

Pool sizes are starting values. Total connections (2 api + 2 worker replicas ≈ 76) must fit the managed database's limit or a PgBouncer pool in **transaction mode** (VERIFY limits for the chosen plan, D-14). The pools never hold a connection during a network call (02 §9).

| Secret / setting | api | worker | migrate job |
|---|---|---|---|
| `DB_RUNTIME_URL` / `_USERNAME` / `_PASSWORD` (`app_runtime`) | **yes** | no | no |
| `DB_WORKER_URL` / `_USERNAME` / `_PASSWORD` (`app_worker`) | no | **yes** | no |
| `DB_PLATFORM_*` (`app_platform`) | **yes** | no | no |
| `DB_MIGRATOR_*` (`app_migrator`) | no | no | **yes** |
| `TOKEN_ENCRYPTION_MASTER_KEY` or KMS decrypt permission | no | **yes** | no |
| `WA_SIGNUP_SEALING_PUBLIC_KEY` (seal Embedded Signup codes, 06 §3) | **yes** | no | no |
| `WA_SIGNUP_SEALING_PRIVATE_KEY` | no | **yes** | no |

A **credential guard** runs at startup: the `api` profile refuses to start if any worker-only setting (`DB_WORKER_*`, master key, sealing private key) is present, and the `worker` profile refuses to start if `DB_RUNTIME_*` or `DB_PLATFORM_*` is present. A misconfigured deployment therefore fails loudly instead of silently widening privileges.

### 2.2 Minimum grants

Baseline: `REVOKE ALL ... FROM PUBLIC` on schemas, tables, sequences and functions; no `ALTER DEFAULT PRIVILEGES` grants; every grant is written explicitly in the Flyway migration that creates the object. A checked-in **expected-grants file** (`backend/app/src/test/resources/db/expected-grants.yaml`) lists every table, column and function privilege per role. A CI test compares it with `information_schema.role_table_grants`, `column_privileges`, `routine_privileges` and `pg_policies` and fails on any difference, so privilege drift needs a reviewed change.

| Object | `app_runtime` (api) | `app_worker` (worker) | `app_platform` | NOLOGIN owner roles |
|---|---|---|---|---|
| Tenant tables (general) | Only the DML each API use case needs, declared per table; all under `tenant_isolation` | Only the DML each handler needs, declared per table; all under `tenant_isolation` | None by default; SELECT on content tables only through support-session policies (§5) | — |
| `wa_credentials` | SELECT on non-secret columns (`id, tenant_id, waba_account_id, token_type, scopes, expires_at, rotated_at, revoked_at, status`) | Same SELECT; INSERT and UPDATE including secret columns (write-only: secret columns are **not** selectable) | None | `app_secrets`: SELECT secret columns |
| `wa_signup_sessions` | INSERT; SELECT and UPDATE on non-secret columns | SELECT including `sealed_code`; UPDATE | None | — |
| `webhook_events` (platform) | **No table grants**; EXECUTE `app.ingest_webhook_event()` | **No table grants**; EXECUTE `app.route_webhook_event()`; SELECT on status columns for reconciliation | SELECT metadata columns (no payload) | `app_routing`: SELECT, INSERT, UPDATE(status columns) |
| `webhook_event_routes` (tenant) | SELECT (tenant ops view) | SELECT, UPDATE(status, processed_at, last_error) | SELECT metadata | `app_routing`: INSERT, SELECT |
| `wa_phone_numbers`, `wa_business_accounts` | Tenant DML under RLS | Tenant DML under RLS | SELECT metadata | `app_routing`: SELECT(lookup columns) |
| `event_publication` | SELECT, INSERT, UPDATE | SELECT, INSERT, UPDATE, DELETE (cleanup) | SELECT | — |
| `scheduled_tasks` | SELECT, INSERT, UPDATE, DELETE, as required by the db-scheduler **client** for schedule, reschedule and cancel (exact statements VERIFY in E-0) | SELECT, INSERT, UPDATE, DELETE (executor) | SELECT, INSERT (replay) | — |
| `task_dispatches` (09 §2.3) | SELECT, INSERT | SELECT, INSERT, DELETE (retention) | SELECT, INSERT (replay) | — |
| `job_dead_letters` | None | SELECT, INSERT | SELECT, UPDATE(status, resolved_by, resolved_at, resolution_note) | — |
| `audit_logs` (tenant) | SELECT, INSERT (RLS) | INSERT (RLS) | **Column-level** SELECT on `id, tenant_id, actor_type, actor_user_id, support_session_id, action, target_type, created_at` only (no table-level SELECT; **no** `target_id`, `ip_hash` or `metadata`); INSERT (no `RETURNING` of ungranted columns) | `app_retention`: DELETE |
| `platform_audit_logs` | INSERT | INSERT | SELECT, INSERT | `app_retention`: DELETE |
| `support_sessions` | SELECT (RLS); UPDATE(approval columns) | None | SELECT, INSERT, UPDATE | `app_support_check`: SELECT |
| `users`, `user_sessions` | Column grants for the `identity` module (05) | SELECT(id, email, display_name, status) on `users` only | SELECT metadata | — |
| `idempotency_keys` | SELECT, INSERT, UPDATE (RLS) | DELETE (retention, RLS per tenant) | None | — |
| Functions (EXECUTE) | `app.current_*`, `app.ingest_webhook_event`, `app.ingest_payment_webhook`, `app.create_tenant_with_owner` | `app.current_*`, `app.route_webhook_event`, `app.route_payment_webhook`, `app.get_wa_token_material`, `app.purge_audit_logs` | `app.current_*`, `app.support_session_valid` | — |

## 3. RLS policy pattern

```sql
-- Helper functions (schema "app")
CREATE FUNCTION app.current_tenant_id() RETURNS uuid
  LANGUAGE sql STABLE AS
  $$ SELECT nullif(current_setting('app.tenant_id', true), '')::uuid $$;

CREATE FUNCTION app.current_user_id() RETURNS uuid
  LANGUAGE sql STABLE AS
  $$ SELECT nullif(current_setting('app.user_id', true), '')::uuid $$;

-- Applied to EVERY tenant-owned table (generated by a migration helper and verified by a test
-- that queries pg_class/pg_policies to fail CI if any table with tenant_id lacks it)
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON conversations
  FOR ALL TO app_runtime, app_worker
  USING      (tenant_id = app.current_tenant_id())
  WITH CHECK (tenant_id = app.current_tenant_id());
-- The policy only limits rows. Which commands a role may run at all is controlled by the
-- per-table grants in §2.2 (e.g. app_runtime has no DELETE on most tables).
```

Behaviour when no tenant is set: `current_setting(..., true)` returns NULL (or `''`, which the helper turns into NULL), so `tenant_id = NULL` is never true. **Zero rows are visible and inserts are rejected (deny by default).**

**Rule for tables with a `tenant_id` column (revision 3):** `tenant_id` is always `NOT NULL`. Data that can be either tenant-owned or platform-owned is split into two tables (03 §1 rule 8), so the catalogue check (§4.5 test f) has no nullable-tenant exceptions.

**Policies for SECURITY DEFINER owner roles:** `FORCE ROW LEVEL SECURITY` also applies to `app_routing`, `app_secrets`, `app_retention` and `app_support_check`. Each table they read gets a separate, narrow policy (for example `CREATE POLICY routing_lookup ON wa_phone_numbers FOR SELECT TO app_routing USING (true)`) combined with **column-level** grants, so the function can read only its lookup columns. Policies `TO` a NOLOGIN role are reachable only through that role's functions.

### 3.1 Special cases

| Table | Policy |
|---|---|
| `tenant_memberships` | `tenant_isolation` as above **plus** `SELECT` policy `USING (user_id = app.current_user_id())`, so a user can list their own memberships before choosing a tenant. |
| `tenants` | `SELECT USING (id = app.current_tenant_id() OR id IN (SELECT tenant_id FROM tenant_memberships WHERE user_id = app.current_user_id() AND status='active'))`; `UPDATE` only `id = app.current_tenant_id()`. INSERT happens only through the `create_tenant_with_owner()` security-definer function, so registration is atomic. |
| `users`, `user_sessions` (platform) | No tenant RLS. Access via the `identity` module only. `app_runtime` gets `SELECT` on non-secret columns via column grants; `app_worker` gets `users(id, email, display_name, status)` only (notifications). |
| `webhook_events` | **Platform table** (revision 3: no `tenant_id` column). No table grants to `app_runtime` or `app_worker`: rows are written only by `app.ingest_webhook_event()` and read only by `app.route_webhook_event()` (§3.2). `app_platform` sees metadata columns, never payloads. |
| `webhook_event_routes` | Tenant table: one row per (webhook event, tenant) holding **only that tenant's slice** of the payload. Standard `tenant_isolation` for `app_runtime`/`app_worker`; INSERT only through the routing function (`app_routing` policy `FOR INSERT ... WITH CHECK (true)`). |
| `audit_logs` (tenant) | `tenant_id NOT NULL`. Policies: `FOR SELECT TO app_runtime USING (tenant_id = app.current_tenant_id())` (tenant owners can see every entry for their tenant, including support-session actions); `FOR INSERT TO app_runtime, app_worker WITH CHECK (tenant_id = app.current_tenant_id())`; `FOR INSERT TO app_platform WITH CHECK (app.support_session_valid(tenant_id) OR action LIKE 'platform.%')` and `FOR SELECT TO app_platform USING (true)`. **The RLS policy only opens the rows; it does not limit columns.** Metadata-only access is enforced by privileges: `app_platform` has **no table-level SELECT** on `audit_logs`, only `GRANT SELECT (id, tenant_id, actor_type, actor_user_id, support_session_id, action, target_type, created_at) ON audit_logs TO app_platform`. `target_id` (can point at a customer, lead or message), `ip_hash` (personal data) and `metadata` (event details) are therefore unreadable by the Super Admin console, including during a support session. `platformadmin` read models select the granted columns explicitly (no `SELECT *`). Tenant owners still see full entries through `app_runtime`. **No UPDATE or DELETE grant to any login role**; a `BEFORE UPDATE` trigger rejects updates. Age-based deletion only through `app.purge_audit_logs(before)`, owned by `app_retention` and executable by `app_worker`. |
| `platform_audit_logs` | Platform table, no `tenant_id`: pre-tenant security events (failed logins, password resets) and platform-admin actions not tied to one tenant. INSERT for `app_runtime`, `app_worker`, `app_platform`; SELECT for `app_platform` only. Same append-only and purge rules. |
| `support_sessions` | Platform-managed but `tenant_id NOT NULL` and RLS enabled + forced. `app_platform`: `FOR ALL USING (true)` (create, end, expire). `app_runtime`: `FOR SELECT USING (tenant_id = app.current_tenant_id())` so the tenant sees who accessed its data and why; `FOR UPDATE USING (tenant_id = app.current_tenant_id() AND status = 'pending_approval') WITH CHECK (tenant_id = app.current_tenant_id() AND status IN ('active','denied'))`, with UPDATE granted only on `(status, approved_by_user_id, approved_at)` and the `support.session.approve` permission (05 §2.2) checked in code. `app_worker`: no access. `app.support_session_valid(tenant_id)` is owned by `app_support_check`. |
| `ai_eval_cases` / `platform_eval_cases` | Split (revision 3). `ai_eval_cases` is a normal tenant table (`tenant_id NOT NULL`, `tenant_isolation`). `platform_eval_cases` holds the synthetic industry sets: platform table, SELECT for `app_worker` (evaluation runs) and full DML for `app_platform`; **no tenant data may be stored in it** (review rule). Platform admins never read tenant eval cases outside a support session. |
| `idempotency_keys` | Standard `tenant_isolation`; `user_id NOT NULL` with composite FK `(tenant_id, user_id) → tenant_memberships(tenant_id, user_id)` (03 §5.6). |
| `wa_credentials` | Tenant RLS **and** column privileges: no login role can SELECT `token_ciphertext` or `token_dek_wrapped`. Token material is returned only by `app.get_wa_token_material(p_waba_account_id uuid)`, a SECURITY DEFINER function owned by `app_secrets` that returns ciphertext and wrapped key **for the current tenant only** (`WHERE tenant_id = app.current_tenant_id()`). **EXECUTE is granted to `app_worker` only.** The plaintext token never exists in the database: the worker unwraps the data key with the master key or KMS (which only the worker holds, §2.1) and decrypts in memory for the length of one provider call (06 §4). |

### 3.2 Webhook ingestion and pre-tenant routing (correction C-01)

The tenant is unknown when a webhook arrives, so the general rule "every tenant-scoped event and task carries `tenantId`" (§4.4, §6, 09 §1) cannot apply to it. Revision 3 makes this explicit with **two functions and one restricted task**. Nothing else ever runs without a tenant.

1. **Ingest** (api, `app_runtime`, no tenant context). After signature verification the controller calls `app.ingest_webhook_event(p_provider, p_dedupe_key, p_body)`, which inserts into `webhook_events` with `ON CONFLICT (provider, dedupe_key) DO NOTHING` and returns `(webhook_event_id, inserted)`. Only if `inserted` is true does the same transaction publish the ingress event `WebhookReceived(webhookEventId)`, which carries no tenant ID. `app_runtime` has no table grants on `webhook_events`.
2. **Route** (worker, `app_worker`, no tenant context), inside the restricted `webhook-route` task (09 §4.3). It calls `app.route_webhook_event(p_webhook_event_id)`, which:
   - locks the `webhook_events` row (`FOR UPDATE`) and is **idempotent**: if the row is already routed it returns the existing routes;
   - extracts the routing keys from each `entry[].changes[]` (`value.metadata.phone_number_id`, or the WABA ID `entry[].id` for account-level events) and resolves them through `wa_phone_numbers` / `wa_business_accounts` (status `connected` or `pending`);
   - groups the changes by tenant and inserts one `webhook_event_routes` row per tenant (`UNIQUE (webhook_event_id, tenant_id)`) containing **only that tenant's changes**;
   - marks unresolved changes as `unroutable` (counted on the event, alerted on) and sets the event status to `routed`, `partially_unroutable` or `unroutable`;
   - returns only `(tenant_id, route_id)` pairs, never payload content.
3. **Hand-off.** For each returned pair the routing task schedules the normal tenant task `webhook-process` with task data `(tenantId, routeId)` and instance ID `{tenantId}:{routeId}` (09 §3). From then on the standard `TenantTask` wrapper, `TenantContext` and RLS apply: the tenant handler reads its route row under RLS and never sees the raw event or other tenants' slices.

```sql
CREATE FUNCTION app.route_webhook_event(p_webhook_event_id uuid)
RETURNS TABLE (tenant_id uuid, route_id uuid)
LANGUAGE plpgsql VOLATILE SECURITY DEFINER
SET search_path = pg_catalog, app
AS $$ /* lock event; if routed return routes; else resolve keys, insert per-tenant
         routes, update status; return (tenant_id, route_id) only */ $$;
ALTER FUNCTION app.route_webhook_event(uuid) OWNER TO app_routing;
REVOKE ALL ON FUNCTION app.route_webhook_event(uuid) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION app.route_webhook_event(uuid) TO app_worker;   -- not app_runtime
```

Razorpay webhooks follow the same pattern: `app.ingest_payment_webhook()` (api) and `app.route_payment_webhook()` (worker), which resolve the tenant from the server-created order or subscription ID and return `(tenant_id, payment_event_id)` only.

Why this is safe: the routing task has no tenant context, so RLS shows it **zero rows** on every tenant table even if code tried to query one; its only data path is the routing function; the function's owner role can read only the lookup columns (§3); and both its outputs are IDs.

## 4. Setting tenant context: Spring transaction strategy

### 4.1 Requirements the strategy must meet

1. Every SQL statement that touches a tenant table runs **inside a transaction whose first statement sets** `app.tenant_id` and `app.user_id` with `set_config(name, value, true)` (transaction-local).
2. Context comes from a trusted source only: the authenticated session (HTTP), or the job/event payload written by server code (worker). Never from headers, body or query.
3. Missing context **fails closed** (RLS sees NULL, so zero rows and rejected writes). It never falls back to "all tenants".
4. Context cannot leak across pooled connections, threads or requests.
5. One source of truth feeds both RLS and Hibernate `@TenantId` (§4.6).

### 4.2 Components

| Component | Responsibility |
|---|---|
| `TenantContext` (module `shared`) | Immutable record `(tenantId, userId, supportSessionId, correlationId)`. Bound with **`ScopedValue`** (final in Java 25 — VERIFY; fallback: `ThreadLocal` with strict clear-in-finally). Exposes `TenantContext.current()` / `TenantContext.runAs(ctx, callable)`. |
| `TenantContextFilter` (HTTP) | Runs **after** Spring Security authentication. Takes `tenantId` from the verified session's active membership (05 §2.4) and binds `TenantContext` for the rest of the request. Requests without an active membership on tenant routes are rejected before any controller runs. |
| `TenantAwareJpaTransactionManager` | Subclass of `JpaTransactionManager`. Overrides `doBegin(...)`: after `super.doBegin` it obtains the transaction's JDBC connection (mechanism in §4.2a) and executes **one** parameterised statement: `SELECT set_config('app.tenant_id', ?, true), set_config('app.user_id', ?, true), set_config('app.support_session_id', ?, true)`. Absent values are set to `''`, which `app.current_tenant_id()` turns into NULL. This is the only tenant DataSource transaction manager. `JdbcClient` and JPA share the same transaction and the same connection, so both are covered. |
| `TenantTransactions` helper (worker) | `TenantContext.runAs(ctx, () -> transactionTemplate.execute(...))`. Used by every job handler and event listener. |
| `PlatformTransactionManager` for `app_platform` DataSource | A separate DataSource, EntityManager-free (`JdbcClient` only), and a separate transaction manager that sets `app.support_session_id` only (04 §5). |

### 4.2a Same-connection guarantee and first-statement requirement (correction C-04)

**How `set_config` reaches the right connection.**

1. `super.doBegin()` (Spring `JpaTransactionManager` with `HibernateJpaDialect`) opens the `EntityManager`, begins the Hibernate transaction (which turns auto-commit off on the physical connection) and, because the transaction manager's `dataSource` is set to the same `tenantDataSource` bean, **binds a `ConnectionHolder` for that DataSource** whose handle is the Hibernate session's own JDBC connection.
2. The override then fetches the `EntityManagerHolder` from `TransactionSynchronizationManager`, unwraps the Hibernate `Session` and runs the statement inside `session.doWork(connection -> …)`. `doWork` executes on the session's current physical connection, i.e. the connection enlisted in this JPA transaction.
3. Before executing, it asserts `connection.getAutoCommit() == false`. A transaction-local setting on an auto-commit connection would vanish immediately, so the assertion throws `TenantContextBindingException` and the transaction fails rather than running unscoped.
4. `JdbcClient` is built on the **same** `tenantDataSource` bean. Inside the transaction, `DataSourceUtils.getConnection(tenantDataSource)` returns the bound `ConnectionHolder` connection, so native SQL uses the identical physical connection.

**Required configuration** (checked by a startup assertion and by test T-TX-08): Hibernate connection handling `DELAYED_ACQUISITION_AND_HOLD` (connection held from first use to transaction end, never released per statement; VERIFY property name for Hibernate 7); `JpaTransactionManager.dataSource == tenantDataSource`; exactly one `DataSource` bean per process for tenant work; no `LazyConnectionDataSourceProxy` in front of it; `hibernate.connection.provider_disables_autocommit=false` unless E-1 proves the alternative safe.

**First-statement requirement.** Within each physical transaction, the `set_config` statement must be the **first SQL statement executed after the transaction begins**. Driver-issued control commands (`BEGIN`, `SET TRANSACTION ISOLATION LEVEL` / `READ ONLY` emitted by PgJDBC for the requested characteristics) may precede it; no application or Hibernate statement may. This holds by construction because `doBegin` completes before any application code in the transaction runs. It is **proved** by test T-TX-01, which wraps the DataSource with a statement-recording proxy (test scope only) and asserts the order for JPA, `JdbcClient`, read-only, `REQUIRES_NEW` and worker-task transactions.

**Missing tenant context.** If no `TenantContext` is bound when a transaction begins, the manager **throws `MissingTenantContextException`** (fail fast) instead of opening an unscoped transaction. The only exception is code that explicitly declares the pre-tenant state with `TenantContext.runWithoutTenant(reason, …)`: login lookup, webhook ingest, pre-tenant routing (§3.2), and platform recurring tasks that then loop per tenant. In that case the manager sets `''` (RLS shows zero tenant rows) and logs the reason at debug level. Both outcomes fail closed.

### 4.3 Rules (enforced by tests and ArchUnit)

- `spring.jpa.open-in-view=false`. No lazy loading outside transactions.
- Allowed propagation on DB-touching services: `REQUIRED` (default), `REQUIRES_NEW`, and `readOnly = true`. `SUPPORTS`, `NOT_SUPPORTED`, `NEVER` and `NESTED` are **forbidden** by an ArchUnit rule, because they run statements outside a context-bearing transaction or depend on savepoint semantics.
- Repositories and `JdbcClient` may only be called from `@Service` classes whose public methods are `@Transactional` (ArchUnit rule). Any code path that reaches the DB outside a transaction runs in autocommit **without** context, so it sees zero rows (fail closed). A Hibernate `StatementInspector` in dev/test throws if a statement runs with no active Spring transaction, which turns silent empty results into test failures.
- `@Transactional` **self-invocation** (calling a transactional method from inside the same bean bypasses the proxy, so no transaction starts) is banned by an ArchUnit/Error Prone check and covered by tests.
- `REQUIRES_NEW` suspends the outer transaction and calls `doBegin` on a **new** connection, which therefore gets its own `set_config`. When the inner transaction ends, the outer one resumes on its original connection with its setting intact. Nested (savepoint) transactions are forbidden (above).
- Read-only transactions (`readOnly = true`) still run `set_config`. PostgreSQL permits `set_config` in a `READ ONLY` transaction because it changes no data (proved by T-TX-04).
- The tenant **cannot change within a transaction**. `TenantContext.runAs` throws if called with a different tenant while a transaction is active.
- No network calls inside transactions (02 §9), so connections are held briefly and pool exhaustion cannot stall unrelated tenants.

### 4.4 Thread, async and pooling behaviour

| Situation | Behaviour |
|---|---|
| Virtual threads (request handling) | `ScopedValue`/`ThreadLocal` is per virtual thread, so each request has its own context |
| `@Async`, `CompletableFuture`, executors | Context is **not** propagated implicitly (`ScopedValue` scope ends; ThreadLocal not inherited). Use a `TaskDecorator` that copies `TenantContext` only where explicitly needed. Default: async code receives `tenantId` as an argument and calls `runAs`. |
| Modulith async event listeners | Run on another thread after commit with **no inherited context by design**. **Every tenant-scoped event carries `tenantId`**, and its listener calls `TenantTransactions.run(event.tenantId(), …)`. **Exception:** the two sealed ingress events, `WebhookReceived` and `PaymentWebhookReceived` (`IngressEvent`), carry only the webhook event ID. Their listeners bind no tenant (`TenantContext.runWithoutTenant`) and only schedule the restricted `PreTenantRoutingTask` (`webhook-route` / `payment-route`), which is the **only** code that processes them (§3.2, §6, 09 §1, §4.3). |
| db-scheduler task execution | Tenant task data carries `tenantId`; the `TenantTask` wrapper binds context and opens the transaction (09 §4.2). Pre-tenant routing task data carries only the webhook event ID; the `PreTenantRoutingTask` wrapper runs without tenant context (09 §4.3). |
| HikariCP / PgBouncer (transaction mode) | `set_config(..., true)` ends at COMMIT/ROLLBACK. A connection returned to the pool carries no tenant state. **Never** use session-level `SET`, and **never** use Hikari `connectionInitSql` for tenant context. |

### 4.5 Tests

**Transaction-manager tests (Stage 1 experiment E-1, 12 §2.1; re-run in every build).** All run against Testcontainers PostgreSQL as `app_runtime` and as `app_worker`.

| ID | Scenario | Pass condition |
|---|---|---|
| T-TX-01 | First statement | The recording proxy shows `set_config` as the first non-control statement of every transaction (JPA, `JdbcClient`, read-only, `REQUIRES_NEW`, worker task) |
| T-TX-02 | Same connection | Inside one transaction, `pg_backend_pid()` and `current_setting('app.tenant_id')` read through a JPA native query and through `JdbcClient` are identical |
| T-TX-03 | Rollback | After a transaction for tenant A rolls back (exception thrown mid-way), the same pooled connection (pool size 1) reports an empty `app.tenant_id`, and the next transaction for tenant B sees only B |
| T-TX-04 | Read-only | `@Transactional(readOnly = true)` sets context, reads only the bound tenant's rows, and rejects writes |
| T-TX-05 | `REQUIRES_NEW` | Outer A → inner `REQUIRES_NEW` (A): different backend PIDs, both report A; after the inner commits or rolls back, the outer still reports A and sees only A's rows |
| T-TX-06 | Pool reuse | Pool size 1, 1,000 alternating A/B transactions (including failures and a connection evicted mid-run): zero cross-tenant rows, and every transaction's first statement is `set_config` |
| T-TX-07 | Missing context | A transaction begun with no `TenantContext` throws `MissingTenantContextException` before any statement; `runWithoutTenant` sees zero rows on every tenant table (catalogue-driven) and inserts are rejected |
| T-TX-08 | Configuration guard | Startup fails if the JPA transaction manager's DataSource is not the `JdbcClient` DataSource, or if connection handling is not hold-until-transaction-end |
| T-TX-09 | Tenant switch | `TenantContext.runAs` with a different tenant inside an active transaction throws |
| T-TX-10 | Auto-commit guard | A deliberately misconfigured auto-commit connection makes `doBegin` throw `TenantContextBindingException` |

**Isolation tests (Stage 2 exit evidence).**
(a) A fresh transaction with no context sees zero rows on every tenant table (catalogue-driven).
(b) Interleaved A/B transactions on a **pool of size 1** never see each other's rows.
(c) `REQUIRES_NEW` inside a tenant-A transaction still sees only A.
(d) Async listener without `runAs` sees zero rows.
(e) Self-invocation detection test.
(f) CI catalogue check: every table with a `tenant_id` column has it `NOT NULL`, has `FORCE RLS` and a `tenant_isolation` policy; deviating policies are allowed only for the reviewed list in §3.1.
(g) Hibernate tenant and RLS tenant mismatch fails closed (§4.6).
(h) Grant catalogue check: actual privileges equal `expected-grants.yaml` (§2.2); `app_runtime` cannot execute `app.get_wa_token_material` or `app.route_webhook_event`, and cannot select `wa_credentials` secret columns.
(i) Platform audit-log scope (negative): connected as `app_platform`, `SELECT metadata`, `SELECT ip_hash`, `SELECT target_id` and `SELECT *` on `audit_logs` fail with a permission error; `INSERT … RETURNING metadata` fails; selecting only the granted columns succeeds and returns rows for several tenants; a canary string written into `metadata` for tenant B never appears in any `platformadmin` API response or export (checked by the canary assertion). The same test runs with an active support session to prove the session does not widen column access.

### 4.6 Hibernate `@TenantId` and how it interacts with RLS

`@TenantId` (Hibernate discriminator multi-tenancy) is a **second, independent application-level filter**. It does **not** replace RLS.

| Topic | Behaviour and design rule |
|---|---|
| Configuration | Each tenant-owned JPA entity has `@TenantId UUID tenantId`. A `CurrentTenantIdentifierResolver<UUID>` bean reads `TenantContext.current().tenantId()`. If no context exists it returns a **nil sentinel UUID** (not null), so Hibernate still filters and finds nothing. `isRoot()` is never true at runtime. |
| Inserts | Hibernate fills `tenant_id` from the resolver. If an entity carries a different tenant, Hibernate rejects it (VERIFY exact exception in Hibernate 7). RLS `WITH CHECK` rejects it independently. |
| HQL / JPQL / Criteria / Spring Data derived queries | Hibernate adds `tenant_id = :current` automatically. |
| `EntityManager.find` / `findById` | Filtering by primary key has had edge cases across Hibernate versions (VERIFY in a Stage 2 test). **RLS covers this path regardless.** |
| **Native SQL** (`JdbcClient`, `@Query(nativeQuery = true)`) | **Not filtered by Hibernate.** Rule: every native query on a tenant table includes `tenant_id = :tenantId` explicitly, checked by a review checklist and a test helper that scans `@Query(nativeQuery=true)` strings. RLS is the guarantee. Hybrid vector search (07 §9) is native SQL, so RLS plus the explicit predicate apply. |
| Bulk HQL update/delete | Expected to be filtered (VERIFY). RLS enforces regardless. |
| Background jobs | Same resolver, same `TenantContext`: a job bound to tenant T gets both Hibernate and RLS filters for T. |
| Connection pooling | `@TenantId` holds no connection state, so pooling is unaffected. The RLS context is transaction-local (§4.4). |
| Second-level / query cache | **Disabled** for tenant entities in MVP, which removes any cache-key tenancy risk. |
| Relationships and composite FKs | Aggregates reference other aggregates **by ID** (UUID fields), not `@ManyToOne`. This avoids JPA mapping conflicts between `tenant_id` used both as `@TenantId` and as part of composite FKs. Composite FKs are enforced in the DB (03 §1). Within an aggregate, child collections use `@OneToMany` keyed by parent ID, and `tenant_id` is filled by `@TenantId`. |
| Platform admin (cross-tenant reads) | Does **not** use JPA entities. It uses `JdbcClient` read models on the `app_platform` DataSource, so `@TenantId` never needs to be bypassed. |
| Disagreement between layers | If the Hibernate tenant and the RLS tenant ever differed, queries would return nothing and inserts would fail (fail closed). Both are fed from `TenantContext` only; test (g) proves it. |

## 5. Platform Super Admin and support access

- Platform admin screens use the **`app_platform` pool**, with policies limited to operational metadata (tenant status, plans, usage counts, webhook/queue failures, AI error counts). **No message, customer, lead or document content.**
- Content access needs a **support session**: the admin enters a reason, picks a tenant, and gets a session limited to 60 minutes and read-only. If the tenant enabled "require owner approval" (D-09), the owner approves first. The session ID is set as `app.support_session_id`. The policies for `app_platform` on content tables check `app.support_session_valid(tenant_id)`.
- Every support-session query path writes `audit_logs` with `support_session_id`. The tenant can see these entries.
- Super Admins must use MFA (see 05).

## 6. Background jobs

- Producers (trusted server code) put `tenantId` in every **tenant-scoped** event record and tenant task-data object (the ingress-event exception is the next bullet). Task instance IDs are deterministic: `{tenantId}:{subjectId}[:{discriminator}]` (09 §2.3, §3).
- **Single exception: ingress events and pre-tenant routing tasks.** `WebhookReceived` and `PaymentWebhookReceived` implement a sealed `IngressEvent` interface, carry only the webhook event ID, and are consumed only by the restricted `webhook-route` / `payment-route` tasks (§3.2, 09 §4.3). An ArchUnit rule fails the build if any other event type lacks `tenantId` or any other class implements `IngressEvent`.
- The worker's `TenantTask` base handler validates the task data, loads the tenant, **skips work for suspended/archived tenants** (except billing/retention), and runs the handler inside `TenantTransactions.run(tenantId, …)` (§4.2).
- `event_publication` and `scheduled_tasks` are **platform tables** (no `tenant_id` column, no RLS). Their serialized payloads contain **only IDs** (tenantId, subject IDs), never message text, names or phone numbers. They are never exposed through tenant APIs.
- Platform jobs (e.g. retention sweeps, analytics rollups) loop **per tenant**, each in its own tenant transaction, never one cross-tenant query.
- Fairness: per-tenant concurrency caps through a Valkey semaphore keyed `t:{tenantId}:sem:{task}`. When a tenant is at its cap, the handler reschedules itself a few seconds later instead of blocking a worker thread, so one tenant cannot starve others.

## 7. Cache, pub/sub and rate limits

- Only `TenantCache.forTenant(ctx)` produces keys, always `t:{tenantId}:{namespace}:{key}`. Platform keys use `p:` and are reviewed. The raw Lettuce/Valkey client bean is not injectable outside `platformcore` (ArchUnit rule).
- SSE: the server subscribes a connection to `t:{tenantId}:inbox` (plus `t:{tenantId}:u:{userId}`) from the **session**. Clients cannot choose channels.
- No caching of AI responses across conversations in MVP.

## 8. Files / object storage

- One private bucket per environment, with Block Public Access. Keys: `tenants/{tenantId}/{kind}/{uuid}`. Original filenames are kept only as metadata.
- Uploads: API authorises, then creates a `document_versions` row, then returns a presigned PUT URL (≤ 10 min, fixed key, content-length limit). The worker validates and scans the object before use.
- Downloads: API authorises → presigned GET (≤ 5 min) with `Content-Disposition: attachment`.
- Optional (D-16): server-side encryption with KMS keys. A per-tenant key is not proposed for MVP (cost and complexity).

## 9. Vector retrieval and AI

```sql
SELECT id, content, 1 - (embedding <=> $1) AS score
FROM document_chunks
WHERE tenant_id = app.current_tenant_id()          -- explicit (defence in depth)
  AND collection_id = ANY($2)                      -- assistant's allowlist
ORDER BY embedding <=> $1
LIMIT 8;
-- RLS adds tenant_id = app.current_tenant_id() independently.
```

The prompt builder takes one `TenantContext` and refuses inputs whose `tenant_id` differs (assertion). LLM provider calls carry no data from other tenants. No tenant data is used for model training (OpenAI API default; VERIFY current policy and consider Zero Data Retention, D-10).

## 10. Analytics and exports

- `analytics_daily` is a tenant table under RLS. Rollup jobs run per tenant.
- Super Admin metrics come from `app_platform` views that expose only counts and sums per tenant (e.g. `v_platform_tenant_usage`), with no free text.
- Exports (CSV/XLSX) run as jobs under tenant context. Files go to the tenant prefix with a 24 h lifecycle rule. Every export is written to the audit log. CSV cells are protected against formula injection (`=`, `+`, `-`, `@` prefixed with `'`).

## 11. Cross-tenant test matrix (Stage 2 onward, runs in CI)

| Area | Negative test (Tenant A actor → Tenant B data) | Expected |
|---|---|---|
| REST read | GET B's conversation/customer/lead/document by ID | 404 |
| REST write | PATCH/DELETE B's resources; POST with B's foreign IDs in body | 404 / 422; no row changed |
| IDOR via filters | list endpoints with `?customerId=` of B | empty list |
| Search | full-text search for a unique string only present in B | no hits |
| Export | export job output contains only A rows | verified row-by-row |
| DB direct | as `app_runtime` with A context: `SELECT … WHERE tenant_id = B` | 0 rows; INSERT with B tenant_id rejected |
| No context | as `app_runtime` with no context | 0 rows on every tenant table (catalogue-driven test) |
| Pool leak | interleaved A/B transactions on a 1-connection pool | no leakage |
| Vector | A's assistant query semantically identical to B's document | no B chunks returned |
| AI prompt | inspect assembled prompt for B's identifiers (fixture canaries) | absent |
| Jobs | enqueue job with A tenant + B subject ID | handler finds nothing; job fails safely, audited |
| Files | request presigned URL for B's document ID; tamper with key | 404; signature invalid |
| Cache / SSE | A session subscribes; B event published | not received |
| Analytics | A dashboard totals equal A fixture counts exactly | reconciled |
| Role escalation | Agent calls owner-only endpoints; Manager invites Owner | 403 |
| Webhook | Meta payload for B's phone_number_id | stored under B only |
| Webhook (mixed) | One payload with changes for A's and B's numbers plus an unknown number | Two route rows, each holding only its own tenant's changes; unknown change marked unroutable; A's handler never sees B's slice |
| Process privileges | As `app_runtime`: call `app.get_wa_token_material`, `app.route_webhook_event`; select `wa_credentials.token_ciphertext`; read `webhook_events` | All rejected with permission errors |
| Platform audit scope | As `app_platform`: read `audit_logs.metadata`, `ip_hash`, `target_id` or `SELECT *`, with and without a support session; call platform audit endpoints for a tenant whose audit metadata holds a canary | Permission errors for the restricted columns; allowed columns only; canary absent from every response |

Fixtures use **canary strings** (e.g. `CANARY-TENANT-B-7f3a`) in every B record. A global assertion fails any test where a canary appears in A's response, prompt or export.
