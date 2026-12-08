# 15 — Backend Framework Comparison: NestJS (Option A) vs Spring Boot (Option B)

Stage 0 supplementary deliverable · Status: **Draft for owner review.** Informs decision D-01. Update 8 Dec 2026: the owner selected **Option B**; D-01 is **PENDING OWNER APPROVAL**. The knock-on changes listed in §19.1 have been applied (architecture pack revision 2), and current verified versions are in [02 §6.2](02_system_architecture.md), which supersedes the version notes below.
Requested by the owner after reviewing [02_system_architecture.md](02_system_architecture.md). This document **supersedes the shorter comparison in 02 §5**.

> Versions, licences and library capabilities below reflect the architect's knowledge as of mid-2026. Items marked **VERIFY** must be checked against current official documentation before Stage 1. Cost figures are approximate list prices, not quotes.

## 0. Ground rules for this evaluation

- Both options are compared as **equivalent production-ready implementations** of the same architecture: modular monolith, API and worker processes, PostgreSQL with RLS and pgvector, the same security model (04, 05, 10) and the same integrations.
- **Technical merit** and **personal (founder) advantage** are scored separately. The founder-experience factor is one weighted criterion (§16). A technical-only score excluding it is also reported.
- "TypeScript on the frontend" is **not** counted as a backend advantage. The real cost of a two-language system is assessed explicitly in §15, and only that cost is counted.
- Both options keep **Next.js + TypeScript** for the dashboard. Both therefore require TypeScript/React skills regardless of the backend.

## 1. Recommended technology stack for each option

| Concern | **Option A — NestJS** | **Option B — Spring Boot** |
|---|---|---|
| Runtime | Node.js 22/24 LTS (VERIFY current LTS) | Java 25 LTS (or 21 LTS) on Eclipse Temurin (VERIFY) |
| Framework | NestJS 11.x (Express adapter) | Spring Boot 4.x / Spring Framework 7 (VERIFY GA line at Stage 1; 3.5.x only if 4.x libraries lag) |
| Module boundaries | Nest modules + `dependency-cruiser`/ESLint boundary rules | **Spring Modulith** (`ApplicationModules.verify()`, module integration tests) |
| Data access | Drizzle ORM + raw SQL for search/analytics | Spring Data JPA (Hibernate) for aggregates + `JdbcClient` (or jOOQ OSS) for search/analytics SQL |
| Migrations | drizzle-kit generated SQL + hand-written RLS SQL | **Flyway** (plain SQL; RLS, grants, functions all in SQL) |
| Tenant context | `AsyncLocalStorage` + `withTenant()` transaction helper | Request-scoped context + **transaction-begin hook** issuing `set_config`; Hibernate `@TenantId` as an extra filter |
| Validation | Zod (shared with web) | Jakarta Bean Validation; Zod for the web is generated from OpenAPI |
| API contract | OpenAPI generated from Nest + Zod | springdoc-openapi → `openapi-typescript`/`orval` generated TS client (+ Zod) for Next.js |
| Auth | Custom: argon2 (native), opaque sessions table, guards, CSRF middleware, TOTP lib | **Spring Security 7**: Spring Session (JDBC or Redis), CSRF, method security with a custom `PermissionEvaluator`, `Argon2PasswordEncoder` (BouncyCastle), TOTP lib (VERIFY library) |
| Jobs / queue | **BullMQ (Redis)** + custom transactional outbox + relay | **db-scheduler** (PostgreSQL-backed, transactional scheduling — VERIFY) for work queues + **Spring Modulith Event Publication Registry** (built-in outbox) for domain events. JobRunr and Quartz evaluated in §7. |
| Redis use | Queues, rate limits, SSE pub/sub, cache | Rate limits (Bucket4j + Lettuce), SSE pub/sub, cache. **Not** the job store. |
| HTTP clients (Meta, Razorpay) | `undici`/fetch + retry wrapper | Spring `RestClient` + Resilience4j (retry, circuit breaker, rate limiter) |
| OpenAI | Official `openai` Node SDK | Official `openai-java` SDK (VERIFY version) behind our own port. Spring AI 1.x optional, not required. |
| pgvector | `pgvector` npm + Drizzle vector column | `com.pgvector:pgvector` + `hibernate-vector` (VERIFY) or plain JDBC |
| Document parsing | pdfjs-dist, mammoth, exceljs/SheetJS (+ optional Apache Tika server container) | **Apache Tika**, PDFBox 3, Apache POI 5 (streaming XLSX, zip-bomb guards built in) |
| Payments | `razorpay` Node SDK | `razorpay-java` SDK |
| Realtime | SSE from Nest | SSE via `SseEmitter` (virtual threads) or WebFlux endpoint |
| Logging / tracing | pino + redaction, OpenTelemetry Node SDK | Logback JSON + masking, Micrometer, **OpenTelemetry Java agent** (zero-code auto-instrumentation) |
| Tests | Vitest, Testcontainers-node, Supertest, Playwright | JUnit 5, AssertJ, **Testcontainers** (+ `@ServiceConnection`), Spring Modulith tests, ArchUnit, WireMock, Playwright (web) |
| Build | pnpm + Turborepo (one toolchain) | Maven (founder familiarity) or Gradle for backend; pnpm for web (two toolchains) |
| Containers | Node slim image | Jib or buildpacks; JVM container flags (§9.2) |

