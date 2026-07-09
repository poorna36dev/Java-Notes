# Chapter 5: The Collections Framework

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master the Collections hierarchy, internal architecture of List/Set/Map/Queue, performance characteristics, and choosing the right collection |
| **Estimated Reading Time** | 120 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapters 1–4 (especially Generics) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.1 — Core Idea

The Collections Framework is Java's standard library for data structures. It provides **interface-based abstractions** (List, Set, Map, Queue) with multiple implementations optimized for different use cases. Choosing the right collection is one of the most impactful performance decisions a backend engineer makes daily.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.2 — Why the Collections Framework Exists

### The Problem

Before Java 2, the standard library had `Vector`, `Hashtable`, and arrays — inconsistent APIs, all synchronized (slow), and no unifying design.

### The Solution

Java 2 introduced the **Collections Framework**: a unified architecture of interfaces, implementations, and algorithms.

```
┌────────────────────────────────────────────────────────┐
│             COLLECTIONS HIERARCHY                      │
├────────────────────────────────────────────────────────┤
│                                                        │
│                   Iterable<E>                          │
│                      │                                 │
│                  Collection<E>                         │
│                 /    |       \                          │
│              List<E>  Set<E>   Queue<E>                 │
│             /    \     |   \       \                    │
│     ArrayList  LinkedList  HashSet  TreeSet  PriorityQueue│
│                           LinkedHashSet                │
│                                                        │
│                   Map<K,V>  (separate hierarchy)       │
│                  /    |    \                            │
│           HashMap TreeMap LinkedHashMap                 │
│                                                        │
└────────────────────────────────────────────────────────┘
```

> **💡 CORE INSIGHT**
> The framework follows the **program to interfaces** principle. You write `List<User> users = new ArrayList<>()` — declaring the interface type, not the implementation. This lets you switch implementations (e.g., to `LinkedList`) without changing any other code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.3 — List: Ordered, Indexed Collection

### ArrayList — Internal Architecture

`ArrayList` is backed by a **resizable array**.

```
ArrayList<String> (size=5, capacity=10)

Internal array:
┌───────┬───────┬──────┬───────┬──────┬──────┬──────┬──────┬──────┬──────┐
│"Alice"│ "Bob" │"Carol"│"Dave"│"Eve" │ null │ null │ null │ null │ null │
└───────┴───────┴──────┴───────┴──────┴──────┴──────┴──────┴──────┴──────┘
  [0]     [1]     [2]     [3]    [4]    [5]    [6]    [7]    [8]    [9]
                                        ▲                              ▲
                                       size                        capacity
```

**Resizing (when capacity exhausted):**
```
1. Array is full (size == capacity)
2. new array = old capacity * 1.5 (approximately)
3. System.arraycopy() — copies all elements
4. Old array becomes eligible for GC

Cost: O(n) — but amortized O(1) for repeated adds
```

| Operation | Time Complexity | Why |
|-----------|----------------|-----|
| `get(index)` | **O(1)** | Direct array access |
| `add(element)` | **O(1)** amortized | Append to end |
| `add(index, element)` | **O(n)** | Shift elements right |
| `remove(index)` | **O(n)** | Shift elements left |
| `contains(element)` | **O(n)** | Linear scan |
| `size()` | **O(1)** | Maintained counter |

### LinkedList — Internal Architecture

`LinkedList` is a **doubly-linked list** — each element points to the previous and next:

```
LinkedList<String>

  head                                                    tail
   │                                                       │
   ▼                                                       ▼
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  "Alice"  │◄──►│  "Bob"   │◄──►│  "Carol" │◄──►│  "Dave"  │
│ prev=null │    │          │    │          │    │ next=null│
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

| Operation | Time Complexity | Why |
|-----------|----------------|-----|
| `get(index)` | **O(n)** | Must traverse from head/tail |
| `addFirst/addLast` | **O(1)** | Pointer manipulation |
| `removeFirst/removeLast` | **O(1)** | Pointer manipulation |
| `add(index, element)` | **O(n)** | Traverse + O(1) insert |
| `contains` | **O(n)** | Linear scan |

### ArrayList vs LinkedList: The Verdict

| Scenario | Winner |
|----------|--------|
| Random access by index | **ArrayList** (O(1) vs O(n)) |
| Add/remove at end | **ArrayList** (cache-friendly + amortized O(1)) |
| Add/remove at beginning | **LinkedList** (O(1) vs O(n)) |
| Memory efficiency | **ArrayList** (no node overhead) |
| Iterator-based removal | **LinkedList** (no shifting) |
| **95% of real-world use** | **ArrayList** |

> **🏭 PRODUCTION NOTE**
> **Use `ArrayList` by default.** LinkedList has higher memory overhead (each node stores two extra pointers) and poor cache locality (nodes scattered across heap). LinkedList "wins" on paper for insertion/deletion, but CPU cache effects make ArrayList faster for virtually all practical sizes. The Java Collections team itself says: *"LinkedList is almost never the right choice."*

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.4 — Set: Unique Elements

### HashSet — Internal Architecture

`HashSet` is backed by a **HashMap** (keys = elements, values = a dummy constant).

```
HashSet<String> {"Alice", "Bob", "Carol"}

