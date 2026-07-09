# Appendix A: Complete Spring Core Cheat Sheet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Dependency Injection (DI)

```java
// 1. Define an Interface
public interface PaymentService { void pay(); }

// 2. Concrete Implementation (Managed by Spring)
@Service
public class StripeService implements PaymentService {
    public void pay() { ... }
}

// 3. Constructor Injection (Best Practice)
@Service
public class OrderService {
    private final PaymentService paymentService;

    // @Autowired is optional if there's only one constructor
    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}

// 4. Field Injection (Avoid - Anti-pattern)
@Service
public class BadService {
    @Autowired
    private PaymentService paymentService;
}
```

## Configuration & Bean Registration

```java
// 1. Auto-scanning (For classes you own)
@Component    // Generic managed component
@Service      // Business logic layer
@Repository   // Data access layer (translates DB exceptions)
@Controller   // Web layer (MVC)

// 2. Java Configuration (For classes you don't own)
@Configuration
public class AppConfig {
    
    @Bean
    @Scope("prototype") // Optional: default is "singleton"
    public ThirdPartyClient externalClient() {
        return new ThirdPartyClient("api_key");
    }
}
```

## Bean Lifecycle Callbacks

```java
@Service
public class MyService {

    private final Dependency dep;

    public MyService(Dependency dep) {
        // Constructor: Memory allocated. Dependencies injected.
        // AOP proxies NOT YET APPLIED. Do not use DB here.
        this.dep = dep;
    }

    @PostConstruct
    public void init() {
        // Safe to use dependencies and DB. Proxies are ready.
    }

    @PreDestroy
    public void cleanup() {
        // Safe shutdown logic.
    }
}
```

## Spring Boot

```java
@SpringBootApplication
// Equals: @Configuration + @EnableAutoConfiguration + @ComponentScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## Aspect-Oriented Programming (AOP)

```java
// 1. Enable AOP (Often auto-enabled in Spring Boot)
@EnableAspectJAutoProxy

// 2. Define Aspect
@Aspect
@Component
public class LoggingAspect {

    // Advice (@Around) and Pointcut (execution(...))
    @Around("execution(* com.example.service.*.*(..))")
    public Object logTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        
        Object result = pjp.proceed(); // Call real method
        
