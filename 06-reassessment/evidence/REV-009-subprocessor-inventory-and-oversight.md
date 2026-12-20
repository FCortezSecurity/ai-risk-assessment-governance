# Subprocessor Inventory and Oversight Register

**Evidence ID:** REV-009  
**Version:** 1.0 — Simulated Remediation Evidence  
**Organization:** Rio Grande Freight Solutions (fictional)  
**Provider:** Northstar AI Solutions (fictional)  
**Service:** FreightDoc AI  
**Review Date:** December 5, 2026  
**Related Remediation:** RA-005 — Provider Assurance and Subprocessor Transparency  
**Related Finding:** F-005 — Insufficient Provider Assurance and Subprocessor Oversight  
**Related Risk:** R-005 — Third-Party Security and Service Dependency Risk

> **SYNTHETIC — SIMULATED REMEDIATION EVIDENCE**  
> All organizations, records, personnel, locations, and review results in this document are fictional. This artifact is a simulated portfolio exercise and does not represent actual vendor due diligence.

## 1. Purpose

This register documents the subprocessors identified by Northstar AI Solutions as supporting FreightDoc AI.

The purpose is to improve transparency into external service dependencies, identify what information subprocessors may handle, and establish evidence of provider oversight.

This document supplements REV-008, which identified incomplete subprocessor inventory and location records as an independent assessment exception.

## 2. Subprocessor inventory

Northstar supplied the following updated inventory on December 5, 2026.

| ID | Subprocessor | Service purpose | Processing location | Information potentially handled |
|---|---|---|---|---|
| SP-001 | CloudHarbor Infrastructure LLC | Cloud hosting and compute | United States | Customer documents, AI outputs, application data |
| SP-002 | DataVault Storage Services LLC | Object storage and backup services | United States | Customer documents, outputs, backup copies |
| SP-003 | SentinelArc Monitoring LLC | Security monitoring and log analysis | United States | Authentication events, security logs, operational metadata |
| SP-004 | ServiceBridge Support LLC | Customer support operations | United States | Support tickets, limited diagnostic information, authorized support attachments |

All four organizations are fictional.

The inventory identifies service purpose, processing location, and potentially accessible information. It does not establish that every subprocessor routinely accesses all listed information.

## 3. Data access and responsibility review

| Subprocessor | Access characteristics | Oversight requirement |
|---|---|---|
| SP-001 | Infrastructure-level service access | Contractual security requirements, infrastructure assurance, access restrictions |
| SP-002 | Storage and backup handling | Encryption, retention, deletion, recovery, access logging |
| SP-003 | Security telemetry and logs | Restricted log access, confidentiality, retention and monitoring requirements |
| SP-004 | Limited support access when authorized | Individual accounts, customer approval, time limits, session logging |

Northstar remains responsible for managing its contractual and security obligations to these subprocessors.

The presence of a subprocessor does not transfer Northstar's accountability for the FreightDoc AI service.

## 4. Due diligence and oversight records

Northstar supplied the following simulated oversight records.

| Subprocessor | Due diligence evidence | Contractual review | Result |
|---|---|---|---|
| SP-001 | Security overview and infrastructure assurance summary | Security and confidentiality clauses reviewed | Partially Demonstrated |
| SP-002 | Storage security questionnaire and deletion control summary | Retention and deletion obligations reviewed | Partially Demonstrated |
| SP-003 | Security monitoring questionnaire and access restrictions | Confidentiality and incident obligations reviewed | Demonstrated |
| SP-004 | Support access procedure and personnel confidentiality requirements | Restricted access and confidentiality obligations reviewed | Demonstrated |

The records show that due diligence activities were performed, but they do not independently establish the effectiveness of every subprocessor control.

## 5. Contractual and notification requirements

Northstar's updated subprocessor governance requirements include:

- Written security and confidentiality obligations.
- Defined service purpose and permitted data access.
- Appropriate restrictions on secondary use of customer information.
- Security incident escalation and notification obligations.
- Retention and deletion requirements consistent with customer commitments.
- Access restrictions based on legitimate operational need.
- Maintenance of an accurate subprocessor inventory.
- Advance notification of material subprocessor changes.

Under the simulated data-processing addendum in REV-001, Northstar must provide 30 days' advance notice of subprocessor changes.

The customer may raise an objection through the documented provider review process.

## 6. Subprocessor change management

Northstar's simulated process requires:

1. Business and security review before onboarding a new subprocessor.
2. Review of service purpose and proposed data access.
3. Due diligence proportionate to the information and service involved.
4. Contractual security and confidentiality requirements.
5. Inventory update before the subprocessor begins processing customer information.
6. Customer notification in accordance with contractual requirements.
7. Periodic reassessment and review of material changes.

The process is documented, but recurring operating effectiveness has not been independently established.

## 7. Identified oversight gaps

The review identified two remaining limitations.

### GAP-01 — Incomplete independent assurance for storage services

The inventory identifies DataVault Storage Services LLC and its role in backup and storage operations. However, the supplied assurance package does not contain sufficient independent evidence of backup deletion enforcement and recovery-data lifecycle controls.

**Required action:** Obtain additional assurance evidence covering backup retention, deletion, and access controls.

### GAP-02 — Limited evidence of recurring subprocessor reassessment

Northstar supplied onboarding and due diligence summaries, but recurring review records were not complete for every listed subprocessor.

**Required action:** Maintain dated reassessment records, identify accountable reviewers, and document remediation of outstanding exceptions.

Neither gap establishes that a subprocessor has experienced a security incident or that customer data has been misused.

## 8. Evidence assessment

| Assessment criterion | Result | Rationale |
|---|---|---|
| Named subprocessor inventory | Demonstrated | Four fictional subprocessors identified by legal name. |
| Service purpose | Demonstrated | Each subprocessor has a defined service role. |
| Processing locations | Demonstrated | Locations identified at country level. |
| Information categories | Demonstrated | Potentially handled information documented. |
| Access characteristics | Partially Demonstrated | Access roles described, but technical access evidence remains limited. |
| Due diligence | Partially Demonstrated | Review summaries supplied; underlying evidence is incomplete. |
| Contractual oversight | Partially Demonstrated | Requirements documented through the simulated provider agreement. |
| Change notification | Demonstrated | 30-day advance notice requirement documented in REV-001. |
| Recurring reassessment | Not Demonstrated | Complete recurring review records were not supplied. |
| Independent assurance coverage | Partially Demonstrated | REV-008 identifies remaining assurance gaps. |

## 9. Related remediation and risk assessment

**Remediation action:** RA-005 — Provider Assurance and Subprocessor Transparency

**Related finding:** F-005

**Related risk:** R-005

**Related controls:**
- C-001 — Customer Data Lifecycle Management
- C-006 — Third-Party Assurance and Subprocessor Oversight

REV-009 materially improves transparency by identifying named subprocessors, service purposes, processing locations, and information categories.

However, the remaining assurance and recurring-review gaps mean that subprocessor oversight cannot yet be considered fully effective.

## 10. Evidence limitations and conclusion

The following limitations remain:

- No direct contractual agreements with the subprocessors were independently inspected.
- No direct subprocessor system configurations were examined.
- Country-level processing locations do not establish exact data-center locations.
- Due diligence summaries were supplied by Northstar and were not independently verified.
- Recurring reassessment effectiveness remains unproven.
- No actual subprocessor security incidents were assessed.

**Assessment conclusion:** REV-009 provides meaningful evidence of an improved subprocessor inventory and documented oversight process. Combined with REV-008 and REV-001, it strengthens the evidence package for RA-005. Outstanding independent assurance and recurring-review gaps remain and must be considered during reassessment.