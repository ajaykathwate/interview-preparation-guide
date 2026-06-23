# Java Backend Engineer (SDE-2) — Interview Preparation Guide

> Written as a mentoring guide. Read this the night before. This is not documentation — it's the conversation a senior engineer would have with you to make sure you're thinking right.

---

## ⚡ 10-Minute Cheat Sheet — Read This First

> Scan this before your interview. Every row is a decision trigger. If you need depth, jump to the full section below.

---

### OOP — Quick Recall

| Concept | One-Line Intuition | Java Hook | Interview Trigger Word |
|---|---|---|---|
| **Class** | Blueprint / design doc | `class Order {}` | "What is a class?" |
| **Object** | Instance living on the heap | `new Order(...)` | "Heap vs Stack?" |
| **Reference** | Pointer to the object, not the object itself | `Order o1 = o2` → same object | "`==` vs `.equals()`?" |
| **Encapsulation** | Private data + controlled access methods | `private` fields + public methods | "Why getters/setters?" → Wrong answer: "to access fields." Right: "to control state changes." |
| **Abstraction** | Expose *what*, hide *how* | `interface` / `abstract class` | "Abstract class vs Interface?" → State needed? → abstract class. Contract only? → interface. |
| **Inheritance** | Is-a relationship, enables polymorphism | `extends` | "Why only single inheritance?" → Diamond problem. |
| **Polymorphism** | Same call, different runtime behaviour | `@Override` + parent reference | "How does JVM decide which method?" → Dynamic dispatch at runtime. |
| **Overloading** | Same name, different params | Compile-time | "Overloading vs Overriding?" |
| **Overriding** | Subclass redefines parent method | Runtime | Can't override: `static`, `private`, `final` methods |

---

### Collections — What to Use When

| Need | Use | Why / Key Detail |
|---|---|---|
| Fast random access, dynamic size | `ArrayList` | O(1) get, O(n) insert-middle. Default list choice. |
| Fast insert/remove at both ends | `ArrayDeque` | Better cache than LinkedList. Use as Queue AND Stack. |
| Priority / min-max ordering | `PriorityQueue` | Min-heap by default. `Comparator.reverseOrder()` for max. O(log n) insert/remove. |
| Unique elements, fast lookup | `HashSet` | O(1) avg. No order. |
| Unique + insertion order | `LinkedHashSet` | Like HashSet but remembers insertion order. |
| Unique + sorted, range queries | `TreeSet` | O(log n). `headSet()`, `tailSet()`, `subSet()`. Null not allowed. |
| Key-value, fast lookup | `HashMap` | O(1) avg. Buckets → linked list → tree (at 8 entries). Load factor 0.75. |
| Key-value + insertion order / LRU | `LinkedHashMap` | Access-order mode → LRU cache in 5 lines. |
| Key-value + sorted keys, range | `TreeMap` | O(log n). `floorKey()`, `ceilingKey()`, `subMap()`. |
| Thread-safe key-value | `ConcurrentHashMap` | Per-bucket lock. Reads lock-free. Never use `Hashtable`. |
| Thread-safe list (read-heavy) | `CopyOnWriteArrayList` | Copies array on every write. Good for rarely-updated lists. |
| Stack (LIFO) | `ArrayDeque` (use `push`/`pop`) | Never use `Stack` class — it extends Vector (legacy). |
| Queue (FIFO) | `ArrayDeque` (use `offer`/`poll`) | `offer` won't throw; `add` throws on capacity. |

---

### Collections — Internal Working Cheat

| Collection | Backed By | Resize Trigger | Null? | Thread-Safe? |
|---|---|---|---|---|
| ArrayList | Array | Capacity exceeded → 1.5x grow | Yes | No |
| ArrayDeque | Circular array | Capacity exceeded → 2x grow | No | No |
| HashMap | Array of buckets | Load factor > 0.75 → 2x resize | 1 null key | No |
| LinkedHashMap | HashMap + linked list | Same as HashMap | 1 null key | No |
| TreeMap | Red-Black tree | Never (tree grows) | No | No |
| HashSet | HashMap internally | Same as HashMap | 1 null | No |
| TreeSet | TreeMap internally | Never | No | No |
| PriorityQueue | Heap (array) | Capacity exceeded | No | No |
| ConcurrentHashMap | Segmented buckets | Like HashMap | No | Yes |

---

### Sorting — Decision Table

| Scenario | Use | Why |
|---|---|---|
| General sorting of primitive array | `Arrays.sort(int[])` | Dual-Pivot QuickSort — fastest in practice |
| General sorting of object list | `Collections.sort()` or `list.sort()` | TimSort — stable, O(n log n) |
| Large array, parallel machine | `Arrays.parallelSort()` | Uses ForkJoin — worth it above ~10k elements |
| Sort by custom field | `Comparator.comparing(Class::getField)` | Chain with `.thenComparing()` |
| Class has natural order | Implement `Comparable<T>` | Override `compareTo()` |
| Need stable sort guarantee | Any object sort in Java | TimSort is always stable |
| Guaranteed O(n log n) worst case | Merge Sort / TimSort | QuickSort can degrade to O(n²) on bad pivots |

| Algorithm | Best | Avg | Worst | Space | Stable | Use In Interviews |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | Only to show you know it |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Fewest swaps |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | Small / nearly sorted data |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Linked lists, stable needed |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | General use, primitives |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | In-place + guaranteed O(n log n) |

---

### Searching — Quick Recall

| Algorithm | When to Use | Complexity | Requires |
|---|---|---|---|
| Linear Search | Unsorted / small data | O(n) | Nothing |
| Binary Search | Sorted data | O(log n) | Sorted array + random access |
| `Arrays.binarySearch()` | Built-in on sorted array | O(log n) | Returns `-(insertion point)-1` if not found |
| Binary search on answer space | Min/max optimization problems | O(log n × check) | Monotonic condition |

---

### SOLID — One-Line Each + Violation Signal

| Principle | One-Line Rule | Violation Signal | Fix Pattern |
|---|---|---|---|
| **S** — Single Responsibility | One class = one reason to change | Class name has "And" in it, or does DB + Email + PDF | Extract to separate classes |
| **O** — Open/Closed | Extend without modifying | `if type == X ... else if type == Y` in core logic | Strategy / Polymorphism |
| **L** — Liskov Substitution | Subtypes must honour parent's contract | Subclass throws `UnsupportedOperationException` | Rethink the hierarchy |
| **I** — Interface Segregation | Don't force clients to implement what they don't need | Interface has methods some implementors leave empty | Split into smaller interfaces |
| **D** — Dependency Inversion | Depend on abstractions, not concretions | `new MySQLRepo()` inside a service class | Constructor injection + interface |

---

### Other Principles — One-Line Decision Guide

| Principle | When Violated | Quick Fix |
|---|---|---|
| **DRY** | Same logic in 3 places | Extract to shared method / class |
| **KISS** | 200-line method to solve a simple problem | Simplify, then simplify again |
| **YAGNI** | Built feature "we might need someday" | Delete it. Requirements will change. |
| **Composition > Inheritance** | Deep inheritance chains, overriding everything | Hold a reference instead of extending |
| **High Cohesion** | Class does 6 unrelated things | Break it up |
| **Low Coupling** | Change in class A breaks class B | Program to interfaces, use DI |
| **Separation of Concerns** | Controller queries DB directly | Controller → Service → Repository layers |
| **DI / IoC** | `new Dependency()` inside business class | Inject via constructor; let framework manage lifecycle |
| **Fail Fast** | Invalid state discovered 10 steps later | Validate at entry point, throw immediately |
| **Law of Demeter** | `a.getB().getC().doThing()` | Add a method to `a` that encapsulates the chain |

---

### Java 8+ — Quick Recall

| Feature | When to Use | Key Syntax / Method |
|---|---|---|
| Lambda | Pass behaviour inline | `(a, b) -> a + b` |
| Method reference | Lambda calling one existing method | `String::toUpperCase`, `System.out::println` |
| `Predicate<T>` | Filter / boolean condition | `.and()`, `.or()`, `.negate()` |
| `Function<T,R>` | Transform T → R | `.andThen()`, `.compose()` |
| `Consumer<T>` | Side effect, no return | `.andThen()` |
| `Supplier<T>` | Lazy value / object creation | `.get()` |
| Stream pipeline | Bulk operations on collections | `.filter().map().collect()` |
| `flatMap` | Flatten nested collections | `o -> o.getItems().stream()` |
| `groupingBy` | Group into Map | `Collectors.groupingBy(Order::getStatus)` |
| `Optional` | Return type when result may be absent | `.map()`, `.orElseGet()`, `.orElseThrow()` |
| Parallel stream | Large + CPU-bound + stateless ops | `.parallelStream()` |

---

### Strings — Quick Recall

| Scenario | Use | Key Detail |
|---|---|---|
| String comparison | `.equals()` never `==` | `==` compares references |
| Build string in loop | `StringBuilder.append()` | `+` creates O(n) garbage objects |
| Thread-safe string building | `StringBuffer` | Rarely needed — prefer StringBuilder + sync |
| Pool vs heap | `"abc"` → pool, `new String("abc")` → heap | Use `.intern()` to force pool |
| Strip whitespace | `.strip()` (Java 11) | Better than `.trim()` — Unicode-aware |
| Split on delimiter | `.split(",")` | Returns `String[]` |
| Char frequency | `str.toCharArray()` + HashMap | Classic interview pattern |
| Palindrome check | `StringBuilder.reverse()` + `.equals()` | Strip non-alphanumeric first |
| Anagram check | `Arrays.sort(charArray)` + `Arrays.equals()` | O(n log n) |

