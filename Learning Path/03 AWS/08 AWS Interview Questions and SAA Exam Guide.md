# 08 - AWS Interview Questions and Solutions Architect Associate Exam Guide

## What you will learn

- 90 interview questions, from basic definitions to scenario and system-design questions, each with a clear model answer you can adapt.
- How to answer scenario questions out loud (a repeatable structure).
- A complete guide to the AWS Certified Solutions Architect - Associate exam: domains, question style, a keyword-to-service cheat sheet, common traps, and a 6-8 week study plan using the files in this folder.

## Table of contents

1. How to answer AWS interview questions
2. Part A: Fundamentals and IAM (Q1-Q12)
3. Part B: Networking (Q13-Q25)
4. Part C: Compute and containers (Q26-Q38)
5. Part D: Storage and databases (Q39-Q52)
6. Part E: Integration and serverless (Q53-Q62)
7. Part F: Security, monitoring and cost (Q63-Q74)
8. Part G: Scenario and design questions (Q75-Q90)
9. Talking about your own experience
10. SAA exam: format and domains
11. How SAA questions are written
12. Keyword-to-service cheat sheet
13. Common exam traps
14. 6-8 week study plan
15. Exam-day tips
16. Key takeaways

---

## 1. How to answer AWS interview questions

For **definition questions** ("What is X?"): one-sentence definition -> why it exists -> when you would use it -> one trade-off or comparison. Example: "SQS is a managed message queue. It decouples producers and consumers so spikes and failures do not cascade. I use it between file upload and processing. Trade-off: at-least-once delivery, so consumers must be idempotent."

For **comparison questions** ("A vs B?"): the one key difference first, then a small table in words (scope, cost, ops, features), then "I would choose A when..., B when...".

For **troubleshooting questions**: show a systematic path from the outside in (DNS -> load balancer -> security groups -> routes -> app -> dependencies), name the tools you would use (CloudWatch, Flow Logs, Reachability Analyzer, CloudTrail), and say what you would check first and why.

For **design questions**: requirements -> high-level diagram -> request walkthrough -> failure walkthrough -> deep dive -> security, reliability, cost -> trade-offs (see File 07, Section 1).

Golden habits:

- Say **"it depends on..."** and then actually name what it depends on.
- Mention **multi-AZ, least privilege, encryption, monitoring and cost** naturally in every design.
- Use **numbers** (rough estimates) and **real examples** from your fintech work.
- Admit uncertainty honestly: "I haven't used X in production, but I understand it works like..., and I would validate Y."

---

## 2. Part A: Fundamentals and IAM

**Q1. What are the main benefits of cloud computing?**
Pay-as-you-go instead of large upfront investment, elasticity (scale up and down with demand), speed (resources in minutes), global reach (deploy in many Regions), and less undifferentiated heavy lifting (AWS runs hardware and many managed services). The trade-off is that cost and security configuration become your ongoing responsibility.

**Q2. Region vs Availability Zone vs edge location?**
A Region is a geographic area with multiple isolated AZs. An AZ is one or more data centers with independent power and networking, connected to other AZs in the Region by low-latency links. Edge locations are smaller sites used by CloudFront, Route 53 and Global Accelerator to serve users close to them.

**Q3. How do you choose a Region?**
Compliance and data residency first, then latency to users, service and feature availability, and price. For a bank-data product, the regulator's residency rules usually decide.

**Q4. Explain the shared responsibility model.**
AWS secures the cloud: facilities, hardware, network, virtualisation and managed service software. The customer secures what they put in the cloud: data, IAM, network configuration, encryption choices, OS patching on EC2, and application code. The split moves toward AWS as you use more managed services.

**Q5. What is IAM? Users vs groups vs roles?**
IAM controls who can do what in AWS. Users are long-term identities with passwords or keys; groups attach permissions to sets of users; roles are identities without long-term credentials that are assumed to get temporary credentials. Roles are preferred for workloads, federation and cross-account access.

**Q6. How is a request authorised?**
Implicit deny by default; any explicit deny wins; otherwise an allow is needed from an identity or resource policy, and all applicable guardrails (SCPs, RCPs, permissions boundaries, session policies) must also allow. Cross-account requires both the caller's identity policy and the resource's policy to allow.

**Q7. What is an SCP and what can't it do?**
A Service Control Policy in AWS Organizations that sets the maximum permissions for principals in member accounts. It cannot grant permissions, and it does not affect the management account or service-linked roles.

**Q8. How should humans access AWS accounts?**
Through IAM Identity Center federated with the company identity provider, with MFA, permission sets per account, and short-lived credentials. No IAM users with access keys for people.

**Q9. How should a CI/CD pipeline access AWS?**
Through OIDC federation: the pipeline's identity token is exchanged via AssumeRoleWithWebIdentity for a deploy role whose trust policy restricts the repository, branch or environment. No stored access keys.

**Q10. What is STS?**
The Security Token Service issues temporary credentials (access key, secret key, session token) for role assumption, federation and MFA sessions. They expire automatically, reducing the impact of leaks.

**Q11. What is a permissions boundary?**
A managed policy that sets the maximum permissions an IAM user or role can have; effective permissions are the intersection with identity policies. Used to let teams create roles safely without privilege escalation.

**Q12. Name the six pillars of the Well-Architected Framework.**
Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.

---

## 3. Part B: Networking

