# 01 — Requirements Analysis

Stage 0 deliverable · Status: **Draft for owner review** · Source: BRD v1.1, Playbook v1.1 (both dated 8 Dec 2026)

Labels used throughout the architecture pack:

| Label | Meaning |
|---|---|
| **CONFIRMED** | Stated in the approved BRD or playbook. |
| **ASSUMPTION** | Not stated; adopted so design can proceed. Owner may overturn. |
| **RECOMMENDATION** | Architect's proposal. Not in effect until the owner approves it. |
| **VERIFY** | External fact (Meta, OpenAI, Razorpay, law, prices) that must be re-checked against current official sources before the stage that depends on it. |

---

## 1. Requirements traceability

| ID | Requirement area | Key obligations (CONFIRMED) | Owning module | Stage |
|---|---|---|---|---|
| FR-01 | Registration & auth | Register, sign in/out, reset password; secure hashing or trusted IdP; expiring, revocable sessions; tenant created/joined only through authorized flow | `identity` | 2 |
| FR-02 | Tenant management | Unique tenant ID; statuses trial/active/suspended/cancelled/archived; every tenant-owned record carries tenant ID; backend + DB enforcement; auditable lifecycle | `tenancy` | 2–3 |
| FR-03 | WhatsApp | Official Cloud API; Embedded Signup; encrypted tokens never sent to browser/logs; webhook verification, retries, idempotency; text + supported media; templates; status tracking; opt-in/template/service-window/quality policy; AI pause/takeover/return | `whatsapp`, `messaging` | 4 |
| FR-04 | AI assistant | Per-tenant name/tone/language/instructions/prohibited actions/escalation; EN/TE/HI, extensible; bounded context; intent + field extraction; no invented facts; escalation; auditable model/config version/usage | `assistant` | 5 |
| FR-05 | Knowledge base & RAG | PDF/DOCX/XLSX/text uploads with limits; extract/normalize/chunk/embed; ownership/version/state metadata; tenant + collection-scoped retrieval; reprocess and delete incl. derived chunks; visible errors; grounded answers | `knowledge` | 6 |
| FR-06 | Inbox & handover | List with customer/channel/status/assignee/activity; search/filter/assign/notes/tags/status; manual reply under WhatsApp rules; AI vs human owner visible; no AI replies after takeover; audit history | `inbox` | 7 |
| FR-07 | Customers & leads | Profiles from permitted WhatsApp data; configurable lead fields incl. consent; stages, owner, notes, follow-up; tenant-scoped dedupe; audited exports by authorized users only | `crm` | 7 |
| FR-08 | Workflows | Event + scheduled triggers; conditions, actions, delays, retries, logs, cancellation; 4 initial templates; tenant/plan/consent/WhatsApp rules; idempotency; execution view | `workflows` | 8 |
| FR-09 | Billing | Configurable plans, trials, monthly/annual; Razorpay server-side + verified webhooks; never trust client payment status; usage limits; upgrade/downgrade/cancel/failed payment/grace; provider charges visible separately | `billing`, `metering` | 9 |
| FR-10 | Analytics | Tenant counts/trends; usage vs limits; Super Admin platform metrics without leakage; defined formulas/time zones; authorized exports | `analytics` | 10 |
| FR-11 | Admin & support | Tenant status/plans/config; justified + audited support access; ops dashboards (webhooks, queues, AI, payments); feature flags | `platform-admin` | 3, 11 |
| NFR | Security & privacy | Multi-layer isolation; cross-tenant tests across reads/writes/exports/search/vectors/jobs/files/analytics; deny by default; TLS; managed secrets or envelope encryption; no secrets/PII in logs; upload validation; webhook signatures + replay protection; rate limits; audit logs; retention/backup/restore; Indian privacy law; 99.5 % availability planning target; async AI | cross-cutting | 1–11 |

MVP acceptance criteria (BRD §14) are traced to backlog items in [12_backlog_and_dependencies.md](12_backlog_and_dependencies.md).

---

## 2. Gaps: requirements that are missing

