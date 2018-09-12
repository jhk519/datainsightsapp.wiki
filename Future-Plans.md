# List of changes planned by category (in no particular order)

### Databases, New and Changes

### Major UX Implementation
* Allow for daily DB updates

### Minor UX Features
* Allow users to export to pdf
* Allow user to highlight event dates on graph
* Validate selected dates and raise error if invalid (e.g. End date < Start Date)
* Highlight holidays in calendars
* Highlight events in calendars
* Disable/Enable multigrapher controls depending on context of table selection (e.g. disable delete page if slot selected)
* Allow user to toggle seeing details, or previous_image, when previewing.
* Give indication that an image is an old image
* When exporting search results, include product code if used as filter for search
* Allow users to click on product code in top-ten-ranking graphs to view in product-viewer
* Can set online automatic loading and URL
* Allow users to force y-axis range from 0 (or a custom point)
* Add proper descriptions to settings 

### Queries
* Sales Event-Related Queries
* Customer Scatterplot based on total orders in X vs Y time period
* Get rate of return purchase based on item of first order
* Referral Data-Related Queries

### Known Bugs
* None

### Back-End
* Full integration of ttk.Style
* Factor out graph_slots and treeview modules from multigrapher
* prevent MG treeview from clearing and refreshing, instead update directly in tree.
* Separate logic in graphframe.update_graph, and move to analysispage.
* Consider re-tooling build functions so that they return a widget rather than create one "in-place"
* Convert matplotlib to a proper date-series graph if x-axis-type is date range
* Restructure settingsmanager process (and in effect, all related settings in other pages) so that there is a singular 
source of "truth" of what settings exist, which can be modified by user, etc. Another issue, because ini lowercases everything, and because it is settingmanager's single source of information, all the titles appear as lower case. 

### Misc.
1. Improved Manual on Wiki