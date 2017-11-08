# Using Git

### Summary ###

In an extremely brief summary, git is basically a version control that is very flexible,
fast, and secure.  While other version control takes the entire file and remembers the
entire changes, git takes a snapshot every time a commit is made, and references to these snapshot.   
This allows git to perform faster than other version control.

There are three main stages of git:  

	* committed:  data is safely stored in your local database
	* modified:   changed file but has not been committed to your local database
	* staged:	  you have marked a modified file in its current version to go into your next commit snapshot

There are many ways you can use git and below are some tutorial available for GIT tutorial:  

* [SHELL/TERMINAL](https://try.github.io/levels/1/challenges/1)
* [DESKTOP](https://help.github.com/desktop-classic/guides/getting-started/)

### Basics ###
In order to save a repository locally, you should start with a git clone.

`$ git clone [url to repository] `

In git, there are a few commands that are always used and this includes add, commmit, push, and fetch/pull.    
When you have performed a change to a file in the repository, you should perform a ` git add .`.  This will automatically add all files into a "view" to be commited and saved into a local snapshot.    
After a ` git add .` has been performed, the next step is to commit it by using `git commit -m "[message]"`.  Keep in mind that the message IS NECESSARY, git will not let you commit with a null message.  The message should be short and simple about the changes you've made to the repository.    
The last thing you should do, once commited, is to push your version to a online repository.  This can be done through the command `$ git push [alias] [branch]`.  The alias is a [remote name](https://help.github.com/articles/changing-a-remote-s-url/) that you have given to your repository (usually origin).     
Also always remember to perform a pull before your next progress, or after a commit `$ git pull`.    
### Cheat Sheet ###
[Complete Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)   
Below are commands that are commonly used by most when using git.  
Commonly is very relative, keep that in mind, so refer to the cheat sheet for complete, common, commands.  

### Terminal/Shell Commands ###
#### INITIAL COMMANDS ####

Commands | Description
------------ | -------------
$ git config --global user.name "[name]" | Sets the name you want to attached to your commit transactions
$ git config --global user.email "[email address]" | Sets the email you want attached to your commit transactions


#### REPOSITORY COMMANDS ####
Commands | Description
------------ | -------------
$ git clone [url] | Downloads a project and its entire version history through the url provided by your git host/ git server.
$ git branch | lists all local branches in the current repository
$ git checkout [branch-name] | switches to the specified branch and updates the working directory.
$ git merge [branch] | combines the specified branch's history into the current branch
$ git branch [branch-name] | creates a new branch with [branch-name] as its name


#### CHANGE COMMANDS ####
Commands | Description
------------ | -------------
$ git status | Lists new or modified files to be committed.
$ git diff	 | shows file differences not yet staged
$ git diff --staged | shows file differences between staging and the last file version
$ git add [file] | snapshots the file in preparation for versioning
$ git add . | snapshots the entire project directory in preparation for versioning
$ git commit -m "[descriptive message]" | records file snapshots permanently in version history


#### CHECK VERSION HISTORY ####
Commands | Description
------------ | -------------
$ git log | Lists version history for the current branch
$ git log --follow [file] | lists version history for a file, including renames
$ git show [commit] | outputs metadata ad content changes of the specified commit


#### FIX A COMMIT ####
Commands | Description
------------ | -------------
$ git reset [commit] | undoes all commit after [commit], preserving changes locally


#### TALKING TO ONLINE REPOSITORY ####
Commands | Description
------------ | -------------
$ git fetch | downloads all history from the repository bookmark
$ git merge [branch] | combines branch into current local branch
$ git push [alias] [branch] | uploads all local branch commits to online repository
$ git pull | downloads bookmark history and incorporates changes