**Q13. What is a VPC?**
A logically isolated virtual network in one Region where you define IP ranges, subnets, route tables, gateways and security controls. Subnets are per AZ.

**Q14. Public vs private subnet?**
A public subnet's route table sends 0.0.0.0/0 to an Internet Gateway; a private subnet does not. Private subnets reach the internet outbound through a NAT Gateway, if at all.

**Q15. Internet Gateway vs NAT Gateway?**
An Internet Gateway enables two-way internet connectivity for resources with public IPs in public subnets. A NAT Gateway, placed in a public subnet, lets private resources initiate outbound connections while blocking inbound connections from the internet.

**Q16. Security group vs NACL?**
Security groups are stateful, instance/ENI-level, allow-only, and can reference other security groups. NACLs are stateless, subnet-level, ordered allow and deny rules, requiring explicit return traffic rules.

**Q17. What are VPC endpoints and why use them?**
Private connections from a VPC to AWS services without internet or NAT. Gateway endpoints (S3, DynamoDB) are free route table targets; interface endpoints (PrivateLink) are ENIs for most services. They improve security and reduce NAT costs.

**Q18. VPC peering vs Transit Gateway vs PrivateLink?**
Peering connects two VPCs, non-transitive. Transit Gateway is a hub for many VPCs and on-premises networks with transitive routing. PrivateLink exposes a single service privately to consumers without network-level connectivity, even with overlapping CIDRs.

**Q19. Site-to-Site VPN vs Direct Connect?**
VPN is encrypted IPsec over the internet, quick and cheap, with variable performance. Direct Connect is a dedicated private connection with consistent performance and high bandwidth, but takes weeks to provision and is not encrypted by default. Often DX with a VPN backup.

**Q20. What does Route 53 offer beyond DNS hosting?**
Domain registration, health checks, routing policies (weighted, latency, failover, geolocation, geoproximity, multivalue, IP-based), alias records to AWS resources, private hosted zones and Resolver endpoints for hybrid DNS.

**Q21. Alias record vs CNAME?**
Alias is a Route 53 feature that maps a name to an AWS resource, works at the zone apex, is free for AWS targets and follows target IP changes. CNAME maps a name to another name and cannot be used at the apex.

**Q22. ALB vs NLB vs GWLB?**
ALB is layer 7 for HTTP/HTTPS with content-based routing. NLB is layer 4 for TCP/UDP/TLS with static IPs, very low latency and PrivateLink support. GWLB is layer 3 for routing traffic through third-party virtual appliances.

**Q23. What is CloudFront and how does it help a web app?**
A CDN that caches content at edge locations close to users, reducing latency and origin load, adding TLS, WAF and DDoS protection at the edge, and often reducing data transfer cost.

**Q24. How do you keep an S3 origin private behind CloudFront?**
Origin Access Control plus a bucket policy allowing the CloudFront service principal only for that distribution ARN, with Block Public Access on.

**Q25. How many IPs are usable in a /26 subnet on AWS?**
59. A /26 has 64 addresses and AWS reserves 5 in every subnet.

---

## 4. Part C: Compute and containers

**Q26. How do you choose between EC2 instance families?**
By bottleneck: general purpose (M), compute (C), memory (R/X), storage (I/D), accelerated (P/G/Inf/Trn), burstable (T) for small or spiky workloads. Prefer newer generations and Graviton where software supports ARM, then validate with metrics and Compute Optimizer.

**Q27. Explain EC2 purchase options.**
On-Demand for flexibility; Savings Plans or Reserved Instances for discounted committed baseline usage; Spot for large discounts on interruptible work; Dedicated Hosts/Instances for licensing or compliance; Capacity Reservations to guarantee capacity.

**Q28. What is an Auto Scaling group?**
A group of EC2 instances that maintains a desired count across AZs, replaces unhealthy instances, and scales with policies (target tracking, step, scheduled, predictive), using a launch template.

**Q29. What is user data and what should never go in it?**
A script that runs at first boot to configure the instance. Never put secrets in it, because it can be read via the API; fetch secrets at runtime using the instance role.

**Q30. ECS vs EKS?**
ECS is AWS's simpler orchestrator with no control plane cost or version upgrades. EKS is managed Kubernetes, more powerful and portable with the CNCF ecosystem, but with more operational work (upgrades, add-ons, nodes unless using Auto Mode). Choose based on team skills, portability needs and ops capacity.

**Q31. Fargate vs EC2 for containers?**
Fargate removes server management and bills per task resources. EC2 capacity is needed for GPUs, daemons, special instance types, or can be cheaper at large steady scale with good bin packing.

**Q32. Task role vs task execution role in ECS?**
The execution role is used by ECS to pull images, fetch referenced secrets and write logs. The task role is used by application code to call AWS services.

**Q33. How do pods in EKS get AWS permissions?**
EKS Pod Identity or IRSA, mapping a Kubernetes service account to an IAM role, so each workload gets its own least-privilege temporary credentials.

**Q34. What does the AWS Load Balancer Controller do?**
It provisions and manages ALBs for Kubernetes Ingress resources and NLBs for LoadBalancer Services, including target groups, listeners and certificates.

**Q35. What is a Lambda cold start?**
The extra latency when Lambda creates a new execution environment and runs initialisation code. Reduced with smaller packages, lighter init, SnapStart or Native AOT, more memory, and provisioned concurrency.

