# Independent Provider Assurance Report Summary

**Evidence ID:** REV-008  
**Version:** 1.0 — Simulated Independent Assurance Summary  
**Related Remediation:** RA-005 — Provider Assurance and Subprocessor Transparency  
**Related Finding:** F-005 — Insufficient Provider Assurance and Subprocessor Oversight  
**Related Risk:** R-005 — Third-Party Security and Service Dependency Risk  
**Provider:** Northstar AI Solutions (fictional)  
**Service:** FreightDoc AI  
**Assessment Firm:** Meridian Assurance Partners (fictional)  
**Assessment Period:** July 1–September 30, 2026  
**Report Date:** November 30, 2026

> **SYNTHETIC — SIMULATED REMEDIATION EVIDENCE**  
> Meridian Assurance Partners, the report, its personnel, testing procedures, and results are entirely fictional. This artifact is a simulated portfolio exercise and is not a real independent audit, SOC 2 report, certification, or assurance opinion.

## 1. Purpose

This document summarizes a simulated independent assessment of selected Northstar AI Solutions security and governance controls.

It supplements EV-008, which contained only a high-level provider assurance statement without sufficient information about scope, testing period, exceptions, or assessment procedures.

The objective is to evaluate whether additional independent assurance evidence is available to support third-party risk oversight.

## 2. Assessment scope

The simulated independent review covered selected controls associated with:

- Identity and privileged access management.
- Customer information protection.
- Data retention and deletion governance.
- Security monitoring and incident response.
- Change management.
- Subprocessor oversight.
- AI data-use restrictions.

The assessment was limited to selected controls supporting the FreightDoc AI service.

It did not constitute an assessment of every Northstar corporate system, all provider personnel, or every underlying infrastructure component.

## 3. Assessment approach

Meridian Assurance Partners reports using the following procedures:

- Review of selected provider policies and procedures.
- Inspection of sampled access review records.
- Inspection of selected configuration summaries.
- Review of incident response and monitoring documentation.
- Sampling of selected change records.
- Interviews with designated control owners.
- Review of selected subprocessor governance records.

The simulated assessment period was July 1 through September 30, 2026.

The assessment firm did not perform a penetration test, source-code review, model-weight inspection, or independent adversarial evaluation of the AI model.

## 4. Control assessment summary

| Control area | Simulated assessment result | Observation |
|---|---|---|
| Identity and privileged access | Satisfactory with exception | Periodic access review documented, but one access assignment lacked sufficient business justification. |
| Customer data protection | Satisfactory with exception | Data protection requirements documented; deletion evidence was incomplete. |
| Retention and deletion | Needs improvement | Backup deletion evidence and retention enforcement records were incomplete. |
| Security monitoring | Satisfactory with exception | Monitoring procedures documented, but alert response evidence was limited. |
| Incident response | Satisfactory | Response procedure and escalation responsibilities documented. |
| Change management | Satisfactory with exception | Approval process documented; evidence of post-change validation was inconsistent. |
| Subprocessor oversight | Needs improvement | Subprocessor governance existed, but inventory and location records were incomplete. |
| AI data-use restrictions | Needs improvement | Policy restrictions documented, but technical enforcement evidence was insufficient. |

These results are simulated conclusions from a fictional independent review. They do not represent a recognized audit opinion.

## 5. Exceptions and observations

### EX-01 — Privileged access justification

One sampled privileged access assignment did not contain sufficient evidence of current business need.

**Recommended action:** Require documented business justification and periodic recertification of privileged roles.

### EX-02 — Backup deletion verification

The provider could not demonstrate complete deletion of customer information from backup storage within the documented lifecycle.

**Recommended action:** Maintain deletion records and validate backup expiration controls.

### EX-03 — Subprocessor inventory completeness

The reviewed subprocessor inventory did not consistently identify processing locations and data access responsibilities.

**Recommended action:** Maintain a complete inventory with legal names, locations, service purposes, and information categories.

### EX-04 — AI data-use enforcement

The provider supplied policy statements restricting secondary use of customer information but did not provide sufficient evidence covering every relevant AI development workflow.

**Recommended action:** Improve technical enforcement evidence and recurring validation.

## 6. AI-specific assurance limitations

The simulated review did not independently establish:

- Resistance to prompt injection.
- Accuracy of AI-generated extractions and summaries.
- Model robustness across all supported document types.
- Absence of hallucinated or fabricated information.
- Security of every model development and deployment pipeline.
- Effectiveness of all human oversight activities.

The report therefore provides limited assurance over selected provider security and governance controls, not comprehensive assurance over AI system safety or performance.

## 7. Management response

Northstar's simulated management response acknowledges the four exceptions and commits to corrective action.

| Exception | Management response | Planned action |
|---|---|---|
| EX-01 | Accepted | Improve privileged access justification and review records. |
| EX-02 | Accepted | Provide additional backup deletion evidence. |
| EX-03 | Accepted | Complete the subprocessor inventory. |
| EX-04 | Accepted | Expand AI data-use restriction testing and documentation. |

No exception is represented as fully remediated solely because management accepted the recommendation.

## 8. Evidence assessment

| Assessment criterion | Result | Rationale |
|---|---|---|
| Independent assessment scope | Demonstrated | Scope and assessment period documented. |
| Assessment procedures | Demonstrated | Review, sampling, inspection, and interview procedures described. |
| Control coverage | Partially Demonstrated | Selected controls reviewed, not every provider control. |
| Exception reporting | Demonstrated | Four specific exceptions documented. |
| AI-specific assurance | Partially Demonstrated | AI data-use governance reviewed, but model security and performance remain outside demonstrated coverage. |
| Remediation verification | Not Demonstrated | Management responses are commitments, not completed corrective evidence. |
| Recognized certification or attestation | Not Demonstrated | No SOC 2 report, ISO certification, or other recognized attestation is claimed or supplied. |

## 9. Related remediation and risk assessment

**Remediation action:** RA-005 — Provider Assurance and Subprocessor Transparency

**Related finding:** F-005

**Related risk:** R-005

**Related controls:**
- C-001 — Customer Data Lifecycle Management
- C-006 — Third-Party Assurance and Subprocessor Oversight

REV-008 provides stronger evidence than the original provider assurance summary because it documents a defined assessment, selected control results, and specific exceptions.

The report also identifies areas requiring further remediation and should not be interpreted as proof that all provider controls are effective.

## 10. Evidence limitations

The assessment did not receive:

- A complete underlying independent report with detailed test workpapers.
- Independent evidence that all exceptions were corrected.
- A recognized SOC 2 Type II report or equivalent attestation.
- Comprehensive coverage of infrastructure and all subprocessors.
- Independent AI model security or performance testing.
- Evidence of recurring assurance reviews after September 2026.

The report summary is a simulated evidence artifact. In a real third-party risk assessment, the full report, its scope, the assessor's qualifications, testing period, exceptions, and any complementary user-entity controls would need to be evaluated.

**Assessment conclusion:** REV-008 strengthens the provider assurance package by introducing a defined independent review and documented exceptions. It provides useful evidence for RA-005, but limited scope and unresolved exceptions prevent a conclusion of comprehensive provider assurance.