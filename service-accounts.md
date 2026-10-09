# Service Account Governance in SailPoint
## Design & Implementation Document

---

**Document Version:** 1.0  
**Date:** [Insert Date]  
**Author:** [Insert Author]  
**Status:** Draft  
**Audience:** IAM Team, AD Administrators, Security Governance, Application Owners  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Background & Problem Statement](#2-background--problem-statement)
3. [Solution Overview](#3-solution-overview)
4. [Design Principles](#4-design-principles)
5. [Active Directory Configuration](#5-active-directory-configuration)
6. [SailPoint Configuration](#6-sailpoint-configuration)
7. [Governance Processes](#7-governance-processes)
8. [Reporting & Monitoring](#8-reporting--monitoring)
9. [Roles & Responsibilities](#9-roles--responsibilities)
10. [Implementation Roadmap](#10-implementation-roadmap)
11. [Risks & Mitigations](#11-risks--mitigations)
12. [Appendix](#12-appendix)

---

## 1. Executive Summary

This document defines the design and implementation approach for governing **Active Directory service accounts** within **SailPoint**. 

Service accounts are identified by the **`-s` suffix** naming convention and reside in a single dedicated **`OU=ServiceAccounts`**. Ownership is tracked via **`extensionAttribute1`**, which maps each service account to a **SailPoint Workgroup** representing the owning team.

This model delivers:

- Centralized, team-based ownership that survives individual turnover
- Automated correlation and certification routing in SailPoint
- Clear accountability and auditability
- Minimal operational overhead through a single-attribute design

---

## 2. Background & Problem Statement

### 2.1 Current State

- Service accounts are stored in a single OU: `OU=ServiceAccounts,DC=corp,DC=com`
- Service accounts follow the naming convention `<name>-s`
- Ownership is inconsistently tracked (often via `managedBy` or informal records)
- Accounts become orphaned when owners leave the organization
- No standard certification process exists for service accounts

### 2.2 Challenges

| Challenge | Impact |
|-----------|--------|
| Individual ownership | Accounts orphaned on employee departure |
| Inconsistent tracking | Unclear accountability during audits |
| No automated reviews | Stale/unused accounts remain active |
| Manual processes | Governance effort does not scale |
| Audit findings | Compliance exposure (SOX, ISO 27001, etc.) |

### 2.3 Goals

- Establish **team-based ownership** of service accounts
- Automate **identification, correlation, and certification**
- Provide **single source of truth** for service account ownership
- Enable **repeatable governance** at scale

---

## 3. Solution Overview

### 3.1 High-Level Design

```
┌──────────────────────────────────────────────────────────────┐
│                     Active Directory                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   OU=ServiceAccounts                                  │   │
│  │   ├─ sqlprod-s   (extensionAttribute1 = DBATeam)     │   │
│  │   ├─ webapp01-s  (extensionAttribute1 = WebOps)      │   │
│  │   └─ finrpt-s    (extensionAttribute1 = FinanceApps) │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
                          │ Aggregation
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                        SailPoint                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Service Account Identity (sqlprod-s)                 │   │
│  │  ├─ identityType: ServiceAccount                      │   │
│  │  ├─ ownerWorkgroup: WG-ServiceAccounts-DBATeam        │   │
│  │  └─ owner: → Workgroup                                │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   Workgroup: WG-ServiceAccounts-DBATeam               │   │
│  │   Members: DBA team identities                        │   │
│  │   → Receives certifications, approvals, policy alerts │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 Key Components

| Component | Purpose |
|-----------|---------|
| `-s` naming convention | Identifies service accounts |
| `OU=ServiceAccounts` | Centralized location in AD |
| `extensionAttribute1` | Stores owning workgroup name |
| SailPoint Workgroups | Represent team ownership |
| Identity attributes | Classify and route service accounts |
| Correlation rule | Links accounts to workgroup owner |
| Certifications | Routed to workgroup for review |
| Policies & reports | Enforce and monitor governance |

---

## 4. Design Principles

1. **Team ownership over individual ownership** — accounts are owned by workgroups, not people.
2. **Single source of truth** — `extensionAttribute1` in AD is the authoritative owner reference.
3. **Automation first** — SailPoint drives correlation, certification, and policy enforcement.
4. **Minimal schema change** — leverage existing AD attributes; no custom schema extensions.
5. **Audit-ready** — every change traceable in AD and SailPoint logs.
6. **Lifecycle isolation** — service accounts do not follow employee JML workflows.

---

## 5. Active Directory Configuration

### 5.1 Naming Convention

| Element | Standard |
|---------|----------|
| Suffix | `-s` (lowercase) |
| Example | `sqlprod-s`, `webapp01-s` |
| Location | `OU=ServiceAccounts,DC=corp,DC=com` |

### 5.2 Attribute Usage

| Attribute | Purpose | Example Value |
|-----------|---------|---------------|
| `sAMAccountName` | Account name with `-s` suffix | `sqlprod-s` |
| `extensionAttribute1` | **Owning workgroup name** | `WG-ServiceAccounts-DBATeam` |
| `extensionAttribute2` | *(Optional)* Primary contact | `john.doe@corp.com` |
| `extensionAttribute3` | *(Optional)* Application / purpose | `SQL Production Server` |
| `description` | Human-readable description | `SQL Server service account` |

### 5.3 Workgroup Value Standards

Values stored in `extensionAttribute1` **must exactly match** the SailPoint Workgroup name:

```
WG-ServiceAccounts-<TeamName>
```

**Examples:**
- `WG-ServiceAccounts-DBATeam`
- `WG-ServiceAccounts-WebOps`
- `WG-ServiceAccounts-FinanceApps`
- `WG-ServiceAccounts-Infrastructure`
- `WG-ServiceAccounts-Unassigned` *(fallback)*

### 5.4 Bulk Population Script (PowerShell)

```powershell
# Example: Assign all SQL service accounts to DBA Team
Get-ADUser -Filter 'SamAccountName -like "sql*-s"' `
           -SearchBase "OU=ServiceAccounts,DC=corp,DC=com" |
    Set-ADUser -Replace @{extensionAttribute1="WG-ServiceAccounts-DBATeam"}

# Validation
Get-ADUser -Filter 'SamAccountName -like "*-s"' `
           -SearchBase "OU=ServiceAccounts,DC=corp,DC=com" `
           -Properties extensionAttribute1 |
    Select-Object SamAccountName, extensionAttribute1 |
    Export-Csv -Path "C:\Temp\ServiceAccountOwnership.csv" -NoTypeInformation
```

---

## 6. SailPoint Configuration

### 6.1 AD Account Schema Update

Add `extensionAttribute1` to the AD source account schema:

```xml
<AttributeDefinition name="extensionAttribute1" type="string">
    <Description>Owning workgroup for service accounts</Description>
</AttributeDefinition>
```

Run a **full aggregation** after the schema update.

### 6.2 Identity Attributes

#### 6.2.1 `identityType`

Classifies identities as service accounts vs. employees.

**Transform / Rule:**
```java
String samAccountName = (String) link.getAttribute("sAMAccountName");

if (samAccountName != null && samAccountName.toLowerCase().endsWith("-s")) {
    return "ServiceAccount";
}
return "Employee";
```

#### 6.2.2 `ownerWorkgroup`

Mapped directly from `extensionAttribute1`.

```xml
<IdentityAttribute name="ownerWorkgroup" displayName="Owner Workgroup">
    <AttributeSource>
        <ApplicationRef>
            <Reference class="sailpoint.object.Application" name="Active Directory"/>
        </ApplicationRef>
        <AttributeRef name="extensionAttribute1"/>
    </AttributeSource>
</IdentityAttribute>
```

### 6.3 Correlation Rule

Service accounts are correlated to dedicated identity cubes (one per account).

```java
import sailpoint.object.*;
import java.util.*;

String samAccountName = (String) account.getStringAttribute("sAMAccountName");
Map returnMap = new HashMap();

if (samAccountName != null && samAccountName.toLowerCase().endsWith("-s")) {
    // Service account: unique identity per account
    returnMap.put("identityName", samAccountName);
} else {
    // Standard employee correlation
    returnMap.put("identityName", samAccountName);
}

return returnMap;
```

### 6.4 Owner Assignment Rule (Identity Refresh)

Sets the Workgroup as the identity owner.

```java
import sailpoint.object.*;

String ownerWorkgroup = (String) identity.getAttribute("ownerWorkgroup");
String identityType = (String) identity.getAttribute("identityType");

if ("ServiceAccount".equals(identityType) && ownerWorkgroup != null) {
    Identity wg = context.getObjectByName(Identity.class, ownerWorkgroup);
    if (wg != null && wg.isWorkgroup()) {
        identity.setOwner(wg);
    }
}
```

Attach to the **Identity Refresh Task**.

### 6.5 Workgroups

#### Creation Standards

| Attribute | Standard |
|-----------|----------|
| Name | `WG-ServiceAccounts-<Team>` |
| Owner | Team Lead or Manager |
| Members | Team members responsible for service accounts |
| Email | Shared team distribution list |

#### Membership Management

- **Option A:** Manually maintained
- **Option B (Recommended):** Synced from an AD group representing the team

### 6.6 Lifecycle State Configuration

Service accounts bypass standard JML workflows.

```java
if ("ServiceAccount".equals(identity.getAttribute("identityType"))) {
    return "ServiceAccountActive";
}
// Standard employee lifecycle logic...
```

### 6.7 Provisioning Policy — New Service Account

```xml
<AttributeRequest name="sAMAccountName" op="Set">
    <Value><String>${requestedName}-s</String></Value>
</AttributeRequest>

<AttributeRequest name="ou" op="Set">
    <Value><String>OU=ServiceAccounts,DC=corp,DC=com</String></Value>
</AttributeRequest>

<AttributeRequest name="extensionAttribute1" op="Set">
    <Value><String>${selectedWorkgroup}</String></Value>
</AttributeRequest>

<AttributeRequest name="description" op="Set">
    <Value><String>${purpose}</String></Value>
</AttributeRequest>
```

---

## 7. Governance Processes

### 7.1 New Service Account Request

```
1. Requestor submits request via SailPoint
2. Selects owning Workgroup from dropdown
3. Provides justification and application details
4. Approvals:
    a. Workgroup Owner approval
    b. Security review (if privileged)
5. Automated provisioning:
    - Account created in OU=ServiceAccounts
    - -s suffix applied
    - extensionAttribute1 set to selected workgroup
6. Credentials vaulted in PAM (if applicable)
```

### 7.2 Ownership Change

```
1. Requestor submits ownership change request
2. Current and new workgroup owners approve
3. SailPoint updates extensionAttribute1 in AD
4. Aggregation refreshes identity owner
5. Future certifications/approvals route to new workgroup
```

### 7.3 Access Certifications

| Attribute | Value |
|-----------|-------|
| Type | Identity certification |
| Population | `identityType == "ServiceAccount"` |
| Certifier | `identity.owner` (resolves to Workgroup) |
| Frequency | Quarterly |
| Scope | Account existence, entitlements, continued need |

### 7.4 Decommissioning

```
1. Workgroup member or application owner initiates request
2. Approvals captured
3. SailPoint disables account in AD
4. Account retained in disabled state for 30 days
5. Account deleted after retention period
6. Removal from PAM vault (if applicable)
```

---

## 8. Reporting & Monitoring

### 8.1 Standard Reports

| Report | Purpose | Frequency |
|--------|---------|-----------|
| Service accounts by workgroup | Ownership distribution | Monthly |
| Service accounts without workgroup | Identify gaps | Weekly |
| Service accounts with invalid workgroup | Data quality | Weekly |
| Workgroups with no members | Orphan risk | Monthly |
| Stale service