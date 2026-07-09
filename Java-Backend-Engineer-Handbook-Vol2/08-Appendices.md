# Appendix A: Complete SQL & JDBC Cheat Sheet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## SQL: Data Definition Language (DDL)

```sql
-- Create Table
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    status ENUM('ACTIVE', 'INACTIVE') DEFAULT 'ACTIVE',
    price DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    dept_id BIGINT,
    FOREIGN KEY (dept_id) REFERENCES departments(id) ON DELETE SET NULL
);

-- Alter Table
ALTER TABLE users ADD COLUMN age INT;
ALTER TABLE users MODIFY COLUMN age TINYINT;
ALTER TABLE users DROP COLUMN age;
ALTER TABLE users ADD INDEX idx_status (status);
```

## SQL: Data Manipulation Language (DML)

```sql
-- Insert
INSERT INTO users (email, dept_id) VALUES ('a@mail.com', 10);
INSERT INTO users (email, dept_id) VALUES ('b@mail.com', 10), ('c@mail.com', 20);

-- Update
UPDATE users SET status = 'INACTIVE' WHERE last_login < '2025-01-01';

-- Delete
DELETE FROM users WHERE id = 5;

-- Select (Logical Execution Order)
SELECT dept_id, COUNT(*) as cnt        -- 6. Select columns
FROM users                             -- 1. Choose table
JOIN departments d ON dept_id = d.id   -- 2. Join tables
WHERE status = 'ACTIVE'                -- 3. Filter rows
GROUP BY dept_id                       -- 4. Group data
HAVING cnt > 5                         -- 5. Filter groups
ORDER BY cnt DESC                      -- 7. Sort
LIMIT 10 OFFSET 20;                    -- 8. Paginate
```

## Joins

```sql
-- INNER: Only matches
SELECT * FROM a INNER JOIN b ON a.id = b.a_id;

-- LEFT: All from A, matches from B
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id;

-- Find rows in A with NO match in B
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id WHERE b.id IS NULL;
```

## Window Functions

```sql
-- Row Number (1, 2, 3, 4)
ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC)

-- Rank (1, 1, 3, 4) - Leaves gaps
RANK() OVER (ORDER BY score DESC)

-- Dense Rank (1, 1, 2, 3) - No gaps
DENSE_RANK() OVER (ORDER BY score DESC)

-- Lag/Lead (Previous/Next value)
LAG(revenue, 1) OVER (ORDER BY month)
```

## Transactions & Locking

```sql
-- Basic Transaction
START TRANSACTION;
UPDATE ...
COMMIT; -- or ROLLBACK;

-- Pessimistic Locking (X-Lock)
SELECT * FROM inventory WHERE id = 1 FOR UPDATE;

-- Shared Locking (S-Lock)
SELECT * FROM config WHERE id = 1 FOR SHARE;
```

## Database Design & Normalization

| Concept | Rule | Goal |
|---------|------|------|
| **1NF** | Atomic values, unique rows | Eliminate repeating groups |
| **2NF** | 1NF + no partial dependency | Everything depends on whole PK |
| **3NF** | 2NF + no transitive dependency | Non-keys depend ONLY on PK |
| **Denorm** | Strategic redundancy | Speed up read queries |

## Indexing

| Index Type | Purpose | Syntax |
|------------|---------|--------|
| **Primary (Clustered)** | Sorts table data | `PRIMARY KEY (id)` |
| **Secondary** | Maps value → PK | `INDEX idx_name (col)` |
| **Unique** | Enforces uniqueness | `UNIQUE INDEX idx_email (email)` |
| **Composite** | Multi-column (leftmost rule) | `INDEX idx_comp (a, b)` |
| **Covering** | Contains all queried columns | N/A (depends on query) |

## JDBC Quick Reference

