# Salary Components User Flows

The Salary Components workflows detail the structural definition of how money moves into and out of an employee's paycheck.

## Primary User Flows
1. **Defining a New Core Earning (e.g., HRA):**
   - User navigates to **Settings > Salary Components**.
   - User clicks the **Add Component** dropdown and selects **Earning**.
   - In the modal, they name it "House Rent Allowance".
   - They set the `Calculation Type` to `% of Basic`.
   - They specify the exact multiplier (e.g., `50%`).
   - They toggle the appropriate statutory checkboxes (e.g., checking it as taxable) and click **Save**.
2. **Configuring Reimbursable Allowances:**
   - User navigates to the **Reimbursements** tab to view the active list.
   - User identifies "Telephone Reimbursement" and clicks its Name hyperlink.
   - Within the configuration overlay, they locate the `Maximum Reimbursable Amount` constraint.
   - They input a fixed numeric limit to stop excessive claim processing automatically.
   - User saves the updated schema.
3. **Deprecating Historical Pay Structures:**
   - User locates a legacy pay component in the table.
   - User clicks the trailing **More Options (...)** icon.
   - User triggers the **Mark as Inactive** function. The row updates with an `Inactive` badge, hiding it from future salary structure templates while preserving the history for past payslips.
