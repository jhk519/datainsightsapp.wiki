# List of changes planned by category (in no particular order)

### Databases, New and Changes

### Major UX Implementation
1. Allow users to rearrange multigraphs
1. Allow users to export to pdf

### Minor UX Features
1. Allow user to highlight event dates on graph
1. Allow user to highlight weekends on graph
2. prevent query from adding if not applicable
1. Allow user to choose type and style of graph for some queries
3. Validate selected dates and raise error if invalid (e.g. End date < Start Date)
4. Highlight holidays in calendars
2. Disable/Enable multigrapher controls depending on context of table selection.
2. Allow user to toggle seeing details or last_path image
3. Give indication that an image is an old image
5. When user opens calendar, move to month of current selection 
6. Merge both start and end calendars into single calendar 
10. When exporting search results, include product code if used as filter for search
11. Allow users to click on product code in top-ten-ranking graphs to view in product-viewer
12. Can set online automatic loading and URL
16. Allow users to force y-axis range from 0 (or a custom point)
17. Add proper descriptions to settings 

### Queries
1. Sales Event-Related Queries
2. Customer Scatterplot based on total orders in X vs Y time period
3. Get rate of return purchase based on item of first order
4. Referral Data-Related Queries

### Known Bugs
1. None

### Back-End
1. Full integration of ttk.Style
4. Factor out graph_slots and treeview modules from multigrapher
5. prevent MG treeview from clearing and refreshing, instead update directly in tree.
5. Separate logic in graphframe.update_graph, and move to analysispage.
2. Consider re-tooling build functions so that they return a widget rather than create one "in-place"
3. Convert matplotlib to a proper date-series graph if x-axis-type is date range
8. Restructure settingsmanager process (and in effect, all related settings in other pages) so that there is a singular 
source of "truth" of what settings exist, which can be modified by user, etc. Another issue, because ini lowercases everything, and because it is settingmanager's single source of information, all the titles appear as lower case. 

### Misc.
1. Improved Manual on Wiki