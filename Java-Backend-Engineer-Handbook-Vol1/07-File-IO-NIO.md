# Chapter 7: File I/O and NIO

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master byte/character streams, buffered I/O, NIO channels and buffers, Path API, and production file handling |
| **Estimated Reading Time** | 90 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapters 1–3, 6 (Exceptions — try-with-resources) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.1 — Core Idea

Java provides two I/O systems: the classic **stream-based I/O** (`java.io`) and the modern **NIO** (`java.nio`). Backend engineers use I/O for reading configuration files, writing logs, processing data exports, handling file uploads, and managing temporary files.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.2 — Why Two I/O APIs Exist

### Classic I/O (java.io) — Java 1.0

**Stream-based, blocking, sequential.** Simple but limited:
- One byte (or character) at a time
- Blocking — thread waits until data is available
- No random access without `RandomAccessFile`

### NIO (java.nio) — Java 1.4 / NIO.2 in Java 7

**Buffer-based, channel-oriented, non-blocking capable:**
- Read/write chunks of data via Buffers
- Channels represent connections to files/sockets
- Non-blocking mode for network I/O
- `Path` API replaces `File` class

```
┌─────────────────────────────────────────────────┐
│          CLASSIC I/O vs NIO                     │
├────────────────────┬────────────────────────────┤
│   java.io          │   java.nio                 │
├────────────────────┼────────────────────────────┤
│ Stream-oriented    │ Buffer-oriented             │
│ Blocking           │ Non-blocking capable        │
│ One direction      │ Bidirectional (Channels)    │
│ No selectors       │ Selectors (multiplexing)    │
│ File class         │ Path + Files class          │
│ Simpler API        │ More powerful, more complex │
└────────────────────┴────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.3 — Stream Hierarchy (Classic I/O)

```
                    BYTE STREAMS                CHARACTER STREAMS
                    (raw bytes)                 (text/Unicode)

                   InputStream                     Reader
                   /    |    \                     /    |    \
        FileInput  ByteArray  Buffered     FileReader  String  Buffered
        Stream     InputStream InputStream             Reader  Reader
                                  |                              |
                          wraps another             wraps another Reader
                          InputStream               for buffering

                   OutputStream                    Writer
                   /    |    \                     /    |    \
        FileOutput ByteArray  Buffered     FileWriter  String  Buffered
        Stream     OutputStream OutputStream           Writer  Writer
                          |                              |
                   wraps another              wraps another Writer
                   OutputStream               for buffering
```

### The Decorator Pattern in I/O

Java I/O uses the **Decorator Pattern** — you wrap streams around streams to add functionality:

```java
// Each layer adds capability:
InputStream raw = new FileInputStream("data.bin");           // Raw bytes
InputStream buffered = new BufferedInputStream(raw);          // + Buffering
DataInputStream data = new DataInputStream(buffered);         // + Read primitives
// data.readInt(), data.readDouble(), etc.
```

```
┌──────────────────────────────────────────┐
│          DECORATOR WRAPPING              │
├──────────────────────────────────────────┤
│                                          │
│  DataInputStream                         │
│    └── BufferedInputStream               │
│          └── FileInputStream             │
│                └── actual file on disk   │
│                                          │
│  Read call flows: outer → inner → disk   │
│  Data flows back: disk → inner → outer   │
└──────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.4 — Reading and Writing Files (Production Patterns)

### Reading Text Files

```java
// BEST PRACTICE: Files.readString (Java 11+) — small files
String content = Files.readString(Path.of("config.json"));

// BEST PRACTICE: Files.readAllLines — small files, line by line
List<String> lines = Files.readAllLines(Path.of("data.csv"));

// BEST PRACTICE: BufferedReader — large files, streaming
try (BufferedReader reader = Files.newBufferedReader(Path.of("large.log"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        processLine(line);
    }
}

// BEST PRACTICE: Files.lines — large files, Stream API
try (Stream<String> lines = Files.lines(Path.of("large.log"))) {
    lines.filter(line -> line.contains("ERROR"))
         .forEach(this::handleError);
}
```

