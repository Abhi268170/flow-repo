# Import Employees Features

The Import Employees module provides a bulk-data pipeline allowing organizations to migrate or initialize their workforce roster simultaneously, bypassing manual entry.

## Key Features
- **Multi-Format Processing:** Capable of resolving data from standard spreadsheet formats including `.CSV`, `.TSV`, and fully decorated `.XLS` files (up to a 5 MB payload limit).
- **Template Standardization:** Provides downloadable system-generated sample files (in both XLS and CSV formats) to explicitly define required headers and correct formatting before the user attempts an upload.
- **Collision Management (Duplicate Handling):** Features an essential business logic branch when encountering pre-existing employee records (matched via Employee ID/Email):
  - **Skip:** Instructs the import engine to ignore the incoming row entirely, preserving the original system record.
  - **Overwrite:** Forces the engine to mutate the existing system record with the newly uploaded row data, functioning as a bulk-update utility.
- **Encoding Flexibility:** Supports character encoding selection, defaulting to `UTF-8 (Unicode)`, guaranteeing that special characters (like accents in names) render without corruption.
- **Pre-Flight Contextual Guidance:** Surfaces a "Things to Note" panel enforcing dependency awareness (e.g., reminding users that "Work Locations" must be created in Settings *before* they can be mapped to users in the import file).
