import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;
import java.util.*;

/**
 * TravelAgencyApp.java
 * Single-file console application implementing the Travel Agency system.
 *
 * Run:
 * javac TravelAgencyApp.java
 * java TravelAgencyApp
 */
public class TravelAgencyApp {
    private static final Scanner scanner = new Scanner(System.in);
    private static final Map<String, TourPackage> packages = new HashMap<>();
    private static final Map<String, Customer> customers = new HashMap<>();
    private static final Map<String, Booking> bookings = new HashMap<>();
    private static final DateTimeFormatter DF = DateTimeFormatter.ofPattern("yyyy-MM-dd");

    public static void main(String[] args) {
        seedDemoData(); // optional demo data
        while (true) {
            showMenu();
            String choice = scanner.nextLine().trim();
            switch (choice) {
                case "1": addTourPackage(); break;
                case "2": addItineraryItem(); break;
                case "3": addCustomer(); break;
                case "4": createBooking(); break;
                case "5": recordPayment(); break;
                case "6": cancelBooking(); break;
                case "7": displayPackages(); break;
                case "8": exitApp(); return;
                default:
                    System.out.println("Invalid choice. Enter 1-8.");
            }
        }
    }

    private static void showMenu() {
        System.out.println("\n=== Travel Agency System ===");
        System.out.println("1. Add Tour Package");
        System.out.println("2. Add Itinerary Item");
        System.out.println("3. Add Customer");
        System.out.println("4. Create Booking");
        System.out.println("5. Record Payment");
        System.out.println("6. Cancel Booking");
        System.out.println("7. Display Packages & Availability");
        System.out.println("8. Exit");
        System.out.print("Choose: ");
    }

    // ---------- Menu actions ----------
    private static void addTourPackage() {
        System.out.print("Package name: ");
        String name = readNonEmpty();
        System.out.print("Price per seat (numeric): ");
        double price = readPositiveDouble();
        System.out.print("Total seats (integer): ");
        int seats = readPositiveInt();
        String id = "TP" + (packages.size() + 1);
        TourPackage pkg = new TourPackage(id, name, price, seats);
        packages.put(id, pkg);
        System.out.println("Added package: " + pkg);
    }

    private static void addItineraryItem() {
        if (packages.isEmpty()) {
            System.out.println("No packages exist. Add package first.");
            return;
        }
        displayPackagesSimple();
        System.out.print("Select package ID to add itinerary to: ");
        String pid = scanner.nextLine().trim();
        TourPackage pkg = packages.get(pid);
        if (pkg == null) {
            System.out.println("Package not found.");
            return;
        }
        System.out.print("Day number (1...): ");
        int day = readPositiveInt();
        System.out.print("Location: ");
        String loc = readNonEmpty();
        System.out.print("Description: ");
        String desc = readNonEmpty();
        ItineraryItem it = new ItineraryItem(day, loc, desc);
        pkg.addItineraryItem(it);
        System.out.println("Itinerary added to " + pkg.getName());
    }

    private static void addCustomer() {
        System.out.print("Customer name: ");
        String name = readNonEmpty();
        System.out.print("Phone: ");
        String phone = readNonEmpty();
        System.out.print("Email: ");
        String email = readNonEmpty();
        String id = "C" + (customers.size() + 1);
        Customer c = new Customer(id, name, phone, email);
        customers.put(id, c);
        System.out.println("Added customer: " + c);
    }

