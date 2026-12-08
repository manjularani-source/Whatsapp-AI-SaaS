# Stage 0 — Requirements Analysis and Solution Architecture Review

**Project:** Multi-Tenant AI-Powered WhatsApp Automation SaaS
**Stage:** 0 — Requirements analysis and solution architecture
**Status:** **Completed — pending architecture approval. No coding performed.** Revision 2 (8 Dec 2026): architecture pack revised for the owner-selected **Option B (Spring Boot)**; D-01, D-04 and D-13 are pending formal approval. Revision 3 (8 Dec 2026): targeted correction pass after the owner's review (C-01…C-07, [16_architecture_corrections.md](architecture/16_architecture_corrections.md)); all decisions remain pending. Revision 3.1: two final corrections (C-08 tenant-scoped event wording, C-09 column-level audit-log access for `app_platform`).
**Date:** 8 December 2026
**Inputs:** `docs/WhatsApp_AI_SaaS_BRD.docx` (v1.1), `docs/Claude_Code_Stagewise_Playbook.docx` (v1.1), `docs/README.md`, `PROJECT_STATUS.md`, Git history

---

## 1. Executive summary

The BRD describes a sound, achievable MVP. The architecture is a **modular monolith**: one **Spring Boot (Java)** application run as `api` and `worker` profiles, plus a **Next.js + TypeScript** dashboard that calls it through a generated TypeScript client. The owner selected Spring Boot (Option B) after the evaluation in [15_backend_framework_comparison.md](architecture/15_backend_framework_comparison.md). **D-01 is pending formal approval.** The backend sits on **PostgreSQL with Row-Level Security and pgvector**, which also holds the job store (db-scheduler) and the transactional outbox (Spring Modulith event publication registry). Valkey is used for rate limits, pub/sub and cache; private S3-compatible storage and ClamAV handle files. The platform integrates with Meta WhatsApp Cloud API (Embedded Signup, Tech Provider model), OpenAI (behind a provider abstraction) and Razorpay.

Tenant isolation is designed in **fourteen independent layers** (04), including Hibernate `@TenantId` as an application-level filter on top of RLS and (revision 3) separate database roles for the api and worker processes. The core is three things:

1. Tenant context comes only from the authenticated session or from a trusted webhook routing function, which runs in a restricted pre-tenant task that can see nothing but IDs.
2. Every tenant table has `FORCE ROW LEVEL SECURITY`, under non-owner runtime database roles (`app_runtime` for the api, `app_worker` for the worker), with transaction-local context set as the first statement of every transaction by a custom Spring transaction manager.
3. Composite tenant foreign keys make cross-tenant references structurally impossible.

A canary-based cross-tenant test suite runs in CI from Stage 2 onward.

The review found **20 requirement gaps** and **14 ambiguities**. The most material:

- consent records;
- appointments for reminders;
- how menu prices and daily availability stay accurate ("Quick Facts");
- whether the pilots' existing WhatsApp Business app numbers can be used;
- Telugu/Hindi romanised input;
- children's data at the preschool.

**33 decisions** (D-01 … D-31, including D-05b and D-05c) need the owner's approval before the dependent stages start ([14_decision_register.md](architecture/14_decision_register.md)).

Long-lead external dependencies should start now, in parallel with Stage 1: **Meta business verification / Tech Provider / app review** and **legal review**. These, not engineering, are the most likely cause of schedule slip.

## 2. Repository inspection (pre-work check)

| Check | Result |
|---|---|
| Branch | `main`, up to date with `origin/main` |
| Working tree before Stage 0 | Clean |
| Commits | 4 (README, docs upload, PROJECT_STATUS placeholder) |
| Existing files | `docs/README.md`, the BRD and playbook `.docx`, `PROJECT_STATUS.md` (one-line placeholder) |
| Application code | None |
| Tooling note | `git` is available in Git Bash but not on the Windows PowerShell PATH (environment note only) |

The .docx files were read in full by extracting their text with Python's standard library into a temporary scratch folder. Nothing was installed, and the originals were not modified.

## 3. Deliverables

