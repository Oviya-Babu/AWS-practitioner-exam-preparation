# AWS CCP – Practice Exams 16-20: Topics from Answers (Revision Sheet)

Quick-reference summary of every unique topic that appeared as a correct answer across Practice Exams 16 through 20. Grouped by domain for faster revision.

---

## 1. Billing, Pricing & Cost Management

### AWS Pricing Calculator / Simple Monthly Calculator
Estimates the **monthly cost of running a new workload on AWS** based on projected usage. Simple Monthly Calculator is the legacy tool; Pricing Calculator is its replacement.
**Keywords:** estimate, new project cost, monthly bill projection.

### AWS TCO Calculator
Compares **on-premises vs AWS cost** to show potential savings when migrating. Produces reports usable in executive presentations.
**Keywords:** migration savings, on-prem vs cloud, TCO, executive report.

### AWS Cost Explorer
UI + API to **visualize, understand, and forecast** AWS costs and usage over time.
**Keywords:** cost visualization, spending forecast, historical usage.

### AWS Budgets
Set custom **cost/usage budgets** and receive alerts when actual or forecasted usage crosses thresholds. Can prevent overspending.
**Keywords:** budget alerts, spend threshold, notifications.

### AWS Cost and Usage Report (CUR)
Most **detailed cost data** available — line-item usage per resource, per hour. Used with billing alerts / CloudWatch alarms for monitoring.
**Keywords:** granular billing data, itemized cost report.

### AWS Billing and Cost Management (Console)
Central console to **pay bills, monitor usage, and manage budgets**.
**Keywords:** pay bills, billing console.

### Consolidated Billing (via AWS Organizations)
One master (payer) account pays for all linked accounts. Aggregates usage to unlock **volume discount tiers** and enables **Reserved Instance sharing** across accounts.
**Keywords:** single bill, volume tier, RI sharing, master/payer account.

### Cost Allocation Tags
Key-value tags on resources let you **break down costs by department, project, environment**.
**Keywords:** tag-based cost tracking, chargeback.

### Pay-as-you-go Pricing Model
Pay only for what you use, no upfront/long-term commitments. Trades **CapEx for OpEx**.
**Keywords:** variable cost, no long-term contract, OpEx.

### Economies of Scale
AWS passes cost savings from massive scale to customers → **continual price reductions**.
**Keywords:** price drops, scale advantage.

---

## 2. EC2 Pricing Models

### On-Demand Instances
Pay per second/hour, no commitment. Best for **short, uninterruptible, unpredictable** workloads (e.g., a 24-hour run once a year).
**Keywords:** no commitment, flexible, per-second billing.

### Reserved Instances (RI)
1-year or 3-year commitment for major discount vs On-Demand. **3-year All Upfront** = maximum discount. Provide **capacity reservation** in an AZ. Can be shared across accounts via Consolidated Billing.
**Keywords:** 1yr/3yr, All/Partial/No Upfront, capacity reservation.

### Dedicated Hosts
Physical server dedicated to you — meets **per-socket / per-core software licensing** and compliance requirements needing a physical host. All Upfront = biggest discount.
**Keywords:** BYOL, per-core license, physical server compliance.

### Spot Instances
Spare EC2 capacity at deep discount, can be interrupted. (Not ideal for uninterruptible workloads.)

---

## 3. Compute Services

### Amazon EC2
Resizable virtual servers. Also used to **run self-managed databases**.
**Keywords:** IaaS, VMs, full OS control.

### AWS Lambda
**Serverless** compute — run code without managing servers. Ideal for **event-driven** workloads. Charged by **number of requests + execution duration**.
**Keywords:** serverless, event-driven, functions, requests × duration.

### Amazon ECS (Elastic Container Service)
Managed container orchestration → compute service.

### AWS Elastic Beanstalk
PaaS — upload code, AWS handles **capacity provisioning, load balancing, auto scaling, health monitoring**. Still gives full access to underlying resources.
**Keywords:** PaaS, deploy code, managed environment.

### EC2 Auto Scaling
**Elasticity** — automatically adds/replaces EC2 instances across AZs based on demand. Improves availability and matches capacity to load.
**Keywords:** horizontal scaling, elasticity, dynamic capacity.

