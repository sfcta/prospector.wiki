Now for the fun part! It's time to download the latest code for Prospector, get it running locally on your own computer, and maybe make some changes and see what happens.

## Step 1) Clone the latest code and install all dependencies

Use git to clone the most recent version of the website into a folder on your PC:

```bash
# Clone the repo  - or use your own personal fork, i.e. git@github.com:billyc/my-fork.git
git clone https://github.com/sfcta/prospector.git
cd prospector\prospector-frontend
```

Then install all the jekyll and webpack dependencies needed to build prospector:

```bash
# Set up jekyll dependencies
bundle install  

# Set up node dependencies
npm install  # this tries to install the latest version of node packages given the constraints in package.json
# so alternatively, run (if you don't want to deal with potential breaking changes in other packages)
npm ci  # this installs exactly what's in package-lock.json
```

## Step 3) Build, serve files locally, and update automatically

In the npm config file  `package.json`, I set up a command script which does all the site building for us automatically. All you need to do is open a command window and run:

`npm run prospector` 

Node will run `webpack --watch` and `bundle exec jekyll serve --incremental` concurrently, and keep both processes running and watching for any changes. It will recompile "incrementally" whenever you save a source file. 

Once the jekyll server is running, you can browse to http://localhost:4000 to see the site and test your local changes. Try it!

*Condragulations, you have built Prospector locally!*

## Extra credit: Some useful build commands

There are two systems which work together to build the Prospector web site. `Jekyll` builds the layout & structure of the website, while `webpack` compiles the javascript code and support libraries into a form that all browsers can read. The good news is, once everything is set up properly, both systems will update things for you automatically and just dump the built site into the `build` subfolder.

Some useful commands:

- `webpack` compiles the javascript files listed in the file `package.json` and output into the `bundles` folder.
- `webpack --watch` compiles the javascript and will keep running, watching for changes in the source .js files. If any of them change, it will regenerate the bundles. `CTRL-C` will quit the program.
- `bundle exec jekyll build` generates the output website from the files in the `src/` folder and writes everything to the `build/` folder. It will also convert any .md (markdown) files into HTML.
- `bundle exec jekyll build --incremental` will only build files that have changed.
- `bundle exec jekyll serve` will build the site, and start a simple webserver on http://localhost:4000. Just like webpack, it senses any changed files and will rebuild the site on demand. `CTRL-C` to quit the server.
- `bundle exec jekyll serve --incremental` will build just the needed files, and run the local webserver,

You can now move on to [[Publishing your changes]]
