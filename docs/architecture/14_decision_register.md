# 14 — Decision Register (owner approval required)

Stage 0 deliverable · Status: **All decisions PENDING owner approval.** Nothing below is in effect until approved. Approved decisions become ADRs in `docs/decisions/` at the start of Stage 1.

Legend: **Blocks** = earliest stage that cannot start without the decision.

| ID | Decision | Options | Recommendation | Blocks | Status |
|---|---|---|---|---|---|
| **D-01** | Backend framework | Option A: NestJS · Option B: Spring Boot | **PROPOSED (revised 8 Dec 2026): Option B — Spring Boot 4.x on Java 25/21 LTS, with Next.js + TypeScript dashboard.** Weighted score B 85.1 vs A 77.2; technical-only B 84.6 vs A 80.2. Supersedes the earlier NestJS recommendation in 02 §5. Full evaluation: [15_backend_framework_comparison.md](15_backend_framework_comparison.md). If approved, D-04 and D-13 are restated for Java (Flyway, Spring Modulith, db-scheduler + Modulith event registry instead of BullMQ + custom outbox). | Stage 1 | **PROPOSED — not approved** |
| **D-02** | Market & currency | India-only, INR, GST · multi-country | **India-first, INR, GST invoices; Asia/Kolkata default; extensible currency fields** | Stage 3 (tz), 9 | Pending |
| **D-03** | Plan quotas, trial, overage, provider-charge pass-through, file/storage limits | — | Propose starting values for owner edit, e.g. Starter: 2 seats, 1 number, 1,000 AI replies, 50 MB KB; Growth: 5 seats, 3,000 AI replies, 200 MB, workflows; Pro: 15 seats, 10,000 AI replies, 1 GB. 14-day trial, no card. Hard stop on AI at quota (route to human), no overage billing in MVP. Meta charges paid directly by tenant. 10 MB per file. | Stage 9 (placeholders before) | Pending |
| **D-04** | Core engineering stack bundle | — | **Drizzle + SQL migrations; BullMQ/Redis + outbox; SSE; Zod; pnpm + Turborepo; Vitest + Testcontainers + Playwright; pino + OpenTelemetry; Next.js App Router proxying to API** — 02 §6 | Stage 1 | Pending |
| **D-05** | Authentication approach | Built-in · Auth0/Clerk/Cognito · Keycloak | **Built-in (argon2id, opaque sessions, TOTP MFA mandatory for Super Admin)**; sub-decisions: CAPTCHA provider (Turnstile), breached-password check (k-anonymity API) | Stage 2 | Pending |
| **D-05b** | Multi-tenant user membership | One user → many tenants · one tenant per user | **Many, with explicit tenant switch** | Stage 2 | Pending |
| **D-06** | Role permissions (Manager scope; optional `platform_support` role) | — | Matrix in 05 §2.2: Manager **cannot** manage AI config, knowledge, members, billing, exports; agent sees assigned + unassigned queue | Stage 2 | Pending |
| **D-07** | WhatsApp numbers for pilots | New numbers · migrate existing from WhatsApp Business app · coexistence onboarding | **Pilot with new/test numbers first; evaluate coexistence in Stage 4** (VERIFY availability) | Stage 4 | Pending |
| **D-08** | Meta partnership model | Tech Provider · Solution Partner · manual tokens only | **Tech Provider + Embedded Signup; admin-assisted manual-token fallback for pilots only** | Stage 4 | Pending |
| **D-09** | Support access policy | Owner approval always · optional per tenant · never | **Reason + 60-min read-only session; tenant can require owner approval; visible in tenant audit log; admin IP allow-list if feasible** | Stage 3 | Pending |
| **D-10** | AI provider & data handling | Models, ZDR application, prompt logging | **OpenAI behind abstraction; small model for classification, mid-tier for replies (IDs chosen in Stage 5 after VERIFY); no prompt/completion storage by default; apply for ZDR if eligible; monthly spend cap + alerts** | Stage 5 | Pending |
| **D-11** | Data retention & deletion | — | Messages/conversations/customers/leads: 24 months after last activity (tenant may shorten); webhook payloads 30 d; ai_runs 12 m; audit 12 m online + 3 y archive; financial records 8 y (VERIFY); cancelled tenant: 30 d read-only → archive → purge after 90 d; doc deletion ≤ 24 h | Stage 2 (schema), 11 (jobs) | Pending — **needs legal input** |
| **D-12** | Razorpay model | Orders per period · Subscriptions (auto-debit) | **Orders per period for MVP** (13 §2.1) | Stage 9 | Pending |
| **D-13** | Queue technology | BullMQ/Redis · pg-boss · SQS | **BullMQ + Postgres outbox** | Stage 1 | Pending |
| **D-14** | Hosting provider & region | DigitalOcean BLR1 · AWS ap-south-1/2 | **DigitalOcean BLR1 for pilot/MVP** (cost, simplicity), portable design; AWS if managed KMS is required — 11 §2 | Staging (Stage 4) | Pending — **cost decision** |
| **D-15** | Availability, backup, DR | — | 99.5 %; HA DB at production launch (single node in pilot); PITR ≥ 7 d; nightly logical backup to separate region; RPO ≤ 5 min / RTO ≤ 4 h; quarterly restore drill | Stage 11 (pilot earlier) | Pending |
| **D-16** | Malware scanning of uploads | ClamAV container · commercial API · none | **ClamAV in worker** (no licence cost; compute only) | Stage 6 | Pending |
| **D-17** | Product/menu catalogue | KB + Quick Facts · structured catalogue in MVP | **KB + Quick Facts in MVP**; structured catalogue post-MVP | Stage 6 | Pending — **scope** |
| **D-18** | KB formats & OCR | — | PDF (text), DOCX, XLSX, TXT, MD, CSV; **no OCR in MVP** | Stage 6 | Pending — **scope** |
| **D-19** | Repo visibility & code scanning | Private + GitHub Advanced Security (paid) · private + free tools · public | **Private repo; free tooling (gitleaks, Dependabot, ESLint security rules, Semgrep CE)**; revisit GHAS later | Stage 1 | Pending — **cost** |
| **D-20** | Repository structure | — | As in 02 §7; keep existing doc file names | Stage 1 | Pending |
| **D-21** | Scope additions from gap analysis | G-01 consents, G-02 appointments, G-03 Quick Facts, G-05 email/in-app notifications, G-07 in-app templates, G-14 identity model, G-16 rate limits | **Accept all as MVP** (small, risk-reducing) | Stages 4–8 | Pending — **scope change, BRD §17** |
| **D-22** | Deferred items | Voice transcription, image understanding, broadcasts, visual workflow builder, custom roles, SSO, native apps, WhatsApp staff alerts, catalogue, OCR | **Defer all post-MVP** | — | Pending |
| **D-23** | Latency & SLO targets | — | Webhook ACK p95 < 500 ms; AI reply p95 < 12 s; inbox realtime p95 < 2 s | Stage 4/5 tests | Pending |
| **D-24** | Language behaviour | Native script only · also romanised/code-mixed | **Support romanised and code-mixed input; reply in customer's style; dashboard English-only** | Stage 5 | Pending |
| **D-25** | Staff conversation visibility default | assigned only · assigned + unassigned queue · all | **Assigned + unassigned queue (tenant-configurable)** | Stage 7 | Pending |
| **D-26** | Commit policy for Stage 0 docs | Commit to `main` · feature branch + PR · leave uncommitted | **Branch `stage-0/architecture` + PR for review** | — | Pending |

## External / legal items (not Claude decisions; tracked)

| ID | Item | Owner |
|---|---|---|
| X-01 | Meta business verification, Tech Provider onboarding, app review | Product owner |
| X-02 | Legal review: privacy notice, terms, DPA, consent text, children's data, cross-border AI processing, record retention | Product owner + counsel |
| X-03 | GST registration and invoice format | Product owner + accountant |
| X-04 | Pricing validation with pilot customers | Product owner |
| X-05 | Independent security review before paying customers | Product owner (cost approval) |
