# 07 - Architecture Patterns and AI on AWS

## What you will learn

- How to approach any architecture question with a repeatable method.
- Four reference architectures you can draw and defend: a three-tier web app, containerised microservices on ECS/EKS, a serverless API, and a data pipeline.
- High availability and scalability design steps, including stateless design, multi-AZ, cell-based architecture and graceful degradation.
- Deployment strategies and Infrastructure as Code on AWS.
- A multi-account setup for a growing company.
- AI on AWS: Amazon Bedrock (models including Anthropic Claude, the Converse API, Knowledge Bases for RAG, Agents and AgentCore, Guardrails), vector storage options (OpenSearch Serverless, Aurora/RDS PostgreSQL with pgvector, S3 Vectors), SageMaker AI, and when to call a model provider's API directly vs Bedrock.
- A reference architecture for a secure RAG assistant for a fintech.

## Table of contents

1. A method for any architecture question
2. Reference architecture 1: three-tier web application
3. Reference architecture 2: containerised microservices on ECS or EKS
4. Reference architecture 3: serverless API
5. Reference architecture 4: data pipeline and analytics
6. High availability design steps
7. Scalability design steps
8. Resilience patterns: timeouts, bulkheads, cells, graceful degradation
9. Deployments and Infrastructure as Code
10. Multi-account setup in practice
11. Multi-tenancy for B2B SaaS (banks as tenants)
12. AI on AWS: the landscape
13. Amazon Bedrock fundamentals
14. Calling models: the Converse API and SDKs
15. RAG and Bedrock Knowledge Bases
16. Vector storage options
17. Agents: Bedrock Agents and AgentCore
18. Guardrails and responsible AI
19. Amazon SageMaker AI overview
20. Bedrock vs calling a model provider's API directly
21. Reference architecture 5: secure RAG assistant for a fintech
22. AI cost, latency and evaluation
23. Common mistakes and cost traps
24. Key takeaways
25. Interview questions with model answers

---

## 1. A method for any architecture question

Interviewers rarely want "the right answer"; they want to see **structured thinking and trade-offs**. Use this sequence:

1. **Clarify requirements** (2-5 minutes). Ask:
   - **Functional**: what must it do? Main use cases?
   - **Scale**: users, requests per second, data volume, file sizes, growth.
   - **Latency** and **availability** targets (99.9%? 99.99%?), **RTO/RPO**.
   - **Security and compliance**: PII, data residency, audit.
   - **Constraints**: team skills, existing systems, budget, timeline.
2. **Sketch the high-level design**: clients, entry point (DNS, CDN, WAF, load balancer/API Gateway), compute, data stores, async parts, external integrations.
3. **Walk a request through it** (and a failure through it).
4. **Deep dive** where it matters: data model, scaling the hot path, consistency, idempotency.
5. **Non-functionals** using Well-Architected pillars: security, reliability, performance, cost, operations, sustainability.
6. **Trade-offs and alternatives**: "I chose ECS over EKS because...; if we needed X, I would switch to Y."
7. **Evolution**: what you would build first (MVP) and what later.

Tip: say numbers out loud. "100,000 files per day is about 1.2 per second on average, maybe 20 per second at month-end peak; a queue with 10-50 workers handles that."

## 2. Reference architecture 1: three-tier web application

**Use case:** a classic web app (React SPA + ASP.NET Core API + SQL Server), like your SBFE web app.

```
                     Users (browsers)
                           |
                  Route 53 (app.example.com)
                           |
             CloudFront  +  AWS WAF  +  ACM cert (us-east-1)
              /                                  \
   default & /assets/*                          /api/*, /Onboarding/* (no cache)
              |                                    |
   S3 (React build, private, OAC)           ALB (HTTPS, ACM cert, in public subnets
                                                 or internal via CloudFront VPC origin)
                                                   |
                         +-------------------------+-------------------------+
                         |                         |                         |
                    ECS Fargate task          ECS Fargate task          ECS Fargate task
                     (AZ a, private)           (AZ b, private)           (AZ c, private)
                         |                         |                         |
                         +----------+--------------+-------------+-----------+
                                    |                            |
                   ElastiCache Valkey (sessions, cache)    RDS SQL Server Multi-AZ
                       (private subnets, Multi-AZ)          (isolated subnets, KMS)
                                    |
                    S3 (uploads, SSE-KMS)  <- presigned URLs
                    Secrets Manager (DB creds, API keys), CloudWatch, X-Ray/OTel
```

Key decisions to explain:

- **Stateless app tier**: no in-memory sessions; use Valkey or the database. Any task can serve any request, so scaling and failover are trivial. (Server-rendered Razor Pages with ASP.NET Core data protection: store data protection keys in a shared place such as Redis, S3 or the database, or cookies break when requests hit different tasks.)
- **Multi-AZ everything**: ALB nodes, tasks, RDS standby, cache replicas.
- **Static assets** from S3 via CloudFront (cheap, fast); API through ALB.
- **Uploads** directly to S3 with presigned URLs.
- **Security**: only CloudFront/ALB public; WAF; TLS; private subnets; secrets in Secrets Manager; least-privilege task role.
- **Scaling**: ECS service auto scaling on CPU and requests per target; RDS scale up vertically, read replicas for reports.
- **Background jobs**: move from in-process (Hangfire in-memory) to SQS + worker service or EventBridge Scheduler when running multiple tasks.

Alternatives: Elastic Beanstalk or App Runner/ECS Express Mode for a smaller team; EKS if the platform already exists; Aurora PostgreSQL for new data to cut licence costs.

## 3. Reference architecture 2: containerised microservices on ECS or EKS

**Use case:** several services owned by different teams: Web/BFF, Onboarding, Ingestion, Reporting, Notifications.

```
                         CloudFront + WAF
                               |
                       ALB (host/path routing)
           /onboarding/*         /api/reports/*            /*
                |                     |                     |
        [Onboarding svc]       [Reporting svc]        [Web/BFF svc]
          ECS service            ECS service            ECS service
               \                    |                     /
                \______ Service Connect / VPC Lattice ___/      (service-to-service calls)
                              |
       +----------------------+-------------------------+
       |                      |                         |
  EventBridge bus       SQS queues per consumer     Step Functions
 (domain events:        (ingestion work,            (multi-step workflows:
  FileLoaded,            notifications)              ingestion, onboarding)
  OnboardingSubmitted)        |
                         [Ingestion workers]   [Notification svc]
                              |
   Each service owns its data:  Onboarding -> RDS SQL Server schema/DB
                                Ingestion   -> RDS + S3
                                Reporting   -> Trino/Athena on S3 lake, Redshift
                                Notifications -> DynamoDB (delivery status, idempotency)

   Shared platform: ECR, CodePipeline/GitHub Actions/Azure DevOps with OIDC, CloudWatch,
   OTel collector sidecars, Secrets Manager, KMS, per-service task roles
```

Principles:

- **Database per service** (or at least schema per service with strict ownership). Services communicate through **APIs and events**, not shared tables.
- **Synchronous calls only where needed** (queries the user waits for); everything else asynchronous.
- **Independent deployability**: separate pipelines, ECR repos, task definitions, alarms.
- **Per-service IAM roles and security groups**.
- **Observability**: trace IDs across services, per-service dashboards and SLOs.

