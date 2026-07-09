# Chapter 3: Designing REST APIs and JSON Mapping

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master REST principles, HTTP methods, status codes, `@RestController`, and Jackson JSON serialization |
| **Estimated Reading Time** | 60 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Chapter 2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.1 — Core Idea

REST (Representational State Transfer) is an architectural style for designing APIs. It treats the server as a collection of **Resources** (users, orders, products) that are manipulated using standard **HTTP Methods**.

Spring MVC provides a rich set of annotations (`@RestController`, `@GetMapping`, `@RequestBody`) that cleanly map HTTP requests to Java methods, and relies on the Jackson library to automatically translate Java objects to JSON and back.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.2 — REST Principles and HTTP Methods

In REST, the URL identifies the *Resource*, and the HTTP Method identifies the *Action*.

| HTTP Method | Action | Example URL | Expected Status Code |
|-------------|--------|-------------|----------------------|
| **GET** | Read data | `GET /users/123` | 200 OK |
| **POST** | Create new resource | `POST /users` | 201 Created |
| **PUT** | Update/Replace entire resource | `PUT /users/123` | 200 OK (or 204 No Content) |
| **PATCH** | Update partial resource | `PATCH /users/123` | 200 OK |
| **DELETE** | Delete resource | `DELETE /users/123` | 204 No Content |

> **⚠️ WARNING: Idempotency**
> `GET`, `PUT`, and `DELETE` must be **idempotent**. This means making the exact same request 10 times has the same effect as making it once. `DELETE /users/1` deletes the user. Calling it 9 more times shouldn't delete other users or crash the server. `POST` is **NOT idempotent** (calling `POST /orders` 10 times creates 10 orders).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.3 — The `@RestController`

In Spring, an API endpoint is created by annotating a class with `@RestController`.

```java
@RestController
@RequestMapping("/api/v1/users") // Base path for all methods in this class
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // 1. GET (Read)
    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUser(@PathVariable Long id) {
        UserDTO user = userService.findById(id);
        return ResponseEntity.ok(user); // Returns HTTP 200
    }

    // 2. POST (Create)
    @PostMapping
    public ResponseEntity<UserDTO> createUser(@RequestBody CreateUserRequest request) {
        UserDTO savedUser = userService.createUser(request);
        
        // Best Practice: Return 201 Created with a Location header
        URI location = URI.create("/api/v1/users/" + savedUser.getId());
        return ResponseEntity.created(location).body(savedUser); 
    }

    // 3. PUT (Update)
    @PutMapping("/{id}")
    public ResponseEntity<UserDTO> updateUser(@PathVariable Long id, 
                                              @RequestBody UpdateUserRequest request) {
        UserDTO updatedUser = userService.updateUser(id, request);
        return ResponseEntity.ok(updatedUser);
    }

    // 4. DELETE
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build(); // Returns HTTP 204
    }
}
```

### Key Annotations

- **`@RestController`**: A combination of `@Controller` + `@ResponseBody`. It tells Spring: "Do not try to render an HTML view. Convert whatever this method returns directly into the HTTP response body (JSON)."
- **`@PathVariable`**: Extracts data from the URL path (`/users/{id}`).
- **`@RequestParam`**: Extracts data from the query string (`/users?status=ACTIVE`).
- **`@RequestBody`**: Instructs the `HttpMessageConverter` (Jackson) to parse the incoming JSON payload into the specified Java object.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.4 — Jackson and JSON Serialization

How does a Java object become JSON? Spring Boot includes the **Jackson Databind** library by default.

When your method returns `ResponseEntity.ok(userDto)`, Spring hands the `userDto` to Jackson's `ObjectMapper`.

```java
public class UserDTO {
    private Long id;
    private String firstName;
    
    // Jackson uses Getters to generate JSON!
    public Long getId() { return id; }
    public String getFirstName() { return firstName; }
}
```

Turns into:
```json
{
  "id": 1,
  "firstName": "Alice"
}
```

### Jackson Annotations

You can control the JSON generation using annotations on your Java class.

| Annotation | Purpose | Example Use Case |
|------------|---------|------------------|
| `@JsonProperty("name")` | Renames the key in the JSON output | `private String firstName;` becomes `{"name": "Alice"}` |
| `@JsonIgnore` | Prevents a field from being serialized into JSON | Passwords, internal IDs, or circular references |
| `@JsonFormat` | Formats dates/times | `@JsonFormat(pattern="yyyy-MM-dd")` |
| `@JsonInclude` | Excludes null values to save bandwidth | `@JsonInclude(Include.NON_NULL)` on the class |

### Preventing Infinite Recursion

If you return Managed Entities directly from your Controller (which you shouldn't), you will likely hit an infinite recursion error.

```java
public class User {
    private List<Order> orders; // User links to Orders
}

public class Order {
    private User user; // Order links back to User
}
```

If you serialize `User`, Jackson serializes its `orders`. Each `Order` serializes its `user`. That `User` serializes its `orders`... until a `StackOverflowError` crashes the server.

**The Fix:**
1. Use `@JsonIgnore` on the `user` field in `Order`.
2. **Best Practice:** Never serialize entities. Map your entities to DTOs (Data Transfer Objects) that do not contain circular references, and return the DTOs instead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.5 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Returning Managed Entities | Leaks database schema, risks infinite recursion, lazy-loading crashes | Map Entities to specific DTOs (Data Transfer Objects) |
| Using GET to modify data | `GET` is cached by browsers and CDNs. Modifying data via GET is a massive security/consistency risk. | Use POST, PUT, or DELETE for state changes |
| Returning 200 OK for everything | Defeats the purpose of HTTP. Clients rely on status codes for error handling. | Return 201 for creation, 204 for deletion, 404 for not found, 400 for bad input |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.6 — Interview Questions

1. Explain the principles of REST.
2. What are the standard HTTP methods and their corresponding CRUD operations?
3. What does it mean for an HTTP method to be "idempotent"? Which methods are idempotent?
4. What is the difference between `@Controller` and `@RestController`?
5. How does Spring convert a Java object into a JSON response? (Jackson `ObjectMapper`).
6. What is the difference between `@PathVariable` and `@RequestParam`?
7. How do you prevent infinite recursion when serializing bidirectional relationships?
8. Why is it a best practice to use DTOs instead of returning JPA Entities from REST endpoints?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Designing REST APIs involves mapping HTTP verbs (GET, POST, PUT, DELETE) and standardized status codes (200, 201, 204, 404) to controller methods. Spring's `@RestController` enables this seamlessly, automatically triggering the Jackson library to serialize and deserialize JSON payloads into strongly-typed Java objects. To build professional, resilient APIs, engineers must ensure idempotency, utilize proper status codes, and separate database schemas from API contracts by mapping Entities to Data Transfer Objects (DTOs).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
