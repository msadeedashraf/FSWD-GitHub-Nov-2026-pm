# Use Case 10 — Working on an assigned branch

**Prerequisites:** Git, GitHub, VS Code, and completed preceding labs. Use a disposable classroom repository. Replace example usernames and URLs. CLI and GUI are alternatives. Verify the active branch and a clean working tree before switching or merging. Save and close any merge-message editor. If a conflict occurs, stop and ask the instructor; do not force push. If a local branch already exists, use `git switch NAME` rather than creating it again.

## Business scenario
The instructor maintains stable code while three junior developers independently build features. How can they receive new instructor commits without losing their own work?

![Individual branch model](/Assets/use-case-10-1.png)

## Real-world implementation

**Example:** A software company assigns a junior developer a feature branch for a new search page. The lead maintains main and the developer periodically merges the latest main into the feature branch. The completed feature is normally submitted through a pull request.

### When this model is applicable
- Independent features, bug fixes, experiments or short-lived assignments within a trusted internal team.
- Instructor-led labs where students need a common starting point and independent work.
- Work that must be reviewed or tested before integration into main.

### When this model is not applicable
- Multiple people need to continuously co-edit one unfinished feature: a coordinated shared feature branch may be more suitable.
- Contributors should not have write access to the original repository: use forks where permitted.
- Confidential independent assessments: use private assignment repositories rather than branches visible to collaborators.
- Permanent employee branches that accumulate unrelated features: prefer short-lived task-based branches such as `feature/job-search`.

**Advantages:** Independent commits, isolated unfinished work, clear review scope. **Risks:** Stale branches, delayed integration, accidental writes to other branches. Branch names are not permissions.

**Production recommendation:** Protect main where supported, require review and automated checks, and delete feature branches after integration. Instructor-created personal branches are a classroom simplification.

## Instructor preparation
1. Create a private GitHub repository `jobzila-collaboration`, initialize with README, default branch `main`.
2. Clone and open it:
```bash
git clone YOUR_REPOSITORY_URL
cd jobzila-collaboration
code .
```
3. Create `index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>JobZila</title>
<link rel="stylesheet" href="style.css"></head>
<body><h1>Welcome to JobZila</h1><p>Your career starts here.</p></body>
</html>
```
Create `style.css`:
```css
body { font-family: Arial, sans-serif; background: #f4f4f4; padding: 30px; }
h1 { color: darkgreen; }
```
Publish:
```bash
git add index.html style.css
git commit -m "Create initial JobZila application"
git push origin main
```
VS Code: Source Control (Ctrl+Shift+G), stage files (+), enter message, Commit, Push.

4. Create and publish branches from main:
```bash
git switch main
git pull --ff-only
git branch student/alex
git branch student/sarah
git branch student/john
git push origin student/alex
git push origin student/sarah
git push origin student/john
```
GUI: click branch selector, Create New Branch, name it, Publish Branch; switch back to main before creating each next branch. Alternatively use GitHub branch dropdown and create each from main.
5. GitHub Settings → Collaborators/Manage access → Add people. Invite students and have them accept. Branch names do not restrict permissions.

## Student onboarding
Clone the instructor repository (or VS Code Command Palette → Git: Clone).
```bash
git clone INSTRUCTOR_REPOSITORY_URL
cd jobzila-collaboration
code .
git branch
git branch -a
```
Alex connects to the assigned branch (Sarah and John substitute their names):
```bash
git switch --track origin/student/alex
git branch -vv
```
GUI: bottom-left branch selector → origin/student/alex. Verify active branch. If the local branch already exists, use `git switch student/alex` instead.

| Reference | Meaning |
|---|---|
| main | Local main |
| origin/main | Local remote-tracking reference |
| student/alex | Local student branch |
| origin/student/alex | Remote-tracking reference for student branch |
| origin | Remote repository name |

## Independent development
Alex creates `about.html`: `<h1>About JobZila</h1><p>Connecting employers and talent.</p>`

Sarah creates `contact.html`: `<h1>Contact JobZila</h1><p>Email: contact@example.com</p>`

John creates `services.html`: `<h1>Our Services</h1><ul><li>Job Search</li><li>Career Guidance</li></ul>`

Alex (others substitute their file and message):
```bash
git branch --show-current
git add about.html
git commit -m "Create About Us page"
git push
```
GUI: verify branch, stage, commit, push. On GitHub compare main and student branch.

Experiment: switch to main, observe assigned file disappears, switch back and observe it returns.
```bash
git switch main
git switch student/alex
```
## Instructor releases an update
Switch to main BEFORE creating `jobs.html` (`git switch main`, then `git pull --ff-only`):
```html
<h1>Available Jobs</h1>
<ul><li>Software Developer</li><li>Data Analyst</li><li>Project Manager</li></ul>
```
```bash
git add jobs.html
git commit -m "Introduce job listings"
git push origin main
```
Student: predict whether the file appears. Try `git pull` on the assigned branch. It should report already up to date if nobody changed that branch. Pull integrates the configured upstream, not main.

![New files appear in student's branch](/Assets/use-case-10-2.png)

```bash
git fetch origin
git log --oneline HEAD..origin/main
git diff HEAD...origin/main
```
Fetch updates references, not working files. Now integrate:
```bash
git status
git branch --show-current
git merge origin/main
git log --oneline --graph --all
git push
```
GUI: Source Control → Fetch; inspect Source Control Graph; Command Palette → Git: Merge Branch → origin/main if offered; otherwise terminal. Push after verifying both files.

| File | main | Alex | Sarah | John |
|---|---|---|---|---|
| jobs.html | Yes | Yes | Yes | Yes |
| about.html | No | Yes | No | No |
| contact.html | No | No | Yes | No |
| services.html | No | No | No | Yes |

Independent challenge: instructor publishes `company.html` on main; students receive it, preserve their work and push. Explain why main is unaffected by merging into a student branch.

# Command reference

| CLI | VS Code / purpose |
|---|---|
| git branch -a | Branch selector; list branches |
| git branch -vv | Terminal; tracking details |
| git switch NAME | Branch selector |
| git switch -c NAME | Create New Branch |
| git switch --track origin/NAME | Select remote branch |
| git fetch origin | Source Control → Fetch |
| git pull --ff-only | Terminal for explicit fast-forward-only behavior |
| git merge origin/main | Git: Merge Branch or terminal |
| git push | Source Control → Push |
| git push -u origin NAME | Publish Branch |
| git log --oneline --graph --all | Source Control Graph / terminal |
| git status | Source Control / terminal |


## Instructor verification

- [ ] Students can explain when to use and avoid this collaboration model.
- [ ] Students verify the active branch and tracking relationship.
- [ ] Students preserve existing contributions and verify the final files on GitHub.

These exercises have not been tested against a live classroom repository. VS Code menus and GitHub permissions may vary.
