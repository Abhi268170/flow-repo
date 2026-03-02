# Salary Register User Flows

This details the process for generating and extracting financial compensation intelligence.

## Primary User Flows
1. **Executing the Baseline Report:**
   - The Admin or Finance User navigates via the main sidebar to the **Reports** interface and selects the **Salary Register** hyperlink.
   - The system automatically provisions the report for the current or most recent active calendar month based on system execution history.
2. **Navigating Temporal Dimensions:**
   - User clicks the prominent date-picker input within the Report Control Bar.
   - Using the calendar widget, user navigates backward sequentially (or utilizes a fast-select month/year grid) to target a specific historical period (e.g., "September 2025"). The report canvas automatically rehydrates with the queried data.
3. **Advanced Filtering (The "Customize" Flow):**
   - Seeking specific cost-center analysis, the user clicks the blue `Customize Report` link.
   - A configuration panel surfaces, exposing deeper parameters.
   - User selects specific structural dropdowns (e.g., filtering `Department` to "Engineering" and `Work Location` to a specific satellite office).
   - User initiates the secondary "Run Report" or equivalent contextual action to refresh the data view against the strict filter logic.
4. **Data Extraction Pipeline:**
   - Once the parsed data on the canvas perfectly matches the analytical requirement, the user directs focus to the top-right `Export as` selector.
   - User selects their preferred format (generally XLSX for finance teams).
   - The software packages the DOM contents into the requested format and triggers a browser-level file download process.
