# 03 - Compute: EC2, ECS, EKS and Lambda

## What you will learn

- EC2 from the ground up: instance families and sizes, AMIs, user data, the metadata service, EBS volumes, and purchase options (On-Demand, Savings Plans, Reserved Instances, Spot).
- How Auto Scaling groups and launch templates keep the right number of healthy servers running.
- Amazon ECS: clusters, task definitions, services, Fargate vs EC2 capacity, networking, service discovery and deployments.
- Amazon EKS: what AWS manages for you, node groups, Karpenter and Auto Mode, Fargate, add-ons, IAM for pods (IRSA and Pod Identity), and the AWS Load Balancer Controller.
- AWS Lambda: the event model, cold starts, concurrency, layers, limits explained conceptually, and when serverless is a bad fit.
- App Runner, Elastic Beanstalk and other "just run my app" options.
- A decision guide: EC2 vs ECS vs EKS vs Lambda, with real reasons you can defend in an interview.

You have just finished Docker and Kubernetes guides. This file connects them to AWS: where your containers actually run, and who manages what.

## Table of contents

1. Compute options at a glance
2. EC2 basics: what an instance is
3. Instance families, sizes and Graviton
4. AMIs (Amazon Machine Images)
5. User data and the instance metadata service
6. Storage for EC2: EBS and instance store
7. EC2 purchase options
8. Placement groups and other EC2 details
9. Launch templates and Auto Scaling groups
10. Containers on AWS: ECR
11. Amazon ECS in depth
12. Amazon EKS in depth
13. AWS Lambda in depth
14. App Runner, Elastic Beanstalk, Lightsail, Batch
15. Decision guide: EC2 vs ECS vs EKS vs Lambda
16. Common mistakes and cost traps
17. Key takeaways
18. Interview questions with model answers

---

## 1. Compute options at a glance

| Service | What you manage | What AWS manages | Unit you deploy |
|---|---|---|---|
| **EC2** | OS, patches, runtime, scaling config, app | Hardware, hypervisor | Virtual machine |
| **ECS on EC2** | EC2 instances (or let ECS manage them), task definitions | Container orchestration control plane | Container (task) |
| **ECS on Fargate** | Task definitions | Servers, OS, orchestration | Container (task) |
| **EKS** | Kubernetes manifests, node capacity (unless Auto Mode/Fargate), add-ons | Kubernetes control plane (API server, etcd) | Pod |
| **Lambda** | Function code and config | Everything else, including scaling | Function |
| **App Runner / Elastic Beanstalk** | Code or image, a few settings | Most infrastructure | App |
| **AWS Batch** | Job definitions | Job scheduling and compute provisioning | Batch job |

**Analogy:**

- EC2 is **renting an empty apartment**: you furnish it and fix things.
- ECS/EKS on EC2 is **renting apartments and hiring a building manager** who decides which tenant goes where.
- Fargate is **a serviced apartment**: you bring your suitcase (container), everything else is handled.
- Lambda is **a hotel room by the minute**: it exists only while you use it.

## 2. EC2 basics: what an instance is

**Amazon EC2 (Elastic Compute Cloud)** gives you **virtual machines** called **instances**. You choose:

1. **AMI**: the disk image with the OS (Amazon Linux 2023, Ubuntu, Windows Server, and so on).
2. **Instance type**: CPU, memory, network and storage capacity (for example `m7g.large`).
3. **Network**: VPC, subnet (which picks the AZ), security groups, public IP or not.
4. **Storage**: root EBS volume size and type, extra volumes.
5. **IAM role** (instance profile): permissions for code on the instance.
6. **Key pair**: for SSH (or skip it and use Session Manager).
7. **User data**: a startup script.

Underneath, modern instances run on the **AWS Nitro System**: dedicated hardware cards for networking, storage and security, plus a very thin hypervisor. This is why EC2 performance is close to bare metal and why features like EBS encryption have no performance cost.

Instance lifecycle states: `pending` -> `running` -> `stopping` -> `stopped` (you pay for EBS storage, not compute) -> `terminated` (gone). **Hibernate** saves RAM to the EBS root volume for a fast resume.

Launch an instance with the CLI:

```bash
aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --subnet-id subnet-private-a \
  --security-group-ids sg-app \
  --iam-instance-profile Name=ssm-managed-instance \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=demo},{Key=env,Value=dev}]'
```

The `resolve:ssm:` trick pulls the latest Amazon Linux AMI ID from a public SSM parameter, so you never hard-code AMI IDs (they differ per Region).

Connect without SSH keys or open ports:

```bash
aws ssm start-session --target i-0123456789abcdef0
```

This uses **AWS Systems Manager Session Manager**: the instance's SSM agent connects outbound to SSM (through NAT or VPC endpoints for `ssm`, `ssmmessages`, `ec2messages`), the role needs `AmazonSSMManagedInstanceCore`, and every session can be logged. No bastion host, no port 22.

## 3. Instance families, sizes and Graviton

Instance type names follow a pattern: **`m7g.xlarge`**

- `m` = **family** (what it is optimised for)
- `7` = **generation** (higher is newer, usually better price/performance)
- `g` = **attributes** (`g` = AWS Graviton ARM processor, `a` = AMD, `i` = Intel, `d` = local NVMe disk, `n` = enhanced networking, `e` = extra memory or storage, `z` = high frequency)
- `xlarge` = **size** (`nano`, `micro`, `small`, `medium`, `large`, `xlarge`, `2xlarge` ... `48xlarge`, `metal`). Each size step roughly doubles vCPU and memory.

| Family | Optimised for | Examples of use |
|---|---|---|
| **T** (t3, t4g) | Burstable general purpose. Baseline CPU with **CPU credits** for bursts. | Dev/test, small web apps, low steady CPU. |
| **M** (m7g, m7i) | Balanced general purpose | Web/app servers, most microservices |
| **C** (c7g, c7i) | Compute-optimised (more CPU per GB) | CPU-heavy APIs, batch, encoding, file parsing |
| **R, X** (r7g, x2iedn) | Memory-optimised | Caches, in-memory analytics, large databases (SQL Server) |
| **I, D** | Storage-optimised, fast local NVMe | NoSQL databases, data warehouses on instances, Trino workers with spill |
| **P, G** (p5, g6) | GPU accelerated | ML training (P), inference and graphics (G) |
| **Inf, Trn** (inf2, trn2) | AWS ML chips (Inferentia for inference, Trainium for training) | Cheaper ML inference/training at scale |
| **Mac** | macOS on Apple hardware | iOS builds |

**Burstable (T) trap:** T instances earn CPU credits while idle and spend them when busy. If a T instance runs at high CPU constantly, it runs out of credits and is throttled to the baseline (standard mode) or charges extra (unlimited mode, the default for T3/T4g). For steady load, use M or C.

**Graviton** (AWS-designed ARM processors, `g` suffix) usually gives better price/performance and lower energy use. .NET 8+/10 and Node.js run very well on ARM64. You need **ARM64 container images** (`docker buildx build --platform linux/arm64` or multi-arch images). Check native dependencies (for example the Cloudera ODBC driver in your project is likely x86-64 only, which would block Graviton for that service). This is a great "cost optimisation I did" interview story when it applies.

