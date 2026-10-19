# Vulnerability Remediation SLA

## Purpose and scope

This policy defines how TeachLink Web measures and escalates vulnerability
remediation deadlines. It applies to validated reports and dependency findings
within the scope of the [Security Policy](../SECURITY_POLICY.md). Severity is
assigned using the [Security Severity Rubric](../SECURITY_SEVERITY_RUBRIC.md).
If these documents differ, the Security Policy takes precedence and this
document must be corrected.

## Remediation targets

All remediation deadlines start at validation and use elapsed calendar time,
including weekends and holidays.

| Severity | Target | Completion evidence |
| --- | --- | --- |
| `critical` | Mitigation in place within 72 hours | Evidence that the mitigation is deployed and the exploitation path is contained |
| `high` | Fix released within 7 calendar days | Released version or deployed build and verification of the fix |
| `moderate` | Fix released within 30 calendar days | Released version or deployed build and verification of the fix |
| `low` | Next scheduled release, no later than 90 calendar days | Released version or deployed build and verification of the fix |

The critical target measures containment. The remediation owner must also track
the permanent fix, record its planned release date, and keep the report open
until that fix is verified. Temporary mitigation alone does not satisfy a
released-fix target for the other severity levels.

Acknowledgement, initial assessment, and progress updates retain the separate
commitments in the Security Policy: one business day for acknowledgement, three
business days after acknowledgement for initial assessment, and an update every
five business days while the report is open. Critical and high fixes follow the
expedited [Hotfix Process](../processes/HOTFIX.md) and the
[Patch Management Policy](PATCH_MANAGEMENT.md).

## Measurement and records

The maintainer handling the private report assigns a remediation owner and
records the following in its private advisory or restricted tracking record:

- Receipt and validation timestamps in UTC, affected versions, severity, and
  the severity rationale.
- The owner, original deadline, planned mitigation or fix, and next update date.
- Mitigation deployment, fix release, and verification timestamps, with links
  to supporting evidence accessible to the response team.
- Blockers, severity changes, escalation, and any approved exception.

Validation occurs when a maintainer confirms that the report is valid and in
scope. The initial-assessment deadline still applies while validation is
pending; delaying validation must not be used to avoid remediation targets.
Unclassified findings are treated as high until assessed, and active
exploitation raises the finding to critical, as required by the severity rubric.

Elapsed time is the completion timestamp minus the validation timestamp. A
target is met when the required completion evidence is recorded at or before
the deadline; merging a pull request alone does not establish release or
deployment. An open finding past its deadline is overdue.

Waiting for a vendor, a release window, review, or CI does not pause the clock.
Duplicate reports share the earliest validation timestamp for the same finding.
A severity change must retain the original timeline and rationale. An upgrade
uses the earlier of the existing deadline and the new severity target measured
from the upgrade; a downgrade cannot silently extend a committed deadline.

## Escalation and missed targets

The owner escalates a known risk of delay before the deadline to the primary
and backup defined by the [Security Response Team](../SECURITY_RESPONSE_TEAM.md).
If they are unavailable, any active maintainer coordinates the response. The
escalation records impact, remaining work, mitigation options, and a proposed
recovery date. Vulnerability details stay in the private reporting channel.

If a target is missed, the response lead must promptly:

1. Mark the finding overdue and record the missed deadline and reason.
2. Confirm an accountable owner and a recovery plan with a new date and next
   update time; use the hotfix path for critical or high findings.
3. Tell the reporter privately about the delay, current protection, and revised
   plan. If the delay is known beforehand, send this notice before the target.
4. Track the finding through verified completion and review the cause of the
   miss with maintainers so a corrective action has an owner.

An exception requires a maintainer's recorded approval, reason, accepted risk,
interim mitigation, and a review date no more than 30 days away, following the
Patch Management Policy. The reporter must be told before a promised deadline
is extended. An exception or revised date does not erase the original deadline
or a recorded miss. Disclosure and embargo remain governed by the
[Vulnerability Disclosure Process](../processes/VULN_DISCLOSURE.md).

## Ownership and review

Maintainers own this policy and review open and overdue findings during security
triage. The quarterly review includes counts of met and missed targets by
severity and outstanding corrective actions. Public reporting uses aggregates
and excludes private advisory links and undisclosed vulnerability details.

Policy changes are versioned in pull requests confined to `Governance/` and
reviewed alongside the Security Policy, severity rubric, and patch policy so
their deadlines remain consistent.

## Revision history

| Version | Date | Change | Author |
| --- | --- | --- | --- |
| 1.0 | 2026-10-19 | Define remediation measurement, targets, and escalation. | @Zuliyat |