        long time = System.currentTimeMillis() - start;
        System.out.println("Execution time: " + time + "ms");
        return result;
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix B: 100 Flashcards

## Core IoC & DI (1–20)

| # | Front | Back |
|---|-------|------|
| 1 | What does IoC stand for? | Inversion of Control |
| 2 | What is the Hollywood Principle? | "Don't call us, we'll call you." The framework controls the flow. |
| 3 | What is Tight Coupling? | When a class instantiates its own concrete dependencies. |
| 4 | How does DI solve tight coupling? | Dependencies are injected from the outside, usually via interfaces. |
| 5 | Three types of DI in Spring? | Constructor, Setter, and Field injection. |
| 6 | Which DI type is recommended? | Constructor Injection. |
| 7 | Why is Field Injection bad? | Hides dependency bloat, hard to unit test, relies heavily on Reflection. |
| 8 | Can injected fields be `final`? | Yes, but only with Constructor Injection. |
| 9 | What does `@Component` do? | Tells Spring to instantiate and manage the class. |
| 10 | What does `@Autowired` do? | Tells Spring to inject a dependency at that point. |
| 11 | What is a Spring Bean? | Any object instantiated and managed by the Spring IoC Container. |
| 12 | What is the IoC Container? | The engine that creates and wires Beans (e.g., ApplicationContext). |
| 13 | Difference between `@Service` and `@Component`? | Logically the same; `@Service` clarifies intent (business logic). |
| 14 | What does `@Repository` do? | Same as `@Component`, but also translates database exceptions into Spring exceptions. |
| 15 | `@Configuration`? | Marks a class as containing `@Bean` definition methods. |
| 16 | `@Bean` vs `@Component`? | `@Bean` is used on methods (for 3rd party classes); `@Component` on classes you wrote. |
| 17 | What is Component Scanning? | Spring automatically finding and registering classes annotated with `@Component`. |
| 18 | Default Bean Scope? | Singleton. |
| 19 | Are Singletons thread-safe? | Not inherently. They are shared across threads and MUST be stateless. |
| 20 | Prototype Scope? | A new instance is created every time the bean is requested. |

## ApplicationContext & Bootstrapping (21–35)

| # | Front | Back |
|---|-------|------|
| 21 | `BeanFactory` vs `ApplicationContext`? | `ApplicationContext` extends `BeanFactory` with eager-loading and enterprise features. |
| 22 | Lazy vs Eager initialization? | Lazy: created on first request. Eager: created at startup. |
| 23 | Does Spring Boot use XML configuration? | No, it uses Java-based configuration and Auto-Configuration. |
| 24 | What does `@SpringBootApplication` do? | Combines `@Configuration`, `@ComponentScan`, and `@EnableAutoConfiguration`. |
| 25 | What is Auto-Configuration? | Spring guessing and registering beans based on the classpath (e.g., Tomcat, Hibernate). |
| 26 | What is Java Reflection? | Inspecting and modifying code dynamically at runtime. |
| 27 | How does Spring use Reflection? | To bypass private constructors/fields and inject dependencies. |
| 28 | What is a `BeanDefinition`? | A blueprint containing metadata about a bean, created before instantiation. |
| 29 | What is a `BeanFactoryPostProcessor`? | Hook to modify `BeanDefinitions` (e.g., resolving properties) before objects exist. |
| 30 | Circular Dependency? | Bean A needs Bean B; Bean B needs Bean A. Causes startup crash. |
| 31 | How to resolve Circular Dependency? | Redesign architecture, or use `@Lazy` on one constructor parameter. |
| 32 | Why does Spring fail fast on startup? | Eager instantiation finds missing dependencies immediately, rather than in production. |
| 33 | What embedded server does Spring Boot use by default? | Tomcat. |
| 34 | Where does Spring Boot look for properties? | `application.properties` or `application.yml`. |
| 35 | How to inject a property value? | `@Value("${property.name}")` |

## Bean Lifecycle (36–45)

| # | Front | Back |
|---|-------|------|
| 36 | Step 1 of Bean Lifecycle? | Instantiation (calling the constructor). |
| 37 | Step 2 of Bean Lifecycle? | Populate properties (Dependency Injection). |
| 38 | What is `@PostConstruct`? | Method called after DI is complete. Used for initialization logic. |
| 39 | Why not initialize in the Constructor? | AOP proxies and dependencies might not be fully configured yet. |
| 40 | What is `@PreDestroy`? | Method called before container shuts down. Used for cleanup. |
| 41 | What is a `BeanPostProcessor`? | Interface to modify beans before and after `@PostConstruct`. |
| 42 | What happens in `postProcessAfterInitialization`? | Spring generates AOP Proxies (e.g., for `@Transactional`). |
| 43 | Does Spring manage the full lifecycle of Prototypes? | No, it creates them and hands them off. `PreDestroy` is not called. |
| 44 | What scope creates a bean per HTTP request? | Request scope (`@RequestScope`). |
| 45 | Does `kill -9` trigger `@PreDestroy`? | No, `kill -9` instantly terminates the JVM. |

## AOP & Proxies (46–60)

| # | Front | Back |
|---|-------|------|
| 46 | What is a Cross-Cutting Concern? | Infrastructure logic (logging, security) spread across multiple layers. |
| 47 | What does AOP stand for? | Aspect-Oriented Programming. |
| 48 | How does AOP work in Spring? | Using Dynamic Proxies generated at runtime. |
| 49 | What is a Proxy? | A generated subclass that intercepts method calls to add infrastructure logic. |
| 50 | JDK Dynamic Proxy vs CGLIB? | JDK proxies implement Interfaces. CGLIB creates subclasses. |
| 51 | Why can't `@Transactional` be `private`? | Proxies cannot override private methods. |
| 52 | Why can't AOP target classes be `final`? | CGLIB cannot subclass a final class. |
| 53 | What is the Self-Invocation Problem? | Calling an annotated method within the same class bypasses the proxy. |
| 54 | Define 'Aspect'. | The class containing the cross-cutting logic. |
| 55 | Define 'Advice'. | The actual method/logic executed by the Aspect. |
| 56 | Define 'Join Point'. | A point where advice can run (in Spring: a method execution). |
| 57 | Define 'Pointcut'. | A rule/expression matching specific Join Points. |
| 58 | `@Before` Advice? | Runs before the target method. |
| 59 | `@After` Advice? | Runs after target method (success or exception). |
| 60 | `@Around` Advice? | Wraps the target method. Must explicitly call `proceed()`. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix C: 50 Self-Test Questions

1. Explain the Hollywood Principle and how it relates to Inversion of Control.
2. What are the negative consequences of tightly coupled code?
3. How does Dependency Injection solve the problem of tight coupling?
4. Write a Spring Component demonstrating Constructor Injection.
5. Why is Field Injection considered a bad practice? Name two reasons.
6. What is the difference between `@Component` and `@Service`?
7. When would you use the `@Bean` annotation instead of `@Component`?
8. Explain the difference between `BeanFactory` and `ApplicationContext`.
9. What does the `@SpringBootApplication` annotation actually do?
10. How does Spring Boot's Auto-Configuration determine what beans to create?
11. What is the default scope of a Spring Bean?
12. Why is it dangerous to maintain instance variables (state) in a Singleton bean?
13. Describe the lifecycle of a Spring Singleton bean from instantiation to destruction.
14. Why should database initialization logic be placed in a `@PostConstruct` method rather than a constructor?
15. What is the role of a `BeanPostProcessor`?
16. At what stage in the bean lifecycle are AOP Proxies created?
17. What is Java Reflection? How does Spring use it?
18. Why does Spring fail immediately on startup if a Circular Dependency exists?
19. How can you resolve a Circular Dependency using Spring annotations?
20. What is a Cross-Cutting Concern? Give three examples.
21. What is the purpose of Aspect-Oriented Programming (AOP)?
22. How does Spring implement AOP without modifying your source code?
23. What is the difference between a JDK Dynamic Proxy and a CGLIB Proxy?
24. Explain the Self-Invocation problem in Spring AOP.
25. Why will putting `@Transactional` on a `private` method result in no transaction being created?
26. Define the AOP terms: Aspect, Advice, Join Point, and Pointcut.
27. Write the method signature for an `@Around` advice. What crucial method must be called inside it?
28. What is the difference between eager initialization and lazy initialization?
29. How does Spring handle beans annotated with `@Scope("prototype")` differently than Singletons?
30. If two threads call `applicationContext.getBean("orderService")`, do they receive the same object reference?
31. What is a `BeanDefinition`?
32. What is the difference between a `BeanFactoryPostProcessor` and a `BeanPostProcessor`?
33. How does Spring inject values from `application.properties` into a bean?
34. Can a Spring application run without XML configuration files? Explain how.
35. What embedded web server does Spring Boot utilize by default?
36. If a class has two constructors, how does Spring know which one to use for dependency injection?
37. What happens if you try to inject an interface that has two different `@Component` implementations?
38. How does the `@Qualifier` annotation resolve injection ambiguity?
39. What is the purpose of the `@Primary` annotation?
40. How does the `@PreDestroy` annotation work? When is it called?
41. If you kill the Java process with `SIGKILL` (kill -9), will `@PreDestroy` methods be executed?
42. Why is Reflection considered slow? How does Spring mitigate this performance penalty?
43. Can you use AOP to intercept field access (e.g., getting a variable value) in Spring?
44. What happens if a Pointcut expression is written incorrectly?
45. In a typical layered architecture, which layers should be managed by the Spring IoC container?
46. What is the purpose of `@EnableAspectJAutoProxy`?
47. How do you test a class that uses Constructor Injection without loading the entire Spring Context?
48. What exception does Spring throw if it cannot satisfy a dependency during injection?
49. What is the difference between `@Autowired` and `@Inject`?
50. Why is understanding Spring internals critical for senior backend engineers?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Appendix D: Glossary

| Term | Definition |
|------|-----------|
| **Advice** | The actual code (action) executed by an Aspect at a Join Point. |
| **AOP** | Aspect-Oriented Programming. Modularizing cross-cutting concerns. |
| **ApplicationContext** | The advanced Spring IoC Container interface. Eagerly instantiates beans. |
| **Aspect** | A class that encapsulates a cross-cutting concern (e.g., logging, security). |
| **Auto-Configuration** | Spring Boot feature that guesses and registers beans based on classpath dependencies. |
| **Auto-wiring** | Spring's process of automatically resolving and injecting dependencies. |
| **Bean** | An object instantiated, assembled, and managed by a Spring IoC container. |
| **BeanDefinition** | Internal Spring object representing the metadata/blueprint of a bean. |
| **BeanFactory** | The foundational Spring IoC Container interface. Lazily instantiates beans. |
| **BeanPostProcessor** | Interface providing callbacks to modify bean instances during their creation lifecycle. |
| **CGLIB** | Code Generation Library. Used by Spring to create class-based proxies via subclassing. |
| **Circular Dependency** | Bean A requires Bean B, which requires Bean A. Causes startup failure. |
| **Component Scanning** | Spring's process of searching the classpath for annotated classes to register as beans. |
| **Constructor Injection** | Injecting dependencies via a class constructor. The recommended DI approach. |
| **Dependency Injection** | Design pattern where an object receives its dependencies from an external source (the IoC container). |
| **Field Injection** | Injecting dependencies directly into private fields using Reflection. An anti-pattern. |
| **Inversion of Control** | Principle where the framework controls the execution flow and object creation, not the developer. |
| **Join Point** | A point during application execution where an Aspect can be applied (in Spring, a method execution). |
| **Pointcut** | An expression that selects specific Join Points to apply Advice to. |
| **Proxy** | A dynamic wrapper object generated by Spring to intercept method calls and apply AOP logic. |
| **Reflection** | Java API used to inspect and manipulate classes, methods, and fields at runtime. |
| **Scope** | Defines the lifecycle and visibility of a bean (e.g., Singleton, Prototype). |
| **Singleton** | The default bean scope. Exactly one instance is created per ApplicationContext. |
| **Spring Boot** | An extension of Spring providing auto-configuration and embedded servers to simplify bootstrapping. |
| **Target Object** | The actual business object being wrapped by an AOP Proxy. |
| **Weaving** | The process of linking an Aspect with target objects to create an advised Proxy. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## End of Volume 4

> *"The essence of a framework is that it provides a structure. It takes away the burden of plumbing, allowing the developer to focus purely on business value."*

You now understand the "magic" of Spring. You know that it is simply an IoC Container that uses Java Reflection to read annotations, scan the classpath, instantiate objects, and wire them together. You know that annotations like `@Transactional` work because Spring generates dynamic Proxy subclasses at runtime using AOP. You are no longer just a framework user; you are a framework engineer.

In the final **Volume 5**, we will move to the network layer: **Spring Boot Web, REST APIs, JSON, Tomcat, and Spring Security.**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
