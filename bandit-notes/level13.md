# Here in this level we learned about private and public keys.
# This level doesn't provide us the password for next level instead in this level we learned the we can login to ssh using a private key generated so we dont have to write the password everytime

- In this the key is saved in a file named `sshkey.private` in current directory and we can't use change permisson of this file because we have only read permission and we are not the owner of this file ( only owner can change file permission)
    - I used `ls -lrt to check the file permissions`
    - Then i use the `cat sshkey.private` to copy the file contents 
    - Then is use the local machine where i paste the code in a file then gave this file its permission by using **chmod 600 <filename>** 
    - Then i use command ***ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220*** from my local machine and got the access of bandit level 14
    