# Project Guide: Employee Management System

Welcome! This document is a comprehensive guide to understanding, setting up, and deploying the **Employee Management System** project. It covers the project architecture, database design, module-level functionalities, runtime setup, and key technical concepts with detailed explanations.

---

## 1. Project Overview

The **Employee Management System** is an easy-to-use web application developed in **PHP** and **MySQL**. It is designed to streamline human resource processes within an organization, primarily focusing on managing employee details, storing payroll salaries, and organizing vacation/leave applications.

The system features two access roles:
1.  **Admin Portal**: For HR coordinators to manage employee profiles, add new staff records, set salaries, and review/update employee leave applications.
2.  **Employee Portal**: For staff members to login, update their profile avatars, submit leave applications, and track whether their leaves have been approved or rejected.

---

## 2. Technical Stack

*   **Front-End (View)**: HTML5, CSS3, JavaScript, custom responsive UI layouts.
*   **Back-End Scripting**: PHP.
*   **Database (Model)**: MySQL.
*   **Database Connectivity**: PHP's MySQLi extension (procedural/object-oriented database connectivity).
*   **Application Server**: Apache Web Server (standard on XAMPP, WAMP, or standalone installs).

---

## 3. Directory & File Structure

Here is a guide to the project layout and the role of key files:

```text
Employee-Management-system/
├── database/                       # Database scripts
│   └── employee_management.sql     # MySQL dump containing table schemas and seed records
├── connection.php                  # Establishes connections using MySQLi
├── index.php                       # Main landing portal and login selector
├── background.jpg                  # Background image for landing UI
├── Read-Me.txt                     # Project credentials note
├── PROJECT_GUIDE.md                # System documentation
├── LICENSE                         # License terms
├── resorce/                        # Resource assets (stylesheets, JS files, helper scripts)
├── admin/                          # Admin portal dashboards
│   ├── add_admin.php               # Adds new admin profiles
│   ├── add_employee.php            # Adds new employee profiles
│   ├── view_employees.php          # Admin directory listing all employee records
│   ├── edit_employee.php           # Form to update employee details and salaries
│   ├── leave_applications.php      # Panel to accept or reject employee leaves
│   └── dashboard.php               # Main admin panel showing metrics
└── employee/                       # Employee portal dashboard
    ├── dashboard.php               # Employee home panel
    ├── apply_leave.php             # Form to submit leave requests
    ├── leave_status.php            # Log of submitted leaves and approval statuses
    └── profile_update.php          # Allows employees to change passwords and profile avatars
```

---

## 4. Module-wise Working

### A. Authentication Module
*   **Sign-In Panel (`index.php`)**: Provides common portal access. The script validates input fields against either the `admin` table or `employee` table.
*   **Credentials**:
    *   *Default Admin*: Email = `admin1@admin.com`, Password = `1234`
    *   *Default Employee*: Email = `emp1@emp.com`, Password = `1234`
*   **Session Control**: Restricts unauthorized direct access to panel directories by verifying active user session parameters.

### B. Employee Records & Directory
*   **Add Employee**: Admin fills a registration form providing Name, Email, Gender, Date of Birth, Password, Salary, and uploads a profile photo. The photo is assigned a unique random token using `uniqid()` to prevent file conflicts on the server.
*   **Directory Views**: Admin browses all records on `view_employees.php` (utilizing `SELECT * FROM employee`) and can edit salary details or delete staff profiles.

### C. Leave Management (Workflow)
*   **Application Submit**: Employees select "Apply Leave" (`apply_leave.php`), specify the start date, last date, and select reasons (e.g., Sick, Personal). Submitting inserts a row into `emp_leave` with a default status of `"pending"`.
*   **Review Panel**: Admin opens `leave_applications.php` to review all pending requests.
*   **Approval & Rejections**: The admin can click **Accept** or **Reject** on each request. Clicking updates the `status` column in `emp_leave` (using `UPDATE emp_leave SET status=? WHERE id=?`). The employee can instantly view these updates on their own dashboard logs.

---

## 5. Database Design & Tables