| # | Deliverable (Stage 0 task) | File |
|---|---|---|
| 1, 2 | Requirements analysis, traceability, gaps, ambiguities, assumptions, risks | [architecture/01_requirements_analysis.md](architecture/01_requirements_analysis.md) |
| 3, 4 | System architecture (Spring Boot), context/component diagrams, Modulith module boundaries, **verified version & licence baseline**, repo structure, sequence diagrams | [architecture/02_system_architecture.md](architecture/02_system_architecture.md) |
| 5 | Database schema, ERDs, data dictionary, retention, vector storage, migrations | [architecture/03_data_model.md](architecture/03_data_model.md) |
| 6 | Tenant isolation incl. **PostgreSQL RLS** policies, DB roles, jobs, cache, files, vectors, analytics, test matrix | [architecture/04_tenant_isolation_rls.md](architecture/04_tenant_isolation_rls.md) |
| 7 | Authentication, authorisation, roles and permission matrix | [architecture/05_auth_rbac.md](architecture/05_auth_rbac.md) |
| 8 | Meta WhatsApp Cloud API and **Embedded Signup** design | [architecture/06_whatsapp_integration.md](architecture/06_whatsapp_integration.md) |
| 9 | AI assistant orchestration and **RAG** architecture, evaluation, AI cost model | [architecture/07_ai_rag_architecture.md](architecture/07_ai_rag_architecture.md) |
| 10 | API inventory (OpenAPI outline) | [architecture/08_api_inventory.md](architecture/08_api_inventory.md) |
| 10 | Background-job architecture | [architecture/09_background_jobs.md](architecture/09_background_jobs.md) |
| 11 | Security architecture, STRIDE threat model, privacy notes | [architecture/10_security_threat_model.md](architecture/10_security_threat_model.md) |
| 12 | Deployment architecture, environments, DR, **cost assumptions** | [architecture/11_deployment_and_costs.md](architecture/11_deployment_and_costs.md) |
| 13 | Backlog, dependency graph, MVP traceability, **test strategy** | [architecture/12_backlog_and_dependencies.md](architecture/12_backlog_and_dependencies.md) |
| — | Integration dependency checklist, billing design | [architecture/13_integrations_and_billing.md](architecture/13_integrations_and_billing.md) |
| — | **Correction pass 1** (revision 3): every change, its reason, critical experiments, consistency checks, unresolved issues | [architecture/16_architecture_corrections.md](architecture/16_architecture_corrections.md) |
| 14 | **Decisions requiring approval** | [architecture/14_decision_register.md](architecture/14_decision_register.md) |
| 4 (deep dive) | **Backend framework comparison: NestJS vs Spring Boot** (owner-requested; 14 criteria, JVM memory analysis, weighted scores) | [architecture/15_backend_framework_comparison.md](architecture/15_backend_framework_comparison.md) |

Playbook Stage 0 deliverables are all covered: architecture pack, ERD, data dictionary, API contract outline, security/threat model, integration plan, backlog, test strategy and open-decision register. Diagrams use Mermaid and render on GitHub.

## 4. Key recommendations

