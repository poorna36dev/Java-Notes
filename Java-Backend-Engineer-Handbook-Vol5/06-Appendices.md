# Appendix A: Complete Spring Web Cheat Sheet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Core Annotations

```java
@SpringBootApplication   // Main entry point
@RestController          // Combines @Controller + @ResponseBody
@RequestMapping("/api")  // Base URL for controller
@GetMapping("/users")    // Map HTTP GET
@PostMapping("/users")   // Map HTTP POST
@PutMapping("/users")    // Map HTTP PUT (replace)
@PatchMapping("/users")  // Map HTTP PATCH (partial update)
@DeleteMapping("/users") // Map HTTP DELETE
```

## Request Parameter Extraction

```java
@GetMapping("/users/{id}")
public User getUser(@PathVariable("id") Long id) { ... }

// GET /search?query=java&page=2
@GetMapping("/search")
public List<Result> search(
        @RequestParam("query") String query,
        @RequestParam(value = "page", defaultValue = "1") int page) { ... }

@PostMapping("/users")
public User createUser(@Valid @RequestBody UserDTO userDto) { ... }
```

## Response Entities

```java
// 200 OK
return ResponseEntity.ok(user);

// 201 Created (with Location header)
URI location = URI.create("/api/users/" + user.getId());
return ResponseEntity.created(location).body(user);

// 204 No Content (typically for DELETE)
return ResponseEntity.noContent().build();

// 400 Bad Request
return ResponseEntity.badRequest().body("Invalid data");

// 404 Not Found
return ResponseEntity.notFound().build();
```

## Validation (`@Valid`)

```java
public class UserDTO {
    @NotBlank(message = "Name is required")
    private String name;

    @Email
    private String email;

    @Min(18)
    private int age;
}
```

## Global Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                             .body(new ErrorResponse("Not Found", ex.getMessage()));
    }
}
```

## Configuration Properties

```java
// application.yml
app:
  payment:
    api-url: https://stripe.com
    timeout: 5000

