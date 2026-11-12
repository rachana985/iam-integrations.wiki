# Why Use BeyondTrust (PAM) in Combination With IGA (SailPoint)?

## 🎯 Short Answer

**IGA and PAM solve different problems. Together, they give you complete identity governance.**

- **IGA (SailPoint)** = **"Who should have access to what, and why?"** (Governance)
- **PAM (BeyondTrust)** = **"How is privileged access actually used, and is it protected?"** (Control)

Neither tool alone covers the full identity lifecycle for privileged accounts and non-human identities. Used together, they close critical security and compliance gaps.

---

## Part 1: What Each Tool Does Alone

### SailPoint (IGA) — Alone
```
┌──────────────────────────────────────────────┐
│  SailPoint IGA                                │
│                                               │
│  ✅ Grants access to applications             │
│  ✅ Runs certifications & reviews             │
│  ✅ Enforces SoD policies                     │
│  ✅ Manages JML (joiner/mover/leaver)         │
│  ✅ Audit trail of "who got what"             │
│                                               │
│  ❌ Does NOT vault passwords                  │
│  ❌ Does NOT rotate credentials               │
│  ❌ Does NOT record privileged sessions       │
│  ❌ Does NOT broker/proxy privileged access   │
│  ❌ Does NOT prevent credential sharing       │
└──────────────────────────────────────────────┘
```

### BeyondTrust (PAM) — Alone
```
┌──────────────────────────────────────────────┐
│  BeyondTrust PAM                              │
│                                               │
│  ✅ Vaults privileged credentials             │
│  ✅ Rotates passwords/secrets                 │
│  ✅ Records privileged sessions               │
│  ✅ Brokers access (no credential exposure)   │
│  ✅ JIT elevated access                       │
│                                               │
│  ❌ Does NOT manage lifecycle (JML)           │
│  ❌ Does NOT run certifications               │
│  ❌ Does NOT enforce SoD policies             │
│  ❌ Does NOT discover orphan accounts         │
│  ❌ Does NOT govern non-privileged access     │
└──────────────────────────────────────────────┘
```

---

## Part 2: The Gap Each One Leaves

### 🚨 Problem Without PAM (IGA Only)

**Scenario:** SailPoint provisions a user with access to a production database as `dba_john`.

**Gaps:**
- 🚨 John **knows the password** in plaintext → can share it, write it down, use it unauthorized
- 🚨 **No session recording** — can't see what John did during his privileged session
- 🚨 **Password never rotates** — if John leaves, the credential is still valid
- 🚨 **Can't enforce JIT** — John has standing privileges 24/7
- 🚨 **No MFA step-up** for sensitive actions
- 🚨 Compliance auditors flag this as high risk

### 🚨 Problem Without IGA (PAM Only)

**Scenario:** BeyondTrust vaults the DB admin password. John can check it out.

**Gaps:**
- 🚨 **Who should have the right to check it out?** — No governance workflow
- 🚨 **No periodic certification** — John may still have access years after leaving the team
- 🚨 **No SoD policy** — John might also have accounting access (toxic combination)
- 🚨 **No JML automation** — when John leaves, nothing automatically revokes
- 🚨 **No ownership** of the vaulted account — who sponsors it?
- 🚨 **Shadow access** — many service accounts never governed, just vaulted
- 🚨 Compliance auditors flag the lack of recertification

---

## Part 3: What You Gain When They Work Together

```
┌────────────────────────────────────────────────────────┐
│          SailPoint IGA + BeyondTrust PAM                │
│                                                         │
│   SailPoint determines:                                 │
│   • Who should have access                              │
│   • Why (business justification)                        │
│   • For how long                                        │
│   • Reviewed by whom                                    │
│                                                         │
│   BeyondTrust enforces:                                 │
│   • How that access is delivered                        │
│   • Credential never exposed                            │
│   • Session recorded                                    │
│   • Password auto-rotated                               │
│                                                         │
│   Result: Full governance + full control                │
└────────────────────────────────────────────────────────┘
```

### 🎯 Example Combined Flow

