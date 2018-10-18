## *In-Development*
**Version**: v0.4.3.0

**Date**: In-Progress
#### Notes:

### General


### Server
* Automate hourly update of daily orders
* Automate hourly refresh of Cafe24 API Access tokens

### JandiBot
* JandiBot now offers "/bot all" command that combines revenue, orders and items data for each date. 
* JandiBot will now send a short hourly report on the days sales

### Databases
* Allow for "database" update of N (user choose up to 7 days) days data from server directly 
* Traffic Database now offers PC or Mobile pageviews. Data related to app traffic is no longer available. 

### Cafe24 Manager
* Cafe24 Encrypted Tokens are now pulled from server rather than read on-disk
* Dates for requests are now set from 7 days back to today

### Analysis Page/Graph/Data Table

### Query Panel/Queries
* Pageviews now offers breakdown option of PC or Mobile
* *In-Progress* For aggregation-type, add options for "MIN", and "MAX" 
* *In-Progress* Allow breakdowns via SKU 
* *In-Progress* Add new metric for Item shipping times

### Product Viewer

### Settingsmanager
* For startup of Analysis Page, setting added where users can choose how many days back from "today" to set the "End Date" automatically

### Multigrapher

### Bug Fixes
* Fix bug where financial figures pulled from Cafe24 API were represented as strings, causing compatibility errors
* *IN_PROGRESS* Fix bug where orders with retracted payments are still counted in server tasks
* Fixed bug where product viewer fails when option text has no comma ("black" instead of "black,one")
* Fixed bug where updating columns in DBManager would add duplicate rows in certain cases
* Fixed bug where logging (and some functions) would fail if Korean text was present in file paths

### Back-End 
* Improved handling of Cafe24 requests in Cafe24Manager

### Misc.

-----------
## *Latest Release*
**Version**: v0.4.2.0

**Date**: 2018/10/15

#### Notes:

### General
* None

### Server
* A beta version of a Jandi bot has been added 

### Databases
* Eliminated "Append, "regen all" and "update all" functions, as well as "customer DB" and "referral DB"
* Added "Add Rows" and "Update Columns" functions
* Small UI adjustments
* Allow for date-range export of Databases
* Allow for JSON (pickled) and Pickle (as dataframe) exports

### Cafe24 Manager
* New module added called Cafe24 Manager, allowing users to directly interact with Cafe24 API and use data to update
databases 

### Analysis Page/Graph/Data Table
* None

### Query Panel/Queries
* Allow data-filter of phone numbers
* Include "count_of_orders" breakdown in Revenue By Order metric
* Include "count_of_orders" breakdown in Order Size metric

### Product Viewer
* None

### Settingsmanager
* None

### Multigrapher
* None

### Bug Fixes
* Too many to list

### Back-End 
* Refactoring and simplification of DBManager back-end, "exceltodataframe" module deprecated
* Move engines from AppWidget module to their respective widget modules

### Misc.