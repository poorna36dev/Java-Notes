# Chapter 6: JDBC — Connecting Java to Databases

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master the JDBC API, connection pooling (HikariCP), PreparedStatement, result set processing, and the DAO pattern |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Java Core, SQL Basics |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.1 — Core Idea

JDBC (Java Database Connectivity) is the standard Java API for communicating with relational databases. It provides a **uniform interface** — your Java code looks the same whether you're connecting to MySQL, PostgreSQL, or Oracle. You only need to swap the database-specific driver.

While modern frameworks (Hibernate, Spring Data JPA) hide JDBC behind abstractions, every backend engineer must understand raw JDBC. When ORMs generate slow queries or behave unexpectedly, you debug at the JDBC level.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.2 — JDBC Architecture

JDBC uses an **Interface-Driver** architecture:

1. **JDBC API (`java.sql`)**: Interfaces defined by Java (e.g., `Connection`, `Statement`, `ResultSet`).
2. **JDBC Driver**: Concrete implementations of those interfaces provided by the database vendor (e.g., MySQL Connector/J).

```
┌──────────────────────────────────────────────────┐
│                 JDBC ARCHITECTURE                │
├──────────────────────────────────────────────────┤
│                                                  │
│  Your Java Code (uses java.sql interfaces)       │
│         │                                        │
│         ▼                                        │
│  JDBC API (java.sql.DriverManager, Connection)   │
│         │                                        │
│         ▼                                        │
│  JDBC Driver (com.mysql.cj.jdbc.Driver)          │
│  (Translates Java calls to DB-specific network   │
│   protocol)                                      │
│         │                                        │
│         ▼                                        │
│  Database (MySQL Server)                         │
└──────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.3 — The JDBC Workflow (The Hard Way)

Here is how you execute a query using raw JDBC without connection pooling. **(Do not do this in production!)**

```java
public User findUserByEmail(String email) {
    User user = null;
    String url = "jdbc:mysql://localhost:3306/ecommerce";
    String user = "root";
    String pass = "password";
    
    String sql = "SELECT id, name, email FROM users WHERE email = ?";

    // 1. Establish connection (EXPENSIVE!)
    try (Connection conn = DriverManager.getConnection(url, user, pass);
         // 2. Prepare statement (PREVENTS SQL INJECTION)
         PreparedStatement pstmt = conn.prepareStatement(sql)) {
         
        // 3. Bind parameters
        pstmt.setString(1, email);
        
        // 4. Execute query
        try (ResultSet rs = pstmt.executeQuery()) {
            // 5. Process result set
            if (rs.next()) {
                user = new User(
                    rs.getLong("id"),
                    rs.getString("name"),
                    rs.getString("email")
                );
            }
        }
    } catch (SQLException e) {
        throw new RuntimeException("Database error", e);
    }
    
    return user;
}
```

> **💡 CORE INSIGHT**
> The `try-with-resources` block automatically closes the `ResultSet`, `PreparedStatement`, and `Connection` in reverse order. If you don't close them, you leak resources and eventually crash the database or the application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.4 — Why We Need Connection Pools

Opening a database connection involves:
1. TCP three-way handshake
2. Database authentication (user/password)
3. Allocation of a thread on the database server
4. Allocation of memory buffers

This process takes **10–50ms**. If your query only takes **1ms**, spending 50ms just to connect is terrible. For 1,000 concurrent users, opening 1,000 new connections will crash the database.

### The Solution: Connection Pooling (HikariCP)

A connection pool maintains a pool of **already open, reusable connections**.

```
┌──────────────────────────────────────────────────┐
│               CONNECTION POOL                    │
├──────────────────────────────────────────────────┤
│                                                  │
│  App Thread 1 ──(borrows)──> [ Connection 1 ]    │
│  App Thread 2 ──(borrows)──> [ Connection 2 ]    │
│  App Thread 3 ──(waits)      [ Connection 3 ]    │
│                              [ Connection 4 ]    │
│                                                  │
│  When Thread 1 calls conn.close(), it DOES NOT   │
│  close the TCP connection. It simply returns     │
│  the connection to the pool for reuse.           │
└──────────────────────────────────────────────────┘
```

**HikariCP** is the industry standard (default in Spring Boot).

```java
// Production configuration using HikariCP
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:mysql://localhost:3306/ecommerce");
config.setUsername("root");
config.setPassword("password");

// Critical pool settings
config.setMaximumPoolSize(10);        // Max open connections
config.setConnectionTimeout(30000);   // Max wait time for a connection (30s)
config.setIdleTimeout(600000);        // Close idle connections after 10m
config.setMaxLifetime(1800000);       // Retire connections after 30m

DataSource dataSource = new HikariDataSource(config);

