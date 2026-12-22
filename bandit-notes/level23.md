# 23->24

## Description
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

## Notes
This is a very interesting level and in this level i learned about how to find directories in which we have write permissions and many more other things like file and folder permissons permissions etc

### Steps

- here we are user **bandit23** cron jobs are stored in **/etc/cron.d** so i used `cd /etc/cron.d` to change my director to **/etc/cron.d**.
- Then there is a file **cronjob_bandit24** and which is our required file so i have to see its content **cat cronjob_bandit24**
- Where i found a cronjob which is running a file named **/usr/bin/cronjob_bandit24** as user **bandit24** so we can use this file to achieve our goal.
- I used `cat /usr/bin/cronjob_bandit24.sh` then i found that this code is executing files in the **/var/spool/bandit24/foo** which are owned by user **bandit23** and after that it is deleting all the files in the directory.
- so first i search for a directory where we ahve write permissons and where we can store our result for this i used command `find / -type d -perm -002 2>/dev/null` and by this i found a directory /tmp which we are going to use.
- first i changed my directory to **/var/spool/bandit24/foo** then i run a command
    - `echo "cat /etc/bandit_pass/bandit24 > /tmp/hello.txt" > script.sh` and after i used a command 
        - `chmod +x script.sh` to make it executable.
- Then i waited for one minutes then i read the content of hello.txt using `cat /tmp/hello.txt`

- And see we got our passoword gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8

    
