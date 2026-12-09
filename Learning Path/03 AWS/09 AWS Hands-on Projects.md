# 09 - AWS Hands-on Projects

## What you will learn

By the end of these projects you will have built, with your own hands, the core of what you have read about:

- **(a)** A safely set-up AWS account: root MFA, budget alarms, an IAM Identity Center user, and an AWS CLI profile using SSO.
- **(b)** A React single-page app hosted on S3 behind CloudFront with Origin Access Control.
- **(c)** A containerised Node.js (or .NET) API on ECS Fargate behind an Application Load Balancer, with an RDS database in private subnets, credentials in Secrets Manager and logs in CloudWatch.
- **(d)** An event-driven file-ingestion pipeline: S3 -> SQS (with a dead-letter queue) -> worker on ECS -> RDS.
- **(e)** A small Amazon Bedrock call from Node.js and from .NET.
- **(f)** A complete teardown so nothing keeps costing money.
- **(g)** How to put this on your resume and talk about it in interviews.

Each project gives the console path and CLI commands, "what you should see" checkpoints, and fixes for likely errors.

## Table of contents

1. Before you start: tools, conventions and cost safety
2. Project (a): Set up your account safely
3. Project (b): Host a React site on S3 + CloudFront
4. Project (c): Containerised API on ECS Fargate + ALB + RDS
5. Project (d): Event-driven file ingestion with SQS and a DLQ
6. Project (e): Call Amazon Bedrock from Node.js and .NET
7. Project (f): Tear everything down
8. Project (g): Resume lines and interview talking points
9. Key takeaways
10. Interview questions about these projects

---

## 1. Before you start: tools, conventions and cost safety

### Tools to install

| Tool | Check command | Notes |
|---|---|---|
| AWS CLI v2 | `aws --version` | Install from the AWS CLI docs for your OS |
| Docker Desktop (or Docker Engine) | `docker version` | Needed to build images |
| Node.js LTS | `node -v` | For the React app, API and worker |
| .NET SDK (optional) | `dotnet --version` | For the .NET variants |
| Git Bash or WSL (on Windows) | | The commands below use bash syntax. In PowerShell, replace `export X=y` with `$env:X = "y"` and `\` line continuations with a backtick. |
| jq (optional) | `jq --version` | Handy for reading JSON output |

### Conventions used below

```bash
export AWS_PROFILE=lab-admin          # created in project (a)
export AWS_REGION=eu-west-1           # pick your Region and keep it consistent
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export PREFIX=sbfelab                 # used in resource names
```

Every time you open a new terminal, re-run these exports. Most "resource not found" errors in labs come from a different Region or profile.

### Cost safety rules

1. Finish project (a) (budget alarm) before anything else.
2. The expensive items in these labs are **NAT Gateways, the ALB, RDS and public IPv4 addresses**: they bill **per hour** even when idle. Do projects (c) and (d) in one or two sittings, then run project (f).
3. Tag everything with `project=sbfelab` so you can find leftovers.
4. Check **Billing and Cost Management -> Bills** the next day to confirm costs stopped.
5. Prices change; check each service's pricing page and use the AWS Pricing Calculator if unsure. With careful teardown, these labs should cost little, but they are not guaranteed to be free.

---

## 2. Project (a): Set up your account safely

**Goal:** a new (or existing personal) AWS account with a protected root user, a budget alarm, an IAM Identity Center administrator user for daily work, and a CLI profile that uses SSO.

### Step 1: Secure the root user

1. Sign in at the AWS console as the root user (the email used to create the account).
2. Click your account name (top right) -> **Security credentials**.
3. Under **Multi-factor authentication (MFA)** -> **Assign MFA device**. Choose **Passkey or security key** (best) or **Authenticator app**. Follow the prompts. Consider registering a second device as a backup.
4. On the same page, under **Access keys**: if any exist for root, **delete them**.
5. Store the root password in a password manager.

**What you should see:** "MFA device assigned" and no root access keys.

### Step 2: Billing preferences and budget

1. Console: **Billing and Cost Management -> Billing preferences**. Turn on **Receive AWS Free Tier alerts** and **Receive CloudWatch billing alerts**. Save.
2. Console: **Billing and Cost Management -> Budgets -> Create budget**.
   - Choose **Use a template -> Monthly cost budget** (or customise).
   - Budget amount: a small number you are comfortable with (for example 20 USD).
   - Email recipients: your email.
   - Create. The template adds alerts at 85% and 100% actual and 100% forecasted.
3. Console: **Billing and Cost Management -> Cost Anomaly Detection -> Create monitor** for AWS services with an email alert subscription.

**What you should see:** the budget listed with status "OK" and you receive a confirmation email for anomaly detection alerts (if prompted).

### Step 3: Enable IAM Identity Center

1. Console: search **IAM Identity Center** -> **Enable**. If asked, choose **Enable with AWS Organizations** (this creates an organization with your account as the management account; that is fine for a learning account).
2. Note the **AWS access portal URL** (like `https://d-xxxxxxxxxx.awsapps.com/start`) on the Identity Center dashboard. You can customise the subdomain under **Settings**.
3. Note the Region where Identity Center is enabled (shown in the console). Your SSO Region must match it.

### Step 4: Create a user, a group and a permission set

1. **IAM Identity Center -> Users -> Add user**. Username `kunal`, your email, first/last name. Choose "Send an email to this user with password setup instructions". Next -> skip groups for now -> Add user.
2. **Groups -> Create group** `lab-admins` and add the user.
3. **Permission sets -> Create permission set -> Predefined permission set -> AdministratorAccess**. Session duration: 4 hours. Create.
   - (Also create a **ReadOnlyAccess** permission set; it is good practice to use read-only when just looking.)
4. **AWS accounts** -> select your account -> **Assign users or groups** -> group `lab-admins` -> permission sets `AdministratorAccess` (and `ReadOnlyAccess`) -> Submit.
5. Open the email, accept the invitation, set a password, and **register an MFA device** when prompted (Identity Center prompts for MFA by default; verify under **Settings -> Authentication -> MFA**).

**What you should see:** signing in at the access portal URL shows your account with the two roles. Clicking **AdministratorAccess -> Management console** opens the console as `AWSReservedSSO_AdministratorAccess_.../kunal`.

From now on, **do not use root**. Sign out of root.

### Step 5: Configure the CLI with SSO

```bash
aws configure sso
```

Answer the prompts:

```
SSO session name (Recommended): lab
SSO start URL [None]: https://d-xxxxxxxxxx.awsapps.com/start
SSO region [None]: eu-west-1                 # the Region where Identity Center is enabled
SSO registration scopes [sso:account:access]: (press Enter)
```

A browser opens: approve the request. Back in the terminal choose the account and the `AdministratorAccess` role, then:

```
Default client Region [None]: eu-west-1
CLI default output format [None]: json
Profile name [...]: lab-admin
```

Test:

```bash
aws sts get-caller-identity --profile lab-admin
```

**What you should see:**

```json
{
  "UserId": "AROAXXXXXXXXXXXX:kunal",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/AWSReservedSSO_AdministratorAccess_abc123/kunal"
}
```

When the session expires, run `aws sso login --sso-session lab`.

Optional: create a read-only profile too (`aws configure sso` again, pick `ReadOnlyAccess`, name it `lab-readonly`).

### Step 6 (optional but useful): Turn on baseline security services

- **CloudTrail**: Event history works automatically for 90 days. For learning, that is enough. (In real organizations you create an organization trail to S3.)
- **GuardDuty**: **GuardDuty -> Get started -> Enable** starts a 30-day free trial. Remember to **suspend or disable** it in project (f) if you do not want charges after the trial.
- **IAM Access Analyzer**: **IAM -> Access analyzer -> Create analyzer** (account zone of trust, external access, free).

### Likely problems and fixes

| Problem | Fix |
|---|---|
| `aws configure sso` fails with "invalid grant" or region errors | The SSO Region must be the Region where Identity Center is enabled, not your workload Region. |
| `Error loading SSO Token: Token for lab does not exist` | Run `aws sso login --sso-session lab`. |
| The CLI uses the wrong account | Run `aws configure list` and `aws sts get-caller-identity`; check `AWS_PROFILE` and any `AWS_ACCESS_KEY_ID` environment variables that override profiles. Unset them. |
| No invitation email | Check spam; or in Identity Center, select the user -> **Reset password** -> send email. |
| Budget alerts not arriving | Budgets update a few times per day; the alert email address must be correct. |

---

## 3. Project (b): Host a React site on S3 + CloudFront

**Goal:** a private S3 bucket holding a built React app, served globally over HTTPS by CloudFront using Origin Access Control, with SPA routing working on refresh.

```
 Browser --HTTPS--> CloudFront (d123.cloudfront.net) --OAC (signed)--> S3 bucket (private)
```

### Step 1: Create the React app

```bash
npm create vite@latest sbfe-lab-web -- --template react-ts
cd sbfe-lab-web
npm install
npm run build          # outputs to ./dist
```

**What you should see:** a `dist/` folder with `index.html` and `assets/*.js|css` with hashed names.

### Step 2: Create the private bucket