These are things the platform will need that the BRD does not specify. Each has a proposed default.

| ID | Gap | Why it matters | Proposed default (RECOMMENDATION) |
|---|---|---|---|
| G-01 | **No consent / opt-in entity.** FR-03, FR-07 and FR-08 require consent enforcement, but §8 has no consent model. | Template and marketing sends require recorded opt-in; opt-out must be honoured. | Add `customer_consents` (channel, purpose = service/utility/marketing, status, source, evidence, timestamps). Recognise opt-out keywords (STOP, configurable per language). |
| G-02 | **No appointment / booking / event entity.** The "appointment reminder" workflow and preschool "visit / event registration" need something to remind about. | A reminder workflow has nothing to schedule against. | MVP: `appointments` (customer, starts_at, type, status, notes) created manually or via lead capture. No external calendar sync. |
| G-03 | **No product / menu / price structure.** Pilots ask about menus, prices and availability; FR-04 forbids invented prices. Availability ("is X available today?") changes daily. | Documents go stale quickly; grounded answers then become wrong. | MVP: knowledge documents plus editable **Quick Facts** (short tenant-maintained Q&A/fact entries, embedded like chunks, with an "active" toggle). Structured catalog deferred (decision D-17). |
| G-04 | **Business hours / after-hours behaviour** is mentioned in onboarding but not in AI or handover rules. | Escalating at 11 pm to an empty inbox frustrates customers. | Tenant business hours + timezone; after-hours escalation message configurable; handover queued until open. |
| G-05 | **Staff notifications channel** is unspecified. | Staff must learn about escalations. | MVP: in-app real-time + email. WhatsApp alerts to staff numbers deferred (they need templates and consent). |
| G-06 | **Inbound media handling for AI** (voice notes, images, documents, location). | Customers in India send many voice notes. | MVP: store and display in inbox; AI sends a configurable "please type / staff will review" reply and may escalate. Transcription and vision deferred. |
| G-07 | **Template management scope.** Create/submit templates in-app, or only sync templates made in Meta tools? | Affects UI and Meta permissions scope. | MVP: in-app create and submit via API, plus sync of status. |
| G-08 | **Number of WhatsApp numbers and assistants per tenant.** | Affects schema and plan limits. | Schema supports N numbers and N assistant configs per tenant; plans limit to 1 number in MVP. |
| G-09 | **Tenant offboarding / data export / deletion after cancellation.** | Privacy law and trust. | Cancelled → read-only for 30 days → archived; export available; purge after retention period (D-11). |
| G-10 | **Email verification and anti-abuse at registration.** | Self-service signup invites spam tenants that could abuse WhatsApp. | Email verification required; WhatsApp connection only after verification; Super Admin can suspend. |
| G-11 | **Dashboard UI language.** BRD covers AI languages only. | Translation effort. | Dashboard English-only in MVP; i18n-ready string catalog. |
| G-12 | **Latency targets** are required but not defined. | Needed for tests and alerts. | Webhook ACK p95 < 500 ms; AI reply sent p95 < 12 s after inbound; inbox real-time update p95 < 2 s. |
| G-13 | **Audit log retention and immutability.** | Audit is useless if editable. | Append-only table (no UPDATE/DELETE grants), 1-year online retention (D-11). |
| G-14 | **Customer identity key.** Meta has announced WhatsApp usernames and business-scoped user IDs (VERIFY). | A schema keyed only on phone number could break. | `customer_channel_identities` keyed on provider user ID, with phone number optional. |
| G-15 | **Coexistence with the WhatsApp Business app.** Pilots very likely already run their number on the WhatsApp Business app. | Moving a number to Cloud API may end app usage unless Meta's coexistence onboarding is used (VERIFY). | Decision D-07; test with a fresh number first. |
| G-16 | **Rate limits / abuse per end customer** ("denial of wallet"). | One customer spamming 1,000 messages could burn the tenant's AI quota. | Per-customer AI rate limit (e.g. 20 AI replies / 10 min) plus tenant daily AI cap. |
| G-17 | **Support ticket flow** (FR-11 lists support cases, entity only). | Scope unclear. | MVP: simple tenant → platform support tickets with status and comments. |
| G-18 | **Browser support and accessibility.** | Quality bar. | Last 2 versions of evergreen browsers; WCAG 2.1 AA as a target for core screens. |
| G-19 | **Children's data** (ExtraMile). Preschool enquiries contain children's names and ages. | Indian DPDP law treats children's data specially (VERIFY with counsel). | Treat as sensitive: minimal fields, no AI profiling of child data, flagged in data dictionary, legal review before pilot. |
| G-20 | **Backup / DR targets.** | Required for Stage 11. | RPO ≤ 24 h (≤ 5 min with PITR), RTO ≤ 4 h. D-15. |

