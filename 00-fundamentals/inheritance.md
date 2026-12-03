# Inheritance

> A child class **acquires properties and behavior** of a parent class using `extends`. It models an **IS-A** relationship (Dog **is an** Animal).

**Why:** code reuse, less redundancy, easier maintenance, and it enables **runtime polymorphism** (method overriding).

```java
class Animal {
    void eat() { System.out.println("Eating"); }
}
class Dog extends Animal {
    void bark() { System.out.println("Woof"); }
}
new Dog().eat();  // reused from Animal
```

## Types of inheritance

| Type | Shape | Java support |
|---|---|---|
| **Single** | `Animal ← Dog` | ✅ |
| **Multilevel** | `Animal ← Mammal ← Dog` | ✅ |
| **Hierarchical** | `Animal ← Dog`, `Animal ← Cat` | ✅ |
| **Multiple** (class extends 2 classes) | `Dog, Cat ← HybridAnimal` | ❌ with classes |
| **Hybrid** (mix) | One class + interfaces | ✅ via interfaces |

```java
class Animal {}
class Mammal extends Animal {}      // multilevel
class Dog extends Mammal {}

class Cat extends Animal {}         // hierarchical (Cat & Mammal share Animal)
```

## Why no multiple inheritance of classes? The Diamond Problem

```
      Animal
      /    \
    Dog    Cat        both override sound()
      \    /
   HybridAnimal       -> which sound() does it inherit?
```
Ambiguity → Java forbids `class X extends A, B`.

### Workaround: multiple **interfaces**
```java
interface Dog { void sound(); }
interface Cat { void sound(); }
class HybridAnimal implements Dog, Cat {
    public void sound() { System.out.println("Mixed sound"); }  // you resolve it
}
```

### Mixing: one class + many interfaces
```java
class Animal {}
interface Mammal { void feedMilk(); }
interface Pet { void play(); }
class Dog extends Animal implements Mammal, Pet { /* implement both */ }
```
A class can **extend only one class** but **implement many interfaces**.

## Key rules
- `super` → access parent members / call parent constructor (`super(...)`).
- Parent constructor runs **before** the child's.
- Constructors and `private` members are **not inherited**.
- `final` class can't be extended; `final` method can't be overridden.
- `Object` is the root of every Java class.

## Advantages
- **Reusability**: write `eat()` once.
- **Maintainability**: fix in one place.
- **Extensibility**: add `Bat`, `Lion` without touching existing code.
- **Polymorphism**: overriding lets each child behave differently.

## Disadvantages
- **Tight coupling**: changing/removing a parent method can break every child.
- **Complexity**: deep hierarchies are hard to follow.
- **Wrong abstractions**: forcing irrelevant methods on children (e.g. `Bat.eat()` throwing an exception) means the hierarchy is wrong.

> **Design tip:** *Favor composition over inheritance.* Use inheritance only for a true IS-A relationship.

## Interview Q&A
- **Why doesn't Java support multiple inheritance with classes?** Diamond problem / ambiguity.
- **How do you achieve it then?** Multiple interfaces.
- **Which constructor runs first?** The parent's.
- **Can a subclass access private members of the parent?** No (only via protected/public getters).
- **IS-A vs HAS-A?** IS-A = inheritance; HAS-A = association/composition.