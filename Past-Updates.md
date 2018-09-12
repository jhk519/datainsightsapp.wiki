## Changelog

### **Version**: v0.3.0.0
**Release Date**: 2018/09/12

#### Notes:

**Databases, New and Changes**
1. Change DB generation from folder selection to single/multiple file selection.
2. Change Order DB to pull cancel_status and respective queries. 

**Major UX Implementations**
1. MULTIGRAPHER implemented, allowing users to preset searches for future use. Users can save up to four "searches"/graphs
per preset "page", with further options to rename, delete or rearrange slots and pages. 
3. In Product Viewer page, allow search by terms other than product-code 
5. When user opens calendar, move to month of current selection 
 
2. Highlight holidays in calendars
2 .Allow users to force y-axis range from 0 (or a custom point)

**Minor UX Features**
18. Allow user to rewrite graph's title
1. Allow user to choose linestyle of graph
1. Allow user to clear all queries from an axis panels.

**Queries**

**Known Bugs**

**Back-End**
1. Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.
5. Create generic pop-up class 
6. Create parent class for all project widgets (note: should integrate above popup class) 

### **Version**: v0.2.10.7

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

### **Release Version**: v0.2.10.0

Release Date: 2018/07/03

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

-----


### **Release Version**: v0.2.9.6

**Release Date**: 2018/06/29

#### Notes:
**Major UX Implementations**
 - Analysis Page control panel has been overhauled with new UX/UI, and also paves way for
 upcoming "mirror comparison" feature. 

**Minor UX Features**
 - When user downloads DB from online, progress bar is now shown
----------
### **Release Version**: v0.2.9.5
**Release Date**: 2018/06/27

#### Notes:
**Major UX Implementations**
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Minor UX Features**
 - Color choices no longer "reset" when changing metrics or scopes
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Back-End**
 - Full refactoring and implementation of a 'M-VC' framework for project's widgets. Future phase will separate the View and Controller to become fully
 'M-V-C"-like. 