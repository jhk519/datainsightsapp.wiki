## *In-Development*
**Version**: v0.4.0.0

#### Notes:

**Databases, New and Changes**
* "pc_or_mobile_platform" and Product DB columns added into Order Generation

**Major UX Implementations**
* Complete re-make of QueryPanel to accommodate for much more flexible and open data retrieval. New features include:
    - Data can now be aggregated by Day, Month, Year, or Entire Date Range and represented as Average or Sum
    - Daily Data can be represented as Sum, Average or Percentages
    - Metric Data can now have options such as "Net Revenue" or  "Original Revenue"  
    - Source data can now be filtered with options such as "Category" or "Platform"
    - Data can be broken down into groupings such as "Top N Products" or "Device"

**Minor UX Features**
* Data points on graph now have data annotations on hover showing line_title, value and date. 
* Allow adding, editing and deleting of events
* Users can toggle whether or not they wish to show event highlights on graphs
* Setting added for automatic opening of Excels when exporting data to Excel.

* Allow users to choose number of x-axis values for rankings (top 10, top 15, top N, etc) *stable*
* Allow user to toggle seeing details, or previous_image, when previewing.
* Can set online automatic loading and URL
* Allow users to force y-axis range from 0 (or a custom point) *stable*
* Add proper descriptions to settings - *stable*
* Make multigrapher text preview more organised
* Fix automatic request_pack titling, and move from graph_frame to anaylsis pack 
* Allow user to send currently selection slot to analysispage for editing, (i.e. apply slot to analysispage)

**Queries**
* Sales Event-Related Queries
* Customer Scatterplot based on total orders in X vs Y time period
* Get rate of return purchase based on item of first order
* Top 10 Categories based on Order quantity or net revenue *STABLE*
* Referral Data-Related Queries

**Known Bugs**

**Back-End**
* Factored out all default_engines into AppWidget *STABLE*
* Move all graph frame function to its appwidget engine
* For changes that do not directly alter data (line color, graph title, etc), allow for direct configuration
  instead of re-graphing entirely
* Factor out determine_prp_srp so that we will always have an srp+prp no matter what rather than prp and None
* Graphframe loop over prp/srp universally
* Loop over axis in building axispanels in querypanel
* Combine request_pack to match slot_pack config, to eliminate need to translate between them

-----------
## *Latest Release*
**Version**: v0.3.0.0
**Release Date**: 2018/09/12

#### Notes:

**Databases, New and Changes**
* Change DB generation from folder selection to single/multiple file selection.
* Change Order DB to pull cancel_status and respective queries. 

**Major UX Implementations**
* MULTIGRAPHER implemented, allowing users to preset searches for future use. Users can save up to four "searches"/graphs
per preset "page", with further options to rename, delete or rearrange slots and pages. 
* In Product Viewer page, allow search by terms other than product-code 
* When user opens calendar, move to month of current selection 

**Minor UX Features**
* Allow user to rewrite graph's title
* Allow user to choose linestyle of graph
* Allow user to clear all queries from an axis panels.

**Queries**

**Known Bugs**

**Back-End**
* Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.
* Create generic pop-up class 
* Create parent class for all project widgets (note: should integrate above popup class) 
