# Taxes (Tax Details) Features

The Tax Details module under Settings forms the compliance backbone of the Zoho Payroll system, capturing essential organizational identifiers required for statutory processing in India.

## Key Features
- **Statutory Identity Management:** Centralized repository to input the organization's mandatory Permanent Account Number (PAN) and Tax Deduction and Collection Account Number (TAN).
- **Format Validation Control:** The system enforces strict formatting rules on statutory strings (e.g., ensuring PAN matches the `AAAAA0000A` pattern) to prevent downstream filing errors.
- **TDS Circle / AO Code Routing:** Dedicated, segmented fields to capture the precise Assessing Officer (AO) details, ensuring tax deposits are routed to the correct regional tax jurisdiction.
- **Tax Deductor Profiling:** Allows the organization to legally define the specific individual (internal employee or external agent) responsible for the deduction and remittance of taxes.
- **Statutory Linkages (Father's Name):** Captures the deductor's Father's Name—a unique requirement for auto-populating specific Indian statutory forms like Form 24Q or Form 16.
- **Payment Frequency Definition:** Displays the global cadence (e.g., "Monthly") for statutory tax remittance.
