# level 22 -> 23

## Description
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

## Steps
-   here in this level we did the same as in level we go to `/etc/cron.d` directory.
-   See for the file and we got **cronjob_bandit23** we read it we got the path to our real required file.
-   Path is `/usr/bin/cronjob_bandit23.sh` we check for our permisson using `ls -l ` command and we can see that we have read and executable permissions.
-   we read that file and execute it and we noticed that there is an error in this file.
    - ```bash 
        #!/bin/bash

        myname=$(whoami)
        mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

        echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"
        ```
-   Here error is that we are currently user **bandit22** and here `whoami` always give **bandit22** and we got the path of the stored password of level bandit22 but we want the path of level 23 so we use some trick here.

-   `echo I am user $myname | md5sum | cut -d ' ' -f 1` i run this line locally but inplace of *$myname* i used this command `(echo I am user "bandit23" | md5sum | cut -d ' ' -f 1)`
-   so i got the md5 hash i used that hash in `cat /tmp/8ca319486bfbbc3663ea0fbe81326349`
and we got our password *0Zf11ioIjMVN551jX3CmStKLYqjk54Ga*

password for level 24 UoMYTrfrBFHyQXmg6gzctqAwOmw1IohZ

