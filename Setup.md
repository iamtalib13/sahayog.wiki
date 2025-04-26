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

`
from __future__ import unicode_literals
import frappe
from frappe import _

def create_user(doc, method):
    if doc.custom_skip_auto_creation != 0:
        # Exit if custom_skip_auto_creation is not 0
        return

    try:
        first_name = doc.first_name
        middle_name = doc.middle_name
        last_name = doc.last_name
        role_profile = "Employee"
        employee_number = doc.employee_number
        module_profile = "Employee"

        email = f"{employee_number}@sahayog.com"

        # Check if a user with the same email already exists
        if frappe.db.exists('User', {'email': email}):
            frappe.throw(f"User with email {email} already exists.")

        # Check if the employee exists before creating the user
        if not frappe.db.exists('Employee', {'employee_number': employee_number}):
            frappe.throw(f"Employee with employee_number {employee_number} not found.")

        # Create a new User document
        user_doc = frappe.new_doc('User')
        user_doc.first_name = first_name
        user_doc.middle_name = middle_name
        user_doc.last_name = last_name
        user_doc.role_profile_name = role_profile
        user_doc.email = email
        user_doc.username = employee_number
        user_doc.send_welcome_email = 0
        user_doc.new_password = "saha123"
        user_doc.module_profile = module_profile

        user_doc.insert()
        
        # Update the corresponding Employee document with the new user_id (email)
        if frappe.db.exists('Employee', {'employee_number': employee_number}):
            employee_doc = frappe.get_doc('Employee', {'employee_number': employee_number})
            employee_doc.user_id = user_doc.name  # Assuming 'user_id' is the field in the Employee doctype
            employee_doc.save()
            frappe.msgprint(f"Employee record updated with user_id: {user_doc.name}")
        
        print(f"Employee record updated with user_id: {user_doc.name}")
        frappe.db.commit()

    except frappe.exceptions.ValidationError as e:
        frappe.throw(_("Validation Error: ") + str(e))
    except frappe.exceptions.DuplicateEntryError as e:
        frappe.throw(_("Duplicate Entry: ") + str(e))
    except Exception as e:
        frappe.db.rollback()
        frappe.log_error(message=str(e), title="Error creating user")
        frappe.throw(_("An unexpected error occurred: ") + str(e))

`

### Fixed Masters:
Pre-defined values for **Branch**, **Region**, **Division**, and **Zone** have been created via customization to maintain system integrity.

