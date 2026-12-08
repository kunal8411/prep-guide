# Interview Prep Guide: Full Stack (6+ years)

JavaScript, TypeScript, React, Node.js, SQL, MongoDB, HLD, LLD and DSA. Each topic goes from basic to advanced and lists the questions interviewers usually ask. Where a question needs a real answer (partitioning, Kafka vs RabbitMQ, choosing a database), a short one is included.

---

## 1. JavaScript

**Basics**
- `var`, `let` and `const`; hoisting and the temporal dead zone ("What does this print?").
- Data types, `==` vs `===`, type coercion, truthy and falsy values.
- Scope (global, function, block), arrow functions vs regular functions.
- The rules for what `this` points to (default, implicit, explicit, `new`, arrow functions).
- Spread and rest, destructuring, `map`/`filter`/`reduce`/`find`/`some`/`every`.
- Shallow vs deep copy (`structuredClone`, spread, `JSON` and its limits).

**Intermediate**
- **Closures:** private variables, a counter, the `var`-in-a-loop with `setTimeout` puzzle.
- **Prototypes:** the prototype chain, `__proto__` vs `prototype`, classes as syntax sugar over prototypes.
- `call`, `apply` and `bind`.
- **Event loop (asked almost every time):** call stack, microtasks vs macrotasks. Output questions that mix `setTimeout`, `Promise.then` and `async/await`.
- **Promises:** states, chaining, error handling, `Promise.all` vs `allSettled` vs `race` vs `any`.
- Currying, debounce vs throttle, memoization, higher-order functions.
- **DOM events:** bubbling vs capturing, event delegation, `preventDefault` vs `stopPropagation`.
- ES modules vs CommonJS, generators and iterators, `Symbol`, `WeakMap`/`WeakSet`.
- `Object.freeze` vs `seal`, getters and setters, `?.` and `??`.

**Advanced (often live coding)**
- **Polyfills:** `bind`, `map`, `reduce`, `Promise.all`, `Promise.allSettled`, a basic `Promise`.
- **Write from scratch:**
  - debounce and throttle
  - deep clone and deep equal
  - flatten an array or object
  - `curry` (`sum(1)(2)(3)()`) and `compose`/`pipe`
  - an event emitter
  - an LRU cache
  - retry with backoff
  - **a promise pool** (run N async tasks with a concurrency limit)
- Memory leaks (forgotten listeners, timers, closures), how garbage collection works (mark and sweep).
- `Proxy` and `Reflect`.
- **The browser:** how a page renders (critical rendering path), reflow vs repaint, Web Workers, `localStorage` vs `sessionStorage` vs cookies.
- **Web security:** CORS, XSS, CSRF, Content Security Policy.
- **Performance:** lazy loading, tree shaking, Core Web Vitals (LCP, INP, CLS).

---

## 2. TypeScript

**Basics**
- `type` vs `interface` (declaration merging, extending), union vs intersection types, literal types.
- `any` vs `unknown` vs `never` vs `void`.
- Enums vs union of string literals vs `as const`.
- Optional and readonly properties, access modifiers, abstract classes.

**Intermediate**
- **Narrowing:** `typeof`, `in`, `instanceof`, **discriminated unions**, custom type guards (`x is Foo`), assertion functions.
- **Generics:** constraints (`T extends ...`), defaults, generic functions, classes and components.
- `keyof`, `typeof`, indexed access types (`T["id"]`).
- **Utility types:** `Partial`, `Required`, `Pick`, `Omit`, `Record`, `Readonly`, `ReturnType`, `Parameters`, `Awaited`, `Exclude`, `Extract`, `NonNullable`.
- `satisfies` vs type annotations, function overloads.

