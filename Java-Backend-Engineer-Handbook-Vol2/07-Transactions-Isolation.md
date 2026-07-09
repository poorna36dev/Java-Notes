# Chapter 7: Transactions, Isolation, and Concurrency Control

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master ACID transactions, read phenomena, isolation levels, MVCC, and pessimistic vs. optimistic locking |
| **Estimated Reading Time** | 120 minutes |
| **Difficulty** | ★★★★★ |
| **Prerequisites** | Chapters 1–6 (especially Chapter 4: InnoDB) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.1 — Core Idea

In a backend system, thousands of users read and write to the database simultaneously. Without control, they overwrite each other's data, read half-written updates, and break business rules. **Transactions** group operations into atomic units, and **Isolation Levels** define how concurrent transactions interact. This is the hardest, but most critical, topic in database engineering.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.2 — What is a Transaction?

A transaction is a logical unit of work consisting of one or more SQL statements that must succeed or fail **as a whole** (Atomicity).

```sql
START TRANSACTION;

-- Step 1: Debit Account A
UPDATE accounts SET balance = balance - 100 WHERE id = 'A';

-- Step 2: Credit Account B
UPDATE accounts SET balance = balance + 100 WHERE id = 'B';

COMMIT;  -- Make changes permanent
-- OR
ROLLBACK; -- Undo all changes since START
```

> **💡 CORE INSIGHT**
> By default, MySQL operates in **autocommit mode**. Every single `INSERT`, `UPDATE`, or `DELETE` is treated as its own transaction and committed immediately. To group multiple statements, you must explicitly disable autocommit (or use `START TRANSACTION`).

### Transactions in JDBC

```java
public void transferMoney(Connection conn, String from, String to, BigDecimal amt) 
        throws SQLException {
        
    try {
        // 1. Disable autocommit
        conn.setAutoCommit(false);
        
        // 2. Execute statements
        debitAccount(conn, from, amt);
        creditAccount(conn, to, amt);
        
        // 3. Commit transaction
        conn.commit();
        
    } catch (Exception e) {
        // 4. Rollback on failure
        conn.rollback();
        throw new RuntimeException("Transfer failed", e);
    } finally {
        // 5. Restore autocommit (return to pool clean)
        conn.setAutoCommit(true);
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.3 — Read Phenomena (Concurrency Bugs)

When multiple transactions run concurrently, three classic problems (phenomena) can occur. Isolation levels are designed to prevent them.

### 1. Dirty Read
Transaction A reads data that Transaction B has modified but **not yet committed**. If B rolls back, A acted on data that never officially existed.

```
Time   Tx A                             Tx B
----   -----------------------------    -----------------------------
 1     START TRANSACTION;               START TRANSACTION;
 2     UPDATE x = 50; (was 10)
 3                                      SELECT x; (Reads 50!)
 4     ROLLBACK; (x goes back to 10)
 5                                      (Tx B makes decision based on 50)
```

### 2. Non-Repeatable Read
Transaction A reads a row twice. In between, Transaction B updates **that exact row** and commits. Transaction A sees two different values for the same row in the same transaction.

```
Time   Tx A                             Tx B
----   -----------------------------    -----------------------------
 1     START TRANSACTION;
 2     SELECT balance WHERE id=1; (100)
 3                                      START TRANSACTION;
 4                                      UPDATE balance = 0 WHERE id=1;
 5                                      COMMIT;
 6     SELECT balance WHERE id=1; (0!)
       (Wait, it was 100 a second ago!)
```

### 3. Phantom Read
Transaction A runs a query with a condition (e.g., `SELECT COUNT(*) WHERE dept=10`). In between, Transaction B inserts or deletes a row matching that condition and commits. When Transaction A runs the query again, a "phantom" row has appeared or disappeared.

```
Time   Tx A                             Tx B
----   -----------------------------    -----------------------------
 1     START TRANSACTION;
 2     SELECT count WHERE dept=10; (5)
 3                                      START TRANSACTION;
 4                                      INSERT INTO users (dept) VALUES (10);
 5                                      COMMIT;
 6     SELECT count WHERE dept=10; (6!)
       (Where did this new row come from?)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.4 — The Four Isolation Levels

