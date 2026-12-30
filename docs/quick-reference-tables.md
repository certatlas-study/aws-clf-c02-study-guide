# AWS Certified Cloud Practitioner (CLF-C02) — Quick-Reference Comparison Tables

Standalone high-yield comparison tables aligned to **CLF-C02 Exam Guide v1.3 (October 29, 2026)**.

---

## 1. AWS Well-Architected Framework (6 Pillars)

| Pillar | Core Focus | Key Design Keywords |
| --- | --- | --- |
| **Operational Excellence** | Run and monitor systems to deliver business value | Operations as code, small frequent reversible changes, runbooks, game days |
| **Security** | Protect information, systems, and assets | Least privilege, traceability (CloudTrail), security at all layers, automate security best practices |
| **Reliability** | Recover from failures and meet demand | Auto-recovery, Multi-AZ, test recovery procedures, horizontal scaling, eliminate single points of failure |
| **Performance Efficiency** | Use computing resources efficiently | Democratize advanced tech, go global in minutes, serverless first, experiment often, right resource type |
| **Cost Optimization** | Run systems to deliver value at the lowest price | Consumption model, Cloud Financial Management, measure overall efficiency, analyze/attribute spend |
| **Sustainability** | Minimize environmental impact of cloud workloads | Understand impact, maximize utilization, managed services, reduce downstream impact |

---

## 2. AWS Shared Responsibility Model

| Layer | Infrastructure (e.g., EC2) | Container / Managed (e.g., RDS) | Abstract / Serverless (e.g., S3, DynamoDB, Lambda) |
| --- | --- | --- | --- |
| **Customer Data & Encryption** | Customer | Customer | Customer |
| **IAM & Access Control** | Customer | Customer | Customer |
| **Application Code & Config** | Customer | Customer | Customer |
| **Guest OS Patching & Firewall** | Customer | AWS | AWS |
| **Hypervisor, Physical Servers, Facilities** | AWS | AWS | AWS |

> **Exam Rule of Thumb:** AWS is responsible for **Security OF the Cloud** (physical facilities, hardware, global network, hypervisor). The customer is responsible for **Security IN the Cloud** (data, IAM permissions, client-side encryption, and OS patching on EC2).

---

## 3. Core Security, Compliance & Governance Services

| Service | Primary Role | Common Exam Trigger |
| --- | --- | --- |
| **IAM** | Users, groups, roles, policies within an AWS account | Temporary credentials via IAM Roles; least privilege; MFA |
| **IAM Identity Center** | Centralized workforce SSO across multiple AWS accounts & apps | Multi-account human workforce access |
| **Amazon Cognito** | Authentication/authorization for web & mobile app end-users | Millions of external customer sign-ups/sign-ins |
| **AWS CloudTrail** | Logs **who** called **which AWS API** and **when** | Auditing, governance, API call history |
| **Amazon CloudWatch** | Metrics, logs, alarms, dashboards for operational performance | CPU utilization alarm, app log monitoring |
| **AWS Config** | Tracks resource configuration history & compliance rules | "Was this S3 bucket public last Tuesday?" / drift detection |
| **AWS Artifact** | On-demand self-service portal for AWS compliance reports & agreements | Download SOC 2 / ISO 27001 reports or sign a BAA |
| **Amazon GuardDuty** | Intelligent threat detection analyzing CloudTrail, VPC Flow & DNS logs | Continuous anomaly / compromised credential detection |
| **Amazon Inspector** | Automated vulnerability scanning for EC2, ECR containers & Lambda | Scan for CVEs and unintended network exposure |
| **Amazon Macie** | Discovers and protects sensitive data (PII) stored in **Amazon S3** | Automatically find credit card numbers or SSNs in S3 |
| **AWS WAF** | Layer 7 web application firewall (SQLi, XSS, rate limiting) | Filter HTTP/HTTPS traffic at CloudFront, ALB, API Gateway |
| **AWS Shield** | Managed DDoS protection (Standard free; Advanced paid + SRT) | Protect against volumetric/L3-L4/L7 DDoS attacks |
| **AWS KMS / CloudHSM** | Managed encryption keys (KMS) vs. dedicated single-tenant HSM (CloudHSM) | FIPS 140-3 Level 3 dedicated hardware -> CloudHSM |

---

## 4. Storage Services Comparison

