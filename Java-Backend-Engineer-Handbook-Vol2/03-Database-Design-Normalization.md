# Chapter 3: Database Design and Normalization

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master normalization (1NF–3NF+BCNF), denormalization trade-offs, ER modeling, and production schema design patterns |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapters 1–2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.1 — Core Idea

Database design is the art of structuring your data so it is **correct** (no anomalies), **efficient** (queries run fast), and **maintainable** (schema evolves without breaking things). Normalization eliminates redundancy; denormalization reintroduces it strategically for performance.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.2 — Why Normalization Exists

### The Problem: Data Anomalies

Without normalization, data is duplicated, and duplicated data creates three types of anomalies:

```
UN-NORMALIZED TABLE: employee_orders
┌────┬───────┬──────────┬─────────────┬─────────┬────────┐
│ id │ name  │ dept     │ dept_budget │ order_id│ amount │
├────┼───────┼──────────┼─────────────┼─────────┼────────┤
│  1 │ Alice │ Eng      │  500000     │  101    │ 299.99 │
│  1 │ Alice │ Eng      │  500000     │  102    │  49.99 │
│  2 │ Bob   │ Eng      │  500000     │  103    │ 199.99 │
│  3 │ Carol │ Marketing│  300000     │  NULL   │ NULL   │
└────┴───────┴──────────┴─────────────┴─────────┴────────┘

ANOMALIES:
┌──────────────────────────────────────────────────────┐
│ UPDATE ANOMALY:                                      │
│   Change Eng budget → must update rows 1, 2, 3      │
│   Miss one? Data inconsistency.                      │
│                                                      │
│ INSERT ANOMALY:                                      │
│   Can't add a department without an employee.        │
│   (no employee → no row to put dept data)            │
│                                                      │
│ DELETE ANOMALY:                                      │
│   Delete Carol → lose Marketing department info.     │
│   (dept data lives in employee row)                  │
└──────────────────────────────────────────────────────┘
```

### The Solution: Normalization

Split the data into separate, related tables to eliminate redundancy:

```
employees               departments          orders
┌────┬───────┬─────┐   ┌────┬─────────┬────────┐   ┌─────┬──────┬────────┐
│ id │ name  │dept_│   │ id │ name    │ budget │   │ id  │emp_id│ amount │
│    │       │ id  │   │    │         │        │   │     │      │        │
├────┼───────┼─────┤   ├────┼─────────┼────────┤   ├─────┼──────┼────────┤
│  1 │ Alice │  10 │   │ 10 │ Eng     │ 500000 │   │ 101 │   1  │ 299.99 │
│  2 │ Bob   │  10 │   │ 20 │Marketing│ 300000 │   │ 102 │   1  │  49.99 │
│  3 │ Carol │  20 │   └────┴─────────┴────────┘   │ 103 │   2  │ 199.99 │
└────┴───────┴─────┘                                └─────┴──────┴────────┘

✓ Budget stored ONCE (no update anomaly)
✓ Departments exist independently (no insert anomaly)
✓ Deleting Carol doesn't lose Marketing (no delete anomaly)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.3 — Normal Forms

### First Normal Form (1NF)

**Rule:** Every column contains **atomic (indivisible) values**, and each row is unique.

```
VIOLATES 1NF:                    SATISFIES 1NF:
┌────┬────────────────┐          ┌────┬────────────┐
│ id │ phone_numbers  │          │ id │ phone      │
├────┼────────────────┤          ├────┼────────────┤
│  1 │ 555-1234,      │          │  1 │ 555-1234   │
│    │ 555-5678       │          │  1 │ 555-5678   │
│  2 │ 555-9999       │          │  2 │ 555-9999   │
└────┴────────────────┘          └────┴────────────┘
                                 (or: separate phone table)
