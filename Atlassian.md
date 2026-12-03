<h1 data-lfile-container="23cd688e-ae45-4374-8cb1-d3edf2ca77b3" data-pm-slice="1 3 []">Atlassian Cloud and SailPoint IdentityIQ Integration: Level of Effort</h1><p><time data-ts="&quot;2026-12-03&quot;" data-chip="date" class="ldoc-chip" data-atom="date" datetime="2026-12-03">Dec 3, 2026</time> · <span data-atom="mention" data-principal="u_MXs7ZvXxaSqCUAzKq7xIig" data-mention-id="u_MXs7ZvXxaSqCUAzKq7xIig" class="ldoc-mention">@Rachana</span></p><h2>Summary</h2><p>Integrating Atlassian Cloud (Jira and Confluence) with SailPoint IdentityIQ 8.5p3 using the out-of-the-box connector will take about 9-13 weeks elapsed, or 55-100 person-days. The connector work itself is 4-6 weeks. The rest of the schedule depends on designing an access model, which does not exist yet.</p><ul><li><strong>Critical path:</strong> access model design (3-6 weeks). Provisioning, entitlement cleanup and certifications cannot be finalized without it.</li><li><strong>Start now:</strong> Atlassian prerequisites and a first aggregation in Dev can run in parallel with the access model and give the design workshops real group and project role data.</li><li><strong>Recommended approach:</strong> phase one (5-6 weeks) covers the access model, aggregation, correlation and first certifications. Phase two adds provisioning and access requests.</li></ul><h2>Scope and assumptions</h2><p>The estimate covers connecting Jira and Confluence in Atlassian Cloud to SailPoint IdentityIQ 8.5p3 with SailPoint's out-of-the-box Atlassian Suite Cloud connector. The connector reads and provisions Atlassian users and groups, and it only covers claimed accounts from verified domains.</p><ul><li><strong>Platform:</strong> IdentityIQ 8.5p3. The Atlassian Suite Cloud connector is listed as a direct source for IdentityIQ 8.5. Confirm anything specific to patch 3 in SailPoint's update considerations.</li><li><strong>Connector:</strong> out of the box, no custom connector development.</li><li><strong>Products:</strong> Jira and Confluence. Access is managed through group membership and project roles.</li><li><strong>Authentication:</strong> Atlassian is SSO-federated through your identity provider.</li><li><strong>Starting point:</strong> fresh start. There is no existing SailPoint configuration for Atlassian and no access model yet.</li><li><strong>Environments:</strong> Dev, Test and Prod, with promotion between them.</li><li><strong>Estimate basis:</strong> planning ranges for roughly 1,000-5,000 users in one Atlassian organization. User and group counts have not been confirmed.</li></ul><h2>Phase plan and effort</h2><p>Seven phases make up the estimate. Phase 1 runs alongside phases 2 and 3, so elapsed time is shorter than the sum of the durations.</p>
# | Phase | Elapsed | Person-days | Notes
-- | -- | -- | -- | --
1 | Access model design | 3-6 weeks | 15-30 | Which groups and project roles matter, who owns them, birthright versus requestable access. Gates phases 4-6.
2 | Atlassian prerequisites | 3-5 days | 3-5 | Verify domains, claim accounts, create the service account and API token. Enabling and disabling accounts needs an Org and Site Admin service account.
3 | Application setup and aggregation | 1.5-2 weeks | 8-12 | Configure the application in Dev with the Jira Cloud Platform API v3 setting, build correlation and creation rules, set up account and group aggregation.
4 | Entitlement cleanup and enrichment | 1-2 weeks | 5-10 | Group naming, descriptions and owners. Group names are the entitlement identity, so renaming later recreates the entitlement.
5 | Provisioning and lifecycle | 2-4 weeks | 10-20 | Provisioning policies, joiner/mover/leaver, access requests and approvals. Shorter if the IdP owns account creation.
6 | Certifications (optional) | 1-2 weeks | 5-10 | Access reviews and any SoD policies. Needs a stable access model.
7 | Promotion, testing, cutover | 2-3 weeks | 10-15 | Dev to Test to Prod, UAT, pilot group, rollback plan.

