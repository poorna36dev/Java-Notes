# Chapter 2: The Request Lifecycle & DispatcherServlet

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| | |
|---|---|
| **Learning Objectives** | Trace the exact path of an HTTP request through Tomcat, the Filter Chain, the DispatcherServlet, and the Controller |
| **Estimated Reading Time** | 45 minutes |
| **Difficulty** | ★★★★☆ |
| **Prerequisites** | Chapter 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.1 — Core Idea

When a client sends an HTTP GET request to `https://api.myapp.com/users/123`, how does Spring know which Java method to execute? How does it convert the HTTP byte stream into a Java `HttpServletRequest` object, pass it through security checks, and hand it to your `@RestController`?

Understanding the Request Lifecycle separates junior framework users from senior backend engineers who can debug complex routing, CORS, and security issues.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.2 — The Request Lifecycle Timeline

The journey of an HTTP request involves several layers before it ever touches your business logic.

```
┌────────────────────────────────────────────────────────┐
│               THE REQUEST LIFECYCLE                    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  Client (Browser / Postman)                            │
│    │                                                   │
│    ▼  HTTP Request (TCP/IP Bytes)                      │
│  [ Web Server (Tomcat) ]                               │
│    │  (Parses HTTP bytes into HttpServletRequest)      │
│    │                                                   │
│    ▼                                                   │
│  [ Filter Chain ]                                      │
│    │  (CORS Filter, Security Filter, Logging Filter)   │
│    │                                                   │
│    ▼                                                   │
│  [ DispatcherServlet ] (The Front Controller)          │
│    │  (Consults HandlerMapping to find the right path) │
│    │                                                   │
│    ▼                                                   │
│  [ HandlerInterceptor ] (PreHandle)                    │
│    │                                                   │
│    ▼                                                   │
│  [ HttpMessageConverter ] (Jackson)                    │
│    │  (Converts JSON payload to Java Object)           │
│    │                                                   │
│    ▼                                                   │
│  [ Controller (@RestController) ]                      │
│       (Executes your code)                             │
└────────────────────────────────────────────────────────┘
```

Let's break down the critical components.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.3 — Tomcat and the Servlet API

Spring does not speak raw TCP/IP. It relies on the web server (Tomcat) to handle the low-level network protocols.

When bytes arrive on port 8080, Tomcat parses the HTTP headers and body and creates two Java objects defined by the standard Java Servlet API:
1. `HttpServletRequest` (Contains headers, path, parameters, body)
2. `HttpServletResponse` (Empty object for you to fill with data)

Tomcat then passes these two objects to your Spring application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.4 — The Filter Chain

Before the request reaches Spring MVC, it passes through the **Filter Chain**. 

Filters are highly low-level. They intercept the raw `HttpServletRequest` before any routing happens. 

**What happens in the Filter Chain?**
- **CORS Filter:** Checks `Origin` headers to see if the browser is allowed to make this request. Rejects it immediately if not.
- **Spring Security Filter Chain:** Reads the `Authorization: Bearer <token>` header, validates the JWT, and establishes the security context. If unauthorized, returns HTTP 401.

> **💡 CORE INSIGHT**
> If your API is returning a 401 Unauthorized or a CORS error, the request **never even reached your Controller**. It was blocked in the Filter Chain. Debugging your Controller code is useless; you must debug your Filter configuration.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.5 — The DispatcherServlet (Front Controller)

Once past the filters, the request enters Spring MVC. The entry point is a massive, central servlet called the `DispatcherServlet`.

The `DispatcherServlet` implements the **Front Controller** design pattern. Instead of having a separate servlet for every URL (e.g., `UserServlet`, `OrderServlet`), Spring channels *all* requests through this single servlet.

**The DispatcherServlet's Job:**
1. **Receive:** Gets the `HttpServletRequest`.
2. **Consult HandlerMapping:** Looks at the URL path (e.g., `GET /users/123`). It asks an internal component called the `HandlerMapping` (which scanned your `@RestController` annotations at startup) to find which Java method matches this path.
3. **Adapt:** It uses a `HandlerAdapter` to figure out how to invoke your specific method (handling argument resolution, like extracting `@PathVariable` or `@RequestBody`).
4. **Invoke:** Calls your Controller method.
5. **Return:** Takes the result from your method, converts it to JSON (via Jackson), and writes it to the `HttpServletResponse`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.6 — Interceptors vs Filters

Spring provides another interception mechanism called `HandlerInterceptor`.

| Feature | Filter | Interceptor |
|---------|--------|-------------|
| **Scope** | Part of Tomcat/Servlet API. | Part of Spring MVC. |
| **Execution** | Runs BEFORE the DispatcherServlet. | Runs AFTER the DispatcherServlet, right before the Controller. |
| **Context** | Has no idea which Controller method will execute. | Knows exactly which Controller method (`HandlerMethod`) is about to execute. |
| **Use Case** | CORS, Security, global logging. | Tenant routing, modifying model data, checking method-level custom annotations. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 2.7 — Interview Questions

1. Explain the lifecycle of an HTTP request in a Spring Boot application.
2. What is the role of the embedded Tomcat server?
3. What is a Filter? Name two things typically handled in the Filter Chain.
4. What is the DispatcherServlet? What design pattern does it implement?
5. How does the DispatcherServlet know which Controller method to execute? (HandlerMapping).
6. Explain the difference between a Filter and a Spring HandlerInterceptor.
7. If your request is returning a CORS error, did the code in your `@RestController` execute?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Chapter Summary

The HTTP request lifecycle begins when the embedded Tomcat server parses raw TCP network bytes into standard `HttpServletRequest` objects. These objects flow through a Filter Chain (handling CORS and Security) before reaching the `DispatcherServlet`. Acting as a Front Controller, the DispatcherServlet consults its `HandlerMapping` to resolve the request URL to a specific Java method. It then uses message converters to transform the request body into Java objects, invokes the Controller method, and converts the returned object back into a JSON HTTP response.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