```bash
export WEB_BUCKET=${PREFIX}-web-${ACCOUNT_ID}
aws s3api create-bucket --bucket $WEB_BUCKET --region $AWS_REGION \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --bucket $WEB_BUCKET --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-tagging --bucket $WEB_BUCKET --tagging 'TagSet=[{Key=project,Value=sbfelab}]'
```

(If your Region is `us-east-1`, omit `--create-bucket-configuration`.)

### Step 3: Upload with sensible cache headers

Hashed assets can be cached for a long time; `index.html` must always be revalidated so new deployments show up.

```bash
aws s3 sync dist/ s3://$WEB_BUCKET/ --delete \
  --exclude index.html \
  --cache-control "public,max-age=31536000,immutable"

aws s3 cp dist/index.html s3://$WEB_BUCKET/index.html \
  --cache-control "no-cache" --content-type "text/html"
```

**What you should see:** `aws s3 ls s3://$WEB_BUCKET --recursive` lists your files.

### Step 4: Create the Origin Access Control

Console path: **CloudFront -> Security -> Origin access -> Create control setting** (Signing behavior: Sign requests, Origin type: S3).

CLI:

```bash
export OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config Name=${PREFIX}-oac,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3 \
  --query OriginAccessControl.Id --output text)
echo $OAC_ID
```

### Step 5: Create the distribution

Create `dist-config.json` (replace the placeholders, or use `envsubst`):

```json
{
  "CallerReference": "sbfelab-web-001",
  "Comment": "sbfelab React SPA",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "PriceClass": "PriceClass_100",
  "HttpVersion": "http2and3",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "s3-web",
        "DomainName": "WEB_BUCKET.s3.AWS_REGION.amazonaws.com",
        "OriginAccessControlId": "OAC_ID",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "s3-web",
    "ViewerProtocolPolicy": "redirect-to-https",
    "Compress": true,
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
  },
  "CustomErrorResponses": {
    "Quantity": 2,
    "Items": [
      { "ErrorCode": 403, "ResponsePagePath": "/index.html", "ResponseCode": "200", "ErrorCachingMinTTL": 0 },
      { "ErrorCode": 404, "ResponsePagePath": "/index.html", "ResponseCode": "200", "ErrorCachingMinTTL": 0 }
    ]
  }
}
```

The `CachePolicyId` above is the AWS managed **CachingOptimized** policy (you can confirm with `aws cloudfront list-cache-policies --type managed`).

```bash
sed -e "s/WEB_BUCKET/$WEB_BUCKET/" -e "s/AWS_REGION/$AWS_REGION/" -e "s/OAC_ID/$OAC_ID/" \
  dist-config.json > dist-config.final.json

aws cloudfront create-distribution --distribution-config file://dist-config.final.json \
  --query "Distribution.{Id:Id,Domain:DomainName,Arn:ARN,Status:Status}"
```

Save the `Id`, `Domain` and `Arn`:

```bash
export DIST_ID=E2ABCDEF123456                 # from the output
export DIST_DOMAIN=d1234abcd.cloudfront.net   # from the output
```

Console alternative: **CloudFront -> Create distribution**, origin = your bucket, **Origin access = Origin access control settings**, choose your OAC, viewer protocol = Redirect HTTP to HTTPS, cache policy = CachingOptimized, default root object = `index.html`. After creation, add **Error pages** for 403 and 404 -> `/index.html` with 200.

### Step 6: Allow CloudFront to read the bucket

`bucket-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontOAC",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::WEB_BUCKET/*",
    "Condition": { "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DIST_ID" } }
  }]
}
```

```bash
sed -e "s/WEB_BUCKET/$WEB_BUCKET/" -e "s/ACCOUNT_ID/$ACCOUNT_ID/" -e "s/DIST_ID/$DIST_ID/" \
  bucket-policy.json > bucket-policy.final.json
aws s3api put-bucket-policy --bucket $WEB_BUCKET --policy file://bucket-policy.final.json
```

### Step 7: Wait and test

```bash
aws cloudfront wait distribution-deployed --id $DIST_ID   # can take several minutes
curl -I https://$DIST_DOMAIN/
curl -sI https://$WEB_BUCKET.s3.$AWS_REGION.amazonaws.com/index.html | head -1
```

**What you should see:**

- `https://<DIST_DOMAIN>/` returns `HTTP/2 200` and the page loads in a browser.
- Repeated requests show `x-cache: Hit from cloudfront`.
- Requesting the S3 URL directly (`https://<bucket>.s3.<region>.amazonaws.com/index.html`) returns **403 Access Denied**. That proves the bucket is private.
- A deep link like `https://<DIST_DOMAIN>/some/route` returns the app (SPA fallback).

### Step 8: Deploy an update

```bash
# change src/App.tsx, then:
npm run build
aws s3 sync dist/ s3://$WEB_BUCKET/ --delete --exclude index.html --cache-control "public,max-age=31536000,immutable"
aws s3 cp dist/index.html s3://$WEB_BUCKET/index.html --cache-control "no-cache" --content-type "text/html"
# usually no invalidation needed because index.html is no-cache and assets are hashed.
# If you must: aws cloudfront create-invalidation --distribution-id $DIST_ID --paths "/index.html"
```

### Optional: custom domain

1. Request a certificate in **us-east-1** (required for CloudFront): `aws acm request-certificate --domain-name www.example.com --validation-method DNS --region us-east-1`, then add the validation CNAME (one click if the domain is in Route 53).
2. Edit the distribution: add the **alternate domain name** and select the certificate.
3. Route 53: create an **alias A/AAAA** record to the distribution.

### Likely problems and fixes

| Symptom | Cause and fix |
|---|---|
| 403 AccessDenied from CloudFront for every file | Bucket policy missing or wrong distribution ARN/account; OAC not attached to the origin; origin domain uses the S3 **website** endpoint (OAC needs the REST endpoint `bucket.s3.region.amazonaws.com`). |
| 403 only for deep links | Missing custom error responses for 403/404 -> `/index.html` 200. |
| Old version still shown after deploy | `index.html` cached: upload it with `no-cache`, or invalidate `/index.html`. Browser cache: hard refresh. |
| `InvalidViewerCertificate` | Certificate not in `us-east-1`, or it does not cover the alternate domain name. |
| Files download instead of rendering | Wrong `Content-Type` metadata; `aws s3 sync` usually guesses correctly; set it explicitly for `index.html`. |


---

## 4. Project (c): Containerised API on ECS Fargate + ALB + RDS

**Goal:** a production-shaped (but small) deployment of a containerised API.

```
                         Internet
                            |
                  ALB (public subnets, alb-sg: 80 from 0.0.0.0/0)
                            |
            ECS Fargate service "api" (private subnets, app-sg: 3000 from alb-sg)
                 |   logs -> CloudWatch Logs /ecs/sbfelab-api
                 |   secrets (DB user/password) <- Secrets Manager (RDS-managed secret)
                 v
            RDS MySQL (private subnets, db-sg: 3306 from app-sg), encrypted, not public
   Image: ECR repository sbfelab-api. Outbound for image pulls: NAT Gateway (+ S3 gateway endpoint).
```

We use **Node.js + MySQL** for the main path because it is the shortest code. A **.NET** variant of the API is given too. (RDS for SQL Server works the same way; only the engine, port 1433 and driver change.)

### Step 1: Create the VPC (console wizard)

Console: **VPC -> Create VPC -> VPC and more**:

- Name tag auto-generation: `sbfelab`
- IPv4 CIDR: `10.30.0.0/16`
- Number of AZs: **2**
- Public subnets: **2**, Private subnets: **2**
- NAT gateways: **In 1 AZ** (cheaper for a lab; production would use 1 per AZ)
- VPC endpoints: **S3 Gateway**
- DNS hostnames and DNS resolution: enabled
- Create.

**What you should see:** a preview diagram with 2 public and 2 private subnets, route tables, an Internet Gateway, a NAT Gateway and an S3 endpoint; then "Success".

Capture the IDs:

```bash
export VPC_ID=$(aws ec2 describe-vpcs --filters "Name=tag:Name,Values=sbfelab-vpc" --query "Vpcs[0].VpcId" --output text)
export PUB_SUBNETS=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*public*" \
  --query "Subnets[].SubnetId" --output text | tr '\t' ',')
export PRIV_SUBNETS=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*" \
  --query "Subnets[].SubnetId" --output text | tr '\t' ',')
echo $VPC_ID $PUB_SUBNETS $PRIV_SUBNETS
```

**What you should see:** one VPC ID and two comma-separated subnet IDs for each list.

### Step 2: Security groups

```bash
export ALB_SG=$(aws ec2 create-security-group --group-name ${PREFIX}-alb-sg --description "ALB" \
  --vpc-id $VPC_ID --query GroupId --output text)
export APP_SG=$(aws ec2 create-security-group --group-name ${PREFIX}-app-sg --description "ECS tasks" \
  --vpc-id $VPC_ID --query GroupId --output text)
export DB_SG=$(aws ec2 create-security-group --group-name ${PREFIX}-db-sg --description "RDS" \
  --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $APP_SG --protocol tcp --port 3000 --source-group $ALB_SG
aws ec2 authorize-security-group-ingress --group-id $DB_SG  --protocol tcp --port 3306 --source-group $APP_SG
```

