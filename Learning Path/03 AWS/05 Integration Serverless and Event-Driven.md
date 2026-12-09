# 05 - Integration, Serverless and Event-Driven Architecture

## What you will learn

- Why we decouple systems with queues and events, and the vocabulary: synchronous vs asynchronous, producer, consumer, broker, at-least-once delivery.
- Amazon SQS in depth: standard vs FIFO, visibility timeout, dead-letter queues, long polling, batching, scaling workers.
- Amazon SNS: pub/sub and fan-out, filtering, SNS + SQS.
- Amazon EventBridge: event buses, rules and patterns, Scheduler, Pipes, archives and replay, schema registry.
- AWS Step Functions: state machines, Standard vs Express, error handling, and how it compares with Temporal.
- Amazon API Gateway: REST vs HTTP vs WebSocket APIs, authorization, throttling, usage plans.
- Streaming: Kinesis Data Streams, Data Firehose and Amazon MSK (Kafka), and when to use streams vs queues.
- Patterns: decoupling, fan-out, competing consumers, claim check, saga, outbox, idempotency, retries with exponential backoff and jitter, poison messages.
- A complete event-driven bank-file ingestion pipeline (S3 upload -> event -> queue -> worker -> RDS), close to what your product does.

## Table of contents

1. Why event-driven? Synchronous vs asynchronous
2. Core vocabulary
3. Amazon SQS
4. Amazon SNS
5. Amazon EventBridge
6. SQS vs SNS vs EventBridge vs Kinesis: choosing
7. AWS Step Functions
8. Step Functions vs Temporal
9. Amazon API Gateway
10. Streaming: Kinesis and MSK
11. Amazon MQ (briefly)
12. Patterns: decoupling, fan-out, competing consumers, claim check
13. Idempotency
14. Retries, backoff, jitter and poison messages
15. Sagas and the outbox pattern
16. Worked example: event-driven bank-file ingestion pipeline
17. Observability for async systems
18. Common mistakes and cost traps
19. Key takeaways
20. Interview questions with model answers

---

## 1. Why event-driven? Synchronous vs asynchronous

**Synchronous** communication: the caller sends a request and **waits** for the answer (HTTP call from your API to another API). Simple, but:

- If the downstream service is slow or down, the caller is slow or fails too (**tight coupling**).
- Traffic spikes hit every service in the chain at the same time.
- Long work (parsing a 2 GB bank file) cannot fit in an HTTP request.

**Asynchronous** communication: the caller **hands off a message** to a broker (a queue or event bus) and moves on. Another component processes it later.

**Analogy:** a phone call vs a letter box. On a phone call both people must be available at the same time. With a letter box, you drop the letter and go; the recipient reads it when they can. If the recipient is on holiday, letters wait in the box instead of being lost.

Benefits of async/event-driven:

- **Decoupling**: producers do not know or care who consumes.
- **Buffering / load levelling**: the queue absorbs spikes; workers process at a steady pace.
- **Resilience**: if workers crash, messages wait and are retried.
- **Independent scaling**: scale workers on queue depth.
- **Extensibility**: add new consumers (audit, notifications, analytics) without changing the producer.

Costs (say these in interviews too):

- **Eventual consistency**: the result is not immediate; the UI must show "processing".
- **Harder debugging**: a request becomes a chain of events; you need correlation IDs and tracing.
- **Duplicates and ordering**: most services deliver **at least once**, possibly out of order. Consumers must handle that.

## 2. Core vocabulary

- **Message**: data sent to a specific destination for processing ("process file X"). Usually a command.
- **Event**: a record that **something happened** ("FileUploaded", "FileValidated"). Producers emit events without knowing who listens.
- **Producer / publisher**: sends messages/events.
- **Consumer / subscriber**: receives and processes them.
- **Broker**: the middleman (SQS, SNS, EventBridge, Kafka).
- **Queue**: point-to-point. Each message is processed by **one** consumer (among many competing workers).
- **Topic / pub-sub**: one-to-many. Each subscriber gets a copy.
- **Stream**: an ordered, replayable log; many consumers read independently at their own position.
- **Delivery guarantees**:
  - **At most once**: may lose messages, never duplicates.
  - **At least once**: never loses (within retention), may duplicate. **Most AWS services.**
  - **Exactly once**: hard; achieved in practice by at-least-once delivery + **idempotent** processing (or within narrow scopes like SQS FIFO deduplication).
- **DLQ (dead-letter queue)**: where messages go after failing too many times, for inspection.
- **Back pressure**: slowing producers or buffering when consumers cannot keep up.

## 3. Amazon SQS

### What it is

**Amazon SQS (Simple Queue Service)** is a fully managed message queue. Producers send messages; consumers **poll** (ask) for messages, process them and **delete** them. It is serverless, scales to almost any throughput, is replicated across AZs, and you pay per request (API call) with chunks of payload size counted as requests.

### Standard vs FIFO queues

| | **Standard** | **FIFO** (name ends in `.fifo`) |
|---|---|---|
| Throughput | Nearly unlimited | High but limited per message group and per queue (high-throughput mode raises it a lot; check quotas) |
| Ordering | **Best effort** (can be out of order) | **Strict order within a message group** |
| Delivery | **At least once** (rare duplicates) | **Exactly-once processing** within a 5-minute deduplication window |
| Use | Most workloads, where order does not matter or is handled by the app | Order matters: ledger updates per account, commands for one entity |

FIFO concepts:

- **MessageGroupId**: ordering is guaranteed **per group**. Use something like `bankId` or `accountId`: messages for the same account are processed in order, different accounts in parallel. Only one consumer processes a given group at a time.
- **MessageDeduplicationId**: if the same ID is sent again within 5 minutes, SQS drops the duplicate. Can be content-based (hash of body).

**Tip:** do not reach for FIFO by default. Ordering across a whole system is rarely needed; per-entity ordering often is. Many designs use standard queues plus idempotent, version-aware consumers.

### The message lifecycle and visibility timeout

```
 Producer --SendMessage--> [ queue ]
                              |
           Consumer A --ReceiveMessage--> gets message M (M becomes INVISIBLE for the visibility timeout)
                              |
            A processes M ... success --> DeleteMessage(M receipt handle)  => gone
                              |
            A crashes or is too slow --> visibility timeout expires --> M becomes VISIBLE again
                                                                      --> another consumer receives it
```

The **visibility timeout** (default 30 seconds, configurable up to 12 hours) is how long a received message stays hidden from other consumers. If the consumer does not delete it in time, it reappears and will be processed again.

**Rules:**

- Set the visibility timeout **longer than your maximum processing time** (for Lambda consumers, AWS recommends at least six times the function timeout).
- For long or variable work, **extend** visibility while processing with `ChangeMessageVisibility` (a "heartbeat").
- Delete the message **only after** successful processing and commit.

### Dead-letter queues (DLQ)

A **redrive policy** on the source queue says: after a message has been received **maxReceiveCount** times without being deleted, move it to the **DLQ**.