## 3. Ambiguities

| ID | Statement in BRD | Ambiguity | Proposed interpretation |
|---|---|---|---|
| A-01 | "Registration creates or joins a tenant only through an authorized flow" | Can one user belong to several tenants? (Playbook checklist asks this too.) | Yes: one global user identity, many memberships, explicit active-tenant switch (D-05). |
| A-02 | "Staff … view assigned or permitted conversations" | What does "permitted" mean? | Per-tenant setting: `staff_visibility = assigned_only \| team_unassigned \| all`. Default `assigned_only` + unassigned queue. |
| A-03 | "Business Manager: manage permitted conversations…workflows" | Can a Manager change AI configuration, knowledge, billing or users? | No AI config/knowledge/billing/WhatsApp connection. May manage staff assignments, not invite users (D-06). |
| A-04 | "Order-intent capture" | Actual ordering/payment, or a lead? | A lead of type "order intent" with captured items as free text. No cart, no payment. |
| A-05 | "Integrate Razorpay using server-side order creation" + "monthly/annual billing" | Razorpay **Subscriptions** (auto-debit mandates) or one-off **Orders** per period? | D-12. Recommend Orders + payment links per period for MVP; Subscriptions later. |
| A-06 | "Keep WhatsApp provider charges … separately visible" | Does the platform pay Meta and re-bill, or does each tenant pay Meta? | Tenant pays Meta directly via its own WABA payment method (Tech Provider model); platform shows estimates (D-08). |
| A-07 | "Bulk unsolicited messaging" is out of scope | Are consented broadcast campaigns in scope? | Out of MVP. Only workflow-triggered, consented, per-customer template sends. |
| A-08 | "Support English, Telugu and Hindi" | Native script only, or also romanised (Tenglish/Hinglish), and code-mixing? | Detect and reply in the customer's script/style; romanised input supported; evaluation set includes code-mixed messages. |
| A-09 | "Maintain bounded conversation context" | How many turns? | Last 12 messages or ~3k tokens, plus rolling summary for long threads. |
| A-10 | "Escalate low-confidence … requests" | How is confidence measured? | Model self-report plus retrieval-similarity threshold plus rule checks; thresholds per tenant (see 07). |
| A-11 | "Industry templates may preconfigure…" | Who authors industry templates? | Super Admin-managed, versioned **platform** data; copied into a tenant at onboarding (copy, not link). |
| A-12 | "Super Admin … support access to tenant content must be limited" | Is tenant owner consent needed? | Time-boxed, reason-required, read-only "support session", visible to the tenant in its audit log; owner consent optional per tenant (D-09). |
| A-13 | "Feature flags … where practical" | Build or buy? | Simple DB-backed flags (global/plan/tenant scope). No external vendor. |
| A-14 | Hosting "AWS or DigitalOcean" | Region? | India region for latency and data-locality optics (D-14). |

## 4. Assumptions adopted for design

