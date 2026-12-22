---
tags:
  - git
  - git-reset
  - git-rm
  - git-log
  - week-1
aliases:
  - Git Reset, Remove, and Log
  - Module 02 Part 2
created: 2026-12-23
---

# Module 02 (Part 2): `git reset`, `git rm`, `git log`, and `git --help`

## 1. Unstaging & Undoing Commits (`git reset`)

**THEORY:**
`git reset` moves the **Staging Area** (and optionally `HEAD` and your **Working Directory**) backward. What gets undone depends on the flags you pass:

| Command | Moves Commit Pointer (`HEAD`)? | Clears Staging Area? | Wipes Working Directory Edits? | Typical Use Case |
|---|---|---|---|---|
| `git reset` (or `git reset <file>`) | No | Yes | No | Unstage files you ran `git add` on by mistake |
| `git reset --soft HEAD~` | Yes (back 1 commit) | No (stays staged) | No | Redo the last commit message or add one forgotten file |
| `git reset HEAD~` *(default: `--mixed`)* | Yes (back 1 commit) | Yes (unstaged) | No (kept in folder) | Undo the last commit and keep your edits in the folder |
| `git reset --hard` | No (resets to current `HEAD`) | Yes | **Yes (permanent!)** | Throw away all uncommitted edits/deletions and restore the repo to the last commit |
| `git reset --hard HEAD~` | Yes (back 1 commit) | Yes | **Yes (permanent!)** | Completely erase the last commit AND its file changes |

```bash
git reset                   # Unstage all staged changes (keeps edits in files)
git reset HEAD~             # Undo last commit; changes return to working directory as unstaged
git reset --hard            # Discard all uncommitted changes & bring back uncommitted deleted files
```

> [!danger] Be Careful with `git reset --hard`
> `git reset --hard` permanently destroys **every** uncommitted edit inside your current repository (it never touches parent folders or `~`). If you only want to recover **one** accidentally deleted file without wiping other work, use:
> ```bash
> git restore --staged <file>   # unstage the deletion
> git restore <file>            # bring the file back from the last commit
> ```

---

## 2. Removing & Untracking Files (`git rm`)

**THEORY:**
Deleting a tracked file manually (`rm file.txt`) requires two steps (delete + `git add`). `git rm` deletes the file **and** stages that deletion in one command—you still need to run `git commit` afterward to record the deletion in history.

```bash
# 1. Delete a tracked file from disk AND stage the deletion
git rm file.txt
git commit -m "chore: remove obsolete file.txt"

# 2. Force-delete a file that has unsaved/uncommitted local edits
#    (Plain `git rm` blocks this with a safety error so you don't lose work)
git rm -f file.txt

# 3. Stop tracking a file in Git WITHOUT deleting it from your laptop
#    (Essential when you accidentally tracked .env, datasets, or passwords)
git rm --cached secret.env
git commit -m "chore: stop tracking secret.env"

# 4. Recursively delete a tracked folder and everything inside it
#    (Without -r, Git throws an error and refuses to delete the directory)
git rm -r old_folder/
git commit -m "chore: remove old_folder"
```

> [!tip] `git rm` vs `git rm --cached`
> * `git rm file.txt` → Deletes from **Git** AND deletes from your **hard drive**.
> * `git rm --cached file.txt` → Removes from **Git tracking/staging** only; keeps the physical file safely on your **hard drive**.

---

## 3. Viewing Commit History & Built-In Help (`git log`, `git --help`)

**THEORY:**
Every commit gets a unique **SHA-1 commit ID** (40-character hash) along with author name, email, timestamp, and message. You can use that commit ID to inspect past states or roll back.

```bash
git log                     # Full commit history (hash, author, email, date, message) — press 'q' to exit
git log --oneline           # Compact 1-line summary per commit (short 7-char hash + message)
git log --oneline --graph   # Visual ASCII branch/merge tree in terminal
git --help                  # Lists common Git commands
git <command> --help        # Opens the full manual for any command (e.g., `git reset --help`)
```