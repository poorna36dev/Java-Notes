# Chapter 4: MySQL Architecture and Storage Engines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand MySQL's internal architecture, query execution pipeline, InnoDB storage engine internals, and the Buffer Pool |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapters 1–3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.1 — Core Idea

MySQL is not a single monolithic program — it's a **layered architecture** with a connection layer, a query processing layer, and a **pluggable storage engine** layer. Understanding this architecture explains why certain queries are fast, why others are slow, and how to fix performance problems.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.2 — Why Understanding Internals Matters

A backend engineer who doesn't understand database internals will:
- Write queries that accidentally bypass indexes
- Configure connection pools incorrectly
- Not understand why "the same query" is slow sometimes
- Fail to diagnose production database outages

Understanding how MySQL **thinks** lets you **predict** performance before you deploy.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.3 — MySQL Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                            │
│  Java App (JDBC) → MySQL Connector → TCP/IP or Socket     │
├────────────────────────────────────────────────────────────┤
│                    SERVER LAYER                            │
│                                                            │
│  ┌──────────────┐  ┌───────────────┐  ┌────────────────┐  │
│  │ Connection   │  │    Query      │  │    Query       │  │
│  │ Manager      │  │    Cache*     │  │    Parser      │  │
│  │ (Thread Pool)│  │  (*removed 8) │  │                │  │
│  └──────┬───────┘  └───────────────┘  └───────┬────────┘  │
│         │                                     │            │
│         ▼                                     ▼            │
│  ┌──────────────┐                    ┌────────────────┐    │
│  │ Auth &       │                    │   Optimizer    │    │
│  │ Security     │                    │  (Cost-based)  │    │
│  └──────────────┘                    └───────┬────────┘    │
│                                              │             │
│                                              ▼             │
│                                     ┌────────────────┐     │
│                                     │  Executor      │     │
│                                     └───────┬────────┘     │
├─────────────────────────────────────────────┼──────────────┤
│                    STORAGE ENGINE LAYER      │              │
│                                              ▼              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  InnoDB  │  │  MyISAM  │  │ Memory   │  │ Archive  │   │
│  │(default) │  │ (legacy) │  │ (temp)   │  │ (logs)   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
├────────────────────────────────────────────────────────────┤
│                    FILE SYSTEM                              │
│  .frm (table def) │ .ibd (InnoDB data+index) │ redo log   │
└────────────────────────────────────────────────────────────┘
```

### Query Execution Pipeline

```
SQL Query: SELECT * FROM users WHERE email = 'alice@mail.com'
    │
    ▼
1. CONNECTION MANAGER
   • Authenticate client (user/password)
   • Assign thread from thread pool
    │
    ▼
2. PARSER
   • Lexical analysis → tokenize SQL
   • Syntax analysis → build parse tree
   • Validate table/column names exist
    │
    ▼
3. OPTIMIZER (cost-based)
   • Analyze possible execution plans
   • Check available indexes
   • Estimate row counts and I/O cost
   • Choose cheapest plan
   │
   │  Plan A: Full table scan → read 1M rows → $$$
   │  Plan B: Use idx_email → read 1 row → $
   │  Winner: Plan B ✓
    │
    ▼
4. EXECUTOR
   • Execute chosen plan
   • Call storage engine API
    │
    ▼
5. STORAGE ENGINE (InnoDB)
   • Check Buffer Pool (in-memory cache)
   • If not cached, read from disk (.ibd file)
   • Return rows to executor
    │
    ▼
