# Chapter 5: Indexing — How Databases Find Data Fast

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master B+ Tree indexes, composite indexes, covering indexes, index selectivity, and query optimization |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapters 1–4 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.1 — Core Idea

An index is a **data structure** that allows the database to find rows without scanning the entire table. Without indexes, every query is a full table scan. With the right indexes, the same query touches a handful of pages. Indexing is the single most impactful technique for database performance.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.2 — Why Indexes Exist

### The Problem

```
Table: users (1,000,000 rows)
Query: SELECT * FROM users WHERE email = 'alice@mail.com'

WITHOUT INDEX:
→ Full table scan: read ALL 1,000,000 rows
→ Compare each email
→ Time: ~seconds (disk I/O for every page)

WITH INDEX on email:
→ B+ Tree lookup: traverse 3-4 levels
→ Find exactly the right page
→ Time: ~milliseconds (3-4 page reads)
```

```
┌─────────────────────────────────────────┐
│     WITHOUT INDEX    vs    WITH INDEX   │
├─────────────────────────────────────────┤
│                                         │
│  Scan 1,000,000 rows      Traverse 3-4 │
│  ████████████████████      tree levels  │
│  ████████████████████            │      │
│  ████████████████████            │      │
│  ████████████████████            ▼      │
│  → found at row 847,293    → found!    │
│                                         │
│  Time: O(n)                Time: O(log n)│
│  ~2,000ms                  ~2ms         │
└─────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.3 — B+ Tree: The Index Data Structure

Almost all database indexes use **B+ Trees** (balanced tree where all data is in leaf nodes).

```
B+ Tree Index on 'last_name':

                          [Johnson]
                         /         \
              [Davis, Garcia]     [Miller, Smith, Wilson]
              /     |     \       /     |      |      \
          ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐
          │Adams ││Davis ││Garcia││Johnson││Miller││Smith │
          │Baker ││Evans ││Hill  ││King   ││Nelson││Taylor│
          │Chen  ││Fox   ││Ito   ││Lee    ││Patel ││Wang  │
          └──┬───┘└──┬───┘└──┬───┘└──┬───┘└──┬───┘└──┬───┘
             │       │       │       │       │       │
           ←─────── DOUBLY LINKED LEAF NODES ──────────→

Each leaf node contains:
  • Indexed column value (last_name)
  • Pointer to full row (PK for secondary index)

Properties:
  • Balanced: all leaf nodes at same depth
  • Sorted: enables range queries and ORDER BY
  • Linked: leaf nodes linked for sequential access
  • Fan-out: each node holds hundreds of keys (few levels)
```

### Why B+ Tree Specifically?

| Property | Why It Matters |
|----------|---------------|
| **Balanced** | Guaranteed O(log n) lookups — no worst case |
| **High fan-out** | Each node holds ~500 keys → 3-4 levels for millions of rows |
| **Sorted leaves** | Range queries (BETWEEN, <, >) traverse linked leaves efficiently |
| **Sequential access** | Linked leaf nodes enable full index scans without random I/O |
| **Disk-friendly** | Node size = page size (16KB) — one disk read per level |

**Capacity example:**
```
Fan-out ~500 keys per node:
Level 1: 1 node = 500 keys
Level 2: 500 nodes = 250,000 keys
Level 3: 250,000 nodes = 125,000,000 keys

→ 125 MILLION rows with only 3 levels!
→ Any lookup = 3 disk reads maximum
```

> **💡 CORE INSIGHT**
> A B+ Tree with 100 million rows needs only 3-4 levels. Each level is one page read. If the top 2 levels are cached in the Buffer Pool (they almost always are), a lookup requires only **1-2 disk reads**. This is why indexes are so powerful.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.4 — Types of Indexes

### Single-Column Index

```sql
CREATE INDEX idx_email ON users (email);
```

### Composite (Multi-Column) Index

```sql
CREATE INDEX idx_dept_salary ON employees (dept_id, salary);
```

**The Leftmost Prefix Rule:**

A composite index `(A, B, C)` can be used for queries on:
- ✅ `WHERE A = ?`
- ✅ `WHERE A = ? AND B = ?`
- ✅ `WHERE A = ? AND B = ? AND C = ?`
- ❌ `WHERE B = ?` (skips A — can't use index)
- ❌ `WHERE C = ?` (skips A and B)
- ❌ `WHERE B = ? AND C = ?` (skips A)

```
Composite Index (dept_id, salary, hire_date):

Think of it as a phone book sorted by:
  1st: Department
  2nd: Salary (within each department)
  3rd: Hire date (within each salary)

You CAN look up:
  • A department (fast)
  • A department + salary range (fast)
  • A department + salary + hire date (fast)

