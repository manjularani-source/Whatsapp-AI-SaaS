# Project Status

Tracks completed stages, pending tasks, decisions and approvals.

**Last updated:** 8 December 2026
**Current stage:** Stage 0 — Requirements analysis & solution architecture: **COMPLETED — pending architecture approval**
**Selected architecture:** Option B — Spring Boot (Java) backend + Next.js/TypeScript dashboard (owner-selected; **D-01, D-04, D-13 PENDING OWNER APPROVAL**).
**Next permitted task:** None. Owner instructions (8 Dec 2026): do not start Stage 1; do not write application code; do not install dependencies, deploy or provision; do not create a branch, commit or push; do not approve decisions on the owner's behalf.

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

## Pending decisions

32 decisions (D-01 … D-30, plus D-05b, D-05c) are pending. See [docs/architecture/14_decision_register.md](docs/architecture/14_decision_register.md).
Needed before Stage 1: D-01 (Spring Boot, PENDING OWNER APPROVAL), D-04 (Java stack bundle), D-13 (Modulith events + db-scheduler), D-19 (repo visibility / scanning cost), D-20 (repo structure), D-26 (commit policy), D-27 (product/base package name), D-28 (Valkey / S3 emulator licensing), D-30 (Spring Boot 4.2 vs 4.1).

## External dependencies (owner actions)

| Item | Needed by | Status |
|---|---|---|
| Meta business verification, developer app, Tech Provider onboarding, app review | Stage 4 (start now) | Not started |
| Legal review (privacy, terms, DPA, consent, children's data) | Before any real customer data | Not started |
| OpenAI API project and budget | Stage 5 | Not started |
| Razorpay test account | Stage 9 | Not started |
| Hosting account (per D-14) | Staging, by Stage 4 | Not started |

## Known issues

- External provider facts in the architecture pack are marked VERIFY and must be re-checked against live documentation before the dependent stage. Java/Spring library versions were partly verified on 8 Dec 2026 (02 §6.2); open items: Spring Modulith 2.2 GA, springdoc line for Boot 4.2, Hibernate 7 licence/`@TenantId` edge cases, db-scheduler transaction participation and serializer options, Flyway version, pgvector-java, TOTP library, ClamAV memory.
- Stack-specific risks to prove in Stage 1 spikes: tenant-context transaction manager, Modulith ↔ db-scheduler hand-off, contract generation via test, child-JVM parsing (Stage 6).
- `git` is not on the Windows PowerShell PATH on the development machine (it works in Git Bash).
- The first Stage 0 version is in commit `24272c9` on `main` (committed by the owner). The revision 2 changes (Spring Boot finalisation) are uncommitted on top of it, per owner instruction (no commit or push yet; D-26).