6. RESULT → sent back to client
```

> **💡 CORE INSIGHT**
> The **optimizer** is the brain of MySQL. It decides whether to use an index, which index, what join order, etc. Understanding how the optimizer thinks (cost-based estimation) helps you write queries and create indexes that guide it to fast plans.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.4 — InnoDB: The Default Storage Engine

InnoDB is the default and most important storage engine. It provides:

| Feature | InnoDB | MyISAM (legacy) |
|---------|--------|-----------------|
| Transactions | ✅ ACID | ❌ No |
| Row-level locking | ✅ Yes | ❌ Table-level only |
| Foreign keys | ✅ Yes | ❌ No |
| Crash recovery | ✅ Redo log | ❌ Manual repair |
| MVCC | ✅ Yes | ❌ No |
| Full-text search | ✅ (since 5.6) | ✅ Yes |

> **🏭 PRODUCTION NOTE**
> **Always use InnoDB.** There is no good reason to use MyISAM in modern MySQL. InnoDB provides transactions, row-level locking, crash recovery, and MVCC — all essential for backend services.

### InnoDB Architecture

```
┌───────────────────────────────────────────────────────┐
│                  InnoDB ENGINE                        │
├───────────────────────────────────────────────────────┤
│                                                       │
│  IN-MEMORY STRUCTURES:                                │
│  ┌─────────────────────────────────────────────────┐  │
│  │              BUFFER POOL                        │  │
│  │  ┌─────────┐  ┌───────────┐  ┌──────────────┐  │  │
│  │  │ Data    │  │  Index    │  │  Change      │  │  │
│  │  │ Pages   │  │  Pages    │  │  Buffer      │  │  │
│  │  └─────────┘  └───────────┘  └──────────────┘  │  │
│  │  ┌─────────────────┐  ┌──────────────────────┐ │  │
│  │  │  Undo Logs      │  │  Adaptive Hash Index │ │  │
│  │  └─────────────────┘  └──────────────────────┘ │  │
│  └─────────────────────────────────────────────────┘  │
│  ┌───────────────┐  ┌───────────────────────────┐     │
│  │  Log Buffer   │  │  Lock Manager             │     │
│  └───────────────┘  └───────────────────────────┘     │
│                                                       │
│  ON-DISK STRUCTURES:                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │  Tablespace  │  │  Redo Log    │  │  Undo      │  │
│  │  (.ibd)      │  │  (WAL)       │  │  Tablespace│  │
│  │  data+index  │  │  crash       │  │            │  │
│  │  in B+Tree   │  │  recovery    │  │            │  │
│  └──────────────┘  └──────────────┘  └────────────┘  │
└───────────────────────────────────────────────────────┘
```

### The Buffer Pool

The Buffer Pool is InnoDB's most critical component — an **in-memory cache** of data and index pages.

```
Query: SELECT * FROM users WHERE id = 42
    │
    ▼
┌─────────────────────────────────┐
│  Is page containing id=42      │
│  in the Buffer Pool?           │
├───────────┬─────────────────────┤
│   YES     │        NO           │
│   ▼       │        ▼           │
│ Read from │  Read from disk    │
│ memory    │  Load into Buffer  │
│ (fast!)   │  Pool (slow)       │
│           │  Then read from    │
│           │  memory            │
└───────────┴─────────────────────┘

Hit ratio target: 99%+
A cold Buffer Pool → many disk reads → slow queries
A warm Buffer Pool → most reads from RAM → fast queries
```

> **🏭 PRODUCTION NOTE**
> **Set `innodb_buffer_pool_size` to 70-80% of available RAM** on a dedicated database server. This is the single most impactful MySQL configuration setting. If your database is 50GB and your server has 64GB RAM, set the buffer pool to ~50GB — the entire database fits in memory.
> ```
> innodb_buffer_pool_size = 50G
> ```

### Write-Ahead Logging (WAL)

InnoDB doesn't write changes directly to data files (too slow, risk of corruption). Instead:

```
1. Write change to REDO LOG (sequential write — fast!)
2. Modify page in BUFFER POOL (in-memory — fast!)
3. Page is now "dirty" (memory ≠ disk)
4. Background thread flushes dirty pages to disk (eventually)

