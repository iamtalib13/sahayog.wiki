Welcome to the documentation for **Sahayog CRM**.

Here you will find complete details about the CRM module built under the Sahayog system.

## CRM Overview

Sahayog CRM is a specialized module for lead tracking and management.

Key goals:
- Track leads throughout their lifecycle
- Assign leads to specific employees
- Manage product-wise lead mapping
- Increase team productivity through centralized management

Built using:
- Frappe Framework v15
- Python
- JavaScript
- MariaDB 10.6.21

## System Setup (Employees, Users, Roles)

This section describes the initial setup steps required to configure the Sahayog CRM system. It covers employee creation, automatic user generation, and role assignments.

---

### 👤 Employee Creation

- Go to **HR > Employee > New**.
- Fill in essential employee details such as:
  - Full Name
  - Employee ID
  - Department
  - Email ID (mandatory, as it will be used to create a user)
- Save the record.

---

### 👥 User Auto-Creation

- A system user is created automatically using the email address entered in the employee form.
- The created user will appear in **Users List** under:
  - **Settings > Users and Permissions > User**

---

### 🔐 Role Assignment

- Open the newly created user record.
- Assign appropriate roles depending on the user's responsibilities in CRM:
  - `CRM User` – for sales and lead tracking
  - `CRM Manager` – for access to lead conversion, assignments, and reporting
  - `System Manager` – for administrative control (if required)

📝 **Optional:** Use **Role Profiles** for consistent permission management across multiple users.



### ✅ Summary

| Setup Step       | Description                              |
|------------------|------------------------------------------|
| Employee Creation| Add basic employee details               |
| User Creation    | Auto-creates user based on email ID      |
| Role Assignment  | Assign CRM-related roles to users        |

---

This setup ensures that only authorized users have access to CRM features based on their roles, streamlining lead and customer data handling securely and efficiently.

