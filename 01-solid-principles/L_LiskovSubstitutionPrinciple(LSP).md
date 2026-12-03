# L: Liskov Substitution Principle (LSP)

> A **subclass must be substitutable for its parent class** without breaking the program's correctness. (Barbara Liskov, 1987)

## 1. Problem Statement
We model vehicles: `Car`, `Bicycle`, and later `Cart`, etc. `Vehicle` exposes `startEngine()`. A method accepts a `Vehicle` and calls it. How do we design the hierarchy so **any** `Vehicle` can be passed in safely, without surprises or special-casing?

## 2. Bad Implementation
`Bicycle` extends `Vehicle` but cannot honor `startEngine()`:

```java
class Vehicle {
    void startEngine() { System.out.println("Engine started"); }
}

class Car extends Vehicle {
    @Override void startEngine() { System.out.println("Car engine started"); }
}

class Bicycle extends Vehicle {
    @Override
    void startEngine() {
        throw new UnsupportedOperationException("Bicycle has no engine");
    }
}

class Garage {
    void run(Vehicle v) { v.startEngine(); }   // compiles fine...
}

new Garage().run(new Bicycle());               // ...crashes at runtime
```

**Why it's bad**
- `Bicycle` **breaks the contract** of `Vehicle`; it can't replace it.
- Every caller needs `try/catch` or `instanceof` checks → polymorphism is defeated.
- Any new non-engine vehicle (Cart, Skateboard) repeats the problem.
- The hierarchy doesn't match the real domain; it forces everyone to implement `startEngine()`.
- Throwing `UnsupportedOperationException` in an override is a classic LSP red flag.

## 3. Refactored Implementation
Split the hierarchy by capability; keep only truly common behavior in the base:

```java
abstract class Vehicle {
    abstract void move();
}

abstract class EngineVehicle extends Vehicle {
    abstract void startEngine();
}

abstract class NonEngineVehicle extends Vehicle { }

class Car extends EngineVehicle {
    void startEngine() { System.out.println("Car engine started"); }
    void move()        { System.out.println("Car is driving"); }
}

class Bicycle extends NonEngineVehicle {
    void move() { System.out.println("Bicycle is being pedaled"); }
}

class Garage {
    void go(Vehicle v) { v.move(); }                        // safe for ALL vehicles
    void ignite(EngineVehicle v) { v.startEngine(); }       // only where it makes sense
}
```

## 4. Class Diagram

**Before (violation)**
```mermaid
classDiagram
    class Vehicle { +startEngine() }
    class Car { +startEngine() }
    class Bicycle { +startEngine() throws Exception }
    Vehicle <|-- Car
    Vehicle <|-- Bicycle
```

**After (LSP)**
```mermaid
classDiagram
    class Vehicle { <<abstract>> +move() }
    class EngineVehicle { <<abstract>> +startEngine() }
    class NonEngineVehicle { <<abstract>> }
    class Car { +startEngine() +move() }
    class Bus
    class Bicycle { +move() }
    class Cart

    Vehicle <|-- EngineVehicle
    Vehicle <|-- NonEngineVehicle
    EngineVehicle <|-- Car
    EngineVehicle <|-- Bus
    NonEngineVehicle <|-- Bicycle
    NonEngineVehicle <|-- Cart
```

## 5. Real-World Use Case
**Payments / storage:** a `PaymentMethod` base with `refund()`. If `CashOnDelivery` can't refund and throws an exception, code processing `List<PaymentMethod>` breaks. Fix: separate `Refundable` (`CreditCard`, `UPI`) from non-refundable methods.

**Classic textbook case: `Square extends Rectangle`.** With mutable `setWidth/setHeight`, a `Square` changes both sides, so code assuming independent dimensions gives wrong results. A square *is-a* rectangle mathematically, but not *behaviorally*. Prefer a shared `Shape` interface instead.

**Java itself:** `List.of(...)` returns an immutable list whose `add()` throws, which is a well-known LSP compromise in the JDK.

## 6. Key Takeaways
- Test: *"Can I replace the parent with the child everywhere without callers noticing?"*
- A subclass must **not**: throw unexpected exceptions, require more than the parent (stronger preconditions), or promise less (weaker postconditions).
- Inheritance should model **behavioral IS-A**, not just "is related to".
- Fixes: restructure the hierarchy, split interfaces (ISP), or use **composition** instead of inheritance.
- Keeps **polymorphism** safe and callers free of `instanceof` checks.