<h2>Open questions and next steps</h2><p>Three open questions would tighten the estimate, and four actions can start this week.</p><p><strong>Open questions</strong></p><ul data-kind="check"><li data-checked="false">How many users and groups are in scope, and how many Atlassian organizations or sites?</li><li data-checked="false">Is Lifecycle Manager already deployed and licensed?</li><li data-checked="false">Does the access model need to cover Confluence space permissions and Jira permission schemes, or only groups and project roles?</li></ul><p><strong>Next steps</strong></p><ul data-kind="check"><li data-checked="false">Request the service account and API token from Security</li><li data-checked="false">Start domain verification and account claiming with the Atlassian admins</li><li data-checked="false">Stand up the application in Dev and run a first aggregation</li><li data-checked="false">Schedule the access model workshops and name a business sponsor</li></ul><h2>Sources</h2><p>SailPoint and Atlassian documentation consulted on December 3, 2026. Person-day figures and durations are planning estimates, not taken from these sources.</p><ul><li><a target="_blank" rel="noopener noreferrer nofollow" href="https://documentation.sailpoint.com/connectors/help/iiq_8_5.md">IdentityIQ 8.5 connector list</a></li><li><a target="_blank" rel="noopener noreferrer nofollow" href="https://documentation.sailpoint.com/connectors/atl_cloud/va/help/index.md">SailPoint Atlassian Suite Cloud connector help</a></li><li><a target="_blank" rel="noopener noreferrer nofollow" href="https://documentation.sailpoint.com/connectors/atl_cloud/va/help/connecting.html">Connecting SailPoint and Atlassian Suite Cloud</a></li><li><a target="_blank" rel="noopener noreferrer nofollow" href="https://community.sailpoint.com/blog/Atlassian-Suite-Cloud-Connector-Required-API-Version-Upgrade-to">SailPoint blog: Atlassian Suite Cloud connector API v3 requirement</a></li><li><a target="_blank" rel="noopener noreferrer nofollow" href="https://community.sailpoint.com/t5/Connector-Directory/Atlassian-Suite-Cloud/ta-p/168804">SailPoint community connector directory: Atlassian Suite Cloud</a></li></ul>Atlassian Cloud and SailPoint IdentityIQ Integration: Level of Effort
Dec 3, 2026 · @Rachana
Summary
Integrating Atlassian Cloud (Jira and Confluence) with SailPoint IdentityIQ 8.5p3 using the out-of-the-box connector will take about 9-13 weeks elapsed, or 55-100 person-days. The connector work itself is 4-6 weeks. The rest of the schedule depends on designing an access model, which does not exist yet.
• Critical path: access model design (3-6 weeks). Provisioning, entitlement cleanup and certifications cannot be finalized without it.
• Start now: Atlassian prerequisites and a first aggregation in Dev can run in parallel with the access model and give the design workshops real group and project role data.
• Recommended approach: phase one (5-6 weeks) covers the access model, aggregation, correlation and first certifications. Phase two adds provisioning and access requests.
Scope and assumptions
The estimate covers connecting Jira and Confluence in Atlassian Cloud to SailPoint IdentityIQ 8.5p3 with SailPoint's out-of-the-box Atlassian Suite Cloud connector. The connector reads and provisions Atlassian users and groups, and it only covers claimed accounts from verified domains.
• Platform: IdentityIQ 8.5p3. The Atlassian Suite Cloud connector is listed as a direct source for IdentityIQ 8.5. Confirm anything specific to patch 3 in SailPoint's update considerations.
• Connector: out of the box, no custom connector development.
• Products: Jira and Confluence. Access is managed through group membership and project roles.
• Authentication: Atlassian is SSO-federated through your identity provider.
• Starting point: fresh start. There is no existing SailPoint configuration for Atlassian and no access model yet.
• Environments: Dev, Test and Prod, with promotion between them.
• Estimate basis: planning ranges for roughly 1,000-5,000 users in one Atlassian organization. User and group counts have not been confirmed.
Phase plan and effort
Seven phases make up the estimate. Phase 1 runs alongside phases 2 and 3, so elapsed time is shorter than the sum of the durations.
#
Phase
Elapsed
Person-days
Notes
1
Access model design
3-6 weeks
15-30
Which groups and project roles matter, who owns them, birthright versus requestable access. Gates phases 4-6.
2
Atlassian prerequisites
3-5 days
3-5
Verify domains, claim accounts, create the service account and API token. Enabling and disabling accounts needs an Org and Site Admin service account.
3
Application setup and aggregation
1.5-2 weeks
8-12
Configure the application in Dev with the Jira Cloud Platform API v3 setting, build correlation and creation rules, set up account and group aggregation.
4
Entitlement cleanup and enrichment
1-2 weeks
5-10
Group naming, descriptions and owners. Group names are the entitlement identity, so renaming later recreates the entitlement.
5
Provisioning and lifecycle
2-4 weeks
10-20
Provisioning policies, joiner/mover/leaver, access requests and approvals. Shorter if the IdP owns account creation.
6
Certifications (optional)
1-2 weeks
5-10
Access reviews and any SoD policies. Needs a stable access model.
7
Promotion, testing, cutover
2-3 weeks
10-15
Dev to Test to Prod, UAT, pilot group, rollback plan.
Responsible teams
The IAM team owns most of the technical work, but the access model and the Atlassian-side prerequisites depend on other teams. Team names below are typical functional roles; replace them with your organization's actual teams.
#
Phase
Responsible
Supporting
1
Access model design
IAM/IGA team (SailPoint owner)
Atlassian platform admins, Jira and Confluence app owners, Security/GRC, business stakeholders
2
Atlassian prerequisites
Atlassian platform admins
Security (token and privileged account approval), IAM team
3
Application setup and aggregation
SailPoint engineers (IAM team)
Atlassian admins, Infrastructure/Network (IIQ server connectivity)
4
Entitlement cleanup and enrichment
Atlassian app owners and group owners
IAM team, Atlassian admins
5
Provisioning and lifecycle
SailPoint engineers
IdP/SSO team, HR or authoritative source owners, Atlassian admins
6
Certifications
IAM/GRC team
Security/Audit, entitlement owners and reviewers
7
Promotion, testing, cutover
SailPoint engineers and release/change management
QA/UAT testers, Atlassian admins, Service Desk
Risks and dependencies
The access model is the largest schedule risk; the rest are mostly lead-time items that can be started early.
Risk
Impact
Mitigation
Access model slips
Phases 4-6 cannot be finalized
Run phases 2-3 in parallel and use real aggregated data in design workshops
Jira Cloud Platform API v3 not configured
Connector fails to connect, since Atlassian retired the older API after June 30, 2026
Confirm the v3 setting in the application config and run Test Connection in Dev
SSO account ownership unclear
IdP and SailPoint conflict over account creation or group membership
Decide the split early; the usual pattern is IdP owns accounts and SailPoint owns group membership and entitlements
Admin-level service account
Security review adds lead time
Request the Org and Site Admin service account and token in week 1
Profile visibility restrictions
A Site Admin token cannot read user emails, which breaks correlation
Use an Org Admin token if restrictions are applied
Unclaimed or unverified accounts
Accounts outside verified domains are not covered
Start domain verification and account claiming early
Coverage gaps
Fine-grained Jira permission schemes or Confluence space permissions may not be in the connector schema
Confirm in Dev what aggregates; plan custom handling for anything missing
Licensing
Access requests and certifications depend on the right IdentityIQ modules
Confirm Lifecycle Manager and Compliance Manager entitlements before phase 5
Decisions needed early
Four decisions block or reshape later phases, so each needs a named owner in the first two weeks.
Decision
Owner
Why it matters
Approve the Org and Site Admin service account and API token
Security
Admin-level rights in Atlassian are required to enable and disable accounts
Split account ownership between the IdP and SailPoint
IdP/SSO team and IAM team
Determines whether SailPoint provisions accounts or only manages groups and entitlements
Sign off the access model
Business or app-owner sponsor
IAM can design it, but only the business can decide what access is appropriate for each team
Choose phase-one scope: read-only plus certifications, or automated provisioning from day one
IAM lead and project sponsor
Drives the 5-6 week phase one versus a longer single release
Open questions and next steps
Three open questions would tighten the estimate, and four actions can start this week.
Open questions
[ ] How many users and groups are in scope, and how many Atlassian organizations or sites?
[ ] Is Lifecycle Manager already deployed and licensed?
[ ] Does the access model need to cover Confluence space permissions and Jira permission schemes, or only groups and project roles?
Next steps
[ ] Request the service account and API token from Security
[ ] Start domain verification and account claiming with the Atlassian admins
[ ] Stand up the application in Dev and run a first aggregation
[ ] Schedule the access model workshops and name a business sponsor
Sources
SailPoint and Atlassian documentation consulted on December 3, 2026. Person-day figures and durations are planning estimates, not taken from these sources.
• [IdentityIQ 8.5 connector list](https://documentation.sailpoint.com/connectors/help/iiq_8_5.md)
• [SailPoint Atlassian Suite Cloud connector help](https://documentation.sailpoint.com/connectors/atl_cloud/va/help/index.md)
• [Connecting SailPoint and Atlassian Suite Cloud](https://documentation.sailpoint.com/connectors/atl_cloud/va/help/connecting.html)
• [SailPoint blog: Atlassian Suite Cloud connector API v3 requirement](https://community.sailpoint.com/blog/Atlassian-Suite-Cloud-Connector-Required-API-Version-Upgrade-to)
• [SailPoint community connector directory: Atlassian Suite Cloud](https://community.sailpoint.com/t5/Connector-Directory/Atlassian-Suite-Cloud/ta-p/168804)