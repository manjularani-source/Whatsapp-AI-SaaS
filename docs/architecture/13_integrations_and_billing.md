# 13 — Integration Dependency Checklist and Billing Design

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): secret names and billing implementation notes for Spring Boot; ClamAV and Valkey added. Integration requirements unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): per-process configuration (api vs worker database credentials, worker-only token keys).

## 1. Integration dependency checklist

Owner actions are external and may involve verification, contracts or costs. **No account will be created and no key requested by Claude.** Secrets are entered by the owner into the environment/secret store, never into chat, git or tickets.

| # | Integration | Owner action required | Needed by | Secrets (names only) | Notes |
|---|---|---|---|---|---|
| 1 | **Meta** | Business Portfolio for the platform; business verification; developer app (Business type) + WhatsApp product; Facebook Login for Business configuration for Embedded Signup; Tech Provider onboarding; app review for advanced permissions; privacy policy + terms URLs; test number(s) | Stage 4 (start during Stage 1) | `META_APP_ID`, `META_APP_SECRET`, `META_WEBHOOK_VERIFY_TOKEN`, `META_ES_CONFIG_ID`, `META_GRAPH_VERSION` | Approvals not guaranteed (R-01) |
| 2 | **OpenAI** | Organisation + project, billing, usage limits/alerts, data controls review (ZDR optional) | Stage 5 | `OPENAI_API_KEY` (project-scoped), `OPENAI_PROJECT_ID` | Separate from Claude subscription (playbook §10) |
| 3 | **Razorpay** | Merchant account (test mode first), KYC, webhook configuration, recurring-payments enablement if D-12 = Subscriptions | Stage 9 | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Live mode only with approval |
| 4 | **Email** | Provider account; domain SPF/DKIM/DMARC | Stage 2 (local uses Mailpit) | `EMAIL_API_KEY`, `EMAIL_FROM` | |
| 5 | **Object storage** | Bucket per environment, private, versioning, lifecycle | Staging (local uses an S3 emulator, D-28) | `S3_ENDPOINT`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET` | |
| 6 | **Monitoring** | Sentry/Grafana accounts; scrubbing rules | Staging | `SENTRY_DSN`, `OTEL_EXPORTER_*` | |
| 6b | **ClamAV** | None (open source, self-hosted container); signature updates via freshclam (outbound to ClamAV mirrors) | Stage 1 (local), Stage 6 (functional) | — | GPL-2.0 separate process, not linked |
| 7 | **CAPTCHA** | Turnstile/hCaptcha site | Stage 2 | `CAPTCHA_SECRET` | Free tiers |
| 8 | **Hosting** | Account per D-14, billing alerts | Staging | Cloud credentials via OIDC from GitHub Actions | Approval before any resource |
| 9 | **Domain/DNS** | Domain, DNS provider | Staging | — | |
| 10 | **GitHub** | Branch protection, required reviews, secret scanning + push protection, environments with required approval for production | Stage 1 | — | |
| 11 | **Legal** | Counsel for privacy notice, terms, DPA, consent wording, children's data, GST invoicing | Before real data | — | |

Platform-internal configuration (names only; bound via Spring `@ConfigurationProperties`, values from the environment/secret store; which process receives each one is fixed in [04 §2.1](04_tenant_isolation_rls.md) and enforced by a startup credential guard): `TOKEN_ENCRYPTION_MASTER_KEY` (or `KMS_KEY_ID` on AWS) — **worker only**; `WA_SIGNUP_SEALING_PUBLIC_KEY` — api only; `WA_SIGNUP_SEALING_PRIVATE_KEY` — **worker only**; `DB_RUNTIME_URL` / `DB_RUNTIME_USERNAME` / `DB_RUNTIME_PASSWORD` (`app_runtime`) — **api only**; `DB_WORKER_URL` / `DB_WORKER_USERNAME` / `DB_WORKER_PASSWORD` (`app_worker`) — **worker only**; `DB_PLATFORM_URL` / `DB_PLATFORM_USERNAME` / `DB_PLATFORM_PASSWORD` — api only; `DB_MIGRATOR_URL` / `DB_MIGRATOR_USERNAME` / `DB_MIGRATOR_PASSWORD` (**CI/CD migrate job only, never given to the running app**); `VALKEY_URL`; `CLAMAV_HOST` / `CLAMAV_PORT`; `S3_*` above. No session-signing secret is needed: sessions are random tokens stored hashed (05 §1.1).

## 2. Billing design (FR-09)

### 2.1 Razorpay integration model (decision D-12)

| Option | How | Pros | Cons |
|---|---|---|---|
| **A. Orders per billing period (RECOMMENDED for MVP)** | Server creates an Order for the plan amount (`POST /v1/orders`); Checkout collects payment; signature verified server-side; `payment.captured` / `order.paid` webhook is the source of truth; renewal reminders + payment link each period | Simple, supports UPI/cards/netbanking, no mandate complexity, matches BRD wording "server-side order creation" | Manual renewal each period (higher churn risk); annual plans reduce friction |
| B. Razorpay Subscriptions (auto-debit) | Plans + Subscriptions API; e-mandate / UPI Autopay / card mandates | Automatic renewal | RBI e-mandate rules (pre-debit notification, additional factor authentication above limits — VERIFY), more webhook states, mandate failures |

Plan: start with A. Add B in a later stage once pricing is stable.

### 2.2 Subscription state machine

```mermaid
stateDiagram-v2
    [*] --> trialing: tenant created
    trialing --> active: payment verified
    trialing --> expired: trial ended, no payment
    active --> past_due: period ended, unpaid
    past_due --> active: payment verified
    past_due --> grace: after N days reminders
    grace --> active: payment verified
    grace --> suspended: grace ended
    suspended --> active: payment verified
    active --> cancelled: cancel at period end
    cancelled --> archived: retention elapsed
    expired --> active: payment verified
