## PSRC
- No data warehouse currently, but they are working with consultants to build something in the next 2 years
- They have a single-purpose MS SQL Server for an ESRI Geodatabase -- used only for travel model networks. Staff are afraid of it, just a couple "experts" on staff know how it works. It's a silo. Most analysts work around it or ignore it.
- They use both Tableau and R/Shiny and for data dashboards, but there is no underlying central database. They import model outputs into the systems manually (well, using scripts). Examples:
  - Equity metrics for travel model runs: https://public.tableau.com/profile/psrc.data#!/vizhome/Sonar-Equity-New/Equity
  - Land use summaries: https://public.tableau.com/profile/psrc.data#!/vizhome/Sonar_0/RGCsandMICs
  - They also use R/Shiny for Urbansim model outputs but those are behind the firewall.

## Portland Tri-Met (transit operator)
- Huge proponents of the OpenGeo/GeoServer/PostgreSQL open source GIS stack.
- They put *everything* in one giant database -- even accounting, finance, HR/payroll, APC data, AVL data... EVERYTHING. And they say that it reaps huge rewards, because they can connect things like which bus drivers are on which routes and connect that to performance data. Yowza!!
- But they don't publish much. No data warehouse portal, just a list of available shapefiles and developer APIs [here](https://developer.trimet.org/gis/)

## Portland Metro 
- ESRI geodatabase and MS SQL Server stack on the back end
- ArcGIS Online used for webmapping and warehouse front-end
- A bit out of scope, but related: they have excellent [developer APIs](http://gis.oregonmetro.gov/).

## Portland State University - PORTAL
- Official transportation data archive for the Portland-Vancouver Metropolitan region (http://portal.its.pdx.edu/)

## SANDAG
- Has a Microsoft SQL-Server system; built in-house. 
- Apparently a "database savant" designed their data schema, and they are now trying to untangle it for regular users?
- Data table structure may be a useful starting point -- but in my opinion it is clearly overengineered. Simple is better -- for performance reasons, you don't want to overdo multiple "joins".

## SF Dept of Public Health
- City demographics and infrastructure; SWITRS data

http://transbasesf.org/transbase/

## UCLA Lewis Center
- Transit network and accessibility data

http://revision.lewis.ucla.edu/