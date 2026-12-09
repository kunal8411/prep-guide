# 06 - Docker Hands-on Projects

> Part 6 of the Docker study guide. Reading is not enough: build these projects yourself, type every command, break things, fix them. Each project has the full files, the commands, "what you should see" checkpoints, and fixes for the errors you are most likely to hit.

## What you will learn

- **Project A**: containerise a Node.js + Express + TypeScript API with Postgres, using a multi-stage Dockerfile, a non-root user, graceful shutdown, healthchecks, and Docker Compose.
- **Project B**: containerise a React (Vite + TypeScript) app served by nginx, with SPA routing, caching headers, runtime configuration, and an API proxy to Project A.
- **Project C**: containerise an ASP.NET Core minimal API with SQL Server in Compose, using a chiseled runtime image, health checks, and EF Core with retries.
- **Project D**: push your images to **Docker Hub** and **Amazon ECR** with a proper tagging scheme, including multi-architecture images and lifecycle policies.
- **Project E**: turn all of this into **resume bullet points** and **interview stories**.

## Table of contents

0. [Before you start: setup and checks](#0-before-you-start-setup-and-checks)
1. [Project A - Node.js API + Postgres](#1-project-a---nodejs-api--postgres)
2. [Project B - React app served by nginx](#2-project-b---react-app-served-by-nginx)
3. [Project C - ASP.NET Core + SQL Server](#3-project-c---aspnet-core--sql-server)
4. [Project D - Push images to Docker Hub and Amazon ECR](#4-project-d---push-images-to-docker-hub-and-amazon-ecr)
5. [Project E - Resume and interview checklist](#5-project-e---resume-and-interview-checklist)
6. [Stretch goals](#6-stretch-goals)
7. [Key takeaways](#7-key-takeaways)
8. [Interview questions about your projects](#8-interview-questions-about-your-projects)

---

## 0. Before you start: setup and checks

### 0.1 Install

- **Windows**: install **Docker Desktop** with the **WSL2** backend. Install an Ubuntu distribution from the Microsoft Store (`wsl --install -d Ubuntu`). Work **inside WSL2** (open "Ubuntu", then `cd ~`) for the best performance. VS Code with the "WSL" and "Docker" (Container Tools) extensions is recommended.
- **macOS**: Docker Desktop (or OrbStack/Colima).
- **Linux**: Docker Engine from Docker's official repository, plus the `docker-compose-plugin` and `docker-buildx-plugin` packages.

Also install: **Git**, **Node.js 22 LTS** (optional, only to generate lock files locally), **.NET SDK 10** (for Project C; you can also generate the project inside a container), and the **AWS CLI v2** (for Project D).

### 0.2 Check everything works

```bash
$ docker version --format 'Client {{.Client.Version}} / Server {{.Server.Version}}'
Client 28.x.x / Server 28.x.x            # any recent version is fine

$ docker compose version
Docker Compose version v2.x.x

$ docker buildx version
github.com/docker/buildx v0.x.x ...

$ docker run --rm hello-world
Hello from Docker!
```

**If you see**: `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?`
**Fix**: start Docker Desktop (Windows/Mac), or `sudo systemctl start docker` (Linux). On Linux, also add yourself to the `docker` group (`sudo usermod -aG docker $USER`, then log out and in) or prefix commands with `sudo`.

**If you see** (Windows): `docker: command not found` inside Ubuntu.
**Fix**: Docker Desktop > Settings > Resources > WSL integration > enable your Ubuntu distro.

### 0.3 Workspace

```bash
$ mkdir -p ~/docker-projects && cd ~/docker-projects
```

All projects live here:

```text
~/docker-projects/
  ledger-api/        Project A (Node + Postgres)
  ledger-web/        Project B (React + nginx)
  ledger-dotnet/     Project C (ASP.NET Core + SQL Server)
```

The theme: a tiny **ledger** (accounts and transactions), the kind of thing a fintech app does.

Line endings (Windows users): before creating files, run `git config --global core.autocrlf input` so shell scripts keep LF endings. In VS Code, check the bottom-right corner says **LF** for `.sh` files.

---

## 1. Project A - Node.js API + Postgres

### 1.1 Goal

A TypeScript Express API with two endpoints (`GET /accounts`, `POST /accounts`) plus `/health`, backed by Postgres, running in Compose with:

- multi-stage Dockerfile (deps, build, runtime), small Alpine runtime, non-root user, tini, healthcheck;
- Postgres with a named volume and an init script;
- `depends_on` with health conditions;
- graceful shutdown.

```text
   curl / browser
        |  http://localhost:3000
        v
 +----------------+     ledger_backend network     +------------------+
 |  api (Node 22) | -----------------------------> | postgres:17      |
 |  :3000         |       postgres:5432            | volume: pgdata   |
 +----------------+                                +------------------+
```

### 1.2 Create the files

```bash
$ mkdir -p ~/docker-projects/ledger-api/src ~/docker-projects/ledger-api/db/init
$ cd ~/docker-projects/ledger-api
```

**`package.json`**

```json
{
  "name": "ledger-api",
  "version": "1.0.0",
  "private": true,
  "type": "commonjs",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start": "node dist/server.js",
    "dev": "tsx watch src/server.ts"
  },
  "dependencies": {
    "express": "^5.1.0",
    "pg": "^8.13.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "@types/node": "^22.10.0",
    "@types/pg": "^8.11.0",
    "tsx": "^4.19.0",
    "typescript": "^5.7.0"
  }
}
```

(Newer versions may exist when you read this; `npm install` will pick compatible ones within these ranges.)

**`tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

**`src/server.ts`**

```typescript
import express, { Request, Response } from 'express';
import { Pool } from 'pg';

const port = Number(process.env.PORT ?? 3000);
const pool = new Pool({
  host: process.env.DB_HOST ?? 'localhost',
  port: Number(process.env.DB_PORT ?? 5432),
  user: process.env.DB_USER ?? 'ledger',
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME ?? 'ledger',
  max: 10
});

const app = express();
app.use(express.json());

let shuttingDown = false;

// Liveness/readiness in one simple endpoint for this project
app.get('/health', async (_req: Request, res: Response) => {
  if (shuttingDown) {
    res.status(503).json({ status: 'shutting-down' });
    return;
  }
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ok' });
  } catch {
    res.status(503).json({ status: 'db-unavailable' });
  }
});

app.get('/accounts', async (_req: Request, res: Response) => {
  const { rows } = await pool.query('SELECT id, name, balance FROM accounts ORDER BY id');
  res.json(rows);
});

app.post('/accounts', async (req: Request, res: Response) => {
  const { name, balance } = req.body ?? {};
  if (typeof name !== 'string' || name.trim() === '') {
    res.status(400).json({ error: 'name is required' });
    return;
  }
  const { rows } = await pool.query(
    'INSERT INTO accounts (name, balance) VALUES ($1, $2) RETURNING id, name, balance',
    [name.trim(), Number(balance ?? 0)]
  );
  res.status(201).json(rows[0]);
});

// Listen on 0.0.0.0 so traffic forwarded into the container reaches us
const server = app.listen(port, '0.0.0.0', () => {
  console.log(JSON.stringify({ level: 'info', msg: 'listening', port }));
});

function shutdown(signal: string) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(JSON.stringify({ level: 'info', msg: 'shutdown started', signal }));

  const force = setTimeout(() => process.exit(1), 20_000);
  force.unref();

  server.close(async () => {
    await pool.end();
    console.log(JSON.stringify({ level: 'info', msg: 'shutdown complete' }));
    process.exit(0);
  });
  server.closeIdleConnections();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

**`db/init/01-schema.sql`** (runs automatically the first time Postgres starts with an empty volume)

```sql
CREATE TABLE IF NOT EXISTS accounts (
  id       SERIAL PRIMARY KEY,
  name     TEXT NOT NULL,
  balance  NUMERIC(18, 2) NOT NULL DEFAULT 0
);

INSERT INTO accounts (name, balance) VALUES
  ('Operating account', 15000.00),
  ('Reserve account', 50000.00);
```

**`.dockerignore`**

```gitignore
node_modules
dist
npm-debug.log*
.git
.gitignore
.env
.env.*
!.env.example
Dockerfile
compose*.yaml
docker-compose*.yml
README.md
```

**`.env.example`** (copy to `.env`; never commit `.env`)

```text
DB_PASSWORD=change-me-local-only
API_PORT=3000
```

**`.gitignore`**

```gitignore
node_modules
dist
.env
```

### 1.3 Generate the lock file

`npm ci` in the Dockerfile requires `package-lock.json`. Create it once.

With Node installed locally:

```bash
$ npm install
added 120 packages, and audited 121 packages in 6s
```

Without Node installed (use a throwaway container; good practice in itself):

```bash
$ docker run --rm -v "$PWD":/app -w /app node:22-alpine npm install --package-lock-only
```

**What you should see**: a `package-lock.json` file in the folder.

### 1.4 The Dockerfile

**`Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1

ARG NODE_VERSION=22

# ---------- deps: production dependencies only ----------
FROM node:${NODE_VERSION}-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# ---------- build: compile TypeScript ----------
FROM node:${NODE_VERSION}-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# ---------- dev: used by compose watch / local development ----------
FROM build AS dev
ENV NODE_ENV=development
CMD ["npm", "run", "dev"]

# ---------- runtime: small, non-root ----------
FROM node:${NODE_VERSION}-alpine AS runtime
ENV NODE_ENV=production \
    PORT=3000
WORKDIR /app
RUN apk add --no-cache tini

COPY --from=deps  --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "dist/server.js"]
```

Note the stage order: `runtime` is **last**, so a plain `docker build` (no `--target`) produces the production image.

### 1.5 Build and inspect the image alone

```bash
$ docker build -t ledger-api:1.0.0 .
[+] Building 25.3s (17/17) FINISHED
 ...
 => exporting to image
 => => naming to docker.io/library/ledger-api:1.0.0

$ docker images ledger-api
REPOSITORY   TAG     IMAGE ID       CREATED          SIZE
ledger-api   1.0.0   3c4d5e6f7a8b   10 seconds ago   ~165MB       # your number will differ

$ docker image inspect -f 'User={{.Config.User}} Cmd={{.Config.Cmd}} Entrypoint={{.Config.Entrypoint}}' ledger-api:1.0.0
User=node Cmd=[node dist/server.js] Entrypoint=[/sbin/tini --]
```

**Checkpoint**: the user is `node` (not empty = not root), the entrypoint is tini.

Now change one line in `src/server.ts` (for example the log message) and rebuild:

```bash
$ docker build -t ledger-api:1.0.1 .
 => CACHED [deps 3/3] RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
 => CACHED [build 4/7] RUN --mount=type=cache,target=/root/.npm npm ci
 => [build 6/7] COPY src ./src
 => [build 7/7] RUN npm run build
```

**Checkpoint**: the `npm ci` steps say `CACHED`. That is layer ordering working for you.

### 1.6 The Compose file

**`compose.yaml`**

```yaml
name: ledger

services:
  api:
    build:
      context: .
      target: runtime
    image: ledger-api:local
    environment:
      DB_HOST: postgres
      DB_PORT: "5432"
      DB_USER: ledger
      DB_NAME: ledger
      DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
    ports:
      - "${API_PORT:-3000}:3000"
    networks: [backend]
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
    environment_file_note: &note "see README"   # (remove this line - see the error section below)
    develop:
      watch:
        - action: rebuild
          path: ./src
        - action: rebuild
          path: ./package-lock.json

  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ledger
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      POSTGRES_DB: ledger
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d:ro
    ports:
      - "127.0.0.1:5432:5432"
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ledger -d ledger"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    restart: unless-stopped

networks:
  backend: {}

volumes:
  pgdata: {}
```

Note: there is a deliberate mistake in that file (the `environment_file_note` line). Leave it in for the first run so you see how Compose reports invalid keys, then delete it. Learning to read Compose errors is part of the exercise.

### 1.7 Run it

```bash
$ cp .env.example .env
$ docker compose up -d --build
validating /home/you/docker-projects/ledger-api/compose.yaml: services.api additional properties 'environment_file_note' not allowed
```

**Checkpoint**: Compose validates the file before doing anything. Delete the `environment_file_note` line and run again:

```bash
$ docker compose up -d --build --wait
[+] Building ...
[+] Running 4/4
 ✔ Network ledger_backend      Created
 ✔ Volume "ledger_pgdata"      Created
 ✔ Container ledger-postgres-1 Healthy
 ✔ Container ledger-api-1      Healthy
```

**What you should see**:

```bash
$ docker compose ps
NAME                IMAGE                COMMAND                  SERVICE    STATUS                    PORTS
ledger-api-1        ledger-api:local     "/sbin/tini -- node …"   api        Up 20 seconds (healthy)   0.0.0.0:3000->3000/tcp
ledger-postgres-1   postgres:17-alpine   "docker-entrypoint.s…"   postgres   Up 26 seconds (healthy)   127.0.0.1:5432->5432/tcp

$ curl -s localhost:3000/health
{"status":"ok"}

$ curl -s localhost:3000/accounts
[{"id":1,"name":"Operating account","balance":"15000.00"},{"id":2,"name":"Reserve account","balance":"50000.00"}]

$ curl -s -X POST localhost:3000/accounts -H "Content-Type: application/json" -d '{"name":"Payroll","balance":2500}'
{"id":3,"name":"Payroll","balance":"2500.00"}
```

(Postgres returns `NUMERIC` as a string in node-postgres to avoid floating-point rounding, which is what you want for money.)

### 1.8 Experiments (do them, they teach the most)

**Persistence:**

```bash
$ docker compose down            # containers and network removed, volume kept
$ docker compose up -d --wait
$ curl -s localhost:3000/accounts | grep Payroll       # still there
$ docker compose down -v         # volume removed too
$ docker compose up -d --wait
$ curl -s localhost:3000/accounts | grep Payroll       # gone: fresh database from init script
```

**Graceful shutdown:**

```bash
$ time docker compose stop api
[+] Stopping 1/1
 ✔ Container ledger-api-1  Stopped
real    0m0.6s                                 # fast: SIGTERM handled
$ docker compose logs api | tail -3
{"level":"info","msg":"shutdown started","signal":"SIGTERM"}
{"level":"info","msg":"shutdown complete"}
```

Now break it on purpose: in the Dockerfile change the last two lines to shell form `CMD node dist/server.js` and remove the `ENTRYPOINT`, rebuild, and stop again. It takes about **10 seconds** and the "shutdown started" log never appears. Put it back.

**Security settings:**

```bash
$ docker compose exec api sh -c 'id; touch /app/hack.txt'
uid=1000(node) gid=1000(node) groups=1000(node)
touch: /app/hack.txt: Read-only file system
$ docker compose exec api sh -c 'touch /tmp/ok.txt && echo tmp-writable'
tmp-writable
```

**Network isolation and DNS:**

```bash
$ docker run --rm --network ledger_backend alpine sh -c 'nslookup postgres; nc -zv postgres 5432'
Name:   postgres
Address: 172.19.0.2
postgres (172.19.0.2:5432) open
```

**Memory limit:**

```bash
$ docker stats --no-stream ledger-api-1
NAME           CPU %   MEM USAGE / LIMIT   MEM %
ledger-api-1   0.01%   28MiB / 256MiB      10.9%
```

### 1.9 Development loop with watch

```bash
$ docker compose watch
Watch enabled
# edit src/server.ts and save:
Rebuilding service(s) ["api"] after changes were detected...
```

(For faster feedback you could switch the api service to `target: dev` with a `sync` rule for `./src`, as in file 03, section 21.)

### 1.10 Errors you will likely hit

| Error | Cause | Fix |
|---|---|---|
| `npm ci can only install packages when your package.json and package-lock.json are in sync` | Lock file missing or stale | Run `npm install` (or the container command in 1.3) and rebuild |
| `required variable DB_PASSWORD is missing a value: Set DB_PASSWORD in .env` | No `.env` file | `cp .env.example .env` |
| `ECONNREFUSED 127.0.0.1:5432` in api logs | `DB_HOST` not set, so the code defaults to localhost | Set `DB_HOST: postgres` |
| `password authentication failed for user "ledger"` | You changed `DB_PASSWORD` after the volume was created (Postgres only reads it on first init) | `docker compose down -v` then up again (wipes local data) |
| `relation "accounts" does not exist` | Init script did not run because the volume already existed, or the file is not `.sql`/`.sh` | `down -v`; check the mount path `./db/init` |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Something else uses port 3000 | Set `API_PORT=3001` in `.env` |
| api `unhealthy` | `/health` failing: check `docker inspect -f '{{json .State.Health}}' ledger-api-1` | Read the Output field; usually DB connection |
| `exec /sbin/tini: no such file or directory` | tini not installed in the runtime stage | Keep `RUN apk add --no-cache tini` |
| `EROFS: read-only file system` | App writes outside `/tmp` | Write to `/tmp` or a volume |

---


## 2. Project B - React app served by nginx

### 2.1 Goal

A React + TypeScript app (Vite) that lists the accounts from Project A, built in a Node stage and served by **unprivileged nginx** in the final image, with:

- SPA routing fallback (deep links work),
- long-term caching for hashed assets, no-cache for `index.html`,
- **runtime configuration** (`env-config.js`) so one image works in every environment,
- an `/api/` reverse proxy to Project A's `api` container (same origin, no CORS).

```text
 Browser  http://localhost:8080
    |
    v
 +-------------------------------+         ledger_backend network        +---------------+
 | web (nginx-unprivileged:8080) |  /api/* ------------------------->    | api :3000     |
 |  /          -> index.html     |  (Docker DNS resolves "api")          | (Project A)   |
 |  /assets/*  -> cached files   |                                       +---------------+
 |  /env-config.js (runtime)     |
 +-------------------------------+
```

### 2.2 Create the React app

```bash
$ cd ~/docker-projects
$ npm create vite@latest ledger-web -- --template react-ts
# (no local Node? use a container:)
$ docker run --rm -it -v "$PWD":/work -w /work node:22-alpine npm create vite@latest ledger-web -- --template react-ts
$ cd ledger-web
$ npm install        # or: docker run --rm -v "$PWD":/app -w /app node:22-alpine npm install
```

(The Vite CLI may ask questions interactively depending on its version; choose React + TypeScript.)

### 2.3 Application files

**`public/env-config.js`** (a default for local `npm run dev`; the container overwrites it at start-up)

```javascript
window.__ENV__ = { API_URL: '/api', ENVIRONMENT: 'local' };
```

**`index.html`**: add the config script **before** the main module script:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ledger</title>
    <script src="/env-config.js"></script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

**`src/env.d.ts`** (TypeScript type for the runtime config)

```typescript
export {};

declare global {
  interface Window {
    __ENV__: { API_URL: string; ENVIRONMENT: string };
  }
}
```

**`src/App.tsx`** (replace the generated one)

```tsx
import { useEffect, useState } from 'react';

type Account = { id: number; name: string; balance: string };

export default function App() {
  const [accounts, setAccounts] = useState<Account[]>([]);
  const [error, setError] = useState<string | null>(null);
  const apiUrl = window.__ENV__?.API_URL ?? '/api';

  useEffect(() => {
    fetch(`${apiUrl}/accounts`)
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json() as Promise<Account[]>;
      })
      .then(setAccounts)
      .catch((e: Error) => setError(e.message));
  }, [apiUrl]);

  return (
    <main style={{ fontFamily: 'sans-serif', padding: 24 }}>
      <h1>Ledger</h1>
      <p>Environment: {window.__ENV__?.ENVIRONMENT}</p>
      {error && <p style={{ color: 'crimson' }}>Could not load accounts: {error}</p>}
      <table>
        <thead>
          <tr><th>ID</th><th>Name</th><th>Balance</th></tr>
        </thead>
        <tbody>
          {accounts.map((a) => (
            <tr key={a.id}><td>{a.id}</td><td>{a.name}</td><td>{a.balance}</td></tr>
          ))}
        </tbody>
      </table>
    </main>
  );
}
```

### 2.4 Container files

**`nginx.conf`**

```nginx
server {
    listen 8080;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    # Use Docker's embedded DNS at request time, so nginx starts even if "api" is not running yet,
    # and picks up new IPs when the api container is recreated.
    resolver 127.0.0.11 valid=10s ipv6=off;

    location /api/ {
        set $api_upstream http://api:3000;
        rewrite ^/api/(.*)$ /$1 break;            # /api/accounts -> /accounts
        proxy_pass $api_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Vite puts hashed files in /assets: safe to cache "forever"
    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
        add_header X-Content-Type-Options "nosniff" always;
        try_files $uri =404;
    }

    # Runtime config must never be cached
    location = /env-config.js {
        add_header Cache-Control "no-store";
        try_files $uri =404;
    }

    # SPA fallback: unknown paths return index.html for client-side routing
    location / {
        add_header Cache-Control "no-cache";
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "DENY" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        try_files $uri $uri/ /index.html;
    }
}
```

nginx gotcha: `add_header` directives are **not inherited** into a `location` block that has its own `add_header`. That is why the security headers are repeated inside each location instead of only at server level.

**`40-env-config.sh`** (runs at container start, before nginx, through the image's `/docker-entrypoint.d/` hook)

```sh
#!/bin/sh
set -e
cat > /usr/share/nginx/html/env-config.js <<EOF
window.__ENV__ = { API_URL: "${API_URL:-/api}", ENVIRONMENT: "${APP_ENV:-production}" };
EOF
echo "env-config.js written (API_URL=${API_URL:-/api}, APP_ENV=${APP_ENV:-production})"
```

**`.dockerignore`**

```gitignore
node_modules
dist
.git
.env*
Dockerfile
compose*.yaml
*.md
```

**`Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1

# ---------- build ----------
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build                      # output: /app/dist (includes env-config.js from public/)

# ---------- runtime ----------
FROM nginxinc/nginx-unprivileged:1.27-alpine AS runtime
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build --chown=101:101 /app/dist /usr/share/nginx/html
COPY --chmod=755 40-env-config.sh /docker-entrypoint.d/40-env-config.sh
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO /dev/null http://127.0.0.1:8080/ || exit 1
```

Why `--chown=101:101`: the start-up script runs as the nginx user (UID 101) and must overwrite `env-config.js`. Because the file is copied with owner 101, it can be rewritten in place.

**`compose.yaml`** (joins Project A's network so `api` resolves)

```yaml
name: ledger-web

services:
  web:
    build: .
    image: ledger-web:local
    environment:
      API_URL: /api
      APP_ENV: docker-local
    ports:
      - "8080:8080"
    networks: [ledger_backend]
    restart: unless-stopped

networks:
  ledger_backend:
    external: true             # created by Project A's compose (name: ledger_backend)
```

### 2.5 Build and run

```bash
$ docker build -t ledger-web:1.0.0 .
$ docker images ledger-web
REPOSITORY   TAG     SIZE
ledger-web   1.0.0   ~50MB          # tiny compared with a Node-based image

# Make sure Project A is running (it creates the ledger_backend network)
$ (cd ../ledger-api && docker compose up -d --wait)
$ docker compose up -d --build
$ docker compose logs web | grep env-config
web-1  | env-config.js written (API_URL=/api, APP_ENV=docker-local)
```

**What you should see**:

```bash
$ curl -s localhost:8080/env-config.js
window.__ENV__ = { API_URL: "/api", ENVIRONMENT: "docker-local" };

$ curl -s localhost:8080/api/accounts
[{"id":1,"name":"Operating account","balance":"15000.00"}, ...]

$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/reports/2026/december
200                                      # SPA fallback

$ curl -sI localhost:8080/assets/$(ls dist/assets 2>/dev/null | head -1) | grep -i cache-control
Cache-Control: public, max-age=31536000, immutable
```

(The last command needs a local `dist` folder from `npm run build`; otherwise open the browser dev tools Network tab and check an `/assets/...` response.)

Open http://localhost:8080 in the browser: you see the accounts table with "Environment: docker-local".

**Prove "build once, configure anywhere"**:

```bash
$ docker run --rm -d --name web-staging -p 8090:8080 -e APP_ENV=staging -e API_URL=https://api.staging.example.com ledger-web:1.0.0
$ curl -s localhost:8090/env-config.js
window.__ENV__ = { API_URL: "https://api.staging.example.com", ENVIRONMENT: "staging" };
$ docker rm -f web-staging
```

Same image, different configuration. This is exactly how you promote one image through dev, staging, and production.

### 2.6 Errors you will likely hit

| Error | Cause | Fix |
|---|---|---|
| `network ledger_backend declared as external, but could not be found` | Project A not started | Start Project A first, or `docker network create ledger_backend` |
| `/api/accounts` returns **502 Bad Gateway** | `api` container not running or not on the same network | `docker compose -f ../ledger-api/compose.yaml ps`; check `networks` |
| `/api/accounts` returns **404** from Express | Rewrite missing, so Express received `/api/accounts` | Keep the `rewrite ^/api/(.*)$ /$1 break;` line |
| Page loads but deep link gives **404** | Missing `try_files ... /index.html` | Use the SPA fallback block |
| `can not modify /usr/share/nginx/html/env-config.js (read-only file system?)` or `Permission denied` | File not owned by UID 101, or read-only filesystem | `COPY --chown=101:101`; do not set `read_only` for this service, or write config to a tmpfs path and point `index.html` to it |
| Entry script silently not executed | Script has CRLF line endings or is not executable | LF endings; `COPY --chmod=755` |
| `bind() to 0.0.0.0:80 failed (13: Permission denied)` | Using port 80 as non-root | The unprivileged image listens on 8080; keep `listen 8080;` |
| Browser shows old version after deploy | `index.html` cached | `Cache-Control: no-cache` on `/` (as configured) |

---

## 3. Project C - ASP.NET Core + SQL Server

### 3.1 Goal

An ASP.NET Core minimal API on .NET 10 that stores ledger **transactions** in **SQL Server** through EF Core, with:

- multi-stage build (SDK -> chiseled runtime), non-root, port 8080;
- separate liveness and readiness health endpoints;
- EF Core connection resiliency (retries);
- SQL Server 2022 in Compose with a healthcheck and a named volume;
- JSON console logging and a configured shutdown timeout.

```text
 curl  http://localhost:8081
   |
   v
 +---------------------------+       ledger-dotnet_default       +-------------------------+
 | ledger-api (.NET 10)      | --------------------------------> | sqlserver (2022)        |
 | chiseled, UID 1654, :8080 |   Server=sqlserver,1433           | volume: mssqldata       |
 +---------------------------+                                   +-------------------------+
```

If your installed SDK is .NET 9 or 8, either install the .NET 10 SDK or replace `10.0` with your version in every image tag and `net10.0` in the project file. The steps are otherwise the same.

### 3.2 Create the project

```bash
$ mkdir -p ~/docker-projects/ledger-dotnet && cd ~/docker-projects/ledger-dotnet
$ dotnet new webapi -n Ledger.Api -o src/Ledger.Api
$ dotnet add src/Ledger.Api package Microsoft.EntityFrameworkCore.SqlServer
$ dotnet add src/Ledger.Api package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
```

No .NET SDK on your machine? Use the SDK image (runs as your user so files are not owned by root):

```bash
$ docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/src -w /src \
    mcr.microsoft.com/dotnet/sdk:10.0 \
    sh -c "dotnet new webapi -n Ledger.Api -o src/Ledger.Api && \
           dotnet add src/Ledger.Api package Microsoft.EntityFrameworkCore.SqlServer && \
           dotnet add src/Ledger.Api package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore"
```

**What you should see**: `src/Ledger.Api/Ledger.Api.csproj` with `<TargetFramework>net10.0</TargetFramework>` and the two package references.

### 3.3 Application code

Replace **`src/Ledger.Api/Program.cs`** completely:

```csharp
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

// Logs as JSON to stdout (the container way)
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole();

// EF Core + SQL Server with retries for transient errors (e.g. SQL Server still starting)
builder.Services.AddDbContext<LedgerDb>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Ledger"),
        sql => sql.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(5), errorNumbersToAdd: null)));

builder.Services.AddHealthChecks()
    .AddDbContextCheck<LedgerDb>("database", tags: ["ready"]);

// Graceful shutdown window (keep below docker stop / ECS stopTimeout)
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(20));

var app = builder.Build();

// Demo only: create the schema and seed data at start-up. Real apps use migrations in a separate step.
await using (var scope = app.Services.CreateAsyncScope())
{
    var db = scope.ServiceProvider.GetRequiredService<LedgerDb>();
    await db.Database.EnsureCreatedAsync();
    if (!await db.Transactions.AnyAsync())
    {
        db.Transactions.AddRange(
            new LedgerTransaction { Reference = "INV-1001", Amount = 1250.00m },
            new LedgerTransaction { Reference = "INV-1002", Amount = -310.45m });
        await db.SaveChangesAsync();
    }
}

app.MapGet("/", () => Results.Ok(new { service = "ledger-api", version = Environment.GetEnvironmentVariable("APP_VERSION") ?? "dev" }));

app.MapGet("/transactions", async (LedgerDb db) =>
    await db.Transactions.OrderByDescending(t => t.Id).Take(50).ToListAsync());

app.MapPost("/transactions", async (NewTransaction input, LedgerDb db) =>
{
    if (string.IsNullOrWhiteSpace(input.Reference))
        return Results.BadRequest(new { error = "reference is required" });

    var tx = new LedgerTransaction { Reference = input.Reference.Trim(), Amount = input.Amount };
    db.Transactions.Add(tx);
    await db.SaveChangesAsync();
    return Results.Created($"/transactions/{tx.Id}", tx);
});

// Liveness: no dependency checks (process is up). Readiness: database reachable.
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new HealthCheckOptions { Predicate = c => c.Tags.Contains("ready") });

app.Lifetime.ApplicationStopping.Register(() => app.Logger.LogInformation("Shutdown requested, draining"));

app.Run();

public class LedgerDb(DbContextOptions<LedgerDb> options) : DbContext(options)
{
    public DbSet<LedgerTransaction> Transactions => Set<LedgerTransaction>();

    protected override void OnModelCreating(ModelBuilder modelBuilder) =>
        modelBuilder.Entity<LedgerTransaction>().Property(t => t.Amount).HasPrecision(18, 2);
}

public class LedgerTransaction
{
    public int Id { get; set; }
    public string Reference { get; set; } = "";
    public decimal Amount { get; set; }
    public DateTime CreatedUtc { get; set; } = DateTime.UtcNow;
}

public record NewTransaction(string Reference, decimal Amount);
```

Delete files you no longer need from the template if they reference removed code (for example a `WeatherForecast` class, if your template version generated one in a separate file). A leftover `.http` file is harmless.

**`src/Ledger.Api/appsettings.json`**: no secrets in here. The connection string comes from an environment variable at run time.

```json
{
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "AllowedHosts": "*"
}
```

Test the build locally (optional):

```bash
$ dotnet build src/Ledger.Api
Build succeeded.
```

### 3.4 Container files

**`.dockerignore`** (in `ledger-dotnet/`)

```gitignore
**/bin/
**/obj/
**/.vs/
**/.vscode/
**/*.user
**/appsettings.*.local.json
.git
.env
Dockerfile
compose*.yaml
```

**`Dockerfile`** (in `ledger-dotnet/`)

```dockerfile
# syntax=docker/dockerfile:1

# ---------- build ----------
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
WORKDIR /src

# Restore first (cached until the csproj changes)
COPY src/Ledger.Api/Ledger.Api.csproj src/Ledger.Api/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore src/Ledger.Api/Ledger.Api.csproj -a $TARGETARCH

# Then the source
COPY src/ src/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish src/Ledger.Api/Ledger.Api.csproj \
      -c Release -a $TARGETARCH --no-restore \
      -o /app/publish /p:UseAppHost=false

# ---------- runtime ----------
# "-extra" chiseled variant includes ICU and tzdata; SQL Server client code is safest with full globalization.
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra AS runtime
WORKDIR /app
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION} \
    ASPNETCORE_HTTP_PORTS=8080
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Ledger.Api.dll"]
```

Why the `-extra` chiseled image here: the plain chiseled image runs in globalization-invariant mode (no ICU). Some SQL Server client versions and any culture-specific formatting (currencies, dates) need ICU. If you do not need it, the plain chiseled image is smaller.

There is no `HEALTHCHECK` because chiseled images have no shell, `curl`, or `wget`. We check health from outside (Compose/your terminal now; ECS or Kubernetes probes in the cloud).

**`.env.example`**

```text
SA_PASSWORD=Ledger_Local_Passw0rd!
API_PORT=8081
```

**`compose.yaml`**

```yaml
name: ledger-dotnet

services:
  ledger-api:
    build:
      context: .
      args:
        APP_VERSION: 1.0.0-local
    image: ledger-dotnet:local
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__Ledger: "Server=sqlserver,1433;Database=Ledger;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=True;Encrypt=True"
    ports:
      - "${API_PORT:-8081}:8080"
    depends_on:
      sqlserver:
        condition: service_healthy
    read_only: true
    tmpfs:
      - /tmp
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    stop_grace_period: 25s
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 512M }
    restart: unless-stopped

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    # platform: linux/amd64          # Apple Silicon: uncomment if your tag has no arm64 image
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_PID: Developer
      MSSQL_SA_PASSWORD: ${SA_PASSWORD:?Set SA_PASSWORD in .env}
    volumes:
      - mssqldata:/var/opt/mssql
    ports:
      - "127.0.0.1:1433:1433"
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$${MSSQL_SA_PASSWORD}\" -C -Q 'SELECT 1' -b -o /dev/null"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s
    deploy:
      resources:
        limits: { memory: 2G }
    restart: unless-stopped

volumes:
  mssqldata: {}
```

`TrustServerCertificate=True` is for local development only (the dev SQL Server uses a self-signed certificate). In production use a properly trusted certificate (e.g. Amazon RDS CA bundle).

### 3.5 Run it

```bash
$ cp .env.example .env
$ docker compose up -d --build --wait
[+] Running 3/3
 ✔ Volume "ledger-dotnet_mssqldata"     Created
 ✔ Container ledger-dotnet-sqlserver-1  Healthy       # can take 30-60 s on first start
 ✔ Container ledger-dotnet-ledger-api-1 Started
```

**What you should see**:

```bash
$ curl -s localhost:8081/
{"service":"ledger-api","version":"1.0.0-local"}

$ curl -s localhost:8081/health/live
Healthy
$ curl -s localhost:8081/health/ready
Healthy

$ curl -s localhost:8081/transactions
[{"id":2,"reference":"INV-1002","amount":-310.45,"createdUtc":"2026-12-09T10:41:07.123"},{"id":1,"reference":"INV-1001","amount":1250.00,...}]

$ curl -s -X POST localhost:8081/transactions -H "Content-Type: application/json" -d '{"reference":"INV-1003","amount":99.90}'
{"id":3,"reference":"INV-1003","amount":99.90,"createdUtc":"..."}

$ docker compose logs ledger-api | head -3
ledger-api-1  | {"EventId":14,"LogLevel":"Information","Category":"Microsoft.Hosting.Lifetime","Message":"Now listening on: http://[::]:8080",...}
```

**Checkpoints**:

```bash
# Non-root?
$ docker image inspect -f '{{.Config.User}}' ledger-dotnet:local
1654
# No shell in the chiseled image (expected!)
$ docker compose exec ledger-api sh
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
# Image size vs the SDK
$ docker images --format '{{.Repository}}:{{.Tag}}  {{.Size}}' | grep -E 'ledger-dotnet|dotnet/sdk'
ledger-dotnet:local                  ~150MB      # your numbers will differ
mcr.microsoft.com/dotnet/sdk:10.0    ~900MB
```

**Query SQL Server directly**:

```bash
$ docker compose exec sqlserver /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$(grep SA_PASSWORD .env | cut -d= -f2)" -C \
    -Q "SELECT TOP 5 Id, Reference, Amount FROM Ledger.dbo.Transactions ORDER BY Id DESC"
Id          Reference      Amount
----------- -------------- --------------------
          3 INV-1003                      99.90
          2 INV-1002                    -310.45
          1 INV-1001                    1250.00
```

**Graceful shutdown**:

```bash
$ time docker compose stop ledger-api
real    0m0.9s
$ docker compose logs ledger-api | grep -i "shutdown requested"
... "Message":"Shutdown requested, draining" ...
```

**Resilience experiment**: stop the database while the API runs:

```bash
$ docker compose stop sqlserver
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8081/health/live
200                       # process alive: do NOT restart it
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8081/health/ready
503                       # not ready: a load balancer would stop sending traffic
$ docker compose start sqlserver     # wait ~30 s
$ curl -s localhost:8081/health/ready
Healthy
```

This is exactly why liveness should not check the database.

### 3.6 Errors you will likely hit

| Error | Cause | Fix |
|---|---|---|
| sqlserver exits: `The password does not meet SQL Server password policy requirements` | `SA_PASSWORD` too weak | At least 8 characters with 3 of: upper, lower, digit, symbol |
| sqlserver exits with code 1 and memory messages | Less than ~2 GB available | Raise Docker Desktop memory (Settings > Resources, or `.wslconfig` on Windows) |
| Healthcheck: `/opt/mssql-tools18/bin/sqlcmd: not found` | Image version uses another tools path | `docker compose exec sqlserver ls /opt` and adjust (older images: `/opt/mssql-tools/bin/sqlcmd`, without `-C`) |
| API: `A network-related or instance-specific error occurred` | SQL Server not ready or wrong host | `depends_on` healthy condition; host must be `sqlserver,1433` (comma for port in SQL Server syntax) |
| API: `The certificate chain was issued by an authority that is not trusted` | Encryption on with self-signed dev cert | `TrustServerCertificate=True` (dev only) |
| API: `Login failed for user 'sa'` | Password changed after the volume was created | `docker compose down -v` to reset (deletes data) |
| `You must install or update .NET to run this application` | Runtime image version differs from `TargetFramework` | Align `aspnet:<version>` with `net<version>` |
| `CultureNotFoundException ... globalization-invariant mode` | Plain chiseled image without ICU | Use `-chiseled-extra` (as above) |
| `curl: (52) Empty reply` on port 8081 | Mapped to wrong container port | `"8081:8080"` and `ASPNETCORE_HTTP_PORTS=8080` |
| Apple Silicon: `no matching manifest for linux/arm64` | No arm64 image for that SQL Server tag | Uncomment `platform: linux/amd64` and enable Rosetta in Docker Desktop |
| `Read-only file system` exceptions at start | Something writes outside `/tmp` (e.g. data protection keys) | This API does not use them; in real apps persist keys to a database/Redis/S3 |

---


## 4. Project D - Push images to Docker Hub and Amazon ECR

### 4.1 Goal

Publish `ledger-api`, `ledger-web`, and `ledger-dotnet` to two registries with a professional tagging scheme:

| Tag | Example | Purpose |
|---|---|---|
| Semantic version | `1.0.0` | What you deploy; never overwritten |
| Git short SHA | `sha-3f43cd9` | Trace to the exact commit |
| Minor line | `1.0` | Moves to latest patch of 1.0 |

And as a bonus, a **multi-architecture** (amd64 + arm64) push.

### 4.2 Prepare: Git and version

Tags need a commit SHA, so put each project under Git:

```bash
$ cd ~/docker-projects/ledger-api
$ git init -q && git add . && git commit -qm "Ledger API v1.0.0"
$ export VERSION=1.0.0
$ export SHA=$(git rev-parse --short HEAD)
$ echo $VERSION $SHA
1.0.0 3f43cd9
```

(`.env` is in `.gitignore`, so the password file is not committed. Check with `git status --ignored`.)

### 4.3 Docker Hub

**Step 1: account and token.** Create a free Docker Hub account. Then Account settings > Personal access tokens > Generate (scope: Read & Write). Copy the token.

**Step 2: log in with the token (not your password).**

```bash
$ export DOCKERHUB_USER=yourusername
$ docker login -u $DOCKERHUB_USER
Password:  (paste the token)
Login Succeeded
```

**Step 3: tag and push.**

```bash
$ docker build -t ledger-api:$VERSION .
$ docker tag ledger-api:$VERSION $DOCKERHUB_USER/ledger-api:$VERSION
$ docker tag ledger-api:$VERSION $DOCKERHUB_USER/ledger-api:sha-$SHA
$ docker tag ledger-api:$VERSION $DOCKERHUB_USER/ledger-api:1.0

$ docker push --all-tags $DOCKERHUB_USER/ledger-api
The push refers to repository [docker.io/yourusername/ledger-api]
1.0: digest: sha256:9c1f... size: 1993
1.0.0: digest: sha256:9c1f... size: 1993
sha-3f43cd9: digest: sha256:9c1f... size: 1993
```

**Checkpoint**: all three tags show the **same digest**. They are three names for one image. Layers are uploaded once.

**Step 4: verify by pulling from scratch.**

```bash
$ docker rmi $DOCKERHUB_USER/ledger-api:$VERSION
$ docker pull $DOCKERHUB_USER/ledger-api:$VERSION
1.0.0: Pulling from yourusername/ledger-api
...
Status: Downloaded newer image for yourusername/ledger-api:1.0.0
```

New repositories on Docker Hub may be **public** by default depending on your account settings. For anything company-related, make the repository **private** (Repository > Settings > Visibility), and never push images containing secrets anywhere.

Repeat for `ledger-web` and `ledger-dotnet` (from their folders).

### 4.4 Multi-architecture push (Docker Hub)

Build for amd64 (most servers, CI) and arm64 (Apple Silicon, AWS Graviton) in one go:

```bash
$ docker buildx create --name multi --driver docker-container --use
$ docker buildx inspect --bootstrap | grep Platforms
Platforms: linux/amd64, linux/arm64, ...

$ cd ~/docker-projects/ledger-dotnet
$ docker buildx build \
    --platform linux/amd64,linux/arm64 \
    --build-arg APP_VERSION=$VERSION \
    -t $DOCKERHUB_USER/ledger-dotnet:$VERSION \
    -t $DOCKERHUB_USER/ledger-dotnet:sha-$(git rev-parse --short HEAD) \
    --push .

$ docker buildx imagetools inspect $DOCKERHUB_USER/ledger-dotnet:$VERSION
Name:      docker.io/yourusername/ledger-dotnet:1.0.0
MediaType: application/vnd.oci.image.index.v1+json
Manifests:
  Platform:  linux/amd64
  Platform:  linux/arm64
  ...
```

The .NET Dockerfile cross-compiles (`$BUILDPLATFORM` + `-a $TARGETARCH`), so this is fast. Try the same with `ledger-api`: the Node stages run under emulation for the non-native platform and take noticeably longer. That difference is a good interview story.

Switch back to the default builder afterwards if you like: `docker buildx use default`.

### 4.5 Amazon ECR

Cost note: ECR charges for storage and data transfer; small test images cost very little, but delete repositories when done (step 8). Use a personal/sandbox AWS account, never production.

**Step 1: AWS CLI identity.**

```bash
$ aws configure sso           # recommended (IAM Identity Center), or: aws configure (access keys)
$ aws sts get-caller-identity
{
    "UserId": "AROA...:you",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/Developer/you"
}
$ export AWS_REGION=us-east-1
$ export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
$ export REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```

Your identity needs ECR permissions (for a sandbox, the AWS managed policy `AmazonEC2ContainerRegistryPowerUser` is enough to create repos and push).

**Step 2: create repositories with immutability and scanning.**

```bash
$ for repo in ledger-api ledger-web ledger-dotnet; do
    aws ecr create-repository \
      --repository-name learning/$repo \
      --image-tag-mutability IMMUTABLE \
      --image-scanning-configuration scanOnPush=true \
      --encryption-configuration encryptionType=AES256 \
      --region $AWS_REGION \
      --query 'repository.repositoryUri' --output text
  done
123456789012.dkr.ecr.us-east-1.amazonaws.com/learning/ledger-api
123456789012.dkr.ecr.us-east-1.amazonaws.com/learning/ledger-web
123456789012.dkr.ecr.us-east-1.amazonaws.com/learning/ledger-dotnet
```

**Step 3: log Docker in to ECR.**

```bash
$ aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $REGISTRY
Login Succeeded
```

The token is valid for about 12 hours; repeat this command when pushes start failing with auth errors.

**Step 4: tag and push.**

```bash
$ cd ~/docker-projects/ledger-api
$ SHA=$(git rev-parse --short HEAD)
$ docker tag ledger-api:$VERSION $REGISTRY/learning/ledger-api:$VERSION
$ docker tag ledger-api:$VERSION $REGISTRY/learning/ledger-api:sha-$SHA
$ docker push $REGISTRY/learning/ledger-api:$VERSION
$ docker push $REGISTRY/learning/ledger-api:sha-$SHA
```

**Step 5: verify in ECR.**

```bash
$ aws ecr describe-images --repository-name learning/ledger-api \
    --query 'imageDetails[].{tags:imageTags,pushed:imagePushedAt,sizeMB:imageSizeInBytes}' --output table
-------------------------------------------------------------
|                      DescribeImages                       |
+---------------------------+------------+-----------------+
|  pushed                   |  sizeMB    |  tags           |
+---------------------------+------------+-----------------+
|  2026-12-09T11:02:13+00:00|  52345678  | 1.0.0           |
|                           |            | sha-3f43cd9     |
+---------------------------+------------+-----------------+
```

(ECR reports the **compressed** size, so it is smaller than `docker images` shows.)

**Step 6: read the scan results.**

```bash
$ aws ecr wait image-scan-complete --repository-name learning/ledger-api --image-id imageTag=$VERSION
$ aws ecr describe-image-scan-findings --repository-name learning/ledger-api --image-id imageTag=$VERSION \
    --query 'imageScanFindings.findingSeverityCounts'
{
    "MEDIUM": 1,
    "LOW": 2
}
```

(Your counts will differ. An empty result means no findings.)

**Step 7: see immutability protect you.** Rebuild with a change and try to push the same version again:

```bash
$ docker push $REGISTRY/learning/ledger-api:$VERSION
tag invalid: The image tag '1.0.0' already exists in the 'learning/ledger-api' repository and cannot be overwritten because the repository is immutable.
```

That is the desired behaviour: a released version can never silently change. Bump to `1.0.1` instead.

**Step 8: add a lifecycle policy, then clean up.**

```bash
$ cat > lifecycle.json <<'EOF'
{
  "rules": [
    { "rulePriority": 1, "description": "Expire untagged images after 7 days",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" } },
    { "rulePriority": 2, "description": "Keep only the 20 most recent images",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 20 },
      "action": { "type": "expire" } }
  ]
}
EOF
$ aws ecr put-lifecycle-policy --repository-name learning/ledger-api --lifecycle-policy-text file://lifecycle.json

# When finished with the exercise (deletes all images in the repos):
$ for repo in ledger-api ledger-web ledger-dotnet; do
    aws ecr delete-repository --repository-name learning/$repo --force --region $AWS_REGION
  done
```

### 4.6 A small release script (what CI would do)

**`release.sh`** (put it in each project; run as `./release.sh 1.0.1`)

```bash
#!/bin/sh
set -eu
VERSION="${1:?usage: ./release.sh <version>}"
NAME="$(basename "$PWD")"
SHA="$(git rev-parse --short HEAD)"
REGISTRY="${REGISTRY:?set REGISTRY, e.g. 123456789012.dkr.ecr.us-east-1.amazonaws.com}"
IMAGE="$REGISTRY/learning/$NAME"

# Refuse to release uncommitted work: the SHA tag must mean something
if [ -n "$(git status --porcelain)" ]; then
  echo "Working tree not clean; commit first." >&2
  exit 1
fi

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg APP_VERSION="$VERSION" \
  --label org.opencontainers.image.version="$VERSION" \
  --label org.opencontainers.image.revision="$SHA" \
  -t "$IMAGE:$VERSION" \
  -t "$IMAGE:sha-$SHA" \
  --push .

echo "Pushed $IMAGE:$VERSION and $IMAGE:sha-$SHA"
docker buildx imagetools inspect "$IMAGE:$VERSION" | head -5
```

```bash
$ chmod +x release.sh
$ git add release.sh && git commit -qm "Add release script"
$ ./release.sh 1.0.1
Pushed 123456789012.dkr.ecr.us-east-1.amazonaws.com/learning/ledger-api:1.0.1 and ...:sha-7a8b9c0
```

### 4.7 Errors you will likely hit

| Error | Cause | Fix |
|---|---|---|
| `denied: requested access to the resource is denied` (Docker Hub) | Not logged in, or the image name does not start with **your** username | `docker login`; tag as `yourusername/repo:tag` |
| `toomanyrequests: You have reached your pull rate limit` | Docker Hub anonymous pull limit | Log in; in CI use authenticated pulls or an ECR pull-through cache |
| `no basic auth credentials` (ECR) | Not logged in to this registry/region | Run the `get-login-password` command for the right region |
| `Your authorization token has expired` | ECR token older than ~12 h | Log in again |
| `name unknown: The repository with name 'x' does not exist` | Repo not created (ECR does not auto-create on push) | `aws ecr create-repository` |
| `AccessDeniedException ... ecr:InitiateLayerUpload` | IAM permissions missing | Attach a policy allowing ECR push actions |
| `tag invalid ... cannot be overwritten because the repository is immutable` | Re-pushing an existing version | Use a new version number (working as intended) |
| `multiple platforms feature is currently not supported for docker driver` | Default builder cannot build multi-platform | `docker buildx create --driver docker-container --use` (or enable the containerd image store in Docker Desktop) |
| arm64 build of the Node image is very slow | QEMU emulation | Expected; cross-compile where possible or use native arm64 builders |

---

## 5. Project E - Resume and interview checklist

### 5.1 First, publish the work

Put the three projects in a public GitHub repository (or three). For each, a `README.md` with:

- one-paragraph description and an ASCII/Mermaid architecture diagram;
- **how to run**: three commands (`cp .env.example .env`, `docker compose up -d --wait`, `curl ...`);
- design decisions: multi-stage, non-root, read-only FS, healthchecks, graceful shutdown, runtime config, tags;
- **measured** numbers (see 5.2).

Check before pushing: `git log -p | grep -i -E "password|secret|token"` returns nothing sensitive, and `.env` is not committed.

### 5.2 Measure, then quote real numbers

Interviewers love numbers, but only **true** ones. Measure your own:

```bash
# Image size: single-stage vs multi-stage vs chiseled
$ docker images --format '{{.Repository}}:{{.Tag}} {{.Size}}'

# Build time: cold vs warm cache
$ docker builder prune -af && time docker build -t t1 .          # cold
$ touch src/server.ts && time docker build -t t2 .               # warm, code-only change

# Stop time: shell form vs exec form + tini
$ time docker stop <container>

# Vulnerabilities before/after switching to a minimal base
$ trivy image --severity HIGH,CRITICAL --quiet <image> | grep Total
```

Write the results in your README (e.g. "image size: 1.1 GB single-stage -> 160 MB multi-stage Alpine", "warm rebuild: 70 s -> 6 s"). Use your measured values, not these examples.

### 5.3 Resume bullet points

Pick the ones that are true for you; adapt numbers to your measurements. Lead with impact, then the how.

**For the learning projects (Projects / Personal work section):**

- Containerised a Node.js/TypeScript API, a React SPA, and an ASP.NET Core API with SQL Server/Postgres using multi-stage Dockerfiles, reducing image sizes by **X%** and warm build times from **X s to Y s** with layer ordering and BuildKit cache mounts.
- Built a one-command local environment with Docker Compose (health-gated `depends_on`, profiles, named volumes, compose watch), cutting new-developer setup from **days to minutes**.
- Hardened containers to production standards: non-root users, chiseled/Alpine bases, read-only root filesystems, dropped Linux capabilities, resource limits, and graceful SIGTERM handling (stop time **10 s -> <1 s**).
- Published multi-architecture (amd64/arm64) images to Docker Hub and Amazon ECR with semantic-version and Git-SHA tags, tag immutability, scan-on-push, and lifecycle policies.

**For your real job (only what you actually did or lead):**

- Led containerisation of the **[product]** web platform (React + ASP.NET Core on .NET 10) running on Docker/Linux on AWS; introduced multi-stage builds, non-root runtime images, and health checks.
- Introduced image scanning (Trivy/ECR enhanced scanning) into the CI pipeline with a HIGH/CRITICAL gate, and automated base-image updates.
- Moved runtime secrets from configuration files to AWS Secrets Manager injected at deploy time, and rotated exposed credentials.
- Standardised a Docker Compose development stack (API, SQL Server, Redis, mail catcher) for the team.

Skills line example: `Docker, Docker Compose, BuildKit/buildx, multi-stage builds, container security (non-root, Trivy, cosign), Amazon ECR, AWS ECS (learning), CI/CD (Azure DevOps, GitHub Actions)`.

Be honest: write "familiar with" or "learning" for things you have only read about. A good interviewer will dig into every keyword on your resume.

### 5.4 Stories to prepare (STAR format)

**STAR** = Situation, Task, Action, Result. Prepare 3-4 stories of 1-2 minutes each.

**Story 1: "Tell me about a time you improved a build or deployment."**
- *Situation*: Docker builds took several minutes and every code change reinstalled all npm packages.
- *Task*: make builds fast enough for quick feedback.
- *Action*: added `.dockerignore`, reordered the Dockerfile to copy lock files first, added BuildKit cache mounts, split into multi-stage build.
- *Result*: warm builds dropped from X to Y seconds; image size from A to B; CI minutes reduced.

**Story 2: "Tell me about a production issue you debugged."** (Use a real one if you have it; otherwise describe the lab version honestly as a lab.)
- Container restarting with exit 137 -> `docker inspect` showed `OOMKilled: true` -> heap grew while generating reports in memory -> streamed the export and set heap limits relative to the container limit -> stable memory and no restarts.

**Story 3: "How do you approach container security?"**
- Walk through your hardening checklist (non-root, minimal base, read-only, cap-drop, no-new-privileges, scanning gate, secrets at run time, signed images) and the experiment from Project A where `touch /app/hack.txt` fails.

**Story 4: "Explain a technical decision and its trade-offs."**
- Chiseled .NET images: much smaller and fewer CVEs, but no shell for debugging and no ICU unless using `-extra`; you chose `-extra` for SQL Server and culture formatting, and documented `docker debug` for troubleshooting.

### 5.5 Talking about it in an interview

- **Start with the why**: "We had works-on-my-machine issues and slow onboarding, so..."
- **Show the layers of your knowledge**: commands -> Dockerfile design -> runtime behaviour (PID 1, cgroups) -> production concerns (security, observability, CI).
- **Name the trade-offs**: Alpine vs slim, chiseled vs debuggability, Compose vs ECS/Kubernetes.
- **Connect to the cloud**: "In AWS this maps to ECR + ECS Fargate behind an ALB with Secrets Manager", even if you are still learning ECS.
- **Admit gaps with a plan**: "I have not run Kubernetes in production yet; I am learning it next, starting with the same images on a local cluster."

### 5.6 Final checklist before interviews

- [ ] I can draw the Docker architecture (CLI -> dockerd -> containerd -> shim -> runc -> kernel).
- [ ] I can explain namespaces vs cgroups with an analogy.
- [ ] I can write a multi-stage Dockerfile for Node and for ASP.NET Core from memory.
- [ ] I can explain CMD vs ENTRYPOINT and shell vs exec form, and why it matters for SIGTERM.
- [ ] I can explain layer caching and how I ordered my Dockerfiles.
- [ ] I can explain bridge networks, Docker DNS, and why `localhost` fails between containers.
- [ ] I can explain volumes vs bind mounts and how I back up a database container.
- [ ] I can explain my Compose file: healthchecks, `depends_on` conditions, profiles, env interpolation.
- [ ] I can list my hardening steps and show the read-only experiment.
- [ ] I can describe scanning, signing, and secrets handling in a pipeline.
- [ ] I can walk through debugging exit codes 0, 1, 127, 137.
- [ ] I can push to ECR and explain tag immutability and lifecycle policies.
- [ ] I know my measured numbers (sizes, build times, stop times).
- [ ] I can explain what an orchestrator adds and how Compose concepts map to ECS/Kubernetes.

---

## 6. Stretch goals

When the five projects feel easy, go further:

1. **CI pipeline**: a GitHub Actions or Azure DevOps pipeline that builds with cache, runs `--target test`, scans with Trivy (fail on HIGH/CRITICAL), pushes to ECR with OIDC, and signs with cosign (file 04, section 17).
2. **One combined Compose stack**: web + Node API + .NET API + Postgres + SQL Server + Redis with profiles and `compose watch` (file 03, section 24).
3. **Observability**: add OpenTelemetry to both APIs, run an OpenTelemetry Collector and Jaeger/Grafana in Compose, and trace a request from React to the database.
4. **Hardening scorecard**: run `trivy config Dockerfile` and Docker Scout recommendations; fix every finding you can.
5. **Native AOT**: publish the .NET API with Native AOT on `runtime-deps` chiseled and compare size and start-up time (check EF Core AOT support for your version first).
6. **Deploy to AWS**: run the API on ECS Fargate behind an ALB with RDS, Secrets Manager, and CloudWatch Logs. This is the bridge from Docker to the cloud topics you want to strengthen.
7. **Kubernetes**: run the same images on a local cluster (kind or Docker Desktop Kubernetes) with Deployments, Services, probes, and Secrets.

---

## 7. Key takeaways

- You have built three real images (Node, React/nginx, ASP.NET Core) with multi-stage builds, non-root users, healthchecks or external health endpoints, and graceful shutdown.
- You ran multi-container stacks with Compose using health-gated dependencies, named volumes, user-defined networks, external networks, and runtime configuration.
- You hardened containers (read-only FS, dropped capabilities, `no-new-privileges`, resource limits) and saw what breaks and why.
- You published images to Docker Hub and ECR with version + SHA tags, immutability, scanning, lifecycle policies, and multi-arch builds.
- You measured real improvements and turned them into honest resume bullets and STAR stories.

---

## 8. Interview questions about your projects

**1. Walk me through the Dockerfile of your Node API.**
Four stages: `deps` installs only production packages with `npm ci --omit=dev`; `build` installs everything and compiles TypeScript; `dev` for local development; `runtime` on node Alpine copies `node_modules` and `dist` with `--chown=node:node`, runs as `node`, uses tini as PID 1 with exec-form CMD, and has a healthcheck using Node's built-in fetch. Lock files are copied before sources for caching, and npm's cache is a BuildKit cache mount.

**2. Why did you use tini?**
The app runs as PID 1, which ignores signals without handlers and must reap zombies. tini forwards SIGTERM to Node and reaps children, so `docker stop` triggers my graceful shutdown handler immediately instead of waiting 10 seconds for SIGKILL.

**3. How does your React image work in different environments without rebuilding?**
Vite bakes env variables at build time, so I load `env-config.js` at run time instead. A script in nginx's `/docker-entrypoint.d/` writes it from container env vars before nginx starts, `index.html` loads it first, and the app reads `window.__ENV__`. The same image digest runs in every environment.

**4. Why does your nginx config use a resolver and a variable for proxy_pass?**
With a literal hostname, nginx resolves `api` once at start-up: it fails to start if the API is not up, and keeps a stale IP if the API container is recreated. Using Docker's DNS (`127.0.0.11`) with a variable makes nginx resolve at request time with a short TTL.

**5. Why the chiseled-extra image for the .NET API?**
Chiseled images have no shell or package manager and run as non-root, so they are small with few CVEs. The `-extra` variant adds ICU and tzdata, which SQL Server client code and culture-specific money/date formatting may need. The trade-off is debuggability, handled with `docker debug` or sidecar containers.

**6. How do your health endpoints differ and why?**
`/health/live` runs no dependency checks and only proves the process responds; `/health/ready` checks the database. When I stopped SQL Server, live stayed 200 and ready went 503: an orchestrator would stop routing traffic but not restart the container, avoiding restart storms during a database outage.

**7. How do you make sure the API does not start before the database is ready?**
In Compose, the database has a healthcheck (`pg_isready` or `sqlcmd SELECT 1`) and the API uses `depends_on` with `condition: service_healthy`. In code, EF Core's `EnableRetryOnFailure` and Node's health check tolerate a database that comes and goes, because outside Compose there is no start ordering.

**8. What happens to the data when you run `docker compose down`? And `down -v`?**
`down` removes containers and networks but keeps named volumes, so data survives. `down -v` also deletes the named volumes, giving a fresh database where init scripts run again.

**9. How did you tag and publish images?**
Each build gets a semantic version tag and a `sha-<git short sha>` tag (plus an optional minor tag), all pointing to one digest. ECR repositories use tag immutability and scan-on-push, with lifecycle policies to expire old and untagged images. Multi-arch images are built with buildx for amd64 and arm64.

**10. What would change to run these on AWS?**
Push to ECR (done), create ECS task definitions with the same hardening settings (non-root, read-only root filesystem, dropped capabilities, init process, resource limits), inject secrets from Secrets Manager, ship logs with awslogs, put services behind an ALB using the readiness endpoints, use RDS instead of database containers and S3 for files, and deploy the same image digests through environments.

**11. What did you measure and what improved?**
Answer with your own numbers: image size before and after multi-stage and minimal bases, warm vs cold build times after reordering and cache mounts, stop time before and after exec form plus tini, and the HIGH/CRITICAL CVE count before and after switching base images.

**12. What would you do next with these projects?**
Add a CI pipeline with tests, scanning gates, OIDC push to ECR, and cosign signing; add OpenTelemetry tracing; deploy to ECS Fargate; and then run the same images on Kubernetes to learn orchestration.