---

### HashMap LLD — 60-Second Mental Model

| Step | What Happens | Key Formula |
|---|---|---|
| **Bucket index** | `hash(key) & (capacity - 1)` | Works because capacity = power of 2 |
| **Bit spreading** | `h ^ (h >>> 16)` | Mixes high bits into low bits |
| **Collision** | Linked list at bucket | → Red-Black tree when chain ≥ 8 |
| **Insert** | Walk chain, update if key exists; else add at head | O(1) amortized |
| **Get** | Find bucket, walk chain, `equals()` match | O(1) avg, O(n) worst |
| **Resize trigger** | `size / capacity > 0.75` | Double capacity, rehash all |
| **Rehash** | All entries get new index with new capacity | O(n) but rare → amortized O(1) |
| **Null key** | Handled separately, goes to bucket 0 | One null key allowed |

---

## Table of Contents

1. [Java Fundamentals — OOP Done Right](#1-java-fundamentals--oop-done-right)
2. [Java Collections Framework](#2-java-collections-framework)
3. [Collections Utility Libraries](#3-collections-utility-libraries)
4. [Searching Algorithms](#4-searching-algorithms)
5. [Sorting Algorithms](#5-sorting-algorithms)
6. [SOLID Principles](#6-solid-principles)
7. [Other Design Principles](#7-other-design-principles)
8. [Java 8+ Features — Streams, Lambdas, Optional](#8-java-8-features--lambdas-streams-optional)
9. [String Handling — Immutability, Pool, and Performance](#9-string-handling--immutability-pool-and-performance)
10. [HashMap — Build It From Scratch (LLD Interview)](#10-hashmap--build-it-from-scratch-lld-interview)

---

## 1. Java Fundamentals — OOP Done Right

### The Problem OOP Solves

Before OOP, large programs were a mess of global state and functions that could touch anything. A change in one part could silently break another. OOP was invented to model real-world systems — to give data and behaviour a home together, and to enforce boundaries between components. Java was built from the ground up on this idea.

---

### Class and Object

A **class** is a blueprint. An **object** is the thing built from it. Think of a class as the design document for a food delivery order, and each actual order a customer places is an object.

```java
public class Order {
    private String orderId;
    private String restaurantName;
    private double totalAmount;
    private String status;

    public Order(String orderId, String restaurantName, double totalAmount) {
        this.orderId = orderId;
        this.restaurantName = restaurantName;
        this.totalAmount = totalAmount;
        this.status = "PLACED";
    }

    public void updateStatus(String newStatus) {
        this.status = newStatus;
    }

    public String getStatus() { return status; }
}
```

When you call `new Order(...)`, the JVM allocates heap memory for the object and calls the constructor. The variable holding it is just a **reference** — a pointer to where the object lives. Two references can point to the same object, which is why `==` compares references, not values. You almost always want `.equals()`.

---

### Object Creation and Lifecycle

The JVM object lifecycle:

1. **Class Loading** — JVM loads the `.class` file into method area
2. **Memory Allocation** — JVM allocates space on heap
3. **Default Initialization** — fields set to `0`, `false`, `null`
4. **Constructor Execution** — your code runs
5. **Reference Assignment** — the variable now points to the object

Objects become eligible for **Garbage Collection** when no live references point to them. You don't manage this manually — the GC handles it. Never rely on `finalize()` for cleanup (deprecated in Java 9, removed later). Use `try-with-resources` or explicit close methods instead.

**Interview trap:** What happens to an object when its reference goes out of scope? It becomes GC-eligible but is not immediately collected. The GC decides when.

---

### Inheritance

Inheritance lets one class extend another, inheriting its fields and methods. The real value isn't code reuse — it's expressing an **is-a** relationship that enables polymorphism.

```java
// In a ride-sharing system
public abstract class Vehicle {
    protected String vehicleId;
    protected String driverName;
    
    public Vehicle(String vehicleId, String driverName) {
        this.vehicleId = vehicleId;
        this.driverName = driverName;
    }
    
    public abstract double calculateFare(double distanceKm);
    
    public String getDriverName() { return driverName; }
}

public class Bike extends Vehicle {
    public Bike(String vehicleId, String driverName) {
        super(vehicleId, driverName);
    }
    
    @Override
    public double calculateFare(double distanceKm) {
        return distanceKm * 8.0; // ₹8 per km
    }
}

public class Cab extends Vehicle {
    private boolean isAC;
    
    public Cab(String vehicleId, String driverName, boolean isAC) {
        super(vehicleId, driverName);
        this.isAC = isAC;
    }
    
    @Override
    public double calculateFare(double distanceKm) {
        double base = distanceKm * 15.0;
        return isAC ? base * 1.2 : base;
    }
}
```

Java supports only **single inheritance** for classes (a class can extend one class), but **multiple inheritance** through interfaces. This avoids the diamond problem. 

The `super` keyword accesses the parent class constructor or method. Always call `super(...)` as the **first line** of a child constructor when the parent has no no-arg constructor.

---

### Abstraction

Abstraction means exposing **what** something does, not **how**. It hides complexity behind clean interfaces.

You have two tools in Java:

**Abstract classes** — use when you have shared state or partial implementation. Can have constructors, instance fields, both abstract and concrete methods.

**Interfaces** — use when you want to define a contract. Since Java 8, interfaces can have `default` and `static` methods. Since Java 9, `private` methods too.

**Data Hiding** is part of abstraction. The internal implementation details — how a `BankAccount` calculates interest, how an `Order` manages state transitions — stay private. The outside world only sees the intent.

```java
public interface PaymentProcessor {
    boolean processPayment(double amount, String currency);
    default String getSupportedCurrencies() {
        return "INR,USD,EUR";
    }
}

public abstract class BankPayment implements PaymentProcessor {
    protected String accountNumber;
    
    // Shared implementation — subclasses still pick the payment channel
    protected void logTransaction(double amount) {
        System.out.println("Transaction logged: " + amount);
    }
}
```

**When to use abstract class vs interface?**
- If you need shared state (fields) → abstract class
- If multiple unrelated classes need the same contract → interface
- If you need multiple inheritance → interfaces
- In modern Java (8+), prefer interfaces with default methods unless you truly need state

---

### Encapsulation

Encapsulation bundles data and behaviour together and **controls access** to both. It's not just about adding getters and setters — that's a common mistake that defeats the purpose.

Bad encapsulation:
```java
public class BankAccount {
    public double balance; // anyone can set this to anything
}
```

Good encapsulation:
```java
public class BankAccount {
    private double balance;
    private List<String> transactionHistory = new ArrayList<>();
    
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive");
        balance += amount;
        transactionHistory.add("DEPOSIT: " + amount);
    }
    
    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;
        transactionHistory.add("WITHDRAWAL: " + amount);
    }
    
    public double getBalance() { return balance; }
    // No setBalance() — balance can only change through controlled operations
}
```

The account controls its own state. No external class can set the balance to `-99999`. That's real encapsulation.

**Interview question:** "What's the difference between encapsulation and data hiding?" Data hiding is part of encapsulation. Encapsulation = binding data + methods together. Data hiding = restricting access using access modifiers. One implies the other but they're not the same thing.

---

### Polymorphism

Polymorphism means "many forms." A single reference type can behave differently at runtime depending on what actual object it points to. This is what makes OOP powerful for extensibility.

**Compile-time polymorphism (Method Overloading)** — same method name, different parameters, resolved at compile time.

**Runtime polymorphism (Method Overriding)** — subclass redefines parent method, the JVM decides at runtime which version to call based on the actual object type.

```java
// From our ride-sharing example:
Vehicle v1 = new Bike("B001", "Ramesh");
Vehicle v2 = new Cab("C001", "Suresh", true);

// Same method call, different behaviour — runtime polymorphism
System.out.println(v1.calculateFare(10)); // 80.0
System.out.println(v2.calculateFare(10)); // 180.0

// Overloading example in same class
public class NotificationService {
    public void send(String userId, String message) { /* ... */ }
    public void send(String userId, String message, String channel) { /* ... */ }
    public void send(List<String> userIds, String message) { /* ... */ }
}
```

**The key insight:** the variable type determines *what methods you can call*. The actual object type determines *which version runs*. This is **dynamic dispatch**.

**Common interview follow-up:** Can constructors be overridden? No — constructors are not inherited, so they can't be overridden. Can static methods be overridden? No — static methods are resolved at compile time (method hiding, not overriding). Can private methods be overridden? No — they're not visible to subclasses.

---

## 2. Java Collections Framework

### Why Collections Exist

Before the Collections Framework (Java 2), you had arrays and a handful of inconsistent legacy classes like `Vector` and `Hashtable`. Arrays have a fixed size and no built-in algorithms. Every developer was reinventing the same data structures. The Collections Framework standardized this: a hierarchy of interfaces with multiple implementations, all sharing common algorithms.

The core interfaces: `Collection → List, Set, Queue` and `Map` (doesn't extend Collection).

---

### Arrays

Not a Collection class, but the foundation of everything. A contiguous block of memory holding elements of the same type.

- **Time:** O(1) access by index, O(n) search, O(n) insert/delete (shifting required)
- **Fixed size** — once created, cannot grow
- **Memory efficient** — no object overhead per element for primitives
- **Cache-friendly** — contiguous memory means better CPU cache utilization

Use arrays when: you know the size upfront, performance is critical, you're working with primitives, or you need multi-dimensional data. Every other collection adds overhead.

---

### ArrayList

ArrayList solves the fixed-size problem by wrapping a dynamic array. Internally, it starts with a default capacity of 10 and doubles (grows by 50% in Java 8+) when full. Resizing copies the entire backing array — O(n) but amortized O(1) for add.

```java
List<String> menu = new ArrayList<>();
menu.add("Pizza");       // O(1) amortized
menu.get(0);             // O(1) — direct index access
menu.remove("Pizza");    // O(n) — search + shift
menu.remove(0);          // O(n) — shift remaining elements
```

**When NOT to use:** Frequent insertions/deletions in the middle. The shifting makes it expensive.

---

### LinkedList

A doubly-linked list. Each node holds the data plus references to previous and next nodes. No shifting on insert/delete — just pointer rewiring — O(1) at head/tail. But random access is O(n) because you have to traverse from the beginning.

```java
LinkedList<String> orderQueue = new LinkedList<>();
orderQueue.addFirst("Order-001");   // O(1)
orderQueue.addLast("Order-002");    // O(1)
orderQueue.removeFirst();           // O(1)
orderQueue.get(5);                  // O(n) — traverse from head
```

**When NOT to use:** When you need frequent random access. Higher memory overhead (each node = object + 2 references). In practice, `ArrayDeque` is preferred over LinkedList for queue operations because of better cache performance.

| | ArrayList | LinkedList |
|---|---|---|
| Random access | O(1) | O(n) |
| Insert at end | O(1) amortized | O(1) |
| Insert at middle | O(n) | O(n) to find, O(1) to insert |
| Memory | Compact (array) | Per-node overhead |
| Cache performance | Good | Poor |

---

### Vector and Stack

`Vector` is the thread-safe, legacy version of ArrayList. Every method is `synchronized`, making it slow for single-threaded use. Don't use it in new code — use `ArrayList` or `CopyOnWriteArrayList` instead.

`Stack` extends `Vector` (already a design mistake). It adds `push()`, `pop()`, `peek()`. Don't use `Stack` either — use `ArrayDeque` as a stack. The inheritance chain is wrong (Stack is a Vector?) and it inherits all of Vector's synchronized methods.

---

### Queue and Deque

`Queue` is a FIFO interface. `Deque` (double-ended queue) extends it to allow insertion and removal from both ends.

```java
// As a Queue (FIFO) — for order processing
Queue<String> processingQueue = new ArrayDeque<>();
processingQueue.offer("order-1");   // add to tail — preferred over add()
processingQueue.poll();              // remove from head — returns null if empty
processingQueue.peek();              // look at head without removing

// As a Stack (LIFO) — use Deque
Deque<String> stack = new ArrayDeque<>();
stack.push("page-1");
stack.pop();
```

`ArrayDeque` is backed by a resizable array and is generally faster than `LinkedList` for both queue and stack operations. Use it by default.

`offer()` vs `add()`: `add()` throws exception on capacity violation, `offer()` returns false. Same pattern with `poll()` vs `remove()` and `peek()` vs `element()`.

| | Queue | Deque |
|---|---|---|
| Ends accessible | Head only | Both head and tail |
| Stack operations | No | Yes (push/pop) |
| Best implementation | ArrayDeque | ArrayDeque |

---

### PriorityQueue

A min-heap by default. Elements are ordered by natural ordering or by a custom `Comparator`. The head is always the smallest (or highest priority) element. Internal structure is a heap — insert and remove are O(log n), peek is O(1).

```java
// Ride-sharing: assign drivers to nearest riders first
PriorityQueue<Driver> nearbyDrivers = new PriorityQueue<>(
    Comparator.comparingDouble(Driver::getDistanceFromRider)
);
nearbyDrivers.offer(new Driver("D1", 2.5));
nearbyDrivers.offer(new Driver("D2", 0.8));
nearbyDrivers.poll(); // returns D2 — closest driver
```

**Interview trap:** PriorityQueue does NOT give you O(1) search. Iteration order is not guaranteed to be sorted. To get a max-heap, pass `Comparator.reverseOrder()`.

---

### HashSet

Backed by a HashMap internally. Stores unique elements with O(1) average insert/lookup/delete. No ordering guaranteed. Null is allowed (one null).

```java
Set<String> processedOrderIds = new HashSet<>();
processedOrderIds.add("ORD-001");
processedOrderIds.contains("ORD-001"); // O(1) — fast deduplication check
```

---

### LinkedHashSet

HashSet + doubly-linked list maintaining insertion order. Slightly slower than HashSet (O(1) but more bookkeeping). Use when you need uniqueness AND predictable iteration order.

---

### TreeSet

A Red-Black tree. Elements are always sorted (natural order or Comparator). O(log n) for all operations. Null is NOT allowed. Gives you methods like `first()`, `last()`, `headSet()`, `tailSet()` — very useful for range queries.

```java
TreeSet<Double> productPrices = new TreeSet<>();
productPrices.add(999.99);
productPrices.add(299.99);
productPrices.add(1499.99);
productPrices.first();                      // 299.99
productPrices.headSet(1000.0);              // all prices below 1000
productPrices.subSet(300.0, 1500.0);        // range query
```

| | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Order | None | Insertion | Sorted |
| Null | Allowed | Allowed | Not allowed |
| Performance | O(1) avg | O(1) avg | O(log n) |
| Use case | Dedup checks | Ordered unique | Sorted ranges |

---

### HashMap

The most important collection to understand deeply. Stores key-value pairs. Average O(1) for get/put/remove.

**How it works internally:**

1. `hashCode()` is called on the key
2. The hash is spread using `(h = key.hashCode()) ^ (h >>> 16)` — this mixes high and low bits to reduce collisions
3. The bucket index is computed as `hash & (n-1)` where n is the current capacity (always a power of 2)
4. If the bucket is empty, a new node is inserted
5. If there's a **collision**, the bucket holds a linked list of nodes
6. When a bucket's linked list exceeds **8 entries** (and table size ≥ 64), it **treeifies** into a Red-Black tree — O(log n) worst case instead of O(n)
7. When the load factor exceeds the threshold (default: **0.75**), the table **resizes** — capacity doubles, all entries are rehashed

```java
Map<String, Order> activeOrders = new HashMap<>();
activeOrders.put("ORD-001", order1);
activeOrders.get("ORD-001");                    // O(1) avg
activeOrders.getOrDefault("ORD-999", null);     // safe get
activeOrders.putIfAbsent("ORD-001", newOrder);  // don't overwrite
activeOrders.computeIfAbsent("USR-001", k -> new ArrayList<>()).add(order1);
```

**Key rules for HashMap:**
- Keys must implement `hashCode()` and `equals()` correctly. If two objects are `.equals()`, they MUST have the same `hashCode()`. The reverse is not required (collisions are okay).
- HashMap allows one null key and multiple null values
- Not thread-safe — use `ConcurrentHashMap` in multi-threaded code

**Interview deep-dive:** Why does capacity have to be a power of 2? Because `hash & (n-1)` is equivalent to `hash % n` only when n is a power of 2, and bitwise AND is much faster than modulo.

---

### LinkedHashMap

HashMap + doubly-linked list. Maintains insertion order (or access order if constructed with `accessOrder=true`). The access-order mode makes it perfect for implementing an LRU cache.

```java
// LRU Cache — classic interview question
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true); // access-order mode
        this.capacity = capacity;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

---

### TreeMap

Red-Black tree backed map. Keys are always sorted. O(log n) for all operations. Useful for range queries, floor/ceiling operations.

```java
TreeMap<LocalDate, List<Order>> ordersByDate = new TreeMap<>();
// Get all orders in a date range
ordersByDate.subMap(LocalDate.of(2024,1,1), LocalDate.of(2024,1,31));
ordersByDate.floorKey(today);   // most recent date ≤ today
ordersByDate.firstKey();         // oldest date in the map
```

| | HashMap | LinkedHashMap | TreeMap | Hashtable |
|---|---|---|---|---|
| Order | None | Insertion/Access | Sorted | None |
| Null keys | 1 allowed | 1 allowed | Not allowed | Not allowed |
| Thread-safe | No | No | No | Yes (synchronized) |
| Performance | O(1) avg | O(1) avg | O(log n) | O(1) but slow |
| Use case | General | LRU/ordered | Range queries | Legacy — avoid |

---

### Hashtable

Legacy, fully synchronized HashMap. Every method acquires the object lock. Doesn't allow null keys or values. There's almost never a reason to use it in new code.

---

### ConcurrentHashMap

The modern thread-safe HashMap. Instead of locking the entire map, it uses **segment locking** (Java 7) and later **CAS + per-bucket synchronization** (Java 8+). Reads are lock-free. Writes lock only the affected bucket.

```java
ConcurrentHashMap<String, AtomicInteger> requestCounts = new ConcurrentHashMap<>();
requestCounts.computeIfAbsent("endpoint-/api/orders", k -> new AtomicInteger(0))
             .incrementAndGet();
```

**Never use Hashtable. Use ConcurrentHashMap for concurrent code.**

`size()` in ConcurrentHashMap is approximate under concurrent modification. Use `mappingCount()` for large maps.

---

## 3. Collections Utility Libraries

### `Collections` and `Arrays` — Your Toolbox

These are static utility classes. Learn them because interviewers love "can you do this without writing the algorithm yourself."

```java
List<Integer> prices = new ArrayList<>(Arrays.asList(499, 199, 999, 299, 149));

// Sorting
Collections.sort(prices);                          // natural order — modifies list
prices.sort(Comparator.reverseOrder());            // descending — Java 8+

// Searching (list must be sorted first)
int idx = Collections.binarySearch(prices, 299);  // O(log n)

// Extremes
Collections.min(prices);   // 149
Collections.max(prices);   // 999

// Reordering
Collections.reverse(prices);
Collections.shuffle(prices);                       // random order — useful in testing
Collections.rotate(prices, 2);                    // shift elements right by 2

// Swap
Collections.swap(prices, 0, prices.size() - 1);

// Fill and copy
List<String> statuses = new ArrayList<>(Arrays.asList("PLACED", "CONFIRMED", "DELIVERED"));
Collections.fill(statuses, "PENDING");            // overwrites all elements

List<String> dest = new ArrayList<>(Arrays.asList(null, null, null)); // must pre-size
Collections.copy(dest, statuses);

// Frequency
Collections.frequency(statuses, "PENDING");       // count occurrences

// Immutable wrappers — crucial for defensive programming
List<String> immutable = Collections.unmodifiableList(prices);
Set<String> singleton = Collections.singleton("ADMIN");
List<Object> empty = Collections.emptyList();     // pre-made, shared empty list
```

```java
// Arrays utility
int[] scores = {5, 2, 8, 1, 9, 3};
Arrays.sort(scores);                              // O(n log n) — DualPivotQuickSort for primitives
int pos = Arrays.binarySearch(scores, 8);        // must be sorted first

// Conversion
String[] names = {"Zomato", "Swiggy", "Blinkit"};
List<String> nameList = Arrays.asList(names);    // FIXED-SIZE list — can't add/remove
List<String> mutable = new ArrayList<>(Arrays.asList(names)); // truly mutable copy

// Fill
Arrays.fill(scores, 0);

// Copy
int[] copy = Arrays.copyOf(scores, scores.length);
int[] partial = Arrays.copyOfRange(scores, 1, 4); // index 1 to 3

// Deep equality for nested arrays
int[][] matrix1 = {{1,2},{3,4}};
int[][] matrix2 = {{1,2},{3,4}};
Arrays.deepEquals(matrix1, matrix2);  // true — use deepEquals for 2D arrays

// Stream
Arrays.stream(scores).filter(s -> s > 5).sum();
```

**Interview gotcha:** `Arrays.asList()` returns a fixed-size list backed by the array. You can set elements, but you cannot add or remove. Calling `add()` throws `UnsupportedOperationException`. Wrap it in `new ArrayList<>()` if you need mutability.

---

## 4. Searching Algorithms

### Linear Search

You have a collection and a target. You check every element until you find it or exhaust the list. That's it.

- **Time:** O(n) worst and average case, O(1) best case
- **Space:** O(1)
- Works on unsorted data, any data structure

Use it when: the list is small, the list is unsorted, or you're searching once and sorting is too expensive.

```java
public int linearSearch(List<Order> orders, String targetId) {
    for (int i = 0; i < orders.size(); i++) {
        if (orders.get(i).getOrderId().equals(targetId)) return i;
    }
    return -1;
}
```

---

### Binary Search

Linear search is wasteful on sorted data. If a list is sorted, you can eliminate half the candidates with each comparison. That's binary search — divide and conquer.

**Intuition:** Think of guessing a number between 1 and 100. You'd never start at 1 and count up. You'd guess 50. If too high, guess 25. Each guess cuts the problem in half. After 7 guesses you've narrowed it to 1 from 100. That's O(log n).

**Dry run:** Find 37 in `[5, 12, 20, 37, 45, 68, 89]`

```
lo=0, hi=6, mid=3 → arr[3]=37 → FOUND at index 3
```

Find 25 in `[5, 12, 20, 37, 45, 68, 89]`
```
lo=0, hi=6, mid=3 → arr[3]=37 → too high → hi=2
lo=0, hi=2, mid=1 → arr[1]=12 → too low → lo=2
lo=2, hi=2, mid=2 → arr[2]=20 → too low → lo=3
lo=3 > hi=2 → NOT FOUND
```

```java
public int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;  // NEVER use (lo+hi)/2 — overflow risk
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1; // not found
}

// Java built-in
int idx = Arrays.binarySearch(sortedArr, target);
// Returns negative value if not found: -(insertion point) - 1
// Use this to find where an element WOULD be inserted
```

- **Time:** O(log n)
- **Space:** O(1) iterative, O(log n) recursive (call stack)
- **Requires:** sorted array (or ArrayList). Does not work on LinkedList efficiently — no O(1) random access.

**Real interview use:** Binary search on answer space. "Find the minimum speed to complete all tasks in T hours" — binary search on speed values, verify with a greedy check. Anytime you see "minimize the maximum" or "maximize the minimum," think binary search.

---

## 5. Sorting Algorithms

### The Big Picture First

Sorting algorithms exist on a spectrum from "simple to understand, slow" to "complex to implement, fast." The slow ones (O(n²)) are worth knowing for interviews because they reveal your understanding of algorithm design. The fast ones (O(n log n)) are what production code uses.

---

### Bubble Sort

**Intuition:** In each pass, the largest unsorted element "bubbles up" to its correct position by swapping adjacent elements.

- **Best:** O(n) with optimization (already sorted, no swaps occurred)
- **Average/Worst:** O(n²)
- **Space:** O(1)
- **Stable:** Yes

```java
void bubbleSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j+1]) {
                int temp = arr[j]; arr[j] = arr[j+1]; arr[j+1] = temp;
                swapped = true;
            }
        }
        if (!swapped) break; // optimization: already sorted
    }
}
```

**When interviewers ask about it:** Theoretical exercise. Never use in production.

---

### Selection Sort

**Intuition:** In each pass, find the minimum element in the unsorted portion and place it at the front. Unlike bubble sort, it does exactly n-1 swaps total.

- **Time:** O(n²) always
- **Space:** O(1)
- **Stable:** No (in the standard form)

Advantage over Bubble: fewer swaps (good when write operations are expensive, e.g., flash memory). Otherwise, still O(n²).

---

### Insertion Sort

**Intuition:** Like sorting playing cards. Pick one card at a time and insert it into the correct position among the already-sorted cards in your hand.

- **Best:** O(n) — nearly sorted data
- **Average/Worst:** O(n²)
- **Space:** O(1)
- **Stable:** Yes

```java
void insertionSort(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j+1] = arr[j];
            j--;
        }
        arr[j+1] = key;
    }
}
```

**This matters in real life:** TimSort (Java's built-in sort) uses Insertion Sort on small subarrays (< 32 elements) because it outperforms complex algorithms on small, nearly-sorted data.

---

### Merge Sort

**Intuition:** Divide the array in half recursively until you have single-element arrays (trivially sorted), then merge them back together in sorted order. Conquering happens on the way back up.

- **Time:** O(n log n) — always, in all cases
- **Space:** O(n) — needs auxiliary space for merging
- **Stable:** Yes

```java
void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

void merge(int[] arr, int left, int mid, int right) {
    int[] temp = new int[right - left + 1];
    int i = left, j = mid + 1, k = 0;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else temp[k++] = arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    System.arraycopy(temp, 0, arr, left, temp.length);
}
```

**Real use:** Java's `Arrays.sort()` for objects uses TimSort (Merge Sort-based). Merge Sort is also used for sorting linked lists (where random access is expensive, so QuickSort's partition is awkward).

---

### Quick Sort

**Intuition:** Pick a pivot. Put everything smaller to its left, everything larger to its right. The pivot is now in its final position. Recurse on the two halves.

- **Best/Average:** O(n log n)
- **Worst:** O(n²) — consistently bad pivot choices (e.g., sorted array with first-element pivot)
- **Space:** O(log n) call stack, O(n) worst
- **Stable:** No

```java
void quickSort(int[] arr, int low, int high) {
    if (low < high) {
        int pivotIdx = partition(arr, low, high);
        quickSort(arr, low, pivotIdx - 1);
        quickSort(arr, pivotIdx + 1, high);
    }
}

int partition(int[] arr, int low, int high) {
    int pivot = arr[high]; // last element as pivot
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
        }
    }
    int temp = arr[i+1]; arr[i+1] = arr[high]; arr[high] = temp;
    return i + 1;
}
```

**Java uses Dual-Pivot QuickSort for primitives** (`Arrays.sort(int[])`) — two pivots divide array into three parts. Better cache performance and fewer comparisons than classic QuickSort. Still not stable.

---

### Heap Sort

**Intuition:** Build a max-heap from the array (O(n)). The root is always the maximum. Swap it with the last element (placing max in final position), shrink the heap, and heapify. Repeat.

- **Time:** O(n log n) always
- **Space:** O(1) in-place (unlike Merge Sort)
- **Stable:** No

Not commonly used in practice because QuickSort is faster in practice due to cache locality, but Heap Sort has a guaranteed O(n log n) worst case without extra space.

---

### Java Built-in Sorting — What You Must Know

```java
// Primitives — Dual-Pivot QuickSort — NOT stable
int[] arr = {5, 2, 8, 1};
Arrays.sort(arr);                          // sorts entire array
Arrays.sort(arr, 1, 3);                    // sorts arr[1..2] only

