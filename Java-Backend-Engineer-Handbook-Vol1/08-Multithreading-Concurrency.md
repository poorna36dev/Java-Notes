# Chapter 8: Multithreading and Concurrency

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master threads, synchronization, locks, concurrent collections, ExecutorService, CompletableFuture, and Virtual Threads |
| **Estimated Reading Time** | 150 minutes |
| **Difficulty** | ★★★★★ |
| **Prerequisites** | Chapters 1–6 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.1 — Core Idea

Concurrency is the ability to execute multiple tasks **overlapping in time**. Backend servers handle thousands of concurrent requests — each request is processed on a separate thread. Understanding threads, synchronization, and concurrent data structures is **the single most important skill** for backend engineers.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.2 — Why Concurrency Exists

### The Problem

A backend server receives 10,000 requests/second. Each request takes 50ms (including database queries). If processed sequentially:

```
Sequential: 10,000 × 50ms = 500 seconds to process 1 second of traffic
→ Impossible. Server can't keep up.
```

### The Solution

Process requests **concurrently** on multiple threads:

```
Thread 1: ──[Request A: 50ms]──[Request E: 50ms]──
Thread 2: ──[Request B: 50ms]──[Request F: 50ms]──
Thread 3: ──[Request C: 50ms]──[Request G: 50ms]──
Thread 4: ──[Request D: 50ms]──[Request H: 50ms]──

With 500 threads: 10,000 requests / 500 threads = 20 requests/thread/sec
Each thread handles 20 × 50ms = 1 second. ✓ Server keeps up.
```

```
┌────────────────────────────────────────────────┐
│     CONCURRENCY vs PARALLELISM                 │
├────────────────────────────────────────────────┤
│                                                │
│  CONCURRENCY (logical):                        │
│  Multiple tasks in progress at the same time   │
│  (may interleave on 1 CPU core)                │
│                                                │
│  Core 1: ─A─B─A─B─A─                          │
│                                                │
│  PARALLELISM (physical):                       │
│  Multiple tasks executing simultaneously       │
│  (requires multiple CPU cores)                 │
│                                                │
│  Core 1: ─A─A─A─A─A─                          │
│  Core 2: ─B─B─B─B─B─                          │
│                                                │
│  Concurrency is about STRUCTURE.               │
│  Parallelism is about EXECUTION.               │
└────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.3 — Threads in Java

### Creating Threads

```java
// Method 1: Extend Thread (rarely used)
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running on: " + Thread.currentThread().getName());
    }
}
new MyThread().start();

// Method 2: Implement Runnable (preferred — separates task from thread)
Runnable task = () -> {
    System.out.println("Running on: " + Thread.currentThread().getName());
};
new Thread(task).start();

// Method 3: Callable + Future (returns a result)
Callable<Integer> computation = () -> {
    return expensiveCalculation();
};
```

### Thread Lifecycle

```
       ┌──────────┐
       │   NEW    │  Thread created, not started
       └────┬─────┘
            │ .start()
            ▼
       ┌──────────┐      .sleep(), .wait(),
       │ RUNNABLE │ ───► blocked I/O
       │          │ ◄─── ┌──────────────┐
       └────┬─────┘      │   BLOCKED /  │
            │            │   WAITING /  │
            │            │ TIMED_WAITING│
            │            └──────────────┘
            │ run() completes
            ▼
       ┌──────────┐
       │TERMINATED│  Thread is done
       └──────────┘
```

| State | Meaning |
|-------|---------|
| **NEW** | Created but `start()` not called |
| **RUNNABLE** | Running or ready to run (in OS run queue) |
| **BLOCKED** | Waiting to acquire a monitor lock |
| **WAITING** | Waiting indefinitely (`wait()`, `join()`, `park()`) |
| **TIMED_WAITING** | Waiting with timeout (`sleep(ms)`, `wait(ms)`) |
| **TERMINATED** | `run()` completed or exception thrown |

> **⚠️ WARNING**
> **Never call `run()` directly** — it executes on the CURRENT thread. Call `start()` to create a new OS thread and invoke `run()` on it. This is a common interview catch.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.4 — The Shared State Problem

### Race Conditions

When multiple threads read and write shared data without synchronization:

```java
public class Counter {
    private int count = 0;  // SHARED STATE

