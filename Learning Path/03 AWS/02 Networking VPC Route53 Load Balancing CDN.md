# 02 - Networking: VPC, Route 53, Load Balancing and CDN

## What you will learn

- What a VPC is, and how to plan its IP addresses with CIDR notation (explained from zero).
- Public vs private subnets and what actually makes a subnet "public".
- Route tables, the Internet Gateway and the NAT Gateway, and how traffic really flows.
- Security groups vs network ACLs (stateful vs stateless), with examples.
- VPC endpoints: gateway endpoints vs interface endpoints (PrivateLink), and why they save money and improve security.
- Connecting VPCs and offices: VPC peering, Transit Gateway, Site-to-Site VPN, Direct Connect.
- Route 53: DNS basics, record types, alias records, routing policies and health checks.
- Elastic Load Balancing: ALB vs NLB vs GWLB, listeners, target groups, path and host routing, TLS with ACM.
- CloudFront: caching, origins, Origin Access Control for S3, and cache behaviours.
- A standard three-tier VPC design you can draw in any interview.

## Table of contents

1. Networking basics you need first
2. CIDR made simple
3. What is a VPC?
4. Subnets: public and private
5. Route tables
6. Internet Gateway
7. NAT Gateway
8. Security groups
9. Network ACLs
10. Security groups vs NACLs
11. VPC endpoints (gateway and interface / PrivateLink)
12. Connecting networks: peering, Transit Gateway, VPN, Direct Connect
13. VPC Flow Logs and troubleshooting
14. Route 53 (DNS)
15. Elastic Load Balancing: ALB, NLB, GWLB
16. TLS certificates with ACM
17. CloudFront (CDN)
18. Global Accelerator (briefly)
19. The standard three-tier VPC design
20. Common mistakes and cost traps
21. Key takeaways
22. Interview questions with model answers

---

## 1. Networking basics you need first

You do not need to be a network engineer, but you need these words.

- **IP address**: the address of a machine on a network, like `10.0.1.25`. IPv4 addresses have 4 numbers from 0 to 255 (32 bits total). IPv6 addresses are longer (128 bits), like `2001:db8::1`.
- **Private IP ranges** (defined in RFC 1918): addresses that are not routable on the public internet. You use them inside your networks:
  - `10.0.0.0` to `10.255.255.255` (`10.0.0.0/8`)
  - `172.16.0.0` to `172.31.255.255` (`172.16.0.0/12`)
  - `192.168.0.0` to `192.168.255.255` (`192.168.0.0/16`)
- **Public IP**: reachable on the internet. AWS charges for public IPv4 addresses (including Elastic IPs and the public IPs of instances), so do not give public IPs to things that do not need them.
- **Port**: a numbered "door" on a machine for a specific service: 443 (HTTPS), 80 (HTTP), 22 (SSH), 3389 (RDP), 1433 (SQL Server), 3306 (MySQL), 5432 (PostgreSQL), 6379 (Redis).
- **Protocol**: TCP (reliable, connection-based, used by HTTP and databases), UDP (fast, no connection, used by DNS and video), ICMP (ping).
- **Route**: a rule "to reach addresses X, send packets to Y".
- **Gateway**: a device that connects one network to another.
- **DNS**: turns names (`api.sbfe.org`) into IP addresses.
- **Ephemeral ports**: when your browser connects to a server on port 443, the reply goes back to a random high port on your machine (for example 1024-65535). This matters for NACLs.

## 2. CIDR made simple

**CIDR (Classless Inter-Domain Routing)** notation describes a range of IP addresses: `10.0.0.0/16`.

The number after the slash says **how many bits are fixed** (the network part). The rest can vary (the host part). An IPv4 address has 32 bits.

- `/16` means 16 bits fixed, 32 - 16 = 16 bits free -> 2^16 = **65,536 addresses**.
- `/24` means 24 bits fixed, 8 bits free -> 2^8 = **256 addresses**.
- `/28` means 28 bits fixed, 4 bits free -> 2^4 = **16 addresses**.
- `/32` means exactly one address.
- `0.0.0.0/0` means **all addresses** (the whole internet). You see it in route tables and security groups.

**Analogy:** a postcode. `10.0.0.0/16` is like saying "any house whose postcode starts with 10.0". `/24` is more specific: "any house starting with 10.0.1". The bigger the number after the slash, the smaller the neighbourhood.

Quick table to memorise:

| CIDR | Addresses | Usable in an AWS subnet |
|---|---|---|
| /16 | 65,536 | 65,531 |
| /20 | 4,096 | 4,091 |
| /22 | 1,024 | 1,019 |
| /24 | 256 | 251 |
| /26 | 64 | 59 |
| /28 | 16 | 11 |

Why "usable" is 5 fewer: in every subnet AWS reserves **5 addresses**: the first four and the last one. In `10.0.1.0/24`: `.0` network address, `.1` VPC router, `.2` DNS, `.3` reserved for future use, `.255` broadcast (not supported, but reserved).

VPC size rules: a VPC IPv4 CIDR can be between `/16` (largest) and `/28` (smallest). You can add more CIDR blocks later. Subnets are carved from the VPC range and **cannot overlap**.

### Planning tip

- Use a big VPC like `10.20.0.0/16` and plan subnets so nothing overlaps with **other VPCs or your office network**. Overlapping ranges cannot be peered or routed later. This is the most painful mistake to fix.
- Give EKS clusters plenty of addresses. With the default VPC CNI, **every pod gets a VPC IP**, so subnets fill up fast.
- Use **Amazon VPC IP Address Manager (IPAM)** in larger organizations to hand out non-overlapping ranges automatically.

## 3. What is a VPC?

A **VPC (Virtual Private Cloud)** is your own private, isolated network inside an AWS Region. You choose its IP range, split it into subnets, and control all traffic in and out.

**Analogy:** a VPC is **your own fenced office building** on the AWS campus.

- The **building** is the VPC (one Region, spans all AZs in that Region).
- **Floors** are subnets (each subnet lives in exactly one AZ).
- The **main entrance to the street** is the Internet Gateway.
- A **mail room that sends letters out but never lets strangers in** is the NAT Gateway.
- **Door badges** on each office are security groups.
- **Floor checkpoints** that check everyone in both directions are network ACLs.
- **Signs in the corridors** ("to the street, go this way") are route tables.

Facts:

