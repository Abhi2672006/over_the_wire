# so i am on level 6 in this level the password is stored on somewhere onthe server with the given properties;
 - owned by user bandit7
 - owned by group bandit6
 - 33 bytes in size

# so i followed the following steps to find the required answer 
1. first i tried the **ls ** command to find or **ls -la** to find hidden files and directories but there are none.
2. then i searched for this.
3. then i tried a command **find / -user bandit7 -group bandit6 -size 33c** it is similar with the command used in previous level
4. there i got bunch of files which are giving permission denied so i tried this command with sudo but in vain
5. so i again use the previous command then i see there is a path which doesn't give the permission denied
6. path is **/var/lib/dpkg/info/bandit7.password** so i use **cd /var/lib/dpkg/info** to go into that folder
7. then tried cat bandit7.password
8. i got the password morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
