# Appendix A: Complete Cheat Sheet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Java Platform

| Item | Detail |
|------|--------|
| JDK | Development kit: compiler + JRE + tools |
| JRE | Runtime: JVM + standard libraries |
| JVM | Execution engine: class loader, GC, JIT |
| Bytecode | Platform-independent intermediate representation |
| JIT | Just-In-Time: compiles hot bytecode to native code |

## JVM Memory

| Area | Shared? | Contains |
|------|---------|----------|
| Heap | Yes | All objects and arrays |
| Method Area/Metaspace | Yes | Class metadata, static vars, constant pool |
| JVM Stack | Per-thread | Stack frames (local vars, operand stack) |
| PC Register | Per-thread | Current bytecode instruction address |

## JVM Flags

```
-Xms512m         Initial heap size
-Xmx4g           Maximum heap size
-XX:+UseG1GC     G1 garbage collector (default since Java 9)
-XX:+UseZGC      ZGC for low latency
-XX:+HeapDumpOnOutOfMemoryError   Heap dump on OOM
```

## Primitives

| Type | Size | Default |
|------|------|---------|
| byte | 1B | 0 |
| short | 2B | 0 |
| int | 4B | 0 |
| long | 8B | 0L |
| float | 4B | 0.0f |
| double | 8B | 0.0d |
| char | 2B | '\u0000' |
| boolean | ~1B | false |

## OOP Quick Reference

| Pillar | Mechanism | Keyword/Pattern |
|--------|-----------|----------------|
| Encapsulation | Private fields + public methods | `private`, getters/setters |
| Inheritance | Class extends class | `extends` |
| Polymorphism | Method overriding + dynamic dispatch | `@Override` |
| Abstraction | Interfaces + abstract classes | `interface`, `abstract` |

## Access Modifiers

| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| private | ✅ | ❌ | ❌ | ❌ |
| default | ✅ | ✅ | ❌ | ❌ |
| protected | ✅ | ✅ | ✅ | ❌ |
| public | ✅ | ✅ | ✅ | ✅ |

## Generics

```
<T>                Type parameter
<T extends X>      Upper bound
<? extends T>      Upper bounded wildcard (producer — read)
<? super T>        Lower bounded wildcard (consumer — write)
<?>                Unbounded wildcard
PECS               Producer Extends, Consumer Super
```

## Collections

| Need | Use | Avg Time |
|------|-----|----------|
| Indexed list | `ArrayList` | O(1) get |
| Unique elements | `HashSet` | O(1) |
| Unique + ordered | `LinkedHashSet` | O(1) |
| Unique + sorted | `TreeSet` | O(log n) |
| Key-value | `HashMap` | O(1) |
| Key-value + ordered | `LinkedHashMap` | O(1) |
| Key-value + sorted | `TreeMap` | O(log n) |
| Thread-safe map | `ConcurrentHashMap` | O(1) |
| FIFO queue | `ArrayDeque` | O(1) |
| Priority queue | `PriorityQueue` | O(log n) |

## HashMap Internals

```
Default capacity: 16
Default load factor: 0.75
Resize at: capacity × loadFactor
Treeify at: chain length ≥ 8
Untreeify at: chain length ≤ 6
Hash: key.hashCode() ^ (hashCode >>> 16)
Bucket: hash & (capacity - 1)
```

## Exception Hierarchy

```
Throwable
├── Error (DON'T CATCH)
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── IOException (CHECKED)
    ├── SQLException (CHECKED)
    └── RuntimeException (UNCHECKED)
        ├── NullPointerException
        ├── IllegalArgumentException
        └── IndexOutOfBoundsException
```

## I/O Quick Reference

```
Small file read:   Files.readString(path)
Small file write:  Files.writeString(path, content)
Large file read:   Files.lines(path) or BufferedReader
File copy:         Files.copy(src, dst) or FileChannel.transferTo()
NIO Buffer:        allocate → write → flip → read → clear
```

## Threading

