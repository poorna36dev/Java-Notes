# Chapter 2: SQL — The Language of Data

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master SELECT, JOINs, subqueries, aggregations, window functions, and query optimization thinking |
| **Estimated Reading Time** | 120 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Chapter 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.1 — Core Idea

SQL (Structured Query Language) is a **declarative language** — you describe *what* data you want, not *how* to get it. The database optimizer figures out the most efficient execution plan. SQL has been the standard for relational data since the 1970s, and knowing it deeply is non-negotiable for any backend engineer.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.2 — Why SQL Exists

### The Problem

Without SQL, querying data requires writing procedural code:
```
Open file → Scan every row → Check condition → Collect matches → Sort → Return
```

Different databases would need different code. No standard way to express queries.

### The Solution

SQL provides a **universal, declarative interface**:
```sql
SELECT name, email FROM users WHERE department = 'Engineering' ORDER BY name;
```

You say *what* you want. The database decides the *how* — whether to use an index, a full table scan, or a hash join.

```
┌─────────────────────────────────────────────┐
│          SQL STATEMENT TYPES                │
├─────────────────────────────────────────────┤
│                                             │
│  DDL (Data Definition Language)             │
│    CREATE, ALTER, DROP, TRUNCATE            │
│    → Defines structure                      │
│                                             │
│  DML (Data Manipulation Language)           │
│    SELECT, INSERT, UPDATE, DELETE           │
│    → Manipulates data                       │
│                                             │
│  DCL (Data Control Language)                │
│    GRANT, REVOKE                            │
│    → Controls access                        │
│                                             │
│  TCL (Transaction Control Language)         │
│    BEGIN, COMMIT, ROLLBACK, SAVEPOINT       │
│    → Manages transactions                   │
└─────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.3 — DDL: Creating the Schema

### Creating Tables

```sql
CREATE TABLE departments (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,
    budget      DECIMAL(15,2) DEFAULT 0.00,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE employees (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    email       VARCHAR(255) NOT NULL UNIQUE,
    salary      DECIMAL(10,2) NOT NULL CHECK (salary > 0),
    hire_date   DATE NOT NULL,
    dept_id     BIGINT,
    manager_id  BIGINT,
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (dept_id) REFERENCES departments(id) ON DELETE SET NULL,
    FOREIGN KEY (manager_id) REFERENCES employees(id) ON DELETE SET NULL
);
```

### MySQL Data Types Cheat Sheet

| Category | Type | Size | Use For |
|----------|------|------|---------|
| **Integer** | `TINYINT` | 1B | Flags (0/1) |
| | `INT` | 4B | General integers |
| | `BIGINT` | 8B | Primary keys, large counts |
| **Decimal** | `DECIMAL(M,D)` | Variable | **Money, precise numbers** |
| | `FLOAT/DOUBLE` | 4B/8B | Scientific (NOT money) |
| **String** | `VARCHAR(N)` | Variable | Names, emails, short text |
| | `TEXT` | Up to 64KB | Descriptions, comments |
| | `LONGTEXT` | Up to 4GB | Articles, content |
| **Date/Time** | `DATE` | 3B | Dates only (2026-06-25) |
| | `DATETIME` | 8B | Date + time (no timezone) |
| | `TIMESTAMP` | 4B | UTC date + time (auto-converts) |
| **Binary** | `BLOB` | Up to 64KB | Binary data |
| **Boolean** | `BOOLEAN` | 1B | True/false (alias for TINYINT(1)) |
| **JSON** | `JSON` | Variable | Structured JSON documents |

> **⚠️ WARNING**
> Always use `DECIMAL` for money — never `FLOAT` or `DOUBLE`. Always use `TIMESTAMP` (UTC-aware) over `DATETIME` for columns that track "when something happened" across time zones.

### ALTER TABLE

```sql
-- Add column
ALTER TABLE employees ADD COLUMN phone VARCHAR(20);

-- Modify column
ALTER TABLE employees MODIFY COLUMN phone VARCHAR(30) NOT NULL;

-- Drop column
ALTER TABLE employees DROP COLUMN phone;

-- Add index
ALTER TABLE employees ADD INDEX idx_dept_id (dept_id);

-- Add unique constraint
ALTER TABLE employees ADD CONSTRAINT uq_email UNIQUE (email);
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.4 — DML: Querying Data

### SELECT Fundamentals

**Logical execution order** (NOT the order you write it):

```
┌──────────────────────────────────────────────┐
│      SQL LOGICAL EXECUTION ORDER             │
├──────────────────────────────────────────────┤
│                                              │
│  1. FROM       → Which tables?               │
│  2. JOIN       → Combine tables              │
│  3. WHERE      → Filter rows                 │
│  4. GROUP BY   → Group rows                  │
│  5. HAVING     → Filter groups               │
│  6. SELECT     → Choose columns              │
│  7. DISTINCT   → Remove duplicates           │
│  8. ORDER BY   → Sort results                │
│  9. LIMIT      → Restrict count              │
│                                              │
│  Written:  SELECT ... FROM ... WHERE ...     │
│  Executed: FROM → WHERE → SELECT → ORDER BY  │
└──────────────────────────────────────────────┘
```

> **💡 CORE INSIGHT**
> Understanding the logical execution order explains many SQL behaviors: why you can't use a column alias in `WHERE` (SELECT hasn't run yet), why `HAVING` can filter aggregates but `WHERE` can't (GROUP BY hasn't run in WHERE phase), and why `ORDER BY` can use aliases (SELECT has already run).

