# Findings Report

**Document ID:** FIND-001  
**Version:** 0.9 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI (fictional)  
**Assessment Provider:** Northstar AI Solutions (fictional)

> **SYNTHETIC — SIMULATED ASSESSMENT DOCUMENT**  
> This report contains fictional findings and simulated remediation results. It is a portfolio demonstration, not a real audit, independent assessment, or statement about an actual organization or provider.

## 1. Purpose

This report documents the findings identified during the initial assessment of FreightDoc AI and evaluates the remediation evidence collected during the subsequent reassessment.

The report preserves the original findings and initial severity ratings while documenting remediation progress, remaining control weaknesses, and outstanding evidence limitations.

The reassessment does not automatically close findings or reduce risk ratings. Closure requires sufficient evidence that the relevant control gaps have been addressed and that the improvements are implemented and operating effectively.

## 2. Assessment and reassessment approach

The initial assessment evaluated ten synthetic evidence artifacts, EV-001 through EV-010.

The reassessment evaluated eleven simulated remediation evidence artifacts, REV-001 through REV-011.

The assessment used the project-defined control and risk methodology documented in:

- `01-scope/rating-methodology.md`
- `03-risk/control-mapping.md`
- `03-risk/risk-register.md`

The assessment uses NIST AI RMF 1.0 as its primary AI risk management reference and NIST CSF 2.0 as a supporting cybersecurity reference.

Finding severity represents the priority of the underlying control or governance weakness and its associated business risk. It is not a separate numerical risk score. Where multiple risks are associated with a finding, the highest applicable residual risk informs the severity assessment.

Missing evidence is not automatically proof that a control does not exist. Findings reflect the documented condition, available evidence, and limitations of the assessment.

## 3. Finding status summary

| Finding | Description | Initial severity | Reassessment status |
|---|---|---|---|
| F-001 | Data lifecycle and AI data-use governance | High | Partially Remediated — Open |
| F-002 | Privileged and support access governance | High | Partially Remediated — Open |
| F-003 | Human oversight and acceptable-use governance | High | Partially Remediated — Open |
| F-004 | AI security monitoring and incident response | High | Partially Remediated — Open |
| F-005 | Provider assurance and subprocessor oversight | High | Partially Remediated — Open |
| F-006 | AI output validation and change management | High | Partially Remediated — Open |

**Overall reassessment conclusion:** All six findings show remediation progress. None meets the closure standard at this stage.

## 4. Detailed findings

### F-001 — Incomplete Data Lifecycle and AI Data-Use Governance

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-001, R-005
- **Related controls:** C-001, C-002, C-006
- **Related remediation actions:** RA-001, RA-005
- **Initial evidence:** EV-002, EV-010
- **Reassessment evidence:** REV-001, REV-002, REV-008, REV-009

#### Condition

The initial assessment identified insufficient evidence demonstrating that customer documents and AI-generated outputs were subject to sufficiently defined retention, deletion, and data-use restrictions.

The provider's original statements did not adequately establish whether customer information could be used for model evaluation or service improvement, how deletion was handled, or whether relevant technical restrictions were enforced.

#### Criteria

Customer information should be handled according to documented and enforceable requirements covering permitted use, retention, deletion, access, and data protection.

AI data-use restrictions should be supported by appropriate contractual commitments and technical safeguards. Relevant provider and subprocessor dependencies should be understood and subject to appropriate oversight.

#### Cause

The available initial evidence did not establish whether contractual, technical, and operational safeguards were sufficiently aligned. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Unclear or inadequately enforced data-use and lifecycle restrictions could result in unauthorized use, excessive retention, inappropriate access, or exposure of sensitive freight and customer information.

These weaknesses could affect confidentiality, customer trust, contractual obligations, and business operations.

#### Initial assessment evidence

- EV-002 described retention periods but left backup deletion, data residency, and some data-use practices unclear.
- EV-010 stated that customer information was not intentionally used for general-purpose training, but did not establish technical enforcement or restrictions on other evaluation activities.

#### Remediation evidence and reassessment

