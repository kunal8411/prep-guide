# Infrastructure as Code and Terraform

> A complete guide from zero to advanced. You already know Docker, Kubernetes and the core AWS services. This guide shows you how to stop building AWS by clicking in the console and start describing it in code that you review, test and deploy like any other code.

## What you will learn

- What problem Infrastructure as Code (IaC) solves, and why "click-ops" fails at scale.
- The difference between declarative and imperative tools.
- The Terraform workflow: `init`, `plan`, `apply`, `destroy`.
- The building blocks of the Terraform language (HCL): providers, resources, data sources, variables, outputs, locals and expressions.
- How to create many similar things with `count`, `for_each` and `dynamic` blocks.
- Terraform state: what it is, why it matters, how to keep it in S3, how locking works, and how secrets leak into it.
- Modules: how to write them, how to use them, and how to use the public registry.
- How to run several environments (dev, test, prod) safely.
- Refactoring and adoption tools: `import` blocks, `moved` blocks, `removed` blocks.
- Drift detection, lifecycle rules, formatting, validation, linting and security scanning.
- How Terraform runs in a CI pipeline.
- How Terraform compares with OpenTofu, AWS CDK, CloudFormation and Pulumi.
- A full worked example: VPC + Application Load Balancer + ECS Fargate service + RDS database, written as modules, with `dev` and `prod` environments.

## Table of contents