**Advanced**
- **Mapped types**, **conditional types**, `infer`, template literal types.
- **Build your own utilities (common live task):** `MyPick`, `MyOmit`, `DeepPartial`, `DeepReadonly`, a `ReturnType` clone, a type that gets a `Promise`'s value.
- Structural typing ("Why does this object with extra properties type-check?").
- `tsconfig` strict flags (`strict`, `noImplicitAny`, `strictNullChecks`), `.d.ts` declaration files, typing third-party libraries.
- **Typing React:** props, children, events, generic components (`<Table<T>>`), `forwardRef`.
- Compile-time vs runtime safety: validating API responses with zod.

---

## 3. React

**Basics**
- JSX, the virtual DOM, reconciliation, **why keys matter** (and why using the index as a key causes bugs).
- Props vs state, controlled vs uncontrolled inputs, lifting state up, composition vs inheritance.

**Hooks (core of every interview)**
- `useState`: batching, functional updates, why state looks stale inside a closure.
- `useEffect`: the dependency array, cleanup, race conditions in data fetching, why StrictMode runs it twice, **"You might not need an effect."**
- `useRef` (DOM access and mutable values), `useContext`, `useReducer`, `useLayoutEffect` vs `useEffect`, `useId`.
- `useMemo` and `useCallback`: **when they help and when they're just overhead.**
- Custom hooks (expect "write `useDebounce`, `useFetch` or `useLocalStorage`"), and why the rules of hooks exist.

**Advanced**
- **Re-renders:** what triggers them, `React.memo`, why Context re-renders all consumers and how to split contexts.
- Code splitting (`lazy`, `Suspense`), error boundaries, portals.
- Fiber, concurrent rendering, `useTransition` and `useDeferredValue`, automatic batching (React 18).
- **React 19:** Actions, `useActionState`, `useOptimistic`, `use()`, ref as a normal prop, the React Compiler, Server Components.
- SSR vs SSG vs CSR, hydration (Next.js basics).
- **State management:** Redux Toolkit vs Zustand vs Context. **Server state belongs in React Query, not Redux.**
- Long lists (virtualization), forms (react-hook-form), accessibility, testing with React Testing Library.
- Micro-frontends, and a sensible folder structure for large apps.

**Machine coding tasks (60 to 90 minutes)**
- Autocomplete with debounce and caching, infinite scroll, pagination, a data table with sort and filter.
- Modal, tabs, accordion, star rating, OTP input, progress bar.
- File-explorer tree, nested comments, a Kanban board with drag and drop, a multi-step form wizard.

---

## 4. Node.js

**Basics**
- What "single-threaded but non-blocking" means, the role of libuv.
- CommonJS vs ESM, `require` caching, npm scripts, `package-lock`.

**Intermediate**
- **The event loop in Node:**
  - its phases: timers, pending callbacks, poll, check, close
  - `process.nextTick` vs `setImmediate` vs `setTimeout(0)` vs promise callbacks, as output questions
- **The libuv thread pool:** what uses it (file system, crypto, DNS, zlib) and its default size of 4.
- **What blocks the event loop**, and how to find it and fix it (CPU-heavy JSON work or loops, sync file APIs).
- **Streams:** readable, writable, transform, duplex, **backpressure**, `pipeline`. Classic question: "Upload or process a 5 GB file without running out of memory."
- Buffers, `EventEmitter`.
- **Express:** middleware order, error-handling middleware, async errors, `router` structure.

**Advanced**
- `worker_threads` vs `cluster` vs `child_process`. How to use every CPU core (cluster, PM2, or containers scaled sideways).
- **Memory leaks:** heap snapshots, `--inspect`, clinic.js.
- Graceful shutdown (SIGTERM, draining connections), `unhandledRejection` and `uncaughtException`.
- **Auth:** JWT access and refresh tokens, where to store tokens, sessions vs JWT, OAuth2/OIDC.
- **Security:** helmet, rate limiting, input validation, injection (SQL and NoSQL), CORS.
- **Background work:** BullMQ or RabbitMQ consumers, idempotent jobs, retries.
- **Real-time:** WebSockets (Socket.IO) vs SSE, and scaling them (Redis adapter, sticky sessions).
- Logging (pino), observability, configuration and secrets.

