# 00 - AI Engineering Path Overview

> Start here. This file explains what an AI engineer is, why this path fits you, what to learn (and what to skip), and how the other eight files fit together. It also shows how much of the path your onboarding-portal project already covers.

---

## What you will learn

- What an **AI engineer** does, and how the role differs from an **ML engineer** and a **data scientist**.
- Why applied AI engineering is a better next step for you than Web3.
- The **skill map**: the eight skill areas that make up applied LLM engineering.
- What **not** to spend time on right now (and why that is a deliberate choice, not a gap).
- How the files in this folder are ordered, and how to study them.
- How your onboarding-portal work already maps to the skill map, and where the gaps are.
- A study plan you can follow week by week.

## Table of contents

1. [The one-paragraph summary](#1-the-one-paragraph-summary)
2. [Words you need first](#2-words-you-need-first)
3. [AI engineer vs ML engineer vs data scientist](#3-ai-engineer-vs-ml-engineer-vs-data-scientist)
4. [Why applied AI and not Web3 (for you)](#4-why-applied-ai-and-not-web3-for-you)
5. [The skill map](#5-the-skill-map)
6. [What NOT to spend time on now](#6-what-not-to-spend-time-on-now)
7. [How the files are ordered](#7-how-the-files-are-ordered)
8. [What your onboarding-portal project already covers](#8-what-your-onboarding-portal-project-already-covers)
9. [Your existing skills that transfer directly](#9-your-existing-skills-that-transfer-directly)
10. [Study plan](#10-study-plan)
11. [How to study these files](#11-how-to-study-these-files)
12. [Key takeaways](#key-takeaways)
13. [Interview questions](#interview-questions)

---

## 1. The one-paragraph summary

An AI engineer builds **reliable software products on top of large language models** (LLMs). The model is a component, like a database or a payment API. It is powerful but unpredictable. Your job is to wrap it in good software: clear prompts, strict output checks, retrieval of the right data, tools the model can call, tests that measure quality, guardrails that stop bad behaviour, and production plumbing (cost, latency, retries, logs, audit). You do **not** need to train models or know deep math. You need strong software engineering plus a practical understanding of how models behave. You already have most of the software side. This path adds the model side.

---

## 2. Words you need first

These terms appear everywhere. Each later file explains them in depth.

| Term | Plain meaning |
|---|---|
| **LLM (large language model)** | A program trained on huge amounts of text that predicts the next piece of text. Examples: Claude, GPT, Gemini, Llama. |
| **Prompt** | The text (and files) you send to the model. It includes instructions, data and examples. |
| **Token** | The unit a model reads and writes. Roughly a word piece: "onboarding" may be 2-3 tokens. You pay per token. |
| **Context window** | The maximum number of tokens the model can look at in one request (input plus output). |
| **Hallucination** | When the model states something false with confidence. |
| **Embedding** | A list of numbers that represents the meaning of a text. Similar meanings get similar numbers. |
| **RAG (retrieval augmented generation)** | Look up relevant documents first, then give them to the model with the question. Like an open-book exam. |
| **Tool calling (function calling)** | The model asks your code to run a function (for example `lookupLoanRule`) and uses the result. |
| **Agent** | A model running in a loop: it decides which tool to call, sees the result, and decides the next step until the task is done. |
| **MCP (Model Context Protocol)** | An open standard for plugging tools and data sources into AI apps, like USB-C for AI tools. |
| **Eval (evaluation)** | A repeatable test that measures how good the model's outputs are. The AI version of a unit test suite. |
| **Guardrail** | A check before or after the model that blocks or fixes unsafe or invalid input/output. |
| **Fine-tuning** | Training an existing model further on your own examples to change its behaviour. |
| **Inference** | Running a trained model to get an answer (as opposed to training it). |

---

## 3. AI engineer vs ML engineer vs data scientist

These three roles are often confused. Think of a car:

- The **ML researcher / ML engineer** builds and tunes the **engine**.
- The **data scientist** studies **how the car is driven** and what the data says.
- The **AI engineer** builds the **car around a bought engine**: steering, brakes, dashboard, seatbelts, and makes sure it gets passengers home safely.

### 3.1 Comparison table

| | AI engineer (applied LLM) | ML engineer | Data scientist |
|---|---|---|---|
| **Main question** | "How do I build a reliable product feature using an existing model?" | "How do I train, serve and improve a model?" | "What does the data tell us, and what should we decide?" |
| **Works with** | Hosted model APIs, prompts, RAG, tools, agents, evals | Training pipelines, feature stores, GPUs, model serving | Notebooks, statistics, dashboards, experiments |
| **Typical output** | A shipped feature: chatbot, extractor, agent, assistant | A trained model and its serving infrastructure | Analyses, forecasts, reports, A/B test results |
| **Core skills** | Software engineering, API design, prompting, retrieval, evals, security | Python, PyTorch, distributed training, MLOps | Statistics, SQL, Python/R, visualization |
| **Math needed** | Low. Intuition is enough. | Medium to high (linear algebra, optimization) | Medium (statistics, probability) |
| **Closest to** | Full-stack / backend engineer | Infrastructure + research engineer | Analyst + statistician |

### 3.2 What an AI engineer does in a normal week

- Writes and versions prompts, and keeps them in one place.
- Designs the JSON shape the model must return and validates it.
- Builds a retrieval pipeline over company documents.
- Defines tools the model can call, with strict input schemas and permissions.
- Builds an eval set from real cases and runs it in CI when a prompt changes.
- Adds guardrails: PII redaction, prompt-injection defenses, output checks.
- Monitors cost, latency and failure rates; adds caching and model routing.
- Designs where a human must approve or correct the model's work.
- Explains to product and compliance people what the AI can and cannot do.

Notice that most of this list is **software engineering**. That is why strong engineers move into this role faster than people expect.

### 3.3 Where the lines blur

- Some AI engineers **fine-tune** small models. That is an advanced, optional skill (file 06 explains when it is worth it).
- Some companies call the role "LLM engineer", "applied AI engineer", "GenAI engineer" or "AI product engineer". The work is the same.
- In small teams, the AI engineer also owns the frontend for the AI feature (streaming chat UIs, review screens). Your React skills matter here.

---

## 4. Why applied AI and not Web3 (for you)

You already decided this. Here is the reasoning written down, so you can explain it in an interview if asked "why AI?".

1. **Demand.** Almost every software company is adding LLM features. Web3 hiring is much narrower and more cyclical.
2. **Transfer of skills.** Your stack (TypeScript, Node, .NET, SQL, AWS, React) is exactly what AI products are built with. Web3 needs a new stack (Solidity, chain tooling) and a new domain.
3. **Your domain is fintech.** Banks and fintechs want AI for document processing, data mapping, compliance checks, customer support and analyst tooling. These need **safe, auditable** AI, which is your strength. Web3 in regulated finance is slow-moving.
4. **You have a real project.** You already shipped an LLM-powered onboarding portal. That is the strongest possible interview story. Starting Web3 means starting from zero.
5. **Leadership angle.** As a lead, you can own "how our team uses AI safely". That is a visible, valued responsibility.

A one-line answer for interviews: *"I'm a full-stack lead in fintech. I already shipped an LLM-powered data onboarding product, and I found the hard part was not the model but making it reliable, auditable and safe. That's the work I want to do full time."*

---

## 5. The skill map

Applied AI engineering has eight skill areas. Each file in this folder covers one or two of them.

```
                        +-----------------------------+
                        |   8. Product & communication |
                        |  (scoping, explaining, UX)   |
                        +-------------+---------------+
                                      |
   +----------------+   +-------------+-------------+   +-----------------+
   | 1. Model       |   | 2. Prompting, structured  |   | 3. Retrieval    |
   |   intuition    |-->|    output, tool calling   |<--|    (RAG)        |
   | (file 01)      |   | (file 02)                 |   | (file 03)       |
   +----------------+   +-------------+-------------+   +-----------------+
                                      |
                        +-------------+-------------+
                        | 4. Agents, workflows, MCP |
                        | (file 04)                 |
                        +-------------+-------------+
                                      |
            +-------------------------+-------------------------+
            |                                                   |
+-----------+-------------+                       +-------------+-----------+
| 5. Evals, guardrails,   |                       | 6. Production systems    |
|    AI security          |                       | (cost, latency, observ., |
| (file 05)               |                       |  AWS, fine-tuning)       |
+-------------------------+                       | (file 06)                |
                                                  +--------------------------+
                        +---------------------------+
                        | 7. Portfolio & interviews |
                        | (files 07, 08)            |
                        +---------------------------+
```

### 5.1 The eight areas in one line each

| # | Area | What "good" looks like | File |
|---|---|---|---|
| 1 | **Model intuition** | You can explain tokens, context windows, hallucination and model choice without hand-waving. | 01 |
| 2 | **Prompting, structured output, tool calling** | Your prompts are structured and versioned; outputs are schema-validated; tools are called safely. | 02 |
| 3 | **Retrieval (RAG)** | You can build, tune and evaluate a retrieval pipeline with citations and tenant isolation. | 03 |
| 4 | **Agents and MCP** | You know when to use an agent vs a fixed workflow, and you can build both, plus an MCP server. | 04 |
| 5 | **Evals, guardrails, security** | You measure quality with eval sets, run them in CI, and defend against prompt injection and data leaks. | 05 |
| 6 | **Production** | You control cost and latency, handle rate limits and failures, trace every call, deploy on AWS. | 06 |
| 7 | **Interview readiness** | You can answer conceptual and system-design questions and tell your project story clearly. | 07 |
| 8 | **Portfolio** | You have a public project that shows all of the above working together. | 08 |

### 5.2 The order of importance

If you only had time for three things, learn them in this order:

1. **Structured output + validation** (file 02). It turns a chatty model into a reliable component.
2. **Evals** (file 05). Without them you cannot tell if a change made things better or worse.
3. **RAG** (file 03). Most business AI features are "answer questions over our documents".

Agents are exciting, but they are built from these three. An agent with no evals and no output validation is a demo, not a product.

---

## 6. What NOT to spend time on now

This list matters as much as the skill map. Time is your scarcest resource. Each item below is a real field, but it is not on the critical path for an applied AI engineer.

| Skip for now | Why | When it might matter later |
|---|---|---|
| **Training models from scratch** | Costs millions, needs research teams and GPU clusters. No product team does this. | Never, unless you move to a model lab. |
| **Deep math** (backpropagation derivations, linear algebra proofs, calculus of attention) | You use models, you do not build them. Intuition is enough to make good decisions. | If you move toward ML engineering. |
| **Implementing a transformer in PyTorch** | A nice learning exercise, but it does not make you better at building products. | Optional weekend curiosity. |
| **Classic ML** (random forests, SVMs, feature engineering) in depth | Useful, but a different job. Know they exist and when a simple classifier beats an LLM. | When a task is pure tabular prediction. |
| **Chasing every new framework** | Frameworks change monthly. Learn the concepts (tool calling, retrieval, eval) and plain SDK calls first. | Pick one framework when a job needs it. |
| **Chasing leaderboards and benchmark scores** | Public benchmarks rarely predict performance on *your* task. Your own eval set does. | Use them only to shortlist models. |
| **Running big open-weight models on your laptop** | Fun, but hosted APIs are what most companies use. | When a client needs on-premise or air-gapped AI. |
| **Prompt "tricks" and magic phrases** | Modern models respond to clear instructions, not incantations. | Never. |
| **Web3 / crypto + AI crossovers** | You decided against Web3; this is a niche. | Not on this path. |

A good rule: **if a topic does not help you ship, measure, secure or explain an LLM feature, park it.**

---

## 7. How the files are ordered

| File | Title | You will be able to... |
|---|---|---|
| 00 | AI Engineering Path Overview | Explain the role and plan your study. (This file.) |
| 01 | How LLMs Work | Explain tokens, attention, training stages, context, sampling, hallucination, embeddings, and choose a model. |
| 02 | Prompting, Structured Output and Tool Calling | Write production prompts, force and validate JSON, build a tool-calling loop, stream, cache, version prompts. |
| 03 | RAG: Retrieval Augmented Generation | Build an ingest-chunk-embed-retrieve-rerank-generate pipeline with citations on Postgres + pgvector, and evaluate it. |
| 04 | Agents and MCP | Build an agent loop, choose workflows vs agents, design human-in-the-loop, build an MCP server, pick a framework. |
| 05 | Evals, Guardrails and AI Security | Build eval sets, run them in CI, use LLM-as-judge, defend against prompt injection and data leakage, audit for fintech. |
| 06 | Production LLM Systems | Control cost and latency, handle failures, observe and trace, deploy on AWS, decide on fine-tuning. |
| 07 | AI Interview Questions | Answer 80+ questions, from basics to system design, and tell your onboarding-portal story. |
| 08 | AI Showcase Project | Build and deploy a "Financial Document Assistant" portfolio project in about eight weeks. |

The files build on each other. File 03 assumes you know embeddings from file 01 and structured output from file 02. File 04 assumes tool calling from file 02. Files 05 and 06 apply to everything before them. File 07 tests all of it. File 08 is where you prove it.

---

## 8. What your onboarding-portal project already covers

Your onboarding portal is a real AI product. Banks upload portfolio files. An external AI platform (NX1, called over HTTP) detects the file structure, maps the bank's columns and coded values to a standard data layout, and checks data quality. Around that model, you built the engineering that makes it usable in a regulated setting.

Here is how that work maps to the skill map. This is also the backbone of your interview story (file 07 has the full version).

| What you built | Skill area | The AI engineering concept behind it | File |
|---|---|---|---|
| Structured parsing and validation of the model's replies (a reply reader that turns text into typed results, with per-field checks) | 2 | **Structured output + validation**. Never trust free text from a model; parse into a schema and reject or retry when invalid. | 02 |
| Prompts kept in one place (a single prompts class, not strings scattered in services) | 2, 6 | **Prompt management and versioning**. Prompts are code: reviewed, versioned, tested. | 02, 06 |
| Retry when the AI platform's PII safety gate blocks a message: ask again on the same thread without the file attachment, so the model answers with redacted values | 5, 6 | **Guardrails and graceful degradation**. A provider-side guardrail fired; you designed a safe fallback path instead of failing the user. | 05, 06 |
| Versioned mapping rules per dataset, read once per version, with a SQL application lock so concurrent onboardings do not all ask the model at the same time | 6 | **Caching expensive LLM results, concurrency control, and reproducibility** (each onboarding is pinned to the rules version it started with). | 06 |
| A rule that rejects a rules list with less than half the fields of the previous version, as a cut-off answer | 5 | **Output sanity checks** (a cheap, deterministic eval on every reply). | 05 |
| Deterministic quality scoring on the server (score, fields passing, warnings, blocking, gap analysis computed by code, not by the model) | 4, 5 | **Keep the model for judgment, keep arithmetic and rules in code**. The model finds problems; your code counts and scores them. | 04, 05 |
| Human-in-the-loop resolution: for each finding the member chooses exclude records, re-upload, drop a value or mark a known gap, with rules about which choices are allowed | 4 | **Human-in-the-loop design**. The model proposes; humans decide; the system constrains the decisions. | 04 |
| Analyst QA review: agree or disagree with each member decision, approve or return with notes | 4, 5 | **Second-line human review**, like the "four eyes" principle in banking. | 04, 05 |
| Audit trail: an event row for every onboarding activity, decisions saved with who and when, payloads with ids and counts only (no file data) | 5, 6 | **Auditing, compliance and privacy-safe logging**. | 05, 06 |
| An estimated progress bar while the model works (the platform reports no real progress), and a 180-second timeout | 6 | **Latency UX** for long LLM calls. | 06 |
| A wizard that saves each step's result (JSON state, row version for concurrency) so the user can leave and resume | 4, 6 | **Durable, resumable workflows** around slow, failure-prone model calls. | 04, 06 |
| A fixed sequence of steps (Upload, Detect, Map, Validate, Resolve, Submit) with the model used at specific points | 4 | **Workflow, not a free-roaming agent**. The right choice for a regulated process. | 04 |

### 8.1 What your project does NOT cover yet (your gaps)

Be honest about these. They are exactly what files 03-06 and the showcase project in file 08 fill in.

| Gap | Why it matters | Where you close it |
|---|---|---|
| **You called a platform, not a model API directly.** NX1 hid the raw Messages API, tool definitions and token usage from you. | Interviewers will ask you to write a tool-calling loop or a structured-output call directly. | File 02, file 08 |
| **No RAG pipeline you built yourself** (chunking, embeddings, vector search, reranking). | RAG is the most common AI feature and a standard system-design question. | File 03, file 08 |
| **No formal eval set run in CI.** You had deterministic checks and unit tests, but probably no golden dataset of files with expected mappings and a score tracked over time. | "How do you know it works?" is the first senior-level question. | File 05, file 08 |
| **No token/cost observability.** | Cost control is a top production concern. | File 06, file 08 |
| **No agent you designed** (model choosing tools in a loop) and no MCP server. | Agent and MCP questions are now standard. | File 04, file 08 |

A strong way to frame this in interviews: *"In the onboarding portal, the AI platform was a black box behind HTTP, so I focused on the engineering around it. In my own project I went one level deeper: I called the model directly, built the retrieval layer and wrote the eval suite."*

---

## 9. Your existing skills that transfer directly

| You already know | In AI engineering it becomes |
|---|---|
| TypeScript, Node.js | The main language for AI apps and SDKs (with Python). Most examples here are in TypeScript. |
| ASP.NET Core / C# | Many enterprises build AI features in .NET. Semantic Kernel and the official SDKs support C#. |
| React | Streaming chat UIs, citation viewers, human review screens, evaluation dashboards. |
| SQL Server / MySQL | Storing prompts, runs, audit logs, eval results. Postgres + pgvector for vector search. |
| AWS | Bedrock, ECS/Fargate, Lambda, RDS, S3, Secrets Manager, CloudWatch. |
| Docker, CI/CD | Running eval suites in pipelines, packaging AI services. |
| Unit tests (xUnit, Jest) | Evals are the same idea, but scored and probabilistic instead of pass/fail. |
| Concurrency control (locks, row versions) | Avoiding duplicate expensive model calls; safe agent state. |
| Background jobs (Hangfire) | Long-running LLM tasks, batch processing, re-indexing documents. |
| Durable workflows (Temporal) | Durable agents: long, multi-step AI tasks that survive restarts. |
| Leading a team | Owning AI standards: prompt reviews, eval gates, data-handling rules. |

---

## 10. Study plan

A realistic plan for someone working full time: about **8-10 hours per week for 12 weeks**. Adjust freely.

| Week | Study | Build (small exercises) |
|---|---|---|
| 1 | File 00, file 01 | Get an API key. Send one request from Node. Count tokens of your own prompts. |
| 2 | File 02 (first half) | Write a structured-output extractor with zod: extract loan fields from a text paragraph. |
| 3 | File 02 (second half) | Build a tool-calling loop with two tools. Add streaming to a tiny Express endpoint. |
| 4 | File 03 (first half) | Set up Postgres + pgvector in Docker. Embed and search 50 text chunks. |
| 5 | File 03 (second half) | Add hybrid search and reranking. Measure recall@5 on 20 test questions. |
| 6 | File 04 | Build a small agent with a step limit. Build a tiny MCP server and connect it to a client. |
| 7 | File 05 | Build a 30-case eval set and a script that scores it. Add a prompt-injection test. |
| 8 | File 06 | Add token/cost logging, retries with backoff, and a timeout + fallback model. |
| 9-12 | File 08 | Build the showcase project (milestones are in file 08). |
| Ongoing | File 07 | Practise 5 interview questions per week out loud. Rehearse your project story. |

---

## 11. How to study these files

1. **Read the "What you will learn" first.** Know what you are looking for.
2. **Type the code, do not copy it.** You will remember the shape of API calls much better.
3. **Check the SDK docs when you code.** Model APIs change often. These files show the *shape* of calls (for example the Messages API with `system`, `messages`, `tools`, `max_tokens`); the exact field names and helper functions may have moved by the time you read this.
4. **Answer the interview questions out loud** before reading the model answer. Then compare.
5. **Connect every concept to the onboarding portal.** Ask: "where did I meet this problem already?" This makes your interview answers concrete.
6. **Keep a decisions journal.** For each exercise, write down one decision and why (e.g., "chunk size 800 tokens because policy sections are short"). Interviewers love hearing the reasoning.

### A note on model names

As of late 2026, the current Anthropic Claude models are the **Claude 5 family**:

| Model | API id | Typical use |
|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | Most capable; hardest reasoning and long agentic tasks |
| Claude Opus 5.5 | `claude-opus-5-5` | Strong default for complex work |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | Fast, capable everyday model |
| Claude Haiku 5.5 | `claude-haiku-5-5` | Fastest and cheapest; classification, routing, simple extraction |

Other providers include **OpenAI** (GPT models), **Google** (Gemini models) and **open-weight** model families such as **Llama**, **Mistral** and **Qwen**, which you can run yourself. These files do not quote prices, because prices change often. Always check the provider's pricing page.

---

## Key takeaways

- An AI engineer builds **reliable products around existing models**. It is mostly software engineering plus model intuition.
- ML engineers build and serve models; data scientists analyse data; AI engineers ship LLM features.
- You do not need to train models or learn deep math to do this job well.
- The three most valuable skills are **structured output with validation**, **evals**, and **RAG**. Agents are built on top of them.
- Your onboarding portal already shows structured parsing, central prompts, guardrail handling, caching with concurrency control, deterministic scoring, human-in-the-loop review and audit. That is a strong base.
- Your gaps are: calling model APIs directly, building RAG, formal eval sets in CI, cost observability, and agents/MCP. The rest of this folder and the showcase project close them.
- Learn concepts before frameworks. Check SDK docs often, because APIs change.

---

## Interview questions

**1. What is the difference between an AI engineer and an ML engineer?**
An ML engineer trains, tunes and serves models; their output is a model. An AI engineer builds product features on top of existing models; their output is a reliable feature, with prompts, retrieval, tools, evals, guardrails and production plumbing around the model.

**2. Why do you want to move into AI engineering?**
I'm a full-stack lead in fintech and I already shipped an LLM-powered onboarding product. I found that the hard part is making the model reliable, auditable and safe, which is software engineering. That's the work I enjoy and where I can add the most value.

**3. Do you need to know how to train a model to be an AI engineer?**
No. You need to understand how models behave (tokens, context, hallucination, sampling) so you can design around them. Fine-tuning is an occasional, optional tool; training from scratch is not part of the job.

**4. What is the most important skill for an AI engineer?**
Evaluation. Without a repeatable way to measure output quality, you cannot tell whether a prompt change, a model change or a new retrieval setting made things better or worse.

**5. What does "reliable" mean for an LLM feature?**
It returns output in the expected structure, it is correct often enough for the use case (measured by evals), it fails safely and visibly when it is not, it stays within cost and latency budgets, and it cannot be tricked into unsafe actions.

**6. Name the main building blocks of an LLM application.**
Prompts, structured output and validation, retrieval (RAG), tool calling, agents or workflows, evals, guardrails, and production concerns: caching, retries, observability, cost control and deployment.

**7. When would you NOT use an LLM?**
When a deterministic rule, a SQL query or a simple classifier solves it reliably. For example, in my onboarding portal the quality score is computed by code, not by the model, because arithmetic must be exact and auditable.

**8. How did your onboarding project use AI?**
An external AI platform detected the structure of bank portfolio files, mapped columns and coded values to a standard layout, and found data-quality issues. I built the system around it: prompts in one place, structured parsing of replies, safety-gate handling, versioned rules, deterministic scoring, human resolution of findings, analyst QA and an audit trail.

**9. What was the hardest AI-specific problem in that project?**
Handling the platform's PII safety gate. When a file contained personal data, every message carrying the file was blocked. I added a retry on the same thread without the attachment, which made the model answer with redacted values, and I told the user to remove those columns if the retry was blocked too.

**10. What is a hallucination and how do you reduce it?**
A confident but false output. You reduce it with retrieval (give the facts), structured output with validation, instructions to say "I don't know", citations that are checked, and evals that measure faithfulness.

**11. What should a team learn first when adopting LLMs?**
How to get structured, validated output and how to build a small eval set. Those two habits prevent most production problems.

**12. What is the difference between a workflow and an agent?**
A workflow is a fixed sequence of steps written in code, with the model used at certain steps. An agent lets the model decide which step or tool comes next in a loop. Workflows are more predictable; agents are more flexible. My onboarding wizard is a workflow, which fits a regulated process.

**13. What will you not spend time on in your learning, and why?**
Training models from scratch and deep math, because they don't help me ship reliable features. I focus on prompting, retrieval, evals, security and production.

**14. How do your existing skills transfer to AI engineering?**
TypeScript and .NET for the services, React for streaming and review UIs, SQL for storing runs and audit data, AWS for deployment, CI/CD for running evals, and concurrency/background jobs for long model calls.

**15. What is the risk of choosing a framework too early?**
Frameworks change fast and hide what happens. If you learn the underlying concepts and plain SDK calls first, you can debug any framework and know when plain code is simpler.