    private static void createBooking() {
        if (packages.isEmpty()) {
            System.out.println("No packages exist. Add package first.");
            return;
        }
        if (customers.isEmpty()) {
            System.out.println("No customers exist. Add customer first.");
            return;
        }
        displayPackagesSimple();
        System.out.print("Enter package ID to book: ");
        String pid = scanner.nextLine().trim();
        TourPackage pkg = packages.get(pid);
        if (pkg == null) {
            System.out.println("Package not found.");
            return;
        }
        System.out.print("Enter customer ID: ");
        String cid = scanner.nextLine().trim();
        Customer cust = customers.get(cid);
        if (cust == null) {
            System.out.println("Customer not found.");
            return;
        }
        System.out.print("Start date (yyyy-MM-dd): ");
        LocalDate start;
        try {
            start = LocalDate.parse(scanner.nextLine().trim(), DF);
        } catch (Exception e) {
            System.out.println("Invalid date format.");
            return;
        }
        System.out.print("Number of seats to book: ");
        int seats = readPositiveInt();
        if (seats > pkg.getSeatsAvailable()) {
            System.out.println("Not enough seats available. Available: " + pkg.getSeatsAvailable());
            return;
        }

        List<Traveler> travelers = new ArrayList<>();
        for (int i = 0; i < seats; i++) {
            System.out.println("Traveler " + (i+1) + " details:");
            System.out.print("  Name: ");
            String tname = readNonEmpty();
            System.out.print("  Age: ");
            int age = readPositiveInt();
            String tid = "T" + (new Random().nextInt(9000) + 1000);
            Traveler t = new Traveler(tid, tname, "", "", age);
            travelers.add(t);
        }

        String bid = "B" + (bookings.size() + 1);
        double total = seats * pkg.getPricePerSeat();
        Booking booking = new Booking(bid, cust, pkg, travelers, seats, total, start);
        bookings.put(bid, booking);

        // Reserve seats temporarily: follow business rule "Bookings can be confirmed only if seats are available"
        // We'll reduce seats only upon confirmation (payment). To show that seats were held, we can reduce on PENDING or reserve.
        // For simplicity we will mark seats as reserved immediately to prevent overbooking.
        pkg.reserveSeats(seats);

        System.out.println("\nBooking created with status PENDING. Booking ID: " + bid);
        System.out.println("Total amount: " + String.format("%.2f", total));
        System.out.println("Please record payment to confirm booking.");
    }

    private static void recordPayment() {
        if (bookings.isEmpty()) {
            System.out.println("No bookings present.");
            return;
        }
        displayBookingsSummary();
        System.out.print("Enter Booking ID to record payment for: ");
        String bid = scanner.nextLine().trim();
        Booking booking = bookings.get(bid);
        if (booking == null) {
            System.out.println("Booking not found.");
            return;
        }
        if (booking.getStatus() == BookingStatus.CANCELLED) {
            System.out.println("This booking is cancelled. Cannot accept payments.");
            return;
        }
        if (booking.getStatus() == BookingStatus.CONFIRMED) {
            System.out.println("Already confirmed/paid.");
            return;
        }
        System.out.print("Payment method (1=Card, 2=Cash): ");
        String m = scanner.nextLine().trim();
        double amountDue = booking.getTotalAmount();
        System.out.println("Amount due: " + String.format("%.2f", amountDue));
        System.out.print("Enter amount tendered: ");
        double tendered = readPositiveDouble();
        if (Math.abs(tendered - amountDue) > 0.01) {
            System.out.println("Payment must equal the due amount to finalize booking.");
            System.out.println("If you accept partial payments, change logic accordingly. For now, payment must equal total.");
            return;
        }
        Payment payment;
        if (m.equals("1")) {
            System.out.print("Card number (digits): ");
            String card = scanner.nextLine().trim();
            if (card.length() < 12) {
                System.out.println("Invalid card number.");
                return;
            }
            payment = new CardPayment(UUID.randomUUID().toString(), tendered, LocalDate.now(), card);
        } else {
            payment = new CashPayment(UUID.randomUUID().toString(), tendered, LocalDate.now());
        }
        booking.setPayment(payment);
        booking.confirm();
        System.out.println("\n---- Payment Receipt ----");
        System.out.println(payment);
        System.out.println("Booking confirmed! Booking ID: " + booking.getBookingId());
        System.out.println("Seats remaining for package " + booking.getTourPackage().getName() + ": " +
                booking.getTourPackage().getSeatsAvailable());
    }

