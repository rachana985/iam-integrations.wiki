# AWS IAM & IAM Identity Center: Architecture Standards, Governance, and Operations

Nov 3, 2026 · @Rachana

## 1. Purpose, scope, and principles

This standard governs human and workload identity in AWS through IAM and IAM Identity Center (IdC). Every access path MUST be centrally managed, least-privilege, short-lived, and auditable.

**Scope.** All AWS accounts; all human access (employees, contractors, vendors); all workload access; and IAM, IdC, declarative policies, Access Analyzer, and CloudTrail. Out of scope: application end-user identity (for example Cognito) and the upstream IdP's internal governance.

**Language.** MUST and MUST NOT are mandatory; deviations need an approved exception (3.6). SHOULD needs a documented reason to skip. MAY is optional.

**Guiding principles**

1. Humans MUST sign in through IdC. IAM users for people are prohibited.
2. Workloads MUST assume IAM roles. Long-lived access keys MUST NOT be used.
3. All credentials MUST be temporary.
4. Access MUST be granted to groups, never to individuals.
5. Permissions MUST be reduced to what evidence shows is used (Access Analyzer, last-accessed data).
6. Preventive controls (permissions boundaries, resource-based policies, declarative policies) MUST be in place before an account receives workloads.
7. Self-approval is prohibited. Workload-account administrators MUST NOT be able to disable central logging or guardrails.
8. Identity configuration MUST be code: version-controlled, peer-reviewed, pipeline-deployed.
9. Identity activity MUST be logged centrally and immutably, with alerting.
10. Break-glass access MUST exist, be tested, and be monitored.

## 2. Architecture standards

People authenticate through a corporate identity provider (IdP) into IAM Identity Center. Workloads use IAM roles with temporary credentials. Preventive guardrails limit both paths.

&#91;embedded content: access architecture · 2 paths into member accounts\]

People enter through the IdP and IdC, workloads through IAM roles. Permissions boundaries and declarative policies cap both, and the detective layer watches them.

### 2.1 Organization and account structure

1. A single AWS Organization with all features enabled MUST be used; every account MUST be created in it.
2. The management account MUST hold billing and Organizations only and MUST NOT host workloads. Human access MUST be limited to a small named group through an elevated permission set.
3. Administration of IdC, IAM Access Analyzer, Security Hub, and CloudFormation StackSets MUST be delegated to member accounts.
4. Dedicated accounts MUST exist for log archive, security tooling, identity administration (the IdC delegated administrator), and emergency operations.

### 2.2 Identity source and IAM Identity Center

