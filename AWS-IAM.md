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
