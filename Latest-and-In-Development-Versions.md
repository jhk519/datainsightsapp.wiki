## *In-Development*
**Version**: v0.2.11.0
**Release Date**: In-Development

#### Notes:

**Databases, New and Changes**
1. Change DB generation from folder selection to single/multiple file selection.*COMPLETE*
2. Change Order DB to pull cancel_status and respective queries. *COMPLETE*

**Major UX Implementations**
1. Allow user to store multiple graphs into a single "document" for export. *COMPLETE*
	 - These graphs will be sent to the "Multi-Graph Page" where they can rearrange the graphs, and export to png *COMPLETE*
	 - Users will be able to send the current search result to multi-graph page *COMPLETE*
3. In Product Viewer page, allow search by terms other than product-code *COMPLETE*
5. When user opens calendar, move to month of current selection  *COMPLETE*
18. Allow user to rewrite graph's title *COMPLETE*
1. Allow Users to configure preset searches for multigraph *COMPLETE*
1. Allow users to create new page *COMPLETE* 
2. Display details of preset without searching and graphing *COMPLETE*
1. Allow users to rearrange multigraphs *COMPLETE*
1. Allow users to save preset page (and prevent auto saving when sending from analysispage) *COMPLETE*
2. Allow users to delete preset page *COMPLETE*
4. Allow users to delete slot in page *COMPLETE*
1. Allow user to choose linestyle of graph *COMPLETE*
2. Highlight holidays in calendars
2 .Allow users to force y-axis range from 0 (or a custom point)

**Minor UX Features**
1. Allow user to clear all queries from an axis panels. *COMPLETE*
2. Disable/Enable multigrapher controls depending on context of table selection.
2. Allow user to toggle seeing details or last_path image
3. Give indication that an image is an old image

**Queries**
1. Customer Scatterplot based on total orders in X vs Y time period
1. Sales Event-Related Queries
1. Get rate of return purchase based on item of first order
1. Referral Data-Related Queries

**Known Bugs**

**Back-End**
1. Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes. *COMPLETE*
5. Create generic pop-up class *COMPLETE*
6. Create parent class for all project widgets (note: should integrate above popup class) *COMPLETE*
4. Factor out graph_slots and treeview modules from multigrapher
5. prevent MG treeview from clearing and refreshing, instead update directly in tree.
5. Separate logic in graphframe.update_graph, and move to analysispage.

-----------

## *Latest Release*
**Version**: v0.2.10.7
**Release Date**: 2018/07/22

#### Notes:

**Databases, New and Changes**
 - Customer DB

**Major UX Implementations**
 - Implement proper inputs for setting (date selector, folder selector) and validation for Settings page 
 - Allow users to export an Excel of customers who purchased a product in Product Viewer.

**Minor UX Features**
 - If user changes default colors in settings, automatically change the colors in AnalysisPage
 - For settings page, make it clear what "section" each setting belongs to
 - Represent available queries in alphabetical order
 - Minor adjustments to search layout

**Known Bugs**

**Back-End**
 - Comprehensive coverage of debug logging

----------

## *Previous Release*
**Version**: v0.2.10.0
**Release Date (Estimated)**: 2018/07/04

#### Notes:

**Major UX Implementations**
 - Allow user to mirror queries from same period X days back
	 - For example, if user searches for total orders from June 6th to June 10th, user may request to add a "mirror" of total_orders from
(June 6th minus X Days) to (June 10th minus X Days)

**Minor UX Features**
 - Product Code filter now uses a checkbutton to toggle using the filter. Queries will automatically update and be disabled if the query cannot handle filtering by product
 - Raise error if date range is beyond available data
 - Proper naming of queries (e.g. average_order_size => Average Order Size")

**Known Bugs**
 - Mis-alignment of dates when mixing certain queries together in the same search.
 - Some searches using both axes do not appear properly in data table
 - Fixed same colors being defaults for both axis
 - Auto-search on Query Change not working 
 - Fixed color-chooser not working
