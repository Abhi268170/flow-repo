# EPF Summary Components

This defines the physical layout of the EPF Reporting interface.

## Key UI Components
- **Global Constraints:** Standard top navigation bar and collapsing left sidebar bounding the analytical viewport.
- **Report Control Bar:** A sticky secondary header housing temporal and manipulative controls:
  - **Menu Toggle:** Hamburger icon ensuring maximum screen real estate for wide data tables.
  - **Temporal Filter Dropdown:** A native select input (displaying e.g., "Previous Month") to adjust the query timeframe.
  - **Customization Hook:** Blue `Customize Report` hyperlink for advanced dimension filtering (like isolating a specific company branch).
  - **Output Generation Action:** The `Export as` dropdown menu (typically yielding PDF or spreadsheet logic).
  - **Exit Node:** A circular `x` button routing back to the main Reports directory.
- **Report Formal Header:** 
  - Centered typography presenting the Company Name (`Lurio.ai`).
  - Emphasized Document Title (`EPF Summary`).
  - Explicitiy declared date range subtext (`Contribution period from 01/02/2026 to 28/02/2026`).
- **Data Table Construct:** A responsive, horizontally-scrolling grid containing distinct column schemas:
  - `ID` (Internal mapping)
  - `NAME` (Employee Identity)
  - `PF ACCOUNT NUMBER` (Statutory mapping)
  - `UAN` (Universal Account Number)
  - `PF WAGE` (The exact monetary base the percentage was derived against)
  - `EMPLOYEES' CONTRIBUTION` (A grouped super-header) breaking down into:
    - `PF AMOUNT` (Mandatory fraction)
    - `VPF AMOUNT` (Voluntary fraction)
- **Empty State Container:** A simple text node (`No PF was contributed during this period.`) rendering mid-canvas when the temporal query yields null data.