You CANNOT look up:
  • Just salary (would need to search ALL departments)
  • Just hire date (same problem)
```

> **🧠 MEMORY TRICK**
> Think of a composite index like a **phone book**: sorted by last name, then first name. You can quickly find all "Smiths" (first column). You can find "John Smith" (both columns). But you CANNOT quickly find all "Johns" (second column only) — you'd have to scan the entire book.

### Covering Index

A **covering index** contains ALL columns the query needs — the storage engine never reads the actual row data.

```sql
-- Query
SELECT dept_id, salary FROM employees WHERE dept_id = 10;

-- Covering index
CREATE INDEX idx_dept_salary ON employees (dept_id, salary);

-- EXPLAIN shows: Extra: Using index ← covering index!
-- No bookmark lookup needed — all data is IN the index
```

```
Normal Index Lookup:             Covering Index:
                                 
Index → PK → Clustered Index     Index → Done!
         ↑                       (all columns in index)
    Bookmark lookup               No extra I/O
    (extra disk read)
```

> **🏭 PRODUCTION NOTE**
> Covering indexes are one of the most powerful optimization techniques. If your query selects only columns that are in the index, InnoDB can satisfy the query entirely from the index without touching the clustered index. This can be 2-10x faster.

### Unique Index

```sql
CREATE UNIQUE INDEX idx_email ON users (email);
```
Enforces uniqueness AND serves as a fast lookup index.

### Prefix Index (for long strings)

```sql
-- Index only first 10 characters of a long column
CREATE INDEX idx_description ON products (description(10));
```

### Full-Text Index

```sql
CREATE FULLTEXT INDEX idx_content ON articles (title, body);

SELECT * FROM articles WHERE MATCH(title, body) AGAINST('database performance');
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.5 — Index Selectivity and Cardinality

**Selectivity** = how many distinct values exist relative to total rows.

| Column | Distinct Values | Total Rows | Selectivity | Good Index? |
|--------|----------------|------------|-------------|-------------|
| `email` | 1,000,000 | 1,000,000 | 1.0 (unique) | ✅ Excellent |
| `last_name` | 50,000 | 1,000,000 | 0.05 | ✅ Good |
| `dept_id` | 10 | 1,000,000 | 0.00001 | ⚠️ Depends |
| `gender` | 2 | 1,000,000 | 0.000002 | ❌ Terrible |
| `is_active` | 2 | 1,000,000 | 0.000002 | ❌ Terrible |

**Rule:** High selectivity = good index candidate. Low selectivity (few distinct values) = poor index — the database may choose a full table scan instead because the index would return too many rows.

> **💡 CORE INSIGHT**
> An index on `gender` (M/F) returns ~50% of rows. At that point, reading the index AND doing bookmark lookups for 500K rows is **slower** than a simple full table scan. The optimizer knows this and will ignore the index.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.6 — When Indexes Are NOT Used

Indexes can exist but the optimizer may not use them:

| Scenario | Why Index Skipped | Fix |
|----------|------------------|-----|
| `WHERE YEAR(hire_date) = 2026` | Function on indexed column | `WHERE hire_date BETWEEN '2026-01-01' AND '2026-12-31'` |
| `WHERE salary + 100 > 50000` | Expression on indexed column | `WHERE salary > 49900` |
| `WHERE name LIKE '%smith'` | Leading wildcard | `WHERE name LIKE 'smith%'` (if possible) |
| `WHERE dept_id != 10` | Negation scans most rows | Rethink query logic |
| Low selectivity column | Index returns too many rows | Don't index low-cardinality columns alone |
| Implicit type conversion | `WHERE phone = 1234567890` (phone is VARCHAR) | Match types: `WHERE phone = '1234567890'` |

