# Departments Components

This document outlines the UI construction of the Departments settings module.

## Key UI Components
- **Global Header (Common):** Includes the "Close Settings" loopback and global search.
- **Contextual Navigation (Sidebar):** Left-aligned collapsible menu under Organisation Settings, with the "Departments" tab displaying active state styling.
- **Module Header:** 
  - Standardized "Departments" structural title.
  - A primary blue `+ New Department` call-to-action button.
  - An adjacent `Import` tool icon (square button with a downward arrow).
- **Empty State Container:**
  - A central vector illustration depicting abstract organizational structuring.
  - A bold declarative header: "Enhance organisation structure with new departments".
  - Secondary instructional text describing the core usage pattern.
  - Inline CTA buttons mirroring the header actions: `+ New Department` and an explicit `[Download icon] Import` button.
- **New Department Form (Modal Dialog):** 
  - **Department Name:** Mandatory text field.
  - **Department Code:** Optional alphanumeric identifier.
  - **Description:** Multi-line text area capped at 250 characters.
- **Import Interface:**
  - Drag-and-drop file upload zone.
  - Character encoding selector.
  - A visual progress pipeline (Upload > Map > Preview).
