# SQL: Interview Answers (Basic to Advanced)

Each topic has an explanation, examples on small sample tables (with the data and the result), a plain-words version for the hard ideas, and **tricky questions with answers** at the end. The syntax is **SQL Server (T-SQL)**. Where PostgreSQL or MySQL behave differently, a note says so.

---

## Contents

**Basics**
1. Joins (all types, anti-joins, the traps)
2. WHERE vs HAVING, GROUP BY, and the order a query runs in
3. UNION vs UNION ALL (plus INTERSECT and EXCEPT)
4. Subquery vs CTE vs temp table (and table variables, recursive CTEs)
5. DELETE vs TRUNCATE vs DROP
6. Keys: primary, foreign, unique, composite, surrogate vs natural
7. Normalization (1NF, 2NF, 3NF, BCNF) and when to denormalize

**Query writing**
8. Window functions: ROW_NUMBER, RANK, DENSE_RANK, LAG/LEAD, SUM() OVER, frames
9. The classic query problems (Nth highest, top N per group, duplicates, manager, running totals, gaps and islands, pivot, median and more)

**Indexes and performance**
10. How B-tree indexes work, selectivity
11. Clustered vs non-clustered indexes (and heaps)
12. Composite indexes and the leftmost-prefix rule
13. Covering indexes, INCLUDE, key lookups, filtered indexes
14. When an index isn't used: SARGability (bad → good rewrites)
15. What too many indexes cost
16. Execution plans, statistics, parameter sniffing
17. "A query is slow, walk me through it": the runbook
18. OFFSET vs keyset pagination, N+1 queries, connection pooling

**Transactions and concurrency**
19. ACID and transactions in practice
20. Isolation levels and the anomalies (with timelines)
21. Locks, blocking and deadlocks
22. Optimistic vs pessimistic concurrency (RowVersion), MVCC and snapshot isolation
23. Stored procedures vs functions vs views, triggers and their downsides

**Revision**
24. Mixed bag of tricky questions
25. Quick-revision cheat sheet

---

## The sample tables used throughout

Most examples use these two tables. Run this once and every query below works as shown.

```sql
CREATE TABLE Departments (
  DeptId   INT PRIMARY KEY,
  DeptName VARCHAR(50) NOT NULL
);
INSERT INTO Departments VALUES
(10,'Engineering'),(20,'Sales'),(30,'HR'),(40,'Legal');

CREATE TABLE Employees (
  EmpId     INT PRIMARY KEY,
  Name      VARCHAR(50) NOT NULL,
  DeptId    INT NULL REFERENCES Departments(DeptId),
  ManagerId INT NULL REFERENCES Employees(EmpId),
  Salary    INT NOT NULL,
  HireDate  DATE NOT NULL
);
INSERT INTO Employees VALUES
(1,'Asha', 10, NULL, 150000,'2018-01-10'),
(2,'Ben',  10, 1,     90000,'2019-03-01'),
(3,'Chen', 10, 1,     90000,'2020-07-15'),
(4,'Dia',  10, 2,     70000,'2022-02-01'),
(5,'Eli',  20, 1,    120000,'2019-11-20'),
(6,'Fay',  20, 5,    125000,'2021-05-05'),
(7,'Gus',  20, 5,     80000,'2023-01-09'),
(8,'Hana', 30, 1,     60000,'2021-09-30'),
(9,'Ivan', NULL, 1,   50000,'2024-04-01');
```

**Departments**

| DeptId | DeptName |
|---|---|
| 10 | Engineering |
| 20 | Sales |
| 30 | HR |
| 40 | Legal |

**Employees**

| EmpId | Name | DeptId | ManagerId | Salary |
|---|---|---|---|---|
| 1 | Asha | 10 | NULL | 150000 |
| 2 | Ben | 10 | 1 | 90000 |
| 3 | Chen | 10 | 1 | 90000 |
| 4 | Dia | 10 | 2 | 70000 |
| 5 | Eli | 20 | 1 | 120000 |
| 6 | Fay | 20 | 5 | 125000 |
| 7 | Gus | 20 | 5 | 80000 |
| 8 | Hana | 30 | 1 | 60000 |
| 9 | Ivan | NULL | 1 | 50000 |

Things worth noticing, because the examples rely on them:
- **Ben and Chen tie** at 90000 (this shows the differences between ROW_NUMBER, RANK and DENSE_RANK).
- **Ivan has no department** (shows LEFT vs INNER joins and the `NOT IN` + NULL trap).
- **Legal has no employees** (shows "departments with no employees").
- **Fay (125000) earns more than her manager Eli (120000)**.

---

# BASICS

## 1. Joins

### What a join does
A join combines rows from two tables where a condition (the `ON` clause) is true. Think of it as: "for every row on the left, find the matching rows on the right."

| Join | Returns |
|---|---|
| `INNER JOIN` | Only rows that match on both sides |
| `LEFT [OUTER] JOIN` | All rows from the left, plus matches from the right; NULLs where nothing matches |
| `RIGHT [OUTER] JOIN` | All rows from the right, plus matches from the left (same as a LEFT JOIN with the tables swapped) |
| `FULL [OUTER] JOIN` | All rows from both; NULLs on whichever side has no match |
| `CROSS JOIN` | Every left row paired with every right row (Cartesian product: m × n rows) |
| Self join | A table joined to itself, with two aliases (employee ↔ manager) |
| Semi-join (`EXISTS` / `IN`) | Left rows that **have** a match; each left row once, no columns from the right |
| Anti-join (`NOT EXISTS`, `LEFT JOIN ... IS NULL`) | Left rows that have **no** match |

**In plain words:** imagine two guest lists. INNER JOIN = people on both lists. LEFT JOIN = everyone on my list, and if they're also on yours, their details from yours too. FULL JOIN = everyone on either list. CROSS JOIN = every possible pair of one person from each list.

### Examples

**INNER JOIN** (Ivan has no department, Legal has no employees, so both disappear): 8 rows.
```sql
SELECT e.Name, d.DeptName
FROM Employees e
JOIN Departments d ON d.DeptId = e.DeptId;
```
| Name | DeptName |
|---|---|
| Asha | Engineering |
| Ben | Engineering |
| Chen | Engineering |
| Dia | Engineering |
| Eli | Sales |
| Fay | Sales |
| Gus | Sales |
| Hana | HR |

**LEFT JOIN from Departments**: 9 rows. Legal is kept, with NULL for the employee.
```sql
SELECT d.DeptName, e.Name
FROM Departments d
LEFT JOIN Employees e ON e.DeptId = d.DeptId;
```
The result is the 8 rows above plus `Legal | NULL`.

**LEFT JOIN from Employees**: 9 rows. Ivan is kept with `DeptName = NULL`.

**FULL JOIN**: 10 rows. The 8 matches, plus `Ivan | NULL` and `NULL | Legal`.

**CROSS JOIN**: 9 × 4 = 36 rows. It's useful for generating combinations (every store × every day, for example, to then LEFT JOIN actual sales and find the days with zero sales).

**Self join**: each employee with their manager's name.
```sql
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employees e
LEFT JOIN Employees m ON m.EmpId = e.ManagerId;
```
| Employee | Manager |
|---|---|
| Asha | NULL |
| Ben | Asha |
| Chen | Asha |
| Dia | Ben |
| Eli | Asha |
| Fay | Eli |
| Gus | Eli |
| Hana | Asha |
| Ivan | Asha |

A LEFT JOIN is used so that Asha (no manager) stays in the result. An INNER JOIN would drop her.

**Anti-join**: departments with no employees. Three ways:
```sql
-- 1. NOT EXISTS (preferred: clear, NULL-safe, usually the best plan)
SELECT d.DeptName FROM Departments d
WHERE NOT EXISTS (SELECT 1 FROM Employees e WHERE e.DeptId = d.DeptId);

-- 2. LEFT JOIN ... IS NULL
SELECT d.DeptName FROM Departments d
LEFT JOIN Employees e ON e.DeptId = d.DeptId
WHERE e.EmpId IS NULL;

-- 3. EXCEPT
SELECT DeptId FROM Departments
EXCEPT
SELECT DeptId FROM Employees;
```
All three return **Legal** (40).

### How the database actually executes a join
You don't choose this; the optimizer does. But interviewers ask:

| Algorithm | How it works | Best when |
|---|---|---|
| **Nested loops** | For each outer row, look up matches in the inner input (ideally with an index seek) | Small outer input, indexed inner side |
| **Hash join** | Build a hash table from the smaller input, then probe it with each row of the bigger one | Large, unsorted inputs, no useful index; equality joins only |
| **Merge join** | Walk two inputs that are already sorted on the join key, like a zipper | Both inputs sorted (for example, both read from indexes on the key) |

### Tricky questions

**Q1. Table A has values (1, 1, 2), table B has (1, 1, 3). How many rows does `A INNER JOIN B ON A.v = B.v` return?**
**4.** Each of the two 1s in A matches each of the two 1s in B: 2 × 2 = 4. The 2 and the 3 don't match anything. Joins multiply duplicates. This is why a join on a non-unique column can "blow up" row counts and inflate a `SUM`.

