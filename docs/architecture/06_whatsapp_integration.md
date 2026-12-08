# 06 — Meta WhatsApp Cloud API and Embedded Signup Integration

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): webhook persistence uses the Spring Modulith event registry; rate limiting via Bucket4j + Valkey. Integration design otherwise unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): pre-tenant routing through `app.route_webhook_event()` (§2, §5); Embedded Signup completion and all Graph calls that use tenant tokens moved to the worker, with the authorisation code sealed so the api cannot open it (§3, §4, §7).

> **VERIFY:** Meta's onboarding programmes, endpoints, permissions, pricing and policies change often. Everything here reflects the architect's knowledge as of mid-2026. It **must be re-validated against developers.facebook.com documentation at the start of Stage 4**, and any change brought back for approval. No unofficial APIs are used anywhere (CONFIRMED).

## 1. Platform's role with Meta (decision D-08)

| Model | How it works | Implications |
|---|---|---|
| **Tech Provider (RECOMMENDED)** | Our Meta app onboards each tenant's own WABA via Embedded Signup. The tenant's business pays Meta directly (payment method on its WABA). | Lowest commercial and credit risk; no reselling of Meta charges; requires Meta business verification of **our** business, and app review for advanced access to `whatsapp_business_management` and `whatsapp_business_messaging` (VERIFY). |
| Solution Partner (BSP) | We extend a credit line and pay Meta, then re-bill tenants. | Partner application, credit risk, invoicing of Meta charges; better for later. |
| Manual / system-user tokens | Tenant pastes a token created in Meta Business Manager. | Fallback for pilots if app review is pending. Poor UX; error-prone; tokens handled by humans. Proposed only as an **admin-assisted pilot fallback**, with tokens entered on a server-side form and encrypted immediately. |

External prerequisites (owner action, no cost from Meta for the app itself): Meta Business Portfolio for the platform, business verification, a Meta developer app of type Business with the WhatsApp product, a **Facebook Login for Business configuration (`config_id`) for Embedded Signup**, privacy policy URL, app review submission, and a test WhatsApp number (Meta provides one test number).

## 2. Single app, multi-tenant webhook routing

- **One Meta app → one webhook callback URL**: `https://api.<domain>/webhooks/meta/whatsapp`. Each tenant's WABA is subscribed to our app (`POST /{waba_id}/subscribed_apps`), so all tenants' events arrive at one endpoint.
- Routing key: `entry[].changes[].value.metadata.phone_number_id`; account-level events (template status, quality, account updates) route on `entry[].id` (WABA ID). Routing is done in the worker by the restricted `webhook-route` task through `app.route_webhook_event()`, which splits a payload into **per-tenant route rows** so each tenant's handler sees only its own changes (04 §3.2, 09 §4.3).

## 3. Embedded Signup flow

```mermaid
sequenceDiagram
    autonumber
    participant O as Tenant Owner (browser)
    participant WEB as Dashboard
    participant FB as Meta Embedded Signup (FB JS SDK popup)
    participant API as api
    participant G as Graph API
    participant WK as worker
    O->>WEB: Click "Connect WhatsApp"
    WEB->>API: POST /whatsapp/signup-sessions (creates state nonce, 10 min)
    API-->>WEB: {state, appId, configId}
    WEB->>FB: FB.login({config_id, response_type:'code', override_default_response_type:true, extras:{sessionInfoVersion, ...}})
    O->>FB: Log in, choose/create business portfolio, WABA, phone number, verify OTP
    FB-->>WEB: window message WA_EMBEDDED_SIGNUP {waba_id, phone_number_id} (session info)
    FB-->>WEB: auth response {code} (short-lived)
    WEB->>API: POST /whatsapp/signup-sessions/{state}/complete {code, waba_id, phone_number_id}
    API->>API: validate state (tenant, user, expiry, single use); seal code with worker public key
    API->>API: TX: wa_signup_sessions.sealed_code, status=code_received; publish WhatsAppSignupCodeReceived
    API-->>WEB: 202 Accepted {signupSessionId}
    WK->>WK: wa-signup-complete (TenantTask): open sealed code with worker private key
    WK->>G: GET /oauth/access_token?client_id&client_secret&code  (server-side only)
    G-->>WK: business integration system user access token
    WK->>G: GET /debug_token or /{waba_id}?fields=... (verify token grants access to this WABA)
    WK->>WK: encrypt token (envelope), store wa_business_accounts + wa_phone_numbers + wa_credentials; erase sealed code
    WK->>G: POST /{waba_id}/subscribed_apps
    WK->>G: POST /{phone_number_id}/register {messaging_product:'whatsapp', pin} (if required)
    WK->>G: GET /{waba_id}/phone_numbers, /message_templates (initial sync)
    WK-->>WEB: status=connected (Valkey pub/sub → api SSE stream to the tenant)
    WEB->>API: GET /whatsapp/signup-sessions/{id} (or SSE) → connected (display number, verified name, quality, limits)
```

