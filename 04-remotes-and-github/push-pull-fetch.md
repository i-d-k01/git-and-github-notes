---
tags:
  - git
  - github
  - fetch
  - pull
  - push
  - week-2
aliases:
  - Git Push Fetch and Pull
  - Module 04 Part 1
---

# Module 04 (Part 1): `git push`, `git fetch`, and `git pull`

## 1. Syncing Local and Remote Repositories

**THEORY:**
Your laptop (local repo) and GitHub (remote repo, nicknamed `origin`) do not stay in sync automatically. Git gives you three core commands to move commits between them:

| Command | Direction | Updates `.git/` Remote Tracking (`origin/main`)? | Updates Your Working Directory Files? |
|---|---|---|---|
| `git push origin main` | Local → GitHub | Yes (pushes local `main` to `origin`) | No (local already has these files) |
| `git fetch` | GitHub → Local | **Yes** (downloads latest remote commits) | **No** (leaves your working files untouched) |
| `git pull` | GitHub → Local | **Yes** | **Yes** (`git fetch` + `git merge` in one step) |

---

## 2. `git fetch` vs. `git pull`

```bash
# 1. Safely download updates from GitHub without touching your current files
git fetch origin
git log main..origin/main --oneline   # Preview incoming commits before merging
git merge origin/main                 # Apply them when you are ready

# 2. Download AND immediately merge into your current branch (shortcut)
git pull origin main                  # Or simply `git pull` once upstream is set

# 3. Upload local commits to GitHub
git push origin main                  # `origin` = remote nickname, `main` = target branch
```

> [!tip] When to Prefer `git fetch` Over `git pull`
> Use `git fetch` when you want to inspect what teammates pushed to GitHub before letting those changes touch your local files. Use `git pull` when you want to sync immediately.