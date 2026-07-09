# Chapter 3: Entity Relationships & The N+1 Problem

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master `@OneToMany`, `@ManyToOne`, `mappedBy`, Unidirectional vs. Bidirectional, Fetch Types, and fixing the N+1 Query Problem |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapter 2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.1 — Core Idea

In a relational database, tables are linked using Foreign Keys. In Java, objects are linked using object references. JPA provides four relationship annotations to map object graphs to foreign keys: `@OneToOne`, `@OneToMany`, `@ManyToOne`, and `@ManyToMany`. 

Getting relationships wrong is the #1 cause of performance issues in Hibernate, specifically due to the dreaded **N+1 Query Problem**.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.2 — Directionality (Who owns the relationship?)

In SQL, a foreign key has no "direction" — you can join from `orders` to `users` or `users` to `orders`. In Java, pointers are directional.

- **Unidirectional:** `Order` has a pointer to `User`, but `User` does not know about `Order`.
- **Bidirectional:** `Order` points to `User`, AND `User` has a `List<Order>`.

> **💡 CORE INSIGHT: The "Owning Side"**
> In a bidirectional relationship, JPA needs to know which side is responsible for updating the Foreign Key column in the database. **The side with the Foreign Key is ALWAYS the owning side.** The other side is the "inverse" side and must use the `mappedBy` attribute.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.3 — The Four Relationship Types

### 1. `@ManyToOne` (Most Common)
Many Orders belong to One User. The `orders` table holds the `user_id` foreign key. Therefore, `Order` is the owning side.

```java
@Entity
public class Order {
    @Id @GeneratedValue
    private Long id;

    // This is the OWNING side (it controls the foreign key)
    @ManyToOne
    @JoinColumn(name = "user_id") // Optional: specifies the FK column name
    private User user;
}
```

### 2. `@OneToMany` (Bidirectional Inverse Side)
One User has Many Orders. We want to access the orders from the User object. Because `Order` owns the relationship, `User` must use `mappedBy`.

```java
@Entity
public class User {
    @Id @GeneratedValue
    private Long id;

    // This is the INVERSE side. 
    // mappedBy = "user" means: "Look at the 'user' field in the Order 
    // class to find the configuration for this foreign key."
    @OneToMany(mappedBy = "user")
    private List<Order> orders = new ArrayList<>();
}
```

> **⚠️ WARNING**
> If you forget `mappedBy` on a bidirectional `@OneToMany`, Hibernate will think there are TWO separate relationships and will create a highly inefficient junction table (e.g., `user_orders` table) to manage them!

### 3. `@OneToOne`
One User has One Profile. `profiles` table has `user_id` (owning side).

```java
@Entity
public class Profile {
    @Id @GeneratedValue
    private Long id;

    @OneToOne
    @JoinColumn(name = "user_id")
    private User user; // Owning side
}

@Entity
public class User {
    @Id @GeneratedValue
    private Long id;

    @OneToOne(mappedBy = "user")
    private Profile profile; // Inverse side
}
```

### 4. `@ManyToMany`
Many Students take Many Courses. Requires a junction table (`student_courses`).

```java
@Entity
public class Student {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_courses",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private List<Course> courses = new ArrayList<>(); // Owning side
}

@Entity
public class Course {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany(mappedBy = "courses")
    private List<Student> students = new ArrayList<>(); // Inverse side
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.4 — FetchType: LAZY vs EAGER

When you load a `User` from the database, should JPA also load all of their `Order`s immediately?

| FetchType | Behavior | When SQL runs |
|-----------|----------|---------------|
| `EAGER` | Fetches associated entity immediately. | Runs JOIN or extra SELECT during the initial fetch. |
| `LAZY` | Fetches associated entity ONLY when accessed. | Injects a "Proxy" object. Runs SELECT only when a method (like `getOrders().size()`) is called. |

### The Default Rules:
- `@ManyToOne` and `@OneToOne` default to **EAGER**.
- `@OneToMany` and `@ManyToMany` default to **LAZY**.

> **🏭 PRODUCTION NOTE**
> **Rule of Thumb: Change ALL relationships to `FetchType.LAZY`.**
> `EAGER` fetching is dangerous. If User is EAGER to Orders, and Orders are EAGER to Items, fetching one User will download half the database into memory. EAGER loading completely destroys backend performance.

```java
// ALWAYS DO THIS
@ManyToOne(fetch = FetchType.LAZY)
private User user;
```

### The LazyInitializationException
If you use `FetchType.LAZY` (which you should), you will eventually see this exception.

It happens when:
1. You fetch a `User` in a `@Transactional` service method.
2. The transaction ends and the Persistence Context closes. The `User` is now Detached.
3. The `User` is passed to the Controller or View layer.
4. The View layer calls `user.getOrders().size()`.
5. JPA tries to load the orders, but there is no database connection/transaction anymore! Boom: `LazyInitializationException`.

**How to fix it:** Initialize the collection *while still inside the transaction*.

```java
@Transactional
public User getUserWithOrders(Long id) {
    User user = entityManager.find(User.class, id);
    user.getOrders().size(); // Forces initialization
    return user;
}
```
*(Note: A better way to fix this is using `JOIN FETCH` in JPQL, discussed in the next chapter).*

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.5 — The N+1 Query Problem

This is the most notorious performance killer in ORM.

**The Scenario:** You have `FetchType.LAZY`. You want to list 100 Orders and print the name of the User who placed each order.

```java
List<Order> orders = entityManager.createQuery("SELECT o FROM Order o", Order.class).getResultList();
// Runs 1 Query: SELECT * FROM orders; (Returns 100 orders)

