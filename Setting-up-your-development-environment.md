To edit the Prospector website, you will need some software installed and set up on your local machine. This walkthrough should get you there: please edit if you find omissions or mistakes!

# Step 1) Set up Jekyll: the static website generator

Jekyll is a pain to set up on Windows 7. It's much easier on Windows 10, alas. Anyway I found this guide https://labs.sverrirs.com/jekyll/ which I've cribbed below:

  1. Install [Ruby 2.2.6 32bit version](https://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.2.6.exe)
  2. Install [Ruby Dev Kit](https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe)
  3. Run Ruby Installer, and be sure to select *Add Ruby to PATH* in the installer
  4. Extract RubyDevKit into `C:\RubyDevKit`
  5. Open command terminal, and do the following:
     ```bash
     cd C:\RubyDevKit
     ruby dk.rb init
     ruby dk.rb install
     ```
  6. Install jekyll and its dependencies:
     ```bash
     gem install jekyll bundler wdm
     gem install listen -v 3.1.5
     ```
Condragulations, you have jekyll!

# Step 2) Set up Node.js and NPM: the javascript platform

# Step 3) You will want a good text editor

The is the topic of many flamewars. I really like Sublime Text 3 and Notepad++ but please use whatever you want

# Step 4) You will need Git

- If you don't already have Git installed, get it from from https://www.git-scm.com
- There are several settings which make Git work better; open a command prompt and type in the following commands:

```bash
git config pull.rebase true
git config push.default simple
git config --global user.name [Your Name]
git config --global user.email [Your Email]

