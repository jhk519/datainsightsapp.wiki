# List of changes planned by category (in no particular order)

### Databases, New and Changes
1. Customer DB

### Major UX Implementations
2. Allow user to store multiple graphs into a single "document" for export. **(In-Development)**
	 - These graphs will be sent to the "Multi-Graph Page" where they can rearrange the graphs, and export to png or pdf. 
	 - Users will be able to send the current search result to multi-graph page
	 - Users will be able to set one or more "searches" to automatically run and add to multi-graph page
3. In Product Viewer page, allow search by terms other than product-code
4. Create "automated" date scroll feature so users can see progress over time. 
5. Allow users to edit "header-translations" for DB-import
6. Implement proper inputs for setting (date selector, folder selector) and validation for Settings page
7. Allow users to export an Excel of customers who purchased a product in Product Viewer.

### Minor UX Features
1. Allow user to choose type and style of graph for some queries
2. Allow export of ALL databases as a single .db file with multiple tables
3. Validate selected dates and raise error if invalid (e.g. End date < Start Date)
4. Highlight holidays in calendars
5. When user opens calendar, move to month of current selection **(In-Development)**
6. Merge both start and end calenders into single calendar 
7. Prevent moving past limits of graph (e.g. <0)
9. In product viewer, prevent multiple buttons for the same color to appear
10. When exporting search results, include product code if used as filter for search
11. Allow users to click on product code in top-ten-ranking graphs to view in product-viewer
12. Can set online automatic loading and URL
14. Allow user to filter by X-Axis Type in Search Input 
15. Allow users to "drag and drop" queries to the axis, AND/OR allow users to type query with auto-fill dropdown
    similar to Excel's formula completion. 
16. Allow users to force y-axis range from 0 (or a custom point)
17. Add proper titles and descriptions to settings 
18. Allow user to rewrite graph's title

### Queries
1. Sales Event-Related Queries
2. Customer Scatterplot based on total orders in X vs Y time period
3. Get rate of return purchase based on item of first order
4. Referral Data-Related Queries

### Known Bugs
1. None

### Back-End
1. Full integration of ttk.Style
2. Consider re-tooling build functions so that they return a widget rather than create one "in-place"
3. Convert matplotlib to a proper date-series graph if x-axis-type is date range
4. Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.  **(In-Development)**
5. Create generic pop-up class 
6. Create parent class for all project widgets (note: should integrate above popup class) **(In-Development)**
7. Comprehensive coverage of debug logging **(In-Development)**
8. Restructure settingsmanager process (and in effect, all related settings in other pages) so that there is a singular 
source of "truth" of what settings exist, which can be modified by user, etc. Another issue, because ini lowercases everything, and because it is settingmanager's single source of information, all the titles appear as lower case. 

### Misc.
1. Improved Manual on Wiki