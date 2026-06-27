# Git Cheatsheet

[한국어](README.ko.md)

## Table of Contents

1. [Configuration](#1-configuration)
2. [Basics](#2-basics)
3. [Branches & Merging](#3-branches--merging)
4. [Remotes](#4-remotes)
5. [Undoing](#5-undoing)
6. [Stash](#6-stash)
7. [History](#7-history)
8. [Tags](#8-tags)
9. [Recovery Scenarios](#9-recovery-scenarios)
10. [Practical Notes](#10-practical-notes)

---

## 1. Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor "vim"       # default editor
git config --list                            # show all settings
git config --global alias.co checkout        # create alias: git co
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

---

## 2. Basics

### Initialize & Clone

```bash
git init                    # create a new repo in current directory
git clone <url>             # clone a remote repo
git clone <url> <dir>       # clone into a specific directory
```

### Status & Diff

```bash
git status                  # show working tree status
git status -s               # short format
git diff                    # unstaged changes vs last commit
git diff --staged           # staged changes vs last commit
```

### Staging

```bash
git add <file>              # stage a specific file
git add .                   # stage all changes
git add -p                  # interactively choose hunks to stage
```

### Commit

```bash
git commit -m "message"     # commit with inline message
git commit                  # open editor for message
git commit --amend          # modify the last commit (message or content)
```

> [!WARNING]
> `git commit --amend` rewrites history. Only use it on commits that haven't been pushed to a shared branch.

### Move & Remove

```bash
git rm <file>               # remove file from working tree and index
git rm --cached <file>      # untrack file but keep it on disk
git mv <old> <new>          # rename or move a file
```

---

## 3. Branches & Merging

### Branch Management

```bash
git branch                  # list local branches
git branch -a               # list all branches (local + remote)
git branch <name>           # create a new branch
git branch -d <name>        # delete a merged branch
git branch -D <name>        # force-delete (unmerged)
```

### Switch Branches

```bash
git switch <branch>         # switch to existing branch
git switch -c <new>         # create and switch
git checkout <branch>       # older equivalent of switch
git checkout -b <new>       # older equivalent of switch -c
```

### Merge

```bash
git merge <branch>          # merge branch into current branch
git merge --no-ff <branch>  # always create a merge commit
git merge --abort           # abort an in-progress merge
```

### Rebase

```bash
git rebase <branch>         # rebase current branch onto <branch>
git rebase -i HEAD~3        # interactive rebase: edit last 3 commits
git rebase --abort          # abort an in-progress rebase
git rebase --continue       # continue after resolving conflicts
```

### Cherry-pick

```bash
git cherry-pick <commit>          # apply a single commit to current branch
git cherry-pick <c1> <c2>         # apply multiple commits
git cherry-pick <A>..<B>          # apply a range (excludes A, includes B)
git cherry-pick -n <commit>       # apply changes without committing (--no-commit)
git cherry-pick -x <commit>       # append original hash to commit message
```

---

## 4. Remotes

```bash
git remote -v                         # list remotes with URLs
git remote add origin <url>           # add a remote named origin
git remote rename origin upstream     # rename a remote
git remote remove <name>              # remove a remote

git fetch                             # download changes, don't merge
git fetch <remote>                    # fetch from a specific remote
git pull                              # fetch + merge
git pull --rebase                     # fetch + rebase (cleaner history)

git push                              # push current branch
git push -u origin <branch>           # push and set upstream tracking
git push --force-with-lease           # safe force push (fails if remote was updated)
git push origin --delete <branch>     # delete a remote branch
```

---

## 5. Undoing

### Discard Working Changes

```bash
git restore <file>          # discard unstaged changes in file
git restore .               # discard all unstaged changes
git restore --staged <file> # unstage a file (keep changes in working dir)
```

### Reset

```bash
git reset --soft <commit>   # move HEAD only; staged changes stay staged
git reset --mixed <commit>  # move HEAD + reset index; changes remain unstaged (default)
git reset --hard <commit>   # move HEAD + reset index + reset working dir (destructive)
git reset HEAD~1            # undo last commit, keep changes unstaged (--mixed)
```

### Revert & Clean

```bash
git revert <commit>         # create a new commit that undoes <commit> (safe for shared history)
git revert HEAD             # revert the last commit
git clean -fd               # delete untracked files and directories
git clean -n                # dry run: show what would be deleted
```

---

## 6. Stash

```bash
git stash                   # stash current changes
git stash push -m "msg"     # stash with a descriptive message
git stash -u                # include untracked files
git stash list              # show all stashes
git stash pop               # apply most recent stash and drop it
git stash apply             # apply most recent stash but keep it
git stash apply stash@{2}   # apply a specific stash
git stash drop stash@{0}    # delete a specific stash
git stash clear             # delete all stashes
```

---

## 7. History

```bash
git log                              # full commit history
git log --oneline                    # one line per commit
git log --oneline --graph --all      # visual branch graph
git log -p <file>                    # show changes to a file over time
git log --author="Name"              # filter by author
git log --since="2 weeks ago"        # filter by date
git show <commit>                    # show a specific commit's changes
git blame <file>                     # show who changed each line
git reflog                           # show all HEAD movements (recovery lifeline)
```

---

## 8. Tags

```bash
git tag                              # list all tags
git tag v1.0                         # create a lightweight tag
git tag -a v1.0 -m "Release 1.0"    # create an annotated tag
git show v1.0                        # show tag details
git push origin v1.0                 # push a single tag
git push --tags                      # push all tags
git tag -d v1.0                      # delete a local tag
git push origin --delete v1.0        # delete a remote tag
```

---

## 9. Recovery Scenarios

### What did I just commit?

```bash
git show HEAD               # show the last commit's diff and message
git diff HEAD~1             # compare current HEAD with one commit before
```

### Fix the last commit message

```bash
git commit --amend          # opens editor to rewrite the message (or add staged changes)
```

### Undo the last commit but keep changes

```bash
git reset --soft HEAD~1     # uncommit; changes move back to staging area
```

### I committed to the wrong branch

```bash
# Option A: cherry-pick to the right branch
git switch correct-branch
git cherry-pick <commit-hash>
git switch wrong-branch
git reset --hard HEAD~1     # remove from wrong branch

# Option B: move with reset
git branch correct-branch   # create branch at current HEAD
git reset --hard HEAD~1     # remove commit from current branch
```

### I accidentally ran `--hard` reset and lost work

```bash
git reflog                  # find the commit hash before the reset
git reset --hard <hash>     # restore to that point
# or
git checkout <hash>         # inspect that commit first
```

### Undo a commit that's already been pushed

```bash
git revert <commit>         # creates a new "undo" commit — safe for shared branches
git push
```

### Discard all uncommitted changes

```bash
git restore .               # discard unstaged changes
git reset --hard            # reset staged + unstaged back to last commit
```

### Clean up untracked files too

```bash
git clean -n                # dry run first
git clean -fd               # delete untracked files and directories
git clean -fdx              # also delete files ignored by .gitignore
```

---

## 10. Practical Notes

> [!IMPORTANT]
> **`reset` operates in three steps** (Pro Git):
> 1. Move HEAD to the target commit (`--soft` stops here)
> 2. Reset the index to match HEAD (`--mixed`, the default, stops here)
> 3. Reset the working directory to match the index (`--hard`)
>
> Only `--hard` is truly dangerous — it overwrites your working directory and the changes cannot be recovered via normal means. `--soft` and `--mixed` only move pointers and can be undone with `git reflog`.

> [!NOTE]
> **cherry-pick creates a new commit SHA.** It applies the same diff as the original commit, but because the parent and timestamp differ, Git generates a fresh hash. The content is identical; the identity is not.

> [!WARNING]
> **Never rebase a branch that others are working on.** Rebase rewrites commit history — anyone who based work on the old commits will face conflicts. If force-pushing is unavoidable, use `--force-with-lease` instead of `--force`. It refuses to overwrite if someone else has pushed since you last fetched.

> [!TIP]
> **Lost something? Check `git reflog` first.** Git records every movement of HEAD, including resets, rebases, and branch switches. Most "lost" commits are still reachable by hash for 30–90 days before garbage collection.

---

*Sources: [arslanbilal/git-cheat-sheet](https://github.com/arslanbilal/git-cheat-sheet), [k88hudson/git-flight-rules](https://github.com/k88hudson/git-flight-rules) (CC-BY-SA-4.0), [Pro Git](https://git-scm.com/book) by Scott Chacon & Ben Straub (CC BY-NC-SA 3.0)*