```

### Second Normal Form (2NF)

**Rule:** 1NF + every non-key column depends on the **entire** primary key (no partial dependency).

Only relevant when you have a **composite primary key**.

```
VIOLATES 2NF (composite PK: student_id + course_id):
┌────────────┬───────────┬───────┬──────────────┐
│ student_id │ course_id │ grade │ student_name │  ← depends only on student_id!
└────────────┴───────────┴───────┴──────────────┘

FIX: Move student_name to a students table.

students:                enrollments:
┌────┬──────┐           ┌────────────┬───────────┬───────┐
│ id │ name │           │ student_id │ course_id │ grade │
└────┴──────┘           └────────────┴───────────┴───────┘
```

### Third Normal Form (3NF)

**Rule:** 2NF + no **transitive dependencies** — non-key columns must depend ONLY on the primary key, not on other non-key columns.

```
VIOLATES 3NF:
┌────┬───────┬─────────┬─────────────┐
│ id │ name  │ dept_id │ dept_name   │  ← depends on dept_id, not on id
└────┴───────┴─────────┴─────────────┘

dept_name depends on dept_id (transitive: id → dept_id → dept_name)

FIX: Move dept_name to departments table.
```

### Boyce-Codd Normal Form (BCNF)

**Rule:** 3NF + every determinant is a candidate key.

BCNF handles edge cases where a non-candidate-key column determines part of a composite key. In practice, if your design satisfies 3NF, it almost always satisfies BCNF.

### Quick Reference

```
┌─────────────────────────────────────────────────┐
│        NORMALIZATION PROGRESSION                │
├─────────────────────────────────────────────────┤
│                                                 │
│  UNF  → 1NF:  Eliminate repeating groups        │
│               (atomic values, unique rows)      │
│                                                 │
│  1NF  → 2NF:  Eliminate partial dependencies    │
│               (everything depends on FULL PK)   │
│                                                 │
│  2NF  → 3NF:  Eliminate transitive dependencies │
│               (non-key → non-key → PK)          │
│                                                 │
│  3NF  → BCNF: Every determinant is a candidate  │
│               key                               │
│                                                 │
│  PRODUCTION TARGET: 3NF (sometimes BCNF)        │
└─────────────────────────────────────────────────┘
```

> **🧠 MEMORY TRICK**
> **"The Key, the Whole Key, and Nothing But the Key."**
> 1NF: data depends on **the key** (unique rows, atomic values)
> 2NF: data depends on **the whole key** (no partial dependency)
> 3NF: data depends on **nothing but the key** (no transitive dependency)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.4 — Denormalization: When to Break the Rules

### Why Denormalize?

Normalization optimizes for **writes** (no redundancy, no anomalies). But highly normalized schemas require many JOINs for reads, which can be slow.

**Denormalization** strategically adds redundancy to **speed up reads**.

| Aspect | Normalized | Denormalized |
|--------|-----------|-------------|
| Redundancy | None | Controlled duplication |
| Write speed | Fast (update one place) | Slower (update multiple places) |
| Read speed | Slower (many JOINs) | Faster (fewer JOINs) |
| Data integrity | Strong | Risk of inconsistency |
| Storage | Less | More |

### Common Denormalization Patterns

```sql
-- 1. Precomputed aggregates
-- Instead of: SELECT COUNT(*) FROM orders WHERE user_id = ?
-- Add a column:
ALTER TABLE users ADD COLUMN order_count INT DEFAULT 0;
-- Update on every order insert/delete (via trigger or application)

-- 2. Duplicated columns to avoid JOINs
-- orders table includes user_name (denormalized from users)
-- Avoids JOIN on every order query, but must update if name changes

