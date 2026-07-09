# Chapter 3: Java Core — Types, OOP, and the Object Model

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master Java's type system, primitives vs objects, OOP pillars, inheritance, polymorphism, interfaces, and the Object class |
| **Estimated Reading Time** | 120 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Chapters 1–2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.1 — Core Idea

Java is a **statically-typed, object-oriented** language. Every piece of data has a type known at compile time, and (almost) everything is an object. Understanding the type system is the foundation upon which all other Java knowledge is built.

This chapter covers the two halves of Java's type system — **primitives** and **reference types** — and then dives deep into the object-oriented model that structures all production Java code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.2 — Why a Type System Exists

### The Problem

Without types, every value is just bits in memory. The number `65` and the character `'A'` are the same bits (`01000001`). Bugs arise when code interprets bits incorrectly — treating a pointer as a number, or a float as an integer.

In dynamically typed languages (Python, JavaScript), type errors surface **at runtime** — often in production, at 3 AM.

### Java's Solution

Java checks types **at compile time**. If you try to pass a `String` where an `int` is expected, the compiler rejects your code before it ever runs.

```java
int count = "hello";  // COMPILE ERROR — caught before deployment
```

> **💡 CORE INSIGHT**
> Static typing is not about making coding harder. It's about **shifting bug detection from runtime to compile time** — from production incidents to IDE red underlines. For large backend systems maintained by dozens of engineers, this is invaluable.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.3 — Primitive Types

Java has exactly **8 primitive types**. They are NOT objects — they live directly on the stack, not the heap.

| Type | Size | Range | Default | Use Case |
|------|------|-------|---------|----------|
| `byte` | 1 byte | -128 to 127 | 0 | Raw binary data, network protocols |
| `short` | 2 bytes | -32,768 to 32,767 | 0 | Rarely used |
| `int` | 4 bytes | -2³¹ to 2³¹-1 (~2.1 billion) | 0 | **Default integer type** |
| `long` | 8 bytes | -2⁶³ to 2⁶³-1 | 0L | Timestamps, IDs, large counts |
| `float` | 4 bytes | ~7 decimal digits | 0.0f | Rarely used in backend |
| `double` | 8 bytes | ~15 decimal digits | 0.0d | Scientific computation |
| `char` | 2 bytes | 0 to 65,535 (Unicode) | '\u0000' | Single characters |
| `boolean` | ~1 byte | true / false | false | Flags, conditions |

```
┌─────────────────────────────────────────────────┐
│           PRIMITIVE vs REFERENCE                │
├─────────────────────────────────────────────────┤
│                                                 │
│  int age = 25;          String name = "Alice";  │
│                                                 │
│  Stack:                 Stack:        Heap:     │
│  ┌───────────┐         ┌─────────┐  ┌────────┐ │
│  │ age = 25  │         │name=0xA1│─►│"Alice" │ │
│  └───────────┘         └─────────┘  └────────┘ │
│                                                 │
│  Value IS the data     Value is a REFERENCE     │
│  No heap allocation    Object on heap           │
│  Fast, no GC needed    GC managed               │
└─────────────────────────────────────────────────┘
```

> **⚠️ WARNING**
> **Never use `float` or `double` for money.** Floating-point arithmetic has precision errors:
> ```java
> System.out.println(0.1 + 0.2);  // 0.30000000000000004
> ```
> Use `BigDecimal` for financial calculations. This single mistake has caused real monetary bugs in production systems.

### Wrapper Classes and Autoboxing

Each primitive has a wrapper class that turns it into an object:

| Primitive | Wrapper | When to Use Wrapper |
|-----------|---------|-------------------|
| `int` | `Integer` | Collections, generics, nullable values |
| `long` | `Long` | Same |
| `double` | `Double` | Same |
| `boolean` | `Boolean` | Same |
| `char` | `Character` | Same |

```java
// Autoboxing: primitive → wrapper (automatic)
Integer count = 42;           // compiler converts: Integer.valueOf(42)

// Unboxing: wrapper → primitive (automatic)
int value = count;            // compiler converts: count.intValue()

// DANGER: unboxing null throws NullPointerException
Integer nullCount = null;
int crash = nullCount;        // NullPointerException at runtime!
```

> **⚠️ WARNING**
> Autoboxing in a tight loop creates thousands of wrapper objects, causing GC pressure. Always use primitives in performance-critical paths:
> ```java
> // BAD: creates ~1 million Integer objects
> Long sum = 0L;
> for (int i = 0; i < 1_000_000; i++) { sum += i; }
> 
> // GOOD: no object creation
> long sum = 0L;
> for (int i = 0; i < 1_000_000; i++) { sum += i; }
> ```

