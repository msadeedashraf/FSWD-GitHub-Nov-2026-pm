# Lab 06 — Control what Git tracks with .gitignore

## Scenario

You are developing JobZila. Your project contains source code, local settings, dependencies, logs and temporary files. You want to publish only the files needed by other developers, without uploading credentials or generated content.

**Outcome:** Students can ignore specific files, extensions and directories, verify ignore rules, and stop tracking files already published without deleting their local copies.

## Prerequisites

- Windows PowerShell, Git, VS Code and a GitHub account.
- Complete Lab 01 or Lab 03. Create a separate private practice repository named `lab06-gitignore` and open its local root in VS Code.
- Use dummy data only. Never create real credentials for this exercise.

## Step 1 — Create a realistic project

From the repository root, run:

``` powershell
New-Item -ItemType Directory -Force src, logs, node_modules, dist, temp, .vscode | Out-Null
Set-Content src/app.js 'console.log("JobZila");'
Set-Content .env 'API_KEY=DEMO_ONLY'
Set-Content .env.local 'API_KEY=DEMO_ONLY'
Set-Content .env.example 'API_KEY=YOUR_KEY_HERE'
Set-Content passwords.txt 'DEMO_ONLY'
Set-Content logs/app.log 'Example log'
Set-Content debug.log 'Example debug log'
Set-Content node_modules/dependency.js '// Generated dependency'
Set-Content dist/bundle.js '// Generated build'
Set-Content temp/draft.txt 'Temporary draft'
Set-Content scratch.tmp 'Temporary file'
Set-Content .vscode/settings.json '{}'
git status --short --untracked-files=all
```

Notice that Git can see the new files, including files that should remain local. Do not stage them yet.

## Step 2 — Create .gitignore

In VS Code Explorer, create a file named exactly `.gitignore` at the repository root (not `.gitignore.txt`). Paste the following rules and save it:

``` gitignore
# Local secrets
.env
.env.*
!.env.example
passwords.txt

# Dependencies and generated output
node_modules/
dist/
build/

# Logs and temporary files
*.log
*.tmp
/temp/

# Personal editor settings
.vscode/
```

Alternatively, create the file in PowerShell using `New-Item -ItemType File .gitignore` if it does not exist, then edit it in VS Code. If a .gitignore already exists, append appropriate rules rather than overwriting it.

## Step 3 — Understand the patterns

| Pattern              | Meaning                                                   |
|----------------------|-----------------------------------------------------------|
| `passwords.txt`      | Ignore files or directories with this name at any depth   |
| `*.log`              | Ignore names ending in .log at any depth                  |
| `*.tmp`              | Ignore temporary files by extension                       |
| `node_modules/`      | Ignore directories named node_modules at any depth        |
| `/temp/`             | Ignore only the temp directory at the repository root     |
| `/config/local.json` | Ignore this specific path relative to the root            |
| `**/cache/`          | Ignore cache directories at any depth                     |
| `.env.*`             | Ignore names such as .env.local and .env.production       |
| `!.env.example`      | Re-include the safe example file after the preceding rule |
| `# comment`          | Explain rules without affecting matching                  |

Rules are generally evaluated in order, with the last matching rule winning at the same precedence level. A negation cannot re-include a file when its parent directory is excluded; keep the parent visible and ignore its contents instead. Use forward slashes in patterns, even on Windows.

Do not blindly ignore all JSON, ZIP or image files: some may be required project assets. For Node.js, normally commit package.json and the package lockfile, not node_modules.

## Step 4 — Verify before staging

``` powershell
git status --short --untracked-files=all
git status --short --ignored
git check-ignore -v .env logs/app.log node_modules/dependency.js
git check-ignore -v .env.example
```

`!!` in short status indicates ignored files or directories. `git check-ignore -v` identifies the rule and source file; a displayed negated rule (starting with `!`) means the path is re-included. The example environment file should remain eligible for tracking.

## Step 5 — Commit and publish only the intended files

``` powershell
git add .gitignore src/ .env.example
git diff --cached --name-only
git diff --cached
git commit -m "Add source code and ignore local files"
git push
```