**Q2. And a LEFT JOIN of the same tables?** **5 rows:** the 4 above plus `(2, NULL)`.

**Q3. Why did my LEFT JOIN turn into an INNER JOIN?**
```sql
SELECT d.DeptName, e.Name
FROM Departments d
LEFT JOIN Employees e ON e.DeptId = d.DeptId
WHERE e.Salary > 100000;
```
The result is only `Engineering | Asha`, `Sales | Eli` and `Sales | Fay`. HR and Legal are gone. The `WHERE` runs **after** the join. For HR and Legal the unmatched rows have `e.Salary = NULL`, and `NULL > 100000` is unknown, so the `WHERE` throws them away. To keep every department and only attach the high earners, move the filter into `ON`:
```sql
LEFT JOIN Employees e ON e.DeptId = d.DeptId AND e.Salary > 100000
```
Now the result also has `HR | NULL` and `Legal | NULL`. **Rule:** a condition on the right table of a LEFT JOIN goes in `ON` if you want to keep unmatched left rows.

**Q4. What does this return?**
```sql
SELECT DeptName FROM Departments
WHERE DeptId NOT IN (SELECT DeptId FROM Employees);
```
**Nothing**, even though Legal has no employees. The subquery contains a NULL (Ivan). `40 NOT IN (10, 20, 30, NULL)` means `40 <> 10 AND 40 <> 20 AND 40 <> 30 AND 40 <> NULL`. The last part is unknown, so the whole thing is unknown, never true. **Use `NOT EXISTS`**, or add `WHERE DeptId IS NOT NULL` inside the subquery. `IN` (without NOT) doesn't have this problem.

**Q5. Count employees per department, including departments with none.**
```sql
SELECT d.DeptName, COUNT(e.EmpId) AS Employees
FROM Departments d
LEFT JOIN Employees e ON e.DeptId = d.DeptId
GROUP BY d.DeptName;
```
Engineering 4, Sales 3, HR 1, Legal **0**. With `COUNT(*)` Legal would show **1**, because the LEFT JOIN produced one row for it (with NULLs). `COUNT(column)` skips NULLs; `COUNT(*)` counts rows.

**Q6. Does `NULL = NULL` match in a join?** No. `NULL = NULL` is unknown, so rows with NULL keys never join to each other. Use `IS NOT DISTINCT FROM` (PostgreSQL, and SQL Server 2022+) if you really want NULLs to match.

**Q7. EXISTS vs IN vs JOIN for "customers who have orders"?**
- `EXISTS` / `IN`: semi-join. Each customer once, stops at the first match.
- `JOIN`: returns one row **per order**, so you need `DISTINCT`, which is more work and can hide mistakes.
- On modern optimizers `IN` and `EXISTS` usually get the same plan. The difference that matters is `NOT IN` vs `NOT EXISTS` (Q4).

---

## 2. WHERE vs HAVING, GROUP BY, and the order a query runs in

### The order a query is processed in (logical order)
You **write** a query in one order and the database **logically evaluates** it in another:

```
Written:   SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
Runs as:   1. FROM / JOIN / ON    (build the combined rows)
           2. WHERE               (filter rows)
           3. GROUP BY            (collapse rows into groups)
           4. HAVING              (filter groups)
           5. SELECT              (compute expressions, aliases, window functions)
           6. DISTINCT
           7. ORDER BY            (can use SELECT aliases)
           8. TOP / OFFSET-FETCH / LIMIT
```

**In plain words:** first gather all the paperwork (FROM), throw away the sheets you don't need (WHERE), sort them into piles (GROUP BY), throw away piles you don't need (HAVING), write the summary of each pile (SELECT), put the summaries in order (ORDER BY), and hand over the first few (TOP).

This order explains a lot of "why doesn't this work?" questions:
- **You can't use a SELECT alias in WHERE**, because WHERE runs before SELECT. You can in ORDER BY, which runs after.
- **You can't use a window function in WHERE or HAVING**, because window functions are computed in step 5. Wrap the query in a CTE or subquery and filter outside.
- **Aggregates can't go in WHERE** (groups don't exist yet). Put them in HAVING.

(The optimizer can physically do things in any order it likes, such as pushing filters down, as long as the result is the same. The logical order defines what the query *means*.)

### WHERE vs HAVING

| | WHERE | HAVING |
|---|---|---|
| Filters | Individual rows | Groups |
| Runs | Before GROUP BY | After GROUP BY |
| Can use aggregates (`COUNT`, `SUM`)? | No | Yes |
| Performance | Cuts rows early, so it's cheaper | Works on what's left after grouping |

```sql
SELECT DeptId, COUNT(*) AS Headcount, AVG(Salary) AS AvgSalary
FROM Employees
WHERE Salary > 55000          -- row filter: drops Ivan (50000)
GROUP BY DeptId
HAVING COUNT(*) > 2;          -- group filter: keeps departments with 3+ people
```
| DeptId | Headcount | AvgSalary |
|---|---|---|
| 10 | 4 | 100000 |
| 20 | 3 | 108333 |

Note `108333`, not `108333.33`. In SQL Server, `AVG` of an `INT` column returns an `INT` (it truncates). Write `AVG(CAST(Salary AS DECIMAL(12,2)))` or `AVG(Salary * 1.0)` for the exact value. PostgreSQL returns a `numeric` with decimals, and MySQL returns a decimal too.

**Rule of thumb:** if a condition doesn't involve an aggregate, put it in WHERE. Filtering early means less to group.

