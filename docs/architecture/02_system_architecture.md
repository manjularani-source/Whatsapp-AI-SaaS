# 02 — System Architecture

Stage 0 deliverable · Status: **Draft for owner review**

## 1. Architectural style

**RECOMMENDATION:** a **modular monolith** in TypeScript, deployed as three processes from one codebase, as the BRD (§9) and playbook (§2) suggest:

| Process | Technology | Responsibility |
|---|---|---|
| `web` | Next.js (App Router) + React + TypeScript | Dashboard UI only. No business logic and no secrets; calls `api`. |
| `api` | NestJS on Node.js LTS | REST API, auth, webhooks (Meta, Razorpay), real-time push to dashboard. Webhooks are verified, persisted and acknowledged, then handed to queues. |
| `worker` | NestJS standalone application (same modules as `api`) | All asynchronous work: inbound processing, AI, sending, document ingestion, workflows, billing reconciliation, retention, rollups. |

Shared infrastructure: **PostgreSQL 16+ with pgvector**, **Redis-compatible store** (queues, rate limits, pub/sub, short-lived cache), **S3-compatible object storage**, transactional email provider, error/trace monitoring.

Microservices are not justified at the MVP scale (AS-03). Module boundaries are enforced in code (lint rules on imports), so a module such as `knowledge` or `assistant` can be extracted later if needed.

## 2. System context

```mermaid
flowchart LR
    subgraph Users
      SA[Platform Super Admin]
      BO[Business Owner / Manager / Staff]
    end
    C[End customer on WhatsApp]
    P[(WhatsApp AI SaaS Platform)]
    META[Meta WhatsApp Cloud API\n+ Graph API / Embedded Signup]
    OAI[OpenAI API\nLLM + embeddings]
    RZP[Razorpay]
    EMAIL[Email provider]
    S3[(Object storage)]
    MON[Monitoring / error tracking]

    C -- WhatsApp messages --> META
    META -- signed webhooks --> P
    P -- send messages / templates / media --> META
    BO -- HTTPS dashboard --> P
    SA -- HTTPS admin console --> P
    BO -- Embedded Signup popup --> META
    P -- chat + embeddings --> OAI
    P -- orders / payment links --> RZP
    RZP -- signed webhooks --> P
    P -- verification / reset / alerts --> EMAIL
    P -- private files --> S3
    P -- redacted errors / traces --> MON
```

## 3. Container / component view

```mermaid
flowchart TB
    subgraph Browser
      WEB[Next.js dashboard]
    end
    subgraph Platform
      direction TB
      subgraph API[api process - NestJS]
        HTTP[REST controllers /api/v1]
        WH[Webhook controllers\n/webhooks/meta, /webhooks/razorpay]
        RT[Realtime gateway - SSE]
        MODS[Domain modules]
      end
      subgraph WRK[worker process - NestJS]
        Q[Queue consumers]
        SCHED[Scheduler - repeatable jobs]
        MODS2[Same domain modules]
      end
      PG[(PostgreSQL + pgvector\nRLS enforced)]
      RD[(Redis\nqueues, rate limits, pub/sub)]
      OBJ[(Object storage\nprivate bucket)]
    end
    WEB -- cookie session, same-site --> HTTP
    WEB -- events --> RT
    HTTP --> MODS --> PG
    WH --> PG
    WH -- enqueue via outbox --> RD
    Q --> MODS2 --> PG
    RD --> Q
    MODS2 --> OBJ
    MODS --> OBJ
    MODS2 -- publish tenant-scoped events --> RD --> RT
```

## 4. Module boundaries

Each module owns its tables, exposes a service interface to other modules, and never reads another module's tables directly. External providers are reached only through **adapter interfaces** (ports & adapters).

| Module | Owns (tables) | Depends on | External adapter |
|---|---|---|---|
| `platform-core` | db context, outbox, idempotency keys, feature flags, audit log | — | — |
| `identity` | users, credentials, sessions, MFA, password resets, email verifications | platform-core | Email |
| `tenancy` | tenants, business profiles, memberships, invitations, roles/permissions, industry templates | identity | — |
| `whatsapp` | WABAs, phone numbers, encrypted tokens, templates, webhook events | tenancy | **MetaCloudApiAdapter** |
| `messaging` | conversations, messages, media, consents, conversation ownership | whatsapp, crm | Object storage |
| `assistant` | AI configs, prompt versions, AI runs, eval cases | messaging, knowledge, metering | **LlmProvider** (OpenAI first) |
| `knowledge` | collections, documents, versions, chunks/embeddings, quick facts | tenancy | **EmbeddingProvider**, object storage, malware scanner |
| `inbox` | assignments, notes, tags, saved views (UI-facing API over messaging) | messaging, crm | — |
| `crm` | customers, identities, leads, lead stages/fields, follow-ups, appointments | tenancy | — |
| `workflows` | workflows, versions, executions, step executions | messaging, crm, metering | — |
| `billing` | plans, subscriptions, invoices, payments, payment events | tenancy | **RazorpayAdapter** |
| `metering` | usage events, usage counters, quota checks | tenancy | — |
| `analytics` | daily rollups | all (read via events) | — |
| `notifications` | in-app notifications, email dispatch log | identity | Email |
| `platform-admin` | support sessions, support tickets, platform settings | all (via services) | — |