1. [Why Infrastructure as Code](#1-why-infrastructure-as-code)
2. [Declarative vs imperative](#2-declarative-vs-imperative)
3. [Installing Terraform and your first project](#3-installing-terraform-and-your-first-project)
4. [The core workflow: init, plan, apply, destroy](#4-the-core-workflow-init-plan-apply-destroy)
5. [Providers](#5-providers)
6. [Resources](#6-resources)
7. [Data sources](#7-data-sources)
8. [Variables, outputs and locals](#8-variables-outputs-and-locals)
9. [Expressions and functions](#9-expressions-and-functions)
10. [count vs for_each](#10-count-vs-for_each)
11. [Dynamic blocks](#11-dynamic-blocks)
12. [State](#12-state)
13. [Remote state in S3 and locking](#13-remote-state-in-s3-and-locking)
14. [Sensitive data and secrets](#14-sensitive-data-and-secrets)
15. [Modules](#15-modules)
16. [Environments: workspaces vs separate folders](#16-environments-workspaces-vs-separate-folders)
17. [Import, moved and removed blocks](#17-import-moved-and-removed-blocks)
18. [Drift and drift detection](#18-drift-and-drift-detection)
19. [Lifecycle rules and dependencies](#19-lifecycle-rules-and-dependencies)
20. [Code quality: fmt, validate, tflint, checkov, trivy](#20-code-quality-fmt-validate-tflint-checkov-trivy)
21. [Testing Terraform](#21-testing-terraform)
22. [Terraform in CI/CD](#22-terraform-in-cicd)
23. [Comparisons: OpenTofu, CloudFormation, AWS CDK, Pulumi](#23-comparisons-opentofu-cloudformation-aws-cdk-pulumi)
24. [Full example: VPC + ALB + ECS Fargate + RDS with dev and prod](#24-full-example-vpc--alb--ecs-fargate--rds-with-dev-and-prod)
25. [Common mistakes](#25-common-mistakes)
26. [Key takeaways](#key-takeaways)
27. [Interview questions](#interview-questions)

---

## 1. Why Infrastructure as Code

### 1.1 The problem: "click-ops"

**Infrastructure** means everything your application needs to run that is not your code: networks, load balancers, servers or containers, databases, DNS records, certificates, IAM roles, queues, storage buckets and so on.

**Click-ops** is the habit of building infrastructure by clicking in a web console (for example the AWS console). It feels fast the first time. It causes real pain later:

| Problem | What it looks like in real life |
|---|---|
| **No record** | Nobody knows why the security group allows port 3389 from `0.0.0.0/0`. The person who added it left last year. |
| **Not repeatable** | "Build UAT exactly like production" takes three days and still differs in ten small ways. |
| **Drift** | Someone changes a setting in production during an incident and never tells anyone. Test and production slowly become different. **Drift** means the real infrastructure no longer matches what you think it is. |
| **No review** | A change to a production database goes in with no second pair of eyes. |
| **No rollback** | You cannot "undo" a set of console clicks. |
| **Slow disaster recovery** | If a region or account is lost, rebuilding by hand takes days. |
| **Knowledge in heads** | Only one person knows how to set up the load balancer. That person is on holiday. |

### 1.2 The solution: describe infrastructure in code

**Infrastructure as Code (IaC)** means you describe your infrastructure in text files, store those files in Git, and use a tool to make the real world match the files.

Analogy: click-ops is like cooking from memory. IaC is like cooking from a written recipe. The recipe can be shared, reviewed, improved, and followed again by anyone, and the dish comes out the same each time.

What you gain:

- **Version history.** Git shows who changed what, when and why (the commit message and the pull request).
- **Code review.** Infrastructure changes go through pull requests, exactly like application code.
- **Repeatability.** The same code builds dev, test, UAT and production. Differences are explicit variables, not accidents.
- **Preview before change.** Terraform shows a plan ("I will create 3 things, change 1, destroy 0") before it touches anything.
- **Automation.** A pipeline can apply the change, so nobody needs admin access to production on their laptop.
- **Documentation for free.** The code *is* the documentation of what exists.
- **Fast recovery.** Rebuilding an environment is one command (plus restoring data).

### 1.3 What IaC does not solve

Be honest about limits, because interviewers like this:

- IaC builds infrastructure. It does not back up your **data**. If you destroy a database, Terraform can recreate an empty one, not the rows.
- IaC does not stop people from clicking in the console. You need permissions (IAM) and culture to stop that.
- IaC code can be bad code. Copy-pasted, untested Terraform is still a mess, just a version-controlled mess.

---

## 2. Declarative vs imperative

There are two ways to tell a computer what to build.

**Imperative** means you list the *steps*. "Create a VPC. Then create two subnets. Then create a security group." A Bash script calling the AWS CLI is imperative:

```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16
aws ec2 create-subnet --vpc-id vpc-0abc --cidr-block 10.0.1.0/24
```

Run that script twice and you get **two** VPCs. The script does not know what already exists. You must write all the "check if it exists, then update, else create" logic yourself.

**Declarative** means you describe the *end result* and the tool works out the steps. "There should be one VPC with this CIDR and two subnets." Terraform is declarative:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

Run it twice and you still have **one** VPC. The second run says "No changes". This property is called **idempotency**: doing the same thing many times has the same result as doing it once.

Analogy: imperative is giving a taxi driver turn-by-turn directions. Declarative is giving the driver the address and letting them choose the route.

```
Declarative tool loop (how Terraform thinks)

   Desired state           Current state
   (your .tf files)        (state file + real cloud)
          \                     /
           \                   /
            v                 v
          +---------------------+
          |  compare (diff)     |
          +---------------------+
                    |
                    v
          Plan: create / update / replace / destroy
                    |
                    v
          Apply: call cloud APIs in the right order
```

| | Imperative | Declarative |
|---|---|---|
| You write | Steps | Desired end state |
| Running twice | Often creates duplicates or fails | No changes |
| Examples | Bash + AWS CLI, Ansible (partly), SDK scripts | Terraform, OpenTofu, CloudFormation, Kubernetes YAML |
| Good for | One-off tasks, configuring inside a server | Cloud resources that must stay in a known state |

Note: tools such as AWS CDK and Pulumi let you write in a general-purpose language (TypeScript, C#), which *looks* imperative, but they still produce a declarative desired state that an engine compares with reality. More on that in section 23.

### 2.1 Terraform in one paragraph

**Terraform** is an open-source-style IaC tool made by HashiCorp (now part of IBM since 2025). You write files in **HCL** (HashiCorp Configuration Language) ending in `.tf`. Terraform talks to clouds and services through plugins called **providers** (AWS, Azure, GitHub, Datadog, and thousands more). It keeps a **state file** that remembers what it built. Since version 1.6 (August 2023) Terraform uses the Business Source License (BSL), which is not an open-source license; a community fork called **OpenTofu** (Linux Foundation, MPL 2.0 license) is almost a drop-in replacement. Everything in this guide works on both unless stated.

---

## 3. Installing Terraform and your first project

### 3.1 Install

On Windows (with winget), macOS (Homebrew) or Linux:

```bash
# Windows
winget install Hashicorp.Terraform

# macOS
brew tap hashicorp/tap && brew install hashicorp/tap/terraform

# Check
terraform -version
```

Typical output:

```
Terraform v1.14.x
on windows_amd64
```

Tip: teams often use a version manager (`tfenv`, or `tenv`, which handles both Terraform and OpenTofu) so every developer and the pipeline use exactly the same version.

You also need AWS credentials. On your laptop the simplest safe option is AWS IAM Identity Center (SSO):

```bash
aws configure sso          # one-time setup, creates a profile
aws sso login --profile dev
export AWS_PROFILE=dev     # PowerShell: $env:AWS_PROFILE = "dev"
aws sts get-caller-identity
```

Avoid long-lived access keys on laptops. In CI you will use OIDC (covered in the CI/CD guide).

### 3.2 Your first project

Create a folder `hello-terraform` with one file, `main.tf`:

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "eu-west-2"
}

resource "aws_s3_bucket" "notes" {
  bucket = "kk-hello-terraform-notes-12345" # bucket names are global; make it unique

  tags = {
    Project = "hello-terraform"
    Owner   = "kunal"
  }
}
```

What each block means:

- `terraform { ... }` sets rules for Terraform itself: the minimum Terraform version and which providers (plugins) to download.
- `provider "aws" { ... }` configures the AWS plugin: which region to use.
- `resource "aws_s3_bucket" "notes" { ... }` declares one S3 bucket. `aws_s3_bucket` is the **resource type**. `notes` is the **local name** you use to refer to it inside your code. The full address is `aws_s3_bucket.notes`.

The `~> 6.0` is a **version constraint**. `~>` is the "pessimistic" operator: `~> 6.0` means "6.0 or newer, but below 7.0". It lets you get bug fixes but not breaking major versions. (AWS provider v6 was released in mid-2025. If your team is on v5, the syntax in this guide is almost all the same.)

---

## 4. The core workflow: init, plan, apply, destroy

```
  write .tf  -->  terraform init  -->  terraform plan  -->  terraform apply
                   (download           (preview the        (make the
                    providers,          changes)            changes,
                    set up backend)                         update state)

                                     later: terraform destroy (delete everything)
```

### 4.1 `terraform init`

Run this first in every new folder, and again after you add a provider or module or change the backend.

```bash
terraform init
```

```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 6.0"...
- Installing hashicorp/aws v6.x.y...
- Installed hashicorp/aws v6.x.y (signed by HashiCorp)

Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository...

Terraform has been successfully initialized!
```

It creates:

- `.terraform/` folder: downloaded provider binaries and modules. **Do not commit it** (add it to `.gitignore`).
- `.terraform.lock.hcl`: the **dependency lock file**. It records the exact provider versions and their checksums. **Do commit it**, so everyone uses the same provider version. It is like `package-lock.json` in Node.

To upgrade providers within your constraints: `terraform init -upgrade`.

### 4.2 `terraform plan`

```bash
terraform plan
```

```
Terraform used the selected providers to generate the following execution plan.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_s3_bucket.notes will be created
  + resource "aws_s3_bucket" "notes" {
      + arn             = (known after apply)
      + bucket          = "kk-hello-terraform-notes-12345"
      + id              = (known after apply)
      + tags            = {
          + "Owner"   = "kunal"
          + "Project" = "hello-terraform"
        }
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

How to read the symbols:

| Symbol | Meaning |
|---|---|
| `+` | create |
| `-` | destroy |
| `~` | update in place (the resource stays, a setting changes) |
| `-/+` | destroy and then create a replacement (**replace**) |
| `+/-` | create the replacement first, then destroy the old one (when `create_before_destroy` is set) |
| `<=` | read (a data source) |

`(known after apply)` means the value is only known once AWS creates the thing, for example its ID or ARN.

**Always read the plan.** The most important habit in Terraform is looking for unexpected `-` and `-/+` lines. A "replace" on a database means data loss unless you have a snapshot. Look for the words `# forces replacement` next to an attribute: that attribute cannot be changed in place.

Save a plan to a file so that apply does exactly what you reviewed:

```bash
terraform plan -out=tfplan
terraform show tfplan          # human readable
terraform show -json tfplan    # machine readable (used by policy tools)
```

Useful flags:

- `-var="name=value"` and `-var-file="dev.tfvars"` set variables.
- `-target=aws_s3_bucket.notes` plans only one resource. Use only in emergencies; it is easy to leave things half-done.
- `-refresh-only` shows only drift (differences between state and the real world) without proposing code changes.
- `-detailed-exitcode` returns exit code `0` = no changes, `1` = error, `2` = changes present. Very useful in pipelines and drift checks.
- `-destroy` previews a destroy.

### 4.3 `terraform apply`

```bash
terraform apply           # makes a new plan, shows it, asks "yes"
terraform apply tfplan    # applies a saved plan, no question
```

```
aws_s3_bucket.notes: Creating...
aws_s3_bucket.notes: Creation complete after 2s [id=kk-hello-terraform-notes-12345]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

After apply, Terraform writes `terraform.tfstate`. Run `terraform plan` again and you get:

```
No changes. Your infrastructure matches the configuration.
```

That is idempotency in action.

Terraform creates resources **in parallel** where it can (10 at a time by default, `-parallelism=n`), following the dependency graph. If `B` refers to `A`, `A` is created first.

If an apply fails halfway, nothing is rolled back automatically. Resources that were created stay, and state records them. Fix the problem and run apply again; Terraform continues from where reality is now. Terraform is **not transactional**.

### 4.4 `terraform destroy`

```bash
terraform destroy
```

```
Plan: 0 to add, 0 to change, 1 to destroy.
Do you really want to destroy all resources?
  Enter a value: yes
aws_s3_bucket.notes: Destroying... [id=kk-hello-terraform-notes-12345]
Destroy complete! Resources: 1 destroyed.
```

In real teams you rarely run `destroy` against shared environments. To delete one thing, delete it from the code and apply.

### 4.5 Other everyday commands

| Command | What it does |
|---|---|
| `terraform fmt -recursive` | Formats all `.tf` files to the standard style. |
| `terraform validate` | Checks syntax and types without calling AWS. |
| `terraform output` | Prints the outputs. `-json` for scripts, `-raw name` for one plain value. |
| `terraform state list` | Lists everything in state. |
| `terraform state show aws_s3_bucket.notes` | Shows the stored attributes of one resource. |
| `terraform console` | Interactive prompt to test expressions and functions. |
| `terraform graph` | Prints the dependency graph (DOT format). |
| `terraform providers` | Shows which providers each module needs. |
| `terraform force-unlock LOCK_ID` | Removes a stuck lock (careful, see section 13). |
| `terraform test` | Runs `.tftest.hcl` tests (section 21). |

---

## 5. Providers

A **provider** is a plugin that knows how to talk to one API. The AWS provider turns `resource "aws_s3_bucket"` into calls to the S3 API. Providers are downloaded from the **Terraform Registry** (`registry.terraform.io`; OpenTofu uses `registry.opentofu.org`, which mirrors the same providers).

### 5.1 Configuring the AWS provider

```hcl
provider "aws" {
  region = var.region

  # Tags added to every resource that supports tags. Saves a lot of repetition.
  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "terraform"
      Repository  = "sbfe-infra"
    }
  }
}
```

Where do credentials come from? The AWS provider uses the standard AWS credential chain, in this order roughly: provider arguments (do not hard-code keys!), environment variables (`AWS_ACCESS_KEY_ID`, `AWS_PROFILE`, `AWS_ROLE_ARN` with web identity), the shared config/credentials files (`~/.aws/`), and finally the container or EC2 instance role. In CI with OIDC, the pipeline sets environment variables and the provider just works.

You can also make the provider **assume a role**, which is common when one pipeline deploys into several AWS accounts:

```hcl
provider "aws" {
  region = "eu-west-2"
  assume_role {
    role_arn     = "arn:aws:iam::222222222222:role/terraform-deploy"
    session_name = "terraform"
  }
}
```

### 5.2 Several configurations of one provider: aliases

Some things must live in a specific region. For example, a CloudFront certificate must be in `us-east-1`. Use an **alias**:

```hcl
provider "aws" {
  region = "eu-west-2"
}

provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

resource "aws_acm_certificate" "cdn" {
  provider          = aws.us_east_1
  domain_name       = "app.example.com"
  validation_method = "DNS"
}
```

Note: AWS provider v6 also added an optional `region` argument on most resources, so one provider configuration can manage resources in several regions. Aliases still work and are still common.

### 5.3 Version constraints

| Constraint | Meaning |
|---|---|
| `= 6.12.0` | exactly this version |
| `>= 6.0` | this or newer (risky: allows 7.x with breaking changes) |
| `~> 6.12` | `>= 6.12, < 7.0` |
| `~> 6.12.0` | `>= 6.12.0, < 6.13.0` |
| `>= 6.0, < 7.0` | explicit range |

Rule of thumb: in root configurations use `~> MAJOR.MINOR`. In reusable modules, use a wide lower bound (`>= 5.0`) so the module works for many callers. The lock file pins the exact version anyway.

---

## 6. Resources

A **resource** is one infrastructure object Terraform manages: a VPC, a subnet, a security group rule, an IAM role, a DNS record.

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTPS in"
  vpc_id      = aws_vpc.main.id     # reference to another resource's attribute
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}
```

Key ideas:

- **Arguments** are what you set (`name`, `vpc_id`). **Attributes** are what you can read after creation (`id`, `arn`). Many arguments are also readable as attributes.
- **References** like `aws_vpc.main.id` do two jobs: they pass a value, and they tell Terraform about a **dependency** (create the VPC first). You almost never need to order things yourself.
- **Nested blocks** (like `default_tags { ... }` or `ingress { ... }`) group related settings.
- Some arguments **force replacement**: changing them deletes and recreates the resource (for example the `cidr_block` of a subnet, or the `engine` of an RDS instance). The plan says `# forces replacement`.

Tip: AWS has both old-style inline rules (`ingress {}` blocks inside `aws_security_group`) and the newer separate resources (`aws_vpc_security_group_ingress_rule`). Prefer the separate resources. Mixing the two styles on one security group makes Terraform fight itself.

### 6.1 Meta-arguments

**Meta-arguments** work on every resource type, because they belong to Terraform, not to the provider:

| Meta-argument | Purpose |
|---|---|
| `depends_on` | Add a dependency Terraform cannot see from references. |
| `count` | Create N copies. |
| `for_each` | Create one copy per item of a map or set. |
| `provider` | Pick a non-default provider configuration (alias). |
| `lifecycle` | Change how create/update/destroy behaves. |

Each is covered below.

---

## 7. Data sources

A **data source** *reads* something that already exists, without managing it. Use it to look up things created outside this configuration: the current account ID, the latest Amazon Linux AMI, a VPC built by another team, a secret.

```hcl
data "aws_caller_identity" "current" {}
data "aws_region" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_vpc" "shared" {
  tags = {
    Name = "shared-network"
  }
}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}
```

You refer to data sources with the `data.` prefix: `data.aws_vpc.shared.id`.

A very common one is the IAM policy document, which builds IAM JSON from HCL so you get syntax checking instead of hand-written JSON strings:

```hcl
data "aws_iam_policy_document" "ecs_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "task" {
  name               = "app-task-role"
  assume_role_policy = data.aws_iam_policy_document.ecs_assume.json
}
```

Resource vs data source in one line: a **resource** says "make this exist and own it"; a **data source** says "find this and tell me about it".

---

## 8. Variables, outputs and locals

Think of a Terraform folder (a **module**) as a function:

- **Input variables** are the function's parameters.
- **Outputs** are the return values.
- **Locals** are local variables inside the function body.

### 8.1 Input variables

```hcl
# variables.tf
variable "environment" {
  description = "Environment name, e.g. dev or prod"
  type        = string

  validation {
    condition     = contains(["dev", "test", "uat", "prod"], var.environment)
    error_message = "environment must be one of dev, test, uat, prod."
  }
}

variable "desired_count" {
  description = "Number of running tasks"
  type        = number
  default     = 1
}

variable "allowed_cidrs" {
  type    = list(string)
  default = []
}

variable "tags" {
  type    = map(string)
  default = {}
}

variable "db" {
  type = object({
    instance_class    = string
    allocated_storage = number
    multi_az          = optional(bool, false)   # optional attribute with default
  })
}

variable "db_password" {
  type      = string
  sensitive = true    # hidden in plan output
  nullable  = false
}
```

Types: `string`, `number`, `bool`, `list(T)`, `set(T)`, `map(T)`, `object({...})`, `tuple([...])`, and `any`.

How values are set, from lowest to highest priority (later wins):

1. `default` in the variable block.
2. Environment variables `TF_VAR_name` (for example `TF_VAR_environment=dev`).
3. `terraform.tfvars` and `terraform.tfvars.json`, loaded automatically.
4. `*.auto.tfvars` files, loaded automatically in alphabetical order.
5. `-var-file=...` and `-var=...` on the command line, in the order given.

If a required variable (no default) has no value, `plan` asks for it interactively. In CI that would hang, so CI runs use `-input=false`, which turns the prompt into an error.

Example `dev.tfvars`:

```hcl
environment   = "dev"
desired_count = 1
db = {
  instance_class    = "db.t4g.micro"
  allocated_storage = 20
}
```

### 8.2 Outputs

```hcl
# outputs.tf
output "alb_dns_name" {
  description = "Public DNS name of the load balancer"
  value       = aws_lb.app.dns_name
}

output "db_endpoint" {
  value     = aws_db_instance.app.endpoint
  sensitive = true
}
```

Outputs are printed after `apply`, can be read by scripts (`terraform output -raw alb_dns_name`), and are how a child module passes values back to its caller.

### 8.3 Locals

Locals give a name to an expression so you do not repeat it.

```hcl
locals {
  name_prefix = "${var.project}-${var.environment}"

  common_tags = merge(var.tags, {
    Environment = var.environment
    Project     = var.project
  })

  is_prod = var.environment == "prod"
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${local.name_prefix}"
  retention_in_days = local.is_prod ? 90 : 14
  tags              = local.common_tags
}
```

Note the different keywords: the block is `locals` (plural), but you refer to one as `local.name` (singular).

Variables vs locals: a **variable** is set from outside; a **local** is computed inside and cannot be overridden by the caller.

---

## 9. Expressions and functions

HCL is not a full programming language, but it has enough expressions to be flexible.

### 9.1 Strings and interpolation

```hcl
name = "${var.project}-${var.environment}-api"

# Heredoc for multi-line text
user_data = <<-EOT
  #!/bin/bash
  echo "Environment: ${var.environment}"
EOT
```

### 9.2 Conditionals

```hcl
instance_class = var.environment == "prod" ? "db.r6g.large" : "db.t4g.micro"
```

Both sides must have the same type.

### 9.3 `for` expressions

```hcl
locals {
  upper_names = [for n in var.names : upper(n)]                    # list -> list
  name_to_len = { for n in var.names : n => length(n) }            # list -> map
  public_only = [for s in var.subnets : s.id if s.public]          # with filter
}
```

### 9.4 Splat expressions

`aws_subnet.private[*].id` gives a list of all IDs when the resource uses `count`. With `for_each` (which produces a map) use `values(aws_subnet.private)[*].id` or a `for` expression.

### 9.5 Useful built-in functions

Try them in `terraform console`:

```
> cidrsubnet("10.0.0.0/16", 8, 1)
"10.0.1.0/24"
> merge({a = 1}, {b = 2})
{ "a" = 1, "b" = 2 }
> lookup({dev = 1, prod = 3}, "prod", 1)
3
> coalesce("", "fallback")
"fallback"
> try(var.settings.timeout, 30)
30
> jsonencode({name = "app", port = 8080})
"{\"name\":\"app\",\"port\":8080}"
> slice(["a","b","c","d"], 0, 2)
["a", "b"]
```

| Group | Functions you will use often |
|---|---|
| Strings | `format`, `join`, `split`, `replace`, `lower`, `upper`, `trimspace`, `startswith` |
| Collections | `length`, `merge`, `concat`, `flatten`, `keys`, `values`, `lookup`, `contains`, `distinct`, `toset`, `zipmap`, `slice` |
| Network | `cidrsubnet`, `cidrhost`, `cidrsubnets` |
| Encoding | `jsonencode`, `jsondecode`, `yamlencode`, `base64encode` |
| Files | `file`, `templatefile`, `fileexists` |
| Errors | `try`, `can`, `coalesce` |

Since Terraform 1.8, providers can also ship their own functions, called like `provider::aws::arn_parse(...)`.

`templatefile` is great for longer text such as JSON policies or scripts:

```hcl
user_data = templatefile("${path.module}/userdata.sh.tftpl", {
  environment = var.environment
})
```

`path.module` is the folder of the current module. Always use it for file paths inside modules.


---

## 10. count vs for_each

Both create several copies of a resource from one block. Choosing the wrong one is one of the most common causes of accidental destroys.

### 10.1 `count`

```hcl
variable "azs" {
  default = ["eu-west-2a", "eu-west-2b", "eu-west-2c"]
}

resource "aws_subnet" "private" {
  count             = length(var.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = var.azs[count.index]
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 10)
}
```

Addresses are numbered: `aws_subnet.private[0]`, `[1]`, `[2]`.

**The danger.** Remove `"eu-west-2a"` from the start of the list. Now index 0 is `2b`, index 1 is `2c`. Terraform sees that *every* subnet's AZ changed, and AZ forces replacement, so it plans to destroy and recreate all of them (and anything inside them). The items are identified by **position**, and positions shifted.

```
count: identity = position

before:  [0]=2a   [1]=2b   [2]=2c
after:   [0]=2b   [1]=2c                 <- everything shifts
plan:    [0] replace, [1] replace, [2] destroy
```

Good uses of `count`:

- Identical copies where order does not matter.
- Turning a resource on or off: `count = var.enable_bastion ? 1 : 0`. Refer to it as `aws_instance.bastion[0]`, or safely as `one(aws_instance.bastion[*].id)`.

### 10.2 `for_each`

```hcl
variable "subnets" {
  type = map(object({
    az   = string
    cidr = string
  }))
  default = {
    a = { az = "eu-west-2a", cidr = "10.0.10.0/24" }
    b = { az = "eu-west-2b", cidr = "10.0.11.0/24" }
    c = { az = "eu-west-2c", cidr = "10.0.12.0/24" }
  }
}

resource "aws_subnet" "private" {
  for_each          = var.subnets
  vpc_id            = aws_vpc.main.id
  availability_zone = each.value.az
  cidr_block        = each.value.cidr
  tags              = { Name = "private-${each.key}" }
}
```

Addresses use keys: `aws_subnet.private["a"]`, `["b"]`, `["c"]`. Remove `a` and only `["a"]` is destroyed. The others are untouched, because identity is the **key**, not the position.

`for_each` accepts a **map** or a **set of strings**. A list must be converted: `for_each = toset(var.bucket_names)`.

Rule: **default to `for_each`**. Use `count` only for on/off switches or truly identical copies.

A limitation: the keys of `for_each` must be known at plan time. You cannot use a value that is `(known after apply)` (such as an ID of a resource being created in the same run) as a key. Use static names as keys and put the unknown values in the values.

### 10.3 Converting a list of objects for `for_each`

```hcl
variable "users" {
  type = list(object({ name = string, role = string }))
}

resource "aws_iam_user" "this" {
  for_each = { for u in var.users : u.name => u }
  name     = each.key
  tags     = { Role = each.value.role }
}
```

### 10.4 Nested loops with `flatten`

You want one rule per (security group, port) pair:

```hcl
locals {
  sg_ports = {
    web = [80, 443]
    api = [8080]
  }

  sg_port_pairs = flatten([
    for sg, ports in local.sg_ports : [
      for p in ports : { sg = sg, port = p }
    ]
  ])
}

resource "aws_vpc_security_group_ingress_rule" "rules" {
  for_each          = { for x in local.sg_port_pairs : "${x.sg}-${x.port}" => x }
  security_group_id = aws_security_group.this[each.value.sg].id
  cidr_ipv4         = "10.0.0.0/16"
  from_port         = each.value.port
  to_port           = each.value.port
  ip_protocol       = "tcp"
}
```

---

## 11. Dynamic blocks

`count` and `for_each` repeat whole resources. A **dynamic block** repeats a **nested block** inside one resource.

Without dynamic blocks:

```hcl
resource "aws_lb_listener_rule" "x" {
  # ...
  condition { path_pattern { values = ["/api/*"] } }
  condition { host_header  { values = ["api.example.com"] } }
}
```

With a dynamic block driven by a variable:

```hcl
variable "ingress_ports" {
  default = [80, 443]
}

resource "aws_security_group" "legacy" {
  name   = "legacy"
  vpc_id = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

Inside `content`, the iterator is named after the block (`ingress.value`, `ingress.key`). You can rename it with `iterator = port`.

An optional block (present or absent):

```hcl
dynamic "logging" {
  for_each = var.log_bucket == null ? [] : [var.log_bucket]
  content {
    target_bucket = logging.value
  }
}
```

Warning: dynamic blocks make code harder to read. Use them in reusable modules where callers really need flexibility. In a root configuration with fixed values, write the blocks out.

---

## 12. State

### 12.1 What state is

**State** is Terraform's memory of what it built. It is a JSON file (`terraform.tfstate`) that maps each resource address in your code to a real object in the cloud.

```
  Your code                 State (memory)                  AWS (reality)
  -----------               ----------------------          ---------------
  aws_vpc.main      <-->    aws_vpc.main = vpc-0a1b2c  <--> vpc-0a1b2c
  aws_subnet.a      <-->    aws_subnet.a = subnet-111  <--> subnet-111
```

Analogy: you are the manager of a warehouse. Your code is the list of what *should* be on the shelves. Reality is the shelves themselves. State is your inventory book that says "shelf 4 holds item vpc-0a1b2c, and I put it there". Without the book you cannot tell which items on the shelves are yours.

Why Terraform needs it:

1. **Mapping.** AWS has no idea that `vpc-0a1b2c` is "aws_vpc.main". State keeps that link.
2. **Knowing what to delete.** If you remove a resource from code, Terraform only knows to destroy it because state says it exists.
3. **Performance.** Terraform stores attributes so it does not have to rediscover everything.
4. **Dependencies.** State remembers dependencies for correct destroy order even after the code is gone.

What happens in `plan`:

1. **Refresh**: read each resource in state from the real API, to see the current reality.
2. **Compare**: desired (code) vs current (refreshed state).
3. **Plan**: the list of actions.

A small piece of a state file:

```json
{
  "version": 4,
  "terraform_version": "1.14.0",
  "serial": 12,
  "lineage": "6b1f...",
  "resources": [
    {
      "mode": "managed",
      "type": "aws_s3_bucket",
      "name": "notes",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        { "attributes": { "id": "kk-hello-terraform-notes-12345", "arn": "arn:aws:s3:::kk-...", "...": "..." } }
      ]
    }
  ]
}
```

`serial` goes up on every write. `lineage` is a unique ID of this state's history, which stops you accidentally pushing an unrelated state over it.

### 12.2 Rules for state

- **Never edit the state file by hand.** Use `terraform state` commands, or better, `moved`/`import`/`removed` blocks.
- **Never commit state to Git.** It contains secrets (section 14), and Git cannot lock it.
- **Never share a local state file** by copying it around. Use a remote backend.
- **Back it up.** With S3, turn on bucket versioning so you can roll back a broken state.

### 12.3 State commands

| Command | Use |
|---|---|
| `terraform state list` | List resource addresses. |
| `terraform state show ADDR` | Show one resource's attributes. |
| `terraform state mv OLD NEW` | Rename in state (prefer `moved` blocks). |
| `terraform state rm ADDR` | Forget a resource without deleting it in AWS (prefer `removed` blocks). |
| `terraform state pull > backup.json` | Download the current remote state. |
| `terraform state push file.json` | Upload state (dangerous, last resort). |
| `terraform import ADDR ID` | Old CLI import (prefer `import` blocks). |

---

## 13. Remote state in S3 and locking

### 13.1 Why remote state

With **local state**, the file lives on one laptop. Two problems:

1. Your colleague cannot see it, so their plan thinks nothing exists and tries to create everything again.
2. Two people can run `apply` at the same time and corrupt it.

A **backend** is where Terraform stores state. The S3 backend stores it in an S3 bucket, shared by the team and the pipeline.

### 13.2 Bootstrap: the chicken-and-egg problem

You need a bucket to store state, but you want to create the bucket with Terraform. Common solutions:

- Create the state bucket once with a small separate Terraform configuration that uses local state (then optionally migrate that state into the bucket), or
- Create it with a short CLI script or CloudFormation stack, documented in the README.

Bootstrap configuration:

```hcl
# bootstrap/main.tf  (run once per AWS account)
resource "aws_s3_bucket" "tfstate" {
  bucket = "acme-tfstate-123456789012-eu-west-2"
  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "tfstate" {
  bucket                  = aws_s3_bucket.tfstate.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### 13.3 Configuring the S3 backend

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate-123456789012-eu-west-2"
    key          = "app/dev/terraform.tfstate"   # path inside the bucket
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true                          # S3 native locking
  }
}
```

Then run `terraform init`. If you already had local state, Terraform asks:

```
Do you want to copy existing state to the new backend?
  Enter a value: yes
```

Backend blocks **cannot use variables** in Terraform (they are read before variables exist). Two common workarounds:

- **Partial configuration**: leave some settings out of the block and pass them at init time:

  ```bash
  terraform init -backend-config="key=app/prod/terraform.tfstate"
  # or a file
  terraform init -backend-config=backend-prod.hcl
  ```

- Separate folders per environment, each with its own hard-coded backend block (section 16).

(OpenTofu 1.8+ allows variables and locals in the backend block, as long as they are known early. This is one of the small differences between the two tools.)

### 13.4 State locking

**Locking** means only one Terraform run can change a given state at a time. When `plan` or `apply` starts, Terraform takes a lock; when it ends, it releases it. A second run that tries at the same time waits or fails.

Analogy: the state file is a shared notebook. The lock is the single pen. Whoever holds the pen can write; everyone else waits.

```
Engineer A                        S3 bucket                        Engineer B
----------                        ---------                        ----------
terraform apply
  create lock  ---------------->  app/dev/terraform.tfstate.tflock
                                  (lock exists)
                                                                   terraform apply
                                  lock exists?  <------------------ try create lock
                                  yes -> refuse ------------------> Error acquiring the state lock
  read state, apply changes
  write new state ------------->  terraform.tfstate (serial 13)
  delete lock  ---------------->  (no lock)
                                                                   retry -> gets lock,
                                                                   reads serial 13, plans again
```

What B sees:

```
Error: Error acquiring the state lock

Error message: operation error S3: PutObject, ... PreconditionFailed
Lock Info:
  ID:        3c1e5b1a-...
  Path:      acme-tfstate-.../app/dev/terraform.tfstate
  Operation: OperationTypeApply
  Who:       engineer-a@LAPTOP-123
  Version:   1.14.0
  Created:   2026-12-09 10:14:03 UTC
```

Use `-lock-timeout=5m` to wait instead of failing at once, which is useful in pipelines.

**Two ways to lock with S3 (version matters):**

| Method | How | Status in 2026 |
|---|---|---|
| **S3 native locking** (`use_lockfile = true`) | Terraform writes a `.tflock` object next to the state using S3 conditional writes (only create if it does not exist). | Experimental in Terraform 1.10, generally available from **1.11**. Also in OpenTofu 1.10+. **The recommended way now.** |
| **DynamoDB lock table** (`dynamodb_table = "terraform-locks"`) | A DynamoDB table with a `LockID` string key holds the lock record. | The classic method. **Deprecated since Terraform 1.11**; still works, will be removed in a future version. |

During migration you can set both; Terraform then takes both locks. After everyone is on 1.11+, remove `dynamodb_table` and delete the table.

Older DynamoDB-based configuration, which you will see in many existing repos:

```hcl
backend "s3" {
  bucket         = "acme-tfstate"
  key            = "app/dev/terraform.tfstate"
  region         = "eu-west-2"
  dynamodb_table = "terraform-locks"   # deprecated in 1.11+
  encrypt        = true
}
```

### 13.5 Stuck locks

If a run is killed (laptop closed, pipeline agent died), the lock may stay. Before unlocking:

1. Make sure nobody (and no pipeline) is really running. Check the `Who` and `Created` fields.
2. Then: `terraform force-unlock 3c1e5b1a-...`

Force-unlocking while a real apply is running is how state gets corrupted.

### 13.6 IAM permissions for the backend

The identity running Terraform needs, on the state bucket: `s3:ListBucket` on the bucket, and `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on the state key and on the `.tflock` key. Give each environment's pipeline access only to its own key prefix, so the dev pipeline cannot touch prod state.

### 13.7 Reading another configuration's outputs

If the network team's configuration exports `vpc_id`, the app configuration can read it:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "acme-tfstate-123456789012-eu-west-2"
    key    = "network/prod/terraform.tfstate"
    region = "eu-west-2"
  }
}

locals {
  vpc_id = data.terraform_remote_state.network.outputs.vpc_id
}
```

Downside: the reader needs read access to the whole state file, including any secrets in it. A cleaner alternative is to publish shared values to **SSM Parameter Store** from the producer and read them with `data "aws_ssm_parameter"`, or to look things up by tag with data sources.

### 13.8 HCP Terraform and other backends

**HCP Terraform** (formerly Terraform Cloud) is HashiCorp's hosted service. It stores state, locks, runs plans and applies remotely, has policy checks and a private module registry. Its free tier is limited by number of managed resources; check current pricing. Alternatives with similar features: Spacelift, env0, Scalr, and the open-source Atlantis (runs plans from pull request comments). For a team on Azure DevOps deploying to AWS, S3 backend + pipeline is the simplest and cheapest choice.

---

## 14. Sensitive data and secrets

### 14.1 State stores secrets in plain text

This surprises many people. If Terraform creates a database with a password, or reads a secret through a data source, the value is stored in state **as plain text**. `sensitive = true` only hides it from the CLI output; it is still in the JSON.

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

```
  + password = (sensitive value)
```

But `terraform state pull | grep password` would show it.

### 14.2 What to do

1. **Protect the state like a secret.** Encrypt the bucket (SSE-KMS), block public access, restrict IAM, turn on versioning, enable CloudTrail data events if needed.
2. **Avoid putting secrets in state at all**, where possible:
   - For RDS, let AWS generate and store the master password in Secrets Manager:

     ```hcl
     resource "aws_db_instance" "app" {
       # ...
       username                    = "appadmin"
       manage_master_user_password = true   # AWS creates and rotates it in Secrets Manager
     }
     ```

     Terraform then only knows the secret's ARN (`aws_db_instance.app.master_user_secret[0].secret_arn`), not the password.
   - Since Terraform 1.11 there are **write-only arguments** (names ending in `_wo`, for example `password_wo` on `aws_db_instance`, with a `password_wo_version` you bump to rotate). The value is sent to AWS but never stored in plan or state. They work with **ephemeral** values (Terraform 1.10+), such as `ephemeral "random_password"` or `ephemeral "aws_secretsmanager_secret_version"`, which exist only during the run.
   - For applications, store secrets in Secrets Manager or SSM Parameter Store and let ECS inject them into the container at start time (task definition `secrets`). Terraform creates the secret *container* and the permissions; a human or rotation lambda sets the value.
3. **Never commit `.tfvars` files that hold secrets.** Pass secrets via `TF_VAR_...` environment variables from the pipeline's secret store.
4. **OpenTofu** offers built-in client-side **state encryption** (since 1.7), which encrypts the whole state file with a key from KMS or a passphrase. Terraform does not have this; it relies on backend encryption.

A good `.gitignore` for Terraform:

```
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
override.tf
override.tf.json
*_override.tf
*.auto.tfvars        # only if these hold secrets in your team
.terraformrc
terraform.rc
```

Commit `.terraform.lock.hcl`.

---

## 15. Modules

### 15.1 What a module is

A **module** is a folder of `.tf` files. That is all. Every Terraform folder you run commands in is the **root module**. When it calls another folder, that folder is a **child module**.

Modules are to Terraform what functions or classes are to C#: a way to package something once and reuse it with different inputs.

```
infra/
  modules/
    network/        <- child module: VPC, subnets, NAT, routes
      main.tf
      variables.tf
      outputs.tf
      versions.tf
      README.md
  envs/
    dev/            <- root module for dev: calls modules with dev values
      main.tf
    prod/           <- root module for prod
      main.tf
```

### 15.2 Writing a module

The standard file layout:

| File | Contents |
|---|---|
| `main.tf` | Resources. Split into more files (`iam.tf`, `alb.tf`) when it grows. |
| `variables.tf` | Inputs, each with `description` and `type`. |
| `outputs.tf` | Outputs that callers need. |
| `versions.tf` | `required_version` and `required_providers` (no `provider` blocks). |
| `README.md` | What it does, inputs, outputs, example. `terraform-docs` can generate it. |

A tiny module, `modules/s3-private-bucket`:

```hcl
# variables.tf
variable "name" {
  type        = string
  description = "Bucket name"
}

variable "versioning" {
  type    = bool
  default = true
}

# main.tf
resource "aws_s3_bucket" "this" {
  bucket = var.name
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration {
    status = var.versioning ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# outputs.tf
output "bucket_id" {
  value = aws_s3_bucket.this.id
}

output "bucket_arn" {
  value = aws_s3_bucket.this.arn
}
```

Naming convention: when a module has one main resource of a type, call it `this`.

Module design rules:

- **Do not put `provider` blocks in reusable modules.** The caller configures providers; the module inherits them. (If a module needs two AWS providers, declare `configuration_aliases` in `required_providers` and let the caller pass them with `providers = { ... }`.)
- **Keep modules focused.** "network", "ecs-service", "rds" are good. One giant "everything" module is hard to reuse.
- **Expose sensible defaults** but let callers override important things.
- **Output IDs and ARNs** callers will need.
- **Do not over-abstract.** A module that wraps one resource and passes every argument through adds nothing.

### 15.3 Using a module

```hcl
module "uploads_bucket" {
  source = "../../modules/s3-private-bucket"
  name   = "acme-dev-uploads"
}

resource "aws_iam_policy" "read_uploads" {
  name = "read-uploads"
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject"]
      Resource = "${module.uploads_bucket.bucket_arn}/*"
    }]
  })
}
```

You read a module's outputs as `module.NAME.OUTPUT`. After adding a module, run `terraform init` again.

Resources inside a module get addresses like `module.uploads_bucket.aws_s3_bucket.this`.

Modules support `count`, `for_each` and `depends_on` too:

```hcl
module "buckets" {
  source   = "../../modules/s3-private-bucket"
  for_each = toset(["uploads", "reports", "exports"])
  name     = "acme-dev-${each.key}"
}
# module.buckets["uploads"].bucket_arn
```

### 15.4 Module sources

| Source | Example |
|---|---|
| Local path | `source = "../modules/network"` |
| Terraform Registry | `source = "terraform-aws-modules/vpc/aws"` with `version = "~> 6.0"` |
| Git (any host) | `source = "git::https://dev.azure.com/org/proj/_git/tf-modules//network?ref=v1.4.0"` |
| GitHub shorthand | `source = "github.com/acme/tf-modules//network?ref=v1.4.0"` |
| S3 bucket | `source = "s3::https://s3-eu-west-2.amazonaws.com/acme-modules/network.zip"` |
| Private registry | `source = "app.terraform.io/acme/network/aws"` |

The `//` separates the repository from the subfolder. Always pin Git sources with `?ref=` to a **tag** (or commit SHA), never to a moving branch. The `version` argument only works for registry sources.

### 15.5 The public registry

The Terraform Registry hosts community modules. The `terraform-aws-modules` collection (VPC, EKS, RDS, ALB, ECS, security groups, and more) is very widely used and well maintained:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "acme-dev"
  cidr = "10.0.0.0/16"

  azs             = ["eu-west-2a", "eu-west-2b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true
}
```

Check the module's page for the current major version and its inputs before using it; major versions change input names.

Should you use public modules or write your own?

| Public modules | Own modules |
|---|---|
| Fast, battle-tested, cover edge cases | You understand every line |
| Many inputs, can be hard to read | Only what you need |
| Upgrades can bring breaking changes | You control the pace |
| Supply-chain risk: review and pin versions | Maintenance cost is yours |

A common middle path: use well-known public modules for commodity pieces (VPC), and write thin in-house modules for things specific to your company (the "standard ECS service" with your logging, alarms and tags baked in). For learning, write your own at least once; that is what section 24 does.

### 15.6 Versioning your own modules

Keep shared modules in their own repository, tag releases with semantic versions (`v1.4.0`), and have environments reference a tag. Then upgrading prod to a new module version is an explicit, reviewable change of one `ref`.

**Semantic versioning (SemVer)** means `MAJOR.MINOR.PATCH`: MAJOR for breaking changes, MINOR for new backwards-compatible features, PATCH for fixes.

---

## 16. Environments: workspaces vs separate folders

You need dev, test, UAT and prod that are built from the same code but have different sizes and separate state. There are three common approaches.

### 16.1 CLI workspaces

A **workspace** is a named, separate state for the same configuration folder.

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
terraform workspace list
#   default
# * dev
#   prod
```

With the S3 backend, non-default workspaces are stored under `env:/<workspace>/<key>`. In code you read the name as `terraform.workspace`:

```hcl
locals {
  sizes = {
    dev  = { desired_count = 1, instance_class = "db.t4g.micro" }
    prod = { desired_count = 3, instance_class = "db.r6g.large" }
  }
  size = local.sizes[terraform.workspace]
}
```

Pros: no code duplication, quick to set up.
Cons: easy to run in the wrong workspace (nothing on screen reminds you); all environments share one backend and therefore usually one set of credentials; you cannot give prod different provider versions or module versions; differences hide in maps inside the code. HashiCorp's own docs say CLI workspaces are not a good fit for strong separation such as separate credentials and access controls.

Good for: short-lived copies of the same thing (for example a feature-branch environment), or small personal projects.

### 16.2 Separate folders per environment (recommended for most teams)

```
infra/
  modules/
    network/  alb/  ecs-service/  rds/
  envs/
    dev/
      backend.tf      # key = "app/dev/terraform.tfstate"
      main.tf         # module calls
      variables.tf
      dev.tfvars      # or terraform.tfvars
    prod/
      backend.tf      # key = "app/prod/terraform.tfstate", maybe a different bucket/account
      main.tf
      variables.tf
      terraform.tfvars
```

Pros: explicit (you `cd envs/prod`, you know where you are); each environment has its own state, backend, credentials, and can pin a different module version to roll changes out gradually; easy to give the prod pipeline different permissions.
Cons: some repetition in the `main.tf` files (kept small because the logic lives in modules).

### 16.3 One folder, different var files and backend configs

```bash
terraform init -backend-config=backend/prod.hcl -reconfigure
terraform plan -var-file=env/prod.tfvars
```

Pros: no duplication. Cons: same risk of mixing flags up; the pipeline must pass the right pair every time. Works well when a pipeline template enforces it.

### 16.4 Separate AWS accounts

Whatever code layout you choose, the strongest isolation is **one AWS account per environment** (at least prod separate from non-prod), managed with AWS Organizations. Then a mistake in dev credentials physically cannot touch prod. The pipeline assumes a different IAM role per account.

```
AWS Organization
 +-- Management account (billing only)
 +-- Shared services account (ECR, state buckets, CI roles)
 +-- Non-prod account  (dev, test, uat)
 +-- Prod account      (prod)
```

### 16.5 Tools that reduce repetition

**Terragrunt** is a thin wrapper around Terraform/OpenTofu that generates backend blocks and passes common inputs, keeping environment folders tiny (`terragrunt.hcl` files). **Terraform Stacks** (an HCP Terraform feature, generally available in 2025) manages many deployments of the same configuration across environments and regions. Both are optional; learn plain folders first.


---

## 17. Import, moved and removed blocks

Real life is messy. Things were built by hand before Terraform. Code gets refactored. These three blocks handle those cases **in code**, so the change is reviewed in a pull request and shown in the plan, instead of someone running state commands from a laptop.

### 17.1 `import` blocks: adopt existing resources (Terraform 1.5+)

Someone created an S3 bucket by hand. You want Terraform to manage it without deleting and recreating it.

```hcl
import {
  to = aws_s3_bucket.legacy_reports
  id = "acme-legacy-reports"      # the ID format depends on the resource type; see provider docs
}

resource "aws_s3_bucket" "legacy_reports" {
  bucket = "acme-legacy-reports"
}
```

```bash
terraform plan
```

```
  # aws_s3_bucket.legacy_reports will be imported
    resource "aws_s3_bucket" "legacy_reports" {
        bucket = "acme-legacy-reports"
        ...
    }

Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
```

If your resource block does not match reality, the plan shows the import *plus* changes. Adjust the code until the plan shows only the import, then apply. After the import is applied, you can delete the `import` block (keeping it is harmless).

Writing the resource block by hand is tedious for complex resources. Terraform can **generate** it:

```bash
terraform plan -generate-config-out=generated.tf
```

Terraform writes `generated.tf` with every attribute it read. Clean it up (remove defaults and computed noise), move it into the right file, then apply.

Since Terraform 1.7, `import` blocks support `for_each`, so you can import many similar resources at once.

The old way, `terraform import aws_s3_bucket.legacy_reports acme-legacy-reports`, changes state immediately with no plan and no review. Prefer blocks.

### 17.2 `moved` blocks: rename or restructure without destroying (Terraform 1.1+)

You rename `aws_s3_bucket.b` to `aws_s3_bucket.uploads`. Without help, Terraform sees "destroy b, create uploads". With a `moved` block it sees a rename:

```hcl
moved {
  from = aws_s3_bucket.b
  to   = aws_s3_bucket.uploads
}
```

```
  # aws_s3_bucket.b has moved to aws_s3_bucket.uploads
Plan: 0 to add, 0 to change, 0 to destroy.
```

Common uses:

- Renaming a resource.
- Moving resources into a module: `from = aws_s3_bucket.uploads`, `to = module.storage.aws_s3_bucket.this`.
- Switching from `count` to `for_each`: `from = aws_subnet.private[0]`, `to = aws_subnet.private["a"]` (one block per item).
- Renaming a module call: `from = module.old`, `to = module.new`.

Keep `moved` blocks for a while (especially in shared modules), because other users of the module may not have applied the change yet.

### 17.3 `removed` blocks: stop managing without destroying (Terraform 1.7+)

You want Terraform to forget a resource but leave it running in AWS (for example, handing it over to another team's configuration):

```hcl
removed {
  from = aws_s3_bucket.legacy_reports

  lifecycle {
    destroy = false
  }
}
```

Delete the `resource` block, add this, and apply. The plan says the resource "will no longer be managed by Terraform" and it stays in AWS. This replaces `terraform state rm`.

---

## 18. Drift and drift detection

**Drift** is when reality differs from what Terraform last recorded. Causes: someone changed something in the console, an AWS service changed a default, an autoscaler changed a value, another tool touched the same resource.

### 18.1 Seeing drift

```bash
terraform plan -refresh-only
```

```
Note: Objects have changed outside of Terraform

Terraform detected the following changes made outside of Terraform since the
last "terraform apply":

  # aws_security_group.web has changed
  ~ resource "aws_security_group" "web" {
      ~ ingress = [
          + {
              + cidr_blocks = ["0.0.0.0/0"]
              + from_port   = 22
              ...
```

Then you decide:

- **The manual change was wrong:** run a normal `terraform apply`, which puts reality back to match the code.
- **The manual change was right (for example an emergency fix):** update the code to match, so the next plan is clean. Or accept the new values into state with `terraform apply -refresh-only` (this only updates state, it does not change AWS) and then fix the code.

A normal `terraform plan` also detects drift, but mixes it with your code changes, which is confusing. `-refresh-only` shows only drift.

### 18.2 Scheduled drift detection

Run a nightly pipeline job per environment:

```bash
terraform init -input=false
terraform plan -input=false -lock=false -detailed-exitcode -out=drift.tfplan
# exit 0 = no drift, 2 = drift or pending changes, 1 = error
```

If the exit code is 2, post a message to Teams/Slack or open a work item. (`-lock=false` is acceptable for a read-only plan, so a nightly check never blocks a real deployment; some teams prefer to keep locking on and use `-lock-timeout`.)

HCP Terraform and tools like Spacelift have drift detection built in. AWS Config and CloudTrail can also tell you *who* made a manual change.

### 18.3 Preventing drift

- Remove console write access to production for humans; give read-only roles plus a break-glass role for emergencies.
- Tag resources with `ManagedBy = terraform` so people know not to edit them.
- Make the pipeline the only path to change infrastructure.
- Where some drift is expected (for example ECS `desired_count` changed by autoscaling), tell Terraform to ignore that field (next section).

---

## 19. Lifecycle rules and dependencies

### 19.1 The `lifecycle` block

```hcl
resource "aws_db_instance" "app" {
  # ...

  lifecycle {
    prevent_destroy       = true
    create_before_destroy = false
    ignore_changes        = [password, tags["LastBackup"]]
    replace_triggered_by  = [terraform_data.engine_version]

    precondition {
      condition     = var.environment != "prod" || var.multi_az
      error_message = "Production databases must be multi-AZ."
    }

    postcondition {
      condition     = self.storage_encrypted
      error_message = "Database storage must be encrypted."
    }
  }
}
```

| Rule | What it does | Typical use |
|---|---|---|
| `prevent_destroy = true` | Any plan that would destroy this resource fails with an error. | Production databases, state buckets, KMS keys. Note: it does not protect against deleting the whole resource block from code (then the rule is gone too). Use it together with AWS-side protection like `deletion_protection = true` on RDS. |
| `create_before_destroy = true` | When replacement is needed, create the new one first, then destroy the old one. | Zero-downtime replacement of launch templates, certificates, target groups. The name must be unique, so use `name_prefix` instead of `name`. |
| `ignore_changes = [...]` | Do not plan updates when these attributes differ. `all` ignores everything after creation. | Fields changed by other systems: ECS service `desired_count` (autoscaling) and `task_definition` (deployed by the app pipeline). |
| `replace_triggered_by = [...]` | Replace this resource when another resource or attribute changes. | Recreate an instance when its config file resource changes. |
| `precondition` / `postcondition` | Assertions checked before/after the resource is planned or applied. | Guard rails with clear error messages. |

### 19.2 `depends_on`

Terraform builds the order from references. Sometimes the dependency is hidden. Example: an ECS service needs the ALB listener to exist before it registers to the target group, but the service only refers to the target group:

```hcl
resource "aws_ecs_service" "app" {
  # ...
  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "app"
    container_port   = 8080
  }
  depends_on = [aws_lb_listener.https]
}
```

Use `depends_on` sparingly; every use is a hint that the dependency is not obvious, so add a comment saying why.

### 19.3 `check` blocks (Terraform 1.5+)

A `check` block runs an assertion on every plan and apply, but only **warns** instead of failing. Good for health checks:

```hcl
check "app_health" {
  data "http" "health" {
    url = "https://${aws_lb.app.dns_name}/health"
  }

  assert {
    condition     = data.http.health.status_code == 200
    error_message = "The app health endpoint did not return 200."
  }
}
```

### 19.4 `terraform_data`

`terraform_data` (Terraform 1.4+) is a built-in resource that stores a value and can run provisioners. It replaces the older `null_resource`. Mostly used as a trigger for `replace_triggered_by`.

### 19.5 Provisioners: avoid

`local-exec` and `remote-exec` provisioners run scripts during apply. HashiCorp calls them a last resort: they are not part of the plan, are not idempotent, and failures leave things half done. Prefer cloud-init/user data, container images, or a separate pipeline step.

---

## 20. Code quality: fmt, validate, tflint, checkov, trivy

Treat infrastructure code like application code: format it, lint it, scan it, all automatically on every pull request.

### 20.1 `terraform fmt`

Formats code to the canonical style (indentation, aligned `=`).

```bash
terraform fmt -recursive          # fix files
terraform fmt -check -recursive   # CI: exit code 3 if anything is not formatted
```

### 20.2 `terraform validate`

Checks syntax, references and types. Needs `init` (it must know provider schemas) but not credentials:

```bash
terraform init -backend=false
terraform validate
```

```
Success! The configuration is valid.
```

or

```
Error: Reference to undeclared input variable
  on main.tf line 12, in resource "aws_s3_bucket" "x":
  12:   bucket = var.bucket_nmae
```

### 20.3 TFLint

**TFLint** is a linter. It finds things `validate` cannot: invalid instance types (`t2.superlarge`), deprecated syntax, unused variables, missing descriptions, naming conventions. Provider-specific rules come from plugins.

```hcl
# .tflint.hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "aws" {
  enabled = true
  version = "0.40.0"       # check the latest release
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
```

```bash
tflint --init
tflint --recursive
```

```
Warning: variable "unused_thing" is declared but not used (terraform_unused_declarations)
Error: "t2.superlarge" is an invalid value as instance_type (aws_instance_invalid_type)
```

### 20.4 Security scanning: Checkov and Trivy

These static analysis tools read your Terraform and flag insecure settings: public S3 buckets, unencrypted databases, security groups open to the world, missing logging.

**Checkov** (by Prisma Cloud / Palo Alto, open source):

```bash
pip install checkov
checkov -d infra/ --framework terraform
```

```
Check: CKV_AWS_17: "Ensure all data stored in RDS is not publicly accessible"
	PASSED for resource: module.rds.aws_db_instance.this
Check: CKV_AWS_16: "Ensure all data stored in the RDS is securely encrypted at rest"
	FAILED for resource: module.rds.aws_db_instance.this
	File: /modules/rds/main.tf:1-30
```

Suppress a check you have consciously accepted, with a reason:

```hcl
resource "aws_s3_bucket" "public_site" {
  #checkov:skip=CKV_AWS_20:This bucket hosts a public static website by design
  bucket = "acme-public-site"
}
```

**tfsec** was a popular scanner, but it has been merged into **Trivy** (by Aqua Security) and is no longer developed separately. Use Trivy:

```bash
trivy config infra/
```

Trivy also scans container images and dependencies, so one tool can cover several pipeline stages. Other tools: **KICS**, **Terrascan** (less active).

You can also scan the **plan** rather than the code, which catches values only known after variables are resolved: `terraform show -json tfplan > plan.json` then `checkov -f plan.json`.

### 20.5 Policy as code

**Policy as code** means writing organisation rules ("no public buckets", "all resources must have an Owner tag", "prod RDS must be multi-AZ") as code that runs against every plan. Tools: **OPA** (Open Policy Agent) with **Conftest** (rules in the Rego language), HashiCorp **Sentinel** (in HCP Terraform Enterprise tiers), and Checkov custom policies.

### 20.6 Pre-commit hooks

The `pre-commit-terraform` hooks run fmt, validate, tflint, docs generation and checkov before each commit, so problems are caught before the pipeline:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.99.0   # check the latest tag
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_docs
      - id: terraform_checkov
```

---

## 21. Testing Terraform

Levels of testing, cheapest first:

1. **Static**: fmt, validate, tflint, checkov (seconds, no cloud).
2. **Plan-based tests**: assert on the plan without creating anything.
3. **Integration tests**: really create resources in a sandbox account, check them, destroy them (minutes, costs money).

### 21.1 The native test framework (Terraform 1.6+)

Test files end in `.tftest.hcl` and live in a `tests/` folder of the module.

```hcl
# modules/s3-private-bucket/tests/bucket.tftest.hcl

variables {
  name = "acme-test-bucket-unit"
}

run "versioning_enabled_by_default" {
  command = plan            # no real resources

  assert {
    condition     = aws_s3_bucket_versioning.this.versioning_configuration[0].status == "Enabled"
    error_message = "Versioning should be enabled by default."
  }
}

run "versioning_can_be_suspended" {
  command = plan

  variables {
    versioning = false
  }

  assert {
    condition     = aws_s3_bucket_versioning.this.versioning_configuration[0].status == "Suspended"
    error_message = "Versioning should be suspended when versioning = false."
  }
}
```

```bash
terraform test
```

```
tests/bucket.tftest.hcl... in progress
  run "versioning_enabled_by_default"... pass
  run "versioning_can_be_suspended"... pass
tests/bucket.tftest.hcl... tearing down
tests/bucket.tftest.hcl... pass

Success! 2 passed, 0 failed.
```

With `command = apply` (the default), Terraform really creates the resources and destroys them at the end. Since 1.7 you can **mock providers** (`mock_provider "aws" {}`) to test logic without credentials.

### 21.2 Terratest

**Terratest** is a Go library by Gruntwork for integration tests: it runs `terraform apply`, then makes HTTP calls or AWS API calls to check the result, then destroys. Powerful but needs Go knowledge. Use it for critical shared modules.

---

## 22. Terraform in CI/CD

Running Terraform from laptops does not scale: different versions, local credentials, no audit trail, and the risk of applying un-reviewed code. The goal is: **every change goes through a pull request, the pipeline shows the plan, a human approves, the pipeline applies exactly that plan.**

```
 Pull request opened
        |
        v
 +--------------------------------------------------+
 | CI: fmt -check, validate, tflint, checkov/trivy  |
 |     terraform plan (dev and prod)                |
 |     post plan summary as a PR comment            |
 +--------------------------------------------------+
        |  reviewers read the code AND the plan
        v
 PR merged to main
        |
        v
 +-----------------+     +-------------------+     +-----------------+
 | plan -out=dev   | --> | apply dev plan    | --> | plan -out=prod  |
 +-----------------+     +-------------------+     +-----------------+
                                                            |
                                                            v
                                                 [ manual approval ]
                                                            |
                                                            v
                                                 +-------------------+
                                                 | apply prod plan   |
                                                 +-------------------+
```

Key practices:

- **Pin the Terraform version** in the pipeline (and in `required_version`).
- **Non-interactive flags**: `-input=false`, and `-auto-approve` only on `apply` of a reviewed saved plan.
- **Save the plan** (`-out=tfplan`) as a pipeline artifact and apply *that file*. This guarantees you apply what was approved. If someone else changed state in between, Terraform refuses the stale plan ("Saved plan is stale").
- **Credentials via OIDC**: the pipeline exchanges a short-lived token for a temporary AWS role, no stored access keys. Use a **read-only role for plan** on pull requests and a **write role for apply** that only the protected main branch / environment can assume.
- **Locking** handles concurrency, but also limit the pipeline to one run per environment at a time (concurrency groups in GitHub Actions, exclusive lock checks in Azure DevOps).
- **Plan artifacts contain secrets** (the plan file includes values). Keep artifact retention short and access restricted.
- **Separate apply jobs per environment**, with approvals on prod.
- **Exit codes**: `plan -detailed-exitcode` lets you skip the approval step when there are no changes.

Full pipeline YAML for GitHub Actions and Azure DevOps is in the CI/CD guide and the hands-on projects guide.

---

## 23. Comparisons: OpenTofu, CloudFormation, AWS CDK, Pulumi

### 23.1 Terraform vs OpenTofu

In August 2023 HashiCorp moved Terraform from the open-source MPL 2.0 license to the **Business Source License (BSL 1.1)** starting with version 1.6. BSL allows normal use (including inside your company) but forbids building a competing commercial product. In response, the community forked the last open version into **OpenTofu**, now a Linux Foundation (CNCF) project under MPL 2.0. In 2025 IBM completed its acquisition of HashiCorp.

| | Terraform | OpenTofu |
|---|---|---|
| License | BSL 1.1 | MPL 2.0 (open source) |
| CLI | `terraform` | `tofu` (same subcommands) |
| Compatibility | - | Started as a drop-in replacement for 1.5/1.6; still reads the same HCL, providers and state, but features have diverged |
| Unique features | HCP Terraform integration, Stacks, ephemeral values and write-only arguments (1.10/1.11), `terraform query`/actions in newer versions | Client-side state encryption (1.7), variables in backend/module source (early evaluation, 1.8), provider `for_each` (1.9), `-exclude` flag, OCI registry support |
| S3 native locking | 1.10 (experimental) / 1.11 GA | 1.10 |
| Registry | registry.terraform.io | registry.opentofu.org (mirrors the same providers) |

Interview-ready answer: "For a typical AWS team both work. We would pick based on licensing policy and which unique features we need; migration between them is usually just swapping the binary for versions near 1.6, but the further both evolve, the more you must check feature compatibility."

### 23.2 CloudFormation

**AWS CloudFormation** is AWS's own declarative IaC service. You write templates in YAML or JSON and AWS runs them as **stacks**.

| | Terraform | CloudFormation |
|---|---|---|
| Clouds | Any (AWS, Azure, GCP, GitHub, Datadog, Cloudflare...) | AWS only |
| State | You manage it (S3) | Managed by AWS, nothing to store |
| Preview | `plan` | Change sets |
| Rollback on failure | No automatic rollback | Automatic rollback of the stack |
| New AWS features | Usually quickly via the provider (and the `awscc` provider generated from the AWS Cloud Control API) | Sometimes same-day, sometimes later |
| Language | HCL, with loops and functions | YAML/JSON, limited logic (intrinsic functions, macros) |
| Drift detection | `plan -refresh-only` | Built-in drift detection |

### 23.3 AWS CDK

**AWS CDK** (Cloud Development Kit) lets you define AWS infrastructure in TypeScript, Python, C#, Java or Go. CDK **synthesizes** (generates) CloudFormation templates and deploys them through CloudFormation.

```ts
const cluster = new ecs.Cluster(this, 'Cluster', { vpc });
new ecsPatterns.ApplicationLoadBalancedFargateService(this, 'Api', {
  cluster,
  taskImageOptions: { image: ecs.ContainerImage.fromRegistry('acme/api:1.2.3') },
  desiredCount: 2,
});
```

That short snippet creates an ALB, listener, target group, security groups, task definition, IAM roles and service. That is CDK's strength: high-level **constructs** (L2/L3) with good defaults. Weaknesses: AWS only, the generated CloudFormation can be hard to debug, and CloudFormation limits (500 resources per stack) still apply. (CDK for Terraform, "CDKTF", existed but HashiCorp deprecated it in 2025; do not start new projects on it.)

### 23.4 Pulumi

**Pulumi** is multi-cloud like Terraform, but you write real code in TypeScript, Python, Go, C#/.NET or Java. It keeps its own state (Pulumi Cloud or a self-managed backend such as S3) and has a `preview`/`up` workflow like plan/apply. It can use Terraform providers through a bridge.

```ts
const bucket = new aws.s3.BucketV2('uploads', { tags: { Env: 'dev' } });
export const bucketName = bucket.id;
```

Strengths: real loops, classes, unit tests with normal test frameworks, IDE support, easy for application developers. Weaknesses: smaller community than Terraform; freedom to write complex code can make infrastructure harder to read.

### 23.5 Summary

| Tool | Language | Clouds | State | Best when |
|---|---|---|---|---|
| Terraform | HCL | Many | Self-managed or HCP | Multi-cloud or mixed SaaS, largest ecosystem, most job ads |
| OpenTofu | HCL | Many | Self-managed (+ encryption) | Same as Terraform, open-source licence required |
| CloudFormation | YAML/JSON | AWS | Managed by AWS | AWS-only, want no state to manage, auto rollback |
| AWS CDK | TS/Python/C#/Java/Go | AWS | CloudFormation | AWS-only team of developers who prefer real code and high-level patterns |
| Pulumi | TS/Python/Go/C#/Java | Many | Pulumi Cloud or self-managed | Developers who want real code across clouds |

Also worth knowing: **Ansible** is mainly configuration management (installing and configuring software on servers), often used *with* Terraform: Terraform builds the server, Ansible configures inside it. With containers, much of that work moves into the Dockerfile.


---

## 24. Full example: VPC + ALB + ECS Fargate + RDS with dev and prod

This section puts everything together. It is a realistic layout for a containerised web app (for example a .NET API with a React front end served from the same container) on AWS.

### 24.1 What we are building

```
                         Internet
                            |
                     +-------------+
                     |     ALB     |  public subnets (2+ AZs)
                     | :80 / :443  |  security group: 80/443 from anywhere
                     +-------------+
                            |  target group (type ip), health check /health
            +---------------+---------------+
            |                               |
   +-----------------+             +-----------------+
   | Fargate task    |             | Fargate task    |   private subnets
   | container :8080 |             | container :8080 |   SG: 8080 only from ALB SG
   +-----------------+             +-----------------+
            |   outbound via NAT gateway (ECR pulls, AWS APIs)
            |
            v  3306 only from task SG
   +-----------------------------+
   | RDS MySQL 8.4               |   database subnets (no internet route)
   | password in Secrets Manager |
   +-----------------------------+

  Also: CloudWatch log group, IAM execution role and task role,
        CPU-based autoscaling, ECR repository (shared by all environments).
```

Why these choices:

- **Three subnet tiers.** Public subnets hold only the load balancer and NAT gateways. Containers run in private subnets (no public IP). The database sits in its own subnets with no route to the internet at all. This is defence in depth: even a misconfigured security group cannot expose the database to the internet.
- **Security groups reference each other** instead of IP ranges: "the database accepts 3306 only from the task security group". Scaling out or changing IPs never breaks this.
- **Target type `ip`** is required for Fargate, because each task has its own network interface (the `awsvpc` network mode).
- **The database password never appears in Terraform state**, because `manage_master_user_password = true` makes RDS create it in Secrets Manager. ECS injects it into the container as an environment variable at start-up.
- **One ECR repository for all environments.** You build an image once and promote the same image from dev to prod. Rebuilding per environment would mean prod runs something you never tested.
- **NAT gateway cost.** A NAT gateway costs roughly 30-45 USD per month each plus data processing. Dev uses one shared NAT gateway; prod uses one per AZ so that one AZ failing does not cut every task off from the internet. (Alternatives for dev: VPC endpoints for ECR/S3/CloudWatch Logs/Secrets Manager, or running tasks in public subnets with public IPs; both have trade-offs.)

### 24.2 Repository layout

```
infra/
  bootstrap/              # run once per account: state bucket (local state)
    main.tf
  shared/                 # resources shared by all environments: ECR repository
    main.tf
  modules/
    network/              # VPC, subnets, IGW, NAT, route tables
      main.tf  variables.tf  outputs.tf  versions.tf
    alb/                  # load balancer, listeners, target group, SG
      main.tf  variables.tf  outputs.tf  versions.tf
    ecs-service/          # cluster, task definition, service, IAM, logs, autoscaling
      main.tf  variables.tf  outputs.tf  versions.tf
    rds/                  # DB subnet group, SG, DB instance
      main.tf  variables.tf  outputs.tf  versions.tf
  envs/
    dev/
      main.tf  variables.tf  outputs.tf  terraform.tfvars
    prod/
      main.tf  variables.tf  outputs.tf  terraform.tfvars
  .tflint.hcl
  .gitignore
```

The `bootstrap` configuration is the one shown in section 13.2. The `shared` configuration and both environments use the S3 backend, each with its own `key`.

### 24.3 The modules


#### Shared `versions.tf` (put the same file in each of the four module folders)

```hcl
# modules/<module>/versions.tf
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0" # modules use a wide range; root configurations pin tighter
    }
  }
}
```

#### Module `network`

It creates the VPC, an internet gateway, three tiers of subnets across `az_count` availability zones, NAT gateway(s) and route tables. Subnets use `for_each` keyed by AZ name, so adding or removing an AZ never renumbers the others.

```hcl
# modules/network/variables.tf
variable "name" {
  description = "Name prefix for all resources, e.g. acme-dev"
  type        = string
}

variable "cidr" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "az_count" {
  description = "Number of availability zones to use (2 or 3)"
  type        = number
  default     = 2

  validation {
    condition     = var.az_count >= 2 && var.az_count <= 3
    error_message = "az_count must be 2 or 3 (ALB and RDS need at least 2 AZs)."
  }
}

variable "single_nat_gateway" {
  description = "true = one NAT gateway for all AZs (cheaper, dev). false = one per AZ (resilient, prod)."
  type        = bool
  default     = true
}
```

```hcl
# modules/network/main.tf
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, var.az_count)

  # 10.0.0.0/24, 10.0.1.0/24 ...      public
  # 10.0.10.0/24, 10.0.11.0/24 ...    private (app)
  # 10.0.20.0/24, 10.0.21.0/24 ...    database
  public_subnets   = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i) }
  private_subnets  = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 10) }
  database_subnets = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 20) }

  nat_azs = var.single_nat_gateway ? [local.azs[0]] : local.azs
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = var.name }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = var.name }
}

# ---------- Subnets ----------

resource "aws_subnet" "public" {
  for_each                = local.public_subnets
  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = false
  tags                    = { Name = "${var.name}-public-${each.key}", Tier = "public" }
}

resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "${var.name}-private-${each.key}", Tier = "private" }
}

resource "aws_subnet" "database" {
  for_each          = local.database_subnets
  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "${var.name}-database-${each.key}", Tier = "database" }
}

# ---------- Public routing ----------

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = "${var.name}-public" }
}

resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

# ---------- NAT gateways ----------

resource "aws_eip" "nat" {
  for_each = toset(local.nat_azs)
  domain   = "vpc"
  tags     = { Name = "${var.name}-nat-${each.key}" }
}

resource "aws_nat_gateway" "this" {
  for_each      = toset(local.nat_azs)
  allocation_id = aws_eip.nat[each.key].id
  subnet_id     = aws_subnet.public[each.key].id
  tags          = { Name = "${var.name}-nat-${each.key}" }

  depends_on = [aws_internet_gateway.this] # NAT needs the IGW to be attached first
}

# ---------- Private routing (one route table per AZ) ----------

resource "aws_route_table" "private" {
  for_each = toset(local.azs)
  vpc_id   = aws_vpc.this.id
  tags     = { Name = "${var.name}-private-${each.key}" }
}

resource "aws_route" "private_nat" {
  for_each               = toset(local.azs)
  route_table_id         = aws_route_table.private[each.key].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id = (
    var.single_nat_gateway
    ? aws_nat_gateway.this[local.azs[0]].id
    : aws_nat_gateway.this[each.key].id
  )
}

resource "aws_route_table_association" "private" {
  for_each       = aws_subnet.private
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private[each.key].id
}

# Database subnets are not associated with any custom route table, so they use
# the VPC's main route table, which only has the local (inside-VPC) route.
```

```hcl
# modules/network/outputs.tf
output "vpc_id" {
  value = aws_vpc.this.id
}

output "vpc_cidr" {
  value = aws_vpc.this.cidr_block
}

output "public_subnet_ids" {
  value = [for az in local.azs : aws_subnet.public[az].id]
}

output "private_subnet_ids" {
  value = [for az in local.azs : aws_subnet.private[az].id]
}

output "database_subnet_ids" {
  value = [for az in local.azs : aws_subnet.database[az].id]
}
```

#### Module `alb`

It creates the Application Load Balancer, its security group, one target group and the listeners. With a certificate it serves HTTPS on 443 and redirects 80 to 443; without one (cheap dev setups) it serves plain HTTP on 80.

```hcl
# modules/alb/variables.tf
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "public_subnet_ids" {
  type = list(string)
}

variable "container_port" {
  type    = number
  default = 8080
}

variable "health_check_path" {
  type    = string
  default = "/health"
}

variable "certificate_arn" {
  description = "ACM certificate ARN for HTTPS. null = HTTP only (dev)."
  type        = string
  default     = null
}

variable "deletion_protection" {
  type    = bool
  default = false
}
```

```hcl
# modules/alb/main.tf
locals {
  https_enabled = var.certificate_arn != null
}

resource "aws_security_group" "alb" {
  name        = "${var.name}-alb"
  description = "Load balancer: HTTP/HTTPS from the internet"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

resource "aws_lb" "this" {
  name                       = var.name
  load_balancer_type         = "application"
  internal                   = false
  security_groups            = [aws_security_group.alb.id]
  subnets                    = var.public_subnet_ids
  drop_invalid_header_fields = true
  enable_deletion_protection = var.deletion_protection
}

resource "aws_lb_target_group" "app" {
  name                 = "${var.name}-app"
  port                 = var.container_port
  protocol             = "HTTP"
  target_type          = "ip" # required for Fargate (awsvpc network mode)
  vpc_id               = var.vpc_id
  deregistration_delay = 30   # seconds to drain connections during deployments

  health_check {
    path                = var.health_check_path
    matcher             = "200"
    interval            = 15
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = local.https_enabled ? "redirect" : "forward"
    target_group_arn = local.https_enabled ? null : aws_lb_target_group.app.arn

    dynamic "redirect" {
      for_each = local.https_enabled ? [1] : []
      content {
        port        = "443"
        protocol    = "HTTPS"
        status_code = "HTTP_301"
      }
    }
  }
}

resource "aws_lb_listener" "https" {
  count             = local.https_enabled ? 1 : 0
  load_balancer_arn = aws_lb.this.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

```hcl
# modules/alb/outputs.tf
output "alb_arn" {
  value = aws_lb.this.arn
}

output "alb_arn_suffix" {
  value = aws_lb.this.arn_suffix # used in CloudWatch metric dimensions
}

output "alb_dns_name" {
  value = aws_lb.this.dns_name
}

output "alb_zone_id" {
  value = aws_lb.this.zone_id # for Route 53 alias records
}

output "alb_security_group_id" {
  value = aws_security_group.alb.id
}

output "target_group_arn_suffix" {
  value = aws_lb_target_group.app.arn_suffix
}

# An ECS service can only attach to a target group that is already attached to
# a load balancer through a listener. depends_on on the output makes anything
# that uses this value wait for the listeners.
output "target_group_arn" {
  value      = aws_lb_target_group.app.arn
  depends_on = [aws_lb_listener.http, aws_lb_listener.https]
}
```

#### Module `ecs-service`

It creates an ECS cluster, a CloudWatch log group, the two IAM roles every task needs, a security group, the task definition, the service and CPU-based autoscaling.

Two IAM roles, often confused:

- The **execution role** is used by the ECS *agent* before your code runs: pull the image from ECR, write logs, read secrets to inject them.
- The **task role** is used by *your application code* at run time: for example to read from S3 or send to SQS. Give it only what the app needs.

```hcl
# modules/ecs-service/variables.tf
variable "name" {
  description = "Name prefix, e.g. acme-dev-app"
  type        = string
}

variable "aws_region" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "private_subnet_ids" {
  type = list(string)
}

variable "alb_security_group_id" {
  type = string
}

variable "target_group_arn" {
  type = string
}

variable "container_image" {
  description = "Full image URI, e.g. 123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app:1.4.2"
  type        = string
}

variable "container_port" {
  type    = number
  default = 8080
}

variable "cpu" {
  description = "Task CPU units (256 = 0.25 vCPU)"
  type        = number
  default     = 256
}

variable "memory" {
  description = "Task memory in MiB (must be valid for the chosen cpu)"
  type        = number
  default     = 512
}

variable "cpu_architecture" {
  description = "X86_64 or ARM64 (ARM64/Graviton is ~20% cheaper; image must be built for it)"
  type        = string
  default     = "X86_64"
}

variable "desired_count" {
  type    = number
  default = 1
}

variable "min_count" {
  type    = number
  default = 1
}

variable "max_count" {
  type    = number
  default = 1
}

variable "environment_variables" {
  description = "Plain (non-secret) environment variables for the container"
  type        = map(string)
  default     = {}
}

variable "secrets" {
  description = "Env var name => Secrets Manager secret, optionally one JSON key inside it"
  type = map(object({
    secret_arn = string
    json_key   = optional(string)
  }))
  default = {}
}

variable "log_retention_days" {
  type    = number
  default = 14
}

variable "container_insights" {
  description = "enabled, enhanced or disabled"
  type        = string
  default     = "enabled"
}

variable "enable_execute_command" {
  description = "Allow 'aws ecs execute-command' (shell into a running task)"
  type        = bool
  default     = false
}
```

```hcl
# modules/ecs-service/main.tf
resource "aws_ecs_cluster" "this" {
  name = var.name

  setting {
    name  = "containerInsights"
    value = var.container_insights
  }
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.name}"
  retention_in_days = var.log_retention_days
}

# ---------- IAM ----------

data "aws_iam_policy_document" "ecs_tasks_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "execution" {
  name               = "${var.name}-execution"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_assume.json
}

resource "aws_iam_role_policy_attachment" "execution_managed" {
  role       = aws_iam_role.execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

data "aws_iam_policy_document" "read_secrets" {
  count = length(var.secrets) > 0 ? 1 : 0

  statement {
    actions   = ["secretsmanager:GetSecretValue"]
    resources = distinct([for s in values(var.secrets) : s.secret_arn])
  }
}

resource "aws_iam_role_policy" "execution_secrets" {
  count  = length(var.secrets) > 0 ? 1 : 0
  name   = "read-secrets"
  role   = aws_iam_role.execution.id
  policy = data.aws_iam_policy_document.read_secrets[0].json
}

resource "aws_iam_role" "task" {
  name               = "${var.name}-task"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_assume.json
}

# ---------- Networking ----------

resource "aws_security_group" "task" {
  name        = "${var.name}-task"
  description = "App tasks: traffic only from the load balancer"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "from_alb" {
  security_group_id            = aws_security_group.task.id
  referenced_security_group_id = var.alb_security_group_id
  from_port                    = var.container_port
  to_port                      = var.container_port
  ip_protocol                  = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.task.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

# ---------- Task definition ----------

resource "aws_ecs_task_definition" "app" {
  family                   = var.name
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = var.cpu
  memory                   = var.memory
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn

  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = var.cpu_architecture
  }

  container_definitions = jsonencode([
    {
      name      = "app"
      image     = var.container_image
      essential = true

      portMappings = [
        { containerPort = var.container_port, protocol = "tcp" }
      ]

      environment = [
        for k, v in var.environment_variables : { name = k, value = v }
      ]

      secrets = [
        for k, s in var.secrets : {
          name      = k
          valueFrom = s.json_key == null ? s.secret_arn : "${s.secret_arn}:${s.json_key}::"
        }
      ]

      logConfiguration = {
        logDriver = "awslogs"
        options = {
          awslogs-group         = aws_cloudwatch_log_group.app.name
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "app"
        }
      }
    }
  ])
}

# ---------- Service ----------

resource "aws_ecs_service" "app" {
  name                              = "app"
  cluster                           = aws_ecs_cluster.this.id
  task_definition                   = aws_ecs_task_definition.app.arn
  desired_count                     = var.desired_count
  launch_type                       = "FARGATE"
  enable_execute_command            = var.enable_execute_command
  health_check_grace_period_seconds = 60
  propagate_tags                    = "SERVICE"

  # Rolling deployment: start new tasks before stopping old ones.
  deployment_minimum_healthy_percent = 100
  deployment_maximum_percent         = 200

  # If new tasks keep failing, stop the deployment and roll back automatically.
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  network_configuration {
    subnets          = var.private_subnet_ids
    security_groups  = [aws_security_group.task.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.target_group_arn
    container_name   = "app"
    container_port   = var.container_port
  }

  lifecycle {
    # task_definition: new image versions are deployed by the application
    #   pipeline, which registers new task definition revisions.
    # desired_count: changed at run time by autoscaling.
    ignore_changes = [task_definition, desired_count]
  }
}

# ---------- Autoscaling (only when max_count > min_count) ----------

resource "aws_appautoscaling_target" "app" {
  count              = var.max_count > var.min_count ? 1 : 0
  service_namespace  = "ecs"
  scalable_dimension = "ecs:service:DesiredCount"
  resource_id        = "service/${aws_ecs_cluster.this.name}/${aws_ecs_service.app.name}"
  min_capacity       = var.min_count
  max_capacity       = var.max_count
}

resource "aws_appautoscaling_policy" "cpu" {
  count              = var.max_count > var.min_count ? 1 : 0
  name               = "${var.name}-cpu"
  policy_type        = "TargetTrackingScaling"
  service_namespace  = aws_appautoscaling_target.app[0].service_namespace
  scalable_dimension = aws_appautoscaling_target.app[0].scalable_dimension
  resource_id        = aws_appautoscaling_target.app[0].resource_id

  target_tracking_scaling_policy_configuration {
    target_value       = 60
    scale_in_cooldown  = 120
    scale_out_cooldown = 60

    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

```hcl
# modules/ecs-service/outputs.tf
output "cluster_name" {
  value = aws_ecs_cluster.this.name
}

output "service_name" {
  value = aws_ecs_service.app.name
}

output "task_definition_family" {
  value = aws_ecs_task_definition.app.family
}

output "task_security_group_id" {
  value = aws_security_group.task.id
}

output "task_role_name" {
  value = aws_iam_role.task.name
}

output "execution_role_arn" {
  value = aws_iam_role.execution.arn
}

output "log_group_name" {
  value = aws_cloudwatch_log_group.app.name
}
```

How the image gets updated: Terraform creates the first task definition revision with `container_image`. After that, the application pipeline deploys new versions: it downloads the **latest revision of the task definition family**, swaps in the new image tag, registers it as a new revision and updates the service. Because the pipeline starts from the latest revision, changes Terraform makes to the task definition (for example a new environment variable) are picked up by the next application deployment. The `ignore_changes = [task_definition]` stops Terraform from "rolling back" the service to its own older revision. The alternative design, where the pipeline runs `terraform apply -var container_image=...` for every release, is also valid: one tool owns everything, at the cost of slower releases that need infrastructure permissions.

#### Module `rds`

It creates a DB subnet group, a security group that only the listed security groups can reach, and the database itself, with the master password managed by RDS in Secrets Manager.

```hcl
# modules/rds/variables.tf
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "database_subnet_ids" {
  type = list(string)
}

variable "allowed_security_group_ids" {
  description = "Security groups allowed to connect to the database port"
  type        = list(string)
}

variable "engine" {
  type    = string
  default = "mysql"
}

variable "engine_version" {
  type    = string
  default = "8.4"
}

variable "port" {
  type    = number
  default = 3306
}

variable "instance_class" {
  type    = string
  default = "db.t4g.micro"
}

variable "allocated_storage" {
  description = "Initial storage in GiB"
  type        = number
  default     = 20
}

variable "max_allocated_storage" {
  description = "Storage autoscaling upper limit in GiB (0 disables autoscaling)"
  type        = number
  default     = 100
}

variable "db_name" {
  type    = string
  default = "app"
}

variable "username" {
  type    = string
  default = "appadmin"
}

variable "multi_az" {
  type    = bool
  default = false
}

variable "backup_retention_days" {
  type    = number
  default = 7
}

variable "deletion_protection" {
  type    = bool
  default = true
}

variable "skip_final_snapshot" {
  type    = bool
  default = false
}

variable "apply_immediately" {
  description = "Apply modifications now instead of in the next maintenance window"
  type        = bool
  default     = false
}
```

```hcl
# modules/rds/main.tf
resource "aws_db_subnet_group" "this" {
  name       = var.name
  subnet_ids = var.database_subnet_ids
}

resource "aws_security_group" "db" {
  name        = "${var.name}-db"
  description = "Database: only from allowed security groups"
  vpc_id      = var.vpc_id
}

# count, not for_each: the security group IDs may not be known until apply,
# and for_each keys must be known at plan time. The list LENGTH is known.
resource "aws_vpc_security_group_ingress_rule" "db" {
  count                        = length(var.allowed_security_group_ids)
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = var.allowed_security_group_ids[count.index]
  from_port                    = var.port
  to_port                      = var.port
  ip_protocol                  = "tcp"
}

resource "aws_db_instance" "this" {
  identifier     = var.name
  engine         = var.engine
  engine_version = var.engine_version
  instance_class = var.instance_class
  port           = var.port

  allocated_storage     = var.allocated_storage
  max_allocated_storage = var.max_allocated_storage
  storage_type          = "gp3"
  storage_encrypted     = true

  db_name                     = var.db_name
  username                    = var.username
  manage_master_user_password = true # password lives in Secrets Manager, not in state

  db_subnet_group_name   = aws_db_subnet_group.this.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false
  multi_az               = var.multi_az

  backup_retention_period   = var.backup_retention_days
  copy_tags_to_snapshot     = true
  deletion_protection       = var.deletion_protection
  skip_final_snapshot       = var.skip_final_snapshot
  final_snapshot_identifier = var.skip_final_snapshot ? null : "${var.name}-final"

  auto_minor_version_upgrade      = true
  apply_immediately               = var.apply_immediately
  enabled_cloudwatch_logs_exports = ["error", "slowquery"]
}
```

```hcl
# modules/rds/outputs.tf
output "address" {
  value = aws_db_instance.this.address
}

output "port" {
  value = aws_db_instance.this.port
}

output "db_name" {
  value = aws_db_instance.this.db_name
}

output "username" {
  value = aws_db_instance.this.username
}

output "master_user_secret_arn" {
  description = "Secrets Manager secret holding {\"username\":...,\"password\":...}"
  value       = aws_db_instance.this.master_user_secret[0].secret_arn
}

output "security_group_id" {
  value = aws_security_group.db.id
}
```

Using SQL Server instead of MySQL: set `engine = "sqlserver-ex"` (Express, cheapest; `"sqlserver-se"` for Standard), `engine_version` to a current SQL Server version, `port = 1433`, `db_name = null` (RDS for SQL Server does not create a database at launch; your migrations create it), `license_model = "license-included"` (add it as an argument), change the log exports to `["error"]`, and note that Express edition does not support Multi-AZ. SQL Server instances are noticeably more expensive than MySQL ones.


### 24.4 The shared configuration (ECR)

```hcl
# infra/shared/main.tf
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  backend "s3" {
    bucket       = "acme-tfstate-123456789012-eu-west-2"
    key          = "shared/terraform.tfstate"
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "eu-west-2"
  default_tags {
    tags = { Project = "acme", ManagedBy = "terraform", Environment = "shared" }
  }
}

resource "aws_ecr_repository" "app" {
  name                 = "acme-app"
  image_tag_mutability = "IMMUTABLE" # a tag, once pushed, can never point to a different image

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "AES256"
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep the last 50 images"
      selection = {
        tagStatus   = "any"
        countType   = "imageCountMoreThan"
        countNumber = 50
      }
      action = { type = "expire" }
    }]
  })
}

output "repository_url" {
  value = aws_ecr_repository.app.repository_url
}
```

Immutable tags matter: if `1.4.2` could be overwritten, "prod runs 1.4.2" would not tell you which code is running. With immutable tags you cannot push a moving `latest` tag either, which is a good thing for deployments: always deploy a specific version or Git commit SHA.

### 24.5 The environment root modules

`envs/dev/main.tf` (prod's file is identical except the backend `key`):

```hcl
# infra/envs/dev/main.tf
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  backend "s3" {
    bucket       = "acme-tfstate-123456789012-eu-west-2"
    key          = "app/dev/terraform.tfstate" # prod: app/prod/terraform.tfstate
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = var.region

  default_tags {
    tags = {
      Project     = var.project
      Environment = var.environment
      ManagedBy   = "terraform"
    }
  }
}

locals {
  name = "${var.project}-${var.environment}"
}

module "network" {
  source             = "../../modules/network"
  name               = local.name
  cidr               = var.vpc_cidr
  az_count           = var.az_count
  single_nat_gateway = var.single_nat_gateway
}

module "alb" {
  source              = "../../modules/alb"
  name                = local.name
  vpc_id              = module.network.vpc_id
  public_subnet_ids   = module.network.public_subnet_ids
  certificate_arn     = var.certificate_arn
  deletion_protection = var.environment == "prod"
}

module "app" {
  source                = "../../modules/ecs-service"
  name                  = "${local.name}-app"
  aws_region            = var.region
  vpc_id                = module.network.vpc_id
  private_subnet_ids    = module.network.private_subnet_ids
  alb_security_group_id = module.alb.alb_security_group_id
  target_group_arn      = module.alb.target_group_arn

  container_image = var.container_image
  cpu             = var.app_cpu
  memory          = var.app_memory
  desired_count   = var.app_min_count
  min_count       = var.app_min_count
  max_count       = var.app_max_count

  environment_variables = {
    ASPNETCORE_ENVIRONMENT = var.aspnetcore_environment
    DB_HOST                = module.db.address
    DB_PORT                = tostring(module.db.port)
    DB_NAME                = module.db.db_name
    DB_USER                = module.db.username
  }

  secrets = {
    DB_PASSWORD = {
      secret_arn = module.db.master_user_secret_arn
      json_key   = "password"
    }
  }

  log_retention_days = var.log_retention_days
  container_insights = var.container_insights
}

module "db" {
  source                     = "../../modules/rds"
  name                       = local.name
  vpc_id                     = module.network.vpc_id
  database_subnet_ids        = module.network.database_subnet_ids
  allowed_security_group_ids = [module.app.task_security_group_id]

  instance_class        = var.db_instance_class
  allocated_storage     = var.db_allocated_storage
  multi_az              = var.db_multi_az
  backup_retention_days = var.db_backup_retention_days
  deletion_protection   = var.db_deletion_protection
  skip_final_snapshot   = var.db_skip_final_snapshot
}
```

Notice that `module.app` uses outputs of `module.db`, and `module.db` uses an output of `module.app`. That is **not** a cycle, because Terraform builds its graph from individual resources: the database security group rule needs the task security group, and the task definition needs the database address and secret. Neither resource needs itself.

`envs/dev/variables.tf` (the same file in prod):

```hcl
variable "region" {
  type    = string
  default = "eu-west-2"
}

variable "project" {
  type    = string
  default = "acme"
}

variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "test", "uat", "prod"], var.environment)
    error_message = "environment must be dev, test, uat or prod."
  }
}