    public void increment() {
        count++;  // NOT ATOMIC — this is actually 3 operations:
        // 1. READ count from memory
        // 2. ADD 1
        // 3. WRITE result back to memory
    }
}
```

```
Thread A                    Thread B
─────────                   ─────────
READ count (0)
                            READ count (0)    ← Reads STALE value!
ADD 1 → 1
                            ADD 1 → 1
WRITE 1
                            WRITE 1           ← Overwrites Thread A's work!

Expected: 2    Actual: 1    ← BUG! Lost update.
```

> **💡 CORE INSIGHT**
> Race conditions are the #1 source of concurrency bugs. They are **non-deterministic** — the bug might appear once in 10,000 runs, making them extremely hard to reproduce and debug. The fix is **synchronization** — ensuring only one thread accesses shared state at a time.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.5 — Synchronization

### `synchronized` Keyword

```java
public class SafeCounter {
    private int count = 0;

    // synchronized method — acquires lock on 'this'
    public synchronized void increment() {
        count++;  // Only one thread can execute this at a time
    }

    // synchronized block — more granular
    public void incrementBlock() {
        synchronized (this) {  // Lock on 'this' object
            count++;
        }
    }
}
```

**How it works internally — Monitor Locks:**

```
┌──────────────────────────────────────────────────┐
│            MONITOR LOCK                          │
├──────────────────────────────────────────────────┤
│                                                  │
│  Every Java object has a MONITOR (intrinsic lock)│
│                                                  │
│  Thread A: synchronized(obj) {                   │
│    ├── Acquires obj's monitor lock               │
│    ├── Executes critical section                 │
│    └── Releases lock on exit                     │
│  }                                               │
│                                                  │
│  Thread B: synchronized(obj) {                   │
│    ├── Tries to acquire obj's lock               │
│    ├── Lock held by A → BLOCKED                  │
│    ├── A releases → B acquires → executes        │
│    └── Releases lock                             │
│  }                                               │
└──────────────────────────────────────────────────┘
```

### `volatile` Keyword

`volatile` ensures **visibility** — changes by one thread are immediately visible to all others:

```java
public class ShutdownFlag {
    private volatile boolean running = true;  // volatile ensures visibility

    public void stop() {
        running = false;  // Immediately visible to other threads
    }

    public void run() {
        while (running) {  // Reads latest value, not cached copy
            doWork();
        }
    }
}
```

| Mechanism | Atomicity | Visibility | Ordering | Use For |
|-----------|-----------|------------|----------|---------|
| `synchronized` | ✅ | ✅ | ✅ | Compound operations |
| `volatile` | ❌ (only reads/writes) | ✅ | ✅ | Flags, simple state |

> **🧠 MEMORY TRICK**
> **`synchronized`** = mutex lock — one thread at a time, full protection.
> **`volatile`** = "always read from main memory" — no caching, but no atomicity for compound operations like `count++`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.6 — java.util.concurrent — The Concurrency Toolkit

### AtomicInteger (Lock-Free)

```java
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();    // Atomic — uses CPU CAS instruction
counter.compareAndSet(5, 10); // Atomic compare-and-swap
```

### ReentrantLock (Explicit Lock)

```java
private final ReentrantLock lock = new ReentrantLock();

