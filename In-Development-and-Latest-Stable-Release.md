## *In-Development*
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