If crash before flush:
→ On restart, replay REDO LOG → recover changes ✓
```

```
┌──────────────────────────────────────────────┐
│          WRITE PATH (WAL)                    │
├──────────────────────────────────────────────┤
│                                              │
│  UPDATE users SET name = 'Bob' WHERE id = 1  │
│       │                                      │
│       ▼                                      │
│  1. Write to Redo Log Buffer (memory)        │
│       │                                      │
│       ▼                                      │
│  2. Flush Redo Log to disk (fsync)           │
│     → COMMITTED (durable!) ✓                 │
│       │                                      │
│       ▼                                      │
│  3. Update page in Buffer Pool (memory)      │
│     → Page is now "dirty"                    │
│       │                                      │
│       ▼ (later, asynchronously)              │
│  4. Checkpoint: flush dirty page to .ibd     │
│                                              │
│  If crash after step 2 but before step 4:    │
│  → Redo log replayed on restart → no loss    │
└──────────────────────────────────────────────┘
```

> **💡 CORE INSIGHT**
> WAL is why InnoDB can guarantee **durability** without writing to the data file on every commit. Sequential writes to the redo log are much faster than random writes to data files. The same principle is used by virtually every database: PostgreSQL, Oracle, SQL Server, even filesystems (ext4 journal).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.5 — Data Storage: How InnoDB Organizes Data

### Clustered Index (Primary Key)

InnoDB stores data **sorted by primary key** in a B+ Tree. The table data IS the primary key index.

```
B+ Tree (Clustered Index on PK):

                    [30]
                   /    \
              [10,20]   [40,50]
              /  |  \    /  |  \
           [10][20][30][40][50][60]  ← LEAF NODES contain FULL ROW DATA
            │    │    │    │    │
            ▼    ▼    ▼    ▼    ▼
          Row  Row  Row  Row  Row
          data data data data data

Leaf nodes are DOUBLY LINKED for range scans:
[10] ↔ [20] ↔ [30] ↔ [40] ↔ [50] ↔ [60]
```

### Secondary Index

Secondary indexes store the **indexed column + primary key**. To get full row data, InnoDB must look up the primary key in the clustered index.

```
Secondary Index on email:

B+ Tree:
                ["d"]
               /     \
       ["a","c"]     ["f","m"]
        /    \        /    \
  ["alice"] ["carol"]["frank"]["maria"]
      │        │        │        │
      ▼        ▼        ▼        ▼
   PK=1     PK=3     PK=5     PK=2    ← stores PRIMARY KEY