The SQL standard defines four isolation levels trading **safety (consistency)** against **performance (concurrency)**.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Concurrency |
|-----------------|------------|---------------------|--------------|-------------|
| **READ UNCOMMITTED** | Possible | Possible | Possible | Highest (Fastest) |
| **READ COMMITTED** | **Prevented** | Possible | Possible | High |
| **REPEATABLE READ** | Prevented | **Prevented** | Possible* | Medium |
| **SERIALIZABLE** | Prevented | Prevented | **Prevented** | Lowest (Slowest) |

*\*Note: InnoDB's REPEATABLE READ actually prevents phantom reads using Next-Key Locks!*

### READ UNCOMMITTED
- **How it works:** No locks, no MVCC. Reads raw data straight from memory, even if uncommitted.
- **Use case:** Almost never. Maybe for aggregate reporting where approximate numbers are okay.

### READ COMMITTED (Default in PostgreSQL & Oracle)
- **How it works:** A query only sees data committed *before that specific query began*.
- **Consequence:** Non-repeatable reads happen. Two identical SELECTs in the same transaction can return different results if another transaction commits in between.

### REPEATABLE READ (Default in MySQL/InnoDB)
- **How it works:** A query only sees data committed *before the entire transaction began*. A snapshot is created at transaction start.
- **Consequence:** You get a consistent view of the database. If you read a row, it stays the same for the life of your transaction, no matter what others do.

### SERIALIZABLE
- **How it works:** Emulates executing transactions one after the other (sequentially).
- **Implementation:** MySQL converts every basic `SELECT` into a locking `SELECT ... FOR SHARE`.
- **Use case:** Very rare. Causes massive lock contention and deadlocks.

> **🏭 PRODUCTION NOTE**
> **MySQL InnoDB defaults to REPEATABLE READ.** It uses a technology called MVCC to achieve this without slowing down reads. For 99% of backend applications, you should leave it at this default.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.5 — MVCC (Multi-Version Concurrency Control)

How does InnoDB prevent dirty and non-repeatable reads *without locking the table and ruining performance?*

**MVCC is the magic.**

Instead of overwriting rows, InnoDB keeps **multiple versions** of a row.

1. Every row has a hidden **Transaction ID (TRX_ID)** indicating which transaction last modified it.
2. Every row has a hidden **Rollback Pointer** pointing to the *previous* version of the row in the Undo Log.
3. When a transaction starts, it receives a **Read View** (a snapshot ID).
4. When reading, InnoDB compares the row's TRX_ID against the Read View. If the row is too "new", InnoDB follows the rollback pointer to find the older version that *this* transaction is allowed to see.

```
┌────────────────────────────────────────────────────────┐
│                      MVCC IN ACTION                    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ROW: id=1, name='Alice'                               │
│                                                        │
│  Tx 100 (Starts at 10:00)                              │
│  Tx 105 (Starts at 10:01)                              │
│                                                        │
│  Tx 105: UPDATE name='Bob' WHERE id=1;                 │
│  Tx 105: COMMIT;                                       │
│                                                        │
│  State of Database:                                    │
│  [id=1, name='Bob', TRX_ID=105]                        │
│         │                                              │
│         └──(Rollback Pointer)──> UNDO LOG:             │
│                                  [id=1, name='Alice',  │
│                                   TRX_ID=90]           │
│                                                        │
│  Tx 100: SELECT name WHERE id=1;                       │
│                                                        │
│  Logic:                                                │
│  - Sees 'Bob' (TRX_ID=105)                             │
│  - Tx 100 knows 105 is > 100 (too new!)                │
│  - Follows pointer to Undo Log                         │
│  - Finds 'Alice' (TRX_ID=90)                           │
│  - 90 < 100 (Safe to read)                             │
│  - Returns 'Alice'                                     │
│                                                        │
│  RESULT: Readers don't block writers!                  │
│          Writers don't block readers!                  │
└────────────────────────────────────────────────────────┘
```

> **🧠 MEMORY TRICK**
> **MVCC** = "Readers don't block writers, and writers don't block readers." It provides time-travel capabilities for transactions using the Undo Log.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.6 — Locking

While MVCC handles reads, **writes always require locks**. If two transactions try to update the same row at the same time, one must wait.

### Shared (S) vs Exclusive (X) Locks

