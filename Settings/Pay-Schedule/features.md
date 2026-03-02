# Pay Schedule Features

The Pay Schedule module is the most critical foundational setting in the payroll system, establishing the core temporal rules used by the payroll computation engine.

## Key Features
- **Work Week Definition:** Customizes the organizational working calendar, permitting admins to explicitly define which days (e.g., Monday-Friday) are standard working days versus weekends.
- **Salary Computation Basis Engine:** Determines the mathematical denominator for per-day salary calculations. 
  - Allows deriving the rate based on the *Actual days in a month* (e.g., /31 in Jan, /28 in Feb).
  - Alternatively, allows forcing a fixed structural denominator (e.g., always `/22` or `/30` days) regardless of the calendar month.
- **Payday Scheduling:** Defines the structural target date for salary disbursement, offering options for dynamic end-of-month processing or static specific dates (e.g., the 5th of every month).
- **Holiday Adjustment Logic:** Incorporates an automated shifting logic; if a fixed payday lands on a designated weekend or holiday, the system guarantees payment on the *previous* working day.
- **Gatekeeper Status:** Most other active payroll modules (like Pay Runs or Salary Revision) remain locked/inactive until this configuration is explicitly saved and committed.
