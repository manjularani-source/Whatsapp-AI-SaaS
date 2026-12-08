# 16 — Architecture Correction Pass 1 (Revision 3)

Stage 0 deliverable · Status: **Draft for owner review** · Date: 8 Dec 2026 · Triggered by the owner's review findings on revision 2 (Spring Boot finalisation). Revision 3.1 adds two final, narrowly scoped findings (C-08, C-09); no redesign.

Scope: documentation only. No application code, no dependencies installed, no infrastructure, no commits, no branches. Stage 1 not started. **D-01, D-04 and D-13 remain PENDING OWNER APPROVAL**; every other decision, including the new D-31, remains pending.

## 1. Corrections and their reasons

| # | Review finding | Resolution | Changed sections |
|---|---|---|---|
| **C-01** | Every event must carry `tenant_id`, but the first webhook event cannot know its tenant | Made the exception explicit and narrow: two **ingress events** (`WebhookReceived`, `PaymentWebhookReceived`) in a sealed `IngressEvent` interface carry only the webhook event ID. They are consumed only by a restricted **`PreTenantRoutingTask`** (`webhook-route`, `payment-route`). It runs without tenant context, so RLS shows it zero tenant rows. It reaches data only through `RoutingGateway` → `app.route_webhook_event()`, which returns IDs only and writes a per-tenant `webhook_event_routes` row holding just that tenant's changes. The normal `TenantTask` takes over from there. Raw webhook rows are no longer readable by the api or worker roles | 04 §1 (layer 6), §3.1, §3.2, §6, §11; 09 §1, §2, §3, §4.3, §6, §8 (FI-12); 06 §2, §5; 02 §1, §8.1; 03 §1, §5.3 and ERD; 13 §2.3a; 10 T-04, T-37; 12 W-02, W-03 |
| **C-02** | api and worker shared one DB role; the API could in principle decrypt WhatsApp credentials | Separate roles **`app_runtime` (api)** and **`app_worker` (worker)** with separate credentials and pools, a minimum-grants matrix, an expected-grants CI check and a startup credential guard. Token material comes only from `app.get_wa_token_material()`, which **only `app_worker`** can execute. The master key and the signup-sealing private key exist only in the worker. Consequence: Embedded Signup completion and every Graph call that uses a tenant token run in the worker. The API seals the authorisation code for the worker, and the affected endpoints return `202 Accepted`. New decision **D-31** (pending) | 04 §1 (layer 6b), §2, §2.1, §2.2, §3, §3.1, §4.5 (h), §11; 03 §1 rule 9, §5.3, §7; 06 §3, §4, §7; 08 §1, §4; 02 §1; 10 diagram, T-03, T-07, T-08, T-40, T-41, §4; 11 §6; 12 F-06, AC1-3, AC1-13, W-05, W-09; 13 §1; 14 D-31 |
| **C-03** | Event-to-job reliability was under-specified | Defined transactions TX-A/B/C/H/D/R and a **failure-point table FP-01…FP-15**, each with recovery and duplicate-effect analysis. Introduced the **`task_dispatches` ledger** (PK task name + instance ID), because one-time task rows are deleted on completion, so deterministic IDs alone do not deduplicate after execution. Task classes (once-only, coalescing, recurring, replay) define what an ID collision means. Scheduling that succeeds while publication completion fails is handled by resubmission → ledger conflict → no-op. Dead-letter insertion and execution removal are atomic in **TX-D** through a transaction-aware DataSource (proven by E-4), with a documented fallback (idempotent insert on a partial unique key). Fault-injection suite **FI-01…FI-12** added | 09 §2, §2.1, §2.2, §2.3, §3, §5, §5.1, §5.2, §8; 03 §5.6; 04 §2.2; 10 T-38, T-39; 12 F-09, AC1-5, §2.1 (E-3, E-4), §4 |
| **C-04** | The transaction manager's same-connection guarantee was asserted, not specified | Specified the mechanism (`session.doWork` on the Hibernate session connection, the `ConnectionHolder` bound for the same `tenantDataSource`, `JdbcClient` on the same bean) and the required configuration (hold the connection until the transaction ends; no lazy proxy; auto-commit guard). Defined the **first-statement requirement** and how it is proved. Missing context now fails fast (`MissingTenantContextException`) unless `runWithoutTenant` is declared. `SUPPORTS`/`NOT_SUPPORTED`/`NEVER`/`NESTED` are forbidden. Tests **T-TX-01…10** cover `REQUIRES_NEW`, rollback, read-only, pooling, missing context and configuration guards | 04 §4.2, §4.2a, §4.3, §4.5; 10 T-33; 12 F-07, AC1-4, §2.1 (E-1) |
| **C-05** | RLS and grants for `audit_logs`, `support_sessions`, `ai_eval_cases` were unclear; `idempotency_keys.user_id` nullability and uniqueness unclear | New rule: **no nullable `tenant_id`**. `audit_logs` (tenant, NOT NULL) is split from `platform_audit_logs`, and `ai_eval_cases` (tenant) from `platform_eval_cases`. Each gets explicit policies, append-only enforcement and a purge function owned by `app_retention`. `support_sessions`: `tenant_id NOT NULL`, RLS forced, status column, tenant read and approve policies, creation by `app_platform` only. `idempotency_keys`: `user_id NOT NULL`, UK(tenant_id, user_id, key), composite FK to memberships, 409/422 semantics, and a documented path if machine clients are added later. `webhook_events` became a platform table | 03 §1 rules 8–9, §5.3, §5.5, §5.6, §7; 04 §3, §3.1, §4.5 (f); 08 §1; 10 T-20 |
| **C-06** | AI debounce concurrency was not testable as written; priority depended on an unverified feature | Specified the **lock + watermark protocol** (conversation lock serialises scheduling and completion; completion reschedules or removes in one transaction). `ai_runs` unique per watermark. `ai-respond-sweep` added as a backstop. Concurrency tests **D-1…D-7** with a coverage oracle. **Priority is now optional** (off until E-8 proves it). Low-priority work is isolated by a semaphore instead | 09 §3, §4.4, §6, §6.1; 03 §5.4, §5.5, §5.6 (`scheduled_tasks.priority` conditional); 10 T-39; 12 §2.1 (E-5, E-8), §4 |
| **C-07** | Version statuses disagreed between documents; GA and compatibility were implied without evidence | 02 §6.2 now separates **release evidence** (primary, secondary only, VERIFY) from **compatibility**, which no row claims until experiment **E-0** passes. Spring Boot 4.2 is marked "secondary only". Spring Modulith 2.2 GA is not verified. springdoc support for Boot 4.1/4.2 is VERIFY. D-04 no longer names 4.2.x as the baseline, and **D-30 is conditional** on five explicit checks plus E-0 | 02 §6.1, §6.2; 14 D-04, D-30; 12 prerequisites, §2.1 (E-0); Stage 0 report; PROJECT_STATUS |

