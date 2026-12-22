# Microservices Lab (`microservices-remote-repo`)

Practical repository for **B.Tech Sem 6 — Microservices Lab**, containing lab exercises along with a quick-reference guide for Git and GitHub CLI (`gh`) commands used in lab practicals.

---

## Repository Structure

```text
microservices-remote-repo/
├── .gitignore          # Ignored OS, IDE, environment, log, and temp files
├── README.md           # Project overview & Git/GitHub practical guide
└── lab-1/
    ├── app.py          # Lab 1 starter Python script
    └── calculator.py   # Basic arithmetic module added via feature branch
```

---

## Lab 1: Getting Started

Run [lab-1/app.py](lab-1/app.py) from the repository root:

```powershell
python lab-1/app.py
```

Or using the Windows Python launcher:

```powershell
py lab-1/app.py
```

Expected output:

```text
Hello to the World of Microservice
```

Run [lab-1/calculator.py](lab-1/calculator.py):

```powershell
python lab-1/calculator.py
```

Expected output:

```text
Add: 10 + 5 = 15
Subtract: 10 - 5 = 5
Multiply: 10 * 5 = 50
Divide: 10 / 5 = 2.0
```

---

## Git & GitHub Practical Command Reference

### 1. First-Time Git Setup & Repo Initialization

```powershell
# Check Git user configuration
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list

# Initialize a new local repository with main as default branch
git init -b main
```

### 2. Checking Status, Staging & Committing

```powershell
# View modified, staged, and untracked files
git status

# Stage a specific file or all files
git add lab-1/app.py
git add .

# Unstage a file (if staged by mistake)
git restore --staged <file>

# Commit staged changes
git commit -m "Initial commit: add .gitignore and lab-1 app.py"

# View commit history
git log --oneline --graph --decorate
```

### 3. Working with `.gitignore`

Create a `.gitignore` file at the repository root to prevent OS files (`.DS_Store`, `Thumbs.db`), editor folders (`.vscode/`, `.idea/`), virtual environments (`.venv/`), secrets (`.env`), and logs (`*.log`) from being tracked.

```powershell
# Verify which files are ignored
git status --ignored
```

### 4. Creating & Connecting a GitHub Remote Repository

#### Option A: Create directly from terminal using GitHub CLI (`gh`)

```powershell
# Verify GitHub CLI authentication
gh auth status

# Create a public repo, set 'origin', and push main in one command
gh repo create microservices-remote-repo --public --source=. --remote=origin --push

# Or create a private repo
gh repo create microservices-remote-repo --private --source=. --remote=origin --push
```

#### Option B: Connect an existing GitHub repository manually

```powershell
git remote add origin https://github.com/Priyansh9506/microservices-remote-repo.git
git remote -v
git push -u origin main
```

### 5. Checking & Changing Remote URLs

```powershell
# List all configured remotes and their fetch/push URLs
git remote -v

# Print only the URL for 'origin'
git remote get-url origin

# Change an existing remote URL (e.g., renamed repo or switching HTTPS/SSH)
git remote set-url origin https://github.com/Priyansh9506/new-repo-name.git

# Add a second remote (e.g., upstream or backup)
git remote add upstream https://github.com/<OTHER_OWNER>/microservices-remote-repo.git

# Remove a remote
git remote remove upstream
```

### 6. Pushing Different Targets & Syncing (`push`, `pull`, `fetch`, `clone`)

#### Pushing in Different Situations

```powershell
# 1. Push the current tracked branch (e.g., main)
git push

# 2. Push main explicitly to origin
git push origin main

# 3. Push a new feature branch and set upstream tracking (-u)
git push -u origin feature/basic-python

# 4. Push all local branches at once (main + feature branches)
git push --all origin

# 5. Push to a different remote (when multiple remotes exist)
git push <remote-name> main

# 6. Push a local branch to a differently named remote branch
git push origin feature/basic-python:new-branch-name

# 7. Push release tags
git push --tags

# 8. Safely force-push after amending/rebasing an unshared feature branch
git push --force-with-lease
```

#### Pulling, Fetching & Cloning

```powershell
# Fetch and merge remote changes into current branch
git pull

# Pull without creating extra merge commits (rebase local commits on top)
git pull --rebase

# Download remote changes without modifying local files
git fetch origin

# Clone a repository to a local machine
git clone https://github.com/Priyansh9506/microservices-remote-repo.git
```

### 7. Branching, Merging & Pull Requests

```powershell
# List local and remote branches
git branch -a

# Create and switch to a new feature/lab branch
git switch -c feature/basic-python

# Switch back to main and fast-forward merge (when no extra commits on main)
git switch main
git merge feature/basic-python

# Merge while keeping an explicit merge commit in history (great for lab demos)
git merge --no-ff feature/basic-python -m "Merge branch 'feature/basic-python' into main"

# Delete a merged local branch
git branch -d feature/basic-python

# Force-delete an unmerged local branch
git branch -D feature/basic-python

# Delete a branch on GitHub
git push origin --delete feature/basic-python

# Push a branch and open a Pull Request with GitHub CLI
git push -u origin feature/basic-python
gh pr create --fill
gh pr list
```

### 8. Managing Collaborators via GitHub CLI (`gh api`)

```powershell
# Invite a collaborator with write (push) access
gh api -X PUT repos/Priyansh9506/microservices-remote-repo/collaborators/<USERNAME> -f permission=push

# List pending invitations
gh api repos/Priyansh9506/microservices-remote-repo/invitations

# List current collaborators
gh api repos/Priyansh9506/microservices-remote-repo/collaborators --jq '.[].login'

# Remove a collaborator
gh api -X DELETE repos/Priyansh9506/microservices-remote-repo/collaborators/<USERNAME>
```

Available permission levels: `pull` (read), `triage`, `push` (read/write), `maintain`, `admin`.

### 9. Inspecting Diffs, Undoing Mistakes & Common Situations

```powershell
# See unstaged changes
git diff

# See staged changes before committing
git diff --cached

# Discard uncommitted changes in a file
git restore <file>

# Add a forgotten file or fix the message of the last unpushed commit
git add .gitignore
git commit --amend -m "Updated commit message"

# Temporarily shelve uncommitted work to switch branches cleanly
git stash
git stash pop

# Safely undo a pushed commit by creating a new revert commit
git revert <commit-hash>

# Resolve a merge conflict:
# 1. Edit conflicted files to keep desired code (remove <<<<<<<, =======, >>>>>>>)
# 2. Stage resolved files and finish the merge commit
git add <resolved-file>
git commit
```