// Objects — TimSort — STABLE
Integer[] objArr = {5, 2, 8, 1};
Arrays.sort(objArr);                       // natural order
Arrays.sort(objArr, Comparator.reverseOrder()); // custom order

List<Order> orders = new ArrayList<>();
// Option 1: Comparable — class defines its "natural" ordering
// Order implements Comparable<Order> → override compareTo()

// Option 2: Comparator — external comparison logic
orders.sort(Comparator.comparing(Order::getTotalAmount));
orders.sort(Comparator.comparing(Order::getStatus)
            .thenComparing(Order::getTotalAmount)
            .reversed());

Collections.sort(orders); // equivalent to orders.sort(null) for Comparable types

// Parallel sort — uses ForkJoin pool — worth it for large arrays (>10k elements)
Arrays.parallelSort(arr);
```

**TimSort** is a hybrid of Merge Sort and Insertion Sort. It identifies naturally occurring sorted sequences (runs) in the data and merges them. It's O(n) on already-sorted data and O(n log n) worst case. It's stable — equal elements maintain their original order.

**When does stability matter?** When you sort by multiple criteria sequentially. Sort orders by date, then sort by status — stable sort preserves the date ordering within each status group.

| Algorithm | Best | Average | Worst | Space | Stable | Java Use |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes | Never |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Never |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | TimSort internals |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Object arrays |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Primitive arrays |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Rarely |

---

## 6. SOLID Principles

These principles exist because code that violates them becomes painful to change. Every SOLID principle is a lesson learned from real systems that became unmaintainable.

---

### S — Single Responsibility Principle

**Problem:** A class that does too many things becomes a nightmare. Changing one behaviour risks breaking others. Everyone on the team is afraid to touch it.

**Bad design:**
```java
public class OrderService {
    public void placeOrder(Order order) { /* ... */ }
    public void sendConfirmationEmail(Order order) { /* ... */ } // Email concern
    public void generateInvoicePDF(Order order) { /* ... */ }   // PDF concern
    public void updateInventory(Order order) { /* ... */ }       // Inventory concern
    public void saveToDatabase(Order order) { /* ... */ }        // DB concern
}
```

A change to the email template forces you to touch OrderService. A PDF library upgrade means modifying OrderService. Three unrelated reasons to change = three responsibilities = violation.

**Better design:**
```java
public class OrderService {
    private EmailService emailService;
    private InvoiceService invoiceService;
    private InventoryService inventoryService;
    private OrderRepository orderRepository;