### AWS Auto Scaling
Broader service — scales **EC2, DynamoDB, ECS, Aurora**, etc. based on demand.
**Keywords:** multi-service scaling.

---

## 4. Storage Services

### Amazon EBS
Persistent block storage for EC2. Encryption via **AWS KMS**.

### EC2 Instance Store
**Ephemeral** — data lost when instance is stopped or terminated.
**Keywords:** ephemeral, temporary, non-persistent.

### Amazon S3
Object storage. **S3 Block Public Access** enforces no public objects (compliance). Supports **Cross-Region Replication** (requires versioning enabled; buckets can be in same or different accounts).
**Keywords:** object storage, buckets, block public access, CRR.

### Amazon S3 Glacier / Glacier Deep Archive
Lowest-cost storage for **long-term retention (7–10+ years)** to meet regulatory compliance.
**Keywords:** archive, cheapest, compliance retention.

### Amazon EFS
Managed **shared file system** — mount from **multiple EC2 instances simultaneously**.
**Keywords:** shared file storage, NFS, multi-EC2.

### AWS Storage Gateway
**Hybrid** on-premises ↔ AWS storage using standard file/block/tape protocols. Caches hot data locally, stores backup in S3/Glacier.
**Keywords:** hybrid storage, on-prem to cloud, NFS/SMB/iSCSI.

---

## 5. Database Services

### Amazon RDS
Managed relational database — AWS handles **provisioning, patching, backups**. Supports **Multi-AZ** (synchronous standby → high availability) and **Cross-Region Read Replicas** (global redundancy). Customer is responsible for the guest OS in the "EC2 database" case, but for RDS itself AWS patches the OS.
**Keywords:** managed RDBMS, Multi-AZ, read replicas.

### Amazon Aurora
MySQL/PostgreSQL-compatible managed DB. **Auto-scales storage** in 10 GB increments up to 64 TB, up to 5× MySQL throughput.
**Keywords:** MySQL/Postgres compatible, auto-grow storage.

### Amazon DynamoDB
Fully managed **NoSQL** database.
**Keywords:** NoSQL, key-value, serverless.

### Amazon Redshift
Managed **data warehouse** (petabyte-scale analytics).
**Keywords:** data warehouse, OLAP.

### Amazon Athena
**Serverless SQL queries directly on data in S3**. Supports CSV, JSON, Parquet.
**Keywords:** SQL on S3, serverless queries.

### AWS Database Migration Service (DMS)
Simplifies **migrating databases** to AWS with minimal downtime.
**Keywords:** DB migration, source→target, minimal downtime.

---

## 6. Networking & Content Delivery

### Amazon VPC
Logically isolated **virtual network** in AWS. Components include **subnets, internet gateways, route tables, NACLs, security groups**.
**Keywords:** virtual network, isolated, subnets + IGW.

### VPC Peering
Networking connection between two VPCs, using **private IPs**, across accounts/regions.
**Keywords:** VPC-to-VPC private connection.

### VPC Flow Logs
Captures **IP traffic metadata** going to/from network interfaces in a VPC. Sent to CloudWatch Logs or S3.
**Keywords:** IP traffic capture, network audit.

### Security Groups (SG) & Network ACLs
- **SG:** stateful, instance level.
- **NACL:** stateless, subnet level, inbound + outbound rules — can block malicious IPs at subnet.
**Keywords:** SG=stateful/instance, NACL=stateless/subnet.

### AWS Direct Connect
**Dedicated private network connection** from on-premises to AWS. Consistent, high bandwidth, lower latency than internet.
**Keywords:** dedicated line, hybrid, private connectivity.

### AWS VPN
Securely connects on-premises or users to AWS **over the public internet** (encrypted tunnel).
**Keywords:** encrypted tunnel, internet-based hybrid.

### Amazon CloudFront
Global **CDN** using **edge locations** — caches content close to users for low latency and high throughput. Used for static + dynamic content.
**Keywords:** CDN, edge cache, low-latency global delivery.

