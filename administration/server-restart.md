# Apache and database
When you need to restart the server then you need to do the following:

Restart the database and webserver. Database is the most frequent cause of problems, so it's usually enough.
```bash
systemctl restart mysql
systemctl restart apache2
```

# Clock
Make sure the game clock is progressing. The script should start working automatically when the database is back up.
In case something's wrong you can restart the clock daemon:
```bash
systemctl restart cantr-clock
```
And the same for intro:
```bash
systemctl restart intro-clock
```
# Real time notifications
For main server it's also good to remember about the real-time nodejs server. It's also a daemon:
```bash
systemctl restart node-real-time
```
# Cron
When stopping the game for a while, stop cron as well, for ticks.
