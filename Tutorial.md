
---

# 🚀 COMPLETE GIT + GITHUB (BEGINNER → REAL WORLD)

---

# 🧠 PART 1 — GLOBAL vs LOCAL CONFIG (CLEAR + PRACTICAL)

---

## 🔹 What is Git Config?

Every time you commit, Git records:

```text
Author: Your Name <your@email.com>
```

👉 This comes from **Git config**

---

## 🌍 GLOBAL CONFIG (Default for ALL projects)

### ✅ Command

```cmd
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global color.ui auto
```

### 🧠 Explanation

* `git config` → set configuration
* `--global` → applies to all repos
* `user.name` → your name in commits
* `user.email` → your email in commits
* `color.ui auto` → enables colored output

---

### 📌 When to Use

* Personal projects
* Learning Git
* Single GitHub account

---

## 📁 LOCAL CONFIG (Per Project Override)

### ✅ Command

```cmd
git config user.name "Work Name"
git config user.email "work@company.com"
```

### 🧠 Explanation

* No `--global` → applies only to this repo
* Overrides global config
* Used for different identity

---

## ⚠️ Priority Rule

```text
LOCAL > GLOBAL
```

👉 Git uses **local first**, then global

---

## 🔍 Check Config

```cmd
git config --list
```

👉 Shows all configs

```cmd
git config --global --list
```

👉 Only global

```cmd
git config --local --list
```

👉 Only current repo

---

## 🧠 Simple Rule

```text
GLOBAL = default identity
LOCAL = override identity
```

---

# 🚀 PART 2 — COMPLETE STEP-BY-STEP (WITH EXPLANATION)

---

# 🔰 STEP 0 — CHECK GIT

```cmd
git --version
```

👉 Shows installed Git version

---

# 🧑‍💻 STEP 1 — SET GLOBAL CONFIG