```

- Effects: `past_due` → banner and emails. `grace` → AI and workflows continue, new staff invites blocked. `suspended` → AI, workflows and outbound sends stop, inbox read-only, owners can pay and export. Tenant status mirrors subscription status per BRD FR-02.
- Upgrades take effect immediately, with the prorated difference charged as an order. Downgrades take effect at period end and must fit the new limits (otherwise the user is prompted to reduce seats, numbers or storage).

### 2.3 Payment verification

1. `POST /billing/checkout`: server computes amount from the **plan table** (never from the client), creates order, stores `payments(status='created')`.
2. Client completes Checkout and posts `{razorpay_order_id, razorpay_payment_id, razorpay_signature}`. The server verifies HMAC-SHA256(`order_id|payment_id`, key_secret) and marks the payment `verified_client`. **This does not activate the subscription on its own** unless the server also fetches the payment from the Razorpay API and confirms `captured` with a matching amount and currency.
3. Webhook `payment.captured` / `order.paid` with a valid `X-Razorpay-Signature` and a deduped event ID is authoritative. It transitions the subscription, issues the invoice and writes the audit log.
4. A daily reconciliation job compares local payments with the Razorpay API for the last 7 days.

### 2.3a Implementation notes (Spring Boot)

- `RazorpayClient` adapter in module `billing` wraps the official `razorpay-java` SDK (or plain `RestClient` calls if the SDK lags; VERIFY licence and maintenance), with Resilience4j timeouts.
- Signature checks use `javax.crypto.Mac` (`HmacSHA256`) and **constant-time comparison** (`MessageDigest.isEqual`). The webhook controller reads the **raw body bytes** before any JSON parsing.
- The webhook controller calls `app.ingest_payment_webhook()` (provider `razorpay`, dedupe on the event ID header — VERIFY header name) and, if the row is new, publishes the ingress event `PaymentWebhookReceived` in the same transaction. The restricted pre-tenant task `payment-route` resolves the tenant from the server-created order/subscription ID via `app.route_payment_webhook()` (04 §3.2); processing then runs in the tenant task `billing-webhook` (09 §3), and reconciliation in the daily `billing-reconcile` task.
- Amounts are `long` paise; plan prices come only from `plans`/`plan_limits`.
- The subscription state machine is plain domain code with explicit transition methods and tests for every edge in §2.2. Spring Statemachine is not needed.

### 2.4 Metering and quotas

| Metric | Source event | Enforced where |
|---|---|---|
| `ai_replies` | ai_runs with outcome replied | `ai.respond` before generation; on exhaustion → AI paused, conversations route to humans, owner notified |
| `conversations_started` | new conversation | soft limit (warn); hard limit per D-03 |
| `outbound_messages` / `template_messages` | messages out | pre-send gate |
| `seats` | active memberships | invitation acceptance |
| `whatsapp_numbers` | connected numbers | Embedded Signup completion |
| `storage_bytes` | document versions + media | upload creation |
| `workflows_active` | workflow publish | publish |

Quotas are values in `plan_limits`. The concrete numbers for Starter/Growth/Business Pro are **owner decision D-03**. Placeholders are used until then.
