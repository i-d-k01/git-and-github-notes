# Git & GitHub Notes

Practical, beginner-friendly revision notes for **macOS Terminal (`zsh`)**, **Git**, and **GitHub** workflows—written with real examples, command-by-command breakdowns, and common pitfalls to avoid.

## Who Is This For?
* Beginners learning Git & GitHub from scratch via the command line.
* Students preparing for team projects, hackathons, or open-source contributions (e.g., GSoC).
* Anyone who wants a fast, zero-fluff command lookup before pushing code.

---

## Table of Contents

| # | Module | Topics Covered |
|---|---|---|
| 01 | [Terminal Basics](./01-terminal-basics/macos-zsh-commands.md) | `pwd`, `ls`, `cd`, `mkdir`, `touch`, `rm`, path symbols (`~`, `.`, `..`), `zsh` tips |
| 02 | [Git Fundamentals](./02-git-fundamentals/) | `git init`, `status`, `add`, `commit`, `log`, `.gitignore`, `git rm --cached` |
| 03 | [Branching & Merging](./03-branching-and-merging/branches-and-merge-conflicts.md) | Creating branches, switching, merging, resolving merge conflicts cleanly |
| 04 | [Remotes & GitHub](./04-remotes-and-github/) | `clone`, `push`, `fetch` vs `pull`, Fork + `upstream` Pull Request workflow |
| 05 | [Undoing Mistakes](./05-undoing-mistakes/reset-revert-stash-reflog.md) | `restore`, `reset` vs `revert`, `stash`, recovering lost commits with `reflog` |
| — | [Quick Cheat Sheet](./cheatsheets/git-quick-reference.md) | One-page summary of everyday Git commands |

---

## How to Use These Notes
1. **Browse directly on GitHub:** Click any module link in the table above to read right in your browser.
2. **Use locally in Obsidian or VS Code:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/git-notes.git](https://github.com/YOUR_USERNAME/git-notes.git)
   cd git-notes
   ```
   Open the cloned folder as a vault in **Obsidian** or view Markdown previews in **VS Code** (`Cmd + Shift + V`).

---

## Golden Rules (Quick Reminders)
* Never run `git init` directly inside your Home directory (`~`) — always check `pwd` first.
* Always create a `.gitignore` **before** your first commit so `.DS_Store`, `.env`, and `.venv/` never enter Git history.
* Write clear, present-tense commit messages (e.g., `docs: add macOS terminal basics notes`).

---

## Found a Typo or Want to Add a Tip?
Feel free to open an **Issue** or submit a **Pull Request** with improvements.