variable "vpc_cidr" {
  type = string
}

variable "az_count" {
  type    = number
  default = 2
}

variable "single_nat_gateway" {
  type    = bool
  default = true
}

variable "certificate_arn" {
  type    = string
  default = null
}

variable "container_image" {
  type = string
}

variable "app_cpu" {
  type    = number
  default = 256
}

variable "app_memory" {
  type    = number
  default = 512
}

variable "app_min_count" {
  type    = number
  default = 1
}

variable "app_max_count" {
  type    = number
  default = 1
}

variable "aspnetcore_environment" {
  type    = string
  default = "Development"
}

variable "log_retention_days" {
  type    = number
  default = 14
}

variable "container_insights" {
  type    = string
  default = "enabled"
}

variable "db_instance_class" {
  type    = string
  default = "db.t4g.micro"
}

variable "db_allocated_storage" {
  type    = number
  default = 20
}

variable "db_multi_az" {
  type    = bool
  default = false
}

variable "db_backup_retention_days" {
  type    = number
  default = 1
}

variable "db_deletion_protection" {
  type    = bool
  default = true
}

variable "db_skip_final_snapshot" {
  type    = bool
  default = false
}
```

`envs/dev/outputs.tf` (same in prod):

```hcl
output "app_url" {
  value = var.certificate_arn == null ? "http://${module.alb.alb_dns_name}" : "https://${module.alb.alb_dns_name}"
}

