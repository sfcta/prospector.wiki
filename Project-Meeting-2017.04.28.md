It was a super busy week this week! Lots got done, and lots more still to do.

## What got done this week
1. "Prospector" chosen as *temporary name* for the data portal, until you think of something better.
2. Jayne did a great job reformatting the CMP auto speed data all the way back to 1991
   - There are some records that are not on officially numbered CMP Segments (usually off by a block or so) -- we propose keeping the data and having a column identifying which CMP segment they are most similar to; that way future analysts can choose to include them, or not.
3. Jayne did some initial plots of auto speed over time -- we'll need some help figuring out the best way to visualize it
4. CMP auto speed data imported into test database! Woot!
   - Until we get a visualizer up and running, you can install [pgAdmin 3](https://www.pgadmin.org/download/windows.php) on your desktop and connect to 172.30.1.217
   - You can also check out the JSON API e.g. http://172.30.1.208/api/auto_speeds?cmp_id=eq.115
5. CKAN "Data Warehouse" initial install, viewable at http://172.30.1.215 - but there is no data in it. CKAN is the platform used for making datasets **public**. It's very similar to http://data.sfgov.org or other sites based on Socrata, etc. 
   - Based on my experimentation, CKAN is *not appropriate* for our internal use. It isn't a great visualization or inspection platform; it is a "meta catalog" of datasets and you can preview them a little bit, and download them for use. Great for the public; not great for staff.
6. Wrote production server install scripts -- go from a brand-new VM to a working database, API server, and CKAN front-end in just a couple steps. Code is on Github. This will help with disaster recovery after Billy is long gone. Also talked to Chien about data backup strategies.
7. Spent a fair amount of time looking at **data dashboard** options. Web development is really fractured; there is no "one way" to do this.
   - Test using Bootstrap: http://sfcta-bootstrap.surge.sh
   - Still thinking about http://vizwit.io but I'll need to write a data-access plugin to connect it to PostGIS
   - [Jekyll](https://jekyllrb.com/) static sites, [connected to Vue.js](https://github.com/BryanSchuetz/vue-jekyll) for interactivity, seem like a very promising direction  (we used Jekyll at PSRC for sites like [this](https://billyc.github.io/trends/) and [this](http://psrc.github.io/).
   - You can always buy http://carto.com and connect it to our database
7. Thought a lot about how to make Dora path-exploration tool more generic; able to run without a database backend; on any computer. This is a hard problem. Web browsers are restricted from accessing local or network files, by design. Current thinking:
   - Write a simple upload-fast-trips output script, which writes data to either the database or to an Amazon S3 bucket/etcetera. Then you have a URL to the data! Point the tool to that endpoint.
   - Modify Dora to access either PostGIS or Amazon. Since Dora is just javascript it can be installed anywhere by anyone.
  
## On Deck
- Chien is working on getting the production VM's up and running
- Refactor Dora to work with URL endpoints as .CSV or PostGIS, instead of depending on a database
- Write data import scripts for CMP and Fast-trips
- Continue iterating on the data-portal options
- Once CMP database is really available with a visualizer, I'd like Diana to work with Bhargava et al, to think about what we can *do* with the speed data. Does the data make sense? What types of summaries would be helpful? So then we can code those explorations up in the coming weeks.

## Issues
- Nothing major.

## Meeting minutes
