# Lab 07 — Meaningful Commits and Version History

## Scenario and outcome
You are developing JobZila, a job-search website. Your team needs to know exactly when a feature was introduced and why. Build a small, reproducible project with four checkpoints that will be reused in Labs 08 and 09.

**Prerequisites:** Git, PowerShell, VS Code; GitHub CLI authenticated if publishing via CLI. Use a new practice repository, not your production project. Run each block separately and stop if a command fails.

## 1. Establish a baseline

From a directory outside other Git repositories:

```powershell
mkdir jobzila-history-lab
cd jobzila-history-lab
git init -b main
Set-Content index.html '<h1>JobZila</h1>'
Set-Content README.md '# JobZila practice project'
mkdir pages
Set-Content pages/contact.html '<h1>Contact us</h1>'
git status
git add index.html README.md pages/contact.html
git diff --cached
git commit -m "feat: create JobZila homepage and contact page"
git tag lab07-v1
```

A commit is a local snapshot of staged tracked content, with metadata and a parent history. The tag gives this checkpoint a stable name; it is not a separate copy of the files.

## 2. Implement a complete feature

```powershell
Add-Content index.html '<a href="pages/jobs.html">Browse jobs</a>'
Set-Content pages/jobs.html '<h1>Available jobs</h1>'
git status
git diff
git add index.html pages/jobs.html
git diff --cached
git commit -m "feat: add job listings navigation and page"
git tag lab07-v2
```

Open index.html in a browser and verify the link. In real work, test before committing. Both files belong to one feature, so commit them together.

## 3. Separate unrelated changes

```powershell
Add-Content pages/contact.html '<p>Email: support@example.com</p>'
Add-Content README.md 'Open index.html in a browser to run the site.'
git add pages/contact.html
git diff --cached
git commit -m "feat: add support contact information"
git tag lab07-v3
git status
git add README.md
git commit -m "docs: explain how to launch the website"
git tag lab07-v4
```

Notice that README.md remains modified after the contact commit. Staging lets you decide what belongs in each checkpoint.

## 4. Inspect your history

```powershell
git log --oneline --decorate
git log -4 --format=fuller
git show --stat lab07-v2
git status
```

Record the four commit IDs. `HEAD` identifies the current checkout; `HEAD~1` identifies its first parent. Tags are stable labels; relative references change as new commits are made.

## 5. When and how to commit

Commit after a coherent feature, bug fix, test improvement, documentation change or refactor. Commit before a risky experiment once the current work is coherent. Avoid bundling unrelated work, secrets, generated files or half-finished changes into shared history. Local work-in-progress commits can be useful on a private branch; do not present them as finished work.

| Weak message | Better message |
|---|---|
| update | feat: add job listings navigation |
| fixed | fix: correct broken contact link |
| final final | docs: explain local setup |

Use a short imperative subject describing the change; add a body for motivation or trade-offs when needed. Prefixes such as feat, fix, docs, refactor and test are useful conventions, not Git requirements. For a longer message use `git commit` to open the configured editor, or two `-m` arguments for subject and body.

## 6. Publish the checkpoints

Create a new private repository with a unique name using the authenticated GitHub CLI:

```powershell
gh auth status
gh repo create jobzila-history-lab --private --source=. --remote=origin --push
git push origin tag lab07-v1
git push origin tag lab07-v2
git push origin tag lab07-v3
git push origin tag lab07-v4
```

Alternatively create an empty repository on GitHub and use `git remote add origin YOUR_URL` then `git push -u origin main` and the four tag pushes above. Do not run both setup methods. A commit is local until pushed; tags are not normally pushed by a plain push.

## 7. VS Code and GitHub

Open the project in VS Code. Source Control (Ctrl+Shift+G) shows changes; select a file to inspect its diff, use + to stage selected files, enter a meaningful message, and select Commit. Use Push or Sync Changes after reviewing incoming changes. Inspect the Source Control Graph if available in your version. On GitHub open the repository commit history and select a commit to inspect its files and message.

## Practice and checkpoint
Explain why the contact and README changes were separate. Write three messages for hypothetical fixes. Verify `git status` is clean and `git tag --list 'lab07-*'` shows all four tags. Do not add extra commits yet: Lab 08 uses these exact checkpoints.
