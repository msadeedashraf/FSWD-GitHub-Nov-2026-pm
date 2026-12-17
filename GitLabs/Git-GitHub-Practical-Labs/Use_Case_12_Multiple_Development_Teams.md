# Use Case 12 — Multiple Development Teams with Dedicated Branches

**One repository · Multiple teams · Multiple shared branches**

**Duration:** 60–90 minutes. **Prerequisites:** Use Cases 10 and 11, Git, GitHub, VS Code, accepted collaborator invitations and permission to push. Continue with the disposable `jobzila-collaboration` repository. CLI and GUI are alternative paths, not consecutive operations. Before switching or merging, check `git status` and commit or safely set aside unfinished work. If a merge editor opens, save and close the message. If a conflict occurs, stop and consult the instructor; never force push. If a local branch already exists, switch to it instead of creating it again.

## 12.1 — Business scenario

JobZila Technologies is growing. Six developers are divided into three departments. Each department needs to collaborate internally without immediately introducing unfinished work into other departments. The instructor maintains the stable application and acts as central integration lead.

| Department | Employees | Responsibility |
|---|---|---|
| Frontend | Alex, Sarah | User interface |
| Backend | John, David | Application logic |
| Database | Emma, Sam | Data management |

![Team branch hierarchy](/Assets/use-case-12-1.png)

**Business problem:** How can a company coordinate multiple teams, distribute common application updates and eventually combine their contributions into a single application?

**Learning objectives:** Create team branches from development, track remote branches, synchronize shared work, distribute updates through team leads, integrate completed modules and explain why main remains unchanged.

## Real-world implementation

**Example:** A company is integrating a new reporting subsystem involving UI, API and database changes. Temporary team integration branches allow each group to assemble its component while a central integration lead coordinates cross-team testing.

### When this model is applicable
- A substantial subsystem or coordinated release needs a temporary integration area.
- Several developers within each team must combine interdependent work before cross-team integration.
- A staged integration exercise requires clear team-lead responsibilities.

### When this model is not applicable
- Small projects where short-lived feature branches and a single integration branch are sufficient.
- Teams need to deploy independently: consider separately deployable services and repositories where architecture warrants it.
- Teams plan to keep departmental branches isolated for months: divergence and integration costs can become severe.
- Departmental branches are being used as security boundaries: branches do not enforce confidentiality or access isolation.

**Advantages:** Coordinated integration, clear responsibilities, temporary isolation of subsystem changes. **Risks:** Delayed feedback, cross-team incompatibilities, duplicate merge work and complex histories.

**Production recommendation:** Prefer frequent integration, short-lived feature branches, automated integration tests and reviewed pull requests. Use team integration branches only when the coordination benefit outweighs the added complexity. This lab illustrates a possible hierarchy, not a universal enterprise standard.

## 12.2 — Instructor prepares the repository

### Step 1 — Establish team branches

Continue using the repository from Use Case 11. Create all team branches from the latest development branch so each team starts with the same combined application.

**Git CLI**

```bash
git switch development
git pull --ff-only
git branch team/frontend
git branch team/backend
git branch team/database
git push origin team/frontend
git push origin team/backend
git push origin team/database
```

**VS Code Source Control**

1. Switch to development using the bottom-left branch selector.
2. Pull the latest changes from Source Control → three-dot menu → Pull (use the terminal for explicit fast-forward-only behavior).
3. Create `team/frontend` using Create New Branch.
4. Select Publish Branch.
5. Switch back to development before creating and publishing `team/backend`.
6. Return to development again and create and publish `team/database`.

### Step 2 — Verify repository structure

Open GitHub's branch selector and verify:

```text
main
development
student/alex
student/sarah
student/john
team/frontend
team/backend
team/database
```

The student branches from Use Case 10 remain available for reference. They are not merged into this exercise.

### Step 3 — Establish responsibilities

| Role | Person | Responsibility |
|---|---|---|
| Repository administrator | Instructor | Maintain main |
| Integration lead | Instructor | Maintain development |
| Frontend lead | Alex | Maintain frontend branch |
| Backend lead | John | Maintain backend branch |
| Database lead | Emma | Maintain database branch |
| Team members | Sarah, David, Sam | Develop and synchronize team work |

