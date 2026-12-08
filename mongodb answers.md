# MongoDB: Interview Answers (Basic to Advanced)

Each topic has an explanation, an **"In plain words"** version for the harder ideas, examples in `mongosh` syntax (Node code where it matters), and **tricky questions with answers** at the end. Versions assume MongoDB 6.0 to 8.0 unless stated otherwise.

---

## Contents

**Data modelling**
1. The document model: BSON, `_id`, the 16 MB limit
2. Embed vs reference
3. Schema design patterns: bucket, computed, subset, extended reference, polymorphic, outlier (plus attribute and approximation)
4. Full schema designs: e-commerce store, blog with comments, chat app

**Querying and performance**
5. Indexes: every kind and when to use it
6. The ESR rule and reading `explain()`
7. The aggregation pipeline

**Running it for real**
8. Replica sets: primary, secondaries, elections, oplog, read preference
9. Write concern and read concern
10. Transactions
11. Sharding
12. Change streams
13. Mongoose: schemas, middleware, `populate`, `lean()`
14. MongoDB vs SQL: when to pick each

**Revision**
15. Mixed bag of tricky questions
16. Quick-revision cheat sheet

---

# DATA MODELLING

## 1. The document model: BSON, `_id`, the 16 MB limit

### What a document is
MongoDB stores **documents**: JSON-like objects with fields, nested objects and arrays. Documents live in **collections** (the rough equivalent of tables), and collections live in **databases**.

```js
{
  _id: ObjectId("665f1c2e8a1b2c3d4e5f6a7b"),
  name: "Asha Rao",
  email: "asha@example.com",
  address: { city: "Pune", pin: "411001" },     // embedded document
  tags: ["premium", "early-adopter"],             // array
  createdAt: ISODate("2026-01-15T10:00:00Z")
}
```

A collection has **no fixed schema** by default: two documents in the same collection can have different fields. You can still enforce one with **schema validation** (`$jsonSchema`), shown below.

### BSON
On disk and over the wire, documents are stored as **BSON** (Binary JSON). It is not text JSON. Why it exists:

| | JSON | BSON |
|---|---|---|
| Format | Text | Binary |
| Types | string, number, boolean, null, object, array | All of those **plus** `ObjectId`, `Date`, `Int32`, `Int64` (Long), `Double`, `Decimal128`, `BinData`, `Timestamp`, `Regex`, `MinKey`/`MaxKey` |
| Speed to scan | Must parse the whole thing | Each element is prefixed with its type and length, so the engine can **skip** fields it doesn't need |
| Size | Sometimes smaller | Sometimes bigger (lengths and type bytes), but faster to traverse |

Types that matter in interviews:
- **`Decimal128`** for money. A `Double` gives `0.1 + 0.2 = 0.30000000000000004`.
- **`Date`** is a 64-bit count of milliseconds since the Unix epoch, always UTC. Store dates as `Date`, never as strings, or range queries and sorting go wrong.
- **`Int32` vs `Double`:** the shell writes `5` as a Double. Use `NumberInt(5)` or `NumberLong(5)` when the type matters.

### `_id` and ObjectId
- Every document must have an `_id`, unique within the collection. There is always a unique index on it, and you can't drop that index.
- If you don't supply one, the driver generates an **ObjectId**: 12 bytes made of
  - a 4-byte **timestamp** (seconds),
  - a 5-byte random value (unique per machine and process),
  - a 3-byte incrementing counter.
- Because the timestamp comes first, ObjectIds are **roughly increasing** in time. You can read the creation time: `ObjectId("...").getTimestamp()`.
- `_id` can be any type except an array: a string, a number, or a compound document like `{ userId: 1, day: "2026-01-01" }`.

### The 16 MB document limit
- A single document can be at most **16 MB** of BSON. Nesting is limited to **100 levels**.
- The limit exists to stop one document from eating RAM and network bandwidth, and to push you away from unbounded arrays.
- If you need to store bigger files, use **GridFS**, which splits a file into 255 KB chunks stored in `fs.chunks`, with the metadata in `fs.files`. In practice most teams store files in S3 or Azure Blob and keep only the URL in MongoDB.
- In real life you hit performance problems **long before** 16 MB. A 2 MB document that you rewrite on every update is already a problem: the whole document is loaded into cache and written to the journal.

