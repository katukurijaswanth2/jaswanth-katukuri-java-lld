# D: Dependency Inversion Principle (DIP)

> 1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
> 2. **Abstractions should not depend on details; details should depend on abstractions.**

## 1. Problem Statement
In an e-commerce system, `OrderService` must notify customers when an order is placed: by email today, maybe SMS or push tomorrow. How do we design it so the notification channel can be **swapped** without editing `OrderService`, and so we can **unit test** it without sending real messages?

## 2. Bad Implementation
`OrderService` creates its own concrete dependencies:

```java
class EmailNotifier {
    void sendEmail(String msg) { System.out.println("Email: " + msg); }
}

class OrderService {
    private final EmailNotifier notifier = new EmailNotifier();   // hard-wired

    void placeOrder(Order order) {
        // ... business logic
        notifier.sendEmail("Order placed");
    }
}
```

**Why it's bad**
- **Tight coupling** to `EmailNotifier`; switching to SMS means editing `OrderService` (also violates OCP).
- **Hard to test**: you can't inject a mock; real emails get sent (or you need hacks like PowerMock).
- Any change in the low-level class ripples up to the high-level business logic.
- Low flexibility and maintainability.

## 3. Refactored Implementation
Introduce an abstraction and **inject** it through the constructor:

```java
interface NotificationService {
    void send(String message);
}

class EmailNotifier implements NotificationService {
    public void send(String msg) { System.out.println("Email: " + msg); }
}

class SmsNotifier implements NotificationService {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}

class PushNotifier implements NotificationService {
    public void send(String msg) { System.out.println("Push: " + msg); }
}

class OrderService {
    private final NotificationService notifier;

    OrderService(NotificationService notifier) {      // constructor injection
        this.notifier = notifier;
    }

    void placeOrder(Order order) {
        // ... business logic
        notifier.send("Order placed");
    }
}

public class Main {
    public static void main(String[] args) {
        OrderService withEmail = new OrderService(new EmailNotifier());
        OrderService withSms   = new OrderService(new SmsNotifier());
        withEmail.placeOrder(new Order());
        withSms.placeOrder(new Order());
    }
}
```

**Testing becomes trivial**
```java
class FakeNotifier implements NotificationService {
    List<String> sent = new ArrayList<>();
    public void send(String m) { sent.add(m); }
}

FakeNotifier fake = new FakeNotifier();
new OrderService(fake).placeOrder(new Order());
assert fake.sent.contains("Order placed");
```
(or `Mockito.mock(NotificationService.class)`)

The same technique applies to loggers, payment gateways, repositories, inventory services.

## 4. Class Diagram

**Before (violation)**
```mermaid
classDiagram
    class OrderService { +placeOrder() }
    class EmailNotifier { +sendEmail() }
    OrderService --> EmailNotifier : creates / depends on concrete
```

**After (DIP)**
```mermaid
classDiagram
    class OrderService {
        -NotificationService notifier
        +OrderService(NotificationService)
        +placeOrder()
    }
    class NotificationService { <<interface>> +send(String) }
    class EmailNotifier { +send(String) }
    class SmsNotifier { +send(String) }
    class PushNotifier { +send(String) }

    OrderService --> NotificationService : depends on abstraction
    NotificationService <|.. EmailNotifier
    NotificationService <|.. SmsNotifier
    NotificationService <|.. PushNotifier
```
The dependency arrow is "inverted": the low-level notifiers now depend on (implement) the abstraction defined for the high-level module.

## 5. Real-World Use Case
- **Spring / Spring Boot:** `@Service` classes receive `@Autowired` interface dependencies (`PaymentGateway`, `UserRepository`). The IoC container injects the implementation.
- **Payment gateways:** `PaymentProcessor` depends on `PaymentGateway`; implementations for Stripe, Razorpay, PayPal.
- **Database access:** services depend on `Repository` interfaces; swap MySQL for an in-memory fake in tests.
- **Logging:** depend on an `slf4j` `Logger` interface, not a specific logging library.

## 6. Key Takeaways
- Smell: `new ConcreteClass()` inside business logic.
- **DIP** is the principle; **Dependency Injection** is the technique; an **IoC container** (Spring) automates it.
- Prefer **constructor injection** (explicit, supports `final` fields).
- Gains: loose coupling, high **testability**, flexibility, maintainability, scalability.
- Works hand-in-hand with OCP: new implementations plug in without touching existing code.
- Interview line: *"To make code testable I depend on interfaces and inject dependencies."*