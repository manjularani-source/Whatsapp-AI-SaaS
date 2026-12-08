# 12 — Implementation Backlog, Dependency Plan and Test Strategy

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): Stage 1 plan, acceptance criteria and test tooling restated for Spring Boot + Next.js. Later-stage backlog items are technology-neutral and unchanged except where noted. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): Stage 1 items F-06, F-07, F-09 and acceptance criteria AC1-3 to AC1-5 tightened; new AC1-12 and AC1-13; critical experiments E-0 to E-8 with acceptance criteria (§2.1). · Priority: **P0** = MVP must-have, **P1** = MVP should-have, **P2** = post-MVP

## 1. Stage dependency graph

```mermaid
flowchart LR
    S0[0 Architecture] --> S1[1 Foundation]
    S1 --> S2[2 Auth + tenancy + RLS]
    S2 --> S3[3 Onboarding + dashboards]
    S3 --> S4[4 WhatsApp]
    S4 --> S5[5 AI engine]
    S5 --> S6[6 Knowledge / RAG]
    S4 & S5 & S6 --> S7[7 Inbox + CRM]
    S4 & S7 --> S8[8 Workflows]
    S8 --> S9[9 Billing + metering]
    S7 & S8 & S9 --> S10[10 Analytics]
    S10 --> S11[11 Hardening + launch]
    EXT1([Meta business verification,\nTech Provider app, review]) -.needed by.-> S4
    EXT2([OpenAI API key + budget]) -.needed by.-> S5
    EXT3([Razorpay test account]) -.needed by.-> S9
    EXT4([Legal review]) -.needed before real data.-> S11
    EXT5([Hosting account D-14]) -.needed by staging.-> S4
```

**Long-lead external items should start during Stage 1** (owner actions): Meta Business Portfolio and verification, developer app, Embedded Signup configuration, app review; Razorpay account; legal counsel engagement. Meta approvals can take weeks (R-01).

## 2. Backlog by stage

### Stage 1 — Repository and engineering foundation (Spring Boot + Next.js)

**Prerequisites:** Stage 0 approved; D-01, D-04, D-13, D-19, D-20, D-26, D-27, D-28, D-31 approved; D-30 stays conditional and is settled by experiment E-0 at the start of Stage 1; exact versions pinned after re-checking every VERIFY item in [02 §6.2](02_system_architecture.md). Local tools (JDK, Node/pnpm, Docker) are installed by the owner, or by Claude only with explicit approval.