```
1. User requests DB admin access → SailPoint LCM
                 ↓
2. Workflow: Manager + Security approve → SailPoint
                 ↓
3. SailPoint grants entitlement:
   "User can check out DB admin credential from BeyondTrust"
                 ↓
4. User logs into BeyondTrust → checks out credential
                 ↓
5. BeyondTrust proxies session to database (no password shown)
                 ↓
6. Session recorded (video + keystrokes)
                 ↓
7. Session ends → BeyondTrust rotates DB password
                 ↓
8. SailPoint quarterly cert: "Does User still need this access?"
                 ↓
9. User leaves company → SailPoint JML revokes entitlement
                        → BeyondTrust blocks future checkouts
```

---

## Part 4: Specific Problems Solved by the Combination

### Problem 1: **Credential Theft / Reuse**
| Only IGA | IGA + PAM |
|----------|-----------|
| User knows the password → can share | User never sees the password → can't share |

### Problem 2: **Insider Threat**
| Only IGA | IGA + PAM |
|----------|-----------|
| No visibility into what admin did | Full session recording + replay |

### Problem 3: **Stale Credentials**
| Only IGA | IGA + PAM |
|----------|-----------|
| Passwords live for years | Rotated after every use / on schedule |

### Problem 4: **Standing Privilege**
| Only IGA | IGA + PAM |
|----------|-----------|
| User has admin 24/7 | JIT elevation — only when approved |

### Problem 5: **Orphaned Service Accounts**
| Only PAM | IGA + PAM |
|----------|-----------|
| Vaulted but no ownership/review | SailPoint certifies & tracks owner |

### Problem 6: **No SoD Enforcement**
| Only PAM | IGA + PAM |
|----------|-----------|
| Any approved user can check out | SailPoint blocks toxic combinations before granting |

### Problem 7: **Fragmented Audit Trail**
| Separate | IGA + PAM Integrated |
|----------|---------------------|
| Governance in one tool, usage in another | Full chain: request → approve → access → use → review |

---

## Part 5: Compliance Drivers

Running IGA + PAM together is often required by compliance frameworks:

| Framework | Requirement | How IGA + PAM Satisfy |
|-----------|-------------|------------------------|
| **SOX** | Separation of duties, access reviews | SailPoint = SoD + certs; BeyondTrust = execution control |
| **PCI DSS 4.0** | Privileged access control, session recording | PAM-mandatory; IGA governs who gets it |
| **HIPAA** | Minimum necessary access, audit trail | IGA = minimum necessary; PAM = detailed audit |
| **SOC 2** | Access management + privileged access | Both required for CC6 controls |
| **ISO 27001** | A.5.15 (access control), A.8.2 (privileged) | IGA for A.5; PAM for A.8 |
| **NIST 800-53** | AC-5 (SoD), AC-6 (least privilege), AU-2 | IGA covers AC; PAM covers AU + session |

---

## Part 6: Where They Overlap vs. Where They Complement

### 🟢 Clear Division (No Overlap)
| Function | Owner |
|----------|-------|
| Who should have access? | SailPoint (IGA) |
| Business approval workflows | SailPoint |
| Certifications & recertifications | SailPoint |
| SoD policy enforcement | SailPoint |
| Credential vaulting | BeyondTrust (PAM) |
| Password rotation | BeyondTrust |
| Session recording | BeyondTrust |
| Session termination / monitoring | BeyondTrust |

### 🟡 Potential Overlap (Needs Clarification)
| Function | Risk | Resolution |
|----------|------|------------|
| Approval workflows | Both can approve | **IGA for durable grants**; PAM for JIT elevation |
| Access requests UX | Users confused where to request | Single entry point via SailPoint; it calls PAM when needed |
| Audit logs | Both tools log | Both export to **central SIEM** |
| Ownership metadata | Mismatched owners | **SailPoint is source of truth**; PAM syncs |

---

## Part 7: Integration Points (How They Talk)

### How SailPoint + BeyondTrust Integrate

```
┌─────────────────┐                    ┌─────────────────┐
│    SailPoint    │                    │   BeyondTrust   │
│                 │  ◀──── SCIM ─────▶ │                 │
│                 │                    │                 │
│                 │  ──── Access ────▶ │  Grant/Revoke   │
│                 │       Request      │                 │
│                 │                    │                 │
│                 │  ◀── Entitlement ─ │  Vault Entries  │
│                 │     Aggregation    │                 │
│                 │                    │                 │
│                 │  ◀── Usage Data ── │  Session Logs   │
│                 │                    │                 │
└─────────────────┘                    └─────────────────┘
         │                                      │
         └──────────► SIEM (Splunk) ◄───────────┘
                     Correlated Audit
```

