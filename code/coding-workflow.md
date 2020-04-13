# Coding workflow

This document outlines the best practice workflow for editing Cantr code, including usage of git, the test server, the production environments (test and game), and the production data base.

This relies heavily on [Pro Git](https://git-scm.com/book/en/v2).

# Coding on home computer

* First clone the repository to your home computer (only first time you work on the code) `git clone https://gitlab.com/cantr/game.git`.
* Create a branch for the task you intend to perform, for example to change something about resource depletion
`git branch user/<YOUR_USERNAME>/add-resource-depletion` and then switch to this branch `git checkout user/<YOUR_USERNAME>/add-resource-depletion`.
* Make any edits you wish to make.
* Add edits to your local repository, e.g. after changing index.php: `git add index.php`. This has to be done for all changes.
* Commit edits using `git commit -m "#<TRELLO_STORY_ID>: Adding resource depletion"`. Note that the add and commit step can be merged to `git commit -a -m "#<TRELLO_STORY_ID>: Adding resource depletion"`, which adds all modified files.
* Push changes to remote server, but still as separate branch: `git push origin user/<YOUR_USERNAME>/add-resource-depletion`.

# Testing on test server

Note: It requires SSH access to the server.

You should have your changes tested locally and merged with master branch before testing them on test server.

* Login to Cantr server using SSH.
* Go to folder /home/http/test.cantr.net
* Run `/root/tools/teup.sh` to pull the latest version of master, recompile SCSS styles and perform db migrations. If the script fails, then make sure the git repo in the directory you are in doesn't contain any local changes and its branch is currently master.
* You can login to your account on http://test.cantr.net and perform manual tests
* If you made any changes to smarty templates, then you need to run them manually here: http://test.cantr.net/index.php?page=tplman

When any new commit is added to master, you can run teup.sh script again.

If you need to test something from your private branch on TE, then remember to always checkout it to master after work is done. But it's better to avoid that at all, because it may result in database corruption.

# Changes to the database
All changes you do for the database should be performed through database migration tool. When you make some change, for example add a column, you should write a database migration step in `MigrationManager`. It should be run just after upgrading the code using script `storage/setup_db.php`.

## Example migration

To make a migration you need to add a function as an element of `$this->migrations` of MigrationManager. The function should get Db $db instance as a parameter. It should be added at the end of the array. For example assuming there are already 9 migration scripts you need to add the tenth at the end:

```php
$this->migrations = [
  10 => function(Db $db) {
    $db->query("REPLACE INTO access_types (id, description) VALUES (53, 'Allowed to see admin data')");
  },
];
...
```

This migration will be run upon release and will add a value to `access_types`, because it's required by the new code.
Each migration step should be idempotent, which means it should be possible to run it multiple times and it shouldn't break, what's why REPLACE was used instead of INSERT INTO. That's because DDL queries in MySQL cannot be done in a transaction, so there's always a risk the migration will fail halfawy.
Usually we want to use constants everywhere and reuse code, but migrations are an exception. Migration shouldn't be affected by the later changes in the code, so values should be hardcoded. Imagine you write a migration using constant PlayerConstants::STATUS_APPROVED and 2 years later somebody removes this constant. It'd be necessary to waste time for fixing the old migration.

A common case in migration script is adding new translatable texts to the game. There's a helper function for that, called `$this->addTexts()`. It takes an array of translations, where the key is the translation tag and the value is the text in English. Example for adding tag `error_cannot_build_travelling`:

```php
      11 => function(Db $db) {
        $this->addTexts($db, [
          "error_cannot_build_travelling" => "Cannot start a project when travelling",
        ]);
      },
```

Note: You should run migration steps on TE only after merging the code to master. Otherwise it will break master branch on TE. If you need to experiment, then use your local environment.

To run migrations on your local environment, you need to directory `docker/` in project root and run `./scripts.sh db`. If you ever need to replay the migration, you need to manually change the version number in the table `db_version`.

# Changes to text templates
To create a new translation, click on 'Manage translations' on the bottom of the player page, then [add] button next to 'Website texts'. Finally, specify a tag name and its content. The target language should be English.

# Updating production environment
Production environment (`/home/http/www.cantr.net/`) is not a git repository so the files need to be copied manually.
You need to provide a list of files that have changed since the code was copied to production for the last time.

## Changes to the production code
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

When you remove some files, then instead of `live_export.sh` use simple `rm`

When the file is ready, then you can run the script to move all the files at the same time:
`./myexport.sh`

If you want to change the database, then it should be done at the same time.

Remember that both the code and database of the intro server are separate from the MAIN server, so they need to be updated separately. (TODO)

### Changes to the production database

The export script should have the following lines at the end:

```php
cd storage
php5 setup_db.php
```

It will perform all migration steps that were not performed yet.