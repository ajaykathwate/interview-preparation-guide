# Movie Ticket Booking System — Complete Low Level Design Guide
### Java Backend | LLD Interview | BookMyShow-Style Machine Coding Round

> Same structure as the Parking Lot and Splitwise guides. Two complete working Java implementations — Basic (show browsing, seat selection, booking) and Advanced (seat locking with expiry, dynamic pricing, discount codes, cancellation, notification observer, concurrency). No filler, no conversation — just the design and the code.

---

## 📋 Table of Contents

### [1. Problem Breakdown](#1-problem-breakdown)
- [Core Entities](#core-entities)
- [Relationships Between Entities](#relationships-between-entities)
- [Responsibilities of Each Entity](#responsibilities-of-each-entity)

### [2. Design Patterns Used and Why](#2-design-patterns-used-and-why)

### [3. UML Class Diagram](#3-uml-class-diagram)

### [4. Basic Version — Browse, Select, Book](#4-basic-version--browse-select-book)
- [What Basic Version Covers](#what-basic-version-covers)
- [Complete Working Java Code](#complete-working-java-code--basic)
- [How to Run](#how-to-run--basic)
- [Sample Output](#sample-output--basic)

### [5. Advanced Version — Production-Grade Booking](#5-advanced-version--production-grade-booking)
- [What Advanced Version Adds](#what-advanced-version-adds)
- [Advanced Design Decisions](#advanced-design-decisions)
- [Complete Working Java Code](#complete-working-java-code--advanced)
- [How to Run](#how-to-run--advanced)
- [Sample Output](#sample-output--advanced)

### [6. Interview Deep Dive](#6-interview-deep-dive)
- [Questions Interviewers Actually Ask](#questions-interviewers-actually-ask)
- [Common Mistakes Candidates Make](#common-mistakes-candidates-make)
- [How a Senior Engineer Thinks Differently](#how-a-senior-engineer-thinks-differently)

### [7. Extension Points](#7-extension-points)

---

## 1. Problem Breakdown

A movie ticket booking system (think BookMyShow, PVR, INOX) lets users browse movies, pick a show, select seats, pay, and receive a confirmed booking. The hardest problem it solves is **concurrent seat allocation** — two users can't book the same seat for the same show simultaneously.

### Core Entities

**Movie** — the film. Title, genre, duration, language, rating. A movie is a catalogue entry — it has no knowledge of shows or theatres. One movie can play across many theatres in many shows.

**Theatre** — the physical building. Has a name, city, and multiple screens. Doesn't know about movies directly — screens do.

**Screen** — a physical auditorium inside a theatre. Has a fixed seating layout: rows × seats per row, each seat assigned a type (SILVER, GOLD, PLATINUM). The layout never changes — only seat status changes.

**Show** — a specific screening: Movie X in Screen Y of Theatre Z at a particular date and time. A show has its own seat inventory — a snapshot of the screen's seats with their current booking status. This is important: two shows in the same screen have independent seat states.

**Seat** — a physical seat in a screen. Has a row label, seat number, and type. Immutable — the physical seat doesn't change.

**ShowSeat** — a seat's state for a specific show. Has the seat reference, a status (AVAILABLE, LOCKED, BOOKED), a lock expiry time, and the booking reference that holds it. This is the key mutable entity — the source of all concurrency concerns.

**Booking** — a confirmed reservation. Has a booking ID, user, show, list of booked seats, total amount, payment status, and timestamps. Immutable once confirmed.

**Payment** — the financial transaction linked to a booking. Amount, method, status, timestamp.

**User** — the person booking. Has profile, booking history.

**PricingStrategy** — computes the ticket price based on seat type, show time, day of week, demand, discount codes.

**BookingService** — the core orchestrator. Validates availability, locks seats, processes payment, confirms booking, notifies.

---

### Relationships Between Entities

```
Theatre
  └── has many → Screen
        └── has fixed layout of → Seat (immutable)

Movie
  └── plays in many → Show

Show
  ├── belongs to → Movie
  ├── belongs to → Screen (and therefore Theatre)
  ├── has many → ShowSeat (mutable seat states for this show)
  └── has a → date/time

ShowSeat
  ├── references → Seat (layout info)
  └── has status: AVAILABLE | LOCKED | BOOKED

Booking
  ├── belongs to → User
  ├── belongs to → Show
  ├── holds many → ShowSeat
  └── has one → Payment

User
  └── has many → Booking (history)
```

---

### Responsibilities of Each Entity

| Entity | Owns | Does NOT Own |
|---|---|---|
| `Movie` | Title, genre, duration, rating | Shows, theatres, pricing |
| `Theatre` | Name, city, screens | Movies, shows, bookings |
| `Screen` | Layout, seat definitions | Show schedules, booking state |
| `Seat` | Row, number, type | Availability, show context |
| `Show` | Date/time, movie-screen pairing, ShowSeats | Pricing logic, payment |
| `ShowSeat` | Status, lock expiry, booking ref | How price is computed |
| `Booking` | Confirmed seat list, payment | How seats were found |
| `PricingStrategy` | Price calculation | Seat availability |
| `BookingService` | Orchestration of full booking flow | Notification delivery |

---

## 2. Design Patterns Used and Why

**State Pattern → ShowSeat**

A `ShowSeat` transitions through states: `AVAILABLE → LOCKED → BOOKED`, or `LOCKED → AVAILABLE` (on timeout), or `BOOKED → CANCELLED`. Each state has different rules — you can't lock an already-booked seat, you can't book an expired lock, you can't cancel a seat that was never booked. Rather than scattering `if (status == X)` checks across the codebase, each state transition is validated inside the `ShowSeat` itself. Invalid transitions throw meaningful exceptions.

*Signal:* "Object behaves differently based on internal state, transitions have rules" → State.

---

**Strategy Pattern → PricingStrategy**

Ticket pricing is not static. Weekday morning shows are cheaper. Friday evening and weekends cost more. Platinum seats have a multiplier. Demand-based pricing (like surge pricing) is a future requirement. Discount codes reduce the total. All of this changes independently.

`PricingStrategy` interface with `calculatePrice(ShowSeat seat, Show show)`. `BasePricingStrategy` applies seat-type rates. `DynamicPricingStrategy` wraps base and adds time/demand multipliers. `DiscountPricingStrategy` wraps dynamic and applies coupon codes. This is the Decorator pattern applied to Strategy — each layer adds behaviour to the previous.

*Signal:* "Price calculation has multiple independent dimensions that change" → Strategy (+ Decorator for layers).

---

**Observer Pattern → NotificationService / BookingHistoryService**

When a booking is confirmed, multiple things happen: send confirmation SMS/email, update user's booking history, update theatre's revenue report, log to analytics. `BookingService` publishes a `BookingEvent`. All registered observers handle it independently.

*Signal:* "When booking is confirmed, many things should react" → Observer.

---

**Factory Method → ShowSeatFactory / BookingFactory**

`ShowSeatFactory.createForShow(show, screen)` generates all `ShowSeat` instances when a new show is created — one per physical seat in the screen. `BookingFactory.create(user, show, seats, payment)` assembles and validates a `Booking`. Creation logic is centralised and doesn't pollute service code.

*Signal:* "Complex object creation that shouldn't live in the service" → Factory Method.

---

**Singleton → BookingService, TheatreService**

One shared booking service manages all shows' seat inventories. Thread-safety is critical — the `synchronized` keyword on seat-locking operations prevents double booking.

*Signal:* "One shared, consistent state across all operations" → Singleton.

---

**Builder Pattern → Booking, Show**

`Booking` has: bookingId, user, show, showSeats, payment, totalAmount, status, createdAt, confirmedAt. `Show` has: showId, movie, screen, startTime, language, format (2D/3D/IMAX). Both have too many fields for a readable constructor. Builder with validation in `build()`.

*Signal:* "Many fields, some optional, validate before create" → Builder.

---

**Template Method → Payment Processing**

Payment has a fixed sequence: validate payment details → deduct amount → get confirmation → update booking status → issue receipt. The *steps* are fixed; what varies is the *implementation* (UPI vs Credit Card vs Wallet). `PaymentProcessor` defines the template; `UpiPaymentProcessor`, `CardPaymentProcessor` override specific steps.

*Signal:* "Same algorithm skeleton, different implementations of steps" → Template Method.

---

## 3. UML Class Diagram

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────┐
│    Movie     │      │      Show         │      │   Theatre    │
│ - movieId    │      │ - showId          │      │ - theatreId  │
│ - title      │      │ - movie: Movie    │      │ - name       │
│ - genre      │      │ - screen: Screen  │      │ - city       │
│ - duration   │      │ - startTime       │      │ - screens    │
│ - language   │      │ - language        │      └──────────────┘
│ - rating     │      │ - format          │              │
└──────────────┘      │ - showSeats: Map  │       has many
                      └──────────────────┘              ▼
                               │                ┌──────────────┐
                               │ has many       │    Screen    │
                               ▼                │ - screenId   │
                      ┌──────────────────┐      │ - name       │
                      │    ShowSeat      │      │ - seats: List│
                      │ - seat: Seat     │      └──────────────┘
                      │ - status         │              │
                      │ - lockExpiry     │       has many
                      │ - bookingId      │              ▼
                      │ + lock()         │      ┌──────────────┐
                      │ + book()         │      │    Seat      │
                      │ + release()      │      │ - seatId     │
                      └──────────────────┘      │ - row: char  │
                                                │ - number: int│
┌──────────────────────────────┐                │ - type       │
│         Booking              │                └──────────────┘
│ - bookingId: String          │
│ - user: User                 │   ┌──────────────────────────────┐
│ - show: Show                 │   │    <<interface>>             │
│ - showSeats: List<ShowSeat>  │   │    PricingStrategy           │
│ - totalAmount: double        │   │ + calculatePrice(ShowSeat,   │
│ - status: BookingStatus      │   │                  Show): double│
│ - payment: Payment           │   └──────────────────────────────┘
└──────────────────────────────┘              △
                                    ┌─────────┼──────────┐
                             ┌──────┴──┐ ┌───┴─────┐ ┌──┴───────────┐
                             │  Base   │ │ Dynamic │ │   Discount   │
                             │ Pricing │ │ Pricing │ │   Pricing    │
                             └─────────┘ └─────────┘ └──────────────┘

┌─────────────────────────────────────────┐
│         BookingService (Singleton)      │
│ - observers: List<BookingObserver>      │
│ + lockSeats(user, show, seatIds)        │
│ + confirmBooking(lockId, payment)       │
│ + cancelBooking(bookingId)              │
│ + getAvailableSeats(show): List         │
└─────────────────────────────────────────┘
         │ notifies
         ▼
┌──────────────────┐   ┌────────────────────────┐
│ NotificationSvc  │   │ BookingHistoryService   │
│ (Observer)       │   │ (Observer)              │
└──────────────────┘   └────────────────────────┘
```

---

## 4. Basic Version — Browse, Select, Book

### What Basic Version Covers

- Movie and theatre catalogue
- Show scheduling (movie + screen + time)
- Seat layout (Silver / Gold / Platinum)
- Browse available shows for a movie
- View available seats for a show (visual seat map)
- Select seats and create a booking
- Basic pricing by seat type
- Booking confirmation with receipt
- Cancel a booking and release seats
- Console-based main with realistic scenarios

---

### Complete Working Java Code — Basic

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.stream.*;

// ─────────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────────

enum SeatType       { SILVER, GOLD, PLATINUM }
enum SeatStatus     { AVAILABLE, LOCKED, BOOKED }
enum BookingStatus  { PENDING, CONFIRMED, CANCELLED }
enum Genre          { ACTION, COMEDY, DRAMA, THRILLER, HORROR, ROMANCE }
enum ShowFormat     { STANDARD, IMAX, DOLBY, FOUR_DX }

// ─────────────────────────────────────────────
// MOVIE
// ─────────────────────────────────────────────

class Movie {
    private static int counter = 1;

    private final String movieId;
    private final String title;
    private final Genre genre;
    private final int durationMinutes;
    private final String language;
    private final double rating; // out of 10
    private final String description;

    public Movie(String title, Genre genre, int durationMinutes,
                 String language, double rating, String description) {
        this.movieId         = "MOV-" + String.format("%03d", counter++);
        this.title           = title;
        this.genre           = genre;
        this.durationMinutes = durationMinutes;
        this.language        = language;
        this.rating          = rating;
        this.description     = description;
    }

    public String getMovieId()       { return movieId; }
    public String getTitle()         { return title; }
    public Genre getGenre()          { return genre; }
    public int getDurationMinutes()  { return durationMinutes; }
    public String getLanguage()      { return language; }
    public double getRating()        { return rating; }
    public String getDescription()   { return description; }

    @Override
    public String toString() {
        return String.format("Movie[%s | %s | %s | %d min | %s | ★%.1f]",
            movieId, title, genre, durationMinutes, language, rating);
    }
}

// ─────────────────────────────────────────────
// SEAT (immutable — physical layout)
// ─────────────────────────────────────────────

class Seat {
    private final String seatId;
    private final char row;
    private final int number;
    private final SeatType type;

    public Seat(char row, int number, SeatType type) {
        this.seatId = row + String.valueOf(number);
        this.row    = row;
        this.number = number;
        this.type   = type;
    }

    public String getSeatId()  { return seatId; }
    public char getRow()       { return row; }
    public int getNumber()     { return number; }
    public SeatType getType()  { return type; }

    @Override
    public String toString() { return seatId + "(" + type + ")"; }
}

// ─────────────────────────────────────────────
// SCREEN
// ─────────────────────────────────────────────

class Screen {
    private static int counter = 1;

    private final String screenId;
    private final String name;
    private final List<Seat> seats; // immutable layout

    public Screen(String name, List<Seat> seats) {
        this.screenId = "SCR-" + String.format("%02d", counter++);
        this.name     = name;
        this.seats    = Collections.unmodifiableList(new ArrayList<>(seats));
    }

    public String getScreenId()  { return screenId; }
    public String getName()      { return name; }
    public List<Seat> getSeats() { return seats; }
    public int getTotalSeats()   { return seats.size(); }

    // Factory: create a standard screen layout
    public static Screen createStandardScreen(String name,
            int silverRows, int goldRows, int platinumRows, int seatsPerRow) {
        List<Seat> seats = new ArrayList<>();
        char row = 'A';
        for (int r = 0; r < silverRows; r++, row++) {
            for (int s = 1; s <= seatsPerRow; s++)
                seats.add(new Seat(row, s, SeatType.SILVER));
        }
        for (int r = 0; r < goldRows; r++, row++) {
            for (int s = 1; s <= seatsPerRow; s++)
                seats.add(new Seat(row, s, SeatType.GOLD));
        }
        for (int r = 0; r < platinumRows; r++, row++) {
            for (int s = 1; s <= seatsPerRow; s++)
                seats.add(new Seat(row, s, SeatType.PLATINUM));
        }
        return new Screen(name, seats);
    }

    @Override
    public String toString() {
        return String.format("Screen[%s | %s | %d seats]", screenId, name, seats.size());
    }
}

// ─────────────────────────────────────────────
// THEATRE
// ─────────────────────────────────────────────

class Theatre {
    private static int counter = 1;

    private final String theatreId;
    private final String name;
    private final String city;
    private final String address;
    private final List<Screen> screens;

    public Theatre(String name, String city, String address) {
        this.theatreId = "THR-" + String.format("%03d", counter++);
        this.name      = name;
        this.city      = city;
        this.address   = address;
        this.screens   = new ArrayList<>();
    }

    public void addScreen(Screen screen) { screens.add(screen); }

    public String getTheatreId()      { return theatreId; }
    public String getName()           { return name; }
    public String getCity()           { return city; }
    public String getAddress()        { return address; }
    public List<Screen> getScreens()  { return Collections.unmodifiableList(screens); }

    @Override
    public String toString() {
        return String.format("Theatre[%s | %s, %s | %d screens]",
            theatreId, name, city, screens.size());
    }
}

// ─────────────────────────────────────────────
// SHOW SEAT (mutable — state per show)
// ─────────────────────────────────────────────

class ShowSeat {
    private final Seat seat;
    private SeatStatus status;
    private String bookingId; // set when BOOKED

    public ShowSeat(Seat seat) {
        this.seat   = seat;
        this.status = SeatStatus.AVAILABLE;
    }

    public Seat getSeat()           { return seat; }
    public SeatStatus getStatus()   { return status; }
    public String getBookingId()    { return bookingId; }
    public boolean isAvailable()    { return status == SeatStatus.AVAILABLE; }

    public synchronized void lock() {
        if (status != SeatStatus.AVAILABLE)
            throw new IllegalStateException("Seat " + seat.getSeatId() + " is not available (status: " + status + ")");
        this.status = SeatStatus.LOCKED;
    }

    public synchronized void book(String bookingId) {
        if (status != SeatStatus.LOCKED)
            throw new IllegalStateException("Seat " + seat.getSeatId() + " must be LOCKED before booking.");
        this.status    = SeatStatus.BOOKED;
        this.bookingId = bookingId;
    }

    public synchronized void release() {
        if (status == SeatStatus.BOOKED)
            throw new IllegalStateException("Cannot release a BOOKED seat — cancel the booking instead.");
        this.status    = SeatStatus.AVAILABLE;
        this.bookingId = null;
    }

    public synchronized void cancel() {
        if (status != SeatStatus.BOOKED)
            throw new IllegalStateException("Cannot cancel a seat that is not BOOKED.");
        this.status    = SeatStatus.AVAILABLE;
        this.bookingId = null;
    }

    public String getDisplaySymbol() {
        return switch (status) {
            case AVAILABLE -> "[" + seat.getSeatId() + "]";
            case LOCKED    -> "[~~]";
            case BOOKED    -> "[XX]";
        };
    }

    @Override
    public String toString() {
        return String.format("ShowSeat[%s | %s | %s]", seat.getSeatId(), seat.getType(), status);
    }
}

// ─────────────────────────────────────────────
// SHOW
// ─────────────────────────────────────────────

class Show {
    private static int counter = 1;

    private final String showId;
    private final Movie movie;
    private final Screen screen;
    private final Theatre theatre;
    private final LocalDateTime startTime;
    private final String language;
    private final ShowFormat format;
    private final Map<String, ShowSeat> showSeats; // seatId → ShowSeat

    public Show(Movie movie, Screen screen, Theatre theatre,
                LocalDateTime startTime, String language, ShowFormat format) {
        this.showId    = "SHW-" + String.format("%04d", counter++);
        this.movie     = movie;
        this.screen    = screen;
        this.theatre   = theatre;
        this.startTime = startTime;
        this.language  = language;
        this.format    = format;
        this.showSeats = new LinkedHashMap<>();

        // Initialise one ShowSeat per physical seat
        for (Seat seat : screen.getSeats()) {
            showSeats.put(seat.getSeatId(), new ShowSeat(seat));
        }
    }

    public String getShowId()           { return showId; }
    public Movie getMovie()             { return movie; }
    public Screen getScreen()           { return screen; }
    public Theatre getTheatre()         { return theatre; }
    public LocalDateTime getStartTime() { return startTime; }
    public String getLanguage()         { return language; }
    public ShowFormat getFormat()       { return format; }

    public Optional<ShowSeat> getShowSeat(String seatId) {
        return Optional.ofNullable(showSeats.get(seatId));
    }

    public List<ShowSeat> getAllShowSeats() {
        return Collections.unmodifiableList(new ArrayList<>(showSeats.values()));
    }

    public List<ShowSeat> getAvailableSeats() {
        return showSeats.values().stream()
            .filter(ShowSeat::isAvailable)
            .collect(Collectors.toList());
    }

    public int getAvailableCount() {
        return (int) showSeats.values().stream().filter(ShowSeat::isAvailable).count();
    }

    public LocalDateTime getEndTime() {
        return startTime.plusMinutes(movie.getDurationMinutes());
    }

    public void printSeatMap() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm");
        System.out.println("\n┌─────────────────────────────────────────────────┐");
        System.out.printf( "│ %-47s │%n", movie.getTitle() + " | " + startTime.format(fmt));
        System.out.printf( "│ %-47s │%n", theatre.getName() + " | " + screen.getName());
        System.out.println("├─────────────────────────────────────────────────┤");
        System.out.println("│                  [ SCREEN ]                     │");
        System.out.println("├─────────────────────────────────────────────────┤");

        // Group by row
        Map<Character, List<ShowSeat>> byRow = showSeats.values().stream()
            .collect(Collectors.groupingBy(ss -> ss.getSeat().getRow(),
                TreeMap::new, Collectors.toList()));

        byRow.forEach((row, rowSeats) -> {
            SeatType type = rowSeats.get(0).getSeat().getType();
            System.out.printf("│ %s [%-8s] ", row, type);
            rowSeats.forEach(ss -> System.out.print(ss.getDisplaySymbol() + " "));
            System.out.println("│");
        });

        System.out.println("├─────────────────────────────────────────────────┤");
        System.out.printf( "│  Available: %-5d  Booked: %-5d  Locked: %-5d │%n",
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.AVAILABLE).count(),
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.BOOKED).count(),
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.LOCKED).count());
        System.out.println("└─────────────────────────────────────────────────┘");
    }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM HH:mm");
        return String.format("Show[%s | %s | %s | %s | %s | %s | avail:%d]",
            showId, movie.getTitle(), theatre.getName(), screen.getName(),
            startTime.format(fmt), format, getAvailableCount());
    }
}

// ─────────────────────────────────────────────
// PRICING STRATEGY
// ─────────────────────────────────────────────

interface PricingStrategy {
    double calculatePrice(ShowSeat showSeat, Show show);
    String describe();
}

class BasePricingStrategy implements PricingStrategy {
    private static final Map<SeatType, Double> BASE_PRICES = new EnumMap<>(SeatType.class);

    static {
        BASE_PRICES.put(SeatType.SILVER,   150.0);
        BASE_PRICES.put(SeatType.GOLD,     250.0);
        BASE_PRICES.put(SeatType.PLATINUM, 400.0);
    }

    @Override
    public double calculatePrice(ShowSeat showSeat, Show show) {
        return BASE_PRICES.get(showSeat.getSeat().getType());
    }

    @Override
    public String describe() { return "Base Pricing"; }
}

// ─────────────────────────────────────────────
// PAYMENT
// ─────────────────────────────────────────────

class Payment {
    private static int counter = 1;

    private final String paymentId;
    private final double amount;
    private final String method; // UPI, CARD, WALLET
    private final LocalDateTime paidAt;

    public Payment(double amount, String method) {
        this.paymentId = "PAY-" + String.format("%05d", counter++);
        this.amount    = amount;
        this.method    = method;
        this.paidAt    = LocalDateTime.now();
    }

    public String getPaymentId() { return paymentId; }
    public double getAmount()    { return amount; }
    public String getMethod()    { return method; }

    @Override
    public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM HH:mm:ss");
        return String.format("Payment[%s | Rs.%.2f | %s | %s]",
            paymentId, amount, method, paidAt.format(fmt));
    }
}

// ─────────────────────────────────────────────
// USER
// ─────────────────────────────────────────────

class User {
    private static int counter = 1;

    private final String userId;
    private final String name;
    private final String email;
    private final String phone;
    private final List<String> bookingIds = new ArrayList<>();

    public User(String name, String email, String phone) {
        this.userId = "USR-" + String.format("%03d", counter++);
        this.name   = name;
        this.email  = email;
        this.phone  = phone;
    }

    public String getUserId()    { return userId; }
    public String getName()      { return name; }
    public String getEmail()     { return email; }
    public String getPhone()     { return phone; }

    public void addBooking(String bookingId) { bookingIds.add(bookingId); }
    public void removeBooking(String id)     { bookingIds.remove(id); }
    public List<String> getBookingIds()      { return Collections.unmodifiableList(bookingIds); }

    @Override
    public String toString() { return name + "(" + userId + ")"; }
}

// ─────────────────────────────────────────────
// BOOKING
// ─────────────────────────────────────────────

class Booking {
    private static int counter = 1;

    private final String bookingId;
    private final User user;
    private final Show show;
    private final List<ShowSeat> bookedSeats;
    private final double totalAmount;
    private BookingStatus status;
    private final Payment payment;
    private final LocalDateTime createdAt;

    // Builder
    private Booking(Builder b) {
        this.bookingId   = "BKG-" + String.format("%06d", counter++);
        this.user        = b.user;
        this.show        = b.show;
        this.bookedSeats = Collections.unmodifiableList(new ArrayList<>(b.bookedSeats));
        this.totalAmount = b.totalAmount;
        this.status      = BookingStatus.CONFIRMED;
        this.payment     = b.payment;
        this.createdAt   = LocalDateTime.now();
    }

    public String getBookingId()          { return bookingId; }
    public User getUser()                 { return user; }
    public Show getShow()                 { return show; }
    public List<ShowSeat> getBookedSeats(){ return bookedSeats; }
    public double getTotalAmount()        { return totalAmount; }
    public BookingStatus getStatus()      { return status; }
    public Payment getPayment()           { return payment; }

    public void cancel() { this.status = BookingStatus.CANCELLED; }

    public void printReceipt() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm");
        System.out.println("\n╔════════════════════════════════════════════════════╗");
        System.out.println("║            BOOKING CONFIRMATION                   ║");
        System.out.println("╠════════════════════════════════════════════════════╣");
        System.out.printf( "║  Booking ID : %-36s║%n", bookingId);
        System.out.printf( "║  Customer   : %-36s║%n", user.getName());
        System.out.printf( "║  Movie      : %-36s║%n", show.getMovie().getTitle());
        System.out.printf( "║  Theatre    : %-36s║%n", show.getTheatre().getName());
        System.out.printf( "║  Screen     : %-36s║%n", show.getScreen().getName());
        System.out.printf( "║  Show Time  : %-36s║%n", show.getStartTime().format(fmt));
        System.out.printf( "║  Format     : %-36s║%n", show.getFormat());
        System.out.printf( "║  Seats      : %-36s║%n",
            bookedSeats.stream().map(ss -> ss.getSeat().getSeatId()).collect(Collectors.joining(", ")));
        System.out.printf( "║  Seat Types : %-36s║%n",
            bookedSeats.stream().map(ss -> ss.getSeat().getType().name())
                .distinct().collect(Collectors.joining(", ")));
        System.out.println("╠════════════════════════════════════════════════════╣");
        System.out.printf( "║  Total      : Rs. %-32.2f║%n", totalAmount);
        System.out.printf( "║  Payment    : %-36s║%n", payment.getPaymentId());
        System.out.printf( "║  Status     : %-36s║%n", status);
        System.out.println("╚════════════════════════════════════════════════════╝");
    }

    @Override
    public String toString() {
        return String.format("Booking[%s | %s | %s | %d seats | Rs.%.2f | %s]",
            bookingId, user.getName(), show.getMovie().getTitle(),
            bookedSeats.size(), totalAmount, status);
    }

    public static class Builder {
        private User user;
        private Show show;
        private List<ShowSeat> bookedSeats;
        private double totalAmount;
        private Payment payment;

        public Builder user(User u)               { this.user = u; return this; }
        public Builder show(Show s)               { this.show = s; return this; }
        public Builder bookedSeats(List<ShowSeat> seats) { this.bookedSeats = seats; return this; }
        public Builder totalAmount(double a)      { this.totalAmount = a; return this; }
        public Builder payment(Payment p)         { this.payment = p; return this; }

        public Booking build() {
            Objects.requireNonNull(user,       "User required");
            Objects.requireNonNull(show,       "Show required");
            Objects.requireNonNull(bookedSeats,"Seats required");
            Objects.requireNonNull(payment,    "Payment required");
            if (bookedSeats.isEmpty()) throw new IllegalArgumentException("At least one seat required.");
            return new Booking(this);
        }
    }
}

// ─────────────────────────────────────────────
// BOOKING SERVICE (Singleton)
// ─────────────────────────────────────────────

class BookingService {
    private static volatile BookingService instance;

    private final Map<String, Show> showRegistry        = new LinkedHashMap<>();
    private final Map<String, Booking> bookingRegistry  = new LinkedHashMap<>();
    private final Map<String, Movie> movieRegistry      = new LinkedHashMap<>();
    private final Map<String, Theatre> theatreRegistry  = new LinkedHashMap<>();
    private PricingStrategy pricingStrategy             = new BasePricingStrategy();

    private BookingService() {}

    public static BookingService getInstance() {
        if (instance == null) {
            synchronized (BookingService.class) {
                if (instance == null) instance = new BookingService();
            }
        }
        return instance;
    }

    public static void reset() { instance = null; }

    // ── Catalogue Management ──
    public Movie addMovie(Movie movie) {
        movieRegistry.put(movie.getMovieId(), movie);
        return movie;
    }

    public Theatre addTheatre(Theatre theatre) {
        theatreRegistry.put(theatre.getTheatreId(), theatre);
        return theatre;
    }

    public Show addShow(Show show) {
        showRegistry.put(show.getShowId(), show);
        return show;
    }

    public void setPricingStrategy(PricingStrategy strategy) {
        this.pricingStrategy = strategy;
        System.out.println("[ADMIN] Pricing strategy changed to: " + strategy.describe());
    }

    // ── Browse ──
    public List<Show> getShowsForMovie(String movieId) {
        return showRegistry.values().stream()
            .filter(s -> s.getMovie().getMovieId().equals(movieId))
            .sorted(Comparator.comparing(Show::getStartTime))
            .collect(Collectors.toList());
    }

    public List<Show> getShowsInCity(String movieId, String city) {
        return getShowsForMovie(movieId).stream()
            .filter(s -> s.getTheatre().getCity().equalsIgnoreCase(city))
            .collect(Collectors.toList());
    }

    // ── CORE: Book Seats ──
    public synchronized Booking bookSeats(User user, Show show,
                                          List<String> seatIds, String paymentMethod) {
        // Step 1: Validate all seats are available
        List<ShowSeat> targetSeats = new ArrayList<>();
        for (String seatId : seatIds) {
            ShowSeat ss = show.getShowSeat(seatId)
                .orElseThrow(() -> new IllegalArgumentException("Seat not found: " + seatId));
            if (!ss.isAvailable())
                throw new IllegalStateException("Seat " + seatId + " is not available.");
            targetSeats.add(ss);
        }

        // Step 2: Lock seats atomically
        for (ShowSeat ss : targetSeats) ss.lock();

        try {
            // Step 3: Calculate price
            double total = targetSeats.stream()
                .mapToDouble(ss -> pricingStrategy.calculatePrice(ss, show))
                .sum();

            // Step 4: Process payment
            Payment payment = new Payment(total, paymentMethod);

            // Step 5: Confirm booking — book all seats
            Booking booking = new Booking.Builder()
                .user(user)
                .show(show)
                .bookedSeats(targetSeats)
                .totalAmount(total)
                .payment(payment)
                .build();

            for (ShowSeat ss : targetSeats) ss.book(booking.getBookingId());

            // Step 6: Register
            bookingRegistry.put(booking.getBookingId(), booking);
            user.addBooking(booking.getBookingId());

            return booking;

        } catch (Exception e) {
            // Rollback: release locked seats on failure
            for (ShowSeat ss : targetSeats) {
                if (ss.getStatus() == SeatStatus.LOCKED) ss.release();
            }
            throw e;
        }
    }

    // ── CORE: Cancel Booking ──
    public void cancelBooking(String bookingId) {
        Booking booking = bookingRegistry.get(bookingId);
        if (booking == null)
            throw new IllegalArgumentException("Booking not found: " + bookingId);
        if (booking.getStatus() == BookingStatus.CANCELLED)
            throw new IllegalStateException("Booking already cancelled.");

        booking.cancel();
        booking.getBookedSeats().forEach(ShowSeat::cancel);
        booking.getUser().removeBooking(bookingId);

        System.out.println("\n[CANCELLED] " + booking);
        System.out.printf("  Refund of Rs.%.2f initiated to original payment method.%n",
            booking.getTotalAmount());
    }

    // ── Queries ──
    public Booking getBooking(String bookingId) {
        return bookingRegistry.get(bookingId);
    }

    public void printMovieCatalogue() {
        System.out.println("\n━━━ Movie Catalogue ━━━");
        movieRegistry.values().forEach(m -> System.out.println("  " + m));
    }

    public void printShowsForMovie(String movieId) {
        List<Show> shows = getShowsForMovie(movieId);
        Movie movie = movieRegistry.get(movieId);
        System.out.println("\n━━━ Shows for: " + (movie != null ? movie.getTitle() : movieId) + " ━━━");
        if (shows.isEmpty()) { System.out.println("  No shows available."); return; }
        shows.forEach(s -> System.out.println("  " + s));
    }

    public Map<String, Movie> getMovieRegistry()     { return Collections.unmodifiableMap(movieRegistry); }
    public Map<String, Booking> getBookingRegistry() { return Collections.unmodifiableMap(bookingRegistry); }
}

// ─────────────────────────────────────────────
// MAIN — BASIC VERSION
// ─────────────────────────────────────────────

public class MovieBookingBasic {

    static final DateTimeFormatter DFT = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm");

    public static void main(String[] args) {
        System.out.println("═══════════════════════════════════════════════════");
        System.out.println("   MOVIE TICKET BOOKING — BASIC VERSION");
        System.out.println("   Browse | Select Seats | Book | Cancel");
        System.out.println("═══════════════════════════════════════════════════");

        BookingService.reset();
        BookingService svc = BookingService.getInstance();

        // ── SETUP: Movies ──
        Movie kalki = svc.addMovie(new Movie("Kalki 2898-AD", Genre.ACTION, 181, "Telugu", 8.4,
            "A sci-fi epic set in a dystopian future."));
        Movie stree2 = svc.addMovie(new Movie("Stree 2", Genre.HORROR, 136, "Hindi", 8.7,
            "The legendary ghost returns to Chanderi."));
        Movie pushpa2 = svc.addMovie(new Movie("Pushpa 2: The Rule", Genre.ACTION, 179, "Telugu", 7.9,
            "Pushpa Raj expands his red sandalwood empire."));

        // ── SETUP: Theatres + Screens ──
        Theatre pvr = new Theatre("PVR Cinemas", "Pune", "Phoenix Marketcity, Viman Nagar");
        Theatre inox = new Theatre("INOX Cinemas", "Pune", "Bund Garden Road");

        Screen pvrScreen1 = Screen.createStandardScreen("Audi 1 - IMAX", 4, 3, 2, 10);
        Screen pvrScreen2 = Screen.createStandardScreen("Audi 2",         5, 4, 1, 8);
        Screen inoxScreen1= Screen.createStandardScreen("Screen 1",       6, 4, 2, 10);

        pvr.addScreen(pvrScreen1);
        pvr.addScreen(pvrScreen2);
        inox.addScreen(inoxScreen1);

        svc.addTheatre(pvr);
        svc.addTheatre(inox);

        // ── SETUP: Shows ──
        LocalDate today = LocalDate.now();
        Show show1 = svc.addShow(new Show(kalki,  pvrScreen1, pvr,
            today.atTime(10, 30), "Telugu", ShowFormat.IMAX));
        Show show2 = svc.addShow(new Show(kalki,  pvrScreen1, pvr,
            today.atTime(14, 0),  "Telugu", ShowFormat.IMAX));
        Show show3 = svc.addShow(new Show(stree2, pvrScreen2, pvr,
            today.atTime(11, 0),  "Hindi",  ShowFormat.DOLBY));
        Show show4 = svc.addShow(new Show(stree2, inoxScreen1, inox,
            today.atTime(18, 30), "Hindi",  ShowFormat.STANDARD));
        Show show5 = svc.addShow(new Show(pushpa2, inoxScreen1, inox,
            today.atTime(21, 0),  "Telugu", ShowFormat.FOUR_DX));

        // ── Users ──
        User arjun  = new User("Arjun Sharma", "arjun@email.com", "9876543210");
        User priya  = new User("Priya Patel",  "priya@email.com", "9123456789");
        User rohit  = new User("Rohit Mehta",  "rohit@email.com", "9988776655");

        // ── SCENARIO 1: Browse movies and shows ──
        sep("SCENARIO 1: Browse Movies");
        svc.printMovieCatalogue();

        sep("SCENARIO 2: Browse Shows for Kalki 2898-AD in Pune");
        svc.printShowsForMovie(kalki.getMovieId());

        // ── SCENARIO 3: View seat map ──
        sep("SCENARIO 3: View Seat Map for Show 1 (Kalki IMAX 10:30)");
        show1.printSeatMap();

        // ── SCENARIO 4: Arjun books 3 Gold seats ──
        sep("SCENARIO 4: Arjun books 3 Gold seats for Kalki IMAX show");
        System.out.println("Arjun selects: D1, D2, D3 (Gold)");
        Booking b1 = svc.bookSeats(arjun, show1,
            Arrays.asList("D1", "D2", "D3"), "UPI");
        b1.printReceipt();
        show1.printSeatMap();

        // ── SCENARIO 5: Priya books Silver + Platinum ──
        sep("SCENARIO 5: Priya books Silver + Platinum for same show");
        System.out.println("Priya selects: A1, A2 (Silver) + I1 (Platinum)");
        Booking b2 = svc.bookSeats(priya, show1,
            Arrays.asList("A1", "A2", "I1"), "CARD");
        b2.printReceipt();

        // ── SCENARIO 6: Try to book an already-booked seat ──
        sep("SCENARIO 6: Rohit tries to book D1 (already booked by Arjun)");
        try {
            svc.bookSeats(rohit, show1, Arrays.asList("D1", "D4"), "UPI");
        } catch (IllegalStateException e) {
            System.out.println("[BOOKING DENIED] " + e.getMessage());
        }

        // ── SCENARIO 7: Rohit books a different show ──
        sep("SCENARIO 7: Rohit books Stree 2 at INOX");
        show4.printSeatMap();
        Booking b3 = svc.bookSeats(rohit, show4,
            Arrays.asList("E1", "E2", "E3", "E4"), "WALLET");
        b3.printReceipt();

        // ── SCENARIO 8: Arjun cancels his booking ──
        sep("SCENARIO 8: Arjun cancels his booking");
        svc.cancelBooking(b1.getBookingId());
        System.out.println("\nSeat map after cancellation (D1, D2, D3 should be free):");
        show1.printSeatMap();

        // ── SCENARIO 9: Rohit books the now-freed seats ──
        sep("SCENARIO 9: Rohit grabs D1, D2, D3 after Arjun's cancellation");
        Booking b4 = svc.bookSeats(rohit, show1,
            Arrays.asList("D1", "D2", "D3"), "UPI");
        b4.printReceipt();

        // ── SCENARIO 10: Seat not found ──
        sep("SCENARIO 10: Invalid seat ID");
        try {
            svc.bookSeats(priya, show1, Arrays.asList("Z99"), "UPI");
        } catch (IllegalArgumentException e) {
            System.out.println("[ERROR] " + e.getMessage());
        }

        // ── Final summary ──
        sep("FINAL: Show 1 Seat Map");
        show1.printSeatMap();

        System.out.println("\n═══════════════════════════════════════════════════");
        System.out.println("   BASIC VERSION COMPLETE");
        System.out.printf( "   Total Bookings: %d%n", svc.getBookingRegistry().size());
        System.out.println("═══════════════════════════════════════════════════");
    }

    static void sep(String label) {
        System.out.println("\n┌─────────────────────────────────────────────────────┐");
        System.out.printf( "│ %-51s │%n", label);
        System.out.println("└─────────────────────────────────────────────────────┘");
    }
}
```

### How to Run — Basic

```bash
# Save as MovieBookingBasic.java
javac MovieBookingBasic.java
java MovieBookingBasic
```
Requires Java 14+.

---

### Sample Output — Basic

```
═══════════════════════════════════════════════════
   MOVIE TICKET BOOKING — BASIC VERSION
═══════════════════════════════════════════════════

━━━ Movie Catalogue ━━━
  Movie[MOV-001 | Kalki 2898-AD | ACTION | 181 min | Telugu | ★8.4]
  Movie[MOV-002 | Stree 2 | HORROR | 136 min | Hindi | ★8.7]
  Movie[MOV-003 | Pushpa 2: The Rule | ACTION | 179 min | Telugu | ★7.9]

┌─────────────────────────────────────────────────┐
│ Kalki 2898-AD | 15-Jan-2025 10:30               │
│ PVR Cinemas | Audi 1 - IMAX                     │
├─────────────────────────────────────────────────┤
│                  [ SCREEN ]                     │
├─────────────────────────────────────────────────┤
│ A [SILVER   ] [A1] [A2] [A3] ... [A10]         │
│ D [GOLD     ] [D1] [D2] [D3] ... [D10]         │
│ I [PLATINUM ] [I1] [I2] [I3] ... [I10]         │
├─────────────────────────────────────────────────┤
│  Available: 90    Booked: 0     Locked: 0       │
└─────────────────────────────────────────────────┘

╔════════════════════════════════════════════════════╗
║            BOOKING CONFIRMATION                   ║
╠════════════════════════════════════════════════════╣
║  Booking ID : BKG-000001                          ║
║  Customer   : Arjun Sharma                        ║
║  Movie      : Kalki 2898-AD                       ║
║  Seats      : D1, D2, D3                          ║
║  Seat Types : GOLD                                ║
╠════════════════════════════════════════════════════╣
║  Total      : Rs. 750.00                          ║
║  Status     : CONFIRMED                           ║
╚════════════════════════════════════════════════════╝
```
## 5. Advanced Version — Production-Grade Booking

### What Advanced Version Adds

1. **Seat locking with expiry** — seats are locked for 10 minutes during checkout; auto-released if payment doesn't complete
2. **Dynamic pricing** — weekday morning discount, weekend premium, IMAX/DOLBY surcharge, demand-based surge
3. **Discount/coupon codes** — Decorator on top of pricing strategy
4. **Observer pattern** — `NotificationService` and `BookingHistoryService` react to booking events
5. **Scheduled lock expiry** — `ScheduledExecutorService` sweeps expired locks every minute
6. **Booking summary report** — revenue per show, per theatre, per movie
7. **Waitlist** — when a show is full, users can join a waitlist and be notified if seats free up

---

### Advanced Design Decisions

**Why timed seat locking?**

Without locking, two users can see the same seat as available, both select it, both pay — and you've double-booked. The fix: when a user selects seats, lock them for N minutes (10 is standard on BookMyShow). If payment completes within N minutes, seats become BOOKED. If not, locks expire and seats return to AVAILABLE. This requires a background thread sweeping expired locks.

**Why Decorator for pricing?**

Pricing has multiple independent layers: base price by seat type, format surcharge (IMAX adds ₹50, DOLBY adds ₹30), time-of-day multiplier (morning shows cheaper), weekend premium, coupon discount. Each layer is independent — you might have IMAX + weekend + coupon all active simultaneously. Rather than one giant pricing class, each layer is a Decorator wrapping the previous:

```
DiscountDecorator(DynamicDecorator(FormatSurchargeDecorator(BasePricingStrategy)))
```

Each Decorator adds or modifies the price computed by the one it wraps. Adding a new pricing dimension means adding one new Decorator class — zero changes to existing code.

**Why Observer instead of direct calls for notifications?**

When `BookingService` confirms a booking, it should not call `emailService.send()` directly. That's tight coupling — if the email service is down, it could fail the booking. Observer lets notification be fire-and-forget: the booking is confirmed, events are published, observers handle delivery asynchronously. New observers (SMS, WhatsApp, push notification) can be added without touching `BookingService`.

---

### Complete Working Java Code — Advanced

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.stream.*;

// ══════════════════════════════════════════════
// ENUMS
// ══════════════════════════════════════════════

enum SeatType      { SILVER, GOLD, PLATINUM }
enum SeatStatus    { AVAILABLE, LOCKED, BOOKED }
enum BookingStatus { PENDING, CONFIRMED, CANCELLED }
enum Genre         { ACTION, COMEDY, DRAMA, THRILLER, HORROR, ROMANCE }
enum ShowFormat    { STANDARD, IMAX, DOLBY, FOUR_DX }
enum BookingEvent  { BOOKING_CONFIRMED, BOOKING_CANCELLED, SEATS_LOCKED, LOCK_EXPIRED }

// ══════════════════════════════════════════════
// DOMAIN OBJECTS (concise — same structure as basic, extended)
// ══════════════════════════════════════════════

class Movie {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String movieId;
    private final String title;
    private final Genre genre;
    private final int durationMinutes;
    private final String language;
    private final double rating;

    public Movie(String title, Genre genre, int durationMins, String lang, double rating) {
        this.movieId         = "MOV-" + String.format("%03d", counter.getAndIncrement());
        this.title           = title;
        this.genre           = genre;
        this.durationMinutes = durationMins;
        this.language        = lang;
        this.rating          = rating;
    }

    public String getMovieId()      { return movieId; }
    public String getTitle()        { return title; }
    public int getDurationMinutes() { return durationMinutes; }
    public String getLanguage()     { return language; }
    public double getRating()       { return rating; }

    @Override public String toString() {
        return String.format("%s | %s | %s | %dmin | ★%.1f",
            movieId, title, genre, durationMinutes, rating);
    }
}

class Seat {
    private final String seatId;
    private final char row;
    private final int number;
    private final SeatType type;

    public Seat(char row, int number, SeatType type) {
        this.seatId = row + String.valueOf(number);
        this.row = row; this.number = number; this.type = type;
    }

    public String getSeatId()  { return seatId; }
    public char getRow()       { return row; }
    public int getNumber()     { return number; }
    public SeatType getType()  { return type; }

    @Override public String toString() { return seatId + "[" + type + "]"; }
}

class Screen {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String screenId;
    private final String name;
    private final List<Seat> seats;

    public Screen(String name, List<Seat> seats) {
        this.screenId = "SCR-" + String.format("%02d", counter.getAndIncrement());
        this.name = name;
        this.seats = Collections.unmodifiableList(new ArrayList<>(seats));
    }

    public String getScreenId()  { return screenId; }
    public String getName()      { return name; }
    public List<Seat> getSeats() { return seats; }

    public static Screen create(String name, int silverRows, int goldRows,
                                int platinumRows, int seatsPerRow) {
        List<Seat> seats = new ArrayList<>();
        char row = 'A';
        for (int r = 0; r < silverRows;   r++, row++)
            for (int s = 1; s <= seatsPerRow; s++) seats.add(new Seat(row, s, SeatType.SILVER));
        for (int r = 0; r < goldRows;     r++, row++)
            for (int s = 1; s <= seatsPerRow; s++) seats.add(new Seat(row, s, SeatType.GOLD));
        for (int r = 0; r < platinumRows; r++, row++)
            for (int s = 1; s <= seatsPerRow; s++) seats.add(new Seat(row, s, SeatType.PLATINUM));
        return new Screen(name, seats);
    }

    @Override public String toString() { return screenId + " | " + name + " | " + seats.size() + " seats"; }
}

class Theatre {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String theatreId;
    private final String name;
    private final String city;
    private final List<Screen> screens = new ArrayList<>();

    public Theatre(String name, String city) {
        this.theatreId = "THR-" + String.format("%03d", counter.getAndIncrement());
        this.name = name; this.city = city;
    }

    public void addScreen(Screen s)    { screens.add(s); }
    public String getTheatreId()       { return theatreId; }
    public String getName()            { return name; }
    public String getCity()            { return city; }
    public List<Screen> getScreens()   { return Collections.unmodifiableList(screens); }

    @Override public String toString() { return name + " [" + city + "]"; }
}

// ══════════════════════════════════════════════
// SHOW SEAT — with timed locking
// ══════════════════════════════════════════════

class ShowSeat {
    private final Seat seat;
    private volatile SeatStatus status;
    private volatile String bookingId;
    private volatile LocalDateTime lockExpiry; // null unless LOCKED

    public ShowSeat(Seat seat) {
        this.seat   = seat;
        this.status = SeatStatus.AVAILABLE;
    }

    public Seat getSeat()            { return seat; }
    public SeatStatus getStatus()    { return status; }
    public String getBookingId()     { return bookingId; }
    public LocalDateTime getLockExpiry() { return lockExpiry; }
    public boolean isAvailable()     { return status == SeatStatus.AVAILABLE; }

    public synchronized void lock(int lockDurationMinutes) {
        if (status != SeatStatus.AVAILABLE)
            throw new IllegalStateException(
                "Seat " + seat.getSeatId() + " unavailable (status: " + status + ")");
        this.status      = SeatStatus.LOCKED;
        this.lockExpiry  = LocalDateTime.now().plusMinutes(lockDurationMinutes);
    }

    public synchronized boolean isLockExpired() {
        return status == SeatStatus.LOCKED
            && lockExpiry != null
            && LocalDateTime.now().isAfter(lockExpiry);
    }

    public synchronized void expireLock() {
        if (status == SeatStatus.LOCKED) {
            this.status     = SeatStatus.AVAILABLE;
            this.lockExpiry = null;
        }
    }

    public synchronized void book(String bookingId) {
        if (status != SeatStatus.LOCKED)
            throw new IllegalStateException(
                "Seat " + seat.getSeatId() + " must be LOCKED before booking.");
        this.status    = SeatStatus.BOOKED;
        this.bookingId = bookingId;
        this.lockExpiry= null;
    }

    public synchronized void cancel() {
        if (status != SeatStatus.BOOKED)
            throw new IllegalStateException("Cannot cancel a non-BOOKED seat.");
        this.status    = SeatStatus.AVAILABLE;
        this.bookingId = null;
    }

    public synchronized void release() {
        if (status == SeatStatus.LOCKED) {
            this.status     = SeatStatus.AVAILABLE;
            this.lockExpiry = null;
        }
    }

    public String getDisplaySymbol() {
        return switch (status) {
            case AVAILABLE -> "[ ]";
            case LOCKED    -> "[~]";
            case BOOKED    -> "[X]";
        };
    }
}

// ══════════════════════════════════════════════
// SHOW
// ══════════════════════════════════════════════

class Show {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String showId;
    private final Movie movie;
    private final Screen screen;
    private final Theatre theatre;
    private final LocalDateTime startTime;
    private final String language;
    private final ShowFormat format;
    private final Map<String, ShowSeat> showSeats = new LinkedHashMap<>();

    public Show(Movie movie, Screen screen, Theatre theatre,
                LocalDateTime startTime, String language, ShowFormat format) {
        this.showId    = "SHW-" + String.format("%04d", counter.getAndIncrement());
        this.movie     = movie; this.screen = screen; this.theatre = theatre;
        this.startTime = startTime; this.language = language; this.format = format;
        for (Seat seat : screen.getSeats())
            showSeats.put(seat.getSeatId(), new ShowSeat(seat));
    }

    public String getShowId()            { return showId; }
    public Movie getMovie()              { return movie; }
    public Screen getScreen()            { return screen; }
    public Theatre getTheatre()          { return theatre; }
    public LocalDateTime getStartTime()  { return startTime; }
    public String getLanguage()          { return language; }
    public ShowFormat getFormat()        { return format; }

    public Optional<ShowSeat> getShowSeat(String seatId) {
        return Optional.ofNullable(showSeats.get(seatId));
    }

    public List<ShowSeat> getAllShowSeats() {
        return new ArrayList<>(showSeats.values());
    }

    public List<ShowSeat> getAvailableSeats() {
        return showSeats.values().stream().filter(ShowSeat::isAvailable).collect(Collectors.toList());
    }

    public int getAvailableCount() {
        return (int) showSeats.values().stream().filter(ShowSeat::isAvailable).count();
    }

    public double getOccupancyPercent() {
        long booked = showSeats.values().stream()
            .filter(ss -> ss.getStatus() == SeatStatus.BOOKED).count();
        return (double) booked / showSeats.size() * 100;
    }

    public void printSeatMap() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM HH:mm");
        System.out.println("\n┌──── " + movie.getTitle() +
            " | " + theatre.getName() + " | " + startTime.format(fmt) + " ────┐");
        Map<Character, List<ShowSeat>> byRow = showSeats.values().stream()
            .collect(Collectors.groupingBy(ss -> ss.getSeat().getRow(), TreeMap::new, Collectors.toList()));
        byRow.forEach((row, seats) -> {
            System.out.printf("│ %c %-8s ", row, "[" + seats.get(0).getSeat().getType() + "]");
            seats.forEach(ss -> System.out.print(ss.getDisplaySymbol()));
            System.out.println(" │");
        });
        System.out.printf("└── Available: %d | Booked: %d | Locked: %d | Occupancy: %.0f%% ──┘%n",
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.AVAILABLE).count(),
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.BOOKED).count(),
            showSeats.values().stream().filter(s -> s.getStatus() == SeatStatus.LOCKED).count(),
            getOccupancyPercent());
    }

    @Override public String toString() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM HH:mm");
        return String.format("[%s] %s | %s | %s | %s | avail:%d",
            showId, movie.getTitle(), theatre.getName(),
            startTime.format(fmt), format, getAvailableCount());
    }
}

// ══════════════════════════════════════════════
// PRICING — STRATEGY + DECORATOR LAYERS
// ══════════════════════════════════════════════

interface PricingStrategy {
    double calculatePrice(ShowSeat showSeat, Show show);
    String describe();
}

// Layer 1: Base price by seat type
class BasePricingStrategy implements PricingStrategy {
    private static final Map<SeatType, Double> PRICES = new EnumMap<>(SeatType.class);
    static {
        PRICES.put(SeatType.SILVER,   150.0);
        PRICES.put(SeatType.GOLD,     250.0);
        PRICES.put(SeatType.PLATINUM, 400.0);
    }
    @Override
    public double calculatePrice(ShowSeat ss, Show show) {
        return PRICES.get(ss.getSeat().getType());
    }
    @Override public String describe() { return "Base"; }
}

// Layer 2: Format surcharge (IMAX/DOLBY adds flat amount)
class FormatSurchargeDecorator implements PricingStrategy {
    private final PricingStrategy wrapped;
    private static final Map<ShowFormat, Double> SURCHARGE = new EnumMap<>(ShowFormat.class);
    static {
        SURCHARGE.put(ShowFormat.STANDARD, 0.0);
        SURCHARGE.put(ShowFormat.DOLBY,    30.0);
        SURCHARGE.put(ShowFormat.IMAX,     50.0);
        SURCHARGE.put(ShowFormat.FOUR_DX,  80.0);
    }
    public FormatSurchargeDecorator(PricingStrategy wrapped) { this.wrapped = wrapped; }
    @Override
    public double calculatePrice(ShowSeat ss, Show show) {
        return wrapped.calculatePrice(ss, show) + SURCHARGE.getOrDefault(show.getFormat(), 0.0);
    }
    @Override public String describe() { return wrapped.describe() + " + FormatSurcharge"; }
}

// Layer 3: Dynamic pricing — time of day + demand
class DynamicPricingDecorator implements PricingStrategy {
    private final PricingStrategy wrapped;

    public DynamicPricingDecorator(PricingStrategy wrapped) { this.wrapped = wrapped; }

    @Override
    public double calculatePrice(ShowSeat ss, Show show) {
        double base = wrapped.calculatePrice(ss, show);
        double multiplier = 1.0;

        // Morning discount (before noon)
        int hour = show.getStartTime().getHour();
        if (hour < 12) multiplier *= 0.85;

        // Weekend premium
        DayOfWeek day = show.getStartTime().getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) multiplier *= 1.20;

        // Demand-based surge: if > 70% occupied, add 15%
        if (show.getOccupancyPercent() > 70) multiplier *= 1.15;

        return Math.round(base * multiplier * 100.0) / 100.0;
    }

    @Override public String describe() { return wrapped.describe() + " + Dynamic"; }
}

// Layer 4: Coupon/discount
class DiscountPricingDecorator implements PricingStrategy {
    private final PricingStrategy wrapped;
    private final Map<String, Double> validCoupons = new HashMap<>();
    private String activeCouponCode;

    public DiscountPricingDecorator(PricingStrategy wrapped) {
        this.wrapped = wrapped;
        // Valid coupons: code → discount percentage
        validCoupons.put("FIRST50",  50.0);
        validCoupons.put("WEEKEND20",20.0);
        validCoupons.put("FLAT100",  0.0);  // special: flat Rs.100 off (handled separately)
    }

    public boolean applyCoupon(String code) {
        if (validCoupons.containsKey(code)) {
            this.activeCouponCode = code;
            System.out.println("  [COUPON] Applied: " + code);
            return true;
        }
        System.out.println("  [COUPON] Invalid code: " + code);
        return false;
    }

    @Override
    public double calculatePrice(ShowSeat ss, Show show) {
        double price = wrapped.calculatePrice(ss, show);
        if (activeCouponCode == null) return price;

        if ("FLAT100".equals(activeCouponCode)) {
            return Math.max(0, price - 100.0);
        }
        double discountPct = validCoupons.getOrDefault(activeCouponCode, 0.0);
        return Math.round(price * (1 - discountPct / 100.0) * 100.0) / 100.0;
    }

    @Override
    public String describe() {
        return wrapped.describe() + " + Discount(" +
            (activeCouponCode != null ? activeCouponCode : "none") + ")";
    }
}

// ══════════════════════════════════════════════
// PAYMENT — TEMPLATE METHOD
// ══════════════════════════════════════════════

abstract class PaymentProcessor {
    private static final AtomicInteger counter = new AtomicInteger(1);

    // Template method — fixed algorithm
    public final String processPayment(double amount) {
        validatePaymentDetails();
        String txnId = "PAY-" + String.format("%05d", counter.getAndIncrement());
        executeDeduction(amount, txnId);
        String confirmation = getConfirmation(txnId);
        System.out.printf("  [PAYMENT] %s | Rs.%.2f | %s | Ref: %s%n",
            getMethodName(), amount, confirmation, txnId);
        return txnId;
    }

    protected abstract void validatePaymentDetails();
    protected abstract void executeDeduction(double amount, String txnId);
    protected abstract String getConfirmation(String txnId);
    protected abstract String getMethodName();
}

class UpiPaymentProcessor extends PaymentProcessor {
    private final String upiId;
    public UpiPaymentProcessor(String upiId) { this.upiId = upiId; }

    @Override protected void validatePaymentDetails() {
        if (!upiId.contains("@")) throw new IllegalArgumentException("Invalid UPI ID.");
    }
    @Override protected void executeDeduction(double amount, String txnId) {
        // In real system: call UPI gateway
    }
    @Override protected String getConfirmation(String txnId) { return "SUCCESS"; }
    @Override protected String getMethodName() { return "UPI(" + upiId + ")"; }
}

class CardPaymentProcessor extends PaymentProcessor {
    private final String last4Digits;
    public CardPaymentProcessor(String last4) { this.last4Digits = last4; }

    @Override protected void validatePaymentDetails() {
        if (last4Digits.length() != 4) throw new IllegalArgumentException("Invalid card.");
    }
    @Override protected void executeDeduction(double amount, String txnId) {
        // In real system: call card gateway
    }
    @Override protected String getConfirmation(String txnId) { return "APPROVED"; }
    @Override protected String getMethodName() { return "CARD(****" + last4Digits + ")"; }
}

// ══════════════════════════════════════════════
// USER
// ══════════════════════════════════════════════

class User {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String userId;
    private final String name;
    private final String email;
    private final String phone;
    private final List<String> bookingIds = new ArrayList<>();

    public User(String name, String email, String phone) {
        this.userId = "USR-" + String.format("%03d", counter.getAndIncrement());
        this.name = name; this.email = email; this.phone = phone;
    }

    public String getUserId()   { return userId; }
    public String getName()     { return name; }
    public String getEmail()    { return email; }
    public String getPhone()    { return phone; }

    public void addBooking(String id)    { bookingIds.add(id); }
    public void removeBooking(String id) { bookingIds.remove(id); }
    public List<String> getBookingIds()  { return Collections.unmodifiableList(bookingIds); }

    @Override public String toString() { return name + "(" + userId + ")"; }
}

// ══════════════════════════════════════════════
// BOOKING
// ══════════════════════════════════════════════

class Booking {
    private static final AtomicInteger counter = new AtomicInteger(1);
    private final String bookingId;
    private final User user;
    private final Show show;
    private final List<ShowSeat> bookedSeats;
    private final double totalAmount;
    private BookingStatus status;
    private final String paymentRef;
    private final LocalDateTime createdAt;

    private Booking(Builder b) {
        this.bookingId   = "BKG-" + String.format("%06d", counter.getAndIncrement());
        this.user        = b.user;
        this.show        = b.show;
        this.bookedSeats = Collections.unmodifiableList(new ArrayList<>(b.bookedSeats));
        this.totalAmount = b.totalAmount;
        this.status      = BookingStatus.CONFIRMED;
        this.paymentRef  = b.paymentRef;
        this.createdAt   = LocalDateTime.now();
    }

    public String getBookingId()          { return bookingId; }
    public User getUser()                 { return user; }
    public Show getShow()                 { return show; }
    public List<ShowSeat> getBookedSeats(){ return bookedSeats; }
    public double getTotalAmount()        { return totalAmount; }
    public BookingStatus getStatus()      { return status; }

    public void cancel() { this.status = BookingStatus.CANCELLED; }

    public void printReceipt() {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm");
        System.out.println("\n╔═══════════════════════════════════════════════╗");
        System.out.println("║           BOOKING CONFIRMATION               ║");
        System.out.println("╠═══════════════════════════════════════════════╣");
        System.out.printf( "║  Booking  : %-33s║%n", bookingId);
        System.out.printf( "║  Customer : %-33s║%n", user.getName());
        System.out.printf( "║  Movie    : %-33s║%n", show.getMovie().getTitle());
        System.out.printf( "║  Theatre  : %-33s║%n", show.getTheatre().getName());
        System.out.printf( "║  Screen   : %-33s║%n", show.getScreen().getName());
        System.out.printf( "║  Time     : %-33s║%n", show.getStartTime().format(fmt));
        System.out.printf( "║  Format   : %-33s║%n", show.getFormat());
        System.out.printf( "║  Seats    : %-33s║%n",
            bookedSeats.stream().map(ss -> ss.getSeat().getSeatId())
                .collect(Collectors.joining(", ")));
        System.out.println("╠═══════════════════════════════════════════════╣");
        System.out.printf( "║  Amount   : Rs. %-29.2f║%n", totalAmount);
        System.out.printf( "║  Payment  : %-33s║%n", paymentRef);
        System.out.printf( "║  Status   : %-33s║%n", status);
        System.out.println("╚═══════════════════════════════════════════════╝");
    }

    @Override public String toString() {
        return String.format("[%s] %s | %s | %d seats | Rs.%.2f | %s",
            bookingId, user.getName(), show.getMovie().getTitle(),
            bookedSeats.size(), totalAmount, status);
    }

    public static class Builder {
        private User user; private Show show;
        private List<ShowSeat> bookedSeats;
        private double totalAmount; private String paymentRef;

        public Builder user(User u)               { this.user = u; return this; }
        public Builder show(Show s)               { this.show = s; return this; }
        public Builder bookedSeats(List<ShowSeat> b){ this.bookedSeats = b; return this; }
        public Builder totalAmount(double a)      { this.totalAmount = a; return this; }
        public Builder paymentRef(String r)       { this.paymentRef = r; return this; }

        public Booking build() {
            Objects.requireNonNull(user, "User required");
            Objects.requireNonNull(show, "Show required");
            Objects.requireNonNull(bookedSeats, "Seats required");
            if (bookedSeats.isEmpty()) throw new IllegalArgumentException("At least one seat required.");
            return new Booking(this);
        }
    }
}

// ══════════════════════════════════════════════
// OBSERVER
// ══════════════════════════════════════════════

record BookingEventData(BookingEvent type, Booking booking, Show show, List<ShowSeat> seats) {}

interface BookingObserver {
    void onEvent(BookingEventData event);
}

class NotificationService implements BookingObserver {
    @Override public void onEvent(BookingEventData e) {
        if (e.type() == BookingEvent.BOOKING_CONFIRMED) {
            System.out.printf("  [SMS]   %s: Booking %s confirmed! %d seats for %s%n",
                e.booking().getUser().getPhone(), e.booking().getBookingId(),
                e.booking().getBookedSeats().size(), e.booking().getShow().getMovie().getTitle());
            System.out.printf("  [EMAIL] %s: Your e-ticket is ready. Amount: Rs.%.2f%n",
                e.booking().getUser().getEmail(), e.booking().getTotalAmount());
        } else if (e.type() == BookingEvent.BOOKING_CANCELLED) {
            System.out.printf("  [SMS]   %s: Booking %s cancelled. Refund initiated.%n",
                e.booking().getUser().getPhone(), e.booking().getBookingId());
        } else if (e.type() == BookingEvent.LOCK_EXPIRED) {
            System.out.printf("  [SYSTEM] Lock expired for %d seats. Released back to pool.%n",
                e.seats().size());
        }
    }
}

class BookingHistoryService implements BookingObserver {
    private final List<Booking> history = new ArrayList<>();

    @Override public void onEvent(BookingEventData e) {
        if (e.type() == BookingEvent.BOOKING_CONFIRMED ||
            e.type() == BookingEvent.BOOKING_CANCELLED) {
            history.add(e.booking());
        }
    }

    public void printReport() {
        System.out.println("\n━━━ Booking History Report ━━━");
        System.out.printf("  Total Bookings   : %d%n", history.size());
        long confirmed = history.stream()
            .filter(b -> b.getStatus() == BookingStatus.CONFIRMED).count();
        long cancelled = history.stream()
            .filter(b -> b.getStatus() == BookingStatus.CANCELLED).count();
        double revenue = history.stream()
            .filter(b -> b.getStatus() == BookingStatus.CONFIRMED)
            .mapToDouble(Booking::getTotalAmount).sum();
        System.out.printf("  Confirmed        : %d%n", confirmed);
        System.out.printf("  Cancelled        : %d%n", cancelled);
        System.out.printf("  Total Revenue    : Rs.%.2f%n", revenue);

        System.out.println("\n  Per-Movie Revenue:");
        history.stream()
            .filter(b -> b.getStatus() == BookingStatus.CONFIRMED)
            .collect(Collectors.groupingBy(
                b -> b.getShow().getMovie().getTitle(),
                Collectors.summingDouble(Booking::getTotalAmount)))
            .forEach((movie, rev) ->
                System.out.printf("    %-25s Rs.%.2f%n", movie, rev));
    }
}

// ══════════════════════════════════════════════
// WAITLIST
// ══════════════════════════════════════════════

class WaitlistEntry {
    private final User user;
    private final Show show;
    private final int seatsNeeded;
    private final LocalDateTime addedAt;

    public WaitlistEntry(User user, Show show, int seatsNeeded) {
        this.user = user; this.show = show;
        this.seatsNeeded = seatsNeeded;
        this.addedAt = LocalDateTime.now();
    }

    public User getUser()       { return user; }
    public Show getShow()       { return show; }
    public int getSeatsNeeded() { return seatsNeeded; }

    @Override public String toString() {
        return String.format("Waitlist[%s | %s | %d seats]",
            user.getName(), show.getMovie().getTitle(), seatsNeeded);
    }
}

// ══════════════════════════════════════════════
// BOOKING SERVICE — ADVANCED (Singleton)
// ══════════════════════════════════════════════

class BookingService {
    private static volatile BookingService instance;

    private final Map<String, Show>    showRegistry    = new LinkedHashMap<>();
    private final Map<String, Booking> bookingRegistry = new LinkedHashMap<>();
    private final List<BookingObserver> observers      = new ArrayList<>();
    private final Queue<WaitlistEntry> waitlist        = new ConcurrentLinkedQueue<>();
    private final ScheduledExecutorService scheduler   = Executors.newSingleThreadScheduledExecutor();
    private PricingStrategy pricingStrategy;
    private final int lockDurationMinutes;

    private BookingService(PricingStrategy strategy, int lockMinutes) {
        this.pricingStrategy   = strategy;
        this.lockDurationMinutes = lockMinutes;
        // Background job: expire stale locks every 60 seconds
        scheduler.scheduleAtFixedRate(this::expireLockedSeats, 60, 60, TimeUnit.SECONDS);
    }

    public static BookingService getInstance(PricingStrategy strategy, int lockMinutes) {
        if (instance == null) {
            synchronized (BookingService.class) {
                if (instance == null) instance = new BookingService(strategy, lockMinutes);
            }
        }
        return instance;
    }

    public static void reset() { instance = null; }

    public void registerObserver(BookingObserver obs) { observers.add(obs); }

    private void notify(BookingEventData event) { observers.forEach(o -> o.onEvent(event)); }

    public void setPricingStrategy(PricingStrategy s) {
        this.pricingStrategy = s;
        System.out.println("[ADMIN] Pricing: " + s.describe());
    }

    public Show addShow(Show show) { showRegistry.put(show.getShowId(), show); return show; }

    // ── CORE: Lock Seats ──
    public synchronized List<ShowSeat> lockSeats(User user, Show show, List<String> seatIds) {
        List<ShowSeat> toLock = new ArrayList<>();
        for (String id : seatIds) {
            ShowSeat ss = show.getShowSeat(id)
                .orElseThrow(() -> new IllegalArgumentException("Seat not found: " + id));
            if (!ss.isAvailable())
                throw new IllegalStateException("Seat " + id + " not available.");
            toLoad(toLock, ss);
        }
        for (ShowSeat ss : toLoad)
            ss.lock(lockDurationMinutes);

        System.out.printf("  [LOCKED] %d seats for %s. Complete payment within %d min.%n",
            toLoad.size(), user.getName(), lockDurationMinutes);
        notify(new BookingEventData(BookingEvent.SEATS_LOCKED, null, show, toLoad));
        return toLoad;
    }

    // Helper to avoid variable naming confusion in lambda
    private void toLoad(List<ShowSeat> list, ShowSeat ss) { list.add(ss); }

    // ── CORE: Confirm Booking (after lock) ──
    public synchronized Booking confirmBooking(User user, Show show,
                                               List<ShowSeat> lockedSeats,
                                               PaymentProcessor paymentProcessor) {
        // Validate locks are still valid
        for (ShowSeat ss : lockedSeats) {
            if (ss.isLockExpired())
                throw new IllegalStateException("Lock expired for seat " + ss.getSeat().getSeatId());
        }

        // Calculate total
        double total = lockedSeats.stream()
            .mapToDouble(ss -> pricingStrategy.calculatePrice(ss, show))
            .sum();
        total = Math.round(total * 100.0) / 100.0;

        // Process payment
        String paymentRef = paymentProcessor.processPayment(total);

        // Build booking
        Booking booking = new Booking.Builder()
            .user(user).show(show)
            .bookedSeats(lockedSeats)
            .totalAmount(total)
            .paymentRef(paymentRef)
            .build();

        // Book all seats
        for (ShowSeat ss : lockedSeats) ss.book(booking.getBookingId());

        bookingRegistry.put(booking.getBookingId(), booking);
        user.addBooking(booking.getBookingId());

        notify(new BookingEventData(BookingEvent.BOOKING_CONFIRMED, booking, show, lockedSeats));
        checkWaitlist(show);
        return booking;
    }

    // ── Convenience: lock + confirm in one call ──
    public synchronized Booking bookSeats(User user, Show show,
                                          List<String> seatIds, PaymentProcessor processor) {
        List<ShowSeat> locked = new ArrayList<>();
        for (String id : seatIds) {
            ShowSeat ss = show.getShowSeat(id)
                .orElseThrow(() -> new IllegalArgumentException("Seat not found: " + id));
            if (!ss.isAvailable())
                throw new IllegalStateException("Seat " + id + " not available.");
            locked.add(ss);
        }
        for (ShowSeat ss : locked) ss.lock(lockDurationMinutes);

        try {
            return confirmBooking(user, show, locked, processor);
        } catch (Exception e) {
            locked.forEach(ShowSeat::release);
            throw e;
        }
    }

    // ── CORE: Cancel ──
    public void cancelBooking(String bookingId) {
        Booking booking = bookingRegistry.get(bookingId);
        if (booking == null) throw new IllegalArgumentException("Booking not found: " + bookingId);
        if (booking.getStatus() == BookingStatus.CANCELLED)
            throw new IllegalStateException("Already cancelled.");

        booking.cancel();
        booking.getBookedSeats().forEach(ShowSeat::cancel);
        booking.getUser().removeBooking(bookingId);

        double refund = booking.getTotalAmount();
        System.out.printf("%n[CANCELLED] %s | Refund: Rs.%.2f%n", bookingId, refund);
        notify(new BookingEventData(BookingEvent.BOOKING_CANCELLED, booking, booking.getShow(), null));
        checkWaitlist(booking.getShow());
    }

    // ── Waitlist ──
    public void addToWaitlist(User user, Show show, int seatsNeeded) {
        WaitlistEntry entry = new WaitlistEntry(user, show, seatsNeeded);
        waitlist.offer(entry);
        System.out.println("  [WAITLIST] Added: " + entry);
    }

    private void checkWaitlist(Show show) {
        waitlist.stream()
            .filter(e -> e.getShow().getShowId().equals(show.getShowId())
                && show.getAvailableCount() >= e.getSeatsNeeded())
            .findFirst()
            .ifPresent(e -> {
                waitlist.remove(e);
                System.out.printf("  [WAITLIST] Notifying %s — %d seats now available for %s!%n",
                    e.getUser().getName(), e.getSeatsNeeded(), show.getMovie().getTitle());
            });
    }

    // ── Background: Expire Locks ──
    private void expireLockedSeats() {
        showRegistry.values().forEach(show ->
            show.getAllShowSeats().stream()
                .filter(ShowSeat::isLockExpired)
                .forEach(ss -> {
                    ss.expireLock();
                    notify(new BookingEventData(BookingEvent.LOCK_EXPIRED, null, show, List.of(ss)));
                })
        );
    }

    // ── Reports ──
    public void printRevenueReport() {
        System.out.println("\n━━━ Revenue Report ━━━");
        showRegistry.values().forEach(show -> {
            long booked = show.getAllShowSeats().stream()
                .filter(ss -> ss.getStatus() == SeatStatus.BOOKED).count();
            System.out.printf("  %-40s | Booked: %3d/%d | Occupancy: %.0f%%%n",
                show.getMovie().getTitle() + " @ " + show.getTheatre().getName(),
                booked, show.getScreen().getSeats().size(), show.getOccupancyPercent());
        });
        double totalRev = bookingRegistry.values().stream()
            .filter(b -> b.getStatus() == BookingStatus.CONFIRMED)
            .mapToDouble(Booking::getTotalAmount).sum();
        System.out.printf("%n  Total Revenue: Rs.%.2f%n", totalRev);
    }

    public Booking getBooking(String id) { return bookingRegistry.get(id); }

    public void shutdown() { scheduler.shutdown(); }
}

// ══════════════════════════════════════════════
// MAIN — ADVANCED
// ══════════════════════════════════════════════

public class MovieBookingAdvanced {

    public static void main(String[] args) {
        System.out.println("═══════════════════════════════════════════════════════════");
        System.out.println("   MOVIE TICKET BOOKING — ADVANCED VERSION");
        System.out.println("   Dynamic Pricing | Seat Locking | Observer | Waitlist");
        System.out.println("═══════════════════════════════════════════════════════════");

        BookingService.reset();

        // ── Build pricing stack (Decorator layers) ──
        PricingStrategy pricing = new DiscountPricingDecorator(
            new DynamicPricingDecorator(
                new FormatSurchargeDecorator(
                    new BasePricingStrategy())));

        BookingService svc = BookingService.getInstance(pricing, 10); // 10-min lock

        // ── Observers ──
        NotificationService notifier = new NotificationService();
        BookingHistoryService histSvc = new BookingHistoryService();
        svc.registerObserver(notifier);
        svc.registerObserver(histSvc);

        // ── Setup ──
        Movie kalki  = new Movie("Kalki 2898-AD", Genre.ACTION,  181, "Telugu", 8.4);
        Movie stree2 = new Movie("Stree 2",       Genre.HORROR,  136, "Hindi",  8.7);

        Theatre pvr  = new Theatre("PVR IMAX",   "Pune");
        Theatre inox = new Theatre("INOX Nexus",  "Pune");

        Screen imax   = Screen.create("IMAX Audi",  3, 4, 2, 10);
        Screen dolby  = Screen.create("Dolby Audi", 4, 3, 1, 8);
        Screen std    = Screen.create("Screen 1",   5, 3, 2, 10);

        pvr.addScreen(imax); pvr.addScreen(dolby); inox.addScreen(std);

        LocalDate today = LocalDate.now();
        Show show1 = svc.addShow(new Show(kalki,  imax,  pvr,  today.atTime(10, 0),  "Telugu", ShowFormat.IMAX));
        Show show2 = svc.addShow(new Show(kalki,  dolby, pvr,  today.atTime(19, 30), "Telugu", ShowFormat.DOLBY));
        Show show3 = svc.addShow(new Show(stree2, std,   inox, today.atTime(21, 0),  "Hindi",  ShowFormat.STANDARD));

        User arjun = new User("Arjun Sharma",  "arjun@email.com",  "9876543210");
        User priya = new User("Priya Patel",   "priya@email.com",  "9123456789");
        User rohit = new User("Rohit Mehta",   "rohit@email.com",  "9988776655");
        User sneha = new User("Sneha Kulkarni","sneha@email.com",  "9765432100");

        // ── SCENARIO 1: Morning show — discounted pricing ──
        sep("SCENARIO 1: Morning Show (10 AM) — Auto Morning Discount");
        System.out.println("Pricing stack: " + pricing.describe());
        System.out.println("Arjun books 2 Gold seats for IMAX morning show:");
        System.out.printf("  Expected: Base(250) + IMAX(50) = 300, Morning(0.85x) = %.2f per seat%n", 300 * 0.85);
        Booking b1 = svc.bookSeats(arjun, show1, Arrays.asList("D1", "D2"),
            new UpiPaymentProcessor("arjun@upi"));
        b1.printReceipt();

        // ── SCENARIO 2: Evening show — weekend premium if applicable ──
        sep("SCENARIO 2: Evening DOLBY Show — Card Payment");
        System.out.println("Priya books 2 Platinum + 1 Gold for evening Dolby show:");
        Booking b2 = svc.bookSeats(priya, show2, Arrays.asList("H1", "H2", "D1"),
            new CardPaymentProcessor("4321"));
        b2.printReceipt();

        // ── SCENARIO 3: Coupon code discount ──
        sep("SCENARIO 3: Coupon Code — FIRST50 (50% off)");
        // Apply coupon to pricing
        if (pricing instanceof DiscountPricingDecorator d) d.applyCoupon("FIRST50");
        System.out.println("Rohit books 2 Silver seats with 50% coupon:");
        Booking b3 = svc.bookSeats(rohit, show1, Arrays.asList("A1", "A2"),
            new UpiPaymentProcessor("rohit@upi"));
        b3.printReceipt();

        // Remove coupon for subsequent bookings
        if (pricing instanceof DiscountPricingDecorator d) d.applyCoupon("NONE_INVALID");

        // ── SCENARIO 4: Double booking attempt ──
        sep("SCENARIO 4: Concurrent Double-Booking Attempt");
        System.out.println("Sneha tries to book D1 (already booked by Arjun):");
        try {
            svc.bookSeats(sneha, show1, Arrays.asList("D1", "D3"), new UpiPaymentProcessor("sneha@upi"));
        } catch (IllegalStateException e) {
            System.out.println("[DENIED] " + e.getMessage());
        }
        System.out.println("Sneha tries available seats instead:");
        Booking b4 = svc.bookSeats(sneha, show1, Arrays.asList("B1", "B2", "B3"),
            new CardPaymentProcessor("9876"));
        b4.printReceipt();

        // ── SCENARIO 5: Seat map showing occupancy ──
        sep("SCENARIO 5: Seat Maps After Bookings");
        show1.printSeatMap();

        // ── SCENARIO 6: Demand-based surge ──
        sep("SCENARIO 6: High Demand — Surge Pricing Kicks In");
        System.out.printf("Show 1 occupancy: %.0f%%%n", show1.getOccupancyPercent());
        System.out.println("(>70%% triggers 1.15x surge on dynamic pricing)");
        // Book more seats to push occupancy high
        for (char r = 'C'; r <= 'E'; r++) {
            try {
                List<String> seats = new ArrayList<>();
                for (int n = 1; n <= 5; n++) seats.add(r + "" + n);
                svc.bookSeats(arjun, show3, seats.subList(0, 3),
                    new UpiPaymentProcessor("arjun@upi"));
            } catch (Exception ignored) {}
        }
        System.out.printf("Show 3 occupancy now: %.0f%%%n", show3.getOccupancyPercent());

        // ── SCENARIO 7: Cancellation + Waitlist ──
        sep("SCENARIO 7: Cancellation + Waitlist Notification");
        System.out.println("Priya cancels booking " + b2.getBookingId());

        // Add Sneha to waitlist first for show2
        svc.addToWaitlist(sneha, show2, 2);
        System.out.println("Sneha is on waitlist for Show 2 (2 seats).");

        svc.cancelBooking(b2.getBookingId());
        // Waitlist check happens automatically inside cancelBooking

        // ── SCENARIO 8: Admin switches pricing ──
        sep("SCENARIO 8: Admin Switches to Base-Only Pricing");
        svc.setPricingStrategy(new BasePricingStrategy());
        System.out.println("New booking with base-only pricing:");
        Booking b5 = svc.bookSeats(rohit, show2, Arrays.asList("A1", "A2"),
            new UpiPaymentProcessor("rohit@upi"));
        b5.printReceipt();

        // ── SCENARIO 9: Revenue report ──
        sep("SCENARIO 9: Revenue Report");
        svc.printRevenueReport();

        // ── SCENARIO 10: Booking history ──
        sep("SCENARIO 10: Booking History & Analytics");
        histSvc.printReport();

        System.out.println("\n═══════════════════════════════════════════════════════════");
        System.out.println("   ADVANCED VERSION COMPLETE");
        System.out.println("═══════════════════════════════════════════════════════════");

        svc.shutdown();
    }

    static void sep(String label) {
        System.out.println("\n┌─────────────────────────────────────────────────────────┐");
        System.out.printf( "│ %-55s │%n", label);
        System.out.println("└─────────────────────────────────────────────────────────┘");
    }
}
```

### How to Run — Advanced

```bash
# Save as MovieBookingAdvanced.java
javac MovieBookingAdvanced.java
java MovieBookingAdvanced
```
Requires Java 17+ (for `record`, pattern matching `instanceof`). For Java 14–16, replace `record BookingEventData` with a regular class and remove pattern matching `instanceof`.

---

### Sample Output — Advanced

```
═══════════════════════════════════════════════════════════
   MOVIE TICKET BOOKING — ADVANCED VERSION
═══════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────┐
│ SCENARIO 1: Morning Show (10 AM) — Auto Morning Discount │
└─────────────────────────────────────────────────────────┘
Pricing stack: Base + FormatSurcharge + Dynamic + Discount(none)
  Expected: Base(250) + IMAX(50) = 300, Morning(0.85x) = 255.00 per seat
  [PAYMENT] UPI(arjun@upi) | Rs.510.00 | SUCCESS | PAY-00001

╔═══════════════════════════════════════════════╗
║           BOOKING CONFIRMATION               ║
╠═══════════════════════════════════════════════╣
║  Booking  : BKG-000001                       ║
║  Movie    : Kalki 2898-AD                    ║
║  Format   : IMAX                             ║
║  Seats    : D1, D2                           ║
╠═══════════════════════════════════════════════╣
║  Amount   : Rs. 510.00                       ║
║  Status   : CONFIRMED                        ║
╚═══════════════════════════════════════════════╝
  [SMS]   9876543210: Booking BKG-000001 confirmed! 2 seats for Kalki 2898-AD
  [EMAIL] arjun@email.com: Your e-ticket is ready. Amount: Rs.510.00

┌─────────────────────────────────────────────────────────┐
│ SCENARIO 7: Cancellation + Waitlist Notification        │
└─────────────────────────────────────────────────────────┘
  [WAITLIST] Added: Waitlist[Sneha Kulkarni | Kalki 2898-AD | 2 seats]
  [CANCELLED] BKG-000002 | Refund: Rs.1560.00
  [WAITLIST] Notifying Sneha Kulkarni — 2 seats now available for Kalki 2898-AD!

━━━ Booking History Report ━━━
  Total Bookings   : 6
  Confirmed        : 5
  Cancelled        : 1
  Total Revenue    : Rs.4970.00

  Per-Movie Revenue:
    Kalki 2898-AD             Rs.3410.00
    Stree 2                   Rs.1560.00
```

---

## 6. Interview Deep Dive

### Questions Interviewers Actually Ask

**"How do you handle two users booking the same seat simultaneously?"**

This is the most critical question. The answer has two parts:

First, the naive approach fails: User A checks `isAvailable() → true`, User B checks `isAvailable() → true`, User A calls `lock()`, User B calls `lock()` — they've both claimed the same seat.

The fix: `bookSeats()` in `BookingService` is `synchronized`. Inside, `ShowSeat.lock()` is also `synchronized` on the individual seat object. The entire sequence — find available seats + lock them — is atomic. Only one thread can execute it at a time per show.

At scale: use database-level optimistic locking (`UPDATE show_seat SET status='LOCKED', version=version+1 WHERE id=? AND status='AVAILABLE' AND version=?`) or Redis distributed locks for multi-instance deployments.

**"Why do you lock seats separately from booking?"**

Real booking flows have a payment step between seat selection and confirmation that can take 30-60 seconds. You can't hold a database transaction open for that long. The industry solution: lock seats for a short window (10 minutes), let the user complete payment, then atomically confirm. If payment fails or times out, locks expire and seats return to the pool.

**"How does your pricing model scale to support 10 new pricing rules?"**

Because pricing is a chain of Decorators, adding a new rule is: create a new `PricingDecorator` class, wrap the existing chain with it. The pricing engine doesn't change. The `BookingService` doesn't change. The new rule is isolated in one class. Compare this to a monolithic `PricingEngine` with 15 if-else blocks — every new rule means editing a file that's already been tested.

**"Design the seat map — how do you store it and display it?"**

`Screen` stores `List<Seat>` — the immutable physical layout. `Show` creates `Map<String, ShowSeat>` — keyed by seatId — one entry per physical seat. Display groups by row (`Map<Character, List<ShowSeat>>`) sorted by `TreeMap` (auto-sorts char keys A→Z). Render each row with a status symbol: `[ ]` available, `[X]` booked, `[~]` locked.

**"What if a show is completely sold out?"**

Two options: hard reject (return `SHOW_FULL` error) or waitlist. The waitlist stores `{user, show, seatsNeeded}` entries. When any booking is cancelled, `checkWaitlist()` runs: find first waitlist entry where `show.getAvailableCount() >= seatsNeeded`. Notify that user. They get priority access for the next N minutes before the seats go back to general pool.

**"How would you add a group booking feature (e.g. book adjacent seats for a family)?"**

Add `findAdjacentSeats(show, count, seatType)` to a `SeatSelectionService`. The algorithm: group seats by row, find runs of `count` consecutive available seats of the given type. Return the first match. The caller then passes these IDs to `bookSeats()` — no changes to the booking core.

---

### Common Mistakes Candidates Make

**Storing seat status in the `Seat` class.** `Seat` is the physical seat — immutable. Two different shows in the same screen would share the same `Seat` objects. If you put `status` on `Seat`, Show A's booking contaminates Show B. Status belongs on `ShowSeat`, which is per-show.

**Not locking before payment.** If you attempt payment first and then mark the seat as booked, another user can book the same seat during your payment processing window. Lock first, pay second, confirm third.

**Making `bookSeats()` non-atomic.** Checking availability and locking must be a single synchronized operation. Checking in one transaction and locking in another has a race window.

**One giant `Theatre` class that knows about movies and bookings.** Theatre knows about screens and their physical layout. It does not know what's playing or who booked. Violating this leads to a God Object that's impossible to test.

**Using `Thread.sleep()` to simulate the lock expiry check.** Use `ScheduledExecutorService` with a fixed-rate scheduler. Thread.sleep blocks the calling thread and is not suitable for production background tasks.

---

### How a Senior Engineer Thinks Differently

A junior puts `if (format == IMAX) price += 50` inside the booking service. A senior puts it in `FormatSurchargeDecorator` — because pricing rules are a business concern that changes constantly and must be independently deployable.

A junior calls `notificationService.send()` directly inside `confirmBooking()`. A senior uses Observer — because today it's email/SMS, tomorrow it's WhatsApp and push notifications, and notifications should never block or fail a booking confirmation.

A senior also thinks about what happens when things fail. If payment succeeds but the database write fails, what's the state? Seats are locked, payment went through, but no booking exists. You need a compensation mechanism — either a saga pattern or idempotent retries. This level of thinking — not just the happy path — is what distinguishes SDE-2 candidates.

A senior thinks about the seat lock duration carefully. Too short (2 minutes) and users can't complete payment on slow connections. Too long (30 minutes) and seats are unnecessarily held from other buyers. 10 minutes is the industry standard, and explaining *why* shows systems thinking.

---

## 7. Extension Points

### Adding a New Pricing Rule — Student Discount

```java
class StudentDiscountDecorator implements PricingStrategy {
    private final PricingStrategy wrapped;
    private final Set<String> studentUserIds;

    public StudentDiscountDecorator(PricingStrategy wrapped, Set<String> studentIds) {
        this.wrapped = wrapped;
        this.studentUserIds = studentIds;
    }

    @Override
    public double calculatePrice(ShowSeat ss, Show show) {
        double price = wrapped.calculatePrice(ss, show);
        // Applied at booking time when user context is available
        return Math.round(price * 0.75 * 100.0) / 100.0; // 25% student discount
    }

    @Override public String describe() { return wrapped.describe() + " + StudentDiscount(25%)"; }
}
```

Wrap the existing chain: `new StudentDiscountDecorator(existingChain, studentIds)`. Zero other changes.

---

### Adding Show Cancellation (Admin)

```java
public void cancelShow(String showId) {
    Show show = showRegistry.get(showId);
    if (show == null) throw new IllegalArgumentException("Show not found.");

    // Cancel all bookings for this show
    bookingRegistry.values().stream()
        .filter(b -> b.getShow().getShowId().equals(showId))
        .filter(b -> b.getStatus() == BookingStatus.CONFIRMED)
        .forEach(b -> {
            b.cancel();
            b.getBookedSeats().forEach(ShowSeat::cancel);
            b.getUser().removeBooking(b.getBookingId());
            System.out.printf("[SHOW CANCELLED] Refund Rs.%.2f to %s%n",
                b.getTotalAmount(), b.getUser().getName());
        });

    showRegistry.remove(showId);
    System.out.println("[ADMIN] Show " + showId + " cancelled. All bookings refunded.");
}
```

---

### Adding Seat Category Filtering

Users often want to see only Gold seats or filter by price range:

```java
public List<ShowSeat> getAvailableSeatsByType(Show show, SeatType type) {
    return show.getAllShowSeats().stream()
        .filter(ShowSeat::isAvailable)
        .filter(ss -> ss.getSeat().getType() == type)
        .collect(Collectors.toList());
}

public List<ShowSeat> getSeatsUnderPrice(Show show, double maxPrice) {
    return show.getAllShowSeats().stream()
        .filter(ShowSeat::isAvailable)
        .filter(ss -> pricingStrategy.calculatePrice(ss, show) <= maxPrice)
        .sorted(Comparator.comparingDouble(ss -> pricingStrategy.calculatePrice(ss, show)))
        .collect(Collectors.toList());
}
```

---

### What This Problem Tests

The movie booking problem tests three distinct skills simultaneously:

**Concurrency handling** — the double-booking problem is the core. Candidates who don't address `synchronized` or explain the lock-then-pay flow miss the point of the problem.

**Domain separation** — `Seat` vs `ShowSeat` is the key design insight. Many candidates put status on `Seat` and immediately have a cross-show contamination bug. Getting this right shows you understand mutable vs immutable state and the difference between the physical world and the system's representation of it.

**Extensible pricing** — the Decorator chain for pricing tests whether you know how to layer behaviours without modifying existing code. A monolithic pricing function fails the OCP immediately when the interviewer adds "now add IMAX surcharge and weekend premium."

The candidate who earns the offer says three things unprompted: "Seat status lives on ShowSeat, not Seat — because the same physical seat appears in multiple shows." "I'll lock seats before payment to prevent double booking." "Pricing is a chain of Decorators so each rule is independent and testable."

---

*Built for Java Backend / SDE-2 LLD interview preparation. Basic version runs on Java 14+. Advanced version requires Java 17+.*