- Prevents a **poison message** (one that always fails, for example a malformed file) from being retried forever and blocking/costing.
- Set an **alarm on DLQ depth** (`ApproximateNumberOfMessagesVisible > 0`). A message in the DLQ means something needs a human.
- **DLQ redrive**: after fixing the bug, move messages back to the source queue (console or `StartMessageMoveTask` API).
- The DLQ must be the same type (standard/FIFO) as the source queue. Set the DLQ's retention longer than the source's so messages do not expire before you look.

```bash
aws sqs create-queue --queue-name file-ingest-dlq --attributes MessageRetentionPeriod=1209600
aws sqs create-queue --queue-name file-ingest --attributes '{
  "VisibilityTimeout": "900",
  "ReceiveMessageWaitTimeSeconds": "20",
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:eu-west-1:123456789012:file-ingest-dlq\",\"maxReceiveCount\":\"5\"}"
}'
```

### Long polling vs short polling

- **Short polling** (wait time 0): `ReceiveMessage` returns immediately, even if empty, and only queries a subset of servers. Many empty responses = wasted requests = cost.
- **Long polling** (`WaitTimeSeconds` up to 20): the call waits until a message arrives or the time passes. Fewer empty receives, lower cost, lower latency. **Always use long polling** (set `ReceiveMessageWaitTimeSeconds=20` on the queue).

### Other SQS features

- **Batching**: send, receive and delete up to 10 messages per call. Fewer requests = lower cost and higher throughput.
- **Message size limit**: there is a maximum payload size per message (it has been raised over time; check the current quota). For anything big (a bank file!) use the **claim check** pattern: put the data in S3, send the S3 key in the message. The **Extended Client Library** (Java/Python) automates this.
- **Retention**: from 1 minute to 14 days (default 4 days).
- **Delay queues / message timers**: postpone delivery up to 15 minutes.
- **Encryption**: SSE-SQS (default) or SSE-KMS.
- **Access policy**: a resource policy on the queue (needed for S3/SNS/EventBridge to send to it).
- **Fair queues** (standard queues): reduce "noisy neighbour" delays in multi-tenant queues by using a message group ID per tenant, so one bank uploading a flood of files does not starve others. Check docs for details; very relevant for multi-bank processing.

### A .NET background worker consuming SQS

```csharp
public sealed class FileIngestWorker(IAmazonSQS sqs, IFileProcessor processor, ILogger<FileIngestWorker> log)
    : BackgroundService
{
    private const string QueueUrl = "https://sqs.eu-west-1.amazonaws.com/123456789012/file-ingest";

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var resp = await sqs.ReceiveMessageAsync(new ReceiveMessageRequest
            {
                QueueUrl = QueueUrl,
                MaxNumberOfMessages = 5,
                WaitTimeSeconds = 20,          // long polling
                VisibilityTimeout = 900
            }, stoppingToken);

            foreach (var msg in resp.Messages ?? [])
            {
                try
                {
                    await processor.ProcessAsync(msg.Body, stoppingToken);   // idempotent
                    await sqs.DeleteMessageAsync(QueueUrl, msg.ReceiptHandle, stoppingToken);
                }
                catch (Exception ex)
                {
                    // Do not delete: message becomes visible again after the timeout,
                    // and goes to the DLQ after maxReceiveCount attempts.
                    log.LogError(ex, "Failed to process message {MessageId}", msg.MessageId);
                }
            }
        }
    }
}
```

Node.js consumer loop (AWS SDK v3):

```ts
import { SQSClient, ReceiveMessageCommand, DeleteMessageCommand } from '@aws-sdk/client-sqs';

const sqs = new SQSClient({ region: 'eu-west-1' });
const QueueUrl = process.env.QUEUE_URL!;

export async function poll(signal: AbortSignal) {
  while (!signal.aborted) {
    const { Messages = [] } = await sqs.send(
      new ReceiveMessageCommand({ QueueUrl, MaxNumberOfMessages: 10, WaitTimeSeconds: 20 })
    );
    for (const m of Messages) {
      try {
        await handle(JSON.parse(m.Body!));
        await sqs.send(new DeleteMessageCommand({ QueueUrl, ReceiptHandle: m.ReceiptHandle! }));
      } catch (err) {
        console.error('processing failed', m.MessageId, err);
      }
    }
  }
}

async function handle(_body: unknown) {
  /* ... idempotent processing ... */
}
```

### Scaling SQS consumers

- With **Lambda**: an event source mapping polls and scales concurrency automatically with backlog (cap it with **maximum concurrency** on the mapping or reserved concurrency to protect the database).
- With **ECS/EC2**: scale on **backlog per worker** = `ApproximateNumberOfMessagesVisible / running tasks`, with a target based on acceptable latency (for example if one task processes 10 files per minute and you want files done within 5 minutes, target 50 messages per task). Also watch `ApproximateAgeOfOldestMessage` for alarms.

## 4. Amazon SNS

### What it is

**Amazon SNS (Simple Notification Service)** is a managed **pub/sub** service. Publishers send a message to a **topic**; SNS **pushes** a copy to every **subscription**.

Subscription types: **SQS queues**, **Lambda**, **HTTP/HTTPS endpoints**, **email**, **SMS**, **mobile push**, **Amazon Data Firehose**.

**Analogy:** a newsletter. You publish once; everyone on the mailing list gets a copy.

### Fan-out: SNS + SQS

The classic pattern: one event, several independent consumers, each with **its own queue** (so each can fail, retry and scale independently).

```
                                  +--> SQS: validation-queue  --> Validation workers
 Producer --> SNS topic ----------+--> SQS: audit-queue       --> Audit writer
  "FileUploaded"                  +--> SQS: notify-queue      --> Email/notification service
                                  +--> Lambda: metrics updater
```

Why not just SNS -> Lambda for all? Queues add **buffering, retries with DLQ, and back pressure**. SNS alone retries delivery for a while and then drops (unless you configure a subscription DLQ).

### Features

- **Message filtering**: a **filter policy** on a subscription receives only matching messages (by message attributes or body). For example, the notify queue only gets `{"status": ["FAILED"]}`. Reduces consumer work.
- **FIFO topics**: ordering and deduplication, delivering to FIFO SQS queues.
- **Message archiving and replay** for FIFO topics.
- **Delivery retries and DLQs per subscription.**
- **Encryption** with KMS; **access policy** on the topic.
- **Raw message delivery** to SQS/HTTP (without the SNS JSON envelope).

```bash
aws sns create-topic --name file-events
aws sns subscribe --topic-arn arn:aws:sns:eu-west-1:123456789012:file-events \
  --protocol sqs --notification-endpoint arn:aws:sqs:eu-west-1:123456789012:audit-queue \
  --attributes '{"RawMessageDelivery":"true"}'
```

The SQS queue policy must allow `sns.amazonaws.com` to send messages with `aws:SourceArn` equal to the topic ARN.

## 5. Amazon EventBridge

### What it is

**Amazon EventBridge** is a serverless **event bus**: it receives events, matches them against **rules**, and routes them to **targets**. It is the AWS-native backbone for event-driven architectures.

