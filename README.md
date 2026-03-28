# SkillHub - HR Management System

> ⚠️ **Learning Project** — This project was built as a hands-on learning exercise while studying full-stack PHP development. The UI is based on a Bootstrap admin template; the PHP backend, database design, and all CRUD operations were implemented independently for learning purposes.

A feature-rich Human Resource Management System (HRMS) built with PHP and MySQL, covering employee management, payroll, invoicing, project tracking, and more.

## Tech Stack

- **Frontend**: HTML5, CSS3, Bootstrap 4, JavaScript, jQuery
- **Backend**: PHP
- **Database**: MySQL (PDO with prepared statements)
- **Authentication**: Session-based with bcrypt password hashing

## Features

### Employee Management
- Add, edit, delete employees and departments
- Designations and role assignments
- Employee profiles with photo upload
- Promotions and terminations

### Payroll & Finance
- Salary management and payroll processing
- Salary additions, deductions and tax settings
- Provident fund management
- Expense tracking and overtime management

### Projects & Clients
- Project listing and detailed project view
- Client management and client profiles
- Invoice creation, editing and viewing
- Payment tracking

### Attendance & Leave
- Holiday management
- Leave application and approval workflow
- Timesheet tracking

### Other Modules
- Goal tracking and goal types
- Training management and trainers
- Leads management
- Roles and permissions
- System settings and theme settings

## Database Setup

Two SQL files are provided in the `Database/` folder:

- `SkillHub.sql` — for MySQL 5.x
- `SkilllHub_for_mysq_8.0.30.sql` — for MySQL 8.x

Import the appropriate file:
```bash
mysql -u root -p < Database/SkillHub.sql
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/skillhub.git
```

2. Move to your local server directory (e.g., `htdocs` for XAMPP)

3. Import the database (see above)

4. Update DB credentials in `includes/config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'your_db_user');
define('DB_PASS', 'your_db_password');
define('DB_NAME', 'SkillHub');
```

5. Open `http://localhost/skillhub` in your browser

## Security Implementation

- PDO prepared statements with `bindParam` throughout — prevents SQL injection
- `password_hash()` and `password_verify()` for secure authentication
- `htmlspecialchars()` on all user inputs to prevent XSS
- Session-based access control on all protected pages

## What I Learned

- Structuring a large PHP project with includes and modular components
- Implementing PDO with prepared statements for secure database access
- Building complex CRUD operations across multiple related tables
- Session management and authentication flow in PHP
- Working with and extending Bootstrap admin templates

## License

This project is for educational purposes.
