# Test Plan: User Repo Aggregation (Permission Source Change)

## 1. Single-User Checks (QA)

| Case | Expected Result |
|---|---|
| Direct collaborator with `read` only | `read` |
| Direct `write` plus team `admin` on the same repo | Confirm intended behavior: `write` if only direct counts, `admin` if team source counts |
| Direct `admin` only | `admin` |
| Access only through org base role or team (no direct grant) | Not returned |
| Service account (in service account list) | Empty repo list |
| User with an archived repo | Not returned |

Compare each result with GitHub:
- UI, or
- API: `GET /repos/{org}/{repo}/collaborators/{user}/permission`

## 2. Repo-Level Checks

- [ ] One user's permission change does not affect other users on the same repo
- [ ] A user with multiple sources for one repo produces **one** entry, not duplicates
- [ ] Name format is `org-repo-permission` (lowercase, correct separators)
- [ ] Permission values returned (`read`, `write`, `admin`) match the entitlements created by Repo Group Aggregation

## 3. Pagination

- [ ] Test a user with more than 100 collaborator repos, or temporarily lower `first:` in QA
- [ ] All pages are combined
- [ ] No repos are dropped at page boundaries

## 4. Error Handling

- [ ] Force a GraphQL error (bad token or wrong login)
- [ ] The rule fails instead of returning an empty list
- [ ] The error is logged

## 5. IIQ-Side Verification

- [ ] Run **User Repo Aggregation** for a small set of identities
- [ ] Account entitlements in IIQ match the GitHub expectations from Section 1
- [ ] Run aggregation twice; no duplicate or leftover entitlements appear

## 6. Regression

- [ ] Run **User Org**, **User Team**, and both **Repo Group** operations
- [ ] Entitlement naming and grouping still match
- [ ] Repo Group Aggregation Second catalog gains or loses no unexpected entries

## 7. Before Promoting to Production

- [ ] Diff aggregated output for the same identities between old and new rule
- [ ] Review every difference
- [ ] Keep the old rule XML for rollback