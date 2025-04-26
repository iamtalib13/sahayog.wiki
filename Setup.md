# Sahayog System Setup
This section explains how to set up **Employees**, **Users**, **Branches**, **Regions**, **Divisions**, and **Zones** in the **Sahayog CRM** system.

## 👤 How to Add an Employee
1. Navigate to **Doctype > Employee > New**.
2. Fill in the following fields:
   - **Employee Name**
   - **Employee Number** (referred to as employee ID)
   - **Department**
   - **Designation**
   - **Branch**
   - **add all mandatory fields**
3. Save the Employee record.

🔹 **Note:**  
When you add an Employee, a **User** is auto-created based on the Employee's email and employee number (customization done).

## 👥 How to Add a User
1. Navigate to **Doctype > User > New**.
2. Enter:
   - **First Name**
   - **Email Address**
   - **Username** 
3. Assign appropriate roles like:
   - **Employee**
4. Save the User.

🛠 **Tip:**  
If a user was already auto-created from an Employee, only **assign roles** manually.

## 🏢 How to Add a Branch
1. Navigate to **Doctype > Branch > New**.
2. Fill in:
   - **Branch Name**
3. Save the Branch record.

🔹 **Purpose:**  
Helps map Employees to specific physical locations.

## 🌎 How to Add a Region
1. Navigate to **Doctype > Region > New**.
2. Fill in:
   - **Region Name**
3. Save the Region.

🔹 **Purpose:**  
Regions are useful for geographic and higher-level reporting.

## 🏙️ How to Add a Division
1. Navigate to **Doctype > Division > New**.
2. Enter:
   - **Division Name**
3. Save the Division.

🔹 **Purpose:**  
Divisions help categorize internal business units.

## 🗺️ How to Add a Zone
1. Navigate to **Doctype > Zone > New**.
2. Fill in:
   - **Zone Name**
3. Save the Zone.

🔹 **Purpose:**  
Zones allow for deeper segmentation of operational areas.

# ✅ Important Tips
- Always create **Branch**, **Region**, **Division**, and **Zone** first before assigning them to Employees.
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

# 🔧 Customization

### Auto-creation of Users:
Users are automatically created when an Employee is added, using the Employee's **email** and **employee number**.  
**Code Reference:**  
[View Source Code – create_user_from_employee.py](https://github.com/iamtalib13/sahayog/blob/version-15/sahayog/doc_events/create_user_from_employee.py)



### Fixed Masters:
Pre-defined values for **Branch**, **Region**, **Division**, and **Zone** have been created via customization to maintain system integrity.