Internally: HashMap<String, Object>

Bucket Array (length=16, default):
┌──────┬──────┬──────┬──────┬──────┬──────┬───────┐
│  0   │  1   │  2   │  3   │  4   │  5   │ ...15 │
└──┬───┴──────┴──┬───┴──────┴──────┴──┬───┴───────┘
   │             │                    │
   ▼             ▼                    ▼
"Alice"       "Carol"             "Bob"

hashCode("Alice") % 16 = 0
hashCode("Carol") % 16 = 2
hashCode("Bob")   % 16 = 5
```

| Operation | Time Complexity | Why |
|-----------|----------------|-----|
| `add(element)` | **O(1)** average | Hash + bucket placement |
| `remove(element)` | **O(1)** average | Hash + bucket lookup |
| `contains(element)` | **O(1)** average | Hash + bucket lookup |
| Iteration order | **Unpredictable** | Based on hash values |

### LinkedHashSet

Same as `HashSet` but maintains **insertion order** via a doubly-linked list through entries.

### TreeSet

Backed by a **Red-Black Tree** (self-balancing BST). Elements stored in **sorted order**.

| Operation | Time Complexity |
|-----------|----------------|
| `add/remove/contains` | **O(log n)** |
| Iteration order | **Sorted** (natural or Comparator) |

```java
TreeSet<String> names = new TreeSet<>();
names.add("Charlie");
names.add("Alice");
names.add("Bob");
System.out.println(names);  // [Alice, Bob, Charlie] — sorted!
```

### Choosing the Right Set

| Need | Use |
|------|-----|
| Fast lookup, no order needed | `HashSet` |
| Fast lookup, preserve insertion order | `LinkedHashSet` |
| Sorted elements | `TreeSet` |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.5 — Map: Key-Value Pairs

### HashMap — Internal Architecture (CRITICAL for interviews)

`HashMap` is the most important data structure in Java backend engineering.

```
HashMap<String, User> — Internal Structure

Step 1: Compute hash
   key.hashCode() → int
   hash = hashCode ^ (hashCode >>> 16)  // spread bits

Step 2: Find bucket
   bucketIndex = hash & (capacity - 1)   // fast modulo

Step 3: Handle collisions
   If bucket empty → insert new Node
   If bucket occupied → chain (linked list) or tree (if ≥8 nodes)
```

```
HashMap Internal (capacity=16, load factor=0.75)

Bucket Array:
Index: [0]  [1]  [2]  [3]  [4]  [5]  [6]  ...  [15]
        │         │                   │
        ▼         ▼                   ▼
      Node      Node               Node
    ┌──────┐  ┌──────┐           ┌──────┐
    │K:"a" │  │K:"c" │           │K:"b" │
    │V:User│  │V:User│           │V:User│
    │next──┼─►│      │           │next──┼──► Node (collision!)
    └──────┘  └──────┘           └──────┘    ┌──────┐
                                             │K:"x" │
                                             │V:User│
                                             └──────┘

When chain length ≥ 8: linked list → Red-Black Tree (O(n)→O(log n))
When chain length ≤ 6: Red-Black Tree → linked list (back)
```

**Full Execution Flow — `map.put(key, value)`:**

```
map.put("alice", user)
        │
        ▼
  1. hash = "alice".hashCode() ^ ("alice".hashCode() >>> 16)
        │
        ▼
  2. bucketIndex = hash & (capacity - 1)
        │
        ▼
  3. Is bucket empty?
     ├── YES → Create new Node, place in bucket
     └── NO  → Traverse chain
               ├── Key exists (equals())? → Replace value
               └── Key new? → Append to chain
                              └── Chain length ≥ 8? → Treeify
        │
        ▼
  4. size++ > capacity * loadFactor?
     └── YES → resize() — double capacity, rehash ALL entries
```

**Resizing:**
```
Resize triggers when: size > capacity × loadFactor
Default: capacity=16, loadFactor=0.75 → resize at 12 entries