### Essential SELECT Patterns

```sql
-- Basic query with filtering
SELECT first_name, last_name, salary
FROM employees
WHERE dept_id = 10 AND salary > 50000
ORDER BY salary DESC;

-- Aggregation
SELECT dept_id, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM employees
WHERE is_active = TRUE
GROUP BY dept_id
HAVING COUNT(*) >= 5
ORDER BY avg_salary DESC;

-- DISTINCT
SELECT DISTINCT dept_id FROM employees;

-- LIMIT and OFFSET (pagination)
SELECT * FROM employees ORDER BY id LIMIT 20 OFFSET 40;  -- Page 3

-- IN, BETWEEN, LIKE
SELECT * FROM employees WHERE dept_id IN (10, 20, 30);
SELECT * FROM employees WHERE salary BETWEEN 50000 AND 100000;
SELECT * FROM employees WHERE email LIKE '%@gmail.com';

-- NULL handling
SELECT * FROM employees WHERE manager_id IS NULL;      -- correct
-- WHERE manager_id = NULL  ← WRONG! NULL isn't equal to anything
```

> **⚠️ WARNING**
> `NULL = NULL` is **not TRUE** — it's `NULL` (unknown). Use `IS NULL` or `IS NOT NULL`. This is the most common SQL mistake for beginners. In SQL, NULL means "unknown," and comparing unknown to unknown yields unknown.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.5 — JOINs: Combining Tables

### The Problem

Data is normalized across tables. To get complete information, you need to combine them.

### Types of JOINs

```
┌────────────────────────────────────────────────────┐
│                 JOIN TYPES                         │
├────────────────────────────────────────────────────┤
│                                                    │
│  employees (E)         departments (D)             │
│  ┌────┬────────┐      ┌────┬─────────────┐        │
│  │ id │ dept_id│      │ id │ name        │        │
│  ├────┼────────┤      ├────┼─────────────┤        │
│  │  1 │   10   │      │ 10 │ Engineering │        │
│  │  2 │   20   │      │ 20 │ Marketing   │        │
│  │  3 │   NULL │      │ 30 │ Sales       │        │
│  └────┴────────┘      └────┴─────────────┘        │
│                                                    │
│  INNER JOIN: Only matching rows from BOTH          │
│  Result: (1,Eng), (2,Mkt)                          │
│                                                    │
│  LEFT JOIN: All from LEFT + matching from RIGHT    │
│  Result: (1,Eng), (2,Mkt), (3,NULL)                │
│                                                    │
│  RIGHT JOIN: All from RIGHT + matching from LEFT   │
│  Result: (1,Eng), (2,Mkt), (NULL,Sales)            │
│                                                    │
│  FULL JOIN: All from BOTH (MySQL: UNION workaround)│
│  Result: (1,Eng), (2,Mkt), (3,NULL), (NULL,Sales)  │
│                                                    │
│  CROSS JOIN: Every combination (Cartesian product) │
│  Result: 3 × 3 = 9 rows                           │
└────────────────────────────────────────────────────┘
```

