# 11 — Deployment Architecture and Infrastructure Cost Assumptions

Stage 0 deliverable · Status: **Draft for owner review** · Revision 2 (8 Dec 2026): container sizing for Spring Boot (JVM) and a ClamAV container added; costs recalculated (§6). Hosting recommendation unchanged. · Revision 3 (8 Dec 2026, correction pass [16](16_architecture_corrections.md)): database connection budget for separate api/worker pools (§6). Totals unchanged pending VERIFY.

> Nothing here has been provisioned. **No cloud resources will be created and no charges incurred without explicit owner approval** (CONFIRMED rule). All prices are **approximate public list prices as remembered by the architect (mid-2026), in USD, excluding taxes. VERIFY against the providers' pricing pages before any decision.** Conversion assumption: ₹86 / US$.

## 1. Environments

| Environment | Purpose | Hosting | Data |
|---|---|---|---|
| Local | Development | Docker Compose (`infra/docker/compose.yaml`): PostgreSQL 16 + pgvector, Valkey, S3 emulator (S3Mock/LocalStack — D-28), Mailpit (email), ClamAV. Backend runs from the IDE or `./mvnw spring-boot:run` with profile `api` and/or `worker`; web with `pnpm dev`. | Synthetic only |
| CI | Tests on every PR | GitHub Actions + Testcontainers | Ephemeral synthetic |
| Staging | Integration with Meta test assets, Razorpay test mode, OpenAI test key | Smallest cloud tier | Synthetic + pilot test numbers |
| Production | Live tenants | Per D-14 | Real (only after legal review) |

## 2. Hosting options (decision D-14)

| Criterion | **DigitalOcean (BLR1, Bengaluru)** | **AWS (ap-south-1 Mumbai / ap-south-2 Hyderabad)** |
|---|---|---|
| Services | App Platform (containers), Managed PostgreSQL (pgvector supported — VERIFY), Managed Valkey, Spaces (S3-compatible) | ECS Fargate, RDS PostgreSQL (pgvector), ElastiCache, S3, KMS, Secrets Manager, SES, CloudWatch, WAF |
| Secrets / key mgmt | App-level encrypted env vars; **no managed KMS**. Envelope master key lives in env/secret store | **KMS + Secrets Manager**: master key never leaves KMS; strongest for Meta tokens |
| Operational complexity | Low; good fit for a small team | Higher (VPC, IAM, NAT, IaC needed) |
| Monthly cost (prod MVP, excl. staging) | ~US$220–370 | ~US$320–480 |
| Scale headroom | Adequate to hundreds of tenants | Effectively unlimited |
| Lock-in | Low (containers + Postgres + S3 API) | Medium if KMS/SES/SQS-specific services are used (kept behind adapters) |

**RECOMMENDATION:** **DigitalOcean BLR1 for pilot and early MVP**, because of cost and operational simplicity, with every component containerised and provider-neutral (Postgres, Valkey/Redis protocol, S3 API) so moving to AWS later is a redeploy rather than a rewrite. Compensating controls for the missing KMS: the token master key is held only in the platform's encrypted secret settings, rotated quarterly, and never in the DB or repository. Pick **AWS ap-south-1** instead if the owner values managed KMS and compliance posture over roughly ₹10–15k per month extra. This is a material decision for the owner.

## 3. Deployment view (production, DigitalOcean variant)

```mermaid
flowchart TB
    U[Users / Meta / Razorpay] --> CDN[DO App Platform edge\nTLS, HTTP/2, rate limiting]
    subgraph APP[App Platform - VPC]
      W[web x1-2\nNext.js]
      A[api x2\nSpring Boot profile api\n1 GB]
      K[worker x2\nSpring Boot profile worker\n2 GB]
      AV[clamav x1\n2 GB]
    end
    CDN --> W
    CDN --> A
    A --> PG[(Managed PostgreSQL 16\nprimary + standby, PITR 7d)]
    K --> PG
    K --> AV
    A --> R[(Managed Valkey)]
    K --> R
    A --> S[(Spaces - private bucket)]
    K --> S
    K --> EXT[Meta Graph API · OpenAI · Razorpay · Email]
    PG -. nightly encrypted logical backup .-> BK[(Backup bucket\nseparate region/account)]
    A & K & W --> MON[Sentry + log drain / Grafana Cloud]
```

AWS variant: ALB + WAF → ECS Fargate services (web, api, worker, clamav) in private subnets → RDS Multi-AZ, ElastiCache, S3 (VPC endpoint), KMS, Secrets Manager, SES. Infrastructure is defined in Terraform/OpenTofu in `infra/deployment` (written only after D-14, applied only with approval).

## 4. Release process