| Area | Recommendation | Ref |
|---|---|---|
| Style | Modular monolith: one Spring Boot application (profiles `api`, `worker`) + Next.js `web`, in one repository; Spring Modulith module boundaries; no microservices | 02 §1, §4 |
| Backend | **PROPOSED (revised): Spring Boot 4.x on Java 25/21 LTS**, Next.js + TypeScript dashboard. Weighted score 85.1 vs 77.2 for NestJS (technical-only 84.6 vs 80.2). Earlier NestJS recommendation in 02 §5 is superseded. | 15, D-01 |
| Data access | Spring Data JPA (Hibernate 7, `@TenantId`) for aggregates + `JdbcClient` for native SQL; Flyway SQL migrations for RLS, grants and functions | 03 §7–8, D-04 |
| Isolation | `tenant_id NOT NULL` on every tenant table; `FORCE RLS`; non-owner roles `app_runtime` (api) and `app_worker` (worker) with minimum grants checked in CI; transaction-local context as the first statement of every transaction; composite FKs; pre-tenant webhook routing via a security-definer function in a restricted task; separate `app_platform` pool for Super Admin; support sessions for content access | 04, D-31 |
| Auth | Spring Security 7: argon2id, opaque hashed-token server-side sessions in HttpOnly cookies, CSRF SPA pattern, method security with `PERM_*` authorities, TOTP MFA mandatory for Super Admins; fixed roles Owner/Manager/Agent | 05, D-05, D-05c |
| WhatsApp | Tech Provider + Embedded Signup; one webhook endpoint, routed in the worker by `phone_number_id` into per-tenant slices; HMAC verification on raw body; persist-then-ACK with transactional event publication; tokens decryptable only by the worker (signup code sealed by the api for the worker); one pre-send policy gate for consent, 24 h window, templates, ownership and quotas | 06, D-08, D-31 |
| AI | Provider abstraction (OpenAI first), structured outputs, deterministic grounding and numeric-claim checks, escalation rules, ownership state machine with version check at send time, no prompt storage by default | 07, D-10 |
| RAG | pgvector HNSW + keyword hybrid search, tenant + collection filters on top of RLS, **Quick Facts** for prices and availability, versioned documents with atomic switch, ≤ 24 h deletion of derived data | 07 §7–9 |
| Jobs | Spring Modulith event publication registry (outbox) + db-scheduler on PostgreSQL; deterministic task IDs plus a dispatch ledger; transaction boundaries and recovery defined for every failure point; atomic dead-lettering; at-least-once with idempotent handlers; per-tenant fairness; lock + watermark AI debounce; priority optional; fault-injection tests | 09, D-13 |
| Billing | Razorpay Orders per period first; webhook is source of truth; server-side quotas | 13, D-12 |
| Hosting | DigitalOcean BLR1 for pilot/MVP (~US$145–245/month pilot, ~US$265–440 launch with JVM sizing and a ClamAV container; list prices to VERIFY); AWS ap-south-1 if managed KMS is required | 11, D-14 |
| API contract | springdoc-openapi → committed `contracts/openapi/openapi.json` → openapi-typescript + openapi-fetch client for Next.js; drift and breaking-change checks in CI | 08 §1.1 |
| Documents | Tika detection + PDFBox + POI streaming in an isolated child JVM; ClamAV fail-closed; POI zip-bomb limits | 07 §8, D-16 |

## 5. Most important gaps and ambiguities (full list in 01)

1. **Consent records** are needed for template and marketing rules but missing from the domain model (G-01).
2. **Appointments/events** are needed for reminder workflows and preschool visits (G-02).
3. **Prices and availability.** Documents alone will go stale. The proposed Quick Facts mechanism needs approval (G-03, D-17).
4. **Existing WhatsApp numbers.** The pilots probably use the WhatsApp Business app. Moving those numbers needs a decision, and possibly Meta coexistence onboarding (G-15, D-07).
5. **Who pays Meta.** The recommendation is that tenants pay Meta directly (A-06, D-08).
6. **Razorpay model.** One-off orders or auto-debit subscriptions (A-05, D-12).
7. **Children's data** at ExtraMile requires legal review before real data is used (G-19).
8. **Plan quotas, retention periods, DR targets** are undefined (D-03, D-11, D-15).
9. **Language handling.** Romanised and code-mixed Telugu/Hindi is likely common (A-08, D-24).
10. **Customer identity.** Meta business-scoped user IDs may arrive without a phone number (G-14, VERIFY).

## 6. Top risks

R-01 Meta approval delays · R-03/R-04 cross-tenant leakage · R-06 hallucinated prices · R-07 Telugu/Hindi retrieval quality · R-12 privacy compliance · R-02 pilot number migration. Mitigations are in [01 §5](architecture/01_requirements_analysis.md) and [10 §3](architecture/10_security_threat_model.md).

## 7. Decisions requiring owner approval (summary)

Full table with options and rationale: [14_decision_register.md](architecture/14_decision_register.md).

| Needed before | Decisions |
|---|---|
| **Stage 1** | D-01 backend framework (PROPOSED: Spring Boot — see 15) · D-04 stack bundle · D-13 Modulith events + db-scheduler · D-27 product/base package name · D-28 Valkey/S3 emulator licensing · D-30 Spring Boot line (**conditional**, settled by experiment E-0) · D-31 api/worker privilege separation · D-19 repo visibility/code-scanning cost · D-20 repo structure · D-26 commit policy |
| **Stage 2** | D-05 built-in auth (+CAPTCHA, breached passwords) · D-05b multi-tenant membership · D-05c session storage · D-29 TOTP library · D-06 permission matrix · D-11 retention (schema impact; legal input) |
| **Stage 3** | D-02 India/INR/GST/timezone · D-09 support-access policy |
| **Stage 4** | D-07 pilot numbers · D-08 Tech Provider model · D-14 hosting (needed for staging) · D-23 latency targets |
| **Stages 5–7** | D-10 AI provider/data handling · D-16 malware scanning · D-17 catalogue scope · D-18 file formats/OCR · D-24 languages · D-25 staff visibility |
| **Stages 9–11** | D-03 quotas/trial/overage · D-12 Razorpay model · D-15 DR targets |
| **Scope (BRD §17)** | D-21 accept gap-analysis additions into MVP · D-22 deferred items |

