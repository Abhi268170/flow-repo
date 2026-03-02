# Add Employee Features

The Add Employee module dictates the primary onboarding pipeline to ingest a single employee record into the payroll registry.

## Key Features
- **Guided Milestone Onboarding:** Enforces a structured, sequential 4-step wizard (Basic Details -> Salary Details -> Personal Details -> Payment Information) to ensure holistic data capture without overwhelming the HR admin.
- **Strict Data Validation:** Critical identifying fields (First Name, Work Email, Employee ID, Date of Joining) and structural fields (Gender, Work Location, Designation, Department) are marked with mandatory asterisks (`*`) preventing orphaned or unprocessable profiles.
- **Relational Data Mapping:** Dropdowns seamlessly fetch data generated previously in the "Settings" module (e.g., retrieving active designations or defined work locations) to map the employee to the organizational hierarchy.
- **Statutory Flagging:** Contains a specialized checkbox (`Employee is a Director/person with substantial interest...`) to trigger specific compliance or taxation logic deeper in the payroll engine.
- **Employee Portal Orchestration:** Houses the initial trigger to invite the employee to the self-service portal, enabling downstream workflows like IT declaration submissions.