| Lock Type | What it means | How to acquire | Compatibility |
|-----------|---------------|----------------|---------------|
| **Shared (S)** | "I am reading this, don't change it" | `SELECT ... FOR SHARE` | S locks can coexist with S locks |
| **Exclusive (X)**| "I am modifying this, nobody else touch it" | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` | X locks block EVERYTHING |

### The "Lost Update" Problem

MVCC gives you a consistent snapshot, but it does NOT protect against two people modifying the same row concurrently based on stale data.

```
Scenario: Booking the last seat on a flight.

Tx A (Alice)                        Tx B (Bob)
-------------------------           -------------------------
SELECT seats; (Sees 1 left)
                                    SELECT seats; (Sees 1 left)
UPDATE seats=0 WHERE id=1;
COMMIT;
                                    UPDATE seats=0 WHERE id=1;
                                    COMMIT;

Both Alice and Bob think they got the seat!
```

### Solution 1: Pessimistic Locking (Database Lock)

Assume conflict is likely. Lock the row immediately when reading it.

```sql
START TRANSACTION;

-- Acquires an Exclusive (X) lock. Other transactions MUST WAIT.
SELECT seats FROM flights WHERE id=1 FOR UPDATE;

-- Application logic determines if seat is > 0
UPDATE flights SET seats = seats - 1 WHERE id=1;

COMMIT; -- Lock released
```

> **⚠️ WARNING**
> Pessimistic locking is slow. If Alice goes for coffee before committing, Bob is blocked waiting for the database lock to release.

### Solution 2: Optimistic Locking (Application Level)

Assume conflict is rare. Don't lock. Instead, add a `version` column. Check if the version changed before updating.

```sql
-- Table has a 'version' column
-- Alice and Bob both read: seats=1, version=5

-- Alice updates:
UPDATE flights SET seats = 0, version = 6 
WHERE id = 1 AND version = 5;
-- Success! Affected rows: 1

-- Bob updates:
UPDATE flights SET seats = 0, version = 6 
WHERE id = 1 AND version = 5;
-- Failure! Affected rows: 0 (because Alice changed version to 6)
-- App throws OptimisticLockingException; Bob must retry.
```

| Strategy | When to use | Pros | Cons |
|----------|-------------|------|------|
| **Pessimistic** (`FOR UPDATE`) | High conflict (inventory checkout, bank transfer) | Guaranteed safe | Slow, risk of deadlocks |
| **Optimistic** (`version` column) | Low conflict (profile edit, CMS) | Fast, highly concurrent | App must handle retry logic |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.7 — Deadlocks

A deadlock occurs when two transactions hold locks and each waits for the other's lock.

```
Tx A:                        Tx B:
UPDATE acc A (Locks A)       UPDATE acc B (Locks B)
UPDATE acc B (Waits for B)   UPDATE acc A (Waits for A)

