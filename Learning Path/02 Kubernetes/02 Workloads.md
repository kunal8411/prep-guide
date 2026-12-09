# 02 Workloads

> Part of the Kubernetes study path. Read file 01 first. This file covers how Kubernetes runs your code: Pods and every controller that manages them, plus health checks, resources, shutdown, and where Pods are placed.

---

## What you will learn

- What a Pod really is, why it can hold several containers, and the patterns for doing so: sidecars (including the new **native sidecar containers**), init containers, ambassadors and adapters.
- The workload controllers and when to use each: **ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob**.
- How rolling updates work, what `maxSurge` and `maxUnavailable` mean, and how to watch, pause and undo a rollout.
- The three kinds of health checks (**liveness, readiness, startup probes**) and how to design them for a Node.js or ASP.NET Core API.
- **Resource requests and limits**, the three **QoS classes**, what **OOMKilled** and **CPU throttling** really are, and how to choose values.
- **Graceful shutdown**: SIGTERM, `preStop` hooks, `terminationGracePeriodSeconds`, and why requests fail during deploys if you get this wrong.
- **PodDisruptionBudgets** for safe node maintenance.
- Placement: **node selectors, affinity and anti-affinity, taints and tolerations, topology spread constraints**.

## Table of contents

1. [Pods: the smallest unit](#1-pods-the-smallest-unit)
2. [Pod lifecycle, phases and restart policy](#2-pod-lifecycle-phases-and-restart-policy)
3. [Multi-container Pods: sidecars, ambassadors, adapters](#3-multi-container-pods-sidecars-ambassadors-adapters)
4. [Init containers and native sidecar containers](#4-init-containers-and-native-sidecar-containers)
5. [ReplicaSet](#5-replicaset)
6. [Deployment](#6-deployment)
7. [Rolling updates in depth](#7-rolling-updates-in-depth)
8. [StatefulSet](#8-statefulset)
9. [DaemonSet](#9-daemonset)
10. [Job](#10-job)
11. [CronJob](#11-cronjob)
12. [Choosing the right workload](#12-choosing-the-right-workload)
13. [Probes: liveness, readiness, startup](#13-probes-liveness-readiness-startup)
14. [Resource requests and limits](#14-resource-requests-and-limits)
15. [QoS classes, OOMKilled and CPU throttling](#15-qos-classes-oomkilled-and-cpu-throttling)
16. [Graceful shutdown](#16-graceful-shutdown)
17. [PodDisruptionBudgets](#17-poddisruptionbudgets)
18. [Scheduling: nodeSelector, affinity and anti-affinity](#18-scheduling-nodeselector-affinity-and-anti-affinity)
19. [Taints and tolerations](#19-taints-and-tolerations)
20. [Topology spread constraints](#20-topology-spread-constraints)
21. [A complete production-style Deployment](#21-a-complete-production-style-deployment)
22. [Common mistakes](#22-common-mistakes)
23. [Key takeaways](#23-key-takeaways)
24. [Interview questions](#24-interview-questions)

---

## 1. Pods: the smallest unit

### 1.1 What a Pod is

A **Pod** is the smallest thing Kubernetes can create and schedule. It is a group of one or more containers that:

- run on the **same node**, always together,
- share one **network namespace**: one IP address and one set of ports. Containers in a Pod reach each other on `localhost`,
- can share **volumes** (directories),
- are created and destroyed together.

Analogy: if a container is a person, a Pod is a small apartment. People in the same apartment share the address (IP), the front door (ports) and the kitchen (volumes). Kubernetes rents apartments, not individual beds.

Most Pods have **one** main container. Extra containers are only added when they must live and die with the main one (see section 3).

### 1.2 Pods are cattle, not pets

Pods are **ephemeral** (temporary). They are not repaired; they are replaced. When a Pod is replaced:

- it gets a **new name** (for Deployments) and a **new IP**,
- anything written inside the container's filesystem is **lost**,
- it may land on a **different node**.

That is why:

- clients never call Pod IPs directly; they call a **Service** (file 03),
- data that must survive goes to a **PersistentVolume** or, better, a managed database (file 04),
- you almost never create Pods directly; you create a **controller** (Deployment, StatefulSet, Job...) that creates Pods for you.

### 1.3 A minimal Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello
  labels:
    app: hello
spec:
  containers:
    - name: hello
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80       # documentation only; does not open or publish anything
```

```bash
kubectl apply -f pod.yaml
kubectl get pod hello -o wide
kubectl port-forward pod/hello 8080:80
kubectl delete pod hello
```

> `containerPort` is informational. Unlike `docker run -p`, it does not publish the port. A process listening on any port is reachable on the Pod IP anyway. Naming ports (`name: http`) is still useful because Services and probes can refer to the name.

### 1.4 Important Pod spec fields (map from Docker)

| Docker / Compose | Kubernetes Pod spec |
|---|---|
| `image:` | `containers[].image` |
| `command:` / `entrypoint:` | `containers[].command` (overrides ENTRYPOINT) |
| `command:` arguments | `containers[].args` (overrides CMD) |
| `environment:` | `containers[].env`, `envFrom` |
| `volumes:` | `spec.volumes` + `containers[].volumeMounts` |
| `ports:` | `containers[].ports` (informational) + a Service |
| `restart:` | `spec.restartPolicy` (Always / OnFailure / Never) |
| `healthcheck:` | `livenessProbe`, `readinessProbe`, `startupProbe` |
| `deploy.resources` | `containers[].resources.requests/limits` |
| `user:` | `securityContext.runAsUser` |
| `working_dir:` | `containers[].workingDir` |

Watch out: Kubernetes `command` = Docker `ENTRYPOINT`, and Kubernetes `args` = Docker `CMD`. This naming confuses many people.

---

## 2. Pod lifecycle, phases and restart policy

### 2.1 Pod phases

`status.phase` is a high-level summary:

| Phase | Meaning |
|---|---|
| `Pending` | Accepted, but not all containers are running yet. It may be waiting for scheduling, image pulls, or volumes. |
| `Running` | Bound to a node, at least one container is running (or starting/restarting). |
| `Succeeded` | All containers exited with code 0 and will not restart (typical for Jobs). |
| `Failed` | All containers terminated, at least one with a non-zero code, and will not restart. |
| `Unknown` | The node stopped reporting (often a node network problem). |

The `STATUS` column of `kubectl get pods` is more detailed than the phase. It shows container **reasons** such as `ContainerCreating`, `CrashLoopBackOff`, `ImagePullBackOff`, `ErrImagePull`, `CreateContainerConfigError` (missing ConfigMap/Secret key), `OOMKilled`, `Completed`, `Terminating`, `Evicted`.

### 2.2 Container states

Each container is `Waiting`, `Running` or `Terminated`. `kubectl describe pod` shows the current state and the **last state** (useful: it shows the exit code and reason of the previous crash).

Exit codes worth knowing:

| Exit code | Usually means |
|---|---|
| 0 | Normal exit |
| 1 | Application error (unhandled exception, bad config) |
| 126 / 127 | Command not executable / not found (wrong `command`, missing binary) |
| 137 | Killed with SIGKILL (128 + 9): OOMKilled, or did not stop within the grace period |
| 139 | Segmentation fault (128 + 11) |
| 143 | Terminated with SIGTERM (128 + 15): normal stop request handled by exiting |

### 2.3 Pod conditions

`kubectl describe pod` lists **conditions**: `PodScheduled`, `PodReadyToStartContainers`, `Initialized` (init containers done), `ContainersReady`, `Ready` (the Pod may receive Service traffic). Readiness is what Services care about.

### 2.4 restartPolicy and CrashLoopBackOff

`spec.restartPolicy` applies to all containers in the Pod:

- `Always` (default, required for Deployments): restart whenever a container exits.
- `OnFailure`: restart only on non-zero exit (common for Jobs).
- `Never`: do not restart.

Restarts happen **in place** on the same node, in the same Pod. The Pod is not replaced. The kubelet waits longer between each restart: 10 s, 20 s, 40 s, ... up to 5 minutes. While waiting, the status is **CrashLoopBackOff**. That word just means "it keeps crashing, and I am waiting before the next try". The cause is always inside the container (bad config, missing dependency, app bug, OOM). Use `kubectl logs --previous` and `kubectl describe` (full playbook in file 05).

---

## 3. Multi-container Pods: sidecars, ambassadors, adapters

### 3.1 When to put two containers in one Pod

Only when they are **tightly coupled**: they must run on the same machine, share files or localhost, and scale together. If two things can scale separately (the API and the database), they belong in **separate Pods**.

Wrong: putting `payments-api` and `postgres` in one Pod. You could never scale the API without also creating new, empty databases.

### 3.2 Patterns

| Pattern | What the helper container does | Example |
|---|---|---|
| **Sidecar** | Adds a feature to the main app | Log shipper reading files the app writes; service mesh proxy (Envoy); a process that refreshes certificates or secrets |
| **Ambassador** | A local proxy to the outside world, so the app talks to `localhost` | Cloud SQL proxy, a Redis cluster proxy |
| **Adapter** | Converts the app's output into a standard format | Exposes legacy app metrics in Prometheus format |

### 3.3 Example: an app that writes log files plus a log-shipping sidecar

Some legacy .NET apps write logs to files. A sidecar can tail them to stdout so Kubernetes captures them:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: legacy-reports
spec:
  volumes:
    - name: logs
      emptyDir: {}                  # a scratch directory that lives as long as the Pod
  containers:
    - name: app
      image: myregistry/legacy-reports:3.1.0
      volumeMounts:
        - name: logs
          mountPath: /app/logs
    - name: log-tailer
      image: busybox:1.36
      args: ["/bin/sh", "-c", "tail -n+1 -F /logs/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
          readOnly: true
```

Both containers see the same `emptyDir` volume. `kubectl logs legacy-reports -c log-tailer` shows the app's log lines.

The classic problem with sidecars declared as normal containers: there is **no start order** and **no stop order**. The proxy might start after the app (the app's first network calls fail), and in a Job the sidecar never exits, so the Job never completes. Native sidecars (next section) fix this.

---

## 4. Init containers and native sidecar containers

### 4.1 Init containers

**Init containers** run **before** the main containers, **one at a time, in order**. Each must exit successfully before the next starts. If one fails, the kubelet restarts it (according to the restart policy) and the main containers never start until all succeed.

Use them for setup tasks:

- wait until a dependency is reachable,
- run database migrations (with care, see below),
- download or generate config files into a shared volume,
- fix file permissions on a volume.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payflow
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payments-api
  template:
    metadata:
      labels:
        app: payments-api
    spec:
      initContainers:
        - name: wait-for-postgres
          image: postgres:17-alpine
          command:
            - sh
            - -c
            - |
              until pg_isready -h postgres -p 5432; do
                echo "waiting for postgres"; sleep 2;
              done
      containers:
        - name: api
          image: myregistry/payments-api:1.4.2
          ports:
            - name: http
              containerPort: 8080
```

While the init container runs, `kubectl get pods` shows `Init:0/1`. If it keeps failing: `Init:CrashLoopBackOff`. Read its logs with `kubectl logs <pod> -c wait-for-postgres`.

> **Database migrations in init containers**: works, but with 3 replicas, three Pods run the migration at the same time. Use a migration tool that takes a lock (EF Core migration bundles with a lock, Flyway, Liquibase, Prisma migrate all handle this differently), or better, run migrations once as a **Job** before the rollout (for example a Helm pre-upgrade hook or an Argo CD PreSync hook, file 05).

> **"Wait for dependency" init containers**: useful at first start, but your app must still handle the dependency going away later (retry with backoff). Kubernetes does not have Compose-style `depends_on`. Design apps to tolerate dependencies being temporarily unavailable.

### 4.2 Native sidecar containers

Kubernetes added a proper sidecar feature: an **init container with `restartPolicy: Always`**. It was beta and on by default from 1.29 and became **GA (stable) in 1.33**.

Such a container:

- **starts before** the main containers (in its position in the init list) and Kubernetes does **not wait for it to exit**; it waits for it to be started (and for its startup probe, if any) before continuing,
- **keeps running** for the whole life of the Pod and is restarted if it crashes,
- is **stopped after** the main containers during shutdown,
- does **not block Job completion**: when the main container of a Job finishes, the sidecar is stopped.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: fluent/fluent-bit:3.2
      restartPolicy: Always          # <-- this makes it a native sidecar
      volumeMounts:
        - name: logs
          mountPath: /logs
  containers:
    - name: app
      image: myregistry/legacy-reports:3.1.0
      volumeMounts:
        - name: logs
          mountPath: /app/logs
  volumes:
    - name: logs
      emptyDir: {}
```

Service meshes such as Istio can use native sidecars for their proxy, which solves the old "app starts before the proxy is ready" and "Job never finishes" problems.

Interview summary: **init container** = runs to completion before the app; **native sidecar** = an init container with `restartPolicy: Always` that starts before the app, runs alongside it, and stops after it.

---

## 5. ReplicaSet

A **ReplicaSet** keeps a fixed number of identical Pods running. Its spec has three parts:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: payments-api-rs
spec:
  replicas: 3                  # how many
  selector:                    # which Pods count as "mine"
    matchLabels:
      app: payments-api
  template:                    # how to make a new Pod
    metadata:
      labels:
        app: payments-api
    spec:
      containers:
        - name: api
          image: myregistry/payments-api:1.4.2
```

The ReplicaSet controller counts Pods matching the selector. Too few: it creates Pods from the template. Too many: it deletes some.

You **almost never create ReplicaSets yourself**. A ReplicaSet cannot do rolling updates: if you change the template image, existing Pods are not touched; only new Pods use the new template. **Deployments** manage ReplicaSets for you and add updates and rollbacks.

Older docs mention a **ReplicationController**: the predecessor of ReplicaSet. It is legacy; do not use it.

---

## 6. Deployment

### 6.1 What a Deployment adds

A **Deployment** is the standard way to run **stateless** apps: APIs, web frontends, workers that keep no local data. It manages ReplicaSets and gives you:

- **declarative updates**: change the image or any Pod template field, and it rolls out a new version gradually,
- **rollback** to previous versions,
- **revision history**,
- pause and resume.

```text
Deployment payments-api
   |
   |-- ReplicaSet payments-api-7c9d8f6b5   (template v1.4.2)  replicas: 0   <- old, kept for rollback
   |
   '-- ReplicaSet payments-api-5f6b7d9c8   (template v1.4.3)  replicas: 3   <- current
            |-- Pod payments-api-5f6b7d9c8-abcde
            |-- Pod payments-api-5f6b7d9c8-fghij
            '-- Pod payments-api-5f6b7d9c8-klmno
```

The ReplicaSet name suffix (`5f6b7d9c8`) is a hash of the Pod template (`pod-template-hash` label). A different template means a new ReplicaSet.

### 6.2 A Deployment for the Node.js API

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payflow
  labels:
    app.kubernetes.io/name: payments-api
    app.kubernetes.io/part-of: payflow
spec:
  replicas: 3
  revisionHistoryLimit: 5          # how many old ReplicaSets to keep for rollback (default 10)
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app.kubernetes.io/name: payments-api
        app.kubernetes.io/part-of: payflow
    spec:
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.2
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: NODE_ENV
              value: production
            - name: PORT
              value: "8080"
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              memory: 512Mi
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
            failureThreshold: 3
```

### 6.3 The same idea for ASP.NET Core

ASP.NET Core images (since .NET 8) listen on port **8080** by default and run as a non-root user called `app` (UID 1654) when you set `USER app` (or use the `-chiseled` images). Health checks are built in:

```csharp
// Program.cs
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: new[] { "live" })
    .AddNpgSql(builder.Configuration.GetConnectionString("Payments")!, tags: new[] { "ready" }); // AspNetCore.HealthChecks.NpgSql package

var app = builder.Build();
app.MapHealthChecks("/healthz", new HealthCheckOptions { Predicate = r => r.Tags.Contains("live") });
app.MapHealthChecks("/ready",   new HealthCheckOptions { Predicate = r => r.Tags.Contains("ready") });
```

```yaml
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api-dotnet:2.0.1
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: ASPNETCORE_ENVIRONMENT
              value: Production
            - name: ConnectionStrings__Payments        # double underscore = nested config key
              valueFrom:
                secretKeyRef:
                  name: payments-db
                  key: connectionString
```

The `__` (double underscore) maps environment variables to nested configuration keys (`ConnectionStrings:Payments`) in .NET. You will use that pattern a lot.

### 6.4 Updating a Deployment

Any change to `spec.template` triggers a rollout. Changes elsewhere (like `replicas`) do not.

```bash
# Preferred: change the YAML in Git, then
kubectl apply -f payments-api.yaml

# Quick alternative (e.g., in CI):
kubectl set image deploy/payments-api api=123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.3 -n payflow
kubectl annotate deploy/payments-api kubernetes.io/change-cause="1.4.3: fix fee rounding" -n payflow --overwrite
```

Trigger a rollout with no change (for example to pick up a changed Secret that is read only at startup):

```bash
kubectl rollout restart deploy/payments-api -n payflow
```

This works by adding a `kubectl.kubernetes.io/restartedAt` annotation to the Pod template, so a new ReplicaSet is created.

---

## 7. Rolling updates in depth

### 7.1 Two strategies

- **RollingUpdate** (default): replace old Pods with new ones gradually. No downtime if probes and shutdown are correct.
- **Recreate**: kill all old Pods first, then create new ones. There is downtime. Use only when two versions must never run at the same time (for example, an app that holds an exclusive lock on a file, or an incompatible database schema change you cannot make backward-compatible).

### 7.2 maxSurge and maxUnavailable

During a rolling update the Deployment controller works with two numbers:

- **maxSurge**: how many Pods **above** the desired count may exist during the update. Default `25%`.
- **maxUnavailable**: how many Pods **below** the desired count may be unavailable (not ready) during the update. Default `25%`.

Both can be absolute numbers or percentages. Percentages are rounded: **surge rounds up**, **unavailable rounds down**. They cannot both be 0.

Example with `replicas: 4`, `maxSurge: 1`, `maxUnavailable: 0`:

```text
Time  Old (v1) ready   New (v2)                 Total   Notes
t0    4                0                         4      start
t1    4                1 (starting)              5      surge +1 allowed
t2    4                1 ready                   5      new Pod passed readiness
t3    3                1 ready                   4      one old Pod terminated
t4    3                2 (1 ready, 1 starting)   5
t5    2                2 ready                   4
...   ...              ...                       ...
tn    0                4 ready                   4      done; old ReplicaSet scaled to 0
```

Diagram of the same idea:

```text
 replicas=4, maxSurge=1, maxUnavailable=0

 step 0:  [v1][v1][v1][v1]
 step 1:  [v1][v1][v1][v1][v2*]       * = starting, not ready yet
 step 2:  [v1][v1][v1][v2][v2*]       v2 became ready -> one v1 removed, next v2 started
 step 3:  [v1][v1][v2][v2][v2*]
 step 4:  [v1][v2][v2][v2][v2*]
 step 5:  [v2][v2][v2][v2]            done; capacity never dropped below 4
```

Common choices:

| Goal | Setting |
|---|---|
| Never lose capacity (safest for APIs) | `maxSurge: 1` (or 25%), `maxUnavailable: 0` |
| Faster rollout, cluster has spare room | `maxSurge: 50%`, `maxUnavailable: 0` |
| No spare room on nodes, can lose some capacity | `maxSurge: 0`, `maxUnavailable: 1` |

The key safety link: **the rollout only advances when new Pods become Ready**. If the new version fails its readiness probe, the rollout stops, old Pods keep serving, and users are not affected. Without a readiness probe, a Pod counts as ready as soon as the container starts, so a broken version can replace all good Pods. **Always have a readiness probe.**

Related fields:

- `minReadySeconds` (default 0): a new Pod must stay ready for this many seconds before it counts as available. Catches apps that crash a few seconds after starting.
- `progressDeadlineSeconds` (default 600): if the rollout makes no progress for this long, the Deployment gets the condition `Progressing=False` with reason `ProgressDeadlineExceeded`. Kubernetes does **not** automatically roll back. Your CI/CD should check `kubectl rollout status` (which exits non-zero) and run `rollout undo`, or use Argo Rollouts (file 05).

### 7.3 Rollout commands

```bash
kubectl rollout status deploy/payments-api -n payflow
```

```text
Waiting for deployment "payments-api" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "payments-api" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "payments-api" rollout to finish: 1 old replicas are pending termination...
deployment "payments-api" successfully rolled out
```

```bash
kubectl rollout history deploy/payments-api -n payflow
```

```text
deployment.apps/payments-api
REVISION  CHANGE-CAUSE
3         1.4.1: add audit log
4         1.4.2: upgrade express
5         1.4.3: fix fee rounding
```

```bash
kubectl rollout history deploy/payments-api --revision=4     # show the template of revision 4
kubectl rollout undo deploy/payments-api                      # back to the previous revision
kubectl rollout undo deploy/payments-api --to-revision=3      # back to a specific revision
kubectl rollout pause deploy/payments-api                     # make several changes without triggering rollouts
kubectl rollout resume deploy/payments-api
kubectl rollout restart deploy/payments-api                   # recreate all Pods gradually
```

`rollout undo` does not "go back in time". It copies the old ReplicaSet's template into the Deployment, which creates a **new revision number**. The old revision number disappears from the list.

> With GitOps (Argo CD, Flux), do not use `rollout undo` on the cluster: the GitOps tool will re-apply what is in Git. Roll back by reverting the commit in Git.

### 7.4 Making rolling updates truly zero-downtime

A rolling update alone is not enough. You also need:

1. **A readiness probe** so traffic goes only to ready Pods.
2. **Graceful shutdown** (section 16) so old Pods finish in-flight requests and stop getting new ones before they exit.
3. **Backward-compatible changes**: during the rollout both versions run at once. Database schema changes must work with old and new code (the "expand and contract" pattern: add the new column first, deploy code that writes both, later remove the old column).
4. **Enough replicas** (at least 2, usually 3) and a **PodDisruptionBudget** for node maintenance.

---

## 8. StatefulSet

### 8.1 Why Deployments are not enough for some apps

Deployment Pods are interchangeable: random names, no stable identity, and if they use a PersistentVolumeClaim, all replicas share the same one. Some apps need each replica to be **unique**:

- databases with a primary and replicas (PostgreSQL, MySQL),
- clustered systems (Kafka, ZooKeeper, Elasticsearch/OpenSearch, RabbitMQ, Redis Cluster, etcd),
- anything where replica 0 must be the leader, or each member has its own data.

A **StatefulSet** gives each Pod:

1. A **stable, ordered name**: `postgres-0`, `postgres-1`, `postgres-2`. If `postgres-1` is deleted, the replacement is again called `postgres-1`.
2. A **stable network identity** through a **headless Service**: `postgres-0.postgres.payflow.svc.cluster.local`.
3. **Its own persistent storage** through `volumeClaimTemplates`: `data-postgres-0`, `data-postgres-1`... When `postgres-1` is recreated, possibly on another node, it re-attaches the **same** volume.
4. **Ordered operations** (by default): Pods are created 0, 1, 2 (each waits for the previous to be Ready) and deleted in reverse order 2, 1, 0. Rolling updates also go in reverse order.

Analogy: Deployment Pods are taxis: any one will do. StatefulSet Pods are named employees with their own desk and filing cabinet. If Priya is out sick and comes back, she sits at her own desk with her own files.

### 8.2 Example: single-instance PostgreSQL for dev/test

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: payflow
spec:
  clusterIP: None              # headless: DNS returns Pod IPs directly, gives each Pod a DNS name
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: payflow
spec:
  serviceName: postgres        # the headless Service that gives Pods their DNS names
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:17
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: payflow
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef: { name: postgres-auth, key: username }
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: postgres-auth, key: password }
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata   # subfolder avoids the "lost+found" problem on fresh disks
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d payflow"]
            periodSeconds: 5
          resources:
            requests: { cpu: 250m, memory: 512Mi }
            limits: { memory: 1Gi }
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
        # storageClassName: gp3     # on EKS, see file 04
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain        # keep PVCs if the StatefulSet is deleted (the default)
    whenScaled: Retain
```

```bash
kubectl get statefulset,pods,pvc -n payflow
```

```text
NAME                        READY   AGE
statefulset.apps/postgres   1/1     2m

NAME             READY   STATUS    RESTARTS   AGE
pod/postgres-0   1/1     Running   0          2m

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-3f1c2a7e-...                           10Gi       RWO            standard       2m
```

### 8.3 Should you run databases in Kubernetes?

Honest answer for an AWS fintech: **for production, usually use Amazon RDS or Aurora**. You get automated backups, point-in-time recovery, Multi-AZ failover, patching and encryption, which are hard to do correctly yourself. Run Postgres in a StatefulSet for dev, test, CI and preview environments. If you must run databases in Kubernetes in production, use an **operator** (CloudNativePG for Postgres, Percona operators, Strimzi for Kafka) that automates failover, backups and upgrades. An **operator** is a custom controller plus Custom Resource Definitions that encodes the knowledge of a human operator.

Note: a StatefulSet does **not** do replication for you. Running `replicas: 3` of the plain `postgres` image gives you three **independent** databases, not a cluster. Replication is the job of the database software or its operator.

### 8.4 StatefulSet details worth knowing

- `podManagementPolicy: Parallel` starts and deletes Pods all at once instead of in order (for apps that do not need ordering).
- `updateStrategy.rollingUpdate.partition: 2` updates only Pods with ordinal >= 2. Useful for canary-testing a new version on one member.
- Deleting a StatefulSet does not delete its PVCs by default (data safety). Scaling down does not delete them either (unless `persistentVolumeClaimRetentionPolicy` says `Delete`, which went GA in 1.32).
- `.spec.ordinals.start` lets numbering start from a number other than 0.

---

## 9. DaemonSet

A **DaemonSet** runs **one Pod on every node** (or on every node matching a selector). When a node joins the cluster, it gets the Pod automatically. When a node leaves, the Pod is removed.

Use it for node-level agents:

- log collectors (Fluent Bit),
- monitoring agents (Prometheus node-exporter, Datadog agent, CloudWatch agent),
- network plugins (Amazon VPC CNI `aws-node`, Cilium, kube-proxy itself),
- storage drivers (EBS CSI node plugin),
- security agents (Falco).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true             # use the node's network (metrics port on the node IP)
      hostPID: true
      tolerations:
        - operator: Exists          # run on every node, even tainted ones (e.g. control plane)
      containers:
        - name: node-exporter
          image: quay.io/prometheus/node-exporter:v1.8.2
          args: ["--path.rootfs=/host"]
          ports:
            - containerPort: 9100
          volumeMounts:
            - name: root
              mountPath: /host
              readOnly: true
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 128Mi }
      volumes:
        - name: root
          hostPath:
            path: /
```

```bash
kubectl get daemonset -A
```

```text
NAMESPACE     NAME            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
kube-system   aws-node        3         3         3       3            3           <none>          30d
kube-system   kube-proxy      3         3         3       3            3           <none>          30d
monitoring    node-exporter   3         3         3       3            3           <none>          5m
```

Notes:

- DaemonSet Pods are placed by the default scheduler, but they automatically tolerate some node conditions (like `not-ready` and `unreachable`) so agents keep running on troubled nodes.
- Use `nodeSelector` or node affinity to run only on some nodes (for example GPU nodes).
- DaemonSets do not work on **EKS Fargate** (no real nodes you control). On Fargate you use sidecars or built-in Fargate logging instead.

---

## 10. Job

### 10.1 Run to completion

Deployments run forever. A **Job** runs Pods until a task **completes successfully**, then stops. Examples for PayFlow: a database migration, a one-time data import, generating a monthly statement batch, re-sending failed webhooks.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate-1-4-3
  namespace: payflow
spec:
  backoffLimit: 3                    # retry up to 3 times before marking the Job failed
  activeDeadlineSeconds: 600         # fail the Job if it runs longer than 10 minutes in total
  ttlSecondsAfterFinished: 86400     # delete the Job (and its Pods) a day after it finishes
  template:
    spec:
      restartPolicy: Never           # Jobs must use Never or OnFailure
      containers:
        - name: migrate
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.3
          command: ["node", "dist/migrate.js"]
          envFrom:
            - secretRef:
                name: payments-db
```

```bash
kubectl apply -f job.yaml
kubectl get jobs -n payflow
kubectl wait --for=condition=complete job/db-migrate-1-4-3 -n payflow --timeout=600s
kubectl logs job/db-migrate-1-4-3 -n payflow
```

```text
NAME               STATUS     COMPLETIONS   DURATION   AGE
db-migrate-1-4-3   Complete   1/1           24s        1m
```

### 10.2 restartPolicy: Never vs OnFailure

- `Never`: a failed container makes a **new Pod**. You keep failed Pods for inspecting logs. Each failure counts toward `backoffLimit`.
- `OnFailure`: the kubelet restarts the container **in the same Pod**. Fewer Pods, but logs of earlier attempts are harder to see.

### 10.3 Parallel Jobs

- `completions: 10`: the Job is done when 10 Pods have succeeded.
- `parallelism: 3`: run at most 3 Pods at a time.
- `completionMode: Indexed`: each Pod gets an index (`JOB_COMPLETION_INDEX` env var, 0..9) so it can process "its" part of the work (for example, shard 3 of 10 of an import file).

```yaml
spec:
  completions: 10
  parallelism: 3
  completionMode: Indexed
```

Advanced, stable in recent versions:

- `podFailurePolicy`: decide what to do based on exit codes or conditions. For example, do not retry on exit code 42 ("bad input, retrying is useless"), and ignore failures caused by node disruption.
- `backoffLimitPerIndex`: retries per index in Indexed Jobs.
- `successPolicy`: declare the Job successful when certain indexes succeed (useful for leader-worker style jobs).

```yaml
spec:
  backoffLimit: 6
  podFailurePolicy:
    rules:
      - action: FailJob
        onExitCodes:
          containerName: migrate
          operator: In
          values: [42]
      - action: Ignore              # do not count toward backoffLimit
        onPodConditions:
          - type: DisruptionTarget  # the Pod was evicted/preempted, not a real failure
```

### 10.4 Job mistakes

- Using `restartPolicy: Always`: not allowed for Jobs.
- Forgetting `ttlSecondsAfterFinished`: thousands of finished Pods pile up.
- Non-idempotent jobs: a Job may run **more than once** (retries, node failures). Design the task so running it twice is safe (for example, use a "processed" flag or unique keys).
- A normal (non-native) sidecar that never exits keeps the Job running forever. Use a native sidecar (section 4.2).

---

## 11. CronJob

A **CronJob** creates a Job on a schedule, using cron syntax.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-settlement-report
  namespace: payflow
spec:
  schedule: "30 1 * * *"               # 01:30 every day
  timeZone: "Asia/Kolkata"             # stable since 1.27; without it the controller's time zone (usually UTC) is used
  concurrencyPolicy: Forbid            # do not start a new run while the previous one is still running
  startingDeadlineSeconds: 300         # if the run is missed by more than 5 min (e.g. controller down), skip it
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 3600
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/reports:2.3.0
              args: ["settlement", "--date=yesterday"]
```

Cron format: `minute hour day-of-month month day-of-week`. Examples: `*/15 * * * *` (every 15 minutes), `0 9 * * 1-5` (09:00 Monday to Friday), `0 0 1 * *` (midnight on the 1st of each month).

`concurrencyPolicy`:

| Value | Behavior |
|---|---|
| `Allow` (default) | Runs may overlap |
| `Forbid` | Skip the new run if the previous is still running |
| `Replace` | Stop the running one and start the new one |

```bash
kubectl get cronjobs -n payflow
kubectl create job --from=cronjob/daily-settlement-report manual-run-1 -n payflow   # run it now, for testing
kubectl patch cronjob daily-settlement-report -p '{"spec":{"suspend":true}}'          # pause the schedule
```

CronJob caveats:

- Scheduling is "at least once, usually exactly once". In rare cases a run can be **skipped or duplicated**. Make jobs idempotent.
- If more than 100 schedules are missed (for example the controller was down for a long time and there is no `startingDeadlineSeconds`), the CronJob stops scheduling and logs an error. Setting `startingDeadlineSeconds` avoids this.
- If you have very many or very frequent jobs, consider a queue plus a worker instead.

---

## 12. Choosing the right workload

| You want to run | Use | PayFlow example |
|---|---|---|
| A stateless app that should always run, N copies | **Deployment** | `payments-api`, `web`, `worker` |
| An app where each copy needs a stable name and its own disk | **StatefulSet** | `postgres` (dev), Kafka, RabbitMQ |
| One copy on every node | **DaemonSet** | Fluent Bit, node-exporter |
| A task that runs to completion once | **Job** | database migration, data backfill |
| A task on a schedule | **CronJob** | nightly settlement report |
| A one-off debugging container | A bare **Pod** (or `kubectl run`/`kubectl debug`) | `kubectl run tmp --rm -it --image=busybox -- sh` |

Is a queue worker a Deployment? Yes. A worker that reads from SQS forever is a long-running stateless process: Deployment (and scale it with KEDA on queue length, file 05).

---

## 13. Probes: liveness, readiness, startup

### 13.1 Why probes exist

A container can be "running" (the process exists) but useless: stuck in a deadlock, still loading, or unable to reach its database. Kubernetes cannot know your app's health unless you tell it how to check. **Probes** are checks the kubelet runs periodically against each container.

There are three kinds, each answering a different question:

| Probe | Question | What happens on failure |
|---|---|---|
| **Readiness** | "Can this container serve traffic right now?" | The Pod is removed from Service endpoints (no traffic). The container is **not** restarted. When it passes again, traffic returns. |
| **Liveness** | "Is this container broken beyond repair?" | The kubelet **kills and restarts** the container. |
| **Startup** | "Has the app finished starting?" | While it has not succeeded, liveness and readiness probes are **disabled**. If it never succeeds within its budget, the container is killed and restarted. |

Analogy: a restaurant waiter.

- **Readiness**: "Are you free to take a new table?" A busy waiter says "not right now", and the host sends guests elsewhere. Nobody fires the waiter.
- **Liveness**: "Are you even conscious?" If the waiter has fainted, call an ambulance and bring a replacement (restart).
- **Startup**: "Are you still putting on your uniform?" Do not ask the other two questions until they have arrived.

### 13.2 Probe mechanisms

```yaml
# 1. HTTP GET: success = status 200-399
httpGet:
  path: /ready
  port: http          # name or number
  httpHeaders:
    - name: X-Probe
      value: kubelet

# 2. TCP socket: success = the port accepts a connection
tcpSocket:
  port: 5432

# 3. exec: run a command inside the container, success = exit code 0
exec:
  command: ["sh", "-c", "pg_isready -U postgres"]

# 4. gRPC: uses the standard gRPC health checking protocol
grpc:
  port: 9090
```

`exec` probes start a process each time, which costs CPU on busy nodes. Prefer HTTP or TCP when possible.

### 13.3 Timing fields

| Field | Default | Meaning |
|---|---|---|
| `initialDelaySeconds` | 0 | Wait before the first check (prefer a startup probe instead of long delays) |
| `periodSeconds` | 10 | How often to check |
| `timeoutSeconds` | 1 | How long one check may take. 1 s is short for slow endpoints! |
| `failureThreshold` | 3 | Consecutive failures before acting |
| `successThreshold` | 1 | Consecutive successes to be considered OK again (must be 1 for liveness and startup) |
| `terminationGracePeriodSeconds` (probe-level) | Pod value | Grace period used when a liveness/startup failure kills the container |

Time until a liveness failure restarts a container ≈ `periodSeconds × failureThreshold` (10 × 3 = 30 s by default).

### 13.4 Designing good probe endpoints

This is where most real-world problems come from.

**Liveness should check only the process itself.** It should answer "is this process alive and not deadlocked?" It must **not** check the database or other services. Why? If the database goes down for 1 minute, a liveness probe that checks the database fails in **every** API Pod. Kubernetes restarts all of them, again and again. The database outage becomes a full API outage with restart storms, and when the database comes back, all Pods start at once and stampede it. This is called a **cascading failure**.

**Readiness may check critical dependencies**, carefully. If an API instance cannot work without the database, failing readiness removes it from traffic, which is correct. But remember: if all Pods fail readiness at once, the Service has **no endpoints** and users get errors anyway (502/503 from the load balancer). Some teams therefore keep readiness focused on "this instance is warmed up and not overloaded" and handle dependency failures inside the app (circuit breakers, returning 503 quickly). Decide consciously.

**Startup probes** protect slow-starting apps. A .NET app that warms caches, or a Java app, may need 60+ seconds. Without a startup probe, the liveness probe would kill it before it ever finishes starting, causing a CrashLoopBackOff that is really just "slow start".

Recommended pattern for PayFlow's API:

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: http
  periodSeconds: 5
  failureThreshold: 24        # up to 24 x 5 = 120 s to start
livenessProbe:
  httpGet:
    path: /healthz             # cheap: "process is alive", no dependency checks
    port: http
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /ready               # "ready for traffic": warmed up, DB pool connected
    port: http
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 2
```

A matching Node.js (Express) implementation:

```ts
import express from 'express';
import { Pool } from 'pg';

const app = express();
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
let shuttingDown = false;

// Liveness: the event loop is responsive. Nothing else.
app.get('/healthz', (_req, res) => res.status(200).send('ok'));

// Readiness: not shutting down, and the DB answers quickly.
app.get('/ready', async (_req, res) => {
  if (shuttingDown) return res.status(503).send('shutting down');
  try {
    await pool.query('SELECT 1');
    res.status(200).send('ready');
  } catch {
    res.status(503).send('db unavailable');
  }
});

const server = app.listen(Number(process.env.PORT ?? 8080));

process.on('SIGTERM', () => {
  shuttingDown = true;                       // readiness now fails
  server.close(async () => {                 // stop accepting, finish in-flight requests
    await pool.end();
    process.exit(0);
  });
});
```

### 13.5 Probe mistakes

1. **No readiness probe**: traffic reaches Pods before they can serve; rolling updates are unsafe.
2. **Liveness checks dependencies**: restart storms during a dependency outage.
3. **Liveness and readiness are identical**: then a temporary overload causes restarts instead of just shedding traffic.
4. **Timeout too short**: `timeoutSeconds: 1` with a GC pause or a slow endpoint causes random restarts under load.
5. **No startup probe for slow apps**: CrashLoopBackOff on every deploy.
6. **Probe hits an endpoint that requires authentication**: returns 401, counts as failure. Make health endpoints anonymous (but do not expose sensitive details on them).
7. **Probe port is wrong**: the app listens on 8080 but the probe uses 80. `describe pod` shows `connection refused`.

---

## 14. Resource requests and limits

### 14.1 The two numbers

For each container you can set, for CPU and memory:

- **request**: the amount **reserved** for the container. The **scheduler** uses requests to decide where a Pod fits. A node with 4 CPUs can hold Pods whose CPU requests add up to about 4 (minus system reservations), no matter how much they actually use.
- **limit**: the **maximum** the container may use. Enforced by the Linux kernel (cgroups) on the node.

```yaml
resources:
  requests:
    cpu: 250m        # 0.25 of one CPU core
    memory: 256Mi    # 256 mebibytes
  limits:
    cpu: "1"         # optional; see the throttling discussion below
    memory: 512Mi
```

Analogy: booking a hotel. The **request** is the room you booked; the hotel guarantees it and will not overbook it. The **limit** is the maximum space you are allowed to occupy, including borrowing the empty conference room when nobody uses it.

### 14.2 Units

- **CPU**: `1` = one vCPU/core. `500m` = 500 **millicores** = half a core. `100m` = a tenth.
- **Memory**: bytes with suffixes. `Mi`, `Gi` are powers of 2 (1 Mi = 1,048,576 bytes). `M`, `G` are powers of 10. `128Mi` is what you usually want. Watch out: `128m` for memory means 0.128 **bytes** (a typo that makes Pods fail).

### 14.3 What happens when a container uses more than its limit

| Resource | Type | Over the limit |
|---|---|---|
| CPU | **Compressible** (you can give less and the app is just slower) | The container is **throttled**: it gets less CPU time. It is not killed. |
| Memory | **Incompressible** (you cannot take memory back) | The container is **killed** by the kernel's OOM killer: `OOMKilled`, exit code 137. |

### 14.4 How the scheduler and node use requests

```text
Node: 4 CPU (3.8 allocatable), 16 GiB (14.5 Gi allocatable)

Pod A requests 1 CPU / 2Gi   -> fits
Pod B requests 2 CPU / 4Gi   -> fits     (3 CPU used of 3.8)
Pod C requests 1 CPU / 1Gi   -> DOES NOT FIT (would need 4 CPU of 3.8)
                                -> Pending on this node; scheduler tries other nodes
```

**Allocatable** = node capacity minus what is reserved for the OS and kubelet (`kubectl describe node` shows `Capacity` and `Allocatable`, plus `Allocated resources`).

Requests are about **reservations**, not usage. If your Pods request 2 CPUs but use 0.1, you pay for idle nodes. If they request 0.1 but use 2, nodes get overloaded and the scheduler keeps packing more Pods in. **Set requests close to real typical usage.**

### 14.5 LimitRange and ResourceQuota (preview)

Admins can set **default** requests/limits per namespace (LimitRange) and **total caps** per namespace (ResourceQuota). If a namespace has a quota on CPU/memory, every Pod **must** declare requests/limits or it is rejected. Details in file 04.

### 14.6 In-place Pod resize

Traditionally, changing resources meant recreating the Pod. **In-place Pod resize** (`resizePolicy`, and the Pod `resize` subresource) lets you change CPU and memory of running containers without restarting them. It went **GA in Kubernetes 1.35**. Its main user is the Vertical Pod Autoscaler (file 05). Memory decreases are more limited than increases because memory already in use cannot be taken back.

---

## 15. QoS classes, OOMKilled and CPU throttling

### 15.1 The three QoS classes

Kubernetes puts every Pod into a **Quality of Service (QoS) class** based on its requests and limits. The class decides who gets killed first when a **node** runs out of memory.

| Class | Rule | Eviction order under node memory pressure |
|---|---|---|
| **Guaranteed** | Every container has CPU **and** memory requests **equal to** limits | Last to be evicted |
| **Burstable** | At least one container has a request or limit, but not Guaranteed | Middle (ranked by how much they exceed their request) |
| **BestEffort** | No requests or limits at all | First to be evicted |

```bash
kubectl get pod payments-api-5f6b7d9c8-abcde -o jsonpath='{.status.qosClass}'
# Burstable
```

Example, Guaranteed:

```yaml
resources:
  requests: { cpu: 500m, memory: 512Mi }
  limits:   { cpu: 500m, memory: 512Mi }
```

Rule of thumb:

- Critical stateful components (databases, payment processors): **Guaranteed**.
- Typical APIs: **Burstable** with memory request = memory limit (or close), and a CPU request.
- Never run production workloads as **BestEffort**.

### 15.2 Two different "out of memory" events

1. **Container OOMKilled (limit reached)**: the container used more than its own memory **limit**. The kernel kills it. The container restarts in the same Pod. `kubectl describe pod` shows `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`.
2. **Node-pressure eviction**: the **node** is running low on memory (sum of actual usage is too high, usually because limits are higher than requests). The kubelet **evicts** whole Pods (BestEffort first, then Burstable exceeding requests) to protect the node. Evicted Pods show status `Evicted` and are recreated elsewhere by their controller.

```bash
kubectl describe pod worker-5d8f9c7b4-k2m9x | grep -A5 "Last State"
```

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Wed, 09 Dec 2026 10:01:12 +0000
      Finished:     Wed, 09 Dec 2026 10:14:55 +0000
```

Fixing OOMKilled:

1. Check actual usage: `kubectl top pod`, or memory graphs in Prometheus/Grafana (`container_memory_working_set_bytes`).
2. Is it a **leak** (usage grows until killed) or is the limit just **too small** (spikes on big requests)?
3. Raise the limit, or fix the leak, or reduce memory use (stream big files instead of loading them).
4. **Make the runtime aware of the limit**:
   - **Node.js**: the V8 heap has its own size limit. Set `NODE_OPTIONS=--max-old-space-size=384` (MiB) to about 75% of the container limit, leaving room for non-heap memory. Recent Node versions read cgroup limits better, but setting it explicitly is clear and safe.
   - **.NET**: the GC respects container memory limits automatically. You can tune with `DOTNET_GCHeapHardLimitPercent` (for example `0x4B` = 75%) or switch to workstation GC (`DOTNET_gcServer=0`) for small containers to use less memory.
   - **Java**: `-XX:MaxRAMPercentage=75`.

### 15.3 CPU throttling

The CPU limit is enforced with the Linux **CFS quota**: in each 100 ms period, a container with `limit: 500m` may use 50 ms of CPU time (across all its threads). Once it has used its quota, it is **paused until the next period**.

A multi-threaded app (Node.js uses threads for GC and libuv; .NET uses many threads) can burn the 50 ms quota in the first 10 ms of the period by using 5 cores at once, then sit frozen for 90 ms. Result: **latency spikes**, even though average CPU usage looks low. That is **CPU throttling**.

Signs: p99 latency is bad, CPU usage graph is below the limit, and the metric `container_cpu_cfs_throttled_periods_total` is rising.

Common modern practice (debated, but widespread):

- **Always set CPU requests** (for scheduling and fair sharing).
- **Set memory limits** (memory is incompressible, protect the node).
- **Consider not setting CPU limits** for latency-sensitive services, or set them generously. Without a CPU limit, a container can use idle CPU on the node, and under contention CPU is shared in proportion to **requests** anyway (CPU weight), so a noisy neighbor cannot starve you of your requested share.
- Keep CPU limits where you need hard isolation or predictable cost (multi-tenant clusters), or when you need Guaranteed QoS.

### 15.4 Quick decision table

| Symptom | Likely cause | Fix |
|---|---|---|
| Pod `Pending`, event `Insufficient cpu/memory` | Requests too big for any node, or cluster full | Lower requests, add nodes, let Cluster Autoscaler/Karpenter add nodes |
| `OOMKilled`, exit 137 | Memory limit too low or a leak | Raise limit, fix leak, tune runtime heap |
| High latency, low average CPU | CPU throttling | Raise or remove CPU limit, check throttling metric |
| Pods `Evicted` | Node memory/disk pressure | Set realistic memory requests, avoid BestEffort, check ephemeral storage |
| Nodes mostly idle but "full" | Requests far above real usage | Right-size requests (VPA recommendations, metrics) |

Ephemeral storage can also be requested and limited (`ephemeral-storage: 1Gi`). A container writing too many logs or temp files can get the Pod evicted for exceeding it.

---

## 16. Graceful shutdown

### 16.1 What happens when a Pod is deleted

Pods are deleted during every rolling update, scale-down, node drain and eviction. If your app is killed in the middle of a payment request, the user gets an error. The shutdown sequence:

```text
  kubectl delete / rollout / drain
              |
              v
 1. Pod marked "Terminating" (deletionTimestamp set)
              |
              +--------------------------------------------+
              |                                            |
              v                                            v
 2a. kubelet runs the preStop hook (if any)      2b. EndpointSlice controller removes the Pod
              |                                      from Services; kube-proxy on every node,
              v                                      ingress controllers and the AWS load
 3. kubelet sends SIGTERM to PID 1 in each           balancer update their routing.
    container (after preStop completes)              (This takes some time: 1-10+ seconds)
              |
              v
 4. App stops accepting new connections, finishes in-flight requests, closes DB pools, exits
              |
              v
 5. If still running when terminationGracePeriodSeconds (default 30 s, counted from step 1)
    runs out -> SIGKILL (exit 137)
```

The problem is that **2a and 2b happen in parallel**. Removing the Pod from every node's routing rules and from external load balancers is not instant. If your app receives SIGTERM and exits immediately, some clients are still being routed to it for a few seconds and get `connection refused` or 502 errors.

### 16.2 The fix: preStop sleep + proper SIGTERM handling

```yaml
spec:
  terminationGracePeriodSeconds: 45      # total budget: preStop + app shutdown
  containers:
    - name: api
      image: myregistry/payments-api:1.4.3
      lifecycle:
        preStop:
          sleep:
            seconds: 10                  # keep serving while routing updates propagate
```

The `sleep` action for preStop hooks is built into Kubernetes (beta and on by default from 1.30, GA in 1.34), so it works even in distroless images without a `sleep` binary. On older clusters use `exec: { command: ["sleep", "10"] }`, which needs a `sleep` binary in the image.

During those 10 seconds the app keeps serving normally, while the Pod is being removed from all load balancers. Then SIGTERM arrives, and the app shuts down cleanly, as in the Node.js example in section 13.4 (`server.close()`).

**ASP.NET Core** handles SIGTERM automatically: the host stops accepting new requests and waits for in-flight ones, up to `HostOptions.ShutdownTimeout` (default 30 s since .NET 8; it was 5 s in older versions). Set it below your grace period:

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));
```

Background services (`BackgroundService`) receive a cancelled `stoppingToken`. Workers should stop pulling new messages, finish or release the current one, and exit.

### 16.3 PID 1 and signals (a Docker lesson that matters here)

Kubernetes sends SIGTERM to **PID 1** in the container. If your Dockerfile uses the **shell form** (`CMD npm start` or `CMD node server.js` as a plain string), PID 1 is `/bin/sh`, which does **not forward** signals to your app. Your app never sees SIGTERM and is SIGKILLed after 30 s. Also, `npm start` itself does not reliably forward signals.

Fix:

```dockerfile
# Good: exec form, node is PID 1
CMD ["node", "dist/server.js"]

# Or use a tiny init that forwards signals and reaps zombies
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

For .NET: `ENTRYPOINT ["dotnet", "PayFlow.Api.dll"]` (exec form).

### 16.4 Grace period budget

`terminationGracePeriodSeconds` covers **preStop + app shutdown**. With preStop 10 s and an app that needs up to 25 s to drain, set at least 40 s. Workers with long jobs may need minutes, or should be designed to hand jobs back to the queue (SQS visibility timeout) instead of finishing them.

---

## 17. PodDisruptionBudgets

### 17.1 Voluntary vs involuntary disruptions

- **Involuntary**: hardware failure, kernel panic, node OOM, a cloud zone outage. You cannot prevent these; you survive them with replicas spread across nodes and zones.
- **Voluntary**: things an admin or a tool does on purpose: `kubectl drain` for node upgrades, Cluster Autoscaler or Karpenter removing an underused node, EKS managed node group upgrades.

A **PodDisruptionBudget (PDB)** limits how many Pods of an app can be down **at the same time due to voluntary disruptions**. Tools that use the **Eviction API** (drain, autoscalers, node group upgrades) respect it.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payments-api
  namespace: payflow
spec:
  minAvailable: 2               # or: maxUnavailable: 1  (use one or the other)
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  unhealthyPodEvictionPolicy: AlwaysAllow   # let already-unhealthy Pods be evicted (GA in 1.31)
```

With 3 replicas and `minAvailable: 2`, a drain can evict only one Pod at a time; it waits until the replacement is Ready before evicting the next.

```bash
kubectl get pdb -n payflow
```

```text
NAME           MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
payments-api   2               N/A               1                     5d
```

### 17.2 PDB mistakes

- **PDB that can never be satisfied**: `minAvailable: 3` with `replicas: 3`, or `maxUnavailable: 0`. `ALLOWED DISRUPTIONS` is 0 forever, so node drains hang and cluster upgrades get stuck. Prefer `maxUnavailable: 1`, which keeps working as you scale.
- **Single-replica app with a PDB `minAvailable: 1`**: same problem. Either run 2+ replicas or accept downtime for that app.
- Thinking a PDB protects against node crashes. It does not; only replicas and spreading do.
- `kubectl delete pod` and Deployment rolling updates do **not** go through the Eviction API, so PDBs do not apply to them (rolling updates use `maxUnavailable` instead).

---

## 18. Scheduling: nodeSelector, affinity and anti-affinity

By default the scheduler places Pods anywhere they fit. Often you want control: "run on ARM nodes", "keep API replicas on different nodes", "put the cache next to the API". Kubernetes gives you several tools. They are all based on **node labels**.

```bash
kubectl get nodes --show-labels
kubectl label node node-3 workload=batch
```

Well-known node labels set automatically (on EKS and most clouds):

| Label | Example |
|---|---|
| `kubernetes.io/hostname` | `ip-10-0-12-34.ec2.internal` |
| `kubernetes.io/arch` | `amd64`, `arm64` (Graviton) |
| `kubernetes.io/os` | `linux`, `windows` |
| `topology.kubernetes.io/zone` | `us-east-1a` |
| `topology.kubernetes.io/region` | `us-east-1` |
| `node.kubernetes.io/instance-type` | `m7g.large` |
| `eks.amazonaws.com/nodegroup` | `general` (EKS managed node groups) |
| `karpenter.sh/capacity-type` | `on-demand`, `spot` (Karpenter) |

### 18.1 nodeSelector: simple and strict

```yaml
spec:
  nodeSelector:
    kubernetes.io/arch: arm64
    workload: general
```

The Pod only runs on nodes with **all** these labels. If none exist, it stays Pending.

### 18.2 Node affinity: richer rules

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:     # hard rule
        nodeSelectorTerms:
          - matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["on-demand"]
      preferredDuringSchedulingIgnoredDuringExecution:    # soft rule, with weight 1-100
        - weight: 80
          preference:
            matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: ["arm64"]
```

- **required...**: must match, otherwise Pending.
- **preferred...**: try to match; if impossible, schedule anyway.
- **...IgnoredDuringExecution**: if node labels change later, running Pods are **not** moved.
- Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.

Example use: the `payments-api` must run on on-demand nodes (no Spot interruptions for payment processing), while the `worker` prefers cheap Spot nodes.

### 18.3 Pod affinity and anti-affinity: placement relative to other Pods

These rules look at **labels of Pods already running** in a **topology domain** (a node, a zone...), defined by `topologyKey`.

**Anti-affinity**: keep replicas apart, so one node failure does not take all replicas down.

```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname       # "different nodes"
            labelSelector:
              matchLabels:
                app.kubernetes.io/name: payments-api
```

Using **required** anti-affinity per hostname means you can never have more replicas than nodes (extra replicas stay Pending). Preferred is usually safer, or use topology spread constraints (section 20).

**Affinity**: keep Pods together, for example a cache next to the app that uses it, to reduce latency:

```yaml
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - topologyKey: topology.kubernetes.io/zone   # "same zone"
          labelSelector:
            matchLabels:
              app: redis
```

Pod (anti-)affinity is computationally expensive on large clusters. Use it where it matters.

---

## 19. Taints and tolerations

### 19.1 The idea

Affinity is a Pod saying "I want to go **there**". **Taints** are the opposite: a node saying "**keep away**, unless you have permission". A **toleration** on a Pod is that permission.

Analogy: a taint is a "staff only" sign on a door. A toleration is a staff badge. The badge lets you through the door, but it does not force you to go through it. (To force placement, combine a toleration with node affinity or a nodeSelector.)

### 19.2 Taint effects

| Effect | Meaning |
|---|---|
| `NoSchedule` | New Pods without a matching toleration are not scheduled here. Existing Pods stay. |
| `PreferNoSchedule` | Try to avoid this node, but not guaranteed. |
| `NoExecute` | New Pods are not scheduled, **and existing Pods without a toleration are evicted**. |

```bash
kubectl taint nodes node-5 dedicated=batch:NoSchedule
kubectl taint nodes node-5 dedicated=batch:NoSchedule-     # remove (note the trailing -)
kubectl describe node node-5 | grep Taints
```

### 19.3 Example: dedicated nodes for batch jobs

Taint the batch nodes so normal apps stay off them, and give the batch Jobs a toleration plus a nodeSelector so they go **only** there:

```yaml
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: batch
      effect: NoSchedule
  nodeSelector:
    workload: batch
```

### 19.4 Built-in taints you will meet

- `node-role.kubernetes.io/control-plane:NoSchedule`: keeps apps off control-plane nodes on self-managed clusters.
- `node.kubernetes.io/not-ready:NoExecute` and `node.kubernetes.io/unreachable:NoExecute`: added automatically when a node has problems. Pods get a default toleration of **300 seconds** for these, which is why Pods on a dead node are only replaced after about 5 minutes. You can lower `tolerationSeconds` for faster failover:

```yaml
tolerations:
  - key: node.kubernetes.io/unreachable
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 60
```

- `node.kubernetes.io/memory-pressure`, `disk-pressure`, `pid-pressure`: added when the node is under pressure.
- `node.kubernetes.io/unschedulable:NoSchedule`: added by `kubectl cordon`.
- GPU node groups often have `nvidia.com/gpu:NoSchedule`.
- Karpenter and EKS managed node groups let you define taints on node pools.

### 19.5 cordon and drain

```bash
kubectl cordon node-2          # mark unschedulable; running Pods stay
kubectl drain node-2 --ignore-daemonsets --delete-emptydir-data   # evict Pods (respects PDBs)
# ... do maintenance or terminate the node ...
kubectl uncordon node-2
```

---

## 20. Topology spread constraints

**Topology spread constraints** tell the scheduler to spread Pods **evenly** across domains such as zones or nodes. They are the modern, more flexible way to get high availability.

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule          # hard: Pending rather than unbalanced
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: payments-api
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway         # soft: prefer balance across nodes
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: payments-api
```

- `maxSkew: 1`: the difference between the domain with the most matching Pods and the one with the fewest may be at most 1.
- With 6 replicas over 3 zones you get 2 / 2 / 2. With 4 replicas: 2 / 1 / 1.

```text
 zone us-east-1a      zone us-east-1b      zone us-east-1c
 [api] [api]          [api] [api]          [api] [api]        skew = 0, OK
 [api] [api] [api]    [api] [api]          [api]              skew = 2, NOT allowed with maxSkew 1
```

Useful extras: `minDomains` (require Pods to spread over at least N zones), `nodeAffinityPolicy` / `nodeTaintsPolicy` (which nodes count when computing skew), and `matchLabelKeys: ["pod-template-hash"]` so spreading is computed per ReplicaSet during rolling updates.

Topology spread is evaluated **only at scheduling time**. Over time the spread can drift (after node failures or scale-down). The **descheduler** project can evict Pods to rebalance.

Why this matters on AWS: an availability zone outage is rare but real. With all replicas in one zone, you are down. Spread across 3 zones, you lose a third of capacity.

---

## 21. A complete production-style Deployment

Everything from this file together, for the PayFlow API:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payflow
  labels:
    app.kubernetes.io/name: payments-api
    app.kubernetes.io/part-of: payflow
spec:
  replicas: 3
  revisionHistoryLimit: 5
  minReadySeconds: 5
  progressDeadlineSeconds: 300
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app.kubernetes.io/name: payments-api
        app.kubernetes.io/part-of: payflow
        app.kubernetes.io/version: "1.4.3"
    spec:
      serviceAccountName: payments-api
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: payments-api
          matchLabelKeys: ["pod-template-hash"]
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: karpenter.sh/capacity-type
                    operator: In
                    values: ["on-demand"]
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api:1.4.3
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: PORT
              value: "8080"
            - name: NODE_OPTIONS
              value: "--max-old-space-size=384"
          envFrom:
            - configMapRef:
                name: payments-api-config
            - secretRef:
                name: payments-api-secrets
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              memory: 512Mi
          startupProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 5
            failureThreshold: 24
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /ready, port: http }
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep:
                seconds: 10
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payments-api
  namespace: payflow
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: payments-api
```

What each part buys you:

- 3 replicas, spread across zones, on on-demand nodes: survives node and zone failures, no Spot interruptions.
- `maxSurge: 1 / maxUnavailable: 0` + readiness probe: zero-downtime rollouts that stop on a bad version.
- startup + liveness + readiness probes with sensible timeouts: slow starts are tolerated, hung processes restart, unready Pods get no traffic.
- memory request = limit, CPU request without CPU limit: no throttling, protected node memory, Burstable QoS.
- preStop sleep + grace period: no dropped requests during deploys.
- PDB: node upgrades evict at most one Pod at a time.
- securityContext and a read-only root filesystem: covered in file 04.

---

## 22. Common mistakes

1. **Bare Pods in production** instead of Deployments: no self-healing after node loss.
2. **One replica** for important services: every deploy or node drain is downtime.
3. **Selector and template labels do not match**, or trying to change an immutable selector.
4. **No readiness probe**: broken versions roll out fully; traffic hits Pods before they are ready.
5. **Liveness probe checks the database**: restart storms during a DB blip.
6. **No requests set**: BestEffort Pods, bad scheduling, first to be evicted.
7. **Memory limit lower than the runtime's heap**: OOMKilled under load. Align `--max-old-space-size` or .NET GC limits.
8. **Tight CPU limits on latency-sensitive APIs**: throttling and p99 spikes.
9. **Shell-form `CMD`**: SIGTERM never reaches the app; every shutdown takes 30 s and ends in SIGKILL.
10. **No preStop delay**: a burst of 502 errors on every deploy.
11. **PDB with 0 allowed disruptions**: node drains and cluster upgrades hang.
12. **Required anti-affinity with more replicas than nodes**: Pods stuck Pending.
13. **Running a production database as a plain StatefulSet** without backups or an operator.
14. **Jobs without `ttlSecondsAfterFinished`**, non-idempotent Jobs and CronJobs.
15. **Changing a ConfigMap and expecting env vars to update**: env vars are read only at container start. Use `rollout restart`, or a checksum annotation (file 05, Helm).

---

## 23. Key takeaways

- A **Pod** is one or more containers sharing a network namespace and volumes, scheduled together. Pods are disposable; controllers recreate them with new names and IPs.
- Use a **Deployment** for stateless apps, a **StatefulSet** for stable identity plus per-Pod storage, a **DaemonSet** for one Pod per node, a **Job** for run-to-completion tasks and a **CronJob** for scheduled tasks. ReplicaSets are managed by Deployments.
- **Init containers** run in order before the app. **Native sidecars** (init containers with `restartPolicy: Always`, GA in 1.33) start before, run alongside, and stop after the main containers, and do not block Job completion.
- Rolling updates are governed by **maxSurge** and **maxUnavailable** and only advance when new Pods are **Ready**. Use `rollout status`, `history`, `undo`. Kubernetes does not auto-rollback; CI/CD or Argo Rollouts must.
- **Readiness** controls traffic, **liveness** restarts, **startup** protects slow starts. Liveness must not depend on external systems.
- **Requests** drive scheduling; **limits** cap usage. CPU over limit = throttling; memory over limit = **OOMKilled** (137). QoS: **Guaranteed > Burstable > BestEffort** for eviction order.
- **Graceful shutdown** = readiness off, preStop sleep while load balancers update, SIGTERM handled by PID 1, everything inside `terminationGracePeriodSeconds`.
- **PodDisruptionBudgets** limit voluntary disruptions (drains, autoscaler scale-down, upgrades). Keep them satisfiable.
- Control placement with **nodeSelector / node affinity** (go there), **taints / tolerations** (keep away unless allowed), **pod anti-affinity** and **topology spread constraints** (spread across nodes and zones).

---

## 24. Interview questions

**1. What is a Pod and why does Kubernetes use Pods instead of containers?**
A Pod is the smallest deployable unit: one or more containers that share an IP address, ports and volumes and are always scheduled together on one node. The Pod abstraction lets tightly coupled helpers, such as a proxy or log shipper, run next to the main container and communicate over localhost, while Kubernetes manages them as a single unit.

**2. When would you put multiple containers in one Pod?**
Only when they are tightly coupled and must share a lifecycle, network or files, for example a service mesh proxy sidecar, a log shipper reading the app's files, or an ambassador proxy. Components that scale independently, such as an API and its database, belong in separate Pods.

**3. What is the difference between an init container and a sidecar?**
Init containers run sequentially to completion before the main containers start, for setup tasks. A native sidecar is an init container with `restartPolicy: Always`: it starts before the main containers, keeps running alongside them, is restarted if it fails, stops after them, and does not prevent a Job from completing. Native sidecars are stable since Kubernetes 1.33.

**4. Deployment vs ReplicaSet?**
A ReplicaSet keeps N identical Pods running but cannot update them. A Deployment manages ReplicaSets: each template change creates a new ReplicaSet and the Deployment scales new up and old down according to its strategy, keeping old ReplicaSets for rollback. You use Deployments and rarely touch ReplicaSets directly.

**5. Explain maxSurge and maxUnavailable.**
maxSurge is how many extra Pods above the desired count may exist during a rolling update; maxUnavailable is how many may be unavailable below the desired count. With maxSurge 1 and maxUnavailable 0, Kubernetes adds one new Pod, waits for it to be ready, then removes one old Pod, so capacity never drops. Both default to 25%.

**6. How do you roll back a bad deployment?**
`kubectl rollout undo deployment/<name>` (optionally `--to-revision=N`) restores the previous Pod template, which creates a new revision. Check history with `kubectl rollout history`. With GitOps you revert the Git commit instead, because the GitOps controller would otherwise reapply the bad version.

**7. Does Kubernetes automatically roll back a failed rollout?**
No. If new Pods never become ready, the rollout stalls and after `progressDeadlineSeconds` the Deployment reports ProgressDeadlineExceeded, but the old Pods keep serving. A pipeline must detect it (for example, `kubectl rollout status` exiting non-zero) and run `rollout undo`, or you use a progressive delivery tool like Argo Rollouts with automated analysis.

**8. When would you use a StatefulSet?**
For workloads where each replica needs a stable identity and its own persistent storage: databases, Kafka, ZooKeeper, Elasticsearch. A StatefulSet gives ordered, stable Pod names (`app-0`, `app-1`), stable DNS through a headless Service, per-Pod PersistentVolumeClaims via volumeClaimTemplates, and ordered rollout and scaling. It does not provide replication itself; the application or an operator does that.

**9. Would you run PostgreSQL in Kubernetes for production?**
On AWS I would usually use RDS or Aurora for production because they handle backups, point-in-time recovery, Multi-AZ failover and patching. I would run Postgres in a StatefulSet for dev, CI and preview environments. If it must run in-cluster, I would use an operator such as CloudNativePG that automates replication, failover and backups.

**10. What is a DaemonSet used for?**
Running one copy of a Pod on every node (or every node matching a selector), automatically added to new nodes. Typical uses are log collectors, monitoring agents, CNI plugins, CSI node drivers and kube-proxy.

**11. Job vs CronJob, and what should you keep in mind with them?**
A Job runs Pods until a specified number complete successfully, with retries controlled by backoffLimit. A CronJob creates Jobs on a cron schedule, with options for time zone, concurrency policy and missed-run deadlines. Both can run a task more than once, so tasks must be idempotent, and you should set `ttlSecondsAfterFinished` and history limits to avoid clutter.

**12. Explain liveness, readiness and startup probes.**
Readiness decides whether a Pod receives Service traffic; failing it removes the Pod from endpoints without a restart. Liveness decides whether the container is broken; failing it restarts the container. A startup probe holds off the other two until the app has started, so slow starters are not killed. They can use HTTP, TCP, exec or gRPC checks.

**13. Why should a liveness probe not check the database?**
If the database has a brief outage, every Pod's liveness probe fails together and Kubernetes restarts all of them repeatedly. That turns a short dependency issue into a full outage with restart storms and a thundering herd when the database recovers. Liveness should only check that the process itself is healthy.

**14. What are requests and limits?**
A request is the amount of CPU or memory reserved for a container; the scheduler places Pods based on requests. A limit is the maximum the container may use, enforced by cgroups. Exceeding the CPU limit causes throttling; exceeding the memory limit gets the container OOMKilled.

**15. What are the QoS classes?**
Guaranteed (every container has CPU and memory requests equal to limits), Burstable (some requests or limits set, but not Guaranteed) and BestEffort (nothing set). Under node memory pressure the kubelet evicts BestEffort first, then Burstable Pods using more than their requests, and Guaranteed last.

**16. A container shows OOMKilled with exit code 137. What do you do?**
Confirm with `kubectl describe pod` (Last State: OOMKilled) and check memory usage over time with `kubectl top` or Prometheus. Decide whether it is a leak or a limit that is too small for real peaks. Raise the limit or fix the code, and make sure the runtime respects the limit, for example Node's `--max-old-space-size` or .NET's GC heap limits.

**17. What is CPU throttling and how do you detect it?**
With a CPU limit, the kernel's CFS quota allows a container only a slice of CPU time per 100 ms period; once used, the container is paused until the next period. Multi-threaded apps hit this in bursts, causing latency spikes even at low average CPU. You detect it with the `container_cpu_cfs_throttled_periods_total` metric and fix it by raising or removing CPU limits while keeping sensible requests.

**18. How do you achieve zero-downtime deployments?**
Run at least two replicas, use RollingUpdate with maxUnavailable 0, have a correct readiness probe, handle SIGTERM by draining in-flight requests, add a preStop sleep so load balancers stop routing before the app exits, set terminationGracePeriodSeconds to cover both, keep database changes backward-compatible, and protect against drains with a PodDisruptionBudget.

**19. What happens when a Pod is terminated?**
The Pod is marked Terminating and is removed from Service endpoints in parallel with the preStop hook running. After preStop, the kubelet sends SIGTERM to each container's PID 1. If containers are still running when terminationGracePeriodSeconds (default 30 s) expires, they get SIGKILL.

**20. What is a PodDisruptionBudget?**
A policy that limits how many Pods of an application can be voluntarily disrupted at once, through minAvailable or maxUnavailable. Drains, cluster autoscalers and managed node group upgrades use the Eviction API, which respects it. It does not protect against node crashes, and a PDB that allows zero disruptions blocks drains and upgrades.

**21. Taints and tolerations vs node affinity?**
Node affinity attracts Pods to nodes with certain labels. Taints repel Pods from nodes unless the Pods have a matching toleration. A toleration only permits scheduling on the tainted node and does not force it, so dedicated node pools use a taint plus a toleration plus node affinity or a nodeSelector.

**22. How do you spread replicas across availability zones?**
Use topologySpreadConstraints with `topologyKey: topology.kubernetes.io/zone` and `maxSkew: 1`, choosing DoNotSchedule for a hard rule or ScheduleAnyway for a soft one. Pod anti-affinity with the zone key also works but is less flexible. The node pools must span the zones, and spreading is only enforced at scheduling time.

**23. Why does a Pod on a failed node take about 5 minutes to be replaced?**
When a node becomes unreachable, it gets the `node.kubernetes.io/unreachable:NoExecute` taint, and Pods have a default toleration of 300 seconds for it. Only after that are they evicted and recreated elsewhere by their controllers. You can lower `tolerationSeconds` for faster failover, at the risk of reacting to brief network blips.