- **Event bus**: a router that receives events. Types:
  - **Default bus**: receives events from AWS services (EC2 state changes, S3 if enabled, ECS task changes, GuardDuty findings, CodePipeline, and many more).
  - **Custom buses**: for your application events (`sbfe-app-bus`).
  - **Partner buses**: events from SaaS partners (Auth0, Datadog, Zendesk, Shopify and others).
- **Event**: JSON with a standard envelope: `source`, `detail-type`, `detail` (your payload), `time`, `account`, `region`, `resources`.
- **Rule**: an **event pattern** (JSON matching) plus up to several **targets** (Lambda, SQS, SNS, Step Functions, ECS tasks, Kinesis, API Gateway, another bus in another account or Region, **API destinations** for any HTTP endpoint, and more).
- **Input transformation**: reshape the event before sending to a target.
- **Retries and DLQ** per target.

Example application event:

```json
{
  "source": "sbfe.onboarding",
  "detail-type": "FileValidated",
  "detail": {
    "fileId": "f-981",
    "bankId": "0042",
    "rows": 120334,
    "errors": 3,
    "status": "VALID_WITH_WARNINGS"
  }
}
```

Rule pattern matching failed or warning validations for that source:

```json
{
  "source": ["sbfe.onboarding"],
  "detail-type": ["FileValidated"],
  "detail": {
    "status": ["FAILED", "VALID_WITH_WARNINGS"],
    "errors": [{ "numeric": [">", 0] }]
  }
}
```

Patterns support prefix, suffix, wildcard, anything-but, numeric ranges, exists, IP address matching and more.

Publish from .NET:

```csharp
var eb = new AmazonEventBridgeClient();
await eb.PutEventsAsync(new PutEventsRequest
{
    Entries =
    [
        new PutEventsRequestEntry
        {
            EventBusName = "sbfe-app-bus",
            Source = "sbfe.onboarding",
            DetailType = "FileValidated",
            Detail = JsonSerializer.Serialize(new { fileId, bankId, rows, errors, status })
        }
    ]
});
```

Check `FailedEntryCount` in the response: `PutEvents` can partially fail, and you must retry failed entries.

### EventBridge Scheduler

**EventBridge Scheduler** runs one-time or recurring schedules (cron or rate expressions, with **time zones**) that invoke targets (Lambda, ECS RunTask, Step Functions, SQS, and hundreds of AWS API actions directly). It scales to millions of schedules, supports flexible time windows and retries with DLQs.

Use it for: nightly report generation, "send a reminder 48 hours after an onboarding stalls" (one schedule per onboarding), periodic clean-up jobs. It replaces the older "scheduled rules" on the bus for most new use cases. (In your app, Hangfire handles some of this in-process; Scheduler is the cloud-native alternative that survives restarts and scales across containers.)

```bash
aws scheduler create-schedule --name nightly-recon \
  --schedule-expression "cron(30 2 * * ? *)" \
  --schedule-expression-timezone "Europe/London" \
  --flexible-time-window Mode=OFF \
  --target '{
    "Arn": "arn:aws:ecs:eu-west-1:123456789012:cluster/sbfe-prod",
    "RoleArn": "arn:aws:iam::123456789012:role/scheduler-run-task",
    "EcsParameters": {
      "TaskDefinitionArn": "arn:aws:ecs:eu-west-1:123456789012:task-definition/recon:4",
      "LaunchType": "FARGATE",
      "NetworkConfiguration": {"awsvpcConfiguration": {"Subnets": ["subnet-app-a"], "SecurityGroups": ["sg-app"]}}
    }
  }'
```

### EventBridge Pipes

**EventBridge Pipes** connect **one source to one target** with optional **filtering**, **enrichment** (call a Lambda, Step Functions, API Gateway or API destination to add data) and **transformation**, without writing glue code.

Sources: SQS, Kinesis, DynamoDB Streams, MSK/Kafka, Amazon MQ. Targets: almost anything EventBridge supports.

Example: DynamoDB Stream (file status changes) -> filter only `status = FAILED` -> enrich with bank contact info via Lambda -> SNS/Step Functions. That replaces a hand-written Lambda poller.

```
 Source (SQS / stream) --> [Filter] --> [Enrichment] --> [Transform] --> Target
```

### Other EventBridge features

- **Archive and replay**: archive events on a bus and replay them later (for testing new consumers or recovering after a bug).
- **Schema registry and discovery**: infer schemas of events on a bus and generate code bindings.
- **Cross-account and cross-Region** routing: send events to a central bus (for example security events to the security account).
- **Global endpoints**: automatic failover of event ingestion to a secondary Region.

## 6. SQS vs SNS vs EventBridge vs Kinesis: choosing

| Need | Choose |
|---|---|
| Work queue: each job processed once by one of many workers, with buffering and retries | **SQS** |
| Strict ordering per entity, deduplication | **SQS FIFO** (or Kinesis/Kafka for streams) |
| Same message to many subscribers quickly, simple, high throughput | **SNS** (usually SNS -> SQS fan-out) |
| Route events by content to many different targets, AWS service events, SaaS events, cross-account, schedules | **EventBridge** |
| High-volume ordered stream, multiple consumers reading independently, replay from a point in time | **Kinesis Data Streams** or **MSK** |
| Deliver streaming data into S3/Redshift/OpenSearch with no code | **Data Firehose** |
| Point-to-point source -> target integration with filtering/enrichment | **EventBridge Pipes** |
| Orchestrate multi-step workflows with branches, waits, retries, human approval | **Step Functions** |

**SNS vs EventBridge** in one line: SNS is simpler, higher throughput and lower latency fan-out; EventBridge has richer content-based routing, many more target types, AWS/SaaS event sources, schema registry and archive/replay. Many architectures use EventBridge for domain events between services and SNS/SQS for high-volume internal fan-out.

**Queue vs stream**: a queue deletes messages once processed and spreads them among workers; a stream keeps an ordered log for a retention period and each consumer tracks its own position, so many consumers can read the same data and replay it.

## 7. AWS Step Functions

### What it is

**AWS Step Functions** is a serverless **workflow orchestrator**. You define a **state machine** (in **Amazon States Language**, JSON, or visually in **Workflow Studio**) whose **states** call services, make decisions, wait, run in parallel, retry and handle errors. Step Functions keeps the state of each execution, so your code stays small and stateless.

**Analogy:** a recipe card with a kitchen timer and a manager. The card lists steps ("validate file", "if errors, notify bank", "load into database", "wait for analyst approval"), the manager makes sure each step is done, retries a step that fails, and remembers exactly where each order is.

### State types

| State | Purpose |
|---|---|
| **Task** | Do work: call Lambda, run an ECS task, call any AWS API (SDK integrations, 200+ services), call an HTTP endpoint, call Bedrock |
| **Choice** | Branch on data (`if errors > 0`) |
| **Parallel** | Run branches at the same time |
| **Map** | Run steps for each item in a list; **Distributed Map** processes millions of items (for example each object in an S3 prefix or each row in a CSV) with high concurrency |
| **Wait** | Pause for a duration or until a timestamp |
| **Pass** | Pass/transform data |
| **Succeed / Fail** | End states |

