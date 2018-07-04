# Analysis Page Overview

The Analysis Page allows users to search for queries and view/export graphs and excels of the results

The graph can plot data on both the "Left" Y-Axis and the "Right" Y-Axis. This allows users to plot
queries that use different metrics/units to be plotted on the same X-Axis. 

### Date Range
 - Users are required to input a "start" and "end" date to gather search data from


 - Clicking the left and right arrow buttons will automatically shift the current selected dates
 	either one week/one month forwards/backwards (depending on the button).
	
	
 - If user selects to "Hold Y-Axis on Change", all subsequent search results will "freeze"
 	the Y-Axis range. 
	
### Search Input
 - Users select which queries to search, and which axis they want the results to be displayed on. 


 - All queries are separated by Category which can be changed in the Category Menu. 


 - Clicking on the "L" or "R" button next to a query will result in that query being added to either the 
	left or right axis. 
	

 - Users can remove queries from either axis at any time, and the query menu will update accordingly


 - Users can change the color of line of any query	

 - If user leaves "Left Axis" empty of queries, but has one or more query in "Right Axis", the app will
   automatically move those queries to the "Left Axis" when plotting. 

**Queries may have their "L" or "R" buttons disabled if they do not meet requires to be added as a new query**:
 - In ANY axis, new query's X-Axis type MUST match any already-selected query's X-Axis type, e.g. "Date Range"
 - In TARGET axis, new query's Y-Axis type (e.g. # of Visitors) must match already selected queries 
 
    For example, if I already have "Visitors Mobile" in the Right-Axis, I can add "Visitors App" but not
    "Revenue" because they use different metrics (visitors vs dollars).

    However, because Revenue and Visitor queries both use "Date Range", they can still be plotted on 
    separate Axes.


 **Note** that queries do not need to be from the same category to be plotted
on the same graph!

### Controls
 - User can request search by clicking Search button
 - User can export results as ".png" graph or excel 
 - If user selects "Auto Search on Query Change?", search results will automatically be requested whenever
 	a query is added (In-Development)

[Export Graph Result](https://www.google.com/search?q=slay+the+spire&oq=slay+the+spirhttps://github.com/jhk519/datainsightsapp/blob/master/wiki_images/Order%20Size%20(Part-Orders)%20vs%20Order%20Value%20(KRW)180704-1643.png)