| ID | Item | P | Depends |
|---|---|---|---|
| F-01 | Repository skeleton per [02 §7](02_system_architecture.md): `backend/` (Maven parent + `app` module, `mvnw`), `web/` (Next.js 16, TS strict), `contracts/` (openapi + `@contracts/api` package), `infra/`, `scripts/`, `pnpm-workspace.yaml`, `.editorconfig`, `renovate.json` | P0 | D-01, D-04, D-20 |
| F-02 | Backend build quality: Spotless (format), SpotBugs + Find Security Bugs (or Error Prone), Maven Enforcer (Java version, dependency convergence, banned deps), license plugin report | P0 | F-01 |
| F-03 | Web build quality: ESLint, Prettier, `tsc --noEmit`, Vitest (web unit tests only) | P0 | F-01 |
| F-04 | `infra/docker/compose.yaml`: PostgreSQL 16 + pgvector, Valkey, S3 emulator, Mailpit, ClamAV; `scripts/dev-up` (sh + ps1) | P0 | F-01, D-28 |
| F-05 | Spring Boot app with profiles `api` and `worker`; virtual threads on; `@ConfigurationProperties` + `@Validated` config; `.env.example` placeholders only | P0 | F-01 |
| F-06 | Flyway baseline: DB roles (`app_migrator`, `app_runtime`, `app_worker`, `app_platform` and the NOLOGIN owner roles `app_routing`, `app_secrets`, `app_retention`, `app_support_check`) with the minimum grants of 04 §2.2 and `expected-grants.yaml`; `app` schema helper functions (`current_tenant_id()` etc.); one sample tenant table with `FORCE RLS` + policy; `event_publication`, `scheduled_tasks`, `task_dispatches` and `job_dead_letters` DDL; migrate job/CLI separate from app startup; per-profile DataSources and the startup credential guard (04 §2.1) | P0 | F-04 |
| F-07 | Tenant-context foundation (no auth yet): `TenantContext` (ScopedValue) with `runAs` / `runWithoutTenant`, `TenantAwareJpaTransactionManager` with the same-connection and auto-commit guards (04 §4.2a), `CurrentTenantIdentifierResolver`, StatementInspector guard (tests), ArchUnit rules incl. forbidden propagations (04 §4.3); tests T-TX-01…10 | P0 | F-06 |
| F-08 | Spring Modulith setup: module packages (empty), `ApplicationModules.verify()` test, documentation generation (module canvas) | P0 | F-05 |
| F-09 | Event/job skeleton: sample event → after-commit listener → ledger + `scheduleIfNotExists` (TX-B) → worker execution; `TaskIds` factory and task classes; JSON task-data serializer; `TenantTask` and `PreTenantRoutingTask` wrappers with a sample ingress event; failure handler with backoff → atomic TX-D → `job_dead_letters`; resubmission recurring task; a sample coalescing task using the lock + watermark protocol; `FaultInjector` test bean and suite FI-01…12 (09) | P0 | F-06, F-08 |
| F-10 | Observability: Logback JSON with masking, correlation-ID filter, Micrometer, Actuator (health liveness/readiness public; others on management port), OpenTelemetry agent wiring (exporter off by default) | P0 | F-05 |
| F-11 | Error handling: global `ProblemDetail` handler; no stack traces in responses | P0 | F-05 |
| F-12 | Security baseline (no login yet): Spring Security with three filter chains (05 §1.3) in deny-all form, CSRF SPA configuration, security headers, `@PublicEndpoint` + route-coverage test | P0 | F-05 |
| F-13 | Contract pipeline: springdoc; `OpenApiContractExportTest` → `contracts/openapi/openapi.json`; openapi-typescript + openapi-fetch → `@contracts/api`; drift checks; oasdiff (08 §1.1) | P0 | F-05 |
| F-14 | Web skeleton: Next.js App Router, `/api` rewrite to backend, typed client wrapper (CSRF header, problem+json), a status page calling the backend health/info endpoint through the generated client | P0 | F-13 |
| F-15 | Testing setup: JUnit 5, AssertJ, Testcontainers (Postgres+pgvector, Valkey, S3 emulator, ClamAV) with reusable containers; WireMock; baseline tests | P0 | F-06 |
| F-16 | GitHub Actions: `backend.yml` (`./mvnw -B verify`), `web.yml`, `contracts.yml`, `security.yml` (gitleaks, dependency + licence checks); path filters; caching; actions pinned by SHA | P0 | F-02, F-03, F-13, F-15 |
| F-17 | Container build definitions (backend Jib or Dockerfile on Temurin JRE with container memory flags; web Dockerfile). Images built in CI only; **no registry push or deploy** | P1 | F-16 |
| F-18 | README (local setup on Windows and macOS/Linux), `docs/decisions/` ADRs for approved decisions, PROJECT_STATUS update, Stage 1 completion report | P0 | all |

**Stage 1 acceptance criteria**

