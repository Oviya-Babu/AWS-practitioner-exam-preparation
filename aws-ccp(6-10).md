# AWS CCP (CLF-C02) — Revision Topics from Practice Exams 6–10

Quick-reference summaries of every unique topic that appeared as a correct answer across the 5 practice exams. Grouped by domain for faster revision.

---

## 1. Global Infrastructure

**Region** — Geographic area containing multiple AZs. Backups for geographic redundancy go to another Region. *Keywords: geographic, isolated, DR, multi-region.*

**Availability Zone (AZ)** — One or more discrete data centers with redundant power/networking, isolated from other AZs but within the same Region. Minimum **two AZs** for high availability. *Keywords: isolated data centers, fault-tolerance, HA, min 2.*

**Edge Location** — Global cache endpoints for CloudFront (and Route 53). Located in many cities worldwide; AWS solely manages them. *Keywords: CDN cache, low latency, global cities.*

**Regions contain AZs; AZs contain data centers; Edge locations are separate.** *Keywords: hierarchy.*

---

## 2. Compute

**Amazon EC2** — Resizable virtual servers. Used to manually launch instances, host custom/self-managed relational DBs (e.g., SQL Server), or run any workload needing OS-level control. *Keywords: IaaS, VMs, self-managed.*

**EC2 Purchasing Options:**
- **On-Demand** — Pay per second/hour, no commitment. Best for **unpredictable spiky short-term** workloads (e.g., flash sales). *Keywords: no commitment, spike handling.*
- **Reserved Instances (RI)** — 1 or 3-year commitment. **3-yr All Upfront Standard RI = biggest discount**. Types: **Standard** & **Convertible** (Convertible lets you change attributes for equal/greater value). *Keywords: commitment, upfront, discount.*
- **Spot Instances** — Up to 90% off; can be interrupted. Best for **fault-tolerant, flexible, non-production, batch, image/video processing**. *Keywords: cheap, interruptible, batch.*
- **Dedicated Hosts** — Physical server dedicated to you. For **compliance / licensing** (BYOL). *Keywords: physical isolation, PCI, BYOL.*
- **Savings Plans** — Commitment-based flexible discounts.

**AWS Lambda** — Serverless compute; run code without provisioning servers. Billed on **# of requests + compute time**. No charge when idle. Cannot be called directly from a mobile app (needs API Gateway). *Keywords: serverless, FaaS, event-driven.*

**AWS Fargate** — Serverless compute engine for containers (ECS/EKS). *Keywords: serverless containers.*

**Amazon ECS (EC2 launch type)** — Use when you need **full control/visibility of underlying servers** for compliance. *Keywords: containers, cluster control.*

**AWS Elastic Beanstalk** — PaaS for deploying/scaling web apps easily; ideal for devs new to cloud. *Keywords: easy deploy, PaaS, upload code.*

**AWS Batch** — Run thousands of batch computing jobs at scale. *Keywords: batch jobs, HPC.*

**Amazon Lightsail** — Easiest way to spin up simple sites like **WordPress**. *Keywords: VPS, simple, WordPress.*

**EC2 Auto Scaling** — Automatically add/remove EC2 instances based on demand. Handles traffic spikes and enables elasticity. *Keywords: dynamic capacity, elastic.*

**Elastic Load Balancing (ELB)** — Distributes incoming traffic across multiple EC2 targets; auto-scales itself with traffic. *Keywords: distribute traffic, HA.*

---

## 3. Storage

**Amazon S3** — Object storage, virtually unlimited, highly durable (11 9s). Use for **static websites**, backups, media. Supports **Versioning** (protects against accidental delete), **Lifecycle policies**, and **auto-replication across AZs**. *Keywords: object store, durable, static hosting.*

**S3 Storage Classes:**
- **S3 Standard** — Frequently accessed, stable access patterns (e-commerce assets).
- **S3 Standard-IA** — Infrequent access, **immediate retrieval**, cheaper than Standard. Good for backups.
- **S3 Intelligent-Tiering** — Auto-moves objects between tiers.
- **S3 Glacier / Deep Archive** — Archival, **not immediate retrieval**, cheapest.

**Amazon EBS** — Block storage attached to EC2. Best for **frequently changing databases on EC2**. Auto-replicated **within an AZ** (durability). Cost drivers: **provisioned volume size + snapshot storage**. Reduce cost by deleting unused snapshots or changing volume type. *Keywords: block storage, EC2 disk, snapshots.*

**Amazon EFS** — Managed shared **file system**; high throughput to multiple compute nodes (big data on EC2). *Keywords: NFS, shared, multi-attach.*

