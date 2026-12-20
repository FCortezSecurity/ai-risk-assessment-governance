# Reassessment Decision Addendum

**Document ID:** MEMO-002
**Version:** 1.2 — Draft
**Organization:** Rio Grande Freight Solutions (fictional)
**System:** FreightDoc AI
**Assessment:** AI Risk Assessment & Governance Engagement
**Date:** December 20, 2026

> **SYNTHETIC — SIMULATED MANAGEMENT ASSESSMENT DOCUMENT**
> This document contains fictional assessment results and management recommendations based on simulated evidence. It does not represent an actual organizational deployment decision.

## 1. Executive summary

This addendum documents the reassessment of FreightDoc AI following the simulated remediation activities conducted by Northstar AI Solutions and Rio Grande Freight Solutions.

The reassessment reviewed 11 remediation evidence artifacts, REV-001 through REV-011, against the six original assessment findings and seven mapped controls.

The new evidence demonstrates meaningful progress in contractual data governance, AI data-use restrictions, privileged access management, employee oversight, security monitoring, incident response, provider assurance, subprocessor transparency, AI output validation, and change management.

However, the evidence also identifies unresolved control weaknesses and limitations. Several activities were demonstrated only through simulated configurations, staging tests, limited samples, provider-generated records, or summaries rather than independently verified production evidence.

**The reassessment conclusion is that all six findings remain open and partially remediated. All seven mapped controls remain Partially Demonstrated. All six residual risks remain High. R-003 received a limited likelihood reduction from 4 — Likely to 3 — Possible, reducing its residual score from 16 to 12 while remaining High.**

**Recommendation: Do not authorize pilot or production use of FreightDoc AI at this time.**

The organization should continue remediation, obtain stronger implementation and operating-effectiveness evidence, and conduct another reassessment before reconsidering deployment.

## 2. Reassessment objective and scope

The objective was to determine whether remediation activities sufficiently addressed the six original findings and whether available evidence justified changes to control status or residual risk ratings.

The reassessment included:

- Review of remediation evidence REV-001 through REV-011.
- Reassessment of seven mapped controls.
- Review of the six original findings.
- Comparison of initial and reassessed residual risk ratings.
- Evaluation of remaining evidence limitations.
- Preparation of an updated management deployment recommendation.

The reassessment remained limited to the fictional FreightDoc AI use case.

It did not include a real provider assessment, production system inspection, penetration test, legal opinion, or independent certification activity.

## 3. Reassessment evidence reviewed

Eleven simulated remediation evidence artifacts were reviewed.

| Evidence ID | Subject | Principal reassessment result |
|---|---|---|
| REV-001 | Data processing and retention agreement | Improved contractual restrictions; technical implementation and deletion remain unverified. |
| REV-002 | AI data-use restriction enforcement | Five staging tests passed; production enforcement remains unverified. |
| REV-003 | Privileged access review | Access review and five validation tests documented; independent production evidence remains incomplete. |
| REV-004 | Updated AI acceptable-use policy | Updated employee policy effective November 25; four of five employees completed training and acknowledgement. One employee remains untrained and unauthorized. |
| REV-005 | Human-review quality assurance | 19 of 20 discrepancies detected during primary review; the remaining error was caught during secondary review before downstream use. |
| REV-006 | AI security monitoring tests | Seven simulated monitoring tests produced expected alert outcomes. |
| REV-007 | AI incident-response exercise | Updated procedure and tabletop completed; four improvement actions remain outstanding. |
| REV-008 | Independent provider assurance summary | Limited independent assessment summary received; four exceptions identified. |
| REV-009 | Subprocessor inventory and oversight | Four subprocessors identified; recurring assurance and due diligence gaps remain. |
| REV-010 | AI output validation | Ambiguity detection and unsupported-statement criteria failed. |
| REV-011 | AI change management and revalidation | Change-management process and separate regression test documented; sustained effectiveness remains unverified. |

Reviewing these artifacts does not establish that every described control is operating effectively in production.

## 4. Findings reassessment summary

