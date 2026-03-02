# Import Employees Components

This dictates the UI strategy for generating a clean, fault-tolerant bulk data entry flow.

## Key UI Components
- **Global Dark Sidebar:** Left-aligned vertical navigation menu, highlighting "Employees" as the active primary domain.
- **Main Canvas Header:** Clear title stating `Employee Basic Details - Select File` denoting this as Phase 1 of a multi-phase wizard.
- **Template Download Banner:** Preceding the upload zone, containing direct hyperlink text for `.csv format` and `.xls format` sample files.
- **Primary Upload Dropzone:**
  - A large rectangular container outlined with a dashed border.
  - Features an explicit cloud/upload vector icon.
  - Instructional text indicating "Drop files here or click here to upload".
  - Subtext dictating the constraints: `Maximum File Size: 5 MB | File Format: CSV or TSV or XLS`.
- **Configuration Form Elements:**
  - **Duplicate Handling Selection:** Two vertically stacked radio buttons labeled `Skip` and `Overwrite`.
  - **Character Encoding Input:** A searchable `<select>` element initially bounded to `UTF-8 (Unicode)`.
- **"Things to Note" Helper Panel:**
  - A right-docked, distinctly sectioned bounding box.
  - Houses a bulleted list of high-priority dependencies (e.g., mapping dates correctly).
- **Action Footer:**
  - Contains the primary blue **Next** button to advance to the Data Mapping phase, paired with a white **Cancel** button to abort.