    private static void cancelBooking() {
        if (bookings.isEmpty()) {
            System.out.println("No bookings present.");
            return;
        }
        displayBookingsSummary();
        System.out.print("Enter Booking ID to cancel: ");
        String bid = scanner.nextLine().trim();
        Booking booking = bookings.get(bid);
        if (booking == null) {
            System.out.println("Booking not found.");
            return;
        }
        if (booking.getStatus() == BookingStatus.CANCELLED) {
            System.out.println("Booking already cancelled.");
            return;
        }

        System.out.print("Cancellation date (yyyy-MM-dd) or press enter for today: ");
        String line = scanner.nextLine().trim();
        LocalDate cancelDate = line.isEmpty() ? LocalDate.now() : LocalDate.parse(line, DF);

        Cancellation c = Cancellation.createForBooking(booking, cancelDate);
        // Apply cancellation: restore seats and update booking status
        booking.cancel();
        booking.getTourPackage().releaseSeats(booking.getSeatsBooked());

        System.out.println("\n---- Cancellation Summary ----");
        System.out.println("Booking ID: " + booking.getBookingId());
        System.out.println("Cancel date: " + cancelDate.format(DF));
        System.out.println("Seats cancelled: " + booking.getSeatsBooked());
        System.out.println("Cancellation fee: " + String.format("%.2f", c.getFee()));
        System.out.println("Refund amount: " + String.format("%.2f", c.getRefund()));
        System.out.println("Updated seats available for package '" + booking.getTourPackage().getName() + "': " +
                booking.getTourPackage().getSeatsAvailable());
    }

    private static void displayPackages() {
        if (packages.isEmpty()) {
            System.out.println("No packages.");
            return;
        }
        for (TourPackage tp : packages.values()) {
            System.out.println(tp.detailedString());
        }
    }

    private static void exitApp() {
        System.out.println("Exiting. Goodbye!");
    }

    // ---------- Utilities and small UI helpers ----------
    private static String readNonEmpty() {
        while (true) {
            String s = scanner.nextLine().trim();
            if (!s.isEmpty()) return s;
            System.out.print("Input cannot be empty. Try again: ");
        }
    }

    private static int readPositiveInt() {
        while (true) {
            String s = scanner.nextLine().trim();
            try {
                int v = Integer.parseInt(s);
                if (v > 0) return v;
            } catch (Exception ignored) {}
            System.out.print("Enter a positive integer: ");
        }
    }

    private static double readPositiveDouble() {
        while (true) {
            String s = scanner.nextLine().trim();
            try {
                double v = Double.parseDouble(s);
                if (v > 0) return v;
            } catch (Exception ignored) {}
            System.out.print("Enter a positive number: ");
        }
    }

    private static void displayPackagesSimple() {
        System.out.println("Available packages:");
        for (TourPackage tp : packages.values()) {
            System.out.printf("%s : %s (Seats available: %d, Price: %.2f)\n",
                    tp.getPackageId(), tp.getName(), tp.getSeatsAvailable(), tp.getPricePerSeat());
        }
    }

    private static void displayBookingsSummary() {
        System.out.println("Bookings:");
        for (Booking b : bookings.values()) {
            System.out.printf("%s : Package=%s, Customer=%s, Seats=%d, Status=%s, Start=%s\n",
                    b.getBookingId(),
                    b.getTourPackage().getName(),
                    b.getCustomer().getName(),
                    b.getSeatsBooked(),
                    b.getStatus(),
                    b.getStartDate().format(DF));
        }
    }

    // ---------- Demo data ----------
    private static void seedDemoData() {
        TourPackage p1 = new TourPackage("TP1", "Kerala Backwaters", 15000, 10);
        p1.addItineraryItem(new ItineraryItem(1, "Kochi", "Arrive and local sightseeing"));
        p1.addItineraryItem(new ItineraryItem(2, "Alleppey", "Houseboat cruise"));
        packages.put(p1.getPackageId(), p1);

        TourPackage p2 = new TourPackage("TP2", "Golden Triangle", 12000, 15);
        p2.addItineraryItem(new ItineraryItem(1, "Delhi", "Sightseeing"));
        p2.addItineraryItem(new ItineraryItem(2, "Agra", "Taj Mahal"));
        p2.addItineraryItem(new ItineraryItem(3, "Jaipur", "Palaces"));
        packages.put(p2.getPackageId(), p2);

        Customer c1 = new Customer("C1", "Asha Sharma", "9876543210", "asha@example.com");
        customers.put(c1.getCustomerId(), c1);
    }
}

