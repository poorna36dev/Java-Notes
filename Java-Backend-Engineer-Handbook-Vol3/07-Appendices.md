# Appendix A: Complete JPA & Hibernate Cheat Sheet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Entity Mapping

```java
@Entity
@Table(name = "users") // Optional if table name matches class
public class User {

    // Primary Key (Identity strategy disables batch inserts)
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Field Mapping
    @Column(name = "email_address", nullable = false, unique = true)
    private String email;

    // Ignored by JPA
    @Transient
    private String temporaryToken;
    
    // Required by JPA!
    protected User() {}
}
```

## Relationships

```java
// 1. ManyToOne (Owning side - holds foreign key)
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "department_id")
private Department department;

// 2. OneToMany (Inverse side - uses mappedBy)
@OneToMany(mappedBy = "department", cascade = CascadeType.ALL, orphanRemoval = true)
private List<User> users = new ArrayList<>();

// 3. OneToOne (Owning side)
@OneToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "profile_id")
private Profile profile;

// 4. ManyToMany (Avoid if possible, requires JoinTable)
@ManyToMany
@JoinTable(
    name = "user_roles",
    joinColumns = @JoinColumn(name = "user_id"),
    inverseJoinColumns = @JoinColumn(name = "role_id")
)
private List<Role> roles = new ArrayList<>();
```

## EntityManager Operations

```java
// Fetch by ID (Hits L1 Cache first)
User u = em.find(User.class, 1L);

// Save new entity
em.persist(newUser);

// Delete entity
em.remove(existingUser);

// Re-attach detached entity
User managed = em.merge(detachedUser);

// Synchronize context to DB (executes SQL, but doesn't commit transaction)
em.flush();
```

## JPQL & Projections

```java
// Basic Query with Named Parameters
String q = "SELECT u FROM User u WHERE u.status = :status";
List<User> activeUsers = em.createQuery(q, User.class)
                           .setParameter("status", "ACTIVE")
                           .getResultList();

// Solving N+1 with JOIN FETCH
String q2 = "SELECT o FROM Order o JOIN FETCH o.user WHERE o.id = :id";
Order o = em.createQuery(q2, Order.class)
            .setParameter("id", 1L)
            .getSingleResult();

// Constructor Projection (Faster for read-only)
String q3 = "SELECT new com.app.dto.UserDTO(u.name, u.email) FROM User u";
List<UserDTO> dtos = em.createQuery(q3, UserDTO.class).getResultList();
```

## Concurrency & Locking

