After you've built and tested the CMP site locally on your own machine, you probably want to publish your changes! We do this in two phases: first, publish to the internal http://prospector server for testing, and then publish to http://congestion.sfcta.org.

- Instructions for publishing Prospector internally are at:
  - https://github.com/sfcta/warehouse/wiki/Publishing-your-changes

## Publishing to http://congestion.sfcta.org

The external CMP site is hosted as a separate Github repository using Github Pages. The basic steps are as follows:

1. Clone and/or pull from https://github.com/sfcta/cmp
    - `git clone git@github.com:sfcta/cmp.git ; cd cmp`
2. Switch to `gh-pages` branch:
    - `git checkout gh-pages`
3. Copy (recursively) the built warehouse/prospector site from your local machine (assuming you're using Git Bash; or just use Windows Explorer):
    - `cp -r ~/my-warehouse-repo/prospector/build/* .`
4. Delete lots of extraneous folders that are part of warehouse but aren't part of the CMP site:
    - `rm -rf autolos cmp-v0 safety tnc viz-template walkskims`
5. Copy the standalone site HTML to the root index:
    - `cp standalone/index.html .`
6. Add, commit and push! After a minute or so, Github will update the site at http://congestion.sfcta.org
    - `git commit -a -m "latest release comment"`
    - `git push   # first time use 'git push origin gh-pages'`

### TL;DR
Seems like a lot of steps, but after you've cloned and pushed once it just boils down to this one script:
```bash
cd ~/my-cmp-repo
cp -r ~/my-warehouse-repo/prospector/build/* .
rm -rf autolos cmp-v0 safety tnc viz-template walkskims
cp standalone/index.html .
git commit -a -m "latest release comment"
git push
```