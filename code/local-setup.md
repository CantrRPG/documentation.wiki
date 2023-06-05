# Cantr is run on Linux

## Using Docker
[Example local setup video](https://vimeo.com/833186314/53438f2394?share=copy)

Note: If using a Linux virtual machine inside Windows, you may need to use vagrant for an image that already has docker installed, or install it in the vagrant machine (for some reason vagrant works). Example: https://app.vagrantup.com/pristine/boxes/ubuntu-budgie-18-x64 This is because docker needs Hyper-V to be on and virtualbox needs it to be off.

Install docker (e.g. sudo apt-get install docker-compose)

```bash
git clone git@gitlab.com:cantr/game.git  
cd game/docker  
sudo docker-compose up  
In a separate terminal: sudo ./scripts.sh  
```
If docker-compose works, it will say something like mysql success. In a separate terminal, run ./scripts.sh while docker is still running.  
To run the server, do docker-compose up at game/docker. You may or may not need to use sudo.  
For example, to start the server, I use:  
alias cantrloc="cd ~/cantr/game/docker && sudo docker-compose up"  
When this process is canceled, the server closes, so this must be running in order for the following step to work.  

Go to http://localhost:8083 in a browser to find your local Cantr.  
Login with username: `cantr_test` password: `test`

To apply database updates, etc., do this again with two separate terminals:  

```bash
docker-compose up  
./scripts.sh  
```

You can find PHPMyAdmin here (to see the database): http://localhost:8083/phpmyadmin/
The username for the database and PHPMyAdmin is root and the password is empty (no password needed).

And now the environment is ready to start working on it.



Type this in mysql terminal for getting access of member PlayersDepartment for cantr_test user.

``` insert ignore into access select 100, id from access_types; ```

# Outdated - Don't do the below- Use Docker above

Instructions on the forum: http://forum.cantr.org/viewtopic.php?f=7&t=20391

## Example Installation on Ubuntu Linux

Cantr uses PHP 5.6
Install php, mcrypt, mysql, and apache2

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```

May need to do `sudo apt-get install python-software-properties`

```
sudo apt-get install php5.6 php5.6-mysql php5.6-mcrypt apache2 mysql-server mysql-client`
sudo a2enmod php5.6`
cd cantr
git clone https://gitlab.com/cantr/game.git
```
In the instructions below, change "$username" to your username on your computer.
Change line 12 in /etc/apache2/sites-enabled/000-default.conf

 `DocumentRoot /home/$username/cantr/game/www`

Optional: Change first line of /etc/hosts for an alias in the browser, such as 
`127.0.0.1 cantr.loc`

Add the following to /etc/apache2/apache2.conf:

```
 <Directory /home/$username/cantr/game/www/>
  Options Indexes FollowSymLinks
  AllowOverride None
  Require all granted
 </Directory>
```

 `sudo service apache2 restart`

```
 mysql -u root -p
 CREATE DATABASE cantr_test;
 CREATE USER 'cantr'@'localhost' IDENTIFIED BY 'cantruser123';
 GRANT ALL PRIVILEGES ON cantr_test.* TO 'cantr'@'localhost';
 USE cantr_test;
 SOURCE /home/$username/cantr/testdump.sql
```

Alternative method of importing the database dump:

```bash
mysql -u root -p cantr_test < testdump.sql
cd test.cantr.net
mkdir config
cp lib/config/database.config.json config/
```

Edit test.cantr.net/config/database.config.json:
```json
 {
   "host": "localhost",
   "user": "cantr",
   "password": "cantruser123",
   "database": "cantr_test"
 }
```


Set owner of the folders and files to www-data (the Apache user). You can set your own group as the group so that you can edit files without using sudo.
sudo chown -R $username:www-data test.cantr.net

Fix file permissions (if necessary; Apache servers can be picky about file permissions):

 `cd test.cantr.net/www`

Files: 

 `find . -type f -print0 | xargs -0 chmod 644`

Directories: 

 `find . -type d -print0 | xargs -0 chmod 755`

The test.cantr.net/www/ver folder needs to be writeable by all in order to load stylesheets. If you aren't getting stylesheets, try rebuilding the templates again after fixing file permissions.

`sudo chown test.cantr.net/www/ver`

`cp test.cantr.net/lib/templatemgr.php test.cantr.net/www/`

Go to http://127.0.0.1/templatemgr.php?page=tplman&rebuildall=1 in the browser, or go to 127.0.0.1/templatemgr.php (or localhost or cantr.loc) in the browser and click “Rebuild all”.

Go to 127.0.0.1 (or localhost) in the browser.

Check /var/log/apache2/error.log for errors.