-- 3. Materialized views / summary tables
CREATE TABLE daily_revenue AS
SELECT DATE(created_at) AS day, SUM(total) AS revenue
FROM orders GROUP BY DATE(created_at);
```

> **🏭 PRODUCTION NOTE**
> **Normalize first, denormalize later.** Start with a properly normalized schema. When profiling reveals specific queries are slow due to JOINs, denormalize *those specific access patterns*. Never start denormalized — you'll spend months fixing data inconsistencies.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.5 — Entity-Relationship (ER) Modeling

### Designing a Schema from Requirements

**Scenario:** Build the database for an e-commerce platform.

**Step 1: Identify Entities**

```
Users, Products, Orders, Order_Items, Categories, Addresses, Reviews
```

**Step 2: Define Relationships**

```
User ──1:N──>> Orders        (one user, many orders)
Order ──1:N──>> Order_Items   (one order, many items)
Product ──1:N──>> Order_Items (one product in many order items)
Category ──1:N──>> Products   (one category, many products)
User ──1:N──>> Addresses      (one user, many addresses)
User ──1:N──>> Reviews        (one user, many reviews)
Product ──1:N──>> Reviews     (one product, many reviews)
```

**Step 3: Design Tables**

```sql
CREATE TABLE users (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    password    VARCHAR(255) NOT NULL,         -- bcrypt hash
    first_name  VARCHAR(100) NOT NULL,
    last_name   VARCHAR(100) NOT NULL,
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,
    parent_id   BIGINT,                        -- self-referencing for hierarchy
    FOREIGN KEY (parent_id) REFERENCES categories(id)
);

