This is a little confusing. There are two parts to building the Prospector front-end. We use `jekyll` to build the *layout & structure of the website itself*, and we use `webpack` to *compile the javascript* on the individual pages and components. 

Depending on what you're trying to accomplish, you may only need to do one or the other of those two steps. This page describes both.

## Step 0) Clone the latest code and install all dependencies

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

## 1) Build the website layout using jekyll
Jekyll is a "static site processor", which means it takes the markdown, template, and layout files in the working directory, and converts them into a full HTML website in the `_site/` subfolder. The output is called a static site because it doesn't require any running processes other than the webserver itself: it's just a big pile of html, css, and javascript files. 

Depending on what you want to do, you want to choose one of these commands:
```bash
jekyll build                # Build the site: files go into _site/ subfolder
jekyll serve                # Build into _site and serve at http://localhost:4000
jekyll serve --incremental  # Build using incremental (faster) -- sometimes janky
```
Usually I want the third command. WHen it's running, you can browse to http://localhost:4000 to see the site and test your local changes. While jekyll is running, you can edit any files in your editor and it will recompile things automatically.

## 2) Compile javascript
Except for javascript! Any time you change the javascript code, you need to run it through `webpack` so it gets converted into a form that is cross-browser compatible. It's just one command:
```
webpack
```

*Condragulations, you have built Prospector locally!*

You can now move on to [[Pushing your changes onto the Internet]]