output "ecs_cluster_name" {
  value = module.app.cluster_name
}

output "ecs_service_name" {
  value = module.app.service_name
}

output "task_definition_family" {
  value = module.app.task_definition_family
}

output "db_address" {
  value = module.db.address
}

output "db_secret_arn" {
  value = module.db.master_user_secret_arn
}
```

The environments differ only in their values:

```hcl
# envs/dev/terraform.tfvars
environment            = "dev"
vpc_cidr               = "10.10.0.0/16"
az_count               = 2
single_nat_gateway     = true
container_image        = "123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app:0.1.0"
app_cpu                = 256
app_memory             = 512
app_min_count          = 1
app_max_count          = 2
aspnetcore_environment = "Development"
log_retention_days     = 7

db_instance_class        = "db.t4g.micro"
db_multi_az              = false
db_backup_retention_days = 1
db_deletion_protection   = false # dev can be torn down
db_skip_final_snapshot   = true
```

```hcl
# envs/prod/terraform.tfvars
environment            = "prod"
vpc_cidr               = "10.20.0.0/16"
az_count               = 3
single_nat_gateway     = false
certificate_arn        = "arn:aws:acm:eu-west-2:123456789012:certificate/abcd-1234"
container_image        = "123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app:0.1.0"
app_cpu                = 1024
app_memory             = 2048
app_min_count          = 2
app_max_count          = 6
aspnetcore_environment = "Production"
log_retention_days     = 90
container_insights     = "enhanced"

