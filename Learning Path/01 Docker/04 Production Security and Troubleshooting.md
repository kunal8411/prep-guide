# 04 - Production, Security and Troubleshooting

> Part 4 of the Docker study guide. This is the part that separates "I have used Docker" from "I can run Docker in production". Assumes files 01-03.

## What you will learn

- The container threat model: what can go wrong and where to defend.
- Hardening a container: **non-root** users, **minimal base images**, **read-only filesystems**, Linux **capabilities**, `no-new-privileges`, seccomp/AppArmor, why `--privileged` and the Docker socket are dangerous, rootless Docker.
- Supply-chain security: **image scanning** (Trivy, Docker Scout), SBOMs, provenance, and **image signing** with cosign.
- **Secrets** handling: never in images; how to inject them at run time on AWS and elsewhere.
- **Resource limits** (memory, CPU, PIDs) and how .NET and Node.js behave under them.
- **PID 1 and signal handling**: zombies, `tini`, and graceful shutdown code for Node.js and ASP.NET Core.
- **Restart policies**, **logging drivers** and stdout logging, production **healthchecks**.
- **Registries** in practice: Docker Hub, Amazon ECR, Azure ACR; lifecycle policies and immutability.
- **CI image builds** with GitHub Actions and Azure DevOps pipelines.
- A **troubleshooting playbook** with exact commands: container exits immediately, OOMKilled, port not reachable, permission denied on volume, slow builds, image too big, and more.
- **Docker vs Podman**, and Docker's place in the bigger picture: orchestration, ECS, and why Kubernetes comes next.

## Table of contents

