# HLD (System Design): Interview Answers (Concepts)

This file answers sections 7.1 to 7.7 of the prep guide: the concepts that come up in every system design round. Each topic has an explanation, an **"In plain words"** analogy for the hard parts, diagrams where they help, and **tricky questions with answers** at the end. The practice problems (URL shortener, chat, BookMyShow and the rest) are in a separate file.

---

## Contents

**Part A: Transactions and consistency (7.1)**
1. ACID, and how databases actually implement it (WAL, undo and redo)
2. BASE
3. CAP and PACELC
4. Consistency models

**Part B: Load balancers (7.2)**
5. What a load balancer does, L4 vs L7
6. Load-balancing algorithms, including consistent hashing
7. Health checks, connection draining and sticky sessions
8. TLS termination; reverse proxy vs load balancer vs API gateway
9. Load balancer high availability, global load balancing and tools

**Part C: Messaging (7.3)**
10. Messaging basics: queues vs logs, point-to-point vs publish/subscribe
11. Kafka in depth
12. RabbitMQ in depth
13. Kafka vs RabbitMQ vs SQS/SNS vs Azure Service Bus
14. The outbox pattern, the inbox pattern and idempotency keys

**Part D: Partitioning and sharding (7.4)**
15. Partitioning vs sharding vs "data splitting"
16. When to partition, and what to try first
17. Partitioning strategies with worked examples
18. Choosing a shard key
19. Problems sharding brings
20. Moving to a partitioned or sharded design without downtime
21. Tools

**Part E: Microservices (7.5)**
22. Microservices vs monolith
23. Data in microservices: database per service, API composition, CQRS
24. Distributed transactions: saga and outbox
25. Communication: synchronous vs asynchronous
26. Resilience: timeouts, retries, circuit breaker, bulkhead
27. Infrastructure: API gateway, service discovery, config, service mesh, versioning, tracing
28. Splitting a monolith

**Part F: Choosing a database (7.6)**
29. Choosing a database, with an interview walkthrough

**Part G: Other HLD concepts (7.7)**
30. Back-of-envelope estimates
31. Replication
32. Caching
33. CDNs and edge caching
34. Rate limiting
35. API design: REST vs GraphQL vs gRPC, pagination, idempotency, versioning
36. Real-time: polling, long polling, SSE, WebSockets
37. Unique ID generation
38. Coordination: distributed locks, fencing tokens, leader election, heartbeats, gossip
39. Bloom filters, geohash and quadtrees
40. Large files: presigned URLs, chunked and resumable uploads
41. Observability: logs, metrics, traces, SLIs and SLOs
42. Security
43. Reliability: redundancy, failover, multi-region, RPO and RTO

**Wrap-up**
44. 20 mixed tricky questions
45. Quick-revision cheat sheet

---

# PART A: TRANSACTIONS AND CONSISTENCY (7.1)

## 1. ACID, and how databases actually implement it

A **transaction** is a group of reads and writes that the database treats as one unit of work. ACID is the set of four promises a transaction gives you.

### A: Atomicity (all or nothing)
Either every statement in the transaction takes effect, or none does. There is no "half done" state that anyone can see afterwards.

```sql
BEGIN TRANSACTION;
  UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 'A';
  UPDATE Accounts SET Balance = Balance + 100 WHERE Id = 'B';
COMMIT;
```
If the server crashes between the two updates, after restart account A has **not** lost 100. The first update is undone.

> Atomicity is about **failure**, not about concurrency. "Atomic" here does not mean "other transactions can't see me in the middle"; that is Isolation.

### C: Consistency (the rules still hold)
Every transaction moves the database from one valid state to another valid state. "Valid" means all the declared rules hold: primary keys, foreign keys, `UNIQUE`, `CHECK`, `NOT NULL`, triggers. If a statement would break a rule, the transaction fails.

```sql
ALTER TABLE Accounts ADD CONSTRAINT CK_Balance CHECK (Balance >= 0);
-- Now a transfer that would make A negative fails, and atomicity rolls back the whole transfer.
```

Two important points:
- Much of "consistency" is really the **application's** job. The database can only enforce rules you declared. "Total money in the bank stays the same" is an invariant your code has to keep by using transactions correctly.
- The **C in ACID is not the C in CAP.** ACID-C means "constraints hold". CAP-C means "every read sees the latest write" (linearizability). Interviewers love this trap.

