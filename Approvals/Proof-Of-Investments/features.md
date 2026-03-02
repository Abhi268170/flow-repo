# Proof Of Investments (POI) Features

The Proof Of Investments module is critical for year-end tax computations (TDS), allowing admins to verify employee claims.

## Key Features
- **Employee Proof Submission Tracking:** Centralized queue to monitor the documents employees upload against their tax-saving declarations.
- **Investment Review & Verification:** Provides a side-by-side view for administrators to review submitted receipts, approve valid claims, or reject invalid ones.
- **Status Tracking:** Tracks the lifecycle of a POI submission (e.g., "Submitted" -> "Admin Review" -> "Approved/Rejected").
- **Release Management (POI Window):** Administrators can "Release POI" to broadcast and open a time-limited submission window for employees (requires Pay Schedule to be configured).
- **Admin Proxy Submission:** A fallback mechanism allowing administrators to upload proofs on behalf of employees directly via the employee profile.
- **Tax Saving Integration:** Tightly coupled with the core payroll engine; approved investment proofs dynamically reduce the aggregate taxable income.
