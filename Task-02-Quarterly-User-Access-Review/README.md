# Task 2: Quarterly User Access Review

**Status:** In progress

## Objective

Review employee and contractor access against the organisation's access policy and identify accounts that may remain enabled after an employee's departure or a contractor's access end date.

## Scope and source files

The assignment refers to these source files:

- `policy/ACCESS-POLICY.md` — policy deadline and review-date rules.
- `hr/hr_roster.csv` — employee status and employee identifiers.
- `exports/directory_accounts.csv` — directory account status.
- `exports/vpn_accounts.csv` — VPN account status and usernames.
- `hr/contractors.csv` — contractor access end dates.

The source files have not yet been added to this public repository. Findings will be recorded only after the source data and policy have been reviewed.

## Review method

1. Extract the required offboarding deadline and review date from the access policy.
2. Identify employees whose HR status is `Left`.
3. Match each former employee to directory accounts using `employee_id`.
4. Match each former employee to VPN accounts using the assigned `username`.
5. Identify contractors whose `access_end` date has passed relative to the policy's review date, then check whether their accounts remain active.
6. Record evidence, classify confirmed issues, and recommend remediation.

## Findings

No findings are recorded yet. This section will be completed after reviewing the supplied files. Do not infer account status or invent identities.

| Person / identifier (sanitised) | System | Evidence / problem | Recommended action |
|---|---|---|---|
| Pending source-data review | — | — | — |

## Priority and IT-team communication

To be drafted after the findings are verified. The most urgent item should be prioritised based on the policy deadline, whether access is still enabled, and the sensitivity/reach of the affected system.

## Evidence and limitations

- Evidence source: pending review of the five assignment files listed above.
- Review date: pending confirmation from the policy.
- Limitations: no source records have yet been analysed.
- Public sharing: use synthetic or sanitised records only. Do not commit real employee or contractor personal data, usernames, credentials, or internal exports.

## Learning outcomes

- Identity lifecycle management and employee offboarding.
- Directory and remote-access account reviews.
- Third-party / contractor access governance.
- Evidence-based audit findings and remediation reporting.