**vCPU**: a virtual CPU. On most Intel/AMD instances, 1 vCPU = 1 hyperthread (half a physical core). On Graviton, 1 vCPU = 1 physical core.

## 4. AMIs (Amazon Machine Images)

An **AMI** is a template for an instance's root volume: OS, installed software, configuration, plus launch permissions and block device mapping.

- **AMIs are regional.** Copy an AMI to another Region to use it there (part of DR plans).
- Sources: AWS-provided (Amazon Linux, Windows), AWS Marketplace (vendor images, often with license fees), community AMIs (be careful), and your own.
- **Golden AMI** pattern: build a hardened image with agents and patches pre-installed, so instances start fast and consistently. Automate with **EC2 Image Builder** or Packer.
- AMIs are backed by **EBS snapshots** stored in S3 behind the scenes. Deregistering an AMI does not automatically delete its snapshots (a cost trap).

With containers you rarely build custom AMIs for apps anymore; you use the ECS-optimised or EKS-optimised AMIs (or Bottlerocket, a minimal container OS from AWS) and put the app in the container image.

## 5. User data and the instance metadata service

### User data

**User data** is a script (or cloud-init config) that runs **once at first boot** by default, as root. Used to install packages, fetch config, join a cluster.

```bash
#!/bin/bash
dnf update -y
dnf install -y nginx
systemctl enable --now nginx
echo "hello from $(hostname)" > /usr/share/nginx/html/index.html
```

Rules:

- Never put **secrets** in user data. Anyone with `ec2:DescribeInstanceAttribute` can read it. Fetch secrets at runtime from Secrets Manager using the instance role.
- Keep it short; for heavy setup, bake an AMI.
- Logs: `/var/log/cloud-init-output.log` on Linux.

### Instance Metadata Service (IMDS)

From inside an instance, `http://169.254.169.254/latest/meta-data/` returns information about the instance (ID, AZ, IPs) and the **temporary credentials of its IAM role**.

- **IMDSv1**: simple GET requests. Vulnerable to SSRF: if your app can be tricked into fetching a URL, an attacker can make it fetch credentials.
- **IMDSv2**: requires a session token obtained with a PUT request and a hop limit. **Always require IMDSv2** (`HttpTokens=required`). New instance types and AMIs default to it; enforce with a declarative policy or SCP.

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone
```

For containers on EC2 hosts, set the hop limit to 1 so containers cannot read the **host's** role credentials (each task/pod should use its own role).

## 6. Storage for EC2: EBS and instance store

### EBS (Elastic Block Store)

An **EBS volume** is a network-attached virtual disk.

- **Zonal**: a volume lives in one AZ and attaches to instances in that AZ. To move it, snapshot and restore in another AZ.
- Persists independently of the instance (unless "delete on termination" is set, which is the default for root volumes).
- Usually attached to one instance at a time (**Multi-Attach** exists for io1/io2 with cluster-aware file systems only).
- **Snapshots** are incremental backups stored in S3 (regional). You can copy snapshots across Regions and accounts. Automate with **Amazon Data Lifecycle Manager** or **AWS Backup**.
- **Encryption** with KMS: transparent, no performance cost on Nitro. Turn on **EBS encryption by default** per Region.

Volume types:

| Type | Kind | Use |
|---|---|---|
| **gp3** | General purpose SSD; IOPS and throughput set independently of size | Default for almost everything |
| gp2 | Older general purpose SSD; IOPS grows with size | Legacy; migrate to gp3 (usually cheaper) |
| **io2 Block Express** | Provisioned IOPS SSD, highest durability and performance | Critical databases needing very high, consistent IOPS |
| st1 | Throughput-optimised HDD | Big sequential reads: logs, data processing |
| sc1 | Cold HDD | Rarely accessed data, lowest cost |

**IOPS** = input/output operations per second (small random reads/writes, important for databases). **Throughput** = MB/s (important for big sequential reads).

### Instance store

Some instance types (`d` suffix, I family) have **instance store**: physical NVMe disks on the host. Extremely fast, **but data is lost** when the instance stops, terminates or the hardware fails. Use for caches, scratch space, temporary spill data, or replicated databases that tolerate node loss.

(EFS and FSx, shared file systems, are covered in File 04.)

## 7. EC2 purchase options

The same instance can cost very different amounts depending on how you buy it. Understand the model; check the pricing pages for numbers.

| Option | How it works | Discount vs On-Demand | Best for |
|---|---|---|---|
| **On-Demand** | Pay per second (Linux) or hour, no commitment | None (baseline) | Unpredictable, short-term, new workloads |
| **Savings Plans** | Commit to a **$ per hour** of usage for 1 or 3 years | Large | Steady baseline usage |
| **Reserved Instances (RIs)** | Commit to a specific instance type/Region for 1 or 3 years | Large | Older approach; still used for RDS, ElastiCache, OpenSearch, Redshift |
| **Spot Instances** | Use spare capacity; AWS can reclaim with a **2-minute warning** | Largest | Fault-tolerant, stateless, flexible work |
| **Dedicated Hosts** | A whole physical server for you | Varies | Bring-your-own-license (per-socket/per-core licensing, for example some SQL Server/Windows licenses), compliance |
| **Dedicated Instances** | Your instances on hardware not shared with other customers | Premium | Compliance needing single-tenant hardware |
| **Capacity Reservations** | Reserve capacity in an AZ, pay On-Demand rate whether used or not | None (combine with Savings Plans for discount) | Guarantee capacity for critical events or DR |

### Savings Plans in detail

- **Compute Savings Plans**: most flexible. Apply to EC2 of any family, size, Region, OS, and also **Fargate and Lambda**. Moderate-to-large discount.
- **EC2 Instance Savings Plans**: committed to one instance family in one Region (any size, OS, AZ). Larger discount, less flexible.
- **Database Savings Plans**: a newer type covering managed database usage across several database services; check availability and terms.
- Payment: all upfront, partial upfront or no upfront (more upfront = bigger discount).
- You commit to spend, for example, "10 USD per hour of compute". Usage up to that is discounted; above is On-Demand.

**How to size a commitment:** look at your **minimum steady usage** over recent months in Cost Explorer (which also gives Savings Plans recommendations). Commit to cover that baseline, not the peak. Peaks stay On-Demand or Spot.

### Spot in detail

- Spot prices change slowly based on supply and demand; you pay the current Spot price.
- AWS can **interrupt** instances when it needs capacity back, with a **two-minute notice** (via instance metadata and EventBridge). There is also a **rebalance recommendation** signal that can come earlier.
- Best practices: be **flexible** across many instance types and AZs, use the **price-capacity-optimized** allocation strategy, handle interruption gracefully (checkpoint work, drain containers), and keep stateless.
- Great for: CI runners, batch jobs, data processing, stateless containers in ECS/EKS (mixed with On-Demand for a baseline), dev environments.
- Bad for: single-instance databases, long jobs that cannot checkpoint.

**Typical production mix:** a Savings Plan covering the always-on baseline, On-Demand for normal peaks, Spot for burst and batch.

## 8. Placement groups and other EC2 details

**Placement groups** control how instances are placed on hardware:

- **Cluster**: packed close together in one AZ for low latency, high throughput (HPC, tightly coupled jobs). Risk: correlated failure.
- **Spread**: each instance on distinct hardware (limited number per AZ). For a few critical instances that must not fail together.
- **Partition**: groups of instances on separate racks (partitions). For large distributed systems like Kafka, Cassandra, HDFS that are rack-aware.

Other useful details:

- **Elastic IP**: a static public IPv4 you can move between instances. Charged per hour like all public IPv4.
- **ENI (Elastic Network Interface)**: a virtual network card. Has private IPs, security groups, MAC address. Can be moved between instances.
- **Enhanced networking (ENA)** and **EFA (Elastic Fabric Adapter)** for HPC/ML with very low latency.
- **Status checks**: system status (AWS hardware/network) and instance status (your OS). A CloudWatch alarm can **auto-recover** an instance on system check failure.
- **Stop protection / termination protection** for important single instances.
- **EC2 Instance Connect** for browser-based SSH with short-lived keys, and **EC2 Instance Connect Endpoint** to reach private instances without a bastion.

## 9. Launch templates and Auto Scaling groups

### Launch templates

A **launch template** saves all launch settings (AMI, instance type, security groups, IAM instance profile, user data, metadata options, tags, EBS settings). It is **versioned**. Auto Scaling groups, Spot Fleet, EC2 Fleet and EKS node groups use launch templates. (Old **launch configurations** are deprecated; use templates.)

### Auto Scaling groups (ASGs)

An **Auto Scaling group** keeps a fleet of EC2 instances at the right size and healthy.

**Analogy:** a restaurant manager who always keeps at least 2 waiters on shift, calls in more when the restaurant fills up, sends some home when it is quiet, and replaces anyone who gets sick.

Settings:

- **Minimum, desired, maximum** capacity.
- **Subnets in multiple AZs**: the ASG balances instances across AZs.
- **Health checks**: EC2 status checks and, importantly, **ELB health checks** (so an instance whose app is broken gets replaced, not just one whose hardware is broken).
- **Mixed instances policy**: several instance types, On-Demand base plus Spot percentage.
- **Instance refresh**: rolling replacement when you change the launch template (new AMI).
- **Lifecycle hooks**: pause instances in `Pending:Wait` or `Terminating:Wait` to run setup or drain work (for example finish processing a file before termination).
- **Warm pools**: pre-initialised stopped instances for faster scale-out when boot is slow.

### Scaling policies

| Policy | How it works | Example |
|---|---|---|
| **Target tracking** | Keep a metric at a target, like a thermostat | Keep average CPU at 50%, or ALB requests per target at 1000 |
| **Step scaling** | Add/remove amounts based on alarm breach size | +2 instances if CPU > 70%, +4 if > 90% |
| **Simple scaling** | One adjustment per alarm, then cooldown | Legacy; prefer target tracking |
| **Scheduled** | Change capacity at set times | Scale up before 9:00 when banks upload files |
| **Predictive** | ML forecasts daily/weekly patterns and scales ahead | Regular daily traffic cycles |

Target tracking is the default answer. Choose a metric that reflects load: CPU for CPU-bound apps, **requests per target** for web apps, or **queue backlog per instance** (SQS messages / instances) for workers.

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name api-asg \
  --policy-name cpu50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 50.0
  }'
```

