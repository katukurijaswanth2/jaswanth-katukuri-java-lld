# SOLID Principles (Java)

Five foundational design guidelines for **maintainable, scalable, testable, readable** code.

| Letter | Principle | One-liner | Notes |
|---|---|---|---|
| **S** | [Single Responsibility](single-responsibility/README.md) | A class should have one job / one reason to change | Split by responsibility |
| **O** | [Open/Closed](open-closed/README.md) | Open for extension, closed for modification | Add new classes, don't edit old ones |
| **L** | [Liskov Substitution](liskov-substitution/README.md) | A subtype must be usable wherever its parent is expected | No surprise exceptions |
| **I** | [Interface Segregation](interface-segregation/README.md) | Many small focused interfaces > one fat interface | No forced dummy methods |
| **D** | [Dependency Inversion](dependency-inversion/README.md) | Depend on abstractions, not concrete classes | Constructor injection |

## Why they matter
- **Maintainability**: a change in one part has minimal impact on others (loose coupling).
- **Scalability**: new features come from new code, not edits to old code.
- **Testability**: decoupled parts are easy to unit test and mock.
- **Readability**: separation of concerns makes code easier to follow.

> **Interview priority:** SOLID is the one that matters. DRY, KISS and YAGNI are good to know (see [02-dry-kiss-yagni](../02-dry-kiss-yagni/README.md)) but are rarely asked in depth.

## How they connect
- SRP → high **cohesion**.
- OCP → achieved with **abstraction + polymorphism** (interfaces, Strategy pattern).
- LSP → keeps **inheritance** honest, so polymorphism is safe.
- ISP → SRP applied to **interfaces**.
- DIP → **loose coupling** + dependency injection, enabling OCP and testing.