| # | Criterion | Evidence |
|---|---|---|
| AC1-1 | Clean clone builds: `./mvnw -B verify` passes (format, static analysis, unit, Modulith verification, ArchUnit, integration tests) | CI log + local log |
| AC1-2 | `pnpm install --frozen-lockfile && pnpm -r lint typecheck test build` passes for `web` and `contracts/typescript` | CI log |
| AC1-3 | Flyway migrates an empty database from scratch in CI. As `app_runtime` and as `app_worker` with no tenant context, the sample tenant table returns 0 rows and an insert is rejected. The grants catalogue matches `expected-grants.yaml`; `app_runtime` is refused EXECUTE on the sample token-material and routing functions | Integration test output |
| AC1-4 | Tenant transaction manager: tests T-TX-01…10 (04 §4.5) pass, covering first statement, same connection, rollback, read-only, `REQUIRES_NEW`, pool reuse, missing context, configuration guard, tenant switch and auto-commit guard | Integration test output |
| AC1-5 | Event → job → execution works end to end; fault-injection suite FI-01…12 (09 §8) passes; a duplicate event produces one execution; max attempts produce exactly one dead letter and no remaining execution in one commit | Integration test output |
| AC1-6 | `docker compose up` plus the backend (`api` and `worker` profiles) plus `pnpm dev`: liveness and readiness probes UP; the web status page renders data fetched through the generated client | Screenshot/log by Claude + owner check |
| AC1-7 | Contract drift checks: changing a DTO without regenerating fails CI; regenerating passes | CI run evidence |
| AC1-8 | Logs are JSON with a correlation ID; a test proves that configured secret fields are masked | Test output |
| AC1-9 | Security baseline: every endpoint except health/info returns 401/403; the route-coverage test passes; CSRF required on POST | Test output |
| AC1-10 | No secrets in repo (gitleaks clean); `.env.example` has placeholders only; licence report shows no disallowed licences (GPL/AGPL linked into our code) | CI output |
| AC1-11 | No business features implemented (no auth flows, tenants, WhatsApp, AI) | Diff review |
| AC1-12 | Critical experiments E-0 to E-7 meet their acceptance criteria in §2.1 (E-7 may be deferred to the start of Stage 6 with owner approval; E-8 is optional) and each has a short written result in the Stage 1 report | Experiment reports |
| AC1-13 | Startup credential guard: the `api` profile refuses to start with worker-only settings present, and the `worker` profile refuses to start with api-only settings present | Test output |

#### 2.1 Critical experiments (Stage 1, before feature work)

Each experiment is a small, throw-away-safe spike that proves or disproves an assumption the architecture relies on. A failed experiment **stops the stage** and goes back to the owner with options. It does not trigger a silent redesign.

| ID | Experiment | Proves | Acceptance criteria | If it fails |
|---|---|---|---|---|
| **E-0** | Dependency compatibility build | That the selected versions work together | A minimal multi-module build on the candidate Boot line (4.2.x first, then 4.1.x) with the exact candidate versions of Spring Modulith, springdoc-openapi, db-scheduler starter, Hibernate, Flyway, Testcontainers, pgvector-java and openai-java: (1) every artifact's GA release is confirmed from a **primary source** (release notes or Maven Central) and recorded with its URL; (2) `./mvnw -B verify` passes with Maven Enforcer dependency convergence and no version overrides of Boot-managed dependencies; (3) the app starts in both profiles against Testcontainers PostgreSQL; (4) a Modulith event is persisted and completed, a db-scheduler task executes, springdoc serves `/v3/api-docs`; (5) results written to an E-0 report and 02 §6.2 updated | Fall back to the previous Boot line and repeat; D-30 is then presented to the owner with the evidence |
| **E-1** | Tenant transaction manager | Same-connection and first-statement guarantees (04 §4.2a) | T-TX-01…10 pass on Hikari pool sizes 1 and 10, for both `app_runtime` and `app_worker`; zero cross-tenant rows in 1,000 alternating transactions | Redesign of context binding goes back to the owner (D-04) |
| **E-2** | Roles, grants and pre-tenant routing | 04 §2 and §3.2 | Grants catalogue equals `expected-grants.yaml`; all negative privilege tests pass (04 §11 "Process privileges" and "Platform audit scope", 04 §4.5 i); a mixed webhook payload (tenant A, tenant B, unknown number) yields exactly two route rows, each with only its tenant's changes, and one unroutable mark; `PreTenantRoutingTask` ArchUnit rule fails a deliberately non-compliant class | Owner review of D-31 |
| **E-3** | Transactional scheduling and dispatch ledger | That db-scheduler joins Spring transactions via `TransactionAwareDataSourceProxy` (09 §2.2) | FI-03: a rolled-back TX-B leaves no `scheduled_tasks` and no ledger row; FI-04 and FI-05 produce exactly one domain effect; no connection leak (pool active count back to 0) after 10,000 schedules | Switch to the documented fallback (09 §2.2) and report to the owner under D-13 |
| **E-4** | Atomic dead-lettering and recovery | TX-D (09 §5) | FI-09 and FI-10 pass; observed from a second connection at the fault point, the dead letter and the execution removal become visible together; FI-07, FI-08, FI-11 and FI-12 pass | Fallback ordering + idempotent insert (FP-12); reported under D-13 |
| **E-5** | Coalescing task concurrency (AI debounce mechanism) | Lock + watermark protocol (09 §6.1) | D-1…D-5 and D-7 pass using a sample coalescing task in place of the AI call (D-6 is added in Stage 5); sweep count 0 in normal mode | Report to the owner; the backstop sweep becomes mandatory and latency targets are re-assessed (D-23) |
| **E-6** | Contract generation | 08 §1.1 | `OpenApiContractExportTest` produces a byte-identical `openapi.json` on two consecutive runs; changing a DTO without regenerating fails CI; the generated TypeScript client compiles and is used by the web status page | Owner review of the contract pipeline |
| **E-7** | Child-JVM document parsing | 07 §8 | A 10 MB PDF, DOCX and XLSX are parsed in the child JVM within the memory and time limits; a zip bomb, an encrypted file and a macro-enabled file are rejected; the parent stays healthy when the child is killed | May be run at the start of Stage 6 instead, with owner approval |
| **E-8** (optional) | db-scheduler priority | Priority support in the pinned version (09 §4.4) | The pinned version's DDL has a `priority` column; under a backlog of 1,000 low-priority executions, a high-priority execution starts within 2 poll intervals | Priority stays off; low-priority isolation by semaphore remains the design |