| Tool | Use For |
|------|---------|
| `synchronized` | Simple mutual exclusion |
| `volatile` | Visibility flags |
| `ReentrantLock` | Advanced locking (tryLock, timeout) |
| `AtomicInteger` | Lock-free counters |
| `ExecutorService` | Thread pool management |
| `CompletableFuture` | Async pipelines |
| `ConcurrentHashMap` | Thread-safe map |
| `BlockingQueue` | Producer-consumer pattern |
| Virtual Threads | Millions of lightweight I/O-bound threads |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix B: 100 Flashcards

## Java Platform (1–10)

| # | Front | Back |
|---|-------|------|
| 1 | What is bytecode? | Platform-independent instructions executed by the JVM |
| 2 | JDK vs JRE? | JDK = development (compiler + JRE); JRE = runtime (JVM + libs) |
| 3 | What is JIT compilation? | Compiling hot bytecode to native machine code at runtime |
| 4 | Who created Java? | James Gosling at Sun Microsystems |
| 5 | What is the JVM? | Virtual machine that executes bytecode, manages memory, provides GC |
| 6 | What is the operand stack? | Stack the JVM uses to execute bytecode operations |
| 7 | What is an LTS release? | Long-Term Support version — receives updates for years |
| 8 | Why is Java good for backend? | JIT performance, type safety, ecosystem, GC, threading |
| 9 | What is the classpath? | Set of locations where JVM finds .class files to load |
| 10 | Stack-based vs register-based VM? | JVM is stack-based; CPU is register-based; JIT bridges them |

## JVM (11–25)

| # | Front | Back |
|---|-------|------|
| 11 | Where do objects live? | On the Heap (shared across all threads) |
| 12 | Parent delegation model? | ClassLoader delegates to parent first; prevents replacing core classes |
| 13 | Generational hypothesis? | Most objects die young — basis for generational GC |
| 14 | What is Eden space? | Young Gen area where new objects are first allocated |
| 15 | Minor vs Major GC? | Minor = Young Gen (fast); Major = Old Gen (slow) |
| 16 | What is -Xmx? | Maximum heap size JVM flag |
| 17 | PermGen vs Metaspace? | Metaspace (Java 8+) replaced PermGen; uses native memory |
| 18 | What is escape analysis? | JIT optimization; short-lived objects allocated on stack |
| 19 | Stop-the-World pause? | GC pauses all app threads to collect garbage safely |
| 20 | What is G1 GC? | Default GC since Java 9; region-based, predictable pauses |
| 21 | What is ZGC? | Ultra-low latency GC; sub-millisecond pauses |
| 22 | Why set -Xms = -Xmx? | Avoids runtime heap resizing overhead |
| 23 | ClassNotFoundException vs NoClassDefFoundError? | CNFE = class not on classpath at load; NCDFE = was available at compile, missing at runtime |
| 24 | What is the constant pool? | Per-class table of literals and symbolic references |
| 25 | Tiered compilation? | Interpreter → C1 (fast compile) → C2 (optimized compile) |

## Types & OOP (26–45)

| # | Front | Back |
|---|-------|------|
| 26 | How many primitives? | 8: byte, short, int, long, float, double, char, boolean |
| 27 | Primitives live where? | On the stack (not the heap) |
| 28 | == vs .equals() for objects? | == compares references; .equals() compares content |
| 29 | What is autoboxing? | Auto conversion of primitive to wrapper (int → Integer) |
| 30 | Integer cache range? | -128 to 127 |
| 31 | What is dynamic dispatch? | JVM selects method based on runtime object type |
| 32 | equals/hashCode contract? | Equal objects MUST have equal hash codes |
| 33 | Why are Strings immutable? | Security, thread safety, pool optimization, hash caching |
| 34 | StringBuilder vs StringBuffer? | StringBuilder = not thread-safe (faster); StringBuffer = synchronized |
| 35 | What is a Java Record? | Immutable data class with auto equals/hashCode/toString |
| 36 | Interface vs abstract class? | Interface = contract; abstract class = base type with state |
| 37 | Can interface have state? | Only public static final constants |
| 38 | What is encapsulation? | Hiding internal state behind methods |
| 39 | What is polymorphism? | One interface, many implementations |
| 40 | Java pass-by? | Always pass-by-value (primitives: value; objects: copy of reference) |
| 41 | What is an enum? | Type-safe set of constants; each is a singleton instance |
| 42 | Multiple class inheritance? | Not allowed in Java; multiple interface implementation is OK |
| 43 | What does final mean? | Variable: can't reassign. Method: can't override. Class: can't extend |
| 44 | float/double for money? | NEVER — use BigDecimal (precision errors) |
| 45 | What is the String Pool? | JVM cache that deduplicates string literals |