Here is the database design compiled for MySQL (`employee_management`):

```sql
CREATE DATABASE employee_management;
USE employee_management;

-- 1. Admin Table: Administrator accounts
CREATE TABLE admin (
    id INT(15) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    gender VARCHAR(10) DEFAULT NULL,
    dob VARCHAR(15) DEFAULT NULL,
    password VARCHAR(75) NOT NULL,
    dp VARCHAR(255) NOT NULL
);

-- 2. Employee Table: Staff members profile and salary details
CREATE TABLE employee (
    id INT(15) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    gender VARCHAR(10) DEFAULT NULL,
    dob VARCHAR(255) DEFAULT NULL,
    password VARCHAR(75) NOT NULL,
    salary INT(10) NOT NULL,
    dp VARCHAR(255) NOT NULL
);

-- 3. Leave Table: Leave logs submitted by employees
CREATE TABLE emp_leave (
    id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    reason VARCHAR(500) NOT NULL,
    start_date VARCHAR(24) NOT NULL,
    last_date VARCHAR(20) NOT NULL,
    email VARCHAR(30) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending'
);
```

---

## 6. How to Set Up the Project

Follow these steps to run the application locally on your machine.

### Step 1: Install XAMPP
Ensure you have XAMPP, WAMP, or any Apache/PHP/MySQL stack running on your computer.

### Step 2: Set Up Database
1.  Open your browser and go to `http://localhost/phpmyadmin/`.
2.  Create a new database named **`employee_management`**.
3.  Click **Import**, choose the SQL file [employee_management.sql](file:///c:/Users/Shrirang%20Patil/Documents/GitHub/Employee-Management-system/database/employee_management.sql) from the `database` folder, and click **Go**.

### Step 3: Copy Project Files to Web Root
Copy the entire `Employee-Management-system` directory to your server's HTML root (e.g. `C:/xampp/htdocs/employee/`).

### Step 4: Verify Database Connection Configurations
Open [connection.php](file:///c:/Users/Shrirang%20Patil/Documents/GitHub/Employee-Management-system/connection.php) and confirm host, user, password, and database variables:
```php
$dbhost = "localhost";
$dbuser = "root";
$dbpass = ""; // Standard blank password for XAMPP
$dbname = "employee_management";
```

### Step 5: Launch the System
1.  Open your browser and navigate to: `http://localhost/employee/index.php`.
2.  Use the credentials listed in **Section 4-A** to log in and inspect the portals.

---

## 7. Technical FAQ & Deep-Dive

This section provides detailed answers to key technical design and operational questions about the system:

### Q1: How is the database connected using PHP?
**Answer**:
> "We use **MySQLi** procedural connections in [connection.php](file:///c:/Users/Shrirang%20Patil/Documents/GitHub/Employee-Management-system/connection.php):
> `$conn = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);`
> This establishes a TCP/IP socket connection to MySQL. We verify it using `if(!isset($conn))` to ensure errors are caught before executing page operations."

### Q2: How does the profile avatar upload feature prevent files with matching names from overwriting each other?
**Answer**:
> "When an admin adds an employee or when an employee updates their profile, they upload a photo. To prevent filename collisions (e.g., two users uploading `profile.png`), the application generates a unique string using PHP's `uniqid()` function:
> `$filename = uniqid() . $_FILES['dp']['name'];`
> This appends a unique 13-character identifier prefix to the original filename before saving it to the server and database, ensuring that existing images are never accidentally overwritten."

### Q3: How does session management secure admin and employee dashboards from unauthorized URL access?
**Answer**:
> "We implement session management using PHP's global session handlers. 
> 
> When a user logs in successfully, the controller calls `session_start()` and registers session parameters (e.g., `$_SESSION['email'] = $email`). At the top of every secure script (like `dashboard.php`), we verify the session:
> ```php
> session_start();
> if (!isset($_SESSION['email'])) {
>     header("Location: ../index.php");
>     exit();
> }
> ```
> If a user attempts to bypass login by directly typing the path in the address bar, they are redirected back to the login selector page."

---
*Created by Shrirang Patil.*