```
              Route 53 -> ALB (3 AZs)
                     |
        +------------+------------+
        v            v            v
   [EC2 AZ a]   [EC2 AZ b]   [EC2 AZ c]   <- Auto Scaling group (min 3, max 12)
                                             launch template v7, target tracking CPU 50%
```

## 10. Containers on AWS: ECR

**Amazon ECR (Elastic Container Registry)** is AWS's private Docker/OCI image registry.

- Repositories are regional; images are stored in S3 behind the scenes.
- IAM controls push/pull; repository policies allow cross-account access.
- **Image scanning**: basic scanning, or enhanced scanning through **Amazon Inspector** (continuous CVE scanning of OS and language packages).
- **Tag immutability**: prevent overwriting tags like `v1.4.2` (strongly recommended; with mutable tags, `latest` can change under you).
- **Lifecycle policies**: delete untagged images and keep only the last N images to control storage cost.
- **Pull through cache**: cache images from Docker Hub, GitHub Container Registry, Quay and others in ECR, avoiding Docker Hub rate limits and NAT traffic to the internet.
- **Replication** across Regions and accounts (for DR).

Push an image:

```bash
aws ecr create-repository --repository-name sbfe/api --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true

aws ecr get-login-password --region eu-west-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-west-1.amazonaws.com

docker build -t sbfe/api:1.4.2 .
docker tag sbfe/api:1.4.2 123456789012.dkr.ecr.eu-west-1.amazonaws.com/sbfe/api:1.4.2
docker push 123456789012.dkr.ecr.eu-west-1.amazonaws.com/sbfe/api:1.4.2
```

Deploy by **immutable tag or digest** (`@sha256:...`), never by `latest`, so you know exactly what runs and rollbacks are predictable.


## 11. Amazon ECS in depth

### What ECS is

**Amazon ECS (Elastic Container Service)** is AWS's own container orchestrator. It decides where containers run, restarts them when they fail, connects them to load balancers and scales them. It is simpler than Kubernetes: fewer concepts, deep AWS integration, **no control plane charge** (you pay only for the compute and other resources).

If you know Kubernetes, map the concepts:

| Kubernetes | ECS |
|---|---|
| Cluster | Cluster |
| Pod spec | **Task definition** |
| Pod | **Task** |
| Deployment + ReplicaSet | **Service** |
| Node | Container instance (EC2) or Fargate (no node) |
| Service (ClusterIP) + DNS | **Service Connect** / Cloud Map service discovery |
| Ingress / LoadBalancer Service | ALB/NLB target group attached to service |
| ServiceAccount + IRSA | **Task role** |
| ConfigMap / Secret | Environment variables, `secrets` from Secrets Manager / SSM Parameter Store |
| HPA | **Service Auto Scaling** (Application Auto Scaling) |
| CronJob | **Scheduled tasks** (EventBridge Scheduler runs a task) |

### Task definitions

A **task definition** is a JSON blueprint for one or more containers that run together:

```json
{
  "family": "sbfe-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/sbfe-api-task-role",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "123456789012.dkr.ecr.eu-west-1.amazonaws.com/sbfe/api:1.4.2",
      "essential": true,
      "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
      "environment": [
        { "name": "ASPNETCORE_ENVIRONMENT", "value": "Production" },
        { "name": "ASPNETCORE_URLS", "value": "http://+:8080" }
      ],
      "secrets": [
        { "name": "ConnectionStrings__Default",
          "valueFrom": "arn:aws:secretsmanager:eu-west-1:123456789012:secret:prod/sbfe/db-AbCdEf" }
      ],
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"],
        "interval": 30, "timeout": 5, "retries": 3, "startPeriod": 30
      },
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/sbfe-api",
          "awslogs-region": "eu-west-1",
          "awslogs-stream-prefix": "api"
        }
      }
    }
  ]
}
```

Key points:

