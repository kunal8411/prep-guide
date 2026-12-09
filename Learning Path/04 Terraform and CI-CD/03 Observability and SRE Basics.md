# Observability and SRE Basics

> Your app is deployed. Now: how do you know it is working, find out why it is slow, get woken up only for real problems, and learn from incidents? This guide covers logs, metrics and traces, OpenTelemetry, Prometheus/Grafana and CloudWatch, SLOs and error budgets, alerting, on-call, postmortems and DORA metrics.

## What you will learn

- The difference between monitoring and observability.
- The three pillars (logs, metrics, traces) plus events and profiles, and when to use each.
- Structured logging with Serilog (.NET) and pino (Node.js), and correlation IDs.
- OpenTelemetry: the API, SDKs, auto-instrumentation, the Collector, exporters and OTLP.
- Prometheus and Grafana, and AWS CloudWatch (metrics, logs, alarms, dashboards, X-Ray, Application Signals).
- Distributed tracing and sampling.
- The RED and USE methods and the four golden signals.
- SLIs, SLOs, SLAs and error budgets, with burn-rate alerting.
- Alerting that does not page you for noise.
- On-call, incident management, postmortems and runbooks.
- DORA metrics.

## Table of contents

1. [Why observability](#1-why-observability)
2. [Monitoring vs observability](#2-monitoring-vs-observability)
3. [The signals: logs, metrics, traces, events, profiles](#3-the-signals-logs-metrics-traces-events-profiles)
4. [Logs and structured logging](#4-logs-and-structured-logging)
5. [Serilog for .NET](#5-serilog-for-net)
6. [pino for Node.js](#6-pino-for-nodejs)
7. [Correlation IDs and context propagation](#7-correlation-ids-and-context-propagation)
8. [Metrics](#8-metrics)
9. [Prometheus and Grafana](#9-prometheus-and-grafana)
10. [Distributed tracing](#10-distributed-tracing)
11. [OpenTelemetry](#11-opentelemetry)
12. [AWS CloudWatch and X-Ray](#12-aws-cloudwatch-and-x-ray)
13. [What to measure: RED, USE and the golden signals](#13-what-to-measure-red-use-and-the-golden-signals)
14. [SLI, SLO, SLA and error budgets](#14-sli-slo-sla-and-error-budgets)
15. [Alerting without noise](#15-alerting-without-noise)
16. [On-call and incident management](#16-on-call-and-incident-management)
17. [Postmortems](#17-postmortems)
18. [Runbooks](#18-runbooks)
19. [DORA metrics](#19-dora-metrics)
20. [Putting it together for an ECS app](#20-putting-it-together-for-an-ecs-app)
21. [Common mistakes](#21-common-mistakes)
22. [Key takeaways](#key-takeaways)
23. [Interview questions](#interview-questions)

---

## 1. Why observability

Once software runs in production, things go wrong in ways you did not predict: one customer's requests are slow, the database connection pool runs out at 9:05 every Monday, a third-party API returns errors for 2% of calls, a new release uses twice the memory.

Without good telemetry, the conversation goes like this: "Users say it is slow." "Is it slow?" "Not for me." "Can you check the logs?" "Which server? Which logs?" Hours pass.

With good telemetry: an alert fires because the 95th-percentile latency SLO is burning fast; the dashboard shows the slowdown started at 14:02 right after deployment 1.4.2; a trace of a slow request shows 2.8 seconds spent in one SQL query; the logs for that trace show the query and the missing index. Fixed in 20 minutes.

**Telemetry** means data your system emits about itself: logs, metrics, traces. **SRE** (Site Reliability Engineering) is the discipline, started at Google, of running production systems with software-engineering methods: measure reliability, set targets, automate toil, learn from failures.

---

## 2. Monitoring vs observability

**Monitoring** is watching known indicators and alerting when they cross thresholds: CPU above 80%, error rate above 1%, disk almost full. It answers questions you **knew to ask in advance** ("known unknowns").

**Observability** is a property of a system: how well you can understand its **internal state from the outside**, using the telemetry it emits, including for problems **you did not predict** ("unknown unknowns"). The term comes from control theory.

Analogy: monitoring is the warning lights on a car dashboard (oil, temperature, fuel). Observability is the mechanic's diagnostic port that lets you ask any question about the engine when something strange happens that has no warning light.

| | Monitoring | Observability |
|---|---|---|
| Question | "Is it broken?" | "Why is it broken, and for whom?" |
| Based on | Predefined dashboards and thresholds | Rich, high-detail telemetry you can slice in new ways |
| Good at | Known failure modes | Novel failures in complex, distributed systems |
| Relationship | A subset of what observability enables | Includes monitoring |

In practice you need both. Monitoring tells you something is wrong; observability helps you find out why. A system becomes observable when it emits **high-quality, correlated, high-context** telemetry: structured logs with request IDs, metrics with useful labels, traces across service boundaries.

---

## 3. The signals: logs, metrics, traces, events, profiles

The "three pillars of observability" are logs, metrics and traces. Two more signals are increasingly important: events and profiles.

### 3.1 Overview

| Signal | What it is | Example | Strength | Weakness |
|---|---|---|---|---|
| **Log** | A timestamped record of something that happened | `2026-12-09T10:15:02Z ERROR Payment failed for order 42: card declined` | Full detail and context about one event | Large volume, expensive to store and search; hard to see trends |
| **Metric** | A number measured over time, with labels | `http_requests_total{route="/api/orders",status="500"} = 17` | Cheap, fast to query, perfect for dashboards and alerts | Loses detail; cannot tell you *which* request |
| **Trace** | The path of one request through all services, made of spans with timings | `GET /checkout` 1.2s -> `OrderService.Create` 0.9s -> `INSERT orders` 0.8s | Shows where time goes and which service failed in a distributed system | Needs instrumentation in every service; usually sampled |
| **Event** | A discrete, meaningful occurrence, often wide (many fields) | "Deployment 1.4.2 started", "Feature flag X turned on", or a wide per-request event | Explains *changes*; easy to correlate with graph spikes | Overlaps with logs; needs discipline |
| **Profile** | Where CPU time and memory are spent inside the code, sampled continuously | Flame graph showing 40% CPU in JSON serialisation | Finds the exact function causing slowness or memory use | Specialist tooling; newest signal (OpenTelemetry profiling still maturing) |

### 3.2 How they work together

```
  ALERT (metric)       "p95 latency of /checkout > 1s for 10 min"
        |
        v
  DASHBOARD (metrics)  latency up since 14:02, only /checkout, only region eu-west-2
        |                 + EVENT marker: "deploy 1.4.2 at 14:01"
        v
  TRACES               slow /checkout traces: 85% of time in "SELECT ... FROM order_lines"
        |
        v
  LOGS (by trace id)   "Query plan: table scan on order_lines (4.1M rows)"
        |
        v
  PROFILE (optional)   CPU hot spot confirmed in the data access layer
```

The key to moving between signals is **correlation**: every log line carries the **trace ID**, metrics can carry **exemplars** (sample trace IDs attached to a metric data point), and all signals share the same **resource attributes** (service name, version, environment).

### 3.3 Cardinality: the hidden cost

**Cardinality** is the number of unique combinations of label values for a metric. `http_requests_total` with labels `route` (20 values) and `status` (5 values) has 100 time series. Add `user_id` with 1 million users and you have 100 million series: the metrics system becomes slow and very expensive.

Rule: **metric labels must have a small, bounded set of values** (route template, status code class, region, version). High-cardinality details (user ID, order ID, full URL with IDs) belong in **logs and traces**, not metric labels.

---

## 4. Logs and structured logging

### 4.1 Log levels

| Level | Use for | Example |
|---|---|---|
| **Trace / Verbose** | Very detailed step-by-step diagnostics; off in production | "Entering method X with args..." |
| **Debug** | Developer diagnostics; usually off in production | "Cache miss for key orders:42" |
| **Information** | Normal significant events | "Order 42 created", "Request finished in 120 ms" |
| **Warning** | Something unexpected but handled | "Retrying call to payment API (attempt 2)" |
| **Error** | An operation failed | "Payment failed for order 42" with exception |
| **Critical / Fatal** | The app cannot continue | "Cannot connect to database at startup" |

Set the minimum level per environment and per category (e.g. `Microsoft.AspNetCore` at Warning to cut noise), and be able to change it without redeploying (configuration).

### 4.2 Unstructured vs structured logs

Unstructured (plain text):

```
2026-12-09 10:15:02 INFO Order 42 created for customer 1001 in 120ms
```

To find "all orders slower than 100 ms for customer 1001" you need fragile regular expressions.

**Structured logging** writes each event as data (usually JSON) with named fields:

```json
{
  "timestamp": "2026-12-09T10:15:02.123Z",
  "level": "Information",
  "message": "Order 42 created for customer 1001 in 120 ms",
  "template": "Order {OrderId} created for customer {CustomerId} in {ElapsedMs} ms",
  "OrderId": 42,
  "CustomerId": 1001,
  "ElapsedMs": 120,
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "service": "acme-web",
  "version": "1.4.2",
  "environment": "prod"
}
```

Now any log tool can filter `ElapsedMs > 100 and CustomerId = 1001` directly, count by `OrderId`, and jump to the trace by `traceId`.

The **message template** (`Order {OrderId} created`) is also valuable: all events with the same template are the same *kind* of event, so you can count "how many times did this happen" even though each rendered message differs.

### 4.3 What to log, and what never to log

Log:

- Requests (method, route, status, duration) - usually one summary line per request.
- Business events (order created, file uploaded, payment failed).
- Errors with exception details and context (IDs, not data dumps).
- Calls to external dependencies that fail or are slow.
- Start-up configuration summary (without secrets) and version.

Never log:

- Passwords, tokens, API keys, connection strings, session cookies.
- Full card numbers, national ID numbers (e.g. SSNs), bank account numbers.
- Personal data beyond what is necessary (GDPR and similar laws); prefer IDs over names and emails.
- Whole request/response bodies by default.

Use the logging library's **redaction/destructuring** features and code review to enforce this. Leaked secrets in logs are a common security incident.

### 4.4 Where logs go in containers

The **twelve-factor** rule: the app writes logs to **stdout/stderr** as a stream; the platform collects and ships them. In ECS on Fargate the `awslogs` log driver sends container stdout to **CloudWatch Logs** (or the FireLens/Fluent Bit sidecar routes them elsewhere: OpenSearch, Datadog, S3). Do not write log files inside containers; they vanish with the container.

Common log backends: **CloudWatch Logs** (with Logs Insights queries), **Amazon OpenSearch Service** / Elasticsearch with Kibana (the "ELK" stack), **Grafana Loki** (indexes only labels, cheap storage), **Datadog, Splunk, New Relic, Seq** (great for Serilog during development).

Set **retention** on purpose (e.g. 14 days in dev, 90 days in prod, archive to S3 for longer compliance needs). Unlimited retention silently becomes a large bill.

---

## 5. Serilog for .NET

**Serilog** is the most popular structured logging library for .NET. It plugs into the standard `ILogger<T>` interface, so your code does not depend on it directly.

### 5.1 Packages

```bash
dotnet add package Serilog.AspNetCore        # includes console sink and ASP.NET Core integration
dotnet add package Serilog.Expressions       # flexible JSON output templates
dotnet add package Serilog.Enrichers.Environment
```

### 5.2 Configuration in `Program.cs`

```csharp
using Serilog;
using Serilog.Templates;

// A bootstrap logger catches errors during start-up, before configuration is loaded.
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Services.AddSerilog((services, lc) => lc
        .ReadFrom.Configuration(builder.Configuration)       // levels from appsettings
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()                             // properties pushed per request
        .Enrich.WithMachineName()
        .Enrich.WithProperty("service", "acme-web")
        .Enrich.WithProperty("version", Environment.GetEnvironmentVariable("APP_VERSION") ?? "dev")
        .Enrich.WithProperty("environment", builder.Environment.EnvironmentName)
        .WriteTo.Console(new ExpressionTemplate(
            "{ {timestamp: @t, level: @l, message: @m, template: @mt, exception: @x, " +
            "traceId: @tr, spanId: @sp, ..@p} }\n")));

    var app = builder.Build();

    // One summary log line per HTTP request instead of several noisy framework lines.
    app.UseSerilogRequestLogging(options =>
    {
        options.EnrichDiagnosticContext = (diag, http) =>
        {
            diag.Set("UserId", http.User.FindFirst("sub")?.Value ?? "anonymous");
            diag.Set("ClientIp", http.Connection.RemoteIpAddress?.ToString());
        };
    });

    app.MapGet("/health", () => Results.Ok("healthy"));
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
```

`appsettings.json`:

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
        "System.Net.Http.HttpClient": "Warning"
      }
    }
  }
}
```

The `ExpressionTemplate` produces one JSON object per line with clear field names. `@tr` and `@sp` are the current trace and span IDs (from `System.Diagnostics.Activity`), so every log line links to its trace. Fields that have no value (for example `exception` when there is none) are left out.

### 5.3 Writing good log statements

```csharp
public class OrderService(ILogger<OrderService> logger)
{
    public async Task<Order> CreateAsync(CreateOrder cmd)
    {
        // Good: message template with named properties
        logger.LogInformation("Creating order for customer {CustomerId} with {LineCount} lines",
            cmd.CustomerId, cmd.Lines.Count);

        try
        {
            var order = await SaveAsync(cmd);
            logger.LogInformation("Order {OrderId} created", order.Id);
            return order;
        }
        catch (PaymentException ex)
        {
            // Good: the exception object is passed first, so the stack trace is kept
            logger.LogError(ex, "Payment failed for customer {CustomerId}", cmd.CustomerId);
            throw;
        }
    }
}
```

Mistakes to avoid:

```csharp
// Bad: string interpolation destroys the structure (no OrderId property, unique message each time)
logger.LogInformation($"Order {order.Id} created");

// Bad: logging a whole object may leak personal data and creates huge log lines
logger.LogInformation("Order {@Order}", order);   // @ = destructure all properties
```

For high-performance hot paths, .NET's **`LoggerMessage` source generator** creates strongly typed, allocation-free log methods:

```csharp
public static partial class Log
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Information, Message = "Order {OrderId} created")]
    public static partial void OrderCreated(ILogger logger, int orderId);
}
```

### 5.4 Scopes: adding context to every line

```csharp
using (logger.BeginScope(new Dictionary<string, object> { ["TenantId"] = tenantId }))
{
    // every log line inside here carries TenantId
}
```

Or with Serilog's `LogContext.PushProperty("TenantId", tenantId)` in a middleware.

### 5.5 Logging to OpenTelemetry instead

An alternative to Serilog's console JSON is to send logs through OpenTelemetry (`builder.Logging.AddOpenTelemetry(...)` with an OTLP exporter, or Serilog's `Serilog.Sinks.OpenTelemetry` sink). Then logs, metrics and traces all flow through the same Collector. For ECS with CloudWatch, JSON to stdout is the simplest and most robust starting point.

---

## 6. pino for Node.js

**pino** is a fast JSON logger for Node.js. `pino-http` adds request logging for Express/Fastify-style servers (Fastify uses pino built in).

```bash
npm install pino pino-http
npm install --save-dev pino-pretty     # human-readable output for local development only
```

```js
// logger.js
const pino = require('pino');

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  base: {
    service: 'acme-api',
    version: process.env.APP_VERSION || 'dev',
    environment: process.env.NODE_ENV || 'development'
  },
  timestamp: pino.stdTimeFunctions.isoTime,
  formatters: {
    level: (label) => ({ level: label })          // "level":"info" instead of "level":30
  },
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token'],
    censor: '[REDACTED]'
  }
});

module.exports = logger;
```

```js
// app.js
const express = require('express');
const { randomUUID } = require('node:crypto');
const pinoHttp = require('pino-http');
const logger = require('./logger');

const app = express();

app.use(
  pinoHttp({
    logger,
    genReqId: (req, res) => {
      const id = req.headers['x-correlation-id'] || randomUUID();
      res.setHeader('x-correlation-id', id);
      return id;
    },
    customLogLevel: (req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info')
  })
);

app.post('/orders', async (req, res) => {
  req.log.info({ customerId: req.body.customerId }, 'creating order');   // child logger with reqId
  // ...
  res.status(201).json({ id: 42 });
});

app.listen(8080, () => logger.info({ port: 8080 }, 'listening'));
```

Output (one line, shown formatted):

```json
{"level":"info","time":"2026-12-09T10:15:02.123Z","service":"acme-api","version":"1.4.2",
 "environment":"production","req":{"id":"9b2f...","method":"POST","url":"/orders"},
 "customerId":1001,"msg":"creating order"}
```

Notes:

- pino's API puts the **object first, message second**: `logger.info({ orderId }, 'created')`.
- Do not use `pino-pretty` in production; it is slow and breaks JSON parsing.
- With OpenTelemetry's Node auto-instrumentation, the pino instrumentation adds `trace_id` and `span_id` to every log record automatically.


---

## 7. Correlation IDs and context propagation

### 7.1 The problem

One user click can cause a browser call to your API, which calls two other services and a database, and also puts a message on a queue for a background worker. Each component writes its own logs. Without a shared ID, you cannot tell which log lines belong to the same user action.

A **correlation ID** is a unique ID created at the start of a request and passed along to everything that request touches. Every log line includes it. Then "show me everything about this request" is one query.

### 7.2 W3C Trace Context: the standard way

Today the standard correlation ID is the **trace ID** from the **W3C Trace Context** specification, carried in the `traceparent` HTTP header:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             |  |                                |                |
             |  trace-id (16 bytes, hex)         parent span id   flags (01 = sampled)
             version
```

Optionally `tracestate` carries vendor-specific data, and **baggage** (`baggage` header) carries your own key-value pairs (for example `tenant.id=17`) to downstream services.

.NET (since .NET Core 3.0, W3C by default since .NET 5) and OpenTelemetry SDKs read and write `traceparent` **automatically** for incoming ASP.NET Core requests and outgoing `HttpClient` calls. In .NET the current context is `System.Diagnostics.Activity.Current`; its `TraceId` is what Serilog's `@tr` prints.

```
 Browser/ALB --> API (.NET)                 --> Pricing service (Node)       --> DB
                 traceId 4bf9...                traceId 4bf9... (same!)
                 span A                         span B (parent = A)
                 logs: traceId=4bf9...          logs: trace_id=4bf9...
```

### 7.3 Returning the ID to the user

Return the trace ID in a response header (or in error pages: "Error reference: 4bf92f35..."), so a support ticket can contain it and engineers can jump straight to the trace and logs.

```csharp
app.Use(async (context, next) =>
{
    context.Response.OnStarting(() =>
    {
        var traceId = System.Diagnostics.Activity.Current?.TraceId.ToString();
        if (traceId is not null) context.Response.Headers["X-Trace-Id"] = traceId;
        return Task.CompletedTask;
    });
    await next();
});
```

ASP.NET Core's `ProblemDetails` responses (`AddProblemDetails()`) already include a `traceId` field in error responses.

### 7.4 Across queues and background jobs

HTTP headers propagate automatically, but messages on SQS, SNS, Kafka or Hangfire jobs do not unless you add the context to the message (as message attributes) and restore it in the consumer. OpenTelemetry instrumentation for messaging libraries does this for many systems; for custom jobs, store the `traceparent` string with the job and start the consumer's activity with it as the parent (or as a **span link** when one job processes many messages).

### 7.5 Do I still need a custom `X-Correlation-ID`?

Often no: the trace ID does the job. Some teams keep a business-level correlation ID (for example an onboarding session ID or order ID) as a log property in addition, because it spans *many* requests over days, while a trace ID covers one request.

---

## 8. Metrics

### 8.1 What a metric is

A **metric** is a numeric measurement over time. Each data point has a **name**, a **value**, a **timestamp** and **labels** (also called dimensions, tags or attributes).

```
http_server_request_duration_seconds_count{route="/api/orders", method="POST", status="201"}  1524  @ 10:15:00
```

A **time series** is the sequence of values for one exact combination of name and labels.

### 8.2 Metric types

| Type | Behaviour | Examples | How you read it |
|---|---|---|---|
| **Counter** | Only goes up (resets to 0 on restart) | Requests served, errors, bytes sent | Look at the **rate** of increase: requests per second |
| **Gauge** | Goes up and down; a current value | Memory in use, queue length, active connections, temperature | The current value, min/max/avg over time |
| **Histogram** | Counts observations into **buckets** (e.g. <=0.1s, <=0.25s, <=0.5s, <=1s...) plus a sum and count | Request duration, response size | **Percentiles** (p50, p95, p99) calculated from buckets, aggregatable across instances |
| **Summary** | Percentiles calculated in the client | Older Prometheus clients | Cannot be aggregated across instances; prefer histograms |

### 8.3 Why averages lie: percentiles

If 99 requests take 100 ms and 1 takes 10 seconds, the **average** is about 200 ms - looks fine. But 1% of users wait 10 seconds. **Percentiles** describe the distribution:

- **p50 (median)**: half of requests are faster than this.
- **p95**: 95% are faster; the slowest 5% are slower.
- **p99**: the "tail latency" that your unhappiest users feel. With many requests per page, most users hit the p99 regularly.

Use p95/p99 for latency SLOs and alerts, not averages.

Also: **you cannot average percentiles** across servers (the average of two p95s is not the p95 of the whole). Histograms solve this because buckets can be added up first and the percentile computed after.

### 8.4 Custom metrics in .NET

.NET has a built-in metrics API (`System.Diagnostics.Metrics`) that OpenTelemetry and Prometheus exporters read.

```csharp
using System.Diagnostics.Metrics;

public class OrderMetrics
{
    private readonly Counter<long> _ordersCreated;
    private readonly Histogram<double> _orderValue;

    public OrderMetrics(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create("Acme.Web");
        _ordersCreated = meter.CreateCounter<long>("acme.orders.created", unit: "{order}",
            description: "Number of orders created");
        _orderValue = meter.CreateHistogram<double>("acme.orders.value", unit: "USD");
    }

    public void OrderCreated(string channel, double value)
    {
        _ordersCreated.Add(1, new KeyValuePair<string, object?>("channel", channel)); // web / api: bounded
        _orderValue.Record(value);
    }
}

// registration
builder.Services.AddSingleton<OrderMetrics>();
```

ASP.NET Core (since .NET 8) already emits standard metrics such as `http.server.request.duration` (a histogram with route, method and status labels) and Kestrel connection metrics, following OpenTelemetry semantic conventions.

---

## 9. Prometheus and Grafana

### 9.1 Prometheus

**Prometheus** is an open-source metrics system (CNCF project). Key ideas:

- **Pull model**: Prometheus **scrapes** (fetches) metrics over HTTP from each target's `/metrics` endpoint every 15-60 seconds. Targets are found through **service discovery** (Kubernetes, ECS via exporters, EC2, static lists).
- **Time series database** stored locally, with labels.
- **PromQL**: a query language for selecting and aggregating series.
- **Alerting rules** evaluated by Prometheus, with notifications handled by **Alertmanager** (grouping, deduplication, silencing, routing to Slack/Teams/PagerDuty/email).

```
 +---------+   scrape /metrics   +------------+   alerts   +--------------+   +---------+
 | app pods|<--------------------| Prometheus |----------->| Alertmanager |-->| PagerDuty|
 +---------+                     +------------+            +--------------+   | Teams    |
 | exporters (node, mysql) |           ^                                      +---------+
                                       | PromQL
                                  +---------+
                                  | Grafana |
                                  +---------+
```

The text format your app exposes:

```
# HELP http_server_request_duration_seconds Duration of HTTP server requests.
# TYPE http_server_request_duration_seconds histogram
http_server_request_duration_seconds_bucket{http_route="/api/orders",le="0.1"} 1300
http_server_request_duration_seconds_bucket{http_route="/api/orders",le="0.25"} 1490
http_server_request_duration_seconds_bucket{http_route="/api/orders",le="+Inf"} 1524
http_server_request_duration_seconds_sum{http_route="/api/orders"} 141.7
http_server_request_duration_seconds_count{http_route="/api/orders"} 1524
```

Exposing it: in .NET, the OpenTelemetry Prometheus exporter (`OpenTelemetry.Exporter.Prometheus.AspNetCore`, check whether it is still marked pre-release) or the `prometheus-net` library; in Node, `prom-client`. **Exporters** expose metrics for things you did not write: `node_exporter` (Linux hosts), `mysqld_exporter`, `blackbox_exporter` (probes URLs).

### 9.2 PromQL essentials

```promql
# Requests per second over the last 5 minutes, per route
sum by (http_route) (rate(http_server_request_duration_seconds_count[5m]))

# Error ratio (5xx / all)
sum(rate(http_server_request_duration_seconds_count{http_response_status_code=~"5.."}[5m]))
/
sum(rate(http_server_request_duration_seconds_count[5m]))

# p95 latency across all instances
histogram_quantile(0.95,
  sum by (le) (rate(http_server_request_duration_seconds_bucket[5m])))

# Memory per container, top 5
topk(5, container_memory_working_set_bytes)
```

- `rate(counter[5m])` = per-second increase over 5 minutes (handles counter resets).
- `sum by (label)` = aggregate, keeping only that label.
- `=~` = regex match.

An alerting rule:

```yaml
groups:
  - name: api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_server_request_duration_seconds_count{http_response_status_code=~"5.."}[5m]))
          / sum(rate(http_server_request_duration_seconds_count[5m])) > 0.02
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "API 5xx error ratio above 2% for 10 minutes"
          runbook_url: "https://wiki.example.com/runbooks/api-high-error-rate"
```

`for: 10m` means the condition must hold for 10 minutes before firing, which removes short blips.

### 9.3 Grafana

**Grafana** is an open-source visualisation tool. It connects to many **data sources** - Prometheus, Loki (logs), Tempo (traces), CloudWatch, X-Ray, Elasticsearch, SQL databases - and builds **dashboards** with panels (time series graphs, stat panels, tables, heatmaps). It also has its own alerting.

Good dashboard practices:

- One **service overview** dashboard per service: request rate, error rate, latency percentiles (RED), saturation (CPU, memory, connection pool), plus deployment annotations.
- Use **variables** (dropdowns for environment, service, instance) instead of copying dashboards.
- Top row answers "is it healthy?"; lower rows help investigation.
- Keep dashboards in Git (JSON or via Terraform's Grafana provider) so they are reviewed and reproducible.

The "LGTM" stack from Grafana Labs: **L**oki (logs), **G**rafana (UI), **T**empo (traces), **M**imir (scalable Prometheus-compatible metrics). On AWS, **Amazon Managed Service for Prometheus** (AMP) and **Amazon Managed Grafana** (AMG) are managed versions.

---

## 10. Distributed tracing

### 10.1 Traces and spans

A **trace** is the full journey of one request. It is made of **spans**. A **span** is one unit of work with a name, start time, duration, status, attributes, and a parent span (except the root).

```
Trace 4bf92f35...  (total 1,240 ms)

GET /api/checkout                                 [==========================================] 1240 ms  (root span, API)
  |- AuthService.Validate                         [==]                                          60 ms
  |- POST pricing-service /quote                     [=======]                                 310 ms
  |    |- SELECT prices                                [=====]                                 220 ms
  |- OrderRepository.Insert                                   [==========================]     820 ms
  |    |- INSERT INTO orders                                  [=========================]      800 ms  <-- the problem
  |- SQS SendMessage order-created                                                       [=]    25 ms
```

This **waterfall** view instantly shows where the time went. Each span has:

- **Trace ID** (shared by all spans of the trace) and **span ID**.
- **Parent span ID**.
- **Name** (`GET /api/checkout`, `INSERT orders`).
- **Kind**: server, client, internal, producer, consumer.
- **Attributes**: `http.request.method=GET`, `http.route=/api/checkout`, `http.response.status_code=200`, `db.system=mysql`, `user.tier=gold`.
- **Status**: OK or Error (with exception events).
- **Events** (timestamped notes inside the span) and **links** (relations to other traces, e.g. a batch job processing messages from many traces).

### 10.2 Instrumentation

**Instrumentation** is the code that creates spans. Two kinds:

- **Automatic**: libraries for ASP.NET Core, HttpClient, SqlClient, EF Core, Express, `pg`, `mysql2`, AWS SDK and so on create spans for you. You get 80% of the value with a few lines of setup.
- **Manual**: you create spans for important business operations.

### 10.3 Sampling

Tracing every request in a busy system is expensive. **Sampling** decides which traces to keep.

- **Head sampling**: the decision is made at the start of the trace (e.g. keep 10%), and passed downstream in the `traceparent` flags so all services agree. Simple and cheap, but it may drop the one interesting slow or failed request.
- **Tail sampling**: all spans are buffered (in the OpenTelemetry Collector) until the trace is complete, then a policy decides: keep all errors, all traces slower than 1 s, and 5% of the rest. Better results, more infrastructure.
- **ParentBased** sampler: follow the parent's decision; the most common SDK setting.

Rule of thumb: start with 100% in dev and a small percentage in prod, keep all errors with tail sampling if you can, and adjust to cost.

---

## 11. OpenTelemetry

### 11.1 What it is

**OpenTelemetry (OTel)** is an open, vendor-neutral standard and set of tools for generating and sending telemetry (traces, metrics, logs, and profiles in progress). It is a CNCF project formed in 2019 by merging OpenTracing and OpenCensus, and today almost every observability vendor supports it: AWS (X-Ray, CloudWatch), Grafana, Datadog, New Relic, Honeycomb, Elastic, Dynatrace, Azure Monitor.

Why it matters: you instrument your code **once** with OpenTelemetry and can switch backends by changing configuration, instead of rewriting code for a vendor's SDK.

### 11.2 The parts

```
 +-------------------------------- your service --------------------------------+
 |  your code --> OTel API (ActivitySource/Meter in .NET, @opentelemetry/api)     |
 |  libraries --> instrumentation (ASP.NET Core, HttpClient, SQL, Express...)     |
 |                      |                                                         |
 |                 OTel SDK: sampling, batching, resource (service.name...)       |
 |                      |  exporter (OTLP)                                        |
 +----------------------|---------------------------------------------------------+
                        v  OTLP (gRPC :4317 or HTTP :4318)
          +-------------------------------+
          |     OpenTelemetry Collector   |
          | receivers -> processors ->    |
          |               exporters       |
          +-------------------------------+
             |            |            |
             v            v            v
          X-Ray /      Prometheus /   Loki / CloudWatch Logs /
          Tempo /      CloudWatch     any vendor
          Jaeger       metrics
```

| Part | Role |
|---|---|
| **API** | Interfaces your code calls to create spans and metrics. Safe to use in libraries (no-op if no SDK is configured). In .NET the API is built into the runtime: `ActivitySource`/`Activity` for traces, `Meter` for metrics, `ILogger` for logs. |
| **SDK** | The implementation: sampling, batching, processors, exporters, resource detection. |
| **Instrumentation libraries** | Ready-made instrumentation for frameworks and clients. |
| **Exporter** | Sends data out. **OTLP** (OpenTelemetry Protocol) is the native format; others: Prometheus, console, Zipkin. |
| **Collector** | A separate process that receives, processes and exports telemetry. |
| **Semantic conventions** | Standard attribute names (`http.request.method`, `http.route`, `db.system`, `service.name`, `deployment.environment.name`) so tools understand data from any language. |
| **Resource** | Attributes describing the source: `service.name`, `service.version`, `deployment.environment.name`, cloud and container details. |

### 11.3 .NET setup

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.SqlClient      # SQL Server via Microsoft.Data.SqlClient
dotnet add package OpenTelemetry.Instrumentation.Runtime
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

Some instrumentation packages (for example SQL client and EF Core instrumentation) have spent long periods as pre-release versions. If `dotnet add package` reports that no stable version exists, add `--prerelease` and pin the version you tested.

```csharp
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var serviceVersion = Environment.GetEnvironmentVariable("APP_VERSION") ?? "dev";

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r
        .AddService(serviceName: "acme-web", serviceVersion: serviceVersion)
        .AddAttributes(new Dictionary<string, object>
        {
            ["deployment.environment.name"] = builder.Environment.EnvironmentName
        }))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation(o =>
        {
            // do not trace health checks: they are noise
            o.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health");
        })
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation()
        .AddSource("Acme.Web"))                    // our own ActivitySource
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Acme.Web"))                     // our own Meter
    .UseOtlpExporter();                            // one exporter for traces, metrics (and logs if enabled)
```

Configuration through standard environment variables (the same in every language):

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317      # the Collector (sidecar)
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.2                            # 20% of new traces
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=prod,team=payments
```

A manual span for a business operation:

```csharp
using System.Diagnostics;

public class OnboardingProcessor
{
    private static readonly ActivitySource Source = new("Acme.Web");

    public async Task ProcessFileAsync(Guid sessionId, Stream file)
    {
        using var activity = Source.StartActivity("ProcessUploadedFile");
        activity?.SetTag("onboarding.session_id", sessionId.ToString());

        try
        {
            var rows = await ParseAsync(file);
            activity?.SetTag("file.row_count", rows.Count);
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.AddException(ex);                // .NET 9+; older: record an event
            throw;
        }
    }
}
```

`StartActivity` returns `null` when nobody is listening (no SDK or not sampled), hence the `?.`.

### 11.4 Node.js setup

The quickest way is the auto-instrumentation package, loaded before your app:

```bash
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
```

```bash
export OTEL_SERVICE_NAME=acme-api
export OTEL_TRACES_EXPORTER=otlp
export OTEL_METRICS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_NODE_RESOURCE_DETECTORS=env,host,os,container
node --require @opentelemetry/auto-instrumentations-node/register app.js
```

This instruments `http`, Express, Fastify, `pg`, `mysql2`, `ioredis`, the AWS SDK, pino and more. For more control, create a `NodeSDK` in a `tracing.js` file and load it with `--require ./tracing.js`.

Manual spans in Node:

```js
const { trace, SpanStatusCode } = require('@opentelemetry/api');
const tracer = trace.getTracer('acme-api');

async function priceQuote(items) {
  return tracer.startActiveSpan('priceQuote', async (span) => {
    try {
      span.setAttribute('quote.item_count', items.length);
      return await calculate(items);
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw err;
    } finally {
      span.end();                                   // always end spans
    }
  });
}
```

### 11.5 The Collector

The **OpenTelemetry Collector** is a separate binary that receives telemetry, processes it, and exports it to one or more backends. Why use it instead of exporting straight from the app:

- The app only knows "send OTLP to localhost"; backend credentials and choices live in the Collector.
- **Batching, retries and buffering** happen outside your app.
- **Processing**: drop noisy spans, remove sensitive attributes, add resource attributes, tail sampling.
- **Fan-out**: send the same data to two backends during a migration.

Deployment patterns: **agent** (a sidecar container next to each app or a daemon per host) and **gateway** (a central, scaled Collector service). Often both: agents forward to a gateway.

A configuration:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 25
  batch: {}
  attributes/strip-pii:
    actions:
      - key: user.email
        action: delete
  resourcedetection:
    detectors: [env, ecs, ec2]

exporters:
  awsxray: {}                       # traces to AWS X-Ray
  awsemf:                           # metrics to CloudWatch as Embedded Metric Format logs
    namespace: Acme/App
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resourcedetection, attributes/strip-pii, batch]
      exporters: [awsxray]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resourcedetection, batch]
      exporters: [awsemf]
```

A **pipeline** connects receivers -> processors -> exporters for one signal type. Processor order matters: `memory_limiter` first, `batch` last.

Distributions: the upstream **otelcol-contrib** (all community components) and vendor distributions such as **AWS Distro for OpenTelemetry (ADOT)**, which bundles AWS exporters and is supported by AWS. AWS has also been adding direct OTLP ingestion to CloudWatch and X-Ray and supports receiving OTLP in the CloudWatch agent; check current AWS documentation for the endpoint options available in your region.


---

## 12. AWS CloudWatch and X-Ray

**Amazon CloudWatch** is AWS's built-in monitoring service. Every AWS service sends metrics to it automatically, so it is the natural starting point for an app on ECS.

### 12.1 CloudWatch Metrics

- Metrics live in **namespaces** (`AWS/ECS`, `AWS/ApplicationELB`, `AWS/RDS`, or your own like `Acme/App`).
- Each metric has **dimensions** (CloudWatch's word for labels), e.g. `ClusterName`, `ServiceName`, `LoadBalancer`, `TargetGroup`.
- **Statistics**: `Average`, `Sum`, `Minimum`, `Maximum`, `SampleCount`, and percentiles such as `p95`, `p99`.
- **Period**: the aggregation interval (60 s is standard; "high-resolution" custom metrics go down to 1 s).

Useful built-in metrics for an ECS + ALB + RDS app:

| Namespace | Metric | Why |
|---|---|---|
| `AWS/ApplicationELB` | `RequestCount`, `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count`, `TargetResponseTime` (use p95/p99), `HealthyHostCount`, `UnHealthyHostCount` | RED for the whole app as users see it |
| `AWS/ECS` | `CPUUtilization`, `MemoryUtilization` (per service) | Saturation |
| `ECS/ContainerInsights` | Task counts, per-task CPU/memory, network, restarts (needs Container Insights) | Deeper container view |
| `AWS/RDS` | `CPUUtilization`, `DatabaseConnections`, `FreeStorageSpace`, `FreeableMemory`, `ReadLatency`, `WriteLatency` | Database health |

**Custom metrics** can be sent with the `PutMetricData` API, or more cheaply and simply with the **Embedded Metric Format (EMF)**: you write a specially structured JSON log line, and CloudWatch extracts metrics from it automatically. The OpenTelemetry `awsemf` exporter uses EMF.

Cost note: each custom metric (each unique name + dimension combination) is billed monthly, so the cardinality warning applies here too.

### 12.2 CloudWatch Logs and Logs Insights

Container stdout goes to a **log group** (`/ecs/acme-prod-app`) made of **log streams** (one per task). **Logs Insights** is a query language for log groups. With the structured JSON from Serilog above, fields are discovered automatically:

```
# Errors in the last hour, newest first
fields @timestamp, level, message, traceId
| filter level = "Error"
| sort @timestamp desc
| limit 50
```

```
# Slowest requests by route (from Serilog request logging)
fields RequestPath, Elapsed
| filter ispresent(Elapsed)
| stats count() as requests, avg(Elapsed) as avgMs, pct(Elapsed, 95) as p95Ms by RequestPath
| sort p95Ms desc
```

```
# Everything for one trace
fields @timestamp, level, message
| filter traceId = "4bf92f3577b34da6a3ce929d0e0e4736"
| sort @timestamp asc
```

```
# Error count over time in 5-minute buckets
filter level = "Error"
| stats count() by bin(5m)
```

**Metric filters** turn log patterns into metrics (e.g. count lines where `level = "Error"`), which you can then alarm on. **Subscription filters** stream logs to Lambda, Kinesis/Firehose or OpenSearch.

### 12.3 CloudWatch Alarms

An **alarm** watches one metric (or a metric math expression) and changes state: `OK`, `ALARM`, `INSUFFICIENT_DATA`. On state change it can notify an **SNS topic** (email, SMS, Lambda, chat integrations, PagerDuty/Opsgenie), trigger autoscaling, or (via the ECS deployment configuration) roll back a deployment.

Key settings:

- `period` and `evaluation_periods` / `datapoints_to_alarm`: "3 out of 5 one-minute periods" ("M out of N") avoids alarming on a single spike.
- `treat_missing_data`: what to do when there is no data (e.g. `notBreaching` for error counts, because no errors means no data points).
- **Metric math**: combine metrics, e.g. error rate = 5xx / requests.
- **Composite alarms**: combine alarms with AND/OR to reduce noise ("page only if error rate is high AND traffic is above minimum").
- **Anomaly detection**: alarms on deviations from a learned band instead of a fixed threshold.

A Terraform example: page when more than 2% of requests return 5xx for 5 of the last 5 minutes.

```hcl
resource "aws_cloudwatch_metric_alarm" "alb_5xx_rate" {
  alarm_name          = "acme-prod-5xx-rate"
  alarm_description   = "More than 2% of requests are 5xx. Runbook: https://wiki.example.com/runbooks/5xx"
  comparison_operator = "GreaterThanThreshold"
  threshold           = 2
  evaluation_periods  = 5
  datapoints_to_alarm = 5
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
  ok_actions          = [aws_sns_topic.alerts.arn]

  metric_query {
    id          = "rate"
    expression  = "IF(requests > 50, 100 * errors / requests, 0)"   # ignore very low traffic
    label       = "5xx rate %"
    return_data = true
  }

  metric_query {
    id = "errors"
    metric {
      namespace   = "AWS/ApplicationELB"
      metric_name = "HTTPCode_Target_5XX_Count"
      period      = 60
      stat        = "Sum"
      dimensions  = { LoadBalancer = var.alb_arn_suffix }
    }
  }

  metric_query {
    id = "requests"
    metric {
      namespace   = "AWS/ApplicationELB"
      metric_name = "RequestCount"
      period      = 60
      stat        = "Sum"
      dimensions  = { LoadBalancer = var.alb_arn_suffix }
    }
  }
}
```

### 12.4 Dashboards

CloudWatch dashboards show metrics, logs queries and alarms on one page, and can be managed by Terraform (`aws_cloudwatch_dashboard` with a JSON body). A complete dashboard is built in the hands-on projects guide.

### 12.5 X-Ray, Transaction Search and Application Signals

- **AWS X-Ray** is AWS's distributed tracing service: service maps, trace waterfalls, and analytics. It accepts W3C-format trace IDs, so OpenTelemetry traces work. AWS now recommends OpenTelemetry (ADOT or OTLP) for new instrumentation instead of the legacy X-Ray SDKs and daemon, which are being moved into maintenance mode.
- **CloudWatch Transaction Search** (2024+) stores all spans as structured logs, so you can search 100% of spans and keep a sample as full traces.
- **CloudWatch Application Signals** (2024+) uses OpenTelemetry data to build per-service dashboards (RED metrics per operation and dependency), a service map, and **SLOs** defined in the console or Terraform.
- **CloudWatch Synthetics** runs **canaries**: scripts that call your endpoints or click through your UI every few minutes from outside, so you detect outages even when there is no traffic.
- **Container Insights** (with "enhanced observability" for ECS since late 2024) gives detailed container-level metrics and curated dashboards.

### 12.6 CloudWatch vs Prometheus/Grafana vs SaaS

| | CloudWatch | Prometheus + Grafana (self-hosted or AWS managed) | SaaS (Datadog, New Relic, Honeycomb, Grafana Cloud) |
|---|---|---|---|
| Setup | Built in, AWS metrics automatic | More setup (scraping, storage) | Agent/OTel + account |
| Query power | Good (metric math, Logs Insights) | PromQL is very powerful | Very good, polished UIs |
| Multi-cloud / on-prem | AWS-centred | Anywhere | Anywhere |
| Cost model | Per metric, per GB logs ingested/stored, per alarm, per dashboard | Infrastructure + effort (or AMP/AMG usage) | Per host/GB/span; can get expensive |
| Good for | AWS-only teams starting out | Kubernetes-heavy, open-source preference | Teams wanting best-in-class UX quickly |

With OpenTelemetry in the middle, you can change backends later without touching application code.

---

## 13. What to measure: RED, USE and the golden signals

Three famous checklists help you decide what to put on dashboards and alerts.

### 13.1 RED (for request-driven services)

By Tom Wilkie. For every service (and ideally every endpoint):

- **R**ate: requests per second.
- **E**rrors: failed requests per second (or error ratio).
- **D**uration: latency distribution (p50, p95, p99).

RED describes **what users experience**. It is the first row of every service dashboard.

### 13.2 USE (for resources)

By Brendan Gregg. For every **resource** (CPU, memory, disk, network, connection pool, thread pool, queue):

- **U**tilization: how busy it is (% of time or capacity in use).
- **S**aturation: how much work is waiting (queue length, load average, pending requests, throttling).
- **E**rrors: error events (disk errors, dropped packets, failed allocations).

USE helps find **why** a service is slow: a saturated database connection pool, CPU throttling of a container, a full disk.

### 13.3 The four golden signals (Google SRE book)

**Latency, traffic, errors, saturation.** Essentially RED plus saturation. Two important details:

- Measure latency of **successful and failed requests separately**: a fast "500 Internal Server Error" can make average latency look better while things are broken.
- Saturation is often the earliest warning ("memory 90% full and growing").

| Use for | Method |
|---|---|
| APIs, web apps, microservices | RED / golden signals |
| Hosts, containers, databases, queues, pools | USE |
| Business | Domain metrics: orders per minute, files processed, sign-ups |

Business metrics are often the best alerts of all: "orders per minute dropped to zero" catches problems that technical metrics miss.

---

## 14. SLI, SLO, SLA and error budgets

### 14.1 Definitions

- **SLI (Service Level Indicator)**: a measurement of service quality from the user's view, usually a ratio of good events to all events.
  *Example: the proportion of HTTP requests to `/api/*` that return a non-5xx response in under 500 ms.*
- **SLO (Service Level Objective)**: a target for an SLI over a time window.
  *Example: 99.5% of requests are good over a rolling 28 days.*
- **SLA (Service Level Agreement)**: a contract with customers that includes consequences (credits, refunds) if a level is missed.
  *Example: 99.9% monthly availability or 10% service credit.*

Relationship: SLIs are measured; SLOs are internal goals; SLAs are external promises. **SLOs should be stricter than SLAs**, so you notice and react before breaking the contract.

```
   SLI (measured):   99.82%  ----------------------------------->
   SLO (internal):   99.5%   ------ the line we manage to -------
   SLA (contract):   99.0%   ------ the line that costs money ---
```

### 14.2 Good SLIs

| Type | SLI | Measured at |
|---|---|---|
| Availability | good requests / valid requests (good = not 5xx) | Load balancer logs/metrics (closest to users) |
| Latency | requests faster than threshold / valid requests | Load balancer or service histograms |
| Freshness | data updated within N minutes / all checks | Batch pipelines |
| Correctness | correct outputs / all outputs | Validation jobs |
| Durability | data retained / data written | Storage |

Measure as close to the user as practical (load balancer, synthetic probes, or real user monitoring in the browser) rather than CPU usage, which users do not feel.

### 14.3 The nines

| SLO | Allowed "bad" time per 30 days | Per year |
|---|---|---|
| 99% | 7 h 12 min | 3.65 days |
| 99.5% | 3 h 36 min | 1.83 days |
| 99.9% ("three nines") | 43 min 12 s | 8.77 h |
| 99.95% | 21 min 36 s | 4.38 h |
| 99.99% ("four nines") | 4 min 19 s | 52.6 min |

Each extra nine costs much more (redundancy, automation, on-call). **100% is the wrong target**: it is impossible, and users cannot tell the difference beyond what their own network and devices deliver. Choose the lowest SLO that keeps users happy.

### 14.4 Error budgets

The **error budget** is the amount of unreliability you are allowed: `1 - SLO`. With a 99.9% SLO over 30 days and 10 million requests, the budget is 0.1% = 10,000 bad requests (or 43 minutes of full outage).

The budget turns reliability into a shared, objective decision tool:

- **Budget left**: ship features, run experiments, take sensible risks.
- **Budget nearly spent**: slow down risky releases, prioritise reliability work (tests, fixes, capacity).
- **Budget exhausted**: per an agreed **error budget policy**, freeze non-critical releases until the SLI recovers, and do the reliability work.

This ends the classic fight between "dev wants to ship" and "ops wants stability": both sides agreed on the SLO in advance, and the data decides.

### 14.5 Burn rate alerting

**Burn rate** = how fast you are using the error budget compared with a steady pace. Burn rate 1 means you would use exactly the whole budget by the end of the window. Burn rate 10 means you would use it in a tenth of the window (3 days of a 30-day window).

Alerting on burn rate is much better than alerting on raw error thresholds, because it is tied to user impact over time. The Google SRE Workbook's recommended **multi-window, multi-burn-rate** alerts for a 30-day SLO:

| Severity | Long window | Short window | Burn rate | Budget used when it fires |
|---|---|---|---|---|
| Page | 1 hour | 5 minutes | 14.4 | 2% |
| Page | 6 hours | 30 minutes | 6 | 5% |
| Ticket | 3 days | 6 hours | 1 | 10% |

Both windows must exceed the burn rate: the long window proves it is significant; the short window proves it is still happening (so the alert resets quickly after recovery).

Example: SLO 99.9% (budget 0.1%). A burn rate of 14.4 means an error ratio of 14.4 x 0.1% = 1.44%. "Page if the error ratio is above 1.44% over the last hour AND over the last 5 minutes."

---

## 15. Alerting without noise

### 15.1 Why noise is dangerous

**Alert fatigue**: when people get many alerts that need no action, they start ignoring all alerts, including the real one. Noisy paging also burns out on-call engineers.

### 15.2 Principles

1. **Page only for user-facing symptoms that need urgent human action.** "Error rate SLO burning fast", "checkout down". Not "CPU at 85%" - high CPU with happy users is fine.
2. **Every alert must be actionable.** If the response is "ignore it", delete or downgrade it.
3. **Every page links to a runbook** (and a dashboard).
4. **Alert on symptoms, investigate with causes.** Causes (CPU, memory, queue depth) go on dashboards and into lower-severity notifications.
5. **Use duration and M-of-N conditions** (`for: 10m`, 3 of 5 datapoints) to ignore blips.
6. **Group and deduplicate**: one incident, one page, not 40 (one per task).
7. **Severity levels with routing**:

| Severity | Meaning | Delivery |
|---|---|---|
| **P1 / page** | Users are affected now; act immediately | Phone/push via PagerDuty/Opsgenie, any hour |
| **P2 / urgent** | Will affect users soon or partial impact | Chat channel + page in business hours |
| **P3 / ticket** | Needs attention this week (slow budget burn, disk 70%) | Work item created automatically |
| **Info** | Context only | Dashboard, log |

8. **Review alerts regularly**: after each on-call week, list every page; for each one ask "was it real, was it actionable, was it urgent?" and fix or delete the bad ones.
9. **Silence during planned maintenance** and inhibit dependent alerts (if the database is down, do not also page for every service that uses it).
10. **Test alerts**: an alert that never fired might be broken. Trigger it in a test environment.

### 15.3 Example: from noisy to useful

| Noisy alert | Problem | Better |
|---|---|---|
| CPU > 80% on any task | Normal under load; autoscaling handles it | Dashboard + P3 if sustained > 90% for 1 h with scaling at max |
| Any single 500 error | Constant pages | Error ratio SLO burn rate |
| Health check failed once | Blips during deployments | Unhealthy host count > 0 for 5 of 5 minutes, or SLO-based |
| Disk 80% | Not urgent | Ticket at 80%, page when forecast says full within 4 hours |
| 40 alerts when the DB fails | Confusion | Group by incident; inhibit downstream alerts |

---

## 16. On-call and incident management

### 16.1 On-call

**On-call** means a named engineer is responsible for responding to production alerts during a period (usually a week), with a backup. Healthy on-call:

- Rotations with enough people (at least 4-6 per rotation) so nobody is on call too often.
- Clear **escalation**: if the primary does not acknowledge within N minutes, page the secondary, then the manager.
- Compensation or time off for out-of-hours work.
- A handover each week: open issues, noisy alerts, ongoing risks.
- A limit on toil: if on-call is busy every night, fix the system rather than accept it.

### 16.2 What is an incident

An **incident** is an unplanned event that disrupts or degrades a service, or threatens to. Define **severity levels** in advance so nobody debates it at 3 a.m.:

| Severity | Example | Response |
|---|---|---|
| SEV1 | Production down for all users; data loss; security breach | All hands, incident commander, status page, exec updates every 30 min |
| SEV2 | Major feature broken or many users affected | Incident commander, updates every hour |
| SEV3 | Minor feature broken, workaround exists | Fix in normal working hours |

### 16.3 Roles in a serious incident

- **Incident Commander (IC)**: coordinates, decides, delegates. Does not debug.
- **Operations / technical lead(s)**: investigate and fix.
- **Communications lead**: updates stakeholders and the status page.
- **Scribe**: records the timeline (often the incident chat channel does this automatically).

On small teams one person may hold several roles, but separating "coordinating" from "debugging" helps even with two people.

### 16.4 The incident lifecycle

```
 Detect --> Triage --> Mitigate --> Resolve --> Follow up
 (alert,    (severity,  (restore     (fix root   (postmortem,
  user       IC, comms,  service:     cause       action items,
  report)    channel)    rollback,    properly)   runbook updates)
                          flag off,
                          scale up)
```

Key habits:

- **Mitigate before you investigate.** Rolling back a bad release in 5 minutes beats finding the bug in 2 hours while users suffer.
- **Communicate early and regularly**, even if the update is "still investigating, next update in 30 minutes".
- **One channel per incident** (e.g. `#inc-2026-12-09-checkout`), with a pinned summary.
- **Record the timeline** as you go: times of detection, actions, changes.
- **Do not make several changes at once**; you will not know which one helped.
- **Declare the end** explicitly, after metrics confirm recovery.

### 16.5 Key incident metrics

- **MTTD** (mean time to detect), **MTTA** (to acknowledge), **MTTR** (to recover/restore). Means are easily skewed by a few long incidents, so look at distributions too.
- Number of incidents by severity and by cause (deployments, dependencies, capacity, configuration).

---

## 17. Postmortems

A **postmortem** (also "incident review" or "post-incident review") is a written analysis after an incident, focused on learning and preventing recurrence.

### 17.1 Blameless

**Blameless** means the review looks for **systemic** causes, not a guilty person. "Engineer X ran the wrong command" becomes "Our tooling allowed a production command without confirmation, and the runbook was ambiguous." People who fear blame hide information, and then the organisation cannot learn. Blameless does not mean "no accountability"; it means accountability for improving the system.

### 17.2 When

Write one for every SEV1/SEV2, for any incident that used a lot of the error budget, for near misses that were lucky escapes, and when a customer-facing SLA was affected. Hold the review meeting within about a week, while memories are fresh.

### 17.3 Template

```markdown
# Postmortem: Checkout errors after release 1.4.2 (SEV2)

**Date:** 2026-12-09   **Authors:** ...   **Status:** Action items in progress

## Summary
For 38 minutes, 23% of checkout requests failed with HTTP 500 after release 1.4.2.

## Impact
- ~4,100 failed checkouts; 0 data loss.
- Error budget: 61% of the monthly budget consumed.
- 14 support tickets.

## Timeline (UTC)
- 14:01 Release 1.4.2 deployed to prod (rolling).
- 14:04 SLO burn-rate alert (fast burn) pages on-call.
- 14:09 On-call opens incident, sees errors only on /checkout, links to release.
- 14:12 Rollback started through the pipeline.
- 14:20 Rollback complete; errors stop.
- 14:39 Incident resolved after 15 minutes of clean metrics.

## Root cause and contributing factors
- New query relied on column `orders.channel`, added by a migration that ran only in UAT
  (the prod migration step was skipped because of a pipeline condition bug).
- Integration tests in UAT passed because UAT had the column.
- Deployment circuit breaker did not trigger: tasks were healthy (/health does not touch the DB).

## What went well
- Fast-burn alert fired within 3 minutes.
- Rollback through the pipeline worked first time.

## What went poorly
- 8 minutes to connect errors to the release (no deployment marker on dashboard).

## Action items
| Action | Type | Owner | Due |
|---|---|---|---|
| Fix pipeline condition so migrations run before every prod deploy | Prevent | A. | 12-12 |
| Add schema-version check to /health/ready | Detect | B. | 12-16 |
| Add deployment annotations to the service dashboard | Detect | C. | 12-13 |
| Add ECS deployment alarm on 5xx rate for automatic rollback | Mitigate | A. | 12-20 |
```

### 17.4 Finding causes

- **Five whys**: keep asking "why" to go from symptom to systemic cause. Useful, but real incidents usually have several contributing factors, not one root cause; do not stop at the first human action.
- Look at **detection** (why did we not notice sooner?), **mitigation** (why did recovery take this long?) and **prevention**.
- Action items must be specific, owned and tracked to completion; a postmortem with no completed actions is just a story.

---

## 18. Runbooks

A **runbook** (or playbook) is a short, step-by-step guide for handling a specific alert or operational task. The goal: anyone on call, even half-asleep and new to the service, can act correctly.

A good runbook for an alert:

```markdown
# Runbook: acme-prod-5xx-rate (API 5xx error rate above 2%)

## What it means
More than 2% of requests through the prod load balancer return 5xx for 5 minutes.
Users are seeing errors.

## Dashboards and links
- Service dashboard: <link>
- Logs Insights saved query "prod errors last 30m": <link>
- Recent deployments: <pipeline link>

## Triage (5 minutes)
1. Was there a deployment in the last hour? Check the pipeline / deployment annotation.
   -> If yes and errors started after it: ROLL BACK (see below), then investigate.
2. Are all routes affected or one? (Dashboard panel "5xx by route".)
3. Check dependencies: RDS CPU/connections, external API status pages.
4. Check task health: `aws ecs describe-services --cluster acme-prod-app --services app`
   Look for stopped tasks and their `stoppedReason`.

## Mitigation
- Roll back: re-run the "DeployProd" stage of the previous successful pipeline run,
  or `aws ecs update-service --cluster acme-prod-app --service app --task-definition acme-prod-app:<previous>`.
- Database overloaded: scale up the service only if the DB has headroom; otherwise
  disable feature flag `Features:EnableReports` (heaviest queries).

## Escalation
- After 15 minutes without mitigation: page secondary (<rotation link>).
- Suspected data corruption or security issue: page the engineering manager immediately.

## After
- Open an incident record; schedule a postmortem for SEV1/SEV2.
```

Keep runbooks next to the code or in the wiki, link them from alert descriptions, and update them after every incident. Steps that are always the same should eventually be **automated** (a pipeline button, a script, or automatic remediation).

---

## 19. DORA metrics

**DORA** (DevOps Research and Assessment, now part of Google Cloud) has studied thousands of teams since 2014 (the book *Accelerate* summarises the early research). It found that a few metrics predict software delivery performance, and that speed and stability go **together** in high performers rather than being a trade-off.

### 19.1 The metrics

**Throughput:**

1. **Deployment frequency**: how often you deploy to production.
2. **Lead time for changes**: time from a commit to that commit running in production.

**Stability (instability):**

3. **Change failure rate**: percentage of deployments that cause a failure in production needing remediation (rollback, hotfix, incident).
4. **Failed deployment recovery time** (formerly "time to restore service" / MTTR): how long it takes to recover from a failed deployment.

Recent DORA reports also discuss **deployment rework rate** (the share of deployments that are unplanned fixes to production issues, added in 2024) and **reliability** (meeting your operational goals such as SLOs) as an additional dimension.

Historically the reports grouped teams into low, medium, high and elite performers; elite teams deploy on demand (several times a day), with lead times under a day, low change failure rates and recovery in under an hour. The exact thresholds and groupings change between yearly reports, so quote them as "approximately" in interviews.

### 19.2 Measuring them from your pipeline

| Metric | Data source |
|---|---|
| Deployment frequency | Count successful prod deployment runs (Azure DevOps environment history, GitHub deployments API) |
| Lead time for changes | For each prod deployment: deploy time minus commit time of each included commit (median) |
| Change failure rate | Prod deployments followed by a rollback, hotfix or incident linked to them / all prod deployments |
| Recovery time | Incident or rollback timestamps: failure detected -> service restored |

### 19.3 Using them well

- Use them to **improve your own team over time**, not to compare or rank teams (comparisons lead to gaming).
- Look at all four together: deploying 20 times a day with a 40% failure rate is not success.
- The practices that improve them are the ones in these guides: small batches, trunk-based development, automated tests, CI/CD, IaC, monitoring, fast rollback, blameless learning.

---

## 20. Putting it together for an ECS app

```
                         +----------------------------+
 users --> ALB ------->  | ECS task                   |
  |        (metrics:     |  +----------------------+  |   stdout JSON logs     +------------------+
  |        5xx, latency) |  | app (.NET / Node)    |--+----------------------->| CloudWatch Logs  |
  |                      |  | Serilog/pino + OTel  |  |   (awslogs driver)     | Logs Insights    |
  |                      |  +----------------------+  |                        +------------------+
  |                      |        | OTLP localhost    |
  |                      |  +----------------------+  |   traces              +------------------+
  |                      |  | ADOT Collector       |--+---------------------->| X-Ray / Transac- |
  |                      |  | (sidecar)            |  |   metrics (EMF)       | tion Search      |
  |                      |  +----------------------+  |---------------------->| CloudWatch       |
  |                      +----------------------------+                       | Metrics          |
  |                                                                           +------------------+
  |   Synthetics canary every 5 min ---------------------------------------->        |
  |                                                                                  v
  |                                                         Alarms (SLO burn, 5xx rate, p95, RDS)
  |                                                                   |
  |                                                              SNS topic
  |                                                       +-----------+-----------+
  |                                                       v           v           v
  |                                                  PagerDuty    Teams/Slack   Email
  |
  +-- Dashboard: RED (ALB) | USE (ECS CPU/mem, RDS) | business metrics | deployment markers
```

A sensible first version for a team new to this:

1. Structured JSON logs to stdout with trace IDs; log retention set; a few saved Logs Insights queries.
2. OpenTelemetry auto-instrumentation in the app, exporting to an ADOT sidecar, traces to X-Ray.
3. One service dashboard: ALB request count, 5xx rate, p95/p99 latency, healthy hosts; ECS CPU/memory and running task count; RDS CPU, connections, free storage.
4. Three to five alarms only: 5xx rate (or SLO burn), p99 latency, unhealthy hosts, RDS free storage, a synthetic canary. Each with a runbook link.
5. An SLO with an error budget, reviewed monthly.
6. A postmortem template and a severity table agreed with the team.

The hands-on projects guide builds steps 2-4 with Terraform.

---

## 21. Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Logging with string interpolation | Lose structure; cannot query fields | Message templates with named properties |
| Logging secrets or personal data | Security and legal incidents | Redaction, IDs instead of data, reviews |
| No trace/correlation ID in logs | Cannot connect lines across services | W3C trace context; `traceId` on every line |
| High-cardinality metric labels (user ID, URL with IDs) | Slow, expensive metrics backend | Bounded labels; details in logs/traces |
| Alerting on averages | Hides tail latency | p95/p99 |
| Paging on causes (CPU, memory) | Alert fatigue | Page on symptoms/SLO burn; causes on dashboards |
| Alerts without runbooks | Slow, inconsistent response | Runbook link in every alert |
| 100% SLO | Impossible; blocks all change | Choose the lowest SLO that keeps users happy |
| Health check that does nothing | Broken app reported healthy | Liveness (process up) and readiness (can serve: DB reachable) checks, cheap and fast |
| Infinite log retention | Large silent bill | Retention per environment, archive to S3 |
| Blame in postmortems | People hide information | Blameless, systemic focus |
| Postmortem actions never done | Same incident again | Owners, due dates, tracking |
| Dashboards nobody looks at | Wasted effort | Few, focused dashboards linked from alerts and runbooks |

---

## Key takeaways

- **Monitoring** checks known failure conditions; **observability** lets you ask new questions about unknown failures using rich, correlated telemetry. You need both.
- **Logs** give detail, **metrics** give cheap trends and alerts, **traces** show the path and timing of a request across services; **events** explain changes and **profiles** show hot code.
- Use **structured JSON logs** (Serilog with message templates, pino), write to stdout, include `traceId`, never log secrets or unnecessary personal data, set retention.
- **W3C Trace Context** (`traceparent`) is the standard correlation mechanism; .NET and OpenTelemetry propagate it automatically over HTTP; queues need explicit propagation.
- **Metric types**: counter, gauge, histogram. Use **percentiles** from histograms, not averages. Keep label **cardinality** low.
- **Prometheus** scrapes and stores metrics, queried with PromQL; **Grafana** visualises many data sources; **Alertmanager** routes alerts.
- **OpenTelemetry** = vendor-neutral API + SDK + instrumentation + OTLP + Collector. Instrument once, choose backends by configuration.
- **CloudWatch**: built-in AWS metrics, Logs Insights, alarms (M-of-N, metric math, composite), dashboards, Synthetics, Container Insights; **X-Ray/Application Signals** for traces and SLOs via OpenTelemetry.
- **RED** for services, **USE** for resources, **golden signals** = latency, traffic, errors, saturation.
- **SLI** = measurement, **SLO** = internal target, **SLA** = contract. **Error budget** = 1 - SLO; it balances feature speed and reliability. Alert on **burn rate** with multiple windows.
- **Alert only on actionable, user-facing symptoms**, with runbooks, severity routing, grouping and regular review.
- **Incidents**: severity levels, incident commander, mitigate first, communicate regularly, blameless **postmortems** with tracked actions, **runbooks** for every alert.
- **DORA metrics**: deployment frequency, lead time for changes, change failure rate, failed deployment recovery time; use them to improve, not to rank.

---

## Interview questions

**1. What is the difference between monitoring and observability?**
Monitoring tracks predefined metrics and alerts on known failure modes. Observability is the ability to understand a system's internal state from its telemetry, including for problems nobody predicted. Monitoring is part of observability.

**2. What are the three pillars, and when would you use each?**
Metrics for trends, dashboards and alerts (cheap, aggregated); logs for detailed context about individual events; traces for following a request across services and seeing where time is spent. You alert on metrics, drill into traces, and read logs for the details, linked by trace ID.

**3. Why structured logging?**
Logs become data with named fields that can be filtered, aggregated and correlated reliably (e.g. `ElapsedMs > 500 and CustomerId = 17`), instead of parsing free text with regexes. Message templates also group events of the same kind.

**4. What is a correlation ID and how does it flow between services?**
A unique ID for a request added to every log and span so you can see everything one request did. The standard is the W3C `traceparent` header carrying the trace ID; frameworks and OpenTelemetry propagate it automatically over HTTP; for queues you add it to message attributes.

**5. What is OpenTelemetry and why use it?**
A vendor-neutral CNCF standard with APIs, SDKs, auto-instrumentation, the OTLP protocol and the Collector for traces, metrics and logs. You instrument once and can send data to any backend (X-Ray, Grafana, Datadog...) by configuration, avoiding vendor lock-in.

**6. What does the OpenTelemetry Collector do?**
Receives telemetry (OTLP and other formats), processes it (batching, memory limits, attribute filtering, PII removal, tail sampling, resource detection) and exports it to one or more backends. It keeps backend credentials and logic out of the application.

**7. Counter vs gauge vs histogram?**
A counter only increases (requests, errors; you look at its rate). A gauge goes up and down (memory, queue length). A histogram counts values in buckets so you can compute percentiles that aggregate correctly across instances (latency).

**8. Why not alert on average latency?**
Averages hide the tail. A few very slow requests barely move the average but hurt real users. Use p95/p99 or the fraction of requests above a threshold.

**9. What is cardinality and why does it matter?**
The number of unique label combinations for a metric. High-cardinality labels like user ID create millions of time series, making the metrics backend slow and expensive. Keep metric labels bounded; put unique IDs in logs and traces.

**10. Explain RED and USE.**
RED (rate, errors, duration) describes request-driven services from the user's point of view. USE (utilization, saturation, errors) describes resources such as CPU, memory, disks and pools. RED tells you something is wrong; USE often tells you why.

**11. Define SLI, SLO and SLA with an example.**
SLI: fraction of checkout requests that succeed in under 500 ms. SLO: 99.5% of them over 28 days. SLA: a contract promising 99% monthly availability with service credits if missed. The SLO is stricter than the SLA.

**12. What is an error budget and how is it used?**
1 minus the SLO: the amount of unreliability allowed in the window. While budget remains, teams ship freely; when it is nearly used up, the error budget policy shifts effort to reliability and slows risky releases. It turns the speed-versus-stability debate into an agreed, data-driven rule.

**13. What is burn-rate alerting?**
Alerting on how fast the error budget is being consumed relative to the window. Multi-window alerts (e.g. page if burn rate exceeds 14.4 over both 1 hour and 5 minutes) catch serious problems quickly, ignore short blips, and reset fast after recovery.

**14. How do you reduce alert fatigue?**
Page only on actionable, user-facing symptoms (SLO burn, error rate), route causes to dashboards or tickets, use duration/M-of-N conditions, group and deduplicate, inhibit downstream alerts, give every alert a runbook, and review pages after each on-call shift, deleting or fixing bad ones.

**15. Walk me through how you handle a production incident.**
Acknowledge, assess impact and severity, open an incident channel, assign an incident commander and communications. Mitigate first: roll back, disable a feature flag, scale, fail over. Communicate at regular intervals. Confirm recovery with metrics. Then resolve the root cause and run a blameless postmortem with owned action items.

**16. What makes a good postmortem?**
Blameless; a clear summary, impact numbers, a precise timeline, contributing factors (technical and process), what went well and badly, and specific action items with owners and due dates that are tracked to completion.

**17. What is a runbook?**
A step-by-step guide for responding to a specific alert or task: what it means, where to look, how to mitigate, when to escalate. Linked from the alert, kept current after incidents, and gradually automated.

**18. What are the DORA metrics?**
Deployment frequency and lead time for changes (throughput), change failure rate and failed deployment recovery time (stability), with reliability and deployment rework rate discussed in recent reports. High performers do well on all of them at once.

**19. Head sampling vs tail sampling?**
Head sampling decides at the start of a trace (e.g. keep 10%), cheap but may drop interesting traces. Tail sampling decides after the trace completes (keep all errors and slow traces plus a sample), better quality but needs buffering in a Collector.

**20. What would you monitor for an ECS Fargate app behind an ALB with RDS?**
ALB: request count, target 5xx and ELB 5xx, p95/p99 target response time, healthy/unhealthy hosts. ECS: CPU and memory utilisation, running vs desired tasks, task stop reasons, deployment state. RDS: CPU, connections, free storage, freeable memory, read/write latency. App: error logs, traces for slow endpoints, business metrics. Synthetic canary for the main user journey. Alarms on SLO burn or 5xx rate, latency, unhealthy hosts and RDS storage.
