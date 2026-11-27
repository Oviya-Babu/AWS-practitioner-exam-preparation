# AWS CCP (CLF-C02) — Revision Topics from Practice Exams 1–5

Quick-reference summaries of every unique topic that appeared as a correct answer. Grouped by domain for faster revision.

---

## 1. Global Infrastructure & Core Concepts

**AWS Region** — Geographical location containing a collection of Availability Zones. *Keywords: geographic, multiple AZs, data sovereignty.*

**Availability Zone (AZ)** — One or more discrete data centers within a Region, connected via low-latency links enabling **synchronous replication**. *Keywords: HA, fault tolerance, resilient architecture.*

**Edge Location** — Endpoints used by CloudFront to cache content close to users for low-latency delivery. *Keywords: CDN cache, low latency, global users.*

**AWS Management Console** — Web-based UI to manage AWS resources. *Keywords: browser, GUI.*

**AWS CLI** — Command-line tool to script/manage AWS services. Requires **Access Keys**. *Keywords: scripts, terminal, automation.*

**AWS SDK** — Language-specific libraries (Python, Java, JS, etc.) to call AWS APIs. *Keywords: programmatic, multi-language.*

**API** — Enables programmatic management of AWS resources. *Keywords: automation, integration.*

---

## 2. Cloud Concepts & Best Practices

**Cloud Computing Models** — IaaS (EC2), PaaS (Elastic Beanstalk), SaaS. NaaS is not one of them. *Keywords: IaaS = infra control.*

**Elasticity** — Auto-provisioning/de-provisioning resources based on demand. *Keywords: dynamic scaling, cost efficiency.*

**Horizontal Scaling** — Adding **more instances** (vs. vertical = bigger instance). *Keywords: scale out, more nodes.*

**Agility** — Provision resources in minutes. *Keywords: speed, experiment, low cost of failure.*

**Global Reach** — Reduce international user latency by deploying globally. *Keywords: multi-region, CloudFront.*

**High Availability** — Deploy across multiple AZs / Regions. *Keywords: multi-AZ, uptime.*

**Fault Tolerance** — System keeps working when components fail (e.g., 6 EC2s, 3 crash, users unaffected). *Keywords: redundancy, no downtime.*

**Reliability** — Auto-provisioning + quick recovery from failure. *Keywords: recover, self-heal.*

**Decoupling / Loose Coupling** — Reduce inter-dependencies so component failure doesn't cascade. Use **SQS**. *Keywords: microservices, SQS, independent.*

**Design for Failure** — Use ELB + Auto Scaling + Multi-AZ. *Keywords: no SPOF, redundancy.*

**Automate Everything (IaC)** — Use code (CloudFormation) to provision infrastructure, eliminate human error. *Keywords: IaC, CloudFormation, repeatable.*

**Pay-as-you-go / CapEx → OpEx** — Replace upfront hardware costs with variable spend. *Keywords: no CapEx, variable cost.*

---

## 3. Compute

**Amazon EC2** — Virtual servers (IaaS); highest control over virtual infra. **Not serverless.** *Keywords: instances, VMs.*

**EC2 Billing** — Linux billed **per-second, minimum 1 minute**. *Keywords: per-second, granular.*

**On-Demand Instances** — Pay-as-you-go, no commitment, no startup fee. Best for **short/unpredictable** workloads (e.g., 1-day event, 2 months). *Keywords: flexible, no commitment.*

**Reserved Instances (RI)** — 1 or 3-year commitment for discounts (up to ~72%). Best for **steady-state** workloads. **All-Upfront = biggest discount.** *Keywords: commitment, discount, steady load.*

**Convertible RI** — Can exchange for RI of different type/size. *Keywords: flexibility, change instance type.*

**Spot Instances** — Up to 90% discount; can be interrupted. Best for **fault-tolerant, flexible** workloads (image processing, batch). *Keywords: cheap, interruptible.*

**Dedicated Instances** — Hardware not shared with other customers. *Keywords: isolation, compliance.*

**Dedicated Hosts** — Physical server for BYOL scenarios. *Keywords: BYOL, per-socket licensing.*

**AWS Lambda** — Serverless compute; runs code only when triggered. Supports Node.js, Python, Java natively + others via API. *Keywords: serverless, event-driven, no servers.*