### AWS Global Accelerator
Uses AWS global network + **anycast IPs** to route users to healthy regional endpoints. **Improves availability + reduces latency** for a workload in one/few regions.
**Keywords:** anycast, health-checked routing, TCP/UDP, improved availability.

### Amazon Route 53
Managed DNS + **domain name registration** + health checks + routing policies.
**Keywords:** DNS, domain registrar.

### Elastic Load Balancing (ELB)
Distributes traffic across targets. Types: **Application (L7)**, **Network (L4)**, **Classic (legacy)**. Handles constant changes in traffic patterns.
**Keywords:** ALB=L7 HTTP, NLB=L4 TCP, CLB=legacy.

---

## 7. Security, Identity & Compliance

### AWS IAM
Manage **users, groups, roles, and policies** for access to AWS — free service.
- **IAM Role:** entity with permissions that can be assumed by a service, user, or account (no permanent credentials).
- **Least Privilege:** grant only permissions required for the task.
**Keywords:** users/groups/roles, policies, least privilege, free.

### Multi-Factor Authentication (MFA)
Extra login factor (virtual, hardware, U2F). Always enable on the **root user**.
**Keywords:** second factor, root protection.

### Strong Password Policies
Force **rotation**, prevent **password reuse**, enforce complexity for IAM users.
**Keywords:** rotate, reuse prevention, complexity.

### AWS KMS
Managed service to **create and control encryption keys**. Used to encrypt EBS, S3, RDS, etc.
**Keywords:** encryption key management, envelope encryption.

### AWS CloudHSM
**Dedicated hardware security modules** in the cloud — meets strict contractual/regulatory key-management requirements.
**Keywords:** dedicated HSM appliance, FIPS 140-2.

### AWS Shield
Managed DDoS protection.
- **Standard:** free, always-on, protects against common L3/L4 DDoS.
- **Advanced:** paid, sophisticated attacks + DRT support.
**Keywords:** DDoS mitigation, always-on.

### AWS WAF
**Web Application Firewall** — filters HTTP/S traffic; blocks malicious IPs, SQLi, XSS, custom rules. Protects apps behind CloudFront/ALB/API Gateway.
**Keywords:** L7 firewall, block IPs, SQLi/XSS rules.

### Amazon GuardDuty
Intelligent **threat detection** — analyzes VPC Flow Logs, CloudTrail, DNS logs for malicious/unauthorized activity.
**Keywords:** threat detection, anomaly, malicious activity.

### Amazon Inspector
Automated **security assessment** for EC2 — finds unintended network exposure and OS/software vulnerabilities.
**Keywords:** vulnerability scan, EC2 assessment.

### Amazon Macie
Uses **ML to discover and classify sensitive data (PII, IP)** in S3.
**Keywords:** PII discovery, data classification, ML.

### AWS CloudTrail
Records **API calls / management events** in the account — who did what, when. Essential for auditing, compliance, and detecting user account changes.
**Keywords:** API audit log, who did what, governance.

### AWS Config
Records **resource configuration state and history**; evaluates against desired rules. Used for compliance auditing + change tracking.
**Keywords:** config history, compliance rules, change tracking.

### AWS Artifact
Self-service portal for **AWS compliance reports and agreements** (SOC, PCI, ISO, BAA, NDA).
**Keywords:** compliance docs, SOC/PCI/ISO reports.

### AWS Certificate Manager (ACM)
Provision and manage SSL/TLS certificates.

### AWS Acceptable Use Policy (AUP)
Document listing **prohibited actions** on AWS infrastructure.
**Keywords:** what's not allowed on AWS.

### AWS Abuse Team
Contact when AWS resources are being used for **malicious purposes** (intrusion attempts, spam) — from AWS IPs.
**Keywords:** report abuse, malicious AWS IP, intrusion attempts.

### Account Compromise Response
When compromise suspected: **rotate passwords & access keys, contact AWS Support**.
**Keywords:** rotate creds, open case.

---

## 8. Shared Responsibility Model

