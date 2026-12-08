# 02 — System Architecture

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): rewritten for **Option B, Spring Boot + Java backend with Next.js + TypeScript dashboard**. The owner selected Option B. **D-01 is pending formal owner approval** ([14_decision_register.md](14_decision_register.md)). The NestJS evaluation is preserved in [15_backend_framework_comparison.md](15_backend_framework_comparison.md). · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): api and worker DB roles (§1); Spring Boot / Modulith / springdoc lines made conditional on D-30 and experiment E-0, with release evidence separated from compatibility (§6); pre-tenant webhook routing in the inbound sequence (§8.1).

## 1. Architectural style

**RECOMMENDATION:** a **modular monolith**: one Spring Boot application, built once, run as two process roles (Spring profiles), plus a separate Next.js dashboard.

| Process | Technology | Responsibility |
|---|---|---|
| `web` | Next.js (App Router) + React + TypeScript | Dashboard UI only. No business logic and no secrets. Calls the API through the generated TypeScript client (`contracts/`). |
| `api` (profile `api`) | Spring Boot on Java LTS | REST API, Spring Security, webhooks (Meta, Razorpay), SSE realtime push. Webhooks are verified, persisted and acknowledged; work is handed off through the event/job pipeline ([09](09_background_jobs.md)). Schedules jobs but **does not execute** them. Connects as DB role `app_runtime` (+ `app_platform` for the admin console). **Cannot decrypt WhatsApp tokens and makes no Graph API calls with them.** |
| `worker` (profile `worker`) | Same Spring Boot artifact | Executes db-scheduler tasks: webhook routing and processing, AI, sending, document ingestion, Embedded Signup completion and all other Graph calls with tenant tokens, workflows, billing reconciliation, retention, rollups. Runs event-publication resubmission. Connects as DB role `app_worker`, the only role allowed to read token material ([04 §2](04_tenant_isolation_rls.md)). |

Shared infrastructure: **PostgreSQL 16+ with pgvector** (data, RLS, job store, event publication registry), **Valkey** (Redis-compatible; rate limits, SSE pub/sub, short-lived cache; **not** a job store), **S3-compatible object storage**, **ClamAV** (malware scanning), transactional email, error/trace monitoring.

Microservices are not justified at MVP scale (AS-03). Module boundaries are enforced with **Spring Modulith** (`ApplicationModules.verify()` in tests), so a module such as `knowledge` can be extracted later if needed.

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
      WEB[Next.js dashboard\n+ generated TS API client]
    end
    subgraph Platform
      direction TB
      subgraph API[Spring Boot - profile api]
        SEC[Spring Security filter chains]
        HTTP[REST controllers /api/v1]
        WH[Webhook controllers\n/webhooks/meta, /webhooks/razorpay]
        RT[SSE endpoint]
        MODS[Modulith application modules]
        EVT[Event publication registry\noutbox]
      end
      subgraph WRK[Spring Boot - profile worker]
        DBS[db-scheduler executors]
        MODS2[Same application modules]
        RESUB[Incomplete-publication resubmission]
      end
      PG[(PostgreSQL + pgvector\nRLS, scheduled_tasks, event_publication)]
      VK[(Valkey\nrate limits, pub/sub, cache)]
      OBJ[(Object storage\nprivate bucket)]
      AV[ClamAV clamd]
    end
    WEB -- same-site cookie, /api via Next.js rewrite --> SEC --> HTTP --> MODS --> PG
    WEB -- EventSource --> RT
    WH --> MODS
    MODS -- publish in same tx --> EVT --> PG
    EVT -- after-commit listener schedules task --> PG
    PG -- poll / lock-and-fetch --> DBS --> MODS2 --> PG
    MODS2 --> OBJ
    MODS2 --> AV
    MODS2 -- publish tenant-scoped events --> VK --> RT
