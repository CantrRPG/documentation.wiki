/etc/cron.daily/backup_database

/etc/cron.daily/backup_files
```
#!/bin/bash

for website in www.cantr.net intro.cantr.net
do
  BACKUP_FILE=`date +%Y%m%d%H%M`_${website}.tar.bz2

  cd /home/backups/http
  nice tar c --use-compress-program=lbzip2 --exclude log --file $BACKUP_FILE /home/http/${website}/
  
  s3cmd put $BACKUP_FILE s3://cantr_backups/$BACKUP_FILE

  if [[ $0 ]]
  then
    rm `date +%Y%m%d --date "0 days ago"`*${website}.tar.bz2
  fi

done
```