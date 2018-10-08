## *In-Development*
**Version**: v0.4.1.0

#### Notes:

**Databases, New and Changes**
* ODB now has an order_count column (cancelled orders are ignored)
* Re-implement Sellmate stock data for products *IN PROGRESS*
* Renew Product Database using code master_file 
* Cafe24 API for automatic DB updates *IN PROGRESS*
* Implement more robust customer "id" algorithm *IN PROGRESS*

**Major UX Implementations**
* Implement basic "alert" page for unusual or concerning data *IN PROGRESS*
* Apply truly flexible product-search functionality that can use H-Code, P-Code or Product Name *IN PROGRESS*

**Minor UX Features**
* Improved titling system for graphs and tables
* Users can now enter an endless number of product codes and categories as data_filters when applicable.
* Implement quick-setting of event dates in Query Date Data Filters *IN PROGRESS*
* Allow Export of Multigraph update results in table form
* Allow user to open Cafe24 "search page" via ProductViewer entry box. 
* Users can now edit list of numbers to be ignored when presenting order_count data (Count of Orders, Breakdown by Customer's Nth Order). *IN PROGRESS*
* Limit of N Breakdown option has been increased to 20.
* Allow user to set "TODAY", "YESTERDAY", and other more useful options for "auto-set dates" *IN PROGRESS*
* Rewrite settings descriptions

**Queries**
* Count of Cancels by Item Query Added
* For Count of Orders breakdown "Customer's Nth Order", N Breakdowns is now applied
* Allow breakdowns via COLOR option *IN PROGRESS*
* Allow breakdowns via SKU *IN PROGRESS*
* Allow user to choose whether to use the same breakdown list for comparisons, or for the app to generate a new list 
* For aggregation-type, add options for "MIN", and "MAX" *IN PROGRESS*

**Known Bugs**
* Korean text in graph legend, graph annotations and event labels will no longer display as glitched "boxes"
* Vertical scrollbar is no longer invisible in AnalysisPage Datatable
* Results in Datatable are now aligned to the right for better readability 
* Events do not display properly if results are aggregated *IN PROGRESS*
* Move engines from AppWidget module to their respective widget modules *IN PROGRESS*
* Refactor AppWidget.create_popup to no longer set self.popup directly *IN PROGRESS*
* Consider refactoring of "events viewer" in settingsmanager to a separate class.

**Back-End**
* Completely eliminate usage of ini file for user-editable settings, and convert to a pickle file like pagepresets. This should make code more readable, and most importantly allow Korean characters for events, and other settings. 
* Rewrite all widget internal config keys back to underscored style *IN PROGRESS*
* Move setdatesonload setting to querypanel
* Now that "stringified" settings are no longer necc., convert events_list, colors_list, etc back to normal Python objects rather than ridiculous strings * IN PROGRESS *
-----------
## *Latest Release*
**Version**: v0.4.0.0
**Date**: 2018/10/03

#### Notes:

**Databases, New and Changes**
* "pc_or_mobile_platform" and Product DB columns added into Order Generation

**Major UX Implementations**
* Complete re-make of QueryPanel to accommodate for much more flexible and open data retrieval. New features include:
    - Data can now be aggregated into chunks of up to 365 days and represented as Average or Sum
    - Daily Data can be represented as Sum, Average or Percentages
    - Metric Data can now have options such as "Net Revenue" or  "Original Revenue"  
    - Source data can now be filtered with options such as "Category" or "Platform"
    - Data can be broken down into groupings such as "Top N Products" or "Device"
    - The number of groupings for certain breakdowns can be changed (up to 10)

**Minor UX Features**
* Data points on graph now have data annotations on hover showing line_title, value and date. 
* Allow adding, editing and deleting of events
* Users can toggle whether or not they wish to show event highlights on graphs
* Setting added for automatic opening of Excels when exporting data to Excel.
* Allow users to force y-axis range from 0 (or a custom point)
* Added mouse-over descriptions to settings

**Queries**
* Overhaul of AnalysisPage means all previous queries are now "gone", replaced with a new system.

**Known Bugs**

**Back-End**
* Too many changes to list here.