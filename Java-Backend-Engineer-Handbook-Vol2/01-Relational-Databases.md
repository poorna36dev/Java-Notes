# Chapter 1: Relational Databases — Why They Exist

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand why relational databases exist, the relational model, ACID properties, and when to choose RDBMS vs NoSQL |
| **Estimated Reading Time** | 60 minutes |
| **Difficulty** | ★☆☆☆☆ |
| **Prerequisites** | Basic programming knowledge |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.1 — Core Idea

A relational database stores data in **tables** (relations) with **rows** (tuples) and **columns** (attributes), connected by **relationships** enforced through keys. It provides **ACID guarantees** — ensuring your data remains correct even when hardware fails, software crashes, or thousands of users write simultaneously.

Every serious backend system — banking, e-commerce, healthcare, social media — relies on a relational database as its source of truth.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.2 — Why Relational Databases Exist

### The Problem: Data Before Databases

In the 1960s, data was stored in **flat files** — plain text or binary files on disk:

```
┌─────────────────────────────────────────────────┐
│           FLAT FILE PROBLEMS                    │
├─────────────────────────────────────────────────┤
│                                                 │
│  users.txt:                                     │
│  1,Alice,alice@mail.com,Engineering             │
│  2,Bob,bob@mail.com,Marketing                   │
│  3,Carol,carol@mail.com,Engineering             │
│                                                 │
│  orders.txt:                                    │
│  101,1,Laptop,999.99                            │
│  102,2,Mouse,29.99                              │
│  103,1,Keyboard,79.99                           │
│                                                 │
│  PROBLEMS:                                      │
│  • No way to enforce "user_id must exist"       │
│  • No concurrent access — file locks            │
│  • No query language — parse files manually     │
│  • Data duplication (department name repeated)   │
│  • One crash = corrupted data, no recovery      │
│  • No access control — all or nothing           │
└─────────────────────────────────────────────────┘
```

### The Solution: The Relational Model (1970)

Edgar F. Codd at IBM published "A Relational Model of Data for Large Shared Data Banks" — one of the most influential computer science papers ever written.

His insight: data should be organized in **mathematical relations** (tables), and a **declarative query language** should let you ask *what* data you want without specifying *how* to get it.

```
┌─────────────────────────────────────────────────┐
│        THE RELATIONAL MODEL                     │
├─────────────────────────────────────────────────┤
│                                                 │
│  users TABLE:                                   │
│  ┌────┬───────┬──────────────────┬─────────┐    │
│  │ id │ name  │ email            │ dept_id │    │
│  ├────┼───────┼──────────────────┼─────────┤    │
│  │  1 │ Alice │ alice@mail.com   │    10   │    │
│  │  2 │ Bob   │ bob@mail.com     │    20   │    │
│  │  3 │ Carol │ carol@mail.com   │    10   │    │
│  └────┴───────┴──────────────────┴─────────┘    │
│                       │                         │
│            FOREIGN KEY│(enforced!)              │
│                       ▼                         │
│  departments TABLE:                             │
│  ┌────┬─────────────┐                           │
│  │ id │ name        │                           │
│  ├────┼─────────────┤                           │
│  │ 10 │ Engineering │                           │
│  │ 20 │ Marketing   │                           │
│  └────┴─────────────┘                           │
│                                                 │
│  BENEFITS:                                      │
│  ✓ Relationships enforced by database           │
│  ✓ SQL: declarative query language              │
│  ✓ ACID: data consistency guaranteed            │
│  ✓ Concurrent access with isolation             │
│  ✓ No data duplication (normalization)          │
│  ✓ Access control (GRANT/REVOKE)                │
└─────────────────────────────────────────────────┘
```

> **💡 CORE INSIGHT**
> The relational model separates **logical structure** (how you think about data) from **physical storage** (how data is stored on disk). You think in tables and relationships; the database engine figures out the optimal way to store and retrieve data. This abstraction is what makes relational databases so powerful.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.3 — Relational Model Terminology

| Formal Term | Common Term | Meaning |
|-------------|-------------|---------|
| **Relation** | Table | A set of tuples with the same attributes |
| **Tuple** | Row / Record | One data entry |
| **Attribute** | Column / Field | A named property with a data type |
| **Domain** | Data Type | The allowed values for an attribute |
| **Schema** | Table Definition | Structure (columns, types, constraints) |
| **Primary Key** | PK | Unique identifier for each row |
| **Foreign Key** | FK | Reference to a primary key in another table |
| **Cardinality** | Row count | Number of rows in a table |
| **Degree** | Column count | Number of columns in a table |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.4 — ACID Properties

