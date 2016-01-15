commit message structure: [subject of change] added x to x.js

Example messages:
[feat] Added HTML and styling to groupCreationView.js
[fix] stopped group creation page from double submitting in groupCreationController.js

In the brackets goes a broad category from the list below. After the brackets is a description. The commit message should always end with the name of the file being modified. If you are editing more than one file at a time for your feature, then make separate commits for each file.

If you are working on a feature that is closely spread between multiple files, then you can roll them into a single commit and put the name of the folder at the end of your commit message.

feat (new feature for the user, not a new feature for build script)

fix (bug fix for the user, not a fix to a build script)

docs (changes to the documentation)

style (formatting, missing semi colons, etc; no production code change)

refactor (refactoring production code, eg. renaming a variable)

test (adding missing tests, refactoring tests; no production code change)

chore (updating grunt tasks etc; no production code change)

structure (Adding directories/files for later use)






Git workflow: 
Make a fork:

Create a fork from the main repo to your github profile.
Clone the repo to your machine from your fork. IMPORTANT: DO NOT CLONE THE MAIN REPO! THIS ANGERS THE SCRUM MALEK
Add a remote. 
After pulling down the repo, add a remote:
git remote add upstream [git url of the master repo] .git 

Make your own branch.
	git checkout -b [name of your branch]

Commit and rebase.
If you make a change to a file within your branch, make your commit.. Always rebase from the development branch! When to rebase: when you start working in the morning, and also before you push. This will ensure your repo is up-to-date with the main development branch of our project. 

Use the following two commands to rebase your changes on top of the up to date repo.
	git fetch upstream
	git rebase upstream/development

	-----------------------------------------
Having trouble rebasing? 
Try this:
git pull --rebase upstream development
	-----------------------------------------
Push to your fork.
Update your branch by pushing to it: 
	git push origin [your branch name]

Make a pull request to the development branch.
Then make a pull request to the development branch for review. 