- `cpu` and `memory` at task level (for Fargate, only certain combinations are valid). CPU units: 1024 = 1 vCPU.
- **`networkMode: awsvpc`** gives each task its **own ENI and private IP** in your subnet, with its own security group. Required for Fargate and recommended everywhere. ALB target groups must use `target-type ip`.
- **Two roles**: `executionRoleArn` (ECS agent: pull from ECR, fetch `secrets`, write logs) vs `taskRoleArn` (your app code: S3, SQS and so on).
- **`secrets`** injects values from Secrets Manager or SSM Parameter Store as environment variables at task start. The value is fetched at start, so after rotating a secret you must start new tasks (or have the app read Secrets Manager directly with caching).
- Note the `__` in `ConnectionStrings__Default`: ASP.NET Core maps double underscore to the `:` configuration separator, so it overrides `ConnectionStrings:Default` from appsettings.
- Task definitions are **versioned** (revisions): `sbfe-api:17`.
- **Sidecars**: additional containers (for example a log router with FireLens, an OpenTelemetry collector, an Envoy proxy). Use `dependsOn` to order startup.

### Services

An **ECS service** keeps N copies (desired count) of a task definition running, replaces failed tasks, registers them with load balancer target groups, and performs deployments.

```bash
aws ecs create-service \
  --cluster sbfe-prod \
  --service-name api \
  --task-definition sbfe-api:17 \
  --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-app-a,subnet-app-b,subnet-app-c],securityGroups=[sg-app],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=<tg-api-arn>,containerName=api,containerPort=8080" \
  --health-check-grace-period-seconds 60 \
  --deployment-configuration "minimumHealthyPercent=100,maximumPercent=200,deploymentCircuitBreaker={enable=true,rollback=true}"
```

For one-off or batch work, use **`run-task`** (standalone task) instead of a service, for example a nightly reconciliation job triggered by EventBridge Scheduler.

### Fargate vs EC2 capacity

| | Fargate | EC2 capacity (container instances) |
|---|---|---|
| Servers | None to manage | You run EC2 instances in an ASG (via a **capacity provider**) |
| Pricing model | Per vCPU-second and GB-second of the task | Per EC2 instance, regardless of how full it is |
| Patching | AWS patches the platform | You patch AMIs (or use ECS Managed Instances) |
| Startup | Pulls image each time; slower for large images | Can cache images on hosts |
| GPUs, special hardware | Not supported | Supported |
| Daemon tasks (one per host) | No hosts | Supported |
| Bin packing / cost at scale | Pay exactly per task size | Can be cheaper at large steady scale if you pack well |
| Spot | **Fargate Spot** (interruptible, cheaper) | EC2 Spot in the ASG |
| Isolation | Each task in its own micro-VM | Tasks share a host kernel |

**Default answer: Fargate.** Choose EC2 capacity when you need GPUs, very large steady fleets where packing saves money, special instance types, or host-level agents. AWS also offers **ECS Managed Instances**, where AWS provisions, patches and scales the EC2 instances for you while you keep EC2 choice (GPUs, instance families); consider it when you need EC2 features without the management work.

**Capacity providers** tell a service where to place tasks, with weights. Example: `FARGATE` base 2, weight 1 and `FARGATE_SPOT` weight 3, so the first 2 tasks are on regular Fargate and additional tasks go 75% to Spot. Good for workers.

### ECS networking and service discovery

Microservices need to find each other. Options:

1. **Internal ALB**: each service behind its own target group on an internal ALB. Simple and robust, extra cost and hop.
2. **ECS Service Connect** (recommended for service-to-service): ECS injects a managed Envoy proxy sidecar. Services call each other by short names (`http://ingest-api:8080`), with retries, timeouts, outlier detection and per-service metrics in CloudWatch. Uses AWS Cloud Map namespaces behind the scenes.
3. **Cloud Map service discovery (DNS)**: each task registered as a DNS record (`ingest.sbfe.local`). Lightweight but DNS caching can be stale.
4. **VPC Lattice**: application networking across VPCs and accounts with IAM auth policies.

### Deployments

ECS deployment types:

- **Rolling update** (default): replaces tasks gradually. `minimumHealthyPercent` and `maximumPercent` control how many old tasks stay and how many extra new tasks start. Example 100/200: start a full new set first, then stop old ones (needs capacity for double).
- **Deployment circuit breaker**: if new tasks keep failing to become healthy, ECS stops the deployment and **rolls back automatically**. Always enable it.
- **Blue/green**: ECS supports built-in blue/green deployments: the new version (green) runs alongside the old (blue), traffic shifts via the load balancer (all at once, linear or canary), with **lifecycle hooks** (for example a Lambda function that runs smoke tests) and fast rollback. Historically this required AWS CodeDeploy; ECS now does it natively.
- **CloudWatch alarms** on deployments: roll back if an alarm (for example 5xx rate) fires during the deployment.

### Service auto scaling

ECS services scale task count with **Application Auto Scaling**:

- Target tracking on `ECSServiceAverageCPUUtilization`, memory, or `ALBRequestCountPerTarget`.
- For queue workers: scale on **SQS backlog per task** (custom metric: `ApproximateNumberOfMessagesVisible / running tasks`), or step scaling on queue depth.
- Scheduled scaling for known peaks.

```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --resource-id service/sbfe-prod/api \
  --scalable-dimension ecs:service:DesiredCount --min-capacity 3 --max-capacity 20

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs --resource-id service/sbfe-prod/api \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 60,
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ECSServiceAverageCPUUtilization"},
    "ScaleInCooldown": 120, "ScaleOutCooldown": 60
  }'
```

### Operational features worth knowing

- **ECS Exec**: `aws ecs execute-command --interactive --command "/bin/sh"` to get a shell in a running container (uses SSM; enable on the service; log sessions).
- **Container Insights** (with enhanced observability): CPU, memory, network per cluster/service/task in CloudWatch.
- **FireLens**: route container logs to destinations like OpenSearch, S3 or third-party tools using Fluent Bit.
- **Task scale-in protection**: a worker can mark itself protected while processing a file so scale-in does not kill it mid-work.
- **Graceful shutdown**: ECS sends `SIGTERM`, waits `stopTimeout` (default 30 s, configurable), then `SIGKILL`. Your .NET app should handle `IHostApplicationLifetime.ApplicationStopping` and finish in-flight work.
- **ECS Express Mode**: a simplified way to deploy a containerized web app or API with sensible defaults (load balancer, scaling, TLS) from just an image; check current docs, as AWS positions it for the "just run my container" use case.

## 12. Amazon EKS in depth

### What EKS is

**Amazon EKS (Elastic Kubernetes Service)** runs **upstream, certified Kubernetes**. Your Kubernetes knowledge (Deployments, Services, Ingress, Helm, kubectl) works as-is.

### What AWS manages vs what you manage

```
+-------------------------------------------------------------+
|  EKS CONTROL PLANE (AWS managed, in an AWS-owned account)   |
|  API server (multi-AZ), etcd (multi-AZ, encrypted),         |
|  scheduler, controller manager, upgrades on request         |
+------------------------------|------------------------------+
                               | (cross-account ENIs in your VPC)
+------------------------------v------------------------------+
|  DATA PLANE (your VPC)                                       |
|   Options:                                                   |
|   - Managed node groups (EC2 ASGs AWS helps manage)          |
|   - Self-managed nodes (your own ASGs)                       |
|   - Karpenter (open-source autoscaler that launches EC2)     |
|   - EKS Auto Mode (AWS manages nodes, scaling, core add-ons) |
|   - Fargate profiles (pods on Fargate, no nodes)             |
|   + Add-ons: VPC CNI, CoreDNS, kube-proxy, EBS CSI, ...      |
+--------------------------------------------------------------+
```