for (Order order : orders) {
    System.out.println(order.getUser().getName()); 
    // Wait... the User is LAZY. Hibernate must fetch it now!
    // Runs 1 Query: SELECT * FROM users WHERE id = ?
}
```

**The Result:** 
- 1 query to get 100 orders.
- 100 queries to get the user for each order.
- **Total: 101 queries (N+1 queries).**

This causes extreme database load and slow response times.

### The Solution: JOIN FETCH

You fix N+1 by telling Hibernate to load the associated entity in the *same query* using a SQL `JOIN`.

```java
// Fix using JPQL JOIN FETCH
List<Order> orders = entityManager.createQuery(
    "SELECT o FROM Order o JOIN FETCH o.user", Order.class).getResultList();

// Runs exactly ONE query: 
// SELECT o.*, u.* FROM orders o INNER JOIN users u ON o.user_id = u.id;

for (Order order : orders) {
    System.out.println(order.getUser().getName()); 
    // No extra query! User is already initialized.
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.6 — Cascading

When you perform an action (like `persist` or `remove`) on a parent entity, should that action cascade down to its children?

```java
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Order> orders = new ArrayList<>();
```

| CascadeType | Behavior |
|-------------|----------|
| `PERSIST` | `entityManager.persist(user)` also persists all new `orders`. |
| `REMOVE` | `entityManager.remove(user)` also deletes all `orders`. |
| `MERGE` | `entityManager.merge(user)` also merges all `orders`. |
| `ALL` | Includes all of the above. |

**Orphan Removal:**
If `orphanRemoval = true`, removing an `Order` from the `user.getOrders()` list tells JPA to automatically generate a `DELETE FROM orders` SQL statement. 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.7 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Forgetting `mappedBy` on bidirectional relationships | Creates a useless junction table (e.g., `user_orders`). | Always use `mappedBy` on the inverse (non-FK) side. |
| Using `FetchType.EAGER` | Loads massive object graphs, destroying performance. | Always use `FetchType.LAZY`. Fetch required data using `JOIN FETCH`. |
| Ignoring the N+1 Problem | Triggers hundreds of queries in a loop. | Use JPQL `JOIN FETCH` or EntityGraphs when accessing associated data in collections. |
| Exposing Lazy Proxies to the Controller | Triggers `LazyInitializationException` outside transaction. | Initialize required data in the Service layer, or map entities to DTOs before returning. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.8 — Interview Questions

1. What does the `mappedBy` attribute do in JPA?
2. Which side of a relationship is the "owning" side? How do you identify it?
3. What is the difference between `FetchType.EAGER` and `FetchType.LAZY`?
4. What is the default FetchType for `@ManyToOne`? For `@OneToMany`?
5. Explain the N+1 Query problem. How do you detect it, and how do you fix it?
6. What is a `LazyInitializationException`? Why does it happen?
7. What does `CascadeType.ALL` do?
8. What is the difference between `CascadeType.REMOVE` and `orphanRemoval=true`?
9. Why should you avoid bidirectional `@ManyToMany` relationships if possible?
10. How do you implement a bidirectional relationship correctly in Java? (Hint: utility methods that update both sides of the pointer).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

JPA uses annotations to map Java object graphs to SQL foreign keys. In bidirectional relationships, the side containing the foreign key is the "owning" side, and the other side must use `mappedBy`. Data should always be loaded lazily (`FetchType.LAZY`) to prevent pulling the entire database into memory. Accessing uninitialized lazy data outside a transaction causes a `LazyInitializationException`. Accessing lazy data in a loop causes the notorious N+1 Query problem, which must be fixed using `JOIN FETCH` queries.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
