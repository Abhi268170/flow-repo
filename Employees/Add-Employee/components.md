# Add Employee Components

This outlines the UI layout strategy for the primary employee ingestion form.

## Key UI Components
- **Global Dark Sidebar:** The persistent left-hand navigation menu distinguishing the main modules (Dashboard, Employees, Pay Runs, Approvals, Reports, Settings). "Employees" is actively highlighted.
- **Top Utility Bar:** Contains global search, a dynamic account trial notification string, organization switcher, notifications, settings gear, and user profile avatar.
- **Module Header:** Centered title displaying "Add Employee".
- **Progress Stepper Bar:** A horizontal graphical indicator mapping the user's progress:
  - `(1) Basic Details` (Active, highlighted in blue)
  - `(2) Salary Details` (Disabled/Pending)
  - `(3) Personal Details` (Disabled/Pending)
  - `(4) Payment Information` (Disabled/Pending)
- **Form Canvas (Basic Details View):**
  - **Employee Name row:** Grouped text inputs for First Name (*), Middle Name, Last Name.
  - **Grid Layout row 1:** Employee ID (*) adjacent to Date of Joining (*).
  - **Grid Layout row 2:** Work Email (*) adjacent to Mobile Number.
  - **Standalone Checkbox:** "Employee is a Director/person with substantial interest in the company." accompanied by an informational tooltip icon.
  - **Dropdown Grid row 1:** Gender (*) adjacent to Work Location (*).
  - **Dropdown Grid row 2:** Designation (*) adjacent to Department (*).
- **Navigation Footer:** (Usually containing 'Save and Continue' and 'Cancel' actions) placed at the bottom bounds of the scrolling form.
