# DeviX-task2: Bike Showroom & Service Management System

A console-based Java application for managing bike inventory, sales, and post-sale
service tracking at a bike showroom. Built as Task 2 of the DeviX Solutions Java
internship.

## Features

- **Unique Bike ID** — every bike added to inventory gets an auto-generated ID
  (`BK0001`, `BK0002`, ...).
- **Inventory management** — add, update, remove, and search bikes by ID, model,
  or brand.
- **Customer registration** — register customers and search by ID or name.
- **Purchase workflow** — sell a bike to a customer, automatically decrement
  stock, and generate a printable invoice (also saved to `data/invoice_<ID>.txt`).
- **Service booking & tracking** — book a service against a Bike ID, track status
  (`PENDING` / `IN-PROGRESS` / `DONE`), and record the completion date and cost.
- **Service history** — view full service history filtered by Bike ID or by
  Customer ID.
- **Staff login & role-based access** — staff log in with a username/password;
  access to modules is restricted by role (`ADMIN`, `SALES`, `SERVICE`). `ADMIN`
  has access to everything.
- **Reports**
  - Monthly sales report (units sold + revenue for a given month/year)
  - Service due alerts (bookings still pending after N days)
  - Overall revenue summary (sales revenue + service revenue)

## Tech Stack

- **Java 17+** (standard library only — no external dependencies)
- Data is persisted to simple pipe-delimited text files under `data/`, so the
  project runs immediately with no database setup required.

## Project Structure

```
DeviX-task2/
├── src/
│   └── com/devix/showroom/
│       ├── Main.java                  # Console UI / entry point
│       ├── model/
│       │   ├── Bike.java
│       │   ├── Customer.java
│       │   ├── Staff.java
│       │   ├── ServiceRecord.java
│       │   └── Sale.java
│       ├── manager/
│       │   ├── InventoryManager.java  # Add/update/remove/search bikes
│       │   ├── CustomerManager.java   # Register/search customers
│       │   ├── StaffManager.java      # Login + role-based access
│       │   ├── SalesManager.java      # Purchase workflow + invoices
│       │   ├── ServiceManager.java    # Service booking + status tracking
│       │   └── ReportManager.java     # Sales / due-alert / revenue reports
│       └── util/
│           └── FileStore.java         # Flat-file persistence + ID generation
├── data/                               # Auto-created at runtime (bikes.txt, customers.txt, etc.)
└── README.md
```

## How to Build & Run

From the `DeviX-task2/` directory:

```bash
# Compile
mkdir -p bin
find src -name "*.java" > sources.txt
javac -d bin @sources.txt

# Run
java -cp bin com.devix.showroom.Main
```

On the very first run, no staff accounts exist yet, so a default admin account
is created automatically:

```
Username: admin
Password: admin123
```

Log in with this account first, then use **Staff Management → Register Staff**
to create additional `SALES` / `SERVICE` staff accounts as needed.

## Sample Workflow

1. Log in as `admin`.
2. **Inventory Management → Add Bike** to add a bike (auto-generates a Bike ID
   like `BK0001`).
3. **Customer Management → Register Customer** to add a customer (auto-generates
   a Customer ID like `CU0001`).
4. **Sales / Purchase → New Purchase**, enter the Bike ID and Customer ID — stock
   is reduced and an invoice is printed and saved.
5. **Service Booking & Tracking → Book Service**, enter the Bike ID, Customer ID,
   and issue description.
6. **Service Booking & Tracking → Update Status**, move it through
   `PENDING → IN-PROGRESS → DONE` (cost is captured when marked `DONE`).
7. **Reports → Revenue Summary** to see combined sales + service revenue.

## Data & Persistence

All data lives under `data/` as plain text files (`bikes.txt`, `customers.txt`,
`staff.txt`, `sales.txt`, `services.txt`) plus per-entity ID counters. This
directory is created automatically on first run and is safe to delete to reset
the system to a clean state.

## Role-Based Access

| Module              | ADMIN | SALES | SERVICE |
|---------------------|:-----:|:-----:|:-------:|
| Inventory           |   ✔   |   ✔   |         |
| Customers           |   ✔   |   ✔   |    ✔    |
| Sales / Purchase    |   ✔   |   ✔   |         |
| Service Booking     |   ✔   |       |    ✔    |
| Reports             |   ✔   |       |         |
| Staff Management    |   ✔   |       |         |

## Notes

- This project was built and compiled/tested locally against OpenJDK 21; it
  targets standard Java syntax so it will also build on JDK 17+.
- No external libraries or database server are required — everything runs
  out of the box.
