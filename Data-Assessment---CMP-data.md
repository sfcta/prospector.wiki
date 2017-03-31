## Questions from Diana

- How far back should we go within the CMP folder?  The 2015 files include some prior year data, so we could start with that folder and organize ourselves for updates going forward, but there may be reasons to look backwards at this stage.
  - *Billy: I think we want to go all the way back to 2001, right? So we'll need to verify the data is consistent across those years...*
  - *Bhargav: The previous years' data in 2015 folder should be accurate. In case where numbers have changed due to change in methodology, the numbers using latest methods should be used.*
  - *Joe: Yes, include previous years' data, as far back as available.*
- Are we storing and displaying only the synthesized results, or do we also need to worry about capturing the individual runs & raw data, e.g.:
  - For auto speeds (In CMP > 2015...> Task 11...), the file Floating Car Results 2015 v1.0_WentToLOSF.xlsx has a tab labeled "Run Times", in addition to "Aggregated Results"
  - For the transit speeds files, do we have to do anything with the APC data?
  - *Bhargav: For CMP no raw data needs to go into the data warehouse. Hopefully, fewer floating cars runs need to be done in the future. We need to figure out an approach for APC data since we need that for other applications (Fast-Trips, CHAMP validation, TNC studies etc.).*
  - *Joe: Agree that no raw LOS data needs to go into the data warehouse. Would like to better define use cases for APC data for CMP.*
- What about handling old versions of data that seem to have been subsequently been revised / superseded, e.g.:
  - In the 2015 Task 11 folder, do we care about the file 2013 LOS Monitoring Results, original and updated.xlsx).
  - In Task 13 folder, do we need both v1.0 and v2.0?
  - *Bhargav: older versions of CMP data could be handled outside the data warehouse. Only the latest versions should be used.*
- Do we need to assess the data/structure for all contents in our target files, or do we only focus on the data table(s) of particular interest for this exercise?
  - *Billy: I think we just want to focus on the data tables themselves?*
  - *Bhargav: Yes, we need to make sure all the metrics reported/tracked in Q:\CMP\CMPSF 2015\Final\CMP_2015_FINAL.pdf are in the database. We must note that other CMP datasets would go into the warehouse in the future - SWITRS, mainline and intersection counts etc.*


## Source of Data
- Where does it come from?
  - LOS data is generated through the work of a consultant team under contract to SFCTA (e.g., Iteris+Veritech)
  - **Link speed data**: consultant team downloads raw data directly from INRIX via MTC's license.
  - **Floating car runs**: physical runs are conducted by consultant team.
- Who owns it?
  - Data from both sources is manipulated by consultants with scripts to create final table of processed results.
  - **Link speed data**: SFCTA receives only processed outputs from consultants; raw data and scripts not currently provided.
  - **Floating car runs**: SFCTA receives a summary of run results as an Excel file, but this will not be included in DW.
  - A note on the INRIX data -- One of the reasons consultants have been used for this part of the effort is that INRIX periodically changes the definition of its unit of analysis (called Traffic Message Channels of TMCs), which then requires an analyst to re-work the calculations that assemble the TMCs into the segments of interest for CMP reporting.

## Current data handling
- Where does it live now? (on the network drive)
  - Planning Files on SFCTA Server [O:\CMP\LOS]
- How is it managed: subfolders? file naming? etc
  - One sub-folder for each year that monitoring is conducted; roughly every two years.
  - Within each sub-folder, organization varies, depending on exact scope of work for consultant that year.
  - Our target will be 2015 data, which has three sub-folders of interest
- Who at SFCTA is in charge of it
  - For 2017, Bhargava Sana will lead the effort.  Drew Cooper has been involved in recent years.
- What are the QA/QC steps involved when it is received?
  - General review of consultant work for quality & completeness, but no formal validation at this time.  

## Data Records & Format
- How large is one set of the data?
  - Small, typically < 10MB
- Column detail: a database will require each column to have a very specific defined TYPE.
- Missing data: how are missing cells recorded? (By column, if need be)

## Updates & Upkeep
- How often is new data delivered & available?
  - LOS results are delivered once every two years, as part of the formal CMP process.
  - *Note for future DW development: INRIX link speed data is available from MTC more frequently than biennially, but at this time, storing and displaying the fine-grained link data is a very low priority use case.  In addition, SFCTA does not (yet?) have access to the scripts needed to process the raw data into a more useful form.* 
- Does existing data get corrected/updated after arrival?
  - Yes, mostly due to minor changes in calculation methodology.  If this happens, new data should replace old.

## Privacy
- Does any aspect of this dataset have potential privacy issues?
  - None identified.
- If so are there current practices for hiding records/merging cells etc?
  - N/A

## Meta Stuff
- Are there any issues with the current setup needing attention, that might be in scope as long as we're in there doing stuff anyway?
- Other notes & findings
