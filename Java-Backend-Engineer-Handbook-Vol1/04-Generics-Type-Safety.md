# Chapter 4: Generics and Type Safety

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand type parameters, bounded types, wildcards, type erasure, and generic design patterns |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapters 1–3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.1 — Core Idea

Generics allow you to write **type-safe, reusable code** that works with any type while catching type errors at **compile time** rather than runtime.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.2 — Why Generics Exist

### The Problem: Pre-Java 5 Collections

Before generics, collections stored `Object` — the root of all types:

```java
// Java 1.4 — no generics
List users = new ArrayList();
users.add(new User("Alice"));
users.add("This is not a User!");  // Compiles fine — disaster waiting

// Later...
User u = (User) users.get(1);  // ClassCastException at RUNTIME!
```

**Two problems:**
1. **No type safety** — you can put anything into the list
2. **Manual casting** — every retrieval requires a cast that can fail

### The Solution: Generics (Java 5)

```java
// Java 5+ — with generics
List<User> users = new ArrayList<>();
users.add(new User("Alice"));
users.add("Not a User");  // COMPILE ERROR — caught before deployment

User u = users.get(0);     // No cast needed — compiler guarantees the type
```

```
┌────────────────────────────────────────────┐
│         WITHOUT GENERICS                   │
│                                            │
│  List ──► stores Object ──► cast at get()  │
│                         ──► ClassCastEx    │
│                                            │
│         WITH GENERICS                      │
│                                            │
│  List<User> ──► only User allowed          │
│             ──► no cast needed             │
│             ──► compiler enforces type     │
└────────────────────────────────────────────┘
```

> **💡 CORE INSIGHT**
> Generics move type checking from **runtime to compile time**. In backend systems, this means fewer `ClassCastException` incidents in production and clearer API contracts.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.3 — Generic Classes

```java
// A generic wrapper — T is a type parameter
public class ApiResponse<T> {
    private final boolean success;
    private final T data;
    private final String error;

    private ApiResponse(boolean success, T data, String error) {
        this.success = success;
        this.data = data;
        this.error = error;
    }

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null);
    }

    public static <T> ApiResponse<T> fail(String error) {
        return new ApiResponse<>(false, null, error);
    }

    public T getData() { return data; }
    public boolean isSuccess() { return success; }
    public String getError() { return error; }
}

// Usage — type-safe responses
ApiResponse<User> userResponse = ApiResponse.ok(new User("Alice"));
ApiResponse<List<Order>> ordersResponse = ApiResponse.ok(orders);
ApiResponse<Void> deleteResponse = ApiResponse.ok(null);
```

### Multiple Type Parameters

```java
public class Pair<K, V> {
    private final K key;
    private final V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() { return key; }
    public V getValue() { return value; }
}

Pair<String, Integer> entry = new Pair<>("age", 25);
```

### Naming Conventions

| Parameter | Meaning | Example |
|-----------|---------|---------|
| `T` | Type | `List<T>` |
| `E` | Element | `Collection<E>` |
| `K` | Key | `Map<K, V>` |
| `V` | Value | `Map<K, V>` |
| `R` | Return type | `Function<T, R>` |
| `N` | Number | `Comparable<N>` |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.4 — Generic Methods

```java
public class CollectionUtils {

    // Generic method — <T> declares the type parameter
    public static <T> T findFirst(List<T> items, Predicate<T> predicate) {
        for (T item : items) {
            if (predicate.test(item)) {
                return item;
            }
        }
        return null;
    }

    // Usage — type is INFERRED from arguments
    User admin = CollectionUtils.findFirst(users, u -> u.isAdmin());
    String longName = CollectionUtils.findFirst(names, n -> n.length() > 10);
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.5 — Bounded Type Parameters

### Upper Bound: `<T extends X>`

Restricts `T` to be `X` or a subclass of `X`:

```java
// T must be Comparable — so we can call compareTo()
public static <T extends Comparable<T>> T findMax(List<T> items) {
    T max = items.get(0);
    for (T item : items) {
        if (item.compareTo(max) > 0) {
            max = item;
        }
    }
    return max;
}

