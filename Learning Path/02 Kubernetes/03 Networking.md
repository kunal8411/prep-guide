# 03 Networking

> Part of the Kubernetes study path. Read files 01 and 02 first. Networking is the topic people find hardest, so this file goes slowly: first how Pods get IPs, then how Services give them stable addresses, then how traffic gets in from the internet, and finally how to lock traffic down.

---

## What you will learn

- The **Kubernetes network model**: the rules every cluster follows, and why they make life simple for apps.
- What a **CNI plugin** does, and how the **Amazon VPC CNI** differs from Calico, Cilium and Flannel.
- Every **Service** type: ClusterIP, NodePort, LoadBalancer, ExternalName and headless, with diagrams.
- **Endpoints and EndpointSlices**: how a Service knows which Pods to send traffic to.
- **CoreDNS** and service discovery: what `postgres.payflow.svc.cluster.local` means and how lookups work.
- **kube-proxy** modes (iptables, IPVS, nftables) and eBPF replacements.
- **Ingress** and **ingress controllers** (NGINX family, AWS Load Balancer Controller), including the 2026 status of the community ingress-nginx project.
- **TLS** with **cert-manager** and Let's Encrypt.
- The **Gateway API**, the successor to Ingress.
- **NetworkPolicies** with practical examples (default deny, allow API to DB, allow DNS).
- **Service mesh** basics (Istio, Linkerd, mTLS) and when not to use one.

## Table of contents

