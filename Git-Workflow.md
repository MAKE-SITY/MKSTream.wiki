
1. Fork the project to your personal github account.
2. Clone the repo to your machine from your personal account. Be careful not to clone the repo from the MAKE-SITY account.
3. Once cloned, add the master repo to your remote repos in your terminal:

git remote add upstream https://github.com/MAKE-SITY/MKSTream/

4. Pull and rebase to the latest changes from the development branch of our master repo:

git pull --rebase upstream development

4. Create a separate branch from your own master specifying what you will be working on:
	git checkout -b <branch name, ex: featureX>

**Always rebase from the development branch before pushing to your own remote!**
It is recommended that you rebase often and periodically, such as in the beginning of the everyday. This will ensure your repo is up-to-date with the main development branch of our project. If you accidentally pushed to your own remote before rebasing, you can overwrite your previous push by a force push:

git push -f origin featureX

5. During development, please be mindful our commit style guidelines.  Commit often!  After committing, push the changes to your remote branch:

git push origin featureX

6. To request your changes to be merged with the MAKE-SITY repo, create a pull request to our DEVELOPMENT branch with the summary of changes in the description.  Your pull request will be reviewed and a decision to merge or reject will be made.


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