1. Workforce access to AWS accounts MUST use an IdC organization instance. [Permission sets require an organization instance](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html); account instances MUST NOT be used for account access.
2. Pick the IdC primary Region deliberately. It cannot be swapped later: an additional Region cannot be promoted to primary, and the primary can only be removed by deleting the instance ([AWS docs](https://docs.aws.amazon.com/singlesignon/latest/userguide/replicate-to-additional-region.html)).
3. One authoritative corporate IdP (for example Microsoft Entra ID or Okta) is the identity source, with SCIM provisioning of users and groups. The IdC built-in directory MAY be used only for approved exceptions.
4. MFA MUST be enforced at the IdP; members of privileged groups MUST use phishing-resistant MFA (FIDO2 or passkeys).
5. Register a member account as the IdC delegated administrator and keep its membership to as few people as possible. When the identity source is external, apply deny statements in the permission sets IdC administrators use, blocking identity-store changes the IdP should own, at minimum identitystore:CreateGroupMembership and sso-directory:CreateBearerToken, so IdC administrators cannot grant themselves access by editing group membership (allow bearer-token creation only temporarily for SCIM setup or token rotation). AWS's own example enforces this with an organization policy; a deny in the administrator permission sets is the equivalent without one. See Appendix A. Also keep IdC configuration administration (identity source, SCIM tokens, session settings) in separate permission sets from permission set and assignment administration. AWS documents this as a [delegated administration best practice](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html). Permission sets used for management-account access can only be changed from the management account.
6. Session lengths: the permission set default is 1 hour and the maximum is 12 hours; the access portal session defaults to 8 hours ([AWS docs](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html)). Standard: 1 hour for privileged sets, no more than 4 hours for others, and a portal session of 8 hours or less.
7. **Multi-Region resilience.** Production-critical organizations SHOULD enable IdC multi-Region replication. Requirements per the [AWS documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html): an organization instance, a multi-Region customer managed KMS key in the same account as IdC, primary and additional Regions that support the feature (check AWS Capabilities by Region), and, for an external IdP, support for multiple SAML assertion consumer service (ACS) URLs. Active Directory as the identity source is not supported. Support [expanded to the Identity Center directory in July 2026](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-iam-identity-center-extends-multi-region-support-to-identity-center-directory), so check the current page before design. The resilience benefit applies to access whose permissions were provisioned before the disruption. Instance-level configuration changes are made in the primary Region only, and for account-access resilience you should choose an additional Region geographically distant from the primary.

### 2.3 Permission sets and the access model

1. Assignments MUST go to groups synchronized from the IdP, never to individual users. The exception is the management account: AWS recommends assigning users directly to its permission sets, because anyone who can edit group membership could otherwise change who reaches that account. If you use groups there, lock down who can edit them and review every change.
2. Group names follow a fixed convention: `aws-<account-or-team>-<permission-set>`, for example `aws-prod-payments-ProdOperator`.
3. Start from AWS job-function policies only as a baseline, then reduce permissions using Access Analyzer evidence. Permission sets accept AWS managed, customer managed, and inline policies plus a permissions boundary; the default limit is 10 managed policies per role, adjustable through Service Quotas.
4. Prefer customer managed policies referenced by name (the policy must exist in each target account) when per-account tailoring is needed; keep inline policies small.
5. Use attribute-based access control (ABAC) with IdP attributes such as team or cost center for resource scoping where it reduces the number of permission sets.
6. Elevated permission sets MUST be time-bound. Use a temporary elevated access (just-in-time) solution. AWS lists validated partner solutions (Apono, CyberArk Secure Cloud Access, Okta Access Requests, and Tenable) on its temporary elevated access page, or you can build an approval workflow that adds and removes group membership automatically. Before choosing, check how permission sets are referenced in resource policies, EKS cluster config maps, and KMS key policies.

| Permission set | Intended for | Session | Access type |
| --- | --- | --- | --- |
| ReadOnly | Anyone with a need to view resources | 4 h | Standing |
| Developer | Build and deploy in non-production | 4 h | Standing (non-prod only) |
| ProdOperator | Operate and deploy in production; no IAM, Organizations, or logging changes | 2 h | Time-bound, approved |
| SecurityAudit | Security and audit read-only | 4 h | Standing |
| NetworkAdmin | Network changes within network accounts | 2 h | Time-bound, approved |
| PlatformAdmin | Account administration excluding identity and guardrail changes | 1 h | Time-bound, approved |
| IdentityAdmin | IdC administration in the delegated administrator account | 1 h | Time-bound, approved, reviewed |
| BillingViewer | Cost and billing visibility | 4 h | Standing |

### 2.4 Workload identity with IAM

1. Workloads MUST use IAM roles: instance profiles for EC2, task roles for ECS, execution roles for Lambda, EKS Pod Identity or IRSA for Kubernetes.
2. CI/CD pipelines MUST authenticate through OIDC federation to IAM roles whose trust policies pin the provider, audience, and subject (repository and branch or environment). Stored access keys are prohibited.
3. Hybrid and on-premises workloads SHOULD use IAM Roles Anywhere.
4. IAM users are prohibited except for documented exceptions (for example a third-party system that cannot assume roles, and the sealed emergency user in 2.6). Any exception key MUST be rotated at least every 90 days and monitored for unused access.
5. Trust policies name exact principals and add conditions; cross-account trust to third parties requires an external ID and security review.
6. Teams that can create roles MUST attach the standard permissions boundary to them, and `iam:PassRole` MUST be scoped to named role ARNs and services.
7. Policies MUST NOT combine `Action: "*"` with `Resource: "*"`. Service principals in resource policies SHOULD be constrained with `aws:SourceAccount` and `aws:SourceArn`.

### 2.5 Preventive guardrails

Guardrails are layered: permissions boundaries cap what delegated roles can do, resource-based policies control access to each resource, and declarative policies enforce service configuration.

| Mechanism | What it controls | Standard use |
| --- | --- | --- |
| Declarative policies | Desired configuration state for supported services | Baseline settings for supported services, currently EC2, VPC, and EBS (for example VPC Block Public Access, public-access blocks for AMIs and snapshots, EC2 serial console access, IMDS defaults); enforced in the service control plane, including for service-linked roles |
| Permissions boundaries | Maximum permissions of a specific role or user | Cap roles created by delegated teams |
| Resource-based policies | Access to a single resource | Require `aws:PrincipalOrgID`; deny public access |

Rollout rules: test every new declarative policy or permissions boundary in a sandbox account first, review CloudTrail for denied calls, then roll out account by account. Without organization-level policies that cap member accounts, an administrator inside an account can change that account's IAM, so keep account administrators out of identity and logging permissions through the permission sets in 2.3 and detect such changes as described in 2.7.

### 2.6 Root user and break-glass access

1. **Member-account root.** Enable [centralized root access](https://aws.amazon.com/blogs/security/secure-root-user-access-for-member-accounts-in-aws-organizations) (root credentials management and privileged root actions), delete root credentials from member accounts, and perform the rare tasks that need root through short-lived, task-scoped sessions (`sts:AssumeRoot`), for example unlocking a bucket or queue policy that denies all access. Root sessions last at most 15 minutes and can only be started from the management account or the delegated administrator. Limit who can call sts:AssumeRoot, and restrict it to specific task policies with the sts:TaskPolicyArn condition key. The feature is not available in AWS GovCloud (US) or China Regions. Delegate it to the security account rather than using the management account.
2. **Management-account root.** Keep credentials sealed: unique mailbox on a managed distribution list, at least two MFA devices (hardware), stored under dual control. Any root sign-in MUST raise a high-severity alert.
3. **IdC disruption with the IdP healthy.** Follow the [AWS emergency access pattern](https://docs.aws.amazon.com/singlesignon/latest/userguide/emergency-access-planning.html): an emergency operations account holds IAM roles that can assume access roles in the critical workload accounts, and an IdP group that normally has no members controls entry. Add trusted people to the group only during an incident.
4. **IdP unavailable.** Keep one [sealed IAM user for emergency access](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-emergency-iam-user.html) in the emergency operations account, with a long random password and hardware MFA held under dual control. Any use triggers an incident and a credential reset.
5. Identify which accounts truly need emergency access (usually production and security) and test the path at least twice a year.

### 2.7 Logging, detection, and monitoring

1. An organization CloudTrail trail (all Regions, log file validation) delivers to the log archive account with write-once protection; workload account administrators have no delete rights.
2. Create organization-level IAM Access Analyzer analyzers in the security account: external access, unused access, and internal access, with findings routed through EventBridge to Security Hub and the ticketing system.
3. Alert on at minimum: root sign-in and `sts:AssumeRoot`; creation of IAM users or access keys; changes to IAM policies and role trust policies; IdC changes (permission set creation or edits, account assignments, identity source changes, delegated administrator changes); declarative policy and permissions boundary changes; disabling of logging or detection services; and GuardDuty findings that indicate credential misuse.
4. Retain identity logs for the longer of your regulatory requirement or 13 months.

## 3. Governance

Governance gives every identity decision an accountable owner, defines how access is requested, approved, reviewed, and removed, and provides one controlled path for exceptions.

### 3.1 Roles and responsibilities

R = does the work, A = accountable (one per row), C = consulted, I = informed.

| Activity | Cloud identity team | Security | Account or app owner | Line manager | IdP / HR team | Internal audit |
| --- | --- | --- | --- | --- | --- | --- |
| Own and update this standard | R | A | C | I | I | I |
| Operate IdC, permission sets, and guardrails | A/R | C | C | I | I | I |
| Approve standing access to an account | I | I | A | R | I | I |
| Approve elevated or privileged access | I | R | A | C | I | I |
| Maintain users, groups, and lifecycle in the IdP | C | I | I | R | A/R | I |
| Run access reviews | R | A | R | R | C | I |
| Approve exceptions | R | A | R | C | I | I |
| Identity incident response | R | A/R | C | I | C | I |

### 3.2 Access tiers, request, and approval

1. All access is requested through the access-request tool or ticket queue, recording requester, group or permission set, account, justification, and duration.
2. No one approves their own request, and no one approves access for a role they are also reviewing the use of.
3. Approved access is delivered by adding the person to the IdP group, never by a direct assignment, except for management-account permission sets (see 2.3).
4. Request and approval records are kept for at least the audit retention period (see 4.8).

| Tier | Examples | Approver | Duration | Review |
| --- | --- | --- | --- | --- |
| 1 Standard | ReadOnly, Developer (non-prod), BillingViewer | Line manager | Standing | Every 6 months |
| 2 Production | ProdOperator, NetworkAdmin | Account owner and manager | Time-bound, 8 h maximum per request | Quarterly |
| 3 Privileged | PlatformAdmin, IdentityAdmin, management account access | Account owner and Security | Time-bound, 4 h maximum per request | Monthly review of use |
| 4 Break-glass | Emergency operations access, sealed IAM user, management-account root | Incident commander and Security lead | Duration of the incident | Post-use review within 2 business days |

### 3.3 Least-privilege and policy standards

1. Every IAM and permission set policy change goes through a pull request with two reviewers, at least one from the identity or security team. Console edits to managed identity resources are prohibited, and drift is detected daily.
2. CI MUST run IAM Access Analyzer policy validation and custom policy checks on every policy change. Custom checks (for example, that a change grants no new access beyond the previous version, or never grants specified sensitive actions) block the merge when they fail.
3. Roles, users, and access keys with no activity for 90 days are flagged by the unused access analyzer, reviewed by the owner within 14 days, and removed or justified.
4. New broad permissions (wildcard actions, `iam:*`, `sts:AssumeRole` on `*`, `kms:*`) require Security approval and an expiry date.
5. Generate scoped policies from CloudTrail activity (Access Analyzer policy generation) when moving a workload from a broad role to a least-privilege one.

### 3.4 Naming, tagging, and ownership

1. Every account has a named owner, a security contact, and alternate contacts maintained in the Organizations account settings.
2. Naming: permission sets `PascalCase` by function; IdP groups `aws-<scope>-<permission-set>`; roles `<app>-<purpose>-role`; customer managed policies `<scope>-<purpose>-policy`.
3. Required tags on accounts, roles, and policies: `owner`, `application`, `environment`, `data-classification`, `cost-center`. Enforce with tag policies where the service supports it.

### 3.5 Change management for identity configuration

1. Identity configuration lives in separate repositories with their own pipelines: guardrails (declarative policies and permissions boundaries), IdC configuration (permission sets and assignments), and baseline IAM roles and policies.
2. Protected main branches, mandatory code owners from the identity or security team, and deployment only by a pipeline role. Humans do not hold write access to production guardrails.
3. Guardrail and IdC changes are deployed to a test account first, then promoted in stages. Tier 3 changes also need a change-advisory approval.
4. Emergency changes are allowed through the break-glass path and get a retrospective review within 2 business days.

### 3.6 Exceptions

1. An exception request names the clause being deviated from, the business reason, compensating controls, the risk owner, and an expiry.
2. Security approves; the risk owner at director level or above accepts any high-risk exception.
3. Default expiry is 90 days and the maximum is 12 months, after which the exception is re-approved or closed.
4. All exceptions go into an exception register, reviewed monthly; the count of open and overdue exceptions is a reported metric.

### 3.7 Compliance mapping

The mapping below is indicative; confirm it with your GRC team against the framework versions you are audited to.

| Control objective | Addressed in | Example framework references |
| --- | --- | --- |
| Centralized identity and strong authentication | 2.2, 2.6 | ISO 27001:2022 A.5.16, A.8.5; NIST 800-53 IA-2, IA-5; PCI DSS requirement 8 |
| Least privilege and separation of duties | 2.3, 2.4, 3.2, 3.3 | SOC 2 CC6.1 to CC6.3; ISO 27001:2022 A.5.15, A.8.2; NIST 800-53 AC-5, AC-6; PCI DSS requirement 7 |
| Account lifecycle and periodic review | 3.2, 4.1, 4.6 | ISO 27001:2022 A.5.18; NIST 800-53 AC-2 |
| Logging and monitoring of privileged activity | 2.7, 4.8 | SOC 2 CC7.2; NIST 800-53 AU-2, AU-6 |

## 4. Operational procedures

These runbooks cover the recurring and emergency identity tasks; each has a trigger, an owner, steps, and an evidence record.

### 4.1 Joiner, mover, leaver

1. **Joiner.** HR event creates the IdP account; the IdP adds the person to baseline groups for their role (typically ReadOnly). Confirm the user and groups appear in IdC through SCIM. Further access is requested under 3.2.
2. **Mover.** A role or team change removes the old role's groups within 1 business day through an IdP rule. The new manager re-approves any access that is kept.
3. **Leaver.** At termination time, disable the IdP account and revoke IdP sessions. Existing AWS role sessions stay valid until they expire, which is why standard session lengths are short (2.2). When faster cutoff is needed, apply a condition-based deny on that identity using the session token issue time (in a permission set deny statement) and test the pattern in a sandbox first.
4. Remove any IAM user, access key, or exception credential owned by the leaver, and reassign ownership of accounts, secrets, and groups they owned.
5. **Contractors and vendors.** Set an end date in the IdP at creation; the account disables itself on that date.
6. Evidence: the HR ticket, the IdP disable timestamp, and a confirmation that no IdC assignments remain.

### 4.2 Changing permission sets and guardrails

1. Open a pull request that states the change, the accounts affected (through assignments), and the rollback.
2. CI runs Access Analyzer validation and custom policy checks plus unit tests on the policy.
3. Reviewers from the identity or security team approve (3.5).
4. Deploy to a sandbox account and run the smoke tests for the affected roles.
5. For declarative policies and permissions boundaries, leave them in the sandbox account for a bake period (suggested 48 hours) and review CloudTrail for unexpected access-denied events before promoting.
6. Promote account by account. After a permission set change, reprovision it to the assigned accounts and verify the change in a representative account.
7. Rollback: revert the pull request and redeploy through the pipeline. If a guardrail is blocking an incident response, the emergency path in 4.3 applies.

### 4.3 Using break-glass access

1. **Trigger.** Allowed only when IdC or the IdP is unavailable and production or security recovery is blocked, when the pipeline cannot deploy a needed fix, or when a management-account action is unavoidable.
2. The incident commander declares the use, and a second approver from Security confirms.
3. Release the credential under dual control, or add named people to the emergency IdP group (2.6). Record start time, user, and reason in the incident ticket.
4. Take the minimum actions needed; the alert on emergency role assumption or emergency user sign-in fires automatically and stays open until the review.
5. At the end, remove people from the emergency group, or rotate the emergency user's password and re-seal the MFA device.
6. Within 2 business days, compare CloudTrail activity against the actions declared in the ticket and record findings.
7. Test the emergency path at least twice a year and after any change to it.

### 4.4 Suspected credential compromise

1. **Triage** the alert (GuardDuty finding, Access Analyzer finding, user report, or external notice) and name an incident owner.
2. **Contain.** Disable the IdP user and revoke IdP sessions. For an IAM user, deactivate the access key first and delete it only after evidence is captured. For a role session, apply a condition-based deny on session token issue time.
3. **Investigate** with CloudTrail from the first suspicious event onward. Look for persistence: new IAM users or access keys, role trust policy edits, new IdC assignments or permission sets, new identity providers, new Lambda functions or compute instances, and changes to logging.
4. **Eradicate.** Remove persistence and rotate every secret the identity could read.
5. **Recover and review.** Restore access under normal approval, write the lessons learned, and add a detective control or guardrail for the gap.
6. Preserve evidence in the log archive account, and notify according to your incident and regulatory notification policy.

### 4.5 Triaging Access Analyzer findings

| Finding | Owner | Target time | Action |
| --- | --- | --- | --- |
| External access: public resource | Account owner and Security | 24 hours | Remove the public access, or archive with a written justification if intended |
| External access: unknown account or principal | Account owner | 72 hours | Remove, or confirm the third party and record it |
| Unused role, access key, or password | Resource owner | 14 days | Disable or delete, or justify |
| Unused permissions on an active role | Resource owner | 30 days | Right-size using a generated policy |
| Internal access to critical resources | Security | Reviewed quarterly | Confirm the access path is intended |

Archive rules are allowed only for known, intended access and carry an expiry date.

### 4.6 Access reviews

1. Cadence: Tier 2 and Tier 3 quarterly (Tier 3 use monthly), Tier 1 every 6 months, third-party trust relationships and exception credentials annually.
2. The identity team exports IdP group membership, IdC account assignments, and last-activity data from CloudTrail into one review package per owner.
3. Owners attest within 10 business days; removals are executed within 5 business days. Access that is not attested within 15 days is removed.
4. Reconcile IdC assignments against the code repository each cycle. Any assignment that did not come from code is investigated.
5. Evidence: the review package, attestations, and removal tickets.

### 4.7 IdC resilience and disaster recovery

| Scenario | Impact | Response |
| --- | --- | --- |
| IdP outage | No new sign-ins; existing sessions continue until they expire | Use the sealed emergency IAM user (4.3); restore the IdP |
| IdC disruption in the primary Region | Access portal and sign-in affected | With multi-Region replication, sign in through the additional Region (update the IdP configuration for the replica, per the [AWS replication steps](https://docs.aws.amazon.com/singlesignon/latest/userguide/replicate-to-additional-region.html)); otherwise use the emergency operations account |
| SCIM provisioning failure | Stale groups; joiner and leaver lag | Alert on sync errors; fix groups in the IdP; for leavers, disable in the IdP directly and verify |
| KMS key problem for the IdC instance | Encryption-at-rest dependency affected | Alert on key state and key policy changes; limit key administrators; keep the multi-Region key configuration documented |
| Management account compromise | Organization-wide risk | Invoke the organization incident plan; use the sealed root path and escalate to AWS Support |

Keep permission sets, assignments, and guardrails in code so the configuration can be rebuilt. Run an emergency failover exercise quarterly and a regional-failure tabletop each year.

### 4.8 Metrics and audit evidence

| Metric | Target | Source |
| --- | --- | --- |
| IAM users with passwords or active keys outside the exception register | 0 | IAM credential report, Config |
| Member accounts with root credentials present | 0 | Root credentials management audit |
| Standing Tier 3 assignments | 0 | IdC account assignments |
| Accounts covered by the baseline declarative policies | 100% | AWS Organizations |
| Time from termination to IdP disable | Under 1 hour | IdP logs and HR feed |
| Access reviews completed on time | 98% or higher | Review tool |
| Public-resource findings open longer than 24 hours | 0 | Access Analyzer |
| Unused roles or keys beyond the 14-day review window | 0 | Access Analyzer |
| Overdue exceptions | 0 | Exception register |
| Break-glass uses with a completed post-use review | 100% | Incident tickets |

Evidence to retain: access requests and approvals, review attestations, the exception register, break-glass records, and pull requests for identity changes. Keep CloudTrail and identity logs for at least 13 months online and for the longest applicable regulatory period in archive.

## 5. Appendices

### A. Example policy

This is a starting point, not a drop-in policy. Test it in a sandbox account first.

**A1. Inline policy for IdC administrator permission sets (external identity source)**

Attach this as an inline policy to the permission sets IdC administrators use. AWS's own example applies the same two denies as an organization policy; this version needs none. Confirm your provisioning does not rely on the group-membership API before attaching it. See the AWS [delegated administration page](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html) for the full guidance.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BlockGroupMembershipChanges",
      "Effect": "Deny",
      "Action": ["identitystore:CreateGroupMembership"],
      "Resource": "*"
    },
    {
      "Sid": "BlockScimTokenCreation",
      "Effect": "Deny",
      "Action": ["sso-directory:CreateBearerToken"],
      "Resource": "*"
    }
  ]
}
```

### B. Checklists

**New account checklist**

- [ ] Account created with owner, security contact, and alternate contacts set
- [ ] Root credentials removed through centralized root access
- [ ] Baseline declarative policies and permissions boundaries applied and verified
- [ ] Organization CloudTrail, GuardDuty, Config, and Access Analyzer coverage confirmed
- [ ] IdP groups, permission sets, and assignments created from code
- [ ] No IAM users or access keys exist
- [ ] Required tags applied

**Quarterly operations checklist**

- [ ] Tier 2 and Tier 3 access reviews complete and removals executed
- [ ] Emergency failover exercise run and results recorded
- [ ] Exception register reviewed; overdue items closed or re-approved
- [ ] Unused access findings older than the target window cleared
- [ ] Guardrail and permission set repositories checked for drift
- [ ] Metrics in 4.8 reported to the security steering group

### C. Maturity roadmap

Four phases, each with an exit gate, move an organization from baseline controls to optimized identity operations.

&#91;embedded content: maturity roadmap · 4 phases, 4 gates\]

The month ranges are suggested starting points; adjust them to team capacity, but keep each gate.

### D. Sources

AWS documentation and announcements used for the capabilities and limits above, as of 2026-11-03. Confirm the current pages before design, because IdC and Organizations features are changing quickly.

- [IAM Identity Center: permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html)
- [IAM Identity Center: delegated administration](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html)
- [IAM Identity Center: multi-Region support](https://docs.aws.amazon.com/singlesignon/latest/userguide/multi-region-iam-identity-center.html)
- [IAM Identity Center: replicate to an additional Region](https://docs.aws.amazon.com/singlesignon/latest/userguide/replicate-to-additional-region.html)
- [AWS What's New, 29 July 2026: multi-Region support extended to the Identity Center directory](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-iam-identity-center-extends-multi-region-support-to-identity-center-directory)
- [IAM Identity Center: planning emergency access](https://docs.aws.amazon.com/singlesignon/latest/userguide/emergency-access-planning.html)
- [IAM: create an IAM user for emergency access](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-emergency-iam-user.html)
- [AWS Security Blog: secure root user access for member accounts](https://aws.amazon.com/blogs/security/secure-root-user-access-for-member-accounts-in-aws-organizations)
- [IAM Access Analyzer user guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)

* [IAM Identity Center: temporary elevated access](https://docs.aws.amazon.com/singlesignon/latest/userguide/temporary-elevated-access.html)
* [AWS News Blog: centrally managing root access](https://aws.amazon.com/blogs/aws/centrally-managing-root-access-for-customers-using-aws-organizations)
* [AWS Organizations: declarative policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html)

# AWS IAM & IAM Identity Center: Architecture Standards, Governance, and Operations

**Document Classification:** Internal — Restricted
**Document Owner:** Cloud Security & Governance
**Version:** 2.0
**Last Reviewed:** November 3, 2026
**Next Review:** November 3, 2027
**Approver:** Chief Information Security Officer (CISO)
**Author:** @Rachana

---

## Document Control

| Version | Date | Author | Reviewer | Approver | Change Summary |
|---------|------|--------|----------|----------|----------------|
| 1.0 | 2026-11-03 | @Rachana | Cloud Architecture | CISO | Initial baseline |
| 2.0 | 2026-11-03 | @Rachana | CISO Office | CISO | Enterprise enhancement with policy/permission set best practices |

### Distribution List
- Cloud Platform Engineering
- Cloud Security Operations
- Identity & Access Management Team
- Enterprise Architecture
- Internal Audit
- Compliance & Risk
- DevSecOps Engineering

### Related Documents
- Enterprise Information Security Policy
- Identity & Access Management Policy
- AWS Organizations and Account Governance Standard
- Change Management Policy
- Incident Response Plan
- Data Classification Standard

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Purpose, Scope, and Principles](#2-purpose-scope-and-principles)
3. [Architecture Standards](#3-architecture-standards)
4. [Policy and Permission Set Best Practices](#4-policy-and-permission-set-best-practices)
5. [Governance](#5-governance)
6. [Administration](#6-administration)
7. [Operational Procedures](#7-operational-procedures)
8. [Automation and Tooling Standards](#8-automation-and-tooling-standards)
9. [Training and Awareness](#9-training-and-awareness)
10. [Appendices](#10-appendices)

---

## 1. Executive Summary

This document establishes the **enterprise architecture, governance, and operational standards** for AWS Identity and Access Management (IAM) and AWS IAM Identity Center (IdC). It further defines **best practices around policies and permission sets, governance, and administration** that all teams operating in AWS must follow.

Identity is the **primary security perimeter** in cloud environments. The majority of cloud security incidents involve the misuse or compromise of identity credentials. This standard provides the controls necessary to:

- **Minimize the attack surface** associated with privileged access
- **Ensure consistent, auditable identity practices** across business units
- **Satisfy regulatory and compliance obligations** (SOX, SOC 2, PCI-DSS, HIPAA, ISO 27001, GDPR)
- **Enable business velocity** through controlled self-service and automation

### 1.1 What This Document Defines

| Area | Scope |
|------|-------|
| **Architecture Standards** | How IAM and IAM Identity Center are designed, deployed, and integrated |
| **Policies and Permission Sets** | Design principles, naming conventions, authoring rules, reuse patterns |
| **Governance** | Roles and responsibilities, approval workflows, change management, exceptions |
| **Administration** | Day-to-day operation of IdC and IAM, delegated administration, lifecycle |
| **Operational Procedures** | Joiner/mover/leaver, break-glass, incident response, access reviews |
| **Monitoring and Auditing** | Logging, drift detection, Access Analyzer triage, evidence retention |

### 1.2 Intended Audience

Cloud architects, platform engineers, security engineers, IAM team, DevSecOps, internal audit, compliance, and account owners.

### 1.3 Enforcement

Adherence to this standard is **mandatory**. Non-compliance may result in:
- Blocked deployments through pipeline policy checks
- Automated remediation of drifted configurations
- Risk acceptance workflows (Section 5.6)
- Escalation to the CISO office for repeated violations

---

## 2. Purpose, Scope, and Principles

This standard governs human and workload identity in AWS through IAM and IAM Identity Center. Every access path **MUST** be centrally managed, least-privilege, short-lived, and auditable.

### 2.1 Scope

**In Scope**
- All AWS accounts under the enterprise AWS Organization
- All human access (employees, contractors, vendors, auditors)
- All workload access (applications, services, pipelines)
- IAM, IdC, declarative policies, Access Analyzer, CloudTrail
- Federation (SAML 2.0, OIDC) with the enterprise IdP

**Out of Scope**
- Application end-user identity (Amazon Cognito for customer identity)
- The upstream IdP's internal governance
- Database engine-level authentication
- Kubernetes RBAC inside Amazon EKS clusters

### 2.2 Language Conventions

| Term | Meaning |
|------|---------|
| **MUST / MUST NOT** | Mandatory; deviations require an approved exception (Section 5.6) |
| **SHOULD** | Recommended; requires a documented reason to skip |
| **MAY** | Optional |

### 2.3 Guiding Principles

1. Humans **MUST** sign in through IdC. IAM users for people are prohibited.
2. Workloads **MUST** assume IAM roles. Long-lived access keys **MUST NOT** be used.
3. All credentials **MUST** be temporary.
4. Access **MUST** be granted to groups, never to individuals.
5. Permissions **MUST** be reduced to what evidence shows is used.
6. Preventive controls **MUST** be in place before an account receives workloads.
7. Self-approval is prohibited. Workload-account administrators **MUST NOT** disable central logging or guardrails.
8. Identity configuration **MUST** be code: version-controlled, peer-reviewed, pipeline-deployed.
9. Identity activity **MUST** be logged centrally and immutably, with alerting.
10. Break-glass access **MUST** exist, be tested, and be monitored.
11. Identity controls **MUST** be designed to **fail closed** — if the control cannot be evaluated, access is denied.
12. Vendor and third-party access **MUST** be time-bound, scoped, and reviewed quarterly.

### 2.4 Measurable Objectives

| # | Objective | Target | Measurement |
|---|-----------|--------|-------------|
| 1 | Zero long-lived credentials for humans | 100% federated | IAM credential report |
| 2 | MFA on privileged operations | 100% coverage | CloudTrail audit |
| 3 | Least-privilege permission sets | ≥ 95% compliance | Access Analyzer |
| 4 | Standard access request fulfillment | ≤ 1 business hour | Ticketing SLA |
| 5 | Zero critical IAM audit findings | 0 findings | Internal/external audit |
| 6 | IAM resources via IaC | 100% | Pipeline coverage |
| 7 | Mean time to revoke on termination | ≤ 1 hour | HR → IdP timestamp |
| 8 | Access review completion | ≥ 98% on time | Review tool |

---

## 3. Architecture Standards

### 3.1 Reference Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         AUTHENTICATION PLANE                          │
│                                                                       │
│   ┌───────────┐    SAML 2.0    ┌─────────────────┐                   │
│   │  Humans   │ ───────────▶   │  Corporate IdP  │                   │
│   │ (Browser) │                │ (Okta/Entra ID) │                   │
│   └───────────┘                └────────┬────────┘                   │
│                                         │ SCIM 2.0                   │
│                                         ▼                             │
│                              ┌─────────────────────┐                 │
│                              │ IAM Identity Center │                 │
│                              │   (Org Instance)    │                 │
│                              └──────────┬──────────┘                 │
│                                         │                             │
│   ┌───────────┐    OIDC      ┌──────────▼──────────┐                 │
│   │  CI/CD    │ ───────────▶ │   IAM Roles         │                 │
│   │ Pipelines │              │   (in each account) │                 │
│   └───────────┘              └──────────┬──────────┘                 │
├─────────────────────────────────────────┼─────────────────────────────┤
│                   AUTHORIZATION PLANE   ▼                              │
│   ┌─────────────────────────────────────────────────────────┐        │
│   │        Preventive Guardrails (layered)                   │        │
│   │   • Declarative Policies                                 │        │
│   │   • Permissions Boundaries                               │        │
│   │   • Resource-based Policies                              │        │
│   │   • Identity-based Policies                              │        │
│   └─────────────────────────────────────────────────────────┘        │
├────────────────────────────────────────────────────────────────────────┤
│                     DETECTIVE PLANE                                     │
│   ┌────────────┐  ┌──────────────┐  ┌──────────┐  ┌──────────────┐   │
│   │ CloudTrail │  │Access Analyzer│  │GuardDuty │  │ Security Hub │   │
│   └────────────┘  └──────────────┘  └──────────┘  └──────────────┘   │
└───────────────────────────────────────────────────────────────────────┘
```

### 3.2 Organization and Account Structure

1. A single AWS Organization with all features enabled **MUST** be used.
2. The management account **MUST** hold billing and Organizations only — no workloads.
3. Administration of IdC, Access Analyzer, Security Hub, GuardDuty, and CloudFormation StackSets **MUST** be delegated to dedicated member accounts.
4. Dedicated accounts **MUST** exist for log archive, security tooling, identity administration, and emergency operations.
5. A written **account ownership record** **MUST** exist for every account.

### 3.3 Identity Source and IAM Identity Center

1. Workforce access **MUST** use an IdC organization instance. Account instances **MUST NOT** be used for account access.
2. The IdC primary Region **MUST** be chosen deliberately — it cannot be swapped later.
3. One authoritative corporate IdP (Entra ID or Okta) is the identity source, with SCIM provisioning.
4. MFA **MUST** be enforced at the IdP; privileged groups **MUST** use phishing-resistant MFA (FIDO2 or passkeys).
5. The IdC delegated administrator account **MUST** have deny statements for `identitystore:CreateGroupMembership` and `sso-directory:CreateBearerToken` to prevent IdC admins from granting themselves access.
6. IdC configuration administration **MUST** be separated from permission set and assignment administration.
7. **Session lengths:** 1 hour for privileged permission sets, ≤ 4 hours for others, ≤ 8 hours portal session.
8. Production-critical organizations **SHOULD** enable IdC multi-Region replication.
9. SCIM provisioning health **MUST** be monitored; failures older than 1 hour generate an alert.
10. The SCIM bearer token **MUST** be rotated at least every 180 days.

### 3.4 Workload Identity with IAM

1. Workloads **MUST** use IAM roles:
   - EC2 → instance profiles
   - ECS → task roles
   - Lambda → execution roles
   - Kubernetes → EKS Pod Identity or IRSA
2. CI/CD pipelines **MUST** use OIDC federation with trust policies pinning provider, audience, and subject.
3. Hybrid workloads **SHOULD** use IAM Roles Anywhere.
4. IAM users are prohibited except for documented exceptions. Exception keys **MUST** be rotated every 90 days.
5. Trust policies **MUST** name exact principals and include conditions (`aws:SourceAccount`, `aws:SourceArn`, `sts:ExternalId`).
6. `iam:PassRole` **MUST** be scoped to named role ARNs and services.
7. Policies **MUST NOT** combine `Action: "*"` with `Resource: "*"`.

### 3.5 Preventive Guardrails

| Mechanism | Controls | Standard Use |
|-----------|----------|--------------|
| **Declarative policies** | Service configuration state | VPC Block Public Access, EBS encryption, IMDS defaults |
| **Permissions boundaries** | Max permissions of a role/user | Cap roles created by delegated teams |
| **Resource-based policies** | Access to a single resource | Require `aws:PrincipalOrgID`, deny public access |

**Rollout rule:** Test every new declarative policy or boundary in a sandbox, review CloudTrail for denied calls, then roll out account by account.

### 3.6 Root User and Break-Glass Access

1. **Member-account root:** Enable centralized root access; delete root credentials from member accounts. Use `sts:AssumeRoot` for rare tasks (max 15 minutes).
2. **Management-account root:** Credentials sealed with hardware MFA under dual control; any sign-in raises a high-severity alert.
3. **IdC disruption with IdP healthy:** Use emergency operations account with IAM roles controlled by a normally-empty IdP group.
4. **IdP unavailable:** One sealed IAM user for emergency access in the emergency ops account.
5. The emergency path **MUST** be tested at least twice a year.

### 3.7 Logging, Detection, and Monitoring

1. Organization CloudTrail (all Regions, log file validation) delivers to log archive with write-once protection.
2. Create organization-level Access Analyzer analyzers in the security account: external, unused, and internal.
3. **Alert minimums:** root sign-in and `sts:AssumeRoot`, IAM user/key creation, IAM policy changes, role trust policy edits, IdC changes, declarative policy and boundary changes, disabling of logging/detection, GuardDuty credential findings.
4. Retain identity logs for the longer of your regulatory requirement or 13 months.

---

## 4. Policy and Permission Set Best Practices

This section defines authoring and operational standards for all IAM policies, permissions boundaries, and IdC permission sets.

### 4.1 Design Principles

1. **Least privilege by evidence.** Start from the most restrictive policy that could plausibly work, then expand only where CloudTrail or Access Analyzer evidence shows a required action is being denied.
2. **Prefer identity-based policies for people, resource-based policies for shared resources.** Resource-based policies make sharing boundaries explicit and auditable.
3. **Composition over duplication.** A permission set **SHOULD** be composed of small, reusable customer managed policies rather than one large inline policy.
4. **Explicit over implicit.** Every grant **MUST** name the actions and resources it covers; implicit allows via wildcards are prohibited.
5. **Deny beats allow.** Where a sensitive action must never be performed by a given role, add an explicit `Deny` even if no `Allow` exists today.
6. **Human-readable Sids.** Every statement **MUST** have a `Sid` that describes its intent (e.g., `AllowReadFromPaymentsBucket`).
7. **Scope with conditions.** Use condition keys (`aws:SourceIp`, `aws:RequestedRegion`, `aws:ResourceTag`, `aws:PrincipalTag`, `aws:MultiFactorAuthPresent`) to narrow grants where possible.

### 4.2 Policy Authoring Rules

| Rule | Requirement |
|------|-------------|
| Wildcards in `Action` | Prohibited except in `AWSAdministratorAccess` |
| Wildcards in `Resource` | Prohibited unless the action does not support resource-level permissions |
| Combining `"Action": "*"` with `"Resource": "*"` | **MUST NOT** appear outside break-glass |
| Condition keys for sensitive actions | Required for `iam:*`, `kms:*`, `s3:Delete*`, `secretsmanager:*`, `ec2:TerminateInstances` |
| MFA condition (`aws:MultiFactorAuthPresent`) | Required in all privileged permission sets |
| Policy type preference | Customer managed > AWS managed > inline |
| Managed policy size | ≤ 6,144 characters (6 KB soft limit); split into multiple policies if needed |
| Inline policies | Allowed only for role-specific logic that will never be reused |
| Review cadence | At least annually or on material change |
| Deprecation of unused policies | Policies not attached to any entity for 90+ days **MUST** be deleted |

### 4.3 Permission Set Standards

#### 4.3.1 Catalog of Standard Permission Sets

| Permission Set | Intended Use | Session | Access Type | MFA |
|----------------|-------------|---------|-------------|-----|
| `ReadOnly` | View-only access across accounts | 4 h | Standing | ✅ |
| `Developer` | Build/deploy in non-production | 4 h | Standing (non-prod) | ✅ |
| `ProdOperator` | Operate production; no IAM/Org/log changes | 2 h | Time-bound, approved | ✅ |
| `SecurityAudit` | Security team read-only | 4 h | Standing | ✅ |
| `NetworkAdmin` | VPC, TGW, Route53 within network accounts | 2 h | Time-bound, approved | ✅ |
| `DatabaseAdmin` | RDS/DynamoDB administration | 2 h | Time-bound, approved | ✅ |
| `PlatformAdmin` | Account administration (no identity/guardrails) | 1 h | Time-bound, approved | ✅ |
| `IdentityAdmin` | IdC administration (delegated admin account) | 1 h | Time-bound, approved, reviewed | ✅ FIDO2 |
| `BillingViewer` | Cost and billing visibility | 4 h | Standing | ✅ |
| `AWSAdministratorAccess` | Emergency break-glass only | 1 h | Time-bound, dual-approver | ✅ FIDO2 |

#### 4.3.2 Permission Set Design Rules

| Rule | Requirement |
|------|-------------|
| Managed via | Terraform / CloudFormation (no console changes) |
| Console-based changes | Prohibited; drift detection reverts them |
| Permissions boundary | **MUST** be attached to all developer-creatable roles |
| Managed policy count | Default limit 10; keep ≤ 8 to allow room for growth |
| Inline session policies | Prohibited in production permission sets |
| Required tags | `Owner`, `Environment`, `DataClassification`, `Tier` |
| Naming | PascalCase by function (e.g., `DeveloperAccess`) |
| Documentation | Each permission set **MUST** have a one-page design doc in the repo |

#### 4.3.3 Attribute-Based Access Control (ABAC)

Where ABAC reduces the number of permission sets:

- Use IdP attributes (`Department`, `CostCenter`, `Project`) propagated via SAML to IdC.
- Pair `aws:PrincipalTag/<key>` with `aws:ResourceTag/<key>` for scope.
- Tag enforcement **MUST** be done with a tag policy; untagged resources default-deny access via boundary.

### 4.4 Permissions Boundaries

Permissions boundaries define the **maximum** permissions an entity may receive and are mandatory for:

- All developer-created IAM roles
- All service roles created outside IaC
- All CI/CD-created roles

**Reference boundary standard:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowServiceScopeForDevelopers",
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "dynamodb:*",
        "lambda:*",
        "logs:*",
        "sqs:*",
        "sns:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyIdentityAndOrgChanges",
      "Effect": "Deny",
      "Action": [
        "iam:*",
        "organizations:*",
        "account:*",
        "sso:*",
        "identitystore:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyLoggingTampering",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "config:DeleteConfigurationRecorder",
        "config:StopConfigurationRecorder",
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromMasterAccount"
      ],
      "Resource": "*"
    }
  ]
}
```

### 4.5 Reference Least-Privilege Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadFromPaymentsBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::prod-payments-data",
        "arn:aws:s3:::prod-payments-data/*"
      ],
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" },
        "StringEquals": { "aws:RequestedRegion": "us-east-1" }
      }
    },
    {
      "Sid": "DenyIfNotEncrypted",
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::prod-payments-data/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

### 4.6 Trust Policy Standards

Trust policies **MUST**:

- Use explicit principals (no `"Principal": "*"`)
- Include `aws:SourceAccount` and `aws:SourceArn` conditions for service principals
- Include `sts:ExternalId` for cross-account third-party roles
- Specify `aws:MultiFactorAuthPresent` for human `AssumeRole` operations

**Reference service role trust policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": { "aws:SourceAccount": "123456789012" },
      "ArnLike": {
        "aws:SourceArn": "arn:aws:lambda:us-east-1:123456789012:function:prod-*"
      }
    }
  }]
}
```

