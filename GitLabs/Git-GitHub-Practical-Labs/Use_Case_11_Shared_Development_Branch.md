# Use Case 11 — Multiple developers sharing one branch

**Prerequisites:** Git, GitHub, VS Code, and completed preceding labs. Use a disposable classroom repository. Replace example usernames and URLs. CLI and GUI are alternatives. Verify the active branch and a clean working tree before switching or merging. Save and close any merge-message editor. If a conflict occurs, stop and ask the instructor; do not force push. If a local branch already exists, use `git switch NAME` rather than creating it again.

## Business scenario
Three developers must build one combined version, not separate assignments. What happens when they commit simultaneously?

![Shared branch model](/Assets/use-case-11-1.png)

## Real-world implementation

**Example:** Two developers jointly prototype a new dashboard over two days. Both publish to `feature/dashboard-prototype`, coordinate changes and synchronize frequently. One developer integrates updates from main for the pair.

### When this model is applicable
- Pair programming across separate computers or tightly coordinated work on a single feature.
- Short-lived prototypes and hackathons with a small trusted team.
- Temporary integration branches used to combine work before testing.

### When this model is not applicable
- Many developers are implementing unrelated features concurrently: use separate feature branches and pull requests.
- Unfinished or unreviewed changes must not affect other developers.
- Production or release branches require controlled changes and auditability.
- Independent student assignments must remain separate.

**Advantages:** Quick sharing, one common working version, centralized distribution of main updates. **Risks:** Frequent push rejection, conflicts, exposure to unfinished work and harder review of individual changes.

**Production recommendation:** Keep shared working branches short-lived and coordinate pushes. Never force-push to resolve a rejected normal push. A shared integration branch can instead receive reviewed pull requests from individual feature branches.

## Instructor preparation
Reuse the same repository. Create development from current main:
```bash
git switch main
git pull --ff-only
git switch -c development
git push -u origin development
git switch main
```
GUI: switch main, Pull, Create New Branch, Publish Branch, switch back.

## Students connect
```bash
git fetch origin
git branch -a
git switch --track origin/development
git branch -vv
```
GUI: Fetch, select origin/development. Each developer has their own local files but tracks the same remote branch.

## Simultaneous development
Alex creates `faq.html`: `<h1>FAQ</h1><p>Browse jobs to apply.</p>`

Sarah creates `locations.html`: `<h1>Locations</h1><p>Toronto, Hamilton, Ottawa</p>`

John creates `testimonials.html`: `<h1>Testimonials</h1><p>JobZila helped me find a job.</p>`

Each stages and commits their own file, but **nobody pushes yet**.
```bash
# Alex
git add faq.html
git commit -m "Create FAQ page"
# Sarah (on her computer)
git add locations.html
git commit -m "Create Locations page"
# John (on his computer)
git add testimonials.html
git commit -m "Create Testimonials page"
```
GUI: stage and commit only. Do not select Sync Changes.

## Discover push rejection
Alex runs `git push` first. Sarah then runs `git push` and should receive a non-fast-forward rejection. This is NOT a merge conflict: their commits touch different files.

![Diverging commit histories](/Assets/use-case-11-2.png)


Why was Sarah's push rejected?
GitHub already contains Alex's commit. Sarah's local branch does not include that commit.

Git refuses the normal push because it would replace the remote branch history with a history that does not include Alex's contribution.

This is called a non-fast-forward push rejection.

It is not a merge conflict. No two developers have modified the same file.

Resolve the push rejection

Sarah discovers incoming changes

Sarah resolves:
```bash
git fetch origin
git log --oneline HEAD..origin/development
git log --oneline origin/development..HEAD   
git merge origin/development
git status
git push
```

GUI: Fetch, inspect graph, Git: Merge Branch → origin/development (or terminal), Push. Verify both pages.

John integrates both contributions:
```bash
git fetch origin
git merge origin/development
git push
```
Alex and Sarah then run `git pull --ff-only`. All three should have all three files. If a push is rejected again, fetch and integrate again. Never force push.

