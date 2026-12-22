---
tags:
  - git
  - github
  - terminal
  - version-control
  - week-1
aliases:
  - Git Init Clone Add Commit Notes
  - Module 02 Git Fundamentals
---

# Module 02: Initializing a Repo, Staging, Committing & Pushing

## 1. Two Ways to Initialize a Git Repository

**THEORY:**
Every Git repository is tracked through a hidden `.git/` folder. There are **two distinct ways** to start working with a repository—pick **one**, and never mix them inside the same folder.

| Method | When to Use | Steps / Commands |
|---|---|---|
| **Method 1: Start Locally (`git init`)** | You create a folder locally first and link it to an empty GitHub repo later. | `mkdir my-repo && cd my-repo` → `git init -b main` → `git remote add origin <https-url>` |
| **Method 2: Start From GitHub (`git clone`)** | A repository already exists on GitHub and you want a local copy with `origin` pre-configured. | `cd ~` (go to a plain parent folder) → `git clone <https-url>` → `cd <repo-name>` |

> [!tip] Modern Default Branch
> Use `git init -b main` (or `git branch -M main` after your first commit) so your local default branch matches GitHub's `main` instead of legacy `master`.

> [!danger] Never Run `git clone` Inside an Existing Git Repo!
> Running `git clone` inside a folder that already contains `.git/` creates a **nested repository** (`outer/.git` + `outer/inner/.git`), which Git treats as a broken submodule. Always run `git clone` from a plain folder like `~` or `~/projects`—it creates the repo folder for you automatically.

---

## 2. Core Daily Workflow: Edit → Status → Add → Commit → Push

**THEORY:**
Git uses a **3-stage pipeline** locally before anything reaches GitHub:
1. **Working Directory:** Your normal files on disk where you edit code/notes.
2. **Staging Area (Index):** The "ready-to-save" box where you place changes via `git add`.
3. **Local Repository (`.git/`):** Permanent local snapshots created via `git commit`.
4. **Remote Repository (GitHub):** Updated **only** when you run `git push`.

### Step-by-Step Commands

```bash
# 1. Inspect what is modified, untracked, or staged
git status

# 2. Stage your changes (move into the Staging Area)
git add <file>          # stage one specific file
git add .               # stage all new, modified, and deleted files in current dir & subfolders
git add -A              # (same as `git add --all`) stage ALL changes across the entire repo

# 3. Verify staged files (should appear in green under "Changes to be committed")
git status

# 4. Save a permanent snapshot locally
git commit -m "docs: add terminal basics and git fundamentals notes"

# 5. Upload your local commits to GitHub
git push                # (use `git push -u origin main` only on the very first push)
```

### Key Rules & Clarifications
* **Single dash vs. double dash:** Short single-letter flags use **one** dash (`git add -A`); full words use **two** dashes (`git add --all`). `git add --A` and `git add -all` are both invalid.
* **New files vs. empty folders:** When you create a **new file** (including inside a brand-new subfolder) in a cloned repo, it starts as **Untracked**—`git add -A` or `git add .` stages it. However, Git **never** tracks completely empty folders; put at least one file (or a `.gitkeep` file) inside a folder for Git to track it.
* **`git commit` does NOT update GitHub:** Committing only saves to `.git/` on your Mac. Until you run `git push`, `git status` will say `Your branch is ahead of 'origin/main' by 1 commit`, and GitHub will keep showing the older commit.
* **Avoid `git commit -a` as a habit:** The `-a` flag auto-stages *only* already-tracked modified files and silently skips brand-new untracked files. Always run `git add` explicitly first.

---

## 3. Real Terminal & Git Mistakes Caught & Fixed

| Mistake / Error | Why It Happened | Fix |
|---|---|---|
| `rm git1,git2,git3` → `No such file` | Terminal separates arguments with **spaces**, not commas. | `rm git1 git2 git3` |
| `rm temp` → `is a directory` | Plain `rm` only deletes files, not directories. | `rm -rf temp` (or `mv temp ~/.Trash/`) |
| `touch folder_name` → `cd folder_name` fails | `touch` creates an empty **file**, not a folder. | `mkdir folder_name` for folders; `touch file.md` for files |
| `touch README.md` left `readme.md` lowercase | macOS APFS is case-insensitive by default. | `mv readme.md README.tmp && mv README.tmp README.md` |
| `git add --A` → `unknown option 'A'` | Used double dash on a single-letter flag. | Use `git add -A` or `git add --all` |
| Committed locally, but GitHub shows `0 Bytes` | `git commit` only saves locally on your laptop. | Run `git push` to upload local commits to GitHub |

---

## 4. Command & Flag Quick Reference

| Command / Flag | What It Does |
|---|---|
| `git init -b main` | Creates hidden `.git/` in the current folder and sets default branch to `main`. |
| `git clone <url>` | Downloads a remote GitHub repo into a new folder with `origin` already linked. |
| `git remote add origin <url>` | Links a local `git init` repo to a GitHub URL under the nickname `origin`. |
| `git remote -v` | Displays configured remote names and their fetch/push URLs. |
| `git status` | Shows current branch plus untracked, modified, and staged files. |
| `git add .` / `git add -A` / `git add --all` | Stages new, modified, and deleted files into the Staging Area (respecting `.gitignore`). |
| `git commit -m "..."` | Records a permanent local snapshot of staged files with a descriptive message. |
| `git log --oneline` | Displays commit history compressed to one line per commit. |
| `git branch -M main` | Force-renames (`-M`) the current branch to `main`. |
| `git push -u origin main` | First-time upload of local `main` to GitHub (`-u` remembers upstream so future pushes only need `git push`). |