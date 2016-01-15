# Commit Message Structure
[tag] <past tense message> ...to... <specific file>
# Tags
[feat] - new feature for the user, not a new feature for build script
[fix] - bug fix for the user, not a fix to a build script
[doc] - changes to the documentation
[style] - formatting, missing semi colons, etc; no production code change
[refactor] - refactoring production code, eg. renaming a variable
[test] - adding missing tests, refactoring tests; no production code change
[chore] - updating grunt tasks etc; no production code change
[structure] - adding directories/files for later use

# Example messages
[feat] Added HTML and styling to groupCreationView.js
[fix] stopped group creation page from double submitting in groupCreationController.js

In the brackets goes a broad category from the list below. After the brackets is a description. The commit message should always end with the name of the file being modified. If you are editing more than one file at a time for your feature, then make separate commits for each file.

If you are working on a feature that is closely spread between multiple files, then you can roll them into a single commit and put the name of the folder at the end of your commit message.
