# Chapter 6: Exception Handling

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master the exception hierarchy, checked vs unchecked, try-with-resources, custom exceptions, and production error handling patterns |
| **Estimated Reading Time** | 75 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Chapters 1–3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.1 — Core Idea

Exceptions are Java's mechanism for **handling errors structurally** — separating error-handling code from normal logic, propagating errors up the call stack, and forcing callers to deal with predictable failure modes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.2 — Why Exceptions Exist

### The Problem: Error Codes

In C, functions return error codes:
```c
int result = openFile("data.txt");
if (result == -1) { /* handle error */ }
if (result == -2) { /* handle different error */ }
// Easy to forget checking. Errors silently ignored.
```

**Problems:**
- Callers can **ignore** error codes
- Error-handling code **mixes** with business logic
- No way to **force** callers to handle errors

### Java's Solution: Exceptions

```java
try {
    User user = userRepository.findById(id);
    Order order = orderService.createOrder(user, items);
} catch (UserNotFoundException e) {
    return ApiResponse.fail("User not found: " + e.getMessage());
} catch (InsufficientStockException e) {
    return ApiResponse.fail("Stock unavailable: " + e.getMessage());
}
```

Exceptions provide:
- **Separation** of happy path from error handling
- **Propagation** — errors bubble up automatically until caught
- **Forced handling** — checked exceptions must be caught or declared

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.3 — The Exception Hierarchy

```
                      Object
                        │
                    Throwable
                    /        \
               Error        Exception
              /    \        /         \
    OutOfMemory  StackOverflow   IOException    RuntimeException
    Error        Error           SQLException    /      |       \
                                             NullPointer  IndexOutOf  IllegalArgument
                                             Exception    BoundsEx    Exception
                                                          ClassCast
                                                          Exception

  ◄── DO NOT CATCH ──►  ◄─ CHECKED ─►  ◄──── UNCHECKED ────►
```

### The Three Categories

| Category | Superclass | Must Catch? | Examples | Indicates |
|----------|-----------|-------------|----------|-----------|
| **Error** | `Error` | ❌ Never | `OutOfMemoryError`, `StackOverflowError` | JVM/system failure — unrecoverable |
| **Checked Exception** | `Exception` (not RuntimeException) | ✅ Yes | `IOException`, `SQLException`, `FileNotFoundException` | Predictable external failures |
| **Unchecked Exception** | `RuntimeException` | ❌ Optional | `NullPointerException`, `IllegalArgumentException` | Programming bugs |

> **💡 CORE INSIGHT**
> **Checked exceptions** = "Things that CAN go wrong" (file not found, network down) — the caller must handle them.
> **Unchecked exceptions** = "Things that SHOULDN'T go wrong" (null dereference, array out of bounds) — programming errors.

> **🧠 MEMORY TRICK**
> **Checked** = **C**ompiler **C**hecks — you must handle or declare.
> **Unchecked** = **U**nexpected bugs — compiler doesn't force handling.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.4 — Exception Execution Flow

```
main() calls → processOrder() calls → validateStock() calls → checkWarehouse()

                                         checkWarehouse() throws
                                         InsufficientStockException
                                                │
                                                ▼
                                         validateStock()
                                         No catch block → propagates up
                                                │
                                                ▼
                                         processOrder()
                                         catch(InsufficientStockException)
                                         ✓ HANDLED HERE
                                         
  If no method in the call stack catches it:
  → Thread's UncaughtExceptionHandler → Default: print stack trace + thread dies
```

### try-catch-finally Execution

```java
try {
    // 1. Normal code executes
    riskyOperation();
} catch (SpecificException e) {
    // 2. Executes ONLY if SpecificException thrown
    handleError(e);
} finally {
    // 3. ALWAYS executes — success or failure
    cleanup();
}
```

```
┌──────────────────────────────────────────┐
│         EXECUTION ORDER                  │
├──────────────────────────────────────────┤
│                                          │
│  No exception:   try → finally           │
│  Exception caught: try → catch → finally │
│  Exception uncaught: try → finally → ⬆   │
│                                          │
│  finally ALWAYS runs, even if:           │
│  • catch block throws                    │
│  • try has a return statement            │
│  (Exception: System.exit() or JVM crash) │
└──────────────────────────────────────────┘
```

> **⚠️ WARNING**
> `finally` runs **even when `try` or `catch` has a `return` statement**. If `finally` also has a `return`, it **overrides** the return from `try`/`catch` — a nasty, subtle bug:
> ```java
> public int getValue() {
>     try {
>         return 1;
>     } finally {
>         return 2;  // This wins! Returns 2.
>     }
> }
> ```
> **Never return from a finally block.**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.5 — try-with-resources (Java 7+)

### The Problem

Resources (files, connections, streams) must be closed after use. Manual closing is error-prone:

```java
// BAD — if readLine() throws, connection is NEVER closed (resource leak)
Connection conn = dataSource.getConnection();
String data = conn.readLine();
conn.close();
```

