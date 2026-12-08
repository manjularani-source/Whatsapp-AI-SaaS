# 09 — Event, Outbox and Background-Job Architecture

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): redesigned for Spring Boot with **Spring Modulith event publication registry** (transactional outbox) and **db-scheduler** (PostgreSQL-backed job execution). This replaces BullMQ + custom outbox. Decision **D-13, PENDING OWNER APPROVAL**.

## 1. Principles

1. **Atomicity through the event publication registry.** Business changes and the intent to do follow-up work commit in **one database transaction**: the business rows plus a row in `event_publication` (Spring Modulith's JDBC registry). Without a commit there is no event, and with a commit the event cannot be lost.
2. **Durable execution through db-scheduler.** Listeners turn events into db-scheduler **task instances** (`scheduled_tasks` table) with **deterministic instance IDs**. Workers poll PostgreSQL (`SELECT … FOR UPDATE SKIP LOCKED` style lock-and-fetch) and execute.
3. **At-least-once everywhere; exactly-once effects through idempotency.** Every listener and task handler is safe to run twice: unique constraints, idempotency keys, state checks, deterministic IDs.
4. **Tenant context is mandatory** and carried explicitly in every event and task-data object (04 §6). Payloads contain IDs only, no PII.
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
    S->>DB: BEGIN; set_config(tenant); business writes
    S->>DB: publish event → INSERT event_publication (same TX)
    S->>DB: COMMIT
    L->>DB: new TX: scheduleIfNotExists(task, instanceId = deterministic, data = IDs)
    L->>DB: mark event_publication completed (Modulith)
    X->>DB: lock-and-fetch due executions
    X->>X: TenantTask wrapper: validate data, bind TenantContext
    X->>DB: handler TX(s) — idempotent work
    alt success
      X->>DB: complete (one-time: delete row; recurring: reschedule)
    else retryable failure
      X->>DB: reschedule with exponential backoff (attempt n)
    else non-retryable or max attempts
      X->>DLQ: INSERT dead letter (same TX as removal)
    end
    Note over L,DB: If the listener fails or the process dies before completion,<br/>the publication stays incomplete/failed and is resubmitted by the<br/>worker's resubmission task (§5). The deterministic instanceId makes resubmission a no-op if the task already exists.
```

### 2.1 Why two layers (registry + db-scheduler)?

| Need | Event publication registry | db-scheduler |
|---|---|---|
| Atomic with business TX | **Yes** (same TX) | Only if scheduling joins the Spring transaction — plausible via the starter, **VERIFY** |
| Delayed execution (debounce, reminders, backoff) | No | **Yes** |
| Retries with backoff, max attempts, dead-execution recovery | Basic (resubmission) | **Yes** |
| Execution on worker only, cluster-safe | Listener runs in publishing process | **Yes** (polling + locking, heartbeats) |
| Recurring (cron) tasks, single execution cluster-wide | No | **Yes** |

The combination does **not depend** on the unverified db-scheduler transaction participation. Atomicity comes from the registry, and idempotent scheduling makes the hand-off safe. If Stage 1 verifies that db-scheduler joins the Spring transaction, simple cases may schedule directly inside the business transaction. The registry path remains the default.

## 3. Event and task catalogue

Instance IDs are deterministic, so duplicates collapse: `scheduleIfNotExists` (db-scheduler API, VERIFY exact method name) is a no-op if an instance with the same task name and ID exists.

| Event (publisher module) | Listener (module) | db-scheduler task | Instance ID | Retry policy | Notes |
|---|---|---|---|---|---|
| `WebhookReceived` (whatsapp) | whatsapp | `webhook-process` | `{webhookEventId}` | 8 attempts, 5 s → 30 min backoff | Resolves tenant, normalises, persists messages/statuses |
| `MessageReceived` (messaging) | assistant | `ai-respond` | `{tenantId}:{conversationId}` at now + 3 s | 2 attempts; then escalate to human | Debounce: one pending run per conversation; see §6 |
| `MessageReceived` (messaging) | workflows | `workflow-dispatch` | `{tenantId}:{messageId}:msg` | 5 | Matches active workflows |
| `InboundMediaReceived` (messaging) | messaging | `media-download` | `{tenantId}:{mediaObjectId}` | 5 | Allow-listed Meta hosts; scan; store |
| `OutboundMessageCreated` (messaging) | messaging | `message-send` | `{tenantId}:{messageId}` | 5 on retryable codes; ambiguous timeout → `unknown` + reconcile | Pre-send policy gate re-checked at execution |
| `DocumentUploaded` (knowledge) | knowledge | `kb-ingest` | `{tenantId}:{documentVersionId}` | 3 per stage | Staged pipeline; state machine on `document_versions` (07 §8) |
| `DocumentDeleted` (knowledge) | knowledge | `kb-delete` | `{tenantId}:{documentId}:delete` | 5 | Objects, chunks, citations |
| `LeadCreated` / `LeadStageChanged` / `AppointmentCreated` / `ConversationEscalated` | workflows, notifications, analytics | `workflow-dispatch`, `notify` | `{tenantId}:{eventId}:{listener}` | 5 | |
| — (from workflow-dispatch) | — | `workflow-step` | `{tenantId}:{executionId}:{stepIndex}` | per step (default 3) | Delays = scheduled time |
| `PaymentWebhookReceived` (billing) | billing | `billing-webhook` | `{webhookEventId}` | 8 | Razorpay event ID dedupe first |
| `ExportRequested` (crm) | crm | `export-generate` | `{tenantId}:{exportId}` | 2 | |
| `ConversationActivity` (messaging) | assistant | `conversation-summary` | `{tenantId}:{conversationId}:summary` | 3 | Every 10 messages |

**Recurring tasks** (db-scheduler recurring, single run cluster-wide):

| Task | Schedule | Purpose |
|---|---|---|
| `event-resubmission` | every 1 min | Resubmit incomplete/failed publications older than 1 min (§5) |
| `workflow-scheduler` | every 1 min | Due follow-ups/reminders (`next_run_at ≤ now`) → `workflow-step` |
| `metering-aggregate` | every 5 min | `usage_events` → `usage_counters`; quota alerts 80/100 % |
| `analytics-rollup` | hourly + 01:00 tenant-local | Per-tenant daily metrics |
| `billing-lifecycle` | daily | Trials, renewals, grace, suspension, reminders |
| `billing-reconcile` | daily | Razorpay payments vs local, last 7 days |
| `whatsapp-sync` | daily | Templates, quality, token health |
| `retention-purge` | nightly | Per-tenant retention; webhook payloads; sessions; completed publications |
| `dead-letter-alert` | every 5 min | Alert if new dead letters or stuck executions |

## 4. Execution model

### 4.1 Processes

- **`api` profile:** publishes events, runs the after-commit Modulith listeners that **schedule** tasks, but has db-scheduler **execution disabled** (scheduler client only).
- **`worker` profile:** db-scheduler executors enabled, plus the recurring tasks and resubmission. Listener beans exist here too (same codebase), so resubmitted publications are processed by the worker.

### 4.2 `TenantTask` handler wrapper

Every one-time task handler extends a common wrapper that:

1. Deserialises task data, a small record such as `(tenantId, subjectId, correlationId, attemptHint)`, and validates it.
2. Restores MDC (`correlationId`, `tenantId`, `task`, `instanceId`).
3. Loads the tenant status. If it is suspended/archived and the task is not billing/retention, the task completes as `skipped` and is audited.
4. Applies the per-tenant concurrency semaphore (04 §6). If at the cap, it reschedules after 2–5 s and returns.
5. Calls the handler inside `TenantContext.runAs(...)`. Handlers open their own short transactions through the tenant transaction manager (04 §4).
6. Classifies exceptions into `RetryableException`, `NonRetryableException` or unknown (treated as retryable).

### 4.3 Latency and throughput settings (VERIFY property names for db-scheduler 16.x)

| Setting | Value | Reason |
|---|---|---|
| Polling strategy | lock-and-fetch (PostgreSQL `SKIP LOCKED`) | Efficient multi-instance polling |
| Polling interval | 1 s | AI reply latency target p95 < 12 s |
| Immediate execution | enabled | Tasks due "now" run without waiting for the next poll on the scheduling instance (worker-scheduled tasks) |
| Threads per worker | 20 (virtual-thread friendly; tune) | IO-bound handlers |
| Heartbeat / dead-execution detection | default (minutes) | A crashed worker's picked tasks are detected and re-executed (at-least-once) |
| Priority | ai-respond, message-send, webhook-process high; kb-ingest, exports, analytics low | db-scheduler supports priority (VERIFY version) |

Capacity check: MVP target ≈ 50k inbound/day, i.e. about 0.6/s average with peaks of tens per second. Each inbound message produces ~3–4 task executions. A PostgreSQL-backed scheduler on a small managed instance handles this comfortably. Re-evaluate at roughly 100× volume (risk R-15 tracking).

## 5. Failure handling, recovery and dead letters

| Failure | Mechanism | Outcome |
|---|---|---|
| Listener throws (e.g. DB blip) | Publication remains incomplete (Modulith 2.x marks it **failed**) | `event-resubmission` resubmits failed/incomplete publications older than 1 min. Deterministic instance IDs make it idempotent. After 10 resubmissions → alert + ops view (VERIFY Modulith 2.2 failed-publication API). |
| Process dies after commit, before listener | Publication incomplete | Same resubmission path |
| Handler throws retryable error | db-scheduler failure handler: exponential backoff with jitter, capped per task (table §3) | Rescheduled; attempt count in execution row |
| Handler throws non-retryable (policy error, validation, 4xx from Meta that won't change) | Custom failure handler | Immediate dead letter, with the domain record marked failed and its reason |
| Max attempts exceeded | Custom failure handler | INSERT `job_dead_letters` + remove execution **in one transaction**; metric + alert |
| Worker crash mid-execution | db-scheduler dead-execution detection (missed heartbeats) | Re-executed; idempotency prevents duplicate effects |
| Ambiguous provider timeout on send | `message-send` marks message `unknown`, no blind retry | Reconciled by status webhook, or by a delayed check task |
| Poison payload (cannot deserialise) | Non-retryable | Dead letter with raw task data (IDs only) |
| PostgreSQL outage | Webhooks receive 5xx and Meta retries later (VERIFY retry window); executors pause | Recovery is automatic when the DB returns; alerts fire |
| Valkey outage | Rate limiting **fails closed for AI/outbound** (pause, retry later) and **fails open for login throttling with a local in-memory fallback**; SSE degrades to polling | Jobs unaffected (not on job path) |

### 5.1 `job_dead_letters` (platform table, IDs only)

`id, task_name, instance_id, tenant_id, task_data (jsonb, IDs only), error_class, error_message (redacted, truncated), attempts, first_failed_at, last_failed_at, status (open/replayed/discarded), resolved_by, resolved_at, resolution_note`.

- **Ops dashboard** (`/platform/ops/dead-letters`): filter by task/tenant/age. Actions: **replay** (schedules a new instance `{instanceId}:replay:{n}` after the operator confirms; idempotency keys keep the domain effect safe) or **discard** with a mandatory note. Both actions are audited.
- Tenant-facing views show the **domain** failure (e.g. "message failed: outside 24 h window", "document failed: encrypted file"), never the dead-letter internals.

### 5.2 Cleanup

Completed publications are deleted or archived after 7 days (Modulith completion mode — VERIFY property). Dead letters are kept 90 days. One-time executions are deleted on completion by db-scheduler.

## 6. Idempotency patterns by task

| Task | Idempotency mechanism |
|---|---|
| webhook-process | `webhook_events` UK(provider, dedupe_key); `messages` UK(tenant_id, provider_message_id); status precedence |
| ai-respond | One pending instance per conversation. On completion the handler compares the latest inbound message ID with the processed watermark, and **reschedules itself** if new messages arrived during execution (this closes the "scheduled while running" gap). The outbound message uses idempotency key `ai:{aiRunId}`. |
| message-send | Skip if `provider_message_id` already set; key `messages.idempotency_key` |
| kb-ingest | Version state machine; chunks keyed by (document_version_id, ordinal); embeddings keyed by chunk content hash |
| workflow-dispatch / step | UK(workflow_version_id, trigger_key); step `idempotency_key` |
| billing-webhook | UK(provider, event_id); payment state transitions are monotonic |
| metering | `usage_events` UK(tenant_id, metric, source_type, source_id) |
| export-generate | Export row state; object key = export ID |

## 7. Scheduling semantics

Business-time logic ("remind at 10 am") is evaluated in the **tenant timezone** and stored as a UTC execution time. Recurring tasks run once cluster-wide (db-scheduler guarantees single execution per recurring task instance). Tenant-local rollups compute per tenant inside the task.

## 8. Testing

- Integration tests with Testcontainers PostgreSQL. db-scheduler runs in-process with a fast poll (≈100 ms) in tests.
- Spring Modulith `Scenario` API for "publish event → expect task scheduled/executed" (VERIFY API in 2.2).
- Fault tests: listener failure → resubmission; worker killed mid-task → dead-execution recovery; duplicate event → single effect; max retries → dead letter; replay → no duplicate send.
- Load test (Stage 11): webhook burst 50 msg/s for 10 min. Measure queue lag and p95 latency.