- REV-001 documents contractual restrictions covering retention, deletion, data residency, provider access, incident notification, and AI data use.
- REV-002 provides configuration summaries and five successful simulated staging tests of AI data-use restrictions.
- REV-008 provides a limited independent assessment summary that identifies remaining exceptions, including incomplete backup deletion verification and insufficient AI data-use enforcement evidence.
- REV-009 provides a named subprocessor inventory and oversight information, but recurring reassessment and some subprocessor assurance remain incomplete.

These artifacts demonstrate meaningful progress. However, contractual commitments and provider-generated staging results do not independently establish production implementation or sustained effectiveness.

#### Remaining gaps

- Independent verification of production AI data-use restrictions.
- Evidence of actual deletion and backup expiration.
- Complete verification of data handling across the provider's processing environment.
- Resolution and verification of relevant independent assurance exceptions.
- Evidence of recurring subprocessor oversight.

#### Recommendation

Complete production verification of data-use restrictions, obtain evidence of deletion and backup handling, resolve relevant assurance exceptions, and establish recurring provider and subprocessor reviews.

#### Conclusion

The finding remains open. Remediation evidence has improved the contractual and technical picture, but the available evidence does not justify closure or a reduction in the associated residual risks.

---

### F-002 — Incomplete Privileged and Support Access Assurance

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-002
- **Related controls:** C-003
- **Related remediation actions:** RA-002
- **Initial evidence:** EV-003, EV-006
- **Reassessment evidence:** REV-003

#### Condition

The initial assessment identified limitations in evidence supporting privileged access governance and provider support access controls.

Although the provider described individual accounts, MFA, role-based access, and approval processes, the available evidence did not establish the effectiveness of privileged access reviews, temporary support access controls, or complete activity logging.

#### Criteria

Privileged access should be limited to authorized personnel with a legitimate business need.

Access should be periodically reviewed, temporary support access should be approved and time-limited, and privileged activity should be appropriately recorded and monitored.

#### Cause

The initial evidence package contained configuration summaries and limited records rather than sufficient independent evidence of implementation and ongoing operation. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Inadequately governed privileged or support access could allow unauthorized access to customer documents, processing environments, or sensitive operational information.

This could result in data exposure, unauthorized changes, service disruption, or reduced ability to investigate security incidents.

#### Initial assessment evidence

- EV-003 described access controls but identified an outdated privileged access review and unclear support access safeguards.
- EV-006 included a simulated support administrator access event without sufficient supporting session and monitoring detail.

#### Remediation evidence and reassessment

REV-003 documents:

- A simulated review of five privileged accounts.
- Removal of unnecessary production access for one Engineering Admin account.
- A 90-day privileged access review requirement.
- Individual accounts, MFA requirements, and logging expectations.
- Approval and time limits for temporary support access.
- Five successful simulated access-control validation tests.

These results demonstrate improved access governance and meaningful testing. However, the evidence does not include independent production identity exports, complete session logs, or a sustained history of recurring access reviews and revocation validation.

#### Remaining gaps

- Independent verification of production identity and MFA configurations.
- Complete provider support-session logs.
- Evidence of recurring privileged access reviews.
- Independent confirmation of access revocation and temporary-access expiration.
- Sustained operating-effectiveness evidence.

#### Recommendation

Obtain production identity and access evidence, independently validate privileged and support access controls, and retain recurring access review and revocation records.

#### Conclusion

The finding remains open. Remediation progress is demonstrated, but the evidence is insufficient to establish sustained production effectiveness.

---

### F-003 — Incomplete Human Oversight and Acceptable-Use Governance

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-003, R-006
- **Related controls:** C-004, C-007
- **Related remediation actions:** RA-003, RA-006
- **Initial evidence:** EV-004, EV-005
- **Reassessment evidence:** REV-004, REV-005, REV-010, REV-011

#### Condition

The initial assessment identified gaps in employee AI acceptable-use governance and evidence demonstrating the consistent effectiveness of human review.

The original policy and review procedure described expected behavior, but approval, training, employee acknowledgement, quality assurance, and operational effectiveness were not sufficiently demonstrated.

#### Criteria

Employees should receive approved instructions and appropriate training before using the AI service.

