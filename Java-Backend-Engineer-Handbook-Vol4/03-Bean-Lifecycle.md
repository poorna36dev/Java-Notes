# Chapter 3: The Bean Lifecycle and Scopes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Master the stages of Bean creation, Bean Scopes (Singleton vs Prototype), and BeanPostProcessors |
| **Estimated Reading Time** | 60 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapter 2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.1 — Core Idea

When Spring creates an object, it doesn't just call `new` and hand it to you. The bean goes through a complex **Lifecycle** — a series of callbacks and processing steps where Spring injects dependencies, applies configurations, and wraps the bean in AOP proxies. 

Understanding this lifecycle is crucial for debugging complex Spring applications and knowing exactly when it is safe to use an injected dependency.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.2 — Bean Scopes

Before looking at the lifecycle, you must understand **Scope**. How many instances of a bean does Spring create?

### 1. Singleton (Default)
Spring creates exactly **ONE** instance of the bean for the entire ApplicationContext. Every time a class asks for this bean, Spring injects the exact same memory reference.

```java
@Service
@Scope("singleton") // Optional, this is the default
public class OrderService { ... }
```
> **⚠️ WARNING**
> Because Singletons are shared across all threads (e.g., handling 100 concurrent HTTP requests), **they must be stateless**. If you put user-specific data in a private field of a Singleton bean, User A will see User B's data!

### 2. Prototype
Spring creates a **NEW** instance of the bean *every time* it is requested or injected.

```java
@Component
@Scope("prototype")
public class ShoppingCart { ... }
```
*(Note: Spring does not manage the complete lifecycle of a prototype bean. It creates it, hands it to you, and forgets about it. It will not call destroy methods on prototypes).*

### 3. Web-Aware Scopes
Valid only in a WebApplicationContext (e.g., Spring MVC/Boot).
- **Request:** A new bean is created for every single HTTP request.
- **Session:** A new bean is created for every HTTP Session (user).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.3 — The Bean Lifecycle (Step-by-Step)

When the ApplicationContext starts, here is the exact sequence of events for creating a Singleton bean:

```
┌────────────────────────────────────────────────────────┐
│                   THE BEAN LIFECYCLE                   │
├────────────────────────────────────────────────────────┤
│                                                        │
│  1. Instantiation (Spring calls the constructor)       │
│           │                                            │
│           ▼                                            │
│  2. Populate Properties (Dependency Injection)         │
│           │                                            │
│           ▼                                            │
│  3. BeanNameAware / ApplicationContextAware            │
│           │                                            │
│           ▼                                            │
│  4. BeanPostProcessor (Before Initialization)          │
│           │                                            │
│           ▼                                            │
│  5. @PostConstruct (Custom Initialization logic)       │
│           │                                            │
│           ▼                                            │
│  6. BeanPostProcessor (After Initialization)           │
│     * THIS IS WHERE AOP PROXIES ARE CREATED *          │
│           │                                            │
│           ▼                                            │
│  [ BEAN IS READY FOR USE BY THE APPLICATION ]          │
│           │                                            │
│           ▼                                            │
│  7. @PreDestroy (Application shutting down)            │
└────────────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.4 — @PostConstruct and @PreDestroy

The most common lifecycle hooks you will use as an application developer are `@PostConstruct` and `@PreDestroy`.

### Why do we need `@PostConstruct`?

Why not just put initialization logic in the Constructor?

```java
@Service
public class DataLoader {
    
    private final UserRepository repository;

    @Autowired
    public DataLoader(UserRepository repository) {
        this.repository = repository;
        
        // DANGER! The bean is instantiated, but Spring hasn't finished 
        // processing it. Proxies aren't wrapped yet. Transactions 
        // won't work here!
        // repository.count(); <-- Might crash or behave unexpectedly
    }

    @PostConstruct
    public void init() {
        // SAFE! Spring guarantees all dependencies are fully injected
        // and all proxies are applied before calling this method.
        System.out.println("Users in DB: " + repository.count());
    }
}
```

> **💡 CORE INSIGHT**
> The Constructor is for Java to allocate memory. `@PostConstruct` is for you to run business logic that relies on injected dependencies.

### `@PreDestroy`

Used to release resources (close network sockets, flush buffers) before the ApplicationContext gracefully shuts down.

```java
@PreDestroy
public void cleanup() {
    System.out.println("Shutting down DataLoader, closing connections...");
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.5 — BeanPostProcessors (The Secret of Spring's Magic)

If you want to know how Spring actually works, you must understand `BeanPostProcessor` (BPP).

A BPP is an interface that allows you to intercept the creation of *every single bean* in the application context and modify it before it is finalized.

```java
public interface BeanPostProcessor {
    // Called BEFORE @PostConstruct
    Object postProcessBeforeInitialization(Object bean, String beanName);

    // Called AFTER @PostConstruct
    Object postProcessAfterInitialization(Object bean, String beanName);
}
```

**How Spring uses BPPs:**
Spring's "magic" annotations (`@Autowired`, `@Transactional`, `@Async`) do nothing on their own. They are just markers. The actual work is done by built-in BeanPostProcessors.

For example, the `AutowiredAnnotationBeanPostProcessor` scans the bean for `@Autowired` annotations and performs the injection. 

The `AnnotationAwareAspectJAutoProxyCreator` (a BPP) scans the bean for `@Transactional`. If it finds it, the `postProcessAfterInitialization` method doesn't return the original bean — **it returns a dynamically generated Proxy object** that wraps your bean in database transaction logic.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.6 — Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|------------------|
| Putting state in a Singleton Bean | Singletons are shared across all threads. Thread A will overwrite Thread B's data (Race Condition). | Keep Singleton beans strictly stateless. Pass state via method arguments. |
| Doing DB operations in the Constructor | Dependencies might not be fully wired; AOP proxies (like `@Transactional`) do not exist yet. | Move DB initialization logic to a `@PostConstruct` method. |
| Assuming `@PreDestroy` runs on `kill -9` | `kill -9` terminates the JVM instantly. | Use graceful shutdown (`SIGTERM` / `kill -15`) so Spring has time to invoke destroy methods. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 3.7 — Interview Questions

1. What is a Bean Scope? What is the default scope in Spring?
2. Why must a Singleton bean be stateless in a web application?
3. What is the difference between Singleton and Prototype scope?
4. Explain the Spring Bean Lifecycle from instantiation to destruction.
5. Why should you use `@PostConstruct` instead of the constructor for initialization logic?
6. What is a `BeanPostProcessor`?
7. How does Spring implement the `@Transactional` annotation under the hood during the bean lifecycle?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Spring Beans are primarily Singleton scoped, meaning one stateless instance is shared across the entire application. The Bean Lifecycle begins with instantiation and constructor injection, followed by processing via `BeanPostProcessors` (which handle things like `@Autowired`). Once dependencies are injected, `@PostConstruct` methods are invoked. Finally, a second pass of `BeanPostProcessors` wraps the bean in AOP proxies if necessary. Understanding this lifecycle explains why initialization logic must reside in `@PostConstruct` rather than the constructor.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