```java
// 1. Connection Pool (HikariCP)
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:mysql://localhost:3306/db");
config.setUsername("root");
config.setPassword("pass");
config.setMaximumPoolSize(10);
DataSource ds = new HikariDataSource(config);

// 2. Query Execution (PreparedStatement)
String sql = "SELECT id, name FROM users WHERE status = ?";
try (Connection conn = ds.getConnection();
     PreparedStatement pstmt = conn.prepareStatement(sql)) {
     
    pstmt.setString(1, "ACTIVE"); // Parameter binding (1-indexed)
    
    try (ResultSet rs = pstmt.executeQuery()) {
        while (rs.next()) {
            long id = rs.getLong("id");
            String name = rs.getString("name");
        }
    }
} // Resources auto-closed

// 3. Transactions
try (Connection conn = ds.getConnection()) {
    conn.setAutoCommit(false);
    try {
        // execute updates
        conn.commit();
    } catch (SQLException e) {
        conn.rollback();
        throw e;
    } finally {
        conn.setAutoCommit(true);
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix B: 100 Flashcards

## Relational Databases (1–15)

| # | Front | Back |
|---|-------|------|
| 1 | What is the relational model? | Data stored in tables with rows and columns, linked by keys |
| 2 | What does ACID stand for? | Atomicity, Consistency, Isolation, Durability |
| 3 | What is Atomicity? | Transaction is all-or-nothing (fully completes or rolls back) |
| 4 | What is Durability? | Committed data survives crashes (saved to disk/WAL) |
| 5 | Primary Key vs Foreign Key? | PK uniquely identifies a row; FK references a PK in another table |
| 6 | Surrogate vs Natural Key? | Surrogate = generated (ID); Natural = real-world (Email) |
| 7 | Why use surrogate keys? | Natural keys change or are recycled; surrogate keys are stable |
| 8 | RDBMS vs NoSQL? | RDBMS = structured, ACID, relations; NoSQL = scale, flexible schema |
| 9 | What is a junction table? | Resolves many-to-many relationships |
| 10 | What is polyglot persistence? | Using multiple DB types (e.g., MySQL + Redis) |
| 11 | What does ON DELETE CASCADE do? | Automatically deletes dependent rows when parent is deleted |
| 12 | What is a composite primary key? | Using multiple columns together as the primary key |
| 13 | Isolation (in ACID)? | Concurrent transactions don't see intermediate states |
| 14 | Consistency (in ACID)? | Data only moves between valid states (constraints maintained) |
| 15 | Who invented the relational model? | Edgar F. Codd (1970) |

## SQL (16–35)

| # | Front | Back |
|---|-------|------|
| 16 | SQL Logical Execution Order? | FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY |
| 17 | WHERE vs HAVING? | WHERE filters rows before grouping; HAVING filters groups |
| 18 | INNER JOIN? | Returns only rows with matches in both tables |
| 19 | LEFT JOIN? | Returns all from left table, plus matches from right |
| 20 | How to check for NULL? | `IS NULL` or `IS NOT NULL` (Never `= NULL`) |
| 21 | UNION vs UNION ALL? | UNION removes duplicates (slow); UNION ALL keeps duplicates (fast) |
| 22 | DELETE vs TRUNCATE? | DELETE removes row-by-row (logged); TRUNCATE drops and recreates table |
| 23 | What is a Window Function? | Computes across related rows without collapsing them |
| 24 | ROW_NUMBER vs RANK? | ROW_NUMBER = unique; RANK = ties get same rank, leaves gaps |
| 25 | What is a Correlated Subquery? | Subquery that references the outer query (runs per row) |
| 26 | EXISTS vs IN? | EXISTS short-circuits (faster for large subqueries); IN builds full set |
| 27 | DDL vs DML? | DDL = Create/Alter/Drop; DML = Select/Insert/Update/Delete |
| 28 | What data type for money? | `DECIMAL` (never FLOAT/DOUBLE) |
| 29 | What is a CTE? | Common Table Expression (WITH clause) - temporary result set |
| 30 | How to find rows in A not in B? | `A LEFT JOIN B WHERE B.id IS NULL` |
| 31 | Why avoid SELECT *? | Fetches unused data; breaks if schema changes |
| 32 | What is a self-join? | Joining a table to itself (e.g., employee to manager) |
| 33 | What is keyset pagination? | Paginating using the last seen ID instead of OFFSET |
| 34 | Why is OFFSET bad for deep pages? | DB must scan and discard all preceding rows (O(n)) |
| 35 | DENSE_RANK? | Rank with no gaps for ties |

## Design & Normalization (36–50)

| # | Front | Back |
|---|-------|------|
| 36 | What is normalization? | Reducing data redundancy by splitting tables |
| 37 | Goal of 1NF? | Atomic values, unique rows |
| 38 | Goal of 2NF? | No partial dependency on a composite key |
| 39 | Goal of 3NF? | No transitive dependency (non-key → non-key) |
| 40 | "Key, Whole Key..." mnemonic? | "...Nothing But the Key" (1NF, 2NF, 3NF) |
| 41 | Update anomaly? | Updating duplicated data in one place but missing another |
| 42 | Insert anomaly? | Cannot insert data because parent entity doesn't exist |
| 43 | Why denormalize? | Introduce redundancy to speed up heavy read queries |
| 44 | Why snapshot prices in orders? | Prevents price changes from altering historical data |
| 45 | What is soft delete? | Flagging row as `is_active=false` instead of actual DELETE |
| 46 | Benefit of soft delete? | Preserves history and foreign key relationships |
| 47 | When to use ENUM? | For columns with a fixed, small set of valid values |
| 48 | Why add created_at/updated_at? | Critical for auditing, debugging, and data recovery |
| 49 | BCNF? | Boyce-Codd Normal Form: every determinant is a candidate key |
| 50 | Denormalization risk? | Data inconsistency (update anomalies return) |

## MySQL Internals (51–65)

| # | Front | Back |
|---|-------|------|
| 51 | What is the Buffer Pool? | InnoDB's in-memory cache for data and index pages |
| 52 | Buffer Pool sizing? | 70-80% of total RAM on a dedicated database server |
| 53 | What is WAL? | Write-Ahead Logging (Redo Log) for crash recovery |
| 54 | How does WAL work? | Sequential write to log first, async write to data file later |
| 55 | Clustered Index? | Table data is stored in the leaf nodes of the PK's B+ Tree |
| 56 | Secondary Index? | Leaf nodes contain indexed column + pointer to Primary Key |
| 57 | Bookmark Lookup? | Using secondary index PK pointer to fetch full row from clustered index |
| 58 | Why auto-increment for PK? | Sequential inserts prevent B+ Tree page splits/fragmentation |
| 59 | What is a Dirty Page? | Page modified in Buffer Pool but not yet written to disk |
| 60 | What does the Optimizer do? | Calculates cheapest execution plan based on index statistics |
| 61 | What does EXPLAIN type ALL mean? | Full table scan (bad!) |
| 62 | Redo Log vs Undo Log? | Redo = crash recovery; Undo = rollback & MVCC |
| 63 | InnoDB vs MyISAM? | InnoDB has transactions, FKs, row-locks; MyISAM does not |
| 64 | What is a page split? | B+ Tree node fills up and splits, causing overhead/fragmentation |
| 65 | Default InnoDB page size? | 16KB |

## Indexing (66–80)

| # | Front | Back |
|---|-------|------|
| 66 | What data structure is an index? | B+ Tree |
| 67 | Why B+ Tree? | Balanced, sorted, linked leaves, high fan-out (shallow tree) |
| 68 | What is a Covering Index? | Index contains all columns in SELECT (no bookmark lookup needed) |
| 69 | Leftmost Prefix Rule? | Composite index (A,B,C) only works if queries use A, or A,B |
| 70 | Selectivity? | Ratio of distinct values to total rows (higher = better index) |
| 71 | Why are functions on indexed columns bad? | E.g., `YEAR(date)` disables the index (must scan all) |
| 72 | Why avoid indexing boolean columns? | Low selectivity; optimizer will prefer table scan anyway |
| 73 | Cost of an index? | Slows down INSERT/UPDATE/DELETE; consumes disk/RAM |
| 74 | Always index what? | Foreign keys (to prevent full scans during JOINs) |
| 75 | How many reads for 100M row index? | Usually 3-4 (tree height) |
| 76 | Using filesort in EXPLAIN? | DB is sorting in memory/disk; fix by indexing the ORDER BY column |
| 77 | What is a Prefix Index? | Indexing only the first N chars of a long string |
| 78 | What is Index Merge? | Optimizer uses two separate indexes and merges the results |
| 79 | How to enforce uniqueness? | UNIQUE INDEX (faster than checking in app) |
| 80 | How to design composite index? | Most filtered/selective column first |

## Transactions & Concurrency (81–95)

| # | Front | Back |
|---|-------|------|
| 81 | Dirty Read? | Reading uncommitted data from another transaction |
| 82 | Non-Repeatable Read? | Reading same row twice, getting different data |
| 83 | Phantom Read? | Reading a range twice, getting different number of rows |
| 84 | READ COMMITTED? | Prevents dirty reads (Default in Postgres) |
| 85 | REPEATABLE READ? | Prevents non-repeatable reads (Default in MySQL/InnoDB) |
| 86 | What is MVCC? | Multi-Version Concurrency Control (readers don't block writers) |
| 87 | How MVCC works? | Keeps older row versions in Undo Log based on Transaction IDs |
| 88 | Lost Update? | Two Tx read old value, both update, one overwrites the other |
| 89 | Pessimistic Locking? | `SELECT ... FOR UPDATE` (DB lock, prevents lost updates) |
| 90 | Optimistic Locking? | `version` column (App check, fails if version changed) |
| 91 | Shared (S) Lock? | `FOR SHARE` - allows concurrent reads, blocks writes |
| 92 | Exclusive (X) Lock? | `FOR UPDATE` - blocks both reads and writes |
| 93 | Deadlock? | Tx A waits for B's lock; Tx B waits for A's lock |
| 94 | How to prevent deadlocks? | Always lock rows in consistent order; keep Tx short |
| 95 | Why disable autocommit? | To group multiple queries into one transaction |

## JDBC (96–100)

| # | Front | Back |
|---|-------|------|
| 96 | Statement vs PreparedStatement? | PreparedStatement uses binds, prevents SQL injection, caches plan |
| 97 | Why use a Connection Pool? | Connection setup is expensive; pooling reuses open TCP connections |
| 98 | HikariCP optimal size? | Small (10-20). `(Cores * 2) + Spindles`. |
| 99 | How to prevent connection leaks? | Always use `try-with-resources` |
| 100 | What is the DAO pattern? | Data Access Object: abstracts DB logic away from business logic |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix C: 50 Self-Test Questions

1. Why was the relational model a breakthrough compared to flat files?
2. Explain the four ACID properties with a bank transfer example.
3. Why are surrogate keys preferred over natural keys in production systems?
4. Write a query to find employees who do NOT belong to any department.
5. Explain the logical execution order of a SQL query.
6. What is the difference between `WHERE` and `HAVING`?
7. How does a Window Function differ from `GROUP BY`?
8. Explain the difference between `ROW_NUMBER`, `RANK`, and `DENSE_RANK`.
9. Write a query to find the 3rd highest salary using window functions.
10. What is 1NF, 2NF, and 3NF?
11. Give an example of an insert anomaly.
12. Why should you snapshot the `unit_price` in an `order_items` table?
13. Give a valid use case for denormalization.
14. Draw the MySQL Architecture layers. Where does the Optimizer sit?
15. What is the InnoDB Buffer Pool? Why is its size so critical?
16. Explain Write-Ahead Logging (WAL). How does it guarantee durability?
17. What is the difference between the Redo Log and the Undo Log?
18. Explain how a B+ Tree index works. Why is it used over a Hash Index?
19. What is a clustered index? How does it differ from a secondary index?
20. Why do UUID primary keys degrade InnoDB performance?
21. What is the leftmost prefix rule for composite indexes?
22. What is a covering index? How do you identify it in `EXPLAIN`?
23. Why does `WHERE YEAR(created_at) = 2026` bypass the index? Fix it.
24. Explain index selectivity. Give an example of a bad column to index.
25. What does `type: ALL` mean in MySQL EXPLAIN output?
26. Define Dirty Read, Non-Repeatable Read, and Phantom Read.
27. What are the four SQL isolation levels?
28. How does MVCC prevent readers from blocking writers?
29. Explain the "lost update" problem.
30. Implement Pessimistic Locking in SQL.
31. Implement Optimistic Locking using a version column.
32. What is a database deadlock? How does MySQL handle it?
33. How can a developer prevent deadlocks?
34. What is JDBC? Explain its architecture.
35. Write a raw JDBC method to fetch a user by ID using `try-with-resources`.
36. Why is `Statement` dangerous? How does `PreparedStatement` fix it?
37. What happens if you don't use a Connection Pool?
38. Explain why a connection pool size of 500 is likely worse than 20.
39. What is the DAO pattern?
40. How do you execute batch inserts in JDBC? What MySQL flag is required?
41. What happens if you forget to close a `ResultSet`?
42. Why should you wrap `SQLException` into an unchecked exception?
43. What is polyglot persistence? Give an example stack.
44. What is the difference between `DELETE` and `TRUNCATE`?
45. How do you implement efficient pagination for millions of rows?
46. What does `ON DELETE CASCADE` do? When is it dangerous?
47. How do you model a Many-to-Many relationship?
48. What is the default isolation level in MySQL?
49. What is an Exclusive (X) lock?
50. Why is making a REST API call inside a database transaction a terrible idea?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix D: Glossary

| Term | Definition |
|------|-----------|
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **B+ Tree** | Balanced tree data structure used for database indexes |
| **BCNF** | Boyce-Codd Normal Form; strict version of 3NF |
| **Bookmark Lookup** | Using secondary index to fetch full row from clustered index |
| **Buffer Pool** | InnoDB's memory cache for data and index pages |
| **Clustered Index** | Index that dictates physical sorting of table data (usually PK) |
| **Composite Index** | Index built on multiple columns |
| **Covering Index** | Index containing all columns required by a query |
| **DAO** | Data Access Object; design pattern for database abstraction |
| **DDL** | Data Definition Language (CREATE, ALTER, DROP) |
| **Deadlock** | Circular wait condition between transactions holding locks |
| **Denormalization** | Adding redundancy to a schema to improve read performance |
| **Dirty Read** | Reading uncommitted changes from another transaction |
| **DML** | Data Manipulation Language (SELECT, INSERT, UPDATE, DELETE) |
| **EXPLAIN** | Command that shows the query execution plan |
| **Foreign Key** | Column linking to primary key of another table |
| **HikariCP** | High-performance JDBC connection pool |
| **Index** | Data structure optimizing row retrieval speed |
| **InnoDB** | Default transactional storage engine in MySQL |
| **Isolation Level** | Setting determining visibility of concurrent transaction changes |
| **JDBC** | Java Database Connectivity API |
| **Junction Table** | Table resolving many-to-many relationships |
| **MVCC** | Multi-Version Concurrency Control |
| **Natural Key** | Primary key using real-world data (e.g., email, SSN) |
| **Normalization** | Structuring schema to eliminate data redundancy |
| **Optimistic Lock** | Concurrency control using version checking instead of DB locks |
| **Pessimistic Lock** | Concurrency control using DB locks (`FOR UPDATE`) |
| **PreparedStatement** | JDBC object for precompiled, parameterized SQL queries |
| **Primary Key** | Unique identifier for a table row |
| **Redo Log** | Write-Ahead Log used for crash recovery |
| **ResultSet** | Object representing database query results |
| **Selectivity** | Ratio of distinct index values to total rows |
| **SQL Injection** | Security vulnerability caused by unescaped input in SQL |
| **Surrogate Key** | System-generated primary key (e.g., auto-increment ID) |
| **Transaction** | Atomic unit of database work |
| **Undo Log** | Storage for old row versions used for rollback and MVCC |
| **WAL** | Write-Ahead Logging |
| **Window Function** | SQL function calculating across related rows without collapsing |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## End of Volume 2

> *"Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident."*
> — Rob Pike

You have now mastered the foundation of the backend: the database. You know how to design normalized schemas, write complex SQL, optimize queries with B+ Tree indexes, configure the InnoDB storage engine, and protect data integrity using ACID transactions and locks. 

**Volume 3** will cover: **The Spring Framework, REST API Design, and Security.**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
