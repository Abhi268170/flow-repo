# Pay Schedule Components

This document details the interface components utilized on the Pay Schedule configuration page.

## Key UI Components
- **Contextual Sidebar Navigation:** Organized under "Organisation Settings > Setup & Configurations", highlighting the "Pay Schedule" tab to indicate the current functional area.
- **Module Canvas Header:** Displays the bold "Pay Schedule" title.
- **Work Week Selector Constraint UI:**
  - A horizontal row of seven toggleable segments representing `SUN` through `SAT`.
  - Active days present with a distinct background color (light blue), while inactive days remain white.
- **Computation Basis Block:**
  - **Radio Group Constraint:** Two mutually exclusive options: "Actual days in a month" and "Organisation working days".
  - **Contextual Dropdown:** A "Select" dropdown containing day counts (linked to the "Organisation working days" layout) that activates only when its parent radio button is checked.
- **Payday Configuration Block:**
  - **Radio Group Constraint:** Two options for "the last working day..." versus "day [X] of every month".
  - **Inline Date Picker:** A numeric dropdown (1-31) embedded directly into the sentence structure of the second option.
- **Information Panel:** A bolded note (`Note: When payday falls on a non-working day...`) providing transparency into the underlying compliance engine's behavior.
- **Validation Footer:** Contains the primary blue `Save` button accompanied by a persistent red validation string `All fields are mandatory`.
