# Proof Of Investments (POI) User Flows

The POI page dictates the workflows surrounding mandatory tax compliance checks.

## Primary User Flows
1. **Releasing the POI Window:**
   - Admin clicks the **More** (three dots) icon and selects **Release POI**.
   - System redirects to the POI Preferences page.
   - Admin clicks **Release Proof Of Investments** to trigger notifications to employees.
   - *(Exception Flow)* If the Pay Schedule is not set, a modal blocks the action and prompts the admin to complete the configuration first.
2. **Reviewing and Approving Submissions:**
   - Admin sets the View Selector to **Approval Pending Investments**.
   - Admin selects an employee's row.
   - Admin verifies the attachment (e.g., rent receipt, 80C premium) against the declared value.
   - Admin clicks **Approve** or **Reject** with an optional comment.
3. **Admin Proxy Submission:**
   - Admin navigates to the core **Employees** directory.
   - Admin opens an Employee Profile > clicks the **Investments** tab > selects **Proof of Investments**.
   - Admin manually inputs the form data and uploads the physical receipt on behalf of the employee.
