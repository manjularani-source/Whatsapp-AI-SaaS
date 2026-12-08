# Project Status

Tracks completed stages, pending tasks, decisions and approvals.

**Last updated:** 8 December 2026
**Current stage:** Stage 0 — Requirements analysis & solution architecture: **COMPLETED — pending architecture approval**
**Selected architecture:** Option B — Spring Boot (Java) backend + Next.js/TypeScript dashboard (owner-selected; **D-01, D-04, D-13 PENDING OWNER APPROVAL**).
**Next permitted task:** None. Awaiting owner review of correction pass 1 ([16_architecture_corrections.md](docs/architecture/16_architecture_corrections.md)). Owner instructions (8 Dec 2026): do not start Stage 1; do not write application code; do not install packages or tools, deploy or provision; do not commit, push, create branches or merge; do not approve decisions on the owner's behalf.

## Stage tracker

| Stage | Name | Status | Owner approval | Date | Report |
|---|---|---|---|---|---|
| 0 | Requirements & architecture | Completed — pending architecture approval | Pending | | [Stage_0_Architecture_Review.md](docs/Stage_0_Architecture_Review.md) |
| 1 | Repository & engineering foundation | Not started | — | | |
| 2 | Auth, authorization & multi-tenancy | Not started | — | | |
| 3 | Business onboarding & dashboards | Not started | — | | |
| 4 | WhatsApp integration | Not started | — | | |
| 5 | AI assistant engine | Not started | — | | |
| 6 | Knowledge base & RAG | Not started | — | | |
| 7 | Conversation inbox & CRM | Not started | — | | |
| 8 | Workflow automation | Not started | — | | |
| 9 | Subscription, billing & metering | Not started | — | | |
| 10 | Analytics & reporting | Not started | — | | |
| 11 | Security hardening, QA & production readiness | Not started | — | | |

## Stage 0 revisions

- 8 Dec 2026: added [15_backend_framework_comparison.md](docs/architecture/15_backend_framework_comparison.md) at the owner's request. D-01 recommendation revised to **Spring Boot (PROPOSED, not approved)**. Pointers added in 02 §5, 14 and the Stage 0 report. Other stack-specific documents were to be updated only after D-01 approval.
- 8 Dec 2026 (revision 2): the owner selected Option B and asked for the pack to be finalised for it. Revised 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14 (plus status notes in 01, 15 and the Stage 0 report): Spring transaction strategy for tenant context, Hibernate `@TenantId` interplay, Spring Modulith + db-scheduler event/job design with dead letters, Spring Security design, OpenAPI → TypeScript client pipeline, safe document processing (Tika/PDFBox/POI, ClamAV, child-JVM isolation), verified version and licence baseline (02 §6.2), repository structure (`backend/`, `web/`, `contracts/`, `infra/`, `docs/`), and Stage 1 plan + acceptance criteria (12 §2). New decisions D-05c, D-27…D-30. Infrastructure estimate rose to ≈ US$145–245 (pilot) / 265–440 (launch) per month.
- 8 Dec 2026 (revision 3, correction pass 1): targeted corrections from the owner's review, recorded in [16_architecture_corrections.md](docs/architecture/16_architecture_corrections.md). C-01 pre-tenant webhook routing task and per-tenant route rows; C-02 separate `app_runtime` (api) and `app_worker` (worker) roles, pools and minimum grants, token decryption worker-only (new decision D-31); C-03 transaction boundaries and recovery for every event → job failure point, dispatch ledger, atomic dead-lettering, fault-injection tests; C-04 same-connection and first-statement guarantees for the tenant transaction manager with tests; C-05 RLS and grants for audit, support and evaluation tables, `idempotency_keys.user_id NOT NULL`, no nullable `tenant_id`; C-06 AI debounce protocol and concurrency test, priority scheduling optional; C-07 version statuses reconciled (no GA or compatibility claim without primary evidence and experiment E-0; D-30 conditional). Changed: 02, 03, 04, 06, 08, 09, 10, 11, 12, 13, 14, the Stage 0 report; created 16. Critical experiments E-0…E-8 with acceptance criteria added (12 §2.1).
- 8 Dec 2026 (revision 3.1, final Stage 0 corrections): C-08 tenant-scoped event wording aligned with the ingress-event exception (04 §3.2, §4.4, §6; 09 §1); C-09 `app_platform` gets column-level SELECT on non-sensitive `audit_logs` columns only, with a negative integration test (04 §2.2, §3.1, §4.5 i, §11; 03 §5.6; 12 E-2). No decision changed.

## Pending decisions

33 decisions (D-01 … D-31, plus D-05b, D-05c) are pending. None was approved in the correction pass. See [docs/architecture/14_decision_register.md](docs/architecture/14_decision_register.md).
Needed before Stage 1: D-01 (Spring Boot, PENDING OWNER APPROVAL), D-04 (Java stack bundle), D-13 (Modulith events + db-scheduler), D-19 (repo visibility / scanning cost), D-20 (repo structure), D-26 (commit policy), D-27 (product/base package name), D-28 (Valkey / S3 emulator licensing), D-31 (api/worker privilege separation). D-30 (Spring Boot 4.2 vs 4.1) is conditional and is settled by experiment E-0 at the start of Stage 1.

## External dependencies (owner actions)

| Item | Needed by | Status |
|---|---|---|
| Meta business verification, developer app, Tech Provider onboarding, app review | Stage 4 (start now) | Not started |
| Legal review (privacy, terms, DPA, consent, children's data) | Before any real customer data | Not started |
| OpenAI API project and budget | Stage 5 | Not started |
| Razorpay test account | Stage 9 | Not started |
| Hosting account (per D-14) | Staging, by Stage 4 | Not started |

## Known issues

- External provider facts in the architecture pack are marked VERIFY and must be re-checked against live documentation before the dependent stage. Java/Spring library versions were partly verified on 8 Dec 2026 (02 §6.2). No version is claimed GA without a primary source, and no combination is claimed compatible until experiment E-0. Spring Boot 4.2 GA: secondary sources only. Open items: Spring Modulith 2.2 GA, springdoc support for Boot 4.1/4.2, Hibernate 7 licence/`@TenantId` edge cases, db-scheduler transaction participation and serializer options, Flyway version, pgvector-java, TOTP library, ClamAV memory.
- Stack-specific assumptions to prove in Stage 1 critical experiments (12 §2.1): E-0 dependency compatibility, E-1 tenant transaction manager, E-2 roles/grants/pre-tenant routing, E-3 transactional scheduling + dispatch ledger, E-4 atomic dead-lettering, E-5 coalescing-task concurrency, E-6 contract generation, E-7 child-JVM parsing (may move to Stage 6), E-8 priority (optional).
- Correction-pass open items (16 §4): D-31 makes WhatsApp connect/template/sync operations asynchronous (UX); Embedded Signup code lifetime (VERIFY); db-scheduler transaction participation and Modulith completion timing (fallback defined); ~76 database connections at launch may need PgBouncer or a larger plan (cost to VERIFY with D-14); sealing library choice (Stage 4).
- `git` is not on the Windows PowerShell PATH on the development machine (it works in Git Bash).
- Git: branch `stage0` (created by the owner). Revision 1 is in commit `24272c9` and revision 2 (Spring Boot finalisation) in commit `398daac`, both made by the owner. Revision 3 is in commit `a934d31` (owner). Revision 3.1 (final corrections) is uncommitted on `stage0`, per owner instruction (no commit, push, branch or merge; D-26).
