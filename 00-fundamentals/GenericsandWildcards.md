# Generics and Wildcards (bonus topic from the lecture)

> **Generics** parameterize types so one piece of code works for many types **with compile-time type safety**.

## Why generics?
- **Type safety**: errors surface at compile time, not as `ClassCastException` at runtime.
- **Reusability**: no duplicate code per type.
- **No manual casting.**
- Cleaner, more readable code.

Without generics:
```java
List list = new ArrayList();
list.add("hello");
list.add(10);                      // allowed
String s = (String) list.get(1);   // ClassCastException at runtime
```
With generics:
```java
List<String> list = new ArrayList<>();
list.add("hello");
// list.add(10);                   // compile error
```

## Generic method
```java
static <T> void display(T value) { System.out.println(value); }
display(11); display("Hi"); display(3.14);
```

## Generic class
```java
class Box<T> {
    private T value;
    Box(T value) { this.value = value; }
    T get() { return value; }
}
Box<Integer> b = new Box<>(15);
// b = new Box<>("x");   // compile error with Box<Integer>
```

### Multiple type parameters
```java
class Pair<T, U> {
    T first; U second;
    Pair(T f, U s) { first = f; second = s; }
}
Pair<String, Integer> p = new Pair<>("age", 25);
```

**Restrictions:** generics work only with **reference types** (`Integer`, not `int`; autoboxing helps).

### Bounded type parameter
```java
static <T extends Number> double sum(List<T> list) { ... }
```

---

## Wildcards (`?`): unknown type

| Wildcard | Syntax | Meaning | Use for |
|---|---|---|---|
| Unbounded | `List<?>` | any type | type is irrelevant (e.g. print) |
| Upper bounded | `List<? extends Number>` | Number or subclass | **Read only** (PECS: Producer Extends) |
| Lower bounded | `List<? super Integer>` | Integer or superclass | **Write** (PECS: Consumer Super) |

```java
static void printAll(List<?> list) {
    for (Object o : list) System.out.println(o);
}

static double sum(List<? extends Number> list) {   // reading
    double s = 0;
    for (Number n : list) s += n.doubleValue();
    return s;
}

static void addInts(List<? super Integer> list) {  // writing
    list.add(42);
}
```
`sum(List<String>)` → compile error, since `String` doesn't extend `Number`.

**Why can't you add to `List<?>` / `List<? extends Number>`?** The compiler can't guarantee the element type (it could be `List<Double>`), so writes are blocked.

> **PECS**: **P**roducer **E**xtends, **C**onsumer **S**uper.

## Generics vs Wildcards

| | Generics (`T`) | Wildcards (`?`) |
|---|---|---|
| Type | Known, named, fixed | Unknown, flexible |
| Add elements | ✅ | ❌ (except `null`, or `? super X`) |
| Return a typed value | ✅ `T get()` | ❌ returns `Object`/bound |
| Link types across params/return | ✅ | ❌ |
| Best for | Strongly typed reusable code | Flexible **read-only** params |

When to use generics: need type consistency (`<T> void swap(List<T> l)`), return the specific type, add elements.
When to use wildcards: just reading/printing, accept lists of varied types.

## Best practices
- Prefer generics for strongly-typed classes/methods.
- Use `? extends` to read, `? super` to write.
- Avoid wildcards when you need the exact type back (otherwise you end up casting).
- Don't use raw types (`List` without `<>`).