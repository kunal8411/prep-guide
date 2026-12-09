# 07 Kubernetes Hands-on Projects

> Part of the Kubernetes study path. Reading is not enough: you learn Kubernetes by breaking and fixing real clusters. These projects build one small system, step by step, from a local cluster to Helm, autoscaling, GitOps and an outline for Amazon EKS. Every file and command is included. Expect each project to take 1–3 hours.

---

## What you will learn

- How to run a multi-node Kubernetes cluster on your laptop with **kind**.
- How to deploy a real API (Node.js, with an ASP.NET Core variant) and PostgreSQL using **Namespace, Deployment, StatefulSet, Service, ConfigMap, Secret, PVC and probes**.
- How to expose it through an **Ingress** with **TLS** issued by **cert-manager**.
- How to make it **autoscale** with an **HPA** and prove it with a load test.
- How to package everything as a **Helm chart** with **dev and prod values**.
- What it takes to move it to **Amazon EKS**: eksctl or Terraform, ECR, the AWS Load Balancer Controller, RDS, IRSA/Pod Identity.
- How to run it with **GitOps** using **Argo CD**, including drift correction and rollback by Git revert.
- How to describe this work on your **resume** and in interviews.

## Table of contents

1. [Before you start](#1-before-you-start)
2. [Project A: kind cluster + API + PostgreSQL](#2-project-a-kind-cluster--api--postgresql)
3. [Project B: Ingress with NGINX and TLS](#3-project-b-ingress-with-nginx-and-tls)
4. [Project C: Horizontal Pod Autoscaler and a load test](#4-project-c-horizontal-pod-autoscaler-and-a-load-test)
5. [Project D: Package it as a Helm chart](#5-project-d-package-it-as-a-helm-chart)
6. [Project E: Moving to Amazon EKS (outline)](#6-project-e-moving-to-amazon-eks-outline)
7. [Project F: GitOps with Argo CD](#7-project-f-gitops-with-argo-cd)
8. [Project G: Resume and interview talking points](#8-project-g-resume-and-interview-talking-points)
9. [Stretch goals](#9-stretch-goals)
10. [Key takeaways](#10-key-takeaways)
11. [Interview questions](#11-interview-questions)

---

## 1. Before you start

### 1.1 Tools

| Tool | Why | Install (Windows / macOS) |
|---|---|---|
| Docker Desktop (or Docker Engine on Linux) | Builds images, runs kind nodes | docker.com |
| kubectl | Talk to clusters | `winget install -e --id Kubernetes.kubectl` / `brew install kubectl` |
| kind | Local cluster | `winget install -e --id Kubernetes.kind` / `brew install kind` |
| Helm | Charts | `winget install -e --id Helm.Helm` / `brew install helm` |
| Node.js 22+ (optional) | Run the API locally | nodejs.org |
| Git + a GitHub account | Project F | |
| AWS CLI, eksctl (Project E only) | EKS | AWS docs |

Give Docker Desktop at least **4 CPUs and 8 GB RAM** (Settings → Resources).

Check:

```bash
docker version
kubectl version --client
kind version
helm version
```

### 1.2 Shell notes for Windows

Commands are written for **bash** (Git Bash or WSL). In PowerShell most commands work unchanged; the differences you will hit:

- Line continuation: bash uses `\`, PowerShell uses a backtick `` ` ``. Or just put the command on one line.
- `curl` in Windows PowerShell 5.1 is an alias for `Invoke-WebRequest`. Use `curl.exe` to get real curl.
- `base64 -d` does not exist in PowerShell: use `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("..."))`.
- `export VAR=value` becomes `$env:VAR = "value"`.

### 1.3 Project folder layout

You will end up with this structure. Create it now:

```text
payflow-k8s/
├── app/
│   ├── package.json
│   ├── server.js
│   ├── Dockerfile
│   └── .dockerignore
├── kind-config.yaml
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 10-postgres-secret.yaml
│   ├── 11-postgres.yaml
│   ├── 20-api-config.yaml
│   ├── 21-api-secret.yaml
│   ├── 22-api.yaml
│   ├── 30-certs.yaml
│   ├── 31-ingress.yaml
│   ├── 40-hpa.yaml
│   └── 41-loadgen.yaml
├── charts/
│   └── payflow/ ...            (Project D)
└── argocd/
    └── payflow-dev.yaml        (Project F)
```

```bash
mkdir -p payflow-k8s/app payflow-k8s/k8s payflow-k8s/charts payflow-k8s/argocd
cd payflow-k8s
```

---

## 2. Project A: kind cluster + API + PostgreSQL

**Goal:** a 3-node local cluster running the PayFlow `payments-api` (2 replicas) and PostgreSQL (StatefulSet with a persistent volume), wired with a ConfigMap and Secrets, with health probes, reachable through port-forward.

```text
            kubectl port-forward svc/payments-api 8080:80
 laptop  -------------------------------------------------->  Service payments-api (ClusterIP :80)
                                                                   |
                                                    +--------------+--------------+
                                                    v                             v
                                        Pod payments-api (:8080)      Pod payments-api (:8080)
                                                    |                             |
                                                    +-------------+---------------+
                                                                  v
                                                   Service postgres (headless :5432)
                                                                  |
                                                                  v
                                                     Pod postgres-0  --- PVC data-postgres-0
```

### 2.1 The application

A small Express API with a health endpoint (liveness), a readiness endpoint (checks the database), a payments resource, and a CPU-burning endpoint we will use for the load test.

`app/package.json`:

```json
{
  "name": "payments-api",
  "version": "0.1.0",
  "private": true,
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.21.2",
    "pg": "^8.13.1"
  }
}
```

`app/server.js`:

```js
const express = require('express');
const { Pool } = require('pg');
const fs = require('fs');
const os = require('os');

const port = Number(process.env.PORT || 8080);
const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT || 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: Number(process.env.DB_POOL_SIZE || 5),
  connectionTimeoutMillis: 2000,
  // TLS to the database (needed for Amazon RDS in Project E): verify the server with the given CA bundle.
  ssl: process.env.DB_SSL_CA_FILE ? { ca: fs.readFileSync(process.env.DB_SSL_CA_FILE, 'utf8') } : undefined
});

let shuttingDown = false;
const app = express();
app.use(express.json());

// Liveness: is this process alive? No dependency checks here.
app.get('/healthz', (_req, res) => res.send('ok'));

// Readiness: can we serve traffic right now?
app.get('/ready', async (_req, res) => {
  if (shuttingDown) return res.status(503).send('shutting down');
  try {
    await pool.query('SELECT 1');
    res.send('ready');
  } catch (err) {
    res.status(503).send('database not reachable');
  }
});

app.get('/api/info', (_req, res) => {
  res.json({ pod: os.hostname(), version: process.env.APP_VERSION || 'dev', env: process.env.APP_ENV });
});

app.get('/api/payments', async (_req, res, next) => {
  try {
    const { rows } = await pool.query('SELECT id, payee, amount, created_at FROM payments ORDER BY id DESC LIMIT 50');
    res.json(rows);
  } catch (err) { next(err); }
});

app.post('/api/payments', async (req, res, next) => {
  try {
    const { payee, amount } = req.body;
    if (!payee || typeof amount !== 'number' || amount <= 0) return res.status(400).json({ error: 'invalid payment' });
    const { rows } = await pool.query(
      'INSERT INTO payments (payee, amount) VALUES ($1, $2) RETURNING id, payee, amount, created_at',
      [payee, amount]
    );
    res.status(201).json(rows[0]);
  } catch (err) { next(err); }
});

// Burns CPU for ~ms milliseconds: used for the autoscaling test (Project C).
app.get('/api/work', (req, res) => {
  const ms = Math.min(Number(req.query.ms || 50), 1000);
  const end = Date.now() + ms;
  let x = 0;
  while (Date.now() < end) x += Math.sqrt(Math.random());
  res.json({ pod: os.hostname(), x: Math.round(x) });
});

app.use((err, _req, res, _next) => {
  console.error(JSON.stringify({ level: 'error', msg: err.message }));
  res.status(500).json({ error: 'internal error' });
});

async function init() {
  // Retry until the database is reachable: Kubernetes has no depends_on.
  for (let attempt = 1; ; attempt++) {
    try {
      await pool.query(`CREATE TABLE IF NOT EXISTS payments (
        id SERIAL PRIMARY KEY,
        payee TEXT NOT NULL,
        amount NUMERIC(12,2) NOT NULL,
        created_at TIMESTAMPTZ NOT NULL DEFAULT now())`);
      console.log(JSON.stringify({ level: 'info', msg: 'database ready' }));
      return;
    } catch (err) {
      console.log(JSON.stringify({ level: 'warn', msg: 'database not ready, retrying', attempt }));
      await new Promise((r) => setTimeout(r, Math.min(1000 * attempt, 10000)));
    }
  }
}

const server = app.listen(port, '0.0.0.0', () => {
  console.log(JSON.stringify({ level: 'info', msg: `listening on ${port}` }));
});
init();

// Graceful shutdown: fail readiness, finish in-flight requests, close the pool.
process.on('SIGTERM', () => {
  console.log(JSON.stringify({ level: 'info', msg: 'SIGTERM received' }));
  shuttingDown = true;
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 20000).unref();
});
```

Note the important details that come straight from files 02 and 03: listen on `0.0.0.0`, retry the database instead of crashing, a cheap `/healthz`, a dependency-aware `/ready`, and SIGTERM handling.

`app/Dockerfile`:

```dockerfile
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev && npm cache clean --force
COPY server.js ./
# Numeric ID of the image's "node" user, so runAsNonRoot can verify it
USER 1000
EXPOSE 8080
# Exec form: node is PID 1 and receives SIGTERM
CMD ["node", "server.js"]
```

> Dockerfiles only treat `#` as a comment at the **start** of a line. A trailing comment such as `CMD ["node", "server.js"]  # note` breaks the JSON exec form and silently turns it into shell form, which brings back the PID 1 signal problem from file 02.

`app/.dockerignore`:

```text
node_modules
npm-debug.log
```

> **ASP.NET Core variant.** If you prefer .NET, create a minimal API with the same routes (`/healthz` via `MapHealthChecks` with a "live" tag, `/ready` with an Npgsql health check, `/api/payments` with Npgsql or EF Core), use `mcr.microsoft.com/dotnet/aspnet:10.0` with `USER $APP_UID`, and listen on 8080 (the default since .NET 8). Use `ConnectionStrings__Payments` as the env var name. Everything else in these projects stays the same; just change the image name.

Build the image:

```bash
docker build -t payments-api:0.1.0 ./app
```

**What you should see:** `naming to docker.io/library/payments-api:0.1.0` at the end.

### 2.2 Create the cluster

`kind-config.yaml` (1 control-plane + 2 workers; the port mappings are for Project B):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: payflow
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
```

> If ports 80/443 are already used on your machine (IIS, another web server, Skype on old Windows), change `hostPort` to `8080` and `8443` and use those ports in Project B URLs.

```bash
kind create cluster --config kind-config.yaml
kubectl cluster-info --context kind-payflow
kubectl get nodes
```

**What you should see:**

```text
NAME                    STATUS   ROLES           AGE   VERSION
payflow-control-plane   Ready    control-plane   60s   v1.3x.x
payflow-worker          Ready    <none>          40s   v1.3x.x
payflow-worker2         Ready    <none>          40s   v1.3x.x
```

Load your image into the cluster (kind nodes cannot see your local Docker images):

```bash
kind load docker-image payments-api:0.1.0 --name payflow
```

### 2.3 Namespace

`k8s/00-namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payflow
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
```

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl config set-context --current --namespace=payflow
```

From now on commands run in `payflow` by default. We enforce the **restricted** Pod Security level from day one, so our manifests must be hardened (file 04).

### 2.4 PostgreSQL: Secret, headless Service, StatefulSet with a PVC

`k8s/10-postgres-secret.yaml` (for a local lab only; real environments use External Secrets, file 04):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-auth
  namespace: payflow
type: Opaque
stringData:
  POSTGRES_USER: payflow
  POSTGRES_PASSWORD: local-dev-only-password
  POSTGRES_DB: payflow
```

`k8s/11-postgres.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: payflow
  labels:
    app.kubernetes.io/name: postgres
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: payflow
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: postgres
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgres
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 70                 # the "postgres" user in the Alpine image
        runAsGroup: 70
        fsGroup: 70
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports:
            - name: postgres
              containerPort: 5432
          envFrom:
            - secretRef:
                name: postgres-auth
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            periodSeconds: 5
            timeoutSeconds: 3
          livenessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            initialDelaySeconds: 30
            periodSeconds: 15
            timeoutSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              memory: 512Mi
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
            - name: run
              mountPath: /var/run/postgresql
      volumes:
        - name: run
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

```bash
kubectl apply -f k8s/10-postgres-secret.yaml -f k8s/11-postgres.yaml
kubectl get statefulset,pods,pvc -w
```

**What you should see** (press Ctrl+C once the Pod is Ready):

```text
NAME                        READY   AGE
statefulset.apps/postgres   1/1     45s

NAME             READY   STATUS    RESTARTS   AGE
pod/postgres-0   1/1     Running   0          45s

NAME                                    STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-6f1e...     1Gi        RWO            standard       45s
```

Check the database:

```bash
kubectl exec -it postgres-0 -- psql -U payflow -d payflow -c 'select version();'
```

### 2.5 API configuration: ConfigMap and Secret

`k8s/20-api-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payments-api-config
  namespace: payflow
data:
  APP_ENV: "local"
  APP_VERSION: "0.1.0"
  DB_HOST: "postgres"
  DB_PORT: "5432"
  DB_NAME: "payflow"
  DB_POOL_SIZE: "5"
```

`k8s/21-api-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: payments-api-db
  namespace: payflow
type: Opaque
stringData:
  DB_USER: payflow
  DB_PASSWORD: local-dev-only-password
```

### 2.6 API Deployment and Service

`k8s/22-api.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-api
  namespace: payflow
automountServiceAccountToken: false
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payflow
  labels:
    app.kubernetes.io/name: payments-api
spec:
  replicas: 2
  revisionHistoryLimit: 5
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
    spec:
      serviceAccountName: payments-api
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: payments-api
      containers:
        - name: api
          image: payments-api:0.1.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: payments-api-config
            - secretRef:
                name: payments-api-db
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 256Mi
          startupProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 10
            timeoutSeconds: 2
          readinessProbe:
            httpGet: { path: /ready, port: http }
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: payments-api
  namespace: payflow
  labels:
    app.kubernetes.io/name: payments-api
spec:
  selector:
    app.kubernetes.io/name: payments-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

> If your cluster is older than Kubernetes 1.30 and rejects `preStop.sleep`, replace it with `exec: { command: ["sleep", "5"] }` (the Alpine image has `sleep`).

```bash
kubectl apply -f k8s/20-api-config.yaml -f k8s/21-api-secret.yaml -f k8s/22-api.yaml
kubectl rollout status deploy/payments-api
kubectl get pods -o wide
```

**What you should see:**

```text
deployment "payments-api" successfully rolled out

NAME                            READY   STATUS    RESTARTS   AGE   IP           NODE
payments-api-6c9f7b8d5d-2xkqv   1/1     Running   0          30s   10.244.1.5   payflow-worker
payments-api-6c9f7b8d5d-tm4zc   1/1     Running   0          30s   10.244.2.4   payflow-worker2
postgres-0                      1/1     Running   0          5m    10.244.2.3   payflow-worker2
```

The two API Pods landed on different workers thanks to the topology spread constraint.

### 2.7 Test it

```bash
kubectl port-forward svc/payments-api 8080:80
```

In a second terminal:

```bash
curl -s localhost:8080/api/info
curl -s -X POST localhost:8080/api/payments -H 'Content-Type: application/json' -d '{"payee":"Electricity Co","amount":120.5}'
curl -s localhost:8080/api/payments
```

PowerShell:

```powershell
curl.exe -s localhost:8080/api/info
curl.exe -s -X POST localhost:8080/api/payments -H "Content-Type: application/json" -d '{\"payee\":\"Electricity Co\",\"amount\":120.5}'
```

**What you should see:**

```text
{"pod":"payments-api-6c9f7b8d5d-2xkqv","version":"0.1.0","env":"local"}
{"id":1,"payee":"Electricity Co","amount":"120.50","created_at":"2026-12-09T10:21:33.512Z"}
[{"id":1,"payee":"Electricity Co","amount":"120.50","created_at":"2026-12-09T10:21:33.512Z"}]
```

### 2.8 Experiments (do these; they teach the most)

1. **Self-healing:** `kubectl delete pod -l app.kubernetes.io/name=payments-api` and watch with `kubectl get pods -w`. New Pods appear immediately.
2. **Data survives:** `kubectl delete pod postgres-0`. When it comes back, `curl localhost:8080/api/payments` (restart the port-forward) still shows your payment, because the PVC kept the data.
3. **Readiness in action:** `kubectl scale statefulset postgres --replicas=0`. Within seconds, `kubectl get pods` shows the API Pods `0/1 READY` (readiness fails) but **not restarting** (liveness still passes). `kubectl get endpointslices -l kubernetes.io/service-name=payments-api` shows no ready endpoints. Scale back to 1 and they become ready again. This is exactly why liveness must not check the database.
4. **Rolling update:** `kubectl set image deploy/payments-api api=payments-api:0.2.0` (an image that does not exist). Watch `kubectl get pods`: a new Pod goes to `ErrImagePull`, old Pods keep serving (maxUnavailable 0). Fix with `kubectl rollout undo deploy/payments-api`.
5. **Look at everything:** `kubectl describe pod <api-pod>`, `kubectl logs -l app.kubernetes.io/name=payments-api --prefix`, `kubectl get events --sort-by=.lastTimestamp`.

### 2.9 Troubleshooting Project A

| Symptom | Cause | Fix |
|---|---|---|
| API Pod `ErrImagePull` / `ImagePullBackOff` for `payments-api:0.1.0` | Image not loaded into kind | `kind load docker-image payments-api:0.1.0 --name payflow` |
| `CreateContainerConfigError` | Secret/ConfigMap name or key wrong, or not yet created | `kubectl describe pod` shows the missing name; apply it |
| `container has runAsNonRoot and image has non-numeric user` | Image uses `USER node` | Use `USER 1000` in the Dockerfile, or set `runAsUser: 1000` (already in the manifest) |
| Deployment `0/2` and no Pods at all | Pod Security `restricted` rejected the Pods | `kubectl describe rs` → fix the securityContext the message names |
| Postgres `CrashLoopBackOff`: "directory ... exists but is not empty" | `PGDATA` points at the volume root (`lost+found`) | Keep `PGDATA` in the `pgdata` subfolder |
| Postgres "could not create lock file /var/run/postgresql" | Read-only or root-owned run directory | The `run` emptyDir mount (already included) |
| API `0/1 READY`, logs "database not ready" | Postgres not ready, wrong password, wrong host | Check `kubectl get pods`, compare the two Secrets, `DB_HOST=postgres` |
| PVC `Pending` | No default StorageClass | kind ships `standard`; check `kubectl get storageclass` |
| `port-forward` "address already in use" | Port 8080 taken locally | Use `9090:80` |

---

## 3. Project B: Ingress with NGINX and TLS

**Goal:** reach the API at `https://api.localtest.me` (no port-forward) through an ingress controller, with a TLS certificate issued and renewed by cert-manager.

`localtest.me` is a public DNS name whose every subdomain resolves to `127.0.0.1`, so `api.localtest.me` points at your laptop without editing the hosts file. (If your network blocks such DNS answers, add `127.0.0.1 api.localtest.me` to your hosts file: `C:\Windows\System32\drivers\etc\hosts` on Windows, `/etc/hosts` on macOS/Linux.)

```text
 curl https://api.localtest.me
      |  127.0.0.1:443  (kind extraPortMappings -> control-plane node container port 443)
      v
 ingress-nginx controller Pod (hostPort 443, on the control-plane node)
      |  TLS terminated with Secret "payments-api-tls" (issued by cert-manager)
      |  Host: api.localtest.me  ->  Service payments-api:80
      v
 payments-api Pods
```

> **Important 2026 note.** The community **ingress-nginx** controller was **retired** (maintenance ended March 2026; see file 03, §12.5). It still works and is still the controller most tutorials and the kind docs show, which is why we use it for this **local learning lab**. For anything real, use a maintained controller or the **Gateway API** (an optional Gateway variant is at the end of this project). The concepts (IngressClass, Ingress rules, TLS Secrets, cert-manager) are identical.

### 3.1 Install the ingress controller

The kind-specific manifest runs the controller with host ports 80/443 on a node labelled `ingress-ready=true`:

```bash
kubectl label node payflow-control-plane ingress-ready=true
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

**What you should see:** `pod/ingress-nginx-controller-xxxx condition met`.

```bash
kubectl get pods -n ingress-nginx
kubectl get ingressclass
```

```text
NAME    CONTROLLER             PARAMETERS   AGE
nginx   k8s.io/ingress-nginx   <none>       1m
```

Test that the controller answers (no Ingress yet, so a 404 is expected and correct):

```bash
curl -i http://localhost/
```

```text
HTTP/1.1 404 Not Found
...
<center>nginx</center>
```

### 3.2 Install cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true
kubectl get pods -n cert-manager
```

**What you should see:** three Pods (`cert-manager`, `cert-manager-cainjector`, `cert-manager-webhook`) Running.

### 3.3 Create a local Certificate Authority and an issuer

Let's Encrypt cannot issue certificates for `localtest.me` on your laptop (it must reach you from the internet). Locally we create our **own CA** with cert-manager: a self-signed root certificate, then a `ClusterIssuer` that signs certificates with that root. In real environments you would swap this for a Let's Encrypt ClusterIssuer (file 03, §13) or ACM on an ALB.

`k8s/30-certs.yaml`:

```yaml
# 1. A bootstrap issuer that can only self-sign
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-bootstrap
spec:
  selfSigned: {}
---
# 2. Our local root CA certificate, stored in a Secret in the cert-manager namespace
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: payflow-local-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: PayFlow Local CA
  secretName: payflow-local-ca
  duration: 87600h            # 10 years, local lab only
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    kind: ClusterIssuer
    name: selfsigned-bootstrap
---
# 3. The issuer our Ingresses will use: signs with the local CA
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: payflow-local-ca
spec:
  ca:
    secretName: payflow-local-ca
```

```bash
kubectl apply -f k8s/30-certs.yaml
kubectl get clusterissuer
kubectl get certificate -n cert-manager
```

**What you should see:**

```text
NAME                   READY   AGE
payflow-local-ca       True    10s
selfsigned-bootstrap   True    10s

NAME               READY   SECRET             AGE
payflow-local-ca   True    payflow-local-ca   10s
```

### 3.4 The Ingress

`k8s/31-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments-api
  namespace: payflow
  annotations:
    cert-manager.io/cluster-issuer: payflow-local-ca
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "1m"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.localtest.me
      secretName: payments-api-tls
  rules:
    - host: api.localtest.me
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: payments-api
                port:
                  name: http
```

```bash
kubectl apply -f k8s/31-ingress.yaml
kubectl get ingress
kubectl get certificate
```

**What you should see:**

```text
NAME           CLASS   HOSTS              ADDRESS     PORTS     AGE
payments-api   nginx   api.localtest.me   localhost   80, 443   20s

NAME               READY   SECRET             AGE
payments-api-tls   True    payments-api-tls   20s
```

cert-manager saw the annotation, created a `Certificate`, and stored the signed certificate in the `payments-api-tls` Secret.

### 3.5 Test HTTP, HTTPS and trust

Our NetworkPolicies do not exist yet, so the controller can reach the API Pods. (If you added a default-deny policy, allow traffic from the `ingress-nginx` namespace first; file 03, §15.5.)

```bash
curl -i http://api.localtest.me/api/info          # redirected to https (308)
curl -k https://api.localtest.me/api/info          # -k skips certificate verification
```

Trust the CA properly instead of `-k`:

```bash
kubectl get secret payflow-local-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > payflow-ca.crt
curl --cacert payflow-ca.crt https://api.localtest.me/api/info
```

PowerShell (save the CA file):

```powershell
$b64 = kubectl get secret payflow-local-ca -n cert-manager -o jsonpath='{.data.ca\.crt}'
[IO.File]::WriteAllBytes("$PWD\payflow-ca.crt", [Convert]::FromBase64String($b64))
curl.exe --cacert payflow-ca.crt https://api.localtest.me/api/info
```

**What you should see:**

```text
HTTP/1.1 308 Permanent Redirect
Location: https://api.localtest.me/api/info

{"pod":"payments-api-6c9f7b8d5d-tm4zc","version":"0.1.0","env":"local"}
```

Run the HTTPS call several times: the `pod` value changes as the controller balances across Pods.

Inspect the certificate:

```bash
kubectl describe certificate payments-api-tls
openssl s_client -connect api.localtest.me:443 -servername api.localtest.me </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```

```text
issuer=CN = PayFlow Local CA
subject=
notBefore=Dec  9 10:40:12 2026 GMT
notAfter=Mar  9 10:40:12 2027 GMT
```

(Optional: import `payflow-ca.crt` into your OS/browser trust store to get a green lock in the browser. Remove it when you finish the lab.)

### 3.6 Optional: the same with the Gateway API

To practice the modern API, install a Gateway API implementation (for example **Envoy Gateway** or **NGINX Gateway Fabric**) following its current quick-start (versions change often, so use the project's docs). Then the equivalent of the Ingress above is:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: local
  namespace: payflow
  annotations:
    cert-manager.io/cluster-issuer: payflow-local-ca     # cert-manager supports Gateways (enable its Gateway API support)
spec:
  gatewayClassName: eg                                    # the class your implementation installs
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: api.localtest.me
      tls:
        mode: Terminate
        certificateRefs:
          - name: payments-api-gw-tls
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: payments-api
  namespace: payflow
spec:
  parentRefs:
    - name: local
  hostnames: ["api.localtest.me"]
  rules:
    - backendRefs:
        - name: payments-api
          port: 80
```

On kind, the Gateway's data-plane Service is of type LoadBalancer; use `kubectl port-forward` to it, or the implementation's documented kind setup (or `cloud-provider-kind`) to get an address.

### 3.7 Troubleshooting Project B

| Symptom | Cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect to localhost port 80` | Cluster created without `extraPortMappings`, or controller not on the control-plane node | Recreate the cluster with the config; check `kubectl get pods -n ingress-nginx -o wide` runs on `payflow-control-plane` and that the node has `ingress-ready=true` |
| Controller Pod `Pending` | Node label missing | `kubectl label node payflow-control-plane ingress-ready=true` |
| Port 80/443 conflict on Windows | Another service uses it | Use hostPort 8080/8443 in `kind-config.yaml`, then `https://api.localtest.me:8443` |
| `ADDRESS` empty on the Ingress, 404 from nginx | Wrong `ingressClassName`, or host mismatch | Use `nginx`; call with the exact host |
| `503 Service Temporarily Unavailable` | Service has no ready endpoints | Check API Pods readiness and EndpointSlices |
| Certificate `READY False` | Issuer not ready, wrong issuer name in annotation | `kubectl describe certificate`, `kubectl describe certificaterequest`, check `kubectl get clusterissuer` |
| Browser warns "not secure" | Local CA not trusted | Expected; use `--cacert` or import the CA |
| `curl: (6) Could not resolve host: api.localtest.me` | DNS rebinding protection on your router/DNS | Add the hosts-file entry |

---

## 4. Project C: Horizontal Pod Autoscaler and a load test

**Goal:** the API scales from 2 to up to 8 replicas when CPU usage rises, and back down after the load stops.

### 4.1 Install metrics-server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# kind's kubelets use self-signed certificates: allow metrics-server to skip verification (local only!)
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment metrics-server -n kube-system
```

Wait about a minute, then:

```bash
kubectl top nodes
kubectl top pods
```

**What you should see:**

```text
NAME                    CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
payflow-control-plane   180m         4%       820Mi           10%
payflow-worker          60m          1%       410Mi           5%
payflow-worker2         75m          1%       520Mi           6%

NAME                            CPU(cores)   MEMORY(bytes)
payments-api-6c9f7b8d5d-2xkqv   1m           38Mi
payments-api-6c9f7b8d5d-tm4zc   1m           37Mi
postgres-0                      3m           40Mi
```

If you see `error: Metrics API not available`, wait another minute and check `kubectl logs -n kube-system deploy/metrics-server`.

### 4.2 Create the HPA

`k8s/40-hpa.yaml`:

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
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50          # 50% of the 100m request = 50m per Pod
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Pods
          value: 2
          periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 60      # short for the lab; production often uses 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 30
```

```bash
kubectl apply -f k8s/40-hpa.yaml
kubectl get hpa
```

**What you should see** (targets may show `<unknown>` for the first 30–60 seconds):

```text
NAME           REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
payments-api   Deployment/payments-api   cpu: 1%/50%   2         8         2          40s
```

> The Deployment manifest still says `replicas: 2`. If you re-apply `22-api.yaml` later, it resets replicas and fights the HPA. In real projects remove `replicas` from the manifest when an HPA owns it (the Helm chart in Project D does this).

### 4.3 Generate load

`k8s/41-loadgen.yaml` (busybox Pods calling the CPU endpoint in a loop, inside the cluster):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loadgen
  namespace: payflow
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: loadgen
  template:
    metadata:
      labels:
        app.kubernetes.io/name: loadgen
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: loadgen
          image: busybox:1.36
          command: ["/bin/sh", "-c"]
          args:
            - while true; do wget -q -O /dev/null "http://payments-api/api/work?ms=50"; done
          resources:
            requests: { cpu: 20m, memory: 16Mi }
            limits: { memory: 32Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
```

Open two terminals to watch:

```bash
kubectl get hpa payments-api -w
```

```bash
kubectl get pods -l app.kubernetes.io/name=payments-api -w
```

Start the load:

```bash
kubectl apply -f k8s/41-loadgen.yaml
```

**What you should see** over 1–3 minutes:

```text
NAME           REFERENCE                 TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
payments-api   Deployment/payments-api   cpu: 1%/50%     2         8         2          5m
payments-api   Deployment/payments-api   cpu: 310%/50%   2         8         2          5m
payments-api   Deployment/payments-api   cpu: 310%/50%   2         8         4          5m
payments-api   Deployment/payments-api   cpu: 165%/50%   2         8         6          6m
payments-api   Deployment/payments-api   cpu: 96%/50%    2         8         8          6m
```

The HPA hits `maxReplicas: 8`. CPU stays above target because our load is unlimited, which is a realistic signal: in production that is the "HPA at max" alert, meaning you need a higher max, more efficient code, or more nodes.

Check the decisions:

```bash
kubectl describe hpa payments-api | tail -15
```

```text
Events:
  Normal  SuccessfulRescale  2m   horizontal-pod-autoscaler  New size: 4; reason: cpu resource utilization (percentage of request) above target
  Normal  SuccessfulRescale  90s  horizontal-pod-autoscaler  New size: 6; reason: cpu resource utilization (percentage of request) above target
  Normal  SuccessfulRescale  60s  horizontal-pod-autoscaler  New size: 8; reason: cpu resource utilization (percentage of request) above target
```

Stop the load and watch it scale down (about one Pod every 30 s after a 60 s window):

```bash
kubectl delete -f k8s/41-loadgen.yaml
```

### 4.4 Optional: a proper load test with k6

```bash
kubectl run k6 --rm -i --restart=Never --image=grafana/k6 -- run - <<'EOF'
import http from 'k6/http';
export const options = { vus: 30, duration: '2m' };
export default function () { http.get('http://payments-api.payflow/api/work?ms=30'); }
EOF
```

k6 prints request rate, latency percentiles (p90, p95) and error rate at the end. Compare latency at 2 replicas versus 8. (If the restricted Pod Security level rejects the `kubectl run` Pod, run it in another namespace such as `default`, which keeps the `payflow.` part of the URL working.)

### 4.5 Experiments

- Change `averageUtilization` to 80 and repeat: fewer Pods, higher latency.
- Remove the CPU `requests` from the Deployment and re-apply: the HPA shows `<unknown>`. Restore them.
- Set the API memory limit to `40Mi` and generate load: watch for `OOMKilled` in `kubectl describe pod`. Restore it.

### 4.6 Troubleshooting Project C

| Symptom | Cause | Fix |
|---|---|---|
| `TARGETS <unknown>` for minutes | metrics-server not working, or no CPU requests | Check `kubectl top pods`; metrics-server logs; `--kubelet-insecure-tls` patch on kind |
| HPA scales up, Pods `Pending` | Laptop/Docker out of CPU or memory | Lower `maxReplicas`, give Docker more resources |
| No scale-up even under load | `/api/work` not reached (check loadgen logs), or target too high | `kubectl logs deploy/loadgen`, lower the target |
| Replicas jump back to 2 | You re-applied the Deployment with `replicas: 2` | Remove `replicas` when using an HPA |

---

## 5. Project D: Package it as a Helm chart

**Goal:** turn the raw YAML into one reusable Helm chart, `payflow`, with environment-specific values: **dev** (in-cluster Postgres, 1 replica, no HPA) and **prod** (external database such as RDS, existing Secret from External Secrets, HPA, PDB, Ingress). Then practice install, upgrade, history and rollback.

Free resources first (the chart will recreate everything in new namespaces):

```bash
kubectl delete namespace payflow
kubectl config set-context --current --namespace=default
```

### 5.1 Chart files

```text
charts/payflow/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-prod.yaml
└── templates/
    ├── _helpers.tpl
    ├── serviceaccount.yaml
    ├── configmap.yaml
    ├── secret.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── pdb.yaml
    ├── postgres.yaml
    └── NOTES.txt
```

`charts/payflow/Chart.yaml`:

```yaml
apiVersion: v2
name: payflow
description: PayFlow payments API (and optional in-cluster PostgreSQL for dev)
type: application
version: 0.1.0
appVersion: "0.1.0"
```

`charts/payflow/values.yaml` (defaults, documented):

```yaml
# -- Environment name shown by /api/info
env: dev

image:
  repository: payments-api
  tag: ""                       # defaults to .Chart.AppVersion
  pullPolicy: IfNotPresent

replicaCount: 1                 # ignored when autoscaling.enabled=true

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 256Mi

service:
  port: 80

ingress:
  enabled: false
  className: nginx
  host: ""
  clusterIssuer: ""             # cert-manager ClusterIssuer; empty = no TLS
  annotations: {}

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 8
  targetCPUUtilization: 60

pdb:
  enabled: false

database:
  host: ""                      # empty + postgres.enabled=true -> in-cluster Postgres Service
  port: 5432
  name: payflow
  poolSize: 5
  sslCaConfigMap: ""            # ConfigMap holding ca.pem (e.g. the RDS CA bundle)
  # Credentials: either create a Secret from values (dev only!) or use an existing one (prod).
  existingSecret: ""            # must contain keys DB_USER and DB_PASSWORD
  user: payflow
  password: ""

postgres:
  enabled: false
  image: postgres:17-alpine
  storage: 1Gi
```

`charts/payflow/values-dev.yaml`:

```yaml
env: dev
replicaCount: 1
ingress:
  enabled: true
  host: api-dev.localtest.me
  clusterIssuer: payflow-local-ca
database:
  password: dev-only-password       # local lab only; never put real passwords in values files
postgres:
  enabled: true
```

`charts/payflow/values-prod.yaml`:

```yaml
env: prod
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    memory: 512Mi
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilization: 60
pdb:
  enabled: true
ingress:
  enabled: true
  host: api.payflow.example
  clusterIssuer: letsencrypt-prod
database:
  host: payflow-prod.cluster-abc123.us-east-1.rds.amazonaws.com
  existingSecret: payments-api-db   # created by External Secrets Operator from AWS Secrets Manager
  sslCaConfigMap: rds-ca-bundle
  poolSize: 10
postgres:
  enabled: false
```

### 5.2 Templates

`templates/_helpers.tpl`:

```yaml
{{- define "payflow.fullname" -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "payflow.selectorLabels" -}}
app.kubernetes.io/name: payments-api
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}

{{- define "payflow.labels" -}}
{{ include "payflow.selectorLabels" . }}
app.kubernetes.io/version: {{ .Values.image.tag | default .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
app.kubernetes.io/part-of: payflow
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{- end -}}

{{- define "payflow.dbSecretName" -}}
{{- if .Values.database.existingSecret -}}
{{ .Values.database.existingSecret }}
{{- else -}}
{{ include "payflow.fullname" . }}-db
{{- end -}}
{{- end -}}

{{- define "payflow.dbHost" -}}
{{- if .Values.database.host -}}
{{ .Values.database.host }}
{{- else if .Values.postgres.enabled -}}
{{ include "payflow.fullname" . }}-postgres
{{- else -}}
{{ fail "Set database.host or enable postgres" }}
{{- end -}}
{{- end -}}
```

`templates/serviceaccount.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
automountServiceAccountToken: false
```

`templates/configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
data:
  APP_ENV: {{ .Values.env | quote }}
  APP_VERSION: {{ .Values.image.tag | default .Chart.AppVersion | quote }}
  DB_HOST: {{ include "payflow.dbHost" . | quote }}
  DB_PORT: {{ .Values.database.port | quote }}
  DB_NAME: {{ .Values.database.name | quote }}
  DB_POOL_SIZE: {{ .Values.database.poolSize | quote }}
  {{- if .Values.database.sslCaConfigMap }}
  DB_SSL_CA_FILE: /etc/db-ca/ca.pem
  {{- end }}
```

`templates/secret.yaml`:

```yaml
{{- if not .Values.database.existingSecret }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "payflow.fullname" . }}-db
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
type: Opaque
stringData:
  DB_USER: {{ .Values.database.user | quote }}
  DB_PASSWORD: {{ required "database.password is required when no existingSecret is given" .Values.database.password | quote }}
{{- end }}
```

`templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      {{- include "payflow.selectorLabels" . | nindent 6 }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        {{- include "payflow.labels" . | nindent 8 }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        checksum/secret: {{ include (print $.Template.BasePath "/secret.yaml") . | sha256sum }}
    spec:
      serviceAccountName: {{ include "payflow.fullname" . }}
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              {{- include "payflow.selectorLabels" . | nindent 14 }}
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              {{- include "payflow.selectorLabels" . | nindent 14 }}
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: {{ include "payflow.fullname" . }}
            - secretRef:
                name: {{ include "payflow.dbSecretName" . }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          startupProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            periodSeconds: 10
            timeoutSeconds: 2
          readinessProbe:
            httpGet: { path: /ready, port: http }
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep:
                seconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          {{- if .Values.database.sslCaConfigMap }}
          volumeMounts:
            - name: db-ca
              mountPath: /etc/db-ca
              readOnly: true
          {{- end }}
      {{- if .Values.database.sslCaConfigMap }}
      volumes:
        - name: db-ca
          configMap:
            name: {{ .Values.database.sslCaConfigMap }}
      {{- end }}
```

`templates/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "payflow.selectorLabels" . | nindent 4 }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
```

`templates/ingress.yaml`:

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
  annotations:
    {{- with .Values.ingress.clusterIssuer }}
    cert-manager.io/cluster-issuer: {{ . }}
    {{- end }}
    {{- with .Values.ingress.annotations }}
    {{- toYaml . | nindent 4 }}
    {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.clusterIssuer }}
  tls:
    - hosts: [{{ .Values.ingress.host | quote }}]
      secretName: {{ include "payflow.fullname" . }}-tls
  {{- end }}
  rules:
    - host: {{ required "ingress.host is required" .Values.ingress.host | quote }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "payflow.fullname" . }}
                port:
                  name: http
{{- end }}
```

`templates/hpa.yaml`:

```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "payflow.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilization }}
{{- end }}
```

`templates/pdb.yaml`:

```yaml
{{- if .Values.pdb.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ include "payflow.fullname" . }}
  labels:
    {{- include "payflow.labels" . | nindent 4 }}
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      {{- include "payflow.selectorLabels" . | nindent 6 }}
{{- end }}
```

`templates/postgres.yaml` (dev only; the same hardened StatefulSet as Project A, reading credentials from the API's Secret):

```yaml
{{- if .Values.postgres.enabled }}
{{- $name := printf "%s-postgres" (include "payflow.fullname" .) }}
apiVersion: v1
kind: Service
metadata:
  name: {{ $name }}
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: {{ .Release.Name }}
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: {{ .Release.Name }}
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ $name }}
spec:
  serviceName: {{ $name }}
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: postgres
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgres
        app.kubernetes.io/instance: {{ .Release.Name }}
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 70
        runAsGroup: 70
        fsGroup: 70
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: postgres
          image: {{ .Values.postgres.image }}
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: {{ .Values.database.name | quote }}
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef: { name: {{ include "payflow.dbSecretName" . }}, key: DB_USER }
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: {{ include "payflow.dbSecretName" . }}, key: DB_PASSWORD }
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            periodSeconds: 5
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 512Mi }
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
            - name: run
              mountPath: /var/run/postgresql
      volumes:
        - name: run
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: {{ .Values.postgres.storage }}
{{- end }}
```

`templates/NOTES.txt`:

```text
PayFlow API "{{ include "payflow.fullname" . }}" deployed to namespace {{ .Release.Namespace }} ({{ .Values.env }}).
{{- if .Values.ingress.enabled }}
URL: https://{{ .Values.ingress.host }}/api/info
{{- else }}
Try: kubectl -n {{ .Release.Namespace }} port-forward svc/{{ include "payflow.fullname" . }} 8080:{{ .Values.service.port }}
{{- end }}
```

### 5.3 Lint, render, install

```bash
helm lint charts/payflow -f charts/payflow/values-dev.yaml
helm template payflow-dev charts/payflow -f charts/payflow/values-dev.yaml | less
helm template payflow-prod charts/payflow -f charts/payflow/values-prod.yaml > /tmp/prod-rendered.yaml   # check prod output without installing
```

**What you should see:** `1 chart(s) linted, 0 chart(s) failed`. In the prod render, confirm: no `replicas` field in the Deployment, an HPA, a PDB, no Postgres StatefulSet and no Secret (it uses `payments-api-db`).

Install dev:

```bash
kubectl create namespace payflow-dev
kubectl label namespace payflow-dev pod-security.kubernetes.io/enforce=restricted
helm install payflow-dev charts/payflow -n payflow-dev -f charts/payflow/values-dev.yaml --wait --timeout 5m
```

**What you should see:**

```text
NAME: payflow-dev
NAMESPACE: payflow-dev
STATUS: deployed
REVISION: 1
NOTES:
PayFlow API "payflow-dev" deployed to namespace payflow-dev (dev).
URL: https://api-dev.localtest.me/api/info
```

```bash
kubectl get all,ingress,pvc -n payflow-dev
curl --cacert payflow-ca.crt https://api-dev.localtest.me/api/info
```

```text
{"pod":"payflow-dev-7d9b8c6f4-q2w8e","version":"0.1.0","env":"dev"}
```

### 5.4 Upgrade, history, rollback

Make a "new version": edit `server.js` (for example add a field `"greeting":"hello from 0.2.0"` to `/api/info`), then:

```bash
docker build -t payments-api:0.2.0 ./app
kind load docker-image payments-api:0.2.0 --name payflow
helm upgrade payflow-dev charts/payflow -n payflow-dev -f charts/payflow/values-dev.yaml --set image.tag=0.2.0 --wait
curl --cacert payflow-ca.crt https://api-dev.localtest.me/api/info
helm history payflow-dev -n payflow-dev
```

```text
REVISION  UPDATED                   STATUS      CHART          APP VERSION  DESCRIPTION
1         Wed Dec  9 11:02:10 2026  superseded  payflow-0.1.0  0.1.0        Install complete
2         Wed Dec  9 11:09:44 2026  deployed    payflow-0.1.0  0.1.0        Upgrade complete
```

(APP VERSION shows the chart's `appVersion`; the image tag override is in the values: `helm get values payflow-dev -n payflow-dev`.)

Roll back:

```bash
helm rollback payflow-dev 1 -n payflow-dev --wait
helm history payflow-dev -n payflow-dev        # revision 3 = "Rollback to 1"
```

Try a failing upgrade with automatic rollback:

```bash
helm upgrade payflow-dev charts/payflow -n payflow-dev -f charts/payflow/values-dev.yaml \
  --set image.tag=9.9.9 --wait --timeout 90s --atomic
```

**What you should see:** after 90 s, `Error: UPGRADE FAILED: ... timed out waiting for the condition` followed by a rollback; `helm history` shows the failed revision and the rollback. (On Helm 4 use `--rollback-on-failure` if `--atomic` is not accepted.) Your users would never have noticed: maxUnavailable 0 kept the old Pods serving.

Config change → automatic rollout (checksum annotation):

```bash
helm upgrade payflow-dev charts/payflow -n payflow-dev -f charts/payflow/values-dev.yaml --set database.poolSize=8
kubectl get pods -n payflow-dev -w      # API Pods are replaced because the ConfigMap checksum changed
```

### 5.5 Troubleshooting Project D

| Symptom | Cause | Fix |
|---|---|---|
| `error converting YAML to JSON: yaml: line N` | Indentation in a template | `helm template ... --debug`; check `nindent` values |
| `database.password is required` | `required` guard fired | Pass `-f values-dev.yaml` or `--set database.password=...` |
| `Set database.host or enable postgres` | `fail` guard in helpers | Provide `database.host` or `postgres.enabled=true` |
| `cannot re-use a name that is still in use` | Release name already exists | `helm list -A`, use `helm upgrade --install` |
| Upgrade "succeeds" but nothing changes | Only values that are not used by templates changed | Check `helm get manifest` |
| Pods not created after install | Pod Security rejected them | `kubectl describe rs -n payflow-dev` |

---

## 6. Project E: Moving to Amazon EKS (outline)

**Goal:** understand every step to run the same chart on Amazon EKS with production-style AWS integrations. This is an **outline with the key commands**; follow current AWS docs for exact versions and flags.

> **Cost warning:** EKS charges per cluster-hour, plus EC2 nodes, NAT gateways, load balancers, RDS and data transfer. A small lab cluster costs a few US dollars per day. **Delete everything when you finish** (section 6.10). Use a sandbox AWS account, never production.

Target architecture:

```text
 Route 53 (api.payflow-lab.example) --> ALB (ACM cert, created by AWS Load Balancer Controller)
                                          |
                    +---------------------+---------------------- EKS cluster (3 AZs, private subnets)
                    |  payments-api Pods (Deployment + HPA + PDB)   <- image from ECR
                    |      |  Pod Identity -> IAM role (S3 access if needed)
                    |      |  Secret payments-api-db  <- External Secrets Operator <- AWS Secrets Manager
                    |      v
                    |  Amazon RDS for PostgreSQL (private subnets, security group allows only the cluster)
                    +-----------------------------------------------------------------------------------
```

### 6.1 Prerequisites

```bash
aws --version            # AWS CLI v2
eksctl version
aws sts get-caller-identity
export AWS_REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 6.2 Push the image to Amazon ECR

```bash
aws ecr create-repository --repository-name payflow/payments-api \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true

aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

# Build for both architectures (Graviton nodes are arm64)
docker buildx build --platform linux/amd64,linux/arm64 \
  -t $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/payflow/payments-api:0.2.0 --push ./app
```

**Checkpoint:** `aws ecr describe-images --repository-name payflow/payments-api` lists tag `0.2.0` with a scan status.

### 6.3 Create the cluster with eksctl

`eks/cluster.yaml`:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: payflow-lab
  region: us-east-1
  version: "1.34"                     # choose a version in standard support
accessConfig:
  authenticationMode: API
addons:
  - name: vpc-cni
  - name: coredns
  - name: kube-proxy
  - name: eks-pod-identity-agent
  - name: aws-ebs-csi-driver
    useDefaultPodIdentityAssociations: true
managedNodeGroups:
  - name: general
    instanceTypes: ["t4g.large", "m7g.large"]
    minSize: 2
    maxSize: 4
    desiredCapacity: 2
    privateNetworking: true
    volumeEncrypted: true
cloudWatch:
  clusterLogging:
    enableTypes: ["api", "audit", "authenticator"]
```

```bash
eksctl create cluster -f eks/cluster.yaml          # 15-25 minutes
kubectl config current-context                     # should point at payflow-lab
kubectl get nodes -L kubernetes.io/arch,topology.kubernetes.io/zone
```

**Checkpoint:** two `Ready` nodes, `arm64`, in different zones.

(eksctl creates a new VPC with public and private subnets across AZs and tags them for load balancers. Field names such as `useDefaultPodIdentityAssociations` evolve; check `eksctl` docs if a field is rejected.)

### 6.4 Install the AWS Load Balancer Controller (with Pod Identity)

```bash
curl -o iam_policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json

eksctl create podidentityassociation --cluster payflow-lab --namespace kube-system \
  --service-account-name aws-load-balancer-controller \
  --permission-policy-arns arn:aws:iam::$ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy

VPC_ID=$(aws eks describe-cluster --name payflow-lab --query cluster.resourcesVpcConfig.vpcId --output text)
helm repo add eks https://aws.github.io/eks-charts && helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=payflow-lab \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=$AWS_REGION --set vpcId=$VPC_ID

kubectl get deployment aws-load-balancer-controller -n kube-system
```

**Checkpoint:** `READY 2/2`. If Pods log `AccessDenied`, the Pod Identity association or policy is wrong. (With IRSA instead: `eksctl utils associate-iam-oidc-provider` + `eksctl create iamserviceaccount ... --attach-policy-arn ...`.)

Also install **metrics-server** (for the HPA), using the EKS community add-on or the same manifest as Project C (without `--kubelet-insecure-tls`).

### 6.5 Create the database (Amazon RDS)

Outline (Terraform is better for real use):

1. Create a **DB subnet group** from the cluster VPC's **private** subnets.
2. Create a **security group** for RDS that allows TCP 5432 **only** from the EKS node/cluster security group.
3. Create the instance with an AWS-managed master password stored in **Secrets Manager**:

```bash
aws rds create-db-instance --db-instance-identifier payflow-lab \
  --engine postgres --db-instance-class db.t4g.micro --allocated-storage 20 \
  --master-username payflow --manage-master-user-password \
  --db-name payflow --db-subnet-group-name payflow-lab-db \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible --storage-encrypted --backup-retention-period 7
```

4. Note the endpoint and the Secrets Manager ARN (`MasterUserSecret.SecretArn` in `aws rds describe-db-instances`). The secret JSON contains `username` and `password`.
5. RDS for PostgreSQL requires TLS by default on current versions. Put the RDS CA bundle in a ConfigMap; our app verifies the server with it:

```bash
kubectl create namespace payflow
curl -o ca.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
kubectl create configmap rds-ca-bundle -n payflow --from-file=ca.pem
```

(For production, also create a dedicated application user with limited privileges instead of using the master user.)

### 6.6 Sync the database secret with External Secrets Operator

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace

# IAM policy allowing secretsmanager:GetSecretValue and DescribeSecret on the RDS secret ARN only
aws iam create-policy --policy-name payflow-eso-read --policy-document file://eso-policy.json
eksctl create podidentityassociation --cluster payflow-lab --namespace external-secrets \
  --service-account-name external-secrets \
  --permission-policy-arns arn:aws:iam::$ACCOUNT_ID:policy/payflow-eso-read
kubectl rollout restart deployment external-secrets -n external-secrets   # pick up the new identity
```

```yaml
# eks/external-secrets.yaml
apiVersion: external-secrets.io/v1          # older ESO versions: v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1                      # no auth block: the controller's Pod Identity credentials are used
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: payments-api-db
  namespace: payflow
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: payments-api-db                    # the chart's database.existingSecret
  data:
    - secretKey: DB_USER
      remoteRef:
        key: "<RDS master secret ARN or name>"
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: "<RDS master secret ARN or name>"
        property: password
```

```bash
kubectl apply -f eks/external-secrets.yaml
kubectl get externalsecret -n payflow        # STATUS SecretSynced, READY True
```

### 6.7 Deploy the chart with EKS values

`charts/payflow/values-eks.yaml`:

```yaml
env: eks-lab
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payflow/payments-api
  tag: "0.2.0"
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 6
pdb:
  enabled: true
ingress:
  enabled: true
  className: alb
  host: api.payflow-lab.example
  clusterIssuer: ""                          # TLS comes from ACM on the ALB, not cert-manager
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /ready
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/REPLACE_ME
database:
  host: payflow-lab.abcdefghijkl.us-east-1.rds.amazonaws.com
  existingSecret: payments-api-db
  sslCaConfigMap: rds-ca-bundle
postgres:
  enabled: false
```

```bash
helm upgrade --install payflow charts/payflow -n payflow -f charts/payflow/values-eks.yaml --wait --timeout 10m
kubectl get pods,hpa,ingress -n payflow
```

**Checkpoint:** Pods `1/1 READY` (readiness proves the RDS connection, TLS and credentials work); the Ingress `ADDRESS` shows an ALB hostname like `k8s-payflow-payflow-1a2b3c4d5e-123456789.us-east-1.elb.amazonaws.com` after 1–3 minutes.

Without a domain and ACM certificate, remove the certificate/HTTPS annotations and test over HTTP using the ALB hostname with a Host header:

```bash
ALB=$(kubectl get ingress payflow -n payflow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -H "Host: api.payflow-lab.example" http://$ALB/api/info
```

With a domain: request an ACM certificate (DNS validation in Route 53) and create a Route 53 alias record to the ALB, or install **ExternalDNS** to do it automatically.

### 6.8 Give the API its own AWS permissions (optional)

If the API needs S3 (for example to store statements):

```bash
eksctl create podidentityassociation --cluster payflow-lab --namespace payflow \
  --service-account-name payflow \
  --permission-policy-arns arn:aws:iam::$ACCOUNT_ID:policy/payflow-statements-s3
kubectl rollout restart deployment payflow -n payflow
```

The chart's ServiceAccount is named after the release (`payflow`). The AWS SDK inside the Pod picks up credentials automatically; no keys anywhere. (Block IMDS for Pods: managed node groups created by recent eksctl versions use IMDSv2 with a hop limit that prevents Pod access; verify in the launch template.)

### 6.9 The Terraform version (what a real team would do)

Infrastructure for a real environment belongs in code, reviewed in pull requests:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"
  name            = "payflow"
  cidr            = "10.0.0.0/16"
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.0.0/19", "10.0.32.0/19", "10.0.64.0/19"]
  public_subnets  = ["10.0.96.0/22", "10.0.100.0/22", "10.0.104.0/22"]
  enable_nat_gateway = true
  single_nat_gateway = true                         # lab only; one per AZ in production
  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"                               # v21 inputs: name, kubernetes_version (v20 used cluster_name, cluster_version)
  name               = "payflow"
  kubernetes_version = "1.34"
  vpc_id             = module.vpc.vpc_id
  subnet_ids         = module.vpc.private_subnets
  enable_cluster_creator_admin_permissions = true
  addons = {
    vpc-cni                = { before_compute = true }
    coredns                = {}
    kube-proxy             = {}
    eks-pod-identity-agent = { before_compute = true }
    aws-ebs-csi-driver     = {}
  }
  eks_managed_node_groups = {
    general = {
      instance_types = ["m7g.large"]
      ami_type       = "AL2023_ARM_64_STANDARD"
      min_size       = 2
      max_size       = 6
      desired_size   = 3
    }
  }
}
```

Module input names change between major versions, so pin the version and read its documentation. Then add: RDS (`terraform-aws-modules/rds/aws`), IAM roles and Pod Identity associations (`aws_eks_pod_identity_association`), Karpenter (the EKS module has a Karpenter submodule), and install cluster add-ons with the Helm provider or, better, let Argo CD install them from Git (Project F).

### 6.10 Clean up (do not skip)

```bash
helm uninstall payflow -n payflow                  # deletes the Ingress -> the controller deletes the ALB
# wait until the ALB is gone (EC2 console -> Load Balancers), then:
helm uninstall aws-load-balancer-controller -n kube-system
aws rds delete-db-instance --db-instance-identifier payflow-lab --skip-final-snapshot
eksctl delete cluster -f eks/cluster.yaml
aws ecr delete-repository --repository-name payflow/payments-api --force
```

Delete load balancers **before** the cluster: if the controller is gone first, the ALB and its security groups are orphaned and keep costing money (and block VPC deletion).

### 6.11 Troubleshooting Project E

| Symptom | Cause | Fix |
|---|---|---|
| `ImagePullBackOff` with `no match for platform` | Image built only for amd64, nodes are Graviton | `docker buildx --platform linux/amd64,linux/arm64` |
| Ingress has no ADDRESS | LBC not running/permissions, subnets not tagged, wrong `ingressClassName` | `kubectl logs -n kube-system deploy/aws-load-balancer-controller` |
| ALB targets unhealthy | Health check path, readiness failing, security groups | `alb.ingress.kubernetes.io/healthcheck-path: /ready`; check Pod readiness |
| Readiness "database not reachable" | RDS security group, wrong host, TLS, credentials | SG allows 5432 from cluster SG; `DB_SSL_CA_FILE` set; ExternalSecret synced |
| ExternalSecret `SecretSyncedError` | ESO lacks permission or wrong secret name/ARN | `kubectl describe externalsecret`; check the IAM policy and Pod Identity association |
| `error: You must be logged in to the server (Unauthorized)` | Your IAM identity has no access entry | `aws eks create-access-entry` + `associate-access-policy` |

---

## 7. Project F: GitOps with Argo CD

**Goal:** stop running `helm` and `kubectl apply` by hand. Put the chart in a Git repository, let **Argo CD** (running inside the kind cluster) deploy it, watch it correct manual drift, and roll back with `git revert`.

```text
  you: edit values-dev.yaml -> git commit -> git push
                                    |
                                    v
                        GitHub repo: payflow-k8s
                                    ^
                                    |  Argo CD polls (every ~3 min) or you click "Refresh"
                        +-----------+-----------------------------+
                        | kind cluster                            |
                        |  argocd namespace: Argo CD controllers  |
                        |        | renders Helm chart, applies,   |
                        |        | compares, self-heals           |
                        |        v                                |
                        |  payflow-dev namespace: API + Postgres  |
                        +-----------------------------------------+
```

### 7.1 Put the project in Git

Create a GitHub repository named `payflow-k8s` (public is simplest for the lab; private works with credentials, see 7.7). From the `payflow-k8s` folder:

```bash
cat > .gitignore <<'EOF'
node_modules/
*.crt
*.pem
iam_policy.json
EOF
git init
git add .
git commit -m "PayFlow app, manifests and Helm chart"
git branch -M main
git remote add origin https://github.com/<your-user>/payflow-k8s.git
git push -u origin main
```

> Check before pushing: no real passwords or keys. `values-dev.yaml` contains only the lab password `dev-only-password`; real environments use `existingSecret` with External Secrets.

### 7.2 Hand over from Helm to Argo CD

Argo CD will own the dev environment, so remove the Helm release (Argo CD renders the chart itself with `helm template`; it does not create Helm releases):

```bash
helm uninstall payflow-dev -n payflow-dev
kubectl get pvc -n payflow-dev        # the Postgres PVC stays (StatefulSet PVCs are kept), so data survives
```

### 7.3 Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait -n argocd --for=condition=available deployment --all --timeout=300s
kubectl get pods -n argocd
```

**What you should see:** Pods such as `argocd-server`, `argocd-repo-server`, `argocd-application-controller-0`, `argocd-redis`, `argocd-dex-server`, `argocd-applicationset-controller`, `argocd-notifications-controller`, all `Running`.

(`--server-side` is used because Argo CD's CRDs are too large for the client-side apply annotation.)

Open the UI:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Browse to `https://localhost:8443` (accept the self-signed certificate warning), user `admin`, the password printed above. Optional CLI: install `argocd` and run `argocd login localhost:8443 --insecure --username admin`.

### 7.4 Create the Application

`argocd/payflow-dev.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payflow-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io     # deleting the Application deletes its resources
spec:
  project: default
  source:
    repoURL: https://github.com/<your-user>/payflow-k8s.git
    targetRevision: main
    path: charts/payflow
    helm:
      releaseName: payflow-dev                    # keeps resource names identical to Project D
      valueFiles:
        - values-dev.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: payflow-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f argocd/payflow-dev.yaml
kubectl get applications -n argocd -w
```

**What you should see** (after 10–60 seconds):

```text
NAME          SYNC STATUS   HEALTH STATUS
payflow-dev   OutOfSync     Missing
payflow-dev   Synced        Progressing
payflow-dev   Synced        Healthy
```

In the UI, the application tree shows the Deployment, ReplicaSet, Pods, Service, Ingress, ConfigMap, Secret, StatefulSet and PVC, each with a health icon.

```bash
curl --cacert payflow-ca.crt https://api-dev.localtest.me/api/payments     # your earlier data is still there
```

### 7.5 Experiments

**1. Drift and self-heal.** Change the cluster by hand:

```bash
kubectl scale deployment payflow-dev -n payflow-dev --replicas=4
kubectl get deployment payflow-dev -n payflow-dev -w
```

**What you should see:** replicas go to 4 and, within seconds, back to 1. Argo CD detected the difference from Git and reverted it. In the UI the app briefly showed `OutOfSync`. This is how GitOps stops "quick fixes" from silently drifting production.

**2. Deploy by commit.** Edit `charts/payflow/values-dev.yaml`:

```yaml
replicaCount: 2
image:
  tag: "0.2.0"
```

```bash
git commit -am "dev: 2 replicas, image 0.2.0" && git push
```

Argo CD polls Git about every 3 minutes; click **Refresh** in the UI (or `argocd app get payflow-dev --refresh`) to speed it up. **What you should see:** a rolling update to 2 Pods running `0.2.0`; `/api/info` shows the new version. (The image must already be loaded into kind: `kind load docker-image payments-api:0.2.0 --name payflow`.)

**3. Roll back with Git.**

```bash
git revert --no-edit HEAD && git push
```

After a refresh, Argo CD rolls the Deployment back to 1 replica and `0.1.0`. The Git history now records both the change and the rollback, with authors and times: an audit trail for free.

**4. Prune.** Set `ingress.enabled: false` in `values-dev.yaml`, commit and push. The Ingress disappears from the cluster because `prune: true`. Re-enable it afterwards.

**5. Break it on purpose.** Commit `image.tag: "does-not-exist"`. The app becomes `Degraded`/`Progressing` with `ImagePullBackOff` on the new Pod, while the old Pod keeps serving (maxUnavailable 0). Fix with `git revert`.

### 7.6 Going further with Argo CD

- **App of Apps / ApplicationSet:** one root Application that creates `payflow-dev`, `payflow-staging`, `payflow-prod` (and platform add-ons such as cert-manager or ingress controllers) from folders or a list.
- **Environments as folders or branches:** keep one chart, with `values-<env>.yaml` per environment, and promote by PR (dev tag → staging tag → prod tag).
- **CI integration:** the app's CI pipeline builds and pushes the image, then opens a PR changing the tag (or Argo CD Image Updater does it). CI never needs cluster credentials.
- **Sync waves and hooks:** run the database migration Job in a `PreSync` hook.
- **Projects and RBAC:** restrict which repos, clusters and namespaces each team's Applications may use; SSO login.
- **Notifications:** Slack messages on sync failures or degraded health.

### 7.7 Troubleshooting Project F

| Symptom | Cause | Fix |
|---|---|---|
| `ComparisonError: repository not found` / authentication required | Private repo without credentials, wrong URL | Make it public, or add credentials: `argocd repo add https://github.com/<user>/payflow-k8s.git --username <user> --password <token>` |
| App `Synced` but `Degraded` | Resources applied but unhealthy (image pull, readiness) | Click the red resource in the UI or `kubectl describe` it |
| `OutOfSync` forever on one field | A controller or webhook mutates a field (e.g. HPA-managed replicas, defaulted fields) | Use `ignoreDifferences` in the Application for that field |
| Changes not picked up | Polling interval | Refresh in the UI; configure a GitHub webhook for instant sync |
| Resources stuck after deleting the Application | Finalizer waiting for deletion | Wait, or check the application-controller logs |
| `the server could not find the requested resource` for CRDs | Install did not use server-side apply | Re-run the install with `--server-side --force-conflicts` |

### 7.8 Clean up the local lab

```bash
kubectl delete -f argocd/payflow-dev.yaml          # Argo CD deletes the app's resources (finalizer)
kind delete cluster --name payflow
```

---

## 8. Project G: Resume and interview talking points

### 8.1 Be honest and specific

Interviewers can tell when a candidate has really done something: they ask "what went wrong?" and "why did you choose X?". These projects give you real answers. Describe them as what they are: a **hands-on lab / portfolio project**, plus whatever you applied at work. Do not claim production Kubernetes experience you do not have; instead show depth: "I built X, hit Y, fixed it with Z, and here is what I would do differently in production."

### 8.2 Put the project on GitHub

A good repository README:

1. **One-paragraph summary** of what PayFlow is and what the repo demonstrates.
2. **Architecture diagram** (the ASCII diagrams from this file are fine, or draw.io/Excalidraw).
3. **How to run it** (the commands from Projects A–F, shortened).
4. **Design decisions**: why StatefulSet for Postgres in dev but RDS in prod, why liveness does not check the DB, why maxUnavailable 0, why a preStop sleep, why External Secrets, why GitOps.
5. **What I learned / problems I hit** (the troubleshooting tables are full of material).
6. **Screenshots**: `kubectl get hpa -w` during the load test, the Argo CD application tree, Grafana dashboard if you add the stretch goal.

### 8.3 Resume bullet examples

Choose the ones that are true for you, and use numbers where you can.

**Portfolio / lab project:**

- Built a production-style Kubernetes deployment for a Node.js payments API and PostgreSQL (Deployments, StatefulSet with persistent volumes, ConfigMaps, Secrets, liveness/readiness/startup probes, PodDisruptionBudgets) running under the Pod Security "restricted" profile.
- Packaged the service as a Helm chart with dev and prod values (HPA, PDB, Ingress with cert-manager TLS, external database and secrets) and deployed it through GitOps with Argo CD, including drift self-healing and Git-based rollback.
- Load-tested autoscaling with an HPA (2→8 replicas on CPU) using k6 and documented capacity limits and tuning.
- Designed the Amazon EKS target architecture: ECR with immutable tags and scanning, AWS Load Balancer Controller with ALB and ACM, RDS PostgreSQL with Secrets Manager via External Secrets Operator, and EKS Pod Identity for least-privilege AWS access.

**If you apply it at work (adapt honestly):**

- Led the containerization and Kubernetes migration of `<n>` .NET and Node.js services to Amazon EKS, introducing a shared Helm chart with standard probes, resource requests, security context and PDBs.
- Cut deployment-related errors to zero by adding readiness probes, preStop hooks and graceful shutdown handling, enabling zero-downtime rolling updates.
- Introduced GitOps with Argo CD, giving every production change a reviewed pull request and audit trail, and reducing rollback time from `<x>` minutes to under 2 minutes.
- Reduced compute cost by `<y>`% by right-sizing requests from VPA recommendations and moving stateless workloads to Karpenter-managed Spot and Graviton instances.

**Skills line:** Kubernetes (Deployments, StatefulSets, Services, Ingress/Gateway API, NetworkPolicies, RBAC, HPA), Helm, Kustomize, Argo CD, Amazon EKS, ECR, AWS Load Balancer Controller, External Secrets Operator, cert-manager, Prometheus/Grafana, kind.

### 8.4 A 60-second project pitch

> "To learn Kubernetes properly I built a small fintech-style system, PayFlow: a Node.js payments API and PostgreSQL. I started on a local kind cluster with plain manifests: a Deployment with startup, liveness and readiness probes, a StatefulSet for Postgres with a persistent volume, ConfigMaps and Secrets, all running under the restricted Pod Security profile. Then I added an ingress controller with TLS from cert-manager, an HPA that I load-tested from 2 to 8 replicas, and packaged everything as a Helm chart with dev and prod values. Finally I moved delivery to GitOps with Argo CD, so changes go through Git and manual drift is corrected automatically, and I designed the EKS version with ECR, an ALB, RDS, External Secrets and Pod Identity. The most useful lesson was how readiness, liveness and graceful shutdown interact: when I stopped Postgres, the API Pods went unready but did not restart, which is exactly the behavior you want during a database incident."

### 8.5 STAR stories you can tell from these labs

Use the **STAR** format (Situation, Task, Action, Result):

- **Restart storm avoided:** S: I scaled Postgres to zero to simulate an outage. T: make sure the API degrades gracefully. A: separated a cheap `/healthz` liveness check from a DB-aware `/ready` readiness check. R: Pods went unready and stopped receiving traffic but never restarted, and recovered instantly when the DB returned.
- **Hardening broke startup:** S: enforcing the restricted Pod Security profile made Postgres crash. T: run it without root. A: read the logs ("could not create lock file"), mounted an emptyDir for `/var/run/postgresql`, set `PGDATA` to a subdirectory and used `fsGroup`. R: Postgres runs as UID 70 with all capabilities dropped.
- **Bad release contained:** S: I deployed a non-existent image tag. T: protect users. A: the rolling update with maxUnavailable 0 and readiness probes kept old Pods serving; I rolled back with `helm rollback` / `git revert`. R: zero failed requests.
- **Autoscaling limits:** S: the HPA reached its maximum during the load test. T: understand capacity. A: compared latency at different replica counts with k6 and found the CPU-bound endpoint was the limit. R: documented a max replica count and an alert for "HPA at max".

### 8.6 Questions you should be ready for about your project

- Why did you choose a StatefulSet for Postgres, and what would you use in production?
- Why does your liveness probe not check the database?
- How do you avoid dropped requests during deployments?
- How are secrets handled locally versus in AWS?
- What happens if the HPA wants more Pods than the nodes can hold?
- How would you add monitoring and alerting?
- How would you run database migrations?
- What would you change to make this multi-environment and multi-team?

The answers are in files 02–05; practice saying them in your own words.

---

## 9. Stretch goals

Each one adds a real skill and a resume line:

1. **Observability:** install `kube-prometheus-stack`, add `prom-client` metrics to the API, a `ServiceMonitor`, a Grafana dashboard (RED metrics) and an alert for high error rate (file 05, §10).
2. **NetworkPolicies:** default-deny in `payflow-dev`, allow DNS, ingress controller → API, API → Postgres; prove blocked traffic is blocked (file 03, §15). kind's default CNI (kindnet) enforces NetworkPolicies in recent versions; otherwise install Calico or Cilium.
3. **Worker + queue + KEDA:** add a worker Deployment consuming a Redis or RabbitMQ queue and scale it with KEDA, including scale to zero (file 05, §5).
4. **Kustomize version:** express dev/prod with a base and overlays instead of Helm, and compare (file 05, §7).
5. **Argo Rollouts:** replace the Deployment with a Rollout and run a canary with a manual promotion step (file 05, §9).
6. **Policy as code:** install Kyverno and enforce "no latest tag", "requests required" and "images only from an allowed registry" (file 04, §18).
7. **React frontend:** build the React app into an `nginxinc/nginx-unprivileged` image, deploy it as a second Deployment and route `app-dev.localtest.me` to it through the same ingress controller.
8. **.NET version:** rewrite the API in ASP.NET Core with health checks and run both side by side.
9. **Backup and restore:** install Velero with MinIO as the S3 target, back up `payflow-dev`, delete the namespace and restore it (file 05, §13).
10. **Real EKS:** do Project E end to end in a sandbox account, then clean up.

---

## 10. Key takeaways

- **kind** gives you a real multi-node cluster in minutes; remember `kind load docker-image` for local images and `extraPortMappings` for ingress.
- A well-behaved app on Kubernetes listens on `0.0.0.0`, retries its dependencies, exposes cheap liveness and dependency-aware readiness endpoints, handles SIGTERM, and runs as a non-root user with a read-only filesystem.
- **Probes plus rolling update settings** make bad releases harmless: new Pods that never become ready never receive traffic.
- **Ingress + cert-manager** gives HTTPS routing; locally a cert-manager CA issuer replaces Let's Encrypt. The community ingress-nginx is retired, so use a maintained controller or the Gateway API outside the lab.
- **HPA** needs metrics-server and CPU requests; load testing shows where limits really are.
- A **Helm chart** with per-environment values removes copy-paste between environments; checksums trigger rollouts on config changes; `--atomic` and `rollback` make upgrades safe.
- On **EKS**, the same chart runs with an ECR image, an ALB from the AWS Load Balancer Controller, RDS, secrets from Secrets Manager through External Secrets, and Pod Identity, all created as code and deleted when you are done.
- **Argo CD** turns Git into the deployment interface: commits deploy, reverts roll back, and manual drift is corrected automatically.
- Document what you built, what broke and how you fixed it. That story is what interviewers remember.

---

## 11. Interview questions

**1. Walk me through how you deployed your application to Kubernetes.**
I containerized a Node.js API with a non-root, exec-form Dockerfile, ran it as a Deployment with startup, liveness and readiness probes, requests and limits, a rolling update strategy with maxUnavailable 0 and a preStop hook, and exposed it with a ClusterIP Service. PostgreSQL ran as a StatefulSet with a PVC and a headless Service, and configuration came from a ConfigMap and Secrets. Traffic entered through an Ingress with cert-manager TLS. I then packaged it as a Helm chart and deployed it through Argo CD.

**2. Why did you load the image with `kind load` instead of pushing it?**
kind nodes are containers with their own containerd image store, separate from my local Docker images. `kind load docker-image` copies the image into every node, so Pods can start with `imagePullPolicy: IfNotPresent` without a registry. On EKS I pushed to ECR instead.

**3. How did you verify that readiness and liveness were configured correctly?**
I scaled Postgres to zero. The API Pods became 0/1 ready and were removed from the Service's EndpointSlices, but they did not restart, because liveness only checks the process. When Postgres returned, they became ready again without intervention. I also tested a bad image tag to confirm the rollout stalled while old Pods kept serving.

**4. How did you handle secrets in the lab versus on AWS?**
In the local lab I used Kubernetes Secrets with obviously fake values. For AWS, the chart takes an `existingSecret` that the External Secrets Operator creates from the RDS-managed secret in Secrets Manager, using Pod Identity for AWS access. No secret value is in Git, and rotation happens in AWS.

**5. Why does your Helm chart omit `replicas` when autoscaling is enabled?**
If the Deployment manifest sets replicas, every Helm upgrade or GitOps sync resets the count and fights the HPA. Leaving it out lets the HPA own the replica count. Argo CD can also be told to ignore that field.

**6. What does the checksum annotation in your Deployment template do?**
It stores a hash of the rendered ConfigMap and Secret in the Pod template. When configuration changes, the hash changes, so the Pod template changes and Kubernetes performs a rolling update. Without it, Pods using environment variables would keep the old configuration until restarted.

**7. Why did you run PostgreSQL as a StatefulSet locally, and what would you use in production?**
Locally a StatefulSet gives Postgres a stable name, DNS and its own persistent volume, which is enough for development. In production on AWS I would use Amazon RDS or Aurora for automated backups, point-in-time recovery, Multi-AZ failover and patching. If it had to run in-cluster, I would use an operator such as CloudNativePG.

**8. How did you test autoscaling, and what did you learn?**
I installed metrics-server, created an HPA targeting 50% of the CPU request, and generated load with busybox loops and k6 against a CPU-heavy endpoint. The HPA scaled from 2 to its maximum of 8 replicas and back down after the load stopped. I learned that the HPA works relative to requests, that it needs node capacity to be useful, and that hitting maxReplicas is a signal worth alerting on.

**9. What would you change to make this production-ready on EKS?**
Infrastructure as code with Terraform, three AZs, Karpenter or Auto Mode for nodes, RDS Multi-AZ, ALB with ACM and WAF, External Secrets and Pod Identity, NetworkPolicies, Pod Security restricted, Kyverno policies, Prometheus/Grafana or the AWS managed equivalents with alerts, Fluent Bit logs, OpenTelemetry tracing, Velero backups, Argo CD with separate environments promoted by pull request, and canary releases with Argo Rollouts.

**10. How does GitOps change your deployment process?**
Deployments become Git commits that are reviewed in pull requests. Argo CD in the cluster pulls and applies them, so CI no longer needs cluster credentials. Manual changes are detected as drift and reverted, and rollback is a git revert, which also leaves an audit trail of who changed what and when.

**11. What went wrong during the lab, and how did you debug it?**
For example, enforcing the restricted Pod Security profile caused Postgres to fail with "could not create lock file". I read the Pod logs and events, saw it could not write to `/var/run/postgresql` as a non-root user, and fixed it with an emptyDir mount, `fsGroup` and a `PGDATA` subdirectory. Another time a Deployment showed no Pods at all, and `kubectl describe rs` revealed a Pod Security rejection naming the missing securityContext fields.

**12. How would you expose this app if the cluster had no ingress controller?**
For debugging, `kubectl port-forward`. For real users, a LoadBalancer Service (an NLB on EKS through the AWS Load Balancer Controller) works for a single service. For several HTTP services, I would install a maintained ingress controller or a Gateway API implementation, or on EKS use the AWS Load Balancer Controller with an ALB, so all services share one entry point with TLS.

