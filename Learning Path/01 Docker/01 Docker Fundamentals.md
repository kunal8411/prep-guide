# 01 - Docker Fundamentals

> Part 1 of the Docker study guide. Start here. No previous Docker knowledge is needed.

## What you will learn

- Why containers were invented and which real problems they solve ("works on my machine", dependency hell, slow onboarding, unpredictable deployments).
- What a container really is under the hood (spoiler: it is a normal Linux process with walls around it).
- How containers differ from virtual machines (VMs), and when you would still pick a VM.
- The difference between an **image** and a **container**, and how they relate.
- How image **layers** and the **union filesystem** work, and why they make Docker fast.
- What a **registry** is (Docker Hub, Amazon ECR, Azure ACR) and how images are named.
- The Docker architecture: the `docker` CLI, the `dockerd` daemon, `containerd`, `runc`, and the OCI standards.
- Linux **namespaces** and **cgroups** explained simply.
- The container lifecycle: created, running, paused, stopped, removed.
- The essential CLI commands (`run`, `ps`, `logs`, `exec`, `stop`, `rm`, `images`, `pull`, `inspect`, `stats`) with their most useful flags.
- How Docker runs on Windows and macOS (a hidden Linux VM, WSL2).

## Table of contents

1. [The problem: why containers exist](#1-the-problem-why-containers-exist)
2. [What is a container?](#2-what-is-a-container)
3. [Containers vs virtual machines](#3-containers-vs-virtual-machines)
4. [Images vs containers](#4-images-vs-containers)
5. [Layers and the union filesystem](#5-layers-and-the-union-filesystem)
6. [Registries and image names](#6-registries-and-image-names)
7. [Docker architecture: CLI, dockerd, containerd, runc, OCI](#7-docker-architecture-cli-dockerd-containerd-runc-oci)
8. [Linux namespaces and cgroups](#8-linux-namespaces-and-cgroups)
9. [The container lifecycle](#9-the-container-lifecycle)
10. [Essential CLI commands](#10-essential-cli-commands)
11. [How Docker runs on Windows and macOS](#11-how-docker-runs-on-windows-and-macos)
12. [Your first full session: a walk-through](#12-your-first-full-session-a-walk-through)
13. [Common beginner mistakes](#13-common-beginner-mistakes)
14. [Key takeaways](#14-key-takeaways)
15. [Interview questions](#15-interview-questions)

---

## 1. The problem: why containers exist

### 1.1 "It works on my machine"

Imagine your team builds a fintech web app. It has:

- a React frontend,
- an ASP.NET Core API on .NET 10,
- a Node.js worker that sends emails,
- SQL Server for data.

A new developer joins. To run the app they must install:

- the right Node.js version (not the one another project needs),
- the right .NET SDK,
- SQL Server (on a Mac this is painful),
- maybe an ODBC driver, an OpenSSL version, a timezone database, fonts for PDF reports...

It takes two days. Then something still breaks: their Node version is 22, the project was built on 20, and one native package fails to compile. Everyone says the famous sentence: **"It works on my machine."**

Now think about the servers. The test server was set up by hand two years ago. The production server was set up by a different person. They have slightly different OS patches, different library versions, different environment variables. A release works in test and fails in production. Nobody knows why.

The root cause is simple: **the app depends on its environment, and the environment is different everywhere.**

### 1.2 Dependency hell

"Dependency hell" means: two programs on the same machine need different, incompatible versions of the same thing.

Example:

- App A needs `libssl 1.1`.
- App B needs `libssl 3`.
- Both must run on the same server.

Installing one can break the other. With languages it is the same story: one project needs Python 3.9, another 3.12; one needs Node 18, another Node 22. Tools like `nvm` help for one language, but not for system libraries, databases, or OS packages.

### 1.3 What we really want

We want to put the app **together with everything it needs** (runtime, libraries, config files, OS tools) into one sealed box. Then:

- the box runs the same on a laptop, on a CI server, and in production;
- two boxes on the same machine do not see each other's libraries, so there is no conflict;
- starting a box is fast (seconds, not minutes);
- the box is described in a text file that lives in Git, so it is reviewed and versioned like code.

That box is a **container**.

### 1.4 Analogy: shipping containers

Before the 1950s, cargo was loaded onto ships piece by piece: sacks, barrels, boxes of all shapes. Loading was slow, things broke, and every port needed special handling.

Then came the standard steel **shipping container**. The ship, the crane, the truck, and the train do not care what is inside. They only know how to move a standard box.

Docker does the same for software. The server, the CI pipeline, and the cloud platform (AWS ECS, Kubernetes, Azure App Service) do not care if the box holds Node.js, .NET or Python. They only know how to run a standard container.

### 1.5 Benefits in one table

| Problem without containers | How containers help |
|---|---|
| Works on my machine, fails on the server | The same image runs everywhere |
| Two days of setup for new developers | `docker compose up` and the stack runs |
| Conflicting library versions | Each container has its own filesystem |
| Hand-configured, drifting servers | The environment is code (Dockerfile) in Git |
| Slow, risky deployments | Deploy = pull a new image and restart; rollback = run the old image |
| Hard to scale | Start more copies of the same image |

### 1.6 What containers do NOT solve

Be honest in interviews: containers are not magic.

- They do not fix bad code or bad architecture.
- They do not replace a database backup plan.
- They share the host kernel, so isolation is weaker than a VM (see section 3).
- They add a learning curve and new things to secure (images, registries).
- Running many containers across many servers needs an **orchestrator** (Kubernetes, Amazon ECS). Docker alone is mainly one machine.

---

## 2. What is a container?

### 2.1 The short definition

A **container** is a normal process (or a small group of processes) running on a Linux machine, with three things added:

1. **Its own view of the system** - it sees its own filesystem, its own process list, its own network interfaces, its own hostname. This is done with Linux **namespaces**.
2. **Limits on resources** - it can be told "you may use at most 512 MB of RAM and 1 CPU". This is done with Linux **control groups (cgroups)**.
3. **Its own filesystem** built from an **image** - the files the app needs (runtime, libraries, your code).

That is all. There is no second operating system inside. There is no hidden VM (on Linux). A container is a **fenced-in process**.

### 2.2 Analogy: the apartment building

Think of the Linux machine as an **apartment building**.

- The **building** (foundation, water pipes, electricity) is the **Linux kernel**. Everyone shares it.
- Each **apartment** is a **container**. It has its own door, its own furniture, its own mailbox. You cannot see into your neighbour's apartment.
- The building manager limits how much electricity and water each apartment may use. That is **cgroups**.
- The walls that stop you seeing your neighbours are **namespaces**.

A **virtual machine**, in contrast, is like building a **separate house** for each tenant, each with its own foundation and pipes. Stronger separation, but much more expensive.

### 2.3 Proof: a container is just a process

On a Linux host you can see this yourself:

```bash
$ docker run -d --name web nginx:1.27
3f1c2a9b8e7d...

$ ps aux | grep nginx
root     41230  0.0  0.1  11400  7600 ?  Ss  10:02  0:00 nginx: master process nginx -g daemon off;
101      41291  0.0  0.0  11860  2900 ?  S   10:02  0:00 nginx: worker process
```

The nginx processes appear in the **host's** process list. They are normal processes. Inside the container, however, nginx believes it is process ID 1 and sees almost nothing else:

```bash
$ docker exec web ps aux        # (if ps is installed in the image)
PID   USER     COMMAND
    1 root     nginx: master process nginx -g daemon off;
   29 nginx    nginx: worker process
```

Same process, two views. That is the PID namespace at work.

---

## 3. Containers vs virtual machines

### 3.1 What a virtual machine is

A **virtual machine (VM)** is a complete computer simulated in software. A program called a **hypervisor** (for example VMware ESXi, Hyper-V, KVM, or the Nitro hypervisor that runs Amazon EC2) splits one physical server into several virtual ones. Each VM has:

- its own virtual CPU, RAM, and disk,
- its own **full operating system** with its own kernel,
- then your app on top.

### 3.2 Side-by-side diagram

```text
        VIRTUAL MACHINES                          CONTAINERS
+-----------+-----------+-----------+    +-----------+-----------+-----------+
|  App A    |  App B    |  App C    |    |  App A    |  App B    |  App C    |
| bins/libs | bins/libs | bins/libs |    | bins/libs | bins/libs | bins/libs |
+-----------+-----------+-----------+    +-----------+-----------+-----------+
| Guest OS  | Guest OS  | Guest OS  |    |        Container runtime          |
| (kernel)  | (kernel)  | (kernel)  |    |     (Docker / containerd)         |
+-----------+-----------+-----------+    +-----------------------------------+
|            Hypervisor             |    |     Host OS (ONE shared kernel)   |
+-----------------------------------+    +-----------------------------------+
|          Physical server          |    |          Physical server or VM    |
+-----------------------------------+    +-----------------------------------+
```

The key difference: **VMs virtualise hardware; containers virtualise the operating system.** Each VM carries a whole OS. Containers share the host's kernel.

### 3.3 Comparison table

| Aspect | Virtual machine | Container |
|---|---|---|
| What is isolated | Whole machine, own kernel | Processes, sharing the host kernel |
| Size | Gigabytes (full OS) | Megabytes to a few hundred MB |
| Start time | Tens of seconds to minutes (OS boot) | Usually under a second to a few seconds |
| Density | Tens of VMs per server | Hundreds of containers per server |
| Isolation strength | Strong (hardware boundary) | Good, but weaker (shared kernel) |
| Can run a different OS kernel | Yes (Windows VM on Linux host) | No: Linux containers need a Linux kernel |
| Typical use | Run whole servers, strong multi-tenant isolation | Package and run individual apps and services |

### 3.4 They are often used together

In the real world you rarely choose one. On AWS, your Docker containers usually run **inside** an EC2 virtual machine (or inside a Firecracker micro-VM on AWS Fargate). The VM gives strong isolation between customers; containers give fast, dense packaging of apps inside it.

```text
+--------------------------------------------------+
| AWS physical server                              |
|  +--------------------------------------------+  |
|  | EC2 VM (Amazon Linux)                      |  |
|  |   +----------+  +----------+  +----------+ |  |
|  |   | API      |  | Worker   |  | nginx    | |  |
|  |   | container|  | container|  | container| |  |
|  |   +----------+  +----------+  +----------+ |  |
|  +--------------------------------------------+  |
+--------------------------------------------------+
```

### 3.5 When a VM is still the better choice

- You need a different kernel or OS (for example a Windows-only legacy app on a Linux fleet).
- You run untrusted code from many customers and need a hard security boundary. (Middle ground: sandboxed runtimes such as gVisor or Kata Containers, or micro-VMs like Firecracker.)
- You need kernel modules or kernel tuning that would affect every container on the host.

### 3.6 Interview soundbite

"A VM virtualises the hardware and runs a full guest OS with its own kernel. A container virtualises the OS: it is an isolated process that shares the host kernel, using namespaces for isolation and cgroups for resource limits. So containers are smaller and start in about a second, but the isolation boundary is the kernel, which is weaker than a hypervisor. In the cloud we usually run containers inside VMs to get both."

---

## 4. Images vs containers

### 4.1 Definitions

- An **image** is a **read-only template**: a packaged filesystem (OS files, runtime, libraries, your app) plus metadata (which command to run, which port the app uses, environment variables). It never changes once built.
- A **container** is a **running (or stopped) instance** of an image. Docker takes the image, adds a thin writable layer on top, sets up namespaces and cgroups, and starts the process.

### 4.2 Analogies

| Analogy | Image | Container |
|---|---|---|
| Programming | A **class** | An **object** (instance) created from the class |
| Cooking | A **recipe** plus pre-packed ingredients | The **cooked dish** on the table |
| Software install | The **installer / ISO file** | The **installed, running program** |
| Houses | The **blueprint** | The **house** people live in |

From one class you can make many objects. From one image you can start many containers. Each container has its own state (its own writable layer), just like each object has its own fields.

### 4.3 Seeing both

```bash
$ docker pull node:22-alpine
22-alpine: Pulling from library/node
...
Status: Downloaded newer image for node:22-alpine

$ docker images
REPOSITORY   TAG         IMAGE ID       CREATED       SIZE
node         22-alpine   a1b2c3d4e5f6   2 weeks ago   160MB

$ docker run -d --name api1 node:22-alpine sleep 3600
$ docker run -d --name api2 node:22-alpine sleep 3600

$ docker ps
CONTAINER ID   IMAGE            COMMAND        STATUS         NAMES
9e8d7c6b5a41   node:22-alpine   "sleep 3600"   Up 3 seconds   api2
1a2b3c4d5e6f   node:22-alpine   "sleep 3600"   Up 8 seconds   api1
```

One image, two containers. (Exact sizes and IDs will differ on your machine.)

### 4.4 Changes inside a container do not change the image

```bash
$ docker exec api1 sh -c "echo hello > /tmp/note.txt"
$ docker exec api1 cat /tmp/note.txt
hello
$ docker exec api2 cat /tmp/note.txt
cat: can't open '/tmp/note.txt': No such file or directory
```

`api1` wrote a file into **its own** writable layer. `api2` and the image are untouched. When you delete `api1` with `docker rm`, the file is gone forever. This is why we say containers are **ephemeral** (short-lived, disposable) and why real data must live in **volumes** (covered in file 03).

### 4.5 How an image gets built

You describe the image in a **Dockerfile**, a text file of instructions. Example for a tiny Node.js API:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

Then:

```bash
$ docker build -t payments-api:1.0.0 .
$ docker run -d -p 3000:3000 payments-api:1.0.0
```

File 02 covers every Dockerfile instruction in depth.

---


## 5. Layers and the union filesystem

### 5.1 Why layers exist

Suppose you have ten microservices, all based on `node:22-alpine`. If every image were one big blob of files, each would store its own copy of Node.js and Alpine Linux. Ten copies of the same 150 MB. Pulling a new version would re-download everything.

Docker avoids this with **layers**.

### 5.2 What a layer is

A **layer** is a set of filesystem changes: "these files were added, these were changed, these were deleted". Each instruction in a Dockerfile that changes files (`RUN`, `COPY`, `ADD`) produces a new layer. An image is an **ordered stack of read-only layers** plus some metadata.

```text
Dockerfile                                Resulting image layers (bottom = first)
-----------------------------------       -----------------------------------------
FROM node:22-alpine                -->    L1-L4: layers of the node:22-alpine image
WORKDIR /app                       -->    (metadata + empty dir, tiny)
COPY package*.json ./              -->    L5: package.json, package-lock.json
RUN npm ci --omit=dev              -->    L6: node_modules/ (big)
COPY . .                           -->    L7: your source code (small, changes often)
CMD ["node","server.js"]           -->    (metadata only, no layer content)
```

Each layer is identified by a **content hash** (a SHA-256 digest of its contents). Two images that share a base share the same layer files on disk and in the registry. Pull `orders-api` after `payments-api`, and Docker says `Already exists` for the shared layers:

```bash
$ docker pull mycompany/orders-api:2.3.0
2.3.0: Pulling from mycompany/orders-api
a258b2a6b59a: Already exists
8f3c1d2e4b5a: Already exists
6d7e8f9a0b1c: Pull complete
...
```

### 5.3 The union filesystem (how layers become one folder)

A **union filesystem** stacks several directories on top of each other and shows them as **one** merged directory. Docker on Linux uses **OverlayFS** through the `overlay2` storage driver (newer Docker Engine versions can also use the containerd image store with its "snapshotters", but the idea is the same).

```text
                 What the container sees: one merged "/"
         +-------------------------------------------------+
         |  /app/server.js  /app/node_modules  /usr/bin/node |
         +-------------------------------------------------+
                               ^
                               | merged view (union mount)
     +-------------------------+------------------------------+
     |  Container layer (read-WRITE, thin, per container)      |  <- "upperdir"
     +---------------------------------------------------------+
     |  L7: COPY . .            (read-only)                     |
     |  L6: RUN npm ci          (read-only)                     |  <- "lowerdirs"
     |  L5: COPY package*.json  (read-only)                     |
     |  L1-L4: node:22-alpine   (read-only)                     |
     +---------------------------------------------------------+
```

Rules:

1. **Reading a file**: Docker looks from the top layer down and returns the first copy it finds.
2. **Writing a new file**: it goes into the container's writable layer only.
3. **Changing an existing file from a lower layer**: the file is first **copied up** into the writable layer, then changed. This is called **copy-on-write (CoW)**. The original in the image stays the same.
4. **Deleting a file from a lower layer**: Docker cannot really delete it (lower layers are read-only), so it puts a special marker called a **whiteout** file in the upper layer that hides it.

### 5.4 Consequences you must understand

These rules explain several interview favourites:

**(a) Deleting files in a later layer does not shrink the image.**

```dockerfile
RUN curl -o /tmp/big.tar.gz https://example.com/big.tar.gz   # layer +500 MB
RUN rm /tmp/big.tar.gz                                       # layer adds a whiteout; image is still +500 MB
```

Fix: do it in **one** `RUN` so the file never lands in any layer, or use a multi-stage build (file 02):

```dockerfile
RUN curl -o /tmp/big.tar.gz https://example.com/big.tar.gz \
 && tar -xzf /tmp/big.tar.gz -C /opt \
 && rm /tmp/big.tar.gz
```

**(b) Secrets copied in a layer stay in the image forever**, even if a later step deletes them. Anyone who pulls the image can extract that layer. Never `COPY .env` into an image.

**(c) Containers start fast** because nothing is copied at start. Docker just mounts existing layers and adds an empty writable layer.

**(d) Write-heavy workloads should not use the container layer.** Copy-on-write is slower than writing to a normal disk, and the data dies with the container. Databases must write to **volumes**.

**(e) Layer order matters for build speed.** Docker caches layers. If a layer changes, every layer **above** it must be rebuilt. That is why we copy `package.json` and install dependencies **before** copying the source code. (Detail in file 02.)

### 5.5 Inspecting layers

```bash
$ docker history payments-api:1.0.0
IMAGE          CREATED         CREATED BY                                      SIZE
4c5d6e7f8a9b   2 minutes ago   CMD ["node" "server.js"]                        0B
<missing>      2 minutes ago   EXPOSE map[3000/tcp:{}]                         0B
<missing>      2 minutes ago   COPY . . # buildkit                             48.2kB
<missing>      2 minutes ago   RUN /bin/sh -c npm ci --omit=dev # buildkit     21.7MB
<missing>      2 minutes ago   COPY package*.json ./ # buildkit                61.4kB
<missing>      2 minutes ago   WORKDIR /app                                    0B
<missing>      3 weeks ago     ...node base layers...                          ...
```

`<missing>` is normal: with modern builds, intermediate layers do not get their own image IDs. A popular third-party tool called **dive** shows the files inside each layer and helps find wasted space.

---

## 6. Registries and image names

### 6.1 What a registry is

A **registry** is a server that stores and serves images. Think of it as **"npm or NuGet for images"** or "GitHub for images".

- You **push** an image to a registry after building it (usually from CI).
- Servers **pull** the image from the registry to run it.

Common registries:

| Registry | Notes |
|---|---|
| **Docker Hub** (`docker.io`) | The default public registry. Hosts "Docker Official Images" such as `node`, `nginx`, `postgres`. Has pull rate limits for anonymous and free users. |
| **Amazon ECR** (Elastic Container Registry) | AWS private registry. Used by ECS, EKS, Lambda container images. Login via IAM. |
| **Azure Container Registry (ACR)** | Azure's private registry. |
| **GitHub Container Registry** (`ghcr.io`) | Linked to GitHub repos and Actions. |
| **Google Artifact Registry** | Google Cloud's registry. |
| **Microsoft Artifact Registry** (`mcr.microsoft.com`) | Where official .NET images live, e.g. `mcr.microsoft.com/dotnet/aspnet:10.0`. |
| **Self-hosted** | Harbor, JFrog Artifactory, Sonatype Nexus, or the simple `registry` image. |

### 6.2 Anatomy of an image name

```text
  registry host           namespace/repository         tag        digest (optional)
 +---------------------+ +------------------------+  +------+   +----------------------+
  123456789012.dkr.ecr.us-east-1.amazonaws.com/fintech/payments-api:1.4.2@sha256:9f86d0...
```

- **Registry host**: where the image lives. If you leave it out, Docker assumes `docker.io` (Docker Hub).
- **Repository**: the name of the image, often with a namespace (`fintech/payments-api`). For Docker Official Images the namespace is `library`, which is hidden: `nginx` really means `docker.io/library/nginx`.
- **Tag**: a human-friendly label such as `1.4.2`, `22-alpine`, or `latest`. If you leave it out, Docker assumes `:latest`.
- **Digest**: `sha256:...`, a hash of the image manifest. It identifies the exact content and **never changes**.

So these are the same:

```text
nginx
nginx:latest
docker.io/library/nginx:latest
```

### 6.3 Tags are movable; digests are not

A **tag is like a Git branch name**: it can be moved to point at a new image. `node:22-alpine` today is not the same bytes as `node:22-alpine` next month (it gets security patches).

A **digest is like a Git commit SHA**: it always points to the same content.

```bash
$ docker images --digests node
REPOSITORY   TAG         DIGEST                                                                    IMAGE ID
node         22-alpine   sha256:2f3a...e91c                                                        a1b2c3d4e5f6

$ docker pull node@sha256:2f3a...e91c   # always the exact same image
```

And `latest` does **not** mean "newest". It is just the default tag name. It points to whatever was last pushed with that tag, or to nothing at all. Never deploy `latest` to production. File 02 covers versioning strategy.

### 6.4 Manifests and multi-architecture images

When you pull `node:22-alpine`, the registry first returns a **manifest list** (also called an **image index**). It lists one image per CPU architecture: `linux/amd64`, `linux/arm64`, and others. Docker picks the one that matches your machine. That is why the same `docker pull node:22-alpine` works on an Intel laptop, an Apple Silicon Mac, and an AWS Graviton (ARM) server.

```text
node:22-alpine  (image index)
   |-- linux/amd64   -> manifest -> config + layers
   |-- linux/arm64   -> manifest -> config + layers
   |-- linux/arm/v7  -> manifest -> config + layers
```

### 6.5 Basic push and pull flow

```bash
# Log in (Docker Hub)
$ docker login
Username: myuser
Password: ********
Login Succeeded

# Give the local image a name that includes your Docker Hub namespace
$ docker tag payments-api:1.0.0 myuser/payments-api:1.0.0

# Upload
$ docker push myuser/payments-api:1.0.0
The push refers to repository [docker.io/myuser/payments-api]
5f70bf18a086: Pushed
...
1.0.0: digest: sha256:7d3e... size: 1786

# On any other machine
$ docker pull myuser/payments-api:1.0.0
```

Amazon ECR login and pushing are covered step by step in files 04 and 06.

---

## 7. Docker architecture: CLI, dockerd, containerd, runc, OCI

### 7.1 The big picture

"Docker" is not one program. It is a stack of programs, each doing one job.

```text
  You type:  docker run -d -p 8080:80 nginx
        |
        v
+------------------+      REST API over a Unix socket (/var/run/docker.sock)
|  docker  (CLI)   |  -------------------------------------------------+
+------------------+                                                   |
                                                                       v
                                                     +-------------------------------+
                                                     | dockerd  (Docker Engine /     |
                                                     |          Docker daemon)       |
                                                     | - images, builds (BuildKit)   |
                                                     | - networks, volumes           |
                                                     | - API, auth to registries     |
                                                     +---------------+---------------+
                                                                     | gRPC
                                                                     v
                                                     +-------------------------------+
                                                     | containerd                    |
                                                     | - pulls/stores image content  |
                                                     | - manages container lifecycle |
                                                     +---------------+---------------+
                                                                     |
                                                                     v
                                                     +-------------------------------+
                                                     | containerd-shim (one per      |
                                                     | container, keeps it alive     |
                                                     | if containerd restarts)       |
                                                     +---------------+---------------+
                                                                     |
                                                                     v
                                                     +-------------------------------+
                                                     | runc  (OCI runtime)           |
                                                     | - creates namespaces, cgroups |
                                                     | - starts your process, exits  |
                                                     +---------------+---------------+
                                                                     |
                                                                     v
                                                          your process (nginx)
                                                                     |
                                                         Linux kernel (shared)
```

### 7.2 Each piece explained

**`docker` (the CLI, or client)**. The command-line tool you type into. It does almost nothing itself. It turns your command into an HTTP request and sends it to the daemon. The daemon can be local or remote (`DOCKER_HOST=ssh://user@server` or Docker **contexts**: `docker context use prod`).

**`dockerd` (the Docker daemon, also called Docker Engine)**. A **daemon** is a background service that keeps running. `dockerd` exposes the Docker API, manages images, builds (through **BuildKit**, the modern build engine), networks, and volumes, and talks to registries. It usually runs as root, which matters for security (file 04).

**The Docker socket** `/var/run/docker.sock`. The Unix socket where `dockerd` listens. Anyone who can write to it can control Docker, which means they effectively have **root on the host**. Never mount it into a container unless you fully understand the risk.

**`containerd`**. A **container runtime** (high-level). It manages the full life of containers: pulling and storing image content, creating snapshots (filesystems), starting and stopping containers. Docker gave containerd to the Cloud Native Computing Foundation (CNCF). Kubernetes uses containerd **directly**, without Docker.

**`containerd-shim`**. A small helper process per container. It lets `runc` exit after starting the container, keeps the container's stdin/stdout open, and reports the exit code. Because of the shim, you can restart `dockerd` or `containerd` and running containers keep running (with the `live-restore` daemon setting).

**`runc`**. A **low-level runtime**. It reads an OCI runtime bundle (a root filesystem plus a `config.json`), asks the kernel to create namespaces and cgroups, then starts your process and exits. Alternatives exist: `crun` (written in C, fast), `gVisor` (`runsc`, a sandbox with its own user-space kernel), and Kata Containers (each container in a tiny VM).

### 7.3 OCI: the standards

The **Open Container Initiative (OCI)** is an industry group (under the Linux Foundation) that defines open standards so tools from different vendors work together:

| OCI spec | What it defines |
|---|---|
| **Image spec** | The format of an image: manifest, config, layers |
| **Runtime spec** | How to run a container from an unpacked image (`config.json`, lifecycle) |
| **Distribution spec** | The HTTP API registries use for push and pull |

Because of OCI:

- an image built with Docker runs on Kubernetes (containerd or CRI-O), Podman, AWS ECS, and Azure;
- an image built with Podman, Buildah, `kaniko` or `ko` runs on Docker;
- any OCI registry (ECR, ACR, Docker Hub, GHCR) stores any OCI image.

### 7.4 "Kubernetes removed Docker" - what that really meant

A common interview trap. In 2020-2022 Kubernetes removed **dockershim**, an adapter that let the kubelet talk to `dockerd`. Kubernetes now talks to containerd or CRI-O through the **Container Runtime Interface (CRI)**. Effects:

- Images built with Docker still run on Kubernetes unchanged (they are OCI images).
- You simply do not need the Docker daemon on Kubernetes nodes.

### 7.5 Docker Desktop, Docker Engine, Docker CLI plugins

- **Docker Engine**: the open-source daemon plus CLI on Linux. Free.
- **Docker Desktop**: an app for Windows, macOS, and Linux that bundles Engine, a Linux VM (on Windows/Mac), a GUI, Compose, BuildKit, Kubernetes (optional), and extensions. Its licence requires a paid subscription for larger companies (check current terms; the threshold is based on employee count and revenue).
- **CLI plugins**: `docker compose`, `docker buildx`, `docker scout` are plugins of the main CLI. Note `docker compose` (v2, plugin, with a space) replaced the old `docker-compose` (v1, a separate Python tool, with a hyphen), which is no longer maintained.

---

## 8. Linux namespaces and cgroups

These two kernel features **are** containers. Docker is mostly a friendly tool that configures them for you.

### 8.1 Namespaces: what a process can SEE

A **namespace** wraps a global system resource so that processes inside it see their **own private copy**. Analogy: **blinkers on a horse**, or one-way privacy glass. The process is still on the same machine, but its view is limited.

| Namespace | Isolates | What it means for a container |
|---|---|---|
| **PID** | Process IDs | The container sees only its own processes. Its main process is PID 1. |
| **NET** | Network stack | Own network interfaces, IP address, routing table, ports. Two containers can both listen on port 80. |
| **MNT** (mount) | Mount points / filesystem view | The container sees its image filesystem as `/`, not the host's. |
| **UTS** | Hostname and domain name | The container can have its own hostname (by default its short ID). |
| **IPC** | Inter-process communication (shared memory, semaphores) | Containers cannot touch each other's shared memory. |
| **USER** | User and group IDs | Root (UID 0) inside can map to an unprivileged UID outside ("user namespace remapping", rootless mode). Not enabled by default in classic Docker. |
| **CGROUP** | View of the cgroup tree | The container sees only its own cgroup. |
| **TIME** (newer kernels) | System clocks offsets | Rarely used by Docker. |

Example: two containers both use port 80 with no conflict, because each has its own NET namespace:

```bash
$ docker run -d --name a nginx
$ docker run -d --name b nginx
$ docker exec a hostname
3c2f1e0d9b8a
$ docker exec b hostname
7a6b5c4d3e2f
```

(Publishing both to the **same host port** would conflict, because the host's port is shared. See file 03.)

You can join a namespace on purpose. For example, a debugging container can share another container's network namespace:

```bash
$ docker run --rm -it --network container:a nicolaka/netshoot curl -s localhost:80 | head -3
<!DOCTYPE html>
<html>
<head>
```

### 8.2 cgroups: what a process can USE

**Control groups (cgroups)** limit and measure how much of a resource a group of processes may use. Analogy: the **electricity fuse box** of each apartment. If one apartment draws too much power, its fuse trips, but the rest of the building is fine.

cgroups control:

- **Memory**: maximum RAM. If the container goes above it, the kernel's **OOM killer** (Out Of Memory killer) kills a process in it. Docker reports `OOMKilled: true` and exit code `137`.
- **CPU**: how many CPUs worth of time (`--cpus=1.5`), relative weight (`--cpu-shares`), or which cores (`--cpuset-cpus`).
- **PIDs**: maximum number of processes (`--pids-limit`) to stop fork bombs.
- **Block I/O**: disk read/write limits.

Modern distributions use **cgroups v2** (one unified hierarchy). Older systems used v1. Docker supports both. Why you care: runtimes read cgroup limits to size themselves. Since .NET Core 3.0 and modern Node.js/Java versions, the runtime notices the container memory limit and sizes its heap/garbage collector to fit. Very old runtimes saw the host's full RAM and got OOMKilled.

```bash
$ docker run -d --name api --memory=512m --cpus=1 payments-api:1.0.0
$ docker stats --no-stream api
CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O   PIDS
1a2b3c4d5e6f   api    0.35%   78.1MiB / 512MiB    15.25%  1.2kB / 0B    0B / 0B     11
```

Without limits, a container may use **all** of the host's memory and CPU. In production always set limits (file 04).

### 8.3 The other security pieces (brief)

Docker also applies:

- **Capabilities**: root's powers are split into about 40 small "capabilities" (e.g. `CAP_NET_BIND_SERVICE` to bind ports under 1024, `CAP_SYS_ADMIN` for many admin tasks). Docker drops many by default; you can drop all with `--cap-drop=ALL`.
- **seccomp**: a filter that blocks dangerous system calls. Docker ships a default profile.
- **AppArmor / SELinux**: Linux security modules that restrict file and resource access.

File 04 covers these in depth.

### 8.4 Putting it together

```text
                       Linux kernel (one, shared)
   +-----------------------------------------------------------------+
   |   Container "api"                    Container "db"             |
   |  +---------------------------+      +---------------------------+ |
   |  | PID ns: sees PIDs 1..n    |      | PID ns: sees PIDs 1..m    | |
   |  | NET ns: eth0 172.18.0.2   |      | NET ns: eth0 172.18.0.3   | |
   |  | MNT ns: / = image layers  |      | MNT ns: / = image layers  | |
   |  | UTS ns: hostname "api"    |      | UTS ns: hostname "db"     | |
   |  | cgroup: 512MB, 1 CPU      |      | cgroup: 2GB, 2 CPU        | |
   |  | caps: reduced, seccomp on |      | caps: reduced, seccomp on | |
   |  +---------------------------+      +---------------------------+ |
   +-----------------------------------------------------------------+
```

Namespaces = **isolation** (what you see). cgroups = **limits** (what you use). Together with a layered image filesystem, you get a container.

---


## 9. The container lifecycle

### 9.1 The states

A container moves through these states:

```text
                docker create              docker start
   (image) ------------------> CREATED ------------------> RUNNING
                                                     |  ^      |  \
                                       docker pause  |  |      |   \ process exits on its own
                                                     v  |      |    \ (or crashes, or OOMKilled)
                                                   PAUSED      |     \
                                                docker unpause |      v
                                                               | --> EXITED (stopped)
                                          docker stop / kill   |        |
                                                               +------->|
                                                                        | docker start (again)
                                                                        |----------------> RUNNING
                                                                        |
                                                                        | docker rm
                                                                        v
                                                                    (removed - gone)
```

| State | Meaning |
|---|---|
| **created** | Container exists (filesystem, config) but the process has not started. |
| **running** | The main process is running. |
| **paused** | All processes frozen (using the cgroup freezer). Memory is kept. Rarely used. |
| **restarting** | Docker is restarting it because of a restart policy. |
| **exited** | The main process ended. The container and its writable layer still exist. |
| **dead** | Removal failed half-way. Rare; usually a storage problem. |

`docker run` = `docker create` + `docker start` (plus pull if the image is missing).

### 9.2 The golden rule: the container lives as long as its main process

The container runs **exactly as long as its main process (PID 1) runs**. When that process ends, the container stops. This surprises beginners:

```bash
$ docker run ubuntu:24.04
$ docker ps
CONTAINER ID   IMAGE   COMMAND   STATUS   NAMES
# nothing!
$ docker ps -a
CONTAINER ID   IMAGE          COMMAND       STATUS                     NAMES
b1c2d3e4f5a6   ubuntu:24.04   "/bin/bash"   Exited (0) 5 seconds ago   quirky_turing
```

The default command of `ubuntu` is `bash`. Without a terminal attached, bash has nothing to read, so it exits immediately, and the container stops. That is correct behaviour, not a bug. A web server like nginx keeps running because its main process never ends.

### 9.3 Stopping: SIGTERM, then SIGKILL

`docker stop` is polite:

1. Sends **SIGTERM** (a "please shut down" signal) to PID 1.
2. Waits a grace period (default **10 seconds**; change with `docker stop -t 30` or `--stop-timeout`).
3. If the process is still alive, sends **SIGKILL** (immediate, cannot be caught).

`docker kill` sends SIGKILL straight away (or another signal with `-s`).

Why this matters: your Node.js or ASP.NET Core app should catch SIGTERM, finish in-flight requests, close DB connections, then exit. If PID 1 ignores SIGTERM (a common problem with shell-form `CMD` or `npm start`), every stop takes the full 10 seconds and then kills the app mid-request. File 04 explains PID 1, `tini`, and graceful shutdown in detail.

### 9.4 Exit codes

| Exit code | Usual meaning |
|---|---|
| `0` | Process finished normally |
| `1` | Generic application error (unhandled exception) |
| `125` | Docker itself failed to run the container (bad flag, etc.) |
| `126` | Command found but cannot be executed (permissions) |
| `127` | Command not found (typo, missing binary, wrong shell) |
| `137` | 128 + 9 = killed by **SIGKILL**: OOMKilled or `docker kill` or stop timeout |
| `139` | 128 + 11 = segmentation fault (SIGSEGV) |
| `143` | 128 + 15 = ended by **SIGTERM** (normal for `docker stop` if the app does not handle it with exit 0) |

Codes above 128 mean "killed by signal number (code - 128)".

---

## 10. Essential CLI commands

Modern Docker groups commands as `docker <object> <action>`, e.g. `docker container ls`, `docker image ls`. The short forms (`docker ps`, `docker images`) still work and are more common. Both are shown.

### 10.1 `docker run` - create and start a container

The most important command. Format: `docker run [OPTIONS] IMAGE [COMMAND] [ARGS...]`.

| Flag | Meaning | Example |
|---|---|---|
| `-d`, `--detach` | Run in the background, print the container ID | `docker run -d nginx` |
| `-it` | `-i` keep stdin open + `-t` allocate a terminal. For interactive shells | `docker run -it ubuntu:24.04 bash` |
| `--name` | Give a name (else Docker invents one like `quirky_turing`) | `--name api` |
| `-p host:container` | Publish a port: host port -> container port | `-p 8080:80` |
| `-e KEY=VALUE` | Set an environment variable | `-e ASPNETCORE_ENVIRONMENT=Development` |
| `--env-file` | Load env vars from a file | `--env-file .env.local` |
| `-v` / `--mount` | Attach a volume or bind mount (file 03) | `-v pgdata:/var/lib/postgresql/data` |
| `--rm` | Delete the container automatically when it exits | `docker run --rm alpine echo hi` |
| `--network` | Join a network | `--network appnet` |
| `--restart` | Restart policy: `no`, `on-failure[:N]`, `always`, `unless-stopped` | `--restart unless-stopped` |
| `-m`, `--memory` | Memory limit | `--memory 512m` |
| `--cpus` | CPU limit | `--cpus 1.5` |
| `-u`, `--user` | Run as this user/UID | `--user 1000:1000` |
| `-w`, `--workdir` | Working directory inside | `-w /app` |
| `--entrypoint` | Override the image's ENTRYPOINT | `--entrypoint sh` |
| `--read-only` | Make the root filesystem read-only | `--read-only` |
| `--platform` | Choose architecture | `--platform linux/amd64` |
| `--pull` | `missing` (default), `always`, `never` | `--pull always` |

Examples from your world:

```bash
# A throwaway Postgres for local testing
$ docker run -d --name pg \
    -e POSTGRES_PASSWORD=devpassword \
    -p 5432:5432 \
    -v pgdata:/var/lib/postgresql/data \
    postgres:17

# SQL Server 2022 on Linux (needs about 2 GB RAM)
$ docker run -d --name sql \
    -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Your_strong_Pass123" \
    -p 1433:1433 \
    mcr.microsoft.com/mssql/server:2022-latest

# Run a one-off command and clean up
$ docker run --rm node:22-alpine node -e "console.log(process.version)"
v22.x.x

# Interactive shell in a fresh container
$ docker run --rm -it mcr.microsoft.com/dotnet/sdk:10.0 bash
root@5e4d3c2b1a09:/#
```

Note on `-p`: `-p 8080:80` means "host port 8080 forwards to container port 80". The order is always **HOST:CONTAINER**. `-p 127.0.0.1:8080:80` binds only on localhost (safer on servers). `-P` (capital) publishes all `EXPOSE`d ports on random host ports.

### 10.2 `docker ps` - list containers

```bash
$ docker ps                 # running only
$ docker ps -a              # all, including exited
$ docker ps -q              # only IDs (useful in scripts)
$ docker ps --filter "status=exited" --filter "name=api"
$ docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
NAMES   STATUS          PORTS
pg      Up 12 minutes   0.0.0.0:5432->5432/tcp
sql     Up 3 minutes    0.0.0.0:1433->1433/tcp
```

`--format` uses Go templates. Very handy for scripts.

### 10.3 `docker logs` - read output

Docker captures everything the main process writes to **stdout** and **stderr**.

```bash
$ docker logs api                 # all logs so far
$ docker logs -f api              # follow (like tail -f)
$ docker logs --tail 100 api      # last 100 lines
$ docker logs --since 10m api     # last 10 minutes
$ docker logs -t api              # add timestamps
$ docker logs -f --tail 50 api 2>&1 | grep -i error
```

If `docker logs` is empty, your app probably writes to a log **file** inside the container instead of stdout. In containers, always log to stdout/stderr (file 04).

### 10.4 `docker exec` - run a command inside a running container

```bash
$ docker exec -it api sh                  # open a shell (alpine images have sh, not bash)
$ docker exec -it api bash                # Debian/Ubuntu-based images
$ docker exec api env                     # print env vars
$ docker exec -u root -it api sh          # as root (if the image runs as non-root)
$ docker exec -it pg psql -U postgres     # open psql in the Postgres container
$ docker exec -it sql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P 'Your_strong_Pass123' -C
```

`exec` only works on **running** containers. It starts an extra process in the same namespaces. Distroless and chiseled images have no shell, so `exec ... sh` fails; use `docker debug` (Docker Desktop feature) or an ephemeral debug container sharing its namespaces (file 04).

### 10.5 `docker stop`, `start`, `restart`, `kill`

```bash
$ docker stop api            # SIGTERM, wait 10 s, then SIGKILL
$ docker stop -t 30 api      # wait 30 s
$ docker start api           # start an exited container again (same writable layer)
$ docker restart api
$ docker kill api            # SIGKILL immediately
```

### 10.6 `docker rm` - delete containers

```bash
$ docker rm api                    # must be stopped
$ docker rm -f api                 # force: kill then remove
$ docker rm -v api                 # also remove anonymous volumes
$ docker container prune           # remove all stopped containers (asks to confirm)
```

### 10.7 `docker images`, `pull`, `rmi` - manage images

```bash
$ docker images                      # or: docker image ls
$ docker images --filter dangling=true
$ docker pull postgres:17
$ docker pull --platform linux/arm64 node:22-alpine
$ docker rmi payments-api:0.9.0      # or: docker image rm
$ docker image prune                 # remove dangling images (untagged <none>)
$ docker image prune -a              # remove all images not used by any container
```

A **dangling image** shows as `<none>:<none>`. It appears when you rebuild with the same tag: the old image loses its tag but stays on disk.

### 10.8 `docker inspect` - everything about an object

Returns JSON with the full configuration and state of a container, image, network, or volume.

```bash
$ docker inspect api | head -40
$ docker inspect -f '{{.State.Status}} {{.State.ExitCode}} OOM={{.State.OOMKilled}}' api
exited 137 OOM=true
$ docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' api
172.18.0.4
$ docker inspect -f '{{json .Config.Env}}' api
["NODE_ENV=production","PORT=3000",...]
$ docker image inspect -f '{{.Config.Cmd}} {{.Config.User}}' payments-api:1.0.0
[node server.js] node
```

`inspect` is your number one troubleshooting tool. Learn the `-f` (format) trick.

### 10.9 `docker stats` and `docker top`

```bash
$ docker stats                 # live CPU, memory, network, disk I/O for all running containers
$ docker stats --no-stream     # one snapshot
$ docker top api               # processes running in the container (seen from the host)
```

### 10.10 Other commands you will use

```bash
$ docker cp api:/app/logs/today.log ./today.log   # copy files out of (or into) a container
$ docker diff api                                 # files changed in the writable layer (A=added, C=changed, D=deleted)
$ docker port api                                 # show port mappings
$ docker rename old new
$ docker system df                                # disk used by images, containers, volumes, build cache
$ docker system prune                             # remove stopped containers, unused networks, dangling images, build cache
$ docker system prune -a --volumes                # aggressive: also unused images and volumes (DANGER: data)
$ docker version                                  # client and server versions
$ docker info                                     # daemon info: storage driver, cgroup version, number of containers
$ docker events                                   # live stream of daemon events (start, die, oom...)
$ docker context ls                               # which Docker daemon you are talking to
```

### 10.11 `docker commit` - and why you should almost never use it

`docker commit <container> <image>` saves a container's current writable layer as a new image. It is useful for debugging or experiments, but **not** for real images: nobody can see how the image was made, it cannot be rebuilt, and it often contains junk. Always build images from a Dockerfile.

---

## 11. How Docker runs on Windows and macOS

### 11.1 The core fact

**Linux containers need a Linux kernel.** Windows and macOS do not have one. So Docker Desktop on those systems runs a **small hidden Linux VM**, and your containers run inside it.

```text
+--------------------------------------------------------------+
| Your Windows or macOS laptop                                 |
|                                                              |
|   docker CLI (Windows/macOS binary)                          |
|        |                                                     |
|        |  talks over a socket / named pipe                   |
|        v                                                     |
|  +--------------------------------------------------------+  |
|  | Lightweight Linux VM                                   |  |
|  |  (WSL2 on Windows; Apple Virtualization framework      |  |
|  |   on macOS)                                            |  |
|  |                                                        |  |
|  |   dockerd -> containerd -> runc -> your containers     |  |
|  +--------------------------------------------------------+  |
|                                                              |
|   Port forwarding: localhost:8080 on the laptop              |
|   -> container port inside the VM                            |
|   File sharing: C:\code or /Users/you/code mounted into VM   |
+--------------------------------------------------------------+
```

You do not see the VM. Docker Desktop handles it, forwards published ports to `localhost`, and shares your folders so bind mounts work.

### 11.2 Windows: WSL2

**WSL2** (Windows Subsystem for Linux, version 2) runs a real Linux kernel in a lightweight utility VM managed by Windows (Hyper-V technology underneath). Docker Desktop's recommended backend is WSL2.

Practical tips for Windows developers:

- **Keep your code inside the WSL2 filesystem** (e.g. `\\wsl$\Ubuntu\home\you\code` or `~/code` in an Ubuntu shell), not on `C:\`, if you use bind mounts. Access across the Windows/Linux boundary (`/mnt/c/...`) is much slower and file-change watching (hot reload) may not work.
- Line endings: a shell script saved with Windows CRLF line endings fails in a Linux container with errors like `/bin/sh^M: bad interpreter` or `exec ./entrypoint.sh: no such file or directory`. Use LF (set `.gitattributes`: `*.sh text eol=lf`).
- Memory for the WSL2 VM can be limited in `%UserProfile%\.wslconfig`.
- Use the `host.docker.internal` hostname from a container to reach services running on your Windows host (for example a SQL Server installed on Windows).

**Windows containers** also exist: they run Windows Server Core or Nano Server images on a Windows kernel, for old .NET Framework apps. Docker Desktop can switch between Linux and Windows container modes. They are much bigger and less common. Modern .NET (Core / 5+) runs fine in Linux containers, which is what you should use, and what the reader's app already does.

### 11.3 macOS: Apple Silicon and architecture

On macOS, Docker Desktop runs a Linux VM using Apple's Virtualization framework. Alternatives include **OrbStack**, **Colima**, **Rancher Desktop**, and **Podman Desktop**.

The big gotcha on Apple Silicon (M-series) Macs: the CPU is **ARM64**. Images pulled there default to `linux/arm64`. If an image exists only for `amd64` (some older images, and historically SQL Server), Docker runs it through emulation (Rosetta or QEMU), which is slower and sometimes unstable. And an image **built** on a Mac is `arm64` by default; push it to an `amd64` server and it fails with `exec format error`. Fix: build multi-arch images with `docker buildx` (file 02), or set `--platform linux/amd64`.

### 11.4 On Linux

On Linux, there is no VM. Install Docker Engine from Docker's apt/dnf repository, and containers run directly on your kernel. Add your user to the `docker` group to avoid typing `sudo` (understand that this effectively grants root), or use **rootless mode**.

---

## 12. Your first full session: a walk-through

Follow along. Commands are realistic; IDs and timings will differ.

```bash
# 1. Check the install
$ docker version --format '{{.Client.Version}} / {{.Server.Version}}'
28.x.x / 28.x.x                 # your versions will differ

$ docker run --rm hello-world
Hello from Docker!
This message shows that your installation appears to be working correctly.
...

# 2. Run nginx in the background on port 8080
$ docker run -d --name web -p 8080:80 nginx:1.27
$ curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080
200

# 3. Look at it
$ docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
NAMES   IMAGE        STATUS         PORTS
web     nginx:1.27   Up 10 seconds  0.0.0.0:8080->80/tcp

$ docker logs --tail 2 web
172.17.0.1 - - [09/Dec/2026:10:15:01 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/8.x"

# 4. Change something inside (temporary!)
$ docker exec web sh -c 'echo "<h1>Hello SBFE</h1>" > /usr/share/nginx/html/index.html'
$ curl -s http://localhost:8080
<h1>Hello SBFE</h1>

# 5. See what changed in the writable layer
$ docker diff web
C /usr
C /usr/share/nginx/html
C /usr/share/nginx/html/index.html
...

# 6. Remove and re-create: the change is gone
$ docker rm -f web
$ docker run -d --name web -p 8080:80 nginx:1.27
$ curl -s http://localhost:8080 | grep -o "<title>.*</title>"
<title>Welcome to nginx!</title>

# 7. Clean up
$ docker rm -f web
$ docker system df
TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images          3       0        250MB     250MB (100%)
Containers      0       0        0B        0B
Local Volumes   1       0        48MB      48MB (100%)
Build Cache     0       0        0B        0B
```

What you just proved: containers are disposable, the image never changed, and anything you want to keep must be either in the image (built from a Dockerfile) or in a volume.

---

## 13. Common beginner mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Thinking a container is a small VM, SSH-ing into it, installing things by hand | Changes are lost when the container is replaced; not reproducible | Change the Dockerfile, rebuild, redeploy |
| Storing database data in the container layer | Data dies with `docker rm` | Use a named volume |
| Using `latest` in production | You do not know which version runs; rollbacks are impossible | Use explicit version tags or digests |
| Getting `-p` backwards | `-p 80:8080` maps host 80 to container 8080 | Remember HOST:CONTAINER |
| Expecting `localhost` inside a container to reach the host | `localhost` in a container is the container itself | Use `host.docker.internal` (Desktop) or the service name on a shared network |
| Running `docker run ubuntu` and wondering why it stops | Main process (bash) exits without a TTY | Use `-it`, or give a long-running command |
| Never cleaning up | Disk fills with old images, stopped containers, build cache | `docker system df`, then `prune` carefully |
| Logging to files inside the container | `docker logs` is empty, files lost, disk fills | Log to stdout/stderr |
| Building on an M-series Mac and deploying to an amd64 server | `exec format error` | `docker buildx build --platform linux/amd64,linux/arm64` |
| Adding the user to the `docker` group without thinking | It equals root access on the host | Treat Docker access as admin access; consider rootless |

---

## 14. Key takeaways

- A **container** is a normal Linux process isolated by **namespaces** (what it can see) and limited by **cgroups** (what it can use), with its own filesystem from an **image**.
- **VMs virtualise hardware** and run their own kernel; **containers virtualise the OS** and share the host kernel. Containers are lighter and faster; VMs isolate more strongly. In the cloud, containers usually run inside VMs.
- An **image** is a read-only template (class/recipe); a **container** is a running instance (object/dish) with a thin writable layer on top.
- Images are stacks of **layers** joined by a **union filesystem** (OverlayFS). Copy-on-write means containers start fast, layers are shared, and deleting a file in a later layer does not shrink the image.
- **Registries** store images. Names are `registry/repository:tag@digest`. **Tags move, digests do not.** `latest` is just a default name, not "newest".
- Docker architecture: **CLI -> dockerd -> containerd -> shim -> runc -> kernel**. **OCI** standards make images portable across Docker, Podman, Kubernetes, and cloud services.
- A container lives as long as its **PID 1**. `docker stop` sends SIGTERM, waits (10 s default), then SIGKILL. Exit code 137 = killed (often OOM).
- Master `run`, `ps`, `logs`, `exec`, `inspect`, `stats`, `rm`, `images`, `pull`, `system df/prune`.
- On Windows and macOS, Docker runs Linux containers in a hidden **Linux VM** (WSL2 on Windows). Watch for slow cross-OS file mounts, CRLF line endings, and ARM vs AMD64 on Apple Silicon.

---

## 15. Interview questions

**1. What is Docker, in one or two sentences?**
Docker is a platform for building, shipping, and running applications in containers. It packages an app with all its dependencies into an image, which runs the same way on any machine with a container runtime.

**2. What is a container, technically?**
A normal Linux process (or group of processes) isolated with kernel namespaces (PID, network, mount, UTS, IPC, user) and limited with cgroups (memory, CPU, PIDs), running on a filesystem built from an image's layers. There is no guest OS; it shares the host kernel.

**3. Container vs virtual machine?**
A VM virtualises hardware via a hypervisor and runs a full guest OS with its own kernel, so it is heavy (GBs, boots in tens of seconds) but strongly isolated. A container virtualises the OS: it shares the host kernel, so it is light (MBs) and starts in about a second, but the isolation boundary is the kernel. They are often combined: containers run inside cloud VMs.

**4. Image vs container?**
An image is a read-only, layered template containing the filesystem and metadata (default command, env, ports). A container is a runtime instance of an image with an added writable layer and its own isolated process. Like a class and an object: many containers can come from one image.

**5. What are image layers and why do they matter?**
Each filesystem-changing Dockerfile instruction creates a read-only layer identified by a content hash. Layers are shared between images and cached during builds, which saves disk, bandwidth, and build time. Their order matters for caching, and files deleted in a later layer still take space in the earlier one.

**6. What is a union filesystem / copy-on-write?**
A union filesystem (OverlayFS with the overlay2 driver) merges several read-only layers and one writable layer into a single view. When a container modifies a file from a lower layer, the file is first copied up into the writable layer (copy-on-write). Deletions are recorded as whiteout files.

**7. What happens when you run `docker run nginx`?**
The CLI sends a request to dockerd. If the image is not local, it is pulled from Docker Hub (`docker.io/library/nginx:latest`). dockerd asks containerd to create the container; containerd prepares the filesystem snapshot and starts a shim, which calls runc. runc creates namespaces and cgroups, sets up networking (a veth pair on the default bridge), and starts the nginx process as PID 1. Output goes to the logging driver.

**8. Explain dockerd, containerd and runc.**
dockerd is the Docker daemon: API, images, builds, networks, volumes. containerd is a high-level runtime managing image content and container lifecycle; Kubernetes uses it directly. runc is the low-level OCI runtime that actually creates namespaces and cgroups and starts the process, then exits, leaving a containerd-shim as the container's parent.

**9. What is OCI?**
The Open Container Initiative defines open standards: the image spec (format), runtime spec (how to run), and distribution spec (registry API). It is why a Docker-built image runs on Kubernetes, Podman, ECS, or any OCI runtime, and can be stored in any OCI registry.

**10. Did Kubernetes drop Docker support? Do Docker images still work?**
Kubernetes removed dockershim, the adapter for talking to dockerd, and now uses CRI runtimes such as containerd or CRI-O. Docker-built images are standard OCI images, so they still run unchanged. Only the Docker daemon on the nodes is no longer needed.

**11. What are namespaces? Name some.**
Kernel features that give a process its own view of a global resource. PID (process IDs), NET (network stack), MNT (mounts), UTS (hostname), IPC (shared memory), USER (UID mapping), CGROUP (cgroup view). They provide isolation.

**12. What are cgroups?**
Control groups limit and account for resource usage of a group of processes: memory, CPU, PIDs, block I/O. Docker flags like `--memory` and `--cpus` configure them. If a container goes over its memory limit, the kernel OOM killer kills it (exit code 137, OOMKilled true).

**13. Why does `docker run ubuntu` exit immediately?**
A container lives only as long as its main process. Ubuntu's default command is bash, which exits right away when there is no interactive terminal. Use `docker run -it ubuntu bash` or a long-running command.

**14. What is the difference between `docker stop` and `docker kill`?**
`stop` sends SIGTERM, waits a grace period (10 s by default), then sends SIGKILL, giving the app a chance to shut down cleanly. `kill` sends SIGKILL immediately by default (or another signal with `-s`).

**15. What does exit code 137 mean?**
128 + 9: the process was killed by SIGKILL. Common causes are the OOM killer (check `docker inspect -f '{{.State.OOMKilled}}'`), `docker kill`, or a stop that exceeded the grace period.

**16. What is a registry? Name some.**
A server that stores and distributes images through the OCI distribution API. Examples: Docker Hub, Amazon ECR, Azure Container Registry, GitHub Container Registry, Google Artifact Registry, and self-hosted Harbor or Artifactory.

**17. Tag vs digest?**
A tag (`1.4.2`, `latest`) is a mutable, human-readable pointer that can be moved to another image. A digest (`sha256:...`) is a content hash that always identifies the exact same image. Pin digests when you need reproducibility; use clear version tags for humans.

**18. Is `latest` the newest version?**
No. It is just the default tag when none is given. It points to whatever was last pushed with that tag, which may be old or missing. Avoid it in production.

**19. How does Docker work on Windows or Mac?**
Linux containers need a Linux kernel, so Docker Desktop runs a lightweight Linux VM (WSL2 on Windows, Apple's Virtualization framework on macOS) and runs dockerd inside it. The CLI on the host talks to it, and ports and folders are forwarded. Windows containers are a separate mode for Windows-kernel images.

**20. Where should application data be stored, and why not in the container?**
In volumes (or external services like RDS). The container's writable layer is deleted with the container, is tied to one host, and is slower due to copy-on-write. Containers should be disposable; data must outlive them.

**21. Why is access to the Docker socket dangerous?**
Whoever can call the Docker API can start a privileged container that mounts the host's root filesystem, which is equivalent to root on the host. Mounting `/var/run/docker.sock` into a container or adding users to the `docker` group grants that power.

**22. What is `docker exec` vs `docker attach`?**
`exec` starts a new extra process (for example a shell) inside a running container's namespaces. `attach` connects your terminal to the main process's stdin/stdout; pressing Ctrl+C there may stop the container. For debugging, use `exec`.

