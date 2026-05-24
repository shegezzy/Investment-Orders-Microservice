
# Investment Orders Microservice – Deployment Architecture & SLO Proposal

## Overview

This document proposes a production-grade deployment architecture for a critical investment orders microservice responsible for:

- Order creation
- Order validation
- Portfolio allocation
- Transaction processing
- Order status tracking
- Event publishing to downstream systems

The system is designed for:
- High availability
- Fault tolerance
- Disaster recovery
- Data durability
- Low latency
- Regulatory-grade observability and auditability

---

# 1. High-Level Architecture

## Core Components

### Compute Layer
- Amazon EKS (Kubernetes)
- Multi-AZ deployment
- Dedicated node groups for critical workloads
- Horizontal Pod Autoscaler (HPA)
- Cluster Autoscaler
- Separate worker nodes for:
  - API services
  - Background workers
  - Event processors

### API Gateway / Ingress
- AWS Application Load Balancer (ALB)
- WAF enabled
- TLS termination
- Rate limiting
- DDoS protection via AWS Shield

### Service Communication
- Internal communication over gRPC or REST
- Service mesh (Istio or Linkerd)
- mTLS enabled internally

### Event Streaming
- Apache Kafka (Amazon MSK)
- Order events published asynchronously
- Retry topics + dead letter queues (DLQ)

---

# 2. Database Architecture

## Primary Database
### PostgreSQL (Amazon Aurora PostgreSQL)

Reasons:
- Strong transactional consistency
- ACID compliance
- Reliable for financial workloads
- Point-in-time recovery support

### Database Configuration
- Multi-AZ cluster
- 1 writer node
- 2 reader replicas
- Automatic failover enabled

### Partitioning Strategy
- Partition orders by:
  - customer_id
  - transaction_date

### Read/Write Separation
- Writes routed to primary
- Analytics/reporting routed to replicas

### Connection Pooling
- PgBouncer or RDS Proxy

---

# 3. Caching Layer

## Redis (Amazon ElastiCache)

Used for:
- Session management
- Idempotency keys
- Rate limiting
- Frequently accessed portfolio metadata

Configuration:
- Multi-AZ Redis replication group
- Automatic failover enabled

---

# 4. Failover & Disaster Recovery

## High Availability Strategy

### Availability Zones
- Kubernetes nodes spread across 3 AZs
- Aurora Multi-AZ
- Redis Multi-AZ
- Kafka brokers across AZs

### Regional Disaster Recovery
- Warm standby environment in secondary AWS region
- Aurora Global Database replication
- Cross-region S3 replication for backups
- Infrastructure replicated using Terraform

### Recovery Targets

| Metric | Target |
|---|---|
| RTO (Recovery Time Objective) | < 15 minutes |
| RPO (Recovery Point Objective) | < 1 minute |

---

# 5. Backup Strategy

## Database Backups
- Automated Aurora backups
- Point-in-time recovery enabled
- Daily snapshots retained for 35 days
- Monthly archival snapshots retained for 1 year

## Kubernetes Backups
- Velero for:
  - cluster state
  - namespaces
  - persistent volumes

## Object Storage
- S3 versioning enabled
- Cross-region replication enabled

## Secrets & Configurations
- AWS Secrets Manager
- Encrypted with KMS

---

# 6. Security Architecture

## Authentication & Authorization
- OAuth2 / OIDC
- JWT validation at gateway level

## Network Security
- Private subnets for compute and databases
- Public access restricted to ALB only
- Security groups with least privilege access

## Encryption
- TLS 1.2+ in transit
- AES-256 at rest

## Auditability
- Immutable audit logs
- CloudTrail enabled
- Kafka event retention for compliance

---

# 7. Observability & Monitoring

## Monitoring Stack
- Prometheus
- Grafana
- CloudWatch

## Logging
- Fluent Bit
- Loki or ELK stack

## Distributed Tracing
- OpenTelemetry
- Jaeger or AWS X-Ray

## Alerting
- PagerDuty integration
- SLO-based alerting

---

# 8. CI/CD Strategy

## Deployment Pipeline
- GitHub Actions
- ArgoCD (GitOps)

## Deployment Strategy
- Blue/Green deployment
- Canary rollout for critical releases

## Infrastructure as Code
- Terraform

---

# 9. Proposed SLOs

## Availability SLO
### 99.95% Monthly Availability

Reason:
- Financial order processing is business critical
- Downtime directly impacts revenue and customer trust
- 99.95% allows approximately 21.9 minutes downtime/month

---

## Latency SLO

| Endpoint | Target |
|---|---|
| Order placement API | p95 < 300ms |
| Order retrieval API | p95 < 150ms |

Reason:
- Users expect near real-time execution
- Low latency improves trading experience

---

## Error Rate SLO

| Metric | Target |
|---|---|
| Failed order submissions | < 0.1% |
| Internal server errors | < 0.05% |

Reason:
- Failed orders can create financial and reputational risk
- Strong reliability expectations for investment systems

---

## Durability SLO

| Metric | Target |
|---|---|
| Order data durability | 99.999999999% |

Reason:
- Financial transactions must never be lost
- Regulatory and compliance requirements

---

# 10. Why This Architecture

This architecture was selected because it provides:

- Strong transactional guarantees
- High availability across multiple failure domains
- Fast recovery during incidents
- Scalability for traffic spikes
- Operational visibility
- Secure handling of sensitive financial transactions
- Reliable asynchronous processing

The design balances:
- resilience
- operational simplicity
- scalability
- compliance readiness
- cost efficiency

while maintaining production-grade reliability expectations for a financial investment platform.
