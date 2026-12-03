# Abstraction

> Expose only the **essential details (WHAT)** and hide the **implementation (HOW)**.

Car analogy: you use the accelerator, brake and steering wheel; you don't need to know how the engine works.

In Java, abstraction is achieved with **abstract classes** and **interfaces**.

## Problem without abstraction
```java
class Dog { void makeSound() {...} void sleep() { /* same code */ } }
class Cat { void makeSound() {...} void sleep() { /* same code */ } }
```
Duplicate `sleep()` → violates **DRY** (Don't Repeat Yourself), no common type, tight coupling to `Dog`/`Cat`.

## What abstraction gives
- **Common structure** (every animal has a sound and sleeps).
- **Less duplication** via shared concrete methods.
- **Loose coupling**: code depends on `Animal`, not `Dog`/`Cat`.
- **Polymorphism** support.
- **Security**: hide internals/secrets from children, expose in a controlled way.

## Abstract class

```java
abstract class Animal {
    protected String name;

    Animal(String name) { this.name = name; }   // constructors allowed

    abstract void makeSound();                   // child MUST implement

    void sleep() {                               // shared concrete logic
        System.out.println(name + " sleeps");
    }
}

class Dog extends Animal {
    Dog(String name) { super(name); }
    @Override void makeSound() { System.out.println("Woof"); }
}

Animal a = new Dog("Tommy");   // OK
// new Animal("x");            // compile error: cannot instantiate
```

**Facts**
- Declared with `abstract`; **cannot be instantiated**.
- Can have **abstract + concrete** methods, fields (any type), constructors, any access modifiers.
- A child must implement all abstract methods, otherwise the child must also be `abstract`.
- An abstract class may have **zero** abstract methods. It is marked abstract purely to stop instantiation (a generic `Animal` shouldn't exist on its own).

## Why can't we instantiate an abstract class?
It is an **incomplete blueprint**. Even when it has no abstract methods, `abstract` states the author's intent: "only create concrete subtypes".

## Pitfall: Over-abstraction / wrong abstraction
```java
abstract class Animal {
    abstract void fly();     // dog cannot fly!
    abstract void swim();
}
class Dog extends Animal {
    void fly() { throw new UnsupportedOperationException(); }  // smell
}
```
Problems: confusing API (`dog.fly()` is visible), runtime exceptions, forced irrelevant methods.

**Fix: split behavior into small interfaces**
```java
interface Flyable   { void fly(); }
interface Swimmable { void swim(); }

class Dog  extends Animal implements Swimmable { public void swim() {...} }
class Bird extends Animal implements Flyable   { public void fly()  {...} }
```

## When NOT to abstract
- Small/simple system where you only ever need `Dog`.
- Don't add `Animal` just in case; decide from the **business use case**. Plan top-down (what do I need?) or refactor bottom-up (this is common → lift it up).

## Interview Q&A
- **Abstraction vs encapsulation?** Abstraction hides *complexity/implementation* (design level, WHAT); encapsulation hides *data* and controls access (implementation level, HOW access is protected).
- **Can an abstract class have a constructor?** Yes, called via `super(...)` from the child.
- **Can an abstract class have no abstract methods?** Yes.
- **Can abstract methods be `private`/`final`/`static`?** No, each contradicts the need to be overridden.
- **Can abstract class implement an interface without implementing its methods?** Yes; the concrete subclass must.

> See also: [interfaces-vs-abstract-classes](00-fundamentals/interfaces-vs-abstract-classes.md)
