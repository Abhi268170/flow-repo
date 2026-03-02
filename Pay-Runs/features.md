# Pay Runs Features

The Pay Runs module handles the actual computation and disbursement of employee salaries for a given cycle.

## Key Features
- **Run Payroll Engine**: The primary function to compute taxes, deductions, and net pay for the active pay schedule.
- **Setup Compliance Enforcer**: A system-level blocker that ensures all statutory and organizational prerequisites (e.g., configuring tax info and pay schedules) are met before allowing the first payroll run.
- **Payroll History Auditing**: A dedicated log of all finalized, past pay runs. This ensures compliance and provides historical reporting data.
- **Contextual Help**: A dynamic helper system built directly into the payroll calculation view to assist with complex tax scenarios.
