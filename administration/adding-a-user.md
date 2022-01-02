## To give IP access
Use these two commands:  
```
alias editip="sudo vim /etc/haproxy/haproxy.cfg"
alias restartip="sudo service haproxy restart"
```
When doing editip, go down to the comment that says "trusted ips" and their IP at the line that says "acl safe_ip". Also add to the comment above it with their name.

## To make htpasswd account
This username and password is used to access specific pages like mysql.cantr.net and progd.cantr.net  
`sudo htpasswd /home/http/.htpasswd $username`

### To add htpasswd account to access groups
`sudo vim /home/http/.htgroups`  
Add username to mysql group (and optionally progd group, though progd.cantr.net isn't used currently)

## Message
Hi , here's information to access mysql.cantr.net:  
Username:   
Password:   
cantr_test is for test.cantr.net  
cantr_cantr is the live database, so be careful.  
Also you can make changes in cantr_test for testing, and with cantr_cantr it's ok to query for statistics or to help with bug reports by players. Also when you write queries, it would be very helpful to put them here: https://gitlab.com/cantr/game/-/wikis/database/example-queries  
Just don't use the database for curiosity about what's going on the game.  

## To make a server user account
```
export username="<username>"
adduser $username
usermod -aG sudo $username
```
Perform above commands as root user. The first command will ask for a password.
The second command gives the user sudo access by entering their password.

## To add public key
```
cd /home/$username
mkdir .ssh
cd .ssh
echo $public_key >> authorized_keys
cd ..
chown -R $username:$username .ssh
chmod 700 .ssh
chmod 644 .ssh/authorized_keys
```