ECS vs EKS for this: ECS + Service Connect for an AWS-only, small platform team; EKS + AWS Load Balancer Controller + (optionally) a service mesh or VPC Lattice when the company runs Kubernetes broadly. Be honest that **microservices add operational cost**; for a small team, a **modular monolith** plus a few separately scaled workers (for example the ingestion worker) is often the better starting point.

## 4. Reference architecture 3: serverless API

**Use case:** a low-to-moderate-traffic partner API: banks submit small JSON payloads and query status; traffic is spiky; minimal ops wanted.

```
 Bank systems --(mTLS / JWT)--> API Gateway (HTTP API or REST API with usage plans + WAF)
                                    |
                 +------------------+---------------------+
                 |                                        |
        POST /submissions                          GET /submissions/{id}
                 |                                        |
         Lambda: validate + store                 Lambda: read status
                 |                                        |
          DynamoDB (submissions table,  <-----------------+
          idempotency key, TTL)
                 | DynamoDB Streams
                 v
          EventBridge Pipes (filter: status=NEW) --> Step Functions (process, enrich, notify)
                                                          |
                                                    SNS / SQS / EventBridge events
```

Why serverless here: scales to zero between bursts, no servers to patch, per-request pricing fits spiky low volume, built-in throttling and auth at API Gateway.

Watch: cold starts (use Node.js or .NET Native AOT/SnapStart; provisioned concurrency only if needed), API Gateway timeouts (return 202 for long work), Lambda concurrency limits vs downstream systems, and cost at steady high volume (re-evaluate containers if traffic becomes constant).

## 5. Reference architecture 4: data pipeline and analytics

**Use case:** turn ingested bank files and app data into reports and analytics.

```
 Sources                          Ingest                       Store (data lake)            Consume
 -------                          ------                       -----------------            -------
 Bank files (S3 raw) ------+
 App DB (RDS SQL Server) --+--> DMS CDC / zero-ETL / Glue --> S3 raw zone (as-is, encrypted)
 App events (EventBridge) -+--> Data Firehose --------------> S3 raw zone (JSON, partitioned by date)
                                                                  |
                                         Glue Spark jobs / EMR / dbt on Athena
                                         (clean, dedupe, PII masking, Parquet/Iceberg)
                                                                  v
                                                        S3 curated zone (Iceberg tables / S3 Tables)
                                                                  |
                                    Glue Data Catalog + Lake Formation (column/row permissions)
                                                                  |
                    +--------------------+--------------------+---+-----------------+
                    |                    |                    |                     |
                  Athena          Trino on EMR/EKS     Redshift Serverless     SageMaker / Bedrock
               (ad-hoc SQL)      (heavy federated)    (BI, many users)        (ML, AI on data)
                    |                    |                    |
                         DevExpress reports in the app, QuickSight dashboards

 Orchestration: Step Functions or Amazon MWAA (managed Apache Airflow) schedules the jobs
 Quality: Glue Data Quality rules; failures -> EventBridge -> alerts
```

Key points: **separate storage from compute**, use **open formats** (Parquet, Iceberg), **partition** by date (and maybe bank), **catalog** everything, apply **fine-grained access control** for PII, keep **raw immutable** data so you can reprocess, and **orchestrate** with retries and alerts. Mention that your current `IDataWarehouseService` (Trino/Impala) maps cleanly onto Athena or Trino on EMR/EKS over this lake.

## 6. High availability design steps

**Availability** = percentage of time the system works. Rough downtime per year: 99% ~ 3.65 days, 99.9% ~ 8.8 hours, 99.95% ~ 4.4 hours, 99.99% ~ 53 minutes, 99.999% ~ 5 minutes.

Availability of components **in series multiplies** (a chain of three 99.9% components is about 99.7%). Components **in parallel** (redundant) improve availability: two independent 99% instances give about 99.99%. That is the math behind "run at least two of everything".

Steps:

1. **Eliminate single points of failure**: at least two of every component, in different AZs. Check: one NAT gateway? one instance? one AZ for the DB? a single cron server?
2. **Multi-AZ by default**: ALB across AZs, ECS/ASG spread across AZs, RDS Multi-AZ, ElastiCache Multi-AZ, EFS regional. Managed regional services (S3, SQS, DynamoDB, Lambda) are already multi-AZ.
3. **Health checks and automatic replacement**: ALB target health, ECS/ASG replace unhealthy tasks, Route 53 health checks for regional failover.
4. **Static stability**: design so that when an AZ fails, the remaining AZs **already have enough capacity** without needing to launch new resources (control planes can be slow during big events). For example, run 3 AZs with each at most ~67% utilised, or overprovision slightly.
5. **Stateless compute** with state in managed, replicated stores.
6. **Decouple with queues** so a failing component delays work instead of losing it.
7. **Retries with backoff, timeouts, circuit breakers** (File 05).
8. **Graceful degradation**: if the reporting warehouse is down, the upload path still works; show cached data or "temporarily unavailable" for non-critical features.
9. **Deployment safety**: rolling/blue-green with automatic rollback; most outages are caused by changes.
10. **Regional DR** if RTO/RPO demand it (File 06).
11. **Know your quotas** (service limits) and raise them before you need them.
12. **Test failure**: AWS Fault Injection Service experiments, AZ evacuation drills (Route 53 ARC zonal shift).

## 7. Scalability design steps

**Scalability** = the system can handle more load by adding resources, ideally linearly.

- **Vertical scaling (scale up)**: bigger instance. Simple, limited, often needs downtime. Typical for relational databases.
- **Horizontal scaling (scale out)**: more instances. Needs stateless design and load balancing. Preferred for app tiers.

Steps:

1. **Find the bottleneck** with metrics (CPU, memory, DB connections, locks, queue age).
2. **Make the app tier stateless and horizontally scalable** with auto scaling on the right metric.
3. **Cache aggressively** where data allows: CloudFront for static and cacheable responses, ElastiCache for hot reads, application-level caching.
4. **Offload reads**: read replicas / Aurora readers / reporting on the data lake instead of the OLTP database.
5. **Move slow work off the request path**: queues and workers; return 202.
6. **Batch and stream**: bulk inserts, batch API calls, streaming files instead of loading in memory.
7. **Partition data**: shard by tenant (bank) or key; DynamoDB with good partition keys; separate hot tables.
8. **Use connection pooling**: RDS Proxy or app pools sized correctly.
9. **Protect downstream**: concurrency caps, rate limits, back pressure, load shedding (reject low-priority work under overload).
10. **Load test** before peak (month-end): tools like k6, Locust, or the Distributed Load Testing on AWS solution.

## 8. Resilience patterns

