---
tags:
  - git
  - git-restore
  - git-stash
  - git-revert
  - git-rebase
  - week-2
aliases:
  - Undoing Mistakes and Rebasing
  - Module 05 Undoing Mistakes
---

# Module 05: `git restore`, `git stash`, `git revert`, and `git rebase`

## 1. Discarding Uncommitted Changes (`git restore`)

**THEORY:**
When you edit files locally and realise the approach isn't working, `git restore` discards those **uncommitted** edits and resets tracked files back to their last staged state (or last commit if nothing is staged).

```bash
git restore <file_name>           # Discard uncommitted edits in one specific file
git restore .                     # Discard ALL uncommitted edits in the current directory
git restore --staged <file_name>  # Unstage a file (keeps your edits in the working folder)
git restore --staged .            # Unstage all staged files without losing edits
```

> [!warning] Permanent for Uncommitted Edits
> `git restore <file>` permanently wipes unsaved/uncommitted changes in that file (Git has no commit snapshot of them). It does **not** delete brand-new untracked files.

---

## 2. Shelving Unfinished Work (`git stash`)

**THEORY:**
If you are halfway through edits on `front_end` (too incomplete to commit) and must urgently switch to `back_end`, `git stash` saves your uncommitted changes onto a hidden **LIFO stack** (`stash list`) and leaves your working folder clean.

### Typical Workflow
1. You have unfinished edits on `b1` and must switch to `b2`.
2. Run `git stash` (or `git stash -u` to include brand-new untracked files).
3. Switch with `git checkout b2`, finish the urgent task, and commit.
4. Return with `git checkout b1` — your folder looks clean because your edits are sitting safely in the stash stack.
5. Run `git stash pop` to bring your unfinished edits right back.

### Essential Stash Commands

```bash
git stash                     # Shelve modified tracked files onto the top of the stash stack
git stash -u                  # Shelve tracked files AND new untracked files
git stash list                # View all saved stashes with IDs (stash@{0}, stash@{1}, ...)
git stash pop                 # Restore latest stash AND delete it from the stack (apply + drop)
git stash pop stash@{1}       # Restore and remove a specific stash by ID
git stash apply               # Restore latest stash while KEEPING a copy in the stash stack
git stash drop stash@{0}      # Delete a specific stash without applying it
```

---

## 3. Safe Undo in Shared History (`git revert` vs. `git reset`)

**THEORY:**
`git revert <commit_id>` undoes an old commit **without deleting history**. Instead of erasing commits, it creates a brand-new commit that applies the exact opposite changes.

```bash
git log --oneline             # 1. Find the hash of the bad commit
git revert <commit_id>        # 2. Creates a new commit that reverses <commit_id>
git revert HEAD               # Shortcut: safely reverse the most recent commit
```

| Command | How It Works | Alters Commit History? | Safe After `git push`? |
|---|---|---|---|
| `git reset` | Moves branch pointer backward and drops later commits from history | **Yes** | **No** (causes conflicts for teammates) |
| `git revert` | Adds a **new** commit that cancels out the target commit | **No** | **Yes** (standard team/GSoC practice) |

---

## 4. Linear History with `git rebase`

**THEORY:**
Suppose you branched `b1` off an older `main` commit (`M1`), added commits `B1` and `B2`, and meanwhile `main` advanced to `M2` and `M3`. Running `git rebase main` **while checked out on `b1`**:
1. Temporarily lifts `B1` and `B2` off `M1`.
2. Moves `b1`'s starting base to the latest tip of `main` (`M3`).
3. Replays `B1` and `B2` on top of `M3` as fresh commits (`B1'`, `B2'`), producing one clean straight timeline without a merge commit.

```bash
git checkout b1               # 1. Always stand on YOUR feature branch first
git rebase main               # 2. Replay b1's commits on top of the latest main

# If a conflict occurs during rebase:
# (Fix the file in VS Code, save, then run:)
git add <conflicted_file>
git rebase --continue         # Continue replaying remaining commits
# Or cancel the entire rebase safely:
git rebase --abort
```

> [!danger] Golden Rule of `git rebase`
> Never rebase a public/shared branch like `main` because rebasing generates new commit hashes. Only rebase your own local feature branch before opening or updating a Pull Request.

---

## 5. Quick Command Reference

| Command | What It Does |
|---|---|
| `git restore <file>` / `git restore .` | Discards uncommitted working-directory edits. |
| `git restore --staged <file>` | Removes a file from the Staging Area while keeping local edits. |
| `git stash` / `git stash -u` | Temporarily shelves uncommitted changes (`-u` includes untracked files). |
| `git stash list` | Lists all stashed states with their `stash@{n}` IDs. |
| `git stash pop` / `git stash apply` | Restores a stash (`pop` deletes it from stack; `apply` keeps it). |
| `git stash drop stash@{n}` | Deletes a specific stash from the stack. |
| `git revert <commit_id>` | Safely cancels a past commit by creating a new inverse commit. |
| `git rebase <base_branch>` | Moves the current branch's base to `<base_branch>` and replays its commits linearly. |