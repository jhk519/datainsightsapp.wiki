## *In-Development*
**Development Build**: v0.2.10.0

**Release Date (Estimated)**: 2018/07/01

#### Notes:
**Databases, New and Changes**
 - Customer DB

**Major UX Implementations**
 - Allow user to mirror queries from same period X days back (In-Progress)
	 - For example, if user searches for total orders from June 6th to June 10th, user may request to add a "mirror" of total_orders from
(June 6th minus X Days) to (June 10th minus X Days)

**Minor UX Features**
 - Product Code filter now uses a checkbutton to toggle using the filter. Queries will automatically update and be disabled if the query cannot handle filtering by product
 - Raise error if date range is beyond available data (In-Progress)
 - Proper naming of settings, queries (e.g. auto_name_exports -> "Automatically Name Exports") (In-Progress)
 - Allow user to filter by X-Axis Type in Search Input (In-Progress)

**Queries**
 - Average Purchase Value per Order Number (In-Progress)
 - Customer Scatterplot based on total orders in X vs Y time period (In-Progress)

**Known Bugs**
 - Mis-alignment of dates when mixing certain queries together in the same search.  (In-Progress)
 - Some searches using both axes do not appear properly in data table (In-Progress)
 - Fixed same colors being defaults for both axis
 - Auto-search on Query Change not working 
 - Fixed color-chooser not working
-----------

## *Latest Release*
**Release Version**: v0.2.9.6
**Release Date**: 2018/06/29

#### Notes:
**Major UX Implementations**
 - Analysis Page control panel has been overhauled with new UX/UI, and also paves way for
 upcoming "mirror comparison" feature. 

**Minor UX Features**
 - When user downloads DB from online, progress bar is now shown

----------

## *Previous Release*
**Release Version**: v0.2.9.5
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