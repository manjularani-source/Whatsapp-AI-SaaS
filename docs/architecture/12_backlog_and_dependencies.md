# 12 — Implementation Backlog, Dependency Plan and Test Strategy

Stage 0 deliverable · Status: **Draft for owner review** · Priority: **P0** = MVP must-have, **P1** = MVP should-have, **P2** = post-MVP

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

### Stage 1 — Foundation
| ID | Item | P | Depends |
|---|---|---|---|
| F-01 | Monorepo (pnpm + Turborepo), apps/web, apps/api, apps/worker, packages/* skeleton | P0 | D-01, D-04 |
| F-02 | TS strict config, ESLint (incl. module-boundary and "no raw db pool" rules), Prettier | P0 | F-01 |
| F-03 | Docker Compose: Postgres+pgvector, Redis, MinIO, Mailpit | P0 | F-01 |
| F-04 | Drizzle + SQL migration runner; `app_migrator` / `app_runtime` roles; baseline migration | P0 | F-03 |
| F-05 | Config validation (Zod), `.env.example` placeholders only | P0 | F-01 |
| F-06 | pino logging + redaction + correlation IDs; problem+json error filter | P0 | F-01 |
| F-07 | Health endpoints (live/ready) | P0 | F-04 |
| F-08 | Outbox table + relay + BullMQ wiring + sample job | P0 | F-04 |
| F-09 | Vitest + Testcontainers setup; baseline tests | P0 | F-04 |
| F-10 | GitHub Actions CI: install, lint, typecheck, test, build, gitleaks, audit | P0 | F-09 |
| F-11 | README local setup; PROJECT_STATUS update | P0 | all |

### Stage 2 — Auth, RBAC, tenancy, RLS
| ID | Item | P |
|---|---|---|
| A-01 | users, sessions, email verification, password reset (argon2id, hashed tokens) | P0 |
| A-02 | Login/logout, session cookie, CSRF, rate limiting, lockout | P0 |
| A-03 | TOTP MFA (mandatory for platform admins) | P0 |
| A-04 | tenants, memberships, roles, permissions seed; `create_tenant_with_owner()` | P0 |
| A-05 | `withTenant` DB context, RLS helper functions, policies on all tenant tables, catalogue test | P0 |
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
| W-02 | Webhook endpoint: verify, HMAC, persist+outbox, dedupe | P0 |
| W-03 | Tenant routing function; unroutable handling | P0 |
| W-04 | Inbound normalisation → customers, identities, conversations, messages | P0 |
| W-05 | Embedded Signup flow + token envelope encryption | P0 (manual-token fallback P1, D-08) |
| W-06 | Outbound send job + pre-send policy gate + idempotency + rate limiting | P0 |
| W-07 | Status webhooks, monotonic status | P0 |
| W-08 | Media download/upload, scanning hook | P1 |
| W-09 | Templates CRUD/submit/sync | P0 |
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
| Static | tsc strict, ESLint, boundary rules, gitleaks | All code | Every PR |
| Unit | Vitest | Domain logic, policy gate, state machines, prompt builder, parsers | Every PR; coverage ≥ 80 % on domain packages |
| Integration | Vitest + Testcontainers (Postgres+pgvector, Redis, MinIO) | Repositories under RLS as `app_runtime`, jobs, outbox, webhooks with recorded payloads | Every PR |
| Security (tenant isolation) | Dedicated suite + catalogue checks + canaries | 04 §11 matrix | Every PR from Stage 2; failures block merge |
| Contract | Recorded synthetic Meta/Razorpay payloads; adapter fakes | Provider adapters | Every PR |
| AI evaluation | Fake provider (deterministic) in CI; live eval manual/scheduled with budget cap | Behaviour, grounding, escalation, injection, cross-tenant | CI (fake) + stage exit (live) |
| E2E | Playwright | Onboarding, inbox reply, takeover, KB upload, checkout (test mode) | Nightly + stage exit |
| Load / resilience | k6, fault injection (kill worker, Redis down) | Webhook burst, send throughput, queue recovery | Stage 11 |
| DAST | OWASP ZAP baseline | Staging | Stage 11 |
| Restore | Scripted restore to scratch DB + checks | Backups | Stage 11, then quarterly |

Test data: synthetic only, generated by factories. Pilot-tenant-like fixtures ("Juice bar", "Food court", "Preschool") use invented data and are not real business records.