**Reference OIDC trust policy (GitHub Actions):**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
      }
    }
  }]
}
```

### 4.7 Policy Lifecycle Management

| Stage | Action | Owner |
|-------|--------|-------|
| **Design** | Draft in PR with Sid, condition keys, and intent | Developer |
| **Validate** | CI runs Access Analyzer validation + custom checks | Pipeline |
| **Review** | 2 approvals (1 from identity/security) | Reviewers |
| **Deploy** | Pipeline applies via Terraform | Pipeline |
| **Verify** | Smoke test; CloudTrail scan for denies | Developer |
| **Monitor** | Last-accessed data reviewed quarterly | Owner |
| **Right-size** | Unused permissions removed via Access Analyzer policy generation | Owner |
| **Retire** | Unattached policies deleted after 90 days | Identity team |

---

## 5. Governance

Governance gives every identity decision an accountable owner, defines how access is requested, approved, reviewed, and removed, and provides one controlled path for exceptions.

### 5.1 Roles and Responsibilities (RACI)

**R** = does the work, **A** = accountable (one per row), **C** = consulted, **I** = informed.

| Activity | Cloud Identity Team | Security | Account/App Owner | Line Manager | IdP/HR Team | Internal Audit |
|----------|---------------------|----------|-------------------|--------------|-------------|----------------|
| Own and update this standard | R | A | C | I | I | I |
| Operate IdC, permission sets, guardrails | A/R | C | C | I | I | I |
| Approve standing access to an account | I | I | A | R | I | I |
| Approve elevated/privileged access | I | R | A | C | I | I |
| Maintain users, groups, lifecycle in IdP | C | I | I | R | A/R | I |
| Run access reviews | R | A | R | R | C | I |
| Approve exceptions | R | A | R | C | I | I |
| Identity incident response | R | A/R | C | I | C | I |
| Policy and permission set authoring | R | C | R | I | I | I |
| Policy/permission set review | A/R | R | C | I | I | I |

### 5.2 Access Tiers, Request, and Approval

1. All access **MUST** be requested through the access-request tool or ticket queue, recording requester, group/permission set, account, justification, and duration.
2. No one approves their own request, and no one approves access for a role they are also reviewing the use of.
3. Approved access **MUST** be delivered by adding the person to the IdP group — never by a direct assignment (except management-account permission sets).
4. Request and approval records **MUST** be kept for at least the audit retention period (Section 7.8).

| Tier | Examples | Approver | Duration | Review |
|------|----------|----------|----------|--------|
| **1 Standard** | ReadOnly, Developer (non-prod), BillingViewer | Line manager | Standing | Every 6 months |
| **2 Production** | ProdOperator, NetworkAdmin | Account owner + manager | Time-bound, ≤ 8 h per request | Quarterly |
| **3 Privileged** | PlatformAdmin, IdentityAdmin, mgmt account | Account owner + Security | Time-bound, ≤ 4 h per request | Monthly review of use |
| **4 Break-glass** | Emergency ops, sealed IAM user, mgmt root | Incident commander + Security lead | Duration of incident | Post-use review within 2 business days |

### 5.3 Least-Privilege and Policy Standards

1. Every IAM and permission set policy change **MUST** go through a pull request with two reviewers (at least one from identity/security).
2. Console edits to managed identity resources are prohibited; drift is detected daily.
3. CI **MUST** run IAM Access Analyzer policy validation and custom policy checks on every change.
4. Custom checks (no new access beyond previous version, no sensitive-action grants) **MUST** block merge on failure.
5. Roles, users, and access keys with no activity for 90 days **MUST** be flagged, reviewed by owner within 14 days, and removed or justified.
6. New broad permissions (wildcard actions, `iam:*`, `sts:AssumeRole` on `*`, `kms:*`) require Security approval and an expiry date.
7. Scoped policies **MUST** be generated from CloudTrail activity when migrating a workload from a broad role to least privilege.

### 5.4 Naming, Tagging, and Ownership

1. Every account **MUST** have a named owner, security contact, and alternate contacts.
2. **Naming conventions:**
   - Permission sets: PascalCase by function (`DeveloperAccess`)
   - IdP groups: `aws-