    public void placeOrder(Order order) {
        orderRepository.save(order);
        inventoryService.reserve(order);
        emailService.sendConfirmation(order);
        invoiceService.generate(order);
    }
}
```

Each class has one job. Changes to email logic stay in EmailService.

**Interview question:** "Doesn't SRP mean every class should have exactly one method?" No. SRP is about having one *reason to change* — which maps to one *stakeholder* or one *business concern*, not one method.

---

### O — Open/Closed Principle

**Problem:** Every time a new requirement comes in, you modify existing, tested code. You risk introducing regressions in things that already work.

**Goal:** Open for extension (add new behaviour), closed for modification (don't touch working code).

**Bad design:**
```java
public class PaymentProcessor {
    public void process(Payment payment) {
        if (payment.getType().equals("CREDIT_CARD")) { /* ... */ }
        else if (payment.getType().equals("UPI")) { /* ... */ }
        else if (payment.getType().equals("WALLET")) { /* ... */ }
        // Every new payment method requires modifying this class
    }
}
```

**Better design:**
```java
public interface PaymentStrategy {
    void process(Payment payment);
}

public class CreditCardPayment implements PaymentStrategy {
    @Override public void process(Payment payment) { /* Razorpay API */ }
}

public class UPIPayment implements PaymentStrategy {
    @Override public void process(Payment payment) { /* UPI gateway */ }
}

