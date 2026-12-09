# 06 - Production LLM Systems

> A demo calls a model once and prints the answer. A production system does it thousands of times a day, within a budget, under rate limits, with failures, slow responses, audits and model upgrades. This file covers that gap, and how to deploy it on AWS.

---

## What you will learn

- The **architecture** of an LLM feature inside a real application.
- **Latency**: where time goes, streaming, smaller models, caching, parallelism, effort.
- **Cost control**: token budgets, model routing, prompt caching, batching, semantic caching.
- **Rate limits and retries** with exponential backoff and jitter.
- **Timeouts, fallbacks and circuit breakers**.
- **Async and background jobs** for long LLM calls.
- **Observability**: tracing prompts and responses, token usage and cost; LangSmith, Langfuse, OpenTelemetry.
- **Versioning** prompts and models; **A/B testing**, shadow and canary releases.
- **Privacy and data residency**.
- **Deploying on AWS**: Bedrock vs the direct API; Lambda vs ECS for AI services.
- **Fine-tuning**: when it is worth it vs RAG vs prompting.

## Table of contents

1. [Architecture of an LLM feature](#1-architecture-of-an-llm-feature)
2. [Latency](#2-latency)
3. [Cost control](#3-cost-control)
4. [Rate limits and retries](#4-rate-limits-and-retries)
5. [Timeouts, fallbacks and circuit breakers](#5-timeouts-fallbacks-and-circuit-breakers)
6. [Async and background jobs for long calls](#6-async-and-background-jobs-for-long-calls)
7. [Observability](#7-observability)
8. [Versioning prompts and models](#8-versioning-prompts-and-models)
9. [A/B testing and safe rollouts](#9-ab-testing-and-safe-rollouts)
10. [Privacy and data residency](#10-privacy-and-data-residency)
11. [Deploying on AWS](#11-deploying-on-aws)
12. [Fine-tuning: when it is worth it](#12-fine-tuning-when-it-is-worth-it)
13. [Production readiness checklist](#13-production-readiness-checklist)
14. [Common mistakes](#14-common-mistakes)
15. [Key takeaways](#key-takeaways)
16. [Interview questions](#interview-questions)

---

## 1. Architecture of an LLM feature

### 1.1 The layers

An LLM feature is not "frontend calls the model". The model sits behind your backend, wrapped in several layers:

```
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ FRONTEND (React)                                                          │
 │ streaming UI · progress states · citations · human review screens · feedback │
 └────────────────────────────────────┬──────────────────────────────────────┘
                                      │ HTTPS (SSE for streaming), user session
 ┌────────────────────────────────────▼──────────────────────────────────────┐
 │ APPLICATION API (ASP.NET Core / Node)                                     │
 │ authn/authz · feature flags · request validation · rate limiting per user │
 └───────────────┬────────────────────────────────────────────┬──────────────┘
                 │ sync (short calls)                         │ async (long calls)
 ┌───────────────▼──────────────────┐            ┌────────────▼──────────────┐
 │ AI SERVICE LAYER                 │            │ JOB QUEUE / WORKFLOW      │
 │ prompt registry · input guardrails│◄──────────│ (SQS, Hangfire, Temporal) │
 │ retrieval · tool execution        │            └───────────────────────────┘
 │ structured output + validation    │
 │ output guardrails · caching       │
 └───────────────┬──────────────────┘
                 │
 ┌───────────────▼──────────────────┐     ┌──────────────────────────────────┐
 │ LLM GATEWAY / CLIENT              │     │ DATA                              │
 │ provider SDK · retries · timeouts │     │ Postgres/SQL Server (state,       │
 │ fallbacks · routing · budgets     │     │ audit, prompts) · vector index ·  │
 │ token & cost accounting           │     │ S3 (files) · cache (Redis)        │
 └───────────────┬──────────────────┘     └──────────────────────────────────┘
                 │
 ┌───────────────▼──────────────────┐     ┌──────────────────────────────────┐
 │ MODEL PROVIDERS                   │     │ OBSERVABILITY                     │
 │ Anthropic API · Bedrock · others  │     │ traces · metrics · logs · evals · │
 │ embedding / rerank APIs           │     │ cost dashboards · alerts          │
 └──────────────────────────────────┘     └──────────────────────────────────┘
```

### 1.2 Why each layer exists

| Layer | Reason |
|---|---|
| **Backend owns model calls** | API keys stay server-side; you control prompts, guardrails, cost and logging. Never call model APIs directly from the browser with a real key. |
| **AI service layer** | Keeps prompts, retrieval, validation and guardrails in one place, so features reuse them consistently. |
| **LLM gateway** | One place for retries, timeouts, fallbacks, routing, budgets and token accounting across all features. Can be a small internal module or a gateway product (e.g. LiteLLM, Portkey, cloud API gateways). |
| **Async path** | Long calls (minutes) do not fit in an HTTP request. |
| **Data** | State, audit, prompts and indexes are yours, not the provider's. |
| **Observability** | You cannot run what you cannot see. |

### 1.3 The onboarding portal mapped onto this

| Layer | Onboarding portal |
|---|---|
| Frontend | React wizard, estimated progress bar while NX1 works, Required fields tab, review screens |
| App API | `OnboardingController` with `[OnboardingEnabled]` feature flag (404 when off), access checks |
| AI service layer | `OnboardingPrompts` (central prompts), `Nx1ReplyReader` (structured parsing), mapping, value-mapping and review services |
| LLM client | `IOnboardingChatService` registered with `AddHttpClient`, 180 s timeout, safety-gate retry, `BadRequestException` with a safe message |
| State | `OnboardingSession` row with JSON `State` and `RowVersion`; event table; versioned layouts with an application lock |
| Async | Chunked upload; Detect started as a separate call; progress shown while waiting |

You already built most of this architecture. The gaps worth adding in your own project: a token/cost accounting layer, model fallbacks, and traces.

---

## 2. Latency

### 2.1 Where the time goes

```
 total latency = network + queueing at provider + input processing (prefill)
               + time to first token (TTFT) + output tokens × time per token
               + your own work (retrieval, reranking, validation, tool calls)
```

- **Time to first token (TTFT):** how long until the first output token arrives. Grows with input size and reasoning (thinking happens before the visible answer).
- **Output speed:** tokens per second. **Output length is usually the biggest factor** in total time.
- **Your pipeline:** retrieval, reranking and tool calls add round trips. Agents multiply everything by the number of steps.

### 2.2 Levers, roughly in order of impact

| Lever | Effect | Trade-off |
|---|---|---|
| **Stream the response** | Perceived latency drops to TTFT | None for UI text; can't validate until complete |
| **Generate fewer output tokens** | Directly cuts total time | Ask for concise answers; set length in the prompt; cap `max_tokens` sensibly |
| **Use a smaller/faster model** for the step | Often 2-5x faster | Must meet quality bar (eval) |
| **Lower reasoning effort** | Less thinking before answering | Measure quality impact per route |
| **Prompt caching** | Faster TTFT on long, repeated prefixes | Needs stable prefixes |
| **Send less input** | Faster prefill | Better retrieval, trimmed history |
| **Parallelise independent calls** | Total ≈ slowest call instead of sum | Rate limits; cost unchanged |
| **Cache results** (exact or semantic) | Near-zero latency on hits | Staleness; tenant-aware keys |
| **Precompute** | Move work out of the request path (ingest-time enrichment, nightly summaries) | Freshness |
| **Avoid agent loops on hot paths** | Fewer round trips | Less flexibility |
| **Faster serving options** | Some providers offer premium "fast" modes or priority tiers | Higher price; check availability |
| **Region proximity** | Less network time | Data residency constraints |

### 2.3 Latency UX

When you cannot make it fast, make it **feel** right:

- **Stream** text as it arrives.
- Show **progress states** with meaning: "Reading your file... Matching columns... Checking values..." (your estimated progress bar is this pattern; when a provider reports no real progress, a well-calibrated estimate is better than a spinner).
- **Optimistic partial results**: show the auto-matched columns first while the rest are processed.
- **Background it**: "We'll notify you when validation is complete" for multi-minute jobs.
- **Let users leave and come back** (resume from saved state).

### 2.4 Measure percentiles, not averages

Track p50, p95 and p99 latency per route and per model. LLM latency has a long tail: the average hides the 1 in 20 requests that take four times longer. Set timeouts and UX around p95/p99.

---

## 3. Cost control

### 3.1 How cost is calculated

```
 cost per call = input tokens × input price
               + output tokens × output price            (output is several times pricier)
               + reasoning/thinking tokens (billed as output)
               - savings from cached input tokens (billed at a discount)
 cost per task = Σ calls per task (including retries, agent steps, judges, embeddings, reranking)
```

Prices differ by model tier (often by an order of magnitude between the smallest and largest models) and change over time. Keep prices in **configuration**, not code, and check the provider's pricing page.

**Think in cost per completed task**, not cost per call. A cheaper model that needs retries, or an agent that takes 15 steps, can cost more than one call to a stronger model.

### 3.2 The levers

| Lever | How | Typical impact |
|---|---|---|
| **Prompt caching** | Stable prefix first, `cache_control` breakpoints (file 02) | Large savings on repeated long prompts, multi-turn chats and agents |
| **Model routing** | Small model for easy/high-volume work, large model for hard cases | Often the biggest lever at scale |
| **Shorter outputs** | Ask for concise output; structured output instead of prose; cap `max_tokens` | Output tokens are the expensive ones |
| **Less input** | Better retrieval (fewer, better chunks), trimmed history, compact tool results | Proportional to input share |
| **Effort tuning** | Lower reasoning effort where quality holds | Fewer thinking tokens |
| **Batch processing** | Provider batch APIs for non-urgent work (nightly re-validation, bulk classification), typically at a discount with results within hours | Significant for offline workloads |
| **Result caching** | Store answers for identical (or near-identical) requests | Removes calls entirely |
| **Avoid unnecessary calls** | Deterministic rules first; only ask the model when needed | Removes calls entirely |
| **Token budgets** | Per request, per user, per tenant, per day | Prevents runaway costs |
| **Sample, don't send everything** | Send column samples, not entire files | Your onboarding approach |

### 3.3 Model routing in code

```ts
type Route = 'simple' | 'standard' | 'hard';

const MODEL_BY_ROUTE: Record<Route, string> = {
  simple: 'claude-haiku-5-5',      // classification, routing, short extraction
  standard: 'claude-sonnet-5-5',   // most RAG answers and structured extraction
  hard: 'claude-opus-5-5'          // complex reasoning, ambiguous cases, agents
};

function chooseRoute(task: { kind: string; inputTokens: number; previousFailures: number }): Route {
  if (task.previousFailures > 0) return 'hard';                       // escalate after a failed attempt
  if (task.kind === 'classify' || task.kind === 'route') return 'simple';
  if (task.inputTokens > 100_000 || task.kind === 'investigate') return 'hard';
  return 'standard';
}
```

Patterns:

- **Static routing:** by task type (as above).
- **Classifier routing:** a small model decides difficulty first.
- **Cascade / escalation:** try the small model; if validation fails or confidence is low, retry with the larger one.

Before building a cascade, **measure** the simpler option: the strongest model at a lower effort may match the cascade's quality with less complexity (and caches are per model, so cascades lose some caching benefit). Evaluate routes with your eval set.

### 3.4 Token budgets and cost accounting

```ts
interface Usage { input_tokens: number; output_tokens: number; cache_read_input_tokens?: number; cache_creation_input_tokens?: number }

// Prices come from configuration (per million tokens), updated when the provider changes them.
interface ModelPrice { input: number; output: number; cacheRead: number; cacheWrite: number }

export function costUsd(usage: Usage, price: ModelPrice): number {
  const perToken = (p: number) => p / 1_000_000;
  return usage.input_tokens * perToken(price.input)
       + usage.output_tokens * perToken(price.output)
       + (usage.cache_read_input_tokens ?? 0) * perToken(price.cacheRead)
       + (usage.cache_creation_input_tokens ?? 0) * perToken(price.cacheWrite);
}

export async function enforceBudget(tenantId: string, estimatedUsd: number) {
  const spentToday = await costStore.spentToday(tenantId);
  const limit = await costStore.dailyLimit(tenantId);
  if (spentToday + estimatedUsd > limit) {
    throw new BudgetExceededError('Daily AI usage limit reached for this organisation.');
  }
}
```

Record **every** call: feature, step, tenant, user, model, prompt version, tokens (input, output, cached), cost, latency, outcome. Then build dashboards: cost per feature, per tenant, per completed task, trend over time. Alert on anomalies (a tenant suddenly 10x normal usage is either a bug, abuse, or a big customer onboarding, and you want to know which).

### 3.5 Semantic caching

**Exact caching** stores results by a hash of the full request; it only hits for identical requests. **Semantic caching** embeds the question and reuses an answer if a previous question was very similar ("What's the DTI limit for SBL-7?" vs "SBL-7 max DTI?").

Cautions:

- **Tenant and permission scoping** in the cache key (file 05: shared caches leak data).
- **Similarity thresholds** must be strict; similar questions can need different answers ("max DTI for SBL-7" vs "max DTI for SBL-8" look very similar to an embedding).
- **Invalidate** when source documents change.
- Good for FAQ-style traffic; risky for anything personalised or numeric.

### 3.6 Onboarding link: caching an expensive LLM result

Your **SBFE rules** design is a textbook cost and consistency control:

- The mapping document's field list is read by the AI **once per version per dataset**, stored as `OnboardingLayout` + `OnboardingLayoutField`, and reused by every onboarding.
- A **SQL application lock per dataset** (`sp_getapplock`) makes concurrent onboardings wait for the first one to read the rules, instead of all of them calling the model at once (the "thundering herd" or "cache stampede" problem).
- A sanity check refuses a list with **less than half** the mappable fields of the previous version (a truncated answer).
- Each onboarding **pins** the version it started with, so results are reproducible; a superseded version is flagged, and moving to the new version is an explicit action.

In an interview: *"The rules came from an LLM reading a document, which is slow, costly and slightly variable. So we treated the result as versioned reference data: read once under a lock, validated, stored, pinned per onboarding, and refreshed only when SBFE deactivated the version."*

---

## 4. Rate limits and retries

### 4.1 Rate limits

Providers limit how much you can send: **requests per minute**, **input tokens per minute**, **output tokens per minute**, sometimes per model, and sometimes concurrent requests. Exceeding them returns **HTTP 429**, often with a `retry-after` header. Providers can also return **5xx** or **overloaded** errors under load.

Plan for them:

- Know your limits per model; request increases ahead of launches.
- **Throttle on your side** with a concurrency limiter or token bucket, especially for batch jobs and evals.
- **Prioritise**: interactive user requests before background jobs. Separate API keys or workspaces per workload help isolate them.
- Spread big jobs over time, or use batch APIs.

### 4.2 Retries with exponential backoff and jitter

**Exponential backoff** waits longer after each failure (e.g. 1 s, 2 s, 4 s, 8 s). **Jitter** adds randomness so many clients do not retry at the same instant. Retry only **retryable** errors.

| Error | Retry? |
|---|---|
| 429 rate limited | Yes, honour `retry-after` |
| 500, 502, 503, 504, overloaded | Yes, with backoff |
| Network errors, timeouts | Yes (carefully; see idempotency) |
| 400 invalid request | No. Fix the request. |
| 401/403 auth | No. Alert. |
| 404 model not found | No. Config error (often a retired model id). |
| Refusal (HTTP 200 with a refusal stop reason) | No blind retry. Log; route to fallback or human. |
| Validation failure of the output | Repair-retry with feedback (file 02), capped. |

Official SDKs usually retry 429/5xx/connection errors automatically a couple of times with backoff; configure `maxRetries` and `timeout` rather than writing your own wrapper around them. For raw HTTP clients, write it once in your gateway:

```ts
async function withRetry<T>(fn: () => Promise<T>, opts = { attempts: 5, baseMs: 1000, maxMs: 30_000 }): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (err: any) {
      const status: number | undefined = err?.status;
      const retryable = status === 429 || (status !== undefined && status >= 500) || err?.code === 'ECONNRESET';
      if (!retryable || attempt >= opts.attempts) throw err;

      const retryAfterSec = Number(err?.headers?.['retry-after']);
      const backoff = Math.min(opts.maxMs, opts.baseMs * 2 ** (attempt - 1));
      const delay = Number.isFinite(retryAfterSec) ? retryAfterSec * 1000 : backoff / 2 + Math.random() * (backoff / 2);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

In .NET, use the standard resilience stack on `HttpClient` (Microsoft.Extensions.Http.Resilience, built on Polly):

```csharp
builder.Services.AddHttpClient<IOnboardingChatService, OnboardingChatService>(c =>
    {
        c.Timeout = Timeout.InfiniteTimeSpan;          // let the resilience pipeline own timeouts
    })
    .AddStandardResilienceHandler(o =>
    {
        o.Retry.MaxRetryAttempts = 3;                  // exponential backoff with jitter by default
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(180);
        o.TotalRequestTimeout.Timeout = TimeSpan.FromMinutes(8);
        o.CircuitBreaker.SamplingDuration = TimeSpan.FromMinutes(10);  // must be ≥ 2 × attempt timeout
    });
```

### 4.3 Retries and idempotency

Retrying a **model call** is usually safe (it has no side effects, apart from cost). Retrying a **tool that does something** (sends an email, inserts a record) is not, unless the tool is **idempotent**: same request id, same effect once. Pass an idempotency key (e.g. `onboardingId + step + attempt-group`) and deduplicate.

Also beware **non-streaming timeouts**: a request that times out on your side may still complete (and be billed) on the provider's side.

---

## 5. Timeouts, fallbacks and circuit breakers

### 5.1 Timeouts

Every model call needs a timeout that matches its job:

| Call type | Typical timeout approach |
|---|---|
| Interactive chat (streaming) | Short TTFT timeout (e.g. tens of seconds); long overall stream timeout; user can cancel |
| Short structured extraction | Tight timeout (seconds to a minute) |
| Long analysis or reasoning | Minutes; run it async (section 6) |
| Agent loop | Per-step timeout plus an overall wall-clock limit |

Your NX1 client uses a 180-second timeout, sized to how long the platform really takes. Size timeouts from **measured p99**, not guesses, and re-check them when models or prompts change (reasoning models can take longer).

### 5.2 Fallbacks

When the primary path fails, what then?

| Fallback | Example |
|---|---|
| **Another model, same provider** | Primary model overloaded → a sibling model |
| **Another provider or platform** | Direct API down → same model via a cloud platform (e.g. Bedrock), or a different provider. Needs prompts and evals that work on both. |
| **Degraded feature** | RAG answer unavailable → show search results without a generated answer |
| **Cached or precomputed result** | Show the last known mapping for this bank |
| **Human queue** | "We'll review this and get back to you" |
| **Clear failure** | A specific, actionable message with a retry option (your safety-gate message telling members to remove PII columns is this) |

Some providers now offer built-in fallback behaviour (for example, automatically retrying a refused request on a designated fallback model). Check what your provider supports.

Fallback models must be **evaluated too**. A silent fallback to a weaker model can lower quality without anyone noticing; log and monitor fallback rates.

### 5.3 Circuit breakers

A **circuit breaker** stops calling a failing dependency for a while after repeated failures, so you fail fast (and use the fallback) instead of piling up slow, doomed requests. After a cool-down, it lets a few requests through to test recovery. Polly / .NET resilience and libraries like `opossum` (Node) implement it.

---

## 6. Async and background jobs for long calls

### 6.1 Why

HTTP requests have limits: load balancers, API gateways and browsers time out; users close tabs; servers restart. LLM work that takes more than a few tens of seconds (large file analysis, multi-step agents, batch jobs, document ingestion) should run **in the background**.

### 6.2 The pattern

```
 1. Client: POST /api/validations  {onboardingId}
 2. API: validate request, create job row (status=queued), enqueue job, return 202 + jobId
 3. Worker: picks job → status=running → calls model(s) → validates → saves result → status=done/failed
 4. Client: polls GET /api/validations/{jobId}  (or receives SSE / WebSocket / webhook / email)
 5. UI: shows progress, then the result; user can leave and come back
```

```ts
// API (Express)
app.post('/api/validations', async (req, res) => {
  const user = req.user!;                                          // from auth middleware
  const job = await jobs.create({ type: 'validate', onboardingId: req.body.onboardingId, userId: user.id, status: 'queued' });
  await queue.send({ jobId: job.id });                             // e.g. SQS, BullMQ, or a DB-backed queue
  res.status(202).json({ jobId: job.id });
});

app.get('/api/validations/:jobId', async (req, res) => {
  const job = await jobs.getForUser(req.params.jobId, req.user!.id);   // access check
  res.json({ status: job.status, progress: job.progress, result: job.status === 'done' ? job.result : undefined });
});

// Worker
queue.process(async ({ jobId }) => {
  const job = await jobs.markRunning(jobId);
  try {
    const result = await runValidation(job.onboardingId, p => jobs.updateProgress(jobId, p));
    await jobs.complete(jobId, result);
  } catch (err) {
    await jobs.fail(jobId, toSafeMessage(err));                     // never leak internals to users
    throw err;                                                      // let the queue retry if retryable
  }
});
```

### 6.3 Options

| Option | Fit |
|---|---|
| **Hangfire** (.NET) | You already use it; fine for in-process background jobs (use persistent storage, not in-memory, for jobs that must survive restarts) |
| **SQS + ECS worker / Lambda** | AWS-native queues; scale workers independently |
| **BullMQ (Redis)** | Node job queues with retries and progress |
| **Temporal / Step Functions** | Long, multi-step workflows with human waits (file 04) |
| **Provider batch APIs** | Large offline workloads at a discount; results within hours |

### 6.4 Things to get right

- **Idempotent jobs** (a retried job must not double-apply results).
- **Visibility timeouts** longer than the job's maximum duration (SQS), or heartbeats.
- **Dead-letter queues** for jobs that keep failing, with alerts.
- **Progress reporting** for the UI.
- **Cancellation**.
- **Concurrency limits** aligned with provider rate limits.


---

## 7. Observability

### 7.1 What you need to see

**Observability** means being able to understand what your system did and why, from its outputs (logs, metrics, traces). For LLM systems you need the usual (errors, latency) **plus** AI-specific data:

| Signal | Examples |
|---|---|
| **Traces** | One trace per user request, with a **span** per step: retrieval, rerank, each LLM call, each tool call, validation. Shows where time and tokens went. |
| **LLM call details** | Model id, prompt id@version, parameters, input/output token counts, cached tokens, stop reason, latency, TTFT, cost, retry count, fallback used |
| **Content (carefully)** | Prompts and responses, **redacted**, for debugging and evals; access-controlled; retention-limited; or sampled |
| **Quality signals** | Validation failures, repairs, guardrail triggers, refusals, user feedback, judge scores on samples |
| **Business outcomes** | Task completed? Mapping accepted unchanged? Onboarding submitted? |
| **Cost** | Per call, per task, per feature, per tenant, per day |

A **trace** is the full record of one request's journey through the system; a **span** is one timed operation inside it (with attributes like model and tokens). Traces nest: an agent run span contains step spans, which contain LLM and tool spans.

```
 Trace: POST /api/ask  (2.9 s, $0.0041)
 ├── span: input_guardrails            12 ms
 ├── span: embed_query                 85 ms
 ├── span: hybrid_retrieval            40 ms   (40 candidates)
 ├── span: rerank (claude-haiku-5-5)  610 ms   in=6.1k out=180
 ├── span: generate (claude-sonnet-5-5) 2.0 s  in=4.8k (cached 3.1k) out=310  stop=end_turn
 ├── span: verify_citations              3 ms   warnings=0
 └── span: output_guardrails             8 ms
```

### 7.2 Tools

| Tool | What it is |
|---|---|
| **OpenTelemetry (OTel)** | Vendor-neutral standard for traces, metrics and logs. Has **GenAI semantic conventions** (standard attribute names for model, tokens, etc.). Export to any backend (Datadog, Grafana, Honeycomb, New Relic, AWS X-Ray/CloudWatch, Azure Monitor). Some model SDKs can emit OTel spans themselves. |
| **Langfuse** | Open-source LLM observability: traces, prompt management, evals, cost tracking. Self-hostable (good for data control). |
| **LangSmith** | LangChain's platform for tracing, evals and datasets; works with or without LangChain. |
| **Others** | Arize Phoenix, Helicone, Braintrust, Datadog LLM Observability, provider consoles. |

For a bank-facing product, prefer **self-hosted** or **in-your-cloud** options, or send only redacted content and metadata to SaaS tools, after a vendor risk review.

### 7.3 Instrumenting an LLM call with OpenTelemetry (TypeScript)

```ts
import { trace, SpanStatusCode } from '@opentelemetry/api';
import Anthropic from '@anthropic-ai/sdk';

const tracer = trace.getTracer('ai-service');
const client = new Anthropic();

export async function tracedCreate(
  params: Anthropic.MessageCreateParamsNonStreaming,
  meta: { feature: string; promptId: string; promptVersion: string; tenantId: string }
) {
  return tracer.startActiveSpan(`llm ${meta.feature}`, async span => {
    span.setAttributes({
      'gen_ai.system': 'anthropic',                       // GenAI semantic-convention style attributes;
      'gen_ai.request.model': params.model,               // check the current spec for exact names
      'gen_ai.request.max_tokens': params.max_tokens,
      'app.prompt.id': meta.promptId,
      'app.prompt.version': meta.promptVersion,
      'app.tenant.id': meta.tenantId,
      'app.feature': meta.feature
    });
    const started = Date.now();
    try {
      const res = await client.messages.create(params);
      span.setAttributes({
        'gen_ai.response.model': res.model,
        'gen_ai.response.finish_reasons': [res.stop_reason ?? 'unknown'],
        'gen_ai.usage.input_tokens': res.usage.input_tokens,
        'gen_ai.usage.output_tokens': res.usage.output_tokens,
        'app.usage.cache_read_tokens': res.usage.cache_read_input_tokens ?? 0,
        'app.latency_ms': Date.now() - started
      });
      // Prompt/response content: record only redacted text, and only if policy allows.
      return res;
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

### 7.4 Logging content safely

Prompt and response content is invaluable for debugging and building eval sets, and dangerous for privacy. Policy options:

1. **Metadata only** in general logs (ids, counts, tokens, versions). This is what your onboarding activity log does.
2. **Redacted content** in a separate, access-controlled store with short retention.
3. **Sampled content** for quality review, with consent and anonymisation.
4. **Full content** only in secure environments where policy allows (e.g. internal test tenants).

### 7.5 Alerts worth having

- Error rate and 429 rate per model.
- p95 latency per route above threshold.
- Validation failure / repair rate jumps (prompt or model regression).
- Refusal rate jumps.
- Guardrail triggers (injection, PII) spikes.
- Cost per tenant or per feature above daily budget; sudden usage spikes.
- Fallback usage above normal.
- Provider deprecation notices for models in use (put them in your calendar).

---

## 8. Versioning prompts and models

### 8.1 What to version

Treat the **whole AI configuration** as a versioned unit, because any part can change behaviour:

```
 ai-config "column-mapping" v12 =
   prompt: column-mapping@7
   model: claude-sonnet-5-5
   effort: medium
   output schema: MappingResult@3
   retrieval settings: (n/a)
   validation rules: mapping-rules@4
```

Record the config version on every output, so you can answer "what produced this?" for any record.

### 8.2 Model versions

- **Pin exact model ids** in configuration. Some providers offer aliases that move to newer versions automatically; convenient, but behaviour can change under you. For regulated features, pin and upgrade deliberately.
- **Track deprecation schedules.** Providers retire models; plan upgrades months ahead.
- **Upgrade like a dependency:** run the full eval set on the new model, compare quality, latency, cost and token counts (tokenizers can change), adjust prompts if needed, roll out gradually (section 9).
- **Read migration notes.** New model versions sometimes change API behaviour (for example, which parameters are accepted, how reasoning is configured, whether prefilled responses are allowed). Code written for one generation can fail with 400 errors on the next.

### 8.3 Reproducibility

Exact reproduction is impossible (sampling and provider changes), but you can make behaviour **traceable**: config version, model id, prompt version, inputs by reference, outputs and validation results. Your **pinned layout version per onboarding** is reproducibility in practice: the same onboarding always evaluates against the same rules, even after SBFE publishes new ones.

---

## 9. A/B testing and safe rollouts

### 9.1 Release strategies

| Strategy | How | Use for |
|---|---|---|
| **Offline eval gate** | New config must pass the eval set before any production traffic | Always |
| **Shadow mode** | New config runs on real traffic in parallel; outputs are logged, not shown | Comparing safely on real inputs; costs double during the test |
| **Canary** | Small % of traffic (or internal users / one friendly tenant) gets the new config; watch metrics | Model upgrades, big prompt changes |
| **A/B test** | Random split; compare business and quality metrics with statistical care | Product decisions (does the new assistant increase task completion?) |
| **Feature flags** | Turn features or configs on/off per tenant instantly | Every AI feature; kill switch |

### 9.2 What to compare

- **Quality:** eval scores, validation failure rate, user overrides, judge scores on samples, human review outcomes.
- **Business:** task completion, time to complete, support tickets, conversion.
- **Operations:** latency p50/p95, error rate, cost per task.

Assign users (or tenants) consistently to a variant (hash the user id) so their experience is stable, and log the variant with every output.

### 9.3 Statistical care

LLM outputs vary, and business metrics are noisy. Decide the metric and the sample size **before** the test, run long enough, and do not stop the moment one variant looks better. For many internal tools, a well-designed offline eval plus a careful canary is more practical than a formal A/B test.

---

## 10. Privacy and data residency

### 10.1 Questions to answer for every AI feature

1. **What data is sent** to the model provider? (Minimise: samples, not files; redacted where possible.)
2. **Where is it processed?** (Region, country.) Some providers and cloud platforms let you choose or restrict the processing geography.
3. **Is it retained, and for how long?** Provider default retention; zero-data-retention or reduced-retention options; abuse monitoring retention.
4. **Is it used for training?** Business/API terms generally exclude training on customer data by default, but **verify in the contract**.
5. **Who are the sub-processors?**
6. **What is logged on our side**, where, and for how long?
7. **Can we honour data subject requests** (access, deletion) for data stored in prompts, logs, caches, vector indexes and eval sets?

### 10.2 Data residency options

| Option | Notes |
|---|---|
| **Cloud platform in your region** (e.g. Amazon Bedrock in a chosen AWS region) | Data stays in your cloud account boundary and region; uses your IAM, VPC endpoints (PrivateLink), CloudTrail; often the easiest path through security review |
| **Provider regional processing controls** | Some first-party APIs offer settings to keep inference in a geography; check availability per model |
| **Self-hosted open-weight models** | Full control; lower quality on hard tasks; GPU operations burden |
| **Hybrid** | Redact or pseudonymise in your region; send only non-sensitive context to the model |

### 10.3 Secrets

- API keys in a secrets manager (AWS Secrets Manager, SSM Parameter Store, Azure Key Vault, .NET user-secrets locally), never in code or committed config. (Your project's guidance already says this for the NX1 PSK.)
- Separate keys per environment and per workload (production, CI evals, batch), each with spending limits where the provider supports them.
- Rotate keys; alert on unusual usage.
- Prefer short-lived credentials (IAM roles for Bedrock; workload identity federation where providers support it) over long-lived keys.

---

## 11. Deploying on AWS

### 11.1 Bedrock vs the direct API

**Amazon Bedrock** is AWS's managed service for foundation models: Claude models and others (Amazon's own, Meta Llama, Mistral, and more) behind AWS APIs, billed through your AWS account. The **direct API** means calling the model provider's own API (e.g. Anthropic's API) over the internet with a provider API key.

| | Amazon Bedrock | Direct provider API |
|---|---|---|
| **Auth** | AWS IAM roles and policies; no long-lived provider key | Provider API key (store in Secrets Manager) |
| **Network** | VPC endpoints (PrivateLink); traffic stays on AWS network | Public internet (TLS); egress from your VPC |
| **Billing and procurement** | On your AWS bill; existing AWS agreements; often easier vendor approval | Separate vendor contract and invoice |
| **Data residency** | Choose AWS region; cross-region inference options | Provider's processing locations and options |
| **Compliance tooling** | CloudTrail logging, AWS compliance programs, model invocation logging to S3/CloudWatch (configure carefully: it can capture content) | Provider's compliance documentation |
| **Feature timing** | New models and features may arrive at a different pace; some features differ; check availability | Newest models and features usually first |
| **SDK** | AWS SDK, or provider SDKs with a Bedrock client (e.g. Anthropic's SDKs include Bedrock clients); model ids use a provider prefix (e.g. `anthropic.`) | Provider SDK |
| **Extras** | Bedrock Guardrails, Knowledge Bases (managed RAG), Agents, batch inference, provisioned throughput | Provider features (e.g. prompt caching, citations, batch, files, tool runners, agent SDKs) |
| **Multi-model** | Several providers behind one API and one bill | One provider per integration |

**Rule of thumb for a fintech on AWS:** Bedrock is often the default because of IAM, PrivateLink, regional control, CloudTrail and procurement. Use the direct API when you need a model or feature not yet available on Bedrock, and get it through security review. Either way, keep your code behind an internal gateway interface so you can switch.

Shape of a Bedrock call with the AWS SDK (check current SDK docs; the Converse API is a model-agnostic option):

```ts
import { BedrockRuntimeClient, ConverseCommand } from '@aws-sdk/client-bedrock-runtime';

const bedrock = new BedrockRuntimeClient({ region: 'us-east-1' });   // credentials from the IAM role

const out = await bedrock.send(new ConverseCommand({
  modelId: process.env.BEDROCK_MODEL_ID,          // a Claude model id or inference profile id from the Bedrock console
  system: [{ text: 'You are a concise assistant for loan officers.' }],
  messages: [{ role: 'user', content: [{ text: 'Explain DTI in two sentences.' }] }],
  inferenceConfig: { maxTokens: 500 }
}));

console.log(out.output?.message?.content?.[0]?.text, out.usage);
```

### 11.2 Lambda vs ECS (Fargate) for AI services

| | AWS Lambda | Amazon ECS on Fargate |
|---|---|---|
| **Model** | Functions run per event; scale to zero | Long-running containers; you set min/max tasks |
| **Max duration** | 15 minutes per invocation | Unlimited |
| **Streaming responses** | Supported via response streaming (e.g. Lambda function URLs for Node); API Gateway has its own integration timeouts | Natural: any HTTP server with SSE/WebSockets behind an ALB |
| **Cold starts** | Yes (seconds for large packages) | No (tasks are warm) |
| **Concurrency** | Each invocation handles one request; long LLM waits mean many concurrent invocations | One container handles many concurrent requests while waiting on I/O (efficient for I/O-bound LLM calls) |
| **Cost profile** | Pay per ms of execution, **including time spent waiting for the model** | Pay for running tasks; efficient at steady load |
| **Good for** | Event-driven jobs: document ingestion on S3 upload, queue workers (SQS), scheduled evals, low-traffic APIs | Chat APIs with streaming, RAG services, agent workers, MCP servers, anything long-running or steady |

**Typical architecture:**

```
                       ┌──────────────── VPC ─────────────────────────────────────┐
 Users ─► CloudFront ─► ALB ─► ECS Fargate: API + AI service (streaming SSE)       │
                       │         │            │             │                    │
                       │         │            │             └─► Bedrock (VPC endpoint)
                       │         │            │                 or provider API via NAT
                       │         │            └─► RDS PostgreSQL + pgvector        │
                       │         └─► SQS ─► ECS worker / Lambda (ingest, long jobs)│
                       │  S3 (uploads) ─► event ─► Lambda (parse, chunk, embed) ──┘
                       │  Secrets Manager · CloudWatch / X-Ray / OTel collector    │
                       └──────────────────────────────────────────────────────────┘
```

### 11.3 Other AWS pieces you will use

- **S3** for uploaded documents and files (encryption at rest, bucket policies, lifecycle rules).
- **RDS / Aurora PostgreSQL** with pgvector for vectors and app data; **OpenSearch** if you need its search features.
- **SQS** for job queues; **Step Functions** for workflows (or Temporal on ECS).
- **Secrets Manager** for provider keys; **KMS** for encryption keys.
- **CloudWatch**, **X-Ray** or an **OTel collector** for observability.
- **WAF** in front of public endpoints; **IAM** least-privilege roles per service.
- **Textract** for OCR of scanned documents; **Comprehend** for PII detection.

### 11.4 Containerising an AI service

```dockerfile
# Multi-stage build for a Node AI service
FROM node:22-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node                                   # do not run as root
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

Configuration (model ids, prices, limits) comes from environment variables or a config service; secrets from Secrets Manager injected by ECS; nothing sensitive baked into the image.

---

## 12. Fine-tuning: when it is worth it

### 12.1 The options, in order

| Approach | Changes | Cost to try | Best for |
|---|---|---|---|
| **Prompting** (instructions, examples, schemas) | Behaviour per request | Minutes | Almost everything. Start here. |
| **RAG** | Knowledge available per request | Days | Private, changing, citable knowledge |
| **Tools** | Abilities (exact data, computation, actions) | Days | Facts from systems of record; arithmetic; actions |
| **Fine-tuning** | The model's weights | Weeks; needs data, evals, ops | Consistent form, style or narrow tasks at scale |

### 12.2 What fine-tuning is good at

- **Consistent output format or style** that prompting cannot pin down reliably.
- **Narrow, high-volume classification or extraction**, where a **small fine-tuned model** can match a large general model at much lower cost and latency.
- **Domain language** a model handles poorly (specialised jargon, unusual formats).
- **Shorter prompts**: behaviour learned in weights instead of long instructions every time.
- **Distillation**: train a small model on the outputs of a large one (with permission under the provider's terms) for a specific task.

### 12.3 What it is bad at

- **Adding facts** that change (policies, rates). Use RAG.
- **Citations and access control.** Fine-tuned knowledge cannot be traced or filtered per user.
- **Fixing a vague task.** If humans cannot agree on the right output, fine-tuning learns the confusion.
- **Small data.** You typically need hundreds to thousands of high-quality examples.

### 12.4 Decision checklist

Fine-tune only if **all** are true:

1. You have a stable, well-defined task with an **eval set** showing prompting + RAG fall short **or** cost/latency at scale is the problem.
2. You have (or can create) **enough high-quality labelled examples**, cleaned of PII.
3. The **volume** justifies it (savings × calls > training + maintenance cost).
4. You can **maintain** it: retrain when data or base models change, evaluate each version, host or pay for the fine-tuned model.
5. Your provider/platform supports fine-tuning for a suitable model (availability varies), or you are prepared to fine-tune and host an open-weight model.

**Techniques you may hear about:** full fine-tuning (all weights; expensive), **LoRA / parameter-efficient fine-tuning** (train small adapter weights; cheaper, common for open-weight models), **preference tuning** (e.g. DPO on pairs of better/worse outputs).

### 12.5 Onboarding example

Could the column-mapping task be fine-tuned? Possibly, later: you would accumulate **human-approved mappings** from many onboardings (your reusable mappings and member corrections are labelled data). With thousands of examples, a small fine-tuned model might map common columns cheaply and quickly, with the large model kept for ambiguous cases (routing). But only once evals show the general model is too costly or inconsistent, and the data is anonymised. Until then, **dynamic few-shot** (retrieve similar approved mappings as examples, file 02) gets much of the benefit without training.

---

## 13. Production readiness checklist

**Quality**
- [ ] Eval set (with negative, adversarial and high-stakes cases) passes; baseline recorded
- [ ] Structured outputs validated; repair retries capped; human fallback defined

**Reliability**
- [ ] Timeouts sized from measured p99; retries with backoff for retryable errors only
- [ ] Fallback model/path evaluated; circuit breaker; clear user-facing failure messages
- [ ] Long work runs async with idempotent jobs, progress and resume

**Cost**
- [ ] Token usage and cost logged per call/task/tenant; dashboards and budget alerts
- [ ] Prompt caching verified (cache read tokens > 0); routing and effort tuned per route

**Security and privacy**
- [ ] Input/output guardrails; PII minimised and redacted; no secrets in prompts
- [ ] Least-privilege tools; approvals for side effects; tenant isolation tests
- [ ] Provider data terms reviewed (retention, training, region); secrets in a manager

**Operations**
- [ ] Traces with model, prompt version, tokens, latency; alerts configured
- [ ] Model and prompt versions pinned and logged with outputs; deprecation dates tracked
- [ ] Feature flag / kill switch; canary plan; rollback plan; runbook

**Compliance**
- [ ] Audit trail of AI outputs and human decisions; system card; data flow diagram reviewed

---

## 14. Common mistakes

1. **Calling the model from the frontend** with a real API key.
2. **No timeouts**, or one global timeout for every kind of call.
3. **Retrying 400s and refusals**; or no retries for 429/5xx.
4. **Retrying side-effecting tools** without idempotency.
5. **Measuring average latency** instead of p95/p99.
6. **Cost per call** instead of cost per completed task.
7. **No per-tenant budgets**, so one tenant (or a bug) burns the monthly budget.
8. **Long LLM calls inside HTTP requests** behind gateways that time out.
9. **Hangfire/queues with in-memory storage** for jobs that must survive restarts.
10. **Logging raw prompts with PII** to a SaaS tool without review.
11. **Floating model aliases** in regulated features; surprise behaviour changes.
12. **Silent fallbacks** to weaker models without monitoring.
13. **Lambda for long streaming chat** without checking duration, streaming and gateway limits.
14. **Fine-tuning to add knowledge**, or before building an eval set.
15. **No kill switch.**

---

## Key takeaways

- An LLM feature is a **layered system**: frontend, app API, AI service layer, LLM gateway, async jobs, data and observability. Your onboarding portal already has most of these layers.
- **Latency:** stream, shorten outputs, choose smaller models and lower effort where quality holds, cache, parallelise, precompute, and design progress UX. Measure p95/p99.
- **Cost:** prompt caching, model routing, shorter outputs, less input, batch APIs, result caching, budgets; measure **cost per completed task**.
- **Rate limits and failures** are normal: backoff with jitter for retryable errors, idempotency, timeouts sized from data, evaluated fallbacks, circuit breakers.
- **Long work goes async**: job row, queue, worker, progress, idempotency, dead-letter queue.
- **Observe everything**: traces with model, prompt version, tokens, cost and latency; log content only in redacted, controlled ways; alert on quality and cost signals.
- **Version and pin** prompts, models and the whole AI config; roll out with eval gates, shadow, canary and flags.
- **AWS:** Bedrock for IAM, PrivateLink, regional control and procurement; direct API for newest features. ECS Fargate for streaming APIs and long-running services; Lambda for event-driven jobs.
- **Fine-tune last**, for form and scale, never for changing knowledge.

---

## Interview questions

**1. Describe the architecture of an LLM feature in a production web app.**
Frontend with streaming and review UI; an app API handling auth, flags and rate limits; an AI service layer with prompts, retrieval, tools, validation and guardrails; an LLM gateway for retries, timeouts, fallbacks, routing and token accounting; async job processing for long work; data stores for state, audit and vectors; and observability across all of it.

**2. How do you reduce latency of an LLM feature?**
Stream; generate fewer output tokens; use smaller models or lower effort where evals allow; prompt caching for long prefixes; send less input; parallelise independent calls; cache results; precompute; avoid agent loops on hot paths; and design progress UX. Track p95/p99.

**3. How do you control LLM costs?**
Prompt caching, model routing, concise structured outputs, less input via better retrieval, effort tuning, batch APIs for offline work, result caching, deterministic rules before model calls, and per-tenant budgets with dashboards and alerts. Measure cost per completed task.

**4. What is model routing?**
Sending each request to the cheapest model that can handle it: static by task type, via a classifier, or as a cascade that escalates to a larger model when validation fails or confidence is low. Validate routes with evals.

**5. How does prompt caching reduce cost and latency?**
The provider reuses the processed form of an identical prompt prefix, billing cached tokens at a discount and shortening time to first token. It needs stable content first and variable content last.

**6. How do you handle rate limits?**
Know limits per model, throttle on your side with concurrency limits, prioritise interactive traffic, separate keys per workload, use batch APIs for bulk work, and retry 429s with exponential backoff and jitter, honouring retry-after.

**7. Which errors should you retry?**
429, 5xx, overloaded and network errors, with backoff. Not 400, auth errors, model-not-found or refusals. Output validation failures get a capped repair retry with feedback.

**8. How do you handle LLM calls that take several minutes?**
Run them as background jobs: return 202 with a job id, process in a worker, report progress, let the client poll or subscribe, make jobs idempotent, and use dead-letter queues and alerts.

**9. What do you log for each LLM call?**
Feature and step, tenant and user, model id, prompt version, parameters, input/output/cached tokens, cost, latency and time to first token, stop reason, retries, fallback used, and validation outcomes. Content only redacted and under policy.

**10. What tools do you use for LLM observability?**
OpenTelemetry with GenAI semantic conventions exported to the existing APM, plus an LLM-focused tool such as Langfuse (self-hostable) or LangSmith for traces, prompt versions and evals, chosen with data residency in mind.

**11. How do you upgrade to a new model version safely?**
Pin the current version, run the full eval set on the new one, compare quality, latency, cost and token counts, read migration notes for API changes, adjust prompts, then shadow or canary it with flags, monitor and keep a rollback.

**12. Bedrock or the direct Anthropic API for a bank?**
Bedrock is often preferred for IAM, PrivateLink, regional processing, CloudTrail and procurement. The direct API gets the newest models and features first. Keep an internal gateway interface so you can switch, and decide per feature availability and compliance.

**13. Lambda or ECS for an LLM chat service?**
ECS Fargate for streaming chat and long-running or steady services: no 15-minute limit, no cold starts, and one container serves many concurrent I/O-bound requests. Lambda suits event-driven jobs like ingestion on S3 upload, queue workers and scheduled evals.

**14. When is fine-tuning worth it?**
For a stable, well-defined task where evals show prompting and RAG fall short on form or consistency, or where volume makes a small fine-tuned model much cheaper, and you have enough clean labelled data and can maintain it. Not for adding changing knowledge.

**15. How do you prevent a cache stampede of expensive LLM calls?**
Serialise the first computation with a lock per key (for example a SQL application lock per dataset, as in my onboarding portal), let other requests wait and read the stored result, validate it, and version it so consumers can pin a version.

**16. What is a circuit breaker and why use it with LLM providers?**
It stops calling a failing dependency after repeated failures, failing fast to a fallback, then tests recovery after a cool-down. It prevents slow, doomed requests piling up during provider outages.

**17. How do you handle data residency requirements?**
Minimise and redact data, process in-region through a cloud platform or provider regional controls, confirm retention and no-training terms, keep logs, caches and vector stores in-region, and self-host open-weight models only when data cannot leave.

**18. How do you A/B test a prompt change?**
Pass offline evals first, then split traffic consistently by user or tenant, log the variant with each output, compare predefined quality, business and operational metrics with enough sample size, and use shadow or canary releases when risk is higher.

