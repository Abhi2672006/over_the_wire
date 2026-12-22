Markdown

# Bandit Level 19 → Level 20 Walkthrough

**Objective:** Retrieve the password for the next level using a SetUID binary located in the home directory.

---

## 1. Problem Analysis
The level description mentions a **setuid binary**. In Linux, a SetUID (Set User ID) bit on an executable allows a user to run that program with the permissions of the file's owner.

### Inspecting the File
First, list the files in the home directory to find the binary and check its permissions:

```bash
ls -l

    File: bandit20-do (Note: in the standard Bandit challenge, the file is named bandit20-do).

    Permissions: You will see something like -rwsr-x---. The s indicates the SetUID bit is active, and the owner is bandit20.

2. Exploitation Steps
Step 1: Test the Binary

Run the binary without arguments to see the usage instructions.
Bash

./bandit20-do

Output: Run a command as another user. Example: ./bandit20-do id
Step 2: Verify Privilege Escalation

Confirm that the binary actually executes commands as the bandit20 user by using whoami.
Bash

./bandit20-do whoami

Expected Output: bandit20
Step 3: Read the Password

Since we can run any command as bandit20, we can now read the restricted password file for the next level.
Bash

./bandit20-do cat /etc/bandit_pass/bandit20

3. Key Concept: SetUID

Normally, a program runs with the permissions of the user who starts it. However, if the SetUID bit is set:

    The program runs with the Owner's privileges.

    This is often used for tasks that require elevated permissions (like passwd changing a password in /etc/shadow).

    In this challenge, it allows bandit19 to act as bandit20 specifically through this binary.

```

So i got he password `0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO`
