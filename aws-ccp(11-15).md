# AWS CCP (CLF-C02) — Revision Notes from Practice Exams 11–15

Quick-reference summaries of every unique topic that appeared as a correct answer across the 5 practice exams. Grouped by domain for faster revision.

---

## 1. Global Infrastructure

**Regions** — Geographic areas containing multiple AZs. Choose based on latency, data sovereignty/compliance, service availability, price. To expand into a new region, just start deploying — no contract needed.

**Availability Zones (AZs)** — One or more discrete data centers with redundant power/networking, interconnected via low-latency links. For high availability, deploy across **minimum 2 AZs**. Regions contain AZs.

**Edge Locations** — CDN endpoints (CloudFront) that cache content closer to users → lower latency, reduced origin server traffic. Not for hosting apps. AWS solely manages them.

**Local Zones** — Extension of a Region placed closer to end users for latency-sensitive workloads.

**Multi-Region deployment** — Protection against natural disasters affecting an entire geographic area.

---

## 2. Compute

**Amazon EC2** — Virtual servers; customer responsible for OS config, patching, networking, security groups.

**EC2 Pricing Models**
- **On-Demand** — Pay only for time used; no commitment. Good for unpredictable workloads.
- **Reserved Instances (RI)** — 1 or 3-year commitment. **3-year All Upfront Standard RI = highest savings**. Best for steady, non-interruptible workloads.
- **Convertible RIs** — Can change RI attributes if new RI is of equal/greater value.
- **Spot Instances** — Up to **90% discount**; can be interrupted; price based on supply/demand. Use for flexible, interruptible, fault-tolerant jobs.
- **Dedicated Hosts** — Physical isolation; supports **BYOL (bring your own server-bound licenses)**; used in TCO for physical isolation requirements.

**Amazon Machine Image (AMI)** — Pre-configured template for launching EC2 instances.

**EC2 Auto Scaling** — Automatically adjusts capacity across AZs to maintain performance and handle demand changes.

**AWS Lambda** — Serverless compute; pay per **request + compute duration**; no server management.

**AWS Fargate** — Serverless container compute.

**AWS Elastic Beanstalk / OpsWorks / CodeDeploy** — Deployment services (OpsWorks & CodeDeploy support on-premises deployment).

---

## 3. Storage

**Amazon S3** — Object storage; durable, versioning, lifecycle policies, real-time access; lowest-cost durable option for **immediate retrieval** of backups; can host **static websites**; part of serverless platform.

**Amazon S3 Glacier** — Long-term, low-cost archival storage for backups.

**Amazon EBS** — Block storage attached to EC2; persistent; good for databases needing nightly shutdown.

**EC2 Instance Store** — **Ephemeral** storage; data lost when instance stops/terminates.

**Amazon EFS** — Scalable shared file storage for Linux-based AWS and on-premises servers.

**AWS Storage Gateway** — Hybrid storage; on-premises apps use cloud storage seamlessly.

**AWS Snowball** — Physical device for large data transfer.

---

## 4. Databases

**Amazon RDS** — Managed relational DB; simplifies admin tasks (patching, backups); supports SQL Server, MySQL, etc.

**Amazon Aurora** — MySQL/PostgreSQL-compatible; auto-scaling relational DB.

**Amazon DynamoDB** — Fast, reliable NoSQL DB; part of serverless platform.

**Amazon Redshift** — Scalable data warehouse.

**Amazon ElastiCache** — In-memory caching.

---

## 5. Networking & Content Delivery

**Amazon VPC** — Isolated virtual network; dashboard configures **Security Groups** and **Subnets**.

**Security Groups** — Virtual firewall for EC2 instances; controls inbound/outbound traffic.

**Amazon CloudFront** — CDN; low latency for static content/video; has **DDoS mitigation**.

**Amazon Route 53** — Managed DNS web service; global service; works in hybrid architectures.

**AWS Direct Connect** — Dedicated network connection from on-premises to AWS; extends architecture to cloud.

**AWS VPN / Virtual Private Gateway** — Encrypted tunnel connecting on-premises to VPC; hybrid architecture.

**Elastic Load Balancing (ELB)** — Distributes traffic; auto-scales with web traffic; handles changing patterns.

---

## 6. Security, Identity & Compliance

