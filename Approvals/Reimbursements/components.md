# Reimbursements Components

This document outlines the UI construction of the Reimbursements Approval page.

## Key UI Components
1. **Sidebar Menu:** The standard left-hand navigation, with the "Approvals" accordion expanded, highly highlighting "Reimbursements" as the active route.
2. **Page Header:**
    - **View Dropdown:** A large title "All Claims" with a dropdown caret indicating interchangeable view states.
    - **Action Bar:** Includes the primary blue `+ Add` button for manual entry, a `...` (More Actions) button, and a Filter funnel icon.
3. **Filter Bar:**
    - **Claim Month Picker:** Native dropdown mapping to financial periods (e.g., Mar 2026).
    - **Employee Selector:** A combobox to "Select an Employee" to isolate specific requests.
    - **Clear Filter Toggle:** A red `x Clear Filter` text button that appears dynamically when filters are applied.
4. **Empty State Component:** 
    - A stylized vector graphic of an employee finding an empty box.
    - A bold text label "No results found".
    - Instructional subtext "Looks like you don't have any results for the filter applied".
5. **Add Claim Form (Modal/Overlay):**
    - Features searchable employee dropdown.
    - An interactive data grid for capturing multiple bills containing Type, Date, Bill Number, Amount fields, and an Attachment area.
