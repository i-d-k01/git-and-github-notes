---
tags:
  - git
  - github
  - pull-request
  - open-source
  - gsoc
  - week-2
aliases:
  - Pull Request Workflow
  - Open Source Contribution Guide
  - Module 04 Part 2
---

# Module 04 (Part 2): Pull Requests (PR) & Open-Source Workflow

## 1. What Is a Pull Request (PR)?

**THEORY:**
A **Pull Request (PR)** is a **GitHub collaboration feature** (not a local Git command) used to propose merging changes from one GitHub branch (**head branch**) into another (**base branch**, usually `main`).

* You first commit locally and `git push` your branch to GitHub.
* Then you open a PR so maintainers can inspect the diff, run automated CI checks, leave line-by-line review comments, and merge your branch cleanly.

### Key Parts of a PR Page
| Section / Feature | Purpose |
|---|---|
| **Base vs. Head Branch** | **Base** = destination branch receiving code (`main`); **Head** = your pushed feature branch containing new commits. |
| **Conversation Tab** | PR title, description (`Closes #42`), review threads, and merge status. |
| **Commits Tab** | Chronological list of commits included in the PR. |
| **Checks Tab** | Automated CI tests, builds, and linters (e.g., GitHub Actions). |
| **Files Changed Tab** | Full line-by-line `+`/`-` diff where reviewers comment on specific lines. |
| **Draft PR** | Marks a PR as work-in-progress so it cannot be merged prematurely while you gather early feedback. |

---

## 2. Two PR Workflows

| Workflow | When to Use | Flow |
|---|---|---|
| **Same-Repo PR** | Your own repo or a team repo where you have write access | `git checkout -b feat/x` → commit → `git push -u origin feat/x` → Open PR (`feat/x` → `main`) |
| **Fork-and-PR** | Open-source repos & GSoC (no direct push access to original repo) | **Fork** on GitHub → `git clone` your fork → add `upstream` → branch → commit → push to `origin` → Open PR across forks |

---

## 3. Step-by-Step Open-Source PR Workflow

### Remotes Mental Model
* **`origin`** → Your personal **Fork** on GitHub (`github.com/<your-username>/<repo>.git`) — you push here.
* **`upstream`** → The **Original** maintainer's repo (`github.com/<org>/<repo>.git`) — you pull updates from here and open PRs into it.

### Full Command Sequence

```bash
# 1. Fork the original repo via the "Fork" button on GitHub

# 2. Clone YOUR fork locally (from a plain folder like ~)
git clone [https://github.com/YOUR_USERNAME/REPO_NAME.git](https://github.com/YOUR_USERNAME/REPO_NAME.git)
cd REPO_NAME

# 3. Register the original repo as 'upstream'
git remote add upstream [https://github.com/ORIGINAL_OWNER/REPO_NAME.git](https://github.com/ORIGINAL_OWNER/REPO_NAME.git)
git remote -v

# 4. Always create a dedicated feature branch (never commit directly to main)
git checkout -b fix/short-descriptive-name

# 5. Edit files, test locally, stage, and commit
git status
git add <files>
git commit -m "fix: clear present-tense summary of change"

# 6. Push your feature branch to YOUR fork (origin)
git push -u origin fix/short-descriptive-name

# 7. Go to GitHub -> "Compare & pull request"
#    Verify: base = ORIGINAL_OWNER/REPO (main)  <--  head = YOUR_USERNAME/REPO (fix/...)
#    Write a clear title + description (include "Closes #<issue>" if fixing an issue) -> Create pull request
```

### Updating an Open PR After Reviewer Feedback
Never close and reopen a PR just to make edits. Commit and push to the **same branch**—the open PR updates automatically:

```bash
# Make edits on your feature branch, then:
git add <files>
git commit -m "fix: address review feedback"
git push
```

### Syncing Your Fork & Cleaning Up After Merge

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
git branch -d fix/short-descriptive-name
```

---

## 4. GitHub Merge Strategies (What Happens When a PR Is Approved)

| Merge Option | What It Does to `main` History |
|---|---|
| **Create a merge commit** | Keeps every individual commit from the PR and adds a merge commit tying the branch into `main`. |
| **Squash and merge** | Combines all commits from the PR into **one single clean commit** on `main` (most popular in open source). |
| **Rebase and merge** | Replays every PR commit linearly on top of `main` without a merge commit (creates new commit SHAs). |

---

## 5. Golden Rules for Clean PRs (Especially for GSoC)
* **One PR = One focused task:** Never mix unrelated bug fixes, formatting changes, and new features in one PR.
* **Never open a PR from your fork's `main` branch:** Always use a named feature branch so you can work on multiple PRs at the same time.
* **Keep commits and diffs minimal:** Check `git diff` and the **Files changed** tab before clicking Create to ensure no stray `.DS_Store`, debug prints, or unrelated edits slipped in.