**Q36. What limits make Lambda unsuitable for some workloads?**
A maximum execution time of 15 minutes, limited payload sizes, memory and ephemeral storage limits, concurrency quotas, no GPUs, and cold starts. Steady high traffic can also be cheaper on containers.

**Q37. Reserved vs provisioned concurrency?**
Reserved concurrency guarantees and caps a function's concurrency at no extra cost; provisioned concurrency keeps environments pre-initialised to avoid cold starts, at a cost.

**Q38. How do you deploy containers with zero downtime on ECS?**
Rolling updates with minimum healthy 100% and maximum 200%, proper health checks and grace periods, graceful shutdown, and the deployment circuit breaker with rollback; or ECS blue/green with canary or linear traffic shifting and alarm-based rollback.

---

## 5. Part D: Storage and databases

**Q39. S3 vs EBS vs EFS?**
S3 is regional object storage via API; EBS is zonal block storage for one instance; EFS is a regional, shared NFS file system for many instances and containers.

**Q40. What is S3's durability and consistency?**
Designed for eleven nines of durability by storing data across multiple AZs; strong read-after-write consistency for all object operations and listings.

**Q41. How would you reduce S3 storage costs?**
Lifecycle rules to infrequent-access and Glacier classes, Intelligent-Tiering for unknown patterns, expiring noncurrent versions and incomplete multipart uploads, compressing and batching small files, and using Storage Lens to find waste.

**Q42. How do you secure an S3 bucket with sensitive data?**
Block Public Access, ACLs disabled, SSE-KMS with a customer managed key and Bucket Keys, a bucket policy enforcing TLS and limiting principals and VPC endpoints, versioning and Object Lock if required, access logging or CloudTrail data events, and Macie scanning.

**Q43. What is a presigned URL?**
A time-limited URL signed with credentials that lets a holder upload or download a specific object without AWS credentials. Used for direct browser uploads and downloads.

**Q44. RDS Multi-AZ vs read replicas?**
Multi-AZ provides HA with a synchronous standby and automatic failover; the standby is not readable in the instance deployment. Read replicas provide read scaling and cross-Region copies through asynchronous replication, with manual promotion.

**Q45. How does RDS backup and restore work?**
Automated daily snapshots plus transaction logs enable point-in-time restore within the retention period (up to 35 days); manual snapshots persist until deleted. Restores always create a new instance.

**Q46. What is RDS Proxy?**
A managed connection pooler that protects databases from connection storms, speeds failover handling, and supports IAM authentication with credentials from Secrets Manager.

**Q47. Why Aurora?**
Compute separated from a six-way replicated, auto-growing storage layer across three AZs, fast failover, up to 15 low-lag replicas, global databases, cloning, backtracking and Serverless v2.

**Q48. When would you use DynamoDB?**
For key-based access patterns at any scale with predictable low latency, serverless operations and no joins: sessions, idempotency keys, job status, high-volume event data.

**Q49. What is a hot partition in DynamoDB and how do you avoid it?**
When traffic concentrates on one partition key value and exceeds that partition's throughput, causing throttling. Avoid with high-cardinality keys, write sharding with suffixes, and caching for hot reads.

**Q50. GSI vs LSI?**
GSI: different partition key, added anytime, eventually consistent, separate capacity. LSI: same partition key with a different sort key, defined at creation, can be strongly consistent.

**Q51. ElastiCache use cases?**
Caching database results, session storage, rate limiting, leaderboards, pub/sub and distributed locks with Valkey or Redis OSS; simple caching with Memcached.

**Q52. How would you migrate SQL Server to AWS?**
For minimal downtime, DMS full load plus CDC into RDS for SQL Server, or native backup/restore via S3 for simpler cases; validate, cut over by switching connection strings, keep the source for rollback. For licence savings, consider Babelfish for Aurora PostgreSQL with schema conversion.


---

## 6. Part E: Integration and serverless

**Q53. Why use a queue between services?**
To decouple producers from consumers, absorb traffic spikes, retry failed work, and scale consumers independently. The producer is not blocked if the consumer is slow or down.

**Q54. SQS standard vs FIFO?**
Standard: nearly unlimited throughput, at-least-once, best-effort ordering. FIFO: strict ordering per message group and deduplication, with throughput limits.

**Q55. What is the SQS visibility timeout and what happens if it is too short?**
The time a received message is hidden from other consumers. If too short, the message reappears before processing finishes and another consumer processes it again, causing duplicates.

**Q56. What is a DLQ?**
A queue that receives messages that failed processing a set number of times (maxReceiveCount), isolating poison messages for investigation and redrive. Always alarm on DLQ depth.

**Q57. SNS vs SQS vs EventBridge?**
SNS: push pub/sub fan-out. SQS: pull-based queue for work distribution and buffering. EventBridge: event bus with content-based routing to many targets, AWS and SaaS sources, scheduling, pipes and replay.

**Q58. What is fan-out?**
Delivering one event to multiple independent consumers, typically SNS to multiple SQS queues or an EventBridge rule with multiple targets, each consumer having its own retries and DLQ.

**Q59. What is idempotency and how do you implement it?**
Processing the same message more than once has the same effect as once. Implement with an idempotency key stored atomically with the work (unique constraint or conditional write), upserts, and version checks.

**Q60. When do you use Step Functions?**
To orchestrate multi-step workflows with branching, retries, timeouts, parallelism, human approval and compensation, with visible execution history, instead of chaining Lambdas.