### Integer Cache

Java caches `Integer` values from **-128 to 127**:

```java
Integer a = 127;
Integer b = 127;
System.out.println(a == b);     // true  (same cached object)

Integer c = 128;
Integer d = 128;
System.out.println(c == d);     // false (different objects!)
System.out.println(c.equals(d)); // true  (correct comparison)
```

> **🎯 INTERVIEW TIP**
> This is a *classic* interview question. Always use `.equals()` to compare wrapper objects, never `==`. The `==` operator compares references, not values, for objects.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.4 — Reference Types and `null`

Everything that isn't a primitive is a **reference type**: classes, interfaces, arrays, enums, records.

A reference variable holds a **memory address** pointing to an object on the heap — or `null`, meaning "points to nothing."

```java
String name = null;    // Valid — no object yet
name.length();         // NullPointerException!
```

### The Billion-Dollar Mistake

Tony Hoare, who invented null references, called it his "billion-dollar mistake." In production Java systems, `NullPointerException` is the **#1 most common runtime exception**.

**Defensive patterns:**
```java
// 1. Null check
if (user != null && user.getEmail() != null) { ... }

// 2. Optional (Java 8+) — preferred
Optional<User> user = findUserById(id);
String email = user.map(User::getEmail).orElse("unknown");

// 3. Objects.requireNonNull — fail-fast
public void process(Order order) {
    Objects.requireNonNull(order, "Order must not be null");
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.5 — Object-Oriented Programming: The Four Pillars

### Why OOP Exists

Backend systems are complex. A typical service handles users, orders, payments, notifications, authentication — dozens of interconnected concepts. Without structure, code becomes an unmaintainable tangle.

OOP provides **a way to organize code around real-world concepts**, making large systems manageable.

```
┌──────────────────────────────────────────┐
│           THE FOUR PILLARS OF OOP        │
├──────────┬──────────┬──────┬─────────────┤
│Encapsu-  │Inheri-   │Poly- │Abstraction  │
│lation    │tance     │morph-│             │
│          │          │ism   │             │
│Hide      │Reuse     │One   │Hide         │
│internal  │code via  │inter-│complexity   │
│state     │parent    │face, │behind       │
│behind    │classes   │many  │simple       │
│methods   │          │forms │interfaces   │
└──────────┴──────────┴──────┴─────────────┘
```

### Pillar 1: Encapsulation

**Problem:** If any code can modify any data, bugs are impossible to trace.

**Solution:** Hide internal state. Expose controlled access through methods.

```java
public class BankAccount {
    private double balance;  // PRIVATE — hidden from outside

    public BankAccount(double initialBalance) {
        if (initialBalance < 0) throw new IllegalArgumentException("Negative balance");
        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        this.balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        this.balance -= amount;
    }

    public double getBalance() {
        return balance;  // Read-only access
    }
}
```

**Why this matters in backend systems:** If `balance` were public, any class could write `account.balance = -9999` — bypassing all validation. Encapsulation ensures **invariants are always maintained**.

### Access Modifiers

| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| *(default)* | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

> **🏭 PRODUCTION NOTE**
> In production code, **fields are almost always `private`**. Methods are `public` only if they're part of the class's API. Default to the most restrictive access level. This is the Principle of Least Privilege applied to code.

### Pillar 2: Inheritance

**Problem:** Many types share common behavior. Duplicating code across them is unmaintainable.

**Solution:** Define shared behavior in a parent class; specific types extend it.

```java
public abstract class Notification {
    protected String recipient;
    protected String message;
    protected LocalDateTime createdAt;

    public Notification(String recipient, String message) {
        this.recipient = recipient;
        this.message = message;
        this.createdAt = LocalDateTime.now();
    }

    // Template method — subclasses implement the actual sending
    public abstract void send();

    public String getRecipient() { return recipient; }
}

public class EmailNotification extends Notification {
    private String subject;

    public EmailNotification(String recipient, String message, String subject) {
        super(recipient, message);  // Call parent constructor
        this.subject = subject;
    }

    @Override
    public void send() {
        System.out.println("Sending email to " + recipient + ": " + subject);
    }
}

public class SmsNotification extends Notification {
    public SmsNotification(String recipient, String message) {
        super(recipient, message);
    }

