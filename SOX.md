# Manual CHG & Git Tagging Process for SOX Compliance

**Document Version:** 2.2
**Effective Date:** [TBD]
**Owner:** MIS Team
**Review Cycle:** Annual

---

## 1. Purpose

This document defines the **manual process** for linking Git merges and tags to ServiceNow Change Requests (CHGs) for every production release. It provides SOX-compliant traceability with **minimum tooling effort** — relying on standardized naming conventions, branch protection, and a shared tracking log instead of full automation.

---

## 2. Scope

**In scope:**
- All MIS code repositories deployed to **production**
- All production releases, including hotfixes
- All team members with merge/release permissions

**Out of scope:**
- Dev/test environment deployments
- Documentation-only changes with no code impact

**Assumption:** One repository = one deployable application.

---

## 3. Roles & Responsibilities

| Role | Responsibility |
|------|----------------|
| **Developer** | Creates branch, commits code (signed, personal account), opens PR |
| **Reviewer** | Reviews and approves PR (minimum 1 reviewer, must differ from author) |
| **Release Manager** | Creates CHG in ServiceNow, performs merge, creates Git tag, logs entry |
| **CHG Approver** | Approves CHG in ServiceNow before deployment (must differ from deployer) |
| **MIS Lead** | Monthly review of Release Register for SOX evidence |

---

## 4. Standards & Conventions

### 4.1 Branch Naming

Branches must be named using the associated JIRA ticket ID to ensure traceability from code → ticket → CHG.

**Format:**
```
<type>/<JIRA-ID>-<short-description>
```

**Types:**
| Type | Use For |
|------|---------|
| `feature/` | New functionality |
| `bugfix/` | Non-urgent fixes |
| `hotfix/` | Urgent production fixes |
| `release/` | Release preparation (optional) |

**Examples:**
```
feature/MIS-1234-add-tax-calculation
bugfix/MIS-1256-fix-report-pagination
hotfix/MIS-1289-oracle-timeout-fix
```