## Generics (46–60)

| # | Front | Back |
|---|-------|------|
| 46 | What does PECS stand for? | Producer Extends, Consumer Super |
| 47 | What is type erasure? | Generic type info removed at runtime; List\<String\> becomes List |
| 48 | Can you do new T()? | No — type erased, JVM doesn't know T's type |
| 49 | List\<?\> vs List\<Object\>? | \<?\> accepts any list (read-only); List\<Object\> only List\<Object\> |
| 50 | What is a bounded type? | \<T extends X\> restricts T to subtypes of X |
| 51 | What is a type token? | Passing Class\<T\> to preserve runtime type info |
| 52 | What is a raw type? | Generic used without type parameter: List instead of List\<String\> |
| 53 | \<? extends T\> for? | Reading (producing) — upper bounded wildcard |
| 54 | \<? super T\> for? | Writing (consuming) — lower bounded wildcard |
| 55 | Bridge method? | Compiler-generated to maintain polymorphism after erasure |
| 56 | Can enums be generic? | No |
| 57 | Diamond operator? | \<\> — compiler infers type: new ArrayList\<\>() |
| 58 | Generic array creation? | Not allowed: new T[10] is illegal |
| 59 | Why does erasure exist? | Backward compatibility with pre-Java 5 code |
| 60 | Recursive type bound? | \<T extends Comparable\<T\>\> — T can compare to itself |

## Collections (61–80)

| # | Front | Back |
|---|-------|------|
| 61 | What backs HashSet? | A HashMap (elements are keys) |
| 62 | HashMap default capacity? | 16 |
| 63 | HashMap load factor? | 0.75 |
| 64 | When does treeification happen? | Bucket chain length ≥ 8 |
| 65 | ArrayList vs LinkedList? | ArrayList almost always — cache-friendly, less overhead |
| 66 | Thread-safe Map? | ConcurrentHashMap |
| 67 | Immutable List creation? | List.of("a", "b", "c") — Java 9+ |
| 68 | Fail-fast iterator? | Throws ConcurrentModificationException if modified during iteration |
| 69 | PriorityQueue ordering? | Comparable or Comparator — NOT FIFO |
| 70 | What is lock striping? | ConcurrentHashMap locks segments, not whole map |
| 71 | HashMap resize trigger? | size > capacity × loadFactor |
| 72 | ArrayDeque vs Stack? | ArrayDeque preferred — not synchronized, array-backed |
| 73 | containsValue() time? | O(n) — must scan all entries |
| 74 | How does HashMap hash? | hashCode() ^ (hashCode >>> 16) — spreads bits |
| 75 | Comparable vs Comparator? | Comparable = natural order (class implements); Comparator = external |
| 76 | TreeMap backing? | Red-Black Tree — O(log n), sorted by key |
| 77 | LinkedHashMap access-order mode? | true in constructor = LRU order; false = insertion order |
| 78 | What is CopyOnWriteArrayList? | Thread-safe list; copies array on every write |
| 79 | When to use CopyOnWriteArrayList? | Reads >> writes (e.g., listener lists) |
| 80 | HashMap worst case? | O(n) if all keys collide; O(log n) after treeification |

## Exceptions (81–90)

| # | Front | Back |
|---|-------|------|
| 81 | Checked vs unchecked? | Checked = compiler forces handling; Unchecked = RuntimeException |
| 82 | What does finally do? | Always executes after try/catch — for cleanup |
| 83 | try-with-resources? | Auto-closes AutoCloseable resources |
| 84 | Exception chaining? | Passing cause: new Ex(msg, cause) — preserves root cause |
| 85 | Can you catch Error? | Technically yes, but NEVER should |
| 86 | throw vs throws? | throw = throw exception; throws = method declaration |
| 87 | Why not exceptions for flow control? | ~100x slower than if-checks |
| 88 | When doesn't finally run? | System.exit() or JVM crash |
| 89 | Suppressed exception? | Exception from close() when try already threw |
| 90 | Multi-catch syntax? | catch (IOException \| SQLException e) |