To get full row: Secondary Index → PK → Clustered Index → Row Data
This is called a "BOOKMARK LOOKUP" or "INDEX LOOKUP"
```

> **🎯 INTERVIEW TIP**
> *"Why does InnoDB recommend auto-increment primary keys?"*
> Because the clustered index stores data in PK order. Sequential auto-increment IDs mean new rows always go to the END of the B+ Tree — no page splits, no rebalancing. Random UUIDs as PKs cause random inserts across the tree, splitting pages and fragmenting data.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.6 — EXPLAIN: Understanding Query Plans

`EXPLAIN` shows how MySQL will execute your query:

```sql
EXPLAIN SELECT * FROM employees WHERE dept_id = 10;
```

```
+----+-------------+-----------+------+---------------+----------+---------+-------+------+----------+
| id | select_type | table     | type | possible_keys | key      | key_len | ref   | rows | Extra    |
+----+-------------+-----------+------+---------------+----------+---------+-------+------+----------+
|  1 | SIMPLE      | employees | ref  | idx_dept_id   | idx_dept | 9       | const |   42 |          |
+----+-------------+-----------+------+---------------+----------+---------+-------+------+----------+
```

### Key EXPLAIN Columns

| Column | Meaning | What to Look For |
|--------|---------|-----------------|
| `type` | Access type | `ALL` = bad (full scan); `ref`/`range` = good; `const` = best |
| `key` | Index used | NULL = no index used → add one |
| `rows` | Estimated rows scanned | Lower is better |
| `Extra` | Additional info | `Using index` = good; `Using filesort` = may be slow |

### Access Types (best to worst)

```
const    → PK or unique index lookup (1 row)
eq_ref   → Join using PK/unique index
ref      → Non-unique index lookup
range    → Index range scan (BETWEEN, <, >)
index    → Full index scan (reads whole index)
ALL      → FULL TABLE SCAN ← AVOID THIS
```

> **⚠️ WARNING**
> If EXPLAIN shows `type: ALL` on a large table, your query is doing a **full table scan** — reading every row. This is almost always a missing index. Fix it before deploying to production.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.7 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Using MyISAM | No transactions, no FK, table-level locks | Always use InnoDB |
| Not configuring buffer pool size | Default is too small (128MB) | Set to 70-80% of RAM |
| UUID primary keys | Random inserts fragment B+ Tree | Auto-increment BIGINT |
| Not using EXPLAIN | Deploying slow queries blind | EXPLAIN every query before production |
| Ignoring slow query log | Unknown performance bottlenecks | Enable and monitor slow_query_log |
| Too many indexes | Slows writes, wastes memory | Index only queried columns |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.8 — Interview Questions

1. Describe MySQL's architecture layers.
2. What is a storage engine? Why is InnoDB the default?
3. What is the Buffer Pool? Why is it important?
4. What is Write-Ahead Logging (WAL)? How does it enable crash recovery?
5. What is the difference between a clustered index and a secondary index?
6. Why does InnoDB recommend auto-increment primary keys?
7. What is a page in InnoDB? What is the default page size?
8. How does EXPLAIN work? What are the key columns to analyze?
9. What does `type: ALL` in EXPLAIN mean? How do you fix it?
10. What is the redo log? What is the undo log?
11. What is a dirty page? When does it get flushed to disk?
12. What is the difference between InnoDB and MyISAM?
13. What is the change buffer in InnoDB?
14. What is the adaptive hash index?
15. How should you size the Buffer Pool in production?
16. What is MVCC and how does InnoDB implement it?
17. What is the doublewrite buffer? Why does InnoDB need it?
18. What is a page split? When does it happen?
19. What is the slow query log? How do you use it?
20. How would you diagnose a slow query in production?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

MySQL has three layers: connection management, query processing (parser + optimizer + executor), and pluggable storage engines. InnoDB is the default engine providing ACID transactions, row-level locking, MVCC, and crash recovery via WAL. The Buffer Pool caches data/index pages in memory. InnoDB stores data in a B+ Tree clustered by primary key, with secondary indexes pointing back to the PK. EXPLAIN reveals the query plan and is essential for performance analysis.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. MySQL has 3 layers: Connection, Server (parser/optimizer/executor), Storage Engine
2. InnoDB is the default and only recommended storage engine
3. Buffer Pool: in-memory cache of data and index pages — most critical setting
4. Set innodb_buffer_pool_size to 70-80% of available RAM
5. WAL: changes written to redo log first, then flushed to data files later
6. Crash recovery: replay redo log on restart
7. Clustered index = data stored sorted by PK in B+ Tree
8. Secondary index stores indexed column + PK (requires bookmark lookup for full row)
9. Auto-increment PKs → sequential inserts → no page splits
10. UUID PKs → random inserts → page splits, fragmentation
11. EXPLAIN shows the query execution plan
12. type: ALL = full table scan → likely missing index
13. type: const/ref/range = good — using an index
14. The optimizer is cost-based — estimates I/O and CPU costs
15. Redo log = crash recovery; Undo log = transaction rollback + MVCC
16. Dirty pages = modified in Buffer Pool but not yet on disk
17. Checkpoint = flushing dirty pages to disk
18. InnoDB page size = 16KB by default
19. Enable and monitor slow_query_log in production
20. Query cache was removed in MySQL 8.0

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What is the Buffer Pool? | InnoDB's in-memory cache for data and index pages |
| What is WAL? | Write-Ahead Logging: write to redo log before data files |
| Clustered vs secondary index? | Clustered stores full row sorted by PK; secondary stores column + PK |
| Why auto-increment > UUID for PK? | Sequential inserts avoid page splits and B+ Tree fragmentation |
| What does EXPLAIN type: ALL mean? | Full table scan — likely missing index |
| Buffer Pool sizing? | 70-80% of available RAM on dedicated DB server |
| What is a dirty page? | Page modified in memory but not yet flushed to disk |
| InnoDB vs MyISAM? | InnoDB: transactions, row locks, FK, crash recovery; MyISAM: none |
| What is the redo log? | Sequential log for crash recovery — replayed on restart |
| What does the optimizer do? | Chooses the cheapest execution plan based on cost estimation |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer treats MySQL internals as **operational knowledge, not academic curiosity**:

- *"Our Buffer Pool hit ratio dropped to 95% after the data grew — we need more RAM or to archive old data."*
- *"This query does a full table scan on a 10M row table. Let me check EXPLAIN and add the right index."*
- *"We use auto-increment BIGINT for all PKs. UUID PKs caused 3x write amplification from page splits."*

They think about the database as a **system with finite resources** — memory, disk I/O, CPU — and optimize based on understanding how those resources are used internally.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