Security controls:

- `code` is exchanged **only server-side, in the worker**. The api seals it immediately with the worker's public key (`WA_SIGNUP_SEALING_PUBLIC_KEY`, an X25519/HPKE-style sealed box or RSA-OAEP + AES-GCM; library choice in Stage 4) and never logs or stores it in clear, so the api process can neither use nor reveal it later. The worker opens it with the private key it alone holds (04 §2.1) and erases it after the exchange. The code is short-lived (VERIFY lifetime), so `wa-signup-complete` uses immediate execution and a short retry window. The app secret never reaches the browser. The returned token is **never** returned to any client and never enters the api process.
- Session-info IDs sent by the browser are **untrusted**. The server confirms via Graph API that the new token actually has access to that `waba_id`/`phone_number_id` before saving.
- The CSRF `state` binds the flow to the tenant and user that started it. It is single use and expires after 10 minutes.
- If `phone_number_id` or `waba_id` is already linked to another tenant, the flow is refused and alerted (it would indicate a takeover attempt or a mis-connection).
- The 2-step verification PIN, if one is set during registration, is generated server-side, stored encrypted, and shown to the owner once.
- **Coexistence** (connecting a number already used on the WhatsApp Business app, keeping app use): Meta supports this through an Embedded Signup variant in some markets (VERIFY availability in India and feature limits). Decision D-07.

## 4. Token storage and lifecycle

- Envelope encryption: a per-record data key (AES-256-GCM) encrypts the token. The data key is wrapped by a KMS key (AWS KMS) or, on DigitalOcean, by a master key held in the secrets manager (D-14 impact). Stored as `token_ciphertext`, `token_dek_wrapped`, `kms_key_id`.
- Decrypted **only inside the worker process** memory, for the length of a provider call (revision 3). The api has no grant on the token-material function, no SELECT on the secret columns and no master key or KMS permission (04 §2.1–2.2), so a compromised api cannot obtain tokens. Therefore **every Graph API call that uses a tenant token runs in the worker**: signup completion, account sync, template submission and deletion, disconnect, media download and message sending. The corresponding API endpoints accept the request, record it and return `202 Accepted`; results arrive through SSE or a status endpoint (08). Never logged: the logger redacts `authorization` headers and `access_token` query params.
- Health check job (daily): validate token via `debug_token`. On invalid or expired token, mark the connection `needs_reauth`, notify the owner, and pause outbound sends.
- Rotation: re-run Embedded Signup or a refresh procedure. The old ciphertext is destroyed after 30 days.
- Revocation/disconnect: unsubscribe app from WABA, delete credentials, keep history read-only.

## 5. Webhook handling