```

## 4. Module boundaries (Spring Modulith application modules)

Each module is a top-level package under the base package (placeholder `<base>`, decision D-27). It exposes a public API (Spring beans in the module's root package and `@NamedInterface` packages) and keeps everything else in `internal` sub-packages. Modules talk to each other through public service interfaces or **application events**. A module never accesses another module's tables or repositories. External providers are reached only through **adapter interfaces** (ports & adapters) inside the owning module.

| Module (package) | Owns (tables) | Depends on | External adapter |
|---|---|---|---|
| `shared` (Modulith shared module) | — (TenantContext, IDs, errors, permission constants) | — | — |
| `platformcore` | idempotency keys, feature flags, audit log, job dead letters | shared | — |
| `identity` | users, user sessions, MFA factors, password resets, email verifications | platformcore | Email |
| `tenancy` | tenants, business profiles, memberships, invitations, roles/permissions, industry templates | identity | — |
| `whatsapp` | WABAs, phone numbers, encrypted tokens, templates, webhook events | tenancy | **MetaCloudApiClient** |
| `messaging` | conversations, messages, media, consents, conversation ownership | whatsapp, crm | Object storage |
| `assistant` | AI assistants, config versions, AI runs, eval cases | messaging, knowledge, metering | **LlmProvider** (OpenAI first) |
| `knowledge` | collections, documents, versions, chunks/embeddings, quick facts | tenancy | **EmbeddingProvider**, object storage, **MalwareScanner** |
| `inbox` | assignments, notes, tags (UI-facing API over messaging) | messaging, crm | — |
| `crm` | customers, identities, leads, lead stages/fields, follow-ups, appointments | tenancy | — |
| `workflows` | workflows, versions, executions, step executions | messaging, crm, metering | — |
| `billing` | plans, subscriptions, invoices, payments | tenancy | **RazorpayClient** |
| `metering` | usage events, usage counters, quota checks | tenancy | — |
| `analytics` | daily rollups | listens to events from other modules | — |
| `notifications` | in-app notifications, email dispatch log | identity | Email |
| `platformadmin` | support sessions, support tickets, platform settings (uses the separate `app_platform` DataSource) | public APIs of other modules | — |

Infrastructure tables owned by frameworks: `event_publication` (Spring Modulith), `scheduled_tasks` (db-scheduler), `flyway_schema_history` (Flyway). All of them are created by Flyway migrations, so DDL never runs at application start.

## 5. Backend framework decision

The owner selected **Option B — Spring Boot** after reviewing [15_backend_framework_comparison.md](15_backend_framework_comparison.md) (weighted 85.1 vs 77.2 for NestJS). **D-01 remains PENDING OWNER APPROVAL.** The original short comparison that recommended NestJS is retained only in document 15 for traceability.

## 6. Technology baseline (proposed; part of D-04)

### 6.1 Stack

| Concern | Choice | Notes |
|---|---|---|
| Language / runtime | **Java 25 LTS** (Eclipse Temurin) | Java 21 LTS is the fallback if any library lags |
| Framework | **Spring Boot 4.x** (Spring Framework 7, Spring Security 7, Hibernate ORM 7). Release line **4.2.x or 4.1.x, chosen by D-30 after experiment E-0** | Neither line's compatibility with the rest of this table is claimed yet (§6.2) |
| Build | **Maven** (wrapper `mvnw`) for `backend/`; pnpm for `web/` and `contracts/typescript` | Maven chosen for founder familiarity; Gradle acceptable (D-04 sub-decision) |
| Module boundaries | **Spring Modulith**, the GA line that matches the chosen Boot line (2.1.x verified GA; 2.2.x only if its GA is confirmed) | `ApplicationModules.verify()`; module integration tests; event publication registry (JDBC) |
| Persistence | Spring Data JPA (Hibernate 7) for aggregates; `JdbcClient` for search, analytics and read models | Hibernate `@TenantId` as second isolation layer ([04 §4.6](04_tenant_isolation_rls.md)); no `@ManyToOne` across aggregates |
| Migrations | **Flyway** (SQL migrations incl. RLS, grants, functions) | Run as a separate deploy step with `app_migrator` |
| Jobs | **db-scheduler** (`db-scheduler-spring-boot-4-starter`) + **Spring Modulith event publication registry** | Design in [09](09_background_jobs.md) |
| Security | Spring Security 7: custom hashed-token `SecurityContextRepository`, CSRF (SPA cookie pattern), method security, Argon2 | Design in [05](05_auth_rbac.md) |
| Rate limiting | Bucket4j with Valkey (Lettuce) backend | Login, public endpoints, per-tenant API, per-customer AI |
| HTTP clients | Spring `RestClient` + Resilience4j (retry, circuit breaker) | Meta Graph, Razorpay, ClamAV over TCP |
| AI | Official `openai-java` SDK behind `LlmProvider`/`EmbeddingProvider` ports | Spring AI not used for retrieval (own pipeline, own SQL) |
| pgvector | `com.pgvector:pgvector` JDBC type + hand-written SQL via `JdbcClient` | Hybrid search SQL in [07 §9](07_ai_rag_architecture.md) |
| Documents | Apache Tika (type detection, charset), PDFBox 3, Apache POI | Safety design in [07 §8](07_ai_rag_architecture.md) |
| Payments | `razorpay-java` SDK (or direct REST via `RestClient`) | Webhook HMAC verified in our code |
| Validation | Jakarta Bean Validation at API boundaries | Client-side validation in `web` is UX only |
| API contract | **springdoc-openapi 3.x** (the release that declares support for the chosen Boot line) → `contracts/openapi/openapi.json` → `openapi-typescript` + `openapi-fetch` | Pipeline in [08 §1.1](08_api_inventory.md) |
| Realtime | SSE (`SseEmitter` on virtual threads), fan-out via Valkey pub/sub | Tenant-scoped channels chosen by server |
| Concurrency | **Virtual threads** enabled (`spring.threads.virtual.enabled=true`) | Tenant context propagation rules in 04 §4 |
| Logging / tracing | Logback JSON (logstash encoder) with masking; Micrometer; OpenTelemetry Java agent; Actuator | Correlation ID filter; redaction tests |
| Testing | JUnit 5, AssertJ, Testcontainers (Postgres+pgvector, Valkey, S3 emulator, ClamAV), Spring Modulith tests, ArchUnit, WireMock; Playwright for web e2e | Strategy in [12 §4](12_backlog_and_dependencies.md) |
| Code quality | Spotless (formatting), Error Prone or SpotBugs, ArchUnit; ESLint + Prettier for web | |
| Frontend | Next.js 16.x, React, TypeScript strict, ESLint | UI only; App Router; server components never hold secrets |

### 6.2 Version and licence verification (Step 3.7)

Checked on **8 Dec 2026** with web searches against official sites and Maven Central listings where available. Revision 3 separates two questions that the earlier wording mixed:

- **Release evidence** (column "Status"): "Verified" means a primary source (the project's own site, release notes, reference documentation or Maven Central listing) shows the release or feature. "Secondary only" means only third-party trackers or articles were found. "VERIFY" means not confirmed or conflicting. **A GA claim is made only with primary-source evidence.**
- **Compatibility:** **no row claims compatibility with any other row.** Compatibility of the selected set is established only by Stage 1 experiment **E-0** (dependency compatibility build and test, [12 §2.1](12_backlog_and_dependencies.md)). Until E-0 passes, every combination is "not tested", and D-30 stays conditional.

Exact patch versions are pinned at the start of Stage 1 through the Spring Boot BOM and Renovate, after re-checking every VERIFY item.

| Component | Proposed line | Evidence found | Status | Licence |
|---|---|---|---|---|
| Java | 25 LTS (fallback 21 LTS) | Java 25 is the current LTS (Sept 2025) | Known; **VERIFY** Boot 4.2 support matrix | GPLv2+CE (Temurin) |
| Spring Boot | **4.2.x or 4.1.x** (D-30) | Secondary EOL trackers report 4.2.0 released Nov 2026 (OSS support to 31 Dec 2027) and 4.1.3 as the latest 4.1 patch (OSS to 31 Jul 2027); 4.0 OSS ends 31 Dec 2026; 3.5 OSS ended 30 Jun 2026. No primary (spring.io) confirmation was obtained | **Secondary only — VERIFY** GA and support dates on spring.io | Apache-2.0 |
| Spring Security | 7.x (via Boot BOM) | 7.0 reference docs include built-in multi-factor authentication (`FactorGrantedAuthority`, `@EnableMultiFactorAuthentication`), one-time-token login and `Argon2PasswordEncoder` | **Features verified** (docs.spring.io 7.0 reference); the exact 7.x version comes from the chosen Boot BOM — VERIFY that the features are unchanged in it | Apache-2.0 |
| Spring Modulith | 2.2.x **only if GA is confirmed**; otherwise 2.1.x | 2.1 GA June 2026 (spring.io blog); 2.2 RC1 Oct 2026 (spring.io blog); a 2.2.0 artifact listing was seen but no GA announcement | **2.1 GA verified; 2.2 GA not verified — VERIFY.** Which Boot line each Modulith line supports: VERIFY (E-0) | Apache-2.0 |
| Hibernate ORM | 7.x (via Boot BOM) | Boot 4.1.0 ships Hibernate 7.4.x (forum report) | **VERIFY** exact line for Boot 4.2 | Apache-2.0 from Hibernate 7 (**VERIFY**; earlier versions LGPL-2.1) |
| Flyway | via Boot BOM | Latest stable reported as 13.x (Nov 2026) or 12.x; sources conflict | **VERIFY**; confirm PostgreSQL support in OSS edition | Apache-2.0 (Community) |
| db-scheduler | 16.x (`db-scheduler-spring-boot-4-starter`) | 16.12.0 on Maven Central; a dedicated Boot 4 starter was reported | **Release verified** (Maven Central); starter support for the chosen Boot minor, Spring transaction participation, JSON serializer and priority support **VERIFY** (E-0, E-3, E-8; 09 has a fallback for E-3) | Apache-2.0 |
| springdoc-openapi | 3.x | 3.0.x targets Boot 4.0 (project README); 3.1.0 exists and is reported (secondary) to track Boot 4.1; nothing found for Boot 4.2 | **VERIFY** for both 4.1 and 4.2; compatibility only via E-0 | Apache-2.0 |
| openai-java | 4.x | 4.49.0 on Maven Central; official docs show 4.41.0 | Verified (official SDK) | Apache-2.0 (**VERIFY**) |
| Apache Tika | 3.3.x (stable) — 4.0 evaluated in Stage 6 | 4.0.0 released Aug 2026 (major, breaking: Markdown default handler); 3.3.2 Jul 2026 | Verified (Apache dist changelogs) | Apache-2.0 |
| Apache PDFBox | 3.0.x | 3.0.8 announced Jul 2026 | Verified (pdfbox.apache.org) | Apache-2.0 |
| Apache POI | 5.5.x (6.0 if released and compatible) | 5.5.1 (Nov 2025) listed on homepage; 6.0.0 appears in changelog (Oct 2026, requires JDK 17) but not confirmed on downloads | 5.5 verified; **6.0 VERIFY** | Apache-2.0 |
| Testcontainers | 2.0.x | 2.0.5 listed on official site (JUnit 4 support dropped in 2.x) | Verified | MIT |
| pgvector-java | latest | Not found in searches | **VERIFY** | MIT (**VERIFY**) |
| Next.js | 16.x | 16.x current major; 16.2–16.5 releases in 2026 | Verified (nextjs.org blog) | MIT |
| openapi-typescript / openapi-fetch | latest | Not checked | **VERIFY** | MIT (**VERIFY**) |
| Bucket4j, Resilience4j, Lettuce, logstash-logback-encoder | via BOM / latest | Not checked | **VERIFY** | Apache-2.0 / Apache-2.0 / MIT (**VERIFY**) / Apache-2.0 |
| BouncyCastle (needed by `Argon2PasswordEncoder`) | `bcprov-jdk18on` latest | Not checked | **VERIFY** | MIT-style (Bouncy Castle licence) |
| TOTP library | e.g. `com.eatthepath:java-otp` | Not checked; Spring Security has no built-in TOTP | **VERIFY** (D-29) | MIT (**VERIFY**) |
| ClamAV | 1.x container | Separate process (no linking) | **VERIFY** image and version | GPL-2.0 (not linked, so it does not affect our code licence) |
| Valkey | 8.x (managed or container) | DO Managed Caching offers Valkey (11 §2) | **VERIFY** | BSD-3-Clause. Chosen over Redis 8, whose AGPL/RSAL/SSPL licensing needs review (D-28). |
| S3 emulator for local/test | Adobe S3Mock or LocalStack | MinIO community-edition distribution changes reported in 2025 | **VERIFY** (D-28) | Apache-2.0 (S3Mock) |
| JobRunr (not selected) | — | Transactional enqueue, rate limiting and priorities appear to be Pro (paid) features | Evaluated only | LGPL-3.0 (OSS) |

Security note from verification: a 2026 advisory reported SQL injection in Spring AI's `PgVectorStore` filter handling (Tenable TRA-2026-36). This supports the decision **not** to use Spring AI's vector store and to keep retrieval SQL parameterised and in our code.

## 7. Repository structure (proposed, D-20)

```
/
├─ backend/                         # Spring Boot (Maven)
│  ├─ pom.xml                       # parent: Java version, Spring Boot BOM, Modulith BOM, plugins
│  ├─ mvnw, .mvn/
│  ├─ app/                          # the single Spring Boot application (runs as profile api or worker)
│  │  ├─ pom.xml
│  │  └─ src/
│  │     ├─ main/java/<base>/
│  │     │  ├─ Application.java
│  │     │  ├─ shared/              # TenantContext, ids, problem+json, permission constants
│  │     │  ├─ platformcore/  identity/  tenancy/  whatsapp/  messaging/
│  │     │  ├─ assistant/  knowledge/  inbox/  crm/  workflows/
│  │     │  └─ billing/  metering/  analytics/  notifications/  platformadmin/
│  │     │      (each: public API in root package, internal/ for implementation,
│  │     │       internal/adapter/ for provider clients)
│  │     ├─ main/resources/
│  │     │  ├─ application.yaml, application-api.yaml, application-worker.yaml
│  │     │  └─ db/migration/        # Flyway: V001__baseline.sql, V00x__rls_*.sql, ...
│  │     └─ test/java/<base>/       # unit, module (Modulith) tests, isolation suite, ArchUnit,
│  │                                # OpenApiContractExportTest (writes contracts/openapi/openapi.json)
│  └─ config/                       # spotless, error-prone/spotbugs, license-plugin config
├─ web/                             # Next.js 16 dashboard (pnpm)
│  ├─ package.json, next.config.ts, tsconfig.json
│  └─ src/ (app/, components/, lib/api/ → imports @contracts/api)
├─ contracts/
│  ├─ openapi/openapi.json          # generated from backend; committed; reviewed in PRs
│  ├─ typescript/                   # pnpm package "@contracts/api": generated types + typed client
│  └─ README.md                     # generation process and rules
├─ infra/
│  ├─ docker/compose.yaml           # postgres+pgvector, valkey, s3 emulator, mailpit, clamav
│  ├─ docker/backend.Dockerfile     # or Jib config in pom (decided in Stage 1)
│  ├─ docker/web.Dockerfile
│  └─ deployment/                   # IaC, written only after D-14; applied only with approval
├─ docs/
│  ├─ WhatsApp_AI_SaaS_BRD.docx, Claude_Code_Stagewise_Playbook.docx (unchanged)
│  ├─ Stage_0_Architecture_Review.md
│  ├─ architecture/  decisions/ (ADRs)  operations/ (runbooks)
├─ scripts/                         # dev-up, generate-contracts, check-licences (sh + ps1)
├─ .github/workflows/               # backend.yml, web.yml, contracts.yml, security.yml
├─ pnpm-workspace.yaml              # web + contracts/typescript
├─ .env.example                     # placeholders only
├─ .editorconfig, renovate.json, README.md, PROJECT_STATUS.md
```

Notes:

- **One Spring Boot application, two runtime roles.** `api` and `worker` are profiles of the same jar, so there is one artifact and no code duplication. db-scheduler execution is enabled only in `worker`. HTTP is served only in `api`; the worker exposes only Actuator on an internal port.
- A separate Maven module per application module was considered and rejected for MVP. Modulith verification gives the boundary enforcement without multi-module build overhead.
- Existing doc file names are kept (preserve existing work).

## 8. Key sequence flows

### 8.1 Inbound WhatsApp message → AI reply

```mermaid
sequenceDiagram
    autonumber
    participant Meta as Meta Cloud API
    participant API as api: WebhookController
    participant DB as PostgreSQL
    participant L as api: after-commit listener
    participant W as worker: db-scheduler
    participant LLM as LLM provider
    Meta->>API: POST webhook (X-Hub-Signature-256)
    API->>API: Verify HMAC over raw body (app secret), size limit
    API->>DB: TX (app_runtime, no tenant): app.ingest_webhook_event() + event_publication (WebhookReceived, ingress: no tenant)
    API-->>Meta: 200 OK (target < 500 ms)
    L->>DB: TX: task_dispatches + scheduleIfNotExists(webhook-route, id = webhookEventId); then publication completed
    W->>DB: poll/lock-and-fetch due executions
    W->>DB: webhook-route (pre-tenant, app_worker): app.route_webhook_event() → per-tenant route rows, returns (tenantId, routeId) only
    W->>DB: schedule webhook-process, id = tenantId:routeId
    W->>DB: TX(tenant T): set_config at BEGIN; read own route slice; upsert customer, conversation; INSERT message (unique tenant_id+wamid)
    W->>DB: same TX: publish MessageReceived → listener locks conversation, schedules ai-respond:{conversationId} at now+3 s (09 §6.1)
    W->>DB: ai-respond: lock conversation; check owner == AI and quotas
    W->>DB: retrieve context + tenant-scoped hybrid search
    W->>LLM: generate (structured output) — outside DB transaction
    W->>W: policy checks (grounding, prohibited actions, escalation)
    W->>DB: TX: re-check owner_version FOR UPDATE; INSERT outbound message (idempotency key); publish → schedule message-send:{messageId}
    W->>Meta: message-send → POST /{phone_number_id}/messages
    Meta-->>API: later: status webhooks (sent/delivered/read/failed)
