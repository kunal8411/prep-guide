# 05 - Docker Interview Questions

> Part 5 of the Docker study guide. 80 questions with model answers, from basic to advanced and scenario-based. Files 01-04 explain every topic in depth; this file trains you to **say** it clearly under pressure.

## What you will learn

- How to structure a strong answer to any Docker question.
- 80 questions with model answers, grouped by level:
  - **Level 1 - Basics** (Q1-Q22): concepts every candidate must know.
  - **Level 2 - Intermediate** (Q23-Q45): Dockerfiles, networking, storage, Compose in depth.
  - **Level 3 - Advanced** (Q46-Q62): internals, security, supply chain, performance, CI/CD.
  - **Level 4 - Scenarios** (Q63-Q80): "what would you do if..." questions, the ones leads get most.
- A quick-fire round of one-line answers and a last-minute revision sheet.

## Table of contents

1. [How to answer Docker interview questions](#1-how-to-answer-docker-interview-questions)
2. [Level 1 - Basics](#2-level-1---basics)
3. [Level 2 - Intermediate](#3-level-2---intermediate)
4. [Level 3 - Advanced](#4-level-3---advanced)
5. [Level 4 - Scenario-based](#5-level-4---scenario-based)
6. [Quick-fire round](#6-quick-fire-round)
7. [Key takeaways](#7-key-takeaways)

---

## 1. How to answer Docker interview questions

A good answer has four parts. Use the acronym **D-W-E-T**:

1. **Definition** - one sentence, plain words. ("A volume is Docker-managed storage that lives outside the container's writable layer.")
2. **Why** - the problem it solves. ("...so data survives when the container is replaced.")
3. **Example** - a command, a snippet, or a story from your work. ("In our stack Postgres mounts `pgdata:/var/lib/postgresql/data`...")
4. **Trade-off or gotcha** - shows real experience. ("...but for production we use RDS, because volumes are tied to one host.")

Tips for a lead-level interview:

- **Connect to production**: mention security, observability, cost, and team process, not only commands.
- **Say "it depends" and then say on what**: interviewers want judgement.
- **Admit limits honestly**: "I have not run Swarm in production, but the concept is...".
- **Use your own stack**: React + Node + ASP.NET Core + SQL Server on AWS gives you concrete examples for almost every question.

---

## 2. Level 1 - Basics

**Q1. What is Docker and what problem does it solve?**
Docker is a platform for packaging an application together with everything it needs (runtime, libraries, OS packages, config defaults) into an **image**, and running it as an isolated **container**. It solves "it works on my machine": the same image runs identically on a laptop, CI server, and production. It also removes dependency conflicts between apps on the same machine, speeds up onboarding (`docker compose up` instead of days of setup), and makes deployments repeatable and rollbacks simple (run the previous image).

**Q2. What is a container?**
A container is a normal Linux process isolated with kernel **namespaces** (its own view of processes, network, filesystem mounts, hostname, IPC, users) and constrained by **cgroups** (memory, CPU, PID limits), running on a filesystem assembled from an image's layers plus a thin writable layer. There is no separate operating system inside; all containers on a host share the host kernel. That is why containers start in about a second and use little overhead.

**Q3. What is the difference between a container and a virtual machine?**
A VM virtualises **hardware**: a hypervisor runs complete guest operating systems, each with its own kernel. A container virtualises the **operating system**: it is an isolated process sharing the host kernel. VMs are heavier (GBs, slower boot) but give stronger isolation and can run a different OS. Containers are lighter, denser, and faster to start, but the kernel is a shared attack surface. In the cloud they are combined: containers run inside VMs (EC2) or micro-VMs (Fargate's Firecracker).

**Q4. What is a Docker image?**
An image is a read-only, layered template: an ordered stack of filesystem layers plus a configuration (default command, entrypoint, environment, exposed ports, user, labels). It is identified by a content-addressed digest and usually referred to by a name and tag such as `node:22-alpine`. Images are built from Dockerfiles and stored in registries.

**Q5. Image vs container - explain with an analogy.**
An image is like a **class** and a container is like an **object** created from it; or an image is a **recipe** and the container is the **cooked dish**. You can start many containers from one image, and each has its own writable layer and state. Deleting a container does not change the image.

**Q6. What is a Dockerfile?**
A text file of instructions (`FROM`, `RUN`, `COPY`, `CMD`...) that describes how to build an image step by step. It lives in source control, so the environment is versioned, reviewed, and reproducible like code. `docker build -t name:tag .` executes it.

**Q7. What is a registry? What is a repository?**
A **registry** is a server that stores and distributes images (Docker Hub, Amazon ECR, Azure ACR, GHCR). A **repository** is a collection of related images with the same name but different tags inside a registry, e.g. `fintech/payments-api` with tags `1.4.1`, `1.4.2`. You `push` to and `pull` from repositories.

**Q8. What is Docker Hub?**
Docker's public registry and the default when an image name has no registry host. It hosts Docker Official Images (`nginx`, `postgres`, `node`), verified publisher images, and user repositories. It has pull rate limits for anonymous and free users, so companies often authenticate CI or mirror images into a private registry.

**Q9. What does `docker run` do step by step?**
It pulls the image if missing, creates a container (writable layer, configuration, network endpoint), and starts the main process. Under the hood the CLI calls dockerd's API, dockerd asks containerd to create the container, a containerd-shim is started, and runc sets up namespaces and cgroups and executes the process. Output goes to the logging driver.

**Q10. What are the most important `docker run` flags?**
`-d` (detached), `-it` (interactive terminal), `--name`, `-p host:container` (publish port), `-e` / `--env-file` (environment), `-v` / `--mount` (storage), `--network`, `--rm` (remove on exit), `--restart`, `--memory` and `--cpus` (limits), `--user`, and `--entrypoint`. For example: `docker run -d --name api -p 8080:8080 -e ASPNETCORE_ENVIRONMENT=Staging --memory 512m payments-api:1.4.2`.

**Q11. What is the difference between `docker stop` and `docker kill`?**
`docker stop` sends SIGTERM to PID 1, waits a grace period (10 s by default, configurable), then sends SIGKILL. That gives the app a chance to shut down gracefully. `docker kill` sends SIGKILL immediately (or another signal with `-s`). Use `stop` normally; `kill` for stuck containers.

**Q12. What is the difference between `docker exec` and `docker attach`?**
`exec` starts an **additional** process inside a running container's namespaces, e.g. `docker exec -it api sh` for a shell. `attach` connects your terminal to the **main** process's stdin/stdout; pressing Ctrl+C there can stop the container. For debugging, use `exec`.

**Q13. How do you see logs of a container?**
`docker logs <container>` shows what the main process wrote to stdout/stderr. Useful flags: `-f` to follow, `--tail 100`, `--since 10m`, `-t` for timestamps. If logs are empty, the app probably writes to files instead of stdout, which is an anti-pattern in containers.

**Q14. What does `docker ps -a` show that `docker ps` does not?**
`docker ps` lists only running containers. `-a` includes stopped (exited, created) containers, with their exit status, which is essential when a container crashed on start.

**Q15. Why does a container stop right after starting?**
A container lives only as long as its main process. If the process finishes (e.g. `ubuntu`'s default `bash` with no terminal, a script that completes, a server that daemonises itself into the background) or crashes, the container exits. Check `docker ps -a` for the exit code and `docker logs` for the error.

**Q16. What are image tags and what is special about `latest`?**
A tag is a human-friendly, mutable label pointing to an image, like `1.4.2` or `22-alpine`. `latest` is only the **default tag** used when none is specified; it does not automatically mean newest. Using `latest` in production makes deployments non-reproducible and rollbacks unclear, so use explicit versions.

**Q17. What is the difference between `COPY` and `ADD`?**
Both copy files from the build context into the image. `ADD` also auto-extracts local tar archives and can download URLs (and Git repos in newer syntax). Best practice is `COPY` for clarity and security; use `ADD` only when you need tar extraction or a checksum-verified download.

**Q18. What does `EXPOSE` do?**
It documents which port the application listens on, stored as image metadata and used by `docker run -P`. It does not publish the port or open any firewall. To reach the container from the host you need `-p host:container`.

**Q19. How do you remove unused Docker objects?**
`docker container prune` (stopped containers), `docker image prune` (dangling images; `-a` for all unused), `docker volume prune` (unused volumes, careful), `docker network prune`, `docker builder prune` (build cache), or `docker system prune` for several at once. `docker system df` shows what is using space first. Be careful with volumes: they hold data.

**Q20. What is Docker Compose?**
A tool that defines a multi-container application (services, networks, volumes, environment, dependencies) in one YAML file (`compose.yaml`) and manages it with commands like `docker compose up -d` and `down`. It is ideal for local development stacks, integration tests in CI, and small single-host deployments.

**Q21. What is a volume?**
Docker-managed persistent storage that lives outside a container's writable layer. Data in a volume survives container deletion and can be attached to new containers, which is how databases in containers keep their data. Example: `docker run -v pgdata:/var/lib/postgresql/data postgres:17`.

**Q22. How does Docker run on Windows and macOS?**
Linux containers need a Linux kernel, so Docker Desktop runs a lightweight Linux VM (using WSL2 on Windows, Apple's Virtualization framework on macOS). The Docker CLI on the host talks to the daemon inside the VM, and Docker Desktop forwards published ports to `localhost` and shares folders for bind mounts. Windows containers are a separate mode for Windows-kernel images.

---

## 3. Level 2 - Intermediate

**Q23. Explain image layers and how they affect build speed and size.**
Each filesystem-changing instruction (`RUN`, `COPY`, `ADD`) creates an immutable layer identified by its content hash. Layers are shared between images and cached between builds. For speed, order instructions from least to most frequently changing so cache hits last as long as possible. For size, remember that deleting a file in a later layer does not remove it from an earlier one, so clean up in the same `RUN` or use multi-stage builds.

**Q24. How does the build cache decide whether to reuse a layer?**
For most instructions the cache key is the instruction text plus the parent layer (and relevant build args). For `COPY`/`ADD`, the contents of the copied files are checksummed. The first instruction that misses the cache causes every following instruction to rebuild. Note `RUN apt-get update` stays cached even if upstream packages change; that is why you combine update and install and rebuild with `--pull`/`--no-cache` periodically.

**Q25. How would you write a Dockerfile for a Node.js app to maximise caching?**
Copy `package.json` and `package-lock.json` first, run `npm ci` (ideally with a BuildKit cache mount for `/root/.npm`), then copy the source. Code changes then only rebuild the cheap last layers. Add a `.dockerignore` excluding `node_modules`, `.git`, and build outputs.

```dockerfile
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY . .
```

**Q26. What is a multi-stage build? Give an example.**
A Dockerfile with multiple `FROM` stages where earlier stages build the app and the final stage copies only the output. For ASP.NET Core: build with `mcr.microsoft.com/dotnet/sdk`, `dotnet publish` to `/app/publish`, then `FROM mcr.microsoft.com/dotnet/aspnet` (or a chiseled variant) and `COPY --from=build /app/publish .`. The production image contains no SDK, sources, or test code: smaller, faster to pull, fewer CVEs.

**Q27. CMD vs ENTRYPOINT - when do you use each?**
`ENTRYPOINT` defines the executable that always runs; `docker run` arguments are appended to it. `CMD` defines defaults that are replaced by `docker run` arguments, or default arguments for the entrypoint. For a web API, `CMD ["node","dist/server.js"]` or `ENTRYPOINT ["dotnet","App.dll"]` are both fine. For a CLI tool image, use `ENTRYPOINT` for the program and `CMD` for default flags. For start-up logic, use an entrypoint script ending in `exec "$@"`.

**Q28. Shell form vs exec form?**
Shell form (`CMD node server.js`) runs via `/bin/sh -c`, so the shell is PID 1 and usually does not forward SIGTERM to your app, causing slow, ungraceful shutdowns. Exec form (`CMD ["node","server.js"]`) runs the program directly as PID 1. Exec form does not expand variables; if you need that, use `["sh","-c","exec node server.js --port=$PORT"]`.

**Q29. ARG vs ENV?**
`ARG` is a build-time variable, set via `--build-arg`, not present in running containers; if declared before `FROM` it can parameterise the base image. `ENV` sets variables for later build steps and for running containers, overridable with `docker run -e`. Neither is safe for secrets: ARG values used in `RUN` can appear in history, and ENV is visible via `docker inspect`.

**Q30. What is `.dockerignore` and why does it matter?**
It excludes files from the build context. That makes builds faster (smaller context transfer), improves cache stability, keeps images small, and prevents leaking secrets (`.env`, credentials), Git history, and host-specific artefacts (`node_modules`, `bin/obj`) into images.

**Q31. Explain Docker's network drivers.**
**bridge**: default; private network on one host with NAT; user-defined bridges add DNS. **host**: container uses the host's network stack directly; no isolation, no port mapping. **none**: loopback only. **overlay**: multi-host network for Swarm services using VXLAN. **macvlan/ipvlan**: container appears as a device on the physical LAN with its own IP.

**Q32. Why prefer a user-defined bridge network over the default bridge?**
User-defined bridges give automatic DNS resolution by container/service name through Docker's embedded DNS (127.0.0.11), isolate groups of containers from unrelated ones, and support connecting/disconnecting containers at run time. The default bridge only supports IP addresses, which change. Compose creates a user-defined network per project automatically.

**Q33. How do two containers communicate?**
Attach them to the same user-defined network and use the other container's name (or Compose service name) and its **container** port: e.g. the API connects to `postgres:5432`. No port publishing is needed for container-to-container traffic. Using `localhost` does not work because it refers to the calling container itself.

**Q34. How does a container reach a service on the host machine?**
On Docker Desktop use `host.docker.internal`. On Linux add `--add-host=host.docker.internal:host-gateway` (or `extra_hosts` in Compose) and make sure the host service listens on an address reachable from the Docker bridge, not only 127.0.0.1.

**Q35. Explain `-p 127.0.0.1:5432:5432` vs `-p 5432:5432`.**
The first binds the published port only on the host's loopback interface, so only processes on the host can reach it. The second binds on all interfaces (0.0.0.0), exposing it to the network. On Linux, Docker's iptables rules can bypass ufw, so the second can expose a database to the internet even when the firewall seems to block it.

**Q36. Volume vs bind mount vs tmpfs?**
A **volume** is managed by Docker, portable, pre-populated from the image when empty, and best for persistent data like databases. A **bind mount** maps a specific host path into the container; ideal for development (live code) and single config files, but tied to the host's layout and gives the container access to host files. **tmpfs** is in-memory, non-persistent, used for scratch space, sensitive temporary data, and with read-only root filesystems.

**Q37. Where is volume data stored?**
With the default `local` driver, under Docker's data root, typically `/var/lib/docker/volumes/<name>/_data` on Linux (inside the hidden VM on Docker Desktop). Other drivers can store data on NFS or other backends. You should interact with it through containers or `docker volume` commands, not by editing those files directly.

**Q38. How do you back up and restore a database running in a container?**
Use the database's native tools via `docker exec`: `pg_dump`/`pg_restore` for Postgres, `BACKUP DATABASE`/`RESTORE DATABASE` with sqlcmd for SQL Server, then `docker cp` files out or write to a mounted backup folder. For generic volumes, run a temporary container that mounts the volume and a host folder and creates a tar archive, with writers stopped. In production prefer managed databases with automated backups and test restores.

**Q39. What does `depends_on` do in Compose, and what does it not do?**
The short form only controls start order: the dependency's container is started first. It does not wait until the dependency is ready. The long form supports `condition: service_healthy` (waits for the dependency's healthcheck), `service_completed_successfully` (waits for a one-off job like migrations to exit 0), and `service_started`. Applications should still retry connections because dependencies can restart later.

**Q40. How do environment variables work in Compose?**
Two mechanisms: **interpolation**, where `${VAR}` in `compose.yaml` is replaced from the shell or the project's `.env` file (with defaults `${VAR:-x}` and required checks `${VAR:?msg}`); and **container environment**, set with `environment:` or `env_file:`. The `.env` file is not automatically passed into containers. `docker compose config` shows the resolved result.

**Q41. What are Compose profiles and override files used for?**
Profiles mark optional services (admin UIs, test runners, heavy components) that only start with `--profile name`. Override files layer configuration: `compose.override.yaml` is merged automatically for local development, and `-f base.yaml -f prod.yaml` merges explicit files for other environments. Together they keep one base definition with environment-specific additions.

**Q42. How do you scale a service in Compose and what limits it?**
`docker compose up -d --scale api=3` or `deploy.replicas: 3`. Fixed host port mappings and `container_name` prevent scaling because they must be unique. Put a reverse proxy in front and let it use Docker DNS, which returns all replica IPs. It is still one host; real horizontal scaling across machines needs an orchestrator.

**Q43. How do you run a container as a non-root user?**
Set `USER` in the Dockerfile with a numeric UID (`USER 10001`, `USER node`, `USER $APP_UID` in .NET images) after the root-only steps, copy files with `--chown`, and make sure the app writes only to owned folders, `/tmp`, or volumes, and listens on ports above 1024. At run time `--user` can override it.

**Q44. What is a HEALTHCHECK and how is it used?**
An instruction that runs a command inside the container at intervals; exit 0 means healthy, 1 unhealthy. Docker shows the status in `docker ps`; Compose uses it for `depends_on: service_healthy`; Swarm replaces unhealthy tasks; ECS has an equivalent task-definition health check. Plain Docker does not restart unhealthy containers, and Kubernetes ignores it in favour of probes.

**Q45. What is the difference between `docker compose run` and `docker compose exec`?**
`exec` runs a command in an already running service container. `run` creates a new one-off container for a service, useful for tasks like migrations or tests (`docker compose run --rm api npm test`); it does not publish the service's ports unless `--service-ports` is used.

---


## 4. Level 3 - Advanced

**Q46. Describe Docker's architecture from CLI to kernel.**
The `docker` CLI sends REST calls over a Unix socket (or TCP/SSH) to **dockerd**, which handles the API, images, builds (BuildKit), networks, and volumes. dockerd delegates container lifecycle to **containerd** over gRPC. containerd prepares the filesystem snapshot and starts a **containerd-shim** per container, which invokes **runc**. runc, the OCI runtime, creates namespaces and cgroups, applies seccomp/AppArmor/capabilities, and execs the process, then exits; the shim remains as the parent, holding stdio and reporting the exit code. This is why containers can survive a daemon restart with live-restore.

**Q47. What are the OCI specifications and why do they matter?**
The Open Container Initiative defines the **image spec** (manifest, config, layers, index), the **runtime spec** (bundle and `config.json`, lifecycle), and the **distribution spec** (registry HTTP API). They make the ecosystem interoperable: images built by Docker, Buildah, or kaniko run on Docker, Podman, containerd, CRI-O, ECS, and Kubernetes, and can be stored in any compliant registry. It also lets you swap runtimes (runc, crun, gVisor, Kata).

**Q48. Explain namespaces in detail. Which ones does Docker use?**
Namespaces give a process its own view of a global resource. Docker uses PID (own process tree, app is PID 1), NET (own interfaces, IP, routes, ports), MNT (own mount table, root filesystem from the image), UTS (hostname), IPC (shared memory, semaphores), and CGROUP (own cgroup view). USER namespaces (mapping container root to an unprivileged host UID) are supported via userns-remap or rootless mode but are not enabled by default. Containers can share namespaces deliberately, e.g. `--network container:x` or `--pid host`.

**Q49. What are cgroups v1 vs v2, and why should an app developer care?**
cgroups limit and account resources. v1 had separate hierarchies per controller; v2 has a single unified hierarchy with better memory accounting and pressure metrics (PSI), and is the default on modern distributions. Developers care because runtimes read cgroup files to size themselves: .NET Core 3.0+ and modern JVM/Node versions respect container memory and CPU limits. Old runtimes that read only v1 files, or ignore limits, may size heaps to the host's RAM and get OOMKilled.

**Q50. How does OverlayFS work in Docker?**
The overlay2 driver mounts image layers as read-only "lower" directories and a per-container writable "upper" directory, presenting a merged view. Reads come from the topmost layer containing the file. The first write to a lower-layer file copies it up to the upper layer (copy-on-write). Deletions create whiteout files. This makes container creation instant and layer sharing efficient, but copy-up of large files is slow, so write-heavy data belongs in volumes.

**Q51. What happens to the PID 1 process regarding signals and zombies, and how do you handle it?**
The kernel does not apply default signal dispositions to PID 1, so without an explicit handler SIGTERM is ignored and the container is SIGKILLed after the stop timeout. PID 1 also inherits orphaned processes and must reap them, or zombies accumulate. Handle it with exec-form `CMD`/`ENTRYPOINT`, an init like tini (`--init`, `init: true`, ECS `initProcessEnabled`), `exec "$@"` in entrypoint scripts, and explicit graceful shutdown code in the app.

**Q52. How does BuildKit improve on the legacy builder?**
BuildKit builds a dependency graph of stages and runs independent ones in parallel, skips stages not needed for the target, has content-based caching with export/import to registries or CI caches, supports `RUN --mount` for cache, secrets, SSH, and bind mounts, multi-platform builds via buildx, heredocs, `COPY --link`, build checks, and SBOM/provenance attestations. It has been the default builder since Docker Engine 23.

**Q53. How do you build multi-architecture images efficiently?**
Use `docker buildx build --platform linux/amd64,linux/arm64 --push`, producing an image index with a manifest per platform. Avoid slow QEMU emulation by cross-compiling: run the build stage with `FROM --platform=$BUILDPLATFORM` and target `$TARGETARCH` (e.g. `dotnet publish -a $TARGETARCH`, `GOARCH`), keeping only lightweight steps in the target-platform stage. Alternatively use native builders for each architecture. Watch native npm modules, which must be installed for the target platform.

**Q54. How do you keep secrets out of images during builds?**
Use BuildKit secret mounts: `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci` with `docker build --secret id=npmrc,src=...`. The secret is mounted only for that step in memory and never stored in a layer or history. Use `--mount=type=ssh` with `--ssh default` for private Git. Never use `COPY`, `ENV`, or `ARG` for secrets, and verify with `docker history --no-trunc` and secret scanners.

**Q55. Explain capabilities, seccomp, AppArmor/SELinux and how they layer together.**
Capabilities split root's powers; Docker grants a reduced set and you should drop all and add only what is needed. seccomp filters system calls with a default profile blocking dangerous ones. AppArmor or SELinux are mandatory access control systems restricting file and resource access per container. Together with namespaces, cgroups, non-root users, and `no-new-privileges`, they create defence in depth so a single failure does not lead to host compromise.

**Q56. What is rootless Docker and how is it different from running a container as a non-root user?**
Running as a non-root user means the **process inside** the container is unprivileged, but the daemon and runc still run as root. Rootless Docker runs the **daemon and containers** entirely under an unprivileged host user using user namespaces, so even a daemon or runtime compromise does not give host root. Rootless has some limits (low ports, some networking and cgroup features need configuration). Podman is rootless by default.

**Q57. How do you approach vulnerability management for container images?**
Shift left and keep scanning: minimal base images; Trivy or Docker Scout in CI with a gate on HIGH/CRITICAL fixable findings; continuous registry scanning (ECR enhanced scanning with Inspector) because new CVEs appear after deploy; automated dependency and base-image updates (Renovate/Dependabot); scheduled rebuilds even without code changes; documented risk acceptance in `.trivyignore` with review dates; and SBOMs so you can answer "are we affected?" quickly when a big CVE drops.

**Q58. What are SBOMs, provenance, and signing, and how do they fit in supply-chain security?**
An SBOM lists all components in an image. Provenance records how and where it was built (SLSA). Signing (cosign/Sigstore keyless with CI OIDC identity, or Notation) proves an image digest came from your pipeline. BuildKit can attach SBOM and provenance attestations; cosign signs the digest; admission controllers or platform policies verify signatures before running. Together they defend against tampered images, compromised registries, and unknown components.

**Q59. Tags vs digests in deployment - what is your strategy?**
Build once per commit, tag with an immutable version and Git SHA (plus optional moving tags like `1.4`), enable tag immutability in the registry, and deploy by immutable tag or digest. Promote the **same digest** through dev, staging, and production with environment-specific configuration injected at run time. Rollback means redeploying the previous version. Pin base images by digest with automated update PRs.

**Q60. How do resource limits interact with .NET and Node.js runtimes?**
.NET reads cgroup limits: the GC heap hard limit defaults to 75% of the container memory limit, and `Environment.ProcessorCount` reflects CPU limits, which affects thread pool and Server GC heap counts. Tuning knobs include `DOTNET_GCHeapHardLimitPercent`, Workstation vs Server GC, and dynamic adaptation (DATAS). Node's V8 heap limit depends on version and available memory; setting `--max-old-space-size` to around 75% of the limit avoids hard OOM kills and leaves room for native memory and buffers. CPU limits throttle, so monitor latency and throttling counters.

**Q61. How would you design an image build pipeline in CI?**
Lint and unit test; `docker buildx build` with remote cache (registry or CI cache) and `--target test` for containerised tests; scan with Trivy and fail on fixable HIGH/CRITICAL; push with version and SHA tags to ECR using OIDC short-lived credentials; attach SBOM and provenance; sign the digest with cosign; deploy the same digest to dev, run smoke tests, then promote to staging and production with approvals. Rebuild on a schedule to pick up base-image patches.

**Q62. Docker vs Podman vs containerd/nerdctl - what are the differences?**
Docker is a full platform with a root daemon, BuildKit, Compose, and Desktop. Podman is daemonless and rootless by default with a Docker-compatible CLI, native pods, systemd/Quadlet integration, and Kubernetes YAML generation. containerd is the runtime Docker and Kubernetes use underneath; nerdctl gives it a Docker-like CLI without dockerd. All use OCI images, so images move freely between them.

---

## 5. Level 4 - Scenario-based

For each scenario, show a **method**: gather facts, form hypotheses, test, fix, prevent.

**Q63. A container exits immediately after `docker run`. Walk me through debugging it.**
First `docker ps -a` to see the exit code, then `docker logs` for the error. Exit 0 means the main process finished (no long-running foreground process, e.g. a server that daemonises, or bash without a TTY). Exit 1 is usually an application error such as a missing environment variable or unreachable dependency. 127 means command not found; 126 permission denied; "no such file or directory" for an existing script points to CRLF line endings or a missing interpreter like bash on Alpine; "exec format error" means wrong CPU architecture. I would `docker inspect` the Cmd, Entrypoint, Env, and WorkingDir, and run the image with `--entrypoint sh` to look inside. Then fix and add a test or healthcheck to catch it earlier.

**Q64. Your Node API container gets killed with exit code 137 under load. What do you do?**
Check `docker inspect -f '{{.State.OOMKilled}}'` and `docker events` for OOM events; on the host, `dmesg` shows the kernel OOM message. If it is OOM, compare usage from `docker stats` or metrics with the limit. Short-term, raise the limit and set `--max-old-space-size` to about 75% of it so V8 collects garbage earlier. Then find the cause: a leak (heap snapshots over time), buffering large payloads or reports in memory (switch to streaming), or unbounded caches. If not OOM, 137 means SIGKILL from elsewhere, often the stop timeout because the app ignored SIGTERM.

**Q65. The API in a container works with `curl` inside the container but not from the host. Why?**
Most likely the app listens on `127.0.0.1` inside the container, so forwarded traffic on `eth0` is refused; fix by binding to `0.0.0.0`. Other causes: the port is not published or published to the wrong container port (e.g. `-p 8080:80` while ASP.NET Core 8+ listens on 8080), the host port is taken, or a firewall/security group blocks it. I would check `docker port`, `ss -lnt` inside the container (or via a netshoot sidecar), and then curl from another container on the same network.

**Q66. Deployments cause a spike of 502 errors for a few seconds. How do you fix it?**
This is usually ungraceful shutdown or traffic routed to containers not yet ready. Ensure the app is PID 1 via exec form (or uses tini) and handles SIGTERM: fail readiness, stop accepting new connections, drain in-flight requests, then exit. Align timeouts: app shutdown shorter than the orchestrator's stop timeout, ALB deregistration delay long enough. On start, use readiness checks and a health check grace period so traffic only arrives when the app is warm. Rolling updates with minimum healthy percent at 100% keep capacity during deploys.

**Q67. Docker builds in CI take 15 minutes. How do you speed them up?**
Measure with `--progress=plain` to see which steps are slow and which are not cached. Typical fixes: add a proper `.dockerignore`; reorder so dependency manifests are copied and restored before the source; use `RUN --mount=type=cache` for npm/NuGet; enable remote cache with `--cache-from/--cache-to` (`type=registry` or `type=gha`, `mode=max`) because CI runners are ephemeral; split into multi-stage builds so independent stages run in parallel; avoid QEMU emulation for multi-arch by cross-compiling or using native ARM runners; avoid early-changing build args that bust the cache.

**Q68. A security scan reports 300 vulnerabilities in your image. What is your plan?**
First reduce the surface: switch to a minimal or chiseled base and multi-stage build, which often removes most OS-level findings. Rebuild on the latest patched base. Then filter to HIGH/CRITICAL with fixes available and update those packages (npm/NuGet bumps, base image updates). For the rest, assess exploitability in context (is the vulnerable function reachable? is the package even used at run time?) and document risk acceptance with review dates. Put a CI gate in place, enable continuous registry scanning, and automate updates with Renovate/Dependabot so it does not pile up again.

**Q69. A developer committed an `.env` file with the production DB password and it ended up in an image pushed to ECR. What do you do?**
Treat it as an incident: **rotate the password immediately**, because deleting the image does not undo exposure; anyone with pull access, or any cache or mirror, may have it. Then delete or replace the affected image tags, check who pulled them (CloudTrail for ECR), and review DB access logs. Prevent recurrence: `.dockerignore` excluding `.env*`, secret scanning in CI (Trivy secret scanner, Git pre-commit hooks), moving runtime secrets to AWS Secrets Manager injected via the task definition, and BuildKit secret mounts for build-time credentials.

**Q70. Your app works in Docker Desktop on a Mac but fails on the EC2 server with `exec format error`. Why and how do you fix it?**
The image was built on Apple Silicon (arm64) and the server is amd64, or vice versa. Build multi-platform images with `docker buildx build --platform linux/amd64,linux/arm64 --push`, or at least `--platform linux/amd64`, ideally in CI rather than on laptops. Alternatively deploy to Graviton (arm64) instances, which are often cheaper, once you publish arm64 images.

**Q71. The API cannot connect to SQL Server when started with Compose, but works a minute later. Fix it.**
The API starts before SQL Server is ready to accept connections; plain `depends_on` only orders container start. Add a healthcheck to the SQL Server service (e.g. sqlcmd `SELECT 1`), use `depends_on: sqlserver: condition: service_healthy`, run migrations as a one-off service with `service_completed_successfully`, and add connection retry logic in the app (EF Core `EnableRetryOnFailure` or Polly), since in production there is no Compose ordering and databases can restart at any time.

**Q72. After switching the image to a non-root user, the app fails with "permission denied" writing uploads. How do you fix it properly?**
Check `docker exec id` and `ls -ln` on the target path. The folder or volume is owned by root while the app runs as, say, UID 1654. Fix ownership properly: create the directory in the image with `--chown` or `chown` before switching user (so a fresh named volume inherits it), fix host ownership for bind mounts, or use an init step for existing volumes. Better still for a cloud app, write uploads to S3 instead of the container filesystem. Do not revert to root or use chmod 777.

**Q73. The disk on a Docker host is full. What do you check and clean?**
`docker system df -v` shows images, containers, volumes, and build cache usage; `du` on `/var/lib/docker` shows the rest. Common culprits: unrotated `json-file` logs (configure `max-size`/`max-file` in daemon.json or use the `local` driver), dangling images from repeated builds, build cache, stopped containers, and orphaned volumes. Clean with targeted `prune` commands, being careful with volumes, then prevent it with log rotation, scheduled pruning on build hosts, and registry lifecycle policies.

**Q74. How would you containerise a legacy ASP.NET Core app that writes logs to files and stores session state in memory?**
Switch logging to the console sink with JSON formatting so the platform collects stdout. Move session and cache state out of process (Redis or a database) because containers are disposable and scaled horizontally; also persist ASP.NET Core Data Protection keys centrally so cookies remain valid across instances and restarts. Externalise configuration to environment variables and secrets, listen on 8080 as non-root, add liveness/readiness health checks, handle shutdown cleanly, and build with a multi-stage Dockerfile on a chiseled runtime image. Then test with multiple replicas to catch hidden statefulness.

**Q75. How would you run database schema migrations in a containerised deployment?**
Run migrations as a separate, one-off step before the new app version receives traffic: a Compose service with `service_completed_successfully`, an ECS one-off task in the pipeline, or a Kubernetes Job (not an init container in every replica, to avoid concurrent runs). Make migrations backward-compatible (expand/contract pattern) so old and new app versions can run side by side during rolling deploys. Keep the migration tool in the same image or a dedicated migrations image tagged with the same version. For SSDT-based SQL Server projects, run `sqlpackage` publish of the dacpac from a pipeline step or a tooling container.

**Q76. Your team wants to share one local stack across React, Node, and .NET developers. How would you design the Compose setup?**
A base `compose.yaml` with all services on user-defined networks (frontend/backend), named volumes for Postgres, SQL Server, and Redis, healthchecks and `depends_on` conditions, and a migrations one-off service. Profiles keep heavy or optional pieces (SQL Server, admin tools, e2e tests) off by default. A committed `.env.example`, git-ignored `.env`, and `compose.override.yaml` for local tweaks. Dev targets in each Dockerfile plus `docker compose watch` for fast feedback without bind-mount problems. Databases bound to `127.0.0.1` only. Document the three commands developers need.

**Q77. A container is healthy but users see slow responses only in production. How do you investigate?**
Check resource limits and throttling: CPU throttling counters, memory near the limit causing GC pressure, and `docker stats` or CloudWatch Container Insights. Compare instance types and architectures, noisy neighbours, and network paths (DNS resolution delays, cross-AZ database calls, NAT gateway). Look at application metrics and traces (OpenTelemetry) to find slow dependencies. Validate connection pool sizes relative to `ProcessorCount` and limits. Then reproduce with the same limits locally (`--cpus`, `--memory`) under load.

**Q78. How would you reduce a 1.2 GB .NET image to a production-ready size?**
Use a multi-stage build: SDK only in the build stage, `dotnet publish -c Release` output copied into `aspnet` or `aspnet:<ver>-noble-chiseled` (or `-extra` if ICU/time zones are needed). Add a `.dockerignore` for `bin/obj`, tests, and `.git`. Copy only csproj/props files before restore for caching. Consider self-contained trimming or Native AOT on `runtime-deps` if the app supports it. Verify with `docker history` and `dive`, then run tests on the slim image because globalization or native dependency differences can surface.

**Q79. How would you deploy the containerised app on AWS, and what changes compared to Compose?**
Push images to ECR, define an ECS task definition per service (image by immutable tag, CPU/memory, port mappings, environment, secrets from Secrets Manager, awslogs logging, health check, non-root user, read-only root filesystem), and run ECS services on Fargate in private subnets behind an Application Load Balancer with target group health checks. Use RDS for SQL Server/Postgres and ElastiCache for Redis rather than containers with volumes, S3 for files, IAM task roles instead of keys, and auto scaling policies. Compose concepts map over, but ordering via `depends_on` disappears, so services must tolerate dependencies being unavailable.

**Q80. Someone proposes mounting the Docker socket into a CI agent container so it can build images. How do you respond?**
Explain the risk: socket access is root on the host, so any compromised build job or malicious dependency could take over the build host and access other jobs' secrets. Options: run builds on ephemeral, isolated VMs per job (hosted runners), use rootless BuildKit or kaniko-style daemonless builders, a remote BuildKit builder with restricted access, or a socket proxy limiting API calls. If the socket is used anyway, isolate those hosts from production credentials and keep them ephemeral.

---

## 6. Quick-fire round

One-line answers for rapid questions.

| Question | Answer |
|---|---|
| Default registry? | Docker Hub (`docker.io`) |
| Default network? | `bridge` (docker0) |
| Docker's embedded DNS address? | `127.0.0.11` |
| Default stop timeout? | 10 seconds, then SIGKILL |
| Exit code 137? | Killed by SIGKILL (often OOM) |
| Exit code 143? | Terminated by SIGTERM |
| Exit code 127? | Command not found |
| Command to see image layers? | `docker history <image>` |
| See container resource usage? | `docker stats` |
| See all container config/state? | `docker inspect` |
| Copy a file out of a container? | `docker cp <c>:/path ./local` |
| Files changed in a container? | `docker diff <c>` |
| Remove everything unused (no volumes)? | `docker system prune -a` |
| Compose file default name? | `compose.yaml` (also `docker-compose.yml`) |
| Is `version:` needed in Compose? | No, obsolete |
| Compose command to validate/merge? | `docker compose config` |
| Default Docker storage driver on Linux? | `overlay2` (or containerd snapshotters in newer setups) |
| Default build engine? | BuildKit |
| Multi-arch build command? | `docker buildx build --platform linux/amd64,linux/arm64 --push` |
| ASP.NET Core container default port (.NET 8+)? | 8080 |
| Non-root user in .NET images? | `app`, UID in `$APP_UID` |
| Non-root user in node images? | `node` (UID 1000) |
| Tool to add an init process? | `tini` / `docker run --init` |
| Scan an image with Trivy? | `trivy image <image>` |
| Sign an image? | `cosign sign <image>@<digest>` |
| Log in to ECR? | `aws ecr get-login-password \| docker login --username AWS --password-stdin <registry>` |
| Kubernetes runtime after dockershim removal? | containerd or CRI-O (via CRI) |
| Does Kubernetes use Dockerfile HEALTHCHECK? | No, it uses probes |
| Can Linux containers run natively on Windows? | No, they run in a Linux VM (WSL2) |
| Rootless by default: Docker or Podman? | Podman |

---

## 7. Key takeaways

- Structure answers as **Definition - Why - Example - Trade-off**.
- Basics you must answer instantly: container vs VM, image vs container, layers, registries, `run/ps/logs/exec/stop`, volumes, Compose.
- Intermediate depth: caching and ordering, multi-stage, CMD/ENTRYPOINT and exec form, ARG/ENV, networks and DNS, port publishing, volumes vs bind mounts, `depends_on` conditions, env interpolation.
- Advanced: dockerd/containerd/runc/OCI, namespaces/cgroups/OverlayFS, PID 1, BuildKit and multi-arch, security layers, supply chain (scan, SBOM, sign), runtime behaviour under limits, CI design.
- Scenarios: always show a **method** (observe, hypothesise, test, fix, prevent) and connect to production concerns: security, reliability, cost, team workflow.
- Use your own stack (React, Node, ASP.NET Core, SQL Server, AWS) for examples; it makes answers concrete and credible.

