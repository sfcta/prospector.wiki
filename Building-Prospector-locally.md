Now for the fun part! It's time to download the latest code for Prospector, get it running locally on your own computer, and maybe make some changes and see what happens.

## Step 1) Clone the latest code and install all dependencies

Use git to clone the most recent version of the website into a folder on your PC:

```bash
# Clone the repo  - or use your own personal fork, i.e. git@github.com:billyc/my-fork.git
git clone https://github.com/sfcta/warehouse.git
cd warehouse\prospector
```

Then install all the jekyll and webpack dependencies needed to build prospector:

```bash
# Set up jekyll dependencies
bundle install  

# Set up node dependencies
npm install
```

## Step 3) Build, serve files locally, and update automatically

Okay so actually you didn't need to do anything at all in step 2, but I wanted you to know what some of the underlying commands were. In typical usage, all you actually need to do is:

`npm run prospector` 

Node will run `webpack --watch`, `jekyll serve --incremental`, and keep both processes running and watching for any changes and recompile the site as necessary. Try it!

Once the jekyll server is running, you can browse to http://localhost:4000 to see the site and test your local changes. If you edit any source files, jekyll will rebuild things automatically.

*Condragulations, you have built Prospector locally!*

## Extra credit: Some useful build commands

There are two systems which work together to build the Prospector web site. `Jekyll` builds the layout & structure of the website, while `webpack` compiles the javascript code and support libraries into a form that all browsers can read. The good news is, once everything is set up properly, both systems will update things for you automatically and just dump the built site into the `build` subfolder.

Some useful commands:

- `webpack` compiles the javascript files listed in the file `package.json` and output into the `bundles` folder.
- `webpack --watch` compiles the javascript and will keep running, watching for changes in the source .js files. If any of them change, it will regenerate the bundles. `CTRL-C` will quit the program.
- `jekyll build` generates the output website from the files in the `src/` folder and writes everything to the `build/` folder. It will also convert any .md (markdown) files into HTML.
- `jekyll build --incremental` will only build files that have changed.
- `jekyll serve` will build the site, and start a simple webserver on http://localhost:4000. Just like webpack, it senses any changed files and will rebuild the site on demand. `CTRL-C` to quit the server.
- `jekyll serve --incremental` will build just the needed files, and run the local webserver,

You can now move on to [[Publishing your changes]]