CREATE TABLE products (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    price       DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    stock       INT NOT NULL DEFAULT 0 CHECK (stock >= 0),
    category_id BIGINT,
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

CREATE TABLE orders (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id     BIGINT NOT NULL,
    status      ENUM('PENDING','CONFIRMED','SHIPPED','DELIVERED','CANCELLED') 
                DEFAULT 'PENDING',
    total       DECIMAL(12,2) NOT NULL,
    address_id  BIGINT NOT NULL,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (address_id) REFERENCES addresses(id)
);

CREATE TABLE order_items (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id    BIGINT NOT NULL,
    product_id  BIGINT NOT NULL,
    quantity    INT NOT NULL CHECK (quantity > 0),
    unit_price  DECIMAL(10,2) NOT NULL,        -- snapshot at time of order
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   users      │     │   orders     │     │ order_items   │
│──────────────│     │──────────────│     │──────────────│
│ PK id        │──1:N│ PK id        │──1:N│ PK id        │
│    email     │     │ FK user_id   │     │ FK order_id  │
│    name      │     │    status    │     │ FK product_id│
│    password  │     │    total     │     │    quantity   │
└──────────────┘     └──────────────┘     │    unit_price│
                                          └──────┬───────┘
                                                 │ N:1
                                          ┌──────┴───────┐
                                          │  products     │
                                          │──────────────│
                                          │ PK id        │
                                          │    name      │
                                          │    price     │
                                          │ FK category_id│
                                          └──────────────┘
```

> **💡 CORE INSIGHT**
> Notice `unit_price` in `order_items` — it's a **snapshot** of the price at the time of purchase. If you referenced `products.price`, a future price change would retroactively alter historical orders. This is a critical production pattern: **snapshot business-critical values at the time of transaction**.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.6 — Schema Design Best Practices

| Practice | Why |
|----------|-----|
| Use BIGINT AUTO_INCREMENT for PKs | Won't overflow; fast joins |
| Add `created_at` and `updated_at` to every table | Auditing, debugging, data recovery |
| Use ENUM or lookup tables for status fields | Type safety, prevents invalid values |
| Soft-delete with `is_active` or `deleted_at` | Preserve data for auditing; hard delete loses history |
| Store prices as `DECIMAL(10,2)`, not FLOAT | Precision for financial data |
| Add indexes on foreign keys | JOINs without indexes are full table scans |
| Use NOT NULL by default | NULLs complicate queries; only allow when truly optional |
| Snapshot values in transaction tables | Prevents historical data corruption |
| Use UTC timestamps | Avoid timezone confusion across services |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.7 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| No foreign key constraints | "The app validates" — until a bug skips validation | Database enforces integrity always |
| Storing comma-separated values | Violates 1NF, impossible to query efficiently | Separate table with proper rows |
| Over-normalization | 10+ JOINs for one query = unusable | Denormalize specific read-heavy patterns |
| No indexes on foreign keys | JOINs become full table scans | Always index FK columns |
| Referencing live price in order history | Price changes alter history | Snapshot price into order_items |
| Hard deletes | Data lost permanently | Soft-delete (is_active flag or deleted_at) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.8 — Interview Questions

1. What is normalization? Why is it important?
2. Explain 1NF, 2NF, 3NF with examples.
3. What is the "Key, Whole Key, Nothing But the Key" mnemonic?
4. What are update, insert, and delete anomalies?
5. When would you denormalize? Give a production example.
6. Design a database schema for a social media platform.
7. What is a composite primary key? When would you use one?
8. What is a self-referencing foreign key? Give an example.
9. What is the difference between a surrogate key and a natural key?
10. What is BCNF? How does it differ from 3NF?
11. How do you model a many-to-many relationship?
12. Why should you snapshot prices in order_items?
13. What is soft-delete? Why prefer it over hard-delete?
14. Should you always normalize to 3NF? Why or why not?
15. What is a materialized view? When would you use one?
16. How do you model hierarchical data (e.g., categories)?
17. What is an ENUM column? What are its trade-offs?
18. Why use BIGINT instead of INT for primary keys?
19. What should every production table include (meta columns)?
20. How do you decide which columns to index?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Normalization eliminates data redundancy to prevent update, insert, and delete anomalies. 1NF ensures atomic values; 2NF eliminates partial dependencies on composite keys; 3NF eliminates transitive dependencies. Denormalization strategically adds redundancy for read performance. Production schemas should be normalized first, then selectively denormalized based on actual query patterns. Good schema design includes surrogate keys, audit timestamps, foreign key constraints, proper indexing, value snapshots for transactions, and soft deletes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Normalization eliminates redundancy → prevents anomalies
2. 1NF: atomic values, unique rows
3. 2NF: no partial dependency on composite PK
4. 3NF: no transitive dependency (non-key → non-key)
5. Mnemonic: "The Key, the Whole Key, Nothing But the Key"
6. BCNF: every determinant is a candidate key
7. Production target: 3NF, denormalize selectively
8. Denormalization trades write correctness for read performance
9. Common denorm: precomputed counts, duplicated columns, summary tables
10. Normalize first, denormalize when profiling shows need
11. ER modeling: identify entities → define relationships → design tables
12. Surrogate keys (BIGINT auto-increment) > natural keys
13. Always add created_at and updated_at
14. Snapshot prices/values in transaction tables
15. Soft-delete (is_active / deleted_at) > hard delete
16. Always add FK constraints in the database
17. Index all foreign key columns
18. Use NOT NULL by default; allow NULL only when truly optional
19. Self-referencing FK for hierarchies (categories → parent_id)
20. Junction/join tables for M:N relationships

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What is normalization? | Eliminating redundancy by splitting data into related tables |
| 1NF rule? | Atomic values, unique rows — no repeating groups |
| 2NF rule? | 1NF + no partial dependency on composite PK |
| 3NF rule? | 2NF + no transitive dependency |
| "The Key, Whole Key, Nothing But the Key"? | 1NF=Key, 2NF=Whole Key, 3NF=Nothing But the Key |
| When to denormalize? | When profiling shows JOINs are a bottleneck for specific queries |
| What is a transitive dependency? | A → B → C where C depends on A through B |
| Why snapshot price in order_items? | Prevents price changes from altering historical order data |
| What is soft delete? | Marking records inactive instead of deleting (preserves data) |
| What anomalies does normalization prevent? | Update, insert, and delete anomalies |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer thinks about schema design as **the most impactful decision in a project**:

- *"Getting the schema wrong costs months of migration effort. I'd rather spend a week on design than a quarter on migration."*
- *"I normalize first, then look at the actual query patterns. The hot read path for product listings needs a denormalized view — everything else stays 3NF."*
- *"Every table gets created_at, updated_at, and we soft-delete everything. I've been burned too many times by losing data."*

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