### AWS Responsibilities ("Security **OF** the Cloud")
- Physical security of data centers & global infrastructure
- Hardware, host OS, hypervisor, firmware
- Network infrastructure
- Media/storage device **decommissioning and destruction** (NIST 800-88)
- Patching managed services (RDS engine, DynamoDB)
- Protection against IP spoofing / packet sniffing at infrastructure layer
**Keywords:** infrastructure, physical, hypervisor, managed service internals.

### Customer Responsibilities ("Security **IN** the Cloud")
- Guest OS patching (on EC2, including EC2-hosted DBs)
- Application software & updates
- IAM users/groups/permissions setup
- Security group + NACL configuration
- Encryption of data at rest & in transit (client + server side)
- Firewall configuration
- Data classification, backups (EBS snapshots)
**Keywords:** guest OS, apps, IAM, SG, encryption config.

### Shared
Patch management, configuration management, awareness & training.

---

## 9. Management & Governance

### AWS Organizations
Centrally **manage multiple AWS accounts** — consolidated billing, SCPs, account creation automation, group policy attachment.
**Keywords:** multi-account governance, consolidated billing, SCPs.

### AWS Trusted Advisor
Real-time recommendations across 5 categories: **cost optimization, performance, security, fault tolerance, service limits**. Flags open security groups, root MFA missing, public S3 buckets. Full checks require Business/Enterprise support.
**Keywords:** best-practice checks, 5 pillars, security group audit.

### Amazon CloudWatch
Monitoring service — **metrics, logs, alarms, dashboards**. Monitors CPU/memory, generates **billing alarms**, monitors root user sign-in events.
**Keywords:** metrics + alarms + logs, billing alarms.

### Amazon SNS
Managed **pub/sub messaging** — used to send **alerts from CloudWatch alarms** (email, SMS, Lambda).
**Keywords:** notifications, pub/sub, alarm delivery.

### AWS CloudFormation
**Infrastructure as Code** — provision AWS + third-party resources from templates (JSON/YAML).
**Keywords:** IaC, templates, stack provisioning.

### AWS Marketplace
Digital catalog to **find, buy, deploy third-party software** (including security solutions). Pay hourly/monthly, 1-Click launch. Users can also **sell** solutions.
**Keywords:** third-party software, 1-click deploy, SaaS store.

### AWS Service Catalog
Curated internal catalog of approved products for organization use.

---

## 10. Migration & Data Transfer

### AWS Snowball
Physical device for large-scale **on-prem → AWS data transfer** (terabytes to petabytes).

### AWS Snowmobile
**Exabyte-scale** truck for data-center-sized migrations (up to 100 PB per truck).
**Keywords:** truck, exabyte, mass migration.

### AWS Migration Hub
Central place to track application migrations.

### AWS Professional Services + AWS Partner Network (APN)
For **hands-on migration help** and evaluation guidance.
**Keywords:** consulting, hands-on migration, partners.

---

## 11. Developer & Application Tools

### AWS SDK
Libraries in various languages to **access AWS services from application code**.
**Keywords:** programmatic access, SDK, code integration.

### AWS CLI
Command line access to AWS — requires **access key + secret key**.

### AWS CodeCommit
Managed **Git-based source control** (private repos).
**Keywords:** version control, Git repo, source code.

### Amazon Rekognition
Deep-learning **image/video analysis** — object detection, faces, text, celebrity, moderation.
**Keywords:** image recognition, computer vision.

### Amazon Polly
Turns **text into lifelike speech**.
**Keywords:** TTS, speech synthesis.

---

## 12. Support Plans

### Basic Support
Free. 24/7 customer service, docs, whitepapers, **AWS Discussion Forums**.

### Developer / Business Support
Business gives **full Trusted Advisor checks**, chat, 1-hour response.

### Enterprise Support
Adds **Technical Account Manager (TAM)**, **Concierge team** (billing/account inquiries), 15-minute response for business-critical.
**Keywords:** TAM, Concierge = billing/account help.

---

## 13. AWS Global Infrastructure

### AWS Regions
Geographic areas with **multiple isolated Availability Zones**. Deploy to **multiple Regions** for disaster recovery against region-wide events and to serve global users with low latency.

### Availability Zones (AZs)
**One or more discrete data centers** with redundant power, networking, and connectivity in separate facilities within a Region. Deploy across **≥2 AZs** for high availability within a Region.

