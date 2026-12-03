# Coupling and Cohesion

> Two core measures of design quality. **Aim for LOW coupling and HIGH cohesion.**

> Note: your source lecture only touches on tight coupling (inheritance/abstraction). The rest below is standard LLD material added to complete the topic.

## Coupling: how much classes depend on each other

### Tight coupling (bad)
A class depends on **concrete** classes; changes ripple everywhere.
```java
class OrderService {
    private EmailSender sender = new EmailSender();   // hard-wired
    void placeOrder() { sender.send("Order placed"); }
}
```
Can't swap to SMS, can't unit test without sending real email.

### Loose coupling (good)
Depend on an **abstraction**, inject the implementation.
```java
interface Notifier { void send(String msg); }
class EmailNotifier implements Notifier { public void send(String m) {...} }
class SmsNotifier   implements Notifier { public void send(String m) {...} }

class OrderService {
    private final Notifier notifier;
    OrderService(Notifier notifier) { this.notifier = notifier; }   // dependency injection
    void placeOrder() { notifier.send("Order placed"); }
}
new OrderService(new SmsNotifier());   // swap freely
```
Same idea as the lecture: pass `Animal`, not `Dog` or `Cat`.

### How to reduce coupling
- Program to **interfaces / abstract types**, not concrete classes.
- **Dependency Injection** (constructor injection).
- Prefer **composition over inheritance**.
- Hide internals (encapsulation); follow the **Law of Demeter** (avoid `a.getB().getC().doX()`).
- Use patterns: Strategy, Observer, Factory.

## Cohesion: how focused a class is

### Low cohesion (bad): "God class"
```java
class Utility {
    void sendEmail() {}
    void calculateTax() {}
    void saveToDb() {}
    void formatDate() {}
}
```
### High cohesion (good): one clear responsibility
```java
class TaxCalculator { double calculate(double amount) {...} }
class EmailService  { void send(String to, String body) {...} }
class OrderRepository { void save(Order o) {...} }
```
High cohesion = easier to understand, test, reuse. It is the **Single Responsibility Principle (SRP)** in action.

## Comparison

| | Coupling | Cohesion |
|---|---|---|
| Scope | **Between** classes/modules | **Within** a class/module |
| Goal | Low | High |
| Bad symptom | Change in A breaks B, C, D | Class does unrelated things |
| Fix | Interfaces, DI, composition | Split by responsibility (SRP) |

## Connection to OOP pillars and relationships
- **Inheritance** → tightest coupling (child depends on parent internals).
- **Composition / association via interfaces** → looser coupling.
- **Abstraction & encapsulation** → reduce coupling.
- **Dependency** (method param) is weaker than **association** (field), which is weaker than **inheritance**.

## Interview Q&A
- **What is tight coupling? Give an example.** `new` of a concrete dependency inside a class.
- **How does DI help?** Dependencies are supplied from outside, so they can be swapped/mocked.
- **Coupling vs cohesion?** Between modules vs within a module.
- **Which principle relates to cohesion?** SRP. For coupling: DIP (Dependency Inversion), OCP.
- **Can you have zero coupling?** No; classes must collaborate. Aim for *minimal, well-defined* (through interfaces) coupling.