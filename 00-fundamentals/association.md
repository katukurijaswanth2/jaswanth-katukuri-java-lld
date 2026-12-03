# Association (HAS-A / USES-A)

> One class **knows about / holds a reference to** another. Both objects have **independent lifecycles**. No ownership is implied.

Examples: a `Person` **has/owns/uses** a `Car`; a `Student` knows a `Teacher`.

```java
class Car {
    String model;
    Car(String model) { this.model = model; }
}

class Person {
    private String name;
    private Car car;                      // association (field reference)

    Person(String name, Car car) {        // car created OUTSIDE and passed in
        this.name = name;
        this.car = car;
    }
}

Car c = new Car("i20");
Person p = new Person("Aman", c);
// If p is garbage collected, c still exists (and vice versa).
```

**UML:** plain line (solid arrow `──▶` when directional): `Person ──▶ Car`.

## Multiplicity
- One-to-one: Person ↔ Passport
- One-to-many: Teacher → Students (`List<Student>`)
- Many-to-many: Students ↔ Courses

## Association vs Dependency
| Association | Dependency |
|---|---|
| Long-term (stored as a **field**) | Short-term (method **parameter / local variable**) |
| "has a" | "uses temporarily" |

```java
class Document {
    void print(Printer printer) { printer.print(this); }  // dependency: not stored
}
```

## Association vs Aggregation vs Composition

| | Association | Aggregation | Composition |
|---|---|---|---|
| Meaning | knows / uses | has-a (whole-part), weak | owns (whole-part), strong |
| Lifecycle | Independent | Independent | Part dies with whole |
| Example | Person–Car | Team–Player | House–Room |

> **Interview/LLD tip:** distinguishing aggregation vs composition is rarely needed. When in doubt, model a "has-a" relationship as a plain **association** and focus on writing the right classes, attributes and methods.

## Quick relationship cheat sheet
| Relationship | Meaning | UML |
|---|---|---|
| Inheritance | IS-A (`extends`) | solid line, hollow triangle |
| Realization | implements interface | dashed line, hollow triangle |
| Association | HAS-A | solid line / arrow |
| Dependency | temporary USES | dashed arrow |
| Aggregation | weak whole-part | hollow diamond |
| Composition | strong whole-part | filled diamond |

See also: [aggregation](../aggregation/README.md), [composition](../composition/README.md)