    @Override
    public void send() {
        System.out.println("Sending SMS to " + recipient);
    }
}
```

```
           Notification (abstract)
           ┌──────────────────┐
           │ recipient        │
           │ message          │
           │ createdAt        │
           │ send() {abstract}│
           └────────┬─────────┘
                    │
          ┌─────────┴──────────┐
          ▼                    ▼
  EmailNotification    SmsNotification
  ┌───────────────┐   ┌──────────────┐
  │ subject       │   │ send()       │
  │ send()        │   └──────────────┘
  └───────────────┘
```

> **⚠️ WARNING**
> **Prefer composition over inheritance.** Deep inheritance hierarchies (4+ levels) become brittle — changing a parent class can break all children. Use inheritance for genuine "is-a" relationships, not just code reuse.

### Pillar 3: Polymorphism

**Problem:** You want to process different types uniformly without knowing their concrete type.

**Solution:** Program to interfaces/parent types. The JVM dispatches the correct method at runtime.

```java
public class NotificationService {
    public void sendAll(List<Notification> notifications) {
        for (Notification notification : notifications) {
            notification.send();  // Calls the RIGHT send() based on actual type
        }
    }
}

// Usage
List<Notification> alerts = List.of(
    new EmailNotification("alice@example.com", "Alert!", "System Down"),
    new SmsNotification("+1234567890", "System Down")
);
new NotificationService().sendAll(alerts);
// Output:
// Sending email to alice@example.com: System Down
// Sending SMS to +1234567890
```

**How it works internally — Virtual Method Dispatch:**

```
notification.send();
       │
       ▼
┌─────────────────────────────┐
│ What is the ACTUAL type of  │
│ the object at this ref?     │
├─────────────────────────────┤
│ EmailNotification? ──► EmailNotification.send()  │
│ SmsNotification?   ──► SmsNotification.send()    │
└─────────────────────────────┘

The JVM looks at the OBJECT's type (runtime type),
NOT the VARIABLE's type (compile-time type).
This is "dynamic dispatch" / "late binding."
```

> **💡 CORE INSIGHT**
> Polymorphism is the backbone of extensible backend design. When you add a new notification type (e.g., `PushNotification`), you extend `Notification` and implement `send()` — **no existing code changes**. This is the **Open/Closed Principle**: open for extension, closed for modification.

### Pillar 4: Abstraction

**Problem:** Users of your code don't need (or want) to know implementation details.

**Solution:** Define contracts (interfaces/abstract classes) that hide complexity.

```java
public interface PaymentGateway {
    PaymentResult charge(String customerId, BigDecimal amount);
    PaymentResult refund(String transactionId);
}

// The caller doesn't know or care if this is Stripe, PayPal, or Razorpay
public class OrderService {
    private final PaymentGateway gateway;

    public OrderService(PaymentGateway gateway) {
        this.gateway = gateway;  // Injected — could be any implementation
    }