Note the chain: internet -> ALB -> tasks -> database. Nothing else can reach the tasks or the database.

### Step 3: Create the RDS database

```bash
aws rds create-db-subnet-group --db-subnet-group-name ${PREFIX}-db-subnets \
  --db-subnet-group-description "sbfelab private subnets" \
  --subnet-ids $(echo $PRIV_SUBNETS | tr ',' ' ')

aws rds create-db-instance \
  --db-instance-identifier ${PREFIX}-mysql \
  --engine mysql \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 \
  --master-username appadmin \
  --manage-master-user-password \
  --db-name appdb \
  --db-subnet-group-name ${PREFIX}-db-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --storage-encrypted \
  --backup-retention-period 1 \
  --no-multi-az \
  --tags Key=project,Value=sbfelab
```

`--manage-master-user-password` makes RDS create and store the master password in **Secrets Manager** (it never appears in your terminal). Production would add `--multi-az` and `--deletion-protection`.

This takes several minutes. Continue with steps 4-6 meanwhile, then:

```bash
aws rds wait db-instance-available --db-instance-identifier ${PREFIX}-mysql
export DB_HOST=$(aws rds describe-db-instances --db-instance-identifier ${PREFIX}-mysql \
  --query "DBInstances[0].Endpoint.Address" --output text)
export DB_SECRET_ARN=$(aws rds describe-db-instances --db-instance-identifier ${PREFIX}-mysql \
  --query "DBInstances[0].MasterUserSecret.SecretArn" --output text)
echo $DB_HOST $DB_SECRET_ARN
```

**What you should see:** an endpoint like `sbfelab-mysql.abc123xyz.eu-west-1.rds.amazonaws.com` and a secret ARN starting `arn:aws:secretsmanager:...:secret:rds!db-...`.

### Step 4: Write the API

```
sbfelab-api/
  package.json
  server.js
  Dockerfile
  .dockerignore
```

`package.json`:

```json
{
  "name": "sbfelab-api",
  "version": "1.0.0",
  "type": "module",
  "main": "server.js",
  "scripts": { "start": "node server.js" },
  "dependencies": {
    "express": "^4.21.0",
    "mysql2": "^3.11.0"
  }
}
```

`server.js`:

```js
import express from 'express';
import mysql from 'mysql2/promise';

const app = express();
app.use(express.json());

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'appdb',
  ssl: { rejectUnauthorized: false },   // lab only: encrypt in transit; use the RDS CA bundle in production
  connectionLimit: 5
});

const log = (level, msg, extra = {}) =>
  console.log(JSON.stringify({ time: new Date().toISOString(), level, msg, ...extra }));

app.get('/health', (_req, res) => res.json({ status: 'ok' }));   // no DB call: keeps health checks cheap

app.get('/db', async (_req, res) => {
  try {
    const [rows] = await pool.query('SELECT NOW() AS now, VERSION() AS version');
    res.json(rows[0]);
  } catch (err) {
    log('error', 'db check failed', { error: err.message });
    res.status(500).json({ error: 'database unavailable' });
  }
});

app.post('/items', async (req, res) => {
  const name = String(req.body?.name ?? '').slice(0, 100);
  if (!name) return res.status(400).json({ error: 'name is required' });
  const [result] = await pool.execute('INSERT INTO items (name) VALUES (?)', [name]);
  res.status(201).json({ id: result.insertId, name });
});

app.get('/items', async (_req, res) => {
  const [rows] = await pool.query('SELECT id, name, created_at FROM items ORDER BY id DESC LIMIT 20');
  res.json(rows);
});

app.get('/ingested', async (_req, res) => {   // used by project (d)
  try {
    const [rows] = await pool.query(
      'SELECT file_key, COUNT(*) AS row_count, MAX(loaded_at) AS loaded_at FROM ingested_rows GROUP BY file_key ORDER BY loaded_at DESC LIMIT 20'
    );
    res.json(rows);
  } catch {
    res.json([]);
  }
});

async function init() {
  await pool.query(`CREATE TABLE IF NOT EXISTS items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)`);
}

const port = Number(process.env.PORT || 3000);
init()
  .catch((err) => log('error', 'init failed', { error: err.message }))
  .finally(() => {
    const server = app.listen(port, () => log('info', 'listening', { port }));
    server.keepAliveTimeout = 65_000;   // longer than the ALB idle timeout (60 s) to avoid 502s
    process.on('SIGTERM', () => {       // ECS sends SIGTERM before stopping a task
      log('info', 'SIGTERM received, shutting down');
      server.close(() => pool.end().then(() => process.exit(0)));
    });
  });
```

`Dockerfile`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY server.js ./
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

`.dockerignore`:

```
node_modules
npm-debug.log
```

Run `npm install` once locally to create `package-lock.json` (optional but recommended).

#### .NET variant (optional)

A minimal API with `MySqlConnector` (`dotnet new web -n SbfeLabApi`, `dotnet add package MySqlConnector`):

```csharp
using MySqlConnector;

var builder = WebApplication.CreateBuilder(args);
var cs = new MySqlConnectionStringBuilder
{
    Server = Environment.GetEnvironmentVariable("DB_HOST"),
    UserID = Environment.GetEnvironmentVariable("DB_USER"),
    Password = Environment.GetEnvironmentVariable("DB_PASSWORD"),
    Database = Environment.GetEnvironmentVariable("DB_NAME") ?? "appdb",
    SslMode = MySqlSslMode.Required
}.ConnectionString;

var app = builder.Build();
app.MapGet("/health", () => Results.Ok(new { status = "ok" }));
app.MapGet("/db", async () =>
{
    await using var conn = new MySqlConnection(cs);
    await conn.OpenAsync();
    await using var cmd = new MySqlCommand("SELECT NOW()", conn);
    return Results.Ok(new { now = await cmd.ExecuteScalarAsync() });
});
app.Run("http://0.0.0.0:3000");
```

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /out .
EXPOSE 3000
ENTRYPOINT ["dotnet", "SbfeLabApi.dll"]
```

Everything else in this project stays the same (port 3000, `/health`).

### Step 5: Build and push the image to ECR

```bash
aws ecr create-repository --repository-name ${PREFIX}-api \
  --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true \
  --tags Key=project,Value=sbfelab
export REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY

cd sbfelab-api
docker build --platform linux/amd64 -t $REGISTRY/${PREFIX}-api:1.0.0 .
docker push $REGISTRY/${PREFIX}-api:1.0.0
cd ..
```

`--platform linux/amd64` matters on Apple silicon Macs: the task definition below runs on x86-64. (To use Graviton, build `linux/arm64` and set `cpuArchitecture` to `ARM64`.)

**What you should see:** `1.0.0: digest: sha256:... size: ...`. In the console, **ECR -> Repositories -> sbfelab-api** shows the image and, after a short while, scan results.

### Step 6: IAM roles and log group

Trust policy for ECS tasks, `ecs-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ecs-tasks.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
# Execution role: used by ECS to pull the image, write logs and read the secret
aws iam create-role --role-name ${PREFIX}-exec-role --assume-role-policy-document file://ecs-trust.json
aws iam attach-role-policy --role-name ${PREFIX}-exec-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

cat > exec-secrets.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "$DB_SECRET_ARN"
  }]
}
EOF
aws iam put-role-policy --role-name ${PREFIX}-exec-role --policy-name read-db-secret \
  --policy-document file://exec-secrets.json

# Task role: used by the application code (empty for now; project (d) adds S3/SQS permissions)
aws iam create-role --role-name ${PREFIX}-task-role --assume-role-policy-document file://ecs-trust.json

aws logs create-log-group --log-group-name /ecs/${PREFIX}-api
aws logs put-retention-policy --log-group-name /ecs/${PREFIX}-api --retention-in-days 7
```

(If `DB_SECRET_ARN` is still empty because RDS is creating, finish step 3's wait first and then run the `exec-secrets.json` part.)

### Step 7: Register the task definition

`taskdef.json` (placeholders filled by `envsubst` below):

```json
{
  "family": "${PREFIX}-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/${PREFIX}-exec-role",
  "taskRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/${PREFIX}-task-role",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "${REGISTRY}/${PREFIX}-api:1.0.0",
      "essential": true,
      "portMappings": [{ "containerPort": 3000, "protocol": "tcp" }],
      "environment": [
        { "name": "DB_HOST", "value": "${DB_HOST}" },
        { "name": "DB_NAME", "value": "appdb" },
        { "name": "PORT", "value": "3000" }
      ],
      "secrets": [
        { "name": "DB_USER", "valueFrom": "${DB_SECRET_ARN}:username::" },
        { "name": "DB_PASSWORD", "valueFrom": "${DB_SECRET_ARN}:password::" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/${PREFIX}-api",
          "awslogs-region": "${AWS_REGION}",
          "awslogs-stream-prefix": "api"
        }
      }
    }
  ]
}
```

The `:username::` and `:password::` suffixes pick individual JSON keys out of the RDS-managed secret.

```bash
export PREFIX ACCOUNT_ID REGISTRY DB_HOST DB_SECRET_ARN AWS_REGION
envsubst < taskdef.json > taskdef.final.json     # envsubst comes with gettext (available in Git Bash/WSL)
aws ecs register-task-definition --cli-input-json file://taskdef.final.json \
  --query "taskDefinition.taskDefinitionArn"
