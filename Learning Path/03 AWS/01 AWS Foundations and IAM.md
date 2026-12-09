# 01 - AWS Foundations and IAM

## What you will learn

- What "the cloud" really is, and the difference between IaaS, PaaS and SaaS.
- Why companies move from buying servers (CapEx) to renting them (OpEx).
- How AWS is built around the world: Regions, Availability Zones and edge locations.
- The shared responsibility model: what AWS secures and what you must secure.
- How AWS accounts work, and how AWS Organizations and Service Control Policies (SCPs) control many accounts.
- How to protect the root user, turn on MFA and set billing alarms so you never get a surprise bill.
- How to install and use the AWS CLI with profiles.
- IAM in depth: users, groups, roles, policies, how AWS decides "allow" or "deny", conditions, STS and temporary credentials, IAM Identity Center (SSO), and OIDC federation for CI/CD pipelines.
- The AWS Well-Architected Framework and its six pillars.

This is the most important file in the guide. Almost every AWS problem you will meet in real life ("AccessDenied", "why did the bill go up", "who changed this") comes back to the ideas in this file.

## Table of contents

1. What is cloud computing?
2. IaaS, PaaS, SaaS and serverless
3. CapEx vs OpEx and the pricing mindset
4. AWS global infrastructure
5. The shared responsibility model
6. AWS accounts, AWS Organizations and SCPs
7. Root user safety and MFA
8. Billing safety: budgets, alarms and Cost Explorer
9. The AWS CLI, credentials and profiles
10. IAM fundamentals: principals, users, groups, roles
11. IAM policies: the JSON language
12. Policy evaluation logic: how AWS decides
13. Identity-based vs resource-based policies
14. Least privilege in practice
15. Conditions and tags (ABAC)
16. Roles, AssumeRole and STS temporary credentials
17. IAM Identity Center (SSO)
18. OIDC federation for CI/CD (GitHub Actions, Azure DevOps)
19. Useful IAM tools: Access Analyzer, credential reports, last accessed
20. The AWS Well-Architected Framework
21. Common mistakes and cost traps
22. Key takeaways
23. Interview questions with model answers

---

## 1. What is cloud computing?

**Cloud computing** means renting computing resources (servers, storage, databases, networks, software) over the internet, paying only for what you use, and getting them in minutes instead of weeks.

Before the cloud, if your fintech app needed a new database server, someone had to:

1. Ask for budget.
2. Order hardware and wait weeks for delivery.
3. Rack it in a data center, wire power and network.
4. Install the operating system and patch it.
5. Keep it running for 3 to 5 years, even if you only needed it for 3 months.

With the cloud you call an API (or click a button), and a few minutes later you have a server. When you do not need it, you delete it and stop paying.

**Analogy.** Owning servers is like owning a car: you pay up front, you pay for repairs, and it sits in the garage most of the day. The cloud is like a taxi or ride-share app: you pay per trip, someone else maintains the car, and you can order a van when you need more seats.

The five key properties of the cloud (from the NIST definition, often asked in interviews):

| Property | Plain meaning |
|---|---|
| On-demand self-service | You create resources yourself, no ticket to a human. |
| Broad network access | You reach everything over the network (console, CLI, API). |
| Resource pooling | AWS shares huge pools of hardware among many customers, safely isolated. |
| Rapid elasticity | You can grow or shrink quickly, even automatically. |
| Measured service | Usage is metered, and you pay for what you use. |

### Deployment models

- **Public cloud**: AWS, Azure, Google Cloud. Shared provider infrastructure.
- **Private cloud**: your own data center run "cloud-style" (for example with VMware or OpenStack).
- **Hybrid cloud**: some systems on-premises, some in the cloud, connected by VPN or a private line. Banks often live here for years.

## 2. IaaS, PaaS, SaaS and serverless

These words describe **how much the provider manages for you**.

**Pizza analogy:**

- **On-premises**: you make pizza at home. You buy the oven, flour, cheese, and you clean up.
- **IaaS (Infrastructure as a Service)**: you rent a kitchen with an oven. You still make the pizza. Example: **Amazon EC2** (virtual machines). You manage the operating system, patches, runtime and app.
- **PaaS (Platform as a Service)**: you order "take and bake". The platform runs the oven; you bring the recipe (your code). Examples: **AWS Elastic Beanstalk**, **AWS App Runner**, **Amazon RDS** (a managed database is "platform-like": AWS patches the database engine, you design tables).
- **SaaS (Software as a Service)**: pizza delivered to your door. You just eat. Examples: Gmail, Salesforce, Microsoft 365. On AWS, things like Amazon WorkMail or Amazon Connect are close to SaaS.
- **Serverless / FaaS (Function as a Service)**: you pay per slice, and the kitchen only exists while a slice is being cooked. Example: **AWS Lambda**. No servers to manage, scales to zero, billed per request and duration.

| Layer | On-prem | IaaS (EC2) | PaaS (Beanstalk, RDS) | Serverless (Lambda) | SaaS |
|---|---|---|---|---|---|
| Physical hardware | You | AWS | AWS | AWS | Vendor |
| Virtualization | You | AWS | AWS | AWS | Vendor |
| Operating system | You | **You** | AWS | AWS | Vendor |
| Runtime (.NET, Node) | You | **You** | AWS (you pick version) | AWS (you pick version) | Vendor |
| Application code | You | You | You | You | Vendor |
| Data and access | You | You | You | You | You (mostly) |

The key insight: **the more the provider manages, the less control and the less operational work you have.** In interviews, say: "I choose the highest level of abstraction that still meets my requirements, because it reduces operational burden."

Where do containers fit? **Amazon ECS on Fargate** and **EKS** sit between IaaS and PaaS: you bring a container image, AWS runs it. Sometimes people call this **CaaS (Containers as a Service)**.

## 3. CapEx vs OpEx and the pricing mindset

- **CapEx (Capital Expenditure)**: big up-front spending on assets you own (servers, data centers). You guess capacity years ahead. If you guess too high, money is wasted. If you guess too low, your app is slow or down.
- **OpEx (Operational Expenditure)**: ongoing spending as you go (monthly cloud bill). You pay for what you use.

Why finance teams like OpEx: no big up-front cash, cost follows business growth, and you can experiment cheaply.

Why OpEx can go wrong: **nobody signs a purchase order for each EC2 instance**, so costs can grow quietly. A forgotten NAT Gateway or a large database left running is a monthly bill forever. Cloud cost control is a skill you will learn in File 06.

### How AWS pricing works in general

