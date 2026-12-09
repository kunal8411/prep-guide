# 05 Scaling, Operations and Production

> Part of the Kubernetes study path. Read files 01–04 first. This file is about running Kubernetes for real: scaling automatically, packaging and deploying with Helm, Kustomize and GitOps, releasing safely, observing what happens, operating Amazon EKS, upgrading and backing up clusters, and a troubleshooting playbook for the problems you will actually meet.

---

## What you will learn

- The three layers of autoscaling: **HPA** (more Pods), **VPA** (bigger Pods), **Cluster Autoscaler / Karpenter** (more nodes), plus **KEDA** for event-driven scaling (queues, cron, scale to zero).
- **Helm**: charts, values, templates, releases, upgrade and rollback, hooks.
- **Kustomize**: bases and overlays without templates.
- **GitOps** with **Argo CD** and **Flux**: Git as the source of truth, drift detection, sync.
- **Deployment strategies**: rolling, blue/green, canary, and progressive delivery with **Argo Rollouts**.
- **Observability**: metrics with **Prometheus** and **Grafana**, logs with **Fluent Bit**, traces with **OpenTelemetry**, and what to alert on.
- **Amazon EKS** specifics: managed node groups, Fargate profiles, Auto Mode, add-ons, access, upgrades.
- **Cluster upgrades** and **backup with Velero**.
- A **troubleshooting playbook**: CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, service not reachable, readiness failing, DNS issues, node NotReady.

## Table of contents