---

## 5. SQL databases

**Basics**
- Join types, `WHERE` vs `HAVING`, `GROUP BY`, **the order a query runs in** (FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY).
- `UNION` vs `UNION ALL`, subquery vs CTE vs temp table, `DELETE` vs `TRUNCATE` vs `DROP`.
- Keys (primary, foreign, unique, composite, surrogate vs natural).
- Normalization (1NF, 2NF, 3NF, BCNF) and **when to denormalize**.

**Query writing (always asked)**
- Nth highest salary, top 3 per department, finding and deleting duplicates.
- Employees earning more than their manager, running totals, consecutive days, gaps and islands, pivot.
- **Window functions:** `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`, `SUM() OVER (PARTITION BY ...)`.

**Indexes and performance**
- Clustered vs non-clustered, **column order in a composite index** (the leftmost-prefix rule), covering indexes (`INCLUDE`).
- How B-tree indexes work, selectivity.
- **When an index isn't used:** a function on the column, a leading `%` in `LIKE`, implicit type conversion, `OR`.
- What too many indexes cost writes.
- **Execution plans:** seek vs scan, key lookups, statistics, parameter sniffing.
- **"A query is slow, walk me through it":** plan, then indexes, statistics, blocking, then rewriting the query.
- OFFSET vs keyset (cursor) pagination, N+1 queries, connection pooling.

**Transactions and concurrency**
- ACID (see the HLD section).
- **Isolation levels** and the problems each one allows: dirty read, non-repeatable read, phantom read, lost update.
- Locks, **deadlocks** (what causes them, how to avoid them, how to find them), optimistic vs pessimistic concurrency (`RowVersion`), MVCC and snapshot isolation.
- Stored procedures vs functions vs views, triggers and their downsides.

---

## 6. MongoDB

- **Document model:** BSON, the 16 MB document limit. **Embed vs reference:**
  - embed when a parent has only a few children
  - reference when it can have many, or when the list grows without bound
- **Schema design patterns:** bucket, computed, subset, extended reference, polymorphic, outlier.
- **Example prompts:** "Design the schema for an e-commerce store / blog with comments / chat."
- **Indexes:**
  - kinds: single-field, compound, multikey (arrays), text, TTL, partial, sparse, wildcard, geo
  - **the ESR rule** for compound index order: Equality first, then Sort, then Range
  - `explain()`: COLLSCAN vs IXSCAN
- **Aggregation pipeline:** `$match`, `$group`, `$project`, `$lookup`, `$unwind`, `$facet`, `$bucket`. Put `$match` first so it can use an index.
- **Replica sets:** primary and secondaries, elections, the oplog, read preference, **write concern and read concern** (`w: majority`).
- **Transactions:** multi-document since 4.0. Why you should design so you rarely need them.
- **Sharding:** mongos, config servers, chunks, the balancer, hashed vs ranged shard keys, jumbo chunks, resharding.
- Change streams, Mongoose (schemas, middleware, `populate`, `lean()`).
- **Mongo vs SQL:** when to pick each (see "Choosing a database" below).

---

## 7. HLD (system design): concepts to know thoroughly

### 7.1 ACID, BASE and CAP
- **ACID:**
  - **Atomicity:** all or nothing (undo/redo logs).
  - **Consistency:** constraints still hold after the transaction.
  - **Isolation:** concurrent transactions behave as if they ran one after another, as far as the isolation level allows.
  - **Durability:** once committed, the data survives a crash (write-ahead log).
- **BASE:** Basically Available, Soft state, Eventually consistent. The model most NoSQL and distributed systems follow.
- **CAP:** when the network splits, you choose consistency (CP) or availability (AP). **PACELC** adds that even without a split, you trade latency against consistency.
- **Consistency models:** strong, eventual, read-your-writes, causal.
- **Expect:** "Why is a bank transfer ACID while a like counter can be eventually consistent?"

