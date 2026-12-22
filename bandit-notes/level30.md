# Bandit Level 29 — Personal Write-up

## 🎯 Goal
The objective of this level was to find the password for the next Bandit level from a Git repository where nothing useful was visible in normal files, commits, or branches.

**This level mainly teaches:**
> Think like a Git forensic investigator, not just a normal Git user.

---

## 🧭 Step 1 — Clone the repository

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo.git
cd repo

Then I checked the files:
Bash

ls
cat README.md

Observation

    Only one file: README.md

    It contained a fake message.

    No password in the working directory.

So the secret was not stored in visible files.
🔎 Step 2 — Check commits and branches

I tried:
Bash

git log --oneline
git branch -a

Observation

    Only one commit existed.

    Only master branch was present.

    No hidden history or extra branches.

Conclusion

These commands were not useful because:

    They only show visible history, but the secret was hidden deeper in Git internals.

🔎 Step 3 — Trying other ideas (not useful but important learning)

I explored .git manually:
Bash

cd .git
ls -R -lrt

I also thought about:
Bash

git diff
git checkout

Why these were not useful

    git diff

        Shows differences between commits or files.

        I didn’t need comparison — I needed to directly see hidden data.

    git checkout

        Changes the current working branch/commit.

        But I only wanted to read hidden information, not move HEAD.

These wrong attempts helped me realize:

    I should display a specific hidden object, not compare or switch.

🧠 Step 4 — Key realization: look inside Git internals

Inside .git, I found an important file:
Bash

packed-refs

So I checked it:
Bash

cat packed-refs

Discovery

This file contained:

    A normal branch reference

    A hidden tag named secret pointing to a commit hash

This meant:

    The password was stored in a tagged commit, not in normal history.

🔍 Step 5 — Display the hidden tag

To view a specific Git object, I used:
Bash

git show secret

This revealed the password for the next level.
🧠 What I Learned From This Level
1. Git secrets are often hidden in:

    Old commits

    Deleted files

    Tags

    Packed references

2. Important mindset shift

At first I searched:

    files

    commits

    branches

But the real solution required:

    Looking inside Git’s internal reference storage.

3. Real-world ethical hacking connection

Attackers and bug bounty hunters use the same technique to:

    Find API keys leaked in GitHub history

    Recover deleted credentials

    Analyze source-code exposure

```
we got the password **fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy**

