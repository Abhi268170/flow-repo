# EPF Summary User Flows

The EPF Summary supports the critical workflow of verifying and extracting data for monthly government remittance.

## Primary User Flows
1. **Executing the Baseline Statutory Review:**
   - Admin routes to the **Reports** module.
   - Specifically operating under the "Statutory Reports" section, Admin selects **EPF Summary**.
   - The platform auto-generates the table structure for the most recently concluded pay period.
2. **Auditing Specific Timeframes:**
   - Need arising to check a historical discrepancy, Admin clicks the `Current Month` or `Previous Month` dropdown widget.
   - Admin selects a custom predefined range or inputs concrete From/To dates.
   - The UI re-fetches and renders the specific contribution data matching that span.
3. **Validating Data Integrity:**
   - Admin leverages the global search bar (top left) or specific report customization filters to locate a specific employee (e.g., verifying a new hire's correctly mapped UAN or newly injected VPF percentage).
4. **Extracting for Government Compliance:**
   - Post-verification of all totals, Admin interacts with the `Export as` trigger.
   - Admin chooses a machine-readable format compatible with their local accounting software or the EPFO web portal.
   - The data payload is downloaded linearly.
