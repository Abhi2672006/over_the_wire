# 31->32
This leve is about how gitignore works it is a utility which tells git what to ignore or what files dont add.

## Desription
In this level we have to work with **.gitignore file** which we can set to ignore files which we dont want to add.

## Tools used
-   git
-   cat
-   ls

## Steps
1.  Here we have given only a Readme.md file when we tried to see its content we got a text:
    -   ```bash

            This time your task is to push a file to the remote repository.

            Details:
                File name: key.txt
                Content: 'May I come in?'
                Branch: master
        ```
2.  So we did the same as said;
    - `echo "May I come in?" > key.txt`
    - Then i add it to the staging area using `git add key.txt`
    - But there is a problem it is not adding to staging area.
3.  After looking for some other techniques i remembered the file named **.gitignore** which is hidden in the directory
    - `cat .gitignore` using this command i come to know that all files having extensions **.txt** are getting ignored 
    - so i used a command to by pass this `git add -f key.txt` this command adds the key.txt file to staging area forcefully
4. Then i used `git commit` command then `git push -u origin master` and we goot our password 3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K