## I/O (91–95)

| # | Front | Back |
|---|-------|------|
| 91 | What does flip() do? | Sets limit=position, position=0 — write→read mode switch |
| 92 | java.io vs java.nio? | io = stream/blocking; nio = buffer/channel |
| 93 | What is zero-copy? | OS transfers data between FDs without user-space copy |
| 94 | Path vs File? | Path = NIO.2 (modern, immutable); File = legacy |
| 95 | Why avoid Java serialization? | Security vulnerabilities, versioning, performance |

## Concurrency (96–100)

| # | Front | Back |
|---|-------|------|
| 96 | What is a race condition? | Threads modify shared state unsynchronized — unpredictable |
| 97 | synchronized vs volatile? | synchronized = atomicity + visibility; volatile = visibility only |
| 98 | What is a deadlock? | Threads permanently blocked, each waiting for other's lock |
| 99 | Virtual threads benefit? | Millions of lightweight threads; blocking doesn't waste OS threads |
| 100 | run() vs start()? | run() = same thread; start() = new OS thread |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix C: 50 Self-Test Questions

1. What is the difference between JDK, JRE, and JVM?
2. Explain the complete lifecycle of a Java program from `.java` to execution.
3. What is bytecode? Why doesn't Java compile to machine code directly?
4. What are the JVM runtime data areas? Which are shared and which are per-thread?
5. Explain generational garbage collection. What is the generational hypothesis?
6. Name three GC algorithms and their best use cases.
7. What are the 8 primitive types in Java? Which should you never use for money?
8. Explain `==` vs `.equals()` for Integer objects with values 127 and 128.
9. What are the four pillars of OOP? Give a backend example of each.
10. Explain the `equals()` and `hashCode()` contract. What breaks if you violate it?
11. What is polymorphism and how does the JVM implement it (virtual method dispatch)?
12. When should you use an interface vs an abstract class?
13. What is the String Pool? Why are Strings immutable?
14. What is type erasure? List three things you cannot do because of it.
15. Explain PECS with a concrete code example.
16. What is the difference between `List<Object>`, `List<?>`, and raw `List`?
17. Walk through `HashMap.put()` step by step, including hash computation and collision handling.
18. When does HashMap treeify a bucket? When does it untreeify?
19. Why should you use `ArrayList` over `LinkedList` in almost all cases?
20. How does `ConcurrentHashMap` achieve thread safety without locking the entire map?
21. What is a fail-fast iterator? How does it detect modification?
22. Implement an LRU cache using `LinkedHashMap`.
23. What is the exception hierarchy? Explain checked vs unchecked vs Error.
24. What is try-with-resources? What interface must the resource implement?
25. Design a custom exception hierarchy for a backend e-commerce service.
26. What happens if both `try` and `finally` have return statements?
27. What is the Decorator Pattern in Java I/O? Give an example.
28. How do you read a 10GB file efficiently in Java?
29. Explain ByteBuffer: position, limit, capacity, and the flip() operation.
30. What is zero-copy in FileChannel.transferTo()?
31. What is a race condition? Write code that demonstrates one and code that fixes it.
32. Explain `synchronized` vs `volatile` vs `AtomicInteger`.
33. What is a deadlock? Write code that creates one. How do you prevent it?
34. What is an ExecutorService? Why use thread pools instead of raw threads?
35. Why should you never use unbounded thread pools in production?
36. Explain `CompletableFuture`. Write a pipeline that fetches a user and their orders concurrently.
37. What are Virtual Threads? When should you use them vs platform threads?
38. What is `ReentrantLock`? How does it differ from `synchronized`?
39. Explain the producer-consumer pattern using `BlockingQueue`.
40. What is `ThreadLocal`? When would you use it in a backend service?
41. What JVM flags would you configure for a production backend service? Explain each.
42. What is JIT compilation? Why do Java servers get faster over time?
43. How would you diagnose an `OutOfMemoryError` in production?
44. What is the difference between `Comparable` and `Comparator`?
45. When would you NOT choose Java for a backend service?
46. What is the difference between `ClassNotFoundException` and `NoClassDefFoundError`?
47. How does `ReadWriteLock` improve concurrency over `synchronized`?
48. What is CAS (Compare-And-Swap)? How do atomic classes use it?
49. Explain the Coffman conditions for deadlock.
50. Design a thread-safe, bounded, in-memory cache with TTL expiration.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix D: Last-Minute Revision & Interview Preparation

