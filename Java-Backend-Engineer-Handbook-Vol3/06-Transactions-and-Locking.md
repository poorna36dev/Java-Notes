# Chapter 6: Transactions and Locking

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Apply Volume 2 transaction theory to JPA using `@Transactional`, `@Version` (Optimistic Locking), and `LockModeType` (Pessimistic Locking) |
| **Estimated Reading Time** | 60 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Volume 2 (Chapter 7), Volume 3 (Chapter 2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.1 — Core Idea

In Volume 2, you learned the theory of database transactions, the lost update problem, and database locking. In this chapter, you will learn how JPA and Spring handle these concepts.

By default, JPA does nothing to protect against lost updates. If Alice and Bob both read an entity, modify it, and save it, whoever commits last overwrites the other. You must explicitly configure Optimistic or Pessimistic locking.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.2 — Transactions in Spring & JPA

In modern Java backend development, you rarely manage `EntityTransactions` manually. Instead, you use Spring's declarative `@Transactional` annotation.

```java
@Service
public class OrderService {

    @Transactional
    public void checkout(Long orderId) {
        Order order = entityManager.find(Order.class, orderId); // TX Starts
        
        order.setStatus("PAID");
        inventoryService.deductStock(order.getItems());
        
        // Method ends -> TX Commits -> JPA Flushes dirty changes
    }
}
```

### How `@Transactional` Works Internally
Spring uses **AOP (Aspect-Oriented Programming)** proxies. When a controller calls `checkout()`, it's not calling your object directly. It calls a Spring Proxy.

1. **Proxy:** Opens a DB connection, disables autocommit (`START TRANSACTION`).
2. **Your Method:** Runs business logic and modifies entities in the Persistence Context.
3. **Proxy:** Catches exceptions. If RuntimeException, calls `conn.rollback()`. If success, calls `conn.commit()` (which triggers JPA flush).

> **⚠️ WARNING: The Self-Invocation Problem**
> Because `@Transactional` relies on AOP Proxies, if a method *inside* your class calls another `@Transactional` method in the *same* class, the proxy is bypassed, and the transaction is ignored! Transactions only work when called from *outside* the object.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.3 — The Lost Update Problem in JPA

```java
// Thread 1 (Alice)
User u1 = em.find(User.class, 1L); // Reads name = "John"

// Thread 2 (Bob)
User u2 = em.find(User.class, 1L); // Reads name = "John"

// Thread 1
u1.setName("Alice");
em.getTransaction().commit(); // John becomes Alice

// Thread 2
u2.setName("Bob");
em.getTransaction().commit(); // Alice is overwritten by Bob! (Lost Update)
```

MVCC (Multi-Version Concurrency Control) provides a consistent snapshot for reading, but it does **not** stop Bob from overwriting Alice's changes. To prevent this, we must use Locking.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.4 — Optimistic Locking (`@Version`)

Optimistic locking assumes conflicts are rare. It doesn't use database locks. Instead, it adds a version number to the entity.

### Implementation

```java
@Entity
public class Product {
    @Id @GeneratedValue
    private Long id;
    
    private String name;
    private int stock;

    @Version            // <--- Magic happens here
    private int version;
    
    // getters/setters
}
```

### How it Works
1. Alice and Bob both read Product 1. `version = 0`.
2. Alice buys the product. JPA automatically generates this SQL on flush:
   ```sql
   UPDATE product SET stock = stock - 1, version = 1 
   WHERE id = 1 AND version = 0;
   ```
   *Success. 1 row updated.*
3. Bob tries to buy the product a millisecond later. JPA generates:
   ```sql
   UPDATE product SET stock = stock - 1, version = 1 
   WHERE id = 1 AND version = 0;
   ```
   *Failure. 0 rows updated (because the version in the DB is now 1).*
4. Hibernate detects 0 rows updated and throws an `OptimisticLockException`.

> **🏭 PRODUCTION NOTE**
> Optimistic Locking is the **preferred strategy for 95% of backend entities**. It is highly performant because it requires no database locks. However, your application layer must be prepared to catch the `OptimisticLockException` and inform the user or retry the transaction.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.5 — Pessimistic Locking

Pessimistic locking assumes conflicts are highly likely. It asks the database to lock the row immediately when reading it, preventing anyone else from even reading it until the transaction commits.

### Implementation

You request a lock when fetching the entity.

```java
// Method 1: Using EntityManager
Product p = entityManager.find(Product.class, 1L, 
                               LockModeType.PESSIMISTIC_WRITE);

// Method 2: Using JPQL
Product p = entityManager.createQuery("SELECT p FROM Product p WHERE p.id = :id", Product.class)
                         .setLockMode(LockModeType.PESSIMISTIC_WRITE)
                         .setParameter("id", 1L)
                         .getSingleResult();
```

### How it Works
Hibernate translates `LockModeType.PESSIMISTIC_WRITE` into a SQL `SELECT ... FOR UPDATE` statement.

1. Alice reads Product 1 with `PESSIMISTIC_WRITE`.
2. The database places an Exclusive (X) Lock on the row.
3. Bob tries to read Product 1. Bob's thread **blocks** and waits.
4. Alice commits. Lock is released.
5. Bob's thread resumes, reads the new data, and proceeds safely.

| LockModeType | SQL Equivalent | Behavior |
|--------------|----------------|----------|
| `PESSIMISTIC_WRITE` | `FOR UPDATE` | Acquires Exclusive Lock. Blocks all other readers and writers. |
| `PESSIMISTIC_READ` | `FOR SHARE` | Acquires Shared Lock. Allows other readers, blocks writers. |

> **⚠️ WARNING**
> Pessimistic locking is dangerous. If Alice's transaction calls an external API (like Stripe) while holding the lock, Bob's thread hangs for seconds. This quickly exhausts the connection pool and takes down the entire application. Use Pessimistic Locking only for highly contested financial/inventory transactions, and keep those transactions extremely short.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.6 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Assuming JPA prevents lost updates by default | Last commit wins; data is corrupted | Add `@Version` to entities for optimistic locking |
| Calling `@Transactional` from within the same class | Bypasses Spring proxy; transaction isn't created | Move method to another class, or inject self-reference |
| HTTP calls inside a transaction | Keeps DB connection/locks held during slow network call | Move API calls outside the `@Transactional` boundary |
| Ignoring `OptimisticLockException` | Client gets a 500 error | Use a global exception handler to return 409 Conflict |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.7 — Interview Questions

1. How does Spring's `@Transactional` annotation work under the hood?
2. What is the "Self-Invocation" problem with Spring AOP proxies?
3. What is the lost update problem? How do you solve it in JPA?
4. How does the `@Version` annotation work in Hibernate?
5. What SQL statement does Hibernate generate for Optimistic Locking?
6. When an `OptimisticLockException` is thrown, what should the application do?
7. What is Pessimistic Locking? How do you implement it in JPA?
8. What SQL statement does `LockModeType.PESSIMISTIC_WRITE` generate?
9. When would you choose Pessimistic Locking over Optimistic Locking?
10. Why is it dangerous to make an external API call inside a pessimistic lock?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Spring manages transactions declaratively using AOP proxies. Because JPA does not protect against the lost update problem by default, engineers must explicitly configure concurrency control. Optimistic Locking (using `@Version`) is highly performant and handles conflicts at the application level by throwing an exception when version numbers mismatch. Pessimistic Locking (`LockModeType.PESSIMISTIC_WRITE`) handles conflicts at the database level by issuing `SELECT ... FOR UPDATE`, blocking other transactions entirely. Optimistic locking should be the default choice, reserving pessimistic locking for short, high-conflict operations.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