- **Timeouts** on every remote call, shorter than the caller's timeout.
- **Retries** with exponential backoff and jitter, only for transient errors, with budgets.
- **Circuit breaker**: stop calling a failing dependency temporarily.
- **Bulkheads**: isolate resources so one failing part cannot exhaust all (separate thread pools/connection pools per dependency; separate queues and workers per tenant tier; separate ECS services for API and workers).
- **Load shedding and throttling**: protect the system by rejecting excess load early (API Gateway/WAF rate limits, ALB, app-level token bucket).
- **Idempotency** everywhere a retry can happen.
- **Cell-based architecture**: split the system into independent copies ("cells"), each serving a subset of tenants, with a thin routing layer. A failure or bad deployment affects one cell only (limited **blast radius**). AWS uses this internally; for a fintech with many banks, cells per group of banks (or a dedicated cell for very large banks) is an advanced but powerful answer.
- **Shuffle sharding**: assign each tenant to a random combination of workers so a poisonous tenant affects few others.
- **Constant work**: systems that do the same amount of work regardless of load (for example push the full config every minute instead of deltas) are more predictable under stress.

## 9. Deployments and Infrastructure as Code

### Deployment strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Rolling** | Replace instances/tasks in batches | Simple, no extra full environment | Mixed versions during rollout; slower rollback |
| **Blue/green** | New environment (green) alongside old (blue); switch traffic | Instant rollback, test green before switch | Double capacity during deploy; DB schema compatibility needed |
| **Canary** | Send a small % of traffic to new version, then increase | Limits blast radius, real-traffic validation | Needs good metrics and automation |
| **Linear** | Shift traffic in equal steps over time | Gradual | Slower |
| **Feature flags** | Deploy code dark, enable per tenant/user | Decouple deploy from release | Flag debt |

Tools: ECS native blue/green and rolling with circuit breaker, Lambda aliases with weighted traffic, CodeDeploy, ALB weighted target groups, Route 53 weighted records, AppConfig for feature flags (your `Features:` flags in appsettings could move to AppConfig for runtime toggles).

**Database changes with zero downtime**: use **expand and contract**. First deploy backward-compatible schema changes (add nullable column), then deploy code using both, backfill, then remove old columns in a later release. Your SSDT dacpac deployment should never drop something the running version still uses.

### Infrastructure as Code (IaC)

**IaC** means defining infrastructure in code, versioned in git, reviewed in PRs, deployed by pipelines, reproducible across environments.

| Tool | Language | Notes |
|---|---|---|
| **AWS CloudFormation** | YAML/JSON templates | AWS-native, stacks, change sets, drift detection, StackSets for multi-account |
| **AWS CDK** | TypeScript, C#, Python, Java, Go | Generates CloudFormation; high-level constructs (an `ApplicationLoadBalancedFargateService` builds ALB + ECS service + roles). Great fit for a TS/C# team. |
| **Terraform / OpenTofu** | HCL | Multi-cloud, huge ecosystem, state file management |
| **Pulumi** | General-purpose languages | Multi-cloud, code-first |
| **AWS SAM** | YAML (CloudFormation extension) | Serverless apps: Lambda, API Gateway, local testing |

A CDK snippet in TypeScript showing how much a construct does:

```ts
import * as cdk from 'aws-cdk-lib';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as ecsPatterns from 'aws-cdk-lib/aws-ecs-patterns';

export class ApiStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    const vpc = new ec2.Vpc(this, 'Vpc', { maxAzs: 3, natGateways: 1 });
    const cluster = new ecs.Cluster(this, 'Cluster', { vpc, containerInsightsV2: ecs.ContainerInsights.ENHANCED });

    new ecsPatterns.ApplicationLoadBalancedFargateService(this, 'Api', {
      cluster,
      desiredCount: 2,
      cpu: 512,
      memoryLimitMiB: 1024,
      taskImageOptions: {
        image: ecs.ContainerImage.fromRegistry('public.ecr.aws/nginx/nginx:latest'),
        containerPort: 80
      },
      publicLoadBalancer: true,
      circuitBreaker: { rollback: true }
    });
  }
}
```

Pipelines: GitHub Actions or **Azure DevOps** (your repo) with **OIDC** to assume deploy roles, build and scan images, push to ECR, run `cdk deploy`/`terraform apply` with plans reviewed, deploy to dev -> test -> prod accounts with approvals. AWS-native: CodePipeline + CodeBuild.

## 10. Multi-account setup in practice

A setup for a fintech growing from one account:

```
 AWS Organization (management account: billing, Organizations, Control Tower, Identity Center)
 |
 +-- Security OU
 |     +-- Log Archive       (org CloudTrail, Config, VPC Flow Logs, ALB logs; Object Lock)
 |     +-- Audit/Security    (delegated admin: GuardDuty, Security Hub, Inspector, Macie, Detective,
 |                            Access Analyzer, Config aggregator)
 +-- Infrastructure OU
 |     +-- Network           (Transit Gateway, central egress with Network Firewall, Route 53 Resolver,
 |                            Direct Connect / VPN to banks or offices, shared VPC subnets via RAM)
 |     +-- Shared Services   (ECR, CI/CD runners, artefacts, AMI/image pipeline)
 +-- Workloads OU
 |     +-- Prod OU:    sbfe-prod, data-prod
 |     +-- NonProd OU: sbfe-dev, sbfe-test, sbfe-stage, data-nonprod
 +-- Sandbox OU      (individual experimentation, strict budgets and SCPs, auto-cleanup)
 +-- Suspended OU    (closed accounts, deny-all SCP)
```

Controls:

- **IAM Identity Center** with Entra ID/Okta groups -> permission sets per account (ReadOnly in prod for most developers; deploys via pipeline roles only).
- **SCPs**: Region restriction, protect security services and logs, deny root usage, deny public S3, require encryption.
- **RCPs**: data perimeter: only principals in the org can access org resources; enforce HTTPS.
- **Account vending**: new accounts created through Control Tower Account Factory (or AFT with Terraform) with baseline VPC, roles, budgets and tags.
- **Networking**: either one VPC per account connected via Transit Gateway, or **shared VPCs** (VPC sharing with AWS RAM) owned by the network account.
- **Central egress**: internet-bound traffic from workloads goes through a central inspection VPC (Network Firewall) for domain allow-lists, which banks and auditors like.

## 11. Multi-tenancy for B2B SaaS (banks as tenants)

Your platform serves many banks. Tenancy models:

| Model | Description | Isolation | Cost | Ops |
|---|---|---|---|---|
| **Silo** | Separate stack (or account) per tenant | Strongest | Highest | Hardest at scale |
| **Pool** | Shared infrastructure, tenant ID on every row/object | Logical (must be enforced in code and policies) | Lowest | Easiest |
| **Bridge/hybrid** | Shared app tier, separate databases or schemas per tenant; or silo for top-tier banks, pool for others | Medium | Medium | Medium |

Enforcing isolation in a pool model:

- Tenant ID in every table, every S3 key prefix (`incoming/{bankId}/`), every cache key and every log line.
- **Row-level security** in the database where supported (SQL Server RLS, PostgreSQL RLS).
- **Tenant-scoped credentials**: generate scoped STS sessions with **session policies** or **ABAC session tags** (`bankId`) so even a bug cannot read another bank's S3 prefix:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::sbfe-uploads-prod/incoming/${aws:PrincipalTag/bankId}/*"
}
```

- **KMS encryption context** with `bankId` (and per-tenant keys for premium/silo tenants who demand their own keys).
- **Noisy neighbour** controls: per-tenant rate limits, fair queues, per-tenant concurrency caps.
- **Per-tenant cost visibility** (tags for silo resources; metering for pooled usage).

## 12. AI on AWS: the landscape

| Layer | Services | You use it when |
|---|---|---|
| **Applications** | Amazon Q Business / Quick Suite, Amazon Q Developer / Kiro, Amazon Connect AI features | You want ready-made AI assistants for employees or developers |
| **Model access and app building** | **Amazon Bedrock** (models, Knowledge Bases, Agents, AgentCore, Guardrails, Flows, evaluations, batch inference) | You build your own generative AI features using foundation models through an API |
| **Build/train/host your own models** | **Amazon SageMaker AI** (training, tuning, hosting endpoints, JumpStart model hub, HyperPod clusters) | You train or fine-tune models, host open-weight models yourself, or run classic ML |
| **Infrastructure** | EC2 GPU instances (P, G), **Trainium**, **Inferentia**, EKS/ECS with GPUs | Full control over training/serving stacks |
| **Specialised AI services** | Textract (documents/OCR), Comprehend (NLP, PII detection), Transcribe, Translate, Polly, Rekognition | A specific task where a purpose-built API is simpler and cheaper than an LLM |

For your goal (deploy AI apps on AWS), **Bedrock** is the centre.

Note for fintech file ingestion: **Amazon Textract** extracts text, tables and forms from PDFs and scans; **Amazon Comprehend** can detect PII entities in text. Combined with Bedrock, these build document-understanding pipelines.


## 13. Amazon Bedrock fundamentals

### What Bedrock is

**Amazon Bedrock** is a fully managed service that gives you **API access to many foundation models (FMs)** from different providers, plus the building blocks for generative AI applications, **without managing any infrastructure**.

Key properties:

- **Serverless**: no GPUs or endpoints to manage for on-demand use.
- **Choice of models** through one API: **Anthropic Claude** (the Opus, Sonnet and Haiku families), **Amazon Nova** (text, multimodal, image and video generation, speech), **Meta Llama**, **Mistral**, **Cohere** (Command, Embed, Rerank), **DeepSeek**, **Qwen**, **OpenAI open-weight models**, **AI21**, **Stability AI**, **Writer**, **TwelveLabs** and more. The list changes often; check the Bedrock model catalogue for your Region.
- **Security and privacy**: your prompts and outputs are **not used to train the base models** and are not shared with model providers; data stays in your chosen Region (or the geography of a cross-Region inference profile); encryption with KMS; **PrivateLink** (interface VPC endpoint) so calls never cross the internet; IAM controls per model; CloudTrail logging; model invocation logging (optional) to S3/CloudWatch for audit.
- **Compliance**: Bedrock is in scope for many compliance programmes (check AWS Artifact and the services-in-scope list for your framework).
- **Integrated features**: Knowledge Bases (RAG), Agents and AgentCore, Guardrails, Prompt Management, Flows, model evaluation, batch inference, fine-tuning/customisation for some models, model distillation, intelligent prompt routing, prompt caching.

### Key concepts

- **Model ID**: identifies a specific model version (for example an Anthropic Claude model ID beginning with `anthropic.`). Copy the exact ID from the Bedrock console's model catalogue; IDs and available versions change.
- **Inference profiles (cross-Region inference)**: an ID with a geographic prefix (such as `us.`, `eu.`, `apac.`) or `global.` routes your requests across several Regions in that geography (or globally) for higher throughput and availability. Newer models are often available **only** through inference profiles. For data residency, choose a **geographic** profile (for example EU) rather than global, and check where data may be processed.
- **Model access**: Bedrock enables serverless models for use by default in most cases now, but some providers (including Anthropic) require a **one-time use-case form** before first use, and organisations often restrict models with IAM or SCPs. If you get an access error, check the **Model access** page.
- **Pricing model**:
  - **On-demand**: per **input token** and **output token** (and per image/second for media models). Output tokens cost more than input tokens.
  - **Batch inference**: submit many prompts in a file in S3, get results later, at a discount.
  - **Provisioned Throughput**: reserved model units for guaranteed throughput (and required for some custom models).
  - **Service tiers**: some models offer priority and flex tiers with different price/latency trade-offs.
  - **Prompt caching**: cached input tokens are billed at a reduced rate.
  - Always check the Bedrock pricing page; per-token prices differ by model and Region.
- **Tokens**: models read and write **tokens** (pieces of words; a rough rule is about 3-4 characters of English per token). Cost and context limits are in tokens.
- **Context window**: maximum tokens (input + output) a model can handle in one request. Modern Claude models have very large context windows (hundreds of thousands up to around a million tokens on recent models); still, sending more context costs more and can be slower.
- **Quotas**: tokens per minute and requests per minute per model per Region. Plan for throttling (429/`ThrottlingException`) with retries and backoff, and request increases for production.

## 14. Calling models: the Converse API and SDKs

### The Converse API

Bedrock offers two runtime APIs:

- **InvokeModel**: send the provider's native JSON request body (different per model family).
- **Converse / ConverseStream**: a **unified, model-agnostic** message format (system prompt, messages with roles, content blocks, tool use, inference config). Switching models is mostly changing the model ID. **Prefer Converse** for new code.

CLI:

```bash
aws bedrock-runtime converse \
  --region eu-west-1 \
  --model-id "<model-or-inference-profile-id-from-console>" \
  --system '[{"text":"You are a concise assistant for a bank data platform."}]' \
  --messages '[{"role":"user","content":[{"text":"Explain what a dead-letter queue is in two sentences."}]}]' \
  --inference-config '{"maxTokens":300}'
```

Node.js / TypeScript (AWS SDK v3, `@aws-sdk/client-bedrock-runtime`):

```ts
import { BedrockRuntimeClient, ConverseCommand } from '@aws-sdk/client-bedrock-runtime';

const client = new BedrockRuntimeClient({ region: 'eu-west-1' });

export async function explain(question: string): Promise<string> {
  const response = await client.send(
    new ConverseCommand({
      modelId: process.env.BEDROCK_MODEL_ID, // e.g. an EU inference profile ID for a Claude model
      system: [{ text: 'You are a concise assistant for a bank data platform. Never invent data.' }],
      messages: [{ role: 'user', content: [{ text: question }] }],
      inferenceConfig: { maxTokens: 1024 }
    })
  );
  const blocks = response.output?.message?.content ?? [];
  return blocks.map((b) => b.text ?? '').join('');
}
```

.NET (`AWSSDK.BedrockRuntime`):

```csharp
using Amazon;
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;

var client = new AmazonBedrockRuntimeClient(RegionEndpoint.EUWest1);

var request = new ConverseRequest
{
    ModelId = Environment.GetEnvironmentVariable("BEDROCK_MODEL_ID"),
    System = [ new SystemContentBlock { Text = "You are a concise assistant for a bank data platform." } ],
    Messages =
    [
        new Message
        {
            Role = ConversationRole.User,
            Content = [ new ContentBlock { Text = "Explain what a dead-letter queue is in two sentences." } ]
        }
    ],
    InferenceConfig = new InferenceConfiguration { MaxTokens = 1024 }
};

