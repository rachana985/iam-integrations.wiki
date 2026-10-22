# Criteria for Onboarding a Non-Prod Application to Production SailPoint

## Decision Criteria Table

| # | Criterion | Onboard If... | Weight |
|---|-----------|---------------|--------|
| 1 | **Data Sensitivity** | Non-prod contains production data copies, PII, financial data, or regulated data (even if masked) | High |
| 2 | **SOX / Audit Scope** | The application or its data is in SOX, SOC, HIPAA, PCI, or similar audit scope | High |
| 3 | **Sensitive Entitlements** | Non-prod has admin rights, DB owner, privileged roles, or production-equivalent permissions | High |
| 4 | **User Volume** | More than 50 users require access over the environment's lifetime | Medium |
| 5 | **Turnover Rate** | Frequent onboarding/offboarding (joiners, movers, leavers) impacts the environment | Medium |
| 6 | **Environment Longevity** | Environment will exist for more than 12 months | Medium |
| 7 | **Connector Availability** | A supported SailPoint connector exists (AD, LDAP, DB, SaaS, SCIM, REST) | Medium |
| 8 | **Lifecycle Automation Value** | Birthright, sunset, or termination automation would save meaningful manual effort | Medium |
| 9 | **Business Criticality** | Downtime or access issues affect business operations or release pipelines | Medium |
| 10 | **Current Access Risk** | Access today is managed via email, shared spreadsheets, or informal methods | High |
| 11 | **Regulatory / Legal Requirement** | Explicit regulatory requirement for access governance in this environment | High |
| 12 | **Separation of Duties Needed** | SoD policies apply to non-prod access patterns (e.g., dev + deployer) | Medium |

---

## Scoring Guidance

| Score | Action |
|-------|--------|
| **3+ "Yes" including at least 1 High** | ✅ **Onboard — Full Connector** (aggregation + provisioning) |
| **1–2 "Yes" with 1 High** | ⚠️ **Onboard — Read-Only** (aggregation only, manual fulfillment) |
| **1–2 "Yes" with no High** | ⚠️ **Defer / Revisit Annually** |
| **0 "Yes"** | ❌ **Do Not Onboard** (manage via tickets or team-local process) |

---

## Quick Decision Examples

| Scenario | Score | Decision |
|----------|-------|----------|
| UAT with masked prod data, 100 users, SOX scope | 5+ High | ✅ Full onboarding |
| Shared QA environment, 30 users, non-sensitive | 2 Medium | ⚠️ Read-only or defer |
| Developer sandbox, 5 users, no sensitive data | 0 | ❌ Don't onboard |
| Stage env, prod data, admin roles, SOX | All High | ✅ Full onboarding, prod-equivalent governance |
| Ephemeral project env (3 months), 10 users | 0–1 | ❌ Don't onboard |

---

## Supplementary Checks

Before final decision, confirm:

- [ ] Target system owner agrees to governance model
- [ ] Connector effort estimated (initial + ongoing)
- [ ] Entitlement catalog scope defined
- [ ] Workflow / approval model agreed upon
- [ ] Aggregation schedule won't overload SailPoint
- [ ] Audit / compliance team informed of scope decision

---

Want me to turn this into a **scorecard template** your team can fill out per application?