| Finding | Subject | Reassessment status | Principal remaining concern |
|---|---|---|---|
| F-001 | Customer data lifecycle and AI data use | Partially Remediated — Open | Production enforcement, deletion verification, and ongoing assurance. |
| F-002 | Privileged and provider support access | Partially Remediated — Open | Independent production access evidence and recurring reviews. |
| F-003 | Human oversight and acceptable use | Partially Remediated — Open | Incomplete employee training, limited QA sample, and AI output reliability gaps. |
| F-004 | Security monitoring and incident response | Partially Remediated — Open | Production telemetry, response effectiveness, and outstanding exercise improvements. |
| F-005 | Provider assurance and subprocessors | Partially Remediated — Open | Unresolved assurance exceptions and incomplete recurring oversight. |
| F-006 | AI validation and change management | Partially Remediated — Open | Failed initial validation criteria and insufficient independent evidence of sustained improvement. |

No finding is considered fully remediated or closed.

## 5. Control reassessment summary

All seven mapped controls remain Partially Demonstrated.

| Control | Initial status | Reassessment status | Summary |
|---|---|---|---|
| C-001 | Partially Demonstrated | Partially Demonstrated | Contractual and provider assurance improvements; production verification remains outstanding. |
| C-002 | Partially Demonstrated | Partially Demonstrated | AI data-use restrictions and staging tests documented; production enforcement unverified. |
| C-003 | Partially Demonstrated | Partially Demonstrated | Privileged access review and support-access tests improved assurance; recurring independent evidence remains incomplete. |
| C-004 | Partially Demonstrated | Partially Demonstrated | Policy and human-review evidence improved; one employee remains untrained and AI validation gaps persist. |
| C-005 | Partially Demonstrated | Partially Demonstrated | Monitoring tests and incident-response exercise completed; production effectiveness remains unverified. |
| C-006 | Partially Demonstrated | Partially Demonstrated | Independent assessment summary and subprocessor inventory received; exceptions and oversight gaps remain. |
| C-007 | Not Demonstrated | Partially Demonstrated | Validation and change-management evidence established; initial test failures and independent verification gaps remain. |

The reassessment recognizes improved evidence without equating documentation or simulated testing with sustained operating effectiveness.

C-004 remains Partially Demonstrated. The human-review test provides evidence of improved performance in the limited simulated sample, but does not establish sustained operating effectiveness across representative production conditions.

C-007 improved from Not Demonstrated to Partially Demonstrated because new validation and change-management evidence was supplied. This improvement does not establish that the failed initial validation criteria have been comprehensively resolved.

No control was assessed as fully effective or operating effectively on a sustained basis.

## 6. Risk reassessment summary

The initial and reassessed residual risk ratings are compared below.

| Risk ID | Risk subject | Initial residual rating | Reassessed residual rating |
|---|---|---:|---:|
| R-001 | Customer data handling and AI data use | 12 — High | 12 — High |
| R-002 | Privileged and provider support access | 12 — High | 12 — High |
| R-003 | AI-generated output errors | 16 — High | 12 — High |
| R-004 | AI-related security events | 12 — High | 12 — High |
| R-005 | Third-party and subprocessor risk | 12 — High | 12 — High |
| R-006 | AI validation and change management | 12 — High | 12 — High |

### R-003 — Basis for the rating change

R-003 concerns employees accepting inaccurate AI-generated document information without identifying errors.

REV-005 tested the human-review process using 20 synthetic freight documents containing planted discrepancies. Primary review identified 19 of 20 discrepancies. The remaining discrepancy was detected during secondary review before downstream use. All 20 discrepancies were therefore identified before downstream use in the simulated test.

The test met the project-defined human-review acceptance thresholds, including the requirement that all incorrect outputs be corrected or rejected before downstream use.

This provides evidence that the human-review safeguard can reduce the likelihood of inaccurate AI-generated information being accepted and used downstream without detection.

The reassessment therefore reduces R-003 likelihood from 4 — Likely to 3 — Possible. Impact remains 4 — Major because the potential business consequences of an inaccurate output being accepted remain significant.

The resulting residual score changes from 16 — High (4 × 4) to 12 — High (3 × 4).

This is a limited likelihood adjustment, not a conclusion that the AI system is consistently accurate or ready for production.

The remaining limitations include:

- REV-005 used only 20 synthetic documents and does not establish sustained effectiveness across representative production conditions.
- One employee remains untrained and unauthorized.
- REV-010 failed the project-defined ambiguity-detection threshold, achieving 87.5% against a 100% requirement.
- REV-010 also recorded two unsupported statements against a required threshold of zero.
- REV-011 provides additional regression evidence, but its separate limited test population does not independently establish sustained resolution of the earlier failures.