```java
// Optimistic Locking (Add to Entity class)
@Version
private Integer version;

// Pessimistic Locking (Acquire lock on read)
Order o = em.find(Order.class, 1L, LockModeType.PESSIMISTIC_WRITE);
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix B: 100 Flashcards

## Core JPA Concepts (1–15)

| # | Front | Back |
|---|-------|------|
| 1 | JPA vs Hibernate? | JPA is the specification/interface; Hibernate is the implementation. |
| 2 | What is the ORM Mismatch? | OOP uses graphs/references; SQL uses flat tables/foreign keys. |
| 3 | What is an Entity? | A Java class mapped to a database table. |
| 4 | What is the Persistence Context? | An in-memory cache (L1 cache) that tracks entity state during a transaction. |
| 5 | Required constructor for Entity? | A no-argument constructor (can be `protected`). |
| 6 | Purpose of `@Transient`? | Marks a field to be ignored by JPA (not saved to DB). |
| 7 | `GenerationType.IDENTITY` downside? | Disables Hibernate's ability to batch `INSERT` statements. |
| 8 | Four Entity States? | New (Transient), Managed (Persistent), Detached, Removed. |
| 9 | What is Dirty Checking? | JPA automatically generates `UPDATE` statements for modified Managed entities upon flush. |
| 10 | `flush()` vs `commit()`? | `flush()` sends SQL to DB; `commit()` makes changes permanent. |
| 11 | What is a Detached entity? | Has a DB row, but no longer tracked by the Persistence Context (Tx ended). |
| 12 | How to update a Detached entity? | Re-attach it using `entityManager.merge()`. |
| 13 | Does `merge()` update the DB immediately? | No, it copies state to a managed instance, which updates on commit. |
| 14 | Identity Guarantee in JPA? | Calling `find(ID)` twice in one Tx returns the exact same object reference. |
| 15 | Can an Entity class be final? | No, Hibernate needs to create proxy subclasses for lazy loading. |

## Relationships & Fetching (16–35)

| # | Front | Back |
|---|-------|------|
| 16 | What is the "owning" side of a relationship? | The side that holds the Foreign Key in the database. |
| 17 | What does `mappedBy` do? | Marks the inverse side of a bidirectional relationship; points to owning field. |
| 18 | Default FetchType for `@ManyToOne`? | EAGER |
| 19 | Default FetchType for `@OneToMany`? | LAZY |
| 20 | Best practice for FetchType? | Set ALL relationships to `FetchType.LAZY`. |
| 21 | What is a Proxy object? | A generated subclass Hibernate uses to intercept calls and load lazy data. |
| 22 | Cause of `LazyInitializationException`? | Accessing a lazy collection outside of an active transaction. |
| 23 | What is the N+1 Query Problem? | 1 query to get N parents, N queries to get their lazy children. |
| 24 | How to fix N+1 Query Problem? | Use `JOIN FETCH` in JPQL. |
| 25 | What does `CascadeType.ALL` do? | Persists/Removes/Merges child entities when parent is modified. |
| 26 | `orphanRemoval = true` vs `Cascade.REMOVE`? | Orphan removal deletes child if removed from collection; Cascade deletes child if parent is deleted. |
| 27 | When to use `@JoinColumn`? | To specify the exact name of the foreign key column. |
| 28 | Why avoid bidirectional `@ManyToMany`? | Complex to manage, requires junction table, poor performance. |
| 29 | JPQL vs SQL? | JPQL queries Java Entities/fields; SQL queries DB Tables/columns. |
| 30 | How to prevent SQL injection in JPQL? | Use named parameters (`:paramName`). |
| 31 | Why use Constructor Projections? | Faster/less memory for read-only data; avoids Persistence Context overhead. |
| 32 | Native Query vs JPQL? | Native query runs raw DB-specific SQL; ties app to DB vendor. |
| 33 | Criteria API purpose? | Building dynamic, type-safe queries programmatically. |
| 34 | Why not `JOIN FETCH` with pagination? | Hibernate pulls all data into memory to paginate, causing OOM errors. |
| 35 | In JPQL, can you write `SELECT *`? | No, must use alias: `SELECT u FROM User u`. |

## Caching & Concurrency (36–50)

| # | Front | Back |
|---|-------|------|
| 36 | What is the L1 Cache? | The Persistence Context. Always on. Scoped to the transaction. |
| 37 | What is the L2 Cache? | Application-wide cache (Ehcache, etc.). Off by default. |
| 38 | When to use L2 Cache? | Read-heavy, write-rarely reference data (e.g., Countries). |
| 39 | Does L2 Cache store JPQL query results? | No, you must explicitly enable the Query Cache for that. |
| 40 | Spring AOP Proxy problem? | `@Transactional` fails if a method calls another method in the same class. |
| 41 | What is a Lost Update? | Two threads read row, modify, and save. Last commit overwrites the first. |
| 42 | Does MVCC prevent lost updates? | No, MVCC only guarantees consistent reads. |
| 43 | Optimistic Locking mechanism? | Adds a `@Version` column. Throws exception if version changes between read/write. |
| 44 | Pessimistic Locking mechanism? | Acquires DB lock (`SELECT ... FOR UPDATE`) when reading row. |
| 45 | `PESSIMISTIC_WRITE` SQL equivalent? | `FOR UPDATE` |
| 46 | Default choice for concurrency control? | Optimistic Locking (highly scalable, no DB locks). |
| 47 | Danger of Pessimistic Locking? | Holding lock while calling external API exhausts connection pool. |
| 48 | How to handle `OptimisticLockException`? | Catch it and return 409 Conflict to client, or retry. |
| 49 | What is a Database Deadlock? | Two transactions circularly wait for each other's pessimistic locks. |
| 50 | Does `flush()` release pessimistic locks? | No, only `commit()` or `rollback()` releases DB locks. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix C: 50 Self-Test Questions

1. Explain the Object-Relational Impedance Mismatch. Name three specific mismatches.
2. What is the difference between JPA, Hibernate, and Spring Data JPA?
3. Write a minimal Java class annotated as a JPA Entity.
4. Why must every Entity have a no-argument constructor?
5. How does `GenerationType.IDENTITY` differ from `GenerationType.SEQUENCE`?
6. Explain the four states of the Entity Lifecycle.
7. What is the Persistence Context? What two guarantees does it provide?
8. Explain how Dirty Checking works in Hibernate.
9. What is the difference between `entityManager.flush()` and `entityManager.commit()`?
10. Describe the process of updating a Detached entity using `merge()`.
11. How do you identify the "owning side" of a bidirectional relationship?
12. What happens if you forget the `mappedBy` attribute on a `@OneToMany` relationship?
13. Contrast `FetchType.EAGER` and `FetchType.LAZY`.
14. Why is `FetchType.EAGER` considered a severe anti-pattern in backend development?
15. What causes a `LazyInitializationException`? How do you resolve it?
16. Describe the N+1 Query Problem in detail. Provide a code example.
17. How does a JPQL `JOIN FETCH` solve the N+1 problem?
18. What is the difference between `CascadeType.REMOVE` and `orphanRemoval=true`?
19. How does JPQL differ from raw SQL?
20. Write a JPQL query that takes a named parameter for an email address.
21. What is a Constructor Projection (DTO Projection)? When should you use it?
22. Why is using `JOIN FETCH` combined with `setMaxResults()` (pagination) dangerous?
23. What is a Native Query? When is it appropriate to use one?
24. Explain the scope of the First-Level (L1) Cache. Can it be disabled?
25. Explain the scope of the Second-Level (L2) Cache. How do you enable it?
26. What type of entities are good candidates for the L2 Cache?
27. How does the Hibernate Query Cache work in conjunction with the L2 Cache?
28. Explain how Spring's `@Transactional` annotation works under the hood using AOP proxies.
29. What is the "Self-Invocation" problem with Spring transactions?
30. What is the Lost Update problem? Why doesn't standard MVCC prevent it?
31. How do you implement Optimistic Locking in JPA?
32. What SQL does Hibernate generate when performing an Optimistic Lock update?
33. What should your application do when an `OptimisticLockException` is thrown?
34. How do you implement Pessimistic Locking in JPA?
35. What SQL does `LockModeType.PESSIMISTIC_WRITE` generate?
36. Contrast Optimistic and Pessimistic Locking. When would you choose one over the other?
37. Why is it extremely dangerous to make an HTTP call while holding a Pessimistic Lock?
38. Does `entityManager.persist()` immediately execute an `INSERT` statement? Why or why not?
39. What happens to the Persistence Context if an exception is thrown during a transaction?
40. Is the `EntityManager` thread-safe?
41. How does Hibernate implement a Lazy relationship at the Java level? (Hint: Proxies).
42. Can you perform bulk updates (e.g., setting 10,000 users to inactive) using Dirty Checking? Why is it a bad idea?
43. What is the difference between `@Entity` and `@Table`?
44. How does JPA handle mapping Java `Enums` to the database? (Hint: `@Enumerated`).
45. Why should you use Wrapper types (`Long`, `Integer`) instead of primitives (`long`, `int`) for Entity fields?
46. What is a bidirectional relationship? Why do you need utility methods (add/remove) to manage them?
47. What does the `@Transient` annotation do?
48. Can multiple transactions share the same L1 Cache?
49. What is a Database Deadlock? How does pessimistic locking contribute to it?
50. Why do ORMs exist if raw JDBC and SQL are faster?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix D: Glossary

| Term | Definition |
|------|-----------|
| **AOP Proxy** | Wrapper object created by Spring to intercept method calls (used for `@Transactional`). |
| **Criteria API** | JPA API for constructing dynamic, type-safe queries programmatically. |
| **Detached Entity** | Object with a DB row that is no longer tracked by the Persistence Context. |
| **Dirty Checking** | Mechanism where JPA compares managed entities to their initial state and generates `UPDATE` SQL on flush. |
| **DTO** | Data Transfer Object. A plain Java class used to carry data, often populated via Projections. |
| **EAGER Fetching** | Fetch strategy that loads associated entities immediately via SQL JOINs. |
| **Entity** | A Java class mapped to a database table. |
| **EntityManager** | The JPA interface used to interact with the Persistence Context. |
| **First-Level Cache** | The Persistence Context. Transaction-scoped cache enabled by default. |
| **Flush** | The process of synchronizing the in-memory Persistence Context with the database via SQL statements. |
| **Hibernate** | The most popular implementation of the JPA specification. |
| **Inverse Side** | The side of a bidirectional relationship that does NOT hold the foreign key. Marked with `mappedBy`. |
| **JOIN FETCH** | JPQL clause that fetches associated lazy entities in a single SQL query, solving N+1. |
| **JPA** | Java Persistence API. The standard Java specification for ORM. |
| **JPQL** | Java Persistence Query Language. An object-oriented query language syntax. |
| **LAZY Fetching** | Fetch strategy that loads associated entities only when their getter methods are called. |
| **Managed Entity** | An entity tracked by the Persistence Context. Changes will be dirty-checked. |
| **N+1 Problem** | Performance issue where 1 query fetches N objects, triggering N additional queries to fetch their associations. |
| **Optimistic Locking** | Concurrency strategy using a `@Version` field to prevent lost updates without DB locks. |
| **ORM** | Object-Relational Mapping. Bridging object-oriented code and relational databases. |
| **Owning Side** | The side of a bidirectional relationship that holds the database foreign key. |
| **Pessimistic Locking** | Concurrency strategy using database-level locks (`FOR UPDATE`) to prevent lost updates. |
| **Persistence Context** | The in-memory cache managed by the EntityManager tracking entity state. |
| **Projection** | Fetching specific fields directly into a DTO instead of fetching a full Managed Entity. |
| **Proxy** | A dynamic subclass created by Hibernate to intercept method calls for Lazy loading. |
| **Second-Level Cache** | Application-wide cache (e.g., Ehcache) shared across all transactions. Disabled by default. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## End of Volume 3

> *"ORM is the Vietnam of Computer Science. It represents a quagmire which starts well, gets more complicated as time passes, and before long entraps its users in a commitment that has no clear derivation, no clear policy, and no clear payoff."*
> — Ted Neward

You now possess the knowledge to navigate the ORM quagmire. You understand that Hibernate is a state management system, not just a SQL generator. You know how to track entities through the Persistence Context, manage relationships without triggering the N+1 problem, optimize fetching with JPQL, and ensure data integrity under concurrent load using optimistic locking.

In the upcoming **Volume 4**, we will step outside the database and into the web layer: **Spring Boot, REST APIs, HTTP, and Web Security.**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
