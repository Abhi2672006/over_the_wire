# Bandit Level 29 Writeup

## Description
This level teaches how sensitive data can remain inside **Git branches or commit history**.
Same as the previous level just instead of moving from one commit to other we move from one brach to other.
---

## Tools Used
- git
- cat
- ls

---

## Steps to Solve

### 1. Check repository files
```bash
ls -la
cat README.md
```

### 2. Look for hidden branches
```bash
git branch -a
```
there are multiple branches so we tried and move the head to **dev** branch.

### 3. check git log
```bash
git log --oneline
```

### 4. go to the required commit
```bash
git checkout <commit_id>
```
Go to **dev** branch

### 5. Read the password
There we got a another readme file so woo see its content.
```bash
cat README.md
```

---

## Flag
```
<qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL>
```

---

## What I Learned
- Git history can leak secrets  
- Always remove credentials from commits  
- Important real-world security mistake