**Instance Store** — Ephemeral local disk on EC2; not for persistent data.

**AWS Storage Gateway** — Hybrid: integrates on-premises apps with AWS cloud storage. *Keywords: hybrid storage, on-prem bridge.*

**AWS Snowball** — Physical device to transfer **up to ~PB scale** data (e.g., 200 TB) into AWS. **Snowmobile** = exabyte scale. *Keywords: physical transfer, offline migration.*

---

## 4. Databases

**Amazon RDS** — Managed relational DB. Supports **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora** (NOT Teradata). Use for **ACID transactions, joins, complex queries**. AWS handles **DB setup, OS patching, backups**; customer manages access & data. *Keywords: managed SQL, ACID.*

**RDS Multi-AZ** — Automatic failover to standby in another AZ. *Keywords: HA, sync replica, auto-failover.*

**Amazon Aurora** — MySQL/PostgreSQL-compatible managed DB.

**Amazon DynamoDB** — Fully managed **NoSQL**, auto-scaled by AWS, auto-replicates across AZs. *Keywords: NoSQL, key-value, serverless DB.*

**Amazon Neptune** — Managed **graph** database.

**Amazon Redshift** — Managed **data warehouse** for analytics. *Keywords: OLAP, columnar, warehouse.*

**Amazon ElastiCache** — In-memory data store (Redis/Memcached). Improves app performance, caches DB queries. **Redis** provides **sub-millisecond latency** (IoT, real-time). *Keywords: in-memory, cache, Redis.*

**Amazon DocumentDB** — MongoDB-compatible document DB.

---

## 5. Networking & Content Delivery

**Amazon VPC** — Logically isolated virtual network; **customer has full control** over configuration. *Keywords: virtual network, subnets, isolation.*

**Security Groups** — Instance-level stateful firewall; controls **inbound/outbound IP ranges** (used on EC2, RDS). *Keywords: stateful, instance firewall.*

**Network ACLs** — Subnet-level stateless firewall. Check with Security Groups when auditing VPC traffic. Can block IPs at network layer. *Keywords: stateless, subnet firewall.*

**Amazon Route 53** — Managed **DNS** service. Features: **health checks on EC2**, latency-based routing to nearest region, global traffic management, domain registration. Global service. *Keywords: DNS, routing, health checks, global.*

**Amazon CloudFront** — Global CDN using edge locations. Caches content close to users → **low latency, high availability**. Integrates with **Shield & WAF** for DDoS/L7 protection. Cost = # of requests + traffic distribution. Global service. *Keywords: CDN, edge cache, low latency.*

**AWS Global Accelerator** — Routes users to the endpoint with best performance globally. *Keywords: anycast, global routing.*

**AWS Direct Connect** — Dedicated **private network connection** from on-prem to AWS; consistent bandwidth for large daily data transfers. *Keywords: dedicated line, hybrid, consistent.*

**AWS VPN** — Encrypted tunnel between on-prem and AWS VPC.

**Virtual Private Gateway** — VPN endpoint on the AWS side; used in hybrid architectures.

---

## 6. Security, Identity & Compliance

**AWS IAM** — Identity & access management. Grant permissions via **IAM Policies** (attached to users, groups, or roles). Apply **Principle of Least Privilege**. Use **IAM Groups** to apply the same policy to many users. *Keywords: users, groups, roles, policies.*

**IAM User vs Role:**
- **User** = one person, **permanent** credentials.
- **Role** = assumable by anyone/service that needs it, **temporary** credentials.

**IAM Access Keys** — Access Key ID + Secret; used for **programmatic access (CLI, SDK, API)**. Root user and IAM user can have them. *Keywords: programmatic, CLI, SDK.*

**IAM Credential Report** — Lists all users and status of their credentials. *Keywords: audit, credentials list.*

**Root Account Protection** — Delete root access keys if unused; enable MFA; don't use root for daily tasks. Only the **AWS account owner** can grant full admin. If admin fired: **rotate keys + change root email/password + enable MFA**. *Keywords: root safety, MFA, rotate.*

**Federation** — Log in to AWS with **existing corporate credentials** (SSO/SAML). *Keywords: SSO, SAML, corporate login.*

**Amazon Cognito** — User sign-up/sign-in for mobile/web apps; supports social identity providers (Amazon, Apple, Facebook, Google). *Keywords: app auth, social login.*

**AWS KMS** — Managed encryption key service. Used for **EBS encryption**, S3, RDS, etc. *Keywords: key management, encryption.*

**AWS CloudHSM** — Hardware-based key storage; **generate & use your own keys**; regulatory compliance. *Keywords: hardware, HSM, own keys.*