### GROUP BY rules
- Every column in SELECT must either be in GROUP BY or inside an aggregate. (MySQL with `ONLY_FULL_GROUP_BY` off lets you break this and returns a random value from the group. That's a bug waiting to happen.)
- **NULLs form one group.** Ivan's `DeptId = NULL` makes a group of its own.
- Aggregates ignore NULLs, except `COUNT(*)`.
- `GROUP BY ROLLUP(a, b)`, `CUBE`, `GROUPING SETS` add subtotal and grand-total rows. `GROUPING(col)` tells you whether a NULL is a real NULL or a subtotal row.

```sql
SELECT DeptId, COUNT(*) AS Headcount
FROM Employees
GROUP BY ROLLUP(DeptId);
```
| DeptId | Headcount |
|---|---|
| NULL | 1 | ← Ivan's group (real NULL)
| 10 | 4 |
| 20 | 3 |
| 30 | 1 |
| NULL | 9 | ← grand total (GROUPING(DeptId) = 1)

### Tricky questions

**Q1. Why does this fail?**
```sql
SELECT Name, Salary * 12 AS Annual FROM Employees WHERE Annual > 1000000;
```
`Annual` doesn't exist yet when WHERE runs. Repeat the expression (`WHERE Salary * 12 > 1000000`), or use a CTE/subquery, or `CROSS APPLY (SELECT Salary * 12 AS Annual) a` in SQL Server.

**Q2. Can you use HAVING without GROUP BY?** Yes. The whole table is one group. `SELECT COUNT(*) FROM Employees HAVING COUNT(*) > 5` returns 9; with `> 50` it returns no row at all.

**Q3. `COUNT(*)` vs `COUNT(1)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`?**
`COUNT(*)` and `COUNT(1)` are identical (both count rows; there is no performance difference). `COUNT(DeptId)` = 8 (skips Ivan's NULL). `COUNT(DISTINCT DeptId)` = 3.

**Q4. What does `SELECT SUM(Salary) FROM Employees WHERE 1 = 0` return?** One row with **NULL**, not 0. `SUM`, `AVG`, `MIN`, `MAX` over zero rows give NULL; only `COUNT` gives 0. Use `COALESCE(SUM(Salary), 0)`.

**Q5. Why is ORDER BY allowed to use an alias but not a column not in SELECT when using DISTINCT?** ORDER BY runs after SELECT, so aliases exist. But with `DISTINCT`, rows have been collapsed, and a column that isn't selected has no single value per output row, so SQL Server raises an error.

**Q6. Where do NULLs sort?** SQL Server and MySQL: NULLs come **first** in ascending order. PostgreSQL and Oracle: NULLs come **last** in ascending order (and PostgreSQL supports `NULLS FIRST / NULLS LAST`). In SQL Server, use `ORDER BY CASE WHEN col IS NULL THEN 1 ELSE 0 END, col`.

---

## 3. UNION vs UNION ALL (plus INTERSECT and EXCEPT)

| | `UNION` | `UNION ALL` |
|---|---|---|
| Duplicates | Removed | Kept |
| Cost | Extra sort or hash to remove duplicates | Just appends; cheaper |
| Use when | You need distinct rows | You know there are no duplicates, or you want them |

Rules for both:
- Same number of columns, in the same order, with compatible types.
- Column names come from the **first** query.
- `ORDER BY` goes once, at the end, and applies to the whole result.
- For duplicate removal, **NULLs count as equal** (unlike in `=` comparisons).

```sql
SELECT DeptId FROM Employees WHERE Salary > 100000   -- 10, 20, 20
UNION
SELECT DeptId FROM Departments WHERE DeptName = 'Sales';  -- 20
-- Result: 10, 20

-- With UNION ALL: 10, 20, 20, 20
```

**INTERSECT** returns rows in both results. **EXCEPT** (called `MINUS` in Oracle) returns rows in the first result that aren't in the second. Both remove duplicates and treat NULLs as equal, which makes `EXCEPT` a NULL-safe alternative to `NOT IN`.

### Tricky questions

**Q1. Which is faster, UNION or UNION ALL?** UNION ALL, because UNION has to sort or hash the whole result to find duplicates. Default to UNION ALL and use UNION only when you need de-duplication.

**Q2. Does `UNION` remove duplicates within one query too?** Yes. It removes duplicates from the **combined** result, including duplicates that were inside the first query alone.

**Q3. A trick for replacing `OR` across two columns** (covered in section 14): `WHERE a = 1 OR b = 2` can't use one index well, but `SELECT ... WHERE a = 1 UNION SELECT ... WHERE b = 2` can seek two separate indexes. Use UNION (not UNION ALL) here, because a row matching both conditions would otherwise appear twice.

**Q4. How do you compare two tables for differences?**
```sql
(SELECT * FROM A EXCEPT SELECT * FROM B)
UNION ALL
(SELECT * FROM B EXCEPT SELECT * FROM A);
```
An empty result means the tables hold the same distinct rows.

---

## 4. Subquery vs CTE vs temp table (and table variables)

### The four options

| | Subquery / derived table | CTE (`WITH`) | Temp table (`#t`) | Table variable (`@t`) |
|---|---|---|---|---|
| Lives for | One query | One statement | The session (or until dropped) | The batch |
| Stored? | No, inlined | No, inlined in SQL Server | Yes, in tempdb | Yes, in tempdb |
| Statistics | n/a | n/a | **Yes** | No (estimates 1 row; better since SQL Server 2019's deferred compilation) |
| Indexes | n/a | n/a | Any | Primary key, unique, inline indexes |
| Reuse | Can't | Within the same statement only | Across many statements | Across the batch |
| Recursion | No | **Yes** | No | No |
| Rolled back with the transaction? | n/a | n/a | Yes | **No** (keeps its rows) |

### When to use which
- **Subquery:** a small one-off filter or value (`WHERE Salary > (SELECT AVG(Salary) FROM Employees)`).
- **CTE:** to make a complex query readable, step by step; for recursion (org charts, trees, date series); to filter on window functions.
- **Temp table:** when an intermediate result is large, used several times, or needs an index; when breaking a monster query into steps gives the optimizer accurate statistics. This is often the fix for a query with 10 joins that gets a terrible plan.
- **Table variable:** small sets (a few hundred rows), passing a list into a procedure (table-valued parameters).

### The CTE myth: "CTEs are cached"
In SQL Server a CTE is **not materialized**. It's like a macro pasted into the query. If you reference it twice, it runs twice:
```sql
WITH Expensive AS (SELECT ... heavy aggregation ...)
SELECT * FROM Expensive a JOIN Expensive b ON ...;   -- the aggregation runs twice
```
If that hurts, put the result in a temp table.
- **PostgreSQL:** before version 12 CTEs were always materialized (an "optimization fence"); since 12 they're inlined unless you write `WITH x AS MATERIALIZED (...)`.
- **MySQL:** CTEs since 8.0; the optimizer may materialize or merge them.

### Recursive CTE: the org chart
```sql
WITH OrgChart AS (
  -- anchor: the top of the tree
  SELECT EmpId, Name, ManagerId, 0 AS Level,
         CAST(Name AS VARCHAR(200)) AS Path
  FROM Employees
  WHERE ManagerId IS NULL

  UNION ALL

  -- recursive part: people whose manager is already in the result
  SELECT e.EmpId, e.Name, e.ManagerId, o.Level + 1,
         CAST(o.Path + ' > ' + e.Name AS VARCHAR(200))
  FROM Employees e
  JOIN OrgChart o ON e.ManagerId = o.EmpId
)
SELECT Name, Level, Path FROM OrgChart
ORDER BY Path
OPTION (MAXRECURSION 100);
```
| Name | Level | Path |
|---|---|---|
| Asha | 0 | Asha |
| Ben | 1 | Asha > Ben |
| Dia | 2 | Asha > Ben > Dia |
| Chen | 1 | Asha > Chen |
| Eli | 1 | Asha > Eli |
| Fay | 2 | Asha > Eli > Fay |
| Gus | 2 | Asha > Eli > Gus |
| Hana | 1 | Asha > Hana |
| Ivan | 1 | Asha > Ivan |

**How it runs:** the anchor gives level 0 (Asha). The recursive part joins Employees to *the rows produced in the previous round* (Ben, Chen, Eli, Hana, Ivan), then again (Dia, Fay, Gus), and stops when a round produces no rows. The default limit is 100 levels (`MAXRECURSION 0` removes it), which protects you from infinite loops when the data has a cycle. PostgreSQL and MySQL need `WITH RECURSIVE`.

**Generate a date series** (handy for filling gaps in reports):
```sql
WITH Dates AS (
  SELECT CAST('2026-01-01' AS DATE) AS d
  UNION ALL
  SELECT DATEADD(DAY, 1, d) FROM Dates WHERE d < '2026-01-31'
)
SELECT d FROM Dates;   -- 31 rows
```
PostgreSQL has `generate_series('2026-01-01'::date, '2026-01-31', '1 day')`. SQL Server 2022 has `GENERATE_SERIES(1, 31)` for numbers.

### Correlated vs non-correlated subqueries
- **Non-correlated:** runs on its own, once. `WHERE Salary > (SELECT AVG(Salary) FROM Employees)`.
- **Correlated:** refers to the outer row, so logically it runs once per outer row. `WHERE Salary > (SELECT AVG(Salary) FROM Employees i WHERE i.DeptId = o.DeptId)` (people paid above their department's average). The optimizer often rewrites these as joins, but on big tables a window function is usually clearer and faster:
```sql
SELECT Name FROM (
  SELECT Name, Salary, AVG(Salary) OVER (PARTITION BY DeptId) AS DeptAvg
  FROM Employees
) x
WHERE Salary > DeptAvg;   -- Asha, Eli, Fay
```
(Engineering's average is 100000 → Asha. Sales's average is 108333 → Eli and Fay. HR and the NULL group have one person each, who equals the average, so nobody.)

### Tricky questions

**Q1. Is a CTE faster than a subquery?** No. In SQL Server they compile to the same plan. A CTE is about readability (and recursion), not speed.

**Q2. Temp table or table variable for 1 million rows?** Temp table. It has statistics, so the optimizer knows it holds a million rows. A table variable historically estimated 1 row, which leads to nested loops over a million rows.

**Q3. What's the difference between `#temp` and `##temp`?** `#temp` is local to your session. `##temp` is global: visible to all sessions until the creating session ends and nobody is using it.

**Q4. I `ROLLBACK` a transaction. What happens to rows I inserted into a table variable inside it?** They stay. Table variables aren't affected by rollbacks, which is handy for logging errors inside a transaction you're about to roll back.

**Q5. A recursive CTE never ends. Why?** A cycle in the data (A manages B, B manages A), or the recursive part doesn't move toward the end condition. Track the visited path and stop when a node repeats, and keep `MAXRECURSION`.

---

## 5. DELETE vs TRUNCATE vs DROP

| | `DELETE` | `TRUNCATE TABLE` | `DROP TABLE` |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Chosen rows (`WHERE`) or all | All rows | The table itself: data, structure, indexes, permissions |
| `WHERE` | Yes | No | No |
| Logging | Every row logged | Only page deallocations logged (minimal) | Minimal |
| Speed on big tables | Slow | Very fast | Very fast |
| Fires `DELETE` triggers | Yes | No | No |
| Resets `IDENTITY` | No | **Yes**, back to the seed | n/a |
| Allowed when other tables have a FK pointing at it | Yes (if no child rows violate it) | **No** (even if the child table is empty) | No (drop the FK first) |
| Locks | Row/page locks (may escalate) | Schema-modification lock on the table | Schema-modification lock |
| Rollback inside a transaction | Yes | **Yes in SQL Server and PostgreSQL**; no in MySQL and Oracle (implicit commit) | Yes in SQL Server and PostgreSQL |

**In plain words:** DELETE is tearing pages out of a notebook one at a time, writing each one down in a log. TRUNCATE is throwing away the pages but keeping the notebook cover. DROP is throwing away the whole notebook.

### Deleting millions of rows safely
A single `DELETE` of 50 million rows fills the transaction log, holds locks for a long time (and escalates to a table lock), and takes ages to roll back if cancelled. Delete in batches:
```sql
WHILE 1 = 1
BEGIN
  DELETE TOP (5000) FROM AuditLog WHERE CreatedOn < '2024-01-01';
  IF @@ROWCOUNT = 0 BREAK;
END
```
Batches of under 5,000 rows also stay under SQL Server's lock-escalation threshold. For removing old data regularly, partition by date and switch out or truncate a whole partition (`TRUNCATE TABLE t WITH (PARTITIONS (1))`), which is instant.

### Tricky questions

**Q1. "TRUNCATE can't be rolled back." True?** Not in SQL Server or PostgreSQL. Inside an explicit transaction, `TRUNCATE` rolls back fine (the deallocated pages are kept until commit). It is true for Oracle and MySQL, where TRUNCATE commits implicitly.

**Q2. TRUNCATE is "not logged". True?** No. It's **minimally** logged: it records which pages were deallocated, not each row. That's why it's fast and still recoverable.

**Q3. Why does TRUNCATE fail on a table referenced by a foreign key even if the child table is empty?** TRUNCATE doesn't check rows one by one, so SQL Server can't verify the constraint; it refuses whenever any FK references the table. Use DELETE, or drop and recreate the FK.

**Q4. After `DELETE FROM t`, the next inserted identity is?** It continues from where it was (say 1001). After `TRUNCATE`, it restarts at the seed (1). To reset after DELETE: `DBCC CHECKIDENT('t', RESEED, 0)`.

**Q5. Does a DELETE free disk space?** Not to the operating system. The pages become free inside the data file for reuse. Shrinking files is a separate (and usually discouraged, because it fragments indexes) operation.

---

## 6. Keys

| Key | Meaning |
|---|---|
| **Super key** | Any set of columns that uniquely identifies a row (can include extra columns) |
| **Candidate key** | A minimal super key: no column can be removed and stay unique. A table can have several. |
| **Primary key** | The candidate key you pick as the main identifier. Unique, NOT NULL, one per table. |
| **Alternate key** | The candidate keys you didn't pick. Enforce them with UNIQUE constraints. |
| **Unique key** | Values must be unique. SQL Server allows **one** NULL in a unique constraint; PostgreSQL and MySQL allow **many** NULLs (NULL ≠ NULL). |
| **Foreign key** | A column that must match a primary or unique key in another (or the same) table. Enforces referential integrity. |
| **Composite key** | A key made of two or more columns, such as `(OrderId, LineNumber)` or `(StudentId, CourseId)` in a link table. |
| **Surrogate key** | A meaningless generated value: `IDENTITY`, sequence, GUID. |
| **Natural key** | A real-world value that's already unique: email, ISBN, country code, tax id. |

### Surrogate vs natural keys

| | Surrogate (`INT IDENTITY`, `GUID`) | Natural (email, SSN, ISBN) |
|---|---|---|
| Stability | Never changes | Can change (email, name, "unique" codes reissued) and every FK must change with it |
| Size | Small (4–8 bytes for an int) | Often wide strings, which make every index and FK bigger |
| Meaning | None, needs a join to show anything | Readable, can sometimes skip a join |
| Privacy | Safe | May be sensitive (SSN must never be a key) |

The usual answer: **use a surrogate primary key, and put a UNIQUE constraint on the natural key** so you get stable, small joins and still prevent duplicates.

### INT IDENTITY vs GUID
- **INT/BIGINT IDENTITY:** small, ever-increasing (new rows go to the end of the clustered index, no page splits), but predictable (don't expose them in URLs if that leaks information) and generated by the database, so you only know the id after the insert.
- **Random GUID (`NEWID()`):** generated anywhere (useful in distributed systems and for merging data), but 16 bytes and **random**, so inserts land all over the clustered index: page splits, fragmentation, and a cache full of half-empty pages.
- **Sequential GUIDs:** `NEWSEQUENTIALID()` in SQL Server, or UUIDv7 (time-ordered, generated in the app) give you uniqueness without the fragmentation.

### Foreign key options
```sql
ALTER TABLE OrderLines ADD CONSTRAINT FK_OrderLines_Orders
  FOREIGN KEY (OrderId) REFERENCES Orders(OrderId)
  ON DELETE CASCADE        -- deleting an order deletes its lines
  ON UPDATE NO ACTION;     -- the default: refuse if children exist
```
Options: `NO ACTION` (default), `CASCADE`, `SET NULL`, `SET DEFAULT`.

**Important:** SQL Server does **not** automatically index foreign key columns (MySQL InnoDB does). Without an index on `OrderLines.OrderId`, every delete from `Orders` scans `OrderLines` to check for children, and joins on that column are slow. **Always index your FK columns.**

### Tricky questions

**Q1. Can a primary key be NULL?** No. Every primary key column is implicitly NOT NULL.

**Q2. Can a foreign key be NULL?** Yes. A NULL FK means "no parent" (Ivan's `DeptId`), and it isn't checked.

**Q3. Can a foreign key reference a column that isn't the primary key?** Yes, any column with a PRIMARY KEY or UNIQUE constraint.

**Q4. Is a primary key always the clustered index?** By default in SQL Server, yes, but you can declare `PRIMARY KEY NONCLUSTERED` and cluster on something else (for example a date you range-scan). In MySQL InnoDB the primary key **is** the clustered index, always. PostgreSQL has no clustered indexes at all (tables are heaps).

**Q5. How do you allow multiple NULLs but keep non-NULL values unique in SQL Server?** A filtered unique index: `CREATE UNIQUE INDEX UX_Users_Email ON Users(Email) WHERE Email IS NOT NULL;`

**Q6. Should a many-to-many link table have its own surrogate id?** Usually the composite key `(StudentId, CourseId)` as the primary key is enough and prevents duplicate pairs. Add a surrogate id only if other tables need to reference a single link row, and then still keep a UNIQUE constraint on the pair.

---

## 7. Normalization and when to denormalize

### Why normalize
To store each fact **once**, so it can't get out of sync. Without it you get three kinds of **anomalies**:
- **Update anomaly:** a customer's address is on 500 order rows; you update 499 and now the data contradicts itself.
- **Insert anomaly:** you can't record a new product until someone orders it, because product data lives only on order rows.
- **Delete anomaly:** deleting the last order for a product deletes everything you knew about that product.

### Walking through the normal forms with one example
Start with an unnormalized order sheet:

| OrderId | OrderDate | CustomerId | CustomerName | CustomerCity | Products |
|---|---|---|---|---|---|
| 1 | 2026-01-05 | C1 | Ravi | Pune | Pen x2 @10, Book x1 @200 |
| 2 | 2026-01-06 | C2 | Meera | Delhi | Pen x5 @10 |

**1NF: atomic values, no repeating groups.** Each cell holds one value; each row is unique (has a key). The `Products` list breaks 1NF. Split it into one row per product:

| OrderId | ProductId | ProductName | UnitPrice | Qty | OrderDate | CustomerId | CustomerName | CustomerCity |
|---|---|---|---|---|---|---|---|---|
| 1 | P1 | Pen | 10 | 2 | 2026-01-05 | C1 | Ravi | Pune |
| 1 | P2 | Book | 200 | 1 | 2026-01-05 | C1 | Ravi | Pune |
| 2 | P1 | Pen | 10 | 5 | 2026-01-06 | C2 | Meera | Delhi |

Key: `(OrderId, ProductId)`.

**2NF: 1NF + no partial dependencies.** Every non-key column must depend on the **whole** key, not part of it. This only matters with composite keys.
- `ProductName`, `UnitPrice` depend only on `ProductId` (part of the key).
- `OrderDate`, `CustomerId`, `CustomerName`, `CustomerCity` depend only on `OrderId`.
- Only `Qty` depends on the whole key.

Split into `Products(ProductId, ProductName, UnitPrice)`, `Orders(OrderId, OrderDate, CustomerId, CustomerName, CustomerCity)` and `OrderLines(OrderId, ProductId, Qty)`.

**3NF: 2NF + no transitive dependencies.** Non-key columns must depend on the key and **nothing but the key**. In `Orders`, `CustomerName` and `CustomerCity` depend on `CustomerId`, which depends on `OrderId` (OrderId → CustomerId → CustomerName). Move them out: `Customers(CustomerId, CustomerName, CustomerCity)` and `Orders(OrderId, OrderDate, CustomerId)`.

The classic memory line: *"Every non-key attribute must depend on the key (1NF), the whole key (2NF), and nothing but the key (3NF), so help me Codd."*

**BCNF (Boyce–Codd): every determinant is a candidate key.** 3NF allows one leftover case: a non-key column determines part of a key. Example: `CourseTeachers(Student, Course, Teacher)` where each teacher teaches exactly one course (Teacher → Course), and the key is `(Student, Course)`. Teacher isn't a candidate key but determines Course. Fix: `TeacherCourse(Teacher, Course)` and `StudentTeacher(Student, Teacher)`. In practice, 3NF tables are almost always already in BCNF.

(4NF and 5NF deal with multi-valued and join dependencies; interviews rarely go there. Know that they exist.)

### When to denormalize
Normalization optimizes **writes and correctness**. Denormalization optimizes **reads**, at the cost of keeping copies in sync. Do it deliberately, when you've measured a read problem:
- **Reporting and analytics (OLAP):** star schemas (a fact table plus wide dimension tables) in a warehouse are denormalized on purpose.
- **Very hot read paths:** storing `CustomerName` on an order to avoid a join on every page view. Also useful because the order should keep the name **as it was** when ordered (a historical snapshot, which is actually correct, not a duplicate).
- **Expensive aggregates:** keeping `OrderCount` on `Customers`, or a daily summary table, instead of counting millions of rows each time.
- **Fewer joins across shards/services:** in microservices and sharded systems, joins across boundaries aren't possible, so you copy the fields you need.

How to keep copies in sync: in the same transaction, with triggers (careful, see section 23), with **indexed views / materialized views** (the database maintains them), computed columns, or asynchronously with events/CDC (then the copy is eventually consistent).

### Tricky questions

**Q1. Is storing `OrderTotal` on `Orders` a violation of 3NF?** Technically it's derived data (it can be calculated from `OrderLines`), so it's redundant. It's a common, acceptable denormalization if it's maintained in the same transaction as the lines. And for an invoice, the total at the time of sale should be frozen anyway.

**Q2. Is a table with a JSON column in 1NF?** Strictly, no (the cell holds a structure). Practically, storing JSON is fine for data you always read and write as a whole and never filter or join on. If you filter on a JSON field, promote it to a real column (or a computed column with an index).

**Q3. Normalize up to what level in practice?** 3NF for OLTP systems, then denormalize specific hot paths when measurements show the need.

**Q4. Is a "comma-separated list in a column" ever OK?** Almost never: you can't index it, can't enforce FKs on it, and `LIKE '%,5,%'` queries can't seek. Use a child table.

---

# QUERY WRITING

## 8. Window functions

### What a window function is
A window function calculates a value **for each row** using a set of related rows (the "window"), **without collapsing the rows** the way `GROUP BY` does.

```
function() OVER (
  PARTITION BY ...   -- split rows into groups (optional; without it, the whole result is one group)
  ORDER BY ...       -- order inside each group (needed for ranking, running totals, LAG/LEAD)
  ROWS/RANGE ...     -- the frame: which rows around the current one to include (optional)
)
```

**In plain words:** `GROUP BY` squashes each department into one summary line. A window function keeps every employee's row and writes the department's summary (or the employee's rank in the department) next to it.

```sql
SELECT Name, DeptId, Salary,
       AVG(Salary) OVER (PARTITION BY DeptId) AS DeptAvg,   -- department average on every row
       SUM(Salary) OVER ()                    AS Total       -- grand total on every row
FROM Employees;
```

### The families
| Family | Functions |
|---|---|
| Ranking | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE(n)` |
| Offset | `LAG(col, n, default)`, `LEAD(col, n, default)`, `FIRST_VALUE`, `LAST_VALUE` |
| Aggregate | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` with `OVER` |
| Distribution | `PERCENT_RANK`, `CUME_DIST`, `PERCENTILE_CONT`, `PERCENTILE_DISC` |

### ROW_NUMBER vs RANK vs DENSE_RANK: one table
```sql
SELECT Name, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum,
       RANK()       OVER (ORDER BY Salary DESC) AS Rnk,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRnk
FROM Employees;
```
| Name | Salary | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|---|
| Asha | 150000 | 1 | 1 | 1 |
| Fay | 125000 | 2 | 2 | 2 |
| Eli | 120000 | 3 | 3 | 3 |
| Ben | 90000 | 4 | **4** | **4** |
| Chen | 90000 | 5 | **4** | **4** |
| Gus | 80000 | 6 | **6** | **5** |
| Dia | 70000 | 7 | 7 | 6 |
| Hana | 60000 | 8 | 8 | 7 |
| Ivan | 50000 | 9 | 9 | 8 |

- **ROW_NUMBER:** always unique, 1, 2, 3... Ties get different numbers in an **arbitrary** order (Ben could be 5 and Chen 4 next time). Add a tie-breaker (`ORDER BY Salary DESC, EmpId`) to make it deterministic. Use it for "exactly one row per group", de-duplication and pagination.
- **RANK:** ties share a rank, then it **skips** (4, 4, 6). Like Olympic medals: two golds means no silver.
- **DENSE_RANK:** ties share a rank, **no gaps** (4, 4, 5). Use it for "Nth highest **distinct** salary".

**NTILE(4)** splits the rows into 4 roughly equal buckets (quartiles): rows 1–3 get 1, rows 4–5 get 2, 6–7 get 3, 8–9 get 4 (the first buckets get the extra rows).

### LAG and LEAD
`LAG(col)` reads the previous row's value, `LEAD(col)` the next row's, in the window's order. Used for "change since last time", "time between events", gaps.
```sql
SELECT Name, Salary,
       LAG(Salary)  OVER (ORDER BY Salary DESC) AS NextHigher,
       LEAD(Salary) OVER (ORDER BY Salary DESC) AS NextLower,
       LAG(Salary, 1, 0) OVER (ORDER BY Salary DESC) AS NextHigherOr0  -- default instead of NULL
FROM Employees;
```
For Asha, `NextHigher` is NULL (there's no previous row); for Fay it's 150000.

### Running totals and frames
With `ORDER BY` inside `OVER`, aggregates become **cumulative**:
```sql
SELECT Name, Salary,
  SUM(Salary) OVER (ORDER BY Salary) AS RangeTotal,   -- default frame
  SUM(Salary) OVER (ORDER BY Salary ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RowsTotal
FROM Employees;
```
| Name | Salary | RangeTotal (default) | RowsTotal |
|---|---|---|---|
| Ivan | 50000 | 50000 | 50000 |
| Hana | 60000 | 110000 | 110000 |
| Dia | 70000 | 180000 | 180000 |
| Gus | 80000 | 260000 | 260000 |
| Ben | 90000 | **440000** | **350000** |
| Chen | 90000 | **440000** | 440000 |
| Eli | 120000 | 560000 | 560000 |
| Fay | 125000 | 685000 | 685000 |
| Asha | 150000 | 835000 | 835000 |

**The frame trap:** when you write `ORDER BY` without a frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. `RANGE` treats **rows with the same ORDER BY value as one step**, so Ben and Chen both get 440000. `ROWS` counts physical rows. Always write `ROWS BETWEEN ...` for running totals: it gives the expected result and is also **much faster** in SQL Server (RANGE uses an on-disk worktable spool; ROWS uses an in-memory one).

Other frames:
```sql
-- 3-row moving average: the current row and the 2 before it
AVG(Amount) OVER (ORDER BY SaleDate ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
-- the whole partition (needed for LAST_VALUE)
LAST_VALUE(Name) OVER (PARTITION BY DeptId ORDER BY Salary
                       ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

### Where window functions are allowed
Only in `SELECT` and `ORDER BY`, because they're computed after WHERE, GROUP BY and HAVING (section 2). To filter on one, wrap it:
```sql
WITH Ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY DeptId ORDER BY Salary DESC) AS rn
  FROM Employees
)
SELECT * FROM Ranked WHERE rn = 1;
```
(Some databases, such as Snowflake, BigQuery and Teradata, have `QUALIFY rn = 1` to skip the wrapper. SQL Server, PostgreSQL and MySQL don't.)

You **can** combine them with GROUP BY: window functions run on the grouped result.
```sql
SELECT DeptId, SUM(Salary) AS DeptTotal,
       SUM(SUM(Salary)) OVER () AS GrandTotal,               -- window over the aggregate
       100.0 * SUM(Salary) / SUM(SUM(Salary)) OVER () AS PctOfTotal
FROM Employees
GROUP BY DeptId;
```

### Tricky questions

**Q1. Why does `LAST_VALUE(Salary) OVER (ORDER BY Salary)` return each row's own salary?** The default frame ends at the **current row**, so the "last value" in the frame is the current row. Use `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or flip it: `FIRST_VALUE(Salary) OVER (ORDER BY Salary DESC)`.

**Q2. Two running totals give different numbers. Why?** One uses the default `RANGE` frame and the data has duplicate ORDER BY values (see the table above). Use `ROWS`, and add a unique tie-breaker to the ORDER BY.

**Q3. Is `ROW_NUMBER() OVER (ORDER BY Salary)` deterministic?** Not when salaries tie. Two runs can number Ben and Chen differently, which breaks pagination and de-duplication. Add a unique column to the ORDER BY.

**Q4. `COUNT(*) OVER ()` is useful for what?** Total row count on every row, for example "page 3 of 12" in one query: `SELECT ..., COUNT(*) OVER () AS TotalRows ... OFFSET ... FETCH ...`. (The count is computed before OFFSET-FETCH, so it's the full total.) On huge tables it costs a full count each time, so measure it.

**Q5. Can you use `DISTINCT` inside a window aggregate, like `COUNT(DISTINCT x) OVER (...)`?** Not in SQL Server or PostgreSQL. Workaround: `DENSE_RANK() OVER (PARTITION BY p ORDER BY x) + DENSE_RANK() OVER (PARTITION BY p ORDER BY x DESC) - 1` (if x has no NULLs), or a grouped subquery joined back.

**Q6. What's the difference between `PARTITION BY` and `GROUP BY`?** GROUP BY returns one row per group. PARTITION BY keeps every row and only defines which rows the function looks at.

---

## 9. The classic query problems

Extra tables used in this section are created at the start of each problem.

### 9.1 Nth highest salary (three ways, plus extras)
The distinct salaries, highest first: 150000, 125000, 120000, 90000, 80000, 70000, 60000, 50000. So the **3rd highest is 120000**.

**Way 1: DENSE_RANK (the best general answer)**
```sql
DECLARE @N INT = 3;

SELECT DISTINCT Salary
FROM (
  SELECT Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS dr
  FROM Employees
) x
WHERE dr = @N;
-- 120000
```
DENSE_RANK handles ties correctly: for N = 4 it returns 90000 (once, thanks to DISTINCT), even though two people earn it. With `ROW_NUMBER`, N = 5 would wrongly return 90000 again (Chen). With `RANK`, N = 5 would return nothing (ranks go 4, 4, 6).

**Way 2: OFFSET / FETCH (or LIMIT)**
```sql
SELECT DISTINCT Salary
FROM Employees
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS FETCH NEXT 1 ROWS ONLY;
-- 120000

-- PostgreSQL / MySQL:
-- SELECT DISTINCT Salary FROM Employees ORDER BY Salary DESC LIMIT 1 OFFSET 2;
```
`DISTINCT` is applied before OFFSET (section 2's order), so the skipped rows are distinct salaries. MySQL doesn't allow an expression like `N-1` in LIMIT outside a stored procedure or prepared statement.

**Way 3: correlated subquery (works everywhere, even very old databases)**
```sql
SELECT DISTINCT e1.Salary
FROM Employees e1
WHERE @N - 1 = (
  SELECT COUNT(DISTINCT e2.Salary)
  FROM Employees e2
  WHERE e2.Salary > e1.Salary
);
-- 120000: exactly 2 distinct salaries (150000, 125000) are higher
```
Reads as "the salary that has exactly N−1 distinct salaries above it". It's O(n²), so fine for an interview, slow on a big table.

**Way 4: nested TOP (SQL Server)**
```sql
SELECT TOP 1 Salary
FROM (SELECT DISTINCT TOP (@N) Salary FROM Employees ORDER BY Salary DESC) x
ORDER BY Salary ASC;
```
Trap: if there are fewer than N distinct salaries, this returns the lowest one instead of nothing.

**Second highest, the short way:**
```sql
SELECT MAX(Salary) FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);   -- 125000
```

**"Return NULL if there is no Nth highest"** (the LeetCode version): wrap it as a scalar subquery. A query with no rows returns no rows; a scalar subquery with no rows returns NULL.
```sql
SELECT (
  SELECT DISTINCT Salary FROM Employees
  ORDER BY Salary DESC OFFSET (@N - 1) ROWS FETCH NEXT 1 ROWS ONLY
) AS NthHighestSalary;
```

**Nth highest per department:** add `PARTITION BY DeptId` to Way 1 (see 9.8).

### 9.2 Top 3 earners per department
```sql
WITH Ranked AS (
  SELECT DeptId, Name, Salary,
         DENSE_RANK() OVER (PARTITION BY DeptId ORDER BY Salary DESC) AS dr
  FROM Employees
  WHERE DeptId IS NOT NULL
)
SELECT DeptId, Name, Salary, dr
FROM Ranked
WHERE dr <= 3
ORDER BY DeptId, dr;
```
| DeptId | Name | Salary | dr |
|---|---|---|---|
| 10 | Asha | 150000 | 1 |
| 10 | Ben | 90000 | 2 |
| 10 | Chen | 90000 | 2 |
| 10 | Dia | 70000 | 3 |
| 20 | Fay | 125000 | 1 |
| 20 | Eli | 120000 | 2 |
| 20 | Gus | 80000 | 3 |
| 30 | Hana | 60000 | 1 |

**Which ranking function? Ask the interviewer what "top 3" means with ties:**
- `DENSE_RANK <= 3`: the top 3 **salary levels**. Engineering returns 4 people (Dia's 70000 is the 3rd distinct salary).
- `RANK <= 3`: Engineering returns Asha, Ben, Chen (Dia has rank 4).
- `ROW_NUMBER <= 3`: exactly 3 people per department; between tied people the choice is arbitrary unless you add a tie-breaker.

**The APPLY version** (efficient with an index on `(DeptId, Salary DESC)`, because it seeks each department and reads only 3 rows):
```sql
SELECT d.DeptName, t.Name, t.Salary
FROM Departments d
CROSS APPLY (
  SELECT TOP (3) WITH TIES e.Name, e.Salary
  FROM Employees e
  WHERE e.DeptId = d.DeptId
  ORDER BY e.Salary DESC
) t;
```
`CROSS APPLY` drops departments with no rows (Legal); `OUTER APPLY` keeps them with NULLs. `WITH TIES` includes anyone tied with the 3rd row. PostgreSQL: `CROSS JOIN LATERAL (... LIMIT 3) t`; MySQL 8.0.14+ also has `LATERAL`.

### 9.3 Find and delete duplicates
```sql
CREATE TABLE Customers (Id INT PRIMARY KEY, Email VARCHAR(100), Name VARCHAR(50));
INSERT INTO Customers VALUES
(1,'a@x.com','Ann'),(2,'b@x.com','Bob'),(3,'a@x.com','Ann'),
(4,'c@x.com','Cal'),(5,'a@x.com','Ann'),(6,'b@x.com','Bob');
```

**Find which values are duplicated:**
```sql
SELECT Email, COUNT(*) AS Copies
FROM Customers
GROUP BY Email
HAVING COUNT(*) > 1;
```
| Email | Copies |
|---|---|
| a@x.com | 3 |
| b@x.com | 2 |

**Show every duplicate row (with its id):**
```sql
SELECT * FROM (
  SELECT *, COUNT(*) OVER (PARTITION BY Email) AS Copies
  FROM Customers
) x
WHERE Copies > 1;
-- ids 1, 3, 5 (a@x.com) and 2, 6 (b@x.com)
```

**Delete the duplicates, keeping the lowest id** (SQL Server can delete through a CTE):
```sql
WITH Dups AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY Email ORDER BY Id) AS rn
  FROM Customers
)
DELETE FROM Dups WHERE rn > 1;
-- deletes ids 3, 5, 6; keeps 1, 2, 4
```
To keep the **latest** instead, use `ORDER BY Id DESC` (or `ORDER BY UpdatedOn DESC`).

Duplicates are usually defined by several columns: `PARTITION BY Email, Name`.

**Other ways:**
```sql
-- Self-join delete (SQL Server / MySQL): delete a row if a lower id has the same email
DELETE c1 FROM Customers c1
JOIN Customers c2 ON c1.Email = c2.Email AND c1.Id > c2.Id;

-- Keep MIN(Id) per group (works everywhere)
DELETE FROM Customers
WHERE Id NOT IN (SELECT MIN(Id) FROM Customers GROUP BY Email);
```
(The `NOT IN` is safe here because `MIN(Id)` is never NULL. MySQL refuses to delete from a table it reads in a subquery; wrap the subquery in another derived table.)

**PostgreSQL** can't delete through a CTE alias; use `DELETE ... USING`, or the hidden `ctid` column when there's no key:
```sql
DELETE FROM customers a USING customers b
WHERE a.email = b.email AND a.id > b.id;
```

**If the rows are 100% identical with no key at all:** in SQL Server the CTE + ROW_NUMBER method still works (it deletes one physical copy). Otherwise, copy `SELECT DISTINCT *` into a new table and swap.

**Then stop it happening again:** `CREATE UNIQUE INDEX UX_Customers_Email ON Customers(Email);`

### 9.4 Employees who earn more than their manager
```sql
SELECT e.Name AS Employee, e.Salary, m.Name AS Manager, m.Salary AS ManagerSalary
FROM Employees e
JOIN Employees m ON m.EmpId = e.ManagerId
WHERE e.Salary > m.Salary;
```
| Employee | Salary | Manager | ManagerSalary |
|---|---|---|---|
| Fay | 125000 | Eli | 120000 |

INNER JOIN is right here: someone without a manager (Asha) can't earn more than one.

**Variations:**
- Managers with at least 3 direct reports: `SELECT ManagerId FROM Employees GROUP BY ManagerId HAVING COUNT(*) >= 3` → Asha (1) has 5 (Ben, Chen, Eli, Hana, Ivan).
- Employees who aren't managers: `WHERE NOT EXISTS (SELECT 1 FROM Employees r WHERE r.ManagerId = e.EmpId)` → Chen, Dia, Fay, Gus, Hana, Ivan.
- The whole chain above someone: a recursive CTE (section 4).

### 9.5 Running totals
```sql
CREATE TABLE Sales (SaleDate DATE PRIMARY KEY, Amount INT);
INSERT INTO Sales VALUES
('2026-01-01',100),('2026-01-02',50),('2026-01-03',200),('2026-01-04',25);

SELECT SaleDate, Amount,
       SUM(Amount) OVER (ORDER BY SaleDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM Sales;
```
| SaleDate | Amount | RunningTotal |
|---|---|---|
| 2026-01-01 | 100 | 100 |
| 2026-01-02 | 50 | 150 |
| 2026-01-03 | 200 | 350 |
| 2026-01-04 | 25 | 375 |

- **Per group** (a running total per customer or per month that restarts): add `PARTITION BY CustomerId` or `PARTITION BY YEAR(SaleDate), MONTH(SaleDate)`.
- **The old way** (before window functions), O(n²):
  ```sql
  SELECT s1.SaleDate, s1.Amount,
         (SELECT SUM(s2.Amount) FROM Sales s2 WHERE s2.SaleDate <= s1.SaleDate) AS RunningTotal
  FROM Sales s1;
  ```
- Running **count**, **max so far**, **moving average**: the same pattern with `COUNT`, `MAX`, `AVG` and a frame.

### 9.6 Consecutive days, and gaps and islands
```sql
CREATE TABLE Logins (UserId INT, LoginDate DATE);
INSERT INTO Logins VALUES
(1,'2026-01-01'),(1,'2026-01-02'),(1,'2026-01-03'),
(1,'2026-01-05'),(1,'2026-01-06'),
(1,'2026-01-09');
```

**The problem:** find each unbroken run of days (an **island**) and the missing stretches between them (the **gaps**). Expected islands: Jan 1–3 (3 days), Jan 5–6 (2 days), Jan 9 (1 day). Gaps: Jan 4, and Jan 7–8.

**The trick for islands: date minus row number.** Number the dates in order. Within an unbroken run, the date and the row number both go up by 1 each step, so `date − row_number` stays **constant**. When there's a gap, the date jumps but the row number doesn't, so the difference changes. That constant is the island's id.

| LoginDate | rn | LoginDate − rn days (grp) |
|---|---|---|
| 2026-01-01 | 1 | 2025-12-31 |
| 2026-01-02 | 2 | 2025-12-31 |
| 2026-01-03 | 3 | 2025-12-31 |
| 2026-01-05 | 4 | **2026-01-01** |
| 2026-01-06 | 5 | 2026-01-01 |
| 2026-01-09 | 6 | **2026-01-03** |

**In plain words:** imagine people standing in a queue numbered 1, 2, 3, wearing shirts with dates. If no date is missing, "shirt date minus queue number" is the same for everyone. Each time a date is skipped, that number shifts, and a new group starts.

```sql
WITH Numbered AS (
  SELECT UserId, LoginDate,
         DATEADD(DAY, -ROW_NUMBER() OVER (PARTITION BY UserId ORDER BY LoginDate), LoginDate) AS grp
  FROM (SELECT DISTINCT UserId, LoginDate FROM Logins) d     -- two logins on one day would break the trick
)
SELECT UserId, MIN(LoginDate) AS StartDate, MAX(LoginDate) AS EndDate, COUNT(*) AS Days
FROM Numbered
GROUP BY UserId, grp
ORDER BY UserId, StartDate;
```
| UserId | StartDate | EndDate | Days |
|---|---|---|---|
| 1 | 2026-01-01 | 2026-01-03 | 3 |
| 1 | 2026-01-05 | 2026-01-06 | 2 |
| 1 | 2026-01-09 | 2026-01-09 | 1 |

**Users who logged in on 3 or more consecutive days:** add `HAVING COUNT(*) >= 3` and select `DISTINCT UserId` → user 1.

For integers (ticket numbers, seat numbers), it's simpler: `Id - ROW_NUMBER() OVER (ORDER BY Id)`. PostgreSQL: `login_date - (ROW_NUMBER() OVER (...))::int`. MySQL: `DATE_SUB(login_date, INTERVAL rn DAY)`.

**Gaps with LEAD:** compare each date with the next one; if they're more than 1 day apart, there's a gap between them.
```sql
SELECT UserId,
       DATEADD(DAY, 1, LoginDate) AS GapStart,
       DATEADD(DAY, -1, NextDate) AS GapEnd
FROM (
  SELECT UserId, LoginDate,
         LEAD(LoginDate) OVER (PARTITION BY UserId ORDER BY LoginDate) AS NextDate
  FROM Logins
) x
WHERE DATEDIFF(DAY, LoginDate, NextDate) > 1;
```
| UserId | GapStart | GapEnd |
|---|---|---|
| 1 | 2026-01-04 | 2026-01-04 |
| 1 | 2026-01-07 | 2026-01-08 |

**Another way to get islands (start flags):** mark a row as the start of an island when the previous date isn't yesterday, then a running `SUM` of the flags numbers the islands:
```sql
SELECT *, SUM(IsStart) OVER (PARTITION BY UserId ORDER BY LoginDate ROWS UNBOUNDED PRECEDING) AS IslandNo
FROM (
  SELECT UserId, LoginDate,
         CASE WHEN DATEDIFF(DAY, LAG(LoginDate) OVER (PARTITION BY UserId ORDER BY LoginDate), LoginDate) = 1
              THEN 0 ELSE 1 END AS IsStart
  FROM Logins
) x;
```
This version generalises to "a new session starts after 30 minutes of inactivity" (sessionization), where the minus-row-number trick doesn't work.

### 9.7 Pivot (rows to columns) and unpivot
```sql
CREATE TABLE RegionSales (Region VARCHAR(10), Qtr CHAR(2), Amount INT);
INSERT INTO RegionSales VALUES
('North','Q1',100),('North','Q2',150),('South','Q1',80),('South','Q2',120),('North','Q1',50);
```
Wanted:

| Region | Q1 | Q2 |
|---|---|---|
| North | 150 | 150 |
| South | 80 | 120 |

**Way 1: conditional aggregation (works in every database; the one to know)**
```sql
SELECT Region,
       SUM(CASE WHEN Qtr = 'Q1' THEN Amount ELSE 0 END) AS Q1,
       SUM(CASE WHEN Qtr = 'Q2' THEN Amount ELSE 0 END) AS Q2
FROM RegionSales
GROUP BY Region;
```
It's flexible: each column can have its own aggregate or condition, and you can add totals. Leave out the `ELSE` if you want NULL rather than 0 for "no data". PostgreSQL also has `SUM(Amount) FILTER (WHERE Qtr = 'Q1')`.

**Way 2: SQL Server's PIVOT operator**
```sql
SELECT Region, [Q1], [Q2]
FROM (SELECT Region, Qtr, Amount FROM RegionSales) src
PIVOT (SUM(Amount) FOR Qtr IN ([Q1], [Q2])) p;
```
Trap: PIVOT implicitly groups by **every** column of the source that isn't the pivoted one or the aggregated one. That's why the source is narrowed to exactly three columns in a derived table first. An extra column (an Id, say) would give one row per Id.

**Dynamic pivot** (column values not known in advance): build the column list with `STRING_AGG(QUOTENAME(Qtr), ',')` and run it with `sp_executesql`. `QUOTENAME` protects against SQL injection through the values.

**Unpivot (columns to rows):** the `CROSS APPLY (VALUES ...)` trick is clearer than the UNPIVOT operator and keeps NULLs:
```sql
SELECT p.Region, v.Qtr, v.Amount
FROM PivotedSales p
CROSS APPLY (VALUES ('Q1', p.Q1), ('Q2', p.Q2)) v(Qtr, Amount);
```
PostgreSQL: `CROSS JOIN LATERAL (VALUES ...)` or `unnest`.

### 9.8 Second highest salary per department
```sql
WITH Ranked AS (
  SELECT DeptId, Name, Salary,
         DENSE_RANK() OVER (PARTITION BY DeptId ORDER BY Salary DESC) AS dr
  FROM Employees
)
SELECT DeptId, Name, Salary
FROM Ranked
WHERE dr = 2;
```
| DeptId | Name | Salary |
|---|---|---|
| 10 | Ben | 90000 |
| 10 | Chen | 90000 |
| 20 | Eli | 120000 |

HR has only one person, so it doesn't appear. **To list every department, with NULL when there's no second salary**, start from Departments (with the same `Ranked` CTE):
```sql
SELECT d.DeptName, r.Salary AS SecondHighest
FROM Departments d
LEFT JOIN (SELECT DISTINCT DeptId, Salary FROM Ranked WHERE dr = 2) r ON r.DeptId = d.DeptId;
```
Engineering 90000, Sales 120000, HR NULL, Legal NULL.

The no-window-function version:
```sql
SELECT DeptId, MAX(Salary) AS SecondHighest
FROM Employees e
WHERE Salary < (SELECT MAX(Salary) FROM Employees i WHERE i.DeptId = e.DeptId)
GROUP BY DeptId;   -- 10 → 90000, 20 → 120000
```

### 9.9 Departments with no employees
Covered in section 1 (anti-join). The answer is **Legal**, and the recommended form is:
```sql
SELECT d.DeptId, d.DeptName
FROM Departments d
WHERE NOT EXISTS (SELECT 1 FROM Employees e WHERE e.DeptId = d.DeptId);
```
Mention the `NOT IN` + NULL trap (Ivan's NULL `DeptId` makes `NOT IN` return nothing), and the `COUNT(*)` vs `COUNT(e.EmpId)` trap when showing headcounts with zeros.

The mirror question, **employees with no department**: `SELECT Name FROM Employees WHERE DeptId IS NULL` → Ivan. (The FK guarantees no employee points at a department that doesn't exist. Without the FK, also check `NOT EXISTS` in Departments.)

### 9.10 Cumulative percentages (and the 80/20 question)
```sql
CREATE TABLE ProductSales (Product CHAR(1), Revenue INT);
INSERT INTO ProductSales VALUES ('A',500),('B',300),('C',120),('D',80);

SELECT Product, Revenue,
       CAST(100.0 * Revenue / SUM(Revenue) OVER () AS DECIMAL(5,2)) AS PctOfTotal,
       CAST(100.0 * SUM(Revenue) OVER (ORDER BY Revenue DESC ROWS UNBOUNDED PRECEDING)
                  / SUM(Revenue) OVER () AS DECIMAL(5,2))          AS CumulativePct
FROM ProductSales
ORDER BY Revenue DESC;
```
| Product | Revenue | PctOfTotal | CumulativePct |
|---|---|---|---|
| A | 500 | 50.00 | 50.00 |
| B | 300 | 30.00 | 80.00 |
| C | 120 | 12.00 | 92.00 |
| D | 80 | 8.00 | 100.00 |

**"Which products make up the top 80% of revenue?"** (Pareto): wrap it and keep `CumulativePct <= 80` → A and B. (Some define it as "until you cross 80%", which also includes the row that crosses: compare the *previous* cumulative value with `< 80`.)

Notes:
- `100.0 *` forces decimal division. In SQL Server `300 / 1000` is integer division and gives **0**.
- `SUM(...) OVER ()` with an empty `OVER` is the grand total.
- `CUME_DIST()` and `PERCENT_RANK()` give the **position** as a fraction (what share of rows are at or below this one), which is a different question from the share of the **value**.

### 9.11 Month-over-month change with LAG
```sql
CREATE TABLE MonthlyRevenue (MonthStart DATE PRIMARY KEY, Revenue INT);
INSERT INTO MonthlyRevenue VALUES
('2026-01-01',1000),('2026-02-01',1200),('2026-03-01',900),('2026-04-01',900);

SELECT MonthStart, Revenue,
       LAG(Revenue) OVER (ORDER BY MonthStart) AS PrevRevenue,
       Revenue - LAG(Revenue) OVER (ORDER BY MonthStart) AS Change,
       CAST(100.0 * (Revenue - LAG(Revenue) OVER (ORDER BY MonthStart))
            / NULLIF(LAG(Revenue) OVER (ORDER BY MonthStart), 0) AS DECIMAL(6,2)) AS ChangePct
FROM MonthlyRevenue;
```
| MonthStart | Revenue | PrevRevenue | Change | ChangePct |
|---|---|---|---|---|
| 2026-01-01 | 1000 | NULL | NULL | NULL |
| 2026-02-01 | 1200 | 1000 | 200 | 20.00 |
| 2026-03-01 | 900 | 1200 | -300 | -25.00 |
| 2026-04-01 | 900 | 900 | 0 | 0.00 |

- `NULLIF(prev, 0)` avoids a divide-by-zero error: dividing by NULL gives NULL instead.
- **Starting from raw orders**, aggregate first, then apply LAG to the monthly totals:
  ```sql
  WITH M AS (
    SELECT DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1) AS MonthStart, SUM(Amount) AS Revenue
    FROM Orders
    GROUP BY DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1)
  )
  SELECT MonthStart, Revenue, LAG(Revenue) OVER (ORDER BY MonthStart) AS PrevRevenue FROM M;
  ```
  (PostgreSQL: `date_trunc('month', order_date)`. MySQL: `DATE_FORMAT(order_date, '%Y-%m-01')`.)
- **Trap: missing months.** LAG gives the previous **row**, not the previous **month**. If March has no orders, April is compared with February. Fix: LEFT JOIN the monthly totals onto a calendar of months (recursive CTE or calendar table) and use `COALESCE(Revenue, 0)`.
- **Year-over-year:** `LAG(Revenue, 12)` on complete monthly data, or join each month to the same month a year earlier.

### 9.12 Median
The salaries in order: 50000, 60000, 70000, 80000, **90000**, 90000, 120000, 125000, 150000. Nine values, so the median is the 5th: **90000**. With an even count, it's the average of the two middle values (the median of 10, 20, 30, 40 is 25).

**Way 1: PERCENTILE_CONT** (SQL Server 2012+). In SQL Server it's **only a window function**, so you need `DISTINCT` to get one row:
```sql
SELECT DISTINCT
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary) OVER () AS Median
FROM Employees;   -- 90000

-- per department:
SELECT DISTINCT DeptId,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary) OVER (PARTITION BY DeptId) AS Median
FROM Employees;
```
| DeptId | Median |
|---|---|
| NULL | 50000 |
| 10 | 90000 |
| 20 | 120000 |
| 30 | 60000 |

(Engineering is 70000, 90000, 90000, 150000: the average of the two middle values, 90000 and 90000, is 90000.)

`PERCENTILE_CONT` interpolates, so it can return a value that isn't in the data (like 25). `PERCENTILE_DISC` returns an actual value from the data.

In **PostgreSQL** it's a normal aggregate: `SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY salary) FROM employees GROUP BY dept_id;`. **MySQL** has no built-in median; use Way 2.

**Way 2: ROW_NUMBER and COUNT (works everywhere with window functions)**
```sql
WITH Ordered AS (
  SELECT Salary,
         ROW_NUMBER() OVER (ORDER BY Salary) AS rn,
         COUNT(*)     OVER ()                AS cnt
  FROM Employees
)
SELECT AVG(Salary * 1.0) AS Median
FROM Ordered
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2);   -- 90000
```
With integer division: for cnt = 9, both expressions are 5 (one middle row). For cnt = 4, they're 2 and 3 (the two middle rows, averaged). Add `PARTITION BY` to both window functions (and `GROUP BY` the partition column outside) for a median per group.

### Tricky questions

**Q1. "Find the highest-paid employee in each department" with `GROUP BY DeptId` and `MAX(Salary)`. How do you get the name too?** You can't select `Name` with that GROUP BY (it isn't grouped). Either join the aggregate back (`JOIN (SELECT DeptId, MAX(Salary) AS m FROM Employees GROUP BY DeptId) x ON e.DeptId = x.DeptId AND e.Salary = x.m`, which returns all tied people) or use `ROW_NUMBER`/`RANK` partitioned by department.

**Q2. Why DENSE_RANK and not ROW_NUMBER for "Nth highest salary"?** The question means the Nth highest **distinct** salary. With ties, ROW_NUMBER counts the same salary twice.

**Q3. A gaps-and-islands query gives wrong islands. What did you forget?** Duplicates. Two logins on the same day give two row numbers for one date and break the "date minus row number" constant. Take `DISTINCT` dates first.

**Q4. How do you find the last 3 orders for every customer efficiently on a huge table?** `ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY OrderDate DESC)` with an index on `(CustomerId, OrderDate DESC)`, or `CROSS APPLY (SELECT TOP 3 ...)`, which can seek each customer and read only 3 rows instead of numbering every order.

**Q5. How do you compute the percentage of total without a window function?** Cross join to the total: `SELECT p.Product, 100.0 * p.Revenue / t.Total FROM ProductSales p CROSS JOIN (SELECT SUM(Revenue) AS Total FROM ProductSales) t`.

**Q6. What does `SELECT 7 / 2, 7 / 2.0, 7 % 2` return in SQL Server?** `3`, `3.500000`, `1`. Integer divided by integer is integer division. PostgreSQL also truncates for integers; MySQL's `/` returns a decimal (3.5000) and uses `DIV` for integer division.

**Q7. Swap every 'M' to 'F' and 'F' to 'M' in one statement.** `UPDATE People SET Gender = CASE Gender WHEN 'M' THEN 'F' WHEN 'F' THEN 'M' ELSE Gender END;` Each row's new value is computed from its old value, so nothing flips twice.

**Q8. Delete duplicates but keep the most complete row (the one with the fewest NULLs).** Order the ROW_NUMBER by a completeness score: `ORDER BY (CASE WHEN Phone IS NULL THEN 1 ELSE 0 END + CASE WHEN Address IS NULL THEN 1 ELSE 0 END), Id`.

---