Invite any new students through GitHub Settings → Collaborators / Manage access. These roles are organizational conventions, not automatically enforced permissions.

## 12.3 — Students connect to their team branches

### Step 4 — Fetch available branches

New students accept their invitation and clone the instructor repository first:

```bash
git clone INSTRUCTOR_REPOSITORY_URL
cd jobzila-collaboration
code .
```

Existing students open their existing clone. Everyone executes:

```bash
git fetch origin
git branch -a
```

### Step 5 — Select the assigned team

Frontend team only:

```bash
git switch --track origin/team/frontend
```

Backend team only:

```bash
git switch --track origin/team/backend
```

Database team only:

```bash
git switch --track origin/team/database
```

Everyone verifies:

```bash
git branch --show-current
git branch -vv
```

**VS Code:** Open Source Control, select Fetch, click the branch selector and choose the assigned remote branch. Confirm the active branch in the status bar. Each developer has a separate local repository, even when two developers track the same remote branch.

## 12.4 — Teams begin development

The objective is Git collaboration, not a production-ready MERN application. Create the folders and files using VS Code Explorer (New Folder / New File).

### Frontend team

**Alex — `frontend/dashboard.html`**

```html
<h1>JobZila Dashboard</h1>
<p>Welcome to your career dashboard.</p>
```

**Sarah — `frontend/dashboard.css`**

```css
.dashboard {
    background-color: #f4f4f4;
    padding: 20px;
    border-radius: 10px;
}
```

### Backend team

**John — `backend/jobs.js`**

```javascript
const jobs = [
    { id: 1, title: "Software Developer" },
    { id: 2, title: "Data Analyst" },
    { id: 3, title: "Project Manager" }
];

console.log(jobs);
```

**David — `backend/users.js`**

```javascript
const users = [
    { id: 1, name: "Alex" },
    { id: 2, name: "Sarah" }
];

console.log(users);
```

### Database team

**Emma — `database/jobs.sql`**

```sql
CREATE TABLE jobs (
    id INT PRIMARY KEY,
    title VARCHAR(100),
    company VARCHAR(100)
);
```

**Sam — `database/users.sql`**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

### Step 6 — Commit and synchronize team contributions

Each team lead commits and pushes first. The other member commits their own file, fetches and merges the shared branch before pushing. Work in parallel across teams, but coordinate the order within each team.

**Alex — frontend lead**

```bash
git add frontend/dashboard.html
git commit -m "Create frontend dashboard"
git push
```

**Sarah — team member** (after Alex pushes)

```bash
git add frontend/dashboard.css
git commit -m "Create dashboard styling"
git fetch origin
git merge origin/team/frontend
git push
```

**Alex synchronizes again:**

```bash
git pull --ff-only
```

**John — backend lead**

```bash
git add backend/jobs.js
git commit -m "Create jobs sample"
git push
```

**David — team member** (after John pushes)

```bash
git add backend/users.js
git commit -m "Create users sample"
git fetch origin
git merge origin/team/backend
git push
```

**John synchronizes again:**

```bash
git pull --ff-only
```

**Emma — database lead**

```bash
git add database/jobs.sql
git commit -m "Create jobs table"
git push
```

**Sam — team member** (after Emma pushes)

```bash
git add database/users.sql
git commit -m "Create users table"
git fetch origin
git merge origin/team/database
git push
```

**Emma synchronizes again:**

```bash
git pull --ff-only
```

**VS Code:** Stage only the assigned file using `+`, enter the commit message, click Commit. The lead pushes first. The member selects Fetch, then Git: Merge Branch in the Command Palette and selects the corresponding remote branch if offered; otherwise use the integrated terminal. Push and ask the lead to Pull. Use the terminal for explicit `--ff-only` behavior.

If another developer pushes between fetch and push, fetch and merge again. This reinforces Use Case 11.

## 12.5 — Verify team isolation

Inspect each branch on GitHub using the branch selector.

| Branch | New files expected |
|---|---|
| development | None of the new team files |
| team/frontend | frontend/dashboard.html, frontend/dashboard.css |
| team/backend | backend/jobs.js, backend/users.js |
| team/database | database/jobs.sql, database/users.sql |

All branches retain the original development files. Ask students whether the frontend team automatically sees backend files. No: those changes have not been integrated. They may still browse other branches if repository permissions allow it.