**AWS Certificate Manager (ACM)** — SSL/TLS cert provisioning.

**Amazon GuardDuty** — Threat detection; continuously monitors AWS for account compromise, recon. *Keywords: threat detection, ML, monitoring.*

**Amazon Macie** — Automatically discovers & classifies **sensitive data / PII** in S3. *Keywords: PII, sensitive data, ML.*

**Amazon Inspector** — Automated security assessments for EC2 vulnerabilities.

**AWS Shield** — DDoS protection.

**AWS WAF** — Web Application Firewall (L7); blocks SQLi, XSS, IP-based rules. *Keywords: L7 firewall, web attacks.*

**AWS Artifact** — Portal for **compliance reports & certifications** (ISO, SOC, PCI, HIPAA). *Keywords: compliance docs, download reports.*

**AWS Acceptable Use Policy** — Documents prohibited uses of AWS services.

**Penetration Testing** — Testing your network for exploitable vulnerabilities; **must request approval from AWS Support** (for certain services) before conducting. *Keywords: pentest, prior approval.*

**AWS Bulletins & AWS Security Blog** — Free security resources available to any user.

**S3 Data Protection** — Enable **S3 Encryption** and/or encrypt data **before upload**; enable Versioning to prevent accidental deletion.

---

## 7. Shared Responsibility Model

**AWS Responsibility ("Security OF the cloud")** — Physical data centers, environmental controls, hardware, network infrastructure, host OS/firmware (EC2 hosts), managed service internals, edge locations, DynamoDB scaling. *Keywords: infra, physical, host.*

**Customer Responsibility ("Security IN the cloud")** — Guest OS patching (EC2), application security, IAM/user access, **data encryption (client-side & at rest)**, Network ACL/SG config, patching DB software on EC2, PCI DSS app-level configs, security training. *Keywords: OS+, data, IAM, config.*

**Shared Controls** — Patch management, configuration management, awareness & training.

---

## 8. Monitoring, Logging & Management

**Amazon CloudWatch** — Metrics, logs, alarms for AWS resources (CPU, etc.). Use **CloudWatch Alarms** to alert on thresholds. **CloudWatch Logs** = real-time monitoring + adjustable retention. *Keywords: metrics, alarms, logs.*

**AWS CloudTrail** — Logs all **API calls** across your account for audit/compliance. *Keywords: API audit, who did what.*

**AWS Config** — Tracks **resource configuration changes** over time; compliance auditing. *Keywords: config history, compliance.*

**AWS Trusted Advisor** — Real-time checks across **Cost, Performance, Security, Fault Tolerance, Service Limits**. Basic/Developer plans get only **7 core checks**; Business/Enterprise get **full set**. *Keywords: best-practice checks, 5 pillars.*

**AWS Service Health Dashboard** — Public status page at status.aws.amazon.com.

**AWS Systems Manager** — Operational management; automates OS/DB **patching** across fleets. *Keywords: patch automation, ops.*

**AWS X-Ray** — Distributed tracing; helps debug performance issues in apps. *Keywords: tracing, latency debug.*

**AWS Resource Groups & Tag Editor** — Group and manage resources per environment (dev/test/prod). *Keywords: grouping, filter.*

**AWS Tagging** — Categorize/filter/manage resources; used for **cost allocation & analysis**. *Keywords: metadata, cost tracking.*

---

## 9. Provisioning & Deployment

**AWS CloudFormation** — IaC; provision infra from **templates (text/JSON/YAML)**; reusable, controlled updates. *Keywords: IaC, template, stacks.*

**AWS Elastic Beanstalk** — Easy app deploy/scale (see Compute).

**AWS OpsWorks** — Configuration management using **Chef & Puppet**. *Keywords: Chef, Puppet.*

**AWS Quick Start** — Pre-built reference deployments for popular solutions. *Keywords: reference architecture, fast deploy.*

**AWS CodeCommit** — Git-based source repository. *Keywords: repo, Git.*

**AWS CodeBuild** — Compile & test source code. *Keywords: build, CI.*

**AWS CodeDeploy** — Automates deployments to EC2, on-prem, Lambda. *Keywords: deploy, hybrid.*

**AWS CodePipeline** — CI/CD orchestration.

**AWS SDK** — Programmatic access to AWS from application code.

---

## 10. Migration & Hybrid

**AWS Server Migration Service (SMS)** — Migrate large numbers of on-prem VMs to AWS. *Keywords: VM migration, on-prem lift.*

**AWS Database Migration Service (DMS)** — Migrate on-prem databases to AWS. *Keywords: DB migration, minimal downtime.*

**CloudEndure Disaster Recovery** — Mirror environment to another region; recover in minutes. *Keywords: DR, warm standby.*

