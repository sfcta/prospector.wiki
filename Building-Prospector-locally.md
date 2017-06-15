This is a little confusing. There are two parts to building the Prospector front-end. We use `jekyll` to build the *layout & structure of the website itself*, and we use `webpack` to *compile the javascript* on the individual pages and components. 

Depending on what you're trying to accomplish, you may only need to do one or the other of those two steps. This page describes both.

## 1) Clone the latest code and install all dependencies

You may want to make your own personal fork of the warehoseTo set up a new folder with the latest code, run the following commands:
```bash
# Clone the repo  - or use your own personal fork, i.e. git@github.com:billyc/my-fork.git
git clone git@github.com:sfcta/warehouse.git
cd warehouse\prospector

# Set up jekyll dependencies
bundle install  

# Set up node dependencies
npm install
```

## 2) Compile javascript
Any time you change the javascript code, you need to run it through `webpack` so it gets converted into a form that is cross-browser compatible. It's just one command:
```
webpack
```

## 3) Build the website using jekyll
After you've run the javascript through webpack, you can build the site. Jekyll is a "static site processor", which means it takes the markdown and template files in the working directory, and converts them into a full HTML website in the `build/` subfolder.  That subfolder contains the website which you then want to host somewhere.

Depending on what you want to do, you want to choose one of these commands:
```bash
bundle exec jekyll build                # Build the site, and save them in the build/ subfolder
bundle exec jekyll serve                # Build, and start a local webserver at http://localhost:4000 for debugging
bundle exec jekyll serve --incremental  # Build and serve, using incremental (faster) builds -- sometimes janky
```

Let's say you try the third command. You should now be able to browse to http://localhost:4000 and see the site!

*Condragulations, you have built Prospector locally!*

You can now move on to [[Pushing your changes onto the Internet]]
