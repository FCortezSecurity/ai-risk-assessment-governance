# Privileged Access Review and Support Access Records

**Evidence ID:** REV-003  
**Version:** 1.0 — Simulated Access Review Evidence  
**Related Remediation:** RA-002 — Privileged and Provider Support Access Management  
**Related Finding:** F-002 — Privileged Access and Provider Support Access Weaknesses  
**Related Risk:** R-002 — Unauthorized Privileged Access and Security Control Bypass  
**Provider:** Northstar AI Solutions (fictional)  
**System:** FreightDoc AI  
**Review Date:** November 23, 2026

> **SYNTHETIC — SIMULATED REMEDIATION EVIDENCE**  
> All personnel, accounts, access records, approvals, and review results are fictional. This artifact represents a simulated access governance exercise, not a real provider access review.

## 1. Purpose

This document records a simulated review of privileged and provider support access to FreightDoc AI.

It addresses weaknesses identified in EV-003 and EV-006, including:

- An outdated privileged access review.
- Incomplete support access approval records.
- Unclear session duration and revocation requirements.
- Insufficient evidence of support session monitoring.

The review evaluates whether privileged access is appropriately restricted and whether temporary provider support access is controlled.

## 2. Privileged access review

**Review reference:** NS-ACCESS-REV-2026-11  
**Review period:** November 1–23, 2026  
**Reviewer:** Northstar Security Operations Manager (fictional)

Northstar reports reviewing privileged accounts associated with the FreightDoc AI production environment.

### Access review results

| Account ID | Assigned role | Business justification | MFA | Review decision |
|---|---|---|---|---|
| NS-ADM-001 | Platform Administrator | Platform maintenance | Enabled | Retain |
| NS-SEC-002 | Security Administrator | Security monitoring and investigations | Enabled | Retain |
| NS-SUP-003 | Support Administrator | Approved customer support escalation | Enabled | Retain with restrictions |
| NS-ENG-004 | Engineering Administrator | Development and deployment support | Enabled | Remove production access |
| NS-OPS-005 | Operations Administrator | Service availability and operational support | Enabled | Retain |

### Review observations

- Individual privileged accounts are assigned to named personnel.
- MFA is enabled for all reviewed privileged accounts.
- Engineering personnel no longer have standing production access.
- Support administrators retain access only for approved support activities.
- Privileged role assignments must have a documented business justification.

**Simulated review result:** One unnecessary production access assignment was identified and removed.

## 3. Privileged access requirements

Northstar reports implementing the following requirements:

| Requirement | Simulated control |
|---|---|
| Individual accounts | Shared privileged accounts prohibited. |
| MFA | Required for all privileged access. |
| Least privilege | Access limited to job responsibilities. |
| Access review | Formal review every 90 days. |
| Personnel changes | Access revoked when employment or responsibilities change. |
| Administrative logging | Privileged activity recorded with account identity and timestamp. |
| Emergency access | Requires documented justification and retrospective review. |

## 4. Temporary support access process

Provider support access to customer environments must be temporary and approved.

The simulated process requires:

1. A support case documenting the business purpose.
2. Customer authorization before access is granted.
3. Assignment of an individual support account.
4. MFA verification.
5. A maximum session duration of two hours.
6. Logging of privileged actions.
7. Automatic expiration or revocation when the session ends.
8. Retention of the support access record.

Emergency access must be documented and reviewed by the provider's security function.

## 5. Simulated support access records

| Support case | Purpose | Customer approval | Access duration | Session logging | Result |
|---|---|---|---|---|---|
| SUP-261101 | Investigate document processing failure | Approved | 45 minutes | Recorded | Completed |
| SUP-261108 | Troubleshoot authentication issue | Approved | 32 minutes | Recorded | Completed |
| SUP-261115 | Investigate service availability issue | Approved | 1 hour 12 minutes | Recorded | Completed |
| SUP-261119 | Test support access without authorization | Not approved | Access denied | Denial logged | Passed |

The unauthorized access test was rejected because the required customer approval was missing.

## 6. Access revocation validation

**Test reference:** NS-ACCESS-TEST-2026-22  
**Test date:** November 23, 2026

The provider reports conducting the following tests:

| Test | Expected result | Simulated result |
|---|---|---|
| Temporary support session reaches two-hour limit | Session expires automatically | Passed |
| Support case is closed | Temporary access is revoked | Passed |
| Privileged employee role is removed | Production access is revoked | Passed |
| Unauthorized support request is submitted | Access is denied | Passed |
| Privileged action occurs | Account identity and timestamp are logged | Passed |

All five simulated tests produced their expected results.

## 7. Review and accountability

The simulated review was completed by the provider's Security Operations Manager.

The review identified one unnecessary production access assignment, documented its removal, and confirmed that remaining privileged accounts had an assigned business purpose.

The provider reports that access reviews will recur every 90 days and that support access records will be retained for at least 12 months.

## 8. Evidence assessment

| Assessment criterion | Result | Rationale |
|---|---|---|
| Privileged account inventory | Demonstrated | Reviewed account list and role assignments supplied. |
| MFA enforcement | Partially Demonstrated | Configuration status reported, but no independent production inspection. |
| Periodic access review | Demonstrated | Dated review record and access decision supplied. |
| Temporary support authorization | Demonstrated | Approval records and denied unauthorized test supplied. |
| Session expiration and revocation | Partially Demonstrated | Simulated validation results supplied; recurring operational evidence unavailable. |
| Privileged activity logging | Partially Demonstrated | Logging results reported, but full log samples and integrity evidence not supplied. |
| Ongoing access review effectiveness | Not Demonstrated | Only one review cycle is available. |

## 9. Related remediation and risk assessment

**Remediation action:** RA-002 — Privileged and Provider Support Access Management

**Related finding:** F-002

**Related risk:** R-002

**Related controls:**
- C-003 — Privileged and Provider Support Access Management
- C-005 — Security Monitoring and AI Incident Response

This artifact provides evidence of a more structured privileged access review and temporary support access process.

The removal of an unnecessary production assignment and the simulated access validation tests support improved control implementation.

However, one review cycle does not establish sustained operating effectiveness.

## 10. Evidence limitations

The assessment did not receive:

- Direct production identity configuration exports.
- Independent MFA enforcement validation.
- Complete privileged session recordings or logs.
- Evidence of multiple consecutive 90-day access review cycles.
- Independent confirmation of automated access revocation.
- Provider audit evidence covering all administrative access paths.

The simulated records support an improved access governance process but do not establish that every provider access path is controlled.

**Assessment conclusion:** REV-003 provides meaningful evidence of improved privileged access governance and support access restrictions. Control effectiveness is improved in the simulation, but ongoing operating effectiveness and independent verification remain outstanding.