var response = await client.ConverseAsync(request);
Console.WriteLine(response.Output.Message.Content[0].Text);
Console.WriteLine($"Tokens in/out: {response.Usage.InputTokens}/{response.Usage.OutputTokens}");
```

IAM permission for the calling role (scope to the models you allow):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/anthropic.*",
      "arn:aws:bedrock:eu-west-1:123456789012:inference-profile/*"
    ]
  }]
}
```

(The Converse and ConverseStream APIs are authorised with the `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` actions. When using a cross-Region inference profile, the role needs permission on the profile **and** on the underlying foundation model in each Region the profile can route to; the wildcard Region above covers that. Tighten as needed.)

### Streaming

For chat UIs, use **ConverseStream** (or InvokeModelWithResponseStream) to receive tokens as they are generated, and forward them to the browser via server-sent events or WebSockets (SignalR in ASP.NET Core). Users see output immediately instead of waiting for the whole answer.

### Tool use (function calling)

With Converse you can pass a **toolConfig** listing tools (name, description, JSON schema). The model may answer with a **toolUse** block ("call `getFileStatus` with `{fileId: 'f-981'}`"); your code runs the function and sends back a **toolResult**; the model continues. This is how you let an assistant look up real data (file status, validation errors) safely through APIs you control, instead of giving it database access.

### Anthropic's SDK on Bedrock

Anthropic also publishes Bedrock clients in its own SDKs, which use the same Messages API shape as Anthropic's direct API. For example, in TypeScript the `@anthropic-ai/bedrock-sdk` package provides an `AnthropicBedrockMantle` client (constructed with an AWS Region) and in .NET the `Anthropic.Bedrock` package provides `AnthropicBedrockMantleClient`; Claude model IDs on that endpoint take an `anthropic.` prefix (for example `anthropic.claude-opus-5-5`). This is handy if you want code that can switch between Anthropic's API and Bedrock with minimal change, or need Claude-specific features as soon as they ship. Check the Anthropic Bedrock documentation for current details and which models each Bedrock endpoint serves.

## 15. RAG and Bedrock Knowledge Bases

### Why RAG

LLMs know only what they were trained on and do not know your private data (your mapping documents, PRDs, support articles, bank-specific rules). Fine-tuning is expensive and slow to update. **RAG (Retrieval-Augmented Generation)** fixes this at query time:

1. **Ingest**: split your documents into **chunks**, turn each chunk into a vector with an **embedding model**, store vectors + text + metadata in a **vector store**.
2. **Retrieve**: when a user asks a question, embed the question, find the most similar chunks (**semantic search**, often combined with keyword search = **hybrid search**, optionally **re-ranked**).
3. **Generate**: send the question **plus the retrieved chunks** to the LLM with instructions to answer only from them and **cite sources**.

**Embedding**: a list of numbers (a vector, for example 1,024 dimensions) representing the meaning of text; similar meanings are close together. Embedding models on Bedrock include **Amazon Titan Text Embeddings**, **Cohere Embed** and Amazon Nova multimodal embeddings.

**Analogy:** an open-book exam. The model is a smart student; RAG hands it the right pages of the textbook for each question, so it does not have to remember everything or make things up.

```
 INGESTION                                       QUERY
 S3 docs (PDF, DOCX, HTML, CSV, MD)              User question
     |                                                |
 parse + chunk (fixed, semantic, hierarchical)   embed question
     |                                                |
 embedding model (Titan / Cohere)                vector search (+ keyword, metadata filters)
     |                                                |
 vector store  <--------------------------------  top-k chunks (+ rerank)
 (OpenSearch Serverless / Aurora pgvector /           |
  S3 Vectors / others)                           LLM (Claude) with prompt: "answer only from context,
                                                  cite sources" + guardrails
                                                      |
                                                 answer + citations
```

### Bedrock Knowledge Bases

**Bedrock Knowledge Bases** is a **managed RAG pipeline**:

- **Data sources**: S3, web crawler, Confluence, SharePoint, Salesforce, custom (push documents via API).
- **Parsing**: default parser, or advanced parsing with foundation models or **Bedrock Data Automation** for complex PDFs with tables and images.
- **Chunking strategies**: fixed size, hierarchical, semantic, none, or custom via a Lambda function.
- **Embeddings**: choose the embedding model.
- **Vector stores**: **OpenSearch Serverless** (can be created for you), **Aurora PostgreSQL (pgvector)**, **S3 Vectors**, Amazon Neptune Analytics (GraphRAG), plus partners like Pinecone, Redis Enterprise Cloud and MongoDB Atlas.
- **Structured data**: a knowledge base can also connect to structured stores (for example Redshift) and turn natural-language questions into SQL.
- **APIs**:
  - `Retrieve`: returns relevant chunks (you call the model yourself).
  - `RetrieveAndGenerate`: retrieves and generates an answer with citations in one call.
- **Metadata filtering**: restrict retrieval by attributes (for example `bankId`, `documentType`, `version`), which is essential for multi-tenant isolation.
- **Sync**: ingestion jobs re-index changed documents.

```bash
aws bedrock-agent-runtime retrieve-and-generate \
  --input '{"text":"Which fields are required for the loans dataset?"}' \
  --retrieve-and-generate-configuration '{
    "type": "KNOWLEDGE_BASE",
    "knowledgeBaseConfiguration": {
      "knowledgeBaseId": "KB12345678",
      "modelArn": "<model-or-inference-profile-arn>",
      "retrievalConfiguration": {
        "vectorSearchConfiguration": {
          "numberOfResults": 5,
          "filter": { "equals": { "key": "dataset", "value": "loans" } }
        }
      }
    }
  }'
```

Managed Knowledge Bases vs building RAG yourself (LangChain/LlamaIndex/Semantic Kernel + your own vector DB): managed is faster to build and operate; DIY gives full control over chunking, retrieval logic, hybrid scoring and costs. Many teams start managed and customise later.

### RAG quality tips

- **Chunking matters**: chunks too small lose context; too large dilute relevance. Keep headings with chunks; use hierarchical chunking for long structured documents.
- **Hybrid search + reranking** often beats pure vector search, especially for codes, IDs and field names (like `LoanAmount`, `MDR`).
- **Metadata** for filtering by tenant, product, version and date.
- **Instructions**: "Answer only from the provided context. If the answer is not there, say you don't know." Return **citations**.
- **Evaluate**: build a test set of questions with expected answers and measure retrieval and answer quality (Bedrock has RAG evaluation features; or use your own scripts and LLM-as-judge).

## 16. Vector storage options

