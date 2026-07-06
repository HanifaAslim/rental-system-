<div align="center">

# 🚗 DriveEase
### Vehicle Rental Management System (VRMS)

A modern, secure, and user-friendly Vehicle Rental Management System built with **Laravel**, **PHP**, and **MySQL**.

![Laravel](https://img.shields.io/badge/Laravel-12-red?style=for-the-badge&logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.3-blue?style=for-the-badge&logo=php)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge&logo=mysql)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Rent • Drive • Relax**

---

</div>

# 📖 Table of Contents

- Overview
- Features
- Technology Stack
- Installation
- Database Setup
- Running the Project
- Login Credentials
- Project Structure
- How the System Works
- Security Features
- Future Improvements

---

# 🚀 Overview

**DriveEase** is a complete Vehicle Rental Management System developed using the Laravel Framework.

The application enables customers to browse available vehicles, place rental requests, make secure bookings, and download invoices, while administrators manage vehicles, bookings, customers, and payments from an intuitive dashboard.

The project follows the **MVC (Model-View-Controller)** architecture and implements modern development practices for security, maintainability, and scalability.

---

# ✨ Features

## 👤 Customer

✔ Customer Login

✔ Browse Vehicles

✔ Vehicle Details

✔ Vehicle Availability

✔ Book Vehicle

✔ Booking History

✔ Payment Tracking

✔ Download Invoice

---

## 🛡 Administrator

✔ Secure Admin Login

✔ Dashboard

✔ Manage Vehicles

✔ Manage Customers

✔ Manage Bookings

✔ Approve / Reject Requests

✔ Payment Management

✔ Invoice Generation

✔ Reports

---

# 💻 Technology Stack

| Technology | Purpose |
|------------|----------|
| Laravel | Backend Framework |
| PHP | Server-side Programming |
| MySQL | Database |
| Blade | Template Engine |
| HTML5 | Structure |
| CSS3 | Styling |
| JavaScript | Client-side Interactions |
| Bootstrap | Responsive UI |

---

# ⚙ Installation

## Step 1

Clone the repository

```bash
git clone https://github.com/yourusername/DriveEase.git
```

## Step 2

Move into the project

```bash
cd DriveEase
```

## Step 3

Install dependencies

```bash
composer install
```

## Step 4

Create environment file

```bash
copy .env.example .env
```

## Step 5

Generate Application Key

```bash
php artisan key:generate
```

---

# 🗄 Database Setup

Create a MySQL database named

```text
vehicle_rental_system
```

Update your `.env`

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=vehicle_rental_system
DB_USERNAME=root
DB_PASSWORD=
```

---

# 🚀 Run the Project

```bash
php artisan migrate:fresh --seed
```

```bash
php artisan serve
```

Open

```
http://127.0.0.1:8000
```

---

# 🔐 Demo Accounts

## Administrator

Email

```text
admin@vrs.com
```

Password

```text
password
```

---

## Customer

Email

```text
customer@vrs.com
```

Password

```text
password
```

---

# 📂 Project Structure

```
DriveEase
│
├── app
│   ├── Models
│   ├── Http
│   └── Providers
│
├── database
│   ├── migrations
│   ├── seeders
│
├── public
│   ├── css
│   ├── js
│   └── images
│
├── resources
│   ├── views
│   ├── layouts
│   └── components
│
├── routes
│
├── storage
│
└── .env
```

---

# 🏗 MVC Architecture

```
Customer

↓

Routes

↓

Controller

↓

Model

↓

Database

↓

Controller

↓

Blade View

↓

Browser
```

---

# 🔄 System Workflow

```
Customer Login

↓

Browse Vehicles

↓

Select Vehicle

↓

Create Booking

↓

Availability Check

↓

Admin Review

↓

Approve / Reject

↓

Payment

↓

Invoice Generated

↓

Booking Completed
```

---

# 🔒 Security Features

✅ Authentication

✅ Authorization

✅ Password Hashing

✅ CSRF Protection

✅ SQL Injection Protection

✅ Form Validation

✅ Session Security

✅ XSS Protection

✅ Double Booking Prevention

✅ Auto Booking Conflict Resolution

---

# 📈 Future Improvements

- Online Payment Gateway
- Email Notifications
- SMS Notifications
- Vehicle GPS Tracking
- QR Code Vehicle Pickup
- Driver Management
- Mobile Application
- Analytics Dashboard

---

# 👨‍💻 Developed By

**DriveEase - Vehicle Rental Management System**

Laravel Semester Project

Developed using Laravel, PHP, MySQL, Blade, HTML, CSS, and JavaScript.

---

<div align="center">

### ⭐ If you like this project, don't forget to give it a star!

🚗 **DriveEase**
**Rent • Drive • Relax**

</div>