> **⚠️ WARNING**
> **Never apply functions to indexed columns in WHERE clauses.** `WHERE YEAR(created_at) = 2026` cannot use an index on `created_at`. Rewrite as `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.7 — Index Design Strategy

### Step-by-Step Process

1. **Identify critical queries** — the 10-20 queries that run most frequently or are most time-sensitive
2. **Check EXPLAIN** for each — look for `type: ALL` (full scans)
3. **Add indexes based on WHERE, JOIN, ORDER BY columns**
4. **Prefer composite indexes** that serve multiple queries
5. **Put highest selectivity columns first** in composite indexes
6. **Check for covering index opportunities**
7. **Monitor with slow query log** — catch new slow queries over time

### Rules of Thumb

| Rule | Reason |
|------|--------|
| Always index foreign keys | JOINs without FK indexes are full scans |
| Index columns in WHERE clauses | Most obvious use case |
| Index columns in ORDER BY | Avoids filesort (in-memory sorting) |
| Index columns in GROUP BY | Avoids temporary tables |
| Don't over-index | Each index slows writes (INSERT/UPDATE/DELETE) |
| Drop unused indexes | Wastes memory and slows writes |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.8 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| No index on FK columns | JOINs become full table scans | Always index FKs |
| Functions on indexed columns in WHERE | Prevents index usage | Move function to the value side |
| Indexing every column | Slows writes, wastes RAM | Index only queried columns |
| Wrong column order in composite index | Leftmost prefix rule violated | Most selective / most filtered column first |
| Not checking EXPLAIN after adding index | Index might not be used | Always verify with EXPLAIN |
| `SELECT *` prevents covering index | Must read full row even when index has enough data | Select only needed columns |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.9 — Interview Questions

1. What is a B+ Tree? Why do databases use it instead of a binary search tree?
2. What is the difference between a clustered index and a secondary index?
3. Explain the leftmost prefix rule with an example.
4. What is a covering index? When is it beneficial?
5. What is index selectivity? Why does it matter?
6. Why would the optimizer choose a full table scan over an index?
7. What happens when you apply a function to an indexed column in WHERE?
8. How do you design indexes for a given set of queries?
9. What is a composite index? How do you order the columns?
10. What is the cost of too many indexes?
11. How does ORDER BY use indexes?
12. What is a prefix index? When would you use one?
13. How does a full-text index differ from a B+ Tree index?
14. What is a page split? Why do UUID primary keys cause more page splits?
15. How do you find unused indexes in MySQL?
16. What does `Using filesort` in EXPLAIN mean? Is it always bad?
17. What is an index merge? When does it happen?
18. How do you index for `WHERE A = ? ORDER BY B`?
19. What is cardinality in the context of indexes?
20. How would you optimize a slow query that does a full table scan?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Indexes are B+ Tree data structures that enable O(log n) lookups instead of O(n) table scans. Composite indexes follow the leftmost prefix rule. Covering indexes satisfy queries entirely from the index. High selectivity columns make good index candidates. Functions on indexed columns prevent index usage. Always index FK columns, verify with EXPLAIN, and balance read speed improvement against write overhead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. An index is a B+ Tree that maps column values to row locations
2. Without indexes, every query is a full table scan — O(n)
3. With indexes, queries are O(log n) — 3-4 page reads for millions of rows
4. B+ Tree: balanced, sorted, linked leaves, high fan-out, disk-friendly
5. Clustered index = data sorted by PK; secondary = column + PK pointer
6. Composite index (A,B,C) follows the leftmost prefix rule
7. Can use: (A), (A,B), (A,B,C). Cannot use: (B), (C), (B,C)
8. Covering index: all query columns in the index → no row lookup needed
9. EXPLAIN shows "Using index" for covering index queries
10. High selectivity = good index; low selectivity (gender, boolean) = bad index
11. Functions on indexed columns disable index: `YEAR(col)` → rewrite as range
12. Leading wildcards `LIKE '%text'` cannot use index
13. Implicit type conversion disables index (VARCHAR col compared to INT)
14. Always index foreign key columns — JOINs need them
15. Too many indexes slow writes (each INSERT/UPDATE/DELETE maintains all indexes)
16. Use EXPLAIN to verify index usage before deploying queries
17. Put highest selectivity column first in composite indexes
18. Prefix indexes reduce storage for long VARCHAR columns
19. Full-text indexes enable natural language search
20. Monitor slow query log to find missing indexes over time

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What data structure do indexes use? | B+ Tree — balanced, sorted, linked leaves |
| Leftmost prefix rule? | Composite index (A,B,C) only works for queries starting from A |
| What is a covering index? | Index that contains all columns a query needs — no row lookup |
| What is index selectivity? | Ratio of distinct values to total rows — higher is better |
| Why not index boolean columns? | Low selectivity — returns ~50% of rows, slower than table scan |
| Why avoid functions on indexed columns? | Prevents optimizer from using the index |
| Clustered vs secondary? | Clustered = full row in PK order; Secondary = column + PK pointer |
| What does EXPLAIN type: ALL mean? | Full table scan — likely missing an index |
| How many levels for 100M rows? | 3-4 levels (~500 keys per node) |
| Cost of too many indexes? | Slower writes, more memory, more disk space |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer treats indexes as a **surgical optimization tool**:

- *"I don't index blindly. I look at the top 20 queries by execution time, run EXPLAIN on each, and add indexes that eliminate full scans."*
- *"This composite index (dept_id, status, created_at) serves three of our most frequent queries. One index, three fast paths."*
- *"We had 15 indexes on the orders table. Six were never used. I dropped them — write throughput improved 20%."*

They balance **read performance gains against write overhead** and always validate with EXPLAIN.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
