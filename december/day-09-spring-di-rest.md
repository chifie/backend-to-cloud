# Day 9 — Spring Boot DI + First REST Controller
**Date:** Thursday, 10 Dec 2026 (Week 2 · Docker and Spring Boot)
**Status:** Theory done · Lab pending

## Beans and the IoC container
- **Bean** = an object that Spring creates and manages.
- **IoC container (ApplicationContext)** = the "box" holding all beans. *Inversion of Control*: Spring creates objects, not me.
- **Dependency** = something a class needs (controller needs a service, service needs a repository).
- **Dependency Injection (DI)** = Spring hands a class its dependencies, usually through the constructor. I never write `new PaymentService()`.

## Annotations that make a bean
| Annotation | Use on | Example |
|---|---|---|
| `@Component` | General helper class | `ReferenceGenerator` |
| `@Service` | Business logic | `PaymentService` |
| `@Repository` | Database access | `PaymentRepository` |
| `@RestController` | HTTP endpoints | `PaymentController` |
| `@Configuration` + `@Bean` | Objects from libraries I can't annotate | `RestClient`, `HttpClient` |

All of them are really `@Component`; the name tells which layer the class belongs to.

## Constructor injection (the right way)
```java
@RestController
public class PaymentController {
    private final PaymentService service;

    public PaymentController(PaymentService service) { // Spring passes the bean in
        this.service = service;
    }
}
```
- `final` field + constructor. One constructor → no `@Autowired` needed.
- Avoid `@Autowired` on fields: hides dependencies, harder to unit test.
- Beans are **singletons** (one shared object) → never store per-request data in a field.
- `@ComponentScan` only finds classes inside `tz.pamojapesa.payments` and its sub-packages.
- Fintech reason: I can swap `MpesaGateway` for a `FakeGateway` in tests without touching the controller.

## REST controllers
Request path: client (curl / app / USSD gateway) → `PaymentController` → `PaymentService` → storage (`Map` today, PostgreSQL later).

| Annotation | What it does |
|---|---|
| `@RestController` | Returns data (JSON), not HTML |
| `@RequestMapping("/api/payments")` | Base path for the class |
| `@GetMapping` | Handles GET (read) |
| `@GetMapping("/{id}")` + `@PathVariable` | Reads a value from the URL |
| `@PostMapping` + `@RequestBody` | Reads JSON from the request body |
| `ResponseEntity<T>` | Lets me choose the status code |

**Records as DTOs** (Jackson converts them to/from JSON automatically):
```java
public record CreatePaymentRequest(String phone, BigDecimal amount) {}
public record Payment(long id, String phone, BigDecimal amount, String status) {}
```

## Status codes
| Code | When |
|---|---|
| 200 OK | GET found the item |
| 201 Created | POST created something |
| 400 Bad Request | Bad data (negative/missing amount) |
| 404 Not Found | Item doesn't exist |
| 415 Unsupported Media Type | Forgot `Content-Type: application/json` |
| 500 Internal Server Error | Bug / unhandled exception |

**Money rule:** always `BigDecimal`, never `double` (`0.1 + 0.2 = 0.30000000000000004`).

## Lab: payments API
Package: `tz.pamojapesa.payments.payment`
Files: `CreatePaymentRequest.java`, `Payment.java`, `PaymentService.java` (`@Service`, `ConcurrentHashMap` + `AtomicLong`), `PaymentController.java` (`@RestController`).

```bash
curl http://localhost:8080/api/payments
curl -i -X POST http://localhost:8080/api/payments -H "Content-Type: application/json" -d '{"phone":"255617000000","amount":5000.00}'
curl -i http://localhost:8080/api/payments/1
curl -i http://localhost:8080/api/payments/999
```

## Break it on purpose
| Break | Result | Lesson |
|---|---|---|
| Remove `@Service` | App fails: "required a bean of type PaymentService that could not be found" | Only annotated classes become beans |
| Controller outside main package | Every URL → 404 | Component scan stays inside the main package |
| POST without Content-Type | 415 | Server must know the body is JSON |
| `"amount":"abc"` | 400 | JSON can't become `BigDecimal` |
| Restart app | Data gone (`[]`) | In-memory isn't storage → need a database |

## Problems I hit and fixes
- `release version 25 not supported` / `javac: command not found` → Fedora had only the Java runtime; installed the JDK: `sudo dnf install -y java-25-openjdk-devel`.

## Connection to work
Every Pamoja Pesa integration (channel → middleware REST with token auth) is a controller → service → client chain like this. DI is what lets us test it with fake gateways.