AI-generated outputs should be verified against original documents before downstream business use. Review procedures should include escalation, correction, recordkeeping, and quality assurance.

The organization should establish measurable validation criteria for AI outputs and manage material AI service changes through documented review and revalidation.

#### Cause

The initial evidence package did not establish a complete operating governance process or provide sufficient evidence of consistent review effectiveness. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Incorrect or unsupported AI-generated information could be accepted and used in freight or customs-related business processes.

Potential consequences include shipment delays, inaccurate business records, customer disputes, operational errors, and inappropriate reliance on AI-generated information.

#### Initial assessment evidence

- EV-004 was a draft acceptable-use policy without demonstrated approval, employee acknowledgement, or training completion.
- EV-005 described human review requirements but did not establish a quality assurance process or measurable effectiveness.

#### Remediation evidence and reassessment

- REV-004 documents an approved acceptable-use policy and training completion for four of five employees. One employee remains pending and is not authorized to use the system.
- REV-005 documents a simulated quality assurance exercise in which 19 of 20 discrepancies were detected during primary review. The remaining discrepancy was identified during secondary review before downstream use.
- REV-010 documents measurable AI output validation results. Although several metrics met project-defined thresholds, ambiguity detection achieved only 87.5% against a 100% requirement, and two unsupported statements were identified against a zero-tolerance criterion.
- REV-011 documents a structured AI change-management process and a separate regression test with improved results. However, the regression sample was limited and does not independently establish sustained effectiveness or comprehensively resolve the earlier failures.

The evidence demonstrates improved governance and testing, but also identifies remaining weaknesses in employee readiness and AI output reliability.

#### Remaining gaps

- Complete required employee training and acknowledgement.
- Evidence of recurring human-review quality assurance.
- Resolution and validation of AI ambiguity-detection weaknesses.
- Elimination of unsupported critical statements.
- Independent or sustained validation of AI output quality.
- Evidence that material AI changes consistently trigger appropriate revalidation.

#### Recommendation

Complete employee authorization requirements, continue human-review quality assurance, resolve the AI validation failures, and require documented testing and approval before material AI service changes.

#### Conclusion

The finding remains open. Human oversight and governance have improved, but the outstanding employee training and AI output validation weaknesses prevent closure.

---

### F-004 — Incomplete AI Security Monitoring and Incident Response Assurance

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-002, R-004
- **Related controls:** C-003, C-005
- **Related remediation actions:** RA-004
- **Initial evidence:** EV-006, EV-007
- **Reassessment evidence:** REV-003, REV-006, REV-007

#### Condition

The initial assessment identified insufficient evidence demonstrating that AI-related security events were consistently monitored, investigated, and escalated.

The provider's incident response procedure described general response activities but did not establish sufficiently clear notification timelines, AI-specific response procedures, or demonstrated operational testing.

#### Criteria

Relevant security events should be logged, monitored, investigated, and escalated according to defined procedures.

Incident response should address AI service risks, provider access, customer information exposure, and potential misuse of AI-generated outputs. Responsibilities and notification expectations should be documented and tested.

#### Cause

The initial evidence package contained limited activity-log examples and a draft provider incident response procedure without sufficient monitoring and exercise evidence. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Insufficient monitoring and incident response could delay the detection, containment, or investigation of unauthorized access, inappropriate data use, or AI-related security events.

This could increase the duration and impact of data exposure, operational disruption, and loss of business confidence.

#### Initial assessment evidence

- EV-006 included simulated events but did not demonstrate alerting, investigation, or response effectiveness.
- EV-007 described incident response activities but did not establish specific notification deadlines, AI-specific procedures, or exercise results.

#### Remediation evidence and reassessment

- REV-003 provides additional evidence of privileged and support access monitoring and testing.
- REV-006 documents seven simulated monitoring tests, all producing their expected alert outcomes and investigation records.
- REV-007 documents an updated incident response procedure and a simulated tabletop exercise involving a compromised provider support account scenario.

The tabletop exercise identified four improvement actions involving affected-document identification, incomplete logs, business hold and review procedures, and escalation contacts.

