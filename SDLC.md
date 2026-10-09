# 📘 SailPoint SDLC Process
## Comprehensive Wiki Documentation

---

> **Purpose:** This page documents the end-to-end Software Development Life Cycle (SDLC) for SailPoint changes, including environments, roles, controls, tools, and metrics.  
> **Audience:** IAM team, leadership, auditors, new team members  
> **Owner:** [Your Name / Team]  
> **Last Updated:** [Date]  
> **Version:** 1.0

---

## 📑 Table of Contents

1. [Overview](#1-overview)
2. [Platform at a Glance](#2-platform-at-a-glance)
3. [Team & Roles](#3-team--roles)
4. [Environments](#4-environments)
5. [SDLC Phases](#5-sdlc-phases)
6. [Governance & Controls](#6-governance--controls)
7. [Tools & Technology](#7-tools--technology)
8. [Metrics & KPIs](#8-metrics--kpis)
9. [Example Walkthroughs](#9-example-walkthroughs)
10. [Challenges & Roadmap](#10-challenges--roadmap)
11. [References](#11-references)
12. [Appendix](#12-appendix)

---

## 1. Overview

### Purpose of this SDLC
- Ensure every SailPoint change is **designed, tested, approved, and deployed** with proper controls
- Meet compliance requirements (SOX, SOC 2, ISO 27001)
- Enable predictable, repeatable, auditable releases
- Minimize production incidents and improve quality

### Scope
Covers all SailPoint changes including:
- Rules, workflows, transforms
- Role definitions and policies
- Connector configurations
- Certifications and campaigns
- Reports and dashboards
- Integration configurations
- Email templates and forms

### Out of Scope
- Underlying infrastructure changes (handled by Infrastructure team)
- End-user application changes (handled by application teams)
- Network and firewall changes (handled by Network team)

### Guiding Principles
1. **Automation first** — automate wherever practical
2. **Shift left** — catch issues early in development
3. **Separation of duties** — no single person builds and deploys
4. **Audit-ready** — every change is traceable
5. **Business value focus** — tie every change to a business outcome

---

## 2. Platform at a Glance

### What SailPoint Does for Us

| Function | Description |
|----------|-------------|
| Lifecycle Management | Automated Joiner / Mover / Leaver |
| Access Requests | Self-service with approvals |
| Certifications | Periodic access reviews |
| Policy Enforcement | SoD, orphan accounts, access violations |
| Audit & Reporting | Compliance evidence |
| Password Management | Self-service reset, synchronization |
| Role-Based Access | Role modeling and assignment |

### Key Numbers

| Metric | Value |
|--------|-------|
| Identities managed | [X,XXX] |
| Connected applications | [XX] |
| Access requests / month | [XXX] |
| Automated provisioning rate | [XX%] |
| Certification campaigns / year | [X] |
| Policies enforced | [XX] |
| Roles defined | [XXX] |

### Business Impact
- Reduced manual provisioning effort by **[X%]**
- Average onboarding time reduced to **[X] hours**
- **[X]** compliance findings closed since go-live
- **$[X]M** savings annually through automation

---

## 3. Team & Roles

### Org Structure

```
                 Director (You)
                       │
              ┌────────┴────────┐
              │                 │
         IAM Manager       Operations Lead
              │                 │
     ┌────────┼────────┐        │
     │        │        │        │
  Architect  Devs    QA/BA   Support
```

### Team Composition

| Role | Count | Function |
|------|-------|----------|
| IAM Architect | [X] | Design, standards, review |
| IAM Developers | [X] | Build & configure |
| QA / Test Engineers | [X] | Testing & validation |
| Business Analysts | [X] | Requirements, stakeholder liaison |
| Release Manager | [X] | Deployment coordination |
| Operations / Support | [X] | Production support, monitoring |

### RACI Summary

| Activity | Developer | Architect | QA | Release Mgr | Business | Security |
|----------|-----------|-----------|-----|-------------|----------|----------|
| Requirements | C | C | I | I | R/A | C |
| Design | C | R/A | C | I | C | C |
| Development | R/A | C | I | I | I | I |
| Code Review | C | R/A | I | I | I | I |
| Testing | C | I | R/A | I | C | C |
| UAT | I | I | C | I | R/A | I |
| CAB Approval | I | C | C | R/A | C | C |
| Deployment | I | I | I | R/A | I | I |
| Post-deploy | C | C | C | A | I | I |

### Key Contacts

| Role | Name | Backup | Email |
|------|------|--------|-------|
| IAM Lead | [Name] | [Name] | [Email] |
| Architect | [Name] | [Name] | [Email] |
| Operations Lead | [Name] | [Name] | [Email] |
| Release Manager | [Name] | [Name] | [Email] |
| Security Liaison | [Name] | [Name] | [Email] |

### Partners
- Security & Compliance team
- Application Owners
- Infrastructure / AD team
- Change Management office
- SailPoint vendor (support, professional services)

---

## 4. Environments

### Environment Strategy

| Env | Purpose | Data | Who Deploys | Access |
|-----|---------|------|-------------|--------|
| **DEV** | Build & unit test | Synthetic | Developers | IAM team |
| **SIT** | Integration & regression testing | Masked production copy | Developers | IAM + QA |
| **UAT** | Business user acceptance | Masked production copy | Release Manager | Business + IAM |
| **PROD** | Live operations | Live data | Release Manager | Operations only |

### Environment Flow

```
DEV → SIT → UAT → PROD
 ↑     ↑     ↑     ↑
Dev   QA   Biz   Ops
```

### Environment Specifications

| Attribute | DEV | SIT | UAT | PROD |
|-----------|-----|-----|-----|------|
| Refresh frequency | On demand | Monthly | Quarterly | N/A |
| Data | Synthetic | Masked | Masked | Live |
| Connected systems | Mocked | Test instances | Test instances | Production |
| Monitoring | Basic | Standard | Standard | Full |
| Backup | Daily | Daily | Daily | Hourly |

### Key Principles
- ✅ Developers **cannot** deploy to UAT or PROD (SoD)
- ✅ Each environment is **isolated** (data, access, credentials)
- ✅ Production access limited to **operations team**
- ✅ Privileged access via **PAM**
- ✅ No production data in lower environments without masking

---

## 5. SDLC Phases

### High-Level Flow

```
┌─────────────┐   ┌─────────┐   ┌─────────────┐
│Requirements │ → │ Design  │ → │ Development │
└─────────────┘   └─────────┘   └─────────────┘
                                       │
                                       ▼
┌─────────────┐   ┌─────────┐   ┌─────────────┐
│ Production  │ ← │   CAB   │ ← │   Testing   │
└─────────────┘   └─────────┘   └─────────────┘
       │
       ▼
┌─────────────┐
│  Hypercare  │
└─────────────┘
```

**Average cycle time:** [X] weeks for standard changes, [X] days for hotfixes

---

### Phase 1: Requirements

**Objective:** Capture clear, actionable business requirements

**Activities:**
- Intake request via [ServiceNow / Jira]
- Stakeholder interviews
- Business justification and value identification
- Compliance and security considerations
- Acceptance criteria definition

**Deliverables:**
- Business Requirements Document (BRD)
- User stories / epics
- Approval from business sponsor

**Duration:** 1–2 weeks  
**Owner:** Business Analyst  
**Approval:** Business Sponsor

---

### Phase 2: Design

**Objective:** Produce a technical design that solves the business need

**Activities:**
- Technical Design Document (TDD) authored
- Impact analysis (what rules, workflows, connectors affected)
- Data flow diagrams
- Security review
- Peer design review

**Deliverables:**
- Approved TDD
- Impact analysis
- Design review minutes

**Duration:** 1 week  
**Owner:** IAM Architect  
**Approval:** Architect + Security (if applicable)

---

### Phase 3: Development

**Objective:** Build the solution per the design

**Standards:**
- Follow coding standards (BeanShell, Groovy, Java rules)
- Follow naming conventions (rules, workflows, roles, policies)
- Document inline (comments, headers)
- Use reusable components (library rules, common transforms)

**Version Control:**
- All code committed to **Git**
- Branching strategy: GitFlow
    - `main` → production state
    - `develop` → integration
    - `feature/*` → individual work
    - `hotfix/*` → production fixes
- Pull request (PR) with mandatory peer review

**Artifacts Under Version Control:**
- Rules (BeanShell / Groovy / Java)
- Workflow XMLs
- Role definitions
- Policy configurations
- Transform JSON (ISC)
- Connector configurations
- Email templates
- Reports and dashboards

**Deliverables:**
- Code merged to `develop`
- Deployed to DEV environment
- Unit test evidence

**Duration:** 1–3 weeks  
**Owner:** IAM Developer  
**Approval:** Peer reviewer

---

### Phase 4: Testing

**Objective:** Validate the solution works end-to-end

**Test Types:**

| Test Type | Owner | Environment | Purpose |
|-----------|-------|-------------|---------|
| Unit Testing | Developer | DEV | Validate individual components |
| Integration Testing | QA | SIT | Validate component interaction |
| System Testing | QA | SIT | End-to-end validation |
| Regression Testing | QA | SIT | Ensure no breakage of existing functionality |
| Performance Testing | QA | SIT/UAT | Validate under load |
| Security Testing | Security | SIT/UAT | Validate security controls |
| User Acceptance Testing | Business | UAT | Business validation |

**Test Scenarios Examples:**
- Joiner / Mover / Leaver flows
- Access request → approval → provisioning
- Certification cycle completion
- Policy violation detection
- Password reset flow
- Rule logic (positive & negative cases)
- Connector operations (create, update, delete, enable, disable)

**Deliverables:**
- Test plan
- Test cases (with traceability to requirements)
- Test execution results
- Defect log
- Test sign-off

**Duration:** 1–2 weeks  
**Owner:** QA  
**Approval:** QA Lead + Business (for UAT)

---

### Phase 5: Change Advisory Board (CAB)

**Objective:** Formal approval to deploy to production

**Cadence:** Weekly (standard) + emergency CAB on-demand

**Change Types:**
- **Standard** — pre-approved, low risk, documented procedures
- **Normal** — requires CAB review
- **Emergency** — expedited approval for critical fixes

**Required Artifacts:**
- Change request ticket
- Test evidence (test results from UAT)
- Deployment plan (step-by-step)
- Rollback plan (tested procedures)
- Business approval
- Risk assessment
- Communication plan

**CAB Attendees:**
- Release Manager (chair)
- Operations representative
- Security representative
- Business sponsor (as needed)
- IAM Architect

**Duration:** 1 week (from submission to decision)  
**Owner:** Release Manager  
**Approval:** CAB

---

### Phase 6: Deployment

**Objective:** Deploy approved changes to production safely

**Deployment Methods:**

**IdentityIQ:**
- SSB (SailPoint Services Build) for packaged deployments
- Deployment scripts (`iiq console import`)
- Manual XML import (small changes)

**IdentityNow / ISC:**
- REST API-based deployments
- SailPoint Config Hub
- Custom CI/CD pipelines (Jenkins, Azure DevOps, GitHub Actions)
- Partial export/import of configurations

**Deployment Steps:**
1. Pre-deployment validation
2. Backup current state
3. Deploy per runbook
4. Post-deployment smoke tests
5. Business validation
6. Communication to stakeholders

**Rollback Procedure:**
- Documented rollback plan with each change
- Tested rollback scripts
- Backup available for restoration
- Decision authority: Release Manager + Operations

**Duration:** Deployment window (typically 1–4 hours)  
**Owner:** Release Manager  
**Approval:** CAB (pre-approval) + Operations (go/no-go)

---

### Phase 7: Hypercare

**Objective:** Ensure stability post-deployment

**Activities:**
- 1–2 week dedicated monitoring period
- Daily health checks
- Rapid response to issues
- Metrics tracking
- Handoff to Operations

**Deliverables:**
- Hypercare report
- Lessons learned
- Operations handoff document

**Duration:** 1–2 weeks  
**Owner:** Development team → Operations

---

## 6. Governance & Controls

### Key Controls Matrix

| Control | Enforcement | Evidence |
|---------|-------------|----------|
| Change approval | CAB process | ServiceNow / Jira ticket |
| Peer code review | Git PR requirement | GitHub / Azure DevOps PR history |
| SoD (dev vs deploy) | Environment access RBAC | Access matrix |
| Testing before PROD | CAB requires test evidence | Test results linked to CAB |
|