### 5.4 Naming, Tagging, and Ownership

1. Every account **MUST** have a named owner, security contact, and alternate contacts maintained in Organizations account settings.
2. **Naming conventions:**
   - Permission sets: PascalCase by function (`DeveloperAccess`, `ProdOperator`)
   - IdP groups: `aws-<scope>-<permission-set>` (`aws-prod-payments-ProdOperator`)
   - IAM roles: `<app>-<purpose>-role` (`payments-lambda-exec-role`)
   - Customer managed policies: `<scope>-<purpose>-policy` (`prod-s3-paymentdata-ro-policy`)
   - Permissions boundaries: `<env>-<scope>-boundary` (`prod-developer-boundary`)
3. **Required tags** on accounts, roles, policies, and permission sets:

| Tag Key | Required Values |
|---------|-----------------|
| `owner` | Email of named owner |
| `application` | Application or workload identifier |
| `environment` | `prod`, `nonprod`, `dev`, `sandbox` |
| `data-classification` | `public`, `internal`, `confidential`, `restricted` |
| `cost-center` | Finance cost center code |
| `tier` | `1`, `2`, `3`, `4` (access tier per 5.2) |

4. Tag policies **MUST** be enforced where the service supports it; untagged resources are blocked at creation time.

### 5.5 Change Management for Identity Configuration

