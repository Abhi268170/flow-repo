# Salary Components UI Structure

This outlines the interface design used to manage the complex data associated with Salary Components.

## Key UI Components
- **Global Settings Top Bar:** Standard settings navigation including search and the `Close Settings` exit hook.
- **Contextual Sidebar:** Highlighting `Salary Components` grouped logically alongside `Pay Schedule` and `Statutory Components`.
- **Primary Header View:**
  - Clear "Salary Components" title block.
  - A split-button component for `Add Component`, containing a primary click target and a dropdown caret.
  - **Dropdown Action Menu:** When triggered, reveals the creation types: `Earning`, `Correction`, `Benefit`, `Deduction`, and `Reimbursement`.
- **Sub-Navigation Tab Bar:** A horizontal menu driving the content of the data table below it. Contains tabs for `Earnings`, `Deductions`, `Benefits`, and `Reimbursements`. The active tab features a thick bottom border indicator.
- **Contextual Information Banner:** An orange-tinted alert box dynamically updating to explain the business rules of the currently selected tab.
- **Component Data Table (Dynamic per Tab):**
  - **Name Column:** Hyperlinked text of the specific component (e.g., "Fuel Reimbursement").
  - **Type Column:** E.g., Reimbursement Type, Earning Type.
  - **Constraint Columns:** Varies by tab (e.g., `Maximum Reimbursable Amount` for Reimbursements, or `Calculation Type` for Earnings).
  - **Status Column:** Displays `Inactive` tags for deprecated components.
  - **Row Action Menu:** `...` icon allowing state toggling or component deletion.
