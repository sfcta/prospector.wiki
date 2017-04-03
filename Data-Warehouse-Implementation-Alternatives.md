Before racing ahead with a *PostgreSQL - PostGIS - CKAN* data warehouse, let's slow down for a moment and consider the alternatives. This list is based on the research from other agencies and our online research.

## Socrata

Not open source (although they do provide source code for some portions).

Socrata was one of the first "start-up" type firms to crack the data warehouse market. I have personal friends who work at Socrata and say very nice things about their product, but it also has some pretty major shortcomings.

* Since it's a cloud offering you don't need to worry about maintaining any of your own systems. Big plus.
* Like Tableau, the product has some very specific capabilities which are shiny and useful, but there is almost no way to extend or modify the built in data analysis tools. 
* No database "joins" across tables. Probably no big deal for CMP and Fast-trips tables -- or is it? This is their #1 customer complaint
* Their #2 customer complaint is that it's difficult to import data into the system
* https://socrata.com/

However once you've got your data in their system, I hear great things from people saying it's got a nice interface and easy to use.

## ESRI ArcSDE Geodatabase

The huge player in geospatial analysis. Their products work with any database backend; they're selling the geo-stuff on top of that. Now they sell cloud services too, but these are mostly products which add further lock-in to their existing products and scripting languages.

* Not open source
* Huge customer base, giant ecosystem of products and support services
* Each web map you create dings you for one of your licensing "credits". You can always buy more credits of course. We had one person devoted essentially full-time to ESRI licensing compliance.
* http://www.esri.com/products/arcgis-capabilities/data-management

Furthermore: my personal experience with the ESRI product portfolio has been really disheartening. Every step of the way we had licensing issues, and were constantly dealing with ESRI customer support for bugfixes and support. The fact that they have customer support is great, but the number of times we needed to use it was alarming.

## Microsoft SQL Server + MS Business Intelligence (Analysis Services / Reporting Services)

SFCTA asked for an open-source system, but it's important to note that non-open source systems exist and are competitive. The Microsoft business intelligence suite, based on MS SQL Server, is well-regarded, well-supported, and there is an enormous ecosystem of Microsoft-certified vendors who can help you build and maintain systems -- all for fees, of course, but many agencies say it's worth the investment.

* SANDAG is all-in on a Microsoft-based system. The upfront costs are enormous (tens of thousands of $$), but you get a complete turnkey database with lots of hooks into Excel & Access tools. SANDAG uses MS-SQL for their financial accounting, so the system cost is shared across departments.
* Oregon Metro uses a MS-SQL backend database, connected to an ESRI geodatabase. They just switched to this system last year.
* https://www.microsoft.com/en-us/sql-server/business-intelligence