## 2. PostgreSQL RLS and tenant isolation

The database side is **identical** in both options: same roles, same `FORCE RLS` policies, composite FKs, security-definer routing function, and transaction-local `set_config` (04). The difference is how reliably the application sets the context and how much extra protection the data layer adds.

| Aspect | Option A (NestJS + Drizzle) | Option B (Spring + Hibernate/JDBC) |
|---|---|---|
| Setting context per transaction | `db.transaction(tx => { set_config(...); ... })` via a `withTenant` helper. Correctness depends on every DB access going through the helper (lint rule bans raw pool import). | Subclass `JpaTransactionManager`/`DataSourceTransactionManager` (or a `TransactionSynchronization`) so **every** `@Transactional` boundary issues `set_config(..., true)` right after BEGIN. Set once, then automatic. Mature, widely documented pattern. |
| Context propagation | `AsyncLocalStorage`: reliable for async/await; can be lost with some callback-style libraries or manually created promises in pools | `ThreadLocal`/scoped values: reliable on request threads and virtual threads; **lost on `@Async`/executors unless propagated** (TaskDecorator / Micrometer context-propagation) |
| Extra application-level filter | None built in. Each query adds `where tenant_id = …` by convention. | **Hibernate `@TenantId`** automatically adds the tenant predicate to JPA queries and sets `tenant_id` on insert: a second, independent layer. Native SQL is not covered, but RLS still is. |
| Classic pitfalls | Forgetting the helper; long transactions around LLM calls | `@Transactional` self-invocation (proxy bypass) → code runs **without** a transaction, so no tenant context and zero rows returned (fails closed, but confusing); open-session-in-view must be disabled |
| Test tooling | Testcontainers-node; catalogue tests in SQL | Testcontainers (Java original, most mature); same catalogue tests; ArchUnit rule "repositories only called inside @Transactional services" |
| Founder note | — | Founder's Oracle **Virtual Private Database (VPD)** experience maps directly to PostgreSQL RLS (`DBMS_SESSION.SET_CONTEXT` ≈ `set_config`) — *personal advantage* |

**Assessment:** both can be made equally safe at the database layer. Option B is somewhat ahead technically because the transaction-begin hook is centralised and Hibernate's `@TenantId` adds a second automatic filter. Scores: A 4.0 · B 4.5.

## 3. Authentication, authorization and security

| Aspect | Option A | Option B |
|---|---|---|
| Framework support | Nest supplies guards and interceptors. Sessions, CSRF, lockout, session fixation protection and remember-me are **assembled from separate packages** (`express-session` or custom, `csrf-csrf`, `@nestjs/throttler`, `argon2`). | **Spring Security** provides session management, fixation protection, CSRF, security headers, concurrent-session control, method security (`@PreAuthorize` with a custom `PermissionEvaluator`), Argon2 encoder, and well-defined filter-chain ordering. |
| Amount of security-critical custom code | Higher (≈ 1.5–2× more hand-written auth plumbing) | Lower; configuration-heavy rather than code-heavy |
| Misconfiguration risk | DIY gaps (e.g. a missed CSRF check on one route) | Spring Security's DSL is complex; misordered filter chains are a known pitfall. Mitigated by tests. |
| Dependency supply chain | npm: deep transitive trees. Several high-profile npm package compromises occurred in 2025 (VERIFY details). Needs lockfile pinning, `pnpm` `minimumReleaseAge`-style policies and audit. | Maven Central: fewer, larger, signed artifacts; lower historical incident rate, though not zero (e.g. Log4Shell was a vulnerability, not a compromise) |
| Security track record | Express/Nest: solid; responsibility on the integrator | Spring Security: long-established; regular CVEs, patched quickly |

