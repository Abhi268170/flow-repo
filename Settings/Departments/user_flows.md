# Departments User Flows

The Departments module supports workflows for defining and populating structural business units.

## Primary User Flows
1. **Manual Individual Provisioning:**
   - User navigates to **Settings > Organisation > Departments**.
   - User clicks the primary **+ New Department** button to trigger the creation modal.
   - User supplies the obligatory **Department Name**.
   - User optionally defines the internal **Department Code** and a brief **Description**.
   - User clicks **Save**; the system commits the entity and lists it on the dashboard view.
2. **Bulk Uploading Department Data:**
   - User clicks the **Import** action button (either from the header or the empty state container).
   - The application transitions to the dedicated Import pipeline.
   - User optionally downloads the provided `sample_department.csv` template to align local data formatting.
   - User drops their formatted spreadsheet onto the active upload target area.
   - User specifies the **Character Encoding** (e.g., UTF-8).
   - User clicks **Next** to proceed to the Field Mapping stage, linking columns to database properties.
   - User finishes the preview stage to commit all rows simultaneously.
