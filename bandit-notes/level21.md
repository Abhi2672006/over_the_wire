# Level 21 -> Level 22
## Description
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

## Write up
In this level we learn about `cron` and `cronjobs`
* **cron**: It is nothing just a time based job scheduler.

## Steps
1. In this level we have given that a job is running in particular interval of time using cron which can be found under **/etc/cron.d** directory 
2. So we did `cd /etc/cron.d` and here we can see the **cronjob_banit22** named configuration file 
3.  When we did **cat cronjob_bandit22** we can see a file owned by user **bandit22** is running ever minute and file is `/usr/bin/cronjob_bandit22.sh` and after using command `ls -l /usr/bin/cronjob_bandit22.sh` we can see that the group **bandit21** has read and executable permissions.
4. So we use cat command to read it `cat /usr/bin/cronjob_bandit22.sh` 
5. When we done this we get this :
    ```bash
    #!/bin/bash
    chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
    cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
    ```
6. As we can see that whenever this file runs this file is sending the output of file `/etc/bandit_pass/bandit22` to `/tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv` and also changing permissions of this file.

7. So we did ` cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv` and we got our password :`tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q`