// Usage:
try (Connection conn = dataSource.getConnection()) {
    // execute queries...
} // conn.close() returns it to the pool
```

> **🏭 PRODUCTION NOTE**
> **Pool size is often much smaller than you think.** A pool of 10 connections can easily handle thousands of requests per second. Formula: `connections = ((core_count * 2) + effective_spindle_count)`. For a 4-core server, 10–20 connections is optimal. Setting it to 1000 causes context-switching overhead and kills database throughput.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.5 — Statement vs PreparedStatement

**Never use `Statement`. Always use `PreparedStatement`.**

### The Danger of `Statement` (SQL Injection)

```java
// WRONG! VULNERABLE TO SQL INJECTION
String email = "admin@mail.com' OR '1'='1"; // User input
String sql = "SELECT * FROM users WHERE email = '" + email + "'";

Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);

// Executed SQL: 
// SELECT * FROM users WHERE email = 'admin@mail.com' OR '1'='1'
// Returns ALL users!
```

### The Safety of `PreparedStatement`

```java
// CORRECT! SAFE FROM INJECTION
String email = "admin@mail.com' OR '1'='1"; // User input
String sql = "SELECT * FROM users WHERE email = ?";

PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, email); // Binds as a literal string, NOT executable code
ResultSet rs = pstmt.executeQuery();

// Database looks for a user whose literal email address is exactly 
// "admin@mail.com' OR '1'='1" (which doesn't exist).
```

### Why PreparedStatement is Better
1. **Security**: Prevents SQL injection by separating code (SQL) from data (parameters).
2. **Performance**: The database parses, compiles, and caches the query plan once. Subsequent executions with different parameters bypass parsing.
3. **Readability**: No messy string concatenation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.6 — Processing ResultSets

A `ResultSet` maintains a cursor pointing to its current row of data. Initially, it points *before* the first row.

```java
String sql = "SELECT id, name, created_at FROM users";

try (PreparedStatement pstmt = conn.prepareStatement(sql);
     ResultSet rs = pstmt.executeQuery()) {
     
    List<User> users = new ArrayList<>();
    
    // rs.next() moves cursor forward. Returns true if row exists.
    while (rs.next()) {
        User user = new User();
        // Extract by column name (safer than by index)
        user.setId(rs.getLong("id"));
        user.setName(rs.getString("name"));
        // Use java.time API for dates (Java 8+)
        user.setCreatedAt(rs.getObject("created_at", LocalDateTime.class));
        
        users.add(user);
    }
    return users;
}
```

> **⚠️ WARNING**
> `ResultSet` holds a lock on database resources. If you iterate through a million rows, you hold that connection open. Process `ResultSet` quickly, map it to Java objects, and let it close.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.7 — Batch Processing

Inserting 1,000 rows individually requires 1,000 network round trips. **Batching** sends them all in one trip.

```java
String sql = "INSERT INTO events (type, payload) VALUES (?, ?)";

try (PreparedStatement pstmt = conn.prepareStatement(sql)) {
    int count = 0;
    
    for (Event event : events) {
        pstmt.setString(1, event.getType());
        pstmt.setString(2, event.getPayload());
        
        pstmt.addBatch();  // Add to batch buffer
        
        // Execute batch every 500 rows to avoid memory exhaustion
        if (++count % 500 == 0) {
            pstmt.executeBatch();
        }
    }
    
    // Execute remaining rows
    pstmt.executeBatch();
}
```

> **🏭 PRODUCTION NOTE**
> For MySQL, batching is ignored unless you add `rewriteBatchedStatements=true` to your JDBC URL!
> `jdbc:mysql://localhost:3306/db?rewriteBatchedStatements=true`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.8 — The Data Access Object (DAO) Pattern

Backend architecture separates business logic from database access using the **DAO Pattern** (often called the Repository Pattern in Spring).

```
┌──────────────────────────────────────────────────┐
│                  ARCHITECTURE                    │
├──────────────────────────────────────────────────┤
│                                                  │
│  Controller (HTTP handling)                      │
│        │                                         │
│        ▼                                         │
│  Service (Business logic, Transactions)          │
│        │                                         │
│        ▼                                         │
│  DAO / Repository (SQL, JDBC execution)          │
│        │                                         │
│        ▼                                         │
│  Database                                        │
└──────────────────────────────────────────────────┘
```

### Example UserDAO

