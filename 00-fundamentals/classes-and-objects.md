# Classes and Objects (+ Constructors, `this`, Access Modifiers)

> OOP = organizing code into **objects** that model real-world entities, so a complex system becomes small, manageable, reusable pieces.

## 1. Class vs Object

| Class | Object |
|---|---|
| Blueprint / template | Concrete **instance** of the blueprint |
| Defines attributes (state) + methods (behavior) | Holds actual data for those attributes |

```java
public class Car {
    private String brand;      // attributes (state)
    private String color;

    public Car(String brand, String color) {   // constructor
        this.brand = brand;
        this.color = color;
    }

    public void start() { System.out.println(brand + " started"); }  // behavior
}

Car car1 = new Car("Hyundai", "Red");
Car car2 = new Car("Honda", "Black");
car1.start(); // Hyundai started
car2.start(); // Honda started  -> same method, different output (different data)
```

**Benefits:** modular, reusable, scalable.

---

## 2. Constructors

A constructor initializes an object and gives it a **valid state** right when it is created.

**Rules**
- Same name as the class.
- **No return type** (not even `void`).
- Invoked **automatically** on `new`.
- Can be **overloaded**.

### Types

**1. Default (no-arg) constructor**
- If you write *no* constructor, Java supplies one. Defaults: `int → 0`, `double → 0.0`, `boolean → false`, objects/String → `null`.
- If you write **any** constructor yourself, the compiler-provided default is **gone**. `new Movie()` then fails to compile unless you define a no-arg one.

**2. Custom default constructor**: you write the no-arg one with your own defaults.
```java
Movie() { this.title = "Untitled"; this.duration = 90; }
```

**3. Parameterized constructor**
```java
Movie(String title, int duration) {
    this.title = title;
    this.duration = duration;
}
Movie m = new Movie("Inception", 140);
```

**4. Copy constructor**: builds a *new* object from an existing one.
```java
Movie(Movie other) {
    this.title = other.title;
    this.duration = other.duration;
}
Movie copy = new Movie(original);   // independent object
```
```java
Movie copy = original;  // NOT a copy! both variables point to the SAME object
```
> Prefer a **deep copy**: copy each field; for mutable object fields, copy those too, so no reference is shared.

**5. Private constructor**: blocks `new` from outside. Used in **Singleton**.
```java
class Singleton {
    private static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```
(This basic version is not thread-safe; thread-safe versions come in the Singleton design-pattern section.)

### Constructor chaining
- `this(...)` → call another constructor of the **same** class.
- `super(...)` → call the **parent** constructor. Must be the first statement.

```java
Person(String name) { this(name, 0); }
Person(String name, int age) { this.name = name; this.age = age; }
```

### Interview Q&A: Constructors

| Question | Answer |
|---|---|
| Can a constructor be `private`? | Yes. Singleton, factory/utility classes. |
| Can it be `final`? | No. Constructors aren't inherited, so there's nothing to override. |
| Can it be `static`? | No. It belongs to an object being created, not to the class. (`getInstance()` is a static *method*, not a constructor.) |
| Can it be `abstract`? | No. It must be concrete, since it initializes an object. |
| Can it be `synchronized`? | No (compile error). The object isn't created yet, so there is no lock to take. Synchronize inside the body instead. |
| Can it be inherited? | No. A subclass calls it via `super(...)`. |
| Can it have `return`? | Yes, but only a bare `return;` to exit early, never a value. |
| What if I define any constructor? | The implicit default constructor disappears. |
| Order of constructor calls in inheritance? | **Parent first, then child.** |
| Does an interface have a constructor? | No. An abstract class does. |

Early-return example:
```java
Sample(int value) {
    if (value < 0) { System.out.println("Invalid"); return; } // exits constructor
    this.value = value;                                       // otherwise stays default 0
}
```

---

## 3. The `this` keyword

`this` = reference to the **current object**.

| Use | Example |
|---|---|
| Resolve ambiguity (field vs parameter) | `this.name = name;` |
| Constructor chaining | `this(name, 0);` |
| Return current object (**method chaining**, Builder pattern) | `return this;` |
| Pass current object to another method | `helper.process(this);` |
| Know "who called me" in an instance method | `System.out.println(this.name)` |

```java
class Person {
    String name;
    Person setName(String name) { this.name = name; return this; }
    Person display() { System.out.println(name); return this; }
}
new Person().setName("Bob").display();   // chaining
```

**Pros:** readability, chaining, passing the current object by reference.
**Cons:** **cannot be used in a `static` context** (static belongs to the class, not an instance); can confuse beginners.

---

## 4. Access Modifiers

Control **visibility** of classes, methods and variables.

| Modifier | Same class | Same package | Subclass (different package) | Everywhere |
|---|:-:|:-:|:-:|:-:|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ (via inheritance) | ❌ |
| default (no keyword) | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

Openness: `public > protected > default > private`.

**When to use**
- `public`: the API you want everyone to use.
- `protected`: controlled inheritance (children can extend, unrelated classes can't).
- default: package-internal helpers.
- `private`: internal state; the basis of encapsulation.

> A top-level class can only be `public` or default.

---

## Quick revision
- Class = blueprint, object = instance.
- Constructor: same name, no return type, auto-invoked, overloadable.
- Copy constructor ≠ `copy = original` (that copies the reference).
- `this` = current object; not allowed in static context.
- Parent constructor runs before child constructor.