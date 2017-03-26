## Questions from Billy

Since everything is computer-generated, it looks like consistency is going to be really easy (unlike CMP).

* Fast-trips data dictionary is at https://github.com/osplanning-data-standards/dyno-path/tree/dev

The main question I have is about workflow. Can you envision ever wanting to process individual fast-trip records in SQL itself? Or is it more likely that you'll always export the data back out to Python or R? If we can just store the CSV files as blobs instead of mapping out the whole SQL column structure, it would save a ton of work... but only if you'd **never** want to dig into the records while they're *inside* the database. 

Said another way: I'm imagining doing a lot of work to fold five CSV files into five database tables, and then as analysts, you'd end up always wanting to export the run back out to CSV before you do anything with it... in which case, why not just save the files as database blobs? 

Other questions:

- My understanding is that CHTS data is under privacy restrictions. We need to talk about whether these can be in the database -- and whether the public (or even if I) should have access to it.
- You said I should look at =pathset_links.csv= and =pathset_paths.csv=. Are those the only two files ever used from the model outputs? Most of the other CSV files are pretty small and could also be stored, if they will be needed
- Except for =veh_trips.csv= and =pathset_mappoints.csv=. Those are pretty big and if we can drop them, it would help us keep the database size down. Are they needed?
- How are model outputs currently analyzed? 
  - Which files are used
  - What tools process them? Excel, Python, R? Anything else?
- If we're going to automate storage of model outputs in the database, we should save meta-data about the run:
  - Project 
  - Scenario 
  - Tags
  - Notes
  - Scenario Year? (or is that a tag)
  - Timestamp
  - Analyst
