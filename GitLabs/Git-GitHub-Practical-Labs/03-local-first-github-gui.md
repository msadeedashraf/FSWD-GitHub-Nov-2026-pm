# Lab 03 --- Local first: publish using GitHub GUI

## Scenario

A developer has built a website locally. The team now wants it on GitHub.

**Starting point:** Ordinary local folder. **Outcome:** Existing project published to a new remote.

## Prerequisites

-   Windows PowerShell, Git, VS Code and a GitHub account.
-   Run `git --version`. Configure your commit identity if needed: `git config --global user.name "Your Name"` and `git config --global user.email "YOUR_EMAIL"`.
-   Replace `YOUR_USERNAME` with your GitHub username. Use your own practice repositories. Authenticate when prompted; commit identity is not authentication.
-   Before staging, exclude secrets, `.env`, dependencies and generated files using `.gitignore`. Never publish credentials.

## Step 1 --- Prepare the project

``` powershell
cd D:\Projects
mkdir lab03-website
cd lab03-website
Set-Content index.html '<h1>Local Website</h1>'
git init -b main
git status
git add index.html
git commit -m "Initial project"
```

Create the workspace first if needed. For an existing folder, navigate into it instead of creating it.

## Step 2 --- Create an empty remote

Visit https://github.com/new. Name it `lab03-website`, select Private, and leave README, license and gitignore initialization disabled. Create repository and copy the HTTPS URL. This avoids introducing a second initial history.

## Step 3 --- Connect and push

``` powershell
git remote add origin https://github.com/YOUR_USERNAME/lab03-website.git
git remote -v
git branch -M main
git push -u origin main
```

`origin` is a conventional remote name. `-M main` renames the branch (redundant here because we used `init -b main`). `-u` establishes upstream tracking.

## Step 4 --- Continue development

``` powershell
Set-Content contact.html '<h1>Contact</h1>'
git add contact.html
git commit -m "Add contact page"
git push
```

Refresh GitHub and verify both files.

## VS Code alternative

Open the ordinary folder and use Source Control \> Initialize Repository instead of `git init`. Stage and commit. Create the empty remote on GitHub as above; use the integrated terminal for remote configuration and first push, then Source Control for later updates.

## Troubleshooting

-   `not a git repository`: verify your location and initialize only if appropriate.
-   `remote origin already exists`: inspect `git remote -v`; use `git remote set-url origin URL` only if the destination needs changing.
-   `src refspec main does not match any`: verify a commit exists and check branch name.
-   `fetch first`: remote already has history; fetch and inspect rather than force-pushing. See Lab 04.

## Student challenge

Create an ordinary local folder with two HTML files, publish it, then add a third file in a second commit.