### Stage 2 — Auth, RBAC, tenancy, RLS
| ID | Item | P |
|---|---|---|
| A-01 | users, sessions, email verification, password reset (argon2id, hashed tokens) | P0 |
| A-02 | Login/logout, session cookie, CSRF, rate limiting, lockout | P0 |
| A-03 | TOTP MFA (mandatory for platform admins) | P0 |
| A-04 | tenants, memberships, roles, permissions seed; `create_tenant_with_owner()` | P0 |
| A-05 | Tenant context for authenticated requests (`TenantMembershipFilter` → `TenantContext` → `TenantAwareJpaTransactionManager` from Stage 1), `@TenantId` on all tenant entities, RLS policies on all tenant tables, catalogue test | P0 |
| A-06 | Permission guard + route-coverage test; tenant switch | P0 |
| A-07 | Audit log (append-only) | P0 |
| A-08 | Tenant A/B fixtures with canaries; cross-tenant negative test suite (04 §11 rows applicable now) | P0 |
| A-09 | Breached-password check, CAPTCHA (per D-05 sub-decision) | P1 |

### Stage 3 — Onboarding & dashboards
| ID | Item | P |
|---|---|---|
| O-01 | Tenant creation wizard: profile, industry template, hours, timezone | P0 |
| O-02 | Industry templates (platform data, versioned): food & beverage, restaurant, preschool, generic | P0 |
| O-03 | Invitations & staff management | P0 |
| O-04 | Onboarding checklist state | P0 |
| O-05 | Owner dashboard shell (navigation, empty states) | P0 |
| O-06 | Super Admin console: tenants list, status changes, plans (placeholder quotas), feature flags | P0 |
| O-07 | Support sessions + tenant-visible audit | P1 |
| O-08 | Support tickets | P2 |

### Stage 4 — WhatsApp
| ID | Item | P |
|---|---|---|
| W-01 | MetaCloudApiAdapter interface + fake | P0 |
| W-02 | Webhook endpoint: verify, HMAC, `app.ingest_webhook_event()` + ingress event publication (outbox), dedupe | P0 |
| W-03 | Pre-tenant routing: `app.route_webhook_event()`, per-tenant route rows, restricted `webhook-route` task, `webhook-reconcile`; unroutable handling (04 §3.2, 09 §4.3) | P0 |
| W-04 | Inbound normalisation → customers, identities, conversations, messages | P0 |
| W-05 | Embedded Signup flow (code sealed by api, exchanged by worker task `wa-signup-complete`, status endpoint/SSE) + token envelope encryption; token material only via `app.get_wa_token_material()` | P0 (manual-token fallback P1, D-08) |
| W-06 | Outbound send job + pre-send policy gate + idempotency + rate limiting | P0 |
| W-07 | Status webhooks, monotonic status | P0 |
| W-08 | Media download/upload, scanning hook | P1 |
| W-09 | Templates CRUD; submit/delete/sync as worker tasks (`202` API) | P0 |
| W-10 | Consent records + opt-out keywords | P0 |
| W-11 | Ownership state + takeover/return endpoints (AI stub) | P0 |
| W-12 | Token health job, quality alerts, ops dashboard for webhook failures/DLQ | P1 |
| W-13 | Two-tenant message exchange test with test numbers | P0 |

