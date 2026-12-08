# 09 — Event, Outbox and Background-Job Architecture

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): redesigned for Spring Boot with **Spring Modulith event publication registry** (transactional outbox) and **db-scheduler** (PostgreSQL-backed job execution). This replaces BullMQ + custom outbox. Decision **D-13, PENDING OWNER APPROVAL**. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): ingress-event exception and pre-tenant routing task (§1, §4.3); transaction boundaries and recovery for every failure point (§2.2); deterministic task-ID classes, dispatch ledger and collision handling (§2.3); atomic dead-lettering (§5); AI debounce protocol and concurrency test (§6.1); priority scheduling made optional (§4.4); fault-injection tests (§8).

## 1. Principles

1. **Atomicity through the event publication registry.** Business changes and the intent to do follow-up work commit in **one database transaction**: the business rows plus a row in `event_publication` (Spring Modulith's JDBC registry). Without a commit there is no event, and with a commit the event cannot be lost.
2. **Durable execution through db-scheduler.** Listeners turn events into db-scheduler **task instances** (`scheduled_tasks` table) with **deterministic instance IDs**. Workers poll PostgreSQL (`SELECT … FOR UPDATE SKIP LOCKED` style lock-and-fetch) and execute.
3. **At-least-once everywhere; exactly-once effects through idempotency.** Every listener and task handler is safe to run twice: unique constraints, idempotency keys, state checks, deterministic IDs, and the dispatch ledger (§2.3).
4. **Tenant context is mandatory** and carried explicitly in every tenant-scoped event and tenant task-data object (04 §4.4, §6). Payloads contain IDs only, no PII. **The only exception** is the two ingress events, `WebhookReceived` and `PaymentWebhookReceived`, which exist before the tenant is known. They implement the sealed `IngressEvent` interface, carry only the webhook event ID, and are processed exclusively through `PreTenantRoutingTask` (`webhook-route`, `payment-route`; §4.3). ArchUnit enforces both halves of this rule.
5. **No network calls inside DB transactions.** A handler reads in one transaction, calls the provider outside it, then writes in a new transaction with a version check.
6. **Failures are visible.** Exhausted retries go to `job_dead_letters`, which shows in the ops dashboard with alerting and an operator-controlled safe replay.
7. **No Redis on the job path.** PostgreSQL is the only store needed for correctness. Valkey is used for rate limits, pub/sub and cache.

## 2. End-to-end flow

```mermaid
sequenceDiagram
    autonumber
    participant S as Service (api or worker)
    participant DB as PostgreSQL
    participant L as Modulith listener (after commit, async)
    participant X as db-scheduler executor (worker)
    participant DLQ as job_dead_letters
    S->>DB: TX-A: BEGIN; set_config(tenant); business writes
    S->>DB: TX-A: publish event → INSERT event_publication
    S->>DB: TX-A: COMMIT
    L->>DB: TX-B: INSERT task_dispatches (once-only tasks) + scheduleIfNotExists(instanceId)
    L->>DB: TX-B: COMMIT
    L->>DB: TX-C: mark event_publication completed (Modulith; may or may not share TX-B, see §2.2)
    X->>DB: lock-and-fetch due executions
    X->>X: wrapper (TenantTask or PreTenantRoutingTask): validate data, bind context
    X->>DB: handler TX(s) — idempotent work
    alt success
      X->>DB: complete (one-time: delete row; coalescing tasks: completion protocol §6.1)
    else retryable failure
      X->>DB: reschedule with exponential backoff (attempt n)
    else non-retryable or max attempts
      X->>DLQ: TX-D: INSERT dead letter + remove execution + mark domain record failed
    end
    Note over L,DB: If the listener fails or the process dies before completion,<br/>the publication stays incomplete and is resubmitted by the<br/>worker's event-resubmission task (§5). The dispatch ledger makes resubmission a no-op.
```

### 2.1 Why two layers (registry + db-scheduler)?

| Need | Event publication registry | db-scheduler |
|---|---|---|
| Atomic with business TX | **Yes** (same TX) | Only if scheduling joins the Spring transaction — **Stage 1 experiment E-3** (§2.2) |
| Delayed execution (debounce, reminders, backoff) | No | **Yes** |
| Retries with backoff, max attempts, dead-execution recovery | Basic (resubmission) | **Yes** |
| Execution on worker only, cluster-safe | Listener runs in publishing process | **Yes** (polling + locking, heartbeats) |
| Recurring (cron) tasks, single execution cluster-wide | No | **Yes** |

Atomicity between business data and the intent to do work comes from the registry. The hand-off from registry to db-scheduler is made safe by the dispatch ledger and idempotent scheduling (§2.3), so correctness does **not** depend on the two layers sharing a transaction with the business write.

### 2.2 Transaction boundaries and recovery at every failure point (correction C-03)

**Transactions.**

| TX | Runs in | Contains | Connection |
|---|---|---|---|
| TX-A | api or worker, business code | Business writes + `event_publication` INSERT | Tenant pool, tenant context set at begin |
| TX-B | Listener (after TX-A commits, async, `REQUIRES_NEW`) | `task_dispatches` INSERT (once-only tasks) **and** `scheduleIfNotExists` | Same pool; tenant context from the event (`runWithoutTenant` for ingress events) |
| TX-C | Modulith, after the listener returns | Mark publication completed | Modulith-managed |
| TX-H | Handler (worker) | Domain work, in one or more short transactions | Worker tenant pool |
| TX-D | Failure handler (worker) | `job_dead_letters` INSERT + execution removal + domain record marked failed | Worker tenant pool |
| TX-R | Replay (api, `app_platform`) | Dead letter → `replayed`, ledger INSERT for the replay ID, `scheduleIfNotExists` for the replay instance | Platform pool |

**How TX-B, TX-D and TX-R become atomic.** db-scheduler is given the pool's DataSource wrapped in Spring's `TransactionAwareDataSourceProxy`, with the scheduler configured **not to commit** connections whose auto-commit is off (db-scheduler `commitWhenAutocommitDisabled(false)`; exact option name VERIFY in E-3). Inside a Spring transaction, db-scheduler's statements then run on the transaction's connection and commit or roll back with it. Outside a Spring transaction (normal polling, heartbeats), the proxy returns ordinary auto-commit connections. **Stage 1 experiment E-3 must prove this**: a rollback of TX-B must leave neither a ledger row nor a `scheduled_tasks` row. If E-3 fails, the fallback below applies and D-13 is re-presented to the owner with the result.

**Assumption about TX-C.** Whether Modulith marks completion inside the listener's transaction is version-dependent and unverified. The design assumes the **worst case: TX-C is separate and can fail after TX-B commits.**

| # | Failure point | State after failure | Recovery | Duplicate effect possible? |
|---|---|---|---|---|
| FP-01 | TX-A fails or rolls back | Nothing committed | Caller gets an error (API) or the task retries (worker) | No |
| FP-02 | TX-A commits; process dies before the listener runs | Publication incomplete | `event-resubmission` (worker, every 1 min) resubmits publications incomplete for > 1 min → listener runs → TX-B | No |
| FP-03 | TX-B fails (DB error, constraint, crash before commit) | TX-B rolled back: no ledger row, no task; publication incomplete or failed | Resubmission → TX-B again | No |
| FP-04 | **TX-B commits; TX-C (completion) fails or the process dies** | Task scheduled (and possibly already executed and deleted); ledger row present; publication incomplete | Resubmission → listener → ledger INSERT conflicts → listener returns without scheduling → TX-C marks completed | **No** for once-only tasks (ledger). Coalescing tasks may get one extra run, which the watermark turns into a no-op (§6.1) |
| FP-05 | Listener receives a duplicate event (resubmission race, duplicate publish) | — | Same as FP-04: ledger conflict → no-op | No |
| FP-06 | Ledger conflict with a **different payload hash** | — | Indicates an instance-ID derivation bug: do not schedule; log error, raise alert, leave publication failed for investigation | No (fails safe) |
| FP-07 | Worker crashes mid-handler | Execution row picked with stale heartbeat | db-scheduler dead-execution detection re-runs it | Prevented by handler idempotency (§6) |
| FP-08 | Handler's domain TX commits; removing the execution row fails | Execution row still present | Task re-runs; state check finds work done → completes | No |
| FP-09 | External call succeeds; write-back TX fails (e.g. Meta accepted a send) | Domain record in `sending` state, no provider ID | Retry sees `sending` without provider ID → marks `unknown`, **no blind resend**; reconciled by status webhook or a delayed check task | No (send is never repeated blindly) |
| FP-10 | Retryable failure | — | db-scheduler reschedules the same row with backoff (single UPDATE) | Handler idempotency |
| FP-11 | Final failure; TX-D fails before commit | Execution row unchanged | db-scheduler treats it as a failed execution and the failure handler runs again; TX-D retried | No |
| FP-12 | Fallback mode only (E-3 negative): dead-letter INSERT committed, execution removal fails | Open dead letter + execution row | Next run fails again; dead-letter INSERT conflicts on the partial unique key (no-op); removal retried. `dead-letter-alert` also removes executions that have an open dead letter | At most one extra handler run (idempotent) |
| FP-13 | Replay: TX-R fails | Dead letter still `open` | Operator retries; ledger and `scheduleIfNotExists` make retries safe | No |
| FP-14 | Resubmission storm (systemic listener failure) | Many incomplete publications | Resubmission batch ≤ 500 per run; after 10 attempts a publication is reported in the ops view and alerted, not retried forever | No |
| FP-15 | PostgreSQL unavailable | Nothing commits | Webhooks get 5xx and Meta retries later (VERIFY retry window); executors pause and resume automatically | No |

**Fallback if E-3 fails** (db-scheduler cannot join Spring transactions): TX-B becomes "schedule, then insert ledger row" (two auto-commit steps), and TX-D becomes "insert dead letter, then remove execution". A crash between the steps can cause at most one extra execution, which handler idempotency absorbs (FP-12). The ledger still blocks re-dispatch after any later resubmission.

### 2.3 Deterministic task IDs: uniqueness and collision handling (correction C-03)

**Uniqueness.** db-scheduler enforces `PRIMARY KEY (task_name, task_instance)` on `scheduled_tasks`, but a one-time task's row is **deleted on completion**. Deterministic IDs therefore deduplicate only while an instance is pending. A durable ledger closes the gap:

- `task_dispatches` (platform table, IDs only): `PRIMARY KEY (task_name, instance_id)`, plus `source_event_id`, `payload_hash` and `dispatched_at`, kept 30 days (longer than the resubmission window and Meta's redelivery window; VERIFY the latter).
- **ID format:** `{tenantId}:{subjectId}[:{discriminator}]` for tenant tasks; `{webhookEventId}` for pre-tenant routing tasks. Components are UUIDs or fixed lowercase literals, `:`-separated, ≤ 200 characters (the column limit is VERIFY in E-0). IDs are produced only by `TaskIds` factory methods (ArchUnit: no ad-hoc string building).

**Task classes.** Every task in §3 declares one:

| Class | Examples | Dispatch rule | Meaning of an ID collision |
|---|---|---|---|
| **Once-only** | webhook-route, webhook-process, message-send, media-download, kb-ingest, kb-delete, workflow-dispatch, workflow-step, notify, billing-webhook, export-generate, wa-signup-complete | Ledger INSERT + `scheduleIfNotExists` in TX-B. On ledger conflict with the same payload hash: no-op (duplicate). With a different hash: FP-06 | Duplicate delivery of the same work → ignored |
| **Coalescing** | ai-respond, conversation-summary | No ledger. `scheduleIfNotExists` under the conversation lock (§6.1) | Work already pending for the subject → intentionally merged; correctness comes from the watermark, not the ID |
| **Recurring** | §3 recurring table | Registered at startup with fixed IDs | None (one row per recurring task) |
| **Replay** | `{instanceId}:replay:{n}` | Ledger INSERT in TX-R; `n` = the dead letter's `replay_count` + 1 | Double-clicked replay → second one is a no-op |

Retries never create new IDs: db-scheduler reschedules the same row. Re-running work that legitimately has to run again (for example re-ingesting a document after a parser upgrade) uses a **new subject ID** (a new `document_version`), never a reused ID.

## 3. Event and task catalogue

| Event (publisher module) | Listener (module) | db-scheduler task | Class | Instance ID | Retry policy | Notes |
|---|---|---|---|---|---|---|
| `WebhookReceived` (whatsapp; **ingress, no tenant**) | whatsapp | `webhook-route` (**pre-tenant**, §4.3) | Once-only | `{webhookEventId}` | 8 attempts, 5 s → 30 min backoff | Calls `app.route_webhook_event()` only; schedules `webhook-process` per tenant route |
| — (from webhook-route) | — | `webhook-process` | Once-only | `{tenantId}:{routeId}` | 8 attempts, 5 s → 30 min | Tenant task: normalises its route's payload slice, persists messages/statuses |
| `MessageReceived` (messaging) | assistant | `ai-respond` | Coalescing | `{tenantId}:{conversationId}` at now + 3 s | 2 attempts; then escalate to human | Debounce protocol §6.1 |
| `MessageReceived` (messaging) | workflows | `workflow-dispatch` | Once-only | `{tenantId}:{messageId}:msg` | 5 | Matches active workflows |
| `InboundMediaReceived` (messaging) | messaging | `media-download` | Once-only | `{tenantId}:{mediaObjectId}` | 5 | Allow-listed Meta hosts; scan; store |
| `OutboundMessageCreated` (messaging) | messaging | `message-send` | Once-only | `{tenantId}:{messageId}` | 5 on retryable codes; ambiguous timeout → `unknown` + reconcile | Pre-send policy gate re-checked at execution |
| `DocumentUploaded` (knowledge) | knowledge | `kb-ingest` | Once-only | `{tenantId}:{documentVersionId}` | 3 per stage | Staged pipeline; state machine on `document_versions` (07 §8) |
| `DocumentDeleted` (knowledge) | knowledge | `kb-delete` | Once-only | `{tenantId}:{documentId}:delete` | 5 | Objects, chunks, citations |
| `LeadCreated` / `LeadStageChanged` / `AppointmentCreated` / `ConversationEscalated` | workflows, notifications, analytics | `workflow-dispatch`, `notify` | Once-only | `{tenantId}:{eventId}:{listener}` | 5 | |
| — (from workflow-dispatch) | — | `workflow-step` | Once-only | `{tenantId}:{executionId}:{stepIndex}` | per step (default 3) | Delays = scheduled time |
| `WhatsAppSignupCodeReceived` (whatsapp) | whatsapp | `wa-signup-complete` | Once-only | `{tenantId}:{signupSessionId}` | 3, short backoff (the code is short-lived) | Worker opens the sealed code, exchanges it, stores the encrypted token (06 §3) |
| `WhatsAppSyncRequested` / `TemplateSubmitted` / `DisconnectRequested` (whatsapp) | whatsapp | `wa-account-sync`, `wa-template-submit`, `wa-disconnect` | Once-only | `{tenantId}:{requestId}` | 5 | All Graph calls with tenant tokens run in the worker (06 §4) |
| `PaymentWebhookReceived` (billing; **ingress, no tenant**) | billing | `payment-route` (**pre-tenant**) | Once-only | `{webhookEventId}` | 8 | Calls `app.route_payment_webhook()`; schedules `billing-webhook` |
| — (from payment-route) | — | `billing-webhook` | Once-only | `{tenantId}:{paymentEventId}` | 8 | Razorpay event ID dedupe first |
| `ExportRequested` (crm) | crm | `export-generate` | Once-only | `{tenantId}:{exportId}` | 2 | |
| `ConversationActivity` (messaging) | assistant | `conversation-summary` | Coalescing | `{tenantId}:{conversationId}:summary` | 3 | Every 10 messages |

**Recurring tasks** (db-scheduler recurring, single run cluster-wide):

| Task | Schedule | Purpose |
|---|---|---|
| `event-resubmission` | every 1 min | Resubmit incomplete/failed publications older than 1 min (§2.2, §5) |
| `webhook-reconcile` | every 5 min | Webhook events still `received` after 5 min, or routes still `pending` after 10 min → re-schedule `webhook-route` / `webhook-process` (ledger-safe) and alert |
| `ai-respond-sweep` | every 1 min | Backstop for the debounce protocol: conversations in AI mode with `last_inbound_message_id` > `ai_processed_watermark` for > 30 s and no pending `ai-respond` → schedule one (§6.1) |
| `workflow-scheduler` | every 1 min | Due follow-ups/reminders (`next_run_at ≤ now`) → `workflow-step` |
| `metering-aggregate` | every 5 min | `usage_events` → `usage_counters`; quota alerts 80/100 % |
| `analytics-rollup` | hourly + 01:00 tenant-local | Per-tenant daily metrics |
| `billing-lifecycle` | daily | Trials, renewals, grace, suspension, reminders |
| `billing-reconcile` | daily | Razorpay payments vs local, last 7 days |
| `whatsapp-sync` | daily | Templates, quality, token health |
| `retention-purge` | nightly | Per-tenant retention; webhook payloads; sessions; completed publications; ledger rows > 30 d; audit purge function |
| `dead-letter-alert` | every 5 min | Alert on new dead letters or stuck executions; remove executions that already have an open dead letter (FP-12) |

## 4. Execution model

### 4.1 Processes

- **`api` profile:** publishes events, runs the after-commit Modulith listeners that **schedule** tasks, but has db-scheduler **execution disabled** (scheduler client only). Connects as `app_runtime` (04 §2).
- **`worker` profile:** db-scheduler executors enabled, plus the recurring tasks and resubmission. Listener beans exist here too (same codebase), so resubmitted publications are processed by the worker. Connects as `app_worker`.

### 4.2 `TenantTask` handler wrapper

Every tenant task handler extends a common wrapper that:

1. Deserialises task data, a small record such as `(tenantId, subjectId, correlationId, attemptHint)`, and validates it. **`tenantId` is required**; a missing or nil tenant ID is a non-retryable error (dead letter).
2. Restores MDC (`correlationId`, `tenantId`, `task`, `instanceId`).
3. Loads the tenant status. If it is suspended/archived and the task is not billing/retention, the task completes as `skipped` and is audited.
4. Applies the per-tenant concurrency semaphore (04 §6). If at the cap, it reschedules after 2–5 s and returns.
5. Calls the handler inside `TenantContext.runAs(...)`. Handlers open their own short transactions through the tenant transaction manager (04 §4).
6. Classifies exceptions into `RetryableException`, `NonRetryableException` or unknown (treated as retryable).

### 4.3 `PreTenantRoutingTask` wrapper (correction C-01)

Used **only** by `webhook-route` and `payment-route`. It differs from `TenantTask` as follows:

| Aspect | `TenantTask` | `PreTenantRoutingTask` |
|---|---|---|
| Task data | `(tenantId, subjectId, correlationId, …)`; tenantId required | `(webhookEventId, correlationId)` only; a `tenantId` field is **rejected** |
| Tenant context | Bound with `TenantContext.runAs(tenantId)` | Runs inside `TenantContext.runWithoutTenant("webhook-routing")`: RLS shows **zero rows** on all tenant tables |
| Data access | Repositories, `JdbcClient`, module APIs of its own module | Only the `RoutingGateway` bean, which exposes one method per routing function (`route(webhookEventId)` → `List<(tenantId, routeId)>`). No repositories, `EntityManager`, `JdbcClient` or other module APIs (ArchUnit rule on subclasses and their dependencies) |
| Database privilege | Tenant DML under RLS | EXECUTE on `app.route_webhook_event()` / `app.route_payment_webhook()` (granted to `app_worker` only) |
| Output | Domain writes; follow-up events | **Only** scheduling `webhook-process` / `billing-webhook` tasks with `(tenantId, routeId)` through `TaskIds` (once-only class, ledger-protected) |
| Tenant status checks, semaphore | Yes | No (no tenant yet); the routed tenant task performs them |
| Payload visibility | Its tenant's data | **None**: the function returns IDs only and the raw payload never enters JVM memory in this task |
| Failure | Dead letter with `tenant_ref` set | Dead letter with `tenant_ref` NULL; the event stays `received` and is alerted (`webhook-reconcile`) |

Idempotency: the routing function returns the existing routes when called again, and the follow-up tasks are ledger-protected. A crash between routing and scheduling is therefore recovered by simply re-running the task (FP-07).

### 4.4 Latency and throughput settings (VERIFY property names for the pinned db-scheduler version)

| Setting | Value | Reason |
|---|---|---|
| Polling strategy | lock-and-fetch (PostgreSQL `SKIP LOCKED`) | Efficient multi-instance polling |
| Polling interval | 1 s | AI reply latency target p95 < 12 s |
| Immediate execution | enabled | Tasks due "now" run without waiting for the next poll on the scheduling instance (worker-scheduled tasks) |
| Threads per worker | 20 (virtual-thread friendly; tune) | IO-bound handlers |
| Heartbeat / dead-execution detection | default (minutes) | A crashed worker's picked tasks are detected and re-executed (at-least-once) |
| Low-priority isolation (**default**) | `kb-ingest`, `export-generate`, `analytics-rollup` and `conversation-summary` share a per-worker semaphore capped at 25 % of executor threads; when full, the handler reschedules itself 5–10 s later | Keeps capacity free for ai-respond, message-send and webhook tasks **without depending on priority support** |
| Priority (**optional**) | ai-respond, message-send, webhook-route/process high; others low | **Off** unless the pinned db-scheduler version is proven to support it (Stage 1 optional experiment E-8: the `priority` column exists in its DDL and high-priority executions are fetched first under load). Until then the `priority` column is not created and no code depends on it |

Capacity check: MVP target ≈ 50k inbound/day, i.e. about 0.6/s average with peaks of tens per second. Each inbound message produces ~4–5 task executions (route, process, ai-respond, send, workflow). A PostgreSQL-backed scheduler on a small managed instance handles this comfortably. Re-evaluate at roughly 100× volume (risk R-15 tracking).

## 5. Failure handling, recovery and dead letters

The full failure-point table is §2.2. Summary by mechanism:

| Failure | Mechanism | Outcome |
|---|---|---|
| Listener throws (e.g. DB blip) | TX-B rolls back; publication remains incomplete (Modulith 2.x marks it **failed**) | `event-resubmission` resubmits failed/incomplete publications older than 1 min. Ledger makes it idempotent. After 10 resubmissions → alert + ops view (VERIFY failed-publication API in the pinned Modulith version) |
| Process dies after commit, before listener | Publication incomplete | Same resubmission path |
| Scheduling committed, completion not recorded | Publication incomplete | Resubmission → ledger conflict → no-op → completion recorded (FP-04) |
| Handler throws retryable error | db-scheduler failure handler: exponential backoff with jitter, capped per task (table §3) | Rescheduled; attempt count in execution row |
| Handler throws non-retryable (policy error, validation, 4xx from Meta that won't change) | Custom failure handler → TX-D | Immediate dead letter, with the domain record marked failed and its reason |
| Max attempts exceeded | Custom failure handler → TX-D | Dead letter + execution removed **atomically** (TX-D joins the Spring transaction through the transaction-aware DataSource; E-4). Fallback ordering and idempotent insert: FP-12 |
| Worker crash mid-execution | db-scheduler dead-execution detection (missed heartbeats) | Re-executed; idempotency prevents duplicate effects |
| Ambiguous provider timeout on send | `message-send` marks message `unknown`, no blind retry | Reconciled by status webhook, or by a delayed check task |
| Poison payload (cannot deserialise) | Non-retryable | Dead letter with raw task data (IDs only) |
| PostgreSQL outage | Webhooks receive 5xx and Meta retries later (VERIFY retry window); executors pause | Recovery is automatic when the DB returns; alerts fire |
| Valkey outage | Rate limiting **fails closed for AI/outbound** (pause, retry later) and **fails open for login throttling with a local in-memory fallback**; SSE degrades to polling | Jobs unaffected (not on job path) |

**TX-D in detail** (custom db-scheduler failure handler, worker):

```text
BEGIN  (Spring transaction on the worker tenant pool; tenant context from task data,
        or runWithoutTenant for pre-tenant tasks)
  INSERT INTO job_dead_letters (...) ON CONFLICT (task_name, instance_id) WHERE status = 'open' DO NOTHING
  mark the domain record failed (e.g. messages.status = 'failed', reason)       -- tenant tasks only
  executionOperations.remove()   -- db-scheduler statement on the same connection (proxy)
COMMIT
```

### 5.1 `job_dead_letters` (platform table, IDs only)

`id, task_name, instance_id, tenant_ref (NULL for pre-tenant tasks; platform table, so not named `tenant_id`), task_data (jsonb, IDs only), error_class, error_message (redacted, truncated), attempts, first_failed_at, last_failed_at, status (open/replayed/discarded), replay_count, resolved_by, resolved_at, resolution_note`, with a partial unique key on `(task_name, instance_id) WHERE status = 'open'`.

- **Ops dashboard** (`/platform/ops/dead-letters`): filter by task/tenant/age. Actions: **replay** (TX-R schedules a new instance `{instanceId}:replay:{n}` after the operator confirms; ledger and idempotency keys keep the domain effect safe) or **discard** with a mandatory note. Both actions are audited.
- Tenant-facing views show the **domain** failure (e.g. "message failed: outside 24 h window", "document failed: encrypted file"), never the dead-letter internals.

### 5.2 Cleanup

Completed publications are deleted or archived after 7 days (Modulith completion mode — VERIFY property). Ledger rows are deleted after 30 days. Dead letters are kept 90 days. One-time executions are deleted on completion by db-scheduler.

## 6. Idempotency patterns by task

| Task | Idempotency mechanism |
|---|---|
| webhook-route | `webhook_events` UK(provider, dedupe_key); routing function returns existing routes on re-run; ledger for follow-up tasks |
| webhook-process | Route row status; `messages` UK(tenant_id, provider_message_id); status precedence |
| ai-respond | Conversation lock + watermark protocol (§6.1); `ai_runs` UK(tenant_id, conversation_id, input_watermark_message_id); the outbound message uses idempotency key `ai:{aiRunId}` |
| message-send | Skip if `provider_message_id` already set; key `messages.idempotency_key`; `sending` without provider ID → `unknown` (FP-09) |
| kb-ingest | Version state machine; chunks keyed by (document_version_id, ordinal); embeddings keyed by chunk content hash |
| workflow-dispatch / step | UK(workflow_version_id, trigger_key); step `idempotency_key` |
| billing-webhook | UK(provider, event_id); payment state transitions are monotonic |
| wa-signup-complete | Signup session state machine (`code_received` → `exchanging` → `connected`/`failed`); sealed code erased after use; UK(waba_id) and UK(phone_number_id) |
| metering | `usage_events` UK(tenant_id, metric, source_type, source_id) |
| export-generate | Export row state; object key = export ID |

### 6.1 AI debounce protocol and concurrency test (correction C-06)

**Goal.** Several messages from a customer within a few seconds produce **one** AI reply that covers all of them. No inbound message is left without coverage while the conversation is in AI mode. Two AI runs for the same conversation never overlap.

**Protocol.**

1. *Schedule (TX-B of the `MessageReceived` listener):* `SELECT … FROM conversations WHERE id = ? FOR UPDATE` (the conversation lock), then `scheduleIfNotExists(ai-respond, {tenantId}:{conversationId}, now + 3 s)`. If an instance already exists (pending or running), nothing else happens. The message itself is already recorded in `conversations.last_inbound_message_id` by TX-A.
2. *Execute:* db-scheduler runs at most one execution per instance ID at a time, so runs for one conversation never overlap. The handler reads `w = last_inbound_message_id` in a short transaction, builds the prompt from messages up to `w`, calls the LLM outside any transaction, and writes the reply plus `ai_runs(input_watermark_message_id = w)` in a new transaction (unique key: a duplicate run for the same `w` is a no-op).
3. *Complete (custom completion handler, one transaction):* take the conversation lock; set `ai_processed_watermark = w`; if `last_inbound_message_id > w`, **reschedule this same execution** for now + 3 s; otherwise **remove** it. db-scheduler's remove/reschedule joins this transaction (E-3/E-4 mechanism).
4. *Why no message is lost:* steps 1 and 3 serialise on the conversation lock. If the listener goes first, the handler sees the new message in step 3 and reschedules. If the handler goes first, the row is removed before the listener's `scheduleIfNotExists`, which then creates a fresh instance.
5. *Backstop:* `ai-respond-sweep` (§3) covers the fallback mode (E-3 negative) and any unforeseen race; the test below must show it is **not** needed in normal mode (sweep count 0).

**Concurrency test (experiment E-5; tests D-1 … D-7; mandatory before Stage 5 exit, mechanism proven in Stage 1 with a sample coalescing task).**

| ID | Scenario | Pass condition |
|---|---|---|
| D-1 | Burst: 5 messages within 2 s | Exactly 1 `ai_runs` row and 1 outbound reply; prompt input covers all 5 message IDs |
| D-2 | Message arrives while the run is executing (test latch pauses the handler after reading `w`) | Run 1 covers messages ≤ `w`; the execution is rescheduled; run 2 covers the later message; 2 runs, 2 replies, no overlap |
| D-3 | Race at completion: latch holds the handler at the start of step 3 while a new message's listener runs, then the order is reversed (both orders tested) | In both orders, every inbound message is covered by exactly one run; sweep count 0 |
| D-4 | Two worker instances (two scheduler instances against one database) with 50 conversations × random bursts | No two runs for the same conversation overlap in time (checked from `ai_runs.started_at/finished_at`); every message covered exactly once |
| D-5 | Worker killed mid-run (dead-execution recovery) | The re-run produces at most one reply (`ai_runs` unique key and `ai:{aiRunId}` send key) |
| D-6 | Human takeover during a run | No AI reply is sent; the run is recorded `suppressed_takeover`; no further `ai-respond` scheduled while owner = human |
| D-7 | Randomised soak: 200 iterations with jittered timings (nightly; 20 iterations on every PR) | Zero uncovered messages, zero overlaps, zero duplicate replies, sweep count 0 |

Coverage is computed by a test oracle: for each conversation, the union of `(previous watermark, input_watermark_message_id]` ranges over all runs must equal the set of inbound message IDs, with no range overlap.

## 7. Scheduling semantics

Business-time logic ("remind at 10 am") is evaluated in the **tenant timezone** and stored as a UTC execution time. Recurring tasks run once cluster-wide (db-scheduler guarantees single execution per recurring task instance). Tenant-local rollups compute per tenant inside the task.

## 8. Testing

- Integration tests with Testcontainers PostgreSQL. db-scheduler runs in-process with a fast poll (≈100 ms) in tests.
- Spring Modulith `Scenario` API for "publish event → expect task scheduled/executed" (VERIFY API in the pinned Modulith version).
- **Fault-injection suite (experiments E-3 and E-4; acceptance criteria in 12 §2.1).** A test-only `FaultInjector` bean exposes named fault points (`after-tx-a-commit`, `in-tx-b-before-commit`, `after-tx-b-commit`, `before-completion`, `after-domain-commit`, `in-tx-d-before-commit`, `between-dead-letter-and-remove` in fallback mode). Each test kills the step (exception or simulated process stop by shutting down the scheduler/listener executor) and then lets recovery run.

| ID | Fault | Pass condition |
|---|---|---|
| FI-01 | Exception in TX-A | No publication, no task, no ledger row |
| FI-02 | Stop after TX-A commit, before the listener | Resubmission dispatches exactly one task within 2 resubmission cycles |
| FI-03 | Exception in TX-B before commit | No ledger row and no `scheduled_tasks` row (proves transaction participation); resubmission later dispatches exactly one |
| FI-04 | Stop after TX-B commit, before completion; let the task execute and be deleted; then resubmit | Exactly one execution of the handler's domain effect; publication finally completed; no second `scheduled_tasks` row |
| FI-05 | Same event published twice | One ledger row, one execution |
| FI-06 | Ledger conflict with a different payload hash | Nothing scheduled; alert metric incremented; publication left failed |
| FI-07 | Worker killed mid-handler | Dead-execution recovery re-runs; one domain effect |
| FI-08 | Domain commit succeeds, execution removal fails | Re-run detects completed work; one effect |
| FI-09 | Exception in TX-D before commit | No dead letter, execution still present; next attempt dead-letters exactly once |
| FI-10 | Max attempts reached | Exactly one open dead letter, zero `scheduled_tasks` rows for the instance, domain record marked failed, **all in one commit** (checked by observing both tables from a second connection at the fault point) |
| FI-11 | Replay twice in quick succession | One replay instance, one domain effect, dead letter `replayed` |
| FI-12 | Pre-tenant routing task crashes after routing, before scheduling | Re-run returns the same routes; exactly one `webhook-process` per route |

- Load test (Stage 11): webhook burst 50 msg/s for 10 min. Measure queue lag and p95 latency.
