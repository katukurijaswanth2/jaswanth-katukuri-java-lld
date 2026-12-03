# O: Open/Closed Principle (OCP)

> Classes should be **open for extension** but **closed for modification**.

## 1. Problem Statement
We need to compute the area of different shapes (circle, rectangle, and later triangle, etc.). How do we support **new shapes** without editing the code that already works and is already tested?

## 2. Bad Implementation
An `if-else` chain that must be edited for every new shape:

```java
class AreaCalculator {
    double calculateArea(Object shape) {
        if (shape instanceof Circle c) {
            return Math.PI * c.radius * c.radius;
        } else if (shape instanceof Rectangle r) {
            return r.width * r.height;
        }
        // New requirement: Triangle -> must MODIFY this method
        throw new IllegalArgumentException("Unknown shape");
    }
}
```

**Why it's bad**
- Each new shape = **modifying existing, tested code** → risk of regressions.
- Existing unit tests must be re-validated; full pipelines (integration, system, regression) can take hours.
- Reviewers are reluctant to approve PRs that change stable code.
- Tight coupling between the calculator and every shape.

## 3. Refactored Implementation
Depend on an abstraction; add new shapes as **new classes**:

```java
interface Shape {
    double calculateArea();
}

class Circle implements Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    public double calculateArea() { return Math.PI * radius * radius; }
}

class Rectangle implements Shape {
    private final double width, height;
    Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double calculateArea() { return width * height; }
}

// New requirement: just ADD a class. No existing file changes.
class Triangle implements Shape {
    private final double base, height;
    Triangle(double base, double height) { this.base = base; this.height = height; }
    public double calculateArea() { return 0.5 * base * height; }
}

class AreaCalculator {
    double totalArea(List<Shape> shapes) {
        return shapes.stream().mapToDouble(Shape::calculateArea).sum();
    }
}
```

**Going further (Strategy pattern):** if the *way* a value is computed changes (pricing, discounts, area formulas), inject a strategy:
```java
interface PricingStrategy { double apply(double base); }
class Checkout {
    private final PricingStrategy strategy;
    Checkout(PricingStrategy strategy) { this.strategy = strategy; }
    double total(double base) { return strategy.apply(base); }
}
```

## 4. Class Diagram

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +calculateArea() double
    }
    class Circle { +calculateArea() double }
    class Rectangle { +calculateArea() double }
    class Triangle { +calculateArea() double }
    class AreaCalculator { +totalArea(List~Shape~) double }

    Shape <|.. Circle
    Shape <|.. Rectangle
    Shape <|.. Triangle
    AreaCalculator --> Shape : uses
```

## 5. Real-World Use Case
**Payment / discount / notification systems.** An e-commerce site supports Credit Card and UPI today; tomorrow it needs Wallet and Crypto.

```java
interface PaymentMethod { void pay(double amount); }
class CreditCardPayment implements PaymentMethod { public void pay(double a) { } }
class UpiPayment        implements PaymentMethod { public void pay(double a) { } }
class WalletPayment     implements PaymentMethod { public void pay(double a) { } } // added later
```
`CheckoutService` never changes. The same idea appears in plugin architectures, Java's `Comparator`, servlet filters, and Spring `HandlerInterceptor`s.

## 6. Key Takeaways
- Smell: a growing `if-else` / `switch` on **type** or **enum**.
- Achieved through **abstraction + polymorphism** (interfaces/abstract classes) and patterns like **Strategy, Decorator, Factory**.
- New behavior = **new class**, old code and old tests stay untouched.
- "Closed" is aspirational: you can't predict every change. Design for the *likely* ones.
- Don't create abstractions for changes that will never come (see YAGNI).