### Integration patterns

- **Request/response**: call the service and move on immediately.
- **Run a job (`.sync`)**: start an ECS task, Glue job, Batch job, and **wait until it finishes**.
- **Wait for callback (`.waitForTaskToken`)**: pause until someone calls `SendTaskSuccess` with the token, for example a **human approval** in your web app or an external partner's response. Can wait up to a year (Standard workflows).

### Error handling

Every Task can declare **Retry** (with interval, max attempts, **backoff rate**, **jitter**) and **Catch** (route to a fallback state on specific errors).

```json
{
  "Comment": "Bank file ingestion",
  "QueryLanguage": "JSONata",
  "StartAt": "ValidateFile",
  "States": {
    "ValidateFile": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Arguments": { "FunctionName": "validate-file", "Payload": "{% $states.input %}" },
      "Output": "{% $states.result.Payload %}",
      "Retry": [{
        "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
        "IntervalSeconds": 2, "MaxAttempts": 4, "BackoffRate": 2, "JitterStrategy": "FULL"
      }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "MarkFailed" }],
      "Next": "HasErrors"
    },
    "HasErrors": {
      "Type": "Choice",
      "Choices": [{ "Condition": "{% $states.input.blockingErrors > 0 %}", "Next": "NotifyBank" }],
      "Default": "LoadToDatabase"
    },
    "LoadToDatabase": {
      "Type": "Task",
      "Resource": "arn:aws:states:::ecs:runTask.sync",
      "Arguments": {
        "Cluster": "sbfe-prod",
        "TaskDefinition": "file-loader",
        "LaunchType": "FARGATE",
        "NetworkConfiguration": { "AwsvpcConfiguration": { "Subnets": ["subnet-app-a"], "SecurityGroups": ["sg-app"] } },
        "Overrides": { "ContainerOverrides": [{ "Name": "loader",
          "Environment": [{ "Name": "FILE_ID", "Value": "{% $states.input.fileId %}" }] }] }
      },
      "Next": "Done"
    },
    "NotifyBank": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Arguments": { "TopicArn": "arn:aws:sns:eu-west-1:123456789012:bank-notifications",
                     "Message": "{% 'File ' & $states.input.fileId & ' has blocking errors' %}" },
      "Next": "MarkFailed"
    },
    "MarkFailed": { "Type": "Fail", "Error": "FileRejected" },
    "Done": { "Type": "Succeed" }
  }
}
```

(Step Functions supports two query languages: the older **JSONPath** with `InputPath`/`ResultPath`/`Parameters`, and the newer **JSONata** with `Arguments`/`Output` as above. You will see both in real code.)

### Standard vs Express workflows

| | **Standard** | **Express** |
|---|---|---|
| Max duration | Up to one year | Up to five minutes |
| Execution semantics | **Exactly-once** step execution | At-least-once (async) or at-most-once (sync) |
| History | Full execution history in console (90 days) | Logs to CloudWatch Logs |
| Pricing model | Per **state transition** | Per request and duration/memory |
| Use | Long-running business processes, human approvals, auditable workflows | High-volume, short event processing (IoT, streaming transforms, API orchestration) |

### When to use Step Functions

- Multi-step processes with branching, retries, timeouts, compensation (sagas).
- Long waits (human approval, external partner).
- Coordinating ECS tasks, Glue jobs, Lambda and AI calls (Bedrock) with visible state.
- Replacing "Lambda calls Lambda calls Lambda" chains (an anti-pattern: you pay for waiting, and error handling is scattered).

When not: a single simple step (just use Lambda or a queue), or ultra-high-volume per-event work where a stream processor is cheaper.

## 8. Step Functions vs Temporal