## Instructor update and integration lead
Instructor runs `git switch main` and `git pull --ff-only`, creates `privacy.html` with `<h1>Privacy Policy</h1><p>We respect user privacy.</p>` and publishes:
```bash
git add privacy.html
git commit -m "Introduce privacy policy"
git push origin main
```
Alex, acting as integration lead:
```bash
git switch development
git pull --ff-only
git fetch origin
git merge origin/main
git push
```

![All developers now receive the Privacy Policy page.](/Assets/use-case-11-3.png)

Sarah and John run `git pull --ff-only`. GUI: Pull after the lead has pushed. Everyone now receives the update without individually merging main.

Independent challenge: Alex creates careers.html, Sarah partners.html, John support.html. Coordinate pushes and synchronize. Verify main does not contain these files.

Daily workflow: pull before work; stage and commit; fetch, merge remote development, push. Shared branches suit tightly coordinated work, not unrestricted large-team development.



## Expected Final Result

| File              | main | development | Alex | Sarah | John |
| ----------------- | ---- | ----------- | ---- | ----- | ---- |
| index.html        | ✓    | ✓           | ✓    | ✓     | ✓    |
| jobs.html         | ✓    | ✓           | ✓    | ✓     | ✓    |
| faq.html          | —    | ✓           | ✓    | ✓     | ✓    |
| locations.html    | —    | ✓           | ✓    | ✓     | ✓    |
| testimonials.html | —    | ✓           | ✓    | ✓     | ✓    |
| privacy.html      | ✓    | ✓           | ✓    | ✓     | ✓    |

---

## Introduce a Daily Developer Workflow

Explain that employees should synchronize their local repositories 
with the remote repository before starting new work.

### Beginning of the Day

```bash
git status
git pull --ff-only
```

### During the Day

```bash
git add .
git commit -m "Implement assigned functionality"
```

### Before Publishing

```bash
git fetch origin
git merge origin/development
git push
```

If another developer publishes changes between the fetch and push, 
the push may be rejected again. The developer must repeat the 
synchronization process.

> [!NOTE]
> If `git pull --ff-only` fails because the local and remote 
> branches have diverged, fetch and merge the remote changes 
> before proceeding.

> [!WARNING]
> Never use force push as a shortcut to resolve this situation.
> Force-pushing to a shared branch can overwrite commits published
> by other developers.

---

## Independent Assignment

Assign three new files:

| Developer | Assignment      |
| --------- | --------------- |
| Alex      | `careers.html`  |
| Sarah     | `partners.html` |
| John      | `support.html`  |

### Student Responsibilities

Students must independently:

- Synchronize their local repositories.
- Create their assigned HTML files.
- Stage and commit their changes.
- Publish their commits to the shared development branch.
- Handle any push rejections.
- Resolve merge conflicts, if any occur.
- Synchronize their local repositories again.
- Verify that all three newly created files are available locally.

> [!IMPORTANT]
> The instructor should not dictate the order of pushes this time.
> Students must independently manage the synchronization process,
> just as developers would in a real-world working environment.

### Knowledge Checkpoint

- Why can two developers have different commits on branches 
  with the same name?
- Why does Git reject certain pushes?
- Is a push rejection the same as a merge conflict?
- Why does fetching not immediately change working files?
- Why can one integration lead distribute updates from `main`?
- What could happen if somebody force-pushes to a shared branch?

---

### Professional Application

This workflow is applicable in the following real-world scenarios:

- Pair programming.
- Small development teams.
- Temporary integration branches.
- Rapidly developed prototypes.
- Collaborative classroom projects.

This approach is less suitable for:

- Large development teams.
- Projects requiring mandatory code reviews.
- Production-critical applications.
- Projects requiring strict branch protection.
- Teams requiring independent feature development and testing.

In these scenarios, individual feature branches and pull requests
are generally preferred over direct collaboration on a shared
development branch.

---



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