## 5. Backend framework: NestJS vs Spring Boot

> **Superseded (8 Dec 2026):** at the owner's request, a deeper evaluation is in [15_backend_framework_comparison.md](15_backend_framework_comparison.md). Its PROPOSED recommendation for D-01 (Spring Boot) replaces the recommendation below. This section is kept unchanged for traceability. Stack-specific details elsewhere in this pack will be updated only after D-01 is approved.

The BRD names NestJS as preferred and Spring Boot as a permitted alternative. Decision **D-01**.

| Criterion | NestJS (Node.js + TypeScript) | Spring Boot (Java/Kotlin) |
|---|---|---|
| Language alignment | Same language as Next.js; shared DTO/validation types (`packages/shared`) | Two languages; types duplicated or generated from OpenAPI |
| Modularity | Modules, DI, guards, interceptors fit a modular monolith | Excellent (Spring Modulith adds boundary verification) |
| RLS integration | Explicit per-request transaction with `set_config`; straightforward with Drizzle/Kysely/pg | Mature (Hibernate + connection customizers); well-trodden |
| Queues / workers | BullMQ (mature, Redis-based) | Spring Batch / JobRunr / Quartz; heavier |
| AI / LLM SDKs | First-class official OpenAI and Anthropic TS SDKs; fast-moving ecosystem | Official Java SDKs exist; Spring AI available; ecosystem a step behind TS |
| Meta / Razorpay SDKs | Plain HTTPS (Meta has no required SDK); Razorpay Node SDK | Razorpay Java SDK; plain HTTPS for Meta |
| Document parsing | Adequate (pdf.js, mammoth, exceljs); weaker than Java for complex PDFs | Strong (Apache PDFBox, POI, Tika) |
| Performance | Ample for IO-bound workload at MVP scale | Higher CPU throughput; more memory per instance |
| Hosting cost | Lower memory footprint (~150–300 MB/instance) | Higher (~400–800 MB JVM), unless native images |
| Hiring (India) | Large pool of TS/Node full-stack developers | Very large Java pool; often separate from frontend team |
| Claude-assisted development | Single stack, one toolchain, one test runner | Two toolchains (Gradle + npm) |

**RECOMMENDATION: NestJS.** It matches the BRD's preferred option. One language across web, API and worker lowers cost and complexity. The workload is IO-bound (webhooks, LLM calls). The TS LLM ecosystem is the most current. Weaker document parsing is handled by isolating parsers in the worker, with Apache Tika (a container) as a later option if extraction quality is insufficient.

## 6. Key technology choices (all subject to approval)

| Concern | Recommendation | Alternatives considered | Decision |
|---|---|---|---|
| ORM / query layer | **Drizzle ORM** (SQL-first, typed, pgvector support, explicit transactions) with **reviewed SQL migrations** (drizzle-kit generate + hand-written RLS SQL) | Prisma (RLS needs per-query transaction extensions; awkward); TypeORM (weaker typing); Kysely (good, more manual) | D-04 |
| Queue | **BullMQ on Redis** + transactional **outbox** table in Postgres | pg-boss (no Redis, lower throughput, fewer tools); SQS (AWS lock-in) | D-13 |
| Real-time inbox | **Server-Sent Events** from `api`, fan-out via Redis pub/sub on tenant-scoped channels | WebSockets/Socket.IO (bidirectional not needed) | in D-04 bundle |
| Validation | **Zod** schemas in `packages/shared`, used by both web and api | class-validator | in D-04 bundle |
| API docs | OpenAPI 3.1 generated from NestJS + Zod | Hand-written spec | in D-04 bundle |
| Testing | Vitest (unit), Testcontainers Postgres+pgvector & Redis (integration), Playwright (e2e), k6 (load) | Jest | in D-04 bundle |
| Monorepo | **pnpm workspaces + Turborepo** | Nx | in D-04 bundle |
| Logging | pino JSON logs with redaction paths, correlation IDs, OpenTelemetry traces | winston | in D-04 bundle |

## 7. Proposed repository structure

