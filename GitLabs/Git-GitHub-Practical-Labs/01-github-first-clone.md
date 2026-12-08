# Lab 01 --- GitHub first: clone and develop

## Scenario

Your team creates a repository online before development begins. You need a local working copy named `lab01-website`.

**Starting point:** No local project folder. **Outcome:** GitHub and a local folder share one history.

## Prerequisites

-   Windows PowerShell, Git, VS Code and a GitHub account.
-   Intsall git if needed `winget install --id Git.Git -e`
-   Run `git --version`. Configure your commit identity if needed: `git config --global user.name "Your Name"` and `git config --global user.email "YOUR_EMAIL"`.
-   Replace `YOUR_USERNAME` with your GitHub username. Use your own practice repositories. Authenticate when prompted; commit identity is not authentication.
-   Before staging, exclude secrets, `.env`, dependencies and generated files using `.gitignore`. Never publish credentials.

## Step 1 --- Create the repository online

Visit https://github.com/new. Name it `lab01-website`, choose Private for practice, select Add a README, and create it. Copy its HTTPS URL.

## Step 2 --- Clone into your workspace

``` powershell
cd D:\Projects
git clone https://github.com/YOUR_USERNAME/lab01-website.git
cd lab01-website
git remote -v
git status
```

Create `D:\Projects` first if it does not exist. Clone creates the named folder and configures `origin` and tracking automatically.

## Step 3 --- Create a file and folder

``` powershell
Set-Content index.html '<h1>My Website</h1>'
New-Item -ItemType Directory pages
Set-Content pages/about.html '<h1>About Us</h1>'
git status
```

Git tracks files, not empty folders.

## Step 4 --- Stage, commit and push

``` powershell
git add index.html pages/
git diff --cached
git commit -m "Add website and about page"
git push
```

Refresh GitHub and confirm both files appear.

## Step 5 --- Repeat the development cycle

``` powershell
git pull --ff-only
Add-Content index.html '<p>Welcome!</p>'
git add index.html
git commit -m "Add welcome message"
git push
```

Pull before starting work when your working tree is clean. A commit is local until pushed.

## VS Code alternative

Open the cloned folder. Create files in Explorer, open Source Control (Ctrl+Shift+G), stage with +, enter a message, Commit, then Push. Use Pull before editing when others have changed the repository.

## Troubleshooting

-   Destination already exists: clone into a new empty directory or use a different name.
-   Push rejected: fetch and inspect incoming changes; integrate them before pushing. Do not force-push.

## Student challenge

Add a `pages/contact.html` file, commit and push it. Show `git log --oneline` and the GitHub file tree.
