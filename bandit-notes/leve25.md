# Bandit Level 25 → 26 Writeup

## Level Goal

Log in as **bandit26**, understand why a normal shell is not provided, escape the restriction, and obtain the password for **bandit27**.

---

# 1. Initial Clue

The level description states that the shell for **bandit26** is **not `/bin/bash`**.

This tells us:

> Something unusual is configured as the login shell.

So the first step is to inspect the system configuration.

---

# 2. Checking `/etc/passwd`

Run:

```bash
cat /etc/passwd
```

In the output, the entry for **bandit26** shows the login shell:

```
/usr/bin/showtext
```

This confirms:

* bandit26 does **not** receive a normal shell
* Instead, a **custom script** runs at login

---

# 3. Inspecting the Custom Shell Script

View the script:

```bash
cat /usr/bin/showtext
```

Contents:

```bash
#!/bin/sh
export TERM=linux
exec more ~/text.txt
exit 0
```

---

# 4. Understanding the Script

### `#!/bin/sh`

The script runs using the **sh shell**.

### `export TERM=linux`

Sets the terminal type so the pager behaves correctly.

### `exec more ~/text.txt`

This is the **critical line**.

* `exec` **replaces the current shell process**
* Instead of a shell, the user is placed inside **`more`**
* No normal command execution is available

So the login flow becomes:

```
SSH → showtext → more → NO bash shell
```

This is a **restricted environment**.

---

# 5. Security Weakness in the Design

The administrator tried to restrict the user by forcing a pager:

```
User can only read a file
```

But interactive programs like:

* `more`
* `less`
* `vi`

can often be used to **escape into a real shell**.

This is a **real-world privilege escalation mistake**.

---

# 6. Making `more` Stay Interactive

If the terminal is large, the file fits on screen and:

```
more exits immediately ❌
```

To keep control, we must:

> **Resize the terminal to a very small height**

Then after SSH login we see:

```
--More--
```

Now `more` is **interactive**, which allows further actions.

---

# 7. Escaping from `more` to `vi`

Inside `more`, press:

```
v
```

This opens the file in the **`vi` editor**.

---

# 8. Escaping from `vi` to a Shell

Inside `vi`, run:

```
:set shell=/bin/sh
:shell
```

This spawns an **interactive shell as bandit26**.

---

# 9. Retrieving the Next Password

Once the shell is obtained:

```bash
cat /etc/bandit_pass/bandit27
```

This reveals the password for **bandit27**.

---

# 10. Key Learning Outcomes

This level teaches important real‑world security concepts:

### Restricted Shells

Systems may replace bash with limited programs.

### Pager & Editor Escapes

Interactive tools can allow **command execution**.

### Privilege Escalation Mindset

Always ask:

> “Can this allowed program give me a shell?”

This thinking is fundamental in:

* CTF challenges
* Linux penetration testing
* Real security audits

---

# 11. One‑Line Summary

**Bandit 26 demonstrates that using interactive programs as security boundaries is unsafe, because they can often be escaped to gain a real shell.**

---

**Level Completed → Password for bandit27 obtained s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ.**