// Binding Class
@ConfigurationProperties(prefix = "app.payment")
@Component
public class PaymentProps {
    private String apiUrl;
    private int timeout;
    // Getters and Setters required!
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix B: 100 Flashcards

## Spring Boot Architecture (1–15)

| # | Front | Back |
|---|-------|------|
| 1 | Spring vs Spring Boot? | Spring is the core framework (IoC, AOP). Boot is an extension that adds auto-configuration and embedded servers. |
| 2 | What is a Starter dependency? | A curated set of dependencies (e.g., `spring-boot-starter-web`) guaranteed to work together without version conflicts. |
| 3 | What does `@EnableAutoConfiguration` do? | Guesses and registers beans based on libraries present on the classpath. |
| 4 | How does an Embedded Server work? | Instead of deploying a WAR to Tomcat, Tomcat is packaged inside the executable JAR and started by Spring. |
| 5 | Three annotations inside `@SpringBootApplication`? | `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan`. |
| 6 | Where does `@ComponentScan` look by default? | The package containing the annotated class and all its sub-packages. |
| 7 | How to override Auto-Configuration? | Explicitly define the competing `@Bean` in your own `@Configuration` class. |
| 8 | What is the `application.properties` file used for? | Centralized external configuration for the Spring Boot app. |
| 9 | Why is an Embedded Server better for Docker? | The entire app runs as a single `java -jar` process, perfectly fitting the container model. |
| 10 | What is the purpose of `SpringApplication.run()`? | Bootstraps the application, creates the ApplicationContext, and starts the embedded server. |

## Request Lifecycle & Controllers (11–25)

| # | Front | Back |
|---|-------|------|
| 11 | What is a Front Controller? | A design pattern where a single servlet handles all incoming requests (DispatcherServlet). |
| 12 | What does the `DispatcherServlet` do? | Receives HTTP requests, consults HandlerMapping, and routes to the correct Controller. |
| 13 | Role of the Filter Chain? | Intercepts raw `HttpServletRequest` before Spring MVC (used for CORS, Security). |
| 14 | What is a HandlerInterceptor? | Spring-specific interceptor that runs after DispatcherServlet, right before the Controller. |
| 15 | `@Controller` vs `@RestController`? | `@RestController` automatically applies `@ResponseBody` to all methods, returning data instead of HTML views. |
| 16 | `@PathVariable` vs `@RequestParam`? | `@PathVariable` extracts from URI path (`/users/{id}`). `@RequestParam` extracts from query string (`?id=1`). |
| 17 | What does `@RequestBody` do? | Tells Jackson to deserialize the incoming JSON HTTP body into a Java object. |
| 18 | What library does Spring use for JSON serialization? | Jackson (specifically `jackson-databind`). |
| 19 | How to rename a JSON key in Jackson? | `@JsonProperty("new_name")` |
| 20 | How to ignore a field in JSON output? | `@JsonIgnore` |
| 21 | Why map Entities to DTOs? | Prevents leaking DB schema, avoids infinite recursion, allows decoupling API from DB. |
| 22 | Cause of JSON Infinite Recursion? | Serializing bidirectional entity relationships without `@JsonIgnore`. |
| 23 | Expected status code for a successful POST? | 201 Created. |
| 24 | Expected status code for a successful DELETE? | 204 No Content. |
| 25 | Idempotent HTTP methods? | GET, PUT, DELETE, PATCH. (POST is NOT idempotent). |

## Validation & Exceptions (26–40)

| # | Front | Back |
|---|-------|------|
| 26 | What is Jakarta Bean Validation? | Standard API for object-level constraint validation (`@NotNull`, `@Size`). |
| 27 | How to trigger validation on a request body? | Add `@Valid` next to the `@RequestBody` parameter. |
| 28 | Exception thrown when `@Valid` fails? | `MethodArgumentNotValidException`. |
| 29 | What does `@ControllerAdvice` do? | Provides a global catch block for exceptions thrown by any controller. |
| 30 | Why use `@ExceptionHandler`? | Maps a specific Java exception class to a standardized HTTP response. |
| 31 | Why never return raw stack traces? | Security risk; leaks internal architecture to malicious users. |
| 32 | Best practice for REST error responses? | Standardized JSON payload containing timestamp, status code, error, and message. |
| 33 | How to extract validation field errors? | `ex.getBindingResult().getFieldErrors()` |
| 34 | HTTP status for Validation Failure? | 400 Bad Request. |
| 35 | HTTP status for Resource Not Found? | 404 Not Found. |
| 36 | HTTP status for Unhandled Bug (NPE)? | 500 Internal Server Error. |
| 37 | HTTP status for Authentication Failure? | 401 Unauthorized. |
| 38 | HTTP status for Authorization Failure (Forbidden)? | 403 Forbidden. |
| 39 | AOP concept used by `@ControllerAdvice`? | Interception / "Around" or "AfterThrowing" advice pattern. |
| 40 | How to define custom business exceptions? | Create a class extending `RuntimeException`. |

## Configuration & Profiles (41–50)

| # | Front | Back |
|---|-------|------|
| 41 | Twelve-Factor App config rule? | Strict separation of config from code. Code must be identical across environments. |
| 42 | What overrides `application.yml`? | OS Environment Variables. |
| 43 | What does `@Value` do? | Injects a single property string from the environment into a bean. |
| 44 | What does `@ConfigurationProperties` do? | Binds a hierarchical group of properties to a strongly-typed Java class. |
| 45 | What is required for `@ConfigurationProperties` to work? | Standard Getters and Setters on the binding class. |
| 46 | What is a Spring Profile? | A named logical grouping of configuration (e.g., `dev`, `prod`). |
| 47 | How to create profile-specific YAML? | `application-{profile}.yml` |
| 48 | How to activate a profile via command line? | `--spring.profiles.active=prod` |
| 49 | What does `@Profile("local")` do? | Instructs Spring to only instantiate the bean if the 'local' profile is active. |
| 50 | Where should production passwords live? | In Environment Variables (or Vault/Secrets Manager), NEVER in Git YAML files. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix C: 50 Self-Test Questions

1. Explain the historical context of why Spring Boot was created.
2. What are the three core pillars of Spring Boot?
3. How does Spring Boot Auto-Configuration know what beans to create?
4. What is the fundamental difference between deploying to a standalone Tomcat vs an embedded Tomcat?
5. Explain the three annotations contained within `@SpringBootApplication`.
6. Trace the lifecycle of an HTTP request from the moment bytes hit Tomcat until your `@RestController` executes.
7. What is the Front Controller design pattern? How does Spring implement it?
8. Contrast a Servlet Filter and a Spring HandlerInterceptor.
9. If an API request returns a CORS error, at what stage of the lifecycle was it blocked?
10. What are the five primary HTTP methods and their semantic meanings?
11. Define "Idempotency" in the context of REST.
12. Why is it inappropriate to use a GET request to delete a user?
13. What is the difference between `@Controller` and `@RestController`?
14. Write a controller method that maps a POST request, accepts a JSON body, and returns a 201 Created status.
15. How do you extract a variable from the URI path vs the query string?
16. How does the Jackson library convert a Java object to JSON? What methods does it rely on?
17. Explain the cause of the Infinite Recursion (`StackOverflowError`) during JSON serialization. How do you fix it?
18. Why is returning managed JPA Entities from a REST controller considered an anti-pattern?
19. How do you enforce minimum length validation on a string field in a DTO?
20. What annotation is required in the controller signature to trigger bean validation?
21. What happens when bean validation fails? What exception is thrown?
22. Explain the purpose and mechanism of `@ControllerAdvice`.
23. Why must production APIs implement a global "catch-all" exception handler for `Exception.class`?
24. Design a standardized JSON error response object (give the field names).
25. How do you map a custom `UserNotFoundException` to an HTTP 404 response using `@ExceptionHandler`?
26. What HTTP status code should be returned when a user submits an invalid email address?
27. State the Twelve-Factor App principle regarding application configuration.
28. What is the resolution hierarchy in Spring Boot? Which takes precedence: `application.yml` or OS environment variables?
29. How do you inject a single configuration string into a service using `@Value`? Provide a default value.
30. Contrast `@Value` with `@ConfigurationProperties`. Which is better for complex configurations and why?
31. Why are standard getters and setters strictly required on classes annotated with `@ConfigurationProperties`?
32. What is a Spring Profile? Give three examples of common profiles.
33. How do you instruct Spring Boot to load `application-staging.yml`?
34. Explain how to use the `@Profile` annotation to swap out a Mock payment service for a real Stripe service depending on the environment.
35. Why is it a severe security violation to commit production database passwords into `application-prod.yml`?
36. What is the difference between `@JsonIgnore` and `@JsonProperty`?
37. How do you configure an API to return XML instead of JSON?
38. What does `ResponseEntity.noContent().build()` represent?
39. What is the purpose of the `Location` header in a 201 Created response?
40. How does the `DispatcherServlet` locate the correct controller method to invoke? (Hint: `HandlerMapping`).
41. Can a Filter access Spring beans? How?
42. What is the difference between `@PutMapping` and `@PatchMapping`?
43. If a client sends a JSON key that does not exist in your DTO, what does Jackson do by default?
44. How do you handle file uploads (Multipart requests) in Spring Boot?
45. What is Content Negotiation in REST APIs?
46. Why should you avoid putting business logic inside your `@RestController` classes?
47. How do you configure CORS globally in a Spring Boot application?
48. What is the difference between a 401 Unauthorized and a 403 Forbidden?
49. How can you read HTTP request headers in a controller method?
50. Why is Spring Boot considered the industry standard for Java microservices?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix D: Glossary

| Term | Definition |
|------|-----------|
| **Auto-Configuration** | Spring Boot feature that creates beans automatically based on the presence of libraries on the classpath. |
| **@ControllerAdvice** | An AOP-based annotation used to implement global exception handling across all controllers. |
| **DispatcherServlet** | The Front Controller in Spring MVC that receives all HTTP requests and routes them to specific Handler methods. |
| **DTO (Data Transfer Object)** | An object used to encapsulate data and send it from one subsystem of an application to another, decoupling the API from the database schema. |
| **Embedded Server** | A web server (like Tomcat) that is packaged inside the application's executable JAR, rather than running externally. |
| **Filter Chain** | A series of Servlet API components that intercept incoming HTTP requests before they reach the DispatcherServlet. |
| **Front Controller** | A design pattern where a single centralized component handles all incoming requests. |
| **HandlerInterceptor** | A Spring MVC component that intercepts requests after the DispatcherServlet but before the Controller method. |
| **Idempotent** | An operation that can be applied multiple times without changing the result beyond the initial application (e.g., GET, PUT, DELETE). |
| **Jackson** | The default JSON serialization and deserialization library used by Spring Boot. |
| **Jakarta Bean Validation** | The standard Java API for validating object state using annotations like `@NotNull` and `@Size`. |
| **JSON** | JavaScript Object Notation. The standard data-interchange format for modern REST APIs. |
| **Profile** | A logical grouping of configuration in Spring that can be activated based on the environment (e.g., dev, prod). |
| **REST** | Representational State Transfer. An architectural style for networked applications relying on stateless, client-server communications over HTTP. |
| **@RestController** | A convenience annotation combining `@Controller` and `@ResponseBody`, indicating that the class handles REST requests and returns data directly to the HTTP response body. |
| **Starter Dependency** | A Spring Boot Maven/Gradle dependency descriptor that aggregates common libraries required for a specific technology (e.g., `spring-boot-starter-web`). |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## End of Volume 5

> *"The successful backend engineer is not just a master of code, but a master of systems. They understand how data flows from the database, through the ORM, into the business logic, and out to the network securely and predictably."*

You have reached the end of the **Java Backend Engineer Handbook**. 

You started by learning the JVM and the Java language. You conquered relational databases and SQL execution. You tamed the Object-Relational Impedance Mismatch with Hibernate and the Persistence Context. You demystified the magic of the Spring IoC Container and AOP. And finally, you exposed your architecture to the world using Spring Boot, REST APIs, and robust global exception handling.

You are no longer a beginner. You understand how the framework thinks. You know how to design systems that are secure, testable, and highly performant. 

**Welcome to Senior Backend Engineering.**
