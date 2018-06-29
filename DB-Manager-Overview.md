## DB Manager Overview
This page is an interface to handle any issues related to the app's database for the session. 
For most users, they will not and should not need to interact with this page at all because they will
probably use the automatic-loading setting. 

All data used in the app comes from the data managed here. 
### Database Structure and Raw Excel Sources
 - Whole-Database File contains Part-Databases:
	1. **Orders DB**
		 - Order Excel, 
		 - Cancel Excel, 
		 - Return Excel, 
		 - Shipping Excel


	2. **Product DB**
		 - Product Excel


	3. **Traffic DB**
		 - Traffic Excel


	4. **Referral DB**
		 - Referral Excel


	5. Sellmate Orders DB (for testing purposes only)
		 - Sellmate Order Excel


	6. Sellmate Stock DB (for testing purposes only)
		 - Sellmate Stock Excel


 - Each database is generated or updated from raw excels directly from the source, e.g. Cafe24/Sellmate
 - Korean headers are translated automatically, and unnecessary columns are ignored

### Actions from DB Manager Page
1. **Generate new Part-DBs separately or the Whole-DB from excels**
	 - Can pre-set a folder to automatically load the excels

	 
2. **Load Whole-Database file**
	 - Can load from online or offline
	 - Can set whether app should load DB automatically on app start
	 - Can set folder for automatic loading
	 - (In-Future) Can set online automatic loading and URL


3. **Save Whole-Database file offline**
	 - Can set automatic folder to save DBs


4. **Update data for Whole-DB or specific Part-DB from excels**
	 - (In-Future) Can set automatic location to get update-data excels


5. **Export a Part-DB to Excel or ".db"/SQL file**
	 - Can set automatic folder for DB export

### Further Functionality or Options if Required
1. **Change format of raw excels, translations, headers, etc.**


2. **Create new DBs with new kinds of required raw excels**