ACID is the contract that relational databases make with your application:

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All or nothing — a transaction either completes fully or has no effect | Bank transfer: debit AND credit both succeed, or neither happens |
| **Consistency** | Data moves from one valid state to another — constraints always hold | Balance can't go negative if CHECK constraint exists |
| **Isolation** | Concurrent transactions don't interfere with each other | Two users buying the last item don't both succeed |
| **Durability** | Once committed, data survives crashes, power failures, etc. | After commit, even a server fire can't lose the data |

```
┌──────────────────────────────────────────────────────┐
│                ACID IN ACTION                        │
│                                                      │
│  Transfer $500 from Account A to Account B:          │
│                                                      │
│  BEGIN TRANSACTION;                                  │
│    UPDATE accounts SET balance = balance - 500       │
│      WHERE id = 'A';        -- Step 1: Debit A       │
│    UPDATE accounts SET balance = balance + 500       │
│      WHERE id = 'B';        -- Step 2: Credit B      │
│  COMMIT;                                             │
│                                                      │
│  Atomicity:   Both steps or neither                  │
│  Consistency: Total money unchanged                  │
│  Isolation:   Other queries see old OR new, not mid  │
│  Durability:  After COMMIT, data is on disk forever  │
│                                                      │
│  If server crashes between Step 1 and Step 2:        │
│  → Transaction is ROLLED BACK                        │
│  → Account A gets its $500 back                      │
│  → NO money is lost                                  │
└──────────────────────────────────────────────────────┘
```

> **🧠 MEMORY TRICK**
> **ACID** = "All Changes In Database" are safe.
> **A**ll or nothing, **C**onsistent state, **I**solated from others, **D**urable after commit.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.5 — Keys and Relationships

### Primary Key (PK)

Uniquely identifies each row. Must be:
- **Unique** — no two rows share the same PK
- **Not null** — every row must have a PK value
- **Immutable** (best practice) — don't change PKs

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,  -- surrogate key
    email VARCHAR(255) UNIQUE NOT NULL,    -- natural key candidate
    name VARCHAR(100) NOT NULL
);
```

| Key Type | Definition | Example | Pros | Cons |
|----------|-----------|---------|------|------|
| **Surrogate** | System-generated, meaningless | Auto-increment ID, UUID | Stable, compact | No business meaning |
| **Natural** | Real-world identifier | Email, SSN, ISBN | Business meaning | Can change, privacy concerns |

> **🏭 PRODUCTION NOTE**
> **Use surrogate keys** (auto-increment `BIGINT` or `UUID`) as primary keys. Natural keys seem appealing but cause problems: emails change, phone numbers are recycled, SSNs have privacy issues. Keep natural keys as unique constraints, not primary keys.

### Foreign Key (FK)

Creates a relationship by referencing another table's primary key:

```sql
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE RESTRICT        -- prevent deleting user with orders
        ON UPDATE CASCADE         -- update FK if user.id changes
);
```

### Relationship Types

```
ONE-TO-ONE (1:1)
  user ──────── user_profile
  Each user has exactly one profile

ONE-TO-MANY (1:N)
  user ──────<< orders
  One user has many orders
  (FK on the "many" side)

MANY-TO-MANY (M:N)
  students >>──── courses
  students >>──<< enrollments >>──<< courses
  (requires a join/junction table)
```

```sql
-- Many-to-Many: Students ↔ Courses via enrollment table
CREATE TABLE enrollments (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id),         -- composite PK
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.6 — RDBMS vs NoSQL: When to Choose What

| Criterion | RDBMS (MySQL, PostgreSQL) | NoSQL (MongoDB, Redis, Cassandra) |
|-----------|--------------------------|-----------------------------------|
| **Data model** | Tables with fixed schema | Documents, key-value, wide-column, graph |
| **Schema** | Rigid, predefined | Flexible, schema-on-read |
| **Relationships** | Built-in (JOINs, FKs) | Manual (application-level) |
| **Consistency** | Strong (ACID) | Eventual (BASE) in many cases |
| **Scaling** | Vertical (bigger server) | Horizontal (more servers) |
| **Query language** | SQL (standardized) | Varies per database |
| **Best for** | Structured data, complex queries, transactions | Unstructured data, massive scale, simple lookups |

### When to Choose RDBMS

✅ Data has clear relationships (users → orders → items)
✅ You need transactions (payments, inventory)
✅ Complex queries with JOINs, aggregations, subqueries
✅ Data integrity is critical (banking, healthcare)
✅ Schema is relatively stable

### When to Choose NoSQL

✅ Schema changes frequently (rapid prototyping)
✅ Massive horizontal scaling needed (billions of records)
✅ Simple key-value or document lookups
✅ High write throughput (logging, IoT sensor data)
✅ Denormalized data is acceptable

