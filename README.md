# Microservices Lab (`microservices-remote-repo`)

Practical repository for **B.Tech Sem 6 — Microservices Lab**, containing lab exercises along with a quick-reference guide for Git and GitHub CLI (`gh`) commands used in lab practicals.

---

## Repository Structure

```text
microservices-remote-repo/
├── .gitignore          # Ignored OS, IDE, environment, log, and temp files
├── README.md           # Project overview & Git/GitHub practical guide
└── lab-1/
    └── app.py          # Lab 1 starter Python script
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

### 5. Syncing Changes (`push`, `pull`, `fetch`, `clone`)

```powershell
# Push local commits to GitHub
git push

# Fetch and merge remote changes into current branch
git pull

# Download remote changes without merging
git fetch origin

# Clone a repository to a local machine
git clone https://github.com/Priyansh9506/microservices-remote-repo.git
```

### 6. Branching, Merging & Pull Requests

```powershell
# List branches
git branch -a

# Create and switch to a new feature/lab branch
git switch -c feature/lab-2

# Switch back to main and merge the branch
git switch main
git merge feature/lab-2

# Delete a merged local branch
git branch -d feature/lab-2

# Push a branch and open a Pull Request with GitHub CLI
git push -u origin feature/lab-2
gh pr create --fill
gh pr list
```

### 7. Managing Collaborators via GitHub CLI (`gh api`)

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

### 8. Inspecting Diffs & Undoing Mistakes

```powershell
# See unstaged changes
git diff

# See staged changes before committing
git diff --cached

# Discard uncommitted changes in a file
git restore <file>

# Safely undo a pushed commit by creating a new revert commit
git revert <commit-hash>
```
