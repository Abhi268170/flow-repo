# Salary Revision Features

The Salary Revision sub-module is a gatekeeper for ensuring that permanent compensation changes are authorized before they impact standard calculation engines.

## Key Features
- **Compensation History Oversight:** A dedicated view for administrators to track and manage changes uniformly made to an employee's core pay structure.
- **Approval Queue:** Review proposed salary increments (e.g., resulting from annual appraisals or role changes) against original CTCs.
- **Effective Date Binding:** Revisions are inextricably tied to an "Effective Date". The system uses this to determine when the new structure should apply for pro-rated payroll runs.
- **Strict Setup Prerequisites:** This feature remains locked (forcing a "Complete Setup" action) until foundational elements like the generic Organizational "Pay Schedule" are fully configured.