## 12.6 — Distribute a company-wide update

### Step 7 — Instructor introduces a new requirement

The company requires a common application configuration. On the instructor's computer, switch to main and synchronize **before creating the file**:

```bash
git switch main
git pull --ff-only
```

Create `config.json`:

```json
{
    "application": "JobZila",
    "version": "2.0.0",
    "environment": "development",
    "company": "JobZila Technologies"
}
```

Publish:

```bash
git add config.json
git commit -m "Introduce shared application configuration"
git push origin main
```

**VS Code:** Switch to main, Pull, create the file, stage, commit and Push. Do not put secrets into this configuration.

### Step 8 — Integration lead updates development

```bash
git switch development
git pull --ff-only
git fetch origin
git merge origin/main
git push
```

At this point config.json exists on main and development, but not yet on the team branches. Ask students to verify this on GitHub.

### Step 9 — Team leads receive the update

**Alex — frontend lead**

```bash
git switch team/frontend
git pull --ff-only
git fetch origin
git merge origin/development
git push
```

**John — backend lead**

```bash
git switch team/backend
git pull --ff-only
git fetch origin
git merge origin/development
git push
```

**Emma — database lead**

```bash
git switch team/database
git pull --ff-only
git fetch origin
git merge origin/development
git push
```

### Step 10 — Team members synchronize

Sarah, David and Sam execute on their respective team branches:

```bash
git pull --ff-only
```

Everyone should now have config.json and their previous work.

**VS Code workflow for integration and team leads:** Select the destination branch, Pull, Fetch, select Git: Merge Branch from the Command Palette, choose the appropriate remote source branch (`origin/main` or `origin/development`) if offered, otherwise merge in the terminal. Verify config.json and Push. Members use Pull on their assigned branches.

## 12.7 — Understand the flow of updates

![Company-wide update simulator](/Assets/use-case-12-2.png)
```mermaid
flowchart TD
    A[main: config.json] --> B[development: integration lead]
    B --> C[team/frontend: Alex]
    B --> D[team/backend: John]
    B --> E[team/database: Emma]
    C --> F[Sarah pulls]
    D --> G[David pulls]
    E --> H[Sam pulls]
```

| Checkpoint | main | development | Frontend | Backend | Database |
|---|---|---|---|---|---|
| Instructor pushes | Yes | No | No | No | No |
| Integration lead merges and pushes | Yes | Yes | No | No | No |
| Alex merges and pushes | Yes | Yes | Yes | No | No |
| John merges and pushes | Yes | Yes | Yes | Yes | No |
| Emma merges and pushes | Yes | Yes | Yes | Yes | Yes |

These are remote branch states. Local team members receive the update only after pulling. Pause after each operation and ask students to predict which branches contain the file.

## 12.8 — Combine completed team contributions

So far updates flowed from the instructor toward developers. Now reverse the direction: assemble the completed modules on development. Ask teams to stop pushing temporarily while the integration lead assembles the snapshot.

