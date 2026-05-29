# BrickDash 🧱

> **A Full-Stack ERP & Inventory Management System for the Brick Manufacturing Industry.**

BrickDash is a robust Enterprise Resource Planning (ERP) web application tailored specifically to streamline operations in brick manufacturing plants. From tracking raw materials through multi-stage production workflows to managing employee attendance, fair task distribution, and customer orders, BrickDash unifies the entire factory ecosystem into a single, cohesive dashboard.

Built using **Python Flask** and **SQLite**, it features secure, role-based access control (RBAC) designed for managers, supervisors, and employees.

---

## 🚀 Key Features

### 🔐 Authentication & Authorization
* **Role-Based Access Control (RBAC):** Tailored dashboards and permissions for Managers, Supervisors, and Field Employees.
* **Secure Authentication:** Robust session management using Flask and SHA-256 password hashing.
* **Self-Service Portal:** Employees can log in to view tasks, log attendance, and check salary slips.

### 📦 Multi-Stage Inventory & Production
Track the entire lifecycle of a brick from earth to oven:
1. **Raw Materials** (Clay, Sand, Water)
2. **Prepared Mix**
3. **In-Process / Semi-Finished**
4. **Drying Inventory**
5. **Pre-Firing Stock**
6. **Fired / Finished Goods** ✅
7. *Consumables / Fuel & Scrap / Rework Tracking*

### 👥 Employee & Salary Management
* **Auto-ID Generation:** Sequential, unique employee ID creation upon registration.
* **Attendance Tracking:** Daily check-in/check-out logs with automated history.
* **Fair Task Rotation:** A smart task assignment system that distributes workloads evenly among available workers.
* **Salary System:** Generates and archives salary records based on roles and attendance.

### 💼 Order & Delivery Management
* Automatically generates unique order tracking numbers.
* Monitors delivery schedules and product quantities.
* Real-time order status updates (Pending, In Production, Dispatched, Delivered).

### 📊 Reporting & Utilities
* **Regional Localization:** Built-in Indian Currency Formatting (`₹ Lacks/Crores`).
* **Data Portability:** Export inventory logs, employee records, and sales data directly to CSV.
* **Dashboard Analytics:** High-level metrics for managers to view daily production capacity vs. wastage at a glance.

---

## 🛠️ Tech Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Backend** | Python 3.x / Flask | Lightweight, scalable MVC application routing. |
| **Database** | SQLite3 | Relational database requiring zero configuration for local setups. |
| **Frontend** | HTML5, CSS3, Bootstrap | Fully responsive, mobile-friendly UI layout. |
| **Templating** | Jinja2 | Dynamic server-side rendering for data tables and profiles. |
| **Security** | SHA-256 / Flask-Session | Secure password handling and state retention. |

---

## 📂 Project Architecture

```text
brickdash/
│
├── app.py                 # Application entry point & configuration
├── database.db            # SQLite database file (auto-generated)
├── schema.sql             # Database schema and initialization seeds
│
├── models/                # Database models and execution queries
├── routes/                # Auth, Admin, Supervisor, and Employee routes
│
├── static/
│   ├── css/               # Custom stylesheets & Bootstrap overrides
│   └── js/                # Client-side validation & dynamic UI updates
│
└── templates/             # Jinja2 HTML templates
    ├── auth/              # Login & Registration views
    ├── dashboard/         # Role-specific dashboard layouts
    └── components/        # Navbar, Footer, and Alert fragments
## Installation

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the application:**
   ```bash
   python app.py
   ```

3. **Access the dashboard:**
   Open your browser and go to `http://localhost:5000`

