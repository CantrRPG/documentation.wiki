# Coding workflow

This document outlines the best practice workflow for editing Cantr code, including usage of git, the test server, the production environments (test and game), and the production data base.

This relies heavily on [Pro Git](https://git-scm.com/book/en/v2).

## Coding on home computer

* First clone the repository to your home computer (only first time you work on the code) `git clone https://gitlab.com/cantr/game.git`.
* Create a branch for the task you intend to perform, for example to change something about resource depletion
`git branch add-resource-depletion` and then switch to this branch `git checkout add-resource-depletion`.
* Make any edits you wish to make.
* Add edits to your local repository, e.g. after changing index.php: `git add index.php`. This has to be done for all changes.
* Commit edits using `git commit -m "Adding resource depletion"`. Note that the add and commit step can be merged to `git commit -a -m "Adding resource depletion"`, which adds all modified files.
* Push changes to remote server, but still as separate branch: `git push origin add-resource-depletion`.

## Testing on test server

* Login to Cantr server using SSH.
* Go to folder /home/http/test.cantr.net.
* Update the test server repository: `git fetch origin`.
* Switch to the branch you want to test: `git checkout add-resource-depletion`.

Using `git commit` and `git push` you can keep making changes on your local computer; using `git fetch` you can keep updating the test environment.

When you're done or taking a lengthy break, best to revert the test server back to the master branch: `git checkout master`.

## Changes to the database

## Changes to text templates

## Updating production environment

*Can someone else fill this out, please?*

### Changes to the production code
### Changes to the production database
