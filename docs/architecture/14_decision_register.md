# 14 — Decision Register (owner approval required)

Stage 0 deliverable · Status: **All decisions PENDING owner approval.** Nothing below is in effect until approved. Approved decisions become ADRs in `docs/decisions/` at the start of Stage 1.

Revision 2 (8 Dec 2026): the owner selected **Option B (Spring Boot)** as the preferred architecture. D-01, D-04 and D-13 are restated accordingly and remain **PENDING OWNER APPROVAL**. New decisions D-05c and D-27 to D-30 arose from the Spring Boot finalisation, and D-16 and D-20 are revised.

Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): D-04 and D-30 reworded so that no version line is presented as GA or compatible without primary-source evidence and experiment E-0; D-13 now includes the pre-tenant routing task, the dispatch ledger and atomic dead-lettering; new **D-31** (api/worker privilege separation). **D-01, D-04, D-13 remain PENDING OWNER APPROVAL; D-30 and D-31 remain pending.** Nothing was approved in this pass.

Legend: **Blocks** = earliest stage that cannot start without the decision.

| ID | Decision | Options | Recommendation | Blocks | Status |
|---|---|---|---|---|---|
| **D-01** | Backend framework | Option A: NestJS · **Option B: Spring Boot** | **Owner-selected preferred option: B — Spring Boot (Java) backend, run as `api` and `worker` profiles of one application, with a Next.js + TypeScript dashboard.** Weighted score B 85.1 vs A 77.2 (technical-only 84.6 vs 80.2); see [15](15_backend_framework_comparison.md). Architecture pack revised for B (02–13). | Stage 1 | **PENDING OWNER APPROVAL** |
| **D-02** | Market & currency | India-only, INR, GST · multi-country | **India-first, INR, GST invoices; Asia/Kolkata default; extensible currency fields** | Stage 3 (tz), 9 | Pending |
| **D-03** | Plan quotas, trial, overage, provider-charge pass-through, file/storage limits | — | Propose starting values for owner edit, e.g. Starter: 2 seats, 1 number, 1,000 AI replies, 50 MB KB; Growth: 5 seats, 3,000 AI replies, 200 MB, workflows; Pro: 15 seats, 10,000 AI replies, 1 GB. 14-day trial, no card. Hard stop on AI at quota (route to human), no overage billing in MVP. Meta charges paid directly by tenant. 10 MB per file. | Stage 9 (placeholders before) | Pending |
| **D-04** | Core engineering stack bundle (follows D-01) | — | **Java 25 LTS (fallback 21); Spring Boot 4.x — release line 4.2.x or 4.1.x settled by D-30 after experiment E-0 (no line is claimed GA-verified or compatible yet); Maven; Spring Modulith; Spring Data JPA/Hibernate 7 with `@TenantId` + `JdbcClient` for native SQL; Flyway; Spring Security 7; springdoc-openapi → openapi-typescript + openapi-fetch; Bucket4j + Valkey; Resilience4j; openai-java; pgvector-java; Tika (detection) + PDFBox + POI; JUnit 5 + Testcontainers + ArchUnit + WireMock; Logback JSON + Micrometer + OpenTelemetry agent; Next.js 16 + pnpm.** Full table and verification status: [02 §6](02_system_architecture.md). *Replaces:* Drizzle, BullMQ, Zod (backend), pnpm+Turborepo monorepo, Vitest (backend), pino. | Stage 1 | **PENDING OWNER APPROVAL** |
| **D-05** | Authentication approach | Built-in (Spring Security) · Auth0/Clerk/Cognito · Keycloak | **Built-in with Spring Security 7 (argon2id, opaque hashed-token sessions, CSRF SPA pattern, TOTP MFA mandatory for Super Admin)**; sub-decisions: CAPTCHA provider (Turnstile), breached-password check (k-anonymity API) — [05](05_auth_rbac.md) | Stage 2 | Pending |
| **D-05b** | Multi-tenant user membership | One user → many tenants · one tenant per user | **Many, with explicit tenant switch** | Stage 2 | Pending |
| **D-05c** | Session storage mechanism | Custom `SecurityContextRepository` over `user_sessions` with SHA-256 hashed tokens · Spring Session JDBC/Redis (stores session IDs in plaintext) | **Custom hashed-token repository** (keeps the original "hash only" security requirement) — 05 §1.3 | Stage 2 | Pending |
| **D-06** | Role permissions (Manager scope; optional `platform_support` role) | — | Matrix in 05 §2.2: Manager **cannot** manage AI config, knowledge, members, billing, exports; agent sees assigned + unassigned queue | Stage 2 | Pending |
| **D-07** | WhatsApp numbers for pilots | New numbers · migrate existing from WhatsApp Business app · coexistence onboarding | **Pilot with new/test numbers first; evaluate coexistence in Stage 4** (VERIFY availability) | Stage 4 | Pending |
| **D-08** | Meta partnership model | Tech Provider · Solution Partner · manual tokens only | **Tech Provider + Embedded Signup; admin-assisted manual-token fallback for pilots only** | Stage 4 | Pending |
| **D-09** | Support access policy | Owner approval always · optional per tenant · never | **Reason + 60-min read-only session; tenant can require owner approval; visible in tenant audit log; admin IP allow-list if feasible** | Stage 3 | Pending |
| **D-10** | AI provider & data handling | Models, ZDR application, prompt logging | **OpenAI behind abstraction; small model for classification, mid-tier for replies (IDs chosen in Stage 5 after VERIFY); no prompt/completion storage by default; apply for ZDR if eligible; monthly spend cap + alerts** | Stage 5 | Pending |
| **D-11** | Data retention & deletion | — | Messages/conversations/customers/leads: 24 months after last activity (tenant may shorten); webhook payloads 30 d; ai_runs 12 m; audit 12 m online + 3 y archive; financial records 8 y (VERIFY); cancelled tenant: 30 d read-only → archive → purge after 90 d; doc deletion ≤ 24 h | Stage 2 (schema), 11 (jobs) | Pending — **needs legal input** |
| **D-12** | Razorpay model | Orders per period · Subscriptions (auto-debit) | **Orders per period for MVP** (13 §2.1) | Stage 9 | Pending |
| **D-13** | Event / job processing (follows D-01) | Spring Modulith event registry + db-scheduler · JobRunr OSS/Pro · Quartz · BullMQ (Node only) | **Spring Modulith event publication registry (transactional outbox) + db-scheduler (PostgreSQL) for execution, retries and recurring tasks; `job_dead_letters` with operator replay; no Redis on the job path. Revision 3 adds: restricted pre-tenant routing task for ingress webhooks; `task_dispatches` ledger for once-only tasks; transactional scheduling and atomic dead-lettering, proven by experiments E-3/E-4, with a documented fallback; lock + watermark AI debounce; priority scheduling optional (E-8)** — [09](09_background_jobs.md). *Replaces:* BullMQ + custom outbox. | Stage 1 | **PENDING OWNER APPROVAL** |
| **D-14** | Hosting provider & region | DigitalOcean BLR1 · AWS ap-south-1/2 | **DigitalOcean BLR1 for pilot/MVP** (cost, simplicity), portable design; AWS if managed KMS is required — 11 §2 | Staging (Stage 4) | Pending — **cost decision** |
| **D-15** | Availability, backup, DR | — | 99.5 %; HA DB at production launch (single node in pilot); PITR ≥ 7 d; nightly logical backup to separate region; RPO ≤ 5 min / RTO ≤ 4 h; quarterly restore drill | Stage 11 (pilot earlier) | Pending |
| **D-16** | Malware scanning and parser isolation | ClamAV container · commercial scanning API · none; parsing in child JVM · in-process | **ClamAV (clamd) as its own container, fail-closed; document parsing in a short-lived child JVM with heap and time limits** (07 §8). Cost: ClamAV needs ~1–1.5 GB RAM, ≈ US$25/month per environment (11 §6). | Stage 6 (container in Stage 1 local stack) | Pending — **cost** |
| **D-17** | Product/menu catalogue | KB + Quick Facts · structured catalogue in MVP | **KB + Quick Facts in MVP**; structured catalogue post-MVP | Stage 6 | Pending — **scope** |
| **D-18** | KB formats & OCR | — | PDF (text), DOCX, XLSX, TXT, MD, CSV; **no OCR in MVP** | Stage 6 | Pending — **scope** |
| **D-19** | Repo visibility & code scanning | Private + GitHub Advanced Security (paid) · private + free tools · public | **Private repo; free tooling (gitleaks, Renovate/Dependabot, SpotBugs + Find Security Bugs, OWASP Dependency-Check/OSV-Scanner, Semgrep CE, ESLint)**; revisit GHAS later | Stage 1 | Pending — **cost** |
| **D-20** | Repository structure | — | **`backend/` (Maven, single Spring Boot app with Modulith packages), `web/` (Next.js), `contracts/` (generated OpenAPI + TS client), `infra/`, `docs/`, `scripts/`** — [02 §7](02_system_architecture.md); keep existing doc file names | Stage 1 | Pending |
| **D-21** | Scope additions from gap analysis | G-01 consents, G-02 appointments, G-03 Quick Facts, G-05 email/in-app notifications, G-07 in-app templates, G-14 identity model, G-16 rate limits | **Accept all as MVP** (small, risk-reducing) | Stages 4–8 | Pending — **scope change, BRD §17** |
| **D-22** | Deferred items | Voice transcription, image understanding, broadcasts, visual workflow builder, custom roles, SSO, native apps, WhatsApp staff alerts, catalogue, OCR | **Defer all post-MVP** | — | Pending |
| **D-23** | Latency & SLO targets | — | Webhook ACK p95 < 500 ms; AI reply p95 < 12 s; inbox realtime p95 < 2 s | Stage 4/5 tests | Pending |
| **D-24** | Language behaviour | Native script only · also romanised/code-mixed | **Support romanised and code-mixed input; reply in customer's style; dashboard English-only** | Stage 5 | Pending |
| **D-25** | Staff conversation visibility default | assigned only · assigned + unassigned queue · all | **Assigned + unassigned queue (tenant-configurable)** | Stage 7 | Pending |
| **D-26** | Commit policy for Stage 0 docs | Commit to `main` · feature branch + PR · leave uncommitted | Recommendation: branch `stage-0/architecture` + PR for review. **Owner instruction (8 Dec 2026): no branch, commit or push yet.** | — | Pending |
| **D-27** | Product/base package name and domain | — | Choose a neutral product name → Java base package (e.g. `com.<company>.<product>`), Maven groupId, domain for staging. Placeholder `<base>` used in docs. | Stage 1 | Pending — **owner input** |
| **D-28** | Licensing-sensitive infrastructure choices | Valkey (BSD) · Redis 8 (AGPL/RSAL/SSPL); S3 emulator: S3Mock/LocalStack · MinIO (AGPL; distribution changes reported) | **Valkey for cache/pub-sub; S3Mock or LocalStack for local/test** (VERIFY) — [02 §6.2](02_system_architecture.md) | Stage 1 | Pending |
| **D-29** | TOTP library | e.g. `java-otp` · `dev.samstevens.totp` · hand-written RFC 6238 | Choose a maintained, permissively licensed library after VERIFY at Stage 2; integrate as a Spring Security MFA factor | Stage 2 | Pending |
| **D-30** | Spring Boot release line | 4.2.x (GA and OSS support to Dec 2027 reported by **secondary sources only**) · 4.1.x (support to Jul 2027, secondary sources) | **Conditional.** Choose 4.2.x only if all of these hold: (1) Spring Boot 4.2 GA confirmed on spring.io; (2) a Spring Modulith line that supports Boot 4.2 is GA per spring.io (2.2 GA is **not** verified); (3) a springdoc-openapi release declares Boot 4.2 support; (4) the db-scheduler Boot 4 starter works with it; (5) experiment E-0 passes. Otherwise 4.1.x with the matching Modulith line (2.1.x GA verified), provided E-0 passes for that set; upgrade later | Stage 1 (settled by E-0) | Pending — conditional, VERIFY |
| **D-31** | API / worker privilege separation | Shared runtime role with code-level guards · separate roles and credentials per process | **Separate DB roles `app_runtime` (api) and `app_worker` (worker) with separate pools, minimum grants and an expected-grants check; token-material function executable by `app_worker` only; master key and sealing private key only in the worker; Embedded Signup code sealed by the api for the worker; all Graph calls with tenant tokens run in the worker (affected endpoints become `202 Accepted`)** — [04 §2](04_tenant_isolation_rls.md), [06 §3–4](06_whatsapp_integration.md). Cost: none directly; database connection budget to VERIFY (11 §6) | Stage 1 (F-06) | Pending |

