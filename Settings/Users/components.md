# Users Components

This outlines the structural composition of the Users settings interface.

## Key UI Components
- **Global Administrative Header:** Features the standard configuration tools including the "All Settings" return button, Global Configuration Search, and "Close Settings" loopback.
- **Categorized Sidebar Utility:** Left-hand navigation panel organizing settings into meta-groups (Organisation Settings, Module Settings, Extensions & Developer Data). The "Users and Roles" accordion is expanded, actively highlighting the "Users" sub-tab.
- **Module Control Header:**
  - Standard bold "Users" title.
  - A primary Action Button colored blue: `Invite User`.
- **System Users Data Table:** A structured grid spanning the main content area encompassing the following columns:
  - **USER DETAILS:** A composite column displaying an image avatar, a hyperlinked Full Name, and the associated email address stacked cleanly.
  - **ROLE:** A text field displaying the assigned security group (e.g., Admin).
  - **STATUS:** A color-coded text indicator (e.g., a green `ACTIVE` label).
  - **Action Menu:** A trailing `...` icon button at the end of each row providing a dropdown of isolated actions specific to that user record.