**Q61. API Gateway HTTP API vs REST API?**
HTTP API is cheaper and simpler with JWT authorizers. REST API adds usage plans and API keys, request validation and transformation, caching, WAF integration and private endpoints.

**Q62. Kinesis vs SQS?**
Kinesis is an ordered, replayable stream where multiple consumers read independently; SQS is a queue where each message is consumed once and deleted.

---

## 7. Part F: Security, monitoring and cost

**Q63. What is KMS envelope encryption?**
Data is encrypted with a data key; the data key is encrypted by a KMS key and stored with the data. KMS decrypts the data key when authorised; bulk crypto happens locally.

**Q64. Secrets Manager vs Parameter Store?**
Secrets Manager: rotation, cross-account sharing, replication, per-secret cost. Parameter Store: configuration and simple secrets, standard tier free, no built-in rotation.

**Q65. CloudTrail vs Config vs CloudWatch?**
CloudTrail records API activity (who did what). Config records resource configuration history and evaluates compliance. CloudWatch collects metrics and logs, raises alarms and shows dashboards.

**Q66. What does GuardDuty do?**
Continuous threat detection using CloudTrail, VPC Flow Logs, DNS logs and optional sources (S3, EKS, runtime, RDS logins, malware scanning), producing findings like credential exfiltration or crypto mining.

**Q67. WAF vs Shield vs Security Groups?**
WAF filters HTTP requests at layer 7 (SQL injection, XSS, bots, rate limits). Shield protects against DDoS (Standard free, Advanced paid). Security groups are stateful network firewalls on ENIs.

**Q68. Inspector vs Macie?**
Inspector finds software vulnerabilities and network exposure in EC2, container images and Lambda. Macie discovers sensitive data such as PII in S3.

**Q69. How do you monitor a production system on AWS?**
Metrics and alarms on user-facing symptoms (errors, latency percentiles, queue age), structured logs with Logs Insights, distributed tracing with OpenTelemetry/X-Ray, dashboards, synthetic canaries, and on-call routing through SNS or incident tools.

**Q70. What is a CloudWatch Logs Insights query you use often?**
Filtering errors and counting them over time: `filter level = "Error" | stats count(*) by bin(5m)`, or slowest operations with `stats pct(duration, 95) by route`.

**Q71. Top ways to reduce AWS cost?**
Delete idle resources, right-size, schedule non-production off-hours, use Graviton and gp3, Savings Plans for baseline, Spot for interruptible work, storage lifecycle policies, VPC endpoints to reduce NAT costs, CloudFront for egress, and tagging for accountability.

**Q72. Why is NAT Gateway often a surprise cost?**
It charges per hour and per GB processed; traffic from private subnets to AWS services and the internet (image pulls, logs, S3) passes through it unless VPC endpoints are used, and cross-AZ routing adds transfer charges.

**Q73. What are RTO and RPO?**
RTO is maximum acceptable downtime; RPO is maximum acceptable data loss in time. They determine the DR strategy.

**Q74. Name the four DR strategies.**
Backup and restore, pilot light, warm standby, and multi-site active/active, in increasing cost and decreasing RTO/RPO.

---

## 8. Part G: Scenario and design questions

**Q75. Design a highly available file ingestion system for banks.**
Requirements first: file sizes, volume and peaks, latency to results, retention, PII, SFTP support. Design: banks upload via the web app using presigned S3 URLs (multipart for large files) or via AWS Transfer Family SFTP; files land in a versioned, SSE-KMS encrypted bucket under `incoming/{bankId}/{uploadId}/`; GuardDuty Malware Protection scans uploads; an S3 event (or the scan result event) goes to SQS with a DLQ; ECS Fargate workers across three AZs long-poll, claim an idempotency key, stream and validate the file, bulk load into RDS Multi-AZ (via staging tables), and publish `FileLoaded` or `FileRejected` events through an outbox to EventBridge for notifications, audit and reporting. Workers scale on backlog per task with a cap that protects the database; alarms on oldest message age and DLQ depth; Step Functions if the process has several stages or human decisions. Lifecycle rules move raw files to Glacier classes and expire them per retention; Object Lock for audit records; backups copied to another Region and account. Trade-offs: Lambda is simpler but limited to 15 minutes, so containers for big files; standard SQS with idempotency over FIFO for throughput.

**Q76. An EC2 instance in a private subnet can't reach the internet. Why?**
Check, in order: the private subnet's route table has 0.0.0.0/0 to a NAT Gateway; the NAT Gateway is in a public subnet whose route table points to an Internet Gateway, has an Elastic IP and is available; security group outbound rules allow the traffic; NACLs on both subnets allow outbound and inbound ephemeral ports; DNS resolution is enabled in the VPC; and the destination isn't blocked by a firewall. Reachability Analyzer and Flow Logs confirm where it stops. If the target is an AWS service, a VPC endpoint might be intended instead.

**Q77. Your website is slow for users in Asia but fine in Europe. What do you do?**
Measure first (CloudWatch RUM, synthetic canaries from Asian Regions). Add CloudFront to cache static and cacheable content close to users and use the AWS backbone for dynamic requests. If dynamic latency still matters, consider Global Accelerator, or a regional deployment in Asia with latency-based routing and replicated data (Aurora Global Database read replicas, DynamoDB global tables), subject to data residency rules.