### 7.2 Load balancers
- **L4 vs L7:** L4 routes by TCP/UDP, fast, can't read the request. L7 routes by HTTP path, header or cookie, and can terminate TLS.
- **Algorithms:**
  - round robin and weighted round robin
  - least connections and least response time
  - IP hash
  - **consistent hashing**, when the same key must reach the same server, as with caches
- Health checks (active and passive), connection draining.
- **Sticky sessions:** why to avoid them (uneven load, lost sessions). Keep servers stateless and put sessions in Redis.
- TLS termination, reverse proxy vs load balancer vs API gateway.
- The load balancer as a single point of failure: an active-passive pair with a floating IP. Global load balancing with GeoDNS or Anycast.
- **Tools:** Nginx, HAProxy, Envoy, AWS ALB (L7) and NLB (L4), Azure Application Gateway and Front Door.

### 7.3 Kafka vs RabbitMQ

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed, append-only **log** | **Message broker** with queues |
| After it's read | Kept for the retention period; **can be replayed** | Deleted once acknowledged |
| Ordering | Guaranteed **within a partition** | Per queue, with a single consumer |
| Scaling consumers | Consumer groups, one consumer per partition | Competing consumers on a queue |
| Routing | By topic and partition key | Rich: direct, topic, fanout and headers exchanges |
| Throughput | Very high (millions of messages a second) | Moderate, low latency |
| Best for | Event streaming, change data capture, analytics, event sourcing, logs | Task queues, work distribution, request/reply, complex routing |

**Kafka questions**
- **Ordering:** how to keep it per user (use the user id as the partition key).
- **Partitions:** how many, and why you can't have more consumers than partitions.
- **Offsets:** committing them, auto vs manual commit.
- **Rebalancing:** what happens when a consumer joins or dies.
- **Delivery guarantees:** at-least-once vs exactly-once (idempotent producer plus transactions), and why consumers should be idempotent anyway.
- **Errors:** retry topics and a dead-letter queue (Kafka has none built in).
- **Durability:** replication factor, ISR, `acks=all`, `min.insync.replicas`.
- **Under the hood:** ZooKeeper replaced by KRaft, and why Kafka is fast (sequential disk writes, the page cache, zero-copy).

**RabbitMQ questions**
- Acknowledgements (ack and nack), prefetch.
- Dead-letter exchanges, retrying with a TTL.
- Durable queues and persistent messages, quorum queues.
- How to handle a poison message.

**Also know**
- The **outbox pattern**: write to the database and publish the event reliably.
- **Idempotency keys.**
- Point-to-point vs publish/subscribe.
- Where SQS/SNS and Azure Service Bus fit.

### 7.4 Data partitioning and sharding

**Terms**
- **Partitioning:** splitting a table into pieces, usually on **one database server**. Examples: SQL Server partition functions and schemes, PostgreSQL declarative partitioning. Mainly helps maintenance, archiving and partition pruning.
- **Sharding:** splitting data across **many servers**. Each shard holds part of the rows. This is how you scale writes and storage.
- **"Data splitting" usually means one of two things:**
  - **Vertical:** split columns or tables out by feature, for example user profile vs user activity, or one database per microservice.
  - **Horizontal:** split rows across partitions or shards.

**When to do it.** Partitioning is a last resort. Exhaust these first:
1. Indexes and query tuning.
2. Caching (Redis).
3. **Read replicas** for read-heavy load.
4. A bigger server (vertical scaling).
5. Archiving cold data.

Partition or shard when:
- **writes** outgrow one primary server
- the data no longer fits one node
- tables have hundreds of millions to billions of rows and maintenance or index rebuilds hurt
- you need to drop old data cheaply (time-based partitions)
- tenants must be isolated, or data must stay in a region (residency)

**Strategies**

