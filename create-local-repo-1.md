
###1. Getting your own copy of the project repo
In this workflow, you make edits to your own local copy of the project files.  The first step is for you to 'fork' the project on GitHub. 
 
* go to [GitHub](https://github.com/) and log in
* navigate to the [project page](https://github.com/MaptimeMSP/nacis2015-map)
* in the upper-right corner of the page, click the 'Fork' button to create your own copy of the project repo on GitHub

![forkscreenshot](https://cloud.githubusercontent.com/assets/5023024/8818279/01230812-3005-11e5-9323-3a8b006d6168.png)


###2. Clone your repository to a local machine
After you fork the project repository, you will end up on the GitHub page for your own copy of the repo. Next, you will clone your repo to your local computer so that you can edit the files.  

* copy the text in the box on the bottom right of the page that says 'HTTPS clone URL'

* open up your shell (Terminal on OSX or Git Bash on Windows) and navigate to where you want to put your local repository.  _If you don't have a Sites or projects file in your user directory, you may want to create one._

* in your shell, clone the repo by typing `git clone` and then the URL that you copied from your page. _Of course your string will have your real GitHub username._    
`git clone https://github.com/YOUR-USERNAME/nacis2015-map.git`

* If you haven't [[configured your Git client software|configure-your-git]], now is a good time to do that too.

###3. Take a look at your local your local repo

Using either the GUI file explorer on your computer or the commandline, take a look at your new local repo.  In your shell, type:

`ls` to list files and directories, and you should see a new directory called nacis2015-map
`cd nacis2015-map` to change to the project directory
`ls` or `ls -l`to list the files in that directory

Use the Git commandline tools to learn more about the repo:
`git status` should return
```bash
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
```

Since you just cloned the 'origin' repo, your GitHub fork of the project repo, your local copy should be up-to-date with 'origin'.

`git remote -v` will return something like
```bash
origin https://github.com/YOUR_USERNAME/nacis2015-map.git (fetch)
origin	https://github.com/YOUR_USERNAME/nacis2015-map.git (push)
```

###4. Configure your local repo to add the upstream repo
On a project like this, where there are a lot of people participating, as soon as someone's changes make their way into the official project repo, your fork on Github and your local repo will be stale or 'behind' the 'upstream' repo.  To detect and give us a way to deal with this, we configure an 'upstream' repo.  

We just saw with `git remote -v` that we have one remote repo configured, now we will add the official project repo as the upstream repo using the `git remote`.  Go back to [official project repo](https://github.com/MaptimeMSP/nacis2015-map) can copy the HTTPS Clone URL again.

To add the upstream repo, type:

`git remote add upstream https://github.com/MaptimeMSP/nacis2015-map.git`

Then, verify that you have added it:

`git remote -v` which should return 
```bash
origin	https://github.com/YOUR_USERNAME/nacis2015-map.git (fetch)
origin	https://github.com/YOUR_USERNAME/nacis2015-map.git (push)
upstream	 https://github.com/MaptimeMSP/nacis2015-map.git (fetch)
upstream	 https://github.com/MaptimeMSP/nacis2015-map.git (push)
```

Next Step: [[Add a Data Point|add-datapoint-2]]

