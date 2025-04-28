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

## Sahayog CRM Customization Overview

This section covers the customization added to the **Sahayog CRM** module to improve lead management and product tracking.

### Key Customization Features:
- **Product Management in Leads**: Custom fields to link leads with products.
- **Mandatory Product Selection**: Ensuring a product is always associated with a lead.
- **Custom Fields in CRM Lead**: Additional fields such as **Product**, **Product Name**, and **Lead Owner Branch**.

---

## Product Doctype Setup

The **Product** doctype was created to manage product details, including **Product Code** and **Product Name**. This doctype is used to link products with leads and ensure that the products are tracked effectively.

### Key Fields in Product Doctype:
- **Product Code**: A unique identifier for each product.
- **Product Name**: The name of the product that will be associated with the leads.

---

## Creating Custom Fields in CRM Lead

To associate products with leads, custom fields were added to the **CRM Lead** doctype.

### Custom Fields Added:
1. **Product Field**: A mandatory field that links to the **Product** doctype, allowing the user to select a product.
2. **Product Name Field**: Automatically fetches the **Product Name** based on the selected product.
3. **Lead Owner Branch**: Allows users to link the lead to a specific branch within the organization.

---

## Lead Creation Process and Product Linking

The lead creation process was modified to include product selection. The product field is now mandatory, ensuring that every lead is associated with a specific product before it can be saved.

### Workflow:
- **Product**: Mandatory field for selecting a product from the **Product** doctype.
- **Product Name**: Automatically fetched based on the selected product.
- **Lead Owner Branch**: A field for linking the lead to a specific branch.

---

## Data Fetching Mechanism

The **Product Name** is automatically fetched when a product is selected in the **CRM Lead**. This is achieved through the **fetch_from** property, which pulls the **Product Name** from the selected product record.

---
