# Chapter 2: The Spring Container (ApplicationContext vs BeanFactory)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand the IoC Container, Beans, BeanFactory vs ApplicationContext, and Java Configuration |
| **Estimated Reading Time** | 45 minutes |
| **Difficulty** | ★★★☆☆ |
| **Prerequisites** | Chapter 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.1 — Core Idea

In Spring, the objects that form the backbone of your application are called **Beans**. The engine that manages these Beans is the **IoC Container**. 

The container is responsible for instantiating, configuring, and assembling the beans. It gets its instructions on what objects to instantiate and how to configure them by reading configuration metadata (Java annotations, XML, or Java code).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.2 — What is a Spring Bean?

A Spring Bean is just a regular Java object. What makes it a "Bean" is simply the fact that **its lifecycle is managed by the Spring IoC Container**.

If you use `new User()` in your code, it is NOT a Spring Bean. 
If Spring creates it and injects it, it IS a Spring Bean.

```java
// Just a regular class
public class EmailService {
    public void sendEmail() { ... }
}

// Still just a regular class, but annotated.
// Spring will scan this, instantiate it, and keep it in the Container.
// NOW it is a Spring Bean.
@Service
public class OrderService { ... }
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.3 — The Container Interfaces

Spring provides two main interfaces for the IoC Container: `BeanFactory` and `ApplicationContext`.

### 1. BeanFactory (The Basic Container)
The `BeanFactory` is the root interface. It provides the most basic IoC and DI features.

- **Lazy Initialization:** `BeanFactory` instantiates beans *only when they are requested* (Lazy Loading).
- **Lightweight:** Designed for environments where memory is strictly limited (e.g., old mobile devices).

*(Note: You will almost never use `BeanFactory` directly in modern applications).*

### 2. ApplicationContext (The Advanced Container)
`ApplicationContext` is a sub-interface of `BeanFactory`. It includes everything `BeanFactory` has, plus enterprise-specific features.

- **Eager Initialization:** `ApplicationContext` instantiates all Singleton beans *immediately at startup*. If a bean crashes on startup, you know immediately, rather than discovering the bug hours later when a user clicks a specific button.
- **Enterprise Features:**
  - Message resolution (i18n / Internationalization).
  - Event publishing (`ApplicationEventPublisher`).
  - Web-specific contexts (`WebApplicationContext`).
  - Environment and Property resolution (`@Value`).

```
┌────────────────────────────────────────────────────────┐
│               SPRING CONTAINER HIERARCHY               │
├────────────────────────────────────────────────────────┤
│                                                        │
│                  << Interface >>                       │
│                  BeanFactory                           │
│                 (Basic IoC & DI)                       │
│                         ▲                              │
│                         │ extends                      │
│                         │                              │
│                  << Interface >>                       │
│                  ApplicationContext                    │
│        (Eager loading, Events, i18n, AOP integration)  │
│                         ▲                              │
│                         │ implements                   │
│                         │                              │
│        AnnotationConfigApplicationContext              │
│        (Reads @Configuration classes)                  │
└────────────────────────────────────────────────────────┘
```

> **🎯 INTERVIEW TIP**
> If asked the difference: "BeanFactory is the foundation, providing lazy-loaded DI. ApplicationContext extends BeanFactory, providing eager-loading (fail-fast on startup) and enterprise features like event publishing and AOP. In modern Spring, we always use ApplicationContext."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.4 — How to Configure the Container

Historically, Spring was configured using massive XML files. Today, we use **Java-based Configuration**.

### The `@Configuration` Class

Instead of letting Spring automatically scan for `@Component` annotations, you can explicitly define beans in a configuration class.

```java
@Configuration // Tells Spring this class contains Bean definitions
public class AppConfig {

    // The method name becomes the Bean ID
    @Bean
    public PaymentProcessor stripePaymentProcessor() {
        return new StripePaymentProcessor("api_key_123");
    }

    @Bean
    public OrderService orderService() {
        // Dependency Injection handled manually here
        return new OrderService(stripePaymentProcessor());
    }
}
```

### When to use `@Component` vs `@Bean`?

If Spring can auto-scan with `@Component`, why use `@Bean` and `@Configuration`?

| Strategy | When to use it | Example |
|----------|----------------|---------|
| **`@Component` / `@Service`** | For classes **you wrote** and control. | Your `UserService`, `OrderRepository`. |
| **`@Bean`** | For classes **you don't own** (e.g., from a third-party library) that you need to register in the container. | Configuring an Amazon S3 Client, or a HikariCP `DataSource`. |

```java
// You cannot put @Component on AmazonS3Client because you don't own the 
// AWS SDK source code. You MUST use @Bean.
@Configuration
public class AwsConfig {

    @Bean
    public AmazonS3Client amazonS3Client() {
        return new AmazonS3Client(new BasicAWSCredentials("key", "secret"));
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.5 — The Spring Boot Revolution

Before Spring Boot, setting up the `ApplicationContext`, configuring a Tomcat web server, and wiring up database connections required hundreds of lines of boilerplate configuration.

**Spring Boot** is not a new framework. It is an extension of Spring that provides **Auto-Configuration**.

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        // 1. Starts an embedded Tomcat server
        // 2. Creates the ApplicationContext
        // 3. Scans for @Components in this package
        // 4. Auto-configures database connections if JDBC is on the classpath
        SpringApplication.run(MyApplication.class, args);
    }
}
```

The `@SpringBootApplication` annotation is actually a combination of three annotations:
1. `@Configuration`: Allows registering extra beans.
2. `@ComponentScan`: Tells Spring to look for components in the current package and its sub-packages.
3. `@EnableAutoConfiguration`: The magic of Spring Boot. It looks at the libraries on your classpath and automatically registers beans (e.g., "I see Hibernate on the classpath, I'll auto-configure an `EntityManager`").

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.6 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Putting `@Component` outside the base package | Spring's component scan won't find it; Bean won't be created | Put all code in sub-packages of your `@SpringBootApplication` class |
| Creating Beans with `new` | The object won't have dependencies injected and won't have AOP proxies (like `@Transactional`) | Let Spring inject the dependency via Constructor Injection |
| Using XML Configuration | Hard to read, refactor, and type-check | Use Java-based configuration (`@Configuration` and `@Bean`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.7 — Interview Questions

1. What is a Spring Bean? How is it different from a regular Java object?
2. What is the Spring IoC Container?
3. Compare `BeanFactory` and `ApplicationContext`. Which one does Spring Boot use?
4. What is the difference between Lazy Initialization and Eager Initialization?
5. When would you use the `@Bean` annotation instead of `@Component`?
6. What three annotations does `@SpringBootApplication` combine?
7. How does Spring Boot's Auto-Configuration work?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

The Spring IoC Container manages the lifecycle and dependencies of application objects, which are called Beans. While `BeanFactory` is the foundational container, modern applications use the `ApplicationContext` for eager instantiation and enterprise features. Beans are registered in the container either by auto-scanning classes annotated with `@Component` or explicitly via `@Bean` methods in `@Configuration` classes. Spring Boot simplifies this entirely by providing an embedded server and auto-configuring the `ApplicationContext` based on classpath dependencies.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