```

**What you should see:** `arn:aws:ecs:eu-west-1:123456789012:task-definition/sbfelab-api:1`.

### Step 8: Cluster, load balancer, target group, listener

```bash
aws ecs create-cluster --cluster-name ${PREFIX}-cluster \
  --settings name=containerInsights,value=enhanced --tags key=project,value=sbfelab

export ALB_ARN=$(aws elbv2 create-load-balancer --name ${PREFIX}-alb --type application \
  --subnets $(echo $PUB_SUBNETS | tr ',' ' ') --security-groups $ALB_SG \
  --tags Key=project,Value=sbfelab \
  --query "LoadBalancers[0].LoadBalancerArn" --output text)
export ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
  --query "LoadBalancers[0].DNSName" --output text)

export TG_ARN=$(aws elbv2 create-target-group --name ${PREFIX}-api-tg \
  --protocol HTTP --port 3000 --vpc-id $VPC_ID --target-type ip \
  --health-check-path /health --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 3 \
  --query "TargetGroups[0].TargetGroupArn" --output text)
aws elbv2 modify-target-group-attributes --target-group-arn $TG_ARN \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
```

For a real deployment you would add an **HTTPS:443 listener** with an ACM certificate for your domain and make port 80 redirect to 443. This lab uses HTTP to avoid needing a domain.

### Step 9: Create the ECS service

```bash
aws ecs create-service \
  --cluster ${PREFIX}-cluster \
  --service-name api \
  --task-definition ${PREFIX}-api \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PRIV_SUBNETS],securityGroups=[$APP_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$TG_ARN,containerName=api,containerPort=3000" \
  --health-check-grace-period-seconds 30 \
  --deployment-configuration "minimumHealthyPercent=100,maximumPercent=200,deploymentCircuitBreaker={enable=true,rollback=true}" \
  --enable-execute-command \
  --tags key=project,value=sbfelab

aws ecs wait services-stable --cluster ${PREFIX}-cluster --services api
```

**What you should see:** the wait returns after a few minutes. In the console, **ECS -> Clusters -> sbfelab-cluster -> Services -> api** shows 2/2 tasks running; **EC2 -> Target groups -> sbfelab-api-tg -> Targets** shows 2 healthy IP targets in different AZs.

### Step 10: Test

```bash
curl http://$ALB_DNS/health
curl http://$ALB_DNS/db
curl -X POST http://$ALB_DNS/items -H "Content-Type: application/json" -d '{"name":"first item"}'
curl http://$ALB_DNS/items
```

**What you should see:**

```json
{"status":"ok"}
{"now":"2026-12-09T10:15:00.000Z","version":"8.4.x"}
{"id":1,"name":"first item"}
[{"id":1,"name":"first item","created_at":"2026-12-09T10:15:02.000Z"}]
```

Look at the logs:

```bash
aws logs tail /ecs/${PREFIX}-api --follow
```

Logs Insights (console: **CloudWatch -> Logs Insights**, select `/ecs/sbfelab-api`):

```
fields @timestamp, level, msg, error
| sort @timestamp desc
| limit 20
```

Prove resilience: stop one task and watch ECS replace it while the API keeps answering.

```bash
TASK=$(aws ecs list-tasks --cluster ${PREFIX}-cluster --service-name api --query "taskArns[0]" --output text)
aws ecs stop-task --cluster ${PREFIX}-cluster --task $TASK --reason "resilience test"
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code}\n" http://$ALB_DNS/health; sleep 2; done
```

You should see only `200`s while ECS starts a replacement.

Get a shell inside a running container (ECS Exec; requires the Session Manager plugin for the CLI and SSM permissions on the **task role**; add `AmazonSSMManagedInstanceCore`-like permissions or the specific `ssmmessages:*` actions):

```bash
aws iam put-role-policy --role-name ${PREFIX}-task-role --policy-name ecs-exec --policy-document '{
  "Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":[
  "ssmmessages:CreateControlChannel","ssmmessages:CreateDataChannel",
  "ssmmessages:OpenControlChannel","ssmmessages:OpenDataChannel"],"Resource":"*"}]}'
# new tasks pick up the permission; force a redeploy:
aws ecs update-service --cluster ${PREFIX}-cluster --service api --force-new-deployment
aws ecs execute-command --cluster ${PREFIX}-cluster --task <task-arn> --container api --interactive --command "/bin/sh"
```

### Step 11 (optional): Auto scaling and an alarm

```bash
aws application-autoscaling register-scalable-target --service-namespace ecs \
  --resource-id service/${PREFIX}-cluster/api --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 --max-capacity 4

aws application-autoscaling put-scaling-policy --service-namespace ecs \
  --resource-id service/${PREFIX}-cluster/api --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration \
  '{"TargetValue":60,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"}}'

aws sns create-topic --name ${PREFIX}-alerts
aws sns subscribe --topic-arn arn:aws:sns:$AWS_REGION:$ACCOUNT_ID:${PREFIX}-alerts --protocol email --notification-endpoint you@example.com

aws cloudwatch put-metric-alarm --alarm-name ${PREFIX}-alb-5xx \
  --namespace AWS/ApplicationELB --metric-name HTTPCode_Target_5XX_Count \
  --dimensions Name=LoadBalancer,Value=$(echo $ALB_ARN | cut -d/ -f2-4) \
  --statistic Sum --period 60 --evaluation-periods 3 --datapoints-to-alarm 2 \
  --threshold 5 --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:$AWS_REGION:$ACCOUNT_ID:${PREFIX}-alerts