### Writing Text Files

```java
// Small content
Files.writeString(Path.of("output.txt"), content);

// Multiple lines
Files.write(Path.of("output.txt"), lines);

// Large output — buffered writer
try (BufferedWriter writer = Files.newBufferedWriter(Path.of("report.csv"))) {
    writer.write("id,name,email");
    writer.newLine();
    for (User user : users) {
        writer.write(user.toCsvLine());
        writer.newLine();
    }
}
```

### Reading Binary Files

```java
// Small binary file
byte[] data = Files.readAllBytes(Path.of("image.png"));

// Large binary file — streaming
try (InputStream in = Files.newInputStream(Path.of("archive.zip"));
     OutputStream out = Files.newOutputStream(Path.of("copy.zip"))) {
    in.transferTo(out);  // Java 9+ — efficient copy
}
```

> **⚠️ WARNING**
> **Never use `Files.readAllBytes()` or `Files.readAllLines()` on large files.** A 2GB log file will try to allocate 2GB of heap → `OutOfMemoryError`. Use streaming (BufferedReader, Files.lines) for files larger than a few MB.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.5 — The Path API (NIO.2, Java 7+)

`Path` replaced the old `File` class. It represents a file system path and is **immutable**.

```java
Path path = Path.of("src", "main", "resources", "config.yaml");
// Equivalent: Paths.get("src", "main", "resources", "config.yaml")

path.getFileName()     // config.yaml
path.getParent()       // src/main/resources
path.toAbsolutePath()  // /home/user/project/src/main/resources/config.yaml
path.resolve("other")  // src/main/resources/config.yaml/other
path.getNameCount()    // 4
```

### The `Files` Utility Class

| Operation | Method |
|-----------|--------|
| Check existence | `Files.exists(path)` |
| Create directory | `Files.createDirectories(path)` |
| Copy file | `Files.copy(src, dest, REPLACE_EXISTING)` |
| Move file | `Files.move(src, dest, ATOMIC_MOVE)` |
| Delete file | `Files.deleteIfExists(path)` |
| File size | `Files.size(path)` |
| List directory | `Files.list(dir)` returns `Stream<Path>` |
| Walk tree | `Files.walk(dir)` recursively returns `Stream<Path>` |
| Read attributes | `Files.getLastModifiedTime(path)` |

```java
// Production example: clean up temp files older than 24 hours
try (Stream<Path> paths = Files.walk(tempDir)) {
    Instant cutoff = Instant.now().minus(Duration.ofHours(24));
    paths.filter(Files::isRegularFile)
         .filter(p -> {
             try {
                 return Files.getLastModifiedTime(p).toInstant().isBefore(cutoff);
             } catch (IOException e) { return false; }
         })
         .forEach(p -> {
             try { Files.deleteIfExists(p); }
             catch (IOException e) { log.warn("Failed to delete: {}", p, e); }
         });
}
```

