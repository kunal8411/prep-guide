# CI/CD Pipelines

> From "I build on my laptop and copy files to a server" to pipelines that test every change, build one Docker image, and promote it safely from dev to production on AWS. Covers GitHub Actions and Azure DevOps Pipelines in depth, deployment strategies, database migrations and rollback.

## What you will learn

- What CI, continuous delivery and continuous deployment mean, and how they differ.
- The standard stages of a pipeline and why each exists.
- Artifacts, versioning and the "build once, deploy many" rule.
- Branching strategies (trunk-based vs GitFlow) and pull request checks.
- GitHub Actions in depth: workflows, jobs, steps, runners, matrix builds, caching, secrets, environments with approvals, reusable workflows, and OIDC access to AWS without stored keys.
- Azure DevOps Pipelines in depth: YAML pipelines, stages/jobs/steps, templates, variable groups, service connections, environments with approvals, and deploying to AWS from Azure DevOps.
- Deployment strategies: recreate, rolling, blue/green, canary, feature flags.
- Database migrations inside pipelines without downtime.
- Rollback and roll-forward, and release notes.
- Two complete examples: a .NET + React app built into a Docker image, pushed to ECR and deployed to ECS; and a Terraform plan/apply pipeline with manual approval.

## Table of contents

1. [Why CI/CD](#1-why-cicd)
2. [CI vs continuous delivery vs continuous deployment](#2-ci-vs-continuous-delivery-vs-continuous-deployment)
3. [Pipeline stages](#3-pipeline-stages)
4. [Artifacts and versioning](#4-artifacts-and-versioning)
5. [Branching strategies and PR checks](#5-branching-strategies-and-pr-checks)
6. [GitHub Actions in depth](#6-github-actions-in-depth)
7. [OIDC: pipelines that access AWS without keys](#7-oidc-pipelines-that-access-aws-without-keys)
8. [Azure DevOps Pipelines in depth](#8-azure-devops-pipelines-in-depth)
9. [Deploying to AWS from Azure DevOps](#9-deploying-to-aws-from-azure-devops)
10. [Deployment strategies](#10-deployment-strategies)
11. [Database migrations in pipelines](#11-database-migrations-in-pipelines)
12. [Rollback and roll-forward](#12-rollback-and-roll-forward)
13. [Release notes and changelogs](#13-release-notes-and-changelogs)
14. [Pipeline security and supply chain](#14-pipeline-security-and-supply-chain)
15. [Full example 1: .NET + React -> Docker -> ECR -> ECS](#15-full-example-1-net--react---docker---ecr---ecs)
16. [Full example 2: Terraform plan/apply with manual approval](#16-full-example-2-terraform-planapply-with-manual-approval)
17. [Common mistakes](#17-common-mistakes)
18. [Key takeaways](#key-takeaways)
19. [Interview questions](#interview-questions)

---

## 1. Why CI/CD

Picture a release without automation. Someone pulls the latest code, builds it on their laptop, runs some tests (maybe), creates a zip or Docker image, logs into a server or the AWS console, and deploys it. Problems:

- "Works on my machine": the laptop has a different SDK, a different `node_modules`, or uncommitted changes.
- Tests are skipped when people are in a hurry.
- Nobody knows exactly which commit is in production.
- Releases are rare and big, so each one is scary, and when something breaks it is hard to find which of 80 changes caused it.
- Only one or two people know how to deploy.

A **pipeline** is an automated sequence of steps that takes a code change from a commit to a running deployment. It runs on a clean machine every time, runs the same checks every time, and records everything.

The core idea behind CI/CD: **make releasing small changes so cheap and safe that you do it often.** Small changes are easier to review, test, debug and roll back.

---

## 2. CI vs continuous delivery vs continuous deployment

These three terms are often mixed up. Interviewers ask about them.

**Continuous Integration (CI)**: developers merge small changes into the main branch often (at least daily), and every change is automatically built and tested. The goal is to find integration problems within minutes, not at the end of a sprint.

**Continuous Delivery (CD)**: every change that passes CI is automatically packaged and deployed to test/staging environments, so it is *always ready* to go to production. The final step to production is a **human decision** (a button or an approval).

**Continuous Deployment**: like continuous delivery, but there is no human step. Every change that passes all automated checks goes to production automatically.

```
                  CI                         Continuous Delivery         Continuous Deployment
          +----------------+          +------------------------+      (same, but no manual gate)
 commit ->| build, unit    |--> image | deploy dev -> deploy   | --> [approve] --> prod
          | test, lint,    |          | test/UAT -> integration|
          | scan           |          | and smoke tests        | --> prod automatically
          +----------------+          +------------------------+
```

| | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Automated build and test | Yes | Yes | Yes |
| Automated deploy to non-prod | Not necessarily | Yes | Yes |
| Production release | Manual | One click / approval | Automatic |
| Needs | Good tests, small merges | Plus reliable deployment automation | Plus excellent tests, monitoring, fast rollback, feature flags |

Most teams that own UAT and production releases (often with change-approval rules or client sign-off) practise **continuous delivery**: automatic up to UAT, an approval gate for production.

---

## 3. Pipeline stages

A typical pipeline for a containerised web app:

```
 +-------+   +------+   +------+   +---------+   +-------+   +------+   +--------+   +-------+
 |Restore|-->|Build |-->| Lint |-->|  Unit   |-->|Security|->| Build|-->|  Push  |-->|Deploy |
 |deps   |   |      |   |format|   |  tests  |   | scans |   | image|   | to ECR |   |  dev  |
 +-------+   +------+   +------+   +---------+   +-------+   +------+   +--------+   +-------+
                                                                                          |
     +----------------------------------------------------------------------------------+
     v
 +--------+   +-------------+   +---------+   +----------+   +---------+   +--------+
 | Smoke  |-->| Integration |-->| Deploy  |-->| Approval |-->| Deploy  |-->| Smoke  |
 | test   |   | / E2E tests |   |  UAT    |   |  gate    |   |  prod   |   | test   |
 +--------+   +-------------+   +---------+   +----------+   +---------+   +--------+
```

What each stage does and why:

| Stage | What | Why |
|---|---|---|
| **Restore** | `dotnet restore`, `npm ci` | Get exact dependency versions from lock files. `npm ci` (not `npm install`) fails if `package-lock.json` is out of sync. |
| **Build** | `dotnet build -c Release`, `npm run build` | Compile errors fail fast. Treat warnings as errors if your team's rule is "no warnings". |
| **Lint / format** | `dotnet format --verify-no-changes`, `eslint`, `prettier --check` | Consistent code, catches bugs like unused variables. Cheap, so it runs early. |
| **Unit tests** | `dotnet test`, `jest` | Fast feedback on logic. Publish results and coverage to the pipeline UI. |
| **Security scans** | Dependency scan (`npm audit`, `dotnet list package --vulnerable`, Dependabot, Snyk), static analysis (SAST: CodeQL, SonarQube, Veracode), secret scanning (gitleaks) | Catch known vulnerable packages and leaked secrets before they ship. |
| **Build image** | `docker build` (multi-stage) | Package the app with its runtime. The image is the **artifact**. |
| **Image scan** | Trivy, ECR scanning, Grype | Catch OS-level vulnerabilities in the base image. |
| **Push** | `docker push` to ECR with a unique tag | Store the artifact where every environment can pull it. |
| **Deploy** | Update the ECS service, Kubernetes deployment, etc. | Roll out the new version. |
| **Smoke test** | `curl /health`, a few key requests | Prove the deployment is alive before declaring success. |
| **Integration / E2E** | API tests, Playwright/Selenium against the deployed environment | Test real wiring: database, auth, other services. |
| **Approval gate** | A named person approves | Human control over production (change management, timing). |

**Fail fast**: order stages from cheapest and most likely to fail (lint, unit tests) to most expensive (E2E). Run independent things in parallel.

**CI pipeline vs CD pipeline**: many teams use one pipeline with stages. Others split them: a CI pipeline runs on every PR and push and produces an artifact; a CD pipeline (triggered by the CI pipeline finishing on `main`) deploys it. Either is fine; what matters is that the deploy uses the artifact CI produced.

---

## 4. Artifacts and versioning

### 4.1 Build once, deploy many

An **artifact** is the output of the build that gets deployed: a Docker image, a zip of published files, a NuGet/npm package, a Terraform plan file.

The most important rule: **build the artifact once and promote that same artifact through every environment.** Do not rebuild for UAT and again for prod. Each rebuild can produce something different (a dependency released a new patch version in between, a base image changed), so prod would run something you never tested.

```
                 build once
 commit abc123 ------------> image acme-app:1.4.2  (digest sha256:9f2c...)
                                   |
                  +----------------+----------------+
                  v                v                v
                 dev              UAT              prod
         (same image, different configuration: env vars, secrets)
```

What changes between environments is **configuration**, not the artifact: environment variables, secrets, feature flags, scaling. This is one of the "12-factor app" principles: store config in the environment.

### 4.2 How to tag images

| Tag style | Example | Notes |
|---|---|---|
| Git commit SHA | `acme-app:3f43cd9` | Unique and traceable to exact code. Great default. |
| Semantic version | `acme-app:1.4.2` | Human-friendly, good for release notes. Needs a versioning process. |
| Build number | `acme-app:20261209.3` | Traceable to a pipeline run. |
| Combination | `acme-app:1.4.2-3f43cd9` | Both readable and traceable. |
| `latest` | `acme-app:latest` | **Do not deploy with it.** It moves, so you cannot tell what is running or roll back reliably. |

Even better than a tag is the **digest** (`acme-app@sha256:9f2c...`), the content hash of the image. A tag can be moved to another image unless the repository is immutable; a digest can never change. Turn on **tag immutability** in ECR.

Also add **labels** to the image so anyone can trace it back:

```dockerfile
LABEL org.opencontainers.image.revision=$GIT_SHA \
      org.opencontainers.image.source="https://dev.azure.com/acme/web/_git/web" \
      org.opencontainers.image.version=$VERSION
```

And expose the version in the running app (for example a `/version` endpoint or a response header), so you can confirm which version an environment runs.

### 4.3 Semantic versioning

**SemVer**: `MAJOR.MINOR.PATCH`. Increase MAJOR for breaking changes, MINOR for new features that are backwards compatible, PATCH for bug fixes. Tools can calculate it automatically from Git history: **GitVersion** (popular in .NET), **semantic-release** and **release-please** (based on Conventional Commits, see section 13), or **MinVer** (from Git tags).

### 4.4 Other artifact types

- **Pipeline artifacts** (GitHub `actions/upload-artifact`, Azure DevOps `publish`): files passed between jobs or stages in the same run, such as test results, a Terraform plan, or a published zip. They expire after a retention period.
- **Package feeds**: Azure Artifacts, GitHub Packages, AWS CodeArtifact for NuGet/npm packages shared between teams.
- **Container registries**: ECR, GitHub Container Registry (ghcr.io), Azure Container Registry, Docker Hub.

---

## 5. Branching strategies and PR checks

A **branching strategy** is the team's agreement about how branches are created and merged. It strongly affects how easy CI/CD is.

### 5.1 Trunk-based development

Everyone works on short-lived branches (hours to a couple of days) off `main` (the **trunk**) and merges back through small pull requests. `main` is always releasable. Unfinished features are hidden behind **feature flags** rather than kept on long branches. Releases are made from `main` (optionally by tagging or by a short release branch).

```
main  o---o---o---o---o---o---o---o---o--->   (always deployable)
       \ /     \ /     \   /   \ /
        o       o       o-o     o        short-lived feature branches
```

Pros: small merges, few conflicts, true CI, fits continuous delivery. The DORA research links trunk-based development with higher delivery performance.
Cons: needs good automated tests and discipline; needs feature flags for big features.

### 5.2 GitFlow

Long-lived `develop` and `main` branches, plus `feature/*`, `release/*` and `hotfix/*` branches. Features merge to `develop`; a `release/x.y` branch is cut for stabilisation, then merged to `main` and tagged; hotfixes branch from `main` and merge back into both.

```
main     o-----------------o---------------o------>   (tags: 1.0, 1.1)
          \               / \             /
release    \        o----o   \     o-----o
            \      /          \   /
develop  o---o---o---o---o-----o-o---o---o---->
              \ /     \     /
feature        o       o---o
```

Pros: clear structure for scheduled releases and supporting several versions; familiar in many enterprise teams.
Cons: long-lived branches drift apart, big painful merges, slow feedback, harder to do real CI. The author of GitFlow himself later suggested simpler flows for continuously delivered web apps.

### 5.3 GitHub flow and release branches

**GitHub flow**: one `main` branch plus short feature branches and PRs; deploy from `main`. It is basically trunk-based development with PRs. Many teams that use a `develop` branch as their default (merging there, and releasing by promoting builds of `develop`) are effectively doing GitHub flow with a different branch name.

**Release branches** (`release/2026.12`) can be added to trunk-based development when you need to stabilise or hotfix an older release while `main` moves on.

| | Trunk-based / GitHub flow | GitFlow |
|---|---|---|
| Branch lifetime | Hours to days | Weeks (develop, release) |
| Release cadence | Any time, often | Scheduled |
| Merge pain | Low | High |
| Needs feature flags | Yes, for big features | Less |
| Best for | Web apps and services with CD | Versioned products, several supported versions |

### 5.4 Pull request checks (branch protection)

Protect the main branch so that changes only enter through PRs that pass checks:

- **Required status checks**: the CI pipeline must pass (build, tests, lint, scans). On GitHub: branch protection rules or rulesets. On Azure Repos: **branch policies** with **build validation**.
- **Required reviewers**: at least one or two approvals; code owners for sensitive folders (`CODEOWNERS` file on GitHub; "automatically included reviewers" by path on Azure Repos).
- **Linked work items** (Azure DevOps) for traceability.
- **Comment resolution**: all review comments resolved.
- **Up to date with target branch** or a merge queue, so the tested result is what gets merged.
- **No direct pushes**, no force pushes on protected branches.
- **Squash merge** (optional) keeps history clean: one commit per PR.

Keep PR checks **fast** (aim for under 10 minutes). Slow checks push people to batch changes, which defeats CI.


---

## 6. GitHub Actions in depth

**GitHub Actions** is GitHub's built-in CI/CD system. Pipelines are YAML files in `.github/workflows/` of the repository.

### 6.1 Vocabulary

| Term | Meaning |
|---|---|
| **Workflow** | One YAML file in `.github/workflows/`. An automated process started by events. |
| **Event / trigger** | What starts a workflow: `push`, `pull_request`, `workflow_dispatch` (manual button), `schedule` (cron), `release`, `workflow_call` (called by another workflow), and many more. |
| **Job** | A set of steps that runs on one runner. Jobs run **in parallel** by default; `needs:` makes one wait for another. |
| **Step** | One command (`run:`) or one action (`uses:`) inside a job. Steps in a job run in order and share the same machine and file system. |
| **Action** | A reusable step published in a repo, e.g. `actions/checkout@v5`. |
| **Runner** | The machine that runs a job. GitHub-hosted (fresh VM each job: `ubuntu-latest`, `windows-latest`, `macos-latest`, ARM runners such as `ubuntu-24.04-arm`, and paid larger runners) or **self-hosted** (your own machine or a pod in your cluster). |
| **Context** | Data available in expressions: `github`, `env`, `vars`, `secrets`, `matrix`, `steps`, `needs`, `inputs`, `runner`. |
| **Expression** | `${{ ... }}` evaluated by GitHub before or during the run. |

### 6.2 A first workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read           # least privilege for the GITHUB_TOKEN

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '10.0.x'

      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release --logger trx --results-directory TestResults
```

What happens on a push to `main`: GitHub creates a fresh Ubuntu VM, checks out the commit, installs the .NET 10 SDK, restores, builds and tests. Each `run:` is a shell command (bash on Linux). If any step exits with a non-zero code, the job fails and later steps are skipped.

Note on action versions: the examples use major-version tags that were current in 2025-2026 (`checkout@v5`, `setup-node@v5`, `setup-dotnet@v5`, `configure-aws-credentials@v5`). Check each action's README for the latest major version. For security, many teams pin to a full commit SHA instead (section 14).

### 6.3 Triggers in more detail

```yaml
on:
  push:
    branches: [main, 'release/**']
    tags: ['v*']
    paths-ignore: ['docs/**', '**.md']     # skip docs-only changes
  pull_request:
    types: [opened, synchronize, reopened]
    paths: ['src/**', 'tests/**']
  workflow_dispatch:                        # "Run workflow" button
    inputs:
      environment:
        type: choice
        options: [dev, uat, prod]
        default: dev
  schedule:
    - cron: '0 2 * * 1-5'                   # 02:00 UTC on weekdays (cron is always UTC)
```

`pull_request` runs the workflow on the merge result of the PR branch into the target branch. For PRs from forks, secrets are not available (a safety feature). Avoid `pull_request_target` unless you understand it: it runs with secrets in the context of the base repository, and checking out the PR's code inside it is a well-known way to leak secrets.

### 6.4 Jobs, dependencies and outputs

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tag }}
    steps:
      - uses: actions/checkout@v5
      - id: meta
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

  deploy-dev:
    needs: build                       # waits for build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.image_tag }}"

  e2e:
    needs: deploy-dev
    if: github.ref == 'refs/heads/main'   # conditional job
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running E2E"
```

- A step writes `name=value` lines to the file in `$GITHUB_OUTPUT` to create step outputs.
- The job lists step outputs under `outputs:` to make them available to other jobs through `needs.<job>.outputs.<name>`.
- `${GITHUB_SHA::7}` is bash for "first 7 characters" of the commit SHA.
- `if:` supports functions like `success()`, `failure()`, `always()`, `cancelled()`, `contains()`, `startsWith()`.

```
     build
       |
   deploy-dev
       |
      e2e
```

### 6.5 Environment variables, variables and secrets

```yaml
env:                                  # workflow-level
  AWS_REGION: eu-west-2

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      SERVICE: app                    # job-level
    steps:
      - run: echo "Deploying $SERVICE to $AWS_REGION in ${{ vars.ENVIRONMENT_NAME }}"
      - run: ./notify.sh
        env:
          WEBHOOK_URL: ${{ secrets.TEAMS_WEBHOOK_URL }}   # step-level, secret
```

- **Secrets** (Settings -> Secrets and variables -> Actions) are encrypted. They are masked in logs (`***`). They can be set at organization, repository or environment level.
- **Variables** (`vars.NAME`) are for non-secret configuration, also at organization, repository or environment level.
- Never `echo` a secret, and avoid passing secrets on command lines (they can appear in process lists). Pass them as environment variables.
- `GITHUB_TOKEN` is an automatic, short-lived token for the repository. Control what it can do with `permissions:`.

### 6.6 Matrix builds

A **matrix** runs the same job for every combination of values, in parallel.

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false          # let other combinations finish if one fails
      max-parallel: 4
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [22, 24]
        include:
          - os: ubuntu-latest
            node: 24
            coverage: true      # extra variable for one combination
        exclude:
          - os: windows-latest
            node: 22
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm test -- ${{ matrix.coverage && '--coverage' || '' }}
```

This produces three jobs: ubuntu/22, ubuntu/24 (with coverage), windows/24. Matrices are also handy for deploying the same thing to several regions or building several services in a monorepo.

### 6.7 Caching

Each job starts on a clean VM, so dependencies are downloaded every time unless you cache them.

```yaml
- uses: actions/setup-node@v5
  with:
    node-version: 24
    cache: npm                          # caches ~/.npm keyed on package-lock.json

- uses: actions/setup-dotnet@v5
  with:
    dotnet-version: '10.0.x'
    cache: true                         # needs packages.lock.json (RestorePackagesWithLockFile)
    cache-dependency-path: '**/packages.lock.json'

# Generic cache for anything else
- uses: actions/cache@v4
  with:
    path: ~/.nuget/packages
    key: nuget-${{ runner.os }}-${{ hashFiles('**/*.csproj', '**/Directory.Packages.props') }}
    restore-keys: |
      nuget-${{ runner.os }}-
```

How caching works: the **key** is a string, usually including a hash of the lock files. If the exact key exists, the cache is restored (a "hit"). If not, `restore-keys` prefixes are tried for a partial match, and at the end of the job a new cache is saved under the exact key. When dependencies change, the hash changes, so you get a fresh cache.

Docker layer caching with Buildx and the GitHub Actions cache backend:

```yaml
- uses: docker/setup-buildx-action@v3
- uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: ${{ env.IMAGE }}:${{ github.sha }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### 6.8 Artifacts between jobs

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: test-results
    path: TestResults/
    retention-days: 7

# in a later job
- uses: actions/download-artifact@v4
  with:
    name: test-results
```

Use artifacts for files (test reports, plan files, build outputs). Use the container registry for images.

### 6.9 Environments, approvals and protection rules

An **environment** (Settings -> Environments) represents a deployment target such as `dev`, `uat`, `prod`. A job that references an environment:

```yaml
jobs:
  deploy-prod:
    runs-on: ubuntu-latest
    environment:
      name: prod
      url: https://app.example.com
    steps:
      - run: echo "deploying"
```

Environments give you:

- **Required reviewers**: the job pauses until one of the listed people or teams approves. Reviewers see the run and the commits.
- **Wait timer**: a delay before the job can start.
- **Deployment branches and tags**: only `main` (or tags `v*`) may deploy to `prod`.
- **Environment secrets and variables**: e.g. a different `AWS_ROLE_ARN` per environment, only available to jobs that target that environment (and only after approval).
- **Deployment history**: GitHub shows what was deployed where and when.
- **Custom protection rules** through GitHub Apps (for example checking a change ticket).

Plan note: environments with protection rules are available for public repositories on all plans; for private repositories, environment secrets and branch rules need a paid plan, and required reviewers need GitHub Enterprise (check GitHub's current plan comparison).

```
  build --> deploy-dev --> deploy-uat --> [ waiting for review: prod ] --> deploy-prod
                                               approver clicks "Approve and deploy"
```

### 6.10 Concurrency

Stop two deployments to the same environment from running at once, and cancel outdated PR runs:

```yaml
concurrency:
  group: deploy-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true          # new push to the PR cancels the old run
```

For deployment jobs use `cancel-in-progress: false`, so a deployment is never killed halfway; the newer run waits instead:

```yaml
jobs:
  deploy-prod:
    concurrency:
      group: deploy-prod
      cancel-in-progress: false
```

### 6.11 Reusable workflows and composite actions

Two ways to avoid copy-pasting YAML.

**Reusable workflow**: a whole workflow (with jobs) that other workflows call.

```yaml
# .github/workflows/deploy-ecs.yml  (the reusable one)
name: Deploy to ECS
on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true
      image:
        type: string
        required: true
    secrets:
      AWS_ROLE_ARN:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    permissions:
      id-token: write
      contents: read
    steps:
      - run: echo "Deploying ${{ inputs.image }} to ${{ inputs.environment }}"
```

```yaml
# caller
jobs:
  deploy-dev:
    uses: ./.github/workflows/deploy-ecs.yml           # same repo
    # or: uses: acme/platform-workflows/.github/workflows/deploy-ecs.yml@v2
    with:
      environment: dev
      image: ${{ needs.build.outputs.image }}
    secrets: inherit                                   # pass the caller's secrets
```

**Composite action**: a group of steps packaged as one step, in a folder with an `action.yml`.

```yaml
# .github/actions/setup-app/action.yml
name: Setup app toolchain
description: Install .NET and Node with caching
runs:
  using: composite
  steps:
    - uses: actions/setup-dotnet@v5
      with:
        dotnet-version: '10.0.x'
    - uses: actions/setup-node@v5
      with:
        node-version: 24
        cache: npm
        cache-dependency-path: src/Web/package-lock.json
```

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: ./.github/actions/setup-app
```

| | Reusable workflow | Composite action |
|---|---|---|
| Contains | Jobs (with runners, environments) | Steps only |
| Called at | Job level (`jobs.x.uses`) | Step level (`steps[].uses`) |
| Can use environments/approvals | Yes | No (runs inside the caller's job) |
| Good for | Standard "deploy to ECS" or "terraform plan/apply" process across many repos | Shared setup steps |

### 6.12 Useful extras

- **Job summary**: write Markdown to `$GITHUB_STEP_SUMMARY` and it shows on the run page (great for plan summaries and test results).
- **Annotations**: `echo "::warning file=app.js,line=1::Something odd"` shows in the PR diff.
- **Masking**: `echo "::add-mask::$VALUE"` hides a dynamic value in logs.
- **Status badges** for READMEs.
- **Dependabot** opens PRs for outdated dependencies and vulnerable packages, and can update action versions too.
- **`act`** runs workflows locally for quick testing (not identical to GitHub's runners).

---

## 7. OIDC: pipelines that access AWS without keys

### 7.1 The problem with access keys

The old way to let a pipeline deploy to AWS: create an IAM user, generate an access key, store `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as pipeline secrets. Problems: the keys never expire, they must be rotated by hand, anyone who can edit a pipeline might print them, and if they leak an attacker has permanent access.

### 7.2 How OIDC works

**OpenID Connect (OIDC)** is an identity standard built on OAuth 2.0. In this setting it lets the CI system prove "I am a job from repository X on branch Y" with a short-lived signed token, and AWS exchanges that for temporary credentials.

Analogy: instead of giving the pipeline a permanent house key, the pipeline shows a fresh ID badge, signed by GitHub, at the door each time. AWS checks the signature and the details on the badge and hands out a visitor pass that expires in an hour.

```
 GitHub Actions job                       GitHub OIDC provider              AWS STS / IAM
 ------------------                       --------------------              -------------
 1. request ID token  ------------------> (signs a JWT with claims:
    (needs id-token: write)                iss, aud=sts.amazonaws.com,
                      <------------------  sub=repo:acme/web:environment:prod)
 2. AssumeRoleWithWebIdentity(role, token) ---------------------------------> 3. verify signature
                                                                                 against the provider's
                                                                                 public keys; check aud
                                                                                 and sub against the
                                                                                 role's trust policy
 4. temporary credentials (1 hour)  <---------------------------------------
 5. aws ecs update-service ...
```

A **JWT** (JSON Web Token) is a signed JSON document. The interesting **claims** (fields) are:

- `iss` (issuer): `https://token.actions.githubusercontent.com`
- `aud` (audience): `sts.amazonaws.com`
- `sub` (subject): describes the job, for example:
  - `repo:acme/web:ref:refs/heads/main` (a push to main)
  - `repo:acme/web:pull_request` (a PR run)
  - `repo:acme/web:environment:prod` (a job that uses the `prod` environment)

### 7.3 AWS side (Terraform)

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  # thumbprint_list is optional in recent AWS provider versions; AWS validates
  # GitHub's certificate using its own trusted CAs.
}

data "aws_iam_policy_document" "github_deploy_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    # Only jobs of this repo that target the prod environment
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:acme/web:environment:prod"]
    }
  }
}

resource "aws_iam_role" "github_deploy_prod" {
  name               = "github-deploy-prod"
  assume_role_policy = data.aws_iam_policy_document.github_deploy_trust.json
  max_session_duration = 3600
}
```

The `sub` condition is the security boundary. **Never** use a wildcard like `repo:acme/*` or omit the `sub` condition: that would let any repository (or, in the worst case, any GitHub user) assume your role. Scope each role tightly:

| Role | Trust `sub` | Permissions |
|---|---|---|
| `github-ci-readonly` | `repo:acme/web:pull_request` | Read-only (e.g. terraform plan) |
| `github-deploy-dev` | `repo:acme/web:environment:dev` | Push to ECR, update the dev ECS service |
| `github-deploy-prod` | `repo:acme/web:environment:prod` | Update the prod ECS service only |

Because the `prod` environment requires approval and only allows the `main` branch, only an approved job from `main` can ever get prod credentials.

### 7.4 GitHub side

```yaml
permissions:
  id-token: write     # allow the job to request an OIDC token
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod
    steps:
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy-prod
          aws-region: eu-west-2
      - run: aws sts get-caller-identity
```

Output:

```
{
    "UserId": "AROA...:GitHubActions",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/github-deploy-prod/GitHubActions"
}
```

Typical errors:

- `Could not load credentials from any providers` or `Credentials could not be loaded`: you forgot `permissions: id-token: write`.
- `Not authorized to perform sts:AssumeRoleWithWebIdentity`: the `sub` or `aud` in the token does not match the trust policy. The most common cause is that the job uses an environment (so `sub` ends in `:environment:prod`) but the policy expects `:ref:refs/heads/main`, or the other way round.


---

## 8. Azure DevOps Pipelines in depth

**Azure Pipelines** is the CI/CD part of Azure DevOps. It works with Azure Repos, GitHub and other Git hosts, and can deploy anywhere, including AWS. There are two kinds:

- **Classic pipelines**: build and release pipelines designed in the web UI. Older, still common in existing projects.
- **YAML pipelines**: defined in a YAML file in the repository (usually `azure-pipelines.yml`). Versioned with the code and reviewed in PRs. **Use YAML for anything new.**

### 8.1 Vocabulary and hierarchy

```
Pipeline
 +-- Stage   (e.g. Build, DeployDev, DeployProd)        runs sequentially by default
      +-- Job  (runs on one agent)                      jobs in a stage run in parallel by default
           +-- Step  (task or script)                   steps run in order
```

| Term | Meaning |
|---|---|
| **Stage** | A major phase. Each stage can have conditions, approvals (via environments) and dependencies. |
| **Job** | Steps that run on one agent. Types: regular `job`, `deployment` job (targets an environment), and agentless (`pool: server`) jobs. |
| **Step** | A `script`/`bash`/`pwsh` command or a **task** (a packaged step like `DotNetCoreCLI@2`, `Docker@2`, `PublishTestResults@2`). |
| **Agent** | The machine that runs a job. **Microsoft-hosted** (`vmImage: ubuntu-latest`, fresh VM each job), **self-hosted** (your machine), or a **scale set / Managed DevOps Pool** (auto-scaled self-hosted agents in Azure). |
| **Pool** | A group of agents. |
| **Service connection** | Stored, permission-controlled credentials to an external system (Azure, AWS, Docker registry, Kubernetes, GitHub). |
| **Environment** | A named deployment target with approvals, checks and deployment history. |
| **Variable group** | Shared set of variables (optionally linked to Azure Key Vault) used by many pipelines. |
| **Library** | The UI area that holds variable groups and secure files. |

### 8.2 A first YAML pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include: [develop, main]
  paths:
    exclude: ['docs/*', '*.md']

pool:
  vmImage: ubuntu-latest

variables:
  buildConfiguration: Release

steps:
  - task: UseDotNet@2
    inputs:
      packageType: sdk
      version: 10.0.x

  - script: dotnet restore
    displayName: Restore

  - script: dotnet build --no-restore -c $(buildConfiguration)
    displayName: Build

  - task: DotNetCoreCLI@2
    displayName: Test
    inputs:
      command: test
      projects: '**/*Tests.csproj'
      arguments: '--no-build -c $(buildConfiguration) --collect "XPlat Code Coverage"'
      publishTestResults: true
```

Create the pipeline in the UI (Pipelines -> New pipeline -> pick the repo -> "Existing Azure Pipelines YAML file"). From then on, the YAML in the repo is the definition.

### 8.3 Triggers and PR validation

- `trigger:` = **CI trigger**, runs on pushes to the listed branches. `trigger: none` disables it.
- `pr:` = PR trigger, **but only for GitHub and Bitbucket repositories**. For **Azure Repos**, the `pr:` keyword is ignored; instead you add the pipeline as **Build validation** in the target branch's **branch policy** (Repos -> Branches -> `...` -> Branch policies). That is also where you require reviewers, linked work items and comment resolution.
- `schedules:` = cron schedules (UTC), e.g. nightly drift checks.
- `resources.pipelines` = trigger this pipeline when another pipeline completes (classic CI -> CD chaining).

```yaml
schedules:
  - cron: '0 2 * * 1-5'
    displayName: Nightly
    branches:
      include: [develop]
    always: true        # run even if there were no code changes
```

### 8.4 Stages, jobs, dependencies and conditions

```yaml
stages:
  - stage: Build
    jobs:
      - job: Backend
        steps:
          - script: dotnet build
      - job: Frontend                   # runs in parallel with Backend
        steps:
          - script: npm ci && npm run build

  - stage: DeployDev
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - job: Deploy
        steps:
          - script: echo deploy dev

  - stage: DeployProd
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - job: Deploy
        steps:
          - script: echo deploy prod
```

Common predefined variables: `Build.SourceBranch` (`refs/heads/develop`), `Build.SourceBranchName` (`develop`), `Build.SourceVersion` (commit SHA), `Build.BuildId`, `Build.BuildNumber`, `Build.Reason` (`IndividualCI`, `PullRequest`, `Schedule`, `Manual`), `Pipeline.Workspace`, `Build.ArtifactStagingDirectory`, `System.AccessToken`.

Set the run name / build number format at the top:

```yaml
name: $(Date:yyyyMMdd)$(Rev:.r)      # e.g. 20261209.3
```

### 8.5 Variables: three syntaxes

This confuses everyone at first. Azure Pipelines has three ways to reference variables, evaluated at different times:

| Syntax | Name | When evaluated | Typical use |
|---|---|---|---|
| `${{ variables.name }}` / `${{ parameters.name }}` | Template expression | When the YAML is **compiled**, before the run starts | Template parameters, conditional insertion of steps, loops |
| `$(name)` | Macro | At **runtime**, just before a task runs | Task inputs and scripts |
| `$[ variables.name ]` | Runtime expression | At runtime, for variable values and conditions | Reading output variables from other jobs |

In scripts, variables also appear as **environment variables** in upper case with dots replaced by underscores: `buildConfiguration` -> `$BUILDCONFIGURATION`, `Build.SourceVersion` -> `$BUILD_SOURCEVERSION`.

**Secret variables are not** automatically exposed as environment variables. You must map them explicitly:

```yaml
- script: ./deploy.sh
  env:
    DB_PASSWORD: $(dbPassword)     # secret mapped on purpose
```

Setting a variable from a script, and passing it to another job or stage:

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - bash: |
              TAG="$(Build.BuildNumber)-${BUILD_SOURCEVERSION:0:7}"
              echo "##vso[task.setvariable variable=imageTag;isOutput=true]$TAG"
            name: setTag                        # the step name is needed to reference outputs

  - stage: Deploy
    dependsOn: Build
    variables:
      imageTag: $[ stageDependencies.Build.BuildJob.outputs['setTag.imageTag'] ]
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploying $(imageTag)"
```

Within the same stage, another job reads it with `$[ dependencies.BuildJob.outputs['setTag.imageTag'] ]`. For a **deployment job**, the path includes the job name twice because of the lifecycle hook, e.g. `outputs['DeployJob.setTag.imageTag']` - a common stumbling block.

`##vso[...]` lines are **logging commands**: special text that the agent reads from your script's output. Others: `##vso[task.logissue type=warning]message`, `##vso[build.addbuildtag]v1.4.2`, `##vso[task.complete result=SucceededWithIssues;]`.

### 8.6 Variable groups and Key Vault

A **variable group** (Pipelines -> Library) holds variables shared by many pipelines, e.g. `aws-dev` with `AWS_REGION`, `ECS_CLUSTER`. Mark values as secret with the lock icon. A group can also be **linked to Azure Key Vault**, so secrets come from the vault at runtime.

```yaml
variables:
  - group: app-common
  - group: aws-dev
  - name: buildConfiguration
    value: Release
```

When you mix groups and single variables, you must use the list form (`- name:` / `- group:`), as above.

Protect variable groups with **pipeline permissions** (only listed pipelines may use them) and **approvals and checks**, so a random pipeline cannot read prod secrets.

### 8.7 Templates

**Templates** are reusable YAML files. Four kinds: step, job, stage and variable templates, plus **extends** templates.

```yaml
# templates/steps-dotnet-build.yml
parameters:
  - name: configuration
    type: string
    default: Release
  - name: runTests
    type: boolean
    default: true

steps:
  - task: UseDotNet@2
    inputs:
      version: 10.0.x
  - script: dotnet build -c ${{ parameters.configuration }}
    displayName: Build
  - ${{ if eq(parameters.runTests, true) }}:
      - script: dotnet test -c ${{ parameters.configuration }} --no-build
        displayName: Test
```

```yaml
# azure-pipelines.yml
steps:
  - template: templates/steps-dotnet-build.yml
    parameters:
      configuration: Release
      runTests: true
```

A stage template with a loop over environments:

```yaml
# templates/stage-deploy.yml
parameters:
  - name: environment
    type: string
  - name: serviceConnection
    type: string
  - name: dependsOn
    type: object
    default: []

stages:
  - stage: Deploy_${{ parameters.environment }}
    dependsOn: ${{ parameters.dependsOn }}
    jobs:
      - deployment: Deploy
        environment: ${{ parameters.environment }}
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to ${{ parameters.environment }} with ${{ parameters.serviceConnection }}"
```

```yaml
stages:
  - stage: Build
    jobs:
      - job: Build
        steps: [ { script: echo build } ]
  - template: templates/stage-deploy.yml
    parameters: { environment: dev, serviceConnection: aws-dev, dependsOn: [Build] }
  - template: templates/stage-deploy.yml
    parameters: { environment: prod, serviceConnection: aws-prod, dependsOn: [Deploy_dev] }
```

Templates can live in another repository (a shared "pipeline templates" repo):

```yaml
resources:
  repositories:
    - repository: templates
      type: git                     # Azure Repos
      name: Platform/pipeline-templates
      ref: refs/tags/v3.1.0         # pin a version

stages:
  - template: stages/deploy-ecs.yml@templates
    parameters: { environment: dev }
```

**Extends templates** wrap the whole pipeline. Combined with the "Required template" check on an environment or service connection, they enforce that every pipeline deploying to prod goes through the approved template (with its mandatory security scan, for example). This is how platform teams enforce standards.

### 8.8 Service connections

A **service connection** stores credentials to an external system and controls which pipelines may use it (Project settings -> Service connections). Types include Azure Resource Manager (with workload identity federation, no secrets), Docker Registry, Kubernetes, GitHub, generic, and - with the **AWS Toolkit for Azure DevOps** extension - **AWS**.

Each service connection has **security** (who can use and manage it) and **approvals and checks** (the same checks as environments). Put an approval check on `aws-prod`, so even a pipeline that forgot to use an environment cannot deploy to prod without approval.

### 8.9 Environments, deployment jobs, approvals and checks

An **environment** (Pipelines -> Environments) is a deployment target with history. A **deployment job** targets an environment:

```yaml
- stage: DeployProd
  jobs:
    - deployment: DeployWeb
      displayName: Deploy to prod
      environment: prod
      pool:
        vmImage: ubuntu-latest
      strategy:
        runOnce:
          deploy:
            steps:
              - download: current          # artifacts are downloaded automatically in deployment jobs;
                artifact: drop             # this makes it explicit
              - script: echo "deploying"
```

When the pipeline reaches this stage, Azure DevOps evaluates the **checks** configured on the environment (in the UI, Environment -> `...` -> Approvals and checks):

| Check | What it does |
|---|---|
| **Approvals** | Named users/groups must approve; can require a minimum number and prevent the person who triggered the run from approving their own run. Timeout configurable. |
| **Branch control** | Only allow deployments from certain branches (e.g. `refs/heads/main`). |
| **Business hours** | Only deploy in a time window. |
| **Exclusive lock** | Only one run at a time deploys to this environment; others queue. |
| **Required template** | The pipeline must extend an approved template. |
| **Invoke REST API / Azure Function** | Call an external system, e.g. a change-management tool, and wait for "go". |
| **Query Azure Monitor alerts** | Block if alerts are firing. |
| **Evaluate artifact** | Policy checks on container images. |

```
Build stage ---> DeployDev (env: dev, no checks) ---> DeployProd (env: prod)
                                                           |
                                         +-----------------+------------------+
                                         | Checks: approval by "Release Mgrs" |
                                         |         branch = main              |
                                         |         exclusive lock             |
                                         +-----------------+------------------+
                                                           | all passed
                                                           v
                                                    deployment job runs
```

Deployment job strategies: `runOnce` (most common), `rolling` (for VM environments, a few machines at a time) and `canary` (increments). Each has lifecycle hooks: `preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on: failure / success`. For ECS, the rollout itself is done by ECS, so `runOnce` with a script is typical.

### 8.10 Pipeline artifacts

```yaml
# in the build job
- task: DotNetCoreCLI@2
  inputs:
    command: publish
    arguments: '-c Release -o $(Build.ArtifactStagingDirectory)/app'
    publishWebProjects: true
- publish: $(Build.ArtifactStagingDirectory)/app
  artifact: app

# in a later job
- download: current
  artifact: app
# files are now in $(Pipeline.Workspace)/app
```

`publish`/`download` are shortcuts for the `PublishPipelineArtifact@1` / `DownloadPipelineArtifact@2` tasks. For Docker images the "artifact" is the image in the registry; many teams still publish a small file such as `image.json` with the image URI and digest so later stages know exactly what to deploy.

### 8.11 GitHub Actions vs Azure Pipelines quick map

| Concept | GitHub Actions | Azure Pipelines |
|---|---|---|
| File | `.github/workflows/*.yml` | `azure-pipelines.yml` (any path) |
| Phases | jobs (+ `needs`) | stages -> jobs -> steps |
| Reusable step | action (`uses:`) | task (`Task@N`) |
| Reuse | reusable workflows, composite actions | templates, extends |
| Machine | runner | agent |
| Secrets | secrets (org/repo/env) | secret variables, variable groups, Key Vault |
| Deploy targets | environments | environments |
| Approvals | environment required reviewers | environment / service connection checks |
| Cloud credentials | OIDC + `configure-aws-credentials` | service connections (AWS Toolkit) |
| Pass values between jobs | `$GITHUB_OUTPUT` + `needs.x.outputs` | `##vso[task.setvariable ...;isOutput=true]` + `dependencies`/`stageDependencies` |
| PR trigger (Azure Repos) | n/a | branch policy build validation |

---

## 9. Deploying to AWS from Azure DevOps

Your repository and pipelines are in Azure DevOps; your app runs on AWS. This is a common setup and it works well.

### 9.1 The AWS Toolkit for Azure DevOps

Install the free **AWS Toolkit for Azure DevOps** extension from the Visual Studio Marketplace (organization admin). It adds:

- An **AWS service connection** type.
- Tasks such as `AWSShellScript@1` (run a bash script with AWS credentials set), `AWSCLI@1`, `AWSPowerShellModuleScript@1`, `ECRPushImage@1`, `ECRPullImage@1`, `S3Upload@1`, `CloudFormationCreateOrUpdateStack@1`, `LambdaDeployFunction@1`, `SecretsManagerGetSecret@1` and more.

### 9.2 Credentials: options from best to worst

1. **OIDC (federated) service connection.** Newer versions of the AWS Toolkit support an OIDC option on the AWS service connection: Azure DevOps issues a short-lived token for the service connection, and the task exchanges it with `AssumeRoleWithWebIdentity` for a role in your account. In AWS you create an IAM OIDC identity provider for your Azure DevOps organization's token issuer (of the form `https://vstoken.dev.azure.com/<organization-id>`) and a role whose trust policy checks the audience and a subject that identifies the service connection (of the form `sc://<organization>/<project>/<service-connection-name>`). The exact issuer, audience and subject values are shown in the toolkit's documentation and in Azure DevOps when you create the connection; copy them from there rather than typing them from memory.
2. **Access key of a dedicated IAM user that can only assume a role.** The service connection stores the key and an "Assume role ARN". The IAM user has no permissions except `sts:AssumeRole` on the deploy role, which has the real permissions. Rotate the key regularly.
3. **Self-hosted agents running in AWS** (EC2 or ECS) that use their **instance/task role**. No stored credentials at all; the agent itself has an AWS identity. Good when you already run self-hosted agents, and it also gives private network access (e.g. to a private RDS for migrations).
4. Access key with broad permissions stored as a pipeline variable. **Avoid.**

Create one service connection per AWS account/environment (`aws-dev`, `aws-prod`) and put approvals on the prod one.

### 9.3 Example tasks

```yaml
- task: AWSShellScript@1
  displayName: Who am I
  inputs:
    awsCredentials: aws-dev          # service connection name
    regionName: eu-west-2
    scriptType: inline
    inlineScript: |
      aws sts get-caller-identity
      aws ecs list-services --cluster acme-dev-app
```

Building and pushing to ECR can be done with plain Docker commands inside `AWSShellScript@1` (shown in full in section 15), or with the `ECRPushImage@1` task:

```yaml
- task: Docker@2
  displayName: Build image
  inputs:
    command: build
    repository: acme-app
    tags: $(imageTag)
    Dockerfile: Dockerfile
    buildContext: .

- task: ECRPushImage@1
  displayName: Push to ECR
  inputs:
    awsCredentials: aws-shared
    regionName: eu-west-2
    imageSource: imagename
    sourceImageName: acme-app
    sourceImageTag: $(imageTag)
    repositoryName: acme-app
    pushTag: $(imageTag)
```

---

## 10. Deployment strategies

A **deployment strategy** decides how the new version replaces the old one. The trade-off is between speed, cost, risk and complexity.

### 10.1 Recreate

Stop all old instances, then start new ones.

```
v1 v1 v1  ->  (nothing)  ->  v2 v2 v2
```

Simple, but causes **downtime**. Acceptable only for dev, batch jobs, or when two versions must never run together.

### 10.2 Rolling update

Replace instances a few at a time. During the rollout, old and new versions run side by side.

```
t0:  v1 v1 v1 v1
t1:  v2 v1 v1 v1     new task started and healthy, old one drained and stopped
t2:  v2 v2 v1 v1
t3:  v2 v2 v2 v1
t4:  v2 v2 v2 v2
```

This is the **ECS default**. It is controlled by:

- `minimumHealthyPercent` (e.g. 100): never go below this percentage of desired tasks during deployment.
- `maximumPercent` (e.g. 200): how many extra tasks may run temporarily.
- The **deployment circuit breaker** with rollback: if new tasks keep failing to start or failing health checks, ECS stops the deployment and rolls back to the last working version.
- **CloudWatch alarms** on the deployment (`alarms` in the deployment configuration): if, for example, the 5xx alarm fires during deployment, ECS rolls back.

Pros: no extra full environment, no downtime. Cons: two versions serve traffic at once (your API and database must handle that); rollback means rolling back gradually.

### 10.3 Blue/green

Run two complete environments. **Blue** is live; **green** gets the new version. Test green, then switch all traffic at once (at the load balancer or DNS). Keep blue running for a while so you can switch back instantly.

```
            before                    switch                    after
         +----------+             +----------+             +----------+
 users ->|   ALB    |     users ->|   ALB    |     users ->  |   ALB    |
         +----------+             +----------+             +----------+
            |100%                    |    \  test             |100%
         [blue v1]  [green v2]    [blue v1] [green v2]     [blue v1]  [green v2]
                                                           (kept for fast rollback)
```

Pros: instant switch and instant rollback; you can test the new version in production infrastructure before users see it. Cons: double capacity during the deployment; the database is shared, so schema changes must work for both versions.

On ECS: since July 2025, ECS has **built-in blue/green deployments** (deployment strategy `BLUE_GREEN` with a bake time and optional Lambda lifecycle hooks for tests), and later in 2025 added built-in **linear** and **canary** strategies. Before that, blue/green on ECS needed **AWS CodeDeploy**, which still works. Both use two ALB target groups and a listener rule that shifts between them.

### 10.4 Canary

Send a small percentage of traffic to the new version first, watch metrics, then increase.

```
 v2: 5%  ---(watch error rate, latency 10 min)---> 25% ---> 50% ---> 100%
 v1: 95%                                           75%      50%       0%
                    if metrics get worse at any point -> route 100% back to v1
```

The name comes from canaries in coal mines: a small early warning. Pros: limits the blast radius of a bad release to a few users; real production traffic validates it. Cons: needs good metrics and automated analysis; more complex routing. Tools: ECS canary/linear strategies, CodeDeploy, ALB weighted target groups, Argo Rollouts or Flagger on Kubernetes, service meshes.

**Linear** is a canary in equal steps (for example 10% every 5 minutes).

### 10.5 Feature flags

A **feature flag** (feature toggle) is a runtime switch in code:

```csharp
if (await _features.IsEnabledAsync("NewCheckout"))
    return NewCheckout(order);
return OldCheckout(order);
```

Feature flags separate **deploy** (code is in production) from **release** (users see the feature). You can deploy unfinished code safely (flag off), turn a feature on for internal users first, then 10% of customers, then everyone, and turn it off instantly without a deployment if it misbehaves.

Tools: Microsoft.FeatureManagement (.NET) with Azure App Configuration or AWS AppConfig, LaunchDarkly, Unleash, Flagsmith, OpenFeature (a vendor-neutral standard API). The simplest form is a configuration setting such as `Features:EnableNewCheckout` read from appsettings or environment variables.

Risks: old flags pile up and make code hard to follow. Remove flags once a feature is fully released, and keep a list with owners and expiry dates.

### 10.6 Other terms

- **Shadow (dark) launch**: copy real traffic to the new version but discard its responses, to test performance safely.
- **A/B testing**: a product experiment (which variant converts better). Uses similar routing to canary, but the goal is business metrics, not safety.
- **Ring deployment**: release to rings of users: internal staff, then early adopters, then everyone.

### 10.7 Choosing

| Strategy | Downtime | Extra cost | Rollback speed | Complexity | Good for |
|---|---|---|---|---|---|
| Recreate | Yes | None | Slow | Very low | Dev, batch |
| Rolling | No | Small | Medium | Low | Default for most services |
| Blue/green | No | 2x during deploy | Instant | Medium | Critical apps, risky releases |
| Canary | No | Small | Fast | High | High traffic, strong metrics |
| Feature flags | No | None | Instant (toggle) | Medium (in code) | Gradual feature release, trunk-based dev |

---

## 11. Database migrations in pipelines

Code deployments are easy to roll back: run the old image. Database changes are not: you cannot "un-drop" a column. So database changes need special care.

### 11.1 Tools

| Tool | How it works |
|---|---|
| **EF Core migrations** | C# migration classes generated from the model. In pipelines use a **migration bundle** (`dotnet ef migrations bundle`) - a self-contained executable - or an idempotent SQL script (`dotnet ef migrations script --idempotent`). Avoid `Database.Migrate()` at app start-up in multi-instance deployments: several tasks would race to migrate. |
| **SSDT / DACPAC** | A SQL Server Database Project describes the desired schema (declarative). `SqlPackage /Action:Publish` compares the DACPAC with the target database and generates the change script. Pre- and post-deployment scripts handle data. |
| **Flyway / Liquibase** | Versioned SQL scripts (`V1__init.sql`, `V2__add_status.sql`) applied in order and tracked in a history table. Language-neutral. |
| **DbUp** | .NET library that runs embedded SQL scripts in order. |
| **Prisma / Knex / TypeORM migrations** | Node equivalents. |

### 11.2 Where migrations run

A private RDS database is not reachable from GitHub-hosted runners or Microsoft-hosted agents (and it should not be). Options:

1. **Run the migration as a one-off ECS task** in the same VPC, using the new image (or a dedicated migrator image) with a different command:

   ```bash
   aws ecs run-task \
     --cluster acme-prod-app \
     --launch-type FARGATE \
     --task-definition acme-prod-app \
     --network-configuration "awsvpcConfiguration={subnets=[subnet-aaa,subnet-bbb],securityGroups=[sg-task],assignPublicIp=DISABLED}" \
     --overrides '{"containerOverrides":[{"name":"app","command":["./efbundle","--connection","..."]}]}'
   aws ecs wait tasks-stopped --cluster acme-prod-app --tasks <task-arn>
   # then check the container exit code with describe-tasks
   ```

   The task gets the database password from Secrets Manager exactly like the app.
2. **Self-hosted agent/runner inside the VPC** that runs SqlPackage or Flyway directly.
3. **A Lambda function** in the VPC that runs the migration.

### 11.3 Order and the expand/contract pattern

During a rolling or blue/green deployment, the old and new versions of the app run at the same time against **the same database**. So every schema change must be compatible with both versions. The **expand/contract** (also called parallel change) pattern does this:

```
 Release 1 (expand):   add new column "Email2" (nullable). Old code ignores it.
                       New code writes both Email and Email2, reads Email.
 Backfill:             copy existing data into Email2 (batch job or migration).
 Release 2 (switch):   new code reads Email2.
 Release 3 (contract): drop old column "Email" once no running version uses it.
```

Rules of thumb:

- Run **additive, backwards-compatible migrations before deploying the new code** (add tables, add nullable columns, add indexes online).
- Run **destructive changes** (drop column, rename, make NOT NULL) only in a **later** release, after no code uses the old shape.
- **Never rename** a column in one step; add new, copy, switch, drop old.
- Make migrations **idempotent** where possible and test them against a copy of production data volume (a migration that is instant on 1,000 rows may lock a table for 20 minutes on 50 million).
- Take a **snapshot** before risky production migrations (RDS manual snapshot from the pipeline).
- Keep a "roll forward" plan: if a migration breaks, you usually write a new migration that fixes it, rather than running a "down" migration.

Pipeline order:

```
 build -> test -> push image -> [prod approval] -> snapshot DB -> run migrations (expand)
       -> deploy new app version (rolling) -> smoke test -> (later release: contract)
```

---

## 12. Rollback and roll-forward

**Rollback** means returning to the previous working version. **Roll-forward** means fixing the problem with a new release. Both are valid; which is better depends on the situation.

### 12.1 Rolling back an ECS service

Because each release is an immutable image and a task definition revision, rollback is "deploy the previous revision":

```bash
# What is running now?
aws ecs describe-services --cluster acme-prod-app --services app \
  --query "services[0].taskDefinition"
# "arn:aws:ecs:eu-west-2:123456789012:task-definition/acme-prod-app:42"

# Roll back to the previous revision
aws ecs update-service --cluster acme-prod-app --service app \
  --task-definition acme-prod-app:41
aws ecs wait services-stable --cluster acme-prod-app --services app
```

Or re-run the pipeline's deploy stage for the previous build (Azure DevOps lets you re-run a stage of an older run; GitHub lets you re-run an older workflow run's jobs). Re-running the pipeline is better than a manual command, because it keeps the deployment history accurate.

Automatic rollback: the ECS circuit breaker (tasks fail to become healthy) and deployment alarms (metrics get worse) roll back without a human.

### 12.2 When rollback is not enough

- **Database changes**: if the new version ran a destructive migration, the old code may not work. That is why destructive changes are delayed (expand/contract).
- **Data written in a new format** by the new version may not be readable by the old version.
- **External side effects**: emails sent, messages published.
- **Configuration or infrastructure changes** made together with the release: roll those back through Terraform/the pipeline too.

### 12.3 Decision guide during an incident

```
 Bad release detected
        |
        v
 Is the cause obviously the new release? ---no---> investigate (could be traffic, a dependency, infra)
        | yes
        v
 Is rollback safe (no breaking DB change)? ---no---> roll forward with a fix, or turn off the feature flag
        | yes
        v
 Roll back first, debug later. Restore service, then find root cause.
```

"Mitigate first, then investigate" is the key principle. More in the observability guide (incident management).

---

## 13. Release notes and changelogs

**Release notes** tell users and stakeholders what changed. A **changelog** is the running list of changes per version. Automating them saves time and makes them accurate.

### 13.1 Conventional Commits

A commit message convention that tools can read:

```
feat(onboarding): add re-upload of corrected files
fix(api): return 404 for unknown session id
feat!: drop support for v1 API          <- "!" means breaking change
chore(deps): bump Serilog to 4.x
docs: explain local setup
```

Types: `feat` (new feature, MINOR bump), `fix` (bug fix, PATCH bump), `feat!`/`BREAKING CHANGE:` (MAJOR bump), and `chore`, `docs`, `refactor`, `test`, `ci`, `perf` (usually no release by themselves).

Tools that use them: **release-please** (Google; opens a "release PR" that updates the version and `CHANGELOG.md`), **semantic-release** (fully automatic releases on merge), **commitlint** (enforces the format in PRs).

### 13.2 Azure DevOps and GitHub features

- GitHub can **generate release notes** automatically from merged PRs when you create a release (`gh release create v1.4.2 --generate-notes`), grouped by labels.
- Azure DevOps links commits and PRs to **work items**; a pipeline run shows the associated work items and commits since the last run. Teams generate release notes from these with the REST API or Marketplace extensions (e.g. "Generate Release Notes"), producing a Markdown page or wiki entry per release.
- Tag the release in Git (`v1.4.2`) from the pipeline when prod deployment succeeds, so the repo shows exactly what is in prod.

### 13.3 What good release notes contain

- Version, date, environment.
- New features and fixes in user language (not commit hashes).
- Breaking changes and required actions.
- Known issues.
- Links to work items/PRs for engineers.
- Database or config changes and rollback notes for operators.

---

## 14. Pipeline security and supply chain

A pipeline that can deploy to production is a high-value target. **Supply chain security** means protecting everything that goes into your software: dependencies, build tools, the pipeline and the artifacts.

- **No long-lived cloud keys**: OIDC or workload identity (section 7).
- **Least privilege**: `permissions:` in GitHub; per-environment roles; plan roles read-only.
- **Pin third-party actions to a commit SHA** (`uses: some/action@8f4b7f8...`) because tags can be moved by the action's owner or an attacker who compromises their account (this has happened, e.g. the `tj-actions/changed-files` incident in March 2025). Dependabot can keep SHA pins updated.
- **Protect pipeline definitions**: require review for changes to `.github/workflows/` or pipeline templates (CODEOWNERS); in Azure DevOps use required templates and protected resources.
- **Secrets**: in the secret store, never in YAML or code; masked in logs; scoped to environments.
- **Scan everything**: dependencies (SCA), code (SAST), secrets, IaC, container images.
- **SBOM** (Software Bill of Materials): a list of every component in your image, generated by tools such as Syft or `docker buildx build --sbom=true`. It lets you answer "are we affected by this new CVE?" in minutes.
- **Sign images** (Sigstore cosign, AWS Signer with Notation) and verify signatures before deployment.
- **Provenance**: record how and from what source an artifact was built (SLSA framework; GitHub artifact attestations).
- **Ephemeral runners/agents**: a fresh VM per job prevents one job from poisoning the next. Be careful with self-hosted runners on public repositories.
- **Do not run untrusted PR code with secrets** (`pull_request_target` pitfalls; fork PR settings in Azure DevOps).


---

## 15. Full example 1: .NET + React -> Docker -> ECR -> ECS

### 15.1 The setup

The infrastructure (VPC, ALB, ECS cluster and service, RDS, ECR repository) already exists, created with Terraform as in the Terraform guide. Names used below:

| Thing | Value |
|---|---|
| AWS region | `eu-west-2` |
| ECR repository | `acme-app` (shared by all environments) |
| Dev ECS cluster / service / task family | `acme-dev-app` / `app` / `acme-dev-app` |
| Prod ECS cluster / service / task family | `acme-prod-app` / `app` / `acme-prod-app` |
| Container name in the task definition | `app` |

Repository layout:

```
.
+-- src/
|   +-- Acme.Web/                   ASP.NET Core (.NET 10) API + host for the React app
|       +-- Acme.Web.csproj
|       +-- ClientApp/              React + TypeScript (Vite), builds into ../wwwroot
|           +-- package.json
|           +-- package-lock.json
+-- tests/
|   +-- Acme.Web.Tests/             xUnit tests
+-- scripts/
|   +-- deploy-ecs.sh               used by the Azure DevOps pipeline
+-- Acme.sln
+-- Dockerfile
+-- .dockerignore
+-- .github/workflows/              GitHub Actions version
+-- azure-pipelines.yml             Azure DevOps version
```

### 15.2 The Dockerfile (multi-stage)

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Stage 1: build the React front end ----------
FROM node:24-alpine AS web
WORKDIR /src/ClientApp
COPY src/Acme.Web/ClientApp/package.json src/Acme.Web/ClientApp/package-lock.json ./
RUN npm ci
COPY src/Acme.Web/ClientApp/ ./
RUN npm run build            # Vite outputs to ../wwwroot (configured in vite.config.ts)

# ---------- Stage 2: build and publish the .NET app ----------
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY Acme.sln ./
COPY src/Acme.Web/Acme.Web.csproj src/Acme.Web/
RUN dotnet restore src/Acme.Web/Acme.Web.csproj      # cached unless the csproj changes
COPY src/ src/
COPY --from=web /src/wwwroot src/Acme.Web/wwwroot
RUN dotnet publish src/Acme.Web/Acme.Web.csproj -c Release -o /app/publish --no-restore /p:UseAppHost=false

# ---------- Stage 3: small runtime image ----------
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
ARG GIT_SHA=unknown
ARG VERSION=0.0.0
LABEL org.opencontainers.image.revision=$GIT_SHA \
      org.opencontainers.image.version=$VERSION
ENV APP_VERSION=$VERSION \
    ASPNETCORE_HTTP_PORTS=8080
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID                 # non-root user built into the .NET 8+ images
EXPOSE 8080
ENTRYPOINT ["dotnet", "Acme.Web.dll"]
```

Why multi-stage: the SDK and Node images are large (hundreds of MB) and contain compilers. The final image only has the ASP.NET runtime and your published files, so it is smaller and has a smaller attack surface. The order of `COPY` lines matters for layer caching: copying only the project and lock files before `restore`/`npm ci` means dependencies are re-downloaded only when they change.

`.dockerignore` keeps the build context small and stops secrets leaking into the image:

```
**/bin
**/obj
**/node_modules
**/.vs
.git
*.md
**/appsettings.*.local.json
**/.env
```

### 15.3 GitHub Actions version

Prerequisites (one time):

- The OIDC provider and roles in AWS (section 7.3):
  - `github-ecr-push`: trust `repo:acme/web:ref:refs/heads/main`; permissions: `ecr:GetAuthorizationToken` (resource `*`) plus push actions on the `acme-app` repository.
  - `github-deploy-dev`: trust `repo:acme/web:environment:dev`; permissions: `ecs:DescribeTaskDefinition`, `ecs:RegisterTaskDefinition`, `ecs:UpdateService`, `ecs:DescribeServices` and `iam:PassRole` on the task's execution and task roles.
  - `github-deploy-prod`: the same for prod, trust `repo:acme/web:environment:prod`.
- Repository variable `AWS_ECR_PUSH_ROLE_ARN`.
- GitHub environments `dev` and `prod`, each with variables `AWS_DEPLOY_ROLE_ARN`, `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_FAMILY`, `APP_URL`. `prod` has required reviewers and allows only the `main` branch.

`iam:PassRole` is needed because registering a task definition "passes" the execution and task roles to ECS. Without it you get `AccessDeniedException ... iam:PassRole`.

The reusable deploy workflow:

```yaml
# .github/workflows/deploy-ecs.yml
name: deploy-ecs

on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true
      image:
        type: string
        required: true

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: ${{ inputs.environment }}
      url: ${{ vars.APP_URL }}
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    timeout-minutes: 30
    steps:
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: eu-west-2

      - name: Download the latest task definition revision
        run: |
          aws ecs describe-task-definition \
            --task-definition "${{ vars.ECS_TASK_FAMILY }}" \
            --query taskDefinition > task-definition.json

      - name: Put the new image into the task definition
        id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: task-definition.json
          container-name: app
          image: ${{ inputs.image }}

      - name: Register and deploy
        id: deploy
        uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          cluster: ${{ vars.ECS_CLUSTER }}
          service: ${{ vars.ECS_SERVICE }}
          wait-for-service-stability: true
          wait-for-minutes: 15

      - name: Verify the new revision is the one running
        # "stable" can also mean "the circuit breaker rolled back and the OLD version is stable"
        run: |
          STATE=$(aws ecs describe-services --cluster "${{ vars.ECS_CLUSTER }}" --services "${{ vars.ECS_SERVICE }}" \
            --query "services[0].deployments[?taskDefinition=='${{ steps.deploy.outputs.task-definition-arn }}'].rolloutState | [0]" \
            --output text)
          echo "Rollout state: $STATE"
          test "$STATE" = "COMPLETED"

      - name: Smoke test
        run: |
          curl --fail --silent --show-error --retry 10 --retry-delay 6 --retry-all-errors \
            "${{ vars.APP_URL }}/health"
          echo "### Deployed ${{ inputs.image }} to ${{ inputs.environment }}" >> "$GITHUB_STEP_SUMMARY"
```

The main workflow:

```yaml
# .github/workflows/app.yml
name: app

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

env:
  AWS_REGION: eu-west-2
  ECR_REPOSITORY: acme-app

concurrency:
  group: app-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: src/Acme.Web/ClientApp/package-lock.json

      - name: Front end - install, lint, test
        working-directory: src/Acme.Web/ClientApp
        run: |
          npm ci
          npm run lint
          npm test -- --ci

      - uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '10.0.x'

      - name: Back end - restore, format check, build, test
        run: |
          dotnet restore
          dotnet format --verify-no-changes --no-restore
          dotnet build --no-restore -c Release -warnaserror
          dotnet test --no-build -c Release --logger "trx" --results-directory TestResults

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: TestResults/
          retention-days: 7

  build-image:
    needs: test
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    outputs:
      image: ${{ steps.meta.outputs.image }}
    steps:
      - uses: actions/checkout@v5

      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.AWS_ECR_PUSH_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - id: meta
        run: |
          VERSION="1.0.${{ github.run_number }}"
          TAG="${VERSION}-${GITHUB_SHA::7}"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "image=${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:$TAG" >> "$GITHUB_OUTPUT"

      - uses: docker/setup-buildx-action@v3

      - name: Build (load locally for scanning)
        uses: docker/build-push-action@v6
        with:
          context: .
          load: true
          tags: ${{ steps.meta.outputs.image }}
          build-args: |
            GIT_SHA=${{ github.sha }}
            VERSION=${{ steps.meta.outputs.version }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan image (fail on critical vulnerabilities)
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:latest image --exit-code 1 --severity CRITICAL --ignore-unfixed \
            "${{ steps.meta.outputs.image }}"

      - name: Push
        run: docker push "${{ steps.meta.outputs.image }}"

  deploy-dev:
    needs: build-image
    uses: ./.github/workflows/deploy-ecs.yml
    with:
      environment: dev
      image: ${{ needs.build-image.outputs.image }}

  deploy-prod:
    needs: [build-image, deploy-dev]
    uses: ./.github/workflows/deploy-ecs.yml
    with:
      environment: prod               # pauses here for the required reviewers
      image: ${{ needs.build-image.outputs.image }}
```

What you see in the GitHub UI for a push to `main`:

```
 test (3m) --> build-image (4m) --> deploy-dev / deploy (5m) --> deploy-prod / deploy
                                                                  "Waiting for review"
                                                                  [Review deployments]
```

On a pull request, only `test` runs. Notice that dev and prod get **the same image URI**: the image is built once and promoted.

(Pinning `aquasec/trivy:latest` is convenient for a guide; in a real pipeline, pin a specific Trivy version so the scan behaves the same every day.)

### 15.4 Azure DevOps version

Prerequisites:

- AWS Toolkit for Azure DevOps installed; service connections `aws-shared` (can push to ECR), `aws-dev`, `aws-prod` (can deploy to their ECS cluster; same permissions as above). Add an approval check on `aws-prod`.
- Environments `dev` and `prod`; `prod` has an approval check and branch control (`refs/heads/main`).
- Variable groups `app-dev` and `app-prod` with `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_FAMILY`, `APP_URL`.

The deploy script used by both environments:

```bash
#!/usr/bin/env bash
# scripts/deploy-ecs.sh <cluster> <service> <task-family> <image> [container-name]
set -euo pipefail

CLUSTER="$1"; SERVICE="$2"; FAMILY="$3"; IMAGE="$4"; CONTAINER="${5:-app}"

echo "Deploying $IMAGE to $CLUSTER/$SERVICE"

# 1. Latest revision of the family (includes any changes Terraform made)
aws ecs describe-task-definition --task-definition "$FAMILY" --query taskDefinition > current.json

# 2. Swap the image and remove read-only fields that register-task-definition rejects
jq --arg IMG "$IMAGE" --arg C "$CONTAINER" '
  .containerDefinitions |= map(if .name == $C then .image = $IMG else . end)
  | del(.taskDefinitionArn, .revision, .status, .requiresAttributes,
        .compatibilities, .registeredAt, .registeredBy, .deregisteredAt)
' current.json > new.json

# 3. Register the new revision
NEW_ARN=$(aws ecs register-task-definition --cli-input-json file://new.json \
  --query taskDefinition.taskDefinitionArn --output text)
echo "Registered $NEW_ARN"

# 4. Point the service at it (ECS performs a rolling deployment)
aws ecs update-service --cluster "$CLUSTER" --service "$SERVICE" \
  --task-definition "$NEW_ARN" > /dev/null

# 5. Wait (the waiter gives up after about 10 minutes)
aws ecs wait services-stable --cluster "$CLUSTER" --services "$SERVICE"

# 6. Make sure the stable service runs OUR revision (not a circuit-breaker rollback)
STATE=$(aws ecs describe-services --cluster "$CLUSTER" --services "$SERVICE" \
  --query "services[0].deployments[?taskDefinition=='$NEW_ARN'].rolloutState | [0]" --output text)
echo "Rollout state: $STATE"
if [ "$STATE" != "COMPLETED" ]; then
  echo "##vso[task.logissue type=error]Deployment did not complete (state: $STATE)"
  exit 1
fi
```

The pipeline:

```yaml
# azure-pipelines.yml
name: 1.0.$(Rev:r)

trigger:
  branches:
    include: [main]

# PR validation for Azure Repos is configured as a branch policy (build validation)

variables:
  awsRegion: eu-west-2
  ecrRepository: acme-app
  isMain: $[eq(variables['Build.SourceBranch'], 'refs/heads/main')]

stages:
  # ------------------------------------------------------------------
  - stage: Build
    jobs:
      - job: Test
        pool:
          vmImage: ubuntu-latest
        variables:
          npm_config_cache: $(Pipeline.Workspace)/.npm
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '24.x'

          - task: Cache@2
            displayName: Cache npm
            inputs:
              key: 'npm | "$(Agent.OS)" | src/Acme.Web/ClientApp/package-lock.json'
              path: $(npm_config_cache)

          - script: |
              npm ci
              npm run lint
              npm test -- --ci
            workingDirectory: src/Acme.Web/ClientApp
            displayName: Front end - install, lint, test

          - task: UseDotNet@2
            inputs:
              packageType: sdk
              version: 10.0.x

          - script: |
              dotnet restore
              dotnet format --verify-no-changes --no-restore
              dotnet build --no-restore -c Release -warnaserror
            displayName: Back end - restore, format check, build

          - task: DotNetCoreCLI@2
            displayName: Back end - test
            inputs:
              command: test
              projects: 'tests/**/*.csproj'
              arguments: '--no-build -c Release'
              publishTestResults: true

      - job: BuildImage
        dependsOn: Test
        condition: and(succeeded(), eq(variables.isMain, true))
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: AWSShellScript@1
            name: image                        # step name, used to reference the output variable
            displayName: Build, scan and push image
            inputs:
              awsCredentials: aws-shared
              regionName: $(awsRegion)
              scriptType: inline
              inlineScript: |
                set -euo pipefail
                ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
                REGISTRY="$ACCOUNT.dkr.ecr.$(awsRegion).amazonaws.com"
                TAG="$(Build.BuildNumber)-${BUILD_SOURCEVERSION:0:7}"
                IMAGE="$REGISTRY/$(ecrRepository):$TAG"

                aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

                docker build \
                  --build-arg GIT_SHA=$(Build.SourceVersion) \
                  --build-arg VERSION=$(Build.BuildNumber) \
                  -t "$IMAGE" .

                docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                  aquasec/trivy:latest image --exit-code 1 --severity CRITICAL --ignore-unfixed "$IMAGE"

                docker push "$IMAGE"
                echo "##vso[task.setvariable variable=uri;isOutput=true]$IMAGE"
                echo "##vso[build.addbuildtag]$TAG"

  # ------------------------------------------------------------------
  - stage: DeployDev
    dependsOn: Build
    condition: and(succeeded(), eq(variables.isMain, true))
    variables:
      - group: app-dev
      - name: imageUri
        value: $[ stageDependencies.Build.BuildImage.outputs['image.uri'] ]
    jobs:
      - deployment: Deploy
        environment: dev
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self               # deployment jobs do not check out code by default
                - task: AWSShellScript@1
                  displayName: Deploy to ECS
                  inputs:
                    awsCredentials: aws-dev
                    regionName: $(awsRegion)
                    scriptType: filePath
                    filePath: scripts/deploy-ecs.sh
                    arguments: $(ECS_CLUSTER) $(ECS_SERVICE) $(ECS_TASK_FAMILY) $(imageUri)
                - script: curl --fail -sS --retry 10 --retry-delay 6 --retry-all-errors "$(APP_URL)/health"
                  displayName: Smoke test

  # ------------------------------------------------------------------
  - stage: DeployProd
    dependsOn: [Build, DeployDev]
    condition: and(succeeded(), eq(variables.isMain, true))
    variables:
      - group: app-prod
      - name: imageUri
        value: $[ stageDependencies.Build.BuildImage.outputs['image.uri'] ]
    jobs:
      - deployment: Deploy
        environment: prod                    # approval + branch control checks run here
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: AWSShellScript@1
                  displayName: Deploy to ECS
                  inputs:
                    awsCredentials: aws-prod
                    regionName: $(awsRegion)
                    scriptType: filePath
                    filePath: scripts/deploy-ecs.sh
                    arguments: $(ECS_CLUSTER) $(ECS_SERVICE) $(ECS_TASK_FAMILY) $(imageUri)
                - script: curl --fail -sS --retry 10 --retry-delay 6 --retry-all-errors "$(APP_URL)/health"
                  displayName: Smoke test
```

Notes:

- `stageDependencies.Build.BuildImage.outputs['image.uri']` reads the output variable `uri` set by the step named `image` in job `BuildImage` of stage `Build`. The stage must list `Build` in `dependsOn` to read it, which is why `DeployProd` depends on both stages.
- If the script file is not executable in Git, either run `git update-index --chmod=+x scripts/deploy-ecs.sh` once, or call it via `bash`.
- `jq` is preinstalled on Microsoft-hosted Ubuntu agents and GitHub-hosted Ubuntu runners.
- To run EF Core migrations before the prod deployment, add a step before "Deploy to ECS" that starts a one-off ECS task with the migration bundle (section 11.2) and fails the stage if its exit code is not 0.

---

## 16. Full example 2: Terraform plan/apply with manual approval

Goal: on a pull request, show the plan for each environment; after merge, apply dev automatically and apply prod only after a person has reviewed the exact plan.

```
 PR:    fmt/validate/lint/scan --> plan dev --+--> comment on PR
                                   plan prod -+
 main:  plan dev --> apply dev --> plan prod (saved as artifact) --> [approval] --> apply saved plan
```

Roles in AWS (OIDC):

- `tf-plan` (read-only): trust PR runs and main; `ReadOnlyAccess` plus read on the state bucket, plus put/delete on the `.tflock` keys (plan takes a lock), plus `secretsmanager:GetSecretValue` only if the configuration reads secrets.
- `tf-apply-dev` and `tf-apply-prod`: trust only the matching environment; enough permissions to manage the resources in the configuration.

### 16.1 GitHub Actions

```yaml
# .github/workflows/terraform.yml
name: terraform

on:
  pull_request:
    paths: ['infra/**']
  push:
    branches: [main]
    paths: ['infra/**']

permissions:
  contents: read
  id-token: write
  pull-requests: write

env:
  TF_IN_AUTOMATION: "true"     # shorter output, no "run terraform apply" hints
  TF_INPUT: "false"

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.14.0"
      - run: terraform fmt -check -recursive infra
      - uses: terraform-linters/setup-tflint@v4
      - run: |
          tflint --init --config "$GITHUB_WORKSPACE/infra/.tflint.hcl"
          tflint --recursive --config "$GITHUB_WORKSPACE/infra/.tflint.hcl" --chdir infra
      - run: pipx run checkov -d infra --framework terraform --quiet

  plan-pr:
    if: github.event_name == 'pull_request'
    needs: checks
    runs-on: ubuntu-latest
    strategy:
      matrix:
        env: [dev, prod]
    defaults:
      run:
        working-directory: infra/envs/${{ matrix.env }}
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.14.0"
          terraform_wrapper: false
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_PLAN_ROLE_ARN }}
          aws-region: eu-west-2
      - run: terraform init
      - run: terraform validate
      - id: plan
        run: |
          set +e
          terraform plan -no-color -lock-timeout=5m -detailed-exitcode -out=tfplan > plan.txt
          code=$?
          set -e
          cat plan.txt
          if [ $code -eq 1 ]; then exit 1; fi
          {
            echo "### Terraform plan: ${{ matrix.env }}"
            echo '```'
            grep -E '^(Plan:|No changes|  # )' plan.txt || true
            echo '```'
            echo "<details><summary>Full plan</summary>"
            echo
            echo '```'
            head -c 60000 plan.txt
            echo '```'
            echo "</details>"
          } > comment.md
      - name: Comment on PR
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh pr comment ${{ github.event.pull_request.number }} --body-file comment.md

  apply-dev:
    if: github.event_name == 'push'
    needs: checks
    runs-on: ubuntu-latest
    environment: infra-dev
    concurrency: { group: tf-dev, cancel-in-progress: false }
    defaults:
      run:
        working-directory: infra/envs/dev
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.14.0"
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_APPLY_ROLE_ARN }}
          aws-region: eu-west-2
      - run: terraform init
      - run: terraform plan -lock-timeout=5m -out=tfplan
      - run: terraform apply -lock-timeout=5m -auto-approve tfplan

  plan-prod:
    if: github.event_name == 'push'
    needs: apply-dev
    runs-on: ubuntu-latest
    outputs:
      has_changes: ${{ steps.plan.outputs.has_changes }}
    defaults:
      run:
        working-directory: infra/envs/prod
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.14.0"
          terraform_wrapper: false
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_PLAN_ROLE_ARN }}
          aws-region: eu-west-2
      - run: terraform init
      - id: plan
        run: |
          set +e
          terraform plan -no-color -lock-timeout=5m -detailed-exitcode -out=tfplan > plan.txt
          code=$?
          set -e
          cat plan.txt
          [ $code -eq 1 ] && exit 1
          echo "has_changes=$([ $code -eq 2 ] && echo true || echo false)" >> "$GITHUB_OUTPUT"
          { echo '### Prod plan'; echo '```'; cat plan.txt; echo '```'; } >> "$GITHUB_STEP_SUMMARY"
      - uses: actions/upload-artifact@v4
        with:
          name: tfplan-prod
          path: infra/envs/prod/tfplan
          retention-days: 3

  apply-prod:
    needs: plan-prod
    if: needs.plan-prod.outputs.has_changes == 'true'
    runs-on: ubuntu-latest
    environment: infra-prod          # required reviewers read the plan in plan-prod's summary
    concurrency: { group: tf-prod, cancel-in-progress: false }
    defaults:
      run:
        working-directory: infra/envs/prod
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.14.0"
      - uses: aws-actions/configure-aws-credentials@v5
        with:
          role-to-assume: ${{ vars.TF_APPLY_ROLE_ARN }}
          aws-region: eu-west-2
      - uses: actions/download-artifact@v4
        with:
          name: tfplan-prod
          path: infra/envs/prod
      - run: terraform init
      - run: terraform apply -lock-timeout=5m -auto-approve tfplan
```

Points to notice:

- `terraform_wrapper: false` turns off the setup-terraform wrapper script, so exit codes and stdout redirection behave exactly like plain Terraform (needed for `-detailed-exitcode`).
- `vars.TF_APPLY_ROLE_ARN` is an **environment variable** defined separately on `infra-dev` and `infra-prod`, so the same line gets a different role per environment.
- The apply job applies the **saved plan** from the plan job. If anything changed state between plan and approval, `apply` fails with "Saved plan is stale" and you re-run the workflow. That is the safe behaviour.
- Prod apply is skipped when there are no changes.

### 16.2 Azure DevOps

```yaml
# infra/azure-pipelines.yml
trigger:
  branches:
    include: [main]
  paths:
    include: ['infra/*']

pool:
  vmImage: ubuntu-latest

variables:
  tfVersion: 1.14.0
  awsRegion: eu-west-2
  TF_IN_AUTOMATION: 'true'
  TF_INPUT: 'false'

stages:
  - stage: Validate
    jobs:
      - job: Checks
        steps:
          - template: templates/install-terraform.yml
            parameters: { version: $(tfVersion) }
          - script: terraform fmt -check -recursive infra
            displayName: fmt
          - script: pipx run checkov -d infra --framework terraform --quiet
            displayName: checkov

  - ${{ each env in split('dev,prod', ',') }}:
      - stage: Plan_${{ env }}
        dependsOn: ${{ iif(eq(env, 'dev'), 'Validate', 'Apply_dev') }}
        jobs:
          - job: PlanJob
            steps:
              - template: templates/install-terraform.yml
                parameters: { version: $(tfVersion) }
              - task: AWSShellScript@1
                name: plan
                displayName: terraform plan (${{ env }})
                inputs:
                  awsCredentials: aws-tf-plan
                  regionName: $(awsRegion)
                  scriptType: inline
                  inlineScript: |
                    set -uo pipefail
                    cd infra/envs/${{ env }}
                    terraform init || exit 1
                    terraform plan -no-color -lock-timeout=5m -detailed-exitcode -out=tfplan | tee plan.txt
                    code=${PIPESTATUS[0]}
                    [ $code -eq 1 ] && exit 1
                    if [ $code -eq 2 ]; then CHANGES=true; else CHANGES=false; fi
                    echo "##vso[task.setvariable variable=hasChanges;isOutput=true]$CHANGES"
                    echo "##vso[task.uploadsummary]$(pwd)/plan.txt"
              - publish: infra/envs/${{ env }}/tfplan
                artifact: tfplan-${{ env }}

      - stage: Apply_${{ env }}
        dependsOn: Plan_${{ env }}
        condition: and(succeeded(), eq(dependencies.Plan_${{ env }}.outputs['PlanJob.plan.hasChanges'], 'true'))
        jobs:
          - deployment: ApplyJob
            environment: infra-${{ env }}    # prod environment has the approval check
            strategy:
              runOnce:
                deploy:
                  steps:
                    - checkout: self
                    - template: templates/install-terraform.yml
                      parameters: { version: $(tfVersion) }
                    - task: AWSShellScript@1
                      displayName: terraform apply (${{ env }})
                      inputs:
                        awsCredentials: aws-tf-apply-${{ env }}
                        regionName: $(awsRegion)
                        scriptType: inline
                        inlineScript: |
                          set -euo pipefail
                          cd infra/envs/${{ env }}
                          cp "$(Pipeline.Workspace)/tfplan-${{ env }}/tfplan" .
                          terraform init
                          terraform apply -lock-timeout=5m -auto-approve tfplan
```

```yaml
# infra/templates/install-terraform.yml
parameters:
  - name: version
    type: string

steps:
  - bash: |
      set -euo pipefail
      curl -sSLo /tmp/tf.zip "https://releases.hashicorp.com/terraform/${{ parameters.version }}/terraform_${{ parameters.version }}_linux_amd64.zip"
      mkdir -p "$(Agent.ToolsDirectory)/terraform"
      unzip -o -q /tmp/tf.zip -d "$(Agent.ToolsDirectory)/terraform"
      echo "##vso[task.prependpath]$(Agent.ToolsDirectory)/terraform"
    displayName: Install Terraform ${{ parameters.version }}
  - script: terraform -version
    displayName: Terraform version
```

Points to notice:

- `${{ each env in split('dev,prod', ',') }}` is a **compile-time loop** that generates `Plan_dev`, `Apply_dev`, `Plan_prod`, `Apply_prod`. `iif(...)` makes `Plan_prod` depend on `Apply_dev`, so prod is planned only after dev succeeded.
- A stage **condition** reads another stage's output with `dependencies.<Stage>.outputs['<Job>.<Step>.<Variable>']`.
- If `Apply_dev` is skipped because dev had no changes, `Plan_prod` would normally be skipped too (its dependency did not "succeed"). If you want prod to still plan, change its condition to `in(dependencies.Apply_dev.result, 'Succeeded', 'Skipped')`.
- The approval is configured on the `infra-prod` environment in the UI, together with branch control and an exclusive lock.
- PR validation (plan on pull request): add the same pipeline (or a lighter "plan only" pipeline) as build validation in the `main` branch policy, with a parameter that stops before the apply stages; post the plan with the Azure DevOps REST API (PR threads) or a Marketplace extension.
- Microsoft also publishes a Terraform extension (`TerraformInstaller@1` and Terraform tasks); the plain script approach above works the same on any agent and makes the commands explicit.


---

## 17. Common mistakes

| Mistake | Consequence | Better |
|---|---|---|
| Rebuilding the image for each environment | Prod runs something never tested | Build once, promote the same image (by digest or immutable tag) |
| Deploying `:latest` | Cannot tell what runs; rollback is guesswork | Unique immutable tags (version + SHA) |
| Long-lived AWS keys in pipeline secrets | Leaks give permanent access | OIDC / federated service connections, short-lived roles |
| One all-powerful deploy role | A compromised PR build can change prod | Separate plan/apply and dev/prod roles, trust scoped to branch/environment |
| No approval or branch rule on prod | Any branch can deploy to prod | Environment checks: approvals, branch control, exclusive lock |
| Treating "service stable" as "deploy succeeded" | Circuit breaker rollback looks like success | Check the rollout state of your revision and run smoke tests |
| `Database.Migrate()` on app start with several instances | Race conditions, half-applied migrations | Run migrations once, as a separate pipeline step |
| Destructive DB change in the same release as the code | Rollback impossible | Expand/contract over several releases |
| Slow PR pipeline (30+ min) | People batch changes; CI loses its point | Cache, parallelise, run slow suites after merge |
| Flaky tests ignored | Everybody re-runs until green; real failures slip through | Quarantine and fix flaky tests; track them |
| Secrets echoed in logs or baked into images | Leaks | Secret stores, masking, `.dockerignore`, runtime injection |
| Unpinned third-party actions/tasks | Supply-chain attack | Pin SHAs/versions, review updates |
| Copy-pasted YAML across 20 repos | Fixes must be made 20 times | Reusable workflows / templates in a shared repo, versioned |
| Pipeline only on `main`, nothing on PRs | Broken code reaches `main` | Build validation on every PR |
| No way to deploy an older version quickly | Long outages | Rollback runbook and a pipeline path to redeploy a previous build |

---

## Key takeaways

- **CI** = merge small changes often, build and test every change automatically. **Continuous delivery** = every passing change is deployable and deployed to non-prod automatically, prod by a button/approval. **Continuous deployment** = prod too, with no human step.
- A pipeline is a chain of quality gates ordered from cheap to expensive: restore, build, lint, unit tests, security scans, image build and scan, push, deploy, smoke tests, integration tests, approval, prod.
- **Build once, deploy many.** The image is the artifact; only configuration differs per environment. Use immutable, traceable tags; never deploy `latest`.
- **Trunk-based development** (short branches, feature flags) supports CI/CD best; **GitFlow** suits scheduled, versioned releases but slows feedback. Protect the main branch with required checks and reviews.
- **GitHub Actions**: workflows -> jobs (parallel unless `needs`) -> steps; runners; matrix; caching; artifacts; environments with reviewers and scoped secrets; concurrency; reusable workflows and composite actions.
- **Azure Pipelines**: stages -> jobs -> steps; agents; templates and extends; variable groups (Key Vault); three variable syntaxes (`${{ }}`, `$( )`, `$[ ]`); service connections; environments with approvals and checks; PR validation via branch policies for Azure Repos.
- **OIDC** replaces stored cloud keys with short-lived, scoped credentials. The IAM trust policy's `sub` condition is the security boundary.
- **Deployment strategies**: recreate (downtime), rolling (ECS default, with circuit breaker), blue/green (instant switch and rollback), canary (small % first), feature flags (separate deploy from release).
- **Database migrations** run once, as a separate step, are backwards compatible (expand/contract), and destructive changes come in a later release.
- **Rollback** = redeploy the previous immutable version; prefer doing it through the pipeline. Mitigate first, investigate after. Roll forward when the database or data format prevents rollback.
- Automate **release notes** from Conventional Commits or linked work items, and tag releases in Git.
- Secure the pipeline: least privilege, pinned actions, protected pipeline files, scanning, SBOMs, signing.

---

## Interview questions

**1. Explain CI, continuous delivery and continuous deployment.**
CI: every change is merged frequently and automatically built and tested. Continuous delivery: every change that passes is packaged and deployed through test environments so it is always releasable; production release is a manual decision. Continuous deployment: the production release is automatic as well.

**2. What stages would you put in a pipeline for a .NET + React app on ECS?**
Restore (`dotnet restore`, `npm ci`), build, lint/format, unit tests with results published, dependency and code scanning, Docker multi-stage build, image scan, push to ECR with an immutable tag, deploy to dev, smoke and integration tests, deploy to UAT, approval, migrations, deploy to prod, smoke test, tag the release.

**3. What does "build once, deploy many" mean and why does it matter?**
The artifact (image) is built a single time and the same artifact is promoted through every environment; only configuration changes. Rebuilding per environment risks prod running different bits from what was tested.

**4. Trunk-based development vs GitFlow?**
Trunk-based: short-lived branches merged into main daily, main always releasable, feature flags hide unfinished work; fast feedback and few merge conflicts. GitFlow: long-lived develop and main plus release and hotfix branches; structured for scheduled releases and multiple supported versions, but slower and merge-heavy.

**5. How do you keep secrets safe in a pipeline?**
Store them in the platform's secret store or a vault (GitHub secrets, variable groups linked to Key Vault, AWS Secrets Manager), scope them to environments, map them explicitly into steps, never echo them, prefer OIDC over static keys, and inject application secrets at runtime instead of baking them into images.

**6. How does GitHub Actions authenticate to AWS without access keys?**
The job requests an OIDC token from GitHub (`permissions: id-token: write`); `configure-aws-credentials` calls `AssumeRoleWithWebIdentity` with it; AWS verifies the token against the registered OIDC provider and the role's trust policy (`aud` = `sts.amazonaws.com`, `sub` matching repo and branch or environment) and returns temporary credentials.

**7. What is a GitHub environment and what does it give you?**
A named deployment target with protection rules (required reviewers, wait timers, allowed branches), environment-scoped secrets and variables, and deployment history. Jobs targeting it pause until rules pass.

**8. Reusable workflow vs composite action?**
A reusable workflow contains whole jobs (with their own runners and environments) and is called at the job level. A composite action bundles steps and runs inside the caller's job. Use reusable workflows for standard deploy processes, composite actions for shared setup steps.

**9. In Azure Pipelines, what is the difference between `${{ }}`, `$( )` and `$[ ]`?**
`${{ }}` is a template expression evaluated at compile time (parameters, conditional insertion, loops). `$( )` is a macro replaced at runtime before a task runs. `$[ ]` is a runtime expression used for variable values and conditions, for example reading output variables from earlier jobs or stages.

**10. How do you require an approval before production in Azure DevOps?**
Use a deployment job that targets an environment (e.g. `prod`) and add an Approvals check (plus branch control, exclusive lock, business hours if needed) on that environment, and optionally on the prod service connection too.

**11. Why does the `pr:` trigger not work for my Azure Repos pipeline?**
`pr:` only applies to GitHub and Bitbucket repositories. For Azure Repos, configure the pipeline as Build validation in the target branch's branch policy.

**12. How do you pass a value from one stage to another in Azure Pipelines?**
Set an output variable in a named step with `##vso[task.setvariable variable=x;isOutput=true]value`, make the later stage depend on that stage, and read it with `$[ stageDependencies.Stage.Job.outputs['step.x'] ]` (or `dependencies.Stage.outputs['Job.step.x']` in stage conditions).

**13. Compare rolling, blue/green and canary deployments.**
Rolling replaces instances gradually; no extra environment; both versions serve traffic briefly. Blue/green runs a full second environment and switches traffic at once; instant rollback; double capacity during the deploy. Canary sends a small share of traffic to the new version, watches metrics, then increases; smallest blast radius, needs good metrics and routing.

**14. What are feature flags and what problems do they solve?**
Runtime switches that turn features on or off without deploying. They separate deployment from release, allow trunk-based development with unfinished features, gradual rollouts to user groups, and instant kill switches. Downside: flag debt; remove flags after full rollout.

**15. How do you run database migrations safely in a pipeline?**
Run them once as a dedicated step (migration bundle, DACPAC, Flyway) from inside the network (one-off ECS task or VPC agent), before deploying code, using backwards-compatible changes only (expand/contract). Snapshot before risky changes, test on realistic data volumes, and delay destructive changes to a later release.

**16. A deployment broke production. What do you do?**
Confirm impact from monitoring, communicate (incident channel), and mitigate first: roll back to the previous version through the pipeline or turn off the feature flag, unless a breaking database change makes rollback unsafe (then roll forward with a fix). Verify recovery with metrics and smoke tests. Afterwards, find the root cause, add a test or a pipeline check that would have caught it, and write a blameless postmortem.

**17. How does ECS roll back automatically?**
With the deployment circuit breaker (rollback enabled), ECS stops a deployment whose tasks repeatedly fail to start or fail health checks and returns to the last completed deployment. With deployment alarms, it also rolls back when chosen CloudWatch alarms go into ALARM during the deployment.

**18. Why should you not tag production images as `latest`?**
`latest` moves; you cannot tell what runs, you cannot reliably redeploy the previous version, and nodes may pull different images for the same tag. Use immutable version or SHA tags (or digests).

**19. How would you make a 40-minute pipeline faster?**
Measure each step; cache dependencies and Docker layers; run independent jobs in parallel; split tests across agents with a matrix; run only affected projects (path filters) in monorepos; move slow E2E suites to after merge or nightly; use bigger runners/agents; avoid repeated restores by passing artifacts between jobs.

**20. How do you secure the supply chain of a pipeline?**
Pin third-party actions/tasks to SHAs or exact versions, restrict who can change pipeline files, least-privilege tokens and roles, scan dependencies, code, IaC and images, generate SBOMs, sign images and verify signatures before deploy, use ephemeral runners, and never expose secrets to untrusted PR code.

**21. Two pipeline runs try to deploy to the same environment at once. How do you prevent problems?**
GitHub: a `concurrency` group per environment with `cancel-in-progress: false`. Azure DevOps: an Exclusive lock check on the environment. For Terraform, state locking also protects the state, but the pipeline-level lock avoids queued runs failing.

**22. What is the difference between an artifact and a cache?**
An artifact is an output you need later (test results, a plan file, a published app) and is tied to a run. A cache is an optimisation (downloaded packages) that may or may not be present; the build must work without it.