// Works with any Comparable type
Integer maxInt = findMax(List.of(3, 1, 4, 1, 5));   // 5
String maxStr = findMax(List.of("apple", "banana")); // "banana"
```

### Multiple Bounds

```java
// T must extend Number AND implement Comparable
public static <T extends Number & Comparable<T>> T findMax(List<T> items) {
    // Can use both Number methods AND Comparable methods
}
```

> **🎯 INTERVIEW TIP**
> `extends` in generics means "is a subtype of" — it works for both classes AND interfaces. You don't write `<T implements Comparable>`; you write `<T extends Comparable>`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.6 — Wildcards

Wildcards (`?`) represent **unknown types** and control variance.

### Unbounded Wildcard: `<?>`

```java
// Accepts a list of ANY type — read-only access
public static void printAll(List<?> items) {
    for (Object item : items) {
        System.out.println(item);
    }
}
```

### Upper Bounded Wildcard: `<? extends T>` (Producer — Read)

```java
// Accepts List<Number>, List<Integer>, List<Double>, etc.
public static double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();  // Can READ as Number
    }
    // numbers.add(42);  // COMPILE ERROR — can't WRITE
    return total;
}
```

### Lower Bounded Wildcard: `<? super T>` (Consumer — Write)

```java
// Accepts List<Integer>, List<Number>, List<Object>
public static void addIntegers(List<? super Integer> target) {
    target.add(1);     // Can WRITE Integer
    target.add(2);
    // Integer i = target.get(0);  // COMPILE ERROR — can't READ as Integer
}
```

### PECS: Producer Extends, Consumer Super

```
┌─────────────────────────────────────────────────┐
│              PECS RULE                          │
├─────────────────────────────────────────────────┤
│                                                 │
│  If the collection PRODUCES values you READ:    │
│     Use <? extends T>                           │
│                                                 │
│  If the collection CONSUMES values you WRITE:   │
│     Use <? super T>                             │
│                                                 │
│  If you both read AND write:                    │
│     Use <T> (exact type, no wildcard)           │
│                                                 │
│  MNEMONIC: "PE-CS"                              │
│  Producer = Extends                             │
│  Consumer = Super                               │
└─────────────────────────────────────────────────┘
```

**Real example from Java's standard library:**
```java
// Collections.copy uses PECS perfectly
public static <T> void copy(
    List<? super T> dest,      // CONSUMER (writes) — super
    List<? extends T> src      // PRODUCER (reads)  — extends
) { ... }
```

> **🧠 MEMORY TRICK**
> **PECS = "Producer Extends, Consumer Super"**
> Think of a juice factory: the **Producer** (factory) **Extends** its output options. The **Consumer** (customer) accepts anything from a **Super**market (broader acceptance).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.7 — Type Erasure: How Generics Actually Work

### The Surprising Truth

Generics are a **compile-time feature only**. At runtime, all generic type information is **erased**.

```java
// What you write:
List<String> names = new ArrayList<>();

// What the JVM sees after compilation:
List names = new ArrayList();  // Type parameter gone!
```

```
┌──────────────────────────────────────────┐
│           TYPE ERASURE                   │
├──────────────────────────────────────────┤
│                                          │
│  COMPILE TIME:                           │
│  List<String> → type checks enforced     │
│  List<Integer> → separate type checks    │
│                                          │
│  RUNTIME (after erasure):                │
│  List<String> → List (raw type)          │
│  List<Integer> → List (raw type)         │
│                                          │
│  Both become the SAME class!             │
│  list instanceof List<String> → ERROR    │
└──────────────────────────────────────────┘
```

### Consequences of Type Erasure

| What You CAN'T Do | Why |
|---|---|
| `new T()` | JVM doesn't know what `T` is at runtime |
| `T[] arr = new T[10]` | Can't create generic arrays |
| `obj instanceof List<String>` | Type parameter erased at runtime |
| `T.class` | No class literal for type parameters |
| Overload by generic type: `void f(List<String>)` + `void f(List<Integer>)` | Both erase to `f(List)` |

### Workaround: Type Tokens

```java
public class JsonParser {
    // Pass Class<T> as a "type token" to preserve type info at runtime
    public <T> T parse(String json, Class<T> type) {
        // Uses type at runtime for deserialization
        return objectMapper.readValue(json, type);
    }
}

