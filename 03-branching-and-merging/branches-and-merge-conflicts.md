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

---
tags:
  - git
  - github
  - git-tags
  - versioning
  - releases
  - week-4
aliases:
  - Git Tags and Releases
  - Semantic Versioning in Git
---

# Git Tags & Release Versioning

## 1. What Is a Git Tag?

**THEORY:**
A **Git tag** is an immovable pointer pinned to a specific commit in your repository's history.

* **Branch vs. Tag:** A **branch** moves forward automatically with every new commit. A **tag** stays permanently locked to one snapshot (e.g., `v1.0.0`, `v1.2.3`) so you or users can always jump back to an exact release.
* **GitHub Releases:** Pushing a tag to GitHub makes that version appear under **Releases / Tags**, where you can attach changelogs and downloadable source archives or binaries.

---

## 2. Lightweight vs. Annotated Tags

| Feature | Lightweight Tag | Annotated Tag (Standard for Releases) |
|---|---|---|
| **Command** | `git tag v1.0.0` | `git tag -a v1.0.0 -m "Release v1.0.0"` |
| **Storage** | Simple reference to a commit SHA | Full Git object in `.git/` |
| **Metadata** | None | Tagger name, email, date, message, optional GPG signature |
| **Best Use** | Private, temporary local bookmarks | Public releases, GitHub Releases, team/open-source repos |

> [!tip] Semantic Versioning (`vMAJOR.MINOR.PATCH`)
> Follow **SemVer** when naming release tags:
> * **MAJOR (`v2.0.0`):** Breaking API/interface changes
> * **MINOR (`v1.1.0`):** New backward-compatible features
> * **PATCH (`v1.0.1`):** Backward-compatible bug fixes

---

## 3. Essential Tagging Commands

### Creating & Inspecting Tags
```bash
# Annotated tag on current commit (HEAD) — recommended
git tag -a v1.0.0 -m "feat: initial stable release"

# Lightweight tag on current commit
git tag v1.0.0-light

# Tag a past commit (find hash via `git log --oneline`)
git tag -a v0.9.0 a1b2c3d -m "beta: first working prototype"

# List all tags / filter by wildcard pattern
git tag
git tag -l "v1.*"

# View tag metadata and the commit it points to
git show v1.0.0
```

### Pushing Tags to GitHub
> [!warning] `git push` Does NOT Push Tags!
> Standard `git push` only pushes branch commits. You must explicitly push tags to GitHub.

```bash
git push origin v1.0.0        # Push ONE specific tag (safest)
git push origin --tags        # Push ALL local tags not yet on GitHub
```

### Deleting & Moving Tags
```bash
# Delete locally
git tag -d v1.0.0

# Delete from GitHub (remote)
git push origin --delete v1.0.0

# Force-move an existing tag to a new commit (avoid after public release)
git tag -fa v1.0.0 -m "re-tagged release"
git push origin v1.0.0 --force
```

### Checking Out a Tag (Time Travel & Hotfixes)
```bash
# Inspect exact code at v1.0.0 (enters 'detached HEAD' state — read-only)
git checkout v1.0.0

# Return to latest main
git checkout main

# Create a branch starting from a tag to ship a hotfix
git checkout -b hotfix/v1.0.1 v1.0.0
```

---

## 4. Quick Reference Table

| Command | What It Does |
|---|---|
| `git tag` | Lists all tags in alphabetical order. |
| `git tag -l "v1.*"` | Lists only tags matching the pattern `v1.*`. |
| `git tag <name>` | Creates a **lightweight** tag at `HEAD`. |
| `git tag -a <name> -m "<msg>"` | Creates an **annotated** tag with metadata and message at `HEAD`. |
| `git tag -a <name> <commit_id> -m "<msg>"` | Tags an older commit retroactively. |
| `git show <name>` | Displays tag details (for annotated tags) and the tagged commit diff. |
| `git push origin <name>` | Uploads a single tag to GitHub. |
| `git push origin --tags` | Uploads all local tags to GitHub at once. |
| `git tag -d <name>` | Deletes a tag locally. |
| `git push origin --delete <name>` | Deletes a tag from GitHub. |
| `git checkout -b <branch> <tag>` | Cuts a new editable branch starting from a tagged release. |