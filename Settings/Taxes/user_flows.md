# Taxes User Flows

This outlines the initialization flow required to make the organization legally compliant within the payroll system.

## Primary User Flows
1. **Initial Tax Setup Setup:**
   - Admin navigates to **Settings > Taxes > Tax Details**.
   - Admin enters the company's officially registered **PAN**. The system validates the `AAAAA0000A` pattern.
   - Admin inputs the corresponding **TAN**.
   - Admin refers to official documents to properly divide and input the 4-part **AO Code**.
2. **Assigning the Legal Deductor:**
   - Admin scrolls to the **Tax Deductor Details** block.
   - Admin selects the **Employee** radio button.
   - Using the searchable dropdown, the Admin locates and selects the HR Head or Finance Director responsible for tax compliance.
   - Admin provides the deductor's **Father's Name** to satisfy form requirements.
   - Admin clicks the primary **Save** button.
   - The system locks in these variables for usage across subsequent pay cycle computations and end-of-year Form 16 generations.
