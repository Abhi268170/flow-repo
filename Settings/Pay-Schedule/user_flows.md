# Pay Schedule User Flows

This module governs the fundamental setup flow required to activate the wider payroll engine.

## Primary User Flows
1. **Defining the Base Work Week:**
   - Admin routes to **Settings > Setup & Configurations > Pay Schedule**.
   - Admin locates the `Select your work week` component.
   - Admin clicks individual day blocks (e.g., toggling off SUN and SAT) to perfectly mirror the company's real-world operational schedule.
2. **Establishing the Salary Mathematical Basis:**
   - Admin reviews the `Calculate monthly salary based on` section.
   - Admin selects the radio button for either dynamic calendar days (`Actual days in a month`) or fixed structural days (`Organisation working days`).
   - If fixed, the Admin must select the explicit number of days from the newly activated dropdown menu.
3. **Locking the Output Dispersal Date (Payday):**
   - Admin reviews the `Pay on` constraints.
   - Admin selects the radio button for the desired cadence.
   - If opting for a specific numeric day, they select the date from the inline dropdown menu (e.g., day `5` of every month).
   - Admin clicks **Save** to finalize system setup, effectively unlocking dependent modules like "Pay Runs".