1. PR → CI: backend (`./mvnw verify`: compile, Spotless, SpotBugs, unit, Modulith verification, ArchUnit, integration with Testcontainers, RLS suite, OpenAPI drift check), contracts (TS regeneration drift check, oasdiff), web (lint, typecheck, test, build), security (gitleaks, dependency + licence checks).
2. Merge to `main` → build immutable images (backend via Jib or Dockerfile on Temurin JRE; web via Node slim) tagged with commit SHA → deploy to **staging** automatically → smoke tests.
3. **Production deploy = manual approval** (GitHub Environments protection) by the owner, per the CONFIRMED rule.
4. Flyway migrations run as a pre-deploy job with the `app_migrator` role (the running app has Flyway disabled). Expand/contract pattern (additive first, remove later) for zero-downtime deploys.
5. Rollback: redeploy the previous image. Migrations are backward-compatible for one release.

## 5. Availability, backup and DR (D-15)

| Item | Proposal |
|---|---|
| Availability target | 99.5 % monthly (CONFIRMED planning target), ≈ 3.6 h downtime/month allowed |
| Database | Managed HA (standby) at production launch; single node acceptable during pilot (owner to accept) |
| Backups | Managed daily backups + PITR (≥ 7 days) + nightly encrypted `pg_dump` to a separate region/bucket (30-day retention) |
| RPO / RTO | RPO ≤ 5 min (PITR), ≤ 24 h worst case (logical dump); RTO ≤ 4 h |
| Object storage | Versioning on; lifecycle rules; cross-region copy for KB originals (optional) |
| Restore drill | Quarterly; mandatory evidence in Stage 11 |
| Data locality | Primary data in India region. Backup copy region decided by owner (India second region preferred if available — VERIFY) |

## 6. Monthly cost assumptions (USD, approximate list prices — VERIFY)

### 6.1 Fixed infrastructure

| Item | Pilot (≤ 10 tenants) | MVP launch (≤ 200 tenants) | Notes |
|---|---|---|---|
| DO App Platform: web (1 GB), api (1 GB), worker (2 GB), clamav (2 GB) | 65–85 | 100–140 | 2 replicas api/worker at launch; JVM sizing per [15 §10.2](15_backend_framework_comparison.md); ClamAV keeps signatures in RAM (~1–1.5 GB) |
| DO Managed PostgreSQL | 15–30 | 60–120 | Single node pilot; HA standby at launch. Revision 3: the api and worker now use separate roles and pools (04 §2.1), about 76 connections at launch (2 api × 13 + 2 worker × 25). The smallest plans may allow fewer: use the provider's PgBouncer pool in transaction mode, or a larger plan. **VERIFY** the connection limit per plan before Stage 4. If a larger plan is needed, the launch estimate rises; this goes back to the owner with D-14 |
| DO Managed Valkey | 15 | 15–30 | Not on the job path |
| DO Spaces | 5 | 5–10 | 250 GB included |
| Staging environment | 45–65 | 45–65 | Smallest tiers; single api+worker; ClamAV included |
| Monitoring (Sentry dev/team, Grafana Cloud free tier) | 0–26 | 26–50 | Free tiers may suffice initially |
| Email (Postmark/Resend/Brevo, or SES on AWS) | 0–15 | 15–20 | |
| Domain + DNS + TLS | ~1–2 | ~1–2 | DNS via DO/Cloudflare free; TLS free |
| **Total (DO)** | **≈ US$145–245 (₹12.5k–21k)** | **≈ US$265–440 (₹23k–38k)** | Up from US$100–185 / 230–400 in revision 1 (NestJS sizing, no ClamAV container) |
| Equivalent on AWS ap-south-1 | ≈ US$240–330 | ≈ US$380–580 | Includes ALB, NAT/endpoints, KMS, Secrets Manager, CloudWatch |

### 6.2 Variable costs

| Item | Driver | Assumption | Who pays |
|---|---|---|---|
| OpenAI (LLM + embeddings) | AI replies, tokens | ≈ ₹0.1–0.25 per AI reply (07 §11), ≈ ₹200–500 per tenant/month at 2,000 replies | Platform (bundled in plan quotas) |
| Meta WhatsApp charges | Template messages by category; service replies in-window free (VERIFY) | Depends on tenant workflows | **Tenant pays Meta directly** (Tech Provider model, D-08) |
| Razorpay fees | Per transaction (~2 % domestic + GST — VERIFY) | ₹20–80 per subscription payment | Platform |
| Storage growth | Docs + media | Negligible at MVP | Platform |
| Malware scanning | ClamAV self-hosted = compute only; SaaS scanners cost extra | — | Platform (D-16) |

### 6.3 One-time / external (approval needed, not incurred now)

Meta business verification and app review: no Meta fee, but time and effort. Legal review: privacy notice, terms, DPA. Independent security review / penetration test before paying customers (playbook §10). Optional: GitHub Advanced Security for private-repo code scanning (D-19).

### 6.4 Illustrative break-even (hypothesis only)

At launch scale (DO): fixed ≈ ₹34k plus AI ≈ ₹350 per tenant. With an average plan of ₹1,999 (BRD hypothesis), gross margin turns positive at roughly **20–22 paying tenants**, before payment fees, support and taxes. Pricing must be validated (BRD §12; D-03).