## Changes to D-04 and D-13 resulting from D-01 (summary)

| Area | Before (Option A) | After (Option B) | Where documented |
|---|---|---|---|
| Runtime / framework | Node.js + NestJS | Java 25 LTS + Spring Boot 4.x | 02 §6 |
| Build / repo | pnpm + Turborepo monorepo (`apps/`, `packages/`) | Maven `backend/` + pnpm `web/` and `contracts/typescript` | 02 §7 |
| Data access / migrations | Drizzle ORM + drizzle-kit SQL | Spring Data JPA (Hibernate 7) + `JdbcClient`; Flyway SQL | 03 §7–8 |
| Tenant context | `AsyncLocalStorage` + `withTenant` helper | `ScopedValue` `TenantContext` + `TenantAwareJpaTransactionManager` + Hibernate `@TenantId` | 04 §4 |
| Outbox / jobs | Custom outbox table + relay + BullMQ (Redis) | Modulith event publication registry + db-scheduler (PostgreSQL); `job_dead_letters` | 09 |
| Redis role | Queues + rate limits + pub/sub + cache | Valkey for rate limits + pub/sub + cache only | 02 §1, 09 §1 |
| Auth | Assembled middleware | Spring Security 7 filter chains, method security, MFA framework | 05 §1.3 |
| Validation / contract | Zod shared types | Bean Validation + springdoc → openapi-typescript/openapi-fetch | 08 §1.1 |
| Documents | pdfjs, mammoth, exceljs | Tika detection, PDFBox, POI (streaming), child-JVM isolation | 07 §8 |
| Testing / observability | Vitest, pino, OTel Node | JUnit 5, Testcontainers, ArchUnit, Modulith tests, WireMock; Logback JSON, Micrometer, OTel Java agent | 12 §4, 02 §6 |
| Infra cost | Pilot ≈ US$100–185, launch ≈ US$230–400 | Pilot ≈ US$145–245, launch ≈ US$265–440 (JVM sizing + ClamAV container) | 11 §6 |

## External / legal items (not Claude decisions; tracked)

| ID | Item | Owner |
|---|---|---|
| X-01 | Meta business verification, Tech Provider onboarding, app review | Product owner |
| X-02 | Legal review: privacy notice, terms, DPA, consent text, children's data, cross-border AI processing, record retention | Product owner + counsel |
| X-03 | GST registration and invoice format | Product owner + accountant |
| X-04 | Pricing validation with pilot customers | Product owner |
| X-05 | Independent security review before paying customers | Product owner (cost approval) |
