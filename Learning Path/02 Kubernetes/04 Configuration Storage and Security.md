# 04 Configuration, Storage and Security

> Part of the Kubernetes study path. Read files 01–03 first. This file covers three things every real app needs: **configuration** (settings and secrets), **storage** (data that survives Pod restarts), and **security** (who can do what, and what containers are allowed to do). In a fintech company, this is the area auditors and interviewers care about most.

---

## What you will learn

- **ConfigMaps** and **Secrets**: how to create them and give them to containers as environment variables or files, and the trade-offs between the two.
- Why **base64 is not encryption**, what encryption at rest really protects, and how to keep secrets in **AWS Secrets Manager** using the **External Secrets Operator** or the **Secrets Store CSI Driver**.
- **Volumes** (`emptyDir`, `hostPath`, projected volumes), **PersistentVolumes**, **PersistentVolumeClaims**, **StorageClasses**, dynamic provisioning with the **EBS CSI driver**, access modes, reclaim policies, volume expansion and snapshots.
- **RBAC**: Roles, ClusterRoles, RoleBindings, ClusterRoleBindings and **ServiceAccounts**, with real examples for developers, CI pipelines and apps.
- How Pods get **AWS permissions** without access keys: **IRSA** and **EKS Pod Identity**.
- **Pod Security Admission** (the replacement for the removed PodSecurityPolicy) and **securityContext** settings.
- Multi-tenancy with **namespaces**, **ResourceQuota** and **LimitRange**.
- **Image policies**: trusted registries, scanning, signing, and admission control with Kyverno, Gatekeeper and ValidatingAdmissionPolicy.

## Table of contents