### I: Isolation (concurrent transactions don't trip over each other)
When many transactions run at the same time, each should behave as if it were running alone, **as far as the isolation level allows**. Full isolation is called **serializable**: the result is the same as if the transactions had run one after another in some order.

Weaker levels allow some anomalies in exchange for speed:

| Isolation level | Dirty read | Non-repeatable read | Phantom read | Lost update |
|---|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible | Possible |
| Read committed (default in SQL Server, PostgreSQL, Oracle) | No | Possible | Possible | Possible |
| Repeatable read (default in MySQL InnoDB) | No | No | Possible (InnoDB mostly prevents it with gap locks) | Possible in some engines |
| Snapshot (SQL Server) / Repeatable read (PostgreSQL) | No | No | No | Detected: one transaction fails with an update conflict |
| Serializable | No | No | No | No |

Quick definitions (with the classic bank-account example):
- **Dirty read:** T1 changes A's balance to 0 but hasn't committed. T2 reads 0. T1 rolls back. T2 acted on a value that never existed.
- **Non-repeatable read:** T1 reads A = 100. T2 updates A to 50 and commits. T1 reads A again and gets 50. Same row, different answer inside one transaction.
- **Phantom read:** T1 counts orders over 1,000 and gets 5. T2 inserts a new big order and commits. T1 counts again and gets 6. A new row "appeared".
- **Lost update:** T1 and T2 both read stock = 10, both write stock = 9. Two items sold, stock dropped by one.
- **Write skew** (allowed by snapshot isolation): two doctors are on call; the rule is "at least one must stay on call". Each transaction checks "is another doctor on call? yes" and removes itself. Both commit; now nobody is on call. Each transaction changed a *different* row, so snapshot isolation doesn't see a conflict. Only serializable prevents it.

