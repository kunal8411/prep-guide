# DevOps Interview Questions

> 85 questions with model answers on Terraform, CI/CD, deployment strategies and observability, from basic definitions to "it is 3 a.m. and production is down" scenarios. Each answer is written the way you would say it in an interview: short, structured, with a concrete example.

## What you will learn

- How to structure answers to definition, comparison and scenario questions.
- Model answers for the most common questions on Terraform and IaC, CI/CD pipelines (GitHub Actions and Azure DevOps), deployment strategies and rollback, and observability and SRE.
- Scenario answers that show judgement: what you would do first, what you would check, and what you would change afterwards.
- Lead-level questions: introducing these practices to a team.

## Table of contents

1. [How to answer DevOps interview questions](#1-how-to-answer-devops-interview-questions)
2. [Terraform and IaC: fundamentals (Q1-Q15)](#2-terraform-and-iac-fundamentals-q1-q15)
3. [Terraform: intermediate and advanced (Q16-Q26)](#3-terraform-intermediate-and-advanced-q16-q26)
4. [Terraform: scenarios (Q27-Q34)](#4-terraform-scenarios-q27-q34)
5. [CI/CD: fundamentals (Q35-Q46)](#5-cicd-fundamentals-q35-q46)
6. [CI/CD: GitHub Actions and Azure DevOps (Q47-Q55)](#6-cicd-github-actions-and-azure-devops-q47-q55)
7. [CI/CD: scenarios (Q56-Q62)](#7-cicd-scenarios-q56-q62)
8. [Deployment strategies and releases (Q63-Q70)](#8-deployment-strategies-and-releases-q63-q70)
9. [Observability and SRE (Q71-Q79)](#9-observability-and-sre-q71-q79)
10. [Observability and incident scenarios (Q80-Q85)](#10-observability-and-incident-scenarios-q80-q85)
11. [Lead-level and behavioural questions](#11-lead-level-and-behavioural-questions)
12. [Key takeaways](#key-takeaways)

---

## 1. How to answer DevOps interview questions

**Definition questions** ("What is state?"): one-sentence definition, why it exists, one concrete example, one pitfall. Thirty to sixty seconds.

**Comparison questions** ("count vs for_each"): say what each does, the key difference, and when you would choose which. A small table in your head helps: purpose, strength, weakness, when.

**Scenario questions** ("A deployment broke production"): use a clear sequence out loud:

1. **Assess**: what is the impact, who is affected, since when?
2. **Stabilise / mitigate**: the fastest safe action to restore service (rollback, feature flag, scale).
3. **Communicate**: who needs to know, how often you update.
4. **Investigate**: data you would look at (metrics, traces, logs, recent changes).
5. **Fix and verify**: the real fix, and how you confirm it worked.
6. **Prevent**: postmortem, tests, pipeline checks, alerts.

Interviewers care more about **judgement and order** (mitigate before root-causing, communicate, do not make it worse) than about remembering a flag name.

**Experience questions** ("Tell me about a pipeline you built"): use **STAR** - Situation, Task, Action, Result - and include numbers ("deploys went from monthly to several per week, lead time from 10 days to 1 day").

Phrases that show maturity: "it depends on..., and here is how I would decide", "I would check X before doing Y", "the trade-off is...", "to make sure this does not happen again...".

---

## 2. Terraform and IaC: fundamentals (Q1-Q15)

**Q1. What is Infrastructure as Code?**
Managing infrastructure (networks, servers, databases, permissions) through machine-readable definition files kept in version control, applied by a tool, instead of manual console work. It gives repeatability, code review, an audit trail, consistency between environments and fast rebuilds. Example: the same Terraform modules create dev and prod with different variable values.

**Q2. What is the difference between declarative and imperative IaC?**
Declarative: you describe the desired end state (Terraform, CloudFormation); the tool compares it with reality and works out the steps, so applying twice changes nothing. Imperative: you write the steps (a Bash script with AWS CLI calls); running it again may create duplicates unless you code the checks yourself.

**Q3. What is idempotency and why does it matter?**
An operation is idempotent if running it many times has the same effect as running it once. Terraform applies are idempotent: the second apply reports "No changes". It matters because pipelines can safely re-run, and the code always describes reality.

**Q4. Describe the Terraform workflow.**
`terraform init` downloads providers and modules and configures the backend. `terraform plan` refreshes state, compares code with reality and shows proposed changes. `terraform apply` executes the changes and updates state. `terraform destroy` removes everything managed by the configuration. In pipelines: `plan -out=tfplan`, review, then `apply tfplan`.

**Q5. What is a provider?**
A plugin that lets Terraform talk to an API: AWS, Azure, GitHub, Datadog, Kubernetes and thousands more. It defines resource types and data sources, and is downloaded by `init` from a registry. Versions are constrained in `required_providers` and pinned in `.terraform.lock.hcl`.

**Q6. Resource vs data source?**
A resource is something Terraform creates and owns (create, update, delete). A data source only reads something that already exists, such as an AMI, the current account ID, or a VPC created by another team.

**Q7. What is Terraform state?**
A JSON file mapping each resource address in the code to the real object ID and its attributes, plus metadata and dependencies. Terraform uses it to know what it manages, compute diffs, destroy removed resources in the right order and speed up planning. It is Terraform's memory of what it built.

**Q8. Why use remote state?**
So the whole team and the pipeline share one source of truth, with locking to prevent concurrent writes, encryption and versioning for safety and recovery, and no state files on laptops or in Git. For AWS, the usual backend is an S3 bucket with versioning, SSE-KMS encryption and S3 native locking.

**Q9. What is state locking? How is it done on AWS?**
A lock that ensures only one operation modifies a given state at a time. With the S3 backend, `use_lockfile = true` (GA in Terraform 1.11, also in OpenTofu 1.10) creates a `.tflock` object with an S3 conditional write; a second run fails with "Error acquiring the state lock". Older setups use a DynamoDB table, which still works but is deprecated.

**Q10. What are input variables, outputs and locals?**
Variables are a module's inputs (typed, with optional defaults and validation). Outputs are its return values, printed after apply and readable by parent modules or scripts. Locals are named expressions computed inside the module to avoid repetition, which callers cannot override.

**Q11. How do you set variable values, and which wins?**
Defaults, then `TF_VAR_name` environment variables, then `terraform.tfvars`, then `*.auto.tfvars` (alphabetical), then `-var-file` and `-var` flags in command-line order. Later sources override earlier ones. In CI, use var files for non-secrets and environment variables from the secret store for secrets.

**Q12. What is a module?**
A folder of `.tf` files with inputs and outputs; every configuration is a root module that can call child modules. Modules package reusable infrastructure, like a function. Sources can be local paths, the Terraform Registry, Git (pinned with `?ref=tag`), S3 or a private registry.

**Q13. What does `terraform plan` show and what do you look for?**
The actions per resource: `+` create, `-` destroy, `~` update in place, `-/+` replace, and `<=` reads. I look for unexpected destroys and replacements (especially `# forces replacement` on stateful things like databases), changes to security groups and IAM, and whether the counts match what the change intended.

**Q14. What files do you commit and what do you ignore?**
Commit `.tf` files, `.terraform.lock.hcl`, non-secret `.tfvars`, `.tflint.hcl`, tests and docs. Ignore `.terraform/`, `*.tfstate*`, plan files, crash logs and any var files containing secrets.

**Q15. What are `terraform fmt` and `terraform validate`?**
`fmt` rewrites files into canonical formatting (`-check` in CI fails if anything is unformatted). `validate` checks syntax, references and types offline after `init` (no AWS calls). Both are cheap first gates in a pipeline.

---

## 3. Terraform: intermediate and advanced (Q16-Q26)

**Q16. `count` vs `for_each`: when do you use which?**
`count` creates numbered instances identified by position; removing an item from the middle of a list shifts indexes and causes replacements. `for_each` creates instances keyed by map keys or set values, so changes affect only the item that changed. I default to `for_each`, and use `count` for on/off toggles (`count = var.enabled ? 1 : 0`) or when only the length of a list is known at plan time (for example, security group IDs created in the same apply).

**Q17. What is a dynamic block?**
A way to generate repeated nested blocks inside a single resource from a collection, e.g. several `ingress` or `setting` blocks. Useful in reusable modules; overuse makes code hard to read.

**Q18. How do you structure multiple environments?**
Shared modules plus one thin root configuration per environment (folders like `envs/dev`, `envs/prod`) with separate state keys, var files and ideally separate AWS accounts and pipeline roles. Changes are promoted dev -> prod through the pipeline. Optionally pin each environment to a tagged module version to roll out module changes gradually.

**Q19. Workspaces: when are they a good idea?**
CLI workspaces give several states for one configuration and backend. Good for short-lived copies such as per-branch preview environments. Weak for long-lived dev/prod separation, because they share the backend and credentials, the active workspace is easy to mistake, and differences hide inside conditional code.

**Q20. What are `import`, `moved` and `removed` blocks?**
Configuration-driven state operations that appear in the plan and go through code review. `import` (1.5+) adopts an existing resource into state (`plan -generate-config-out` can write the resource block). `moved` (1.1+) renames or relocates an address without destroying it. `removed` (1.7+) stops managing a resource, optionally without destroying it (`lifecycle { destroy = false }`). They replace the imperative `terraform import`, `state mv` and `state rm` for most cases.

**Q21. Explain the lifecycle meta-argument.**
`create_before_destroy` builds the replacement before deleting the old one; `prevent_destroy` makes any plan that would destroy the resource fail; `ignore_changes` stops Terraform from reverting attributes managed elsewhere (e.g. ECS `desired_count` changed by autoscaling); `replace_triggered_by` forces replacement when another resource changes; `precondition`/`postcondition` assert assumptions with clear errors.

**Q22. How do secrets end up in state, and how do you avoid it?**
Any value Terraform sets or reads, including passwords and data-source secrets, is stored in state in plain text; `sensitive = true` only hides it in output. Avoid it with AWS-managed secrets (`manage_master_user_password` on RDS), write-only arguments with ephemeral values (Terraform 1.11+), and runtime injection from Secrets Manager into containers. Always encrypt and restrict the state bucket. OpenTofu also offers client-side state encryption.

**Q23. How do you share outputs between configurations?**
`terraform_remote_state` reads another state's outputs, but requires read access to that whole state, including secrets. Better options: publish values to SSM Parameter Store and read them with a data source, or look resources up by tags with data sources. Or compose in one root via modules if they share a lifecycle.

**Q24. What is drift and how do you detect it?**
Differences between real infrastructure and the state/code, usually from console changes. Detect with `terraform plan -refresh-only` or a scheduled `plan -detailed-exitcode` (exit code 2 = changes) that notifies the team. Then either revert by applying the code, or adopt the change into code. Prevent by limiting console write access.

**Q25. How do you test Terraform code?**
Layers: `fmt`, `validate`, TFLint and security scanners (Checkov, Trivy) on every PR; `terraform test` with `.tftest.hcl` files using `command = plan` for logic and mock providers, or `apply` in a sandbox account for integration; Terratest for deeper Go-based tests of critical modules; policy-as-code (OPA/Conftest, Sentinel) on the plan JSON; cost estimates with Infracost.

**Q26. Terraform vs OpenTofu vs CloudFormation vs CDK vs Pulumi: how would you choose?**
Terraform/OpenTofu: multi-cloud and SaaS providers, huge ecosystem, HCL, self-managed state; OpenTofu if an open-source licence is required or for features like state encryption. CloudFormation: AWS-only, no state to manage, automatic rollback. CDK: AWS-only, real programming languages and high-level constructs on top of CloudFormation, good for developer-heavy teams. Pulumi: real languages across clouds. I would consider existing team skills, cloud scope, licensing policy and whether the company already has modules and pipelines for one of them.

---

## 4. Terraform: scenarios (Q27-Q34)

**Q27. Two engineers ran `terraform apply` on the same environment at the same time. What happens and how do you prevent it?**
With locking enabled, the first run takes the lock; the second fails with "Error acquiring the state lock" (or waits with `-lock-timeout`) and must re-plan after the first finishes, because state changed. Without locking, both read the same state, both make API calls, and the last write of state wins: resources can be duplicated, orphaned (exist in AWS but not in state) or state can be corrupted.
Recovery if it happened without locking: stop all runs, take a backup of the current state (S3 versioning helps), run `plan` to see differences, import orphaned resources or delete duplicates, and restore an earlier state version if the file is corrupted.
Prevention: S3 native locking (or DynamoDB), applies only from the pipeline (no write credentials on laptops), pipeline concurrency limits per environment (GitHub concurrency group, Azure DevOps exclusive lock), and `-lock-timeout` so queued runs wait.

**Q28. The plan wants to destroy and recreate your production database. What do you do?**
Stop; do not apply. Find the attribute marked `# forces replacement`. Common causes: a renamed resource (fix with a `moved` block), a changed immutable attribute such as `identifier`, `engine`, the subnet group or `availability_zone`, a provider upgrade changing defaults, or a `count`-to-`for_each` change (use `moved`). If the change is intentional, plan a migration instead: snapshot, create the new database, migrate data, switch over. Prevent accidents with `prevent_destroy`, `deletion_protection = true`, and pipeline checks that fail or require extra approval when a plan contains deletes of protected resource types.

**Q29. Someone changed a security group in the console during an incident. How do you handle it?**
Detect it with `plan -refresh-only` (or the nightly drift job). Talk to the person: was the change needed? If yes, put it into code through a PR so the next apply does not revert it; if not, apply the code to revert it. Then improve the process: a break-glass role for emergencies that is logged and reviewed, and a rule that emergency changes get a follow-up PR the same day.

**Q30. You need to bring 50 manually created resources under Terraform. How?**
Inventory them (console, AWS Config, tags). Write `import` blocks (with `for_each` for similar resources), run `terraform plan -generate-config-out=generated.tf`, refactor the generated code into modules and variables, and iterate until the plan shows only imports and no changes. Do it per layer (network first, then data, then apps) in small PRs, apply, and only then start changing things. Tools like Terraformer or the AWS console's IaC generator can speed up discovery.

**Q31. A `terraform apply` in the pipeline failed halfway. What now?**
Read the error: permissions, quota/limits, an invalid value, an API timeout, or a dependency issue. Terraform is not transactional: created resources are already in state. Fix the cause and re-run plan/apply; it continues from the current reality. If the error was transient (throttling), simply re-run. If the state lock remained because the runner died, confirm nothing is running and `force-unlock`. If a resource was created in AWS but not saved to state (rare), import it.

**Q32. Your state file is corrupted or someone deleted a resource from state by mistake. How do you recover?**
With S3 versioning, restore the previous version of the state object (or download it and `terraform state push` it, carefully), after making sure no other runs are active. If a resource was only removed from state, re-import it. Then run `plan` to confirm no unexpected changes. Prevention: versioning, restricted write access to state, and using `removed`/`moved` blocks instead of manual state commands.

**Q33. Terraform plans take 15 minutes. How do you speed them up?**
Split large states by layer and lifecycle (network, data, app, per service), so each plan refreshes fewer resources; remove unnecessary data sources; raise `-parallelism` carefully (API throttling); use `-refresh=false` only for quick local checks, never for the real plan; check for provider throttling and slow resources (e.g. many IAM objects); upgrade provider versions.

**Q34. How would you design IAM for Terraform pipelines?**
OIDC federation from the CI system, no static keys. A read-only plan role assumable from PR runs (plus the state bucket and lock permissions), and separate apply roles per environment/account assumable only from the protected branch and the matching environment with approvals. Apply roles have permissions limited to the services the configuration manages; use permission boundaries so Terraform cannot create roles more powerful than itself. CloudTrail logs everything.

---

## 5. CI/CD: fundamentals (Q35-Q46)

**Q35. What is CI/CD?**
Continuous Integration: frequent merges to the main branch, each automatically built and tested. Continuous Delivery: every passing change is automatically packaged and deployed to test environments and is always ready for production, released with a manual decision. Continuous Deployment: production releases are automatic too.

**Q36. Why is CI/CD valuable to the business?**
Smaller, more frequent releases lower risk per release, shorten time to value, make bugs cheaper to find (minutes after the change rather than weeks), make releases boring and repeatable instead of manual and stressful, and give an audit trail of what was deployed when. DORA research links these practices to both higher speed and higher stability.

**Q37. Describe a good pipeline for a containerised web app.**
On PR: restore, build, lint/format, unit tests, dependency and code scanning, Docker build and image scan (no push). On merge: the same plus push to ECR with an immutable tag, deploy to dev, smoke and integration tests, deploy to UAT, approval, database migration, deploy to prod, smoke test, release tag and notes. Fast stages first; independent jobs in parallel.

**Q38. What is an artifact? What does "build once, deploy many" mean?**
An artifact is the deployable output of the build (Docker image, zip, package, plan file). Build it once, store it in a registry, and promote the same artifact through every environment, changing only configuration. Rebuilding per environment risks deploying untested differences.

**Q39. How do you version and tag Docker images?**
Unique, immutable tags: semantic version and/or Git SHA and/or build number, e.g. `1.4.2-3f43cd9`. Turn on tag immutability in ECR. Never deploy `latest`. Add OCI labels with the commit and version, and expose the version in the app (e.g. `/version`).

**Q40. Trunk-based development vs GitFlow?**
Trunk-based: short-lived branches merged to main at least daily behind PR checks, feature flags for unfinished work, main always releasable; best for continuous delivery. GitFlow: long-lived develop/main plus feature, release and hotfix branches; suits scheduled releases and supporting several versions but slows integration and causes merge pain.

**Q41. What checks should a PR have to merge?**
Required CI pipeline (build, tests, lint, scans), at least one or two reviewer approvals with code owners for sensitive areas, linked work item, resolved comments, branch up to date or a merge queue, no direct pushes to main. Keep it under about 10 minutes.

**Q42. Where do secrets live in CI/CD?**
In the CI platform's secret store (GitHub secrets at environment level, Azure DevOps secret variables or variable groups linked to Key Vault) or a cloud secret manager; never in YAML, code or images. Cloud access uses OIDC instead of stored keys. Secrets are scoped to environments, masked in logs and passed to steps explicitly.

**Q43. What is OIDC in CI/CD and why is it better than access keys?**
The CI system issues a short-lived signed token describing the job (repo, branch, environment); the cloud verifies it against a trust policy and returns temporary credentials. Nothing long-lived is stored, credentials expire in about an hour, and the trust policy restricts exactly which repo/branch/environment can assume which role.

**Q44. What types of tests belong in a pipeline and where?**
Unit tests (fast, every commit), component/integration tests with real dependencies in containers (every PR or merge), contract tests between services, end-to-end/UI tests (after deploy to a test environment, a focused set), smoke tests (after every deployment), performance/load tests (scheduled or before big releases), security tests (SAST, dependency, image, DAST against test environments).

**Q45. What is a smoke test?**
A small, fast set of checks after deployment proving the system is basically working: health endpoint returns 200, the home page loads, login works, a key API returns data. If it fails, the pipeline stops and triggers rollback.

**Q46. What is shift-left security?**
Moving security checks earlier in the lifecycle: secret scanning in pre-commit and PRs, dependency (SCA) and static analysis (SAST) on every PR, IaC scanning, container image scanning before push, and policy checks before deploy, instead of a security review just before release.


---

## 6. CI/CD: GitHub Actions and Azure DevOps (Q47-Q55)

**Q47. Explain the structure of a GitHub Actions workflow.**
A YAML file in `.github/workflows/` with triggers (`on:`), optional `permissions`, `env` and `concurrency`, and `jobs`. Jobs run in parallel on runners unless linked with `needs`; each job has ordered `steps` that run commands (`run:`) or actions (`uses:`). Jobs can use matrices, environments, outputs and conditions (`if:`).

**Q48. How do you pass data between jobs in GitHub Actions?**
Small values: a step writes `name=value` to `$GITHUB_OUTPUT`, the job declares it under `outputs:`, and later jobs read `needs.<job>.outputs.<name>`. Files: `actions/upload-artifact` and `actions/download-artifact`. Images: push to a registry and pass the image URI as an output.

**Q49. How do you implement manual approval for production in GitHub Actions?**
Create a `prod` environment with required reviewers and deployment branch rules (only `main`), put prod-only secrets/variables (like the prod role ARN) in it, and give the deploy job `environment: prod`. The job pauses until a reviewer approves. Note that required reviewers on private repositories need an appropriate GitHub plan.

**Q50. Reusable workflows vs composite actions?**
Reusable workflows (`on: workflow_call`) contain whole jobs, can use environments and their own runners, and are called at job level; ideal for a standard deploy or Terraform process shared across repositories. Composite actions bundle steps and run inside the caller's job; ideal for shared setup steps.

**Q51. Explain stages, jobs, steps and agents in Azure Pipelines.**
A pipeline has stages (sequential by default, each a phase like Build, DeployDev, DeployProd), each stage has jobs (parallel by default, each running on one agent), and each job has steps (tasks or scripts) running in order. Agents are Microsoft-hosted VMs, self-hosted machines, or scale-set/managed pools.

**Q52. What are templates in Azure Pipelines and why use them?**
Reusable YAML files for steps, jobs, stages or variables with typed parameters, optionally stored in a shared repository and pinned by tag. They remove duplication across pipelines. `extends` templates plus the "Required template" check enforce that pipelines deploying to protected environments use the approved structure (e.g. mandatory security scans).

**Q53. How do variable groups, Key Vault and secret variables work?**
Variable groups in the Library hold variables shared across pipelines; values can be marked secret or linked to Azure Key Vault so they are fetched at runtime. Secret variables are masked and are not exposed to scripts as environment variables unless explicitly mapped with `env:`. Pipeline permissions and checks on the group control who can use it.

**Q54. What are environments and checks in Azure DevOps?**
Environments are deployment targets with history. Deployment jobs that reference an environment must pass its checks first: approvals, branch control, business hours, exclusive lock, required template, REST API or Azure Function gates, Azure Monitor alerts. Checks can also be placed on service connections, variable groups and agent pools.

**Q55. How do you deploy to AWS from Azure DevOps?**
Install the AWS Toolkit for Azure DevOps, create AWS service connections per account (preferably OIDC-federated; otherwise a minimal IAM user that can only assume a deploy role, or self-hosted agents in AWS using their instance/task role), and use tasks like `AWSShellScript@1`, `AWSCLI@1` or `ECRPushImage@1` with `awsCredentials` and `regionName`. Protect the prod service connection with approvals.

---

## 7. CI/CD: scenarios (Q56-Q62)

**Q56. Your pipeline takes 45 minutes. Developers are batching changes. What do you do?**
Measure first: find the slowest stages in the run history. Then: cache NuGet/npm and Docker layers; run lint, unit tests and builds of separate projects in parallel; split long test suites across agents with a matrix; use path filters so documentation or unrelated project changes do not run everything; run only fast checks on PRs and move long E2E and performance suites to post-merge or nightly; use larger runners for heavy builds; avoid repeated restores by passing build outputs as artifacts. Set a target (for example PR feedback under 10 minutes) and track it.

**Q57. Tests pass locally but fail intermittently in CI. How do you handle flaky tests?**
Treat them as bugs. Identify them from the CI history (same commit passes and fails). Common causes: shared state between tests, time and timezone dependencies, ordering assumptions, real network calls, race conditions, resource limits on agents. Quarantine (mark and run separately, with a work item) so they do not block everyone, fix the root cause, and do not normalise "just re-run it", because that hides real failures.

**Q58. A secret was committed to the repository. What do you do?**
Assume it is compromised. Revoke and rotate it immediately at the source (that is the real fix). Check logs for misuse (CloudTrail, provider logs). Remove it from the code and, if required, from history (`git filter-repo` or BFG), knowing that clones and forks may still have it. Add secret scanning (GitHub push protection, gitleaks in pre-commit and CI) so it cannot happen again, and move the value to a secret store.

**Q59. The same Docker image works in dev but crashes in prod. How do you investigate?**
Because the artifact is identical, the difference must be configuration, data, permissions, network or scale. Check ECS stopped-task reasons and container logs; compare environment variables and secrets between task definitions; check IAM task role permissions (AccessDenied), security groups and network paths to dependencies (DB, external APIs), memory limits (OOM kills, exit code 137), database schema version, and feature flags. Reproduce with prod-like configuration in UAT.

**Q60. How would you introduce CI/CD to a team that deploys manually once a month?**
Start small and show value: (1) a CI pipeline on every PR (build + tests) with branch protection; (2) automated packaging into an immutable Docker image; (3) automated deploy to dev on merge; (4) the same pipeline deploys to UAT and prod with an approval, replacing the manual steps (write them down first); (5) add smoke tests, rollback by redeploying previous builds, and monitoring; (6) increase release frequency as confidence grows. Measure DORA metrics before and after. Bring the team along: pair on the pipeline, document it, celebrate the first boring release.

**Q61. Two merges to main happen within a minute. How do you make sure deployments do not collide?**
Serialise deployments per environment: GitHub `concurrency` group with `cancel-in-progress: false` (the second waits), or the Azure DevOps exclusive lock check (with "sequential" or "latest only" behaviour). Each run deploys its own immutable image, so the final state is the latest merge. For Terraform, state locking also protects the state.

**Q62. A dependency vulnerability scanner fails the build on a critical CVE in a transitive package, and you need to release a hotfix today. What do you do?**
Check whether the vulnerability is actually reachable/exploitable in your usage and whether a fixed version exists. If a fix exists, upgrade (or pin the transitive dependency via overrides / central package management) and release. If not, and the risk is acceptable for a short period, record a time-limited exception with a justification and owner in the scanner's ignore file (reviewed in the PR), release the hotfix, and track the follow-up. Do not disable the scanner globally.

---

## 8. Deployment strategies and releases (Q63-Q70)

**Q63. Compare recreate, rolling, blue/green and canary deployments.**
Recreate: stop old, start new; simple, has downtime. Rolling: replace instances gradually; no downtime, little extra cost, both versions live briefly, rollback is another rolling update. Blue/green: a full parallel environment, switch traffic at once; instant switch and rollback, double capacity during deploy. Canary: route a small percentage to the new version, watch metrics, increase step by step; smallest blast radius, needs good metrics and traffic shaping.

**Q64. How does a rolling deployment work on ECS and how does it roll back?**
ECS starts new tasks with the new task definition (up to `maximumPercent`), waits for them to pass ALB health checks, then drains and stops old tasks, keeping at least `minimumHealthyPercent` healthy. With the deployment circuit breaker and rollback enabled, ECS returns to the last completed deployment if new tasks repeatedly fail; with deployment alarms, it also rolls back if specified CloudWatch alarms fire during the deployment.

**Q65. How would you do blue/green on ECS?**
Two target groups behind the ALB listener. Since 2025 ECS supports built-in blue/green deployments: it starts the green task set, can run lifecycle hooks (Lambda functions for tests), shifts production traffic, keeps blue during a bake time and rolls back if alarms fire. The older approach is the CodeDeploy deployment controller with an AppSpec file, which still works. In both cases the database is shared, so schema changes must be backwards compatible.

**Q66. What are feature flags, and how do they relate to deployments?**
Runtime switches that enable features without redeploying. They separate deploy (code in production) from release (users see it), enabling trunk-based development, gradual rollout by percentage or user group, quick kill switches and experiments. They need lifecycle management: owners, expiry dates, and removal once fully released.

**Q67. How do you handle database schema changes with zero downtime?**
Expand/contract: first add new structures in a backwards-compatible way (new nullable columns, new tables), deploy code that works with both old and new shapes (often writing both), backfill data, switch reads to the new shape, and only in a later release remove the old structures. Migrations run once as a separate pipeline step before the code deploy, tested on realistic data volumes, with a snapshot before risky changes.

**Q68. When would you roll forward instead of rolling back?**
When rollback is unsafe or impossible: the release included a destructive migration, the new version wrote data the old version cannot read, or external side effects happened. Also when the fix is tiny, well understood and can go through the pipeline quickly. Otherwise, roll back first: it is the fastest known-good state.

**Q69. How do you produce release notes automatically?**
Use Conventional Commits (`feat:`, `fix:`, `feat!:`) enforced by commitlint, and a tool like release-please or semantic-release to compute the next semantic version and generate `CHANGELOG.md` and release notes; or GitHub's generated release notes from labelled PRs; or Azure DevOps work items and PRs linked to the run, exported via the REST API. Tag the release in Git when production deployment succeeds.

**Q70. What is a canary analysis and what metrics would you compare?**
Comparing the canary version against the baseline (current version) under live traffic before increasing its share: error rate, p95/p99 latency, saturation (CPU/memory), business metrics (checkout success), and logs for new error types. If the canary is significantly worse, traffic returns to the baseline automatically. Compare against a baseline running at the same time, not against yesterday.

---

## 9. Observability and SRE (Q71-Q79)

**Q71. Monitoring vs observability?**
Monitoring watches known indicators and alerts on predefined conditions. Observability is the ability to understand any internal state from external telemetry, including unexpected failures, by slicing rich, correlated logs, metrics and traces. Monitoring tells you that something is wrong; observability helps you find why.

**Q72. Logs vs metrics vs traces?**
Metrics: cheap numeric time series for dashboards and alerts, no per-request detail. Logs: detailed records of events, expensive at volume. Traces: the end-to-end path of a request across services with timing per step. They are linked by trace IDs and shared resource attributes.

**Q73. How do you implement structured logging in .NET?**
Serilog (or `ILogger` with a JSON console formatter) writing one JSON object per line to stdout, using message templates with named properties (`"Order {OrderId} created"`, never string interpolation), enriched with service, version, environment, and trace/span IDs; request logging middleware for one summary line per request; levels configured per category; secrets and personal data never logged; logs shipped by the platform (awslogs to CloudWatch).

**Q74. What is OpenTelemetry, and how would you add it to an ASP.NET Core app on ECS?**
A vendor-neutral standard for traces, metrics and logs. Add `OpenTelemetry.Extensions.Hosting`, ASP.NET Core, HttpClient and SQL instrumentation and the OTLP exporter; configure the service name and version as resource attributes; export via OTLP to an ADOT Collector sidecar in the same task, which sends traces to X-Ray and metrics to CloudWatch (EMF). Give the task role X-Ray and CloudWatch permissions. Configure sampling with standard `OTEL_*` environment variables.

**Q75. What are SLIs, SLOs and SLAs?**
SLI: a measured ratio of good events to valid events (e.g. requests under 500 ms without 5xx). SLO: a target for the SLI over a window (99.5% over 28 days). SLA: a contractual commitment with penalties; set SLOs stricter than SLAs.

**Q76. What is an error budget and what happens when it is exhausted?**
The allowed unreliability, 1 - SLO, over the window. While budget remains, the team ships at normal pace; when exhausted, the agreed error budget policy applies: pause risky feature releases, focus on reliability work, and resume when the SLI recovers. It aligns product and engineering on reliability with data.

**Q77. How do you design alerts that do not wake people up for noise?**
Page only on actionable user-facing symptoms (SLO burn rate, high error ratio, key journey failing), use multi-window burn rates or M-of-N datapoints, route causes and slow burns to tickets or chat, group and deduplicate, add runbook links, and review every page after on-call to delete or tune noisy alerts.

**Q78. Explain RED and USE.**
RED for services: rate, errors, duration. USE for resources: utilization, saturation, errors. The four golden signals (latency, traffic, errors, saturation) combine them. RED shows user impact; USE finds the constrained resource.

**Q79. What are the DORA metrics, and how would you measure them in Azure DevOps?**
Deployment frequency, lead time for changes, change failure rate, failed deployment recovery time. In Azure DevOps: count successful runs of the prod deployment stage/environment (frequency); compare commit timestamps with prod deployment time (lead time); tag deployments followed by rollback/hotfix or linked incidents (failure rate); measure incident or rollback start to recovery (recovery time). Use them to improve the team over time, not to compare teams.

---

## 10. Observability and incident scenarios (Q80-Q85)

**Q80. A deployment broke production. Walk me through what you do.**
1. **Confirm and assess**: alert or report; check the dashboard - error rate, latency, which endpoints, since when; correlate with the deployment time.
2. **Declare and communicate**: open an incident channel, set severity, notify stakeholders, give an update cadence.
3. **Mitigate**: if errors started with the release and there is no breaking DB change, roll back through the pipeline (redeploy the previous image/task definition revision) or switch off the feature flag. Do not debug while users suffer.
4. **Verify**: error rate and latency back to normal, smoke tests pass, support confirms.
5. **Investigate**: traces and logs from the bad window, the diff of the release, why tests and canary/health checks did not catch it.
6. **Fix forward** through the normal pipeline with a test that reproduces the bug.
7. **Postmortem**: blameless, with actions such as a new test, an automatic rollback alarm, a better health check or a deployment marker on dashboards.

**Q81. Users report the app is slow, but CPU and memory look normal. How do you investigate?**
Check RED metrics at the load balancer: is latency up for all routes or some, all users or some, since when (deployment, traffic spike, time-based job)? Open traces for slow requests to see which span dominates: a database query (locks, missing index, connection pool exhausted), an external API, or retries/timeouts. Check USE for other resources: DB connections and CPU, thread pool starvation (sync-over-async in .NET), connection pool saturation, queue lengths. Check client-side factors (front-end bundle, CDN). Then fix the bottleneck and add an alert or SLO for that latency.

**Q82. You are on call and receive 30 alerts at once. What do you do?**
Do not work through them one by one. Find the common cause: which alert fired first, is a shared dependency (database, network, DNS, an AWS service event) down? Check the AWS Health Dashboard and the main service dashboard. Mitigate the root issue, silence or acknowledge dependent alerts while you work, and escalate if needed. Afterwards, add grouping and inhibition rules so one failure produces one page.

**Q83. ECS tasks keep restarting after a deployment. How do you debug?**
`aws ecs describe-services` for events ("unhealthy in target group", "failed container health checks"); `describe-tasks` on stopped tasks for `stoppedReason` and exit codes (137 = killed, often out of memory; 1 = application error); container logs in CloudWatch for start-up exceptions (missing config, secret access denied, DB unreachable); check the ALB health check path, port and grace period; check that the image architecture matches the task (ARM64 vs X86_64); check the execution role can pull the image and read secrets. The circuit breaker should already have rolled back; fix and redeploy through the pipeline.

**Q84. The database disk filled up and the app went down. What do you change afterwards?**
Immediate: enable or increase storage autoscaling (`max_allocated_storage`), free space (old logs/tables) and restore service. Afterwards: alarm on `FreeStorageSpace` with forecast or tiered thresholds (ticket at 25% free, page at 10%), a dashboard panel, capacity review in the runbook, retention policies for log tables, and a postmortem item to check other resources for the same gap (USE method audit).

**Q85. How would you set an SLO for a new internal API with no history?**
Talk to the consumers about what they need (latency, availability during business hours). Start measuring SLIs at the load balancer for a few weeks to see current performance. Set an achievable initial SLO slightly below current performance (e.g. 99.5% availability, 95% of requests under 300 ms over 28 days), define an error budget policy with stakeholders, add burn-rate alerts, and review the SLO quarterly, tightening only when users need it.

---

## 11. Lead-level and behavioural questions

**L1. How do you balance feature delivery with reliability work?**
Use SLOs and error budgets as the shared rule; reserve a fixed share of capacity (for example 15-20%) for reliability and toil reduction; track action items from postmortems as normal backlog items with priority; make technical risk visible to product owners in their terms (user impact, cost of incidents).

**L2. Tell me about a time you improved a release process.** (STAR example)
*Situation:* releases to UAT and production were manual, took half a day, and failed about one time in four because of missed steps. *Task:* make releases reliable and faster. *Action:* wrote down the manual steps, built a YAML pipeline that built one Docker image per merge and promoted it through dev, UAT and prod with environment approvals; moved secrets to variable groups linked to a vault; added smoke tests and a documented rollback path; added deployment markers to dashboards. *Result:* release time dropped from about four hours to twenty minutes, failed releases became rare and were rolled back within minutes, and we moved from monthly to weekly releases.

**L3. How do you get developers to own production?**
"You build it, you run it", with support: give developers access to dashboards, logs and traces; include them in on-call with good runbooks and reasonable alert volume; run blameless postmortems where they lead the fixes; make observability part of the definition of done (logs, metrics, alerts for new features).

**L4. How do you decide between building a pipeline platform and letting teams write their own?**
Offer a paved road: shared templates/reusable workflows for the common case (build, scan, deploy to ECS, Terraform plan/apply) that are versioned, documented and easy to adopt, while allowing teams to extend them. Enforce only what matters for safety and compliance (required templates, approvals on prod), and measure adoption and DORA metrics.

**L5. What would you do in your first 90 days to improve DevOps maturity on a team?**
Listen and measure first: current DORA metrics, incident history, pain points. Quick wins: PR checks and branch protection, immutable artifacts, automated deploy to dev. Medium term: IaC for environments, approvals and automated deploys to UAT/prod, OIDC instead of keys, basic dashboards and actionable alerts. Then SLOs, postmortem culture and continuous improvement, with progress shared in numbers.

---

## Key takeaways

- Answer definitions with **what, why, example, pitfall**; comparisons with **difference and when to choose**; scenarios with **assess, mitigate, communicate, investigate, fix, prevent**.
- In Terraform scenarios, the recurring tools are **locking, remote versioned state, saved plans, `moved`/`import`/`removed` blocks, `prevent_destroy` and deletion protection, and pipelines as the only path to apply**.
- In CI/CD scenarios, the recurring ideas are **build once and promote, immutable tags, OIDC, environment approvals, concurrency control, fast feedback, and secrets in secret stores**.
- In release scenarios: **mitigate first (rollback or feature flag), expand/contract migrations, automatic rollback on health and alarms**.
- In observability scenarios: **RED to see impact, traces to find where, logs for detail, USE for resources, SLO burn-rate alerts, runbooks and blameless postmortems**.
- At lead level: tie practices to **outcomes and numbers** (DORA metrics, incident counts, release time) and show how you brought the team along.
