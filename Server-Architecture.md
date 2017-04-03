to be added -- things that will need to be documented include:

* Virtual machines: separation of subsystems for database, front-end, web proxy, maybe even analysis?
* Development vs. Production: ensuring we can experiment with changes without breaking the live system
  - Travis CI for testing?
  - DevOps approach for pushing changes live?
* Cloud vs. internal: something tells me we should keep things internal, while also being "cloud ready"
  - Which probably means supporting Docker
* Backup & Recovery plan
  - Maybe bump this to be its own separate page