| Step | Detail |
|---|---|
| Verification (GET) | `hub.mode=subscribe`, constant-time compare of `hub.verify_token` with the configured secret, echo `hub.challenge`. |
| Signature (POST) | Compute HMAC-SHA256 of the **raw request body** with the app secret; constant-time compare with `X-Hub-Signature-256`. Reject with 401 and count metric. The controller receives the raw body as `byte[]` and verifies it before any JSON parsing (Spring `@RequestBody byte[]`; `MessageDigest.isEqual` for comparison). Body limit 1 MB. |
| Persist then ACK | In one transaction: call `app.ingest_webhook_event()` (dedupe key = SHA-256 of `entry.id` + change field + message/status ID, or of the raw body if none) and, only if a new row was inserted, publish the ingress event `WebhookReceived(webhookEventId)` to the Spring Modulith event publication registry (transactional outbox, 09). Return **200 within < 500 ms**. Heavy work never happens inline, and the api never resolves the tenant: routing happens in the worker (04 §3.2). |
| Idempotency | `UNIQUE(provider, dedupe_key)` on webhook events. `UNIQUE(tenant_id, provider_message_id)` on messages. Status events are deduped on `(message_id, status)` and are monotonic (`read` never downgrades to `delivered`). Meta can re-deliver for an extended period after failures (VERIFY duration), so dedupe records are kept ≥ 30 days. |
| Ordering | Webhooks can arrive out of order. Messages are ordered by Meta `timestamp`, and statuses are applied via a state precedence rule. |
| Replay protection | Signature + dedupe. Events with timestamps older than 7 days are stored but not acted on (no AI reply to stale messages). |
| Unknown tenant | The unresolved changes are marked `unroutable` on the event (other tenants' changes in the same payload are still routed); alert raised. |
| Failure | Processing jobs retry with exponential backoff (max 8). Then dead-letter with visibility in the ops dashboard and a safe manual replay. |

Event types handled (MVP): `messages` (text, image, audio, video, document, sticker, location, contacts, interactive replies, button, reaction, unsupported), `statuses` (sent/delivered/read/failed with error codes and pricing info), `message_template_status_update`, `phone_number_quality_update`, `account_update`, `account_review_update`. Others are stored and ignored.

## 6. Outbound messaging

- Endpoint: `POST https://graph.facebook.com/{version}/{phone_number_id}/messages`. The Graph API version is pinned in config (e.g. `v2X.0`; VERIFY the current version at Stage 4).
- Types (MVP): text, image/document/audio/video (by uploaded media ID or by URL from our presigned GET), template (with parameters), interactive buttons/lists, reactions, mark-as-read.
- **Pre-send policy gate** (single function used by AI, staff replies and workflows):
  1. Tenant active, WhatsApp connection healthy, plan quota available.
  2. Customer not blocked and not opted out (for the relevant purpose).
  3. **Customer-service window:** if the last inbound message was within 24 h, free-form messages are allowed. Otherwise **only an approved template** is allowed, and only with a valid opt-in for its category (marketing requires marketing consent).
  4. Conversation ownership rule (AI may not send if owner ≠ AI).
  5. Per-number throughput and per-customer rate limits.
- Idempotency: every outbound message row has `idempotency_key` (e.g. `ai:{ai_run_id}`, `wf:{step_execution_id}`, `ui:{client-generated uuid}`). The send job checks whether `provider_message_id` is already set before calling Meta. On an ambiguous timeout the job **does not blindly retry**: it marks the message `unknown` and reconciles when the status webhook arrives. Any retry is logged.
- Rate limiting: Meta enforces per-number throughput (default tens of messages/second — VERIFY) and messaging-limit tiers for business-initiated conversations. A Bucket4j token bucket in Valkey per `phone_number_id` sits in front of the send worker. 429 responses and throttling error codes are retried with backoff.
- Media: inbound media is downloaded by `media.download` job (GET media URL with token, URL is short-lived — VERIFY), size-checked, scanned, stored under the tenant prefix. Fetches are allowed **only** to Meta CDN hosts returned by the Graph API (SSRF guard).

## 7. Templates

- CRUD in-app: create (name, language, category, components); the api stores the draft and returns `202`; the worker task `wa-template-submit` submits via `POST /{waba_id}/message_templates`; status via webhook plus periodic sync.
- Workflow and staff UI can only use templates with `APPROVED` status. Template variables are validated before sending.
- Industry templates may include suggested message templates that each tenant must submit under its own WABA.

## 8. Pricing awareness (for FR-09 "provider charges visible")

Meta moved WhatsApp Business pricing to **per-message pricing** by template category (marketing, utility, authentication), with service replies inside the customer-service window not charged and utility templates inside an open window free (VERIFY current rules and INR rates for India). The platform records Meta's `pricing` object from status webhooks into `message_status_events.pricing`, and shows **estimated** Meta charges per tenant using a configurable rate table. Under the Tech Provider model Meta bills the tenant directly.

## 9. Quality and compliance safeguards

- Display the number's quality rating and messaging tier in the dashboard. Alert the owner on a drop.
- Auto-pause marketing workflows if quality falls to Low (configurable).
- Opt-out keywords (multilingual, tenant-editable) revoke marketing consent and send a confirmation.
- No bulk unsolicited messaging features (CONFIRMED out of scope).

## 10. Testing approach

- Contract tests using **recorded, synthetic** webhook payloads (no real customer data), covering every handled type, duplicates and out-of-order statuses.
- Signature tests: valid, invalid, missing, body-modified, oversized.
- A `MetaCloudApiAdapter` interface with a fake implementation for unit and integration tests. Sandbox tests against Meta's test number run only when credentials are present in a local/test env (never in CI by default).
- Stage 4 exit: two synthetic tenants, each with its own test number (Meta allows a limited number of test numbers per app — VERIFY; may require a second app or real numbers), exchange messages without leakage.