1. Identity configuration **MUST** live in separate repositories with dedicated pipelines:
   - **Guardrails repo** — declarative policies and permissions boundaries
   - **IdC repo** — permission sets and account assignments
   - **IAM baseline repo** — baseline roles and policies deployed to every account

2. **Branch protection:**
   - `main` branch is protected
   - Code owners from identity or security team are mandatory reviewers
   - Deployment is only via the pipeline role; humans do not hold write access to production guardrails
   - Signed commits are required for all identity repos

3. **Deployment stages:**
   - Guardrail and IdC changes **MUST** be deployed to a test account first
   - A bake period of 48 hours is applied before promotion to production
   - CloudTrail is reviewed for unexpected `AccessDenied` events during bake
   - Promotion proceeds account by account, not organization-wide

4. **Tier 3 changes** also require Change Advisory Board (CAB) approval.

5. **Emergency changes** are allowed through the break-glass path (Section 7.3) and receive a retrospective review within 2 business days.

### 5.6 Exceptions and Risk Acceptance

1. An exception request **MUST** name:
   - The clause being deviated from
   - The business reason
   - Compensating controls
   - The risk owner (director level or above for high-risk)
   - An expiry date

2. **Approval workflow:**
   - Security approves all exceptions
   - Risk owner at director level or above accepts any high-risk exception
   - CISO approval required for exceptions affecting break-glass, root access, or org-level guardrails

