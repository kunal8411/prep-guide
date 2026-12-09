# 04 - Storage and Databases

## What you will learn

- The three kinds of storage (object, block, file) and when to use each.
- Amazon S3 in depth: buckets, objects, keys, storage classes, lifecycle rules, versioning, replication, encryption, bucket policies, Block Public Access, presigned URLs, multipart upload, event notifications, consistency, performance and security.
- EBS vs EFS vs FSx: block and shared file storage.
- Amazon RDS: engines (including SQL Server and MySQL), Multi-AZ vs read replicas, backups and snapshots, parameter groups, RDS Proxy, blue/green deployments.
- Amazon Aurora: what makes it different, Aurora Serverless v2, global databases.
- Amazon DynamoDB: keys, partitions, GSIs and LSIs, capacity modes, streams, TTL, single-table design basics.
- Amazon ElastiCache (Valkey/Redis OSS/Memcached) and caching patterns.
- How to choose a database, with a decision table.
- Data migration with AWS DMS.
- Analytics context: S3 data lakes, Athena, Glue, Redshift, EMR, and where Trino fits.

## Table of contents

1. Object vs block vs file storage
2. S3 basics: buckets, objects, keys
3. S3 durability, availability and consistency
4. S3 storage classes
5. Lifecycle rules
6. Versioning, Object Lock and MFA delete
7. Replication (CRR and SRR)
8. S3 encryption options
9. S3 access control: bucket policies, Block Public Access, Object Ownership, access points
10. Presigned URLs
11. Multipart upload and transfer acceleration
12. S3 event notifications
13. S3 performance and other features
14. EBS vs EFS vs FSx
15. Amazon RDS
16. Amazon Aurora
17. Amazon DynamoDB
18. Amazon ElastiCache
19. Other databases in one line each
20. Choosing a database
21. Data migration: DMS and friends
22. Analytics on AWS and where Trino fits
23. Common mistakes and cost traps
24. Key takeaways
25. Interview questions with model answers

---

## 1. Object vs block vs file storage

| Kind | How you use it | AWS service | Analogy |
|---|---|---|---|
| **Object** | Whole files via HTTP API (PUT/GET), each with a key and metadata. No partial in-place edits. | **S3** | A huge valet coat check: hand over a coat, get a ticket (key), get the whole coat back. |
| **Block** | A raw disk attached to one machine; the OS puts a file system on it. Fast, low latency. | **EBS**, instance store | Your laptop's own SSD. |
| **File** | A shared network file system with folders, mounted by many machines (NFS/SMB). | **EFS**, **FSx** | A shared network drive in the office. |

Rule of thumb for apps: **files that users upload or download go to S3**, databases use block storage underneath (managed for you by RDS), and shared file systems are only for apps that truly need a POSIX/Windows file share.

## 2. S3 basics: buckets, objects, keys

**Amazon S3 (Simple Storage Service)** stores **objects** in **buckets**.

- **Bucket**: a container for objects. The name is **globally unique** across all AWS accounts (like a domain name), 3-63 characters, lowercase. A bucket lives in **one Region**. There are quotas on buckets per account (raised substantially in recent years; check the quota page).
- **Object**: the data (from zero bytes up to **5 TB** per object) plus **metadata** (system metadata like content type, and user metadata `x-amz-meta-*`) and optional **tags** (key-value pairs, useful for lifecycle and access control).
- **Key**: the full name of the object inside the bucket, for example `incoming/bank-0042/2026/12/09/positions.csv`.

**There are no real folders.** S3 is flat. The console shows "folders" by splitting keys on `/`. A **prefix** is just the beginning of a key (`incoming/bank-0042/`). Prefixes matter for permissions, lifecycle rules, event filters and performance.

Basic CLI:

```bash
aws s3 mb s3://sbfe-uploads-dev-123456789012 --region eu-west-1
aws s3 cp ./positions.csv s3://sbfe-uploads-dev-123456789012/incoming/bank-0042/positions.csv
aws s3 ls s3://sbfe-uploads-dev-123456789012/incoming/ --recursive
aws s3 sync ./build s3://sbfe-web-frontend/ --delete
aws s3api head-object --bucket sbfe-uploads-dev-123456789012 --key incoming/bank-0042/positions.csv
```

`aws s3` is the high-level command (copy, sync); `aws s3api` maps 1:1 to the API operations.

.NET example (AWSSDK.S3):

```csharp
var s3 = new AmazonS3Client(RegionEndpoint.EUWest1);
await s3.PutObjectAsync(new PutObjectRequest
{
    BucketName = "sbfe-uploads-dev-123456789012",
    Key = $"incoming/{bankId}/{DateTime.UtcNow:yyyy/MM/dd}/{fileName}",
    InputStream = stream,
    ContentType = "text/csv",
    ServerSideEncryptionMethod = ServerSideEncryptionMethod.AWSKMS
});
```

Other bucket types to recognise:

- **Directory buckets** (for **S3 Express One Zone**): single-AZ, very low latency, for high-performance workloads like ML training data or Trino/Spark scratch.
- **Table buckets** (**S3 Tables**): managed **Apache Iceberg** tables with automatic compaction, queryable by Athena, Redshift, EMR, Spark, Trino.
- **Vector buckets** (**S3 Vectors**): store and query vector embeddings cheaply (File 07).

## 3. S3 durability, availability and consistency

- **Durability**: how unlikely it is that you **lose** data. S3 Standard is designed for **eleven nines** (99.999999999%) durability by storing data redundantly across at least three AZs. In practice: you will not lose objects because of hardware failure. You **can** lose them by deleting them, which is what versioning and backups protect against.
- **Availability**: how often you can **access** the data. Varies by storage class (Standard is designed for very high availability; One Zone classes lower).
- **Consistency**: S3 provides **strong read-after-write consistency** for all PUTs and DELETEs of objects, and for LIST operations. After a successful write, any read returns the new data. (Old guides mention "eventual consistency"; that is outdated since 2020.) Bucket configuration changes may still take a short time to propagate.
- **Conditional writes**: S3 supports `If-None-Match` (create only if the key does not exist) and `If-Match` (write only if the ETag matches), so you can prevent overwrites and implement simple optimistic concurrency without a database.

## 4. S3 storage classes

All classes have the same eleven-nines durability (One Zone classes keep data in one AZ, so an AZ destruction would lose it). They differ in **storage price, retrieval cost, minimum storage duration, minimum object size charge and retrieval time**.

| Class | Access pattern | Retrieval | Notes |
|---|---|---|---|
| **S3 Standard** | Frequent | Milliseconds | Default. Highest storage price, no retrieval fee. |
| **S3 Intelligent-Tiering** | Unknown or changing | Milliseconds (for frequent/infrequent/archive instant tiers); optional async archive tiers | Moves objects between tiers automatically based on access. Small monitoring fee per object. No retrieval fees. Great default for unpredictable data. |
| **S3 Standard-IA** (Infrequent Access) | Less than about monthly, but needs fast access | Milliseconds | Cheaper storage, per-GB retrieval fee, minimum 30-day storage charge, minimum object size charge. |
| **S3 One Zone-IA** | Infrequent, re-creatable data | Milliseconds | One AZ only. Cheaper. For secondary copies or derived data. |
| **S3 Glacier Instant Retrieval** | Rarely (about quarterly) but needs instant access | Milliseconds | Archive pricing with instant access; higher retrieval fees; 90-day minimum. |
| **S3 Glacier Flexible Retrieval** | Rare; can wait minutes to hours | Minutes (expedited) to hours (standard/bulk) | 90-day minimum. Restore before reading. |
| **S3 Glacier Deep Archive** | Very rare; compliance archives | Hours (up to about half a day or more for bulk) | Cheapest storage. 180-day minimum. Good for 7-10 year regulatory retention. |
| **S3 Express One Zone** | Very frequent, latency-critical | Single-digit milliseconds | Directory buckets, one AZ, higher request performance. |

