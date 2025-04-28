# 📄 Sahayog New Branch Setup Project Documentation

Welcome to the documentation for **Sahayog New Branch Setup Project**.

Here you will find complete details about the New Branch Setup module built under the Sahayog system.

---

## Project Overview

**Sahayog New Branch Setup** is a specialized project management module for establishing a new branch office from start to finish.

### Key Goals:
- Centralized planning and tracking of branch setup activities.
- Breakdown of tasks to ensure smooth execution from property acquisition to inauguration.
- Responsible task assignment for seamless project execution.
- Transparent monitoring and efficient collaboration between team members.

---

## Prerequisites

- **Frappe Framework** (branch - version-15)
- **ERPNext Project Module** (branch - version-15)
- **Python**
- **JavaScript**
- **MariaDB 10.6.21**
- Access to the **Sahayog IT Software Team**'s internal development environment.

---

## About Sahayog New Branch Setup

The **Sahayog New Branch Setup** project is built as a **custom solution** tailored specifically for Sahayog’s new branch expansions. This module leverages the **ERPNext Project Management module** and is extended with custom processes and workflows designed to fit the organization’s requirements.

---


## 1. **Custom Project Workflow**
   - A dedicated project is created for each new branch setup.
   - Key stages of the setup process are broken into discrete tasks, ensuring clear accountability.
   - Tasks are assigned to appropriate employees based on their roles.

## 2. Doctype: Project

A **Project** document is created for each new branch. This helps in managing and tracking the high-level details of the new branch setup.

### Purpose:
- To track the overall project details such as timelines, milestones, and status updates.
- Provides an overview of the branch setup process, from initiation to completion.

### Fields Included:

- **Project Name**: The name of the new branch.
- **From Template**: A predefined template for new branch setup, which includes all the necessary tasks and sub-tasks.
- **Zone**: The geographical zone of the new branch.
- **Region**: The specific region in which the branch is located.
- **Division**: The division under which the branch falls.
- **Expected Start Date**: The expected date for the start of the branch setup.
- **Expected End Date**: The expected date for the completion of the branch setup.
- **% Complete Method**: The method for calculating the completion percentage, based on the completion status of tasks.
- **Branch Status**: Automatically updated status based on task completion. The possible values are:
  - **Not Started**: When no tasks are completed.
  - **Under Development**: When some tasks are in progress.
  - **Live**: When all tasks are completed, and the branch is operational.

### Project Manager:
The **Project Manager** is the person responsible for managing the branch setup. This role can only be assigned within the Project doctype and will oversee the task progress, timelines, and completion.

### Notes:
- The **Fields** listed above are currently mandatory, but additional fields may be added or removed as per the project requirements in the future.


## 3. **Doctype: Task**
   - Tasks are created for each key activity in the branch setup process.
   - **Purpose**: To break down the project into smaller, manageable activities.

**Fields Included:**
- **Task Name**: Name of the task.
- **Assigned To**: Employee responsible for completing the task.
- **Status**: Current status of the task (e.g., Open, Working, Completed, Cancelled).
- **Start Date** and **End Date**: The scheduled timeline for the task.
- **Project Link**: Link back to the parent project.

### 4. **Custom Reports**
   - Reports are developed to track the progress of tasks and project completion.
   - These reports help stakeholders keep track of the branch setup status.

**Examples of Reports:**
- **Task Status Report**: Summary of the current status of all tasks.
- **Branch Setup Timeline**: Overview of task deadlines and timelines.
- **Completion Report**: Shows how much of the project has been completed and pending.

### 5. **Custom Workspace**
   - A dedicated **Workspace** created for quick navigation of the New Branch Setup project.
   - Provides easy access to tasks, reports, and project-related documents.

**Workspace Includes:**
- **Project Dashboard**
- **Task List**
- **Reports**
- **Milestone Tracking**

---

## Installation and Setup

1. **Install the Frappe Framework**:
   - Ensure that you have a compatible Frappe Framework setup (version-15).

2. **Install ERPNext**:
   - Use the Frappe command to install ERPNext’s project management module.

3. **Clone the New Branch Setup App**:
   - Clone the custom app developed for the New Branch Setup project:
     ```bash
     git clone https://github.com/sahayog/sahayog_new_branch_setup.git
     ```

4. **Install Custom Modules**:
   - Run the necessary installation commands for any custom modules created for the project:
     ```bash
     bench --site your_site_name install-app sahayog_new_branch_setup
     ```

5. **Configure User Permissions**:
   - Set up user permissions to ensure only authorized users can access or modify certain tasks and projects.

---

## Tutorial

### 1. **Create a New Branch Project**
   - Navigate to the **Project Module** in the ERPNext interface.
   - Click **New Project**.
   - Fill in the required fields such as **Project Name**, **Location**, **Start Date**, and **End Date**.
   - Save the project.

### 2. **Assign Tasks**
   - Go to the **Tasks** section within the project.
   - Create tasks such as **Manpower Recruitment**, **Vendor Allocation**, and others.
   - Assign the task to the respective employee by selecting from the **Assigned To** dropdown.
   - Set the task’s **Start Date**, **End Date**, and **Status**.

### 3. **Track Progress**
   - Monitor the progress of tasks from the **Task List** under the project.
   - View reports like **Task Status Report** and **Completion Report** to stay updated on the project’s progress.

### 4. **Final Handover**
   - Once all tasks are completed and the project is marked as **Ready for Inauguration**, a final handover to the business team is done.

---

## Special Notes
- **This project is currently under development**. Changes can be made as per the evolving requirements during the project lifecycle.
- Feedback from the initial deployments will be taken into account to make improvements.

---

### Summary

- This documentation provides an overview of how the **New Branch Setup** project is managed within Sahayog’s system.
- It covers **Project Creation**, **Task Assignment**, **Tracking**, and **Reports** to help ensure timely completion.
- The setup is designed to be flexible and scalable, able to accommodate new branches and expansion.

---

For any issues or feedback, please contact the **Project Manager** or **Task Manager**.
