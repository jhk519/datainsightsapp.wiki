# List of changes planned by category (in no particular order)

### Databases, New and Changes
1. Customer DB **(In-Development)**

### Major UX Implementations
1. Allow user to mirror queries from same period X days back **(In-Development)**
 	- For example, if user searches for total orders from June 6th to June 10th, user may request to add a "mirror" of total_orders from
(June 6th minus X Days) to (June 10th minus X Days)
2. Allow user to store multiple graphs into a single "document" for export.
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
5. When user opens calendar, move to month of current selection
6. Merge both start and end calenders into single calendar 
7. Prevent moving past limits of graph (e.g. <0)
8. Raise error if date range is beyond available data  **(In-Development)**
9. In product viewer, prevent multiple buttons for the same color to appear
10. When exporting search results, include product code if used as filter for search
11. Allow users to click on product code in top-ten-ranking graphs to view in product-viewer
12. Can set online automatic loading and URL
13. Proper naming of settings, queries **(In-Development)**
14. Allow user to filter by X-Axis Type in Search Input  **(In-Development)**
15. Allow users to "drag and drop" queries to the axis, AND/OR allow users to type query with auto-fill dropdown
    similar to Excel's formula completion. 
16. Allow users to force y-axis range from 0 (or a custom point)

### Queries
1. Sales Event-Related Queries
2. Customer Scatterplot based on total orders in X vs Y time period  **(In-Development)**
3. Get rate of return purchase based on item of first order
4. Referral Data-Related Queries
5. Average Purchase Value per Order Number  **(In-Development)**
6. Conversion Rate 

### Known Bugs
1. Mis-alignment of dates when mixing certain queries together in the same search.   **(In-Development)**
2. Some searches using both axes do not appear properly in data table
3. Auto-search on Query Change not working  **(In-Development)**
4. App should disable query if user requests Product Filter but cannot apply to query **(In-Development)**

### Back-End
1. Full integration of ttk.Style
2. Consider re-tooling build functions so that they return a widget rather than create one "in-place"
3. Convert matplotlib to a proper date-series graph if x-axis-type is date range
4. Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes. 
5. Create generic pop-up class
6. Create parent class for all project widgets (note: should integrate above popup class)
7. Comprehensive coverage of debug logging