// Adding NetBanking? Write a new class. Don't touch existing ones.
public class PaymentProcessor {
    public void process(Payment payment, PaymentStrategy strategy) {
        strategy.process(payment);
    }
}
```

**Common mistake:** Thinking OCP means you never modify code. You'll sometimes need to. OCP means design your core abstractions so that new feature additions don't require changing the core.

---

### L — Liskov Substitution Principle

**Problem:** You have a parent type reference, and you swap in a subtype — but the subtype behaves in a way that breaks the parent's contract. Callers can't trust the abstraction.

**The rule:** If S is a subtype of T, objects of S can be used wherever T is expected, *without breaking the program's correctness*.

**Bad design — the classic example:**
```java
public class Rectangle {
    protected int width, height;
    public void setWidth(int w) { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int getArea() { return width * height; }
}

public class Square extends Rectangle {
    @Override public void setWidth(int w) { this.width = w; this.height = w; }
    @Override public void setHeight(int h) { this.height = h; this.width = h; }
}

// Caller code
Rectangle r = new Square(); // LSP violation
r.setWidth(5);
r.setHeight(10);
r.getArea(); // Returns 100, not 50 as expected. Square broke Rectangle's contract.
```

**In production:** An `OrderRepository` that throws `UnsupportedOperationException` for `delete()` when the base interface promises it — LSP violation. Don't throw "not implemented" from method contracts.

---

### I — Interface Segregation Principle

**Problem:** A fat interface forces implementing classes to provide methods they don't need, leading to empty or exception-throwing implementations.

**Bad design:**
```java
public interface DeliveryPartner {
    void pickupOrder(Order order);
    void deliverOrder(Order order);
    void flyDroneDelivery(Order order); // Not all partners have drones!
    void shipInternational(Order order); // Not all partners do international!
}
```

Any local delivery partner now has to implement `flyDroneDelivery()` with a throw or empty body.

**Better design:**
```java
public interface StandardDelivery {
    void pickupOrder(Order order);
    void deliverOrder(Order order);
}

public interface DroneDelivery {
    void flyDroneDelivery(Order order);
}

public interface InternationalShipping {
    void shipInternational(Order order);
}

// A premium partner implements all three
// A local partner implements only StandardDelivery
```

---

### D — Dependency Inversion Principle

**Problem:** High-level business logic directly depends on low-level implementation details. Changing the database or notification provider requires changing the business class.

**Rule:** High-level modules should depend on *abstractions*, not *concrete implementations*. Low-level modules should implement those abstractions.

**Bad design:**
```java
public class OrderService {
    private MySQLOrderRepository repo = new MySQLOrderRepository(); // Concrete!
    private SMSNotifier notifier = new SMSNotifier(); // Concrete!
    
    public void placeOrder(Order order) {
        repo.save(order);
        notifier.notify(order);
    }
}
```

Switching to MongoDB or adding email notification means changing OrderService.

**Better design:**
```java
public class OrderService {
    private final OrderRepository repo;      // Interface
    private final NotificationService notif; // Interface
    
    // Dependencies injected — class doesn't know or care about implementation
    public OrderService(OrderRepository repo, NotificationService notif) {
        this.repo = repo;
        this.notif = notif;
    }
    
    public void placeOrder(Order order) {
        repo.save(order);
        notif.send(order);
    }
}
```

Spring's `@Autowired` and constructor injection are direct implementations of DIP. The Spring container injects the right implementations — `OrderService` is blissfully unaware.

---

## 7. Other Design Principles

### DRY — Don't Repeat Yourself

Every piece of knowledge should have a single, authoritative representation. Copy-pasted code is a time bomb — when the logic changes, you'll remember to update only some copies.

**Violation:** Calculating delivery fee in three different places with slightly different logic. When pricing changes, bugs appear in two of three places.

**Fix:** Extract to a `DeliveryFeeCalculator` service. One place to change, one place to test.

```java
// Instead of this duplicated logic
double feeForOrder = distance * 8.0 + (order.isExpress() ? 20 : 0);
double feeForPartner = distance * 8.0 + (isExpress ? 20 : 0);

// One authoritative place
public class DeliveryFeeCalculator {
    public double calculate(double distanceKm, boolean isExpress) {
        return distanceKm * 8.0 + (isExpress ? 20.0 : 0.0);
    }
}
```

---

### KISS — Keep It Simple, Stupid

Simple code is easy to understand, test, and debug. Complex code is the source of most bugs.

**Violation:** Writing a generic framework when you need to parse three specific JSON fields.

In interviews, don't over-engineer. Ask "what's the simplest thing that could work?" KISS doesn't mean lazy — it means deliberate simplicity.

---

### YAGNI — You Aren't Gonna Need It

Don't build features you might need in the future. Requirements change, and unused code becomes dead weight. Every line of code has a maintenance cost.

**Common violation:** Adding configuration flags, plugin systems, or extensibility hooks for hypothetical future use cases that never come.

**Interview tip:** If an interviewer asks "what about if we need X in the future?" — acknowledge the concern, note how your design could be extended (OCP), but don't implement it now.

---

### Composition Over Inheritance

Inheritance creates tight coupling between parent and child. Changes to the parent class can break all subclasses. Composition (holding a reference to another object) is more flexible.

```java
// Inheritance — tight coupling
class LoggingOrderService extends OrderService { /* override everything */ }

// Composition — loose coupling
class LoggingOrderService {
    private final OrderService delegate;
    private final Logger logger;
    