**Q78. Your RDS database CPU is at 95% during business hours. What are your options?**
Find the cause first with Performance Insights (top queries, waits). Fix queries and indexes; add caching with ElastiCache for repeated reads; move reporting to read replicas or the data lake; use RDS Proxy if connection churn is the problem; scale up the instance class if still needed; consider Aurora for more readers. Avoid blindly scaling before understanding the workload.

**Q79. Users get intermittent 502 errors from the ALB. How do you investigate?**
A 502 means the ALB got an invalid response or the connection to the target failed. Check ALB access logs and metrics (`HTTPCode_ELB_502_Count`, target errors), target health and recent deployments; look for targets closing connections (keep-alive timeout in the app shorter than the ALB idle timeout is a classic cause), crashes or OOM kills in ECS (stopped task reasons), and security group changes. Fix keep-alive settings, health check grace periods and resource limits.

**Q80. An S3 bucket was made public by mistake. How do you prevent this permanently?**
Enable S3 Block Public Access at the account level, deny changes to it with an SCP, use AWS Config rules with automatic remediation, monitor with Access Analyzer, Macie and Security Hub, serve public content only via CloudFront with OAC, and enforce IaC reviews.

**Q81. Design a serverless image or document processing pipeline.**
Upload to S3 via presigned URL; S3 event to EventBridge; rule starts a Step Functions workflow (or sends to SQS for a Lambda consumer); Lambda functions extract text with Textract, classify with Comprehend or Bedrock, write metadata to DynamoDB, and store outputs in S3; failures go to a DLQ; notifications via SNS. Use idempotency keys, reserved concurrency to protect downstream services, and lifecycle rules for originals.

**Q82. How would you migrate a monolithic ASP.NET Core app from on-premises to AWS?**
Assess dependencies (database, file shares, scheduled jobs, auth). Phase 1: containerise and run on ECS Fargate behind an ALB, move the database to RDS for SQL Server with DMS, files to S3, secrets to Secrets Manager, logs to CloudWatch, set up CI/CD with OIDC and IaC. Make the app stateless (shared data protection keys, distributed cache, out-of-process background jobs). Phase 2: extract hot or independently scaling parts (file processing) into workers with SQS. Use blue/green cutover with DNS and keep rollback options.

**Q83. How would you design for 99.99% availability?**
Multi-AZ everything with static stability, no single points of failure, health checks and automatic replacement, decoupled asynchronous processing, safe deployments with automatic rollback, chaos testing, and probably multi-Region active/active or warm standby with Route 53 ARC for regional failures. Also note that dependencies (identity provider, third-party APIs) must meet the target too, since availability multiplies in series.

**Q84. Lambda functions are overwhelming your SQL database. Fix it.**
Put RDS Proxy in front for pooling; set reserved concurrency or SQS event source maximum concurrency to cap parallelism; introduce a queue to smooth bursts; batch writes; and move hot reads to a cache.

**Q85. How would you give a partner bank private access to your API?**
Expose the API through an NLB as a PrivateLink endpoint service and let the bank create an interface endpoint in its VPC (if on AWS), or use Site-to-Site VPN or Direct Connect via Transit Gateway; add mutual TLS or IAM/JWT authentication, allow-listing, WAF and usage plans for rate limits.

**Q86. Your AWS bill jumped 40% this month. What do you do?**
Open Cost Explorer grouped by service, account, Region and usage type to find the driver; check Cost Anomaly Detection; correlate with deployments and CloudTrail (new resources); common culprits are NAT data processing, data transfer, forgotten instances or databases, log ingestion, CloudTrail data events, or Lambda loops. Fix the cause, then add budgets, tags and alerts to catch it earlier next time.

**Q87. How do you secure secrets for an app running on ECS?**
Store them in Secrets Manager encrypted with KMS, reference them in the task definition `secrets` (fetched with the execution role) or read them at runtime with the task role and caching, enable rotation, restrict access by ARN, never put them in images or plain environment variables, and audit access with CloudTrail.

**Q88. Design a multi-tenant SaaS analytics feature where each bank sees only its data.**
Store data in S3 Iceberg tables partitioned by tenant and date, catalogued in Glue; enforce row and column level permissions with Lake Formation (data filters per bank) or tenant-scoped views; query through Athena or Trino with the bank's context set server-side; cache aggregated results; audit queries via CloudTrail and Lake Formation logs; mask PII columns for analysts.

**Q89. How would you add a generative AI assistant to your product safely?**
Use Amazon Bedrock with a Claude model via an EU (or required geography) inference profile and PrivateLink; implement RAG with Knowledge Bases over product documentation, with server-enforced tenant metadata filters; expose tenant-scoped read-only tools from my API; add Guardrails for prompt attacks, denied topics, PII masking and grounding checks; stream answers with citations; log metadata for audit; build an evaluation set; control cost with model routing, prompt caching and token budgets.

**Q90. You deployed a new version and errors spiked. What now?**
Roll back first (ECS circuit breaker or redeploy the previous task definition, or shift traffic back in blue/green), then investigate with logs, traces and the diff of the release. Afterwards, add a canary or alarm-based automatic rollback and a test that would have caught it. Restore service first, root-cause second.

---

## 9. Talking about your own experience

Interviewers will ask "Tell me about an AWS architecture you worked on." Prepare a 2-minute story using **STAR** (Situation, Task, Action, Result) and be ready to draw it.

Template for your context:

> "I lead a fintech web application where banks upload data files that we ingest, validate and report on. It runs on AWS: the ASP.NET Core and React app runs in containers on EKS behind a load balancer, data is in RDS SQL Server, uploaded files live in S3, permissions are through IAM roles, and we monitor with CloudWatch. I led the onboarding feature: banks upload a file, we detect its structure with an AI service, map and validate fields, and let users resolve issues before submission. I worked on making the flow resumable and auditable: every step is saved, every activity is logged with ids and counts, never member data, and PII is handled carefully, for example when our AI provider's safety gate blocks personal data. If I designed the ingestion from scratch on AWS, I would use presigned uploads to S3, S3 events to SQS with a DLQ, idempotent workers that scale on queue depth, and Step Functions for the multi-step validation, because ..."

Be accurate: only claim what you did; say "I would" for what you designed but did not build. Know the numbers of your system roughly (users, files per day, file sizes, database size, monthly cost drivers).

---

## 10. SAA exam: format and domains

The **AWS Certified Solutions Architect - Associate** (exam code **SAA-C03** at the time of writing; check the official exam page for the current version and guide) validates that you can design secure, resilient, high-performing and cost-optimised architectures on AWS.

Format (verify on the official page before booking):

- About **65 questions** (multiple choice: one correct of four; multiple response: two or more correct of five or more). Some questions are unscored (used to test new questions); you cannot tell which.
- About **130 minutes**.
- Scaled score from 100 to 1,000; passing score around **720**.
- No penalty for guessing: **answer every question**.
- Test centre or online proctored. Valid for three years.

Domains and approximate weights (from the exam guide):

| Domain | Weight | What it covers |
|---|---|---|
| 1. Design Secure Architectures | ~30% | IAM, multi-account, SCPs, federation, network security (SGs, NACLs, endpoints), data protection (KMS, encryption, Secrets Manager), WAF/Shield/GuardDuty/Macie |
| 2. Design Resilient Architectures | ~26% | Decoupling (SQS, SNS, EventBridge), multi-AZ, DR strategies, Auto Scaling, load balancing, Route 53 failover, backups, immutable infrastructure |
| 3. Design High-Performing Architectures | ~24% | Choosing compute, storage, databases, caching, networking for performance; CloudFront, Global Accelerator, read replicas, ElastiCache, DynamoDB, Kinesis, EFS/FSx, S3 performance |
| 4. Design Cost-Optimized Architectures | ~20% | Purchase options, storage classes and lifecycle, right-sizing, serverless, data transfer costs, NAT, Cost Explorer, Budgets |

## 11. How SAA questions are written

Typical structure:

> "A company runs a web application on EC2 instances behind an ALB. The database is a single MySQL instance. During a recent AZ outage, the application was unavailable. **The company wants to improve availability with the LEAST operational overhead.** What should a solutions architect do?"

How to read them:

1. **Find the requirement keywords**: "most cost-effective", "least operational overhead", "highest availability", "lowest latency", "most secure", "minimal changes to the application", "near real-time", "without managing servers". The correct answer is the one that best satisfies **that** qualifier, even if other answers also "work".
2. **Underline constraints**: "must remain in a VPC", "data must not traverse the internet", "can tolerate interruptions", "accessed once a year", "within milliseconds", "existing on-premises Active Directory".
3. **Eliminate** answers that are wrong (break a requirement), then those that are over-engineered or require custom code when a managed feature exists.
4. **Prefer managed, serverless and native features** when the question says least operational overhead.
5. **Beware "plausible but subtly wrong"**: a NAT Gateway for S3 access when a gateway endpoint is better; read replicas for HA; Glacier for "milliseconds access"; Lambda for 2-hour jobs.

Worked example answer: Multi-AZ RDS (managed HA, no app changes). Not "read replica" (not automatic failover), not "self-managed MySQL on EC2 with replication" (operational overhead), not "DynamoDB" (application rewrite).

## 12. Keyword-to-service cheat sheet