1. [Autoscaling overview](#1-autoscaling-overview)
2. [Horizontal Pod Autoscaler (HPA)](#2-horizontal-pod-autoscaler-hpa)
3. [Vertical Pod Autoscaler (VPA)](#3-vertical-pod-autoscaler-vpa)
4. [Node autoscaling: Cluster Autoscaler and Karpenter](#4-node-autoscaling-cluster-autoscaler-and-karpenter)
5. [KEDA: event-driven autoscaling](#5-keda-event-driven-autoscaling)
6. [Helm](#6-helm)
7. [Kustomize](#7-kustomize)
8. [GitOps with Argo CD and Flux](#8-gitops-with-argo-cd-and-flux)
9. [Deployment strategies and Argo Rollouts](#9-deployment-strategies-and-argo-rollouts)
10. [Observability: metrics, logs, traces](#10-observability-metrics-logs-traces)
11. [Amazon EKS specifics](#11-amazon-eks-specifics)
12. [Cluster upgrades](#12-cluster-upgrades)
13. [Backup and disaster recovery with Velero](#13-backup-and-disaster-recovery-with-velero)
14. [Troubleshooting playbook](#14-troubleshooting-playbook)
15. [Production readiness checklist](#15-production-readiness-checklist)
16. [Common mistakes](#16-common-mistakes)
17. [Key takeaways](#17-key-takeaways)
18. [Interview questions](#18-interview-questions)

---

## 1. Autoscaling overview

Traffic for a payments app is not flat: salary day, month end, marketing campaigns, and a quiet night. Paying for peak capacity all the time is wasteful; having too little at peak loses money and trust. Kubernetes autoscaling works on three layers:

```text
             +----------------------------------------------------------+
  load ----> | HPA / KEDA: change the NUMBER of Pods (scale out/in)     |
             +----------------------------------------------------------+
                         | new Pods need room; if none -> Pending
                         v
             +----------------------------------------------------------+
             | Cluster Autoscaler / Karpenter: change the NUMBER of     |
             | NODES (add nodes for Pending Pods, remove idle nodes)    |
             +----------------------------------------------------------+

             +----------------------------------------------------------+
             | VPA: change the SIZE (requests) of each Pod (scale up)   |
             +----------------------------------------------------------+
```

- **Horizontal** scaling = more copies. Best for stateless apps.
- **Vertical** scaling = bigger copies. Useful when an app cannot run in parallel, or to right-size requests.
- **Node** autoscaling makes room for Pods, and removes nodes that are not needed.

They work together: HPA adds Pods, some are Pending because nodes are full, Karpenter adds a node, Pods start. At night HPA removes Pods, nodes become underused, Karpenter consolidates them.

---

## 2. Horizontal Pod Autoscaler (HPA)

### 2.1 How it works

The **HPA** is a controller that periodically (every 15 s by default) reads metrics for the Pods of a target (Deployment, StatefulSet, or anything with a `scale` subresource) and sets `replicas` to:

```text
desiredReplicas = ceil( currentReplicas × currentMetricValue / targetMetricValue )
```

Example: 4 Pods, average CPU 90% of requests, target 60%: `ceil(4 × 90 / 60) = 6` Pods.

Important: **CPU and memory utilization percentages are relative to the Pod's requests**, not limits, and not the node. Without CPU requests, a CPU-based HPA cannot work (it reports `<unknown>`).

### 2.2 Metrics sources

| Metric type | Comes from | Example |
|---|---|---|
| **Resource** (CPU, memory) | **metrics-server** (Resource Metrics API, `metrics.k8s.io`) | Average CPU 60% of requests |
| **Pods** (custom, per Pod) | **Custom Metrics API** (`custom.metrics.k8s.io`) served by an adapter such as Prometheus Adapter | Requests per second per Pod |
| **Object** (custom, one object) | Custom Metrics API | Requests per second on an Ingress |
| **External** (outside the cluster) | **External Metrics API** (`external.metrics.k8s.io`), e.g. KEDA or a cloud adapter | SQS queue length |

**metrics-server** is a small cluster add-on that collects CPU/memory usage from each kubelet every ~15 s and keeps only the latest values in memory. It powers `kubectl top` and resource-based HPA. It is **not** a monitoring system (no history); that is Prometheus' job. On EKS install it as a community add-on or with Helm; on kind it needs `--kubelet-insecure-tls`.

```bash
kubectl top pods -n payflow
```

```text
NAME                            CPU(cores)   MEMORY(bytes)
payments-api-5f6b7d9c8-abcde    180m         301Mi
payments-api-5f6b7d9c8-fghij    165m         296Mi
```

### 2.3 An HPA for the API

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payments-api
  namespace: payflow
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payments-api
  minReplicas: 3                      # keep HA even at night
  maxReplicas: 20                     # cost and downstream (DB connections) safety cap
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60      # % of CPU request
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 75
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0   # react immediately to spikes
      policies:
        - type: Percent
          value: 100                  # at most double every 30 s
          periodSeconds: 30
        - type: Pods
          value: 4                    # or add 4 Pods per 30 s
          periodSeconds: 30
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300 # wait 5 minutes of lower load before removing Pods (prevents flapping)
      policies:
        - type: Percent
          value: 20
          periodSeconds: 60
```

With several metrics, the HPA computes a replica count for each and uses the **highest**.

```bash
kubectl get hpa -n payflow
```

```text
NAME           REFERENCE                 TARGETS                         MINPODS   MAXPODS   REPLICAS   AGE
payments-api   Deployment/payments-api   cpu: 42%/60%, memory: 58%/75%   3         20        3          2d
```

```bash
kubectl describe hpa payments-api -n payflow      # events show each scaling decision and why
```

Quick imperative version (for practice):

```bash
kubectl autoscale deployment payments-api --cpu-percent=60 --min=3 --max=20 -n payflow
```

### 2.4 Custom metrics example: requests per second

CPU is a proxy. Often a better signal is **requests per second per Pod** or **latency**. With Prometheus and the Prometheus Adapter exposing `http_requests_per_second`:

```yaml
metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "50"            # 50 rps per Pod
```

For queue-based scaling, KEDA (section 5) is much simpler than writing adapters.

### 2.5 HPA rules and pitfalls

- **Do not set `replicas` in the Deployment YAML when an HPA manages it** (or GitOps/`kubectl apply` will keep resetting it). Remove the field, or let Helm omit it when autoscaling is enabled.
- **Do not combine HPA on CPU/memory with VPA on the same resource** for the same workload: they fight.
- **Memory-based scaling** works poorly for runtimes that do not release memory (Node.js, .NET, JVM keep the heap); scaling out does not reduce per-Pod memory. Prefer CPU or request-rate metrics.
- **Startup CPU spikes** (JIT compilation in .NET) can trigger needless scale-ups; the HPA ignores CPU of Pods that are not yet ready for a short period, and startup probes help.
- **Max replicas vs downstream capacity**: 20 API Pods × 20 DB connections each = 400 connections. Can Postgres/RDS handle that? Use connection pooling (PgBouncer, RDS Proxy).
- **minReplicas ≥ 2** (usually 3) for availability.
- HPA reacts in tens of seconds; nodes take a minute or more. For predictable peaks, pre-scale (KEDA cron trigger or a scheduled change of minReplicas).

---

## 3. Vertical Pod Autoscaler (VPA)

### 3.1 What it does

The **VPA** watches actual CPU/memory usage over time and **recommends or applies** better **requests** (and proportional limits). It solves "what should my requests be?". It is a separate project (kubernetes/autoscaler), not installed by default.

Components: **recommender** (computes recommendations from history), **updater** (evicts Pods that are far from the recommendation), **admission controller** (sets the new requests on new Pods).

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: worker
  namespace: payflow
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: worker
  updatePolicy:
    updateMode: "Off"                 # "Off" = recommend only; "Initial" = only at Pod creation;
                                      # "Recreate" = evict to apply; "InPlaceOrRecreate" = resize in place when possible
  resourcePolicy:
    containerPolicies:
      - containerName: worker
        minAllowed: { cpu: 50m, memory: 128Mi }
        maxAllowed: { cpu: "2", memory: 2Gi }
        controlledResources: ["cpu", "memory"]
```

```bash
kubectl describe vpa worker -n payflow
```

```text
  Recommendation:
    Container Recommendations:
      Container Name:  worker
      Lower Bound:     cpu: 60m,  memory: 180Mi
      Target:          cpu: 120m, memory: 260Mi
      Upper Bound:     cpu: 400m, memory: 610Mi
```

### 3.2 How to use VPA in practice

- Start with **`updateMode: "Off"`** everywhere to get right-sizing recommendations without risk. Many teams never go beyond this; tools like Goldilocks show VPA recommendations in a dashboard.
- Automatic modes restart Pods (unless in-place resize applies, which became stable in Kubernetes 1.35; VPA's `InPlaceOrRecreate` mode uses it). Make sure PDBs and multiple replicas protect availability.
- Do not use VPA and HPA on the same CPU/memory metric for one workload. A valid combination: HPA on a custom metric (rps, queue length) + VPA on CPU/memory.

---

## 4. Node autoscaling: Cluster Autoscaler and Karpenter

### 4.1 The problem

HPA creates Pods. If no node has room, those Pods are **Pending** with `Insufficient cpu`. Someone must add nodes, and later remove idle nodes to save money.

### 4.2 Cluster Autoscaler (CA)

The **Cluster Autoscaler** is the original Kubernetes node autoscaler, working with cloud node groups (on AWS: **Auto Scaling Groups**, typically EKS managed node groups).

- **Scale up**: when Pods are Pending because of insufficient resources, CA simulates which node group could fit them and increases that group's desired size.
- **Scale down**: when a node's requested resources are below a threshold (default 50%) for a while (default 10 minutes) and its Pods can move elsewhere, CA drains and removes it (respecting PDBs).
- Limitations: works per node group, each group has one instance type (or similar types), so you need many groups for flexibility; scaling is relatively slow (ASG → EC2 → join cluster).

### 4.3 Karpenter

**Karpenter** is a node provisioner created by AWS, now a CNCF/Kubernetes SIG Autoscaling project (v1 API since 2024). It does not use node groups. It looks at Pending Pods directly and **launches the best-fitting EC2 instances** (any type, size, architecture, Spot or On-Demand) through the EC2 Fleet API, usually faster than CA.

Key objects:

- **NodePool**: what kind of nodes Karpenter may create (instance categories, architectures, capacity types, zones, taints, limits, disruption rules).
- **EC2NodeClass**: AWS-specific settings (AMI family such as Bottlerocket or AL2023, subnets, security groups, IAM role, block devices).

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      expireAfter: 720h               # replace nodes after 30 days (fresh AMIs, patching)
  limits:
    cpu: "200"                        # never more than 200 vCPUs in this pool
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
      - nodes: "10%"                  # disrupt at most 10% of nodes at a time
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiSelectorTerms:
    - alias: bottlerocket@latest      # pin a specific version in production
  role: KarpenterNodeRole-payflow-prod
  subnetSelectorTerms:
    - tags: { karpenter.sh/discovery: payflow-prod }
  securityGroupSelectorTerms:
    - tags: { karpenter.sh/discovery: payflow-prod }
```

**Consolidation**: Karpenter continuously checks whether Pods could run on fewer or cheaper nodes and replaces nodes accordingly (respecting PDBs and disruption budgets). Combined with Spot instances, this can cut compute cost dramatically. Critical workloads use node affinity for `on-demand` (file 02) and PDBs.

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Unit | Node groups (ASGs) | Individual instances chosen per need |
| Instance flexibility | One shape per group | Any matching type, picks cheapest that fits |
| Speed | Slower (ASG) | Faster (direct EC2 Fleet) |
| Cost optimization | Scale down idle nodes | Consolidation, Spot diversification, bin packing |
| Clouds | Many | AWS (mature), Azure provider exists |
| On EKS today | Still supported | Generally preferred; **EKS Auto Mode** runs Karpenter for you |

### 4.4 Spot instances

**Spot** instances are spare EC2 capacity at up to ~90% discount, but AWS can reclaim them with a **2-minute warning**. Karpenter handles the interruption notice (via an SQS queue of EC2 events) by cordoning and draining the node early. Use Spot for stateless, replicated, interruption-tolerant workloads (workers, dev environments, batch). Keep the payment path on On-Demand or a mix with enough replicas and PDBs.

---

## 5. KEDA: event-driven autoscaling

### 5.1 Why

The HPA is great for CPU, but many workloads should scale on **events**: the number of messages in an SQS queue, Kafka consumer lag, a Prometheus query, a cron schedule. And sometimes to **zero** (no messages = no Pods = no cost). The plain HPA cannot scale to zero.

**KEDA** (Kubernetes Event-Driven Autoscaling, a CNCF graduated project) adds:

- 60+ **scalers** (AWS SQS, Kafka, RabbitMQ, Redis, PostgreSQL query, Prometheus, CloudWatch, cron, HTTP via an add-on...),
- **scale to and from zero**,
- it creates and manages an **HPA** for you and serves the External Metrics API.

### 5.2 Example: PayFlow worker scaled on SQS queue depth

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker
  namespace: payflow
spec:
  scaleTargetRef:
    name: worker                     # the Deployment
  minReplicaCount: 0                 # scale to zero when the queue is empty
  maxReplicaCount: 30
  pollingInterval: 15
  cooldownPeriod: 300                # wait 5 min of no activity before going to zero
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.us-east-1.amazonaws.com/123456789012/payflow-notifications
        queueLength: "20"            # target: 20 messages per Pod
        awsRegion: us-east-1
      authenticationRef:
        name: keda-aws               # TriggerAuthentication using pod identity
---
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: keda-aws
  namespace: payflow
spec:
  podIdentity:
    provider: aws                    # use IRSA / EKS Pod Identity of the KEDA operator (or of the workload)
```

With 400 messages waiting and `queueLength: 20`, KEDA targets 20 Pods.

### 5.3 Example: pre-scale for a known peak with a cron trigger

```yaml
triggers:
  - type: cron
    metadata:
      timezone: Asia/Kolkata
      start: 0 8 1 * *              # 08:00 on the 1st of each month (salary day)
      end: 0 20 1 * *
      desiredReplicas: "10"
  - type: cpu
    metricType: Utilization
    metadata:
      value: "60"
```

For **Jobs** (one Pod per message batch, run to completion), KEDA has `ScaledJob`. When using KEDA on a Deployment, do not also create your own HPA for it.

---

## 6. Helm

### 6.1 Why Helm

PayFlow needs, per environment: Deployments, Services, ConfigMaps, ExternalSecrets, Ingress, HPA, PDB, ServiceAccounts, NetworkPolicies. Copy-pasting that YAML into `dev/`, `staging/`, `prod/` folders and editing replica counts and hostnames by hand leads to mistakes. You need **parameterized, versioned packages**.

**Helm** is "the package manager for Kubernetes" (like npm or NuGet, but for deployments):

- A **chart** is a package: templated YAML files plus default values.
- **Values** are the parameters (replica count, image tag, hostnames).
- A **release** is one installed instance of a chart in a cluster, with a name and a revision history.
- A **repository** (HTTP or **OCI registry** such as ECR) hosts charts.

Helm 3 removed the old server-side component (Tiller), so Helm is just a client that talks to the API server with your credentials. **Helm 4** was released in late 2025 (with changes such as server-side apply support and a new plugin system); the everyday commands in this guide work the same in Helm 3 and 4.

### 6.2 Using existing charts

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo postgresql
helm show values bitnami/postgresql > pg-values.yaml          # see what you can configure
helm install pg bitnami/postgresql -n payflow-dev -f pg-values.yaml --set auth.database=payflow
helm list -n payflow-dev
helm status pg -n payflow-dev
helm uninstall pg -n payflow-dev
```

OCI registries are now the standard distribution method:

```bash
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.16.2 -n cert-manager --create-namespace
helm push payflow-0.3.0.tgz oci://123456789012.dkr.ecr.us-east-1.amazonaws.com/helm-charts
```

(Note: Bitnami changed its free image and chart distribution in 2025, moving many images behind a paid offering and to a legacy repository. Check the current status before relying on Bitnami charts in production; official upstream charts or operators are often a better choice.)

### 6.3 Chart structure

```bash
helm create payflow-api
```

```text
payflow-api/
├── Chart.yaml            # name, version (of the chart), appVersion (of the app), dependencies
├── values.yaml           # default values
├── values.schema.json    # optional JSON schema to validate values
├── charts/               # dependency charts (subcharts)
├── templates/
│   ├── _helpers.tpl      # reusable named templates (labels, names)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── NOTES.txt         # printed after install
│   └── tests/            # helm test hooks
└── .helmignore
```

```yaml
# Chart.yaml
apiVersion: v2
name: payflow-api
description: PayFlow payments API
type: application
version: 0.3.0          # chart version: bump when templates change
appVersion: "1.4.3"     # app version: often used as the default image tag
```

### 6.4 Templates

Helm templates use **Go templates** plus the **Sprig** function library. `{{ .Values.x }}` reads values, `{{ .Release.Name }}` the release name, `{{ .Chart.AppVersion }}` the chart's appVersion.

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "payflow-api.fullname" . }}
  labels:
    {{- include "payflow-api.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "payflow-api.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "payflow-api.selectorLabels" . | nindent 8 }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      serviceAccountName: {{ include "payflow-api.fullname" . }}
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
          envFrom:
            - configMapRef:
                name: {{ include "payflow-api.fullname" . }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- with .Values.extraEnv }}
          env:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

Key syntax:

- `{{-` and `-}}` trim whitespace before/after. Indentation errors are the #1 Helm bug; `nindent N` adds a newline and indents by N spaces.
- `include "name" .` renders a named template from `_helpers.tpl`.
- `toYaml` turns a values object into YAML.
- `if`, `with` (changes scope to `.`), `range` (loops), `default`, `quote`, `required "message" .Values.x` (fail if missing).

```yaml
# templates/_helpers.tpl (excerpt)
{{- define "payflow-api.selectorLabels" -}}
app.kubernetes.io/name: {{ include "payflow-api.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

### 6.5 Values and environment overrides

```yaml
# values.yaml (defaults)
replicaCount: 2
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api
  tag: ""                         # defaults to appVersion
service:
  port: 80
  targetPort: 8080
ingress:
  enabled: false
  host: ""
autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPU: 60
resources:
  requests: { cpu: 100m, memory: 256Mi }
  limits: { memory: 256Mi }
config:
  LOG_LEVEL: info
```

```yaml
# values-prod.yaml (only the differences)
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
ingress:
  enabled: true
  host: api.payflow.example
resources:
  requests: { cpu: 250m, memory: 512Mi }
  limits: { memory: 512Mi }
config:
  LOG_LEVEL: warn
```

Precedence (later wins): chart `values.yaml` → `-f file1` → `-f file2` → `--set`.

### 6.6 Release lifecycle

```bash
# Render locally to check output (no cluster needed)
helm template payflow-api ./payflow-api -f values-prod.yaml
helm lint ./payflow-api

# Install or upgrade in one idempotent command (great for CI)
helm upgrade --install payflow-api ./payflow-api \
  -n payflow --create-namespace \
  -f values-prod.yaml \
  --set image.tag=1.4.3 \
  --wait --timeout 5m \
  --atomic                         # if the upgrade fails, roll back automatically
                                   # (Helm 4 renamed this flag to --rollback-on-failure; check `helm upgrade --help`)

helm history payflow-api -n payflow
```

```text
REVISION  UPDATED                   STATUS      CHART              APP VERSION  DESCRIPTION
1         Mon Dec  7 10:02:11 2026  superseded  payflow-api-0.3.0  1.4.2        Install complete
2         Wed Dec  9 09:15:40 2026  deployed    payflow-api-0.3.0  1.4.3        Upgrade complete
```

```bash
helm rollback payflow-api 1 -n payflow           # creates revision 3 with revision 1's content
helm get values payflow-api -n payflow           # values used by the current release
helm get manifest payflow-api -n payflow         # rendered YAML that was applied
helm diff upgrade payflow-api ./payflow-api -f values-prod.yaml   # needs the helm-diff plugin
```

Helm stores each release revision as a **Secret** in the release namespace (`sh.helm.release.v1.payflow-api.v2`).

### 6.7 Hooks

**Hooks** run resources at certain points of the release lifecycle: `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `pre-rollback`, `test`. Perfect for database migrations:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "payflow-api.fullname" . }}-migrate-{{ .Release.Revision }}
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          command: ["node", "dist/migrate.js"]
```

If the migration Job fails, the upgrade fails and the new Deployment is never applied.

### 6.8 Helm pros and cons

Pros: huge ecosystem of third-party charts, versioned releases, rollback, hooks, dependency management. Cons: templated YAML is hard to read and debug, whitespace errors, logic creeping into templates. Keep charts simple; one chart per app (or a shared "library chart" for common patterns).

---

## 7. Kustomize

### 7.1 Idea

**Kustomize** customizes plain YAML **without templates**. You keep a **base** of normal manifests and write **overlays** that patch it per environment. It is built into kubectl (`kubectl apply -k`, `kubectl kustomize`).

```text
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.env
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── replicas-patch.yaml
    └── prod/
        ├── kustomization.yaml
        ├── replicas-patch.yaml
        ├── hpa.yaml
        └── ingress.yaml
```

### 7.2 Base

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: payflow
    includeSelectors: false
configMapGenerator:
  - name: payments-api-config
    envs:
      - configmap.env                # LOG_LEVEL=info ...
images:
  - name: payments-api               # placeholder image name used in deployment.yaml
    newName: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api
    newTag: "1.4.2"
```

The `configMapGenerator` adds a hash suffix (`payments-api-config-g5f7k2`) and rewrites references in the Deployment, so a config change automatically triggers a rollout.

### 7.3 Overlay for production

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: payflow
resources:
  - ../../base
  - hpa.yaml
  - ingress.yaml
patches:
  - path: replicas-patch.yaml
  - target:
      kind: Deployment
      name: payments-api
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/requests/memory
        value: 512Mi
configMapGenerator:
  - name: payments-api-config
    behavior: merge
    literals:
      - LOG_LEVEL=warn
images:
  - name: payments-api
    newTag: "1.4.3"
```

```yaml
# overlays/prod/replicas-patch.yaml (strategic merge patch: a partial object)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
spec:
  replicas: 3
```

```bash
kubectl kustomize overlays/prod          # print the rendered YAML
kubectl apply -k overlays/prod           # apply it
kubectl diff -k overlays/prod
```

CI can bump the image tag without editing files by hand:

```bash
cd overlays/prod && kustomize edit set image payments-api=123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.4
```

### 7.4 Helm vs Kustomize

| | Helm | Kustomize |
|---|---|---|
| Approach | Templates + values | Plain YAML + patches |
| Packaging/distribution | Yes (charts, repos, versions) | No (just folders) |
| Release tracking, rollback | Yes | No (use Git / GitOps) |
| Readability | Templates can get complex | Very readable |
| Third-party software | Standard way to install | Less common |
| Built into kubectl | No | Yes |

Common in practice: **Helm for third-party software** (cert-manager, ingress/gateway controllers, Prometheus), **Helm or Kustomize for your own apps**, and sometimes both (Kustomize can inflate Helm charts and patch the result). Argo CD and Flux support both.

---

## 8. GitOps with Argo CD and Flux

### 8.1 What GitOps is

**GitOps** applies the reconciliation idea (file 01) to deployments: **Git is the source of truth** for the desired state of the cluster, and an agent **inside the cluster** continuously pulls from Git and makes the cluster match.

Four principles (OpenGitOps): **declarative**, **versioned and immutable** (Git history), **pulled automatically**, **continuously reconciled**.

```text
  Push-based CI/CD (traditional)                 Pull-based GitOps
  ------------------------------                 -----------------
  dev -> Git -> CI builds image                  dev -> Git (app code) -> CI builds image, pushes to ECR,
            -> CI runs kubectl/helm                       then commits new tag to Git (config repo)
               against the cluster                                     |
               (CI needs cluster credentials)                          v
                                                  Argo CD / Flux in the cluster watches the config repo
                                                  -> applies changes -> keeps reconciling, reports drift
```

Benefits:

- **Audit trail**: every change to production is a Git commit with author and review (PR approvals). Auditors love this.
- **Rollback** = `git revert`.
- **Drift detection**: if someone runs `kubectl edit` in prod, the GitOps tool shows "OutOfSync" and can revert it automatically (self-heal).
- **Security**: CI no longer needs credentials to the cluster; the cluster pulls.
- **Disaster recovery**: a new cluster can be rebuilt by pointing Argo CD at the repo.

### 8.2 Argo CD

**Argo CD** (CNCF graduated) is the most popular GitOps tool. It has a web UI showing every resource's health and sync status.

Install:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

The key object is the **Application**: "sync this path of this Git repo into this namespace".

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payflow-api-prod
  namespace: argocd
spec:
  project: payflow
  source:
    repoURL: https://github.com/payflow/k8s-config.git
    targetRevision: main
    path: apps/payflow-api
    helm:
      valueFiles:
        - values-prod.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: payflow
  syncPolicy:
    automated:
      prune: true          # delete resources removed from Git
      selfHeal: true       # revert manual changes in the cluster
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

Concepts to know:

- **Sync status**: `Synced` / `OutOfSync` (Git differs from cluster). **Health status**: `Healthy`, `Progressing`, `Degraded`, `Missing`.
- **AppProject**: limits which repos, clusters and namespaces an Application may use (multi-team security).
- **App of Apps** and **ApplicationSet**: generate many Applications (per environment, per cluster, per folder) from one definition.
- **Sync waves and hooks** (`argocd.argoproj.io/sync-wave`, `PreSync` hooks): order resources, run migrations before the app.
- **Ignore differences**: e.g. ignore `spec.replicas` when an HPA manages it.

### 8.3 Flux

**Flux** (CNCF graduated) is the other major GitOps tool. It is a set of controllers without a built-in UI (UIs exist as add-ons), very composable:

- `GitRepository` / `OCIRepository` / `HelmRepository`: sources,
- `Kustomization` (Flux's own CRD, not the Kustomize file): apply a path,
- `HelmRelease`: install a Helm chart declaratively,
- **Image automation**: watch ECR for new tags and commit the update to Git automatically.
- Native **SOPS** decryption for encrypted secrets in Git.

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: payflow-prod
  namespace: flux-system
spec:
  interval: 5m
  sourceRef:
    kind: GitRepository
    name: k8s-config
  path: ./overlays/prod
  prune: true
```

Argo CD vs Flux: Argo CD has a strong UI and multi-cluster management from one place, popular with app teams. Flux is lightweight, CLI/CRD driven, good for platform automation. Both are solid choices.

### 8.4 Repository layout

A common pattern separates **application code** from **deployment configuration**:

```text
payflow-api (app repo)            k8s-config (config repo, watched by Argo CD)
  src/ Dockerfile tests/            apps/payflow-api/
  CI: test, build, scan,              Chart.yaml values.yaml values-dev.yaml values-prod.yaml
      push image 1.4.3 to ECR,      apps/web/ ...
      open PR to k8s-config         platform/ cert-manager, karpenter, external-secrets ...
      bumping the tag
```

Promotion to production = merging a PR that changes the tag in `values-prod.yaml`.

---

## 9. Deployment strategies and Argo Rollouts

### 9.1 The strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Recreate** | Stop all old, start all new | Simple, no version mix | Downtime |
| **Rolling update** | Replace gradually (Deployment default) | No downtime, no extra infra | Both versions live together; rollback is another rollout; all users hit new version quickly |
| **Blue/green** | Run the full new version (green) next to the old (blue), test it, then switch all traffic at once | Instant switch and instant rollback; test the real deployment before users see it | Double resources during the switch; DB changes must be compatible |
| **Canary** | Send a small share of traffic (1%, 10%, 25%...) to the new version, watch metrics, increase step by step | Limits the blast radius of a bad release; data-driven promotion | Needs traffic-splitting capability and good metrics |
| **A/B testing / feature flags** | Route by user attributes or toggle features in code | Product experiments; decouples deploy from release | App-level complexity |

### 9.2 Blue/green with plain Kubernetes

Two Deployments with a `version` label and a Service whose selector you switch:

```yaml
# Service initially points at blue
spec:
  selector:
    app: payments-api
    version: blue
```

```bash
kubectl apply -f payments-api-green.yaml        # deploy green next to blue
kubectl rollout status deploy/payments-api-green
# smoke-test green via a separate "preview" Service or port-forward
kubectl patch svc payments-api -p '{"spec":{"selector":{"app":"payments-api","version":"green"}}}'
# rollback = patch the selector back to blue
```

### 9.3 Canary with plain Kubernetes (rough)

Two Deployments behind one Service selecting only `app: payments-api`: 9 stable Pods + 1 canary Pod ≈ 10% traffic. Crude: the percentage depends on Pod counts. Proper canaries use weighted routing (Gateway API `HTTPRoute` weights, service mesh, ALB weighted target groups) plus automated analysis.

### 9.4 Argo Rollouts

**Argo Rollouts** is a controller with a `Rollout` CRD that replaces a Deployment and adds blue/green and canary strategies, traffic shaping through ingress controllers, Gateway API, service meshes or the AWS ALB, and **automated analysis** against Prometheus, Datadog, CloudWatch and others, with automatic rollback.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payments-api
  namespace: payflow
spec:
  replicas: 5
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  template:
    # same Pod template as the Deployment
    metadata:
      labels:
        app.kubernetes.io/name: payments-api
    spec:
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.4
          ports: [{ name: http, containerPort: 8080 }]
  strategy:
    canary:
      canaryService: payments-api-canary
      stableService: payments-api-stable
      trafficRouting:
        alb:
          ingress: payflow
          servicePort: 80
      steps:
        - setWeight: 5
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: success-rate
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 50
        - pause: { duration: 10m }
        # then 100%
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: payflow
spec:
  metrics:
    - name: success-rate
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] >= 0.99
      provider:
        prometheus:
          address: http://prometheus-server.monitoring:9090
          query: |
            sum(rate(http_requests_total{app="payments-api",version="canary",code!~"5.."}[2m]))
            /
            sum(rate(http_requests_total{app="payments-api",version="canary"}[2m]))
```

If the success rate of the canary drops below 99%, Argo Rollouts **aborts and shifts traffic back** to the stable version automatically.

```bash
kubectl argo rollouts get rollout payments-api -n payflow --watch
kubectl argo rollouts promote payments-api -n payflow      # skip a pause
kubectl argo rollouts abort payments-api -n payflow
```

**Flagger** (from the Flux project) is an alternative progressive delivery tool that works with existing Deployments.

---

## 10. Observability: metrics, logs, traces

### 10.1 The three pillars

**Observability** means you can understand what is happening inside the system from the outside, especially during an incident. Three kinds of data (the "three pillars"):

| Pillar | Question it answers | Typical tools on Kubernetes |
|---|---|---|
| **Metrics** (numbers over time) | "Is something wrong? How much? Since when?" | Prometheus, Grafana, Amazon Managed Service for Prometheus (AMP), Amazon Managed Grafana, CloudWatch Container Insights, Datadog |
| **Logs** (event text) | "What exactly happened in this request?" | Fluent Bit → CloudWatch Logs / OpenSearch / Loki |
| **Traces** (the path of one request across services) | "Where did this slow request spend its time?" | OpenTelemetry → AWS X-Ray, Jaeger, Tempo, Datadog, Honeycomb |

**OpenTelemetry (OTel)** is the vendor-neutral standard (CNCF) for producing and shipping all three. Instrument once, send anywhere.

### 10.2 Prometheus and Grafana

**Prometheus** is a time-series database and monitoring system. It **pulls** ("scrapes") metrics over HTTP from targets every 15–60 seconds, stores them, and evaluates **alert rules**. It discovers targets automatically through the Kubernetes API.

**Grafana** visualizes metrics (and logs and traces) in dashboards.

The standard way to install the whole stack is the **kube-prometheus-stack** Helm chart (Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, and ready-made dashboards and alerts):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Metric sources you get:

- **node-exporter** (DaemonSet): node CPU, memory, disk, network.
- **kubelet / cAdvisor**: per-container CPU, memory, throttling (`container_cpu_cfs_throttled_periods_total`, `container_memory_working_set_bytes`).
- **kube-state-metrics**: the state of Kubernetes objects (desired vs available replicas, Pod phases, restarts: `kube_pod_container_status_restarts_total`, Pending Pods, HPA status).
- **Your apps**: expose `/metrics` in Prometheus format.

Expose metrics from Node.js with `prom-client`:

```ts
import client from 'prom-client';
client.collectDefaultMetrics();
const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'code'],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5]
});
app.get('/metrics', async (_req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});
```

From ASP.NET Core with OpenTelemetry:

```csharp
builder.Services.AddOpenTelemetry()
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddPrometheusExporter())            // or .AddOtlpExporter() to an OTel Collector
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
var app = builder.Build();
app.MapPrometheusScrapingEndpoint();         // /metrics
```

Tell the Prometheus Operator to scrape your app with a **ServiceMonitor**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payments-api
  namespace: payflow
  labels:
    release: monitoring            # must match the Prometheus selector of your install
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  endpoints:
    - port: http                   # the Service port name
      path: /metrics
      interval: 30s
```

A few **PromQL** queries worth knowing:

```promql
# Request rate per route
sum by (route) (rate(http_request_duration_seconds_count{app="payments-api"}[5m]))

# Error ratio (5xx)
sum(rate(http_request_duration_seconds_count{code=~"5.."}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))

# p99 latency
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Pods restarting
increase(kube_pod_container_status_restarts_total{namespace="payflow"}[15m]) > 0

# CPU throttling ratio
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="payflow"}[5m]))
  / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="payflow"}[5m]))
```

### 10.3 What to alert on

Alert on **symptoms users feel**, not on every cause. Use the **RED** method for services and **USE** for resources:

- **RED** (per service): **R**ate (requests/s), **E**rrors (failure ratio), **D**uration (latency percentiles).
- **USE** (per resource): **U**tilization, **S**aturation, **E**rrors.
- **SLOs** (Service Level Objectives): e.g. "99.9% of payment requests succeed in under 500 ms over 30 days". Alert on **error budget burn rate**.

Good starting alerts for PayFlow:

| Alert | Condition |
|---|---|
| High error rate | 5xx ratio > 1% for 5 min |
| High latency | p99 > 1 s for 10 min |
| Crash looping | Pod restarts > 3 in 15 min |
| Deployment not available | available replicas < desired for 10 min |
| Pods Pending | any Pod Pending > 10 min |
| HPA at max | replicas == maxReplicas for 15 min (capacity risk) |
| Node not ready | any node NotReady > 5 min |
| Disk filling | PVC > 85% full |
| Certificate expiry | cert expires in < 14 days |

Alertmanager routes alerts to Slack, PagerDuty, Opsgenie or email, with grouping and silences.

### 10.4 Logs with Fluent Bit

Containers write to stdout/stderr; the container runtime stores these as files on the node under `/var/log/containers/` and `/var/log/pods/`. They disappear when Pods are deleted and are rotated by size. You need a **log pipeline**:

```text
 app (stdout, JSON lines) -> container runtime -> /var/log/containers/*.log on node
        -> Fluent Bit (DaemonSet, tails files, adds K8s metadata: namespace, pod, labels)
        -> CloudWatch Logs / Amazon OpenSearch / Loki / S3 / Datadog
```

**Fluent Bit** is a lightweight log processor (CNCF, part of the Fluentd project) that runs as a DaemonSet. On EKS, AWS provides it through the **Amazon CloudWatch Observability** add-on (which also sets up Container Insights), or you install it with Helm. **Grafana Loki** is a popular cheaper log store that indexes only labels; **Grafana Alloy** or the **OpenTelemetry Collector** can also collect logs.

Best practices:

- **Structured JSON logs** (Node: `pino`; .NET: Serilog with a JSON formatter, which your team already uses with Serilog, or the built-in JSON console logger). One event per line.
- Include a **correlation/trace ID** in every log line so you can jump from a trace to its logs.
- **Never log secrets, card numbers or personal data** (PCI DSS, GDPR). Mask at the source.
- Set **retention** per log group (cost!).

On **Fargate**, there are no DaemonSets; use the built-in Fluent Bit log router configured by a ConfigMap in the `aws-observability` namespace.

### 10.5 Traces with OpenTelemetry

A **trace** follows one request through `web → payments-api → postgres → worker`. Each step is a **span** with timing. The **OpenTelemetry Collector** (often as a DaemonSet or Deployment) receives spans from SDKs over **OTLP** and exports them to a backend (AWS X-Ray, Tempo, Jaeger, Datadog).

The **OpenTelemetry Operator** can **auto-instrument** Pods: add an annotation, and it injects the language agent (Node.js, .NET, Java, Python) without code changes:

```yaml
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-nodejs: "true"     # or inject-dotnet
```

AWS offers the **AWS Distro for OpenTelemetry (ADOT)** as an EKS add-on.

### 10.6 Kubernetes Events and audit logs

- **Events** (`kubectl get events`) are kept only about **1 hour** by default. Ship them to your log system (e.g. with an event exporter) for incident reviews.
- **API server audit logs** record who did what in the cluster. On EKS, enable **control plane logging** (api, audit, authenticator, controllerManager, scheduler) to CloudWatch. Essential for compliance.

---

## 11. Amazon EKS specifics

### 11.1 What EKS manages and what you manage

```text
 +---------------------- AWS manages ----------------------+
 | Control plane: API servers + etcd across 3 AZs,          |
 | patching, scaling, backups of etcd, HA endpoint          |
 +----------------------------------------------------------+
 +---------------------- You manage (choose) --------------+
 | Data plane (worker capacity):                            |
 |  - Managed node groups  (AWS manages ASG lifecycle)      |
 |  - Self-managed nodes    (you manage everything)         |
 |  - Karpenter             (you run it, it picks EC2)      |
 |  - Fargate profiles      (serverless Pods)               |
 |  - EKS Auto Mode         (AWS runs compute, networking,  |
 |                           storage, LB controllers)       |
 | Add-ons, upgrades, workloads, IAM, networking, security  |
 +----------------------------------------------------------+
```

EKS charges a per-cluster hourly fee (higher during extended support) plus the EC2/Fargate, load balancers, EBS and data transfer you use.

### 11.2 Compute options

**Managed node groups**: EKS creates and manages an Auto Scaling Group of EC2 instances with EKS-optimized AMIs (Amazon Linux 2023 or Bottlerocket; Amazon Linux 2 AMIs reached end of support). You choose instance types and sizes; EKS handles graceful node updates (it cordons and drains nodes, respecting PDBs). Works with Cluster Autoscaler.

**Self-managed nodes**: your own ASGs/launch templates. Maximum control, maximum work. Rarely needed now.

**Karpenter**: section 4.3. The most common choice for flexible, cost-efficient capacity on EKS.

**Fargate profiles**: Pods matching a profile's namespace/labels run on **AWS Fargate**: each Pod gets its own isolated micro-VM; no nodes to manage or patch.

- Limitations: no DaemonSets, no privileged containers, no hostNetwork/hostPath, no GPUs, no EBS volumes (EFS works), each Pod is billed by its requested vCPU/memory (rounded up to Fargate sizes), slower startup.
- Good for: small or bursty workloads, strict isolation, teams that do not want to manage nodes. Less common for large clusters.

```yaml
# eksctl cluster config excerpt
fargateProfiles:
  - name: batch
    selectors:
      - namespace: payflow-batch
        labels:
          compute: fargate
```

**EKS Auto Mode** (launched December 2024): AWS runs and manages the node infrastructure for you, using Karpenter-based provisioning, with built-in VPC CNI, EBS CSI, load balancing, Pod Identity and node auto-patching (nodes are replaced regularly with up-to-date Bottlerocket-based AMIs). You still use normal Kubernetes (Deployments, NodePools). It costs an extra management fee on top of EC2. A good default for new teams that want less operational work.

### 11.3 Add-ons

**EKS add-ons** are AWS-managed installations of operational software with version compatibility checks:

| Add-on | Purpose |
|---|---|
| Amazon VPC CNI (`vpc-cni`) | Pod networking (and network policies) |
| CoreDNS (`coredns`) | Cluster DNS |
| kube-proxy (`kube-proxy`) | Service routing rules |
| Amazon EBS CSI driver (`aws-ebs-csi-driver`) | EBS volumes |
| Amazon EFS CSI driver | EFS volumes |
| EKS Pod Identity Agent | Pod Identity |
| Amazon CloudWatch Observability | Container Insights + Fluent Bit |
| ADOT | OpenTelemetry |
| Snapshot controller, metrics-server, and others (some as community add-ons) | |

```bash
aws eks list-addons --cluster-name payflow-prod
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.34
aws eks update-addon --cluster-name payflow-prod --addon-name coredns --addon-version v1.11.4-eksbuild.2
```

(Versions in these commands are examples; always look up the current compatible versions.)

Not an EKS add-on by default, installed with Helm (or included in Auto Mode): **AWS Load Balancer Controller**, **Karpenter**, **External Secrets Operator**, **ExternalDNS**, **cert-manager**, **Argo CD**.

### 11.4 Networking and access in EKS

- **VPC design**: at least 2–3 AZs, **private subnets** for nodes/Pods, **public subnets** for internet-facing load balancers, NAT gateways for outbound traffic (or VPC endpoints for ECR, S3, STS, Secrets Manager, CloudWatch, to avoid NAT costs and keep traffic private). Tag subnets so the AWS Load Balancer Controller can find them (`kubernetes.io/role/elb=1` public, `kubernetes.io/role/internal-elb=1` private).
- **API endpoint access**: public, private, or both. For production prefer private (access via VPN/bastion/SSM) or public restricted to known CIDRs.
- **Cluster access**: **access entries** for IAM principals (file 04); authentication mode `API`.
- **Pod permissions**: IRSA or **Pod Identity** (file 04).
- **Security groups**: cluster security group, node security groups, optional security groups for Pods.

### 11.5 Creating a cluster

With **eksctl** (quick, good for learning):

```yaml
# cluster.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: payflow-dev
  region: us-east-1
  version: "1.34"                 # pick a currently supported version
iam:
  withOIDC: true
accessConfig:
  authenticationMode: API
addons:
  - name: vpc-cni
  - name: coredns
  - name: kube-proxy
  - name: aws-ebs-csi-driver
  - name: eks-pod-identity-agent
managedNodeGroups:
  - name: general
    instanceTypes: ["m7g.large", "m6g.large"]   # Graviton (arm64); build multi-arch images!
    minSize: 2
    maxSize: 6
    desiredCapacity: 3
    privateNetworking: true
    volumeEncrypted: true
```

```bash
eksctl create cluster -f cluster.yaml          # ~15-20 minutes
aws eks update-kubeconfig --name payflow-dev --region us-east-1
kubectl get nodes
```

For production, teams usually use **Terraform** (e.g. the community `terraform-aws-modules/eks/aws` module) or **AWS CDK**, so the cluster, VPC, IAM roles and add-ons are versioned and reviewed like code. File 07 outlines this.

### 11.6 EKS cost tips

- Right-size requests (VPA recommendations); requests drive node count.
- Karpenter consolidation and **Spot** for tolerant workloads; **Graviton (arm64)** instances are typically cheaper per performance.
- Fewer load balancers (one ALB via IngressGroup or one Gateway).
- VPC endpoints to cut NAT gateway data charges; keep traffic in-zone where possible (topology-aware routing).
- Log retention and metric cardinality control (CloudWatch and Prometheus costs grow fast).
- Stay in **standard support**; extended support costs several times more per cluster-hour.
- Tools: **Kubecost / OpenCost** for cost per namespace/team.

---

## 12. Cluster upgrades

### 12.1 Why you must upgrade

Kubernetes ships about three minor versions a year, each supported for about 14 months upstream. EKS standard support is ~14 months per version, followed by ~12 months of paid extended support, after which AWS upgrades the control plane automatically. Upgrades bring security fixes and features, and remove deprecated APIs. Plan **at least one upgrade per year**, ideally staying within the newest two or three versions.

### 12.2 Rules

- Upgrade **one minor version at a time** for the control plane (1.33 → 1.34 → 1.35). No skipping.
- **Version skew policy**: the kubelet may be up to **three** minor versions older than the API server (since 1.28), but never newer. kubectl should be within one minor version.
- Upgrade order: **control plane first**, then **add-ons**, then **nodes**.

### 12.3 Upgrade runbook for EKS

1. **Read the release notes** and the EKS version notes: removed APIs, changed defaults, add-on requirements.
2. **Find deprecated APIs** your manifests and charts still use:
   - EKS **Upgrade insights** (in the console / `aws eks list-insights`) flags deprecated API usage seen in audit logs.
   - Tools: `pluto`, `kubent` (kube-no-trouble), `kubectl convert`.
3. **Check add-on and controller compatibility**: AWS LBC, Karpenter, cert-manager, Argo CD, Istio, ESO, CSI drivers each support certain Kubernetes versions.
4. **Upgrade a non-production cluster first** and run tests.
5. **Upgrade the control plane**: `eksctl upgrade cluster --name payflow-prod --version 1.35 --approve`, or change the version in Terraform. Takes ~10–20 minutes; the API stays available.
6. **Upgrade EKS add-ons** (VPC CNI, CoreDNS, kube-proxy, EBS CSI) to versions matching the new Kubernetes version.
7. **Upgrade nodes**:
   - Managed node groups: `eksctl upgrade nodegroup` / update the AMI version; EKS rolls nodes respecting PDBs.
   - Karpenter: update the EC2NodeClass AMI (or let `expireAfter`/drift detection replace nodes gradually).
   - Auto Mode: AWS replaces nodes for you.
   - Alternative: **blue/green node groups**: create a new node group, cordon and drain the old one, delete it.
8. **Verify**: nodes Ready on the new version, all Pods running, error rates normal, alerts quiet.

Strategies for risky upgrades: **in-place** (above, most common) or **blue/green clusters** (build a new cluster on the new version, deploy everything with GitOps, shift traffic with DNS/weighted routing, then delete the old cluster). Blue/green clusters are safer and also test your disaster recovery, but need more automation.

What makes upgrades smooth: everything in Git (GitOps), PDBs that allow disruptions, multiple replicas, no deprecated APIs, and practice.

---

## 13. Backup and disaster recovery with Velero

### 13.1 What to back up

- **Cluster state** (Kubernetes objects): ideally already in **Git**; GitOps can recreate it. Velero also backs up objects, including ones not in Git (created by operators, CRDs' data).
- **Persistent data**: PersistentVolumes (EBS snapshots or file-level backup).
- **External data**: RDS (automated backups, snapshots, cross-region copies), S3 (versioning, replication). Not Kubernetes' job, but part of the DR plan.
- **etcd**: only on self-managed clusters (`etcdctl snapshot save`). EKS handles it.

### 13.2 Velero

**Velero** (open source, originally Heptio/VMware) backs up Kubernetes objects to object storage (S3) and volumes via cloud snapshots (EBS) or file-system backup (Kopia), and restores them, also into another cluster (migration, DR).

```bash
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.11.0 \
  --bucket payflow-velero-backups \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --no-secret                      # use IRSA / Pod Identity for the Velero ServiceAccount instead of keys
```

```bash
velero backup create payflow-manual --include-namespaces payflow --wait
velero schedule create payflow-daily --schedule="0 2 * * *" --include-namespaces payflow --ttl 720h
velero backup get
velero restore create --from-backup payflow-daily-20261209020000
velero restore describe <restore-name>
```

### 13.3 DR basics to discuss in interviews

- **RPO** (Recovery Point Objective): how much data loss is acceptable (e.g. 5 minutes). **RTO** (Recovery Time Objective): how fast you must be back (e.g. 1 hour).
- **Test restores** regularly. A backup that was never restored is a hope, not a backup.
- Keep backups in **another account/region** with restricted delete permissions (protection from ransomware or a compromised admin).
- With GitOps + Terraform + RDS cross-region replicas, a full regional DR can be: Terraform a new cluster, point Argo CD at the repo, promote the RDS replica, switch DNS.

---

## 14. Troubleshooting playbook

### 14.1 The general method

When something is wrong, go from the outside in, and **read before you change**:

```text
 1. What does the user see?          (error code, which endpoint, since when)
 2. kubectl get <resource>           (status, READY, RESTARTS, AGE)
 3. kubectl describe <resource>      (conditions + EVENTS at the bottom)
 4. kubectl logs [--previous]        (what the app said)
 5. kubectl get events --sort-by=.lastTimestamp -n <ns>
 6. Check the layer below            (ReplicaSet -> Pod -> container -> node -> network)
 7. Change one thing, observe, write it down
```

A handy starting command set:

```bash
kubectl get pods -n payflow -o wide
kubectl describe pod <pod> -n payflow
kubectl logs <pod> -n payflow --previous --tail=100
kubectl get events -n payflow --sort-by=.lastTimestamp | tail -30
kubectl get deploy,rs,svc,endpointslices,ingress -n payflow
kubectl top pods -n payflow; kubectl top nodes
```

### 14.2 Status → likely cause map

| What you see | Look at | Usual causes |
|---|---|---|
| `Pending` | `describe pod` events (scheduler) | Not enough CPU/memory, taints, affinity/nodeSelector, PVC not bound, quota |
| `ContainerCreating` (stuck) | `describe pod` events (kubelet) | Volume attach/mount, missing Secret/ConfigMap volume, CNI IP exhaustion, image pull in progress |
| `ImagePullBackOff` / `ErrImagePull` | events | Wrong name/tag, private registry auth, rate limits, arch mismatch, network |
| `CreateContainerConfigError` | events | Referenced ConfigMap/Secret or key missing |
| `CrashLoopBackOff` | `logs --previous`, `describe` (exit code) | App error, bad config, dependency down, OOMKilled, wrong command |
| `Running` but `0/1 READY` | `describe` (readiness probe failures) | App not ready, wrong probe path/port, dependency check failing |
| `OOMKilled` (Last State) | `describe`, memory metrics | Memory limit too low, leak |
| `Evicted` | `describe pod`, node conditions | Node memory/disk pressure, ephemeral storage limit |
| `Terminating` (stuck) | `get -o yaml` (finalizers), node status | Finalizers, node unreachable |
| `Completed` repeatedly in a Deployment | logs | App exits with 0 (it is a one-shot process; should it be a Job?) |

### 14.3 CrashLoopBackOff

**Meaning**: the container starts, exits (or is killed), and the kubelet keeps restarting it with growing delays (up to 5 min).

**Diagnose:**

```bash
kubectl get pod worker-5d8f9c7b4-k2m9x -n payflow
kubectl describe pod worker-5d8f9c7b4-k2m9x -n payflow     # Last State: reason + exit code
kubectl logs worker-5d8f9c7b4-k2m9x -n payflow --previous   # output of the crashed run
```

**Read the exit code:**

| Exit code | Points to |
|---|---|
| 1 (or other app codes) | Application error: read the logs (missing env var, bad connection string, unhandled exception) |
| 137 + `OOMKilled` | Memory limit (see 14.6) |
| 137 without OOMKilled | Killed by liveness probe failure or grace period exceeded: check probe events |
| 127 / 126 | Command not found / not executable: wrong `command`/`args`, wrong image, missing binary, script with Windows line endings |
| 0 | The process finished. A Deployment's container must run forever (e.g. you started a script that ends) |

**Common causes and fixes:**

- **Missing configuration**: `Error: DATABASE_URL is not defined`. Check `envFrom` names, ConfigMap/Secret keys, namespace.
- **Dependency unreachable at startup**: `ECONNREFUSED postgres:5432`. Check the dependency's Service and endpoints; make the app retry with backoff instead of exiting.
- **Liveness probe too aggressive**: events show `Liveness probe failed` before the app is up. Add a startup probe, increase thresholds.
- **Wrong command/entrypoint**: compare `command`/`args` with the Dockerfile; remember `command` overrides ENTRYPOINT.
- **Permissions after hardening**: `EACCES` / `read-only file system`: add an `emptyDir` mount, fix `runAsUser`.
- **Architecture mismatch**: `exec format error`: an amd64 image on arm64 (Graviton) nodes. Build multi-arch images (`docker buildx build --platform linux/amd64,linux/arm64`).

**Debug a container that crashes too fast to exec into:**

```bash
# Copy the Pod with a different command, to inspect the filesystem and env
kubectl debug worker-5d8f9c7b4-k2m9x -n payflow -it --copy-to=worker-debug --container=worker -- sh
# Or temporarily override the command in a test Deployment: command: ["sleep", "3600"]
```

### 14.4 ImagePullBackOff / ErrImagePull

**Meaning**: the kubelet cannot pull the image; it retries with backoff.

```bash
kubectl describe pod payments-api-5f6b7d9c8-abcde -n payflow | sed -n '/Events/,$p'
```

```text
  Warning  Failed     12s   kubelet  Failed to pull image "123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.33":
           rpc error: code = NotFound desc = failed to pull and unpack image ... not found
  Warning  Failed     12s   kubelet  Error: ErrImagePull
  Normal   BackOff    1s    kubelet  Back-off pulling image "..."
```

| Message contains | Cause | Fix |
|---|---|---|
| `not found`, `manifest unknown` | Wrong repository or tag (typo, tag never pushed) | Check `aws ecr describe-images --repository-name payments-api`; fix the tag in values/Git |
| `unauthorized`, `401`, `403`, `no basic auth credentials` | Registry auth | ECR: the node IAM role needs `AmazonEC2ContainerRegistryReadOnly` (or pull-through permissions); cross-account: ECR repository policy. Other registries: `imagePullSecrets` in the right namespace |
| `toomanyrequests` | Docker Hub rate limit | Mirror images to ECR (ECR pull-through cache), authenticate |
| `i/o timeout`, `dial tcp` | Network: nodes in private subnets without NAT or VPC endpoints | Add NAT or ECR (`ecr.api`, `ecr.dkr`) + S3 VPC endpoints |
| `no matching manifest for linux/arm64` | Image not built for the node's architecture | Multi-arch build, or schedule on matching nodes |
| Local kind cluster + `:latest` | `imagePullPolicy: Always` tries Docker Hub | `kind load docker-image`, use a version tag or `IfNotPresent` |

### 14.5 Pending Pods

**Meaning**: the Pod has not been scheduled to a node (or is waiting for a volume).

```bash
kubectl describe pod payments-api-5f6b7d9c8-xyz12 -n payflow | tail -5
```

```text
  Warning  FailedScheduling  30s  default-scheduler  0/3 nodes are available: 1 node(s) had untolerated taint
  {dedicated: batch}, 2 Insufficient memory. preemption: 0/3 nodes are available: 3 No preemption victims found
  for incoming pod.
```

| Event says | Fix |
|---|---|
| `Insufficient cpu` / `Insufficient memory` | Requests too high for any node, or cluster full. Lower requests if oversized; check that Cluster Autoscaler/Karpenter is working (its logs, NodePool limits, ASG max size); add capacity |
| `untolerated taint` | Add a toleration, or schedule elsewhere |
| `didn't match Pod's node affinity/selector` | Fix labels or affinity; check the label really exists: `kubectl get nodes -L <key>` |
| `didn't match pod anti-affinity rules` | Required anti-affinity + too few nodes; use preferred or add nodes |
| `pod has unbound immediate PersistentVolumeClaims` | PVC Pending: check `kubectl describe pvc` (no StorageClass, no CSI driver, wrong access mode) |
| `volume node affinity conflict` | Volume in another AZ than available nodes; use `WaitForFirstConsumer`, ensure nodes exist in that AZ |
| `Too many pods` | Node max-pods (VPC CNI IP limits): prefix delegation, bigger instances |
| No events at all, Pod has no node | Scheduler not running (self-managed) or a custom `schedulerName` |

Also: Pods can be "Pending" because their ReplicaSet **cannot create them** (quota, Pod Security). Then there is no Pod at all; check `kubectl describe rs`.

### 14.6 OOMKilled

```bash
kubectl describe pod worker-5d8f9c7b4-k2m9x -n payflow | grep -A4 "Last State"
kubectl top pod -n payflow --containers
kubectl get pod worker-5d8f9c7b4-k2m9x -n payflow -o jsonpath='{.spec.containers[0].resources}'
```

Steps:

1. Confirm `Reason: OOMKilled`, exit 137.
2. Graph `container_memory_working_set_bytes` for the container over hours/days. Steady climb until kill = **leak**. Sudden spikes = specific requests (large exports, big JSON payloads) or concurrency.
3. Quick mitigation: raise the memory limit (and request) moderately; roll out.
4. Proper fixes: fix the leak (heap snapshots: Node `--inspect`/`heapdump`, .NET `dotnet-dump`/`dotnet-gcdump` via `kubectl debug`), stream large data, cap concurrency, tune runtime limits (`--max-old-space-size`, `DOTNET_GCHeapHardLimitPercent`).
5. If Pods show `Evicted` instead, it is **node** memory pressure: requests are too low compared to real usage across Pods. Set requests closer to real usage.

### 14.7 Service not reachable

Work through the chain, one hop at a time:

```text
 client -> DNS -> Service (ClusterIP:port) -> EndpointSlice -> Pod IP:targetPort -> app listening on 0.0.0.0
```

```bash
# 1. Does the Service exist, in the right namespace, with the expected ports?
kubectl get svc payments-api -n payflow -o wide

# 2. Does it have ready endpoints?
kubectl get endpointslices -n payflow -l kubernetes.io/service-name=payments-api
#    Empty -> selector does not match Pod labels. Compare:
kubectl get svc payments-api -n payflow -o jsonpath='{.spec.selector}'; echo
kubectl get pods -n payflow --show-labels
#    Endpoints present but not ready -> readiness problem (14.8)

# 3. Test from inside the cluster
kubectl run nettest --rm -it --image=nicolaka/netshoot -n payflow -- bash
  curl -sv http://payments-api/healthz            # via Service name
  curl -sv http://10.244.2.14:8080/healthz        # directly to a Pod IP (bypasses the Service)
  nslookup payments-api                            # DNS

# 4. Is the app listening on the right port and interface?
kubectl exec -it <pod> -n payflow -- sh -c 'netstat -tlnp 2>/dev/null || ss -tlnp'
#    127.0.0.1:8080 -> only localhost; must bind 0.0.0.0
```

Interpretation:

- Pod IP works, Service name fails → Service selector/ports, kube-proxy, or DNS.
- Pod IP fails too → app not listening, wrong port, or a **NetworkPolicy** blocks it (timeouts are typical for policy drops).
- Works inside the cluster but not from outside → Ingress/Gateway: `kubectl describe ingress` (address assigned? backend service/port names correct? correct `ingressClassName`?), controller logs, load balancer target health in the AWS console, security groups, DNS record, TLS certificate.

### 14.8 Readiness probe failing

Symptoms: `READY 0/1`, Pod `Running`, no traffic; rollouts stuck; the Service has no ready endpoints; ALB targets unhealthy.

```bash
kubectl describe pod <pod> -n payflow | grep -i -A3 readiness
```

```text
  Warning  Unhealthy  5s (x12 over 60s)  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 503
```

| Failure message | Cause |
|---|---|
| `connection refused` | Wrong port, app not listening yet, app bound to 127.0.0.1 |
| `statuscode: 404` | Wrong path (e.g. `/health` vs `/healthz`, missing base path) |
| `statuscode: 401/403` | Health endpoint requires authentication or is blocked by middleware (HTTPS redirect, host filtering in ASP.NET Core `AllowedHosts`) |
| `statuscode: 503` | The app reports not ready: check its dependency checks (DB reachable? credentials?) |
| `context deadline exceeded` / `timeout` | Endpoint too slow, `timeoutSeconds: 1` too short, CPU throttling |

Test the endpoint yourself from inside the Pod or a debug Pod:

```bash
kubectl exec -it <pod> -n payflow -- wget -qO- -S http://localhost:8080/ready
```

ASP.NET Core gotcha: `app.UseHttpsRedirection()` turns the kubelet's plain HTTP probe into a 307 redirect to HTTPS, which then fails. TLS usually terminates at the ingress/ALB, so disable HTTPS redirection in the container or exclude health endpoints.

### 14.9 DNS issues

Symptoms: `getaddrinfo ENOTFOUND postgres`, `Name or service not known`, intermittent 5-second delays.

```bash
kubectl run dnstest --rm -it --image=nicolaka/netshoot -n payflow -- bash
  cat /etc/resolv.conf
  nslookup kubernetes.default                 # cluster DNS works at all?
  nslookup postgres.payflow.svc.cluster.local # the specific Service
  nslookup api.stripe.com                     # external names
  dig +search postgres

kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
kubectl get svc kube-dns -n kube-system
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
```

| Finding | Fix |
|---|---|
| Nothing resolves, CoreDNS Pods not running/ready | Check CoreDNS Pods (Pending? CrashLoop? `loop` plugin detected a forwarding loop on the node's resolv.conf) |
| Nothing resolves in one namespace only | A NetworkPolicy blocks egress to kube-system port 53 (UDP **and** TCP) |
| Cluster names fail, short name used across namespaces | Use `service.namespace` |
| Only external names fail | Upstream resolver (VPC DNS), CoreDNS `forward` config, egress rules |
| Intermittent timeouts under load | `ndots:5` query amplification, CoreDNS under-scaled, VPC resolver packet limits: lower `ndots`, NodeLocal DNSCache, scale CoreDNS |
| Name resolves to an old IP | Client-side DNS caching (JVM, some HTTP clients) |

### 14.10 Node NotReady

```bash
kubectl get nodes
kubectl describe node ip-10-0-12-34.ec2.internal      # Conditions + Events
```

```text
Conditions:
  Type             Status   Reason                       Message
  MemoryPressure   False    KubeletHasSufficientMemory
  DiskPressure     True     KubeletHasDiskPressure       kubelet has disk pressure
  PIDPressure      False    KubeletHasSufficientPID
  Ready            False    KubeletNotReady              container runtime network not ready: NetworkReady=false
                                                         reason:NetworkPluginNotReady message:cni plugin not initialized
```

| Condition / message | Cause | Fix |
|---|---|---|
| `Ready Unknown`, "Kubelet stopped posting node status" | Node down, kubelet crashed, network partition between node and control plane | Check the EC2 instance (status checks, console log); on managed groups/Karpenter, replace the node |
| `NetworkPluginNotReady`, `cni plugin not initialized` | CNI DaemonSet (`aws-node`, Cilium...) not running on the node | `kubectl get pods -n kube-system -o wide | grep <node>`, check its logs, IAM permissions of the CNI, add-on version |
| `DiskPressure` | Disk full: images, logs, emptyDir | Increase root volume size, image garbage collection, log rotation, find heavy emptyDirs |
| `MemoryPressure` / `PIDPressure` | Overcommitted node | Fix requests, system reservations (`kube-reserved`, `system-reserved`), limits |
| Node joined but stays NotReady after creation | Bootstrap failure: wrong IAM role for nodes, missing access entry for the node role, security groups, AMI mismatch | Check node role mapping and security group rules to the control plane |

Get onto a node without SSH:

```bash
kubectl debug node/ip-10-0-12-34.ec2.internal -it --image=ubuntu
# inside: chroot /host; journalctl -u kubelet --since "30 min ago"; crictl ps; df -h
```

(On EKS you can also use **SSM Session Manager**. Bottlerocket nodes use an admin container.)

Remember the timeline: after a node becomes NotReady/unreachable, its Pods are evicted after ~5 minutes (default toleration of 300 s), then recreated elsewhere by their controllers. StatefulSet Pods on an unreachable node are **not** automatically recreated until the node is confirmed gone (to avoid two Pods with the same identity); deleting the Node object (or the cloud controller detecting the instance is terminated) unblocks them.

### 14.11 Stuck Terminating Pods and namespaces

```bash
kubectl get pod <pod> -n payflow -o jsonpath='{.metadata.finalizers}'
kubectl get namespace payflow-old -o json | jq '.spec.finalizers, .status.conditions'
```

- A Pod on a dead node stays Terminating until the node is removed. `kubectl delete pod <pod> --grace-period=0 --force` removes the API object (use with care for StatefulSets).
- A namespace stuck Terminating usually has resources whose controller is gone (a CRD's operator was uninstalled first) or an unavailable API service (`kubectl get apiservice | grep False`). Fix the controller/APIService, or remove the stuck finalizers as a last resort.

---

## 15. Production readiness checklist

Use this as a review list before an app goes live on Kubernetes:

**Workload**
- [ ] Deployment (not bare Pods), ≥ 2–3 replicas, spread across zones
- [ ] Readiness, liveness (cheap) and, if needed, startup probes
- [ ] CPU/memory requests set from real data; memory limit; CPU limit decided consciously
- [ ] Graceful shutdown: SIGTERM handled, preStop delay, grace period
- [ ] PodDisruptionBudget allowing at least 1 disruption
- [ ] HPA (or KEDA) with sensible min/max

**Configuration and security**
- [ ] Config in ConfigMaps; secrets from Secrets Manager via ESO/CSI; nothing secret in Git
- [ ] Dedicated ServiceAccount, no token automount unless needed, IRSA/Pod Identity for AWS
- [ ] securityContext: non-root, read-only root FS, drop ALL, no privilege escalation, seccomp
- [ ] Namespace at PSA `restricted`; NetworkPolicies default-deny + explicit allows
- [ ] Images from ECR, immutable tags, scanned, signed and verified

**Traffic**
- [ ] Ingress/Gateway with TLS, WAF where public, sensible timeouts and body sizes
- [ ] Health check paths aligned between probes and load balancer

**Operations**
- [ ] Metrics scraped, dashboards, RED alerts and SLOs
- [ ] Structured logs shipped centrally, no sensitive data in logs, retention set
- [ ] Tracing with OpenTelemetry
- [ ] Deployed by GitOps; rollback procedure known and tested
- [ ] Backups (Velero for cluster objects/volumes, RDS backups) and a tested restore
- [ ] Runbook: owners, dashboards, common failures and fixes

---

## 16. Common mistakes

1. **HPA without CPU requests** (`<unknown>` targets) or `replicas` hard-coded in Git fighting the HPA.
2. **HPA and VPA both on CPU/memory** for the same workload.
3. **Memory-based HPA for Node/.NET/Java apps** that never release heap.
4. **maxReplicas larger than the database can handle** (connection exhaustion).
5. **No node autoscaling**: HPA creates Pending Pods that never run.
6. **Spot instances for the critical payment path** without PDBs, replicas and on-demand fallback.
7. **Helm whitespace/indent errors**; not using `helm template`/`lint`/`diff` before upgrading.
8. **Mixing `kubectl edit` with GitOps**: changes get reverted (self-heal) or cause drift.
9. **Secrets committed to the GitOps repo.**
10. **Canary releases without metrics-based analysis**: you just slowly ship a bug to everyone.
11. **Only metrics-server** and thinking you have monitoring.
12. **Logging sensitive data** or keeping logs forever (cost and compliance).
13. **Skipping minor versions or ignoring deprecated APIs** during upgrades; falling into EKS extended support.
14. **Never testing restores.**
15. **Changing several things at once while debugging**, and not reading Events first.

---

## 17. Key takeaways

- Autoscaling has three layers: **HPA/KEDA** (number of Pods), **VPA** (size of Pods, start in recommendation mode), **Cluster Autoscaler/Karpenter** (number of nodes). HPA utilization is relative to **requests**; metrics-server supplies CPU/memory; KEDA adds event sources and scale-to-zero.
- **Karpenter** picks the best EC2 instances for Pending Pods and consolidates nodes; use Spot for tolerant workloads; **EKS Auto Mode** runs this for you.
- **Helm** packages apps as charts with values and tracks releases with rollback and hooks. **Kustomize** patches plain YAML with bases and overlays. Both work with GitOps.
- **GitOps** (Argo CD, Flux): Git is the source of truth, the cluster pulls and reconciles, giving an audit trail, drift detection, easy rollback and no cluster credentials in CI.
- Strategies: rolling (default), **blue/green** (instant switch/rollback), **canary** (gradual, metric-driven). **Argo Rollouts** automates canaries with analysis and auto-rollback.
- Observability: **Prometheus + Grafana** for metrics (RED/USE, SLO alerts), **Fluent Bit** for logs, **OpenTelemetry** for traces; ship Events and audit logs.
- **EKS**: AWS runs the control plane; you choose managed node groups, Karpenter, Fargate or Auto Mode; manage **add-ons**, access entries, Pod Identity, VPC design, and costs.
- **Upgrade** one minor version at a time, control plane → add-ons → nodes, after removing deprecated APIs. Back up with **Velero** and test restores.
- Troubleshoot methodically: `get` → `describe` (Events) → `logs --previous` → events → the layer below. Know the playbooks for CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, unreachable Services, failing readiness, DNS and NotReady nodes.

---

## 18. Interview questions

**1. How does the Horizontal Pod Autoscaler work?**
It periodically reads metrics for a target's Pods and computes `desired = ceil(current × currentValue / targetValue)`, clamped between minReplicas and maxReplicas, using the highest result across metrics. CPU and memory utilization come from metrics-server and are relative to requests. Custom and external metrics come through adapters or KEDA. Behavior policies control how fast it scales up and down.

**2. Why does my HPA show `<unknown>` for CPU?**
Usually metrics-server is not installed or not working, or the target Pods have no CPU requests, so utilization cannot be computed. It can also happen briefly right after Pods start. Check `kubectl top pods`, the metrics-server logs, and the resources in the Pod spec.

**3. HPA vs VPA vs Cluster Autoscaler?**
HPA changes the number of Pods based on load. VPA changes the CPU and memory requests of Pods based on observed usage. The Cluster Autoscaler or Karpenter changes the number of nodes so Pending Pods can be scheduled and idle nodes can be removed. They complement each other, but HPA and VPA should not both act on CPU or memory for the same workload.

**4. What is Karpenter and how is it different from Cluster Autoscaler?**
Karpenter watches Pending Pods and directly launches the best-fitting EC2 instances, choosing from many instance types, sizes, architectures and Spot or On-Demand, defined by NodePools and EC2NodeClasses. It also consolidates workloads onto fewer or cheaper nodes. The Cluster Autoscaler scales predefined node groups (ASGs), is less flexible and is usually slower.

**5. When would you use KEDA?**
When scaling should follow events rather than CPU, for example SQS queue depth, Kafka lag, a Prometheus query or a schedule, and when you want scale to zero. KEDA provides scalers for these sources, manages the HPA for you, and supports ScaledJobs for queue-driven batch work.

**6. What is Helm, and what are charts, values and releases?**
Helm is a package manager for Kubernetes. A chart is a package of templated manifests with default values. Values are parameters supplied per environment through files or `--set`. A release is an installed instance of a chart in a cluster, with a revision history that supports upgrade and rollback.

**7. How do you run database migrations with Helm or Argo CD?**
Run them as a Job before the new version is applied: a Helm pre-install or pre-upgrade hook, or an Argo CD PreSync hook or earlier sync wave. If the Job fails, the release stops before the new Pods roll out. Migrations should be backward-compatible (expand and contract), since old and new versions run side by side during a rolling update.

**8. Helm vs Kustomize?**
Helm uses Go templates and values, packages and versions charts, tracks releases and supports hooks and rollback, and is the standard for third-party software. Kustomize customizes plain YAML through bases, overlays and patches without templating, is built into kubectl, and is very readable. Many teams use Helm for third-party components and either tool for their own apps, often driven by GitOps.

**9. What is GitOps, and what are its benefits?**
GitOps keeps the desired state of the cluster declaratively in Git, and an in-cluster agent such as Argo CD or Flux continuously pulls and reconciles it. Benefits include a full audit trail through commits and PR reviews, rollback by git revert, detection and auto-correction of drift, no cluster credentials needed in CI, and easy rebuilds of clusters.

**10. What does `selfHeal` and `prune` mean in Argo CD?**
selfHeal makes Argo CD revert changes made directly in the cluster so it matches Git again. prune deletes cluster resources that were removed from Git. Together they keep the cluster exactly matching the repository.

**11. Compare rolling, blue/green and canary deployments.**
Rolling replaces Pods gradually with no extra infrastructure, but both versions serve traffic during the rollout. Blue/green runs a full new environment alongside the old one and switches all traffic at once, which allows instant rollback at the cost of double resources. Canary sends a small percentage of traffic to the new version and increases it based on metrics, limiting the impact of a bad release; it needs weighted routing and good metrics.

**12. How would you implement an automated canary on EKS?**
Use Argo Rollouts (or Flagger) with traffic routing through the AWS ALB, the Gateway API or a service mesh. Define steps such as 5%, 25% and 50% with pauses, and attach an AnalysisTemplate that queries Prometheus or CloudWatch for success rate and latency. If the analysis fails, the rollout aborts and traffic returns to the stable version automatically.

**13. How do you monitor a Kubernetes application?**
Expose application metrics in Prometheus or OpenTelemetry format and scrape them with Prometheus (kube-prometheus-stack or Amazon Managed Prometheus), together with node-exporter, cAdvisor and kube-state-metrics. Build Grafana dashboards around RED metrics and SLOs, and alert on symptoms like error rate, latency, crash loops and unavailable replicas. Add centralized structured logs via Fluent Bit and distributed tracing via OpenTelemetry.

**14. Where do container logs go, and how do you keep them?**
Containers write to stdout and stderr, and the runtime stores the output in files on the node, which are rotated and removed with the Pod. A DaemonSet log agent such as Fluent Bit tails those files, adds Kubernetes metadata and ships them to CloudWatch Logs, OpenSearch, Loki or another store with a retention policy. On Fargate, the built-in Fluent Bit log router is used instead.

**15. What are the EKS compute options?**
Managed node groups (EKS-managed ASGs with optimized AMIs), self-managed nodes, Karpenter-provisioned nodes, Fargate profiles (serverless per-Pod micro-VMs with no DaemonSets or EBS) and EKS Auto Mode, where AWS manages provisioning, core add-ons and node patching. The choice trades control against operational effort and cost.

**16. How do you upgrade an EKS cluster?**
Read the release notes, find and fix deprecated API usage with EKS upgrade insights, pluto or kubent, and confirm controller compatibility. Upgrade a lower environment first. Then upgrade the control plane one minor version at a time, update the EKS add-ons, and roll the nodes through managed node group updates, Karpenter drift or blue/green node groups, with PDBs protecting availability. Finally verify workloads and alerts.

**17. How do you back up a Kubernetes cluster?**
Keep all manifests in Git so GitOps can recreate them, and use Velero to back up Kubernetes objects to S3 and volumes through EBS snapshots or file-system backup. Back up external data stores like RDS with their own mechanisms. On self-managed clusters, also snapshot etcd. Store backups in a separate account or region and test restores regularly against RPO and RTO targets.

**18. A pod keeps restarting. What do you do?**
Check `kubectl get pod` for status and restart count, then `kubectl describe pod` for the last state, exit code and events. Read `kubectl logs --previous` for the crashed run's output. Exit code 1 points to an app or config error, 137 with OOMKilled to memory limits, 137 without it to liveness failures, and 127 to a wrong command. Fix the root cause, such as missing config, an unreachable dependency, an aggressive liveness probe or a low memory limit, rather than just restarting.

**19. Pods are stuck in Pending. How do you investigate?**
`kubectl describe pod` shows the scheduler's FailedScheduling message: insufficient CPU or memory, untolerated taints, affinity mismatches, unbound PVCs or volume zone conflicts. Then fix the specific cause by right-sizing requests, checking the node autoscaler's logs and limits, adjusting tolerations or affinity, or fixing the StorageClass or CSI driver. If no Pods exist at all, check the ReplicaSet events for quota or Pod Security rejections.

**20. Users get 502 errors during every deployment. Why, and how do you fix it?**
Old Pods are being terminated while load balancers and kube-proxy still route traffic to them, or new Pods receive traffic before they are ready. Add a correct readiness probe, a preStop sleep so endpoint removal propagates before SIGTERM, proper SIGTERM handling that drains in-flight requests, a sufficient terminationGracePeriodSeconds, and a rollout with maxUnavailable 0. With an ALB, align its health checks and deregistration delay too.

**21. A node shows NotReady. What do you check?**
`kubectl describe node` shows the conditions: kubelet not posting status, CNI not ready, disk, memory or PID pressure. Check the instance's health in EC2, the CNI DaemonSet Pod on that node, kubelet logs via `kubectl debug node` or SSM, and disk usage. In managed environments, the usual fix is to cordon, drain and replace the node, then address the root cause such as disk size, CNI configuration or IAM.

**22. DNS lookups intermittently time out in the cluster. What could it be?**
Likely causes are overloaded CoreDNS, query amplification from `ndots:5` with external names (including AAAA lookups), or hitting VPC resolver packet limits. Network policies or conntrack races are also possible. Fixes include scaling CoreDNS, deploying NodeLocal DNSCache, lowering ndots or using fully qualified names, and checking CoreDNS logs and metrics.

**23. How do you keep Kubernetes costs under control on AWS?**
Right-size requests using VPA recommendations and real metrics, use Karpenter consolidation, Spot for tolerant workloads and Graviton instances, and scale down non-production environments at night. Share load balancers through one Ingress or Gateway, use VPC endpoints to reduce NAT costs, control log retention and metric cardinality, stay within EKS standard support, and attribute cost per team with Kubecost or OpenCost.

