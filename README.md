# 🚗 Vehicle Rental System (VRS)
### A Complete Beginner's Guide to Understanding This Project

> **Who is this for?**
> This document is written for someone who has **never seen PHP, Laravel, or any web development** before.
> By the end of reading this, you will fully understand what this project does, how every piece works,
> and how to run it on your computer — no prior knowledge needed.

---

## 📋 Table of Contents

1. [What is this project?](#1-what-is-this-project)
2. [Technologies Used — Plain English Explanations](#2-technologies-used--plain-english-explanations)
3. [How to Install & Run the Project](#3-how-to-install--run-the-project)
4. [Project Folder Structure — Every File Explained](#4-project-folder-structure--every-file-explained)
5. [The Database — All Tables Explained](#5-the-database--all-tables-explained)
6. [All Pages in the Application](#6-all-pages-in-the-application)
7. [User Roles — Who Can Do What](#7-user-roles--who-can-do-what)
8. [How Booking Works — Step by Step](#8-how-booking-works--step-by-step)
9. [All Controllers — The Brain of the App](#9-all-controllers--the-brain-of-the-app)
10. [All Models — The Database Layer](#10-all-models--the-database-layer)
11. [Security Features](#11-security-features)
12. [Automated Tests](#12-automated-tests)
13. [Default Login Accounts](#13-default-login-accounts)
14. [Common Problems & Solutions](#14-common-problems--solutions)
15. [Full Dependency Versions](#15-full-dependency-versions)

---

## 1. What is this project?

The **Vehicle Rental System (VRS)** is a **website** where:

- A **customer** (regular person) can browse vehicles, book one for a set number of days, pay for it, and get an invoice (like a receipt).
- An **admin** (the business owner) can manage all vehicles, approve or reject booking requests, see reports on earnings, and manage customer accounts.

Think of it like a digital version of a car rental shop — everything that would normally be done on paper (writing down bookings, calculating prices, printing receipts) is done automatically by this website.

**What problem does it solve?**
- No more double-bookings (two people booking the same car on the same day)
- Automatic price calculation
- Automatic receipt/invoice generation
- Clear records of all rentals, payments, and customers

---

## 2. Technologies Used — Plain English Explanations

### 🐘 PHP (Version 8.5)
**PHP** is a programming language used to build websites. When you visit a webpage, your browser sends a request to a server. PHP runs on that server, does the logic (like checking a database), and sends back the HTML page you see.

> **Analogy:** PHP is like the chef in a restaurant kitchen. You (the browser) place an order. The chef (PHP) prepares it and sends it out.

- **Version used:** PHP 8.5.7
- **Why PHP?** It is the most widely used server-side language, powering over 77% of all websites.

---

### 🏗️ Laravel (Version 11 / Framework 13.x)
**Laravel** is a **framework** built on top of PHP. A framework is a collection of pre-built tools and rules that makes building websites faster and more organised.

> **Analogy:** If PHP is a bag of raw ingredients, Laravel is a professional kitchen already set up with all the equipment, recipes, and a trained sous-chef ready to help.

**What Laravel provides in this project:**
- **Routing** — decides which code to run when you visit a URL
- **Eloquent ORM** — lets us talk to the database using PHP code instead of raw SQL
- **Blade Templates** — lets us write HTML pages with dynamic PHP data mixed in
- **Authentication** — handles login, logout, and sessions
- **Validation** — checks that form data is correct before saving
- **Middleware** — runs checks before a page loads (e.g. "is this user logged in?")

- **Version:** Laravel Framework `^13.8` (Laravel 11 release line)

---

### 🗄️ MySQL (Version 8.x)
**MySQL** is a **database** — a place where all data is stored in organised tables (like spreadsheets).

> **Analogy:** MySQL is like a filing cabinet. Laravel puts papers in (saves data) and takes papers out (retrieves data).

This project stores: users, vehicles, bookings, payments, invoices, and reviews — all in MySQL.

- **Tool to view MySQL:** Use **phpMyAdmin** (built into Laragon) at `http://localhost/phpmyadmin`
- **Database name:** `vehicle_rental_system`

---

### 🎨 Blade Templates
**Blade** is Laravel's system for writing HTML pages. You write normal HTML, but you can also add PHP variables and logic using special `{{ }}` tags.

**Example:**
```
Hello, {{ $user->name }}!
```
This displays the logged-in user's name on the page.

---

### 💅 Vanilla CSS
All the styling (colours, layouts, fonts, animations) is written in **plain CSS** — no external libraries like Bootstrap or Tailwind were used. This gives full control over the dark-theme design.

---

### 🧪 PHPUnit (Version 12.5)
**PHPUnit** is a tool for automatically testing the code. Instead of manually clicking through the website to check everything works, PHPUnit runs tests automatically. This project has **20 automated tests** covering all major features.

---

### ⚗️ Eloquent ORM
**ORM** stands for Object-Relational Mapper. It lets you interact with the database using PHP objects instead of writing raw SQL queries.

**Without Eloquent (raw SQL):**
```sql
SELECT * FROM bookings WHERE user_id = 5;
```

**With Eloquent (PHP code):**
```php
Booking::where('user_id', 5)->get();
```
Both do the same thing — Eloquent just makes it cleaner and safer.

---

### 🔄 Vite (Asset Bundler)
**Vite** bundles the CSS and JavaScript files for the browser. It compiles them into optimised files in the `public/` folder.
Config file: `vite.config.js`

---

## 3. How to Install & Run the Project

Follow these steps **exactly** in order.

### Step 1 — Prerequisites
Make sure you have these installed:
- **Laragon** (includes PHP, MySQL, Apache) — [laragon.org](https://laragon.org)
- **Composer** — PHP package manager — [getcomposer.org](https://getcomposer.org)
- **Node.js** — for JavaScript tools — [nodejs.org](https://nodejs.org)

### Step 2 — Place the Project Files
```
C:\laragon\www\Vehicle-Rental-System\
```

### Step 3 — Install PHP Dependencies
```bash
composer install
```
> Downloads all PHP packages listed in `composer.json` into the `vendor/` folder.

### Step 4 — Create the Environment File
```bash
copy .env.example .env
php artisan key:generate
```
> `.env` is a settings file. `key:generate` creates a secret security key.

### Step 5 — Configure the Database
Open `.env` and check these lines:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=vehicle_rental_system
DB_USERNAME=root
DB_PASSWORD=
```

### Step 6 — Create the Database
```bash
mysql -uroot -e "CREATE DATABASE vehicle_rental_system;"
```

### Step 7 — Run Migrations and Seed Data
```bash
php artisan migrate:fresh --seed
```
> **migrate** = creates all database tables
> **--seed** = fills tables with sample data (60 vehicles, 2 users, 6 categories)

### Step 8 — Link Storage (for uploaded images)
```bash
php artisan storage:link
```

### Step 9 — Start the Server
```bash
php artisan serve
```
> Open **http://127.0.0.1:8000** in your browser.

---

## 4. Project Folder Structure — Every File Explained

```
Vehicle-Rental-System/
|
+-- app/                           <- PHP application code
|   +-- Http/
|   |   +-- Controllers/           <- The "brain" - handles requests and responses
|   |   |   +-- AdminController.php       <- All admin actions
|   |   |   +-- AuthController.php        <- Login, logout, register
|   |   |   +-- Controller.php            <- Base controller (empty skeleton)
|   |   |   +-- CustomerController.php    <- All customer actions
|   |   |   +-- HomeController.php        <- Public homepage and vehicle detail
|   |   +-- Middleware/            <- Security gatekeepers
|   |       +-- AdminMiddleware.php       <- Blocks non-admins from /admin pages
|   |       +-- CustomerMiddleware.php    <- Blocks non-customers + blocked users
|   +-- Models/                    <- PHP classes representing database tables
|   |   +-- Booking.php            <- Represents the bookings table
|   |   +-- Category.php           <- Represents the categories table
|   |   +-- Invoice.php            <- Represents the invoices table
|   |   +-- Payment.php            <- Represents the payments table
|   |   +-- Review.php             <- Represents the reviews table
|   |   +-- User.php               <- Represents the users table
|   |   +-- Vehicle.php            <- Represents the vehicles table
|   +-- Providers/
|       +-- AppServiceProvider.php <- App startup configuration
|
+-- database/
|   +-- migrations/                <- Instructions to create database tables
|   |   +-- ..._create_users_table.php
|   |   +-- ..._create_categories_table.php
|   |   +-- ..._create_vehicles_table.php
|   |   +-- ..._create_bookings_table.php
|   |   +-- ..._create_payments_table.php
|   |   +-- ..._create_invoices_table.php
|   |   +-- ..._create_reviews_table.php
|   +-- seeders/
|       +-- DatabaseSeeder.php     <- Fills DB with 60 sample vehicles and 2 users
|
+-- resources/
|   +-- views/                     <- HTML pages (Blade templates)
|       +-- layouts/               <- Shared page wrappers (header, footer, nav)
|       +-- auth/
|       |   +-- login.blade.php         <- Login page
|       |   +-- register.blade.php      <- Registration page
|       +-- home.blade.php              <- Public homepage / vehicle listing
|       +-- vehicle-details.blade.php   <- Single vehicle detail page
|       +-- invoice.blade.php           <- Printable invoice/receipt page
|       +-- about.blade.php             <- About Us page
|       +-- contact.blade.php           <- Contact page
|       +-- privacy.blade.php           <- Privacy Policy page
|       +-- admin/
|       |   +-- dashboard.blade.php     <- Admin home with live stats
|       |   +-- reports.blade.php       <- Earnings and analytics charts
|       |   +-- customers.blade.php     <- List of all customers
|       |   +-- profile.blade.php       <- Admin profile settings
|       |   +-- bookings/
|       |   |   +-- index.blade.php     <- All bookings list with filters
|       |   +-- categories/
|       |   |   +-- index.blade.php     <- Manage vehicle categories
|       |   +-- vehicles/
|       |       +-- index.blade.php     <- All vehicles list
|       |       +-- create.blade.php    <- Add new vehicle form
|       |       +-- edit.blade.php      <- Edit vehicle form
|       +-- customer/
|           +-- dashboard.blade.php     <- Customer bookings overview
|           +-- payment.blade.php       <- Payment form
|           +-- messages.blade.php      <- Notification feed
|           +-- profile.blade.php       <- Customer profile settings
|
+-- routes/
|   +-- web.php                    <- ALL URL routes defined here
|
+-- public/                        <- Files the browser can directly access
|   +-- index.php                  <- Entry point - every request starts here
|   +-- css/                       <- Compiled CSS stylesheets
|   +-- images/                    <- Uploaded vehicle photos
|
+-- tests/
|   +-- Feature/
|       +-- VehicleRentalTest.php  <- 20 automated tests
|
+-- .env                           <- Secret settings (DB password, app key)
+-- .env.example                   <- Template for .env (safe to share)
+-- composer.json                  <- List of PHP packages needed
+-- package.json                   <- List of JavaScript packages needed
+-- phpunit.xml                    <- Test configuration
+-- vite.config.js                 <- Asset bundler configuration
+-- artisan                        <- Laravel command-line tool
```

---

## 5. The Database — All Tables Explained

The database is called `vehicle_rental_system`. It has **7 tables**:

---

### Table: users
Stores everyone who has an account — both admins and customers.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID (auto-increments: 1, 2, 3...) |
| name | text | Full name e.g. "John Smith" |
| email | text | Email address (must be unique) |
| password | text | Hashed (encrypted) password — never plain text |
| role | text | Either `admin` or `customer` |
| phone | text | Phone number |
| license_no | text | Driver's license number (customers only) |
| status | text | Either `active` or `blocked` |
| created_at | datetime | When the account was created |

---

### Table: categories
The types/categories of vehicles available.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| name | text | Category name e.g. "SUV", "Sedan", "Off-Road" |
| description | text | Short description of the category |

**Default categories seeded:**

| # | Name | Description |
|---|---|---|
| 1 | SUV | Sport Utility Vehicles, perfect for family trips and rugged terrains |
| 2 | Sedan | Premium comfort and fuel efficiency for city driving |
| 3 | Off-Road | Designed for rough terrains, climbing, and adventurous tracks |
| 4 | Pickup | Light-duty trucks with open cargo areas, great for hauling |
| 5 | Lorry | Heavy-duty trucks and transport lorries for commercial transit |
| 6 | Van | Spacious vehicles for transporting cargo or large groups |

---

### Table: vehicles
All the rentable vehicles in the fleet.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| category_id | number | Links to categories.id |
| name | text | Vehicle name e.g. "Toyota Land Cruiser" |
| brand | text | Brand name e.g. "Toyota" |
| price_per_day | decimal | Rental price per day e.g. 150.00 |
| status | text | available, rented, or maintenance |
| image | text | Filename of the uploaded photo |
| description | text | Description of the vehicle |

60 vehicles are pre-loaded when you run `migrate:fresh --seed` — 10 per category.

---

### Table: bookings
Every rental booking request ever made.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| user_id | number | Which customer made this booking |
| vehicle_id | number | Which vehicle is being booked |
| start_date | date | First day of rental e.g. 2026-07-10 |
| end_date | date | Last day of rental e.g. 2026-07-15 |
| total_price | decimal | Price = days x price_per_day (auto-calculated) |
| status | text | See booking status flow below |
| rejection_reason | text | Admin's reason if rejected (optional) |

**Booking Status Values:**

| Status | Meaning |
|---|---|
| pending | Customer submitted, waiting for admin review |
| approved | Admin approved, waiting for customer to pay |
| ongoing | Customer paid, rental is currently active |
| completed | Admin marked as returned, vehicle available again |
| cancelled | Customer cancelled before rental started |
| rejected | Admin declined the request |

---

### Table: payments
Records of all payments made for bookings.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| booking_id | number | Which booking this pays for |
| amount | decimal | Amount paid |
| method | text | cash, card, or bank_transfer |
| status | text | paid or unpaid |
| paid_at | datetime | When payment was made |

---

### Table: invoices
Auto-generated receipts for each completed payment.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| booking_id | number | Which booking this invoice is for |
| invoice_number | text | Unique reference like INV-5E3F2A1B |
| issued_at | datetime | When the invoice was created |
| total_amount | decimal | Total amount on the invoice |

---

### Table: reviews
Customer ratings and comments left after completing a rental.

| Column | Type | What it stores |
|---|---|---|
| id | number | Unique ID |
| user_id | number | Which customer wrote this review |
| vehicle_id | number | Which vehicle is being reviewed |
| rating | number | Star rating from 1 (worst) to 5 (best) |
| comment | text | Written comment (optional) |

> NOTE: A customer can only review a vehicle AFTER their rental status is "completed".
> Maximum one review per customer per vehicle.

---

### How Tables Relate to Each Other

```
categories ----< vehicles ----< bookings >---- users
                                    |
                                payments
                                    |
                                invoices

        users ----< reviews >---- vehicles
```

- One category has many vehicles
- One vehicle has many bookings (across different time periods)
- One user (customer) has many bookings
- One booking has one payment
- One booking has one invoice
- One user can review many vehicles (one review per vehicle)

---

## 6. All Pages in the Application

### Public Pages (Anyone can visit — no login needed)

| URL | Page File | What you see |
|---|---|---|
| / | home.blade.php | All 60 vehicles, 9 per page, with category filter |
| /vehicles/{id} | vehicle-details.blade.php | Vehicle photo, price, description, booking form, reviews |
| /about | about.blade.php | About the company |
| /contact | contact.blade.php | Contact information |
| /privacy | privacy.blade.php | Privacy policy |
| /register | auth/register.blade.php | Create a new customer account |
| /login | auth/login.blade.php | Login form for all users |

---

### Customer Pages (Must be logged in as a customer)

| URL | Page File | What you see |
|---|---|---|
| /customer/dashboard | customer/dashboard.blade.php | All your bookings, statuses, Pay/Cancel buttons |
| /customer/payment/{id} | customer/payment.blade.php | Payment form — Cash / Card / Bank Transfer |
| /customer/invoice/{id} | invoice.blade.php | Printable invoice/receipt |
| /customer/messages | customer/messages.blade.php | Notification feed of booking status changes |
| /customer/profile | customer/profile.blade.php | Edit your name, phone, license number, password |

---

### Admin Pages (Must be logged in as admin)

| URL | Page File | What you see |
|---|---|---|
| /admin/dashboard | admin/dashboard.blade.php | Live stats: earnings, active rentals, pending count |
| /admin/vehicles | admin/vehicles/index.blade.php | All vehicles with Edit/Delete buttons |
| /admin/vehicles/create | admin/vehicles/create.blade.php | Add new vehicle + upload photo |
| /admin/vehicles/{id}/edit | admin/vehicles/edit.blade.php | Edit vehicle details |
| /admin/categories | admin/categories/index.blade.php | Manage the 6 vehicle categories |
| /admin/bookings | admin/bookings/index.blade.php | All bookings — Approve/Reject/Complete |
| /admin/customers | admin/customers.blade.php | All customers — Block or Activate |
| /admin/reports | admin/reports.blade.php | Monthly earnings, top 5 vehicles, booking charts |
| /admin/profile | admin/profile.blade.php | Edit admin name, email, password |

---

## 7. User Roles — Who Can Do What

### Customer

| Action | Allowed? |
|---|---|
| Browse all vehicles | YES |
| Submit a booking request | YES |
| Cancel their own pending/approved booking | YES |
| Pay for an approved booking | YES |
| View their own invoice | YES |
| Leave a review after completed rental | YES |
| View notification messages | YES |
| Access /admin/* pages | NO — redirected to login |
| Approve or reject bookings | NO |

### Admin

| Action | Allowed? |
|---|---|
| View admin dashboard with statistics | YES |
| Add / edit / delete vehicles | YES |
| Upload vehicle photos | YES |
| Approve or reject booking requests | YES |
| Mark ongoing rentals as completed | YES |
| Block or activate customer accounts | YES |
| View all reports and charts | YES |
| Access /customer/* pages | NO — redirected to login |

---

## 8. How Booking Works — Step by Step

```
Step 1:  Customer browses vehicles at "/"
          |
Step 2:  Customer clicks a vehicle -> opens "/vehicles/{id}"
          |
Step 3:  Customer selects start date and end date
         System checks: Is vehicle already booked on those dates?
          | If overlap -> Error: "Vehicle already booked for selected dates"
          | If free ->
Step 4:  Booking saved to database with status = "pending"
         Total price auto-calculated: (days) x (price_per_day)
          |
Step 5:  Admin logs in -> goes to "/admin/bookings"
         Sees the pending request with all details
          | Admin clicks Reject -> status = "rejected" (reason stored)
          | Admin clicks Approve ->
Step 6:  System checks AGAIN for overlap (race condition protection)
         If conflict found -> error, booking stays pending
         If clear -> status = "approved"
         All other pending bookings for same vehicle/dates -> auto-rejected
          |
Step 7:  Customer sees "Approved" on their dashboard
         Customer clicks "Pay Now" -> payment page opens
         Customer selects: Cash / Card / Bank Transfer
          |
Step 8:  Payment record created with status = "paid"
         Booking status -> "ongoing"
         Invoice auto-generated with unique number (INV-XXXXXXXX)
          |
Step 9:  Rental is active. Customer has the vehicle.
          |
Step 10: Admin marks booking as "completed" when vehicle is returned
         Vehicle status -> "available" (ready to be rented again)
          |
Step 11: Customer can now leave a 1-5 star review + written comment
```

---

## 9. All Controllers — The Brain of the App

Controllers are PHP files in `app/Http/Controllers/`. When you visit a URL or submit a form, Laravel runs the matching method in a controller.

---

### AuthController.php

| Method | What it does |
|---|---|
| showRegister() | Displays the registration form |
| register() | Validates and saves new customer account, logs them in |
| showLogin() | Displays the login form |
| login() | Checks email/password, detects blocked accounts, redirects correctly |
| logout() | Logs user out, clears session, redirects to login page |

---

### HomeController.php

| Method | What it does |
|---|---|
| index() | Shows homepage with all vehicles (9 per page), supports category filter |
| show(Vehicle $vehicle) | Shows single vehicle detail page with average rating and all reviews |

---

### CustomerController.php

| Method | What it does |
|---|---|
| dashboard() | Shows all of the customer's bookings, total spent, active rental count |
| storeBooking() | Validates dates, checks overlapping bookings, creates booking, calculates price |
| cancelBooking() | Cancels a booking (only if status is pending or approved) |
| showPayment() | Displays the payment form (only for approved bookings) |
| processPayment() | Records payment, transitions booking to "ongoing", auto-creates invoice |
| viewInvoice() | Displays the printable invoice/receipt |
| storeReview() | Saves a star rating and comment (only if rental is completed) |
| showProfile() | Displays the profile edit form |
| updateProfile() | Saves updated name, phone, license number, optional new password |
| messages() | Builds and shows the notification feed for all booking events |

---

### AdminController.php

| Method | What it does |
|---|---|
| dashboard() | Returns live stats: total earnings, vehicles, active rentals, pending count |
| vehiclesIndex() | Lists all vehicles with pagination (10 per page) |
| createVehicle() | Displays the add-vehicle form |
| storeVehicle() | Validates and saves new vehicle, handles image file upload |
| editVehicle() | Displays edit form pre-filled with the vehicle's current data |
| updateVehicle() | Saves changes, replaces old image if a new one is uploaded |
| deleteVehicle() | Deletes the vehicle record and removes its image from disk |
| categoriesIndex() | Lists all categories |
| storeCategory() | Saves a new category (name must be unique) |
| updateCategory() | Updates a category's name or description |
| deleteCategory() | Deletes a category |
| bookingsIndex() | Lists all bookings, supports filtering by status |
| approveBooking() | Guards against double-approve, checks for conflicts, approves, auto-rejects overlapping |
| rejectBooking() | Rejects a booking — mandatory reason required |
| completeBooking() | Marks rental completed, sets vehicle back to "available" |
| customersIndex() | Lists all customer accounts with pagination |
| toggleCustomerStatus() | Switches active <-> blocked (blocked users immediately ejected) |
| reports() | Fetches monthly earnings, top 5 rented vehicles, booking status distribution |
| showProfile() | Displays admin profile edit form |
| updateProfile() | Saves admin profile changes |

---

## 10. All Models — The Database Layer

Models are PHP classes in `app/Models/`. Each model represents one database table.

---

### User.php -> users table
```
isAdmin()     -> returns true if role is "admin"
isCustomer()  -> returns true if role is "customer"
bookings()    -> returns all bookings by this user
reviews()     -> returns all reviews by this user
Special: password is automatically bcrypt-hashed when saved
```

---

### Vehicle.php -> vehicles table
```
category()                   -> returns the Category this vehicle belongs to
bookings()                   -> returns all Bookings ever made for this vehicle
reviews()                    -> returns all Reviews for this vehicle
getAverageRatingAttribute()  -> calculates average star rating automatically
```

---

### Booking.php -> bookings table
```
user()     -> returns the User (customer) who made this booking
vehicle()  -> returns the Vehicle being booked
payment()  -> returns the Payment record for this booking
invoice()  -> returns the Invoice for this booking
Special: start_date and end_date are auto-cast to Carbon date objects
```

---

### Category.php -> categories table
```
vehicles() -> returns all Vehicles in this category
```

---

### Payment.php -> payments table
```
booking() -> links back to the Booking this payment covers
```

---

### Invoice.php -> invoices table
```
booking() -> links back to the Booking this invoice was generated for
```

---

### Review.php -> reviews table
```
user()    -> returns the User who wrote the review
vehicle() -> returns the Vehicle being reviewed
```

---

## 11. Security Features

### Password Hashing (bcrypt)
Passwords are never stored as plain text. When you register, your password is encrypted using bcrypt — a one-way algorithm that cannot be reversed.

```
Your password:  "mypassword123"
What is stored: "$2y$12$hK3abc...XYZ789"  <- cannot be reversed
```

---

### CSRF Protection
Every HTML form has a hidden CSRF token — a unique random code generated per session. Laravel verifies the token on every form submission, blocking Cross-Site Request Forgery attacks.

```
@csrf   <- this one line is added to every form
```

---

### Middleware Guards

**AdminMiddleware** — runs before every /admin/* page:
1. Is the user logged in? If not -> redirect to login
2. Is their role "admin"? If not -> redirect to login

**CustomerMiddleware** — runs before every /customer/* page:
1. Is the user logged in? If not -> redirect to login
2. Is their role "customer"? If not -> redirect to login
3. Is their status "blocked"? If yes -> immediately log them out mid-session

---

### Ownership Checks
Before any sensitive action, the controller verifies ownership:
```php
if ($booking->user_id !== Auth::id()) {
    abort(403); // Forbidden
}
```
This prevents Customer A from cancelling or paying for Customer B's bookings.

---

### Double-Booking Prevention (Two Layers)

**Layer 1 — At booking submission:**
Checks if any pending/approved/ongoing booking exists for the same vehicle on overlapping dates.

**Layer 2 — At admin approval:**
Re-checks for any approved/ongoing conflict. All other pending bookings for the same vehicle/dates are automatically rejected in one database update.

---

## 12. Automated Tests

File: `tests/Feature/VehicleRentalTest.php`
Tests use SQLite in-memory database — fast, isolated, never touches real MySQL data.

**To run:**
```bash
php artisan test
```

**Result: 20 passed | 53 assertions | ~1.5 seconds**

| # | Test | What it verifies |
|---|---|---|
| TC-01 | test_public_can_browse_vehicles | Guest sees vehicle listing (HTTP 200) |
| TC-02 | test_customer_can_register | New account created and saved correctly |
| TC-03 | test_blocked_customer_cannot_login | Blocked users refused at login |
| TC-04 | test_admin_redirected_to_dashboard_on_login | Admin goes to admin dashboard |
| TC-05 | test_customer_cannot_access_admin_routes | Customer blocked from /admin pages |
| TC-06 | test_guest_cannot_access_customer_routes | Guest blocked from /customer pages |
| TC-07 | test_customer_can_book_vehicle | Booking saved with correct price |
| TC-08 | test_cannot_double_book_overlapping_dates | Overlap correctly rejected |
| TC-09 | test_non_overlapping_dates_are_allowed | Non-overlapping booking accepted |
| TC-10 | test_maintenance_vehicle_cannot_be_booked | Maintenance vehicles block bookings |
| TC-11 | test_customer_can_cancel_pending_booking | Status changes to cancelled |
| TC-12 | test_customer_cannot_cancel_other_users_booking | Returns HTTP 403 Forbidden |
| TC-13 | test_admin_can_approve_booking | Status changes to approved |
| TC-14 | test_admin_cannot_approve_already_approved_booking | Error returned, no change |
| TC-15 | test_approving_auto_rejects_overlapping_pending_bookings | Cascade auto-rejection works |
| TC-16 | test_admin_can_reject_booking_with_reason | Reason stored in database |
| TC-17 | test_customer_can_pay_approved_booking_and_invoice_is_created | Payment + Invoice created |
| TC-18 | test_customer_cannot_pay_pending_booking | Payment blocked for non-approved |
| TC-19 | test_admin_can_block_customer | Customer status changes to blocked |
| TC-20 | test_admin_can_activate_blocked_customer | Customer status changes to active |

---

## 13. Default Login Accounts

After running `php artisan migrate:fresh --seed`:

| Role | Email | Password | Dashboard after login |
|---|---|---|---|
| Admin | admin@vrs.com | password | /admin/dashboard |
| Customer | customer@vrs.com | password | /customer/dashboard |

> NOTE: These are demo accounts for development/testing only.

---

## 14. Common Problems & Solutions

### "php is not recognized as a command"
Open the **Laragon terminal** (right-click Laragon tray -> Terminal) which has PHP in PATH.
Or use the full path:
```
C:\laragon\bin\php\php-8.5.7-Win32-vs17-x64\php.exe artisan serve
```

### "SQLSTATE: No connection" / database error
MySQL is not running. Open Laragon and click **Start All**.

### Vehicle images not showing
Run: `php artisan storage:link`

### "Class not found" after adding a new file
Run: `composer dump-autoload`

### Page shows old data after code changes
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

### Tests failing with "table not found"
Make sure `phpunit.xml` has:
```xml
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>
```

### "419 Page Expired" on form submit
Refresh the page and try again. All forms must have `@csrf` inside them.

---

## 15. Full Dependency Versions

| Package | Version | Purpose |
|---|---|---|
| PHP | 8.5.7 | Server-side programming language |
| Laravel Framework | ^13.8 (v11 line) | Web application framework |
| MySQL | 8.x | Relational database |
| Eloquent ORM | built into Laravel | Database query tool using PHP objects |
| Blade | built into Laravel | HTML templating engine |
| laravel/tinker | ^3.0 | Interactive PHP console for debugging |
| phpunit/phpunit | ^12.5.12 | Automated testing framework |
| fakerphp/faker | ^1.23 | Generates fake data for tests/seeders |
| laravel/pint | ^1.27 | Code style formatter (PSR-12 standard) |
| nunomaduro/collision | ^8.6 | Better error display in terminal |
| laravel/pail | ^1.2.5 | Real-time log viewer in terminal |
| Vite | from package.json | CSS/JS asset bundler for the browser |
| Node.js | Any LTS version | Required to run Vite |
| Composer | Any current version | PHP dependency/package manager |

---

*Vehicle Rental System (VRS) - PHP 8.5 - Laravel 11 - MySQL 8 - July 2026*