**Rules:**
- JIRA ID must be in **uppercase** with the project prefix (e.g., `MIS-`, `IIQ-`, `OPS-`)
- Short description uses **lowercase with hyphens** (no spaces or underscores)
- Keep description under 50 characters
- One JIRA ticket = one branch (don't bundle multiple tickets)

**Traceability Chain:**

```
JIRA Ticket (MIS-1234)
      │
      ▼
Branch (feature/MIS-1234-add-tax-calculation)
      │
      ▼
Pull Request (title includes MIS-1234)
      │
      ▼
Merged to main
      │
      ▼
Included in CHG (CHG0046000)
      │
      ▼
Git Tag (CHG0046000 or v1.12.0-CHG0046000)
      │
      ▼
Production Deployment
```

### 4.2 Pull Request Title Format

PR titles should reference the JIRA ticket to enable automatic linking in JIRA–Git integrations.

```
[MIS-1234] Add tax calculation module
```

### 4.3 Commit Message Format

```
<Subject line — imperative, under 72 characters>

<Optional body explaining what and why>
```

No CHG ID is required in commit messages (CHG is created later, at release time). Including the JIRA ID in the commit subject is encouraged but optional:

```
[MIS-1234] Add tax calculation module
```

### 4.4 Git Tag Naming (Production Releases Only)

Choose **one** format per repository and document the choice in the repo's `README.md`.

#### Option A — CHG Only (Default)

**Format:**
```
CHG<nnnnnnn>
```

**Example:** `CHG0046000`

Use when: the app has no external version consumers, no published release notes, and no dependency on specific versions.

#### Option B — Version + CHG

**Format:**
```
v<MAJOR>.<MINOR>.<PATCH>-CHG<nnnnnnn>
```

**Example:** `v1.12.0-CHG0046000`

Use when: the app publishes release notes with versions, other services pin to specific versions, or semantic versioning is already part of your workflow.

#### Semantic Versioning (SemVer) — Quick Reference

Option B uses **SemVer** rules to increment the version:

| Part | Increment When... | Example |
|------|-------------------|---------|
| **MAJOR** | Breaking / non-backward-compatible changes | `1.12.3` → `2.0.0` |
| **MINOR** | New features, backward-compatible | `1.12.3` → `1.13.0` |
| **PATCH** | Bug fixes only, no API changes | `1.12.3` → `1.12.4` |

When incrementing a left-side number, reset the numbers to its right to zero.

#### What's Captured Automatically

Regardless of which option you choose, the following is already captured and does **not** need to be in the tag name:
- **Deployment date** → Git tag metadata (`git show <tag>`) + ServiceNow CHG
- **Deployer / Approver** → Annotated tag message + Release Register
- **Commit SHA** → Git tag reference
- **JIRA tickets / PRs** → Tag message + Release Register

#### Team Default

```
Default: Option A (CHG<nnnnnnn>)
Override to Option B when: the repo has consumers requiring version pinning
                           or publishes versioned release notes
```

### 4.5 Branch Protection Settings

The `main` branch must have the following protections enabled:

| Setting | Purpose |
|---------|---------|
| **Require pull request before merging** | No direct pushes; all changes go through review |
| **Require approvals (minimum 1)** | Enforces code review |
| **Require signed commits** | Cryptographically ties each commit to a verified user identity |
| **Require linear history** | Blocks merge commits; every change on `main` is a single, atomic commit — simplifies audit trail and rollback |
| **Require status checks to pass** | Build/tests/policy checks must succeed before merge |
| **Block force pushes** | Prevents history rewriting |
| **Block deletions** | Protects the branch from accidental removal |

**Note on Linear History**

With linear history required, only **Squash and merge** or **Rebase and merge** are allowed when merging PRs. This produces a clean, auditable history where:
- Each commit on `main` = one reviewed change
- Each change maps cleanly to one CHG (via the production release tag)
- Rollbacks are straightforward (revert a single commit)

Developers whose PRs fall behind `main` must rebase and force-push to their feature branch:
```bash
git fetch origin
git rebase origin/main
git push --force-with-lease
```

---

## 5. User Account Standards

### 5.1 Allowed
✅ Commits from **personal corporate Git accounts** tied to SSO (e.g., `jane.doe@corp.com`)
✅ **Signed commits** (GPG or SSH signatures) with keys registered to the user's Git provider account

### 5.2 Not Allowed
❌ Commits from service accounts (e.g., `oracle-service-account`, `jenkins-sa`)
❌ Shared/generic accounts
❌ Unsigned commits on protected branches

### 5.3 Service Account Permissions

Service accounts may **read** repositories and **deploy** artifacts but must **never commit code**. If a service account commit is detected:
1. Revert the commit.
2. Resubmit using a personal account.
3. Log the exception in the Release Register "Notes" column.

### 5.4 Developer Signing Setup (One-Time)

```bash
# Configure Git to sign with SSH key
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

# Upload public SSH key as a Signing Key:
# GitHub: Settings → SSH and GPG keys → New SSH key → Key type: Signing Key
```

**Verify setup:**
```bash
git commit --allow-empty -m "Test signing"
git log --show-signature -1
# Should display: "Good signature from <your name>"
```

**Check signature status of commits:**
```bash
git log --pretty="format:%h %G? %an %s"
```
`G` = good signature, `N` = no signature.

---

## 6. Segregation of Duties (SoD)

- **Developer ≠ Sole Reviewer**: PR reviewer must be a different person than the author.
- **Developer ≠ CHG Approver**: CHG approver must not be the primary author of the changes.
- **Small team exception**: If the team has fewer than 3 people, document the SoD compensating control (e.g., MIS Lead reviews all releases monthly).

---

## 7. End-to-End Release Process

### 7.1 Process Flow

```
Development → PR Review → Merge to main → Create CHG → CHG Approval
   → Create Git Tag → Deploy → Update CHG → Log in Release Register → Close CHG
```

### 7.2 Step-by-Step Instructions

#### Step 1 — Development

1. Create a branch from `main` using the JIRA ticket:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/MIS-1234-add-tax-calculation
   ```
2. Configure Git identity (one-time, personal corporate email):
   ```bash
   git config user.email "jane.doe@corp.com"
   git config user.name "Jane Doe"
   ```
3. Commit changes (signing is automatic if configured per Section 5.4):
   ```bash
   git commit -m "[MIS-1234] Add tax calculation module"
   ```
4. Push the branch:
   ```bash
   git push origin feature/MIS-1234-add-tax-calculation
   ```

#### Step 2 — Pull Request & Review

1. Open a PR targeting `main` with a JIRA-prefixed title:
   ```
   [MIS-1234] Add tax calculation module
   ```
2. Assign at least one reviewer (code owner preferred).
3. Reviewer approves → Release Manager merges using **Squash and merge** or **Rebase and merge**.
4. Delete the feature branch after merge.

#### Step 3 — Create the ServiceNow CHG

Before deploying, the Release Manager creates a CHG in ServiceNow with:

| Field | Value |
|-------|-------|
| **Short Description** | `[<Repo>] Production Release` |
| **Type** | Normal / Standard / Emergency |
| **Category** | Software |
| **Configuration Item** | Application CI |
| **Planned Start / End** | Deployment window |
| **Description** | Summary of changes (reference JIRA tickets and PR URLs) |
| **Implementation Plan** | Deployment steps |
| **Backout Plan** | Rollback procedure |
| **Test Plan** | QA sign-off reference |
| **Related JIRA Tickets** | List all JIRA IDs covered by this release |
| **Related PRs** | PR URLs |

**Save the CHG number** (e.g., `CHG0046000`) — required for tagging.

#### Step 4 — CHG Approval

1. Submit CHG for approval.
2. Wait for approver(s) to approve in ServiceNow.
3. **Do not proceed to tagging/deployment until CHG state is Approved and the implementation window is open.**

#### Step 5 — Create the Git Tag

Once CHG is approved and you're inside the implementation window:

```bash
# Checkout main at the exact commit being deployed
git checkout main
git pull origin main

# Create the annotated tag (Option A example)
git tag -a CHG0046000 -m "Production release CHG0046000

Deployer: Jane Doe
Approved by: John Smith

JIRA Tickets:
- MIS-1234: Add tax calculation module
- MIS-1256: Fix report pagination
- MIS-1267: Update reporting layer

PRs Included: #342, #345, #348"

# Push the tag
git push origin CHG0046000
```

For **Option B** (Version + CHG), substitute the tag name:
```bash
git tag -a v1.12.0-CHG0046000 -m "..."
git push origin v1.12.0-CHG0046000
```

**Tag message must include:**
- Deployer name
- CHG approver name
- JIRA tickets included
- PRs included

#### Step 6 — Deploy

1. Deploy the tagged commit to production.
2. Perform smoke tests.
3. Confirm success with stakeholders.

#### Step 7 — Update the CHG in ServiceNow

Add the following as a Work Note or in designated fields on the CHG:

```
Git Repository: https://github.com/corp/<repo>
Git Tag: CHG0046000
Tag URL: https://github.com/corp/<repo>/releases/tag/CHG0046000
Commit SHA: a3f9c2b4e5d6...
Deployer: Jane Doe
Deployment Timestamp: 2026-11-05 14:22 UTC
JIRA Tickets: MIS-1234, MIS-1256, MIS-1267
PRs Included: #342, #345, #348
```

#### Step 8 — Log in Release Register

Add a row to the shared Release Register (Section 8).

#### Step 9 — Close the CHG

1. Set CHG state to **Review** → **Closed - Successful**.
2. Include closure notes referencing the Git tag.

---

## 8. Production Release Register

A single shared spreadsheet serves as the **primary SOX evidence source**.

### 8.1 Location

`[SharePoint/Confluence URL]`

### 8.2 Required Columns

| Column | Description | Example |
|--------|-------------|---------|
| **Deploy Date** | Date of production deployment | 2026-11-05 |
| **Repository** | Repo name | mis-api |
| **CHG ID** | ServiceNow CHG number | CHG0046000 |
| **CHG Link** | Hyperlink to CHG | [link] |
| **Git Tag** | Tag name | CHG0046000 or v1.12.0-CHG0046000 |
| **Tag URL** | Hyperlink to tag in Git | [link] |
| **Commit SHA** | Full commit hash |