Almost every AWS service charges along a few dimensions. Learn the pattern, not the numbers (numbers change; always check the service's pricing page):

1. **Compute time**: per second or per hour that a server, container or function runs.
2. **Storage**: per GB per month stored.
3. **Requests or operations**: per million API calls, reads, writes.
4. **Data transfer**: data coming **in** to AWS is usually free; data going **out** to the internet costs money; data moving **between AZs or Regions** often costs money.
5. **Provisioned capacity**: you pay for capacity you reserved even if you do not use it (for example provisioned IOPS, provisioned DynamoDB throughput).

Discounts come from **commitment** (Savings Plans, Reserved Instances), **interruptibility** (Spot instances) and **volume tiers**.

**Free Tier**: AWS gives new accounts free usage or credits for a limited time and some "always free" allowances. The Free Tier program changed in 2025 (new accounts get credits and a free plan with limits). Always read the current Free Tier page and still set a budget alarm (Section 8).

## 4. AWS global infrastructure

### Regions

A **Region** is a geographic area with several data centers, for example `us-east-1` (N. Virginia), `eu-west-1` (Ireland), `ap-south-1` (Mumbai). Each Region is independent. Most of your resources (EC2, RDS, S3 buckets) live in one Region.

How to choose a Region:

1. **Compliance and data residency**: a regulation may say bank data must stay in a country. This comes first.
2. **Latency**: pick a Region close to your users.
3. **Service availability**: new services and features usually launch in some Regions first (often `us-east-1`).
4. **Price**: the same service can cost a different amount in different Regions.

### Availability Zones (AZs)

An **Availability Zone** is one or more separate data centers inside a Region, with its own power, cooling and network. A Region usually has three or more AZs. AZs in a Region are connected with fast, low-latency private fiber, but they are far enough apart that a fire, flood or power cut in one should not hit the others.

AZ names like `us-east-1a` are mapped differently per account. To compare across accounts, use the **AZ ID** (for example `use1-az1`).

**Analogy:** a Region is a city. AZs are separate buildings in different neighbourhoods of that city, on different power grids. If one building loses power, the others keep working.

**The most important design rule in AWS:** run production across **at least two AZs** (usually three). This is how you get high availability.

### Edge locations and other "edges"

- **Edge locations / Points of Presence (PoPs)**: hundreds of small sites in many cities used by **Amazon CloudFront** (the CDN) and **Route 53** (DNS) to serve users from close by. Also used by AWS Global Accelerator and Shield.
- **Regional edge caches**: a middle cache layer for CloudFront.
- **Local Zones**: small extensions of a Region placed in a big city, for very low latency (for example media or gaming).
- **Wavelength Zones**: AWS compute inside telecom 5G networks.
- **AWS Outposts**: AWS hardware installed in your own data center, managed by AWS. Useful for banks that must keep some processing on-premises.

```
                 AWS GLOBAL INFRASTRUCTURE (simplified)

   +---------------------- Region: eu-west-1 ----------------------+
   |                                                               |
   |   +---------+        +---------+        +---------+           |
   |   |  AZ a   |<------>|  AZ b   |<------>|  AZ c   |           |
   |   | (data   |  fast  | (data   |  fast  | (data   |           |
   |   | centers)| private| centers)| private| centers)|           |
   |   +---------+  fiber +---------+  fiber +---------+           |
   +---------------------------------------------------------------+
            ^
            | AWS backbone network
            v
   [Edge location: London]  [Edge location: Paris]  ... (CloudFront, Route 53)
            ^
            |
         Users
```

### Global vs regional vs zonal services

| Scope | Examples | What it means |
|---|---|---|
| Global | IAM, Route 53, CloudFront, AWS Organizations | One configuration for the whole account. |
| Regional | S3 buckets (name is global, data is regional), Lambda, DynamoDB, SQS, VPC | Lives in one Region, usually spread across AZs for you. |
| Zonal | EC2 instance, EBS volume, a subnet | Lives in one AZ. If the AZ fails, it fails. |

Knowing the scope tells you what you must make redundant yourself. An EC2 instance is zonal, so **you** must run instances in two AZs. SQS is regional, so AWS already spreads it across AZs.

## 5. The shared responsibility model

AWS and you share the work of security.

- **AWS is responsible for security OF the cloud**: physical data centers, hardware, the global network, the hypervisor, and the software that runs managed services.
- **You are responsible for security IN the cloud**: your data, who can access it (IAM), your network rules (security groups), encryption choices, OS patching on EC2, your application code, and configuration of every service.

**Analogy:** AWS is the landlord of an apartment building. The landlord secures the building entrance, the walls and the elevator. You lock your own apartment door, decide who gets a key, and do not leave the window open.

How the line moves with the service type:

| Service | AWS handles | You handle |
|---|---|---|
| EC2 | Hardware, hypervisor | Guest OS patches, firewall (security groups), app, data, IAM |
| RDS | Hardware, OS, DB engine patching (in maintenance window), backups if enabled | DB users, network access, encryption setting, parameter choices, data |
| Lambda | Servers, OS, runtime patching | Code, IAM role of the function, data, environment variables |
| S3 | Durability, hardware | Bucket policy, public access settings, encryption choice, object data |

Interview trap: "Is AWS responsible if my S3 bucket is public and leaks data?" No. Bucket configuration is **your** responsibility. AWS gives you tools (Block Public Access, default encryption) but you must use them.

## 6. AWS accounts, AWS Organizations and SCPs

### What is an AWS account?

An **AWS account** is a container for resources and a **hard security and billing boundary**. Resources in one account cannot be accessed from another account unless you explicitly allow it. Each account has a 12-digit ID like `123456789012`.

**Analogy:** an account is a separate apartment. A Region is the city where the apartment is. Accounts are the strongest walls AWS gives you.

### Why many accounts?

Best practice is **multiple accounts**, not one big account:

- **Blast radius**: a mistake or breach in the `dev` account cannot touch `prod`.
- **Billing clarity**: you see cost per account (per team or environment).
- **Quotas**: service limits are per account per Region, so a noisy test cannot eat production's limits.
- **Compliance**: you can put PCI or PII workloads in tightly controlled accounts.

A typical small fintech layout:

```
Management account (billing, Organizations only - no workloads)
|
+-- OU: Security
|     +-- Log Archive account (CloudTrail, Config logs, write-once)
|     +-- Security Tooling account (GuardDuty, Security Hub admin)
|
+-- OU: Workloads
|     +-- OU: Prod
|     |     +-- app-prod account
|     +-- OU: NonProd
|           +-- app-dev account
|           +-- app-test account
|
+-- OU: Sandbox
      +-- developer sandbox accounts (with strict budgets)
```

### AWS Organizations

**AWS Organizations** lets you manage many accounts centrally:

- **Management account**: the account that created the organization. It pays the bill for all accounts (**consolidated billing**). Do not run workloads in it.
- **Member accounts**: the other accounts.
- **Organizational Units (OUs)**: folders that group accounts (for example `Prod`, `NonProd`). Policies attached to an OU apply to all accounts inside.
- **Consolidated billing**: one bill, and usage is combined so volume discounts and Savings Plans can be shared.

**AWS Control Tower** builds a well-designed multi-account setup (called a **landing zone**) on top of Organizations for you: it creates the log archive and audit accounts, sets up IAM Identity Center and applies **controls** (guardrails). For a new company, Control Tower is the recommended starting point.

### Service Control Policies (SCPs)

An **SCP** is a policy attached to the organization root, an OU or an account that sets the **maximum permissions** for every IAM user and role in those accounts (including the account's root user, except in the management account, which SCPs never affect).

Key facts:

- An SCP **never grants** permissions. It only sets a ceiling. Users still need IAM policies that allow actions.
- If an SCP denies an action, **nobody** in that account can do it, not even an administrator.
- SCPs do not apply to the management account. Another reason not to run workloads there.

**Analogy:** IAM policies are keys you hand to people. An SCP is the building's rule "nobody enters the basement". Even if someone has a basement key, the guard stops them.

Example SCP: deny everything outside approved Regions (data residency), but leave global services working:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "cloudfront:*",
        "sts:*",
        "support:*",
        "budgets:*",
        "ce:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["eu-west-1", "eu-west-2"]
        }
      }
    }
  ]
}
```

Other common SCPs:

- Deny leaving the organization (`organizations:LeaveOrganization`).
- Deny turning off CloudTrail or GuardDuty.
- Deny creating IAM users with access keys (force SSO).
- Deny disabling S3 Block Public Access.

### Resource Control Policies (RCPs) and declarative policies

Newer Organizations features you should recognise:

- **Resource Control Policies (RCPs)**: like SCPs but they set a maximum on what can be done **to resources** in your accounts (for example S3 buckets, KMS keys, SQS queues), no matter who is calling, even principals from other accounts. Typical use: "no principal outside my organization can ever access my S3 buckets" (a **data perimeter**).
- **Declarative policies**: enforce a desired configuration of a service across accounts (for example "block public access for EC2 AMIs/snapshots", "require IMDSv2").

## 7. Root user safety and MFA

### The root user

When you create an AWS account, you get the **root user**: the email address and password used to sign up. The root user has **full, unrestricted access** to everything in the account, and IAM policies cannot limit it (only SCPs from an organization can).

Rules for the root user:

1. **Turn on MFA immediately** (ideally a hardware security key or passkey; you can register several MFA devices).
2. **Never create access keys for root.** If any exist, delete them.
3. **Do not use root for daily work.** Use IAM Identity Center users instead.
4. Use a **group email address** (for example `aws-root-prod@company.com`) owned by the company, not one person's mailbox.
5. Store the password in a company password vault.

In AWS Organizations you can also use **centralized root access management**: remove root credentials from member accounts entirely, and perform the few root-only actions centrally from the management account when needed.

Tasks that still need root (memorise a few for interviews): changing the account's root email or name, closing the account, changing the AWS Support plan (in some cases), restoring IAM permissions when an admin locked everyone out, and some billing settings.

### MFA (Multi-Factor Authentication)

**MFA** means you need two things to sign in: something you know (password) and something you have (phone app, hardware key, passkey). If a password leaks, the attacker still cannot sign in.

Supported types: **passkeys / FIDO2 security keys** (most phishing-resistant), **virtual authenticator apps** (TOTP codes), and **hardware TOTP tokens**. AWS now requires MFA for root users in many cases, so set it up right away.

You can also **require MFA for sensitive API calls** with a condition (see Section 15).

## 8. Billing safety: budgets, alarms and Cost Explorer

This is your safety net. Do it on day one of any account.

1. **AWS Budgets**: set a monthly cost budget (for example 20 USD for a learning account). Add alerts at 50%, 80% and 100% of actual cost, and also on **forecasted** cost (AWS predicts the month end). Alerts go to email or an SNS topic.
2. **Billing alarm in CloudWatch**: the older method. Enable "Receive billing alerts" in Billing preferences, then create a CloudWatch alarm on the `EstimatedCharges` metric in `us-east-1`. Budgets is usually easier.
3. **Cost Anomaly Detection**: uses machine learning to spot unusual spending (for example a sudden jump in NAT Gateway data processing) and emails you.
4. **Cost Explorer**: charts your spending by service, account, Region, tag. Use it weekly.
5. **Free Tier usage alerts**: email when you approach free limits.

Create a budget with the CLI:

```bash
aws budgets create-budget \
  --account-id 123456789012 \
  --budget '{
    "BudgetName": "monthly-learning-budget",
    "BudgetLimit": {"Amount": "20", "Unit": "USD"},
    "TimeUnit": "MONTHLY",
    "BudgetType": "COST"
  }' \
  --notifications-with-subscribers '[
    {
      "Notification": {
        "NotificationType": "ACTUAL",
        "ComparisonOperator": "GREATER_THAN",
        "Threshold": 80,
        "ThresholdType": "PERCENTAGE"
      },
      "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "you@example.com"}]
    }
  ]'
