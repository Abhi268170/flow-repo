# Taxes Components

This defines the UI components utilized within the Tax Details configuration page.

## Key UI Components
- **Settings Header:** The standardized `All Settings` navigation block natively displaying the global search input.
- **Segmented Sidebar:** The left-hand menu showing the "Taxes" menu expanded to reveal the specific "Tax Details" sub-module.
- **Main Scrolling Canvas:**
  - **Module Title:** "Tax Details"
  - **Contextual Help Icon:** A floating `?` icon on the right edge providing tooltips specific to Indian tax jargon.
- **Organisation Tax Details Section:**
  - **PAN Input field:** Mandatory text field with inline regex formatting hints (`Format: AAAAA0000A`).
  - **TAN Input field:** Standard text input for the 10-digit TAN.
  - **TDS Circle / AO Code Block:** A composite UI component splitting the code into four distinct numeric/alphanumeric boxes separated by slashes (`AAA / AA / 000 / 00`).
  - **Tax Payment Frequency:** A read-only or static dropdown input locked primarily to "Monthly".
- **Tax Deductor Details Section:**
  - **Deductor's Type Toggle:** Native HTML radio buttons letting the user pivot between "Employee" and "Non-Employee".
  - **Deductor's Name Combobox:** A search-enabled dropdown menu, linked directly to the Employee directory (if "Employee" is selected).
  - **Father's Name Input:** Standard text field.
- **Action Footer:**
  - Bottom-aligned layout containing the primary blue `Save` button to commit the form data.
