---
tags:
  - git
  - branching
  - merging
  - merge-conflict
  - detached-head
  - week-1
aliases:
  - Git Branching and Merge Conflicts
  - Module 03 Branching and Merging
created: 2026-12-23
---

# Module 03: Branching, Merging, Merge Conflicts & Time Travel

## 1. What Is Branching & Why Do We Need It?

**THEORY:**
A **branch** is a lightweight movable pointer to a specific commit. Instead of experimenting directly on `main` (your stable/production code), you create an isolated branch (e.g., `dev` or `feat/login`), build and test your changes there, and merge them back into `main` only once everything works.

```bash
git branch                  # Lists all local branches (* marks your CURRENT active branch)
git branch dev              # Creates a new branch named 'dev' at the current commit (does NOT switch to it)
git checkout dev            # Switches to the 'dev' branch (* moves to 'dev')
git checkout -b feat/auth   # Shortcut: creates 'feat/auth' AND switches to it in one command
git checkout main           # Switches back to 'main'
git branch -d dev           # Deletes 'dev' cleanly after it has been merged
```

> [!note] What Does `*` Mean in `git branch`?
> The asterisk (`*`) marks the **branch you are currently checked out on** (where `HEAD` is pointing right now)—**not** necessarily `main`.
> ```text
>   dev
> * main     <-- You are currently on 'main'
> ```

> [!warning] Crucial Rule: Only Committed Changes Are Isolated!
> All branches share the **same folder** on your hard drive.
> * **Committed** changes are saved per branch—switching branches automatically swaps your files to match that branch's last commit.
> * **Uncommitted** edits and **untracked** files are NOT attached to any branch yet—they stay in your working folder and follow you when you run `git checkout`.

---

## 2. Merging Branches (`git merge`)

**THEORY:**
`git merge <source_branch>` pulls commits **from `<source_branch>` into whichever branch you are currently standing on**. Always check `git branch` first so you don't merge backwards.

```bash
# Goal: Bring finished work from 'dev' INTO 'main'
git checkout main                           # 1. Switch to the RECEIVING branch first
git merge dev                               # 2. Pull 'dev' into 'main'
git merge dev -m "merge: integrate dev"     # Optional custom message (used on 3-way merge commits)
```

* **Fast-forward merge:** If `main` had zero new commits while you worked on `dev`, Git simply moves the `main` pointer forward (no extra merge commit needed).
* **3-way merge:** If both `main` and `dev` have new commits, Git combines them and creates a new **merge commit**.

---

## 3. Merge Conflicts (Full Reproducible Example)

**THEORY:**
A **merge conflict** happens when **two different branches commit competing edits to the exact same line(s) of the same tracked file** (or one branch edits a file the other deleted). Git cannot guess which version is right, so it pauses the merge, marks the conflicting lines inside the file, and asks you to resolve them manually.

### Step-by-Step: Trigger & Resolve a Conflict Yourself

```bash
# 1. Start on 'main' with one committed file so both branches track it
echo "version 1" > config.txt
git add config.txt
git commit -m "init: add config.txt"

# 2. Create and switch to a feature branch, edit line 1, and commit
git checkout -b feat-timeout
echo "timeout = 30" > config.txt
git add config.txt
git commit -m "feat: set timeout to 30"

# 3. Switch back to 'main', edit the EXACT same line differently, and commit
git checkout main
echo "timeout = 60" > config.txt
git add config.txt
git commit -m "chore: set timeout to 60"

# 4. Merge 'feat-timeout' into 'main' -> triggers CONFLICT
git merge feat-timeout
# Output: CONFLICT (content): Merge conflict in config.txt
# Automatic merge failed; fix conflicts and then commit the result.
```

### What Git Writes Inside `config.txt`

```text
<<<<<<< HEAD
timeout = 60
=======
timeout = 30
>>>>>>> feat-timeout
```

* `<<<<<<< HEAD` to `=======` → The version on your **current branch** (`main`).
* `=======` to `>>>>>>> feat-timeout` → The incoming version from the **branch being merged** (`feat-timeout`).

### How to Resolve It

1. Open `config.txt` in VS Code (click **Accept Current**, **Accept Incoming**, or **Accept Both**—or edit manually and **delete all three marker lines**: `<<<<<<<`, `=======`, `>>>>>>>`).
2. Save the file (`Cmd + S`).
3. Stage the resolved file and complete the merge commit:

```bash
git add config.txt
git commit -m "merge: resolve timeout conflict in config.txt"
```

*(Changed your mind mid-conflict? Run `git merge --abort` to cancel the merge and return cleanly to your pre-merge state.)*

---

## 4. Time Travel to Past Commits (`git checkout <commit_id>` & Detached `HEAD`)

**THEORY:**
You can inspect your repository exactly as it looked at any older commit by passing its commit hash from `git log --oneline` to `git checkout`.

```bash
git log --oneline          # 1. Copy the short 7-char hash of the past commit (e.g., a1b2c3d)
git checkout a1b2c3d       # 2. Jump back to that exact snapshot
```

When you check out a raw commit hash instead of a branch name, Git prints **`You are in 'detached HEAD' state`**.
* **What it means:** `HEAD` is pointing directly to an old commit rather than a branch tip. You can safely read files and test old code.
* **Return to the present:**
  ```bash
  git checkout main        # Re-attaches HEAD to 'main' and restores latest files
  ```
* **If you want to keep new edits starting from that old commit:** Create a new branch right there so your commits don't become orphaned:
  ```bash
  git checkout -b fix-from-old-commit
  ```

---

## 5. Command & Flag Quick Reference

| Command / Flag | What It Does |
|---|---|
| `git reset` / `git reset HEAD~` | Unstages staged files / undoes the last commit while keeping edits in your working folder. |
| `git reset --hard` | Discards all uncommitted edits and deletions in the current repo, resetting to `HEAD`. |
| `git rm <file>` / `git rm -f <file>` | Deletes a tracked file from disk & stages the deletion (`-f` forces deletion even with local edits). |
| `git rm --cached <file>` | Stops tracking a file in Git while keeping it physically on your Mac. |
| `git rm -r <folder>` | Recursively deletes a tracked folder and all its contents. |
| `git log --oneline --graph` | Shows compact commit history with a visual branch graph. |
| `git branch` / `git branch <name>` | Lists branches (`*` = current branch) / creates a new branch. |
| `git checkout <branch>` / `git checkout -b <name>` | Switches to an existing branch / creates and switches to a new branch. |
| `git merge <branch>` | Merges `<branch>` into your **currently checked-out** branch. |
| `git merge --abort` | Cancels an in-progress conflicted merge and restores the pre-merge state. |
| `git checkout <commit_id>` | Temporarily inspects an old commit (enters `detached HEAD` state). |
| `git --help` / `git <cmd> --help` | Displays Git help documentation in the terminal. |