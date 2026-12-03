# Immutable Objects

> An object whose **state cannot change after creation**. Examples in Java: `String`, `Integer` (wrapper classes), `LocalDate`, `BigDecimal`, `Optional`.

> Note: this topic is not in your source lecture; it is standard Java/LLD material added for your repo structure.

## Why immutability?
- **Thread-safe** by default: no synchronization needed.
- **Predictable**: no surprise state changes; easier to reason about and debug.
- Safe as **HashMap keys / Set elements** (hashCode never changes).
- Safe to **share and cache** (e.g. String pool).
- Great for value objects (Money, Address, Coordinates), DTOs, config.

## How to make a class immutable (checklist)
1. Declare the class `final` (or make constructors private) so it can't be subclassed and altered.
2. Make all fields `private final`.
3. **No setters.**
4. Initialize everything in the constructor.
5. For **mutable fields** (List, Date, arrays), **defensively copy** on the way in **and** on the way out.

```java
public final class Person {
    private final String name;
    private final int age;
    private final List<String> hobbies;

    public Person(String name, int age, List<String> hobbies) {
        this.name = name;
        this.age = age;
        this.hobbies = new ArrayList<>(hobbies);          // defensive copy in
    }

    public String getName() { return name; }
    public int getAge()     { return age; }
    public List<String> getHobbies() {
        return Collections.unmodifiableList(hobbies);     // protect on the way out
    }

    // "modify" by returning a NEW object
    public Person withAge(int newAge) {
        return new Person(name, newAge, hobbies);
    }
}
```

## Common mistake
```java
public final class Bad {
    private final List<String> items;
    public Bad(List<String> items) { this.items = items; }   // shares caller's list!
    public List<String> getItems() { return items; }         // leaks internal list
}
// caller can still mutate the list -> not truly immutable
```
`final` on a field only prevents **reassignment**, not mutation of the object it points to.

## Modern Java shortcuts
```java
public record Point(int x, int y) {}            // Java 16+: immutable data carrier

List<String> list = List.of("a", "b");          // immutable collections (Java 9+)
```

## Immutable vs Mutable

| | Immutable | Mutable |
|---|---|---|
| State change | New object each time | In place |
| Thread safety | Inherent | Needs sync |
| Performance | More object creation | Cheaper updates |
| Examples | `String`, `LocalDate` | `StringBuilder`, `ArrayList` |

## Immutability in design patterns / LLD
- **Builder pattern** is often used to construct complex immutable objects step by step (uses `this` chaining).
- **Value objects** in domain design (Money, DateRange).
- Helps keep **encapsulation** airtight; see [encapsulation](../encapsulation/README.md).

## Interview Q&A
- **Why is `String` immutable?** Security, thread-safety, caching in the String pool, safe hashCode for map keys.
- **Does `final` make an object immutable?** No. It only locks the reference.
- **How to make a class with a `Date`/`List` field immutable?** Defensive copies in constructor and getters (or unmodifiable wrappers).
- **Why make the class `final`?** A subclass could add mutable state or override getters.
- **Disadvantage?** More object creation (mitigated by JVM optimizations; use `StringBuilder` for heavy string building).