← DEADLOCK! →
```

MySQL detects deadlocks automatically (usually within a second), rolls back one of the transactions, and throws an error (`1213 Deadlock found when trying to get lock`).

**How to prevent deadlocks:**
1. **Consistent Ordering:** Always lock rows in the same order (e.g., sort by Account ID before updating).
2. **Keep transactions small:** Commit as quickly as possible.
3. **Use lower isolation levels** if business rules permit.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.8 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Not understanding autocommit | App makes 5 updates, crashes on 6th, data is half-written | Disable autocommit for multi-step logic |
| Keeping transactions open too long | Locks are held, connection pool exhausted | Execute logic quickly; don't call external APIs inside DB transactions |
| Relying on REPEATABLE READ to prevent lost updates | MVCC snapshots don't block concurrent writers | Use optimistic (`version`) or pessimistic (`FOR UPDATE`) locking |
| Deadlock panicking | Deadlocks happen in healthy DBs | Catch deadlock exception and retry the transaction |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.9 — Interview Questions

1. What does ACID stand for? Provide an example of Atomicity.
2. What are the three read phenomena?
3. Explain the four SQL isolation levels.
4. What is the default isolation level in MySQL/InnoDB? In PostgreSQL?
5. What is a dirty read? Which isolation level prevents it?
6. How does MVCC work in InnoDB?
7. What is the purpose of the Undo Log?
8. What is the difference between a Shared (S) lock and an Exclusive (X) lock?
9. Explain the "lost update" problem.
10. What is pessimistic locking? How do you implement it in SQL?
11. What is optimistic locking? How do you implement it?
12. When would you choose optimistic over pessimistic locking?
13. What is a deadlock? How does MySQL handle them?
14. How can you prevent database deadlocks?
15. What does `SELECT ... FOR UPDATE` do?
16. What is the difference between READ COMMITTED and REPEATABLE READ?
17. Why shouldn't you make external HTTP calls inside a database transaction?
18. How do transactions work in JDBC?
19. What is the difference between rolling back and committing?
20. In MVCC, how does the database know which version of a row a transaction should see?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Transactions group database operations into atomic units (all or nothing) to maintain consistency. Isolation levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable) determine how concurrent transactions interact, preventing dirty reads, non-repeatable reads, and phantom reads. InnoDB achieves high concurrency through MVCC, keeping multiple versions of rows so readers don't block writers. To prevent lost updates during concurrent writes, engineers must implement either pessimistic locking (`FOR UPDATE`) or optimistic locking (`version` column). Deadlocks are a natural occurrence in concurrent systems and must be handled via consistent lock ordering and retry logic.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. A transaction is a logical unit of work (START, COMMIT, ROLLBACK).
2. Autocommit defaults to TRUE in JDBC — multi-step logic requires disabling it.
3. Dirty read: reading uncommitted data.
4. Non-repeatable read: reading same row twice, getting different data.
5. Phantom read: reading a range twice, getting different row counts.
6. READ UNCOMMITTED: fastest, most dangerous (dirty reads allowed).
7. READ COMMITTED: prevents dirty reads; non-repeatable reads allowed.
8. REPEATABLE READ: prevents non-repeatable reads (MySQL InnoDB default).
9. SERIALIZABLE: prevents all phenomena; slowest, essentially single-threaded.
10. MVCC (Multi-Version Concurrency Control) prevents read blocks.
11. MVCC uses hidden TRX_ID and Rollback Pointers to the Undo Log.
12. "Readers don't block writers, and writers don't block readers" (MVCC).
13. Shared (S) locks (`FOR SHARE`) allow concurrent reads but block writes.
14. Exclusive (X) locks (`FOR UPDATE`, `UPDATE`, `DELETE`) block everything.
15. Lost update: two transactions overwrite each other based on stale reads.
16. Pessimistic locking: `SELECT ... FOR UPDATE` (database lock, slow but safe).
17. Optimistic locking: `version` column (application lock, fast, requires retries).
18. A deadlock is a circular wait for locks. MySQL detects and rolls back one Tx.
19. Prevent deadlocks by consistently ordering lock acquisition (e.g., sort IDs).
20. Keep transactions short: never put HTTP calls or heavy processing inside them.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| Dirty Read? | Reading data that another transaction hasn't committed yet |
| Non-Repeatable Read? | Reading same row twice in one transaction and getting different values |
| MySQL Default Isolation? | REPEATABLE READ |
| What is MVCC? | Multi-Version Concurrency Control: keeps old row versions so readers don't block writers |
| What prevents lost updates? | Pessimistic locking (FOR UPDATE) or Optimistic locking (version column) |
| Pessimistic Locking syntax? | `SELECT ... FOR UPDATE` |
| How does Optimistic Locking work? | Adds a `version` column. Update fails if version changed since read. |
| What is a Deadlock? | Two transactions circularly waiting for each other's locks |
| Shared (S) vs Exclusive (X) lock? | S allows other S locks (reads). X blocks all other locks. |
| Why avoid HTTP calls in a transaction? | Keeps DB locks held during slow network requests, exhausting connection pool |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer treats transactions with **extreme caution and precision**:

- *"This transaction updates the inventory table and then sends a welcome email. Move the email logic OUT of the transaction. Never hold database locks while waiting on an external API."*
- *"We have a lost update bug in the checkout flow. High conflict area — I'm adding `SELECT ... FOR UPDATE`."*
- *"We are seeing deadlocks because Thread A updates Account 1 then Account 2, while Thread B updates Account 2 then Account 1. Sort the accounts by ID before acquiring locks."*

They know that concurrency bugs are the most difficult to reproduce and debug, so they rely on strict database isolation and locking strategies to guarantee data integrity.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