## 8. Stage 0 completion report (playbook §7 template)

| Field | Detail |
|---|---|
| Stage and status | Stage 0 — Requirements & architecture: **PASS (deliverables complete), pending owner approval**. |
| Scope delivered | All 14 requested Stage 0 tasks; all playbook Stage 0 deliverables. |
| Files changed | **Created:** `docs/Stage_0_Architecture_Review.md`; `docs/architecture/01`–`15` (15 files). **Modified:** `PROJECT_STATUS.md` (placeholder replaced with status tracker). **Revision 2:** 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14 revised for Spring Boot. 01 and 15 unchanged. **Revision 3 (correction pass):** created 16; revised 02, 03, 04, 06, 08, 09, 10, 11, 12, 13, 14, this report and `PROJECT_STATUS.md`; 01, 05, 07 and 15 unchanged. **Unchanged:** BRD, playbook, `docs/README.md`. |
| Database/API changes | None implemented. Designs only (03, 04, 08). |
| Tests | Not applicable. No code exists. Verification done: every requirement FR-01…FR-11, NFR and §14 criterion traced to a design section and backlog item (01 §1, 12 §3). Relative links between documents checked by script. Git diff reviewed: only documentation files added or changed. Revision 3: the consistency checks listed in 16 §3 were re-run on 8 Dec 2026 (links, Mermaid fences, removed function names, role statements, version claims, nullable `tenant_id`, priority dependence, decision statuses). Test designs added for later execution: T-TX-01…10, FI-01…12, D-1…D-7, experiments E-0…E-8 (12 §2.1). |
| Security | Threat model T-01…T-41 (T-31…T-36 Spring/Java-specific; T-37…T-41 from the correction pass); isolation design; no secrets, credentials or real customer data in any file (secret names only, as placeholders). |
| Acceptance criteria | "Approved architecture, ERD, API contract, security model and backlog; no coding before approval." **Deliverables: PASS. Approval: PENDING.** No coding: PASS. |
| Known issues / limitations | (1) External facts (Meta endpoints/permissions/pricing/coexistence, OpenAI models/prices/data policy, Razorpay/RBI rules, DPDP Rules, cloud prices) come from the architect's knowledge as of mid-2026. Live documentation was **not** consulted for these in revision 1. Revision 2 checked Java/Spring/library versions with web searches (02 §6.2); items without a primary source remain marked **VERIFY** and must be re-checked before the dependent stage. Revision 3: **no version is claimed GA without a primary source, and no combination is claimed compatible** before experiment E-0; Spring Boot 4.2 GA is supported by secondary sources only, and Spring Modulith 2.2 GA is not verified. (5) Open items from the correction pass are listed in 16 §4 (D-31 UX impact, signup-code lifetime, db-scheduler transaction participation, connection budget, sealing library). (2) Cost figures are approximate list prices, not quotes. (3) Mermaid diagrams render on GitHub and VS Code with a Mermaid extension, not in Word. (4) `git` is not on the PowerShell PATH on this machine (works in Git Bash). |
| Manual setup | Owner actions to start now: Meta Business verification and developer app, Tech Provider/app review; legal counsel engagement; Razorpay test account (by Stage 9); hosting account (by Stage 4). No secret values are needed for Stage 1. |
| Git | Branch `stage0` (created by the owner). Revision 1 is in commit `24272c9` and revision 2 in commit `398daac`, both made by the owner. Revision 3 is in commit `a934d31` (made by the owner). Revision 3.1 (final corrections C-08, C-09) is **uncommitted**; owner instruction: no commit, push, branch or merge (D-26). |
| Next stage | Recommendation: review the correction pass (16), approve the Stage 1 decisions (D-01, D-04, D-13, D-19, D-20, D-26, D-27, D-28, D-31; D-30 stays conditional on E-0), then authorise Stage 1 (Foundation), whose plan, critical experiments and acceptance criteria are in 12 §2–2.1. **Not started.** |

## 9. Approval record

| Item | Owner decision | Date | Notes |
|---|---|---|---|
| Stage 0 architecture | Approved / Rework | | |
| Decision register D-01 … D-31 | Approved as recommended / with changes | | |
