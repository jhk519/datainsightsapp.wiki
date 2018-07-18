## *In-Development*
**Version**: v0.2.10.1
**Release Date (Estimated)**: 2018/07/13

#### Notes:

**Databases, New and Changes**
 - Customer DB

**Major UX Implementations**
 - Implement proper inputs for setting (date selector, folder selector) and validation for Settings page 
 - Allow users to export an Excel of customers who purchased a product in Product Viewer. **In-Development**

**Minor UX Features**
 - If user changes default colors in settings, automatically change the colors in AnalysisPage
 - For settings page, make it clear what "section" each setting belongs to
 - Represent available queries in alphabetical order
 - Minor adjustments to search layout

**Known Bugs**

**Back-End**
 - Comprehensive coverage of debug logging **In-Development**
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