```

Important: **a budget alerts you; it does not stop spending** by default. You can attach **Budget Actions** that apply an IAM or SCP deny policy, or stop specific EC2/RDS instances, when a threshold is crossed. For a learning account that is a good extra guard.

## 9. The AWS CLI, credentials and profiles

### Ways to talk to AWS

Everything in AWS is an **API call** over HTTPS. You can make the call through:

- **AWS Management Console**: the web UI.
- **AWS CLI**: command line (`aws s3 ls`).
- **AWS SDKs**: libraries for .NET (`AWSSDK.*` NuGet packages), JavaScript/TypeScript (`@aws-sdk/client-*` v3), Python (boto3), Java, Go and more.
- **Infrastructure as Code (IaC)**: AWS CloudFormation, AWS CDK (write infrastructure in TypeScript or C#), Terraform/OpenTofu. These call the APIs for you.
- **AWS CloudShell**: a browser-based shell inside the console, already logged in, with the CLI installed. Great for quick tasks.

Each API call is **signed** with credentials (Signature Version 4). If the credentials are missing or lack permission, you get `AccessDenied` or `UnauthorizedOperation`.

### Install and check the CLI

Install AWS CLI version 2 from the AWS documentation for your OS (Windows MSI, macOS pkg, or Linux zip). Then:

```bash
aws --version
# aws-cli/2.x.x Python/3.x ...
```

### Credential types

| Type | What it looks like | Lifetime | Use it? |
|---|---|---|---|
| Long-term access keys (IAM user) | `AKIA...` key ID + secret | Until you delete them | Avoid. Last resort. |
| Temporary credentials (STS) | `ASIA...` key ID + secret + session token | Minutes to hours | Yes, always prefer. |
| SSO (IAM Identity Center) | Browser login, CLI caches a token | Hours, then re-login | Yes, best for humans. |

### Profiles with IAM Identity Center (recommended)

```bash
aws configure sso
# SSO session name: my-company
# SSO start URL: https://my-company.awsapps.com/start
# SSO region: eu-west-1
# (browser opens, you approve)
# Choose account: app-dev (111111111111)
# Choose role: DeveloperAccess
# CLI default region: eu-west-1
# CLI profile name: app-dev
```

This writes `~/.aws/config` (on Windows `C:\Users\<you>\.aws\config`):

```ini
[sso-session my-company]
sso_start_url = https://my-company.awsapps.com/start
sso_region = eu-west-1
sso_registration_scopes = sso:account:access

