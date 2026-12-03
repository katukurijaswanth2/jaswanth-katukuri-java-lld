# Encapsulation

> **Bundle data and the methods that operate on it into one unit (class), and restrict direct access to the data.** Like a medicine capsule: you use it, you don't touch the contents.

## How to achieve it in Java
1. Make fields `private` (**data hiding**).
2. Expose **public getters/setters** (or better, behavior methods) for **controlled** access.
3. Put validation/business rules inside those methods.

```java
public class BankAccount {
    private double balance;                 // hidden

    public double getBalance() { return balance; }   // read-only access

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Invalid amount");
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount <= 0 || amount > balance)
            throw new IllegalArgumentException("Invalid / insufficient");
        balance -= amount;
    }
}
```
Nobody can write `account.balance = 1_000_000;`. Changes only go through your rules.

## Key features
| Feature | Meaning |
|---|---|
| **Data hiding** | `private` state; no direct access |
| **Controlled access** | Getters/setters/methods with validation |
| **Modularity** | Data and behavior live together; internals can change freely |
| **Security & integrity** | Invalid states are prevented |
| **Flexibility** | Change a setter's logic (e.g. add fees) without touching callers |

## Advantages
- **Data integrity & security**
- **Easy maintenance**: change logic in one method
- **Flexibility**: e.g. add transaction fees later (better: Strategy pattern, covered later)
- **Readability**: `deposit()` / `withdraw()` communicate intent

## Disadvantages
- Boilerplate (getters/setters), minor overhead. Worth it for safety.
- Extra complexity (as with all LLD).

## Access modifiers (the tools of encapsulation)

| Modifier | Class | Package | Subclass (other pkg) | World |
|---|:-:|:-:|:-:|:-:|
| `private` | ✅ | ❌ | ❌ | ❌ |
| default | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

## Good practice
- Don't blindly generate a setter for every field. Prefer **intent-revealing methods** (`deposit`) over `setBalance`.
- Don't return internal mutable objects directly (return a copy / unmodifiable view). See [immutable-objects](../immutable-objects/README.md).

## Interview Q&A
- **How is encapsulation achieved?** Private fields + public methods.
- **Can encapsulation be broken?** Yes, via **reflection** (`setAccessible(true)`), but that's an intentional bypass.
- **Encapsulation vs abstraction?** Encapsulation = protecting data/hiding state; abstraction = hiding implementation complexity behind a simple contract.
- **Is a class with all getters/setters really encapsulated?** Not necessarily; if setters allow any value, it's just public fields in disguise.