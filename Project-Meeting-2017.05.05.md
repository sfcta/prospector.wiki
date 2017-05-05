## What got done this week
1. Chien provisioned the "Prospector" VM machines on the local network.
2. Big focus on the CMP Auto visualization this week: http://sfcta-cmp.surge.sh shows latest version with:
   - AM/PM selector
   - Link colors by LOS A-F
   - Two-way directionality "offsets" on links
   - Year slider which chooses the colorset for the map
   - "Light" theme not as complete but available at http://sfcta-bootstrap.surge.sh/pages/cmp.html
3. Jayne did some additional work on getting some missing data into the CMP dataset (ongoing)
  
## On Deck
- Billy/Chien working together to decide on where the data API will live. It needs to be world-accessible for the eventual external site to work; that means either a firewall passthrough or a VM on Amazon/etc.
- Jayne working on CMP Auto speed data cleanup
- Billy to add Query pane to the auto speed visualizer. Per conversation with Joe and our initial scope, this will probably be the last thing added in version 1 of the CMP auto-speed exploration tool.
- (Carryover) - Refactor Dora fast-trips tool to work with URL endpoints as .CSV or PostGIS, instead of depending on a database
- (Carryover) - Write data import scripts for CMP and Fast-trips

## Issues
- From last week we said Diana could work with Bhargava et al, to think about what we can *do* with the auto speed data. I'm now thinking the auto speed data has already gotten a lot of attention and we should move onto transit speeds soon. Maybe Diana can work with Jayne on getting the dataset ready?

## Meeting minutes
