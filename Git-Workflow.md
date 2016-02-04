




Git workflow: 

1. Fork the project to your personal github account.
2. Clone the repo to your machine from your personal account. Be careful not to clone the repo from the MAKE-SITY account.
3. Once cloned, add the master repo to your remote repos in your terminal:

git remote add upstream https://github.com/MAKE-SITY/MKSTream/

Make your own branch.
	git checkout -b [name of your branch]

Commit and rebase.
If you make a change to a file within your branch, make your commit.. Always rebase from the development branch! When to rebase: when you start working in the morning, and also before you push. This will ensure your repo is up-to-date with the main development branch of our project. 

Use the following two commands to rebase your changes on top of the up to date repo.
	git fetch upstream
	git rebase upstream/development


Having trouble rebasing? 
Try this:
**git pull --rebase upstream development**


Push to your fork.
Update your branch by pushing to it: 
	git push origin [your branch name]

Make a pull request to the development branch.
Then make a pull request to the development branch for review. 

On your fork, maintain both a master and a development branch.
After you have a pull request approved and wish to continue working, update your local master and local development branch to reflect most updated version.
*You only change your master branch whenever you're pulling a new version of the app. No work is done on your local master.