    public void processOrder(Order order) {
        PaymentResult result = gateway.charge(order.getCustomerId(), order.getTotal());
        if (!result.isSuccess()) {
            throw new PaymentFailedException(result.getError());
        }
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.6 — Interfaces vs Abstract Classes

| Feature | Interface | Abstract Class |
|---------|-----------|---------------|
| Methods | Abstract + default + static | Abstract + concrete |
| Fields | Only `public static final` constants | Any fields |
| Constructors | ❌ No | ✅ Yes |
| Multiple inheritance | ✅ A class can implement many | ❌ A class extends one |
| Use when | Defining a **contract/capability** | Sharing **state + behavior** |
| Example | `Serializable`, `Comparable` | `AbstractList`, `HttpServlet` |

```java
// Interface = "what you can do"
public interface Cacheable {
    String getCacheKey();
    Duration getTtl();
}

// Abstract class = "what you are" + shared implementation
public abstract class BaseEntity {
    protected Long id;
    protected LocalDateTime createdAt;
    protected LocalDateTime updatedAt;

    public Long getId() { return id; }
    // ...common entity behavior
}

// A class can combine both
public class Product extends BaseEntity implements Cacheable {
    private String name;

    @Override
    public String getCacheKey() { return "product:" + id; }

    @Override
    public Duration getTtl() { return Duration.ofMinutes(30); }
}
```

> **🧠 MEMORY TRICK**
> **Interface** = "Can Do" (Runnable, Serializable, Comparable)
> **Abstract Class** = "Is A" (AbstractList, AbstractMap, HttpServlet)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.7 — The `Object` Class: Root of Everything

Every class in Java implicitly extends `java.lang.Object`. It provides methods every object inherits:

| Method | Purpose | When to Override |
|--------|---------|-----------------|
| `toString()` | String representation | Always — for logging/debugging |
| `equals(Object)` | Logical equality | When objects represent values (entities, DTOs) |
| `hashCode()` | Hash value for hash-based collections | **Whenever you override `equals()`** |
| `getClass()` | Runtime type information | Rarely |
| `clone()` | Copy (broken design — avoid) | Never — use copy constructors |
| `finalize()` | Cleanup before GC (deprecated) | Never |

### The `equals()` and `hashCode()` Contract

**The contract:** If two objects are `equal`, they **must** have the same `hashCode()`.

```java
public class UserId {
    private final String value;

    public UserId(String value) {
        this.value = Objects.requireNonNull(value);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                    // Same reference
        if (o == null || getClass() != o.getClass()) return false;  // Type check
        UserId other = (UserId) o;
        return value.equals(other.value);              // Field comparison
    }

    @Override
    public int hashCode() {
        return Objects.hash(value);  // MUST be consistent with equals
    }

    @Override
    public String toString() {
        return "UserId{" + value + "}";
    }
}
```

> **⚠️ WARNING**
> If you override `equals()` but NOT `hashCode()`, objects that are "equal" will end up in **different HashMap buckets** — meaning `map.get(key)` will fail to find values you inserted. This is one of the most common bugs in Java.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.8 — Records (Java 16+)

Records are **immutable data carriers** — perfect for DTOs, value objects, and API responses.

```java
// Before records: ~40 lines of boilerplate
public record UserResponse(Long id, String name, String email) {
    // Automatically generates:
    // - Constructor
    // - Getters (id(), name(), email())
    // - equals() and hashCode()
    // - toString()
}

// Usage
UserResponse user = new UserResponse(1L, "Alice", "alice@example.com");
System.out.println(user.name());   // "Alice"
System.out.println(user);          // UserResponse[id=1, name=Alice, email=alice@example.com]
```

> **🏭 PRODUCTION NOTE**
> Use records for: API response/request DTOs, configuration objects, event payloads, and any class that is just "data with no behavior." They enforce immutability by design.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.9 — Enums

Enums represent a **fixed set of constants** with type safety.

```java
public enum OrderStatus {
    PENDING("Order received"),
    PROCESSING("Being prepared"),
    SHIPPED("In transit"),
    DELIVERED("Delivered to customer"),
    CANCELLED("Order cancelled");

    private final String description;

    OrderStatus(String description) {
        this.description = description;
    }

    public String getDescription() { return description; }

    public boolean isTerminal() {
        return this == DELIVERED || this == CANCELLED;
    }
}
```

> **💡 CORE INSIGHT**
> Under the hood, enums are classes that extend `java.lang.Enum`. Each constant is a `public static final` singleton instance. They are inherently thread-safe, serialization-safe, and switch-compatible.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.10 — `String` Internals

### String Pool

Strings are **immutable** in Java. The JVM maintains a **String Pool** to deduplicate string literals:

```
┌─────────────────────────────────────┐
│           STRING POOL (Heap)        │
│                                     │
│  "hello" ◄──── s1 (stack)          │
│           ◄──── s2 (stack)          │
│                                     │
│  "world" ◄──── s3 (stack)          │
└─────────────────────────────────────┘

String s1 = "hello";    // Created in pool
String s2 = "hello";    // Reuses same pool object
String s3 = new String("hello");  // NEW object on heap (NOT in pool)

s1 == s2    // true  (same reference from pool)
s1 == s3    // false (different objects)
s1.equals(s3) // true  (same content)
```

### String Concatenation Performance

```java
// BAD: Creates N intermediate String objects (O(n²))
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i;  // Each += creates a NEW String
}

// GOOD: Uses a mutable buffer (O(n))
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

| Class | Mutable? | Thread-Safe? | Use When |
|-------|----------|-------------|----------|
| `String` | ❌ No | ✅ Yes (immutable) | Most cases |
| `StringBuilder` | ✅ Yes | ❌ No | Single-threaded building |
| `StringBuffer` | ✅ Yes | ✅ Yes (synchronized) | Multi-threaded (rare) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.11 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Comparing strings with `==` | Compares references, not content | Use `.equals()` always |
| Mutable public fields | Breaks encapsulation | Private fields + getters/setters |
| Deep inheritance hierarchies | Fragile, hard to change | Prefer composition + interfaces |
| Forgetting `hashCode()` when overriding `equals()` | HashMap/HashSet breaks | Always override both together |
| Using `float`/`double` for money | Precision errors | Use `BigDecimal` |
| String concatenation in loops | O(n²) performance | Use `StringBuilder` |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.12 — Interview Questions

1. What are the 8 primitive types in Java?
2. Explain the difference between `==` and `.equals()`.
3. What is autoboxing and unboxing? What are the risks?
4. Explain the Integer cache. What range is cached?
5. What are the four pillars of OOP? Explain each with examples.
6. What is the difference between an interface and an abstract class?
7. What is polymorphism? How does the JVM achieve it (virtual method dispatch)?
8. What is the `equals()` and `hashCode()` contract?
9. Why must you override `hashCode()` when you override `equals()`?
10. What is the String Pool? How does it work?
11. Why are Strings immutable in Java?
12. When would you use `StringBuilder` vs `String`?
13. What is encapsulation? Why does it matter for large systems?
14. Explain access modifiers: private, default, protected, public.
15. What is the difference between method overloading and method overriding?
16. What is a Java Record? When would you use it?
17. What is an Enum? How are they implemented internally?
18. What does `final` mean on a variable, method, and class?
19. What is the difference between pass-by-value and pass-by-reference? What does Java use?
20. Why should you prefer composition over inheritance?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Java's type system has two categories: 8 primitive types (stack-allocated, value semantics) and reference types (heap-allocated, reference semantics). OOP organizes code through encapsulation (hide state), inheritance (reuse via parent classes), polymorphism (one interface, many implementations), and abstraction (hide complexity behind contracts). The `Object` class is the root of all classes, and its `equals()`/`hashCode()`/`toString()` methods must be overridden correctly. Strings are immutable, pooled, and should be built with `StringBuilder` in loops. Records and enums provide concise, safe modeling of data and constants.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Java has 8 primitives: byte, short, int, long, float, double, char, boolean
2. Primitives live on the stack; objects live on the heap
3. `==` compares references for objects; `.equals()` compares content
4. Integer cache: -128 to 127 — `Integer.valueOf()` returns cached instances
5. Autoboxing converts primitive → wrapper automatically; unboxing does the reverse
6. Unboxing `null` throws `NullPointerException`
7. Never use `float`/`double` for money — use `BigDecimal`
8. Encapsulation: private fields + public methods enforces invariants
9. Inheritance: `extends` for classes, `implements` for interfaces
10. Java supports single class inheritance, multiple interface implementation
11. Polymorphism works via dynamic dispatch — JVM checks the actual object type
12. Abstract classes can have state + constructors; interfaces cannot
13. Every class extends `java.lang.Object` implicitly
14. Override `equals()` and `hashCode()` together — always
15. Strings are immutable and pooled for deduplication
16. Use `StringBuilder` for string concatenation in loops
17. Records (Java 16+) auto-generate equals, hashCode, toString, getters
18. Enums are type-safe constants — each value is a singleton
19. Java is always pass-by-value (for primitives: value; for objects: copy of reference)
20. Prefer composition over inheritance for flexible, maintainable designs

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| How many primitives does Java have? | 8: byte, short, int, long, float, double, char, boolean |
| Where do primitives live? | On the stack (not the heap) |
| What does `==` compare for objects? | References (memory addresses), not content |
| What is autoboxing? | Automatic conversion of primitive to wrapper (e.g., `int` → `Integer`) |
| What is the Integer cache range? | -128 to 127 |
| What is dynamic dispatch? | JVM selects method implementation based on actual object type at runtime |
| What is the equals/hashCode contract? | Equal objects must have equal hash codes |
| Why are Strings immutable? | Security, thread safety, String Pool optimization, hash code caching |
| What is a Java Record? | An immutable data class with auto-generated equals/hashCode/toString |
| Interface vs Abstract class? | Interface = contract (can-do); Abstract class = base type (is-a) with state |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

An experienced engineer thinks about types as **contracts and guarantees**:

- *"I'll use a Record for this API response — immutability guaranteed, no boilerplate, and equals/hashCode are correct by construction."*
- *"This needs to be an interface, not a class — I want to swap implementations in tests."*
- *"I need to check whether `equals()` is overridden on this entity class before using it as a HashMap key."*

They think about **correctness by design**, not correctness by testing every edge case manually.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
