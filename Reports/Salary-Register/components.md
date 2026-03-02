# Salary Register Components

This details the structural elements comprising the analytical reporting interface.

## Key UI Components
- **Global Frame Integration:** Maintains the standard dark leftmost navigation bar active on the `Reports` module, juxtaposed with the standard top utility strip featuring global search and account management icons.
- **Report Control Bar:** A sticky horizontal toolbar persisting immediately below the top utility strip, heavily populated with interactive tools:
  - **Menu Toggle:** A left-aligned hamburger icon to collapse/expand contextual report menus.
  - **Date Dimension Picker:** A stylized input combining a calendar icon with the currently active string (e.g., `Mar 2026`), governing the primary query variable.
  - **Granularity Toggle:** A standard UI checkbox specifically labeled `Include Employee Details`.
  - **Advanced Query Link:** Clickable blue hyperlinked text stating `Customize Report` (with leading gear icon) that likely triggers a modal or expandable filtering tray.
  - **Reporting Actions:** A right-aligned `Export as` dropdown button for generating external files, and a circular `x` close button to return to the root Reports directory.
- **Document Rendering Canvas:**
  - **Formal Letterhead Area:** Centered typography displaying the organization name (e.g., `Lurio.ai`) stacked above the formal report title matching the dimension picker (e.g., `Salary Register for March, 2026`).
  - **State Rendering (Empty State depicted):** When the query returns zero results, the canvas elegantly renders a centered, muted informational string: `You haven't paid any employees in this period.` rather than presenting a broken or confusing empty data grid.
