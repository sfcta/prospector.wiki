## What got done this week
- Last week was slow due to Billy & Diana vacations.
- Fast-trips: "Dora" path explorer tool is a barebones visualizer of each person's path options:
  - See it in action at http://sfcta-warehouse.surge.sh
  - It uses data from the `path_mappoints.csv` file, which I imported into the PostGIS database using a very small script
  - And then it calls the GeoServer API to fetch the relevant data rows
  - UI is based on Node/Javascript + Vue. Just a few hundred lines of code so far
- CMP: Took a first stab at a dataset table structure, available here for review:
  - [[CMP Data Schema]]

## On Deck
- Evaluating how initial CMP data structure works in PostGIS
- Writing data import scripts for CMP and Fast-trips
- Think about refactoring Dora to work with .csv file directly instead of depending on a database
- Starting to explore the "CKAN" data warehouse software product, as a front-end for accessing CMP data

## Issues
- Should the Fast-Trips data be a standalone tool? See [Issue #1](https://github.com/sfcta/warehouse/issues/1)
- I need an SFCTA volunteer who wants to work alongside me in writing the data import scripts. This knowledge needs to be in-house

## Meeting minutes

## Follow-ups 
- Task 1 is essentially complete; please review memo and let me & Diana know if you need anything further documentation.