**Analogy:** Standard is your desk drawer, Standard-IA is the filing cabinet down the hall, Glacier Instant is the locked archive room with a key at reception, Flexible Retrieval is the off-site storage you call a day ahead, Deep Archive is the vault in another city where retrieval takes the better part of a day.

**Minimum duration traps:** if you move a file to Standard-IA and delete it after 5 days, you are still charged for 30 days. Many small objects in IA/Glacier classes cost more than expected due to minimum billable object size and per-object overhead. Lifecycle transitions themselves cost per request (per 1,000 objects), which matters with millions of tiny files.

For a bank-file product: raw uploaded files in **Standard** for the first 30-90 days (reprocessing, disputes), then **Glacier Instant Retrieval or Flexible Retrieval**, then **Deep Archive** for long-term regulatory retention, then expire after the retention period. Or use **Intelligent-Tiering** if access is unpredictable.

## 5. Lifecycle rules

**Lifecycle rules** automate moving or deleting objects by age, scoped by prefix and/or tags.

```json
{
  "Rules": [
    {
      "ID": "raw-bank-files-retention",
      "Filter": { "Prefix": "incoming/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 60, "StorageClass": "GLACIER_IR" },
        { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    },
    {
      "ID": "temp-cleanup",
      "Filter": { "Prefix": "tmp/" },
      "Status": "Enabled",
      "Expiration": { "Days": 2 }
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket sbfe-uploads-prod \
  --lifecycle-configuration file://lifecycle.json
```

Always include **`AbortIncompleteMultipartUpload`**. Failed large uploads leave invisible parts that you pay for until aborted.

## 6. Versioning, Object Lock and MFA delete

### Versioning

With **versioning** enabled, S3 keeps **every version** of an object. Overwrites create a new version; deletes add a **delete marker** (the old versions remain and can be restored).

- States: unversioned (default), enabled, suspended (cannot go back to unversioned).
- Protects against accidental overwrite and deletion, and is **required for replication**.
- Cost: every version is billed. Use lifecycle rules to expire **noncurrent versions** after N days.

### Object Lock (WORM)

**S3 Object Lock** makes objects **Write Once, Read Many**: they cannot be deleted or overwritten until a retention date.

- **Governance mode**: users with a special permission (`s3:BypassGovernanceRetention`) can override.
- **Compliance mode**: **nobody**, not even the root user, can delete the object or shorten retention until it expires.
- **Legal hold**: an on/off hold with no expiry, for litigation.

For fintech audit logs and regulatory records (for example SEC 17a-4 style requirements), Object Lock in compliance mode is the standard answer. It is also strong **ransomware protection** for backups.

### MFA delete

Requires MFA (with root credentials) to permanently delete versions or change versioning state. Rarely used today; Object Lock and SCPs are more practical.

## 7. Replication (CRR and SRR)

**S3 Replication** copies new objects automatically to another bucket.

- **CRR (Cross-Region Replication)**: to a bucket in another Region. Use for disaster recovery, compliance (copy in a second Region), lower latency for users elsewhere.
- **SRR (Same-Region Replication)**: to another bucket in the same Region. Use for aggregating logs, copying production data to a test account, keeping a copy under a different account (protection against account compromise).

Facts:

- **Versioning must be enabled** on both buckets.
- Replicates **new** objects after the rule is created. For existing objects, use **S3 Batch Replication**.
- Can replicate to another account and change ownership to the destination account.
- Can change storage class in the destination (for example replicate into Glacier Deep Archive for a cheap DR copy).
- Delete markers can optionally replicate; version deletions do not (protects against malicious deletes).
- **S3 Replication Time Control (RTC)**: an SLA-backed replication time with metrics, for compliance.
- Needs an IAM role that S3 assumes to replicate, and KMS permissions if objects are encrypted with KMS.

## 8. S3 encryption options

### Encryption at rest

Since January 2023, **all new objects are encrypted by default with SSE-S3**. Your choices:

| Option | Who manages keys | Notes |
|---|---|---|
| **SSE-S3** | S3 manages keys (AES-256) | Default, free, no setup. No separate key-level access control or audit. |
| **SSE-KMS** | AWS KMS key (AWS managed `aws/s3` or your **customer managed key**) | Access needs both S3 permission **and** KMS permission on the key. Every use is logged in CloudTrail. You control rotation and key policy. KMS request charges apply. |
| **DSSE-KMS** | KMS, two layers of encryption | For specific compliance requirements demanding dual-layer encryption. |
| **SSE-C** | You provide the key with every request | S3 does not store the key. Rare. AWS is restricting SSE-C on new buckets by default; check current docs. |
| **Client-side encryption** | You encrypt before uploading | S3 only ever sees ciphertext. Use the AWS Encryption SDK or S3 encryption client. |

For a fintech holding bank data, the usual answer is **SSE-KMS with a customer managed key**: you get separation of duties (an admin who can read S3 still cannot decrypt without key permission), audit of every decryption, and the ability to disable the key in an emergency.

**S3 Bucket Keys**: with SSE-KMS, S3 can use a short-lived bucket-level key derived from your KMS key, cutting KMS API calls (and cost) dramatically. **Turn it on** with SSE-KMS.

Set default encryption:

```bash
aws s3api put-bucket-encryption --bucket sbfe-uploads-prod --server-side-encryption-configuration '{
  "Rules": [{
    "ApplyServerSideEncryptionByDefault": {
      "SSEAlgorithm": "aws:kms",
      "KMSMasterKeyID": "arn:aws:kms:eu-west-1:123456789012:key/1111aaaa-22bb-33cc-44dd-555555eeeeee"
    },
    "BucketKeyEnabled": true
  }]
}'
```

### Encryption in transit

S3 endpoints support HTTPS. Enforce it with a bucket policy denying `aws:SecureTransport = false` (example in File 01) and optionally require a minimum TLS version with `s3:TlsVersion`.

## 9. S3 access control

### The layers

1. **IAM identity policies** on users/roles.
2. **Bucket policies** (resource-based JSON on the bucket).
3. **Block Public Access** settings (account level and bucket level).
4. **Object Ownership** setting (disables ACLs).
5. **Access points** (named endpoints with their own policies).
6. **VPC endpoint policies**.
7. **SCPs/RCPs** in Organizations.
8. **KMS key policies** if SSE-KMS.

### Block Public Access

Four settings that override any policy or ACL that would make data public:

- `BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`.

**Turn all four on at the account level** (they are on by default for new buckets). Public websites should be served through CloudFront with OAC, not public buckets.

### Object Ownership and ACLs

**ACLs (access control lists)** are the old S3 permission system. New buckets default to **"Bucket owner enforced"**, which **disables ACLs** so the bucket owner owns every object and only policies control access. Keep it that way.

### Bucket policy examples

