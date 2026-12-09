# 03 - Networking, Volumes and Docker Compose

> Part 3 of the Docker study guide. Assumes you know images, containers, and Dockerfiles (files 01 and 02).

## What you will learn

- How container networking works under the hood (network namespaces, virtual ethernet pairs, Linux bridges, NAT).
- The network drivers: **bridge**, **host**, **none**, **overlay**, **macvlan** (and ipvlan), and when to use each.
- Why a **user-defined bridge** network is better than the default one, and how **container DNS** lets containers find each other by name.
- **Port publishing** in depth, and the three directions of traffic: container to container, container to host, host (and outside world) to container.
- Storage: **volumes** vs **bind mounts** vs **tmpfs**, data persistence, file permissions, and how to **back up and restore** volumes.
- **Docker Compose** in depth: services, networks, volumes, env files and variable interpolation, `depends_on` with health conditions, profiles, override files, scaling, `docker compose watch` for development, secrets and configs.
- A complete **local development stack**: React + Node.js API + ASP.NET Core API + Postgres + SQL Server + Redis.

## Table of contents

1. [Networking: why and how](#1-networking-why-and-how)
2. [Network drivers](#2-network-drivers)
3. [Default bridge vs user-defined bridge](#3-default-bridge-vs-user-defined-bridge)
4. [Container DNS and service discovery](#4-container-dns-and-service-discovery)
5. [Port publishing in depth](#5-port-publishing-in-depth)
6. [Traffic directions: who talks to whom](#6-traffic-directions-who-talks-to-whom)
7. [Network commands and debugging](#7-network-commands-and-debugging)
8. [Storage: why containers need volumes](#8-storage-why-containers-need-volumes)
9. [Volumes](#9-volumes)
10. [Bind mounts](#10-bind-mounts)
11. [tmpfs mounts](#11-tmpfs-mounts)
12. [Permissions on mounted data](#12-permissions-on-mounted-data)
13. [Backup and restore](#13-backup-and-restore)
14. [Docker Compose: the why](#14-docker-compose-the-why)
15. [The Compose file, field by field](#15-the-compose-file-field-by-field)
16. [Environment variables and env files](#16-environment-variables-and-env-files)
17. [depends_on and healthchecks](#17-depends_on-and-healthchecks)
18. [Profiles](#18-profiles)
19. [Override files and multiple environments](#19-override-files-and-multiple-environments)
20. [Scaling](#20-scaling)
21. [Compose watch for development](#21-compose-watch-for-development)
22. [Secrets and configs in Compose](#22-secrets-and-configs-in-compose)
23. [Compose CLI cheat sheet](#23-compose-cli-cheat-sheet)
24. [Full local dev stack example](#24-full-local-dev-stack-example)
25. [Common mistakes](#25-common-mistakes)
26. [Key takeaways](#26-key-takeaways)
27. [Interview questions](#27-interview-questions)

---

## 1. Networking: why and how

### 1.1 The goal

Real apps are several pieces talking over the network: the React app calls the API, the API calls Postgres and Redis, a worker calls the API. In containers, each piece is its own isolated process with its own **network namespace** (its own network stack). So we need a way to:

- let containers talk to **each other**,
- let **users** (browsers, other servers) reach some containers,
- let containers reach the **internet** (to call payment providers, email services),
- keep everything else **closed**.

### 1.2 The building blocks (simple version)

Three Linux features do the work:

1. **Network namespace**: each container gets its own network stack: its own interfaces (`eth0`, `lo`), IP address, routing table, and ports.
2. **veth pair** (virtual ethernet pair): a virtual cable with two ends. One end goes inside the container (appears as `eth0`); the other end stays on the host.
3. **Linux bridge**: a virtual network **switch** on the host. All the host-side cable ends plug into it, so containers on the same bridge can talk.

Plus **NAT** (network address translation, done with iptables or nftables rules) so containers can reach the outside world through the host's IP, and so published ports forward traffic in.

Analogy: the bridge is an **office network switch**. Each container is a **desk computer** with its own cable into the switch. The host is the **office router** to the internet. Port publishing is the **reception desk** that forwards visitors from the building's front door to a specific desk.

```text
                        HOST (Linux)
  +-------------------------------------------------------------------+
  |                                                                   |
  |   Container "api"            Container "db"                       |
  |   +---------------+          +---------------+                    |
  |   | eth0          |          | eth0          |                    |
  |   | 172.18.0.2    |          | 172.18.0.3    |                    |
  |   +-------+-------+          +-------+-------+                    |
  |           | veth pair                | veth pair                  |
  |   +-------+--------------------------+-------+                    |
  |   |        bridge "br-a1b2" (172.18.0.1)     |  <- virtual switch |
  |   +--------------------+---------------------+                    |
  |                        |  iptables/nftables: NAT + port forwards  |
  |                  +-----+------+                                   |
  |                  |  eth0 host | 203.0.113.10                      |
  +------------------+-----+------+-----------------------------------+
                           |
                       Internet / LAN
```

You do not need to manage any of this by hand. Docker creates and removes it for you. But knowing the picture makes troubleshooting much easier.

---

## 2. Network drivers

A **network driver** decides how a Docker network is built. List networks:

```bash
$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
7c1e2d3f4a5b   bridge    bridge    local
8d2f3e4a5b6c   host      host      local
9e3a4b5c6d7e   none      null      local
```

These three exist on every Docker host.

### 2.1 bridge (the default)

- A private internal network on **one host**, using a Linux bridge.
- Containers get private IPs (e.g. `172.17.0.x` on the default bridge, `172.18.0.x`+ on user-defined ones; exact ranges may differ).
- Reach the outside world via NAT. Reached from outside only through **published ports**.
- **Use for**: almost everything on a single host. Compose creates a bridge network for each project automatically.

### 2.2 host

- **No network isolation**: the container uses the **host's** network stack directly. If the app listens on port 3000, it is on the host's port 3000. No NAT, no `-p` needed (ports flags are ignored).
- Slightly better network performance (no NAT, no bridge), useful for very high packet rates or apps that need many dynamic ports.
- Downsides: port conflicts with other containers and the host; less isolation.
- On Docker Desktop (Windows/Mac), "host" means the hidden Linux VM, not your laptop (newer Desktop versions offer host networking as an opt-in feature; behaviour differs from Linux).

```bash
$ docker run -d --network host nginx     # nginx now on host port 80 directly
```

### 2.3 none

- Only a loopback interface (`lo`). No external network at all.
- **Use for**: batch jobs that must not have network access (processing sensitive files), security-hardened tasks.

```bash
$ docker run --rm --network none alpine ping -c1 8.8.8.8
ping: sendto: Network unreachable
```

### 2.4 overlay

- A network that spans **multiple Docker hosts**. Containers on different machines can talk as if on one switch. Traffic is wrapped (encapsulated, using VXLAN) between hosts; optional encryption.
- Used by **Docker Swarm** (Docker's built-in orchestrator). Requires Swarm mode (`docker swarm init`).
- Kubernetes does not use Docker overlay networks; it uses its own CNI plugins (e.g. the AWS VPC CNI on EKS, Calico, Cilium) for the same purpose.

```text
   Host A                              Host B
  +----------------+                  +----------------+
  | api (10.0.1.5) |                  | db (10.0.1.9)  |
  +-------+--------+                  +--------+-------+
          |   overlay network "backend" (10.0.1.0/24)  |
          +-------------- VXLAN tunnel ----------------+
                    over the real network
```

### 2.5 macvlan (and ipvlan)

- Gives a container its **own MAC address and IP on the physical LAN**, so it looks like a separate physical machine on the network.
- **Use for**: legacy apps or network appliances that must appear as their own device on the LAN, or monitoring tools that expect a real network presence.
- Caveats: needs the network card/switch to allow multiple MAC addresses (often blocked on cloud VPCs and Wi-Fi), and by default the host itself cannot talk to its macvlan containers.
- **ipvlan** is similar but shares the host's MAC address; works in more environments.

### 2.6 Summary table

| Driver | Scope | Isolation | Typical use |
|---|---|---|---|
| bridge | single host | Yes, NAT | Default for apps on one host, Compose |
| host | single host | None (shares host network) | Max network performance, many ports |
| none | single host | Total (no network) | Sandboxed jobs |
| overlay | multi-host | Yes | Docker Swarm services across nodes |
| macvlan / ipvlan | single host, on LAN | Container is a LAN device | Legacy apps needing a LAN IP |

---

## 3. Default bridge vs user-defined bridge

### 3.1 The default `bridge` network

If you do not specify `--network`, containers join the default network called `bridge` (interface `docker0` on the host). It has two big limitations:

1. **No DNS by name.** Containers can only reach each other by **IP address**, and IPs change every time a container restarts. (The old `--link` flag worked around this; it is deprecated.)
2. **Everything is together.** Every container started without `--network` lands on it, so unrelated apps can reach each other.

```bash
$ docker run -d --name db -e POSTGRES_PASSWORD=pw postgres:17
$ docker run --rm alpine ping -c1 db
ping: bad address 'db'          # no name resolution on the default bridge
```

### 3.2 User-defined bridge networks

Create your own bridge network and attach containers to it:

```bash
$ docker network create appnet
$ docker run -d --name db  --network appnet -e POSTGRES_PASSWORD=pw postgres:17
$ docker run --rm --network appnet alpine ping -c1 db
PING db (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.091 ms
```

Advantages:

- **Automatic DNS**: containers find each other by **container name** (and by network aliases, and in Compose by **service name**).
- **Better isolation**: only containers on this network can talk to each other.
- You can **connect and disconnect** running containers: `docker network connect appnet api`.
- Configurable subnet, gateway, and options.

**Rule: always use user-defined networks.** Docker Compose does this for you automatically: each project gets a network called `<project>_default`.

### 3.3 Multiple networks for segmentation

A container can join several networks. Use this to separate tiers, like firewall zones:

```text
     frontend network                  backend network
   +-------------------+          +------------------------+
   |  web (nginx)      |          |                        |
   |        |          |          |                        |
   |        v          |          |                        |
   |       api  <------+----------+-->  api                |
   |                   |          |       |                |
   +-------------------+          |       v                |
                                  |   postgres   redis     |
                                  +------------------------+
   web can reach api, but web CANNOT reach postgres or redis.
```

```bash
$ docker network create frontend
$ docker network create --internal backend      # --internal: no internet access at all
$ docker run -d --name pg    --network backend -e POSTGRES_PASSWORD=pw postgres:17
$ docker run -d --name api   --network backend myapi:1.0
$ docker network connect frontend api
$ docker run -d --name web   --network frontend -p 8080:8080 myweb:1.0
```

`--internal` creates a network with no route to the outside world, a good choice for databases.

---

## 4. Container DNS and service discovery

### 4.1 How it works

On user-defined networks, Docker runs an **embedded DNS server** at the special address `127.0.0.11` inside each container. Look at a container's resolver config:

```bash
$ docker exec api cat /etc/resolv.conf
nameserver 127.0.0.11
options ndots:0
```

When `api` looks up `db`, the embedded DNS answers with `db`'s current IP on the shared network. Names it does not know (like `api.stripe.com`) are forwarded to the host's DNS servers.

```text
 api container                    Docker embedded DNS             db container
 +--------------+   "db?"         +------------------+            +-----------+
 | connect to   | --------------> | 127.0.0.11       |            | 172.18.0.3|
 | db:5432      | <-------------- | db = 172.18.0.3  |            |           |
 +--------------+   172.18.0.3    +------------------+            +-----------+
```

### 4.2 Names you can use

- **Container name**: `--name db`.
- **Network alias**: `--network-alias database` (several containers can share one alias; DNS returns all of them, a simple form of round-robin).
- **Compose service name**: in Compose, the key under `services:` (e.g. `postgres`) is resolvable. Scaled services return several IPs.

So the connection string in your API is just:

```text
Host=postgres;Port=5432;Database=payments;Username=app;Password=...
Server=sqlserver,1433;Database=Payments;User Id=sa;Password=...;TrustServerCertificate=True
redis:6379
```

### 4.3 Why not use IPs?

Container IPs are assigned dynamically and change when containers are recreated. Hard-coding IPs breaks on the next deploy. Always use names.

### 4.4 Caching gotcha

Some clients cache DNS results forever (for example, nginx resolves `proxy_pass` hostnames once at start-up). If the `api` container is recreated with a new IP, nginx keeps calling the old IP and returns 502. Fixes for nginx: use a `resolver 127.0.0.11 valid=10s;` directive with a variable in `proxy_pass`, or restart nginx after the backend changes. In .NET, `HttpClient` connection pooling can also hold old connections; `SocketsHttpHandler.PooledConnectionLifetime` limits that.

---

## 5. Port publishing in depth

### 5.1 What publishing does

A container on a bridge network has a private IP that only the host can reach. **Publishing** (`-p`) tells Docker to forward traffic from a **host port** to a **container port**.

```bash
$ docker run -d --name api -p 8080:3000 payments-api:1.0.0
```

```text
Browser -> http://localhost:8080 -> [host port 8080] --(Docker forwards)--> [container 172.18.0.2:3000] -> node app
```

### 5.2 Syntax variants

| Flag | Meaning |
|---|---|
| `-p 8080:3000` | Host port 8080 on **all** host interfaces -> container 3000 |
| `-p 127.0.0.1:8080:3000` | Only on host's localhost (not reachable from the LAN) |
| `-p 3000` | Random free host port -> container 3000 |
| `-p 8080:3000/udp` | UDP instead of TCP |
| `-p 5000-5010:5000-5010` | A range |
| `-P` | All `EXPOSE`d ports to random host ports |

Check mappings:

```bash
$ docker port api
3000/tcp -> 0.0.0.0:8080
3000/tcp -> [::]:8080
```

### 5.3 Rules to remember

- Order is **HOST:CONTAINER**.
- Two containers can use the same **container** port, but not the same **host** port: `Bind for 0.0.0.0:8080 failed: port is already allocated`.
- The app inside must listen on **`0.0.0.0`** (all interfaces), not `127.0.0.1`. If your Node app does `app.listen(3000, '127.0.0.1')`, it listens only on the container's own loopback, and forwarded traffic arriving on `eth0` is refused. This is one of the most common "port not reachable" bugs. ASP.NET Core in official images already listens on all interfaces (`http://+:8080`).
- You do **not** need to publish ports for container-to-container traffic on the same network. Publish only what users or the host must reach. **Do not publish database ports in production.**

### 5.4 Security warning: published ports and host firewalls

On Linux, Docker inserts its own iptables rules for published ports. These rules are evaluated **before** many host firewall tools such as `ufw`. So `-p 5432:5432` can expose your database to the internet **even if ufw says the port is blocked**. Defences:

- Bind to localhost: `-p 127.0.0.1:5432:5432`.
- Do not publish internal services at all.
- Use cloud security groups (AWS) in front of the host, and put rules in the `DOCKER-USER` iptables chain if you must filter on the host.

---

## 6. Traffic directions: who talks to whom

### 6.1 Container to container

Put both on the same user-defined network and use the **service/container name** and the **container port** (not the published host port).

```javascript
// Node API inside the "api" container talking to Postgres in the "postgres" container
const pool = new Pool({ host: 'postgres', port: 5432, user: 'app', password: process.env.DB_PASSWORD, database: 'payments' });
```

Common mistake: using `localhost:5432`. Inside a container, `localhost` means **that container itself**, not the host and not other containers.

### 6.2 Container to the host

Sometimes a container must reach something running on your machine, e.g. a SQL Server installed on Windows, or an API you are debugging in Visual Studio.

- **Docker Desktop (Windows/Mac)**: use the special name **`host.docker.internal`**.
- **Linux**: add it yourself with the special value `host-gateway`:

```bash
$ docker run --add-host=host.docker.internal:host-gateway ...
```

```yaml
# compose
services:
  api:
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

On Linux the host's service must listen on an interface the bridge can reach (not only `127.0.0.1`).

### 6.3 Host or outside world to container

Through **published ports** (section 5). Browser on your laptop -> `localhost:8080` -> container. In production, usually a load balancer (AWS ALB) sends traffic to the published port, or (in ECS/Kubernetes) straight to the container IP.

### 6.4 Container to the internet

Works by default on bridge networks through NAT. The traffic leaves with the host's IP. If calls to the internet fail:

- Check DNS (`docker exec api nslookup api.stripe.com`).
- Corporate proxies: set `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` (Docker Desktop has proxy settings; for builds pass them as build args, which are predefined).
- Corporate TLS inspection: the container may not trust the company's root certificate; add it to the image's CA store.

### 6.5 Summary diagram

```text
                          +-----------------------------------------+
   Browser / ALB          |  HOST                                   |
   ------------>  :8080 --+--> [web container :8080]                |
                          |          |  http://api:3000 (DNS)       |
                          |          v                              |
                          |    [api container :3000] --> internet   |
                          |          |  postgres:5432                |
                          |          v                              |
                          |    [postgres container :5432]           |
                          |          (no published port)            |
                          |                                         |
                          |  api --> host.docker.internal:1433 -->  |
                          |          SQL Server on the host         |
                          +-----------------------------------------+
```

---

## 7. Network commands and debugging

```bash
$ docker network ls
$ docker network create --driver bridge --subnet 10.20.0.0/24 appnet
$ docker network inspect appnet               # subnet, gateway, connected containers + IPs
$ docker network connect appnet api
$ docker network disconnect appnet api
$ docker network rm appnet
$ docker network prune                        # remove unused networks
$ docker inspect -f '{{json .NetworkSettings.Networks}}' api
```

The **netshoot** image is a Swiss-army knife for network debugging (curl, dig, nslookup, tcpdump, iperf, netcat, ss...):

```bash
# Join the same network and test DNS + connectivity
$ docker run --rm -it --network appnet nicolaka/netshoot
~ # dig +short postgres
172.18.0.3
~ # nc -zv postgres 5432
Connection to postgres 5432 port [tcp/postgresql] succeeded!
~ # curl -s http://api:3000/health
{"status":"ok"}

# Share an existing container's network namespace (sees exactly what it sees)
$ docker run --rm -it --network container:api nicolaka/netshoot ss -lntp
State  Recv-Q Send-Q Local Address:Port  Peer Address:Port
LISTEN 0      511    127.0.0.1:3000      0.0.0.0:*        <- listening on localhost only! bug found
```

A debugging checklist for "service A cannot reach service B":

1. Are they on the **same network**? `docker network inspect <net>`.
2. Does the **name resolve**? `nslookup b` from A (or netshoot).
3. Is B **listening on 0.0.0.0** and the right port? `ss -lntp` inside B.
4. Is B **healthy** and not restarting? `docker ps`, `docker logs b`.
5. Is A using the **container port**, not the published host port?
6. Any `--internal` network or firewall in the path?

---


## 8. Storage: why containers need volumes

From file 01: each container has a thin **writable layer** on top of its read-only image. That layer:

- is **deleted** with the container (`docker rm`), and every deploy replaces containers;
- lives only on that one host;
- is slower for heavy writes (copy-on-write overhead);
- is hard to back up or inspect from outside.

So anything that must survive a container's replacement (database files, uploaded documents, generated reports) must live **outside** the container's writable layer. Docker offers three kinds of mounts:

```text
                 +-----------------------------------------------+
                 |                 Container                     |
                 |   /var/lib/postgresql/data   /app/src   /tmp  |
                 +--------+-------------------+---------+--------+
                          |                   |         |
                    VOLUME (Docker-managed)   |    TMPFS (RAM only)
                          |             BIND MOUNT
                          v                   v
          /var/lib/docker/volumes/     /home/you/code/api/src
           pgdata/_data  (host disk)    (any host path you choose)
```

| Type | Where data lives | Managed by | Survives container removal | Typical use |
|---|---|---|---|---|
| **Volume** | Docker's storage area on the host (`/var/lib/docker/volumes/...`) or a volume driver (NFS, cloud) | Docker | Yes | Databases, persistent app data, production |
| **Bind mount** | Any path on the host you choose | You | Yes (it is just a host folder) | Local development (live code), config files, host sockets |
| **tmpfs** | Host memory (RAM) | Kernel | **No** (gone when container stops) | Temporary or sensitive scratch data |

---

## 9. Volumes

### 9.1 What a volume is

A **volume** is a storage area created and managed by Docker. You give it a name; Docker decides where to store it. It is independent of any container: create it once, attach it to many containers over time.

Analogy: a volume is an **external USB drive** that you plug into whichever computer (container) currently needs it. Throw away the computer, the drive keeps the data.

### 9.2 Using volumes

```bash
$ docker volume create pgdata
$ docker run -d --name pg \
    -e POSTGRES_PASSWORD=devpw \
    -v pgdata:/var/lib/postgresql/data \
    postgres:17

# Same with the more explicit --mount syntax (recommended in scripts: clearer, stricter)
$ docker run -d --name pg \
    -e POSTGRES_PASSWORD=devpw \
    --mount type=volume,source=pgdata,target=/var/lib/postgresql/data \
    postgres:17
```

Prove persistence:

```bash
$ docker exec -it pg psql -U postgres -c "CREATE TABLE t(id int); INSERT INTO t VALUES (42);"
INSERT 0 1
$ docker rm -f pg
$ docker run -d --name pg -e POSTGRES_PASSWORD=devpw -v pgdata:/var/lib/postgresql/data postgres:17
$ docker exec -it pg psql -U postgres -c "SELECT * FROM t;"
 id
----
 42
(1 row)
```

The container was destroyed, the data survived.

Note: the data path is image-specific. For the official Postgres image up to version 17 it is `/var/lib/postgresql/data`; the Postgres 18+ images changed the recommended mount to `/var/lib/postgresql` (with a version-specific sub-folder). SQL Server uses `/var/opt/mssql`. MySQL uses `/var/lib/mysql`. Redis uses `/data`. Always check the image's documentation page for its data directory.

### 9.3 Volume commands

```bash
$ docker volume ls
DRIVER    VOLUME NAME
local     pgdata
local     3f9a1c...e2b        <- an anonymous volume (random name)

$ docker volume inspect pgdata
[
  {
    "Driver": "local",
    "Mountpoint": "/var/lib/docker/volumes/pgdata/_data",
    "Name": "pgdata",
    "Scope": "local"
  }
]

$ docker volume rm pgdata             # fails if a container (even stopped) uses it
$ docker volume prune                 # remove unused anonymous volumes (newer Docker)
$ docker volume prune -a              # remove ALL unused volumes, named too. DANGER.
```

On Docker Desktop, `Mountpoint` is inside the hidden Linux VM, not on your Windows/Mac file system.

### 9.4 Named vs anonymous volumes

- **Named volume**: `-v pgdata:/var/lib/...`. Easy to find, reuse, back up.
- **Anonymous volume**: `-v /var/lib/...` (only a container path), or created by a `VOLUME` instruction in the image when you do not mount anything. Gets a random name, easy to lose track of, piles up on disk. `docker rm -v` removes a container's anonymous volumes.

Always prefer named volumes for data you care about.

### 9.5 Volume pre-population

When you mount an **empty named volume** onto a container path that already has files in the image, Docker **copies the image's files into the volume** first. Bind mounts do not do this: a bind mount **hides** whatever the image had at that path. This difference explains many "my files disappeared" surprises (see the `node_modules` trick in section 10.3).

### 9.6 Volume drivers

The default `local` driver stores data on the host disk. Other drivers or options store it elsewhere:

```bash
# local driver mounting an NFS share
$ docker volume create --driver local \
    --opt type=nfs --opt o=addr=10.0.0.5,rw --opt device=:/exports/reports \
    reports
```

In the cloud, you usually do not use Docker volume drivers. Instead, the orchestrator attaches storage: on AWS ECS, Amazon EFS (shared file system) or EBS volumes; on Kubernetes, PersistentVolumes. And for databases in production, you usually use a **managed database** (Amazon RDS for SQL Server/Postgres) rather than a container with a volume.

### 9.7 Read-only volumes

```bash
$ docker run -v config:/app/config:ro myapp
$ docker run --mount type=volume,source=config,target=/app/config,readonly myapp
```

---

## 10. Bind mounts

### 10.1 What a bind mount is

A **bind mount** maps an **existing host path** (file or folder) into the container. Both sides see the same files in real time. Docker does not manage it; it is just your folder.

```bash
# Mount the current folder's src into the container (live code for development)
$ docker run -d -p 3000:3000 -v "$(pwd)/src:/app/src" payments-api:dev

# --mount syntax: errors if the host path does not exist (the -v form silently creates an empty folder)
$ docker run --mount type=bind,source="$(pwd)/src",target=/app/src payments-api:dev

# Read-only config file
$ docker run -v "$(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro" nginx:1.27
```

Windows paths: in PowerShell use `${PWD}`; in Git Bash `$(pwd)` works; paths like `C:\code\api` work in Docker Desktop but performance is better from inside WSL2.

### 10.2 When to use bind mounts

- **Local development**: edit code in VS Code on the host, the container sees changes instantly, and a file watcher (nodemon, `dotnet watch`, Vite) reloads.
- Mounting a **single config file** into a container.
- Sharing **host resources** such as `/var/run/docker.sock` (dangerous: root-equivalent) or certificates.

Avoid bind mounts in production: they tie the container to the host's folder layout, and give the container direct access to host files.

### 10.3 The node_modules problem in development

You bind-mount your whole project into `/app`. Your host has a Windows/macOS `node_modules` (or none). The container's Linux `node_modules` from the image is **hidden** by the bind mount. Result: `Cannot find module` or `invalid ELF header`.

Fix: mount an extra **anonymous or named volume** on `/app/node_modules`. The more specific mount wins over that sub-path, and (because it is a volume) it is pre-populated from the image:

```yaml
services:
  api:
    build: .
    volumes:
      - ./:/app                 # bind mount: live code
      - /app/node_modules       # volume: keep the container's own node_modules
```

Same idea in .NET: keep `bin/` and `obj/` out of the bind mount, or mount volumes over them, so the Windows build output does not clash with the Linux one.

Today, **`docker compose watch`** (section 21) is often a cleaner alternative to bind mounts for development.

### 10.4 Volume vs bind mount, side by side

| | Volume | Bind mount |
|---|---|---|
| Location | Docker-managed area | Any host path |
| Created by | `docker volume create` or automatically | Must exist (with `--mount`) |
| Pre-populated from image | Yes (if empty) | No (it hides image content) |
| Portability | Good (no host path assumptions) | Tied to host folder layout |
| Performance on Docker Desktop | Good (inside the VM) | Slower across the Windows/Mac boundary |
| Backup | Via a helper container or driver | Normal host backup |
| Best for | Databases, persistent data, prod | Dev live code, config files |

---

## 11. tmpfs mounts

A **tmpfs mount** is a folder stored in the host's **memory** only. It is never written to disk and disappears when the container stops.

```bash
$ docker run -d --tmpfs /tmp:rw,size=64m,mode=1777 myapp
$ docker run -d --mount type=tmpfs,target=/app/cache,tmpfs-size=67108864 myapp
```

Use it for:

- **Scratch space** for a container with a **read-only root filesystem** (`--read-only` plus `--tmpfs /tmp`). Very common security hardening (file 04).
- **Sensitive temporary data** you do not want written to disk (decrypted files, temporary keys).
- Fast temporary caches.

Limits: memory counts toward the container's memory limit; Linux only; data is lost on stop.

---

## 12. Permissions on mounted data

The most common volume error: **`permission denied`**.

### 12.1 Why it happens

Linux checks permissions with **numeric UIDs and GIDs**, not names. Inside a container, your app may run as UID 1000 (`node`) or 1654 (`app` in .NET images) or 999 (`postgres`). If the mounted folder belongs to UID 0 (root) on the host, or to your host user with another UID, the app cannot write.

```bash
$ docker run --rm -u 1000 -v "$(pwd)/uploads:/app/uploads" node:22-alpine \
    sh -c 'touch /app/uploads/x'
touch: /app/uploads/x: Permission denied

$ ls -ln uploads
drwxr-xr-x 2 0 0 4096 Dec  9 10:00 uploads        # owned by UID 0, not writable for 1000
```

### 12.2 Fixes

1. **Prepare ownership in the image** for named volumes: create the folder and `chown` it to the app user **before** `VOLUME`/mount. An empty named volume copies the folder **with its ownership** from the image.

   ```dockerfile
   RUN mkdir -p /app/uploads && chown -R node:node /app/uploads
   USER node
   ```

2. **Fix ownership on the host** for bind mounts: `sudo chown -R 1000:1000 ./uploads`.
3. **Run with a matching UID** in development: `docker run -u "$(id -u):$(id -g)" ...` so files created in the bind mount belong to you, not root.
4. **One-off init container** that fixes ownership of a volume before the app starts (common in Compose and Kubernetes).
5. On **SELinux** hosts (RHEL, Fedora), bind mounts may also need the `:z` (shared) or `:Z` (private) suffix so the container is allowed to access the files: `-v ./data:/data:Z`.

Never "fix" it with `chmod 777` on production data, and avoid running as root just to dodge the error.

---

## 13. Backup and restore

### 13.1 Rule one: use the database's own tools

For databases, a **logical backup** made by the database itself is the safest. Copying raw data files while the database is running can give you a corrupt, inconsistent copy.

```bash
# Postgres: dump to a file on the host
$ docker exec pg pg_dump -U postgres -d payments -Fc > payments_2026-12-09.dump
# restore into a fresh container
$ docker exec -i pg pg_restore -U postgres -d payments --clean < payments_2026-12-09.dump

# SQL Server: back up inside the container, then copy the file out
$ docker exec sql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$SA_PASSWORD" -C \
    -Q "BACKUP DATABASE [Payments] TO DISK = N'/var/opt/mssql/backup/Payments.bak' WITH INIT"
$ docker cp sql:/var/opt/mssql/backup/Payments.bak ./Payments.bak

# Restore: copy in and RESTORE
$ docker cp ./Payments.bak sql:/var/opt/mssql/backup/Payments.bak
$ docker exec sql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$SA_PASSWORD" -C \
    -Q "RESTORE DATABASE [Payments] FROM DISK = N'/var/opt/mssql/backup/Payments.bak' WITH REPLACE"
```

(The path of `sqlcmd` inside the SQL Server image has changed between image versions; `mssql-tools18` is current for SQL Server 2022 images. The `-C` flag trusts the server certificate.)

### 13.2 Backing up any volume as a tar file

The classic pattern: run a temporary container that mounts **the volume** and **a host folder**, and tar one into the other.

```bash
# Backup volume "uploads" into ./backup/uploads.tar.gz
$ docker run --rm \
    -v uploads:/data:ro \
    -v "$(pwd)/backup:/backup" \
    alpine tar czf /backup/uploads.tar.gz -C /data .

# Restore into a (new, empty) volume "uploads"
$ docker volume create uploads
$ docker run --rm \
    -v uploads:/data \
    -v "$(pwd)/backup:/backup" \
    alpine sh -c "tar xzf /backup/uploads.tar.gz -C /data"
```

For a database volume, **stop the database container first** (or use the DB's dump tool) so the files are consistent.

### 13.3 In production

- Prefer managed databases (RDS) with automated backups and point-in-time recovery.
- Store files in object storage (Amazon S3) rather than container volumes. (The reader's app already stores files in S3, which is exactly right for containers.)
- If you must keep data on volumes (EBS/EFS), use AWS Backup or snapshots, and **test restores** regularly.

---

## 14. Docker Compose: the why

### 14.1 The pain without Compose

Starting the local stack by hand:

```bash
docker network create appnet
docker volume create pgdata
docker run -d --name postgres --network appnet -e POSTGRES_PASSWORD=... -v pgdata:/var/lib/postgresql/data postgres:17
docker run -d --name redis --network appnet redis:7-alpine
docker build -t api ./api && docker run -d --name api --network appnet -p 3000:3000 -e DB_HOST=postgres ... api
docker build -t web ./web && docker run -d --name web --network appnet -p 8080:8080 web
```

Long, error-prone, and hard to share. Stopping, rebuilding, and cleaning up is just as painful.

### 14.2 What Compose is

**Docker Compose** is a tool to define and run **multi-container applications** from one YAML file, usually `compose.yaml` (older name: `docker-compose.yml`, still supported). One command starts everything with the right networks, volumes, environment variables, and start order.

```bash
$ docker compose up -d       # create networks/volumes, build images if needed, start all services
$ docker compose down        # stop and remove containers and the network (volumes kept)
```

Analogy: if a Dockerfile is the **recipe for one dish**, the Compose file is the **menu for the whole dinner**: which dishes, in which order, on which table.

Notes:

- Today's Compose is **v2**, a Docker CLI plugin: `docker compose` (space). The old Python `docker-compose` (hyphen) is retired.
- The top-level `version:` key is **obsolete** and ignored (you may see a warning). Leave it out.
- The format is the open **Compose Specification**, also supported by other tools (Podman Compose and some cloud services).
- Compose is mainly a **single-host** tool: perfect for local development, CI integration tests, and small deployments on one VM. For multi-host production you use an orchestrator (ECS, Kubernetes). File 04 discusses this.

---

## 15. The Compose file, field by field

### 15.1 Top-level structure

```yaml
name: fintech                 # project name (default: folder name); prefixes containers, networks, volumes

services:                     # the containers to run
  api: { ... }
  postgres: { ... }

networks:                     # custom networks (optional; a "default" network is created anyway)
  backend: {}

volumes:                      # named volumes
  pgdata: {}

secrets:                      # secret files (section 22)
  db_password:
    file: ./secrets/db_password.txt

configs:                      # non-secret config files
  nginx_conf:
    file: ./nginx.conf
```

Compose creates resources with the project name as prefix: container `fintech-api-1`, network `fintech_default`, volume `fintech_pgdata`.

### 15.2 A service, with the most used keys

```yaml
services:
  api:
    # Either build from source...
    build:
      context: ./api                 # build context folder
      dockerfile: Dockerfile         # relative to context
      target: runtime                # multi-stage target
      args:
        NODE_VERSION: "22"
      secrets: [npmrc]               # build secrets
    # ...and/or name the image (used as the tag when building, or pulled if no build)
    image: myuser/payments-api:${API_TAG:-dev}

    container_name: payments-api     # fixed name (prevents scaling; usually leave it out)
    command: ["node", "dist/server.js"]       # overrides CMD
    entrypoint: ["/sbin/tini", "--"]          # overrides ENTRYPOINT
    working_dir: /app
    user: "1000:1000"

    ports:
      - "3000:3000"                  # HOST:CONTAINER, always quote
      - "127.0.0.1:9229:9229"        # Node debugger, localhost only
    expose:
      - "3000"                       # documentation / internal only

    environment:
      NODE_ENV: development
      DB_HOST: postgres
      DB_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD must be set}
    env_file:
      - ./api/.env.local

    volumes:
      - ./api/src:/app/src           # bind mount
      - api_node_modules:/app/node_modules
      - type: tmpfs
        target: /tmp

    networks:
      - backend
      - frontend

    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started

    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 15s

    restart: unless-stopped
    init: true                       # adds tini as PID 1
    read_only: false
    stop_grace_period: 30s
    extra_hosts:
      - "host.docker.internal:host-gateway"

    deploy:
      replicas: 1
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          memory: 256M

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    labels:
      com.example.team: payments
    profiles: []                     # section 18
```

You will rarely use all of these at once. The essentials: `build`/`image`, `ports`, `environment`/`env_file`, `volumes`, `depends_on`, `healthcheck`, `networks`, `restart`.

Notes:

- `deploy.resources.limits` **is** applied by `docker compose up` (not only in Swarm) for CPU and memory.
- `ports` values should be **quoted**: YAML can misread unquoted values like `22:22` as a base-60 number.
- `build` + `image` together: Compose builds and tags the image with that name, so you can push it later with `docker compose push`.

### 15.3 Networks in Compose

By default, every service joins `<project>_default` and can reach every other service by **service name**. Custom networks give you segmentation:

```yaml
services:
  web:
    networks: [frontend]
  api:
    networks: [frontend, backend]
  postgres:
    networks:
      backend:
        aliases: [db]                # also reachable as "db"

networks:
  frontend: {}
  backend:
    internal: true                   # no internet access
  shared:
    external: true                   # created outside this project (docker network create shared)
    name: company-shared
```

`external: true` lets two Compose projects share one network (for example, a shared reverse proxy project and several app projects).

### 15.4 Volumes in Compose

```yaml
services:
  postgres:
    image: postgres:17
    volumes:
      - pgdata:/var/lib/postgresql/data          # named volume
      - ./db/init:/docker-entrypoint-initdb.d:ro # bind mount: init scripts run on first start

volumes:
  pgdata: {}                                      # Compose creates "fintech_pgdata"
  legacy:
    external: true                                # must already exist; Compose will not create/delete it
```

Important: `docker compose down` **keeps** named volumes. `docker compose down -v` **deletes** them (your local database is gone). Use `-v` on purpose to reset to a clean state.

The official Postgres and MySQL images run scripts from `/docker-entrypoint-initdb.d` **only when the data directory is empty** (first start). If you change init scripts and nothing happens, it is because the volume already has data; recreate it with `down -v`.

---


## 16. Environment variables and env files

There are **two different things** that both involve `.env` files. Mixing them up is the number one Compose confusion.

### 16.1 Interpolation: variables used **inside the Compose file**

Compose replaces `${VAR}` in `compose.yaml` with values from your **shell environment** or from a file named **`.env`** in the project directory (next to `compose.yaml`).

```text
# .env  (project directory)
API_TAG=1.4.2
POSTGRES_VERSION=17
DB_PASSWORD=devpassword
WEB_PORT=5173
```

```yaml
services:
  postgres:
    image: postgres:${POSTGRES_VERSION:-17}
  api:
    image: myuser/payments-api:${API_TAG}
  web:
    ports:
      - "${WEB_PORT:-5173}:5173"
```

Syntax:

| Expression | Meaning |
|---|---|
| `${VAR}` | Value of VAR (empty if unset, with a warning) |
| `${VAR:-default}` | Default if VAR is unset **or empty** |
| `${VAR-default}` | Default only if VAR is unset |
| `${VAR:?message}` | Fail with message if unset or empty |
| `$$` | A literal `$` (needed when a command inside the container should expand a variable itself) |

Check the result after interpolation and merging:

```bash
$ docker compose config          # prints the final, fully resolved file
```

Use `--env-file ./envs/staging.env` to use a different interpolation file.

### 16.2 Container environment: variables **inside the container**

These are set for the process in the container:

```yaml
services:
  api:
    environment:                    # inline (map or list form)
      NODE_ENV: development
      DB_HOST: postgres
      DB_PASSWORD: ${DB_PASSWORD}   # interpolated from .env, then passed in
    env_file:                       # whole file passed into the container
      - ./api/.env.local
      - path: ./api/.env.override
        required: false             # do not fail if missing (newer Compose versions)
```

The `.env` in the project directory is **not** automatically passed into containers. It only feeds `${...}` in the Compose file. To pass a file's contents into a container, use `env_file:`.

### 16.3 Precedence (highest wins), simplified

For a container's environment:

1. `docker compose run -e VAR=...` on the command line
2. `environment:` in the Compose file (with interpolated values from your shell or `.env`)
3. `env_file:` files
4. `ENV` in the image's Dockerfile

### 16.4 ASP.NET Core and Node specifics

```yaml
services:
  reports-api:
    environment:
      ASPNETCORE_ENVIRONMENT: Development              # picks appsettings.Development.json
      ConnectionStrings__Default: "Server=sqlserver,1433;Database=Reports;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=True"
      Features__EnableOnboardingFeature: "true"        # nested config with double underscores
  api:
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://app:${DB_PASSWORD}@postgres:5432/payments
```

### 16.5 Secrets hygiene

- Commit a `.env.example` with dummy values; add `.env` and `*.env.local` to `.gitignore`.
- Environment variables are visible through `docker inspect` and to anything that can read the process environment. For real production secrets, use a secret manager (file 04). For local development, env files are acceptable with dummy passwords.

---

## 17. depends_on and healthchecks

### 17.1 The problem

The API starts, tries to connect to Postgres, but Postgres is still initialising (it takes several seconds on first start; SQL Server can take much longer). The API crashes: `ECONNREFUSED` or `A network-related or instance-specific error occurred`.

### 17.2 Plain depends_on is not enough

```yaml
services:
  api:
    depends_on:
      - postgres
```

This short form only controls **start order**: Compose starts the Postgres **container** first. It does not wait until Postgres is **ready to accept connections**.

### 17.3 The long form with conditions

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d postgres"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  migrate:
    build: ./api
    command: ["node", "dist/migrate.js"]
    depends_on:
      postgres:
        condition: service_healthy

  api:
    build: ./api
    depends_on:
      postgres:
        condition: service_healthy            # wait until healthcheck passes
        restart: true                         # restart api if postgres is restarted (newer Compose)
      migrate:
        condition: service_completed_successfully   # wait until migrations exit with code 0
      redis:
        condition: service_started            # just started (default)
```

| Condition | Waits for |
|---|---|
| `service_started` | The dependency's container has started (default) |
| `service_healthy` | The dependency's **healthcheck** reports healthy |
| `service_completed_successfully` | The dependency **ran and exited with code 0** (one-off jobs: migrations, seeding) |

```text
time --->
postgres:  [starting.....(healthcheck failing)....][healthy]
migrate:                                             [run migrations][exit 0]
api:                                                                  [start]
```

### 17.4 Healthchecks for common services

```yaml
# Postgres
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-postgres}"]

# SQL Server 2022 (sqlcmd path depends on image version; note $$ so the container expands the variable)
healthcheck:
  test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$${MSSQL_SA_PASSWORD}\" -C -Q 'SELECT 1' -b -o /dev/null"]
  interval: 10s
  timeout: 5s
  retries: 12
  start_period: 30s

# MySQL
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]

# Redis
healthcheck:
  test: ["CMD", "redis-cli", "ping"]

# HTTP API (Alpine has wget)
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
```

`CMD` runs the program directly; `CMD-SHELL` runs the string through `/bin/sh` (needed for variables and `||`).

### 17.5 Still write resilient code

`depends_on` only works at start-up and only within Compose. In production (ECS, Kubernetes), there is no such ordering and databases can restart at any time. Your app should **retry connections** with backoff (EF Core's `EnableRetryOnFailure`, Polly in .NET, retry loops in Node) and report "not ready" on its readiness endpoint until dependencies work.

---

## 18. Profiles

**Profiles** let you mark some services as optional. They start only when their profile is activated.

```yaml
services:
  api:        { build: ./api }               # no profile: always starts
  postgres:   { image: postgres:17 }

  adminer:                                   # DB admin UI: only when asked
    image: adminer:4
    ports: ["8081:8080"]
    profiles: ["tools"]

  mailpit:                                   # fake SMTP server with web UI for testing emails
    image: axllent/mailpit
    ports: ["8025:8025"]
    profiles: ["tools"]

  e2e:                                       # end-to-end tests
    build: ./e2e
    profiles: ["test"]
    depends_on:
      api: { condition: service_healthy }
```

```bash
$ docker compose up -d                          # api + postgres
$ docker compose --profile tools up -d          # + adminer + mailpit
$ COMPOSE_PROFILES=tools,test docker compose up # several profiles via env var
$ docker compose run --rm e2e                   # running a service directly also activates it
```

Use profiles for admin tools, test runners, rarely used services, or heavy components (e.g. SQL Server) that not every developer needs.

---

## 19. Override files and multiple environments

### 19.1 Automatic override

If a file named `compose.override.yaml` (or `docker-compose.override.yml`) exists next to `compose.yaml`, `docker compose up` **merges it automatically**. Typical split:

- `compose.yaml`: the shared, production-like definition.
- `compose.override.yaml`: local development extras (bind mounts, debug ports, dev commands). Often git-ignored or kept as a sample.

```yaml
# compose.yaml
services:
  api:
    image: myuser/payments-api:${API_TAG:-latest}
    environment:
      NODE_ENV: production
```

```yaml
# compose.override.yaml (merged automatically in dev)
services:
  api:
    build:
      context: ./api
      target: dev
    environment:
      NODE_ENV: development
    ports:
      - "3000:3000"
      - "9229:9229"
    command: ["npm", "run", "dev"]
```

### 19.2 Explicit files with -f

```bash
$ docker compose -f compose.yaml -f compose.ci.yaml up --abort-on-container-exit
$ docker compose -f compose.yaml -f compose.prod.yaml config    # preview the merged result
```

When you pass `-f`, the automatic override is **not** loaded unless you list it.

### 19.3 Merge rules (simplified)

- Single values (`image`, `command`, `environment.KEY`) in later files **replace** earlier ones.
- Lists like `ports`, `expose`, `dns` are **combined**.
- `environment`, `labels`, `volumes` (by container path) are **merged** by key.
- Newer Compose supports `!reset` and `!override` YAML tags to remove or fully replace a value from an earlier file.

### 19.4 Other reuse tools

```yaml
# include: pull in another project's compose file (newer Compose)
include:
  - ../shared-infra/compose.yaml

# extends: reuse a service definition
services:
  worker:
    extends:
      file: common.yaml
      service: node-base
    command: ["node", "dist/worker.js"]

# YAML anchors and the x- extension fields
x-common-env: &common-env
  TZ: UTC
  LOG_LEVEL: info

services:
  api:
    environment:
      <<: *common-env
      PORT: "3000"
```

---

## 20. Scaling

Run several copies (replicas) of a service:

```bash
$ docker compose up -d --scale api=3
$ docker compose ps
NAME            SERVICE   STATUS
fintech-api-1   api       running
fintech-api-2   api       running
fintech-api-3   api       running
```

Or in the file: `deploy: { replicas: 3 }`.

Rules:

- A fixed **host port** (`"3000:3000"`) cannot be shared by three containers: the second fails with "port is already allocated". Either publish no host port and put a reverse proxy in front, or use a port range (`"3000-3002:3000"`).
- `container_name` prevents scaling (names must be unique).
- DNS for the service name returns **all** replica IPs. A reverse proxy (nginx, Traefik, Caddy) on the same network can load balance across them.

```yaml
services:
  api:
    build: ./api
    deploy: { replicas: 3 }       # no ports published
  proxy:
    image: nginx:1.27-alpine
    ports: ["8080:80"]
    volumes: ["./proxy.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on: [api]
```

Scaling with Compose on one machine is good for testing concurrency issues (e.g. "does our app work with 3 instances behind a load balancer? are sessions shared? do background jobs run twice?"). Real production scaling across machines is an orchestrator's job.

---

## 21. Compose watch for development

### 21.1 Why

Bind mounts for live reload work, but have problems: slow on Windows/macOS file sharing, `node_modules` clashes, file-watcher events not crossing the VM boundary. **`docker compose watch`** watches your files on the host and **syncs** changed files into the container, or **rebuilds** the image when needed.

### 21.2 Configuration

```yaml
services:
  api:
    build:
      context: ./api
      target: dev
    command: ["npm", "run", "dev"]          # nodemon / tsx watch inside the container
    ports: ["3000:3000"]
    develop:
      watch:
        - action: sync                      # copy changed source files into the container
          path: ./api/src
          target: /app/src
          ignore:
            - "**/*.test.ts"
        - action: rebuild                   # dependencies changed: rebuild image + recreate container
          path: ./api/package.json
        - action: rebuild
          path: ./api/package-lock.json

  reports-api:
    build: ./reports-api
    develop:
      watch:
        - action: rebuild                   # .NET: recompile on change by rebuilding the image
          path: ./reports-api/src
        - action: sync+restart              # config change: copy and restart the container
          path: ./reports-api/appsettings.Development.json
          target: /app/appsettings.Development.json
```

| Action | What happens on change |
|---|---|
| `sync` | Files copied into the running container (your dev server reloads them) |
| `rebuild` | Image rebuilt and container replaced |
| `sync+restart` | Files copied, then the container is restarted |
| `sync+exec` (newer) | Files copied, then a command runs in the container |

Run it:

```bash
$ docker compose watch                # or: docker compose up --watch
[+] Running 4/4
 ...
Watch enabled
Syncing "api" after changes were detected
```

Requirements: the target folder must be writable by the container's user, and the image needs basic tools for the copy (most do; very minimal images may not).

---

## 22. Secrets and configs in Compose

### 22.1 Secrets

Compose can mount secrets as **files** at `/run/secrets/<name>` instead of putting them in environment variables. Files do not show up in `docker inspect` environment output or crash dumps of env vars, and many official images support `*_FILE` variables to read them.

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password     # official image reads the file
    secrets:
      - db_password

  api:
    build: ./api
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password           # your app reads the file

secrets:
  db_password:
    file: ./secrets/db_password.txt        # local file (git-ignored)
  stripe_key:
    environment: STRIPE_SECRET_KEY         # taken from an env var of the shell
```

Reading in Node:

```javascript
import { readFileSync } from 'node:fs';
const dbPassword = process.env.DB_PASSWORD_FILE
  ? readFileSync(process.env.DB_PASSWORD_FILE, 'utf8').trim()
  : process.env.DB_PASSWORD;
```

In ASP.NET Core, `builder.Configuration.AddKeyPerFile("/run/secrets", optional: true)` maps each file to a configuration key (file name = key; use `__` in the file name for nesting).

With plain Compose (not Swarm), secrets are bind-mounted files; they are protection against accidental exposure, not strong encryption. Production should use a real secret manager.

### 22.2 Configs

`configs` work the same way for non-secret files (e.g. nginx config):

```yaml
services:
  web:
    image: nginx:1.27-alpine
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf
configs:
  nginx_conf:
    file: ./nginx.conf
```

---

## 23. Compose CLI cheat sheet

```bash
docker compose up -d                    # start (build if needed) in the background
docker compose up -d --build            # force rebuild of images first
docker compose up -d api                # start only api (and its dependencies)
docker compose up --wait                # wait until services are running/healthy (great in CI)
docker compose down                     # stop + remove containers and networks (keeps volumes)
docker compose down -v                  # ...and delete named volumes (data reset!)
docker compose down --rmi local         # ...and remove images built by Compose
docker compose ps                       # status of the project's containers
docker compose logs -f api              # follow logs of one service
docker compose logs --tail=100          # last lines of all services
docker compose exec api sh              # shell in a running service container
docker compose exec postgres psql -U postgres
docker compose run --rm api npm test    # one-off container (does not publish ports unless --service-ports)
docker compose build api                # build images
docker compose pull                     # pull newer images
docker compose push                     # push images that have an image: name
docker compose restart api
docker compose stop / start
docker compose config                   # validate and show the final merged file
docker compose top                      # processes in each container
docker compose watch                    # dev sync/rebuild mode
docker compose -p other up -d           # use another project name (run two copies side by side)
docker compose ls                       # list Compose projects on this machine
```

`exec` vs `run`: `exec` runs a command in the **existing** container of a service; `run` creates a **new** container for that service (useful for one-off tasks like migrations or tests).

---

## 24. Full local dev stack example

Goal: one command gives every developer a working fintech stack:

- **web**: React (Vite dev server with hot reload), port 5173.
- **api**: Node.js + Express API using **Postgres** and **Redis**, port 3000.
- **reports-api**: ASP.NET Core API using **SQL Server**, port 8080 (optional profile, because SQL Server is heavy).
- **postgres**, **sqlserver**, **redis**.
- **migrate**: one-off job that runs DB migrations before the API starts.
- **adminer** and **mailpit**: optional tools.

### 24.1 Folder layout

```text
fintech-dev/
  compose.yaml
  .env                      # local values (git-ignored)
  .env.example              # committed
  db/
    init/01-extensions.sql
  web/
    Dockerfile
    vite.config.ts
    package.json ...
  api/
    Dockerfile
    package.json ...
    src/server.ts
    src/migrate.ts
  reports-api/
    Dockerfile
    Reports.Api.csproj ...
```

### 24.2 Architecture

```text
 Browser
   |  http://localhost:5173
   v
+------------------+   /api/* proxied by Vite    +------------------+
| web (Vite dev)   | --------------------------> | api (Node)       |
| :5173            |                              | :3000            |
+------------------+                              +----+--------+----+
        |  /reports/* proxied                          |        |
        v                                              v        v
+------------------+                          +----------+  +--------+
| reports-api      |                          | postgres |  | redis  |
| (.NET) :8080     |                          | :5432    |  | :6379  |
+--------+---------+                          +----------+  +--------+
         |
         v
+------------------+     networks:  frontend = web, api, reports-api
| sqlserver :1433  |                backend  = api, reports-api, postgres, redis, sqlserver (internal)
+------------------+
```

### 24.3 `.env.example`

```text
# Copy to .env and change values. Never commit .env.
COMPOSE_PROJECT_NAME=fintech
POSTGRES_PASSWORD=devpassword
SA_PASSWORD=Dev_Strong_Passw0rd!
JWT_SECRET=dev-only-secret-change-me
WEB_PORT=5173
API_PORT=3000
REPORTS_PORT=8080
```

### 24.4 `api/Dockerfile` (with a dev target)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS base
WORKDIR /app
COPY package.json package-lock.json ./

FROM base AS dev
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
CMD ["npm", "run", "dev"]                    # e.g. "tsx watch src/server.ts"

FROM base AS build
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### 24.5 `web/Dockerfile` (dev target) and Vite config

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS dev
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
```

```typescript
// web/vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    host: '0.0.0.0',          // listen on all interfaces inside the container
    port: 5173,
    proxy: {
      '/api': { target: 'http://api:3000', changeOrigin: true, rewrite: (p) => p.replace(/^\/api/, '') },
      '/reports': { target: 'http://reports-api:8080', changeOrigin: true }
    }
  }
});
```

The browser only talks to `localhost:5173`; Vite (inside the container) forwards to `api` and `reports-api` by service name. No CORS setup needed in dev.

### 24.6 `compose.yaml`

```yaml
name: ${COMPOSE_PROJECT_NAME:-fintech}

x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  # ---------- Frontend ----------
  web:
    build:
      context: ./web
      target: dev
    ports:
      - "${WEB_PORT:-5173}:5173"
    networks: [frontend]
    depends_on:
      api:
        condition: service_healthy
    develop:
      watch:
        - action: sync
          path: ./web/src
          target: /app/src
        - action: sync
          path: ./web/public
          target: /app/public
        - action: rebuild
          path: ./web/package-lock.json
    logging: *default-logging

  # ---------- Node API ----------
  api:
    build:
      context: ./api
      target: dev
    environment:
      NODE_ENV: development
      PORT: "3000"
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD}@postgres:5432/payments
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET:?set JWT_SECRET in .env}
      SMTP_HOST: mailpit
      SMTP_PORT: "1025"
    ports:
      - "${API_PORT:-3000}:3000"
      - "127.0.0.1:9229:9229"            # Node inspector for VS Code debugging
    networks: [frontend, backend]
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 6
      start_period: 20s
    init: true
    develop:
      watch:
        - action: sync
          path: ./api/src
          target: /app/src
        - action: rebuild
          path: ./api/package-lock.json
    logging: *default-logging

  migrate:
    build:
      context: ./api
      target: dev
    command: ["npx", "tsx", "src/migrate.ts"]
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD}@postgres:5432/payments
    networks: [backend]
    depends_on:
      postgres:
        condition: service_healthy
    restart: "no"

  # ---------- .NET API (optional, heavy SQL Server) ----------
  reports-api:
    profiles: ["dotnet"]
    build:
      context: ./reports-api
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ASPNETCORE_HTTP_PORTS: "8080"
      ConnectionStrings__Default: "Server=sqlserver,1433;Database=Reports;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=True"
      Redis__Configuration: "redis:6379"
    ports:
      - "${REPORTS_PORT:-8080}:8080"
    networks: [frontend, backend]
    depends_on:
      sqlserver:
        condition: service_healthy
      redis:
        condition: service_healthy
    develop:
      watch:
        - action: rebuild
          path: ./reports-api
          ignore: ["bin/", "obj/"]
    logging: *default-logging

  # ---------- Data stores ----------
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: payments
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d:ro
    ports:
      - "127.0.0.1:5432:5432"            # local GUI tools only; not exposed to the LAN
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d payments"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    logging: *default-logging

  sqlserver:
    profiles: ["dotnet"]
    image: mcr.microsoft.com/mssql/server:2022-latest
    # platform: linux/amd64     # uncomment on Apple Silicon if no arm64 image is available for your tag
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: ${SA_PASSWORD:?set SA_PASSWORD in .env}
      MSSQL_PID: Developer
    volumes:
      - mssqldata:/var/opt/mssql
    ports:
      - "127.0.0.1:1433:1433"
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$${MSSQL_SA_PASSWORD}\" -C -Q 'SELECT 1' -b -o /dev/null"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s
    deploy:
      resources:
        limits:
          memory: 2G                     # SQL Server needs at least about 2 GB
    logging: *default-logging

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    networks: [backend]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    logging: *default-logging

  # ---------- Tools (optional) ----------
  adminer:
    profiles: ["tools"]
    image: adminer:4
    ports: ["127.0.0.1:8081:8080"]
    networks: [backend, frontend]

  mailpit:
    image: axllent/mailpit
    ports: ["127.0.0.1:8025:8025"]       # web UI to read test emails
    networks: [backend]

networks:
  frontend: {}
  backend: {}      # not "internal" here, because Postgres/SQL Server ports are published for local tools

volumes:
  pgdata: {}
  mssqldata: {}
  redisdata: {}
```

Note that `mailpit` has no profile, so it starts by default. That is on purpose: the `api` sends email through it (`SMTP_HOST: mailpit`), so email works out of the box in dev.

### 24.7 Running it

```bash
$ cp .env.example .env
$ docker compose up -d --wait
[+] Running 8/8
 ✔ Network fintech_frontend    Created
 ✔ Network fintech_backend     Created
 ✔ Volume "fintech_pgdata"     Created
 ✔ Container fintech-postgres-1  Healthy
 ✔ Container fintech-redis-1     Healthy
 ✔ Container fintech-migrate-1   Exited
 ✔ Container fintech-api-1       Healthy
 ✔ Container fintech-web-1       Started
```

(Output format varies by Compose version.)

What you should see:

- http://localhost:5173 shows the React app; API calls under `/api` work.
- `docker compose ps` shows `postgres`, `redis`, `api` as `healthy`, and `migrate` as `exited (0)`.
- Mail sent by the API appears at http://localhost:8025.

Start the .NET part and the tools too:

```bash
$ docker compose --profile dotnet --profile tools up -d --wait
$ curl -s localhost:8080/health
Healthy
```

Development loop:

```bash
$ docker compose watch                 # edit files in web/src or api/src: changes appear in seconds
$ docker compose logs -f api
$ docker compose exec postgres psql -U app -d payments
$ docker compose run --rm api npm test
$ docker compose down                  # stop, keep data
$ docker compose down -v               # stop and wipe databases (fresh start)
```

### 24.8 Problems you will likely hit

| Symptom | Cause | Fix |
|---|---|---|
| `api` exits: `ECONNREFUSED postgres:5432` | DB not ready, or `depends_on` without condition | Healthcheck + `condition: service_healthy`; retries in code |
| `sqlserver` keeps restarting / unhealthy | Weak `SA_PASSWORD` (policy requires length + complexity), or not enough memory | Stronger password; give Docker Desktop more RAM; check `docker compose logs sqlserver` |
| Browser cannot open `localhost:5173` | Vite listening on 127.0.0.1 in the container | `--host 0.0.0.0` |
| Changes not picked up | Not running `watch`, or editing outside the watched path | `docker compose watch`; check `path` |
| Init SQL scripts did not run | Volume already had data | `docker compose down -v` and start again |
| `port is already allocated` | Something on your machine already uses 5432/1433/3000 | Change the host port in `.env` |
| SQL Server image fails on Apple Silicon | No native arm64 image for that tag | `platform: linux/amd64` with Rosetta emulation enabled in Docker Desktop; check whether a newer SQL Server image tag supports arm64 |

---

## 25. Common mistakes

| Mistake | Fix |
|---|---|
| Using `localhost` to reach another container | Use the service name (`postgres`, `api`) |
| Using the published host port between containers | Use the container port (`postgres:5432`, not `:15432`) |
| Containers on the default bridge, expecting DNS | User-defined networks (Compose does this) |
| App listening on `127.0.0.1` inside the container | Listen on `0.0.0.0` |
| Publishing database ports to `0.0.0.0` on servers | Do not publish, or bind to `127.0.0.1` |
| Database data in the container layer | Named volume |
| `docker compose down -v` by accident | Know that `-v` deletes volumes; back up first |
| Confusing `.env` (interpolation) with `env_file` (container env) | Read section 16 again |
| Short-form `depends_on` and expecting readiness | Long form + healthcheck |
| Bind-mounting the project over `node_modules` | Extra volume on `/app/node_modules`, or `compose watch` |
| Permission denied on volumes | Match UIDs, `chown` in the image, `:Z` on SELinux |
| Using `container_name` and then scaling | Remove `container_name` |

---

## 26. Key takeaways

- Containers get their own network namespace, connected by **veth pairs** to a **Linux bridge**; NAT connects them to the outside.
- Drivers: **bridge** (default, single host), **host** (no isolation), **none** (no network), **overlay** (multi-host, Swarm), **macvlan/ipvlan** (container as LAN device).
- Always use **user-defined networks**: they give **DNS by name** via Docker's embedded DNS (`127.0.0.11`) and better isolation. Segment tiers with multiple networks and `internal: true`.
- **Publishing** maps HOST:CONTAINER. Publish only what must be reachable; apps must listen on `0.0.0.0`; Docker's iptables rules can bypass host firewalls like ufw.
- `localhost` inside a container is the container. Use service names between containers, `host.docker.internal` (+ `host-gateway` on Linux) to reach the host.
- **Volumes** (Docker-managed, for data), **bind mounts** (host folders, for dev and config), **tmpfs** (RAM, for scratch/sensitive data). Back up databases with their own tools; volumes with a tar helper container.
- **Compose** defines a multi-container app in one YAML file. Know: services, networks, volumes, `.env` interpolation vs `env_file`, `depends_on` conditions with healthchecks, profiles, override files, scaling limits, `watch`, secrets/configs.
- Compose is for **one host**: dev, CI, small deployments. Production at scale needs an orchestrator.

---

## 27. Interview questions

**1. What network drivers does Docker have?**
bridge (default, private network on one host with NAT), host (shares the host's network stack, no isolation), none (loopback only), overlay (spans multiple hosts, used by Swarm), and macvlan/ipvlan (container gets its own address on the physical LAN). Plugins can add more.

**2. Default bridge vs user-defined bridge?**
The default bridge has no DNS by container name (only IPs, which change) and puts all unrelated containers together. User-defined bridges provide automatic DNS by name and alias, isolate groups of containers, and allow connecting/disconnecting at run time. Always use user-defined networks.

**3. How do containers find each other?**
Through Docker's embedded DNS server at 127.0.0.11 on user-defined networks. It resolves container names, network aliases, and Compose service names to current container IPs, and forwards other queries to the host's DNS.

**4. What does `-p 8080:80` do?**
It publishes container port 80 on host port 8080 (on all host interfaces), so traffic to host:8080 is forwarded via NAT rules to the container's port 80. Use `127.0.0.1:8080:80` to restrict it to localhost.

**5. What is the difference between EXPOSE and -p?**
EXPOSE is metadata documenting the container's listening port. `-p` actually creates a host port mapping. Containers on the same network can talk on any listening port without either.

**6. Why can't my API connect to the database at `localhost:5432`?**
Inside a container, localhost refers to the container itself. Use the database container's name or Compose service name (`postgres:5432`) on a shared network.

**7. How does a container reach a service running on the host?**
Use `host.docker.internal` on Docker Desktop. On Linux, add `--add-host=host.docker.internal:host-gateway` (or `extra_hosts` in Compose), and ensure the host service listens on an interface reachable from the bridge.

**8. My container port is published but I get "connection refused". What do you check?**
Whether the app listens on 0.0.0.0 rather than 127.0.0.1 inside the container, whether it uses the port you mapped, whether the container is running and healthy, the mapping with `docker port`, and host firewalls or cloud security groups.

**9. Volumes vs bind mounts vs tmpfs?**
Volumes are managed by Docker, portable, pre-populated from the image, ideal for persistent data like databases. Bind mounts map a specific host path, ideal for development and config files but tied to the host layout. tmpfs is in-memory and non-persistent, used for scratch or sensitive temporary data and with read-only root filesystems.

**10. How do you persist database data in Docker?**
Mount a named volume at the database's data directory (e.g. `/var/lib/postgresql/data` for Postgres 17, `/var/opt/mssql` for SQL Server). The data survives container removal. In production, prefer managed databases like RDS.

**11. How do you back up a Docker volume?**
For databases, use the DB's tools (`pg_dump`, `BACKUP DATABASE`) through `docker exec`. For generic volumes, run a temporary container mounting the volume and a host folder and `tar` the contents; stop writers first for consistency.

**12. What is Docker Compose and when would you use it?**
A tool to define and run multi-container apps from a YAML file: services, networks, volumes, env, dependencies. Used for local development stacks, integration tests in CI, and simple single-host deployments. Not a multi-host orchestrator.

**13. Does `depends_on` wait for the database to be ready?**
Not by default; the short form only orders container start. Use the long form with `condition: service_healthy` plus a healthcheck on the dependency, or `service_completed_successfully` for one-off jobs like migrations. The app should still retry connections.

**14. What is the difference between the `.env` file and `env_file`?**
The `.env` file in the project directory provides values for `${VAR}` interpolation in the Compose file. `env_file:` passes a file's variables into the container's environment. They are separate mechanisms.

**15. What are Compose profiles?**
A way to mark services as optional. Services with a profile start only when that profile is enabled (`--profile tools` or `COMPOSE_PROFILES`), useful for admin tools, test runners, or heavy optional components.

**16. How do override files work?**
`compose.override.yaml` is merged automatically on top of `compose.yaml`; with `-f` you choose files explicitly, later files overriding earlier ones (single values replaced, maps merged, some lists combined). Common split: base file plus dev overrides.

**17. Why does `docker compose up --scale api=3` fail with "port is already allocated"?**
Each replica tries to bind the same fixed host port. Remove the host port mapping and put a reverse proxy in front, or use a host port range. Also remove `container_name`.

**18. What does `docker compose down -v` do?**
Stops and removes containers and networks, and also deletes named volumes declared in the file, wiping their data. Without `-v`, volumes are kept.

**19. What is `docker compose watch`?**
A development mode that watches host files and, per rule, syncs changes into the running container, rebuilds the image, or syncs and restarts. It avoids bind-mount performance and node_modules issues.

**20. How do you handle secrets in Compose?**
Use top-level `secrets:` mounted as files at `/run/secrets/<name>`, with `*_FILE` env vars the app or official images read. Keep secret files out of Git. For production, use a proper secret manager (AWS Secrets Manager, Key Vault) via the orchestrator.

**21. What is the overlay network used for?**
Connecting containers on different Docker hosts as if on one network, using VXLAN encapsulation. It is used in Docker Swarm. Kubernetes uses CNI plugins instead.

**22. Why can a published port be reachable even though ufw blocks it?**
Docker programs iptables rules for published ports that are evaluated before ufw's rules, so the traffic bypasses ufw. Bind to 127.0.0.1, avoid publishing internal services, filter in the `DOCKER-USER` chain, and rely on cloud security groups.

