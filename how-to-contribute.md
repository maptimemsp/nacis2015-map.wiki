## Contributing to the Project

This entire project is hosted on Github, the map, the data, all of it.  This allows you to add to or modify all parts of the project using this workflow.  

### At a high level, you will:
* fork this project on Github
* clone your fork of the project to a local computer
* make your edits
* add and commit the changes to your local repo
* push to your GitHub fork of the project
* create a pull request on GitHub

### The project admins will then:
* review the pull request
* merge the commit into the project master branch and resolve any conflicts
* merge master into the gh-pages branch

## Adding a new point to the map!
Probably the most simple way to start contributing to the project is to add one of your favorite places to the map.  To do this, you will add some data to a file called places.json.  _We will learn how to do this using commandline tools (bash on OSX or Git Bash on Windows).  There are GUI Git tools that can help you with this too._

###1. Getting your own copy of the project repo
In this workflow, you make edits to your own local copy of the project files.  The first step is for you to 'fork' the project on GitHub. 
 
* go to [GitHub](https://github.com/) and log in
* navigate to the [project page](https://github.com/MaptimeMSP/nacis2015-map)
* in the upper-right corner of the page, click the 'Fork' button to create your own copy of the project repo on GitHub

###2. Clone your repository to a local machine
After you fork the project repository, you will end up on the GitHub page for your own copy of the repo. Next, you will clone your repo to your local computer so that you can edit the files.  

* copy the text in the box on the bottom right of the page that says 'HTTPS clone URL'

* open up your shell (Terminal on OSX or Git Bash on Windows) and navigate to where you want to put your local repository.  _If you don't have a Sites or projects file in your user directory, you may want to create one._

* in your shell, clone the repo by typing `git clone` and then the URL that you copied from your page. _Of course your string will have your real GitHub username._    
`git clone https://github.com/YOUR-USERNAME/nacis2015-map.git`

###3. Set up Git (if you haven't already)
Set your name and email address in your local Git instal so that they are automatically included in your commits.  Use the same email address that your used to register with GitHub. _Note that your email address will be exposed when contributing to public repos, but there is a [way to avoid that](https://help.github.com/articles/keeping-your-email-address-private/) if it is a big concern._  

In your shell type:

`git config --global user.name "YOUR NAME"`

`git config --global user.email "YOUR EMAIL ADDRESS"`



