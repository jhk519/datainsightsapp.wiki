## *In-Development*
**Version**: v0.3.1.0
**Release Date**: 2018/09/12

#### Notes:

**Databases, New and Changes**

**Major UX Implementations**

**Minor UX Features**

**Queries**

**Known Bugs**

**Back-End**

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
 
2. Highlight holidays in calendars
2 .Allow users to force y-axis range from 0 (or a custom point)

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