![Integration direction](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA6QAAAGsCAYAAADKc2qZAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjgsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvwVt1zgAAAAlwSFlzAAAT/gAAE/4BB5Q5hAAAoIRJREFUeJzs3XdYFNf6B/DvsvQuTRAVEQsiCBakSLdXjN2Um3pN79UkvxSTe5Pcm56YbpKbZokasFeaIogKIopYASvSe2fP7w+yIytdwaF8P8/Dk3im7Duzs2fmnTNzjkIIIUBERERERER0m2nJHQARERERERH1TkxIiYiIiIiISBZMSImIiIiIiEgWTEiJiIiIiIhIFkxIiYiIiIiISBZMSImIiIiIiEgWTEiJiIiIiIhIFkxIiYiIiIiISBZMSImIiIiIiEgWTEiJiIiIiIhIFkxIiYiIiIiISBZMSImIiIiIiEgWTEjptissLMTKlSsxd+5cDB48GKamptDT00Pfvn3h7++Pl19+GYmJiXKH2SVERUVBoVBAoVAgKipK7nBum6CgICgUCtx3331yh0Ld1H333QeFQoFBgwbJHQpRu/38889S3d9TvfXWWz1+G4mobZiQ0m310UcfwdHREU888QTCw8ORnp6OkpISVFdXIzs7G/v378d//vMfjB07FkFBQTh58qTcIfd46guCt956S+5QOow6oQ0KCpI7FKIOMWjQIN6kuQkZGRlSHffzzz/LHQ5Rl8ebeSQHJqR0W9TW1mLJkiV44YUXUFhYCFNTU7z44ouIjIxEZmYm8vLycPLkSfz++++YP38+tLS0EB0djZ07d8odOhERERERdRJtuQOg3uHll1/G2rVrAQB+fn7YuHEjrK2tNeaxsLCAs7Mz7rzzTqSmpuKf//ynHKESEREREdFtwoSUOt3Bgwfx8ccfAwCGDRuGnTt3wtDQsMVlXFxcEBUVhfT09NsRIhERERERyYCP7FKne//996X///zzz1tNRtV0dHQwbNiwJqddu3YNy5cvh4eHB8zMzKCvrw8HBwfceeediI6ObnG9N74zGRYWhilTpsDGxgZGRkZwc3PDJ598gpqaGmmZ4uJivPfee3B3d4eJiQnMzMwQEhKCPXv2NPs5N3bYcOnSJTz99NMYMmQIDAwMYGVlhRkzZmDHjh1t2h8tKS8vx6efforg4GDY2NhAV1cX1tbWmDJlCv73v/+hrq6u0TLq9yzV3n77bSne1t4r3b17N+666y4MGjQIBgYGMDExwahRo/DKK6/g2rVrrcZ77Ngx3H333ejXrx/09PTQv39/LF26FIcOHbrpfQBc3+fqYyA6OrrRNjX3XmlaWhqefPJJjBw5UjqmBg8ejAceeADJycktfm5aWho++ugjTJkyBfb29tDV1YWRkRGGDRuGBx54AEeOHGlx+RvfeT169CjuvvtuDBgwQIrj6aefRnZ2trSMEAK//vorAgMDYW1tDUNDQ3h4eOCrr76CSqVq+05rYOjQoVAoFHj88cebnP7www9L+/Hll19ucp677roLCoUC48ePb3J6cXEx/v3vf8PLywsWFhbQ09ODvb097rjjDoSHh7cY343vUe7evRvz5s1D//79oaOjAw8PjzZvK1BfHymVSigUCixYsACVlZVtXvbGDseqqqrw4YcfwsvLC5aWllAoFPj00081lqmtrcWqVaswffp02NnZQVdXF5aWlvD398fnn3+OqqqqRp+jfp8rMzMTAPC///2v0THd8L3StnYU09p8N9YB69atw7Rp02BnZwelUom5c+c2uR/q6urw9ddfw9vbG+bm5jA0NISrqytWrFiBsrKyZuOpq6vDqlWrMGXKFNja2kJXVxdmZmZwcnJCSEgI3n33XZw6darFbbrRoEGD4OjoKP37/vvvb7Tvmnqv9FaO0bYqLS3F22+/DVdXVxgaGsLCwgK+vr747rvv2vX7vXTpEl555RWMGTMGffr0gZ6eHgYMGIAlS5YgJiamyWUCAwOhUCgwatSoVte/c+dOaV+FhYU1Oc+hQ4fw0EMPYdiwYTA2NoaRkRGcnZ3xxBNP4Pz5823eluZER0fjzjvvhIODA/T19WFmZgYPDw8sX768xfNNw46hMjIyUFhYiNdeew0uLi4wMjJCnz59EBQUhNWrVze7jhvfQRZC4KeffoK/vz8sLS1hamoKT09P/PjjjxBCSMtdu3YNr776KkaMGAEjIyNYWFhg9uzZrZ4LgJurJ9RurCPj4+OxePFi2NvbQ09PD/369cNdd92FEydONLu//ve//wEAMjMzG/1e+F4pdRpB1InKysqEjo6OACAGDRokVCrVLa9z69atwsTERABo9m/ZsmWitra2yeXV87z55pviiSeeaHYdc+bMEbW1tSIjI0OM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)

### Step 11 — Integration lead receives frontend work

```bash
git switch development
git pull --ff-only
git fetch origin
git merge origin/team/frontend
```

Verify that the frontend folder exists and contains both files.

### Step 12 — Integrate backend work

```bash
git merge origin/team/backend
```

Verify that the backend folder exists and frontend remains present.

### Step 13 — Integrate database work

```bash
git merge origin/team/database
```

Verify that all three folders exist.

### Step 14 — Publish the combined application

```bash
git status
git log --oneline --graph --all
git push
```

**VS Code:** Switch to development, Pull and Fetch. Use Git: Merge Branch to merge each remote team branch separately (or use the terminal). Inspect Explorer and Source Control Graph after each merge. Push only after verifying all modules. This exercise combines source files, not a tested or deployed application.

## 12.9 — Verify the integrated application

Expected development structure:

```text
jobzila-collaboration/
├── README.md
├── index.html
├── style.css
├── jobs.html
├── company.html
├── faq.html
├── locations.html
├── testimonials.html
├── privacy.html
├── config.json
├── frontend/
│   ├── dashboard.html
│   └── dashboard.css
├── backend/
│   ├── jobs.js
│   └── users.js
└── database/
    ├── jobs.sql
    └── users.sql
```

`company.html` is present only if the optional Use Case 10 instructor assignment was completed. Additional Use Case 11 challenge files may also be present.

### Step 15 — Compare all branches

| Component | main | development | Frontend | Backend | Database |
|---|---|---|---|---|---|
| Base application | Yes | Yes | Yes | Yes | Yes |
| Shared configuration | Yes | Yes | Yes | Yes | Yes |
| Frontend module | No | Yes | Yes | No | No |
| Backend module | No | Yes | No | Yes | No |
| Database module | No | Yes | No | No | Yes |

The main branch does not yet contain the departmental work. We have assembled the next version on development but have not released it to main.

## 12.10 — Teams receive the integrated application

Each team lead now merges development back into their respective team branch. For example, Alex executes:

```bash
git switch team/frontend
git pull --ff-only
git fetch origin
git merge origin/development
git push
```

Sarah executes `git pull --ff-only` on team/frontend. John and Emma repeat the lead workflow on team/backend and team/database; David and Sam pull their respective branches. In VS Code use the same Fetch, Merge Branch and Push workflow from Step 9.

All teams should now see all three modules. Ask students to verify that main still has none of the team modules. This enables cross-team application integration without releasing unfinished work.

## 12.11 — Independent team assignment

| Team | New responsibility |
|---|---|
| Frontend | Create a login interface |
| Backend | Create mock authentication logic (not production authentication) |
| Database | Create a user roles table |
| Instructor | Publish a common security policy |
| Integration lead | Assemble completed work |

Students must organize themselves, synchronize branches, receive instructor updates, publish contributions and integrate completed modules. The instructor observes without providing commands unless necessary.

### Knowledge checkpoint

1. Why create team branches from development rather than main?
2. What is the responsibility of the integration lead?
3. How do instructor updates reach every employee?
4. How does completed team work return to development?
5. Why is main still unchanged?
6. What problems arise if departmental branches remain isolated for months?
7. Does a team branch prevent other teams from reading or modifying it?

### Instructor verification checklist

- [ ] All six students track the correct team branch.
- [ ] Each team contains both members' contributions.
- [ ] The shared configuration reaches all teams without losing work.
- [ ] Development contains all six module files after integration.
- [ ] Main remains free of departmental work.
- [ ] All teams receive the combined modules after the final synchronization.
- [ ] Students can explain when to use and when to avoid this collaboration model.

## Command reference

| Command | Purpose |
|---|---|
| `git branch -a` | Discover local and remote-tracking branches |
| `git branch -vv` | Inspect tracking relationships |
| `git switch --track origin/NAME` | Create a local branch tracking an existing remote branch |
| `git fetch origin` | Download updates without merging |
| `git pull --ff-only` | Synchronize without creating a merge commit |
| `git merge origin/development` | Integrate development into the current branch |
| `git push` | Publish local commits |
| `git log --oneline --graph --all` | Inspect branch history |

**Teaching note:** Direct merges and separate files are deliberate choices to expose Git mechanics before pull requests and conflict resolution. This workflow is not a universal production standard. The code snippets are illustrative, and the lab has not been tested against a live classroom repository. VS Code menus and GitHub permissions may vary.