### Stage 5 — AI engine
| ID | Item | P |
|---|---|---|
| AI-01 | LlmProvider abstraction + OpenAI adapter + fake | P0 |
| AI-02 | Assistant configs, versioning, publish, test console | P0 |
| AI-03 | Pipeline: debounce, lock, classify, generate (structured), post-checks, ownership re-check | P0 |
| AI-04 | Escalation rules, business hours, handover messages | P0 |
| AI-05 | Language detection & multilingual replies | P0 |
| AI-06 | Lead field extraction | P1 |
| AI-07 | ai_runs metadata, usage events, cost estimates | P0 |
| AI-08 | Evaluation harness + industry golden sets + injection & cross-tenant canary cases | P0 |
| AI-09 | Per-customer rate limits, tenant caps | P0 |

### Stage 6 — Knowledge & RAG
| ID | Item | P |
|---|---|---|
| K-01 | Collections, documents, versions; presigned upload | P0 |
| K-02 | Validation, malware scan, extraction (PDF/DOCX/XLSX/TXT/CSV/MD) | P0 |
| K-03 | Chunking, embeddings, HNSW index, hybrid search | P0 |
| K-04 | Quick Facts | P0 |
| K-05 | Retrieval integration into AI pipeline + citations | P0 |
| K-06 | Reprocess, delete with derived-data cleanup | P0 |
| K-07 | RAG evaluation + cross-tenant retrieval tests | P0 |
| K-08 | Query translation fallback for TE/HI | P1 |

### Stage 7 — Inbox & CRM
| ID | Item | P |
|---|---|---|
| I-01 | Conversation list/detail, filters, search, pagination | P0 |
| I-02 | Manual reply (text/template/media) with window rules | P0 |
| I-03 | Assignment, visibility modes, notes, tags, status | P0 |
| I-04 | Realtime SSE updates | P0 |
| I-05 | Customer profiles, dedupe/merge | P0 |
| I-06 | Leads: stages, fields, owner, follow-ups; appointments | P0 |
| I-07 | Exports (audited, async) | P1 |
| I-08 | Concurrency tests: simultaneous staff, AI/human races | P0 |
| I-09 | In-app + email notifications for escalations/assignments | P0 |

### Stage 8 — Workflows
| ID | Item | P |
|---|---|---|
| WF-01 | Workflow definition schema (JSON, versioned), validation | P0 |
| WF-02 | Event dispatcher + scheduler + step executor with idempotency | P0 |
| WF-03 | Actions: send template/text, notify staff, update lead, wait/delay | P0 |
| WF-04 | Initial templates: welcome, enquiry ack, follow-up, appointment/event reminder, staff notification | P0 |
| WF-05 | Policy enforcement (consent, window, quota, quality pause) | P0 |
| WF-06 | Execution history UI, cancel, safe retry | P0 |
| WF-07 | Form-based configuration UI (no visual designer — CONFIRMED out of scope) | P0 |

### Stage 9 — Billing & metering
| ID | Item | P |
|---|---|---|
| B-01 | Plans & limits admin (quotas per D-03) | P0 |
| B-02 | Subscription state machine: trial, active, past_due, grace, cancelled, expired | P0 |
| B-03 | RazorpayAdapter: orders (or subscriptions per D-12), checkout, signature verification | P0 |
| B-04 | Razorpay webhooks, idempotency, reconciliation job | P0 |
| B-05 | Usage events + counters + server-side quota enforcement | P0 |
| B-06 | Invoices (GST fields per D-02), payment history | P0 |
| B-07 | Upgrade/downgrade/cancel flows; dunning emails | P0 |
| B-08 | Estimated Meta charges view | P1 |

