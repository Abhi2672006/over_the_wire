# This level is quite interesting. In this level there are two files in current directory named passwords.new passwords.old

There is this only one line difference between the old and new file which is the clue for the password ther is only one line difference between the both files.
So i used the command:
- ```bash cat passwords.new passwords.old | sort | uniq -u```
    - Here in this command i passed the content of both files to `sort` through **pipe**
    - **Sort** It sorted the data in alphabetic order because the uniq command works on sorted data
    - `uniq -u` we used this command to show only uniq lines form both files we got two lines or we can say passwords.
    - We try both passwords and got the real one.
    - Password is **x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO**
