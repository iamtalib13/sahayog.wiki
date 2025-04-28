Welcome to the documentation for **Sahayog CRM**.

Here you will find complete details about the CRM module built under the Sahayog system.

## CRM Overview

Sahayog CRM is a specialized module for lead tracking and management.

Key goals:
- Track leads throughout their lifecycle
- Assign leads to specific employees
- Manage product-wise lead mapping
- Increase team productivity through centralized management

## Prerequisites
- Frappe Framework (branch - version-15)
- Frappe CRM (branch - main)
- Python
- JavaScript
- MariaDB 10.6.21

## Getting Started
Navigate through the sidebar to find guides, module overviews, and how-tos.

### Custom Module

A custom module named **SCRM (Sahayog CRM)** was created to enhance the functionality of lead management and product tracking.

- **Custom DocTypes**: The module includes custom DocTypes such as **Product**.
- **Scripts and Pages**: Custom scripts and pages were developed to support the integration of products with leads, including handling mandatory product selection when creating a lead.
- **Lead Management**: The module helps in associating leads with specific products, enabling better product-wise tracking.

All necessary components like custom DocTypes, scripts, report, dashboard, and workspace were developed under this module, ensuring seamless integration between the product management system and the lead tracking system.

### Doctypes

The following **custom doctypes** are created under the **SCRM** module:

- **Product**: Manages products with fields like **Product Code** and **Product Name**.


### Custom Fields

Under the **CRM Lead** Doctype, several custom fields were added to enhance lead management. These fields enable the integration of product and branch details with each lead, making product-wise tracking mandatory during lead creation.

The following **custom fields** were added to the **CRM Lead** Doctype:

`json

 {
                "label": "Product",
                "fieldname": "custom_product",
                "fieldtype": "Link",
                "insert_after": "custom_sahayog_tab_break",
                "reqd": 1,
                "options": "Product",
                "ignore_user_permissions": True,
               
            },

            {
                "label": "Product Name",
                "fieldname": "custom_product_name",
                "fieldtype": "Data",
                "insert_after": "custom_product",
                "fetch_from": "custom_product.product_name",
               
            },

            {
                "label": "Lead Owner Branch",
                "fieldname": "custom_lead_owner_branch",
                "fieldtype": "Link",
                "insert_after": "custom_product_name",
                "options": "Branch",
                "ignore_user_permissions": True,
        
            }`

- **Product**:
  - **Field Type**: Link
  - **Description**: This field allows the selection of a product for the lead. It is linked to the **Product** Doctype, making it mandatory to select a product when creating a lead.
  - **Field Name**: `custom_product`
  - **Insert After**: `custom_sahayog_tab_break`
  - **Required**: Yes
  - **Options**: Product

- **Product Name**:
  - **Field Type**: Data
  - **Description**: This field automatically fetches and displays the name of the product associated with the lead. It fetches the value from the selected **Product** field.
  - **Field Name**: `custom_product_name`
  - **Insert After**: `custom_product`
  - **Fetch From**: `custom_product.product_name`

- **Lead Owner Branch**:
  - **Field Type**: Link
  - **Description**: This field allows the selection of a branch that owns the lead. It represents the branch of the person who created the lead. It is linked to the **Branch** Doctype.
  - **Field Name**: `custom_lead_owner_branch`
  - **Insert After**: `custom_product_name`
  - **Required**: No
  - **Options**: Branch

These custom fields ensure that each lead is associated with the correct product, product name, and the branch of the person who created the lead, enabling more efficient tracking and management of leads.

These custom fields were added via a patch file, which can be found in the following [GitHub link](https://github.com/iamtalib13/sahayog/blob/version-15/sahayog/patches/custom_fields/add_custom_fields_for_lead.py).

This patch file automates the process of adding these fields to the **CRM Lead** Doctype, ensuring consistency and ease of deployment across the system.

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


### Dashboard 

### Workspace