1. [The threat model](#1-the-threat-model)
2. [Run as non-root](#2-run-as-non-root)
3. [Minimal base images](#3-minimal-base-images)
4. [Read-only root filesystem](#4-read-only-root-filesystem)
5. [Capabilities, no-new-privileges, seccomp, AppArmor](#5-capabilities-no-new-privileges-seccomp-apparmor)
6. [Dangerous settings: --privileged, the Docker socket, host mounts](#6-dangerous-settings---privileged-the-docker-socket-host-mounts)
7. [Rootless Docker and user namespaces](#7-rootless-docker-and-user-namespaces)
8. [Image scanning: Trivy and Docker Scout](#8-image-scanning-trivy-and-docker-scout)
9. [SBOM, provenance and image signing with cosign](#9-sbom-provenance-and-image-signing-with-cosign)
10. [Secrets handling](#10-secrets-handling)
11. [Resource limits](#11-resource-limits)
12. [PID 1, signals and graceful shutdown](#12-pid-1-signals-and-graceful-shutdown)
13. [Restart policies](#13-restart-policies)
14. [Logging](#14-logging)
15. [Healthchecks in production](#15-healthchecks-in-production)
16. [Registries: Docker Hub, Amazon ECR, Azure ACR](#16-registries-docker-hub-amazon-ecr-azure-acr)
17. [Building images in CI](#17-building-images-in-ci)
18. [A hardened production run: everything together](#18-a-hardened-production-run-everything-together)
19. [Troubleshooting playbook](#19-troubleshooting-playbook)
20. [Docker vs Podman](#20-docker-vs-podman)
21. [Docker in the bigger picture: orchestration and why Kubernetes comes next](#21-docker-in-the-bigger-picture-orchestration-and-why-kubernetes-comes-next)
22. [Key takeaways](#22-key-takeaways)
23. [Interview questions](#23-interview-questions)

---

## 1. The threat model

A **threat model** is a simple list of "what could go wrong, and where do we defend". For containers:

```text
 SUPPLY CHAIN                 BUILD                  REGISTRY             RUNTIME HOST
+----------------+      +----------------+      +--------------+     +-------------------------+
| Base images    | ---> | Dockerfile,    | ---> | ECR / ACR /  | --> | dockerd / containerd    |
| npm / NuGet    |      | CI pipeline,   |      | Docker Hub   |     | Linux kernel (shared!)  |
| packages       |      | build secrets  |      |              |     |  +-------+  +-------+   |
+----------------+      +----------------+      +--------------+     |  | app A |  | app B |   |
  Risks:                  Risks:                  Risks:              |  +-------+  +-------+   |
  - known CVEs            - secrets baked in      - public by mistake |                         |
  - malicious packages    - unpinned inputs       - tampered images   +-------------------------+
  - typosquatting         - compromised CI        - stale images        Risks:
                                                                         - container escape
                                                                         - one app exhausting RAM/CPU
                                                                         - over-privileged containers
                                                                         - leaked env secrets
```

The key fact: **all containers share the host kernel**. If an attacker breaks out of a container (a "container escape"), they can reach the host and every other container on it. So we stack defences (**defence in depth**): if one layer fails, the next one still helps.

The hardening checklist, which the next sections explain:

1. Non-root user.
2. Minimal base image, few packages.
3. Read-only root filesystem.
4. Drop all capabilities; add back only what is needed.
5. `no-new-privileges`; keep default seccomp/AppArmor.
6. Never `--privileged`; never mount the Docker socket.
7. Resource limits.
8. Scan, sign, and pin images.
9. Secrets at run time, never in the image.
10. Patch regularly: rebuild images on fresh base images.

---

## 2. Run as non-root

### 2.1 Why

By default the process inside a container runs as **root (UID 0)**. Without user namespaces (the default in classic Docker), that is the **same UID 0 as root on the host**. It is restricted by namespaces, capabilities, and seccomp, but if any of those fail (a kernel bug, a misconfiguration like a host mount), the attacker is root on the host.

Running as a normal user means even a successful escape lands as an unprivileged user. It also stops an attacker inside the container from installing tools or changing system files.

### 2.2 How

In the Dockerfile (see file 02):

```dockerfile
# Node
USER node                     # UID 1000 in official node images

# .NET 8+
USER $APP_UID                 # UID 1654 'app' user in official images

# custom
RUN groupadd -r -g 10001 app && useradd -r -u 10001 -g app app
USER 10001:10001
```

At run time (overrides the image):

```bash
$ docker run --user 10001:10001 myapp:1.0
```

Verify:

```bash
$ docker exec api id
uid=1000(node) gid=1000(node) groups=1000(node)
$ docker image inspect -f '{{.Config.User}}' payments-api:1.0.0
node
```

An empty `User` means root. Many image scanners and policies (Kubernetes Pod Security "restricted", AWS Security Hub checks) flag root containers.

### 2.3 Typical issues after switching to non-root

| Problem | Fix |
|---|---|
| `EACCES: permission denied, mkdir '/app/logs'` | Log to stdout; write files to `/tmp` or a volume owned by the user |
| `listen EACCES: permission denied 0.0.0.0:80` | Listen on 8080 (or above 1024) and map `-p 80:8080` |
| Volume not writable | Match ownership (file 03, section 12) |
| `npm` cannot write cache in home | Set `HOME`/`npm_config_cache` to a writable folder, or install deps at build time only |

---

## 3. Minimal base images

Every package in an image is something that can have a vulnerability, and every tool (`bash`, `curl`, `wget`, `apt`) is something an attacker can use after breaking in ("living off the land").

| Option | Attack surface | Debuggability |
|---|---|---|
| Full distro (`node:22`, `dotnet/sdk`) | Large | Easy |
| `-slim` | Medium | Easy |
| `-alpine` | Small | Has `sh` |
| Distroless / .NET **chiseled** | Very small: no shell, no package manager | Need `docker debug` or debug sidecars |
| `scratch` + static binary | Minimal | Hardest |

Production recommendation:

- **.NET**: `mcr.microsoft.com/dotnet/aspnet:<version>-noble-chiseled` (or `-chiseled-extra` if you need ICU/time zones).
- **Node.js**: `node:<version>-slim` or `-alpine`, or a distroless Node image (`gcr.io/distroless/nodejs22-debian12`, which runs `node` as its entrypoint; your `CMD` is just the script path).
- **Static sites**: `nginxinc/nginx-unprivileged:<version>-alpine`.

Several vendors now also offer "hardened" minimal image catalogues (for example Docker Hardened Images, Chainguard images) with low or zero known CVEs and frequent rebuilds. Availability and licensing vary; evaluate them if your company requires very low CVE counts.

Remember: minimal images reduce **known** vulnerabilities and tools. They do not fix vulnerabilities in **your own** dependencies (npm/NuGet packages). Scanning covers both (section 8).

---

## 4. Read-only root filesystem

### 4.1 Why

If the container's filesystem is read-only, an attacker who gets code execution cannot:

- drop a web shell or malware into the app folder,
- modify your app's code or config,
- install tools.

It also enforces good container design: state goes to volumes, temporary files to tmpfs.

### 4.2 How

```bash
$ docker run -d --name api \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    -p 3000:3000 payments-api:1.0.0
```

```yaml
# compose
services:
  api:
    image: payments-api:1.0.0
    read_only: true
    tmpfs:
      - /tmp:size=64m
```

On AWS ECS this is the task definition setting `readonlyRootFilesystem: true`; on Kubernetes `securityContext.readOnlyRootFilesystem: true`.

### 4.3 What breaks, and fixes

```bash
$ docker logs api
Error: EROFS: read-only file system, open '/app/.cache/data.json'
```

| App | Writes to | Fix |
|---|---|---|
| Node apps | `/tmp`, sometimes `~/.npm`, `.cache` folders | `--tmpfs /tmp`; don't run npm at run time |
| ASP.NET Core | `/tmp` (e.g. `DOTNET_` diagnostics), data protection keys in `~/.aspnet` | `--tmpfs /tmp`; store data protection keys in Redis/S3/DB; or mount a small volume |
| nginx | `/var/cache/nginx`, `/var/run`, `/tmp` | tmpfs mounts for those paths (unprivileged image uses `/tmp` for pid and caches) |
| Postgres / SQL Server | data dir | They need writable volumes anyway |

Test with `--read-only` locally to find every write path before production.

---

## 5. Capabilities, no-new-privileges, seccomp, AppArmor

### 5.1 Capabilities

Traditionally, Linux had two kinds of users: root (can do everything) and others. **Capabilities** split root's power into about 40 separate privileges, for example:

| Capability | Allows |
|---|---|
| `CAP_NET_BIND_SERVICE` | Bind to ports below 1024 |
| `CAP_CHOWN` | Change file owners |
| `CAP_SETUID` / `CAP_SETGID` | Change user/group IDs |
| `CAP_NET_RAW` | Raw sockets (ping, packet crafting / spoofing) |
| `CAP_NET_ADMIN` | Change network config, iptables |
| `CAP_SYS_ADMIN` | A huge set of admin operations ("the new root"); mount filesystems, etc. |
| `CAP_SYS_PTRACE` | Debug/trace other processes |

Docker already starts containers with a **reduced default set** (about 14 capabilities, e.g. `CHOWN`, `SETUID`, `NET_BIND_SERVICE`, `NET_RAW`, `KILL`...). Most web apps need **none** of them. Best practice: **drop all, add back only what is needed**.

```bash
$ docker run -d --cap-drop=ALL payments-api:1.0.0
# nginx (official, as root, port 80) needs a few:
$ docker run -d --cap-drop=ALL --cap-add=CHOWN --cap-add=SETUID --cap-add=SETGID --cap-add=NET_BIND_SERVICE nginx:1.27
# nginx-unprivileged on 8080 needs none:
$ docker run -d --cap-drop=ALL -p 8080:8080 nginxinc/nginx-unprivileged:1.27-alpine
```

Check a running process's capabilities:

```bash
$ docker exec api grep Cap /proc/1/status
CapPrm: 0000000000000000
CapEff: 0000000000000000        # zero = no capabilities. Good.
```

Note: when you run as a **non-root** user, effective capabilities are already empty in most cases. Dropping them still matters as a second wall (for example if something sets a binary's file capabilities or the app is switched back to root).

### 5.2 no-new-privileges

Programs with the **setuid** bit (like `sudo`, `su`, `passwd`) run with their owner's privileges (often root) no matter who starts them. An attacker inside a non-root container could use such a binary to become root. The `no-new-privileges` option blocks the process and its children from ever gaining more privileges.

```bash
$ docker run --security-opt no-new-privileges:true payments-api:1.0.0
```

Kubernetes equivalent: `allowPrivilegeEscalation: false`.

### 5.3 seccomp

**seccomp** (secure computing mode) filters **system calls**, the requests a program makes to the kernel. Docker applies a **default profile** that blocks dozens of risky calls (for example `kexec_load`, `mount` in most cases, `reboot`, some `keyctl` operations). Keep it on. Never use `--security-opt seccomp=unconfined` in production. You can write a stricter custom profile (JSON) if needed.

### 5.4 AppArmor and SELinux

**Linux Security Modules** restrict what files and resources a process can access:

- **AppArmor** (Ubuntu/Debian): Docker applies the `docker-default` profile automatically.
- **SELinux** (RHEL/Fedora/Amazon Linux in some configurations): labels containers so they can only touch their own files (`:Z` on bind mounts, file 03).

Keep them enabled. They are a safety net if a container escape attempt happens.

### 5.5 Summary: a hardened `docker run`

```bash
docker run -d --name api \
  --user 10001:10001 \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  --memory=512m --cpus=1 --pids-limit=200 \
  --restart=on-failure:5 \
  -p 127.0.0.1:3000:3000 \
  payments-api:1.4.2
```

---

## 6. Dangerous settings: --privileged, the Docker socket, host mounts

### 6.1 `--privileged`

`--privileged` gives the container **all capabilities**, access to **all host devices**, and disables seccomp/AppArmor confinement. It is effectively **root on the host**. Escaping is trivial (e.g. mount the host disk from `/dev`).

Legit uses are rare (Docker-in-Docker for some CI setups, special hardware). For normal apps: **never**. If a tool's instructions say "run with `--privileged`", find out which single capability or device it really needs.

### 6.2 Mounting the Docker socket

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock ...     # DANGEROUS
```

Anyone who can talk to the Docker API can do this:

```bash
docker run -it --privileged -v /:/host alpine chroot /host     # now root on the host
```

So mounting the socket into a container gives that container **full control of the host**. Tools like Portainer, Traefik (Docker provider), or CI agents sometimes ask for it. If you must: use a read-only socket proxy that allows only specific API calls (e.g. `tecnativa/docker-socket-proxy`), keep such containers minimal and patched, and never expose them to the internet.

Same idea for the `docker` group: a user in that group is effectively root.

### 6.3 Sensitive host mounts

Never bind-mount host paths like `/`, `/etc`, `/proc`, `/sys`, `/var/run`, or `/root` into application containers. Also avoid `--pid=host`, `--network=host`, `--ipc=host` unless truly needed: each removes a layer of isolation.

---

## 7. Rootless Docker and user namespaces

### 7.1 User namespace remapping

With **userns-remap** (a daemon setting), root (UID 0) **inside** containers is mapped to an unprivileged high UID (e.g. 100000) **on the host**. A process that escapes is just a nobody on the host.

```json
// /etc/docker/daemon.json
{ "userns-remap": "default" }
```

Trade-offs: volume file ownership becomes confusing (files appear owned by UID 100000+ on the host), and some features (`--privileged`, host network with some apps) do not work. It is off by default.

### 7.2 Rootless mode

**Rootless Docker** runs the **daemon itself** and containers as a normal user, with no root privileges at all. A compromise of the daemon or a container does not give host root.

Limitations (shrinking over time): ports below 1024 need extra config, some network drivers and cgroup features need setup, performance of networking can be lower.

**Podman** is rootless by default (section 20). Kubernetes also supports user namespaces for pods in recent versions.

For most teams: run as non-root **inside** containers (section 2) is the must-have; rootless daemon is a strong extra for shared build hosts and CI runners.

---

## 8. Image scanning: Trivy and Docker Scout

### 8.1 What scanning does

An **image scanner** reads the image's contents (OS packages from apk/dpkg databases, language packages from `package-lock.json`, `.deps.json` for .NET, etc.), builds a list of components, and compares it to vulnerability databases of **CVEs** (Common Vulnerabilities and Exposures, public IDs like `CVE-2024-12345`). It reports each finding with a **severity** (LOW, MEDIUM, HIGH, CRITICAL) and whether a **fixed version** exists.

Many scanners also detect secrets accidentally baked into images and misconfigurations in Dockerfiles.

### 8.2 Trivy

**Trivy** (by Aqua Security, open source) is the most widely used free scanner.

```bash
# Install (examples): brew install trivy | apt from Aqua's repo | or run it as a container
$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image payments-api:1.4.2
# (mounting the socket here is acceptable on a dev machine for a trusted tool)

$ trivy image payments-api:1.4.2
payments-api:1.4.2 (alpine 3.21)
Total: 3 (UNKNOWN: 0, LOW: 1, MEDIUM: 1, HIGH: 1, CRITICAL: 0)

+-----------+----------------+----------+-------------------+---------------+-------------------------------+
| Library   | Vulnerability  | Severity | Installed Version | Fixed Version | Title                         |
+-----------+----------------+----------+-------------------+---------------+-------------------------------+
| libcrypto3| CVE-2026-xxxxx | HIGH     | 3.3.2-r0          | 3.3.3-r0      | openssl: ...                  |
...
Node.js (node-pkg)
Total: 1 (HIGH: 1)
| express   | CVE-2026-yyyyy | HIGH     | 4.19.0            | 4.21.2        | ...                           |
```

(Illustrative output; CVE IDs and versions will differ.)

Useful flags for CI gates:

```bash
$ trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 payments-api:1.4.2
#   --severity      only report these levels
#   --ignore-unfixed  hide CVEs with no fix available yet (you cannot act on them)
#   --exit-code 1   fail the CI job if anything is found

$ trivy fs --scanners vuln,secret,misconfig .        # scan the source repo, lockfiles, Dockerfile
$ trivy config Dockerfile                            # Dockerfile misconfigurations (root user, latest tags...)
$ trivy image --format sarif -o trivy.sarif ...      # upload to GitHub code scanning
$ trivy image --format cyclonedx -o sbom.json ...    # generate an SBOM
```

Accept-listing: a `.trivyignore` file lists CVE IDs you have assessed as not exploitable in your context (document why and when to review).

### 8.3 Docker Scout

**Docker Scout** is Docker's built-in analysis tool (CLI plugin and Docker Hub/Desktop UI).

```bash
$ docker scout quickview payments-api:1.4.2
  Target     payments-api:1.4.2    0C  1H  1M  1L
  Base image node:22-alpine         0C  1H  0M  1L
  Updated base image node:22-alpine (newer digest)  0C 0H 0M 0L

$ docker scout cves payments-api:1.4.2            # detailed CVE list
$ docker scout recommendations payments-api:1.4.2 # suggests better / newer base images
$ docker scout compare payments-api:1.4.2 --to payments-api:1.4.1
```

Scout is especially good at "which base image update would fix most of this". Some features need a Docker account/subscription tier; check current plans.

### 8.4 Registry scanning

- **Amazon ECR**: "basic scanning" (on push) or "enhanced scanning" via **Amazon Inspector** (continuous re-scans when new CVEs appear, includes language packages).
- **Azure ACR**: Microsoft Defender for Containers.
- **Docker Hub**: Scout integration.

### 8.5 A scanning strategy that works

1. Scan in **CI** on every build; fail on HIGH/CRITICAL **with a fix available**.
2. Scan **continuously in the registry**, because new CVEs are published for images you already deployed.
3. **Rebuild regularly** (e.g. weekly) on the latest base image patch even if your code did not change, and redeploy.
4. Use Renovate/Dependabot to update base image tags/digests and npm/NuGet packages.
5. Triage, do not panic: a CVE in a library your code never calls may be low risk; record decisions.

---

## 9. SBOM, provenance and image signing with cosign

### 9.1 SBOM and provenance

An **SBOM** (Software Bill of Materials) is a machine-readable list of every component in the image (like the ingredients label on food). Formats: **SPDX** and **CycloneDX**. Customers and regulators increasingly ask for SBOMs, especially in finance.

**Provenance** is a signed record of **how** the image was built: source repo, commit, build steps, builder identity (the **SLSA** framework describes levels of build integrity).

BuildKit can attach both as **attestations** to the image in the registry:

```bash
$ docker buildx build --sbom=true --provenance=mode=max -t $IMAGE:1.4.2 --push .
$ docker buildx imagetools inspect $IMAGE:1.4.2 --format '{{ json .SBOM }}' | head
```

### 9.2 Why sign images

A registry could be compromised, a tag could be overwritten, or someone could push an image that did not come from your CI. **Signing** proves: "this exact image digest was produced and approved by us". The deployment platform then **verifies the signature** and refuses unsigned or wrongly signed images.

### 9.3 cosign (Sigstore)

**cosign** is the most common open-source signing tool, part of the **Sigstore** project. It stores signatures in the registry next to the image.

Key-pair signing:

```bash
$ cosign generate-key-pair                       # creates cosign.key (private, keep secret) and cosign.pub
$ cosign sign --key cosign.key $IMAGE@sha256:7d3e...     # always sign the DIGEST, not a tag
$ cosign verify --key cosign.pub $IMAGE@sha256:7d3e...
Verification for ...@sha256:7d3e... --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - The signatures were verified against the specified public key
```

**Keyless signing** (recommended in CI): no long-lived key to protect. The CI job's **OIDC identity** (e.g. a GitHub Actions workflow identity) gets a short-lived certificate from Sigstore's Fulcio, and the signature is recorded in the Rekor transparency log.

```bash
# In GitHub Actions with id-token: write permission
$ cosign sign --yes $IMAGE@${DIGEST}
# Verify: who signed it must be this repo's workflow
$ cosign verify $IMAGE@${DIGEST} \
    --certificate-identity-regexp "https://github.com/myorg/payments/.github/workflows/.*" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Enforcement points: Kubernetes admission controllers (Sigstore policy-controller, Kyverno), AWS Signer integration for ECS/EKS (AWS's managed signing works with the Notation tool), Azure ACR with **Notation** (Notary Project v2). The older Docker Content Trust (Notary v1, `DOCKER_CONTENT_TRUST=1`) is legacy; new setups use cosign or Notation.

---

## 10. Secrets handling

### 10.1 The rule

**Never put secrets in an image.** Not in a `COPY`, not in `ENV`, not in `ARG`, not in a layer you delete later. Images are copied to registries, laptops, CI caches; anything inside is effectively public to everyone with pull access, forever.

How secrets leak (all real-world patterns):

```dockerfile
COPY appsettings.Production.json .           # contains DB password
COPY .env .                                  # forgot .dockerignore
ENV STRIPE_SECRET_KEY=sk_live_...            # visible in docker inspect
ARG NUGET_PAT                                # visible in history if used in RUN
```

Find them:

```bash
$ docker history --no-trunc myimage | grep -i -E "key|token|password"
$ trivy image --scanners secret myimage
```

If a secret ever lands in an image pushed anywhere: **rotate the secret** immediately. Deleting the image is not enough.

### 10.2 Build-time secrets

Use BuildKit secret mounts (file 02, section 22).

### 10.3 Run-time secrets: options from weakest to strongest

| Method | How | Notes |
|---|---|---|
| Plain env vars in `docker run -e` / compose | `-e DB_PASSWORD=...` | Simple; visible via `docker inspect`, in process env, sometimes in crash logs. OK for local dev. |
| Env file (git-ignored) | `--env-file prod.env` | Same exposure; file must be protected on the host |
| Secret files mounted | Compose/Swarm secrets at `/run/secrets/x`; Kubernetes Secret volumes | Not in env; app reads a file |
| Orchestrator integration with a secret manager | ECS task definition `secrets:` from **AWS Secrets Manager** or SSM Parameter Store; Kubernetes External Secrets / CSI driver; Azure Key Vault references | Secrets stored encrypted centrally, access controlled by IAM roles, rotatable, audited |
| App fetches from the secret manager at start | AWS SDK / `Amazon.Extensions.Configuration.SystemsManager` / Azure Key Vault config provider | Uses the task's IAM role; no secret in any config |

On AWS ECS, the task definition looks like:

```json
"containerDefinitions": [{
  "name": "api",
  "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/fintech/payments-api:1.4.2",
  "secrets": [
    { "name": "ConnectionStrings__Default",
      "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/payments/db-AbCdEf" }
  ]
}]
```

ECS fetches the value using the task **execution role** and injects it as an env var when the container starts. The secret is never in the image or the repo.

Better still: avoid secrets entirely where possible. Use **IAM roles** for AWS access (S3, SQS) instead of access keys: the container gets temporary credentials automatically from the task role.

### 10.4 Other tips

- Do not log configuration objects at start-up (they may contain connection strings).
- Rotate secrets; design the app to reload or restart cleanly.
- Separate secrets per environment; developers should not have production secrets.
- If a project has secrets committed in `appsettings*.json` files (a common legacy situation in .NET apps), move them to the secret manager with env injection, remove them from Git, and rotate them, because Git history keeps the old values.

---


## 11. Resource limits

### 11.1 Why

Without limits, a container may use **all** of the host's memory and CPU. One memory leak in the reporting service can make the kernel kill random processes on the host, including your payments API or the Docker daemon itself. Limits create **fuses** (see cgroups, file 01): a misbehaving container hurts only itself.

### 11.2 Memory

```bash
$ docker run -d --memory=512m --memory-reservation=256m payments-api:1.4.2
```

| Flag | Meaning |
|---|---|
| `--memory` / `-m` | **Hard limit**. Above it, the kernel OOM killer kills a process in the container (usually your app). |
| `--memory-reservation` | Soft limit; used when the host is under memory pressure. |
| `--memory-swap` | Memory + swap total. Set equal to `--memory` to disable swap for the container. |
| `--oom-kill-disable` | Do not use: a stuck container can then freeze the host. |

When the limit is hit:

```bash
$ docker ps -a --filter name=api
STATUS
Exited (137) 2 minutes ago
$ docker inspect -f '{{.State.OOMKilled}}' api
true
```

### 11.3 CPU

```bash
$ docker run -d --cpus=1.5 payments-api:1.4.2       # at most 1.5 CPUs worth of time
$ docker run -d --cpu-shares=512 batch-job           # relative weight when CPUs are contended (default 1024)
$ docker run -d --cpuset-cpus=0,1 worker             # pin to specific cores
```

CPU limits **throttle** rather than kill: an app over its CPU quota simply runs slower. Heavy throttling shows up as high latency. Check `docker stats` and, on Linux, `cat /sys/fs/cgroup/cpu.stat` inside the container (`nr_throttled`, `throttled_usec` in cgroup v2).

### 11.4 PIDs

```bash
$ docker run -d --pids-limit=200 payments-api:1.4.2
```

Stops fork bombs and thread explosions from exhausting the host's process table.

### 11.5 How runtimes see the limits

**.NET**: since .NET Core 3.0, the runtime reads cgroup limits. The GC heap is limited to a percentage (75% by default) of the container's memory limit, and `Environment.ProcessorCount` reflects the CPU limit (rounded up). Tuning knobs:

```text
DOTNET_GCHeapHardLimitPercent=0x4B     # hex! 0x4B = 75%
DOTNET_gcServer=0                      # Workstation GC: less memory; Server GC (ASP.NET default) favours throughput
```

Since .NET 8 there is also `DOTNET_GCDynamicAdaptationMode` (DATAS), dynamic heap sizing for Server GC, enabled by default in newer versions, which helps memory use in containers.

**Node.js**: V8's heap limit is based on available memory; recent Node versions take the container (cgroup) memory limit into account, but behaviour depends on the version. A common safeguard is to set the heap explicitly to about 75% of the container limit, leaving room for buffers and native memory:

```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=384"      # for a 512 MB container
```

Without it, a Node app can grow until the kernel kills it (exit 137) instead of failing with a clear JavaScript heap error.

### 11.6 In Compose and in the cloud

```yaml
services:
  api:
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 512M }
        reservations: { memory: 256M }
    pids_limit: 200
```

On ECS you set `cpu` and `memory` (hard) / `memoryReservation` (soft) per container and per task; on Fargate the task size is the limit. On Kubernetes: `resources.requests` and `resources.limits`.

How to choose values: measure under realistic load (`docker stats`, APM tools), set the limit with headroom (for example peak + 25-50%), and alert on approaching it.

---

## 12. PID 1, signals and graceful shutdown

### 12.1 What makes PID 1 special

In Linux, process ID 1 (normally the **init** system, like systemd) has two special duties:

1. **Signal handling**: the kernel does **not** apply default signal actions to PID 1. A normal process that receives SIGTERM and has no handler is killed. **PID 1 without a SIGTERM handler simply ignores it.**
2. **Reaping zombies**: when a process exits, its parent must "reap" it (collect its exit status). If the parent died, the orphan is re-parented to PID 1, which must reap it. If PID 1 never does, finished processes stay as **zombies** (entries in the process table), and can eventually exhaust the PID limit.

In a container, **your app is PID 1**. Node.js and .NET were not designed as init systems.

```text
docker stop api
   |
   | SIGTERM to PID 1
   v
+-----------------------------+
| PID 1 = node (no handler)   |  -> ignored (PID 1 rule!)
+-----------------------------+
   ... 10 seconds pass ...
   | SIGKILL
   v
 killed mid-request: open HTTP requests fail, DB transactions aborted,
 messages half-processed, exit code 137
```

### 12.2 Problems you will see

- `docker stop` always takes the full 10 seconds.
- Deploys cause a burst of 502/connection-reset errors.
- Zombie processes if the app spawns child processes (e.g. Puppeteer/Chromium for PDF reports, shell commands).
- The shell-form `CMD` problem (file 02): `/bin/sh` is PID 1 and does not forward signals.
- `npm start` as PID 1: npm may not forward signals reliably to the node child.

### 12.3 Fix 1: a tiny init process (tini)

**tini** is a minimal init: it runs as PID 1, forwards signals to your app, and reaps zombies.

```bash
$ docker run --init payments-api:1.4.2           # Docker injects tini as PID 1
```

```yaml
services:
  api:
    init: true
```

Or bake it into the image:

```dockerfile
RUN apk add --no-cache tini                      # Alpine
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

```text
PID 1: tini  --SIGTERM-->  PID 7: node dist/server.js
       (reaps zombies)
```

`dumb-init` is a similar alternative. On ECS, `initProcessEnabled: true` in `linuxParameters` does the same. Kubernetes has no direct flag; use tini in the image (or `shareProcessNamespace`, which makes the pause container PID 1).

### 12.4 Fix 2: handle SIGTERM in your code (graceful shutdown)

**Graceful shutdown** means: on SIGTERM, stop accepting new work, finish in-flight work, close connections, then exit with code 0, all within the grace period.

**Node.js / Express:**

```typescript
// src/server.ts
import express from 'express';
import { Pool } from 'pg';

const app = express();
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
let shuttingDown = false;

app.get('/health', (_req, res) => {
  // readiness: tell the load balancer to stop sending traffic while shutting down
  if (shuttingDown) return res.status(503).json({ status: 'shutting-down' });
  res.json({ status: 'ok' });
});

app.get('/payments/:id', async (req, res) => {
  const { rows } = await pool.query('SELECT * FROM payments WHERE id = $1', [req.params.id]);
  res.json(rows[0] ?? null);
});

const port = Number(process.env.PORT ?? 3000);
const server = app.listen(port, '0.0.0.0', () => console.log(`listening on ${port}`));

async function shutdown(signal: string) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, shutting down gracefully`);

  // Force-exit if cleanup hangs (keep below the orchestrator's grace period)
  const timer = setTimeout(() => { console.error('forced exit'); process.exit(1); }, 25_000);
  timer.unref();

  server.close(async (err) => {          // stop accepting new connections; wait for in-flight requests
    try {
      await pool.end();                  // close DB pool
      console.log('closed cleanly');
      process.exit(err ? 1 : 0);
    } catch (e) {
      console.error(e);
      process.exit(1);
    }
  });
  server.closeIdleConnections?.();       // Node 18.2+: drop idle keep-alive sockets
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

**ASP.NET Core:**

The .NET Generic Host already listens for SIGTERM and performs a graceful shutdown: it stops Kestrel from accepting new connections, waits for in-flight requests, then calls `StopAsync` on hosted services. You configure the timeout and hook into it:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// How long the host waits for graceful shutdown (default is 30 s in recent .NET versions;
// keep it below the orchestrator's stop timeout)
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));

builder.Services.AddHealthChecks();
builder.Services.AddHostedService<OutboxPublisher>();

var app = builder.Build();

app.Lifetime.ApplicationStopping.Register(() =>
{
    app.Logger.LogInformation("SIGTERM received: draining requests");
});

app.MapHealthChecks("/health");
app.Run();

// A background service that stops cleanly
public sealed class OutboxPublisher(ILogger<OutboxPublisher> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            // publish a batch; pass stoppingToken to every async call
            await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
        }
        logger.LogInformation("Outbox publisher stopped cleanly");
    }
}
```

Key points for .NET: use exec form `ENTRYPOINT ["dotnet", "App.dll"]` so `dotnet` is PID 1 and gets SIGTERM; pass `CancellationToken`s everywhere; make background jobs (Hangfire, hosted services) idempotent so a job interrupted at shutdown can be safely retried.

### 12.5 Align the timeouts

```text
Orchestrator stop timeout  >  app's graceful shutdown timeout  >  longest normal request
   docker stop -t 30            HostOptions 25 s / Node 25 s          e.g. 10 s
   ECS stopTimeout 30 (default 30 s, max 120 s on Fargate)
   Kubernetes terminationGracePeriodSeconds 30 (default)
```

Also: load balancers need a moment to stop sending traffic to a stopping container. Returning 503 from the readiness/health endpoint during shutdown and using **connection draining / deregistration delay** on the AWS ALB target group avoids errors during deploys.

---

## 13. Restart policies

A **restart policy** tells Docker what to do when a container's main process exits.

| Policy | Behaviour |
|---|---|
| `no` (default) | Never restart. |
| `on-failure[:N]` | Restart only if the exit code is non-zero; optionally at most N times. |
| `always` | Always restart when it stops; also starts it when the Docker daemon starts. A manual `docker stop` is respected until the daemon restarts, then it comes back. |
| `unless-stopped` | Like `always`, but if you stopped it manually, it stays stopped even after daemon restarts. |

```bash
$ docker run -d --restart unless-stopped payments-api:1.4.2
$ docker update --restart on-failure:5 api        # change on an existing container
$ docker inspect -f '{{.RestartCount}}' api
3
```

Details:

- Docker uses an increasing delay between restarts (starting at 100 ms, doubling, capped), so a crash-looping container does not hammer the host.
- Restart policies do **not** react to "unhealthy" status. Only process exit triggers them.
- A restart reuses the **same container** (same writable layer), unlike orchestrators that replace it with a new one.
- For one-off jobs (migrations), use `no`.
- With **Compose** on a single VM, `restart: unless-stopped` is the usual choice for long-running services. With orchestrators, the orchestrator handles restarts and replacements; Docker restart policies are not used.

A container stuck in a restart loop shows `Restarting (1) 3 seconds ago` in `docker ps`. See the playbook (section 19.1).

---

## 14. Logging

### 14.1 The container way: log to stdout/stderr

In containers, apps should write logs to **standard output** (stdout) and **standard error** (stderr), not to files. Docker captures both streams and hands them to a **logging driver**. This is one of the **Twelve-Factor App** principles: "treat logs as event streams".

Why:

- `docker logs`, `docker compose logs`, ECS, and Kubernetes all collect stdout/stderr automatically.
- Log files inside the container fill its writable layer (and the host disk), are lost on replacement, and need rotation.

Prefer **structured logs** (JSON, one event per line) so log platforms can index fields:

```json
{"ts":"2026-12-09T10:15:01.123Z","level":"info","msg":"payment captured","paymentId":"pay_123","amount":125.00,"traceId":"4bf92f35..."}
```

- **Node**: `pino` writes JSON to stdout by default. Avoid `console.log` of huge objects in hot paths.
- **.NET**: the built-in console logger has a JSON formatter (`builder.Logging.AddJsonConsole()`), or Serilog with `WriteTo.Console(new RenderedCompactJsonFormatter())`. If you use Serilog file sinks today, switch production containers to the console sink.

Never log secrets, full card numbers, or personal data. In fintech this is a compliance issue (PCI DSS, GDPR).

### 14.2 Logging drivers

| Driver | Where logs go | `docker logs` works? |
|---|---|---|
| `json-file` (default) | JSON files on the host under `/var/lib/docker/containers/<id>/` | Yes |
| `local` | Compact, rotated files (more efficient) | Yes |
| `journald` | systemd journal | Yes |
| `syslog` | A syslog server | Depends on version ("dual logging" keeps a local cache) |
| `awslogs` | **Amazon CloudWatch Logs** | Via dual logging |
| `fluentd`, `gelf`, `splunk`, `gcplogs` | Log shippers / platforms | Via dual logging |
| `none` | Discarded | No |

Newer Docker Engines keep a local copy for `docker logs` even with remote drivers ("dual logging"); check your version's behaviour.

### 14.3 Rotation: avoid filling the disk

The default `json-file` driver **does not rotate** unless configured. A chatty container can fill the host disk. Configure globally in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

(or use `"log-driver": "local"`, which rotates by default). Restart dockerd after changing it; it applies to **new** containers. Per container:

```bash
$ docker run -d --log-opt max-size=10m --log-opt max-file=3 payments-api:1.4.2
```

### 14.4 Sending logs to CloudWatch

```bash
$ docker run -d \
    --log-driver=awslogs \
    --log-opt awslogs-region=us-east-1 \
    --log-opt awslogs-group=/fintech/payments-api \
    --log-opt awslogs-create-group=true \
    payments-api:1.4.2
```

On ECS this is configured in the task definition (`logConfiguration` with `awslogs`, or **FireLens** with Fluent Bit to route logs to several destinations). The host/task needs IAM permission to write to CloudWatch Logs.

### 14.5 Beyond logs: metrics and traces

Logs alone are not enough in production. Add **metrics** (Prometheus format, CloudWatch metrics) and **distributed tracing** (OpenTelemetry). Both .NET and Node have first-class OpenTelemetry SDKs; containers typically send telemetry to a collector sidecar or agent (e.g. the AWS Distro for OpenTelemetry collector).

---

## 15. Healthchecks in production

Two questions, two kinds of checks:

| Check | Question | On failure |
|---|---|---|
| **Liveness** | "Is the process stuck or broken beyond repair?" | Restart/replace the container |
| **Readiness** | "Can it serve traffic right now?" (dependencies reachable, warm-up done, not shutting down) | Stop sending traffic, but do not kill it |
| **Startup** (Kubernetes) | "Has it finished starting?" | Delay liveness checks for slow starters |

Design rules:

- Liveness should be **cheap and local**: do not check the database in liveness, or a DB outage restarts every container (making the outage worse).
- Readiness may check critical dependencies, with short timeouts and caching.
- Return quickly (< 1 s). Use a dedicated endpoint that bypasses auth.

ASP.NET Core example with tags:

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddSqlServer(builder.Configuration.GetConnectionString("Default")!, tags: ["ready"]); // from AspNetCore.HealthChecks.SqlServer package

app.MapHealthChecks("/health/live",  new() { Predicate = r => r.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
```

Where each platform reads health:

- **Docker / Compose**: Dockerfile `HEALTHCHECK` or Compose `healthcheck` (status only; Compose uses it for `depends_on`).
- **AWS ECS**: container `healthCheck` in the task definition (a command, like Docker's) **plus** the **ALB target group health check** (HTTP path). ECS replaces tasks that fail either.
- **Kubernetes**: `livenessProbe`, `readinessProbe`, `startupProbe`. Dockerfile `HEALTHCHECK` is ignored.

---

## 16. Registries: Docker Hub, Amazon ECR, Azure ACR

### 16.1 Docker Hub

- Default registry; public and private repositories; Docker Official Images and Verified Publishers.
- **Pull rate limits** apply to anonymous and free accounts (exact limits change; check Docker's current policy). CI pipelines that pull from Docker Hub anonymously can fail with `toomanyrequests`. Fixes: authenticate, use a paid plan, or mirror/cache base images in your own registry (ECR **pull-through cache** can proxy Docker Hub).
- Use **access tokens**, not your password, for `docker login` in CI.

```bash
$ echo "$DOCKERHUB_TOKEN" | docker login -u myuser --password-stdin
$ docker push myuser/payments-api:1.4.2
```

### 16.2 Amazon ECR

ECR is AWS's private registry. Each AWS account has a registry per region: `<account-id>.dkr.ecr.<region>.amazonaws.com`.

Create a repository and log in:

```bash
$ aws ecr create-repository \
    --repository-name fintech/payments-api \
    --image-tag-mutability IMMUTABLE \
    --image-scanning-configuration scanOnPush=true \
    --region us-east-1

$ aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
Login Succeeded
```

The password from `get-login-password` is a temporary token (valid about 12 hours). Access is controlled by **IAM** (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecr:InitiateLayerUpload`... for push; `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` for pull). ECS tasks pull using the **task execution role**; EC2 hosts use their instance role. The **amazon-ecr-credential-helper** avoids manual logins on build machines.

Tag and push:

```bash
$ REG=123456789012.dkr.ecr.us-east-1.amazonaws.com
$ docker tag payments-api:1.4.2 $REG/fintech/payments-api:1.4.2
$ docker push $REG/fintech/payments-api:1.4.2
```

Important ECR features:

| Feature | Why you want it |
|---|---|
| **Tag immutability** | A pushed `1.4.2` can never be overwritten; deploys are reproducible |
| **Scan on push / enhanced scanning (Inspector)** | Vulnerability reports, continuous rescans |
| **Lifecycle policies** | Auto-delete old/untagged images to control cost |
| **Replication** | Copy images to other regions/accounts (DR, multi-region) |
| **Pull-through cache** | Cache Docker Hub / other public registries inside AWS |
| **Encryption** | At rest with KMS |
| **VPC endpoints** | Pull images without internet access (private subnets) |

Lifecycle policy example (keep the last 30 release images, delete untagged after 7 days):

```json
{
  "rules": [
    { "rulePriority": 1, "description": "expire untagged",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" } },
    { "rulePriority": 2, "description": "keep last 30 tagged",
      "selection": { "tagStatus": "tagged", "tagPatternList": ["*"], "countType": "imageCountMoreThan", "countNumber": 30 },
      "action": { "type": "expire" } }
  ]
}
```

### 16.3 Azure Container Registry (ACR)

```bash
$ az acr create --resource-group rg-fintech --name fintechacr --sku Standard
$ az acr login --name fintechacr
$ docker tag payments-api:1.4.2 fintechacr.azurecr.io/payments-api:1.4.2
$ docker push fintechacr.azurecr.io/payments-api:1.4.2

# ACR can also build in the cloud (no local Docker needed):
$ az acr build --registry fintechacr --image payments-api:1.4.2 .
```

Access via Microsoft Entra ID (managed identities for App Service / AKS), geo-replication in Premium tier, Defender for Containers scanning, and Notation signing support.

### 16.4 Others

GitHub Container Registry (`ghcr.io`, auth with `GITHUB_TOKEN` in Actions), Google Artifact Registry, and self-hosted Harbor (with built-in scanning and signing policies) or JFrog Artifactory.

---

## 17. Building images in CI

### 17.1 What a good pipeline does

```text
 git push
    |
    v
+---------+   +-----------+   +------------+   +--------+   +--------+   +---------+   +---------+
| lint &  |-->| build     |-->| scan       |-->| push   |-->| sign   |-->| deploy  |-->| smoke   |
| unit    |   | (buildx,  |   | (Trivy,    |   | (ECR,  |   | (cosign|   | dev ->  |   | tests   |
| tests   |   |  cache)   |   |  fail gate)|   |  tags) |   |  digest|   | stage ->|   |         |
+---------+   +-----------+   +------------+   +--------+   +--------+   | prod    |   +---------+
                                                                         | (same   |
                                                                         |  digest)|
                                                                         +---------+
```

Principles:

- **Build once**, tag with version + Git SHA, **promote the same digest** through environments.
- Use **remote build cache** (CI runners start empty).
- **Fail the pipeline** on HIGH/CRITICAL CVEs with fixes.
- Use **short-lived credentials** (OIDC to AWS/Azure) rather than stored access keys.
- Generate **SBOM/provenance** and **sign** by digest.

### 17.2 GitHub Actions example (to Amazon ECR, with OIDC)

```yaml
# .github/workflows/image.yml
name: build-image
on:
  push:
    branches: [main]
    tags: ['v*']

permissions:
  id-token: write      # OIDC for AWS and keyless cosign
  contents: read

env:
  AWS_REGION: us-east-1
  ECR_REPO: fintech/payments-api

jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-ecr-push
          aws-region: ${{ env.AWS_REGION }}

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPO }}
          tags: |
            type=semver,pattern={{version}}
            type=sha,prefix=sha-

      # Build once for scanning (load locally, single platform)
      - uses: docker/build-push-action@v6
        with:
          context: .
          load: true
          tags: scan-me:local
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - uses: aquasecurity/trivy-action@master   # pin to a released version in real use
        with:
          image-ref: scan-me:local
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: '1'

      # Multi-arch build and push (layers come from cache)
      - id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          provenance: mode=max
          sbom: true

      - uses: sigstore/cosign-installer@v3
      - run: |
          cosign sign --yes ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPO }}@${{ steps.build.outputs.digest }}
```

(Action versions move; pin to current major versions or commit SHAs in real pipelines.)

### 17.3 Azure DevOps pipeline example

Since many .NET teams use Azure DevOps (with code on Azure Repos):

```yaml
# azure-pipelines.yml
trigger:
  branches: { include: [develop, main] }

pool:
  vmImage: ubuntu-latest

variables:
  imageRepo: fintech/payments-api
  tag: $(Build.BuildNumber)

steps:
  - task: Docker@2
    displayName: Build
    inputs:
      command: build
      containerRegistry: fintech-ecr-connection        # or an ACR service connection
      repository: $(imageRepo)
      Dockerfile: src/Payments.Api/Dockerfile          # adjust to your repo
      buildContext: .
      tags: |
        $(tag)
        sha-$(Build.SourceVersion)

  - script: |
      docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest \
        image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $(imageRepo):$(tag)
    displayName: Scan with Trivy

  - task: Docker@2
    displayName: Push
    inputs:
      command: push
      containerRegistry: fintech-ecr-connection
      repository: $(imageRepo)
      tags: |
        $(tag)
        sha-$(Build.SourceVersion)
```

For ECR from Azure DevOps you can use the AWS Toolkit tasks (`ECRPushImage`) or `aws ecr get-login-password` in a script step with AWS credentials from a service connection. With BuildKit-specific features (secrets, cache mounts, multi-arch), call `docker buildx build` in a script step.

### 17.4 Docker-in-Docker vs socket mounting in CI

When CI jobs themselves run in containers, they need a way to build images:

- **Mount the host's Docker socket**: fast and simple, but the job controls the host daemon (security risk on shared runners).
- **Docker-in-Docker (`docker:dind`)**: a nested daemon, needs `--privileged`.
- **Daemonless builders**: BuildKit rootless, **kaniko**, **Buildah**: build images without a Docker daemon or privileges, common in Kubernetes-based CI. (Check the maintenance status of each tool before adopting it.)

---

## 18. A hardened production run: everything together

On a single VM with Compose (for example a small internal tool on EC2):

```yaml
# compose.prod.yaml
services:
  api:
    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/fintech/payments-api:1.4.2
    restart: unless-stopped
    init: true
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    environment:
      NODE_ENV: production
      NODE_OPTIONS: --max-old-space-size=384
    secrets:
      - db_password
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 512M }
    pids_limit: 200
    stop_grace_period: 30s
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s
    logging:
      driver: awslogs
      options:
        awslogs-region: us-east-1
        awslogs-group: /fintech/payments-api
    ports:
      - "127.0.0.1:3000:3000"     # only the local reverse proxy (or ALB via host port) reaches it
    networks: [backend]

networks:
  backend: {}

secrets:
  db_password:
    file: /etc/fintech/secrets/db_password    # provisioned by config management from Secrets Manager
```

The equivalent settings exist in an ECS task definition (`user`, `readonlyRootFilesystem`, `linuxParameters.capabilities.drop`, `initProcessEnabled`, `memory`, `cpu`, `healthCheck`, `logConfiguration`, `secrets`) and in a Kubernetes pod `securityContext`.

---


## 19. Troubleshooting playbook

The general method, for any problem:

```text
1. OBSERVE   docker ps -a           -> state, exit code, restart count, health
2. READ      docker logs --tail 200 <c>
3. INSPECT   docker inspect <c>      -> State, Config (Cmd, Entrypoint, Env, User), Mounts, NetworkSettings
4. ENTER     docker exec -it <c> sh  (or docker debug / netshoot sidecar for minimal images)
5. REPRODUCE docker run --rm -it --entrypoint sh <image>   -> poke around the image itself
6. EVENTS    docker events --since 30m   -> die, oom, kill, health_status events
7. HOST      docker system df, df -h, free -m, dmesg | tail   -> disk, memory, kernel OOM messages
```

A handy one-liner for state:

```bash
$ docker inspect -f 'status={{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} restarts={{.RestartCount}} error={{.State.Error}} health={{if .State.Health}}{{.State.Health.Status}}{{end}}' api
status=exited exit=1 oom=false restarts=0 error= health=
```

### 19.1 Container exits immediately (or restart loop)

**Symptoms**: `docker ps` shows nothing; `docker ps -a` shows `Exited (x) 2 seconds ago`, or `Restarting (1)`.

**Diagnose**:

```bash
$ docker ps -a --filter name=api --format '{{.Status}}'
Exited (1) 3 seconds ago
$ docker logs api
Error: Cannot find module '/app/dist/server.js'
$ docker inspect -f '{{json .Config.Entrypoint}} {{json .Config.Cmd}} {{.Config.WorkingDir}}' api
null ["node","dist/server.js"] /app
$ docker run --rm -it --entrypoint sh payments-api:1.4.2     # look inside the image
/app $ ls dist
ls: dist: No such file or directory                           # build output was never copied
```

**Common causes and fixes by exit code**:

| Exit code / message | Likely cause | Fix |
|---|---|---|
| `0` immediately | Main process finished: no long-running command (e.g. `bash` without `-it`, a script that runs and ends, a server started in background with `&` or as a daemon) | Run the server in the foreground (`nginx -g 'daemon off;'`, no `&`) |
| `1` | App error at start-up: missing env var, bad config, DB unreachable, unhandled exception | Read `docker logs`; check env with `docker inspect`; add retries for DB |
| `127` / `exec: "xyz": executable file not found in $PATH` | Typo in CMD, binary not installed, wrong base image | Fix CMD; check with `--entrypoint sh` |
| `no such file or directory` on a script that exists | **CRLF line endings** (Windows) or a shebang pointing to `/bin/bash` on Alpine (no bash) | Convert to LF; use `#!/bin/sh` or install bash |
| `exec format error` | Wrong CPU architecture (arm64 image on amd64 host or vice versa), or script missing shebang | Build for the right `--platform`; add `#!/bin/sh` |
| `126` / `permission denied` on entrypoint | Script not executable | `COPY --chmod=755` or `RUN chmod +x` |
| `137` | Killed: OOM or SIGKILL | See 19.2 |
| `139` | Segfault: native library issue (often glibc vs musl) | Try `-slim` instead of Alpine; rebuild native modules inside the image |
| .NET: `You must install or update .NET to run this application` | Runtime image version does not match the target framework | Match `aspnet:<version>` to `<TargetFramework>` |
| .NET: `Couldn't find a valid ICU package` | Globalization libs missing (Alpine/chiseled) | Use `-extra` chiseled, install `icu-libs`, or invariant mode |

**Restart loops**: set `--restart no` temporarily (`docker update --restart no api`) so the container stays exited and you can read logs and inspect it calmly.

### 19.2 OOMKilled (exit code 137)

**Diagnose**:

```bash
$ docker inspect -f '{{.State.OOMKilled}} {{.HostConfig.Memory}}' api
true 536870912                              # 512 MB limit
$ docker events --filter container=api --filter event=oom --since 1h
2026-12-09T10:20:33 container oom 1a2b3c... (name=api)
$ docker stats --no-stream api              # watch usage climb before it dies
$ dmesg | grep -i -E "killed process|out of memory" | tail      # on the host (Linux)
Memory cgroup out of memory: Killed process 41230 (node) total-vm:..., anon-rss:520000kB
```

If `OOMKilled` is false but the exit code is 137, something sent SIGKILL: `docker kill`, a stop timeout (app ignored SIGTERM), or the host-level OOM killer under host memory pressure.

**Fixes**:

1. **Is the limit realistic?** Measure normal peak usage; give headroom. SQL Server needs at least about 2 GB; a .NET API often needs a few hundred MB.
2. **Runtime heap sizing**: Node `--max-old-space-size` at about 75% of the limit; .NET usually auto-sizes, but `DOTNET_GCHeapHardLimitPercent` or Workstation GC can help small containers.
3. **Memory leak?** Memory grows steadily and never drops. Take heap snapshots (`node --inspect`, `--heapsnapshot-near-heap-limit`; `dotnet-counters`, `dotnet-gcdump`, `dotnet-dump` from a sidecar or debug image) and look for growing caches, unclosed streams, event listener leaks, huge in-memory report generation.
4. **Spiky workloads** (loading a whole CSV or report into memory): stream data instead of buffering.
5. **tmpfs usage counts toward the memory limit.** A big tmpfs can trigger OOM.

### 19.3 Port not reachable

**Symptoms**: `curl: (7) Failed to connect`, `connection refused`, `connection reset`, browser timeout.

**Diagnose step by step**:

```bash
# 1. Is the container running and the port published?
$ docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
NAMES  STATUS         PORTS
api    Up 2 minutes   0.0.0.0:8080->3000/tcp

# 2. Does the app listen, and on which address and port, INSIDE the container?
$ docker exec api sh -c 'netstat -lnt 2>/dev/null || ss -lnt'
Proto Local Address    State
tcp   127.0.0.1:3000   LISTEN        <- BUG: only loopback
# (minimal image without tools?)
$ docker run --rm --network container:api nicolaka/netshoot ss -lntp

# 3. Can you reach it from inside the container itself?
$ docker exec api wget -qO- http://localhost:3000/health

# 4. From another container on the same network?
$ docker run --rm --network appnet nicolaka/netshoot curl -s http://api:3000/health

# 5. From the host?
$ curl -v http://localhost:8080/health
```

**Common causes**:

| Cause | Fix |
|---|---|
| App listens on `127.0.0.1` / `localhost` inside the container | Bind to `0.0.0.0` (Node `app.listen(port, '0.0.0.0')`, Vite `--host 0.0.0.0`, ASP.NET `ASPNETCORE_URLS=http://+:8080`) |
| Wrong container port in `-p` (e.g. `-p 8080:80` but .NET 8+ listens on 8080) | `-p 8080:8080`; check `ASPNETCORE_HTTP_PORTS` |
| Port not published at all | Add `-p`; `EXPOSE` alone does not publish |
| Host port already used | `Bind for 0.0.0.0:8080 failed: port is already allocated`; pick another host port; find the user with `docker ps` or `netstat -ano` (Windows) / `ss -lntp` (Linux) |
| Container crashed / unhealthy | `docker logs` |
| Using `localhost` from **another container** | Use the service name |
| Container on a different network | `docker network connect` or fix Compose networks |
| Cloud firewall | AWS **security group** must allow the port from the ALB/your IP; NACLs; for ECS on awsvpc, the task's own security group |
| Proxy returns 502 | Upstream name/port wrong, or nginx cached an old IP (file 03, section 4.4) |
| HTTPS vs HTTP mismatch | ASP.NET `UseHttpsRedirection` redirecting to a port that is not published; terminate TLS at the load balancer and configure forwarded headers |

### 19.4 Permission denied on a volume

**Symptoms**: `EACCES: permission denied, open '/data/uploads/x.pdf'`, `UnauthorizedAccessException: Access to the path '/app/data' is denied`, Postgres `could not open file ... Permission denied`, SQL Server `The process cannot access /var/opt/mssql/...`.

**Diagnose**:

```bash
$ docker exec api id
uid=1654(app) gid=1654(app)
$ docker exec api ls -ln /data
drwxr-xr-x 2 0 0 4096 Dec  9 10:00 uploads        # owned by root (0), app is 1654: cannot write
$ docker inspect -f '{{json .Mounts}}' api           # is it a bind mount or volume? which source?
```

**Fixes** (details in file 03, section 12):

- Bind mount: `sudo chown -R 1654:1654 ./uploads` on the host (or the UID your app uses).
- Named volume: create the folder with correct ownership in the image **before** first use; or an init container that `chown`s once.
- Dev: run as your own UID: `--user "$(id -u):$(id -g)"`.
- SELinux hosts: add `:Z` / `:z` to the bind mount.
- Windows/macOS Docker Desktop bind mounts usually map permissions loosely; problems mostly appear on Linux servers, so test there.
- Never "fix" by running as root or `chmod -R 777`.

### 19.5 Slow builds

**Diagnose**:

```bash
$ docker build --progress=plain -t api . 2>&1 | tee build.log    # see each step and timing, and CACHED lines
#  => [internal] load build context
#  => => transferring context: 812.45MB  12.3s      <- huge context!
#  => [4/7] RUN npm ci                    74.2s     <- not cached
$ docker buildx du                                  # build cache usage
```

**Common causes and fixes**:

| Cause | Fix |
|---|---|
| Huge build context (`node_modules`, `.git`, `bin/obj`, data files) | `.dockerignore` |
| Cache busted early (`COPY . .` before dependency install) | Copy lock/csproj files first, install, then copy source |
| Changing values early in the file (a build arg with the date/commit used at the top) | Move such `ARG`/`LABEL` to the end |
| Package downloads every time | `RUN --mount=type=cache,...` for npm/NuGet/apt |
| CI runners with empty cache | Remote cache (`--cache-from/--cache-to type=registry` or `type=gha`) |
| Multi-arch with QEMU emulation | Cross-compile (`$BUILDPLATFORM`/`$TARGETARCH`) or native arm64 runners |
| Single-stage build doing everything sequentially | Multi-stage: independent stages build in parallel |
| Docker Desktop on Windows building from `/mnt/c` | Keep sources in the WSL2 filesystem |
| `--no-cache` left in a script | Remove it; use `--pull` to refresh only the base |

### 19.6 Image too big

**Diagnose**:

```bash
$ docker images payments-api
REPOSITORY     TAG     SIZE
payments-api   1.4.2   1.21GB                 <- too big for a Node API
$ docker history --no-trunc --format '{{.Size}}\t{{.CreatedBy}}' payments-api:1.4.2 | sort -h -r | head
780MB   RUN /bin/sh -c npm install            <- dev deps included
310MB   FROM node:22 (base layers)            <- full Debian base
95MB    COPY . .                              <- .git and test data copied
$ dive payments-api:1.4.2                     # browse each layer's files, see "wasted space"
```

**Fixes**: multi-stage build; slim/alpine/distroless/chiseled runtime; `npm ci --omit=dev`; `.dockerignore`; clean package caches in the same `RUN`; avoid `RUN chown -R` (use `COPY --chown`); for .NET consider trimming or Native AOT where appropriate. See file 02, section 19.

### 19.7 More problems you will meet

| Problem | Diagnose | Fix |
|---|---|---|
| **Disk full** on host: `no space left on device` | `docker system df -v`; `df -h /var/lib/docker` | `docker system prune` (careful with `-a --volumes`); log rotation; prune build cache `docker builder prune` |
| **Unhealthy** container | `docker inspect -f '{{json .State.Health}}' api` shows the check's output | Fix the endpoint; make sure `curl/wget` exists in the image; increase `start_period` for slow starters |
| **DNS failure** inside containers: `getaddrinfo ENOTFOUND` / `EAI_AGAIN` | `docker exec api nslookup postgres`; `cat /etc/resolv.conf` | Same network? Corporate DNS/VPN: set `dns` in daemon.json; check Alpine/musl DNS quirks |
| **Cannot pull**: `toomanyrequests` | Docker Hub rate limit | Log in; mirror base images to ECR (pull-through cache) |
| **Cannot pull**: `no basic auth credentials` / `denied` | Not logged in to ECR, token expired, IAM missing | `aws ecr get-login-password ... | docker login`; check IAM policy and repo policy |
| **manifest unknown** / `not found` | Tag does not exist, typo, or wrong platform | `docker buildx imagetools inspect <image>` |
| **TLS errors** calling external APIs: `unable to get local issuer certificate` | Corporate TLS inspection or missing CA certificates in a minimal image | Install `ca-certificates`; add corporate root CA; never disable TLS verification |
| **Time zone wrong** in logs/reports | `docker exec api date` | Keep containers on UTC; convert in the app; install tzdata if you need named zones |
| **Clock-sensitive auth fails** (JWT `nbf`/`exp`) | Host clock drift (WSL2 after sleep was a known case) | Sync the host clock (NTP); restart WSL (`wsl --shutdown`) |
| **Hot reload not working** in Docker Desktop | File events not crossing VM boundary | `docker compose watch`; polling (`CHOKIDAR_USEPOLLING=true`, `DOTNET_USE_POLLING_FILE_WATCHER=1`); keep code in WSL2 |
| **Works locally, fails in ECS** | Different env vars, secrets, IAM role, architecture, or health check | Compare task definition env/secrets; check CloudWatch logs; verify image platform; check target group health check path/port |

### 19.8 Debugging minimal (distroless/chiseled) images

```bash
# Option 1: Docker Desktop's docker debug (brings its own tools, works without a shell in the image)
$ docker debug api

# Option 2: sidecar container sharing PID and network namespaces
$ docker run --rm -it --pid=container:api --network=container:api --cap-add SYS_PTRACE nicolaka/netshoot
~ # ps aux                       # see the app's processes
~ # ls /proc/1/root/app          # browse the app container's filesystem through /proc
~ # curl localhost:8080/health

# Option 3: a debug variant of the image (a build target with a shell), used only temporarily
$ docker build --target debug -t api:debug .
```

---

## 20. Docker vs Podman

**Podman** (from Red Hat) is a container engine compatible with Docker's CLI and with OCI images.

| | Docker | Podman |
|---|---|---|
| Architecture | Client + long-running **daemon** (`dockerd`, usually root) | **Daemonless**: each `podman` command starts containers directly (via conmon + runc/crun) |
| Root | Daemon runs as root by default; rootless mode optional | **Rootless by default** |
| CLI | `docker ...` | Mostly identical (`alias docker=podman` works for most commands) |
| Images | OCI / Docker images | Same images, same registries |
| Compose | `docker compose` (built in) | `podman compose` (wraps a compose provider) or `podman-compose` |
| Pods | No pod concept | Native **pods** (groups of containers sharing namespaces, like Kubernetes pods); `podman kube generate/play` converts to/from Kubernetes YAML |
| systemd | Restart policies in the daemon | Integrates with systemd (**Quadlet** unit files) to run containers as services |
| Build | BuildKit / buildx | Buildah under the hood |
| Desktop | Docker Desktop (licence terms for larger companies) | Podman Desktop (free, open source) |
| Socket API | Docker API | Offers a Docker-compatible API socket so many tools work |

When teams choose Podman: stricter security requirements (no root daemon), RHEL environments, licence concerns with Docker Desktop, or wanting a smooth path to Kubernetes YAML.

Interview answer: "Both run OCI containers with nearly the same CLI. Docker uses a central root daemon; Podman is daemonless and rootless by default, supports pods, and integrates with systemd. Images are interchangeable."

Other names you may hear: **containerd + nerdctl** (Docker-like CLI directly on containerd), **CRI-O** (Kubernetes-only runtime), **Rancher Desktop / Colima / OrbStack** (desktop alternatives on Mac/Windows), **Buildah / kaniko** (daemonless image builders).

---

## 21. Docker in the bigger picture: orchestration and why Kubernetes comes next

### 21.1 What Docker alone does not do

Docker (and Compose) manage containers on **one machine**. Production systems need more:

| Need | Docker alone | Orchestrator |
|---|---|---|
| Run on many machines | No | Schedules containers across a cluster |
| Replace failed containers / nodes | Restart policy on the same host only | Reschedules elsewhere automatically |
| Rolling deploys with zero downtime | Manual | Built in (rolling update, rollback) |
| Auto-scaling on CPU/requests | No | Yes (horizontal scaling) |
| Load balancing and service discovery across hosts | No | Yes |
| Secrets and config distribution | Basic | Integrated |
| Health-based traffic routing | No | Readiness probes / target groups |
| Desired state ("always 3 copies") | No | Reconciliation loops |

An **orchestrator** is the "conductor" that keeps the desired state of many containers on many machines.

### 21.2 The options

| Option | What it is | When |
|---|---|---|
| **Docker Compose on a VM** | One host | Small internal apps, dev, demos |
| **Docker Swarm** | Docker's built-in simple orchestrator | Simple clusters; niche today, limited ecosystem |
| **AWS ECS** (on EC2 or **Fargate**) | AWS's own orchestrator; Fargate = serverless, no servers to manage | Many AWS-only teams: simpler than Kubernetes, deep IAM/ALB/CloudWatch integration |
| **AWS App Runner / Azure Container Apps / Google Cloud Run** | Fully managed "give us an image, we run it" | Simple web services and APIs; fewest knobs |
| **Kubernetes** (EKS, AKS, GKE, or self-managed) | The industry-standard open-source orchestrator | Many services, multi-cloud/portability, large platform teams, rich ecosystem |
| **AWS Lambda container images** | Functions packaged as images | Event-driven workloads |

### 21.3 How your Docker knowledge maps forward

```text
Docker / Compose concept           ECS                               Kubernetes
-------------------------------    -------------------------------   ------------------------------
image (ECR)                         same image                        same image
container                           container in a task               container in a pod
compose service                     ECS service (+ task definition)   Deployment + Service
replicas / --scale                  desiredCount, auto scaling        replicas, HorizontalPodAutoscaler
-p port publishing                  ALB target group + container port Service / Ingress / Gateway
healthcheck                         container healthCheck + ALB check liveness/readiness/startup probes
env / env_file                      environment in task definition    env / ConfigMap
secrets                             secrets (Secrets Manager / SSM)   Secret / External Secrets
volumes                             EFS / EBS volumes                 PersistentVolumeClaim
restart policy                      service scheduler replaces tasks  controller recreates pods
--memory / --cpus                   task/container cpu, memory        resources.requests / limits
user, read_only, cap_drop           task definition fields            securityContext
logs to stdout                      awslogs / FireLens                node log agent (Fluent Bit)
```

Everything you learned (images, layers, non-root, signals, healthchecks, stdout logging, resource limits, secrets at run time) applies directly. Orchestrators add scheduling, scaling, and self-healing on top.

### 21.4 Why Kubernetes comes next for your learning path

- It is the **most asked-about** platform in senior/lead interviews after Docker.
- It is portable across clouds (EKS on AWS, AKS on Azure).
- Concepts like pods, deployments, services, ingress, config maps, and probes build directly on container knowledge.
- Even if your company uses ECS, understanding Kubernetes helps you discuss trade-offs ("we chose ECS Fargate because it is simpler and our team is small; Kubernetes would give us more portability and ecosystem at a higher operational cost").

Suggested next steps after this guide: deploy your containerised app on **AWS ECS Fargate** behind an **ALB** (to connect Docker with your AWS work), then learn **Kubernetes** basics with a local cluster (kind, k3d, or Docker Desktop's Kubernetes) and then EKS.

---

## 22. Key takeaways

- Containers share the host kernel; use **defence in depth**: non-root, minimal images, read-only root filesystem, `--cap-drop=ALL`, `no-new-privileges`, default seccomp/AppArmor, resource limits.
- **Never** use `--privileged` or mount the Docker socket in app containers; Docker API access equals root.
- **Scan** images in CI (Trivy, Docker Scout) and continuously in the registry; **rebuild regularly** on patched bases; generate **SBOMs**; **sign** by digest with cosign (keyless in CI) and verify at deploy.
- **Secrets never go in images.** Inject at run time from a secret manager (AWS Secrets Manager / SSM via ECS `secrets`), prefer IAM roles over keys, rotate anything that leaked.
- Set **memory/CPU/PID limits**; understand exit 137 and how .NET and Node size their heaps.
- PID 1 ignores signals without handlers and must reap zombies: use **exec form**, **tini/`--init`**, and implement **graceful shutdown**; align app and orchestrator timeouts.
- Restart policies: `no`, `on-failure`, `always`, `unless-stopped`; they react to exits, not health.
- Log **structured JSON to stdout/stderr**; configure log rotation or ship to CloudWatch.
- Separate **liveness** and **readiness**; know where each platform reads health.
- Registries: ECR with tag immutability, scanning, lifecycle policies, OIDC-based CI auth.
- Troubleshoot methodically: `ps -a` -> `logs` -> `inspect` -> `exec`/debug -> `events` -> host checks.
- Podman is a daemonless, rootless-by-default alternative with the same images. Orchestrators (ECS, Kubernetes) add multi-host scheduling, scaling, and self-healing; Kubernetes is the next thing to learn.

---

## 23. Interview questions

**1. How do you secure a Docker container in production?**
Use a minimal, trusted, pinned base image; run as a non-root numeric UID; read-only root filesystem with tmpfs for scratch; drop all capabilities and add only what is needed; `no-new-privileges`; keep seccomp/AppArmor defaults; set memory/CPU/PID limits; never use `--privileged` or mount the Docker socket; inject secrets at run time; scan, sign, and regularly rebuild images; restrict published ports and network access.

**2. Why should containers not run as root?**
Without user namespaces, root in the container is root on the host, limited only by namespaces, capabilities, and seccomp. A kernel bug or misconfiguration (host mount, extra capability) then gives an attacker host root. A non-root user limits the impact and blocks system changes inside the container.

**3. What are Linux capabilities and how does Docker use them?**
Root's privileges split into fine-grained units (NET_BIND_SERVICE, SYS_ADMIN, NET_RAW...). Docker grants a reduced default set; `--cap-drop=ALL` with selective `--cap-add` follows least privilege. `--privileged` grants all of them, which is dangerous.

**4. What does `--privileged` do and why avoid it?**
It grants all capabilities, all host devices, and disables seccomp/AppArmor confinement. The container can trivially take over the host. Use specific capabilities or devices instead.

**5. Why is mounting `/var/run/docker.sock` dangerous?**
It gives the container full access to the Docker API, which can start privileged containers mounting the host filesystem, i.e. root on the host. If unavoidable, use a filtering socket proxy and treat that container as highly privileged.

**6. How do you handle secrets with Docker?**
Never bake them into images (COPY, ENV, ARG). Use BuildKit secret mounts at build time. At run time, inject from a secret manager through the orchestrator (ECS task `secrets` from Secrets Manager, Kubernetes Secrets/External Secrets) or mounted secret files; prefer IAM roles to static keys; rotate leaked secrets.

**7. How do you scan images and what do you do with the results?**
Run Trivy or Docker Scout in CI and registry scanning (ECR enhanced scanning). Fail builds on HIGH/CRITICAL with available fixes, triage the rest with documented exceptions, rebuild on patched base images regularly, and update dependencies via Renovate/Dependabot.

**8. What is image signing and why is it useful?**
Signing (cosign/Sigstore, Notation) cryptographically attests that an image digest was produced by a trusted pipeline. Deploy-time verification (admission controllers, AWS Signer) blocks tampered or unknown images. Sign digests, not tags; keyless signing uses CI OIDC identity.

**9. What is an SBOM?**
A Software Bill of Materials: a machine-readable inventory of all components and versions in an image (SPDX or CycloneDX). It enables fast impact analysis when a new CVE appears and is often required for compliance. BuildKit can attach one with `--sbom=true`.

**10. Explain the PID 1 problem.**
The kernel does not apply default signal actions to PID 1, so an app without a SIGTERM handler ignores `docker stop` and is SIGKILLed after the timeout. PID 1 must also reap orphaned zombie processes. Fix with exec-form commands, a minimal init (tini / `--init`), and explicit graceful shutdown handling.

**11. How do you implement graceful shutdown in Node.js and ASP.NET Core?**
Node: handle SIGTERM, mark not-ready, `server.close()` to stop accepting connections and wait for in-flight requests, close DB pools, exit 0, with a forced-exit timer below the orchestrator's timeout. ASP.NET Core: the host handles SIGTERM; configure `HostOptions.ShutdownTimeout`, honour cancellation tokens in hosted services, and use `ApplicationStopping` for custom cleanup. Make sure the process is PID 1 via exec form.

**12. What restart policies exist?**
`no`, `on-failure[:max]`, `always`, `unless-stopped`. They react to the main process exiting, not to unhealthy status. `unless-stopped` respects manual stops across daemon restarts.

**13. What happens when a container exceeds its memory limit?**
The kernel's OOM killer kills a process in the container's cgroup; the container exits with 137 and `OOMKilled: true`. Fix by right-sizing limits, tuning runtime heaps (Node `--max-old-space-size`, .NET GC limits), fixing leaks, or streaming data.

**14. CPU limit exceeded - what happens?**
The container is throttled, not killed. It gets less CPU time, which shows up as higher latency. Monitor throttling metrics and size limits accordingly.

**15. How should containers log?**
Write structured logs to stdout/stderr; the logging driver (json-file with rotation, local, awslogs, fluentd...) or platform agent collects them. Avoid log files in the container. Never log secrets or sensitive personal/payment data.

**16. Liveness vs readiness?**
Liveness answers "is the process broken?" and triggers a restart; it should be cheap and not depend on external systems. Readiness answers "can it take traffic now?" and removes it from load balancing without killing it; it may check dependencies and returns not-ready during shutdown.

**17. A container keeps restarting. How do you debug it?**
`docker ps -a` for exit code and restart count; `docker logs` (logs of earlier runs of the same container are kept, so the crash message is there); `docker inspect` for State, OOMKilled, Cmd, Env, Mounts; disable restarts temporarily (`docker update --restart no`); run the image with `--entrypoint sh` to inspect files; check `docker events` for oom/kill events.

**18. The app works locally but the port is not reachable in a container. Why?**
Most often it listens on 127.0.0.1 inside the container instead of 0.0.0.0, or the mapping targets the wrong container port (e.g. .NET 8+ listens on 8080, not 80). Also check the container is running, the port is published, and firewalls/security groups.

**19. How do you push an image to Amazon ECR?**
Create the repository, authenticate with `aws ecr get-login-password | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com`, tag the image with the full ECR repository URI and a version, then `docker push`. In CI, use OIDC role assumption rather than stored keys; enable tag immutability, scanning, and lifecycle policies.

**20. Docker vs Podman?**
Both run OCI images with nearly identical CLIs. Docker uses a central daemon running as root by default; Podman is daemonless and rootless by default, supports pods and systemd integration (Quadlet), and can generate Kubernetes YAML. Images and registries are shared.

**21. Why do we need orchestration if we have Docker?**
Docker manages containers on one host. Orchestrators (ECS, Kubernetes) schedule containers across many hosts, keep a desired number running, replace failed ones, perform rolling deployments and rollbacks, auto-scale, route traffic based on health, and manage secrets and config at cluster level.

**22. ECS vs Kubernetes - how would you choose?**
ECS (especially Fargate) is simpler, AWS-native, with deep IAM/ALB/CloudWatch integration and little to operate: great for AWS-only teams. Kubernetes (EKS) offers portability, a huge ecosystem, and fine-grained control, at a higher operational and learning cost. Choose based on team size, multi-cloud needs, and platform maturity.

**23. How do you keep images patched over time?**
Automate: Renovate/Dependabot for base images and packages, scheduled CI rebuilds on the latest base patch even without code changes, registry continuous scanning with alerts, and fast redeploy pipelines with immutable tags so patched images roll out safely.