Refresh GitHub. The new tracked files should be `.gitignore`, `.env.example` and `src/app.js`. Any pre-existing repository files remain. Ignored files remain on your computer. Git does not track empty directories.

Once rules are correct, `git add .` also respects them for untracked files. Always review staged changes before committing.

## Step 6 — Fix a file already tracked by Git

Simulate a harmless mistake using a new file not yet covered by the rules:

``` powershell
Set-Content local-settings.json '{"theme":"dark"}'
git add local-settings.json
git commit -m "Add demo local settings"
git push
Add-Content .gitignore 'local-settings.json'
git ls-files -- local-settings.json
```

The file is still tracked even after adding the rule. Stop tracking it without deleting the local copy:

``` powershell
git rm --cached -- local-settings.json
git add .gitignore
git status
git commit -m "Keep local settings out of Git"
git push
Test-Path local-settings.json
```

Expected: `True` locally, but the file disappears from the current GitHub branch. Its earlier committed version remains in history.

## Step 7 — Fix an already tracked folder

Create a harmless demo folder and publish it before adding an ignore rule:

``` powershell
New-Item -ItemType Directory -Force cache | Out-Null
Set-Content cache/demo.txt 'Generated cache'
git add cache/
git commit -m "Add demo cache"
git push
Add-Content .gitignore 'cache/'
git rm -r --cached -- cache/
git add .gitignore
git status
git commit -m "Stop tracking generated cache"
git push
Test-Path cache/demo.txt
```

Expected: `True`. The folder stays local but is removed from the current remote tree. Other clones may lose their previously tracked copies when they pull the deletion, so coordinate changes on shared projects.

## Step 8 — VS Code Source Control workflow

1.  Create or edit `.gitignore` in Explorer and save.
2.  Open Source Control (`Ctrl+Shift+G`). Untracked ignored files should no longer appear in Changes.
3.  Stage the intended source files and `.gitignore` using the `+` icon.
4.  Review the staged changes, enter a commit message, commit and push.
5.  For already tracked files, use the integrated terminal with `git rm --cached` or `git rm -r --cached` as above, then review and commit in Source Control.

## Step 9 — Shared versus personal ignore rules

- `.gitignore`: commit it so all developers share project rules.
- `.git/info/exclude`: local-only rules for this repository; not committed.
- Global excludes: personal rules across repositories. Check an existing configuration with `git config --global --get core.excludesFile`. If needed, create a personal ignore file and configure it with `git config --global core.excludesFile "$HOME/.gitignore_global"` (do not overwrite an existing configuration without reviewing it).

All these rules apply to untracked files, not files already tracked.

## Troubleshooting

| Problem                               | Solution                                                                                            |
|---------------------------------------|-----------------------------------------------------------------------------------------------------|
| Ignored file still appears in changes | Check `git ls-files -- PATH`; it may already be tracked                                             |
| Rule does not match                   | Run `git check-ignore -v -- PATH`                                                                   |
| Tracked file needs rule diagnosis     | Run `git check-ignore -v --no-index -- PATH`                                                        |
| .gitignore is not working             | Verify filename, location, pattern and later exceptions                                             |
| Accidentally staged an untracked file | Use `git rm --cached -- PATH` if it is newly staged; then add the ignore rule                       |
| Need to include a safe ignored file   | Prefer an explicit exception; `git add -f -- PATH` bypasses ignore rules and must be used carefully |

**Security warning:** .gitignore is not a security boundary. If real credentials were committed or pushed, revoke or rotate them immediately, notify the appropriate owner, and arrange history cleanup if required. Deleting a file or making the repository private does not erase prior exposure. Never force-push as a routine fix.

## Student challenge

Create `reports/january.pdf`, `reports/summary.txt`, `debug.log`, `backup.zip`, `src/config.example.json` and `src/config.local.json` using harmless sample files. Add rules to ignore PDF reports, logs, ZIP backups and the local config, but keep the summary and example config. Verify using `git status --ignored` and `git check-ignore -v`. Stage, inspect, commit and push only the intended files. Explain why an already tracked file needs a different procedure.

## Key takeaway

Git pushes commits, not every file on your disk. Define ignore rules before staging, review what will be committed, and use `git rm --cached` when an already tracked file must remain local.