```

### 8.2 Human takeover

```mermaid
sequenceDiagram
    participant Staff
    participant API
    participant DB
    participant W as worker (ai-respond in flight)
    Staff->>API: POST /conversations/{id}/takeover (CSRF token, session)
    API->>DB: TX: UPDATE conversations SET owner='human', owner_version=owner_version+1
    API->>DB: same TX: cancel pending ai-respond:{conversationId} execution (if not picked)
    API-->>Staff: 200 (owner=human)
    W->>DB: before send: SELECT owner, owner_version FOR UPDATE
    DB-->>W: owner=human (version changed)
    W->>W: discard AI draft, record ai_run.outcome='suppressed_takeover'
```

### 8.3 Embedded Signup and document ingestion

See [06 §3](06_whatsapp_integration.md) and [07 §8](07_ai_rag_architecture.md).

## 9. Cross-cutting conventions

- **IDs:** UUIDv7 (time-ordered), generated in Java (e.g. `java.util.UUID` with a v7 generator; Hibernate 7 `@UuidGenerator(style = VERSION_7)` — VERIFY). No sequential IDs exposed.
- **Time:** `timestamptz` (UTC) ↔ `java.time.Instant`. Display and aggregation in the tenant timezone (default Asia/Kolkata) via `ZoneId`.
- **Money:** `long` minor units (paise) + ISO currency. Never `double`.
- **Soft delete:** only where business-required (documents, users). Hard purge by retention jobs.
- **Errors:** RFC 9457 problem+json via Spring `ProblemDetail`. Never echo internal errors or provider tokens.
- **Correlation:** `X-Request-Id` filter → MDC → event payload → db-scheduler task data → provider calls; logged everywhere.
- **Config:** `@ConfigurationProperties` + `@Validated`; the application fails at startup on missing or invalid secrets.
- **Transactions:** no network calls (LLM, Meta, Razorpay, S3) inside DB transactions. Pattern: read in TX → call provider outside TX → write in a new TX with version checks.
- **Pilot tenants:** exist only as **seed configuration in non-production** and as normal tenants created through onboarding in production. No tenant names in code, routes, schema or branches.
