# Lab 09 — Restore Earlier Versions and Revert Commits

## Scenario
JobZila has a regression. You need to recover working content without losing other developers' work. Continue from Lab 08 on main, clean, at lab07-v4. Use this practice repository only. Never run destructive commands on valuable changes without a backup.

```powershell
git status
git log --oneline --decorate -5
```

## 1. Undo an uncommitted edit

```powershell
Add-Content index.html '<p>Accidental edit</p>'
git diff -- index.html
git restore -- index.html
git status
```

Restore replaces unstaged content with the index version. The accidental edit is discarded; Git may not be able to recover it.

## 2. Unstage without losing the edit

```powershell
Add-Content index.html '<p>Experimental banner</p>'
git add index.html
git restore --staged -- index.html
git diff -- index.html
```

The edit still exists. To discard this particular experiment:

```powershell
git restore -- index.html
```

## 3. Restore one file from a chosen historical commit

The support contact information added in v3 needs to be removed while keeping all other improvements.

```powershell
git show lab07-v2:pages/contact.html
git restore --source=lab07-v2 -- pages/contact.html
git diff -- pages/contact.html
git add pages/contact.html
git commit -m "fix: restore earlier contact page content"
```

This creates a new commit containing the earlier file version. It does not move main backwards. The jobs page and README changes remain intact.

## 4. Recover a deleted file

```powershell
Remove-Item pages/jobs.html
git status
git restore -- pages/jobs.html
git status
```

For a deletion already committed, use `git restore --source=lab07-v4 -- pages/jobs.html`, stage the recovered file and commit. This works because the file exists in that historical snapshot.

## 5. Restore an entire folder

Practice on a separate branch:

```powershell
git switch -c lab09-folder-demo
git restore --source=lab07-v1 -- pages/
git status
git diff -- pages/
git add -A -- pages/
git commit -m "demo: restore pages folder to first version"
git switch main
```

The jobs page did not exist in v1, so restoring the tracked folder removes it on this demo branch. Untracked files are not generally removed by restore. Review the scope carefully before staging. Do not merge this branch.

## 6. Explore an older complete project version

```powershell
git switch --detach lab07-v1
git log -1 --oneline
Get-ChildItem pages
git switch main
```

Detached HEAD lets you inspect the old snapshot without moving main. If you need to develop from it, create a branch instead: `git switch -c experiment-v1 lab07-v1`. Return to main afterward. Start with a clean tree; untracked files can remain visible.

## 7. Revert an already published commit safely

Suppose a newly introduced banner is faulty. Simulate the change:

```powershell
Add-Content index.html '<p>Incorrect promotion</p>'
git add index.html
git commit -m "feat: introduce promotional banner"
git tag lab09-bad-banner
```

If origin is configured and main tracks it, publish this practice commit with `git push`. Then undo it:

```powershell
git revert --no-edit lab09-bad-banner
git log --oneline -4
git status
```

If connected, run `git push` again. Both the original commit and the inverse commit remain in history. If a revert conflicts, resolve files, stage them and run `git revert --continue`, or cancel with `git revert --abort`. Reverting a merge commit requires additional decisions and is outside this lab.

## 8. Restore the entire tracked project to a selected version without rewriting history

Use another disposable branch:

```powershell
git switch -c lab09-snapshot-demo
git restore --source=lab07-v2 --staged --worktree -- .
git diff --cached --stat
git commit -m "demo: restore tracked project snapshot to v2"
git diff lab07-v2 HEAD
git switch main
```

Run from the repository root. The final diff on the demo branch should be empty. This changes tracked files and can remove tracked paths absent in the target snapshot; it does not clean unrelated untracked files. The new commit preserves earlier history.

## 9. Understand reset — local unpublished commits only

On a disposable branch:

```powershell
git switch -c lab09-reset-demo
Add-Content README.md 'Temporary local note'
git add README.md
git commit -m "demo: temporary local note"
git reset --soft HEAD~1
git status
git reset HEAD -- README.md
git restore -- README.md
git switch main
```

Soft reset moves the branch pointer but retains staged changes. Mixed reset (the default when resetting a branch to a commit) also resets the index while keeping working files. The path-specific reset above only unstages README.md. Hard reset also overwrites tracked working content and can destroy uncommitted work; it is intentionally not executed. Never reset shared history and force-push as a routine recovery method.

## 10. VS Code and GitHub

In VS Code Source Control, use Unstage Changes to retain edits or Discard Changes only when you intend to lose them. Use the integrated terminal for restoring historical files and reverting commits; review the resulting diff in Source Control. On GitHub verify the revert appears as a new commit and the earlier commit remains visible.

## Recovery decision table

| Situation | Preferred command |
|---|---|
| Unstage a file | git restore --staged -- FILE |
| Discard unstaged edit | git restore -- FILE |
| Recover historical file | git restore --source=REV -- FILE |
| Inspect old version | git switch --detach REV |
| Undo shared commit | git revert REV |
| Undo unpublished commit but retain staged work | git reset --soft HEAD~1 |

## Student exercise
Restore index.html from v1 on a new branch, inspect the diff, and commit. Explain why reverting a feature commit is different from restoring a file snapshot. Return to main. Verify clean status and show the original banner commit and its revert in the log. Push main only if you are using the practice remote.
