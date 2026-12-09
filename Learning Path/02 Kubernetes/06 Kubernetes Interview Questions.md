# 06 Kubernetes Interview Questions

> Part of the Kubernetes study path. This file collects 100 interview questions with model answers, from basic to advanced, plus scenario questions ("a pod keeps restarting, what do you do?") and AWS/EKS questions. Every topic here is explained in depth in files 01–05; section references are given so you can go back and review.

---

## What you will learn

- How to answer Kubernetes interview questions clearly: define, explain why, give an example, mention the trade-off.
- Model answers for **basic** questions (architecture, objects, kubectl).
- Model answers for **intermediate** questions (workloads, networking, config, storage, security).
- Model answers for **advanced** questions (internals, scheduling, autoscaling, GitOps, upgrades, multi-tenancy).
- Model answers for **AWS / EKS** questions.
- Step-by-step answers for **scenario** and troubleshooting questions, which are the ones that separate candidates.

## Table of contents

1. [How to answer Kubernetes questions](#1-how-to-answer-kubernetes-questions)
2. [Level 1: Basics (Q1–Q25)](#2-level-1-basics-q1q25)
3. [Level 2: Intermediate (Q26–Q50)](#3-level-2-intermediate-q26q50)
4. [Level 3: Advanced (Q51–Q70)](#4-level-3-advanced-q51q70)
5. [AWS and EKS (Q71–Q80)](#5-aws-and-eks-q71q80)
6. [Scenario and troubleshooting questions (Q81–Q100)](#6-scenario-and-troubleshooting-questions-q81q100)
7. [Questions to ask the interviewer](#7-questions-to-ask-the-interviewer)
8. [Key takeaways](#8-key-takeaways)
9. [Rapid-fire round](#9-rapid-fire-round)

---

## 1. How to answer Kubernetes questions

Interviewers want to know three things: do you understand the **concept**, can you **apply** it, and do you know the **trade-offs and failure modes**. A good structure for almost any answer:

1. **Define it in one sentence.** "A readiness probe tells Kubernetes whether a Pod should receive traffic."
2. **Explain why it exists.** "Because a running process is not necessarily able to serve requests, for example while warming up."
3. **Give a concrete example from your work or the PayFlow project.** "Our .NET API's `/ready` endpoint checks the database connection pool; during rollouts, new Pods only get traffic once it returns 200."
4. **Mention a pitfall or trade-off.** "We keep the liveness probe separate and cheap, because checking the database in liveness causes restart storms during a DB blip."

For scenario questions, **think aloud and be systematic**: state what you would check first, which command, what each result would mean, and how you would fix and prevent it. Saying "first I'd run `kubectl describe pod` and look at the events" beats guessing the answer.

Be honest about experience. "I've used this in a local kind cluster and in a lab on EKS; in production we used ECS, but here is how I would approach it" is far better than bluffing. And remember the leader angle: mention **standards, reviews, runbooks, cost and security** where it fits.

---

## 2. Level 1: Basics (Q1–Q25)

**Q1. What is Kubernetes?**
Kubernetes is an open-source container orchestration platform that runs and manages containerized applications across a cluster of machines. It schedules containers onto nodes, restarts or replaces them when they fail, scales them, provides service discovery and load balancing, and rolls out new versions safely. It works declaratively: you describe the desired state and controllers continuously make the cluster match it. (File 01, §3–4)

**Q2. Why use Kubernetes instead of Docker Compose?**
Compose runs containers on a single host and is great for local development, but it does not handle host failures, multi-node scaling, rolling updates with rollback, fine-grained access control or self-healing beyond simple restarts. Kubernetes does all of that across many machines and has a large ecosystem for GitOps, autoscaling and observability. For a small, simple app a managed container service such as ECS or App Runner can be a simpler choice than Kubernetes. (File 01, §2)

**Q3. What is a Pod?**
A Pod is the smallest deployable unit in Kubernetes: one or more containers that share a network namespace (one IP, shared ports, localhost) and can share volumes. Pods are scheduled to a node as a unit and are ephemeral; when replaced they get a new name and IP. Most Pods run a single main container, with optional sidecars or init containers. (File 02, §1)

**Q4. What is a node?**
A node is a worker machine (VM, physical server, or in local tools a container) that runs Pods. Each node runs the kubelet, a container runtime such as containerd, kube-proxy and a CNI plugin. Control plane nodes run the cluster's management components; on managed services like EKS those are hidden and run by the provider. (File 01, §5, §7)

**Q5. Name the main control plane components.**
The kube-apiserver is the front door for all API requests and the only component that talks to etcd. etcd stores all cluster state. The kube-scheduler assigns Pods to nodes. The kube-controller-manager runs built-in controllers such as Deployment, ReplicaSet and Node controllers. The cloud-controller-manager integrates with the cloud for load balancers and node lifecycle. (File 01, §6)

**Q6. What does the kubelet do?**
The kubelet is the agent on every node. It watches the API server for Pods assigned to its node, asks the container runtime to pull images and start containers, mounts volumes, runs liveness, readiness and startup probes, and reports Pod and node status back. It also evicts Pods when the node runs low on memory or disk. (File 01, §7.1)

**Q7. What is etcd?**
etcd is a distributed, strongly consistent key-value store that holds all Kubernetes objects and state. It uses the Raft consensus algorithm, so it runs with an odd number of members (3 or 5) and needs a majority to accept writes. Losing etcd without a backup means losing the cluster's state, so it must be backed up on self-managed clusters; on EKS AWS manages it. (File 01, §6.2)

**Q8. What is a Deployment?**
A Deployment manages a stateless application by maintaining a desired number of identical Pods through ReplicaSets. When you change the Pod template, it performs a rolling update by creating a new ReplicaSet and shifting Pods gradually, and it keeps history so you can roll back. It is the standard object for APIs, web frontends and workers. (File 02, §6)

**Q9. What is a ReplicaSet, and do you create them directly?**
A ReplicaSet ensures a specified number of Pods matching its selector are running, creating or deleting Pods as needed. You rarely create one directly because it cannot perform rolling updates; Deployments create and manage ReplicaSets for you. Each Deployment revision corresponds to a ReplicaSet. (File 02, §5)

**Q10. What is a Service?**
A Service gives a stable virtual IP and DNS name to a set of Pods selected by labels and load-balances connections across the ready ones. It solves the problem that Pod IPs change whenever Pods are replaced. Types include ClusterIP, NodePort, LoadBalancer, ExternalName and headless. (File 03, §3–8)

**Q11. What are the Service types?**
ClusterIP is the default and is only reachable inside the cluster. NodePort also opens a port in the 30000–32767 range on every node. LoadBalancer also provisions a cloud load balancer. ExternalName is a DNS CNAME alias to an external hostname. A headless Service (`clusterIP: None`) returns Pod IPs directly from DNS. (File 03, §4–8)

**Q12. What is a namespace?**
A namespace is a logical partition inside a cluster that scopes object names and is the unit for RBAC, ResourceQuotas, LimitRanges, Pod Security levels and many NetworkPolicies. It is useful for separating teams, apps or environments. It is not a hard security boundary: without NetworkPolicies, Pods can talk across namespaces and they share nodes. (File 01, §13)

**Q13. What are labels and selectors?**
Labels are key-value pairs attached to objects to identify and group them, such as `app=payments-api`. Selectors query labels, and they are how objects connect: Services pick Pods, Deployments own Pods, and NetworkPolicies and PDBs target Pods through selectors. A selector typo is a classic cause of a Service with no endpoints. (File 01, §11)

**Q14. Labels vs annotations?**
Labels identify objects and can be used in selectors, so they are short and structured. Annotations hold non-identifying metadata such as build info, owners, change causes or tool configuration (for example ingress controller settings); they cannot be selected on and can be larger. (File 01, §12)

**Q15. What is a ConfigMap?**
A ConfigMap stores non-sensitive configuration as key-value pairs or whole files, separate from the image. Pods consume it as environment variables or mounted files. Env vars are only read at container start, while mounted files (without subPath) are updated eventually when the ConfigMap changes. (File 04, §2)

**Q16. What is a Secret, and is it encrypted?**
A Secret stores sensitive data such as passwords, tokens and TLS keys, and is consumed like a ConfigMap. Values are only base64-encoded, which is not encryption. Real protection comes from RBAC, encryption at rest with KMS (default on EKS), and keeping secret values out of Git with tools like External Secrets Operator. (File 04, §3, §5)

**Q17. What does `kubectl apply` do?**
It sends the desired state from your manifest to the API server, creating the object if it does not exist or updating it to match the file otherwise. It is declarative and idempotent, so running it repeatedly with the same file changes nothing. It uses a three-way merge with the last-applied configuration, or field ownership with `--server-side`. (File 01, §14.6)

**Q18. How do you see why a Pod is failing?**
Start with `kubectl get pods` for the status and restart count, then `kubectl describe pod` for container states, exit codes and the Events at the bottom. Then `kubectl logs <pod>` (and `--previous` for a crashed container) to see the app's output. Cluster events (`kubectl get events --sort-by=.lastTimestamp`) give more context. (File 01, §14; File 05, §14)

**Q19. What is `kubectl port-forward` used for?**
It tunnels a local port through the API server to a Pod or Service, so you can reach an internal app from your laptop for debugging, for example `kubectl port-forward svc/payments-api 8080:80`. It is for development and troubleshooting, not for exposing apps to users. (File 01, §14.7)

**Q20. What is a kubeconfig context?**
A kubeconfig file stores clusters, user credentials and contexts. A context combines a cluster, a user and a default namespace, and `kubectl config use-context` switches between them. Checking the current context before running commands is an important safety habit, especially with production access. (File 01, §15)

**Q21. What is a container runtime, and did Kubernetes drop Docker?**
The container runtime pulls images and runs containers; Kubernetes talks to it through the CRI. Common runtimes are containerd and CRI-O. Kubernetes removed dockershim in 1.24, so Docker Engine is no longer used as a node runtime, but Docker-built images are standard OCI images and run unchanged. (File 01, §7.3)

**Q22. What is a DaemonSet?**
A DaemonSet runs one copy of a Pod on every node, or on every node matching a selector, and automatically adds it to new nodes. It is used for node-level agents such as log collectors, monitoring exporters, CNI plugins and CSI drivers. DaemonSets do not run on EKS Fargate. (File 02, §9)

**Q23. What is a Job, and what is a CronJob?**
A Job runs Pods until a task completes successfully a given number of times, with retries controlled by backoffLimit, for things like migrations or batch imports. A CronJob creates Jobs on a cron schedule, with settings for time zone, concurrency and missed runs. Both may run a task more than once, so tasks should be idempotent. (File 02, §10–11)

**Q24. What is the difference between `kubectl create` and `kubectl apply`?**
`create` is imperative: it creates a resource and fails if it already exists. `apply` is declarative: it creates or updates the resource to match the manifest and can be run repeatedly. Production workflows use apply, usually through CI/CD or GitOps. (File 01, §14.6)

**Q25. Which local tools can you use to practice Kubernetes?**
kind runs nodes as Docker containers and is fast and great for multi-node testing and CI. minikube runs a cluster in a container or VM and has easy add-ons. Docker Desktop includes a one-click cluster, and k3d runs the lightweight k3s distribution in Docker. With kind you load local images into the cluster with `kind load docker-image`. (File 01, §16)

---

## 3. Level 2: Intermediate (Q26–Q50)

**Q26. Explain liveness, readiness and startup probes.**
Readiness decides whether a Pod receives Service traffic: failing it removes the Pod from endpoints without restarting it. Liveness decides whether a container is broken: failing it restarts the container. A startup probe disables the other two until the app has started, protecting slow starters. Liveness should be cheap and must not check external dependencies, or a database outage becomes a restart storm. (File 02, §13)

**Q27. What are resource requests and limits?**
A request is the CPU or memory reserved for a container, and the scheduler uses requests to decide where Pods fit. A limit is the maximum the container may use, enforced by the kernel. CPU above the limit is throttled, while memory above the limit gets the container OOMKilled with exit code 137. (File 02, §14)

**Q28. What are QoS classes?**
Guaranteed Pods have requests equal to limits for CPU and memory in every container; Burstable Pods have some requests or limits; BestEffort Pods have none. When a node runs out of memory, the kubelet evicts BestEffort Pods first, then Burstable Pods exceeding their requests, and Guaranteed Pods last. Production workloads should never be BestEffort. (File 02, §15.1)

**Q29. How does a rolling update work?**
When the Pod template changes, the Deployment creates a new ReplicaSet and scales it up while scaling the old one down, within the limits of maxSurge (extra Pods allowed) and maxUnavailable (Pods allowed to be unavailable). It only proceeds when new Pods become ready, so a broken version stalls instead of replacing everything. Old ReplicaSets are kept for rollback. (File 02, §7)

**Q30. How do you roll back a Deployment?**
Use `kubectl rollout undo deployment/<name>`, optionally with `--to-revision`, after checking `kubectl rollout history`. This applies the old Pod template as a new revision. In a GitOps setup you revert the commit in Git instead, because the GitOps controller would otherwise reapply the bad version. (File 02, §7.3)

**Q31. When do you use a StatefulSet?**
When each replica needs a stable identity and its own persistent storage, as databases, Kafka, ZooKeeper or Elasticsearch do. StatefulSets give ordered, stable names (`db-0`, `db-1`), stable DNS through a headless Service, a PVC per Pod through volumeClaimTemplates, and ordered rollout and scaling. Replication itself is handled by the application or an operator. (File 02, §8)

**Q32. What are init containers and sidecars?**
Init containers run sequentially to completion before the app containers start, for setup like waiting on dependencies or preparing files. Sidecars run alongside the main container to add features such as log shipping or a mesh proxy. Native sidecars (init containers with `restartPolicy: Always`, stable since 1.33) start before the app, stop after it, and do not block Job completion. (File 02, §3–4)

**Q33. What is a PodDisruptionBudget?**
A PDB limits how many Pods of an application can be down at once due to voluntary disruptions like node drains, autoscaler scale-downs and node upgrades, using minAvailable or maxUnavailable. It does not protect against crashes or node failures. A PDB that allows zero disruptions blocks drains and cluster upgrades. (File 02, §17)

**Q34. How do Pods find each other (service discovery)?**
CoreDNS serves DNS records for Services, so a Pod can call `payments-api` in its own namespace or `payments-api.payflow` from another, with the full name `payments-api.payflow.svc.cluster.local`. DNS returns the Service's ClusterIP, and kube-proxy rules route the connection to a ready Pod. Headless Services return Pod IPs directly. (File 03, §10)

**Q35. What does kube-proxy do?**
kube-proxy runs on every node and watches Services and EndpointSlices. It programs kernel rules in iptables, IPVS or nftables mode so that traffic to a ClusterIP and port is translated to one of the ready Pod endpoints. It is not a userspace proxy in the data path, and Cilium can replace it with eBPF. (File 03, §11)

**Q36. What are EndpointSlices?**
EndpointSlices hold the addresses, ports and readiness conditions of the Pods behind a Service, split into chunks for scalability. The EndpointSlice controller keeps them updated, and kube-proxy, ingress controllers and meshes consume them. They replace the older Endpoints API, deprecated since 1.33. An empty slice means the selector matches no ready Pods. (File 03, §9)

**Q37. What is an Ingress, and what is an ingress controller?**
An Ingress is an object that defines HTTP and HTTPS routing rules by host and path to Services, plus TLS configuration. An ingress controller is the software that implements those rules, such as an Envoy or NGINX-based proxy or the AWS Load Balancer Controller creating ALBs. Without a controller, Ingress objects do nothing. (File 03, §12)

**Q38. What is the Gateway API?**
It is the newer, generally available Kubernetes API for traffic routing that succeeds Ingress. It separates roles into GatewayClass (implementation), Gateway (listeners, owned by the platform team) and Routes such as HTTPRoute and GRPCRoute (owned by app teams). It standardizes header matching, weighted splits, redirects, rewrites and timeouts that Ingress left to annotations. (File 03, §14)

**Q39. What is a NetworkPolicy?**
A NetworkPolicy is a Pod-level firewall rule that selects Pods by label and allows specific ingress or egress traffic by Pod selector, namespace selector, IP block and port. Once a Pod is selected for a direction, everything else in that direction is denied. Policies are additive and stateful, and they only work if the CNI plugin enforces them. (File 03, §15)

**Q40. What is a PersistentVolumeClaim?**
A PVC is a namespaced request for storage with a size, access mode and StorageClass. Kubernetes binds it to a PersistentVolume, often created on demand by a CSI driver through dynamic provisioning, and Pods mount the PVC. This separates the app's storage needs from the storage implementation. (File 04, §8)

**Q41. What is a StorageClass?**
A StorageClass defines a type of storage and the provisioner that creates it, with parameters such as EBS volume type, encryption, reclaim policy, binding mode and whether expansion is allowed. PVCs reference it to get dynamically provisioned volumes. One class can be marked as the default. (File 04, §9)

**Q42. What are the PV access modes?**
ReadWriteOnce means read-write from a single node, ReadOnlyMany read-only from many nodes, ReadWriteMany read-write from many nodes, and ReadWriteOncePod read-write from a single Pod. EBS supports RWO and RWOP, while EFS supports RWX. Using one RWO volume for a multi-replica Deployment causes Multi-Attach errors. (File 04, §10.1)

**Q43. Explain RBAC.**
RBAC controls who can do what in the API. Roles (namespaced) and ClusterRoles (cluster-wide) list allowed verbs on resources. RoleBindings and ClusterRoleBindings grant them to users, groups or ServiceAccounts. It is deny-by-default and additive, so you grant the least privilege needed and verify with `kubectl auth can-i`. (File 04, §13)

**Q44. What is a ServiceAccount?**
A ServiceAccount is an identity for Pods and in-cluster processes. Pods get a short-lived projected token to call the Kubernetes API, and on EKS the ServiceAccount can map to an IAM role through IRSA or Pod Identity. Best practice is one ServiceAccount per app, with token automounting disabled unless the app needs API access. (File 04, §12.3)

**Q45. What is a securityContext?**
It sets security options for a Pod or container: which user and group to run as, whether to forbid running as root, privilege escalation, Linux capabilities, a read-only root filesystem, and seccomp or AppArmor profiles. A hardened API container runs as non-root, drops all capabilities, disallows privilege escalation, uses a read-only root filesystem and the RuntimeDefault seccomp profile. (File 04, §15)

**Q46. What replaced PodSecurityPolicy?**
PodSecurityPolicy was removed in Kubernetes 1.25. It was replaced by Pod Security Admission, a built-in admission controller that enforces the Pod Security Standards (privileged, baseline, restricted) per namespace through labels, in enforce, audit or warn mode. Policy engines like Kyverno, Gatekeeper or ValidatingAdmissionPolicy cover custom rules. (File 04, §16)

**Q47. What are taints and tolerations?**
A taint on a node repels Pods that do not tolerate it, with effects NoSchedule, PreferNoSchedule or NoExecute (which also evicts running Pods). A toleration on a Pod allows it onto tainted nodes but does not force it there. Dedicated node pools combine a taint, a toleration and node affinity. (File 02, §19)

**Q48. What is node affinity, and what is pod anti-affinity?**
Node affinity attracts Pods to nodes with particular labels, as a hard requirement or a weighted preference, for example "on-demand nodes only". Pod anti-affinity keeps Pods away from other Pods matching a selector within a topology domain, such as spreading replicas across different nodes. Required anti-affinity with more replicas than nodes leaves Pods Pending. (File 02, §18)

**Q49. What are topology spread constraints?**
They tell the scheduler to spread matching Pods evenly across domains such as zones or nodes, with a maximum allowed skew and a hard (DoNotSchedule) or soft (ScheduleAnyway) rule. They are the preferred way to spread replicas across availability zones for high availability. They are only evaluated at scheduling time. (File 02, §20)

**Q50. What is Helm?**
Helm is the package manager for Kubernetes. Charts bundle templated manifests with default values, you customize them per environment with values files, and each installation is a release with revision history, upgrades, rollbacks and hooks. It is the standard way to install third-party software such as cert-manager or Prometheus. (File 05, §6)

---

## 4. Level 3: Advanced (Q51–Q70)

**Q51. Walk through what happens when you run `kubectl apply -f deployment.yaml`.**
kubectl reads the kubeconfig and sends the object to the API server, which authenticates the caller, authorizes it with RBAC, runs mutating and validating admission, validates the schema and stores it in etcd. The Deployment controller notices and creates a ReplicaSet, and the ReplicaSet controller creates Pod objects. The scheduler binds each Pod to a node after filtering and scoring. The kubelet on that node has containerd create a sandbox, the CNI assigns an IP, images are pulled and containers start, and probes run. When Pods are ready, the EndpointSlice controller adds them to matching Services and kube-proxy updates rules on every node. (File 01, §9)

**Q52. What is a controller, and what is the reconciliation loop?**
A controller is a process that watches objects through the API server and repeatedly compares desired state (spec) with actual state (status), taking actions to close the gap. Controllers are level-triggered: they act on the current state rather than on individual events, so they recover correctly after missed events or restarts. Kubernetes is a collection of such loops, each owning a small piece of the system. (File 01, §4)

**Q53. What are Custom Resource Definitions and operators?**
A CRD extends the Kubernetes API with a new object type, such as `Certificate`, `Rollout` or `ExternalSecret`, stored and served like built-in objects. An operator is a custom controller that watches those resources and encodes operational knowledge, for example creating database replicas, handling failover and taking backups. Examples are cert-manager, CloudNativePG, Strimzi and the Prometheus Operator. (File 02, §8.3)

**Q54. How does the scheduler work in detail?**
It watches for Pods without a node, then filters out nodes that cannot run the Pod, considering resource requests against allocatable capacity, taints and tolerations, node affinity and selectors, Pod affinity and anti-affinity, topology spread and volume constraints. It scores the remaining nodes for spreading, resource balance, image locality and preferred affinities, picks the best one and writes the binding. If nothing fits, it may preempt lower-priority Pods; otherwise the Pod stays Pending with a FailedScheduling event. (File 01, §6.3)

**Q55. What are admission controllers and webhooks?**
Admission controllers intercept API requests after authentication and authorization but before persistence. Mutating admission can change objects, for example adding defaults or injecting sidecars, and validating admission can reject them. Built-in examples are LimitRanger, ResourceQuota and PodSecurity. Dynamic admission webhooks and the built-in CEL-based ValidatingAdmissionPolicy let you add custom rules, as Kyverno and Gatekeeper do. (File 01, §6.1; File 04, §18)

**Q56. Explain CPU throttling and whether you should set CPU limits.**
A CPU limit is enforced through the CFS quota per 100 ms period. A multi-threaded app can use up its quota early in a period and then be paused, causing latency spikes even at low average usage. Many teams therefore set CPU requests for scheduling and fair sharing but omit CPU limits for latency-sensitive services, while always setting memory limits. Limits still make sense for strict multi-tenant isolation or Guaranteed QoS. (File 02, §15.3)

**Q57. How does graceful shutdown work, and how do you avoid dropped requests?**
On deletion, the Pod is removed from endpoints while, in parallel, its preStop hook runs and then SIGTERM is sent to PID 1. After terminationGracePeriodSeconds, remaining processes get SIGKILL. To avoid errors, add a short preStop sleep so load balancers and kube-proxy stop routing first, handle SIGTERM by finishing in-flight work, make sure the app is PID 1 (exec form CMD), and size the grace period to cover both. (File 02, §16)

**Q58. How do you design multi-tenancy in Kubernetes?**
For trusted internal teams, use a namespace per team or app with RBAC, ResourceQuota, LimitRange, Pod Security Admission, default-deny NetworkPolicies and policy-engine guardrails, plus dedicated node pools where needed. For untrusted tenants or strict regulatory separation, use separate clusters, often in separate AWS accounts, because namespaces share the kernel and control plane. Sandboxed runtimes such as gVisor or Kata add isolation in between. (File 04, §17)

**Q59. How do HPA, VPA and node autoscaling interact?**
HPA scales Pod count from metrics. When new Pods do not fit, they go Pending, and Cluster Autoscaler or Karpenter adds nodes; when load drops, Pods are removed and nodes are consolidated. VPA right-sizes requests, ideally in recommendation mode or on resources the HPA does not use. All of them depend on accurate requests and on PDBs to scale down safely. (File 05, §1–4)

**Q60. How would you scale a queue worker?**
Use KEDA with a scaler for the queue, for example SQS queue length with a target number of messages per Pod, a sensible maximum, and optionally scale to zero when the queue is empty. The worker should handle SIGTERM by stopping new message intake and letting in-flight messages finish or return to the queue through the visibility timeout. Processing must be idempotent, since messages can be delivered more than once. (File 05, §5)

**Q61. Explain GitOps and how drift is handled.**
In GitOps, the desired state of every environment lives in Git and an in-cluster agent such as Argo CD or Flux continuously pulls and applies it. If someone changes the cluster manually, the agent detects drift and marks the app OutOfSync; with self-heal enabled it reverts the change. Changes therefore go through pull requests, giving review, audit and easy rollback by revert. (File 05, §8)

**Q62. How do you handle database schema changes with zero-downtime deployments?**
Use the expand-and-contract pattern. First deploy a backward-compatible schema change, such as adding a nullable column. Then deploy code that works with both shapes, backfill data, switch reads, and only later remove the old structures in a separate release. Run migrations once as a Job or hook before the rollout, not in every replica at startup. (File 02, §7.4; File 05, §6.7)

**Q63. What is a service mesh, and when is it worth it?**
A service mesh adds a data plane of proxies (sidecars or per-node components, as in Istio ambient mode) and a control plane that provide mTLS between services, identity-based authorization, retries, timeouts, traffic splitting and uniform telemetry without app changes. It is worth it with many services and teams or strict zero-trust requirements. For smaller systems the operational cost, resource overhead and complexity usually outweigh the benefits. (File 03, §16)

**Q64. Ingress vs Gateway API vs a LoadBalancer Service: when do you use each?**
A LoadBalancer Service exposes a single Service at L4 through a cloud load balancer, which suits non-HTTP TCP or UDP traffic. Ingress gives L7 host and path routing for many Services behind one entry point but relies on annotations for anything advanced. The Gateway API is the modern, role-oriented and more expressive L7/L4 routing API and is the recommended choice for new work. (File 03, §6, §12, §14)

**Q65. How would you secure the software supply chain for Kubernetes?**
Build from minimal base images, generate SBOMs, scan in CI and in the registry, and push to a private registry with immutable tags. Sign images with cosign or AWS Signer. At admission, enforce allowed registries, block latest tags, verify signatures and ideally pin digests using Kyverno, Gatekeeper or ValidatingAdmissionPolicy. Runtime security tools such as Falco add detection. (File 04, §18)

**Q66. What happens when a node fails?**
The kubelet stops renewing its heartbeat Lease, and the node controller marks the node NotReady or Unknown and adds NoExecute taints. Pods tolerate those taints for 300 seconds by default, then are evicted, and their controllers create replacements on other nodes. StatefulSet Pods are not replaced until the node is confirmed gone, to avoid duplicate identities. The cloud controller removes the Node object if the instance was terminated. (File 02, §19.4; File 05, §14.10)

**Q67. Explain etcd quorum and what happens if you lose it.**
etcd needs a majority of members to agree on writes. With three members it tolerates one failure; with five, two. If quorum is lost, the cluster becomes read-only or unavailable for writes, so nothing can be created, scheduled or updated, although existing containers keep running. Recovery means restoring members or restoring from a snapshot. (File 01, §6.2)

**Q68. How do you perform a Kubernetes upgrade safely?**
Upgrade one minor version at a time. First remove deprecated APIs (using EKS upgrade insights, pluto or kubent) and check add-on and operator compatibility. Test in a lower environment. Upgrade the control plane, then add-ons, then nodes through rolling node replacement that respects PDBs. Verify health and alerts. For high-risk upgrades, a blue/green cluster migration driven by GitOps is safer. (File 05, §12)

**Q69. What is the Downward API?**
It lets a container learn facts about its own Pod, such as name, namespace, labels, annotations, node name and its own resource requests and limits, through environment variables or files. It is commonly used to add Pod and node names to logs and metrics, or to size runtime settings from the container's memory limit. (File 04, §4.1)

**Q70. How does Kubernetes handle Secrets at rest, and how would you harden that?**
By default Secrets are stored base64-encoded in etcd, so anyone with etcd or backup access could read them. Hardening means encryption at rest with a KMS provider (EKS uses KMS envelope encryption by default, optionally with a customer-managed key), least-privilege RBAC on Secrets and on Pod creation, audit logging, and sourcing secrets from AWS Secrets Manager through ESO or the CSI driver with rotation. Secrets should also be mounted as files rather than logged environment variables. (File 04, §5–6)

---

## 5. AWS and EKS (Q71–Q80)

**Q71. What does EKS manage for you, and what remains your responsibility?**
EKS runs a highly available control plane (API servers and etcd across availability zones) and handles its patching, scaling and etcd backups. You are responsible for the data plane (unless you use Fargate or Auto Mode), add-on versions, cluster upgrades, IAM and RBAC, networking design, workloads, security policies, observability and cost. (File 05, §11.1)

**Q72. How do Pods get IP addresses on EKS?**
The Amazon VPC CNI assigns Pods real IP addresses from the VPC subnets, using secondary IPs or prefixes on the node's elastic network interfaces. Pods are therefore directly routable inside the VPC and can be targeted by ALBs in IP mode. The trade-offs are subnet IP consumption and max-Pods-per-node limits, which prefix delegation and custom networking address. (File 03, §2.4)

**Q73. How do you expose an application on EKS to the internet?**
Install the AWS Load Balancer Controller and create an Ingress with `ingressClassName: alb` or a Gateway API resource. The controller provisions an Application Load Balancer that routes directly to Pod IPs, with TLS from ACM, optional WAF and health checks. ExternalDNS can create the Route 53 records. For non-HTTP traffic, a LoadBalancer Service with NLB annotations is used. (File 03, §6, §12.6)

**Q74. IRSA vs EKS Pod Identity?**
Both give Pods temporary IAM credentials tied to a ServiceAccount. IRSA uses the cluster's OIDC provider, a role trust policy with a condition on the ServiceAccount, and an annotation on the ServiceAccount; it also works outside EKS. Pod Identity uses an agent add-on, a generic trust policy for `pods.eks.amazonaws.com` and associations managed through the EKS API, which is simpler across many clusters and supports session tags. (File 04, §14)

**Q75. How do IAM users and roles get access to an EKS cluster?**
Through EKS access entries: you create an entry for an IAM principal and either associate EKS access policies (admin, edit, view, optionally scoped to namespaces) or map it to Kubernetes groups bound with RBAC. The older `aws-auth` ConfigMap is deprecated. kubectl authenticates with tokens from `aws eks get-token`, configured by `aws eks update-kubeconfig`. (File 04, §12.2)

**Q76. Managed node groups, Karpenter, Fargate or Auto Mode: how do you choose?**
Managed node groups are simple and predictable, with AWS-managed node updates. Karpenter gives flexible, fast, cost-optimized provisioning with Spot and consolidation. Fargate removes node management for specific workloads, but has no DaemonSets, EBS or privileged Pods. Auto Mode lets AWS run Karpenter-based compute and core add-ons for you for an extra fee. A typical production setup is Karpenter or Auto Mode, with a small managed node group for system components. (File 05, §4, §11.2)

**Q77. Which EKS add-ons are essential?**
The VPC CNI, CoreDNS and kube-proxy for networking, the EBS CSI driver for volumes, and the Pod Identity Agent if you use Pod Identity. Commonly added are metrics-server, CloudWatch Observability or ADOT, and the snapshot controller. The AWS Load Balancer Controller, Karpenter, External Secrets Operator, ExternalDNS and cert-manager are usually installed with Helm unless Auto Mode provides them. (File 05, §11.3)

**Q78. Why might a PVC stay Pending on EKS?**
Common reasons are a missing EBS CSI driver or missing IAM permissions for it, no default StorageClass, an unsupported access mode such as RWX on EBS, or WaitForFirstConsumer waiting for a Pod to be scheduled (which is normal). `kubectl describe pvc` and the CSI controller logs show the reason. (File 04, §9)

**Q79. How do you pull images from ECR in EKS?**
Nodes pull using the node IAM role, which needs ECR read permissions such as the AmazonEC2ContainerRegistryReadOnly policy. Nodes in private subnets need a NAT gateway or VPC endpoints for ECR (api and dkr) and S3. Cross-account pulls need an ECR repository policy. Enabling tag immutability and scanning in ECR is best practice. (File 05, §14.4)

**Q80. How do you control EKS costs?**
Right-size requests, use Karpenter consolidation with Spot and Graviton instances, scale non-production environments down outside working hours, and share one ALB across services with IngressGroups or a shared Gateway. Use VPC endpoints to reduce NAT costs, prefer same-zone traffic, manage log retention and metric cardinality, stay in standard support, and track cost per namespace with Kubecost or OpenCost. (File 05, §11.6)

---

## 6. Scenario and troubleshooting questions (Q81–Q100)

These answers are longer because interviewers want to hear your **process**. Practice saying them aloud.

**Q81. A Pod keeps restarting. What do you do?**
First I'd run `kubectl get pod` to see the status (CrashLoopBackOff, Error, OOMKilled) and the restart count. Then `kubectl describe pod` to read the container's Last State, which gives the reason and exit code, and the Events, which show liveness probe failures or back-off. Next, `kubectl logs <pod> --previous` shows what the crashed run printed. The exit code guides me: 1 or another app code means an application or configuration error, such as a missing env var or an unreachable database; 137 with OOMKilled means the memory limit; 137 without it usually means liveness failures or grace-period kills; 127 means a wrong command or binary. I'd fix the root cause, for example the ConfigMap or Secret, the connection string, a startup probe for a slow app, or the memory limit or leak. Then I'd watch the rollout and add an alert on restarts so we hear about it before users do. (File 05, §14.3)

**Q82. Pods are stuck in Pending after you scaled a Deployment from 3 to 10 replicas.**
`kubectl describe pod` on a Pending Pod shows the FailedScheduling message. If it says "Insufficient cpu/memory", the cluster has no room for the requests: I'd check whether Karpenter or the Cluster Autoscaler is reacting (its logs, NodePool limits or ASG max size) and whether the requests are realistic. If it mentions taints, affinity or anti-affinity, then scheduling rules are too strict, for example required anti-affinity with more replicas than nodes. If it mentions PVCs, the problem is storage. If there are no Pods at all, I'd check the ReplicaSet events for ResourceQuota or Pod Security rejections. (File 05, §14.5)

**Q83. A new deployment shows `ImagePullBackOff`.**
`kubectl describe pod` shows the exact pull error. "not found" or "manifest unknown" means a wrong repository or tag, so I'd verify the tag exists in ECR and check the values or Git change that set it. "unauthorized" or "no basic auth credentials" means registry auth: the node role's ECR permissions, a cross-account repository policy, or imagePullSecrets for other registries. Timeouts point to network egress (NAT or VPC endpoints), and "no matching manifest" points to an architecture mismatch such as an amd64-only image on Graviton nodes. Because the rollout stalls on unready new Pods, the old version keeps serving while I fix it. (File 05, §14.4)

**Q84. The Service exists but the frontend gets "connection refused" when calling the API.**
I'd check `kubectl get endpointslices -l kubernetes.io/service-name=payments-api`. If there are no endpoints, the Service selector does not match the Pod labels, or the Pods are not ready. If endpoints exist, I'd check that the Service's targetPort matches the port the container listens on and that the app binds to 0.0.0.0, not 127.0.0.1. Then I'd test from a debug Pod with curl to the Service name and directly to a Pod IP to isolate DNS, Service or app issues. If connections time out instead of being refused, I'd suspect a NetworkPolicy. (File 05, §14.7)

**Q85. After every deployment, users see a burst of 502 errors for a few seconds.**
This is a graceful shutdown or readiness problem. Terminating Pods still get traffic because endpoint removal propagates asynchronously to kube-proxy and the load balancer, or the app exits immediately on SIGTERM, or new Pods get traffic before they are ready. I'd add a preStop sleep (5–15 seconds), make sure the app handles SIGTERM and drains in-flight requests (and is PID 1 with an exec-form CMD), set terminationGracePeriodSeconds to cover both, add or fix the readiness probe, use maxUnavailable 0, and align ALB health checks and deregistration delay. (File 02, §16)

**Q86. A Pod is `Running` but shows `0/1 READY`, and the rollout is stuck.**
The readiness probe is failing. `kubectl describe pod` shows the probe failure message: connection refused (wrong port or the app is not listening), 404 (wrong path), 401 or 3xx (auth middleware or HTTPS redirection intercepting the probe, common in ASP.NET Core), 503 (a dependency check failing), or a timeout (slow endpoint or CPU throttling). I'd call the endpoint myself from inside the Pod with wget or curl, fix the probe or the app, and the rollout continues. The old ReplicaSet keeps serving meanwhile, which is exactly why readiness probes matter. (File 05, §14.8)

**Q87. A container is OOMKilled every few hours.**
`kubectl describe pod` confirms OOMKilled with exit code 137. I'd look at the memory working set in Prometheus or CloudWatch over time. A steady climb until the kill points to a leak, so I'd capture heap dumps with `kubectl debug` (dotnet-gcdump or Node heap snapshots) and fix the code. Spikes point to specific workloads such as large exports, so I'd stream data or cap concurrency. Short term I'd raise the memory limit and request a bit and align runtime heap settings such as Node's `--max-old-space-size` or .NET's GC heap limit with the container limit. (File 05, §14.6)

**Q88. Some Pods cannot resolve `postgres` while others can.**
I'd compare the namespaces first: from another namespace the short name does not resolve, so the call must use `postgres.payflow`. Then I'd check whether a NetworkPolicy in the failing namespace blocks egress to kube-system on port 53 for both UDP and TCP. I'd run nslookup from a debug Pod in that namespace, check resolv.conf and dnsPolicy (for example, hostNetwork Pods need ClusterFirstWithHostNet), and check CoreDNS Pods and logs. Intermittent failures under load suggest CoreDNS scaling or ndots issues. (File 05, §14.9)

**Q89. A node is NotReady. What do you do?**
`kubectl describe node` shows the conditions and events. "Kubelet stopped posting node status" points to the instance being down or a network partition, so I'd check EC2 status checks. "cni plugin not initialized" points to the aws-node or other CNI Pod on that node. DiskPressure or MemoryPressure point to resource exhaustion. I'd look at kubelet logs through `kubectl debug node` or SSM. In a managed setup I'd usually cordon and drain the node and let the node group or Karpenter replace it, then fix the root cause, such as root volume size or CNI permissions. Pods are rescheduled after the default 5-minute toleration. (File 05, §14.10)

**Q90. A node drain during a cluster upgrade hangs.**
Most often a PodDisruptionBudget allows zero disruptions, such as minAvailable equal to replicas, a single-replica app with minAvailable 1, or unhealthy Pods that cannot be evicted. `kubectl get pdb -A` shows ALLOWED DISRUPTIONS 0. I'd fix the PDB (prefer maxUnavailable 1), scale the app up, or set `unhealthyPodEvictionPolicy: AlwaysAllow`. Other causes are Pods with local storage without `--delete-emptydir-data`, or bare Pods without a controller. Long-term, PDB standards are part of production readiness reviews. (File 02, §17)

**Q91. The API is slow (high p99 latency) but CPU usage looks low.**
I'd check CPU throttling first with `container_cpu_cfs_throttled_periods_total`: a tight CPU limit causes pauses even at a low average. Then I'd look at downstream latency through traces (database queries, external APIs), connection pool exhaustion, garbage collection pauses, DNS lookup delays (ndots), and uneven load such as gRPC or keep-alive connections pinned to one Pod. The fixes depend on the cause: raise or remove CPU limits, tune pools, add caching or indexes, or balance at L7. (File 02, §15.3)

**Q92. The HPA does not scale up even though the app is overloaded.**
`kubectl describe hpa` shows the current metrics and events. `<unknown>` targets mean metrics-server is not working or the Pods have no CPU requests. If the HPA is already at maxReplicas, it cannot go further. If the bottleneck is not CPU (I/O, database, queue), a CPU metric will not reflect load, so I'd scale on request rate or queue length with custom metrics or KEDA. If replicas increase but Pods stay Pending, the problem is node capacity. (File 05, §2)

**Q93. Someone changed a production Deployment with `kubectl edit`, and now the cluster differs from Git.**
With GitOps, Argo CD shows the app OutOfSync, and with self-heal it reverts the manual change. Without self-heal, I'd decide whether the change was a valid emergency fix: if yes, commit it to Git so Git stays the source of truth; if not, sync from Git. Then I'd address the process: restrict write access to production through RBAC, require changes through pull requests, and make sure audit logs show who did it. (File 05, §8)

**Q94. You suspect a compromised container in production. What do you do?**
First, contain without destroying evidence: isolate the Pod with a deny-all NetworkPolicy targeting a quarantine label, and remove its label from the Service selector so it gets no traffic, while the controller starts a clean replacement. Capture evidence such as logs, a filesystem copy, process lists and audit logs. Revoke and rotate any credentials it could reach: its ServiceAccount token, IAM role sessions and database passwords. Then investigate the entry point (image vulnerability, exposed endpoint), patch, and review hardening: non-root, read-only filesystem, NetworkPolicies, least-privilege IAM and IMDS blocking. (File 04, §11–18)

**Q95. Database credentials need to be rotated without downtime.**
Store them in AWS Secrets Manager with rotation and sync them with External Secrets Operator or mount them with the CSI driver. Rotation should use two valid credentials during the overlap (the alternating-users strategy), so old Pods keep working while new ones pick up the new value. If the app reads credentials from env vars, trigger a rolling restart after the sync, for example with Reloader; if it reads mounted files, it can reload without restarting. Then verify and revoke the old credential. (File 04, §6)

**Q96. A namespace is stuck in `Terminating`.**
I'd inspect the namespace status conditions and look for remaining resources with finalizers, often custom resources whose operator was already uninstalled, or an unavailable APIService (`kubectl get apiservice` shows False). The right fix is to restore the controller or APIService so finalizers can complete, or remove the finalizers on the stuck resources once I understand what cleanup they guard. Force-removing namespace finalizers is a last resort, because it can leave orphaned cloud resources such as load balancers. (File 05, §14.11)

**Q97. A StatefulSet Pod is stuck after its node died.**
Kubernetes does not automatically create a replacement for a StatefulSet Pod on an unreachable node, because two Pods with the same identity could corrupt data. I'd confirm the node is really gone, check the EC2 instance, and if it is terminated, delete the Node object or wait for the cloud controller to do so. The Pod is then recreated, and its EBS volume reattaches as long as there is a node in the same availability zone. Force-deleting the Pod is only safe when the old one is definitely not running. (File 05, §14.10)

**Q98. How would you design PayFlow's deployment on Kubernetes from scratch?**
I'd use EKS with Karpenter or Auto Mode across three AZs, separate clusters (and AWS accounts) for production and non-production, and namespaces per app or team. The React frontend would be served by NGINX in a Deployment (or from S3 and CloudFront). The API and worker would be Deployments with probes, requests, PDBs, topology spread, HPA for the API and KEDA on SQS for the worker. Postgres would be RDS, files in S3, and secrets in Secrets Manager via ESO, with Pod Identity for AWS access. Traffic would go through an ALB (AWS Load Balancer Controller, ACM, WAF), with default-deny NetworkPolicies and PSA restricted. Delivery would be Helm charts deployed by Argo CD with Argo Rollouts canaries, and observability through Prometheus/Grafana or AMP/AMG, Fluent Bit to CloudWatch, and OpenTelemetry tracing. Velero and RDS backups, plus a tested DR runbook, would complete it. (Files 01–05)

**Q99. A developer's change works locally with Docker Compose but fails in Kubernetes. What usual suspects do you check?**
Service names and ports: Compose service names versus Kubernetes Service DNS names, and namespaces. Startup order: Kubernetes has no `depends_on`, so the app must retry. Configuration: env vars and secrets that existed in a `.env` file but not in the ConfigMap or Secret. File system: a read-only root filesystem or a non-root user causing permission errors, and data written to a non-persistent path. Images: a local image not pushed to the registry, or the `latest` tag with `imagePullPolicy: Always`. Resources: memory limits causing OOM, and probes hitting the wrong path. (File 01, §16; File 02, §13)

**Q100. How would you introduce Kubernetes to a team that has never used it?**
I'd start with the why: which problems it solves for us and what it costs, and confirm it is the right tool versus ECS or App Runner. Then I'd build a paved road: a standard Helm chart or Kustomize base with probes, resources, security context, PDB and HPA built in, a GitOps workflow so developers deploy through pull requests, and dashboards and alerts per service. I'd run hands-on sessions with kind, write runbooks for common failures, add policy guardrails (Kyverno or ValidatingAdmissionPolicy, PSA) so mistakes are caught early, and migrate one non-critical service first, measuring results before moving the payment path. (File 07)

---

## 7. Questions to ask the interviewer

Good questions show experience and help you judge the role:

- "Which Kubernetes distribution and version do you run, and how often do you upgrade?"
- "How do teams deploy: GitOps, CI-driven Helm, or something else? Who owns the platform?"
- "How do you handle secrets and AWS permissions for workloads (IRSA or Pod Identity)?"
- "What does on-call look like, and what were the last few incidents about?"
- "Do you use a service mesh or the Gateway API? What drove that decision?"
- "How do you manage cost visibility per team?"

---

## 8. Key takeaways

- Structure answers as **definition → why → example → trade-off/pitfall**.
- Basic questions test vocabulary: Pods, Deployments, Services, namespaces, labels, ConfigMaps, Secrets, control plane components and kubectl.
- Intermediate questions test how pieces work together: probes, resources and QoS, rolling updates, StatefulSets, DNS, kube-proxy, Ingress and the Gateway API, NetworkPolicies, storage, RBAC and Pod Security.
- Advanced questions test internals and production judgment: the `kubectl apply` flow, controllers and operators, the scheduler, admission, throttling, graceful shutdown, multi-tenancy, autoscaling, GitOps, upgrades and supply chain security.
- EKS questions test AWS integration: VPC CNI, AWS Load Balancer Controller, IRSA and Pod Identity, access entries, node options, add-ons and cost.
- Scenario questions reward a **calm, systematic process**: `get` → `describe` (Events) → `logs --previous` → the layer below, then fix the root cause and prevent recurrence.
- Know what is current in 2026: dockershim removed (1.24), PSP removed (1.25), native sidecars GA (1.33), Endpoints API deprecated (1.33), nftables kube-proxy GA (1.33), in-place Pod resize GA (1.35), community ingress-nginx retired (March 2026), Gateway API as the successor to Ingress, Pod Identity and access entries on EKS, and AWS App Mesh discontinued.

---

## 9. Rapid-fire round

Short answers for quick-fire interview rounds.

**1. Default Service type?** ClusterIP.

**2. NodePort range?** 30000–32767 by default.

**3. Where is cluster state stored?** In etcd, accessed only through the API server.

**4. Which component assigns Pods to nodes?** The kube-scheduler.

**5. Exit code 137 means?** The process was killed with SIGKILL, usually OOMKilled or grace period exceeded.

**6. Default terminationGracePeriodSeconds?** 30 seconds.

**7. What restarts a container: liveness or readiness?** Liveness. Readiness only removes the Pod from traffic.

**8. Command to see logs of a crashed container?** `kubectl logs <pod> --previous`.

**9. Command to roll back a Deployment?** `kubectl rollout undo deployment/<name>`.

**10. Which object runs one Pod per node?** A DaemonSet.

**11. Which object gives Pods stable names and per-Pod volumes?** A StatefulSet.

**12. What replaced PodSecurityPolicy?** Pod Security Admission with the Pod Security Standards.

**13. Is base64 encryption?** No, it is an encoding anyone can reverse.

**14. Which API supersedes Ingress?** The Gateway API.

**15. Default maxSurge and maxUnavailable?** 25% each.

**16. How long until Pods on an unreachable node are evicted by default?** About 300 seconds (5 minutes).

**17. What does HPA CPU utilization compare against?** The Pods' CPU requests.

**18. What does `kubectl explain` do?** Shows documentation for any resource field.

**19. FQDN of Service `api` in namespace `shop`?** `api.shop.svc.cluster.local`.

**20. How do Pods on EKS get AWS permissions without keys?** IRSA or EKS Pod Identity.

