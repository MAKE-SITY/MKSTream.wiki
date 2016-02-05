1) Fork the project to your personal github account.

2) Clone the repo to your machine from your personal account. Be careful not to clone the repo from the MAKE-SITY account.

3) Once cloned, add the master repo to your remote repos in your terminal:

`git remote add upstream https://github.com/MAKE-SITY/MKSTream/`

4) Install all server-side and client-side dependencies with:
`npm install'

bower components will automatically be installed after the node modules have been installed.

5) Pull and rebase to the latest changes from the development branch of our master repo:

`git pull --rebase upstream development`

6) Create a separate branch from your own master specifying what you will be working on:

`git checkout -b <branch name, ex: featureX>`

**Always rebase from the development branch before pushing to your own remote!**
It is recommended that you rebase often and periodically, such as in the beginning of the everyday. This will ensure your repo is up-to-date with the main development branch of our project. If you accidentally pushed to your own remote before rebasing, you can overwrite your previous push by a force push1. :

`git push -f origin featureX`

7) During development, please be mindful our commit style guidelines.  Commit often!  After committing, push the changes to your remote branch:

`git push origin featureX`

8) To request your changes to be merged with the MAKE-SITY repo, create a pull request to our DEVELOPMENT branch with the summary of changes in the description.  Your pull request will be reviewed and a decision to merge or reject will be made.

9) Once a pull request has been merged, merge your branch with your master branch and create a new branch for new development.  As good practice, you should always be working on a separate branch from your master branch.