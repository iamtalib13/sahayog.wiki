Welcome to the documentation for **Sahayog CRM**.

Here you will find complete details about the CRM module built under the Sahayog system.

---

## CRM Overview

Sahayog CRM is a specialized module for lead tracking and management.

Key goals:
- Track leads throughout their lifecycle
- Assign leads to specific employees
- Manage product-wise lead mapping
- Increase team productivity through centralized management

---


## Prerequisites
- Frappe Framework (branch - version-15)
- Frappe CRM (branch - main)
- Python
- JavaScript
- MariaDB 10.6.21

---

## Getting Started
Navigate through the sidebar to find guides, module overviews, and how-tos.

### Custom Module

A custom module named **SCRM (Sahayog CRM)** was created to enhance the functionality of lead management and product tracking.

- **Custom DocTypes**: The module includes custom DocTypes such as **Product**.
- **Scripts and Pages**: Custom scripts and pages were developed to support the integration of products with leads, including handling mandatory product selection when creating a lead.
- **Lead Management**: The module helps in associating leads with specific products, enabling better product-wise tracking.

All necessary components like custom DocTypes, scripts, report, dashboard, and workspace were developed under this module, ensuring seamless integration between the product management system and the lead tracking system.

---

### Doctypes

The following **custom doctypes** are created under the **SCRM** module:

- **Product**: Manages products with fields like **Product Code** and **Product Name**.

---

### Custom Fields

Under the **CRM Lead** Doctype, several custom fields were added to enhance lead management. These fields enable the integration of product and branch details with each lead, making product-wise tracking mandatory during lead creation.

The following **custom fields** were added to the **CRM Lead** Doctype:

```json
[
  {
    "label": "Product",
    "fieldname": "custom_product",
    "fieldtype": "Link",
    "insert_after": "custom_sahayog_tab_break",
    "reqd": 1,
    "options": "Product",
    "ignore_user_permissions": true
  },
  {
    "label": "Product Name",
    "fieldname": "custom_product_name",
    "fieldtype": "Data",
    "insert_after": "custom_product",
    "fetch_from": "custom_product.product_name"
  },
  {
    "label": "Lead Owner Branch",
    "fieldname": "custom_lead_owner_branch",
    "fieldtype": "Link",
    "insert_after": "custom_product_name",
    "options": "Branch",
    "ignore_user_permissions": true
  }
 {
                "label": "Escalation Matrix",
                "fieldname": "custom_escalation_matrix",
                "fieldtype": "Table",
                "insert_after": "custom_lead_owner_branch",
                "options": "Escalation Matrix",
                
             },
             {
                "label": "Escalated To",
                "fieldname": "custom_escalated_to",
                "fieldtype": "Data",
                "insert_after": "custom_escalation_matrix",
                "ignore_user_permissions": True,

             },
             {
                "label": "Escalated To User",
                "fieldname": "custom_escalated_to_user",
                "fieldtype": "Data",
                "insert_after": "custom_escalated_to",
                "ignore_user_permissions": True,
             },

                { 
                "label": "Customer Type",
                "fieldname": "custom_customer_type",
                "fieldtype": "Select",  
                "insert_after": "custom_escalated_to_user",
                "options": "\nIndividual\nCorporate",

                },

                {
                    "label": "Zone",
                    "fieldname": "custom_zone",
                    "fieldtype": "Link",
                    "insert_after": "custom_customer_type",
                    "options": "Zone",
                },

                {
                    "label": "Region",
                    "fieldname": "custom_region",
                    "fieldtype": "Link",
                    "insert_after": "custom_zone",
                    "options": "Region",
                }
]
```


These custom fields ensure that each lead is associated with the correct product, product name, and the branch of the person who created the lead, enabling more efficient tracking and management of leads.

These custom fields were added via a patch file, which can be found in the following [GitHub link](https://github.com/iamtalib13/sahayog/blob/version-15/sahayog/patches/custom_fields/add_custom_fields_for_lead.py).

This patch file automates the process of adding these fields to the **CRM Lead** Doctype, ensuring consistency and ease of deployment across the system.

---

### Report

#### 📈 Lead Conversion Rate Report

The **Lead Conversion Rate Report** is a Script Report added under the **SCRM** module.

This report helps in tracking:
- The total number of leads assigned to or owned by the current user.
- The number of leads that have been successfully converted.
- The lead conversion rate (%) calculated as:
  
  > **Conversion Rate (%) = (Converted Leads / Total Leads) × 100**

📋 Key Features
- **User-specific** data: Each user sees only their own leads (where they are Lead Owner or Assigned user).
- **Filter### 📋 Key Features
- **User-specific** data: Each user sees only their own leads (where they are Lead Owner or Assigned user).
- **Filters available**:
  - **Status**: Filter leads by their current status.

📊 Report Columns
| Metric                | Value |
|------------------------|-------|
| Total Leads            | Number |
| Converted Leads        | Number |
| Conversion Rate (%)    | Percentage |

📂 Script Location
This report is implemented through a Script Report in the SCRM module.

- **Report Name**: `conversion_rate_report`
- **GitHub Reference**: [conversion_rate_report.py](https://github.com/iamtalib13/sahayog/blob/version-15/sahayog/scrm/report/conversion_rate_report/conversion_rate_report.py)

📑 Notes
- If no leads are found, the conversion rate is shown as 0%.
- Only leads relevant to the logged-in user are considered.

---

### Dashboard 

In the Sahayog CRM portal, two primary lead views have been created:

- **My Leads**
  - Leads owned by the logged-in user.
- **Assigned To Me**
  - Leads assigned to the logged-in user via the `_assign` field.

Both views are presented in a customized portal page under the CRM module for quick user access.

---

### Workspace

The **Sahayog CRM** workspace is role-based.

Currently assigned to:
- Sales User role

Upcoming additions:
- Senior Sales Executive
- Sales Manager
- Sales Coordinator
- Business Development Executive
- Branch Manager

This will allow all sales team members to access CRM features from a centralized workspace.

**Key Features in the Workspace:**

1. **Shortcut Link to CRM Portal**:
   - A shortcut link labeled **CRM Portal** allows users to easily navigate to the CRM portal.

2. **Status Wise Leads**:
   - A **chart** that shows the distribution of leads according to their current status (e.g., Pending, Converted, etc.).
   - **Chart Name**: Status Wise Leads

3. **Conversion Rate Report**:
   - A **chart** displaying the lead conversion rate, showing the percentage of converted leads in comparison to the total number of leads.
   - **Chart Name**: Conversion Rate Report





