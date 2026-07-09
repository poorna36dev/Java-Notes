# Chapter 4: JPQL and Data Retrieval

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master JPQL syntax, parameter binding, JOIN FETCH, and Native Queries |
| **Estimated Reading Time** | 60 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapter 3, Basic SQL |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.1 — Core Idea

JPA allows you to fetch entities by ID (`entityManager.find()`), but to search by other fields, you need a query language. **JPQL (Java Persistence Query Language)** looks like SQL, but it queries **Java Entity objects**, not database tables. 

Hibernate parses your JPQL, checks it against your entity mappings, and translates it into database-specific SQL.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.2 — JPQL vs SQL

| Concept | SQL | JPQL |
|---------|-----|------|
| **Target** | Database Tables | Java Entities |
| **Columns** | Table Column Names (`first_name`) | Java Field Names (`firstName`) |
| **Result** | Rows of primitive data | Strongly typed Java Objects (`List<User>`) |
| **Relationships** | `JOIN` on foreign keys | Path expressions (`user.address.city`) |

### Basic Syntax

```sql
-- SQL
SELECT * FROM users WHERE email_address = 'admin@mail.com';
```

```java
// JPQL
// Note: 'User' is the class name, 'u' is an alias, 'email' is the field name
String jpql = "SELECT u FROM User u WHERE u.email = 'admin@mail.com'";

// Execution
List<User> users = entityManager.createQuery(jpql, User.class).getResultList();
```

> **💡 CORE INSIGHT**
> In JPQL, you MUST use an alias (e.g., `u`). You cannot write `SELECT * FROM User`. You must write `SELECT u FROM User u`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.3 — Parameter Binding (Preventing Injection)

Just like in raw JDBC, you must never concatenate strings to form queries in JPQL. Use named parameters.

```java
// WRONG (SQL Injection vulnerability!)
String bad = "SELECT u FROM User u WHERE u.email = '" + userInput + "'";

// CORRECT (Named Parameters)
String jpql = "SELECT u FROM User u WHERE u.email = :email AND u.status = :status";

List<User> users = entityManager.createQuery(jpql, User.class)
    .setParameter("email", "admin@mail.com")
    .setParameter("status", Status.ACTIVE)
    .getResultList();
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.4 — JOIN FETCH (The Most Important JPQL Feature)

As discussed in Chapter 3, `JOIN FETCH` is the primary weapon against the N+1 Query Problem. It tells Hibernate to execute a SQL `JOIN` and use the resulting columns to initialize the proxy of a lazy relationship.

```java
// JPQL with JOIN FETCH
String jpql = "SELECT u FROM User u JOIN FETCH u.orders WHERE u.id = :id";

User user = entityManager.createQuery(jpql, User.class)
    .setParameter("id", 1L)
    .getSingleResult();

// The user.orders collection is now fully populated.
// Accessing it will NOT trigger another query.
System.out.println(user.getOrders().size());
```

> **⚠️ WARNING**
> Do not use `JOIN FETCH` if you are using pagination (`setMaxResults()`). Hibernate will execute the query *without* limits, pull the entire cartesian product into application memory, and do the pagination in Java. This will cause an `OutOfMemoryError` in production. For pagination with collections, use `@EntityGraph` or batch fetching instead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.5 — Projections (Fetching specific fields)

Sometimes you don't want a heavy, managed `User` entity. You just want a quick list of names and emails to display on a dashboard. Returning Managed entities is wasteful. You should use a **Projection**.

**Method 1: DTO Constructor Expression**

```java
// 1. Create a plain Java class (DTO)
public class UserSummary {
    private String name;
    private String email;
    public UserSummary(String name, String email) { ... }
}

// 2. Query directly into the DTO using the NEW keyword
String jpql = "SELECT new com.example.dto.UserSummary(u.name, u.email) FROM User u";

List<UserSummary> summaries = entityManager.createQuery(jpql, UserSummary.class)
    .getResultList();
```

> **🏭 PRODUCTION NOTE**
> Using Constructor Projections for read-only data is significantly faster than fetching Managed entities because the returned objects are not stored in the Persistence Context, bypassing the dirty-checking overhead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.6 — Native Queries

Sometimes JPQL isn't enough. You might need to use database-specific features (like PostgreSQL JSONB operators, or complex window functions) that JPQL doesn't support.

You can drop down to raw SQL using Native Queries.

```java
String sql = "SELECT * FROM users WHERE email_address = :email";

// Note: createNativeQuery instead of createQuery
User user = (User) entityManager.createNativeQuery(sql, User.class)
    .setParameter("email", "admin@mail.com")
    .getSingleResult();
```

> **⚠️ WARNING**
> Native queries tie your application to a specific database vendor. If you write PostgreSQL-specific SQL, you cannot easily migrate to MySQL. Use JPQL by default, and Native Queries only when absolutely necessary.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.7 — The Criteria API

The Criteria API allows you to build queries programmatically (type-safe) instead of writing string-based JPQL. It is notoriously verbose and hard to read, but it is useful for building dynamic queries (e.g., search filters where parameters are optional).

```java
// Example: Dynamically building SELECT u FROM User u WHERE u.name = 'Alice'
CriteriaBuilder cb = entityManager.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);
Root<User> root = cq.from(User.class);

cq.select(root).where(cb.equal(root.get("name"), "Alice"));

List<User> users = entityManager.createQuery(cq).getResultList();
```

*(In modern projects, most teams avoid raw Criteria API and use QueryDSL or Spring Data JPA Specifications instead for dynamic queries).*

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.8 — Interview Questions

1. What is the difference between JPQL and SQL?
2. How do you prevent SQL injection in JPQL?
3. What is the purpose of `JOIN FETCH`? What problem does it solve?
4. Why should you not use `JOIN FETCH` combined with pagination (`setFirstResult`/`setMaxResults`)?
5. What is a Projection in JPA? Why is it better for read-only operations than fetching Entities?
6. How do you execute a database-specific SQL function in JPA?
7. What is the Criteria API? When would you use it instead of JPQL strings?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

JPQL queries Java Entity objects rather than database tables. It abstracts away SQL dialects, allowing your code to be database-agnostic. Always use named parameters (`:paramName`) to prevent injection. The `JOIN FETCH` clause is essential for solving the N+1 query problem by initializing lazy relationships in a single SQL query. For read-only views, Constructor Projections are faster and consume less memory than Managed Entities. When JPQL is insufficient, Native Queries provide a fallback to raw SQL.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
