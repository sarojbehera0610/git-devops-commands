# 🔧 Git Commands for DevOps — Process-Wise Reference

> A complete, process-based Git reference used in real DevOps workflows.  
> Organized by workflow stages — from setup to advanced operations.

---

## 📌 Table of Contents

1. [Git Setup & Config](#1-git-setup--config)
2. [Initialize & Clone a Repo](#2-initialize--clone-a-repo)
3. [Create & Push to a New GitHub Repo](#3-create--push-to-a-new-github-repo)
4. [Basic Snapshotting (Track Changes)](#4-basic-snapshotting-track-changes)
5. [Branching](#5-branching)
6. [Merging](#6-merging)
7. [Remote Repository Operations](#7-remote-repository-operations)
8. [Stashing (Save Work Temporarily)](#8-stashing-save-work-temporarily)
9. [Undoing Changes](#9-undoing-changes)
10. [Viewing History & Logs](#10-viewing-history--logs)
11. [Tagging](#11-tagging)
12. [Rebase](#12-rebase)
13. [Cherry-Pick](#13-cherry-pick)
14. [Git in CI/CD — Real DevOps Usage](#14-git-in-cicd--real-devops-usage)
15. [Git Aliases (Productivity Tips)](#15-git-aliases-productivity-tips)

---

## 1. Git Setup & Config

> **When:** First time setting up Git on any machine or server.

```bash
git --version
# Check if Git is installed

git config --global user.name "Your Name"
# Set your identity — this appears in every commit

git config --global user.email "you@example.com"
# Set your email — must match GitHub account for contributions to show

git config --list
# Verify all config values

git config --global core.editor "code --wait"
# Set VS Code as default editor for commit messages
```

---

## 2. Initialize & Clone a Repo

### 2a. Initialize a local repo from scratch

> **When:** Starting a new project locally, not yet on GitHub.

```bash
mkdir my-project && cd my-project
# Create a new folder and move into it

git init
# Initialize Git — creates a hidden .git folder (this is your repo)

ls -a
# You'll see .git — Git now tracks this folder
```

### 2b. Clone an existing repo

> **When:** You want to copy a remote GitHub repo to your local machine or server.

```bash
git clone https://github.com/username/repo-name.git
# Downloads the full repo including history

git clone https://github.com/username/repo-name.git my-folder
# Clone into a custom folder name

git clone --depth 1 https://github.com/username/repo-name.git
# Shallow clone — only latest snapshot, no full history (faster, used in CI/CD)
```

---

## 3. Create & Push to a New GitHub Repo

> **When:** You have local code and want to publish it to GitHub for the first time.

**Step 1 — Create repo on GitHub (no README, no .gitignore)**

**Step 2 — Run these commands locally:**

```bash
git init
# Initialize Git locally

git add .
# Stage all files

git commit -m "Initial commit"
# Save snapshot with a message

git branch -M main
# Rename default branch to 'main' (GitHub standard)

git remote add origin https://github.com/username/repo-name.git
# Link your local repo to the GitHub remote (named 'origin')

git push -u origin main
# Push to GitHub; -u sets upstream so future pushes are just 'git push'
```

**After first push:**

```bash
git push
# That's all you need — upstream is already set
```

---

## 4. Basic Snapshotting (Track Changes)

> **When:** You've made changes and want to save them.

```bash
git status
# See which files are modified, staged, or untracked

git add filename.txt
# Stage a specific file

git add .
# Stage ALL changed files in current directory

git add -p
# Interactively stage parts of a file (hunk-by-hunk)

git commit -m "your message here"
# Commit staged files — creates a snapshot in history

git commit -am "message"
# Stage + commit tracked files in one command (won't add new untracked files)

git commit --amend -m "corrected message"
# Fix the last commit message (only if not pushed yet)
```

---

## 5. Branching

> **When:** Working on a new feature, bug fix, or experiment — keeps main branch clean.

```bash
git branch
# List all local branches (* shows current)

git branch -a
# List all branches including remote

git branch feature/login
# Create a new branch (doesn't switch to it)

git checkout feature/login
# Switch to an existing branch

git checkout -b feature/login
# Create AND switch to new branch (one command)

git switch -c feature/login
# Modern alternative to checkout -b

git branch -d feature/login
# Delete a branch (safe — only if merged)

git branch -D feature/login
# Force delete branch (even if not merged)

git branch -m old-name new-name
# Rename a branch
```

---

## 6. Merging

> **When:** Your feature branch is complete and you want to bring it into main.

```bash
# First, switch to the target branch
git checkout main

git merge feature/login
# Merge feature branch into main (fast-forward if no conflicts)

git merge --no-ff feature/login
# Merge with a merge commit always (preserves branch history — good practice in DevOps)

git merge --abort
# Cancel a merge if you ran into conflicts and want to start over
```

### Resolving Merge Conflicts

```bash
git status
# Shows conflicted files

# Open the file — you'll see:
# <<<<<<< HEAD
# your changes
# =======
# incoming changes
# >>>>>>> feature/login

# Edit the file manually to resolve, then:
git add conflicted-file.txt
git commit -m "Resolved merge conflict"
```

---

## 7. Remote Repository Operations

> **When:** Syncing between local and GitHub, collaborating with a team.

```bash
git remote -v
# List all remotes (fetch and push URLs)

git remote add origin https://github.com/username/repo.git
# Add a remote named 'origin'

git remote remove origin
# Remove a remote

git fetch origin
# Download changes from remote but don't apply them yet

git pull origin main
# Fetch + merge — brings remote changes into your current branch

git pull --rebase origin main
# Fetch + rebase instead of merge (cleaner history, preferred in many teams)

git push origin main
# Push local commits to remote main branch

git push origin feature/login
# Push a feature branch to remote

git push --force
# Force push — overwrites remote history (use carefully, never on shared branches)

git push origin --delete feature/login
# Delete a remote branch
```

---

## 8. Stashing (Save Work Temporarily)

> **When:** You need to switch branches but have uncommitted changes you're not ready to commit.

```bash
git stash
# Save all current changes to a temporary stack and revert working dir to clean state

git stash list
# View all saved stashes

git stash pop
# Apply the latest stash and remove it from the stack

git stash apply stash@{1}
# Apply a specific stash without removing it

git stash drop stash@{0}
# Delete a specific stash

git stash clear
# Delete all stashes

git stash push -m "WIP: login page fix"
# Stash with a meaningful label
```

---

## 9. Undoing Changes

> **When:** You made a mistake and need to roll back.

```bash
git restore filename.txt
# Discard changes in working directory (unstaged)

git restore --staged filename.txt
# Unstage a file (remove from staging area, keep changes)

git reset HEAD~1
# Undo last commit, keep changes in working directory (soft undo)

git reset --hard HEAD~1
# Undo last commit AND discard all changes — DESTRUCTIVE

git revert abc1234
# Create a new commit that reverses a specific commit (safe for shared branches)

git clean -fd
# Delete all untracked files and directories (use carefully)
```

---

## 10. Viewing History & Logs

> **When:** Debugging, auditing, reviewing what changed and when.

```bash
git log
# Full commit history with author, date, message

git log --oneline
# Compact one-line-per-commit view

git log --oneline --graph --all
# Visual branch graph — see all branches and merges

git log -n 5
# Show last 5 commits only

git log --author="Saroj"
# Filter commits by author

git log -- filename.txt
# Show commits that touched a specific file

git diff
# Show unstaged changes

git diff --staged
# Show staged changes (what's about to be committed)

git diff main feature/login
# Compare two branches

git show abc1234
# Show details of a specific commit
```

---

## 11. Tagging

> **When:** Marking a release version — used in CI/CD pipelines to trigger deployments.

```bash
git tag
# List all tags

git tag v1.0.0
# Create a lightweight tag at current commit

git tag -a v1.0.0 -m "Release version 1.0.0"
# Annotated tag (recommended — includes message, date, author)

git push origin v1.0.0
# Push a specific tag to GitHub

git push origin --tags
# Push all local tags to GitHub

git tag -d v1.0.0
# Delete a local tag

git push origin --delete v1.0.0
# Delete a remote tag
```

---

## 12. Rebase

> **When:** You want a clean, linear commit history before merging to main.

```bash
git rebase main
# Replay your branch commits on top of the latest main

git rebase -i HEAD~3
# Interactive rebase — squash, reword, or drop last 3 commits

# Inside interactive rebase:
# pick   = keep commit
# squash = combine with previous
# reword = edit message
# drop   = remove commit

git rebase --abort
# Cancel an in-progress rebase

git rebase --continue
# Continue after resolving a conflict during rebase
```

---

## 13. Cherry-Pick

> **When:** You want to apply a specific commit from one branch to another without full merge.

```bash
git cherry-pick abc1234
# Apply a single specific commit to your current branch

git cherry-pick abc1234 def5678
# Apply multiple commits

git cherry-pick --no-commit abc1234
# Apply changes without creating a commit (lets you review first)
```

---

## 14. Git in CI/CD — Real DevOps Usage

> **How Git connects to automated pipelines (GitHub Actions, Jenkins, etc.)**

| Action | Git Trigger | What Happens |
|---|---|---|
| Push to `main` | `git push origin main` | CI pipeline runs tests + deploy |
| Create PR | Push feature branch | Automated code review triggered |
| Tag a release | `git tag -a v1.0.0` + push | Production deployment triggered |
| Shallow clone in pipeline | `git clone --depth 1` | Faster CI builds |

**Common pipeline snippet (GitHub Actions):**

```yaml
- name: Checkout code
  uses: actions/checkout@v3
  with:
    fetch-depth: 0    # Full history (needed for changelogs, versioning)
```

**DevOps Git Best Practices:**
- Always branch from `main` — never commit directly to `main`
- Use `--no-ff` merges to preserve branch history
- Write meaningful commit messages: `fix: resolve S3 sync 403 error`
- Tag every production release
- Use `.gitignore` to exclude secrets, logs, and build artifacts

---

## 15. Git Aliases (Productivity Tips)

> **When:** You type the same long commands repeatedly.

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.cm "commit -m"

# Usage:
git st        # same as git status
git lg        # pretty branch graph
git cm "fix"  # same as git commit -m "fix"
```

---

## 📁 Repo Structure (How to Organize Your Git Learning)

```
git-devops-commands/
│
├── README.md               ← This file (main reference)
├── examples/
│   ├── basic-workflow.sh   ← Shell script showing basic git flow
│   ├── branching-demo.sh   ← Branch + merge demo
│   └── cicd-hooks.sh       ← Git hooks for CI/CD
└── .gitignore
```

---

## ✍️ Author

**Saroj Behera** — DevOps Intern  
[GitHub](https://github.com/sarojbehera0610) • [LinkedIn](https://linkedin.com/in/saroj-behera-7bb84b204) • [Portfolio](https://sarojops.cloud)

---

> ⭐ Star this repo if it helped you — and follow for more DevOps content.