1. [The Kubernetes network model](#1-the-kubernetes-network-model)
2. [CNI plugins](#2-cni-plugins)
3. [Why Services exist](#3-why-services-exist)
4. [ClusterIP Services](#4-clusterip-services)
5. [NodePort Services](#5-nodeport-services)
6. [LoadBalancer Services](#6-loadbalancer-services)
7. [ExternalName and Services without selectors](#7-externalname-and-services-without-selectors)
8. [Headless Services](#8-headless-services)
9. [Endpoints and EndpointSlices](#9-endpoints-and-endpointslices)
10. [CoreDNS and service discovery](#10-coredns-and-service-discovery)
11. [kube-proxy modes](#11-kube-proxy-modes)
12. [Ingress and ingress controllers](#12-ingress-and-ingress-controllers)
13. [TLS with cert-manager](#13-tls-with-cert-manager)
14. [Gateway API](#14-gateway-api)
15. [NetworkPolicies](#15-networkpolicies)
16. [Service mesh basics](#16-service-mesh-basics)
17. [Putting it together: PayFlow traffic flow](#17-putting-it-together-payflow-traffic-flow)
18. [Common mistakes](#18-common-mistakes)
19. [Key takeaways](#19-key-takeaways)
20. [Interview questions](#20-interview-questions)

---

## 1. The Kubernetes network model

### 1.1 The problem with Docker-style networking

With plain Docker on one host, containers live on a private bridge network (`172.17.0.0/16`). To reach a container from outside the host you publish a port (`-p 8080:80`). Across several hosts this gets messy: port conflicts, NAT everywhere, and apps that report the wrong address to each other.

### 1.2 The rules Kubernetes requires

Kubernetes defines a simple, **flat** model. Every compliant network setup must give you:

1. **Every Pod gets its own IP address.** Containers in the Pod share it.
2. **All Pods can reach all other Pods** on any node, using their Pod IPs, **without NAT**. The IP a Pod sees for itself is the same IP others use to reach it.
3. **Agents on a node** (kubelet, system daemons) can reach all Pods on that node.

Analogy: Docker networking is like an office where each floor has private extension numbers and you need a receptionist (NAT) to connect calls between floors. Kubernetes gives every person a direct phone number that works from anywhere in the building.

Consequences:

- No port conflicts between Pods: two Pods can both listen on 8080 because they have different IPs.
- Apps work as they would on VMs: a Pod IP is a real, routable address inside the cluster.
- The model says nothing about **security**: by default everything can talk to everything. You restrict it with **NetworkPolicies** (section 15).

### 1.3 Four kinds of communication

| Communication | How it works |
|---|---|
| Container to container in the same Pod | `localhost` (shared network namespace) |
| Pod to Pod | Pod IP, made possible by the CNI plugin |
| Pod to Service | Service virtual IP or DNS name, translated by kube-proxy (or eBPF) |
| Outside world to Service | NodePort, LoadBalancer, Ingress, or Gateway |

### 1.4 The three IP ranges in a cluster

| Range | Used for | Example (EKS default style) |
|---|---|---|
| Node IPs | The machines themselves | VPC subnet, e.g. `10.0.0.0/16` |
| Pod IPs | One per Pod | With Amazon VPC CNI: **the same VPC subnets** as nodes. With overlay CNIs: a separate range such as `10.244.0.0/16` |
| Service IPs (ClusterIPs) | Virtual IPs for Services, never on any interface | e.g. `172.20.0.0/16` on EKS, `10.96.0.0/12` on kubeadm/kind |

When designing a VPC, these ranges must **not overlap** with each other or with networks you connect to (VPN to the office, peered VPCs, on-premises data centers). Overlaps cause mysterious routing failures that are painful to fix later.

---

## 2. CNI plugins

### 2.1 What a CNI plugin does

Kubernetes itself does not implement Pod networking. When a Pod is created, the container runtime calls the **CNI (Container Network Interface) plugin**, which:

1. creates a virtual network interface (a `veth` pair: one end inside the Pod, one end on the node),
2. allocates an IP for the Pod (**IPAM**, IP Address Management),
3. sets up routes so the Pod can reach other Pods on any node,
4. cleans up when the Pod is deleted.

Many CNI plugins also implement **NetworkPolicy** enforcement. Some do much more (observability, encryption, load balancing).

### 2.2 Two families: overlay vs native routing

**Overlay networks** wrap Pod packets inside node-to-node packets (VXLAN, Geneve, IP-in-IP). Pod IPs come from a separate range that the underlying network does not know about.

```text
 Pod A (10.244.1.5) on node-1 (10.0.1.10)  --->  Pod B (10.244.2.7) on node-2 (10.0.2.20)

 original packet:    [ src 10.244.1.5 | dst 10.244.2.7 | data ]
 on the wire:        [ src 10.0.1.10 | dst 10.0.2.20 | VXLAN [ src 10.244.1.5 | dst 10.244.2.7 | data ] ]
```

+ Works on any network. − A little overhead; Pod IPs are not visible to the rest of the VPC.

**Native routing (underlay)** gives Pods IPs that the underlying network already routes. The Amazon VPC CNI does this: Pod IPs are real VPC addresses.

+ No encapsulation, Pods reachable directly from the VPC (and from ALBs with IP targets), security groups can apply to Pods. − Uses up VPC IP addresses quickly.

### 2.3 Popular CNI plugins

| Plugin | Notes |
|---|---|
| **Amazon VPC CNI** (`aws-node` DaemonSet) | Default on EKS. Pods get secondary IPs from the node's ENIs (Elastic Network Interfaces). Supports NetworkPolicy natively (enable it in the add-on config). Supports security groups for Pods. |
| **Calico** | Very common. BGP routing or overlay; strong NetworkPolicy features, including its own extended policies. Can be used on EKS for policy only. |
| **Cilium** | eBPF-based (programs running inside the Linux kernel). Can replace kube-proxy, offers L7-aware policies, transparent encryption, and **Hubble** for network observability. Popular in modern clusters (GKE Dataplane V2 is built on it). |
| **Flannel** | Simple overlay. No NetworkPolicy support on its own. |
| **kindnet** | kind's default. Simple; recent versions support NetworkPolicies. |

### 2.4 Amazon VPC CNI details (important for EKS interviews)

- Each EC2 instance type supports a limited number of ENIs and IPs per ENI. This **limits how many Pods a node can run** (for example, an `m5.large` traditionally supports 29 Pods). This "max pods" value is set on the kubelet.
- **Prefix delegation**: instead of single IPs, the CNI assigns `/28` prefixes (16 IPs) to ENIs, greatly increasing Pods per node and speeding up IP allocation. Recommended for most clusters.
- **IP exhaustion**: with large clusters in small subnets you can run out of IPs, and new Pods get stuck in `ContainerCreating` with "failed to assign an IP address". Solutions: larger subnets, prefix delegation, or **custom networking** (Pods in a secondary CIDR such as `100.64.0.0/16`).
- **Security groups for Pods**: lets you attach an AWS security group to specific Pods (useful to allow only `payments-api` Pods into an RDS security group).
- **Network policies**: supported by the VPC CNI itself since 2023 (uses eBPF); turn on `enableNetworkPolicy` in the add-on configuration.

---

## 3. Why Services exist

Pods come and go, and each new Pod gets a new IP. If the `web` frontend called `payments-api` Pods by IP, it would break on every deploy. You need:

1. **A stable address** that never changes.
2. **Load balancing** across all healthy Pods.
3. **Automatic updates** when Pods are added, removed or become unready.

A **Service** provides all three. It is a stable virtual IP (the **ClusterIP**) and DNS name that forwards to the set of Pods matched by its **label selector**, considering only **ready** Pods.

Analogy: a Service is a company's main phone number. Callers dial one number; the switchboard forwards each call to whichever agent is available. Agents change shifts all day, but the public number never changes.

---

## 4. ClusterIP Services

`ClusterIP` is the default type. It is reachable **only from inside the cluster**. Use it for internal communication: web → API, API → database, API → Redis.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api
  namespace: payflow
spec:
  type: ClusterIP                      # default; can be omitted
  selector:
    app.kubernetes.io/name: payments-api
  ports:
    - name: http
      port: 80                         # the port clients use on the Service
      targetPort: http                 # the container port (name or number) on the Pods
      protocol: TCP
```

Ports explained:

- `port`: what clients connect to: `http://payments-api:80`.
- `targetPort`: where the Pod listens: `8080`. Using the **named** port (`http`) means you can change the container port later without changing the Service.
- `nodePort`: only for NodePort/LoadBalancer types (section 5).

```bash
kubectl get svc -n payflow
```

```text
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
payments-api   ClusterIP   10.96.142.17    <none>        80/TCP     3m
postgres       ClusterIP   None            <none>        5432/TCP   1d
```

How traffic flows:

```text
   Pod "web" (10.244.1.9)
        |
        | GET http://payments-api.payflow/api/payments
        | 1. DNS (CoreDNS): payments-api.payflow  ->  10.96.142.17  (ClusterIP)
        | 2. Packet to 10.96.142.17:80
        v
   kernel rules on web's node (programmed by kube-proxy)
        | 3. DNAT: pick one ready endpoint at random, rewrite destination
        |    10.96.142.17:80 -> 10.244.2.14:8080
        v
 +-------------------+   +-------------------+   +-------------------+
 | payments-api Pod  |   | payments-api Pod  |   | payments-api Pod  |
 | 10.244.1.12:8080  |   | 10.244.2.14:8080  |   | 10.244.3.5:8080   |
 +-------------------+   +-------------------+   +-------------------+
```

Key facts:

- The ClusterIP is **virtual**. You cannot ping it (ICMP is usually not handled). Test with `curl` or `nc` on the right port.
- Load balancing is per **connection**, not per request. With HTTP keep-alive or **gRPC** (long-lived HTTP/2 connections), one client can stick to one Pod for a long time, so load becomes uneven. For gRPC, use client-side load balancing via a headless Service, or a service mesh / L7 proxy.
- `sessionAffinity: ClientIP` makes connections from the same client IP go to the same Pod.
- `internalTrafficPolicy: Local` sends traffic only to endpoints on the same node (used for node-local agents).
- `trafficDistribution: PreferClose` (stable in recent versions) prefers endpoints in the same zone, which reduces cross-zone data transfer costs on AWS.

Testing a Service from inside the cluster:

```bash
kubectl run tmp --rm -it --image=curlimages/curl -n payflow -- sh
$ curl -s http://payments-api/healthz
ok
$ curl -s http://payments-api.payflow.svc.cluster.local/healthz
ok
```

---

## 5. NodePort Services

A **NodePort** Service opens the **same port on every node** (range 30000–32767 by default) and forwards it to the Service. It also gets a ClusterIP automatically.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api-nodeport
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: payments-api
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080        # optional; Kubernetes picks one if omitted
```

```text
  client ---> any node IP:30080 ---> kube-proxy rules ---> any payments-api Pod (maybe on another node)

  node-1 10.0.1.10:30080 --+
  node-2 10.0.2.20:30080 --+--> Service payments-api --> Pods
  node-3 10.0.3.30:30080 --+
```

Use cases: local clusters, bare-metal setups, or as the building block under a cloud load balancer. Rarely used directly in production because the ports are odd, nodes change, and you must open firewall rules to all nodes.

`externalTrafficPolicy`:

- `Cluster` (default): any node accepts and may forward to a Pod on another node (an extra hop, and the client source IP is replaced by the node IP via SNAT).
- `Local`: only nodes that run a Pod of the Service accept traffic, there is no extra hop, and the **client source IP is preserved**. Load balancers use health checks to skip nodes without Pods.

---

## 6. LoadBalancer Services

A **LoadBalancer** Service asks the cloud to create an external **load balancer** that forwards to the Service (through NodePorts, or directly to Pod IPs). It gets a ClusterIP and NodePort too.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api-public
  namespace: payflow
  annotations:
    # With the AWS Load Balancer Controller installed (recommended on EKS):
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: payments-api
  ports:
    - port: 443
      targetPort: 8080
```

```bash
kubectl get svc payments-api-public -n payflow
```

```text
NAME                  TYPE           CLUSTER-IP     EXTERNAL-IP                                                  PORT(S)         AGE
payments-api-public   LoadBalancer   10.96.20.140   k8s-payflow-paymenta-1a2b3c4d5e-123456.elb.us-east-1.amazonaws.com   443:31847/TCP   2m
```

On AWS:

- Without the AWS Load Balancer Controller, the legacy in-tree cloud provider creates a **Classic Load Balancer** (old; avoid).
- With the **AWS Load Balancer Controller** and the annotations above, you get a **Network Load Balancer (NLB)**, a layer 4 (TCP/UDP/TLS) load balancer, with **IP targets** (traffic goes straight to Pod IPs, no NodePort hop).
- On **EKS Auto Mode**, load balancing is built in; you select it with `spec.loadBalancerClass: eks.amazonaws.com/nlb`.

Cost and design note: **each LoadBalancer Service creates its own cloud load balancer**, which costs money (hourly + traffic). With 20 services, 20 NLBs. That is why for HTTP traffic you usually put **one Ingress or Gateway** in front of many services (section 12). LoadBalancer Services are mainly for non-HTTP TCP/UDP traffic, or for the ingress controller itself.

On local clusters the `EXTERNAL-IP` stays `<pending>` forever unless you use MetalLB, `minikube tunnel`, `cloud-provider-kind`, or k3d's built-in load balancer.

---

## 7. ExternalName and Services without selectors

### 7.1 ExternalName

An **ExternalName** Service is just a **DNS alias** (a CNAME record). No proxying, no ports, no load balancing.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-db
  namespace: payflow
spec:
  type: ExternalName
  externalName: payflow-prod.cluster-abc123xyz.us-east-1.rds.amazonaws.com
```

Apps connect to `payments-db:5432`, and DNS answers with a CNAME to the RDS endpoint. Benefit: the app configuration is the same in every environment. In dev, `payments-db` can be a normal Service pointing at an in-cluster Postgres; in prod, an ExternalName pointing at RDS.

Caveats: HTTP clients send the `Host` header with the alias name, and TLS certificate checks compare against the alias name, which can fail for HTTPS endpoints. For databases it usually works fine.

### 7.2 Services without selectors

A Service with **no selector** gets no automatic endpoints. You create the EndpointSlice yourself, for example to point at fixed IPs of a legacy server outside the cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy-ledger
spec:
  ports:
    - name: https
      port: 443
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-ledger-1
  labels:
    kubernetes.io/service-name: legacy-ledger     # links it to the Service
addressType: IPv4
ports:
  - name: https
    port: 443
endpoints:
  - addresses: ["10.20.5.15"]
  - addresses: ["10.20.5.16"]
```

---

## 8. Headless Services

A **headless Service** has `clusterIP: None`. There is no virtual IP and no kube-proxy load balancing. Instead, **DNS returns the IPs of the ready Pods directly**.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: payflow
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
```

Two main uses:

1. **StatefulSets**: each Pod gets its own DNS name, `<pod-name>.<service-name>.<namespace>.svc.cluster.local`, e.g. `postgres-0.postgres.payflow.svc.cluster.local`. Clients can address a specific member (like the primary).
2. **Client-side load balancing**: gRPC clients and database drivers that want the full list of backend IPs and balance themselves.

```bash
kubectl run dns --rm -it --image=busybox:1.36 -- nslookup postgres.payflow.svc.cluster.local
```

```text
Name:      postgres.payflow.svc.cluster.local
Address 1: 10.244.2.31 postgres-0.postgres.payflow.svc.cluster.local
```

Compare with a normal ClusterIP Service, where DNS returns the single virtual IP.

---

## 9. Endpoints and EndpointSlices

### 9.1 How a Service finds its Pods

The Service object only holds a selector. The actual list of Pod IPs and ports lives in separate objects:

- **Endpoints** (`v1`): the original API, one object per Service holding all addresses. It does not scale: a Service with 5,000 Pods means one huge object that is resent to every node on every change. The `v1` Endpoints API is **deprecated since Kubernetes 1.33** (it still works, but new tools should not rely on it).
- **EndpointSlices** (`discovery.k8s.io/v1`): the modern replacement. Endpoints are split into slices of up to 100 by default. Each slice includes per-endpoint **conditions** (`ready`, `serving`, `terminating`), the **zone** and the **node name**, which enables topology-aware routing.

The **EndpointSlice controller** watches Services and Pods and keeps the slices up to date. **kube-proxy**, ingress controllers and service meshes watch the slices to know where to send traffic.

```bash
kubectl get endpointslices -n payflow -l kubernetes.io/service-name=payments-api
```

```text
NAME                 ADDRESSTYPE   PORTS   ENDPOINTS                               AGE
payments-api-7hx2k   IPv4          8080    10.244.1.12,10.244.2.14,10.244.3.5      3d
```

```bash
kubectl describe endpointslice payments-api-7hx2k -n payflow
```

```text
Endpoints:
  - Addresses:  10.244.1.12
    Conditions:
      Ready:    true
      Serving:  true
      Terminating: false
    NodeName:   payflow-worker
    Zone:       <unset>
  ...
```

### 9.2 Why this is your first debugging step

If a Service "does not work", check its endpoints:

- **No endpoints at all**: the selector matches no Pods (typo, wrong labels), or the Pods are in another namespace.
- **Endpoints exist but are not ready**: Pods fail their readiness probe.
- **Endpoints have the wrong port**: `targetPort` does not match the container's listening port.

`kubectl get endpoints payments-api` still works too, with a deprecation warning on recent versions.

---

## 10. CoreDNS and service discovery

### 10.1 What CoreDNS does

**CoreDNS** is the cluster's DNS server. It runs as a Deployment (usually 2 replicas) in `kube-system`, behind a Service named `kube-dns` (the name is kept for compatibility). It watches Services and EndpointSlices and answers DNS queries for them. For other names (`api.stripe.com`, `sqs.us-east-1.amazonaws.com`) it forwards to the upstream resolver (on AWS, the VPC resolver).

The kubelet writes each Pod's `/etc/resolv.conf` to point at the `kube-dns` Service IP:

```bash
kubectl exec -it deploy/payments-api -n payflow -- cat /etc/resolv.conf
```

```text
search payflow.svc.cluster.local svc.cluster.local cluster.local ec2.internal
nameserver 10.96.0.10
options ndots:5
```

### 10.2 DNS names

| Record | Name format | Example |
|---|---|---|
| Service (A/AAAA) | `<service>.<namespace>.svc.<cluster-domain>` | `payments-api.payflow.svc.cluster.local` → ClusterIP |
| Headless Service | same name → all ready Pod IPs | `postgres.payflow.svc.cluster.local` |
| StatefulSet Pod | `<pod>.<service>.<namespace>.svc.<cluster-domain>` | `postgres-0.postgres.payflow.svc.cluster.local` |
| SRV records for named ports | `_<port-name>._<protocol>.<service>.<namespace>.svc...` | `_http._tcp.payments-api.payflow.svc.cluster.local` |

The cluster domain is `cluster.local` by default.

Thanks to the `search` list, inside namespace `payflow` you can use short names:

- `payments-api` → tries `payments-api.payflow.svc.cluster.local` first. Works.
- `postgres.payflow` → matches `postgres.payflow.svc.cluster.local`.
- From namespace `reporting`, you must use at least `payments-api.payflow`.

### 10.3 The `ndots:5` performance trap

`ndots:5` means: "if a name has **fewer than 5 dots**, try all search domains first before trying it as-is". So a lookup of `api.stripe.com` (2 dots) first tries:

```text
api.stripe.com.payflow.svc.cluster.local     -> NXDOMAIN
api.stripe.com.svc.cluster.local             -> NXDOMAIN
api.stripe.com.cluster.local                 -> NXDOMAIN
api.stripe.com.ec2.internal                  -> NXDOMAIN
api.stripe.com                               -> answer
```

Each is done for both IPv4 (A) and IPv6 (AAAA). That is up to 10 queries for one external name. Under load this can overload CoreDNS or hit AWS VPC resolver limits (1024 packets per second per ENI), causing timeouts.

Fixes:

- Use a fully qualified name with a trailing dot in config: `api.stripe.com.` (the dot means "absolute name, skip search").
- Lower `ndots` for the Pod:

```yaml
spec:
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

- Run **NodeLocal DNSCache** (a DaemonSet that caches DNS on each node).
- Scale CoreDNS (the EKS CoreDNS add-on supports autoscaling).

### 10.4 dnsPolicy

| dnsPolicy | Behavior |
|---|---|
| `ClusterFirst` (default) | Use CoreDNS; non-cluster names are forwarded upstream |
| `Default` | Use the node's DNS settings (not CoreDNS!). Confusingly, this is not the default. |
| `ClusterFirstWithHostNet` | For Pods with `hostNetwork: true` that still want cluster DNS |
| `None` | Use only what you put in `dnsConfig` |

### 10.5 Debugging DNS

```bash
kubectl run dnsutils --rm -it --image=registry.k8s.io/e2e-test-images/agnhost:2.39 -- sh
$ nslookup payments-api.payflow
$ nslookup kubernetes.default
$ nslookup google.com

kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get configmap coredns -n kube-system -o yaml     # the Corefile configuration
```

If `kubernetes.default` does not resolve, DNS itself is broken (CoreDNS down, or a NetworkPolicy blocks UDP/TCP 53). If only external names fail, look at the upstream forwarding. Full playbook in file 05.

---

## 11. kube-proxy modes

**kube-proxy** turns Service definitions into packet-forwarding rules on every node. It is not in the data path itself; the kernel does the forwarding.

| Mode | How it works | Notes |
|---|---|---|
| **iptables** | One chain of iptables rules per Service, random selection with probability rules | Long-time default. Rule updates get slow with tens of thousands of Services/endpoints. |
| **IPVS** | Kernel IP Virtual Server with hash tables and many balancing algorithms | Scaled better than iptables, but is now considered legacy and is being phased out in favor of nftables. |
| **nftables** | Uses the modern nftables framework | **GA since 1.33**. Faster updates and better scaling than iptables. Expected to become the default over time. |
| **kernelspace** | Windows nodes | |

**eBPF replacements**: Cilium (and the Amazon VPC CNI for policies) use eBPF, small programs loaded into the kernel. With Cilium's kube-proxy replacement, you remove kube-proxy entirely and Service load balancing happens in eBPF, which scales better and gives richer visibility.

Check the mode:

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep -i "proxier"
```

On EKS, kube-proxy is an add-on (managed by AWS) and you can choose its mode in the add-on configuration.

---

## 12. Ingress and ingress controllers

### 12.1 Why Ingress

You have a React frontend and an API, maybe more services later. You want:

- one public address (`app.payflow.example`, `api.payflow.example`),
- HTTPS with certificates,
- routing by host name and URL path,
- one load balancer instead of one per service.

A LoadBalancer Service is layer 4 (TCP). It cannot route by URL path or host. **Ingress** is a layer 7 (HTTP/HTTPS) routing object.

### 12.2 Ingress vs ingress controller

This difference is a common interview question:

- An **Ingress** is just a Kubernetes object: a set of routing **rules** ("host X, path Y → Service Z").
- An **ingress controller** is the software that **reads** Ingress objects and **implements** them: a reverse proxy running in the cluster (NGINX, Traefik, HAProxy, Envoy-based), or a controller that configures a cloud load balancer (AWS Load Balancer Controller → ALB).

**Without an ingress controller, Ingress objects do nothing.** Kubernetes does not ship one.

Analogy: the Ingress is the sign at the building entrance listing which company is on which floor. The ingress controller is the receptionist who reads the sign and walks each visitor to the right floor. A sign with no receptionist helps nobody.

### 12.3 An Ingress for PayFlow

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payflow
  namespace: payflow
spec:
  ingressClassName: nginx                 # which controller should handle this Ingress
  tls:
    - hosts:
        - app.payflow.example
        - api.payflow.example
      secretName: payflow-tls             # Secret holding the certificate and key
  rules:
    - host: app.payflow.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
    - host: api.payflow.example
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

`pathType`:

- `Prefix`: matches by path segments: `/api` matches `/api` and `/api/payments`, not `/apix`.
- `Exact`: only that exact path.
- `ImplementationSpecific`: up to the controller (avoid for portability).

Older YAML used the annotation `kubernetes.io/ingress.class: nginx`. Use the field `spec.ingressClassName` instead. An **IngressClass** object names the controller; one can be marked as the cluster default.

### 12.4 The Ingress flow

```text
                     Internet
                        |
                        v
          DNS: app.payflow.example, api.payflow.example -> load balancer
                        |
                        v
          +--------------------------------+
          | Cloud load balancer (NLB)       |   created by a LoadBalancer Service
          +--------------------------------+   in front of the ingress controller
                        |
                        v
          +--------------------------------+
          | Ingress controller Pods         |   e.g. NGINX/Envoy reverse proxy,
          | (TLS termination, routing)      |   configured from Ingress objects
          +--------------------------------+
               |                      |
   Host: app.payflow.example   Host: api.payflow.example
               v                      v
      Service "web" (ClusterIP)   Service "payments-api" (ClusterIP)
               |                      |
          web Pods                payments-api Pods
```

Note: most in-cluster controllers send traffic **directly to Pod IPs** read from EndpointSlices, skipping the Service's ClusterIP, so they can do smarter load balancing and session affinity.

### 12.5 Ingress controller options in 2026

**The NGINX situation (important and version-dependent):**

- **ingress-nginx** (`kubernetes/ingress-nginx`) is the community controller that most tutorials use. In November 2025, Kubernetes SIG Network announced its **retirement**: best-effort maintenance ended in **March 2026**, after which there are no new releases or security fixes. Existing installs keep working, but running an unmaintained internet-facing proxy is a security risk. New projects should not choose it, and existing users should plan a migration.
- **NGINX Ingress Controller by F5/NGINX** (`nginxinc/kubernetes-ingress`) is a **different** product with a different annotation set, still maintained. F5 also offers **NGINX Gateway Fabric** for the Gateway API.
- In interviews, knowing that "ingress-nginx" and "NGINX Ingress Controller" are two different projects, and that ingress-nginx was retired, shows you are current.

**Other options:**

| Controller | Notes |
|---|---|
| **AWS Load Balancer Controller** | Creates an **ALB** (Application Load Balancer) per Ingress (or shares one via `group.name`). Traffic goes from the ALB straight to Pod IPs. Integrates with ACM certificates, WAF, Cognito/OIDC auth. Also creates NLBs for LoadBalancer Services. Recent versions support the Gateway API too. Very common on EKS. |
| **Traefik** | Popular, easy, default in k3s/k3d. Supports Ingress and Gateway API. |
| **HAProxy Ingress**, **Kong**, **Contour**, **Emissary** | Other proxies, some API-gateway oriented. |
| **Envoy Gateway**, **Istio**, **Cilium**, **NGINX Gateway Fabric** | Gateway API implementations (section 14). |

The Ingress **API itself** is stable (GA) and not going away, but it is **frozen**: new features go into the Gateway API.

### 12.6 AWS Load Balancer Controller Ingress example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payflow
  namespace: payflow
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip                     # route to Pod IPs directly
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/abcd-1234
    alb.ingress.kubernetes.io/healthcheck-path: /ready
    alb.ingress.kubernetes.io/group.name: payflow                  # share one ALB across several Ingresses
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:us-east-1:123456789012:regional/webacl/payflow/xyz
spec:
  ingressClassName: alb
  rules:
    - host: api.payflow.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: payments-api
                port:
                  number: 80
```

With the ALB, **TLS is terminated at the ALB** using an **ACM (AWS Certificate Manager)** certificate, which AWS renews automatically. You do not need cert-manager for this path. DNS records can be created automatically by **ExternalDNS**, a controller that watches Ingresses/Services and writes Route 53 records.

ALB health checks hit your Pods directly (with `target-type: ip`). Make sure the health check path returns 200 and that security groups allow the ALB to reach the Pods.

### 12.7 Useful NGINX-family Ingress annotations (community ingress-nginx syntax)

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"         # allow bigger uploads (default 1m -> 413 errors)
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2            # with regex paths
    nginx.ingress.kubernetes.io/limit-rps: "20"                # basic rate limiting
```

Annotations are controller-specific. If you switch controllers, they do not carry over. That lack of portability is one reason the Gateway API exists.

---

## 13. TLS with cert-manager

### 13.1 What cert-manager does

**cert-manager** is a controller that obtains and **renews** TLS certificates automatically and stores them in Kubernetes Secrets. It supports **Let's Encrypt** (free, via the ACME protocol), private CAs, HashiCorp Vault, AWS Private CA (via a plug-in) and self-signed certificates.

Key objects:

- **Issuer** (namespaced) / **ClusterIssuer** (cluster-wide): who issues the certificates and how.
- **Certificate**: "I want a certificate for these hosts, stored in this Secret." cert-manager creates and renews it (by default 30 days before expiry for Let's Encrypt's 90-day certs).

### 13.2 Install

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true
```

### 13.3 A Let's Encrypt ClusterIssuer (HTTP-01 challenge)

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform-team@payflow.example
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx    # or the class of your controller
```

How HTTP-01 works: Let's Encrypt asks "prove you control `api.payflow.example`". cert-manager creates a temporary route serving a token at `http://api.payflow.example/.well-known/acme-challenge/<token>`. Let's Encrypt fetches it over the internet. Success = certificate issued. So the host must be publicly reachable on port 80.

**DNS-01** challenge: cert-manager creates a TXT record in your DNS (Route 53, Cloudflare...). Use it for **wildcard** certificates (`*.payflow.example`) or for hosts that are not publicly reachable.

Tip: use the Let's Encrypt **staging** server (`https://acme-staging-v02.api.letsencrypt.org/directory`) while testing. Production has strict rate limits.

### 13.4 Request a certificate with an Ingress annotation

The simplest way: annotate the Ingress, and cert-manager's ingress-shim creates the Certificate for you.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payflow
  namespace: payflow
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.payflow.example]
      secretName: payflow-api-tls        # cert-manager creates and renews this Secret
  rules:
    - host: api.payflow.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: payments-api, port: { number: 80 } }
```

Check progress:

```bash
kubectl get certificate -n payflow
kubectl describe certificate payflow-api-tls -n payflow
kubectl get certificaterequest,order,challenge -n payflow
```

```text
NAME              READY   SECRET            AGE
payflow-api-tls   True    payflow-api-tls   2m
```

If `READY` stays `False`, describe the `Challenge`: usually DNS does not point at the load balancer yet, port 80 is blocked, or the solver's ingress class is wrong.

The TLS Secret has type `kubernetes.io/tls` with the keys `tls.crt` and `tls.key`. You can also create one by hand:

```bash
kubectl create secret tls payflow-api-tls --cert=fullchain.pem --key=privkey.pem -n payflow
```

---

## 14. Gateway API

### 14.1 Why a new API?

Ingress has limits that hurt in real projects:

- It only covers HTTP host/path routing. Header matching, traffic splitting (canary), redirects, rewrites, timeouts, TCP/UDP/gRPC routes are all done with **controller-specific annotations**, which are not portable and are easy to get wrong.
- One object mixes concerns: the platform team owns the load balancer and certificates, but app teams own the routes. With Ingress, both edit the same kind of object.

The **Gateway API** (`gateway.networking.k8s.io`) is the official successor, created by Kubernetes SIG Network. Its core resources reached **GA (v1) in October 2023**, and it has kept adding features since. It is installed as CRDs (often bundled with the implementation). Most major controllers implement it: Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, Traefik, Kong, Contour, GKE, and the AWS Load Balancer Controller in recent versions. For new clusters in 2026, the Gateway API is the recommended choice; Ingress is stable but frozen.

### 14.2 Role-oriented resources

```text
  Infrastructure provider     GatewayClass   "which implementation" (like IngressClass)
          |
  Platform / cluster ops      Gateway        "a load balancer with listeners: ports, hostnames, TLS"
          |
  Application developers      HTTPRoute / GRPCRoute / TLSRoute / TCPRoute
                              "send these requests to my Services"
```

| Resource | Who owns it | What it says |
|---|---|---|
| `GatewayClass` | Infrastructure provider | Which controller implements Gateways of this class |
| `Gateway` | Platform team | Listeners (port 443, hostname `*.payflow.example`, TLS cert), and which namespaces may attach routes |
| `HTTPRoute` | App team | Match rules (path, headers, query params, method) → backends, with weights, filters (redirects, header changes, rewrites), timeouts |
| `GRPCRoute` | App team | gRPC service/method routing (GA) |
| `ReferenceGrant` | Owner of the target namespace | Allows a route in one namespace to refer to a Service or Secret in another |

### 14.3 Example

The platform team creates a shared Gateway in the `infra` namespace:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: infra
spec:
  gatewayClassName: envoy            # e.g. Envoy Gateway; use the class your implementation provides
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.payflow.example"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: wildcard-payflow-tls     # cert-manager can create this (it supports Gateway API)
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"       # only labelled namespaces may attach routes
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
```

The PayFlow team attaches routes from its own namespace (labelled `gateway-access: "true"`):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: payments-api
  namespace: payflow
spec:
  parentRefs:
    - name: public
      namespace: infra
      sectionName: https
  hostnames: ["api.payflow.example"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /v2
      backendRefs:
        - name: payments-api-v2
          port: 80
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:                       # weighted split: built-in canary, no annotations
        - name: payments-api
          port: 80
          weight: 90
        - name: payments-api-canary
          port: 80
          weight: 10
      timeouts:
        request: 10s
```

An HTTP → HTTPS redirect is a standard filter:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: redirect-to-https
  namespace: infra
spec:
  parentRefs:
    - name: public
      sectionName: http
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```

Check status:

```bash
kubectl get gatewayclass
kubectl get gateway -n infra
kubectl get httproute -n payflow
kubectl describe httproute payments-api -n payflow     # look at status.parents[].conditions: Accepted, ResolvedRefs
```

### 14.4 Ingress vs Gateway API summary

| | Ingress | Gateway API |
|---|---|---|
| Status | GA, frozen | GA (core), actively developed |
| Protocols | HTTP/HTTPS | HTTP, HTTPS, gRPC, TLS, TCP, UDP (some still experimental) |
| Advanced routing | Annotations, per controller | Standard fields: headers, weights, redirects, rewrites, mirroring, timeouts |
| Role separation | One object | GatewayClass / Gateway / Routes |
| Cross-namespace | Limited | Explicit and controlled (allowedRoutes, ReferenceGrant) |
| Service mesh | No | Yes (GAMMA initiative: routes attached to Services for east-west traffic) |

Migration helper: the **ingress2gateway** tool converts Ingress manifests to Gateway API resources.

---

## 15. NetworkPolicies

### 15.1 Why

By default **every Pod can talk to every other Pod** in the cluster, across namespaces. If an attacker compromises the React frontend's NGINX container, they can connect straight to Postgres. In fintech (PCI DSS, SOC 2), you are expected to **segment** the network: only the API may reach the database.

A **NetworkPolicy** is a firewall rule for Pods, written with label selectors.

Important: NetworkPolicies are **enforced by the CNI plugin**. If your CNI does not support them (plain Flannel), the objects are accepted but **silently do nothing**. On EKS, enable network policy in the Amazon VPC CNI add-on, or use Calico or Cilium.

### 15.2 How the rules work

- A policy **selects** Pods with `podSelector` (in its own namespace). An empty selector `{}` means all Pods in the namespace.
- `policyTypes` says whether it controls `Ingress` (incoming), `Egress` (outgoing), or both.
- As soon as **any** policy selects a Pod for a direction, that direction becomes **deny by default** for that Pod, and only traffic **allowed by some policy** is permitted.
- Policies are **additive** (a union of allows). There is no "deny" rule in the standard API, and order does not matter.
- Rules are **stateful**: if a connection is allowed in one direction, the reply packets are allowed automatically.
- Sources/destinations can be `podSelector`, `namespaceSelector`, both combined, or `ipBlock` (CIDR ranges).

### 15.3 Step 1: default deny in the namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: payflow
spec:
  podSelector: {}               # every Pod in payflow
  policyTypes:
    - Ingress
    - Egress
```

Now nothing in `payflow` can send or receive traffic, including DNS. Next, open exactly what is needed.

### 15.4 Step 2: allow DNS for everyone

Without this, every app breaks with "could not resolve host":

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: payflow
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system     # automatic label on every namespace
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### 15.5 Step 3: ingress controller → web and API

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-ingress-controller
  namespace: payflow
spec:
  podSelector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: ["web", "payments-api"]
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-system    # where your ingress/gateway controller runs
      ports:
        - protocol: TCP
          port: 8080
```

(With the AWS Load Balancer Controller in IP mode, traffic comes from the ALB's IPs in the VPC, not from a Pod. You would allow the VPC subnet CIDR with `ipBlock`, or rely on security groups for Pods.)

### 15.6 Step 4: API → Postgres, and only the API

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-api
  namespace: payflow
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values: ["payments-api", "worker"]
      ports:
        - protocol: TCP
          port: 5432
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress
  namespace: payflow
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: payments-api
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:                                   # external HTTPS (payment provider, AWS APIs)
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 169.254.169.254/32          # block the EC2 instance metadata service
      ports:
        - protocol: TCP
          port: 443
```

### 15.7 The AND vs OR trap

This is the most common NetworkPolicy bug. Compare:

```yaml
# (A) ONE element with both selectors = AND
# "Pods labelled role=client IN namespaces labelled team=payflow"
ingress:
  - from:
      - namespaceSelector:
          matchLabels: { team: payflow }
        podSelector:
          matchLabels: { role: client }

# (B) TWO elements = OR
# "ANY Pod in namespaces labelled team=payflow, OR Pods labelled role=client in THIS namespace"
ingress:
  - from:
      - namespaceSelector:
          matchLabels: { team: payflow }
      - podSelector:
          matchLabels: { role: client }
```

One dash makes a big security difference. Read policies carefully.

### 15.8 Testing policies

```bash
# Should succeed (API -> Postgres)
kubectl exec -it deploy/payments-api -n payflow -- nc -zv postgres 5432

# Should fail (web -> Postgres)
kubectl exec -it deploy/web -n payflow -- nc -zv -w 3 postgres 5432
# nc: postgres (10.96.33.4:5432): Operation timed out
```

Blocked connections usually **time out** (packets dropped) rather than being refused. Tools: Cilium's **Hubble** shows dropped flows with the reason; Calico has flow logs; the online **NetworkPolicy editor** (by Isovalent/Cilium) helps visualize policies.

### 15.9 Beyond the standard API

- Standard NetworkPolicies are **L3/L4** (IPs and ports). They cannot say "allow `GET /api/payments` only" or "allow egress to `api.stripe.com`" by DNS name.
- **Cilium** (`CiliumNetworkPolicy`) and **Calico** add L7 rules, DNS/FQDN-based egress rules, global (cluster-wide) policies and explicit deny rules.
- Kubernetes SIG Network is working on **AdminNetworkPolicy** / cluster-wide policy APIs for cluster administrators (check your CNI's support; it is still evolving).

---

## 16. Service mesh basics

### 16.1 What a service mesh is

A **service mesh** is an infrastructure layer that handles service-to-service ("east-west") communication for you. Classic architecture: a **proxy** (usually **Envoy**, or Linkerd's Rust proxy) is placed next to every Pod as a sidecar. All traffic in and out of the Pod goes through it. A **control plane** (istiod, Linkerd control plane) configures all proxies.

```text
   +----------------- Pod: web ----------------+        +------------- Pod: payments-api -----------+
   |  [ web container ] -> [ proxy (Envoy) ] ===|= mTLS =|=> [ proxy (Envoy) ] -> [ api container ]  |
   +--------------------------------------------+        +-------------------------------------------+
                         ^                                          ^
                         |      configuration, certificates        |
                         +------------ mesh control plane ---------+
```

What you get, without changing application code:

- **mTLS (mutual TLS)**: every connection between services is encrypted, and **both sides prove their identity** with certificates. The mesh issues and rotates these certificates automatically. This is a big compliance win (encryption in transit inside the cluster, zero-trust).
- **Identity-based authorization**: "only the `payments-api` service account may call the `ledger` service, and only `POST /entries`".
- **Traffic management**: retries, timeouts, circuit breaking, canary splits by percentage or header, fault injection for testing.
- **Observability**: golden metrics (request rate, error rate, latency) and distributed tracing headers for every service pair.

### 16.2 The main options in 2026

| Mesh | Notes |
|---|---|
| **Istio** | Most features. Two data plane modes: classic **sidecar** mode, and **ambient mode** (GA since Istio 1.24, late 2024), which removes per-Pod sidecars: a per-node **ztunnel** handles L4 and mTLS, and optional **waypoint proxies** handle L7 policy. Ambient mode reduces resource use and operational pain. |
| **Linkerd** | Simpler, lightweight Rust micro-proxy, mTLS on by default, easy to run. Note that stable release artifacts are now distributed by Buoyant (the company behind it), with open-source edge releases. |
| **Cilium Service Mesh** | Uses eBPF and per-node Envoy, no sidecars; mTLS via its own mechanism. |
| **AWS App Mesh** | **Discontinued** (AWS ended support in September 2026). AWS points users to **Amazon VPC Lattice** or ECS Service Connect. Do not start new work on it. |

### 16.3 When NOT to use a service mesh

A mesh adds a lot of moving parts: more CPU and memory (especially with sidecars), more latency per hop (usually small), a complex control plane to upgrade, and new failure modes ("is it my app or the mesh?"). Do not add one if:

- you have a handful of services and one team,
- your only need is "encrypt traffic": consider whether TLS in the app, the CNI's transparent encryption (Cilium WireGuard/IPsec), or AWS-level encryption is enough,
- your only need is "retries and timeouts": libraries (Polly in .NET, `got`/`axios-retry` in Node) are simpler,
- the team is still learning Kubernetes basics.

Consider one when you have many services across teams, strict zero-trust/mTLS requirements, and need uniform traffic control and observability that you cannot get from each app. A good interview answer is: "I would start without a mesh, use NetworkPolicies and good app-level timeouts and retries, and adopt a mesh (likely Istio ambient or Linkerd) when the number of services and the security requirements justify the operational cost."

---

## 17. Putting it together: PayFlow traffic flow

```text
User browser
   |
   | 1. DNS: app.payflow.example / api.payflow.example -> ALB (Route 53 record created by ExternalDNS)
   v
AWS ALB  (TLS with ACM certificate, WAF rules)            <- created by AWS Load Balancer Controller
   |                                                          from an Ingress or Gateway/HTTPRoute
   | 2. host/path routing, target-type ip
   v
+------------------- EKS cluster, namespace payflow ------------------------------------------+
|                                                                                              |
|   web Pods (NGINX serving React build)        payments-api Pods (Node.js / ASP.NET Core)     |
|        ^                                           |        |                                |
|        |                                           |        | 3. DNS: postgres -> ClusterIP  |
|   static files; the browser calls                  |        v    (or ExternalName -> RDS)    |
|   api.payflow.example directly                     |     postgres (StatefulSet, dev only)     |
|                                                    |                                         |
|                                                    | 4. enqueue jobs (SQS)                    |
|                                                    v                                         |
|                                               worker Pods  --> SES / payment provider (HTTPS)|
|                                                                                              |
|   NetworkPolicies: default deny; allow DNS; ALB subnets -> web/api :8080;                    |
|                    api/worker -> postgres :5432; api/worker -> 443 egress                    |
+----------------------------------------------------------------------------------------------+
```

---

## 18. Common mistakes

1. **Service selector does not match Pod labels**: Service exists, no endpoints, connection refused or timeout. Check EndpointSlices first.
2. **`targetPort` wrong**: endpoints exist but connections are refused. It must match the port the app listens on.
3. **App listens on `127.0.0.1`** inside the container: only reachable from inside the Pod. Bind to `0.0.0.0` (Node: `app.listen(8080, '0.0.0.0')`; ASP.NET Core: `ASPNETCORE_HTTP_PORTS=8080` binds all interfaces by default).
4. **Trying to ping a ClusterIP**: it is virtual; use curl/nc on the port.
5. **Creating an Ingress without an ingress controller**, or with the wrong `ingressClassName`: nothing happens, no address assigned.
6. **One LoadBalancer Service per microservice**: expensive. Use one Ingress/Gateway.
7. **Choosing the retired community ingress-nginx for a new 2026 project**: no more security fixes. Pick a maintained controller or the Gateway API.
8. **Default deny without allowing DNS**: every app breaks with name resolution errors.
9. **NetworkPolicies on a CNI that ignores them**: false sense of security. Test that blocked traffic is really blocked.
10. **AND/OR confusion** in NetworkPolicy `from` blocks.
11. **gRPC behind a ClusterIP Service**: all traffic sticks to one Pod. Use headless + client-side balancing or an L7 proxy/mesh.
12. **`ndots:5` with heavy external calls**: DNS timeouts under load.
13. **VPC IP exhaustion on EKS**: Pods stuck in ContainerCreating. Plan subnets, use prefix delegation.
14. **Overlapping CIDRs** between Pod, Service, VPC and on-prem networks.
15. **Large uploads fail with 413** behind an NGINX-based controller: raise the body size limit.

---

## 19. Key takeaways

- The Kubernetes network model is flat: **every Pod has its own IP and can reach every other Pod without NAT**. CNI plugins implement it; the **Amazon VPC CNI** gives Pods real VPC IPs.
- A **Service** gives a stable virtual IP and DNS name in front of the **ready** Pods matching its selector. Types: **ClusterIP** (internal), **NodePort** (port on every node), **LoadBalancer** (cloud LB), **ExternalName** (DNS alias), **headless** (`clusterIP: None`, DNS returns Pod IPs).
- **EndpointSlices** hold the actual Pod addresses; the old Endpoints API is deprecated since 1.33. No endpoints = selector or readiness problem.
- **CoreDNS** resolves `<svc>.<ns>.svc.cluster.local`. Watch out for `ndots:5`.
- **kube-proxy** programs iptables, IPVS or **nftables** (GA 1.33) rules; Cilium can replace it with eBPF.
- **Ingress** is L7 routing rules; an **ingress controller** implements them. The community **ingress-nginx** was retired in March 2026; prefer maintained controllers and the **Gateway API** (GatewayClass, Gateway, HTTPRoute) for new work. On EKS, the **AWS Load Balancer Controller** creates ALBs/NLBs with IP targets.
- **cert-manager** automates certificates (Let's Encrypt HTTP-01/DNS-01); on AWS ALBs you typically use **ACM** instead.
- **NetworkPolicies** are additive allow-lists enforced by the CNI. Start with default deny, allow DNS, then allow each required flow. Beware AND vs OR.
- A **service mesh** adds mTLS, L7 traffic control and observability, at real operational cost. Adopt it when the scale and security needs justify it.

---

## 20. Interview questions

**1. Describe the Kubernetes networking model.**
Every Pod gets its own IP address, all Pods can communicate with all other Pods across nodes without NAT, and node agents can reach Pods on their node. Containers inside a Pod share the network namespace and talk over localhost. The model is implemented by a CNI plugin and does not include any isolation by default; NetworkPolicies add that.

**2. What does a CNI plugin do, and which one does EKS use?**
A CNI plugin creates the Pod's network interface, allocates its IP and sets up routing so Pods can reach each other; many also enforce NetworkPolicies. EKS uses the Amazon VPC CNI by default, which assigns real VPC IP addresses to Pods from the node's ENIs. That makes Pods directly routable in the VPC but consumes subnet IPs, so prefix delegation and subnet sizing matter.

**3. Why do we need Services?**
Pods are ephemeral and change IPs whenever they are recreated. A Service provides a stable virtual IP and DNS name and load-balances across the ready Pods matched by its selector, updating automatically as Pods come and go.

**4. Explain the Service types.**
ClusterIP exposes the Service on an internal virtual IP only. NodePort additionally opens a port (30000–32767) on every node. LoadBalancer additionally provisions an external cloud load balancer. ExternalName returns a DNS CNAME to an external name without proxying. A headless Service (`clusterIP: None`) has no virtual IP and DNS returns the Pod IPs directly.

**5. What is a headless Service used for?**
It gives StatefulSet Pods stable individual DNS names like `postgres-0.postgres.ns.svc.cluster.local`, and it lets clients that do their own load balancing, such as gRPC clients or database drivers, get the full list of Pod IPs from DNS.

**6. What are EndpointSlices?**
They are the objects that hold the actual IP addresses, ports and readiness conditions of the Pods behind a Service, split into chunks of about 100 endpoints for scalability. They replaced the single Endpoints object per Service, which is deprecated since 1.33. kube-proxy, ingress controllers and meshes watch them to route traffic.

**7. How does service discovery work in Kubernetes?**
CoreDNS watches Services and serves DNS records like `<service>.<namespace>.svc.cluster.local`. Each Pod's resolv.conf points at CoreDNS and contains search domains, so a Pod can use just `payments-api` in its own namespace or `payments-api.payflow` from another. Environment variables for Services also exist but are legacy and only cover Services created before the Pod.

**8. What does `ndots:5` mean, and why might it hurt performance?**
Names with fewer than five dots are first tried with every search domain appended before being tried as-is. An external lookup such as `api.stripe.com` can therefore cause several failing queries, for both A and AAAA records, before the real answer. Under load that can overload CoreDNS or hit VPC DNS limits; fixes include trailing-dot FQDNs, lowering ndots per Pod, and NodeLocal DNSCache.

**9. How does kube-proxy work?**
It runs on every node, watches Services and EndpointSlices, and programs kernel rules in iptables, IPVS or nftables mode so that traffic to a Service's ClusterIP and port is DNATed to one of the ready Pod endpoints. It is not a userspace proxy in the data path. Cilium can replace it entirely with eBPF.

**10. What is the difference between an Ingress and an ingress controller?**
An Ingress is a Kubernetes object that declares HTTP routing rules by host and path, plus TLS settings. An ingress controller is the software that watches Ingress objects and implements them, either as an in-cluster reverse proxy or by configuring a cloud load balancer such as an AWS ALB. Without a controller, Ingress objects have no effect.

**11. What is the status of ingress-nginx, and what would you use instead?**
The community kubernetes/ingress-nginx project was retired by SIG Network, with maintenance ending in March 2026, so it no longer gets security fixes. For new work I would use the Gateway API with a maintained implementation such as Envoy Gateway, Cilium, Istio, Traefik or NGINX Gateway Fabric, or on EKS the AWS Load Balancer Controller with ALBs. F5's NGINX Ingress Controller is a separate, still-maintained product.

**12. What is the Gateway API, and why is it replacing Ingress?**
It is the newer, GA Kubernetes API for traffic routing, split into GatewayClass, Gateway and Route resources (HTTPRoute, GRPCRoute and others). It standardizes features that Ingress left to controller-specific annotations, such as header matching, weighted traffic splitting, redirects, rewrites and timeouts. It also separates platform and application responsibilities and supports controlled cross-namespace routing.

**13. How do you get TLS certificates for an Ingress?**
With cert-manager, I create a ClusterIssuer for Let's Encrypt and annotate the Ingress with `cert-manager.io/cluster-issuer`. cert-manager then solves an HTTP-01 or DNS-01 challenge, stores the certificate in the referenced TLS Secret and renews it automatically. On AWS with an ALB, I would usually use an ACM certificate referenced by annotation, and AWS handles renewal.

**14. What is a NetworkPolicy, and how does it behave?**
It is a Pod-level firewall rule using label selectors, namespace selectors and IP blocks for ingress and egress. When any policy selects a Pod for a direction, everything in that direction is denied except what some policy allows; policies are additive and stateful. They only work if the CNI plugin enforces them.

**15. You apply a default-deny policy and all apps break. Why?**
Egress to DNS is now blocked, so nothing can resolve names. You must explicitly allow UDP and TCP port 53 to the CoreDNS Pods in kube-system, then allow each required application flow.

**16. Explain the difference between one `from` element with namespaceSelector and podSelector, and two separate elements.**
A single element containing both selectors is an AND: Pods matching the podSelector inside namespaces matching the namespaceSelector. Two separate list elements are an OR: any Pod in matching namespaces, or matching Pods in the policy's own namespace. The difference is one YAML dash, and it can open far more access than intended.

**17. What is a service mesh, and what is mTLS?**
A service mesh is an infrastructure layer of proxies (sidecars or per-node proxies) plus a control plane that manages service-to-service traffic, providing retries, timeouts, traffic splitting, observability and security. mTLS is mutual TLS: both client and server present certificates, so the traffic is encrypted and both identities are verified. The mesh issues and rotates these certificates automatically.

**18. When would you not use a service mesh?**
When there are few services or teams, when the only need is encryption or retries that simpler tools cover, or when the team lacks the capacity to operate it. A mesh adds resource overhead, latency, upgrade work and new failure modes, so it should be justified by scale or strict zero-trust requirements.

**19. How do LoadBalancer Services work on EKS?**
With the AWS Load Balancer Controller installed and annotations such as `aws-load-balancer-type: external` and `nlb-target-type: ip`, the controller creates a Network Load Balancer that sends traffic directly to Pod IPs. Without it, the legacy in-tree provider creates a Classic Load Balancer that targets NodePorts. EKS Auto Mode has its own built-in load balancer class.

**20. A Service is not reachable. How do you debug it?**
Check that the Service exists in the right namespace and its selector matches the Pod labels, then check its EndpointSlices for ready endpoints. Verify that targetPort matches the container port and that the app binds to 0.0.0.0. Test from a debug Pod with curl to the Service name and directly to a Pod IP, check DNS resolution, and check NetworkPolicies, Ingress or Gateway status and cloud security groups.

**21. Why might gRPC traffic be unbalanced behind a ClusterIP Service?**
kube-proxy balances per connection, and gRPC uses long-lived HTTP/2 connections that multiplex many requests. Each client keeps sending to the one Pod it first connected to. The fixes are client-side load balancing via a headless Service, an L7 proxy or service mesh that balances per request, or periodic connection recycling.

**22. What is `externalTrafficPolicy: Local`?**
It makes NodePort and LoadBalancer traffic go only to Pods on the node that received it. That removes the extra hop and preserves the client source IP, and load balancer health checks skip nodes without local Pods. The trade-off is that load can be uneven if Pods are unevenly distributed across nodes.

