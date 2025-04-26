# 📚 System Setup - Sahayog CRM

This section explains how to set up **Employees**, **Users**, **Branches**, **Regions**, **Divisions**, and **Zones** in the **Sahayog CRM** system.

## 👤 How to Add an Employee
1. Navigate to **Doctype > Employee > New**.
2. Fill in the following fields:
   - **Employee Name**
   - **Employee Number** (referred to as employee ID)
   - **Department**
   - **Designation**
   - **Branch**
3. Save the Employee record.

🔹 **Note:**  
When you add an Employee, a **User** is auto-created based on the Employee's email and employee number (customization done).

## 👥 How to Add a User
1. Navigate to **Doctype > User > New**.
2. Enter:
   - **Full Name**
   - **Email Address**
   - **User Type** (generally **System User**)
3. Assign appropriate roles like:
   - **CRM User**
   - **CRM Manager**
4. Save the User.

🛠 **Tip:**  
If a user was already auto-created from an Employee, only **assign roles** manually.

## 🏢 How to Add a Branch
1. Navigate to **Doctype > Branch > New**.
2. Fill in:
   - **Branch Name**
   - **Address** (optional)
3. Save the Branch record.

🔹 **Purpose:**  
Helps map Employees and Leads to specific physical locations.

## 🌎 How to Add a Region
1. Navigate to **Doctype > Region > New**.
2. Fill in:
   - **Region Name**
   - **Description** (optional)
3. Save the Region.

🔹 **Purpose:**  
Regions are useful for geographic and higher-level reporting.

## 🏙️ How to Add a Division
1. Navigate to **Doctype > Division > New**.
2. Enter:
   - **Division Name**
   - **Link to Branch or Region** if required
3. Save the Division.

🔹 **Purpose:**  
Divisions help categorize internal business units.

## 🗺️ How to Add a Zone
1. Navigate to **Doctype > Zone > New**.
2. Fill in:
   - **Zone Name**
   - **Link to Division or Region** (optional)
3. Save the Zone.

🔹 **Purpose:**  
Zones allow for deeper segmentation of operational areas.

# ✅ Important Tips
- Always create **Branch**, **Region**, **Division**, and **Zone** first before assigning them to Employees or Leads.
- Maintain proper **naming conventions** to avoid confusion.
- Ensure **permissions** are properly set to restrict or allow access based on Branch, Region, Division, or Zone.

# 📌 Summary Table
| Entity     | Purpose                                   |
|------------|-------------------------------------------|
| Employee   | Captures CRM users' organizational details |
| User       | Provides login access and role management  |
| Branch     | Maps physical business locations           |
| Region     | Higher-level geographic area               |
| Division   | Organizes business units                   |
| Zone       | Sub-divides territories for operations     |
