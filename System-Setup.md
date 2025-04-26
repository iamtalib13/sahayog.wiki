# System Setup (Employees, Users, Branches, Regions, Divisions, Zones)

This section explains the steps required to set up Employees, Users, Branches, Regions, Divisions, and Zones in the Sahayog CRM system.

---

## 👤 How to Add an Employee

1. Navigate to **HR > Employee > New**.
2. Fill in the following fields:
   - Employee Name
   - Employee ID
   - Email ID (mandatory)
   - Department
   - Designation
   - Branch
3. Save the Employee record.

🔹 **Note:** Ensure email is correct to auto-create a linked user.

---

## 👥 How to Add a User

1. Go to **Settings > Users and Permissions > User > New**.
2. Enter:
   - Name
   - Email Address
   - User Type (usually "System User")
3. Assign roles like:
   - CRM User
   - CRM Manager
4. Save the User.

🛠 **Tip:** If a user is already created via Employee, just assign the correct roles.

---

## 🏢 How to Add a Branch

1. Go to **Settings > Branch > New** (or your customized Branch Doctype).
2. Fill in:
   - Branch Name
   - Address (optional)
3. Save the Branch record.

🔹 **Use:** Helps in mapping employees and leads to specific branches.

---

## 🌎 How to Add a Region

1. Go to **Settings > Region > New** (or custom Region Doctype).
2. Enter:
   - Region Name
   - Description (optional)
3. Save the Region.

🔹 **Use:** Regions are useful for higher-level geographic reporting.

---

## 🏙️ How to Add a Division

1. Navigate to **Settings > Division > New** (or custom Division Doctype).
2. Enter:
   - Division Name
   - Related Branch/Region if required
3. Save the Division.

🔹 **Use:** Divisions help organize business units internally.

---

## 🗺️ How to Add a Zone

1. Go to **Settings > Zone > New** (or custom Zone Doctype).
2. Fill in:
   - Zone Name
   - Associated Region or Division (optional)
3. Save the Zone.

🔹 **Use:** Zones allow deeper segmentation of territories and operations.

---

# ✅ Important Tips

- Always create **Branch**, **Region**, **Division**, and **Zone** before creating leads or employees linked to them.
- Maintain consistent naming conventions across the system.
- Set appropriate **permissions** if access should be restricted to specific branches, zones, or divisions.

---

# 📌 Summary Table

| Entity     | Purpose                                  |
|------------|-------------------------------------------|
| Employee   | CRM user details                         |
| User       | System login and role assignment         |
| Branch     | Physical business locations              |
| Region     | Large geographic categorization          |
| Division   | Business unit categorization             |
| Zone       | Smaller operational areas                |

---