Resize process:
1. Create new array (2× old capacity)
2. Rehash every entry (new bucketIndex)
3. Cost: O(n) — expensive!
```

> **⚠️ WARNING**
> If your key object has a bad `hashCode()` (e.g., always returns the same value), ALL entries go into ONE bucket — turning HashMap into a linked list with **O(n)** operations. Always implement `hashCode()` properly.

| Operation | Average | Worst Case |
|-----------|---------|------------|
| `put(key, value)` | **O(1)** | O(n) — all keys collide |
| `get(key)` | **O(1)** | O(log n) — treeified bucket |
| `remove(key)` | **O(1)** | O(log n) |
| `containsKey(key)` | **O(1)** | O(log n) |
| `containsValue(val)` | **O(n)** | O(n) — must scan all |

### TreeMap

Red-Black Tree. Keys sorted. O(log n) for all operations.

```java
TreeMap<String, Integer> scores = new TreeMap<>();
scores.put("Charlie", 85);
scores.put("Alice", 92);
scores.put("Bob", 88);
// Iteration: Alice=92, Bob=88, Charlie=85 (sorted by key)
```

### LinkedHashMap

HashMap + doubly-linked list. Preserves **insertion order** (or **access order** for LRU caches).

```java
// LRU Cache using LinkedHashMap
Map<String, Object> lruCache = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Object> eldest) {
        return size() > MAX_CACHE_SIZE;
    }
};
```

### ConcurrentHashMap

Thread-safe HashMap. Uses **lock striping** — divides the map into segments, each independently lockable.

```
┌──────────────────────────────────────┐
│        ConcurrentHashMap             │
│                                      │
│  Segment 0    Segment 1    Segment N │
│  ┌────────┐  ┌────────┐  ┌────────┐ │
│  │ Lock 0 │  │ Lock 1 │  │ Lock N │ │
│  │Bucket[]│  │Bucket[]│  │Bucket[]│ │
│  └────────┘  └────────┘  └────────┘ │
│                                      │
│  Thread A writes to Segment 0       │
│  Thread B writes to Segment 1       │
│  → No contention! Both proceed.     │
└──────────────────────────────────────┘
```

> **🏭 PRODUCTION NOTE**
> **Never use `Hashtable` or `Collections.synchronizedMap()`** in production. Use `ConcurrentHashMap` for thread-safe maps — it has far better concurrency (lock striping vs global lock).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.6 — Queue and Deque

| Interface | Behavior | Key Implementations |
|-----------|----------|-------------------|
| `Queue<E>` | FIFO (First-In-First-Out) | `LinkedList`, `ArrayDeque`, `PriorityQueue` |
| `Deque<E>` | Double-ended queue | `ArrayDeque`, `LinkedList` |
| `BlockingQueue<E>` | Thread-safe, blocks on empty/full | `LinkedBlockingQueue`, `ArrayBlockingQueue` |

```java
// PriorityQueue — elements ordered by natural order or Comparator
PriorityQueue<Task> taskQueue = new PriorityQueue<>(
    Comparator.comparing(Task::getPriority)
);
taskQueue.offer(new Task("Deploy", 3));
taskQueue.offer(new Task("Hotfix", 1));  // Highest priority
taskQueue.offer(new Task("Meeting", 5));

taskQueue.poll();  // Returns "Hotfix" (priority 1 = highest)
```

> **🏭 PRODUCTION NOTE**
> Use `ArrayDeque` instead of `Stack` for stack operations and instead of `LinkedList` for queue operations. `ArrayDeque` is faster due to array-backed contiguous memory.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.7 — The Complete Cheat Sheet

| Need | Use | Time (avg) |
|------|-----|-----------|
| Indexed access, iteration | `ArrayList` | O(1) get |
| Unique elements, fast lookup | `HashSet` | O(1) |
| Unique + insertion order | `LinkedHashSet` | O(1) |
| Unique + sorted | `TreeSet` | O(log n) |
| Key-value, fast lookup | `HashMap` | O(1) |
| Key-value + insertion order | `LinkedHashMap` | O(1) |
| Key-value + sorted keys | `TreeMap` | O(log n) |
| Key-value + thread-safe | `ConcurrentHashMap` | O(1) |
| FIFO queue | `ArrayDeque` | O(1) |
| Priority queue | `PriorityQueue` | O(log n) |
| Thread-safe queue | `LinkedBlockingQueue` | O(1) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.8 — Immutable Collections

```java
// Java 9+ factory methods — preferred
List<String> names = List.of("Alice", "Bob", "Carol");
Set<Integer> ids = Set.of(1, 2, 3);
Map<String, Integer> scores = Map.of("Alice", 95, "Bob", 87);

