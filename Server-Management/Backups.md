/etc/cron.daily/backup_database

/etc/cron.daily/backup_files
```
#!/bin/bash

for website in www.cantr.net intro.cantr.net
do
  BACKUP_FILE=`date +%Y%m%d%H%M`_${website}.tar.bz2

  cd /home/backups/http
  nice tar c --use-compress-program=lbzip2 --exclude log --file $BACKUP_FILE /home/http/${website}/
  
  s3cmd put $BACKUP_FILE s3://cantr_backups/<folder>/$BACKUP_FILE

  if [[ $0 ]]
  then
    rm `date +%Y%m%d --date "0 days ago"`*${website}.tar.bz2
  fi

done
```


To access S3:
Log in as root.

Commands:

- `s3cmd ls` - List buckets.
- `s3cmd s3://cantr_backups` - List previous backups.
- `s3cmd put /home/svn-to-git2 s3://cantr_backups/svn/

To zip and send a folder:  
`BACKUP_FILE=<filename>.tar.bz2`  
`nice tar c --use-compress-program=lbzip2 --file $BACKUP_FILE <folder path to backup>`  
`s3cmd put $BACKUP_FILE s3://server_backups_old/<folder name>/$BACKUP_FILE`  
`rm $BACKUP_FILE`  

Example:
`USERNAME=jos && cd /home/archive-users && BACKUP_FILE=$USERNAME.tar.bz2 && sudo nice tar c --use-compress-program=lbzip2 --file $BACKUP_FILE $USERNAME && s3cmd put $BACKUP_FILE s3://server_backups_old/server_users/$BACKUP_FILE && sudo rm $BACKUP_FILE && sudo rm -rf $USERNAME`  

Example:
`cd /home/ && FOLDER=svn-to-git2 && BACKUP_FILE=$FOLDER.tar.bz2 && sudo nice tar c --use-compress-program=lbzip2 --file $BACKUP_FILE $FOLDER && s3cmd put $BACKUP_FILE s3://server_backups_old/svn/$BACKUP_FILE && sudo rm $BACKUP_FILE && sudo rm -rf $FOLDER` 

root@cantr ~ # s3cmd ls cantr_backups  
2010-01-03 12:17  s3://cantr_backups  
2016-05-15 18:36  s3://jelkink.speeches  
2017-10-05 19:25  s3://mailman_archives2  
2017-05-30 14:10  s3://private_backups  
2013-10-25 13:45  s3://server_backups_old  
root@cantr ~ # s3cmd s3://cantr_backups  