| Service | Type | Scope | Best Use Case |
| --- | --- | --- | --- |
| **Amazon S3** | Object storage | Regional (11 9s durability) | Static websites, backups, data lakes, media, serverless storage |
| **Amazon EBS** | Block storage | Single Availability Zone | Boot volumes & databases attached to a single EC2 instance |
| **Amazon EFS** | Managed NFS file system | Regional (Multi-AZ) | Shared POSIX file storage mounted by many Linux EC2 instances |
| **Amazon FSx** | Managed 3rd-party file systems | Single-AZ or Multi-AZ | Windows File Server (SMB), Lustre (HPC), NetApp ONTAP, OpenZFS |
| **AWS Storage Gateway** | Hybrid cloud storage bridge | On-premises + AWS | Connect on-premises apps to S3/EBS via File, Volume, or Tape Gateway |

### S3 Storage Classes at a Glance
- **S3 Standard:** Frequently accessed data, millisecond access, >= 3 AZs.
- **S3 Intelligent-Tiering:** Unknown or changing access patterns; automatically moves objects between tiers with no retrieval fees.
- **S3 Standard-IA / One Zone-IA:** Infrequent access, rapid retrieval; One Zone-IA is lower cost for easily recreatable data in 1 AZ.
- **S3 Glacier Instant Retrieval:** Archive data needing millisecond retrieval (e.g., quarterly access).
- **S3 Glacier Flexible Retrieval:** Archive with retrieval in minutes to hours.
- **S3 Glacier Deep Archive:** Lowest-cost long-term archive (7–10 year compliance), retrieval in 12–48 hours.

---

## 5. Compute, Database & Networking Quick Picks

| Category | Service | Key Exam Distinction |
| --- | --- | --- |
| **Compute** | **EC2** | Full OS control, virtual servers, resizable compute |
| **Compute** | **AWS Lambda** | Event-driven serverless functions; pay only for compute time; no server management |
| **Compute** | **ECS / EKS + Fargate** | Containers (ECS = AWS-native, EKS = Kubernetes); Fargate runs containers serverlessly |
| **Compute** | **Elastic Beanstalk** | PaaS: upload code, AWS provisions EC2/ALB/Auto Scaling; you still retain OS access |
| **Database** | **Amazon RDS / Aurora** | Managed relational SQL databases; Aurora is cloud-native MySQL/PostgreSQL compatible |
| **Database** | **Amazon DynamoDB** | Serverless NoSQL key-value & document DB with single-digit millisecond latency at any scale |
| **Database** | **Amazon Redshift** | Managed petabyte-scale data warehouse for OLAP / BI analytics |
| **Database** | **Amazon ElastiCache** | In-memory caching (Valkey, Redis OSS, Memcached) for sub-millisecond reads |
| **Networking** | **Security Group vs. NACL** | SG = **stateful**, instance/ENI-level, allow rules only; NACL = **stateless**, subnet-level, allow & deny rules |
| **Networking** | **Direct Connect vs. Site-to-Site VPN** | Direct Connect = dedicated private physical link (consistent bandwidth); VPN = encrypted tunnel over public internet (fast setup) |
| **AI/ML & BI** | **Amazon Bedrock / SageMaker AI / Amazon Quick** | Bedrock = managed foundation models via API (GenAI); SageMaker AI = build/train/deploy custom ML models; Amazon Quick = cloud BI dashboards |

---

## 6. Pricing Models & 2026 AWS Support Plans (v1.3)

### Compute Purchasing Options
| Model | Discount | Commitment | Best For |
| --- | --- | --- | --- |
| **On-Demand** | None (baseline) | None | Short-term, spiky, unpredictable workloads |
| **Savings Plans** | Up to 72% (EC2) / 66% (Compute) | 1 or 3 years ($/hr spend) | Flexible steady-state usage across EC2, Fargate, Lambda |
| **Reserved Instances** | Up to 72% | 1 or 3 years (instance/capacity) | Steady-state predictable workloads needing capacity reservation |
| **Spot Instances** | Up to 90% | None (2-min interruption notice) | Fault-tolerant, stateless, batch, or CI/CD workloads |
| **Dedicated Hosts** | Physical server | On-Demand or Reserved | Strict compliance or BYOL per-socket/per-core server licenses |

### Current 2026 AWS Support Plans (Exam Guide v1.3)
| Plan | Technical Support | Key Differentiators |
| --- | --- | --- |
| **Basic Support** | Account & billing only (no technical cases) | Free for all accounts; AWS Health Dashboard, core Trusted Advisor checks, AWS re:Post |
| **AWS Business Support+** | 24/7 technical support (AI-assisted + human engineers) | Production workloads; full Trusted Advisor checks; AWS Support API; proactive guidance |
| **AWS Enterprise Support** | 24/7 technical support + **<15 min** critical response | Mission-critical workloads; designated **Technical Account Manager (TAM)**, Concierge, Infrastructure Event Management |
| **AWS Unified Operations** | Highest-tier operational partnership | Enterprise-wide critical operations, proactive operational reviews, dedicated AWS operational engineering support |