/* ========= Domain classes ========= */

/* Base Person for inheritance demonstration */
class Person {
    private String name;
    private String phone;
    private String email;

    public Person(String name, String phone, String email) {
        setName(name); setPhone(phone); setEmail(email);
    }

    // Encapsulation: getters & setters with basic validation
    public String getName() { return name; }
    public void setName(String name) {
        if (name == null || name.trim().isEmpty()) throw new IllegalArgumentException("Name required");
        this.name = name.trim();
    }
    public String getPhone() { return phone; }
    public void setPhone(String phone) {
        this.phone = (phone == null ? "" : phone.trim());
    }
    public String getEmail() { return email; }
    public void setEmail(String email) {
        this.email = (email == null ? "" : email.trim());
    }
}

/* Customer */
class Customer extends Person {
    private final String customerId;
    public Customer(String customerId, String name, String phone, String email) {
        super(name, phone, email);
        this.customerId = customerId;
    }
    public String getCustomerId() { return customerId; }
    @Override
    public String toString() {
        return String.format("%s (%s)", getName(), customerId);
    }
}

/* Traveler extends Person */
class Traveler extends Person {
    private final String travelerId;
    private int age;
    public Traveler(String travelerId, String name, String phone, String email, int age) {
        super(name, phone, email);
        this.travelerId = travelerId;
        this.age = age;
    }
    public String getTravelerId() { return travelerId; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    @Override public String toString() { return getName() + " (" + age + ")"; }
}

/* Itinerary item: belongs to a TourPackage (aggregation) */
class ItineraryItem {
    private final int day;
    private final String location;
    private final String description;
    public ItineraryItem(int day, String location, String description) {
        this.day = day;
        this.location = location;
        this.description = description;
    }
    public int getDay() { return day; }
    public String getLocation() { return location; }
    public String getDescription() { return description; }
    @Override
    public String toString() {
        return String.format("Day %d: %s - %s", day, location, description);
    }
}

/* TourPackage */
class TourPackage {
    private final String packageId;
    private final String name;
    private final double pricePerSeat;
    private final int totalSeats;
    private int seatsAvailable;
    private final List<ItineraryItem> itinerary = new ArrayList<>();

    public TourPackage(String packageId, String name, double pricePerSeat, int totalSeats) {
        this.packageId = packageId;
        this.name = name;
        this.pricePerSeat = pricePerSeat;
        this.totalSeats = totalSeats;
        this.seatsAvailable = totalSeats;
    }

    // Encapsulation: getters
    public String getPackageId() { return packageId; }
    public String getName() { return name; }
    public double getPricePerSeat() { return pricePerSeat; }
    public int getTotalSeats() { return totalSeats; }
    public int getSeatsAvailable() { return seatsAvailable; }

    public void addItineraryItem(ItineraryItem it) {
        itinerary.add(it);
        itinerary.sort(Comparator.comparingInt(ItineraryItem::getDay));
    }

    // Reserve and release seats
    public boolean reserveSeats(int n) {
        if (n <= 0 || n > seatsAvailable) return false;
        seatsAvailable -= n;
        return true;
    }

    public void releaseSeats(int n) {
        if (n <= 0) return;
        seatsAvailable += n;
        if (seatsAvailable > totalSeats) seatsAvailable = totalSeats;
    }

    @Override
    public String toString() {
        return String.format("%s (%s) - Price: %.2f Seats available: %d",
                packageId, name, pricePerSeat, seatsAvailable);
    }

    public String detailedString() {
        StringBuilder sb = new StringBuilder();
        sb.append(toString()).append("\nItinerary:\n");
        for (ItineraryItem it : itinerary) {
            sb.append("  ").append(it).append("\n");
        }
        return sb.toString();
    }
}

/* BookingStatus enum */
enum BookingStatus { PENDING, CONFIRMED, CANCELLED }

/* Booking */
class Booking {
    private final String bookingId;
    private final Customer customer;
    private final TourPackage tourPackage;
    private final List<Traveler> travelers;
    private final int seatsBooked;
    private final double totalAmount;
    private BookingStatus status;
    private Payment payment;
    private final LocalDate startDate;

