# SailPoint + AWS + BeyondTrust Joint Architecture — Corrected Model

## 🎯 Correct Context (Based on Your Setup)

> **SailPoint does NOT provision in AWS.**
> **AWS roles and NHI accounts are provisioned via CloudFormation templates.**
> **SailPoint's role is purely GOVERNANCE** — ownership, certifications, access reviews, policy enforcement.
> **BeyondTrust** handles privileged credential vaulting and session management.

This is actually a **cleaner, more common enterprise architecture**. Let me redo the framing accordingly.

---

## Part 1: Correct Role of Each Tool

| Tool | What It Does | What It Does NOT Do |
|------|--------------|---------------------|
| **CloudFormation / IaC** | **Creates** AWS IAM roles, service accounts, policies | Govern ownership or review |
| **SailPoint IGA** | **Governs** NHIs (ownership, certifications, policy, audit) | Create/provision in AWS |
| **AWS IAM / IdC** | **Enforces** access decisions at runtime | Govern or vault |
| **BeyondTrust (PAM)** | **Vaults, rotates, brokers** privileged credentials; records sessions | Create AWS identities |

### Visualized

```
┌──────────────────────────────────────────────────────────────────────┐
│                     TARGET STATE ARCHITECTURE                         │
│                                                                       │
│   ┌─────────────────┐                                                 │
│   │ CloudFormation  │  🔨 PROVISIONS AWS NHIs                         │
│   │   / Terraform   │     (IAM roles, policies, service accounts)     │
│   └────────┬────────┘                                                 │
│            │ creates                                                   │
│            ▼                                                           │
│   ┌─────────────────┐                                                 │
│   │   AWS IAM /     │  🏃 RUNTIME IDENTITY                            │
│   │   Identity      │     (where identities actually live & are used) │
│   │   Center        │                                                 │
│   └────────┬────────┘                                                 │
│            │ aggregated by                                             │
│            ▼                                                           │
│   ┌─────────────────┐                                                 │
│   │   SailPoint     │  📋 GOVERNANCE                                   │
│   │     (IGA)       │     (ownership, certs, policy, audit)           │
│   └─────────────────┘                                                 │
│                                                                       │
│   ┌─────────────────┐                                                 │
│   │  BeyondTrust    │  🔐 CREDENTIAL VAULT                            │
│   │     (PAM)       │     (for interactive/privileged access,          │
│   │                 │      secrets rotation, session recording)        │
│   └─────────────────┘                                                 │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Clear Division of Responsibilities

| Responsibility | CloudFormation | AWS IAM/IdC | SailPoint | BeyondTrust |
|---------------|---------------|-------------|-----------|-------------|
| **Create AWS IAM roles** | ✅ Owner | 📥 Store | ❌ No | ❌ No |
| **Create AWS service accounts** | ✅ Owner | 📥 Store | ❌ No | ❌ No |
| **Create AWS access keys** (should be rare) | ✅ Owner | 📥 Store | ❌ No | 📥 May vault |
| **Modify permissions on existing roles** | ✅ Owner | 📥 Store | ❌ No | ❌ No |
| **Delete/decommission AWS NHIs** | ✅ Owner | 📥 Store | 📣 Triggers via workflow | ❌ No |
| **Aggregate AWS NHIs into inventory** | ❌ No | 📥 Source | ✅ Owner | ❌ No |
| **Record NHI ownership** | ❌ No | 📥 Via tags | ✅ Owner | ❌ No |
| **NHI access certifications** | ❌ No | ❌ No | ✅ Owner | ❌ No |
| **SoD policy enforcement** | ❌ No | ❌ No | ✅ Owner | ❌ No |
| **Approvals for new NHI requests** | ❌ No | ❌ No | ✅ Owner | ❌ No |
| **Audit trail of governance decisions** | ❌ No | ❌ No | ✅ Owner | ❌ No |
| **Vault interactive privileged creds** | ❌ No | ❌ No | ❌ No | ✅ Owner |
| **Rotate static credentials** | ❌ No | ⚠️ For AWS secrets | ❌ No | ✅ Owner (interactive) |
| **Session recording / monitoring** | ❌ No | ❌ No | ❌ No | ✅ Owner |
| **JIT privileged access** | ❌ No | ❌ No | ❌ No | ✅ Owner |

---

## Part 3: End-to-End NHI Flow (Target State)

```
┌───────────────────────────────────────────────────────────────┐
│  REQUEST                                                       │
│  App team opens request in SailPoint to create a new AWS NHI  │
│  → Business justification, owner, sponsor, environment         │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  APPROVE                                                       │
│  SailPoint workflow:                                           │
│  → Sponsor approval                                            │
│  → Security review (optional for Tier 3)                       │
│  → SoD check                                                   │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  PROVISION (via CloudFormation / IaC pipeline)                 │
│  → GitHub PR with CloudFormation template                     │
│  → Pipeline deploys to AWS                                     │
│  → Required tags applied: owner, sponsor, sailpoint-id         │
│  → Access Analyzer validates least-privilege                   │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  AGGREGATE                                                     │
│  SailPoint aggregates AWS NHIs via AWS connector               │
│  → Correlates to sponsor identity                              │
│  → Tags NHI with governance metadata                           │
│  → Imports into NHI catalog                                    │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  OPTIONAL: VAULT (if interactive/privileged access needed)     │
│  If the NHI uses static credentials (access keys, DB password):│
│  → BeyondTrust vaults the credential                          │
│  → Auto-rotation configured                                    │
│  → JIT checkout for approved users                             │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  GOVERN                                                        │
│  SailPoint runs:                                               │
│  → Quarterly certifications (sponsor attests to need)          │
│  → Dormancy reports (last-used from AWS)                       │
│  → Policy checks (over-privileged? SoD violation?)             │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────────┐
│  DEPROVISION                                                   │
│  Trigger: sponsor leaves, cert revoked, dormancy, retirement   │
│  → SailPoint workflow raises PR to delete CloudFormation stack │
│  → Pipeline deletes AWS NHI                                    │
│  → BeyondTrust vault entry removed                             │
│  → Audit trail preserved                                       │
└───────────────────────────────────────────────────────────────┘
```

---

## Part 4: Meeting Agenda (With This Correct Model)

### 🧭 Suggested Agenda

**1. Confirm Scope & Boundaries (10 min)**
- NHI definition — what's in scope?
- Confirm: CloudFormation = provisioner, SailPoint = governor, BeyondTrust = vault

**2. Current State Walkthrough (15 min)**
- Where NHIs are created today (which pipelines, which teams)
- Where they're governed today (if at all)
- Where credentials are vaulted today
- Known gaps / shadow NHIs

**3. Target Architecture Review (20 min)**
- Use the diagram in Part 1 as the strawman
- Agree on tool boundaries (Part 2 matrix)
- End-to-end flow (Part 3)

**4. Overlap & Conflict Resolution (15 min)**
- Credential rotation: AWS Secrets Manager vs. BeyondTrust
- Approval flows: SailPoint LCM vs. BeyondTrust JIT
- Ownership source of truth

**5. Security Gaps Discussion (15 min)**
- Dormant NHIs
- Static access keys to eliminate
- Secrets in code
- NHIs bypassing governance

**6. Integration Technical Requirements (15 min)**
- SailPoint AWS Connector configuration
- Tags required on all AWS NHIs
- BeyondTrust integration with SailPoint
- Audit log federation to SIEM

**7. RACI & Next Steps (10 min)**
- Who owns what
- Open questions & action items

---

## Part 5: Key Questions to Drive the Discussion

### 🔍 On CloudFormation Provisioning
1. Which CloudFormation / IaC repo creates AWS NHIs?
2. Is every NHI created through IaC, or do some get created manually in the console?
3. Can we **enforce IaC-only provisioning** via SCPs or Config rules?
4. Do CloudFormation templates include **mandatory governance tags** (`owner`, `sponsor`, `sailpointId`)?
5. Is there a **catalog/registry** of allowed NHI templates (patterns)?

### 📋 On SailPoint Governance
6. Does SailPoint **aggregate AWS NHIs** today?
7. How does SailPoint **correlate** an NHI to its human sponsor/owner?
8. Are there **separate certification campaigns** for NHIs vs. human identities?
9. What **triggers deprovisioning** — does SailPoint call back to the IaC pipeline?
10. Who approves **new NHI creation requests** in SailPoint?

### 🔐 On BeyondTrust PAM
11. Which NHIs are vaulted in BeyondTrust today?
12. Are **AWS access keys** stored in BeyondTrust? Could they be eliminated via IAM Roles / OIDC?
13. How does BeyondTrust **rotate credentials** — on schedule, on-demand, both?
14. Is there **session recording** for NHI usage?
15. How does BeyondTrust **integrate with SailPoint** for governance?

### 🚨 On Risk & Gaps
16. How many NHIs are **unaccounted for** (not in SailPoint)?
17. How many AWS **IAM users with access keys** still exist?
18. What's the plan to migrate from static keys → OIDC federation?
19. Are there **"console only" IAM users** that shouldn't exist?
20. How do we handle **break-glass** NHIs — governed or not?

---

## Part 6: Common Pain Points to Call Out

### 🚨 Pain Point 1: CloudFormation Drift
**Problem:** NHI created via CFN, then modified manually in AWS console → SailPoint sees drift.

**Discussion:**
- Enforce **drift detection** on CloudFormation stacks
- SCP to block manual IAM changes outside pipelines
- Make SailPoint the system of record for governance metadata

### 🚨 Pain Point 2: Ownership Decay
**Problem:** Sponsor leaves the company; NHI remains active without an owner.

**Discussion:**
- SailPoint JML workflow: on leaver, reassign NHIs owned by that person
- Automated **"orphan NHI" reports** to management
- Grace period before auto-decommissioning

### 🚨 Pain Point 3: Over-Privileged NHIs
**Problem:** CloudFormation templates often grant broader permissions than needed.

**Discussion:**
- AWS **IAM Access Analyzer** right-sizing recommendations
- Permissions boundaries on all NHI-created roles
- Periodic review via SailPoint certifications

### 🚨 Pain Point 4: Credential Sprawl
**Problem:** Access keys in secrets managers, env vars, config files, BeyondTrust — unclear source of truth.

**Discussion:**
- **Decision rule:**
  - AWS service consumes it → **AWS Secrets Manager**
  - Human/privileged interactive use → **BeyondTrust**
  - Code / CI/CD → **OIDC federation (no secret at all)**
- Discovery sweep via secret scanning tools

### 🚨 Pain Point 5: Governance ≠ Enforcement
**Problem:** SailPoint flags an NHI for revocation, but there's no automatic action in AWS.

**Discussion:**
- SailPoint workflow should **raise a PR** in the CloudFormation repo
- Pipeline approves + deploys the deletion
- SailPoint confirms removal via next aggregation cycle

---

## Part 7: Decision Points to Resolve

| Question | Options | Recommendation |
|----------|---------|----------------|
| Who's the authoritative owner record? | SailPoint vs. AWS tags | **SailPoint** (sync to AWS tags) |
| How are NHI deletions triggered? | Manual, SailPoint-driven, IaC-driven | **SailPoint workflow → PR to IaC repo** |
| Where are static AWS access keys stored? | Secrets Manager vs. BeyondTrust | **Eliminate; migrate to OIDC** |
| Who runs NHI certifications? | SailPoint only vs. multiple tools | **SailPoint only** (consolidated) |
| How often are NHIs certified? | Quarterly, biannually, annually | **Quarterly for