| If the question says... | Think... |
|---|---|
| Decouple components, buffer requests, retry | **SQS** |
| Ordering and exactly-once processing | **SQS FIFO** |
| Fan-out to multiple subscribers | **SNS** (+ SQS) |
| Route events by content, SaaS events, schedule | **EventBridge** (Scheduler) |
| Orchestrate workflow, human approval, retries | **Step Functions** |
| Real-time streaming, replay, multiple consumers | **Kinesis Data Streams** (or MSK for Kafka) |
| Load streaming data into S3/Redshift/OpenSearch | **Data Firehose** |
| Serverless compute, event-driven, < 15 minutes | **Lambda** |
| Containers without managing servers | **ECS on Fargate** (or EKS on Fargate) |
| Kubernetes | **EKS** |
| Batch jobs at scale | **AWS Batch** |
| Interruptible, fault-tolerant, cheapest compute | **Spot Instances** |
| Steady state usage, 1-3 years | **Savings Plans / Reserved Instances** |
| Licence per socket/core, compliance hardware | **Dedicated Hosts** |
| Low latency between instances (HPC) | **Cluster placement group**, EFA |
| Static IP for load balancer | **NLB** (or Global Accelerator) |
| Path/host-based routing, HTTP | **ALB** |
| Third-party firewall appliances | **Gateway Load Balancer** |
| Global static anycast IPs, fast regional failover, non-HTTP | **Global Accelerator** |
| Cache static content globally, reduce latency | **CloudFront** |
| Private S3 access from VPC, no NAT | **S3 gateway endpoint** |
| Private access to AWS services / expose service privately | **Interface endpoint / PrivateLink** |
| Connect many VPCs and on-prem | **Transit Gateway** |
| Dedicated private connection, consistent bandwidth | **Direct Connect** |
| Quick encrypted connection to on-prem | **Site-to-Site VPN** |
| DNS routing by latency/location/failover | **Route 53** routing policies |
| Relational, managed, HA | **RDS Multi-AZ** |
| Relational read scaling | **Read replicas** / Aurora replicas |
| MySQL/PostgreSQL, high performance, 15 replicas, global | **Aurora** (Global Database) |
| Variable/unpredictable relational workload | **Aurora Serverless v2** |
| Too many DB connections from Lambda | **RDS Proxy** |
| Key-value, millisecond latency, any scale, serverless | **DynamoDB** |
| Microsecond reads for DynamoDB | **DAX** |
| In-memory cache, sessions | **ElastiCache** (Valkey/Redis) |
| Durable in-memory database | **MemoryDB** |
| Graph relationships | **Neptune** |
| Time series | **Timestream** |
| Search, log analytics | **OpenSearch** |
| MongoDB compatible | **DocumentDB** |
| Data warehouse, BI, complex SQL on large data | **Redshift** |
| SQL directly on S3, serverless | **Athena** |
| ETL, data catalog | **Glue** |
| Fine-grained data lake permissions | **Lake Formation** |
| Object storage, static website, data lake | **S3** |
| Infrequently accessed, millisecond retrieval | **S3 Standard-IA** / **Glacier Instant Retrieval** |
| Archive, retrieval hours, cheapest | **Glacier Flexible Retrieval / Deep Archive** |
| Unknown access patterns | **S3 Intelligent-Tiering** |
| WORM, compliance retention | **S3 Object Lock** (compliance mode), Glacier Vault Lock |
| Copy objects to another Region automatically | **S3 Cross-Region Replication** |
| Faster long-distance uploads to S3 | **S3 Transfer Acceleration** |
| Shared file system for Linux | **EFS** |
| Windows file shares, SMB, AD | **FSx for Windows File Server** |
| HPC file system, S3 integration | **FSx for Lustre** |
| Block storage for one instance, high IOPS | **EBS io2 / gp3** |
| Temporary, very fast local storage | **Instance store** |
| SFTP into S3 | **AWS Transfer Family** |
| Migrate databases with minimal downtime | **DMS** (+ SCT for heterogeneous) |
| Move files online from on-prem | **DataSync** |
| Petabytes offline | **Snowball Edge** |
| Hybrid storage (on-prem cache of S3) | **Storage Gateway** |
| Lift-and-shift servers | **Application Migration Service** |
| Encryption keys, managed | **KMS** |
| Dedicated HSM | **CloudHSM** |
| Rotate database credentials | **Secrets Manager** |
| Config values, cheap | **SSM Parameter Store** |
| Free SSL/TLS certificates | **ACM** |
| SQL injection, XSS, rate limiting | **WAF** |
| DDoS | **Shield** (Advanced for response team/cost protection) |
| Threat detection | **GuardDuty** |
| PII in S3 | **Macie** |
| Vulnerability scanning | **Inspector** |
| Central security findings | **Security Hub** |
| Who made the API call | **CloudTrail** |
| Configuration history, compliance rules | **AWS Config** |
| Metrics, alarms, logs | **CloudWatch** |
| Tracing | **X-Ray** / OpenTelemetry |
| Govern multiple accounts | **Organizations + SCPs**, **Control Tower** |
| SSO for workforce | **IAM Identity Center** |
| User sign-up/sign-in for apps | **Amazon Cognito** |
| Share resources across accounts | **AWS RAM** |
| Central backup policies | **AWS Backup** |
| Server DR with low RPO | **Elastic Disaster Recovery** |
| Recommendations for right-sizing | **Compute Optimizer**, Trusted Advisor |
| Alerts on spend | **AWS Budgets**, Cost Anomaly Detection |
| Generative AI with foundation models | **Bedrock** |
| Build/train/host ML models | **SageMaker AI** |
| Extract text/tables from documents | **Textract** |
| Detect PII/entities/sentiment in text | **Comprehend** |

## 13. Common exam traps