### Schema validation
```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["email", "createdAt"],
      properties: {
        email:     { bsonType: "string", pattern: "^.+@.+$" },
        age:       { bsonType: "int", minimum: 0 },
        createdAt: { bsonType: "date" }
      }
    }
  },
  validationLevel: "strict",   // or "moderate": only validates inserts and docs that were already valid
  validationAction: "error"    // or "warn": logs instead of rejecting
});
```

### In plain words
A SQL row is a line in a spreadsheet: every row has the same columns. A MongoDB document is a **folder for one thing**. A customer's folder can hold their address card and a list of their tags inside it, so you get everything in one trip. BSON is how that folder is packed: in a binary format with labels on every item, so the database can find one item without unpacking the whole folder.

### Tricky questions

**Q1. Why can't I just store money as a normal number?**
The shell and JavaScript store numbers as 64-bit floating point (`Double`), which can't represent most decimal fractions exactly. Use `Decimal128` (`NumberDecimal("19.99")`), or store integer minor units (paise or cents) as `Int64`.

**Q2. Are ObjectIds strictly increasing?**
No. They are only **roughly** ordered by second. Two ObjectIds made in the same second on different machines can come out in any order, and clocks drift between machines. Don't use them as a precise sequence. They are good enough to sort "newest first" on a feed.

**Q3. Does field order matter?**
- **For exact match on an embedded document, yes:** `{ address: { city: "Pune", pin: "411001" } }` doesn't match a stored `{ pin: "411001", city: "Pune" }`. Use dot notation instead: `{ "address.city": "Pune", "address.pin": "411001" }`.
- **For the top-level fields of a query filter, no.**

**Q4. What happens if an insert goes over 16 MB?**
The write fails with `BSONObjectTooLarge` (error code 10334, "object to insert too large"). The same applies to an update whose result would exceed 16 MB, typically from `$push` to an unbounded array.

**Q5. "MongoDB is schemaless", true or false?**
It is **schema-flexible**, not schemaless. The database doesn't force a schema, but your application always has one. Good teams enforce it with `$jsonSchema` validation, Mongoose schemas, or zod in the application. "Schemaless" in production usually means "the schema lives in many places and nobody wrote it down".

**Q6. Can `_id` be changed after insert?**
No. `_id` is immutable. To "change" it, insert a copy with the new `_id` and delete the old document.

---

## 2. Embed vs reference

This is the **most important modelling decision** in MongoDB, and the question interviewers return to again and again.

### The two options
**Embed:** put the related data inside the parent document.
```js
// users: the addresses are embedded
{
  _id: 1,
  name: "Asha",
  addresses: [
    { type: "home", city: "Pune" },
    { type: "work", city: "Mumbai" }
  ]
}
```

**Reference:** store the related data in its own collection and keep the `_id` (like a foreign key).
```js
// authors
{ _id: 10, name: "Asha" }

// books: each one points at its author
{ _id: 501, title: "Mongo Basics", authorId: 10 }
{ _id: 502, title: "Mongo Advanced", authorId: 10 }
```

### The guiding rule
**"Data that is accessed together should be stored together."** You design the schema around **how the application reads and writes**, not around the entities, which is the opposite of SQL normalisation.

### Decision table

| Question | Points to **embed** | Points to **reference** |
|---|---|---|
| How many children per parent? | **One-to-few** (addresses, phone numbers: under ~100) | **One-to-many** (hundreds to thousands) or **one-to-squillions** (log lines, events) |
| Does the list grow without bound? | No, it stays small | **Yes**, so referencing is required (16 MB limit, and big docs are slow) |
| Are they read together? | Almost always read with the parent | Often read on their own |
| Do the children have a life of their own? | No: they only make sense inside the parent | Yes: they're queried, listed and updated independently |
| Is the child shared by many parents? | No | **Yes** (many-to-many: students and courses) |
| How often does the child change? | Rarely, or always together with the parent | Often, and on its own |
| Need atomic updates of parent and child? | **Yes**: a single-document update is always atomic | Needs a multi-document transaction, or accepting brief inconsistency |