db_instance_class        = "db.m7g.large"
db_allocated_storage     = 100
db_multi_az              = true
db_backup_retention_days = 14
db_deletion_protection   = true
db_skip_final_snapshot   = false
```

Different VPC CIDRs per environment (10.10/16, 10.20/16) are deliberate: if you ever connect the VPCs (peering, Transit Gateway, VPN to the office), overlapping ranges cannot be routed.

### 24.6 Running it

```bash
cd infra/shared
terraform init && terraform apply
# Outputs: repository_url = "123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app"
# (build and push image 0.1.0 before the environments, or tasks cannot start)

cd ../envs/dev
terraform init
terraform fmt -check -recursive ../..
terraform validate
terraform plan -out=tfplan
```

```
...
  # module.db.aws_db_instance.this will be created
  # module.network.aws_nat_gateway.this["eu-west-2a"] will be created
  # module.app.aws_ecs_service.app will be created
...
Plan: 44 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + app_url                = (known after apply)
  + ecs_cluster_name       = "acme-dev-app"
  ...
```

```bash
terraform apply tfplan
```

The RDS instance usually takes 5-10 minutes; NAT gateways about 2 minutes. At the end:

```
Apply complete! Resources: 44 added, 0 changed, 0 destroyed.

Outputs:

app_url = "http://acme-dev-123456789.eu-west-2.elb.amazonaws.com"
db_address = "acme-dev.abcdefghijkl.eu-west-2.rds.amazonaws.com"
ecs_cluster_name = "acme-dev-app"
ecs_service_name = "app"
...
```

Check it:

```bash
curl -i "$(terraform output -raw app_url)/health"
# HTTP/1.1 200 OK