| Strategy | How | Good for | Risk |
|---|---|---|---|
| **Range** | By date or id range | Time series, archiving, range queries | Hot partition (all new writes land in the latest one) |
| **Hash** | `hash(key) % N` | Even spread | Range queries hit every shard; changing N moves most of the data |
| **Consistent hashing** | Hash ring with virtual nodes | Adding or removing nodes moves little data | More complex |
| **List / geo / tenant** | By region or customer | Data residency, multi-tenant SaaS | Uneven tenants |
| **Directory (lookup)** | A lookup table maps key to shard | Flexible, easy to move one tenant | The lookup table becomes a bottleneck or single point of failure |

**Choosing the shard key** (the most important question):
- many distinct values
- spreads data and load evenly
- matches the **main query pattern**, so most queries hit one shard
- avoids cross-shard joins and transactions
- never changes

Examples: `user_id` for a social app, `tenant_id` for SaaS, `order_id` hashed for orders. **A bad key creates a hotspot**, such as one celebrity's account or the current date.

**Problems sharding brings** (interviewers ask this):
- **Queries and transactions:** cross-shard joins (denormalize, or compose results in the application), distributed transactions (use a saga instead of two-phase commit).
- **IDs and indexes:** globally unique ids (Snowflake ids, UUIDv7), global vs local secondary indexes.
- **Operations:** rebalancing and resharding, backups, keeping data consistent during the move.

**Tools**
- **PostgreSQL:** native partitioning, plus **Citus** for sharding.
- **MySQL:** **Vitess** (used by YouTube and Slack), ProxySQL.
- **SQL Server:** partitioned tables with partition switching. **Azure SQL:** elastic database tools, Hyperscale.
- **MongoDB:** native sharding (mongos and the balancer), with online resharding since 5.0.
- **Partition automatically by partition key:** Cassandra, DynamoDB, Cosmos DB.
- **Distributed SQL that splits data for you:** CockroachDB, YugabyteDB, Google Spanner, TiDB.
- **Kafka:** partitions.

**Is there downtime?** It depends on the approach, but **it can be done with almost none**:
- **Partitioning an existing large table in place** means moving every row, which locks or slows the table. Instead:
  1. Create a new partitioned table.
  2. **Backfill it** in batches.
  3. Keep it in sync with **dual writes or change data capture** (Debezium).
  4. Compare the two, then **cut over** behind a feature flag, with at most a few seconds read-only.
- **PostgreSQL:** attach or detach partitions with little locking. **SQL Server Enterprise:** rebuild indexes online onto a partition scheme. Partition switching is metadata-only and instant.
- **MongoDB:** sharding a collection and the balancer's chunk moves happen **online**. They cost performance, not downtime, so run them off-peak.
- **The safe general recipe** is expand and contract: add the new structure, write to both, backfill, verify (shadow reads), switch reads, switch writes, remove the old.

### 7.5 Microservices vs monolith

**Choose microservices when:**
- several teams keep blocking each other's releases
- parts of the system need very different scaling
- the boundaries (bounded contexts) are clear and stable
- you need independent deploys, or different technology per part
- you have **mature DevOps**: CI/CD, containers and Kubernetes, tracing, monitoring

**Stay with a (modular) monolith when:**
- the team is small or the product is early
- the domain is still unclear
- a lot needs strong consistency across the system
- you have no platform or operations capacity

Start with a modular monolith and pull services out later with the **strangler fig** pattern.

**Questions that follow**
- **Data:** a database per service. Querying across services: API composition, or CQRS read models fed by events.
- **Distributed transactions:** **saga** (orchestration vs choreography) with compensating actions, plus the **outbox pattern**.
- **Communication:** synchronous (REST, gRPC) vs asynchronous (events). Pros and cons of each.
- **Resilience:** circuit breaker, retries with backoff and jitter, timeouts, bulkheads (Polly, resilience4j).
- **Infrastructure:** API gateway, service discovery, config server, service mesh (Istio).
- **Change and visibility:** API versioning, backward-compatible contracts, distributed tracing (OpenTelemetry), correlation ids.
- **How to split a monolith:** domain-driven design, find the bounded contexts, take out the least-coupled part first.

