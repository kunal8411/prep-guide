# Your Learning Roadmap

This is the order to study in, how long each part should take, what to build, and how you know you are done.

Everything you need is in two places:

- **On your Desktop:** the interview answer files you already have (JavaScript, TypeScript, React, Node.js, SQL, MongoDB, LLD, HLD, HLD practice, DSA). These are for **revision**.
- **In this `Learning Path` folder:** the new topics, each in its own folder, from basic to advanced. These are for **learning**.

```
Learning Path/
├── 00 Roadmap.md                  ← this file
├── 01 Docker/                     ← learn first
├── 02 Kubernetes/
├── 03 AWS/
├── 04 Terraform and CI-CD/
└── 05 AI Engineering/             ← the goal
```

---

## Table of contents

1. [The big picture](#1-the-big-picture)
2. [How much time this takes](#2-how-much-time-this-takes)
3. [Phase 0: Revise what you already know](#3-phase-0-revise-what-you-already-know-3-weeks)
4. [Phase 1: Docker](#4-phase-1-docker-2-weeks)
5. [Phase 2: Kubernetes](#5-phase-2-kubernetes-3-weeks)
6. [Phase 3: AWS](#6-phase-3-aws-6-weeks)
7. [Phase 4: Terraform, CI/CD and observability](#7-phase-4-terraform-cicd-and-observability-3-weeks)
8. [Phase 5: AI Engineering](#8-phase-5-ai-engineering-8-weeks)
9. [Things you do every week, in every phase](#9-things-you-do-every-week-in-every-phase)
10. [How to study each file](#10-how-to-study-each-file)
11. [Resume updates, phase by phase](#11-resume-updates-phase-by-phase)
12. [If you have an interview soon](#12-if-you-have-an-interview-soon)
13. [Progress checklist](#13-progress-checklist)

---

## 1. The big picture

Why this order:

```
 Revise (JS, TS, React, Node, SQL, LLD, HLD)  →  you are interview-ready for your current level
        │
        ▼
 Docker      →  every modern deployment starts with a container
        │
        ▼
 Kubernetes  →  how containers run in production (you can learn it on your laptop, no cloud bill)
        │
        ▼
 AWS         →  where it all runs; your resume already names S3, RDS, EKS, IAM, CloudWatch,
        │       so you must be able to defend that line
        ▼
 Terraform + CI/CD  →  build and deploy it automatically, the way real teams do
        │
        ▼
 AI Engineering     →  your next step: build reliable LLM products and deploy them
                       with everything above
```

Each phase uses the one before it. By the time you reach AI, you can build an AI app **and** containerize it, deploy it on AWS, and automate the pipeline. Most AI candidates can only do the first part. That combination is your advantage.

**Why AI and not Web3:** you already built a production LLM feature (the onboarding portal), the AI job market is much bigger, and it fits your fintech and data background. Web3 can wait.

---

## 2. How much time this takes

Assumed pace: **about 2 hours on weekdays and 4–5 hours on one weekend day** (around 14–15 hours a week).

| Phase | Topic | Weeks | Ends with |
|---|---|---|---|
| 0 | Revision | 3 | You can answer the Desktop files' questions out loud |
| 1 | Docker | 2 | Your apps run in Docker Compose |
| 2 | Kubernetes | 3 | Your app runs on a local cluster with Helm |
| 3 | AWS | 6 | Your app runs on AWS (ECS Fargate + RDS) |
| 4 | Terraform + CI/CD | 3 | Push to Git → tests → image → deployed, all automatic |
| 5 | AI Engineering | 8 | A deployed AI showcase project on GitHub |
| | **Total** | **~25 weeks (6 months)** | |

If you have less time, stretch the weeks; don't skip the projects. The projects are what make you confident in interviews.

**Overlap is allowed:** from Phase 3 onwards, you may read `05 AI Engineering/01 How LLMs Work.md` on light days. It needs no setup.

---

## 3. Phase 0: Revise what you already know (3 weeks)

You said the JavaScript, TypeScript and HLD topics are mostly familiar. This phase is revision, not first-time learning, so go fast where you are strong and slow where you are not.

| Order | File (on your Desktop) | Time | Focus on |
|---|---|---|---|
| 1 | `javascript answers.md` | 3 days | Event loop, closures, `this`, promises/async, prototypes |
| 2 | `typescript answers.md` | 2 days | Generics, utility types, narrowing, `unknown` vs `any` |
| 3 | `react answers.md` | 3 days | Rendering, hooks rules, `useEffect` pitfalls, memoization, state management |
| 4 | `nodejs answers.md` | 2 days | Event loop phases, streams, clustering, error handling |
| 5 | `sql answers.md` | 2 days | Joins, indexes, query plans, transactions and isolation levels |
| 6 | `mongodb answers.md` | 1 day (light) | Only if the job needs it: document modelling, indexes |
| 7 | `lld answers.md` | 3 days | SOLID, design patterns, 2–3 practice designs |
| 8 | `hld answers.md` | 3 days | Scaling, caching, queues, databases, consistency |
| 9 | `hld practice problems answers.md` | 2 days | Do 3–4 designs on paper first, then compare |
| — | `dsa answers.md` | every day | See section 9; DSA never stops |

Also skim `Interview-Prep-Guide.md` at the start.

**You are done with Phase 0 when** you can pick any 10 random questions from each file and answer them out loud in under 2 minutes each, without looking.

---

## 4. Phase 1: Docker (2 weeks)

Folder: `01 Docker/`

| Order | File | Days |
|---|---|---|
| 1 | `01 Docker Fundamentals.md` | 2 |
| 2 | `02 Dockerfile and Images.md` | 3 |
| 3 | `03 Networking Volumes and Compose.md` | 3 |
| 4 | `04 Production Security and Troubleshooting.md` | 2 |
| 5 | `06 Docker Hands-on Projects.md` | build along the way, finish by day 12 |
| 6 | `05 Docker Interview Questions.md` | 2 (last) |

**Concepts you must own:** image vs container, layers and caching, multi-stage builds, CMD vs ENTRYPOINT, volumes vs bind mounts, container networking and DNS, Compose, non-root containers, PID 1 and graceful shutdown, image size, registries.

**Project:** containerize a Node API + Postgres, a React app on nginx, and an ASP.NET Core app with SQL Server; run them with Compose; push images to Docker Hub and Amazon ECR.

**Done when:** you can write a production-quality multi-stage Dockerfile from memory and explain every line.

---

## 5. Phase 2: Kubernetes (3 weeks)

Folder: `02 Kubernetes/`

| Order | File | Days |
|---|---|---|
| 1 | `01 Kubernetes Fundamentals and Architecture.md` | 3 |
| 2 | `02 Workloads.md` | 3 |
| 3 | `03 Networking.md` | 3 |
| 4 | `04 Configuration Storage and Security.md` | 3 |
| 5 | `05 Scaling Operations and Production.md` | 3 |
| 6 | `07 Kubernetes Hands-on Projects.md` | alongside |
| 7 | `06 Kubernetes Interview Questions.md` | 2 (last) |

**Concepts you must own:** control plane vs nodes, desired state, Pod/Deployment/Service/Ingress, probes, requests and limits, ConfigMaps and Secrets, PVCs, RBAC, HPA, Helm, and the troubleshooting playbook (CrashLoopBackOff, ImagePullBackOff, Pending).

**Project:** your Docker project on a local `kind` cluster with probes, Ingress, HPA, and a Helm chart. Moving it to EKS comes after AWS.

**Done when:** you can explain what happens from `kubectl apply` to a running container, and debug a crashing pod without searching the internet.

---

## 6. Phase 3: AWS (6 weeks)

Folder: `03 AWS/`

| Order | File | Days |
|---|---|---|
| 1 | `01 AWS Foundations and IAM.md` | 4 |
| 2 | `02 Networking VPC Route53 Load Balancing CDN.md` | 5 |
| 3 | `03 Compute EC2 ECS EKS Lambda.md` | 5 |
| 4 | `04 Storage and Databases.md` | 5 |
| 5 | `05 Integration Serverless and Event-Driven.md` | 4 |
| 6 | `06 Security Monitoring and Cost.md` | 4 |
| 7 | `07 Architecture Patterns and AI on AWS.md` | 3 |
| 8 | `09 AWS Hands-on Projects.md` | alongside, from week 1 |
| 9 | `08 AWS Interview Questions and SAA Exam Guide.md` | 4 (last) |

**Before anything else:** do project (a) in the hands-on file, which covers account safety, MFA and a **budget alarm**. A forgotten NAT Gateway or EKS cluster can cost real money. Always do the teardown step.

**Concepts you must own:** IAM roles and policies, VPC with public/private subnets, security groups, ALB, ECS Fargate vs EKS vs Lambda, S3, RDS Multi-AZ vs read replicas, SQS/SNS/EventBridge, KMS and Secrets Manager, CloudWatch, cost traps, high availability design.

**Project:** the same app on ECS Fargate behind an ALB, with RDS in private subnets, secrets in Secrets Manager and logs in CloudWatch. Then an S3 → SQS → worker → RDS file-ingestion pipeline, which mirrors your real banking-file work.

**Optional:** AWS Solutions Architect – Associate exam at the end of this phase (study plan in file 08). Add 2 weeks if you take it.

**Done when:** you can draw your work app's AWS architecture on a whiteboard and defend every box. That makes your resume's AWS line safe.

---

## 7. Phase 4: Terraform, CI/CD and observability (3 weeks)

Folder: `04 Terraform and CI-CD/`

| Order | File | Days |
|---|---|---|
| 1 | `01 Infrastructure as Code and Terraform.md` | 5 |
| 2 | `02 CI-CD Pipelines.md` | 5 |
| 3 | `03 Observability and SRE Basics.md` | 3 |
| 4 | `05 DevOps Hands-on Projects.md` | alongside |
| 5 | `04 DevOps Interview Questions.md` | 2 (last) |

**Concepts you must own:** Terraform state and locking, modules, plan/apply in CI; pipeline stages; OIDC to AWS (no stored keys); blue/green and canary; logs, metrics and traces; SLOs.

**Project:** rebuild your Phase 3 AWS stack with Terraform, then a GitHub Actions or Azure DevOps pipeline that tests, builds, pushes to ECR and deploys to ECS on every merge.

**Done when:** you can destroy the whole environment and bring it back with one pipeline run. This also answers "struggling with deployment" for good: you will have done it end to end yourself.

---

## 8. Phase 5: AI Engineering (8 weeks)

Folder: `05 AI Engineering/`

8 weeks at the pace below. `00 AI Engineering Path Overview.md` has a slower 12-week version; use it if you have less time each week.

| Order | File | Days |
|---|---|---|
| 0 | `00 AI Engineering Path Overview.md` | 1 |
| 1 | `01 How LLMs Work.md` | 3 |
| 2 | `02 Prompting Structured Output and Tool Calling.md` | 5 |
| 3 | `03 RAG Retrieval Augmented Generation.md` | 7 |
| 4 | `04 Agents and MCP.md` | 7 |
| 5 | `05 Evals Guardrails and AI Security.md` | 5 |
| 6 | `06 Production LLM Systems.md` | 4 |
| 7 | `08 AI Showcase Project.md` | alongside, from week 2 |
| 8 | `07 AI Interview Questions.md` | 4 (last) |

**Concepts you must own:** tokens and context, structured output, tool calling, embeddings and vector search, chunking, hybrid search and reranking, the agent loop, MCP, human-in-the-loop, evals (LLM-as-judge, regression tests), prompt injection, cost and latency control.

**Project:** the "Financial Document Assistant": RAG with citations, an agent with tools, an eval suite in CI, a React UI, Docker, deployed on AWS. It uses every phase before it.

**Done when:**
- the project is live, with a README and an architecture diagram;
- you can tell your onboarding-portal story in 2 minutes (the STAR story is in `07 AI Interview Questions.md`);
- you can design a RAG system on a whiteboard.

---

## 9. Things you do every week, in every phase

| Habit | Time | Why |
|---|---|---|
| **DSA** | 45 min, 4–5 days a week | Coding rounds don't go away. Use `dsa answers.md`, one pattern at a time, and solve 2–3 problems per pattern. |
| **Weekly review** | 1 hour, end of week | Re-answer the interview questions at the end of each file you read that week, without looking. |
| **Explain out loud** | 15 min | Pick one concept and explain it as if to a junior engineer. If you get stuck, that is what to re-read. |
| **Commit your project** | — | Push project work to GitHub every week. A green commit history is visible proof. |

A typical week in a learning phase:

```
Mon–Thu  1.5 h topic file + 45 min DSA
Fri      1 h hands-on project + 45 min DSA
Sat      4–5 h hands-on project (most building happens here)
Sun      1 h weekly review + rest
```

---

## 10. How to study each file

1. **Read the "What you will learn" list first.** Ask yourself what you already know.
2. **Read one section at a time.** After each section, close the file and say the main idea in two sentences.
3. **Type the examples yourself.** Don't copy-paste commands. Typing them is how they stick.
4. **Break things on purpose.** Stop the database, use a wrong port, remove a permission. Then fix it. Interviews love "what would you do if…", and this is how you learn the answers.
5. **End with the questions.** Answer the questions at the end of the file out loud before reading the model answers.
6. **Keep a "weak spots" list.** One line per concept you got wrong. Revise that list every Sunday.

---

## 11. Resume updates, phase by phase

Add a line only once you can defend it in an interview.

| After | Add |
|---|---|
| Now | The onboarding-portal bullets (AI-assisted onboarding, human-in-the-loop review, LLM guardrails), and .NET/C#/EF Core in Skills |
| Phase 1 | Docker, Docker Compose, multi-stage builds |
| Phase 2 | Kubernetes, Helm |
| Phase 3 | Confident AWS wording (ECS/EKS, RDS, S3, SQS, IAM, CloudWatch); the SAA certification if you pass it |
| Phase 4 | Terraform, CI/CD (GitHub Actions / Azure DevOps), OpenTelemetry |
| Phase 5 | RAG, agents, MCP, LLM evals; a "Projects" section with the showcase project and its GitHub link |

---

## 12. If you have an interview soon

If an interview comes up mid-plan, pause and switch to this order for 1–2 weeks:

1. The Desktop revision files the job description names most.
2. The **interview question files** of the phases you have finished (`05 Docker Interview Questions.md`, and so on).
3. `03 AWS/08 AWS Interview Questions and SAA Exam Guide.md`: at least the questions about the services on your resume.
4. `05 AI Engineering/07 AI Interview Questions.md`: especially the onboarding-portal story, even if you haven't started Phase 5.
5. Then come back to the plan where you left it.

---

## 13. Progress checklist

Tick these as you go (change `[ ]` to `[x]`).

**Phase 0: Revision**
- [ ] JavaScript
- [ ] TypeScript
- [ ] React
- [ ] Node.js
- [ ] SQL
- [ ] MongoDB (optional)
- [ ] LLD
- [ ] HLD + practice problems

**Phase 1: Docker**
- [ ] Files 01–04 read
- [ ] Projects (a)–(d) built
- [ ] Interview questions answered out loud

**Phase 2: Kubernetes**
- [ ] Files 01–05 read
- [ ] App running on kind with Ingress, HPA and Helm
- [ ] Interview questions answered out loud

**Phase 3: AWS**
- [ ] Budget alarm and MFA set up (first!)
- [ ] Files 01–07 read
- [ ] App on ECS Fargate + RDS + ALB
- [ ] S3 → SQS → worker ingestion pipeline
- [ ] Everything torn down after each session
- [ ] Interview questions answered out loud
- [ ] (Optional) SAA exam passed

**Phase 4: Terraform and CI/CD**
- [ ] Files 01–03 read
- [ ] Stack built with Terraform
- [ ] Pipeline: test → build → push → deploy
- [ ] Interview questions answered out loud

**Phase 5: AI Engineering**
- [ ] Files 00–06 read
- [ ] Showcase project live on AWS, README written
- [ ] Onboarding-portal story practised
- [ ] Interview questions answered out loud
- [ ] Resume updated

**Every week**
- [ ] DSA 4–5 days
- [ ] Weekly review
- [ ] Project pushed to GitHub
