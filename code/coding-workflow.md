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
* Update the test server repository: `git pull`.
* Switch to the branch you want to test: `git checkout add-resource-depletion`.

Using `git commit` and `git push` you can keep making changes on your local computer; using `git fetch` you can keep updating the test environment.

When you're done or taking a lengthy break, best to revert the test server back to the master branch: `git checkout master`.

## Changes to the database
There is no database migration/versioning system, so changes need to be done manually when the code on TE is updated. You need to prepare the commands and execute them right after pulling the new code, either using mysql client `mysql -u root -p cantr_test` or phpmyadmin `mysql.cantr.net` (you need a password for both).

## Changes to text templates
To create a new translation, click on 'Manage translations' on the bottom of the player page, then [add] button next to 'Website texts'. Finally, specify a tag name and its content. The target language should be English.

## Updating production environment
Production environment (`/home/http/www.cantr.net/`) is not a git repository so the files need to be copied manually.
You need to provide a list of files that have changed since the code was copied to production for the last time.

### Changes to the production code
First, make sure the code works on your local environment. Then create a merge request of a branch to master branch in GitLab so it can be reviewed by the other people. After the merge request gets merged, your code is available on master. You can test it on test environment and if it works, then you can copy the files from the test environment to production environment.

```
cd /home/http/www.cantr.net/
/root/tools/fdiff.sh
```

You will see the list of all files that are different between TE and MAIN.

Now you need to create a bash script that will copy the files from TE to MAIN. Usually just reuse file 'myexport.sh'. Its lines should look like that:

`./live_export (name of file relative to /home/http/www.cantr.net directory)`

e.g.
`./live_export lib/classes/locations/LocationFinder.php`

When the file is ready, then you can run the script to move all the files at the same time:
`./myexport.sh`

If you want to change the database, then you need to do it at the same time.

Remember that both the code and database of the intro server are separate from the MAIN server, so they need to be updated separately. (TODO)

### Changes to the production database
