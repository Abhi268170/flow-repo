# Proof Of Investments (POI) Components

This document outlines the structural UI components of the Proof Of Investments page.

## Key UI Components
- **Header View Selector:** A large primary dropdown menu locating at the top-left to toggle queue states:
  - All Investments
  - Approval Pending Investments
  - Yet To Confirm Investments
  - Approved Investments
- **Tax Filter Bar:** 
  - **Fiscal Year Dropdown:** Isolates submissions to a specific financial year.
  - **Tax Regime Dropdown:** Filters submissions based on Old or New regime opt-ins.
  - **Employees Search:** A type-ahead dropdown to filter by specific employee names or IDs.
- **Action Menu:** A `...` (More Options) icon containing the critical "Release POI" action.
- **Empty State Illustration:** A visual indicator and instructional text displayed when no submissions are present or the feature is locked.
- **Configuration Modal:** A system dialog/popup that interrupts the user if they attempt to "Release POI" without first mapping the organizational "Pay Schedule".