```cmd
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

👉 Sets your identity for all projects

---

# 📥 STEP 2 — CLONE REPO

```cmd
git clone https://github.com/emkays-codelabs/Git-GitHub-Tutorial.git
cd Git-GitHub-Tutorial
```

### 🧠 Explanation

* `git clone` → download repo + history
* `cd` → enter project folder

---

# 🔧 STEP 3 — SET LOCAL CONFIG (TEAM USE)

```cmd
git config user.name "Work Name"
git config user.email "work@company.com"
```

👉 Ensures correct identity for this repo

---

# 🔍 STEP 4 — CHECK STATUS

```cmd
git status
```

👉 Shows:

* Changed files
* Staged files
* Current branch

---

```cmd
git branch
```

👉 Lists branches (`*` = current)

---

# 🌿 STEP 5 — FIX MAIN BRANCH

```cmd
git branch -m main
```

👉 Renames current branch to `main`

```cmd
git push -u origin main
```

👉 Pushes branch and sets upstream tracking

---

# 📁 STEP 6 — CREATE FILE + COMMIT

```cmd
echo print('Hello World') > app.py
```

👉 Creates file

```cmd
git add app.py
```

👉 Moves file to **staging area**

```cmd
git commit -m "Initial commit"
```

👉 Saves snapshot of staged changes

---

# 🚫 STEP 7 — ADD .gitignore

```cmd
echo __pycache__/ > .gitignore
echo *.pyc >> .gitignore
```

👉 Ignore unwanted files

```cmd
git add .gitignore
git commit -m "Add gitignore"
```

---

# 🌱 STEP 8 — CREATE FEATURE BRANCH

```cmd
git checkout -b feature/login
```

### 🧠 Explanation

* `checkout -b` → create + switch branch
* Branch = isolated work

👉 Teams NEVER work on `main`

---

# ✏️ STEP 9 — ADD FEATURE

```cmd
echo def login(): pass > login.py
git add login.py
git commit -m "Add login feature"
```

👉 Standard workflow:

1. Modify file
2. Stage
3. Commit

---

# 🔍 STEP 10 — CHECK CHANGES

```cmd
git diff
```

👉 Shows changes NOT staged

```cmd
git diff --staged
```

👉 Shows staged changes

---

# ❌ STEP 11 — MAKE MISTAKE

```cmd
echo API_KEY=123456 > secrets.txt
git add secrets.txt
git commit -m "Added secrets"
```

👉 Simulates committing sensitive data

---

# 🛠 STEP 12 — FIX MISTAKE

```cmd
git rm --cached secrets.txt
```

👉 Removes file from Git but keeps locally

```cmd
echo secrets.txt >> .gitignore
git add .gitignore
git commit -m "Remove secrets"
```

---

# ☁️ STEP 13 — PUSH FEATURE

```cmd
git push -u origin feature/login
```

👉 Uploads branch to GitHub

👉 Then create PR

---

# 🔄 STEP 14 — UPDATE MAIN

```cmd
git checkout main
git pull --rebase origin main
```

### 🧠 Explanation

* `pull` → fetch + apply changes
* `--rebase` → keeps history clean

---

# 🔁 STEP 15 — REBASE FEATURE

```cmd
git checkout feature/login
git rebase main
```

👉 Moves your work on top of latest main

---

### ⚠️ Conflict Fix

```cmd
git add .
git rebase --continue
```

👉 Continue after fixing conflicts

---

# 🔀 STEP 16 — MERGE

```cmd
git checkout main
git merge feature/login
```

👉 Combines feature into main

---

# ❌ ABORT MERGE

```cmd
git merge --abort
```

👉 Cancels merge

---

# 📊 STEP 17 — VIEW HISTORY

```cmd
git log --oneline --graph --all --decorate
```

👉 Shows commit tree

---

# 🔍 STEP 18 — ADVANCED INSPECTION

```cmd
git log main..feature/login
```

👉 Shows commits in feature not in main

```cmd
git diff main...feature/login
```

👉 Shows differences between branches

```cmd
git show HEAD
```

👉 Shows latest commit details

---

# 🔁 STEP 19 — FETCH vs PULL

```cmd
git fetch origin
```

👉 Downloads changes only

```cmd
git pull origin main
```

👉 Downloads + merges

---

# 📦 STEP 20 — FILE OPERATIONS

```cmd
rename login.py login_new.py
```

👉 Rename file (Windows command)

```cmd
git add .
git commit -m "Rename file"
```

---

```cmd
del temp.txt
git rm temp.txt
git commit -m "Delete file"
```

---

# 🧠 STEP 21 — STASH

```cmd
git stash
```

👉 Temporarily save changes

```cmd
git stash list
```

👉 View stash

```cmd
git stash pop
```

👉 Restore changes

---

# 🔄 STEP 22 — RESET

```cmd
git reset --soft HEAD~1
```

👉 Undo commit, keep changes staged

```cmd
git reset HEAD~1
```

👉 Undo commit, unstage changes

```cmd
git reset --hard HEAD~1
```

👉 Delete commit + changes

---

# 💣 STEP 23 — FORCE PUSH

```cmd
git push origin main --force
```

👉 Overwrites remote history (dangerous)

---

# 🔗 STEP 24 — REMOTES

```cmd
git remote add upstream https://github.com/another/repo.git
```

👉 Adds another remote

```cmd
git remote -v
```

👉 Lists remotes

```cmd
git remote remove upstream
```

👉 Removes remote

---

# ⚠️ STEP 25 — UNRELATED HISTORY

```cmd
git pull origin main --allow-unrelated-histories
```

👉 Merges unrelated repos

---

# 📂 STEP 26 — VIEW FILES

```cmd
git show --name-only
```

👉 Files in last commit

```cmd
git ls-tree -r HEAD --name-only
```

👉 All repo files

---

# 🌿 STEP 27 — VIEW BRANCHES

```cmd
git branch -r
```

👉 Remote branches

```cmd
git branch -a
```

👉 All branches

---

# 🧠 STEP 28 — REAL TEAM WORKFLOW

```cmd
git checkout -b feature/task
git add .
git commit -m "task done"
git pull --rebase origin main
git push origin feature/task
```

👉 Then:

* Create PR
* Review
* Merge

---

# 🧠 FINAL MEMORY TABLE

| Command      | Meaning                |
| ------------ | ---------------------- |
| `git add`    | Stage changes          |
| `git commit` | Save snapshot          |
| `git push`   | Upload to GitHub       |
| `git pull`   | Download + merge       |
| `git fetch`  | Download only          |
| `git merge`  | Combine branches       |
| `git rebase` | Reapply commits        |
| `git reset`  | Undo commits           |
| `git stash`  | Save temporary changes |
| `git diff`   | View changes           |

---

# 🚀 FINAL RESULT

You now understand:

✔ Global vs Local config
✔ Full Git workflow
✔ Real team workflow
✔ Mistake handling
✔ Debugging

---

If you want next level:

👉 Multi-account Git + SSH (your earlier issue)
👉 Enterprise Git workflow
👉 Automation script

Just say:
**"next level git"**
