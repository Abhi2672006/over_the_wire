# Bandit Level 28 Writeup

## Description
This level teaches how sensitive data can remain inside **Git branches or commit history**.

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
git branch
```

### 3. check git log
```bash
git log --oneline
```

### 4. go to the required commit
```bash
git checkout <commit_id>
```

### 5. Read the password
```bash
cat README.md
```

---

## Flag
```
<4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7>
```

---

## What I Learned
- Git history can leak secrets  
- Always remove credentials from commits  
- Important real-world security mistake