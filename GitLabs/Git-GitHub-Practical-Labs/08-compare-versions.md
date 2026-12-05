# Lab 08 — Comparing Files, Folders and Historical Versions

## Scenario
A colleague asks what changed between the first JobZila release and the current version. You must identify changes without modifying history. Continue in the repository from Lab 07, on main, with the four lab07 tags and a clean working tree.

```powershell
git status
git log --oneline --decorate
git tag --list 'lab07-*'
```

## 1. Compare unstaged and staged changes

```powershell
Add-Content index.html '<p>Find your next opportunity.</p>'
git diff -- index.html
git add index.html
git diff -- index.html
git diff --cached -- index.html
Add-Content index.html '<p>New jobs every week.</p>'
git diff -- index.html
git diff --cached -- index.html
git diff HEAD -- index.html
```

The first diff shows working tree versus index; after staging it is empty until another edit. The cached diff compares index versus HEAD. `git diff HEAD` compares working tree versus HEAD. Ordinary diff does not show untracked files. In a patch, `-` denotes removed lines, `+` added lines, and `@@` identifies a hunk.

Clean up only this disposable experiment:

```powershell
git restore --staged -- index.html
git restore -- index.html
git status
```

The second restore discards the experimental edits; do not use it on valuable unsaved work.

## 2. Compare two commits

```powershell
git diff lab07-v1 lab07-v2
git diff --stat lab07-v1 lab07-v4
git diff --name-only lab07-v1 lab07-v4
git diff --name-status lab07-v1 lab07-v4
```

Expected name-status: README.md, index.html and pages/contact.html modified; pages/jobs.html added. `A`, `M`, `D` and `R` mean added, modified, deleted and renamed. Rename detection is heuristic; use `-M` to request it explicitly.

## 3. Narrow the comparison to a file or folder

```powershell
git diff lab07-v1 lab07-v4 -- index.html
git diff lab07-v1 lab07-v4 -- pages/
git log --oneline -- pages/contact.html
git log -p -- pages/contact.html
```

The `--` separates revision arguments from paths. The folder comparison includes nested tracked files. For a renamed file, `git log --follow -- path/to/file` can follow its history across renames.

## 4. Inspect historical content without checking it out

```powershell
git show lab07-v1:index.html
git show lab07-v4:index.html
git ls-tree -r --name-only lab07-v1
git ls-tree -r --name-only lab07-v4
git show lab07-v3
```

`git show REV:path` prints the historical file. `git show REV` displays commit metadata and patch. `git ls-tree` lists the snapshot's tracked paths. None changes your working files.

## 5. Observe deletion and rename differences

Create a disposable branch so main remains ready for Lab 09:

```powershell
git switch -c lab08-diff-demo
git mv pages/jobs.html pages/opportunities.html
git rm pages/contact.html
git diff --cached -M --name-status
git commit -m "demo: rename listings and remove contact page"
git diff -M --name-status lab07-v4 HEAD
git switch main
```

Expected: a rename (typically R100 for identical content) and deletion. This branch is an experiment, not a feature to merge. Keep it local.

## 6. Compare visually

In VS Code Source Control, edit a file and select it under Changes to open a side-by-side diff; stage it to inspect Staged Changes. Undo only your experiment afterward. If Source Control Graph or Timeline is available, select a historical commit or file revision to inspect changes. UI labels vary by version; the CLI commands above work without extensions.

On GitHub, select a commit from history to view its patch. If you pushed the tags, open the repository comparison page using `https://github.com/OWNER/REPO/compare/lab07-v1...lab07-v4` with your actual owner and repo. GitHub's three-dot comparison uses the merge base; for these linear checkpoints it matches the endpoint comparison.

## Command reference

| Question | Command |
|---|---|
| What did I edit but not stage? | git diff |
| What will the next commit contain? | git diff --cached |
| What changed since HEAD? | git diff HEAD |
| What changed between versions? | git diff OLD NEW |
| Which files changed? | git diff --name-status OLD NEW |
| What did a file contain? | git show REV:path |

## Student exercise
Identify the commit that added support contact information, compare only pages/ between v2 and v4, and explain why a README change is absent. Compare v4 to v1 and explain why the signs reverse. Finish on main with a clean working tree and HEAD at lab07-v4.