```sql
-- INNER JOIN — most common
SELECT e.first_name, e.last_name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- LEFT JOIN — include employees without departments
SELECT e.first_name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- Self-join — employee with their manager
SELECT e.first_name AS employee, m.first_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- Multi-table join
SELECT e.first_name, d.name AS department, p.name AS project
FROM employees e
JOIN departments d ON e.dept_id = d.id
JOIN project_assignments pa ON e.id = pa.employee_id
JOIN projects p ON pa.project_id = p.id;
```

> **🎯 INTERVIEW TIP**
> JOINs are the #1 most-tested SQL concept. Know all types, be able to draw Venn diagrams, and write multi-table JOINs confidently. A classic question: *"Write a query to find employees who have NO orders."*
> ```sql
> SELECT e.* FROM employees e LEFT JOIN orders o ON e.id = o.employee_id
> WHERE o.id IS NULL;
> ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.6 — Subqueries

```sql
-- Scalar subquery (returns single value)
SELECT first_name, salary,
       (SELECT AVG(salary) FROM employees) AS company_avg
FROM employees;

-- Subquery in WHERE
SELECT first_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery with IN
SELECT * FROM employees
WHERE dept_id IN (
    SELECT id FROM departments WHERE budget > 1000000
);

-- Correlated subquery — references outer query (runs once per row)
SELECT e.first_name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id   -- references outer query
);

-- EXISTS — efficient for "does related data exist?"
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.dept_id = d.id
);
```

> **🏭 PRODUCTION NOTE**
> Prefer `EXISTS` over `IN` when the subquery returns many rows — `EXISTS` short-circuits (stops at first match), while `IN` builds the full result set. For small subquery results, performance is similar.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.7 — Aggregation and GROUP BY

```sql
-- Basic aggregations
SELECT
    COUNT(*) AS total_employees,
    COUNT(DISTINCT dept_id) AS departments,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_payroll
FROM employees
WHERE is_active = TRUE;

-- GROUP BY with HAVING
SELECT
    d.name AS department,
    COUNT(*) AS headcount,
    ROUND(AVG(e.salary), 2) AS avg_salary,
    MAX(e.salary) AS highest_salary
FROM employees e
JOIN departments d ON e.dept_id = d.id
GROUP BY d.name
HAVING COUNT(*) >= 3
ORDER BY avg_salary DESC;
```

**WHERE vs HAVING:**

| Clause | Filters | Runs | Can Use Aggregates? |
|--------|---------|------|-------------------|
| `WHERE` | Individual rows | Before GROUP BY | ❌ No |
| `HAVING` | Groups | After GROUP BY | ✅ Yes |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.8 — Window Functions

Window functions perform calculations across a **set of related rows** without collapsing them (unlike GROUP BY).

```sql
-- ROW_NUMBER: rank employees by salary within each department
SELECT
    first_name,
    dept_id,
    salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank_in_dept
FROM employees;