1. **Multi-AZ vs read replica**: Multi-AZ = HA/failover; read replica = read scaling (and cross-Region DR). Aurora replicas can do both (promotion is automatic in Aurora).
2. **Gateway endpoint vs NAT** for S3/DynamoDB: the endpoint is cheaper and private.
3. **CloudFront certificate in us-east-1.**
4. **Alias record at the zone apex**, not CNAME.
5. **Security groups are stateful, NACLs stateless**; to block a specific IP, use a NACL deny (or WAF), because security groups have no deny rules.
6. **VPC peering is not transitive.**
7. **S3 storage class minimum durations** and retrieval times: "retrieve within milliseconds" excludes Glacier Flexible/Deep Archive.
8. **"Least operational overhead"** favours managed/serverless (Fargate, Aurora Serverless, DynamoDB, Lambda, managed rules) over self-managed EC2.
9. **"Most cost-effective"** for interruptible batch = Spot; for steady = Savings Plans; for unknown access = Intelligent-Tiering.
10. **Lambda 15-minute limit**: long jobs need ECS/Batch/Step Functions.
11. **SQS message size**: large payloads via S3 (claim check).
12. **Encryption of existing unencrypted RDS**: snapshot, copy encrypted, restore.
13. **EBS is AZ-bound**; moving across AZs requires a snapshot.
14. **Instance store is ephemeral.**
15. **SCPs do not grant permissions** and do not apply to the management account.
16. **Cross-account access** needs both identity and resource policy (or role assumption).
17. **Global services**: IAM, Route 53, CloudFront are global; most others are regional.
18. **DynamoDB LSIs only at creation**; GSIs any time.
19. **Kinesis vs SQS**: ordering and replay vs simple queueing.
20. **Spot is not for databases or critical single instances.**
21. **"Real-time" vs "near real-time"**: Kinesis Data Streams is real-time; Firehose buffers (near real-time).
22. **Storage Gateway types**: File (NFS/SMB to S3), Volume (iSCSI, cached/stored), Tape (VTL to Glacier).
23. **Cognito user pools vs identity pools**: user pools authenticate app users (sign-in, JWTs); identity pools exchange identities for temporary AWS credentials.
24. **AWS Backup vs snapshots**: Backup for central, cross-account/cross-Region policies and vault lock.

## 14. 6-8 week study plan

Assumes about 8-10 hours per week. If you have less time, stretch to 8 weeks; with more, compress to 6.

| Week | Study (files in this folder) | Hands-on | Practice |
|---|---|---|---|
| 1 | **01 Foundations and IAM**: global infra, shared responsibility, Organizations/SCPs, IAM evaluation, STS, Identity Center, Well-Architected | Project (a): secure account, MFA, budget, Identity Center, CLI profile | Write your own answers to File 01 interview questions; draw policy evaluation from memory |
| 2 | **02 Networking**: VPC, subnets, routes, IGW/NAT, SGs/NACLs, endpoints, peering/TGW/VPN/DX, Route 53, ELB, CloudFront | Project (b): React site on S3 + CloudFront with OAC; build a VPC by hand (then delete) | Draw the three-tier VPC from memory; 20 networking practice questions |
| 3 | **03 Compute**: EC2, purchase options, ASG, ECS, EKS, Lambda, decision guide | Project (c) part 1: build and push an image to ECR, ECS Fargate service behind ALB | Practice questions on compute; explain ECS vs EKS vs Lambda out loud |
| 4 | **04 Storage and Databases**: S3 deep dive, EBS/EFS/FSx, RDS, Aurora, DynamoDB, ElastiCache, DMS, analytics | Project (c) part 2: RDS in private subnets, Secrets Manager, CloudWatch logs | Storage class and database selection drills; 30 practice questions |
| 5 | **05 Integration**: SQS, SNS, EventBridge, Step Functions, API Gateway, Kinesis, patterns | Project (d): S3 -> SQS -> worker -> RDS with DLQ | Practice: decoupling scenarios; explain idempotency and sagas |
| 6 | **06 Security, Monitoring, Cost**: KMS, secrets, WAF/Shield/GuardDuty/Inspector/Macie, CloudTrail/Config, CloudWatch, cost, DR | Add alarms and a dashboard to your project; enable GuardDuty trial; run a Logs Insights query; then Project (f) teardown | First **full-length timed practice exam**; review every wrong answer and why |
| 7 | **07 Architecture and AI**, **08 this file**: cheat sheet and traps | Project (e): Bedrock call; redraw all reference architectures | Second and third full practice exams; target 80%+ consistently |
| 8 (buffer) | Weak domains only; re-read Key takeaways of all files | Optional: rebuild project (c) with CDK | Final practice exam; book the exam when consistently above 80% |

Resources to add (all from AWS, free or low cost): the official exam guide and sample questions on the exam page, **AWS Skill Builder** (official practice question set and exam prep course), AWS Well-Architected Framework whitepaper, and the FAQs of the core services (S3, EC2, VPC, RDS, SQS). Reputable third-party practice exams are useful for volume; prefer ones with explanations.

How to review practice exams (this is where most learning happens):

1. For every wrong **and every guessed** answer, write one line: "Requirement keyword was X; correct service is Y because Z; my answer failed because W."
2. Group mistakes by domain; revisit that file section.
3. Re-take the same practice test only after a week (to avoid memorising answers).

## 15. Exam-day tips

- Read the **last sentence first** (what is being asked), then the scenario.
- Mark long or uncertain questions for review and move on; aim to finish the first pass with 20+ minutes left.
- For multiple-response questions, the number of correct answers is stated; each choice must independently be true.
- When two answers both work, choose the one matching the qualifier (cost, overhead, performance, security).
- Do not overthink edge cases the question does not mention.
- Online proctoring: clear desk, stable internet, ID ready, check in early.

## 16. Key takeaways

- Structure your answers: definition -> why -> when -> trade-off; for design: requirements -> diagram -> walkthrough -> failure -> pillars -> trade-offs.
- Practise the classic scenarios out loud: private subnet without internet, file ingestion design, slow database, 502s, bill spike, multi-tenant isolation, AI assistant.
- Tell your own AWS story accurately with STAR, separating what you built from what you would design.
- The SAA exam tests choosing the best service for a stated requirement; keywords like "least operational overhead" and "most cost-effective" decide between workable options.
- Use the cheat sheet and traps list in the final weeks; take timed practice exams and review every mistake.

