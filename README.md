# 🏥 Online Healthcare & Diagnostic Platform (Book My Test Suite)

A comprehensive, scalable healthcare diagnostic web application integrated with the Thyrocare REST API for end-to-end lab test booking, sample collection management, and automated report generation.

---

### 🌐 Live Production Platforms
This architecture powers multiple enterprise diagnostic portals in production:
1. [bookmycheckups.co.in](https://bookmycheckups.co.in/)
2. [bookmytest.co.in](https://bookmytest.co.in/)
3. [bookmytest.in](https://bookmytest.in/)
4. [wellness.bookmytest.in](https://wellness.bookmytest.in/)

---

### ⚙️ Technical Architecture & Workflow

#### 1. End-to-User Booking Flow (Frontend & API Integration)
* **Pincode Serviceability Check:** Validates user location dynamically via Thyrocare API to check service availability before booking.
* **Dynamic Slot Binding:** Fetches and binds available collection dates and time slots based on the service location.
* **Multi-Step Form Submission:** Collects patient personal details, processes bookings, and securely syncs data concurrently to the local database and Thyrocare’s core portal via RESTful endpoints.

#### 2. Admin & Employee Management Panel
* **New Order & Inquiry Management:** Orders are categorized page-wise and displayed on real-time dashboards for administrative and employee tracking.
* **Status Tracking & Slot Updates:** Admins can update order statuses and reschedule slots directly from the dashboard, which triggers synchronization with Thyrocare’s backend via API.
* **Automated Report Downloading:** Securely fetches and downloads diagnostic reports via API integration for users and internal staff.

#### 3. Dynamic CMS & Hierarchical Mapping Engine
* **Hierarchical Test Mapping:** Built an advanced relational mapping interface where administrators can:
  * Create independent Tests, Profiles, and Packages.
  * Assign Tests ➔ Profiles ➔ Packages dynamically.
  * Assign Packages to custom-generated Front Pages.
* **Dynamic Pricing & Revenue Management:** Centralized management of test pricing, discount structures, and comprehensive business revenue reports integrated with custom filters.
* **Role-Based Access Control (RBAC):** Secure permission hierarchy separating Patient, Employee, and Admin functionalities.

---

### 🛠️ Tech Stack
* **Backend:** ASP.NET Core / .NET MVC, C#
* **Database & ORM:** Microsoft SQL Server, T-SQL, Entity Framework, LINQ
* **API Integrations:** Thyrocare REST APIs, HttpClient, Webhooks
* **Frontend:** JavaScript, jQuery, HTML5, CSS3, Bootstrap
* **Architecture:** Repository Pattern, Role-Based Access Control (RBAC)

---

### 📌 Note on Source Code
*This repository contains the system architecture, workflow documentation, and technical case study overview. The complete enterprise source code is proprietary and restricted under commercial NDAs.*
