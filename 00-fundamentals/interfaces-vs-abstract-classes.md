# Interfaces vs Abstract Classes

## Interface: a **contract** (what a class can do)
```java
interface Animal {
    void makeSound();
    void sleep();
}
class Dog implements Animal {
    public void makeSound() { System.out.println("Woof"); }
    public void sleep()     { System.out.println("Dog sleeps"); }
}
```
- Methods are implicitly `public abstract` (pre-Java 8 style).
- Fields are implicitly `public static final` (**constants**).
- **No constructors**, **no instance state**.
- A class can implement **many** interfaces.
- Since **Java 8**: `default` and `static` methods. Since **Java 9**: `private` methods.

## Abstract class: a **partial blueprint** (what a class is, plus shared code)
```java
abstract class Animal {
    protected String name;
    Animal(String name) { this.name = name; }
    abstract void makeSound();
    void sleep() { System.out.println(name + " sleeps"); }
}
```

## Comparison

| Feature | Abstract class | Interface |
|---|---|---|
| Purpose | Share **common functionality/state** | Define a **contract/behavior** |
| Instantiate? | No | No |
| Methods | Abstract + concrete | Abstract + `default` + `static` + `private` |
| Fields | Any (final/non-final, static/non-static) | Only `public static final` constants |
| Constructors | ✅ | ❌ |
| Access modifiers on members | Any | Public (private for helper methods) |
| Inheritance | **Single** (`extends` one) | **Multiple** (`implements` many) |
| Holds state | ✅ | ❌ |
| Relationship | IS-A (strong, shared base) | CAN-DO / behaves-as |

## When to use which

**Use an interface when**
- You only need to define a behavior contract, no implementation.
- You need **multiple inheritance** of type.
- Unrelated classes should share a capability (`Comparable`, `Flyable`, `Serializable`).

**Use an abstract class when**
- You want to share **code or state** (fields, constructor logic) among closely related classes.
- You want a template with some fixed logic and some steps left to children (Template Method).
- You need non-public members or non-constant fields.

**Combine them:** an abstract class can implement an interface and provide default behavior, so subclasses inherit it:
```java
interface Pet { void play(); }
abstract class Animal implements Pet {
    public void play() { System.out.println("Playing"); }   // everyone inherits this
}
class Dog extends Animal {}
```

---

## Default methods (Java 8)

```java
interface Animal {
    void makeSound();
    default void sleep() { System.out.println("Sleeping"); }   // has a body
}
```
**Why they exist:** **backward compatibility**. Add a new method to a widely implemented interface without breaking every existing implementing class, while keeping multiple-inheritance flexibility.

**Abstract vs default method**
| Abstract | Default |
|---|---|
| No body | Has body |
| Must be implemented | Optional to override |

### Diamond problem with interfaces
```java
interface A { default void hello() { System.out.println("A"); } }
interface B { default void hello() { System.out.println("B"); } }

class C implements A, B {
    @Override
    public void hello() {
        A.super.hello();   // explicitly pick one (or write your own logic)
    }
}
```
If two interfaces have a default method with the **same signature**, the class **must override** it.

### Resolution rule: class wins
If a class inherits a method from a **superclass** and a **default method** with same signature from an interface, the **superclass method takes priority**.
```java
class Mammal { public void sound() { System.out.println("Mammal sound"); } }
interface Animal { default void sound() { System.out.println("Animal sound"); } }
class Dog extends Mammal implements Animal {}
new Dog().sound();   // "Mammal sound"
```

### Limitations of default methods
- **Cannot access instance variables** of the implementing class (interfaces are stateless).
- Cannot use `super` to reach a parent class (only `Interface.super.method()`).
- A class overriding a default method must provide a concrete body (it cannot turn it back into an abstract method).
- Interfaces still have no constructors/fields (only constants).

## Interview Q&A

| Question | Answer |
|---|---|
| Difference between abstract class and interface? | Abstract class shares common functionality/state; interface defines a contract. Single vs multiple inheritance. |
| Why can't interfaces have constructors? | They don't hold state, only define behavior. |
| Can an abstract class implement an interface? | Yes, and may leave methods unimplemented. |
| Why can't we instantiate an abstract class? | It's an incomplete blueprint; `abstract` forbids it even without abstract methods. |
| Can a class implement an interface without overriding a default method? | Yes. It inherits the default. |
| Two interfaces with same default method? | Must override and resolve explicitly (`A.super.m()`). |
| Superclass method vs interface default, same signature? | Superclass wins. |
| Can default methods access instance variables? | No. Interfaces are stateless. |
| Why default methods when abstract classes exist? | Backward compatibility *and* keeping multiple inheritance. |
| Can abstract class have constructor if it can't be instantiated? | Yes, used via `super(...)` to init shared fields. |
| Can interface have `private` methods? | Yes (Java 9+), for sharing code between default methods. |
| When NOT to use an interface? | When you need shared mutable state/common implementation for related classes. |

## Rule of thumb
> **Interface** = *capability* (`Flyable`, `Comparable`). **Abstract class** = *base identity with shared code* (`Animal`, `Vehicle`).
> In interviews, default to **interfaces** for contracts and add an abstract base class only when real shared code/state exists.