```
/
├─ apps/
│  ├─ web/              # Next.js dashboard (UI only)
│  ├─ api/              # NestJS HTTP + webhooks + SSE (bootstraps modules)
│  └─ worker/           # NestJS standalone worker (bootstraps same modules)
├─ packages/
│  ├─ domain/           # NestJS domain modules (identity, tenancy, whatsapp, …)
│  ├─ db/               # Drizzle schema, migrations (SQL), RLS policies, seed (synthetic only)
│  ├─ shared/           # Zod schemas, DTO types, enums, permission constants
│  ├─ adapters/         # meta-cloud-api, openai, razorpay, storage, email, scanner
│  ├─ testing/          # fixtures (Tenant A / Tenant B), test helpers, recorded provider payloads
│  └─ config/           # eslint, tsconfig, vitest presets
├─ docs/
│  ├─ WhatsApp_AI_SaaS_BRD.docx            # existing — kept as-is
│  ├─ Claude_Code_Stagewise_Playbook.docx  # existing — kept as-is
│  ├─ Stage_0_Architecture_Review.md
│  ├─ architecture/   api/   decisions/   operations/
├─ infra/
│  ├─ docker/           # docker-compose for local (postgres+pgvector, redis, minio, mailpit)
│  └─ deployment/       # IaC (only after hosting decision; no resources created without approval)
├─ scripts/
├─ .github/workflows/   # CI
├─ .env.example         # placeholders only
├─ README.md
└─ PROJECT_STATUS.md
```

Note: the playbook's example names `/docs/BRD.docx` and `/docs/CLAUDE_PLAYBOOK.docx`. The existing file names are kept, to preserve existing work; renaming is optional and only on request.

## 8. Key sequence flows

### 8.1 Inbound WhatsApp message → AI reply

```mermaid
sequenceDiagram
    autonumber
    participant Meta as Meta Cloud API
    participant API as api /webhooks/meta
    participant DB as PostgreSQL
    participant Q as Redis/BullMQ
    participant W as worker
    participant LLM as LLM provider
    Meta->>API: POST webhook (X-Hub-Signature-256)
    API->>API: Verify HMAC over raw body (app secret), size limit
    API->>DB: INSERT webhook_events ON CONFLICT DO NOTHING (dedupe key) + outbox row (same tx)
    API-->>Meta: 200 OK (target < 500 ms)
    DB-->>Q: outbox relay enqueues webhook.process
    Q->>W: webhook.process(event_id)
    W->>DB: resolve tenant via phone_number_id (security-definer fn)
    W->>DB: BEGIN; set_config('app.tenant_id', T, true)
    W->>DB: upsert customer, conversation; INSERT message (unique tenant_id+wamid)
    W->>DB: COMMIT; publish inbox event (tenant channel)
    W->>Q: enqueue ai.respond(conversation, debounce 3 s)
    Q->>W: ai.respond
    W->>DB: lock conversation; check ownership == AI and quotas
    W->>DB: retrieve context + tenant-scoped vector search
    W->>LLM: generate (structured output)
    W->>W: policy checks (grounding, prohibited actions, escalation)
    W->>DB: re-check ownership version; INSERT outbound message (idempotency key)
    W->>Q: enqueue message.send
    Q->>W: message.send → Meta API POST /{phone_number_id}/messages
    Meta-->>API: later: status webhooks (sent/delivered/read/failed)
```

### 8.2 Human takeover

```mermaid
sequenceDiagram
    participant Staff
    participant API
    participant DB
    participant W as worker (ai.respond in flight)
    Staff->>API: POST /conversations/{id}/takeover
    API->>DB: UPDATE conversations SET owner='human', owner_version=owner_version+1 WHERE id AND tenant
    API->>DB: cancel pending ai.respond jobs for conversation
    API-->>Staff: 200 (owner=human)
    W->>DB: before send: SELECT owner, owner_version FOR UPDATE
    DB-->>W: owner=human (version changed)
    W->>W: discard AI draft, record ai_run.status='suppressed_takeover'
```

### 8.3 Embedded Signup and document ingestion

See [06_whatsapp_integration.md](06_whatsapp_integration.md) §3 and [07_ai_rag_architecture.md](07_ai_rag_architecture.md) §8.

## 9. Cross-cutting conventions

- **IDs:** UUIDv7 (time-ordered) for all primary keys. No sequential IDs exposed.
- **Time:** stored as `timestamptz` (UTC). Displayed and aggregated in the tenant timezone (default Asia/Kolkata).
- **Money:** integer minor units (paise) plus ISO currency.
- **Soft delete:** only where business-required (documents, users). Hard purge by retention jobs.
- **Errors:** RFC 9457 problem+json. Never echo internal errors or provider tokens.
- **Correlation:** `x-request-id` propagated api → outbox → job → provider calls; logged everywhere.
- **Config:** typed, validated at boot (Zod). Process fails fast on missing secrets.
- **Pilot tenants:** exist only as **seed configuration in non-production** and as normal tenants created through onboarding in production. No tenant names in code, routes, schema or branches.