### Stage 10 — Analytics
| ID | Item | P |
|---|---|---|
| AN-01 | Metric definitions document (formulas, tz) | P0 |
| AN-02 | Rollup jobs; tenant dashboard (conversations, leads, AI-handled %, handovers, first-response time) | P0 |
| AN-03 | Usage vs limits view | P0 |
| AN-04 | Super Admin platform metrics | P0 |
| AN-05 | Reconciliation tests against fixtures | P0 |

### Stage 11 — Hardening & launch
QA report, ZAP baseline, cross-tenant pen-test suite, k6 load tests (webhook burst 50 msg/s; 200 concurrent conversations), failure-injection, backup/restore drill, runbooks (incident, token compromise, Meta ban, payment failures), privacy docs, release checklist, rollback plan, independent review (external, approval needed).

## 3. MVP acceptance criteria → backlog

| BRD §14 criterion | Backlog items |
|---|---|
| New business can register and create tenant | A-01, A-04, O-01 |
| Owner invites staff and assigns roles | O-03, A-06 |
| ≥ 2 tenants connect separate test numbers | W-05, W-13 |
| Messages associated with correct tenant/conversation | W-03, W-04, A-08 |
| AI config & retrieval isolated | AI-02, AI-08, K-07 |
| Human takeover pauses AI | W-11, AI-03, I-08 |
| Leads & follow-ups managed by authorised staff | I-06, A-06 |
| Initial workflows configurable & monitored | WF-04, WF-06 |
| Subscription & limits enforced server-side | B-02, B-05 |
| Super Admin manages tenants & monitors health | O-06, W-12 |
| Tests cover core flows, negative authz, webhook/payment idempotency | A-08, W-02, B-04 |
| Deployment, backup, restore, monitoring, incident docs | Stage 11 |

## 4. Test strategy

| Level | Tooling | Scope | Gate |
|---|---|---|---|
| Static | Backend: javac, Spotless, SpotBugs/Find Security Bugs, Maven Enforcer, ArchUnit, Spring Modulith `verify()`. Web: `tsc --noEmit`, ESLint. Both: gitleaks, dependency + licence checks | All code | Every PR |
| Unit | JUnit 5 + AssertJ (backend); Vitest (web components/utilities) | Domain logic, policy gate, state machines, prompt builder, parsers | Every PR; JaCoCo line coverage ≥ 80 % on domain packages |
| Integration | JUnit 5 + Spring Boot Test + Testcontainers (PostgreSQL+pgvector, Valkey, S3 emulator, ClamAV), Modulith module tests, WireMock | Repositories under RLS as `app_runtime` and `app_worker`, grants catalogue, transaction context, event → job pipeline, webhooks with recorded payloads, OpenAPI export | Every PR |
| Fault injection and concurrency | JUnit 5 + Testcontainers + test-only `FaultInjector`; latches for deterministic interleavings | Event → job hand-off FI-01…12, debounce D-1…D-7, transaction manager T-TX-01…10 (04 §4.5, 09 §6.1, §8) | Every PR (D-7 soak: 20 iterations per PR, 200 nightly) |
| Security (tenant isolation) | Dedicated suite + catalogue checks + canaries | 04 §11 matrix | Every PR from Stage 2; failures block merge |
| Contract | Recorded synthetic Meta/Razorpay payloads with WireMock; adapter fakes; OpenAPI drift + oasdiff; generated TS client type-check against `web` | Provider adapters; API ↔ web contract | Every PR |
| AI evaluation | Fake provider (deterministic) in CI; live eval manual/scheduled with budget cap | Behaviour, grounding, escalation, injection, cross-tenant | CI (fake) + stage exit (live) |
| E2E | Playwright | Onboarding, inbox reply, takeover, KB upload, checkout (test mode) | Nightly + stage exit |
| Load / resilience | k6, fault injection (kill worker mid-task, Valkey down, DB failover) | Webhook burst, send throughput, job lag and recovery | Stage 11 |
| DAST | OWASP ZAP baseline | Staging | Stage 11 |
| Restore | Scripted restore to scratch DB + checks | Backups | Stage 11, then quarterly |

Test data: synthetic only, generated by factories. Pilot-tenant-like fixtures ("Juice bar", "Food court", "Preschool") use invented data and are not real business records.