User user = parser.parse(json, User.class);
```

> **💡 CORE INSIGHT**
> Type erasure was a **deliberate design decision** for backward compatibility. Java 5 generics had to work with Java 1.4 bytecode without changes to the JVM. The trade-off: less runtime type information, but seamless migration of existing code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.8 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Using raw types (`List` instead of `List<String>`) | Loses type safety | Always specify type parameters |
| `instanceof` with generic type | Doesn't work (erasure) | Use `instanceof List<?>` or raw type |
| Creating generic arrays (`new T[10]`) | Compiler error | Use `List<T>` or `@SuppressWarnings` with `(T[]) new Object[10]` |
| Ignoring PECS | Overly restrictive method signatures | Apply Producer Extends, Consumer Super |
| Confusing `List<Object>` with `List<?>` | `List<Object>` accepts only `List<Object>`; `List<?>` accepts any `List` | Use `<?>` for "any type" read-only |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.9 — Interview Questions

1. What problem do generics solve?
2. What is type erasure? Why does Java use it?
3. What is the difference between `List<Object>`, `List<?>`, and `List`?
4. Explain PECS with an example.
5. What is a bounded type parameter? Give an example.
6. Can you create an instance of a type parameter (`new T()`)? Why not?
7. What is the difference between `<? extends T>` and `<? super T>`?
8. Why can't you create generic arrays?
9. How does `Collections.copy()` use PECS?
10. What are type tokens and why are they needed?
11. What is a generic method vs a generic class?
12. Can you overload methods that differ only by generic type?
13. What is reifiable vs non-reifiable type?
14. What does `<T extends Comparable<T>>` mean?
15. How do you work around type erasure for serialization/deserialization?
16. What is a recursive type bound? Give an example.
17. What is a bridge method? When does the compiler generate one?
18. Can enums be generic? Can constructors be generic?
19. What is a raw type and why should you avoid it?
20. Explain the diamond operator `<>` and type inference.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Generics provide compile-time type safety for collections and reusable components. Type parameters (`<T>`) allow writing code that works with any type while maintaining safety. Bounded types (`<T extends X>`) constrain what types are allowed. Wildcards (`?`) handle variance: `<? extends T>` for reading (producers), `<? super T>` for writing (consumers) — remembered as PECS. All generic type information is erased at runtime (type erasure) for backward compatibility, which creates limitations around reflection, arrays, and runtime type checks.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Generics provide compile-time type safety for parameterized types
2. Before generics, collections stored `Object` — requiring unsafe casts
3. Type parameters: `T`, `E`, `K`, `V`, `R` are conventions, not rules
4. `<T extends X>` restricts T to subtypes of X (upper bound)
5. Multiple bounds: `<T extends A & B>` — class first, then interfaces
6. `<?>` = unbounded wildcard, accepts any type, read-only
7. `<? extends T>` = upper bounded wildcard, for reading (producer)
8. `<? super T>` = lower bounded wildcard, for writing (consumer)
9. PECS: Producer Extends, Consumer Super
10. Type erasure removes all generic type info at runtime
11. You cannot: `new T()`, `new T[]`, `instanceof List<String>`
12. Raw types (`List` without `<>`) bypass generics — avoid them
13. The diamond operator `<>` enables type inference: `new ArrayList<>()`
14. Generic methods declare `<T>` before the return type
15. Bridge methods are compiler-generated to preserve polymorphism after erasure
16. Type tokens (`Class<T>`) pass type info to runtime
17. `List<String>` and `List<Integer>` are the SAME class at runtime
18. Recursive bounds: `<T extends Comparable<T>>` — T can compare to itself
19. Generics + varargs = heap pollution warning — use `@SafeVarargs`
20. Prefer `List<T>` over `T[]` — generics and arrays don't mix well

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What does PECS stand for? | Producer Extends, Consumer Super |
| What is type erasure? | Compiler removes generic type info — at runtime, `List<String>` becomes `List` |
| Can you do `new T()`? | No — type erasure means JVM doesn't know T's concrete type |
| `List<?>` vs `List<Object>`? | `<?>` accepts any List (read-only); `List<Object>` only accepts `List<Object>` |
| What is a bounded type? | `<T extends X>` restricts T to subtypes of X |
| What is a type token? | Passing `Class<T>` to preserve runtime type info |
| What is a raw type? | Generic class used without type parameter: `List` instead of `List<String>` |
| When to use `<? extends T>`? | When you only READ from the collection |
| When to use `<? super T>`? | When you only WRITE to the collection |
| What is a bridge method? | Compiler-generated method to maintain polymorphism after erasure |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer uses generics to build **self-documenting, compile-time-safe APIs**:

- *"This method returns `ApiResponse<User>`, not just `ApiResponse` — the caller knows exactly what's inside without reading Javadoc."*
- *"I'll use PECS on this utility method so it works with `List<Integer>` AND `List<Number>`."*
- *"We need a type token here because Jackson needs to know the target type at runtime for deserialization."*

Generics are not about syntax — they're about **encoding contracts into the type system** so the compiler enforces them.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