-- Result:
-- Alice  | 10 | 120000 | 1
-- Bob    | 10 |  95000 | 2
-- Carol  | 20 | 110000 | 1
-- Dave   | 20 |  85000 | 2
```

```
┌──────────────────────────────────────────────┐
│          WINDOW FUNCTION ANATOMY             │
├──────────────────────────────────────────────┤
│                                              │
│  function() OVER (                           │
│    PARTITION BY column  -- group rows        │
│    ORDER BY column      -- order within group│
│    ROWS BETWEEN ...     -- frame definition  │
│  )                                           │
│                                              │
│  PARTITION BY = "groups" (like GROUP BY)      │
│  but WITHOUT collapsing rows                 │
└──────────────────────────────────────────────┘
```

### Key Window Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `ROW_NUMBER()` | Unique sequential number | Pagination, deduplication |
| `RANK()` | Rank with gaps on ties | Competition rankings |
| `DENSE_RANK()` | Rank without gaps | Top-N without gaps |
| `LAG(col, n)` | Value from N rows before | Compare to previous month |
| `LEAD(col, n)` | Value from N rows after | Compare to next month |
| `SUM() OVER` | Running total | Cumulative revenue |
| `AVG() OVER` | Moving average | Trend analysis |

```sql
-- Running total of revenue by date
SELECT
    order_date,
    revenue,
    SUM(revenue) OVER (ORDER BY order_date) AS cumulative_revenue
FROM daily_sales;

-- Comparison with previous month's salary (LAG)
SELECT
    employee_id,
    month,
    salary,
    salary - LAG(salary, 1) OVER (PARTITION BY employee_id ORDER BY month) AS change
FROM salary_history;

-- Top 3 earners per department using ROW_NUMBER
SELECT * FROM (
    SELECT
        first_name, dept_id, salary,
        ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
    FROM employees
) ranked
WHERE rn <= 3;
```

> **🎯 INTERVIEW TIP**
> Window functions are tested at mid-to-senior level interviews. The classic question: *"Find the Nth highest salary"* or *"Find the top 3 earners per department."* Use `DENSE_RANK()` or `ROW_NUMBER()` with `PARTITION BY`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.9 — INSERT, UPDATE, DELETE

```sql
-- INSERT single row
INSERT INTO employees (first_name, last_name, email, salary, hire_date, dept_id)
VALUES ('Alice', 'Smith', 'alice@company.com', 85000, '2026-01-15', 10);

-- INSERT multiple rows (batch)
INSERT INTO employees (first_name, last_name, email, salary, hire_date, dept_id)
VALUES
    ('Bob', 'Jones', 'bob@company.com', 72000, '2026-02-01', 20),
    ('Carol', 'Lee', 'carol@company.com', 91000, '2026-03-10', 10);

-- INSERT from SELECT
INSERT INTO archived_employees
SELECT * FROM employees WHERE is_active = FALSE;

-- UPDATE with condition
UPDATE employees
SET salary = salary * 1.10, updated_at = CURRENT_TIMESTAMP
WHERE dept_id = 10 AND hire_date < '2025-01-01';