- **AWS manages**: the control plane, its availability across AZs, etcd backups, and patch versions. You pay a **per-cluster per-hour fee** for the control plane. Kubernetes versions have **standard support** for a period, then **extended support** at a higher per-hour cluster fee, so plan upgrades.
- **You manage** (unless using Auto Mode/Fargate): worker nodes (AMIs, scaling, patching, upgrades), add-on versions, Kubernetes manifests, RBAC, network policies, observability.
- **Cluster upgrades are your job**: you trigger the control plane upgrade, then upgrade add-ons and nodes. Kubernetes releases come several times a year, so this is ongoing work. This is a major reason teams choose ECS instead.

### Node options

| Option | What it is | When |
|---|---|---|
| **Managed node groups** | EKS creates and manages ASGs with EKS-optimised AMIs; handles graceful node updates | Simple, predictable node pools |
| **Self-managed nodes** | You build and run ASGs | Custom AMIs, special needs |
| **Karpenter** | Open-source autoscaler (originally by AWS). Watches unschedulable pods and launches the right-sized EC2 instance directly, picks from many types, consolidates underused nodes, handles Spot interruption | Most production clusters wanting efficiency and Spot |
| **EKS Auto Mode** | AWS manages compute (built on Karpenter), node OS patching (Bottlerocket-based), and core components (VPC CNI, CoreDNS, kube-proxy, EBS CSI, load balancer controller). Nodes are replaced regularly | Teams who want Kubernetes APIs without node management |
| **Fargate profiles** | Pods matching a namespace/label run on Fargate, one pod per micro-VM | Small workloads, isolation; no DaemonSets, no GPUs, no EBS volumes |

### Networking: the VPC CNI

The **Amazon VPC CNI** plugin gives **each pod a real VPC IP address** from your subnets. Pros: pods are first-class VPC citizens, security groups for pods are possible, no overlay. Cons: **IP exhaustion** in small subnets.

Mitigations: large subnets (for example /19 per AZ for pods), **prefix delegation** (assign /28 prefixes to nodes for more pods per node), a secondary CIDR range (for example `100.64.0.0/10`) for pods (custom networking), or IPv6 clusters.

### Add-ons

**EKS add-ons** are AWS-managed installations of operational software, versioned and updated through the EKS API:

- Amazon VPC CNI, CoreDNS, kube-proxy (core)
- **EBS CSI driver** (persistent volumes on EBS), **EFS CSI driver**, Mountpoint for S3 CSI driver
- **EKS Pod Identity Agent**
- CloudWatch Observability agent, ADOT (OpenTelemetry) collector
- GuardDuty runtime monitoring agent
- Many community and partner add-ons (for example metrics-server, cert-manager, external-dns) are also available through the add-on catalogue

### IAM for pods: IRSA and Pod Identity

Pods need AWS permissions (read S3, send to SQS). **Never** use the node's instance role for that (every pod on the node would share it).

**IRSA (IAM Roles for Service Accounts)**, the older way:

1. The cluster has an **OIDC issuer**; register it as an IAM OIDC provider.
2. Create an IAM role whose trust policy allows `sts:AssumeRoleWithWebIdentity` from `system:serviceaccount:<namespace>:<sa-name>`.
3. Annotate the Kubernetes ServiceAccount with `eks.amazonaws.com/role-arn`.
4. A mutating webhook injects a projected token; the AWS SDK exchanges it for role credentials.

**EKS Pod Identity**, the newer, simpler way:

1. Install the **Pod Identity Agent** add-on.
2. Create an IAM role with a trust policy for the service principal `pods.eks.amazonaws.com`.
3. Create a **pod identity association**: cluster + namespace + service account -> role (one API call, no OIDC provider per cluster, roles reusable across clusters).

```bash
aws eks create-pod-identity-association \
  --cluster-name sbfe-eks --namespace ingestion \
  --service-account file-worker --role-arn arn:aws:iam::123456789012:role/file-worker-pod-role
```

Trust policy for Pod Identity roles:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Prefer Pod Identity for new clusters; IRSA remains valid and widely used (and is needed in some cases such as cross-cluster setups that already depend on it).

### Cluster access: access entries

Who can use `kubectl`? EKS **access entries** map IAM principals (for example your Identity Center role) to Kubernetes permissions using EKS access policies (like `AmazonEKSClusterAdminPolicy`) or Kubernetes groups for RBAC. This replaces editing the old `aws-auth` ConfigMap, which was error-prone (a bad edit could lock everyone out).

```bash
aws eks update-kubeconfig --name sbfe-eks --region eu-west-1 --profile app-dev
kubectl get nodes
```

### AWS Load Balancer Controller

The **AWS Load Balancer Controller** runs in the cluster and creates AWS load balancers from Kubernetes objects:

- `Ingress` -> **ALB** (with annotations for scheme, certificate, target type, groups).
- `Service` of type `LoadBalancer` -> **NLB**.
- Target type `ip` sends traffic straight to pod IPs (works with Fargate and avoids extra hops).
- **IngressGroup** lets several Ingress objects share one ALB (saves money).
- Also supports the Kubernetes **Gateway API**.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sbfe-api
  namespace: web
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:eu-west-1:123456789012:certificate/abcd-1234
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/group.name: sbfe-public
spec:
  ingressClassName: alb
  rules:
    - host: api.sbfe-demo.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: sbfe-api
                port:
                  number: 80