    public void placeOrder(Order order) {
        logger.info("Placing order: " + order.getId());
        delegate.placeOrder(order);
        logger.info("Order placed successfully");
    }
}
```

This is the **Decorator pattern** in practice. You can compose logging, caching, retry logic, and metrics as separate concerns, wrapping each other without inheritance.

---

### High Cohesion and Low Coupling

**Cohesion:** How closely related the responsibilities within a single class are. A class with high cohesion does one thing well — all its methods operate on the same data/concern.

**Coupling:** How much one class depends on another. Low coupling means changes in one class don't cascade through the system.

These go together. Aim for modules that are internally focused (high cohesion) and externally independent (low coupling). A good smell test: if you're having trouble naming a class because it does many things, cohesion is low.

---

### Separation of Concerns

Different aspects of a system should be handled by different components. Don't mix your HTTP parsing, business logic, and database queries in one method.

In a Spring application this is natural — `@Controller` handles HTTP, `@Service` holds business logic, `@Repository` handles data access. Violating this means a controller that directly queries the database. It works but creates untestable, unmaintainable code.

---

### Dependency Injection and Inversion of Control

**IoC:** Instead of your code calling a framework, the framework calls your code. The control of object lifecycle is *inverted* — you don't `new` your dependencies, the container does.

**DI:** The specific mechanism. Dependencies are provided (injected) from outside rather than created inside.

```java
// Without DI — hard to test, tightly coupled
public class RideService {
    private PricingEngine engine = new DynamicPricingEngine(); // hardcoded
}

// With DI — easy to test, loosely coupled
@Service
public class RideService {
    private final PricingEngine engine;
    