R-003 therefore remains High. F-003 and F-006 also remain open and partially remediated because the associated control and AI validation weaknesses have not been fully resolved.

### Overall rating interpretation

The reassessment identifies one evidence-supported residual risk reduction. The other five residual risk ratings remain unchanged.

The unchanged ratings do not mean remediation was ineffective. They reflect the distinction between documented improvement and evidence sufficient to justify a change in the likelihood or impact of a specific risk.

In particular:

- Provider contractual commitments have not been fully verified through production evidence.
- Privileged access improvements require sustained and independently supported review.
- Human-review testing supports a limited reduction in R-003 likelihood but does not eliminate the risk of missed AI errors.
- AI output validation failed two project-defined acceptance criteria.
- Provider assurance exceptions remain unresolved or incompletely remediated.
- Monitoring, incident response, and change-management effectiveness have not been demonstrated over a sustained operating period.

All six risks remain High after reassessment.

## 7. Remaining remediation requirements

The following requirements should be addressed before reconsidering pilot or production use.

| Remediation | Required follow-up |
|---|---|
| RA-001 — Data handling and AI data use | Verify production enforcement of data-use restrictions, retention, deletion, and data residency. |
| RA-002 — Privileged access | Obtain stronger production access evidence and demonstrate recurring access reviews and support-session controls. |
| RA-003 — Employee oversight | Complete required employee training, maintain acknowledgements, and demonstrate recurring human-review quality assurance. |
| RA-004 — Monitoring and incident response | Verify production monitoring, complete tabletop improvement actions, and demonstrate incident escalation and response readiness. |
| RA-005 — Provider assurance | Resolve provider assurance exceptions and strengthen subprocessor due diligence and recurring oversight. |
| RA-006 — AI validation and change management | Address failed validation criteria, independently reproduce relevant tests, and demonstrate sustained performance after changes. |

Completion must be supported by appropriate evidence. Administrative closure of an action alone does not establish that the associated risk has been reduced.

## 8. Deployment recommendation

**Recommended decision: Do not authorize pilot or production use of FreightDoc AI at this time.**

The reassessment has not established sufficient control effectiveness to support pilot or production use.

The proposed use of FreightDoc AI should remain unapproved until:

1. Required remediation actions have been completed or formally evaluated.
2. Supporting evidence has been reviewed for completeness, reliability, and relevance.
3. Material control weaknesses have been addressed.
4. AI output validation meets the organization's documented acceptance criteria.
5. Human oversight and employee authorization requirements are consistently demonstrated.
6. A subsequent risk reassessment supports a defensible deployment decision.
7. The COO reviews the updated residual risks and makes the final approval decision.

Any remaining High residual risk requires explicit COO acceptance under the project-defined decision framework if deployment is subsequently pursued. A Critical residual risk prevents deployment under that framework.

No High residual risk is accepted by this addendum.

## 9. Management responsibilities

- **COO:** Final deployment approval authority and explicit acceptance authority for High residual risks when permitted.
- **IT/Security Lead:** Coordinates security remediation, provider oversight, evidence collection, and reassessment.
- **Business Process Owner:** Owns operational safeguards, employee oversight, and ongoing process monitoring.
- **Northstar AI Solutions:** Responsible for providing agreed remediation evidence and supporting provider-side control improvements.

Individual remediation owners and calendar deadlines must be documented through the remediation tracking process before deployment is reconsidered.

## 10. Relationship to initial assessment memo

This addendum supplements `05-decision/decision-memo.md`, which contains the initial assessment decision memo.

The initial assessment results and original risk ratings remain preserved.

This document records the subsequent reassessment and does not replace, overwrite, or retroactively alter the original assessment conclusions.

## 11. Final conclusion

The reassessment demonstrates progress in the governance and security of the proposed FreightDoc AI workflow.

One residual risk rating, R-003, was reduced from 16 to 12 based on improved simulated human-review results. The other five residual risk ratings remain unchanged.

All six findings remain open and partially remediated. All seven mapped controls remain Partially Demonstrated. All six residual risks remain High.

**The recommended management decision is to continue remediation and withhold pilot and production use authorization pending further evidence and reassessment.**

## 12. Document approval

| Role | Responsibility | Status |
|---|---|---|
| COO | Final management review and deployment decision | Pending |
| IT/Security Lead | Assessment and remediation coordination | Pending |
| Business Process Owner | Operational review and remediation coordination | Pending |

**Document status:** Draft — Reassessment completed; management decision pending.