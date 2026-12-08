# 03 — Database Schema, ERD and Data Dictionary

Stage 0 deliverable · Status: **Draft for owner review** · Database: PostgreSQL 16+ with `pgvector`, `pgcrypto`, `citext`, `pg_trgm` · Revision 2 (8 Dec 2026): Flyway, JPA mapping rules (§8), framework tables (`event_publication`, `scheduled_tasks`), `job_dead_letters`, `idempotency_keys`; `sessions` renamed `user_sessions`. Schema otherwise unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): no nullable `tenant_id` (rule 8); `webhook_events` becomes a platform table with per-tenant `webhook_event_routes`; `wa_signup_sessions`; `audit_logs` / `platform_audit_logs` and `ai_eval_cases` / `platform_eval_cases` splits; `support_sessions` status and RLS; `task_dispatches` ledger; `job_dead_letters` uniqueness; `idempotency_keys.user_id NOT NULL`; AI debounce watermark columns; grants catalogue (§7).

## 1. Schema design rules

1. **Every tenant-owned table has `tenant_id uuid NOT NULL`**, even when a parent already implies the tenant. This makes RLS policies uniform and cheap (no joins in policies), and is the simplest correct choice.
2. **Composite foreign keys enforce same-tenant parent/child.** Every tenant-owned table has `UNIQUE (tenant_id, id)`. Children reference `(tenant_id, parent_id) → parent(tenant_id, id)`, so a row cannot point at another tenant's record even if application code is wrong.
3. **Uniqueness is tenant-scoped**, e.g. `UNIQUE (tenant_id, phone_e164)`, never global, except true platform identifiers (Meta `phone_number_id`, user email).
4. Table classes:
   - **Platform tables** (no tenant_id): users, plans, industry templates, feature flag definitions. Not readable by tenant roles except through controlled views/APIs.
   - **Tenant tables** (tenant_id + RLS). The great majority.
   - **Bridge tables**: `tenant_memberships` (tenant_id + user_id). (Revision 3: `webhook_events` is now a platform table without `tenant_id`; each tenant's part of a webhook is stored in the tenant table `webhook_event_routes`.)
5. All tables have `created_at`, `updated_at`, and `created_by` / `updated_by` where human-edited.
6. Enumerations use PostgreSQL `text` + `CHECK` constraints (easier migrations than enum types).
7. Indexes on tenant tables lead with `tenant_id`.
8. **No nullable `tenant_id`** (revision 3). Data that may belong either to a tenant or to the platform is split into a tenant table and a platform table (`audit_logs` / `platform_audit_logs`, `ai_eval_cases` / `platform_eval_cases`). This keeps one uniform RLS policy shape and a catalogue check without exceptions (04 §3, §4.5 f).
9. **Privileges are part of the schema.** Every table, column and function grant is written in the migration that creates the object and listed in the expected-grants file (04 §2.2).

## 2. ERD — Identity, tenancy and billing

```mermaid
erDiagram
    USERS ||--o{ TENANT_MEMBERSHIPS : has
    TENANTS ||--o{ TENANT_MEMBERSHIPS : has
    ROLES ||--o{ TENANT_MEMBERSHIPS : grants
    ROLES ||--o{ ROLE_PERMISSIONS : contains
    USERS ||--o{ USER_SESSIONS : has
    USERS ||--o{ MFA_FACTORS : has
    TENANTS ||--|| BUSINESS_PROFILES : has
    TENANTS ||--o{ INVITATIONS : issues
    INDUSTRY_TEMPLATES ||--o{ TENANTS : "seeded from"
    TENANTS ||--o{ SUBSCRIPTIONS : has
    PLANS ||--o{ SUBSCRIPTIONS : "priced by"
    PLANS ||--o{ PLAN_LIMITS : defines
    SUBSCRIPTIONS ||--o{ INVOICES : bills
    INVOICES ||--o{ PAYMENTS : "paid by"
    TENANTS ||--o{ USAGE_EVENTS : records
    TENANTS ||--o{ USAGE_COUNTERS : aggregates
    TENANTS ||--o{ AUDIT_LOGS : logs
    USERS ||--o{ PLATFORM_AUDIT_LOGS : "platform actions"
    TENANTS ||--o{ SUPPORT_SESSIONS : "accessed via"
    USERS {
      uuid id PK
      citext email UK
      text password_hash
      text status
      timestamptz email_verified_at
      bool is_platform_admin
    }
    TENANTS {
      uuid id PK
      text slug UK
      text status
      text timezone
      text default_language
      uuid industry_template_id FK
    }
    TENANT_MEMBERSHIPS {
      uuid id PK
      uuid tenant_id FK
      uuid user_id FK
      text role_key FK
      text status
    }
    SUBSCRIPTIONS {
      uuid id PK
      uuid tenant_id FK
      text plan_code FK
      text status
      date current_period_end
      date grace_until
    }
```

## 3. ERD — WhatsApp, messaging and CRM

```mermaid
erDiagram
    TENANTS ||--o{ WA_BUSINESS_ACCOUNTS : connects
    WA_BUSINESS_ACCOUNTS ||--o{ WA_PHONE_NUMBERS : owns
    WA_BUSINESS_ACCOUNTS ||--o{ WA_CREDENTIALS : "authenticated by"
    WA_BUSINESS_ACCOUNTS ||--o{ MESSAGE_TEMPLATES : has
    WA_PHONE_NUMBERS ||--o{ CONVERSATIONS : hosts
    CUSTOMERS ||--o{ CUSTOMER_IDENTITIES : "known as"
    CUSTOMERS ||--o{ CUSTOMER_CONSENTS : gives
    CUSTOMERS ||--o{ CONVERSATIONS : participates
    CUSTOMERS ||--o{ LEADS : becomes
    CUSTOMERS ||--o{ APPOINTMENTS : books
    CONVERSATIONS ||--o{ MESSAGES : contains
    MESSAGES ||--o{ MESSAGE_STATUS_EVENTS : tracks
    MESSAGES ||--o{ MEDIA_OBJECTS : attaches
    CONVERSATIONS ||--o{ CONVERSATION_ASSIGNMENTS : "assigned via"
    CONVERSATIONS ||--o{ INTERNAL_NOTES : annotated
    CONVERSATIONS }o--o{ TAGS : tagged
    CONVERSATIONS ||--o{ CONVERSATION_EVENTS : "audit trail"
    LEADS ||--o{ FOLLOW_UPS : schedules
    LEAD_STAGES ||--o{ LEADS : classifies
    WEBHOOK_EVENTS ||--o{ WEBHOOK_EVENT_ROUTES : "split per tenant"
    WEBHOOK_EVENT_ROUTES }o--|| WA_PHONE_NUMBERS : "resolved to"
    CONVERSATIONS {
      uuid id PK
      uuid tenant_id FK
      uuid customer_id FK
      uuid phone_number_id FK
      text status
      text owner
      int owner_version
      uuid assigned_user_id
      timestamptz last_inbound_at
      timestamptz service_window_expires_at
    }
    MESSAGES {
      uuid id PK
      uuid tenant_id FK
      uuid conversation_id FK
      text direction
      text sender_type
      text provider_message_id
      text type
      jsonb content
      text status
      text idempotency_key
    }
    CUSTOMERS {
      uuid id PK
      uuid tenant_id FK
      text display_name
      text phone_e164
      text preferred_language
    }
    LEADS {
      uuid id PK
      uuid tenant_id FK
      uuid customer_id FK
      uuid stage_id FK
      uuid owner_user_id
      jsonb fields
      date follow_up_on
    }
```

## 4. ERD — AI, knowledge and workflows

```mermaid
erDiagram
    TENANTS ||--o{ AI_ASSISTANTS : configures
    AI_ASSISTANTS ||--o{ AI_CONFIG_VERSIONS : versions
    AI_CONFIG_VERSIONS }o--|| MODEL_PROVIDER_CONFIGS : uses
    AI_ASSISTANTS }o--o{ KNOWLEDGE_COLLECTIONS : "may retrieve"
    CONVERSATIONS ||--o{ AI_RUNS : "answered by"
    AI_RUNS }o--|| AI_CONFIG_VERSIONS : "used config"
    AI_RUNS ||--o{ AI_RUN_CITATIONS : cites
    KNOWLEDGE_COLLECTIONS ||--o{ KNOWLEDGE_DOCUMENTS : holds
    KNOWLEDGE_DOCUMENTS ||--o{ DOCUMENT_VERSIONS : versions
    DOCUMENT_VERSIONS ||--o{ DOCUMENT_CHUNKS : "split into"
    KNOWLEDGE_COLLECTIONS ||--o{ QUICK_FACTS : holds
    TENANTS ||--o{ WORKFLOWS : defines
    WORKFLOWS ||--o{ WORKFLOW_VERSIONS : versions
    WORKFLOW_VERSIONS ||--o{ WORKFLOW_EXECUTIONS : runs
    WORKFLOW_EXECUTIONS ||--o{ WORKFLOW_STEP_EXECUTIONS : steps
    DOCUMENT_CHUNKS {
      uuid id PK
      uuid tenant_id FK
      uuid collection_id FK
      uuid document_version_id FK
      int ordinal
      text content
      text language
      vector embedding
      text embedding_model
      tsvector search_tsv
    }
    AI_RUNS {
      uuid id PK
      uuid tenant_id FK
      uuid conversation_id FK
      uuid config_version_id FK
      text provider
      text model
      int input_tokens
      int output_tokens
      int latency_ms
      text outcome
      numeric confidence
    }
    WORKFLOW_EXECUTIONS {
      uuid id PK
      uuid tenant_id FK
      uuid workflow_version_id FK
      text trigger_key UK
      text status
      timestamptz next_run_at
    }
```

## 5. Data dictionary

Column lists are abbreviated to the important fields. "T" = tenant-owned with RLS. Retention defaults are proposals pending decision **D-11**.

### 5.1 Platform & identity

| Table | Scope | Key columns | Constraints / indexes | Retention / deletion |
|---|---|---|---|---|
| `users` | Platform | id, email (citext), password_hash (argon2id), status (active/locked/disabled), email_verified_at, is_platform_admin, last_login_at | UK(email) | Anonymised 30 d after account deletion request |
| `user_sessions` | Platform | id, user_id, token_hash (SHA-256), active_tenant_id, factors (e.g. PASSWORD, TOTP), ip_hash, user_agent, created_at, last_seen_at, idle_expires_at, absolute_expires_at, revoked_at | UK(token_hash), IX(user_id) | Purge 30 d after expiry |
| `mfa_factors` | Platform | user_id, type (totp), secret_encrypted, recovery_codes_hash[] | | With user |
| `password_resets`, `email_verifications` | Platform | user_id, token_hash, expires_at, used_at | UK(token_hash) | Purge 7 d |
| `roles` | Platform | key (owner/manager/agent), name, is_system | PK(key) | Static |
| `permissions`, `role_permissions` | Platform | key (e.g. `conversation.reply`) | | Static, seeded by migration |
| `industry_templates` | Platform | id, key, name, version, default_intents, default_prompts, default_lead_fields, default_workflows (jsonb) | UK(key, version) | Versioned, never edited in place |
| `plans`, `plan_limits` | Platform | plan code, name, price_minor, currency, interval; limit key → value | UK(code) | Versioned; old plans retired not deleted |
| `feature_flags` | Platform | key, default, overrides (scope: plan/tenant) | | — |
| `platform_settings` | Platform | key, value | | Audited |

### 5.2 Tenancy

| Table | Scope | Key columns | Constraints / indexes | Retention |
|---|---|---|---|---|
| `tenants` | T (self) | id, slug, legal_name, status (trial/active/suspended/cancelled/archived), timezone, default_language, industry_template_id, onboarding_state jsonb, data_region | UK(slug); CHECK status | Archived tenants purged after D-11 period |
| `business_profiles` | T | tenant_id, display_name, description, address, contact_email, contact_phone, website, business_hours jsonb, after_hours_message | UK(tenant_id) | With tenant |
| `tenant_memberships` | T | tenant_id, user_id, role_key, status (active/suspended), invited_by | UK(tenant_id, user_id); IX(user_id) | Removed on offboarding; audit kept |
| `invitations` | T | tenant_id, email, role_key, token_hash, expires_at, accepted_at | UK(token_hash); partial UK(tenant_id, email) WHERE pending | Purge 30 d after expiry |
| `tenant_settings` | T | tenant_id, staff_visibility, ai_enabled, retention overrides, opt_out_keywords | UK(tenant_id) | With tenant |

### 5.3 WhatsApp

| Table | Scope | Key columns | Constraints / indexes | Retention |
|---|---|---|---|---|
| `wa_business_accounts` | T | tenant_id, waba_id, business_portfolio_id, status, connected_via (embedded_signup/manual), webhook_subscribed_at | **UK(waba_id) global** (a WABA can belong to only one tenant) | Kept while connected; disconnect retains history |
| `wa_phone_numbers` | T | tenant_id, waba_id FK, phone_number_id, display_phone, verified_name, quality_rating, messaging_limit_tier, status | **UK(phone_number_id) global**; used for webhook routing | — |
| `wa_credentials` | T | tenant_id, waba_account_id, token_ciphertext, token_dek_wrapped, kms_key_id, token_type, scopes, status, expires_at, rotated_at, revoked_at | No login role can SELECT the secret columns; `app_worker` may write them; material is read only through `app.get_wa_token_material()` (EXECUTE: `app_worker` only) — 04 §2.2, §3.1 | Destroyed on revoke + 30 d |
| `wa_signup_sessions` | T | tenant_id, state_hash, started_by_user_id, waba_id_hint, phone_number_id_hint, sealed_code (sealed with the worker's public key; api cannot open it), status (started/code_received/exchanging/connected/failed/expired), error_code, expires_at | UK(state_hash); sealed_code erased when the exchange finishes or the session expires | 30 d |
| `message_templates` | T | tenant_id, waba_account_id, name, language, category (marketing/utility/authentication), components jsonb, provider_template_id, status, rejection_reason | UK(tenant_id, waba_account_id, name, language) | — |
| `webhook_events` | **Platform** (revision 3; no `tenant_id`) | id, provider (meta/razorpay), dedupe_key, signature_valid, payload jsonb, received_at, routed_at, status (received/routed/partially_unroutable/unroutable), unroutable_count, route_attempts, last_error | UK(provider, dedupe_key); IX(status, received_at). Written only by `app.ingest_*_webhook()`, read only by `app.route_*_webhook()` (04 §3.2) | 30 d then purge (payload) |
| `webhook_event_routes` | T | tenant_id, webhook_event_id, routing_key (phone_number_id or WABA ID), payload_slice jsonb (**this tenant's changes only**), status (pending/processed/failed), processed_at, last_error | UK(webhook_event_id, tenant_id); inserted only by the routing function | 30 d then purge (payload_slice) |

### 5.4 Messaging & CRM

| Table | Scope | Key columns | Constraints / indexes | Retention |
|---|---|---|---|---|
| `customers` | T | tenant_id, display_name, phone_e164 (nullable), preferred_language, profile jsonb, is_blocked, merged_into_id | partial UK(tenant_id, phone_e164) WHERE phone not null; trigram IX(display_name) | Per D-11 (default 24 months inactivity) |
| `customer_identities` | T | tenant_id, customer_id, channel (whatsapp), provider_user_id (wa_id / business-scoped ID), phone_e164 | UK(tenant_id, channel, provider_user_id) | With customer |
| `customer_consents` | T | tenant_id, customer_id, purpose (service/utility/marketing), status (granted/revoked), source (inbound_message/form/staff/import), evidence jsonb, granted_at, revoked_at | IX(tenant_id, customer_id, purpose) | Kept 3 years after revocation (proof) — VERIFY with counsel |
| `conversations` | T | tenant_id, customer_id, phone_number_id, status (open/pending/resolved/closed), owner (ai/human/none), owner_version, assigned_user_id, ai_paused_until, last_message_at, last_inbound_at, last_inbound_message_id, ai_processed_watermark (last inbound message ID covered by an AI run; 09 §6.1), service_window_expires_at, language, summary | IX(tenant_id, status, last_message_at DESC); IX(tenant_id, assigned_user_id); partial UK one open conversation per (tenant, customer, phone_number) | Per D-11 (default 24 months) |
| `messages` | T | tenant_id, conversation_id, direction (in/out), sender_type (customer/ai/user/workflow/system), sender_user_id, provider_message_id (wamid), type (text/image/audio/video/document/location/template/interactive/reaction/unsupported), content jsonb, status (queued/sent/delivered/read/failed), error_code, idempotency_key, ai_run_id, reply_to_id | **UK(tenant_id, provider_message_id)**; **UK(tenant_id, idempotency_key)**; IX(tenant_id, conversation_id, created_at); FTS IX on text | Per D-11; candidate for monthly partitioning after 10M rows |
| `message_status_events` | T | tenant_id, message_id, status, provider_timestamp, error jsonb, pricing jsonb | UK(tenant_id, message_id, status) | 12 months |
| `media_objects` | T | tenant_id, message_id, provider_media_id, storage_key, mime_type, size_bytes, sha256, scan_status | storage_key prefixed `tenants/{tenant_id}/` | With message |
| `conversation_assignments` | T | tenant_id, conversation_id, assigned_user_id, assigned_by, reason, created_at, ended_at | | With conversation |
| `conversation_events` | T | tenant_id, conversation_id, type (takeover/return_to_ai/assigned/status_changed/escalated), actor, data | append-only | With conversation |
| `internal_notes` | T | tenant_id, conversation_id, author_user_id, body | | With conversation |
| `tags`, `conversation_tags` | T | tenant_id, name, color | UK(tenant_id, lower(name)) | — |
| `lead_stages` | T | tenant_id, name, position, is_won, is_lost | UK(tenant_id, name) | — |
| `lead_field_definitions` | T | tenant_id, key, label, type, options, required, pii_class | UK(tenant_id, key) | — |
| `leads` | T | tenant_id, customer_id, conversation_id, type (enquiry/order_intent/admission/booking), stage_id, owner_user_id, fields jsonb (validated against definitions), source, consent_status, follow_up_on, value_minor | IX(tenant_id, stage_id); IX(tenant_id, owner_user_id, follow_up_on) | Per D-11 |
| `follow_ups` | T | tenant_id, lead_id, due_at, assigned_user_id, status, note | IX(tenant_id, due_at) WHERE open | — |
| `appointments` | T | tenant_id, customer_id, lead_id, starts_at, ends_at, type, status, location, notes | IX(tenant_id, starts_at) | — |

### 5.5 AI & knowledge

| Table | Scope | Key columns | Constraints / indexes | Retention |
|---|---|---|---|---|
| `model_provider_configs` | Platform | id, provider, model, purpose (chat/embedding/classify), params, status | | — |
| `ai_assistants` | T | tenant_id, name, phone_number_id (nullable = default), active_config_version_id, status | UK(tenant_id, name) | — |
| `ai_config_versions` | T | tenant_id, assistant_id, version, tone, languages[], instructions, prohibited_actions[], escalation_rules jsonb, intents jsonb, extraction_schema jsonb, collection_ids[], confidence_threshold, model_config_id, created_by, published_at | UK(tenant_id, assistant_id, version); immutable once published | Kept for audit |
| `ai_runs` | T | tenant_id, conversation_id, trigger_message_id, input_watermark_message_id (UK(tenant_id, conversation_id, input_watermark_message_id): one run per debounce window, 09 §6.1), config_version_id, provider, model, input_tokens, output_tokens, latency_ms, outcome (replied/escalated/suppressed/failed/blocked), intent, confidence, error_code, cost_estimate_micros | IX(tenant_id, created_at) | 12 months (no full prompt stored by default) |
| `ai_run_citations` | T | tenant_id, ai_run_id, chunk_id, score | | With run |
| `knowledge_collections` | T | tenant_id, name, description, visibility | UK(tenant_id, name) | — |
| `knowledge_documents` | T | tenant_id, collection_id, title, source_type (upload/quick_fact/url-later), current_version_id, status, deleted_at | IX(tenant_id, collection_id) | Hard delete of content + chunks within 24 h of delete request |
| `document_versions` | T | tenant_id, document_id, version, storage_key, original_filename, mime_type, size_bytes, sha256, processing_state (uploaded/scanning/extracting/chunking/embedding/ready/failed), error, extracted_char_count | UK(tenant_id, document_id, version) | Old versions purged 30 d after superseded |
| `document_chunks` | T | tenant_id, collection_id, document_version_id, ordinal, content, token_count, language, embedding vector(N), embedding_model, search_tsv, metadata | HNSW IX(embedding vector_cosine_ops); IX(tenant_id, collection_id); GIN IX(search_tsv) | Deleted with version |
| `quick_facts` | T | tenant_id, collection_id, question, answer, is_active, valid_until, embedding | — | — |
| `ai_eval_cases` | T | tenant_id (**NOT NULL**), input, expected_behaviour, tags | tenant_isolation | — |
| `platform_eval_cases` | Platform | industry_template_key, input (synthetic only), expected_behaviour, tags | Never holds tenant data (review rule); SELECT for `app_worker`, DML for `app_platform` | — |

### 5.6 Workflows, billing, metering, audit, support

| Table | Scope | Key columns | Constraints / indexes | Retention |
|---|---|---|---|---|
| `workflows` | T | tenant_id, name, status (draft/active/paused), active_version_id, template_key | UK(tenant_id, name) | — |
| `workflow_versions` | T | tenant_id, workflow_id, version, definition jsonb (trigger, conditions, steps), published_at | immutable after publish | Kept |
| `workflow_executions` | T | tenant_id, workflow_version_id, trigger_key, subject_type/id, status (scheduled/running/waiting/succeeded/failed/cancelled), next_run_at, attempts, last_error | **UK(tenant_id, workflow_version_id, trigger_key)** = duplicate-trigger protection | 6 months |
| `workflow_step_executions` | T | tenant_id, execution_id, step_index, status, idempotency_key, output, error | UK(tenant_id, idempotency_key) | 6 months |
| `subscriptions` | T | tenant_id, plan_code, status (trialing/active/past_due/grace/cancelled/expired), interval, current_period_start/end, trial_ends_at, grace_until, cancel_at_period_end | partial UK one non-terminal subscription per tenant | 8 years (tax) — VERIFY |
| `invoices` | T | tenant_id, subscription_id, number, amount_minor, tax_minor, currency, status, gstin, issued_at | UK(number) | 8 years — VERIFY |
| `payments` | T | tenant_id, invoice_id, provider (razorpay), provider_order_id, provider_payment_id, amount_minor, status, method, verified_at | UK(provider, provider_payment_id) | 8 years — VERIFY |
| `usage_events` | T | tenant_id, metric (ai_request, ai_tokens, conversation, outbound_message, inbound_message, storage_bytes, seats), quantity, source_type/id, occurred_at | **UK(tenant_id, metric, source_type, source_id)** (idempotent metering) | 13 months |
| `usage_counters` | T | tenant_id, metric, period_start, quantity | UK(tenant_id, metric, period_start) | 13 months |
| `analytics_daily` | T | tenant_id, date (tenant tz), metric, dimension, value | UK(tenant_id, date, metric, dimension) | 25 months |
| `audit_logs` | T | id, tenant_id (**NOT NULL**), actor_user_id, actor_type (user/platform_admin/system), support_session_id, action, target_type/id, ip_hash, metadata (no secrets), created_at | Append-only: no UPDATE/DELETE grant to any login role, `BEFORE UPDATE` trigger rejects; purge only via `app.purge_audit_logs()`; IX(tenant_id, created_at). Policies in 04 §3.1; `app_platform` has column-level SELECT on non-sensitive columns only (not `target_id`, `ip_hash`, `metadata`; 04 §2.2) | 12 months online, 3 years archive (D-11) |
| `platform_audit_logs` | Platform | id, actor_user_id (nullable for anonymous), actor_type, action, target_type/id, ip_hash, metadata (no secrets), created_at | Same append-only rules; SELECT for `app_platform` only | Same as `audit_logs` |
| `support_sessions` | Platform-managed, tenant-scoped (`tenant_id NOT NULL`, RLS forced) | id, tenant_id, admin_user_id, reason, scope (read_only), status (pending_approval/active/denied/ended/expired), approved_by_user_id, approved_at, started_at, expires_at, ended_at | IX(tenant_id, status); policies in 04 §3.1 (tenant can read and approve; only `app_platform` creates) | 3 years |
| `support_tickets`, `support_ticket_comments` | T | tenant_id, subject, status, priority, created_by | | 3 years |
| `notifications` | T | tenant_id, user_id, type, payload, read_at | | 90 days |
| `event_publication` | Platform (framework-owned: Spring Modulith JDBC registry) | id, listener_id, event_type, serialized_event (**IDs only**), publication_date, completion_date, status / attempts (Modulith 2.x schema — VERIFY exact columns) | Created by Flyway, never by the app at startup | Completed rows purged/archived after 7 d |
| `scheduled_tasks` | Platform (framework-owned: db-scheduler) | task_name, task_instance, task_data (bytes; **IDs only**), execution_time, picked, picked_by, last_success, last_failure, consecutive_failures, last_heartbeat, version, priority (**only if** the pinned version's DDL includes it; 09 §4.4) | PK(task_name, task_instance); IX(execution_time) — per db-scheduler's PostgreSQL DDL (VERIFY for 16.x) | One-time rows deleted on completion |
| `task_dispatches` | Platform (IDs only) | task_name, instance_id, tenant_ref (optional tenant reference for operations, NULL for pre-tenant routing tasks; deliberately not named `tenant_id` because this is not a tenant table: no RLS, never exposed to tenant APIs), source_event_id, payload_hash, dispatched_at | **PK(task_name, instance_id)**: the durable dedupe ledger for once-only tasks (09 §2.3) | 30 days |
| `job_dead_letters` | Platform | task_name, instance_id, tenant_ref (optional, NULL for pre-tenant routing tasks; same naming reason), task_data (IDs only), error_class, error_message (redacted), attempts, first/last_failed_at, status (open/replayed/discarded), replay_count, resolved_by/at, resolution_note | **Partial UK(task_name, instance_id) WHERE status = 'open'** (makes dead-letter insertion idempotent, 09 §5); IX(status, last_failed_at); IX(tenant_ref) | 90 days |
| `idempotency_keys` | T | tenant_id, user_id (**NOT NULL**), key, request_hash (method + route + body), status (in_progress/completed), locked_until, response_status, response_body (no secrets), expires_at | **UK(tenant_id, user_id, key)**; composite FK (tenant_id, user_id) → tenant_memberships(tenant_id, user_id). Same key with a different request_hash → 422; concurrent duplicate while in_progress → 409. Only authenticated user requests use this table (webhooks dedupe in `webhook_events`; outbound sends use `messages.idempotency_key`). If machine API clients are added later, add `api_client_id` with a CHECK that exactly one actor column is set and `UNIQUE NULLS NOT DISTINCT` (PostgreSQL 15+) | 24 h |

## 6. Vector storage notes

- `embedding vector(1536)` assumes a 1536-dimension embedding model (e.g. OpenAI `text-embedding-3-small` — VERIFY current models and multilingual quality in Stage 6). The model name is stored per chunk. Changing models means re-embedding by collection, via a background job.
- HNSW index with cosine distance. Every query filters on `tenant_id` and `collection_id IN (…)`. RLS adds the tenant predicate regardless (see 04).
- Filtered ANN recall: with many tenants, filtering after an approximate HNSW search can return too few rows. Mitigation: pgvector ≥ 0.8 iterative index scans (`hnsw.iterative_scan`) (VERIFY version on chosen host), or exact search (no index) for small tenants. At MVP scale (≤ ~1M chunks) both are acceptable. Re-evaluate the case for a separate vector store only past ~5M chunks (BRD §9).
- Hybrid search: `search_tsv` uses the `simple` configuration (PostgreSQL has no Telugu stemmer), plus `pg_trgm` for romanised text.

## 7. Migration approach (Flyway)

- **Flyway SQL migrations** in `backend/app/src/main/resources/db/migration` (`V001__baseline.sql`, `V002__rls_helpers.sql`, …). Everything is written in reviewed SQL: tables, constraints, indexes, **RLS policies, grants, functions, triggers**, plus the framework tables (`event_publication`, `scheduled_tasks`).
- Hibernate never creates or alters schema: `spring.jpa.hibernate.ddl-auto=validate` (startup fails if entities and schema disagree). `spring.modulith.events.jdbc.schema-initialization.enabled=false` (VERIFY property name) and db-scheduler table creation disabled.
- Migrations run as a separate step with the `app_migrator` role (Flyway `spring.flyway.enabled=false` in the running app; a dedicated migrate job/CLI in CI/CD). The runtime role cannot run DDL.
- Each migration is forward-only in production, with a documented down/recovery note (playbook §8). Expand/contract for zero-downtime changes.
- CI runs migrations from scratch against Testcontainers PostgreSQL (pgvector image), then runs the RLS catalogue check, the **grants catalogue check** against `expected-grants.yaml` (04 §2.2) and the isolation suite.
- Seed data: platform roles, permissions, plans (placeholder quotas), industry templates. Pilot tenants are seeded **only** in dev/staging, as synthetic fixtures loaded by a script. They are never referenced in code.

## 8. JPA mapping rules (Spring Data JPA / Hibernate 7)

| Rule | Reason |
|---|---|
| Every tenant-owned entity has `@TenantId UUID tenantId` | Second isolation layer (04 §4.6) |
| Aggregates reference other aggregates **by ID only** (`UUID customerId`), not `@ManyToOne` | Avoids lazy-loading surprises, N+1 queries and conflicts between `@TenantId` and composite FK columns. Composite FKs are enforced by the DB. |
| Child collections inside an aggregate (e.g. workflow versions → steps as JSONB, document version → chunks managed by SQL) are kept small or handled by SQL | Chunks and messages are high-volume and use `JdbcClient` |
| `@Version` optimistic locking on mutable aggregates (conversations, leads, subscriptions, workflows) | Concurrent staff edits (Stage 7) |
| JSONB columns mapped with Hibernate's JSON support (`@JdbcTypeCode(SqlTypes.JSON)`) to Java records | Typed `content`, `fields`, `definition` |
| `vector` columns not mapped in JPA; read/written via `JdbcClient` + `com.pgvector.PGvector` | Hybrid search is native SQL anyway |
| `ddl-auto=validate`; no second-level/query cache for tenant entities | Schema owned by Flyway; no cache tenancy risk |
| Enum-like columns as `text` + CHECK, mapped with `@Enumerated(EnumType.STRING)` | Matches §1 rule 6 |
