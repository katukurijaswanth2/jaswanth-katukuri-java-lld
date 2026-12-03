# DRY, KISS and YAGNI (Bonus)

Supporting principles that work **together with SOLID**. Good to know, but rarely deep interview topics. **Remember SOLID first.**

> Workflow: **YAGNI** (what to build) → **KISS** (simplest plan) → implement with **SOLID** + design patterns.

---

# DRY: Don't Repeat Yourself

> Every piece of logic/knowledge should have a **single source of truth**.

## 1. Problem Statement
`SubmitButton` and `CancelButton` both need the same animation and graphics rendering. Magic values like the API base URL are also copy-pasted across the codebase. How do we avoid duplication so a fix or change happens in only one place?

## 2. Bad Implementation
```java
class SubmitButton {
    void renderAnimation() { /* 20 lines of animation */ }
    void onClick() { /* submit */ }
}
class CancelButton {
    void renderAnimation() { /* same 20 lines duplicated */ }
    void onClick() { /* cancel */ }
}

String url1 = "https://example.com/api/users";
String url2 = "https://example.com/api/orders";   // rename the company -> edit everywhere
```
**Why it's bad:** a bug fix must be repeated in every copy; copies drift apart; more code to read and maintain.

## 3. Refactored Implementation
```java
abstract class Button {
    void renderAnimation() { /* shared, written once */ }
    void renderGraphics()  { /* shared */ }
    abstract void onClick();
}
class SubmitButton extends Button { void onClick() { /* submit */ } }
class CancelButton extends Button { void onClick() { /* cancel */ } }

final class ApiConfig {
    static final String BASE_URL = "https://example.com/api";
}
String url1 = ApiConfig.BASE_URL + "/users";
String url2 = ApiConfig.BASE_URL + "/orders";

// Utility extraction
static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

## 4. Class Diagram
```mermaid
classDiagram
    class Button {
        <<abstract>>
        +renderAnimation()
        +renderGraphics()
        +onClick()*
    }
    class SubmitButton { +onClick() }
    class CancelButton { +onClick() }
    Button <|-- SubmitButton
    Button <|-- CancelButton
```

## 5. Real-World Use Case
Shared validation library across microservices, a common `DateUtils`, centralized config/constants, a base `Controller` with common error handling, reusable UI components.

## 6. Key Takeaways
- Fix a bug **once**, fixed everywhere; more consistent and testable.
- Tools: methods, inheritance/composition, constants, shared libraries.
- **Pitfall:** over-abstraction. Code that merely *looks* similar but changes for different reasons shouldn't be merged.
- Large legacy refactors for DRY can take a very long time, so design it in early.

---

# KISS: Keep It Simple, Stupid

> Prefer the **simplest solution** that works: simple **for others to read**, not just for you.

## 1. Problem Statement
Compute an order's final price (subtotal + tax) in a way that teammates can read, debug and modify quickly, without over-engineering.

## 2. Bad Implementation
```java
double calc(List<Item> items) {
    return items.stream().mapToDouble(i -> i.p * i.q).sum() * 1.18;   // cryptic names, magic number, 3 steps in 1
}
```
Also bad: wrapping a dog-only business in `Animal → Mammal → Dog` "just in case", or writing a convoluted factorial.

## 3. Refactored Implementation
```java
private static final double TAX_RATE = 0.18;

double calculateSubtotal(List<Item> items) {
    double subtotal = 0;
    for (Item item : items) subtotal += item.getPrice() * item.getQuantity();
    return subtotal;
}

double calculateTotal(List<Item> items) {
    double subtotal = calculateSubtotal(items);
    double tax = subtotal * TAX_RATE;
    return subtotal + tax;
}
```
Clear names (`subtotal`, `tax`), small methods, named constant. If pricing rules vary, evolve to a `PricingStrategy` **when needed**.

## 4. Class Diagram
```mermaid
classDiagram
    class OrderPriceCalculator {
        -double TAX_RATE
        +calculateSubtotal(List~Item~) double
        +calculateTotal(List~Item~) double
    }
    class Item {
        +getPrice() double
        +getQuantity() int
    }
    OrderPriceCalculator --> Item
```

## 5. Real-World Use Case
Readable service methods that a new teammate can understand in minutes; choosing a plain `ArrayList` + loop over a custom data structure when it's enough; code reviews that reject "clever" one-liners.

## 6. Key Takeaways
- Break problems into small, named steps; use clear names (`totalPrice` not `x`).
- Avoid over-engineering; add abstraction when the business actually needs it.
- Benefits: readability, faster debugging, easier collaboration, lower maintenance cost.
- **Pitfall:** over-simplifying into rigid code. In an LLD interview, code must still be **clean, clear and modular**, not hacky.

---

# YAGNI: You Aren't Gonna Need It

> Implement only what the **current requirement** asks for. No speculative features.

## 1. Problem Statement
Requirement: build a payment processor supporting **debit card and credit card only**. How do we deliver exactly that, without wasting time on features nobody asked for?

## 2. Bad Implementation
```java
class PaymentProcessor {
    void pay(String type, double amount) {
        switch (type) {
            case "DEBIT"  -> { /* ... */ }
            case "CREDIT" -> { /* ... */ }
            case "PAYPAL" -> { /* not requested */ }
            case "CRYPTO" -> { /* not requested */ }
            case "UPI"    -> { /* not requested */ }
        }
    }
}
```
**Why it's bad:** extra untested code, more bugs and maintenance, wasted time (in interviews **time is the main currency** and unrequested features earn no points).

## 3. Refactored Implementation
```java
interface PaymentMethod { void pay(double amount); }

class DebitCardPayment implements PaymentMethod {
    public void pay(double amount) { System.out.println("Debit card: " + amount); }
}
class CreditCardPayment implements PaymentMethod {
    public void pay(double amount) { System.out.println("Credit card: " + amount); }
}
// PayPal / Crypto: mention verbally if relevant; do NOT write them.
```
A small `PaymentMethod` interface is **good design**, not speculation; it just keeps the door open.

## 4. Class Diagram
```mermaid
classDiagram
    class PaymentMethod { <<interface>> +pay(double) }
    class DebitCardPayment { +pay(double) }
    class CreditCardPayment { +pay(double) }
    PaymentMethod <|.. DebitCardPayment
    PaymentMethod <|.. CreditCardPayment
```

## 5. Real-World Use Case
MVP/startup development: ship login + checkout first; add wishlists or multi-currency when users actually need them. In interviews: implement exactly the stated requirements and *say* how you'd extend.

## 6. Key Takeaways
- Pipeline: **Requirements (YAGNI) → simplest plan (KISS) → implement with SOLID + patterns**.
- Less code = fewer bugs, less maintenance, faster delivery.
- **Pitfall:** YAGNI is not an excuse to hard-code everything or ignore architecture. Keep sensible seams (interfaces) but don't build unused features.

---

## Quick Comparison

| Principle | Focus | Prevents |
|---|---|---|
| **DRY** | Duplication | Inconsistent copies, repeated fixes |
| **KISS** | Simplicity & clarity | Over-complicated logic/design |
| **YAGNI** | Scope | Unneeded features, wasted time |
| **SOLID** | Structure | Rigid, fragile, tightly coupled design |