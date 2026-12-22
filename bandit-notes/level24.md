# 24-25

## Description
A daemon is listening on port 30002 and will give you the password for bandit25 if given the password for bandit24 and a secret numeric 4-digit pincode. There is no way to retrieve the pincode except by going through all of the 10000 combinations, called brute-forcing.
You do not need to create new connections each time

## Note
so as we can see the description we got the idea what this level is about. It means there is a daemon is listening on port 30002 and will give us the password for bandit25 if we pass the password of level 24 and a specific four digit pin but the problem is that the pin is secret so we have to try all 10000 combination from **0000-9999**
 ## Steps 
 - so i just used a command `(for i in {0000..9999}; do echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $i"; done) | nc 0.0.0.0 30002`
 - So this command is trying all combination from 0000 to 9999 and after trying so many attempts we got our correct password iCi86ttT4KSNe1armKiwbQNmB3YJP3q4