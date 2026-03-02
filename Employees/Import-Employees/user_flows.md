# Import Employees User Flows

This outlines Phase 1 of the structured bulk data importation capability.

## Primary User Flows
1. **Preparing the Data Context:**
   - Admin routes to the **Employees** module and triggers the **Import Employees** workflow.
   - Admin observes the "Things to Note" panel and verifies that pre-requisite infrastructure (like distinct Work Locations in `Settings > Work Locations`) has already been established.
   - Admin downloads the `.csv format` or `.xls format` template and structures their local database to match the expected column headers.
2. **Executing the File Upload:**
   - Admin drags their finalized spreadsheet onto the dashed Dropzone target, or clicks the zone to trigger the system file explorer.
   - The file is locally staged.
3. **Establishing Ingestion Rules:**
   - Admin reviews the `How should duplicate entries be handled?` prompt.
   - If performing an initial migration, they likely leave it on **Skip**. If executing a bulk update (e.g., changing 50 employee designations), they select **Overwrite**.
   - Admin verifies Character Encoding.
   - Admin clicks the primary **Next** button, pushing the interface to the subsequent Field Mapping state where CSV columns are explicitly bound to Database properties.
