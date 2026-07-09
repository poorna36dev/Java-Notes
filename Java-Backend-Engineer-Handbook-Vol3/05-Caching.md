# Chapter 5: Hibernate Caching Architecture

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand the First-Level Cache, Second-Level Cache (L2), and Query Cache, and know when to use each |
| **Estimated Reading Time** | 45 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapter 2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.1 — Core Idea

To maximize performance, Hibernate tries to avoid hitting the database. It does this through a multi-tiered caching architecture. Understanding these tiers prevents you from over-engineering your application with external caches (like Redis) when Hibernate can do the job automatically, and prevents you from accidentally returning stale data to users.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.2 — First-Level Cache (L1 Cache)

The First-Level Cache is the **Persistence Context**. 
It is **enabled by default**, and you **cannot turn it off**.

### Scope
The L1 Cache is scoped to the `EntityManager` (or `Session`). In a typical web application, this means it lives for the duration of a **single database transaction** (a single HTTP request).

### Behavior
When you call `entityManager.find(User.class, 1L)`, Hibernate:
1. Checks the L1 Cache.
2. If found, returns the object immediately (no SQL).
3. If not found, runs a `SELECT` query, puts the result in the L1 Cache, and returns the object.

```java
@Transactional
public void doSomething() {
    // 1st call: Hits the database. Places User 1 in L1 Cache.
    User u1 = entityManager.find(User.class, 1L); 
    
    // 2nd call: Hits L1 Cache. NO database query is executed.
    User u2 = entityManager.find(User.class, 1L); 
    
    // u1 == u2 is TRUE. They point to the exact same memory address.
}
```

> **⚠️ WARNING**
> The L1 Cache is NOT shared across threads or transactions. If Request A and Request B execute at the exact same time, they each have their own `EntityManager` and their own L1 Cache. They will both hit the database. 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.3 — Second-Level Cache (L2 Cache)

The Second-Level Cache is an **Application-Level Cache**. 
It is **disabled by default**. You must configure an external provider (like Ehcache, Hazelcast, or Infinispan) to use it.

### Scope
The L2 Cache is shared across the entire `EntityManagerFactory`. This means it is shared across **all threads, all transactions, and all users**.

### Behavior
When L2 cache is enabled, the lookup order is:
1. Check L1 Cache.
2. If not found, check L2 Cache.
3. If not found, hit the Database. Put result in L2 Cache. Put result in L1 Cache.

```
┌────────────────────────────────────────────────────────┐
│                   CACHE ARCHITECTURE                   │
├────────────────────────────────────────────────────────┤
│                                                        │
│  Thread A                  Thread B                    │
│  [ EntityManager 1 ]       [ EntityManager 2 ]         │
│  [ L1 Cache (Tx scope) ]   [ L1 Cache (Tx scope) ]     │
│           │                         │                  │
│           └───────────┬─────────────┘                  │
│                       ▼                                │
│       [ SECOND LEVEL CACHE (App scope) ]               │
│               (Ehcache / Hazelcast)                    │
│                       │                                │
│                       ▼                                │
│                  [ DATABASE ]                          │
└────────────────────────────────────────────────────────┘
```

### Enabling L2 Cache

1. Add provider dependency (e.g., `hibernate-ehcache`).
2. Enable it in `application.properties`:
   ```properties
   spring.jpa.properties.hibernate.cache.use_second_level_cache=true
   spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.ehcache.EhCacheRegionFactory
   ```
3. Annotate the Entity:
   ```java
   @Entity
   @Cacheable // JPA Annotation
   @org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
   public class Country { ... }
   ```

> **🏭 PRODUCTION NOTE: When to use L2 Cache**
> Do not enable L2 cache for everything! Only enable it for entities that are **read often and modified rarely** (e.g., Countries, Currencies, Configuration Settings). Enabling L2 cache on highly volatile tables (like Orders or Messages) will actually *degrade* performance due to the overhead of constantly invalidating the cache.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.4 — The Query Cache

By default, the L2 cache only stores entities by their Primary Key (e.g., `find(User.class, 1)`). 

If you execute a JPQL query like `SELECT u FROM User u WHERE u.status = 'ACTIVE'`, Hibernate **will always hit the database**, even if L2 cache is enabled.

To cache the results of a query, you must enable the **Query Cache**.

1. Enable in properties:
   ```properties
   spring.jpa.properties.hibernate.cache.use_query_cache=true
   ```
2. Enable on the specific query in Java:
   ```java
   List<User> users = entityManager.createQuery("SELECT u FROM User u")
       .setHint("org.hibernate.cacheable", true)
       .getResultList();
   ```

**How Query Cache works internally:**
It does not cache the actual objects. It caches a map of:
`[Query String + Parameters] -> [List of Entity IDs]`

When the query is run again, Hibernate gets the list of IDs from the Query Cache, and then looks up the actual objects from the L2 Cache using those IDs. (Therefore, Query Cache requires L2 Cache to be enabled to be effective).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.5 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Assuming L1 Cache applies across requests | L1 Cache is cleared when the transaction ends | Rely on L2 Cache or Redis for cross-request caching |
| Enabling L2 Cache for every entity | Overhead of cache invalidation destroys performance on write-heavy tables | Only cache read-mostly data (reference data) |
| Forgetting Query Cache | L2 cache doesn't cache JPQL query results automatically | Enable `use_query_cache` and apply the query hint |
| Modifying database directly while L2 Cache is on | Hibernate doesn't know the DB changed; app serves stale data | If L2 is on, all modifications must go through Hibernate |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.6 — Interview Questions

1. Explain the difference between Hibernate's First-Level and Second-Level Cache.
2. What is the scope of the L1 Cache? Can you disable it?
3. If two different HTTP requests query `User ID=1` at the exact same time, will the second request hit the L1 cache of the first request?
4. What happens when you enable the Second-Level Cache?
5. When is it a bad idea to use the Second-Level Cache?
6. Does the L2 Cache automatically cache the results of JPQL queries?
7. How does the Query Cache work in conjunction with the L2 Cache?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Hibernate provides three caching tiers. The First-Level (L1) Cache is the Persistence Context, which is always enabled and scoped to the current transaction. The Second-Level (L2) Cache is an optional, application-wide cache that requires an external provider (like Ehcache) and should only be used for read-heavy, write-rarely entities. The Query Cache is an optional add-on to the L2 Cache that caches the Primary Keys returned by specific JPQL queries. 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