### Edge Locations
**More edge locations than Regions**. Used by CloudFront, Shield, Route 53, Global Accelerator to cache content and terminate connections closer to end-users.
**Keywords:** CDN cache PoPs, more than regions.

---

## 14. Well-Architected Framework Pillars

Five pillars: **Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization** (Sustainability added later).

- **Reliability:** design for failure, automated recovery, Multi-AZ (e.g., RDS Multi-AZ deployment).
- **Security:** use Config to trace resource changes, IAM least privilege.
- **Performance Efficiency:** right-size resources, use serverless.
- **Cost Optimization:** pay for what you use, RI/Savings Plans.
- **Operational Excellence:** perform operations as code, small reversible changes, learn from failure.

---

## 15. Cloud Design Principles

### Design for Failure
**Assume every component can fail** → build redundancy, self-healing, Multi-AZ.
**Keywords:** failure-tolerant, no single point of failure.

### Loose Coupling
Reduce interdependencies between components so a failure/change in one doesn't cascade. Use queues, load balancers, well-defined APIs.
**Keywords:** decouple, queue between tiers, cascading failure prevention.

### Elasticity
Automatically **scale resources up and down** to match demand — pay only for what you use.
**Keywords:** dynamic scaling, match supply to demand.

### High Availability
Application remains accessible **even if a component fails** — Multi-AZ, ELB, Auto Scaling, redundant regions.
**Keywords:** always-on, redundancy, AZ failover.

### Scalability
Grow to handle increased load — **scale out** (horizontal, add instances) is preferred over scale up (vertical).

### Agility
Deploy new features/environments in **minutes instead of weeks** — faster time-to-market.
**Keywords:** speed, iterate, time-to-market.

### Infrastructure as Code
Automate provisioning via CloudFormation, CDK, Terraform.
**Keywords:** IaC, repeatable, version-controlled infra.

### No Capacity Guessing
Provision what you need now; scale as you go.

### Hybrid Cloud
Combination of **on-premises resources + AWS Cloud** — connected via Direct Connect / VPN / Storage Gateway.

---

## Quick "Which-Service?" Cheatsheet

| Need | Service |
|---|---|
| Compare on-prem vs AWS cost | **TCO Calculator** |
| Estimate new workload cost | **Pricing / Simple Monthly Calculator** |
| Visualize + forecast spend | **Cost Explorer** |
| Alert on budget threshold | **AWS Budgets** |
| Alert on billing amount | **CloudWatch billing alarm** |
| Multi-account single bill | **Organizations (Consolidated Billing)** |
| DDoS protection | **AWS Shield** |
| Web app firewall / block IPs | **AWS WAF (+ NACLs)** |
| Threat detection from logs | **GuardDuty** |
| Vulnerability scan on EC2 | **Inspector** |
| Sensitive data discovery in S3 | **Macie** |
| Compliance reports | **AWS Artifact** |
| API/user activity audit | **CloudTrail** |
| Resource config changes | **AWS Config** |
| Best-practice checks | **Trusted Advisor** |
| Low-latency global content | **CloudFront** |
| Improve regional endpoint availability | **Global Accelerator** |
| Private on-prem→AWS link | **Direct Connect** |
| Encrypted internet tunnel | **AWS VPN** |
| Hybrid file storage | **Storage Gateway** |
| Bulk data transfer | **Snowball / Snowmobile** |
| Serverless compute | **Lambda** |
| Managed NoSQL | **DynamoDB** |
| MySQL/Postgres auto-scaling DB | **Aurora** |
| Long-term archive storage | **S3 Glacier Deep Archive** |
| Shared file system for EC2 | **EFS** |
| Text-to-speech | **Polly** |
| Image analysis | **Rekognition** |
| SQL on S3 | **Athena** |
| DB migration | **DMS** |
| Third-party software | **Marketplace** |
| Report AWS misuse | **AWS Abuse team** |
| Reactivate suspended account | **AWS Support** |

---
*Compiled from Practice Exams 16–20 (AWS CCP CLF-C02). Every topic listed above appeared as a correct answer at least once; duplicates across exams have been merged.*