    @Autowired // Spring injects the implementation
    public RideService(PricingEngine engine) {
        this.engine = engine;
    }
}
```

In tests, you inject a mock. In production, Spring injects the real implementation. The service doesn't care.

**Constructor injection vs field injection:** Prefer constructor injection. It makes dependencies explicit, makes the class testable without a Spring context, and supports immutability (final fields).

---

### Law of Demeter

"Don't talk to strangers." A method should only call methods on: itself, its parameters, objects it creates, and its direct fields. Avoid chaining like `order.getCustomer().getAddress().getCity()`.

This kind of chain means your class knows too much about the internal structure of others. If `Address` changes, you're affected. Better to add `order.getCustomerCity()` and let `Order` manage that knowledge.

---

### Fail Fast

Detect and report errors as early as possible. Don't silently swallow invalid state and let it propagate into harder-to-debug failures downstream.

```java
public void processOrder(Order order) {
    // Fail fast — validate at entry point
    Objects.requireNonNull(order, "Order cannot be null");
    if (order.getItems().isEmpty()) throw new IllegalArgumentException("Order must have items");
    
    // Now proceed with confidence
}
```

In APIs, return 400 at the boundary instead of letting bad data corrupt a database transaction halfway through. In constructors, validate arguments instead of letting the object exist in an invalid state.

---

## Quick Reference — Common Interview Questions

### Java OOP

**Q: What's the difference between abstract class and interface?**
Abstract class can have state, constructors, and partial implementations. Interfaces define contracts, support multiple inheritance, and since Java 8 can have default methods. Use abstract class for shared implementation; interface for shared contracts.

**Q: Can you instantiate an abstract class?**
No. But you can create anonymous subclass instances.

**Q: What's the difference between method overloading and overriding?**
Overloading = same name, different parameters, resolved at compile time. Overriding = subclass redefines parent method, resolved at runtime via dynamic dispatch.

### Collections

**Q: HashMap vs ConcurrentHashMap in multi-threaded code?**
HashMap is not thread-safe — concurrent modification can cause infinite loops during rehashing. ConcurrentHashMap uses fine-grained locking — reads are lock-free, writes lock only the affected bucket.

**Q: Why override both hashCode and equals?**
HashMap uses hashCode to find the bucket, then equals to confirm the key. If you override only equals, two "equal" objects land in different buckets and get() will miss the value put() stored.

**Q: ArrayList vs LinkedList — which to use?**
Default to ArrayList. LinkedList is better only when you exclusively add/remove from the head or tail. Even then, ArrayDeque is usually faster.

### Sorting

**Q: Why does Java use TimSort for objects but Dual-Pivot QuickSort for primitives?**
Objects need stability (preserve order of equal elements) — TimSort is stable. Primitives don't have identity so stability doesn't matter — Dual-Pivot QuickSort is faster in practice.

**Q: When would you NOT use QuickSort?**
When worst-case O(n²) is unacceptable (security-sensitive sort where input might be adversarial). Use Merge Sort or TimSort for guaranteed O(n log n).

### SOLID / Design

**Q: Give a real example of violating SRP in production.**
A User class that handles authentication, profile updates, and sends marketing emails. Changing the email template forces you to modify and redeploy the User service.

**Q: How is DIP different from DI?**
DIP is the principle — depend on abstractions. DI is one mechanism to achieve it — inject dependencies from outside. DI frameworks like Spring implement DI; your code following DIP is the design decision.

**Q: What's the most commonly violated SOLID principle?**
In practice, SRP — because it's tempting to keep adding to an existing class rather than creating a new one. Second most common: OCP — because conditional logic (if-else chains on type) is easier to write than polymorphism.

---

## 8. Java 8+ Features — Lambdas, Streams, Optional

### Why Java 8 Was a Turning Point

Before Java 8, passing behaviour meant creating anonymous inner classes — verbose, cluttered, and hard to read. Java 8 introduced functional programming constructs that let you pass behaviour as values. In interviews, Java 8 features come up constantly — both in theory questions and in live coding where interviewers expect you to write clean, idiomatic solutions.

---

### Lambdas and Functional Interfaces

A **lambda** is an anonymous function — no name, no class, just behaviour. It can be passed around like a value.

The type of a lambda in Java is always a **functional interface** — an interface with exactly one abstract method. The `@FunctionalInterface` annotation is optional but signals intent.

```java
// Before Java 8 — anonymous inner class
Runnable r = new Runnable() {
    @Override
    public void run() { System.out.println("Processing order..."); }
};

// Java 8 — lambda
Runnable r = () -> System.out.println("Processing order...");

// With parameters
Comparator<Order> byAmount = (o1, o2) -> Double.compare(o1.getAmount(), o2.getAmount());
```

The four built-in functional interfaces you must know — they cover almost every use case:

| Interface | Signature | Takes | Returns | Use Case |
|---|---|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | T | boolean | Filter / condition check |
| `Function<T, R>` | `R apply(T t)` | T | R | Transform one type to another |
| `Consumer<T>` | `void accept(T t)` | T | nothing | Side effects (logging, printing) |
| `Supplier<T>` | `T get()` | nothing | T | Lazy evaluation, object creation |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | T, U | R | Two inputs, one output |

```java
// Predicate — filter orders above ₹500
Predicate<Order> isExpensive = order -> order.getAmount() > 500;
Predicate<Order> isPending = order -> order.getStatus().equals("PENDING");
Predicate<Order> expensiveAndPending = isExpensive.and(isPending); // compose

// Function — extract restaurant name from order
Function<Order, String> getRestaurant = Order::getRestaurantName; // method reference
Function<Order, String> upperCased = getRestaurant.andThen(String::toUpperCase); // chain

// Consumer — log each order
Consumer<Order> logger = order -> System.out.println("Order: " + order.getId());
Consumer<Order> emailer = order -> emailService.send(order);
Consumer<Order> logAndEmail = logger.andThen(emailer); // compose consumers

// Supplier — lazy default creation
Supplier<List<Order>> emptyOrderList = ArrayList::new;
```

---

### Method References

Method references are shorthand for lambdas that just call an existing method. Four types:

```java
// 1. Static method reference
Function<String, Integer> parser = Integer::parseInt;   // s -> Integer.parseInt(s)

// 2. Instance method on a specific object
String prefix = "ORDER-";
Predicate<String> startsWithPrefix = prefix::startsWith; // wait — actually:
Consumer<Order> printer = System.out::println;           // obj -> System.out.println(obj)

// 3. Instance method on an arbitrary instance of the type
Function<String, String> toUpper = String::toUpperCase;  // s -> s.toUpperCase()
Function<Order, String> getId = Order::getId;             // o -> o.getId()

// 4. Constructor reference
Supplier<ArrayList<Order>> listFactory = ArrayList::new; // () -> new ArrayList<>()
Function<String, Order> orderFactory = Order::new;       // s -> new Order(s)
```

---

### Streams API

Streams let you express data processing pipelines declaratively. A stream is not a data structure — it's a sequence of elements supporting sequential and parallel aggregate operations. It's lazy — intermediate operations don't execute until a terminal operation is called.

**Pipeline structure:** `source → intermediate ops (lazy) → terminal op (triggers execution)`

```java
List<Order> orders = getOrders(); // source

// Find total revenue from delivered orders above ₹200, sorted by amount
double totalRevenue = orders.stream()                          // source
    .filter(o -> o.getStatus().equals("DELIVERED"))           // intermediate — lazy
    .filter(o -> o.getAmount() > 200)                        // intermediate — lazy
    .sorted(Comparator.comparing(Order::getAmount))          // intermediate — lazy
    .mapToDouble(Order::getAmount)                           // intermediate — lazy
    .sum();                                                   // terminal — NOW it runs

// Group orders by restaurant
Map<String, List<Order>> byRestaurant = orders.stream()
    .collect(Collectors.groupingBy(Order::getRestaurantName));

// Group and count
Map<String, Long> countByStatus = orders.stream()
    .collect(Collectors.groupingBy(Order::getStatus, Collectors.counting()));

// Get top 3 most expensive orders
List<Order> top3 = orders.stream()
    .sorted(Comparator.comparing(Order::getAmount).reversed())
    .limit(3)
    .collect(Collectors.toList());

// Flat map — each order has multiple items, get all items across all orders
List<String> allItems = orders.stream()
    .flatMap(order -> order.getItems().stream())  // flatten List<List<Item>> to List<Item>
    .map(Item::getName)
    .distinct()
    .collect(Collectors.toList());

// Reduce — manual sum
double total = orders.stream()
    .map(Order::getAmount)
    .reduce(0.0, Double::sum);

// Collectors.joining — build a comma-separated string
String orderIds = orders.stream()
    .map(Order::getId)
    .collect(Collectors.joining(", ", "[", "]")); // prefix, suffix
```

**Key intermediate operations:** `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `peek` (for debugging without consuming)

**Key terminal operations:** `collect`, `forEach`, `count`, `sum`, `min`, `max`, `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, `reduce`, `toArray`

**Parallel streams:** Just call `.parallelStream()` instead of `.stream()`. Internally uses the ForkJoin common pool. Use only when: data is large (>10k elements), operations are CPU-bound and stateless, and order doesn't matter.

```java
// Parallel — only if truly needed
long count = orders.parallelStream()
    .filter(o -> isEligibleForDiscount(o)) // must be stateless
    .count();
```

**Interview trap:** Streams cannot be reused. Once a terminal operation is called, the stream is consumed. Calling any operation on it again throws `IllegalStateException`.

---

### Optional

`NullPointerException` is the most common runtime crash in Java. `Optional<T>` is a container that may or may not hold a value — it forces the caller to explicitly handle the absent case rather than assuming something is never null.

```java
// Creating Optional
Optional<Order> found = orderRepo.findById("ORD-001"); // repository returns Optional
Optional<String> empty = Optional.empty();
Optional<String> of = Optional.of("value");              // throws NPE if null
Optional<String> nullable = Optional.ofNullable(getValue()); // safe — wraps null as empty

// Consuming Optional — the right way
found.ifPresent(order -> System.out.println("Found: " + order.getId()));

// Transform if present
Optional<String> restaurantName = found.map(Order::getRestaurantName);

// Chain optionals
Optional<String> city = found
    .map(Order::getCustomer)
    .map(Customer::getAddress)
    .map(Address::getCity); // safe chain — short-circuits on first empty

// Provide defaults
Order order = found.orElse(new Order("DEFAULT"));
Order order2 = found.orElseGet(() -> createDefaultOrder()); // lazy — only called if empty
Order order3 = found.orElseThrow(() -> new OrderNotFoundException("ORD-001"));

// Get value — use sparingly, defeats the purpose
if (found.isPresent()) {
    Order o = found.get(); // only after isPresent() check
}
```

**When NOT to use Optional:** Don't use it as a field type in an entity class (not serializable cleanly). Don't use it as a method parameter — just use null check or overloading. Its purpose is as a **return type** from methods that might not find a result.

**Interview question:** "What's the problem with returning null from a method?" The caller might forget to null-check. Optional makes the absence explicit in the contract — the return type tells you "this might not exist."

---

### Cheat Sheet Addition — Java 8

| Feature | When to Use | Key Method / Syntax |
|---|---|---|
| Lambda | Pass behaviour inline | `(params) -> expression` |
| Method Reference | Lambda that just calls existing method | `Class::method` |
| `Predicate<T>` | Condition check / filter | `.and()`, `.or()`, `.negate()` |
| `Function<T,R>` | Transform type T to R | `.andThen()`, `.compose()` |
| `Consumer<T>` | Side-effect, no return | `.andThen()` |
| `Supplier<T>` | Lazy value creation | `.get()` |
| Stream | Bulk data operations | `.filter().map().collect()` |
| `flatMap` | Flatten nested collections | `order -> order.getItems().stream()` |
| `Collectors.groupingBy` | Group into map | `groupingBy(Order::getStatus)` |
| `Optional` | Method might not return a value | `.map()`, `.orElseGet()`, `.orElseThrow()` |
| Parallel Stream | CPU-bound, large data, stateless ops | `.parallelStream()` |

---

## 9. String Handling — Immutability, Pool, and Performance

### Why Strings Are Different

In Java, `String` is immutable — once created, its content never changes. This is a fundamental design decision with deep implications on memory, performance, and thread safety.

The problem it solves: strings are the most commonly created objects in any Java program. If they were mutable, sharing them between threads would require synchronisation everywhere. Immutability makes Strings inherently thread-safe and allows safe sharing.

---

### String Pool and Memory

```java
String a = "hello";         // goes into the String Pool (in heap, since Java 7)
String b = "hello";         // reuses the same object from pool
String c = new String("hello"); // forced into heap — new object every time

System.out.println(a == b);      // true  — same pool reference
System.out.println(a == c);      // false — different objects
System.out.println(a.equals(c)); // true  — same content

String d = c.intern(); // manually add to pool / get pool reference
System.out.println(a == d); // true
```

**Why does the pool exist?** String literals are extremely repetitive in programs (status codes, field names, etc.). The pool avoids creating duplicate objects, saving memory. The JVM can do this safely because Strings are immutable — no one can change the shared object.

**Interview trap:** Always use `.equals()` to compare String content, never `==`. `==` compares references. Two strings with the same characters are not necessarily the same object.

---

### String vs StringBuilder vs StringBuffer

```java
// String — immutable, creates new object on every modification
String result = "";
for (int i = 0; i < 1000; i++) {
    result += "item-" + i; // creates 1000 intermediate String objects — terrible
}

// StringBuilder — mutable, NOT thread-safe, fast
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append("item-").append(i); // modifies same buffer — O(1) amortized
}
String result = sb.toString();

// StringBuffer — mutable, thread-safe, slower
StringBuffer sbf = new StringBuffer(); // every method synchronized
```

| | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes |
| Performance | Slow for concatenation | Fast | Slower than SB |
| Use case | Constants, literals, single value | Single-thread string building | Multi-thread string building (rare) |

**Rule of thumb:** In single-threaded code (which is almost always), use `StringBuilder`. Use `String` for values that won't change. Almost never need `StringBuffer` in modern code — use `StringBuilder` with explicit synchronisation if needed.

---

### Common String Methods — The Ones That Matter

```java
String s = "  Hello, World!  ";

// Inspection
s.length();                    // 17
s.isEmpty();                   // false
s.isBlank();                   // false (Java 11) — checks whitespace too
s.contains("World");           // true
s.startsWith("Hello");         // false — has leading spaces
s.endsWith("!");               // false — has trailing spaces

// Cleaning
s.trim();                      // "Hello, World!" — removes leading/trailing whitespace
s.strip();                     // Java 11 — Unicode-aware trim (prefer this)
s.stripLeading();              // "Hello, World!  "
s.stripTrailing();             // "  Hello, World!"

// Transformation
s.trim().toLowerCase();        // "hello, world!"
s.trim().toUpperCase();        // "HELLO, WORLD!"
s.trim().replace(",", ";");    // "Hello; World!"
s.trim().replaceAll("\\s+", "_"); // "Hello,_World!" — regex replace

// Extraction
s.trim().substring(7);         // "World!"
s.trim().substring(7, 12);     // "World" — end index exclusive
s.trim().charAt(0);            // 'H'
s.trim().indexOf("o");         // 4 — first occurrence
s.trim().lastIndexOf("o");     // 8

// Splitting and joining
String csv = "Zomato,Swiggy,Blinkit";
String[] parts = csv.split(",");           // ["Zomato", "Swiggy", "Blinkit"]
String joined = String.join("-", parts);   // "Zomato-Swiggy-Blinkit"
String joined2 = String.join(", ", "a", "b", "c"); // "a, b, c"

// Conversion
String.valueOf(42);            // "42"
String.valueOf(true);          // "true"
Integer.parseInt("42");        // 42
Double.parseDouble("3.14");    // 3.14
"hello".toCharArray();         // char[]
new String(charArray);         // back to String

