# 02 - Dockerfiles and Images

> Part 2 of the Docker study guide. Read "01 Docker Fundamentals" first (images, layers, containers).

## What you will learn

- What a Dockerfile is and how `docker build` turns it into an image.
- The **build context** and why `.dockerignore` is essential.
- Every important instruction: `FROM`, `RUN`, `COPY` vs `ADD`, `WORKDIR`, `ENV` vs `ARG`, `EXPOSE`, `USER`, `CMD` vs `ENTRYPOINT`, shell form vs exec form, `HEALTHCHECK`, `LABEL`, plus `SHELL`, `STOPSIGNAL`, `VOLUME`, `ONBUILD`.
- How **layer caching** works and how to order instructions for fast builds.
- **Multi-stage builds** with full, production-ready examples for a Node.js API, a React app served by nginx, and an ASP.NET Core app.
- How to make images small and safe: `alpine`, `slim`, distroless, and **chiseled** .NET images.
- **Tags vs digests**, and a versioning strategy that works in real teams.
- **BuildKit** features: cache mounts, **build secrets**, SSH forwarding, heredocs.
- **buildx** and **multi-architecture images** (amd64 and arm64).

## Table of contents

1. [What a Dockerfile is](#1-what-a-dockerfile-is)
2. [The build context and .dockerignore](#2-the-build-context-and-dockerignore)
3. [FROM](#3-from)
4. [RUN](#4-run)
5. [COPY vs ADD](#5-copy-vs-add)
6. [WORKDIR](#6-workdir)
7. [ENV vs ARG](#7-env-vs-arg)
8. [EXPOSE](#8-expose)
9. [USER](#9-user)
10. [Shell form vs exec form](#10-shell-form-vs-exec-form)
11. [CMD vs ENTRYPOINT](#11-cmd-vs-entrypoint)
12. [HEALTHCHECK](#12-healthcheck)
13. [LABEL and the other instructions](#13-label-and-the-other-instructions)
14. [Layer caching and instruction order](#14-layer-caching-and-instruction-order)
15. [Multi-stage builds](#15-multi-stage-builds)
16. [Full example: Node.js API](#16-full-example-nodejs-api)
17. [Full example: React app served by nginx](#17-full-example-react-app-served-by-nginx)
18. [Full example: ASP.NET Core app](#18-full-example-aspnet-core-app)
19. [Image size optimisation](#19-image-size-optimisation)
20. [Tags, digests and a versioning strategy](#20-tags-digests-and-a-versioning-strategy)
21. [BuildKit](#21-buildkit)
22. [Build secrets](#22-build-secrets)
23. [buildx and multi-architecture images](#23-buildx-and-multi-architecture-images)
24. [Common mistakes](#24-common-mistakes)
25. [Key takeaways](#25-key-takeaways)
26. [Interview questions](#26-interview-questions)

---

## 1. What a Dockerfile is

A **Dockerfile** is a plain text file with step-by-step instructions to build an image. Think of it as a **recipe**: "start from this base, add these ingredients, cook like this, serve like that". Because it is text, it lives in Git next to your code, gets code-reviewed, and produces the same image every time (as long as the inputs are pinned).

A minimal example:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

Build it:

```bash
$ docker build -t payments-api:1.0.0 .
[+] Building 14.2s (11/11) FINISHED
 => [internal] load build definition from Dockerfile                  0.0s
 => [internal] load metadata for docker.io/library/node:22-alpine     0.9s
 => [internal] load .dockerignore                                     0.0s
 => [1/5] FROM docker.io/library/node:22-alpine@sha256:...            3.1s
 => [internal] load build context                                     0.1s
 => [2/5] WORKDIR /app                                                0.1s
 => [3/5] COPY package.json package-lock.json ./                      0.0s
 => [4/5] RUN npm ci --omit=dev                                       8.7s
 => [5/5] COPY . .                                                    0.1s
 => exporting to image                                                0.4s
 => => naming to docker.io/library/payments-api:1.0.0                 0.0s
```

Parts of that command:

- `docker build` - build an image.
- `-t payments-api:1.0.0` - **tag** (name) the result. You can give several `-t` flags.
- `.` - the **build context** (the folder sent to the builder). More in section 2.
- `-f path/to/Dockerfile` - use a Dockerfile with another name or location (default: `Dockerfile` in the context root).

General rules of the file:

- Instructions are written in UPPERCASE by convention (they are case-insensitive).
- Lines starting with `#` are comments. The special first-line comment `# syntax=docker/dockerfile:1` tells BuildKit to use the latest stable Dockerfile syntax (enables newer features like heredocs and `--mount`).
- A backslash `\` at the end of a line continues it on the next line.
- Each instruction runs in order. Instructions that change files (`RUN`, `COPY`, `ADD`) create **layers**; others (`ENV`, `CMD`, `EXPOSE`, `LABEL`...) only change image metadata.

---

## 2. The build context and .dockerignore

### 2.1 What the build context is

When you run `docker build .`, the `.` is the **build context**: the set of files the builder is allowed to see. The builder may run on another machine (a remote BuildKit, a CI runner, a cloud builder), so the client **sends** the context to it. Only files in the context can be used by `COPY` and `ADD`.

```text
docker build -t api .
                    ^
                    |  "context" = this folder and everything inside
                    v
 +---------------------------+        sends files        +------------------+
 | docker CLI on your laptop |  -----------------------> | BuildKit builder |
 +---------------------------+                           +------------------+
```

Consequences:

- `COPY ../shared ./shared` **fails**: you cannot reach outside the context. Fix: build from a parent folder (`docker build -f api/Dockerfile .`) or use named build contexts (`--build-context shared=../shared`, then `COPY --from=shared . ./shared`).
- If the context contains `node_modules` (hundreds of MB), `.git`, `bin/obj`, test data, or local `.env` files, they are sent, slowing builds, and `COPY . .` puts them into the image. That is slow at best and a **security leak** at worst.

### 2.2 .dockerignore

A `.dockerignore` file in the context root lists files to **exclude** from the context. Syntax is similar to `.gitignore`.

For a Node.js / React project:

```gitignore
# .dockerignore
node_modules
npm-debug.log*
dist
build
coverage
.git
.gitignore
.vscode
.idea
.env
.env.*
!.env.example
Dockerfile*
docker-compose*.yml
*.md
**/*.test.ts
**/*.test.tsx
```

For an ASP.NET Core solution:

```gitignore
# .dockerignore
**/bin/
**/obj/
**/.vs/
**/.vscode/
**/node_modules/
**/*.user
**/TestResults/
**/appsettings.Local.json
**/secrets.json
.git
Dockerfile*
docker-compose*
```

Notes:

- `!pattern` re-includes something excluded by an earlier rule.
- `**` matches any number of folders.
- Excluding `bin/obj` matters in .NET: copying your Windows `obj` folder into a Linux build can cause strange restore and build errors.
- A `Dockerfile.dockerignore` next to a specific Dockerfile overrides the root one for that Dockerfile (BuildKit feature), handy in monorepos.

Check what is sent: with BuildKit, the log line `transferring context: 2.31MB` tells you the size. If it says hundreds of MB, your `.dockerignore` is missing something.

---

## 3. FROM

`FROM` sets the **base image**: the starting filesystem you build on. Every Dockerfile starts with `FROM` (only `ARG` and comments/parser directives may come before it).

```dockerfile
FROM node:22-alpine
FROM mcr.microsoft.com/dotnet/aspnet:10.0
FROM nginx:1.27-alpine
FROM postgres:17
FROM scratch                              # completely empty image (for static binaries)
FROM node:22-alpine AS build              # named stage, for multi-stage builds
FROM --platform=$BUILDPLATFORM node:22 AS build   # run this stage on the builder's own CPU arch
FROM node:22-alpine@sha256:2f3a...e91c    # pinned to an exact digest
```

How to choose a base image:

| Choice | Example | When |
|---|---|---|
| Official, full (Debian/Ubuntu) | `node:22`, `python:3.13` | Build stages; when you need compilers and lots of tools |
| `-slim` | `node:22-slim` | Debian with fewer packages; good default runtime for Node |
| `-alpine` | `node:22-alpine` | Very small; uses **musl** libc instead of glibc (see section 19) |
| Runtime-only .NET | `mcr.microsoft.com/dotnet/aspnet:10.0` | Running ASP.NET Core apps |
| Chiseled / distroless | `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled`, `gcr.io/distroless/nodejs22-debian12` | Smallest, most secure runtime: no shell, no package manager |
| `scratch` | `FROM scratch` | Only a static binary (Go, Rust); nothing else at all |

Rules of thumb:

- Prefer **official** or **verified publisher** images. Random images from strangers can contain malware or crypto-miners.
- Always use a **specific tag** (`node:22.12-alpine` or at least `node:22-alpine`), never an implicit `latest`.
- For strict reproducibility, pin by **digest**, and let a bot (Renovate, Dependabot) update the digest with pull requests.

---

## 4. RUN

`RUN` executes a command **at build time**, inside a temporary container, and saves the resulting filesystem changes as a new layer. Use it to install packages, compile code, create folders, set permissions.

```dockerfile
# Debian/Ubuntu based
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

# Alpine based
RUN apk add --no-cache curl

# Node
RUN npm ci --omit=dev

# .NET
RUN dotnet restore "src/Payments.Api/Payments.Api.csproj"
```

Important habits:

1. **Combine related commands with `&&`** in one `RUN`, and clean up in the **same** `RUN`. Each `RUN` is a layer; files deleted in a later layer still take space (see file 01, union filesystem).
2. **Always run `apt-get update` and `apt-get install` in the same `RUN`.** If `update` is its own cached layer, a later change to the `install` line reuses an old package index and can fail with "404 Not Found" or install stale versions.
3. `--no-install-recommends` (apt) and `--no-cache` (apk) avoid extra packages and cached indexes.
4. Use `set -eux` or `&&` so a failing step fails the build. With pipes, use `set -o pipefail` (needs bash) or the build may succeed even though the first command in the pipe failed.
5. Avoid `apt-get upgrade` in Dockerfiles; instead rebuild regularly on a fresh base image tag.

With BuildKit's newer syntax you can also write multi-line scripts as **heredocs**:

```dockerfile
# syntax=docker/dockerfile:1
RUN <<EOF
set -eux
apt-get update
apt-get install -y --no-install-recommends curl
rm -rf /var/lib/apt/lists/*
EOF
```

`RUN` also accepts BuildKit flags: `--mount=type=cache` (persistent caches), `--mount=type=secret` (secrets), `--mount=type=ssh` (SSH agent), `--network=none` (no network). Covered in sections 21 and 22.

---

## 5. COPY vs ADD

Both put files into the image. Prefer **`COPY`**.

### 5.1 COPY

`COPY <src>... <dest>` copies files and folders **from the build context** (or from another build stage) into the image.

```dockerfile
COPY package.json package-lock.json ./        # two files into WORKDIR
COPY src/ ./src/                              # a folder's CONTENTS into ./src/
COPY . .                                      # whole context (minus .dockerignore) into WORKDIR
COPY --chown=node:node . .                    # set owner while copying (no extra chown layer)
COPY --chmod=755 entrypoint.sh /usr/local/bin/
COPY --from=build /app/dist /usr/share/nginx/html   # from an earlier stage
COPY --from=nginx:1.27-alpine /etc/nginx/nginx.conf /tmp/   # from another image
COPY --link dist/ /app/                       # independent layer, better cache reuse when the base changes
```

Details that trip people up:

- If `<dest>` ends with `/`, it is treated as a directory. Copying a **folder** copies its **contents**, not the folder itself: `COPY src/ /app/` gives `/app/index.js`, not `/app/src/index.js`.
- Paths in `<src>` are relative to the context. Paths in `<dest>` are relative to `WORKDIR` if not absolute.
- `--chown` matters: without it, copied files are owned by root. If you later switch to a non-root `USER` and the app writes to its folder, you get "permission denied". Using `RUN chown -R` afterwards **duplicates** every file into a new layer (doubling the size), so `--chown` is better.

### 5.2 ADD

`ADD` does everything `COPY` does, plus two "magic" extras:

1. If `<src>` is a **local tar archive** (`.tar`, `.tar.gz`, ...), it is **automatically extracted**.
2. If `<src>` is a **URL**, it is **downloaded**. Newer syntax also allows Git repositories (`ADD https://github.com/org/repo.git#v1.2 /src`) and `--checksum=sha256:...` to verify downloads.

```dockerfile
ADD rootfs.tar.gz /                 # extracts into /
ADD --checksum=sha256:24454f830c... https://example.com/tool.tar.gz /tmp/
```

### 5.3 Why prefer COPY

- `COPY` is explicit and predictable. `ADD` may extract an archive you wanted to keep as a file.
- `ADD <url>` without a checksum downloads whatever the server returns, which is a supply-chain risk, and the file stays in a layer.
- Official Docker best practice: **use COPY unless you specifically need tar auto-extraction** (or a verified remote download).

Interview answer: "COPY copies local files. ADD also extracts local tar archives and can fetch URLs. Prefer COPY for clarity and security; use ADD only for local tar extraction or checksum-verified downloads."

---

## 6. WORKDIR

`WORKDIR` sets the **current working directory** for the following `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions. It creates the folder if it does not exist.

```dockerfile
WORKDIR /app
COPY . .            # copies into /app
RUN npm ci          # runs in /app
CMD ["node", "server.js"]   # starts in /app
```

Why not `RUN cd /app`? Because each `RUN` is a separate shell. The `cd` is forgotten at the end of that line:

```dockerfile
RUN cd /app          # useless: next instruction starts back in the old directory
RUN npm ci           # runs in / ... wrong
```

Tips:

- Always use **absolute** paths in `WORKDIR` for clarity.
- Do not use `/` as the app directory; it mixes your files with system files.
- `WORKDIR` creates the folder as **root**. If a non-root user must write there, `chown` it or create it with the right owner (see section 9).

---

## 7. ENV vs ARG

Both define variables. The difference is **when they exist**.

### 7.1 ARG: build-time only

`ARG` defines a variable that exists **only while the image is being built**. You set it with `--build-arg`.

```dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-alpine

ARG APP_VERSION=dev
RUN echo "Building version ${APP_VERSION}"
```

```bash
$ docker build --build-arg NODE_VERSION=20 --build-arg APP_VERSION=1.4.2 -t api:1.4.2 .
```

Scope rules (a classic trap):

- An `ARG` **before** `FROM` is only usable **in `FROM` lines**. To use it after `FROM`, re-declare it (`ARG NODE_VERSION` with no value) inside the stage.
- An `ARG` declared in a stage is only visible in that stage.
- `ARG` values are **not** in the running container's environment.
- But `ARG` values **are visible** in `docker history` and image metadata if used in `RUN`. **Never pass secrets as build args.** Use build secrets (section 22).

Predefined args BuildKit gives you automatically: `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT`, `BUILDPLATFORM`, `BUILDARCH`, and proxy args like `HTTP_PROXY`.

### 7.2 ENV: build-time AND run-time

`ENV` sets an environment variable that is available in later build steps **and** in every container started from the image.

```dockerfile
ENV NODE_ENV=production \
    PORT=3000
```

```bash
$ docker run --rm api:1.4.2 printenv NODE_ENV
production
$ docker run --rm -e NODE_ENV=staging api:1.4.2 printenv NODE_ENV   # override at run time
staging
```

Use `ENV` for safe defaults (`NODE_ENV=production`, `ASPNETCORE_HTTP_PORTS=8080`, `DOTNET_RUNNING_IN_CONTAINER=true`, `TZ=UTC`). Never put secrets in `ENV`: they are baked into the image metadata and anyone with the image can read them with `docker inspect`.

### 7.3 Combining them

A common pattern: pass a build arg and persist it as an env var.

```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
LABEL org.opencontainers.image.version=${APP_VERSION}
```

### 7.4 Comparison

| | `ARG` | `ENV` |
|---|---|---|
| Available during build | Yes (after declaration, in its stage) | Yes (after declaration) |
| Available in running container | No | Yes |
| Set from CLI | `docker build --build-arg K=V` | `docker run -e K=V` (overrides) |
| Can be used in `FROM` | Yes (if declared before `FROM`) | No |
| Safe for secrets | No | No |

---

## 8. EXPOSE

`EXPOSE` **documents** which port the app inside the container listens on.

```dockerfile
EXPOSE 3000
EXPOSE 8080/tcp
EXPOSE 5353/udp
```

What it does **not** do: it does **not** publish the port or open any firewall. The container is still unreachable from the host until you run with `-p`:

```bash
$ docker run -d -p 3000:3000 api:1.4.2     # this publishes it
$ docker run -d -P api:1.4.2               # publishes every EXPOSEd port on a random host port
$ docker port <container>
3000/tcp -> 0.0.0.0:32768
```

Why use it then?

- Documentation for humans and tools (`docker inspect` shows it).
- `-P` uses it.
- Some platforms and tools read it as a hint.

Containers on the same Docker network can reach each other on any port the app listens on, `EXPOSE` or not.

---

## 9. USER

`USER` sets which user (and optionally group) runs the following `RUN` instructions and the container's main process.

By default, containers run as **root** (UID 0). Combined with a kernel bug or a misconfiguration, a process running as root inside a container has a much easier path to taking over the host. Running as a **non-root user** is one of the most important security practices (file 04).

Many official images already include a non-root user:

| Image | Built-in user |
|---|---|
| `node:*` | `node` (UID 1000) |
| `mcr.microsoft.com/dotnet/*` (8.0+) | `app` (UID available as `$APP_UID`, value 1654) |
| `nginxinc/nginx-unprivileged` | `nginx` (UID 101), listens on 8080 |
| distroless `:nonroot` tags | `nonroot` (UID 65532) |

Using them:

```dockerfile
# Node
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

```dockerfile
# .NET
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "Payments.Api.dll"]
```

Creating your own user:

```dockerfile
# Debian/Ubuntu
RUN groupadd --system --gid 10001 appgroup \
 && useradd --system --uid 10001 --gid appgroup --no-create-home appuser
USER 10001:10001

# Alpine
RUN addgroup -S -g 10001 appgroup && adduser -S -u 10001 -G appgroup appuser
USER 10001:10001
```

Tips:

- Use a **numeric UID** in `USER` (`USER 10001`). Kubernetes `runAsNonRoot` can only verify numeric users.
- Put `USER` **after** the steps that need root (package installs), and **before** `CMD`/`ENTRYPOINT`.
- A non-root process cannot bind ports below 1024 (unless given `CAP_NET_BIND_SERVICE`). That is why ASP.NET Core images since .NET 8 default to port **8080**, and why `nginx-unprivileged` listens on 8080.
- Files the app must write (uploads, temp) must be owned by that user, or better, written to a volume or `/tmp`.

---


## 10. Shell form vs exec form

`RUN`, `CMD`, and `ENTRYPOINT` can be written two ways. This choice changes how your app receives signals, so it matters a lot in production.

### 10.1 The two forms

```dockerfile
# SHELL form: a plain string
CMD node server.js

# EXEC form: a JSON array of strings (double quotes required!)
CMD ["node", "server.js"]
```

- **Shell form** runs the command through a shell: Docker actually executes `/bin/sh -c "node server.js"`.
- **Exec form** runs the program directly, with no shell in between.

### 10.2 Why it matters: PID 1 and signals

```text
SHELL FORM                                   EXEC FORM
PID 1: /bin/sh -c "node server.js"           PID 1: node server.js
   |                                            ^
   +-- PID 7: node server.js                    | SIGTERM goes straight to node
        ^                                       | -> app shuts down gracefully
        | SIGTERM goes to sh (PID 1)
        | sh does NOT forward it to node
        | -> node never hears it; after 10 s Docker sends SIGKILL
```

With shell form, `/bin/sh` is PID 1. Most simple shells do not forward signals to their children. When you `docker stop`, your app never gets SIGTERM, cannot finish in-flight requests, and is killed after the timeout. Every deploy and scale-down becomes slow and abrupt.

(Some shells, such as `dash`, `exec` the last command automatically in simple cases, so sometimes it "just works". Do not rely on it.)

### 10.3 Side effects of each form

| | Shell form | Exec form |
|---|---|---|
| Variable expansion (`$PORT`) | Yes, the shell expands it | **No**, `$PORT` is passed literally |
| Pipes, `&&`, redirects | Yes | No (unless you call a shell yourself) |
| Signals reach your app | Usually no | Yes |
| Needs a shell in the image | Yes | No (works on distroless) |

If you need variable expansion **and** correct signals, use exec form calling a shell that `exec`s the app:

```dockerfile
CMD ["sh", "-c", "exec node server.js --port=${PORT}"]
```

`exec` replaces the shell process with node, so node becomes PID 1.

### 10.4 Rule

- `RUN`: shell form is fine (it is build-time; convenient).
- `CMD` and `ENTRYPOINT`: **always exec form**.
- Avoid `CMD ["npm", "start"]` in production: npm becomes PID 1 and, depending on the npm version, may not forward signals well and adds an extra process. Use `CMD ["node", "dist/server.js"]`.

---

## 11. CMD vs ENTRYPOINT

Both define what runs when a container starts. They differ in how easily they are overridden and how they combine.

### 11.1 CMD: the default command (easy to override)

`CMD` gives a default command. Anything you type after the image name in `docker run` **replaces** it.

```dockerfile
FROM node:22-alpine
CMD ["node", "server.js"]
```

```bash
$ docker run api              # runs: node server.js
$ docker run api node -v      # runs: node -v   (CMD replaced)
$ docker run -it api sh       # runs: sh        (handy for debugging)
```

Only the **last** `CMD` in a Dockerfile counts.

### 11.2 ENTRYPOINT: the fixed executable

`ENTRYPOINT` sets the executable that always runs. Arguments from `docker run` are **appended** to it instead of replacing it. To replace it you need the explicit `--entrypoint` flag.

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
ENTRYPOINT ["dotnet", "Payments.Api.dll"]
```

```bash
$ docker run api                          # dotnet Payments.Api.dll
$ docker run api --urls http://+:9090     # dotnet Payments.Api.dll --urls http://+:9090
$ docker run --entrypoint sh -it api      # override completely
```

### 11.3 Using both: ENTRYPOINT = program, CMD = default arguments

```dockerfile
ENTRYPOINT ["node", "cli.js"]
CMD ["--help"]
```

```bash
$ docker run tool               # node cli.js --help
$ docker run tool migrate up    # node cli.js migrate up
```

### 11.4 The combination table

| | No ENTRYPOINT | `ENTRYPOINT exec_entry p1` (shell form) | `ENTRYPOINT ["exec_entry","p1"]` |
|---|---|---|---|
| **No CMD** | error / base image default | `/bin/sh -c exec_entry p1` | `exec_entry p1` |
| **`CMD ["c1","c2"]`** | `c1 c2` | `/bin/sh -c exec_entry p1` (CMD ignored!) | `exec_entry p1 c1 c2` |
| **`CMD c1 c2`** (shell) | `/bin/sh -c c1 c2` | `/bin/sh -c exec_entry p1` (CMD ignored!) | `exec_entry p1 /bin/sh -c c1 c2` |

Takeaway: **use exec form for both**. A shell-form `ENTRYPOINT` ignores `CMD` and `docker run` arguments entirely.

### 11.5 The entrypoint script pattern

Many official images (postgres, mysql) use an `ENTRYPOINT` shell script that prepares things at start-up, then hands over to the main process with `exec "$@"`:

```bash
#!/bin/sh
# docker-entrypoint.sh
set -e

# Example: write runtime config for a React app from env vars
cat > /usr/share/nginx/html/env-config.js <<EOF
window.__ENV__ = { API_URL: "${API_URL:-/api}" };
EOF

# Hand over to CMD (nginx), so it becomes PID 1 and receives signals
exec "$@"
```

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /docker-entrypoint.sh
ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

`"$@"` is "all arguments", i.e. the `CMD`. `exec` replaces the script process with nginx. Without `exec`, the script stays PID 1 and signals do not reach nginx.

### 11.6 Which to use when

- **Web apps and APIs**: `CMD ["node", "server.js"]` or `ENTRYPOINT ["dotnet", "App.dll"]`. Both fine. `CMD` is easier to override for debugging.
- **CLI tools** packaged as images (e.g. a migration runner): `ENTRYPOINT` for the tool, `CMD` for default arguments.
- **Start-up preparation**: entrypoint script + `exec "$@"`.

---

## 12. HEALTHCHECK

### 12.1 Why

"Running" does not mean "working". Your API process can be alive but stuck (deadlock, lost DB connection, thread pool starvation). A **healthcheck** is a command Docker runs periodically inside the container to ask "are you actually OK?".

### 12.2 Syntax

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
```

| Option | Meaning | Default |
|---|---|---|
| `--interval` | Time between checks | 30s |
| `--timeout` | Max time for one check | 30s |
| `--start-period` | Grace period after start; failures do not count (successes do) | 0s |
| `--start-interval` | Check frequency during the start period (newer Engine versions) | 5s |
| `--retries` | Consecutive failures before "unhealthy" | 3 |

Exit code `0` = healthy, `1` = unhealthy. `HEALTHCHECK NONE` disables a check inherited from the base image.

### 12.3 What you see

```bash
$ docker ps
CONTAINER ID  IMAGE        STATUS                    NAMES
1a2b3c4d5e6f  api:1.4.2    Up 2 minutes (healthy)    api
$ docker inspect -f '{{json .State.Health}}' api
{"Status":"healthy","FailingStreak":0,"Log":[{"Start":"...","ExitCode":0,"Output":"{\"status\":\"ok\"}"}]}
```

States: `starting` -> `healthy` or `unhealthy`.

### 12.4 Important facts

- **Plain Docker does not restart an unhealthy container.** It only marks it. Docker Compose uses health for `depends_on: condition: service_healthy`; Docker Swarm replaces unhealthy tasks; AWS ECS can use a container health check. **Kubernetes ignores the Dockerfile `HEALTHCHECK`** and uses its own liveness/readiness/startup probes.
- The check runs **inside** the container, so the tool (`curl`, `wget`) must exist in the image. Alpine has `wget` (BusyBox), not `curl`. Distroless and chiseled images have neither. Options: a tiny health-check binary or script in your own language (`node healthcheck.js`), or rely on the orchestrator's HTTP probes instead.
- Keep the health endpoint cheap. Separate **liveness** ("process OK") from **readiness** ("dependencies OK, can take traffic"). ASP.NET Core has `app.MapHealthChecks("/health")` built in.

Node example without curl:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=15s \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
```

(Node 18+ has a global `fetch`.)

---

## 13. LABEL and the other instructions

### 13.1 LABEL

`LABEL` adds key-value **metadata** to the image. Use the standard OCI keys so tools understand them:

```dockerfile
ARG GIT_SHA=unknown
ARG BUILD_DATE
LABEL org.opencontainers.image.title="payments-api" \
      org.opencontainers.image.description="Payments REST API" \
      org.opencontainers.image.source="https://dev.azure.com/org/project/_git/payments" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.vendor="My Fintech Ltd" \
      org.opencontainers.image.licenses="Proprietary"
```

```bash
$ docker image inspect -f '{{json .Config.Labels}}' payments-api:1.4.2
```

Labels let you answer "which Git commit is running in production?", which is a common audit question in fintech. (`MAINTAINER` is deprecated; use a label.)

### 13.2 SHELL

Changes the default shell for shell-form instructions:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN curl -fsSL https://example.com/install.sh | bash     # now fails if curl fails
```

### 13.3 STOPSIGNAL

Sets which signal `docker stop` sends (default SIGTERM). nginx's official image uses `STOPSIGNAL SIGQUIT` for a graceful shutdown.

```dockerfile
STOPSIGNAL SIGQUIT
```

### 13.4 VOLUME

`VOLUME /data` marks a path as a mount point. If you do not mount anything there, Docker creates an **anonymous volume** at run time. Downsides: anonymous volumes pile up, and any changes the Dockerfile makes to that path **after** the `VOLUME` line are discarded. Many teams avoid `VOLUME` in their own Dockerfiles and declare volumes explicitly in `docker run -v` or Compose.

### 13.5 ONBUILD

`ONBUILD <instruction>` registers an instruction that runs when **another** Dockerfile uses this image as its base. Rare today; can surprise people. Avoid unless you build internal base images on purpose.

### 13.6 Quick reference table

| Instruction | Creates a layer? | Purpose |
|---|---|---|
| `FROM` | (base layers) | Base image / new stage |
| `RUN` | Yes | Run command at build time |
| `COPY` / `ADD` | Yes | Add files |
| `WORKDIR` | Tiny | Set working directory |
| `ENV` | No (metadata) | Env var, build + run |
| `ARG` | No | Build-time variable |
| `EXPOSE` | No | Document port |
| `USER` | No | Set user |
| `CMD` / `ENTRYPOINT` | No | Start command |
| `HEALTHCHECK` | No | Health command |
| `LABEL` | No | Metadata |
| `SHELL`, `STOPSIGNAL`, `VOLUME`, `ONBUILD` | No | See above |

---

## 14. Layer caching and instruction order

### 14.1 How the cache works

When building, BuildKit checks each instruction: "have I built this exact step before, on top of this exact parent layer?"

- For `RUN`: the cache key is the **command text** (plus parent layer and relevant args/env). BuildKit does **not** check whether the result of the command would be different today. `RUN apt-get update` stays cached forever until something before it changes.
- For `COPY`/`ADD`: the cache key includes a **checksum of the copied files' contents**. Change one byte in a copied file, and that step reruns.
- **Once one step misses the cache, every later step is rebuilt.** The cache is a chain.

```text
Step            Cache?           Why
FROM            HIT
WORKDIR         HIT
COPY package*   HIT              package files unchanged
RUN npm ci      HIT              (30 s saved)
COPY . .        MISS             you edited src/payments.ts
RUN npm run build  REBUILT       everything after a miss is rebuilt
```

### 14.2 The ordering rule

**Put things that change rarely at the top, things that change often at the bottom.**

Bad (every code change reinstalls all packages):

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY . .                  # any file change busts the cache here...
RUN npm ci                # ...so this reruns every time (slow)
CMD ["node", "server.js"]
```

Good (packages reinstall only when `package*.json` change):

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./   # changes rarely
RUN npm ci                                # cached unless dependencies change
COPY . .                                  # changes often, but now it is cheap
CMD ["node", "server.js"]
```

Same idea in .NET: copy `*.csproj` (and `Directory.Packages.props`, `NuGet.config`, the `.sln`) first, `dotnet restore`, then copy the rest and `dotnet publish --no-restore`.

### 14.3 Other cache tips

- Use `npm ci` (uses the lock file exactly) rather than `npm install`.
- Use **BuildKit cache mounts** so even when a step reruns, the package manager's download cache is reused (section 21).
- In CI, runners start empty. Use **remote cache**: `--cache-from` / `--cache-to` with `type=registry` or `type=gha` (GitHub Actions) so CI builds reuse layers from previous runs.
- To force a full rebuild: `docker build --no-cache .`. To refresh the base image: `--pull`.
- To bust the cache at one point on purpose, add an `ARG` whose value changes (e.g. `ARG CACHEBUST=1`) before the step.

---

## 15. Multi-stage builds

### 15.1 The problem

To **build** a .NET or TypeScript app you need SDKs, compilers, dev dependencies, and source code. To **run** it you need only the runtime and the compiled output. If one image does both, the production image carries:

- the whole SDK (hundreds of MB),
- source code, test files,
- dev dependencies (TypeScript, Jest, ESLint),
- possibly secrets used during build.

Bigger images mean slower pulls, slower scaling, more vulnerabilities to patch, and more tools for an attacker to use.

### 15.2 The solution

A **multi-stage build** uses several `FROM` lines in one Dockerfile. Each `FROM` starts a new **stage**. You build in an early stage, then `COPY --from=<stage>` only the needed output into a small final stage. Everything else is thrown away.

Analogy: you cook in a big messy kitchen (build stage) but serve only the plate (final stage) to the guest. The guest never sees the pans.

```text
  Stage "build" (big: SDK, node_modules with dev deps, sources)
  +-------------------------------------------------+
  | FROM node:22 AS build                           |
  | npm ci, npm run build  -> /app/dist             |
  +-------------------------------------------------+
                     |
                     | COPY --from=build /app/dist ./dist
                     v
  Stage "runtime" (small: runtime + output only)  <-- this becomes the image
  +-------------------------------------------------+
  | FROM node:22-alpine                             |
  | dist/, production node_modules                  |
  +-------------------------------------------------+
```

Useful features:

- Name stages: `FROM node:22 AS build`.
- Build only up to a stage: `docker build --target test .` (run tests in CI), `--target dev` (a dev image).
- BuildKit builds **independent stages in parallel** and **skips stages** the target does not need.
- `COPY --from=` can also take an external image: `COPY --from=busybox:1.36 /bin/wget /usr/bin/wget`.

---

## 16. Full example: Node.js API

A TypeScript Express API (`src/server.ts`, compiled to `dist/`).

Project layout:

```text
payments-api/
  src/server.ts
  package.json
  package-lock.json
  tsconfig.json
  .dockerignore
  Dockerfile
```

`package.json` scripts:

```json
{
  "name": "payments-api",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start": "node dist/server.js",
    "test": "jest"
  }
}
```

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

ARG NODE_VERSION=22

############################
# Stage 1: deps - production dependencies only
############################
FROM node:${NODE_VERSION}-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

############################
# Stage 2: build - all dependencies + compile TypeScript
############################
FROM node:${NODE_VERSION}-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

############################
# Stage 3: test - optional, used in CI with --target test
############################
FROM build AS test
COPY jest.config.* ./
COPY tests ./tests
RUN npm test

############################
# Stage 4: runtime - small, non-root
############################
FROM node:${NODE_VERSION}-alpine AS runtime
ENV NODE_ENV=production \
    PORT=3000
WORKDIR /app

# tini: a tiny init process that forwards signals and reaps zombies (see file 04)
RUN apk add --no-cache tini

COPY --from=deps  --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=15s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

Why each choice:

- **`deps` stage** installs only production packages, so the runtime image has no TypeScript, Jest, or ESLint.
- **`build` stage** has dev dependencies to compile.
- **`test` stage** lets CI run `docker build --target test .`; a failing test fails the build. The final image does not depend on it, so a normal build skips it.
- **Cache mount** on `/root/.npm` keeps npm's download cache between builds (it is not stored in the image).
- **`--chown=node:node`** plus `USER node`: non-root, and files are owned correctly without an extra layer.
- **`tini`** as PID 1, exec-form `CMD`: SIGTERM reaches node quickly. (Alternative: `docker run --init` adds tini for you.)

Build and run:

```bash
$ docker build -t payments-api:1.0.0 .
$ docker build --target test -t payments-api:test .     # CI: run tests inside the build
$ docker run -d --name api -p 3000:3000 payments-api:1.0.0
$ curl -s localhost:3000/health
{"status":"ok"}
$ docker images payments-api
REPOSITORY     TAG     IMAGE ID       CREATED          SIZE
payments-api   1.0.0   7b8c9d0e1f2a   30 seconds ago   ~170MB   # varies; mostly the Node runtime
```

Note on native modules: packages like `bcrypt` or `sharp` compile native code for the OS and libc they are installed on. Installing them on your Mac/Windows host and copying `node_modules` into a Linux image breaks them (`invalid ELF header`). Always run `npm ci` **inside** the image (as above) and keep `node_modules` in `.dockerignore`.

---

## 17. Full example: React app served by nginx

A React app (Vite) is just static files after `npm run build`: HTML, JS, CSS. You do not need Node.js at run time. Serve them with **nginx**, a fast web server.

```text
react-web/
  src/...
  public/...
  index.html
  package.json
  package-lock.json
  vite.config.ts
  nginx.conf
  40-env-config.sh
  .dockerignore
  Dockerfile
```

`nginx.conf` (single-page-app routing, caching, gzip, API proxy):

```nginx
server {
    listen 8080;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    # Hashed assets (main.4f3a2c.js) can be cached for a long time
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # Optional: forward API calls to the backend container (avoids CORS in some setups)
    location /api/ {
        proxy_pass http://api:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # SPA fallback: unknown paths return index.html so React Router can handle them
    location / {
        add_header Cache-Control "no-cache";
        try_files $uri $uri/ /index.html;
    }

    # Basic security headers (server level)
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

nginx gotcha: `add_header` at server level is **not inherited** by a `location` that has its own `add_header` lines (here `/assets/` and `/`). Those locations send only their own headers. To keep the security headers everywhere, repeat them inside each such location, or put them in a snippet file and `include` it in each location. Project B in file 06 shows the repeated version.

The runtime configuration problem: Vite replaces `import.meta.env.VITE_API_URL` **at build time**. So the API URL is baked into the JS files, and you would need a different image per environment. That breaks the rule "build once, deploy everywhere". The fix is to load config at **run time** from a small `env-config.js` written by an entrypoint script:

```bash
#!/bin/sh
# 40-env-config.sh  (runs at container start, before nginx)
set -e
cat > /usr/share/nginx/html/env-config.js <<EOF
window.__ENV__ = {
  API_URL: "${API_URL:-/api}",
  ENVIRONMENT: "${APP_ENV:-production}"
};
EOF
```

In `index.html`, add `<script src="/env-config.js"></script>` before your bundle, and in code read `window.__ENV__.API_URL`. Only put **public** values here: everything shipped to the browser is visible to users.

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

############################
# Stage 1: build the static site
############################
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build            # Vite outputs to /app/dist

############################
# Stage 2: serve with unprivileged nginx
############################
FROM nginxinc/nginx-unprivileged:1.27-alpine AS runtime
# The unprivileged image runs as user nginx (UID 101) and listens on 8080

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build --chown=101:101 /app/dist /usr/share/nginx/html
COPY --chmod=755 40-env-config.sh /docker-entrypoint.d/40-env-config.sh

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:8080/ >/dev/null || exit 1
# Base image already defines ENTRYPOINT ["/docker-entrypoint.sh"] and CMD ["nginx","-g","daemon off;"]
```

Note: the official nginx images already have an entrypoint script that runs every executable `*.sh` file in `/docker-entrypoint.d/` and then does `exec "$@"` to start nginx as PID 1. So our script just drops into that folder and does not need its own `exec "$@"` (that pattern from section 11.5 is for when **you** own the ENTRYPOINT). The script writes into `/usr/share/nginx/html` as UID 101, which is why we `--chown` that folder to 101. With `proxy_pass http://api:3000/` in the config, nginx needs a container named `api` on the same network at start-up, or it refuses to start; remove that block if you do not use it (file 03 shows the Compose setup).

Build and run:

```bash
$ docker build -t sbfe-web:1.0.0 .
$ docker run -d --name web -p 8080:8080 -e API_URL=https://api.example.com sbfe-web:1.0.0
$ curl -s localhost:8080/env-config.js
window.__ENV__ = {
  API_URL: "https://api.example.com",
  ENVIRONMENT: "production"
};
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/some/deep/route
200        # SPA fallback works
```

Final image: tens of MB, versus hundreds of MB if you shipped Node and `node_modules`.

---

## 18. Full example: ASP.NET Core app

A solution with an API project and class libraries, using Central Package Management (`Directory.Packages.props`), like many real .NET repos.

```text
Payments/
  Payments.sln
  Directory.Packages.props
  Directory.Build.props
  NuGet.config
  src/
    Payments.Api/Payments.Api.csproj
    Payments.Data/Payments.Data.csproj
    Payments.Common/Payments.Common.csproj
  tests/
    Payments.Tests/Payments.Tests.csproj
  .dockerignore
  Dockerfile
```

Facts about the official .NET images (from Microsoft's registry `mcr.microsoft.com`):

| Image | Contents | Use |
|---|---|---|
| `dotnet/sdk:10.0` | Full SDK, compilers, CLI | Build stage |
| `dotnet/aspnet:10.0` | ASP.NET Core + .NET runtime | Run web apps |
| `dotnet/runtime:10.0` | .NET runtime only | Run console apps / workers |
| `dotnet/runtime-deps:10.0` | Only native dependencies | Run self-contained or Native AOT apps |
| `...:10.0-alpine` | Alpine variants | Smaller, musl libc |
| `...:10.0-noble-chiseled` | Ubuntu "chiseled": no shell, no package manager, non-root | Smallest, most secure runtime |
| `...-chiseled-extra` | Chiseled plus ICU and tzdata | When you need cultures/time zones |

(Exact default distros and tag names change between .NET versions; check the tag list on the MCR page for your version.)

Since .NET 8, these images:

- listen on port **8080** by default (`ASPNETCORE_HTTP_PORTS=8080`), not 80;
- include a non-root user `app` (UID in `$APP_UID`).

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

############################
# Stage 1: restore + build + publish
############################
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
ARG CONFIGURATION=Release
WORKDIR /src

# 1) Copy only what restore needs, so this layer is cached until dependencies change
COPY Payments.sln Directory.Packages.props Directory.Build.props NuGet.config ./
COPY src/Payments.Api/Payments.Api.csproj           src/Payments.Api/
COPY src/Payments.Data/Payments.Data.csproj         src/Payments.Data/
COPY src/Payments.Common/Payments.Common.csproj     src/Payments.Common/

RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore src/Payments.Api/Payments.Api.csproj -a $TARGETARCH

# 2) Copy the rest of the source and publish
COPY src/ src/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish src/Payments.Api/Payments.Api.csproj \
      -c $CONFIGURATION \
      -a $TARGETARCH \
      --no-restore \
      -o /app/publish \
      /p:UseAppHost=false

############################
# Stage 2: tests (CI: docker build --target test .)
############################
FROM build AS test
COPY tests/ tests/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet test tests/Payments.Tests/Payments.Tests.csproj -c Release

############################
# Stage 3: runtime
############################
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled AS runtime
WORKDIR /app
ENV ASPNETCORE_HTTP_PORTS=8080 \
    DOTNET_RUNNING_IN_CONTAINER=true
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Payments.Api.dll"]
```

Why each choice:

- **`--platform=$BUILDPLATFORM`** runs the SDK stage natively on the build machine (fast), while `-a $TARGETARCH` tells `dotnet` to produce output for the target architecture. This avoids slow emulation when building arm64 images on an amd64 CI runner (section 23).
- **Copy project files first, restore, then copy sources**: NuGet restore is cached until a `.csproj` or `Directory.Packages.props` changes.
- **Cache mount for `~/.nuget/packages`**: even a cache miss reuses downloaded packages.
- **`/p:UseAppHost=false`**: we start with `dotnet App.dll`, so the native launcher is not needed.
- **Chiseled runtime**: no shell, no package manager, already non-root; typically a fraction of the size of the full image and far fewer CVEs.
- **No `HEALTHCHECK`** here, because chiseled images have no `curl`/`wget`. Use the orchestrator's HTTP probe on `/health` (ECS, Kubernetes), or add a small health-check executable.

Common .NET-in-container issues:

- **Globalization**: chiseled and Alpine images may lack ICU (culture data). If your app formats currencies or dates for cultures, use a `-extra` chiseled tag or install `icu-libs` on Alpine, or set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=true` if invariant culture is acceptable. Test this carefully in a fintech app: currency formatting may change.
- **SQL Server driver**: `Microsoft.Data.SqlClient` works on Linux. Encryption defaults to on in newer versions, so local dev containers often need `TrustServerCertificate=True` in the connection string (never in production).
- **Time zones**: use `TimeZoneInfo.FindSystemTimeZoneById` with IANA IDs (`Europe/London`) on Linux, and make sure `tzdata` is present (`-extra` images include it).
- **Data protection keys**: ASP.NET Core stores cookie encryption keys in the file system by default. In containers they vanish on restart, logging users out. Persist them (to a volume, Redis, S3, or a database).

Build and run:

```bash
$ docker build -t payments-api-dotnet:1.0.0 .
$ docker run -d --name api -p 8080:8080 \
    -e ConnectionStrings__Default="Server=sql;Database=Payments;User Id=sa;Password=...;TrustServerCertificate=True" \
    payments-api-dotnet:1.0.0
$ curl -s localhost:8080/health
Healthy
```

Note the double underscore `__`: ASP.NET Core configuration maps `ConnectionStrings__Default` to `ConnectionStrings:Default`, because `:` is not allowed in Linux env var names.

---


## 19. Image size optimisation

### 19.1 Why size matters

- **Speed**: smaller images pull faster, so new containers start faster during deploys and auto-scaling.
- **Cost**: less registry storage and network transfer (ECR charges for storage and cross-region transfer).
- **Security**: every extra package is a possible vulnerability (CVE) and a tool an attacker can use (`curl`, `bash`, `apt`). Fewer packages = fewer scanner findings to triage.

### 19.2 Base image families

| Family | Typical size (runtime) | libc | Shell / package manager | Notes |
|---|---|---|---|---|
| Full Debian/Ubuntu (`node:22`) | Large (hundreds of MB to ~1 GB) | glibc | Yes / apt | Good for build stages |
| `-slim` (`node:22-slim`) | Medium | glibc | Yes / apt | Safe default for runtime when Alpine causes issues |
| `-alpine` | Small | **musl** | Yes (BusyBox `sh`) / apk | Very small; watch for musl differences |
| Distroless (`gcr.io/distroless/...`) | Small | glibc | **No / No** | Only the runtime and its deps |
| Chiseled Ubuntu (.NET) | Smallest glibc option for .NET | glibc | **No / No** | Non-root by default, from Canonical + Microsoft |
| `scratch` | Just your binary | none | No | Static Go/Rust binaries, .NET Native AOT with care |

(Sizes change with every release; compare with `docker images` yourself.)

### 19.3 Alpine and musl: the trade-off

Alpine uses **musl libc** instead of the more common **glibc**. Most apps work fine, but:

- Some native Node modules ship prebuilt binaries only for glibc and must compile from source on Alpine (needs `python3 make g++` in the build stage).
- DNS resolution behaviour differs slightly (historically issues with `search` domains and TCP fallback in some environments).
- Performance of some workloads (memory allocator) can differ.
- Some vendor binaries (e.g. certain ODBC drivers) support only glibc distros. For example, the Cloudera Impala ODBC driver and Microsoft's ODBC driver for SQL Server have specific supported distros; check before choosing Alpine.

If you hit strange native crashes on Alpine, try `-slim` first.

### 19.4 Distroless and chiseled: the security win

"Distroless" means: no Linux distribution tools at all. No shell, no `ls`, no package manager. Only the runtime and certificates.

Benefits: tiny attack surface; if an attacker gets code execution, there is no shell to drop into; scanners report far fewer CVEs.

Cost: harder to debug (`docker exec ... sh` fails). Use:

```bash
# Docker Desktop / newer Docker: attach a toolbox to any container, even without a shell
$ docker debug api

# Generic: run a debug container sharing the target's PID and network namespaces
$ docker run --rm -it --pid=container:api --network=container:api nicolaka/netshoot
```

And in Kubernetes, `kubectl debug` with ephemeral containers.

### 19.5 Techniques checklist

1. **Multi-stage builds**: never ship SDKs, compilers, or dev dependencies.
2. **Smaller base**: slim, alpine, distroless, chiseled.
3. **Production dependencies only**: `npm ci --omit=dev`; `dotnet publish` output only.
4. **Clean up in the same `RUN`**: `rm -rf /var/lib/apt/lists/*`, `apk add --no-cache`, `npm cache clean --force` (or use cache mounts so caches never land in layers).
5. **`.dockerignore`**: keep `.git`, `node_modules`, `bin/obj`, test data out.
6. **Avoid `RUN chown -R` / `chmod -R` on big folders** after copying: it duplicates them. Use `COPY --chown/--chmod`.
7. **.NET extras** (measure before adopting): trimming (`PublishTrimmed`) for self-contained apps, **Native AOT** (`PublishAot`) for very small, fast-starting apps on `runtime-deps` (not all libraries support AOT; EF Core and reflection-heavy code need care).
8. **Analyse**: `docker history <image>`, `dive <image>`, `docker scout` or Trivy reports.

Example before/after for a typical ASP.NET Core API (illustrative, your numbers will differ):

```text
mcr.microsoft.com/dotnet/sdk based single-stage image      ~ 900 MB+
aspnet:10.0 multi-stage                                    ~ 230 MB
aspnet:10.0-noble-chiseled multi-stage                     ~ 120 MB
self-contained + trimmed on runtime-deps chiseled          smaller still
Native AOT on runtime-deps chiseled                        tens of MB
```

---

## 20. Tags, digests and a versioning strategy

### 20.1 Recap

- **Tag**: mutable label (`payments-api:1.4.2`). Like a Git branch.
- **Digest**: immutable content hash (`payments-api@sha256:7d3e...`). Like a Git commit SHA.

```bash
$ docker buildx imagetools inspect myuser/payments-api:1.4.2
Name:      docker.io/myuser/payments-api:1.4.2
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:7d3e1f...
Manifests:
  Name:      docker.io/myuser/payments-api:1.4.2@sha256:aa11...
  Platform:  linux/amd64
  Name:      docker.io/myuser/payments-api:1.4.2@sha256:bb22...
  Platform:  linux/arm64
```

### 20.2 A strategy that works

Give each image **several tags** at build time:

| Tag | Example | Mutable? | Purpose |
|---|---|---|---|
| Full semantic version | `1.4.2` | Should be immutable | Releases; what you deploy |
| Git commit SHA | `sha-3f43cd9` | Immutable | Trace image to exact code; every CI build |
| Build number | `build-20261209.3` | Immutable | Link to the CI run |
| Minor / major | `1.4`, `1` | Moves | Consumers who want patches automatically |
| Branch / environment | `develop`, `main` | Moves | Dev environments that track a branch |
| `latest` | `latest` | Moves | Convenience only; **never** for production deploys |

Semantic versioning (**SemVer**): `MAJOR.MINOR.PATCH`. Bump MAJOR for breaking changes, MINOR for new features, PATCH for fixes.

Rules:

- **Build once, promote the same image.** Do not rebuild for staging and production; deploy the same digest that passed tests. Configuration differs by environment variables, not by image.
- **Deploy by immutable reference**: version tag with **tag immutability** turned on in the registry (ECR and ACR support this), or by digest. Then "what is running" is always answerable, and rollback means "deploy the previous tag".
- Record the Git SHA in a label (`org.opencontainers.image.revision`).

CI example tagging (Docker metadata pattern):

```bash
VERSION=1.4.2
SHA=$(git rev-parse --short HEAD)
IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/fintech/payments-api

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --label org.opencontainers.image.revision=$SHA \
  -t $IMAGE:$VERSION \
  -t $IMAGE:sha-$SHA \
  -t $IMAGE:1.4 \
  --push .
```

### 20.3 Pinning base images

```dockerfile
FROM node:22.12.0-alpine3.21@sha256:2f3a...e91c
```

Pinning by digest makes builds reproducible, but you stop getting security patches automatically. Pair it with **Renovate** or **Dependabot**, which open pull requests when a new digest is published. That gives you both: reproducibility and timely patches, with review.

---

## 21. BuildKit

### 21.1 What it is

**BuildKit** is Docker's modern build engine. It has been the default since Docker Engine 23.0 (and in Docker Desktop for longer). Old guides may mention `DOCKER_BUILDKIT=1`; you rarely need that now.

What it gives you over the old builder:

- **Parallel** building of independent stages, and skipping unused stages.
- Better **caching**, including **remote cache** import/export.
- **Cache mounts** (`RUN --mount=type=cache`).
- **Secret mounts** and **SSH forwarding** that never land in layers.
- **Multi-platform** builds through `buildx`.
- **Heredocs**, `COPY --link`, `COPY --chmod`, `ADD --checksum`, build checks (`docker build --check` lints your Dockerfile against best practices).
- Output to other places (`--output type=local,dest=out` to export files, `type=oci` tarballs).

### 21.2 Cache mounts

A **cache mount** is a folder that persists **between builds** on the builder, but is **not** part of the image. Perfect for package-manager caches:

```dockerfile
# npm
RUN --mount=type=cache,target=/root/.npm npm ci

# NuGet
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages dotnet restore

# apt (needs keeping the apt cache; see Docker docs pattern)
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends gcc
```

Result: when `package-lock.json` changes, `npm ci` reruns but only downloads what is new.

Note: cache mounts live on the builder. On ephemeral CI runners they start empty unless you persist the builder or use a cache backend.

### 21.3 Remote cache for CI

```bash
docker buildx build \
  --cache-from type=registry,ref=$IMAGE:buildcache \
  --cache-to   type=registry,ref=$IMAGE:buildcache,mode=max \
  -t $IMAGE:$VERSION --push .
```

- `mode=max` caches layers of **all** stages (not only the final one), so restore/build stages also hit the cache.
- Other backends: `type=gha` (GitHub Actions cache), `type=s3`, `type=azblob`, `type=local`.

### 21.4 Bind mounts at build time

`RUN --mount=type=bind,source=.,target=/src` makes files available to one step without copying them into a layer. Useful for big inputs you only need once.

---

## 22. Build secrets

### 22.1 The problem

Builds sometimes need secrets: a token for a private npm registry, a NuGet feed password (Azure Artifacts), a private Git repo key. Wrong ways leak them:

```dockerfile
# WRONG 1: secret stays in the image layer even if deleted later
COPY .npmrc /root/.npmrc
RUN npm ci && rm /root/.npmrc

# WRONG 2: build args are visible in image history/metadata
ARG NPM_TOKEN
RUN echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > ~/.npmrc && npm ci
```

```bash
$ docker history --no-trunc myimage | grep NPM_TOKEN      # the token can show up here
```

### 22.2 The right way: secret mounts

BuildKit mounts the secret as a file (in memory, as tmpfs) **only during that one `RUN`**. It is never written to a layer, never in history.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

```bash
$ docker build --secret id=npmrc,src=$HOME/.npmrc -t web:1.0.0 .
# or from an environment variable:
$ docker build --secret id=npm_token,env=NPM_TOKEN -t web:1.0.0 .
```

Reading a secret into an environment variable for one command:

```dockerfile
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN \
    npm config set //registry.npmjs.org/:_authToken=$NPM_TOKEN && npm ci && npm config delete //registry.npmjs.org/:_authToken
```

(The `env=` target on secret mounts requires a recent Dockerfile syntax; the file target works everywhere.)

.NET with a private feed (Azure Artifacts):

```dockerfile
RUN --mount=type=secret,id=nugetconfig,target=/root/.nuget/NuGet/NuGet.Config \
    --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore src/Payments.Api/Payments.Api.csproj
```

```bash
$ docker build --secret id=nugetconfig,src=./nuget.ci.config -t api:1.0.0 .
```

### 22.3 SSH forwarding

To clone private Git repos during a build without copying a key:

```dockerfile
RUN --mount=type=ssh git clone git@github.com:myorg/private-lib.git /src/lib
```

```bash
$ docker build --ssh default -t app .
```

It uses your running SSH agent. The key never enters the image.

### 22.4 Runtime secrets are a different topic

Build secrets are for **building**. Secrets the app needs **while running** (DB passwords, API keys) must be injected at run time: environment variables from a secret store, mounted secret files (Docker/Compose secrets, Kubernetes secrets), or fetched by the app from AWS Secrets Manager / Azure Key Vault. File 04 covers this.

---

## 23. buildx and multi-architecture images

### 23.1 Why multi-arch

CPUs come in two main families today:

- **amd64** (x86-64): Intel and AMD, most CI runners, most EC2 instances.
- **arm64** (aarch64): Apple Silicon Macs, AWS **Graviton** instances (often noticeably cheaper per performance), Azure Cobalt, Raspberry Pi.

A binary built for one does not run on the other. If you build on an M-series Mac and deploy to an amd64 server:

```text
exec /usr/local/bin/docker-entrypoint.sh: exec format error
```

A **multi-architecture image** is one tag that points to an **image index** listing a variant per platform. Each machine pulls the variant that matches its CPU automatically.

### 23.2 buildx

`docker buildx` is the CLI plugin for BuildKit's advanced features. `docker build` today is actually `buildx build` under the hood with the default builder. For multi-platform output you need a builder that supports it: either the Docker Desktop builder with the **containerd image store** enabled, or a `docker-container` builder:

```bash
$ docker buildx create --name multi --driver docker-container --use
$ docker buildx inspect --bootstrap
Name:          multi
Driver:        docker-container
Platforms:     linux/amd64, linux/arm64, linux/arm/v7, ...
```

### 23.3 Building

```bash
$ docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t myuser/payments-api:1.4.2 \
    --push .
```

- `--push` sends the image index and all variants to the registry. (Classic local image stores can only hold one platform per tag, so multi-platform results normally go straight to a registry, or to the containerd image store.)
- `--load` loads a single-platform result into local `docker images`.

### 23.4 Three ways to build for another architecture

```text
1) EMULATION (QEMU)              2) CROSS-COMPILATION                 3) NATIVE NODES
Builder runs arm64 steps in      Build stage runs natively on the     A builder with an amd64 node
a CPU emulator.                  build machine but produces output    and an arm64 node; each builds
Easy, works for anything,        for the target arch.                 its own platform.
but SLOW (npm ci, dotnet         Fast. Needs language support:        Fast and simple, needs
build can take many times        .NET (-a $TARGETARCH), Go, Rust.     machines of both types
longer).                                                              (or cloud builders).
```

Emulation setup on Linux CI (Docker Desktop includes it already):

```bash
$ docker run --privileged --rm tonistiigi/binfmt --install all
```

Cross-compilation pattern (as used in the .NET example in section 18):

```dockerfile
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
RUN dotnet publish -a $TARGETARCH -o /app/publish
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled
COPY --from=build /app/publish /app
```

The SDK stage runs on the native CPU; only the small final stage uses the target platform's base image, and it has no `RUN` steps that need emulation.

For Node.js: plain JavaScript is architecture-independent, so `FROM --platform=$BUILDPLATFORM` for a stage that only runs `tsc` or `vite build` is fine. But `npm ci` with **native modules** must run on the target platform (or use prebuilt binaries for it), so keep the production `deps` stage on the target platform.

### 23.5 Checking an image's platforms

```bash
$ docker buildx imagetools inspect node:22-alpine | grep Platform
  Platform:  linux/amd64
  Platform:  linux/arm64/v8
  ...
$ docker image inspect -f '{{.Os}}/{{.Architecture}}' payments-api:1.4.2
linux/arm64
```

---

## 24. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| No `.dockerignore` | Huge context, slow builds, `.env`/`.git` leaked into image | Add one; check "transferring context" size |
| `COPY . .` before installing dependencies | Every code change reinstalls packages | Copy manifest files first |
| `apt-get update` in its own `RUN` | Stale cache, 404 on install | `update && install` in one `RUN` |
| Cleaning up in a separate `RUN` | Image does not shrink | Clean in the same `RUN`, or multi-stage |
| Secrets via `COPY`, `ENV`, or `ARG` | Anyone with the image can read them | BuildKit secret mounts; runtime secret stores |
| Shell-form `CMD` / `ENTRYPOINT`, or `npm start` | App misses SIGTERM, slow and unclean stops | Exec form, `tini`/`--init`, `exec` in scripts |
| Running as root | Bigger blast radius if compromised | `USER` with a numeric UID |
| `RUN chown -R` after `COPY` | Duplicated files, double size | `COPY --chown` |
| Using `latest` tags for base and app | Non-reproducible builds; unknown version in prod | Pin versions (and digests with Renovate) |
| Building per environment (`--build-arg ENV=prod`) | Untested artefact reaches prod | Build once, configure at run time |
| React env vars baked at build | One image per environment | Runtime `env-config.js` |
| Copying host `node_modules` or `bin/obj` | `invalid ELF header`, odd restore errors | Ignore them; install/build inside the image |
| Windows CRLF in shell scripts | `no such file or directory` on a script that exists | LF line endings, `.gitattributes` |
| Building on Apple Silicon, deploying to amd64 | `exec format error` | `buildx --platform linux/amd64,linux/arm64` |
| `HEALTHCHECK` with `curl` on Alpine/chiseled | Check always fails: unhealthy | Use `wget`, a script in your runtime, or orchestrator probes |

---

## 25. Key takeaways

- A Dockerfile is a versioned recipe. Each `RUN`/`COPY`/`ADD` creates a layer; the rest is metadata.
- The **build context** is what the builder can see. Use `.dockerignore` for speed and to avoid leaking secrets.
- **COPY** over ADD. **ARG** is build-time only; **ENV** persists into containers. Neither is safe for secrets.
- **EXPOSE** documents; `-p` publishes. **USER** with a numeric non-root UID.
- **Exec form** for `CMD`/`ENTRYPOINT` so signals reach your app. ENTRYPOINT = fixed program, CMD = default (overridable) arguments. Entrypoint scripts end with `exec "$@"`.
- **HEALTHCHECK** marks containers healthy/unhealthy; Docker alone does not restart unhealthy containers; Kubernetes ignores it.
- **Order for caching**: rarely changing steps first; copy dependency manifests, install, then copy source.
- **Multi-stage builds** keep SDKs, dev dependencies, and sources out of the final image.
- Smaller bases (slim, alpine, distroless, **chiseled .NET**) mean faster pulls and fewer CVEs; know the musl and no-shell trade-offs.
- Tag with version + Git SHA; deploy immutable tags or digests; **build once, promote everywhere**.
- **BuildKit**: cache mounts, remote cache, secret mounts, SSH forwarding, heredocs. **buildx** builds multi-arch images; prefer cross-compilation (`$BUILDPLATFORM` + `$TARGETARCH`) over emulation.

---

## 26. Interview questions

**1. What is the difference between COPY and ADD?**
Both copy files from the build context into the image. ADD can also auto-extract local tar archives and download URLs (and Git repos in newer syntax). COPY is preferred because it is explicit; use ADD only for tar extraction or checksum-verified downloads.

**2. CMD vs ENTRYPOINT?**
ENTRYPOINT sets the executable that always runs; arguments to `docker run` are appended to it, and it is replaced only with `--entrypoint`. CMD sets defaults that are replaced by any arguments to `docker run`. Together, ENTRYPOINT is the program and CMD its default arguments. Use exec form for both.

**3. Shell form vs exec form, and why does it matter?**
Shell form runs `/bin/sh -c "..."`, so the shell is PID 1, variables are expanded, but signals like SIGTERM usually do not reach the app, causing slow, ungraceful stops. Exec form (JSON array) runs the program directly as PID 1 and receives signals, but does no variable expansion.

**4. ARG vs ENV?**
ARG exists only during the build (set with `--build-arg`, can be used in FROM if declared before it). ENV exists during the build and in running containers, and can be overridden with `docker run -e`. Neither is safe for secrets: both can be seen in image history or metadata.

**5. Does EXPOSE publish a port?**
No. It only documents the port the app listens on and is used by `-P`. You publish with `-p host:container`. Containers on the same network can reach each other's ports regardless of EXPOSE.

**6. What is a multi-stage build and why use it?**
A Dockerfile with several FROM stages. You compile in a stage with the SDK and dev dependencies, then copy only the output into a minimal runtime stage. The final image is smaller, has fewer vulnerabilities, and contains no source code or build tools. Stages can also be targeted (`--target test`) for CI.

**7. How does Docker layer caching work, and how do you optimise for it?**
Each instruction's result is cached, keyed on the instruction text, parent layer, and for COPY/ADD the file contents. The first miss invalidates all later steps. Put rarely changing steps first: copy package.json/lock or .csproj files, restore, then copy the source. Use cache mounts and remote cache in CI.

**8. Why combine `apt-get update` and `apt-get install` in one RUN?**
If `update` is cached in its own layer, a later change to the install line reuses a stale package index, which can install old versions or fail with 404s. Combining them (and cleaning `/var/lib/apt/lists`) keeps the index fresh and the layer small.

**9. You delete a large file in a later RUN. Why is the image still big?**
Layers are immutable. The file still exists in the earlier layer; the later layer just adds a whiteout marker. Download, use, and delete in the same RUN, or use a multi-stage build.

**10. What is .dockerignore for?**
It excludes files from the build context sent to the builder. That speeds up builds, improves cache hits, and prevents leaking secrets (.env), Git history, and host-specific folders (node_modules, bin/obj) into the image.

**11. How do you pass a secret to a build safely?**
Use BuildKit secret mounts: `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci` with `docker build --secret id=npmrc,src=...`. The secret is available only during that step and never stored in a layer or history. For Git, use `--mount=type=ssh`.

**12. How do you run a container as non-root?**
Create or use an existing unprivileged user and set `USER` with a numeric UID (`USER node`, `USER $APP_UID` for .NET, `USER 10001`). Copy files with `--chown`, avoid ports below 1024, and write only to volumes or /tmp.

**13. Alpine vs slim vs distroless?**
Alpine is tiny but uses musl libc, which can break native modules or vendor binaries. Slim is a trimmed Debian with glibc, more compatible. Distroless (and .NET chiseled) has no shell or package manager: smallest attack surface, fewer CVEs, but harder to debug.

**14. What are chiseled .NET images?**
Ubuntu-based images from Microsoft and Canonical that contain only the files needed to run .NET: no shell, no package manager, non-root by default. Much smaller and with fewer vulnerabilities than full images. `-extra` variants include ICU and tzdata for globalization and time zones.

**15. Tag vs digest - which do you deploy?**
Tags are mutable pointers; digests are immutable content hashes. Deploy an immutable reference: a version tag with registry tag immutability, or a digest. Keep human-readable tags (version, git SHA) for traceability.

**16. Why should you not use the `latest` tag?**
It is just the default tag name, not "newest". It moves, so you cannot know or reproduce what runs, caching can serve a stale copy, and rollback is impossible. Use explicit versions.

**17. What is BuildKit and what does it add?**
Docker's default build engine since Engine 23. It adds parallel stages, smarter and remote caching, cache/secret/SSH mounts, multi-platform builds via buildx, heredocs, and build checks.

**18. How do you build images for both amd64 and arm64?**
Use `docker buildx build --platform linux/amd64,linux/arm64 --push`. This creates an image index with one variant per platform. For speed, cross-compile with `FROM --platform=$BUILDPLATFORM` and `$TARGETARCH` (e.g. `dotnet publish -a $TARGETARCH`) instead of QEMU emulation, or use native builders.

**19. You built on a Mac M-series and the server says `exec format error`. Why?**
The image was built for arm64 and the server is amd64. Rebuild for the right platform (`--platform linux/amd64`) or publish a multi-arch image.

**20. How would you make the same React image work in dev, staging and prod?**
Vite/CRA bake env vars at build time, so load configuration at run time: an entrypoint script writes `env-config.js` from container env vars, `index.html` loads it, and code reads `window.__ENV__`. Build once, configure per environment. Only public values belong there.

**21. Why does the ASP.NET Core container listen on 8080?**
Since .NET 8, official images default `ASPNETCORE_HTTP_PORTS=8080` and ship a non-root `app` user. Non-root processes cannot bind ports below 1024 without extra capabilities, so 8080 lets the app run without root.

**22. What does HEALTHCHECK do, and who uses it?**
It runs a command periodically inside the container and sets health to healthy/unhealthy. Compose uses it for `depends_on` conditions, Swarm replaces unhealthy tasks, ECS can use container health checks. Docker alone does not restart unhealthy containers, and Kubernetes ignores it in favour of its own probes.

