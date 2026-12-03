# Polymorphism

> *Poly* = many, *morph* = forms. **One operation behaves differently in different situations.**

Benefits: flexibility, reusability, cleaner and extensible code.

| | Compile-time | Runtime |
|---|---|---|
| Also called | Method **overloading** | Method **overriding** |
| Resolved by | Compiler | JVM (dynamic dispatch), based on the **actual object type** |
| Needs inheritance? | No | Yes |

---

## 1. Compile-time polymorphism: Method Overloading

Same method name, **different parameter list** (different **number**, **type**, or **order** of parameters) in the **same class**.

```java
class Vehicle {
    void start(String name)            { System.out.println(name + " starts"); }
    void start(String name, int speed) { System.out.println(name + " at " + speed); }
    void start(int id)                 { System.out.println("ID " + id); }
}
```

**Rules**
- Parameter lists must differ. Changing **only the return type is NOT overloading** (compile error).
- Constructors can be overloaded too.
- Resolved at compile time.

**Why:** avoids names like `startWithId()`, `startWithSpeed()`; code is cleaner and more readable.

> Memory trick: **Over**loading is like loading a truck with more things of the *same name*; each must be uniquely identifiable by its arguments.

---

## 2. Runtime polymorphism: Method Overriding

A subclass provides **its own implementation** of a method already defined in the parent.

```java
class Vehicle {
    void start() { System.out.println("Vehicle starting"); }
}
class Car extends Vehicle {
    @Override
    void start() { System.out.println("Starting a car"); }
}
class Bike extends Vehicle {
    @Override
    void start() { System.out.println("Starting a bike"); }
}

Vehicle v = new Car();   // reference type = Vehicle, object type = Car
v.start();               // "Starting a car"  -> decided at RUNTIME
```

**Rules**
- Same name, same parameters, compatible return type.
- Access cannot be **more restrictive** than the parent's.
- `static`, `final`, `private` methods cannot be overridden.
- Use `@Override` so the compiler checks you.
- If not overridden, the parent's version runs.

### The power: one loop, many behaviors
```java
List<Vehicle> vehicles = List.of(new Car(), new Bike(), new Truck());
for (Vehicle v : vehicles) v.start();   // each runs its own start()
```
Add a `Bus` tomorrow and this code **doesn't change** (Open/Closed Principle).

Works the same with interfaces:
```java
interface Vehicle { void start(); }
class Car implements Vehicle { public void start() { /* ... */ } }
```

## Advantages
- **Reusability**: one call site handles all subtypes.
- **Flexibility**: the object can be swapped at runtime.
- **Extensibility**: new subclasses plug in without edits.

## Disadvantages
- Slightly harder to follow (more classes, indirection).
- Tiny runtime overhead from dynamic dispatch (negligible).

## Interview Q&A
- **Types of polymorphism?** Compile-time (overloading), runtime (overriding).
- **Overloading vs overriding?** Same class + different params + compile-time **vs** parent/child + same signature + runtime.
- **Can we override a static method?** No. It is *hidden*, not overridden.
- **Can a constructor be overridden?** No.
- **What decides which overridden method runs?** The actual object type, not the reference type.