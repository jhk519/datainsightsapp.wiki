## *In-Development*
**Version**: v0.2.10.1
**Release Date (Estimated)**: 2018/07/13

#### Notes:

**Major UX Implementations**
 - Implement proper inputs for setting (date selector, folder selector) and validation for Settings page 
 - Allow user to store multiple graphs into a single "document" for export. **In-Development**
	 - These graphs will be sent to the "Multi-Graph Page" where they can rearrange the graphs, and export to png or pdf. 
	 - Users will be able to send the current search result to multi-graph page
	 - Users will be able to set one or more "searches" to automatically run and add to multi-graph page

**Minor UX Features**
 - If user changes default colors in settings, automatically change the colors in AnalysisPage
 - When user opens calendar, move to month of current selection **In-Development**
 - For settings page, make it clear what "section" each setting belongs to **In-Development**
 - Represent available queries in alphabetical order
 - Minor adjustments to search layout

**Known Bugs**

**Back-End**
 - Create parent class for all project widgets (note: should integrate above popup class) **In-Development**
 - Comprehensive coverage of debug logging **In-Development**
 - Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.  **(In-Development)**
-----------

## *Latest Release*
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

----------

## *Previous Release*
**Version**: v0.2.9.6
**Release Date**: 2018/06/29

#### Notes:
**Major UX Implementations**
 - Analysis Page control panel has been overhauled with new UX/UI, and also paves way for
 upcoming "mirror comparison" feature. 

**Minor UX Features**
 - When user downloads DB from online, progress bar is now shown