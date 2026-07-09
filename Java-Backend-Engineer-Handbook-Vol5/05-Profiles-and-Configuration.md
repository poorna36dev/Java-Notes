# Chapter 5: Application Configuration and Spring Profiles

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master `application.yml`, injecting configuration with `@Value` and `@ConfigurationProperties`, and managing environments with Profiles |
| **Estimated Reading Time** | 30 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Chapter 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.1 — Core Idea

Hardcoding values (like database passwords, third-party API keys, or server ports) directly into your Java source code is a severe anti-pattern. 

The **Twelve-Factor App** methodology dictates a strict separation of configuration from code. The same compiled `.jar` file must be deployable to your laptop (Local), a QA server (Staging), and the live data center (Production) without any code changes. Spring Boot achieves this using robust external configuration and Spring Profiles.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.2 — Externalized Configuration (`application.yml`)

Spring Boot automatically loads configuration from a file named `application.properties` (or `application.yml`) located in `src/main/resources`.

YAML is generally preferred over properties because it supports hierarchical structures, reducing duplication.

```yaml
# application.yml
server:
  port: 8080
  
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/dev_db
    username: root
    password: password
    
app:
  payment:
    api-url: https://sandbox.stripe.com/v1
    timeout-ms: 5000
```

> **💡 CORE INSIGHT: Resolution Order**
> What if you deploy to production? You don't want to commit production passwords into Git. Spring Boot allows you to override YAML properties using **Environment Variables**. 
> If you set an OS environment variable `SPRING_DATASOURCE_PASSWORD=secret123`, Spring Boot will use that instead of the value in the YAML file. Environment variables *always* beat the application file.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.3 — Injecting Configuration Values

Once values are in the YAML file, how do you get them into your Java code? Spring provides two methods.

### Method 1: The `@Value` Annotation

Used for injecting a single, specific property.

```java
@Service
public class PaymentService {

    private final String apiUrl;
    private final int timeout;

    // Injecting values through the constructor
    @Autowired
    public PaymentService(
            @Value("${app.payment.api-url}") String apiUrl,
            @Value("${app.payment.timeout-ms:3000}") int timeout) { // :3000 provides a default
            
        this.apiUrl = apiUrl;
        this.timeout = timeout;
    }

    public void charge() {
        System.out.println("Connecting to: " + apiUrl + " with timeout " + timeout);
    }
}
```

### Method 2: `@ConfigurationProperties` (Best Practice)

If you have a group of related properties (like email server settings or payment gateway settings), injecting 10 different `@Value` strings gets messy. Instead, bind the properties directly to a strongly-typed Java class.

```yaml
# application.yml
app:
  mail:
    host: smtp.mailtrap.io
    port: 2525
    enabled: true
```

```java
// Bind properties starting with "app.mail" to this class
@ConfigurationProperties(prefix = "app.mail")
@Component // Register as a bean
public class MailProperties {
    
    private String host;
    private int port;
    private boolean enabled;

    // Standard Getters and Setters are REQUIRED for Spring to bind the values!
    public String getHost() { return host; }
    public void setHost(String host) { this.host = host; }
    // ... other getters/setters
}
```

Now, instead of using `@Value`, you simply inject the `MailProperties` bean into your services. This approach provides **type safety**, **autocompletion** in the IDE, and validates the configuration at startup.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.4 — Spring Profiles

A Profile is a named logical grouping of configuration. You can tell Spring to activate specific beans or load specific YAML files only when a certain profile is active.

Common profiles: `local`, `dev`, `staging`, `prod`.

### Profile-Specific YAML Files

Create separate files named `application-{profile}.yml`.

**1. `application-local.yml`**
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb # In-memory database for local dev
```

**2. `application-prod.yml`**
```yaml
spring:
  datasource:
    url: jdbc:mysql://prod-db-server:3306/real_db # Real database
```

### Activating a Profile

When you start the application, you tell Spring which profile to use via a command-line argument or environment variable:

```bash
# Start the app using the 'prod' profile
java -jar myapp.jar --spring.profiles.active=prod
```

### Profile-Specific Beans

You can also use profiles to determine which Java classes get instantiated.

```java
// Only create this bean if the "local" profile is active
@Service
@Profile("local")
public class MockPaymentProcessor implements PaymentProcessor {
    public void charge() {
        System.out.println("Fake charge for local development!");
    }
}

// Only create this bean if the "prod" profile is active
@Service
@Profile("prod")
public class StripePaymentProcessor implements PaymentProcessor {
    public void charge() {
        System.out.println("Real charge to Stripe API!");
    }
}
```

> **🏭 PRODUCTION NOTE**
> You should NEVER have an `application-prod.yml` file checked into Git that contains real production passwords. The `application-prod.yml` should contain structural configuration (connection pools, timeouts, logging levels). Passwords and API keys should be injected exclusively via Environment Variables supplied by your CI/CD pipeline or deployment platform (e.g., Kubernetes Secrets).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.5 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Hardcoding secrets in `application.yml` | If the Git repository is compromised, your database is compromised. | Use environment variables (`${DB_PASS}`) for secrets. |
| Overusing `@Value` | Scatters configuration keys throughout the codebase; lacks type safety. | Group related properties using `@ConfigurationProperties`. |
| Building different `.jar` files for dev and prod | Violates Twelve-Factor App methodology. Code should be identical. | Build one `.jar`. Change behavior using Profiles and Environment Variables. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 5.6 — Interview Questions

1. Explain the Twelve-Factor App principle regarding configuration.
2. What is the difference between `@Value` and `@ConfigurationProperties`? Which is preferred for complex configurations?
3. If a property is defined in `application.yml` and also as an OS environment variable, which one does Spring Boot use?
4. What are Spring Profiles? Why do we use them?
5. How do you activate a specific Spring Profile when running a compiled `.jar` file?
6. How can you prevent a specific `@Service` bean from being instantiated unless the `prod` profile is active?
7. Why is it a bad practice to commit an `application-prod.yml` file containing database passwords into version control?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Spring Boot embraces the separation of configuration from code. Configuration is centralized in `application.yml` and injected into beans using `@Value` or mapped to type-safe classes using `@ConfigurationProperties`. Spring Profiles allow developers to define environment-specific configurations (e.g., local in-memory databases vs. production MySQL databases) and activate them at runtime. Crucially, sensitive information like passwords must never be stored in configuration files within source control; they must be provided dynamically via environment variables, which automatically override YAML properties in Spring Boot's property resolution hierarchy.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
