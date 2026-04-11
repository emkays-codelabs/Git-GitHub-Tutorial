
# 🚀 GIT INTERVIEW SHEET (MASTER LEVEL)

---

# 🧠 1️⃣ CORE CONCEPTS (MOST ASKED)

| Question              | Answer                                                                     |
| --------------------- | -------------------------------------------------------------------------- |
| What is Git?          | Distributed version control system that tracks snapshots of code over time |
| What is a commit?     | A snapshot of project state stored as a unique SHA object                  |
| What is HEAD?         | Pointer to the current commit/branch you are working on                    |
| What is a branch?     | A movable pointer to commits (lightweight pointer system)                  |
| What is origin?       | Default alias for remote GitHub repository                                 |
| What is staging area? | Intermediate area before commit                                            |

---

# 🔥 2️⃣ GIT INTERNALS (FAANG FAVORITE)

| Concept | Explanation                               |
| ------- | ----------------------------------------- |
| Blob    | Stores file content                       |
| Tree    | Folder structure                          |
| Commit  | Snapshot pointing to tree + parent commit |
| DAG     | Git history is a Directed Acyclic Graph   |
| SHA     | Unique hash identifying every object      |

### 🔥 Interview Insight

👉 Git does NOT store diffs
It stores FULL snapshots (via blobs + trees)

---

# 🌿 3️⃣ BRANCHING (IMPORTANT)

| Question                | Answer                                  |
| ----------------------- | --------------------------------------- |
| Is branch a copy?       | ❌ No, it's just a pointer               |
| Is branching expensive? | ❌ No, it's lightweight pointer movement |
| Why branches?           | Isolation of features                   |

---

# 🔀 4️⃣ MERGE vs REBASE (VERY IMPORTANT)

| Feature      | Merge              | Rebase          |
| ------------ | ------------------ | --------------- |
| History      | Preserved          | Rewritten       |
| Commit graph | Tree-like          | Linear          |
| Safety       | Safe               | Risky if shared |
| Commit style | Merge commit added | No merge commit |

---

### 🧠 Visual

Merge:

```
A---B---C (main)
     \---D (feature)
```

Rebase:

```
A---B---C---D (linear history)
```

---

# ⚠️ 5️⃣ RESET vs REVERT (CRITICAL INTERVIEW QUESTION)

| Command | What it does                                          |
| ------- | ----------------------------------------------------- |
| reset   | Moves HEAD backwards (can rewrite history)            |
| revert  | Creates a new commit undoing changes (safe for teams) |

---

### 🔥 Key Answer:

👉 `reset` = destructive (local history rewrite)
👉 `revert` = safe (used in production teams)

---

# 🧯 6️⃣ REAL WORLD PRODUCTION QUESTIONS

| Question                            | Answer                                |
| ----------------------------------- | ------------------------------------- |
| Can you use reset on shared branch? | ❌ No (can break team history)         |
| What is safe undo in production?    | `git revert`                          |
| Why avoid force push?               | It overwrites remote history          |
| When is force push allowed?         | Fixing personal feature branches only |

---

# 🔥 7️⃣ CONFLICT HANDLING (VERY COMMON)

### What causes conflicts?

* same file modified in 2 branches
* same line edited differently

---

### Resolution steps:

```bash
git merge feature
# conflict appears

# fix file manually
git add .
git commit
```

---

### Interview Answer:

👉 Git does NOT decide conflict resolution
👉 Developer must manually resolve

---

# 📦 8️⃣ STASH (INTERVIEW FAVORITE)

| Question       | Answer                                 |
| -------------- | -------------------------------------- |
| What is stash? | Temporary storage for uncommitted work |
| Why use it?    | Switch branches without committing     |
| Is stash safe? | Yes, but not permanent                 |

---

### Commands:

```bash
git stash
git stash list
git stash pop
```

---

# 🌍 9️⃣ REMOTE (GITHUB)

| Command  | Meaning                |
| -------- | ---------------------- |
| origin   | default remote alias   |
| upstream | original repo in forks |
| fetch    | download changes only  |
| pull     | fetch + merge          |

---

### Interview trap:

👉 fetch ≠ pull

---

# 🚀 1️⃣0️⃣ PUSH BEHAVIOR

| Command          | Meaning                  |
| ---------------- | ------------------------ |
| git push         | upload commits           |
| git push -u      | set upstream tracking    |
| git push --force | overwrite remote history |

---

# 🧠 1️⃣1️⃣ DETACHED HEAD (VERY IMPORTANT)

### What is it?

When HEAD is pointing to a commit, not a branch.

---

### Example:

```bash
git checkout <commit-id>
```

---

### Risk:

* commits can be lost if no branch created

---

# 🔥 1️⃣2️⃣ COMMON DEBUG QUESTIONS

| Problem         | Fix                         |
| --------------- | --------------------------- |
| wrong commit    | `git reset` or `git revert` |
| lost commit     | `git reflog`                |
| wrong branch    | `git checkout branch`       |
| remote mismatch | `git fetch origin`          |

---

# 🧯 1️⃣3️⃣ REFLLOG (SAVIOR COMMAND)

```bash
git reflog
```

### What it does:

👉 Shows ALL actions in Git history
👉 Used to recover lost commits

---

# ⚡ 1️⃣4️⃣ TEAM WORKFLOW (FAANG STYLE)

```bash
git checkout -b feature/login
git add .
git commit -m "feature done"
git push origin feature/login
```

Then:

* PR created
* Code review
* Merge into main

---

# 🔥 1️⃣5️⃣ WHAT FAANG INTERVIEWERS TEST

### They DON’T test:

* memorization of commands

### They DO test:

* conflict resolution logic
* reset vs revert understanding
* branching design
* safe vs unsafe operations
* ability to recover mistakes

---

# 🧠 1️⃣6️⃣ TRICK QUESTIONS (VERY COMMON)

### ❓ What happens if 2 devs push same branch?

👉 Git rejects → requires pull/rebase

---

### ❓ Can Git lose commits?

👉 No (unless garbage collected + no reflog reference)

---

### ❓ Is git push destructive?

👉 Only with --force

---

### ❓ Merge vs Rebase in PR?

👉 Rebase preferred for clean history

---

# 🧩 1️⃣7️⃣ ONE-LINE FAANG ANSWERS

| Question        | Answer                         |
| --------------- | ------------------------------ |
| What is Git?    | Distributed snapshot-based VCS |
| What is branch? | Pointer to commit              |
| What is merge?  | Combine histories              |
| What is rebase? | Rewrite commit base            |
| What is reset?  | Move HEAD backward             |
| What is revert? | Safe undo commit               |

---

# 🚀 FINAL SUMMARY

If you master this sheet, you can answer:

✔ FAANG interviews
✔ System design Git questions
✔ Real production Git issues
✔ Team workflow problems
✔ Conflict debugging

---

