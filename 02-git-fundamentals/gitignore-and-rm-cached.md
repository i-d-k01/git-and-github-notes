---
tags:
  - git
  - github
  - terminal
  - version-control
  - week-1
aliases:
  - Git Init and Clone Notes
  - Module 02 Git Fundamentals
---

# Module 02: Initializing a Repo, `git clone` vs `git init`, and Terminal Lessons

## 1. Initializing Git Locally (`git init`)

**THEORY:**
Running `git init` turns a normal folder into a **local Git repository** by creating a hidden `.git/` directory inside it. That `.git/` folder stores your entire commit history, branches, and remote links—without it, Git does not track anything in the folder.

```bash
pwd                     # Always verify you are NOT in ~ (Home)
git init                # Initializes Git (creates hidden .git/ folder)
ls -la                  # Confirms .git/ exists (plain `ls` hides it)
```

> [!tip] Modern Default
> Use `git init -b main` (or run `git branch -M main` after your first commit) so your default branch matches GitHub's `main` branch instead of legacy `master`.

---

## 2. `git init` + `remote add` vs `git clone` (Never Mix Both!)

**THEORY:**
There are **two separate workflows** to connect a local folder with GitHub. Pick **one**—never run `git clone` inside a folder that already has `.git/`.

| Workflow | When to Use | Commands |
|---|---|---|
| **Start Locally → Push to GitHub** | You already created folders/files on your laptop and created an empty repo on GitHub. | `git init` → `git add .` → `git commit -m "..."` → `git remote add origin <url>` → `git push -u origin main` |
| **Start on GitHub → Pull Locally** | The repo already exists on GitHub (with code or empty) and you want a fresh local folder copied from it. | `cd ~` → `git clone <url>` → `cd <repo-name>` |

> [!danger] The Nested Repository Bug
> Running `git clone <url>` **inside** an existing Git repo creates a second `.git/` folder inside the first one (`outer/.git` + `outer/inner/.git`). Git treats the inner folder as a broken embedded repo (submodule). Always run `git clone` from a plain parent folder like `~` or `~/projects`.

---

## 3. Real Terminal Mistakes Caught & Fixed

| Mistake / Output | Why It Happened | Correct Way |
|---|---|---|
| `rm git1,git2,git3` → `No such file or directory` | Terminal separates arguments with **spaces**, never commas. Commas are treated as part of the filename. | `rm git1 git2 git3` |
| `rm temp` → `is a directory` | Plain `rm` only deletes individual files, not folders. | `rm -rf temp` (recursive + force) |
| `touch terminal_basics` → `cd terminal_basics` → `not a directory` | `touch` creates an empty **file**, not a folder. You can only `cd` into directories. | `mkdir terminal_basics` to make a folder; `touch file.md` to make a file |
| `touch README.md` kept `readme.md` lowercase | macOS APFS is **case-insensitive** by default, so `README.md` matched the existing `readme.md` instead of renaming it. | `mv readme.md README.tmp && mv README.tmp README.md` |
| `Cloning into '...'` inside `git_notes` | Ran `git clone` while already inside a `git init` repo. | Delete the nested folder (`rm -rf <cloned-folder>`) and use `git remote add origin <url>` instead |

---

## 4. Command & Flag Quick Reference

| Command / Flag | What It Does |
|---|---|
| `git init` | Creates a hidden `.git/` directory to start tracking the current folder with Git. |
| `git clone <url>` | Downloads a GitHub repo into a **new subfolder** and automatically sets up `origin` for you. |
| `git remote add origin <url>` | Links an existing local `git init` repo to a remote GitHub URL under the nickname `origin`. |
| `git branch -M main` | Force-renames (`-M`) the current branch to `main`. |
| `git add .` | Moves all new/modified files (except `.gitignore` entries) into the **Staging Area**. |
| `git status` | Checks current branch plus untracked, modified, and staged files. |
| `git commit -m "..."` | Permanently saves a snapshot of staged files into local `.git/` history with a message. |
| `git push -u origin main` | Uploads local `main` commits to GitHub (`origin`) and remembers (`-u`) the branch link for future `git push` commands. |
| `rm f1 f2 f3` | Deletes multiple files separated by **spaces**. |
| `rm -rf <folder>` | Permanently deletes a folder and everything inside it (`-r` recursive, `-f` force). |
| `mv a b` | Moves or renames a file/folder (needs a temporary name on macOS when only changing uppercase/lowercase). |