**Assessment:** B is technically stronger here. Less bespoke security code matters most in a multi-tenant product handling WhatsApp tokens. Scores: A 3.5 · B 4.5.

## 4. Meta WhatsApp Cloud API and Embedded Signup

| Aspect | Option A | Option B |
|---|---|---|
| Official SDK | None needed or maintained for the backend (Meta's Node SDK project was archived — VERIFY); plain HTTPS | None; plain HTTPS |
| Raw-body HMAC verification | `NestFactory.create(..., { rawBody: true })` then `req.rawBody` | `@RequestBody byte[]` or a filter caching the body; straightforward |
| Embedded Signup | Browser side is the Facebook JS SDK in Next.js; **identical in both options** | Identical |
| Retries / rate limiting | Hand-rolled or `p-retry` + Redis token bucket | Resilience4j + Bucket4j (mature, declarative) |
| Webhook burst handling | Event loop handles many concurrent small requests efficiently | Virtual threads handle the same easily |

**Assessment:** effectively a tie. Scores: A 4.5 · B 4.5.

## 5. OpenAI, embeddings and RAG

| Aspect | Option A | Option B |
|---|---|---|
| Official SDK | `openai` Node SDK: first-party, typically first to get new features, with Zod helpers for structured outputs | `openai-java`: first-party (VERIFY maturity), structured outputs from Java classes; new features sometimes land slightly later |
| Frameworks | LangChain.js / Vercel AI SDK (optional; not needed) | **Spring AI 1.x** (ChatClient, structured output, PgVectorStore, document readers). Useful but opinionated; we would keep our own pipeline for control over tenant isolation. |
| Streaming | Not required for WhatsApp (whole message sent) | Not required |
| Eval tooling | JS/Python ecosystems richer (promptfoo etc., usable as external tools in either option) | Fewer native Java eval tools; external tools work the same |
| Anthropic SDK (future provider swap) | Official TS SDK | Official Java SDK (VERIFY) |

**Assessment:** A slightly ahead (newest features first, larger AI tooling ecosystem). The gap has narrowed a lot since 2024. Scores: A 4.5 · B 4.0.

## 6. pgvector and hybrid search

Hybrid search (vector + `tsvector`/trigram + Reciprocal Rank Fusion) is **hand-written SQL in both options**, e.g. a CTE that fuses two ranked lists. Both have pgvector type support (Drizzle vector column / `pgvector` npm vs `com.pgvector` + `hibernate-vector`). Java's `JdbcClient`/jOOQ is very comfortable for complex SQL. Drizzle's `sql` template is equally capable. Scores: A 4.0 · B 4.0.

## 7. Background jobs, retries, idempotency and transactional outbox

### 7.1 Option A — BullMQ + Redis + custom outbox

- BullMQ is mature: delayed jobs, repeatable jobs, retries with backoff, rate limiters, priorities, parent/child flows, Bull Board dashboard. Per-group fairness ("groups") is a paid BullMQ Pro feature.
- Because Redis is a separate store, **the outbox is mandatory** for atomic "commit + enqueue". That means a custom table, relay and monitoring (~300–500 lines plus tests).
- One more stateful service (Redis) on the critical job path, though it is needed anyway for rate limits and pub/sub.

### 7.2 Option B — Java job framework options

| Framework | Store | Transactional enqueue | Strengths | Weaknesses | Fit |
|---|---|---|---|---|---|
| **db-scheduler** | PostgreSQL (`SKIP LOCKED`) | **Yes**, when it uses the Spring-managed DataSource inside the business transaction (VERIFY) | Simple, Apache-2.0, clustered, high throughput for this scale, recurring + one-time tasks, no extra infra | Minimal UI (community dashboard), no built-in rate limiting or priorities (rate limits via Bucket4j) | **Recommended** for work queues |
| **JobRunr (OSS)** | PostgreSQL (RDBMS storage; Redis storage removed in recent versions — VERIFY) | Transaction-aware enqueue is a **JobRunr Pro** feature (VERIFY) | Excellent built-in dashboard, lambda-based API, retries with exponential backoff, recurring jobs | Rate limiting/mutexes, priority queues, batches and several workflow features are **Pro (paid)** (VERIFY) | Good alternative if the dashboard is valued; check licence |
| **Quartz** | JDBC job store (clustered) | Yes (JDBC store in same DB) | Robust cron scheduling | Built for scheduling, not high-volume per-message work queues; heavy API | Cron only (or use db-scheduler recurring tasks instead) |
| **Spring Modulith Event Publication Registry** | PostgreSQL | **Yes, a built-in transactional outbox** for application events | Domain events persisted in the same transaction and re-published on failure; can externalise to brokers later | It is an event mechanism, not a delayed-job scheduler | **Recommended** for domain events (replaces the custom outbox) |
| Redisson / Redis queues | Redis | No | Delayed queues, distributed locks | Less complete than BullMQ; outbox still needed | Not recommended |
| Kafka / RabbitMQ + Spring | Broker | Via outbox | High scale | Extra infrastructure, unjustified at MVP scale | Not recommended now |

**Recommended B design:** Modulith event registry (outbox) → listeners schedule **db-scheduler** executions in the same transaction → idempotent handlers. No Redis on the job path. Throughput of a PostgreSQL-backed queue is comfortably above the MVP target (AS-03: ~50k messages/day ≈ 0.6/s average, peaks of tens per second). Re-evaluate at ~100× that volume.

Note for fairness: Option A could equally swap BullMQ for **pg-boss** (PostgreSQL-backed) to get transactional enqueue. As specified (BullMQ + outbox), both designs are sound.

**Assessment:** tie with different trade-offs. A has the richer queue feature set and dashboard, plus a custom outbox. B has transactional enqueue and a framework-provided outbox, but a thinner queue UI and some JobRunr features gated as paid. Scores: A 4.0 · B 4.0.

## 8. Razorpay integration and subscription billing

Both have official server SDKs (Node with TS types; Java). Signature verification is a few lines of HMAC-SHA256 in either. The billing state machine (13 §2.2) is plain domain code. Spring Statemachine is available but unnecessary. Scores: A 4.0 · B 4.0.

## 9. Document processing and ingestion

| Format | Option A (Node) | Option B (Java) |
|---|---|---|
| PDF | `pdfjs-dist`: good text extraction; layout/ordering issues on complex PDFs | **PDFBox 3**: mature extraction, better control of reading order; Tika wraps it |
| DOCX | `mammoth`: good for text/HTML, limited fidelity for tables | **POI XWPF / Tika**: full fidelity incl. tables, headers |
| XLSX | `exceljs` (maintenance pace has slowed — VERIFY) or SheetJS (community edition distributed from its own CDN, not current npm — licence/distribution quirk) | **POI streaming (SAX/XSSF event model)**: handles 20k+ rows in bounded memory |
| Zip-bomb / XXE protection | Must be implemented manually (inflate ratio checks, entity-safe XML parsing) | **Built in**: POI `ZipSecureFile` minimum inflate ratio and max entry size; secure XML parser defaults |
| Format detection | `file-type` (magic bytes) | Tika detector (magic + container inspection) |
| CPU work | Blocks the event loop; must run in `worker_threads` or a separate process | Runs on normal threads; isolate in the worker process with memory limits |

Option A's realistic mitigation for complex documents is to run **Apache Tika Server** (a JVM container) as a sidecar. That brings back a JVM and its memory footprint for this one function.

**Assessment:** B clearly stronger. Scores: A 3.0 · B 5.0.

## 10. Scalability and production performance

### 10.1 Workload profile

Mostly IO-bound: webhooks (small JSON), DB queries, LLM calls lasting 2–10 s, Meta API calls. There is periodic CPU-bound work: document parsing, chunking, token counting, CSV/XLSX exports, analytics rollups.

| Aspect | Option A | Option B |
|---|---|---|
| IO concurrency | Excellent (event loop) | Excellent with **virtual threads** (Java 21+): blocking-style code, thousands of concurrent in-flight LLM calls |
| CPU-bound work | Single-threaded per process; needs worker threads or more processes | Multi-core parallelism natively |
| Tail latency under mixed load | One CPU-heavy job can stall a process's event loop if misplaced | More forgiving |
| Startup time | ~1–2 s | ~3–8 s (Spring Boot + Hibernate); 1–2 s with CDS/AOT cache; GraalVM native possible but adds build complexity (not recommended for MVP) |
| Headroom at MVP target | Far beyond need | Far beyond need |

Scores: A 4.0 · B 4.5 (more robust for mixed CPU/IO workloads; both exceed MVP needs).

### 10.2 JVM memory: the actual impact

**Where JVM memory goes** (typical Spring Boot 3/4 service with Web, Security, JPA/Hibernate, Hikari, Actuator, Micrometer, Jackson, Flyway; values are from common production measurements and should be confirmed by a measured spike in Stage 1):

| Component | Option B api | Option B worker (with POI/PDFBox/Tika) |
|---|---|---|
| Java heap (live set at MVP load) | 120–250 MB | 200–600 MB (spikes during large documents) |
| Metaspace (loaded classes) | 90–140 MB | 120–180 MB |
| Code cache (JIT) | 30–60 MB | 30–60 MB |
| Thread stacks | 10–40 MB (virtual threads keep this low) | 10–30 MB |
| GC structures, direct buffers, misc. native | 40–80 MB | 50–100 MB |
| **Resident memory (RSS)** | **≈ 300–500 MB** | **≈ 450–900 MB** |
| **Container size to allocate** | **1 GB** (`-XX:MaxRAMPercentage=60`) | **1.5–2 GB** |

**Equivalent Option A** (NestJS + Drizzle + BullMQ + pino):

| | api | worker (with pdfjs/exceljs/mammoth) |
|---|---|---|
| RSS | ≈ 120–250 MB | ≈ 200–600 MB (exceljs loading a large workbook can exceed 500 MB) |
| Container size | 512 MB–1 GB | 1 GB |

Key points that generic estimates miss:

1. **Heap is not the whole story.** Metaspace + code cache + native memory add ~150–250 MB above the heap. Setting container memory equal to `-Xmx` causes OOM-kills. Size from measured RSS.
2. **Default JVM ergonomics are wrong for containers**: by default the heap gets only 25 % of container RAM. Set `-XX:MaxRAMPercentage=60–70`, and use `-XX:+UseSerialGC` for ≤ 1 vCPU / ≤ 1 GB containers (lower overhead than G1), or G1 above that.
3. **Startup memory spikes** (class loading, Hibernate metamodel) briefly exceed steady state. Health-check grace periods of 30–60 s are needed.
4. **The worker difference is mostly the parsers, not the JVM**: Node parsers buffer whole documents too. The gap narrows to ~0.5–1 GB per worker replica.
5. Mitigations: AppCDS / Spring AOT cache (−20–30 % startup, slightly lower metaspace), virtual threads (smaller stacks), streaming POI, a parsing-only worker deployment scaled to 1 replica.

**Cost impact** (DigitalOcean App Platform approximate list prices — VERIFY: ~US$12 per 1 GB container, ~US$25 per 2 GB):

| Environment | Option A | Option B | Monthly difference |
|---|---|---|---|
| Pilot (1× api, 1× worker) | api 1 GB + worker 1 GB ≈ US$24 | api 1 GB + worker 2 GB ≈ US$37 | **+ US$13 (≈ ₹1.1k)** |
| MVP launch (2× api, 2× worker) | ≈ US$48 | ≈ US$74 | **+ US$26 (≈ ₹2.2k)** |
| Staging | ≈ US$24 | ≈ US$37 | + US$13 |
| **Total (launch + staging)** | | | **≈ + US$40/month (≈ ₹3.4k), ~10–17 % of launch infrastructure (US$230–400)** |
| If Option A adds a Tika sidecar for document quality | | | difference shrinks to ≈ + US$15–25 |

Local development: B needs ~1.5 GB more RAM (two JVMs + IDE). Comfortable on a 16 GB machine.

## 11. Testing, monitoring and debugging

| Aspect | Option A | Option B |
|---|---|---|
| Integration tests | Testcontainers-node (good) | Testcontainers Java (original, most mature), Spring Boot `@ServiceConnection`, context caching |
| Architecture tests | dependency-cruiser | **ArchUnit + Spring Modulith verification** (module boundaries enforced in tests) |
| HTTP fakes for Meta/Razorpay/OpenAI | nock / msw | WireMock (very mature) |
| Test speed | Fast startup; Vitest is quick | Slower Spring context startup (seconds); mitigated by test slices and context caching |
| Production observability | OTel Node SDK (auto-instrumentation good, some ESM gaps) | **OTel Java agent**: zero-code, very broad auto-instrumentation; Micrometer metrics; Actuator health/metrics |
| Production debugging | Heap snapshots, `--inspect`, clinic.js; async stack traces improved but still harder | **JFR, async-profiler, thread dumps, heap dumps**: excellent for production diagnosis |
| Type safety | TS strict: strong at compile time; erased at runtime (Zod needed at boundaries) | Java static typing at compile and run time; Bean Validation at boundaries |

Scores: A 3.5 · B 4.5.

## 12. Development effort and maintainability for this founder

This section is a **personal advantage** assessment, kept separate from technical merit.

| Factor | Option A | Option B |
|---|---|---|
| Backend language and framework familiarity | New: Node runtime model (event loop, async pitfalls), npm/pnpm ecosystem, ESM/CJS issues, NestJS conventions | **Existing**: Java, Spring Boot, transactions, JDBC; Oracle VPD concepts transfer to RLS |
| Ability to **review** security-critical generated code (RLS, auth, payments, idempotency) | Reduced in an unfamiliar runtime: subtle async or context bugs are harder to spot | **High**: the founder is the human safety net for AI-generated code, and this is where it matters most |
| Debugging production incidents alone at 2 am | Learning curve | Familiar tools (thread dumps, logs, IntelliJ) |
| Frontend | Must learn Next.js/React/TS | Must learn Next.js/React/TS (**same in both**) |
| PostgreSQL vs Oracle learning | Same in both | Same in both |

Estimated founder ramp-up before confidently reviewing backend PRs (estimates, not measurements): **A ≈ 4–8 weeks** of exposure, **B ≈ 1–2 weeks** (Spring Boot 4 / Modulith / virtual-thread updates only).

Scores (personal): A 2.5 · B 4.5.

## 13. Claude Code development effectiveness

Claude is strong in both ecosystems. The differences that matter:

| Factor | Option A | Option B |
|---|---|---|
| End-to-end type checking across web ↔ API | **Native**: one `tsc` run catches contract breaks | Via generated client: a codegen step in the loop; still type-checked |
| Feedback loop speed (edit → compile → test) | Fast | Slower: Maven/Gradle compile + Spring context tests; mitigated with test slices, Testcontainers reuse, build daemon |
| Code volume per feature | Lower | Higher (≈ 20–40 % more lines; records and Lombok-free modern Java reduce this). More tokens and more to review, but very explicit. |
| Runtime-only errors that compile cleanly | Config/DI errors at boot; untyped JSON at boundaries | Spring "magic": bean wiring, proxy/`@Transactional` self-invocation, lazy-loading exceptions. Caught by context-load tests. |
| Toolchain friction | ESM/CJS, tsconfig, bundler config churn | Stable build tooling; dependency convergence occasionally |
| Number of toolchains Claude must operate | One | Two |

**Assessment:** a small edge for A in iteration speed and single-toolchain simplicity. Not decisive; Claude produces production-grade Spring code reliably. Scores: A 4.5 · B 4.0.

## 14. Infrastructure and hosting costs

From §10.2, Option B costs ≈ **US$25–40 per month more** (≈ ₹2–3.4k) at MVP scale on DigitalOcean, mostly the larger worker containers. That is ~10–17 % of planned launch infrastructure spend, or about the revenue of 2–4 Starter-plan tenants (₹999 hypothesis). On AWS Fargate the difference is similar (memory is billed per GB-hour). Option B removes Redis from the job path, but Redis remains for rate limits and pub/sub, so there is no saving there. Scores: A 4.5 · B 4.0.

## 15. Two-language complexity (Option B only): actual cost

| Overhead | Impact | Mitigation |
|---|---|---|
| Two build systems (Maven/Gradle + pnpm), two dependency trees, two vulnerability scanners | CI config ~1.5× larger; two update streams (Renovate handles both) | One CI workflow with path filters; Renovate for both |
| API contract duplication | DTOs in Java; TS types for web | springdoc → `openapi-typescript`/`orval` codegen; CI fails if the generated client is stale |
| Validation duplicated | Server (Bean Validation) is authoritative; client validation is UX only | Generate Zod schemas from OpenAPI |
| Shared constants (permissions, enums) | Must stay in sync | Generated from OpenAPI or a single JSON source |
| Local dev | JVM + Node + Docker | Single `make dev` / script |
| Two Docker base images and patch cycles | Extra maintenance | Distroless/Temurin + Node slim, automated rebuilds |
| Context switching for developers and Claude | Moderate | Clear repo layout (`backend/`, `web/`) |
| Next.js still needs a Node server in production (SSR) | Node runtime present in both options | Optionally build the dashboard as a static export served from CDN/object storage (possible because all business logic lives in the API) |

Estimated effort overhead (estimate): **~1 extra week in Stage 1**, then **~3–5 % ongoing**. Real, but modest.

## 16. Scores

### 16.1 Implementation complexity (out of 10; higher = more complex)

| Perspective | Option A | Option B | Reason |
|---|---|---|---|
| Neutral team fluent in both stacks | **6.0** | **6.5** | A: more DIY (auth plumbing, outbox, boundaries). B: two languages, Spring configuration depth. |
| This founder (Java/Spring/Oracle background) | **7.5** | **5.5** | A adds a new backend runtime on top of learning Next.js; B only adds Next.js |

### 16.2 Weighted comparison (scores 1–5; weights sum to 100)

| # | Criterion | Weight | A | B | A weighted | B weighted |
|---|---|---:|---:|---:|---:|---:|
| 1 | RLS & tenant isolation | 12 | 4.0 | 4.5 | 9.6 | 10.8 |
| 2 | Authentication, authorization, security | 10 | 3.5 | 4.5 | 7.0 | 9.0 |
| 3 | Meta WhatsApp / Embedded Signup | 4 | 4.5 | 4.5 | 3.6 | 3.6 |
| 4 | OpenAI, embeddings, RAG | 8 | 4.5 | 4.0 | 7.2 | 6.4 |
| 5 | pgvector & hybrid search | 3 | 4.0 | 4.0 | 2.4 | 2.4 |
| 6 | Jobs, retries, idempotency, outbox | 10 | 4.0 | 4.0 | 8.0 | 8.0 |
| 7 | Razorpay & billing | 2 | 4.0 | 4.0 | 1.6 | 1.6 |
| 8 | Document processing | 6 | 3.0 | 5.0 | 3.6 | 6.0 |
| 9 | Scalability & performance | 5 | 4.0 | 4.5 | 4.0 | 4.5 |
| 10 | Testing, monitoring, debugging | 8 | 3.5 | 4.5 | 5.6 | 7.2 |
| 11 | **Founder effort & maintainability (personal)** | 10 | 2.5 | 4.5 | 5.0 | 9.0 |
| 12 | Claude Code effectiveness | 6 | 4.5 | 4.0 | 5.4 | 4.8 |
| 13 | Infrastructure cost | 4 | 4.5 | 4.0 | 3.6 | 3.2 |
| 14 | Hiring & long-term maintenance | 7 | 4.0 | 4.0 | 5.6 | 5.6 |
| 15 | Stack coherence (two-language overhead) | 5 | 5.0 | 3.0 | 5.0 | 3.0 |
| | **Total (out of 100)** | **100** | | | **77.2** | **85.1** |
| | **Technical only (excl. #11, normalised to 100)** | 90 | | | **80.2** | **84.6** |

Weighted = score ÷ 5 × weight.

**Sensitivity check.** Ignore the founder factor entirely **and** double the weights of the three criteria where A leads (#4 AI ecosystem, #12 Claude effectiveness, #15 stack coherence). The result is then a **near tie (A 82.4 vs B 82.8)**. So Option A wins only if the founder's experience is irrelevant **and** AI-ecosystem velocity and single-stack simplicity are valued at about twice this analysis's weights.

## 17. Hiring and long-term maintenance

| Factor | Option A | Option B |
|---|---|---|
| India talent pool | Large Node/TS full-stack pool, common in startups | Very large Java/Spring pool, strong in enterprise; Spring + React full-stack profiles also common |
| Small-team staffing (1–3 engineers) | One full-stack TS profile covers everything | Need Java backend + React skills; full-stack Java/React developers exist but are a narrower pool |
| Release cadence and upgrades | Node LTS every year; Nest majors roughly yearly; frequent npm dependency churn | Spring Boot minor releases every ~6 months with ~13 months OSS support (VERIFY); predictable major migrations (e.g. 3 → 4) |
| Long-term stability | Ecosystem moves fast | Conservative, long-lived APIs |

Scores: tie (A 4.0 · B 4.0). The considerations offset each other.

## 18. Summary: technical vs personal advantages

| | Option A — NestJS | Option B — Spring Boot |
|---|---|---|
| **Technical advantages** | Single language and toolchain; native end-to-end types; richest AI/LLM SDK ecosystem; BullMQ feature set; lower memory and cost; faster edit-test loop | Spring Security maturity (less custom security code); centralised RLS context hook + Hibernate `@TenantId`; Modulith boundary verification and built-in outbox; transactional PostgreSQL job queue; far stronger document parsing with built-in zip-bomb protection; virtual threads for mixed workloads; best-in-class production observability and debugging |
| **Technical disadvantages** | More hand-written security and outbox plumbing; weaker document parsing (may need a JVM Tika sidecar anyway); event-loop sensitivity to CPU work; deeper npm supply-chain exposure | Two languages and toolchains with contract codegen; ~US$25–40/month more memory cost; slower feedback loop; Spring runtime "magic" pitfalls; some JobRunr features paid |
| **Personal advantages (founder)** | — | Existing Java/Spring/Oracle expertise: can review, debug and own security-critical backend code from day one |

## 19. Recommendation (PROPOSED for D-01, not approved)

**Option B — Spring Boot (Java 25 or 21 LTS, Spring Boot 4.x) with Next.js + TypeScript for the dashboard.**

Reasons, in order of weight:

1. **Technical merit is modestly in B's favour even without the founder factor (84.6 vs 80.2).** The advantages sit in the areas that matter most for this product: tenant isolation, authentication, document ingestion and operability.
2. **Human review of security-critical code.** With Claude generating most of the code, the founder's ability to scrutinise RLS context handling, auth, payment verification and idempotency is a real control, not a convenience. It is much stronger in a familiar stack.
3. **The costs of B are known and bounded**: about US$25–40/month extra infrastructure, and roughly one extra week in Stage 1 plus 3–5 % ongoing for the two-language contract pipeline.

**When to choose A instead:** if the founder expects to hand backend ownership to TypeScript full-stack hires soon, does not intend to review backend code personally, and values AI-feature iteration speed and one-toolchain simplicity above the points above.

### 19.1 Knock-on changes if Option B is approved

These documents describe Option A specifics. They would be updated **after** approval, as part of finalising Stage 0, not now:

| Document | Change |
|---|---|
| 02 §1, §6, §7 | Stack table, repo layout (`backend/` Maven/Gradle multi-module with Spring Modulith; `web/` Next.js; `contracts/` generated client) |
| 03 §7 | Flyway instead of drizzle-kit |
| 04 §4 | Context hook example in Java (transaction-begin `set_config`) |
| 07 §2 | Provider interfaces in Java |
| 09 | db-scheduler + Modulith event registry instead of BullMQ + custom outbox (**D-13 changes accordingly**) |
| 12 | Stage 1 backlog items F-01–F-10 re-expressed for Maven/Gradle + pnpm |
| 14 | D-04 stack bundle restated for Java |
