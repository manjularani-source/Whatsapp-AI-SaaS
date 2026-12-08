# Project Status

Tracks completed stages, pending tasks, decisions and approvals.

**Last updated:** 8 December 2026
**Current stage:** Stage 0 — Requirements analysis & solution architecture: **COMPLETED — pending architecture approval**
**Next permitted task:** None. Owner instruction (8 Dec 2026): do not start Stage 1; do not modify application code; do not create a branch, commit or pull request yet; preserve all Stage 0 documentation and current changes.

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

- 8 Dec 2026: added [15_backend_framework_comparison.md](docs/architecture/15_backend_framework_comparison.md) at the owner's request. D-01 recommendation revised to **Spring Boot (PROPOSED, not approved)**. Pointers added in 02 §5, 14 and the Stage 0 report. Other stack-specific documents will be updated only after D-01 is approved.

## Pending decisions

26 decisions (D-01 … D-26) are pending. See [docs/architecture/14_decision_register.md](docs/architecture/14_decision_register.md).
Needed before Stage 1: D-01 (backend), D-04 (stack bundle), D-13 (queue), D-19 (repo visibility / scanning cost), D-20 (repo structure), D-26 (commit policy).

## External dependencies (owner actions)

| Item | Needed by | Status |
|---|---|---|
| Meta business verification, developer app, Tech Provider onboarding, app review | Stage 4 (start now) | Not started |
| Legal review (privacy, terms, DPA, consent, children's data) | Before any real customer data | Not started |
| OpenAI API project and budget | Stage 5 | Not started |
| Razorpay test account | Stage 9 | Not started |
| Hosting account (per D-14) | Staging, by Stage 4 | Not started |

## Known issues

- External provider facts in the architecture pack are marked VERIFY and must be re-checked against live documentation before the dependent stage.
- `git` is not on the Windows PowerShell PATH on the development machine (it works in Git Bash).
- Stage 0 documents are intentionally uncommitted on `main` (owner instruction: no branch, commit or PR yet; see decision D-26).
