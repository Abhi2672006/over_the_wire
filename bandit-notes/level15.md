## Bandit Level 15 – Sending Data Using SSL/TLS

In **Bandit Level 15**, the task is similar to the previous level where we had to send the current level’s password to **localhost** on a specific port.  
The difference in this level is that the service running on **port 30001** expects the data to be sent using **SSL/TLS encryption**, not plain text.

---

###  SSL (Secure Sockets Layer)

**SSL** is a cryptographic protocol used to:
- Encrypt data
- Protect data in transit
- Prevent eavesdropping and tampering

 SSL is now **deprecated** and has been replaced by TLS, but the term *SSL* is still commonly used.

---

###  TLS (Transport Layer Security)

**TLS** is the modern and secure successor to SSL. It provides:
- **Encryption** – keeps data confidential
- **Authentication** – verifies the identity of the server
- **Integrity** – ensures data is not modified in transit

---

###  Sending the Password Using TLS

Since the service requires encrypted communication, we use **ncat** with the `--ssl` option to establish a TLS connection.

```bash
echo 8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo | ncat --ssl 127.0.0.1 30001
```
passowrd is kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx