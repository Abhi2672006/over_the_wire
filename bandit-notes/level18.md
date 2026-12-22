# so we are on level 18 so in this level there is a problem every time i login so got automatically logged out
So the problem is with `.bashrc` file whenever i try to login to a interactive shell i automatically logged out 

The password is saved in a `readme` file in home directory but we cant login to the next level using this command:
    - ```bash ssh  bandit18@bandit.labs.overthewire.org -p 2220```

# Solution
- I found a solution in which we don't have to get the interactive shell
- I used the command `ssh  bandit18@bandit.labs.overthewire.org -p 2220 "cat ~/readme"`
with this command i will directly get the content of `readme` file 
i got the password `cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8`