**Amazon ECS** — Run containerized apps on a cluster of EC2. *Keywords: Docker, containers.*

**AWS Elastic Beanstalk** — PaaS; quick deploy of .NET/Java/etc apps. *Keywords: PaaS, quick deploy, managed platform.*

**AMI (Amazon Machine Image)** — Template to launch identical EC2 instances. *Keywords: template, snapshot, replicate config.*

**Auto Scaling** — Automatically add/remove EC2 across AZs to match demand. *Keywords: elasticity, HA, cost optimize.*

**Elastic Load Balancer (ELB)** — Distributes traffic, sends only to **healthy targets**. Types: ALB (HTTP/HTTPS), NLB. *Keywords: distribute, health checks.*

---

## 4. Storage

**Amazon S3** — Object storage; unlimited, 99.999999999% (11 9's) durability. Use for static websites, photos/videos, CloudFront origin, backups. *Keywords: objects, buckets, durable.*

**S3 Standard** — Frequently accessed data. *Keywords: hot data.*

**S3 Intelligent-Tiering** — Best for **unpredictable access patterns**. *Keywords: auto-move, unknown pattern.*

**S3 Standard-IA** — Infrequent access. *Keywords: cheaper, retrieval fee.*

**S3 Glacier** — Archive, retrieval in minutes to hours (e.g., 5-hour retrieval). *Keywords: archive, cheap.*

**S3 Glacier Deep Archive** — **Cheapest**; rare access (legal/compliance videos). *Keywords: cheapest, 12+ hr retrieval.*

**S3 Transfer Acceleration** — Uses CloudFront edge locations for faster uploads. *Keywords: fast upload, edge.*

**S3 Volume Discounts** — Costs decrease as usage grows. *Keywords: pay less by using more.*

**Amazon EBS** — Block storage for EC2; used by RDS. Best for **high read/write DBs**. Protect with **snapshots + encryption**. *Keywords: block, single-AZ, attach to EC2.*

**Amazon EFS** — Managed **NFS** file system, mountable from multiple EC2s concurrently. *Keywords: NFS, shared, POSIX.*

**Amazon Instance Store** — Ephemeral storage on the host. *Keywords: temporary, fast.*

**AWS Storage Gateway** — Hybrid storage; extend on-prem to AWS cost-effectively. *Keywords: hybrid, on-prem integration.*

**AWS Snowball** — Physical device for large data transfer (petabyte-scale) + **local compute**. *Keywords: PB scale, edge compute.*

**AWS Snowmobile** — Exabyte-scale (truck); for 60+ PB transfers. *Keywords: EB scale, truck.*

---

## 5. Databases

**Amazon RDS** — Managed relational DB (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB). Lowers admin burden. Storage = EBS. *Keywords: managed SQL, backups, patching.*

**Multi-AZ RDS** — Synchronous standby in another AZ for **HA**. *Keywords: HA, failover, sync replication.*

**Read Replicas** — Offload **read** traffic; improves availability and performance. *Keywords: read scaling, async.*

**Amazon Aurora** — MySQL/PostgreSQL compatible, **5x MySQL performance**, auto-scales, automated backups. *Keywords: cloud-native, 5x MySQL.*

**Amazon DynamoDB** — Managed **NoSQL** key-value/document DB. Auto-scales, single-digit ms latency, **Multi-AZ built-in**, serverless. *Keywords: NoSQL, key-value, serverless.*

**Amazon Redshift** — Data warehouse for OLAP / large-dataset analytics. *Keywords: DWH, columnar, analytics.*

**Amazon ElastiCache** — In-memory cache (Redis/Memcached) for read-heavy apps. *Keywords: in-memory, cache, low latency.*

**Amazon Neptune** — Graph database. *Keywords: graph, relationships.*

**AWS Database Migration Service (DMS)** — Migrate DBs to AWS with minimal downtime. *Keywords: migration, minimal disruption.*

---

## 6. Networking & Content Delivery

**Amazon VPC** — Isolated virtual network in AWS. *Keywords: private cloud, isolation, subnets.*

**Amazon CloudFront** — Global CDN using **Edge Locations**. *Keywords: CDN, cache, low latency.*

**AWS Global Accelerator** — Uses AWS backbone to reduce latency for global apps. *Keywords: anycast IP, backbone routing.*

**Amazon Route 53** — DNS + **domain registration** + latency/health routing. *Keywords: DNS, domain, routing policy.*

**AWS Direct Connect** — **Dedicated private** network link from on-prem to AWS. *Keywords: dedicated, private line, hybrid.*

**AWS Site-to-Site VPN** — Encrypted (**IPSec**) tunnel from on-prem to AWS over internet. *Keywords: IPSec, encrypted tunnel.*

**AWS Transit Gateway** — Central hub to connect many VPCs and on-prem networks. *Keywords: hub-and-spoke, VPC connectivity.*

---

## 7. Security, Identity & Compliance

**AWS IAM** — Manage users, groups, roles, policies. *Keywords: users, groups, roles, policies.*

**IAM Users** — Long-term credentials for individuals/apps. *Keywords: username/password, access keys.*

**IAM Groups** — Organize users and assign permissions collectively. *Keywords: teams, bulk permissions.*

**IAM Roles** — **Temporary** credentials; best for granting EC2/apps access to AWS services. *Keywords: temporary, no keys in code, assume role.*

**Principle of Least Privilege** — Grant only permissions users need, nothing more. *Keywords: minimal permissions.*

**Access Keys** — Programmatic access (CLI/SDK/API). Should be **rotated regularly**, never stored in code. *Keywords: access key ID + secret, rotate.*

**MFA (Multi-Factor Authentication)** — Extra layer beyond username/password. Options: virtual (Google Authenticator), hardware token, **U2F security key**. *Keywords: 2FA, extra layer.*

**AWS Organizations** — Central management of multiple AWS accounts, consolidated billing, SCPs. *Keywords: master account, multi-account governance.*

**Service Control Policies (SCPs)** — Restrict what services/actions accounts in an Org can use. *Keywords: guardrails, org-wide restrictions.*

**Consolidated Billing** — Combined bill across accounts; **volume discounts** and **RI sharing** across linked accounts. *Keywords: single bill, volume tier.*

**AWS Shield** — Managed DDoS protection. *Keywords: DDoS, layer 3/4.*

**AWS WAF** — Web app firewall; protects against SQL injection, XSS, filters HTTP/S traffic to CloudFront/ALB. *Keywords: layer 7, SQL injection.*

**Amazon Inspector** — Automated security assessment for EC2 vulnerabilities. *Keywords: vulnerability scan, EC2.*

**AWS KMS** — Manage encryption keys. *Keywords: encryption keys, envelope encryption.*

**AWS ACM (Certificate Manager)** — Provision/manage SSL/TLS certs. *Keywords: SSL, HTTPS, free certs.*

**AWS Secrets Manager** — Store/rotate secrets, DB credentials, API keys. *Keywords: secrets, rotation.*

**AWS CloudHSM** — Dedicated hardware security module. *Keywords: HSM, hardware.*

**Amazon Cognito** — User sign-up/sign-in for web/mobile apps. *Keywords: auth for apps.*

**AWS Artifact** — Portal for AWS compliance reports (SOC, PCI) & agreements. *Keywords: compliance docs, SOC, PCI.*

**Security Groups** — **Stateful** virtual firewall at instance level; controls inbound/outbound. *Keywords: stateful, allow rules only, instance-level.*

**Network ACLs (NACLs)** — **Stateless** firewall at subnet level. *Keywords: stateless, allow+deny, subnet.*

**Amazon Cloud Directory** — Cloud-native hierarchical directory across multiple dimensions. *Keywords: hierarchies, cloud-native directory.*

**Amazon Macie** — Discover/protect sensitive data (PII) in S3. *Keywords: PII, S3 data classification.*

**Penetration Testing** — Allowed on **your own** instances **without prior authorization** for common services. *Keywords: allowed, no permission needed.*

**AWS Abuse Team** — Contact when AWS resources are used maliciously against you. *Keywords: abuse, malicious use.*

---

## 8. Shared Responsibility Model

**Shared Responsibility Model** — AWS = "Security **OF** the cloud"; Customer = "Security **IN** the cloud". Split varies by service. *Keywords: OF vs IN.*

**AWS Responsibilities** — Physical security, hardware, network infra, hypervisors, hardware maintenance, managed service patching (DynamoDB, RDS engine), disk disposal. *Keywords: infra, hardware, hypervisor.*

**Customer Responsibilities** — Guest OS patching (EC2), IAM, data encryption (in transit & at rest), password rules, network access rules (SGs/NACLs), app code, third-party software, DB schema. *Keywords: OS, data, IAM, app.*

**Shared Controls** — Both parties collaborate: **Patch Management, Configuration Management, Awareness & Training**. *Keywords: collaborate, shared.*

**Inherited Controls** — Customer inherits from AWS: **Physical, Environmental** controls. *Keywords: physical, environmental.*

---

## 9. Monitoring, Logging & Governance

**Amazon CloudWatch** — Monitor **performance metrics**, logs, alarms (e.g., billing alarm, HTTP/HTTPS request monitoring). *Keywords: metrics, alarms, performance.*

**AWS CloudTrail** — Records **API call history** — who did what, when. Used for auditing (e.g., who deleted the S3 bucket / EC2 instance). *Keywords: API audit, who did what, compliance.*

**AWS Config** — Tracks resource configuration changes over time; compliance auditing. *Keywords: config history, drift, compliance.*

**AWS X-Ray** — Distributed tracing for microservices; find performance/latency issues. *Keywords: tracing, microservices, debug latency.*

**AWS Trusted Advisor** — Automated recommendations for cost, performance, security, fault tolerance, service limits. *Keywords: 5 pillars, best-practice checks.*

**AWS Service Health Dashboard** — Public status of **all** AWS services in all regions. *Keywords: public, global status.*

**AWS Health Dashboard (Personal)** — **Personalized** view of events impacting your resources + guidance. *Keywords: personalized, your resources.*

**AWS Service Catalog** — Governance for approved IT services deployable in AWS. *Keywords: approved catalog, governance.*

---

## 10. Cost Management

**AWS Pricing Calculator** — Estimate cost of AWS services **before** deploying. *Keywords: cost estimation, upfront.*

**AWS Cost Explorer** — **Visualize** and analyze past spending / usage trends. *Keywords: visualize, trends, past spend.*

**AWS Cost & Usage Report (CUR)** — **Most granular** billing data. *Keywords: detailed, granular, CSV.*

**AWS Budgets** — Set spending thresholds and alerts (incl. RI utilization tracking). *Keywords: thresholds, alerts.*

**CloudWatch Billing Alarm** — Notify via SNS when billing exceeds threshold. *Keywords: SNS notification, billing alarm.*

**AWS TCO Calculator** — Compare cost of on-prem vs AWS. *Keywords: on-prem vs cloud, cost-benefit.*

**TCO Factors** — Physical hardware, labor, cooling, power. Not: market research, app dev. *Keywords: hardware, labor, power.*

**Tagging** — Key-value labels on resources; used to **track costs by project** and identify resources. *Keywords: cost allocation, project tracking.*

**Savings Plans** — Flexible pricing model for **EC2, Lambda, Fargate** in exchange for 1/3-year commitment. *Keywords: EC2, Lambda, flexible commitment.*

**Right-Sizing** — Match instance size to workload to minimize cost. *Keywords: minimize cost, correct size.*

**BYOL (Bring Your Own License)** — Reuse existing licenses on AWS to save costs. *Keywords: reuse licenses.*

---

## 11. Migration & Transfer

**AWS Application Discovery Service** — Plan migrations by discovering on-prem inventory/dependencies. *Keywords: pre-migration discovery.*

**AWS Migration Hub** — Central place to track migration progress. *Keywords: single-pane migration tracking.*

**AWS DMS** — Migrate databases with minimal downtime. *Keywords: DB migration.*

**AWS Migration Acceleration Program (MAP)** — Provides **AWS Partners + Professional Services** to accelerate enterprise migration. *Keywords: partners, ProServe, enterprise.*

**AWS CAF (Cloud Adoption Framework)** — Framework guiding orgs through cloud adoption roadmap. *Keywords: adoption roadmap, ProServe.*

---

## 12. Application Integration & Messaging

**Amazon SQS** — Managed message **queue**; decouples components, ensures messages aren't lost if a component fails. *Keywords: queue, decouple, poll.*

**Amazon SNS** — Pub/sub notifications (email, SMS to 200+ countries, HTTP). *Keywords: pub/sub, SMS, fan-out.*

**Amazon SES** — Bulk **email** sending service. *Keywords: email.*

**Amazon MQ** — Managed message broker (ActiveMQ/RabbitMQ). *Keywords: managed broker.*

---

## 13. Developer & Management Tools

**AWS CloudFormation** — **IaC**; templates to provision AWS resources. Aligns with **Operational Excellence** pillar. *Keywords: IaC, templates, JSON/YAML.*

**AWS OpsWorks** — Config mgmt using **Chef** and Puppet. *Keywords: Chef, Puppet.*

**AWS Quick Start** — Pre-built reference deployments for popular tech (e.g., IBM MQ). *Keywords: pre-built, quick deploy.*

**Amazon EMR** — Managed big-data processing (Hadoop, Spark). *Keywords: big data, Hadoop, Spark.*

---

## 14. AWS Support Plans

**Basic Support** — Free; no technical support. *Keywords: free, no support.*

**Developer Support** — Business-hours email support. *Keywords: dev, email.*

**Business Support** — **24×7** phone/chat/email; **1-hour** response for production-down. *Keywords: 24×7, 1hr prod down.*

**Enterprise Support** — **<15 min** response for business-critical down; includes **TAM** + **Concierge** + **Infrastructure Event Management (IEM)**. *Keywords: 15 min, TAM, Concierge, IEM.*

**Technical Account Manager (TAM)** — Primary point of contact in Enterprise Support. *Keywords: TAM, Enterprise, primary contact.*

**AWS Support Concierge** — Billing/account guidance (Enterprise plan). *Keywords: billing, account help.*

**Infrastructure Event Management (IEM)** — Architectural & scaling guidance for planned events (launches, migrations). *Keywords: event prep, scaling guidance.*

**AWS Support API** — Manage support cases programmatically. *Keywords: programmatic cases.*

**Security Bulletins** — How AWS notifies customers of security/privacy events. *Keywords: notifications, security events.*

---

## 15. Well-Architected Framework — 6 Pillars

**Operational Excellence** — Monitor systems, improve processes; e.g., using CloudFormation as IaC. *Keywords: run/monitor/improve.*

**Security** — Apply security at all layers, protect data, IAM. *Keywords: defense in depth.*

**Reliability** — Recover from failures, meet demand. *Keywords: recover, elastic.*

**Performance Efficiency** — Use serverless, multi-region for global users. *Keywords: serverless, right resources.*

**Cost Optimization** — Right-size, use reserved/spot, monitor spend. *Keywords: minimize cost.*

**Sustainability** — Minimize environmental impact of workloads. *Keywords: energy, carbon.*

---

## 16. Partners & Programs

**APN Consulting Partners** — Firms that help customers implement solutions on AWS. *Keywords: consulting, implementation.*

**APN Technology Partners** — ISVs providing software solutions used on AWS. *Keywords: ISV, software.*

**AWS Professional Services** — AWS's own consultants; help achieve desired business outcomes. *Keywords: AWS consultants.*

---

## Quick Wins — Commonly Confused

| Question type | Answer |
|---|---|
| Who deleted/created a resource? | **CloudTrail** |
| Config change history? | **AWS Config** |
| Performance metrics/alarms? | **CloudWatch** |
| Distributed tracing/latency debug? | **X-Ray** |
| Public status of all services? | **Service Health Dashboard** |
| Your resources' status? | **Personal Health Dashboard** |
| Cost projections **before** deploy? | **Pricing Calculator** |
| Cost visualization **after** spend? | **Cost Explorer** |
| Most granular cost data? | **Cost & Usage Report** |
| DDoS protection? | **AWS Shield** |
| SQL injection / L7 attacks? | **AWS WAF** |
| Dedicated private line to AWS? | **Direct Connect** |
| Encrypted IPSec tunnel? | **Site-to-Site VPN** |
| Compliance reports (SOC/PCI)? | **AWS Artifact** |
| NoSQL key-value? | **DynamoDB** |
| In-memory cache? | **ElastiCache** |
| Data warehouse? | **Redshift** |
| Serverless compute? | **Lambda** |
| Serverless database? | **DynamoDB** |
| Object storage? | **S3** |
| Block storage for EC2? | **EBS** |
| Shared file system (NFS)? | **EFS** |
| Cheapest archive? | **S3 Glacier Deep Archive** |
| Unpredictable access pattern? | **S3 Intelligent-Tiering** |
