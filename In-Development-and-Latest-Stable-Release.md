## *In-Development*
**Version**: v0.4.3.0

**Date**: In-Progress
#### Notes:

### General


### Server

### JandiBot
* JandiBot now offers "/bot all" command that combines revenue, orders and items data for each date. 

### Databases


### Cafe24 Manager


### Analysis Page/Graph/Data Table


### Query Panel/Queries


### Product Viewer


### Settingsmanager


### Multigrapher


### Bug Fixes
* Fixed bug where product viewer fails when option text has no comma ("black" instead of "black,one")
* Fixed bug where updating columns in DBManager would add duplicate rows in certain cases
* Fixed bug where logging (and some functions) would fail if Korean text was present in file paths

### Back-End 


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