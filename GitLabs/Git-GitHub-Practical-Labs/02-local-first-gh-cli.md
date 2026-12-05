# Lab 02 --- Local first: publish using GitHub CLI

## Scenario

You have a local website and want to create its GitHub repository without using the GitHub website to create it.

**Starting point:** Local project only. **Outcome:** Private GitHub repository with upstream configured.

## Prerequisites

-   Windows PowerShell, Git, VS Code and a GitHub account.
-   Run `git --version`. Configure your commit identity if needed: `git config --global user.name "Your Name"` and `git config --global user.email "YOUR_EMAIL"`.
-   Replace `YOUR_USERNAME` with your GitHub username. Use your own practice repositories. Authenticate when prompted; commit identity is not authentication.
-   Before staging, exclude secrets, `.env`, dependencies and generated files using `.gitignore`. Never publish credentials.

## Step 1 --- Install and authenticate GitHub CLI

``` powershell
winget install --id GitHub.cli -e
```

Reopen PowerShell if necessary.

``` powershell
gh --version
gh auth login --hostname github.com --git-protocol https --with-token
```

The last command reads a token from standard input. For a terminal-only workflow, use an existing appropriately scoped GitHub token supplied securely via stdin; do not paste it into a command or commit it. A classic token generally needs `repo`, `read:org`, and `gist` scopes for this login method. If you do not already have a token, use `gh auth login` and follow its interactive authentication flow, which may require a browser. Repository creation itself remains entirely CLI-based.

``` powershell
gh auth status
gh auth setup-git
```

Confirm the intended account is active.

## Step 2 --- Create and initialize the local project

``` powershell
cd D:\Projects
mkdir lab02-website
cd lab02-website
git init -b main
Set-Content index.html '<h1>CLI Website</h1>'
git add index.html
git commit -m "Initial website"
```

Create the workspace first if needed. `git init -b main` initializes Git and names the initial branch.

## Step 3 --- Create the remote and publish in one command

``` powershell
gh repo create lab02-website --private --source=. --remote=origin --push
```

`--source=.` uses the current local repository; `--remote=origin` configures its remote; `--push` publishes commits. The name must not already exist under the authenticated account.

## Step 4 --- Verify

``` powershell
git remote -v
git branch -vv
git status
gh repo view
```

If tracking is missing, run `git push -u origin main`.

## Step 5 --- Continue development

``` powershell
Set-Content about.html '<h1>About</h1>'
git add about.html
git commit -m "Add about page"
git push
```

Do not run `gh repo create` again for routine updates.

## VS Code alternative

Use the integrated terminal for `gh` authentication and repository creation. For later updates use Source Control to stage, commit and push.

## Troubleshooting

-   `gh` not recognized: reopen terminal after installation.
-   Authentication failure: check `gh auth status` and repository permissions.
-   Remote already exists: inspect `git remote -v`; do not blindly add another origin.

## Student challenge

Publish a second independent project under a unique name using only terminal commands after authentication.