| **C-08** (final) | 04 §4.4 said every event record carries `tenantId`, contradicting the ingress-event exception | §4.4 now says every **tenant-scoped** event carries `tenantId`, except the sealed ingress events `WebhookReceived` and `PaymentWebhookReceived`, which carry only the webhook event ID and are processed exclusively through `PreTenantRoutingTask`; the task-execution row distinguishes the two wrappers. §3.2, §6 and 09 §1 principle 4 use the same wording | 04 header, §3.2 (intro), §4.4 (two rows), §6 (first bullet); 09 §1 (principle 4) |
| **C-09** (final) | `app_platform` access to `audit_logs` was described as "metadata only" while relying on an RLS policy, which limits rows, not columns | No table-level SELECT for `app_platform`; column-level SELECT on `id, tenant_id, actor_type, actor_user_id, support_session_id, action, target_type, created_at` only. `target_id`, `ip_hash` and `metadata` are not readable, even during a support session. Negative integration test (i) and matrix row "Platform audit scope" added, including a canary check and the support-session case. `platform_audit_logs` unchanged | 04 header, §2.2 (`audit_logs` row), §3.1 (`audit_logs` row), §4.5 (test i), §11 (new row); 03 §5.6 (`audit_logs` row); 12 §2.1 (E-2 criteria) |