### The Solution: try-with-resources

```java
// GOOD — connection is ALWAYS closed, even if exception occurs
try (Connection conn = dataSource.getConnection();
     PreparedStatement stmt = conn.prepareStatement(sql)) {
    
    ResultSet rs = stmt.executeQuery();
    // process results...
    
}  // conn.close() and stmt.close() called AUTOMATICALLY, in reverse order
```

**How it works:**
```
try-with-resources desugars to:

Connection conn = dataSource.getConnection();
try {
    // your code
} catch (...) {
    // your catches
} finally {
    if (conn != null) {
        conn.close();  // Automatic!
    }
}
```

The resource must implement `AutoCloseable` (has a `close()` method).

> **🏭 PRODUCTION NOTE**
> **Always use try-with-resources** for database connections, file streams, HTTP clients, and any resource that implements `AutoCloseable`. Resource leaks are one of the most common causes of production outages — connection pool exhaustion, file handle exhaustion, memory leaks.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.6 — Custom Exceptions

### Backend Exception Design

```java
// Base exception for your service
public class ServiceException extends RuntimeException {
    private final ErrorCode errorCode;
    private final int httpStatus;

    public ServiceException(String message, ErrorCode errorCode, int httpStatus) {
        super(message);
        this.errorCode = errorCode;
        this.httpStatus = httpStatus;
    }

    public ServiceException(String message, ErrorCode errorCode, int httpStatus, Throwable cause) {
        super(message, cause);  // Preserve the original exception
        this.errorCode = errorCode;
        this.httpStatus = httpStatus;
    }

    public ErrorCode getErrorCode() { return errorCode; }
    public int getHttpStatus() { return httpStatus; }
}

// Specific exceptions
public class UserNotFoundException extends ServiceException {
    public UserNotFoundException(Long userId) {
        super("User not found: " + userId, ErrorCode.USER_NOT_FOUND, 404);
    }
}

public class InsufficientBalanceException extends ServiceException {
    public InsufficientBalanceException(BigDecimal required, BigDecimal available) {
        super(String.format("Required: %s, Available: %s", required, available),
              ErrorCode.INSUFFICIENT_BALANCE, 400);
    }
}
```

**Exception hierarchy for a typical backend:**
```
ServiceException (RuntimeException)
├── UserNotFoundException (404)
├── OrderNotFoundException (404)
├── InsufficientBalanceException (400)
├── DuplicateEmailException (409)
├── AuthenticationException (401)
├── AuthorizationException (403)
└── ExternalServiceException (502)
```