// These are IMMUTABLE — .add() throws UnsupportedOperationException
names.add("Dave");  // UnsupportedOperationException!
```

> **🏭 PRODUCTION NOTE**
> Return immutable collections from API methods. This prevents callers from modifying internal state and eliminates an entire category of concurrency bugs.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.9 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Using `LinkedList` by default | Slower than `ArrayList` for most operations | Default to `ArrayList` |
| Not overriding `equals()`/`hashCode()` for Set/Map keys | Objects won't be found | Always override both for key types |
| Modifying collection during iteration | `ConcurrentModificationException` | Use `Iterator.remove()` or `removeIf()` |
| Using `HashMap` in multi-threaded code | Race conditions, infinite loops | Use `ConcurrentHashMap` |
| Pre-sizing with wrong initial capacity | Unnecessary resizing | Pre-size when you know the count |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.10 — Interview Questions

1. What is the internal architecture of `HashMap`? Walk through `put()` and `get()`.
2. What happens when two keys have the same `hashCode()` in a HashMap?
3. What is treeification? When does it happen?
4. Why is the default load factor 0.75?
5. What is the difference between `HashMap` and `ConcurrentHashMap`?
6. How does `HashSet` work internally?
7. `ArrayList` vs `LinkedList` — when would you use each?
8. What is `ConcurrentModificationException`? How do you avoid it?
9. How does `TreeMap` maintain sorted order?
10. What is the difference between `Comparable` and `Comparator`?
11. How would you implement an LRU cache in Java?
12. What is the `equals()` and `hashCode()` contract in the context of `HashMap`?
13. What happens during HashMap resizing?
14. Why should you use `ArrayDeque` instead of `Stack`?
15. What are immutable collections? How do you create them?
16. What is the difference between `HashMap` and `Hashtable`?
17. Explain fail-fast vs fail-safe iterators.
18. How does `PriorityQueue` work internally?
19. What is the time complexity of `containsValue()` in HashMap?
20. How would you choose between `HashSet`, `LinkedHashSet`, and `TreeSet`?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

The Collections Framework provides List (ordered, indexed), Set (unique elements), Map (key-value pairs), and Queue (FIFO/priority) abstractions with multiple implementations. HashMap uses hash-based bucketing with O(1) average operations and treeifies long chains. ArrayList is the default List. ConcurrentHashMap is the thread-safe Map. Always program to interfaces, override equals/hashCode for keys, and prefer immutable collections in API boundaries.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. The hierarchy: Iterable → Collection → List/Set/Queue; Map is separate
2. ArrayList: backed by resizable array, O(1) random access, O(1) amortized add
3. LinkedList: doubly-linked nodes, O(1) add/remove at ends, O(n) random access
4. ArrayList wins for 95%+ of real-world use cases
5. HashSet is backed by HashMap internally
6. HashMap: hash → bucket → chain (linked list or tree)
7. HashMap resizes at capacity × loadFactor (default 0.75)
8. Treeification: chain length ≥ 8 → Red-Black Tree
9. De-treeification: chain length ≤ 6 → back to linked list
10. TreeMap/TreeSet use Red-Black Tree — O(log n), sorted
11. LinkedHashMap/LinkedHashSet preserve insertion order
12. ConcurrentHashMap uses lock striping for thread safety
13. Never modify a collection during iteration — use Iterator.remove()
14. Use `List.of()`, `Set.of()`, `Map.of()` for immutable collections
15. ArrayDeque > Stack and LinkedList for stack/queue operations
16. PriorityQueue: binary heap, O(log n) offer/poll, not thread-safe
17. BlockingQueue: thread-safe, blocks on empty/full — used in producer-consumer
18. Fail-fast iterators throw ConcurrentModificationException
19. Always override equals() AND hashCode() for Map keys and Set elements
20. Pre-size collections when count is known: `new ArrayList<>(expectedSize)`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What backs a HashSet? | A HashMap (elements are keys, values are a dummy constant) |
| HashMap default capacity? | 16 |
| HashMap default load factor? | 0.75 |
| When does treeification happen? | Chain length ≥ 8 in a bucket |
| ArrayList vs LinkedList? | ArrayList for almost everything; LinkedList only for frequent head/tail ops |
| Thread-safe Map? | ConcurrentHashMap (NOT Hashtable or synchronizedMap) |
| How to create immutable List? | `List.of("a", "b", "c")` (Java 9+) |
| What is fail-fast iteration? | Iterator throws ConcurrentModificationException if collection modified during iteration |
| PriorityQueue ordering? | Natural order (Comparable) or custom Comparator — NOT FIFO |
| What is lock striping? | ConcurrentHashMap locks individual segments, not the whole map |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer selects collections based on **access patterns**:

- *"We're doing mostly lookups by ID — HashMap with O(1) get."*
- *"We need to return results in insertion order — LinkedHashMap."*
- *"This runs on multiple threads — ConcurrentHashMap, no debate."*
- *"We know there will be ~10,000 entries — pre-size the ArrayList to avoid resizing."*

They think about **memory layout**, **cache effects**, and **concurrency characteristics** — not just Big-O on paper.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