```

(Confirm the SNS email subscription from your inbox.)

### Likely problems and fixes

| Symptom (where you see it) | Cause | Fix |
|---|---|---|
| Task stops with `ResourceInitializationError: unable to pull secrets or registry auth` (ECS -> task -> Stopped reason) | Execution role lacks `secretsmanager:GetSecretValue` on the secret, or tasks have no network path to ECR/Secrets Manager | Check the inline policy uses the exact secret ARN; confirm private subnets route `0.0.0.0/0` to the NAT Gateway (or add interface endpoints for `ecr.api`, `ecr.dkr`, `secretsmanager`, `logs` plus the S3 gateway endpoint) |
| `CannotPullContainerError` | Wrong image URI/tag, or no network path | Compare the URI with ECR; check NAT/endpoints |
| Container exits immediately, logs show `exec format error` | Image built for ARM, task runs on x86 (or vice versa) | Rebuild with `--platform linux/amd64` or set `cpuArchitecture` to match |
| Targets `unhealthy`, tasks keep restarting | App SG does not allow port 3000 from the ALB SG; wrong health check path/port; app slow to start | Fix SG rule; health path `/health`; raise `--health-check-grace-period-seconds` |
| ALB returns **503** | No healthy targets registered | See above; check target group targets |
| ALB returns **502** intermittently | App closes keep-alive connections before ALB does | `server.keepAliveTimeout` > 60 s (done in code) |
| `/db` returns 500, logs show `ETIMEDOUT` | DB SG does not allow 3306 from the app SG, or DB in wrong subnets | Fix `db-sg` inbound rule |
| Logs show `Access denied for user` | Wrong secret keys mapping or old password cached after rotation | Check `:username::`/`:password::`; force a new deployment after rotation |
| No logs at all | Log group name/Region mismatch, or execution role missing logs permissions | Create the exact log group; managed policy `AmazonECSTaskExecutionRolePolicy` covers logs |
| `InvalidParameterException: subnets cannot be empty` | Shell variable not set (new terminal) | Re-run the exports from step 1 |


---

## 5. Project (d): Event-driven file ingestion with SQS and a DLQ

**Goal:** reproduce, in miniature, the bank-file ingestion pattern from File 05: a CSV dropped into S3 triggers an event into SQS; a worker on ECS reads it, validates it, loads the rows into the RDS database from project (c) idempotently; bad files end up in a dead-letter queue with an alarm.

```
 aws s3 cp file.csv --> S3 bucket (incoming/*.csv) --ObjectCreated--> SQS ingest queue --(3 failures)--> SQS DLQ
                                                                          |                                  |
                                                         ECS service "worker" (long polling)          CloudWatch alarm -> SNS email
                                                          - idempotency (processed_files PK)
                                                          - validate CSV
                                                          - insert rows in one transaction
                                                                          |
                                                                   RDS MySQL (from project c)
                                                         API GET /ingested shows loaded files
```

Prerequisite: project (c) is running (VPC, cluster, RDS, roles, ALB).

### Step 1: Bucket and queues

```bash
export INGEST_BUCKET=${PREFIX}-ingest-${ACCOUNT_ID}
aws s3api create-bucket --bucket $INGEST_BUCKET --region $AWS_REGION \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --bucket $INGEST_BUCKET --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

export DLQ_URL=$(aws sqs create-queue --queue-name ${PREFIX}-ingest-dlq \
  --attributes MessageRetentionPeriod=1209600 --query QueueUrl --output text)
export DLQ_ARN=$(aws sqs get-queue-attributes --queue-url $DLQ_URL --attribute-names QueueArn \
  --query Attributes.QueueArn --output text)

cat > queue-attrs.json <<EOF
{
  "VisibilityTimeout": "120",
  "ReceiveMessageWaitTimeSeconds": "20",
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"$DLQ_ARN\",\"maxReceiveCount\":\"3\"}"
}
EOF
export QUEUE_URL=$(aws sqs create-queue --queue-name ${PREFIX}-ingest \
  --attributes file://queue-attrs.json --query QueueUrl --output text)
export QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL --attribute-names QueueArn \
  --query Attributes.QueueArn --output text)
echo $QUEUE_URL $DLQ_URL
```

Why these values: visibility timeout (120 s) is longer than the time to process a small file; long polling (20 s) avoids empty receives; after 3 failed attempts a message moves to the DLQ; the DLQ keeps messages 14 days so you have time to investigate.

### Step 2: Allow S3 to send to the queue, then add the notification

`queue-policy.json`:

```bash
cat > queue-policy.json <<EOF
{
  "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"AllowS3\",\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"s3.amazonaws.com\"},\"Action\":\"sqs:SendMessage\",\"Resource\":\"$QUEUE_ARN\",\"Condition\":{\"ArnEquals\":{\"aws:SourceArn\":\"arn:aws:s3:::$INGEST_BUCKET\"},\"StringEquals\":{\"aws:SourceAccount\":\"$ACCOUNT_ID\"}}}]}"
}
EOF
aws sqs set-queue-attributes --queue-url $QUEUE_URL --attributes file://queue-policy.json

cat > notification.json <<EOF
{
  "QueueConfigurations": [{
    "Id": "csv-to-ingest-queue",
    "QueueArn": "$QUEUE_ARN",
    "Events": ["s3:ObjectCreated:*"],
    "Filter": { "Key": { "FilterRules": [
      { "Name": "prefix", "Value": "incoming/" },
      { "Name": "suffix", "Value": ".csv" }
    ]}}
  }]
}
EOF
aws s3api put-bucket-notification-configuration --bucket $INGEST_BUCKET \
  --notification-configuration file://notification.json
```

**What you should see:** no error. S3 immediately sends an `s3:TestEvent` message to the queue to verify access. Check:

```bash
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 5 --query "Messages[0].Body" --output text
```

You see a body containing `"Event":"s3:TestEvent"`. (Receiving it here makes it invisible for 120 s; the worker will delete test events later.)

If you get `Unable to validate the following destination configurations`, the queue policy is wrong (bucket ARN or account) or the queue uses a customer managed KMS key that does not allow S3.

### Step 3: Give the worker permissions

The worker uses the **task role** (the application identity):

```bash
cat > worker-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::$INGEST_BUCKET/incoming/*" },
    { "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:ChangeMessageVisibility", "sqs:GetQueueAttributes"],
      "Resource": "$QUEUE_ARN" }
  ]
}
EOF
aws iam put-role-policy --role-name ${PREFIX}-task-role --policy-name ingest-worker \
  --policy-document file://worker-policy.json
```

(In a real system the API and worker would each have their **own** task role. We reuse one role here to keep the lab short; mention this trade-off in interviews.)

### Step 4: Write the worker

```
sbfelab-worker/
  package.json
  worker.js
  Dockerfile
```

`package.json`:

```json
{
  "name": "sbfelab-worker",
  "version": "1.0.0",
  "type": "module",
  "main": "worker.js",
  "dependencies": {
    "@aws-sdk/client-s3": "^3.700.0",
    "@aws-sdk/client-sqs": "^3.700.0",
    "mysql2": "^3.11.0"
  }
}
```

`worker.js`:

```js
import { SQSClient, ReceiveMessageCommand, DeleteMessageCommand } from '@aws-sdk/client-sqs';
import { S3Client, GetObjectCommand } from '@aws-sdk/client-s3';
import mysql from 'mysql2/promise';

const sqs = new SQSClient({});
const s3 = new S3Client({});
const QueueUrl = process.env.QUEUE_URL;
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'appdb',
  ssl: { rejectUnauthorized: false },
  connectionLimit: 3
});

let running = true;
process.on('SIGTERM', () => { running = false; log('info', 'SIGTERM: finishing current batch'); });

function log(level, msg, extra = {}) {
  console.log(JSON.stringify({ time: new Date().toISOString(), level, msg, ...extra }));
}

class PermanentError extends Error {}

async function init() {
  await pool.query(`CREATE TABLE IF NOT EXISTS processed_files (
      bucket VARCHAR(255) NOT NULL, file_key VARCHAR(700) NOT NULL, etag VARCHAR(100) NOT NULL,
      processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      PRIMARY KEY (bucket, file_key, etag))`);
  await pool.query(`CREATE TABLE IF NOT EXISTS ingested_rows (
      id BIGINT AUTO_INCREMENT PRIMARY KEY, file_key VARCHAR(700) NOT NULL,
      account_id VARCHAR(50) NOT NULL, amount DECIMAL(18,2) NOT NULL, value_date DATE NOT NULL,
      loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)`);
}

function parseCsv(text) {
  const lines = text.split(/\r?\n/).filter((l) => l.trim() !== '');
  const header = lines.shift()?.trim().toLowerCase();
  if (header !== 'account_id,amount,value_date') {
    throw new PermanentError(`unexpected header: ${header}`);
  }
  return lines.map((line, i) => {
    const [accountId, amount, valueDate] = line.split(',').map((s) => s.trim());
    if (!accountId || Number.isNaN(Number(amount)) || !/^\d{4}-\d{2}-\d{2}$/.test(valueDate ?? '')) {
      throw new PermanentError(`invalid row ${i + 2}`);
    }
    return [accountId, Number(amount), valueDate];
  });
}

async function processRecord(record) {
  const bucket = record.s3.bucket.name;
  const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, ' ')); // keys arrive URL-encoded
  const etag = record.s3.object.eTag;

  const obj = await s3.send(new GetObjectCommand({ Bucket: bucket, Key: key }));
  const rows = parseCsv(await obj.Body.transformToString());

  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    try {
      await conn.execute('INSERT INTO processed_files (bucket, file_key, etag) VALUES (?, ?, ?)', [bucket, key, etag]);
    } catch (err) {
      if (err.code === 'ER_DUP_ENTRY') {          // idempotency: already loaded this exact object version
        await conn.rollback();
        log('info', 'duplicate, skipping', { key, etag });
        return;
      }
      throw err;
    }
    for (const [accountId, amount, valueDate] of rows) {
      await conn.execute(
        'INSERT INTO ingested_rows (file_key, account_id, amount, value_date) VALUES (?, ?, ?, ?)',
        [key, accountId, amount, valueDate]
      );
    }
    await conn.commit();
    log('info', 'file loaded', { key, rows: rows.length });
  } catch (err) {
    await conn.rollback();
    throw err;
  } finally {
    conn.release();
  }
}

async function handleMessage(message) {
  const body = JSON.parse(message.Body);
  if (body.Event === 's3:TestEvent') return; // S3's configuration check message
  for (const record of body.Records ?? []) {
    await processRecord(record);
  }
}

async function main() {
  await init();
  log('info', 'worker started', { QueueUrl });
  while (running) {
    const { Messages = [] } = await sqs.send(
      new ReceiveMessageCommand({ QueueUrl, MaxNumberOfMessages: 5, WaitTimeSeconds: 20 })
    );
    for (const m of Messages) {
      try {
        await handleMessage(m);
        await sqs.send(new DeleteMessageCommand({ QueueUrl, ReceiptHandle: m.ReceiptHandle }));
      } catch (err) {
        // Lab behaviour: leave the message so it is retried and, after maxReceiveCount, lands in the DLQ.
        // Production: for PermanentError, record a REJECTED status, notify, and delete the message instead.
        log('error', 'processing failed', {
          messageId: m.MessageId,
          permanent: err instanceof PermanentError,
          error: err.message
        });
      }
    }
  }
  await pool.end();
}

main().catch((err) => {
  log('error', 'fatal', { error: err.message });
  process.exit(1);
});
```

`Dockerfile`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY worker.js ./
USER node
CMD ["node", "worker.js"]
```

Build and push:

```bash
aws ecr create-repository --repository-name ${PREFIX}-worker --image-tag-mutability IMMUTABLE \
  --tags Key=project,Value=sbfelab
cd sbfelab-worker
docker build --platform linux/amd64 -t $REGISTRY/${PREFIX}-worker:1.0.0 .
docker push $REGISTRY/${PREFIX}-worker:1.0.0
cd ..
aws logs create-log-group --log-group-name /ecs/${PREFIX}-worker
aws logs put-retention-policy --log-group-name /ecs/${PREFIX}-worker --retention-in-days 7
```

### Step 5: Task definition and service for the worker

`worker-taskdef.json`:

```json
{
  "family": "${PREFIX}-worker",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/${PREFIX}-exec-role",
  "taskRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/${PREFIX}-task-role",
  "containerDefinitions": [{
    "name": "worker",
    "image": "${REGISTRY}/${PREFIX}-worker:1.0.0",
    "essential": true,
    "stopTimeout": 60,
    "environment": [
      { "name": "QUEUE_URL", "value": "${QUEUE_URL}" },
      { "name": "DB_HOST", "value": "${DB_HOST}" },
      { "name": "DB_NAME", "value": "appdb" }
    ],
    "secrets": [
      { "name": "DB_USER", "valueFrom": "${DB_SECRET_ARN}:username::" },
      { "name": "DB_PASSWORD", "valueFrom": "${DB_SECRET_ARN}:password::" }
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/${PREFIX}-worker",
        "awslogs-region": "${AWS_REGION}",
        "awslogs-stream-prefix": "worker"
      }
    }
  }]
}
```

```bash
export QUEUE_URL
envsubst < worker-taskdef.json > worker-taskdef.final.json
aws ecs register-task-definition --cli-input-json file://worker-taskdef.final.json --query taskDefinition.revision

aws ecs create-service --cluster ${PREFIX}-cluster --service-name worker \
  --task-definition ${PREFIX}-worker --desired-count 1 --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PRIV_SUBNETS],securityGroups=[$APP_SG],assignPublicIp=DISABLED}" \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true}" \
  --tags key=project,value=sbfelab
aws ecs wait services-stable --cluster ${PREFIX}-cluster --services worker
aws logs tail /ecs/${PREFIX}-worker --follow
```

**What you should see:** a log line `{"level":"info","msg":"worker started",...}`. The worker reuses `app-sg`, which the database already trusts, and reaches SQS and S3 through the NAT Gateway (or the S3 gateway endpoint for S3).

### Step 6: Test the happy path

```bash
cat > good.csv <<'EOF'
account_id,amount,value_date
ACC-001,1500.25,2026-12-01
ACC-002,-200.00,2026-12-02
ACC-003,99.99,2026-12-03
EOF
aws s3 cp good.csv s3://$INGEST_BUCKET/incoming/bank-0042/good.csv
sleep 30
curl http://$ALB_DNS/ingested
```

**What you should see:** the worker log shows `file loaded` with `rows: 3`, and the API returns:

```json
[{"file_key":"incoming/bank-0042/good.csv","row_count":3,"loaded_at":"2026-12-09T11:00:05.000Z"}]
```

### Step 7: Test idempotency

Send the same event again by re-delivering a copy of the message (simulating an at-least-once duplicate). The easiest way is to copy the object onto itself with the same content, which creates a new event with the same ETag:

```bash
aws s3 cp s3://$INGEST_BUCKET/incoming/bank-0042/good.csv s3://$INGEST_BUCKET/incoming/bank-0042/good.csv \
  --metadata-directive REPLACE --metadata retry=1
sleep 30
curl http://$ALB_DNS/ingested
```

**What you should see:** the worker logs `duplicate, skipping` (same bucket, key and ETag), and the row count stays 3. (If you upload a file with **different content** under the same key, the ETag changes and it is treated as a new version: a business decision you would make explicitly in a real system.)

### Step 8: Test the DLQ

```bash
printf 'wrong,header\n1,2\n' > bad.csv
aws s3 cp bad.csv s3://$INGEST_BUCKET/incoming/bank-0042/bad.csv
```

The worker fails with `unexpected header` (logged with `permanent: true`). The message becomes visible again after 120 s and is retried; after 3 receives SQS moves it to the DLQ (this takes a few minutes).

```bash
aws sqs get-queue-attributes --queue-url $DLQ_URL --attribute-names ApproximateNumberOfMessages
```

**What you should see:** `"ApproximateNumberOfMessages": "1"`.

Create the alarm you would have in production:

```bash
aws cloudwatch put-metric-alarm --alarm-name ${PREFIX}-ingest-dlq-not-empty \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=${PREFIX}-ingest-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 --threshold 0 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:$AWS_REGION:$ACCOUNT_ID:${PREFIX}-alerts
```

Inspect the poison message and redrive after a fix:

```bash
aws sqs receive-message --queue-url $DLQ_URL --query "Messages[0].Body" --output text
# after fixing the code or the file, move DLQ messages back to the source queue:
aws sqs start-message-move-task --source-arn $DLQ_ARN --destination-arn $QUEUE_ARN
```

Look at the pipeline in Logs Insights (`/ecs/sbfelab-worker`):

```
fields @timestamp, level, msg, key, rows, error, permanent
| filter level = "error" or msg = "file loaded"
| sort @timestamp desc
| limit 50
```

### Step 9 (optional): Scale workers on queue depth

Step scaling based on the number of visible messages:

```bash
aws application-autoscaling register-scalable-target --service-namespace ecs \
  --resource-id service/${PREFIX}-cluster/worker --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 1 --max-capacity 4

POLICY_ARN=$(aws application-autoscaling put-scaling-policy --service-namespace ecs \
  --resource-id service/${PREFIX}-cluster/worker --scalable-dimension ecs:service:DesiredCount \
  --policy-name scale-out-on-backlog --policy-type StepScaling \
  --step-scaling-policy-configuration '{
    "AdjustmentType": "ChangeInCapacity", "Cooldown": 60, "MetricAggregationType": "Average",
    "StepAdjustments": [
      {"MetricIntervalLowerBound": 0, "MetricIntervalUpperBound": 50, "ScalingAdjustment": 1},
      {"MetricIntervalLowerBound": 50, "ScalingAdjustment": 2}
    ]}' --query PolicyARN --output text)

aws cloudwatch put-metric-alarm --alarm-name ${PREFIX}-ingest-backlog-high \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=${PREFIX}-ingest \
  --statistic Average --period 60 --evaluation-periods 2 --threshold 10 \
  --comparison-operator GreaterThanThreshold --alarm-actions $POLICY_ARN
```

(A matching scale-in policy and alarm for "backlog below 1" completes the loop. Production systems often use target tracking on a custom "backlog per task" metric instead.)

### Likely problems and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Nothing happens after upload | Key not under `incoming/` or not ending in `.csv`; notification not set | `aws s3api get-bucket-notification-configuration --bucket $INGEST_BUCKET` |
| Worker logs `AccessDenied` on `GetObject` | Task role policy missing or wrong bucket/prefix | Fix `worker-policy.json`; new tasks pick up IAM changes within seconds (no redeploy needed for role policy changes) |
| Worker logs `AccessDenied` on `ReceiveMessage` | Wrong queue ARN in policy | Fix and retry |
| `NoSuchKey` for files with spaces | Key not URL-decoded | The code decodes `+` and `%XX`; keep that logic |
| Same file loaded twice | Idempotency check missing or outside the transaction | Keep the processed-files insert in the same transaction as the data |
| Messages go to DLQ immediately | Visibility timeout too short vs processing time, or worker crashing | Raise visibility timeout; check logs |
| Worker cannot reach DB (`ETIMEDOUT`) | Worker uses an SG the DB does not trust | Use `app-sg` or add a rule to `db-sg` |

---

## 6. Project (e): Call Amazon Bedrock from Node.js and .NET

**Goal:** make a first Bedrock call with the **Converse API** using your SSO profile locally, then understand what changes when the call runs in ECS.

### Step 1: Check model access and find a model ID

Console: **Amazon Bedrock -> Model catalog**. Pick an Anthropic Claude model available in your Region. If the console asks you to submit the **Anthropic use-case details** form (one-time per account), do so. Check **Model access** if a model shows as unavailable.

CLI to list Anthropic models and inference profiles:

```bash
aws bedrock list-foundation-models --by-provider anthropic \
  --query "modelSummaries[].{id:modelId,name:modelName,inference:inferenceTypesSupported}" --output table

aws bedrock list-inference-profiles \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'anthropic')].inferenceProfileId" --output table
```

Many current models must be called through an **inference profile ID** (it starts with a geography such as `eu.` or `us.`, or `global.`). Choose one that fits your data residency needs and export it:

```bash
export BEDROCK_MODEL_ID="<inference-profile-id-from-the-list>"
```

Quick CLI test:

```bash
aws bedrock-runtime converse --model-id "$BEDROCK_MODEL_ID" \
  --messages '[{"role":"user","content":[{"text":"In one sentence, what is an SQS dead-letter queue?"}]}]' \
  --inference-config '{"maxTokens":200}' \
  --query "output.message.content[0].text" --output text
```

**What you should see:** a one-sentence explanation.

### Step 2: Node.js (TypeScript-ready JavaScript)

```bash
mkdir bedrock-node && cd bedrock-node
npm init -y
npm install @aws-sdk/client-bedrock-runtime
```

`index.mjs`:

```js
import {
  BedrockRuntimeClient,
  ConverseCommand,
  ConverseStreamCommand
} from '@aws-sdk/client-bedrock-runtime';

const client = new BedrockRuntimeClient({ region: process.env.AWS_REGION });
const modelId = process.env.BEDROCK_MODEL_ID;

const system = [{
  text: 'You help bank users understand data validation errors. Be brief. Never ask for or repeat personal data.'
}];

// 1) Simple request/response
const res = await client.send(new ConverseCommand({
  modelId,
  system,
  messages: [{ role: 'user', content: [{ text: 'A file failed with "invalid date in column value_date". What should the user check?' }] }],
  inferenceConfig: { maxTokens: 400 }
}));
console.log(res.output.message.content.map((b) => b.text ?? '').join(''));
console.log('usage', res.usage, 'stopReason', res.stopReason);

// 2) Streaming (what you would use for a chat UI)
const stream = await client.send(new ConverseStreamCommand({
  modelId,
  system,
  messages: [{ role: 'user', content: [{ text: 'List three common CSV problems in two words each.' }] }],
  inferenceConfig: { maxTokens: 200 }
}));
for await (const event of stream.stream) {
  if (event.contentBlockDelta?.delta?.text) process.stdout.write(event.contentBlockDelta.delta.text);
}
console.log();
```

Run with your SSO profile:

```bash
AWS_PROFILE=lab-admin AWS_REGION=$AWS_REGION BEDROCK_MODEL_ID=$BEDROCK_MODEL_ID node index.mjs
```

**What you should see:** a short answer, a `usage` object with `inputTokens` and `outputTokens`, `stopReason: 'end_turn'`, then a streamed list.

### Step 3: .NET

```bash
dotnet new console -n BedrockDotnet
cd BedrockDotnet
dotnet add package AWSSDK.BedrockRuntime
```

`Program.cs`:

```csharp
using Amazon;
using Amazon.BedrockRuntime;
using Amazon.BedrockRuntime.Model;

var region = RegionEndpoint.GetBySystemName(Environment.GetEnvironmentVariable("AWS_REGION") ?? "eu-west-1");
var modelId = Environment.GetEnvironmentVariable("BEDROCK_MODEL_ID")
              ?? throw new InvalidOperationException("Set BEDROCK_MODEL_ID");

using var client = new AmazonBedrockRuntimeClient(region);   // default credential chain: SSO profile locally, task role on ECS

var request = new ConverseRequest
{
    ModelId = modelId,
    System = [ new SystemContentBlock { Text = "You help bank users understand data validation errors. Be brief." } ],
    Messages =
    [
        new Message
        {
            Role = ConversationRole.User,
            Content = [ new ContentBlock { Text = "A file failed with \"invalid date in column value_date\". What should the user check?" } ]
        }
    ],
    InferenceConfig = new InferenceConfiguration { MaxTokens = 400 }
};

try
{
    var response = await client.ConverseAsync(request);
    foreach (var block in response.Output.Message.Content)
        Console.Write(block.Text);
    Console.WriteLine();
    Console.WriteLine($"Tokens in/out: {response.Usage.InputTokens}/{response.Usage.OutputTokens}, stop: {response.StopReason}");
}
catch (ThrottlingException)
{
    Console.WriteLine("Throttled: retry with backoff or request a quota increase.");
}
catch (AccessDeniedException ex)
{
    Console.WriteLine($"Access denied: check IAM and model access. {ex.Message}");
}
catch (ValidationException ex)
{
    Console.WriteLine($"Validation error (often the model ID needs an inference profile): {ex.Message}");
}
```

```bash
AWS_PROFILE=lab-admin AWS_REGION=$AWS_REGION BEDROCK_MODEL_ID=$BEDROCK_MODEL_ID dotnet run
```

(In PowerShell: `$env:AWS_PROFILE="lab-admin"; $env:AWS_REGION="eu-west-1"; $env:BEDROCK_MODEL_ID="..."; dotnet run`.)

**What you should see:** the answer and a line like `Tokens in/out: 58/112, stop: end_turn`.

### Step 4: Running it in ECS (what changes)

- The code stays the same; credentials come from the **task role**. Add a least-privilege policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
    "Resource": [
      "arn:aws:bedrock:*::foundation-model/anthropic.*",
      "arn:aws:bedrock:*:ACCOUNT_ID:inference-profile/*"
    ]
  }]
}
```

- Keep traffic private with an **interface VPC endpoint** for `bedrock-runtime` (otherwise calls go out through the NAT Gateway).
- Log token usage per request as a metric (cost visibility) and never log prompts containing member data.
- Add retries with backoff for `ThrottlingException` (the SDK retries some automatically).

### Optional: Anthropic's SDK on Bedrock

If you prefer Anthropic's Messages API shape, Anthropic's SDKs include Bedrock clients (for example `AnthropicBedrockMantle` from `@anthropic-ai/bedrock-sdk` in TypeScript, or `AnthropicBedrockMantleClient` from the `Anthropic.Bedrock` NuGet package in .NET), using Claude model IDs with an `anthropic.` prefix such as `anthropic.claude-opus-5-5`. Follow the Anthropic Bedrock documentation for setup; the AWS credentials and IAM ideas above are the same.

### Likely problems and fixes

| Error | Cause | Fix |
|---|---|---|
| `AccessDeniedException: You don't have access to the model` | Use-case form not submitted or model not enabled in this Region; IAM/SCP denies | Check **Model access**; submit the Anthropic form; check IAM and SCPs |
| `ValidationException: Invocation of model ID ... with on-demand throughput isn't supported` | Model must be called via an inference profile | Use an inference profile ID from `list-inference-profiles` |
| `ResourceNotFoundException` / model not found | Wrong Region or ID typo | Use the same Region where you listed models |
| `ThrottlingException` | Tokens/requests per minute quota hit | Backoff and retry; reduce `maxTokens`; request a quota increase; use cross-Region inference |
| `ExpiredTokenException` locally | SSO session expired | `aws sso login --sso-session lab` |
| Works locally, `AccessDenied` in ECS | Task role lacks Bedrock permissions (or permission on the profile but not the underlying model in other Regions) | Add the policy above |

---

## 7. Project (f): Tear everything down

Delete in **dependency order**. Run these in the same terminal with the exports set.

### Step 1: ECS services and cluster

```bash
for SVC in api worker; do
  aws ecs update-service --cluster ${PREFIX}-cluster --service $SVC --desired-count 0 >/dev/null 2>&1
  aws ecs delete-service --cluster ${PREFIX}-cluster --service $SVC --force >/dev/null 2>&1
done
aws ecs wait services-inactive --cluster ${PREFIX}-cluster --services api worker
aws ecs delete-cluster --cluster ${PREFIX}-cluster

# deregister task definitions (inactive revisions do not cost money, but keep things tidy)
for TD in $(aws ecs list-task-definitions --family-prefix ${PREFIX} --query "taskDefinitionArns[]" --output text); do
  aws ecs deregister-task-definition --task-definition $TD >/dev/null
done
```

### Step 2: Load balancer and target group

```bash
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
aws elbv2 delete-target-group --target-group-arn $TG_ARN
```

### Step 3: RDS

```bash
aws rds delete-db-instance --db-instance-identifier ${PREFIX}-mysql \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier ${PREFIX}-mysql
aws rds delete-db-subnet-group --db-subnet-group-name ${PREFIX}-db-subnets
```

The RDS-managed master secret is deleted with the instance. Check for leftover manual snapshots: `aws rds describe-db-snapshots --snapshot-type manual`.

### Step 4: Queues, alarms, topic, buckets

```bash
aws sqs delete-queue --queue-url $QUEUE_URL
aws sqs delete-queue --queue-url $DLQ_URL
aws cloudwatch delete-alarms --alarm-names ${PREFIX}-alb-5xx ${PREFIX}-ingest-dlq-not-empty ${PREFIX}-ingest-backlog-high
aws sns delete-topic --topic-arn arn:aws:sns:$AWS_REGION:$ACCOUNT_ID:${PREFIX}-alerts

aws s3 rm s3://$INGEST_BUCKET --recursive && aws s3api delete-bucket --bucket $INGEST_BUCKET
```

### Step 5: CloudFront and the web bucket

A distribution must be **disabled** before deletion:

```bash
aws cloudfront get-distribution-config --id $DIST_ID > dist-current.json
ETAG=$(jq -r .ETag dist-current.json)
jq '.DistributionConfig.Enabled=false | .DistributionConfig' dist-current.json > dist-disabled.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG --distribution-config file://dist-disabled.json >/dev/null
aws cloudfront wait distribution-deployed --id $DIST_ID
ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query ETag --output text)
aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG

OAC_ETAG=$(aws cloudfront get-origin-access-control --id $OAC_ID --query ETag --output text)
aws cloudfront delete-origin-access-control --id $OAC_ID --if-match $OAC_ETAG

aws s3 rm s3://$WEB_BUCKET --recursive && aws s3api delete-bucket --bucket $WEB_BUCKET
```

(Console alternative: **CloudFront -> select distribution -> Disable**, wait until "Deployed", then **Delete**.)

### Step 6: ECR, logs, IAM roles

```bash
aws ecr delete-repository --repository-name ${PREFIX}-api --force
aws ecr delete-repository --repository-name ${PREFIX}-worker --force
aws logs delete-log-group --log-group-name /ecs/${PREFIX}-api
aws logs delete-log-group --log-group-name /ecs/${PREFIX}-worker

for P in $(aws iam list-role-policies --role-name ${PREFIX}-task-role --query "PolicyNames[]" --output text); do
  aws iam delete-role-policy --role-name ${PREFIX}-task-role --policy-name $P; done
aws iam delete-role --role-name ${PREFIX}-task-role

aws iam delete-role-policy --role-name ${PREFIX}-exec-role --policy-name read-db-secret
aws iam detach-role-policy --role-name ${PREFIX}-exec-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name ${PREFIX}-exec-role
```

### Step 7: The VPC (NAT Gateway first)

The NAT Gateway and its Elastic IP are the most important to remove.

Console (easiest): **VPC -> NAT gateways -> select -> Actions -> Delete NAT gateway** (type delete). Wait until **Deleted**. Then **VPC -> Elastic IPs -> select the NAT's IP -> Release**. Then **VPC -> Your VPCs -> select sbfelab-vpc -> Actions -> Delete VPC**; the console also deletes subnets, route tables, the Internet Gateway, security groups and endpoints in that VPC.

CLI for the NAT part:

```bash
for NAT in $(aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC_ID" "Name=state,Values=available" \
  --query "NatGateways[].NatGatewayId" --output text); do
  aws ec2 delete-nat-gateway --nat-gateway-id $NAT
done
aws ec2 wait nat-gateway-deleted --filter "Name=vpc-id,Values=$VPC_ID"
for ALLOC in $(aws ec2 describe-addresses --query "Addresses[?AssociationId==null].AllocationId" --output text); do
  aws ec2 release-address --allocation-id $ALLOC
done
```

(The last loop releases **all unassociated** Elastic IPs in the Region. In a shared account, release only the NAT's IP.)

### Step 8: Optional services and a final sweep

- GuardDuty: **GuardDuty -> Settings -> Suspend/Disable** if you do not want charges after the trial.
- Search for leftovers by tag:

```bash
aws resourcegroupstaggingapi get-resources --tag-filters Key=project,Values=sbfelab \
  --query "ResourceTagMappingList[].ResourceARN"
```

- Console: **AWS Resource Explorer** (turn it on, search `tag:project=sbfelab`) or **Tag Editor**.
- Check in the next 1-2 days: **Billing and Cost Management -> Bills** and **Cost Explorer** (group by service, daily). Costs should drop to near zero. Keep your budget and anomaly detection on.

**What you should see:** an empty tag search result and no new daily charges for EC2-Other (NAT), ELB, RDS or VPC (public IPv4).

---

## 8. Project (g): Resume lines and interview talking points

### Resume lines (honest and specific)

Choose the ones you actually did; adapt the numbers to your real work.

- "Built and deployed a containerised Node.js/.NET API on **Amazon ECS Fargate** behind an **Application Load Balancer** across two AZs, with **RDS** in private subnets, credentials in **Secrets Manager**, structured logs in **CloudWatch**, and deployment circuit breakers for automatic rollback."
- "Designed an **event-driven file ingestion pipeline** (S3 -> SQS with dead-letter queue -> idempotent ECS workers -> RDS) with transactional idempotency, poison-message isolation and CloudWatch alarms on DLQ depth and queue age."
- "Hosted a React SPA on **S3 + CloudFront** with **Origin Access Control**, cache-busting deployments and SPA routing."
- "Set up a secure AWS account baseline: root MFA, **IAM Identity Center** SSO with MFA, least-privilege roles, **budgets and cost anomaly detection**, and **OIDC-based** CI credentials (no long-lived keys)."
- "Integrated **Amazon Bedrock** (Converse API, streaming) from Node.js and .NET with least-privilege IAM and token-usage logging."
- At work (if accurate): "Lead engineer on a fintech data-onboarding platform on AWS (EKS, RDS SQL Server, S3, IAM, CloudWatch): resumable multi-step onboarding with audit logging, AI-assisted file mapping with PII safeguards."
- Certification (once passed): "AWS Certified Solutions Architect - Associate."

### How to talk about the projects (STAR, 60-90 seconds each)

**File ingestion pipeline:**

- **Situation**: "Our product ingests bank files; I wanted to understand how to make ingestion reliable and scalable on AWS."
- **Task**: "Build a pipeline that never loses a file, never loads one twice and isolates bad files."
- **Action**: "S3 ObjectCreated events go to SQS. A Fargate worker long-polls, records an idempotency key (bucket, key, ETag) in the same database transaction as the rows, and deletes the message only after commit. Bad files retry three times and then move to a DLQ, which has an alarm. Workers scale on backlog."
- **Result**: "I tested duplicates (skipped), bad files (DLQ within minutes) and task failures (redelivered). Next steps would be Step Functions for multi-stage validation and GuardDuty malware scanning of uploads."

**ECS + RDS deployment:**

- Explain the network chain (ALB SG -> app SG -> DB SG), why tasks have no public IPs, why secrets come from Secrets Manager via the execution role, why there are two roles, and what you saw when you killed a task (ALB kept serving 200s while ECS replaced it).
- Mention the trade-offs you made for cost (single NAT, single-AZ RDS, HTTP listener) and what you would change for production (NAT per AZ, Multi-AZ RDS, HTTPS with ACM, WAF, interface endpoints, separate task roles per service, IaC with CDK/Terraform, CI/CD with OIDC).

**Questions you should be ready for after describing these projects:**

- "What happens if the worker crashes halfway through a file?" -> The transaction rolls back, the message is not deleted, it reappears after the visibility timeout, and the next attempt starts clean.
- "How would you handle a 5 GB file?" -> Multipart upload with presigned URLs; the worker streams from S3 instead of reading into memory, extends message visibility while working, loads in batches into a staging table, and Step Functions coordinates long stages.
- "What did it cost and how did you control it?" -> The NAT Gateway, ALB and RDS hourly charges dominate; budgets and tags; teardown script; production would use Savings Plans and endpoints.

## 9. Key takeaways

- Start every AWS journey with account safety: root MFA, budgets, Identity Center, SSO-based CLI profiles.
- S3 + CloudFront + OAC is the standard, secure way to host static front ends; hashed assets plus a no-cache `index.html` avoid invalidations.
- The ECS Fargate + ALB + RDS pattern teaches the core of AWS: VPC tiers, security group chaining, ECR, two IAM roles, Secrets Manager injection, CloudWatch logs, health checks and circuit breakers.
- Event-driven ingestion needs idempotency in the same transaction as the work, a visibility timeout longer than processing, a DLQ with an alarm, and backlog-based scaling.
- Bedrock calls are just AWS API calls: IAM, Regions, quotas and inference profiles matter more than the code.
- Teardown in dependency order, NAT Gateways and Elastic IPs first in your mind, and verify with tag searches and the bill.
- Turn projects into honest STAR stories with trade-offs and next steps.

## 10. Interview questions about these projects

**1. Why did your ECS tasks run in private subnets, and how did they pull images?**
So they cannot be reached from the internet; only the ALB is public. They pull images from ECR through the NAT Gateway (or via ECR interface endpoints plus the S3 gateway endpoint for image layers).

**2. Why two IAM roles in the task definition?**
The execution role lets ECS pull the image, inject the database secret and write logs; the task role is the application's identity for AWS calls like S3 and SQS. Separating them keeps least privilege.

**3. How did the app get the database password without it being in code?**
RDS managed the master password in Secrets Manager; the task definition referenced specific JSON keys of that secret, and ECS injected them as environment variables at task start using the execution role.

**4. Why did you set `keepAliveTimeout` above 60 seconds in Node?**
The ALB's idle timeout is 60 seconds; if the app closes idle keep-alive connections first, the ALB may send a request on a closed connection and return a 502.

**5. How does your worker avoid processing the same file twice?**
It inserts (bucket, key, ETag) into a table with a primary key inside the same transaction that loads the rows; a duplicate event fails the insert and is skipped, and a failed load rolls both back.

**6. What happens to a file with a bad header?**
The worker throws, does not delete the message, the message becomes visible again after the visibility timeout, and after three receives SQS moves it to the DLQ, where an alarm notifies us. In production I would mark it rejected and delete it immediately for known permanent errors.

**7. Why does S3 send an `s3:TestEvent` and how do you handle it?**
S3 sends it when the notification is configured to verify it can deliver to the queue. The worker recognises and deletes it.

**8. How would you make this production-ready?**
NAT Gateway per AZ or VPC endpoints, Multi-AZ RDS with deletion protection, HTTPS with ACM and WAF, separate task roles per service, IaC, CI/CD with OIDC, malware scanning, Step Functions for multi-stage processing, alarms and dashboards, backups to another Region, and Savings Plans.

**9. What did you have to delete first during teardown and why?**
Services and the load balancer before target groups, the RDS instance before its subnet group, NAT Gateways before releasing Elastic IPs and deleting the VPC, and CloudFront had to be disabled before deletion. NAT, ALB and RDS were the main hourly costs.

**10. Why use an inference profile ID for Bedrock?**
Many newer models are only available through inference profiles, which route requests across Regions in a geography for capacity; I choose a geographic profile that matches data residency requirements.