Allow a specific role to write only to its bank's prefix, require KMS encryption on upload:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUploadServiceWrite",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:role/sbfe-api-task-role" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/incoming/*"
    },
    {
      "Sid": "DenyUnencryptedUploads",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/*",
      "Condition": {
        "StringNotEquals": { "s3:x-amz-server-side-encryption": "aws:kms" }
      }
    },
    {
      "Sid": "OnlyFromOurVpcEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::sbfe-uploads-prod/*",
      "Condition": {
        "StringNotEquals": { "aws:SourceVpce": "vpce-0a1b2c3d4e5f" },
        "Bool": { "aws:ViaAWSService": "false" }
      }
    }
  ]
}
```

Careful with deny statements like the third one: they can lock out your own admins and console users. Test in a non-production bucket first, and keep an exception for a break-glass role.

### Access points

An **S3 access point** is a named network endpoint for a bucket with its **own policy** (and optionally restricted to a VPC). Instead of one giant bucket policy for 20 teams or 200 banks, create an access point per consumer. **Multi-Region Access Points** give one global endpoint that routes to replicated buckets in several Regions.

## 10. Presigned URLs

A **presigned URL** is a time-limited URL that lets someone **upload or download one object** without AWS credentials. The URL is signed with the credentials of whoever generated it, so it can do only what that identity can do, and only until it expires.

This is the **standard pattern for browser uploads**: the browser asks your API for an upload URL; your API checks the user is allowed (bank membership, file type), generates a presigned PUT URL for a specific key, and the browser uploads **directly to S3**. Your API servers never stream gigabytes, the ALB timeout does not matter, and you scale for free.

```
 Browser                 Your API (ECS)                       S3
   | 1. POST /uploads      |                                   |
   |   {fileName, size}    |                                   |
   |---------------------->| 2. auth check, choose key         |
   |                       |    generate presigned PUT (15 min)|
   |<----------------------|                                   |
   | 3. PUT file directly to presigned URL ------------------->|
   |                                                           | 4. S3 event -> queue -> worker
```

Node.js (AWS SDK v3):

```ts
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const s3 = new S3Client({ region: 'eu-west-1' });

export async function createUploadUrl(bankId: string, fileName: string) {
  const key = `incoming/${bankId}/${crypto.randomUUID()}/${fileName}`;
  const command = new PutObjectCommand({
    Bucket: 'sbfe-uploads-prod',
    Key: key,
    ContentType: 'text/csv',
    ServerSideEncryption: 'aws:kms'
  });
  const url = await getSignedUrl(s3, command, { expiresIn: 900 });
  return { url, key };
}
```

.NET:

```csharp
var url = s3.GetPreSignedURL(new GetPreSignedUrlRequest
{
    BucketName = "sbfe-uploads-prod",
    Key = key,
    Verb = HttpVerb.PUT,
    Expires = DateTime.UtcNow.AddMinutes(15),
    ContentType = "text/csv"
});
```

Notes:

- The bucket needs a **CORS configuration** allowing PUT from your web origin.
- The maximum expiry depends on the credentials: URLs signed with temporary role credentials stop working when those credentials expire, even if the URL says longer.
- For enforcing size limits or content type on browser uploads, use **presigned POST** (with a policy document supporting `content-length-range`).
- For very large files, use **multipart upload** with a presigned URL per part.
- Generate download URLs the same way (GET) for reports, with short expiry.

## 11. Multipart upload and transfer acceleration

**Multipart upload** splits a large object into parts (minimum part size several MB, up to 10,000 parts) uploaded in parallel and assembled by S3.

- **Recommended above about 100 MB, required above 5 GB** (single PUT limit).
- Faster (parallel), resilient (retry only the failed part).
- The AWS CLI and SDK high-level transfer utilities (`TransferUtility` in .NET, `@aws-sdk/lib-storage` `Upload` in Node) do it automatically.
- Remember the lifecycle rule to **abort incomplete multipart uploads**.

**S3 Transfer Acceleration** routes uploads through CloudFront edge locations over the AWS backbone to the bucket. Helps when users are far from the bucket's Region. Extra per-GB fee; test with the speed comparison tool.

## 12. S3 event notifications

S3 can emit an event when objects are created, deleted, restored, replicated, tagged and so on.

Destinations:

1. **SNS topic**
2. **SQS queue** (standard queues; FIFO queues are not supported as direct destinations)
3. **Lambda function**
4. **Amazon EventBridge** (turn on "send to EventBridge" for the bucket; then all events go to the default bus and you filter with rules)

| | Direct notifications (SQS/SNS/Lambda) | EventBridge |
|---|---|---|
| Filtering | Prefix and suffix only | Rich content filtering (key patterns, size, metadata), many targets per rule |
| Targets | One destination per event type/prefix combination (no overlapping filters) | Many rules, many targets (Step Functions, API destinations, other accounts) |
| Replay/archive | No | Archive and replay |
| Latency | Slightly lower | Slightly higher |

Delivery is **at least once**: very rarely, an event may be delivered twice, and events can arrive out of order. Your consumer must be **idempotent** (see File 05). Use the object's `versionId` or `sequencer` field to detect order.

Example SQS notification config:

```json
{
  "QueueConfigurations": [{
    "Id": "new-bank-file",
    "QueueArn": "arn:aws:sqs:eu-west-1:123456789012:file-ingest",
    "Events": ["s3:ObjectCreated:*"],
    "Filter": { "Key": { "FilterRules": [
      { "Name": "prefix", "Value": "incoming/" },
      { "Name": "suffix", "Value": ".csv" }
    ]}}
  }]
}
```

The SQS queue policy must allow `s3.amazonaws.com` to `sqs:SendMessage` with `aws:SourceArn` = the bucket ARN (and the KMS key policy must allow S3 if the queue uses a customer managed key). Full worked example in File 05 and File 09.

## 13. S3 performance and other features

Performance:

- S3 scales automatically to very high request rates **per prefix** (thousands of writes and reads per second per prefix). Spread hot workloads across multiple prefixes to multiply throughput.
- For large downloads, use **byte-range fetches** in parallel.
- For tiny files at huge scale, consider batching into larger objects (Parquet) for analytics.

Useful features:

- **S3 Inventory**: daily/weekly CSV/Parquet report of all objects and their encryption, storage class, replication status. Cheap way to audit millions of objects.
- **S3 Batch Operations**: run an action on billions of objects (copy, tag, restore, invoke Lambda, replicate existing objects).
- **S3 Storage Lens**: organization-wide dashboards of usage, activity and cost-saving recommendations.
- **S3 Object Lambda**: transform data on GET (for example redact PII) via a Lambda function. (Check availability for new customers.)
- **S3 Select**: query inside a CSV/JSON object with SQL. AWS has closed it to new customers; use Athena instead.
- **Static website hosting**: S3 can serve a website directly over HTTP; for production use CloudFront + OAC instead (HTTPS, private bucket).
- **Requester Pays**: the requester pays transfer and request costs, for sharing large datasets.
- **Mountpoint for Amazon S3**: mount a bucket as a local file system for high-throughput reads (good for analytics and ML), with limited write semantics.
- **Server access logs** and **CloudTrail data events**: record object-level access for audit (CloudTrail data events cost extra; enable selectively for sensitive buckets).

## 14. EBS vs EFS vs FSx

| | **EBS** | **EFS** | **FSx** |
|---|---|---|---|
| Type | Block storage (a disk) | Managed NFS file system (Linux) | Managed third-party file systems |
| Attach to | One EC2 instance (same AZ); Multi-Attach for io1/io2 only | Thousands of EC2 instances, ECS tasks (Fargate too), EKS pods, Lambda, across AZs | Depends on flavour |
| Scope | Zonal | Regional (multi-AZ) or One Zone | Single-AZ or Multi-AZ |
| Scaling | You set size; can modify online | Grows and shrinks automatically | Provisioned capacity (some flavours elastic) |
| Pricing model | Provisioned GB (+ IOPS/throughput for gp3/io2) | Per GB used (by storage class) + throughput mode | Provisioned storage and throughput |
| Use | Boot volumes, databases on EC2 | Shared content, CMS, home directories, shared config for containers | Windows shares, HPC, NetApp/ZFS migrations |

FSx flavours:

- **FSx for Windows File Server**: SMB shares with Active Directory integration, NTFS, DFS. For Windows apps and .NET Framework apps that need a shared drive.
- **FSx for Lustre**: very high-performance file system for HPC and ML, can link to S3.
- **FSx for NetApp ONTAP**: NetApp features (snapshots, SnapMirror, NFS + SMB + iSCSI), for lift-and-shift of NetApp storage.
- **FSx for OpenZFS**: ZFS-based NFS, for Linux workloads migrating from ZFS.

EFS storage classes: Standard, Infrequent Access, Archive, with lifecycle management between them. Throughput modes: **Elastic** (recommended default, pay for what you use), Provisioned, Bursting.

**Decision**: if the app can use S3 APIs, use S3 (cheapest, most scalable). Use EFS when multiple Linux containers/servers need the same POSIX file system. Use FSx for Windows when a Windows app needs an SMB share. EBS for one server's disk.

## 15. Amazon RDS

### What RDS manages

**Amazon RDS (Relational Database Service)** runs relational databases for you. AWS handles: provisioning, OS and engine patching (in your maintenance window), automated backups, point-in-time recovery, Multi-AZ failover, monitoring, storage scaling. You handle: schema, queries, indexes, users and permissions, parameter tuning, choosing instance size, and network access.

You **cannot** SSH into the host (except **RDS Custom** for Oracle and SQL Server, which gives OS access for apps that need special configuration).

### Engines

- **Amazon Aurora** (MySQL- and PostgreSQL-compatible; Section 16)
- **MySQL**
- **PostgreSQL**
- **MariaDB**
- **Microsoft SQL Server** (Express, Web, Standard, Enterprise editions; **license included**, or bring your own license on some options)
- **Oracle** (license included for some editions, or BYOL)
- **IBM Db2**

### RDS for SQL Server specifics (relevant to your stack)

- Editions affect features and price: Enterprise for some advanced features, Standard for most apps, Web only for public web workloads, Express for small dev.
- **Multi-AZ** for SQL Server uses Always On availability groups or database mirroring (depending on version/edition) under the hood, managed for you.
- **Native backup/restore** to and from S3 (`.bak` files) through the `SQLSERVER_BACKUP_RESTORE` option group option and stored procedures `msdb.dbo.rds_backup_database` / `rds_restore_database`. This is how you migrate an on-premises database or copy production to a lower environment.
- No `sysadmin` role for you; you get a master user with most permissions. Some features (certain SQL Agent and file system operations, linked servers to arbitrary hosts, CLR in some versions) are restricted or need option groups. Check the "SQL Server features supported on RDS" page.
- **SSDT dacpac deployments** (like your `SBFE.Database` project with `sqlpackage`) work against RDS as against any SQL Server, as long as the deployment does not need sysadmin-only operations.
- Windows Authentication via **AWS Managed Microsoft AD** is possible; most cloud apps use SQL authentication with credentials in Secrets Manager.
- SQL Server licence cost is a large part of the bill. Consider whether PostgreSQL/Aurora would fit new workloads, and note **Babelfish for Aurora PostgreSQL**, which lets Aurora PostgreSQL understand T-SQL and the SQL Server wire protocol to ease migration.

### Storage and instance classes

- Instance classes: `db.t4g`, `db.m7g`, `db.r7g` (and Intel/AMD variants). Memory-optimised `r` classes are common for databases.
- Storage: **gp3** (general purpose), **io2** (provisioned IOPS) for high-performance needs. **Storage autoscaling** grows storage when it gets low (it never shrinks).

### Multi-AZ vs read replicas (very common exam topic)

| | **Multi-AZ (instance deployment)** | **Multi-AZ DB cluster** | **Read replicas** |
|---|---|---|---|
| Purpose | **High availability** | HA + read scaling | **Read scaling** (and cross-Region DR) |
| Replication | **Synchronous** to a standby in another AZ | Semi-synchronous to **two readable standbys** in two other AZs | **Asynchronous** |
| Standby readable? | **No** (standby is passive) | Yes | Yes |
| Failover | Automatic (typically one to two minutes), DNS endpoint flips to standby | Automatic, typically faster | Manual **promotion** to a standalone DB |
| Engines | All RDS engines | MySQL and PostgreSQL | Most engines (SQL Server supports read replicas in Enterprise edition) |
| Cross-Region | No | No | Yes (cross-Region read replicas) |

**Analogy:** Multi-AZ is a **co-pilot** who mirrors everything you do and takes over if you faint, but does not fly a second plane. A read replica is a **second plane** that copies your route with a small delay and can carry extra passengers (read traffic), but if your plane crashes, someone has to decide to make the second plane the main one.

Key points:

- Your app connects to the **DNS endpoint**; on Multi-AZ failover, the endpoint points to the new primary. Apps must **reconnect and retry** (use connection resiliency, for example `EnableRetryOnFailure` in EF Core SQL Server provider, and keep DNS caching short).
- Read replicas have **replication lag**. Do not read your own just-written data from a replica (read-after-write consistency issues).
- Use the reader endpoint or separate connection strings for reporting queries to offload the primary.

### Backups and snapshots

- **Automated backups**: daily snapshot plus transaction logs, kept for a **retention period** you set (up to 35 days). Enable **point-in-time restore (PITR)** to any second within the retention window (within about the last five minutes).
- **Manual snapshots**: kept until you delete them, even if the DB is deleted. Take one before risky changes.
- **Restoring always creates a new DB instance** (new endpoint). Your app config must point to it; plan for this in DR runbooks.
- Snapshots can be **copied across Regions and accounts** (for DR and for isolating backups from account compromise). **AWS Backup** centralises backup policies, cross-account/cross-Region copies and vault lock (WORM backups).
- Encrypted snapshots: sharing requires a customer managed KMS key shared with the target account.
- **Encryption at rest** must be chosen **at creation**. To encrypt an existing unencrypted DB: snapshot -> copy snapshot with encryption -> restore.

### Parameter groups and option groups

- **DB parameter group**: engine configuration settings (for example `max_connections`, `innodb_buffer_pool_size` for MySQL, SQL Server settings like `max degree of parallelism`). Default groups cannot be edited; create a custom one. Some parameters are **dynamic** (apply immediately), others **static** (need a reboot).
- **Option group**: optional features for some engines (SQL Server native backup/restore, TDE, Oracle features).

### Security for RDS

- Put RDS in **private (isolated) subnets** via a **DB subnet group** spanning multiple AZs; set **Publicly accessible = No**.
- Security group allows the DB port **only from the app security group**.
- Encrypt at rest with KMS; force TLS in transit (`rds.force_ssl` for PostgreSQL/SQL Server, `require_secure_transport` for MySQL).
- Store credentials in **Secrets Manager**; RDS can **manage the master password in Secrets Manager** for you with automatic rotation.
- **IAM database authentication** (MySQL, PostgreSQL, Aurora): connect with a short-lived token from IAM instead of a password.
- Enable **Performance Insights / Database Insights** and **Enhanced Monitoring**, export logs to CloudWatch, and turn on **deletion protection** for production.

### RDS Proxy

**RDS Proxy** is a managed connection pooler between your app and RDS/Aurora.

Why it exists:

- **Lambda and bursty containers** open many short connections; relational databases handle a limited number of connections and spend CPU/memory on each. The proxy **pools and shares** connections.
- **Faster failover**: the proxy keeps client connections open and reconnects to the new primary, reducing failover impact for apps.
- **IAM authentication and Secrets Manager** integration: apps authenticate to the proxy with IAM; the proxy uses the secret to talk to the DB.

Supports MySQL, PostgreSQL, MariaDB, SQL Server (RDS) and Aurora. Pricing model: per vCPU (or ACU for serverless) of the underlying database per hour.

```
 Lambda (many concurrent) --\
 ECS tasks ------------------> RDS Proxy (pool) --> RDS primary (Multi-AZ)
 Reporting job -------------/
```

### Blue/green deployments

**RDS Blue/Green Deployments** create a synchronised copy (green) of your production database (blue). You upgrade the engine version, change parameters or schema on green, test it, then **switch over** in about a minute with built-in guardrails. Excellent for major version upgrades with minimal downtime.


## 16. Amazon Aurora

**Amazon Aurora** is AWS's cloud-native relational database, compatible with **MySQL** and **PostgreSQL**. Your app uses the normal MySQL/PostgreSQL drivers.

### What makes it different

In normal RDS, each instance has its own EBS storage, and replication copies data between instances. In Aurora, **compute and storage are separated**:

```
          Writer instance          Reader 1             Reader 2  (up to 15 readers)
               |                      |                    |
   +-----------v----------------------v--------------------v-----------+
   |            Shared cluster volume (distributed storage)             |
   |   6 copies of your data across 3 AZs, auto-grows, self-healing     |
   +--------------------------------------------------------------------+
        AZ a (2 copies)          AZ b (2 copies)          AZ c (2 copies)
```

Benefits:

- **Storage is replicated 6 ways across 3 AZs** automatically, tolerates loss of an AZ for reads and more. Storage **grows automatically**.
- **Readers share the same storage**, so replica lag is typically very low (milliseconds) and adding a reader does not copy data.
- **Fast failover**: a reader is promoted to writer, usually within about 30 seconds or less; with RDS Proxy or smart drivers even less impact.
- **Endpoints**: **cluster (writer) endpoint**, **reader endpoint** (load-balances across readers), custom endpoints (a subset of readers, for example for reporting), instance endpoints.
- **Backtrack** (MySQL): rewind the database to a point in time without restoring.
- **Fast cloning**: create a copy of a big database in minutes using copy-on-write (great for test environments).
- **Aurora Global Database**: one primary Region plus up to several secondary Regions with storage-level replication (lag typically under a second), and managed failover/switchover for DR (RPO of seconds, RTO of minutes).
- **Aurora Serverless v2**: capacity measured in **ACUs (Aurora Capacity Units)** that scales up and down in fine increments within limits you set, and can **scale to zero** (auto-pause) when idle. Good for variable or dev/test workloads; you can mix serverless and provisioned instances in one cluster.
- **Storage configurations**: Aurora Standard (pay per I/O request) vs **Aurora I/O-Optimized** (no I/O charges, higher storage/compute price). Choose I/O-Optimized when I/O is a large share of cost.
- **Zero-ETL integrations**: replicate Aurora data into Redshift (and other targets) near-real-time for analytics without building pipelines.
- **Aurora DSQL**: a newer, serverless, distributed SQL database (PostgreSQL-compatible) with active-active multi-Region writes and strong consistency. Different trade-offs (some PostgreSQL features unsupported); consider it for globally distributed apps.

Aurora vs RDS MySQL/PostgreSQL: Aurora gives better availability, faster failover, more readers and features; it can cost more for small workloads. For SQL Server, Aurora is not an option (except migrating with Babelfish on Aurora PostgreSQL).

## 17. Amazon DynamoDB

### What and why

**Amazon DynamoDB** is a fully managed, serverless **key-value and document NoSQL database** with single-digit millisecond latency at any scale. No servers, no patching, no connection limits (HTTP API with IAM auth), automatic multi-AZ replication.

Use it when access patterns are **known and key-based** (get by ID, query by partition), traffic is high or spiky, and you do not need joins or ad-hoc SQL. Examples: user sessions, idempotency keys, job status tracking, event stores, shopping carts, device data, rate-limit counters.

Do **not** use it when you need complex queries, joins, ad-hoc reporting or strong relational integrity across many entities (use RDS/Aurora) or analytics (use Redshift/Athena/Trino).

### Data model

- **Table**: a collection of **items** (rows). Items are schemaless (except the key attributes), up to 400 KB each.
- **Attributes**: name-value pairs (string, number, binary, boolean, null, list, map, set).
- **Primary key**, two kinds:
  - **Simple**: **partition key** only (for example `fileId`).
  - **Composite**: **partition key + sort key** (for example `bankId` + `uploadedAt`).

**Partition key**: DynamoDB hashes it to decide which **partition** (physical storage node) holds the item. **Sort key**: orders items **within** a partition and enables range queries (`begins_with`, `between`, `>`).

**Analogy:** a library. The partition key is the shelf (chosen by a hash of the subject), the sort key is the order of books on that shelf. You can quickly fetch "all books on shelf X between A and F", but "all red books in the library" needs a full scan.

### Partitions and hot keys

Each partition has throughput limits. If many requests target the **same partition key** (a "hot key", for example one huge bank uploading constantly while you use `bankId` as the only key), you get **throttling** even if the table's total capacity is high. DynamoDB has **adaptive capacity** that helps, but good design uses **high-cardinality partition keys** (many distinct values, evenly accessed). Techniques: add a suffix (`bankId#3`) to spread writes (write sharding), or choose a different key.

### Reading data

- **GetItem**: one item by full primary key. Fastest, cheapest.
- **Query**: items with one partition key value, optionally filtered by sort key condition. Efficient.
- **Scan**: reads the **whole table**. Slow and expensive at scale. Avoid in hot paths.
- **FilterExpression**: filters **after** reading; you still pay for everything read.
- **Consistency**: reads are **eventually consistent** by default (cheaper); you can request **strongly consistent** reads on the base table (not on GSIs).

### Secondary indexes

| | **GSI (Global Secondary Index)** | **LSI (Local Secondary Index)** |
|---|---|---|
| Keys | **Different partition key** and optional sort key | **Same partition key**, different sort key |
| When created | Any time | **Only at table creation** |
| Consistency | Eventually consistent only | Can be strongly consistent |
| Capacity | Its own capacity (provisioned mode) | Shares table's capacity |
| Size limit | None | Item collection per partition key value limited (10 GB) |
| How many | Up to a quota (20 by default) | Up to 5 |

Example: table `Files` with PK `fileId`. To find files by status, add a GSI with partition key `status` and sort key `uploadedAt`. (Careful: `status` has few values -> hot partitions; a better GSI might be `bankId#status`.)

### Capacity modes

- **On-demand**: pay per read/write request. No capacity planning, scales instantly to traffic peaks (within limits). Best default for new, unpredictable or spiky workloads. You can set maximum throughput to cap cost.
- **Provisioned**: you set **RCUs (read capacity units)** and **WCUs (write capacity units)**, optionally with auto scaling. Cheaper for steady, predictable traffic; can be combined with reserved capacity.

Conceptually: one WCU = one write per second of an item up to 1 KB; one RCU = one strongly consistent read per second of up to 4 KB (or two eventually consistent reads). Transactional reads/writes cost double.

### Other features

- **DynamoDB Streams**: an ordered, time-limited (24 hours) log of item changes (inserts, updates, deletes) that Lambda can consume. Use for triggering workflows, keeping a search index or cache in sync, auditing, or replicating to other stores. (**Kinesis Data Streams for DynamoDB** is an alternative with longer retention and more consumers.)
- **TTL (Time to Live)**: set an attribute with an expiry timestamp; DynamoDB deletes expired items automatically at no write cost (within a few days of expiry, so do not rely on exact timing; filter in reads). Perfect for sessions, idempotency records, temporary locks.
- **Transactions**: `TransactWriteItems` / `TransactGetItems` give ACID across up to 100 items/tables.
- **Conditional writes**: `ConditionExpression` (for example `attribute_not_exists(pk)`) for optimistic locking and "insert if not exists" (perfect for idempotency).
- **Global tables**: multi-Region, multi-active replication. Default is eventual consistency between Regions (last writer wins); a **multi-Region strong consistency** mode is also available for some configurations.
- **Point-in-time recovery (PITR)** (continuous backups for up to 35 days) and on-demand backups. Turn PITR on for production.
- **DAX (DynamoDB Accelerator)**: an in-memory cache for DynamoDB with microsecond reads, API-compatible.
- **Export to S3** and **zero-ETL** to OpenSearch/Redshift for analytics and search.
- **PartiQL**: SQL-like syntax for DynamoDB (still limited by key design; it does not make DynamoDB relational).

### Single-table design basics

In relational databases, you normalise into many tables and join at query time. DynamoDB has **no joins**, so a common pattern is **single-table design**: store several entity types in one table with generic keys (`PK`, `SK`), shaped so **each access pattern is one Query**.

Example for an ingestion tracking system:

| PK | SK | Attributes |
|---|---|---|
| `BANK#0042` | `PROFILE` | name, tier, contactEmail |
| `BANK#0042` | `FILE#2026-12-09T10:15:00Z#f-981` | fileId, status, rows, s3Key |
| `BANK#0042` | `FILE#2026-12-09T11:02:00Z#f-982` | fileId, status, rows, s3Key |
| `FILE#f-981` | `META` | bankId, status, checksum |
| `FILE#f-981` | `ERROR#0001` | row 17: invalid date |

Access patterns:

- Get bank profile: `GetItem(PK=BANK#0042, SK=PROFILE)`.
- List a bank's files for a day: `Query(PK=BANK#0042, SK begins_with FILE#2026-12-09)`.
- Get a file and all its errors: `Query(PK=FILE#f-981)`.
- Files by status across banks: a GSI with `GSI1PK=STATUS#FAILED`, `GSI1SK=<timestamp>`.

Steps for designing: (1) list every access pattern first, (2) design keys and GSIs to serve each with a Query or GetItem, (3) avoid scans, (4) watch partition distribution. Single-table design is powerful but harder to read and evolve; many teams use a few tables instead, which is fine. Say this nuance in interviews.

## 18. Amazon ElastiCache

### What and why

**Amazon ElastiCache** is managed in-memory data storage: **Valkey**, **Redis OSS** and **Memcached**. **Valkey** is the open-source fork of Redis (Linux Foundation) created after Redis changed its license; it is wire-compatible with Redis clients, and AWS recommends it for new workloads, typically at a lower price than Redis OSS on ElastiCache.

Use cases:

- **Caching** database query results or API responses (reduce latency and DB load).
- **Session storage** for web apps (so any container can serve any user; no sticky sessions).
- **Rate limiting** and counters (atomic `INCR` with expiry).
- **Distributed locks** (with care).
- **Leaderboards** (sorted sets), **pub/sub**, short-lived queues.
- **ASP.NET Core**: `IDistributedCache` with `Microsoft.Extensions.Caching.StackExchangeRedis`, data protection key storage, SignalR backplane. Note: Hangfire with in-memory storage (as in your app) loses jobs on restart and does not coordinate across multiple containers; Hangfire can use Redis or SQL Server storage instead when you scale out.

### Deployment options

- **ElastiCache Serverless**: no node sizing; scales automatically; pay for data stored and compute (ECPUs) used. Good default for new caches.
- **Node-based clusters**: choose node types; **cluster mode** shards data across multiple shards (each with a primary and replicas) for scale; **Multi-AZ with automatic failover** for HA.
- **Global Datastore**: cross-Region replication for Valkey/Redis.
- **Amazon MemoryDB**: a **durable** Redis/Valkey-compatible **primary database** (multi-AZ transaction log), for when in-memory data must not be lost. ElastiCache is a cache; MemoryDB is a database.

Valkey/Redis vs Memcached: Valkey/Redis has rich data structures, replication, persistence options, pub/sub, Lua scripting, and HA. Memcached is simple, multi-threaded, no replication/persistence. **Choose Valkey/Redis unless you have a specific reason.**

### Caching patterns

1. **Cache-aside (lazy loading)**: app checks cache; on miss, reads DB, writes to cache with a TTL. Most common. Risk: stale data until TTL expires.

```csharp
public async Task<BankProfile?> GetBankAsync(string bankId)
{
    var key = $"bank:{bankId}";
    var cached = await _cache.GetStringAsync(key);
    if (cached is not null) return JsonSerializer.Deserialize<BankProfile>(cached);

    var bank = await _db.Banks.FindAsync(bankId);       // cache miss -> database
    if (bank is not null)
        await _cache.SetStringAsync(key, JsonSerializer.Serialize(bank),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) });
    return bank;
}
```

2. **Write-through**: write to cache whenever writing to DB. Cache is always fresh, but caches data that may never be read.
3. **Write-behind**: write to cache, flush to DB asynchronously. Fast writes, risk of loss. Rare in fintech.
4. **TTL + explicit invalidation** on updates for correctness-sensitive data.

Watch out for: **cache stampede** (many requests miss at once and hammer the DB; use locking or early refresh), **stale data** in financial contexts (do not cache balances that must be exact), and **security** (enable in-transit encryption and AUTH/RBAC, put in private subnets).

## 19. Other databases in one line each

- **Amazon DocumentDB**: MongoDB-compatible document database.
- **Amazon Keyspaces**: Cassandra-compatible wide-column database, serverless.
- **Amazon Neptune**: graph database (fraud rings, relationships), supports Gremlin, openCypher, SPARQL; Neptune Analytics for graph analytics and vector search.
- **Amazon Timestream**: time-series database (metrics, IoT); includes Timestream for InfluxDB.
- **Amazon OpenSearch Service**: search and log analytics (Elasticsearch-compatible fork), also vector search.
- **Amazon QLDB**: ledger database; **discontinued** (end of support in 2025). If asked about immutable ledgers now, mention Aurora PostgreSQL with audit tables, DynamoDB streams to S3 with Object Lock, or blockchain services only when truly needed.
- **Amazon Redshift**: data warehouse (Section 22).

## 20. Choosing a database

| Need | Choose |
|---|---|
| Relational data, transactions, joins, existing SQL Server app | **RDS for SQL Server** (or Aurora PostgreSQL with Babelfish to reduce licence cost) |
| Relational, MySQL/PostgreSQL, high availability, many readers | **Aurora** |
| Small relational app, lowest cost | **RDS MySQL/PostgreSQL** (single-AZ for dev) or Aurora Serverless v2 |
| Key-value at massive scale, predictable access patterns, serverless | **DynamoDB** |
| Sub-millisecond caching, sessions, rate limiting | **ElastiCache (Valkey)** |
| Durable in-memory primary DB | **MemoryDB** |
| Full-text search, log analytics | **OpenSearch** |
| Relationships, graph traversals | **Neptune** |
| Time-series metrics | **Timestream** |
| Analytics over large historical data (SQL) | **Redshift**, or **Athena/Trino** on S3 |
| Vector search for AI | OpenSearch Serverless, Aurora/RDS PostgreSQL with pgvector, S3 Vectors (File 07) |

Questions to ask: What are the access patterns? Do I need joins and multi-row transactions? What consistency? Read/write ratio and scale? Latency target? Existing skills and licences? Operational overhead tolerance? Cost at expected scale?

**Purpose-built databases**: AWS encourages using the right database per access pattern rather than one database for everything. In interviews, also say the counterpoint: each extra database adds operational and consistency cost, so do not add one without a real need.

## 21. Data migration: DMS and friends

**AWS DMS (Database Migration Service)** moves data between databases with minimal downtime:

- **Full load**: copies existing data.
- **CDC (Change Data Capture)**: then continuously replicates changes from the source's transaction log until you cut over.
- **Homogeneous** migrations (SQL Server -> RDS SQL Server, MySQL -> Aurora MySQL) and **heterogeneous** ones (SQL Server -> Aurora PostgreSQL, Oracle -> PostgreSQL).
- For heterogeneous migrations, convert the schema and code first with **AWS Schema Conversion Tool (SCT)** or **DMS Schema Conversion** (in the console, with generative AI assistance for code conversion).
- Options: **DMS Serverless** (capacity scales automatically) or replication instances you size.
- Targets also include S3 (for a data lake), DynamoDB, Kinesis, Redshift, OpenSearch.

Typical cutover plan: set up the target, full load + CDC, validate data (DMS data validation), stop writes on the source briefly, let CDC catch up, switch the app connection string, keep the source as a rollback option for a while.

Other migration tools:

- **Native backup/restore** (SQL Server `.bak` via S3, `mysqldump`, `pg_dump`) for simple, downtime-tolerant moves.
- **AWS DataSync**: move files from on-premises NFS/SMB to S3, EFS, FSx online.
- **AWS Snowball Edge**: physical devices for very large offline transfers (petabytes) when the network is too slow.
- **AWS Transfer Family**: managed **SFTP, FTPS, FTP and AS2** endpoints backed by S3 or EFS. **Very relevant to banks**: many banks still deliver files by SFTP. Transfer Family gives each bank an SFTP login, writes files straight into S3, and can trigger managed workflows or S3 events for processing.
- **AWS Application Migration Service (MGN)**: lift-and-shift servers to EC2.
- **AWS Migration Hub / AWS Transform**: planning and AI-assisted modernisation tooling (for example .NET Framework to modern .NET on Linux).

## 22. Analytics on AWS and where Trino fits

Your product reads analytics from a data warehouse via **Trino** or **Impala**. Here is how that maps to AWS.

### The data lake idea

A **data lake** stores raw and processed data in **S3** in open formats (**Parquet**, ORC, Avro, JSON, CSV), separate from compute engines. Many engines query the same data.

```
  Bank files (CSV)       App DB (RDS)        Events (Kinesis/Firehose)
        |                    |  (DMS CDC / zero-ETL)    |
        v                    v                         v
  +------------------------ S3 data lake ---------------------------+
  |  raw/  (as received)  ->  clean/ (Parquet, Iceberg tables)  ->  curated/ |
  +-----------------------------------------------------------------+
        ^               ^                ^                ^
        |               |                |                |
  Glue Data Catalog (table definitions; Lake Formation for fine-grained permissions)
        |               |                |                |
     Athena          Trino on EMR     Redshift          SageMaker / Bedrock
   (serverless SQL)  (or self-run)   (warehouse)        (ML/AI)
                                         |
                                  QuickSight dashboards / DevExpress reports in your app
```

### The services

- **AWS Glue**:
  - **Glue Data Catalog**: a central metastore (Hive-metastore compatible) holding table schemas and locations. Athena, EMR, Redshift Spectrum and **Trino** (with the Glue catalog connector) can all use it.
  - **Glue crawlers**: scan S3 and infer schemas into the catalog.
  - **Glue ETL jobs**: serverless Spark (Python/Scala) jobs to transform data.
  - **Glue Data Quality**: rules to validate datasets.
- **Amazon Athena**: **serverless SQL** over S3 using the Glue Data Catalog. **Athena's SQL engine is based on Trino/Presto**, so your Trino SQL knowledge transfers almost directly. Pricing model: per amount of data scanned per query (or provisioned capacity). Save money by using **Parquet + partitioning + compression** (scans less data).
- **Amazon EMR**: managed big-data clusters running Spark, Hive, HBase, Flink, **Trino** and **Presto**. Deployment options: EMR on EC2, **EMR on EKS**, **EMR Serverless** (Spark and Hive). If you run Trino on AWS yourself, EMR on EC2 is the managed path; otherwise run Trino on EKS or use a vendor (for example Starburst).
- **Amazon Redshift**: a columnar, MPP (massively parallel processing) **data warehouse**. **Redshift Serverless** (pay for compute used, measured in RPUs) or provisioned clusters (RA3 nodes with managed storage). **Redshift Spectrum** queries S3 data directly. **Zero-ETL** integrations from Aurora, RDS, DynamoDB. **Data sharing** across clusters and accounts.
- **AWS Lake Formation**: centralised, fine-grained permissions (database, table, column, row, cell level) on the data lake, enforced across Athena, Redshift Spectrum, EMR. Important for PII in fintech: an analyst sees masked or filtered columns.
- **Apache Iceberg** and **S3 Tables**: Iceberg is an open table format adding ACID transactions, schema evolution and time travel to files in S3. AWS supports it broadly (Athena, Glue, EMR, Redshift) and S3 Tables manage Iceberg tables natively. Trino has an excellent Iceberg connector.
- **Amazon QuickSight** (now part of Amazon Quick Suite): BI dashboards.
- **Amazon SageMaker (unified studio / lakehouse)**: AWS has been bringing analytics and ML together in the next-generation SageMaker experience with a lakehouse architecture across S3 and Redshift. Know the name; details evolve quickly.
- **Amazon Kinesis Data Firehose (Amazon Data Firehose)**: loads streaming data into S3, Redshift, OpenSearch, with optional conversion to Parquet (File 05).

### Where Trino fits

- **Trino** is a distributed SQL query engine (not a database). It queries data where it lives: S3 (via Hive/Iceberg/Delta connectors with the Glue catalog), RDS/Aurora, SQL Server, MySQL, Redshift, and more, even **joining across them** in one query (federation).
- On AWS you can run it on **EMR**, on **EKS** (Helm chart), or use **Athena** (Trino-based, serverless, but fewer knobs).
- Choosing: **Athena** for serverless, ad-hoc and moderate workloads with zero ops. **Trino on EMR/EKS** for heavy, constant workloads, custom connectors, tighter performance control, or when you already standardise on Trino. **Redshift** when you want a managed warehouse with loaded, optimised tables and many concurrent BI users.
- Your app's `IDataWarehouseService` abstraction (Trino over HTTP, Impala over ODBC) is the right pattern: an interface over the engine so you can switch between Trino, Athena (via its API or JDBC/ODBC) or Redshift.

**Athena query example** (works with Trino-flavoured SQL):

```sql
SELECT bank_id, date_trunc('day', uploaded_at) AS day, count(*) AS files, sum(row_count) AS rows
FROM sbfe_lake.ingested_files
WHERE year = '2026' AND month = '12'           -- partition columns: prune S3 data scanned
GROUP BY 1, 2
ORDER BY day DESC;
```

## 23. Common mistakes and cost traps

1. **Public S3 buckets** through disabled Block Public Access. Keep it on everywhere; use CloudFront for public content.
2. **No lifecycle rules**: raw files, old versions and incomplete multipart uploads accumulate forever.
3. **Versioning without noncurrent-version expiration**: storage silently doubles.
4. **Tiny objects in IA/Glacier**: minimum size and duration charges plus transition request costs exceed savings.
5. **SSE-KMS without Bucket Keys**: high KMS request costs and throttling at scale.
6. **Glacier retrieval surprises**: expedited retrievals and bulk restores cost money and time; test restores before you need them.
7. **S3 traffic through NAT** instead of a gateway endpoint.
8. **Cross-Region replication data transfer** costs; replicate only what DR needs.
9. **RDS oversized or always-on dev databases**: stop dev instances at night (RDS stops for up to 7 days, then restarts automatically), use Aurora Serverless v2 with scale to zero, or smaller classes.
10. **Multi-AZ confused with read scaling**: the standby is not readable in instance Multi-AZ.
11. **Old manual snapshots** kept forever.
12. **Unencrypted RDS at creation**: encryption cannot simply be switched on later.
13. **Publicly accessible RDS**.
14. **Lambda or bursty apps exhausting DB connections**: use RDS Proxy.
15. **SQL Server licence costs** underestimated: Enterprise edition and large instances are expensive. Right-size and consider Standard edition or alternatives.
16. **DynamoDB scans** in hot paths, and **hot partition keys**.
17. **DynamoDB provisioned capacity set for peak** without auto scaling, or on-demand for very steady heavy traffic (provisioned + reserved may be cheaper).
18. **GSIs projecting all attributes** when only a few are needed (doubles storage and write cost).
19. **Caching financial data that must be exact**, without invalidation.
20. **Athena on raw CSV without partitions**: scanning terabytes per query. Convert to Parquet and partition.
21. **Forgetting extended support charges** on old RDS engine major versions; upgrade in time.

## 24. Key takeaways

- Object storage (S3) for files, block (EBS) for one machine's disk, file (EFS/FSx) for shared file systems.
- S3: global bucket names, regional data, flat keys with prefixes, strong consistency, eleven-nines durability. Use storage classes and lifecycle rules to cut cost; versioning plus Object Lock for protection and compliance; replication for DR.
- Encrypt with SSE-KMS (customer managed key, Bucket Keys on) for sensitive data; enforce TLS; keep Block Public Access on; disable ACLs; use bucket policies and access points.
- Presigned URLs let browsers upload directly to S3; S3 events start processing; consumers must be idempotent.
- RDS: managed relational DBs including SQL Server and MySQL. Multi-AZ = HA (synchronous standby); read replicas = read scaling (asynchronous). Backups give point-in-time restore into a new instance. RDS Proxy pools connections and speeds failover.
- Aurora separates compute and shared six-way replicated storage for fast failover, many readers, global databases and Serverless v2.
- DynamoDB: design keys from access patterns, avoid scans and hot keys, GSIs for alternate queries, on-demand vs provisioned capacity, Streams and TTL are very useful.
- ElastiCache (Valkey) for caching and sessions with cache-aside; MemoryDB when in-memory data must be durable.
- S3 data lake + Glue Catalog + Athena/Trino/Redshift is the AWS analytics pattern; Athena is Trino-based.

## 25. Interview questions with model answers

**1. What is the difference between S3, EBS and EFS?**
S3 is object storage accessed via HTTP API, regional, virtually unlimited and cheapest per GB. EBS is block storage attached to one EC2 instance in one AZ, like a disk. EFS is a managed NFS file system that many instances and containers across AZs can mount at once.

**2. How would you let users upload large files from a browser securely?**
The API authenticates the user and returns a short-lived presigned PUT URL (or multipart presigned URLs for big files) for a specific key; the browser uploads directly to S3; the bucket is private with SSE-KMS and CORS for my origin. An S3 event then triggers processing. This avoids streaming files through my servers.

**3. Explain S3 storage classes and how you would store bank files for seven years.**
Standard for frequent access, Intelligent-Tiering for unknown patterns, Standard-IA and One Zone-IA for infrequent access, Glacier Instant, Flexible and Deep Archive for archives with increasing retrieval time. For seven-year retention: Standard for the first weeks, lifecycle to Glacier Instant or Flexible Retrieval, then Deep Archive, expire after seven years, with Object Lock in compliance mode if regulations require immutability.

**4. What is S3's consistency model?**
Strong read-after-write consistency for PUTs, overwrites, DELETEs and LIST operations on all objects. After a successful write, reads return the latest data.

**5. How do you protect S3 data from accidental or malicious deletion?**
Versioning (with noncurrent version expiration), Object Lock in governance or compliance mode, replication to a bucket in another account or Region, restrictive bucket policies and SCPs, and AWS Backup for S3.

**6. SSE-S3 vs SSE-KMS?**
SSE-S3 uses S3-managed keys, free and automatic. SSE-KMS uses a KMS key, so access requires KMS permissions, every use is logged in CloudTrail, and you control the key policy and rotation; it adds KMS request costs, reduced by S3 Bucket Keys.

**7. Multi-AZ vs read replica in RDS?**
Multi-AZ keeps a synchronous standby in another AZ for automatic failover and high availability; the standby is not readable (in the instance deployment). Read replicas use asynchronous replication to offload reads and can be in other Regions; they must be promoted manually and have replication lag.

**8. How do you restore an RDS database to a point in time, and what changes?**
Use point-in-time restore within the backup retention window. It creates a new DB instance with a new endpoint, so the application's connection string or DNS alias must be updated.

**9. What problem does RDS Proxy solve?**
It pools and shares database connections, protecting the database from connection storms from Lambda or autoscaling containers, reduces failover impact by holding client connections, and supports IAM authentication with credentials stored in Secrets Manager.

**10. Why choose Aurora over RDS MySQL?**
Aurora separates compute from a six-way replicated storage layer across three AZs, offering faster failover, up to 15 low-lag readers sharing storage, auto-growing storage, fast cloning, global databases and Serverless v2. It may cost more for small workloads.

**11. Explain DynamoDB partition and sort keys.**
The partition key is hashed to pick the physical partition; the sort key orders items within that partition and allows range queries. Together they form the primary key. Good partition keys have high cardinality and even access.

**12. GSI vs LSI?**
A GSI has a different partition key, can be added anytime, is eventually consistent and has separate capacity. An LSI has the same partition key with a different sort key, must be defined at table creation, can be strongly consistent, and limits item collection size per partition key.

**13. When would you choose DynamoDB over a relational database?**
When access patterns are known and key-based, scale or traffic spikes are large, I need predictable millisecond latency and serverless operations, and I do not need joins or ad-hoc queries. For example idempotency records, session state or job status tracking.

**14. What is cache-aside and what are its risks?**
The app reads from the cache, and on a miss reads from the database and populates the cache with a TTL. Risks are stale data until expiry or invalidation, cache stampedes on popular keys, and cold caches after restarts.

**15. How would you migrate an on-premises SQL Server database to AWS with minimal downtime?**
Create RDS for SQL Server in private subnets, use DMS with full load plus CDC (or native backup/restore through S3 followed by log shipping-like CDC), validate data, then briefly stop writes, let replication catch up and switch the connection string, keeping the source for rollback.

**16. What are Athena and Glue, and how do they relate to Trino?**
Glue provides the Data Catalog (table metadata), crawlers and serverless Spark ETL. Athena is serverless SQL over S3 using that catalog, and its engine is based on Trino. Trino itself can run on EMR or EKS and also use the Glue catalog, for heavier or more customised workloads.

**17. How would you reduce Athena costs?**
Store data as compressed columnar Parquet or ORC, partition by commonly filtered columns like date, use Iceberg tables for compaction, select only needed columns, and set workgroup limits on data scanned.

**18. How would you receive files from banks that only support SFTP?**
Use AWS Transfer Family with an SFTP endpoint backed by S3, a user or identity provider per bank mapped to its own prefix through a scoped IAM role, then S3 events or Transfer Family managed workflows to start processing.

**19. EFS or FSx for Windows for a legacy .NET Framework app that needs a shared drive?**
FSx for Windows File Server, because it provides SMB shares, NTFS permissions and Active Directory integration. EFS is NFS for Linux clients.

**20. What is DynamoDB TTL useful for?**
Automatically deleting expired items without consuming write capacity, for sessions, idempotency keys, temporary locks or short-term data. Deletion happens in the background, typically within a few days, so queries should also filter on expiry.