> **💡 CORE INSIGHT**
> Modern Java backend practice: use **unchecked exceptions** (extend `RuntimeException`) with a **global exception handler** (e.g., Spring's `@ControllerAdvice`). This avoids cluttering every method signature with `throws` declarations while still handling errors consistently.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.7 — Production Exception Handling Patterns

### Pattern 1: Global Exception Handler

```java
// In a Spring Boot application
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ServiceException.class)
    public ResponseEntity<ErrorResponse> handleServiceException(ServiceException ex) {
        log.error("Service error: {}", ex.getMessage(), ex);
        
        ErrorResponse response = new ErrorResponse(
            ex.getErrorCode(),
            ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(ex.getHttpStatus()).body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);  // Full stack trace for debugging
        
        ErrorResponse response = new ErrorResponse(
            ErrorCode.INTERNAL_ERROR,
            "An unexpected error occurred",  // Don't expose internals to client
            LocalDateTime.now()
        );
        return ResponseEntity.status(500).body(response);
    }
}
```

### Pattern 2: Wrap and Rethrow (Preserve Root Cause)

```java
public User findUser(Long id) {
    try {
        return jdbcTemplate.queryForObject(sql, mapper, id);
    } catch (EmptyResultDataAccessException e) {
        throw new UserNotFoundException(id);  // Translate to domain exception
    } catch (DataAccessException e) {
        throw new ServiceException("Database error", ErrorCode.DB_ERROR, 500, e);
        //                                                              ▲
        //                                              Preserve root cause!
    }
}
```

### Pattern 3: Logging Best Practices

```java
// BAD — loses stack trace
catch (Exception e) {
    log.error("Error: " + e.getMessage());  // No stack trace!
}

// GOOD — logs message + full stack trace
catch (Exception e) {
    log.error("Failed to process order {}: {}", orderId, e.getMessage(), e);
    //        parameterized message                              ▲
    //                                              Throwable as last arg = full trace
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.8 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| `catch (Exception e) {}` — empty catch | Silently swallows errors; bugs become invisible | At minimum: log the exception |
| `catch (Exception e)` — catching too broadly | Hides bugs like NullPointerException | Catch specific exceptions |
| Losing the root cause | `throw new MyException(msg)` without cause | `throw new MyException(msg, e)` |
| Using exceptions for flow control | Exceptions are 100x slower than if-checks | Use if/else for expected conditions |
| Not closing resources | Resource leaks → pool exhaustion | Use try-with-resources |
| Logging AND rethrowing | Error logged multiple times | Either log or rethrow, not both |
| Returning `null` instead of throwing | Null checks propagate everywhere | Throw descriptive exception or return Optional |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.9 — Checked vs Unchecked: The Debate

| Argument | Checked | Unchecked |
|----------|---------|-----------|
| **Forced handling** | ✅ Compiler forces you to handle | ❌ Easy to miss |
| **Clean APIs** | ❌ Clutters method signatures | ✅ Clean signatures |
| **Boilerplate** | ❌ try-catch everywhere | ✅ Handle at boundaries |
| **Lambda compatibility** | ❌ Lambdas can't throw checked | ✅ Works naturally |

> **🏭 PRODUCTION NOTE**
> **Modern consensus:** Use unchecked exceptions for most cases. Use checked exceptions only for **truly recoverable conditions** where the caller has a meaningful alternative action (e.g., retry with different parameters). Spring, Hibernate, and most modern frameworks use unchecked exceptions.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 6.10 — Interview Questions

1. What is the exception hierarchy in Java?
2. What is the difference between checked and unchecked exceptions?
3. What is the difference between `Error` and `Exception`?
4. When would you use a checked exception vs an unchecked exception?
5. What is try-with-resources? What interface must resources implement?
6. What happens if both `try` and `finally` have return statements?
7. Can you catch multiple exceptions in one catch block?
8. What is exception chaining? Why is it important?
9. What is the `finally` block? When does it NOT execute?
10. How do you create a custom exception hierarchy for a backend service?
11. Why should you never catch `Error`?
12. What is `suppressed exception` in try-with-resources?
13. Why should you not use exceptions for flow control?
14. What is the performance cost of exceptions?
15. How does a global exception handler work in Spring?
16. What is the difference between `throw` and `throws`?
17. Can a `finally` block modify the return value?
18. What is a `StackOverflowError`? Is it an Exception?
19. What happens when an exception is thrown inside a `catch` block?
20. How should you log exceptions properly?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Java's exception system separates error handling from business logic using a hierarchy rooted at `Throwable`: `Error` (unrecoverable, don't catch), checked `Exception` (compiler-enforced handling), and `RuntimeException` (unchecked, programming bugs). `try-with-resources` ensures resource cleanup. Modern backend practice favors unchecked exceptions with global exception handlers, custom exception hierarchies with error codes, and preserving root causes via exception chaining.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Throwable → Error (don't catch) + Exception (handle)
2. Exception → checked (must handle) + RuntimeException (unchecked)
3. Checked: IOException, SQLException — external, predictable failures
4. Unchecked: NullPointerException, IllegalArgumentException — bugs
5. try-catch-finally: finally ALWAYS executes (except System.exit/JVM crash)
6. Never return from a finally block — it overrides try/catch returns
7. try-with-resources auto-closes AutoCloseable resources
8. Resources close in reverse declaration order
9. Suppressed exceptions: if close() throws while handling another exception
10. Multi-catch: `catch (IOException | SQLException e)` (Java 7+)
11. Exception chaining: `new MyException(message, cause)` — preserves root cause
12. Never use empty catch blocks — at minimum log the exception
13. Catch specific exceptions, not `Exception` broadly
14. Exceptions are ~100x slower than if-checks — don't use for flow control
15. Modern practice: unchecked exceptions + global handler
16. Custom exceptions should carry context (error code, HTTP status, entity ID)
17. Log exception with throwable as last SLF4J parameter for full stack trace
18. Either log OR rethrow — not both (avoids duplicate logging)
19. StackOverflowError is an Error, not an Exception
20. `throw` throws an exception; `throws` declares that a method may throw one

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| Checked vs unchecked? | Checked = compiler forces handling; Unchecked = RuntimeException, optional handling |
| What does `finally` do? | Always executes after try/catch — for cleanup |
| What is try-with-resources? | Auto-closes resources implementing AutoCloseable |
| What is exception chaining? | Passing cause to new exception: `new Ex(msg, cause)` |
| Can you catch Error? | Technically yes, but you should NEVER catch Error |
| Multi-catch syntax? | `catch (IOException \| SQLException e)` |
| What is a suppressed exception? | Exception from close() when try already threw |
| When doesn't finally run? | System.exit() or JVM crash |
| throw vs throws? | `throw` = throw exception; `throws` = method declaration |
| Why not use exceptions for flow control? | 100x slower than if-checks; misuse of mechanism |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer designs exception handling as **a system, not an afterthought**:

- *"We have a ServiceException hierarchy with error codes that map to HTTP status codes. The global handler converts them to consistent JSON error responses."*
- *"We never expose internal exception details to clients — that's a security risk. We log full stack traces internally."*
- *"If a method can fail in a way the caller should know about, we throw a descriptive exception. If it's a bug, we let it propagate to the global handler."*

They think about error handling **architecturally**, not as one-off try-catch blocks.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