- A VPC is **regional**: it spans all AZs of one Region.
- A subnet is **zonal**: it lives in one AZ.
- Every Region has a **default VPC** with public subnets, made for quick experiments. For real workloads, create your own VPC.
- Inside a VPC, all subnets can route to each other by default (the "local" route). Security groups and NACLs decide what is actually allowed.

Create a VPC with the CLI:

```bash
aws ec2 create-vpc --cidr-block 10.20.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=sbfe-prod-vpc}]'
aws ec2 modify-vpc-attribute --vpc-id vpc-0abc --enable-dns-hostnames '{"Value":true}'
```

In practice, use the console's **"VPC and more"** wizard (it creates subnets, route tables, gateways and endpoints in one go) or Infrastructure as Code (CDK, Terraform). Doing it by hand teaches you the pieces, so Project (c) in File 09 does both.

## 4. Subnets: public and private

A **subnet** is a range of IP addresses in your VPC, in one AZ.

**What makes a subnet public?** Only one thing: **its route table has a route `0.0.0.0/0 -> Internet Gateway`**. That is it. The name "public" is just a label.

- **Public subnet**: route to the Internet Gateway. Resources here can have public IPs and be reached from the internet (if security groups allow). Put here: load balancers, NAT Gateways, bastion hosts (if any).
- **Private subnet**: no route to the Internet Gateway. Resources cannot be reached from the internet. If they need to call out (download packages, call external APIs), they route `0.0.0.0/0` to a **NAT Gateway** in a public subnet. Put here: application servers, containers, Lambda functions in a VPC.
- **Isolated (or "database") subnet**: private with **no route to the internet at all**, not even NAT. Put here: databases, caches.

Typical layout per AZ:

```
 AZ a:  public 10.20.0.0/24   private-app 10.20.10.0/23   private-db 10.20.20.0/24
 AZ b:  public 10.20.1.0/24   private-app 10.20.12.0/23   private-db 10.20.21.0/24
 AZ c:  public 10.20.2.0/24   private-app 10.20.14.0/23   private-db 10.20.22.0/24
```

Subnet setting: **"Auto-assign public IPv4 address"**. Turn it on only for public subnets that really need it. For private subnets keep it off.

## 5. Route tables

A **route table** is a list of rules that tells traffic leaving a subnet where to go. Each subnet is associated with exactly one route table (one route table can serve many subnets). If you do not associate one, the subnet uses the VPC's **main route table**.

Each route has a **destination** (CIDR) and a **target** (where to send it). AWS chooses the **most specific matching route** (longest prefix match).

Public subnet route table:

| Destination | Target | Meaning |
|---|---|---|
| 10.20.0.0/16 | local | Anything inside the VPC stays inside. (Always present, cannot delete.) |
| 0.0.0.0/0 | igw-0123 | Everything else goes to the internet. |

Private app subnet route table (AZ a):

| Destination | Target |
|---|---|
| 10.20.0.0/16 | local |
| 0.0.0.0/0 | nat-0aaa (NAT Gateway in public subnet AZ a) |
| pl-xxxx (S3 prefix list) | vpce-0s3 (S3 gateway endpoint) |

Database subnet route table:

| Destination | Target |
|---|---|
| 10.20.0.0/16 | local |

Longest prefix match example: traffic to an S3 IP matches both `0.0.0.0/0` (NAT) and the S3 prefix list. The prefix list is more specific, so S3 traffic goes through the free gateway endpoint instead of the NAT Gateway.

## 6. Internet Gateway

An **Internet Gateway (IGW)** is a horizontally scaled, highly available component that connects your VPC to the internet. One IGW per VPC. It is free (you pay for data transfer, not for the IGW).

It does two things:

1. Provides a target for internet-bound routes.
2. Performs **1:1 NAT** between an instance's private IP and its public IP.

For an instance to be reachable from the internet, **all** must be true:

1. It is in a subnet whose route table has `0.0.0.0/0 -> igw`.
2. It has a public IPv4 address or Elastic IP (or IPv6).
3. Its security group allows the inbound traffic.
4. The subnet's NACL allows the traffic in and the reply out.
5. The OS firewall on the instance allows it.

```bash
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id igw-0123 --vpc-id vpc-0abc
aws ec2 create-route --route-table-id rtb-public --destination-cidr-block 0.0.0.0/0 --gateway-id igw-0123
```

For IPv6, use an **Egress-only Internet Gateway** to allow outbound-only IPv6 traffic from private subnets (IPv6 addresses are all public, so this plays the role NAT plays for IPv4).

## 7. NAT Gateway