aws ecs describe-services --cluster acme-dev-app --services app \
  --query "services[0].{running:runningCount,desired:desiredCount,status:deployments[0].rolloutState}"
# { "running": 1, "desired": 1, "status": "COMPLETED" }
```

Then prod: `cd ../prod && terraform init && terraform plan -out=tfplan`, review, apply (in real life, through the pipeline with an approval).

### 24.7 Changing things safely

Suppose you add a CloudWatch alarm to the `ecs-service` module. Both environments use the module from the same repo folder, so one pull request changes both. The pipeline:

1. Runs `plan` for dev and prod on the pull request and posts both summaries.
2. After merge, applies dev automatically.
3. Waits for approval, then applies prod.

If you want to roll a risky module change out to dev weeks before prod, move the modules to their own repository with version tags and point each environment at a tag (`source = "git::https://...//ecs-service?ref=v1.5.0"`). Then upgrading prod is a separate, explicit pull request.

### 24.8 Teardown of dev

```bash
cd infra/envs/dev
terraform destroy
```

This works because dev has `db_deletion_protection = false` and `db_skip_final_snapshot = true`. Prod would refuse, which is exactly what you want. If an ALB had `enable_deletion_protection = true`, destroy would fail with an error until you set it to false and apply first.

---

## 25. Common mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Committing `terraform.tfstate` to Git | Secrets leak; no locking; merge conflicts corrupt state | Remote backend (S3 + locking), `.gitignore` state files |
| Not committing `.terraform.lock.hcl` | Each machine may pick a different provider version | Commit it; update with `init -upgrade` in a PR |
| Not reading the plan | A `-/+` on a database destroys data | Read every plan; look for `forces replacement` and `destroy` |
| `count` over a list that changes | Items shift index and get replaced | `for_each` with stable keys |
| Hard-coding credentials in the provider block | Keys end up in Git | Credential chain: SSO locally, OIDC in CI |
| One state for everything | Slow plans, huge blast radius, everyone blocked by one lock | Split state by environment and by layer (network, data, app) |
| Using `-target` routinely | Leaves state partly applied and dependencies out of sync | Only for emergencies; follow with a full plan |
| Manual console changes in Terraform-managed resources | Drift; the next apply silently reverts the fix | All changes through code; drift detection |
| `sensitive = true` treated as encryption | Values are still plain text in state | Protect state; use managed passwords, write-only arguments, Secrets Manager |
| Provider blocks inside reusable modules | Modules cannot be used with `for_each`/`count` and are hard to remove | Providers only in root modules |
| Unpinned module sources (`?ref=main`) | Upstream change alters your infra without a code change | Pin tags or SHAs, `version` for registry modules |
| Renaming resources without `moved` blocks | Destroy + recreate | `moved` blocks |
| Running `force-unlock` while a run is active | State corruption | Confirm nobody is running first |
| Giant modules with dozens of boolean switches | Nobody understands them | Small focused modules, composition in the root |
| Forgetting AWS-side protection | `prevent_destroy` disappears when the block is deleted | Also set `deletion_protection` on RDS/ALB, S3 versioning, backups |
| No cost awareness | Forgotten NAT gateways and databases in dev cost money every hour | Tags, budgets, scheduled teardown of dev, `infracost` in PRs |


---

## Key takeaways

- **IaC** turns infrastructure into reviewed, versioned, repeatable code. It fixes click-ops problems: no record, drift, no review, slow recovery.
- **Terraform is declarative**: you describe the end state, it computes a plan of create/update/replace/destroy actions and applies them in dependency order. Running it twice changes nothing (idempotency).
- **The workflow** is `init` (providers, backend, modules) -> `plan` (preview) -> `apply` (change + update state). Save the plan with `-out` and apply that file in pipelines.
- **Providers** talk to APIs; **resources** are managed objects; **data sources** read existing objects; **variables** are inputs; **outputs** are return values; **locals** are named expressions.
- **Prefer `for_each` over `count`**: `count` identifies items by position, so removing one shifts and replaces the others. Use `count` for on/off switches or when only the length is known at plan time.
- **State is Terraform's memory**: the link between code addresses and real resource IDs. Keep it remote (S3), encrypted, versioned and locked. Never edit or commit it.
- **Locking**: S3 native locking (`use_lockfile = true`, GA in Terraform 1.11, OpenTofu 1.10) replaces the DynamoDB lock table, which is deprecated but still works.
- **State holds secrets in plain text.** `sensitive` only hides output. Use RDS-managed passwords, write-only arguments (1.11+), Secrets Manager, and strict access to the state bucket.
- **Modules** are folders with inputs and outputs. Keep them focused, without provider blocks, versioned with tags, and compose them in thin environment root modules.
- **Environments**: separate folders (or separate backend configs) with separate state, ideally separate AWS accounts for prod. CLI workspaces are fine for short-lived copies, weak for strong isolation.
- **`import`, `moved` and `removed` blocks** make adoption and refactoring reviewable in a plan instead of running state commands by hand.
- **Drift** is detected with `plan -refresh-only` and scheduled `plan -detailed-exitcode`; prevent it by removing console write access.
- **Lifecycle rules**: `prevent_destroy`, `create_before_destroy`, `ignore_changes`, `replace_triggered_by`, preconditions and postconditions.
- **Quality gates**: `fmt -check`, `validate`, TFLint, Checkov or Trivy (tfsec is now part of Trivy), `terraform test`, policy as code.
- **In CI**: pinned versions, OIDC credentials, plan on PR, saved plan as artifact, manual approval for prod, apply exactly the approved plan, one run per environment at a time.
- **Alternatives**: OpenTofu (open-source fork, mostly compatible), CloudFormation (AWS-managed state, auto rollback), AWS CDK (real languages on top of CloudFormation), Pulumi (real languages, multi-cloud).

---

## Interview questions

**1. What is Infrastructure as Code and why use it?**
Describing infrastructure in version-controlled files and using a tool to create and update it. Benefits: repeatable environments, code review, history and audit, less drift, faster disaster recovery, automation through pipelines.

**2. Declarative vs imperative IaC?**
Declarative tools (Terraform, CloudFormation) take the desired end state and work out the steps; running them again changes nothing. Imperative scripts list steps; running them twice may create duplicates unless you write existence checks yourself.

**3. What does `terraform init` do?**
Downloads providers and modules, configures the backend (and migrates state if the backend changed), and creates or checks the dependency lock file `.terraform.lock.hcl`.

**4. What is the difference between `plan` and `apply`? Why save a plan?**
`plan` refreshes state and shows what would change without changing anything. `apply` makes the changes and updates state. Saving the plan (`-out`) and applying that file guarantees you apply exactly what was reviewed and approved; Terraform rejects the saved plan if state changed in between.

**5. What is Terraform state and why is it needed?**
A JSON record mapping resource addresses in code to real object IDs, plus their attributes and dependencies. Terraform needs it to know what it manages, to calculate diffs, to destroy things removed from code, and for performance.

**6. Where should state live and how do you protect it?**
In a remote backend such as an S3 bucket with versioning, encryption (SSE-KMS), blocked public access and least-privilege IAM, plus locking. Never in Git, because it contains secrets in plain text and Git cannot lock.

**7. How does state locking work with S3?**
When a run starts, Terraform creates a lock. With `use_lockfile = true` (Terraform 1.11+), it writes a `.tflock` object using an S3 conditional write that fails if the object already exists; a second run gets "Error acquiring the state lock". Older setups use a DynamoDB table, which is now deprecated. The lock is deleted when the run ends.

**8. Two engineers run `terraform apply` on the same environment at the same time. What happens?**
With locking, the second one fails (or waits with `-lock-timeout`) until the first finishes; then it must plan again because state changed. Without locking, both read the same state, both change AWS, and the last write wins, which can corrupt state or create duplicate resources. The real fix is to run applies only from a pipeline with one run per environment at a time.

**9. `count` vs `for_each`?**
`count` makes N numbered copies; removing an item in the middle shifts indexes and replaces later items. `for_each` keys copies by map key or set value, so adding or removing one item only affects that item. Use `for_each` by default; use `count` for conditional creation (`count = var.enabled ? 1 : 0`) or when only the length is known at plan time.

**10. What is a data source?**
A read-only lookup of something that exists outside this configuration, such as the current account ID, an AMI, or a VPC by tag. Terraform does not create or delete it.

**11. What is a module and how do you design a good one?**
A folder of Terraform files with input variables and outputs, called from other configurations. Good modules are focused on one job, have typed and documented variables with sensible defaults, output the IDs callers need, contain no provider blocks, and are versioned with tags.

**12. How do you manage multiple environments?**
Same modules, separate root folders (or separate backend configs and var files) per environment, each with its own state key, ideally separate AWS accounts for prod, and a pipeline that promotes changes from dev to prod. Workspaces share one backend and credentials and are easy to mix up, so they are better for temporary copies.

**13. How do you bring an existing, manually created resource under Terraform?**
Add an `import` block with the target address and the resource ID, write or generate the resource block (`terraform plan -generate-config-out=generated.tf`), adjust until the plan shows only "import" and no changes, then apply.

**14. You renamed a resource and the plan wants to destroy and recreate it. How do you fix it?**
Add a `moved { from = old.address, to = new.address }` block. The plan then shows a move with no infrastructure change.

**15. What is drift and how do you handle it?**
Differences between real infrastructure and what Terraform last recorded, usually from manual changes. Detect with `terraform plan -refresh-only` or a scheduled `plan -detailed-exitcode`. Either apply to revert it or update the code to accept it. Prevent it by removing console write access and making the pipeline the only path to change.

**16. How do you keep secrets out of Terraform state?**
Let AWS generate and store them (`manage_master_user_password` for RDS), use write-only arguments with ephemeral values (Terraform 1.11+), inject secrets at runtime from Secrets Manager/SSM instead of passing values through Terraform, and treat the state bucket as secret storage anyway. `sensitive = true` only hides values from the console output.

**17. What does `create_before_destroy` do and when do you need it?**
When a change forces replacement, Terraform creates the new resource first and destroys the old one after, avoiding downtime. Names must be unique, so use `name_prefix`. Typical for launch templates, certificates and target groups.

**18. Why do we use `ignore_changes = [task_definition, desired_count]` on an ECS service?**
Because other systems own those fields: the application pipeline deploys new task definition revisions and autoscaling changes the desired count. Without it, every Terraform apply would roll the service back to Terraform's values.

**19. What checks do you run on Terraform code in a pull request?**
`terraform fmt -check`, `terraform validate`, TFLint, a security scanner such as Checkov or Trivy, optional `terraform test`, policy checks (OPA/Sentinel), a cost estimate (Infracost), and `terraform plan` with the summary posted to the PR.

**20. Terraform vs OpenTofu vs CloudFormation vs CDK?**
Terraform: multi-cloud HCL, self-managed state, BSL licence. OpenTofu: open-source fork of Terraform with extras like state encryption. CloudFormation: AWS-only, AWS-managed state, automatic rollback. CDK: write TypeScript/C#/Python that synthesizes CloudFormation, with high-level constructs. Choose based on cloud scope, team skills, licence policy and whether you want to manage state.

**21. A `terraform apply` failed halfway. What state are you in?**
Terraform is not transactional. Resources created before the failure exist and are recorded in state. Read the error, fix the cause (permissions, quota, invalid value), and run plan/apply again; Terraform continues from the current reality. If a resource was created in AWS but not recorded (rare, for example a crash), import it.

**22. What is the dependency lock file?**
`.terraform.lock.hcl` records the exact provider versions and checksums chosen by `init`. Commit it so every developer and pipeline uses the same provider builds; change it deliberately with `terraform init -upgrade`.