| Option | What it is | Strengths | Watch out for | Choose when |
|---|---|---|---|---|
| **Amazon OpenSearch Serverless** (vector search collection) | Managed search engine with k-NN vector search | Hybrid search (keyword BM25 + vectors), filtering, scale, rich search features; default for Knowledge Bases | Serverless has a minimum capacity cost even when idle (OCUs); learning curve | You need hybrid search, high query volume, search features, logs + vectors |
| **Amazon OpenSearch Service** (managed clusters) | Same engine on provisioned clusters | Full control, can be cheaper at steady scale | You size and manage the cluster | Existing OpenSearch users, steady high load |
| **Aurora PostgreSQL / RDS for PostgreSQL with pgvector** | `pgvector` extension adds a vector column type and indexes (HNSW, IVFFlat) | Vectors live next to relational data; **SQL joins and filters, transactions**, familiar ops, row-level security for tenants | Very large vector sets need tuning; scaling is DB scaling | You already use PostgreSQL, data is relational, moderate scale, want one database |
| **Amazon S3 Vectors** | Vector buckets and vector indexes in S3, queried via API | **Very low storage cost**, massive scale, no infrastructure, integrates with Knowledge Bases and can tier with OpenSearch | Query latency higher than in-memory engines (sub-second rather than milliseconds); fewer search features | Large, infrequently queried corpora, cost-sensitive RAG, archives of embeddings |
| **Amazon MemoryDB / ElastiCache (Valkey) vector search** | In-memory vector search | Lowest latency | Memory cost | Real-time, latency-critical similarity (fraud, recommendations) |
| **Amazon DocumentDB / Neptune Analytics** | Vector search in document/graph databases | Fit for those data models; GraphRAG with Neptune | Niche | You already use them, or need graph-enhanced retrieval |
| **Partners** (Pinecone, MongoDB Atlas, Redis Enterprise) | External managed vector DBs | Features, familiarity | Data leaves AWS account boundary; separate contracts | Already standardised on them |

A neat 2026 answer: "For a new RAG feature I'd start with Bedrock Knowledge Bases on **S3 Vectors** for low cost, or **Aurora PostgreSQL pgvector** if the data is relational and I need tenant filters with RLS; I'd move to **OpenSearch Serverless** when I need hybrid keyword + semantic search at high query volume."

pgvector example (Aurora PostgreSQL):

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE doc_chunk (
  id         bigserial PRIMARY KEY,
  bank_id    text NOT NULL,
  doc_id     text NOT NULL,
  content    text NOT NULL,
  embedding  vector(1024) NOT NULL
);
CREATE INDEX ON doc_chunk USING hnsw (embedding vector_cosine_ops);

-- top 5 chunks for one bank, by cosine distance
SELECT doc_id, content
FROM doc_chunk
WHERE bank_id = $1
ORDER BY embedding <=> $2      -- $2 = query embedding
LIMIT 5;
```

## 17. Agents: Bedrock Agents and AgentCore

An **AI agent** is an LLM that can **decide which actions to take** (call tools/APIs, query knowledge bases, ask for clarification) in a loop until it completes a task. Example: "Find why bank 0042's last file was rejected and draft an email explaining the fix" -> agent calls `getLatestFile(bankId)`, then `getValidationErrors(fileId)`, then searches the mapping docs knowledge base, then drafts the email.

**Bedrock Agents** (managed, configuration-based):

- Define instructions, attach **action groups** (OpenAPI schema or function definitions backed by Lambda, or return control to your app), attach **knowledge bases**, and optionally **guardrails**.
- Bedrock runs the reasoning loop (orchestration), keeps session memory, and supports **multi-agent collaboration** (a supervisor agent delegating to specialist agents) and code interpretation.
- Good for: standard tool-using assistants with minimal code.

**Amazon Bedrock AgentCore** (for production agents built with any framework):

- A set of services to **deploy and operate agents securely at scale**, working with any framework (Strands Agents, LangGraph, CrewAI, LlamaIndex, OpenAI Agents SDK, Claude Agent SDK) and any model (on Bedrock or elsewhere):
  - **Runtime**: serverless hosting for agents with session isolation and long-running sessions.
  - **Memory**: short- and long-term memory.
  - **Gateway**: turns APIs and Lambda functions into **MCP (Model Context Protocol)** compatible tools.
  - **Identity**: agent identity and access to third-party services (OAuth) on behalf of users.
  - **Code Interpreter** and **Browser** tools in sandboxes.
  - **Observability**: traces and metrics of agent steps (OpenTelemetry, CloudWatch).
  - **Policy** and **Evaluations** for controlling and testing agent behaviour.
- Good for: custom agents with your own code and framework that you want to run with enterprise security and observability.

**Strands Agents** is AWS's open-source, model-driven agent SDK (Python and TypeScript) that pairs naturally with AgentCore.

Design advice: **start without an agent**. Many "agent" ideas are better as a fixed workflow (Step Functions calling Bedrock at specific steps) or a single LLM call with RAG. Use an agent when the steps genuinely cannot be known in advance. Agents cost more (several model calls per task), are slower and harder to test.

## 18. Guardrails and responsible AI

**Bedrock Guardrails** apply configurable safety and privacy policies to inputs and outputs, for any model (also via the standalone `ApplyGuardrail` API for models outside Bedrock):

- **Content filters**: hate, insults, sexual, violence, misconduct, **prompt attacks** (jailbreaks, prompt injection), with adjustable strength, for text and images.
- **Denied topics**: for example "investment advice" or "legal advice" for a data platform assistant.
- **Word filters**: profanity and custom words.
- **Sensitive information filters**: detect **PII** (names, emails, phone numbers, account numbers, SSNs, card numbers...) and **block or mask** it in inputs and/or outputs; custom regex for your own identifiers.
- **Contextual grounding checks**: detect answers that are not supported by the provided sources or not relevant to the question (reduces hallucinations in RAG).
- **Automated Reasoning checks**: use formal logic to verify answers against rules you define (for example policy documents), useful in regulated domains.

Attach a guardrail to Converse calls, Knowledge Base queries and Agents.

Responsible AI practices for a fintech:

- **Data minimisation**: do not send raw member data to models unless necessary; mask PII first (Guardrails, Comprehend, or your own redaction). Your NX1 safety-gate experience (PII detected -> blocked; retry without the attachment line, with redacted values) is exactly this kind of control.
- **Human in the loop** for consequential decisions (approve/reject data, credit decisions); the model suggests, humans decide, and you log both.
- **Audit**: enable **model invocation logging** (to S3/CloudWatch, encrypted, with retention) where policy allows, and log your own request metadata (who asked, which documents were retrieved, which model, token counts), not the sensitive content unless required.
- **Evaluation and monitoring**: offline test sets before release, online monitoring of quality, refusals, latency and cost.
- **Prompt injection defence**: treat retrieved documents and user files as untrusted data; never let model output directly execute privileged actions without validation and authorisation checks.
- **Explainability**: cite sources; show confidence or "not found" honestly.

## 19. Amazon SageMaker AI overview

**Amazon SageMaker AI** is the platform for building, training, tuning and deploying **machine learning models**, including hosting your own open-weight LLMs.

- **SageMaker Studio / Unified Studio**: IDE and notebooks; the next-generation SageMaker brings data, analytics and AI together.
- **Training jobs**: managed training on CPU/GPU/Trainium, with Spot (managed spot training) to cut cost. **HyperPod** for large-scale, resilient distributed training clusters.
- **JumpStart**: a hub of pre-trained models (including open-weight LLMs) you can deploy or fine-tune with a few clicks.
- **Inference options**: real-time endpoints (always on, instances billed per hour), **serverless inference** (scales to zero, cold starts), **asynchronous inference** (large payloads, queue-based), **batch transform** (offline scoring), inference components (multiple models per endpoint).
- **MLOps**: Pipelines, Model Registry, Model Monitor (drift), Clarify (bias and explainability), Feature Store.
- **Classic ML** use cases in fintech: fraud scoring, anomaly detection in submitted data, forecasting, classification of records. Often XGBoost or similar, not LLMs.

**Bedrock vs SageMaker** for generative AI: Bedrock when you want to **use** managed foundation models via API (most app teams). SageMaker when you need to **train, fine-tune deeply or self-host** specific models (open-weight, custom architectures), control the serving stack, or run classic ML. Bedrock also supports importing some custom/open-weight models (**Custom Model Import**) and fine-tuning some models, which narrows the gap.

## 20. Bedrock vs calling a model provider's API directly

You can call Claude through **Anthropic's API directly**, through **Amazon Bedrock**, or through other clouds. How to decide:

| Factor | Bedrock | Provider's API directly (e.g. Anthropic API) |
|---|---|---|
| **Security and network** | Stays in your AWS account boundary; IAM auth (no API keys to store), PrivateLink, KMS, CloudTrail | Internet egress to the provider; API keys or workload identity federation to manage |
| **Compliance and procurement** | Covered by your AWS agreement, BAA/compliance programs, data residency per Region/geography; billing on the AWS invoice (can count toward AWS commitments) | Separate vendor contract and security review; provider's own data policies and regions |
| **Model choice** | Many providers behind one API (easy to compare/switch) | One provider's models |
| **Feature timing** | New models and features usually arrive on Bedrock too, sometimes with a delay or differences | Newest provider features first (beta tools, new API capabilities) |
| **AWS integrations** | Knowledge Bases, Agents/AgentCore, Guardrails, Step Functions integration, CloudWatch metrics, batch inference | You integrate yourself (or use the provider's own tooling) |
| **Quotas and throughput** | AWS quotas per account/Region, cross-Region inference, provisioned throughput | Provider rate limits and tiers |
| **Pricing** | Per-token pricing set by AWS per model (check pricing page) | Provider's per-token pricing (check provider's pricing page) |
| **Portability** | Converse API works across models but is AWS-specific | Provider SDK portable across clouds that host the provider |

**Rule of thumb:** if your workload already runs on AWS and handles regulated data (your case), **Bedrock is the default** for security, compliance and procurement reasons. Call the provider directly when you need a feature not yet available on Bedrock, want the provider's newest capabilities immediately, or your organisation already has a direct contract and approved data path. A thin internal abstraction (like your `IDataWarehouseService` pattern, but for LLMs) lets you switch, and Anthropic's SDK offers clients for both its own API and Bedrock with the same request shape.

## 21. Reference architecture 5: secure RAG assistant for a fintech

**Use case:** an assistant inside your web app that helps bank users and internal analysts understand mapping rules, validation errors and onboarding steps, citing documentation, without leaking other banks' data.

```
  Browser (React)  --HTTPS-->  CloudFront + WAF --> ALB --> ASP.NET Core API (ECS, private subnets)
                                                              |  1. authN (Auth0), authZ (bank, role)
                                                              |  2. rate limit per user/bank
                                                              |  3. build request with bankId filter
                                                              v
                                            +-----------------+------------------+
                                            |                                    |
                          Bedrock Knowledge Base (Retrieve,               App tools (via code, not the model):
                           metadata filter: bankId in {bankId,"shared"})   getFileStatus, getValidationErrors
                                            |                              (read-only, tenant-scoped APIs)
                     Vector store: S3 Vectors or Aurora pgvector                    |
                     Source docs: S3 (mapping docs, PRDs, FAQs), KMS                 |
                                            |                                    |
                                            +----------------+-------------------+
                                                             v
                                   Bedrock Converse (Claude via EU inference profile)
                                   + Guardrail: PII masking, denied topics, prompt-attack filter,
                                     contextual grounding check
                                                             |
                                   Streamed answer with citations -> SignalR/SSE -> browser
  Networking: VPC interface endpoints for bedrock-runtime and bedrock-agent-runtime (PrivateLink); no NAT needed
  Security: task role allows only bedrock:InvokeModel* on approved models + Retrieve on this KB; SCP restricts models/Regions
  Audit: app logs (user, bank, question id, doc ids, model, tokens, latency) -> CloudWatch; invocation logging per policy
  Cost/quality: prompt caching for the system prompt, Haiku-class model for simple Q&A routing, offline eval set in CI
