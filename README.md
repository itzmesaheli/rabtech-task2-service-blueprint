# Service Blueprint, SLOs & Cloud Cost Envelope
**Author:** Saheli Sarkar · RabTech Academy, Cloud Computing & DevOps · Task 02

## 1. Service
A small two-tier web service (design only, not deployed): a stateless web/API tier and a relational database, planned for AWS Mumbai (ap-south-1).

## 2. Blueprint

### Request and dependency paths
```mermaid
flowchart LR
  U[User] --> DNS[Route 53] --> ALB["Load balancer, HTTPS (not in Lean)"]
  ALB --> APP[Web/API instances]
  APP --> DB[(PostgreSQL on RDS)]
  APP --> SEC[Secrets Manager]
  APP --> LOG[CloudWatch]
```

### Deployment path
```mermaid
flowchart LR
  Dev[Git push] --> CI[Build and test] --> ART[Versioned artifact]
  ART --> STG[Staging check] --> PROD[Rolling release]
  PROD -->|health check fails| RB[Roll back to previous version]
```

### Data path
```mermaid
flowchart LR
  APP[App] -->|TLS read/write| DB[(Primary DB)]
  DB --> SNAP[Daily snapshots, 7 days]
  DB --> PITR[Transaction logs for point-in-time recovery]
  DB -.Resilient only.-> STBY[(Standby in second AZ)]
```

### Failure paths
| Failure | Detection | Response |
|---|---|---|
| App instance crashes | Load balancer health check | Remove and replace instance (in Lean this means a short outage) |
| Database down | Connection errors, DB alarm | Return 503; fail over (Resilient) or restore (Lean, Balanced) |
| Bad deployment | Error rate rises after release | Roll back |
| Secrets service unreachable | App startup or refresh errors | Use cached secret; block new releases |
| Availability Zone outage | Health checks fail | Resilient: second AZ serves. Otherwise rebuild in another AZ |

## 3. SLIs and SLOs (30-day window)
**SLIs:** availability = non-5xx requests / valid requests; latency = 95th percentile response time.

| | Lean | Balanced (chosen) | Resilient |
|---|---|---|---|
| Expected users | 500 | 5,000 | 25,000 |
| Availability | 99.0% | 99.5% | 99.9% |
| p95 latency | 800 ms | 500 ms | 300 ms |
| Error budget | 432 min | 216 min | 43 min |
| RPO / RTO (minutes) | 1440 / 240 | 60 / 60 | 15 / 30 |

The paging thresholds below apply to the chosen scenario.

### Paging thresholds (availability burn rate)
| Alert | Condition (both windows) | Action |
|---|---|---|
| Fast burn | above 14.4x over 1 h and 5 min | Page now |
| Slow burn | above 6x over 6 h and 30 min | Page now |
| Trickle | above 1x over 3 days and 6 h | Open a ticket |
| Latency | p95 above 500 ms for 30 min | Open a ticket |

**Budget policy:** if the budget is used up, pause feature releases and ship only reliability fixes.

## 4. Cost envelope
| Scenario | Estimate per month (INR) | Budget (INR) |
|---|---|---|
| Lean | about 2,400 | 2,500 |
| Balanced | about 7,500 | 8,000 |
| Resilient | about 22,500 | 25,000 |

Planning estimates at about 93 INR per USD, to be verified in the AWS Pricing Calculator. Details are in `slo_cost_workbook.xlsx`.

## 5. Architecture decision records

### ADR-001: Region
- **Status:** Accepted
- **Decision:** ap-south-1 (Mumbai), because users are assumed to be in India.
- **Trade-off:** Higher latency for users far from India; no multi-region failover.

### ADR-002: Recovery objectives
- **Status:** Accepted
- **Decision:** Balanced scenario: RPO 60 minutes, RTO 60 minutes, using daily snapshots and point-in-time recovery on a managed database.
- **Trade-off:** No standby database, so recovery depends on a restore. A quarterly restore drill must prove the 60-minute target.

### ADR-003: Secrets
- **Status:** Accepted
- **Decision:** Keep database credentials in AWS Secrets Manager; never in code, images or Git. Rotate every 90 days.
- **Trade-off:** Small monthly cost and a runtime dependency.

### ADR-004: Least-privilege access
- **Status:** Accepted
- **Decision:** Separate IAM roles for the app (read one secret, write logs) and the deploy pipeline (release only). MFA for people; no long-lived access keys. Database reachable only from the app security group.
- **Trade-off:** More setup, and permissions must be updated as features change.
