# Bandit Level 20 → 21

## Goal
A SUID binary `suconnect` connects to localhost on a given port.
It reads one line and compares it to bandit20 password.
If correct, it returns the bandit21 password.

---

## Step 1: Read current password

```bash
cat /etc/bandit_pass/bandit20
```
`save that password`

## Step 2: Start a listener (server)

```bash
nc -lvp 3001
```
## Step 3

```bash
./suconnect 3001
```

Now send the password of current level from 2nd terminal and we got our password `EeoULMCra2q0dSkYj561DX7s1CpBuOBt`