### Common Integrations
1. **BeyondTrust vault entries** = SailPoint entitlements
2. **SailPoint access requests** → trigger BeyondTrust group membership
3. **BeyondTrust session logs** → ingested by SailPoint for governance context
4. **SailPoint certifications** include "last used" data from BeyondTrust
5. **SailPoint JML** → auto-revoke BeyondTrust vault access on termination

---

## Part 8: Real-World Scenarios

### 🏢 Scenario 1: New DBA Joins the Team
```
Day 1: HR creates identity → SailPoint
Day 1: SailPoint birthright: Standard employee access
Day 2: Manager requests "DB Admin" role → SailPoint
Day 2: Approvals pass → SailPoint grants entitlement
Day 2: Entitlement = "Can check out prod-db-admin from BeyondTrust"
Day 2: DBA logs into BeyondTrust → checks out credential → works
      → Password rotated after session ends
Quarterly: SailPoint cert → Manager confirms DBA still needs access
```

### 🏢 Scenario 2: DBA Leaves the Company
```
Termination: HR event → SailPoint
Immediate: SailPoint revokes DB Admin entitlement
Immediate: BeyondTrust access removed (via SCIM)
Immediate: BeyondTrust rotates all passwords DBA could have known
Audit: Full trail shows exactly when access was removed
```

### 🏢 Scenario 3: Service Account for Payment Service
```
Request: App team requests NHI → SailPoint
Approval: Sponsor + security approve → SailPoint
Provisioning: CloudFormation creates AWS IAM role
Vaulting: BeyondTrust vaults the DB password it needs
Rotation: Password rotated monthly automatically
Governance: SailPoint runs quarterly cert on sponsor
Dormancy: If unused 90 days, SailPoint flags for decommissioning
```

### 🏢 Scenario 4: Emergency Admin Access Needed
```
Incident: Production outage at 2 AM
Engineer requests: Elevated AWS admin via SailPoint
Fast-track approval: On-call manager approves
SailPoint grants: Temporary entitlement (2-hour TTL)
BeyondTrust: Checks out AWS admin role via session
Session: Fully recorded for post-incident review
Auto-expire: Access revoked after 2 hours
Post-use review: Security reviews session recording next day
```

---

## Part 9: What Happens If You Only Have One?

### Only SailPoint
- ❌ You know who has access, but not how it's used
- ❌ Credentials are plaintext, shareable
- ❌ No session recording
- ❌ Fail PCI DSS, SOX audits on privileged controls

### Only BeyondTrust
- ❌ You secure credentials, but no governance of who should have them
- ❌ No lifecycle automation (JML)
- ❌ No SoD enforcement
- ❌ No certifications
- ❌ Fail ISO 27001, SOC 2 audits on access reviews

### Both Together (Target State)
- ✅ Governance **AND** execution control
- ✅ Full identity lifecycle
- ✅ Separation of duties enforced
- ✅ Zero credential exposure
- ✅ Full audit trail
- ✅ Compliant with all major frameworks

---

## Part 10: The 1-Sentence Answer for the Meeting

> **"We use SailPoint and BeyondTrust together because SailPoint governs *who should have access and why* (lifecycle, certifications, SoD, audit), while BeyondTrust protects *how that access is actually delivered* (vaulting, rotation, session recording, JIT) — combining governance with execution control gives us both compliance and security that neither tool provides alone."**

---

## 🎯 Summary Table

| Capability | SailPoint IGA | BeyondTrust PAM |
|-----------|---------------|-----------------|
| Who should have access? | ✅ | ❌ |
| How is access delivered? | ❌ | ✅ |
| Lifecycle (JML) | ✅ | ❌ |
| Certifications | ✅ | ❌ |
| SoD enforcement | ✅ | ❌ |
| Credential vaulting | ❌ | ✅ |
| Password rotation | ❌ | ✅ |
| Session recording | ❌ | ✅ |
| JIT elevation | ⚠️