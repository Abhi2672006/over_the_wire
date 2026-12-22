# Now the things are getting intresting and more harder than the previous ones 
we are on level 15 password for the next file can be retrieved by sending password of current file to localhost on port number between 31000 to 32000 there is only one port which give correct answer 
- We have to find all listening ports between 31000 - 32000 
- Then we have to find all ports which speaks SSL/TLS 

# We use the following command
```bash 
ss -tulp | grep LISTEN | awk '{print $5}' | awk -F: '{ if ($2 >= 31000 && $2<=32000 )print $2;} '| while read port; do echo "testing port:$port"; openssl s_client -connect 127.0.0.1:$port </dev/null; done
```
# Command explanation
- `ss -tulp` This stands for **Socket Statistics**.It is a modern replacement for netstat and is used to inspect network connections, sockets, and listening.
- `grep LISTEN` this command is used to find ports which are listening from the output of **ss -tulp** .
- `awk -F: '{ if ($2 >=31000 && $2<=32000 ) print $2;}'` **awk** is a text-processing and pattern-scanning language in Unix/Linux.
    - `-F` is used for field delimiter and here delimiter is **:** 
    - `if ($2 >= 31000 && $2<=32000 )print $2;` this command is used to print all ports between range 31000-32000 
-  `while read port; do echo "testing port:$port"; openssl s_client -connect 127.0.0.1:$port </dev/null; done` This is the main command which is used so find the correct port which speak **SSL/TLS** 

### OpenSSL Connection Testing

The following command is a standard way to verify if a local service is correctly configured for SSL/TLS encryption.
Bash

openssl s_client -connect 127.0.0.1:$port </dev/null

Command Overview

This command attempts a standard SSL/TLS handshake with the service running on the specified port.
Potential Outcomes

    If SSL/TLS is supported:

        The connection succeeds.

        The terminal displays the certificate chain, encryption details, and the cipher suite used.

    If SSL/TLS is NOT supported:

        The connection fails.

        An error is returned, such as: error:1408F10B:SSL routines:ssl3_get_record:wrong version number.

After all that we got the passwrod from port number ***31790*** using the following command:
- ```bash echo kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx | ncat --ssl 127.0.0.1 31518```
In this we dont get the password but we get a private key which we stored in **bandit14.private** file :
- ```bash ssh -i bandit14.key bandit17@bandit.labs.overthewire.org -p 2220 ```

we now on the 17 level