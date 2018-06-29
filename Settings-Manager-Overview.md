## Settings Overview

This page is for viewing and editing settings available to the user. 
These settings are a small portion of all the settings managed from here. The rest
are only configurable from the source code itself. 

Any changes made to settings here are made "live" and do not require a reset of
the app. If a change does not seem to be updating correctly, please contact me. 

Please note that there is currently no "validation" of user's changes to settings. 
For now, if users input a change in the wrong format, the app will not know
until it causes a crash. 

User settings are also stored in the user_settings.ini file and can be edited directly from there as well.
This is not reccomended. 

### Description of Settings

#### loaddb_on_load
 - If Yes, app will load Whole-DB from the folder address given in "loaddb_loc" on start
 - If No, app will not load any DB on start

#### loaddb_loc
 - If auto-loading Whole-DB from folder (offline), uses this folder address
 
#### auto_name_db_export
  - If Yes, DB exports will automatically be named
  - If No, DB Exports will be located and named by User manually
 
#### export_db_loc
  - If auto-exporting DB, uses this folder address

#### auto_name_exports
 - If yes, exports of search results from AnalysisPage will automatically name
 - If No, exports will be manually located and named by User
 
 #### auto_export_loc
  - If auto-exporting search result, will use this folder address
  
 #### setdates_on_load
  - If Yes, dates will automatically be set on AnalysisPage on start
  - If No, no dates will be set on start

#### setdates_gap
 - If auto-set dates on load, set the start date this many days back from auto-end date

#### setdates_from_date
 - If auto-set dates on load, auto-set end date to this date

#### colors_preferred
 - Use these colors first as defaults for Axis Queries