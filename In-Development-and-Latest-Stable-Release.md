## *In-Development*
**Version**: v0.4.4.0

**Date**: 2018/10/18
#### Notes:

### General
* Apply truly flexible product-search functionality that can use H-Code, P-Code or Product Name
* **ALL REFERENCES TO DEVICE (PC, Mob, App) FOR ORDER DATA WILL BE ELIMINATED DUE TO INCONSISTENCIES IN RAW SOURCE DATA**

### Server


### JandiBot
* JandiBot Dog Mascot has been changed to Chuuchuu the dog
* JandiBot now outputs top ten products by sales quantity, gross revenue, net revenue (after discount), and total orders shipped
* JandiBot now features a photo and minor details for the first product in Sales Quantity TOP 10

### Databases


### Cafe24 Manager


### Analysis Page/Graph/Data Table
* *In-Progress* Allow user to have an "ongoing" Excel to add data and graphs to before exporting all together.

### Query Panel/Queries
* *In-Progress* For aggregation-type, add options for "MIN", and "MAX" 

### Product Viewer


### Settingsmanager


### Multigrapher
* *In-Progress* Allow Export of Multigraph update results in table form 


### Bug Fixes
* *In-Progress* Fix bug where orders with retracted payments are still included in order/item counts in Jandi bot reports

### Back-End 
* *In-Progress* Move datatype handling to queries.main rather than each query function.


### Misc.

-----------
## *Previous Release*
**Version**: v0.4.3.0

**Date**: 2018/10/18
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
* Dates for requests are now set from 7 days back from 'today'

### Analysis Page/Graph/Data Table

### Query Panel/Queries
* Pageviews now offers breakdown option of PC or Mobile

### Product Viewer

### Settingsmanager
* For startup of Analysis Page, setting added where users can choose how many days back from "today" to set the "End Date" automatically

### Multigrapher

### Bug Fixes
* Fixed bug where financial figures pulled from Cafe24 API were represented as strings, causing compatibility errors
* Fixed bug where product viewer fails when option text has no comma ("black" instead of "black,one")
* Fixed bug where updating columns in DBManager would add duplicate rows in certain cases
* Fixed bug where logging (and some functions) would fail if Korean text was present in file paths

### Back-End 
* Improved handling of Cafe24 requests in Cafe24Manager

### Misc.