# Salary Revision Components

This document details the UI components and layout strategies employed in the Salary Revision module.

## Key UI Components
- **Sidebar Navigation:** Approvals accordion uniquely highlighting "Salary Revision" to ground the user in the sub-module.
- **Top Metadata Bar:** Houses the primary search bar, generic trial limits, organization selector, utility icons (Setting/Notifications), and the User Profile dropdown.
- **Setup Prompt (Empty State Variant):**
  - Displays a large, centered vector illustration demonstrating a system setup concept.
  - A definitive warning header: "There are a few things that need your attention."
  - An explanatory subtext indicating the dependency on the "pay schedule" setup.
  - A primary blue CTA button labeled **"Complete Setup"**.
- **Data Table (Expected when active):** While currently blocked by the empty state, this component traditionally houses columns for the Employee Name, Previous CTC, Proposed CTC, and corresponding Effective Revision Dates alongside Approval status toggles.