3. **Validity:**
   - Default expiry: 90 days
   - Maximum validity: 12 months
   - Re-approval required at expiry; auto-close if not renewed

4. **Register and reporting:**
   - All exceptions go into a central exception register
   - Reviewed monthly by the security governance board
   - Count of open and overdue exceptions is a reported metric (Section 7.8)

### 5.7 Compliance Mapping

The mapping below is indicative; confirm with your GRC team against the framework versions you are audited to.

| Control Objective | Addressed In | Framework References |
|-------------------|--------------|---------------------|
| Centralized identity and strong authentication | 3.3, 3.6 | ISO 27001:2022 A.5.16, A.8.5; NIST 800-53 IA-2, IA-5; PCI DSS req. 8 |
| Least privilege and separation of duties | 3.4, 4, 5.2, 5.3 | SOC 2 CC6.1–CC6.3; ISO 27001:2022 A.5.15, A.8.2; NIST 800-53 AC-5, AC-6; PCI DSS req. 7 |
| Account lifecycle and periodic review | 5.2, 7.1, 7.6 | ISO 27001:2022 A.5.18; NIST 800-53 AC-2 |
| Logging and monitoring of privileged activity | 3.7, 7.8 | SOC 2 CC7.2; NIST 800-53 AU-2, AU-6 |
| Change management for identity | 5.5 | SOC 2 CC8.1; ISO 27001:2022 A.8.32 |
| Incident response for identity | 7.4 | SOC 2 CC7.4; NIST 800-53 IR-4, IR-6 |
| Vendor and third-party access | 2.3 (principle 12), 5.2 Tier 2 | SOC 2 CC9.2; ISO 27001:2022 A.5.19 |

---

## 6. Administration

Administration covers the day-to-day operation of IdC and IAM. These standards ensure that the people and pipelines managing identity do so predictably, safely, and auditably.

### 6.1 Delegated Administration Model

| Function | Delegated To | Permission Set |
|----------|--------------|----------------|
| IdC permission set and assignment administration | Identity administration account | `IdentityAdmin` |
| IdC configuration (identity source, SCIM, session) | Identity administration account | `IdentityConfigAdmin` (separate) |
| IAM Access Analyzer organization administration | Security tooling account | `SecurityAdmin` |
| Security Hub organization administration | Security tooling account | `SecurityAdmin` |
| GuardDuty organization administration | Security tooling account | `SecurityAdmin` |
| CloudFormation StackSets | Platform account | `PlatformAdmin` |
| Logging (CloudTrail org trail) | Log archive account | `LoggingAdmin` |

