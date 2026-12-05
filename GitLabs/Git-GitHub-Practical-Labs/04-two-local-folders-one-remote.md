# Lab 04 --- Two local locations, one GitHub repository

## Scenario

A developer works in two locations. Both must publish to the same remote without overwriting each other's work. A second scenario imports an existing external project as a subfolder.

**Starting point:** Completed Lab 01. **Outcome:** Both locations share the remote history.

## Prerequisites

-   Windows PowerShell, Git, VS Code and a GitHub account.
-   Run `git --version`. Configure your commit identity if needed: `git config --global user.name "Your Name"` and `git config --global user.email "YOUR_EMAIL"`.
-   Replace `YOUR_USERNAME` with your GitHub username. Use your own practice repositories. Authenticate when prompted; commit identity is not authentication.
-   Before staging, exclude secrets, `.env`, dependencies and generated files using `.gitignore`. Never publish credentials.

## Part A --- Two working copies (recommended)

### Step 1 --- Clone at another location

``` powershell
New-Item -ItemType Directory -Force D:\OtherLocation
cd D:\OtherLocation
git clone https://github.com/YOUR_USERNAME/lab01-website.git
cd lab01-website
git remote -v
```

### Step 2 --- Publish from location B

``` powershell
Set-Content second-location.html '<h1>Location B</h1>'
git add second-location.html
git commit -m "Add page from location B"
git push
```

### Step 3 --- Synchronize location A

``` powershell
cd D:\Projects\lab01-website
git pull --ff-only
Get-ChildItem
Set-Content first-location.html '<h1>Location A</h1>'
git add first-location.html
git commit -m "Add page from location A"
git push
```

Return to location B and run `git pull --ff-only`. Both copies now contain both pages. If histories diverge, inspect `git status` and `git log --oneline --graph --all`; merge with `git pull --no-rebase` and resolve conflicts if necessary. Never force-push to fix ordinary divergence.

## Part B --- Adopt remote history in a separate existing local folder

Suppose `D:\ImportWorkspace\jobzila` already contains an ordinary project folder. We want `jobzila/` on GitHub, not its contents at the root. The parent `ImportWorkspace` must not contain unrelated files or be inside another Git repository. Back up the project first.

### Step 1 --- Initialize the parent, not the project

``` powershell
cd D:\ImportWorkspace
Test-Path .\jobzila\.git
git init
git status
```

The test must return False. If True, preserve the nested history by backing up its `.git` outside the parent before proceeding, or use Part A and copy only project files. This exercise assumes the parent has no commits.

### Step 2 --- Connect and inspect remote

``` powershell
git remote add origin https://github.com/YOUR_USERNAME/lab01-website.git
git fetch origin
git ls-tree --name-only origin/main
```

Stop if the remote already contains `jobzila` or another path that conflicts with local files. Fetch does not change working files.

### Step 3 --- Adopt the remote history

``` powershell
git switch -c main --track origin/main
git status
```

This checks out remote files alongside the untracked project. It requires no existing local commits and no conflicting paths. Do not force checkout if Git refuses.

### Step 4 --- Publish the folder

``` powershell
git add jobzila/
git diff --cached --stat
git commit -m "Add JobZila project folder"
git push
```

Expected tree: existing remote files plus `jobzila/` and its tracked contents. No unrelated history merge needed.

## If both folders already have independent commits

The safest routine import is to clone the remote separately and copy the project into it without nested `.git`, then stage, commit and push. If deliberately combining both histories, `git pull origin main --allow-unrelated-histories --no-rebase` can merge them, but it merges root paths and may cause conflicts; it does not automatically wrap files in a folder. Use only when that is intended.

## VS Code alternative

Use Git: Clone for Part A. For Part B use the terminal for fetch and branch setup, then Source Control for staging, committing and pushing.

## Troubleshooting

-   Embedded repository warning: do not commit the gitlink; remove the staged reference with `git rm --cached -f jobzila` if staged, and preserve nested metadata outside the parent before staging files again.
-   `fetch first`: remote history is ahead or unrelated. Inspect and integrate it.

## Student challenge

Add a project folder from a third location, then synchronize both earlier copies. Verify the remote still contains the original files.
