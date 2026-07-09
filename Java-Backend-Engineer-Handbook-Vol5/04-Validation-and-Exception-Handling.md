# Chapter 4: Bean Validation and Exception Handling

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Implement input validation using standard Jakarta annotations and centralize error handling with `@ControllerAdvice` |
| **Estimated Reading Time** | 45 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapter 3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.1 — Core Idea

Clients lie. They send missing data, invalid emails, negative prices, and malicious strings. 

You must never trust incoming JSON. However, writing `if (request.getEmail() == null)` in every controller method is tedious and error-prone. 

Spring solves this using **Jakarta Bean Validation**. You annotate your DTOs with validation rules, and Spring enforces them before the request even reaches your controller logic. When a validation fails—or when any exception is thrown—Spring routes it to a global **ControllerAdvice**, ensuring the client always receives a clean, standardized error response instead of a raw Java stack trace.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.2 — Bean Validation (`@Valid`)

To use validation, you first add the dependency: `spring-boot-starter-validation`.

### Step 1: Annotate the DTO

```java
public class CreateUserRequest {
    
    @NotBlank(message = "Name cannot be empty")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Must be a valid email address")
    private String email;

    @Min(value = 18, message = "User must be at least 18 years old")
    private Integer age;

    // getters and setters...
}
```

### Step 2: Trigger Validation in the Controller

To tell Spring to actually run the validation, you must add the `@Valid` annotation next to the `@RequestBody`.

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<UserDTO> createUser(@Valid @RequestBody CreateUserRequest req) {
        // If the email is invalid, THIS LINE IS NEVER REACHED!
        // Spring intercepts the request and throws a MethodArgumentNotValidException.
        
        UserDTO user = userService.createUser(req);
        return ResponseEntity.ok(user);
    }
}
```

> **⚠️ WARNING**
> Junior engineers frequently spend hours trying to figure out why their validation annotations aren't working, only to realize they forgot to add `@Valid` in the controller method signature.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.3 — Global Exception Handling (`@ControllerAdvice`)

When a user submits invalid data, Spring throws a `MethodArgumentNotValidException`. By default, Spring Boot catches this and returns a generic 400 Bad Request HTML page or a messy JSON blob.

In a professional API, you must standardize your errors. Every error should have the same JSON structure.

### Step 1: Define an Error Response Object

```java
public class ApiError {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String message;
    private List<String> fieldErrors; // Optional: for validation details

    // Constructors, Getters...
}
```

### Step 2: Create a `@ControllerAdvice`

A class annotated with `@ControllerAdvice` acts as a global `catch` block for every controller in your application. It uses AOP (Aspect-Oriented Programming) to intercept exceptions thrown by any controller method.

```java
@RestControllerAdvice // Combines @ControllerAdvice and @ResponseBody
public class GlobalExceptionHandler {

    // 1. Handle Business Logic Exceptions (e.g., UserNotFound)
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(UserNotFoundException ex) {
        ApiError error = new ApiError(
            LocalDateTime.now(), 
            HttpStatus.NOT_FOUND.value(), 
            "Not Found", 
            ex.getMessage()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    // 2. Handle Validation Exceptions
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidationErrors(MethodArgumentNotValidException ex) {
        
        // Extract all the field errors ("Email is required", etc.)
        List<String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(err -> err.getField() + ": " + err.getDefaultMessage())
            .collect(Collectors.toList());

        ApiError error = new ApiError(
            LocalDateTime.now(), 
            HttpStatus.BAD_REQUEST.value(), 
            "Validation Failed", 
            "Invalid input data"
        );
        error.setFieldErrors(errors);

        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(error);
    }

    // 3. The Catch-All (For unexpected bugs)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleAll(Exception ex) {
        // Log the exception for the developers!
        log.error("Unhandled exception occurred", ex);

        // Do NOT return the stack trace to the client (Security Risk)
        ApiError error = new ApiError(
            LocalDateTime.now(), 
            HttpStatus.INTERNAL_SERVER_ERROR.value(), 
            "Internal Server Error", 
            "An unexpected error occurred. Please try again later."
        );
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

> **🏭 PRODUCTION NOTE**
> **Never return a raw stack trace to the client.** Stack traces leak information about your internal packages, libraries, and database structure. Malicious users use this information to find vulnerabilities. The "Catch-All" exception handler prevents this.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.4 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Forgetting `@Valid` | The validation annotations on the DTO are completely ignored. | Add `@Valid` to the `@RequestBody` parameter. |
| Returning stack traces | Leaks internal system information; looks unprofessional to clients. | Use `@ControllerAdvice` to map all exceptions to a clean JSON object. |
| Catching exceptions in the Controller | Results in duplicated `try-catch` blocks across 50 controllers. | Let exceptions bubble up out of the controller to be caught globally by the `@ControllerAdvice`. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 4.5 — Interview Questions

1. How do you validate an incoming JSON payload in Spring Boot?
2. What happens if you forget the `@Valid` annotation?
3. Name three standard Bean Validation annotations.
4. What is the purpose of `@ControllerAdvice`? What AOP concept does it utilize?
5. How do you handle custom business exceptions (e.g., `InsufficientFundsException`) in a REST API?
6. Why is it a security risk to return raw stack traces in an API response?
7. Explain how to extract specific field error messages when a `MethodArgumentNotValidException` is thrown.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Robust APIs never trust client input. Spring Boot integrates Jakarta Bean Validation to declaratively check constraints (`@NotBlank`, `@Min`) on incoming DTOs, triggered by the `@Valid` annotation. When validation fails, or when business logic throws custom exceptions, these are intercepted by a global `@ControllerAdvice` component. This centralized error handler catches exceptions thrown by any controller and transforms them into standardized, predictable JSON error responses, preventing code duplication and protecting the system from leaking internal stack traces.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