A **NAT Gateway (Network Address Translation)** lets resources in private subnets **start** connections to the internet (for example `npm install`, calling a bank's API, pulling a container image from Docker Hub) while **blocking** connections started from the internet.

**Analogy:** the mail room. Employees can send letters out and get replies, but nobody outside can send a letter to a specific employee's desk directly.

Facts:

- A NAT Gateway lives in a **public subnet** and has an **Elastic IP** (a static public IP). All outbound traffic appears to come from that IP. This is handy when a partner bank whitelists your IP.
- It is a **zonal** resource. For high availability, put **one NAT Gateway per AZ** and point each private subnet's route table to the NAT in its own AZ. If you use one NAT for all AZs and that AZ fails, all private subnets lose internet access, and you also pay cross-AZ data transfer.
- AWS also offers a **regional NAT Gateway** option that spans AZs for you; check the VPC docs to see if it suits your design.
- **Pricing model**: you pay **per hour** that each NAT Gateway exists **plus per GB of data processed**. This is one of the most common surprise costs in AWS (Section 20).
- **NAT instance**: an EC2 instance doing NAT yourself. Cheaper for tiny labs, but you manage patching, scaling and failover. Legacy for production.

```
         Internet
            ^
            |
        [  IGW  ]
            ^
   Public subnet AZ a: [ NAT GW + Elastic IP ]
            ^
   Private subnet AZ a: [ ECS task 10.20.10.15 ]  -- calls api.partner-bank.com
```

## 8. Security groups

A **security group (SG)** is a **virtual firewall attached to a network interface** (an EC2 instance, an RDS database, a load balancer, an ECS task, a Lambda in a VPC, a VPC endpoint).

**Analogy:** a door badge reader on each office. It checks who can come in, and anyone who came in is automatically allowed to leave with their reply.

Key properties:

- **Stateful**: if inbound traffic is allowed, the **reply** is automatically allowed out, and vice versa. You do not need return rules.
- **Allow rules only**: you cannot write "deny" rules in an SG. Anything not allowed is denied.
- Default for a new SG: **no inbound** allowed, **all outbound** allowed.
- Rules can reference **CIDR ranges**, **prefix lists**, or **other security groups**.
- An interface can have several SGs; the rules are combined (union).
- Changes apply immediately.

**Referencing security groups is the superpower.** Instead of IP ranges, say "allow port 1433 from anything that has the `app-sg` badge". When ECS tasks scale up with new IPs, nothing needs to change.

Three-tier example:

| SG | Inbound rule | Source |
|---|---|---|
| `alb-sg` | TCP 443 | `0.0.0.0/0` (the internet) |
| `app-sg` | TCP 8080 | `alb-sg` |
| `db-sg` | TCP 1433 (SQL Server) | `app-sg` |

```bash
aws ec2 create-security-group --group-name db-sg --description "SQL Server" --vpc-id vpc-0abc
aws ec2 authorize-security-group-ingress --group-id sg-db \
  --protocol tcp --port 1433 --source-group sg-app
```

Never open databases or SSH/RDP to `0.0.0.0/0`. For admin access to instances, use **AWS Systems Manager Session Manager** (no open ports, no SSH keys, every session logged) instead of a bastion host.

## 9. Network ACLs

A **network ACL (NACL)** is a firewall at the **subnet boundary**.

**Analogy:** a checkpoint at the entrance of each floor that checks every person going in **and** every person going out, and does not remember who went in.

Key properties:

- **Stateless**: return traffic is **not** automatically allowed. If you allow inbound 443, you must also allow outbound to the client's **ephemeral ports** (1024-65535) for the replies.
- Supports **allow and deny** rules.
- Rules are **numbered** and evaluated **in order, lowest number first**; the first match wins. The final `*` rule denies everything.
- The **default NACL** allows all traffic in and out. A **custom NACL** you create denies everything until you add rules.
- One NACL per subnet; one NACL can serve many subnets.

Example: a public subnet NACL that blocks one abusive IP range:

| Rule # | Type | Protocol | Port | Source | Allow/Deny |
|---|---|---|---|---|---|
| 90 | All | All | All | 203.0.113.0/24 | DENY |
| 100 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 110 | Custom | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW (replies to outbound calls) |
| * | All | All | All | 0.0.0.0/0 | DENY |

Outbound rules must allow ephemeral ports back to clients.

In practice, most teams leave NACLs at default (allow all) and do the real work with security groups. Use NACLs for coarse subnet-wide deny rules (for example blocking an IP range) or compliance requirements for a second layer. For real IP blocking of web traffic, AWS WAF on the ALB/CloudFront is usually better.

## 10. Security groups vs NACLs

| Feature | Security group | Network ACL |
|---|---|---|
| Level | Network interface (instance, task, DB) | Subnet |
| State | **Stateful** (replies allowed automatically) | **Stateless** (must allow replies) |
| Rule types | Allow only | Allow and deny |
| Evaluation | All rules together | In number order, first match wins |
| Default | Deny all in, allow all out | Default NACL allows all; custom NACL denies all |
| Can reference other SGs | Yes | No, CIDR only |
| Typical use | Main access control | Extra subnet-level guardrail, block IP ranges |

Traffic into an instance passes **NACL first (subnet), then SG (interface)**.

## 11. VPC endpoints (gateway and interface / PrivateLink)

**Problem:** your ECS tasks in a private subnet call S3, SQS, Secrets Manager and ECR. Without endpoints, that traffic goes **through the NAT Gateway out to the public AWS endpoints**. That costs NAT data processing fees and sends traffic via the internet path.

**Solution:** **VPC endpoints** let you reach AWS services **privately**, from inside your VPC, without an IGW or NAT.

### Gateway endpoints

- Only for **Amazon S3** and **DynamoDB**.
- Implemented as a **route table entry** (prefix list -> endpoint).
- **Free.** No hourly or data charge.
- Works only for traffic from inside the VPC (not from on-premises over VPN).
- Can have an **endpoint policy** (for example "only allow access to my company's buckets").

```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-0abc \
  --service-name com.amazonaws.eu-west-1.s3 \
  --route-table-ids rtb-private-a rtb-private-b rtb-private-c
```

**Always add the S3 gateway endpoint to every VPC.** It is free and saves NAT costs.

### Interface endpoints (AWS PrivateLink)

- For **most other services**: SQS, SNS, Secrets Manager, SSM, ECR (`ecr.api` and `ecr.dkr`), CloudWatch Logs, STS, KMS, Bedrock, and many more. S3 also has an interface endpoint option (useful from on-premises).
- Implemented as an **elastic network interface (ENI)** with a private IP in your subnets, protected by a **security group**.
- With **private DNS** enabled, the normal service hostname (for example `sqs.eu-west-1.amazonaws.com`) resolves to the private IP, so your code does not change.
- **Pricing model**: per hour per endpoint per AZ, plus per GB processed. Cheaper than NAT for heavy traffic, but many endpoints across 3 AZs add up. Choose the ones you use heavily.

### PrivateLink for your own services

**AWS PrivateLink** also lets you **publish your own service** (behind a Network Load Balancer) so other VPCs or other AWS accounts (customers, partners) can reach it privately with an interface endpoint, without peering whole networks and even with overlapping CIDRs. For a fintech serving banks that are themselves on AWS, this is a clean way to offer private connectivity.

```
 Bank's VPC (consumer)                         Your VPC (provider)
 +---------------------+    PrivateLink        +-------------------------+
 | app -> Interface    | ===================>  | Endpoint service -> NLB |
 |        endpoint ENI |   (no peering, no     |        -> your API      |
 +---------------------+    internet)          +-------------------------+
```

### Gateway vs interface endpoint summary

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | S3, DynamoDB only | Most AWS services, your own services, S3 too |
| How | Route table target | ENI with private IP in subnet |
| Security | Endpoint policy | Endpoint policy + security group |
| Cost | Free | Per hour per AZ + per GB |
| From on-prem / peered VPC | No | Yes |

## 12. Connecting networks

### VPC peering

A **VPC peering connection** connects **two** VPCs privately (same or different accounts, same or different Regions). Traffic stays on the AWS network.

- **Not transitive**: if A peers with B and B peers with C, A **cannot** reach C through B. You need A-C peering too.
- CIDRs **must not overlap**.
- You must add routes in both VPCs' route tables and allow traffic in SGs.
- No hourly charge for the connection itself; data transfer across AZs/Regions is charged.
- Good for a few VPCs. With many VPCs, the full mesh becomes unmanageable (n x (n-1) / 2 connections).

### Transit Gateway

A **Transit Gateway (TGW)** is a regional **hub router**. VPCs, VPNs and Direct Connect attach to it, and it routes between them (**hub and spoke**).

- **Transitive** routing (controlled by TGW route tables).
- Scales to thousands of attachments.
- Can peer TGWs across Regions.
- Supports route table segmentation (for example prod VPCs cannot talk to dev VPCs).
- **Pricing model**: per attachment per hour plus per GB processed.

```
       Peering mesh (hard to scale)             Transit Gateway (hub and spoke)

         VPC A ---- VPC B                              VPC A   VPC B
           | \      / |                                   \     /
           |   \  /   |                                    [ TGW ] ---- VPN to office
           |   /  \   |                                   /     \
         VPC C ---- VPC D                              VPC C   VPC D ---- Direct Connect
```

Also know **AWS Cloud WAN** (manages a global network across Regions with policies) and **Amazon VPC Lattice** (application-level service-to-service networking with built-in auth, across VPCs and accounts, without managing routing). Lattice is increasingly used for microservice connectivity.

### Site-to-Site VPN

**AWS Site-to-Site VPN** creates encrypted **IPsec tunnels over the internet** between your office or data center router (customer gateway) and AWS (a **virtual private gateway** on one VPC, or a Transit Gateway).

- Each VPN connection has **two tunnels** for redundancy.
- Quick to set up (hours), cheap, but bandwidth and latency depend on the internet.
- **Client VPN**: for individual laptops connecting to the VPC (OpenVPN-based).

### Direct Connect

**AWS Direct Connect (DX)** is a **dedicated private physical connection** from your data center (through a DX location / colocation partner) to AWS.

- Consistent latency, high bandwidth (1, 10, 100 Gbps dedicated, or smaller hosted connections).
- Takes **weeks to months** to provision.
- Traffic is **not encrypted by default** (it is private, but not encrypted). Add encryption with MACsec on supported connections or run a VPN over DX.
- For resilience, use **two DX connections at two locations**, or DX plus a VPN as backup.
- **Direct Connect Gateway** lets one DX connection reach VPCs in many Regions.

Banks very often use Direct Connect with a VPN backup.

| Need | Choose |
|---|---|
| Connect 2-3 VPCs simply | VPC peering |
| Connect many VPCs and on-prem, with central control | Transit Gateway |
| Offer one service privately to other VPCs/accounts | PrivateLink |
| Office to AWS quickly and cheaply | Site-to-Site VPN |
| Large, steady, predictable on-prem traffic | Direct Connect (+ VPN backup) |

## 13. VPC Flow Logs and troubleshooting

**VPC Flow Logs** record metadata about IP traffic (source, destination, ports, protocol, bytes, ACCEPT or REJECT) for a VPC, subnet or network interface. They go to CloudWatch Logs, S3 or Firehose. They do **not** capture packet contents.

Use them to answer: "Is traffic reaching my instance at all? Is it being rejected?" A `REJECT` usually means a security group or NACL blocked it.

**Reachability Analyzer** (in VPC console, Network Manager) checks the path between two resources (for example, from an ECS task ENI to an RDS instance) and tells you which component blocks it (route table, SG, NACL). It does not send real packets; it analyses configuration. Very useful.

**Classic debugging question:** "An EC2 instance in a private subnet cannot reach the internet. Why?" Check in this order:

1. Private subnet route table has `0.0.0.0/0 -> NAT Gateway`?
2. NAT Gateway is in a **public** subnet (that subnet routes `0.0.0.0/0 -> IGW`)?
3. NAT Gateway has an Elastic IP and is in `Available` state?
4. Security group outbound allows the traffic (default allows all)?
5. NACLs on both private and public subnets allow outbound traffic and inbound ephemeral port replies?
6. DNS works (VPC `enableDnsSupport` true)?
7. If the target is an AWS service, maybe you intended a VPC endpoint and its policy or SG is blocking.


## 14. Route 53 (DNS)

### DNS in one minute

**DNS (Domain Name System)** is the internet's phone book: it turns `app.sbfe.org` into an IP address. When a browser asks for `app.sbfe.org`, a **resolver** asks the root servers, then the `.org` servers, then the **authoritative name servers** for `sbfe.org`, which give the final answer. Answers are cached for the record's **TTL (time to live)** in seconds.

**Amazon Route 53** is AWS's DNS service. It is:

- A **domain registrar** (you can buy domains).
- An **authoritative DNS** service (hosts your records in **hosted zones**).
- A **health checker** that can route traffic away from unhealthy endpoints.
- A **resolver** for your VPCs (Route 53 Resolver, with inbound/outbound endpoints for hybrid DNS with on-premises).

It is a global service with a very high availability design.

### Hosted zones

- **Public hosted zone**: records visible on the internet (`app.sbfe.org -> ALB`).
- **Private hosted zone**: records visible only inside associated VPCs (`db.internal.sbfe -> RDS endpoint`). Good for internal service names.

### Record types

| Type | Meaning | Example |
|---|---|---|
| A | Name -> IPv4 address | `app.sbfe.org -> 203.0.113.10` |
| AAAA | Name -> IPv6 address | `app.sbfe.org -> 2001:db8::10` |
| CNAME | Name -> another name | `www.sbfe.org -> app.sbfe.org`. **Cannot be used at the zone apex** (`sbfe.org` itself). |
| Alias (Route 53 special) | Name -> AWS resource (ALB, CloudFront, S3 website, API Gateway, another record) | `sbfe.org -> my-alb-123.eu-west-1.elb.amazonaws.com` |
| MX | Mail servers | `sbfe.org -> 10 mail.provider.com` |
| TXT | Text, used for verification, SPF, DKIM | `"v=spf1 include:sendgrid.net ~all"` |
| NS | Name servers for the zone | Created automatically. |
| SOA | Start of authority, zone metadata | Created automatically. |
| CAA | Which CAs may issue certificates for the domain | `0 issue "amazon.com"` |
| SRV, PTR | Service location, reverse lookup | Rare in web apps. |

### Alias records vs CNAME

**Alias** is a Route 53 feature. Use it whenever the target is an AWS resource:

- Works at the **zone apex** (`sbfe.org`), where CNAME is not allowed by the DNS standard.
- **Free** queries to AWS resources.
- Automatically follows the target's changing IPs (load balancer IPs change).
- Can evaluate the target's health.

### Routing policies

| Policy | What it does | Use case |
|---|---|---|
| **Simple** | One record, one or more values, no health checks logic | Single resource |
| **Weighted** | Split traffic by weights (for example 90/10) | Canary or blue/green releases, A/B testing |
| **Latency-based** | Send user to the Region with lowest latency for them | Multi-Region active-active apps |
| **Failover** | Primary and secondary; switch when primary's health check fails | Active-passive disaster recovery |
| **Geolocation** | Route by user's continent/country/state | Legal/compliance (EU users to EU), localized content |
| **Geoproximity** | Route by distance, with a bias to grow or shrink a Region's area | Shift traffic gradually between Regions (uses Route 53 traffic flow) |
| **Multivalue answer** | Return up to several healthy IPs randomly | Simple client-side load spreading with health checks (not a load balancer replacement) |
| **IP-based** | Route by the client's IP range (CIDR collections) | Route a known ISP or partner network to a specific endpoint |

### Health checks

Route 53 health checks can monitor:

1. An **endpoint** (HTTP, HTTPS or TCP) from health checkers around the world. You choose path, interval, failure threshold and optionally a string to match in the response.
2. **Other health checks** (calculated health check: healthy if at least N children are healthy).
3. A **CloudWatch alarm** state (useful for private resources that global health checkers cannot reach).

Combine failover routing with health checks for DR:

```
                 Route 53: api.sbfe.org (failover policy)
                  /                                     \
   PRIMARY: ALB in eu-west-1                SECONDARY: ALB in eu-west-2
   (health check /health every 30s)         (used only when primary unhealthy)
```

Remember **TTL**: clients cache answers. With a long TTL, failover is slow because clients keep the old answer. Use a short TTL (for example 60 seconds) for records that may fail over. Alias records to ELB use the target's TTL.

### Example: create an alias record via CLI

```bash
cat > change.json <<'EOF'
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "app.sbfe-demo.com",
      "Type": "A",
      "AliasTarget": {
        "HostedZoneId": "Z32O12XQLNTSW2",
        "DNSName": "dualstack.my-alb-123.eu-west-1.elb.amazonaws.com",
        "EvaluateTargetHealth": true
      }
    }
  }]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id Z0123456789 --change-batch file://change.json
```

(`HostedZoneId` inside `AliasTarget` is the load balancer's canonical hosted zone ID, shown on the ALB's details page, not your own zone's ID.)

## 15. Elastic Load Balancing: ALB, NLB, GWLB

### Why a load balancer?

A **load balancer** receives client traffic and spreads it across multiple healthy targets (instances, containers, IPs, Lambda functions). It gives you:

- **High availability**: it runs in multiple AZs and stops sending traffic to unhealthy targets.
- **Scalability**: add targets behind it without clients noticing.
- **One stable entry point**: a DNS name, TLS termination, routing rules.

**Analogy:** the reception desk of a busy clinic. Patients arrive at one desk; the receptionist sends each to a free doctor and skips doctors who are out sick.

### Core building blocks

- **Listener**: a process that checks for connections on a protocol and port (for example HTTPS:443). It has **rules** that decide where to send requests.
- **Target group**: a set of targets plus a **health check** configuration. Target types: `instance`, `ip` (needed for Fargate/awsvpc tasks), `lambda` (ALB only), or `alb` (an NLB can forward to an ALB).
- **Health check**: the load balancer calls, for example, `GET /health` on each target; failing targets are taken out of rotation.
- **Deregistration delay (connection draining)**: when a target is removed, it gets time to finish in-flight requests.
- **Cross-zone load balancing**: spreads traffic evenly across targets in all enabled AZs. On ALB it is on by default (no inter-AZ data charge); on NLB/GWLB it is off by default and inter-AZ data is charged when you enable it.

### Application Load Balancer (ALB) - Layer 7

The **ALB** understands HTTP and HTTPS (OSI **layer 7**: the application layer).

Features:

- **Path-based routing**: `/api/*` -> API target group, `/reports/*` -> reporting service.
- **Host-based routing**: `api.sbfe.org` -> API, `admin.sbfe.org` -> admin app.
- Routing on **HTTP headers, methods, query strings, source IPs**.
- **Redirects** (HTTP -> HTTPS) and **fixed responses** (for example 503 maintenance page).
- **Weighted target groups** for blue/green or canary.
- HTTP/2 and gRPC, WebSockets.
- **Authentication** at the load balancer with OIDC (for example Auth0, Entra ID) or Amazon Cognito.
- **Sticky sessions** (cookie-based) if your app keeps session state in memory (better to avoid; store session state in Redis or a database).
- **AWS WAF** integration.
- Lambda functions as targets.
- **Mutual TLS (mTLS)** verification of client certificates, useful for B2B APIs with banks.

Example rules on one HTTPS listener:

```
HTTPS :443 listener (certificate from ACM)
  Rule 1: Host = admin.sbfe.org                -> forward to tg-admin
  Rule 2: Path = /api/onboarding/*             -> forward to tg-onboarding-api
  Rule 3: Path = /api/*                        -> forward to tg-api
  Default:                                     -> forward to tg-web
HTTP :80 listener
  Default: redirect to HTTPS :443 (301)
```

Important ALB facts for apps:

- The client's real IP is in the **`X-Forwarded-For`** header. In ASP.NET Core, use `UseForwardedHeaders` with `KnownNetworks`/`KnownProxies` set, so `HttpContext.Connection.RemoteIpAddress` and HTTPS scheme detection work. In Express, set `app.set('trust proxy', ...)`. This matters for features like IP allow-lists.
- ALB has an **idle timeout** (default 60 seconds). Long uploads or long-running requests may need it raised, or better, use presigned S3 uploads and async processing.
- ALB scales automatically, but extreme sudden spikes may need warm-up (AWS offers **LCU reservation** for planned events).
- **Pricing model**: per hour plus **LCUs (Load Balancer Capacity Units)**, a measure combining new connections, active connections, processed bytes and rule evaluations.

### Network Load Balancer (NLB) - Layer 4

The **NLB** works at **layer 4** (TCP, UDP, TLS). It does not read HTTP.

- Extremely high performance, very low latency, millions of requests per second.
- **Static IP per AZ**, and you can assign **Elastic IPs**. Useful when partners must whitelist fixed IPs (common with banks).
- Preserves the client source IP (for instance targets; for IP targets it is configurable, or use Proxy Protocol v2).
- Supports TLS termination, but no path/host routing.
- Supports security groups (since 2023; must be set at creation).
- Required in front of a **PrivateLink endpoint service**.
- Use for: non-HTTP protocols (SFTP on TCP 22, custom TCP, MQTT, game servers, database proxies), fixed IPs, PrivateLink.

### Gateway Load Balancer (GWLB) - Layer 3

The **GWLB** transparently sends traffic through a fleet of **third-party virtual appliances** (firewalls, intrusion detection, deep packet inspection, from vendors like Palo Alto or Fortinet) using the GENEVE protocol on port 6081, and scales that fleet. You only need it if your security team requires inline appliance inspection. Know what it is for the exam.

### Comparison

| | ALB | NLB | GWLB |
|---|---|---|---|
| OSI layer | 7 (HTTP/HTTPS, gRPC) | 4 (TCP/UDP/TLS) | 3 (IP packets) |
| Routing | Path, host, header, query | Port only | To appliances |
| Static IP | No (use DNS name; or put NLB/Global Accelerator in front) | Yes, per AZ / Elastic IP | N/A |
| Lambda targets | Yes | No | No |
| Typical use | Web apps, REST APIs, microservices | Extreme performance, TCP/UDP, fixed IPs, PrivateLink | Firewalls and inspection fleets |

**Classic Load Balancer (CLB)** is the old generation. Do not use it for new work.

### Create an ALB (CLI outline)

```bash
aws elbv2 create-load-balancer --name sbfe-alb --type application \
  --subnets subnet-pub-a subnet-pub-b --security-groups sg-alb

aws elbv2 create-target-group --name tg-api --protocol HTTP --port 8080 \
  --vpc-id vpc-0abc --target-type ip \
  --health-check-path /health --matcher HttpCode=200

aws elbv2 create-listener --load-balancer-arn <alb-arn> \
  --protocol HTTPS --port 443 \
  --certificates CertificateArn=<acm-cert-arn> \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn=<tg-api-arn>
```

## 16. TLS certificates with ACM

**TLS (Transport Layer Security)** encrypts traffic between client and server (the "S" in HTTPS). It needs a **certificate** proving you own the domain.

**AWS Certificate Manager (ACM)** issues **free public certificates** for use with AWS services (ALB, NLB, CloudFront, API Gateway, App Runner) and **renews them automatically**.

- You prove domain ownership with **DNS validation** (add a CNAME record; if the domain is in Route 53, one click) or email validation. Use DNS validation: renewal is automatic as long as the CNAME stays.
- Certificates are **regional**. **For CloudFront, the certificate must be in `us-east-1`** (N. Virginia). Classic exam question.
- With standard ACM public certificates you cannot export the private key to install on your own server; they are for integrated AWS services. (ACM has added an option for **exportable public certificates** for a fee, for use on your own servers. Check current docs.)
- **AWS Private CA** issues private certificates for internal services and mTLS.

```bash
aws acm request-certificate --domain-name app.sbfe-demo.com \
  --subject-alternative-names "*.sbfe-demo.com" \
  --validation-method DNS --region eu-west-1
```

**TLS termination options:**

1. **Terminate at the ALB** (most common): ALB decrypts, forwards HTTP to targets inside the VPC.
2. **Re-encrypt**: ALB decrypts, then uses HTTPS to targets (for compliance requiring encryption in transit end to end; targets can use self-signed certs, ALB does not validate them).
3. **Pass-through** with NLB TCP listener: the target terminates TLS itself.

For fintech, end-to-end encryption inside the VPC is often a compliance question. Know the options and their trade-offs (extra CPU and certificate management vs compliance).

## 17. CloudFront (CDN)

### What and why

**Amazon CloudFront** is AWS's **Content Delivery Network (CDN)**: a global network of edge locations that cache your content close to users.

**Analogy:** instead of every customer driving to your one central warehouse, you put small shops with popular items in every city.

Benefits:

- **Lower latency** for users far away.
- **Less load** on your origin (servers, S3) because edges serve cached copies.
- **Security**: DDoS protection with **AWS Shield Standard** (free, automatic), **WAF** at the edge, TLS at the edge, and you can hide your origin.
- **Cost**: data transfer from CloudFront to the internet is often cheaper than from origins directly, and data transfer from AWS origins to CloudFront is free. CloudFront also offers bundled **flat-rate pricing plans** in addition to pay-as-you-go; check the pricing page.

### Key concepts

- **Distribution**: your CloudFront configuration, with a domain like `d111111abcdef8.cloudfront.net` (add your own domain with an ACM certificate in `us-east-1`).
- **Origin**: where CloudFront fetches content on a cache miss: S3 bucket, ALB, API Gateway, any HTTP server, Lambda function URL, or MediaStore.
- **Cache behavior**: rules by path pattern. For example `/static/*` cached for a long time from S3, `/api/*` not cached and forwarded to the ALB.
- **Cache key**: what makes two requests "the same" for caching: by default the URL path. You can include query strings, headers or cookies via a **cache policy**. Fewer elements in the cache key = higher **cache hit ratio**.
- **Origin request policy**: what CloudFront forwards to the origin (headers, cookies, query strings) without adding them to the cache key.
- **TTL**: how long objects stay cached. Controlled by the origin's `Cache-Control` headers within the min/max TTL set in the cache policy.
- **Invalidation**: force removal of cached objects (`/index.html` or `/*`). Has a cost beyond a free monthly allowance. Better pattern: **versioned file names** (`main.3f2a1c.js`, which React build tools do automatically) with long TTLs, and a short TTL for `index.html`.
- **Origin failover**: an **origin group** with primary and secondary origins; CloudFront switches on errors.
- **Edge functions**:
  - **CloudFront Functions**: tiny, very fast JavaScript at the edge for simple header manipulation, URL rewrites, redirects. Cheap.
  - **Lambda@Edge**: Node.js or Python functions for heavier logic (calling external services, generating responses). More powerful, slower, more expensive.
- **Signed URLs / signed cookies**: give temporary access to private content (for example downloadable reports for a specific bank user).
- **Geo restriction**: allow or block countries.

### Origin Access Control (OAC) with S3

You want the S3 bucket **private** and reachable **only through CloudFront**.

**OAC (Origin Access Control)** is the current way (it replaced the older **OAI, Origin Access Identity**). CloudFront signs its requests to S3, and the bucket policy allows only your distribution.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipalReadOnly",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::sbfe-web-frontend/*",
    "Condition": {
      "StringEquals": {
        "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/E2ABCDEF123456"
      }
    }
  }]
}
```

Block Public Access stays **on**. Users can only reach files through CloudFront. OAC also supports SSE-KMS encrypted objects (you must allow CloudFront in the KMS key policy).

For a single-page app (React), set the **default root object** to `index.html` and configure **custom error responses** so 403/404 return `/index.html` with status 200, so client-side routes work on refresh.

### Protecting an ALB origin

If CloudFront fronts your ALB, stop people bypassing CloudFront:

- Allow the ALB security group inbound only from the **AWS-managed prefix list for CloudFront origin-facing IPs** (`com.amazonaws.global.cloudfront.origin-facing`).
- And/or have CloudFront add a secret custom header that an ALB listener rule requires.
- Or use **CloudFront VPC origins**, which let CloudFront reach an **internal** ALB in private subnets directly, so the ALB does not need to be internet-facing at all.

### CloudFront in front of everything

A common modern pattern for a web app:

```
  Users --> Route 53 (app.sbfe.org, alias)
               |
               v
          CloudFront (WAF attached, TLS cert in us-east-1)
           |                                  |
   /static/*, default (SPA)               /api/*  (no caching, forward auth headers)
           |                                  |
   S3 bucket (private, OAC)            ALB (internal via VPC origin, or public + locked SG)
                                              |
                                        ECS services in private subnets
```

## 18. Global Accelerator (briefly)

**AWS Global Accelerator** gives you **two static anycast IP addresses** that route users onto the AWS global network at the nearest edge, then to the best healthy regional endpoint (ALB, NLB, EC2, Elastic IP).

- Unlike CloudFront, it does **not cache**; it improves the network path for any TCP/UDP traffic.
- Fast regional failover (no DNS TTL wait).
- Use for: static IPs for global apps, non-HTTP traffic, multi-Region failover with fast switching, gaming, VoIP.

CloudFront vs Global Accelerator: CloudFront for cacheable HTTP(S) content and web apps; Global Accelerator for static IPs, TCP/UDP and fast regional failover.

## 19. The standard three-tier VPC design

Learn to draw this from memory. It answers half of all architecture interview questions.

```
                                  Internet
                                     |
                          Route 53 (app.sbfe.org)
                                     |
                         CloudFront + WAF (optional)
                                     |
+------------------------------ VPC 10.20.0.0/16 (eu-west-1) -------------------------------+
|                                   [ IGW ]                                                 |
|                                      |                                                    |
|   AZ a                          AZ b                          AZ c                        |
| +-------------------------+   +-------------------------+   +-------------------------+   |
| | PUBLIC 10.20.0.0/24     |   | PUBLIC 10.20.1.0/24     |   | PUBLIC 10.20.2.0/24     |   |
| |  [ALB node] [NAT GW a]  |   |  [ALB node] [NAT GW b]  |   |  [ALB node] [NAT GW c]  |   |
| +-----------|-------------+   +-----------|-------------+   +-----------|-------------+   |
|             v                             v                             v                 |
| +-------------------------+   +-------------------------+   +-------------------------+   |
| | PRIVATE APP 10.20.10/23 |   | PRIVATE APP 10.20.12/23 |   | PRIVATE APP 10.20.14/23 |   |
| |  [ECS tasks: web, api,  |   |  [ECS tasks]            |   |  [ECS tasks]            |   |
| |   worker]  (app-sg)     |   |                         |   |                         |   |
| +-----------|-------------+   +-----------|-------------+   +-----------|-------------+   |
|             v                             v                             v                 |
| +-------------------------+   +-------------------------+   +-------------------------+   |
| | PRIVATE DB 10.20.20/24  |   | PRIVATE DB 10.20.21/24  |   | PRIVATE DB 10.20.22/24  |   |
| |  [RDS primary] (db-sg)  |   |  [RDS standby]          |   |  [ElastiCache replica]  |   |
| +-------------------------+   +-------------------------+   +-------------------------+   |
|                                                                                           |
|  VPC endpoints: S3 (gateway, free), ECR api/dkr, Logs, Secrets Manager, SQS, STS (interface)|
|  Flow Logs -> CloudWatch Logs / S3                                                        |
+-------------------------------------------------------------------------------------------+

 Security groups:  alb-sg: 443 from internet (or CloudFront prefix list)
                   app-sg: 8080 from alb-sg
                   db-sg : 1433/3306/5432 from app-sg only
```

How to explain it in an interview, in order:

1. "One VPC per environment, in one Region, across **three AZs** for high availability."
2. "Three subnet tiers per AZ: public for the load balancer and NAT, private for application containers, isolated for databases."
3. "Only the ALB is internet-facing. App tasks have no public IPs. Databases have no route to the internet."
4. "Security groups chain: ALB -> app -> DB, referencing each other instead of IPs."
5. "NAT Gateway per AZ for outbound calls (partner APIs), and VPC endpoints for AWS services to keep traffic private and cut NAT cost."
6. "RDS Multi-AZ for automatic failover. Route 53 and CloudFront in front, WAF for web protection, ACM for TLS."
7. "Flow Logs and CloudTrail for audit."

Cost-saving variant for dev/test: one NAT Gateway (or none, using endpoints only), two AZs, smaller instances. Say this out loud in interviews; it shows you think about cost.

## 20. Common mistakes and cost traps

1. **NAT Gateway data processing**: all traffic from private subnets to S3, ECR, CloudWatch Logs or other AWS services goes through NAT unless you have endpoints. Pulling large container images or shipping logs can cost more than the compute. **Fix: S3 gateway endpoint (free) + interface endpoints for heavy services.**
2. **One NAT Gateway for three AZs**: single point of failure plus **cross-AZ data transfer charges**.
3. **Idle NAT Gateways and load balancers in lab accounts**: they charge per hour even with zero traffic. Delete them after labs.
4. **Unused Elastic IPs and public IPv4 addresses**: all public IPv4 addresses are charged per hour.
5. **Cross-AZ traffic**: data between AZs is charged in both directions. Chatty microservices across AZs, or one NAT for all AZs, adds up. (Still use multiple AZs for availability; just be aware.)
6. **Overlapping CIDRs**: planning mistake that blocks peering and VPN later.
7. **Subnets too small**, especially for EKS where each pod uses an IP.
8. **Opening `0.0.0.0/0` on port 22, 3389 or database ports.**
9. **Forgetting NACL ephemeral ports** after creating a custom NACL: everything "times out".
10. **Expecting VPC peering to be transitive.**
11. **ACM certificate for CloudFront created in the wrong Region** (must be `us-east-1`).
12. **Using CNAME at the zone apex** instead of an alias record.
13. **Long DNS TTLs** on records you need to fail over.
14. **Not trusting forwarded headers** behind an ALB: the app sees the ALB's IP instead of the client's, which breaks IP allow-lists and logging.
15. **Invalidating `/*` on every deploy** instead of using hashed file names.
16. **Data transfer out to the internet** is the main network cost driver; caching through CloudFront reduces it.

## 21. Key takeaways

- A VPC is your private network in a Region; subnets live in one AZ each. Plan non-overlapping CIDRs early.
- A subnet is public only because its route table points `0.0.0.0/0` to an Internet Gateway.
- Private subnets reach the internet outbound through a NAT Gateway (one per AZ for HA); databases go in isolated subnets.
- Security groups are stateful allow-lists on interfaces and can reference each other; NACLs are stateless, ordered, subnet-level allow/deny lists.
- Gateway endpoints (S3, DynamoDB) are free; interface endpoints (PrivateLink) cost per hour and GB but keep traffic private and cut NAT cost.
- Peering is simple and non-transitive; Transit Gateway is the hub for many VPCs and on-premises; Direct Connect for dedicated private lines, VPN for quick encrypted tunnels.
- Route 53: use alias records for AWS targets, routing policies for weighted, latency, failover and geo routing, with health checks.
- ALB for HTTP routing (path/host), NLB for TCP/UDP, static IPs and PrivateLink, GWLB for appliance fleets. ACM gives free auto-renewed certificates (CloudFront needs `us-east-1`).
- CloudFront caches at the edge; keep S3 origins private with OAC; use hashed asset names instead of invalidations.

## 22. Interview questions with model answers

**1. What makes a subnet public?**
Its route table has a route for `0.0.0.0/0` (or `::/0`) to an Internet Gateway. Instances also need a public IP to be reachable. Without that route, the subnet is private.

**2. An EC2 instance in a private subnet cannot reach the internet. Why?**
Check the private route table has `0.0.0.0/0` to a NAT Gateway; that the NAT is in a public subnet whose route table points to the IGW; that the NAT has an Elastic IP and is available; that SG outbound and NACLs (including inbound ephemeral ports) allow traffic; and that DNS resolution is enabled. Reachability Analyzer and Flow Logs help confirm.

**3. Security group vs NACL?**
Security groups are stateful, attach to network interfaces, support only allow rules and can reference other security groups. NACLs are stateless, attach to subnets, support allow and deny, are evaluated in numbered order, and need explicit rules for return traffic on ephemeral ports.

**4. How do you let private ECS tasks access S3 without going through NAT?**
Create an S3 gateway VPC endpoint and associate it with the private route tables. It is free, keeps traffic on the AWS network, and can be restricted with an endpoint policy and bucket policy conditions like `aws:SourceVpce`.

**5. Gateway endpoint vs interface endpoint?**
Gateway endpoints exist only for S3 and DynamoDB, are route table targets and are free. Interface endpoints are ENIs with private IPs, powered by PrivateLink, support most services, use security groups, work from on-premises and peered networks, and cost per hour per AZ plus per GB.

**6. VPC peering vs Transit Gateway?**
Peering is a one-to-one, non-transitive connection, good for a few VPCs, no hourly cost. Transit Gateway is a regional hub with transitive routing and route table segmentation, suited to many VPCs plus VPN and Direct Connect, charged per attachment and per GB.

**7. ALB vs NLB?**
ALB is layer 7: HTTP/HTTPS routing by path, host, headers, with redirects, OIDC auth, WAF and Lambda targets. NLB is layer 4: TCP/UDP/TLS, ultra-low latency, static IPs or Elastic IPs per AZ, source IP preservation, and required for PrivateLink services.

**8. Why can't I use a CNAME for my root domain, and what do I do instead?**
The DNS standard does not allow a CNAME at the zone apex because the apex must hold NS and SOA records. In Route 53, use an alias A/AAAA record pointing to the ALB, CloudFront or other AWS resource.

**9. Explain Route 53 failover routing.**
You create primary and secondary records with the same name. A health check monitors the primary; when it fails, Route 53 answers with the secondary. Keep TTLs low so clients pick up the change quickly.

**10. How do you serve a private S3 bucket through CloudFront?**
Keep Block Public Access on, create an Origin Access Control on the distribution, and add a bucket policy allowing `cloudfront.amazonaws.com` to `s3:GetObject` with a condition that `AWS:SourceArn` equals the distribution ARN. Users can then access objects only via CloudFront.

**11. Where must the ACM certificate for CloudFront be created?**
In `us-east-1`. For ALB, API Gateway regional endpoints and others, the certificate must be in the same Region as the resource.

**12. How do you keep users from bypassing CloudFront and hitting the ALB directly?**
Restrict the ALB security group to the CloudFront origin-facing managed prefix list, require a secret custom header in ALB listener rules, or use CloudFront VPC origins with an internal ALB in private subnets.

**13. Why one NAT Gateway per AZ?**
A NAT Gateway is zonal. If the only NAT's AZ fails, every private subnet loses outbound access. Per-AZ NATs also avoid cross-AZ data transfer charges. In dev, a single NAT is an acceptable cost trade-off.

**14. How many usable IPs are in a /24 subnet in AWS and why?**
251. A /24 has 256 addresses, and AWS reserves five: network address, VPC router, DNS, one reserved for future use, and broadcast.

**15. How would you connect your on-premises data center to AWS for a bank?**
Direct Connect for consistent bandwidth and latency, ideally two connections at two locations, or DX plus a Site-to-Site VPN as backup. Terminate on a Transit Gateway (via Direct Connect Gateway) to reach multiple VPCs. Add encryption with MACsec or VPN over DX if required.

**16. What is PrivateLink and when would you offer it to customers?**
PrivateLink exposes a service behind an NLB as an endpoint service, and consumers in other VPCs or accounts create interface endpoints to reach it privately, without peering or internet exposure and even with overlapping CIDRs. It suits offering an API privately to banks that run on AWS.

**17. What is the cache key in CloudFront and why should it be small?**
It is the set of request attributes (path plus selected query strings, headers, cookies) that identifies a cached object. Each extra attribute creates more variants and lowers the cache hit ratio, sending more traffic to the origin.

**18. What does a VPC Flow Log tell you, and what does it not?**
It records metadata of IP traffic per interface: addresses, ports, protocol, bytes, packets and ACCEPT/REJECT. It does not record packet contents or application payloads. A REJECT usually points to a security group or NACL.