[profile app-dev]
sso_session = my-company
sso_account_id = 111111111111
sso_role_name = DeveloperAccess
region = eu-west-1
output = json

[profile app-prod-readonly]
sso_session = my-company
sso_account_id = 222222222222
sso_role_name = ReadOnlyAccess
region = eu-west-1
```

Use a profile:

```bash
aws sso login --sso-session my-company
aws s3 ls --profile app-dev
# or set it once for the shell
export AWS_PROFILE=app-dev        # bash
$env:AWS_PROFILE = "app-dev"      # PowerShell
```

**First command to run when anything is strange:**

```bash
aws sts get-caller-identity
```

It prints which account and which identity you are using. Half of "AccessDenied" problems are "I was using the wrong profile".

### The credential provider chain

SDKs and the CLI look for credentials in a fixed order. Simplified:

1. Explicit settings in code or command-line options (`--profile`).
2. Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_PROFILE`).
3. Web identity token (used by EKS IRSA and CI OIDC).
4. Shared config and credentials files (`~/.aws/config`, `~/.aws/credentials`).
5. Container credentials (ECS task role) via a local endpoint.
6. EC2 instance metadata (instance profile role).

This is why, in a .NET or Node app running on ECS, you **never put keys in code**. You give the task an IAM role, and the SDK finds the credentials automatically.

```csharp
// .NET: no keys in code. The SDK uses the default chain (profile locally, task role on ECS).
var s3 = new Amazon.S3.AmazonS3Client(Amazon.RegionEndpoint.EUWest1);
```

```ts
// Node.js / TypeScript, AWS SDK v3
import { S3Client, ListBucketsCommand } from '@aws-sdk/client-s3';
const s3 = new S3Client({ region: 'eu-west-1' }); // default credential chain
const out = await s3.send(new ListBucketsCommand({}));
```

### Useful CLI habits

```bash
aws ec2 describe-instances --query "Reservations[].Instances[].{id:InstanceId,state:State.Name}" --output table
aws s3api list-buckets --query "Buckets[].Name"
aws iam list-roles --max-items 10
aws configure list            # shows where each credential value comes from
aws <service> <command> help  # built-in docs
```

`--query` uses **JMESPath** to filter output. `--output` can be `json`, `table`, `text` or `yaml`.

## 10. IAM fundamentals: principals, users, groups, roles

**IAM (Identity and Access Management)** answers two questions for every API call:

1. **Authentication**: who are you? (signed request, valid credentials)
2. **Authorization**: are you allowed to do this action on this resource right now?

IAM is **global** (not per Region) and free to use.

### Key terms

- **Principal**: the "who" that makes a request. A user, a role session, an AWS service (like `lambda.amazonaws.com`), a federated user, or the root user.
- **Action**: the API operation, written `service:Operation`, for example `s3:GetObject`, `ec2:StartInstances`, `sqs:SendMessage`.
- **Resource**: the "what", identified by an **ARN (Amazon Resource Name)**.
- **Policy**: a JSON document that allows or denies actions on resources.

### ARNs

Format: `arn:partition:service:region:account-id:resource`

```
arn:aws:s3:::sbfe-uploads-prod                     (bucket; S3 has no region/account in ARN)
arn:aws:s3:::sbfe-uploads-prod/incoming/*          (objects under a prefix)
arn:aws:iam::123456789012:role/app-task-role       (IAM is global: no region)
arn:aws:sqs:eu-west-1:123456789012:file-ingest     (regional resource)
arn:aws:rds:eu-west-1:123456789012:db:sbfe-prod
```

### IAM users

An **IAM user** is a long-lived identity inside one account, with a password (console) and/or access keys (API). Today, **IAM users are not recommended for people**. Use IAM Identity Center instead. Valid remaining uses: a legacy third-party tool that can only use static keys, or an emergency "break-glass" user. If you must create access keys, rotate them and scope them tightly.

### IAM groups

An **IAM group** is a collection of IAM users. Attach policies to the group, and every member gets them. Groups cannot be nested and cannot be a principal in a policy (you cannot "assume" a group).

### IAM roles

An **IAM role** is an identity **with permissions but without long-term credentials**. Someone or something **assumes** the role and receives **temporary credentials**.

**Analogy:** a role is a hotel key card for a job, like "Cleaner, floor 3". It is not tied to one person. Whoever is on cleaning duty gets a card that expires at the end of the shift.

A role has two policies:

1. **Trust policy**: WHO is allowed to assume the role (the principal).
2. **Permissions policy**: WHAT the role can do once assumed.

Who uses roles:

- **AWS services**: an EC2 instance (through an **instance profile**), a Lambda function (**execution role**), an ECS task (**task role**), an EKS pod (IRSA or Pod Identity).
- **Humans**: via IAM Identity Center (each permission set becomes a role in each account) or via federation from Entra ID / Okta.
- **Other accounts**: cross-account access.
- **CI/CD pipelines**: via OIDC federation.

**Service-linked roles** are special roles created and managed by an AWS service (for example `AWSServiceRoleForECS`) so the service can act for you. You usually do not edit them.

## 11. IAM policies: the JSON language

### Policy types (all of them, because the exam loves this)

| Type | Attached to | Purpose |
|---|---|---|
| Identity-based policy | User, group, role | What this identity can do. |
| Resource-based policy | A resource (S3 bucket, SQS queue, KMS key, Lambda function, SNS topic, ECR repo) | Who can access this resource. Has a `Principal` element. |
| Permissions boundary | User or role | Maximum permissions an identity-based policy can grant to that identity. |
| SCP (Organizations) | Org root, OU, account | Maximum permissions for principals in the accounts. |
| RCP (Organizations) | Org root, OU, account | Maximum permissions on resources in the accounts. |
| Session policy | Passed when assuming a role | Further limits that one session. |
| ACLs (legacy) | S3 buckets/objects, VPC NACLs are different | Old cross-account mechanism. Disable for S3. |

Identity-based policies come in three forms:

- **AWS managed policies**: written by AWS (for example `ReadOnlyAccess`, `AmazonS3ReadOnlyAccess`). Convenient but often too broad.
- **Customer managed policies**: written by you, reusable, versioned. Preferred for production.
- **Inline policies**: embedded directly in one user/role, deleted with it. Use rarely, for strict one-to-one cases.