```

Decisions to defend:

- **Tenant isolation at retrieval** (metadata filters added by the server, never by the client).
- **Tools are your APIs**, executed server-side with the user's permissions, not database access for the model.
- **Guardrails** both on input (prompt attacks, PII) and output (PII masking, grounding).
- **Private connectivity** and **least-privilege IAM** for Bedrock.
- **Region/geography** chosen for data residency.
- **Evaluation** set and monitoring for quality and cost.

## 22. AI cost, latency and evaluation

Cost levers:

- **Pick the smallest model that meets quality** for each task (routing: a fast, cheap model for classification or simple answers; a stronger model for complex reasoning). Bedrock **intelligent prompt routing** can route between models in a family automatically.
- **Reduce tokens**: concise system prompts, retrieve fewer but better chunks, summarise long histories, cap `maxTokens`.
- **Prompt caching**: reuse long, stable prefixes (system prompt, tool definitions, large documents) at a reduced input price and lower latency.
- **Batch inference** for offline jobs (for example classify last month's rejected rows) at a discount.
- **Provisioned throughput** only for steady, high, predictable volume.
- **Cache answers** for repeated questions (semantic cache keyed by embedding similarity, with care for tenant isolation).
- **Monitor** token usage per feature/tenant (CloudWatch metrics from Bedrock, plus your own logging) and set budgets.

Latency levers: streaming responses, smaller/faster models, shorter outputs, cross-Region inference for capacity, prompt caching, parallel retrieval, keeping the vector store close (same Region).

Evaluation: build a **golden dataset** (questions + expected answers/sources), measure retrieval (did we fetch the right chunks?) and generation (correct, grounded, complete, safe), run it in CI on prompt/model changes, and use human review for high-stakes outputs. Bedrock **model evaluation** and **RAG evaluation** jobs (automatic, LLM-as-a-judge, or human) help compare models and settings.

## 23. Common mistakes and cost traps

1. **Single-AZ "HA"**, or a single NAT/instance hidden in an otherwise redundant design.
2. **Stateful app servers** (in-memory sessions, local file storage, in-memory job queues) that break scaling and deployments.
3. **Microservices too early**: distributed complexity without the team size to justify it.
4. **Shared database across services** with everyone writing to everyone's tables.
5. **No IaC**: snowflake environments that cannot be recreated in DR.
6. **Deployments without automatic rollback** or schema changes that break the running version.
7. **Ignoring quotas** (Lambda concurrency, Bedrock tokens per minute, EC2 vCPU limits) until production peak.
8. **Sending PII or entire files to an LLM** without need, masking or approval; no guardrails.
9. **Letting the client choose tenant filters** in RAG (data leakage between banks).
10. **Using the biggest model for everything**; unbounded `maxTokens`; no caching; agents where a single call would do.
11. **OpenSearch Serverless collections left running** for experiments (minimum capacity is billed even when idle).
12. **SageMaker real-time endpoints left running** after demos (billed per instance hour).
13. **No evaluation set**, so prompt or model changes silently reduce quality.
14. **Treating model output as trusted input** to privileged actions (prompt injection risk).

## 24. Key takeaways

- Answer architecture questions with a method: requirements, high-level design, request and failure walkthrough, deep dive, Well-Architected pillars, trade-offs, evolution.
- Know four reference designs by heart: three-tier web (CloudFront, ALB, ECS, RDS Multi-AZ), microservices (ECS/EKS, events, database per service), serverless API (API Gateway, Lambda, DynamoDB, Step Functions) and data lake (S3, Glue, Athena/Trino, Redshift).
- HA: no single points of failure, multi-AZ, health checks, static stability, stateless compute, queues, graceful degradation. Scalability: scale out stateless tiers, cache, offload reads, move work to async, partition, protect downstream.
- Use IaC and safe deployment strategies (blue/green, canary, circuit breakers, expand-and-contract schema changes).
- Multi-account with Organizations, Control Tower, Identity Center, SCPs/RCPs, central logging and security accounts.
- Multi-tenancy: silo, pool, bridge; enforce tenant isolation with prefixes, RLS, ABAC session tags and KMS encryption context.
- Bedrock gives managed access to many models (including Claude) with IAM, PrivateLink and no training on your data; prefer the Converse API; use inference profiles; mind quotas and token costs.
- RAG = retrieve relevant chunks + generate grounded answers; Knowledge Bases manage the pipeline; choose OpenSearch Serverless, Aurora pgvector or S3 Vectors for vectors based on search needs, data model and cost.
- Agents (Bedrock Agents, AgentCore) only when steps cannot be fixed in advance; Guardrails for safety and PII; evaluation sets for quality.
- On AWS with regulated data, Bedrock is the default; call a provider directly for features not yet on Bedrock or existing direct contracts.

## 25. Interview questions with model answers

**1. How do you approach a system design question?**
Clarify functional and non-functional requirements and constraints, estimate scale, sketch the high-level architecture, walk through a request and a failure, deep dive into the critical part, cover security, reliability, performance, cost and operations, then discuss trade-offs and how it would evolve.

**2. Design a highly available web application on AWS.**
Route 53 and CloudFront with WAF in front; an ALB across three AZs; stateless ECS Fargate tasks in private subnets with auto scaling; sessions in ElastiCache; RDS Multi-AZ in isolated subnets; S3 for files with presigned URLs; secrets in Secrets Manager; NAT per AZ and VPC endpoints; CloudWatch alarms; IaC; blue/green deployments with rollback; backups copied to another Region.

**3. What is static stability?**
Designing so the system keeps working through a failure without needing to make changes, such as launching new capacity, during the failure. For example, running enough capacity in each AZ so that losing one AZ does not overload the others.

**4. How do you make a monolith scale horizontally?**
Make it stateless: move sessions, caches, uploaded files and background jobs out of process (Redis, S3, queues), share data protection keys, put it behind a load balancer with health checks, and scale on CPU or request count. Then extract hot paths, such as file processing, into separately scaled workers.

**5. Explain blue/green vs canary deployments.**
Blue/green runs the new version alongside the old and switches traffic, allowing instant rollback. Canary sends a small percentage of traffic to the new version, watches metrics and gradually increases. Canary limits blast radius further; blue/green is simpler to reason about.

**6. How do you change a database schema without downtime?**
Expand and contract: add backward-compatible changes first, deploy code that works with both versions, migrate or backfill data, switch reads and writes, and remove old structures in a later release once nothing uses them.

**7. Silo vs pool multi-tenancy?**
Silo gives each tenant dedicated resources for strong isolation at higher cost and operational effort. Pool shares resources and tags all data with a tenant ID, cheaper and simpler to run but requiring strict logical isolation. Bridge mixes them, for example a shared app tier with separate databases, or silos for the largest tenants.

**8. How would you prevent one bank's data being accessed by another in a shared system?**
Tenant ID in every key and row, row-level security in the database, prefix-scoped S3 access using ABAC session tags, KMS encryption context per tenant, server-side tenant filters (never client-supplied), tests for isolation, and audit logs.

**9. What is Amazon Bedrock and why use it?**
A managed service providing API access to many foundation models, including Claude, with features for RAG, agents, guardrails and evaluation. It is serverless, keeps data in your AWS environment, does not use your data to train models, integrates with IAM, KMS, PrivateLink and CloudTrail, and bills on the AWS account.

**10. What is RAG and when would you use it instead of fine-tuning?**
Retrieval-Augmented Generation retrieves relevant chunks from your documents at query time and gives them to the model to ground its answer. Use it when knowledge changes often, must be cited, or is private; fine-tuning is for changing style or behaviour on a task, not for keeping facts current.

**11. Which vector store would you choose on AWS?**
OpenSearch Serverless for hybrid keyword and semantic search at scale; Aurora PostgreSQL with pgvector when vectors belong with relational data and need SQL filters or row-level security; S3 Vectors for very large or cost-sensitive corpora with relaxed latency; in-memory options for ultra-low latency.

**12. What do Bedrock Guardrails do?**
They apply content filters, prompt-attack detection, denied topics, word filters, PII detection with blocking or masking, contextual grounding checks and automated reasoning checks to model inputs and outputs, across models.

**13. When would you use an agent instead of a fixed workflow?**
When the sequence of steps cannot be determined in advance and the model must decide which tools to call based on intermediate results. If the steps are known, a Step Functions workflow or a single model call is cheaper, faster and easier to test.

**14. Bedrock or Anthropic's API directly?**
On AWS with regulated data, Bedrock by default: IAM auth, PrivateLink, KMS, CloudTrail, data residency, existing AWS agreement and billing. The direct API when I need features not yet on Bedrock, the newest capabilities immediately, or the organisation already has an approved direct contract. An internal abstraction keeps switching cheap.

**15. How do you control the cost of an LLM feature?**
Use the smallest adequate model and route by task, trim prompts and retrieved context, cap output tokens, use prompt caching, batch inference for offline work, cache frequent answers safely, and monitor tokens per feature and tenant with budgets and alarms.

**16. What is cross-Region inference in Bedrock?**
Inference profiles that route requests across Regions within a geography (or globally) to increase throughput and availability. Choose a geographic profile that satisfies data residency requirements.

**17. What is a cell-based architecture?**
Splitting a system into independent, identical cells each serving a subset of customers, with a thin routing layer. Failures and bad deployments affect only one cell, limiting blast radius, and capacity scales by adding cells.

**18. SageMaker vs Bedrock?**
Bedrock is for using managed foundation models through an API with app-building features. SageMaker AI is for building, training, fine-tuning and hosting your own models, including open-weight LLMs, and for classic ML with full MLOps.

