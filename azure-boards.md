# Azure Boards — Work Item & Sprint Management

This document outlines the project management setup using Azure Boards with the Agile process template.

---

## Process Template

This project uses the **Agile** process template in Azure Boards.

Work item hierarchy:
```
Epic
 └── Feature
      └── User Story
           ├── Task
           └── Bug
```

---

## Work Item Types

### 🟣 Epic
High-level business goals or major feature areas. Spans multiple sprints.

**Examples:**
- User Authentication System
- Dashboard & Reporting
- Admin Management Portal
- API Integration Layer

**Fields to fill:**
- Title
- Description (business value)
- Priority
- Target Sprint (estimated)
- Assigned Team

---

### 🔵 Feature
A functional capability that delivers value within an Epic. Typically completed in 1–2 sprints.

**Examples:**
- Login & Registration flow
- Password reset via email
- Role-based access control
- Export to CSV/PDF

**Fields to fill:**
- Title
- Parent Epic
- Acceptance Criteria
- Story Points (effort estimate)
- Assigned To

---

### 🟢 User Story
A specific piece of functionality written from the user's perspective.

**Format:**
```
As a [user type], I want to [action] so that [benefit].
```

**Example:**
```
As a registered user, I want to reset my password via email
so that I can regain access to my account if I forget my credentials.
```

**Fields to fill:**
- Title
- Parent Feature
- Acceptance Criteria
- Story Points (Fibonacci: 1, 2, 3, 5, 8, 13)
- Priority (1 = Critical, 4 = Low)
- Sprint
- Assigned To

---

### 🟡 Task
A concrete unit of development work tied to a User Story. Should be completable in a day or less.

**Examples:**
- Create `AccountController.cs` with `ForgotPassword` action
- Design password reset email template
- Write unit tests for password reset service
- Update API docs

**Fields to fill:**
- Title
- Parent User Story
- Estimated Hours
- Remaining Hours
- Assigned To
- Activity (Development / Testing / Design / Documentation)

---

### 🔴 Bug
A defect found during testing or production. Tracked similarly to User Stories.

**Fields to fill:**
- Title
- Steps to Reproduce
- Expected vs. Actual Behavior
- Severity (1 = Critical, 4 = Low)
- Priority
- Sprint
- Assigned To
- Found In Build

---

## Sprint Structure

### Recommended Sprint Cadence

- **Sprint Length:** 2 weeks
- **Sprint Start:** Monday
- **Sprint End:** Friday (end of second week)

### Sprint Ceremonies

| Ceremony | When | Duration | Purpose |
|---|---|---|---|
| Sprint Planning | Day 1 (Monday) | 2–4 hours | Select & break down backlog items |
| Daily Standup | Every day | 15 min | Sync on progress, blockers |
| Sprint Review | Last day (Friday) | 1–2 hours | Demo to stakeholders |
| Sprint Retrospective | Last day (Friday) | 1 hour | Team improvement discussion |
| Backlog Refinement | Mid-sprint | 1 hour | Groom next sprint items |

---

## Board Setup

### Columns (Kanban Board)

```
New → Active → Resolved → Closed
```

For User Stories & Bugs on the sprint board:

```
To Do → In Progress → In Review → Done
```

### Column WIP Limits (Recommended)

| Column | WIP Limit |
|---|---|
| In Progress | 3 per developer |
| In Review | 5 per team |

---

## Linking Work Items to GitHub

Azure Boards integrates directly with GitHub to link commits, PRs, and branches to work items.

### Setup

1. In Azure DevOps → **Project Settings → GitHub Connections**
2. Connect your GitHub organization
3. Select the repository

### Usage in Git

Reference work items in commit messages and PR titles:

```bash
# Commit message — links commit to work item #42
git commit -m "Add password reset endpoint AB#42"

# Branch naming convention
git checkout -b feature/42-password-reset

# PR title
"feat: implement password reset flow (AB#42)"
```

When the PR is merged, the work item automatically moves to **Resolved**.

---

## Queries & Dashboards

### Recommended Saved Queries

| Query | Purpose |
|---|---|
| My Active Items | All tasks/stories assigned to me, status = Active |
| Sprint Backlog | All items in current sprint |
| Bugs This Sprint | All bugs in current sprint by severity |
| Unassigned Items | Backlog items with no assignee |
| Blocked Items | Items tagged with `Blocked` |

### Dashboard Widgets

Add these widgets to the team dashboard:

- **Sprint Burndown** — tracks remaining work vs. time
- **Velocity Chart** — story points completed per sprint
- **Cumulative Flow Diagram** — spot bottlenecks
- **Work Item Chart** — bugs by severity
- **Build History** — latest pipeline status

---

## Tags Convention

Use consistent tags on work items:

| Tag | Meaning |
|---|---|
| `blocked` | Work item is blocked by a dependency |
| `tech-debt` | Technical improvement, not user-facing |
| `security` | Security-related work item |
| `performance` | Performance improvement |
| `bug-critical` | Production-impacting bug |
| `needs-design` | Waiting on UX/design input |

---

## Definition of Done (DoD)

A User Story is **Done** when:

- [ ] Code is written and peer-reviewed (PR approved)
- [ ] Unit tests written and passing (coverage ≥ 80%)
- [ ] Pipeline passes all stages (Build + Test)
- [ ] Feature tested in Staging environment
- [ ] Acceptance criteria verified by team
- [ ] Documentation updated (if applicable)
- [ ] Work item moved to **Closed** in Azure Boards

---

## Notifications

Configure notifications in Azure DevOps → Profile → Notifications:

| Event | Notify |
|---|---|
| Work item assigned to me | Immediately |
| PR review requested | Immediately |
| Build failed | Immediately |
| Sprint starts | 1 day before |
| Work item commented | Immediately |
