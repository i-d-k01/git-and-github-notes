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
---

## 4. Ignoring Files (`.gitignore`) & Tracking Empty Folders (`.gitkeep`)

**THEORY:**
Every real project contains files you must **never** push to GitHub—such as API keys and database passwords (`.env`), virtual environments (`.venv/`), cached bytecode (`__pycache__/`), raw datasets (`*.csv`, `*.db`), and macOS junk (`.DS_Store`). Instead of manually naming every safe file in `git add`, list patterns to exclude inside a `.gitignore` file.

### Rules for `.gitignore`
1. **Placement:** Put `.gitignore` at the **root of your repository** (same folder level as `.git/`) so its rules apply to the entire project. *(Subfolders can also have their own `.gitignore` for folder-specific rules.)*
2. **Commit it once:** Git applies `.gitignore` rules immediately upon saving. Stage and commit `.gitignore` like any normal file so anyone cloning your repo gets the same rules.
3. **Already-tracked files are NOT auto-ignored:** If you accidentally committed `.env` *before* adding `.env` to `.gitignore`, Git will keep tracking it until you untrack it:
   ```bash
   echo ".env" >> .gitignore
   git rm --cached .env
   git add .gitignore
   git commit -m "chore: ignore and untrack .env"
   ```

### Example `.gitignore` for Python / ML Projects on macOS

```gitignore
# Environment & secrets
.env
.venv/

# Python caches
__pycache__/
*.pyc

# macOS & editor clutter
.DS_Store
.vscode/

# Large local data & databases
data/raw/
*.db
```

### Tracking Empty Folders with `.gitkeep`
Git tracks **files**, never directories—a folder containing only empty subfolders is still completely ignored by Git. If you want an empty folder (like `data/raw/` or `logs/`) to appear on GitHub, place an empty placeholder file named `.gitkeep` inside it:

```bash
mkdir -p data/raw
touch data/raw/.gitkeep
git add data/raw/.gitkeep
git commit -m "chore: keep empty data/raw directory structure"
```

> [!note] `.gitkeep` Is a Convention
> Git has no special built-in feature called `.gitkeep`—any hidden file makes a folder non-empty. Developers use `.gitkeep` by convention so teammates instantly know why the empty file exists.