The monitoring tests and tabletop exercise demonstrate progress, but they do not establish production monitoring coverage or sustained incident response effectiveness.

#### Remaining gaps

- Production monitoring configuration and telemetry verification.
- Independent validation of alert coverage and log integrity.
- Evidence of recurring monitoring tests and response metrics.
- Completion of the four tabletop improvement actions.
- Evidence of actual provider incident notification performance.

#### Recommendation

Validate production monitoring and logging, complete the tabletop improvement actions, and establish recurring tests and documented incident response performance measures.

#### Conclusion

The finding remains open. Simulated monitoring and incident response testing show progress, but production implementation and sustained effectiveness remain insufficiently demonstrated.

---

### F-005 — Incomplete Provider Assurance and Subprocessor Oversight

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-001, R-005
- **Related controls:** C-001, C-006
- **Related remediation actions:** RA-001, RA-005
- **Initial evidence:** EV-008, EV-009
- **Reassessment evidence:** REV-001, REV-008, REV-009

#### Condition

The initial assessment identified limitations in independent provider assurance and transparency regarding the third parties involved in delivering FreightDoc AI.

The provider's original assurance summary did not provide enough information about assessment scope, exceptions, or independent testing. The original subprocessor disclosure listed general categories rather than named entities and detailed oversight information.

#### Criteria

Third-party AI providers and relevant subprocessors should be subject to risk-based due diligence and ongoing oversight.

Independent assurance should provide sufficient information about its scope, period, methodology, exceptions, and relevance to the services being assessed.

Subprocessor identities, locations, processing purposes, and applicable oversight arrangements should be documented.

#### Cause

The initial evidence package did not provide sufficient independent assurance detail or a complete subprocessor inventory and oversight record. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Insufficient provider assurance and subprocessor oversight could prevent the organization from identifying weaknesses in the external services handling its sensitive information.

This could increase exposure to data protection failures, service disruptions, and security weaknesses outside the organization's direct control.

#### Initial assessment evidence

- EV-008 provided only a high-level provider assurance summary without sufficient independent assessment detail.
- EV-009 identified generic subprocessor categories without named entities, locations, or adequate oversight information.

#### Remediation evidence and reassessment

- REV-001 documents contractual requirements for subprocessor disclosure, notification, and security obligations.
- REV-008 provides a simulated independent security controls assessment summary covering selected provider controls. It identifies four exceptions, including incomplete backup deletion verification, incomplete subprocessor inventory, and insufficient AI data-use enforcement evidence.
- REV-009 provides four named subprocessors, their processing purposes and locations, and an oversight process. It also identifies remaining due diligence and recurring reassessment gaps.

The evidence materially improves provider transparency and assurance. However, the full independent assessment report is unavailable, exceptions remain unresolved, and some subprocessor assurance and recurring review evidence is incomplete.

#### Remaining gaps

- Resolution and verification of relevant independent assurance exceptions.
- Access to sufficient underlying assurance documentation.
- Completion of subprocessor due diligence.
- Independent assurance for relevant backup, access, and deletion controls.
- Evidence of recurring subprocessor reassessments.

#### Recommendation

Obtain sufficient underlying assurance documentation, track and verify closure of provider exceptions, complete subprocessor due diligence, and establish recurring third-party reviews.

#### Conclusion

The finding remains open. Provider assurance and subprocessor transparency have improved, but the remaining exceptions and incomplete oversight evidence prevent closure.

---

### F-006 — Incomplete AI Output Validation and Change Management

- **Initial severity:** High
- **Reassessment status:** Partially Remediated — Open
- **Related risks:** R-003, R-006
- **Related controls:** C-004, C-007
- **Related remediation actions:** RA-006
- **Initial evidence:** EV-001, EV-008
- **Reassessment evidence:** REV-010, REV-011

#### Condition

The initial assessment identified insufficient evidence demonstrating that AI output quality, reliability, and changes to the AI service were subject to measurable validation and documented governance.

The initial provider information did not establish adequate validation thresholds, performance testing, or a structured change-management and revalidation process.

#### Criteria

AI outputs should be evaluated against documented performance and safety criteria appropriate to their intended use.