-- DELETE with condition
DELETE FROM employees WHERE is_active = FALSE AND hire_date < '2020-01-01';
```

> **⚠️ WARNING**
> **Always use WHERE with UPDATE and DELETE.** Running `UPDATE employees SET salary = 0` or `DELETE FROM employees` without a WHERE clause affects **every row**. In production, always run the SELECT version first to verify which rows match, then convert to UPDATE/DELETE.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.10 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| `WHERE column = NULL` | NULL isn't equal to anything | `WHERE column IS NULL` |
| `SELECT *` in production | Fetches unnecessary data, fragile to schema changes | List specific columns |
| No WHERE on UPDATE/DELETE | Modifies/deletes all rows | Always filter; verify with SELECT first |
| Using OFFSET for deep pagination | O(n) — scans all skipped rows | Use keyset/cursor pagination |
| Not using parameterized queries | SQL injection vulnerability | Always use prepared statements |
| GROUP BY without understanding | Unexpected results with non-aggregated columns | Every non-aggregated column must be in GROUP BY |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.11 — Interview Questions

1. What is the logical execution order of a SQL query?
2. What is the difference between WHERE and HAVING?
3. Explain all types of JOINs with examples.
4. Write a query to find the second highest salary.
5. What is a correlated subquery? How does it differ from a regular subquery?
6. When would you use EXISTS vs IN?
7. What is a window function? How does it differ from GROUP BY?
8. Explain ROW_NUMBER vs RANK vs DENSE_RANK.
9. What is a self-join? Give a practical example.
10. How do you handle NULL in SQL? What is three-valued logic?
11. What is the difference between UNION and UNION ALL?
12. Write a query to find duplicate rows in a table.
13. What is SQL injection? How do you prevent it?
14. What is the difference between DELETE, TRUNCATE, and DROP?
15. How do you implement pagination efficiently in SQL?
16. What is a CTE (Common Table Expression)? When would you use one?
17. Write a query to find the top 3 earners per department.
18. What is a running total? How do you compute it?
19. What is the difference between INNER JOIN and CROSS JOIN?
20. Write a query to find employees whose salary is above their department average.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

SQL is a declarative language for interacting with relational databases. DDL defines structure (CREATE, ALTER, DROP), DML manipulates data (SELECT, INSERT, UPDATE, DELETE). JOINs combine tables; subqueries enable nested queries. GROUP BY with aggregation functions summarizes data; window functions compute values across related rows without collapsing them. Understanding the logical execution order (FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT) explains most SQL behaviors.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. SQL is declarative — describe WHAT, not HOW
2. DDL: CREATE, ALTER, DROP; DML: SELECT, INSERT, UPDATE, DELETE
3. Logical order: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
4. Use DECIMAL for money, TIMESTAMP for time, VARCHAR for strings
5. NULL = NULL is not TRUE; use IS NULL / IS NOT NULL
6. INNER JOIN: only matching rows from both tables
7. LEFT JOIN: all from left + matching from right (NULL for no match)
8. Self-join: joining a table to itself (e.g., employee→manager)
9. WHERE filters rows; HAVING filters groups (after GROUP BY)
10. Window functions compute across related rows WITHOUT collapsing
11. ROW_NUMBER: unique sequential; RANK: gaps on ties; DENSE_RANK: no gaps
12. LAG/LEAD: access previous/next row values
13. Correlated subquery runs once per outer row — can be slow
14. EXISTS short-circuits; IN builds full subquery result
15. Always use WHERE with UPDATE/DELETE — verify with SELECT first
16. UNION removes duplicates; UNION ALL keeps all rows (faster)
17. Avoid SELECT * in production — list specific columns
18. Use keyset pagination for large datasets, not OFFSET
19. Always use parameterized queries to prevent SQL injection
20. CTE (WITH clause) improves readability for complex queries

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| SQL logical execution order? | FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT |
| WHERE vs HAVING? | WHERE filters rows (before grouping); HAVING filters groups (after) |
| INNER vs LEFT JOIN? | INNER = only matches; LEFT = all from left + matches |
| How to check for NULL? | IS NULL / IS NOT NULL (not = NULL) |
| What is a window function? | Computation across related rows without collapsing (unlike GROUP BY) |
| ROW_NUMBER vs RANK? | ROW_NUMBER = unique; RANK = same rank for ties with gaps |
| What is a correlated subquery? | Subquery that references the outer query; runs once per outer row |
| DELETE vs TRUNCATE? | DELETE = row-by-row, logged, can WHERE; TRUNCATE = drops all, faster |
| What is SQL injection? | Malicious SQL in user input; prevent with parameterized queries |
| UNION vs UNION ALL? | UNION removes duplicates; UNION ALL keeps all (faster) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer thinks about SQL as **a tool for expressing data questions precisely**:

- *"I'll use a window function here — I need the row-level detail AND the department average in the same result set."*
- *"This query uses OFFSET 10000 for page 500. That's a full table scan. I'll switch to keyset pagination."*
- *"Never concatenate user input into SQL strings. Always parameterized queries. No exceptions."*

They know that **a well-written query replaces hundreds of lines of application code** and executes orders of magnitude faster than fetching all data and filtering in Java.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
