# JAVA BACKEND ENGINEER HANDBOOK

## Volume 4: Spring Core · IoC · DI · AOP · Proxies

**First Edition — 2026**

---

> *"The framework should be invisible. It should solve your problems without dictating your architecture."*
> — Rod Johnson (Creator of Spring)

---

## About This Volume

In Volume 1, you learned Java. In Volumes 2 and 3, you learned the Database and ORM. 

But modern enterprise applications are rarely built with just "plain Java." They are built using frameworks that handle the heavy lifting: object creation, configuration, transaction management, and security.

**Spring** is the undisputed king of Java frameworks. However, most developers treat it as magic. They sprinkle `@Autowired` and `@Transactional` on their code and hope for the best. 

This volume demystifies Spring. You will learn the core principles of Inversion of Control (IoC) and Dependency Injection (DI). You will look under the hood of the Spring Container (`ApplicationContext`), trace the exact lifecycle of a Spring Bean, and understand how Aspect-Oriented Programming (AOP) uses dynamic proxies to weave infrastructure code into your business logic. 

By the end of this volume, Spring will no longer be magic. It will be a transparent, predictable tool.

---

## Volume Structure

### Part I — The Core Principles

| Ch | Title | Difficulty |
|----|-------|-----------|
| 1 | Inversion of Control (IoC) and Dependency Injection (DI) | ★★☆☆☆ |
| 2 | The Spring Container: ApplicationContext vs BeanFactory | ★★★☆☆ |

### Part II — Bean Management

| Ch | Title | Difficulty |
|----|-------|-----------|
| 3 | The Bean Lifecycle and Scopes | ★★★★☆ |

### Part III — Advanced Architecture

| Ch | Title | Difficulty |
|----|-------|-----------|
| 4 | Aspect-Oriented Programming (AOP) and Proxies | ★★★★★ |
| 5 | Spring Internals: Bootstrapping and Reflection | ★★★★★ |

### Appendices

| Section | Content |
|---------|---------|
| A | Complete Spring Core Cheat Sheet |
| B | 100 Flashcards |
| C | 50 Self-Test Questions |
| D | Interview Preparation & Glossary |

---

## Conventions

Same as previous volumes:

> **💡 CORE INSIGHT** — Fundamental concepts.
> **⚠️ WARNING** — Common pitfalls.
> **🎯 INTERVIEW TIP** — Interview-specific advice.
> **🧠 MEMORY TRICK** — Mnemonics.
> **🏭 PRODUCTION NOTE** — Real-world considerations.

---

**Let us begin.**