| ID | Assumption |
|---|---|
| AS-01 | India-first launch, INR billing, GST applicable, default timezone Asia/Kolkata, `+91` default country code (D-02). |
| AS-02 | Each tenant brings its own Meta Business Portfolio and number via Embedded Signup; the platform operates as a Meta **Tech Provider** (D-08). |
| AS-03 | MVP scale target: ≤ 200 tenants, ≤ 50k inbound messages/day platform-wide, ≤ 2k documents total, ≤ 50 concurrent dashboard users. |
| AS-04 | Pilot tenants use synthetic data until legal review completes; no real customer data in dev/test. |
| AS-05 | OpenAI is the initial runtime AI provider (CONFIRMED) behind an abstraction allowing Anthropic or others later. |
| AS-06 | One product team, one repository (monorepo), GitHub Actions for CI. |
| AS-07 | Dashboard is web only, responsive for mobile browsers (native apps out of scope — CONFIRMED). |
| AS-08 | Prices in BRD §12 are hypotheses; quotas defined in D-03 before Stage 9. |

## 5. Risk register (extends BRD §15)

Scoring: Likelihood (L) and Impact (I) on a 1–3 scale.

| ID | Risk | L | I | Mitigation |
|---|---|---|---|---|
| R-01 | Meta Tech Provider onboarding, business verification or app review delays (advanced access for `whatsapp_business_management` / `whatsapp_business_messaging` — VERIFY) | 3 | 3 | Start Meta application in parallel with Stages 1–3; build Stage 4 against Meta test number; manual token onboarding path as fallback for pilots. |
| R-02 | Pilot numbers locked to WhatsApp Business app (G-15) | 3 | 2 | Evaluate coexistence; otherwise use new numbers for pilots. |
| R-03 | Cross-tenant leak via ORM bug or missed tenant filter | 2 | 3 | RLS with FORCE + non-owner runtime role; composite FKs; automated negative tests in CI; independent review before launch. |
| R-04 | Tenant context leak across pooled DB connections | 2 | 3 | Only `SET LOCAL` / `set_config(…, true)` inside transactions; test that a fresh transaction has no tenant. |
| R-05 | Prompt injection via customer messages or uploaded docs | 3 | 2 | No tools able to reach other tenants; AI has no write tools beyond lead fields and escalation; output policy checks; data fenced as untrusted in prompts. |
| R-06 | Hallucinated prices/availability | 3 | 2 | Grounding requirement, numeric-claim check against sources, Quick Facts, escalation, evaluation suite. |
| R-07 | Telugu/Hindi retrieval quality weaker than English | 2 | 2 | Multilingual embedding evaluation in Stage 6; query translation fallback; per-language eval sets. |
| R-08 | AI/Meta cost overruns ("denial of wallet") | 2 | 2 | Per-customer and per-tenant caps, usage ledger, alerts. |
| R-09 | Duplicate outbound sends (retries, races) | 2 | 2 | Idempotency keys, outbox, per-conversation locks, unique constraints. |
| R-10 | AI replies after human takeover (race) | 2 | 2 | Ownership state version check at send time under lock (see 07 §6). |
| R-11 | Razorpay recurring mandate complexity (RBI e-mandate rules — VERIFY) | 2 | 2 | Start with per-period Orders/payment links (D-12). |
| R-12 | Privacy non-compliance (DPDP Act 2023 and Rules — VERIFY) incl. children's data | 2 | 3 | Legal review gate before pilot with real data; consent records; retention; data-principal request process. |
| R-13 | Malicious uploads (zip bombs in DOCX/XLSX, malformed PDFs, macros) | 2 | 2 | Size/type/magic-byte checks, parse in worker with limits and timeouts, malware scan (D-16). |
| R-14 | Single-region outage | 1 | 2 | Backups cross-region; documented restore; 99.5 % target tolerates ~3.6 h/month. |
| R-15 | Small team operating 24×7 messaging | 2 | 2 | Managed services, alerts, runbooks, dead-letter dashboards. |
| R-16 | Meta API version deprecations (roughly 2-year lifecycle per Graph version — VERIFY) | 2 | 1 | Pin Graph version in config; adapter isolation; scheduled upgrade checks. |
| R-17 | Scope creep (catalogs, broadcasts, calendars) | 3 | 2 | Backlog with explicit MVP line; change control per BRD §17. |
