# Bandit Level 27 → Write-up

## Goal
Retrieve the **password for bandit28** by cloning a Git repository hosted on the Bandit server.

---

## Step 1 – First Attempt (Wrong Port)

I initially tried cloning the repository using:

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo.git

Step 2 – Correct Clone Command (Using Port 2220)

I corrected the command by specifying the proper port:

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo.git
Command Breakdown

git clone → Downloads a remote Git repository to the local system.

ssh:// → Uses the SSH protocol for secure communication.

bandit27-git@bandit.labs.overthewire.org

User: bandit27-git

Host: bandit.labs.overthewire.org

:2220 → Specifies the custom SSH port required by Bandit.

/home/bandit27-git/repo.git → Location of the Git repository on the server.
Step 3 – Exploring the Repository

After cloning successfully:

cd repo
```

We got a file there named README 
We use `cat README` and we got our password **Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN**
