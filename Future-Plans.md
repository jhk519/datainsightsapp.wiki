# List of changes planned by category (in no particular order)

### General
* Implement basic "alert" page for unusual or concerning data
* Apply truly flexible product-search functionality that can use H-Code, P-Code or Product Name

### Server
* Automate Order data updates within server

### Databases
* Re-implement Sellmate stock data for products
* Allow for "database" update from server directly 
* Implement more robust customer "id" algorithm

### Analysis Page/Graph/Data Table
* Allow user to have an "ongoing" Excel to add data and graphs to before exporting all together.

### Query Panel/Queries
* Implement quick-setting of event dates in Query Date Data Filters 
* Allow breakdowns via COLOR option 
* Allow breakdowns via SKU 
* For aggregation-type, add options for "MIN", and "MAX" 

### Product Viewer

### Settingsmanager
* Allow user to set "TODAY", "YESTERDAY", and other more useful options for "auto-set dates"

### Multigrapher
* Allow Export of Multigraph update results in table form 

### Bug Fixes
* Events do not display properly if results are aggregated 
* Move engines from AppWidget module to their respective widget modules
* Refactor AppWidget.create_popup to no longer set self.popup directly 

### Back-End
* Refactor settingsmanager to work with basic objects (dict, list, booleans) at its core, rather than tkinter StVars. 
* Implement generators wherever possible to reduce load on memory
* Implementation of ttk widgets and ttk.Style 
* Move datatype handling to queries.main rather than each query function.
* Fix bug where orders with retracted payments are still included in order/item counts in Jandi bot reports

### Misc.
* Improved Manual on Wiki