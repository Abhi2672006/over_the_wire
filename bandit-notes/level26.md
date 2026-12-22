# Bandit Level 26 → 27 Writeup

## Level Goal

Escape the restricted environment of **bandit26**, exploit the available privilege escalation mechanism, and retrieve the password for **bandit27**.

---

# 1. Understanding the Restricted Shell

After logging in as **bandit26**, a normal Bash shell is **not provided**.
Instead, the system executes a custom script:

```bash
#!/bin/sh
export TERM=linux
exec more ~/text.txt
exit 0
```

### Key Observation

* The `exec more` command **replaces the shell** with the pager `more`.
* This creates a **restricted environment** where normal commands cannot be executed.

---

# 2. Keeping `more` Interactive

If the terminal window is large, the file fits on screen and `more` exits immediately.

To prevent this:

> Resize the terminal to a **very small height** before or during login.

This keeps `more` paused with:

```
--More--
```

Now interaction is possible.

---

# 3. Escaping from `more` to `vi`

Inside `more`, press:

```
v
```

This opens the file in the **`vi` editor**, which allows further command execution.

---

# 4. Spawning a Shell from `vi`

Inside `vi`, execute:

```
:set shell=/bin/sh
:shell
```

This provides an **interactive shell as bandit26**, successfully escaping the restriction.

---

# 5. Investigating Privilege Escalation Opportunities

While inside the **bandit26 shell**, a special binary is found:

```
bandit27-do
```

Running `file bandit27-do` shows:

> setuid ELF executable

### Meaning of SUID

* The program runs with the **owner’s privileges**.
* Owner = **bandit27**
* Therefore, executing it allows **temporary bandit27 access**.

This is a classic **Linux privilege escalation vector**.

---

# 6. Using the SUID Binary Correctly

Incorrect attempts:

* Executing via `/bin/sh` ❌
* Running with `bash` ❌

Correct usage pattern:

```
./bandit27-do <command>
```

To retrieve the next password:

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

Output:

```
upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB
```

Level successfully completed.

---

# 7. Key Learning Concepts

## Restricted Shell Escape

Interactive programs like pagers and editors can often be abused to obtain a shell.

## SUID Privilege Escalation

If a binary has the **SUID bit** and allows command execution, it can be used to:

* Run commands as another user
* Access restricted files
* Escalate privileges

This technique is common in:

* Capture The Flag (CTF) challenges
* Linux penetration testing
* Real-world misconfigured systems

---

# 8. One-Line Summary

**Bandit Level 26 demonstrates escaping a restricted pager environment and leveraging a SUID helper binary to escalate privileges and obtain the next level’s password.**

---

**Password for bandit27 obtained successfully upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB.**
