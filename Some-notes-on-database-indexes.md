PostGIS goes much faster if you create *indexes* on the columns that you perform selects and joins. This isn't mandatory but will radically improve performance, especially on large tables.


- [OSGeo.org](http://osgeo.org) has a TON of useful information about PostGIS
- http://revenant.ca/www/postgis/workshop/indexing.html#clustering-data