### Anatomy of a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadUploadsForOneBank",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/bank-0042/*",
      "Condition": {
        "Bool": { "aws:SecureTransport": "true" }
      }
    },
    {
      "Sid": "ListOnlyThatPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::sbfe-uploads-prod",
      "Condition": {
        "StringLike": { "s3:prefix": ["bank-0042/*"] }
      }
    }
  ]
}
```

Elements:

- `Version`: always `"2012-10-17"` (the current policy language version; it is not a date you change).
- `Statement`: a list of rules.
- `Sid`: optional label.
- `Effect`: `Allow` or `Deny`.
- `Action` / `NotAction`: which API calls. Wildcards allowed (`s3:Get*`).
- `Resource` / `NotResource`: which ARNs.
- `Principal` / `NotPrincipal`: only in resource-based and trust policies.
- `Condition`: extra rules (time, IP, tags, MFA, encryption, VPC endpoint, and so on).

Note the common S3 mistake above: `s3:ListBucket` applies to the **bucket ARN**, while `s3:GetObject` applies to **object ARNs** (`bucket/*`). Mixing them up gives AccessDenied.

### Example: trust policy for an ECS task role

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:ecs:eu-west-1:123456789012:*" },
        "StringEquals": { "aws:SourceAccount": "123456789012" }
      }
    }
  ]
}
```

The `aws:SourceArn` / `aws:SourceAccount` conditions protect against the **confused deputy problem**: a service acting on behalf of another customer could otherwise be tricked into using your role.

### Create a role with the CLI

```bash
aws iam create-role \
  --role-name file-worker-task-role \
  --assume-role-policy-document file://trust-ecs-tasks.json

aws iam put-role-policy \
  --role-name file-worker-task-role \
  --policy-name file-worker-access \
  --policy-document file://file-worker-permissions.json

# or attach a customer managed policy
aws iam attach-role-policy \
  --role-name file-worker-task-role \
  --policy-arn arn:aws:iam::123456789012:policy/FileWorkerAccess
```


## 12. Policy evaluation logic: how AWS decides

This is the single most useful thing to understand for debugging and for the exam.

### The three rules

1. **Default deny**: everything starts as denied (implicit deny).
2. **An explicit Allow** can override the default deny.
3. **An explicit Deny always wins**, over any number of Allows.

**Analogy:** a nightclub. By default you are not on the list (implicit deny). If any host puts your name on the list, you can enter (allow). But if security has your name on the "banned" list, you are out, no matter how many hosts invited you (explicit deny wins).

### The full flow inside one account

```
                  Request arrives (principal, action, resource, context)
                                   |
            Is there an explicit DENY in ANY applicable policy?
            (SCP, RCP, resource policy, identity policy,
             permissions boundary, session policy)
                     | yes                      | no
                  DENIED                        v
                               Does an SCP allow it? (if in an Organization)
                     | no -> DENIED            | yes
                                               v
                               Does an RCP allow it? (if used)
                     | no -> DENIED            | yes
                                               v
                       Does the resource-based policy allow it?
                     | yes -> ALLOWED (in many same-account cases*)
                                               | no / none
                                               v
                       Does an identity-based policy allow it?
                     | no -> DENIED            | yes
                                               v
                       Is there a permissions boundary? Does it allow it?
                     | no -> DENIED            | yes or no boundary
                                               v
                       Is this a role session with a session policy? Does it allow it?
                     | no -> DENIED            | yes or none
                                               v
                                           ALLOWED
```

\* Same-account subtlety: inside one account, a resource-based policy that names a principal can grant access even if that principal's identity policy says nothing (boundaries and session policies can still limit it). You do not need to memorise every edge; remember the main idea below.

### The simple mental model

- **Same account**: access is allowed if **either** the identity policy **or** the resource policy allows it, and **nothing** denies it, and every "ceiling" (SCP, RCP, boundary, session policy) also allows it.
- **Cross account**: access needs **both** sides to agree. The identity policy in account A must allow the action, **and** the resource policy in account B must allow account A's principal.

```
   Account A (caller)                     Account B (owner of bucket)
   +-------------------------+            +---------------------------------+
   | Role: reporting-role    |            | Bucket: shared-reports          |
   | Identity policy:        |  request   | Bucket policy:                  |
   |   Allow s3:GetObject on | ---------> |   Allow Principal               |
   |   arn:...shared-reports |            |   arn:aws:iam::A:role/reporting |
   +-------------------------+            +---------------------------------+
          BOTH must allow  =>  access granted
```

### Permissions boundaries

A **permissions boundary** is a managed policy attached to a user or role that says "this identity can never have more than this". Effective permissions = **identity policy AND boundary** (the intersection).

Main use case: **safe delegation**. You let developers create IAM roles for their Lambda functions, but force every role they create to carry a boundary, so they cannot create a role more powerful than allowed. You do it with a condition on `iam:CreateRole` requiring `iam:PermissionsBoundary` to equal your boundary ARN.

```
  Identity policy:   [ s3:*  sqs:*  dynamodb:*  iam:* ]
  Boundary:          [ s3:*  sqs:*  logs:*            ]
  Effective:         [ s3:*  sqs:*                    ]   (intersection)
```

### Debugging AccessDenied step by step

1. `aws sts get-caller-identity` - am I who I think I am?
2. Read the error message. AWS now often says **which policy type** caused the deny (for example "with an explicit deny in a service control policy" or "because no identity-based policy allows the action").
3. Check the identity policy for the action **and** the right resource ARN format.
4. Check the resource policy (bucket policy, KMS key policy, queue policy).
5. Check SCPs/RCPs on the account and OUs.
6. Check KMS: reading an encrypted S3 object also needs `kms:Decrypt` on the key, and the **key policy** must allow it.
7. Use the **IAM Policy Simulator** or `aws iam simulate-principal-policy` to test.
8. Check **CloudTrail** for the failed event: it shows the exact action, resource and error.

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/file-worker-task-role \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::sbfe-uploads-prod/bank-0042/file.csv
```

## 13. Identity-based vs resource-based policies

| Question | Identity-based | Resource-based |
|---|---|---|
| Attached to | User, group, role | Bucket, queue, topic, key, function, repository |
| Has `Principal` element? | No (the principal is the identity it is attached to) | Yes (who may access) |
| Good for | "What can this app/person do?" | "Who can touch this resource?", cross-account, service access |
| Cross-account | Needs a matching resource policy or a role to assume | Can grant another account directly |

Two ways to give account B access to something in account A:

1. **Resource-based policy**: the S3 bucket policy in account A names account B's role. Account B's role calls S3 directly with its own credentials. It keeps its own permissions too (useful for copying data between accounts).
2. **Role assumption**: account A creates a role that trusts account B. Account B assumes it, gets temporary credentials **of account A's role**, and gives up its own permissions during that session.

Services with resource policies you will meet: **S3, SQS, SNS, KMS, Lambda, ECR, Secrets Manager, EventBridge buses, API Gateway, OpenSearch, Glacier vaults, Backup vaults**.

Example S3 bucket policy: only allow access through HTTPS and only from your organization:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::sbfe-uploads-prod",
        "arn:aws:s3:::sbfe-uploads-prod/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    },
    {
      "Sid": "DenyOutsideOrg",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::sbfe-uploads-prod",
        "arn:aws:s3:::sbfe-uploads-prod/*"
      ],
      "Condition": {
        "StringNotEquals": { "aws:PrincipalOrgID": "o-abc123xyz" },
        "Bool": { "aws:PrincipalIsAWSService": "false" }
      }
    }
  ]
}
```

## 14. Least privilege in practice

**Least privilege** means giving each identity only the permissions it needs for its job, and nothing more.

Why it matters: if an attacker steals the credentials of your file-worker container, least privilege decides whether they can read one bucket prefix or delete your whole database.

How to do it in real life (because writing perfect policies on day one is hard):

1. **Start from a scoped AWS managed policy** or a small custom policy for a new service.
2. **Scope resources**: never `"Resource": "*"` when you can name the bucket, queue or table.
3. **Separate roles per service**: the API task, the worker task and the reporting job each get their own role.
4. **Use IAM Access Analyzer policy generation**: it reads CloudTrail activity for a role and **generates a policy** with only the actions actually used.
5. **Review "last accessed" data**: IAM shows when each service (and, for some services, each action) was last used by a role. Remove what is never used.
6. **Use permissions boundaries and SCPs as guardrails**, so even mistakes stay inside a fence.
7. **Avoid `iam:PassRole` on `*`**: `iam:PassRole` lets someone hand a role to a service (for example launch an EC2 instance with an admin role). That is a privilege escalation path. Restrict it to specific role ARNs.

Example: a least-privilege policy for a file-ingestion worker:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadIncomingFiles",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/incoming/*"
    },
    {
      "Sid": "WriteProcessedFiles",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/processed/*"
    },
    {
      "Sid": "ConsumeQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:eu-west-1:123456789012:file-ingest"
    },
    {
      "Sid": "ReadDbSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-west-1:123456789012:secret:prod/sbfe/db-*"
    },
    {
      "Sid": "DecryptWithAppKey",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:eu-west-1:123456789012:key/1111aaaa-22bb-33cc-44dd-555555eeeeee"
    }
  ]
}
```

## 15. Conditions and tags (ABAC)

**Conditions** make policies context-aware. Structure: `"Condition": { "<Operator>": { "<ConditionKey>": "<value>" } }`.

Common operators: `StringEquals`, `StringLike` (wildcards), `StringNotEquals`, `ArnLike`, `IpAddress`, `NotIpAddress`, `Bool`, `NumericLessThan`, `DateGreaterThan`, and set operators `ForAnyValue:` / `ForAllValues:` for multi-value keys. Add `IfExists` (for example `StringEqualsIfExists`) when the key might not be present.

Very useful global condition keys:

| Key | Use |
|---|---|
| `aws:MultiFactorAuthPresent` | Require MFA for sensitive actions. |
| `aws:SourceIp` | Restrict to office IP ranges (only works for calls from the internet, not through VPC endpoints). |
| `aws:SourceVpce` / `aws:SourceVpc` | Allow only through a specific VPC endpoint. |
| `aws:SecureTransport` | Require HTTPS. |
| `aws:RequestedRegion` | Limit Regions. |
| `aws:PrincipalOrgID` | Allow only principals from your organization. |
| `aws:PrincipalTag/<key>` | Tag on the caller (ABAC). |
| `aws:ResourceTag/<key>` | Tag on the target resource (ABAC). |
| `aws:RequestTag/<key>` / `aws:TagKeys` | Tags being set in the request (force tagging). |
| `aws:CurrentTime` | Time windows. |

Example: deny deleting anything unless MFA was used:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": ["s3:DeleteBucket", "rds:DeleteDBInstance", "ec2:TerminateInstances"],
    "Resource": "*",
    "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
  }]
}
```

### ABAC: Attribute-Based Access Control

**RBAC (Role-Based Access Control)** means one role per job function with explicit resource lists. It gets long as resources grow.

**ABAC** means "allow if the tag on the person matches the tag on the resource". You write one policy that scales.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:StartInstances", "ec2:StopInstances"],
    "Resource": "*",
    "Condition": {
      "StringEquals": { "aws:ResourceTag/team": "${aws:PrincipalTag/team}" }
    }
  }]
}
```

A developer tagged `team=ingestion` can start and stop only instances tagged `team=ingestion`. New team? Just tag people and resources; no policy change. IAM Identity Center can pass user attributes from your identity provider as session tags for this.

## 16. Roles, AssumeRole and STS temporary credentials

### STS (Security Token Service)

**AWS STS** issues **temporary security credentials**: an access key ID (starting `ASIA`), a secret key and a **session token**, valid for a limited time (default one hour for AssumeRole; configurable up to the role's maximum session duration, which can be up to 12 hours; role chaining is limited to one hour).

Why temporary credentials are better:

- They **expire**, so a leak has a short life.
- They are **not stored** long-term anywhere.
- Every session is **logged** in CloudTrail with the session name.

### Main STS API calls

| Call | Who uses it |
|---|---|
| `AssumeRole` | A principal with AWS credentials (user, role, service) switching into a role, same or cross account. |
| `AssumeRoleWithWebIdentity` | An OIDC identity (GitHub Actions, Azure DevOps, EKS service accounts, Cognito) exchanging a JWT for AWS credentials. |
| `AssumeRoleWithSAML` | Corporate SAML federation (Entra ID, Okta, ADFS). |
| `GetSessionToken` | An IAM user getting MFA-backed temporary credentials. |
| `GetCallerIdentity` | "Who am I?" Works even with no permissions. |

### Cross-account AssumeRole, step by step

Goal: the CI role in the tools account (`111111111111`) deploys into prod (`222222222222`).

Step 1, in prod, create `DeployRole` with a trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/ci-runner-role" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "sbfe-deploy-7f3a" } }
  }]
}
```

The **External ID** is mainly used when a **third party** (for example a monitoring vendor) assumes a role in your account, to prevent the confused deputy problem.

Step 2, in tools, allow the CI role to call `sts:AssumeRole` on that ARN:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::222222222222:role/DeployRole"
  }]
}
```

Step 3, assume it:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/DeployRole \
  --role-session-name pipeline-run-4512 \
  --external-id sbfe-deploy-7f3a
```

Or let the CLI do it automatically with a profile:

```ini
[profile prod-deploy]
role_arn = arn:aws:iam::222222222222:role/DeployRole
source_profile = tools
external_id = sbfe-deploy-7f3a
role_session_name = kunal-manual
```

### Instance profiles, task roles and the metadata service

- On **EC2**, a role is attached through an **instance profile**. The SDK fetches credentials from the **Instance Metadata Service (IMDS)** at `169.254.169.254`. Always require **IMDSv2** (token-based), which blocks a class of SSRF (server-side request forgery) attacks that steal credentials.
- On **ECS**, there are two roles. The **task execution role** is used by the ECS agent to pull images from ECR, read secrets for environment injection and write logs. The **task role** is used by **your application code**. Mixing them up is a very common mistake.
- On **Lambda**, the **execution role** is the function's identity.
- On **EKS**, pods get roles through **EKS Pod Identity** or **IRSA** (IAM Roles for Service Accounts). Covered in File 03.

## 17. IAM Identity Center (SSO)

**AWS IAM Identity Center** (formerly AWS SSO) is the recommended way for **people** to access AWS accounts.

How it works:

1. Pick an **identity source**: Identity Center's own directory, Active Directory, or an external IdP such as **Microsoft Entra ID** or **Okta** (with SCIM to sync users and groups automatically).
2. Create **permission sets**: templates of permissions, like `ReadOnly`, `Developer`, `Admin`. A permission set can include AWS managed policies, customer managed policy references, inline policy and a permissions boundary.
3. **Assign** groups to accounts with permission sets, for example "group `ingestion-devs` gets `Developer` in `app-dev` and `ReadOnly` in `app-prod`".
4. Identity Center creates a matching IAM role (`AWSReservedSSO_Developer_...`) in each assigned account.
5. Users sign in once at the **AWS access portal**, choose an account and role, and get temporary credentials for console or CLI.

```
   Entra ID / Okta  --(SAML + SCIM sync)-->  IAM Identity Center
                                                 |
               permission set "Developer" assigned to group "ingestion-devs"
                    |                         |                       |
             app-dev account          app-test account         app-prod account
        role AWSReservedSSO_Dev    role AWSReservedSSO_Dev   role AWSReservedSSO_ReadOnly
```

Why it beats IAM users: one identity per person, central off-boarding (disable them in Entra ID and AWS access stops), no long-term keys, MFA enforced in one place, and short-lived CLI credentials through `aws sso login`.

## 18. OIDC federation for CI/CD

Old way: create an IAM user `ci-bot`, put its access keys into pipeline secrets. Problem: keys never expire, get copied, and leak.

Modern way: **OIDC (OpenID Connect) federation**. Your CI system (GitHub Actions, Azure DevOps, GitLab) issues a short-lived signed **JWT (JSON Web Token)** for each pipeline run. AWS trusts that issuer, checks claims in the token (which repository, which branch), and gives back temporary credentials via `AssumeRoleWithWebIdentity`. **No stored secrets.**

```
  Pipeline run                    AWS STS                       IAM role
  +----------+  1. get JWT   +-------------+  3. check trust  +-----------+
  | GitHub   | ------------> | token from  |  policy + claims | deploy-   |
  | Actions  |  2. call      | IdP issuer  | ---------------> | role      |
  | job      |  AssumeRole-  +-------------+                  +-----------+
  +----------+  WithWebIdentity        |  4. temporary credentials
        ^-------------------------------+
```

### Setup for GitHub Actions

1. Create an **IAM OIDC identity provider** for `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`.

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

(AWS now validates GitHub's certificate chain itself, so the thumbprint is not something you need to manage carefully any more; the CLI may still accept one.)

2. Create a role that trusts it, **restricted to your repo and branch**:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:my-org/sbfe-web:ref:refs/heads/develop"
      }
    }
  }]
}
```

The `sub` condition is critical. Without it, **any** GitHub repository in the world could assume your role.

3. In the workflow:

```yaml
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy-role
          aws-region: eu-west-1
      - run: aws sts get-caller-identity
```

### Azure DevOps

Azure DevOps (where your repo lives) supports **workload identity federation** too. The usual approach is the **AWS Toolkit for Azure DevOps** extension with an AWS service connection configured to use OIDC: Azure DevOps issues a token for the pipeline, and an IAM role trusts the Azure DevOps organization's issuer URL with conditions on the token's subject (which identifies the organization, project and service connection). The idea is identical to GitHub: trust a specific issuer, pin the subject claim, no stored keys. Check the current extension documentation for the exact issuer URL and claim format.

## 19. Useful IAM tools

- **IAM Access Analyzer**:
  - **External access findings**: lists resources (buckets, keys, roles, queues) shared outside your account or organization.
  - **Unused access findings**: unused roles, unused access keys, unused permissions.
  - **Policy validation**: lints your policy JSON for errors and security warnings.
  - **Policy generation**: builds least-privilege policies from CloudTrail.
  - **Custom policy checks**: in CI, check "does this new policy grant more than the old one?" or "does it allow `iam:PassRole` on `*`?".
- **Credential report**: a CSV of all IAM users, their passwords, MFA status and key ages (`aws iam generate-credential-report`).
- **Last accessed information**: per role or user, which services were used and when.
- **IAM Policy Simulator**: test policies before deploying.
- **CloudTrail**: every API call, who made it and from where (File 06).

## 20. The AWS Well-Architected Framework

The **Well-Architected Framework** is AWS's set of best-practice questions for designing systems. It has **six pillars**. Interviewers love it because it gives you a structure to talk about any design.

| Pillar | Question it asks | Example practices |
|---|---|---|
| **Operational Excellence** | Can we run, observe and improve it safely? | Infrastructure as Code, small frequent deployments, runbooks, observability, post-incident reviews. |
| **Security** | Is data and access protected? | Least privilege, MFA, encryption at rest and in transit, traceability (CloudTrail), protect every layer. |
| **Reliability** | Does it recover from failure and meet demand? | Multi-AZ, auto scaling, backups tested by restore, health checks, avoid single points of failure, manage quotas. |
| **Performance Efficiency** | Do we use resources efficiently as demand changes? | Right instance types, caching, CDNs, serverless where it fits, measure and experiment. |
| **Cost Optimization** | Do we avoid unnecessary cost? | Pay only for what you use, right-size, Savings Plans, Spot, tagging and showback, delete idle resources. |
| **Sustainability** | Do we minimise environmental impact? | Use efficient instances (for example Graviton), scale down idle resources, lifecycle data to cold storage. |

There are also **Well-Architected Lenses** (Serverless, SaaS, Financial Services Industry, Generative AI, and more) and the free **Well-Architected Tool** in the console where you answer the questions for a workload and get a list of risks.

How to use it in an interview: after you sketch an architecture, walk through the pillars: "For reliability, the API runs in three AZs behind an ALB and the database is Multi-AZ. For security, ... For cost, ...". It shows structured thinking.

## 21. Common mistakes and cost traps

1. **Using the root user daily** or leaving root without MFA.
2. **Long-term access keys** in code, `.env` files, Docker images or git. Bots scan public repos and abuse leaked keys within minutes (often to mine crypto on huge EC2 instances, which becomes your bill).
3. **`"Action": "*", "Resource": "*"`** on application roles.
4. **Confusing the ECS task execution role and task role**: the app gets AccessDenied because permissions were put on the wrong role.
5. **Forgetting KMS permissions**: S3 or Secrets Manager access works for unencrypted data but fails with a customer managed KMS key because `kms:Decrypt` is missing in the role policy or the key policy.
6. **Wrong ARN shape** (`bucket` vs `bucket/*`).
7. **OIDC trust without a `sub` condition**: anyone using that IdP can assume the role.
8. **No budget alarm**: the first sign of a mistake is the monthly invoice.
9. **One account for everything**: a test script deletes production.
10. **Running workloads in the management account**, where SCPs do not apply.
11. **Not enabling CloudTrail across all Regions** (an organization trail): you cannot investigate incidents.
12. **Forgetting that IAM changes are eventually consistent**: a just-created role may take a few seconds before it can be assumed. Scripts should retry.

## 22. Key takeaways

- The cloud is renting IT over the internet, paying for use. Choose the highest abstraction (serverless, managed services) that meets your needs.
- Regions contain multiple isolated AZs. Production should span at least two AZs. Pick a Region by compliance first, then latency, features, price.
- Shared responsibility: AWS secures the cloud; you secure what you put in it (data, IAM, config, network rules, patches on EC2).
- Use multiple accounts under AWS Organizations; SCPs and RCPs are guardrails that never grant, only limit.
- Lock down root (MFA, no keys), set budgets and anomaly detection on day one.
- Humans use IAM Identity Center; workloads use roles; CI uses OIDC federation. Avoid long-term keys.
- Policy evaluation: default deny, allow overrides it, explicit deny always wins. Cross-account needs both sides to allow.
- Least privilege is a process: scope resources, separate roles, use Access Analyzer and last-accessed data.
- STS gives temporary credentials; `aws sts get-caller-identity` is your first debugging command.
- The Well-Architected Framework's six pillars are a ready-made structure for design discussions.

## 23. Interview questions with model answers

**1. What is the difference between a Region and an Availability Zone?**
A Region is a geographic area (like Ireland) containing several isolated AZs. An AZ is one or more data centers with independent power and networking, linked to the other AZs by low-latency private fiber. You deploy across AZs for high availability and across Regions for disaster recovery or latency.

**2. Explain the shared responsibility model with an example.**
AWS secures the physical infrastructure, hardware, network and managed service software. I secure my data, IAM, network rules and configuration. For EC2 I also patch the OS. For RDS, AWS patches the engine, but I control who can connect and whether encryption is on. If my S3 bucket is made public, that is my responsibility.

**3. What is an IAM role and why prefer it over an IAM user?**
A role is an identity with permissions but no long-term credentials. A trusted principal assumes it and gets temporary credentials from STS. Roles avoid static keys, expire automatically, and every session is traceable. Users with access keys are a leak risk.

**4. How does AWS evaluate whether a request is allowed?**
Default is deny. AWS checks all applicable policies: if any explicit deny matches, the request is denied. Otherwise it needs an allow, and all ceilings (SCPs, RCPs, permissions boundaries, session policies) must also allow. In the same account, an allow in either the identity or resource policy is enough; cross-account, both must allow.

**5. What is an SCP? Can it grant permissions?**
A Service Control Policy in AWS Organizations sets the maximum permissions for principals in member accounts. It cannot grant anything; it only filters. Even an account admin cannot do what an SCP denies. SCPs do not affect the management account.

**6. Identity-based vs resource-based policy?**
Identity-based policies are attached to users, groups or roles and say what that identity can do. Resource-based policies are attached to resources like S3 buckets, SQS queues or KMS keys, include a Principal element, and say who can access that resource. Resource policies make cross-account access possible without assuming a role.

**7. What is a permissions boundary used for?**
It caps the maximum permissions of a user or role. Effective permissions are the intersection of identity policies and the boundary. It is mainly used to let developers create roles safely without being able to escalate privileges.

**8. How would you give a CI pipeline access to deploy to AWS without storing keys?**
Use OIDC federation. Register the CI provider (GitHub or Azure DevOps) as an IAM OIDC identity provider, create a deploy role whose trust policy allows `sts:AssumeRoleWithWebIdentity` only for my repository and branch via the `sub` claim, and have the pipeline exchange its JWT for short-lived credentials.

**9. What is the confused deputy problem and how do you prevent it?**
A service or third party with permission to act for many customers is tricked into using its access on your resources for someone else. Prevent it with `sts:ExternalId` for third-party role assumption and `aws:SourceArn` / `aws:SourceAccount` conditions in trust and resource policies for AWS services.

**10. Why use multiple AWS accounts?**
Accounts are the strongest isolation boundary. Separate accounts limit blast radius, separate billing, separate service quotas, and make compliance easier. Use Organizations, OUs, SCPs and Control Tower to manage them centrally.

**11. How do you protect the root user?**
Enable MFA (ideally a hardware key or passkey), delete any root access keys, never use it for daily work, use a shared company mailbox, store credentials in a vault, and in Organizations consider centralized root access management to remove member account root credentials.

**12. What does IAM Identity Center give you?**
Central workforce access to many accounts: one login (often federated from Entra ID or Okta), permission sets mapped to roles in each account, temporary credentials for console and CLI, and central on- and off-boarding.

**13. A Lambda function gets AccessDenied reading an S3 object. How do you debug?**
Check the function's execution role policy has `s3:GetObject` on `bucket/*` (not just the bucket ARN). Check the bucket policy for explicit denies (for example VPC endpoint or HTTPS conditions). If the object uses SSE-KMS, check `kms:Decrypt` in the role and the key policy. Check SCPs. Look at the CloudTrail event and use the policy simulator.

**14. What is ABAC?**
Attribute-based access control: permissions based on tags. For example, allow actions when `aws:ResourceTag/team` equals `aws:PrincipalTag/team`. It scales better than listing resources per role because new resources only need correct tags.

**15. What are temporary credentials made of and how long do they last?**
An access key ID (starting ASIA), a secret access key and a session token. AssumeRole sessions default to one hour and can be configured up to the role's maximum session duration (up to 12 hours); role chaining is limited to one hour.

**16. What is `iam:PassRole` and why is it dangerous?**
It allows a principal to attach a role to a service, like launching EC2 with an instance profile or creating a Lambda with an execution role. If allowed on any role, a user can pass an admin role to a resource they control and escalate privileges. Limit it to specific role ARNs and, ideally, specific services with `iam:PassedToService`.

**17. Name the six Well-Architected pillars.**
Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.

**18. CapEx vs OpEx: why does it matter for architecture?**
CapEx forces guessing capacity up front; OpEx lets you pay as you grow. This changes design: you can scale elastically and experiment, but you must actively manage costs because nothing stops spending automatically.

**19. Does an AWS budget stop resources when exceeded?**
No, by default it only alerts. You can configure Budget Actions to apply restrictive IAM or SCP policies or stop specific EC2/RDS instances, but most teams use alerts plus anomaly detection and human response.

**20. How does an application on ECS get AWS credentials?**
Through the task role. The ECS agent exposes temporary credentials at a local endpoint, and the AWS SDK's default credential chain finds them automatically. No keys in code or environment variables. The separate task execution role is used by ECS itself to pull images, inject secrets and write logs.