**Rules:**
1. The management account **MUST NOT** be used for day-to-day identity administration.
2. The identity administration account **MUST** separate permission set administration from configuration administration (two distinct permission sets).
3. All administrator permission sets **MUST** include the deny statements from Appendix A to prevent self-escalation.
4. Access to administrator permission sets is **Tier 3** and reviewed monthly.

### 6.2 Permission Set Lifecycle

| Phase | Action | Owner | Evidence |
|-------|--------|-------|----------|
| **Request** | Need identified; proposal in design doc | Requesting team | Design doc in repo |
| **Design** | Draft permission set with policies, boundary, session | Identity team | PR with policy JSON |
| **Review** | 2 approvals; Access Analyzer validation passes | Identity + Security | PR approvals |
| **Deploy to sandbox** | Pipeline deploys to test account | Pipeline | Deployment logs |
| **Smoke test** | Validate expected access and expected denies | Identity team | Test report |
| **Promote** | Deploy account-by-account | Pipeline | Deployment logs |
| **Operate** | Monitor usage, right-size via Access Analyzer | Owner | Quarterly review |
| **Retire** | Remove assignments, delete permission set | Identity team | Change ticket |

### 6.3 Group and Membership Administration

1. Groups **MUST** be managed in the IdP (not in IdC built-in directory).
2. Group membership changes **MUST** flow through the access request workflow (Section 5.2).
3. Direct membership changes in the IdP by administrators are prohibited; any such change triggers an alert.
4. Group ownership **MUST** be recorded in the IdP; orphaned groups are deleted after 30 days.
5. Group naming **MUST** follow Section 5.4 conventions.

### 6.4 SCIM Operations

1. SCIM provisioning **MUST** be configured between the IdP and IdC.
2. The SCIM endpoint and bearer token **MUST** be stored in a secrets manager; access to the token is Tier 3.
3. Token rotation **MUST** occur every 180 days or on known compromise.
4. SCIM sync health **MUST** be monitored:
   - Failures older than 1 hour → alert to identity team
   - Full-sync anomalies (>20% delta) → alert to security
5. Manual user/group creation in IdC is prohibited while SCIM is active.

### 6.5 Credential Hygiene

| Credential Type | Lifecycle | Rotation | Owner |
|-----------------|-----------|----------|-------|
| IdC session credentials | Auto-expiring (1–12h) | N/A | AWS-managed |
| IAM access keys (exception users) | 90 days max | Mandatory every 90 days | Owner |
| OIDC federation (no stored secret) | Per-session | N/A | AWS-managed |
| Cross-account `ExternalId` | Per third-party | Annually or on contract change | Account owner |
| SCIM bearer token | 180 days | Mandatory every 180 days | Identity team |
| Service account passwords (if any) | 90 days | Via secrets manager rotation | App owner |
| Break-glass IAM user password | Rotated on each use | On every emergency event | Security |
| Break-glass MFA device | Replaced on each use | On every emergency event | Security |

### 6.6 Pipeline and Automation Roles

1. All CI/CD roles **MUST** use OIDC federation; no stored access keys.
2. Pipeline roles **MUST** have:
   - A permissions boundary (`pipeline-boundary`)
   - Trust policies pinned to repository + branch/environment
   - Explicit `aws:SourceIdentity` requirements where supported
3. Pipeline roles **MUST** be in a dedicated IAM path (e.g., `/automation/`) for easy filtering.
4. Pipeline role usage is reviewed quarterly; unused roles are decommissioned.

### 6.7 Drift Detection and Remediation

1. Drift detection **MUST** run daily against all identity repositories.
2. **Detected drift triggers:**
   - PR change outside pipeline → P2 alert to identity team
   - Permission set change outside IaC → P1 alert to security + identity
   - Guardrail disabled → P0 alert, auto-remediation attempted
3. Auto-remediation applies for:
   - CloudTrail disabled → re-enabled
   - Guardrails removed → re-applied
   - Permission set changes → reverted on next pipeline run
4. Repeated drift from the same actor is escalated to management.

### 6.8 Capacity and Quotas

| Resource | Default | Monitored At | Action |
|----------|---------|--------------|--------|
| Managed policies per role | 10 | 8 | Increase via Service Quotas |
| Permission sets per IdC instance | 500 | 400 | Review for consolidation |
| Groups per IdC instance | 100,000 | N/A | Monitor only |
| Users per IdC instance | 100,000 | N/A | Monitor only |
| Account assignments per permission set | 100,000 | N/A | Monitor only |
| IAM roles per account | 1,000 | 800 | Service Quota increase |
| Trust policy size | 2,048 chars | 1,500 | Refactor |
| Managed policy size | 6,144 chars | 5,000 | Split policy |

---

## 7. Operational Procedures

These runbooks cover the recurring and emergency identity tasks; each has a trigger, an owner, steps, and an evidence record.

### 7.1 Joiner, Mover, Leaver (JML)

**Joiner:**
1. HR event creates the IdP account.
2. IdP adds the person to baseline groups for their role (typically ReadOnly).
3. Identity team confirms the user and groups appear in IdC via SCIM.
4. Further access is requested under Section 5.2.
5. **Evidence:** HR ticket, SCIM sync log, baseline group assignment confirmation.

**Mover:**
1. A role or team change in the IdP triggers removal of old role groups within 1 business day.
2. The new manager re-approves any access that is kept.
3. Access tied to the old role but needed temporarily during transition requires explicit extension request.
4. **Evidence:** IdP change log, re-approval tickets.

**Leaver:**
1. HR termination event disables the IdP account and revokes IdP sessions.
2. Existing AWS role sessions remain valid until expiry (hence short session durations in 3.3).
3. For immediate cutoff, apply a condition-based deny on that identity using session token issue time.
4. Any IAM user, access key, or exception credential owned by the leaver **MUST** be removed.
5. Ownership of accounts, secrets, and groups owned by the leaver **MUST** be reassigned.
6. **Target SLA:** IdP disable within 1 hour of HR event.
7. **Evidence:** HR ticket, IdP disable timestamp, confirmation that no IdC assignments remain, ownership transfer record.

**Contractors and Vendors:**
1. End date **MUST** be set in the IdP at creation.
2. Account auto-disables on that date.
3. Quarterly review of all contractor accounts for currency.

### 7.2 Changing Permission Sets and Guardrails

1. Open a PR stating the change, affected accounts (via assignments), and rollback plan.
2. CI runs:
   - Access Analyzer policy validation
   - Custom policy checks (no new access, no sensitive-action grants)
   - Unit tests on policy JSON
3. Reviewers from identity or security approve per Section 5.5.
4. Deploy to sandbox account; run smoke tests for affected roles.
5. For declarative policies and permissions boundaries: 48-hour bake period; review CloudTrail for unexpected denies.
6. Promote account by account. After permission set change, re-provision to assigned accounts and verify in a representative account.
7. **Rollback:** Revert PR and redeploy via pipeline. If a guardrail is blocking incident response, the emergency path (Section 7.3) applies.

### 7.3 Using Break-Glass Access

**Trigger:** Only when
- IdC or the IdP is unavailable and production or security recovery is blocked
- The pipeline cannot deploy a needed fix
- A management-account action is unavoidable

**Procedure:**

### 7.3 Using Break-Glass Access

**Trigger:** Only when
- IdC or the IdP is unavailable and production or security recovery is blocked
- The pipeline cannot deploy a needed fix
- A management-account action is unavoidable

**Procedure:**
1. The incident commander declares the use; a second approver from Security confirms.
2. Release the credential under dual control, or add named people to the emergency IdP group (Section 3.6).
3. Record start time, user, and reason in the incident ticket.
4. Take the minimum actions needed; the alert on emergency role assumption or emergency user sign-in fires automatically and stays open until the review.
5. At the end:
   - Remove people from the emergency group, OR
   - Rotate the emergency user's password and re-seal the MFA device.
6. Within 2 business days, compare CloudTrail activity against the actions declared in the ticket and record findings.
7. Test the emergency path at least twice a year and after any change to it.

**Evidence to retain:**
- Incident ticket with start/end times and declared actions
- Dual-control approval record
- CloudTrail event export covering the session
- Post-use review document

### 7.4 Suspected Credential Compromise

1. **Triage** the alert (GuardDuty finding, Access Analyzer finding, user report, or external notice) and name an incident owner.
2. **Contain:**
   - Disable the IdP user and revoke IdP sessions.
   - For an IAM user: deactivate the access key first; delete only after evidence is captured.
   - For a role session: apply a condition-based deny on session token issue time.
3. **Investigate** with CloudTrail from the first suspicious event onward. Look for persistence:
   - New IAM users or access keys
   - Role trust policy edits
   - New IdC assignments or permission sets
   - New identity providers
   - New Lambda functions or compute instances
   - Changes to logging configuration
4. **Eradicate.** Remove persistence and rotate every secret the identity could read.
5. **Recover and review.** Restore access under normal approval, write lessons learned, and add a detective control or guardrail for the gap.
6. Preserve evidence in the log archive account; notify according to your incident and regulatory notification policy.

**Reference timing targets:**