```

The controller itself needs IAM permissions (via Pod Identity or IRSA) to create ALBs, target groups and security groups. In EKS Auto Mode, load balancing is built in.

### Other EKS essentials

- **Secrets**: use the **Secrets Store CSI Driver with the AWS provider** or **External Secrets Operator** to sync from Secrets Manager/Parameter Store. Enable **envelope encryption of Kubernetes secrets with KMS** (on by default in recent versions).
- **Observability**: CloudWatch Container Insights / CloudWatch Observability add-on, Amazon Managed Service for Prometheus, Amazon Managed Grafana.
- **GitOps**: Argo CD or Flux are common; AWS also offers managed capabilities for some of these tools. Check current EKS docs.
- **Policies**: Pod Security Standards, network policies (VPC CNI supports Kubernetes NetworkPolicy), Kyverno/OPA Gatekeeper.
- **Upgrades**: use **EKS upgrade insights** to find deprecated APIs before upgrading.

### ECS vs EKS (the question you will be asked)

| | ECS | EKS |
|---|---|---|
| Learning curve | Low | High |
| Control plane cost | None | Per cluster per hour |
| Upgrades | AWS handles; no version treadmill | You must upgrade Kubernetes regularly |
| Portability | AWS only | Kubernetes anywhere (other clouds, on-prem) |
| Ecosystem | AWS-native integrations | Huge CNCF ecosystem: Helm, operators, service meshes, Argo |
| Fine control | Less | Much more (scheduling, CRDs, custom controllers) |
| Team needs | Small team, AWS-only | Platform team, multi-cloud, existing K8s skills |

A good honest answer: "For a small team running a dozen services only on AWS, ECS Fargate gives the lowest operational burden. If the company already runs Kubernetes, needs portability or relies on operators and the CNCF ecosystem, EKS is worth the extra work, and EKS Auto Mode reduces node management."

Your current company uses EKS. In interviews, be ready to say what EKS gives you (managed control plane, IAM for pods, ALB controller) and what your team still owns (upgrades, nodes or Auto Mode, add-ons, manifests).

## 13. AWS Lambda in depth

### What Lambda is

**AWS Lambda** runs your code **in response to events**, without servers. You upload a function (zip or container image), set memory and timeout, and Lambda runs it when triggered, scaling from zero to many concurrent copies. You pay **per request** and **per GB-second** of execution time (memory x duration). Supported runtimes include Node.js, Python, Java, .NET, Ruby, and custom runtimes (Go, Rust via the OS-only runtime).

### The event model: three ways Lambda is invoked

1. **Synchronous (request/response)**: the caller waits for the result. Examples: **API Gateway**, **ALB**, **Lambda function URLs**, direct `Invoke` with `RequestResponse`, Cognito triggers. Errors go straight back to the caller; the caller decides whether to retry.
2. **Asynchronous (event)**: the caller hands off the event and gets "accepted" immediately. Lambda queues it internally and retries on failure (by default twice) with backoff. Examples: **S3 event notifications**, **SNS**, **EventBridge**. Configure **on-failure destinations** (SQS, SNS, EventBridge, another Lambda, or S3) or a DLQ to catch events that still fail.
3. **Poll-based (event source mapping)**: Lambda's own pollers read from a source and invoke your function with **batches**. Examples: **SQS**, **Kinesis**, **DynamoDB Streams**, **Amazon MSK/Kafka**, Amazon MQ. Errors: for SQS, failed messages return to the queue after the visibility timeout and eventually go to the queue's DLQ; use **partial batch responses** (`ReportBatchItemFailures`) so one bad message does not fail the whole batch. For streams, a failing batch blocks the shard until it succeeds or expires, so configure bisect-on-error, max retries and an on-failure destination.

Node.js handler for an SQS event with partial batch failures:

```ts
import type { SQSEvent, SQSBatchResponse } from 'aws-lambda';