## Top 30 Things to Know Before an Interview

1. **JVM Memory**: Heap (objects) + Stack (method calls) + Metaspace (class metadata)
2. **GC**: Generational (Young + Old), G1 is default, ZGC for low latency
3. **JIT**: Interprets first, JIT-compiles hot methods, tiered compilation
4. **Primitives**: 8 types, stack-allocated, never use float/double for money
5. **== vs .equals()**: == is reference; .equals() is content; Integer cache -128 to 127
6. **equals/hashCode contract**: Equal objects must have equal hash codes
7. **String**: Immutable, pooled, use StringBuilder for concatenation in loops
8. **OOP**: Encapsulation, Inheritance, Polymorphism, Abstraction
9. **Interface vs Abstract**: Interface = contract; Abstract = shared state + behavior
10. **Generics**: Compile-time type safety; erased at runtime
11. **PECS**: Producer Extends, Consumer Super
12. **Type Erasure**: No new T(), no instanceof List\<String\>, no generic arrays
13. **ArrayList**: Array-backed, O(1) get, O(1) amortized add — use by default
14. **HashMap**: hash → bucket → chain/tree; capacity 16, LF 0.75, treeify at 8
15. **HashMap.put()**: hashCode → bucket index → collision handling → resize check
16. **ConcurrentHashMap**: Lock striping, thread-safe, use instead of Hashtable
17. **Checked exceptions**: Must handle (IOException); Unchecked: bugs (NPE)
18. **try-with-resources**: Auto-closes AutoCloseable; always use for I/O
19. **finally**: Always runs; never return from finally
20. **Files API**: readString, writeString, lines (streaming), copy, walk
21. **NIO Buffer**: allocate → write → flip → read → clear
22. **Race condition**: Unsynchronized shared state → data corruption
23. **synchronized**: Monitor lock, mutual exclusion, reentrant
24. **volatile**: Visibility guarantee, no atomicity for compound ops
25. **Thread pools**: ExecutorService, bounded queue, rejection policy
26. **CompletableFuture**: Async pipelines — supplyAsync, thenApply, thenCombine
27. **Deadlock**: Circular wait on locks; prevent with lock ordering
28. **Virtual Threads**: Lightweight, JVM-managed, millions possible, best for I/O
29. **AtomicInteger**: Lock-free, CAS-based, use for simple counters
30. **Production flags**: -Xms=-Xmx, +HeapDumpOnOutOfMemoryError, +UseG1GC

## Common "Trick" Interview Questions

| Question | Trap | Correct Answer |
|----------|------|---------------|
| Is Java pass-by-reference? | Many say yes | **No. Java is always pass-by-value.** Object references are passed by value. |
| Can you override a static method? | Confuses with hiding | **No. Static methods are hidden, not overridden.** No dynamic dispatch. |
| Is `String` a primitive? | Strings feel basic | **No. String is a class (reference type).** It's immutable and pooled. |
| Can `finally` not execute? | "finally always runs" | **Yes: System.exit(), JVM crash, infinite loop in try, thread killed.** |
| What's the output of `new Integer(127) == new Integer(127)`? | Cache confusion | **false.** `new` always creates a new object, bypassing cache. |
| Can you catch `OutOfMemoryError`? | Error = uncatchable? | **Technically yes, but you should NOT.** JVM state is unreliable after OOM. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix E: Frequently Confused Concepts

