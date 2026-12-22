# so i am at level 5 bandit in thsi problem the password fo the next level is stored in a file somewhere under the inhere directory and has following properties:

#human-readable
#1033 bytes i size
#not executable
# but this is a hard problem for myself because i dont know much about the commands so i took the following steps

**Date: nov 6**

1. so first i tried **`file inhere./*`** from previous level but i did not find anything.
2. after trying so many commands i tried **find . -type f -size 1033c**
  1. In this command find is used to find for the given parameters
  2. **.** is used to find in the current directory
  3. **-type** is used to describe type of the document which is in our case **file =f**
  4. **-size** is used to describe the size which is **1033 bytes**
  5. **c** is used for bytes
  6. after executing this command we got the path of the file which have these parameters.
  7. i go to that directory and use **ls** to see all files but the file is not there.
  8. so i tried **ls -la** so that i can show hidden files also 
  9. we got our file we use **cat .file2**
  10. we got our password by using **ls -la** we can also see that which file doesn't have executable permissions 
  11. HWasnPhtq9AVKe0dmk45nxy20cvUa6EG
