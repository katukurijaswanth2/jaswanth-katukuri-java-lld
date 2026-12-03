# S: Single Responsibility Principle (SRP)

> A class should have **one job**, i.e. **only one reason to change**.

## 1. Problem Statement
Design a bakery system. A `BreadBaker` must bake bread, but the bakery also needs inventory management, supply ordering, customer service and cleaning. How do we organize these so that a change in one area (e.g. inventory rules) doesn't force edits to unrelated code (baking)?

## 2. Bad Implementation
One "god class" does everything:

```java
class BreadBaker {
    void bakeBread()        { System.out.println("Baking bread"); }
    void manageInventory()  { System.out.println("Updating inventory"); }
    void orderSupplies()    { System.out.println("Ordering supplies"); }
    void serveCustomers()   { System.out.println("Serving customers"); }
    void cleanBakery()      { System.out.println("Cleaning bakery"); }
}
```

**Why it's bad**
- It compiles and runs, but `BreadBaker` has **5 reasons to change**.
- Changing inventory logic means editing a class that is supposed to be about baking → risk of breaking unrelated behavior.
- Low readability, growing complexity, harder debugging and testing.
- Many developers touching one file → merge conflicts.

## 3. Refactored Implementation
One class per responsibility:

```java
class BreadBaker {
    void bakeBread() { System.out.println("Baking bread"); }
}

class InventoryManager {
    void manageInventory() { System.out.println("Updating inventory"); }
}

class SupplyOrderManager {
    void orderSupplies() { System.out.println("Ordering supplies"); }
}

class CustomerService {
    void serveCustomers() { System.out.println("Serving customers"); }
}

class BakeryCleaner {
    void cleanBakery() { System.out.println("Cleaning bakery"); }
}

public class Bakery {
    public static void main(String[] args) {
        new BreadBaker().bakeBread();
        new InventoryManager().manageInventory();
        new SupplyOrderManager().orderSupplies();
        new CustomerService().serveCustomers();
        new BakeryCleaner().cleanBakery();
    }
}
```
Each class may have its own private helper methods, as long as they serve **that class's single responsibility**.

## 4. Class Diagram

**Before (violation)**
```mermaid
classDiagram
    class BreadBaker {
        +bakeBread()
        +manageInventory()
        +orderSupplies()
        +serveCustomers()
        +cleanBakery()
    }
```

**After (SRP)**
```mermaid
classDiagram
    class BreadBaker { +bakeBread() }
    class InventoryManager { +manageInventory() }
    class SupplyOrderManager { +orderSupplies() }
    class CustomerService { +serveCustomers() }
    class BakeryCleaner { +cleanBakery() }
```

## 5. Real-World Use Case
**E-commerce `Invoice`**: instead of one class that calculates totals, prints PDFs and writes to the database:

```java
class Invoice            { double calculateTotal() { return 0; } }   // business rule
class InvoicePrinter     { void print(Invoice i) { } }               // presentation
class InvoiceRepository  { void save(Invoice i) { } }                // persistence
```
Switching from PDF to HTML printing, or from MySQL to MongoDB, only touches one class. Typical layering in Spring apps (Controller / Service / Repository) is SRP in action.

## 6. Key Takeaways
- Ask: *"How many reasons does this class have to change?"* More than one → split it.
- Improves **maintainability, readability, testability, cohesion**.
- Changes stay **isolated**: no ripple effects into unrelated code.
- Don't over-split: one cohesive responsibility ≠ one method per class.
- Foundation for the other SOLID principles (ISP is "SRP for interfaces").