```java
public class UserDao {
    private final DataSource dataSource; // Injected connection pool

    public UserDao(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public Optional<User> findById(long id) {
        String sql = "SELECT id, name, email FROM users WHERE id = ?";
        
        try (Connection conn = dataSource.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
             
            pstmt.setLong(1, id);
            
            try (ResultSet rs = pstmt.executeQuery()) {
                if (rs.next()) {
                    return Optional.of(mapRowToUser(rs));
                }
                return Optional.empty();
            }
        } catch (SQLException e) {
            throw new DataAccessException("Failed to find user by ID", e);
        }
    }

    // Centralized mapping logic
    private User mapRowToUser(ResultSet rs) throws SQLException {
        return new User(
            rs.getLong("id"),
            rs.getString("name"),
            rs.getString("email")
        );
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.9 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| String concatenation for SQL | SQL Injection vulnerability | Always use `PreparedStatement` with `?` bind variables |
| Not using try-with-resources | Connection leaks crash the DB | Always use `try (Connection c = ...)` |
| Creating connections manually | 50ms overhead per query | Use a Connection Pool (HikariCP) |
| Huge connection pool size | Context switching kills DB performance | Small pool (10-20) is usually best |
| Catching SQLException and ignoring it | Silently fails | Throw custom unchecked exception |
| Forgetting `rewriteBatchedStatements=true` | Batching runs row-by-row anyway | Add parameter to MySQL JDBC URL |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.10 — Interview Questions

1. What is JDBC and what is its architecture?
2. What is the difference between `Statement` and `PreparedStatement`?
3. What is SQL Injection and how do you prevent it in Java?
4. What is a Connection Pool? Why is it essential for performance?
5. How do you size a connection pool for production?
6. Why is HikariCP the industry standard connection pool?
7. How does `try-with-resources` relate to JDBC?
8. What does `ResultSet.next()` do? What does it return?
9. How do you handle database dates and times in modern Java?
10. What is batch processing? How do you implement it in JDBC?
11. What URL parameter is required for batching to work in MySQL?
12. What is the DAO (Data Access Object) pattern?
13. How do you retrieve an auto-generated primary key after an INSERT?
14. What is a DataSource? How does it differ from DriverManager?
15. Why should you wrap `SQLException` in a custom `RuntimeException`?
16. How does a connection pool handle a disconnected database?
17. What is `ResultSetMetaData` and when would you use it?
18. What happens if you don't close a `ResultSet`?
19. How do you execute a stored procedure using JDBC?
20. Why do ORMs like Hibernate still rely on JDBC under the hood?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

JDBC is the standard Java API for relational databases. Raw connections are expensive, so production applications use Connection Pools (like HikariCP) to reuse them. Always use `PreparedStatement` to prevent SQL injection and improve query compilation performance. Resources (`Connection`, `PreparedStatement`, `ResultSet`) must be closed properly using `try-with-resources` to prevent memory and connection leaks. The DAO pattern separates database access logic from business logic.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. JDBC architecture: Java API (`java.sql`) + vendor-specific Driver.
2. Connection establishment is expensive (TCP + auth) — always use a pool.
3. HikariCP is the default, high-performance connection pool in modern Java.
4. Optimal pool size is small: `((core_count * 2) + spindle_count)`.
5. `Statement` + string concatenation = SQL Injection vulnerability.
6. `PreparedStatement` + bind parameters (`?`) = safe from injection.
7. `PreparedStatement` is pre-compiled by the database, improving performance.
8. `ResultSet` cursor starts before the first row; use `rs.next()` to iterate.
9. Always use `try-with-resources` to guarantee closing in reverse order.
10. Batch processing sends multiple statements in one network round trip.
11. MySQL requires `rewriteBatchedStatements=true` in the URL for true batching.
12. Use `rs.getObject("col", LocalDateTime.class)` for modern Java time mapping.
13. The DAO/Repository pattern separates SQL code from business services.
14. `DataSource` is the modern interface for getting connections (provides pooling).
15. Unclosed connections eventually exhaust the pool, causing the app to freeze.
16. Wrap checked `SQLException`s in unchecked custom exceptions.
17. Extract mapping logic (`mapRowToEntity`) to avoid code duplication.
18. To get auto-generated keys, pass `Statement.RETURN_GENERATED_KEYS` to `prepareStatement`.
19. JDBC is synchronous/blocking; thread waits for DB response.
20. ORMs (Hibernate) and Query Builders (jOOQ) all generate SQL and execute it via JDBC.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| Why use a Connection Pool? | Connection setup is slow (TCP + auth); pooling reuses open connections. |
| Statement vs PreparedStatement? | PreparedStatement uses bind parameters, prevents SQL injection, caches plan. |
| What is SQL Injection? | Malicious user input executed as SQL code. Prevented by PreparedStatement. |
| HikariCP optimal size? | Small! Usually 10-20. `((cores * 2) + spindles)`. |
| Best way to close JDBC resources? | `try-with-resources` (closes ResultSet, Statement, Connection). |
| MySQL requirement for batching? | `rewriteBatchedStatements=true` in the JDBC URL. |
| What does `rs.next()` do? | Moves cursor to next row; returns true if row exists. |
| What is the DAO pattern? | Data Access Object: separates SQL/DB logic from business logic. |
| How to handle SQLException? | Catch and wrap in a custom `RuntimeException` (unchecked). |
| What is a DataSource? | Factory for connections; usually implements connection pooling. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer treats database connections as **scarce, precious resources**:

- *"I see a connection leak here. The connection was checked out, an exception was thrown, and it bypassed the `close()` call. Wrap it in `try-with-resources` immediately."*
- *"We don't concatenate strings to SQL. Ever. No exceptions. PreparedStatement is non-negotiable."*
- *"The DB server has 8 cores. Setting the pool size to 500 will cause massive context switching. I'm dropping it to 20."*

They know that **the database is the ultimate bottleneck** — protecting it through pooling, batching, and prepared statements is critical for backend scale.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