### The three relationship sizes (classic way to explain it)
1. **One-to-few:** embed the children. A user with 3 addresses.
2. **One-to-many:** keep an **array of child ids in the parent**, or a **parent id in each child**. A product with 200 parts.
3. **One-to-squillions:** always put the **parent id in the child**. A server with millions of log messages. An array of ids would grow without bound.

```js
// one-to-many, ids in the parent (OK if bounded, e.g. < a few thousand)
{ _id: "prod-1", name: "Bike", partIds: ["part-1", "part-2", "part-3"] }

// one-to-squillions, parent id in each child
{ _id: ObjectId(), host: "web-01", msg: "disk 91%", ts: ISODate("...") }
db.logs.createIndex({ host: 1, ts: -1 })
```

### Hybrid: embed a little, reference the rest
Often the best answer is both. Keep the full data in its own collection and **copy (denormalise) a few fields** that you show often, as in the extended reference and subset patterns in section 3.

```js
// orders: the customer has its own collection, but the order keeps a snapshot
{
  _id: "ord-9",
  customer: { _id: 1, name: "Asha", city: "Pune" },  // copied fields
  items: [ { sku: "A1", name: "Mouse", qty: 2, price: NumberDecimal("499.00") } ]
}
```
The copy is a **deliberate trade-off**: reads are faster, but if the customer changes their name, you either update the copies too or accept that old orders show the old name. For orders, that is the correct behaviour anyway: an invoice should show the address it was shipped to.

### How to join referenced data
- In the application: two queries (`find` the parent, then `find({ _id: { $in: ids } })`).
- In the database: `$lookup` in an aggregation (section 7).
- In Mongoose: `populate()` (section 13), which runs the second query for you.

### In plain words
Think of a **house and its rooms**. The rooms only exist as part of the house, there are a few of them, and you always see them when you visit, so you **embed** them: the house document holds its rooms. Now think of a **city and its residents**. There are millions of them, they move between cities, and you often look up one resident on their own, so you **reference**: each resident card says which city they live in. If you tried to staple every resident's card into the city's folder, the folder would burst (the 16 MB limit) and would take forever to carry around.

### Tricky questions

**Q1. A blog post has comments. Embed or reference?**
It depends on the numbers, and the interviewer wants to hear you ask.
- **A personal blog** with 5–20 comments per post: embedding is fine.
- **A popular site** where a post can get 50,000 comments: put comments in their own collection with `postId`, and embed only the **latest 3–5** in the post for the first page view (the subset pattern).

**Q2. Is embedding always faster?**
It is faster to **read** together, but it can be slower to **write** and to read the parent alone. A big document means:
- every read of the parent pulls the whole array into memory;
- updates to the array rewrite a big document;
- array indexes get large, because there is one entry per element.
If you often need the parent without its children, embedding hurts.

**Q3. How do you model many-to-many, such as students and courses?**
- Store an array of references on the side that has **fewer** links: a student holds `courseIds` (a few dozen at most), and a course does not hold its 10,000 `studentIds`.
- Or use a link collection, `enrollments: { studentId, courseId, enrolledOn, grade }`, when the relationship has its own data. That is the same as a SQL junction table.

**Q4. You embedded addresses and now need "all users in Pune". Is that a problem?**
No. You can query and index embedded fields with dot notation: `db.users.createIndex({ "addresses.city": 1 })`, which is a multikey index, then `db.users.find({ "addresses.city": "Pune" })`. Embedding doesn't stop you querying the children; it stops you treating them as standalone rows cheaply.

**Q5. Why is a single-document update atomic but a two-document one isn't?**
MongoDB guarantees atomicity at the **document** level: an update to one document, including all its embedded arrays and sub-documents, either fully happens or doesn't. Changes across documents are independent writes unless you wrap them in a **transaction**. This is one of the strongest arguments for embedding: if two things must change together, putting them in one document gives you atomicity for free.

**Q6. What's the problem with an array of ids that keeps growing?**
- The document keeps growing towards 16 MB.
- Each `$push` rewrites a bigger document.
- A multikey index on the array has one entry per element.
- Reading the parent drags the whole list along.

Fix it by flipping the reference (child holds the parent id), or by **bucketing** (section 3).

---