How databases implement isolation:
- **Locking (pessimistic):** readers take shared locks, writers take exclusive locks; under two-phase locking (2PL), locks are held until commit. Correct but readers and writers block each other.
- **MVCC (multi-version concurrency control):** writers create a **new version** of the row instead of overwriting it. Each reader sees a **snapshot**: the versions committed before it started. Readers never block writers and writers never block readers. PostgreSQL, Oracle, MySQL InnoDB and SQL Server with `READ_COMMITTED_SNAPSHOT` or `SNAPSHOT` all use it.
- **SSI (serializable snapshot isolation, PostgreSQL's `SERIALIZABLE`):** MVCC plus tracking of read/write dependencies; aborts a transaction if a dangerous pattern (like write skew) would occur.

### D: Durability (committed means saved)
Once the database says "committed", the change survives a crash, a power cut or a restart. In practice: the change is on disk (flushed with `fsync`) in the **log**, and in many setups also on one or more replicas.

### How it works under the hood: the write-ahead log (WAL)

Writing every changed data page to its exact place on disk at commit would be slow: data pages are scattered around the disk (random I/O), and one transaction may touch dozens of pages. So databases do this instead:

1. Changes are made to pages **in memory** (the buffer pool / page cache). These modified pages are called **dirty pages**.
2. Every change is also described in a **log record**, appended to the end of the **write-ahead log** (sequential I/O, very fast).
3. **The WAL rule:** a log record must reach disk **before** the data page it describes is written to disk. And a transaction counts as committed only when its **commit record is flushed** to the log.
4. Dirty data pages are written to the data files later, in the background (at a **checkpoint**, or when memory is needed).

```
   Client: COMMIT
        |
        v
  +--------------+  append (sequential, fsync)  +-------------------+
  |  Buffer pool | ---------------------------> |  WAL / redo log   |  <- commit is durable here
  | (dirty pages)|                              +-------------------+
  +--------------+
        |  later, in the background (checkpoint)
        v
  +--------------+
  |  Data files  |
  +--------------+
```

**Redo and undo:**
- **Redo information** = "what the new value is". Used to **replay** committed changes that hadn't reached the data files yet when the crash happened. This gives **durability**.
- **Undo information** = "what the old value was". Used to **roll back** changes made by transactions that never committed (or were rolled back explicitly). This gives **atomicity**. In InnoDB and Oracle, the undo log also gives readers the **old row versions** they need for MVCC.

**Crash recovery** (the classic ARIES algorithm, used in spirit by SQL Server, DB2, InnoDB):
1. **Analysis:** read the log from the last checkpoint; work out which transactions were in flight and which pages were dirty.
2. **Redo:** replay the log forward so every logged change (committed or not) is back on the pages. The database is now exactly as it was at the moment of the crash.
3. **Undo:** walk backwards and reverse every change made by transactions that never committed.

**How the big engines do it:**
| Engine | Log | Old row versions (for MVCC and rollback) |
|---|---|---|
| SQL Server | One transaction log (`.ldf`) with both redo and undo info | Version store in `tempdb` when snapshot isolation is on |
| MySQL InnoDB | Redo log + separate undo log | Undo log |
| PostgreSQL | WAL (redo only) | Old versions stay in the table itself (dead tuples), cleaned by `VACUUM`; no undo log needed because an uncommitted version is simply ignored |
| Oracle | Redo log + undo tablespace | Undo tablespace |

**Speed tricks:**
- **Group commit:** many transactions committing at the same moment share one `fsync`.
- **Async commit** (PostgreSQL `synchronous_commit = off`, SQL Server delayed durability): report "committed" before the log flush. Much faster, but a crash can lose the last few milliseconds of commits. That's a deliberate trade of durability for speed.

### In plain words
Think of a **bank teller with a notebook**.
- Before touching any cash drawer, the teller writes in the notebook: "Move 100 from drawer A to drawer B, transaction 42". That's the **write-ahead log**.
- When the customer gets the receipt, the line "transaction 42 done" is already in the notebook. That's **commit**.
- Actually moving cash between drawers can happen a bit later, when the teller has a quiet moment. That's the **checkpoint**.
- If the lights go out, the teller reads the notebook when they come back: anything marked "done" but not yet moved gets moved (**redo**); anything started but never marked "done" gets put back (**undo**).
- Writing a line at the end of a notebook is quick (sequential). Walking to five different drawers is slow (random I/O). That's why the log comes first.

### Tricky questions

**Q1. Is the C in ACID the same as the C in CAP?**
No. ACID consistency means the database's rules (constraints, invariants) hold after every transaction. CAP consistency means linearizability: every read sees the most recent committed write, as if there were only one copy of the data. A single-node database can be ACID while the CAP question doesn't even arise.

**Q2. The client got "commit OK", then the server lost power before the data page was written. Is the data lost?**
No. The commit record and the redo information were already flushed to the log before "OK" was sent. On restart, recovery replays the log (redo) and the change is applied to the data page. Exception: if the database was configured for asynchronous or delayed durability, the last few commits can be lost.

**Q3. The server crashed in the middle of a transaction that had already changed some pages, and some of those dirty pages had even been written to disk. What happens?**
On recovery, the database sees in the log that the transaction never committed and uses the undo information to reverse every change it made, including the ones already on disk. Atomicity holds.

**Q4. Why is writing to a log and then the data file faster than writing the data file directly? It's twice the writes.**
Because the log write is **sequential** (append to the end of one file), and the data file writes are **random** and can be **batched and deferred**. Many changes to the same hot page become one page write at checkpoint time. Sequential appends with one `fsync` per group of commits beat many random page writes by a large factor.

**Q5. Why is a bank transfer ACID, but a "like" counter can be eventually consistent?**
A transfer has an invariant (money is neither created nor destroyed) and a correctness cost if it breaks: real money, regulators, angry customers. So you pay the price of transactions and strong consistency. A like counter has no invariant anyone depends on, and being off by a few for a few seconds hurts nobody. Making it eventually consistent lets you shard it, cache it, and count asynchronously, which is far cheaper at scale.

**Q6. Can a NoSQL database be ACID?**
Yes, many are now, within limits. MongoDB is ACID for a single document always, and for multi-document transactions since 4.0 (replica sets) and 4.2 (sharded clusters). DynamoDB has `TransactWriteItems` (up to 100 items). Cosmos DB has transactions within one logical partition. Distributed SQL databases (Spanner, CockroachDB, YugabyteDB) give full ACID across nodes. The cost is usually latency and throughput.

**Q7. With asynchronous replication, is a committed transaction durable?**
It's durable on the primary's disk. But if the primary dies permanently and a replica that hadn't received the last changes is promoted, those commits are lost. That's why critical systems use **synchronous** or **semi-synchronous** replication (commit waits until at least one replica has the log), at the cost of latency.

**Q8. What's the difference between `READ COMMITTED` with locking and `READ_COMMITTED_SNAPSHOT` in SQL Server?**
With locking, a reader waits for a writer's exclusive lock to be released. With RCSI, the reader gets the last committed version of the row from the version store and doesn't wait. Same isolation level, much less blocking, at the cost of `tempdb` space for versions.

**Q9. Why doesn't snapshot isolation prevent write skew?**
Snapshot isolation only checks whether two transactions wrote the **same row**. In write skew, each transaction reads a shared set of rows and writes a **different** row, so no write-write conflict is seen. Fixes: use `SERIALIZABLE`, lock the rows you read (`SELECT ... FOR UPDATE` / `UPDLOCK`), or turn the rule into a constraint on a single row.

---

## 2. BASE

**BASE** is the model most NoSQL and large distributed systems follow when they give up strict ACID across nodes:
- **Basically Available:** the system answers every request, even during failures, though the answer might be stale or partial.
- **Soft state:** the state may change over time even without new input, because replicas are still catching up with each other.
- **Eventually consistent:** if writes stop, all replicas will eventually agree on the same value.

| | ACID | BASE |
|---|---|---|
| Priority | Correctness | Availability and scale |
| Consistency | Strong, immediate | Eventual |
| Typical store | Relational database, single node or synchronously replicated | Cassandra, DynamoDB, DNS, caches, search indexes |
| Typical data | Money, orders, inventory | Feeds, likes, view counts, product catalogue, analytics |

The two aren't enemies. Real systems mix them: the **order** is written with ACID in PostgreSQL; the **search index**, **recommendation feed** and **analytics** are updated from events and are eventually consistent.

### In plain words
**DNS** is the classic BASE system. When you change your website's IP address, some people still reach the old server for a while, because DNS servers around the world cache the old answer. Nobody is blocked (basically available), different servers give different answers for a while (soft state), and in the end everyone sees the new address (eventually consistent).

### Tricky questions

**Q1. "Eventually" can mean forever. How do you bound it?**
Measure and alert on **replication lag** (seconds behind, or offset lag in Kafka). Some systems offer **bounded staleness** (Cosmos DB lets you set "at most K versions or T seconds behind"). And you design read paths that need fresh data (like "show me the order I just placed") to read from the primary.

**Q2. In an eventually consistent system, two replicas accept different writes to the same key. Who wins?**
You need a **conflict resolution** rule:
- **Last-write-wins (LWW)** by timestamp: simple, used by Cassandra, but silently drops one write, and clock skew can make the "older" write win.
- **Version vectors / vector clocks:** detect that the writes were concurrent and keep both "siblings" for the application to merge (Riak, Amazon's original Dynamo shopping cart).
- **CRDTs** (conflict-free replicated data types): data types that merge automatically and correctly, such as a counter where each node keeps its own count and the total is the sum, or a set where adds and removes are tracked separately. Used by Redis Enterprise active-active, collaborative editors and Riak.

**Q3. Is a read replica of PostgreSQL BASE?**
Reads from an asynchronous replica are eventually consistent, yes (you can read stale data). But the system as a whole is still ACID on the primary. That's a very common hybrid: strong writes, possibly stale reads that you route carefully.

---

## 3. CAP and PACELC

### CAP
In a distributed system that stores data on more than one node, you'd like three things:
- **C, Consistency (linearizability):** every read returns the latest write, as if there were one copy.
- **A, Availability:** every request to a working node gets a (non-error) response.
- **P, Partition tolerance:** the system keeps working even if the network between nodes drops messages.

**The theorem:** when a network partition happens, you must choose between C and A. You cannot have both **during the partition**.

Since networks *do* fail, P is not optional for a distributed system. So the real choice is **CP or AP**, and it only matters while the partition lasts. "CA" only describes a single-node system (or one that simply goes down when the network splits).

### A partition scenario, walked through
Two data centres, US and EU, each with a copy of account balances. A user's balance is 100.

```
     US node                EU node
   balance=100   <---X--->  balance=100
                (link down)
```

1. The link between the data centres breaks.
2. A request in the US withdraws 80. The US node sets the balance to 20.
3. A moment later a request arrives in the EU: "what is the balance?" or worse, "withdraw 80".

The EU node can't reach the US node to find out what happened. It has two options:

- **Choose C (CP):** refuse to answer, or answer with an error/timeout, until it can talk to the US node again (or only the side with the majority of nodes keeps serving). Nobody ever sees a wrong balance, and no double withdrawal happens. But EU users get errors: **not available**.
- **Choose A (AP):** answer anyway with its local value: balance 100, and maybe even allow another withdrawal of 80. Users always get an answer: **available**. But the answer is stale, and the account can go to -60. When the link comes back, the system must **reconcile** the conflicting histories.

For a bank balance you choose CP. For a shopping cart, a like count or a social feed, you choose AP and fix conflicts later (Amazon famously chose AP for its cart: better to have a duplicate item in the cart than to refuse "add to cart").

### Which systems are which (by default; many are tunable)
| CP (refuse rather than be wrong) | AP (answer, possibly stale) |
|---|---|
| ZooKeeper, etcd, Consul (consensus-based) | Cassandra, ScyllaDB |
| HBase | DynamoDB (default eventually consistent reads) |
| MongoDB with majority write and read concern | CouchDB, Riak |
| Google Spanner, CockroachDB | DNS, most caches |
| A relational primary with synchronous replication | Multi-leader replication setups |

Many systems are **tunable**: Cassandra with `QUORUM` reads and writes behaves much more like CP; DynamoDB has "strongly consistent reads"; Cosmos DB offers five consistency levels.

### PACELC
CAP only talks about the partition case. **PACELC** (pronounced "pass-elk") adds the normal case:

> **If** there is a **P**artition, choose **A** or **C**; **E**lse (normal operation), choose **L**atency or **C**onsistency.

Even with a perfect network, keeping replicas strongly consistent means waiting for them (a synchronous round trip, maybe across regions) on every write. So you trade latency for consistency all the time, not just during failures.

| System | Partition: A or C | Else: L or C |
|---|---|---|
| Cassandra, DynamoDB (defaults) | PA | EL (fast, eventually consistent) |
| Spanner, CockroachDB, HBase | PC | EC (consistent, pays latency) |
| MongoDB (default, writes to primary) | usually described as PA, or PC with majority concerns | EC (reads from primary are consistent) |
| PNUTS (Yahoo) | PC | EL |

### In plain words
Two branches of the same **restaurant** share one stock of today's special: 10 portions. They phone each other each time they sell one. One day the phone line goes down.
- **CP:** each branch stops selling the special until the phone works again. They will never sell 11 portions, but customers are told "sorry, not available".
- **AP:** both branches keep selling, each guessing from its last known count. Customers are happy, but together they might sell 13 portions, and someone has to sort out the 3 extra orders later.
- **PACELC "else" part:** even when the phone works, calling the other branch before every sale makes each sale slower. Do you call every time (consistency) or just sell and tell them later (latency)?

### Tricky questions

**Q1. "We use a single PostgreSQL server, so we are CA." Is that right?**
Loosely yes: with one node there are no partitions between replicas, so you get consistency and (while the node is up) availability. But you're not partition-*tolerant*: if the network between your app and the database breaks, or the node dies, you're simply down. CAP is really about replicated data. Saying "CA" in an interview usually earns a follow-up; the better answer is "a single node sidesteps CAP but has no fault tolerance".

**Q2. Does CAP availability mean 99.99% uptime?**
No. CAP's "availability" is a strict, theoretical property: **every** request to a non-failed node gets a non-error response. A CP system can still have 99.99% uptime in practice, because partitions are rare. Uptime SLAs and CAP availability are different things.

**Q3. Is MongoDB CP or AP?**
It depends on configuration. With a single primary per replica set, `w: "majority"` writes and `readConcern: "majority"` or `"linearizable"` reads, it behaves as CP: during a partition, the side without a majority can't elect a primary and stops taking writes. If you read from secondaries with `readPreference: secondary` and weaker concerns, you get stale reads, which is AP-like behaviour.

**Q4. Is CAP still relevant if partitions are rare?**
Yes for two reasons: partitions happen more than people think (GC pauses, a switch failure, a cloud zone losing connectivity all look like partitions to the other nodes), and PACELC shows the consistency/latency trade-off applies **all the time**, not just during partitions. In practice the latency cost of strong consistency is the bigger day-to-day concern.

**Q5. Design question: you're building a global leaderboard. CP or AP?**
AP. Showing a score that's a few seconds old is fine; showing an error page is not. Use per-region counters and merge them (or Redis sorted sets fed by events), and accept eventual consistency.

**Q6. Design question: a seat-booking system. CP or AP?**
CP for the booking itself: two people must never get the same seat. The seat map you *display* can be AP and slightly stale; the final "book seat 12A" must go through a strongly consistent check (a unique constraint, a conditional write, or a lock).

---

## 4. Consistency models

A **consistency model** describes what a reader is allowed to see after writes, especially when there are replicas. From strongest to weakest:

### Strong consistency (linearizability)
Once a write completes, **every** later read, from any client on any node, sees it (or something newer). The system behaves as if there were a single copy and operations happened one at a time, in real-time order.
- **Example:** after you change your password, any login anywhere must use the new one.
- **Cost:** coordination (consensus, synchronous replication), so higher latency and less availability during partitions.
- **Systems:** etcd, ZooKeeper (for writes), Spanner, a single relational primary.

### Sequential consistency
All clients see all operations in the **same order**, and each client's own operations appear in the order it issued them. But that order doesn't have to match real time. Slightly weaker than linearizable.

### Causal consistency
If operation B **depends on** operation A (B happened "because of" A), everyone sees A before B. Operations that are not related can be seen in different orders by different people.
- **Example:** Alice posts "I lost my job". Then she posts "Just kidding, got promoted!". Bob comments "Congrats!" on the second. Nobody should ever see Bob's "Congrats!" before the post it replies to. But two unrelated posts by different people can show up in different orders for different readers.
- **Systems:** MongoDB causal sessions, some geo-replicated stores (COPS).

### Read-your-writes (read-after-write)
A user always sees their **own** writes immediately. Other users may see them later.
- **Example:** you update your profile picture and refresh. You must see the new one. Your friends seeing it 2 seconds later is fine.
- **How to implement:** read the user's own data from the primary for a short time after they write; or remember the log position (LSN) of their last write and only read from a replica that has caught up to it; or stick the user to one replica.

### Monotonic reads
Once you've seen a value, you never see an **older** one afterwards. Without this, refreshing a page could make a comment appear, then disappear, then appear again, because each refresh hits a different replica with different lag.
- **How to implement:** route each user to the same replica (hash of user id).

### Consistent prefix
If writes happen in a certain order, readers see them in that order (no answer before the question). Breaks easily with partitioned data where different partitions replicate at different speeds.

### Bounded staleness
Reads may be stale, but by at most K versions or T seconds. Cosmos DB offers this explicitly.

### Eventual consistency
If no new writes happen, all replicas **eventually** return the same value. No promise about **when**, and no ordering promises in between.
- **Example:** view counts, like counts, DNS, search indexes, caches.

```
Strongest  Linearizable
    |      Sequential
    |      Causal
    |      Session guarantees: read-your-writes, monotonic reads, consistent prefix
    |      Bounded staleness
Weakest    Eventual
```

### In plain words
Think of a **post office notice board** copied to several branches.
- **Linearizable:** there's really only one board; everyone looks at the same one.
- **Read-your-writes:** you pin a notice; when you look again at *your* branch, it's there. Other branches might get the copy tomorrow.
- **Monotonic reads:** once you've seen the notice, walking to another branch won't show you an older board without it.
- **Causal:** a reply to a notice is never pinned anywhere before the notice it replies to.
- **Eventual:** every branch gets every notice in the end, but no promises about when or in what order.

### Tricky questions

**Q1. A user updates their profile, refreshes and sees the old data. What happened and how do you fix it?**
The write went to the primary and the refresh read from a lagging replica: a **read-your-writes** violation. Fixes: read from the primary for that user for a short window after a write (say 10 to 60 seconds, tracked in a cookie or session); or pass the write's LSN/timestamp and read only from a replica that has applied it; or update the client's UI optimistically and don't refetch immediately.

**Q2. Comments appear and disappear when the user refreshes. Why?**
Each refresh is load-balanced to a different replica with a different lag, so the user sees newer, then older data: a **monotonic reads** violation. Fix: pin the user to one replica (hash the user id), or use session tokens that carry the last seen version (Cosmos DB "session" consistency does exactly this).

**Q3. What consistency do you need for: (a) a bank balance, (b) a social feed, (c) the user's own shopping cart, (d) a view counter?**
(a) Strong. (b) Eventual, ideally causal so replies don't appear before posts. (c) Read-your-writes at least. (d) Eventual.

**Q4. Is "eventually consistent" a bug?**
No, it's a design choice. It's a bug only when the business needs a stronger guarantee for that data and the design doesn't provide it. The interview skill is to choose the weakest model that is still correct for each piece of data, because weaker is cheaper and faster.

**Q5. How does a quorum (R + W > N) relate to these models?**
With N replicas, a write waits for W acknowledgements and a read asks R replicas. If R + W > N, every read set overlaps every write set, so a read sees at least one replica with the latest write. That gives up-to-date reads in the normal case, but it is **not** full linearizability by itself (concurrent writes, sloppy quorums and failed writes can still cause anomalies). See section 31.

---