// Formatting (Java 15+)
String msg = "Order %s total: ₹%.2f".formatted("ORD-001", 499.50);
// or
String msg2 = String.format("Order %s total: ₹%.2f", "ORD-001", 499.50);

// Check character type
Character.isDigit('5');        // true
Character.isLetter('a');       // true
Character.isWhitespace(' ');   // true
```

**StringBuilder key methods:**
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");           // "Hello World"
sb.insert(5, ",");             // "Hello, World"
sb.delete(5, 6);               // "Hello World" — removes index 5 (inclusive) to 6 (exclusive)
sb.reverse();                  // "dlroW olleH"
sb.replace(0, 5, "Hi");        // replaces index range
sb.charAt(0);                  // 'H'
sb.indexOf("World");           // find substring
sb.length();
sb.toString();                 // convert back to String
```

---

### Common Interview Patterns

**Reverse a string:**
```java
new StringBuilder(str).reverse().toString();
```

**Check palindrome:**
```java
String cleaned = str.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();
String reversed = new StringBuilder(cleaned).reverse().toString();
return cleaned.equals(reversed);
```

**Count character frequency:**
```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : str.toCharArray()) {
    freq.merge(c, 1, Integer::sum); // merge: if key exists, apply sum; else put 1
}
```

**Anagram check:**
```java
char[] a = s1.toCharArray(); Arrays.sort(a);
char[] b = s2.toCharArray(); Arrays.sort(b);
return Arrays.equals(a, b);
```

**Interview questions:**
- "Why is String immutable?" → Thread safety, String pool caching, hashCode caching (HashMap keys), security (passing file paths, class names)
- "What happens when you do `s1 + s2 + s3` in a loop?" → Each `+` creates a new String object. The compiler optimises single-line concatenations to StringBuilder, but NOT inside loops. Always use StringBuilder in loops explicitly.
- "Can you change a String after creation?" → No. All methods return new Strings. The original is untouched.

---

## 10. HashMap — Build It From Scratch (LLD Interview)

### Why This Question Exists

Interviewers ask you to implement HashMap from scratch to test whether you truly understand: hashing, collision resolution, dynamic resizing, and the contract between `hashCode` and `equals`. You can't fake knowing HashMap internals — implementing it exposes every gap.

This is a complete, working implementation that matches Java's real HashMap design at an interview-appropriate level.

---

### The Design

Before writing code, articulate the design out loud in an interview:

1. **Storage:** Array of buckets (nodes). Index = `hash(key) % capacity`.
2. **Collision:** Each bucket holds a linked list of entries with the same hash index.
3. **Resize:** When `size / capacity > loadFactor`, double the capacity and rehash all entries.
4. **hashCode contract:** If `key1.equals(key2)`, then `hash(key1) == hash(key2)`. Used to find the right bucket. Then `equals` confirms the exact key.

---

### Full Implementation

```java
public class CustomHashMap<K, V> {

    // Each entry in a bucket
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private static final int DEFAULT_CAPACITY = 16;
    private static final float LOAD_FACTOR = 0.75f;

    private Node<K, V>[] table;
    private int size;
    private int capacity;

    @SuppressWarnings("unchecked")
    public CustomHashMap() {
        this.capacity = DEFAULT_CAPACITY;
        this.table = new Node[capacity];
        this.size = 0;
    }

    // Hash function — spread bits to reduce clustering
    private int hash(K key) {
        if (key == null) return 0;
        int h = key.hashCode();
        return (h ^ (h >>> 16)) & (capacity - 1); // bitwise AND works because capacity is power of 2
    }

    public void put(K key, V value) {
        int index = hash(key);
        Node<K, V> head = table[index];

        // Walk the chain — update if key already exists
        Node<K, V> curr = head;
        while (curr != null) {
            if (isKeyEqual(curr.key, key)) {
                curr.value = value; // update existing key
                return;
            }
            curr = curr.next;
        }

        // Key not found — insert at head of chain (O(1))
        Node<K, V> newNode = new Node<>(key, value);
        newNode.next = head;
        table[index] = newNode;
        size++;

        // Resize if load factor exceeded
        if ((float) size / capacity > LOAD_FACTOR) {
            resize();
        }
    }

    public V get(K key) {
        int index = hash(key);
        Node<K, V> curr = table[index];
        while (curr != null) {
            if (isKeyEqual(curr.key, key)) return curr.value;
            curr = curr.next;
        }
        return null; // key not found
    }

    public boolean containsKey(K key) {
        return get(key) != null;
    }

    public void remove(K key) {
        int index = hash(key);
        Node<K, V> curr = table[index];
        Node<K, V> prev = null;

        while (curr != null) {
            if (isKeyEqual(curr.key, key)) {
                if (prev == null) table[index] = curr.next; // removing head
                else prev.next = curr.next;                 // bypass the node
                size--;
                return;
            }
            prev = curr;
            curr = curr.next;
        }
    }

    public int size() { return size; }

    // Null-safe key comparison
    private boolean isKeyEqual(K a, K b) {
        if (a == null) return b == null;
        return a.equals(b);
    }

    @SuppressWarnings("unchecked")
    private void resize() {
        int newCapacity = capacity * 2;
        Node<K, V>[] newTable = new Node[newCapacity];
        int oldCapacity = capacity;
        capacity = newCapacity; // update capacity BEFORE rehashing so hash() uses new capacity

        // Rehash all existing entries into new table
        for (int i = 0; i < oldCapacity; i++) {
            Node<K, V> curr = table[i];
            while (curr != null) {
                Node<K, V> next = curr.next; // save next before relinking
                int newIndex = hash(curr.key); // recalculate with new capacity
                curr.next = newTable[newIndex];
                newTable[newIndex] = curr;
                curr = next;
            }
        }
        table = newTable;
    }
}
```

---

### Walkthrough — What to Say in the Interview

When you present this, walk through each decision:

**Why `capacity - 1` in the hash function?**
Because capacity is always a power of 2, `hash & (capacity - 1)` is equivalent to `hash % capacity` but uses a single bitwise AND instruction — much faster. This is why Java always keeps capacity as a power of 2.

**Why insert at the head of the chain?**
O(1) — no need to traverse to the tail. The order within a bucket doesn't matter for correctness.

**Why `h ^ (h >>> 16)` (bit spreading)?**
Without this, keys whose `hashCode()` only differs in the high bits would all map to the same bucket (because low bits determine index). XOR-ing high bits into low bits spreads them out, reducing collisions.

**What happens during resize?**
Every entry must be rehashed because the capacity changed, so `hash & (capacity-1)` gives different results. This is O(n) — but it happens rarely enough that `put` is still O(1) amortized.

**What's the load factor trade-off?**
Lower load factor → fewer collisions, more memory wasted. Higher load factor → more collisions (longer chains), less memory wasted. 0.75 is the empirically optimal balance between time and space.

---

### Extending the Implementation — Follow-up Questions

**"How would you add support for null keys?"**
Handled — `hash()` returns 0 for null key, and `isKeyEqual()` handles null comparison.

**"How would you implement `keySet()` or `entrySet()`?"**
```java
public Set<K> keySet() {
    Set<K> keys = new HashSet<>();
    for (Node<K, V> head : table) {
        Node<K, V> curr = head;
        while (curr != null) {
            keys.add(curr.key);
            curr = curr.next;
        }
    }
    return keys;
}
```

**"How would you make this thread-safe?"**
Option 1: `synchronized` on every method — simple but coarse (like Hashtable).  
Option 2: `ReentrantReadWriteLock` — reads can be concurrent, only writes lock.  
Option 3: Per-bucket locking — lock only the affected bucket during put/get (like ConcurrentHashMap's approach).

**"What if many keys hash to the same bucket — worst case?"**
O(n) for get/put — all entries in one bucket chain. Java's HashMap fixes this by treeifying the bucket (Red-Black tree) when chain length exceeds 8 and table size ≥ 64. You can mention this as a production improvement: replace the linked list with a TreeMap when the bucket grows beyond a threshold.

---

### Cheat Sheet Addition — String + HashMap LLD

| Topic | Key Point | Interview Trigger |
|---|---|---|
| String immutability | New object on every change, pool for literals | "Why is String immutable?" |
| `==` vs `.equals()` | `==` is reference, `.equals()` is content | Classic trap question |
| String pool | `"hello"` → pool. `new String("hello")` → heap | `intern()` to manually pool |
| `+` in loop | Creates O(n) intermediate objects | Always use StringBuilder in loops |
| StringBuilder | Mutable, not thread-safe, fast | Default for string building |
| StringBuffer | Mutable, thread-safe, slower | Rarely needed in modern code |
| HashMap bucket | `hash & (capacity-1)` → index | Why power of 2 capacity? |
| Collision resolution | Linked list per bucket → tree at length 8 | What's treeification? |
| Load factor | `size/capacity > 0.75` → resize | Trade-off: time vs space |
| Resize | Double capacity, rehash all — O(n) but amortized O(1) | Why is put O(1) amortized? |
| hashCode + equals | Both must be consistent — equal objects → same hash | Override both or HashMap breaks |

---

*Keep this guide open during your preparation session. The goal isn't to memorize every line — it's to internalize the intuition behind each concept so you can reason through any interview question from first principles.*