The earlier chat summary of revision 2 said Spring Boot 4.2.0 was "confirmed". That overstated the evidence: only secondary sources were found. The documents now say so consistently.

## 2. Critical experiments

Acceptance criteria for E-0 to E-8 are in [12 §2.1](12_backlog_and_dependencies.md). Summary:

| ID | Proves | Blocks |
|---|---|---|
| E-0 | Versions are GA (primary source) and compatible; settles D-30 | Everything in Stage 1 |
| E-1 | Tenant transaction manager (same connection, first statement, propagation, pooling) | Stage 2 |
| E-2 | Roles, grants, pre-tenant routing | Stage 2, Stage 4 |
| E-3 | Transactional scheduling + dispatch ledger | Stage 4 onward (all event-driven work) |
| E-4 | Atomic dead-lettering and recovery | Stage 4 onward |
| E-5 | Coalescing-task concurrency (AI debounce mechanism) | Stage 5 |
| E-6 | Contract generation pipeline | Stage 3 (first UI work) |
| E-7 | Child-JVM parsing (may move to the start of Stage 6 with approval) | Stage 6 |
| E-8 | db-scheduler priority (optional) | Nothing (priority stays off if it fails) |

## 3. Consistency checks run for this pass

| Check | Result |
|---|---|
| Relative markdown links in `docs/` and `PROJECT_STATUS.md` resolve | Pass (see the Stage 0 report for the run date) |
| Mermaid code fences balanced in every document | Pass |
| No remaining reference to the removed `app.resolve_tenant_by_phone_number_id()` or `app.get_wa_token()` | Pass |
| No statement that the api and worker share one DB role | Pass (only historical text in revision notes) |
| No document presents Spring Boot 4.2, Spring Modulith 2.2 or springdoc support as GA or compatible | Pass: 02 §6.2, 14 D-04/D-30, 12 E-0, Stage 0 report and PROJECT_STATUS agree |
| Every table with a `tenant_id` column has it NOT NULL. The platform tables `task_dispatches` and `job_dead_letters` carry an optional operational reference named `tenant_ref`, so the catalogue rule has no exceptions | Pass (03 §1 rule 8, §5.6) |
| Priority scheduling is not required anywhere | Pass (09 §4.4; 03 `scheduled_tasks` conditional column) |
| Decision status: D-01, D-04, D-13 "PENDING OWNER APPROVAL"; all others pending | Pass |
| Revision 3.1: no remaining statement that *every* event carries `tenantId` without the ingress exception; no claim of `app_platform` metadata-only audit access that rests on RLS alone | Pass |

## 4. Unresolved issues after this pass

1. **D-31 needs an owner decision.** It changes UX: WhatsApp connect, template submission, sync and disconnect become asynchronous (status shown via SSE or polling).
2. **Embedded Signup code lifetime** (VERIFY at Stage 4). If Meta's code expires very quickly, worker latency matters. Immediate execution and 1 s polling are expected to be enough. Stage 4 must measure it.
3. **db-scheduler transactional participation** (E-3) and **Modulith completion timing** (TX-C) are unverified. The design tolerates both outcomes, but the fallback allows at most one extra handler run per crash.
4. **Database connection budget** (~76 connections at launch) may require PgBouncer or a larger managed plan. VERIFY per plan; any cost increase goes back to the owner with D-14.
5. **Sealing library choice** for the signup code (X25519 sealed box or RSA-OAEP + AES-GCM) is left to Stage 4, with a licence check.
6. All other VERIFY items in 02 §6.2 remain open until E-0.