export const handler = async (event: SQSEvent): Promise<SQSBatchResponse> => {
  const batchItemFailures: { itemIdentifier: string }[] = [];
  for (const record of event.Records) {
    try {
      const body = JSON.parse(record.body);
      await processFile(body); // your logic, must be idempotent
    } catch (err) {
      console.error('failed', record.messageId, err);
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }
  return { batchItemFailures };
};

async function processFile(body: unknown): Promise<void> {
  /* ... */
}
```

.NET handler (using `Amazon.Lambda.SQSEvents` and the annotations-free style):

```csharp
using Amazon.Lambda.Core;
using Amazon.Lambda.SQSEvents;

[assembly: LambdaSerializer(typeof(Amazon.Lambda.Serialization.SystemTextJson.DefaultLambdaJsonSerializer))]

public class Function
{
    public async Task<SQSBatchResponse> Handler(SQSEvent evnt, ILambdaContext context)
    {
        var failures = new List<SQSBatchResponse.BatchItemFailure>();
        foreach (var message in evnt.Records)
        {
            try { await ProcessAsync(message.Body); }
            catch (Exception ex)
            {
                context.Logger.LogError($"Failed {message.MessageId}: {ex.Message}");
                failures.Add(new SQSBatchResponse.BatchItemFailure { ItemIdentifier = message.MessageId });
            }
        }
        return new SQSBatchResponse { BatchItemFailures = failures };
    }

    private static Task ProcessAsync(string body) => Task.CompletedTask;
}
```

### The execution environment and cold starts

When a request arrives and no warm environment is free, Lambda creates a new **execution environment** (a Firecracker micro-VM): downloads your code, starts the runtime, runs your **initialization code** (code outside the handler: SDK clients, config loading, DI container). That is a **cold start**. Later requests reuse the warm environment and skip init.

```
 Cold start:  [ create env ][ download code ][ start runtime ][ your init code ][ handler ]
 Warm start:                                                                    [ handler ]
```

Cold start length depends on runtime, package size and init work. Node.js and Python are usually fast; .NET and Java are slower unless optimised.

How to reduce cold starts:

- Keep the deployment package small; avoid heavy init.
- Initialise SDK clients **outside** the handler so warm invocations reuse them (and their connections).
- More memory also gives proportionally more CPU, which speeds init.
- **.NET**: use **Native AOT** compilation (fast startup), trimmed packages, or **SnapStart**.
- **SnapStart** (Java, Python, .NET): Lambda snapshots the initialised environment when you publish a version and restores from the snapshot, cutting cold start sharply. Be careful with uniqueness (random seeds, connections) restored from a snapshot.
- **Provisioned concurrency**: keeps N environments initialised and ready. Removes cold starts for that many concurrent requests; you pay for it while configured.

### Concurrency

**Concurrency** = number of requests being processed **at the same moment**. Roughly: requests per second x average duration in seconds. 100 req/s x 0.5 s = 50 concurrent executions.

- There is a **regional account concurrency limit** shared by all functions (a default quota that can be raised).
- There is a **scaling rate** limit on how fast a function can add new environments.
- **Reserved concurrency** on a function: guarantees it that much of the pool **and caps it** at that number. Use it to protect a downstream database from being overwhelmed (for example cap the ingestion function at 20 so SQL Server sees at most 20 connections) or to stop one function starving others. Setting it to 0 effectively disables the function (an emergency brake).
- **Provisioned concurrency**: pre-warmed environments (see above).
- When the limit is hit, synchronous calls get **throttled (429)**; async and poll-based sources retry.

**The database connection trap:** each concurrent Lambda environment may open its own database connection. A burst of 500 concurrent functions can exhaust a relational database's connections. Fixes: **RDS Proxy** (connection pooling, File 04), reserved concurrency, or putting SQS in front to smooth load.

### Configuration and packaging

- **Memory**: from 128 MB up to about 10 GB; CPU scales with memory.
- **Timeout**: up to **15 minutes**. If work can take longer, Lambda is the wrong tool (or split the work, or use Step Functions).
- **Ephemeral storage** (`/tmp`): configurable up to about 10 GB; not shared between environments, not durable.
- **Payload sizes** are limited (for synchronous and asynchronous invokes, much smaller than a typical bank file), so pass **S3 object keys**, not file contents.
- **Deployment package**: zip (with size limits) or **container image** (up to several GB, stored in ECR). Container images are handy for big dependencies.
- **Layers**: zip archives of shared code or dependencies (a common logging library, a native binary) that several functions can attach. They are extracted into `/opt`. Limit on how many per function. For .NET and Node, many teams now prefer bundling dependencies or container images instead of layers.
- **Environment variables**: for config; encrypted at rest with KMS. For secrets, prefer fetching from Secrets Manager/Parameter Store at init (the **AWS Parameters and Secrets Lambda Extension** caches them).
- **Extensions**: processes that run alongside your function (monitoring agents, secrets caching).
- **Versions and aliases**: publish immutable versions; aliases (`prod`, `staging`) point to versions and support **weighted traffic shifting** for canary deployments.
- **VPC access**: attach a function to private subnets to reach RDS or internal services. Lambda uses shared **Hyperplane ENIs**, so VPC cold starts are no longer the problem they were years ago. But a VPC-attached function **has no internet access** unless the subnet routes through a NAT Gateway, and it needs VPC endpoints or NAT to reach AWS services.
- **Function URLs**: a built-in HTTPS endpoint for a function, with IAM auth or none. Simple webhooks without API Gateway.
- **Response streaming**: stream responses progressively (useful for LLM output).
- **Recursive loop detection**: Lambda stops some infinite loops (for example a function writing to the same S3 bucket that triggers it). Still, never write output into the prefix that triggers the function.

Lambda limits change over time and some are adjustable quotas. Check the "Lambda quotas" page before designing around a number.

### Newer Lambda options

AWS has been extending Lambda's range: **Lambda durable functions** let you write long-running, multi-step workflows in code with checkpoints and waits (overlapping with Step Functions), and **Lambda Managed Instances** run functions on EC2 capacity you choose (useful for steady, high-volume workloads and specialised hardware while keeping the Lambda programming model). Read the current docs if these fit your use case; the core model above still applies.

### When Lambda is a good fit

- Event-driven glue: S3 upload -> validate -> enqueue; EventBridge rule -> notify.
- Spiky or low, unpredictable traffic (scales to zero, no idle cost).
- Scheduled jobs (EventBridge Scheduler -> Lambda) that finish in minutes.
- APIs with moderate traffic via API Gateway.
- Stream processing of Kinesis/DynamoDB Streams.

### When serverless is a bad fit

- **Long-running work** beyond the time limit (large file transformations that take an hour; use ECS tasks, AWS Batch or Step Functions with ECS).
- **Steady, high, predictable traffic**: per-request pricing can cost more than always-on containers. Do the math.
- **Very low, consistent latency requirements** where cold starts are unacceptable and provisioned concurrency is too costly.
- **Persistent connections**: long-lived WebSockets (API Gateway WebSocket APIs help), gRPC streaming, holding TCP connections.
- **Heavy local state or big in-memory caches** that must survive between requests.
- **Specialised hardware** (GPUs) or very large memory needs.
- **Legacy apps** (a full ASP.NET Core MVC app with sessions and background services) that would need a large rewrite. You *can* run ASP.NET Core on Lambda with `Amazon.Lambda.AspNetCoreServer`, but background `IHostedService`s and Hangfire do not fit the model.
- **Massive fan-in to a relational database** without pooling.

## 14. App Runner, Elastic Beanstalk, Lightsail, Batch

- **AWS Elastic Beanstalk**: an older PaaS. You upload code (.NET, Node.js, Java, Python, Docker), and Beanstalk creates EC2, ASG, ALB and monitoring for you. You can still see and tweak the underlying resources. Good for lift-and-shift of traditional apps. Less popular for new designs.
- **AWS App Runner**: deploy a container image or source repo as a web service with automatic HTTPS, scaling and load balancing, no VPC knowledge needed (optional VPC connector for private resources). Very simple, but less control than ECS. AWS has been pointing new "just run my container" use cases toward ECS (for example ECS Express Mode); check App Runner's current status and features before choosing it for new work.
- **Amazon Lightsail**: simple virtual private servers, databases and containers with bundled monthly pricing. For small websites and prototypes; not for enterprise designs.
- **AWS Batch**: runs batch jobs (containers) on EC2, Spot or Fargate with job queues, priorities and dependencies. Use for large-scale batch computing (risk calculations, nightly re-processing of all files).
- **AWS Outposts / Local Zones**: AWS compute on-premises or in metro areas (File 01).

## 15. Decision guide: EC2 vs ECS vs EKS vs Lambda

Ask these questions in order:

1. **Is it event-driven, short (minutes) and spiky or low volume?** -> **Lambda**.
2. **Is it a containerised web app, API or worker?**
   - Small/medium team, AWS only, want low ops -> **ECS on Fargate**.
   - Existing Kubernetes skills, portability, CNCF tooling, many teams on a platform -> **EKS** (consider Auto Mode).
3. **Does it need full OS control, special software, licensing tied to hosts, GPUs with custom drivers, or is it a legacy app that cannot be containerised?** -> **EC2** (in an Auto Scaling group).
4. **Is it big batch processing?** -> **AWS Batch** or ECS tasks (with Spot).
5. **Do you just want a web app up fast with minimal AWS knowledge?** -> ECS Express Mode / App Runner / Elastic Beanstalk.

```
                         +----------------------------+
                         | Event-driven & < 15 min &  |--yes--> Lambda
                         | spiky/low traffic?         |
                         +-------------|--------------+
                                       no
                         +-------------v--------------+
                         | Containerised?             |--no---> Can you containerise?
                         +-------------|--------------+          no -> EC2 + ASG
                                       yes                       yes -> continue
                         +-------------v--------------+
                         | Need Kubernetes (skills,   |--yes--> EKS (Auto Mode or Karpenter)
                         | portability, ecosystem)?   |
                         +-------------|--------------+
                                       no
                                       v
                                 ECS on Fargate
                       (EC2 capacity / Managed Instances for GPUs or huge steady scale)
```

Applied to a fintech file-ingestion product like yours:

- Web app and APIs (ASP.NET Core + React): **ECS Fargate** (or the existing EKS) behind an ALB.
- File-processing workers: **ECS Fargate tasks** scaling on SQS depth (files can be large and processing long), with Fargate Spot for part of the capacity if processing is idempotent and retry-safe.
- Small glue (S3 event -> validate file name -> enqueue, notifications): **Lambda**.
- Nightly reports: **EventBridge Scheduler** -> ECS task or Lambda depending on duration.

## 16. Common mistakes and cost traps

1. **Over-sized instances and tasks**: provisioning for peak and never checking. Use **AWS Compute Optimizer** recommendations.
2. **T instances at sustained high CPU**: throttled or charged extra for unlimited credits.
3. **Forgotten resources**: stopped instances still pay for EBS; unattached EBS volumes and old snapshots pay storage; deregistered AMIs leave snapshots.
4. **gp2 instead of gp3**.
5. **Putting secrets in user data, task definition environment variables or Lambda env vars in plain text.** Use Secrets Manager / Parameter Store.
6. **IMDSv1 left enabled**.
7. **Task execution role vs task role confusion** in ECS.
8. **No deployment circuit breaker**: a bad image keeps crash-looping and the service never recovers on its own.
9. **Health check grace period too short**: .NET apps that warm up slowly are killed before they are ready, causing endless restarts.
10. **Fargate tasks in public subnets with public IPs** "to make image pulls work" instead of using NAT or ECR VPC endpoints.
11. **Pulling big images through NAT**: high NAT data charges. Use ECR (with VPC endpoints) and smaller images.
12. **EKS clusters left on old versions**: extended support costs more per hour.
13. **Lambda calling a database without pooling**, or Lambda with high steady load that would be cheaper on containers.
14. **Lambda recursive triggers** (writing to the triggering bucket prefix).
15. **Spot for stateful single instances**.
16. **No Savings Plan** on steady baseline compute (paying full On-Demand forever).
17. **Using the latest tag** for deployments: no idea what is running, no clean rollback.

## 17. Key takeaways

- EC2 = virtual machines you manage. Choose family by workload (M general, C compute, R memory, T burstable for small/dev), prefer newer generations and Graviton when your dependencies support ARM.
- Always require IMDSv2, use Session Manager instead of SSH, and never put secrets in user data.
- EBS is zonal block storage; gp3 is the default; snapshots are regional backups.
- Pay less with Savings Plans for the baseline and Spot for interruptible work; On-Demand for the rest.
- Auto Scaling groups with launch templates across AZs, ELB health checks and target tracking policies are the core of elastic EC2.
- ECS is the simplest container orchestrator on AWS; Fargate removes servers. Know task definitions, the two roles, awsvpc networking, services, Service Connect, rolling vs blue/green deployments and circuit breakers.
- EKS gives you real Kubernetes with a managed control plane; you still own upgrades and (unless Auto Mode/Fargate) nodes. Use Pod Identity or IRSA for pod permissions and the AWS Load Balancer Controller for ALB/NLB.
- Lambda is event-driven, scales to zero, billed per request and GB-second. Understand sync/async/poll invocation, cold starts, concurrency and the 15-minute limit; know when not to use it.
- Default choices: Lambda for short event glue, ECS Fargate for containerised services, EKS when Kubernetes is a real requirement, EC2 when you need the machine.

## 18. Interview questions with model answers

**1. What is the difference between stopping and terminating an EC2 instance?**
Stopping shuts the instance down; EBS volumes persist and you pay for storage but not compute; you can start it again (possibly on new hardware, with a new public IP unless you use an Elastic IP). Terminating deletes the instance and, by default, its root volume.

**2. How do you choose an EC2 instance type?**
Match the workload's bottleneck: M for balanced, C for CPU, R for memory, I for local storage IO, G/P/Inf/Trn for accelerators, T for small bursty workloads. Prefer the latest generation and Graviton if the software supports ARM. Then validate with load tests and Compute Optimizer.

**3. Explain On-Demand, Savings Plans, Reserved Instances and Spot.**
On-Demand is pay-as-you-go with no commitment. Savings Plans are a 1- or 3-year commitment to an hourly spend for discounted compute (Compute SPs also cover Fargate and Lambda). Reserved Instances commit to specific instance attributes and are still common for RDS and caches. Spot uses spare capacity at a big discount but can be reclaimed with two minutes' notice.

**4. What is IMDSv2 and why does it matter?**
It is the session-token-based version of the instance metadata service. It requires a PUT to obtain a token and limits hops, which blocks SSRF attacks from reading the instance role's credentials. Require it on all instances.

**5. How does an Auto Scaling group decide to replace an instance?**
Based on health checks: EC2 status checks by default and ELB health checks if enabled. Unhealthy instances are terminated and replaced to keep desired capacity, balanced across AZs.

**6. What is the difference between the ECS task execution role and the task role?**
The execution role is used by ECS/Fargate to pull images from ECR, fetch secrets referenced in the task definition and send logs to CloudWatch. The task role is assumed by the application code inside the container to call AWS services like S3 or SQS.

**7. Fargate or EC2 launch type for ECS?**
Fargate by default: no servers to patch or scale, pay per task resources, strong isolation. EC2 capacity when you need GPUs, daemon tasks, special instance types, image caching, or when large steady fleets are cheaper when bin-packed. ECS Managed Instances offers EC2 choice with AWS-managed provisioning and patching.

**8. How do ECS services discover each other?**
Through ECS Service Connect (short names via a managed Envoy proxy with retries and metrics), Cloud Map DNS-based discovery, internal load balancers, or VPC Lattice for cross-VPC/account service networking.

**9. How do you do zero-downtime deployments on ECS?**
Rolling updates with minimum healthy 100% and maximum 200%, ALB health checks, a proper health check grace period, graceful SIGTERM handling, and the deployment circuit breaker with automatic rollback. Or use ECS blue/green deployments with canary or linear traffic shifting, lifecycle hook tests and CloudWatch alarm rollback.

**10. What does AWS manage in EKS and what do you manage?**
AWS manages the Kubernetes control plane (API servers, etcd) across AZs. I manage worker capacity (unless using Auto Mode or Fargate), Kubernetes version upgrades, add-ons, manifests, RBAC, network policies and observability.

**11. How does a pod in EKS get AWS permissions?**
Through EKS Pod Identity (associate a service account with an IAM role trusted by `pods.eks.amazonaws.com`) or IRSA (service account annotated with a role that trusts the cluster's OIDC provider). Never by relying on the node's instance role.

**12. What does the AWS Load Balancer Controller do?**
It watches Kubernetes Ingress and Service objects and provisions ALBs for Ingress and NLBs for LoadBalancer Services, manages target groups (instance or IP mode), listeners, certificates and security groups.

**13. What is a Lambda cold start and how do you reduce it?**
The time to create a new execution environment, load code, start the runtime and run init code before the first request. Reduce it with smaller packages, lighter init, more memory, Native AOT or SnapStart for .NET/Java/Python, and provisioned concurrency for latency-critical paths.

**14. What is the difference between reserved and provisioned concurrency?**
Reserved concurrency guarantees and caps the number of concurrent executions for a function, with no extra cost. Provisioned concurrency keeps a number of environments pre-initialised to avoid cold starts, and you pay for it while it is configured.

**15. How do you handle failures when Lambda processes SQS messages?**
Make processing idempotent, use partial batch responses so only failed messages return to the queue, set the queue visibility timeout to at least several times the function timeout, and configure a dead-letter queue with a maxReceiveCount so poison messages are isolated.

**16. When would you not use Lambda?**
For work longer than 15 minutes, steady high-throughput workloads where containers are cheaper, strict low-latency paths sensitive to cold starts, long-lived connections, GPU needs, or apps that rely on in-process background jobs and state.

**17. Your bank file processing takes 40 minutes per file. Which compute would you use?**
Not Lambda because of the time limit. Use ECS Fargate tasks (or AWS Batch) started per file or as queue workers scaling on SQS backlog, with task scale-in protection during processing, checkpointing for retries, and Step Functions if the process has several stages.

**18. ECS vs EKS: how would you choose for a new product?**
For a small AWS-only team, ECS Fargate: no control plane fee, no version upgrades, simpler operations. EKS if the organisation already has Kubernetes skills and tooling, needs portability or relies on Kubernetes operators and ecosystem; EKS Auto Mode can reduce node management.

**19. What is a launch template and why use it?**
A versioned set of EC2 launch parameters (AMI, type, network, IAM profile, user data, metadata options, tags). Auto Scaling groups and EKS node groups use it; new versions enable rolling instance refreshes and rollback.

**20. What is Spot interruption handling in containers?**
Capture the two-minute interruption notice (EventBridge or metadata), drain the node or task, stop taking new work, checkpoint or let the queue redeliver unfinished messages, and spread across many instance types and AZs with price-capacity-optimized allocation. ECS and Karpenter handle much of this automatically.