### 7.6 Choosing a database

| Need | Pick | Examples |
|---|---|---|
| Transactions, joins, strong consistency (payments, orders, inventory) | **Relational** | PostgreSQL, SQL Server, MySQL |
| Flexible schema, data read as a whole (catalogue, CMS, profiles) | **Document** | MongoDB, Cosmos DB |
| Very fast key lookups, caching, sessions, counters, leaderboards | **Key-value** | Redis, DynamoDB |
| Huge write volume, time series, known query patterns, many regions | **Wide-column** | Cassandra, ScyllaDB, HBase |
| Full-text search, autocomplete, log search | **Search** | Elasticsearch, OpenSearch |
| Relationships as the main query (social graph, fraud) | **Graph** | Neo4j |
| Metrics, IoT | **Time-series** | TimescaleDB, InfluxDB |
| Analytics over large data (OLAP) | **Warehouse / lakehouse** | Snowflake, BigQuery, Trino |
| Files, images, video | **Blob storage** | S3, Azure Blob |

**What to ask yourself, out loud, in the interview:**
- **Data:** what shape is it (structured or not, relational or not)? What consistency does it need?
- **Load:** what's the read/write ratio? What queries matter most (point lookups, ranges, joins, search)? What scale (size, queries per second, growth)? What latency (p99)?
- **Team:** what does it already know?
- **Answer:** mixing stores (polyglot persistence) is normal. For example, Postgres for orders, Redis for cache, Elasticsearch for search, S3 for files.

### 7.7 Other HLD concepts you must know
- **Back-of-envelope estimates:** queries per second, storage, bandwidth, number of servers.
- **Replication:** single-leader, multi-leader, leaderless with quorum (`R + W > N`), replication lag, read-your-writes.
- **Caching:**
  - patterns: cache-aside, read-through, write-through, write-back
  - eviction: LRU, LFU, TTL
  - problems: invalidation, **cache stampede** (locking, early refresh), hot keys
  - Redis data structures and persistence; Redis Cluster vs Sentinel
- CDNs, edge caching.
- **Rate limiting:** token bucket, leaky bucket, fixed window, sliding window log or counter. A distributed limiter with Redis.
- **API design:**
  - REST vs GraphQL vs gRPC
  - pagination (cursor vs offset), idempotency, versioning
- **Real-time:** long polling vs WebSockets vs SSE.
- **Unique ids:** UUID, Snowflake, ticket servers.
- **Coordination:** distributed locks (Redis Redlock, ZooKeeper), leader election, heartbeats, gossip.
- **Probabilistic and geo structures:** bloom filters, geohash and quadtrees (for "nearby" features).
- **Large files:** presigned URLs to S3, chunked or resumable uploads.
- **Observability:** logs, metrics, traces, SLIs/SLOs, alerting.
- **Security:** OAuth2/OIDC, JWT, encryption in transit and at rest, secrets management, keeping PII safe.
- **Reliability:** redundancy, failover, multiple availability zones and regions, disaster recovery (RPO and RTO), graceful degradation.

### 7.8 HLD practice problems (most asked)
- **Core:**
  - URL shortener
  - **rate limiter**
  - **notification system**
  - key-value store or distributed cache
  - unique id generator
- **Social and real-time:**
  - chat app (WhatsApp)
  - news feed (Instagram or Twitter)
  - search autocomplete
  - leaderboard
- **Booking, commerce and payments:**
  - **ticket booking** (BookMyShow: concurrency and seat locking)
  - **e-commerce checkout or flash sale**
  - **payment system** (idempotency)
  - ride-hailing (Uber)
  - hotel booking
- **Data and media:**
  - file storage (Dropbox)
  - video streaming (YouTube)
  - web crawler
  - log or metrics pipeline
- **Platform:**
  - job scheduler
  - collaborative editor (Google Docs)
  - an LLM-based chatbot or document processor (new in 2026)