Material changes to the AI service should be assessed, tested, approved, and monitored before or after deployment as appropriate.

Human review should remain in place where AI outputs could affect business decisions or operational activities.

#### Cause

The initial evidence package did not establish a sufficiently documented and measurable AI validation and change-management process. The assessment did not establish a definitive underlying cause.

#### Risk and business impact

Unvalidated or insufficiently tested AI outputs and service changes could introduce incorrect, incomplete, or unsupported information into business workflows.

This could lead to shipment documentation errors, delays, inaccurate records, and inappropriate reliance on AI-generated information.

#### Initial assessment evidence

- EV-001 described general provider security and governance practices but did not establish AI-specific performance validation.
- EV-008 provided limited assurance information without demonstrating comprehensive AI output testing or change-management effectiveness.

#### Remediation evidence and reassessment

- REV-010 documents a 40-document simulated AI output validation exercise with measurable performance criteria. Several metrics met their thresholds, but ambiguity detection failed to meet the 100% requirement, and two unsupported statements were identified against a zero-tolerance criterion.
- REV-011 documents a structured AI change-management process and a subsequent 30-document regression test. The reported regression results met the documented project thresholds.
- REV-011 also describes change approval, customer notification, rollback conditions, and post-deployment monitoring expectations.

The subsequent regression results are encouraging, but the two tests used different document populations. The later results do not independently establish that the earlier failures were comprehensively resolved or that performance remains stable over time.

#### Remaining gaps

- Independent reproduction of AI output validation results.
- Evidence that the failures identified in REV-010 have been fully addressed.
- Sustained post-change monitoring and performance trend evidence.
- Evidence that revalidation is consistently performed for material changes.
- Verification that human review remains effective when AI output quality degrades.

#### Recommendation

Resolve the ambiguity-detection and unsupported-statement failures, independently validate the corrective results, and establish ongoing performance monitoring and change-triggered revalidation.

#### Conclusion

The finding remains open. The organization has established a more structured validation and change-management process, but unresolved validation concerns and limited independent and sustained evidence prevent closure.

## 5. Reassessment conclusion

The reassessment identified meaningful progress across all six findings.

The new evidence package includes contractual improvements, technical configuration summaries, access-control tests, updated governance procedures, human-review quality assurance, monitoring tests, incident response exercises, provider assurance information, subprocessor disclosures, and AI output validation.

However, the evidence remains primarily simulated and contains important limitations:

- Production implementation has not been independently verified.
- Several controls lack evidence of sustained operating effectiveness.
- Some provider assurance exceptions remain unresolved.
- One employee has not completed required training and acknowledgement.
- AI output validation identified unresolved weaknesses in ambiguity detection and unsupported statements.
- Several reassessment results rely on provider-generated or internally documented evidence.

**No finding is closed by this reassessment. All six findings remain High severity and partially remediated.**

The associated residual risk ratings should remain subject to the documented reassessment in `03-risk/risk-register.md`. Evidence improvements alone do not automatically justify a rating reduction.

## 6. Management and deployment implications

The management response documented in `05-decision/management-response.md` selected mitigation for all six findings and did not accept any High residual risks at the initial assessment stage.

The reassessment does not change that management response automatically.

The current recommendation remains:

**Do not approve production deployment of FreightDoc AI at this stage.**

Production deployment should remain on hold until the outstanding remediation requirements have been addressed, supporting evidence has been evaluated, residual risks have been reassessed, and the appropriate management authority has made a documented decision.

The COO remains the final deployment approval authority and must explicitly accept any High residual risk if deployment is subsequently pursued. Critical residual risk prevents deployment under the project-defined decision rules.

## 7. Document status and next steps

**Current status:** Draft — reassessment findings documented.

Next activities:

1. Update the risk register with original and reassessed residual risk ratings.
2. Document the reassessment outcome in a separate management decision addendum.
3. Confirm outstanding remediation actions and evidence requirements.
4. Obtain the appropriate management decision and approval record.
5. Preserve the initial assessment and reassessment as separate, traceable versions.

The initial findings, evidence, and severity ratings must remain preserved for auditability and comparison.

---

**End of Findings Report**