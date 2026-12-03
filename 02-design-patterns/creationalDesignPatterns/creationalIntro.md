# Creational Design Patterns: Complete Interview Guide

**Made for:** BTech / MCA students and freshers preparing for LLD (Low Level Design) and OOP interviews.
**What you get:** Interview definitions, easy explanations, code **WITHOUT** and **WITH** the pattern (technical + real-world), Spring Boot versions with annotations, and 55 interview Q&As.
**Language used for code:** Java (the same ideas work in C++, Python, C#). Section 9 uses Spring Boot.

> **How to run the plain Java code:** Copy each example into a file called `Main.java`, then run `javac Main.java` and `java Main`. Each example is a separate small program.

---

## Table of Contents

1. [Interview-Ready Definitions](#1-interview-ready-definitions)
2. [Simple Explanation (the Biryani Story)](#2-simple-explanation-the-biryani-story)
3. [Technical Code Examples (Without vs With)](#3-technical-code-examples-without-vs-with)
4. [Real-World Code Examples (Without vs With)](#4-real-world-code-examples-without-vs-with)
5. [Benefits, Drawbacks and When NOT to Use](#5-benefits-drawbacks-and-when-not-to-use)
6. [Interview Questions and Answers (Q1 to Q40)](#6-interview-questions-and-answers)
7. [Cheat Sheet](#7-cheat-sheet)
8. [Quick Revision Formula](#8-quick-revision-formula)
9. [Spring Boot and Creational Patterns](#9-spring-boot-and-creational-patterns)
10. [Sources](#10-sources)

---

## 1. Interview-Ready Definitions

### 1.1 The main definition (learn this by heart)

| Level | Definition to say in the interview |
|---|---|
| **10-second answer** | "Creational design patterns deal with **how objects are created**, in a controlled, flexible and reusable way." |
| **30-second answer** | "Creational design patterns are a category of design patterns that **abstract and encapsulate the object creation process**. Instead of creating objects directly with the `new` keyword all over the code, they give us a controlled way to create them. This makes the system **independent of how its objects are created, composed and represented**, which reduces duplication and tight coupling and makes the code easier to change and test." |
| **Technical answer (for experienced interviews)** | "Creational patterns separate the **construction of an object from its use**. They hide which concrete class is instantiated, and how, behind an abstraction (interface or abstract class), so client code depends on abstractions rather than concrete classes. This supports the **Open/Closed Principle** and **Dependency Inversion Principle** and improves **testability**." |

### 1.2 The five creational patterns, one formal line each

| Pattern | Formal definition (interview style) |
|---|---|
| **Singleton** | Ensures a class has **only one instance** and provides a **global point of access** to it. |
| **Factory Method** | Defines an **interface for creating an object**, but lets **subclasses / the factory decide which class to instantiate**. The client doesn't use `new` directly. |
| **Abstract Factory** | Provides an interface for creating **families of related or dependent objects** without specifying their concrete classes. |
| **Builder** | **Separates the construction of a complex object from its representation**, so the same process can create different results. Objects are built **step by step**. |
| **Prototype** | Creates new objects by **copying (cloning) an existing object**, instead of building from scratch. |

> This guide is about creational patterns **as a family**. Each of these five has its own deep lesson later; the code below is only a first taste so you can see *with vs without*.

### 1.3 Glossary: words you MUST know

| Term | Meaning in simple words | Example |
|---|---|---|
| **Class** | Blueprint/template | The plan of a house |
| **Object** | Real thing created from the class | The actual house |
| **Instantiation** | Creating an object from a class | `new Car()` |
| **Constructor** | Special method that runs when an object is created, used to initialise it | `Car(String color)` |
| **Client** | The code that *uses* the objects | `main()` method or a service class |
| **Concrete class** | A real, complete class you can create objects from | `Car`, `Bike` |
| **Interface** | A contract: lists *what* methods must exist, not *how* they work | `Vehicle { void drive(); }` |
| **Abstraction** | Showing only what is needed, hiding the details | You use a car steering wheel without knowing the engine |
| **Polymorphism** | Same method call, different behaviour depending on the object | `vehicle.drive()` works for Car, Bike, Truck |
| **Coupling** | How strongly one class depends on another. **Tight** = bad, **Loose** = good | Class directly using `new MySQLDb()` is tightly coupled |
| **Cohesion** | How well the things inside one class belong together. **High** = good | A `Payment` class only handles payments |
| **Encapsulation** | Hiding data/logic inside a class | `private` fields |
| **Dependency Injection (DI)** | Giving an object its dependencies from outside instead of creating them inside | Passing a `Notifier` into the constructor |
| **SRP** | Single Responsibility Principle: a class should have **one reason to change** | Cook cooks, waiter serves |
| **OCP** | Open/Closed Principle: **open for extension, closed for modification** | Add new payment type without editing old code |
| **DIP** | Dependency Inversion Principle: depend on **abstractions**, not concrete classes | Depend on `Payment`, not `UpiPayment` |
| **Thread-safe** | Works correctly even when many threads use it together | Only one Singleton created even with 100 threads |
| **Over-engineering** | Making things more complicated than needed | Using a factory to create a plain `String` |

---

## 2. Simple Explanation (the Biryani Story)

Imagine a biryani restaurant with **10 branches in Hyderabad**, and **no central kitchen**. Every cook makes biryani in his own style:

- Each cook must know *every* step and masala quantity.
- Taste is **different** in every branch.
- If you want to add a new masala, you must **teach all 10 cooks**.
- The same work is **repeated 10 times**.

Now you set up **one central kitchen**. Branches just say *"send biryani"*. Taste is the same, and a recipe change happens **only once**.

**Central kitchen = creational design pattern.**
**Cook in each branch = code that uses `new` everywhere.**

### What goes wrong when `new` is scattered everywhere

| # | Problem | Meaning |
|---|---|---|
| 1 | **Code duplication** | Same creation steps copied in many files |
| 2 | **Everyone must know the details** | Even details they shouldn't care about |
| 3 | **Hard to change** | One change in creation = edit many files |
| 4 | **Tight coupling** | Code glued to a specific class |
| 5 | **Hard to test** | Can't replace the real object with a fake one |
| 6 | **No control** | Can't limit how many objects are created |

Creational patterns fix all of these by **keeping creation logic in one controlled place**.

---

## 3. Technical Code Examples (Without vs With)

These examples are about the *idea*. No real-life story, just clean code to understand the mechanics.

---

### 3.1 Technical Example 1: Creating different types of objects

#### Without a creational pattern

```java
interface Vehicle {
    void drive();
}

class Car implements Vehicle {
    public void drive() { System.out.println("Driving a Car"); }
}

class Bike implements Vehicle {
    public void drive() { System.out.println("Riding a Bike"); }
}

class Truck implements Vehicle {
    public void drive() { System.out.println("Driving a Truck"); }
}

// Two different classes that each create vehicles themselves
class TripPlanner {
    void startTrip(String type) {
        Vehicle v;
        if (type.equals("car")) {
            v = new Car();
        } else if (type.equals("bike")) {
            v = new Bike();
        } else if (type.equals("truck")) {
            v = new Truck();
        } else {
            throw new IllegalArgumentException("Unknown vehicle: " + type);
        }
        v.drive();
    }
}

class DeliveryPlanner {
    void startDelivery(String type) {
        Vehicle v;
        if (type.equals("car")) {          // SAME if-else copied again!
            v = new Car();
        } else if (type.equals("bike")) {
            v = new Bike();
        } else if (type.equals("truck")) {
            v = new Truck();
        } else {
            throw new IllegalArgumentException("Unknown vehicle: " + type);
        }
        v.drive();
    }
}

public class Main {
    public static void main(String[] args) {
        new TripPlanner().startTrip("car");
        new DeliveryPlanner().startDelivery("truck");
    }
}
```

**Output**
```
Driving a Car
Driving a Truck
```

**What is wrong here?**
- The `if-else` creation block is **copied** in `TripPlanner` and `DeliveryPlanner` (duplication).
- Tomorrow we add `Auto` (auto-rickshaw). We must edit **every class** that has this `if-else`. If we forget one, we get a bug.
- `TripPlanner` and `DeliveryPlanner` know about `Car`, `Bike`, `Truck`: they are **tightly coupled** to concrete classes.

#### With a creational pattern (Factory)

```java
interface Vehicle {
    void drive();
}

class Car implements Vehicle {
    public void drive() { System.out.println("Driving a Car"); }
}

class Bike implements Vehicle {
    public void drive() { System.out.println("Riding a Bike"); }
}

class Truck implements Vehicle {
    public void drive() { System.out.println("Driving a Truck"); }
}

// ONE place that knows how to create vehicles
class VehicleFactory {
    static Vehicle create(String type) {
        switch (type) {
            case "car":   return new Car();
            case "bike":  return new Bike();
            case "truck": return new Truck();
            default: throw new IllegalArgumentException("Unknown vehicle: " + type);
        }
    }
}

class TripPlanner {
    void startTrip(String type) {
        Vehicle v = VehicleFactory.create(type);   // no 'new', no if-else
        v.drive();
    }
}

class DeliveryPlanner {
    void startDelivery(String type) {
        Vehicle v = VehicleFactory.create(type);   // same single line
        v.drive();
    }
}

public class Main {
    public static void main(String[] args) {
        new TripPlanner().startTrip("car");
        new DeliveryPlanner().startDelivery("truck");
    }
}
```

**Output** (same as before)
```
Driving a Car
Driving a Truck
```

**What improved?**

| Point | Without | With Factory |
|---|---|---|
| Creation logic | Copied in many classes | In **one** class (`VehicleFactory`) |
| Adding `Auto` | Edit every class | Add `Auto` class + **one line** in the factory |
| Client knows concrete classes? | Yes (`Car`, `Bike`, `Truck`) | **No**, only `Vehicle` interface |
| Risk of forgetting a place | High | None |

> **Honest note (interviewers love this):** The `switch` inside the factory still needs one edit for a new type. So a simple factory reduces the change from "many places" to "**one place**". More advanced factories (registry-based or Factory Method with subclasses) can remove even that. Section 9 shows the Spring way that needs zero edits.

---

### 3.2 Technical Example 2: Tight coupling and testing

This shows **why** hiding creation matters for **testing**.

#### Without (object created inside the class)

```java
class EmailSender {
    void send(String msg) {
        System.out.println("Sending REAL email: " + msg);   // imagine this charges money / sends to real users
    }
}

class OrderService {
    private EmailSender sender = new EmailSender();   // hard-coded creation!

    void placeOrder() {
        System.out.println("Order placed");
        sender.send("Your order is confirmed");
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderService().placeOrder();
    }
}
```

**Output**
```
Order placed
Sending REAL email: Your order is confirmed
```

**Problem:** To test `OrderService`, a real email is sent every time. We **cannot** replace `EmailSender` with a fake one. We also can't switch to SMS without editing `OrderService`.

#### With (creation moved outside, class depends on an interface)

```java
interface Notifier {
    void send(String msg);
}

class EmailNotifier implements Notifier {
    public void send(String msg) { System.out.println("Sending REAL email: " + msg); }
}

class SmsNotifier implements Notifier {
    public void send(String msg) { System.out.println("Sending SMS: " + msg); }
}

// A fake used only for testing
class FakeNotifier implements Notifier {
    public void send(String msg) { System.out.println("[TEST] Pretend sending: " + msg); }
}

class OrderService {
    private final Notifier notifier;

    OrderService(Notifier notifier) {        // object is GIVEN, not created here
        this.notifier = notifier;
    }

    void placeOrder() {
        System.out.println("Order placed");
        notifier.send("Your order is confirmed");
    }
}

// Small factory that decides which Notifier to create
class NotifierFactory {
    static Notifier create(String channel) {
        if (channel.equals("email")) return new EmailNotifier();
        if (channel.equals("sms"))   return new SmsNotifier();
        throw new IllegalArgumentException("Unknown channel");
    }
}

public class Main {
    public static void main(String[] args) {
        // Production
        new OrderService(NotifierFactory.create("sms")).placeOrder();

        // Testing
        new OrderService(new FakeNotifier()).placeOrder();
    }
}
```

**Output**
```
Order placed
Sending SMS: Your order is confirmed
Order placed
[TEST] Pretend sending: Your order is confirmed
```

**What improved?**
- `OrderService` depends on the **`Notifier` interface** (DIP).
- Creation is done **outside** (factory), so we can plug in real or fake objects.
- To add WhatsApp, add one class. `OrderService` is **never touched** (OCP).

---

## 4. Real-World Code Examples (Without vs With)

Real situations you see in apps like **PhonePe, Swiggy, Zomato, Ola, games, banking apps**.

---

### 4.1 Real-World 1: Payment methods in an e-commerce app (Factory idea)

**Situation:** Your shopping app supports UPI, Credit Card and Net Banking. Cart screen and Refund screen both need to create the right payment object.

#### Without

```java
class UpiPayment {
    void pay(int amount) { System.out.println("Paid Rs." + amount + " via UPI"); }
}
class CardPayment {
    void pay(int amount) { System.out.println("Paid Rs." + amount + " via Card"); }
}
class NetBankingPayment {
    void pay(int amount) { System.out.println("Paid Rs." + amount + " via NetBanking"); }
}

class CartScreen {
    void checkout(String method, int amount) {
        if (method.equals("upi")) {
            new UpiPayment().pay(amount);
        } else if (method.equals("card")) {
            new CardPayment().pay(amount);
        } else if (method.equals("netbanking")) {
            new NetBankingPayment().pay(amount);
        }
    }
}

class RefundScreen {
    void refund(String method, int amount) {
        // Same if-else AGAIN (copy-paste)
        if (method.equals("upi")) {
            new UpiPayment().pay(-amount);
        } else if (method.equals("card")) {
            new CardPayment().pay(-amount);
        } else if (method.equals("netbanking")) {
            new NetBankingPayment().pay(-amount);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        new CartScreen().checkout("upi", 500);
    }
}
```

**Output**
```
Paid Rs.500 via UPI
```

**Problems:** Add "Wallet" payment tomorrow = edit `CartScreen`, `RefundScreen`, and every other screen. Easy to miss one, and a payment bug in a real app costs real money.

#### With

```java
interface Payment {
    void pay(int amount);
}

class UpiPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via UPI"); }
}
class CardPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via Card"); }
}
class NetBankingPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via NetBanking"); }
}
// NEW: added without touching any screen
class WalletPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via Wallet"); }
}

class PaymentFactory {
    static Payment create(String method) {
        switch (method) {
            case "upi":        return new UpiPayment();
            case "card":       return new CardPayment();
            case "netbanking": return new NetBankingPayment();
            case "wallet":     return new WalletPayment();   // only this line added
            default: throw new IllegalArgumentException("Unsupported payment: " + method);
        }
    }
}

class CartScreen {
    void checkout(String method, int amount) {
        PaymentFactory.create(method).pay(amount);
    }
}

class RefundScreen {
    void refund(String method, int amount) {
        PaymentFactory.create(method).pay(-amount);
    }
}

public class Main {
    public static void main(String[] args) {
        new CartScreen().checkout("upi", 500);
        new CartScreen().checkout("wallet", 200);
        new RefundScreen().refund("card", 100);
    }
}
```

**Output**
```
Paid Rs.500 via UPI
Paid Rs.200 via Wallet
Paid Rs.-100 via Card
```

**Explanation:** Screens don't know which payment class exists. They just say "give me a payment for this method". Adding Wallet = **one new class + one line in the factory**.

---

### 4.2 Real-World 2: Database connection in a backend (Singleton idea)

**Situation:** Opening a database connection is **slow and costly**. Your app has `UserService`, `OrderService` and `ReportService`, all needing the DB.

#### Without

```java
class DatabaseConnection {
    DatabaseConnection() {
        System.out.println("Opening DB connection... (slow and costly!)");
    }
    void query(String sql) { System.out.println("Running: " + sql); }
}

class UserService {
    DatabaseConnection db = new DatabaseConnection();   // connection #1
    void getUser() { db.query("SELECT * FROM users"); }
}

class OrderService {
    DatabaseConnection db = new DatabaseConnection();   // connection #2
    void getOrders() { db.query("SELECT * FROM orders"); }
}

class ReportService {
    DatabaseConnection db = new DatabaseConnection();   // connection #3
    void getReport() { db.query("SELECT * FROM reports"); }
}

public class Main {
    public static void main(String[] args) {
        new UserService().getUser();
        new OrderService().getOrders();
        new ReportService().getReport();
    }
}
```

**Output**
```
Opening DB connection... (slow and costly!)
Running: SELECT * FROM users
Opening DB connection... (slow and costly!)
Running: SELECT * FROM orders
Opening DB connection... (slow and costly!)
Running: SELECT * FROM reports
```

**Problem:** **3 connections** opened for 3 services. With 1000 services/users, the database crashes or becomes slow. Memory and resources are wasted.

#### With (Singleton, thread-safe)

```java
class DatabaseConnection {
    // 'volatile' makes sure all threads see the latest value
    private static volatile DatabaseConnection instance;

    // private constructor: nobody outside can call 'new'
    private DatabaseConnection() {
        System.out.println("Opening DB connection... (only ONCE)");
    }

    public static DatabaseConnection getInstance() {
        if (instance == null) {                           // 1st check (fast, no lock)
            synchronized (DatabaseConnection.class) {     // lock only when needed
                if (instance == null) {                   // 2nd check (safe)
                    instance = new DatabaseConnection();
                }
            }
        }
        return instance;
    }

    public void query(String sql) { System.out.println("Running: " + sql); }
}

class UserService {
    void getUser() { DatabaseConnection.getInstance().query("SELECT * FROM users"); }
}
class OrderService {
    void getOrders() { DatabaseConnection.getInstance().query("SELECT * FROM orders"); }
}
class ReportService {
    void getReport() { DatabaseConnection.getInstance().query("SELECT * FROM reports"); }
}

public class Main {
    public static void main(String[] args) {
        new UserService().getUser();
        new OrderService().getOrders();
        new ReportService().getReport();

        // Proof that it is the same object
        System.out.println(DatabaseConnection.getInstance() == DatabaseConnection.getInstance());
    }
}
```

**Output**
```
Opening DB connection... (only ONCE)
Running: SELECT * FROM users
Running: SELECT * FROM orders
Running: SELECT * FROM reports
true
```

**Explanation (line by line):**
1. `private constructor`: outsiders cannot write `new DatabaseConnection()`.
2. `static instance`: the one shared object is stored here.
3. `getInstance()`: creates the object only the first time, then returns the same one.
4. **Double-checked locking + `volatile`**: makes it safe when many threads call at the same time, without slowing every call.

---

### 4.3 Real-World 3: Ordering a custom biryani (Builder idea)

**Situation:** A food app lets you customise biryani: type (required), spice level, extra raita, boiled egg, quantity. Most are **optional**.

#### Without (giant constructor)

```java
class BiryaniOrder {
    String type;
    int spiceLevel;
    boolean extraRaita;
    boolean boiledEgg;
    int quantity;

    BiryaniOrder(String type, int spiceLevel, boolean extraRaita, boolean boiledEgg, int quantity) {
        this.type = type;
        this.spiceLevel = spiceLevel;
        this.extraRaita = extraRaita;
        this.boiledEgg = boiledEgg;
        this.quantity = quantity;
    }

    public String toString() {
        return quantity + " x " + type + " biryani, spice " + spiceLevel
                + ", raita=" + extraRaita + ", egg=" + boiledEgg;
    }
}

public class Main {
    public static void main(String[] args) {
        // What do 'true', 'false', 3, 2 mean here? Impossible to read!
        BiryaniOrder o = new BiryaniOrder("Chicken Dum", 3, true, false, 2);
        System.out.println(o);
    }
}
```

**Output**
```
2 x Chicken Dum biryani, spice 3, raita=true, egg=false
```

**Problems:**
- `new BiryaniOrder("Chicken Dum", 3, true, false, 2)` is **unreadable**. Which `boolean` is raita? Which is egg?
- Easy to swap two values by mistake (compiler won't catch `true, false` swapped).
- If a customer wants **no extras**, you still must pass `false, false` every time.
- To support every combination, you'd need many constructors: with *n* optional yes/no features, there are **2ⁿ combinations**. For 5 features = 32 constructors. This is called the **telescoping constructor problem**.

#### With (Builder)

```java
class BiryaniOrder {
    private final String type;       // required
    private final int spiceLevel;    // optional
    private final boolean extraRaita;
    private final boolean boiledEgg;
    private final int quantity;

    // private: can only be created through the Builder
    private BiryaniOrder(Builder b) {
        this.type = b.type;
        this.spiceLevel = b.spiceLevel;
        this.extraRaita = b.extraRaita;
        this.boiledEgg = b.boiledEgg;
        this.quantity = b.quantity;
    }

    public String toString() {
        return quantity + " x " + type + " biryani, spice " + spiceLevel
                + ", raita=" + extraRaita + ", egg=" + boiledEgg;
    }

    static class Builder {
        private final String type;
        private int spiceLevel = 2;         // sensible defaults
        private boolean extraRaita = false;
        private boolean boiledEgg = false;
        private int quantity = 1;

        Builder(String type) { this.type = type; }

        Builder spiceLevel(int level)  { this.spiceLevel = level; return this; }
        Builder extraRaita()           { this.extraRaita = true;  return this; }
        Builder boiledEgg()            { this.boiledEgg = true;   return this; }
        Builder quantity(int q)        { this.quantity = q;       return this; }

        BiryaniOrder build() { return new BiryaniOrder(this); }
    }
}

public class Main {
    public static void main(String[] args) {
        BiryaniOrder o1 = new BiryaniOrder.Builder("Chicken Dum")
                .spiceLevel(3)
                .extraRaita()
                .quantity(2)
                .build();

        BiryaniOrder o2 = new BiryaniOrder.Builder("Veg").build();   // all defaults

        System.out.println(o1);
        System.out.println(o2);
    }
}
```

**Output**
```
2 x Chicken Dum biryani, spice 3, raita=true, egg=false
1 x Veg biryani, spice 2, raita=false, egg=false
```

**Explanation:**
- Reads like English: *"Chicken Dum, spice 3, extra raita, quantity 2."*
- Only add what you want. No `false, false` noise.
- Need a new feature (say `extraOnion`)? Add **one method** in the Builder. No explosion of constructors.
- The final object is **immutable** (`final` fields), so it is safe.

---

### 4.4 Real-World 4: Many enemies in a game (Prototype idea)

**Situation:** A game needs 1000 identical zombies. Loading a zombie's 3D model and textures is **slow**.

#### Without

```java
class Enemy {
    String type;
    int health;
    int x, y;

    Enemy(String type, int health) {
        System.out.println("Loading heavy 3D model for " + type + "... (slow)");
        this.type = type;
        this.health = health;
    }

    void setPosition(int x, int y) { this.x = x; this.y = y; }
    public String toString() { return type + " at (" + x + "," + y + "), health " + health; }
}

public class Main {
    public static void main(String[] args) {
        // Every zombie repeats the slow loading
        Enemy z1 = new Enemy("Zombie", 100);
        z1.setPosition(1, 1);
        Enemy z2 = new Enemy("Zombie", 100);
        z2.setPosition(5, 9);
        Enemy z3 = new Enemy("Zombie", 100);
        z3.setPosition(8, 3);

        System.out.println(z1);
        System.out.println(z2);
        System.out.println(z3);
    }
}
```

**Output**
```
Loading heavy 3D model for Zombie... (slow)
Loading heavy 3D model for Zombie... (slow)
Loading heavy 3D model for Zombie... (slow)
Zombie at (1,1), health 100
Zombie at (5,9), health 100
Zombie at (8,3), health 100
```

**Problem:** The slow loading happens **every time**. For 1000 zombies, the game freezes.

#### With (Prototype: clone the first one)

```java
class Enemy {
    String type;
    int health;
    int x, y;

    // Normal constructor: slow, used only ONCE
    Enemy(String type, int health) {
        System.out.println("Loading heavy 3D model for " + type + "... (slow)");
        this.type = type;
        this.health = health;
    }

    // Copy constructor: fast, no loading
    private Enemy(Enemy other) {
        this.type = other.type;
        this.health = other.health;
        this.x = other.x;
        this.y = other.y;
    }

    // The prototype method
    Enemy copy() { return new Enemy(this); }

    void setPosition(int x, int y) { this.x = x; this.y = y; }
    public String toString() { return type + " at (" + x + "," + y + "), health " + health; }
}

public class Main {
    public static void main(String[] args) {
        Enemy prototype = new Enemy("Zombie", 100);   // slow part, only once

        Enemy z1 = prototype.copy();
        z1.setPosition(1, 1);
        Enemy z2 = prototype.copy();
        z2.setPosition(5, 9);
        Enemy z3 = prototype.copy();
        z3.setPosition(8, 3);

        System.out.println(z1);
        System.out.println(z2);
        System.out.println(z3);
    }
}
```

**Output**
```
Loading heavy 3D model for Zombie... (slow)
Zombie at (1,1), health 100
Zombie at (5,9), health 100
Zombie at (8,3), health 100
```

**Explanation:** Heavy loading happens **once**. After that we **copy** the object and change only small things (position). Same idea as photocopying a certificate instead of writing it again.

> **Interview tip:** Java's built-in way is `clone()` with the `Cloneable` interface, but it is tricky (shallow vs deep copy). Many developers prefer a **copy constructor** like above. Mention **shallow copy vs deep copy** if asked.

---

### 4.5 Real-World 5: Light/Dark theme in an app (Abstract Factory idea)

**Situation:** An app has Light and Dark themes. Buttons and checkboxes **must match** the theme. Mixing a Light button with a Dark checkbox looks broken.

#### Without

```java
interface Button { void render(); }
interface Checkbox { void render(); }

class LightButton implements Button   { public void render() { System.out.println("Light button"); } }
class DarkButton implements Button    { public void render() { System.out.println("Dark button"); } }
class LightCheckbox implements Checkbox { public void render() { System.out.println("Light checkbox"); } }
class DarkCheckbox implements Checkbox  { public void render() { System.out.println("Dark checkbox"); } }

public class Main {
    public static void main(String[] args) {
        // Developer creates each one by hand... and makes a mistake:
        Button b = new LightButton();
        Checkbox c = new DarkCheckbox();   // BUG! Mismatched themes, and the compiler can't warn us

        b.render();
        c.render();
    }
}
```

**Output**
```
Light button
Dark checkbox
```

**Problem:** Nothing stops a developer from mixing themes. The bug appears only on screen.

#### With (Abstract Factory)

```java
interface Button { void render(); }
interface Checkbox { void render(); }

class LightButton implements Button   { public void render() { System.out.println("Light button"); } }
class DarkButton implements Button    { public void render() { System.out.println("Dark button"); } }
class LightCheckbox implements Checkbox { public void render() { System.out.println("Light checkbox"); } }
class DarkCheckbox implements Checkbox  { public void render() { System.out.println("Dark checkbox"); } }

// A factory that creates a FAMILY of matching objects
interface ThemeFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class LightThemeFactory implements ThemeFactory {
    public Button createButton()     { return new LightButton(); }
    public Checkbox createCheckbox() { return new LightCheckbox(); }
}

class DarkThemeFactory implements ThemeFactory {
    public Button createButton()     { return new DarkButton(); }
    public Checkbox createCheckbox() { return new DarkCheckbox(); }
}

class App {
    private final Button button;
    private final Checkbox checkbox;

    App(ThemeFactory factory) {              // pick the family once
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    void show() {
        button.render();
        checkbox.render();
    }
}

public class Main {
    public static void main(String[] args) {
        new App(new LightThemeFactory()).show();
        new App(new DarkThemeFactory()).show();
    }
}
```

**Output**
```
Light button
Light checkbox
Dark button
Dark checkbox
```

**Explanation:** The app chooses **one factory**, and all the objects it makes **always match**. A mismatch is no longer possible.

---

### 4.6 Summary table: all examples together

| Example | Problem WITHOUT | Idea WITH | Benefit |
|---|---|---|---|
| Vehicle (technical) | `if-else + new` copied everywhere | Factory | One place to change |
| Notifier (technical) | Hard-coded `new`, can't test | Create outside + interface | Testable, flexible |
| Payment (real) | Same code in every screen | Factory | New payment = 1 new class + 1 line |
| DB connection (real) | 3 costly connections | Singleton | Only one, shared |
| Biryani order (real) | Giant unreadable constructor, 2ⁿ combos | Builder | Readable, flexible |
| Game enemies (real) | Slow loading repeated | Prototype | Load once, copy many |
| Theme UI (real) | Mismatched objects possible | Abstract Factory | Matching families guaranteed |

---

## 5. Benefits, Drawbacks and When NOT to Use

### Benefits
| Benefit | Simple meaning |
|---|---|
| Less duplicate code | Creation logic written once |
| Easy to change | Change in one place |
| Flexible | New types without breaking old code (OCP) |
| Loose coupling | Code depends on interfaces, not concrete classes (DIP) |
| Easy to test | Swap real objects with fake ones |
| Resource saving | Avoid creating too many heavy objects |
| Cleaner client code | The user of an object doesn't deal with creation |

### Drawbacks
- Adds **extra classes and layers**, so small projects may feel heavy.
- Beginners can find the flow **harder to follow**.
- **Misuse** leads to over-engineering (a factory for everything).
- **Singleton** can behave like a hidden global variable and make testing harder.

### When NOT to use
Use plain `new` when the object is **simple, stable and unlikely to change** (for example `new ArrayList<>()`). Use a creational pattern only when you **feel the pain**: duplication, many variations, costly creation, or the need to control instances.

---

## 6. Interview Questions and Answers

### A. Definitions and basics

**Q1. What is a design pattern?**
**A.** A design pattern is a **proven, reusable solution to a commonly occurring problem** in software design. It is not finished code but a template/idea that we adapt to our situation.

**Q2. What are the categories of design patterns?**
**A.** Three: **Creational** (how objects are created), **Structural** (how classes and objects are composed), **Behavioral** (how objects communicate and share responsibility).

**Q3. What are creational design patterns? (Most asked)**
**A.** Creational design patterns deal with **object creation mechanisms**. They hide the creation logic and give a controlled, flexible way to create objects, instead of calling `new` directly everywhere. They make the system independent of how its objects are created, composed and represented.

**Q4. Name the creational design patterns.**
**A.** Singleton, Factory Method, Abstract Factory, Builder, Prototype.

**Q5. Give a one-line definition of each creational pattern.**
**A.**
- **Singleton:** only one instance of a class with a global access point.
- **Factory Method:** an interface/method that creates objects, letting the factory decide which class to instantiate.
- **Abstract Factory:** creates families of related objects without naming their concrete classes.
- **Builder:** builds a complex object step by step, separating construction from representation.
- **Prototype:** creates new objects by cloning an existing one.

**Q6. Explain creational patterns with a real-life example.**
**A.** A car company has a central factory with fixed processes. Workers just *request* a car instead of building it from scratch each time. In code, the factory handles creation and the rest of the program just *uses* the object.

---

### B. "Why" questions

**Q7. We have the `new` keyword. Why do we need creational patterns?**
**A.** `new` works, but it **hard-codes** the exact class into the code. This causes tight coupling, duplicated creation code, difficulty in changing creation logic, difficulty in testing (can't replace with mocks), and no control over how many objects are made. Creational patterns centralise and hide this logic.
*(Add: "`new` is still fine for simple, stable objects." This shows maturity.)*

**Q8. What problems do creational patterns solve?**
**A.**
- Scattered/duplicated creation code
- Tight coupling to concrete classes
- Uncontrolled number of objects (e.g. multiple DB connections)
- Complex objects with many options (telescoping constructors)
- Costly object creation repeated again and again

**Q9. What is tight coupling, and how do creational patterns reduce it?**
**A.** Tight coupling means a class strongly depends on another **specific** class (e.g. `new MySQLDb()` inside your class). Changing the database means editing your class. Creational patterns let your class ask for "a database" through an **interface**, so the concrete class can be swapped without changing your code.

**Q10. How do creational patterns support the Open/Closed Principle?**
**A.** OCP: open for extension, closed for modification. With a factory, to add a new type (like `WalletPayment`), we add a new class and register it in the factory. The existing client code that *uses* payments is not edited.

**Q11. How do they support the Dependency Inversion Principle?**
**A.** DIP: depend on abstractions, not concretions. Clients depend on an interface (e.g. `Payment`), while the *creation* of the concrete class is hidden inside the pattern.

**Q12. How do creational patterns help in testing?**
**A.** Because creation is separated, we can give the class a **mock/fake** object during tests (like `FakeNotifier`) instead of the real one (real emails, real payments).

**Q13. Which OOP concepts do creational patterns use?**
**A.** **Abstraction** (interfaces/abstract classes), **inheritance**, **polymorphism**, and **encapsulation** (private constructors, hiding logic).

---

### C. Concept questions

**Q14. What is the difference between class-creational and object-creational patterns?**
**A.** **Class-creational** patterns use **inheritance** to decide which class to instantiate (e.g. Factory Method, where a subclass decides). **Object-creational** patterns **delegate creation to another object** (e.g. Abstract Factory, Prototype, Builder).

**Q15. What do all creational patterns have in common?**
**A.** They (1) **hide which concrete classes** are used and (2) **hide how the objects are created and put together**. The client only knows the interface.

**Q16. What is the difference between a constructor and a creational pattern?**
**A.** A constructor **only initialises** an object and always returns that exact class. A creational pattern **manages the whole creation process**: it may return a subclass, reuse an existing object, build in steps, or copy one.

**Q17. Which pattern would you use in each case?**
**A.**

| Need | Pattern |
|---|---|
| Exactly one object (DB connection, logger, config) | Singleton |
| Create one of many related types based on input (payment, notification) | Factory Method |
| Create matching groups of objects (Light/Dark UI set) | Abstract Factory |
| Complex object, many optional parts | Builder |
| Copy a costly existing object | Prototype |

**Q18. What is the telescoping constructor problem?**
**A.** When a class has many optional parameters, you write many overloaded constructors (`Pizza(size)`, `Pizza(size, cheese)`, `Pizza(size, cheese, olives)`...). With *n* optional yes/no features there can be **2ⁿ combinations**. It becomes unreadable and error-prone. **Builder** solves it.

**Q19. What is the difference between shallow copy and deep copy? (Prototype)**
**A.** **Shallow copy** copies the object but **shares** inner objects (references) with the original, so changing an inner object affects both. **Deep copy** copies the object **and everything inside it**, so the copy is fully independent.

**Q20. Real library examples of creational patterns in Java?**
**A.**
- `Calendar.getInstance()`, `Integer.valueOf()`: **factory methods**
- `StringBuilder`: **builder** idea
- `Runtime.getRuntime()`: **singleton**
- `Object.clone()`: **prototype** idea

---

### D. Tricky / trap questions

**Q21. Is `new` always bad?**
**A.** **No.** For simple, stable objects it is the best and simplest. Patterns are for when creation is complex, varies, or must be controlled. Overusing patterns is **over-engineering**.

**Q22. What are the disadvantages of creational patterns?**
**A.** Extra classes and layers, more complexity for small projects, harder to read for beginners, and risk of over-engineering. Singleton in particular can hide global state and hurt testability.

**Q23. Why is Singleton the most criticised creational pattern?**
**A.** It acts like a **hidden global variable**, makes unit tests harder (state leaks between tests), needs care with **multi-threading**, and hides dependencies. Many teams prefer **dependency injection** with a single shared instance managed by a container.

**Q24. How do you make a Singleton thread-safe?**
**A.** Common ways:
1. **Eager initialisation:** create the instance when the class loads (`private static final X INSTANCE = new X();`). Simple and thread-safe.
2. **Synchronized `getInstance()`:** safe but slower on every call.
3. **Double-checked locking with `volatile`:** check twice, lock only on first creation (used in our example).
4. **Static holder (Bill Pugh) idiom:** lazy and thread-safe using an inner static class.
5. **Enum singleton:** simplest and safest in Java (also safe against reflection and serialization attacks).

**Q25. Can a Singleton be broken? How?**
**A.** Yes: through **reflection** (calling the private constructor), **serialization/deserialization** (creating a new object), **cloning**, and **multiple class loaders**. Using an **enum** singleton protects against most of these.

**Q26. Why is the Singleton constructor private?**
**A.** So that no outside code can create objects with `new`. Only the class itself can create the one instance, through `getInstance()`.

**Q27. Is a simple factory the same as Factory Method?**
**A.** No. A **simple factory** is usually one class with a method containing a `switch/if-else` returning objects (not an official GoF pattern). **Factory Method** defines a creation method in a parent class and lets **subclasses decide** which object to create.

**Q28. What is the difference between Factory and Abstract Factory?**
**A.** **Factory** creates **one type** of product (e.g. a `Payment`). **Abstract Factory** creates **a family of related products** (e.g. Button + Checkbox + Menu for one theme) and ensures they match.

**Q29. What is the difference between Builder and Factory?**
**A.** **Factory** decides **which** object to create and returns it in one step. **Builder** focuses on **how** to construct one complex object **step by step** with many options.

**Q30. In the factory example, adding a new type still edits the factory. Isn't that breaking OCP?**
**A.** A simple factory reduces the change from **many places to one place**, which is a big improvement, but strictly speaking the factory is modified. To fully respect OCP we can use **Factory Method (subclass per type)** or a **registry/map-based factory** where new types register themselves (in Spring: `Map<String, Payment>` injection, see Section 9.4).

---

### E. Scenario-based / LLD style

**Q31. Your app sends notifications by SMS, Email and WhatsApp. Tomorrow Telegram is added. How do you avoid editing existing code?**
**A.** Create a `Notifier` interface and a `NotifierFactory`. Add a `TelegramNotifier` class and register it in the factory. The services using `Notifier` don't change.

**Q32. Every screen opens its own database connection and the server slows down. What do you do?**
**A.** Manage the connection in **one place** with a **Singleton** (or better, a **connection pool**), and make it **thread-safe**.

**Q33. A `Car` has 20 optional features and a 20-parameter constructor. What do you do?**
**A.** Use the **Builder** pattern with methods like `.withSunroof()`, `.withGps()` and a final `.build()`.

**Q34. You need 1000 similar monsters, each costly to set up. What do you do?**
**A.** Create one prototype and **clone** it using **Prototype**, changing only small details like position.

**Q35. The app has Light and Dark themes with matching buttons, menus and text boxes. How do you prevent mixing?**
**A.** **Abstract Factory**: `LightThemeFactory` and `DarkThemeFactory`, each producing a matching family.

**Q36. How would you design a Logger that the entire application uses?**
**A.** A thread-safe **Singleton** `Logger` with a private constructor and `getInstance()`. For better testability, define a `Logger` **interface** and inject the single instance where needed.

---

### F. Code-based questions (interviewers actually ask these)

**Q37. Look at this code. What is wrong, and how will you fix it?**
```java
class OrderService {
    void process(String type) {
        if (type.equals("upi"))  new UpiPayment().pay(100);
        else if (type.equals("card")) new CardPayment().pay(100);
    }
}
```
**A.** Problems: (1) the class is **tightly coupled** to `UpiPayment` and `CardPayment`; (2) adding a payment type means **modifying this class** (violates OCP); (3) the same `if-else` will probably be copied in other classes. **Fix:** introduce a `Payment` interface and a `PaymentFactory.create(type)`; then `OrderService` just calls `PaymentFactory.create(type).pay(100)`.

**Q38. Write a thread-safe Singleton in Java.**
**A.** (Easiest and safest, the **enum** way:)
```java
enum AppConfig {
    INSTANCE;
    public String getEnv() { return "production"; }
}
// Usage: AppConfig.INSTANCE.getEnv();
```
Or the **double-checked locking** version from section 4.2. Explain `volatile` and the two `if (instance == null)` checks.

**Q39. This code creates a `User` with 8 parameters. How will you improve it?**
```java
User u = new User("Ravi", "Hyderabad", 22, true, false, null, "ravi@mail.com", "9999999999");
```
**A.** It's unreadable and error-prone (which `true` is which?). Use the **Builder**:
```java
User u = new User.Builder("Ravi")
        .city("Hyderabad").age(22).email("ravi@mail.com").phone("9999999999").build();
```

**Q40. Explain, using a short code idea, how you would make creation testable.**
**A.** Don't `new` the dependency inside the class. Depend on an **interface** and pass the object in the constructor (dependency injection), created by a factory in production and by a fake in tests:
```java
OrderService prod = new OrderService(NotifierFactory.create("sms"));
OrderService test = new OrderService(new FakeNotifier());
```

---

## 7. Cheat Sheet

**One-line definition:** *Creational patterns control **how objects are created**, hiding the creation logic to reduce duplication and tight coupling.*

**The 5 patterns**

| Pattern | Keyword to remember | Example |
|---|---|---|
| Singleton | **ONE** instance | DB connection, Logger |
| Factory Method | **Which** type to create | Payment, Notification |
| Abstract Factory | **Family** of matching objects | Light/Dark UI |
| Builder | **Step by step**, many options | Biryani order, User, HTTP request |
| Prototype | **Copy** existing | Game enemies |

**Principles behind them:** OCP, DIP, SRP, Loose Coupling, Testability.

**Golden rules**
1. `new` is not bad. Don't over-engineer.
2. Use a pattern when you feel the pain (duplication, variation, cost, control).
3. Always make Singleton **thread-safe**.
4. Remember **2ⁿ constructors** for the Builder answer.
5. Always give a **real example** after the definition.

---

## 8. Quick Revision Formula

**3-step answer formula for any interview question**
1. **Define** it in one line ("Creational patterns control how objects are created").
2. **Say the problem** it solves (duplication / tight coupling / many options).
3. **Give an example** (Payment factory, DB singleton, Biryani builder).

**Story to remember:** a central biryani kitchen versus 10 cooks cooking their own way.

---

## 9. Spring Boot and Creational Patterns

Everything below assumes **Java 17+ and Spring Boot 3.x or later**, so annotations like `@PostConstruct` come from `jakarta.annotation`, not `javax`.

### Contents of this section
- 9.1 The big idea: Spring is a creational-pattern machine
- 9.2 Project setup
- 9.3 Singleton: bean scopes
- 9.4 Factory Method: `@Bean`, `Map` injection, `@Qualifier`, `@Primary`
- 9.5 Abstract Factory: `@ConditionalOnProperty`, `@Profile`
- 9.6 Builder: Lombok `@Builder` and Spring's own builders
- 9.7 Prototype: `@Scope("prototype")`, `toBuilder`
- 9.8 Annotation cheat sheet
- 9.9 Testing
- 9.10 Spring interview Q&As (Q41 to Q55)

---

## 9.1 The Big Idea

In plain Java, **you** write `new` and **you** manage creation. In Spring, the **IoC container** (`ApplicationContext`) creates objects for you. In other words, **Spring itself is one giant creational pattern**:

| Plain Java pattern | What Spring does |
|---|---|
| Singleton | Every bean is a singleton by default (one per container) |
| Factory | `ApplicationContext` / `BeanFactory` creates beans, and `@Bean` methods are factory methods |
| Abstract Factory | Conditional beans (`@Profile`, `@ConditionalOnProperty`) swap whole families |
| Builder | Lombok `@Builder`, plus `ResponseEntity`, `UriComponentsBuilder`, `RestClient.builder()` |
| Prototype | `@Scope("prototype")` gives a new object on every request for the bean |

> **Interview line:** "Spring's IoC container applies the Factory and Singleton ideas. I describe *what* I need with annotations, and Spring decides *how and when* to create it."

---

## 9.2 Project Setup

**pom.xml (dependencies)**
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

**Main class**
```java
@SpringBootApplication   // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class CreationalApplication {
    public static void main(String[] args) {
        SpringApplication.run(CreationalApplication.class, args);
    }
}
```

`@ComponentScan` finds every class marked `@Component`, `@Service`, `@Repository`, `@Controller` and `@Configuration` in this package and below, then registers them as beans.

**Stereotype annotations (all mean "make this a bean")**

| Annotation | Use for |
|---|---|
| `@Component` | Any generic bean |
| `@Service` | Business logic |
| `@Repository` | Database access (also translates DB exceptions) |
| `@Controller` / `@RestController` | Web layer |
| `@Configuration` | A class that holds `@Bean` factory methods |

---

## 9.3 Singleton in Spring Boot

### Without Spring (what we did before)
You wrote a private constructor, a `static instance` and double-checked locking.

### With Spring: just mark it as a bean

```java
@Component   // default scope = singleton
public class DatabaseConnection {

    public DatabaseConnection() {
        System.out.println("Opening DB connection... (only ONCE)");
    }

    public void query(String sql) {
        System.out.println("Running: " + sql);
    }
}
```

```java
@Service
@RequiredArgsConstructor           // Lombok: generates the constructor for final fields
public class UserService {
    private final DatabaseConnection db;   // Spring injects the SAME shared object

    public void getUser() { db.query("SELECT * FROM users"); }
}

@Service
@RequiredArgsConstructor
public class OrderService {
    private final DatabaseConnection db;

    public void getOrders() { db.query("SELECT * FROM orders"); }
}
```

**Proof that it is the same object**
```java
@Component
@RequiredArgsConstructor
public class DemoRunner implements CommandLineRunner {   // runs once at startup
    private final ApplicationContext ctx;
    private final UserService userService;
    private final OrderService orderService;

    @Override
    public void run(String... args) {
        userService.getUser();
        orderService.getOrders();
        System.out.println(ctx.getBean(DatabaseConnection.class)
                        == ctx.getBean(DatabaseConnection.class));   // true
    }
}
```

**Output**
```
Opening DB connection... (only ONCE)
Running: SELECT * FROM users
Running: SELECT * FROM orders
true
```

### Bean scopes (know all of them)

| Scope | Annotation | Meaning |
|---|---|---|
| **singleton** (default) | `@Scope("singleton")` | One instance per Spring container |
| **prototype** | `@Scope("prototype")` | New instance every time it is requested |
| request | `@RequestScope` | One per HTTP request (web apps) |
| session | `@SessionScope` | One per HTTP session |
| application | `@ApplicationScope` | One per ServletContext |

### Related annotations

```java
@Component
@Lazy                                   // created only when first needed (default is eager at startup)
public class HeavyReportEngine { }

@Component
public class ConnectionPool {
    @PostConstruct                       // runs after the bean is created and injected
    void init()  { System.out.println("Pool started"); }

    @PreDestroy                          // runs when the app shuts down
    void close() { System.out.println("Pool closed"); }
}
```

### Important differences from GoF Singleton

| | GoF Singleton | Spring Singleton |
|---|---|---|
| Scope of "one" | One per **JVM / class loader** | One per **Spring container** |
| How it's enforced | Private constructor + `static` | The container's registry |
| Constructor | Private | Normal (public) |
| Testability | Hard | Easy (inject a mock) |

> **Thread-safety warning:** a Spring singleton is shared by all threads (all web requests). Creating it is thread-safe, but **your code inside it is not automatically safe**. Keep singleton beans **stateless**, with no mutable fields like `private int counter;`.

---

## 9.4 Factory Method in Spring Boot

Spring gives you three ways to apply the factory idea.

### Way 1: `@Bean` methods (a factory method inside `@Configuration`)

Use this when you cannot annotate the class yourself (a third-party class) or need custom construction.

```java
public interface Notifier {
    void send(String msg);
}

public class EmailNotifier implements Notifier {
    public void send(String msg) { System.out.println("EMAIL: " + msg); }
}

public class SmsNotifier implements Notifier {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}

@Configuration
public class NotifierConfig {

    @Bean
    @Primary                          // chosen by default when several Notifiers exist
    public Notifier emailNotifier() {
        return new EmailNotifier();
    }

    @Bean("sms")                      // custom bean name
    public Notifier smsNotifier() {
        return new SmsNotifier();
    }
}
```

**Choosing a specific bean**
```java
@Service
public class OrderService {
    private final Notifier defaultNotifier;   // gets @Primary → email
    private final Notifier smsNotifier;

    public OrderService(Notifier defaultNotifier,
                        @Qualifier("sms") Notifier smsNotifier) {
        this.defaultNotifier = defaultNotifier;
        this.smsNotifier = smsNotifier;
    }
}
```

| Annotation | Use |
|---|---|
| `@Bean` | Method whose return value becomes a bean (factory method) |
| `@Primary` | "If there are many candidates, prefer this one" |
| `@Qualifier("name")` | "I want exactly this one" |

### Way 2: Factory class with `Map` injection (best for the Payment example)

This **solves the OCP problem** we noted in Q30. Adding a new type needs **zero edits** to the factory.

```java
public interface Payment {
    void pay(int amount);
}

@Component("upi")
class UpiPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via UPI"); }
}

@Component("card")
class CardPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via Card"); }
}

@Component("netbanking")
class NetBankingPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via NetBanking"); }
}

// NEW payment type: only add a class. Nothing else changes.
@Component("wallet")
class WalletPayment implements Payment {
    public void pay(int amount) { System.out.println("Paid Rs." + amount + " via Wallet"); }
}
```

```java
@Component
@RequiredArgsConstructor
public class PaymentFactory {

    // Spring fills this map: key = bean name, value = the bean
    private final Map<String, Payment> payments;

    public Payment create(String method) {
        Payment payment = payments.get(method);
        if (payment == null) {
            throw new IllegalArgumentException("Unsupported payment: " + method);
        }
        return payment;
    }
}
```

```java
@RestController
@RequestMapping("/pay")
@RequiredArgsConstructor
public class PaymentController {

    private final PaymentFactory paymentFactory;

    @PostMapping("/{method}")
    public String pay(@PathVariable String method, @RequestParam int amount) {
        paymentFactory.create(method).pay(amount);
        return "Paid Rs." + amount + " via " + method;
    }
}
```

**Try it:** `POST /pay/upi?amount=500`

```
Paid Rs.500 via UPI
```

> **Note:** `List<Payment>` also works, and Spring injects all implementations. `Map<String, Payment>` is handier because the key is the bean name.

### Way 3: Conditional factory (choose by environment)

```java
@Configuration
public class NotifierProfileConfig {

    @Bean
    @Profile("test")        // active only when spring.profiles.active=test
    @Primary
    public Notifier fakeNotifier() {
        return msg -> System.out.println("[TEST] Pretend sending: " + msg);
    }
}
```

### Bonus: `FactoryBean<T>` (advanced, asked sometimes)

A special bean whose job is to **produce another object**. Spring itself uses it internally.

```java
@Component("report")
public class ReportFactoryBean implements FactoryBean<Report> {
    public Report getObject() { return new Report(); }       // what Spring hands out
    public Class<?> getObjectType() { return Report.class; }
    public boolean isSingleton() { return true; }
}
```

> **`BeanFactory` vs `FactoryBean`:** `BeanFactory` is the container itself (it creates beans). `FactoryBean` is a bean that creates another bean. Interviewers love this trap.

---

## 9.5 Abstract Factory in Spring Boot

Pick a whole family (Light or Dark theme) by a **config property**, with no `if-else`.

```java
public interface Button { void render(); }
public interface Checkbox { void render(); }

public interface ThemeFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

```java
@Component
@ConditionalOnProperty(name = "app.theme", havingValue = "light", matchIfMissing = true)
public class LightThemeFactory implements ThemeFactory {
    public Button createButton()     { return () -> System.out.println("Light button"); }
    public Checkbox createCheckbox() { return () -> System.out.println("Light checkbox"); }
}

@Component
@ConditionalOnProperty(name = "app.theme", havingValue = "dark")
public class DarkThemeFactory implements ThemeFactory {
    public Button createButton()     { return () -> System.out.println("Dark button"); }
    public Checkbox createCheckbox() { return () -> System.out.println("Dark checkbox"); }
}
```

```java
@Service
public class ThemedScreen {
    private final Button button;
    private final Checkbox checkbox;

    public ThemedScreen(ThemeFactory factory) {     // Spring injects whichever factory is active
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void show() {
        button.render();
        checkbox.render();
    }
}
```

**application.properties**
```properties
app.theme=dark
```

**Output (with `app.theme=dark`)**
```
Dark button
Dark checkbox
```

Change one line in `application.properties` and the whole family switches, with no code change.

| Annotation | Meaning |
|---|---|
| `@ConditionalOnProperty` | Register this bean only if the property matches |
| `@Profile("dev")` | Register only when that Spring profile is active |
| `@ConditionalOnMissingBean` | Register only if no other bean of this type exists (used heavily in auto-configuration) |
| `@ConditionalOnClass` | Register only if a class is on the classpath |

---

## 9.6 Builder in Spring Boot

### Lombok `@Builder`: the most important annotation for this pattern

Compare with the hand-written 40-line Builder in Section 4.3. Lombok generates all of it.

```java
@Getter
@ToString
@Builder
public class BiryaniOrder {

    @NonNull                        // build() throws NullPointerException if missing
    private final String type;      // required

    @Builder.Default private final int spiceLevel = 2;          // defaults
    @Builder.Default private final boolean extraRaita = false;
    @Builder.Default private final boolean boiledEgg = false;
    @Builder.Default private final int quantity = 1;

    @Singular                       // gives .side("x") and .sides(list)
    private final List<String> sides;
}
```

**Usage**
```java
BiryaniOrder o1 = BiryaniOrder.builder()
        .type("Chicken Dum")
        .spiceLevel(3)
        .extraRaita(true)
        .quantity(2)
        .side("Mirchi Ka Salan")
        .side("Raita")
        .build();

BiryaniOrder o2 = BiryaniOrder.builder().type("Veg").build();   // all defaults

System.out.println(o1);
System.out.println(o2);
```

**Output**
```
BiryaniOrder(type=Chicken Dum, spiceLevel=3, extraRaita=true, boiledEgg=false, quantity=2, sides=[Mirchi Ka Salan, Raita])
BiryaniOrder(type=Veg, spiceLevel=2, extraRaita=false, boiledEgg=false, quantity=1, sides=[])
```

### Builder with JSON request body (REST API)

By default, Jackson cannot deserialise a class that has only a builder. `@Jacksonized` fixes that.

```java
@Value                  // all fields private final + getters, class is final (immutable)
@Builder
@Jacksonized            // tells Jackson to use the builder when reading JSON
public class OrderRequest {
    @NonNull String type;
    @Builder.Default int spiceLevel = 2;
    @Builder.Default int quantity = 1;
}
```

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    @PostMapping
    public ResponseEntity<BiryaniOrder> create(@RequestBody OrderRequest req) {
        BiryaniOrder order = BiryaniOrder.builder()
                .type(req.getType())
                .spiceLevel(req.getSpiceLevel())
                .quantity(req.getQuantity())
                .build();

        return ResponseEntity                      // ResponseEntity is ALSO a builder
                .created(URI.create("/orders/1"))
                .header("X-Source", "creational-demo")
                .body(order);
    }
}
```

**Request**
```json
POST /orders
{ "type": "Chicken Dum", "spiceLevel": 3, "quantity": 2 }
```

### Lombok annotations you must know

| Annotation | What it generates |
|---|---|
| `@Builder` | The builder class and `builder()` method |
| `@Builder.Default` | Default value for a field in the builder |
| `@Singular` | Add-one-by-one methods for collection fields |
| `@Builder(toBuilder = true)` | `obj.toBuilder()`, to **copy and tweak** an object (see Prototype) |
| `@NonNull` | Null check at build or construction |
| `@Jacksonized` | Lets Jackson use the builder for JSON deserialisation |
| `@Getter` / `@Setter` | Getters / setters |
| `@ToString` / `@EqualsAndHashCode` | `toString()` / `equals()` + `hashCode()` |
| `@Value` | Immutable class (everything `private final`) |
| `@Data` | `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor` |
| `@AllArgsConstructor` / `@NoArgsConstructor` / `@RequiredArgsConstructor` | Constructors |

### Builders already inside Spring (you use these daily)

```java
// 1. ResponseEntity
ResponseEntity.ok().header("X-Id", "1").body("hello");

// 2. UriComponentsBuilder
URI uri = UriComponentsBuilder.fromUriString("https://api.example.com")
        .path("/users/{id}")
        .queryParam("active", true)
        .buildAndExpand(42)
        .toUri();
// https://api.example.com/users/42?active=true

// 3. RestClient (Spring 6.1+)
RestClient client = RestClient.builder()
        .baseUrl("https://api.example.com")
        .defaultHeader("Accept", "application/json")
        .build();

// 4. Security / test builders
// http.authorizeHttpRequests(...).build();   MockMvcRequestBuilders.get("/x")...
```

> **Interview tip:** If asked "Where does Spring use Builder?", answer: `ResponseEntity`, `UriComponentsBuilder`, `RestClient.builder()`, `WebClient.builder()` and `MockMvcRequestBuilders`.

---

## 9.7 Prototype in Spring Boot

### Version A: Spring's `prototype` scope (a new object every time)

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)   // same as @Scope("prototype")
public class Zombie {
    private int x, y;

    public Zombie() {
        System.out.println("Created a new Zombie");
    }

    public void setPosition(int x, int y) { this.x = x; this.y = y; }
    public String toString() { return "Zombie at (" + x + "," + y + ")"; }
}
```

```java
@Component
@RequiredArgsConstructor
public class GameRunner implements CommandLineRunner {
    private final ApplicationContext ctx;

    public void run(String... args) {
        Zombie z1 = ctx.getBean(Zombie.class);
        Zombie z2 = ctx.getBean(Zombie.class);
        System.out.println(z1 == z2);      // false
    }
}
```

**Output**
```
Created a new Zombie
Created a new Zombie
false
```

> **Very important distinction:** Spring's prototype scope **creates a fresh object each time via the constructor**. It does **not clone** an existing one. So it is *not* the GoF Prototype pattern. It only shares the idea of "not a singleton". It will not save you from slow setup.

### The prototype-inside-singleton trap

If a **singleton** injects a **prototype** directly, the prototype is created **only once** (at injection time), so it behaves like a singleton. The fix is `ObjectProvider`:

```java
@Service
@RequiredArgsConstructor
public class SpawnService {

    private final ObjectProvider<Zombie> zombieProvider;   // a "factory handle"

    public Zombie spawn(int x, int y) {
        Zombie z = zombieProvider.getObject();   // NEW zombie on every call
        z.setPosition(x, y);
        return z;
    }
}
```

(Other options: `@Lookup` method injection, or `@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)`.)

### Version B: True Prototype (clone) using Lombok `toBuilder`

Load the heavy object once, then copy it and change only a few fields.

```java
@Getter
@ToString
@Builder(toBuilder = true)          // enables enemy.toBuilder()
public class Enemy {
    private final String type;
    private final int health;
    private final int x;
    private final int y;
}
```

```java
Enemy prototype = Enemy.builder().type("Zombie").health(100).build();   // heavy setup ONCE

Enemy z1 = prototype.toBuilder().x(1).y(1).build();   // copy + tweak
Enemy z2 = prototype.toBuilder().x(5).y(9).build();
Enemy z3 = prototype.toBuilder().x(8).y(3).build();

System.out.println(z1);
System.out.println(z2);
System.out.println(z3);
```

**Output**
```
Enemy(type=Zombie, health=100, x=1, y=1)
Enemy(type=Zombie, health=100, x=5, y=9)
Enemy(type=Zombie, health=100, x=8, y=3)
```

> `toBuilder()` makes a **shallow copy**. If a field is a mutable object (like a `List`), the copy shares it with the original. Deep copy needs manual work (copy constructor, or serialisation).

### Prototype scope vs GoF Prototype

| | Spring `@Scope("prototype")` | GoF Prototype |
|---|---|---|
| How new object is made | Calls the constructor again | Copies an existing object |
| Saves setup cost? | No | Yes |
| Who creates it | The container | The object itself (`copy()` / `clone()`) |

---

## 9.8 Annotation Cheat Sheet

| Annotation | Package / source | Purpose | Related pattern |
|---|---|---|---|
| `@SpringBootApplication` | Spring Boot | Entry point (config + auto-config + scan) | All |
| `@Component`, `@Service`, `@Repository` | Spring | Register a class as a bean | Singleton |
| `@Configuration` | Spring | Class holding `@Bean` methods | Factory |
| `@Bean` | Spring | Factory method returning a bean | Factory Method |
| `@Scope` | Spring | Set the bean scope | Singleton / Prototype |
| `@Lazy` | Spring | Create the bean on first use | Singleton |
| `@Primary` | Spring | Default among many candidates | Factory |
| `@Qualifier` | Spring | Pick a specific bean by name | Factory |
| `@Profile` | Spring | Bean only in a given profile | Abstract Factory |
| `@ConditionalOnProperty` | Spring Boot | Bean only if property matches | Abstract Factory |
| `@ConditionalOnMissingBean` | Spring Boot | Bean only if none exists | Factory |
| `@Autowired` | Spring | Inject a dependency (optional on a single constructor) | DI |
| `@Value("${x}")` | Spring | Inject a property value | Config |
| `@PostConstruct` / `@PreDestroy` | Jakarta | Lifecycle callbacks | Singleton |
| `@DependsOn` | Spring | Control creation order | Singleton |
| `@RequiredArgsConstructor` | Lombok | Constructor injection without boilerplate | DI |
| `@Builder`, `@Singular`, `@Builder.Default`, `@Jacksonized` | Lombok | Builder pattern | Builder |
| `@Builder(toBuilder = true)` | Lombok | Copy-and-modify | Prototype |
| `@Value` (Lombok) | Lombok | Immutable object | Builder |

> **Watch out:** there are **two different `@Value`s**: Lombok's `@Value` (an immutable class) and Spring's `@Value("${prop}")` (injects a property). Don't mix them up in interviews.

### Three ways of dependency injection

```java
// 1. Constructor injection (RECOMMENDED: final fields, easy to test)
@Service
@RequiredArgsConstructor
class A { private final B b; }

// 2. Setter injection (for optional dependencies)
@Service
class C { private D d; @Autowired public void setD(D d) { this.d = d; } }

// 3. Field injection (AVOID: hard to test, hides dependencies)
@Service
class E { @Autowired private F f; }
```

---

## 9.9 Testing: the Payoff of Creational Patterns

**Without Spring:** pass a fake through the constructor.
```java
OrderService test = new OrderService(msg -> System.out.println("[TEST] " + msg));
```

**With Spring:** replace a bean with a mock.
```java
@SpringBootTest
class OrderServiceTest {

    @MockitoBean                 // Spring Framework 6.2+/Boot 3.4+ (older projects use @MockBean)
    private Notifier notifier;

    @Autowired
    private OrderService orderService;

    @Test
    void sendsNotification() {
        orderService.placeOrder();
        Mockito.verify(notifier).send("Your order is confirmed");
    }
}
```

| Test annotation | Use |
|---|---|
| `@SpringBootTest` | Start the full context |
| `@MockitoBean` (new) / `@MockBean` (old) | Replace a bean with a Mockito mock |
| `@ActiveProfiles("test")` | Activate the `test` profile (e.g. the fake `Notifier`) |
| `@TestConfiguration` | Extra beans only for tests |

---

## 9.10 Spring Interview Q&As (continuing from Q40)

**Q41. What is the default scope of a Spring bean?**
**A.** **Singleton**: one instance per Spring container.

**Q42. Is a Spring singleton the same as the GoF Singleton?**
**A.** No. GoF Singleton means one instance per **JVM / class loader**, enforced by a private constructor. Spring's means one instance per **ApplicationContext**, enforced by the container. If you create two contexts, you get two instances.

**Q43. Is a Spring singleton bean thread-safe?**
**A.** Not automatically. Spring only guarantees a single instance. If the bean has mutable state, you must handle thread safety yourself. Best practice: keep singleton beans **stateless**.

**Q44. Name all bean scopes.**
**A.** `singleton`, `prototype`, and for web apps `request`, `session`, `application` (and `websocket`).

**Q45. Which creational patterns does Spring use internally?**
**A.** **Singleton** (default bean scope), **Factory** (`BeanFactory`, `ApplicationContext`, `FactoryBean`, `@Bean` methods), **Builder** (`ResponseEntity`, `UriComponentsBuilder`, `RestClient.builder()`), **Prototype** (prototype scope, loosely).

**Q46. `@Component` vs `@Bean`: what's the difference?**
**A.** `@Component` goes on a **class** and is picked up by component scanning. `@Bean` goes on a **method** inside a `@Configuration` class, and its return value becomes the bean. Use `@Bean` for third-party classes you cannot edit, or when construction needs custom logic.

**Q47. `@Primary` vs `@Qualifier`?**
**A.** When several beans of one type exist, `@Primary` marks a **default** winner. `@Qualifier("name")` at the injection point **explicitly picks** one. `@Qualifier` overrides `@Primary`.

**Q48. `BeanFactory` vs `ApplicationContext`?**
**A.** `BeanFactory` is the basic container (lazy creation, bean lookup). `ApplicationContext` extends it and adds events, internationalisation, annotation support, auto-registration of post-processors, and **eager** singleton creation. In practice we always use `ApplicationContext`.

**Q49. `BeanFactory` vs `FactoryBean`?**
**A.** `BeanFactory` is the **container**. `FactoryBean<T>` is a **bean that produces another object** (its `getObject()` result is what gets injected).

**Q50. How do you inject a prototype bean into a singleton so you get a new one each time?**
**A.** Use `ObjectProvider<T>` (call `getObject()`), or `@Lookup` method injection, or a scoped proxy (`proxyMode = ScopedProxyMode.TARGET_CLASS`). Direct injection gives only one prototype instance, created at wiring time.

**Q51. How do you add a new payment type with no change to the factory in Spring?**
**A.** Annotate the new class `@Component("wallet")`. Because the factory injects `Map<String, Payment>`, Spring adds the new bean to the map automatically. This fully respects the **Open/Closed Principle**.

**Q52. Why is constructor injection preferred over field injection?**
**A.** Fields can be `final` (immutable), dependencies are visible, the class is easy to test (just call `new` with fakes), and it fails fast on a missing dependency. Field injection hides dependencies and needs Spring or reflection to test.

**Q53. `@Data` vs `@Value` vs `@Builder`?**
**A.** `@Data` makes a mutable class (getters, setters, `equals`, `hashCode`, `toString`). Lombok `@Value` makes an **immutable** class. `@Builder` only adds the builder; it is usually combined with `@Value` or `@Getter`.

**Q54. How do you switch between implementations by environment?**
**A.** Use `@Profile("dev")` / `@Profile("prod")` for profile-based beans, or `@ConditionalOnProperty` for property-based switching. That is the **Abstract Factory** idea done by configuration.

**Q55. What does `@SpringBootApplication` contain?**
**A.** Three annotations: `@Configuration` (this class can declare beans), `@EnableAutoConfiguration` (Boot configures beans based on the classpath), and `@ComponentScan` (finds `@Component` classes).

---

### Summary table: plain Java vs Spring Boot

| Pattern | Plain Java way | Spring Boot way |
|---|---|---|
| Singleton | Private constructor + `getInstance()` + `volatile` | `@Component` (default scope) |
| Factory Method | `Factory.create(type)` with `switch` | `@Bean` methods, or `Map<String, Interface>` injection |
| Abstract Factory | `ThemeFactory` interface + manual choice | `@ConditionalOnProperty` / `@Profile` |
| Builder | Hand-written `Builder` inner class | Lombok `@Builder` (+ `@Singular`, `@Builder.Default`) |
| Prototype | Copy constructor / `clone()` | `toBuilder = true`; `@Scope("prototype")` for "new each time" |

**One-line takeaway for interviews:** *"In plain Java I write the creational pattern by hand. In Spring Boot, the container and annotations do most of it, but I still need to know why it works."*

---

## 10. Sources

- Indeed Career Guide: *Design Pattern Interview Questions* (updated Nov 2025)
- Colorado State University, CS 314: *Interview Questions on Design Patterns*
- Manish Salunke (Medium): *30 Design Patterns Interview Questions and Answers*
- Educative: *Top Design Patterns Interview Questions*
- Naukri Code360: *Design Patterns Interview Questions 2025*
- Head First Design Patterns study notes (OCP, DIP, loose coupling, factories encapsulate creation)
- LLD notes on why creational patterns manage object creation
- Spring Framework and Spring Boot reference documentation (bean scopes, `@Bean`, conditional annotations)
- Project Lombok documentation (`@Builder`, `@Singular`, `@Jacksonized`)
- Your course transcript (creational overview, factory/car analogy, Builder constructor-combinations, importance of Singleton)

The code examples, Hyderabad-style real-world scenarios, Q30 to Q40 and the Spring Boot section were written for this guide and are not copied from those sources. Please run each code example yourself once; typing and running code is the best way to remember it for interviews.

*All the best for your interviews!*