> **💡 CORE INSIGHT**
> Most production backend systems use **both**: an RDBMS as the source of truth for transactional data, and NoSQL for specific use cases (Redis for caching, Elasticsearch for search, MongoDB for document storage). This is called **polyglot persistence**.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.7 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Using NoSQL because "SQL doesn't scale" | Most apps never outgrow a single RDBMS | Start with RDBMS; move to NoSQL for specific problems |
| Natural keys as primary keys | They change, cause cascading updates | Use surrogate keys (auto-increment or UUID) |
| No foreign key constraints | "The app handles it" — until a bug corrupts data | Always define FK constraints in the database |
| Ignoring ACID requirements | "We'll fix data inconsistencies later" | Design for consistency from day one |
| Storing everything in one table | Massive redundancy, update anomalies | Normalize data (Chapter 3) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.8 — Interview Questions

1. What is the relational model? Who invented it?
2. What does ACID stand for? Explain each property with an example.
3. What is the difference between a primary key and a foreign key?
4. What is the difference between a surrogate key and a natural key? Which should you use?
5. What are the three types of relationships? How do you model many-to-many?
6. What is the difference between RDBMS and NoSQL? When would you choose each?
7. What is polyglot persistence?
8. What does ON DELETE CASCADE mean? When would you use ON DELETE RESTRICT?
9. What is a composite primary key? When would you use one?
10. What is a schema? What is the difference between schema-on-write and schema-on-read?
11. What does "eventual consistency" mean in NoSQL?
12. Why is Atomicity important for a bank transfer?
13. What happens if the server crashes in the middle of a transaction?
14. What is referential integrity? How does the database enforce it?
15. Name five popular relational databases and five NoSQL databases.
16. What is the CAP theorem? How does it relate to database choice?
17. What is data redundancy? Why is it a problem?
18. Why should you use BIGINT instead of INT for primary keys?
19. What is a unique constraint? How does it differ from a primary key?
20. What is the difference between DELETE, TRUNCATE, and DROP?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Relational databases store data in tables connected by keys, enforcing data integrity through constraints and ACID transactions. The relational model, invented by Edgar Codd in 1970, separates logical structure from physical storage. Primary keys uniquely identify rows; foreign keys create relationships. ACID guarantees atomicity, consistency, isolation, and durability. Most production systems use RDBMS as the source of truth, supplemented by NoSQL for specific use cases.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. The relational model was invented by Edgar Codd at IBM in 1970
2. Data is organized in tables (relations) with rows (tuples) and columns (attributes)
3. Primary keys uniquely identify rows — must be unique and not null
4. Foreign keys reference primary keys in other tables — enforce relationships
5. Surrogate keys (auto-increment, UUID) are preferred over natural keys
6. Three relationship types: one-to-one, one-to-many, many-to-many
7. Many-to-many requires a junction/join table
8. ACID: Atomicity, Consistency, Isolation, Durability
9. Atomicity: all or nothing — transactions complete fully or not at all
10. Consistency: data moves between valid states only
11. Isolation: concurrent transactions don't see each other's intermediate states
12. Durability: committed data survives crashes
13. RDBMS for: structured data, relationships, transactions, complex queries
14. NoSQL for: massive scale, flexible schema, simple lookups, high write throughput
15. Polyglot persistence: use multiple database types for different use cases
16. Always define foreign key constraints — don't rely only on application logic
17. ON DELETE RESTRICT prevents deleting referenced rows
18. ON DELETE CASCADE automatically deletes dependent rows
19. Use BIGINT for PKs to avoid integer overflow as data grows
20. A composite primary key uses multiple columns together as the unique identifier

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What does ACID stand for? | Atomicity, Consistency, Isolation, Durability |
| Primary key vs Foreign key? | PK uniquely identifies a row; FK references a PK in another table |
| Surrogate vs Natural key? | Surrogate = system-generated (ID); Natural = real-world (email) |
| When to use RDBMS? | Structured data, relationships, transactions, complex queries |
| What is polyglot persistence? | Using multiple database types (RDBMS + NoSQL) for different needs |
| What is a junction table? | Table that implements many-to-many relationships |
| What does ON DELETE CASCADE do? | Automatically deletes child rows when parent is deleted |
| Who invented the relational model? | Edgar F. Codd at IBM, 1970 |
| What is referential integrity? | Guarantee that FKs always point to existing PKs |
| What is atomicity? | Transaction is all-or-nothing: fully completes or has no effect |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior backend engineer thinks about databases as **the foundation of data integrity**:

- *"The database is the last line of defense. Even if the application has a bug, constraints and transactions prevent data corruption."*
- *"I always define foreign key constraints. 'The application handles it' is a recipe for orphaned records."*
- *"We use PostgreSQL as our source of truth, Redis for caching hot data, and Elasticsearch for full-text search. Each tool for its strength."*

They know that **data outlives code** — applications are rewritten, but data is migrated and preserved forever.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
