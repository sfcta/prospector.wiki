# SFCTA Warehouse

We're building a data warehouse for SFCTA! Find all kinds of details and documentation about it here.

## [[Phase 1: Setup Data Warehouse and Visualization Infrastructure]]

The first phase of this project was implemented in May-June 2017. Several decisions about the technologies and architecture of this system were made especially in the context of CMP and Dynamic Transit Assignment (Fast-Trips) data. A PostgreSQL database backend was setup along with PostGREST restful API. Prototype visualizations were setup on [Prospector](http://prospector/). The effort culminated with the release of a map visualization of TNC trips in SF - [TNCs Today Data Explorer](http://tncstoday.sfcta.org/).

## [[Phase 2: CMP 2017 Visualizations]]

The main objective of the current phase will be to develop neat visualizations using CMP data and releasing them to the public along with CMP 2017 final report. 

## [[Task 2: Design Data Warehouse | Task 2: Design Warehouse]]

The main deliverable for Task 2 is the design of a data warehouse structure and implementation platform — for both near-term and long-term data acquisition, archival, retrieval, reporting, and visualization.

These tasks will be flexible, based on findings from Task 1, our continuing conversations and research, as well as findings from straw-man implementations.

- See [[Software and Tools]] for the packages we're considering using

## [[Task 3: Develop Data Acquisition and Maintenance Protocols & Procedures | Task 3: Data Protocols & Procedures]]

We will develop a set of data acquisition and maintenance protocols and procedures for incorporating dynamic transit assignment (DTA) model outputs, observed transit AVL and APC data, congestion monitoring data (CMP), and observed traffic count data. 

- Initially we will focus on DTA and CMP datasets

These protocols and procedures will address issues such as the extent of pre-processing of data, data warehouse and data change management, frequency of data updates, and archiving. 

## [[Task 4: Implement Data Warehouse | Task 4: Implement]]

Based on the findings and deliverables from tasks 1 through 3, we will install and configure the new data warehouse implementation. We will work together to produce tests of the of platform for both robustness and usefulness. This process will continue iteratively, with the end goal of a usable, useful platform for SFCTA staff.

## [[Task 5: Documentation]]

This wiki site will be the main repository for the data warehouse documentation. As needed and as directed by SFCTA staff, we'll also produce additional documention in other formats.