| Concept A | Concept B | Key Difference |
|-----------|-----------|---------------|
| JDK | JRE | JDK includes compiler + JRE; JRE is runtime only |
| Heap | Stack | Heap = objects (shared); Stack = method calls (per-thread) |
| == | .equals() | == compares references; .equals() compares content |
| Checked | Unchecked | Checked = compiler-enforced; Unchecked = RuntimeException |
| Error | Exception | Error = JVM failure (don't catch); Exception = application failure |
| throw | throws | throw = throws exception; throws = method declaration |
| Interface | Abstract class | Interface = contract; Abstract = base class with state |
| Comparable | Comparator | Comparable = self-comparison; Comparator = external comparison |
| ArrayList | LinkedList | ArrayList = array-backed; LinkedList = node-based (ArrayList wins) |
| HashMap | Hashtable | HashMap = not synchronized; Hashtable = synchronized (legacy, avoid) |
| synchronized | volatile | synchronized = atomicity; volatile = visibility only |
| Runnable | Callable | Runnable = no return, no throws; Callable = returns value, throws |
| start() | run() | start() = new thread; run() = same thread |
| String | StringBuilder | String = immutable; StringBuilder = mutable |
| overloading | overriding | Overloading = same name, different params; Overriding = subclass redefines |
| concurrency | parallelism | Concurrency = structure; Parallelism = simultaneous execution |
| process | thread | Process = isolated; Thread = shared memory within a process |
| Minor GC | Major GC | Minor = Young Gen (fast); Major = Old Gen (slow, STW) |
| extends (class) | extends (generics) | Class: inheritance; Generics: upper bound (includes interfaces) |
| final (variable) | final (class) | Variable: can't reassign; Class: can't extend |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix F: Glossary

| Term | Definition |
|------|-----------|
| **Autoboxing** | Automatic conversion of primitive to wrapper object |
| **Bytecode** | Platform-independent instructions generated by javac |
| **CAS** | Compare-And-Swap: atomic CPU instruction for lock-free operations |
| **ClassLoader** | JVM component that loads .class files into memory |
| **Concurrency** | Multiple tasks in progress, overlapping in time |
| **Deadlock** | Two+ threads permanently blocked, each waiting for the other |
| **Dynamic Dispatch** | JVM selects method implementation based on runtime object type |
| **Encapsulation** | Hiding internal state behind public methods |
| **Erasure** | Removal of generic type information at compile time |
| **Fail-Fast** | Iterator that throws if collection is modified during iteration |
| **GC** | Garbage Collection: automatic memory reclamation |
| **Generics** | Parameterized types for compile-time type safety |
| **Heap** | Shared memory area where all objects are allocated |
| **Immutable** | Object whose state cannot change after creation |
| **JIT** | Just-In-Time compilation: bytecode to native code at runtime |
| **JVM** | Java Virtual Machine: executes bytecode |
| **Lock Striping** | Dividing data into segments with independent locks |
| **LTS** | Long-Term Support release (Java 11, 17, 21) |
| **Metaspace** | Memory area for class metadata (replaced PermGen in Java 8) |
| **Monitor** | Intrinsic lock associated with every Java object |
| **NIO** | New I/O: buffer-based, channel-oriented I/O system |
| **PECS** | Producer Extends, Consumer Super: wildcard guideline |
| **Polymorphism** | One interface, multiple implementations |
| **Race Condition** | Bug from unsynchronized concurrent access to shared state |
| **Reentrant** | Lock that can be re-acquired by the thread that holds it |
| **Serialization** | Converting object to byte stream for storage/transmission |
| **Stack Frame** | Per-method data: local variables, operand stack, return address |
| **Synchronized** | Keyword for mutual exclusion via monitor lock |
| **Thread Pool** | Pre-created threads that process tasks from a queue |
| **Treeify** | HashMap converting a long bucket chain to Red-Black Tree |
| **Type Token** | Passing Class\<T\> to preserve type info at runtime |
| **Virtual Thread** | Lightweight JVM-managed thread (Java 21, Project Loom) |
| **Volatile** | Keyword ensuring variable reads/writes are from/to main memory |
| **Wildcard** | `?` in generics representing an unknown type |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## End of Volume 1

> *"The best time to learn the fundamentals was years ago.*
> *The second best time is now."*

You now have a solid foundation in Java's core: the platform, the JVM, the type system, generics, collections, exception handling, file I/O, and multithreading. These are the building blocks upon which everything else — Spring, databases, microservices, distributed systems — is built.

Master these fundamentals, and the frameworks will make sense. Skip them, and you'll be copy-pasting Stack Overflow answers without understanding why they work.

**Volume 2** will cover: **Spring Framework, REST APIs, Databases, and Backend Architecture.**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