1. [Configuration: the twelve-factor idea](#1-configuration-the-twelve-factor-idea)
2. [ConfigMaps](#2-configmaps)
3. [Secrets](#3-secrets)
4. [Environment variables vs mounted files](#4-environment-variables-vs-mounted-files)
5. [Why base64 is not encryption, and what to do about it](#5-why-base64-is-not-encryption-and-what-to-do-about-it)
6. [External secrets: AWS Secrets Manager with ESO or the CSI driver](#6-external-secrets-aws-secrets-manager-with-eso-or-the-csi-driver)
7. [Volumes](#7-volumes)
8. [PersistentVolumes and PersistentVolumeClaims](#8-persistentvolumes-and-persistentvolumeclaims)
9. [StorageClasses and dynamic provisioning (EBS CSI)](#9-storageclasses-and-dynamic-provisioning-ebs-csi)
10. [Access modes, reclaim policies, expansion, snapshots](#10-access-modes-reclaim-policies-expansion-snapshots)
11. [Kubernetes security overview: the 4 Cs](#11-kubernetes-security-overview-the-4-cs)
12. [Authentication: users and ServiceAccounts](#12-authentication-users-and-serviceaccounts)
13. [RBAC](#13-rbac)
14. [AWS permissions for Pods: IRSA and EKS Pod Identity](#14-aws-permissions-for-pods-irsa-and-eks-pod-identity)
15. [securityContext](#15-securitycontext)
16. [Pod Security Admission](#16-pod-security-admission)
17. [Namespaces, ResourceQuota and LimitRange](#17-namespaces-resourcequota-and-limitrange)
18. [Image policies and supply chain security](#18-image-policies-and-supply-chain-security)
19. [Common mistakes](#19-common-mistakes)
20. [Key takeaways](#20-key-takeaways)
21. [Interview questions](#21-interview-questions)

---

## 1. Configuration: the twelve-factor idea

The **Twelve-Factor App** methodology says: store configuration in the **environment**, separate from code. The same container image should run in dev, staging and production; only the configuration changes.

Docker taught you this already (`-e`, `env_file`). Kubernetes gives you two objects for it:

| Object | For | Example |
|---|---|---|
| **ConfigMap** | Non-sensitive settings | log level, feature flags, API base URLs, an `nginx.conf`, `appsettings.Production.json` |
| **Secret** | Sensitive values | database passwords, API keys, TLS certificates, registry credentials |

Both are key-value stores in the API, limited to **1 MiB** each. Both can be given to containers as **environment variables** or as **files** in a volume.

Never bake configuration or secrets into the image. If the password is in the image, everyone who can pull the image has the password, and changing it means rebuilding.

---

## 2. ConfigMaps

### 2.1 Creating ConfigMaps

From YAML (preferred; goes in Git):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payments-api-config
  namespace: payflow
data:
  LOG_LEVEL: "info"
  PAYMENT_PROVIDER_URL: "https://api.sandbox.paymentprovider.example"
  FEATURE_INSTANT_PAYOUTS: "false"
  # a whole file as one key:
  appsettings.Production.json: |
    {
      "Logging": { "LogLevel": { "Default": "Information" } },
      "Payments": { "MaxDailyLimit": 50000, "Currency": "USD" }
    }
```

All values are **strings**. Quote numbers and booleans.

From the command line:

```bash
kubectl create configmap payments-api-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=FEATURE_INSTANT_PAYOUTS=false \
  -n payflow

kubectl create configmap nginx-config --from-file=nginx.conf -n payflow          # key = file name
kubectl create configmap web-env --from-env-file=web.env -n payflow               # KEY=VALUE lines

# Generate YAML to commit instead of creating directly:
kubectl create configmap nginx-config --from-file=nginx.conf --dry-run=client -o yaml > nginx-config.yaml
```

### 2.2 Using a ConfigMap as environment variables

```yaml
spec:
  containers:
    - name: api
      image: myregistry/payments-api:1.4.3
      envFrom:                                 # all keys become env vars
        - configMapRef:
            name: payments-api-config
      env:                                     # or pick single keys
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: payments-api-config
              key: LOG_LEVEL
              optional: false                  # Pod fails to start if missing (CreateContainerConfigError)
```

Keys that are not valid env var names (like `appsettings.Production.json`) are skipped by `envFrom` (an event warns about it).

### 2.3 Using a ConfigMap as files

```yaml
spec:
  containers:
    - name: api
      image: myregistry/payments-api-dotnet:2.0.1
      volumeMounts:
        - name: config
          mountPath: /app/config            # each key becomes a file in this folder
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: payments-api-config
        items:                              # optional: only some keys, with chosen file names
          - key: appsettings.Production.json
            path: appsettings.Production.json
```

Result inside the container: `/app/config/appsettings.Production.json`.

Mounting into a folder **hides** whatever the image had in that folder. To place a single file into an existing folder without hiding the rest, use `subPath`:

```yaml
volumeMounts:
  - name: config
    mountPath: /app/appsettings.Production.json
    subPath: appsettings.Production.json
```

But files mounted with `subPath` **never receive updates** when the ConfigMap changes.

### 2.4 What happens when a ConfigMap changes?

| How it is consumed | Updated in running Pods? |
|---|---|
| Environment variables | **No.** Env vars are set when the container starts. Restart needed. |
| Volume (whole folder) | **Yes, eventually** (usually within a minute, via the kubelet sync). The app must re-read the file. ASP.NET Core can with `reloadOnChange: true`. |
| Volume with `subPath` | **No.** |

To roll out config changes safely and predictably, most teams **restart Pods on config change**:

- `kubectl rollout restart deployment/payments-api`, or
- Helm: put a checksum of the ConfigMap in a Pod template annotation, so a changed config changes the template and triggers a rollout (file 05):

```yaml
template:
  metadata:
    annotations:
      checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

- Kustomize `configMapGenerator`: adds a content hash to the ConfigMap name (`payments-api-config-7t8g9h`), so any change creates a new name and a rollout.

### 2.5 Immutable ConfigMaps and Secrets

```yaml
immutable: true
```

The object can no longer be changed (only deleted and recreated). Benefits: protects against accidental edits, and the kubelet stops watching it, which reduces API server load in large clusters. Works well with hashed names (Kustomize generators).

---

## 3. Secrets

### 3.1 Creating Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: payments-db
  namespace: payflow
type: Opaque
stringData:                     # plain text here; the API server stores it base64-encoded in .data
  username: payflow_app
  password: "S3cure-Example-Only"
  connectionString: "Host=postgres;Database=payflow;Username=payflow_app;Password=S3cure-Example-Only"
```

`stringData` is write-only convenience: you write plain text and the API server converts it to base64 in `data`. With `data` you must base64-encode yourself:

```bash
echo -n 'S3cure-Example-Only' | base64          # -n: no trailing newline (a classic bug)
# UzNjdXJlLUV4YW1wbGUtT25seQ==
```

```bash
kubectl create secret generic payments-db \
  --from-literal=username=payflow_app \
  --from-literal=password='S3cure-Example-Only' \
  -n payflow
```

**Do not commit Secret YAML with real values to Git.** Section 6 shows the proper approach.

### 3.2 Secret types

| Type | Use |
|---|---|
| `Opaque` | Generic key-values (default) |
| `kubernetes.io/tls` | TLS certificate + key (`tls.crt`, `tls.key`), used by Ingress/Gateway |
| `kubernetes.io/dockerconfigjson` | Private registry credentials for `imagePullSecrets` |
| `kubernetes.io/service-account-token` | Long-lived ServiceAccount token (legacy; avoid) |
| `kubernetes.io/basic-auth`, `kubernetes.io/ssh-auth` | Conventional shapes |

Registry credentials (on EKS with ECR you usually do not need this; nodes have ECR pull permission through their IAM role):

```bash
kubectl create secret docker-registry ghcr-creds \
  --docker-server=ghcr.io --docker-username=payflow-bot --docker-password=$GHCR_TOKEN -n payflow
```

```yaml
spec:
  imagePullSecrets:
    - name: ghcr-creds
```

### 3.3 Using Secrets

Exactly like ConfigMaps, with `secretKeyRef`, `secretRef` and `secret:` volumes:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: payments-db
        key: password
volumeMounts:
  - name: db-creds
    mountPath: /var/run/secrets/db
    readOnly: true
volumes:
  - name: db-creds
    secret:
      secretName: payments-db
      defaultMode: 0400           # file permission: readable by owner only
```

Secret volumes are stored in **tmpfs** (memory) on the node, never written to the node's disk.

### 3.4 How Secrets differ from ConfigMaps

Technically, they are very similar. The differences are about **handling**:

- RBAC can (and should) restrict `get`/`list`/`watch` on Secrets much more tightly than on ConfigMaps.
- Secrets can be **encrypted at rest** in etcd with a KMS key (section 5).
- Secret volumes use tmpfs.
- kubectl and many tools hide Secret values by default in `describe`.

---

## 4. Environment variables vs mounted files

| | Environment variables | Mounted files |
|---|---|---|
| Ease of use | Very easy, every framework reads env vars | App must read a file (easy in .NET with `AddJsonFile`, `AddKeyPerFile`) |
| Updates without restart | Never | Yes (not with subPath), if the app re-reads |
| Leak risk | Higher: env vars appear in crash dumps, `/proc/<pid>/environ`, debug endpoints, child processes, and are often logged by mistake ("print config on startup") | Lower: only readable through the file system, with file permissions |
| Size / structure | Short single values | Whole config files, certificates |

Guidance:

- Non-sensitive settings: env vars are fine.
- Secrets: **files are safer**, and allow rotation without restarts. Env vars are acceptable and common, but be careful not to log them.
- .NET tip: `builder.Configuration.AddKeyPerFile("/var/run/secrets/db", optional: true)` turns each file in a folder into a configuration key (file `ConnectionStrings__Payments` → key `ConnectionStrings:Payments`).
- Node tip: read the file once at startup, or watch it for rotation.

### 4.1 The Downward API

Pods can learn facts about themselves (name, namespace, labels, their own resource limits) through the **Downward API**, as env vars or files. Very useful for logs and metrics:

```yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: MEMORY_LIMIT_BYTES
    valueFrom:
      resourceFieldRef:
        containerName: api
        resource: limits.memory
```

---

## 5. Why base64 is not encryption, and what to do about it

### 5.1 base64 is an encoding

**Encoding** changes the format of data so it can be transported safely (base64 turns any bytes into letters, digits, `+`, `/`). Anyone can reverse it, without a key. **Encryption** needs a key to reverse.

```bash
kubectl get secret payments-db -n payflow -o jsonpath='{.data.password}' | base64 -d
# S3cure-Example-Only
```

Kubernetes base64-encodes Secret values only so binary data (certificates, keystores) can be stored in JSON/YAML. It provides **zero** confidentiality. Anyone who can read the Secret object, or read etcd, or see your Git repository, has the value.

### 5.2 Where secrets can leak, and the protection for each

| Leak path | Protection |
|---|---|
| Someone with `get secrets` RBAC permission | Tight RBAC: apps get their own ServiceAccount; humans rarely need Secret read in prod. Note: `list` and `watch` also reveal values. And anyone who can **create Pods** in a namespace can mount any Secret in it, so Pod creation rights are effectively Secret read rights. |
| etcd data files or backups | **Encryption at rest** with a KMS provider. EKS encrypts Kubernetes API data, including Secrets, with KMS envelope encryption by default on current versions, and you can use your own customer-managed KMS key. On self-managed clusters you configure an `EncryptionConfiguration` with a KMS v2 provider. |
| Git repositories | Never commit plain Secrets. Use External Secrets Operator, Sealed Secrets, or SOPS-encrypted files. |
| Logs, crash dumps, `env` output | Mount as files, do not log config, scrub logs. |
| Node compromise | Secrets used by Pods on that node are exposed. Limit blast radius: least privilege, short-lived credentials, rotation. |

**Envelope encryption** (definition): each piece of data is encrypted with a data key, and the data key itself is encrypted with a master key held in a KMS (Key Management Service). The master key never leaves AWS KMS, and access to it is audited in CloudTrail.

### 5.3 Options to keep secrets out of Git

| Tool | How it works | Good when |
|---|---|---|
| **External Secrets Operator (ESO)** | A controller reads secrets from an external store (AWS Secrets Manager, SSM Parameter Store, Vault, Azure Key Vault...) and **creates/updates normal Kubernetes Secrets** | You want the cloud secret store as the source of truth and apps that read normal Secrets. Most popular approach on AWS. |
| **Secrets Store CSI Driver** + AWS provider (ASCP) | Mounts secrets from Secrets Manager/Parameter Store **directly as files** into the Pod at start, optionally syncing to a Kubernetes Secret | You want secrets never stored in etcd (when not synced) |
| **Sealed Secrets** (Bitnami) | You encrypt a Secret with the cluster's public key (`kubeseal`); the encrypted `SealedSecret` is safe in Git; only the in-cluster controller can decrypt | Pure GitOps without a cloud secret store |
| **SOPS** (+ age or KMS) | Encrypts values inside YAML files in Git; Flux decrypts natively, Argo CD via plugins | GitOps, files encrypted with KMS keys |
| **HashiCorp Vault** (Agent injector / VSO) | Dynamic, short-lived secrets (e.g. database credentials created on demand) | Advanced security needs, multi-cloud |

---

## 6. External secrets: AWS Secrets Manager with ESO or the CSI driver

### 6.1 External Secrets Operator

Flow:

```text
 AWS Secrets Manager                    EKS cluster
 +----------------------------+         +------------------------------------------------+
 | secret: payflow/prod/db    |  <----  | ESO controller (uses IRSA / Pod Identity to     |
 | {"username": "...",        |  read   |  call secretsmanager:GetSecretValue)            |
 |  "password": "..."}        |         |         |                                       |
 +----------------------------+         |         | creates and refreshes                  |
                                        |         v                                       |
                                        |  Secret "payments-db" (normal K8s Secret)       |
                                        |         |                                       |
                                        |         v   env / volume                        |
                                        |  payments-api Pods                              |
                                        +------------------------------------------------+
```

Install:

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace
```

A store definition (how to reach AWS). It authenticates with the ESO ServiceAccount's IAM role (IRSA or Pod Identity, section 14):

```yaml
apiVersion: external-secrets.io/v1          # older releases and docs use v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

The mapping from AWS to a Kubernetes Secret:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: payments-db
  namespace: payflow
spec:
  refreshInterval: 1h                     # re-read from AWS every hour (rotation)
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: payments-db                     # the Kubernetes Secret to create
    creationPolicy: Owner
  data:
    - secretKey: username                 # key in the K8s Secret
      remoteRef:
        key: payflow/prod/db              # name in Secrets Manager
        property: username                # JSON field
    - secretKey: password
      remoteRef:
        key: payflow/prod/db
        property: password
```

```bash
kubectl get externalsecret -n payflow
```

```text
NAME          STORE                 REFRESH INTERVAL   STATUS         READY
payments-db   aws-secrets-manager   1h                 SecretSynced   True
```

What goes in Git: the `ExternalSecret` (just a pointer, no values). The actual password lives only in Secrets Manager, where it can be rotated automatically (RDS supports managed rotation). Remember that env vars do not update; restart Pods after rotation, or use a tool like **Reloader** (Stakater) that restarts Deployments when their Secrets change.

### 6.2 Secrets Store CSI Driver with the AWS provider

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: payments-db
  namespace: payflow
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "payflow/prod/db"
        objectType: "secretsmanager"
        jmesPath:
          - path: password
            objectAlias: db-password
```

```yaml
spec:
  serviceAccountName: payments-api         # its IAM role must allow reading the secret
  containers:
    - name: api
      volumeMounts:
        - name: secrets
          mountPath: /mnt/secrets
          readOnly: true
  volumes:
    - name: secrets
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: payments-db
```

The file `/mnt/secrets/db-password` appears when the Pod starts. Note the difference in identity: with the CSI driver, the **application Pod's** ServiceAccount needs AWS permission; with ESO, only the **operator** needs it.

| | ESO | Secrets Store CSI Driver |
|---|---|---|
| Result | Normal Kubernetes Secret | Files mounted into the Pod (optional sync to Secret) |
| Who calls AWS | The operator | The node driver, using each Pod's identity |
| Works with env vars | Yes | Only with the sync option |
| Secret stored in etcd | Yes (encrypted at rest) | No (unless synced) |
| Pod startup depends on AWS API | No | Yes (mount fails if AWS is unreachable) |

---

## 7. Volumes

### 7.1 Why volumes

A container's filesystem is temporary. When the container restarts, files written to it are gone (just like `docker rm`). A **volume** is a directory that is mounted into containers and has a lifetime independent of the container (and sometimes of the Pod).

You declare volumes at the **Pod** level (`spec.volumes`) and mount them in each **container** (`volumeMounts`).

### 7.2 Common volume types

| Type | Lifetime | Use |
|---|---|---|
| `emptyDir` | As long as the **Pod** exists (survives container restarts) | Scratch space, cache, sharing files between containers in a Pod, a writable `/tmp` when the root filesystem is read-only. `medium: Memory` puts it in RAM (counts toward memory limit). `sizeLimit` caps it. |
| `configMap`, `secret`, `downwardAPI` | Pod | Config and secret files |
| `projected` | Pod | Combine several sources (secrets, configMaps, downward API, **ServiceAccount tokens** with custom audience) into one folder |
| `persistentVolumeClaim` | Independent of the Pod | Durable data (databases, uploads) |
| `hostPath` | The **node** | Mounts a node directory. Dangerous (access to the host). Only for system agents (log collectors, CSI drivers). Blocked by Pod Security "baseline"/"restricted". |
| `csi` (inline/ephemeral) | Pod | Secrets Store CSI, special ephemeral volumes |
| `ephemeral` (generic ephemeral) | Pod | A PVC created and deleted with the Pod, for large scratch space from a StorageClass |
| `image` (newer) | Pod | Mount the contents of an OCI image as a read-only volume (for models, static data). Check your version's support. |

Example: shared `emptyDir` between an app and a sidecar was shown in file 02. A writable tmp for a read-only root filesystem:

```yaml
volumes:
  - name: tmp
    emptyDir:
      sizeLimit: 256Mi
```

Old in-tree cloud volume types (`awsElasticBlockStore`, `azureDisk`, `gcePersistentDisk`) have been **removed** in favor of CSI drivers. Do not use them in new YAML.

---

## 8. PersistentVolumes and PersistentVolumeClaims

### 8.1 Two objects, two roles

Kubernetes separates **"I need storage"** from **"here is a disk"**:

- **PersistentVolume (PV)**: a piece of real storage in the cluster (an EBS volume, an EFS file system, an NFS share). **Cluster-scoped.** Created by an admin, or automatically by a provisioner.
- **PersistentVolumeClaim (PVC)**: a **request** for storage by a user/app: "I need 20 GiB, ReadWriteOnce, of class gp3". **Namespaced.** A Pod refers to a PVC, never directly to a PV.

Kubernetes **binds** a PVC to a matching PV, one-to-one.

Analogy: a PVC is a parking permit request ("I need one car space, covered"). A PV is an actual parking space. The parking office (Kubernetes) matches requests to spaces. With **dynamic provisioning**, the office builds a new space whenever a request arrives.

```text
  Pod ---uses---> PVC "data-postgres-0" ---bound to---> PV "pvc-3f1c..." ---is---> EBS volume vol-0abc...
 (namespace)       (namespace)                          (cluster-scoped)          (in AWS, one AZ)
```

### 8.2 A PVC and a Pod using it

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads
  namespace: payflow
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: statement-generator
  namespace: payflow
spec:
  replicas: 1                     # RWO block volume: one node at a time
  strategy:
    type: Recreate                # avoid two Pods on different nodes fighting for the volume during updates
  selector:
    matchLabels: { app: statement-generator }
  template:
    metadata:
      labels: { app: statement-generator }
    spec:
      containers:
        - name: app
          image: myregistry/statement-generator:1.0.0
          volumeMounts:
            - name: uploads
              mountPath: /data
      volumes:
        - name: uploads
          persistentVolumeClaim:
            claimName: uploads
```

```bash
kubectl get pvc,pv -n payflow
```

```text
NAME                            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/uploads   Bound    pvc-9a8b7c6d-1234-4f00-a1b2-c3d4e5f6a7b8   20Gi       RWO            gp3            1m

NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS
persistentvolume/pvc-9a8b7c6d-1234-4f00-a1b2-c3d4e5f6a7b8   20Gi       RWO            Delete           Bound    payflow/uploads   gp3
```

PVC statuses: `Pending` (waiting for a PV or for a Pod, see `WaitForFirstConsumer`), `Bound`, `Lost` (the PV disappeared).

### 8.3 Static provisioning

An admin can create a PV by hand that points at existing storage (for example an existing EFS file system), and a PVC can bind to it. Used for pre-existing data. In day-to-day work, dynamic provisioning is far more common.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: shared-reports-efs
spec:
  capacity:
    storage: 100Gi               # required field, but EFS is elastic and ignores it
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-static
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-0123456789abcdef0
```

---

## 9. StorageClasses and dynamic provisioning (EBS CSI)

### 9.1 StorageClass

A **StorageClass** describes a "kind" of storage and **which provisioner creates it**. When a PVC names a StorageClass, the provisioner (a CSI driver's controller) creates a new volume and a PV automatically. This is **dynamic provisioning**.

### 9.2 On EKS: the EBS CSI driver

Amazon **EBS** (Elastic Block Store) volumes are network block disks attached to one EC2 instance at a time, and they live in **one availability zone**.

Install the **Amazon EBS CSI driver** as an EKS add-on (`aws-ebs-csi-driver`). Its controller needs IAM permissions (the AWS managed policy `AmazonEBSCSIDriverPolicy`) through IRSA or Pod Identity. Without the driver, PVCs on EKS stay `Pending` forever. (EKS Auto Mode includes block storage support built in, with the provisioner name `ebs.csi.eks.amazonaws.com`.)

A good default StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"   # used when a PVC names no class
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"                     # encrypt EBS volumes (KMS)
  # kmsKeyId: arn:aws:kms:us-east-1:123456789012:key/...   # optional customer-managed key
  # iops: "3000"
  # throughput: "125"
reclaimPolicy: Delete                   # delete the EBS volume when the PVC is deleted (use Retain for critical data)
volumeBindingMode: WaitForFirstConsumer # create the volume only when a Pod is scheduled, in that Pod's AZ
allowVolumeExpansion: true
```

### 9.3 Why `WaitForFirstConsumer` matters

With `Immediate` binding, the volume is created as soon as the PVC exists, in a random AZ, say `us-east-1a`. Then the scheduler must place the Pod in `us-east-1a`. If that AZ has no free nodes, the Pod is stuck `Pending` with `volume node affinity conflict`.

With `WaitForFirstConsumer`, the scheduler first picks a node for the Pod, and the volume is created in that node's AZ. Always use it for zonal storage like EBS.

Consequence to remember: an EBS-backed Pod is **tied to its AZ**. If that whole AZ fails, the Pod cannot move to another AZ with its data. For cross-AZ durability use replication at the application level (databases), RDS Multi-AZ, or EFS.

### 9.4 Amazon EFS for shared storage

**EFS** (Elastic File System) is a managed NFS file system usable from many nodes in many AZs at once: `ReadWriteMany`. Use the **EFS CSI driver** with dynamic provisioning via access points:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0
  directoryPerms: "700"
```

EFS is slower and more expensive per GB than EBS for heavy I/O, and not suitable for databases. Good for shared uploads, reports and content. Often **S3** (through the app's SDK) is even better for file storage: no volumes at all, and this is the pattern your own app uses (S3 for files).

### 9.5 Storage on local clusters

kind and k3d ship a `local-path` (Rancher local-path-provisioner) default StorageClass that creates directories on the node. minikube ships `standard` (hostpath). These are fine for learning, but the data lives on one node.

```bash
kubectl get storageclass
```

```text
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  3d
```

---

## 10. Access modes, reclaim policies, expansion, snapshots

### 10.1 Access modes

| Mode | Short | Meaning | AWS example |
|---|---|---|---|
| ReadWriteOnce | RWO | Read-write by Pods on **one node** at a time (several Pods on that same node can share it) | EBS |
| ReadOnlyMany | ROX | Read-only by many nodes | EFS, or EBS snapshots restored read-only |
| ReadWriteMany | RWX | Read-write by many nodes | EFS, FSx |
| ReadWriteOncePod | RWOP | Read-write by exactly **one Pod** in the whole cluster (GA in 1.29) | EBS (CSI) |

Access modes describe what the volume type **can** do; the PVC asks for one. Asking EBS for RWX fails: the PVC stays Pending.

Common mistake: a Deployment with `replicas: 3` and one RWO EBS PVC. The first Pod's node attaches it; Pods scheduled to other nodes hang in `ContainerCreating` with `Multi-Attach error for volume`. Either use one replica, use per-replica volumes (StatefulSet), use RWX storage (EFS), or better, keep apps stateless and put data in a database or S3.

### 10.2 Reclaim policy

What happens to the PV (and the real disk) when its PVC is deleted:

- `Delete`: the PV and the underlying EBS volume are deleted. Default for dynamically provisioned volumes. **Data is gone.**
- `Retain`: the PV stays (status `Released`) with the data. An admin must clean up or re-bind it manually. Use for important data.
- `Recycle`: deprecated; do not use.

You can change a PV's policy at any time:

```bash
kubectl patch pv pvc-9a8b7c6d-... -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

Also: deleting a namespace deletes its PVCs, which (with `Delete` policy) deletes the disks. Be very careful with `kubectl delete namespace` in environments that hold data.

### 10.3 Volume expansion

If the StorageClass has `allowVolumeExpansion: true`, edit the PVC's requested size upward:

```bash
kubectl patch pvc uploads -n payflow -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'
kubectl get pvc uploads -n payflow -w
```

EBS volumes grow online; the file system is resized by the CSI driver. You **cannot shrink** a PVC.

### 10.4 Volume snapshots

With the snapshot CRDs and the snapshot controller installed (EKS add-on), you can take EBS snapshots declaratively:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: ebs-snapclass
driver: ebs.csi.aws.com
deletionPolicy: Retain
---
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: uploads-2026-12-09
  namespace: payflow
spec:
  volumeSnapshotClassName: ebs-snapclass
  source:
    persistentVolumeClaimName: uploads
```

Restore by creating a new PVC with `dataSource` pointing at the snapshot. For whole-cluster backup and restore (objects + volumes), use **Velero** (file 05).

---

## 11. Kubernetes security overview: the 4 Cs

The Kubernetes docs describe security in four layers, the **4 Cs of cloud native security**. Each layer depends on the one outside it:

```text
+--------------------------------------------------------------+
| Cloud        AWS account, IAM, VPC, security groups, KMS     |
|  +--------------------------------------------------------+  |
|  | Cluster   API access, RBAC, admission, network policy, |  |
|  |           secrets encryption, audit logs, upgrades     |  |
|  |  +--------------------------------------------------+  |  |
|  |  | Container  image contents, scanning, signing,     |  |  |
|  |  |            securityContext, non-root, read-only   |  |  |
|  |  |  +--------------------------------------------+  |  |  |
|  |  |  | Code   dependencies, input validation,     |  |  |  |
|  |  |  |        secrets handling, TLS               |  |  |  |
|  |  |  +--------------------------------------------+  |  |  |
|  |  +--------------------------------------------------+  |  |
|  +--------------------------------------------------------+  |
+--------------------------------------------------------------+
```

The rest of this file focuses on the **Cluster** and **Container** layers: who can call the API (authentication, RBAC), what Pods may call in AWS (IRSA / Pod Identity), what containers are allowed to do (securityContext, Pod Security Admission), fair sharing (quotas), and what images may run (image policies). Networking controls were covered in file 03.

---

## 12. Authentication: users and ServiceAccounts

### 12.1 Two kinds of identities

- **Users** (humans, external systems): Kubernetes has **no User object**. Users are authenticated by something outside: client certificates, OIDC tokens from an identity provider (Okta, Entra ID, Auth0, Keycloak), or cloud IAM. On EKS, your **AWS IAM identity** (user or role, often via IAM Identity Center/SSO) is mapped to a Kubernetes username and groups.
- **ServiceAccounts**: identities **for Pods** (and in-cluster tools). They are real namespaced objects.

### 12.2 EKS access: access entries (and the old aws-auth ConfigMap)

How an IAM identity gets Kubernetes permissions on EKS:

- **Access entries** (the modern way, EKS API): you create an access entry for an IAM principal, and either attach an **EKS access policy** (such as `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`, optionally scoped to namespaces) or map it to Kubernetes **groups** that you bind with RBAC.
- **`aws-auth` ConfigMap** (legacy): a ConfigMap in `kube-system` mapping IAM ARNs to users/groups. Easy to break (one YAML mistake can lock everyone out). It is deprecated in favor of access entries; new clusters should use the `API` authentication mode.

```bash
aws eks create-access-entry --cluster-name payflow-prod \
  --principal-arn arn:aws:iam::123456789012:role/payflow-developers
aws eks associate-access-policy --cluster-name payflow-prod \
  --principal-arn arn:aws:iam::123456789012:role/payflow-developers \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=payflow
```

### 12.3 ServiceAccounts

Every namespace has a `default` ServiceAccount, and every Pod runs as some ServiceAccount (the `default` one unless you say otherwise). Best practice: **one ServiceAccount per application**, so you can grant each app exactly what it needs.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-api
  namespace: payflow
automountServiceAccountToken: false      # most apps never call the Kubernetes API
```

```yaml
spec:
  serviceAccountName: payments-api
  automountServiceAccountToken: false    # can also be set per Pod
```

How Pods get tokens today: the kubelet mounts a **projected, short-lived, audience-bound token** (by default refreshed hourly, valid about an hour) at `/var/run/secrets/kubernetes.io/serviceaccount/token`. Old clusters auto-created **long-lived token Secrets** for each ServiceAccount; that stopped in 1.24, and leftover legacy tokens are cleaned up automatically in newer versions. If a CI system outside the cluster needs a token, prefer short-lived tokens:

```bash
kubectl create token ci-deployer -n payflow --duration=1h
```

Why disable automount? If an attacker gets code execution in a Pod, the mounted token lets them call the Kubernetes API as that ServiceAccount. If the app does not need the API, do not give it a token.

---

## 13. RBAC

### 13.1 The model

**RBAC (Role-Based Access Control)** answers: "may **subject** S perform **verb** V on **resource** R (in namespace N)?"

- **Subjects**: users, groups, ServiceAccounts.
- **Verbs**: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`, plus special ones like `impersonate`, `bind`, `escalate`, and subresources like `pods/exec`, `pods/log`, `deployments/scale`.
- **Resources**: `pods`, `deployments`, `secrets`, ... identified by API group.

Four objects:

| Object | Scope | Purpose |
|---|---|---|
| **Role** | Namespace | A set of permissions inside one namespace |
| **ClusterRole** | Cluster | A set of permissions on cluster-scoped resources (nodes, namespaces, PVs), or a reusable set for any namespace |
| **RoleBinding** | Namespace | Gives a Role (or a ClusterRole) to subjects **within one namespace** |
| **ClusterRoleBinding** | Cluster | Gives a ClusterRole to subjects **across the whole cluster** |

```text
   Role / ClusterRole            RoleBinding / ClusterRoleBinding            Subjects
  "what can be done"   <-------- "who gets it, and where"  -------->  users, groups,
                                                                       ServiceAccounts
```

RBAC is **additive and deny-by-default**: there are no "deny" rules. A subject can do something only if at least one binding allows it.

Analogy: a Role is a job description ("can open the cash drawer, can print reports"). A RoleBinding is the contract assigning that job to a person at one branch. A ClusterRoleBinding assigns it at every branch.

### 13.2 Example 1: read-only access for developers in one namespace

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: app-reader
  namespace: payflow
rules:
  - apiGroups: [""]                                  # "" = core API group
    resources: ["pods", "pods/log", "services", "configmaps", "events", "persistentvolumeclaims"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["batch"]
    resources: ["jobs", "cronjobs"]
    verbs: ["get", "list", "watch"]
  # Note: no "secrets" and no "pods/exec"
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-read
  namespace: payflow
subjects:
  - kind: Group
    name: payflow-developers            # group name mapped from IAM (access entry) or OIDC
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: app-reader
  apiGroup: rbac.authorization.k8s.io
```

`roleRef` is **immutable**: to change which role a binding points to, delete and recreate the binding.

### 13.3 Example 2: a CI/CD ServiceAccount that can deploy to one namespace

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: payflow
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: payflow
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer
  namespace: payflow
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: payflow
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

(With GitOps, CI does not need cluster access at all; Argo CD inside the cluster applies changes. That is a security advantage, file 05.)

### 13.4 Example 3: reuse a ClusterRole in a namespace

Kubernetes ships **default ClusterRoles**: `cluster-admin` (everything), `admin` (almost everything in a namespace, including RBAC inside it), `edit` (read/write most objects, but not Roles/RoleBindings), `view` (read most objects, **excluding Secrets**). Bind them per namespace with a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: payments-team-edit
  namespace: payflow
subjects:
  - kind: Group
    name: payments-team
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole          # a ClusterRole...
  name: edit
  apiGroup: rbac.authorization.k8s.io
# ...bound by a RoleBinding = permissions apply ONLY in namespace payflow
```

### 13.5 Example 4: an app that reads ConfigMaps through the API

Some apps (leader election, operators, feature-flag readers) call the Kubernetes API:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: worker-leader-election
  namespace: payflow
rules:
  - apiGroups: ["coordination.k8s.io"]
    resources: ["leases"]
    verbs: ["get", "create", "update"]
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["worker-feature-flags"]     # only this one object
    verbs: ["get", "watch"]
```

### 13.6 Testing permissions

```bash
kubectl auth can-i create deployments -n payflow
kubectl auth can-i get secrets -n payflow --as=system:serviceaccount:payflow:ci-deployer
kubectl auth can-i --list -n payflow --as-group=payflow-developers --as=jane
kubectl auth whoami        # who does the API server think I am?
```

```text
no
```

If something fails with RBAC, the error is explicit:

```text
Error from server (Forbidden): deployments.apps is forbidden: User "system:serviceaccount:payflow:ci-deployer"
cannot delete resource "deployments" in API group "apps" in the namespace "payflow"
```

### 13.7 RBAC pitfalls and privilege escalation paths

- **`cluster-admin` for CI or apps**: one leaked token = whole cluster compromised.
- **Wildcards** (`resources: ["*"]`, `verbs: ["*"]`): grant future resources too.
- **`list`/`watch` on Secrets** reveal values, not just names.
- **`create pods`** (or Deployments, Jobs...) in a namespace lets someone mount any Secret and use any ServiceAccount in that namespace. Treat it as powerful.
- **`pods/exec`** = shell in running containers, with their secrets and network access.
- **`escalate`, `bind`, `impersonate`** let a subject grant itself more power.
- **Editing RoleBindings** = granting yourself anything the namespace allows.
- **Nodes, PVs, webhook configurations, CRDs** are cluster-wide; keep them to platform admins.
- Audit regularly: tools like `kubectl-who-can`, `rbac-tool`, `rakkess`, and EKS audit logs in CloudWatch.

---

## 14. AWS permissions for Pods: IRSA and EKS Pod Identity

### 14.1 The problem

`payments-api` needs to read from S3, send to SQS, and read from Secrets Manager. How should it get AWS credentials?

Bad options:

- **Access keys in a Secret**: long-lived, easy to leak, painful to rotate.
- **The node's IAM role** (instance profile): every Pod on the node gets the same permissions, including Pods that should have none. Any Pod could call the EC2 metadata service at `169.254.169.254` and borrow the node's role.

Good options: give each **ServiceAccount** its own IAM role with **short-lived, automatically rotated credentials**. AWS has two mechanisms.

### 14.2 IRSA (IAM Roles for Service Accounts)

How it works:

1. The EKS cluster has an **OIDC identity provider** URL. You register it in IAM once.
2. You create an IAM role whose **trust policy** says "trust tokens from this cluster's OIDC provider, for ServiceAccount `payflow:payments-api`".
3. You annotate the ServiceAccount with the role ARN.
4. An EKS webhook injects environment variables (`AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`) and a projected token into the Pod.
5. The AWS SDK (Node.js v3, .NET `AWSSDK`) automatically calls `sts:AssumeRoleWithWebIdentity` with the token and gets temporary credentials.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-api
  namespace: payflow
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/payflow-payments-api
```

The IAM role's trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:sub": "system:serviceaccount:payflow:payments-api",
        "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:aud": "sts.amazonaws.com"
      }
    }
  }]
}
```

With eksctl, all of this is one command:

```bash
eksctl create iamserviceaccount --cluster payflow-prod --namespace payflow --name payments-api \
  --attach-policy-arn arn:aws:iam::123456789012:policy/payflow-payments-api --approve
```

### 14.3 EKS Pod Identity (newer, simpler)

**EKS Pod Identity** (launched late 2023) does the same job with less setup:

1. Install the **EKS Pod Identity Agent** add-on (a DaemonSet).
2. Create an IAM role that trusts the service principal `pods.eks.amazonaws.com` (the same trust policy works for every cluster, no per-cluster OIDC provider).
3. Create a **Pod Identity association**: cluster + namespace + ServiceAccount → role. No annotation on the ServiceAccount.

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

```bash
aws eks create-pod-identity-association --cluster-name payflow-prod \
  --namespace payflow --service-account payments-api \
  --role-arn arn:aws:iam::123456789012:role/payflow-payments-api
```

The agent gives the SDK credentials through a container credentials endpoint (the SDK finds it via the `AWS_CONTAINER_CREDENTIALS_FULL_URI` env var that EKS injects). Session tags (cluster name, namespace, ServiceAccount) allow **ABAC** policies such as "a Pod may only read secrets tagged with its own namespace". Recent SDK versions are required. For tools like ESO, you associate the operator's ServiceAccount and usually omit explicit `auth` in the store so the SDK's default credential chain is used.

### 14.4 IRSA vs Pod Identity

| | IRSA | EKS Pod Identity |
|---|---|---|
| Setup per cluster | OIDC provider in IAM | Agent add-on |
| Role trust policy | Cluster-specific OIDC + SA condition | Generic `pods.eks.amazonaws.com`, reusable across clusters |
| Mapping | Annotation on the ServiceAccount | Association via the EKS API (fits Terraform well) |
| Works outside EKS (self-managed, other clouds) | Yes (any OIDC-capable cluster) | No, EKS only |
| Works on Fargate | Yes | Not on Fargate (check current docs) |
| Session tags / ABAC | Limited | Yes |

For new EKS work, Pod Identity is generally recommended; IRSA is still widely used and fully supported. Know both for interviews.

### 14.5 Block the node's metadata service

Even with IRSA or Pod Identity, a Pod could still try to use the node's role through IMDS. Block it:

- Set the EC2 launch template to **IMDSv2 required** with **hop limit 1**, so Pods (one extra network hop away) cannot reach it. This is the default for EKS-optimized node groups created by recent tooling, but verify.
- And/or a NetworkPolicy egress `except: 169.254.169.254/32` (shown in file 03).
- Keep the node role minimal (ECR read, CNI, SSM).

---

## 15. securityContext

### 15.1 What it is

The **securityContext** sets Linux security options for a Pod (`spec.securityContext`) or a container (`containers[].securityContext`, which overrides the Pod level). It controls which user the process runs as, which kernel capabilities it has, and whether it can write to its filesystem.

Containers share the host's kernel. A container running as root with broad capabilities is one kernel bug away from controlling the node. Locking down the securityContext shrinks that risk.

### 15.2 A hardened example

```yaml
spec:
  securityContext:                       # Pod level
    runAsNonRoot: true                   # refuse to start if the image would run as UID 0
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001                       # group ownership for mounted volumes, so the app can write
    seccompProfile:
      type: RuntimeDefault               # filter dangerous syscalls (default seccomp profile)
  containers:
    - name: api
      image: myregistry/payments-api:1.4.3
      securityContext:                   # container level
        allowPrivilegeEscalation: false  # no setuid tricks to gain more privileges
        readOnlyRootFilesystem: true     # attacker cannot drop tools or modify binaries
        privileged: false
        capabilities:
          drop: ["ALL"]                  # remove all Linux capabilities
          # add: ["NET_BIND_SERVICE"]    # only if binding to ports < 1024 (better: just use 8080)
      volumeMounts:
        - name: tmp
          mountPath: /tmp                # writable scratch space, since root FS is read-only
  volumes:
    - name: tmp
      emptyDir: {}
```

### 15.3 Field reference

| Field | Effect | Recommendation |
|---|---|---|
| `runAsNonRoot: true` | Kubelet refuses to start a container whose user is root | Always |
| `runAsUser` / `runAsGroup` | Force a UID/GID | Use a high UID (10001); match the image's `USER` |
| `fsGroup` | Volumes are made group-writable for this GID | When writing to PVCs |
| `allowPrivilegeEscalation: false` | Sets `no_new_privs` | Always |
| `readOnlyRootFilesystem: true` | Root filesystem mounted read-only | Always, with `emptyDir` for `/tmp` and cache dirs |
| `capabilities.drop: [ALL]` | Removes kernel capabilities (root-like powers split into pieces) | Always; add back only what is proven necessary |
| `privileged: true` | Full access to the host's devices | Never for apps (only special system agents) |
| `seccompProfile: RuntimeDefault` | Blocks rarely needed, risky syscalls | Always |
| `hostNetwork`, `hostPID`, `hostIPC` (Pod spec) | Share the node's namespaces | Never for apps |
| AppArmor / SELinux options | Mandatory access control profiles | Use defaults of your distribution; Bottlerocket uses SELinux |

### 15.4 Making images compatible

Your Docker knowledge applies directly:

```dockerfile
# Node.js
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
# The official node image includes a "node" user (UID 1000)
USER node
CMD ["node", "dist/server.js"]
```

```dockerfile
# ASP.NET Core (.NET 8+ images include the "app" user, UID 1654)
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "PayFlow.Api.dll"]
```

Note: `runAsNonRoot: true` can only verify a **numeric** user. If the image says `USER node` (a name), the kubelet cannot prove it is not root and refuses to start the container with an error like `container has runAsNonRoot and image has non-numeric user (node), cannot verify user is non-root`. Fix by setting `runAsUser: 1000` in the securityContext, or using a numeric `USER 1000` in the Dockerfile.

Common errors after hardening:

- `EACCES: permission denied, mkdir '/app/.cache'` / `Read-only file system`: mount an `emptyDir` at that path, or configure the app to write to `/tmp`.
- .NET: set `DOTNET_EnableDiagnostics=0` or mount `/tmp`, because the runtime creates diagnostic pipes in `/tmp`.
- NGINX (for the React app): the official image runs as root and writes to `/var/cache/nginx`; use `nginxinc/nginx-unprivileged` (listens on 8080) and mount `emptyDir`s for cache/run directories.

---

## 16. Pod Security Admission

### 16.1 History: PodSecurityPolicy is gone

**PodSecurityPolicy (PSP)** was the old cluster-wide mechanism to restrict Pod security settings. It was hard to use and confusing (which policy applied to which Pod depended on RBAC of the creator). It was deprecated in 1.21 and **removed in Kubernetes 1.25**. If you see PSP YAML (`policy/v1beta1`, kind `PodSecurityPolicy`), it is outdated.

### 16.2 Pod Security Standards and Pod Security Admission

The replacement has two parts:

- **Pod Security Standards (PSS)**: three predefined levels:
  - **privileged**: no restrictions (for system components such as CNI and CSI agents).
  - **baseline**: blocks known privilege escalations: no `privileged`, no `hostNetwork`/`hostPID`, no `hostPath`, no adding dangerous capabilities, and so on. Most apps run fine.
  - **restricted**: baseline plus hardening best practices: must run as non-root, must drop ALL capabilities, `allowPrivilegeEscalation: false`, seccomp `RuntimeDefault` (or Localhost), only certain volume types.
- **Pod Security Admission (PSA)**: a **built-in admission controller** (GA in 1.25) that applies those levels **per namespace**, using **labels**.

### 16.3 Namespace labels

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payflow
  labels:
    pod-security.kubernetes.io/enforce: restricted          # reject violating Pods
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: restricted            # record violations in the audit log
    pod-security.kubernetes.io/warn: restricted             # show warnings to the user (kubectl)
```

Three modes:

| Mode | Effect |
|---|---|
| `enforce` | Pods that violate the level are **rejected** |
| `audit` | Violations are recorded in the API server audit log, Pod is allowed |
| `warn` | User gets a warning in kubectl output, Pod is allowed |

What a rejection looks like (note: for a Deployment, the Deployment is accepted, but its **ReplicaSet fails to create Pods**; you see it in the ReplicaSet's events and the Deployment's Pods never appear):

```text
Error from server (Forbidden): error when creating "pod.yaml": pods "debug" is forbidden:
violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false
(container "debug" must set securityContext.allowPrivilegeEscalation=false),
unrestricted capabilities (container "debug" must set securityContext.capabilities.drop=["ALL"]),
runAsNonRoot != true (pod or container "debug" must set securityContext.runAsNonRoot=true),
seccompProfile (pod or container "debug" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
```

```bash
kubectl get rs -n payflow
kubectl describe rs payments-api-5f6b7d9c8 -n payflow      # Events: FailedCreate ... violates PodSecurity
```

### 16.4 Rolling it out safely

1. Label existing namespaces with `warn` and `audit` at `restricted` first. Fix warnings.
2. Dry-run enforcement: `kubectl label --dry-run=server --overwrite ns payflow pod-security.kubernetes.io/enforce=restricted` shows which existing Pods would violate it.
3. Switch `enforce` to `baseline`, then `restricted`.
4. Keep `kube-system` and agent namespaces (monitoring with node-exporter, CNI) at `privileged` or `baseline` as needed.

PSA is intentionally simple: whole namespaces, three levels, no exceptions per Pod and no mutation. For custom rules ("images must come from our ECR", "every Deployment needs resource limits", "add default labels"), use a policy engine (section 18).

---

## 17. Namespaces, ResourceQuota and LimitRange

### 17.1 Namespaces as a tenancy unit

Namespaces (file 01) are where most controls attach:

| Control | Attached per namespace |
|---|---|
| RBAC Roles and RoleBindings | Yes |
| Pod Security Admission level | Yes (labels) |
| NetworkPolicies | Yes |
| ResourceQuota | Yes |
| LimitRange | Yes |

A common layout for PayFlow on a shared cluster:

```text
cluster
 |- payflow-dev        team: payments, PSA restricted, quota small
 |- payflow-staging    team: payments, PSA restricted, quota medium
 |- payflow            (production often lives in a separate cluster/account instead)
 |- identity           team: identity
 |- monitoring         platform team, PSA privileged (node-exporter)
 |- ingress-system     platform team
 |- external-secrets   platform team
 '- kube-system        AWS/EKS add-ons
```

Many companies (especially regulated ones) separate **production into its own cluster and AWS account**, and use namespaces for teams and apps inside each cluster. The blast radius of a mistake is then one environment.

### 17.2 ResourceQuota: a budget per namespace

A **ResourceQuota** caps the **total** resources and object counts a namespace can use. It prevents one team from consuming the whole cluster.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payflow-dev-quota
  namespace: payflow-dev
spec:
  hard:
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.memory: 32Gi
    pods: "50"
    services.loadbalancers: "0"           # no expensive load balancers in dev
    persistentvolumeclaims: "10"
    requests.storage: 200Gi
    gp3.storageclass.storage.k8s.io/requests.storage: 200Gi   # per StorageClass
    count/deployments.apps: "30"
    secrets: "50"
```

```bash
kubectl describe resourcequota payflow-dev-quota -n payflow-dev
```

```text
Name:                   payflow-dev-quota
Namespace:              payflow-dev
Resource                Used    Hard
--------                ----    ----
limits.memory           6Gi     32Gi
pods                    14      50
requests.cpu            2650m   8
requests.memory         5Gi     16Gi
services.loadbalancers  0       0
```

Important side effect: **once a quota covers `requests.cpu` or `limits.memory`, every new Pod in that namespace must specify those values**, or it is rejected:

```text
Error creating: pods "worker-abc" is forbidden: failed quota: payflow-dev-quota:
must specify limits.memory for: worker; requests.cpu for: worker
```

The fix is a **LimitRange** that supplies defaults.

Quota is checked at **creation time**. A Deployment that would exceed the quota is accepted, but its ReplicaSet cannot create the extra Pods (look at the ReplicaSet events: `exceeded quota`).

### 17.3 LimitRange: defaults and bounds per container

A **LimitRange** sets **defaults** for containers that do not declare requests/limits, and **min/max** bounds per container, Pod or PVC.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: payflow-dev
spec:
  limits:
    - type: Container
      defaultRequest:          # used as the request if none is given
        cpu: 100m
        memory: 128Mi
      default:                 # used as the limit if none is given
        memory: 256Mi
      max:
        cpu: "2"
        memory: 2Gi
      min:
        cpu: 50m
        memory: 64Mi
    - type: PersistentVolumeClaim
      max:
        storage: 50Gi
```

LimitRange is applied by an **admission controller** when Pods are created; it does not change running Pods.

| | ResourceQuota | LimitRange |
|---|---|---|
| Scope | Total for the whole namespace | Each container / Pod / PVC |
| Purpose | Budget, fairness between teams | Sensible defaults, prevent extremes |
| Without the other | Pods without requests are rejected | Pods get defaults but total usage is unbounded |

Use both together in shared clusters.

### 17.4 PriorityClasses (related)

When a cluster is full, a **PriorityClass** decides which Pods are more important. Higher-priority Pods can **preempt** (evict) lower-priority ones to get scheduled.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: payments-critical
value: 100000
globalDefault: false
description: "Customer-facing payment path"
```

```yaml
spec:
  priorityClassName: payments-critical
```

Built-in `system-cluster-critical` and `system-node-critical` are for cluster components. ResourceQuotas can limit how many Pods of a priority class a namespace may run.

---

## 18. Image policies and supply chain security

### 18.1 Why

The image is everything that runs. A compromised or vulnerable image bypasses all your RBAC and network rules. In fintech, auditors ask: "How do you know only approved, scanned images run in production?"

Layers of defense:

1. **Trusted registries**: only pull from your private registry (Amazon **ECR**), not random Docker Hub images.
2. **Immutable tags or digests**: never `latest`. Pin with a digest for maximum certainty: `payments-api@sha256:3b1f...`. Enable **tag immutability** in ECR so `1.4.3` can never be overwritten.
3. **Scanning**: scan for known vulnerabilities (CVEs) in CI (Trivy, Grype, Snyk) and in the registry (**ECR enhanced scanning** with Amazon Inspector). Fail builds on critical vulnerabilities.
4. **Minimal base images**: distroless, chiseled .NET images, Alpine, or Chainguard/Wolfi images: fewer packages, fewer CVEs, no shell for attackers.
5. **SBOM** (Software Bill of Materials): a list of every package in the image (Syft, `docker buildx --sbom`), so you can answer "are we affected by this new CVE?" quickly.
6. **Signing and verification**: sign images in CI (**Sigstore cosign**, or **AWS Signer** with the Notation tool), and **verify signatures at admission** so unsigned images are rejected.
7. **Admission policies**: enforce all of the above in the cluster.

### 18.2 imagePullPolicy refresher

| Value | Behavior |
|---|---|
| `IfNotPresent` | Pull only if the node does not already have the image. Default for tagged images other than `latest`. |
| `Always` | Check the registry every time the container starts (cheap if the image is cached; only the manifest is checked). Default for `:latest` or no tag. |
| `Never` | Never pull; must already be on the node. |

With mutable tags and `IfNotPresent`, different nodes can run **different images under the same tag**. Another reason for immutable tags.

### 18.3 Admission policy engines

Admission controllers (file 01) can validate or mutate objects as they are created. Three main options for custom rules:

| Tool | Language | Notes |
|---|---|---|
| **ValidatingAdmissionPolicy** (built-in) | CEL (Common Expression Language) expressions | **GA since 1.30.** No extra software, runs in the API server. Validation only; **MutatingAdmissionPolicy** is newer and still maturing. |
| **Kyverno** | Policies written as Kubernetes YAML | Very popular, easy to read. Validate, mutate, generate resources, verify image signatures. |
| **OPA Gatekeeper** | Rego language | Powerful, general-purpose policy engine (Open Policy Agent), common in large enterprises. |

### 18.4 Example: only allow images from our ECR (ValidatingAdmissionPolicy)

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: images-from-ecr-only
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  validations:
    - expression: >-
        object.spec.containers.all(c, c.image.startsWith('123456789012.dkr.ecr.us-east-1.amazonaws.com/')) &&
        (!has(object.spec.initContainers) ||
          object.spec.initContainers.all(c, c.image.startsWith('123456789012.dkr.ecr.us-east-1.amazonaws.com/')))
      message: "Images must come from the PayFlow ECR registry."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: images-from-ecr-only
spec:
  policyName: images-from-ecr-only
  validationActions: ["Deny"]          # or ["Warn", "Audit"] while rolling out
  matchResources:
    namespaceSelector:
      matchLabels:
        policy.payflow.example/enforce-images: "true"
```

### 18.5 Example: the same rule plus "no latest tag" with Kyverno

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: image-rules
spec:
  validationFailureAction: Enforce        # or Audit
  background: true
  rules:
    - name: trusted-registry
      match:
        any:
          - resources:
              kinds: ["Pod"]
              namespaces: ["payflow*"]
      validate:
        message: "Images must come from the PayFlow ECR registry."
        pattern:
          spec:
            containers:
              - image: "123456789012.dkr.ecr.us-east-1.amazonaws.com/*"
    - name: no-latest-tag
      match:
        any:
          - resources:
              kinds: ["Pod"]
      validate:
        message: "The ':latest' tag is not allowed; use a version tag or digest."
        pattern:
          spec:
            containers:
              - image: "!*:latest"
```

(Kyverno's newer releases also introduce CEL-based policy types; the classic `ClusterPolicy` remains widely used.)

Kyverno can also **verify signatures** with `verifyImages` rules (cosign keys, keyless signing with OIDC identities, or Notation/AWS Signer), and rewrite tags to digests so what runs is exactly what was verified.

### 18.6 Other useful policies to enforce

- Every container sets CPU/memory requests and a memory limit.
- Every Deployment in production has at least 2 replicas and a PodDisruptionBudget.
- Required labels (`app.kubernetes.io/name`, `team`, `cost-center`) for ownership and cost reports.
- No `hostPath`, no privileged (PSA covers this; policy engines can add exceptions per workload).
- Ingress hosts must be under `*.payflow.example`.
- Services of type LoadBalancer only in certain namespaces.

---

## 19. Common mistakes

1. **Committing Secret YAML with real values to Git** (base64 is not protection). Use ESO, Sealed Secrets or SOPS.
2. **Thinking base64 = encrypted.** It is an encoding.
3. **Expecting env vars to change after editing a ConfigMap/Secret.** Restart Pods, or mount as files.
4. **`subPath` mounts and expecting updates.** They never update.
5. **`echo` without `-n`** when base64-encoding: a trailing newline breaks passwords.
6. **Granting `get/list secrets` or `create pods` too widely**, or using `cluster-admin` for CI.
7. **Long-lived AWS access keys in Secrets** instead of IRSA/Pod Identity; not blocking IMDS for Pods.
8. **Using the `default` ServiceAccount** for everything, with automounted tokens.
9. **RWO EBS volume with several replicas** across nodes: Multi-Attach errors.
10. **`Immediate` volume binding with EBS**: volume node affinity conflicts. Use `WaitForFirstConsumer`.
11. **`reclaimPolicy: Delete` for important data** and then deleting the namespace.
12. **No EBS CSI driver on EKS**: PVCs Pending forever.
13. **Copying PodSecurityPolicy examples** (removed in 1.25).
14. **Enforcing `restricted` PSA without testing**: Deployments silently create no Pods (check ReplicaSet events).
15. **`runAsNonRoot` with a named (non-numeric) `USER`**: container fails to start; set `runAsUser`.
16. **ResourceQuota without LimitRange**: Pods without requests are rejected.
17. **Mutable image tags** and no scanning or signature verification.

---

## 20. Key takeaways

- Keep configuration out of images. **ConfigMaps** for settings, **Secrets** for sensitive values; consume them as **env vars** (simple, never updated live) or **files** (safer for secrets, updated live except with subPath).
- **base64 is encoding, not encryption.** Protect Secrets with tight RBAC, **KMS encryption at rest**, and keep values out of Git with **External Secrets Operator** (AWS Secrets Manager → K8s Secret), the **Secrets Store CSI Driver** (files mounted from AWS), Sealed Secrets or SOPS.
- **Volumes** outlive containers; **PVCs** request storage, **PVs** are the storage, **StorageClasses** provision it dynamically. On EKS use the **EBS CSI driver** with **gp3**, `encrypted: "true"` and **`WaitForFirstConsumer`**; EBS is **RWO and zonal**, **EFS** is RWX. Mind the **reclaim policy**. Prefer RDS and S3 for production data.
- **RBAC**: Role/ClusterRole define permissions; RoleBinding/ClusterRoleBinding assign them to users, groups and **ServiceAccounts**. Deny by default, additive, least privilege. Watch for escalation paths (secrets, pods/exec, create pods, bind/escalate).
- On EKS, humans get access via **access entries** (replacing the aws-auth ConfigMap). Pods get AWS permissions via **IRSA** or **EKS Pod Identity**, never static keys; block IMDS for Pods.
- Harden containers with **securityContext**: non-root, no privilege escalation, drop ALL capabilities, read-only root filesystem, seccomp RuntimeDefault.
- **PodSecurityPolicy was removed in 1.25.** Use **Pod Security Admission** namespace labels (`enforce`/`audit`/`warn` at `privileged`/`baseline`/`restricted`).
- **ResourceQuota** caps a namespace's totals; **LimitRange** sets per-container defaults and bounds.
- Secure the supply chain: private registry, immutable tags/digests, scanning, SBOMs, signing, and admission policies (**ValidatingAdmissionPolicy**, **Kyverno**, **Gatekeeper**).

---

## 21. Interview questions

**1. What is the difference between a ConfigMap and a Secret?**
Both store key-value configuration that Pods consume as environment variables or files. Secrets are meant for sensitive data: they can be encrypted at rest with KMS, are mounted on tmpfs, are hidden by default in kubectl output, and are usually restricted much more tightly by RBAC. Technically, Secret values are only base64-encoded, so the real protection comes from RBAC and encryption.

**2. Are Kubernetes Secrets secure?**
Not by default in every sense. base64 is just an encoding, so anyone with read access to the Secret or to etcd can see the value. You secure them with least-privilege RBAC (including on Pod creation, which grants indirect access), encryption at rest with KMS (EKS does this by default with envelope encryption), keeping them out of Git with tools like External Secrets Operator, and short-lived, rotated credentials.

**3. How would you manage secrets for an EKS application?**
I would store them in AWS Secrets Manager (or SSM Parameter Store) and sync them with the External Secrets Operator. Only an ExternalSecret pointer lives in Git, and the operator authenticates with IRSA or Pod Identity and refreshes values on rotation. Alternatively, the Secrets Store CSI Driver mounts them directly as files. Either way, the app's own AWS access also uses IRSA or Pod Identity, not static keys.

**4. Env vars or mounted files for secrets?**
Files are generally safer: env vars leak more easily through logs, crash dumps, debug endpoints and child processes. Mounted files (without subPath) can also be updated without a restart. Env vars are simpler and very common, but in that case avoid logging configuration and plan restarts on rotation.

**5. What happens to a running Pod when you update a ConfigMap?**
Environment variables do not change until the container restarts. Files from a ConfigMap volume are updated eventually by the kubelet, usually within a minute, unless they were mounted with subPath. Teams usually trigger a rollout with a checksum annotation, a hashed ConfigMap name, or `kubectl rollout restart`.

**6. Explain PV, PVC and StorageClass.**
A PersistentVolume is a cluster-scoped piece of real storage. A PersistentVolumeClaim is a namespaced request for storage with a size, access mode and class, and Pods reference PVCs. A StorageClass names a provisioner and its parameters, so when a PVC asks for that class, a CSI driver creates the volume and PV automatically.

**7. What are the access modes?**
ReadWriteOnce allows read-write from one node, ReadOnlyMany read-only from many nodes, ReadWriteMany read-write from many nodes, and ReadWriteOncePod read-write from a single Pod. On AWS, EBS supports RWO and RWOP, and EFS supports RWX.

**8. Why use `volumeBindingMode: WaitForFirstConsumer`?**
EBS volumes are zonal. With Immediate binding, the volume might be created in a zone where the Pod cannot be scheduled, leaving the Pod Pending with a volume node affinity conflict. WaitForFirstConsumer delays provisioning until the scheduler picks a node, then creates the volume in that node's zone.

**9. What is a reclaim policy?**
It decides what happens to a PV and its underlying disk when the PVC is released. Delete removes the disk, which is the default for dynamic provisioning. Retain keeps it for manual recovery. For important data use Retain, plus snapshots or Velero backups.

**10. Explain RBAC objects.**
A Role grants permissions (verbs on resources) within a namespace, and a ClusterRole grants them cluster-wide or serves as a reusable template. A RoleBinding assigns a Role or ClusterRole to subjects in one namespace, and a ClusterRoleBinding assigns a ClusterRole across the cluster. RBAC is additive and deny-by-default.

**11. How would you give a developer read-only access to one namespace on EKS?**
Map their IAM role to a Kubernetes group with an EKS access entry, then create a RoleBinding in that namespace binding the group to the built-in `view` ClusterRole, which excludes Secrets, or to a custom Role. Alternatively, associate the AmazonEKSViewPolicy access policy scoped to that namespace. I would verify with `kubectl auth can-i --as`.

**12. What is a ServiceAccount, and why disable token automounting?**
A ServiceAccount is the identity a Pod uses to authenticate to the Kubernetes API and, through IRSA or Pod Identity, to AWS. Pods automatically get a short-lived token mounted. If the app never calls the Kubernetes API, disabling automount removes a credential an attacker could abuse after compromising the container.

**13. Explain IRSA and EKS Pod Identity.**
Both let Pods assume an IAM role tied to their ServiceAccount, with temporary, automatically rotated credentials, instead of using node roles or static keys. IRSA uses the cluster's OIDC provider, a role trust policy conditioned on the ServiceAccount, and an annotation on the ServiceAccount. Pod Identity uses an agent add-on, a generic `pods.eks.amazonaws.com` trust policy and an association created through the EKS API, which is simpler to manage across clusters.

**14. Why block IMDS from Pods?**
The EC2 instance metadata service exposes the node's IAM role credentials. Any Pod that can reach it could act with the node's permissions, bypassing per-Pod roles. Requiring IMDSv2 with a hop limit of 1 and/or a NetworkPolicy blocking 169.254.169.254 prevents this.

**15. What replaced PodSecurityPolicy?**
PSP was removed in Kubernetes 1.25. It was replaced by Pod Security Admission, a built-in admission controller that applies the Pod Security Standards (privileged, baseline, restricted) per namespace through labels, in enforce, audit or warn mode. For custom policies, teams add Kyverno, Gatekeeper or ValidatingAdmissionPolicy.

**16. What securityContext settings would you apply to an API container?**
runAsNonRoot with a numeric non-root UID, allowPrivilegeEscalation false, readOnlyRootFilesystem true with an emptyDir for /tmp, capabilities drop ALL, and seccompProfile RuntimeDefault. Never privileged or host namespaces. This meets the restricted Pod Security Standard.

**17. ResourceQuota vs LimitRange?**
A ResourceQuota limits the total resources and object counts in a namespace, such as total CPU requests, memory limits, number of Pods or LoadBalancers. A LimitRange sets default requests and limits and min/max values per container, Pod or PVC. With a compute quota, Pods must declare requests and limits, so a LimitRange supplying defaults is usually added alongside.

**18. How do you ensure only trusted images run in the cluster?**
Use a private registry like ECR with tag immutability, scan images in CI and in the registry, and build from minimal base images. Sign images in CI with cosign or AWS Signer, then enforce at admission with Kyverno, Gatekeeper or ValidatingAdmissionPolicy: allowed registries only, no latest tag, and valid signatures, ideally pinning digests.

**19. A Deployment shows 0/3 ready and no Pods exist. What could be wrong?**
The ReplicaSet may be failing to create Pods. Common reasons are a Pod Security Admission violation, a ResourceQuota being exceeded or requiring requests and limits, or an admission webhook or policy denial. `kubectl describe rs` shows FailedCreate events with the reason.

**20. Can namespaces provide strong multi-tenancy?**
They provide soft multi-tenancy: RBAC, quotas, Pod Security levels and NetworkPolicies are applied per namespace, but tenants still share nodes, the kernel and the control plane. For untrusted tenants or strict regulatory separation, use separate clusters (often separate AWS accounts), or add stronger isolation such as dedicated node pools or sandboxed runtimes.

