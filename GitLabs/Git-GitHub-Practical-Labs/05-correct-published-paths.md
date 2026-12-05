# Lab 05 --- Correct files published to the wrong path

## Scenario

JobZila was accidentally published at the root of a repository. It should live under `jobzila/`. We want to correct the current tree while preserving history.

**Before:** `index.html`, `styles.css`, `images/` at root. **After:** `jobzila/index.html`, `jobzila/styles.css`, `jobzila/images/`. Preserve unrelated files such as a repository README.

## Prerequisites

-   Windows PowerShell, Git, VS Code and a GitHub account.
-   Run `git --version`. Configure your commit identity if needed: `git config --global user.name "Your Name"` and `git config --global user.email "YOUR_EMAIL"`.
-   Replace `YOUR_USERNAME` with your GitHub username. Use your own practice repositories. Authenticate when prompted; commit identity is not authentication.
-   Before staging, exclude secrets, `.env`, dependencies and generated files using `.gitignore`. Never publish credentials.

## Step 1 --- Prepare a practice repository

Create an empty private repository named `lab05-jobzila` using Lab 03. In its local folder create `index.html`, `styles.css`, and `images/placeholder.txt`, then add, commit and push them. Alternatively use an existing practice repository with these paths. Ensure the working tree is clean.

``` powershell
git status
git pull --ff-only
git ls-files
```

## Method A --- Move tracked files (preferred when no destination copies exist)

``` powershell
mkdir jobzila
git mv index.html jobzila/
git mv styles.css jobzila/
git mv images jobzila/
git status
git diff --cached --stat
git commit -m "Move JobZila into project folder"
git push
```

`git mv` moves and stages files. Git may detect renames based on content similarity. Refresh GitHub and verify the old paths disappeared.

## Method B --- Remove old paths and add an existing corrected folder

Use this instead of Method A when a complete `jobzila/` folder already exists locally. Start from the original incorrect remote state, or use a separate practice repository. Verify the new folder contains all intended files and no nested `.git`. Compare old and new copies before removing anything.

``` powershell
git status
git rm index.html styles.css
git rm -r images
git add jobzila/
git diff --cached --stat
git status
git commit -m "Replace root files with JobZila folder"
git push
```

`git rm` deletes tracked working files and stages deletion. `git rm --cached` only removes tracking, leaving working files. Do not remove unrelated files. Review the staged changes for unexpected deletions or secrets before committing.

## Real JobZila example

For the full project, the root files may include `contact_us.html`, `index.html`, `job_listing.html`, `job_search.html`, `privacy.html`, `styles.css`, `terms.html`, and `images/`. Move or remove only verified JobZila paths. Keep root `README.md` unless it belongs exclusively to JobZila.

## VS Code alternative

Move files in Explorer into the intended folder (or delete duplicate root files after verifying copies). Source Control will show additions/deletions or renames. Stage the relevant changes, review, commit and push.

## Troubleshooting and recovery

-   Destination exists: use Method B after comparing copies; do not overwrite blindly.
-   Accidental staged deletion before commit: `git restore --source=HEAD --staged --worktree -- index.html` restores the committed version of that path; it overwrites local changes to that path.
-   Incorrect published commit: use `git revert COMMIT_HASH` to create a corrective commit, then push, resolving conflicts if needed. This reverses the selected commit, not necessarily just one file.
-   Deleting a file from the current tree does not erase it from past commits. If a secret was published, revoke it immediately and follow a dedicated history-cleanup procedure.

## Student challenge

Move a published contact page into `pages/`, then remove an obsolete tracked file in a separate commit. Verify the final GitHub tree and history.
