# Design Patterns — SDE-2 Java Backend Interview Guide

> *Written for Java Backend interviews at Amazon, Google, Microsoft, Atlassian, Adobe, Razorpay, PhonePe, Uber, Flipkart, Meesho, and similar companies. Read this once carefully, then use the cheat sheet at the top for last-minute revision.*

---

## 📋 Table of Contents

### [0. ⚡ 5-Minute Cheat Sheet](#-5-minute-cheat-sheet-read-this-before-your-interview)

---

### [1. Why Design Patterns Exist](#why-design-patterns-exist)

---

### [2. Pattern Categories](#pattern-categories)
- [Creational Patterns](#creational-patterns--how-objects-are-created)
- [Structural Patterns](#structural-patterns--how-objects-are-composed)
- [Behavioral Patterns](#behavioral-patterns--how-objects-communicate)

---

### [3. Creational Patterns](#singleton)
1. [Singleton](#singleton)
2. [Factory Method](#factory-method)
3. [Abstract Factory](#abstract-factory)
4. [Builder](#builder)
5. [Prototype](#prototype)

---

### [4. Structural Patterns](#adapter)
1. [Adapter](#adapter)
2. [Bridge](#bridge)
3. [Composite](#composite)
4. [Decorator](#decorator)
5. [Facade](#facade)
6. [Flyweight](#flyweight)
7. [Proxy](#proxy)

---

### [5. Behavioral Patterns](#observer)
1. [Observer](#observer)
2. [Strategy](#strategy)
3. [Command](#command)
4. [State](#state)
5. [Template Method](#template-method)
6. [Chain of Responsibility](#chain-of-responsibility)
7. [Iterator](#iterator)
8. [Mediator](#mediator)
9. [Memento](#memento)
10. [Visitor](#visitor)
11. [Interpreter](#interpreter)

---

### [6. Pattern Comparisons](#factory-method-vs-abstract-factory)
- [Factory Method vs Abstract Factory](#factory-method-vs-abstract-factory)
- [Factory Method vs Builder](#factory-method-vs-builder)
- [Builder vs Prototype](#builder-vs-prototype)
- [Decorator vs Adapter](#decorator-vs-adapter)
- [Decorator vs Facade](#decorator-vs-facade)
- [Facade vs Adapter](#facade-vs-adapter)
- [Strategy vs State](#strategy-vs-state)
- [State vs Template Method](#state-vs-template-method)
- [Observer vs Pub/Sub](#observer-vs-pubsub)
- [Command vs Strategy](#command-vs-strategy)
- [Proxy vs Decorator](#proxy-vs-decorator)
- [Composite vs Decorator](#composite-vs-decorator)
- [Singleton vs Dependency Injection](#singleton-vs-dependency-injection)

---

### [7. How to Identify Patterns During an Interview](#signal--pattern-mapping)
- [Signal → Pattern Mapping](#signal--pattern-mapping)
- [The Interview Flow](#the-interview-flow)

---

### [8. Patterns in Common LLD Problems](#parking-lot)
- [Parking Lot](#parking-lot)
- [Vending Machine](#vending-machine)
- [Elevator System](#elevator-system)
- [Snake & Ladders](#snake--ladders)
- [Chess](#chess)
- [Splitwise](#splitwise)
- [Movie Ticket Booking (BookMyShow)](#movie-ticket-booking-bookmyshow)
- [Hotel Management](#hotel-management)
- [Logging Framework](#logging-framework-like-slf4jlogback)
- [LRU Cache](#lru-cache)

---

### [9. Pattern Combinations](#builder--factory)
- [Builder + Factory](#builder--factory)
- [Strategy + Factory](#strategy--factory)
- [Observer + Singleton](#observer--singleton)
- [Facade + Adapter](#facade--adapter)
- [Decorator + Composite](#decorator--composite)
- [Chain of Responsibility + Command](#chain-of-responsibility--command)

---

### [10. Key Pattern Groups for Interview Recall](#key-pattern-groups-for-interview-recall)

---

## ⚡ 5-Minute Cheat Sheet (Read This Before Your Interview)

| Pattern | Category | One-Line Intuition | When to Use | When NOT to Use | Key Hint / Trigger | Real-World Example |
|---|---|---|---|---|---|---|
| **Singleton** | Creational | One instance, globally shared | Shared resource like DB pool, config, logger | Overused — avoid if DI works | "We need exactly one..." | Spring `ApplicationContext`, DB ConnectionPool |
| **Factory Method** | Creational | Subclass decides what to create | Object type varies by context/subclass | Simple `new` works fine | "Create X but type depends on..." | `LoggerFactory.getLogger()`, `DriverManager.getConnection()` |
| **Abstract Factory** | Creational | Family of related objects together | UI themes, cloud provider SDKs | Only one product type needed | "Create a family of related objects..." | AWS vs Azure SDK factories, Payment gateway families |
| **Builder** | Creational | Step-by-step construction of complex objects | Many optional params, complex objects | Simple 2-3 field objects | "Too many constructor params..." | `HttpRequest.Builder`, `AlertDialog.Builder`, Kafka `ProducerRecord` |
| **Prototype** | Creational | Clone instead of recreate from scratch | Expensive init, template-based creation | Object is simple to create | "Copy this object with slight changes..." | `Object.clone()`, Spring prototype scope |
| **Adapter** | Structural | Make incompatible interfaces work together | Third-party integration, legacy code | Both interfaces can be changed | "I need X but only have Y..." | `Arrays.asList()`, `InputStreamReader`, payment gateway adapters |
| **Bridge** | Structural | Separate abstraction from implementation | Multiple dimensions of variation | Single abstraction, single implementation | "Avoid M×N explosion of subclasses..." | JDBC drivers, notification channels × message types |
| **Composite** | Structural | Tree structure, treat leaf & branch uniformly | Hierarchical structures | Flat lists, no hierarchy | "Part-whole hierarchy...", "Recursive structure..." | File system, org chart, UI component tree |
| **Decorator** | Structural | Add behavior without modifying class | Add features dynamically, at runtime | Simple subclassing suffices | "Add X to Y without changing Y..." | `BufferedInputStream`, Spring security filters, middleware chains |
| **Facade** | Structural | Simple interface over complex subsystem | Simplify complex APIs for clients | Subsystem is simple already | "Hide complexity behind one entry point..." | Spring `JdbcTemplate`, REST service facade, startup orchestration |
| **Flyweight** | Structural | Share common state across many objects | Millions of similar objects | Few objects, memory not an issue | "Too many objects with shared data..." | String pool, DB connection pool, game sprites/tiles |
| **Proxy** | Structural | Surrogate/placeholder controlling access | Lazy load, access control, caching, logging | Direct access is fine | "Control access to an object..." | Spring AOP, Hibernate lazy loading, API gateway |
| **Observer** | Behavioral | Notify dependents when state changes | Event-driven, pub-sub | Tight coupling is acceptable | "When X happens, Y and Z should react..." | Kafka consumers, Spring events, UI event listeners |
| **Strategy** | Behavioral | Swap algorithms at runtime | Multiple algorithms for same task | Only one algorithm ever needed | "Different behavior based on user/context..." | Payment methods, sorting strategies, compression algorithms |
| **Command** | Behavioral | Encapsulate request as an object | Undo/redo, queuing, logging requests | Fire-and-forget simple calls | "Queue this, undo this, log this request..." | Job queues, transaction rollback, remote commands |
| **State** | Behavioral | Object changes behavior based on internal state | Complex state machines | Only 2-3 simple states | "Object behaves differently based on its state..." | Order lifecycle, vending machine, traffic light, elevator |
| **Template Method** | Behavioral | Define skeleton, let subclasses fill steps | Common algorithm, varying steps | Steps don't vary across subclasses | "Same flow, different implementation steps..." | `AbstractList`, data export pipeline, JUnit lifecycle |
| **Chain of Responsibility** | Behavioral | Pass request along handler chain | Multiple handlers, unknown handler at compile time | One handler is always enough | "One of several handlers should process this..." | Middleware pipeline, approval workflows, exception handlers |
| **Iterator** | Behavioral | Sequential access without exposing structure | Custom collections, multiple traversal strategies | Array access is sufficient | "Traverse this collection without exposing internals..." | Java `Iterator`, `for-each`, Kafka `ConsumerRecords` |
| **Mediator** | Behavioral | Centralize complex interactions between objects | Many-to-many object communication | Objects have simple relationships | "Objects talk to each other too much..." | Chat room, air traffic control, event bus |
| **Memento** | Behavioral | Capture and restore object state | Undo/redo, snapshots, checkpoints | State is trivial to reconstruct | "Save state here, restore it later..." | Text editor undo, game save, transaction rollback |
| **Visitor** | Behavioral | Add operations to objects without changing them | Many operations on stable object structure | Object structure changes frequently | "Apply different operations across an object tree..." | AST processing, report generators, serializers |
| **Interpreter** | Behavioral | Interpret sentences in a grammar | DSL, rule engines, expression parsing | Grammar changes often or is complex | "Parse and evaluate expressions/rules..." | SQL parsers, regex, Spring SpEL |

---

## Why Design Patterns Exist

Before you can answer *what* a design pattern is, you need to understand *why* it exists — because interviewers can always tell the difference between someone who memorized definitions and someone who actually understands the problem being solved.

Software has a recurring problem: the same structural challenges appear again and again across different codebases, domains, and teams. A payment gateway at Razorpay and a notification system at Flipkart look completely different on the surface, but they often share the same underlying structural problems. In the 1990s, four engineers — the Gang of Four (GoF) — catalogued 23 of these recurring solutions into patterns. They weren't inventing new ideas; they were naming solutions that experienced engineers were already using.

**Why experienced developers use them:** Patterns give teams a shared vocabulary. Instead of a 30-minute whiteboard explanation, a senior engineer can say "use a Strategy here" and everyone understands the intent, the structure, and the trade-offs. They also encode decades of hard-won experience about what makes software maintainable, extensible, and testable.

**Common misconceptions:**
- Patterns are not code. They're blueprints. There's no `import strategy.*;` you can use.
- More patterns ≠ better code. Overusing patterns makes code harder to understand.
- Patterns are not the goal. Solving the problem cleanly is the goal. Patterns are a tool.
- Not every problem needs a pattern. Simple problems deserve simple solutions.

**Why interviewers ask about Design Patterns:** In LLD (Low Level Design) rounds, the interviewer is evaluating whether you can think structurally. They want to see if you recognize extensibility problems before writing code. Knowing patterns signals that you've thought through software design problems seriously — not just solved individual coding challenges.

**How Design Patterns differ from Design Principles:** SOLID, DRY, KISS, and YAGNI are principles — abstract rules for good code. Design Patterns are concrete solutions that *apply* those principles. When you use the Strategy pattern, you're applying the Open/Closed Principle. When you use Builder, you're avoiding the Telescoping Constructor anti-pattern. Patterns are SOLID principles made tangible.

**Relationship between SOLID and Design Patterns:**
- **Single Responsibility** → Each class in a pattern has one job. The `ConcreteStrategy` only knows the algorithm.
- **Open/Closed** → Strategy, Decorator, and Observer let you extend behavior without modifying existing classes.
- **Liskov Substitution** → All Strategy implementations must be interchangeable.
- **Interface Segregation** → Patterns favor small, focused interfaces.
- **Dependency Inversion** → Patterns depend on abstractions, not concrete types. Your `PaymentService` depends on `PaymentStrategy`, not `CreditCardPayment`.

**Architecture vs Design Patterns:** Architecture is the big picture — how services communicate, where data lives, which databases you choose. Design Patterns are zoom-in solutions — how classes inside a single service are structured. Microservices is an architecture. Strategy Pattern is a design pattern. Both matter, but they solve problems at different levels of abstraction.

**Frameworks vs Design Patterns:** A framework is a library with opinions — it calls your code, defines the flow. A design pattern is a structural blueprint you implement yourself. Spring is a framework. The patterns inside Spring (Template Method, Factory, Proxy, Observer) are design patterns. You can use patterns without Spring. You can't use Spring without adopting its patterns.

**Pattern vs Library:** A library gives you callable code. A pattern gives you a structural blueprint. You import a library. You implement a pattern.

---

## Pattern Categories

### Creational Patterns — *How objects are created*

Creational patterns deal with object construction. The problem they solve is deceptively simple: the `new` keyword is easy to use, but when your codebase has `new CreditCardProcessor()` scattered across 40 classes, and you need to swap it for `new UPIProcessor()` tomorrow — you understand why object creation deserves its own design thinking.

Creational patterns decouple the *what is being created* from the *how and when it's created*. They give you control over instantiation without scattering construction logic across the codebase.

### Structural Patterns — *How objects are composed*

Structural patterns deal with how classes and objects are assembled into larger structures. The core problem: as systems grow, you need to combine objects in flexible ways without creating brittle inheritance hierarchies that break when requirements change.

Structural patterns make it easier to compose objects, adapt incompatible interfaces, and layer new behavior without touching existing code.

### Behavioral Patterns — *How objects communicate*

Behavioral patterns deal with algorithms and communication between objects. The problem they solve: as logic grows, it becomes tangled — every object knows too much about every other object. Behavioral patterns distribute responsibility cleanly, making it clear which object is responsible for what.

---

# Creational Patterns

---

## Singleton

### The Problem

Imagine you're building a ride-sharing platform. You have a `ConfigurationManager` that loads settings from a remote config server — things like surge pricing multipliers, route algorithm parameters, and feature flags. Loading config is expensive: it involves a network call, deserialization, and caching. If every class in your application creates its own `ConfigurationManager` instance, you're hammering the config server with redundant calls. Worse, if each instance has its own cache, configuration changes don't propagate consistently — one part of your application sees the old surge multiplier while another sees the new one. You need exactly one instance, globally accessible, created once.

### Why Naive Design Fails

The beginner solution is just `new ConfigurationManager()` wherever you need it:

```java
// OrderService.java
ConfigurationManager config = new ConfigurationManager();
double surgeMultiplier = config.get("surge.multiplier");

// PricingService.java
ConfigurationManager config = new ConfigurationManager(); // Another instance!
double surgeMultiplier = config.get("surge.multiplier");
```

This creates multiple instances, each loading config independently. There's no shared cache, no consistent state, and no control over how many instances exist. If you want a single instance, you could pass it around through constructors — but that just moves the problem up the call stack.

### Pattern Introduction

The Singleton pattern ensures a class has exactly one instance and provides a global point of access to it. The class itself is responsible for controlling its instantiation — the constructor is private, and a static method returns the single shared instance.

### Structure

```
┌──────────────────────────────────────┐
│            Singleton                 │
│──────────────────────────────────────│
│ - instance: Singleton (static)       │
│──────────────────────────────────────│
│ - Singleton() [private constructor]  │
│ + getInstance(): Singleton (static)  │
│ + businessMethod()                   │
└──────────────────────────────────────┘
```

### Java Implementation

```java
// Thread-safe Singleton using double-checked locking
public class ConfigurationManager {

    private static volatile ConfigurationManager instance;
    private final Map<String, String> configCache;

    private ConfigurationManager() {
        this.configCache = new ConcurrentHashMap<>();
        loadFromRemote(); // Expensive operation — done only once
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {
            synchronized (ConfigurationManager.class) {
                if (instance == null) {
                    instance = new ConfigurationManager();
                }
            }
        }
        return instance;
    }

    private void loadFromRemote() {
        // Simulate loading from config server
        configCache.put("surge.multiplier", "1.5");
        configCache.put("max.radius.km", "5");
    }

    public String get(String key) {
        return configCache.getOrDefault(key, "");
    }

    public double getDouble(String key) {
        return Double.parseDouble(get(key));
    }
}
```

A cleaner, modern Java approach using enum:

```java
public enum ConfigurationManager {
    INSTANCE;

    private final Map<String, String> configCache = new ConcurrentHashMap<>();

    ConfigurationManager() {
        loadFromRemote();
    }

    private void loadFromRemote() {
        configCache.put("surge.multiplier", "1.5");
    }

    public String get(String key) {
        return configCache.getOrDefault(key, "");
    }
}

// Usage
String value = ConfigurationManager.INSTANCE.get("surge.multiplier");
```

The enum Singleton is the preferred approach in modern Java — it's inherently thread-safe, handles serialization correctly, and prevents reflection-based instantiation attacks.

### Dry Run

1. `PricingService` calls `ConfigurationManager.getInstance()` for the first time.
2. `instance` is `null`, so execution enters the outer null check.
3. The class-level lock is acquired.
4. Inner null check — still null — `new ConfigurationManager()` is called.
5. Constructor runs `loadFromRemote()`, populating the cache.
6. `instance` is assigned and the lock is released.
7. `OrderService` calls `ConfigurationManager.getInstance()` — `instance` is no longer null, the lock is never acquired, and the same instance is returned immediately.

### Real Backend Example

```java
// Database connection pool — classic Singleton use case
public class DatabaseConnectionPool {
    private static volatile DatabaseConnectionPool instance;
    private final HikariDataSource dataSource;

    private DatabaseConnectionPool() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://localhost/rideapp");
        config.setMaximumPoolSize(20);
        this.dataSource = new HikariDataSource(config);
    }

    public static DatabaseConnectionPool getInstance() {
        if (instance == null) {
            synchronized (DatabaseConnectionPool.class) {
                if (instance == null) instance = new DatabaseConnectionPool();
            }
        }
        return instance;
    }

    public Connection getConnection() throws SQLException {
        return dataSource.getConnection();
    }
}
```

### Framework Usage

Spring manages Singleton beans by default — every `@Service`, `@Repository`, and `@Component` is a Singleton within the `ApplicationContext`. SLF4J's `LoggerFactory.getLogger()` returns a shared `Logger` instance per class. `java.lang.Runtime.getRuntime()` is a textbook Singleton.

### Advantages

The primary advantage is **controlled shared state**. When you need a single source of truth — a DB connection pool, a config store, a metric registry — the Singleton ensures no rogue code creates a second instance that diverges. The lazy initialization variant also means expensive resources are only created when first needed.

### Disadvantages

Singleton is the most abused pattern in Java. Overusing it creates hidden global state — your classes have invisible dependencies on the Singleton, making them hard to test in isolation. Unit testing a class that depends on a Singleton requires either mocking the Singleton (awkward) or accepting that the test has side effects. In modern backend development, **Dependency Injection (Spring) is almost always a better approach** than raw Singletons. Spring manages the lifecycle for you without your class knowing it's a Singleton.

### Interview Questions

**Basic:** What is the Singleton pattern and how do you implement it thread-safely in Java?
*Answer: Private constructor, static volatile instance, double-checked locking or enum-based implementation.*

**Intermediate:** How do you break a Singleton and how do you prevent it?
*Answer: Reflection can invoke the private constructor — prevent by throwing an exception in the constructor if instance is already set. Serialization creates a new instance — prevent by implementing `readResolve()`. Enum Singletons are immune to both.*

**Advanced:** Why is Singleton considered an anti-pattern by some engineers?
*Answer: It creates global mutable state, makes testing difficult (tight coupling with no injection point), violates SRP by managing its own lifecycle, and becomes a bottleneck in concurrent systems. Spring's DI is a better alternative because it externalizes lifecycle management.*

### Common Mistakes

Using `synchronized getInstance()` instead of double-checked locking — this works but serializes every access, killing performance. Forgetting the `volatile` keyword — without it, CPU instruction reordering can cause another thread to see a partially-constructed object. Creating Singletons for objects that should reasonably have multiple instances (e.g., `UserService`).

### Best Practices

In Spring applications, let Spring manage Singletons — just mark your class `@Component` or `@Service`. If you must implement Singleton manually, use the enum approach. Avoid Singleton for anything that holds mutable shared state unless you have explicit thread-safety guarantees.

### Summary

Singleton is conceptually simple but tricky to implement correctly under concurrency. In modern Java, prefer Spring-managed beans or enum Singletons. Know how to break it (reflection, serialization) and how to defend against those. Interviewers often use Singleton as a gateway to discuss thread safety, memory models, and DI.

---

## Factory Method

### The Problem

Imagine you're building a notification service for a food delivery platform like Swiggy. You need to send notifications — but through which channel? Sometimes it's SMS when the delivery partner is approaching. Sometimes it's a push notification when the order is placed. Sometimes it's an email with the receipt. The notification sending logic is complex: SMS requires a Twilio client, push requires FCM, email requires SMTP. If you hardcode `new SMSNotification()` in your `OrderService`, switching to a new SMS provider or adding WhatsApp notifications means modifying `OrderService` — a class that should have nothing to do with notification channel implementation.

### Why Naive Design Fails

```java
public class OrderService {
    public void notifyUser(Order order, String channel) {
        if (channel.equals("SMS")) {
            SMSNotification sms = new SMSNotification(twilioClient);
            sms.send(order.getUserPhone(), "Your order is on the way");
        } else if (channel.equals("PUSH")) {
            PushNotification push = new PushNotification(fcmClient);
            push.send(order.getUserDeviceToken(), "Your order is on the way");
        } else if (channel.equals("EMAIL")) {
            EmailNotification email = new EmailNotification(smtpClient);
            email.send(order.getUserEmail(), "Your order is on the way");
        }
    }
}
```

Every time you add WhatsApp, every time you change the SMS provider, you modify `OrderService`. It violates Open/Closed Principle. `OrderService` is now responsible for notification *creation* and *orchestration* — two separate concerns.

### Pattern Introduction

The Factory Method pattern defines an interface for creating objects but lets subclasses (or overriding methods) decide which class to instantiate. The key insight: move the object creation logic out of the business class into a dedicated factory, so the business class depends on the *interface*, not the *concrete class*.

### Structure

```
┌─────────────────────────────┐
│  <<interface>>              │
│  Notification               │
│─────────────────────────────│
│ + send(to, message): void   │
└─────────────────────────────┘
        ▲         ▲         ▲
        │         │         │
┌──────────┐ ┌──────────┐ ┌──────────┐
│   SMS    │ │   Push   │ │  Email   │
│Notification│Notification│Notification│
└──────────┘ └──────────┘ └──────────┘

┌────────────────────────────────┐
│  NotificationFactory           │
│────────────────────────────────│
│ + create(channel): Notification│  ← Factory Method
└────────────────────────────────┘
```

### Java Implementation

```java
// The product interface
public interface Notification {
    void send(String recipient, String message);
}

// Concrete products
public class SMSNotification implements Notification {
    private final TwilioClient twilioClient;

    public SMSNotification(TwilioClient twilioClient) {
        this.twilioClient = twilioClient;
    }

    @Override
    public void send(String recipient, String message) {
        twilioClient.sendSMS(recipient, message);
        System.out.printf("SMS sent to %s: %s%n", recipient, message);
    }
}

public class PushNotification implements Notification {
    private final FCMClient fcmClient;

    public PushNotification(FCMClient fcmClient) {
        this.fcmClient = fcmClient;
    }

    @Override
    public void send(String recipient, String message) {
        fcmClient.pushToDevice(recipient, message);
    }
}

public class EmailNotification implements Notification {
    private final SMTPClient smtpClient;

    public EmailNotification(SMTPClient smtpClient) {
        this.smtpClient = smtpClient;
    }

    @Override
    public void send(String recipient, String message) {
        smtpClient.sendEmail(recipient, "Order Update", message);
    }
}

// The Factory
public class NotificationFactory {
    private final TwilioClient twilioClient;
    private final FCMClient fcmClient;
    private final SMTPClient smtpClient;

    public NotificationFactory(TwilioClient twilioClient, 
                                FCMClient fcmClient, 
                                SMTPClient smtpClient) {
        this.twilioClient = twilioClient;
        this.fcmClient = fcmClient;
        this.smtpClient = smtpClient;
    }

    public Notification create(String channel) {
        return switch (channel.toUpperCase()) {
            case "SMS"   -> new SMSNotification(twilioClient);
            case "PUSH"  -> new PushNotification(fcmClient);
            case "EMAIL" -> new EmailNotification(smtpClient);
            default      -> throw new IllegalArgumentException("Unknown channel: " + channel);
        };
    }
}

// OrderService now has zero knowledge of notification implementations
public class OrderService {
    private final NotificationFactory notificationFactory;

    public OrderService(NotificationFactory notificationFactory) {
        this.notificationFactory = notificationFactory;
    }

    public void notifyUser(Order order, String channel) {
        Notification notification = notificationFactory.create(channel);
        notification.send(order.getUserContact(channel), buildMessage(order));
    }

    private String buildMessage(Order order) {
        return String.format("Your order #%s is on the way!", order.getId());
    }
}
```

### Dry Run

1. An order is placed. `OrderService.notifyUser(order, "SMS")` is called.
2. `notificationFactory.create("SMS")` executes — returns a new `SMSNotification` instance wrapping the Twilio client.
3. `notification.send(order.getUserPhone(), message)` is called on the returned instance.
4. Tomorrow, you add WhatsApp: add `WhatsAppNotification` class, add `"WHATSAPP"` case to the factory. `OrderService` code doesn't change at all.

### Real Backend Example

In Spring, `@Bean` factory methods are the framework's version of this pattern. `DriverManager.getConnection()` is a classic Factory Method that returns the appropriate JDBC driver based on the connection URL. `LoggerFactory.getLogger(MyClass.class)` from SLF4J is another — it returns a `Logger` backed by Logback, Log4J, or whatever is on the classpath.

### Framework Usage

`javax.xml.parsers.DocumentBuilderFactory.newDocumentBuilder()`, `Calendar.getInstance()`, `NumberFormat.getInstance()` are all Factory Methods in the JDK. Spring's `@Bean` methods are factory methods. `ResponseEntity.ok()`, `ResponseEntity.badRequest()` in Spring MVC follow the same pattern.

### Advantages

The Factory Method cleanly separates *object creation* from *object use*. `OrderService` now only cares that it gets *something* that implements `Notification`. You can add new notification channels without touching any existing code — a direct application of the Open/Closed Principle. Testing becomes trivial: inject a mock `NotificationFactory` that returns a stub.

### Disadvantages

If object creation is genuinely simple and unlikely to change, a factory adds indirection for no benefit. The pattern introduces an additional class/interface layer — in a system with 50 simple object creations, 50 factory classes is overengineering.

### Interview Questions

**Basic:** What's the difference between Factory Method and simply calling `new`?
*Answer: Factory Method centralizes and encapsulates creation logic. The caller depends on an interface, not a concrete class. Adding new types doesn't require modifying the caller.*

**Intermediate:** How would you add a new notification channel (e.g., WhatsApp) without violating Open/Closed Principle?
*Answer: Create `WhatsAppNotification implements Notification`, add the case to the factory. No other class changes.*

**Advanced:** When would you prefer Factory Method over Abstract Factory?
*Answer: Factory Method when you have one product type with varying implementations. Abstract Factory when you have families of related products (e.g., SMS provider + email provider + push provider all tied to the same vendor).*

### Common Mistakes

Putting business logic inside the factory (it should only create objects). Creating a factory for every single class "just in case" — YAGNI applies. Not leveraging polymorphism — calling `instanceof` after getting the factory result defeats the purpose.

### Summary

Factory Method is the pattern you reach for when object creation logic is complex, when the type of object depends on runtime context, or when you want to decouple the creator from the created. It's one of the most commonly asked patterns in LLD interviews.

---

## Abstract Factory

### The Problem

You're building an e-commerce payment processing system. You need to support multiple payment providers: Razorpay in India, Stripe in the US, and PayU in Southeast Asia. Each provider has multiple components: a `PaymentGateway` for processing transactions, a `RefundProcessor` for handling refunds, and a `WebhookHandler` for processing payment events. The challenge isn't just swapping one class — each provider gives you a *family* of related objects. If you use Razorpay's gateway, you must use Razorpay's refund processor (they share the same transaction IDs and API contracts). Mixing Razorpay's gateway with Stripe's refund processor would be a bug.

### Why Naive Design Fails

Using separate Factory Methods for each component type breaks the constraint that components must come from the same family:

```java
PaymentGateway gateway = PaymentGatewayFactory.create("RAZORPAY");
RefundProcessor refund = RefundProcessorFactory.create("STRIPE"); // Bug! Mixed families
```

Nothing in the code prevents this mismatch. You'd need runtime validation everywhere to catch it — and that's a design smell.

### Pattern Introduction

Abstract Factory provides an interface for creating families of related or dependent objects without specifying their concrete classes. One factory interface, multiple concrete factories — each concrete factory produces an entire *consistent family* of products.

### Structure

```
┌─────────────────────────────────────────┐
│       <<interface>>                     │
│       PaymentProviderFactory            │
│─────────────────────────────────────────│
│ + createGateway(): PaymentGateway       │
│ + createRefundProcessor(): Refund...    │
│ + createWebhookHandler(): Webhook...    │
└─────────────────────────────────────────┘
           ▲                    ▲
           │                    │
┌──────────────────┐  ┌──────────────────┐
│ RazorpayFactory  │  │  StripeFactory   │
│──────────────────│  │──────────────────│
│ +createGateway() │  │ +createGateway() │
│ +createRefund..()│  │ +createRefund..()│
│ +createWebhook() │  │ +createWebhook() │
└──────────────────┘  └──────────────────┘
```

### Java Implementation

```java
// Abstract Products
public interface PaymentGateway {
    PaymentResult processPayment(PaymentRequest request);
}

public interface RefundProcessor {
    RefundResult processRefund(String transactionId, BigDecimal amount);
}

public interface WebhookHandler {
    void handle(String payload, String signature);
}

// Abstract Factory
public interface PaymentProviderFactory {
    PaymentGateway createGateway();
    RefundProcessor createRefundProcessor();
    WebhookHandler createWebhookHandler();
}

// Razorpay Family
public class RazorpayGateway implements PaymentGateway {
    private final RazorpayClient client;
    
    public RazorpayGateway(String apiKey, String secret) {
        this.client = new RazorpayClient(apiKey, secret);
    }
    
    @Override
    public PaymentResult processPayment(PaymentRequest request) {
        // Razorpay-specific implementation
        return PaymentResult.success(client.createOrder(request.getAmount()));
    }
}

public class RazorpayRefundProcessor implements RefundProcessor {
    private final RazorpayClient client;
    
    public RazorpayRefundProcessor(RazorpayClient client) {
        this.client = client;
    }
    
    @Override
    public RefundResult processRefund(String transactionId, BigDecimal amount) {
        return RefundResult.of(client.refund(transactionId, amount));
    }
}

public class RazorpayFactory implements PaymentProviderFactory {
    private final RazorpayClient sharedClient;
    
    public RazorpayFactory(String apiKey, String secret) {
        this.sharedClient = new RazorpayClient(apiKey, secret);
    }
    
    @Override
    public PaymentGateway createGateway() {
        return new RazorpayGateway(sharedClient);
    }
    
    @Override
    public RefundProcessor createRefundProcessor() {
        return new RazorpayRefundProcessor(sharedClient);
    }
    
    @Override
    public WebhookHandler createWebhookHandler() {
        return new RazorpayWebhookHandler(sharedClient);
    }
}

// Stripe Family — same structure, different implementation
public class StripeFactory implements PaymentProviderFactory {
    private final StripeClient stripeClient;
    
    public StripeFactory(String secretKey) {
        this.stripeClient = new StripeClient(secretKey);
    }
    
    @Override
    public PaymentGateway createGateway() { return new StripeGateway(stripeClient); }
    
    @Override
    public RefundProcessor createRefundProcessor() { return new StripeRefundProcessor(stripeClient); }
    
    @Override
    public WebhookHandler createWebhookHandler() { return new StripeWebhookHandler(stripeClient); }
}

// Client code — knows nothing about specific providers
public class PaymentService {
    private final PaymentGateway gateway;
    private final RefundProcessor refundProcessor;
    private final WebhookHandler webhookHandler;

    public PaymentService(PaymentProviderFactory factory) {
        this.gateway = factory.createGateway();
        this.refundProcessor = factory.createRefundProcessor();
        this.webhookHandler = factory.createWebhookHandler();
    }

    public PaymentResult charge(PaymentRequest request) {
        return gateway.processPayment(request);
    }

    public RefundResult refund(String txnId, BigDecimal amount) {
        return refundProcessor.processRefund(txnId, amount);
    }
}
```

### Dry Run

1. Application starts. Config says `payment.provider=RAZORPAY`.
2. `PaymentProviderFactory factory = new RazorpayFactory(apiKey, secret)` — one factory for the entire family.
3. `new PaymentService(factory)` — gateway, refund processor, and webhook handler are all Razorpay implementations sharing the same client.
4. To switch to Stripe: change one line to `new StripeFactory(secretKey)`. No other code changes.

### Framework Usage

JDBC is a classic Abstract Factory. `Connection`, `Statement`, and `ResultSet` are abstract products. The concrete factory is the JDBC driver (MySQL, PostgreSQL). You write code against the JDBC interfaces, and the concrete implementation is determined by the connection URL. Similarly, Spring Data's repository abstraction creates families of data access objects tied to a specific store (JPA, MongoDB, Redis).

### Interview Questions

**Intermediate:** When do you choose Abstract Factory over Factory Method?
*Answer: Abstract Factory when you need families of related products that must be used together. Factory Method when you just need to vary one product type.*

**Advanced:** What's the cost of adding a new product type (e.g., a `DisputeHandler`) to an existing Abstract Factory?
*Answer: You must modify the abstract factory interface AND every concrete factory implementation — a violation of Open/Closed Principle. This is the main trade-off of Abstract Factory. It's closed for adding new families but open for adding new product types only with changes.*

### Summary

Abstract Factory enforces consistency across related objects. Use it when you have multiple families and mixing families would be a bug. The trade-off is that adding new product types forces changes to all factories.

---

## Builder

### The Problem

You're building an e-commerce order management system. An `Order` object has many fields: customer ID, delivery address, billing address, list of items, payment method, coupon code, special instructions, priority shipping flag, estimated delivery date, warehouse ID, and more. Half of these fields are optional. How do you construct this object cleanly?

Option 1: Telescoping constructors.

```java
new Order(customerId, address, items);
new Order(customerId, address, items, paymentMethod);
new Order(customerId, address, items, paymentMethod, coupon);
new Order(customerId, address, billingAddress, items, paymentMethod, coupon);
// ...and so on
```

By the time you have 8 constructors with 10 parameters each, readability is gone. Callers have no idea what the 7th `String` argument is without checking the signature.

Option 2: Setters everywhere.

```java
Order order = new Order();
order.setCustomerId(customerId);
order.setItems(items);
// ...but nothing prevents you from using the order before setting required fields
```

The object is in an inconsistent state between construction and use. You can't make it immutable.

### Pattern Introduction

The Builder pattern separates the construction of a complex object from its representation. You use a dedicated `Builder` class that accepts optional parameters one step at a time and produces the final, fully-initialized (and potentially immutable) object at the end.

### Structure

```
┌──────────────────────────────────┐
│          Order (Product)         │
│──────────────────────────────────│
│ - customerId: String             │
│ - items: List<OrderItem>         │
│ - couponCode: String             │
│ - priorityShipping: boolean      │
│ [all fields final — immutable]   │
└──────────────────────────────────┘
          ▲  built by
┌──────────────────────────────────┐
│       Order.Builder              │
│──────────────────────────────────│
│ + customerId(String): Builder    │
│ + addItem(OrderItem): Builder    │
│ + couponCode(String): Builder    │
│ + priorityShipping(): Builder    │
│ + build(): Order                 │
└──────────────────────────────────┘
```

### Java Implementation

```java
public final class Order {

    // Required fields
    private final String orderId;
    private final String customerId;
    private final List<OrderItem> items;
    private final DeliveryAddress deliveryAddress;

    // Optional fields
    private final String couponCode;
    private final boolean priorityShipping;
    private final String specialInstructions;
    private final LocalDate requestedDeliveryDate;

    private Order(Builder builder) {
        this.orderId = UUID.randomUUID().toString();
        this.customerId = builder.customerId;
        this.items = List.copyOf(builder.items); // Defensive copy
        this.deliveryAddress = builder.deliveryAddress;
        this.couponCode = builder.couponCode;
        this.priorityShipping = builder.priorityShipping;
        this.specialInstructions = builder.specialInstructions;
        this.requestedDeliveryDate = builder.requestedDeliveryDate;
    }

    // Getters only — no setters, object is immutable
    public String getOrderId() { return orderId; }
    public String getCustomerId() { return customerId; }
    public List<OrderItem> getItems() { return items; }
    public boolean isPriorityShipping() { return priorityShipping; }
    public Optional<String> getCouponCode() { return Optional.ofNullable(couponCode); }

    public static class Builder {
        // Required
        private final String customerId;
        private final List<OrderItem> items = new ArrayList<>();
        private DeliveryAddress deliveryAddress;

        // Optional
        private String couponCode;
        private boolean priorityShipping = false;
        private String specialInstructions;
        private LocalDate requestedDeliveryDate;

        public Builder(String customerId) {
            if (customerId == null || customerId.isBlank()) {
                throw new IllegalArgumentException("customerId is required");
            }
            this.customerId = customerId;
        }

        public Builder deliveryAddress(DeliveryAddress address) {
            this.deliveryAddress = Objects.requireNonNull(address);
            return this;
        }

        public Builder addItem(OrderItem item) {
            this.items.add(Objects.requireNonNull(item));
            return this;
        }

        public Builder couponCode(String couponCode) {
            this.couponCode = couponCode;
            return this;
        }

        public Builder priorityShipping() {
            this.priorityShipping = true;
            return this;
        }

        public Builder specialInstructions(String instructions) {
            this.specialInstructions = instructions;
            return this;
        }

        public Builder requestedDeliveryDate(LocalDate date) {
            this.requestedDeliveryDate = date;
            return this;
        }

        public Order build() {
            if (deliveryAddress == null) {
                throw new IllegalStateException("deliveryAddress is required");
            }
            if (items.isEmpty()) {
                throw new IllegalStateException("Order must have at least one item");
            }
            return new Order(this);
        }
    }
}

// Usage — reads like natural language
Order order = new Order.Builder("CUST-1234")
    .deliveryAddress(new DeliveryAddress("123 MG Road, Bangalore"))
    .addItem(new OrderItem("SKU-001", 2, new BigDecimal("499.00")))
    .addItem(new OrderItem("SKU-002", 1, new BigDecimal("999.00")))
    .couponCode("SAVE10")
    .priorityShipping()
    .build();
```

### Dry Run

1. `new Order.Builder("CUST-1234")` — required customerId captured immediately.
2. Each chained call mutates the builder and returns `this` — allowing method chaining.
3. `.build()` validates required fields, then calls the private `Order(Builder)` constructor.
4. The `Order` object is immutable after construction — no setters exposed.

### Real Backend Example

`HttpRequest.newBuilder()` in Java 11+, `UriComponentsBuilder` in Spring, `ResponseEntity.ok().header("X-Trace", id).body(response)`, Kafka's `ProducerRecord.Builder`, and virtually every modern fluent API uses the Builder pattern. In Spring Boot tests, `MockMvcRequestBuilders` is a builder for test HTTP requests.

### Framework Usage

Lombok's `@Builder` generates Builder code automatically. Spring's `BeanDefinitionBuilder` builds bean definitions. `Alert.Builder` in Android, `WebClient.builder()` in Spring WebFlux — all Builder pattern. Guava's `ImmutableList.builder()` is another classic.

### Advantages

Builder makes construction of complex objects readable and maintainable. The object can be immutable because all fields are set before the constructor runs. Validation logic lives in one place — `build()`. The fluent API reads like English, making the code self-documenting.

### Disadvantages

For simple objects with 2-3 fields, Builder is overkill. You're writing a lot of boilerplate code (mitigated by Lombok). The builder is a mutable intermediate object — in concurrent scenarios, sharing a builder across threads without synchronization is a bug.

### Interview Questions

**Basic:** Why use Builder instead of setters?
*Answer: Builder lets you create immutable objects. With setters, the object is mutable and can be in an inconsistent state. Builder validates all constraints before creating the object.*

**Advanced:** How does Builder enforce required vs optional fields?
*Answer: Required fields go in the Builder constructor (failing fast). Optional fields have sensible defaults or are null. `build()` performs final validation.*

### Summary

Builder is your pattern for any object with many optional fields, or any object that should be immutable after construction. It's pervasive in modern Java APIs. If you see a class with more than 4-5 constructor parameters, that's a smell that Builder should be considered.

---

## Prototype

### The Problem

You're building a hotel booking system. When creating a new booking for a hotel room, the system loads a `RoomConfiguration` object — this involves fetching room amenities, pricing rules, and availability from the database, then applying seasonal adjustments, promotional overrides, and corporate discount tiers. This takes ~200ms. For a typical hotel booking flow, you need to show users multiple room options simultaneously. Creating a fresh `RoomConfiguration` for each display would be unacceptably slow.

You already have one fully-initialized `RoomConfiguration` with all the data. Can you just copy it and make minor adjustments (like changing the room number or applying a specific coupon)?

### Why Naive Design Fails

Creating objects from scratch when you have an existing instance wastes resources. You can't just do `roomConfig2 = roomConfig1` — that's a reference copy, not an object copy. Both variables point to the same object. Modifying `roomConfig2` would corrupt `roomConfig1`.

### Pattern Introduction

The Prototype pattern lets you copy existing objects without depending on their class. The object itself is responsible for cloning — it implements a `clone()` method that returns a copy of itself. The caller doesn't need to know how to construct the object from scratch; it just says "give me a copy of this."

### Java Implementation

```java
public class RoomConfiguration implements Cloneable {
    private String roomType;
    private BigDecimal basePrice;
    private List<String> amenities;
    private Map<String, BigDecimal> pricingRules;
    private boolean breakfastIncluded;

    // Private constructor — force use of factory/prototype
    private RoomConfiguration() {}

    // Static factory for expensive initialization
    public static RoomConfiguration loadFromDatabase(String roomType) {
        RoomConfiguration config = new RoomConfiguration();
        config.roomType = roomType;
        config.amenities = new ArrayList<>(fetchAmenitiesFromDB(roomType));
        config.pricingRules = new HashMap<>(fetchPricingRulesFromDB(roomType));
        config.basePrice = fetchBasePriceFromDB(roomType);
        // ~200ms operation
        return config;
    }

    @Override
    public RoomConfiguration clone() {
        try {
            RoomConfiguration copy = (RoomConfiguration) super.clone();
            // Deep copy mutable fields
            copy.amenities = new ArrayList<>(this.amenities);
            copy.pricingRules = new HashMap<>(this.pricingRules);
            return copy;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException("Clone failed", e);
        }
    }

    public RoomConfiguration withBreakfast() {
        RoomConfiguration copy = this.clone();
        copy.breakfastIncluded = true;
        copy.basePrice = copy.basePrice.add(new BigDecimal("500"));
        return copy;
    }

    public RoomConfiguration forCorporateClient(String corporateId) {
        RoomConfiguration copy = this.clone();
        BigDecimal discount = copy.pricingRules.getOrDefault("CORPORATE_" + corporateId, BigDecimal.ZERO);
        copy.basePrice = copy.basePrice.subtract(discount);
        return copy;
    }
}

// Prototype Registry — cache pre-loaded configurations
public class RoomConfigurationRegistry {
    private final Map<String, RoomConfiguration> prototypes = new HashMap<>();

    public void register(String type) {
        prototypes.put(type, RoomConfiguration.loadFromDatabase(type));
    }

    public RoomConfiguration get(String type) {
        RoomConfiguration prototype = prototypes.get(type);
        if (prototype == null) throw new IllegalArgumentException("Unknown room type: " + type);
        return prototype.clone(); // Always return a clone, never the prototype itself
    }
}

// Usage
RoomConfigurationRegistry registry = new RoomConfigurationRegistry();
registry.register("DELUXE");
registry.register("SUITE");

// Fast — no DB call, just a clone
RoomConfiguration room1 = registry.get("DELUXE");
RoomConfiguration room2 = registry.get("DELUXE").withBreakfast();
RoomConfiguration room3 = registry.get("SUITE").forCorporateClient("TCS");
```

### Real Backend Example

Spring's `prototype` scope — `@Scope("prototype")` — creates a new bean instance on every injection by cloning the bean definition. Java's `Object.clone()` method is the language-level hook. In game development, game object templates (enemy types, building types) are prototypes that get cloned for each instance on the map.

### Interview Questions

**Intermediate:** What's the difference between shallow copy and deep copy in Prototype?
*Answer: Shallow copy (`super.clone()`) copies primitive fields but copies references for objects — both copies point to the same nested objects. Deep copy creates new instances of nested objects too. For Prototype to work correctly, mutable fields must be deep-copied; otherwise modifying a clone modifies the original.*

### Summary

Prototype is useful when object construction is expensive and you have a pre-initialized instance you can copy. The critical implementation detail is correctly performing deep copies of mutable fields. Use a registry to manage prototypes.


---

# Structural Patterns

---

## Adapter

### The Problem

You're integrating a third-party logistics provider (say, Delhivery) into your e-commerce platform. Your platform uses an internal interface `ShippingService` with methods like `shipOrder(Order, Address)` and `trackShipment(String trackingId)`. Delhivery's SDK has completely different method signatures: `createShipment(DelhiveryOrder)` and `getTrackingInfo(String awbNumber)`. You cannot modify Delhivery's SDK (it's a JAR). You also shouldn't modify your `ShippingService` interface because FedEx, BlueDart, and Shiprocket all implement it.

### Why Naive Design Fails

Scattering Delhivery-specific calls across your codebase means if Delhivery changes their API, you hunt down every call site. Worse, your business logic becomes aware of Delhivery's naming conventions — a leaky abstraction.

### Pattern Introduction

The Adapter pattern converts the interface of one class into another interface that clients expect. It's the "wrapper" pattern — you write a class that wraps the incompatible interface and translates calls to the format your system expects.

### Structure

```
┌──────────────────┐     ┌───────────────────────┐     ┌───────────────┐
│  ShippingService │────>│ DelhiveryAdapter       │────>│ DelhiverySDK  │
│  (Target         │     │ (Adapter)              │     │ (Adaptee)     │
│   Interface)     │     │                        │     │               │
│                  │     │ +shipOrder() {          │     │ +createShip() │
│ +shipOrder()     │     │   sdk.createShipment() }│     │ +getTracking()│
│ +trackShipment() │     │ +trackShipment() {      │     └───────────────┘
└──────────────────┘     │   sdk.getTrackingInfo()}│
                         └───────────────────────┘
```

### Java Implementation

```java
// Target interface — what your system expects
public interface ShippingService {
    ShipmentConfirmation shipOrder(Order order, Address address);
    TrackingInfo trackShipment(String trackingId);
}

// Adaptee — Delhivery's SDK (you can't modify this)
public class DelhiverySDK {
    public DelhiveryResponse createShipment(DelhiveryOrder delhiveryOrder) { /* ... */ return null; }
    public DelhiveryTracking getTrackingInfo(String awbNumber) { /* ... */ return null; }
}

// The Adapter — bridges the gap
public class DelhiveryAdapter implements ShippingService {
    private final DelhiverySDK sdk;

    public DelhiveryAdapter(DelhiverySDK sdk) {
        this.sdk = sdk;
    }

    @Override
    public ShipmentConfirmation shipOrder(Order order, Address address) {
        // Translate from your domain model to Delhivery's domain model
        DelhiveryOrder delhiveryOrder = DelhiveryOrder.builder()
            .orderId(order.getId())
            .weight(order.getTotalWeight())
            .recipientName(address.getFullName())
            .pinCode(address.getPincode())
            .build();

        DelhiveryResponse response = sdk.createShipment(delhiveryOrder);

        // Translate response back to your domain model
        return new ShipmentConfirmation(response.getAwbNumber(), response.getEstimatedDelivery());
    }

    @Override
    public TrackingInfo trackShipment(String trackingId) {
        DelhiveryTracking tracking = sdk.getTrackingInfo(trackingId);
        return new TrackingInfo(tracking.getStatus(), tracking.getCurrentLocation(), tracking.getEta());
    }
}

// Your service — knows nothing about Delhivery
public class OrderFulfillmentService {
    private final ShippingService shippingService;

    public OrderFulfillmentService(ShippingService shippingService) {
        this.shippingService = shippingService;
    }

    public void fulfillOrder(Order order) {
        ShipmentConfirmation confirmation = shippingService.shipOrder(order, order.getDeliveryAddress());
        order.setTrackingId(confirmation.getTrackingId());
    }
}
```

### Framework Usage

`Arrays.asList()` adapts an array to `List`. `InputStreamReader` adapts a byte stream to a character reader. Spring's `HandlerAdapter` in Spring MVC adapts different controller types to the DispatcherServlet's expected interface. `HttpServletRequestWrapper` lets you wrap and extend the HttpServletRequest.

### Interview Questions

**Intermediate:** What's the difference between Adapter and Facade?
*Answer: Adapter changes an interface to match another expected interface. Facade simplifies a complex subsystem behind a simple interface. Adapter is about compatibility; Facade is about simplicity. An Adapter wraps one class; a Facade typically wraps multiple.*

**Intermediate:** Class Adapter vs Object Adapter?
*Answer: Class Adapter uses inheritance to extend the adaptee (only possible in languages with multiple inheritance, or via extension). Object Adapter (the one shown above) uses composition — wraps the adaptee. Object Adapter is preferred because it works at runtime, supports multiple adaptees, and doesn't require access to the adaptee's source code.*

### Summary

Adapter is the integration pattern. You'll reach for it every time you're working with a third-party library, legacy system, or external API that doesn't match your domain's interface. It's ubiquitous in real backend systems.

---

## Bridge

### The Problem

You're building a notification system that supports multiple message types (OrderConfirmation, PromotionalOffer, PasswordReset, DeliveryUpdate) and multiple delivery channels (Email, SMS, Push, WhatsApp). A naive hierarchy would require one class per combination: `EmailOrderConfirmation`, `SMSOrderConfirmation`, `PushOrderConfirmation`, `EmailPromotionalOffer`, `SMSPromotionalOffer` — that's 4 types × 4 channels = 16 classes. Add a new channel and you need 4 more classes. This M×N explosion is the exact problem Bridge solves.

### Pattern Introduction

Bridge separates an abstraction from its implementation so the two can vary independently. Instead of `notification type → channel` through inheritance, you use composition: the notification type *has a* channel. Add a new channel: 1 new class. Add a new message type: 1 new class. Never 16.

### Java Implementation

```java
// Implementation hierarchy (the "channel" dimension)
public interface NotificationChannel {
    void deliver(String recipient, String subject, String body);
}

public class EmailChannel implements NotificationChannel {
    private final EmailClient emailClient;
    
    @Override
    public void deliver(String recipient, String subject, String body) {
        emailClient.send(recipient, subject, body);
    }
}

public class SMSChannel implements NotificationChannel {
    private final SMSClient smsClient;
    
    @Override
    public void deliver(String recipient, String subject, String body) {
        smsClient.sendSMS(recipient, body); // SMS ignores subject
    }
}

// Abstraction hierarchy (the "message type" dimension)
public abstract class Notification {
    protected final NotificationChannel channel; // The bridge
    
    protected Notification(NotificationChannel channel) {
        this.channel = channel;
    }
    
    public abstract void send(User user, Map<String, String> templateData);
}

public class OrderConfirmationNotification extends Notification {
    public OrderConfirmationNotification(NotificationChannel channel) {
        super(channel);
    }
    
    @Override
    public void send(User user, Map<String, String> templateData) {
        String body = String.format("Your order #%s has been confirmed. Total: ₹%s",
            templateData.get("orderId"), templateData.get("total"));
        channel.deliver(user.getContactInfo(), "Order Confirmed", body);
    }
}

public class PasswordResetNotification extends Notification {
    public PasswordResetNotification(NotificationChannel channel) {
        super(channel);
    }
    
    @Override
    public void send(User user, Map<String, String> templateData) {
        String body = String.format("Your password reset link: %s (expires in 15 minutes)",
            templateData.get("resetLink"));
        channel.deliver(user.getEmail(), "Password Reset Request", body);
    }
}

// Usage — any combination without M×N classes
Notification smsOrder = new OrderConfirmationNotification(new SMSChannel(smsClient));
Notification emailPassword = new PasswordResetNotification(new EmailChannel(emailClient));
```

### Framework Usage

JDBC is a textbook Bridge. `Connection`, `Statement`, `ResultSet` are abstractions; the concrete drivers (MySQL, PostgreSQL connectors) are implementations. You write JDBC code against the abstractions; swap the driver JAR to change the implementation. Similarly, SLF4J (the abstraction) bridges to Logback or Log4j (the implementation).

### Summary

Bridge is the pattern for avoiding inheritance explosions when you have two independent dimensions of variation. The key question: *"If I have M types and N implementations, do I want M×N classes or M+N classes?"* Bridge gives you M+N.

---

## Composite

### The Problem

You're building a file storage service (like S3 or Google Drive). You have `File` objects and `Folder` objects. A folder can contain files and other folders. You want to calculate the total size of a folder (which means recursively summing the sizes of everything inside). Clients want to treat files and folders uniformly — `getSize()`, `delete()`, `list()` — without caring whether they're dealing with a file or a folder.

### Pattern Introduction

Composite lets you compose objects into tree structures to represent part-whole hierarchies. The key insight: define a common interface that both individual objects (leaves) and containers (composites) implement. The composite delegates operations to its children.

### Java Implementation

```java
// Component — the common interface for both
public interface FileSystemItem {
    String getName();
    long getSizeInBytes();
    void delete();
    void print(String indent);
}

// Leaf
public class File implements FileSystemItem {
    private final String name;
    private final long sizeInBytes;
    private final String storageKey;

    public File(String name, long sizeInBytes, String storageKey) {
        this.name = name;
        this.sizeInBytes = sizeInBytes;
        this.storageKey = storageKey;
    }

    @Override public String getName() { return name; }
    @Override public long getSizeInBytes() { return sizeInBytes; }
    @Override public void delete() { storageService.delete(storageKey); }
    @Override public void print(String indent) { System.out.println(indent + "📄 " + name + " (" + sizeInBytes + " bytes)"); }
}

// Composite
public class Folder implements FileSystemItem {
    private final String name;
    private final List<FileSystemItem> children = new ArrayList<>();

    public Folder(String name) { this.name = name; }

    public void add(FileSystemItem item) { children.add(item); }
    public void remove(FileSystemItem item) { children.remove(item); }

    @Override public String getName() { return name; }

    @Override
    public long getSizeInBytes() {
        // Recursion handled by polymorphism — works for arbitrarily deep trees
        return children.stream().mapToLong(FileSystemItem::getSizeInBytes).sum();
    }

    @Override
    public void delete() {
        children.forEach(FileSystemItem::delete); // Recursive delete
        metadataStore.deleteFolder(name);
    }

    @Override
    public void print(String indent) {
        System.out.println(indent + "📁 " + name);
        children.forEach(item -> item.print(indent + "  "));
    }
}

// Client code — treats files and folders identically
FileSystemItem root = new Folder("root");
Folder docs = new Folder("documents");
docs.add(new File("resume.pdf", 204800, "s3://bucket/resume.pdf"));
docs.add(new File("cover_letter.docx", 51200, "s3://bucket/cover.docx"));

Folder images = new Folder("images");
images.add(new File("profile.jpg", 1048576, "s3://bucket/profile.jpg"));

root.add(docs);
root.add(images);

System.out.println("Total size: " + root.getSizeInBytes()); // Recursive sum
root.print(""); // Recursive print
```

### Framework Usage

Spring's `CompositePropertySource`, Java's `java.awt.Container` (a component that contains components), and JUnit 5's test suite (a `TestSuite` contains `TestCase` objects) all use Composite. In JavaScript frameworks, UI component trees are Composite by nature.

### Summary

Composite is the pattern for hierarchical structures. The trick is the uniform interface — client code never needs an `instanceof` check. If your data structure is a tree and you want recursive operations, reach for Composite.

---

## Decorator

### The Problem

You're building a food delivery platform's order processing pipeline. A basic `OrderProcessor` creates the order. Now you need to add: logging every order, validating the coupon code, checking inventory, notifying the warehouse, and applying loyalty points. You could add all this to `OrderProcessor` — but that violates Single Responsibility. You could subclass it for each combination — `LoggingOrderProcessor`, `LoggingValidatingOrderProcessor` — but that's the M×N explosion again.

The real-world ask is almost always: *"Can we add feature X to Y without changing Y's code?"*

### Pattern Introduction

Decorator attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality. The key mechanic: a decorator implements the same interface as the thing it wraps, holds a reference to it, and adds behavior before/after delegating the call.

### Structure

```
┌──────────────────┐
│  OrderProcessor  │ ← interface
│  +process(order) │
└──────────────────┘
        ▲               ▲
        │               │
┌──────────────────┐  ┌────────────────────────────┐
│  BasicOrder      │  │  OrderProcessorDecorator   │ ← abstract decorator
│  Processor       │  │  - wrapped: OrderProcessor │
│  (Concrete)      │  │  +process() { wrapped... } │
└──────────────────┘  └────────────────────────────┘
                               ▲
                    ┌──────────┼──────────┐
                    │          │          │
             ┌──────────┐ ┌──────────┐ ┌──────────┐
             │ Logging  │ │Inventory │ │ Loyalty  │
             │Decorator │ │Decorator │ │Decorator │
             └──────────┘ └──────────┘ └──────────┘
```

### Java Implementation

```java
public interface OrderProcessor {
    OrderResult process(Order order);
}

public class BasicOrderProcessor implements OrderProcessor {
    private final OrderRepository orderRepository;
    private final PaymentService paymentService;

    public BasicOrderProcessor(OrderRepository orderRepository, PaymentService paymentService) {
        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }

    @Override
    public OrderResult process(Order order) {
        PaymentResult payment = paymentService.charge(order.getPaymentDetails(), order.getTotal());
        if (!payment.isSuccess()) {
            return OrderResult.failed("Payment failed: " + payment.getReason());
        }
        Order savedOrder = orderRepository.save(order);
        return OrderResult.success(savedOrder.getId());
    }
}

// Base decorator
public abstract class OrderProcessorDecorator implements OrderProcessor {
    protected final OrderProcessor wrapped;

    protected OrderProcessorDecorator(OrderProcessor wrapped) {
        this.wrapped = wrapped;
    }

    @Override
    public OrderResult process(Order order) {
        return wrapped.process(order);
    }
}

// Logging decorator
public class LoggingOrderProcessorDecorator extends OrderProcessorDecorator {
    private static final Logger log = LoggerFactory.getLogger(LoggingOrderProcessorDecorator.class);

    public LoggingOrderProcessorDecorator(OrderProcessor wrapped) {
        super(wrapped);
    }

    @Override
    public OrderResult process(Order order) {
        log.info("Processing order for customer: {}, total: {}", order.getCustomerId(), order.getTotal());
        long start = System.currentTimeMillis();
        OrderResult result = super.process(order);
        long elapsed = System.currentTimeMillis() - start;
        log.info("Order processed in {}ms. Success: {}", elapsed, result.isSuccess());
        return result;
    }
}

// Inventory validation decorator
public class InventoryValidationDecorator extends OrderProcessorDecorator {
    private final InventoryService inventoryService;

    public InventoryValidationDecorator(OrderProcessor wrapped, InventoryService inventoryService) {
        super(wrapped);
        this.inventoryService = inventoryService;
    }

    @Override
    public OrderResult process(Order order) {
        for (OrderItem item : order.getItems()) {
            if (!inventoryService.isAvailable(item.getSku(), item.getQuantity())) {
                return OrderResult.failed("Item " + item.getSku() + " is out of stock");
            }
        }
        return super.process(order);
    }
}

// Coupon validation decorator
public class CouponValidationDecorator extends OrderProcessorDecorator {
    private final CouponService couponService;

    public CouponValidationDecorator(OrderProcessor wrapped, CouponService couponService) {
        super(wrapped);
        this.couponService = couponService;
    }

    @Override
    public OrderResult process(Order order) {
        if (order.getCouponCode() != null) {
            DiscountResult discount = couponService.validate(order.getCouponCode(), order.getCustomerId());
            if (!discount.isValid()) {
                return OrderResult.failed("Invalid coupon: " + discount.getReason());
            }
            order.applyDiscount(discount.getAmount());
        }
        return super.process(order);
    }
}

// Assembly — choose decorators based on context
OrderProcessor processor = new LoggingOrderProcessorDecorator(
    new InventoryValidationDecorator(
        new CouponValidationDecorator(
            new BasicOrderProcessor(orderRepo, paymentService),
            couponService
        ),
        inventoryService
    )
);

OrderResult result = processor.process(order);
```

### Dry Run

The call chain executes from outermost to innermost:
1. `LoggingDecorator.process()` — logs start, calls `wrapped.process()`
2. `InventoryValidationDecorator.process()` — checks stock, calls `wrapped.process()`
3. `CouponValidationDecorator.process()` — validates coupon, calls `wrapped.process()`
4. `BasicOrderProcessor.process()` — does the actual work, returns result
5. Each decorator receives the result back and can modify it before returning up the chain.

### Framework Usage

`java.io` streams are the canonical example: `new BufferedReader(new InputStreamReader(new FileInputStream("file.txt")))` — each wraps the previous one, adding buffering, character decoding, and file reading. Spring Security's filter chain is a Decorator chain. Servlet filters wrap `HttpServletRequest`. Spring's `@Transactional` uses AOP-based decoration.

### Interview Questions

**Advanced:** What's the order of decorator execution and how do you control it?
*Answer: Decorators execute from outermost to innermost on the way in, and innermost to outermost on the return. You control execution order by controlling the wrapping order at assembly time.*

**Advanced:** How is Decorator different from Inheritance?
*Answer: Inheritance is static — determined at compile time. Decoration is dynamic — determined at runtime. You can mix and match decorators. Inheritance creates a new type; Decorator extends behavior while keeping the same type.*

### Summary

Decorator is the pattern for cross-cutting concerns: logging, metrics, validation, caching, retry — all of these layer cleanly onto business logic using Decorator. It's the structural backbone of Spring AOP, Java IO streams, and HTTP middleware pipelines.

---

## Facade

### The Problem

You're building a hotel booking service. Booking a hotel room involves multiple subsystems: checking room availability, creating a reservation, charging the payment, sending a confirmation email, allocating housekeeping, and updating loyalty points. Each subsystem has its own service with its own API. The checkout controller shouldn't need to know about all of them.

### Pattern Introduction

Facade provides a simplified, unified interface to a complex subsystem. It doesn't hide the subsystem — you can still use the subsystem directly — but it provides a convenient entry point for common use cases.

### Java Implementation

```java
// The Facade — a single class that orchestrates the subsystem
public class HotelBookingFacade {
    private final AvailabilityService availabilityService;
    private final ReservationService reservationService;
    private final PaymentService paymentService;
    private final NotificationService notificationService;
    private final LoyaltyService loyaltyService;
    private final HousekeepingService housekeepingService;

    // Constructor injection of all subsystem services
    public HotelBookingFacade(AvailabilityService availabilityService,
                               ReservationService reservationService,
                               PaymentService paymentService,
                               NotificationService notificationService,
                               LoyaltyService loyaltyService,
                               HousekeepingService housekeepingService) {
        this.availabilityService = availabilityService;
        this.reservationService = reservationService;
        this.paymentService = paymentService;
        this.notificationService = notificationService;
        this.loyaltyService = loyaltyService;
        this.housekeepingService = housekeepingService;
    }

    public BookingConfirmation bookRoom(BookingRequest request) {
        // 1. Check availability
        RoomAvailability availability = availabilityService.check(
            request.getHotelId(), request.getRoomType(), 
            request.getCheckIn(), request.getCheckOut());
        
        if (!availability.isAvailable()) {
            throw new RoomNotAvailableException("No rooms available for the requested dates");
        }

        // 2. Create reservation (hold the room)
        Reservation reservation = reservationService.create(request, availability.getRoomId());

        // 3. Charge payment
        PaymentResult payment;
        try {
            payment = paymentService.charge(request.getPaymentDetails(), availability.getTotalPrice());
        } catch (PaymentException e) {
            reservationService.cancel(reservation.getId()); // Compensate
            throw new BookingPaymentException("Payment failed: " + e.getMessage());
        }

        // 4. Confirm reservation
        reservationService.confirm(reservation.getId(), payment.getTransactionId());

        // 5. Side effects (non-blocking ideally)
        notificationService.sendBookingConfirmation(request.getGuestEmail(), reservation);
        loyaltyService.awardPoints(request.getUserId(), availability.getTotalPrice());
        housekeepingService.schedulePreparation(availability.getRoomId(), request.getCheckIn());

        return new BookingConfirmation(reservation.getId(), reservation.getConfirmationCode());
    }
}

// The controller — beautifully simple
@RestController
public class BookingController {
    private final HotelBookingFacade bookingFacade;

    @PostMapping("/bookings")
    public ResponseEntity<BookingConfirmation> book(@RequestBody BookingRequest request) {
        BookingConfirmation confirmation = bookingFacade.bookRoom(request);
        return ResponseEntity.ok(confirmation);
    }
}
```

### Framework Usage

`JdbcTemplate` is a Facade over JDBC — it hides connection management, statement creation, result set iteration, and exception translation. `RestTemplate` is a Facade over HTTP client complexity. Spring Boot's auto-configuration is a Facade over complex Spring setup.

### Interview Questions

**Intermediate:** How is Facade different from Adapter?
*Answer: Adapter changes an incompatible interface to a compatible one. Facade simplifies a complex interface (multiple classes/methods) into a simple one. Adapter is about interface compatibility; Facade is about usability.*

### Summary

Facade is the "simplicity" pattern. Every time you have a use case that requires orchestrating multiple services, a Facade is the right place to put that orchestration logic, keeping controllers and other callers blissfully unaware of the complexity underneath.

---

## Flyweight

### The Problem

You're building a multiplayer online game's backend. The game map has 10,000 trees rendered on it. Each tree has a type (Oak, Pine, Birch), texture, color, and size — but also an x,y position. If you store all these fields in every tree object, you have 10,000 objects each holding a large texture byte array. Memory usage is crippling.

The observation: most tree objects share the same type, texture, and color. Only x,y position differs per tree. Why store the shared data 10,000 times?

### Pattern Introduction

Flyweight shares fine-grained objects to avoid the overhead of creating a large number of similar objects. The pattern splits object state into *intrinsic* (shared, immutable) and *extrinsic* (unique per instance). Only the intrinsic state is shared via the Flyweight. Extrinsic state is passed in at operation time.

### Java Implementation

```java
// Flyweight — intrinsic state (shared, immutable)
public class TreeType {
    private final String name;
    private final String texture; // Large byte array in reality
    private final Color color;

    public TreeType(String name, String texture, Color color) {
        this.name = name;
        this.texture = texture;
        this.color = color;
    }

    public void render(int x, int y, float scale) {
        // extrinsic state (x, y, scale) passed in — not stored here
        System.out.printf("Rendering %s at (%d,%d) scale=%.1f%n", name, x, y, scale);
    }
}

// Flyweight Factory — the cache
public class TreeTypeFactory {
    private static final Map<String, TreeType> pool = new ConcurrentHashMap<>();

    public static TreeType get(String name, String texture, Color color) {
        return pool.computeIfAbsent(name, k -> new TreeType(name, texture, color));
        // Only 3-5 TreeType objects exist no matter how many trees are on the map
    }
}

// Context — holds extrinsic state, references shared Flyweight
public class Tree {
    private final int x;
    private final int y;
    private final float scale;
    private final TreeType type; // Shared Flyweight reference

    public Tree(int x, int y, float scale, TreeType type) {
        this.x = x;
        this.y = y;
        this.scale = scale;
        this.type = type;
    }

    public void render() {
        type.render(x, y, scale); // Extrinsic state passed to Flyweight
    }
}

// Usage — 10,000 trees, only 3 TreeType objects in memory
TreeType oak = TreeTypeFactory.get("Oak", "/textures/oak.png", Color.GREEN);
List<Tree> forest = new ArrayList<>();
for (int i = 0; i < 10000; i++) {
    forest.add(new Tree(random.nextInt(1000), random.nextInt(1000), 1.0f, oak));
}
```

**Backend analogy:** Java's `String` pool is Flyweight. DB connection pools share connections (intrinsic: connection params; extrinsic: current query). Character objects in Java (`Character.valueOf()`) cache `-128` to `127`.

### Summary

Flyweight is a memory optimization pattern. Use it when you have a very large number of objects that share significant state. The design discipline it requires — clearly identifying intrinsic vs extrinsic state — is what makes it work.

---

## Proxy

### The Problem

You're building a financial reporting service. Generating a report involves fetching millions of rows from a data warehouse, applying complex calculations, and formatting the output — it takes 30 seconds. Users often request the same report multiple times. You don't want to regenerate it on every request. You also need access control — only finance managers should see P&L reports.

You can't modify the original `ReportGenerator` class (it's in another team's module). You need caching and access control *around* it.

### Pattern Introduction

Proxy provides a surrogate or placeholder for another object to control access to it. The proxy implements the same interface as the real subject, so clients can't tell the difference. The proxy intercepts calls and can add behavior (caching, logging, access control, lazy loading) before/after delegating to the real object.

### Types of Proxy

There are four common variants. A **Virtual Proxy** lazily initializes an expensive object only when it's first needed. A **Protection Proxy** controls access based on permissions. A **Caching Proxy** stores results and returns cached values on repeated calls. A **Remote Proxy** represents an object in a different address space (like a stub in RPC).

### Java Implementation

```java
public interface ReportService {
    Report generateReport(String reportType, DateRange dateRange, User requestingUser);
}

// Real implementation — expensive
public class ReportGeneratorService implements ReportService {
    @Override
    public Report generateReport(String reportType, DateRange dateRange, User requestingUser) {
        // Expensive: queries data warehouse, 30 seconds
        return dataWarehouse.generateReport(reportType, dateRange);
    }
}

// Proxy — caching + access control in front of real service
public class SecuredCachingReportProxy implements ReportService {
    private final ReportService realService;
    private final Map<String, Report> cache = new ConcurrentHashMap<>();
    private final AuthorizationService authService;

    public SecuredCachingReportProxy(ReportService realService, AuthorizationService authService) {
        this.realService = realService;
        this.authService = authService;
    }

    @Override
    public Report generateReport(String reportType, DateRange dateRange, User requestingUser) {
        // Access control (Protection Proxy behavior)
        if (!authService.canAccess(requestingUser, reportType)) {
            throw new AccessDeniedException("User " + requestingUser.getId() + 
                " is not authorized to view " + reportType + " reports");
        }

        // Cache lookup (Virtual/Caching Proxy behavior)
        String cacheKey = reportType + "_" + dateRange.toString();
        Report cached = cache.get(cacheKey);
        if (cached != null && !cached.isExpired()) {
            return cached;
        }

        // Delegate to real service
        Report report = realService.generateReport(reportType, dateRange, requestingUser);
        cache.put(cacheKey, report);
        return report;
    }
}
```

### Framework Usage

Spring AOP creates runtime proxies — every `@Transactional`, `@Cacheable`, `@Async` method is intercepted by a proxy. Hibernate creates proxies for lazy-loaded associations — the `user.getOrders()` call might return a Hibernate Proxy that fetches from the DB only when first accessed. `java.lang.reflect.Proxy` creates dynamic proxies at runtime. Spring Data JPA repository interfaces are implemented by proxies at runtime.

### Interview Questions

**Advanced:** How does Spring's `@Transactional` use Proxy, and what's its well-known limitation?
*Answer: Spring wraps your bean in a JDK/CGLIB proxy. When an external class calls your `@Transactional` method, the call goes through the proxy, which starts/commits the transaction. But if method A in the same class calls `@Transactional` method B (self-invocation), the call bypasses the proxy — B doesn't get its own transaction. This is the self-invocation proxy bypass problem.*

### Summary

Proxy is the "control access" pattern. It's one of the most important patterns in Java because Spring AOP is built entirely on it. Understanding Proxy is key to understanding how `@Transactional`, `@Cacheable`, `@Async`, and virtually all Spring magic works under the hood.


---

# Behavioral Patterns

---

## Observer

### The Problem

You're building an order management system for a food delivery app. When an order status changes to "DELIVERED", multiple things need to happen: the customer gets a push notification, the delivery partner's earning is credited, the restaurant's order count is updated, loyalty points are awarded, and analytics records the event. If `OrderService.markDelivered()` calls each of these directly, `OrderService` becomes tightly coupled to the notification service, payment service, restaurant service, loyalty service, and analytics service. It's a mess of dependencies. And every new "thing that happens on delivery" requires modifying `OrderService`.

### Pattern Introduction

Observer defines a one-to-many dependency between objects so that when one object (the Subject) changes state, all its dependents (Observers) are notified and updated automatically. The Subject knows nothing specific about its Observers — they interact through an abstract interface.

### Java Implementation

```java
// Observer interface
public interface OrderEventListener {
    void onOrderStatusChanged(OrderStatusEvent event);
}

// Event class
public record OrderStatusEvent(
    String orderId, 
    String customerId, 
    OrderStatus previousStatus, 
    OrderStatus newStatus,
    Instant timestamp
) {}

// Subject (Observable)
public class OrderService {
    private final List<OrderEventListener> listeners = new CopyOnWriteArrayList<>();
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public void registerListener(OrderEventListener listener) {
        listeners.add(listener);
    }

    public void removeListener(OrderEventListener listener) {
        listeners.remove(listener);
    }

    public void updateOrderStatus(String orderId, OrderStatus newStatus) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        
        OrderStatus previousStatus = order.getStatus();
        order.setStatus(newStatus);
        orderRepository.save(order);

        // Notify all observers
        OrderStatusEvent event = new OrderStatusEvent(
            orderId, order.getCustomerId(), previousStatus, newStatus, Instant.now());
        listeners.forEach(listener -> listener.onOrderStatusChanged(event));
    }
}

// Concrete Observers
public class CustomerNotificationListener implements OrderEventListener {
    private final NotificationService notificationService;

    @Override
    public void onOrderStatusChanged(OrderStatusEvent event) {
        if (event.newStatus() == OrderStatus.DELIVERED) {
            notificationService.sendPush(event.customerId(), 
                "Your order has been delivered! Rate your experience.");
        } else if (event.newStatus() == OrderStatus.OUT_FOR_DELIVERY) {
            notificationService.sendPush(event.customerId(), 
                "Your delivery partner is on the way!");
        }
    }
}

public class LoyaltyPointsListener implements OrderEventListener {
    private final LoyaltyService loyaltyService;

    @Override
    public void onOrderStatusChanged(OrderStatusEvent event) {
        if (event.newStatus() == OrderStatus.DELIVERED) {
            loyaltyService.awardDeliveryPoints(event.customerId(), event.orderId());
        }
    }
}

public class AnalyticsListener implements OrderEventListener {
    private final AnalyticsClient analytics;

    @Override
    public void onOrderStatusChanged(OrderStatusEvent event) {
        analytics.track("ORDER_STATUS_CHANGED", Map.of(
            "orderId", event.orderId(),
            "from", event.previousStatus().name(),
            "to", event.newStatus().name()
        ));
    }
}

// Wiring — in Spring @Configuration
orderService.registerListener(new CustomerNotificationListener(notificationService));
orderService.registerListener(new LoyaltyPointsListener(loyaltyService));
orderService.registerListener(new AnalyticsListener(analyticsClient));
```

### Framework Usage

Spring's `ApplicationEventPublisher` / `@EventListener` is Observer. Kafka consumers are Observers subscribed to topics. `java.util.Observer` (deprecated) was the original JDK implementation. Spring Data's auditing features use entity lifecycle callbacks — another Observer variant.

### Observer vs Pub/Sub

Observer is synchronous and typically in-process. The Subject holds direct references to Observers. Pub/Sub (as in Kafka, RabbitMQ) is asynchronous and decoupled through a message broker. The publisher doesn't know subscribers. Pub/Sub crosses process/network boundaries; Observer doesn't.

### Summary

Observer is the event-driven pattern. It's one of the most important patterns for building loosely coupled systems. Whenever you see "when X happens, Y should react," think Observer.

---

## Strategy

### The Problem

You're building the pricing engine for a cab-hailing app (like Ola/Uber). Pricing logic varies: normal rides use a base fare formula, surge pricing kicks in during peak hours, corporate rides use flat rates, shared rides use a per-seat calculation, and outstation trips use a different per-km rate. All of this pricing logic is in one `PricingService` with massive if-else blocks. Every new pricing model requires modifying and testing the entire class.

### Pattern Introduction

Strategy defines a family of algorithms, encapsulates each one, and makes them interchangeable. The context (PricingService) is decoupled from the algorithm — it holds a reference to a `PricingStrategy` interface and delegates to it. Swapping strategies changes the algorithm without changing the context.

### Java Implementation

```java
// Strategy interface
public interface PricingStrategy {
    BigDecimal calculateFare(RideDetails rideDetails);
    String getStrategyName();
}

// Concrete strategies
public class StandardPricingStrategy implements PricingStrategy {
    private static final BigDecimal BASE_FARE = new BigDecimal("30.00");
    private static final BigDecimal PER_KM_RATE = new BigDecimal("12.00");
    private static final BigDecimal PER_MINUTE_RATE = new BigDecimal("1.50");

    @Override
    public BigDecimal calculateFare(RideDetails ride) {
        BigDecimal distanceFare = PER_KM_RATE.multiply(ride.getDistanceKm());
        BigDecimal timeFare = PER_MINUTE_RATE.multiply(BigDecimal.valueOf(ride.getDurationMinutes()));
        return BASE_FARE.add(distanceFare).add(timeFare);
    }

    @Override
    public String getStrategyName() { return "STANDARD"; }
}

public class SurgePricingStrategy implements PricingStrategy {
    private final PricingStrategy base;
    private final BigDecimal surgeMultiplier;

    public SurgePricingStrategy(PricingStrategy base, BigDecimal surgeMultiplier) {
        this.base = base;
        this.surgeMultiplier = surgeMultiplier;
    }

    @Override
    public BigDecimal calculateFare(RideDetails ride) {
        return base.calculateFare(ride).multiply(surgeMultiplier);
    }

    @Override
    public String getStrategyName() { return "SURGE_" + surgeMultiplier + "x"; }
}

public class CorporateFlatRatePricingStrategy implements PricingStrategy {
    private final Map<String, BigDecimal> corporateRates;

    public CorporateFlatRatePricingStrategy(Map<String, BigDecimal> corporateRates) {
        this.corporateRates = corporateRates;
    }

    @Override
    public BigDecimal calculateFare(RideDetails ride) {
        return corporateRates.getOrDefault(ride.getCorporateAccountId(), 
            new BigDecimal("200.00")); // Default flat rate
    }

    @Override
    public String getStrategyName() { return "CORPORATE_FLAT"; }
}

// Context
public class PricingService {
    private final SurgeDetectionService surgeDetection;
    private final PricingStrategy standardStrategy;

    public PricingService(SurgeDetectionService surgeDetection) {
        this.surgeDetection = surgeDetection;
        this.standardStrategy = new StandardPricingStrategy();
    }

    public FareEstimate estimateFare(RideRequest request) {
        PricingStrategy strategy = selectStrategy(request);
        BigDecimal fare = strategy.calculateFare(buildRideDetails(request));
        return new FareEstimate(fare, strategy.getStrategyName());
    }

    private PricingStrategy selectStrategy(RideRequest request) {
        if (request.isCorporateRide()) {
            return new CorporateFlatRatePricingStrategy(corporateRates);
        }
        
        SurgeInfo surge = surgeDetection.getSurgeInfo(request.getPickupLocation());
        if (surge.isActive()) {
            return new SurgePricingStrategy(standardStrategy, surge.getMultiplier());
        }
        
        return standardStrategy;
    }
}
```

### Framework Usage

`java.util.Comparator` is Strategy — you plug in different comparison strategies. `java.util.concurrent.ThreadPoolExecutor` accepts a `RejectedExecutionHandler` strategy. Spring Security's `AuthenticationStrategy`, `PasswordEncoder` implementations — all Strategy pattern.

### Strategy vs State

Both involve swapping behavior at runtime. The difference: in Strategy, the client typically chooses the strategy explicitly from outside. In State, the object changes its own state (and therefore behavior) based on internal events. Strategy is controlled externally; State is self-governing.

### Summary

Strategy is the "algorithm swapping" pattern. Any time you have `if (X) do A else if (Y) do B else do C` in a method that's likely to grow, reach for Strategy. It's one of the most used patterns in real backends.

---

## Command

### The Problem

You're building an order management system. Users can place orders, cancel orders, and modify orders. You need: (1) the ability to undo operations — if a payment fails after warehouse allocation, you need to roll back the allocation, (2) the ability to queue operations — orders should be processed asynchronously during peak load, (3) an audit log of every operation.

### Pattern Introduction

Command encapsulates a request as an object, letting you parameterize operations, queue them, log them, and support undoable operations. Each operation becomes a `Command` object with an `execute()` method and optionally an `undo()` method.

### Java Implementation

```java
public interface Command {
    void execute();
    void undo();
    String getDescription();
}

public class PlaceOrderCommand implements Command {
    private final Order order;
    private final OrderRepository orderRepo;
    private final InventoryService inventoryService;
    private String createdOrderId; // Stored for undo

    public PlaceOrderCommand(Order order, OrderRepository orderRepo, InventoryService inventoryService) {
        this.order = order;
        this.orderRepo = orderRepo;
        this.inventoryService = inventoryService;
    }

    @Override
    public void execute() {
        inventoryService.reserve(order.getItems());
        Order savedOrder = orderRepo.save(order);
        this.createdOrderId = savedOrder.getId();
    }

    @Override
    public void undo() {
        if (createdOrderId != null) {
            orderRepo.delete(createdOrderId);
            inventoryService.release(order.getItems());
        }
    }

    @Override
    public String getDescription() {
        return "PlaceOrder for customer " + order.getCustomerId();
    }
}

// Command processor with audit log and undo stack
public class OrderCommandProcessor {
    private final Deque<Command> history = new ArrayDeque<>();
    private final AuditLogService auditLog;

    public OrderCommandProcessor(AuditLogService auditLog) {
        this.auditLog = auditLog;
    }

    public void execute(Command command) {
        command.execute();
        history.push(command);
        auditLog.record(command.getDescription(), Instant.now(), AuditAction.EXECUTED);
    }

    public void undoLast() {
        if (!history.isEmpty()) {
            Command last = history.pop();
            last.undo();
            auditLog.record(last.getDescription(), Instant.now(), AuditAction.UNDONE);
        }
    }
}
```

### Framework Usage

Spring's `@Transactional` — the transaction itself is a command that can be rolled back. Message queue consumers process `Message` objects — each message is effectively a command. `java.lang.Runnable` and `java.util.concurrent.Callable` are command interfaces. JPA's dirty checking accumulates changes as commands that are flushed together.

### Summary

Command shines when you need undo/redo, operation queuing, or audit logging. It's the pattern behind transactional systems and task queues.

---

## State

### The Problem

You're building an order processing system. An order has states: PLACED → CONFIRMED → PACKAGED → SHIPPED → DELIVERED, and also CANCELLED (allowed from PLACED or CONFIRMED but not SHIPPED). The state transitions have rules. A naive implementation puts all this logic in one `Order` class with cascading if-else blocks:

```java
if (status == PLACED) {
    if (action == CONFIRM) { ... }
    else if (action == CANCEL) { ... }
    else throw new InvalidStateException();
} else if (status == CONFIRMED) { ... }
// And so on for 6 states × 5 actions = 30 combinations
```

This becomes unmaintainable. Adding a new state requires touching the entire class.

### Pattern Introduction

State allows an object to alter its behavior when its internal state changes. The object appears to change its class. Each state is extracted into its own class. The context (Order) delegates behavior to the current state object.

### Java Implementation

```java
public interface OrderState {
    void confirm(OrderContext order);
    void cancel(OrderContext order);
    void ship(OrderContext order);
    void deliver(OrderContext order);
    String getStateName();
}

// Default implementation throws exceptions for illegal transitions
public abstract class AbstractOrderState implements OrderState {
    @Override
    public void confirm(OrderContext order) { throw new InvalidStateTransitionException("Cannot confirm from " + getStateName()); }
    @Override
    public void cancel(OrderContext order) { throw new InvalidStateTransitionException("Cannot cancel from " + getStateName()); }
    @Override
    public void ship(OrderContext order) { throw new InvalidStateTransitionException("Cannot ship from " + getStateName()); }
    @Override
    public void deliver(OrderContext order) { throw new InvalidStateTransitionException("Cannot deliver from " + getStateName()); }
}

public class PlacedState extends AbstractOrderState {
    @Override
    public void confirm(OrderContext order) {
        order.setStatus("CONFIRMED");
        order.setState(new ConfirmedState());
        order.notifyCustomer("Your order has been confirmed");
    }

    @Override
    public void cancel(OrderContext order) {
        order.setStatus("CANCELLED");
        order.setState(new CancelledState());
        order.refundPayment();
    }

    @Override
    public String getStateName() { return "PLACED"; }
}

public class ConfirmedState extends AbstractOrderState {
    @Override
    public void cancel(OrderContext order) {
        order.setStatus("CANCELLED");
        order.setState(new CancelledState());
        order.refundPayment();
        order.releaseInventory();
    }

    @Override
    public void ship(OrderContext order) {
        order.setStatus("SHIPPED");
        order.setState(new ShippedState());
        order.sendTrackingInfo();
    }

    @Override
    public String getStateName() { return "CONFIRMED"; }
}

public class ShippedState extends AbstractOrderState {
    @Override
    public void deliver(OrderContext order) {
        order.setStatus("DELIVERED");
        order.setState(new DeliveredState());
        order.creditDeliveryPartnerEarnings();
        order.awardLoyaltyPoints();
    }

    @Override
    public String getStateName() { return "SHIPPED"; }
}

// Context
public class OrderContext {
    private OrderState currentState;
    private String status;
    // other fields...

    public OrderContext() {
        this.currentState = new PlacedState();
        this.status = "PLACED";
    }

    // Delegate to current state
    public void confirm() { currentState.confirm(this); }
    public void cancel() { currentState.cancel(this); }
    public void ship() { currentState.ship(this); }
    public void deliver() { currentState.deliver(this); }

    // Package-visible setters for state transitions
    void setState(OrderState state) { this.currentState = state; }
    void setStatus(String status) { this.status = status; }
    String getCurrentStateName() { return currentState.getStateName(); }
}
```

### Summary

State is the pattern when your object's behavior fundamentally changes based on its current state, and the number of states × transitions makes if-else unmanageable. Vending machines, elevator controllers, and order lifecycles are canonical examples.

---

## Template Method

### The Problem

You're building a data export pipeline. You need to export data to CSV, Excel, and PDF. The *flow* is identical: (1) validate request, (2) fetch data from DB, (3) apply filters, (4) format data, (5) write to file, (6) send to storage. But steps 4 and 5 differ completely between formats. You don't want to duplicate the flow three times.

### Pattern Introduction

Template Method defines the skeleton of an algorithm in a base class, deferring some steps to subclasses. The base class calls abstract methods that subclasses override. The *structure* is fixed; the *details* vary.

### Java Implementation

```java
public abstract class DataExportTemplate {

    // Template method — defines the algorithm skeleton (final: don't override this)
    public final ExportResult export(ExportRequest request) {
        validateRequest(request);             // Concrete step
        List<Record> data = fetchData(request); // Concrete step
        List<Record> filtered = applyFilters(data, request.getFilters()); // Concrete step
        byte[] formatted = formatData(filtered); // Abstract — subclass implements
        String storageKey = writeToStorage(formatted, request.getFileName()); // Concrete step
        return new ExportResult(storageKey, formatted.length);
    }

    // Concrete steps — shared implementation
    private void validateRequest(ExportRequest request) {
        if (request.getDateRange() == null) throw new InvalidRequestException("Date range required");
    }

    private List<Record> fetchData(ExportRequest request) {
        return dataRepository.findByDateRange(request.getDateRange());
    }

    private List<Record> applyFilters(List<Record> data, List<Filter> filters) {
        return filters.stream()
            .reduce(data, (d, f) -> f.apply(d), (a, b) -> b);
    }

    private String writeToStorage(byte[] data, String fileName) {
        return storageService.upload(data, fileName);
    }

    // Abstract steps — subclasses must implement these
    protected abstract byte[] formatData(List<Record> data);
    protected abstract String getFileExtension();

    // Hook — subclasses MAY override (optional customization)
    protected String buildFileName(ExportRequest request) {
        return "export_" + request.getDateRange() + "." + getFileExtension();
    }
}

public class CsvExporter extends DataExportTemplate {
    @Override
    protected byte[] formatData(List<Record> data) {
        StringBuilder csv = new StringBuilder("id,name,amount,date\n");
        data.forEach(r -> csv.append(String.format("%s,%s,%s,%s\n", 
            r.getId(), r.getName(), r.getAmount(), r.getDate())));
        return csv.toString().getBytes(StandardCharsets.UTF_8);
    }

    @Override
    protected String getFileExtension() { return "csv"; }
}

public class ExcelExporter extends DataExportTemplate {
    @Override
    protected byte[] formatData(List<Record> data) {
        // Apache POI code to create Excel workbook
        Workbook workbook = new XSSFWorkbook();
        Sheet sheet = workbook.createSheet("Export");
        // ... row creation logic
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        workbook.write(out);
        return out.toByteArray();
    }

    @Override
    protected String getFileExtension() { return "xlsx"; }
}
```

### Framework Usage

`AbstractList` and `AbstractMap` in the JDK use Template Method — implement `get()` and `size()` and you get the full `List` behavior for free. JUnit's test lifecycle (`@BeforeEach`, `@Test`, `@AfterEach`) is Template Method. Spring's `JdbcTemplate` uses Template Method internally — you provide the `RowMapper`, it handles connection management. Spring Data's `SimpleJpaRepository` does the same.

### Summary

Template Method is the pattern for "same flow, different steps." It enforces a consistent process while allowing customization at specific points. The `final` keyword on the template method is important — it prevents subclasses from breaking the algorithm structure.

---

## Chain of Responsibility

### The Problem

You're building an API gateway for a banking application. Every incoming request needs to pass through: authentication, rate limiting, request logging, input validation, and fraud detection. Each handler has a clear, single responsibility. Some handlers may stop the chain (e.g., authentication fails → return 401 immediately). The exact chain composition should be configurable.

### Pattern Introduction

Chain of Responsibility passes a request along a chain of handlers. Each handler decides either to process the request and stop the chain, or to pass it to the next handler. The sender doesn't know which handler will ultimately process the request.

### Java Implementation

```java
public abstract class RequestHandler {
    private RequestHandler next;

    public RequestHandler setNext(RequestHandler next) {
        this.next = next;
        return next; // Returns next for chaining: handler.setNext(a).setNext(b)
    }

    public abstract RequestContext handle(RequestContext context);

    protected RequestContext passToNext(RequestContext context) {
        if (next != null) {
            return next.handle(context);
        }
        return context; // End of chain
    }
}

public class AuthenticationHandler extends RequestHandler {
    private final TokenService tokenService;

    @Override
    public RequestContext handle(RequestContext context) {
        String token = context.getHeader("Authorization");
        if (token == null || !tokenService.isValid(token)) {
            context.setResponse(Response.unauthorized("Invalid or missing token"));
            return context; // Stop the chain
        }
        context.setAuthenticatedUser(tokenService.getUserFromToken(token));
        return passToNext(context);
    }
}

public class RateLimitHandler extends RequestHandler {
    private final RateLimiter rateLimiter;

    @Override
    public RequestContext handle(RequestContext context) {
        String userId = context.getAuthenticatedUser().getId();
        if (!rateLimiter.allowRequest(userId)) {
            context.setResponse(Response.tooManyRequests("Rate limit exceeded"));
            return context; // Stop the chain
        }
        return passToNext(context);
    }
}

public class FraudDetectionHandler extends RequestHandler {
    private final FraudDetectionService fraudService;

    @Override
    public RequestContext handle(RequestContext context) {
        FraudAssessment assessment = fraudService.assess(context);
        if (assessment.isFraudulent()) {
            context.setResponse(Response.forbidden("Transaction flagged for fraud"));
            return context;
        }
        if (assessment.requiresReview()) {
            context.setFlag("FRAUD_REVIEW_REQUIRED");
        }
        return passToNext(context);
    }
}

// Assembly
RequestHandler chain = new AuthenticationHandler(tokenService);
chain.setNext(new RateLimitHandler(rateLimiter))
     .setNext(new FraudDetectionHandler(fraudService))
     .setNext(new ValidationHandler(validator))
     .setNext(new LoggingHandler(logger));

// Usage
RequestContext context = new RequestContext(httpRequest);
RequestContext result = chain.handle(context);
```

### Framework Usage

Java Servlet filter chain. Spring Security's filter chain. Spring MVC's `HandlerInterceptor` chain. Spring's `@ExceptionHandler` hierarchy. Netty's pipeline is a bidirectional Chain of Responsibility.

### Summary

Chain of Responsibility is the middleware pattern. It decouples request handlers from each other. The chain is configurable — you can add, remove, or reorder handlers without changing individual handlers or the caller.

---

## Iterator

### The Problem

You have a custom data structure — a `PagedResultSet` that lazily fetches pages from a database as you consume them. Callers should be able to use standard Java for-each loops and streams without knowing about your pagination logic.

### Pattern Introduction

Iterator provides a way to access elements of a collection sequentially without exposing its underlying representation. In Java, implementing `Iterable<T>` and `Iterator<T>` makes your data structure work with for-each loops and the Streams API.

### Java Implementation

```java
public class PagedResultSet<T> implements Iterable<T> {
    private final String query;
    private final int pageSize;
    private final DatabaseClient dbClient;

    public PagedResultSet(String query, int pageSize, DatabaseClient dbClient) {
        this.query = query;
        this.pageSize = pageSize;
        this.dbClient = dbClient;
    }

    @Override
    public Iterator<T> iterator() {
        return new PagedIterator();
    }

    private class PagedIterator implements Iterator<T> {
        private int currentPage = 0;
        private List<T> currentPageData = new ArrayList<>();
        private int indexInPage = 0;
        private boolean hasMore = true;

        @Override
        public boolean hasNext() {
            if (indexInPage < currentPageData.size()) return true;
            if (!hasMore) return false;
            fetchNextPage();
            return !currentPageData.isEmpty();
        }

        @Override
        public T next() {
            if (!hasNext()) throw new NoSuchElementException();
            return currentPageData.get(indexInPage++);
        }

        private void fetchNextPage() {
            currentPageData = dbClient.query(query, currentPage++, pageSize);
            indexInPage = 0;
            hasMore = currentPageData.size() == pageSize;
        }
    }
}

// Usage — clean, idiomatic Java
PagedResultSet<Transaction> transactions = new PagedResultSet<>(
    "SELECT * FROM transactions WHERE user_id = ?", 100, dbClient);

for (Transaction txn : transactions) {
    // Process each transaction — pagination is invisible
    process(txn);
}

// Works with streams too
transactions.stream()
    .filter(t -> t.getAmount().compareTo(BigDecimal.valueOf(10000)) > 0)
    .forEach(this::flagForReview);
```

### Summary

Iterator is baked into Java — implement it to make your custom collections work seamlessly with the language's iteration infrastructure.

---

## Mediator

### The Problem

You're building a real-time bidding platform. Bidders, sellers, fraud detectors, and price calculators all need to communicate with each other. If each object references all others directly, you have a spaghetti of dependencies where every change ripples everywhere.

### Pattern Introduction

Mediator reduces chaotic dependencies by introducing a central coordinator. Components communicate through the mediator instead of directly with each other. This turns M×N relationships into M+N.

### Java Implementation

```java
public interface BiddingMediator {
    void placeBid(String bidderId, String itemId, BigDecimal amount);
    void registerParticipant(BiddingParticipant participant);
}

public interface BiddingParticipant {
    void onEvent(BiddingEvent event);
    String getId();
}

public class AuctionMediator implements BiddingMediator {
    private final Map<String, BiddingParticipant> participants = new HashMap<>();
    private final Map<String, Bid> currentHighestBids = new HashMap<>();

    @Override
    public void registerParticipant(BiddingParticipant participant) {
        participants.put(participant.getId(), participant);
    }

    @Override
    public void placeBid(String bidderId, String itemId, BigDecimal amount) {
        Bid current = currentHighestBids.get(itemId);

        if (current != null && amount.compareTo(current.getAmount()) <= 0) {
            notifyParticipant(bidderId, new BidRejectedEvent(itemId, amount, current.getAmount()));
            return;
        }

        // Notify fraud detector
        notifyParticipant("FRAUD_DETECTOR", new BidPlacedEvent(bidderId, itemId, amount));

        // Update highest bid
        currentHighestBids.put(itemId, new Bid(bidderId, amount));

        // Notify all bidders of the new highest bid
        BidAcceptedEvent event = new BidAcceptedEvent(itemId, amount, bidderId);
        participants.values().forEach(p -> p.onEvent(event));
    }

    private void notifyParticipant(String id, BiddingEvent event) {
        BiddingParticipant p = participants.get(id);
        if (p != null) p.onEvent(event);
    }
}
```

### Summary

Mediator is the "control room" pattern. Use it when many objects have complex interactions. The trade-off: the Mediator itself can become a God Object — keep it focused on coordination logic only.

---

## Memento

### The Problem

You're building a text editor (or a form in a web app). Users want to undo their changes. How do you restore an object's previous state without exposing its internals?

### Pattern Introduction

Memento captures and externalizes an object's internal state so it can be restored later, without violating encapsulation. Three participants: the *Originator* (the object whose state is saved), the *Memento* (the snapshot), and the *Caretaker* (holds mementos, doesn't peek inside them).

### Java Implementation

```java
public class DocumentEditor {
    private String content;
    private int cursorPosition;
    private String selectedText;

    // Creates a snapshot — Originator creates Memento
    public DocumentSnapshot save() {
        return new DocumentSnapshot(content, cursorPosition, selectedText);
    }

    // Restores from snapshot
    public void restore(DocumentSnapshot snapshot) {
        this.content = snapshot.content();
        this.cursorPosition = snapshot.cursorPosition();
        this.selectedText = snapshot.selectedText();
    }

    public void type(String text) {
        content = content.substring(0, cursorPosition) + text + content.substring(cursorPosition);
        cursorPosition += text.length();
    }

    // Getters...
}

// Memento — immutable, opaque to caretaker
public record DocumentSnapshot(String content, int cursorPosition, String selectedText) {}

// Caretaker — manages history, doesn't know what's inside Memento
public class UndoManager {
    private final Deque<DocumentSnapshot> history = new ArrayDeque<>();
    private final int maxHistory;

    public UndoManager(int maxHistory) { this.maxHistory = maxHistory; }

    public void save(DocumentEditor editor) {
        if (history.size() >= maxHistory) history.pollLast();
        history.push(editor.save());
    }

    public void undo(DocumentEditor editor) {
        if (!history.isEmpty()) {
            editor.restore(history.pop());
        }
    }
}
```

### Summary

Memento is the undo/redo pattern. Use it when you need point-in-time snapshots of an object's state. Keep the Memento immutable and opaque to the Caretaker.

---

## Visitor

### The Problem

You're building a reporting system that processes an order object graph: `Order` → `OrderItem` → `Product`. You need multiple operations on this structure: tax calculation, discount application, PDF report generation, and analytics event publishing. Adding each operation to the order classes violates SRP and bloats them.

### Pattern Introduction

Visitor lets you add new operations to an existing object structure without modifying the objects. Each operation becomes a `Visitor` class. Objects *accept* visitors and tell the visitor "here I am — do your thing with me."

### Java Implementation

```java
public interface OrderElement {
    void accept(OrderVisitor visitor);
}

public interface OrderVisitor {
    void visitOrder(Order order);
    void visitOrderItem(OrderItem item);
    void visitProduct(Product product);
}

// Order classes just accept visitors — no operation logic here
public class Order implements OrderElement {
    private final List<OrderItem> items;
    // ...
    @Override
    public void accept(OrderVisitor visitor) {
        visitor.visitOrder(this);
        items.forEach(item -> item.accept(visitor));
    }
}

public class OrderItem implements OrderElement {
    private final Product product;
    private final int quantity;
    // ...
    @Override
    public void accept(OrderVisitor visitor) {
        visitor.visitOrderItem(this);
        product.accept(visitor);
    }
}

// Tax calculation as a Visitor
public class TaxCalculationVisitor implements OrderVisitor {
    private BigDecimal totalTax = BigDecimal.ZERO;

    @Override
    public void visitOrder(Order order) {
        // Order-level tax logic (e.g., GST on delivery)
    }

    @Override
    public void visitOrderItem(OrderItem item) {
        BigDecimal itemTax = item.getTotal().multiply(item.getProduct().getTaxRate());
        totalTax = totalTax.add(itemTax);
    }

    @Override
    public void visitProduct(Product product) { /* no-op */ }

    public BigDecimal getTotalTax() { return totalTax; }
}

// Usage
Order order = ...; // Built order
TaxCalculationVisitor taxVisitor = new TaxCalculationVisitor();
order.accept(taxVisitor);
BigDecimal tax = taxVisitor.getTotalTax();
```

### Summary

Visitor is the "operations without modification" pattern. Best for stable object structures that need many varied operations. The cost: adding a new element type requires changing every visitor.

---

## Interpreter

### The Problem

You're building a rule engine for a fraud detection system. Risk analysts write rules like: `transaction.amount > 50000 AND user.country != "IN"`. These rules need to be parsed and evaluated at runtime without redeployment.

### Brief Overview

Interpreter defines a grammar for a language and provides an interpreter to evaluate sentences. It's rarely implemented from scratch in business code — you're more likely to use a library. Spring Expression Language (SpEL), Java Scripting API (`javax.script`), and ANTLR are production-grade alternatives. The pattern shines for small, well-defined grammars.

```java
// Simple rule expression tree
public interface RuleExpression {
    boolean evaluate(TransactionContext context);
}

public class AmountGreaterThan implements RuleExpression {
    private final BigDecimal threshold;
    public AmountGreaterThan(BigDecimal threshold) { this.threshold = threshold; }
    @Override
    public boolean evaluate(TransactionContext ctx) {
        return ctx.getTransaction().getAmount().compareTo(threshold) > 0;
    }
}

public class AndExpression implements RuleExpression {
    private final RuleExpression left, right;
    public AndExpression(RuleExpression left, RuleExpression right) {
        this.left = left; this.right = right;
    }
    @Override
    public boolean evaluate(TransactionContext ctx) {
        return left.evaluate(ctx) && right.evaluate(ctx);
    }
}
```

In real systems, use SpEL (`new SpelExpressionParser().parseExpression("amount > 50000")`) or a proper rule engine like Drools.


---

# Pattern Comparisons

Understanding when to choose one pattern over another is where interviewers separate good candidates from great ones.

## Factory Method vs Abstract Factory

| Dimension | Factory Method | Abstract Factory |
|---|---|---|
| **Creates** | One product type | Family of related products |
| **Structure** | Single factory method | Factory interface with multiple methods |
| **Use when** | Type varies by context | Multiple related objects must be consistent |
| **Example** | `NotificationFactory.create("SMS")` | `PaymentProviderFactory` (gateway + refund + webhook) |
| **Adding new type** | Add new class + factory case | Add new class per product in each family |
| **Risk** | None specific | Adding new product type = change all factories |

**Rule of thumb:** Abstract Factory is Factory Method × N (N product types). If N=1, just use Factory Method.

## Factory Method vs Builder

| Dimension | Factory Method | Builder |
|---|---|---|
| **Problem solved** | Which type of object to create | How to construct a complex object |
| **Object complexity** | Simple, one-shot creation | Complex, many optional parameters |
| **Result** | Varies by context | Configured as needed |
| **Example** | `ConnectionFactory.create("MYSQL")` | `Order.Builder("C001").addItem(...).build()` |
| **Immutability** | Not specifically | Natural fit for immutable objects |

## Builder vs Prototype

Use **Builder** when object construction is logically complex (many parameters, validation, steps). Use **Prototype** when you have an existing instance and want to copy it with modifications. Builder creates from scratch; Prototype copies and tweaks.

## Decorator vs Adapter

| Dimension | Decorator | Adapter |
|---|---|---|
| **Intent** | Add behavior to existing object | Make incompatible interface compatible |
| **Interface** | Same as wrapped object | Different from wrapped object |
| **Wraps** | An object of same type | An object of a different type |
| **Example** | `BufferedInputStream` wrapping `FileInputStream` | `DelhiveryAdapter` wrapping `DelhiverySDK` |

## Decorator vs Facade

Decorator wraps a *single* object and adds behavior while keeping the same interface. Facade wraps *multiple* objects (an entire subsystem) and provides a simplified interface. Decorator is transparent to clients; Facade explicitly simplifies for clients.

## Facade vs Adapter

Facade simplifies a complex interface. Adapter translates between two interfaces. A hotel booking facade orchestrates 6 services — that's simplification. A Delhivery adapter converts Delhivery's API to your `ShippingService` interface — that's translation.

## Strategy vs State

This is one of the most common interview follow-ups after asking about either pattern.

| Dimension | Strategy | State |
|---|---|---|
| **Who changes behavior** | Client (external) | Object itself (internal events) |
| **Awareness** | Client knows strategies exist | Context usually doesn't know all states |
| **State transition** | No automatic transitions | States transition to each other |
| **Example** | Client chooses `SurgePricingStrategy` | Order transitions PLACED → CONFIRMED itself |
| **Typical use** | Algorithm selection | Object lifecycle/FSM |

## State vs Template Method

State: object changes its entire behavior set based on internal state. Template Method: the skeleton of one algorithm is fixed; subclasses fill in specific steps. Use State for runtime behavior switching; use Template Method for compile-time algorithm customization.

## Observer vs Pub/Sub

| Dimension | Observer | Pub/Sub |
|---|---|---|
| **Coupling** | Subject holds observer references | Decoupled via message broker |
| **Execution** | Synchronous (usually) | Asynchronous |
| **Scope** | In-process | Cross-process, distributed |
| **Example** | Spring `ApplicationEventPublisher` | Kafka, RabbitMQ |
| **Failure handling** | Observer failure affects subject | Broker handles retry |

## Command vs Strategy

Both encapsulate behavior as an object. Strategy encapsulates an *algorithm* (how to do something). Command encapsulates a *request* (what to do, including the parameters). Command objects are often queued, logged, or undone. Strategy objects are just swapped algorithms.

## Proxy vs Decorator

Both wrap an object and implement its interface. The key difference is *intent*:
- **Proxy** controls *access* to an object — it decides *whether* to call the real object (lazy init, access control, caching).
- **Decorator** *adds behavior* around an object — it always calls the real object but adds something before/after.

A caching proxy might not call the real object at all (cache hit). A logging decorator always calls the real object and just adds log entries.

## Composite vs Decorator

Both involve recursive/wrapper structures. Composite manages *hierarchies of the same type* (file system, org chart). Decorator wraps a *single* object to enhance it. Composite is about *part-whole* relationships; Decorator is about *responsibility addition*.

## Singleton vs Dependency Injection

Singleton: the class itself controls how many instances exist. It's a global state mechanism.

DI (Spring): the container controls instantiation. Your class is unaware it's a Singleton. You can swap it in tests. Dependencies are explicit in the constructor.

**In modern Java backends, always prefer DI over Singleton.** The only time you'd roll your own Singleton is when you genuinely don't have a DI container (embedded systems, scripts).

---

# How to Identify Design Patterns During an Interview

This is the skill that separates candidates who memorize patterns from those who internalize them. During LLD interviews, you won't be told "use the Strategy pattern." You need to recognize the situation and propose the right structure.

## Signal → Pattern Mapping

**"Object creation is getting complicated"** — think Creational.

If the type of object depends on runtime context (user type, environment, configuration), that's **Factory Method**. If you're creating families of related objects that must be consistent, that's **Abstract Factory**. If you have an object with too many constructor parameters or complex optional configuration, that's **Builder**. If you're repeatedly creating expensive objects from scratch when you could copy an existing one, that's **Prototype**.

---

**"I need the same instance everywhere"** — think **Singleton** (but ask yourself first: *can Spring/DI manage this instead?*)

---

**"I need to make incompatible interfaces work together"** — think **Adapter**. Specifically: you have a new requirement, there's an existing class that almost fits but has a different interface, and you can't (or shouldn't) modify either side.

---

**"Adding features is forcing me to modify existing classes"** — think **Decorator** or **Strategy**.

If you're adding *cross-cutting* behavior (logging, caching, validation) around an existing operation, that's **Decorator**. If you're swapping the *core algorithm* itself, that's **Strategy**.

---

**"My inheritance hierarchy is exploding into M×N subclasses"** — think **Bridge** (two independent dimensions of variation) or **Decorator** (adding optional behaviors).

---

**"There's a complex subsystem and I want a simple entry point"** — think **Facade**. Multiple services, complex orchestration, and clients just need one method to call.

---

**"I have a tree structure and I need to treat nodes uniformly"** — think **Composite**. File system, org chart, UI component tree, bill of materials.

---

**"When X changes, Y, Z, and W should all react"** — think **Observer**. One publisher, many subscribers, dynamic subscription, decoupled notification.

---

**"Different algorithms for the same task, swappable at runtime"** — think **Strategy**. Payment methods, sorting algorithms, pricing models, compression algorithms.

---

**"I need to undo/redo, queue, or log operations"** — think **Command**. The operation itself needs to be an object you can store, pass around, execute later, or reverse.

---

**"My object behaves completely differently based on its current state, and I have 5+ states"** — think **State**. Order lifecycle, vending machine, elevator, ATM transaction flow.

---

**"Same algorithm flow, but specific steps differ"** — think **Template Method**. Common pipeline (validate → process → notify) but each implementation customizes specific steps.

---

**"Multiple handlers could process this request, but I don't know which one at compile time"** — think **Chain of Responsibility**. Middleware pipelines, approval workflows, exception handling hierarchies.

---

**"I need to add new operations to a stable object structure"** — think **Visitor**. AST traversal, report generation over an object graph, export formats for a fixed domain model.

---

**"I need many instances of something, and they share a lot of state"** — think **Flyweight**. Game objects, character pooling, string interning.

---

**"I need to control access to something — lazy loading, caching, or permission check"** — think **Proxy**.

---

## The Interview Flow

When you're given an LLD problem, work through it like this:

1. **Identify the entities.** What are the nouns? (Order, Payment, User, Room, Seat)
2. **Identify the operations.** What do entities do? What changes?
3. **Look for variation points.** What is likely to change? What differs between instances or over time?
4. **Apply patterns to variation points.** Where object creation varies → Creational. Where behavior varies → Strategy/State. Where structure is hierarchical → Composite. Where you need to extend without modifying → Decorator/Visitor.
5. **Name the pattern.** Then the interviewer knows you know what you're doing.

---

# Patterns Used in Common LLD Problems

## Parking Lot

The core entities are `ParkingLot`, `Floor`, `ParkingSpot`, and `Vehicle`. The **Composite** pattern naturally fits the hierarchy: `ParkingLot` contains `Floor`s, `Floor`s contain `ParkingSpot`s. Operations like finding available spots, calculating total capacity, and computing revenue work recursively through the tree.

**Strategy** handles pricing: compact spots, large spots, EVs, and motorcycles have different pricing algorithms. `ParkingFeeStrategy` with implementations per vehicle type.

**Factory Method** creates the right `Ticket` type based on vehicle type.

**Observer** fires events when spots become available or full — useful for display boards and a full/not-full notification system.

```
ParkingLot (Composite root)
├── Strategy: PricingStrategy per vehicle type
├── Observer: SpotAvailabilityListener (display boards)
└── Factory: TicketFactory.create(vehicle)
```

## Vending Machine

This is the canonical **State** pattern example. States: `IdleState`, `MoneyInsertedState`, `DispensingState`, `OutOfStockState`. Each state handles button presses, money insertion, and product selection differently.

**Strategy** could handle payment processing (cash, card, UPI).

**Command** can represent the user's product selection — encapsulated so it can be queued if the machine is briefly unavailable.

## Elevator System

**State** for elevator state: `IdleState`, `MovingUpState`, `MovingDownState`, `DoorOpenState`.

**Strategy** for the scheduling algorithm: how does the elevator decide which floor to go to next? SCAN algorithm, LOOK algorithm, and a simple FIFO are interchangeable strategies.

**Observer**: floor request buttons are observers that register requests with the elevator controller.

**Composite**: multi-elevator systems where the `ElevatorBank` (composite) manages multiple `Elevator` instances.

## Snake & Ladders

**Command** for each move — easily undoable, loggable.

**Observer**: game events (player moved, snake encountered, ladder climbed) notify the UI, the dice roll recorder, and analytics.

**Strategy**: dice rolling can be a strategy — normal dice, loaded dice, custom dice for testing.

**Template Method**: `GameTurn.execute()` is a template: roll dice → move → check snake/ladder → check win condition. Each variant (human vs computer) customizes the "move" step.

## Chess

**Strategy** for move validation: each piece type (`King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn`) implements a `MoveStrategy`.

**Command** for each move — enables undo/redo, replay, and algebraic notation export.

**Memento** for board state snapshots — enables undo and saving/restoring games.

**Observer**: `ChessGame` notifies observers on each move — the clock, the move recorder, and the UI.

**Flyweight**: `PieceType` holds shared state (symbol, movement rules). Each `Piece` on the board holds only position and color (extrinsic state).

## Splitwise

**Strategy** for expense splitting: equal split, percentage split, exact amount split, shares-based split. `SplitStrategy` with implementations.

**Observer**: when a debt is settled or a new expense is added, all affected users are notified.

**Command**: adding expenses and settling debts as Command objects enables an audit trail and undo capability.

**Composite**: groups contain users and can contain other groups. Expense operations work on the composite.

**Factory Method**: `ExpenseFactory.create(type)` creates different expense types (food, travel, accommodation).

## Movie Ticket Booking (BookMyShow)

**Strategy**: seat pricing varies — GOLD, SILVER, PLATINUM seats use different pricing strategies.

**State**: booking lifecycle — `AVAILABLE → LOCKED → BOOKED → CANCELLED`. The `Booking` object transitions through states; `LOCKED` means someone is in the payment flow.

**Observer**: when seats become available (cancellation), users on the waitlist are notified.

**Facade**: `BookingFacade` orchestrates seat locking, payment processing, ticket generation, and email confirmation.

**Factory Method**: `TicketFactory.create(bookingType)` handles standard vs group vs corporate bookings.

## Hotel Management

**State**: room lifecycle — `AVAILABLE → RESERVED → CHECKED_IN → CLEANING → AVAILABLE`.

**Strategy**: pricing strategies — seasonal pricing, last-minute pricing, corporate rates, loyalty pricing.

**Abstract Factory**: `HotelChainFactory` creates families of objects (booking policy + cancellation policy + loyalty program) that differ per hotel brand (Marriott, Hilton, OYO).

**Observer**: housekeeping notified on checkout; maintenance notified when issues are reported; billing triggered on checkout.

**Facade**: `ReceptionDesk` facade orchestrates check-in (room allocation, key card, billing setup, housekeeping briefing).

## Logging Framework (like SLF4J/Logback)

**Strategy**: log appenders (ConsoleAppender, FileAppender, KafkaAppender) are strategies for where logs go.

**Decorator**: log formatters decorate the log message (timestamp decorator, correlation ID decorator, JSON formatter).

**Chain of Responsibility**: log level filtering — each handler checks if the log level is appropriate and passes it along the appender chain.

**Singleton**: the `LogManager` holds the single root logger configuration.

**Template Method**: `AbstractAppender.append()` is the template — it validates, formats, and writes. Subclasses implement the `write()` step.

**Factory Method**: `LoggerFactory.getLogger(MyClass.class)` returns the appropriate logger.

## LRU Cache

**Decorator**: `LRUCache` can wrap any `Cache` implementation and add LRU eviction.

**Proxy**: `CachingProxy` sits in front of the real service and intercepts calls to check/update the cache.

**Strategy**: eviction policy (LRU, LFU, TTL) can be swapped.

The implementation itself (doubly linked list + HashMap) is not a design pattern — it's a data structure. But the design around it uses patterns: the cache is typically a **Proxy** in front of the real data source, with an **Observer** that fires on eviction.

---

# Pattern Combinations

Experienced engineers rarely use patterns in isolation. In real systems, patterns naturally cluster together.

## Builder + Factory

The Factory decides *which* object to build. The Builder handles *how* to build the complex object. `NotificationFactory` creates notification builders. Each builder type (`SMSNotificationBuilder`, `EmailNotificationBuilder`) configures the notification differently before calling `build()`.

## Strategy + Factory

Strategy defines the algorithm interface; Factory decides which strategy to inject. A `PricingStrategyFactory.create(context)` returns the right `PricingStrategy` based on user type, time of day, and location. The `PricingService` holds the strategy and calls it — it doesn't know how it was selected.

## Observer + Singleton

The event bus or event publisher is often a Singleton — one global event bus for the application. Listeners register with this Singleton. Alternatively, in Spring, the `ApplicationEventPublisher` bean (managed as a Singleton) publishes events; `@EventListener` methods are observers.

## Facade + Adapter

The Facade simplifies the interface to multiple services. Some of those services might be third-party integrations wrapped in Adapters. The `HotelBookingFacade` might use a `DelhiveryAdapter` (Adapter) for shipping, a `RazorpayAdapter` for payment, while presenting a single `bookRoom()` method to callers.

## Decorator + Composite

These combine naturally in UI frameworks and request pipelines. A `CompositeFilter` (Composite) holds multiple `FilterDecorator`s. The composite applies all filters as a unit; each decorator wraps the next with added behavior.

## Chain of Responsibility + Command

Each `Command` object (representing a request) is passed down a `Chain of Responsibility`. Each handler in the chain either processes the command or passes it along. API gateways, middleware pipelines, and approval workflows use this combination.

---

# Final Cheat Sheet — Last-Minute Interview Revision

| Pattern | Purpose | When to Use | When NOT to Use | One-Line Intuition | Real-World | Related |
|---|---|---|---|---|---|---|
| **Singleton** | One instance globally | Shared resource (pool, config, logger) | When DI works better | "There can be only one" | DB connection pool, Spring bean | Factory Method, DI |
| **Factory Method** | Subclass decides type | Object type varies at runtime | Simple `new` works | "Create me one, but you pick the type" | `LoggerFactory`, JDBC driver | Abstract Factory, Builder |
| **Abstract Factory** | Family of related objects | Multiple related objects must be consistent | Single product type | "Give me a complete kit of X" | Payment provider SDK, JDBC | Factory Method |
| **Builder** | Step-by-step complex construction | Many optional fields, immutable result | Simple 2-3 field objects | "Configure me piece by piece, then build" | `HttpRequest.newBuilder()`, Lombok `@Builder` | Prototype, Factory |
| **Prototype** | Clone existing instance | Expensive init, template copies | Object is cheap to create | "Just copy this, I'll tweak it" | Spring prototype scope, `Object.clone()` | Builder |
| **Adapter** | Make incompatible interfaces work | Third-party/legacy integration | Both sides can be modified | "I need X but I only have Y" | `Arrays.asList()`, `InputStreamReader` | Facade, Decorator |
| **Bridge** | Separate abstraction from implementation | Avoid M×N class explosion | Single abstraction | "Two dimensions, vary independently" | JDBC, SLF4J | Adapter |
| **Composite** | Part-whole hierarchy | Tree structures, recursive operations | Flat list | "A folder IS-A file system item, so is a file" | File system, UI component tree | Decorator, Iterator |
| **Decorator** | Add responsibility dynamically | Cross-cutting concerns, extensible wrapping | Simple subclass works | "Wrap it and add something" | Java IO streams, Spring AOP | Proxy, Composite |
| **Facade** | Simple interface to complex subsystem | Orchestration, simplify for clients | Subsystem is already simple | "One door to a many-room house" | `JdbcTemplate`, booking service | Adapter, Mediator |
| **Flyweight** | Share common state | Millions of similar objects | Few objects in memory | "Why store the same thing a million times?" | String pool, connection pool | Composite |
| **Proxy** | Control access to an object | Lazy init, caching, access control | Direct access is fine | "I stand in for the real thing" | Spring AOP, Hibernate lazy load | Decorator, Adapter |
| **Observer** | Notify dependents on state change | Event-driven, decoupled reactions | Tight coupling is OK | "When I change, tell everyone who cares" | Kafka, Spring events, UI listeners | Mediator, Chain |
| **Strategy** | Interchangeable algorithms | Multiple algorithms for same task | One algorithm only | "Swap the algorithm without changing context" | Comparator, pricing, payment method | State, Template Method |
| **Command** | Encapsulate request as object | Undo/redo, queuing, audit log | Fire-and-forget calls | "Wrap the request so you can pass it around" | Job queues, `Runnable`, transaction rollback | Chain, Memento |
| **State** | Behavior changes with internal state | Complex lifecycles, state machines | 2-3 simple states | "Different personality in different states" | Order lifecycle, vending machine, elevator | Strategy, Template |
| **Template Method** | Fixed skeleton, variable steps | Common flow, varying implementations | Steps don't vary | "Same recipe, different ingredients" | `AbstractList`, export pipeline, JUnit | Strategy, Builder |
| **Chain of Resp.** | Pass request along handler chain | Multiple potential handlers | Single handler always | "Someone in this chain will handle it" | Servlet filters, Spring Security, middleware | Command, Decorator |
| **Iterator** | Sequential access without exposing structure | Custom collections, multiple traversals | Simple array/list | "Let me walk through this without knowing how it's stored" | Java `Iterator`, paged result sets | Composite, Visitor |
| **Mediator** | Centralize complex interactions | Many-to-many object communication | Simple relationships | "Talk to me, not to each other" | Chat room, event bus, ATC | Observer, Facade |
| **Memento** | Capture and restore state | Undo/redo, checkpoints | State trivial to reconstruct | "Take a snapshot, restore it later" | Text editor undo, game save | Command, Prototype |
| **Visitor** | Add operations without changing objects | Many operations on stable structure | Structure changes often | "Visit each node and do what you do" | AST processing, report generators | Composite, Strategy |
| **Interpreter** | Evaluate grammar/expressions | DSL, rule engines | Complex/changing grammar | "Parse this, evaluate that" | SpEL, SQL parsing, Drools | Composite, Iterator |

---

## Key Pattern Groups for Interview Recall

**"Creation" cluster:** Singleton → Factory → Abstract Factory → Builder → Prototype. Know when to use each by complexity of creation.

**"Extension without modification" cluster:** Decorator, Visitor. Both add behavior. Decorator wraps at runtime; Visitor adds compile-time-defined operations to a stable structure.

**"Decoupled communication" cluster:** Observer, Mediator, Command. All decouple sender from receiver; differ in synchrony, directionality, and whether the operation needs to be stored.

**"Behavioral switching" cluster:** Strategy, State, Template Method. All vary behavior. Strategy varies algorithm (external); State varies behavior set (internal transitions); Template Method varies steps (inheritance).

**"Interface management" cluster:** Adapter, Bridge, Facade, Proxy. All sit between caller and real object. Adapter translates; Bridge decouples two dimensions; Facade simplifies; Proxy controls access.

---

- By Ajay Kathwate
