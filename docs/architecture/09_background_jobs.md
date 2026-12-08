# 09 — Background-Job Architecture

Stage 0 deliverable · Status: **Draft for owner review** · Queue technology: BullMQ on Redis (decision D-13)

## 1. Principles

1. **Transactional outbox.** A job is never enqueued directly from a request that also writes to the DB. The request writes an `outbox` row in the same transaction. A relay (in the worker, polling with `FOR UPDATE SKIP LOCKED` every ~200 ms) pushes it to BullMQ and marks it dispatched. This removes "DB committed but job lost" and "job ran but DB rolled back" failures.
2. **At-least-once delivery + idempotent handlers.** Every handler is safe to run twice: unique constraints, idempotency keys, state checks.
3. **Tenant context is mandatory** for tenant jobs (see 04 §6). Payloads are Zod-validated and carry IDs, not data (no PII in Redis).
4. **Retries:** exponential backoff with jitter, then **dead-letter** (BullMQ failed set plus a `job_failures` record) shown in the ops dashboard with safe manual retry.
5. **Fairness:** per-tenant concurrency semaphores; global concurrency per queue.
6. **Observability:** each job logs `jobId`, `queue`, `tenantId`, `correlationId`, duration and outcome. Metrics cover queue depth, age of oldest job and failure rate, with alerts.

## 2. Queue catalogue

| Queue | Trigger | Handler summary | Idempotency | Retry / DLQ | Concurrency |
|---|---|---|---|---|---|
| `outbox.relay` | loop | Move outbox rows to queues | outbox row ID | n/a | 1 per worker |
| `webhook.meta` | webhook stored | Resolve tenant; normalise; upsert customer/conversation/message; apply statuses; emit events | webhook dedupe + message UK | 8 tries, 5 s → 30 min | 20 global, 5/tenant |
| `media.download` | inbound media | Fetch from Meta (allow-listed hosts), validate, scan, store | media_object state | 5 tries | 5 global |
| `ai.respond` | inbound msg (debounced 3 s, deterministic job ID per conversation) | Pipeline in 07 §3 | `ai:{trigger_message_id}` | 2 tries; then escalate to human | 10 global, 3/tenant |
| `message.send` | outbound row created | Policy gate → Meta send → store wamid | `messages.idempotency_key`, skip if wamid present | 5 tries on retryable codes; ambiguous → `unknown` + reconcile | token bucket per phone number |
| `conversation.summary` | every 10 msgs | Update rolling summary | version check | 3 | 2/tenant |
| `kb.ingest.*` (validate, scan, extract, chunk, embed, finalize) | upload confirmed | Pipeline in 07 §8 | per version state + chunk hash | 3 each; failed → visible error | 4 global, 1/tenant |
| `kb.delete` | delete request | Remove objects, chunks, citations | idempotent deletes | 5 | 2 |
| `workflow.dispatch` | domain events (message.received, lead.created, lead.stage_changed, appointment.created, conversation.escalated) | Match active workflows → create executions | `UK(workflow_version, trigger_key)` | 5 | 10 |
| `workflow.step` | execution scheduled / delay elapsed | Evaluate conditions; perform action (send template/text, notify staff, update lead, wait) | step `idempotency_key` | per-step policy (default 3) | 10, 3/tenant |
| `workflow.scheduler` | repeatable, every minute | Enqueue due follow-ups / reminders (`next_run_at <= now`) | execution UK | — | 1 (leader) |
| `billing.razorpay` | webhook stored | Verify, map event → payment/subscription transitions | event ID UK | 8 | 2 |
| `billing.lifecycle` | daily | Trial ends, renewals due, grace expiry, suspension, reminders | per tenant per day key | 3 | 1 |
| `metering.aggregate` | every 5 min | `usage_events` → `usage_counters`; quota alerts at 80 / 100 % | counter upsert | 3 | 1 |
| `analytics.rollup` | hourly + nightly | Per-tenant daily metrics (tenant timezone) | UK(tenant, date, metric, dim) | 3 | 2 |
| `notifications.email` | domain events | Send via email provider adapter | notification ID | 5 | 5 |
| `exports.generate` | user request | Build CSV/XLSX under tenant context → object storage | export ID | 2 | 1/tenant |
| `whatsapp.sync` | daily + on demand | Templates, number quality, token health | per account per run | 3 | 2 |
| `retention.purge` | nightly | Per-tenant deletion per retention policy; webhook payload purge; expired sessions/tokens | idempotent deletes | 3 | 1 |

## 3. Scheduling

BullMQ repeatable jobs run in the worker. Only one worker instance runs the schedulers (BullMQ ensures single scheduling per repeat key). Business-time logic (reminders, "send at 10 am") is evaluated in the **tenant timezone** and stored in UTC.

## 4. Process layout

- MVP: one `worker` deployment running all queues, with ≥ 2 replicas in production for availability.
- Later: split heavy queues (`kb.ingest.*`, document parsing) into a separate worker deployment with stricter CPU/memory limits and no outbound internet except provider APIs. The code stays the same; the queue sets are chosen by env var.

## 5. Failure handling summary

| Failure | Behaviour |
|---|---|
| Meta 5xx / timeout on send | Retry with backoff; ambiguous timeout → mark `unknown`, reconcile via status webhook; never double-send blindly |
| Meta policy errors (outside window, template paused, invalid number) | No retry; message `failed` with reason; staff notified; workflow step fails with reason |
| LLM timeout/outage | 1 retry → holding reply + escalate to human |
| Embedding rate limit | Backoff; document stays `embedding` with progress |
| Redis outage | API still accepts webhooks (outbox in Postgres); relay resumes when Redis returns |
| Postgres outage | Webhooks get 5xx → Meta retries later (VERIFY retry window); alerts fire |
| Poison message | DLQ after max attempts; visible in ops; replay after fix |
