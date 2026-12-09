# DevOps Hands-on Projects

> Build it yourself. Six projects that take you from an empty AWS account to a Terraform-managed ECS stack, deployed by GitHub Actions and Azure DevOps pipelines that use short-lived credentials, with infrastructure changes reviewed as plans, and with tracing, dashboards and alarms. Every file and command is included, with checkpoints and fixes for the errors you are most likely to hit.

## What you will learn

- How to bootstrap Terraform remote state in S3 and build a VPC + ALB + ECS Fargate + RDS stack from modules.
- How to set up OIDC between GitHub Actions and AWS and build a test -> build -> push -> deploy pipeline.
- How to build the same pipeline in Azure DevOps with an AWS service connection, environments and approvals.
- How to run Terraform from a pipeline: plan on pull request, apply after approval.
- How to add OpenTelemetry tracing (ADOT sidecar -> X-Ray) and a CloudWatch dashboard with alarms, all in Terraform.
- How to describe this work on your resume and talk about it in interviews.
- How to tear everything down so you stop paying.

## Table of contents

1. [Before you start](#1-before-you-start)
2. [Project 0: the sample application](#2-project-0-the-sample-application)
3. [Project A: Terraform VPC + ALB + ECS Fargate + RDS (dev) with remote state](#3-project-a-terraform-vpc--alb--ecs-fargate--rds-dev-with-remote-state)
4. [Project B: GitHub Actions with OIDC: test, build, push to ECR, deploy to ECS](#4-project-b-github-actions-with-oidc-test-build-push-to-ecr-deploy-to-ecs)
5. [Project C: the same pipeline in Azure DevOps](#5-project-c-the-same-pipeline-in-azure-devops)
6. [Project D: Terraform pipeline: plan on PR, apply after approval](#6-project-d-terraform-pipeline-plan-on-pr-apply-after-approval)
7. [Project E: OpenTelemetry tracing, CloudWatch dashboard and alarms](#7-project-e-opentelemetry-tracing-cloudwatch-dashboard-and-alarms)
8. [Project F: your resume and how to talk about it](#8-project-f-your-resume-and-how-to-talk-about-it)
9. [Teardown: stop paying](#9-teardown-stop-paying)
10. [Key takeaways](#key-takeaways)
11. [Interview questions](#interview-questions)

---

## 1. Before you start

### 1.1 Cost warning

These projects create real AWS resources that cost money **every hour they exist**, mainly the NAT gateway, the load balancer, the RDS instance and Fargate tasks. Rough cost for the dev stack: **3-5 USD per day** (prices vary by region and change over time). Do the projects over a few focused days and run the **teardown** (section 9) when you finish, or at least destroy `envs/dev` at the end of each session (recreating it takes about 15 minutes).

Set up a **budget alert first**: AWS console -> Billing and Cost Management -> Budgets -> Create budget -> "Monthly cost budget" -> amount 20 USD -> your email. You will get an email at 85% and 100%.

### 1.2 Tools

| Tool | Check | Notes |
|---|---|---|
| AWS account with admin access (for setup) | - | Use IAM Identity Center (SSO) user, not the root user |
| AWS CLI v2 | `aws --version` | `aws configure sso`, then `aws sso login --profile learn` |
| Terraform 1.11+ | `terraform -version` | 1.11+ for S3 native locking (or OpenTofu 1.10+, replace `terraform` with `tofu`) |
| Docker Desktop (or Docker Engine) | `docker version` | Builds Linux images |
| .NET 10 SDK | `dotnet --version` | For the sample app |
| Git | `git --version` | |
| jq | `jq --version` | Used in deploy scripts (preinstalled on CI agents) |
| GitHub account | - | For project B and D |
| Azure DevOps organization | - | For project C (free tier is enough) |

On Windows, run the bash commands in **Git Bash** or **WSL**. Where PowerShell differs, it is shown.

Set your profile and region for the whole session:

```bash
export AWS_PROFILE=learn
export AWS_REGION=eu-west-2
aws sts get-caller-identity
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo $ACCOUNT_ID
```

```powershell
# PowerShell equivalent
$env:AWS_PROFILE = "learn"; $env:AWS_REGION = "eu-west-2"
$env:ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
```

**What you should see:** a JSON identity with your account number, and the 12-digit account ID echoed.

Everywhere below, replace `123456789012` with your account ID, `eu-west-2` with your region if different, and `YOUR_GITHUB_USER/acme-app` with your repository.

### 1.3 Repository layout you will end up with

```
acme-app/
+-- src/Acme.Api/                 sample .NET 10 API
+-- tests/Acme.Api.Tests/         xUnit tests
+-- Dockerfile
+-- .dockerignore
+-- scripts/deploy-ecs.sh         used by Azure DevOps
+-- .github/workflows/            project B and D
+-- azure-pipelines.yml           project C
+-- infra/
    +-- bootstrap/                state bucket (local state)
    +-- shared/                   ECR repository
    +-- ci-github/                OIDC provider + roles for GitHub (project B, D)
    +-- ci-azdo/                  IAM for Azure DevOps (project C)
    +-- modules/                  network, alb, ecs-service, rds
    +-- envs/dev/                 the dev environment (+ monitoring.tf in project E)
```

One repository holds both the application and the infrastructure, which keeps the projects simple. Many companies split them into separate repositories; the techniques are the same.

```bash
mkdir acme-app && cd acme-app
git init -b main
```

`.gitignore` at the root:

```
# .NET
bin/
obj/
*.user
.vs/
TestResults/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log

# misc
.env
current.json
new.json
```

---

## 2. Project 0: the sample application

A tiny ASP.NET Core API with a health endpoint, a version endpoint, a database check and an endpoint that fails on purpose (to test alarms later).

### 2.1 Create the projects

```bash
dotnet new sln -n Acme
dotnet new web -n Acme.Api -o src/Acme.Api
dotnet new xunit -n Acme.Api.Tests -o tests/Acme.Api.Tests
dotnet sln add src/Acme.Api tests/Acme.Api.Tests
dotnet add tests/Acme.Api.Tests reference src/Acme.Api
dotnet add tests/Acme.Api.Tests package Microsoft.AspNetCore.Mvc.Testing
dotnet add src/Acme.Api package MySqlConnector
```

Note: the .NET 10 SDK creates the solution in the newer `.slnx` format by default (`Acme.slnx`). All `dotnet` commands work with it.

### 2.2 `src/Acme.Api/Program.cs`

```csharp
using MySqlConnector;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var version = Environment.GetEnvironmentVariable("APP_VERSION") ?? "dev";

app.MapGet("/", () => Results.Ok(new { service = "acme-api", version }));

app.MapGet("/health", () => Results.Ok("healthy"));

app.MapGet("/api/time", () => Results.Ok(new { utc = DateTime.UtcNow, version }));

// Checks that the container can reach the database using the injected settings.
app.MapGet("/api/db", async () =>
{
    var host = Environment.GetEnvironmentVariable("DB_HOST");
    if (string.IsNullOrEmpty(host))
        return Results.Problem("DB_HOST not configured", statusCode: 503);

    var cs = new MySqlConnectionStringBuilder
    {
        Server = host,
        Port = uint.Parse(Environment.GetEnvironmentVariable("DB_PORT") ?? "3306"),
        Database = Environment.GetEnvironmentVariable("DB_NAME"),
        UserID = Environment.GetEnvironmentVariable("DB_USER"),
        Password = Environment.GetEnvironmentVariable("DB_PASSWORD"),
        SslMode = MySqlSslMode.Required,
        ConnectionTimeout = 5
    }.ConnectionString;

    await using var conn = new MySqlConnection(cs);
    await conn.OpenAsync();
    await using var cmd = new MySqlCommand("SELECT VERSION()", conn);
    var dbVersion = await cmd.ExecuteScalarAsync();
    return Results.Ok(new { database = "reachable", dbVersion });
});

// Fails on purpose so you can test error alarms.
app.MapGet("/api/boom", () => Results.Problem("Simulated failure", statusCode: 500));

app.Run();

public partial class Program { }   // lets the test project use WebApplicationFactory<Program>
```

### 2.3 `tests/Acme.Api.Tests/ApiTests.cs`

Delete the template's `UnitTest1.cs` and add:

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc.Testing;

namespace Acme.Api.Tests;

public class ApiTests(WebApplicationFactory<Program> factory) : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task Health_returns_200()
    {
        var client = factory.CreateClient();
        var response = await client.GetAsync("/health");
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    }

    [Fact]
    public async Task Root_returns_service_name()
    {
        var client = factory.CreateClient();
        var body = await client.GetStringAsync("/");
        Assert.Contains("acme-api", body);
    }

    [Fact]
    public async Task Db_without_configuration_returns_503()
    {
        var client = factory.CreateClient();
        var response = await client.GetAsync("/api/db");
        Assert.Equal(HttpStatusCode.ServiceUnavailable, response.StatusCode);
    }
}
```

```bash
dotnet test
```

**What you should see:**

```
Passed!  - Failed:     0, Passed:     3, Skipped:     0, Total:     3
```

### 2.4 `Dockerfile` and `.dockerignore`

```dockerfile
# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY src/Acme.Api/Acme.Api.csproj src/Acme.Api/
RUN dotnet restore src/Acme.Api/Acme.Api.csproj
COPY src/ src/
RUN dotnet publish src/Acme.Api/Acme.Api.csproj -c Release -o /app --no-restore /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
ARG VERSION=dev
ENV APP_VERSION=$VERSION \
    ASPNETCORE_HTTP_PORTS=8080
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Acme.Api.dll"]
```

```
**/bin
**/obj
**/TestResults
.git
.github
infra
*.md
```

```bash
docker build --platform linux/amd64 --build-arg VERSION=0.1.0 -t acme-app:0.1.0 .
docker run --rm -p 8080:8080 acme-app:0.1.0
# in another terminal
curl http://localhost:8080/
```

**What you should see:** `{"service":"acme-api","version":"0.1.0"}`. Stop the container with Ctrl+C.

`--platform linux/amd64` matters on Apple Silicon or ARM machines: the ECS task in these projects runs on X86_64. An ARM image on X86 Fargate fails with `exec format error`.

### 2.5 Using Node instead

If you prefer Node.js, an Express app with the same endpoints works identically in every project. Use `node:24-alpine` as the base image, listen on port 8080, run `npm ci` and `npm test` (Jest + Supertest) in the pipeline instead of the `dotnet` commands, and connect to MySQL with the `mysql2` package. Everything in the infrastructure stays the same.

Commit:

```bash
git add . && git commit -m "feat: sample api"
```

---

## 3. Project A: Terraform VPC + ALB + ECS Fargate + RDS (dev) with remote state

Goal: a working dev environment, fully in Terraform, with state in S3 and locking.

```
 Step 1 bootstrap  -> S3 state bucket (local state, once)
 Step 2 shared     -> ECR repository (remote state)
 Step 3 push image -> acme-app:0.1.0 in ECR
 Step 4 modules    -> network, alb, ecs-service, rds
 Step 5 envs/dev   -> calls the modules (remote state)
 Step 6 verify     -> curl the ALB, check DB connectivity
```

### 3.1 Step 1: bootstrap the state bucket

`infra/bootstrap/main.tf`:

```hcl
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  # No backend block: this small configuration keeps local state on purpose.
}

provider "aws" {
  region = "eu-west-2"
}

data "aws_caller_identity" "current" {}

resource "aws_s3_bucket" "tfstate" {
  bucket = "acme-tfstate-${data.aws_caller_identity.current.account_id}-eu-west-2"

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

output "state_bucket" {
  value = aws_s3_bucket.tfstate.bucket
}
```

```bash
cd infra/bootstrap
terraform init
terraform apply
```

**What you should see:**

```
Plan: 4 to add, 0 to change, 0 to destroy.
...
Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

Outputs:

state_bucket = "acme-tfstate-123456789012-eu-west-2"
```

Keep the local `terraform.tfstate` of this folder somewhere safe (it is git-ignored). It only describes the bucket. Losing it is not a disaster: you could re-import the bucket.

### 3.2 Step 2: the shared ECR repository

`infra/shared/main.tf` (replace the account ID in the bucket name):

```hcl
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
  image_tag_mutability = "IMMUTABLE"
  force_delete         = true # learning project: lets terraform destroy delete images too

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep the last 30 images"
      selection    = { tagStatus = "any", countType = "imageCountMoreThan", countNumber = 30 }
      action       = { type = "expire" }
    }]
  })
}

output "repository_url" {
  value = aws_ecr_repository.app.repository_url
}
```

```bash
cd ../shared
terraform init
terraform apply
```

**What you should see:** `repository_url = "123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app"`, and in S3 a new object `shared/terraform.tfstate`.

Check locking works: open a second terminal in the same folder and run `terraform plan` while the first terminal is in the middle of `terraform apply` (waiting at the "Enter a value" prompt). The second one prints `Error acquiring the state lock`. Answer `no` in the first terminal.

### 3.3 Step 3: push the first image

```bash
cd ../..                                   # back to the repository root
REGISTRY=$ACCOUNT_ID.dkr.ecr.eu-west-2.amazonaws.com
aws ecr get-login-password --region eu-west-2 | docker login --username AWS --password-stdin $REGISTRY
docker build --platform linux/amd64 --build-arg VERSION=0.1.0 -t $REGISTRY/acme-app:0.1.0 .
docker push $REGISTRY/acme-app:0.1.0
```

```powershell
# PowerShell
$REGISTRY = "$env:ACCOUNT_ID.dkr.ecr.eu-west-2.amazonaws.com"
aws ecr get-login-password --region eu-west-2 | docker login --username AWS --password-stdin $REGISTRY
docker build --platform linux/amd64 --build-arg VERSION=0.1.0 -t "$REGISTRY/acme-app:0.1.0" .
docker push "$REGISTRY/acme-app:0.1.0"
```

**What you should see:** `Login Succeeded`, then layer upload lines and `0.1.0: digest: sha256:... size: ...`. In the ECR console, the image appears with a scan status.

### 3.4 Step 4: write the modules

Create the four module folders under `infra/modules/` with exactly these files.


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


### 3.5 Step 5: the dev environment

`infra/envs/dev/main.tf`:

```hcl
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
    key          = "app/dev/terraform.tfstate"
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = var.region
  default_tags {
    tags = {
      Project     = "acme"
      Environment = "dev"
      ManagedBy   = "terraform"
    }
  }
}

locals {
  name = "acme-dev"
}

module "network" {
  source             = "../../modules/network"
  name               = local.name
  cidr               = "10.10.0.0/16"
  az_count           = 2
  single_nat_gateway = true
}

module "alb" {
  source            = "../../modules/alb"
  name              = local.name
  vpc_id            = module.network.vpc_id
  public_subnet_ids = module.network.public_subnet_ids
  # certificate_arn not set: HTTP only in dev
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
  desired_count   = 1
  min_count       = 1
  max_count       = 2

  environment_variables = {
    ASPNETCORE_ENVIRONMENT = "Development"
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

  log_retention_days     = 7
  enable_execute_command = true
}

module "db" {
  source                     = "../../modules/rds"
  name                       = local.name
  vpc_id                     = module.network.vpc_id
  database_subnet_ids        = module.network.database_subnet_ids
  allowed_security_group_ids = [module.app.task_security_group_id]

  instance_class        = "db.t4g.micro"
  allocated_storage     = 20
  max_allocated_storage = 0 # no storage autoscaling in dev
  multi_az              = false
  backup_retention_days = 1
  deletion_protection   = false
  skip_final_snapshot   = true
  apply_immediately     = true
}
```

`infra/envs/dev/variables.tf`:

```hcl
variable "region" {
  type    = string
  default = "eu-west-2"
}

variable "container_image" {
  description = "Image used for the first task definition revision; later releases come from the pipeline"
  type        = string
}

variable "app_cpu" {
  type    = number
  default = 256
}

variable "app_memory" {
  type    = number
  default = 512
}
```

`infra/envs/dev/terraform.tfvars`:

```hcl
container_image = "123456789012.dkr.ecr.eu-west-2.amazonaws.com/acme-app:0.1.0"
```

`infra/envs/dev/outputs.tf`:

```hcl
output "app_url" {
  value = "http://${module.alb.alb_dns_name}"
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
```

Run it:

```bash
cd infra/envs/dev
terraform init
terraform fmt -recursive ../..
terraform validate
terraform plan -out=tfplan
```

**What you should see:**

```
Initializing modules...
- alb in ../../modules/alb
- app in ../../modules/ecs-service
- db in ../../modules/rds
- network in ../../modules/network
Initializing the backend...
Successfully configured the backend "s3"!
...
Success! The configuration is valid.
...
Plan: 44 to add, 0 to change, 0 to destroy.
```

(The exact count may differ by one or two depending on provider version.) Read through the plan: you should see 6 subnets, 1 NAT gateway, 1 load balancer, 1 ECS service, 1 DB instance, and nothing being destroyed.

```bash
terraform apply tfplan
```

This takes about 10-15 minutes, mostly waiting for RDS.

**What you should see at the end:**

```
Apply complete! Resources: 44 added, 0 changed, 0 destroyed.

Outputs:

app_url = "http://acme-dev-1234567890.eu-west-2.elb.amazonaws.com"
db_address = "acme-dev.xxxxxxxxxxxx.eu-west-2.rds.amazonaws.com"
ecs_cluster_name = "acme-dev-app"
ecs_service_name = "app"
task_definition_family = "acme-dev-app"
```

### 3.6 Step 6: verify

```bash
APP_URL=$(terraform output -raw app_url)
curl -s $APP_URL/
curl -s $APP_URL/health
curl -s $APP_URL/api/db
```

**What you should see** (the service may need 1-2 minutes after apply for the task to become healthy; until then you get `503 Service Temporarily Unavailable` from the ALB):

```
{"service":"acme-api","version":"0.1.0"}
"healthy"
{"database":"reachable","dbVersion":"8.4.x"}
```

The `/api/db` response proves the whole chain: the task got the password from Secrets Manager through the execution role, the task security group can reach the database security group, and the database subnets work.

Look around:

```bash
aws ecs describe-services --cluster acme-dev-app --services app \
  --query "services[0].{desired:desiredCount,running:runningCount,rollout:deployments[0].rolloutState,taskDef:taskDefinition}"

aws logs tail /ecs/acme-dev-app --since 10m
```

Finally run `terraform plan` again. **You should see** `No changes. Your infrastructure matches the configuration.`

Commit the infrastructure code (state is not committed, thanks to `.gitignore`):

```bash
cd ../../..
git add infra && git commit -m "feat(infra): dev environment"
```

### 3.7 Likely errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `BucketAlreadyExists` (bootstrap) | Bucket names are global | The account ID in the name normally makes it unique; add a suffix if needed and update all backend blocks |
| `Error: Backend configuration changed` | You edited the backend block | `terraform init -reconfigure` (or `-migrate-state` to copy state) |
| `Error acquiring the state lock` | Another run is active, or a run was killed | Wait; if nothing is running, `terraform force-unlock <ID>` |
| `CannotPullContainerError: ... not found` (ECS service events) | Image tag not in ECR, wrong region or account in `container_image` | Check `aws ecr describe-images --repository-name acme-app`; fix tfvars; apply |
| `ResourceInitializationError: unable to pull secrets or registry auth` | No route to ECR/Secrets Manager (NAT missing) or execution role lacks permission | Check the private route table has `0.0.0.0/0 -> nat-...`; check the `read-secrets` inline policy |
| Target group shows targets `unhealthy`, ALB returns 502/503 | App not listening on 8080, wrong health path, or SG rule missing | `aws logs tail /ecs/acme-dev-app`; check `ASPNETCORE_HTTP_PORTS=8080` in the image and `/health` path |
| Task stops with `exec format error` | Image built for ARM | Rebuild with `--platform linux/amd64`, push a new tag, update tfvars or deploy via pipeline |
| `InvalidParameterCombination: Cannot find version 8.4...` | Engine version not offered in region | `aws rds describe-db-engine-versions --engine mysql --query "DBEngineVersions[].EngineVersion"` and set `engine_version` |
| `Invalid CPU or memory value specified` | Not a valid Fargate combination | 256 CPU -> 512/1024/2048 MiB; 512 CPU -> 1-4 GiB; 1024 CPU -> 2-8 GiB |
| `/api/db` times out | DB SG does not allow the task SG, or DB in wrong subnets | Check `aws_vpc_security_group_ingress_rule.db` exists and references the task SG |
| `UnauthorizedOperation` / `AccessDenied` | Your SSO role lacks permissions | Use an admin permission set for these learning projects |

---

## 4. Project B: GitHub Actions with OIDC: test, build, push to ECR, deploy to ECS

Goal: every push to `main` tests the app, builds and scans an image, pushes it to ECR with an immutable tag, and deploys it to the dev ECS service. No AWS keys stored anywhere.

```
 push to main
     |
   test (dotnet test)
     |
   build-push  (role github-ecr-push, sub = repo:USER/acme-app:ref:refs/heads/main)
     |
   deploy-dev  (environment dev, role github-deploy-dev, sub = repo:USER/acme-app:environment:dev)
```

### 4.1 Push the repository to GitHub

Create an empty repository `acme-app` on GitHub (private is fine for this project), then:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USER/acme-app.git
git push -u origin main
```

### 4.2 AWS side: OIDC provider and roles (Terraform)

`infra/ci-github/main.tf`:

```hcl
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
    key          = "ci-github/terraform.tfstate"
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

variable "github_repo" {
  description = "owner/name of the GitHub repository"
  type        = string
}

data "aws_caller_identity" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  region     = "eu-west-2"
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

# ---------- helper to build trust policies ----------
data "aws_iam_policy_document" "trust_main_branch" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repo}:ref:refs/heads/main"]
    }
  }
}

data "aws_iam_policy_document" "trust_env_dev" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repo}:environment:dev"]
    }
  }
}

# ---------- role 1: push images to ECR ----------
resource "aws_iam_role" "ecr_push" {
  name               = "github-ecr-push"
  assume_role_policy = data.aws_iam_policy_document.trust_main_branch.json
}

data "aws_iam_policy_document" "ecr_push" {
  statement {
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]
  }
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability",
      "ecr:BatchGetImage",
      "ecr:CompleteLayerUpload",
      "ecr:DescribeImages",
      "ecr:GetDownloadUrlForLayer",
      "ecr:InitiateLayerUpload",
      "ecr:PutImage",
      "ecr:UploadLayerPart"
    ]
    resources = ["arn:aws:ecr:${local.region}:${local.account_id}:repository/acme-app"]
  }
}

resource "aws_iam_role_policy" "ecr_push" {
  name   = "ecr-push"
  role   = aws_iam_role.ecr_push.id
  policy = data.aws_iam_policy_document.ecr_push.json
}

# ---------- role 2: deploy to the dev ECS service ----------
data "aws_iam_role" "dev_execution" {
  name = "acme-dev-app-execution"
}

data "aws_iam_role" "dev_task" {
  name = "acme-dev-app-task"
}

resource "aws_iam_role" "deploy_dev" {
  name               = "github-deploy-dev"
  assume_role_policy = data.aws_iam_policy_document.trust_env_dev.json
}

data "aws_iam_policy_document" "deploy_dev" {
  statement {
    sid       = "TaskDefinitions"
    actions   = ["ecs:DescribeTaskDefinition", "ecs:RegisterTaskDefinition"]
    resources = ["*"] # these actions do not support resource-level permissions
  }
  statement {
    sid       = "Service"
    actions   = ["ecs:UpdateService", "ecs:DescribeServices"]
    resources = ["arn:aws:ecs:${local.region}:${local.account_id}:service/acme-dev-app/app"]
  }
  statement {
    sid       = "PassTaskRoles"
    actions   = ["iam:PassRole"]
    resources = [data.aws_iam_role.dev_execution.arn, data.aws_iam_role.dev_task.arn]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "deploy_dev" {
  name   = "deploy-dev"
  role   = aws_iam_role.deploy_dev.id
  policy = data.aws_iam_policy_document.deploy_dev.json
}

output "ecr_push_role_arn" {
  value = aws_iam_role.ecr_push.arn
}

output "deploy_dev_role_arn" {
  value = aws_iam_role.deploy_dev.arn
}

output "oidc_provider_arn" {
  value = aws_iam_openid_connect_provider.github.arn
}
```

```bash
cd infra/ci-github
terraform init
terraform apply -var="github_repo=YOUR_GITHUB_USER/acme-app"
```

**What you should see:**

```
Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
Outputs:
deploy_dev_role_arn = "arn:aws:iam::123456789012:role/github-deploy-dev"
ecr_push_role_arn = "arn:aws:iam::123456789012:role/github-ecr-push"
oidc_provider_arn = "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
```

If you get `EntityAlreadyExists` for the OIDC provider, your account already has one (only one per URL is allowed). Import it: add `import { to = aws_iam_openid_connect_provider.github, id = "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" }` and apply again.

### 4.3 GitHub side: variables and environment

In the repository on GitHub:

1. **Settings -> Secrets and variables -> Actions -> Variables -> New repository variable**: `AWS_ECR_PUSH_ROLE_ARN` = the `ecr_push_role_arn` output.
2. **Settings -> Environments -> New environment** `dev`. Add environment variables:
   - `AWS_DEPLOY_ROLE_ARN` = the `deploy_dev_role_arn` output
   - `APP_URL` = the `app_url` output from `envs/dev`
3. Optional: under the `dev` environment, "Deployment branches and tags" -> "Selected branches" -> `main`.

None of these values are secrets (role ARNs are not credentials), which is why they are variables.

### 4.4 The workflow

`.github/workflows/app.yml`:

```yaml
name: app

on:
  push:
    branches: [main]
    paths-ignore: ['infra/**', '**.md']
  pull_request:
    branches: [main]
    paths-ignore: ['infra/**', '**.md']
  workflow_dispatch:

permissions:
  contents: read

env:
  AWS_REGION: eu-west-2
  ECR_REPOSITORY: acme-app
  ECS_CLUSTER: acme-dev-app
  ECS_SERVICE: app
  ECS_TASK_FAMILY: acme-dev-app

concurrency:
  group: app-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '10.0.x'
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release --logger "trx" --results-directory TestResults
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: TestResults/
          retention-days: 7

  build-push:
    needs: test
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    outputs:
      image: ${{ steps.meta.outputs.image }}
    steps:
      - uses: actions/checkout@v5

      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.AWS_ECR_PUSH_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - id: meta
        run: |
          VERSION="0.1.${{ github.run_number }}"
          TAG="${VERSION}-${GITHUB_SHA::7}"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "image=${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:$TAG" >> "$GITHUB_OUTPUT"

      - name: Check whether this tag already exists (re-runs)
        id: exists
        run: |
          if aws ecr describe-images --repository-name "$ECR_REPOSITORY" \
               --image-ids imageTag="${{ steps.meta.outputs.tag }}" > /dev/null 2>&1; then
            echo "found=true" >> "$GITHUB_OUTPUT"
          else
            echo "found=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Build
        if: steps.exists.outputs.found == 'false'
        run: |
          docker build --build-arg VERSION=${{ steps.meta.outputs.version }} \
            -t "${{ steps.meta.outputs.image }}" .

      - name: Scan (fail on critical, fixable vulnerabilities)
        if: steps.exists.outputs.found == 'false'
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:latest image --exit-code 1 --severity CRITICAL --ignore-unfixed \
            "${{ steps.meta.outputs.image }}"

      - name: Push
        if: steps.exists.outputs.found == 'false'
        run: docker push "${{ steps.meta.outputs.image }}"

      - run: echo "Image ${{ steps.meta.outputs.image }}" >> "$GITHUB_STEP_SUMMARY"

  deploy-dev:
    needs: build-push
    runs-on: ubuntu-latest
    environment:
      name: dev
      url: ${{ vars.APP_URL }}
    concurrency:
      group: deploy-dev
      cancel-in-progress: false
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Download latest task definition
        run: |
          aws ecs describe-task-definition --task-definition "$ECS_TASK_FAMILY" \
            --query taskDefinition > task-definition.json

      - id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: task-definition.json
          container-name: app
          image: ${{ needs.build-push.outputs.image }}

      - id: deploy
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          cluster: ${{ env.ECS_CLUSTER }}
          service: ${{ env.ECS_SERVICE }}
          wait-for-service-stability: true
          wait-for-minutes: 15

      - name: Verify our revision completed (not rolled back)
        run: |
          STATE=$(aws ecs describe-services --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \
            --query "services[0].deployments[?taskDefinition=='${{ steps.deploy.outputs.task-definition-arn }}'].rolloutState | [0]" \
            --output text)
          echo "Rollout state: $STATE"
          test "$STATE" = "COMPLETED"

      - name: Smoke test
        run: |
          curl --fail -sS --retry 10 --retry-delay 6 --retry-all-errors "${{ vars.APP_URL }}/health"
          curl --fail -sS "${{ vars.APP_URL }}/"
```

Commit and push:

```bash
git add .github infra/ci-github
git commit -m "ci: github actions pipeline with oidc"
git push
```

### 4.5 Checkpoints

1. **Actions tab**: the `app` workflow runs `test` -> `build-push` -> `deploy-dev`, all green, in roughly 6-10 minutes.
2. **ECR**: a new image tag like `0.1.7-3f43cd9`.
3. **ECS**: `aws ecs describe-services --cluster acme-dev-app --services app --query "services[0].taskDefinition"` shows a new revision (e.g. `acme-dev-app:2`).
4. **The app**: `curl $APP_URL/` returns the new version, e.g. `{"service":"acme-api","version":"0.1.7"}`.
5. **Prove the pipeline guards work**: open a PR that breaks a test (change `"healthy"` to `"ok"` in the test). Only `test` runs, and it fails. Do not merge; close the PR.
6. **Prove rollback works**: on a branch, change `/health` to return 500, merge it. The ECS circuit breaker should roll back and the "Verify" step fails, so the run is red, while `curl $APP_URL/` still returns the previous version. Revert the change.

Then run `terraform plan` in `infra/envs/dev`. **You should see** `No changes` - the service's `task_definition` is ignored, so the pipeline's revisions do not cause drift.

### 4.6 Likely errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `Could not load credentials from any providers` / `Credentials could not be loaded` | Job lacks `permissions: id-token: write` | Add it to the job (job-level `permissions` replaces workflow-level) |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | `sub` mismatch | Build job must run on `main` (sub `...:ref:refs/heads/main`); deploy job must use `environment: dev` (sub `...:environment:dev`); check `github_repo` spelling and case |
| `AccessDeniedException ... iam:PassRole` | Deploy role cannot pass the task roles | Check role names in `data.aws_iam_role` match the module's roles |
| `tag invalid: The image tag '...' already exists ... cannot be overwritten` | Immutable tags and a re-run | The "Check whether this tag already exists" step handles it; if you removed it, bump the run or tag |
| Deploy step times out | Tasks never become healthy | ECS service events and container logs; often the image fails at start-up |
| Verify step fails with `None` or `FAILED` | Circuit breaker rolled back | Look at stopped task reasons: `aws ecs list-tasks --cluster acme-dev-app --desired-status STOPPED`, then `describe-tasks` |
| Smoke test `Could not resolve host` | `APP_URL` variable empty | Set the `dev` environment variable `APP_URL` |
| Trivy fails on CRITICAL | Base image has a fixable critical CVE | Rebuild later with updated base image (`docker build --pull`), or temporarily `--severity CRITICAL --ignore-unfixed` with a reviewed `.trivyignore` |


---

## 5. Project C: the same pipeline in Azure DevOps

Goal: the same test -> build -> push -> deploy flow, but in Azure Pipelines with an AWS service connection, an environment with an approval, and PR validation through a branch policy.

```
 Azure Repos (main) --> Build stage: Test job, Image job (aws-dev connection)
                    --> DeployDev stage: deployment job, environment "dev" (approval check)
                                          scripts/deploy-ecs.sh via AWSShellScript@1
```

### 5.1 Organization, project and repository

1. Go to `https://dev.azure.com`, create an organization if you do not have one, and a project `acme`.
2. Push the code into Azure Repos (Repos -> Files shows the URL):

   ```bash
   git remote add azdo https://dev.azure.com/YOUR_ORG/acme/_git/acme
   git push azdo main
   ```

3. **Parallel jobs**: brand-new organizations may have **no free Microsoft-hosted parallelism** until you request it. If your first run fails with `No hosted parallelism has been purchased or granted`, submit the free-grant request form linked in that error message (it usually takes a few business days), or register a self-hosted agent on your machine in the meantime (Project settings -> Agent pools -> Default -> New agent).

### 5.2 Install the AWS Toolkit

Organization settings -> Extensions -> Browse marketplace -> search **"AWS Toolkit for Azure DevOps"** -> Get it free -> install into your organization.

### 5.3 AWS side: identity for Azure DevOps

The most secure option is an **OIDC-federated service connection** (no stored keys), which newer versions of the AWS Toolkit support: you register your Azure DevOps organization's token issuer as an IAM OIDC identity provider and create a role that trusts the service connection's subject. Follow the AWS Toolkit documentation for the exact issuer, audience and subject values, because they are specific to your organization and connection.

This project uses the widely supported fallback, designed to limit damage if the key ever leaks: an IAM user that can do **nothing except assume one role**, and the role holds the real permissions.

`infra/ci-azdo/main.tf`:

```hcl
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
    key          = "ci-azdo/terraform.tfstate"
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "eu-west-2"
}

data "aws_caller_identity" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  region     = "eu-west-2"
}

resource "aws_iam_user" "azdo" {
  name = "azdo-deployer"
}

data "aws_iam_policy_document" "user_can_only_assume" {
  statement {
    actions   = ["sts:AssumeRole"]
    resources = [aws_iam_role.azdo_deploy_dev.arn]
  }
}

resource "aws_iam_user_policy" "azdo" {
  name   = "assume-deploy-role-only"
  user   = aws_iam_user.azdo.name
  policy = data.aws_iam_policy_document.user_can_only_assume.json
}

data "aws_iam_policy_document" "trust_azdo_user" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "AWS"
      identifiers = [aws_iam_user.azdo.arn]
    }
  }
}

resource "aws_iam_role" "azdo_deploy_dev" {
  name                 = "azdo-deploy-dev"
  assume_role_policy   = data.aws_iam_policy_document.trust_azdo_user.json
  max_session_duration = 3600
}

data "aws_iam_role" "dev_execution" {
  name = "acme-dev-app-execution"
}

data "aws_iam_role" "dev_task" {
  name = "acme-dev-app-task"
}

data "aws_iam_policy_document" "deploy" {
  statement {
    actions   = ["ecr:GetAuthorizationToken", "ecs:DescribeTaskDefinition", "ecs:RegisterTaskDefinition", "sts:GetCallerIdentity"]
    resources = ["*"]
  }
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability", "ecr:BatchGetImage", "ecr:CompleteLayerUpload",
      "ecr:DescribeImages", "ecr:GetDownloadUrlForLayer", "ecr:InitiateLayerUpload",
      "ecr:PutImage", "ecr:UploadLayerPart"
    ]
    resources = ["arn:aws:ecr:${local.region}:${local.account_id}:repository/acme-app"]
  }
  statement {
    actions   = ["ecs:UpdateService", "ecs:DescribeServices"]
    resources = ["arn:aws:ecs:${local.region}:${local.account_id}:service/acme-dev-app/app"]
  }
  statement {
    actions   = ["iam:PassRole"]
    resources = [data.aws_iam_role.dev_execution.arn, data.aws_iam_role.dev_task.arn]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "deploy" {
  name   = "deploy-dev"
  role   = aws_iam_role.azdo_deploy_dev.id
  policy = data.aws_iam_policy_document.deploy.json
}

output "role_arn" {
  value = aws_iam_role.azdo_deploy_dev.arn
}
```

```bash
cd infra/ci-azdo
terraform init && terraform apply

# Create the access key OUTSIDE Terraform, so the secret never lands in state
aws iam create-access-key --user-name azdo-deployer
```

**What you should see:** a JSON with `AccessKeyId` and `SecretAccessKey`. Copy both into the service connection in the next step and do not save them anywhere else. Plan to rotate the key regularly (create a new one, update the connection, delete the old one).

### 5.4 Service connection, environment and approval

1. **Project settings -> Service connections -> New service connection -> AWS**:
   - Access Key ID / Secret Access Key: from the previous step.
   - Role to Assume: the `role_arn` output (`arn:aws:iam::123456789012:role/azdo-deploy-dev`).
   - Role Session Name: `azdo`.
   - Service connection name: **`aws-dev`**.
   - Leave "Grant access permission to all pipelines" **unchecked**; you will authorise the one pipeline on first run.
2. **Pipelines -> Environments -> New environment**: name **`dev`**, resource: None.
3. Open the `dev` environment -> `...` -> **Approvals and checks** -> **Approvals** -> add yourself. (In real projects you would put approvals on prod only; here it lets you practise the flow.) Optionally add **Exclusive lock**.

### 5.5 The deploy script

`scripts/deploy-ecs.sh`:

```bash
#!/usr/bin/env bash
# Usage: deploy-ecs.sh <cluster> <service> <task-family> <image> [container-name]
set -euo pipefail

CLUSTER="$1"; SERVICE="$2"; FAMILY="$3"; IMAGE="$4"; CONTAINER="${5:-app}"
echo "Deploying $IMAGE to $CLUSTER/$SERVICE"

aws ecs describe-task-definition --task-definition "$FAMILY" --query taskDefinition > current.json

jq --arg IMG "$IMAGE" --arg C "$CONTAINER" '
  .containerDefinitions |= map(if .name == $C then .image = $IMG else . end)
  | del(.taskDefinitionArn, .revision, .status, .requiresAttributes,
        .compatibilities, .registeredAt, .registeredBy, .deregisteredAt)
' current.json > new.json

NEW_ARN=$(aws ecs register-task-definition --cli-input-json file://new.json \
  --query taskDefinition.taskDefinitionArn --output text)
echo "Registered $NEW_ARN"

aws ecs update-service --cluster "$CLUSTER" --service "$SERVICE" --task-definition "$NEW_ARN" > /dev/null
aws ecs wait services-stable --cluster "$CLUSTER" --services "$SERVICE"

STATE=$(aws ecs describe-services --cluster "$CLUSTER" --services "$SERVICE" \
  --query "services[0].deployments[?taskDefinition=='$NEW_ARN'].rolloutState | [0]" --output text)
echo "Rollout state: $STATE"
if [ "$STATE" != "COMPLETED" ]; then
  echo "##vso[task.logissue type=error]Deployment did not complete (state: $STATE)"
  exit 1
fi
```

Mark it executable in Git (important when committing from Windows):

```bash
git add scripts/deploy-ecs.sh
git update-index --chmod=+x scripts/deploy-ecs.sh
```

### 5.6 The pipeline

`azure-pipelines.yml`:

```yaml
name: 0.2.$(Rev:r)

trigger:
  branches:
    include: [main]
  paths:
    exclude: ['infra/*', '*.md']

variables:
  awsRegion: eu-west-2
  ecrRepository: acme-app
  ecsCluster: acme-dev-app
  ecsService: app
  ecsTaskFamily: acme-dev-app
  isMain: $[eq(variables['Build.SourceBranch'], 'refs/heads/main')]

stages:
  - stage: Build
    jobs:
      - job: Test
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: UseDotNet@2
            inputs:
              packageType: sdk
              version: 10.0.x
          - script: dotnet restore
            displayName: Restore
          - script: dotnet build --no-restore -c Release
            displayName: Build
          - task: DotNetCoreCLI@2
            displayName: Test
            inputs:
              command: test
              projects: 'tests/**/*.csproj'
              arguments: '--no-build -c Release'
              publishTestResults: true

      - job: Image
        dependsOn: Test
        condition: and(succeeded(), eq(variables.isMain, true))
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: AWSShellScript@1
            name: image
            displayName: Build, scan, push
            inputs:
              awsCredentials: aws-dev
              regionName: $(awsRegion)
              scriptType: inline
              inlineScript: |
                set -euo pipefail
                ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
                REGISTRY="$ACCOUNT.dkr.ecr.$(awsRegion).amazonaws.com"
                TAG="$(Build.BuildNumber)-${BUILD_SOURCEVERSION:0:7}"
                IMAGE="$REGISTRY/$(ecrRepository):$TAG"

                aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

                if aws ecr describe-images --repository-name $(ecrRepository) --image-ids imageTag="$TAG" > /dev/null 2>&1; then
                  echo "Tag $TAG already exists, skipping build"
                else
                  docker build --build-arg VERSION=$(Build.BuildNumber) -t "$IMAGE" .
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image --exit-code 1 --severity CRITICAL --ignore-unfixed "$IMAGE"
                  docker push "$IMAGE"
                fi
                echo "##vso[task.setvariable variable=uri;isOutput=true]$IMAGE"

  - stage: DeployDev
    dependsOn: Build
    condition: and(succeeded(), eq(variables.isMain, true))
    variables:
      imageUri: $[ stageDependencies.Build.Image.outputs['image.uri'] ]
      appUrl: ''        # set to your app_url output, e.g. http://acme-dev-123.eu-west-2.elb.amazonaws.com
    jobs:
      - deployment: Deploy
        environment: dev
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: AWSShellScript@1
                  displayName: Deploy to ECS
                  inputs:
                    awsCredentials: aws-dev
                    regionName: $(awsRegion)
                    scriptType: filePath
                    filePath: scripts/deploy-ecs.sh
                    arguments: $(ecsCluster) $(ecsService) $(ecsTaskFamily) $(imageUri)
                - script: |
                    curl --fail -sS --retry 10 --retry-delay 6 --retry-all-errors "$(appUrl)/health"
                    curl --fail -sS "$(appUrl)/"
                  displayName: Smoke test
```

Set `appUrl` to your real URL, commit and push:

```bash
git add azure-pipelines.yml scripts
git commit -m "ci: azure pipelines"
git push azdo main
```

### 5.7 Create and run the pipeline

1. **Pipelines -> New pipeline -> Azure Repos Git -> acme -> Existing Azure Pipelines YAML file -> `/azure-pipelines.yml` -> Run.**
2. The first run pauses with **"This pipeline needs permission to access 2 resources before this run can continue"** (the `aws-dev` service connection and the `dev` environment). Click **View -> Permit** for each.
3. At `DeployDev` the run waits for your **approval** (because of the check on `dev`). Click **Review -> Approve**.

### 5.8 PR validation with a branch policy

Repos -> Branches -> `main` -> `...` -> **Branch policies**:

- Require a minimum number of reviewers: 1 (allow requestors to approve their own changes while learning).
- **Build validation -> + -> Build pipeline: acme**, trigger automatic, policy requirement Required.

Now create a branch, change something, open a PR: the pipeline runs the Build stage's Test job (the Image job and DeployDev stage are skipped because `isMain` is false) and the PR cannot complete until it passes.

### 5.9 Checkpoints

1. Pipeline run summary: Build (Test, Image) and DeployDev green; the run name is like `0.2.3`.
2. ECR has a tag like `0.2.3-3f43cd9`.
3. `curl $APP_URL/` returns `"version":"0.2.3"`.
4. Environments -> `dev` -> Deployments shows the run and the commits it included.
5. The PR with a failing test is blocked by the branch policy.

### 5.10 Likely errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `No hosted parallelism has been purchased or granted` | New organization | Request the free grant (form in the error message) or use a self-hosted agent |
| `The pipeline is not valid ... service connection aws-dev could not be found` | Name mismatch or no permission | Check the exact name; authorise the pipeline on the connection's Security page |
| `Unable to assume role` / `AccessDenied ... sts:AssumeRole` | Role ARN typo, or user policy missing | Compare the connection's role ARN with the Terraform output |
| `Permission denied` running `deploy-ecs.sh` | File not executable in Git | `git update-index --chmod=+x`, or set `filePath` to a wrapper that calls `bash scripts/deploy-ecs.sh` |
| `imageUri` empty in DeployDev | Wrong output reference | Step `name: image`, job `Image`, stage `Build` -> `stageDependencies.Build.Image.outputs['image.uri']` |
| `aws ecs wait services-stable` fails with `Max attempts exceeded` | Deployment took more than ~10 minutes | Check service events; ECS may still be rolling out or rolling back |
| Smoke test fails with empty URL | `appUrl` not set | Set the variable (or move it into a variable group) |

---

## 6. Project D: Terraform pipeline: plan on PR, apply after approval

Goal: nobody runs `terraform apply` for dev from a laptop any more. A PR that touches `infra/` gets a plan posted as a comment; after merge, the pipeline plans again, waits for approval, and applies exactly that saved plan.

```
 PR touching infra/  --> checks (fmt, validate, tflint, checkov) --> plan --> PR comment
 merge to main       --> plan (saved, artifact) --> [approval: infra-dev] --> apply saved plan
```

### 6.1 Roles for Terraform (add to `infra/ci-github`)

`infra/ci-github/terraform-roles.tf`:

```hcl
# Plan role: read-only, usable from PRs and from main
data "aws_iam_policy_document" "trust_tf_plan" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:${var.github_repo}:pull_request",
        "repo:${var.github_repo}:ref:refs/heads/main"
      ]
    }
  }
}

resource "aws_iam_role" "tf_plan" {
  name               = "github-tf-plan"
  assume_role_policy = data.aws_iam_policy_document.trust_tf_plan.json
}

resource "aws_iam_role_policy_attachment" "tf_plan_readonly" {
  role       = aws_iam_role.tf_plan.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

# plan takes a lock: it must be able to create and delete the .tflock object
data "aws_iam_policy_document" "tf_plan_lock" {
  statement {
    actions   = ["s3:PutObject", "s3:DeleteObject"]
    resources = ["arn:aws:s3:::acme-tfstate-${local.account_id}-eu-west-2/*.tflock"]
  }
}

resource "aws_iam_role_policy" "tf_plan_lock" {
  name   = "state-lock"
  role   = aws_iam_role.tf_plan.id
  policy = data.aws_iam_policy_document.tf_plan_lock.json
}

# Apply role: only jobs that use the infra-dev environment (after approval)
data "aws_iam_policy_document" "trust_tf_apply_dev" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repo}:environment:infra-dev"]
    }
  }
}

resource "aws_iam_role" "tf_apply_dev" {
  name               = "github-tf-apply-dev"
  assume_role_policy = data.aws_iam_policy_document.trust_tf_apply_dev.json
}

# Learning shortcut: full admin. In a real account, scope this to the services the
# configuration manages and add a permissions boundary.
resource "aws_iam_role_policy_attachment" "tf_apply_dev_admin" {
  role       = aws_iam_role.tf_apply_dev.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

output "tf_plan_role_arn" {
  value = aws_iam_role.tf_plan.arn
}

output "tf_apply_dev_role_arn" {
  value = aws_iam_role.tf_apply_dev.arn
}
```

```bash
cd infra/ci-github
terraform apply -var="github_repo=YOUR_GITHUB_USER/acme-app"
```

### 6.2 GitHub settings

1. Repository variable `TF_PLAN_ROLE_ARN` = `tf_plan_role_arn` output.
2. New environment **`infra-dev`** with variable `TF_APPLY_ROLE_ARN` = `tf_apply_dev_role_arn` output, **Required reviewers**: you, and deployment branches: `main`.

Plan note: required reviewers on **private** repositories need GitHub Enterprise. If your learning repository is private on a Free/Pro/Team plan, either make it public (it contains no secrets: role ARNs and account IDs are identifiers, not credentials, though some people still prefer not to publish them), or do this project in Azure DevOps (section 6.5), where approvals are free.

### 6.3 Linter configuration

`infra/.tflint.hcl`:

```hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "aws" {
  enabled = true
  version = "0.40.0"   # check https://github.com/terraform-linters/tflint-ruleset-aws/releases for the latest
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
```

### 6.4 The workflow

`.github/workflows/terraform-dev.yml`:

```yaml
name: terraform-dev

on:
  pull_request:
    paths: ['infra/modules/**', 'infra/envs/dev/**']
  push:
    branches: [main]
    paths: ['infra/modules/**', 'infra/envs/dev/**']

permissions:
  contents: read
  id-token: write
  pull-requests: write

env:
  TF_IN_AUTOMATION: "true"
  TF_INPUT: "false"
  TF_VERSION: "~1.14.0"
  WORKDIR: infra/envs/dev

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - name: fmt
        run: terraform fmt -check -recursive infra
      - name: validate
        working-directory: ${{ env.WORKDIR }}
        run: |
          terraform init -backend=false
          terraform validate
      - uses: terraform-linters/setup-tflint@v4
      - name: tflint
        run: |
          tflint --init --config "$GITHUB_WORKSPACE/infra/.tflint.hcl"
          tflint --recursive --config "$GITHUB_WORKSPACE/infra/.tflint.hcl" --chdir infra
        env:
          GITHUB_TOKEN: ${{ github.token }}     # avoids rate limits when downloading plugins
      - name: checkov
        run: pipx run checkov -d infra --framework terraform --quiet --soft-fail
        # --soft-fail while learning: shows findings without failing; remove it later

  plan:
    needs: checks
    runs-on: ubuntu-latest
    outputs:
      has_changes: ${{ steps.plan.outputs.has_changes }}
    defaults:
      run:
        working-directory: ${{ env.WORKDIR }}
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_PLAN_ROLE_ARN }}
          aws-region: eu-west-2
      - run: terraform init
      - id: plan
        run: |
          set +e
          terraform plan -no-color -lock-timeout=5m -detailed-exitcode -out=tfplan > plan.txt
          code=$?
          set -e
          cat plan.txt
          if [ $code -eq 1 ]; then exit 1; fi
          echo "has_changes=$([ $code -eq 2 ] && echo true || echo false)" >> "$GITHUB_OUTPUT"
          {
            echo "### Terraform plan (dev)"
            echo '```'
            grep -E '^(Plan:|No changes|  # )' plan.txt || true
            echo '```'
            echo '<details><summary>Full plan</summary>'
            echo
            echo '```'
            head -c 60000 plan.txt
            echo '```'
            echo '</details>'
          } > summary.md
          cat summary.md >> "$GITHUB_STEP_SUMMARY"
      - name: Comment on PR
        if: github.event_name == 'pull_request'
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh pr comment ${{ github.event.pull_request.number }} --body-file summary.md
      - uses: actions/upload-artifact@v4
        if: github.event_name == 'push'
        with:
          name: tfplan-dev
          path: ${{ env.WORKDIR }}/tfplan
          retention-days: 3

  apply:
    needs: plan
    if: github.event_name == 'push' && needs.plan.outputs.has_changes == 'true'
    runs-on: ubuntu-latest
    environment: infra-dev
    concurrency:
      group: tf-dev
      cancel-in-progress: false
    defaults:
      run:
        working-directory: ${{ env.WORKDIR }}
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_APPLY_ROLE_ARN }}
          aws-region: eu-west-2
      - uses: actions/download-artifact@v4
        with:
          name: tfplan-dev
          path: ${{ env.WORKDIR }}
      - run: terraform init
      - run: terraform apply -lock-timeout=5m -auto-approve tfplan
```

### 6.5 Azure DevOps variant

Create two more AWS service connections, `aws-tf-plan` (role with read-only + lock permissions) and `aws-tf-apply-dev` (role with apply permissions), using the same "user that can only assume a role" pattern as project C, and an environment `infra-dev` with an approval check. Then `infra/azure-pipelines-terraform.yml`:

```yaml
trigger:
  branches:
    include: [main]
  paths:
    include: ['infra/modules/*', 'infra/envs/dev/*']

pool:
  vmImage: ubuntu-latest

variables:
  tfVersion: 1.14.0
  workDir: infra/envs/dev
  isMain: $[eq(variables['Build.SourceBranch'], 'refs/heads/main')]

stages:
  - stage: Plan
    jobs:
      - job: PlanJob
        steps:
          - bash: |
              curl -sSLo /tmp/tf.zip "https://releases.hashicorp.com/terraform/$(tfVersion)/terraform_$(tfVersion)_linux_amd64.zip"
              mkdir -p "$(Agent.ToolsDirectory)/tf" && unzip -o -q /tmp/tf.zip -d "$(Agent.ToolsDirectory)/tf"
              echo "##vso[task.prependpath]$(Agent.ToolsDirectory)/tf"
            displayName: Install Terraform
          - script: terraform fmt -check -recursive infra
            displayName: fmt
          - task: AWSShellScript@1
            name: plan
            displayName: plan
            inputs:
              awsCredentials: aws-tf-plan
              regionName: eu-west-2
              scriptType: inline
              inlineScript: |
                set -uo pipefail
                cd $(workDir)
                terraform init -input=false || exit 1
                terraform validate || exit 1
                terraform plan -input=false -no-color -lock-timeout=5m -detailed-exitcode -out=tfplan | tee plan.txt
                code=${PIPESTATUS[0]}
                [ $code -eq 1 ] && exit 1
                echo "##vso[task.setvariable variable=hasChanges;isOutput=true]$([ $code -eq 2 ] && echo true || echo false)"
                echo "##vso[task.uploadsummary]$(pwd)/plan.txt"
          - publish: $(workDir)/tfplan
            artifact: tfplan-dev
            condition: and(succeeded(), eq(variables.isMain, true))

  - stage: Apply
    dependsOn: Plan
    condition: and(succeeded(), eq(variables.isMain, true), eq(dependencies.Plan.outputs['PlanJob.plan.hasChanges'], 'true'))
    jobs:
      - deployment: ApplyJob
        environment: infra-dev
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - bash: |
                    curl -sSLo /tmp/tf.zip "https://releases.hashicorp.com/terraform/$(tfVersion)/terraform_$(tfVersion)_linux_amd64.zip"
                    mkdir -p "$(Agent.ToolsDirectory)/tf" && unzip -o -q /tmp/tf.zip -d "$(Agent.ToolsDirectory)/tf"
                    echo "##vso[task.prependpath]$(Agent.ToolsDirectory)/tf"
                  displayName: Install Terraform
                - task: AWSShellScript@1
                  displayName: apply
                  inputs:
                    awsCredentials: aws-tf-apply-dev
                    regionName: eu-west-2
                    scriptType: inline
                    inlineScript: |
                      set -euo pipefail
                      cd $(workDir)
                      cp "$(Pipeline.Workspace)/tfplan-dev/tfplan" .
                      terraform init -input=false
                      terraform apply -input=false -lock-timeout=5m -auto-approve tfplan
```

Add it as **Build validation** on `main` with a path filter `/infra/*`, so PRs touching infrastructure show the plan (in the run's summary tab) before they can be completed.

### 6.6 Checkpoints

1. On a branch, change `log_retention_days = 7` to `14` in `infra/envs/dev/main.tf`, push, open a PR.
2. **You should see** the `terraform-dev` workflow run `checks` and `plan`, and a PR comment:

   ```
   ### Terraform plan (dev)
     # module.app.aws_cloudwatch_log_group.app will be updated in-place
   Plan: 0 to add, 1 to change, 0 to destroy.
   ```

3. Merge. The workflow runs `plan` again on `main`, then `apply` shows **"Waiting for review"**. Open the run, read the plan in the summary, click **Review deployments -> infra-dev -> Approve and deploy**.
4. **You should see** `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` and the log group retention is now 14 days in the console.
5. Run `terraform plan` locally (read-only check): `No changes.`

From now on, treat the pipeline as the only way to apply `envs/dev`.

### 6.7 Likely errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `Error: Saved plan is stale` | State changed between plan and apply | Re-run the workflow; never "force" an old plan |
| `AccessDenied ... PutObject ... .tflock` in plan | Plan role cannot take the lock | Check the `state-lock` policy resource path matches your bucket |
| `Resource not accessible by integration` when commenting | Missing `pull-requests: write` | Add it to workflow `permissions` |
| Plan step reports success even with errors / exit code wrong | setup-terraform wrapper | `terraform_wrapper: false` in plan jobs |
| `Failed to install a provider` / checksum mismatch | Lock file lacks hashes for Linux | `terraform providers lock -platform=linux_amd64 -platform=windows_amd64` and commit `.terraform.lock.hcl` |
| `apply` job never starts | Waiting for reviewers, or branch not allowed | Approve; check `infra-dev` deployment branch rule |
| tflint `Failed to install plugin ... rate limit` | Anonymous GitHub API limit | Pass `GITHUB_TOKEN` as shown |


---

## 7. Project E: OpenTelemetry tracing, CloudWatch dashboard and alarms

Goal: traces from the app to AWS X-Ray through an ADOT Collector sidecar, JSON logs with trace IDs, a CloudWatch dashboard, and alarms that email you - all in code.

```
 ECS task
 +---------------------------------------------+
 | app container (.NET + OTel SDK)              |---- stdout JSON logs (TraceId) ---> CloudWatch Logs
 |    | OTLP gRPC localhost:4317                |
 | otel-collector container (ADOT)              |---- traces ---> X-Ray
 |                                              |---- metrics (EMF) ---> CloudWatch Metrics
 +---------------------------------------------+
 ALB / ECS / RDS metrics --> CloudWatch --> Alarms --> SNS --> email
                                       --> Dashboard
```

### 7.1 Instrument the app

```bash
dotnet add src/Acme.Api package OpenTelemetry.Extensions.Hosting
dotnet add src/Acme.Api package OpenTelemetry.Instrumentation.AspNetCore
dotnet add src/Acme.Api package OpenTelemetry.Instrumentation.Http
dotnet add src/Acme.Api package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

Replace `src/Acme.Api/Program.cs`:

```csharp
using System.Diagnostics;
using MySqlConnector;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
var version = Environment.GetEnvironmentVariable("APP_VERSION") ?? "dev";

// ---- Logs: one JSON object per line, with TraceId/SpanId in the scope ----
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o =>
{
    o.IncludeScopes = true;
    o.UseUtcTimestamp = true;
    o.TimestampFormat = "yyyy-MM-ddTHH:mm:ss.fffZ";
});
builder.Logging.Configure(o =>
    o.ActivityTrackingOptions = ActivityTrackingOptions.TraceId | ActivityTrackingOptions.SpanId);

// ---- Traces: only when a collector endpoint is configured ----
var otlpEndpoint = Environment.GetEnvironmentVariable("OTEL_EXPORTER_OTLP_ENDPOINT");
if (!string.IsNullOrEmpty(otlpEndpoint))
{
    builder.Services.AddOpenTelemetry()
        .ConfigureResource(r => r.AddService("acme-api", serviceVersion: version))
        .WithTracing(t => t
            .AddAspNetCoreInstrumentation(o =>
                o.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health"))  // ALB checks are noise
            .AddHttpClientInstrumentation()
            .AddSource("MySqlConnector")     // MySqlConnector emits its own spans
            .AddSource("Acme.Api")
            .AddOtlpExporter());
}

builder.Services.AddHttpClient("self", c => c.BaseAddress = new Uri("http://localhost:8080"));

var app = builder.Build();
var source = new ActivitySource("Acme.Api");

app.MapGet("/", () => Results.Ok(new { service = "acme-api", version }));
app.MapGet("/health", () => Results.Ok("healthy"));
app.MapGet("/api/time", () => Results.Ok(new { utc = DateTime.UtcNow, version }));

app.MapGet("/api/db", async (ILogger<Program> logger) =>
{
    var host = Environment.GetEnvironmentVariable("DB_HOST");
    if (string.IsNullOrEmpty(host))
        return Results.Problem("DB_HOST not configured", statusCode: 503);

    var cs = new MySqlConnectionStringBuilder
    {
        Server = host,
        Port = uint.Parse(Environment.GetEnvironmentVariable("DB_PORT") ?? "3306"),
        Database = Environment.GetEnvironmentVariable("DB_NAME"),
        UserID = Environment.GetEnvironmentVariable("DB_USER"),
        Password = Environment.GetEnvironmentVariable("DB_PASSWORD"),
        SslMode = MySqlSslMode.Required,
        ConnectionTimeout = 5
    }.ConnectionString;

    await using var conn = new MySqlConnection(cs);
    await conn.OpenAsync();
    await using var cmd = new MySqlCommand("SELECT VERSION()", conn);
    var dbVersion = await cmd.ExecuteScalarAsync();
    logger.LogInformation("Database check succeeded, version {DbVersion}", dbVersion);
    return Results.Ok(new { database = "reachable", dbVersion });
});

// A request that fans out: a manual span, an HTTP call to ourselves, and a DB call.
app.MapGet("/api/chain", async (IHttpClientFactory http, ILogger<Program> logger) =>
{
    using (var activity = source.StartActivity("PrepareReport"))
    {
        activity?.SetTag("report.kind", "demo");
        await Task.Delay(50);                          // pretend work
    }
    var client = http.CreateClient("self");
    var time = await client.GetStringAsync("/api/time");
    var db = await client.GetStringAsync("/api/db");
    logger.LogInformation("Chain finished");
    return Results.Ok(new { time, db });
});

app.MapGet("/api/boom", (ILogger<Program> logger) =>
{
    logger.LogError("Simulated failure requested");
    return Results.Problem("Simulated failure", statusCode: 500);
});

app.Run();

public partial class Program { }
```

Run `dotnet test` (the tests still pass: without `OTEL_EXPORTER_OTLP_ENDPOINT`, tracing is not configured). Do not push yet; first prepare the infrastructure.

### 7.2 Add the collector sidecar to the `ecs-service` module

In `infra/modules/ecs-service/variables.tf`, add:

```hcl
variable "otel_collector_enabled" {
  description = "Run an AWS Distro for OpenTelemetry collector sidecar and point the app at it"
  type        = bool
  default     = false
}

variable "otel_collector_image" {
  description = "ADOT collector image; pin a specific release tag in real projects"
  type        = string
  default     = "public.ecr.aws/aws-observability/aws-otel-collector:latest"
}
```

In `infra/modules/ecs-service/main.tf`, **replace** the whole `resource "aws_ecs_task_definition" "app"` block with:

```hcl
locals {
  otel_env = var.otel_collector_enabled ? {
    OTEL_EXPORTER_OTLP_ENDPOINT = "http://localhost:4317"
    OTEL_EXPORTER_OTLP_PROTOCOL = "grpc"
  } : {}

  app_container = {
    name      = "app"
    image     = var.container_image
    essential = true

    portMappings = [
      { containerPort = var.container_port, protocol = "tcp" }
    ]

    environment = [
      for k, v in merge(var.environment_variables, local.otel_env) : { name = k, value = v }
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

  otel_container = {
    name      = "otel-collector"
    image     = var.otel_collector_image
    essential = false # if the collector dies, the app keeps serving
    command   = ["--config=/etc/ecs/ecs-default-config.yaml"]

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.app.name
        awslogs-region        = var.aws_region
        awslogs-stream-prefix = "otel"
      }
    }
  }

  containers = concat([local.app_container], var.otel_collector_enabled ? [local.otel_container] : [])
}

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

  container_definitions = jsonencode(local.containers)
}

# The collector runs with the TASK role: it needs to write traces and EMF metrics.
resource "aws_iam_role_policy_attachment" "task_xray" {
  count      = var.otel_collector_enabled ? 1 : 0
  role       = aws_iam_role.task.name
  policy_arn = "arn:aws:iam::aws:policy/AWSXrayWriteOnlyAccess"
}

resource "aws_iam_role_policy_attachment" "task_cloudwatch" {
  count      = var.otel_collector_enabled ? 1 : 0
  role       = aws_iam_role.task.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}
```

The image's built-in `/etc/ecs/ecs-default-config.yaml` receives OTLP on ports 4317/4318, sends traces to X-Ray and metrics to CloudWatch using EMF, and also collects ECS task metrics.

### 7.3 Enable it in dev and add monitoring

In `infra/envs/dev/main.tf`, inside `module "app"`, add:

```hcl
  otel_collector_enabled = true
```

In `infra/envs/dev/terraform.tfvars`, give the task more room for two containers:

```hcl
app_cpu    = 512
app_memory = 1024
```

Add to `infra/envs/dev/variables.tf`:

```hcl
variable "alert_email" {
  description = "Email address that receives alarm notifications"
  type        = string
}
```

And to `terraform.tfvars`:

```hcl
alert_email = "you@example.com"
```

Create `infra/envs/dev/monitoring.tf`:

```hcl
locals {
  alb_dim = { LoadBalancer = module.alb.alb_arn_suffix }
  tg_dim  = { LoadBalancer = module.alb.alb_arn_suffix, TargetGroup = module.alb.target_group_arn_suffix }
  ecs_dim = { ClusterName = module.app.cluster_name, ServiceName = module.app.service_name }
  rds_dim = { DBInstanceIdentifier = local.name } # the rds module uses var.name as identifier
}

# ---------------- Notifications ----------------

resource "aws_sns_topic" "alerts" {
  name = "${local.name}-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email # AWS emails a confirmation link; click it
}

# ---------------- Alarms ----------------

resource "aws_cloudwatch_metric_alarm" "error_rate" {
  alarm_name          = "${local.name}-5xx-rate"
  alarm_description   = "More than 5% of requests return 5xx (dev threshold). Runbook: docs/runbooks/5xx.md"
  comparison_operator = "GreaterThanThreshold"
  threshold           = 5
  evaluation_periods  = 3
  datapoints_to_alarm = 2
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
  ok_actions          = [aws_sns_topic.alerts.arn]

  metric_query {
    id          = "rate"
    expression  = "IF(requests >= 10, 100 * errors / requests, 0)"
    label       = "5xx rate %"
    return_data = true
  }

  metric_query {
    id = "errors"
    metric {
      namespace   = "AWS/ApplicationELB"
      metric_name = "HTTPCode_Target_5XX_Count"
      period      = 60
      stat        = "Sum"
      dimensions  = local.alb_dim
    }
  }

  metric_query {
    id = "requests"
    metric {
      namespace   = "AWS/ApplicationELB"
      metric_name = "RequestCount"
      period      = 60
      stat        = "Sum"
      dimensions  = local.alb_dim
    }
  }
}

resource "aws_cloudwatch_metric_alarm" "latency_p95" {
  alarm_name          = "${local.name}-latency-p95"
  alarm_description   = "p95 target response time above 1 second"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "TargetResponseTime"
  dimensions          = local.alb_dim
  extended_statistic  = "p95"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 3
  threshold           = 1
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "unhealthy_hosts" {
  alarm_name          = "${local.name}-unhealthy-hosts"
  alarm_description   = "At least one target unhealthy for 3 minutes"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "UnHealthyHostCount"
  dimensions          = local.tg_dim
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 3
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "ecs_cpu" {
  alarm_name          = "${local.name}-ecs-cpu"
  alarm_description   = "Service CPU above 85% for 10 minutes"
  namespace           = "AWS/ECS"
  metric_name         = "CPUUtilization"
  dimensions          = local.ecs_dim
  statistic           = "Average"
  period              = 300
  evaluation_periods  = 2
  threshold           = 85
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "rds_storage" {
  alarm_name          = "${local.name}-rds-free-storage"
  alarm_description   = "Less than 2 GiB free on the database"
  namespace           = "AWS/RDS"
  metric_name         = "FreeStorageSpace"
  dimensions          = local.rds_dim
  statistic           = "Minimum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 2147483648
  comparison_operator = "LessThanThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

# ---------------- Dashboard ----------------

resource "aws_cloudwatch_dashboard" "app" {
  dashboard_name = "${local.name}-app"

  dashboard_body = jsonencode({
    widgets = [
      {
        type = "metric", x = 0, y = 0, width = 8, height = 6
        properties = {
          title  = "Requests per minute"
          region = var.region
          stat   = "Sum"
          period = 60
          metrics = [
            ["AWS/ApplicationELB", "RequestCount", "LoadBalancer", module.alb.alb_arn_suffix]
          ]
        }
      },
      {
        type = "metric", x = 8, y = 0, width = 8, height = 6
        properties = {
          title  = "5xx rate %"
          region = var.region
          period = 60
          metrics = [
            [{ expression = "IF(m2 > 0, 100 * m1 / m2, 0)", label = "5xx %", id = "e1" }],
            ["AWS/ApplicationELB", "HTTPCode_Target_5XX_Count", "LoadBalancer", module.alb.alb_arn_suffix, { id = "m1", stat = "Sum", visible = false }],
            ["AWS/ApplicationELB", "RequestCount", "LoadBalancer", module.alb.alb_arn_suffix, { id = "m2", stat = "Sum", visible = false }]
          ]
        }
      },
      {
        type = "metric", x = 16, y = 0, width = 8, height = 6
        properties = {
          title  = "Latency (seconds)"
          region = var.region
          period = 60
          metrics = [
            ["AWS/ApplicationELB", "TargetResponseTime", "LoadBalancer", module.alb.alb_arn_suffix, { stat = "p50", label = "p50" }],
            ["AWS/ApplicationELB", "TargetResponseTime", "LoadBalancer", module.alb.alb_arn_suffix, { stat = "p95", label = "p95" }],
            ["AWS/ApplicationELB", "TargetResponseTime", "LoadBalancer", module.alb.alb_arn_suffix, { stat = "p99", label = "p99" }]
          ]
        }
      },
      {
        type = "metric", x = 0, y = 6, width = 8, height = 6
        properties = {
          title  = "ECS CPU and memory %"
          region = var.region
          stat   = "Average"
          period = 60
          metrics = [
            ["AWS/ECS", "CPUUtilization", "ClusterName", module.app.cluster_name, "ServiceName", module.app.service_name],
            ["AWS/ECS", "MemoryUtilization", "ClusterName", module.app.cluster_name, "ServiceName", module.app.service_name]
          ]
        }
      },
      {
        type = "metric", x = 8, y = 6, width = 8, height = 6
        properties = {
          title  = "Healthy / unhealthy targets"
          region = var.region
          stat   = "Maximum"
          period = 60
          metrics = [
            ["AWS/ApplicationELB", "HealthyHostCount", "TargetGroup", module.alb.target_group_arn_suffix, "LoadBalancer", module.alb.alb_arn_suffix],
            ["AWS/ApplicationELB", "UnHealthyHostCount", "TargetGroup", module.alb.target_group_arn_suffix, "LoadBalancer", module.alb.alb_arn_suffix]
          ]
        }
      },
      {
        type = "metric", x = 16, y = 6, width = 8, height = 6
        properties = {
          title  = "RDS CPU % and connections"
          region = var.region
          stat   = "Average"
          period = 60
          metrics = [
            ["AWS/RDS", "CPUUtilization", "DBInstanceIdentifier", local.name],
            ["AWS/RDS", "DatabaseConnections", "DBInstanceIdentifier", local.name, { yAxis = "right" }]
          ]
        }
      },
      {
        type = "alarm", x = 0, y = 12, width = 8, height = 6
        properties = {
          title = "Alarms"
          alarms = [
            aws_cloudwatch_metric_alarm.error_rate.arn,
            aws_cloudwatch_metric_alarm.latency_p95.arn,
            aws_cloudwatch_metric_alarm.unhealthy_hosts.arn,
            aws_cloudwatch_metric_alarm.ecs_cpu.arn,
            aws_cloudwatch_metric_alarm.rds_storage.arn
          ]
        }
      },
      {
        type = "log", x = 8, y = 12, width = 16, height = 6
        properties = {
          title  = "Recent errors (app logs)"
          region = var.region
          view   = "table"
          query  = "SOURCE '${module.app.log_group_name}' | fields @timestamp, LogLevel, Message, Scopes.0.TraceId | filter LogLevel = 'Error' | sort @timestamp desc | limit 20"
        }
      }
    ]
  })
}

output "dashboard_url" {
  value = "https://${var.region}.console.aws.amazon.com/cloudwatch/home?region=${var.region}#dashboards/dashboard/${aws_cloudwatch_dashboard.app.dashboard_name}"
}
```

### 7.4 Roll it out

Infrastructure first (through the Project D pipeline, or locally if you skipped D):

```bash
git checkout -b feat/observability
git add infra src
git commit -m "feat: opentelemetry tracing, dashboard and alarms"
git push -u origin feat/observability
# open a PR, read the plan comment, merge, approve the apply
```

**What you should see in the plan:** roughly `Plan: 11 to add, 0 to change, 1 to destroy` - the SNS topic and subscription, 5 alarms, the dashboard and 2 policy attachments are new, and the task definition is shown as **replaced** (`-/+`), because container definitions cannot be changed in place. A task definition "replacement" registers a new revision and deregisters Terraform's old one; the revision the service is actually running (registered by the pipeline) is untouched, so this is harmless. The ECS service itself is not changed, because `task_definition` is ignored.

Confirm the SNS subscription from the email AWS sends you.

Then the app: merging the PR also changed `src/`, so the `app` workflow (Project B) runs. Its deploy step downloads the **latest revision of the family** - the one Terraform just registered, with the sidecar and the bigger CPU/memory - swaps in the new image, and deploys. This is the hand-off between Terraform and the app pipeline working as designed.

### 7.5 Checkpoints

1. **Two containers running:**

   ```bash
   aws ecs describe-tasks --cluster acme-dev-app \
     --tasks $(aws ecs list-tasks --cluster acme-dev-app --service-name app --query "taskArns[0]" --output text) \
     --query "tasks[0].containers[].{name:name,status:lastStatus}"
   ```

   **You should see** `app` and `otel-collector`, both `RUNNING`.

2. **Generate traffic:**

   ```bash
   APP_URL=http://acme-dev-1234567890.eu-west-2.elb.amazonaws.com   # your app_url
   for i in $(seq 1 30); do curl -s -o /dev/null $APP_URL/api/chain; done
   ```

3. **Traces:** CloudWatch console -> **X-Ray traces** (or Application Signals) -> **Trace Map** shows `acme-api` with calls to itself and to the database; **Traces** lists `/api/chain` requests. Open one: the waterfall shows `GET /api/chain` -> `PrepareReport` (about 50 ms) -> `GET /api/time` -> `GET /api/db` -> MySQL spans. From the CLI:

   ```bash
   aws xray get-trace-summaries --start-time $(( $(date +%s) - 600 )) --end-time $(date +%s) \
     --query "TraceSummaries[].{id:Id,seconds:Duration,url:Http.HttpURL}" --output table
   ```

4. **Logs with trace IDs:** `aws logs tail /ecs/acme-dev-app --since 5m --filter-pattern "Chain finished"` shows JSON lines whose `Scopes` contain the same `TraceId` you see in X-Ray.

5. **Dashboard:** open the `dashboard_url` output. Request, latency and CPU graphs show your traffic.

6. **Fire an alarm:**

   ```bash
   for i in $(seq 1 180); do curl -s -o /dev/null $APP_URL/api/boom; sleep 1; done
   ```

   Within about 3-5 minutes **you should get an email** "ALARM: acme-dev-5xx-rate in EU (London)". The dashboard's alarm widget turns red and the log widget lists "Simulated failure requested" errors. A few minutes after you stop, an "OK" email arrives.

### 7.6 Likely errors and fixes

| Problem | Cause | Fix |
|---|---|---|
| No traces in X-Ray | App not exporting (env var missing) or collector lacks permissions | Check the task definition has `OTEL_EXPORTER_OTLP_ENDPOINT`; check `otel` log stream for `AccessDenied`; confirm the X-Ray policy is on the **task** role |
| Collector container keeps stopping | Not enough memory | Task memory 1024 MiB or more; check `otel` logs |
| Old revision still running after Terraform apply | Expected: the service ignores `task_definition` | Run the app pipeline (or `workflow_dispatch`) to deploy the latest revision |
| Alarm stays `INSUFFICIENT_DATA` | No traffic yet, or dimension values wrong | Generate traffic; compare the dimensions with the metric in the CloudWatch console |
| No email | Subscription not confirmed | Click the confirmation link; check spam |
| Log widget shows nothing | Field names differ | Run the query in Logs Insights and adjust (`LogLevel`, `Message`, `Scopes.0.TraceId` for the .NET JSON console format) |

---

## 8. Project F: your resume and how to talk about it

### 8.1 Resume bullets

Be honest about what was done at work and what was a personal project. Specific, measurable, outcome-first bullets work best. Examples you can adapt:

**Personal / learning project section:**

- Built a production-style AWS environment with **Terraform** modules (VPC with 3-tier subnets, ALB, **ECS Fargate**, RDS MySQL, ECR), remote state in **S3 with native locking**, and RDS-managed secrets so no passwords reach state.
- Implemented **GitHub Actions** and **Azure DevOps** pipelines that test a .NET 10 API, build and scan Docker images (Trivy), push immutable tags to ECR and deploy to ECS with rollout verification and smoke tests, using **OIDC/role-based access with no long-lived keys** in GitHub.
- Automated infrastructure changes with **plan-on-PR and approval-gated apply** of saved plans; added fmt/validate/TFLint/Checkov gates.
- Added **OpenTelemetry** tracing (ADOT sidecar -> X-Ray), structured JSON logs with trace IDs, a CloudWatch dashboard (RED + USE) and SNS-notified alarms, all managed in Terraform.

**Work experience (only what you actually did), for example:**

- Owned test, UAT and production releases for a .NET/React application running in Docker on AWS; introduced [pipeline approvals / immutable image promotion / release checklists], reducing release time from X to Y.
- Led the move of [N] manual deployment steps into Azure DevOps YAML pipelines with environment approvals and variable groups.

Keywords recruiters search for: Terraform, IaC, AWS (ECS, Fargate, ECR, RDS, VPC, IAM, CloudWatch, X-Ray), Docker, CI/CD, GitHub Actions, Azure DevOps, OIDC, OpenTelemetry, observability, SLOs.

### 8.2 Make the project visible

- A public GitHub repository (without secrets or state) with a `README.md` containing: an architecture diagram, what each folder is, how to deploy, how the pipelines work, screenshots of a pipeline run, a trace waterfall and the dashboard, and the teardown steps.
- A short write-up or LinkedIn post: "What I learned building ... (and the three errors that cost me the most time)".

### 8.3 How to talk about it (STAR)

*"Tell me about something you built with Terraform and CI/CD."*

- **Situation:** "My team's releases to UAT and production were partly manual and I wanted to understand the full path from code to AWS properly."
- **Task:** "I set myself the goal of building a production-like environment and pipeline end to end, with no long-lived credentials."
- **Action:** "I wrote Terraform modules for the network, load balancer, ECS service and RDS, with remote state in S3 and locking. The database password is generated by RDS into Secrets Manager and injected into the container, so it never appears in state. I built a GitHub Actions pipeline using OIDC: tests, a Trivy scan, an immutable image in ECR, and an ECS rolling deploy with the circuit breaker, plus a check that the new revision actually completed, because a rolled-back service also looks 'stable'. Infrastructure changes go through PRs with the plan posted as a comment and an approval before apply. Then I added OpenTelemetry tracing and CloudWatch alarms."
- **Result:** "A push to main reaches dev in about eight minutes; a broken release rolls back automatically; and I can find a slow request's trace from an alarm in a couple of minutes. I then applied [specific idea] at work."

Be ready for follow-ups (the interview questions guide has model answers):

- "Why did you put `ignore_changes` on the task definition?"
- "How does the OIDC trust policy stop another repository from using your role?"
- "What happens if two people apply Terraform at once?"
- "How would you add a prod environment?" (separate state and ideally account, prod tfvars, approval on the prod environment, multi-AZ RDS with deletion protection, HTTPS certificate, NAT per AZ)
- "How would you do zero-downtime schema changes?" (expand/contract, migration as a one-off ECS task)
- "What would you alert on, and what would you not?"

### 8.4 Draw the architecture

Practise drawing this on a whiteboard in two minutes, because interviewers often ask:

```
 Developer -> PR -> CI (test, scan, plan) -> merge -> CD (build image -> ECR -> deploy)
                                                                   |
 Internet -> ALB (public subnets) -> ECS Fargate tasks (private subnets) -> RDS (db subnets)
                                         | OTLP                     NAT -> ECR, AWS APIs
                                    ADOT sidecar -> X-Ray, CloudWatch -> Alarms -> SNS
 Terraform (state in S3 + lock) manages everything except the image version, which the pipeline deploys.
```

---

## 9. Teardown: stop paying

Destroy in reverse order of creation. The state bucket goes last, because every other configuration keeps its state in it.

### 9.1 The dev environment

```bash
cd infra/envs/dev
terraform destroy
```

**What you should see:** `Destroy complete! Resources: 5x destroyed.` (about 10 minutes, mostly RDS). This works because dev has `deletion_protection = false` and `skip_final_snapshot = true`.

If it fails with `DependencyViolation` on a security group or subnet, an ENI is still being released (Fargate or the ALB); wait two minutes and run `terraform destroy` again.

### 9.2 CI identities

```bash
# Azure DevOps user: delete the access key created outside Terraform first
aws iam list-access-keys --user-name azdo-deployer --query "AccessKeyMetadata[].AccessKeyId" --output text
aws iam delete-access-key --user-name azdo-deployer --access-key-id AKIA...

cd ../../ci-azdo && terraform destroy
cd ../ci-github && terraform destroy -var="github_repo=YOUR_GITHUB_USER/acme-app"
```

Also delete the `aws-dev` (and Terraform) service connections in Azure DevOps and the role ARN variables in GitHub, and disable the pipelines so a push does not fail noisily.

### 9.3 Shared ECR repository

```bash
cd ../shared && terraform destroy
```

`force_delete = true` lets it delete the repository with its images.

### 9.4 The state bucket

The bucket has `prevent_destroy` and contains versioned state objects. In `infra/bootstrap/main.tf`:

1. Remove the `lifecycle { prevent_destroy = true }` block.
2. Add `force_destroy = true` to `aws_s3_bucket.tfstate` (this deletes all objects and versions on destroy).

```bash
cd ../bootstrap
terraform apply      # records force_destroy
terraform destroy
```

### 9.5 Check for leftovers

```bash
aws ecs list-clusters
aws rds describe-db-instances --query "DBInstances[].DBInstanceIdentifier"
aws rds describe-db-snapshots --snapshot-type manual --query "DBSnapshots[].DBSnapshotIdentifier"
aws ec2 describe-nat-gateways --filter Name=state,Values=available --query "NatGateways[].NatGatewayId"
aws ec2 describe-addresses --query "Addresses[].PublicIp"
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName"
aws logs describe-log-groups --query "logGroups[].logGroupName"
```

**What you should see:** empty lists, apart from log groups created outside Terraform, for example `/aws/rds/instance/acme-dev/error`, `/aws/rds/instance/acme-dev/slowquery` and the collector's EMF group under `/aws/ecs/...`. Delete those with `aws logs delete-log-group --log-group-name <name>`. Inactive ECS task definition revisions cost nothing.

The next day, open **Cost Explorer** and confirm daily cost has dropped to (almost) zero. Keep the budget alert.

---

## Key takeaways

- **Bootstrap once**: a small configuration with local state creates the versioned, encrypted state bucket; everything else uses the S3 backend with `use_lockfile = true`.
- **Modules + thin environment roots** make a full VPC/ALB/ECS/RDS stack readable; RDS-managed passwords keep secrets out of state; security groups reference each other.
- **Terraform owns the infrastructure; the pipeline owns the image version.** `ignore_changes = [task_definition]` plus "deploy from the latest family revision" lets both work together without drift.
- **OIDC roles scoped by `sub`** (branch for build, environment for deploy) replace stored AWS keys in GitHub; in Azure DevOps use federated service connections where available, otherwise a user that can only assume a role.
- **Verify deployments properly**: "service stable" is not enough; check that your revision completed, then smoke test.
- **Infrastructure changes** go through PRs with the plan posted, then an approval, then apply of the saved plan.
- **Observability as code**: OpenTelemetry in the app, a collector sidecar, alarms and dashboards in Terraform, alarms that notify a topic, and a runbook link in every alarm.
- **Tear down** in reverse order and check for leftovers; NAT gateways and RDS are the usual surprise costs.

---

## Interview questions

**1. How did you store Terraform state and why?**
In a versioned, KMS-encrypted, private S3 bucket created by a small bootstrap configuration, with one key per configuration and S3 native locking (`use_lockfile`). Versioning allows recovery from a bad state write; locking prevents concurrent applies; separate keys limit blast radius.

**2. How does your ECS service get the database password?**
RDS generates it in Secrets Manager (`manage_master_user_password`). The task definition's `secrets` section references the secret ARN and JSON key; the execution role has `secretsmanager:GetSecretValue` on that ARN; ECS injects it as an environment variable when the container starts. The value is never in Terraform state or the pipeline.

**3. Why do private subnets need a NAT gateway in your design, and what are the alternatives?**
Tasks in private subnets need outbound access to pull images from ECR, read secrets and send logs. Alternatives: VPC interface endpoints for ECR, Secrets Manager, CloudWatch Logs plus an S3 gateway endpoint (no internet egress at all, cost per endpoint), or public subnets with public IPs (cheaper, less secure).

**4. Why `ignore_changes = [task_definition]` on the ECS service?**
Because the application pipeline registers new task definition revisions for each release. Without it, the next Terraform apply would switch the service back to Terraform's revision with an old image.

**5. How does the pipeline pick up infrastructure changes to the task definition, such as a new environment variable?**
The deploy step starts from the latest revision of the task definition family, which Terraform registered, and only replaces the image. So the next application deployment rolls out both the new image and Terraform's changes.

**6. How did you secure the GitHub-to-AWS connection?**
An IAM OIDC provider for GitHub and roles whose trust policies require `aud = sts.amazonaws.com` and an exact `sub`: the push role only for `ref:refs/heads/main`, the deploy role only for `environment:dev`, the Terraform apply role only for `environment:infra-dev` (which needs approval). Permissions are scoped to one ECR repository, one ECS service and `iam:PassRole` for the two task roles.

**7. Why did you add a step to verify the rollout state after `wait-for-service-stability`?**
If the new revision fails, the ECS circuit breaker rolls back to the previous revision, and the service then becomes stable again, so the waiter succeeds. Checking that the deployment for our task definition ARN is `COMPLETED` turns a silent rollback into a failed pipeline run.

**8. How does your Terraform pipeline guarantee that what was approved is what gets applied?**
The plan job saves the plan with `-out` and uploads it as an artifact; the apply job, gated by environment approval, downloads and applies that exact file. If state changed in between, Terraform refuses with "Saved plan is stale".

**9. Why does the plan role need S3 write permissions if it is read-only?**
Because `terraform plan` takes the state lock, which with S3 native locking means creating and deleting a `.tflock` object. It gets only put/delete on `*.tflock` keys, not on the state itself.

**10. How do traces get from your app to X-Ray?**
The .NET OpenTelemetry SDK with ASP.NET Core, HttpClient and MySqlConnector instrumentation exports spans over OTLP to `localhost:4317`, where the ADOT Collector sidecar runs. The collector's default ECS configuration exports traces to X-Ray using the task role, which has X-Ray write permissions.

**11. How would you find the logs for a slow request you saw in a trace?**
Copy the trace ID from X-Ray and filter the app's log group in Logs Insights on the trace ID field (`Scopes.0.TraceId` with the .NET JSON console format, or `traceId` with a custom formatter); every log line written during that request has it.

**12. Which alarms did you create and why those?**
5xx error rate (user-facing errors, using metric math and ignoring very low traffic), p95 latency (user-facing slowness), unhealthy targets (capacity and health), ECS CPU (saturation, as a warning), and RDS free storage (a classic outage cause). Each has a description with a runbook link and notifies an SNS topic.

**13. How would you add a production environment to this project?**
A separate state key and ideally a separate AWS account; prod tfvars with three AZs, one NAT per AZ, HTTPS with an ACM certificate, multi-AZ RDS with deletion protection and longer backups, bigger tasks and autoscaling; an `infra-prod` and `prod` environment with required reviewers; deploy roles scoped to prod; and alarms that page on-call rather than just email.

**14. What did you do to avoid AWS costs?**
A budget alert before starting, single NAT gateway and small instance sizes in dev, short log retention, ECR lifecycle rules, and a documented teardown in reverse order with a leftover check.

**15. What was the hardest problem you hit, and how did you solve it?**
Prepare a real answer. Typical honest examples: the OIDC `sub` mismatch between branch and environment claims; tasks failing to pull secrets because of a missing route to the NAT gateway; an ARM-built image failing with `exec format error` on X86 Fargate; or the "stable after rollback" false success. Explain how you diagnosed it (service events, stopped task reasons, CloudTrail) and what you changed.