**AWS IAM** — Manage users, groups, roles, policies.
- **IAM User** — Associated with access key ID + secret access key for CLI/programmatic access.
- **IAM Groups** — Attach permissions to multiple users at once.
- **IAM Policies** — Limit S3 bucket access to specific users.
- **Access keys** — Access key ID + secret access key = required for programmatic access.

**Multi-Factor Authentication (MFA)** — Enhances console/account security.

**Password policies** — Enforce strength & expiration to secure IAM users.

**AWS Shield** — Managed DDoS protection with always-on detection.

**AWS WAF** — Web application firewall; DDoS mitigation features.

**AWS Artifact** — On-demand access to compliance reports (SOC 1, PCI, etc.) and agreements (BAA, NDA).

**AWS Config** — Tracks, records, audits configuration changes to AWS resources.

**AWS CloudTrail** — Logs account activity and API calls; enables risk auditing.

**Amazon Inspector** — Automated security assessment for applications.

**AWS Directory Service** — Enables **Single Sign-On (SSO)** to AWS Console.

**AWS Compliance Program** — AWS maintains framework docs; assures physical security & data protection; adopts new frameworks as relevant.

---

## 7. Shared Responsibility Model

**AWS responsibility ("security OF the cloud")**
- Physical security of data centers
- Environmental controls
- Hardware/firmware, network infrastructure
- Hypervisor security
- Edge location management

**Customer responsibility ("security IN the cloud")**
- Data encryption at rest & in transit (including client-side)
- Guest OS patching (EC2)
- Security Group / NACL configuration
- IAM users, roles, password policies
- EBS backups
- Security training for their staff

**Shared controls**
- Patch management
- Configuration management
- Awareness & training

---

## 8. Management & Monitoring

**Amazon CloudWatch** — Monitoring metrics/logs; real-time monitoring; adjustable log retention; works with hybrid via agent.

**AWS Trusted Advisor** — Recommendations across 5 categories: **Cost Optimization, Performance, Security, Fault Tolerance, Service Limits**. Simplest way to check unrestricted security-group ports.

**AWS Personal Health Dashboard** — Personalized alerts on AWS events impacting **your** resources.

**AWS Service Health Dashboard** — General AWS service status.

**AWS CloudFormation** — Infrastructure as Code (IaC).

**AWS Organizations** — Centrally manage multiple accounts; enables **consolidated billing** and volume discounts.

**AWS Systems Manager** — Operational management of AWS resources.

---

## 9. Billing, Pricing & Cost Management

**Consolidated Billing (via AWS Organizations)** — One bill for many accounts; potential **volume discounts** from combined usage; share RIs across accounts.

**Cost Allocation Tags** — Track and categorize spending at a detailed level.

**AWS Simple Monthly Calculator** — Forecast future costs of workloads.

**AWS TCO Calculator** — Estimate cost savings when migrating from on-premises to AWS.

**Cost Explorer** — Analyze historical spend; forecast future costs.

**AWS Budgets** — Set custom cost/usage budgets and alerts.

**TCO factors (on-prem vs AWS)** — Include: physical servers, storage hardware, data center security, power consumption, labor to replace servers. Exclude: project management, software development, antivirus licensing.

**Financial shift** — On-premises = **CapEx (upfront capital expense)** → AWS = **variable OpEx (operational expense)**; reduces TCO.

---

## 10. AWS Support Plans

| Plan | Key Feature |
|------|-------------|
| **Basic** | Free; access to **AWS Discussion Forums** only |
| **Developer** | Business-hours email support |
| **Business** | **Minimum plan for 24/7 phone/chat**; **<1hr response** for production down; includes Trusted Advisor full checks |
| **Enterprise** | **Concierge team**; TAM; **Infrastructure Event Management** included; **<15 min** for business-critical |

---

## 11. Migration & Hybrid

**AWS Professional Services** — Paid engagements to accelerate cloud adoption.

**AWS Partner Network (APN) Consulting Partners** — Help customers without in-house AWS expertise design/build workloads.

**AWS Marketplace** — Search, buy, deploy third-party software running on AWS.

**AWS Quick Start** — Reference deployments built by AWS SAs/partners for rapid provisioning of popular solutions.

**Hybrid services** — Route 53, Virtual Private Gateway, Direct Connect, Storage Gateway, CloudWatch (via agent).

---

## 12. Serverless Platform

