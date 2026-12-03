# Composition

> **Strong whole-part (HAS-A) relationship with full ownership.** The part's lifecycle is **bound to the whole**: if the whole is destroyed, the parts are destroyed too.

Examples: `House` has `Room`s, `Human` has `Heart`, `Car` has `Engine`, `Order` has `OrderItem`s.

```java
class Room {
    private final String name;
    Room(String name) { this.name = name; }
}

class House {
    private final List<Room> rooms = new ArrayList<>();

    House() {
        rooms.add(new Room("Bedroom"));      // parts created INSIDE the whole
        rooms.add(new Room("Kitchen"));
    }
}

House h = new House();
h = null;   // rooms become unreachable too; they have no life of their own
```

**Key marker:** the whole **creates** the parts (`new` inside), never exposes them for sharing, and nobody else holds a reference.

**UML:** filled (black) diamond on the whole side: `House ◆──── Room`.

## Composition vs Aggregation
| | Composition | Aggregation |
|---|---|---|
| Ownership | Strong | Weak |
| Part exists alone? | ❌ | ✅ |
| Creation | Inside whole | Outside, injected |
| Example | House-Room | Team-Player |

## Composition vs Inheritance
**"Favor composition over inheritance."**

```java
// Instead of: class Car extends Engine   (a car is NOT an engine)
class Engine { void start() { System.out.println("Engine on"); } }
class Car {
    private final Engine engine = new Engine();     // composition
    void start() { engine.start(); }                // delegation
}
```
Why composition is often better:
- **Loose coupling**: no fragile parent-child dependency.
- **Flexibility**: swap behavior at runtime (e.g. inject a different `Engine`/strategy). Foundation of Strategy, Decorator patterns.
- Avoids deep hierarchies and the diamond problem.
- Better testability.

Use inheritance only for a genuine IS-A relationship.

> **Interview tip:** you rarely need to draw aggregation/composition diamonds. Know the *idea* (lifecycle dependence) and prefer composition/association in design.

See also: [aggregation](../aggregation/README.md), [association](../association/README.md), [coupling-and-cohesion](../coupling-and-cohesion/README.md)