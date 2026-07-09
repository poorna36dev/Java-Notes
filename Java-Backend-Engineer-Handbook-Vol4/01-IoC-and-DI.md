# Chapter 1: Inversion of Control (IoC) & Dependency Injection (DI)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Understand tight vs loose coupling, the Hollywood Principle, and how DI solves dependency management |
| **Estimated Reading Time** | 45 minutes |
| **Difficulty** | ★★☆☆☆ |
| **Prerequisites** | Java OOP basics |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.1 — Core Idea

Before frameworks existed, your application code was in charge. Your code called libraries, created objects, and managed their lifecycles. 

**Inversion of Control (IoC)** flips this. The framework is in charge. The framework creates the objects, manages their lifecycles, and calls your code when needed. **Dependency Injection (DI)** is the specific technique Spring uses to implement IoC by "injecting" required objects into your classes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.2 — The Problem: Tight Coupling

Imagine building an e-commerce application. The `OrderService` needs to process payments using a `PaymentProcessor`.

### Without DI (The Bad Way)

```java
public class OrderService {
    // Tight coupling! OrderService is rigidly attached to Stripe.
    private StripePaymentProcessor paymentProcessor;

    public OrderService() {
        // OrderService is responsible for CREATING its dependency
        this.paymentProcessor = new StripePaymentProcessor("api_key_123");
    }

    public void checkout(Order order) {
        paymentProcessor.charge(order.getTotal());
    }
}
```

**Why is this terrible?**
1. **Hard to Test:** You cannot unit test `OrderService` without actually hitting the Stripe API. You can't pass in a "Mock" processor.
2. **Hard to Change:** If the company switches from Stripe to PayPal, you have to modify the `OrderService` code.
3. **Violation of SRP:** `OrderService` violates the Single Responsibility Principle. It should only care about orders, but now it also knows how to instantiate and configure Stripe clients.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.3 — The Solution: Dependency Injection

To fix this, we apply **Dependency Injection**. 
Rule: **A class should never instantiate its own dependencies.**

Instead, the dependencies should be provided (injected) to it from the outside, ideally through an interface.

### With DI (The Good Way)

```java
// 1. Create an Interface
public interface PaymentProcessor {
    void charge(BigDecimal amount);
}

// 2. Concrete Implementation A
public class StripePaymentProcessor implements PaymentProcessor { ... }

// 3. Concrete Implementation B
public class PayPalPaymentProcessor implements PaymentProcessor { ... }

// 4. The Service
public class OrderService {
    // Loose coupling! We rely on an interface, not a concrete class.
    private final PaymentProcessor paymentProcessor;

    // DI happens here: The dependency is INJECTED via the constructor
    public OrderService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }

    public void checkout(Order order) {
        paymentProcessor.charge(order.getTotal());
    }
}
```

**Why is this brilliant?**
1. **Testable:** In a unit test, you can pass a `new MockPaymentProcessor()` into the constructor. No API calls are made.
2. **Flexible:** You can switch from Stripe to PayPal without touching a single line of `OrderService` code.
3. **Single Responsibility:** `OrderService` only cares about orders.

```
┌────────────────────────────────────────────────────────┐
│               INVERSION OF CONTROL                     │
├────────────────────────────────────────────────────────┤
│                                                        │
│  "Don't call us, we'll call you."                      │
│  (The Hollywood Principle)                             │
│                                                        │
│  TRADITIONAL:                                          │
│  OrderService says: "I need a PaymentProcessor,        │
│                      I will create one."               │
│                                                        │
│  IoC / DI:                                             │
│  OrderService says: "I need a PaymentProcessor to do   │
│                      my job. Someone please hand       │
│                      one to me."                       │
└────────────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.4 — How Spring Automates DI

In a real enterprise application, you have hundreds of services. Wiring them together manually is tedious:

```java
// Manual wiring (No Spring)
DatabaseConnection db = new DatabaseConnection("url", "user", "pass");
UserRepository repo = new UserRepository(db);
EmailService email = new EmailService("smtp.mail.com");
PaymentProcessor payment = new StripePaymentProcessor("api_key");

// This gets messy fast
OrderService orderService = new OrderService(repo, payment, email);
```

**Spring automates this entire process.** 
You simply tell Spring: "Here are my classes. Figure out the dependencies and wire them together for me."

### Spring Annotations

```java
@Component // Tells Spring: "Create an instance of this class and manage it"
public class StripePaymentProcessor implements PaymentProcessor { ... }

@Service // A specialization of @Component for business logic
public class OrderService {
    
    private final PaymentProcessor paymentProcessor;

    @Autowired // Tells Spring: "Inject the dependency here"
    public OrderService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```

When Spring starts, it:
1. Scans your code for `@Component`, `@Service`, `@Repository`.
2. Sees `StripePaymentProcessor` and creates an instance.
3. Sees `OrderService` and notices it needs a `PaymentProcessor`.
4. Takes the `StripePaymentProcessor` it just created and passes it into the `OrderService` constructor.

This process is called **Auto-wiring**.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.5 — Types of Dependency Injection

Spring supports three ways to inject dependencies.

### 1. Constructor Injection (The Best Way)

```java
@Service
public class OrderService {
    private final PaymentProcessor paymentProcessor; // Can be FINAL!

    @Autowired // (Optional in newer Spring versions if only 1 constructor exists)
    public OrderService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```
**Pros:** Dependencies are immutable (`final`). Fails at startup if a dependency is missing. Highly testable.

### 2. Setter Injection (Rarely Used)

```java
@Service
public class OrderService {
    private PaymentProcessor paymentProcessor; // Cannot be final

    @Autowired
    public void setPaymentProcessor(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```
**Pros:** Allows optional dependencies that can be changed at runtime.
**Cons:** The object can be instantiated in an invalid, incomplete state.

### 3. Field Injection (The Worst Way - Avoid!)

```java
@Service
public class OrderService {
    @Autowired // Spring uses Reflection to force-inject the private field
    private PaymentProcessor paymentProcessor; 
}
```
**Cons:** 
- Highly coupled to Spring. 
- You cannot instantiate this class in a unit test without using complex reflection utilities. 
- Fields cannot be `final`.
- Hides the "smell" of having too many dependencies (a constructor with 15 arguments is obviously bad; 15 field injections look fine).

> **🏭 PRODUCTION NOTE**
> **Always use Constructor Injection.** Field injection (`@Autowired` on a field) is considered an anti-pattern in modern Spring development. IntelliJ IDEA will even highlight it with a warning.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 1.6 — Interview Questions

1. What is Tight Coupling vs Loose Coupling?
2. Explain the Hollywood Principle.
3. What is Dependency Injection? How does it relate to IoC?
4. How do you implement Dependency Injection without using a framework like Spring?
5. What are the three types of Dependency Injection?
6. Why is Field Injection considered an anti-pattern?
7. Why is Constructor Injection the recommended approach?
8. What is the benefit of programming to an Interface instead of a Concrete Class in the context of DI?
9. What does the `@Autowired` annotation do?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

Inversion of Control (IoC) flips the traditional programming model: instead of the application calling the framework, the framework calls the application. Dependency Injection (DI) is the design pattern used to implement IoC, where objects do not create their own dependencies but receive them from the outside. This results in loosely coupled, highly testable code. Spring acts as an IoC Container, automatically instantiating classes (Components) and wiring them together via Constructor Injection. 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