    public Booking(String bookingId, Customer customer, TourPackage tourPackage,
                   List<Traveler> travelers, int seatsBooked, double totalAmount, LocalDate startDate) {
        this.bookingId = bookingId;
        this.customer = customer;
        this.tourPackage = tourPackage;
        this.travelers = new ArrayList<>(travelers);
        this.seatsBooked = seatsBooked;
        this.totalAmount = totalAmount;
        this.status = BookingStatus.PENDING;
        this.startDate = startDate;
    }

    public String getBookingId() { return bookingId; }
    public Customer getCustomer() { return customer; }
    public TourPackage getTourPackage() { return tourPackage; }
    public List<Traveler> getTravelers() { return Collections.unmodifiableList(travelers); }
    public int getSeatsBooked() { return seatsBooked; }
    public double getTotalAmount() { return totalAmount; }
    public BookingStatus getStatus() { return status; }
    public Payment getPayment() { return payment; }
    public LocalDate getStartDate() { return startDate; }

    public void setPayment(Payment p) { this.payment = p; }
    public void confirm() {
        if (payment == null) throw new IllegalStateException("Payment required");
        // seats already reserved at booking creation; status now confirmed
        this.status = BookingStatus.CONFIRMED;
    }
    public void cancel() {
        this.status = BookingStatus.CANCELLED;
    }
}

/* Payment classes - demonstrates polymorphism */
abstract class Payment {
    private final String paymentId;
    private final double amount;
    private final LocalDate date;
    public Payment(String paymentId, double amount, LocalDate date) {
        this.paymentId = paymentId;
        this.amount = amount;
        this.date = date;
    }
    public String getPaymentId() { return paymentId; }
    public double getAmount() { return amount; }
    public LocalDate getDate() { return date; }
    public abstract String getDetails();

    @Override
    public String toString() {
        return String.format("Payment ID: %s\nAmount: %.2f\nDate: %s\nDetails: %s",
                paymentId, amount, date.toString(), getDetails());
    }
}

class CardPayment extends Payment {
    private final String cardNumber;
    public CardPayment(String paymentId, double amount, LocalDate date, String cardNumber) {
        super(paymentId, amount, date);
        this.cardNumber = cardNumber;
    }
    @Override
    public String getDetails() {
        String masked = cardNumber.length() > 4 ? "****" + cardNumber.substring(cardNumber.length()-4) : cardNumber;
        return "Card: " + masked;
    }
}

class CashPayment extends Payment {
    public CashPayment(String paymentId, double amount, LocalDate date) {
        super(paymentId, amount, date);
    }
    @Override
    public String getDetails() { return "Cash"; }
}

/* Cancellation handling */
class Cancellation {
    private final String cancellationId;
    private final Booking booking;
    private final LocalDate cancelDate;
    private final double fee;
    private final double refund;

    private Cancellation(String cancellationId, Booking booking, LocalDate cancelDate, double fee, double refund) {
        this.cancellationId = cancellationId;
        this.booking = booking;
        this.cancelDate = cancelDate;
        this.fee = fee;
        this.refund = refund;
    }

    public static Cancellation createForBooking(Booking b, LocalDate cancelDate) {
        // Policy example:
        // If canceled >30 days before start -> 10% fee
        // 15-30 days -> 25% fee
        // <15 days -> 50% fee
        long daysBefore = ChronoUnit.DAYS.between(cancelDate, b.getStartDate());
        double rate;
        if (daysBefore > 30) rate = 0.10;
        else if (daysBefore >= 15) rate = 0.25;
        else rate = 0.50;

        double fee = b.getTotalAmount() * rate;
        double refund = Math.max(0.0, b.getTotalAmount() - fee);

        return new Cancellation("CAN-" + UUID.randomUUID().toString().substring(0,6),
                b, cancelDate, fee, refund);
    }

    public String getCancellationId() { return cancellationId; }
    public Booking getBooking() { return booking; }
    public LocalDate getCancelDate() { return cancelDate; }
    public double getFee() { return fee; }
    public double getRefund() { return refund; }
}
