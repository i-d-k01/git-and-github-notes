# Essential macOS Terminal (`zsh`) Commands

Think of the Terminal as **Finder without a mouse**. At any moment, your terminal is "standing" inside one specific folder (your **working directory**), and every command runs from there.

---

## 1. Special Path Symbols (Learn These First)

| Symbol | Meaning | Example |
|---|---|---|
| `~` | Your **Home directory** (`/Users/<username>`) | `cd ~` jumps straight to your Home folder |
| `.` | The **current directory** you are standing in right now | `code .` opens the current folder in VS Code |
| `..` | The **parent directory** (one folder level up) | `cd ..` moves one folder back |
| `/` | Folder separator (at the very start of a path, it means the Mac's root drive) | `~/git-practice/src` |
| `&&` | **Command chainer**: runs the second command *only if* the first one succeeds | `mkdir demo && cd demo` |
| `Tab` key | **Auto-complete** file/folder names (press it constantly to avoid typos) | Type `cd git` + `Tab` → `cd git-practice/` |
| `↑` / `↓` | Cycle through your previous commands | Press `↑` + `Enter` to re-run the last command |

---

## 2. Navigation & Inspection Commands

| Command | Full Form / Meaning | Example | What It Does |
|---|---|---|---|
| `pwd` | **P**rint **W**orking **D**irectory | `pwd` | Prints the full path of the folder you are currently inside (your "You Are Here" pin). |
| `ls` | **L**i**s**t | `ls` | Lists visible files and folders inside the current directory. |
| `ls -a` | List **a**ll | `ls -a` | Lists **hidden** files too (anything starting with a dot `.`, like `.git` or `.gitignore`). |
| `ls -la` | List **l**ong + **a**ll | `ls -la` | Detailed list (permissions, size, modified date) including hidden files. |
| `cd <path>` | **C**hange **D**irectory | `cd git-practice` | Moves your terminal into the specified folder. |
| `cd ..` | Move up one level | `cd ..` | Moves back to the parent folder. |
| `cd ~` | Go Home | `cd ~` | Jumps straight back to your Home folder from anywhere. |
| `cd -` | Go to previous folder | `cd -` | Toggles back to the exact folder you were in right before the last `cd`. |

---

## 3. Creating, Copying, Moving & Deleting Files/Folders

| Command           | Meaning                          | Example                                | What It Does                                                                                                           |
| ----------------- | -------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `mkdir <name>`    | **M**ake **Dir**ectory           | `mkdir src`                            | Creates a new empty folder named `src`.                                                                                |
| `mkdir -p a/b/c`  | Make **p**arent folders          | `mkdir -p data/raw`                    | Creates nested folders all at once without complaining if `data/` doesn't exist yet.                                   |
| `touch <file>`    | Create empty file                | `touch app.py README.md`               | Creates one or more brand-new empty files (if the file already exists, updates its timestamp without erasing content). |
| `cp <src> <dst>`  | **C**o**p**y file                | `cp app.py backup.py`                  | Copies a file to a new name or folder. Add `-r` (`cp -r folder1 folder2`) to copy an entire folder recursively.        |
| `mv <src> <dst>`  | **M**o**v**e or **Rename**       | `mv old.py new.py`<br>`mv app.py src/` | Renames a file/folder (if destination is a new name) OR moves it into another folder.                                  |
| `rm <file>`       | **R**e**m**ove file              | `rm temp.txt`                          | **Permanently deletes** a file.                                                                                        |
| `rm -rf <folder>` | Remove **r**ecursive + **f**orce | `rm -rf old-folder`                    | **Permanently deletes** a folder and everything inside it without asking confirmation.                                 |

> [!danger] No Recycle Bin / Trash in Terminal!
> `rm` and `rm -rf` delete files **instantly and permanently**—they do **not** go to macOS Trash. Double-check `pwd` and the exact folder name before hitting Enter on `rm -rf`.

---

## 4. Viewing Files, Writing Quick Text & macOS Utilities

| Command | Meaning | Example | What It Does |
|---|---|---|---|
| `cat <file>` | Con**cat**enate / print | `cat README.md` | Prints the entire text contents of a file directly into the terminal. |
| `echo "text" > file` | Write text (overwrite) | `echo "# Demo" > README.md` | Writes `"# Demo"` into `README.md`, **replacing** any existing text (creates the file if missing). |
| `echo "text" >> file` | Append text | `echo "line 2" >> README.md` | Adds `"line 2"` to the **bottom** of `README.md` without erasing existing lines. |
| `clear` | Clear screen | `clear` (or `Cmd + K`) | Wipes terminal clutter (does not delete any files or history). |
| `open .` | macOS Finder shortcut | `open .` | Opens your current terminal folder in a normal macOS **Finder** window. |
| `code .` | VS Code shortcut | `code .` | Opens your current terminal folder inside **VS Code** *(requires Shell Command installed via VS Code `Cmd+Shift+P` → "Shell Command: Install 'code' command in PATH")*. |
| `Ctrl + C` | Interrupt / Cancel | *(keyboard shortcut)* | Immediately stops a stuck or running command (e.g., an infinite loop or a hanging server). |

---

## 5. Anatomy of a Terminal Command (How to Read Any Command)

Every CLI command follows the exact same 3-part blueprint:

```text
git config --global --list
│     │        │       │
│     │        └───────┴── Flags / Options (modify behaviour; usually start with - or --)
│     └─────────────────── Subcommand / Argument (what action to run or what file to target)
└───────────────────────── Program name (the tool you are calling: git, ls, mkdir, python)
```

### Real Examples Decoded
* `git config --global --list` → Run `git`, open its `config` tool, look at `--global` (whole-Mac) settings, and `--list` (display) them.
* `ls -la` → Run `ls` with two combined short flags: `-l` (long detailed view) + `-a` (show hidden `.` files).
* `mkdir ~/git-sandbox && cd ~/git-sandbox` → Create folder `git-sandbox` inside Home (`~`); if that succeeds (`&&`), step inside it (`cd`).

---

## 6. Common Beginner Pitfalls
* **Spaces in folder/file names:** `mkdir my project` creates **two** folders (`my` and `project`). Always use hyphens or underscores (`my-project`, `my_project`), or wrap spaces in quotes (`mkdir "my project"`).
* **Running `git init` in `~` (Home):** Always check `pwd` before `git init`. If `pwd` says `/Users/amaanmoinkhan`, you are in your Home folder — `cd` into a project folder first so Git doesn't try to track your entire Mac.
* **Hidden files look "missing":** Plain `ls` hides `.git` and `.gitignore`. Always use `ls -a` when checking Git folders.