> **🏭 PRODUCTION NOTE**
> Always use `Files.createDirectories()` (creates parent dirs too) instead of `Files.createDirectory()` (fails if parent doesn't exist). Always use `ATOMIC_MOVE` for file moves when possible — prevents half-written files on crash.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.6 — NIO Channels and Buffers

### Architecture

```
┌──────────────────────────────────────────┐
│        NIO ARCHITECTURE                  │
├──────────────────────────────────────────┤
│                                          │
│  Your Code                               │
│     │                                    │
│     ▼                                    │
│  Buffer  ◄──►  Channel  ◄──►  File/Socket│
│                                          │
│  Buffer: container for data              │
│  Channel: bidirectional connection       │
│                                          │
│  Read:  Channel → Buffer → Your Code     │
│  Write: Your Code → Buffer → Channel     │
└──────────────────────────────────────────┘
```

### ByteBuffer — The Core Buffer

```java
// Allocate a buffer
ByteBuffer buffer = ByteBuffer.allocate(1024);  // 1KB buffer

// Buffer state: position, limit, capacity
// After allocation:
// position=0, limit=1024, capacity=1024
// [________________________]
//  ^pos                    ^limit/cap

// Write data into buffer
buffer.put((byte) 65);  // 'A'
buffer.putInt(42);
// position=5, limit=1024
// [A|42|_________________]
//       ^pos              ^limit

// FLIP: switch from write mode to read mode
buffer.flip();
// position=0, limit=5
// [A|42|_________________]
//  ^pos  ^limit

// Read data from buffer
byte b = buffer.get();    // 65 ('A')
int n = buffer.getInt();  // 42

// CLEAR: reset for reuse
buffer.clear();
// position=0, limit=1024 — ready for writing again
```

```
┌─────────────────────────────────────────┐
│         BUFFER LIFECYCLE                │
├─────────────────────────────────────────┤
│                                         │
│  allocate → write → flip → read → clear │
│                     ▲                   │
│                     │                   │
│              CRITICAL STEP!             │
│         Forgetting flip() is the        │
│         #1 NIO bug                      │
└─────────────────────────────────────────┘
```

### FileChannel Example

```java
// Copy file using NIO Channel — efficient for large files
try (FileChannel src = FileChannel.open(Path.of("input.dat"), READ);
     FileChannel dst = FileChannel.open(Path.of("output.dat"), 
                                         WRITE, CREATE, TRUNCATE_EXISTING)) {
    src.transferTo(0, src.size(), dst);  // OS-level zero-copy when possible
}
```

> **💡 CORE INSIGHT**
> `FileChannel.transferTo()` can use **OS-level zero-copy** (`sendfile` on Linux) — data moves directly between file descriptors in kernel space, never copying into user-space Java memory. This is significantly faster for large file copies.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.7 — Serialization

### Java Serialization (Legacy — Avoid)

```java
// Serializable marker interface
public class User implements Serializable {
    private static final long serialVersionUID = 1L;  // Version control
    private String name;
    private transient String password;  // transient = not serialized
}
```

> **⚠️ WARNING**
> **Avoid Java's built-in serialization** (`Serializable`, `ObjectInputStream/OutputStream`). It has security vulnerabilities (deserialization attacks), performance issues, and versioning nightmares. Use **JSON** (Jackson/Gson) or **Protocol Buffers** for data exchange. Joshua Bloch (Effective Java) calls it "a bug that keeps on giving."

### Modern Serialization: JSON with Jackson

```java
ObjectMapper mapper = new ObjectMapper();

// Object → JSON
String json = mapper.writeValueAsString(user);

// JSON → Object
User user = mapper.readValue(json, User.class);

// JSON to/from File
mapper.writeValue(new File("users.json"), users);
List<User> users = mapper.readValue(
    new File("users.json"), new TypeReference<List<User>>() {}
);
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.8 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Not closing streams | Resource leaks → file handle exhaustion | Always use try-with-resources |
| Reading entire large file into memory | OutOfMemoryError | Use streaming (BufferedReader, Files.lines) |
| Forgetting `buffer.flip()` | Read returns nothing — most confusing NIO bug | Always flip between write and read modes |
| Using `File` instead of `Path` | `File` is legacy, fewer features, platform issues | Use `Path` + `Files` (NIO.2) |
| Hardcoding file separators (`\`) | Breaks on Linux/Mac | Use `Path.of()` or `File.separator` |
| Using Java serialization | Security vulnerabilities, versioning issues | Use JSON (Jackson) or Protocol Buffers |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 7.9 — Interview Questions

1. What is the difference between byte streams and character streams?
2. Explain the Decorator Pattern in Java I/O with an example.
3. What is buffering? Why does `BufferedReader` improve performance?
4. What is the difference between `java.io` and `java.nio`?
5. Explain ByteBuffer: position, limit, capacity. What does `flip()` do?
6. What is a Channel in NIO? How is it different from a Stream?
7. What is zero-copy? How does `FileChannel.transferTo()` use it?
8. How do you read a large file efficiently in Java?
9. What is the `Path` class? How is it different from `File`?
10. What are the most useful methods in the `Files` utility class?
11. What is serialization? Why should you avoid Java's built-in serialization?
12. What does `transient` do?
13. What is `serialVersionUID`? Why is it important?
14. How would you copy a file in Java? What's the most efficient way?
15. What is try-with-resources and how does it relate to I/O?
16. What is the difference between `Files.readAllLines()` and `Files.lines()`?
17. How do you write to a file atomically?
18. What is memory-mapped I/O? When would you use it?
19. How do you handle character encoding when reading/writing files?
20. What is the difference between `Files.walk()` and `Files.list()`?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Java has two I/O systems: classic stream-based I/O (`java.io`) using the Decorator Pattern, and modern NIO (`java.nio`) using Buffers and Channels. For everyday file operations, use the `Path` + `Files` API (NIO.2). For large files, use streaming reads (`BufferedReader`, `Files.lines()`). For efficient copies, use `FileChannel.transferTo()`. Always close resources with try-with-resources. Avoid Java serialization; use JSON (Jackson) instead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Revision Bullets

1. Two I/O systems: java.io (streams, blocking) and java.nio (buffers, channels)
2. Byte streams: InputStream/OutputStream — for binary data
3. Character streams: Reader/Writer — for text (handles encoding)
4. Decorator Pattern: wrap streams to add functionality (buffering, data types)
5. BufferedReader/Writer: reduces system calls by buffering in memory
6. NIO Buffer lifecycle: allocate → write → flip → read → clear
7. Forgetting flip() is the #1 NIO bug
8. FileChannel.transferTo() can use OS-level zero-copy
9. Path replaces File — immutable, more features, cross-platform
10. Files utility: read, write, copy, move, delete, walk, list
11. Files.readString()/writeString() for small files (Java 11+)
12. Files.lines() returns a Stream — lazy, memory-efficient for large files
13. Always use try-with-resources for I/O resources
14. ATOMIC_MOVE prevents half-written files on crash
15. Java serialization is dangerous — use JSON/Protobuf
16. transient fields are excluded from serialization
17. serialVersionUID controls version compatibility
18. Charset should be explicit: StandardCharsets.UTF_8
19. Files.createDirectories() creates parent dirs; createDirectory() does not
20. Memory-mapped files (MappedByteBuffer) give direct access to file contents

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Flashcards

| Front | Back |
|-------|------|
| What does flip() do on a ByteBuffer? | Sets limit=position, position=0 — switches from write to read mode |
| java.io vs java.nio? | io = stream-based, blocking; nio = buffer-based, channel-oriented |
| What is zero-copy? | OS transfers data between file descriptors without copying to user space |
| Path vs File? | Path is NIO.2 (modern, immutable); File is legacy |
| How to read a large file? | BufferedReader or Files.lines() — stream, don't load all |
| What is transient? | Marks a field to be excluded from serialization |
| Why avoid Java serialization? | Security vulnerabilities, versioning issues, performance |
| What is the Decorator Pattern in I/O? | Wrapping streams around streams to add functionality |
| Files.walk() vs Files.list()? | walk() is recursive; list() is single directory level |
| Best way to copy a file? | Files.copy() or FileChannel.transferTo() for large files |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Engineer Mindset

A senior engineer thinks about I/O in terms of **performance and reliability**:

- *"This export generates a 500MB CSV. I'll stream it with BufferedWriter — no way I'm loading that into memory."*
- *"File writes need to be atomic — I'll write to a temp file, then atomic-move. If the server crashes mid-write, we won't corrupt the original."*
- *"We're copying large files between directories — FileChannel.transferTo() with zero-copy will avoid unnecessary memory copies."*

They think about **failure modes**: what happens if disk is full, permissions denied, file locked, or the server crashes mid-operation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