| Phase | Target |
|-------|--------|
| Detection → Triage | ≤ 15 minutes |
| Triage → Containment | ≤ 30 minutes |
| Containment → Eradication | ≤ 4 hours |
| Eradication → Recovery | ≤ 24 hours |
| Lessons learned document | ≤ 5 business days |

### 7.5 Triaging Access Analyzer Findings

| Finding | Owner | Target Time | Action |
|---------|-------|-------------|--------|
| External access: public resource | Account owner + Security | 24 hours | Remove public access, or archive with written justification if intended |
| External access: unknown account or principal | Account owner | 72 hours | Remove, or confirm third party and record it |
| Unused role, access key, or password | Resource owner | 14 days | Disable or delete, or justify |
| Unused permissions on an active role | Resource owner | 30 days | Right-size using generated policy |
| Internal access to critical resources | Security | Quarterly review | Confirm access path is intended |

**Archive rules** are allowed only for known, intended access and **MUST** carry an expiry date.

### 7.6 Access Reviews

1. **Cadence:**
   - Tier 2 and Tier 3: quarterly (Tier 3 use reviewed monthly)
   - Tier 1: every 6 months
   - Third-party trust relationships and exception credentials: annually

2. **Preparation:** Identity team exports IdP group membership, IdC account assignments, and last-activity data from CloudTrail into one review package per owner.

3. **Attestation:**
   - Owners attest within 10 business days
   - Removals executed within 5 business days
   - Access not attested within 15 days is removed automatically

4. **Reconciliation:** IdC assignments **MUST** be reconciled against the code repository each cycle. Any assignment that did not come from code is investigated.

5. **Evidence to retain:** Review package, attestations, removal tickets.

### 7.7 IdC Resilience and Disaster Recovery

| Scenario | Impact | Response |
|----------|--------|----------|
| IdP outage | No new sign-ins; existing sessions continue until expiry | Use sealed emergency IAM user (Section 7.3); restore IdP |
| IdC disruption in primary Region | Access portal and sign-in affected | With multi-Region replication, sign in through additional Region (update IdP configuration for replica per AWS replication steps); otherwise use emergency operations account |
| SCIM provisioning failure | Stale groups; joiner/leaver lag | Alert on sync errors; fix groups in IdP; for leavers, disable in IdP directly and verify |
| KMS key issue for IdC instance | Encryption-at-rest dependency affected | Alert on key state and key policy changes; limit key administrators; keep multi-Region key configuration documented |
| Management account compromise | Organization-wide risk | Invoke organization incident plan; use sealed root path and escalate to AWS Support |

**Testing requirements:**
- Permission sets, assignments, and guardrails **MUST** be stored in code to enable rebuild
- Emergency failover exercise **MUST** be run quarterly
- Regional-failure tabletop exercise **MUST** be run annually

### 7.8 Metrics and Audit Evidence

| Metric | Target | Source |
|--------|--------|--------|
| IAM users with passwords or active keys outside exception register | 0 | IAM credential report, AWS Config |
| Member accounts with root credentials present | 0 | Root credentials management audit |
| Standing Tier 3 assignments | 0 | IdC account assignments |
| Accounts covered by baseline declarative policies | 100% | AWS Organizations |
| Time from termination to IdP disable | < 1 hour | IdP logs, HR feed |
| Access reviews completed on time | ≥ 98% | Review tool |
| Public-resource findings open > 24 hours | 0 | Access Analyzer |
| Unused roles or keys beyond 14-day window | 0 | Access Analyzer |
| Overdue exceptions | 0 | Exception register |
| Break-glass uses with completed post-use review | 100% | Incident tickets |
| MFA coverage on privileged permission sets | 100% | CloudTrail audit |
| Policy drift detected and remediated | 100% within 24h | Drift detection pipeline |
| OIDC-federated CI/CD roles vs. stored keys | 100% OIDC | IAM report |

**Evidence to retain:**
- Access requests and approvals
- Review attestations
- Exception register
- Break-glass records
- Pull requests for identity changes
- CloudTrail and identity logs for at least 13 months online and the longest applicable regulatory period in archive

---

## 8. Automation and Tooling Standards

### 8.1 Required Tooling

| Capability | Tool | Owner |
|------------|------|-------|
| Infrastructure as Code | Terraform or AWS CloudFormation | Identity team |
| Secret storage | AWS Secrets Manager or HashiCorp Vault | Platform team |
| CI/CD | GitHub Actions / GitLab CI with OIDC | DevSecOps |
| Policy validation | IAM Access Analyzer + custom policy checks | Identity team |
| Drift detection | Terraform Cloud / Config / custom | Identity team |
| Logging aggregation | CloudTrail → S3 → log archive account | SecOps |
| SIEM integration | Splunk / Sumo / Elastic | SecOps |
| Alerting | EventBridge → PagerDuty / Opsgenie | SecOps |
| Ticketing | ServiceNow / Jira Service Management | Platform team |
| Just-in-time access | Approved partner (CyberArk, Okta, Apono) or internal | Identity team |

### 8.2 Pipeline Requirements

Every identity-configuration pipeline **MUST**:

1. Run on an isolated runner with no shared state across repos
2. Authenticate via OIDC federation (no stored AWS credentials)
3. Validate every PR with:
   - Access Analyzer policy validation
   - Custom checks (no new access, no sensitive wildcards)
   - Unit tests on policy JSON
   - Terraform plan with diff review
4. Require 2 approvals (at least 1 identity/security team member)
5. Deploy to sandbox before production
6. Produce signed, verifiable deployment artifacts
7. Record deployment metadata (actor, timestamp, commit SHA) in a tamper-evident log

### 8.3 Custom Policy Checks Required

| Check | Purpose |
|-------|---------|
| No new access granted beyond previous version | Prevent accidental privilege escalation |
| No wildcard `Action` with wildcard `Resource` | Enforce least privilege |
| No `iam:*` grants without MFA condition | Protect identity service |
| No `kms:*` grants without resource scoping | Protect data encryption |
| All statements have `Sid` | Enforce readability |
| MFA condition present in privileged sets | Mandatory control |
| Trust policies include `SourceAccount`/`SourceArn` | Prevent confused deputy |
| OIDC trust policies pin `sub` claim | Prevent cross-repo abuse |
| Permissions boundary attached to developer roles | Mandatory control |

### 8.4 Automation Backstops

Automation **MUST** fail safe:

1. If policy validation fails → deployment blocked
2. If drift is detected but auto-remediation fails → P1 alert, no silent fallback
3. If SCIM sync fails for > 1 hour → identity team paged
4. If pipeline runner is compromised → immediate token revocation at IdP + OIDC provider

---

## 9. Training and Awareness

### 9.1 Required Training

| Audience | Topic | Frequency |
|----------|-------|-----------|
| All AWS users | Secure AWS access, phishing, MFA hygiene | Annually |
| Developers | Policy authoring, least privilege, boundary usage | Annually |
| Identity administrators | IdC administration, delegated admin, policy review | Annually + on role change |
| Incident responders | Break-glass, credential compromise response | Annually + tabletop |
| Account owners | Access reviews, exception process, approval workflow | Annually |
| Auditors | Evidence collection, log retrieval, control walkthroughs | On engagement |

### 9.2 Onboarding Checklist

Every new team member accessing AWS **MUST** complete:

- [ ] Read this document and acknowledge
- [ ] Complete AWS security fundamentals training
- [ ] Set up MFA at the IdP (phishing-resistant for privileged roles)
- [ ] Review access tier definitions and request workflow
- [ ] Shadow one access review cycle (identity team members only)
- [ ] Shadow one break-glass exercise (incident responders only)

### 9.3 Awareness Communications

- Quarterly identity-security newsletter (new findings, policy changes, lessons learned)
- Phishing-resistant MFA campaign annually
- Access review reminders 14 days, 7 days, 1 day before deadline
- Post-incident lessons shared within 10 business days

---

## 10. Appendices

### Appendix A — Example Policies

**A1. Inline policy for IdC administrator permission sets (external identity source)**

Attach as inline policy to permission sets used by IdC administrators. Confirm your provisioning does not rely on the group-membership API before attaching. Reference: AWS [delegated administration page](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BlockGroupMembershipChanges",
      "Effect": "Deny",
      "Action": ["identitystore:CreateGroupMembership"],
      "Resource": "*"
    },
    {
      "Sid": "BlockScimTokenCreation",
      "Effect": "Deny",
      "Action": ["sso-directory:CreateBearerToken"],
      "Resource": "*"
    }
  ]
}
```

**A2. Standard developer permissions boundary**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDeveloperScope",
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "dynamodb:*",
        "lambda:*",
        "logs:*",
        "sqs:*",
        "sns:*",
        "ec2:Describe*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyIdentityAndOrgChanges",
      "Effect": "Deny",
      "Action": [
        "iam:*",
        "organizations:*",
        "account:*",
        "sso:*",
        "identitystore:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyLoggingTampering",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "config:DeleteConfigurationRecorder",
        "config:StopConfigurationRecorder",
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromMasterAccount"
      ],
      "Resource": "*"
    }
  ]
}
```

**A3. OIDC trust policy for GitHub Actions**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
      }
    }
  }]
}
```
