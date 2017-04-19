# What is Intro server?
Intro server is a separate instance of the game world, with a separate database and located on a subdomain. It also uses completely separate code placed in /home/http/intro.cantr.net
Further, the main game instance (cantr.net) will be called MAIN. The intro.cantr.net instance will be called INTRO.
When intro town is disabled for some language group, then every new player is processed using the old system (register -> wait for confirmation email -> log in to MAIN).

# Mentor access
Adding a mentor character is very easy. Go to player info page using PD tools on MAIN. Then you'll see the option "Add mentor char on INTRO:", where you can select language and confirm creation of a mentor character.
It's possible to create mentor characters even for languages, which are unavailable for new players.

# Enabling/disabling a language
When enabling a INTRO server for a language group it's better to have all the pending applications processed, so there won't be any risk of data mismatch.
Then login to the database and go to `cantr_intro`.`languages`. When intro town for a language group is enabled, then there's 1 in column `spawning_allowed`. Change it to 1 for a language you are going to enable.

# Adding a language
Enabling intro is very easy considering there are just 19 languages which were available at the moment when whole INTRO server was created. If there was any new language added since the day intro server was introduced, then you have to create a spawn point for that language. Spawn points are managed in file lib/util/util.duplicate_intro_database.inc.php and require then running a script which copies the MAIN database preserving only the tables: "players", "chars", "newevents", "languages", "spawninglocations".
It's keeping the mentor accounts and characters, but removes the objects and buildings. Yes, `spawninglocations` table is preserved too, which means you first have to drop table `cantr_intro`.`spawninglocations` manually. Then update util.duplicate_intro_database.inc.php and add a key-value pair to array $spawnPoints. The key is name of the language taken from `cantr_cantr`.`languages`, while value is the location ID. You need to find a suitable location, but I can't help you with it. After running a script you'll be able to create mentors or enable intro town for a new language.

# Updating code on intro
Code on INTRO is separate, so it's no surprise it needs to be synchronized with the production code. I suggest to do it some time after exporting changes to MAIN server. It's also best when all the changes on TE are already synced with MAIN. Then you can run the following command as root:

```bash
/home/http/intro.cantr.net/intro_copy.sh 
```
You can inspect the script, because it's simply copying all important directories.

It's better to use test.cantr.net, because our incorrect file structure stores user-uploaded pictures in the www/, so it's better to copy less crap.
After copying these directories it's best to make sure the ownership of all these files. It should be intro:intro

After syncing the files you can run all the SQL queries which change structure of the database to make it the same as on MAIN server.

# When you need to set up INTRO server from scratch
The more straightforward but also DEVASTATING way is to drop the old `cantr_intro` database, remove contents of intro.cantr.net, copy everything from test.cantr.net to intro.cantr.net and run `util.duplicate_intro_database.inc.php`  to have a clean instance of INTRO. It removes all the data, including enabled/disabled languages and mentor characters. It should be done ONLY when database on intro server is irreversibly corrupted which makes it impossible to keep intro server working.