**Temporal** (open source, or Temporal Cloud) is a **durable execution** platform: you write workflows as **normal code** (C#/.NET, TypeScript, Go, Java, Python) and Temporal persists every step's result in an event history; if a worker crashes, the workflow resumes exactly where it left off by replaying history.

| | **Step Functions** | **Temporal** |
|---|---|---|
| Definition | JSON/ASL or visual designer (plus CDK); some logic in Lambdas | Workflows as code in your language; deterministic workflow code + activities |
| Hosting | Fully managed, serverless, AWS-only | Temporal Cloud (managed) or self-hosted cluster (Cassandra/PostgreSQL/MySQL + services); your workers run anywhere |
| AWS integration | Native: 200+ services, IAM, CloudWatch, X-Ray | Through your own activity code using AWS SDKs |
| Complex logic | Gets verbose (loops, complex data shaping) | Natural (loops, conditionals, local variables, unit tests) |
| Long-running | Standard: up to 1 year | Practically unlimited (with continue-as-new) |
| Testing | Local testing tools exist but limited; test the Lambdas | Unit test workflows like normal code with time skipping |
| Versioning | New state machine versions/aliases | Workflow versioning APIs; determinism rules need care |
| Cost model | Per state transition / per request | Temporal Cloud per action or self-hosting infrastructure + ops |
| Lock-in | AWS | Portable |

How to answer in an interview: "For AWS-centric orchestration of managed services with moderate logic, Step Functions is the lowest-ops choice and gives a visual audit trail. If workflows are long, complex, highly code-centric, need to run across clouds or on-premises, or the team wants to unit-test workflow logic in C#, Temporal is a strong option. AWS's newer **Lambda durable functions** also offer a code-first durable workflow style inside Lambda."


## 9. Amazon API Gateway

### What it is

**Amazon API Gateway** is a managed "front door" for APIs: it receives HTTP requests, authenticates and throttles them, and forwards them to a backend (Lambda, an HTTP service, an ALB/NLB inside a VPC through a VPC link, or directly to AWS services). It is the usual front for **serverless APIs**.

### API types

| | **HTTP API** | **REST API** | **WebSocket API** |
|---|---|---|---|
| Positioning | Newer, simpler, cheaper, lower latency | Older, more features | Two-way persistent connections |
| Auth | JWT authorizers (OIDC/OAuth2, e.g. Auth0, Cognito), Lambda authorizers, IAM | Cognito user pools, Lambda authorizers, IAM, **API keys** | IAM, Lambda authorizers |
| Usage plans + API keys (per-client quotas) | No | **Yes** | No |
| Request validation, transformation (mapping templates) | Limited (parameter mapping) | **Yes** (models, VTL mapping templates) | Limited |
| AWS WAF integration | No (put CloudFront + WAF in front) | **Yes** | No |
| Caching | No | **Yes** (per stage cache) | No |
| Private APIs (only reachable from VPC endpoints) | No | **Yes** | No |
| Endpoint types | Regional | Edge-optimised, Regional, Private | Regional |
| Pricing model | Per million requests (lower) | Per million requests (higher) + cache | Per message and connection minutes |

**Rule of thumb:** start with **HTTP API** for simple Lambda or HTTP proxies with JWT auth. Choose **REST API** when you need API keys and usage plans for external clients (for example per-bank quotas), WAF directly, request validation, caching, or private APIs. Use **WebSocket API** for real-time push (for example live file-processing progress in the browser), though for an ASP.NET Core app SignalR on ECS behind an ALB is also a fine choice.

### Key concepts

- **Resources and methods** (REST) or **routes** (HTTP, e.g. `GET /files/{id}`).
- **Integrations**: Lambda proxy (passes the whole request to Lambda), HTTP proxy, AWS service integration (e.g. put a message straight into SQS without Lambda), mock.
- **Stages**: `dev`, `prod`, each with its own settings, variables, logging and throttling. Deploy to a stage.
- **Custom domain names** with ACM certificates and base path mappings.
- **VPC link**: reach private ALB/NLB/Cloud Map services from API Gateway.
- **Payload limit** and **integration timeout**: API Gateway has limits on request size and on how long an integration may take (the default integration timeout is 29 seconds; for REST APIs it can be raised for Regional and private APIs by a quota increase, at the cost of throttle limits). For long work, **return 202 Accepted** and process asynchronously.

### Authorization options

1. **JWT authorizer** (HTTP API): validates tokens from an OIDC provider (Auth0, Entra ID, Cognito) by issuer and audience, with scope checks per route. Your app already uses Auth0, so this maps directly.
2. **Cognito user pool authorizer** (REST).
3. **Lambda authorizer**: your function inspects the token or headers (or a custom scheme like HMAC signatures from a bank) and returns an IAM policy or a simple allow/deny; results can be cached.
4. **IAM authorization (SigV4)**: callers sign requests with AWS credentials. Good for service-to-service and cross-account.
5. **Mutual TLS** on custom domains: clients present certificates (B2B with banks).
6. **Resource policies** (REST): allow only specific accounts, IPs or VPC endpoints.

### Throttling and quotas

- **Account-level throttling** per Region (a default steady-state rate and burst, adjustable).
- **Stage and route/method-level throttling** you configure.
- **Usage plans** (REST): per API key rate limits and quotas (e.g. "Bank A: 50 req/s and 100,000 requests per day").
- Throttling uses a **token bucket**: the rate is how fast tokens refill, the burst is the bucket size. Exceeding it returns **HTTP 429 Too Many Requests**. Clients should retry with backoff.

### Direct service integration example

Accept a webhook and put it straight into SQS, no Lambda (cheaper, fewer moving parts): an HTTP API route `POST /webhooks/bank` with an `AWS_PROXY` integration of subtype `SQS-SendMessage`, mapping `MessageBody` to `$request.body` and `QueueUrl` to your queue, using an IAM role that allows `sqs:SendMessage`.

## 10. Streaming: Kinesis and MSK

### Kinesis Data Streams

**Amazon Kinesis Data Streams (KDS)** is a managed, ordered, replayable **stream** of records.

- Data is split into **shards** (in provisioned mode, each shard has fixed write and read throughput) or uses **on-demand mode** which scales capacity automatically.
- Each record has a **partition key**; records with the same key go to the same shard, in order.
- **Retention** from 24 hours (default) up to 365 days; consumers can re-read.
- Multiple consumers read independently; **enhanced fan-out** gives each consumer dedicated throughput.
- Consumers: Lambda (event source mapping), Kinesis Client Library (KCL) apps, **Amazon Managed Service for Apache Flink** (stream analytics), Firehose.

Use for: clickstreams, real-time transaction monitoring and fraud signals, log/metric pipelines, CDC streams, IoT.

### Amazon Data Firehose

**Amazon Data Firehose** (formerly Kinesis Data Firehose) is a **fully managed delivery** service: it buffers streaming data and **loads it** into **S3**, **Redshift**, **OpenSearch**, **Splunk**, **Apache Iceberg tables**, HTTP endpoints and partner tools. It can convert JSON to Parquet/ORC, compress, partition dynamically, and transform with Lambda. No consumers to write, near-real-time (buffer of seconds to minutes).

Typical use: application events or logs -> Firehose -> S3 data lake (Parquet, partitioned by date) -> Athena/Trino.

### Amazon MSK (Managed Streaming for Apache Kafka)

**Amazon MSK** runs **Apache Kafka** for you (provisioned clusters, **MSK Serverless**, and **Express brokers** for higher throughput with less management). **MSK Connect** runs Kafka Connect connectors.

Choose MSK when: you already use Kafka, need the Kafka ecosystem (Kafka Streams, Connect, Schema Registry), very high throughput, long retention, or portability. Choose Kinesis when: you want the simplest AWS-native managed stream with IAM integration and pay-per-use.

| | Kinesis Data Streams | MSK |
|---|---|---|
| API | AWS-proprietary | Open-source Kafka |
| Ops | Very low (on-demand mode) | Low to medium (Serverless lowest) |
| Ecosystem | AWS services | Kafka ecosystem, portable |
| Ordering | Per shard (partition key) | Per partition |

## 11. Amazon MQ (briefly)

**Amazon MQ** is a managed **Apache ActiveMQ** or **RabbitMQ** broker. Use it when **migrating existing applications** that use standard protocols (AMQP, MQTT, STOMP, OpenWire, JMS) and you cannot rewrite them to use SQS/SNS. For new cloud-native apps, prefer SQS/SNS/EventBridge.

## 12. Patterns: decoupling, fan-out, competing consumers, claim check

**Decoupling with a queue (load levelling):**

```
 Web API --(enqueue job)--> SQS --> N workers (scale on backlog) --> DB
     \--> returns 202 Accepted + jobId immediately; UI polls GET /jobs/{id} or gets a push
```

**Fan-out:** one event, many independent consumers (SNS -> multiple SQS, or EventBridge rule -> multiple targets). Each consumer has its own retries and DLQ, so a failing notification service does not block database loading.

**Competing consumers:** many workers read from one queue; each message goes to one worker. Throughput scales with worker count.

**Claim check:** store large payloads in S3; send only a reference.

```
 Producer: PUT s3://bucket/payloads/abc.json  -->  SQS message {"s3Key": "payloads/abc.json"}
 Consumer: receive message --> GET s3 object --> process
```

**Request-reply over queues:** a reply queue and correlation ID, when the caller needs an async answer.

**Event notification vs event-carried state transfer:**
- *Event notification*: small event ("File f-981 validated"), consumers fetch details if needed. Smaller events, more calls.
- *Event-carried state transfer*: event includes the needed data (rows, errors, bankId). Fewer calls, larger events, consumers keep local copies.

**Choreography vs orchestration:**
- *Choreography*: services react to each other's events; no central controller (EventBridge). Loosely coupled, but the overall flow is hard to see.
- *Orchestration*: a central workflow tells services what to do (Step Functions). Clear flow and error handling, more central coupling.
A common blend: orchestration inside a bounded context (the file-ingestion workflow), choreography between contexts (ingestion emits `FileLoaded`; reporting and billing react).

## 13. Idempotency

**Idempotent** means doing an operation twice has the **same effect as doing it once**. Because SQS, SNS, EventBridge, S3 notifications and Lambda retries are **at least once**, every consumer must be idempotent. Otherwise a duplicate message loads the same bank file twice, or charges a fee twice.

**Analogy:** pressing an elevator button five times still calls one elevator.

Techniques:

1. **Idempotency key + record of processed keys**: before processing, try to insert the key (message ID, or better a business key such as `bankId + fileChecksum`) into a table with a **unique constraint** or a DynamoDB conditional put. If it already exists, skip.

```sql
-- SQL Server: processed-message table with a unique key
CREATE TABLE dbo.ProcessedMessage (
    IdempotencyKey  NVARCHAR(200) NOT NULL PRIMARY KEY,
    ProcessedOn     DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);
```

```csharp
// Inside one transaction: claim the key, then do the work. A duplicate fails the insert.
await using var tx = await db.Database.BeginTransactionAsync(ct);
try
{
    db.ProcessedMessages.Add(new ProcessedMessage { IdempotencyKey = key });
    await db.SaveChangesAsync(ct);                 // throws on duplicate primary key
}
catch (DbUpdateException) when (IsDuplicateKey())
{
    await tx.RollbackAsync(ct);
    return; // already processed: acknowledge and skip
}
await LoadRowsAsync(fileId, ct);
await db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);
```

DynamoDB version: `PutItem` with `ConditionExpression = "attribute_not_exists(pk)"` and a TTL to clean old keys. (Powertools for AWS Lambda has an **idempotency utility** for Python, TypeScript, Java and .NET that does this for you.)

2. **Natural idempotency**: use upserts (`MERGE`) instead of inserts, set state to an absolute value (`status = 'LOADED'`) instead of increments.
3. **Version / sequence checks**: ignore events older than the current state (`if event.version <= entity.version then skip`).
4. **Deterministic IDs**: derive IDs from content (file checksum), so re-processing produces the same records.
5. **Idempotent APIs**: clients send an `Idempotency-Key` header on POST; the server stores the response for that key and returns it on retries.

Business-level duplicate: the **same bank uploading the same file twice** is a different problem from a duplicated message. Detect it with a checksum (`SHA-256`) per bank and decide on the business rule (reject, warn or allow).

## 14. Retries, backoff, jitter and poison messages

Failures are normal in distributed systems: throttling (429), timeouts, brief network errors, a database failover.

- **Retry only transient errors** (timeouts, 429, 5xx, connection resets). Do **not** retry validation errors (400) or "not found": they will fail forever.
- **Exponential backoff**: wait longer after each failure (for example 100 ms, 200 ms, 400 ms, 800 ms...), with a **maximum** delay and a **maximum number of attempts**.
- **Jitter**: add randomness to the delay so thousands of clients do not retry at the same instant (the **thundering herd**). "Full jitter" = random between 0 and the exponential delay.
- **Timeouts** on every network call. A call without a timeout can hang a worker forever.
- **Circuit breaker**: after many failures, stop calling a failing dependency for a while, fail fast, then test with a few calls ("half-open").
- **Retry budgets**: limit retries to a fraction of traffic to avoid amplifying an outage (retries at every layer multiply: 3 layers x 3 retries = 27 calls).

The **AWS SDKs already retry** throttling and transient errors with backoff and jitter (configurable "standard" and "adaptive" retry modes). Do not wrap them in naive extra retries.

.NET with Polly (via `Microsoft.Extensions.Http.Resilience`):

```csharp
builder.Services.AddHttpClient<IPartnerBankClient, PartnerBankClient>()
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 4;
        options.Retry.BackoffType = DelayBackoffType.Exponential;
        options.Retry.UseJitter = true;
        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(10);
        options.CircuitBreaker.FailureRatio = 0.5;
    });
```

**Poison messages:** a message that can never succeed (corrupt file, unknown bank). Without protection, it is retried forever. Protection: `maxReceiveCount` + DLQ, alarms on DLQ depth, and classify errors in code: for permanent errors, record the failure (mark file `REJECTED` with reason), **delete the message** and notify, instead of letting it bounce to the DLQ.

## 15. Sagas and the outbox pattern

### The problem

In a microservice world, one business operation spans several services, each with its own database. You **cannot** have one ACID transaction across them (and distributed two-phase commit is fragile and not supported by most cloud services).

### Saga

A **saga** is a sequence of **local transactions**; each step publishes an event or is triggered by an orchestrator. If a later step fails, the saga runs **compensating actions** to undo earlier steps (semantically, for example "cancel reservation", "refund").

Example: onboarding a bank's dataset:

1. Reserve a processing slot (ingestion service).
2. Load data (loader).
3. Create billing record (billing service).
4. If billing fails -> compensate: delete loaded data or mark it inactive, release the slot, notify.

Implement as:

- **Orchestrated saga** with **Step Functions** (each step a Task, each with a Catch that goes to compensation steps). Clear and auditable. Recommended for most teams.
- **Choreographed saga** via events (each service listens and reacts, including compensations). Less central control, harder to follow.

```
 Step Functions orchestrated saga
 [Reserve] -> [Load] -> [Bill] -> Success
                 |         | (fails)
                 |         v
                 |    [Undo Load] -> [Release Slot] -> [Notify] -> Fail
                 v (fails)
            [Release Slot] -> [Notify] -> Fail
```

### Transactional outbox

**Problem:** your service updates its database **and** publishes an event. If it commits the DB but crashes before publishing, the event is lost; if it publishes first and the DB commit fails, the event lies. This is the **dual write** problem.

**Outbox solution:** in the **same database transaction** as the business change, insert the event into an `Outbox` table. A separate relay process reads unsent outbox rows and publishes them to SNS/EventBridge/SQS, marking them sent. Delivery is at least once, so consumers stay idempotent.

```
 BEGIN TRAN
   UPDATE OnboardingSession SET Status = 'Submitted' ...
   INSERT INTO Outbox (Id, Type, Payload) VALUES (..., 'OnboardingSubmitted', '{...}')
 COMMIT
          |
 Outbox relay (background service, or CDC from the DB log via DMS / Debezium)
          |
          v
   EventBridge bus  --> consumers (analyst notifications, reporting, audit)
```

With DynamoDB, use **DynamoDB Streams + EventBridge Pipes** as a built-in outbox: write the item; the stream emits the change; the pipe publishes it.

## 16. Worked example: event-driven bank-file ingestion pipeline

This mirrors your product: banks upload data files; the platform validates and loads them, then reports on them.

### Requirements

- Banks upload CSV files (up to several GB) from the web app, or via SFTP.
- Each file must be validated, mapped and loaded into the relational database; results visible in the UI.
- Never lose a file; never load a file twice.
- Handle spikes (month-end, many banks at once) without falling over.
- Audit trail of every step; PII protected.

### Architecture

```
  Bank user (browser)                      Bank SFTP client
        |  1. POST /uploads (auth via Auth0)       |
        v                                          v
  +-----------+   2. presigned PUT URL       AWS Transfer Family (SFTP)
  | Web/API   |---------------------------+        |
  | ECS task  |                           |        |
  +-----------+                           v        v
        ^                      +--------------------------------+
        |                      | S3: sbfe-uploads-prod          |
        |                      |  incoming/{bankId}/{uuid}/f.csv|  SSE-KMS, versioning,
        |                      +----------------|---------------+  Block Public Access
        |                                       | 3. ObjectCreated event (prefix incoming/, suffix .csv)
        |                                       v
        |                      +--------------------------------+
        |                      | SQS: file-ingest (standard)    |-- after 5 failed receives --> SQS DLQ
        |                      |  visibility 15 min, long poll  |                                |
        |                      +----------------|---------------+                     CloudWatch alarm -> SNS -> on-call
        |                                       | 4. long-poll receive
        |                                       v
        |                      +--------------------------------+
        |                      | Worker service (ECS Fargate)   |  scales on backlog per task
        |                      |  - idempotency check           |  task role: s3:GetObject incoming/*,
        |                      |  - stream file from S3         |  sqs consume, secret read, kms:Decrypt
        |                      |  - validate + map rows         |
        |                      |  - bulk load in batches        |
        |                      +-------|----------------|-------+
        |                              | 5. load        | 6. publish "FileLoaded"/"FileRejected"
        |                              v                v
        |                      +----------------+   EventBridge bus (sbfe-app-bus)
        +----- 7. status ------| RDS SQL Server |     |-> rule: notify bank (SNS/email)
                               | Multi-AZ,      |     |-> rule: audit archive (Firehose -> S3, Object Lock)
                               | private subnet |     |-> rule: start reporting refresh (Step Functions)
                               +----------------+
```

### Step by step

1. **Upload request.** The browser calls `POST /api/uploads` with file name and size. The API checks the user's bank and permission, writes an `Upload` row (`status = PENDING`, `uploadId`), and returns a **presigned PUT URL** for `incoming/{bankId}/{uploadId}/{fileName}` (or multipart URLs for big files).
2. **Direct upload.** The browser PUTs the file straight to S3. The API is not involved; ALB timeouts do not matter.
3. **Event.** S3 emits `ObjectCreated` to the **SQS queue** (or to EventBridge first if you want content filtering and multiple targets). The queue policy allows only this bucket.
4. **Worker receives.** A worker long-polls, gets the message (object key, size, eTag, sequencer), and immediately:
   - Parses `bankId` and `uploadId` from the key.
   - **Idempotency**: inserts `uploadId` into `ProcessedMessage` (or moves the `Upload` row from `PENDING` to `PROCESSING` with a conditional update `WHERE Status = 'PENDING'`). If that affects zero rows, it is a duplicate: delete the message and stop.
   - Starts a **visibility heartbeat** (extend visibility every few minutes while processing large files).
5. **Process.** The worker **streams** the file from S3 (never loads gigabytes into memory), validates rows, applies the bank's mapping, and **bulk inserts** in batches (`SqlBulkCopy`) inside a transaction or into a staging table followed by a set-based `MERGE`. Writes progress so the UI can show it.
6. **Finish.** On success: mark `LOADED`, publish `FileLoaded` to EventBridge (via the outbox), then **delete the SQS message**. On a **permanent** error (bad format): mark `REJECTED` with reasons, publish `FileRejected`, delete the message. On a **transient** error (DB failover, throttling): do not delete; the message reappears after the visibility timeout; after `maxReceiveCount` it lands in the **DLQ** and an alarm pages someone.
7. **Status.** The UI polls `GET /api/uploads/{id}` or receives a push (SignalR / WebSocket).

### Key configuration choices and why

| Choice | Reason |
|---|---|
| Presigned URLs | Large files never pass through the API; scales and avoids timeouts |
| Key includes `bankId/uploadId` | Per-bank IAM/prefix policies, unique keys, natural idempotency key |
| SQS between S3 and workers | Buffers month-end spikes, retries, DLQ, back pressure on the database |
| Standard queue (not FIFO) | Files are independent; idempotency handles duplicates; higher throughput. Use **fair queues** with bank as the group if one bank floods the queue |
| Visibility timeout > max processing + heartbeat | Prevents two workers processing the same file |
| `maxReceiveCount = 5` + DLQ + alarm | Poison files are isolated, humans notified |
| ECS Fargate workers, not Lambda | Files can take longer than Lambda's limit; streaming and bulk load need steady CPU/memory |
| Scale on backlog per task, with max tasks | Fast catch-up, but capped to protect SQL Server connections |
| Outbox for events | Database state and published events never disagree |
| S3 SSE-KMS, Object Lock on audit bucket | Fintech compliance: encryption with audit, immutable audit trail |
| VPC endpoints for S3, SQS, Secrets, Logs | Private traffic, lower NAT cost |

### When to add Step Functions

If processing grows into several stages (virus scan -> detect structure -> map -> validate -> human resolution -> load -> notify), with waits for user decisions (like your onboarding wizard's Resolve step), use **Step Functions**: a Standard workflow per file, `.waitForTaskToken` for the human decision, `ecs:runTask.sync` for heavy stages, Retry/Catch per step, and the execution history as an audit trail.

### Virus/malware scanning

Files from external parties should be scanned before processing. Options: **Amazon GuardDuty Malware Protection for S3** (scans new objects and tags them with the result; you then process only clean objects, for example by triggering from the GuardDuty scan result event in EventBridge instead of the raw upload), or a third-party scanner.

## 17. Observability for async systems

- **Correlation ID**: generate one at upload (`uploadId`) and include it in every log line, message attribute and event, so you can follow a file end to end.
- **Metrics to watch**:
  - SQS: `ApproximateNumberOfMessagesVisible` (backlog), `ApproximateAgeOfOldestMessage` (latency; best alarm for "processing is stuck"), `NumberOfMessagesSent/Received/Deleted`, DLQ depth.
  - Lambda: `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions`, `IteratorAge` (streams).
  - EventBridge: `FailedInvocations`, `ThrottledRules`, `DeadLetterInvocations`.
  - Step Functions: `ExecutionsFailed`, `ExecutionsTimedOut`.
  - Business metrics: files processed per hour, rows loaded, rejection rate per bank (emit with CloudWatch Embedded Metric Format).
- **Tracing** with AWS X-Ray / OpenTelemetry across API Gateway, Lambda, SQS, SNS, Step Functions (File 06).
- **Dashboards** per pipeline stage and **alarms** on backlog age and DLQ depth.

## 18. Common mistakes and cost traps

1. **Non-idempotent consumers** (duplicates load data twice).
2. **Visibility timeout shorter than processing time**: the same message is processed by two workers concurrently.
3. **No DLQ** or a DLQ with no alarm (failures silently accumulate, or messages expire).
4. **Short polling**: paying for millions of empty receives. Use long polling.
5. **Big payloads in messages** instead of S3 claim check.
6. **Lambda chains calling Lambdas synchronously**: paying for waiting, cascading failures. Use queues or Step Functions.
7. **Unbounded consumer scaling** overwhelming the database. Cap concurrency.
8. **Retrying permanent errors**, or retry storms without backoff and jitter.
9. **Assuming ordering** with standard SQS, SNS or EventBridge.
10. **S3 -> Lambda writing back to the same prefix** (infinite loop and a large bill).
11. **Step Functions Standard for very high-volume, short workflows** (cost per state transition adds up; Express may fit better), or Express for long, audit-critical processes.
12. **Forgetting resource policies**: S3 cannot send to SQS, SNS cannot deliver to SQS, EventBridge cannot invoke a target, because the queue/topic/function policy does not allow the service principal (with `aws:SourceArn`).
13. **Ignoring `PutEvents` partial failures** (`FailedEntryCount`).
14. **Kinesis shards over-provisioned** for low traffic (use on-demand mode or right-size), or EventBridge used for very high throughput streaming better suited to Kinesis.
15. **API Gateway REST API used where HTTP API is enough** (higher cost per request).

## 19. Key takeaways

- Async messaging decouples services, levels load and improves resilience, at the cost of eventual consistency, duplicates and harder debugging.
- SQS is the work queue: standard (at-least-once, best-effort order) or FIFO (ordered per group, deduplicated). Get the visibility timeout, long polling, DLQ and alarms right.
- SNS is pub/sub fan-out; SNS -> SQS gives each consumer its own buffer and retries.
- EventBridge routes events by content to many targets, carries AWS and SaaS events, and adds Scheduler, Pipes and archive/replay.
- Step Functions orchestrates multi-step workflows with retries, catches, parallelism, human waits and visible history; Temporal is the code-first, portable alternative.
- API Gateway: HTTP API for most new APIs; REST API for API keys/usage plans, WAF, caching, private APIs; WebSocket for push.
- Kinesis/MSK are streams (ordered, replayable, multiple consumers); Firehose delivers streams into S3 and warehouses.
- Every consumer must be idempotent; retry only transient errors with exponential backoff and jitter; isolate poison messages.
- Use sagas for cross-service operations and the outbox pattern to publish events reliably.
- The file-ingestion reference: presigned upload -> S3 event -> SQS -> idempotent ECS worker -> RDS -> events, with DLQ and alarms.

## 20. Interview questions with model answers

**1. What is the visibility timeout in SQS?**
The period after a consumer receives a message during which it is hidden from other consumers. If the consumer does not delete it before the timeout, it becomes visible again and is redelivered. Set it longer than processing time and extend it for long jobs.

**2. Standard vs FIFO SQS queues?**
Standard offers nearly unlimited throughput, at-least-once delivery and best-effort ordering. FIFO guarantees order within a message group and deduplicates within five minutes, with throughput limits. Use FIFO only when ordering per entity truly matters.

**3. What is a dead-letter queue and how do you use it?**
A queue receiving messages that failed processing more than maxReceiveCount times. It isolates poison messages, keeps them for investigation, and should have an alarm; after fixing the issue you redrive messages back to the source queue.

**4. Long polling vs short polling?**
Short polling returns immediately even if no messages, causing many empty, billable responses. Long polling waits up to 20 seconds for messages, reducing cost and empty responses. Long polling is the recommended default.

**5. SNS vs SQS?**
SNS pushes each message to all subscribers (pub/sub, one-to-many). SQS stores messages until a consumer pulls and deletes them (point-to-point, buffering). Combining them gives fan-out with independent, durable queues per consumer.

**6. SNS vs EventBridge?**
SNS is a high-throughput, low-latency pub/sub with attribute or body filtering. EventBridge offers richer content-based routing, AWS and SaaS event sources, many target types, cross-account buses, schema registry, archive and replay, Scheduler and Pipes. EventBridge is the usual choice for domain events; SNS for simple high-volume fan-out.

**7. How do you make a message consumer idempotent?**
Use an idempotency key, ideally a business key, and record it atomically with the work, using a unique constraint or a DynamoDB conditional write; skip if it already exists. Prefer upserts and absolute state changes, check versions to ignore stale events, and derive IDs deterministically.

**8. What is exponential backoff with jitter and why use it?**
Retrying with increasing delays and random variation. Backoff gives a struggling dependency time to recover; jitter spreads retries so many clients do not retry at the same moment and cause a thundering herd.

**9. Describe a highly available file ingestion pipeline on AWS.**
Browser uploads via presigned URL to an encrypted, versioned S3 bucket; ObjectCreated goes to an SQS queue with a DLQ; ECS Fargate workers in multiple AZs long-poll, check idempotency, stream and validate the file, bulk load into Multi-AZ RDS, publish events via an outbox to EventBridge, then delete the message. Scale workers on backlog with a cap, alarm on oldest message age and DLQ depth.

**10. When would you use Step Functions instead of just queues and Lambda?**
When a process has multiple steps with branching, retries, timeouts, parallel work, compensation or human approval, and I want central visibility and audit history. It avoids Lambda-to-Lambda chains and scattered error handling.

**11. Step Functions Standard vs Express?**
Standard runs up to a year with exactly-once step semantics and full history, priced per state transition; good for long business processes. Express runs up to five minutes at very high volume with at-least-once (async) semantics, priced per request and duration; good for high-volume short event processing.

**12. What is a saga?**
A way to keep data consistent across services without distributed transactions: a series of local transactions where each failure triggers compensating actions to undo earlier steps. It can be orchestrated (Step Functions) or choreographed (events).

**13. What problem does the transactional outbox solve?**
The dual-write problem: updating a database and publishing an event atomically. The event is written to an outbox table in the same transaction, then a relay publishes it, guaranteeing at-least-once publication that matches committed state.

**14. HTTP API vs REST API in API Gateway?**
HTTP APIs are cheaper, faster and simpler, with JWT authorizers. REST APIs add API keys and usage plans, request validation and transformation, caching, WAF integration, edge-optimized and private endpoints. Choose REST only when you need those features.

**15. How do you rate-limit an external partner using your API?**
Use API Gateway REST API usage plans with API keys per partner (rate, burst and quota), plus WAF rate-based rules; clients receive 429 and should retry with backoff. Alternatively enforce limits in the app with a Redis token bucket.

**16. Kinesis Data Streams vs SQS?**
Kinesis is an ordered, replayable stream partitioned by key, where multiple consumers read independently and can re-read within retention. SQS is a queue where each message is processed by one consumer and deleted. Use Kinesis for event streams and analytics, SQS for work distribution.

**17. A queue's oldest message age keeps growing. What do you check?**
Whether workers are running and healthy, scaling limits or max concurrency caps, errors causing repeated redelivery, a slow downstream (database locks, throttling), visibility timeout issues, and whether a poison message is being retried. Then scale out or fix the bottleneck.

**18. How would you schedule a nightly job in a cloud-native way?**
EventBridge Scheduler with a cron expression and time zone, targeting an ECS RunTask, Lambda or Step Functions execution, with retries and a DLQ. It survives application restarts and does not depend on one container running a scheduler.

**19. How do you handle a message that can never succeed?**
Classify errors: for permanent failures, record the failure state with reasons, notify, and delete the message; for unexpected cases, let maxReceiveCount move it to a DLQ with an alarm. Never retry permanent errors indefinitely.

**20. Orchestration vs choreography?**
Orchestration uses a central coordinator that calls each step, making flow and errors explicit. Choreography lets services react to events with no central controller, reducing coupling but making end-to-end flow harder to see. Often orchestration within a domain and choreography between domains.

