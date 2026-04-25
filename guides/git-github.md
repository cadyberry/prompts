# Git & GitHub — 10 Commands You'll Use Every Day

No setup. No theory. Just the commands.

---

### 1. Check what's changed
```bash
git status
```
Shows which files are modified, staged, or untracked.

---

### 2. Stage your changes
```bash
git add .              # stage everything
git add filename.txt   # stage one file
```

---

### 3. Commit
```bash
git commit -m "your message here"
```
Saves a snapshot of everything staged. Write the message like "add login page", not "stuff".

---

### 4. Push to GitHub
```bash
git push
```
Sends your commits to GitHub. First time on a new branch:
```bash
git push -u origin branch-name
```

---

### 5. Pull latest changes
```bash
git pull
```
Grabs changes your teammates pushed. Run this before you start working each day.

---

### 6. Create and switch to a new branch
```bash
git checkout -b my-feature
```
Always work on a branch, not directly on `main`.

---

### 7. Switch between branches
```bash
git checkout main
git checkout my-feature
```

---

### 8. See your commit history
```bash
git log --oneline
```
Clean one-line view of what's been committed.

---

### 9. Undo changes to a file (before committing)
```bash
git checkout -- filename.txt
```
Resets the file back to the last commit. **Cannot be undone.**

---

### 10. Clone a repo from GitHub
```bash
git clone https://github.com/username/repo-name.git
```
Downloads a copy of any repo to your computer.

---

**Stuck?** Run `git status` first. It almost always tells you what to do next.