**How to run the round (about 45 minutes):**
1. Requirements, both functional and non-functional.
2. Estimates.
3. API.
4. Data model and database choice.
5. High-level diagram.
6. Deep dive into 2 or 3 parts.
7. Bottlenecks, failure cases and trade-offs.

---

## 8. LLD (low-level design)

**Basics**
- The four OOP pillars, composition over inheritance, interfaces vs abstract classes.
- **SOLID** with a code example for each. DRY, KISS, YAGNI.
- UML class diagrams: association, aggregation, composition.

**Design patterns** (know where you used each one):
- **Creational:** singleton (thread-safe, and why it's often an anti-pattern), factory, abstract factory, builder.
- **Structural:** adapter, decorator, facade, proxy, composite.
- **Behavioural:** **strategy**, **observer**, **state**, command, chain of responsibility, template method, iterator.

**Practice problems**
- **Classic objects:**
  - **parking lot**
  - **elevator**
  - vending machine (state pattern)
  - ATM
  - library management
- **Booking and money:**
  - **BookMyShow** (seat locking and concurrency)
  - **Splitwise**
  - hotel booking
  - food delivery
- **Games:** tic-tac-toe, snake and ladder, chess.
- **Infrastructure:**
  - **LRU cache**
  - rate limiter
  - logger (chain of responsibility)
  - notification service (observer and strategy)
  - pub/sub system
  - in-memory key-value store with TTL
  - task scheduler

**How to run the round:**
1. Clarify scope.
2. List the entities.
3. Draw the relationships and class diagram.
4. Apply patterns.
5. Code the main flows.
6. Handle concurrency (locks, `synchronized`, optimistic locking) and show how the design extends.

---

## 9. DSA (6+ years: mediums, explained clearly, clean code)

**Order to study, by how often it comes up:**
1. Arrays and hashing, **two pointers**, **sliding window**, prefix sums.
2. Stack: monotonic stack, valid parentheses, next greater element.
3. **Binary search**, including binary search on the answer.
4. Linked lists: reverse, cycle detection, merge, reorder.
5. **Trees:** traversals, BFS by level, validate a BST, lowest common ancestor, diameter, serialize.
6. **Heaps:** top K, merge K sorted lists, median of a stream.
7. **Graphs:** BFS and DFS, number of islands, **topological sort**, Dijkstra, **union-find**.
8. Intervals: merge, insert, meeting rooms.
9. Backtracking: subsets, permutations, combination sum, N-Queens.
10. **Dynamic programming:**
    - 1D: climbing stairs, house robber, coin change, longest increasing subsequence
    - 2D: longest common subsequence, edit distance, knapsack, grid paths
11. Greedy, tries, bit manipulation.
12. Data-structure design: LRU and LFU cache, min stack, time-based key-value store.

**Target:** NeetCode 150 or Blind 75, and say the time and space complexity for every solution.

---

## 10. Eight-week plan

| Week | Focus |
|---|---|
| 1 | JavaScript basics to advanced, plus polyfills. DSA: arrays, hashing, two pointers |
| 2 | TypeScript, then React hooks and rendering. DSA: sliding window, stack, binary search |
| 3 | React advanced and React 19, plus 3 machine-coding tasks. DSA: linked lists, trees |
| 4 | Node.js (event loop, streams, scaling). DSA: heaps, graphs |
| 5 | SQL (queries, indexes, transactions) and MongoDB. DSA: DP part 1 |
| 6 | HLD concepts (sections 7.1 to 7.7) |
| 7 | HLD: 8 to 10 practice designs out loud. LLD: 5 problems |
| 8 | Mock interviews, revise weak areas, behavioural stories (STAR) from your own projects |

**Do these first:** the event loop (both JavaScript and Node), closures and promises, React re-rendering, SQL indexes and transactions, partitioning, Kafka vs RabbitMQ, microservices trade-offs and choosing a database, plus 2 or 3 HLD problems you can draw end to end.
