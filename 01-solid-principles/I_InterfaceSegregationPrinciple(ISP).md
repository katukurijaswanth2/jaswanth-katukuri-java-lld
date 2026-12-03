# I: Interface Segregation Principle (ISP)

> **No client should be forced to depend on methods it does not use.** Prefer many small, focused interfaces over one "fat" interface.

## 1. Problem Statement
An office needs an all-in-one machine (print + scan + fax) **and** a basic printer that only prints. How do we design the interface(s) so each device implements only what it actually supports?

## 2. Bad Implementation
A single bloated `Machine` interface:

```java
interface Machine {
    void print(Document d);
    void scan(Document d);
    void fax(Document d);
}

class AllInOnePrinter implements Machine {
    public void print(Document d) { System.out.println("Printing"); }
    public void scan(Document d)  { System.out.println("Scanning"); }
    public void fax(Document d)   { System.out.println("Faxing"); }
}

class BasicPrinter implements Machine {
    public void print(Document d) { System.out.println("Printing"); }
    public void scan(Document d)  { throw new UnsupportedOperationException(); } // forced
    public void fax(Document d)   { throw new UnsupportedOperationException(); } // forced
}
```

**Why it's bad**
- `BasicPrinter` must implement `scan` and `fax` with dummy/exception code (also an **LSP** violation).
- Adding `email()` to `Machine` forces **every** implementer to change and recompile.
- Unnecessary dependencies, tight coupling, hard to extend.
- Clients can see and call methods that don't work.

## 3. Refactored Implementation
Segregate by capability and compose as needed:

```java
interface Printer     { void print(Document d); }
interface Scanner     { void scan(Document d); }
interface FaxMachine  { void fax(Document d); }

class BasicPrinter implements Printer {
    public void print(Document d) { System.out.println("Printing"); }
}

class AllInOnePrinter implements Printer, Scanner, FaxMachine {
    public void print(Document d) { System.out.println("Printing"); }
    public void scan(Document d)  { System.out.println("Scanning"); }
    public void fax(Document d)   { System.out.println("Faxing"); }
}

class ScanOnlyDevice implements Scanner {
    public void scan(Document d) { System.out.println("Scanning"); }
}
```
Clients also depend only on what they need:
```java
void printReport(Printer p, Document d) { p.print(d); }   // works for BasicPrinter and AllInOnePrinter
```

## 4. Class Diagram

**Before (violation)**
```mermaid
classDiagram
    class Machine { <<interface>> +print() +scan() +fax() }
    class AllInOnePrinter
    class BasicPrinter
    Machine <|.. AllInOnePrinter
    Machine <|.. BasicPrinter
```

**After (ISP)**
```mermaid
classDiagram
    class Printer { <<interface>> +print() }
    class Scanner { <<interface>> +scan() }
    class FaxMachine { <<interface>> +fax() }
    class BasicPrinter
    class AllInOnePrinter
    Printer <|.. BasicPrinter
    Printer <|.. AllInOnePrinter
    Scanner <|.. AllInOnePrinter
    FaxMachine <|.. AllInOnePrinter
```

## 5. Real-World Use Case
**Worker / employee systems:** a `Worker` interface with `work()`, `eat()`, `sleep()` forces `Robot` to implement `eat()`. Split into `Workable`, `Eatable`, `Sleepable`.

**Animals:** `Duck implements Flyable, Swimmable`; `Dog implements Swimmable`; no dummy `fly()` for dogs.

**Repository layers:** a huge `UserRepository` with read, write, admin and reporting methods → split into `UserReader`, `UserWriter`, so read-only services can't accidentally mutate data.

**JDK examples:** `Runnable`, `Comparable`, `Serializable`, `AutoCloseable` are small, single-purpose interfaces.

## 6. Key Takeaways
- Smell: empty methods or `UnsupportedOperationException` in implementations.
- ISP is essentially **SRP applied to interfaces**.
- Java makes this easy because a class can **implement multiple interfaces**.
- Benefits: higher cohesion, lower coupling, simpler implementations, safer APIs.
- Don't over-fragment into one-method interfaces everywhere; group methods that change together.