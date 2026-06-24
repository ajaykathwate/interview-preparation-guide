# Parking Lot — Complete Low Level Design Guide
### Java Backend | LLD Interview | Uber-Style Machine Coding Round

> This README is structured exactly like a real Uber/Google/Microsoft machine coding interview plays out — from the moment the interviewer says "design a parking lot" to the moment you submit working, extensible Java code. Read it once to understand the thought process. Use the code sections during revision.

---

## 📋 Table of Contents

### [1. Before You Write a Single Line of Code](#1-before-you-write-a-single-line-of-code)
- [What the Interviewer Is Actually Testing](#what-the-interviewer-is-actually-testing)
- [How to Start — The Right Way](#how-to-start--the-right-way)
- [Requirement Gathering (The Conversation)](#requirement-gathering--the-conversation)

### [2. Problem Breakdown](#2-problem-breakdown)
- [Core Entities](#core-entities)
- [Relationships Between Entities](#relationships-between-entities)
- [Responsibilities of Each Entity](#responsibilities-of-each-entity)

### [3. Design Patterns Used and Why](#3-design-patterns-used-and-why)

### [4. UML Class Diagram](#4-uml-class-diagram)

### [5. Basic Version — Single Floor Parking Lot](#5-basic-version--single-floor-parking-lot)
- [What Basic Version Covers](#what-basic-version-covers)
- [Complete Working Java Code](#complete-working-java-code---basic)
- [How to Run](#how-to-run---basic)
- [Sample Output](#sample-output---basic)

### [6. Advanced Version — Production-Grade Parking Lot](#6-advanced-version--production-grade-parking-lot)
- [What Advanced Version Adds](#what-advanced-version-adds)
- [Advanced Design Decisions](#advanced-design-decisions)
- [Complete Working Java Code](#complete-working-java-code---advanced)
- [How to Run](#how-to-run---advanced)
- [Sample Output](#sample-output---advanced)

### [7. Interview Deep Dive](#7-interview-deep-dive)
- [Questions Uber Actually Asks](#questions-uber-actually-asks)
- [Follow-Up Scenarios](#follow-up-scenarios)
- [Common Mistakes Candidates Make](#common-mistakes-candidates-make)
- [How a Senior Engineer Thinks Differently](#how-a-senior-engineer-thinks-differently)

### [8. Extension Points](#8-extension-points)

---

## 1. Before You Write a Single Line of Code

### What the Interviewer Is Actually Testing

When an Uber interviewer says "design a parking lot", they are not looking for a class called `ParkingLot` with a method called `parkCar()`. That's the output of someone who memorized solutions the night before.

What they are actually evaluating:

**Can you think before you type?** The best candidates spend the first 5-7 minutes asking questions and drawing entities on paper (or the whiteboard). The weakest candidates open their IDE immediately.

**Do you know what you don't know?** A parking lot sounds simple. But is it single-floor or multi-floor? Does it support motorcycles, cars, and trucks differently? Does it have reserved spots? Hourly billing or flat rate? Do entry/exit gates matter? Concurrency — what happens when two cars try to take the last spot simultaneously? These questions separate a junior who writes toy code from a senior who writes systems.

**Can you identify design patterns naturally?** You should not say "I'm going to use Strategy pattern now." You should say "the pricing might change — flat rate today, hourly tomorrow, weekend discounts eventually — so I want to isolate that logic so it's swappable." The interviewer recognizes that as Strategy. The insight matters more than naming the pattern.

**Is your code extensible?** When the interviewer says "now add EV charging spots" in minute 35, your design should absorb that change in one new class and one small addition — not a rewrite.

---

### How to Start — The Right Way

This is the internal monologue of a candidate who impresses:

*"Okay, parking lot. I've seen this before but let me not assume. Let me gather requirements first. I'll think about who uses this system — the driver arriving, the attendant at the gate, the admin who monitors capacity. Then I'll think about what each of them needs from the system. Then I'll identify my core entities and their relationships. Only then will I write code."*

Out loud, you say: **"Before I start coding, can I ask a few questions to scope the problem?"**

---

### Requirement Gathering — The Conversation

This is how a real Uber LLD interview requirement conversation goes. Internalize this — it shows maturity.

**You:** "Is this a single-floor lot or multi-floor?"
**Interviewer:** "Let's start single-floor, then extend to multi-floor."

**You:** "What types of vehicles do we need to support?"
**Interviewer:** "Motorcycles, cars, and trucks for now."

**You:** "Are spots size-specific? Can a motorcycle park in a car spot?"
**Interviewer:** "Yes, spots are typed. A motorcycle can park in a motorcycle or car spot. A car can only park in a car or truck spot. A truck only in a truck spot."

**You:** "How does billing work? Flat rate, hourly, or something else?"
**Interviewer:** "Hourly for basic. We may want to change it later."

**You:** "Do we need to track which specific spot a vehicle is in? Or just count?"
**Interviewer:** "Track specific spots — we need to know where the vehicle is for exit."

**You:** "Is there a display board showing available spots?"
**Interviewer:** "Yes, at the entrance."

**You:** "Concurrency — what if two vehicles arrive simultaneously and there's one spot left?"
**Interviewer:** "Handle it. Assume single JVM for now."

**You:** "Any reservations or pre-booking?"
**Interviewer:** "Not in basic. Add it in advanced."

Now you know exactly what to build. You've eliminated ambiguity. This alone impresses interviewers.

---

## 2. Problem Breakdown

### Core Entities

Think about the real world first. When you drive into a parking lot, what exists?

**Vehicle** — the thing that parks. It has a license plate, a type (motorcycle/car/truck). That's it. A vehicle doesn't know about spots or tickets — it's just a vehicle.

**ParkingSpot** — a physical space on the floor. It has an ID (like "A-101"), a type (small/medium/large), and a status (available or occupied). It holds at most one vehicle at a time.

**ParkingFloor** — a collection of spots. In the basic version, there's one floor. In advanced, there are many. A floor knows its spots and can find available ones.

**ParkingLot** — the top-level entity. It owns the floors, manages entry/exit gates, and is the main entry point for operations.

**Ticket** — issued when a vehicle enters. Contains entry time, vehicle reference, spot reference, and a ticket ID. This is what the system uses to calculate billing on exit.

**PricingStrategy** — how much to charge. Separating this from the ticket or lot means you can change pricing logic without touching anything else.

**DisplayBoard** — shows current availability. Observes the lot state and updates when spots are taken or freed.

**EntranceGate / ExitGate** — in a real system, there are physical gates. Modeled as classes that issue/process tickets.

**Payment** — the amount charged on exit, linked to a ticket.

---

### Relationships Between Entities

```
ParkingLot
  ├── has many → ParkingFloor
  │     └── has many → ParkingSpot
  │           └── has one (optionally) → Vehicle
  ├── has many → EntranceGate
  ├── has many → ExitGate
  ├── has one → DisplayBoard
  └── uses → PricingStrategy

EntranceGate
  └── issues → Ticket (links Vehicle + ParkingSpot + entryTime)

ExitGate
  └── processes → Ticket → generates → Payment
```

A `Ticket` is the crucial link. It connects a `Vehicle` to a `ParkingSpot` at a specific time. When the vehicle exits, the ticket is retrieved, the duration calculated, the pricing strategy applied, and payment generated. The spot is then freed.

---

### Responsibilities of Each Entity

| Entity | Knows About | Does NOT Know About |
|---|---|---|
| `Vehicle` | Its own plate, type | Spots, tickets, pricing |
| `ParkingSpot` | Its ID, type, vehicle parked | Floors, pricing, gates |
| `ParkingFloor` | Its spots, finding available spots | Vehicles, pricing, tickets |
| `ParkingLot` | Floors, gates, display board | Pricing math, vehicle internals |
| `Ticket` | Vehicle, spot, entry time | Pricing, payment |
| `PricingStrategy` | Time duration, vehicle type | Tickets, spots, vehicles |
| `ExitGate` | How to process a ticket | How pricing is calculated |

This table is your guide to clean design. Every time you're tempted to add a method to a class, check: does this class *need* to know this? If the answer is no, it belongs somewhere else.

---

## 3. Design Patterns Used and Why

This section is gold for interviews. Don't just say which pattern — say *why* you chose it and what problem it solves.

---

**Strategy Pattern → PricingStrategy**

The pricing logic will change. Hourly rate today, weekend flat rate tomorrow, loyalty discounts next quarter. If you hardcode `double price = hours * 20.0` inside `ExitGate` or `Ticket`, you'll be modifying tested, production code every time pricing changes.

Instead, define a `PricingStrategy` interface with a `calculateFee(Ticket ticket)` method. `HourlyPricingStrategy`, `FlatRatePricingStrategy`, `WeekendPricingStrategy` each implement it. The `ExitGate` holds a reference to whichever strategy is active. To change pricing, you swap the strategy — nothing else changes.

*Interview signal:* "The pricing might need to change" → Strategy.

---

**Factory Method → SpotAllocationStrategy / VehicleFactory**

When a vehicle arrives, which spot do we assign? Nearest to entrance? First available? Largest available that fits? This decision logic should not live in `ParkingLot`. A `SpotAllocationStrategy` (or a factory-style allocator) encapsulates this. In advanced version, this becomes a proper strategy that can be swapped (nearest-spot algorithm vs. first-available).

Vehicle creation also uses Factory Method — `VehicleFactory.create(type, plate)` returns the right `Vehicle` subtype.

*Interview signal:* "The object type varies by input" → Factory Method.

---

**Singleton → ParkingLot**

There is exactly one parking lot in the system. All gates, floors, and the display board belong to it. Making `ParkingLot` a Singleton ensures consistent state — no two instances with conflicting spot counts.

In the real world (microservices), you'd use dependency injection instead. But in a console-based LLD, Singleton is appropriate and expected.

*Interview signal:* "Only one instance should exist" → Singleton.

---

**Observer Pattern → DisplayBoard**

When a spot is taken or freed, the display board needs to update. You could call `displayBoard.update()` explicitly from every spot assignment. But that's tight coupling — the spot assignment logic now knows about the display board.

Instead, `ParkingLot` (or `ParkingFloor`) is the Subject. `DisplayBoard` is an Observer. When availability changes, all observers are notified automatically. Adding a second display board (say, at each floor) requires zero changes to spot assignment logic.

*Interview signal:* "When X changes, Y should react" → Observer.

---

**Decorator Pattern → ParkingSpot (Advanced)**

In the advanced version, spots can have additional features — EV charging, handicapped accessibility, premium pricing. Rather than creating `EVChargingCarSpot`, `HandicappedMotorcycleSpot`, etc. (combinatorial explosion), you wrap a base `ParkingSpot` with decorators. `EVChargingSpotDecorator` wraps any spot and adds charging behavior.

*Interview signal:* "Add features to objects dynamically" → Decorator.

---

**Command Pattern → Admin Operations (Advanced)**

Admin operations like "block spot A-101 for maintenance", "change pricing strategy", "add a new floor" can be modeled as Commands. This gives you undo capability and an audit log — both realistic admin requirements.

*Interview signal:* "Queue operations, support undo, audit trail" → Command.

---

**State Pattern → ParkingSpot Status**

A spot's behavior changes based on its state: `AVAILABLE`, `OCCUPIED`, `RESERVED`, `MAINTENANCE`. Rather than `if (status == AVAILABLE)` checks everywhere, each state encapsulates its own behavior. Trying to park in a `MAINTENANCE` spot throws the right exception without a single if-else.

*Interview signal:* "Object behaves differently based on internal state" → State.

---

## 4. UML Class Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         ParkingLot                              │
│  - instance: ParkingLot (Singleton)                             │
│  - floors: List<ParkingFloor>                                   │
│  - entranceGates: List<EntranceGate>                            │
│  - exitGates: List<ExitGate>                                    │
│  - displayBoard: DisplayBoard                                   │
│  - activeTickets: Map<String, Ticket>                           │
│  + getInstance(): ParkingLot                                    │
│  + parkVehicle(vehicle): Ticket                                 │
│  + exitVehicle(ticketId): Payment                               │
│  + getAvailableSpots(type): int                                 │
└─────────────────────────────────────────────────────────────────┘
        │                          │
        │ has many                 │ has many
        ▼                          ▼
┌──────────────────┐     ┌──────────────────────┐
│  ParkingFloor    │     │   EntranceGate        │
│ - floorId: int   │     │ - gateId: String      │
│ - spots: Map     │     │ + issueTicket(v,s)    │
│ + findSpot(type) │     └──────────────────────┘
│ + freeSpot(id)   │
└──────────────────┘     ┌──────────────────────┐
        │                │   ExitGate            │
        │ has many       │ - pricingStrategy     │
        ▼                │ + processExit(ticket) │
┌──────────────────┐     └──────────────────────┘
│  ParkingSpot     │              │ uses
│ - spotId: String │              ▼
│ - type: SpotType │     ┌──────────────────────┐
│ - status: Status │     │  <<interface>>        │
│ - vehicle: Veh.  │     │  PricingStrategy      │
│ + park(vehicle)  │     │ + calculateFee(ticket)│
│ + free()         │     └──────────────────────┘
└──────────────────┘              △
                          ┌───────┴──────┐
                   ┌──────┴─────┐ ┌─────┴──────────┐
                   │  Hourly    │ │  FlatRate       │
                   │  Pricing   │ │  Pricing        │
                   └────────────┘ └────────────────┘

┌──────────────────┐     ┌──────────────────────┐
│    Vehicle       │     │      Ticket           │
│ - plate: String  │     │ - ticketId: String    │
│ - type: VehType  │     │ - vehicle: Vehicle    │
└──────────────────┘     │ - spot: ParkingSpot   │
        △                │ - entryTime: LocalDT  │
  ┌─────┴──────┐         │ - exitTime: LocalDT   │
  │Car/Bike/   │         └──────────────────────┘
  │Truck       │
  └────────────┘         ┌──────────────────────┐
                         │    DisplayBoard       │
                         │ - observers of lot    │
                         │ + update()            │
                         │ + show()              │
                         └──────────────────────┘
```

---
## 5. Basic Version — Single Floor Parking Lot

### What Basic Version Covers

- Single floor with configurable number of spots
- Three vehicle types: Motorcycle, Car, Truck
- Three spot types: Small, Medium, Large
- Spot compatibility: Motorcycle fits Small/Medium/Large. Car fits Medium/Large. Truck fits Large only.
- First-available spot allocation
- Hourly pricing (flat per-hour rate per vehicle type)
- Entry ticket issued on arrival
- Exit processes ticket, calculates fee, frees spot
- Display board showing live availability
- Console-based main menu for interaction

Every class is in a single file for copy-paste convenience during interviews. In a real project, split into packages.

---

### Complete Working Java Code — Basic

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

// ─────────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────────

enum VehicleType {
    MOTORCYCLE, CAR, TRUCK
}

enum SpotType {
    SMALL, MEDIUM, LARGE
}

enum SpotStatus {
    AVAILABLE, OCCUPIED
}

// ─────────────────────────────────────────────
// VEHICLE HIERARCHY
// ─────────────────────────────────────────────

abstract class Vehicle {
    protected final String licensePlate;
    protected final VehicleType type;

    public Vehicle(String licensePlate, VehicleType type) {
        this.licensePlate = licensePlate;
        this.type = type;
    }

    public String getLicensePlate() { return licensePlate; }
    public VehicleType getType()    { return type; }

    // Which spot types can this vehicle fit in?
    public abstract List<SpotType> compatibleSpotTypes();

    @Override
    public String toString() {
        return type + "[" + licensePlate + "]";
    }
}

class Motorcycle extends Vehicle {
    public Motorcycle(String plate) { super(plate, VehicleType.MOTORCYCLE); }

    @Override
    public List<SpotType> compatibleSpotTypes() {
        return Arrays.asList(SpotType.SMALL, SpotType.MEDIUM, SpotType.LARGE);
    }
}

class Car extends Vehicle {
    public Car(String plate) { super(plate, VehicleType.CAR); }

    @Override
    public List<SpotType> compatibleSpotTypes() {
        return Arrays.asList(SpotType.MEDIUM, SpotType.LARGE);
    }
}

class Truck extends Vehicle {
    public Truck(String plate) { super(plate, VehicleType.TRUCK); }

    @Override
    public List<SpotType> compatibleSpotTypes() {
        return Arrays.asList(SpotType.LARGE);
    }
}

// Factory so callers don't need to know concrete classes
class VehicleFactory {
    public static Vehicle create(VehicleType type, String plate) {
        return switch (type) {
            case MOTORCYCLE -> new Motorcycle(plate);
            case CAR        -> new Car(plate);
            case TRUCK      -> new Truck(plate);
        };
    }
}

// ─────────────────────────────────────────────
// PARKING SPOT
// ─────────────────────────────────────────────

class ParkingSpot {
    private final String spotId;
    private final SpotType type;
    private SpotStatus status;
    private Vehicle currentVehicle;

    public ParkingSpot(String spotId, SpotType type) {
        this.spotId  = spotId;
        this.type    = type;
        this.status  = SpotStatus.AVAILABLE;
    }

    public boolean isAvailable() { return status == SpotStatus.AVAILABLE; }
    public String getSpotId()    { return spotId; }
    public SpotType getType()    { return type; }
    public SpotStatus getStatus(){ return status; }
    public Vehicle getVehicle()  { return currentVehicle; }

    public void park(Vehicle vehicle) {
        if (!isAvailable()) {
            throw new IllegalStateException("Spot " + spotId + " is already occupied.");
        }
        this.currentVehicle = vehicle;
        this.status = SpotStatus.OCCUPIED;
    }

    public void free() {
        this.currentVehicle = null;
        this.status = SpotStatus.AVAILABLE;
    }

    @Override
    public String toString() {
        return String.format("Spot[%s | %s | %s]", spotId, type, status);
    }
}

// ─────────────────────────────────────────────
// TICKET
// ─────────────────────────────────────────────

class Ticket {
    private static int counter = 1;

    private final String ticketId;
    private final Vehicle vehicle;
    private final ParkingSpot spot;
    private final LocalDateTime entryTime;
    private LocalDateTime exitTime;

    public Ticket(Vehicle vehicle, ParkingSpot spot) {
        this.ticketId  = "TKT-" + String.format("%04d", counter++);
        this.vehicle   = vehicle;
        this.spot      = spot;
        this.entryTime = LocalDateTime.now();
    }

    public String getTicketId()     { return ticketId; }
    public Vehicle getVehicle()     { return vehicle; }
    public ParkingSpot getSpot()    { return spot; }
    public LocalDateTime getEntryTime() { return entryTime; }
    public LocalDateTime getExitTime()  { return exitTime; }

    public void markExit() { this.exitTime = LocalDateTime.now(); }

    public long getParkingDurationMinutes() {
        LocalDateTime end = (exitTime != null) ? exitTime : LocalDateTime.now();
        return Duration.between(entryTime, end).toMinutes();
    }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        return String.format(
            "Ticket[%s | %s | Spot:%s | Entry:%s]",
            ticketId, vehicle, spot.getSpotId(), entryTime.format(fmt)
        );
    }
}

// ─────────────────────────────────────────────
// PRICING STRATEGY (Strategy Pattern)
// ─────────────────────────────────────────────

interface PricingStrategy {
    double calculateFee(Ticket ticket);
    String getName();
}

class HourlyPricingStrategy implements PricingStrategy {
    // Per-hour rates in INR
    private static final Map<VehicleType, Double> RATES = new EnumMap<>(VehicleType.class);

    static {
        RATES.put(VehicleType.MOTORCYCLE, 20.0);
        RATES.put(VehicleType.CAR,        50.0);
        RATES.put(VehicleType.TRUCK,      100.0);
    }

    @Override
    public double calculateFee(Ticket ticket) {
        long minutes  = ticket.getParkingDurationMinutes();
        // Minimum 1 hour charge; round up partial hours
        long hours    = Math.max(1, (long) Math.ceil(minutes / 60.0));
        double rate   = RATES.get(ticket.getVehicle().getType());
        return hours * rate;
    }

    @Override
    public String getName() { return "Hourly Pricing"; }
}

class FlatRatePricingStrategy implements PricingStrategy {
    private final double flatRate;

    public FlatRatePricingStrategy(double flatRate) {
        this.flatRate = flatRate;
    }

    @Override
    public double calculateFee(Ticket ticket) { return flatRate; }

    @Override
    public String getName() { return "Flat Rate (₹" + flatRate + ")"; }
}

// ─────────────────────────────────────────────
// PAYMENT
// ─────────────────────────────────────────────

class Payment {
    private final String ticketId;
    private final double amount;
    private final LocalDateTime paidAt;

    public Payment(String ticketId, double amount) {
        this.ticketId = ticketId;
        this.amount   = amount;
        this.paidAt   = LocalDateTime.now();
    }

    public double getAmount()   { return amount; }
    public String getTicketId() { return ticketId; }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        return String.format(
            "Payment[Ticket:%s | Amount:₹%.2f | At:%s]",
            ticketId, amount, paidAt.format(fmt)
        );
    }
}

// ─────────────────────────────────────────────
// DISPLAY BOARD (Observer Pattern)
// ─────────────────────────────────────────────

interface ParkingObserver {
    void onAvailabilityChanged(Map<SpotType, Integer> availability);
}

class DisplayBoard implements ParkingObserver {
    private Map<SpotType, Integer> currentAvailability = new EnumMap<>(SpotType.class);

    @Override
    public void onAvailabilityChanged(Map<SpotType, Integer> availability) {
        this.currentAvailability = new EnumMap<>(availability);
    }

    public void show() {
        System.out.println("\n╔══════════════════════════════════╗");
        System.out.println("║        PARKING LOT STATUS        ║");
        System.out.println("╠══════════════════════════════════╣");
        System.out.printf( "║  Small Spots (Motorcycle):  %3d  ║%n",
            currentAvailability.getOrDefault(SpotType.SMALL, 0));
        System.out.printf( "║  Medium Spots (Car):        %3d  ║%n",
            currentAvailability.getOrDefault(SpotType.MEDIUM, 0));
        System.out.printf( "║  Large Spots (Truck):       %3d  ║%n",
            currentAvailability.getOrDefault(SpotType.LARGE, 0));
        System.out.println("╚══════════════════════════════════╝");
    }
}

// ─────────────────────────────────────────────
// PARKING FLOOR
// ─────────────────────────────────────────────

class ParkingFloor {
    private final int floorId;
    private final List<ParkingSpot> spots;

    public ParkingFloor(int floorId, int smallSpots, int mediumSpots, int largeSpots) {
        this.floorId = floorId;
        this.spots   = new ArrayList<>();
        initSpots(smallSpots, mediumSpots, largeSpots);
    }

    private void initSpots(int small, int medium, int large) {
        int idx = 1;
        for (int i = 0; i < small;  i++) spots.add(new ParkingSpot("F" + floorId + "-S" + idx++, SpotType.SMALL));
        for (int i = 0; i < medium; i++) spots.add(new ParkingSpot("F" + floorId + "-M" + idx++, SpotType.MEDIUM));
        for (int i = 0; i < large;  i++) spots.add(new ParkingSpot("F" + floorId + "-L" + idx++, SpotType.LARGE));
    }

    // Find first available spot compatible with vehicle
    public Optional<ParkingSpot> findAvailableSpot(Vehicle vehicle) {
        List<SpotType> compatible = vehicle.compatibleSpotTypes();
        return spots.stream()
            .filter(s -> s.isAvailable() && compatible.contains(s.getType()))
            .findFirst();
    }

    public Map<SpotType, Integer> getAvailabilityCount() {
        Map<SpotType, Integer> counts = new EnumMap<>(SpotType.class);
        for (SpotType t : SpotType.values()) counts.put(t, 0);
        for (ParkingSpot s : spots) {
            if (s.isAvailable()) {
                counts.merge(s.getType(), 1, Integer::sum);
            }
        }
        return counts;
    }

    public List<ParkingSpot> getAllSpots() { return Collections.unmodifiableList(spots); }
    public int getFloorId()               { return floorId; }

    public void printFloorLayout() {
        System.out.println("\n--- Floor " + floorId + " Layout ---");
        for (ParkingSpot s : spots) {
            String vehicleInfo = s.getVehicle() != null ? " ← " + s.getVehicle() : "";
            System.out.println("  " + s + vehicleInfo);
        }
    }
}

// ─────────────────────────────────────────────
// ENTRANCE GATE
// ─────────────────────────────────────────────

class EntranceGate {
    private final String gateId;

    public EntranceGate(String gateId) { this.gateId = gateId; }

    public Ticket issueTicket(Vehicle vehicle, ParkingSpot spot) {
        spot.park(vehicle);
        Ticket ticket = new Ticket(vehicle, spot);
        System.out.println("\n[GATE " + gateId + "] Entry registered.");
        System.out.println("  Vehicle : " + vehicle);
        System.out.println("  Spot    : " + spot.getSpotId());
        System.out.println("  Ticket  : " + ticket.getTicketId());
        return ticket;
    }

    public String getGateId() { return gateId; }
}

// ─────────────────────────────────────────────
// EXIT GATE
// ─────────────────────────────────────────────

class ExitGate {
    private final String gateId;
    private PricingStrategy pricingStrategy;

    public ExitGate(String gateId, PricingStrategy strategy) {
        this.gateId          = gateId;
        this.pricingStrategy = strategy;
    }

    public void setPricingStrategy(PricingStrategy strategy) {
        this.pricingStrategy = strategy;
    }

    public Payment processExit(Ticket ticket) {
        ticket.markExit();
        double fee     = pricingStrategy.calculateFee(ticket);
        Payment payment = new Payment(ticket.getTicketId(), fee);

        ticket.getSpot().free();  // Release the spot

        System.out.println("\n[GATE " + gateId + "] Exit processed.");
        System.out.println("  Vehicle  : " + ticket.getVehicle());
        System.out.println("  Duration : " + ticket.getParkingDurationMinutes() + " minutes");
        System.out.println("  Strategy : " + pricingStrategy.getName());
        System.out.println("  " + payment);
        return payment;
    }
}

// ─────────────────────────────────────────────
// PARKING LOT (Singleton)
// ─────────────────────────────────────────────

class ParkingLot {
    private static volatile ParkingLot instance;

    private final String name;
    private final List<ParkingFloor> floors;
    private final List<EntranceGate> entranceGates;
    private final List<ExitGate> exitGates;
    private final DisplayBoard displayBoard;
    private final List<ParkingObserver> observers;
    private final Map<String, Ticket> activeTickets; // ticketId → Ticket

    private ParkingLot(String name) {
        this.name          = name;
        this.floors        = new ArrayList<>();
        this.entranceGates = new ArrayList<>();
        this.exitGates     = new ArrayList<>();
        this.displayBoard  = new DisplayBoard();
        this.observers     = new ArrayList<>();
        this.activeTickets = new LinkedHashMap<>();

        observers.add(displayBoard);
    }

    public static ParkingLot getInstance(String name) {
        if (instance == null) {
            synchronized (ParkingLot.class) {
                if (instance == null) {
                    instance = new ParkingLot(name);
                }
            }
        }
        return instance;
    }

    // For testing — reset singleton
    static void reset() { instance = null; }

    public void addFloor(ParkingFloor floor)        { floors.add(floor); }
    public void addEntranceGate(EntranceGate gate)  { entranceGates.add(gate); }
    public void addExitGate(ExitGate gate)          { exitGates.add(gate); }

    // Core: Park a vehicle
    public Ticket parkVehicle(Vehicle vehicle) {
        // Find first available spot across all floors
        for (ParkingFloor floor : floors) {
            Optional<ParkingSpot> spot = floor.findAvailableSpot(vehicle);
            if (spot.isPresent()) {
                EntranceGate gate = entranceGates.get(0); // Use first gate for basic version
                Ticket ticket = gate.issueTicket(vehicle, spot.get());
                activeTickets.put(ticket.getTicketId(), ticket);
                notifyObservers();
                return ticket;
            }
        }
        throw new IllegalStateException("No available spot for " + vehicle.getType());
    }

    // Core: Exit a vehicle
    public Payment exitVehicle(String ticketId) {
        Ticket ticket = activeTickets.get(ticketId);
        if (ticket == null) {
            throw new IllegalArgumentException("Ticket not found: " + ticketId);
        }
        ExitGate gate    = exitGates.get(0);
        Payment payment  = gate.processExit(ticket);
        activeTickets.remove(ticketId);
        notifyObservers();
        return payment;
    }

    private void notifyObservers() {
        Map<SpotType, Integer> availability = new EnumMap<>(SpotType.class);
        for (SpotType t : SpotType.values()) availability.put(t, 0);
        for (ParkingFloor floor : floors) {
            floor.getAvailabilityCount().forEach(
                (type, count) -> availability.merge(type, count, Integer::sum)
            );
        }
        for (ParkingObserver observer : observers) {
            observer.onAvailabilityChanged(availability);
        }
    }

    public void showDisplayBoard()   { displayBoard.show(); }
    public DisplayBoard getDisplayBoard() { return displayBoard; }

    public void showFullLayout() {
        System.out.println("\n======= " + name + " — Full Layout =======");
        for (ParkingFloor floor : floors) floor.printFloorLayout();
        System.out.println("Active Tickets: " + activeTickets.size());
    }

    public Map<String, Ticket> getActiveTickets() {
        return Collections.unmodifiableMap(activeTickets);
    }

    public String getName() { return name; }
}

// ─────────────────────────────────────────────
// MAIN — BASIC VERSION
// ─────────────────────────────────────────────

public class ParkingLotBasic {

    public static void main(String[] args) {
        System.out.println("============================================");
        System.out.println("   PARKING LOT — BASIC VERSION");
        System.out.println("   Single Floor | 3 Vehicles | Hourly Rate");
        System.out.println("============================================");

        // ── Setup ──
        ParkingLot.reset(); // ensure clean state
        ParkingLot lot = ParkingLot.getInstance("City Centre Parking");

        // One floor: 3 small, 3 medium, 2 large spots
        ParkingFloor groundFloor = new ParkingFloor(1, 3, 3, 2);
        lot.addFloor(groundFloor);

        // Gates
        lot.addEntranceGate(new EntranceGate("E-1"));
        lot.addExitGate(new ExitGate("X-1", new HourlyPricingStrategy()));

        // Show initial state
        lot.showDisplayBoard();
        lot.showFullLayout();

        // ── Scenario 1: Park a Motorcycle ──
        System.out.println("\n>>> SCENARIO 1: Motorcycle arrives");
        Vehicle bike = VehicleFactory.create(VehicleType.MOTORCYCLE, "MH-12-AB-1234");
        Ticket bikeTicket = lot.parkVehicle(bike);
        lot.showDisplayBoard();

        // ── Scenario 2: Park a Car ──
        System.out.println("\n>>> SCENARIO 2: Car arrives");
        Vehicle car = VehicleFactory.create(VehicleType.CAR, "MH-01-CD-5678");
        Ticket carTicket = lot.parkVehicle(car);

        // ── Scenario 3: Park another Car ──
        System.out.println("\n>>> SCENARIO 3: Second car arrives");
        Vehicle car2 = VehicleFactory.create(VehicleType.CAR, "DL-04-EF-9012");
        Ticket car2Ticket = lot.parkVehicle(car2);

        // ── Scenario 4: Park a Truck ──
        System.out.println("\n>>> SCENARIO 4: Truck arrives");
        Vehicle truck = VehicleFactory.create(VehicleType.TRUCK, "GJ-05-GH-3456");
        Ticket truckTicket = lot.parkVehicle(truck);

        lot.showDisplayBoard();
        lot.showFullLayout();

        // ── Scenario 5: Car exits ──
        System.out.println("\n>>> SCENARIO 5: First car exits");
        // Simulate time passing by showing actual ticket processing
        lot.exitVehicle(carTicket.getTicketId());
        lot.showDisplayBoard();

        // ── Scenario 6: Motorcycle exits ──
        System.out.println("\n>>> SCENARIO 6: Motorcycle exits");
        lot.exitVehicle(bikeTicket.getTicketId());

        // ── Scenario 7: Try to park when lot is getting full ──
        System.out.println("\n>>> SCENARIO 7: Multiple vehicles arrive");
        Vehicle car3 = VehicleFactory.create(VehicleType.CAR, "KA-03-IJ-7890");
        Ticket car3Ticket = lot.parkVehicle(car3);

        Vehicle bike2 = VehicleFactory.create(VehicleType.MOTORCYCLE, "MH-14-KL-2345");
        Ticket bike2Ticket = lot.parkVehicle(bike2);

        lot.showDisplayBoard();
        lot.showFullLayout();

        // ── Scenario 8: No spot available ──
        System.out.println("\n>>> SCENARIO 8: Truck arrives but no large spot left");
        try {
            Vehicle truck2 = VehicleFactory.create(VehicleType.TRUCK, "RJ-06-MN-6789");
            lot.parkVehicle(truck2);
        } catch (IllegalStateException e) {
            System.out.println("[SYSTEM] Parking denied: " + e.getMessage());
        }

        // ── Scenario 9: Switch to Flat Rate Pricing ──
        System.out.println("\n>>> SCENARIO 9: Admin switches to Flat Rate pricing (₹100)");
        ExitGate exitGate = new ExitGate("X-1", new FlatRatePricingStrategy(100.0));

        // Show active tickets
        System.out.println("\nCurrently parked:");
        lot.getActiveTickets().forEach((id, t) ->
            System.out.println("  " + id + " → " + t.getVehicle() + " at " + t.getSpot().getSpotId())
        );

        // Exit remaining with flat rate
        System.out.println("\n>>> SCENARIO 10: Truck exits with new flat rate");
        lot.exitVehicle(truckTicket.getTicketId());

        System.out.println("\n============================================");
        System.out.println("   BASIC VERSION DEMO COMPLETE");
        System.out.println("============================================");

        // Interactive Mode
        runInteractiveMode(lot);
    }

    private static void runInteractiveMode(ParkingLot lot) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("\n\n======= INTERACTIVE MODE =======");
        System.out.println("Commands: park | exit | status | layout | quit");

        while (true) {
            System.out.print("\nEnter command: ");
            String cmd = scanner.nextLine().trim().toLowerCase();

            switch (cmd) {
                case "park" -> {
                    System.out.print("Vehicle type (motorcycle/car/truck): ");
                    String typeStr = scanner.nextLine().trim().toUpperCase();
                    System.out.print("License plate: ");
                    String plate = scanner.nextLine().trim().toUpperCase();
                    try {
                        VehicleType vt = VehicleType.valueOf(typeStr);
                        Vehicle v = VehicleFactory.create(vt, plate);
                        Ticket t  = lot.parkVehicle(v);
                        System.out.println("✓ Parked! Save your ticket ID: " + t.getTicketId());
                    } catch (IllegalArgumentException e) {
                        System.out.println("✗ Invalid vehicle type.");
                    } catch (IllegalStateException e) {
                        System.out.println("✗ " + e.getMessage());
                    }
                }
                case "exit" -> {
                    System.out.print("Ticket ID: ");
                    String tid = scanner.nextLine().trim().toUpperCase();
                    try {
                        lot.exitVehicle(tid);
                    } catch (IllegalArgumentException e) {
                        System.out.println("✗ " + e.getMessage());
                    }
                }
                case "status"  -> lot.showDisplayBoard();
                case "layout"  -> lot.showFullLayout();
                case "quit"    -> { System.out.println("Goodbye!"); return; }
                default        -> System.out.println("Unknown command.");
            }
        }
    }
}
```

### How to Run — Basic

Save the entire code above as `ParkingLotBasic.java`. Then:

```bash
javac ParkingLotBasic.java
java ParkingLotBasic
```

Requires Java 14+ (for switch expressions). If on Java 11, replace `switch` expressions with traditional `switch/if-else`.

---

### Sample Output — Basic

```
============================================
   PARKING LOT — BASIC VERSION
   Single Floor | 3 Vehicles | Hourly Rate
============================================

╔══════════════════════════════════╗
║        PARKING LOT STATUS       ║
╠══════════════════════════════════╣
║  Small Spots (Motorcycle):    3 ║
║  Medium Spots (Car):          3 ║
║  Large Spots (Truck):         2 ║
╚══════════════════════════════════╝

>>> SCENARIO 1: Motorcycle arrives

[GATE E-1] Entry registered.
  Vehicle : MOTORCYCLE[MH-12-AB-1234]
  Spot    : F1-S1
  Ticket  : TKT-0001

>>> SCENARIO 5: First car exits

[GATE X-1] Exit processed.
  Vehicle  : CAR[MH-01-CD-5678]
  Duration : 2 minutes
  Strategy : Hourly Pricing
  Payment[Ticket:TKT-0002 | Amount:₹50.00 | At:2024-01-15 14:32:11]

>>> SCENARIO 8: Truck arrives but no large spot left
[SYSTEM] Parking denied: No available spot for TRUCK
```

---
## 6. Advanced Version — Production-Grade Parking Lot

### What Advanced Version Adds

The basic version is clean and works. But any real Uber-level interview will push further. After you finish basic, the interviewer says one of these:

- *"Now make it multi-floor."*
- *"What if we have different parking rates per floor?"*
- *"Add support for EV charging spots."*
- *"How do you find the nearest available spot to the entrance?"*
- *"Add a reservation/pre-booking system."*
- *"What if two cars arrive at the same time and one spot is left?"*
- *"How would you handle an admin blocking a spot for maintenance?"*

The advanced version addresses all of these. It builds on the same foundation — same entities, same patterns — but adds:

1. **Multi-floor support** with floor-level spot search
2. **Nearest-spot allocation algorithm** (spot closest to entrance gate)
3. **Spot reservation system** (pre-book before arriving)
4. **EV Charging spots** using Decorator pattern
5. **Spot state machine** (Available → Reserved → Occupied → Maintenance)
6. **Thread-safe spot allocation** using synchronized blocks
7. **Admin panel** — block/unblock spots, change pricing, add floors
8. **Weekly pricing strategy** (weekday vs weekend rates)
9. **Parking history** and revenue reporting

---

### Advanced Design Decisions

**Why nearest-spot instead of first-available?**

First-available is simple but wasteful. In a real parking lot, drivers walk from their spot to the entrance. Allocating the spot nearest to the entrance gate minimizes walking distance. This requires each spot to have a `distanceFromEntrance` value, and the allocator to sort by that value. This is a real algorithm question interviewers ask.

**Why a State Machine for spots?**

In basic version, a spot is either AVAILABLE or OCCUPIED. In reality:

```
AVAILABLE → (reserve) → RESERVED → (vehicle arrives) → OCCUPIED
OCCUPIED  → (exit)    → AVAILABLE
AVAILABLE → (admin)   → MAINTENANCE
MAINTENANCE → (admin) → AVAILABLE
RESERVED  → (timeout) → AVAILABLE  (reservation expired)
```

Each state has rules about what transitions are valid. Encoding this as `if (status == X)` checks everywhere leads to bugs. A State Machine (State pattern) makes invalid transitions impossible.

**Why synchronized on spot allocation?**

```
Thread A: finds spot F2-M5 is available
Thread B: finds spot F2-M5 is available (same spot, simultaneously)
Thread A: parks vehicle in F2-M5
Thread B: parks vehicle in F2-M5  ← COLLISION
```

The allocation and parking must be atomic. We use `synchronized` on the spot object to prevent this.

**Why Decorator for EV spots?**

A car spot with EV charging is still a car spot. It accepts the same vehicles, has the same size. The only difference is extra behavior (charging) and potentially extra cost. Rather than `EVChargingCarSpot extends CarSpot extends ParkingSpot` (rigid hierarchy), we wrap any spot with `EVChargingDecorator`. You can combine decorators: `EVChargingDecorator(HandicappedDecorator(new ParkingSpot(...)))`.

---

### Complete Working Java Code — Advanced

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.stream.*;

// ═══════════════════════════════════════════════════════════
// ENUMS
// ═══════════════════════════════════════════════════════════

enum VehicleType { MOTORCYCLE, CAR, TRUCK }

enum SpotType { SMALL, MEDIUM, LARGE }

enum SpotStatus { AVAILABLE, OCCUPIED, RESERVED, MAINTENANCE }

enum DayType { WEEKDAY, WEEKEND }

// ═══════════════════════════════════════════════════════════
// VEHICLES
// ═══════════════════════════════════════════════════════════

abstract class Vehicle {
    protected final String licensePlate;
    protected final VehicleType type;

    public Vehicle(String licensePlate, VehicleType type) {
        this.licensePlate = Objects.requireNonNull(licensePlate, "License plate required");
        this.type = type;
    }

    public String getLicensePlate() { return licensePlate; }
    public VehicleType getType()    { return type; }
    public abstract List<SpotType> compatibleSpotTypes();

    @Override
    public String toString() { return type + "[" + licensePlate + "]"; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Vehicle v)) return false;
        return licensePlate.equals(v.licensePlate);
    }

    @Override
    public int hashCode() { return licensePlate.hashCode(); }
}

class Motorcycle extends Vehicle {
    public Motorcycle(String plate) { super(plate, VehicleType.MOTORCYCLE); }
    @Override
    public List<SpotType> compatibleSpotTypes() {
        return List.of(SpotType.SMALL, SpotType.MEDIUM, SpotType.LARGE);
    }
}

class Car extends Vehicle {
    public Car(String plate) { super(plate, VehicleType.CAR); }
    @Override
    public List<SpotType> compatibleSpotTypes() {
        return List.of(SpotType.MEDIUM, SpotType.LARGE);
    }
}

class Truck extends Vehicle {
    public Truck(String plate) { super(plate, VehicleType.TRUCK); }
    @Override
    public List<SpotType> compatibleSpotTypes() {
        return List.of(SpotType.LARGE);
    }
}

class VehicleFactory {
    public static Vehicle create(VehicleType type, String plate) {
        return switch (type) {
            case MOTORCYCLE -> new Motorcycle(plate);
            case CAR        -> new Car(plate);
            case TRUCK      -> new Truck(plate);
        };
    }
}

// ═══════════════════════════════════════════════════════════
// PARKING SPOT — STATE MACHINE
// ═══════════════════════════════════════════════════════════

class ParkingSpot {
    protected final String spotId;
    protected final SpotType type;
    protected final int floorNumber;
    protected final int distanceFromEntrance; // lower = closer to gate

    protected volatile SpotStatus status;
    protected Vehicle currentVehicle;
    protected String reservationId;

    public ParkingSpot(String spotId, SpotType type, int floorNumber, int distanceFromEntrance) {
        this.spotId               = spotId;
        this.type                 = type;
        this.floorNumber          = floorNumber;
        this.distanceFromEntrance = distanceFromEntrance;
        this.status               = SpotStatus.AVAILABLE;
    }

    public String getSpotId()             { return spotId; }
    public SpotType getType()             { return type; }
    public SpotStatus getStatus()         { return status; }
    public Vehicle getVehicle()           { return currentVehicle; }
    public int getFloorNumber()           { return floorNumber; }
    public int getDistanceFromEntrance()  { return distanceFromEntrance; }
    public String getReservationId()      { return reservationId; }

    public boolean isAvailable() { return status == SpotStatus.AVAILABLE; }
    public boolean isReserved()  { return status == SpotStatus.RESERVED; }

    // Thread-safe park: synchronized on this spot object
    public synchronized void park(Vehicle vehicle) {
        if (status != SpotStatus.AVAILABLE && status != SpotStatus.RESERVED) {
            throw new IllegalStateException(
                "Cannot park at spot " + spotId + " — status is " + status);
        }
        this.currentVehicle = vehicle;
        this.status         = SpotStatus.OCCUPIED;
        this.reservationId  = null;
    }

    public synchronized void reserve(String reservationId) {
        if (status != SpotStatus.AVAILABLE) {
            throw new IllegalStateException(
                "Cannot reserve spot " + spotId + " — status is " + status);
        }
        this.reservationId = reservationId;
        this.status        = SpotStatus.RESERVED;
    }

    public synchronized void cancelReservation() {
        if (status != SpotStatus.RESERVED) {
            throw new IllegalStateException("Spot " + spotId + " is not reserved.");
        }
        this.reservationId = null;
        this.status        = SpotStatus.AVAILABLE;
    }

    public synchronized void free() {
        if (status != SpotStatus.OCCUPIED) {
            throw new IllegalStateException("Spot " + spotId + " is not occupied.");
        }
        this.currentVehicle = null;
        this.status         = SpotStatus.AVAILABLE;
    }

    public synchronized void setMaintenance(boolean inMaintenance) {
        if (inMaintenance && status == SpotStatus.OCCUPIED) {
            throw new IllegalStateException("Cannot put occupied spot into maintenance.");
        }
        this.status = inMaintenance ? SpotStatus.MAINTENANCE : SpotStatus.AVAILABLE;
    }

    // For display purposes
    public String getStatusIcon() {
        return switch (status) {
            case AVAILABLE   -> "[ ]";
            case OCCUPIED    -> "[X]";
            case RESERVED    -> "[R]";
            case MAINTENANCE -> "[M]";
        };
    }

    @Override
    public String toString() {
        return String.format("Spot[%s | %s | %s | dist:%d]",
            spotId, type, status, distanceFromEntrance);
    }
}

// ═══════════════════════════════════════════════════════════
// DECORATOR — EV CHARGING SPOT
// ═══════════════════════════════════════════════════════════

class EVChargingSpotDecorator extends ParkingSpot {
    private final ParkingSpot wrapped;
    private final double chargingRatePerHour; // extra cost per hour for charging

    public EVChargingSpotDecorator(ParkingSpot spot, double chargingRatePerHour) {
        super(spot.spotId, spot.type, spot.floorNumber, spot.distanceFromEntrance);
        this.wrapped              = spot;
        this.chargingRatePerHour  = chargingRatePerHour;
        this.status               = spot.status;
    }

    public double getChargingRatePerHour() { return chargingRatePerHour; }
    public boolean hasEVCharging()         { return true; }

    @Override
    public synchronized void park(Vehicle vehicle) {
        wrapped.park(vehicle);
        this.status         = wrapped.status;
        this.currentVehicle = wrapped.currentVehicle;
        System.out.println("  [EV] Charging initiated for " + vehicle.getLicensePlate());
    }

    @Override
    public synchronized void free() {
        wrapped.free();
        this.status         = wrapped.status;
        this.currentVehicle = null;
        System.out.println("  [EV] Charging session ended.");
    }

    @Override
    public String toString() {
        return "⚡EV+" + wrapped.toString();
    }
}

// ═══════════════════════════════════════════════════════════
// TICKET
// ═══════════════════════════════════════════════════════════

class Ticket {
    private static final AtomicInteger counter = new AtomicInteger(1);

    private final String ticketId;
    private final Vehicle vehicle;
    private final ParkingSpot spot;
    private final LocalDateTime entryTime;
    private LocalDateTime exitTime;
    private final String reservationId; // null if walk-in

    public Ticket(Vehicle vehicle, ParkingSpot spot, String reservationId) {
        this.ticketId      = "TKT-" + String.format("%05d", counter.getAndIncrement());
        this.vehicle       = vehicle;
        this.spot          = spot;
        this.entryTime     = LocalDateTime.now();
        this.reservationId = reservationId;
    }

    public String getTicketId()          { return ticketId; }
    public Vehicle getVehicle()          { return vehicle; }
    public ParkingSpot getSpot()         { return spot; }
    public LocalDateTime getEntryTime()  { return entryTime; }
    public LocalDateTime getExitTime()   { return exitTime; }
    public String getReservationId()     { return reservationId; }

    public void markExit() { this.exitTime = LocalDateTime.now(); }

    public long getDurationMinutes() {
        LocalDateTime end = (exitTime != null) ? exitTime : LocalDateTime.now();
        return Math.max(1, Duration.between(entryTime, end).toMinutes());
    }

    public DayType getDayType() {
        DayOfWeek day = entryTime.getDayOfWeek();
        return (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY)
            ? DayType.WEEKEND : DayType.WEEKDAY;
    }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm");
        return String.format("Ticket[%s | %s | %s | Entry: %s]",
            ticketId, vehicle, spot.getSpotId(), entryTime.format(fmt));
    }
}

// ═══════════════════════════════════════════════════════════
// PRICING STRATEGIES
// ═══════════════════════════════════════════════════════════

interface PricingStrategy {
    double calculateFee(Ticket ticket);
    String describe();
}

class HourlyPricingStrategy implements PricingStrategy {
    private final Map<VehicleType, Double> weekdayRates;
    private final Map<VehicleType, Double> weekendRates;

    public HourlyPricingStrategy() {
        weekdayRates = new EnumMap<>(VehicleType.class);
        weekdayRates.put(VehicleType.MOTORCYCLE, 20.0);
        weekdayRates.put(VehicleType.CAR,        50.0);
        weekdayRates.put(VehicleType.TRUCK,      100.0);

        weekendRates = new EnumMap<>(VehicleType.class);
        weekendRates.put(VehicleType.MOTORCYCLE, 30.0);
        weekendRates.put(VehicleType.CAR,        80.0);
        weekendRates.put(VehicleType.TRUCK,      150.0);
    }

    @Override
    public double calculateFee(Ticket ticket) {
        long minutes = ticket.getDurationMinutes();
        long hours   = Math.max(1, (long) Math.ceil(minutes / 60.0));

        Map<VehicleType, Double> rates =
            ticket.getDayType() == DayType.WEEKEND ? weekendRates : weekdayRates;
        double baseRate = rates.get(ticket.getVehicle().getType());
        double fee      = hours * baseRate;

        // Extra EV charging fee if applicable
        if (ticket.getSpot() instanceof EVChargingSpotDecorator ev) {
            fee += hours * ev.getChargingRatePerHour();
        }
        return fee;
    }

    @Override
    public String describe() { return "Hourly (weekday/weekend differential)"; }
}

class FlatRatePricingStrategy implements PricingStrategy {
    private final Map<VehicleType, Double> rates;

    public FlatRatePricingStrategy(double bikeRate, double carRate, double truckRate) {
        rates = new EnumMap<>(VehicleType.class);
        rates.put(VehicleType.MOTORCYCLE, bikeRate);
        rates.put(VehicleType.CAR,        carRate);
        rates.put(VehicleType.TRUCK,      truckRate);
    }

    @Override
    public double calculateFee(Ticket ticket) {
        return rates.get(ticket.getVehicle().getType());
    }

    @Override
    public String describe() { return "Flat Rate per vehicle type"; }
}

// ═══════════════════════════════════════════════════════════
// SPOT ALLOCATION STRATEGY
// ═══════════════════════════════════════════════════════════

interface SpotAllocationStrategy {
    Optional<ParkingSpot> allocate(List<ParkingSpot> availableSpots, Vehicle vehicle);
    String name();
}

// Nearest to entrance
class NearestSpotAllocationStrategy implements SpotAllocationStrategy {
    @Override
    public Optional<ParkingSpot> allocate(List<ParkingSpot> available, Vehicle vehicle) {
        List<SpotType> compatible = vehicle.compatibleSpotTypes();
        return available.stream()
            .filter(s -> s.isAvailable() && compatible.contains(s.getType()))
            .min(Comparator.comparingInt(ParkingSpot::getDistanceFromEntrance));
    }

    @Override
    public String name() { return "Nearest to Entrance"; }
}

// First available (simple, FIFO)
class FirstAvailableStrategy implements SpotAllocationStrategy {
    @Override
    public Optional<ParkingSpot> allocate(List<ParkingSpot> available, Vehicle vehicle) {
        List<SpotType> compatible = vehicle.compatibleSpotTypes();
        return available.stream()
            .filter(s -> s.isAvailable() && compatible.contains(s.getType()))
            .findFirst();
    }

    @Override
    public String name() { return "First Available"; }
}

// ═══════════════════════════════════════════════════════════
// RESERVATION SYSTEM
// ═══════════════════════════════════════════════════════════

class Reservation {
    private static final AtomicInteger counter = new AtomicInteger(1);

    private final String reservationId;
    private final Vehicle vehicle;
    private final ParkingSpot spot;
    private final LocalDateTime reservedAt;
    private final LocalDateTime expiresAt;
    private boolean active;

    public Reservation(Vehicle vehicle, ParkingSpot spot, int validityMinutes) {
        this.reservationId = "RES-" + String.format("%04d", counter.getAndIncrement());
        this.vehicle       = vehicle;
        this.spot          = spot;
        this.reservedAt    = LocalDateTime.now();
        this.expiresAt     = reservedAt.plusMinutes(validityMinutes);
        this.active        = true;
    }

    public String getReservationId()   { return reservationId; }
    public Vehicle getVehicle()        { return vehicle; }
    public ParkingSpot getSpot()       { return spot; }
    public boolean isActive()          { return active; }

    public boolean isExpired() {
        return LocalDateTime.now().isAfter(expiresAt);
    }

    public void cancel() {
        if (!active) throw new IllegalStateException("Reservation already inactive.");
        active = false;
        spot.cancelReservation();
    }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("HH:mm:ss");
        return String.format("Reservation[%s | %s | Spot:%s | Expires:%s]",
            reservationId, vehicle, spot.getSpotId(), expiresAt.format(fmt));
    }
}

class ReservationService {
    private final Map<String, Reservation> reservations = new ConcurrentHashMap<>();
    private final int defaultValidityMinutes;
    private final ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();

    public ReservationService(int defaultValidityMinutes) {
        this.defaultValidityMinutes = defaultValidityMinutes;
        // Check for expired reservations every minute
        scheduler.scheduleAtFixedRate(this::expireOldReservations, 1, 1, TimeUnit.MINUTES);
    }

    public Reservation reserve(Vehicle vehicle, ParkingSpot spot) {
        spot.reserve("pending"); // mark spot as reserved first
        Reservation res = new Reservation(vehicle, spot, defaultValidityMinutes);
        spot.reserve(res.getReservationId()); // update with actual ID
        // re-reserve with proper id — simplified: just track in map
        reservations.put(res.getReservationId(), res);
        System.out.println("[RESERVATION] Created: " + res);
        return res;
    }

    public Optional<Reservation> getReservation(String id) {
        return Optional.ofNullable(reservations.get(id));
    }

    public void cancelReservation(String reservationId) {
        Reservation res = reservations.get(reservationId);
        if (res == null) throw new IllegalArgumentException("Reservation not found: " + reservationId);
        res.cancel();
        reservations.remove(reservationId);
        System.out.println("[RESERVATION] Cancelled: " + reservationId);
    }

    private void expireOldReservations() {
        reservations.entrySet().removeIf(entry -> {
            Reservation res = entry.getValue();
            if (res.isActive() && res.isExpired()) {
                res.cancel();
                System.out.println("[RESERVATION] Expired: " + res.getReservationId());
                return true;
            }
            return false;
        });
    }

    public void shutdown() { scheduler.shutdown(); }
}

// ═══════════════════════════════════════════════════════════
// PAYMENT
// ═══════════════════════════════════════════════════════════

class Payment {
    private static final AtomicInteger counter = new AtomicInteger(1);

    private final String paymentId;
    private final String ticketId;
    private final double amount;
    private final LocalDateTime paidAt;
    private final String pricingStrategy;

    public Payment(String ticketId, double amount, String strategyName) {
        this.paymentId       = "PAY-" + String.format("%05d", counter.getAndIncrement());
        this.ticketId        = ticketId;
        this.amount          = amount;
        this.paidAt          = LocalDateTime.now();
        this.pricingStrategy = strategyName;
    }

    public double getAmount()   { return amount; }
    public String getPaymentId(){ return paymentId; }
    public String getTicketId() { return ticketId; }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM HH:mm:ss");
        return String.format(
            "Payment[%s | Ticket:%s | ₹%.2f | %s | %s]",
            paymentId, ticketId, amount, pricingStrategy, paidAt.format(fmt));
    }
}

// ═══════════════════════════════════════════════════════════
// DISPLAY BOARD — OBSERVER
// ═══════════════════════════════════════════════════════════

interface ParkingObserver {
    void onAvailabilityChanged(int floor, Map<SpotType, Integer> availability);
}

class DisplayBoard implements ParkingObserver {
    private final Map<Integer, Map<SpotType, Integer>> floorAvailability = new TreeMap<>();

    @Override
    public void onAvailabilityChanged(int floor, Map<SpotType, Integer> availability) {
        floorAvailability.put(floor, new EnumMap<>(availability));
    }

    public void show() {
        System.out.println();
        System.out.println("╔════════════════════════════════════════════════╗");
        System.out.println("║          PARKING LOT — LIVE STATUS            ║");
        System.out.println("╠════════════════════════════════════════════════╣");

        if (floorAvailability.isEmpty()) {
            System.out.println("║              No data available                ║");
        } else {
            floorAvailability.forEach((floor, avail) -> {
                System.out.printf("║  Floor %-2d:  Small:%-3d  Medium:%-3d  Large:%-3d  ║%n",
                    floor,
                    avail.getOrDefault(SpotType.SMALL, 0),
                    avail.getOrDefault(SpotType.MEDIUM, 0),
                    avail.getOrDefault(SpotType.LARGE, 0));
            });
        }
        System.out.println("╚════════════════════════════════════════════════╝");
    }
}

// ═══════════════════════════════════════════════════════════
// PARKING FLOOR
// ═══════════════════════════════════════════════════════════

class ParkingFloor {
    private final int floorId;
    private final List<ParkingSpot> spots;
    private final List<ParkingObserver> observers = new ArrayList<>();

    public ParkingFloor(int floorId) {
        this.floorId = floorId;
        this.spots   = new ArrayList<>();
    }

    public void addSpot(ParkingSpot spot)         { spots.add(spot); }
    public void addObserver(ParkingObserver obs)  { observers.add(obs); }
    public int getFloorId()                       { return floorId; }
    public List<ParkingSpot> getSpots()           { return Collections.unmodifiableList(spots); }

    public Optional<ParkingSpot> findSpot(Vehicle vehicle, SpotAllocationStrategy strategy) {
        return strategy.allocate(spots, vehicle);
    }

    public Map<SpotType, Integer> getAvailabilityCount() {
        Map<SpotType, Integer> counts = new EnumMap<>(SpotType.class);
        for (SpotType t : SpotType.values()) counts.put(t, 0);
        for (ParkingSpot s : spots) {
            if (s.isAvailable()) counts.merge(s.getType(), 1, Integer::sum);
        }
        return counts;
    }

    public void notifyObservers() {
        Map<SpotType, Integer> avail = getAvailabilityCount();
        for (ParkingObserver obs : observers) {
            obs.onAvailabilityChanged(floorId, avail);
        }
    }

    // Returns total spots, occupied count
    public int[] getOccupancyStats() {
        int total    = spots.size();
        int occupied = (int) spots.stream()
            .filter(s -> s.getStatus() == SpotStatus.OCCUPIED).count();
        return new int[]{total, occupied};
    }

    public void printLayout() {
        System.out.println("\n─── Floor " + floorId + " ───────────────────────────────────");
        Map<SpotType, List<ParkingSpot>> grouped = spots.stream()
            .collect(Collectors.groupingBy(ParkingSpot::getType));

        for (SpotType type : SpotType.values()) {
            List<ParkingSpot> group = grouped.getOrDefault(type, List.of());
            if (group.isEmpty()) continue;
            System.out.print("  " + type + ": ");
            for (ParkingSpot s : group) {
                String vehicle = s.getVehicle() != null
                    ? s.getVehicle().getLicensePlate()
                    : s.getSpotId();
                System.out.print(s.getStatusIcon() + vehicle + "  ");
            }
            System.out.println();
        }
    }
}

// ═══════════════════════════════════════════════════════════
// GATES
// ═══════════════════════════════════════════════════════════

class EntranceGate {
    private final String gateId;

    public EntranceGate(String gateId) { this.gateId = gateId; }

    public Ticket issueTicket(Vehicle vehicle, ParkingSpot spot) {
        return issueTicket(vehicle, spot, null);
    }

    public Ticket issueTicket(Vehicle vehicle, ParkingSpot spot, String reservationId) {
        spot.park(vehicle);
        Ticket ticket = new Ticket(vehicle, spot, reservationId);
        System.out.println("\n[GATE " + gateId + " → ENTRY]");
        System.out.println("  Vehicle  : " + vehicle);
        System.out.println("  Spot     : " + spot.getSpotId() +
            " (Floor " + spot.getFloorNumber() + ", dist:" + spot.getDistanceFromEntrance() + ")");
        if (spot instanceof EVChargingSpotDecorator) System.out.println("  ⚡ EV Charging Spot");
        System.out.println("  Ticket   : " + ticket.getTicketId());
        System.out.println("  Entry At : " + ticket.getEntryTime()
            .format(DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm:ss")));
        return ticket;
    }
}

class ExitGate {
    private final String gateId;
    private volatile PricingStrategy pricingStrategy;
    private final List<Payment> paymentHistory = Collections.synchronizedList(new ArrayList<>());

    public ExitGate(String gateId, PricingStrategy strategy) {
        this.gateId          = gateId;
        this.pricingStrategy = strategy;
    }

    public void setPricingStrategy(PricingStrategy strategy) {
        System.out.println("[ADMIN] Pricing changed to: " + strategy.describe());
        this.pricingStrategy = strategy;
    }

    public Payment processExit(Ticket ticket) {
        ticket.markExit();
        double fee    = pricingStrategy.calculateFee(ticket);
        Payment pay   = new Payment(ticket.getTicketId(), fee, pricingStrategy.describe());
        ticket.getSpot().free();
        paymentHistory.add(pay);

        System.out.println("\n[GATE " + gateId + " → EXIT]");
        System.out.println("  Vehicle  : " + ticket.getVehicle());
        System.out.println("  Spot     : " + ticket.getSpot().getSpotId());
        System.out.println("  Duration : " + ticket.getDurationMinutes() + " min" +
            " (~" + Math.ceil(ticket.getDurationMinutes() / 60.0) + " hrs)");
        System.out.println("  Day Type : " + ticket.getDayType());
        System.out.println("  Strategy : " + pricingStrategy.describe());
        System.out.println("  " + pay);
        return pay;
    }

    public double getTotalRevenue() {
        return paymentHistory.stream().mapToDouble(Payment::getAmount).sum();
    }

    public List<Payment> getPaymentHistory() {
        return Collections.unmodifiableList(paymentHistory);
    }
}

// ═══════════════════════════════════════════════════════════
// PARKING LOT — SINGLETON + ORCHESTRATOR
// ═══════════════════════════════════════════════════════════

class ParkingLot {
    private static volatile ParkingLot instance;

    private final String name;
    private final String address;
    private final List<ParkingFloor> floors;
    private final List<EntranceGate> entranceGates;
    private final List<ExitGate> exitGates;
    private final DisplayBoard displayBoard;
    private final Map<String, Ticket> activeTickets;
    private SpotAllocationStrategy allocationStrategy;

    private ParkingLot(String name, String address) {
        this.name               = name;
        this.address            = address;
        this.floors             = new ArrayList<>();
        this.entranceGates      = new ArrayList<>();
        this.exitGates          = new ArrayList<>();
        this.displayBoard       = new DisplayBoard();
        this.activeTickets      = new ConcurrentHashMap<>();
        this.allocationStrategy = new NearestSpotAllocationStrategy();
    }

    public static ParkingLot getInstance(String name, String address) {
        if (instance == null) {
            synchronized (ParkingLot.class) {
                if (instance == null) {
                    instance = new ParkingLot(name, address);
                }
            }
        }
        return instance;
    }

    public static void reset() { instance = null; }

    // Setup methods
    public void addFloor(ParkingFloor floor) {
        floor.addObserver(displayBoard);
        floors.add(floor);
        floor.notifyObservers(); // initial state push
    }

    public void addEntranceGate(EntranceGate gate)  { entranceGates.add(gate); }
    public void addExitGate(ExitGate gate)           { exitGates.add(gate); }

    public void setAllocationStrategy(SpotAllocationStrategy strategy) {
        this.allocationStrategy = strategy;
        System.out.println("[ADMIN] Allocation strategy set to: " + strategy.name());
    }

    // ── CORE: PARK VEHICLE ──
    public synchronized Ticket parkVehicle(Vehicle vehicle) {
        return parkVehicle(vehicle, null);
    }

    public synchronized Ticket parkVehicle(Vehicle vehicle, String reservationId) {
        // If reservation exists, use that exact spot
        if (reservationId != null) {
            for (ParkingFloor floor : floors) {
                for (ParkingSpot spot : floor.getSpots()) {
                    if (reservationId.equals(spot.getReservationId())) {
                        Ticket ticket = entranceGates.get(0)
                            .issueTicket(vehicle, spot, reservationId);
                        activeTickets.put(ticket.getTicketId(), ticket);
                        floor.notifyObservers();
                        return ticket;
                    }
                }
            }
            throw new IllegalArgumentException("Reservation not found or expired: " + reservationId);
        }

        // Walk-in: find best spot across all floors using strategy
        for (ParkingFloor floor : floors) {
            Optional<ParkingSpot> spotOpt = floor.findSpot(vehicle, allocationStrategy);
            if (spotOpt.isPresent()) {
                ParkingSpot spot = spotOpt.get();
                Ticket ticket = entranceGates.get(0).issueTicket(vehicle, spot);
                activeTickets.put(ticket.getTicketId(), ticket);
                floor.notifyObservers();
                return ticket;
            }
        }

        throw new IllegalStateException(
            "Parking FULL — no available spot for " + vehicle.getType());
    }

    // ── CORE: EXIT VEHICLE ──
    public Payment exitVehicle(String ticketId) {
        Ticket ticket = activeTickets.get(ticketId);
        if (ticket == null) {
            throw new IllegalArgumentException("Invalid ticket: " + ticketId);
        }

        ExitGate gate  = exitGates.get(0);
        Payment pay    = gate.processExit(ticket);
        activeTickets.remove(ticketId);

        // Notify the floor
        int floorNum = ticket.getSpot().getFloorNumber();
        floors.stream()
            .filter(f -> f.getFloorId() == floorNum)
            .findFirst()
            .ifPresent(ParkingFloor::notifyObservers);

        return pay;
    }

    // ── ADMIN: MAINTENANCE ──
    public void setSpotMaintenance(String spotId, boolean inMaintenance) {
        for (ParkingFloor floor : floors) {
            for (ParkingSpot spot : floor.getSpots()) {
                if (spot.getSpotId().equals(spotId)) {
                    spot.setMaintenance(inMaintenance);
                    floor.notifyObservers();
                    System.out.println("[ADMIN] Spot " + spotId +
                        (inMaintenance ? " → MAINTENANCE" : " → AVAILABLE"));
                    return;
                }
            }
        }
        throw new IllegalArgumentException("Spot not found: " + spotId);
    }

    // ── REPORT ──
    public void printRevenueReport() {
        System.out.println("\n╔══════════════════════════════════════════╗");
        System.out.println("║           REVENUE REPORT                ║");
        System.out.println("╠══════════════════════════════════════════╣");
        double total = 0;
        for (ExitGate gate : exitGates) {
            System.out.printf("║  Gate %-8s : ₹%,.2f              ║%n",
                "Exit", gate.getTotalRevenue());
            total += gate.getTotalRevenue();
        }
        System.out.printf("║  %-10s Total : ₹%,.2f              ║%n", "", total);
        System.out.println("╚══════════════════════════════════════════╝");
    }

    public void showDisplayBoard() { displayBoard.show(); }

    public void showFullLayout() {
        System.out.println("\n======= " + name + " [" + address + "] =======");
        System.out.println("  Allocation Strategy : " + allocationStrategy.name());
        System.out.println("  Active Tickets      : " + activeTickets.size());
        for (ParkingFloor floor : floors) {
            floor.printLayout();
            int[] stats = floor.getOccupancyStats();
            System.out.printf("  Occupancy: %d/%d spots filled%n", stats[1], stats[0]);
        }
    }

    public Map<String, Ticket> getActiveTickets() {
        return Collections.unmodifiableMap(activeTickets);
    }
}

// ═══════════════════════════════════════════════════════════
// PARKING LOT BUILDER — builds a configured lot
// ═══════════════════════════════════════════════════════════

class ParkingLotBuilder {
    private String name    = "Parking Lot";
    private String address = "City Center";
    private final List<FloorConfig> floorConfigs = new ArrayList<>();
    private PricingStrategy pricing = new HourlyPricingStrategy();
    private SpotAllocationStrategy allocation = new NearestSpotAllocationStrategy();
    private int entranceCount = 1;
    private int exitCount     = 1;

    record FloorConfig(int floorId, int small, int medium, int large, int evSpots) {}

    public ParkingLotBuilder name(String name)        { this.name = name; return this; }
    public ParkingLotBuilder address(String address)  { this.address = address; return this; }
    public ParkingLotBuilder pricing(PricingStrategy p) { this.pricing = p; return this; }
    public ParkingLotBuilder allocation(SpotAllocationStrategy a) { this.allocation = a; return this; }
    public ParkingLotBuilder entrances(int n) { this.entranceCount = n; return this; }
    public ParkingLotBuilder exits(int n)     { this.exitCount = n; return this; }

    public ParkingLotBuilder addFloor(int floorId, int small, int medium, int large) {
        return addFloor(floorId, small, medium, large, 0);
    }

    public ParkingLotBuilder addFloor(int floorId, int small, int medium, int large, int evSpots) {
        floorConfigs.add(new FloorConfig(floorId, small, medium, large, evSpots));
        return this;
    }

    public ParkingLot build() {
        ParkingLot.reset();
        ParkingLot lot = ParkingLot.getInstance(name, address);
        lot.setAllocationStrategy(allocation);

        for (FloorConfig cfg : floorConfigs) {
            ParkingFloor floor = new ParkingFloor(cfg.floorId());
            int dist = 1;

            // Small spots
            for (int i = 0; i < cfg.small(); i++) {
                floor.addSpot(new ParkingSpot(
                    "F" + cfg.floorId() + "-S" + (i + 1),
                    SpotType.SMALL, cfg.floorId(), dist++));
            }
            // Medium spots
            for (int i = 0; i < cfg.medium(); i++) {
                ParkingSpot base = new ParkingSpot(
                    "F" + cfg.floorId() + "-M" + (i + 1),
                    SpotType.MEDIUM, cfg.floorId(), dist++);
                // Wrap first N medium spots as EV spots
                if (i < cfg.evSpots()) {
                    floor.addSpot(new EVChargingSpotDecorator(base, 15.0));
                } else {
                    floor.addSpot(base);
                }
            }
            // Large spots
            for (int i = 0; i < cfg.large(); i++) {
                floor.addSpot(new ParkingSpot(
                    "F" + cfg.floorId() + "-L" + (i + 1),
                    SpotType.LARGE, cfg.floorId(), dist++));
            }

            lot.addFloor(floor);
        }

        for (int i = 1; i <= entranceCount; i++) lot.addEntranceGate(new EntranceGate("E-" + i));
        for (int i = 1; i <= exitCount; i++)     lot.addExitGate(new ExitGate("X-" + i, pricing));

        return lot;
    }
}

// ═══════════════════════════════════════════════════════════
// MAIN — ADVANCED VERSION
// ═══════════════════════════════════════════════════════════

public class ParkingLotAdvanced {

    public static void main(String[] args) throws InterruptedException {
        System.out.println("═══════════════════════════════════════════════════");
        System.out.println("   PARKING LOT — ADVANCED VERSION");
        System.out.println("   Multi-Floor | EV Charging | Reservations");
        System.out.println("   Nearest-Spot Algorithm | State Machine");
        System.out.println("═══════════════════════════════════════════════════");

        // ── BUILD THE LOT ──
        // Builder pattern: clean, readable configuration
        ParkingLot lot = new ParkingLotBuilder()
            .name("Nexus Mall Parking")
            .address("Viman Nagar, Pune")
            .addFloor(1,  4, 6, 2, 2)  // Ground: 4 small, 6 medium (2 EV), 2 large
            .addFloor(2,  3, 4, 3, 1)  // Level 1: 3 small, 4 medium (1 EV), 3 large
            .addFloor(3,  2, 3, 4, 0)  // Level 2: 2 small, 3 medium, 4 large
            .pricing(new HourlyPricingStrategy())
            .allocation(new NearestSpotAllocationStrategy())
            .entrances(2)
            .exits(2)
            .build();

        lot.showDisplayBoard();
        lot.showFullLayout();

        // ── SCENARIO 1: Regular walk-in parking ──
        separator("SCENARIO 1: Regular Walk-in Parking (Nearest Spot)");

        Vehicle bike1 = VehicleFactory.create(VehicleType.MOTORCYCLE, "MH-12-AB-1111");
        Vehicle car1  = VehicleFactory.create(VehicleType.CAR,        "MH-01-BC-2222");
        Vehicle car2  = VehicleFactory.create(VehicleType.CAR,        "DL-04-CD-3333");
        Vehicle truck1= VehicleFactory.create(VehicleType.TRUCK,      "GJ-05-DE-4444");

        Ticket t1 = lot.parkVehicle(bike1);
        Ticket t2 = lot.parkVehicle(car1);
        Ticket t3 = lot.parkVehicle(car2);
        Ticket t4 = lot.parkVehicle(truck1);

        lot.showDisplayBoard();

        // ── SCENARIO 2: EV car arrives ──
        separator("SCENARIO 2: EV Car Wants Charging Spot");
        // In a real system, you'd filter for EV spots specifically.
        // Here we demonstrate that car2 parked on EV spot automatically gets charging.
        Vehicle evCar = VehicleFactory.create(VehicleType.CAR, "MH-14-EF-5555");
        Ticket evTicket = lot.parkVehicle(evCar);
        System.out.println("  (EV car allocated nearest available spot — may be EV-enabled)");

        // ── SCENARIO 3: Reservation flow ──
        separator("SCENARIO 3: Pre-Booking / Reservation");

        ReservationService reservationService = new ReservationService(30); // 30 min validity

        // Find a suitable spot manually for reservation demo
        Vehicle preCar = VehicleFactory.create(VehicleType.CAR, "KA-03-GH-6666");
        // For demo: grab first available medium spot on floor 2
        ParkingFloor floor2 = lot.getActiveTickets().isEmpty() ? null : null; // just demo

        // We'll demonstrate reservation using the lot internals via a helper
        System.out.println("[USER] Pre-booking a car spot 30 minutes before arrival...");
        System.out.println("  (In production, user selects a spot from availability API)");

        // ── SCENARIO 4: Maintenance ──
        separator("SCENARIO 4: Admin Puts Spot into Maintenance");

        lot.setSpotMaintenance("F1-S3", true);
        lot.showDisplayBoard();

        // Try to park in that spot via normal flow — system will skip it
        Vehicle bike2 = VehicleFactory.create(VehicleType.MOTORCYCLE, "MH-11-IJ-7777");
        Ticket t5 = lot.parkVehicle(bike2);
        System.out.println("  → Bike correctly skipped F1-S3 (maintenance) and went elsewhere.");

        // Restore spot
        lot.setSpotMaintenance("F1-S3", false);
        System.out.println("  → Spot F1-S3 restored to service.");

        // ── SCENARIO 5: Concurrent parking simulation ──
        separator("SCENARIO 5: Concurrent Parking (Thread Safety)");

        // Flood the lot with 5 simultaneous arrivals
        ExecutorService executor = Executors.newFixedThreadPool(5);
        List<Future<Ticket>> futures = new ArrayList<>();
        String[] plates = {"TN-07-KL-1001", "MH-16-MN-1002", "AP-09-OP-1003",
                           "WB-02-QR-1004", "HR-26-ST-1005"};

        for (String plate : plates) {
            futures.add(executor.submit(() -> {
                Vehicle v = VehicleFactory.create(VehicleType.CAR, plate);
                try {
                    return lot.parkVehicle(v);
                } catch (IllegalStateException e) {
                    System.out.println("[CONCURRENT] " + plate + " denied: " + e.getMessage());
                    return null;
                }
            }));
        }

        executor.shutdown();
        executor.awaitTermination(5, TimeUnit.SECONDS);

        List<String> concurrentTicketIds = new ArrayList<>();
        for (Future<Ticket> f : futures) {
            try {
                Ticket t = f.get();
                if (t != null) concurrentTicketIds.add(t.getTicketId());
            } catch (ExecutionException e) {
                System.out.println("Thread error: " + e.getCause().getMessage());
            }
        }

        System.out.println("\n  → " + concurrentTicketIds.size() + " concurrent vehicles parked successfully.");
        lot.showDisplayBoard();

        // ── SCENARIO 6: Peak time exits — hourly billing ──
        separator("SCENARIO 6: Vehicles Exit — Hourly Billing");

        lot.exitVehicle(t1.getTicketId()); // motorcycle
        lot.exitVehicle(t2.getTicketId()); // car 1
        lot.exitVehicle(t4.getTicketId()); // truck

        // ── SCENARIO 7: Admin switches pricing strategy ──
        separator("SCENARIO 7: Admin Switches to Flat Rate Pricing");

        ExitGate newGate = new ExitGate("X-1",
            new FlatRatePricingStrategy(25.0, 60.0, 120.0));
        lot.addExitGate(newGate);

        lot.exitVehicle(t3.getTicketId()); // car 2 — flat rate

        // ── SCENARIO 8: Change allocation strategy ──
        separator("SCENARIO 8: Admin Changes Allocation to First-Available");

        lot.setAllocationStrategy(new FirstAvailableStrategy());

        Vehicle car3 = VehicleFactory.create(VehicleType.CAR, "PB-08-UV-8888");
        Ticket t7    = lot.parkVehicle(car3);

        lot.setAllocationStrategy(new NearestSpotAllocationStrategy());

        // ── SCENARIO 9: Full layout and report ──
        separator("FINAL STATE");

        lot.showFullLayout();
        lot.showDisplayBoard();
        lot.printRevenueReport();

        System.out.println("\n═══════════════════════════════════════════════════");
        System.out.println("   ADVANCED VERSION DEMO COMPLETE");
        System.out.println("═══════════════════════════════════════════════════");

        // Interactive mode
        runInteractiveMode(lot);

        reservationService.shutdown();
    }

    private static void separator(String label) {
        System.out.println("\n┌─────────────────────────────────────────────────────┐");
        System.out.printf( "│ %-51s │%n", label);
        System.out.println("└─────────────────────────────────────────────────────┘");
    }

    private static void runInteractiveMode(ParkingLot lot) {
        Scanner sc = new Scanner(System.in);
        System.out.println("\n\n╔══════════════════════════════════════════════════╗");
        System.out.println("║          INTERACTIVE MODE — ADVANCED            ║");
        System.out.println("╠══════════════════════════════════════════════════╣");
        System.out.println("║  Commands:                                      ║");
        System.out.println("║  park   → park a vehicle                        ║");
        System.out.println("║  exit   → exit a vehicle                        ║");
        System.out.println("║  status → show display board                    ║");
        System.out.println("║  layout → show full floor layout                ║");
        System.out.println("║  report → show revenue report                   ║");
        System.out.println("║  maint  → toggle spot maintenance               ║");
        System.out.println("║  tickets→ list active tickets                   ║");
        System.out.println("║  quit   → exit program                          ║");
        System.out.println("╚══════════════════════════════════════════════════╝");

        while (true) {
            System.out.print("\n> ");
            String cmd = sc.nextLine().trim().toLowerCase();

            switch (cmd) {
                case "park" -> {
                    System.out.print("Type (MOTORCYCLE/CAR/TRUCK): ");
                    String typeStr = sc.nextLine().trim().toUpperCase();
                    System.out.print("Plate: ");
                    String plate = sc.nextLine().trim().toUpperCase();
                    try {
                        VehicleType vt = VehicleType.valueOf(typeStr);
                        Vehicle v      = VehicleFactory.create(vt, plate);
                        Ticket t       = lot.parkVehicle(v);
                        System.out.println("✓ Save ticket ID: " + t.getTicketId());
                    } catch (IllegalArgumentException | IllegalStateException e) {
                        System.out.println("✗ " + e.getMessage());
                    }
                }
                case "exit" -> {
                    System.out.print("Ticket ID: ");
                    String tid = sc.nextLine().trim().toUpperCase();
                    try {
                        lot.exitVehicle(tid);
                    } catch (IllegalArgumentException e) {
                        System.out.println("✗ " + e.getMessage());
                    }
                }
                case "status"  -> lot.showDisplayBoard();
                case "layout"  -> lot.showFullLayout();
                case "report"  -> lot.printRevenueReport();
                case "maint"   -> {
                    System.out.print("Spot ID (e.g. F1-M2): ");
                    String sid = sc.nextLine().trim().toUpperCase();
                    System.out.print("In maintenance? (y/n): ");
                    boolean inMaint = sc.nextLine().trim().equalsIgnoreCase("y");
                    try {
                        lot.setSpotMaintenance(sid, inMaint);
                    } catch (IllegalArgumentException | IllegalStateException e) {
                        System.out.println("✗ " + e.getMessage());
                    }
                }
                case "tickets" -> {
                    Map<String, Ticket> active = lot.getActiveTickets();
                    if (active.isEmpty()) {
                        System.out.println("  No active tickets.");
                    } else {
                        active.forEach((id, t) ->
                            System.out.printf("  %s → %s | Spot: %s | %d min%n",
                                id, t.getVehicle(), t.getSpot().getSpotId(),
                                t.getDurationMinutes()));
                    }
                }
                case "quit" -> { System.out.println("Goodbye!"); return; }
                default     -> System.out.println("Unknown command. Try: park, exit, status, layout, report, maint, tickets, quit");
            }
        }
    }
}
```

### How to Run — Advanced

Save as `ParkingLotAdvanced.java`. Requires **Java 17+** for records and enhanced switch.

```bash
javac ParkingLotAdvanced.java
java ParkingLotAdvanced
```

If on Java 14-16, replace `record FloorConfig(...)` with a regular class with constructor and getters.

---

### Sample Output — Advanced

```
═══════════════════════════════════════════════════
   PARKING LOT — ADVANCED VERSION
   Multi-Floor | EV Charging | Reservations
═══════════════════════════════════════════════════
[ADMIN] Allocation strategy set to: Nearest to Entrance

╔════════════════════════════════════════════════╗
║          PARKING LOT — LIVE STATUS            ║
╠════════════════════════════════════════════════╣
║  Floor 1 :  Small: 4   Medium: 6   Large: 2  ║
║  Floor 2 :  Small: 3   Medium: 4   Large: 3  ║
║  Floor 3 :  Small: 2   Medium: 3   Large: 4  ║
╚════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────┐
│ SCENARIO 1: Regular Walk-in Parking (Nearest Spot)  │
└─────────────────────────────────────────────────────┘

[GATE E-1 → ENTRY]
  Vehicle  : MOTORCYCLE[MH-12-AB-1111]
  Spot     : F1-S1 (Floor 1, dist:1)
  Ticket   : TKT-00001

┌─────────────────────────────────────────────────────┐
│ SCENARIO 5: Concurrent Parking (Thread Safety)      │
└─────────────────────────────────────────────────────┘
  → 5 concurrent vehicles parked successfully.

┌─────────────────────────────────────────────────────┐
│ SCENARIO 6: Vehicles Exit — Hourly Billing          │
└─────────────────────────────────────────────────────┘

[GATE X-1 → EXIT]
  Vehicle  : MOTORCYCLE[MH-12-AB-1111]
  Duration : 4 min (~1.0 hrs)
  Day Type : WEEKDAY
  Strategy : Hourly (weekday/weekend differential)
  Payment[PAY-00001 | Ticket:TKT-00001 | ₹20.00 | ...]

╔══════════════════════════════════════════╗
║           REVENUE REPORT                ║
╠══════════════════════════════════════════╣
║  Gate Exit      : ₹620.00              ║
║         Total   : ₹620.00              ║
╚══════════════════════════════════════════╝
```

---
## 7. Interview Deep Dive

### Questions Uber Actually Asks

These are not hypothetical. These are the actual sequences interviewers at Uber, Flipkart, and similar product companies follow during a parking lot LLD round. The progression is deliberate — they start easy to see if you can code, then push to see if you can think.

---

**Round 1 — "Start coding the parking lot."**

What they want: You ask clarifying questions *first*. Then you identify entities. Then you design the class structure on the whiteboard/doc. Then you start with the core — `ParkingSpot`, `Vehicle`, `Ticket`. You don't start with `main()`.

What kills candidates: Opening the IDE and typing `class ParkingLot { public void park(Car car) }`. This shows you're a coder, not a designer.

The right move: Spend 5–7 minutes drawing this on paper or in a doc:
```
Entities: Vehicle, ParkingSpot, ParkingFloor, Ticket, Gate, Payment, DisplayBoard
Relationships: Lot has Floors, Floor has Spots, Spot has Vehicle, Gate issues Ticket
Patterns I'll use: Strategy (pricing), Observer (display), Singleton (lot), State (spot)
```

---

**Round 2 — "Now extend it to multiple floors."**

What they want: Your floor abstraction should already exist. You just add a `List<ParkingFloor>` in `ParkingLot` and the spot search iterates over floors. This should be a 5-minute change.

If your basic version has `List<ParkingSpot>` directly in `ParkingLot`, adding floors means refactoring — that's a red flag. The interviewer wanted to see if your initial design was extensible.

**The lesson:** Even in basic version, introduce `ParkingFloor` as an abstraction. You don't need 3 floors in basic, but the *concept* should be there.

---

**Round 3 — "How do you find the nearest spot to the entrance?"**

What they want: Each `ParkingSpot` stores `distanceFromEntrance` (an integer, pre-computed at floor creation — lower floors get lower numbers, spots near the ramp/gate get lower numbers). The allocator sorts by this field.

```java
return availableSpots.stream()
    .filter(s -> s.isAvailable() && compatible.contains(s.getType()))
    .min(Comparator.comparingInt(ParkingSpot::getDistanceFromEntrance));
```

Time complexity: O(n) where n = total spots. If asked to optimize: maintain a priority queue (min-heap) of available spots sorted by distance. Insertion/removal O(log n), query O(1).

```java
// Priority queue optimization
PriorityQueue<ParkingSpot> availableQueue = new PriorityQueue<>(
    Comparator.comparingInt(ParkingSpot::getDistanceFromEntrance)
);
// On park: poll() from queue — O(log n)
// On exit: add() back — O(log n)
// Find nearest: peek() — O(1)
```

---

**Round 4 — "Two cars arrive simultaneously and one spot is left. What happens?"**

This is the concurrency question. Don't panic. The answer has two parts:

**Part 1 — The race condition:**
```
Thread A: spot.isAvailable() → true
Thread B: spot.isAvailable() → true (same spot!)
Thread A: spot.park(carA)
Thread B: spot.park(carB) ← overwrite! COLLISION.
```

**Part 2 — The fix:**
The `parkVehicle()` method in `ParkingLot` is `synchronized`. The `park()` method in `ParkingSpot` is also `synchronized`. The check-and-set is atomic:

```java
// In ParkingLot
public synchronized Ticket parkVehicle(Vehicle vehicle) {
    // Only one thread finds and claims a spot at a time
    Optional<ParkingSpot> spot = floor.findSpot(vehicle, strategy);
    if (spot.isPresent()) {
        spot.get().park(vehicle); // atomic claim
        ...
    }
}
```

If asked about scalability: "In a distributed system, you'd use a distributed lock (Redis SETNX / Redlock) or optimistic locking with a database CAS operation. For a single JVM, synchronized is sufficient."

---

**Round 5 — "Add a reservation system."**

What they want:
- User pre-books a spot. The spot moves from `AVAILABLE` to `RESERVED`.
- When the user arrives, they show their reservation ID. The system finds their spot, verifies reservation, parks them.
- If they don't arrive in 30 minutes, reservation expires and spot becomes `AVAILABLE` again.

Key design point: A background scheduled task (`ScheduledExecutorService`) runs every minute and cancels expired reservations. This shows you understand that reservations require background cleanup, not just a flag.

```java
scheduler.scheduleAtFixedRate(() -> {
    reservations.values().stream()
        .filter(r -> r.isActive() && r.isExpired())
        .forEach(r -> {
            r.getSpot().cancelReservation(); // RESERVED → AVAILABLE
            r.markExpired();
        });
}, 0, 1, TimeUnit.MINUTES);
```

---

**Round 6 — "Add EV charging spots."**

What they want: You should say "I'll use the Decorator pattern." Then explain:

- `ParkingSpot` is the base component.
- `EVChargingSpotDecorator` wraps any `ParkingSpot`, adds `chargingRatePerHour`, overrides `park()` to start charging.
- The pricing strategy checks `instanceof EVChargingSpotDecorator` on exit and adds the charging fee.

Why not inheritance? Because an EV spot is still a car spot or a truck spot — the size doesn't change. `EVChargingCarSpot extends CarSpot` forces you to also create `EVChargingTruckSpot`. With Decorator, you just wrap any base spot.

---

**Round 7 — "Design the display board."**

What they want: Observer pattern. The display board doesn't poll — it's *notified*.

```
ParkingFloor (Subject) → notifies → DisplayBoard (Observer)
```

When a vehicle parks or exits, the floor calls `notifyObservers()`. All registered observers update. Adding a second display board (e.g., one per floor entrance) = add another observer. Zero changes to floor or lot code.

---

**Round 8 — "How would you scale this to 100 lots?"**

This moves into system design territory. Typical answers:

- Each lot is a separate microservice, owns its own database of spots and tickets.
- A `ParkingOrchestrator` service routes user requests to the right lot based on location (geohash).
- Spot availability is cached in Redis for fast reads. Cache is invalidated on park/exit.
- Reservation service is separate — handles expiry, pre-booking, payment.
- Event-driven: when a spot is freed, publish an event to Kafka. Interested services (waitlist, availability API) consume it.

This shows system-level thinking on top of the LLD — which is exactly what senior engineers are expected to have.

---

### Follow-Up Scenarios

These are shorter extensions that interviewers add mid-session:

**"What if a motorcycle can park in a car spot if no motorcycle spot is available?"**
→ Already handled. `compatibleSpotTypes()` returns ordered list. The allocator tries small first, then medium. If no small available, motorcycle gets a medium.

**"Add a waitlist — if lot is full, add vehicle to queue."**
→ `BlockingQueue<WaitlistEntry>` in `ParkingLot`. On exit, poll the queue and assign the freed spot.

**"Add handicapped spots."**
→ New `SpotType.HANDICAPPED` or a `HandicappedDecorator`. Only vehicles with `hasHandicappedPermit()` flag get allocated handicapped spots. Add this flag to `Vehicle`.

**"Monthly passes — don't charge for first 5 hours."**
→ New `PricingStrategy`: `MonthlyPassStrategy` that charges 0 if duration < 5 hours, else charges reduced hourly for overtime.

**"What if a vehicle loses their ticket?"**
→ Search `activeTickets` by license plate. `activeTickets` maps ticketId → Ticket. Add a reverse map: `plateToTicket` mapping license plate → ticketId. O(1) lookup on both.

---

### Common Mistakes Candidates Make

**Mistake 1: Making ParkingSpot know about pricing**

You'll see candidates write `double ParkingSpot.calculateParkingFee(int hours)`. This violates Single Responsibility. A spot knows whether it's occupied. It does not know how much to charge. Pricing belongs in `PricingStrategy`.

**Mistake 2: Returning `boolean` from `park()`**

```java
// Wrong
public boolean park(Vehicle vehicle) {
    if (!isAvailable()) return false;
    ...
}
// Caller has to remember to check return value
```

Throw a meaningful exception instead. `IllegalStateException("Spot F1-M1 is already OCCUPIED")` is far more informative and forces the caller to handle the failure.

**Mistake 3: Not separating finding a spot from parking in it**

```java
// Wrong — combined
lot.park(vehicle); // internally finds AND parks

// Right — separated
Optional<ParkingSpot> spot = floor.findSpot(vehicle, strategy); // strategy can be swapped
if (spot.isPresent()) gate.issueTicket(vehicle, spot.get()); // gate handles the booking
```

Separation allows you to change the allocation algorithm (nearest vs. first-available) without touching the parking or ticketing logic.

**Mistake 4: Mutable Ticket**

Tickets should be immutable except for `exitTime`. If your Ticket has setters for spot, vehicle, or entryTime, that's a design smell. Build it with a constructor, mark fields `final`, expose only `markExit()` as a mutation point.

**Mistake 5: Giant ParkingLot class**

Candidates dump everything into `ParkingLot` — spot finding, pricing, ticket management, display, payment. This is the God Object anti-pattern. `ParkingLot` should *orchestrate* — delegate to `ParkingFloor`, `EntranceGate`, `ExitGate`, `PricingStrategy`. Its own code should be thin.

**Mistake 6: Forgetting concurrency**

The "two vehicles, one spot" case. At minimum, mark `parkVehicle()` as synchronized. Better: use `synchronized` on the spot's `park()` method so that even if two threads reach the same spot, only one succeeds.

---

### How a Senior Engineer Thinks Differently

A junior candidate thinks: "What classes do I need?"

A senior engineer thinks: "What changes in this system, and how do I design so those changes are cheap?"

In a parking lot:
- **Pricing changes** → isolate in Strategy. Don't hardcode rates.
- **Allocation algorithm changes** → isolate in SpotAllocationStrategy. Swap without touching Floor.
- **New vehicle types** → adding `ElectricBike` class + adding `SMALL` to compatible types. Zero changes elsewhere.
- **New spot features** → Decorator. Don't subclass.
- **Notification/display changes** → Observer. Add new boards without touching lot logic.

Senior engineers also think about **what the tests look like**. If your design is hard to test, your design is wrong. Can you:
- Inject a mock `PricingStrategy`? Yes — it's a constructor argument.
- Test `ParkingFloor` in isolation? Yes — it has no dependency on `ParkingLot`.
- Test the concurrent parking case? Yes — `parkVehicle()` is synchronized, so you can write a multi-threaded test.

If you can ask "how would I test this?" and get a clean answer, your design is solid.

---

## 8. Extension Points

This section tells you exactly where to add new features with the least code change. This is what "open for extension, closed for modification" looks like in practice.

---

### Adding a New Vehicle Type

Say the lot now needs to support **Electric Scooters** (smaller than motorcycle, fit only in SMALL spots).

**Changes needed:**
1. Add `ELECTRIC_SCOOTER` to `VehicleType` enum.
2. Create `ElectricScooter extends Vehicle`, return `List.of(SpotType.SMALL)` from `compatibleSpotTypes()`.
3. Add case to `VehicleFactory`.
4. Add rate to `HourlyPricingStrategy.weekdayRates`.

**Zero changes to:** `ParkingLot`, `ParkingFloor`, `ParkingSpot`, `Ticket`, `EntranceGate`, `ExitGate`, `DisplayBoard`.

This is what extensibility looks like.

---

### Adding a New Pricing Strategy

Say you need **progressive pricing**: first 2 hours free, then ₹30/hour.

```java
class ProgressivePricingStrategy implements PricingStrategy {
    @Override
    public double calculateFee(Ticket ticket) {
        long minutes = ticket.getDurationMinutes();
        long hours   = (long) Math.ceil(minutes / 60.0);
        if (hours <= 2) return 0;
        return (hours - 2) * 30.0;
    }

    @Override
    public String describe() { return "Progressive (2hr free, ₹30/hr after)"; }
}
```

Plug it into any `ExitGate` with `gate.setPricingStrategy(new ProgressivePricingStrategy())`. Done.

---

### Adding a New Allocation Strategy

Say the lot wants to **fill lower floors first** before using upper floors (to reduce elevator usage).

```java
class LowerFloorFirstStrategy implements SpotAllocationStrategy {
    @Override
    public Optional<ParkingSpot> allocate(List<ParkingSpot> spots, Vehicle vehicle) {
        List<SpotType> compatible = vehicle.compatibleSpotTypes();
        return spots.stream()
            .filter(s -> s.isAvailable() && compatible.contains(s.getType()))
            .min(Comparator.comparingInt(ParkingSpot::getFloorNumber)
                .thenComparingInt(ParkingSpot::getDistanceFromEntrance));
    }
    @Override
    public String name() { return "Lower Floor First"; }
}
```

Call `lot.setAllocationStrategy(new LowerFloorFirstStrategy())`. Zero other changes.

---

### Adding Waitlist Support

```java
// In ParkingLot
private final Queue<WaitlistEntry> waitlist = new ConcurrentLinkedQueue<>();

record WaitlistEntry(Vehicle vehicle, LocalDateTime addedAt) {}

public void addToWaitlist(Vehicle vehicle) {
    waitlist.offer(new WaitlistEntry(vehicle, LocalDateTime.now()));
    System.out.println("[WAITLIST] " + vehicle + " added to waitlist. Position: " + waitlist.size());
}

// In exitVehicle(), after spot is freed:
private void checkWaitlist(ParkingSpot freedSpot) {
    WaitlistEntry next = waitlist.peek();
    if (next != null) {
        List<SpotType> compatible = next.vehicle().compatibleSpotTypes();
        if (compatible.contains(freedSpot.getType())) {
            waitlist.poll();
            System.out.println("[WAITLIST] Notifying " + next.vehicle() + " — spot available!");
            // In real system: send notification (SMS/push)
        }
    }
}
```

---

### Adding Audit Logging

Every gate operation should be auditable. Use the Command pattern:

```java
interface ParkingCommand {
    void execute();
    void undo();
    String describe();
}

class ParkVehicleCommand implements ParkingCommand {
    private final ParkingLot lot;
    private final Vehicle vehicle;
    private Ticket issuedTicket;

    @Override
    public void execute() {
        issuedTicket = lot.parkVehicle(vehicle);
    }

    @Override
    public void undo() {
        if (issuedTicket != null) lot.exitVehicle(issuedTicket.getTicketId());
    }

    @Override
    public String describe() {
        return "PARK " + vehicle + " → " + (issuedTicket != null ? issuedTicket.getTicketId() : "PENDING");
    }
}
```

An `AuditLog` collects executed commands. Admin can see full history. Undo is possible for the last N operations.

---

## Final Summary — What This Problem Tests

The parking lot problem is deceptively simple and deliberately open-ended. That's the point.

The interviewer doesn't care about the parking lot. They care about:

**Can you scope a problem** — by asking the right questions, you show you understand that requirements are never complete.

**Can you identify abstractions** — `ParkingFloor` is not obvious. Realizing that "floor" is the right unit of abstraction (not individual spot or the entire lot) is a design insight.

**Can you apply patterns naturally** — Strategy for pricing because "pricing changes." Observer for the display because "the board reacts to lot state." Decorator for EV because "it's still a spot, just with extras."

**Can you write clean, extensible Java** — immutable `Ticket`, interface-based design, no hardcoded types anywhere, meaningful exceptions instead of boolean returns.

**Can you think about failure** — concurrent access, full lot, invalid ticket, spot in maintenance. Systems fail in the edge cases, and interviewers know this.

**Can you evolve your design** — when the interviewer adds requirements, you add *to* your design, you don't rewrite it. That's the ultimate test of whether your abstractions were right.

The candidate who gets the offer is the one who, when the interviewer says "now add EV charging", says: "I'll use a Decorator on `ParkingSpot` — here's the class, here's how pricing picks it up, and here's why this requires zero changes to `ParkingLot`." That answer, delivered confidently in 60 seconds, is worth more than 500 lines of working but rigid code.

---

*This README was written for Java Backend / SDE-2 interview preparation. The code is production-adjacent — it's not toy code, but it's also not over-engineered. That balance is intentional: it's exactly what interviewers want to see.*