public void transfer(Account from, Account to, BigDecimal amount) {
    lock.lock();
    try {
        from.debit(amount);
        to.credit(amount);
    } finally {
        lock.unlock();  // ALWAYS in finally — prevents deadlock on exception
    }
}
```

| Feature | `synchronized` | `ReentrantLock` |
|---------|---------------|-----------------|
| Syntax | Keyword (implicit) | API (explicit lock/unlock) |
| Try-lock | ❌ | ✅ `tryLock()` — non-blocking attempt |
| Timeout | ❌ | ✅ `tryLock(timeout, unit)` |
| Interruptible | ❌ | ✅ `lockInterruptibly()` |
| Fairness | ❌ | ✅ `new ReentrantLock(true)` |
| Condition variables | `wait()/notify()` | Multiple `Condition` objects |

### ReadWriteLock

```java
ReadWriteLock rwLock = new ReentrantReadWriteLock();

// Multiple readers can read simultaneously
rwLock.readLock().lock();
try {
    return cache.get(key);  // Many threads can do this concurrently
} finally {
    rwLock.readLock().unlock();
}

// Only one writer at a time, blocks all readers
rwLock.writeLock().lock();
try {
    cache.put(key, value);  // Exclusive access
} finally {
    rwLock.writeLock().unlock();
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.7 — ExecutorService — Thread Pool Management

### The Problem with Raw Threads

Creating a new `Thread` for every request is expensive:
- Thread creation: ~1ms + ~1MB stack memory
- 10,000 concurrent requests = 10,000 threads = 10GB just for stacks
- OS thread scheduling overhead

### The Solution: Thread Pools

```java
// Fixed pool — N threads, reused across tasks
ExecutorService executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);

// Submit tasks
Future<User> futureUser = executor.submit(() -> userService.findById(id));
executor.execute(() -> emailService.sendWelcome(user));  // fire-and-forget

// Get result (blocks until complete)
User user = futureUser.get(5, TimeUnit.SECONDS);  // With timeout

// Shutdown
executor.shutdown();  // Finish existing tasks, reject new ones
executor.awaitTermination(30, TimeUnit.SECONDS);
```

```
┌──────────────────────────────────────────────────┐
│               THREAD POOL                        │
├──────────────────────────────────────────────────┤
│                                                  │
│  Task Queue         Thread Pool (size=4)         │
│  ┌─────────┐       ┌────────────────────┐       │
│  │ Task 5  │       │ Thread 1 → Task 1  │       │
│  │ Task 6  │       │ Thread 2 → Task 2  │       │
│  │ Task 7  │       │ Thread 3 → Task 3  │       │
│  │   ...   │       │ Thread 4 → Task 4  │       │
│  └─────────┘       └────────────────────┘       │
│                                                  │
│  When Thread 1 finishes Task 1,                 │
│  it picks up Task 5 from the queue.             │
│  Threads are REUSED — not created/destroyed.    │
└──────────────────────────────────────────────────┘
```

### Pool Types

| Pool | Behavior | Use Case |
|------|----------|----------|
| `newFixedThreadPool(n)` | Fixed N threads, unbounded queue | General backend processing |
| `newCachedThreadPool()` | Creates threads on demand, reuses idle ones | Short-lived async tasks |
| `newSingleThreadExecutor()` | 1 thread, tasks processed sequentially | Ordered task processing |
| `newScheduledThreadPool(n)` | Scheduled/periodic tasks | Cron-like jobs, health checks |

> **⚠️ WARNING**
> **Never use `Executors.newFixedThreadPool()` or `newCachedThreadPool()` in production** without understanding their queue behavior:
> - `newFixedThreadPool`: unbounded `LinkedBlockingQueue` → can cause `OutOfMemoryError` if tasks pile up
> - `newCachedThreadPool`: creates unlimited threads → can exhaust OS resources
>
> **Use `ThreadPoolExecutor` directly** with bounded queues and rejection policies:
> ```java
> ExecutorService executor = new ThreadPoolExecutor(
>     4,                    // core pool size
>     8,                    // max pool size
>     60, TimeUnit.SECONDS, // idle thread keepalive
>     new ArrayBlockingQueue<>(1000), // BOUNDED queue
>     new ThreadPoolExecutor.CallerRunsPolicy() // rejection policy
> );
> ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.8 — CompletableFuture — Async Programming

```java
CompletableFuture<User> userFuture = CompletableFuture
    .supplyAsync(() -> userService.findById(id))           // Run async
    .thenApply(user -> enrichWithProfile(user))             // Transform result
    .thenApply(user -> enrichWithPreferences(user))         // Chain transformations
    .exceptionally(ex -> {                                  // Handle errors
        log.error("Failed to load user", ex);
        return User.defaultUser();
    });

// Combine multiple async operations
CompletableFuture<Order> orderFuture = CompletableFuture
    .supplyAsync(() -> orderService.findLatest(userId));

CompletableFuture<Dashboard> dashboard = userFuture
    .thenCombine(orderFuture, (user, order) -> 
        new Dashboard(user, order)                          // Combine when both complete
    );
```

```
┌──────────────────────────────────────────────────────┐
│        COMPLETABLEFUTURE PIPELINE                    │
├──────────────────────────────────────────────────────┤
│                                                      │
│  supplyAsync(findUser)                               │
│       │                                              │
│       ▼                                              │
│  thenApply(enrichProfile) ── runs after findUser     │
│       │                                              │
│       ▼                                              │
│  thenApply(enrichPrefs) ── runs after enrichProfile  │
│       │                                              │
│       ▼                                              │
│  thenCombine(orderFuture) ── waits for BOTH          │
│       │                                              │
│       ▼                                              │
│  Dashboard result                                    │
│                                                      │
│  All non-blocking — no thread sits idle waiting!     │
└──────────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.9 — Deadlocks

### What Is a Deadlock?

Two or more threads **permanently blocked**, each waiting for the other to release a lock.

```
Thread A                    Thread B
─────────                   ─────────
lock(accountA)              lock(accountB)
  ↓                           ↓
  try lock(accountB)          try lock(accountA)
  → BLOCKED (B holds it)      → BLOCKED (A holds it)
  
  ← DEADLOCK: Both wait forever →
```

### Four Conditions for Deadlock

All four must be true simultaneously (Coffman conditions):

1. **Mutual Exclusion** — resource held exclusively
2. **Hold and Wait** — hold one resource, wait for another
3. **No Preemption** — can't forcibly take a lock
4. **Circular Wait** — A waits for B, B waits for A

### Prevention: Lock Ordering

```java
// SOLUTION: Always acquire locks in consistent order (e.g., by account ID)
public void transfer(Account a, Account b, BigDecimal amount) {
    Account first = a.getId() < b.getId() ? a : b;
    Account second = a.getId() < b.getId() ? b : a;

    synchronized (first) {
        synchronized (second) {
            a.debit(amount);
            b.credit(amount);
        }
    }
}
```

> **🎯 INTERVIEW TIP**
> Deadlock questions are extremely common. Know: (1) the four conditions, (2) how to prevent (lock ordering, timeout, tryLock), (3) how to detect (`jstack` thread dump, look for "BLOCKED" threads waiting on each other).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.10 — Virtual Threads (Java 21+)

### The Problem with Platform Threads

Platform threads (OS threads) are expensive: ~1MB stack each. A server with 10,000 concurrent connections needs 10,000 threads = 10GB just for stacks.

### The Solution: Virtual Threads (Project Loom)

Virtual threads are **lightweight, JVM-managed threads** — millions can exist simultaneously:

```java
// Create virtual threads — extremely lightweight
Thread.startVirtualThread(() -> {
    handleRequest(request);
});

// Using ExecutorService with virtual threads
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request request : requests) {
        executor.submit(() -> handleRequest(request));
    }
}  // auto-shutdown
```

```
┌──────────────────────────────────────────────────┐
│     PLATFORM THREADS vs VIRTUAL THREADS          │
├──────────────────────────────────────────────────┤
│                                                  │
│  Platform Threads:                               │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │
│  │ 1MB  │ │ 1MB  │ │ 1MB  │ │ 1MB  │            │
│  │stack │ │stack │ │stack │ │stack │            │
│  └──────┘ └──────┘ └──────┘ └──────┘            │
│  4 threads = 4MB. 10K threads = 10GB.            │
│                                                  │
│  Virtual Threads:                                │
│  ┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐          │
│  │VT││VT││VT││VT││VT││VT││VT││VT││VT│ ...      │
│  └──┘└──┘└──┘└──┘└──┘└──┘└──┘└──┘└──┘          │
│  1 million VTs ≈ few hundred MB                  │
│  Mounted on carrier platform threads             │
│                                                  │
│  Virtual threads are CHEAP.                      │
│  Block freely — JVM unmounts from carrier.       │
└──────────────────────────────────────────────────┘
```

| Aspect | Platform Thread | Virtual Thread |
|--------|----------------|----------------|
| Memory | ~1MB stack | ~few KB |
| Creation cost | Expensive (OS call) | Cheap (JVM only) |
| Max count | ~thousands | ~millions |
| Blocking cost | Ties up OS thread | JVM unmounts — carrier freed |
| Best for | CPU-bound work | I/O-bound work (DB, HTTP, file) |

> **💡 CORE INSIGHT**
> Virtual threads don't make code faster — they make it **scale better**. A virtual thread blocking on a database call doesn't waste an OS thread. The JVM unmounts the virtual thread from its carrier and assigns the carrier to another virtual thread. This is similar to Go's goroutines.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.11 — Concurrent Collections

| Collection | Thread-Safe? | Strategy |
|-----------|-------------|----------|
| `ConcurrentHashMap` | ✅ | Lock striping (segment-level locks) |
| `CopyOnWriteArrayList` | ✅ | Copies entire array on write |
| `ConcurrentLinkedQueue` | ✅ | Lock-free (CAS operations) |
| `BlockingQueue` | ✅ | Blocks on empty (take) and full (put) |
| `Collections.synchronizedList()` | ✅ | Global lock on every operation (slow) |

> **🏭 PRODUCTION NOTE**
> Use `ConcurrentHashMap` for shared maps. Use `CopyOnWriteArrayList` only when reads vastly outnumber writes (e.g., listener lists). Use `BlockingQueue` for producer-consumer patterns.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.12 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Creating threads per request | Expensive, uncontrolled resource usage | Use thread pools (ExecutorService) |
| Unbounded thread pools | OutOfMemoryError under load | Use bounded pools with rejection policies |
| `synchronized` on wrong object | Threads lock different objects = no protection | Lock on shared, final object |
| Not making lock object `final` | Reference can change = different lock | `private final Object lock = new Object()` |
| Using `HashMap` in multi-threaded code | Race conditions, infinite loops in resize | Use `ConcurrentHashMap` |
| Calling `thread.run()` instead of `start()` | Runs on current thread, no concurrency | Always call `start()` |
| Ignoring `InterruptedException` | Breaks interruption contract | Restore interrupt flag or propagate |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8.13 — Interview Questions

1. What is the difference between concurrency and parallelism?
2. What is a race condition? How do you prevent it?
3. What is the difference between `synchronized` and `ReentrantLock`?
4. What is `volatile`? When would you use it instead of `synchronized`?
5. What is a deadlock? What are the four conditions? How do you prevent it?
6. What is a thread pool? Why use one instead of creating threads directly?
7. Explain `ExecutorService` and its factory methods.
8. What is `CompletableFuture`? How does it differ from `Future`?
9. What is the difference between `Runnable` and `Callable`?
10. What are Virtual Threads? How do they differ from platform threads?
11. What is `ConcurrentHashMap`? How does it achieve thread safety?
12. What is the difference between `wait()`/`notify()` and `Lock`/`Condition`?
13. Explain the thread lifecycle states.
14. What is `AtomicInteger`? What is CAS (Compare-And-Swap)?
15. What is `ThreadLocal`? When would you use it?
16. What is a `CountDownLatch`? A `CyclicBarrier`? A `Semaphore`?
17. What is the producer-consumer pattern? Implement it with `BlockingQueue`.
18. What is `ReadWriteLock`? When is it beneficial?
19. What happens when you call `thread.run()` vs `thread.start()`?
20. How do you handle `InterruptedException` correctly?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Concurrency enables backend servers to handle thousands of requests simultaneously. Threads share process memory, creating race condition risks that require synchronization (`synchronized`, `volatile`, locks). The `java.util.concurrent` package provides thread pools (ExecutorService), atomic variables, concurrent collections, and CompletableFuture for async pipelines. Java 21's Virtual Threads enable millions of lightweight threads for I/O-bound workloads. Deadlocks occur when threads circularly wait for locks — prevented by consistent lock ordering or timeouts.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Concurrency = multiple tasks in progress; Parallelism = simultaneous execution
2. Race condition: multiple threads modify shared state without synchronization
3. `synchronized` provides mutual exclusion via monitor locks
4. `volatile` ensures visibility but NOT atomicity for compound operations
5. `synchronized` is reentrant — a thread can re-acquire a lock it already holds
6. ReentrantLock adds tryLock, timeouts, fairness, and interruptibility
7. ReadWriteLock allows concurrent reads, exclusive writes
8. AtomicInteger uses CAS (Compare-And-Swap) — lock-free thread safety
9. Thread pools reuse threads — avoid per-task thread creation
10. Never use unbounded thread pools/queues in production
11. CompletableFuture enables non-blocking async pipelines
12. Deadlock requires: mutual exclusion + hold-and-wait + no preemption + circular wait
13. Prevent deadlock: consistent lock ordering, tryLock with timeout
14. Virtual Threads (Java 21): lightweight, JVM-managed, millions possible
15. Virtual threads excel at I/O-bound work — blocking is cheap
16. ConcurrentHashMap: thread-safe, lock-striped, O(1)
17. CopyOnWriteArrayList: thread-safe reads, expensive writes
18. BlockingQueue: thread-safe producer-consumer pattern
19. ThreadLocal: per-thread storage, no sharing, no synchronization needed
20. Always handle InterruptedException: restore flag or propagate

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| Race condition? | Multiple threads modify shared state unsynchronized — unpredictable results |
| `synchronized` vs `volatile`? | synchronized = atomicity + visibility; volatile = visibility only |
| What is a deadlock? | Two+ threads permanently blocked, each waiting for the other's lock |
| What is a thread pool? | Pre-created reusable threads that process tasks from a queue |
| Virtual threads benefit? | Millions of lightweight threads; blocking I/O doesn't waste OS threads |
| What is CAS? | Compare-And-Swap: atomic CPU instruction for lock-free concurrency |
| `run()` vs `start()`? | `run()` = same thread; `start()` = new thread |
| What is ThreadLocal? | Per-thread variable storage — no sharing, no synchronization |
| BlockingQueue purpose? | Thread-safe queue that blocks on empty (consumer) and full (producer) |
| Deadlock prevention? | Consistent lock ordering, tryLock with timeout, avoid nested locks |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior backend engineer thinks about concurrency **defensively**:

- *"Every field accessed by multiple threads needs synchronization or must be immutable."*
- *"I'll use a bounded thread pool with rejection policy — if we're overloaded, we fail fast rather than OOM."*
- *"This service is I/O-bound — Virtual Threads are perfect. We can handle 100K concurrent connections."*
- *"I never `catch (InterruptedException e) {}` — that breaks the shutdown protocol."*

They know that concurrency bugs are the **hardest to find and fix** — so they design to prevent them, not debug them after the fact.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