**Hybrid Cloud** — Deployment model connecting cloud and on-prem resources. *Keywords: on-prem + cloud.*

---

## 11. Analytics & AI/ML

**Amazon EMR** — Managed big-data platform: **Hadoop, Spark**, etc. Server-based (uses EC2). *Keywords: big data, Hadoop, Spark.*

**Amazon Athena** — Serverless **SQL query on data stored in S3**. *Keywords: SQL on S3, serverless queries.*

**Amazon Rekognition** — Image/video analysis; **facial recognition, object detection**. *Keywords: images, faces, objects.*

**Amazon Comprehend** — NLP / text analysis.

**Amazon Polly** — Text-to-speech.

**Amazon Elastic Transcoder** — Convert media files between formats.

**Amazon Connect** — Cloud-based contact center. *Keywords: call center, customer service.*

---

## 12. Billing, Pricing & Cost Management

**Pay-as-you-go** — No upfront, no long-term contracts; replace large capex with low variable opex. *Keywords: variable cost, opex.*

**Economies of Scale** — AWS lowers prices continuously as it grows. *Keywords: price reductions.*

**Consolidated Billing (via AWS Organizations)** — Combine usage across accounts for **volume discounts** and single bill. *Keywords: single bill, volume discount.*

**AWS Organizations** — Central management for multiple AWS accounts + Consolidated Billing + SCPs. *Keywords: multi-account, SCPs.*

**AWS Cost Explorer** — Visualize + **forecast up to 12 months** of AWS spend. *Keywords: cost viz, forecast.*

**AWS Cost & Usage Report (CUR)** — **Most granular** billing data. *Keywords: detailed billing, granular.*

**AWS Budgets** — Set custom cost/usage budgets and alerts.

**AWS Pricing Calculator** — Estimate AWS service costs before deploying.

**AWS TCO Calculator** — Compare **on-premises vs AWS** costs (non-customers can use it too). *Keywords: on-prem vs cloud comparison.*

**Cost Allocation Tags** — Tag-based cost segmentation by project/department. *Keywords: tag cost, categorize.*

**Architecture Optimization** — Cost governance best practice: continually refine workloads to reduce cost. *Keywords: right-sizing, refactor.*

**Cost Drivers** — Biggest impact: **Compute charges** + **Data Transfer Out**. Data Transfer In is usually free.

---

## 13. AWS Support Plans

**Basic (free)** — Access to forums, whitepapers, health dashboard.

**Developer** — Business-hours email support.

**Business** — 24x7 chat + phone + email; **full Trusted Advisor**; Support API; IEM available for extra fee. *Keywords: 24/7, chat, full TA.*

**Enterprise** — Everything above + **dedicated TAM**, **Infrastructure Event Management (IEM) included**, Concierge, <15-min critical response.

**Basic + Developer** — Only **7 core Trusted Advisor** checks.

---

## 14. Architecture & Design Principles

**AWS Well-Architected Framework Pillars** — Operational Excellence, **Security**, Reliability, **Performance Efficiency**, Cost Optimization, Sustainability. *Keywords: 6 pillars.*

**Design for Failure** — Assume components will fail; distribute across AZs; single-component failure shouldn't take down the app. *Keywords: resilience, redundancy.*

**Loose Coupling** — Isolate components so one can be modified/fail without breaking others. *Keywords: decouple, independence.*

**Elasticity** — Scale up and down automatically with demand → cost savings. *Keywords: scale in/out, dynamic.*

**Scalability** — Design so system can grow.

**Disposable Resources** — Treat servers as disposable, not fixed.

**Serverless > Server-based (economics)** — Serverless charges only when code runs; server-based runs (and bills) 24/7. *Keywords: pay per execution.*

**High Availability** — Deploy across **≥ 2 AZs**; global apps → multiple AZs in multiple Regions.

**Parallelism** — Use many instances in parallel (e.g., video transcoding) rather than one big instance.

---

## 15. Miscellaneous Services

**AWS Marketplace** — Buy/sell **third-party software** that runs on AWS; flexible pricing. *Keywords: 3rd-party apps, SaaS store.*

**AWS Control Tower** — Easiest way to set up a **secure, multi-account** AWS environment. *Keywords: landing zone, multi-account governance.*

**AWS APN Consulting Partners** — Help customers who lack in-house AWS expertise. *Keywords: partner services, expertise.*

**AWS Management Console** — Web UI to manage/launch AWS resources.

**AWS Billing and Cost Management Dashboard** — Pay bills, monitor usage/budget.

---

*End of consolidated revision notes — Practice Exams 6 through 10.*
