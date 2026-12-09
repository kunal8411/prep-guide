# 01 Kubernetes Fundamentals and Architecture

> Part of the Kubernetes study path. You already know Docker: images, containers, registries, Docker Compose. This file takes you from "I have containers" to "I understand how Kubernetes thinks and how it is built".

---

## What you will learn

- Why we need a container **orchestrator** at all, and what Docker Compose cannot do for you in production.
- The single most important idea in Kubernetes: **desired state** and **reconciliation loops**.
- Every part of a Kubernetes cluster: API server, etcd, scheduler, controller manager, cloud controller manager, kubelet, kube-proxy, container runtime (containerd), and the plug-in interfaces CRI, CNI and CSI.
- Exactly what happens, step by step, between typing `kubectl apply -f deployment.yaml` and seeing a container running.
- How Kubernetes objects are shaped: `apiVersion`, `kind`, `metadata`, `spec`, `status`.
- Labels, selectors, annotations and namespaces, and why labels are the "glue" of Kubernetes.
- The `kubectl` commands you will use every day, with typical output.
- How `kubeconfig` files and contexts work, so you never deploy to production by accident.
- How to run Kubernetes on your own laptop with kind, minikube, Docker Desktop or k3d.

## Table of contents

1. [The running example used in this guide](#1-the-running-example-used-in-this-guide)
2. [Why orchestration? What Docker Compose cannot do](#2-why-orchestration-what-docker-compose-cannot-do)
3. [What Kubernetes is (and is not)](#3-what-kubernetes-is-and-is-not)
4. [Desired state and reconciliation loops](#4-desired-state-and-reconciliation-loops)
5. [Cluster architecture: the big picture](#5-cluster-architecture-the-big-picture)
6. [The control plane components](#6-the-control-plane-components)
7. [The worker node components](#7-the-worker-node-components)
8. [The plug-in interfaces: CRI, CNI, CSI](#8-the-plug-in-interfaces-cri-cni-csi)
9. [From `kubectl apply` to a running container, step by step](#9-from-kubectl-apply-to-a-running-container-step-by-step)
10. [Kubernetes objects: apiVersion, kind, metadata, spec, status](#10-kubernetes-objects-apiversion-kind-metadata-spec-status)
11. [Labels and selectors](#11-labels-and-selectors)
12. [Annotations](#12-annotations)
13. [Namespaces](#13-namespaces)
14. [kubectl essentials](#14-kubectl-essentials)
15. [kubeconfig, clusters, users and contexts](#15-kubeconfig-clusters-users-and-contexts)
16. [Local clusters: kind, minikube, Docker Desktop, k3d](#16-local-clusters-kind-minikube-docker-desktop-k3d)
17. [Common beginner mistakes](#17-common-beginner-mistakes)
18. [Key takeaways](#18-key-takeaways)
19. [Interview questions](#19-interview-questions)

---

## 1. The running example used in this guide

All the files in this study path use the same imaginary product, so examples connect to each other. It is called **PayFlow**, a small fintech web app (similar to what you build at work):

| Part | Technology | What it does |
|---|---|---|
| `web` | React + TypeScript, built to static files and served by NGINX | The user interface |
| `payments-api` | Node.js (Express) **or** ASP.NET Core (.NET) | REST API, talks to the database |
| `postgres` | PostgreSQL (in real life on AWS this would be Amazon RDS) | Stores accounts and payments |
| `worker` | Node.js or .NET background service | Sends emails, processes queued jobs |

With Docker Compose you would run all four with one `compose.yaml`. In this guide you will learn how Kubernetes runs the same four things, but across many machines, with self-healing, scaling and zero-downtime updates.

---

## 2. Why orchestration? What Docker Compose cannot do

### 2.1 What Compose gives you

Docker Compose is great. With one file you describe several containers, their networks, volumes and environment variables, and `docker compose up` starts them all. For local development it is often all you need.

But Compose was designed for **one machine** (one Docker host). Production systems have needs that one machine cannot meet.

### 2.2 The production problems

Imagine PayFlow is live. Thousands of users pay bills through it. Now think about these questions:

1. **The machine dies.** The EC2 instance running your Compose stack has a hardware fault at 3 a.m. Everything is down until a human builds a new server. Who moves the containers to a healthy machine?
2. **Traffic grows.** On salary day you need 10 copies of `payments-api`, not 2. One machine does not have enough CPU. How do you spread copies across 5 machines and balance traffic between them?
3. **A container hangs.** The process is still "running", so Docker's `restart: always` does not help, but the API returns nothing. Who notices and replaces it?
4. **You release a new version.** You want to replace 10 running copies one by one, so users never see downtime, and automatically roll back if the new version fails its health checks.
5. **Secrets and config.** You want the database password delivered to containers securely, not stored in a `.env` file on a server.
6. **Placement.** The database needs a machine with a fast disk. Two copies of the API should never be on the same machine (so one failure does not kill both).
7. **Many teams.** Five teams deploy to the same set of machines. Each team should only see and change its own things.

Docker Compose has no good answer to most of these. You would have to write your own scripts, monitors and load balancer configuration. That is exactly what an **orchestrator** does for you.

> **Orchestrator** (definition): software that manages many containers across many machines. It decides where each container runs, restarts or moves failed ones, scales them up and down, connects them over the network, and rolls out new versions safely.

Analogy: Docker is a single musician. Compose is a small band playing in one room. An orchestrator is the conductor of a full orchestra, spread over many stages, who replaces any musician who falls ill without stopping the music.

### 2.3 Compose vs Kubernetes at a glance

| Need | Docker Compose | Kubernetes |
|---|---|---|
| Number of machines | One host | Many machines (nodes) acting as one cluster |
| Restart a crashed container | Yes (`restart:` policy) | Yes, and also moves work off failed machines |
| Detect a hung (but running) app | Limited (`healthcheck` marks unhealthy, does not replace) | Liveness probes restart it; readiness probes take it out of traffic |
| Scale | `--scale` on one host, manual | Declarative replicas, automatic scaling on CPU, memory, queue length |
| Load balancing | Basic DNS round robin on one host | Services with stable virtual IPs, cluster-wide |
| Rolling updates and rollback | No real support | Built in (`Deployment`), with history and `rollout undo` |
| Secrets | Files/env, plain | `Secret` objects, encryption at rest, integration with AWS Secrets Manager |
| Access control | Whoever can SSH to the host | Fine-grained RBAC per user and per namespace |
| Self-healing | Restart only | Continuously makes reality match the declared state |
| Ecosystem | Small | Huge: Helm, Argo CD, Prometheus, service meshes, autoscalers |

### 2.4 When you do NOT need Kubernetes

Being honest about this is a strong interview signal. Kubernetes is complex. For a small app, simpler options can be better:

- **AWS App Runner, ECS on Fargate, Azure Container Apps, Google Cloud Run**: you give them a container image, they run it. Less control, much less work.
- **A single VM with Compose**: fine for internal tools and low-traffic apps.

Kubernetes is worth it when you have many services, many teams, need portability between clouds, or need the ecosystem (GitOps, autoscalers, operators). Many fintech companies use it because they have dozens of services and strict security needs.

---

## 3. What Kubernetes is (and is not)

**Kubernetes** (Greek for "helmsman" or "pilot", often written **K8s** because there are 8 letters between K and s) is an open-source container orchestrator. Google created it based on its internal system Borg and gave it to the **Cloud Native Computing Foundation (CNCF)** in 2015. Today every big cloud offers a managed version:

- **Amazon EKS** (Elastic Kubernetes Service), the one you will use on AWS.
- **Azure AKS**, **Google GKE**.

Kubernetes **is**:

- A platform that runs containers on a group of machines called a **cluster**.
- An **API** where you store "records of intent" (what you want), plus a set of programs that work to make that intent true.
- Extensible: you can add your own object types (Custom Resource Definitions) and your own controllers (operators).

Kubernetes **is not**:

- A replacement for Docker images. You still build images with Docker (or BuildKit, Podman, etc.). Kubernetes runs them.
- A CI system. It does not build your code. (GitHub Actions, Azure DevOps Pipelines, etc. do that.)
- A Platform-as-a-Service that hides everything. You still decide about networking, storage, security.

### 3.1 Release cadence and versions

Kubernetes releases a new minor version (1.33, 1.34, 1.35, ...) about **three times per year**. Each minor version is supported upstream for about **14 months**. Managed services like EKS support each version for a "standard support" window (about 14 months on EKS) and then offer paid "extended support". In practice this means **you must upgrade your clusters about once or twice a year**. This is a common interview topic, covered in file 05.

Features move through stages: **alpha** (off by default, may change), **beta** (usually on, mostly stable), **GA / stable** (safe to rely on). When this guide says "GA in 1.33" it means that feature is stable from version 1.33 onward.

---

## 4. Desired state and reconciliation loops

This is the most important idea in the whole guide. If you understand this, everything else becomes logical.

### 4.1 Imperative vs declarative

- **Imperative** means you give commands: "start a container", "stop that one", "start two more". You are responsible for each step and for remembering what is running.
- **Declarative** means you describe the end result: "I want 3 copies of `payments-api:1.4.2` running, each with 256 MiB of memory." You do not say how. The system figures out the steps.

Kubernetes is declarative. You write YAML files that describe the **desired state**. Kubernetes stores them and works, forever, to make the **actual state** (what is really running) match.

### 4.2 The reconciliation loop

A **controller** is a program that runs a loop:

```text
forever:
    desired = read what the user asked for (from the API server)
    actual  = observe what is really happening
    if actual != desired:
        take one action to move actual closer to desired
```

This loop is called a **reconciliation loop** or **control loop**. The word comes from control engineering. A thermostat is the classic example: you set 21 °C (desired). The thermostat measures the room (actual). If the room is too cold, it turns on the heater. It never "finishes"; it keeps checking.

Analogy for Kubernetes: the **control plane is a manager who keeps checking that reality matches the plan**. The plan is written on a whiteboard (etcd). Every few moments the manager walks around the office. "The plan says 3 cashiers. I only see 2, because Sam went home sick. Call in another cashier." The manager does not care why Sam left. It only compares the plan with reality and fixes the difference.

### 4.3 Why this design is so powerful

1. **Self-healing for free.** If a machine dies and takes 2 Pods with it, the controller sees "desired 3, actual 1" and creates 2 new ones elsewhere. Nobody wrote special code for "machine died". It is the same loop.
2. **Idempotent operations.** Applying the same YAML twice does nothing the second time. Nothing changes because desired already equals actual. This makes automation (CI/CD, GitOps) safe.
3. **Level-triggered, not edge-triggered.** Controllers do not depend on catching every single event ("a Pod died at 10:31:05"). They look at the current level ("how many Pods exist now?"). If a controller restarts and misses events, it simply looks again and still does the right thing.
4. **Composable.** Many small controllers each handle one job. The Deployment controller manages ReplicaSets. The ReplicaSet controller manages Pods. The scheduler assigns Pods to nodes. The kubelet runs containers. Each one reconciles its own little piece.

### 4.4 A tiny example

```yaml
# desired state: 3 copies of the API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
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
      containers:
        - name: api
          image: myregistry/payments-api:1.4.2
```

You apply it. Kubernetes creates 3 Pods. Now you delete one Pod by hand:

```bash
kubectl delete pod payments-api-7c9d8f6b5-x2k8p
```

A few seconds later:

```bash
kubectl get pods
```

```text
NAME                           READY   STATUS    RESTARTS   AGE
payments-api-7c9d8f6b5-4mvzq   1/1     Running   0          10m
payments-api-7c9d8f6b5-hj2lt   1/1     Running   0          10m
payments-api-7c9d8f6b5-qq7wd   1/1     Running   0          3s
```

A new Pod (age 3s) appeared. You did not ask for it. The ReplicaSet controller saw 2 instead of 3 and fixed it. That is reconciliation.

> Common mistake: trying to "fix" things by deleting or editing running Pods by hand. If the Pod belongs to a Deployment, the controller will put things back the way the Deployment says. To change the result, change the **desired state** (the Deployment), not the Pods.

---

## 5. Cluster architecture: the big picture

A **cluster** is a set of machines that Kubernetes manages as one system. Each machine is called a **node**. A node can be a physical server, a virtual machine (for example an EC2 instance), or even a Docker container (in local tools like kind).

Nodes have two roles:

- **Control plane nodes** run the "brain": the components that store desired state and make decisions. (Older docs call these "master nodes"; that term is no longer used.)
- **Worker nodes** run your applications (your Pods).

> **Pod** (quick definition, details in file 02): the smallest thing Kubernetes runs. A Pod is a wrapper around one or more containers that share the same network address and can share storage. Most Pods have one main container.

### 5.1 Architecture diagram

```text
                        YOU (kubectl, CI/CD, Argo CD, Helm)
                                     |
                                     | HTTPS (REST + JSON/Protobuf)
                                     v
+--------------------------------------------------------------------------+
|                           CONTROL PLANE                                  |
|                                                                          |
|   +------------------+        +--------------------------------------+   |
|   |                  |<------>|  etcd  (key-value store, the only    |   |
|   |  kube-apiserver  |        |  database; holds all desired and     |   |
|   |  (front door,    |        |  observed state)                     |   |
|   |   the only one   |        +--------------------------------------+   |
|   |   who talks to   |                                                   |
|   |   etcd)          |<------ kube-scheduler (picks a node for new Pods) |
|   |                  |                                                   |
|   |                  |<------ kube-controller-manager (Deployment,       |
|   |                  |        ReplicaSet, Node, Job ... controllers)     |
|   |                  |                                                   |
|   |                  |<------ cloud-controller-manager (talks to AWS:    |
|   +------------------+        load balancers, node lifecycle, routes)    |
+----------^-------------------------------^-------------------------------+
           |  watch / report status        |
           |                               |
+----------+-----------------+   +---------+------------------+
|       WORKER NODE 1        |   |       WORKER NODE 2        |
|                            |   |                            |
|  kubelet  (node agent)     |   |  kubelet                   |
|  kube-proxy (Service rules)|   |  kube-proxy                |
|  containerd (runtime)      |   |  containerd                |
|  CNI plugin (Pod network)  |   |  CNI plugin                |
|                            |   |                            |
|  [Pod: payments-api]       |   |  [Pod: payments-api]       |
|  [Pod: web]                |   |  [Pod: worker]             |
|  [Pod: coredns]            |   |  [Pod: postgres]           |
+----------------------------+   +----------------------------+
```

Key rules to remember:

1. **Everything goes through the API server.** No component talks directly to another component's internals, and only the API server talks to etcd. The scheduler, controllers and kubelets all read and write through the API server.
2. **Components watch, they are not told.** The API server does not "push commands" to the kubelet. Instead, the kubelet **watches** the API server for Pods assigned to its node. This "hub and spoke" design keeps components loosely coupled.
3. **On a managed service (EKS, AKS, GKE) you do not see the control plane.** AWS runs the API server and etcd for you, across several availability zones. You only manage worker nodes (or not even those, with Fargate or EKS Auto Mode).

---

## 6. The control plane components

### 6.1 kube-apiserver: the front door

The **API server** is a REST API over HTTPS. Every action in Kubernetes is an API call:

- `kubectl get pods` is `GET /api/v1/namespaces/default/pods`.
- `kubectl apply` sends a create or patch request.
- The kubelet reports node health with API calls.

When a request arrives, the API server runs it through a pipeline:

```text
request --> Authentication --> Authorization --> Admission control --> Validation --> etcd
            (who are you?)     (are you allowed?) (mutate / validate,     (is the
                                (RBAC)             e.g. add defaults,     schema
                                                   enforce policies)      correct?)
```

- **Authentication**: who are you? Client certificates, bearer tokens, OIDC tokens. On EKS, your AWS IAM identity is turned into a Kubernetes identity.
- **Authorization**: are you allowed to do this verb (get, create, delete...) on this resource? Usually decided by **RBAC** (Role-Based Access Control, file 04).
- **Admission control**: plug-ins that can **mutate** (change) or **validate** (accept/reject) the object before it is saved. Examples: set default resource limits (LimitRange), enforce Pod Security Standards, add a sidecar container (a service mesh does this), reject images from unknown registries (Kyverno, OPA Gatekeeper, ValidatingAdmissionPolicy).
- Then the object is validated against its schema and stored in etcd.

The API server is **stateless**. You can run several copies behind a load balancer for high availability. All state lives in etcd.

It also supports **watch**: a client can say "tell me about every change to Pods" and keep a long-lived connection open. This is how controllers and kubelets learn about changes quickly without polling.

### 6.2 etcd: the cluster's memory

**etcd** (pronounced "et-see-dee") is a distributed, consistent **key-value store**. It stores every Kubernetes object: Deployments, Pods, Secrets, ConfigMaps, node records, everything.

- It uses the **Raft consensus algorithm** so that several etcd members agree on every write. A write succeeds only when a **majority (quorum)** of members accept it.
- That is why etcd clusters have an **odd number** of members: 3 or 5. With 3 members you can lose 1. With 5 you can lose 2. With 4 you can still only lose 1 (majority of 4 is 3), so 4 gives no extra safety over 3.
- If etcd is lost and you have no backup, the cluster forgets everything. Backing up etcd is critical on self-managed clusters. On EKS, AWS manages and backs up etcd for you; you back up your **manifests** (in Git) and **volumes** (Velero, file 05).
- Secrets are stored in etcd. By default they are only base64-encoded, so **encryption at rest** should be enabled (EKS encrypts with AWS KMS). See file 04.

Analogy: etcd is the whiteboard in the manager's office. The manager (API server) is the only person allowed to write on it.

### 6.3 kube-scheduler: the seating planner

When a new Pod is created, it has no node yet (`spec.nodeName` is empty). The **scheduler** watches for such Pods and picks the best node for each one. It works in two phases:

1. **Filtering** (sometimes called predicates): remove nodes that cannot run the Pod. Examples:
   - Not enough free CPU or memory compared to the Pod's **resource requests**.
   - The node has a **taint** the Pod does not **tolerate**.
   - The Pod's **node affinity** or `nodeSelector` does not match the node's labels.
   - The Pod needs a volume that is in a different availability zone.
2. **Scoring** (priorities): rank the remaining nodes. Examples: spread Pods of the same app across nodes and zones, prefer nodes that already have the image, balance resource usage.

It then **binds** the Pod to the winning node by writing `spec.nodeName` through the API server. It does **not** start the container; the kubelet on that node does that.

If no node passes filtering, the Pod stays **Pending**, and `kubectl describe pod` shows an event like `0/3 nodes are available: 3 Insufficient memory`. This is one of the most common problems you will debug (file 05).

Analogy: the scheduler is a restaurant host who seats each new group at a table that is big enough, not reserved, and not next to a group they asked to avoid.

### 6.4 kube-controller-manager: many managers in one process

The **controller manager** is a single binary that runs many built-in controllers, each a reconciliation loop:

| Controller | What it reconciles |
|---|---|
| Deployment controller | Creates/updates ReplicaSets to match a Deployment, performs rolling updates |
| ReplicaSet controller | Creates/deletes Pods to keep the right number |
| StatefulSet, DaemonSet, Job, CronJob controllers | Their own workload types |
| Node controller | Notices nodes that stop reporting, marks them `NotReady`, eventually evicts their Pods |
| EndpointSlice controller | Keeps the list of Pod IPs behind each Service up to date |
| ServiceAccount and token controllers | Create default ServiceAccounts in new namespaces |
| Namespace controller | Deletes everything inside a namespace when the namespace is deleted |
| Garbage collector | Deletes objects whose owner was deleted (e.g. Pods of a deleted ReplicaSet) |

When several copies of the controller manager run (for high availability), only one is active at a time. They use **leader election** (a lock object called a `Lease` in the API) to decide who is active. The scheduler does the same.

### 6.5 cloud-controller-manager: the bridge to AWS

The **cloud controller manager** (CCM) contains controllers that need to talk to a cloud provider's API:

- **Node controller (cloud part)**: when a node stops responding, ask AWS "does this EC2 instance still exist?" If it was terminated, delete the Node object. It also adds labels like the zone (`topology.kubernetes.io/zone=us-east-1a`) and instance type.
- **Route controller**: set up network routes between nodes (in some network setups).
- **Service controller**: when you create a Service of `type: LoadBalancer`, create a real cloud load balancer and point it at your nodes.

Separating cloud code from core Kubernetes means Kubernetes itself stays cloud-neutral. On EKS the CCM is managed by AWS. For advanced load balancer features (ALB for Ingress, NLB with IP targets), you install the **AWS Load Balancer Controller**, which is a separate add-on (file 03).

---

## 7. The worker node components

### 7.1 kubelet: the node agent

The **kubelet** is a program (an agent) that runs on every node. It is the "site supervisor" for that machine.

- It **watches** the API server for Pods whose `spec.nodeName` equals its own node.
- For each one, it asks the **container runtime** to pull images and start containers.
- It mounts volumes (with help from CSI drivers) and sets up networking (through the CNI plugin, via the runtime).
- It runs **probes** (liveness, readiness, startup) and restarts containers that fail liveness checks.
- It reports the Pod's status (Running, which containers are ready, restart counts) and the node's status (Ready, memory pressure, disk pressure) back to the API server.
- It sends regular **heartbeats** (Lease objects) so the control plane knows the node is alive.
- It **evicts** Pods if the node runs out of memory or disk.

Important: the kubelet only manages Pods created through Kubernetes. If you `docker run` something on a node by hand, the kubelet does not know about it.

### 7.2 kube-proxy: the Service plumber

A **Service** (file 03) gives a group of Pods one stable virtual IP and DNS name. The virtual IP does not belong to any real network interface. Something must translate "traffic to the Service IP" into "traffic to one of the Pod IPs". That is **kube-proxy**.

kube-proxy runs on every node (usually as a DaemonSet), watches Services and EndpointSlices, and writes packet-forwarding rules into the Linux kernel:

- **iptables mode**: the classic default. Rules in the kernel's iptables tables.
- **IPVS mode**: uses the kernel's IP Virtual Server load balancer. Better for very large numbers of Services, but now being phased out in favor of nftables.
- **nftables mode**: the modern replacement for iptables (GA in Kubernetes 1.33). Faster rule updates on big clusters.

kube-proxy does **not** sit in the data path as a proxy process (despite the name). The kernel forwards packets directly. Some network plugins, such as **Cilium**, can replace kube-proxy completely using eBPF.

### 7.3 Container runtime: containerd

The **container runtime** is the software that actually pulls images and runs containers. Today the common runtimes are:

- **containerd** (the default on EKS, GKE, AKS, kind, k3s). It came out of Docker; Docker Engine itself uses containerd internally.
- **CRI-O** (used by OpenShift).

You might wonder: "Where is Docker?" Kubernetes used to talk to Docker Engine through an adapter called **dockershim**. Dockershim was **removed in Kubernetes 1.24** (2022). This does **not** mean Docker images stop working. Docker builds standard **OCI images** (Open Container Initiative format), and containerd runs OCI images perfectly. You still build with Docker; the cluster runs with containerd.

> Interview trap: "Kubernetes dropped Docker support, so Docker images don't work anymore?" Answer: wrong. Only the Docker Engine as a runtime on nodes was dropped. Images built by Docker are OCI-compliant and run on containerd or CRI-O.

Under containerd, a low-level runtime called **runc** (or alternatives like gVisor or Kata Containers for stronger isolation) creates the actual Linux processes using **namespaces** (isolation) and **cgroups** (resource limits). Modern nodes use **cgroup v2**; recent Kubernetes versions expect it.

---

## 8. The plug-in interfaces: CRI, CNI, CSI

Kubernetes does not hard-code how to run containers, how to wire networks, or how to attach disks. It defines **standard interfaces** and lets vendors plug in. Think of them as electrical sockets: any appliance with the right plug works.

| Interface | Full name | Who uses it | Examples of plug-ins |
|---|---|---|---|
| **CRI** | Container Runtime Interface | kubelet → runtime (gRPC API) | containerd, CRI-O |
| **CNI** | Container Network Interface | runtime → network plugin (sets up Pod network interfaces and IPs) | Amazon VPC CNI, Calico, Cilium, Flannel, kindnet |
| **CSI** | Container Storage Interface | kubelet and controllers → storage drivers (create, attach, mount volumes) | AWS EBS CSI driver, EFS CSI driver, Secrets Store CSI driver |

### 8.1 CRI

The kubelet speaks gRPC to the runtime: "pull this image", "create a Pod sandbox", "start this container", "give me its logs". Any runtime that implements CRI works with Kubernetes.

### 8.2 CNI

When a Pod is created, the runtime calls the CNI plugin to:

1. Create a network interface inside the Pod's network namespace.
2. Give the Pod an IP address.
3. Make sure the Pod can reach every other Pod in the cluster.

On **EKS** the default is the **Amazon VPC CNI**: every Pod gets a **real IP address from your VPC subnet**. That means Pods are directly reachable inside the VPC, and security groups can apply to Pods. The downside is that you can run out of subnet IPs; plan subnet sizes (or use prefix delegation). Details in file 03.

Without a CNI plugin, nodes stay `NotReady` and Pods cannot start. On kind the default CNI is `kindnet`.

### 8.3 CSI

Storage vendors write CSI drivers so Kubernetes can create and attach their disks. On AWS you install the **EBS CSI driver** (block disks for one node at a time) and optionally the **EFS CSI driver** (shared network file system). Details in file 04.

---

## 9. From `kubectl apply` to a running container, step by step

This is a favorite interview question: "What happens when you run `kubectl apply -f deployment.yaml`?" Here is the full story, using the `payments-api` Deployment with 3 replicas.

```text
 kubectl          API server        etcd     Deployment     ReplicaSet    Scheduler     kubelet (node-2)   containerd + CNI
    |                  |              |      controller     controller        |               |                  |
 1  |--- PATCH/POST -->|              |          |              |             |               |                  |
 2  |                  |--authn/authz/admission/validate        |             |               |                  |
 3  |                  |--- write --->|          |              |             |               |                  |
 4  |<-- 201 Created --|              |          |              |             |               |                  |
 5  |                  |--- watch event: new Deployment ------->|             |               |                  |
 6  |                  |<-- create ReplicaSet ---|              |             |               |                  |
 7  |                  |--- watch event: new ReplicaSet ----------------------->|             |                  |
 8  |                  |<-- create 3 Pods (no node yet) ------------------------|             |                  |
 9  |                  |--- watch event: unscheduled Pods --------------------------------->|                  |
10  |                  |<-- bind Pod to node-2 ----------------------------------------------|                  |
11  |                  |--- watch event: Pod assigned to node-2 ------------------------------------->|         |
12  |                  |                                                                               |-- pull image, create sandbox,
   |                  |                                                                               |   CNI gives IP, start container
13  |                  |<-- status: Running, Ready -----------------------------------------------------|         |
14  |                  |--- EndpointSlice controller adds Pod IP to Service; kube-proxy updates rules |
```

Step by step in words:

1. **kubectl reads your file.** It parses the YAML, finds the cluster address and your credentials in your **kubeconfig** file, and sends an HTTPS request to the API server. With `kubectl apply` (client-side) it sends a create or a patch; with `--server-side` the API server computes the merge itself.
2. **The API server checks the request.** Authentication (who are you?), authorization (RBAC: may you create Deployments in this namespace?), mutating admission (add defaults), validating admission (policies), schema validation.
3. **The object is stored in etcd.** At this moment nothing is running yet. Only the **desired state** exists.
4. **kubectl gets a response** (`deployment.apps/payments-api created`) and exits. kubectl does not wait for Pods unless you ask it to (`kubectl rollout status`).
5. **The Deployment controller** (in the controller manager) is watching Deployments. It sees the new one.
6. It creates a **ReplicaSet** object that has the Pod template and `replicas: 3`.
7. **The ReplicaSet controller** is watching ReplicaSets. It sees one that wants 3 Pods and owns 0.
8. It creates **3 Pod objects** through the API server. These Pods have no node yet. Their status is `Pending`.
9. **The scheduler** is watching for Pods without a node. It sees 3.
10. For each Pod it filters and scores nodes, then **binds** the Pod to a node (writes `spec.nodeName`).
11. **The kubelet** on that node is watching for Pods assigned to it. It sees the new Pod.
12. The kubelet asks **containerd** (via CRI) to create a Pod **sandbox** (a small "pause" container that holds the network namespace). containerd calls the **CNI plugin**, which gives the Pod an IP. The kubelet then has containerd **pull the image** (if not cached) and **start the container(s)**. Volumes are mounted before the containers start (with CSI if needed). Init containers run first, in order.
13. The kubelet runs **probes**. When the readiness probe passes, it reports the Pod as `Ready` to the API server.
14. The **EndpointSlice controller** adds the ready Pod's IP to the EndpointSlices of any matching Service. **kube-proxy** on every node updates kernel rules so Service traffic can reach the new Pod. Now real traffic flows to it.

Key insight for interviews: **no component calls another directly**. Each one watches the API server, does its small job, and writes the result back. The whole system is a chain of independent reconciliation loops.

You can watch this happen:

```bash
kubectl apply -f payments-api.yaml
kubectl get events --sort-by=.metadata.creationTimestamp -n payflow
```

```text
LAST SEEN   TYPE     REASON              OBJECT                               MESSAGE
12s         Normal   ScalingReplicaSet   deployment/payments-api              Scaled up replica set payments-api-7c9d8f6b5 to 3
12s         Normal   SuccessfulCreate    replicaset/payments-api-7c9d8f6b5    Created pod: payments-api-7c9d8f6b5-4mvzq
11s         Normal   Scheduled           pod/payments-api-7c9d8f6b5-4mvzq     Successfully assigned payflow/payments-api-7c9d8f6b5-4mvzq to node-2
10s         Normal   Pulling             pod/payments-api-7c9d8f6b5-4mvzq     Pulling image "myregistry/payments-api:1.4.2"
6s          Normal   Pulled              pod/payments-api-7c9d8f6b5-4mvzq     Successfully pulled image in 3.9s
6s          Normal   Created             pod/payments-api-7c9d8f6b5-4mvzq     Created container: api
6s          Normal   Started             pod/payments-api-7c9d8f6b5-4mvzq     Started container api
```

Each line maps to a step above: the Deployment controller (ScalingReplicaSet), the ReplicaSet controller (SuccessfulCreate), the scheduler (Scheduled), and the kubelet (Pulling, Pulled, Created, Started).

### 9.1 And what happens on delete?

`kubectl delete deployment payments-api`:

1. The API server marks the Deployment for deletion.
2. The **garbage collector** sees the ReplicaSet's **owner reference** points to the deleted Deployment, and deletes the ReplicaSet; then the same for the Pods.
3. For each Pod, the kubelet sends **SIGTERM** to the containers, waits up to the **grace period** (default 30 s), then sends **SIGKILL**. Meanwhile the Pod is removed from Service endpoints. (Graceful shutdown is covered in file 02.)

**Owner references** are fields in `metadata.ownerReferences` that say "this Pod belongs to that ReplicaSet". You can see them with `kubectl get pod <name> -o yaml`.

---

## 10. Kubernetes objects: apiVersion, kind, metadata, spec, status

A **Kubernetes object** is a record stored in the API that represents something in the cluster: a Deployment, a Pod, a Service, a Secret, a Node. Almost every object has the same five top-level fields.

```yaml
apiVersion: apps/v1          # 1. which API group and version defines this type
kind: Deployment             # 2. which type of object
metadata:                    # 3. identity and labels
  name: payments-api
  namespace: payflow
  labels:
    app: payments-api
    team: payments
  annotations:
    owner: "payments-team@payflow.example"
spec:                        # 4. DESIRED state (you write this)
  replicas: 3
  # ...
status:                      # 5. OBSERVED state (Kubernetes writes this)
  replicas: 3
  readyReplicas: 3
  availableReplicas: 3
  conditions:
    - type: Available
      status: "True"
```

### 10.1 apiVersion and API groups

The API is split into **groups**, each with **versions**:

| apiVersion | Group | Example kinds |
|---|---|---|
| `v1` | core (no group name) | Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolumeClaim, ServiceAccount |
| `apps/v1` | apps | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| `batch/v1` | batch | Job, CronJob |
| `networking.k8s.io/v1` | networking | Ingress, NetworkPolicy, IngressClass |
| `rbac.authorization.k8s.io/v1` | rbac | Role, ClusterRole, RoleBinding, ClusterRoleBinding |
| `autoscaling/v2` | autoscaling | HorizontalPodAutoscaler |
| `policy/v1` | policy | PodDisruptionBudget |
| `storage.k8s.io/v1` | storage | StorageClass |
| `gateway.networking.k8s.io/v1` | Gateway API (installed as CRDs) | Gateway, HTTPRoute |

Versions follow the maturity stages: `v1alpha1` → `v1beta1` → `v1`. Old beta versions are removed over time. For example, `extensions/v1beta1` Ingress and `policy/v1beta1` PodDisruptionBudget no longer exist. If you copy an old blog post YAML and get `no matches for kind "Ingress" in version "extensions/v1beta1"`, that is why.

To see what your cluster supports:

```bash
kubectl api-resources          # every kind, its short name, group, and whether it is namespaced
kubectl api-versions           # every group/version
```

```text
NAME                     SHORTNAMES   APIVERSION                        NAMESPACED   KIND
configmaps               cm           v1                                true         ConfigMap
namespaces               ns           v1                                false        Namespace
nodes                    no           v1                                false        Node
pods                     po           v1                                true         Pod
services                 svc          v1                                true         Service
deployments              deploy       apps/v1                           true         Deployment
ingresses                ing          networking.k8s.io/v1              true         Ingress
...
```

### 10.2 metadata

- `name`: unique within its namespace for that kind. Must be a valid DNS-style name: lowercase letters, numbers, `-`, max 253 chars (63 for some kinds like Services and labels).
- `namespace`: which namespace it lives in (for namespaced kinds).
- `uid`: a unique ID set by the system. Two objects with the same name created at different times have different UIDs.
- `labels` and `annotations`: key-value pairs (next sections).
- `resourceVersion`: a version number used for **optimistic concurrency**. If two people update the same object, the second update with an old `resourceVersion` fails with a conflict, instead of silently overwriting. (You saw a similar idea with `RowVersion` in SQL Server.)
- `generation`: increments every time the `spec` changes. Controllers report `status.observedGeneration` to show they have processed the latest spec.
- `ownerReferences`: who owns this object (for garbage collection).
- `finalizers`: a list of "things that must happen before this object can be deleted". For example, a PVC has a finalizer so it is not deleted while a Pod still uses it. An object stuck in `Terminating` often has a finalizer that never got removed.

### 10.3 spec vs status

- **spec** = desired state. You (or your tools) write it.
- **status** = observed state. Controllers and the kubelet write it. You never set it in your YAML.

This split is the reconciliation idea written into the data model: the controller's job is to make `status` match `spec`.

### 10.4 Finding out what fields exist: `kubectl explain`

You do not need to memorize every field. Ask the cluster:

```bash
kubectl explain deployment.spec.strategy
```

```text
GROUP:      apps
KIND:       Deployment
VERSION:    v1

FIELD: strategy <DeploymentStrategy>

DESCRIPTION:
    The deployment strategy to use to replace existing pods with new ones.

FIELDS:
  rollingUpdate	<RollingUpdateDeployment>
    Rolling update config params. Present only if DeploymentStrategyType =
    RollingUpdate.

  type	<string>
    Type of deployment. Can be "Recreate" or "RollingUpdate". Default is
    RollingUpdate.
```

Use `kubectl explain pod.spec.containers --recursive | less` to see the full tree.

### 10.5 Generating YAML instead of writing from scratch

```bash
kubectl create deployment payments-api --image=myregistry/payments-api:1.4.2 \
  --replicas=3 --port=8080 --dry-run=client -o yaml > payments-api.yaml
```

`--dry-run=client -o yaml` prints the object without creating it. This is a fast way to get a correct skeleton, and it is allowed in hands-on exams like the CKA and CKAD.

---

## 11. Labels and selectors

### 11.1 What labels are

A **label** is a key-value pair attached to an object, used to **identify and group** objects:

```yaml
metadata:
  labels:
    app: payments-api
    tier: backend
    environment: production
    version: "1.4.2"
```

Labels are not unique. Many objects can share `app: payments-api`. That is the point: labels let you say "all things that are X".

Recommended standard labels (from the Kubernetes docs) are worth using in real projects:

```yaml
labels:
  app.kubernetes.io/name: payments-api
  app.kubernetes.io/instance: payments-api-prod
  app.kubernetes.io/version: "1.4.2"
  app.kubernetes.io/component: api
  app.kubernetes.io/part-of: payflow
  app.kubernetes.io/managed-by: helm
```

Rules: keys can have an optional prefix (`app.kubernetes.io/`) and a name of up to 63 characters. Values are up to 63 characters, letters, numbers, `-`, `_`, `.`. Quote values that look like numbers or booleans (`"1.4.2"`, `"true"`), because YAML would otherwise turn them into numbers or booleans and the API would reject them.

### 11.2 Selectors: how objects find each other

A **label selector** is a query on labels. This is how loosely coupled objects connect, and it is the "glue" of Kubernetes:

- A **Deployment/ReplicaSet** uses a selector to know which Pods it owns.
- A **Service** uses a selector to know which Pods should receive traffic.
- A **NetworkPolicy** uses selectors to know which Pods a rule applies to.
- A **PodDisruptionBudget** uses a selector to know which Pods to protect.

```text
   Service "payments-api"                    Deployment "payments-api"
   selector: app=payments-api                selector: app=payments-api
            |                                          |
            | matches                                  | owns
            v                                          v
  +-----------------+  +-----------------+  +-----------------+
  | Pod             |  | Pod             |  | Pod             |
  | app=payments-api|  | app=payments-api|  | app=payments-api|
  +-----------------+  +-----------------+  +-----------------+

  +-----------------+
  | Pod  app=web    |   <- not selected by either
  +-----------------+
```

There are two kinds of selectors:

1. **Equality-based**: `app=payments-api`, `tier!=frontend`.
2. **Set-based**: `environment in (staging, production)`, `tier notin (cache)`, `version` (key exists), `!canary` (key does not exist).

In YAML (Deployments, NetworkPolicies, PDBs) you write:

```yaml
selector:
  matchLabels:
    app: payments-api
  matchExpressions:
    - key: environment
      operator: In
      values: ["staging", "production"]
```

Services only support the simple `selector:` map (equality, AND-ed together):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api
spec:
  selector:
    app: payments-api
  ports:
    - port: 80
      targetPort: 8080
```

With kubectl:

```bash
kubectl get pods -l app=payments-api
kubectl get pods -l 'environment in (staging,production),tier=backend'
kubectl get pods --show-labels
kubectl label pod payments-api-7c9d8f6b5-4mvzq debug=true      # add a label
kubectl label pod payments-api-7c9d8f6b5-4mvzq debug-           # remove a label
```

### 11.3 Common label mistakes

1. **Deployment selector does not match the template labels.** The API rejects it: `selector does not match template labels`. The `spec.selector.matchLabels` must be a subset of `spec.template.metadata.labels`.
2. **Changing a Deployment's selector after creation.** `spec.selector` is **immutable** in `apps/v1`. You must delete and re-create the Deployment.
3. **Service selector typo.** The Service is created fine, but it has **no endpoints**, so traffic goes nowhere. Check with `kubectl get endpointslices -l kubernetes.io/service-name=payments-api`. This is a top cause of "service not reachable".
4. **Overlapping selectors.** Two Deployments whose selectors match the same Pods fight over them. Always include a unique label like `app.kubernetes.io/name` and `app.kubernetes.io/instance`.
5. **Putting the version in the Service selector.** Then a rolling update would break traffic. Put `version` on Pods for observability, but select by `app` only (unless you are deliberately doing blue/green switching, file 05).

---

## 12. Annotations

**Annotations** are also key-value pairs in `metadata`, but they are **not used for selecting**. They hold extra information for tools and humans:

```yaml
metadata:
  annotations:
    kubernetes.io/change-cause: "Upgrade to 1.4.2: fix rounding bug in fees"
    prometheus.io/scrape: "true"                     # convention used by some Prometheus setups
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    alb.ingress.kubernetes.io/scheme: internet-facing
    owner: "payments-team@payflow.example"
    runbook: "https://wiki.payflow.example/runbooks/payments-api"
```

| | Labels | Annotations |
|---|---|---|
| Used by selectors | Yes | No |
| Size | Short values (63 chars) | Can be large (up to 256 KB total per object) |
| Purpose | Identify and group | Describe, configure tools, record info |
| Typical users | Services, Deployments, kubectl `-l` | Ingress controllers, Prometheus, Helm, Argo CD, humans |

Many controllers are **configured through annotations**. For example, the AWS Load Balancer Controller reads `alb.ingress.kubernetes.io/*` annotations on an Ingress to decide how to build the ALB. A typo in an annotation is silently ignored, which is a common source of "my setting did nothing".

`kubectl apply` stores the last applied YAML in the annotation `kubectl.kubernetes.io/last-applied-configuration`. It uses it to calculate what to change next time (three-way merge). Server-side apply instead tracks field ownership in `metadata.managedFields`.

---

## 13. Namespaces

### 13.1 What and why

A **namespace** is a way to divide one cluster into virtual sub-clusters. Names must be unique **within** a namespace, not across the cluster. So you can have a `payments-api` Deployment in both the `payflow-dev` and `payflow-staging` namespaces.

Analogy: a cluster is an office building, namespaces are floors. Each team has a floor. Room "101" can exist on every floor. Security badges (RBAC) can allow you onto some floors only, and each floor has a budget (ResourceQuota).

Use namespaces for:

- **Separating teams or apps** (`payflow`, `identity`, `reporting`).
- **Access control**: RBAC Roles and RoleBindings are per namespace.
- **Resource limits**: ResourceQuota and LimitRange are per namespace (file 04).
- **Security level**: Pod Security Admission labels are set per namespace.
- **Network policies**: often written per namespace.

### 13.2 Built-in namespaces

```bash
kubectl get namespaces
```

```text
NAME                 STATUS   AGE
default              Active   3d
kube-node-lease      Active   3d
kube-public          Active   3d
kube-system          Active   3d
```

- `default`: where things go if you do not say a namespace. Avoid using it for real apps.
- `kube-system`: system components (CoreDNS, kube-proxy, CNI, on self-managed clusters the control plane Pods). Do not put your apps here.
- `kube-public`: readable by everyone, rarely used.
- `kube-node-lease`: holds node heartbeat Lease objects.

### 13.3 Working with namespaces

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payflow
  labels:
    pod-security.kubernetes.io/enforce: restricted   # file 04
```

```bash
kubectl create namespace payflow
kubectl get pods -n payflow
kubectl get pods --all-namespaces      # or -A
kubectl config set-context --current --namespace=payflow   # make it your default
```

### 13.4 Namespaced vs cluster-scoped objects

Not everything lives in a namespace:

| Namespaced | Cluster-scoped |
|---|---|
| Pod, Deployment, Service, ConfigMap, Secret, PVC, Role, RoleBinding, Ingress, NetworkPolicy, ServiceAccount | Node, Namespace, PersistentVolume, StorageClass, ClusterRole, ClusterRoleBinding, IngressClass, CustomResourceDefinition |

`kubectl api-resources --namespaced=false` lists the cluster-scoped kinds.

### 13.5 What namespaces do NOT do

- They do **not** isolate the network by default. A Pod in `payflow` can call a Pod in `reporting` unless you add **NetworkPolicies**.
- They do **not** isolate nodes. Pods from different namespaces share the same nodes unless you use taints, affinity, or separate node pools.
- They are a **soft** multi-tenancy boundary. For hostile tenants (different customers running untrusted code), use separate clusters.

### 13.6 DNS across namespaces

A Service named `postgres` in namespace `payflow` is reachable as:

- `postgres` from Pods in the same namespace,
- `postgres.payflow` from other namespaces,
- `postgres.payflow.svc.cluster.local` (full name) from anywhere in the cluster.

(Details in file 03.)

---

## 14. kubectl essentials

**kubectl** (pronounced "kube-control", "kube-cuttle" or "kube-C-T-L", all accepted) is the command-line client for the Kubernetes API. Everything it does, you could do with HTTP calls; kubectl just makes it easy.

General shape:

```text
kubectl <verb> <resource-type> [name] [flags]
kubectl get    pods            payments-api-xyz  -n payflow -o wide
```

### 14.1 Install and set up helpful shortcuts

```bash
# Windows (winget), macOS (brew), Linux (package manager or download)
winget install -e --id Kubernetes.kubectl
brew install kubectl

kubectl version --client
```

Keep kubectl within **one minor version** of your cluster (for example, a 1.35 client works with 1.34, 1.35 and 1.36 servers).

Useful extras:

```bash
# Bash/Zsh alias and autocompletion
alias k=kubectl
source <(kubectl completion bash)        # or zsh
complete -o default -F __start_kubectl k
```

```powershell
# PowerShell
Set-Alias -Name k -Value kubectl
kubectl completion powershell | Out-String | Invoke-Expression
```

Popular helper tools: **k9s** (terminal UI), **kubectx/kubens** (switch context/namespace fast), **stern** (tail logs from many Pods), **Lens/Headlamp** (desktop UI), **krew** (kubectl plugin manager).

### 14.2 `kubectl get`: list things

```bash
kubectl get pods -n payflow
```

```text
NAME                           READY   STATUS             RESTARTS      AGE
payments-api-7c9d8f6b5-4mvzq   1/1     Running            0             2d
payments-api-7c9d8f6b5-hj2lt   1/1     Running            0             2d
worker-5d8f9c7b4-k2m9x         0/1     CrashLoopBackOff   12 (3m ago)   40m
postgres-0                     1/1     Running            0             5d
```

How to read it:

- `READY 1/1`: ready containers / total containers in the Pod.
- `STATUS`: a summary (Pending, ContainerCreating, Running, Completed, Error, CrashLoopBackOff, ImagePullBackOff, Terminating, OOMKilled shown on restart...).
- `RESTARTS`: how many times containers restarted. A rising number is a red flag.

Common variations:

```bash
kubectl get pods -o wide                    # adds Pod IP and node name
kubectl get pods -w                         # watch for changes live
kubectl get deploy,svc,pods -n payflow      # several types at once
kubectl get all -n payflow                  # common types (not truly "all": no ConfigMaps, Secrets, Ingress...)
kubectl get pod payments-api-7c9d8f6b5-4mvzq -o yaml    # full object including status
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP
kubectl get pods --sort-by=.status.startTime
kubectl get pods --field-selector=status.phase=Pending -A
kubectl get nodes -L topology.kubernetes.io/zone   # show a label as a column
```

### 14.3 `kubectl describe`: the human-friendly detail view

`describe` combines the object, related information and, most importantly, **Events** at the bottom. When something is wrong, `describe` is usually your first command.

```bash
kubectl describe pod worker-5d8f9c7b4-k2m9x -n payflow
```

```text
Name:             worker-5d8f9c7b4-k2m9x
Namespace:        payflow
Node:             node-1/10.0.12.34
Status:           Running
IP:               10.0.12.88
Controlled By:    ReplicaSet/worker-5d8f9c7b4
Containers:
  worker:
    Image:          myregistry/worker:2.0.0
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  12
    Limits:
      memory:  256Mi
    Requests:
      cpu:     100m
      memory:  128Mi
    Environment:
      QUEUE_URL:  <set to the key 'QUEUE_URL' of config map 'worker-config'>
Events:
  Type     Reason   Age                  From     Message
  ----     ------   ----                 ----     -------
  Warning  BackOff  2m (x150 over 40m)   kubelet  Back-off restarting failed container worker in pod worker-5d8f9c7b4-k2m9x
```

Here `Exit Code: 1` means the app itself exited with an error. Next step: read the logs.

### 14.4 `kubectl logs`: read container output

Kubernetes captures what containers write to **stdout and stderr** (just like `docker logs`). So your apps should log to the console, not to files.

```bash
kubectl logs worker-5d8f9c7b4-k2m9x -n payflow
kubectl logs worker-5d8f9c7b4-k2m9x --previous          # logs of the LAST crashed run (very important for CrashLoopBackOff)
kubectl logs -f deploy/payments-api                     # follow; picks one Pod of the Deployment
kubectl logs -l app=payments-api --all-containers --prefix --since=10m   # all Pods with that label
kubectl logs payments-api-7c9d8f6b5-4mvzq -c api        # a specific container in a multi-container Pod
kubectl logs payments-api-7c9d8f6b5-4mvzq --tail=100 --timestamps
```

```text
2026-12-09T10:31:02.114Z Error: connect ECONNREFUSED 10.96.45.12:5432
    at TCPConnectWrap.afterConnect [as oncomplete] (node:net:1555:16)
```

Logs are kept on the node only while the Pod exists (and are rotated). For history you need a log pipeline (Fluent Bit to CloudWatch, Loki, OpenSearch; file 05).

### 14.5 `kubectl exec`: run a command inside a container

Like `docker exec`:

```bash
kubectl exec -it payments-api-7c9d8f6b5-4mvzq -n payflow -- sh
kubectl exec payments-api-7c9d8f6b5-4mvzq -- env | grep DB_
kubectl exec -it postgres-0 -- psql -U payflow -d payflow -c 'select count(*) from payments;'
kubectl exec -it deploy/payments-api -- wget -qO- http://localhost:8080/healthz
```

The `--` separates kubectl flags from the command to run.

If the image is minimal (distroless, no shell), use an **ephemeral debug container** instead:

```bash
kubectl debug -it payments-api-7c9d8f6b5-4mvzq --image=busybox:1.36 --target=api
kubectl debug node/node-1 -it --image=ubuntu        # a debugging Pod on a node, host filesystem under /host
```

### 14.6 `kubectl apply`, `create`, `edit`, `patch`, `delete`

```bash
kubectl apply -f payments-api.yaml                # create or update (declarative)
kubectl apply -f k8s/                             # a whole folder
kubectl apply -k overlays/prod                    # Kustomize (file 05)
kubectl diff -f payments-api.yaml                 # show what would change, before applying
kubectl apply -f payments-api.yaml --server-side  # server-side apply (field ownership tracked by the API server)

kubectl create -f payments-api.yaml               # create only; fails if it exists (imperative)
kubectl edit deploy payments-api                  # opens the live object in an editor (avoid in prod; changes drift from Git)
kubectl patch deploy payments-api -p '{"spec":{"replicas":5}}'
kubectl scale deploy payments-api --replicas=5
kubectl set image deploy/payments-api api=myregistry/payments-api:1.4.3

kubectl delete -f payments-api.yaml
kubectl delete pod payments-api-7c9d8f6b5-4mvzq
kubectl delete pods -l app=payments-api
```

Rule of thumb for production: **YAML in Git + `kubectl apply` (or GitOps)**. Avoid `edit`, `scale` and `set image` on production except in emergencies, because the live cluster will then differ from Git (called **drift**), and the next deploy will silently undo your change.

### 14.7 `kubectl port-forward`: reach a Pod or Service from your laptop

```bash
kubectl port-forward svc/payments-api 8080:80 -n payflow
```

```text
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

Now `http://localhost:8080` on your laptop reaches the Service's port 80 (which goes to a Pod's port 8080). This is perfect for debugging, or for connecting a local database tool to an in-cluster Postgres:

```bash
kubectl port-forward pod/postgres-0 5432:5432
```

Port-forward is a debugging tool. It tunnels through the API server, picks **one** Pod, and stops when you press Ctrl+C. It is not a way to expose apps to users (use Services and Ingress, file 03).

### 14.8 Other daily commands

```bash
kubectl explain pod.spec.containers.resources        # field documentation
kubectl rollout status deploy/payments-api           # wait for a rollout (file 02)
kubectl rollout undo deploy/payments-api             # roll back
kubectl top pods -n payflow                          # CPU/memory usage (needs metrics-server)
kubectl top nodes
kubectl get events -n payflow --sort-by=.lastTimestamp
kubectl events -n payflow --for pod/worker-5d8f9c7b4-k2m9x   # newer events command
kubectl cp payflow/postgres-0:/tmp/dump.sql ./dump.sql   # copy files (needs tar in the image)
kubectl auth can-i create deployments -n payflow     # check your permissions
kubectl auth can-i --list -n payflow
kubectl cluster-info
kubectl get --raw /readyz?verbose                    # API server health
```

### 14.9 Output formats cheat sheet

| Flag | Use |
|---|---|
| `-o wide` | More columns (IP, node) |
| `-o yaml` / `-o json` | Full object |
| `-o name` | Just `pod/name`, good for scripts |
| `-o jsonpath='{...}'` | Extract fields |
| `-o custom-columns=...` | Your own table |
| `--show-labels` | Show labels |
| `-w` | Watch |

---

## 15. kubeconfig, clusters, users and contexts

### 15.1 What kubeconfig is

kubectl needs to know: **which cluster** (API server URL and its CA certificate), **who you are** (credentials), and **which namespace** to use by default. This is stored in a **kubeconfig** file, by default `~/.kube/config` (on Windows `%USERPROFILE%\.kube\config`).

A kubeconfig has three lists and a pointer:

```yaml
apiVersion: v1
kind: Config
clusters:                              # WHERE: API server addresses
  - name: kind-payflow
    cluster:
      server: https://127.0.0.1:52301
      certificate-authority-data: LS0tLS1CRUdJTi...
  - name: arn:aws:eks:us-east-1:123456789012:cluster/payflow-prod
    cluster:
      server: https://ABCD1234.gr7.us-east-1.eks.amazonaws.com
      certificate-authority-data: LS0tLS1CRUdJTi...
users:                                 # WHO: credentials
  - name: kind-payflow
    user:
      client-certificate-data: LS0tLS1CRUdJTi...
      client-key-data: LS0tLS1CRUdJTi...
  - name: arn:aws:eks:us-east-1:123456789012:cluster/payflow-prod
    user:
      exec:                            # run a command to get a short-lived token
        apiVersion: client.authentication.k8s.io/v1beta1
        command: aws
        args: ["eks", "get-token", "--cluster-name", "payflow-prod", "--region", "us-east-1"]
contexts:                              # a CONTEXT = cluster + user + default namespace
  - name: kind-payflow
    context:
      cluster: kind-payflow
      user: kind-payflow
      namespace: payflow
  - name: payflow-prod
    context:
      cluster: arn:aws:eks:us-east-1:123456789012:cluster/payflow-prod
      user: arn:aws:eks:us-east-1:123456789012:cluster/payflow-prod
      namespace: payflow
current-context: kind-payflow          # the one kubectl uses right now
```

A **context** is a saved combination of cluster + user + namespace. Switching context changes where your commands go.

On EKS, `aws eks update-kubeconfig --name payflow-prod --region us-east-1` adds an entry like the above. The `exec` section runs `aws eks get-token` each time, so kubectl uses your current AWS identity (from `aws sso login`, a profile, or environment variables). Your IAM identity must also be granted access inside the cluster (EKS **access entries**, file 04 and 05).

### 15.2 Commands

```bash
kubectl config get-contexts
```

```text
CURRENT   NAME            CLUSTER                                               AUTHINFO          NAMESPACE
*         kind-payflow    kind-payflow                                          kind-payflow      payflow
          payflow-prod    arn:aws:eks:us-east-1:123456789012:cluster/payflow-prod   arn:aws:...   payflow
```

```bash
kubectl config current-context
kubectl config use-context payflow-prod
kubectl config set-context --current --namespace=payflow
kubectl --context payflow-prod get pods          # one-off, without switching
kubectl config view --minify                      # show only the current context's settings
```

### 15.3 Several kubeconfig files

The `KUBECONFIG` environment variable can list several files. kubectl merges them:

```bash
export KUBECONFIG=~/.kube/config:~/.kube/eks-prod.yaml      # Linux/macOS (colon)
```

```powershell
$env:KUBECONFIG = "$HOME\.kube\config;$HOME\.kube\eks-prod.yaml"   # Windows (semicolon)
```

### 15.4 Safety habits (very important in fintech)

1. **Show your context in your prompt** (kube-ps1, Starship, or oh-my-posh) so you always see `prod` before you hit Enter.
2. **Keep production in a separate kubeconfig file** and only load it when needed.
3. **Use read-only credentials by default** for prod; switch to a privileged role only for changes.
4. **Prefer GitOps** (file 05) so humans rarely run `kubectl apply` on prod at all.
5. Never commit kubeconfig files to Git. They contain credentials.

---

## 16. Local clusters: kind, minikube, Docker Desktop, k3d

You need a cluster to practice. You do not need AWS for that. All of these run a real Kubernetes on your laptop. They need Docker (or a VM driver) installed.

### 16.1 Comparison

| Tool | How it runs | Best for | Notes |
|---|---|---|---|
| **kind** (Kubernetes IN Docker) | Each node is a Docker container | CI pipelines, multi-node testing, the projects in file 07 | Very fast, upstream Kubernetes, config file for multi-node and port mappings. Used by Kubernetes' own tests. |
| **minikube** | Docker container or a VM | Beginners, built-in add-ons (`minikube addons enable ingress`, metrics-server, dashboard) | `minikube service` and `minikube tunnel` help with access. |
| **Docker Desktop Kubernetes** | Built into Docker Desktop (choose kubeadm single node or kind-based multi-node in recent versions) | Easiest if you already use Docker Desktop on Windows/macOS | One checkbox in Settings. Images you build locally are visible to the cluster in the kubeadm mode. |
| **k3d** | Runs **k3s** (a lightweight Kubernetes distribution by Rancher/SUSE) in Docker | Fast and light, includes Traefik ingress and a local-path storage provisioner | k3s is a certified Kubernetes distribution, but some defaults differ. |

Other options you may hear about: **Rancher Desktop**, **Podman Desktop**, **MicroK8s**, **k0s**, **Talos**.

### 16.2 kind quick start

```bash
# Install (Windows example; see kind docs for others)
winget install -e --id Kubernetes.kind

# Single-node cluster
kind create cluster --name payflow
```

```text
Creating cluster "payflow" ...
 ✓ Ensuring node image (kindest/node:v1.3x.x)
 ✓ Preparing nodes
 ✓ Writing configuration
 ✓ Starting control-plane
 ✓ Installing CNI
 ✓ Installing StorageClass
Set kubectl context to "kind-payflow"
```

A multi-node cluster with a config file:

```yaml
# kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:          # lets an ingress controller receive traffic on localhost:80/443
      - containerPort: 80
        hostPort: 80
      - containerPort: 443
        hostPort: 443
  - role: worker
  - role: worker
```

```bash
kind create cluster --name payflow --config kind-config.yaml
kubectl get nodes
```

```text
NAME                    STATUS   ROLES           AGE   VERSION
payflow-control-plane   Ready    control-plane   60s   v1.3x.x
payflow-worker          Ready    <none>          40s   v1.3x.x
payflow-worker2         Ready    <none>          40s   v1.3x.x
```

**Important kind detail:** kind nodes are containers with their own containerd, so they **cannot see images in your local Docker image list**. Either push to a registry, or load the image into the cluster:

```bash
docker build -t payments-api:dev .
kind load docker-image payments-api:dev --name payflow
```

Then use `image: payments-api:dev` with `imagePullPolicy: IfNotPresent` (the default for tags other than `latest`). If you use the tag `latest`, the default policy is `Always` and the kubelet will try to pull from Docker Hub and fail with `ErrImagePull`.

```bash
kind get clusters
kind delete cluster --name payflow
```

### 16.3 minikube quick start

```bash
minikube start --driver=docker --cpus=4 --memory=8g
minikube addons enable ingress
minikube addons enable metrics-server
minikube image load payments-api:dev
minikube dashboard
minikube service payments-api -n payflow --url
minikube stop
minikube delete
```

### 16.4 k3d quick start

```bash
k3d cluster create payflow --agents 2 -p "8080:80@loadbalancer"
k3d image import payments-api:dev -c payflow
```

### 16.5 Which one should you use?

- Following this guide: **kind** (file 07 uses it).
- You want minimum setup: **Docker Desktop**.
- You want add-ons with one command: **minikube**.
- Your laptop is low on memory: **k3d**.

Local clusters do not have a cloud load balancer, so `type: LoadBalancer` Services stay `<pending>` unless you use a helper (`minikube tunnel`, `cloud-provider-kind`, MetalLB, or k3d's built-in load balancer). Use port-forward or an ingress controller with host port mappings instead.

---

## 17. Common beginner mistakes

1. **Thinking in containers instead of desired state.** You do not "start a container" in Kubernetes. You declare a Deployment and let controllers create Pods.
2. **Running bare Pods for real apps.** A Pod created directly is not recreated if its node dies. Always use a controller (Deployment, StatefulSet, Job...).
3. **Editing live objects and forgetting Git.** The next `apply` from Git undoes your change. Keep Git as the source of truth.
4. **Working in the wrong context.** Always check `kubectl config current-context` before destructive commands.
5. **Forgetting `-n`.** "My Pods disappeared!" No, you are looking in `default`. Set a default namespace for your context.
6. **Using `:latest` tags.** You cannot tell which version is running, rollbacks are impossible, and `imagePullPolicy` becomes `Always`. Use immutable version tags or digests.
7. **YAML indentation errors.** YAML uses spaces only, never tabs. Use an editor with the Kubernetes YAML extension (VS Code "Kubernetes" or "YAML" by Red Hat) to validate against the schema.
8. **Unquoted numbers and booleans in labels, annotations, env values.** `value: 8080` in an env var fails; use `value: "8080"`.
9. **Expecting `kubectl get all` to show everything.** It skips ConfigMaps, Secrets, Ingresses, PVCs, CRDs and more.
10. **Ignoring Events.** `kubectl describe` and `kubectl get events` explain most failures. Read them first.
11. **Copying old manifests** with removed API versions (`extensions/v1beta1`, `policy/v1beta1` PodSecurityPolicy). Check `kubectl api-resources`.
12. **Building an image locally and expecting kind to see it.** Use `kind load docker-image`.

---

## 18. Key takeaways

- Docker runs containers on one machine. **Kubernetes orchestrates** containers across many machines: placement, self-healing, scaling, rolling updates, service discovery, secrets and access control.
- Kubernetes is **declarative**. You store the **desired state** in the API; **controllers** run **reconciliation loops** that continuously drive the actual state toward it. Like a manager who keeps checking reality against the plan.
- The **control plane** = **kube-apiserver** (the only front door, the only one talking to etcd), **etcd** (consistent key-value store, odd number of members, back it up), **kube-scheduler** (filter then score, binds Pods to nodes), **kube-controller-manager** (built-in controllers), **cloud-controller-manager** (talks to AWS).
- Every **node** runs the **kubelet** (starts Pods assigned to it, runs probes, reports status), **kube-proxy** (programs Service routing rules in the kernel), and a **container runtime** (containerd). **CRI**, **CNI**, **CSI** are plug-in standards for runtime, network and storage.
- Docker images still work; only dockershim (Docker Engine as a node runtime) was removed in 1.24.
- `kubectl apply` only writes desired state to etcd. Then a chain of watchers (Deployment controller → ReplicaSet controller → scheduler → kubelet → runtime/CNI → EndpointSlice controller → kube-proxy) makes it real.
- Objects have `apiVersion`, `kind`, `metadata`, `spec` (desired) and `status` (observed).
- **Labels + selectors** connect objects (Deployments to Pods, Services to Pods). **Annotations** carry non-identifying data, often configuration for tools.
- **Namespaces** divide a cluster for names, RBAC, quotas and policies, but are not network or security isolation on their own.
- Learn `get`, `describe`, `logs --previous`, `exec`, `apply`, `diff`, `delete`, `port-forward`, `explain`, `config use-context`. Always know your current context.
- Practice locally with **kind**, **minikube**, **Docker Desktop** or **k3d**.

---

## 19. Interview questions

**1. What problem does Kubernetes solve that Docker Compose does not?**
Compose runs containers on a single host and has no real answer for host failure, multi-machine scaling, rolling updates with rollback, or fine-grained access control. Kubernetes manages containers across a cluster of machines: it schedules them onto nodes, restarts or reschedules them when they or their node fail, scales them, provides stable service discovery and load balancing, and rolls out new versions safely.

**2. Explain desired state and reconciliation.**
You declare the desired state (for example, 3 replicas of an image) and Kubernetes stores it in etcd. Controllers run continuous loops that compare desired state with observed state and act to close the gap. This gives self-healing (a lost Pod is recreated), idempotency (applying the same YAML twice changes nothing) and resilience to missed events, because controllers are level-triggered: they react to the current state, not to individual events.

**3. Name the control plane components and what each does.**
kube-apiserver is the REST front door that authenticates, authorizes, admits and stores objects; it is the only component that talks to etcd. etcd is the consistent key-value store that holds all cluster state. kube-scheduler assigns unscheduled Pods to nodes. kube-controller-manager runs the built-in controllers (Deployment, ReplicaSet, Node, Job, EndpointSlice and others). cloud-controller-manager integrates with the cloud provider for load balancers, node lifecycle and routes.

**4. What runs on a worker node?**
The kubelet, which watches for Pods assigned to its node, asks the container runtime to run them, mounts volumes, runs probes and reports status. kube-proxy, which programs iptables, IPVS or nftables rules so Service virtual IPs route to Pod IPs. A CRI container runtime such as containerd. And a CNI plugin that gives Pods their network interfaces and IPs.

**5. Walk me through what happens when you run `kubectl apply -f deployment.yaml`.**
kubectl sends the object to the API server, which authenticates, authorizes, runs admission and validation, then stores it in etcd. The Deployment controller sees it and creates a ReplicaSet; the ReplicaSet controller creates Pod objects; the scheduler binds each Pod to a node; the kubelet on that node has containerd create a sandbox, the CNI plugin assigns an IP, the image is pulled and containers start. When readiness passes, the EndpointSlice controller adds the Pod to matching Services and kube-proxy updates routing rules.

**6. Why does etcd use an odd number of members?**
etcd uses Raft consensus and needs a majority (quorum) to accept writes. Three members tolerate one failure, five tolerate two. Four members still only tolerate one failure because the majority of four is three, so an even number adds cost without adding fault tolerance.

**7. What happens if etcd is lost?**
The cluster loses all its state: every Deployment, Service, Secret and so on. Running containers may keep running for a while, but nothing can be managed or healed. That is why etcd must be backed up (snapshots) on self-managed clusters. On EKS, AWS runs and protects etcd, and you keep your manifests in Git and back up volumes with tools like Velero.

**8. How does the scheduler pick a node?**
It filters out nodes that cannot run the Pod (insufficient requested CPU or memory, taints not tolerated, node selector or affinity mismatch, volume zone conflicts), then scores the remaining nodes (spreading, resource balance, image locality, preferred affinities) and binds the Pod to the highest-scoring node. If no node passes filtering, the Pod stays Pending with an event explaining why.

**9. Kubernetes removed Docker support. Do Docker images still work?**
Yes. Kubernetes 1.24 removed dockershim, the adapter that let the kubelet use Docker Engine as its runtime. Images built with Docker are standard OCI images and run on containerd or CRI-O without change. You keep building with Docker; nodes run containerd.

**10. What are CRI, CNI and CSI?**
They are plug-in interfaces. CRI (Container Runtime Interface) is how the kubelet talks to the runtime, such as containerd. CNI (Container Network Interface) is how Pods get network interfaces and IPs, with plugins like the Amazon VPC CNI, Calico or Cilium. CSI (Container Storage Interface) is how storage systems like Amazon EBS provision and attach volumes.

**11. What is the difference between spec and status?**
spec is the desired state written by the user or a tool. status is the observed state written by controllers and the kubelet. Controllers work to make status match spec, and you never set status in your manifests.

**12. What are labels and selectors used for?**
Labels are key-value pairs that identify objects. Selectors query them, which is how loosely coupled objects connect: a Service sends traffic to Pods that match its selector, a Deployment owns Pods matching its selector, and NetworkPolicies and PodDisruptionBudgets target Pods by selector. A mismatched selector is a common reason a Service has no endpoints.

**13. Labels vs annotations?**
Labels are short, identifying and can be selected on. Annotations are non-identifying metadata that cannot be used in selectors, can be larger, and are typically read by tools: for example, ingress controller settings, change-cause notes or ownership information.

**14. What is a namespace, and is it a security boundary?**
A namespace is a logical partition of a cluster for names, RBAC, resource quotas, limit ranges and Pod Security Admission levels. It is only a soft boundary: Pods in different namespaces can talk to each other unless NetworkPolicies block it, and they share nodes and the kernel. For untrusted tenants, use separate clusters or strong node isolation.

**15. Which objects are cluster-scoped?**
Nodes, Namespaces, PersistentVolumes, StorageClasses, ClusterRoles, ClusterRoleBindings, IngressClasses and CustomResourceDefinitions, among others. `kubectl api-resources --namespaced=false` lists them.

**16. What is a kubeconfig context?**
A context is a named combination of a cluster, a user (credentials) and a default namespace stored in a kubeconfig file. `kubectl config use-context` switches which cluster your commands go to. On EKS, the user entry usually runs `aws eks get-token` to obtain a short-lived token from your AWS identity.

**17. A Pod you deleted came back. Why?**
It was owned by a controller, such as a ReplicaSet created by a Deployment. The controller saw fewer Pods than desired and created a replacement. To remove it permanently, scale down or delete the owning Deployment.

**18. What is the difference between `kubectl apply` and `kubectl create`?**
`create` is imperative and fails if the object already exists. `apply` is declarative: it creates the object or updates it to match the file, using a three-way merge with the last-applied configuration (or server-side field ownership with `--server-side`). Apply is idempotent and suits GitOps and CI/CD.

**19. How do you debug a Pod whose image has no shell?**
Use an ephemeral debug container: `kubectl debug -it <pod> --image=busybox --target=<container>`, which shares the target's process namespace. You can also copy the Pod with a debug image (`kubectl debug <pod> --copy-to=...`) or debug the node with `kubectl debug node/<name>`.

**20. Which local Kubernetes tools do you know, and how do they differ?**
kind runs each node as a Docker container and is fast and ideal for CI and multi-node testing. minikube runs a cluster in a container or VM with convenient add-ons. Docker Desktop has a built-in one-click cluster. k3d runs the lightweight k3s distribution in Docker. With kind, local images must be loaded using `kind load docker-image` because nodes have their own containerd.