**Services included:** AWS Lambda, Amazon S3, Amazon DynamoDB, API Gateway, Amazon SNS, **AWS Step Functions**, Amazon Kinesis, Amazon Cognito.

**AWS Step Functions** — Orchestrate serverless workflows.

**Amazon Cognito** — User identity/auth for apps.

---

## 13. Developer Tools

**AWS CodeCommit** — Managed source control (**Git-based version control**).

**AWS CodePipeline** — CI/CD orchestration.

**AWS CodeDeploy** — Deploy to EC2 and on-premises servers.

**Amazon CodeStar** — Unified project dashboard for dev teams.

---

## 14. Cloud Architecture Principles

- **Design for failure** — Assume components will fail; distribute across AZs.
- **Implement elasticity** — Scale up/down with demand; no capacity guessing.
- **Loose coupling / decouple components** — Avoid monolithic design.
- **Think parallel** — Use many instances concurrently (e.g., video transcoding).
- **Automation & IaC** — Provision infrastructure programmatically.
- **High availability** — Multiple AZs; auto-recovery.

---

## 15. Cloud Value Propositions (Six Advantages)

- **Trade CapEx for variable OpEx**
- **Benefit from massive economies of scale** → periodic price reductions
- **Stop guessing capacity**
- **Increase speed & agility** (decreased acquisition time for resources)
- **Stop spending on running data centers** → focus on business
- **Go global in minutes**

**Elasticity** — Match resources to demand automatically (EC2 Auto Scaling, RDS resizing).

**Agility** — Faster provisioning; no waiting on procurement.

**Global reach** — Serve users worldwide with low latency (e.g., CloudFront).

---

## 16. Disaster Recovery Strategies (Increasing cost, decreasing RTO/RPO)

1. **Backup & Restore** — Cheapest; longest downtime.
2. **Pilot Light** — Minimal core services always running.
3. **Warm Standby** — Scaled-down full copy always running.
4. **Multi-Site Active-Active** — Full production in multiple regions; **lowest downtime**; highest cost.

---

## 17. Access & Interaction Methods

Customers interact with AWS via: **AWS Management Console, AWS CLI, AWS SDKs**, and REST APIs.

---

## 18. Global vs Regional Services (Key Global Services)

- **Amazon Route 53**
- **Amazon CloudFront**
- **IAM**
- **AWS Organizations**

---

## Quick Keyword Cheat Sheet

| Trigger phrase | Answer |
|---|---|
| "One bill, multiple accounts, volume discount" | Consolidated Billing / Organizations |
| "Discrete data centers, low-latency links" | Availability Zone |
| "Content closer to users" | Edge Location / CloudFront |
| "Existing server-bound licenses" | Dedicated Hosts |
| "Up to 90% discount, interruptible" | Spot Instances |
| "3-year commitment, non-interruptible" | Reserved Instances |
| "Track config changes / audit resources" | AWS Config |
| "Log API calls / account activity" | CloudTrail |
| "Compliance reports (SOC, PCI)" | AWS Artifact |
| "DDoS always-on" | AWS Shield |
| "Personalized event alerts" | Personal Health Dashboard |
| "Cost/performance/security recommendations" | Trusted Advisor |
| "Infrastructure as Code" | CloudFormation |
| "Static website hosting" | Amazon S3 |
| "Managed DNS" | Route 53 |
| "Hybrid file storage" | Storage Gateway |
| "Shared NFS across Linux servers" | Amazon EFS |
| "MySQL that scales" | Amazon Aurora |
| "Data warehouse" | Amazon Redshift |
| "NoSQL fast key-value" | DynamoDB |
| "Physical isolation of workload" | Dedicated Hosts |
| "Forecast future costs" | Simple Monthly Calculator / Cost Explorer |
| "Compare on-prem vs cloud costs" | TCO Calculator |
| "24/7 phone + <1hr production response, cheapest" | Business Support |
| "TAM + Concierge" | Enterprise Support |
| "Basic support technical help" | AWS Discussion Forums |
| "Group permissions for many users" | IAM Groups |
| "Programmatic access credentials" | Access Key ID + Secret Access Key |
| "Version control" | CodeCommit |
| "Deploy popular reference architectures fast" | AWS Quick Start |
| "Firewall at instance level" | Security Groups |
| "SSO to AWS Console" | AWS Directory Service |
