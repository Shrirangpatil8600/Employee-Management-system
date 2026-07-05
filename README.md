# Employee Management System

A web-based administration portal designed to streamline human resource processes within an organization. It provides secure dashboards for managing employee records, tracking attendance, logging payroll salaries, and routing vacation/leave applications.

## Technical Stack
*   **Frontend Client:** HTML5, CSS3, JavaScript, Responsive layout design
*   **Backend Scripting:** PHP
*   **Database:** MySQL (connected via procedural MySQLi)
*   **Application Server:** Apache Web Server (XAMPP / WAMP)

## System Features
*   **Authentication & Session Control:** Separate portals and secured URL routing for Administrators and Employees.
*   **Employee Directory:** Admin controls to register new employees, modify details, configure base salaries, and delete profile records.
*   **Avatar Image Uploads:** Image upload handling utilizing PHP's `uniqid()` prefix hashing to prevent filename collisions.
*   **Leave Application Workflow:** Employees submit leave requests with start/end dates, which admins can Accept, Reject, or Cancel.
*   **Ledger Updates:** Instant status synchronization between admin reviews and employee homepages.

---

## How to Set Up and Run

For complete setup guides, step-by-step instructions, schema diagrams, and developer Q&A, please refer to the **[PROJECT_GUIDE.md](PROJECT_GUIDE.md)** file.

### 1. Database Setup
1. Create a MySQL database named `employee_management`.
2. Import and run the `database/employee_management.sql` script.

### 2. Configure Database Connection
Open `connection.php` and verify connection variables:
```php
$dbhost = "localhost";
$dbuser = "root";
$dbpass = ""; // default blank password for XAMPP
$dbname = "employee_management";
```

### 3. Deploy
1. Copy the project folder to your local web root (e.g. `C:/xampp/htdocs/employee/`).
2. Start Apache and MySQL from XAMPP Control Panel.
3. Open `http://localhost/employee/index.php` in your web browser.

### 4. Credentials
*   **Admin Login:** `admin1@admin.com` / `1234`
*   **Employee Login:** `emp1@emp.com` / `1234`

---

## Developer
- **Created by:** Shrirang Patil
- **GitHub:** [Shrirangpatil8600](https://github.com/Shrirangpatil8600)
