# Control Mapping and Reassessment

**Document ID:** CM-001  
**Version:** 0.3 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI

> **SYNTHETIC — SIMULATED ASSESSMENT DOCUMENT**  
> This document contains fictional control objectives, assessments, and reassessment results based on simulated evidence. It does not represent verified controls at a real organization.

## 1. Purpose

This document identifies the safeguards relevant to risks associated with the proposed use of FreightDoc AI.

Each control is mapped to its related risks, findings, supporting evidence, and remediation actions.

This version preserves the initial assessment conclusions and adds a separate reassessment based on REV-001 through REV-011.

The reassessment distinguishes documented control design, simulated implementation, tested operation, and outstanding verification requirements.

A control's improved evidence status does not automatically establish full effectiveness or justify a reduction in residual risk.

## 2. Control status definitions

| Status | Meaning |
|---|---|
| Described — Unverified | Evidence describes the control, but implementation has not been established. |
| Partially Demonstrated | Some supporting implementation or testing evidence exists, but important effectiveness or verification gaps remain. |
| Not Demonstrated | Available evidence does not establish that the control is implemented. |
| Proposed | A recommended safeguard that has not yet been established. |

Control status reflects the strength and limitations of available evidence.

A control may be Partially Demonstrated even when individual tests pass, if coverage, independence, implementation, or sustained effectiveness remains insufficient.

## 3. Control register and reassessment

### C-001 — Customer Data Lifecycle Management

- **Control objective:** Ensure customer information is processed, retained, and deleted according to documented and authorized requirements.
- **Control activity:** Define permitted processing, data locations, retention periods, deletion requirements, and safeguards covering documents, outputs, backups, and logs.
- **Related risks:** R-001, R-005.
- **Related findings:** F-001, F-005.
- **Related controls:** C-006.
- **Related remediation:** RA-001, RA-005.
- **Initial evidence:** EV-002.
- **Reassessment evidence:** REV-001, REV-002, REV-008, REV-009.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** Retention periods were described, but data residency, backup retention, deletion verification, and complete lifecycle requirements remained unclear.
- **Reassessment:** REV-001 introduces contractual requirements for retention, deletion, data residency, support access, and permitted data use. REV-002 provides simulated configuration and staging-test evidence supporting restrictions on unauthorized AI data use. REV-008 and REV-009 add independent-assessment observations and subprocessor information.
- **Remaining gaps:** Production implementation has not been independently inspected. Actual deletion, backup expiration, complete data-path enforcement, and recurring effectiveness remain unverified. REV-008 also identifies incomplete backup deletion assurance.
- **Recommended owner:** IT/Security Lead, coordinating with the provider.
- **Reassessment conclusion:** Meaningful improvement in contractual and documented technical safeguards, but the complete customer data lifecycle is not yet demonstrated as effective.

### C-002 — AI Data-Use Restrictions

- **Control objective:** Prevent customer information from being used for unauthorized model training, evaluation, service improvement, or other secondary purposes.
- **Control activity:** Establish explicit data-use restrictions, contractual commitments, technical safeguards, and documented approval requirements for any permitted secondary use.
- **Related risks:** R-001.
- **Related findings:** F-001.
- **Related controls:** C-001.
- **Related remediation:** RA-001.
- **Initial evidence:** EV-010.
- **Reassessment evidence:** REV-001, REV-002.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** The provider stated that customer documents were not intentionally used to train a general-purpose model, but other potential uses and technical enforcement remained unclear.
- **Reassessment:** REV-001 establishes contractual restrictions on general-purpose training, fine-tuning, and evaluation use without customer approval. REV-002 provides simulated configuration details and five successful staging tests involving unauthorized data use and configuration changes.
- **Remaining gaps:** Configuration evidence is provider-generated. Testing occurred in staging rather than production. Complete data-path enforcement, recurring tests, and independent verification remain outstanding.
- **Recommended owner:** IT/Security Lead.
- **Reassessment conclusion:** The contractual and technical restriction model is better defined and partially supported by testing, but production enforcement and sustained effectiveness remain unverified.

### C-003 — Privileged and Provider Support Access Management

- **Control objective:** Ensure privileged and provider support access is authorized, limited, monitored, and revoked when no longer required.
- **Control activity:** Maintain privileged-account inventories, periodic access reviews, approval records, time-limited support access, session logging, and revocation procedures.
- **Related risks:** R-002, R-004.
- **Related findings:** F-002, F-004.
- **Related controls:** C-005.
- **Related remediation:** RA-002, with supporting evidence from RA-004.
- **Initial evidence:** EV-003, EV-006.
- **Reassessment evidence:** REV-003, REV-006, REV-007.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** MFA, individual accounts, and role-based access were described. Privileged review currency and provider support-session governance were insufficiently established.
- **Reassessment:** REV-003 documents a simulated review of five privileged accounts, removal of unnecessary production access, time-limited support access, and five successful access-validation tests. REV-006 adds simulated privileged-access monitoring and alert investigation tests. REV-007 documents incident-response procedures for compromised provider support access.
- **Remaining gaps:** Production identity exports, independent MFA verification, complete session logs, and recurring access-review effectiveness remain unverified. The monitoring and exercise results are simulated and do not establish sustained production operation.
- **Recommended owner:** IT/Security Lead, coordinating with the provider.
- **Reassessment conclusion:** Access governance is more clearly documented and supported by simulated testing. Independent production verification and sustained effectiveness remain outstanding.

### C-004 — Human Review and AI Acceptable Use

- **Control objective:** Ensure employees verify AI-generated information and use the system only within approved business boundaries.
- **Control activity:** Approve an acceptable-use policy, train employees, require source-document verification, retain review records, and perform periodic quality-assurance sampling.
- **Related risks:** R-003.
- **Related findings:** F-003.
- **Related controls:** C-007.
- **Related remediation:** RA-003, with supporting evidence from RA-006.
- **Initial evidence:** EV-004, EV-005.
- **Reassessment evidence:** REV-004, REV-005, REV-010, REV-011.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** A draft policy and human-review procedure existed, but approval, training, completed review records, and effectiveness testing had not been established.
- **Reassessment:** REV-004 documents an approved employee policy, training requirements, acknowledgement records, and restrictions on autonomous business decisions. Four of five listed employees completed training and acknowledgement; one remains pending and unauthorized. REV-005 reports that primary reviewers detected 19 of 20 deliberately introduced errors. The remaining error was detected during secondary review before downstream use.
- **Remaining gaps:** The employee acknowledgement remains incomplete. The QA sample is limited and does not establish sustained performance. REV-010 identifies inaccurate outputs and inadequate ambiguity detection, reinforcing the need for continued source-document verification. REV-011 documents preservation of the human-review workflow during a simulated service change.
- **Recommended owner:** Business Process Owner.
- **Reassessment conclusion:** Governance and review practices are materially better documented and supported by a simulated QA exercise. Incomplete training and limited evidence of sustained review effectiveness prevent a conclusion of full effectiveness.

### C-005 — Security Monitoring and AI Incident Response

- **Control objective:** Identify, investigate, escalate, and respond to security events affecting FreightDoc AI and its associated information.
- **Control activity:** Maintain relevant activity logs, monitoring and alerting rules, investigation procedures, AI-related incident playbooks, and customer notification commitments.
- **Related risks:** R-002, R-004.
- **Related findings:** F-002, F-004.
- **Related controls:** C-003.
- **Related remediation:** RA-004, with supporting evidence from RA-002.
- **Initial evidence:** EV-006, EV-007.
- **Reassessment evidence:** REV-001, REV-003, REV-006, REV-007.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** Sample logs and a general incident response procedure were available, but monitoring effectiveness, AI-specific response, and customer notification requirements were not established.
- **Reassessment:** REV-001 establishes a simulated 24-hour notification requirement following confirmation of a material incident. REV-006 documents seven monitoring tests with expected alert outcomes and investigation records. REV-007 documents an updated incident response procedure and a tabletop exercise addressing compromised provider support access and potentially affected customer documents.
- **Remaining gaps:** Production monitoring configurations, underlying telemetry, alert response performance, and log integrity have not been independently verified. The tabletop exercise identified four improvement actions, including incomplete logs and business hold procedures. Their completion is not demonstrated.
- **Recommended owner:** IT/Security Lead, coordinating with the provider.
- **Reassessment conclusion:** Monitoring and response processes are substantially better defined and tested in simulation, but production operation, recurring effectiveness, and completion of exercise improvements remain unverified.

### C-006 — Third-Party Assurance and Subprocessor Oversight

- **Control objective:** Maintain sufficient visibility into provider security assurance and material subprocessor dependencies.
- **Control activity:** Review provider assurance documentation, identify material subprocessors, understand processing locations and access responsibilities, and maintain contractual security requirements.
- **Related risks:** R-001, R-005.
- **Related findings:** F-001, F-005.
- **Related controls:** C-001.
- **Related remediation:** RA-005, with supporting evidence from RA-001.
- **Initial evidence:** EV-008, EV-009.
- **Reassessment evidence:** REV-001, REV-008, REV-009.
- **Initial status:** Partially Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** A high-level assurance summary and generic subprocessor categories were available, but the underlying assurance scope and material subprocessor details remained incomplete.
- **Reassessment:** REV-008 introduces a simulated independent assessment summary with a defined scope, assessment period, testing procedures, and four documented exceptions. REV-009 identifies four named subprocessors, their service purposes, processing locations, and potentially handled information. REV-001 establishes contractual subprocessor notification and oversight requirements.
- **Remaining gaps:** The full underlying independent assessment report was not supplied. No recognized SOC 2 report or ISO certification is claimed. Backup deletion assurance, AI data-use enforcement, subprocessor assurance, and recurring reassessment remain incomplete. Due diligence summaries have not been independently verified.
- **Recommended owner:** IT/Security Lead.
- **Reassessment conclusion:** Provider assurance and subprocessor transparency have improved significantly in the simulated evidence package, but outstanding exceptions and limited independent verification prevent a conclusion of full effectiveness.

### C-007 — AI Performance Validation and Change Management

- **Control objective:** Ensure AI model and application behavior remains suitable for the intended business use and that material changes are evaluated before release.
- **Control activity:** Evaluate representative document-processing performance, track model and application versions, test material changes, monitor output quality, and reassess when behavior changes.
- **Related risks:** R-003, R-006.
- **Related findings:** F-003, F-006.
- **Related controls:** C-004.
- **Related remediation:** RA-006.
- **Initial evidence:** EV-001, EV-008.
- **Reassessment evidence:** REV-010, REV-011.
- **Initial status:** Not Demonstrated.
- **Reassessment status:** Partially Demonstrated.
- **Initial assessment:** General provider change-management practices were described, but AI-specific validation results, model-version records, and testing of changes affecting model behavior had not been provided.
- **Reassessment:** REV-010 documents a 40-document synthetic validation exercise with measurable extraction, classification, summary, ambiguity, and instruction-like-content tests. REV-011 documents a simulated change-management process and a subsequent 30-document regression test with pre-release approval and rollback conditions.
- **Remaining gaps:** REV-010 failed the 100% ambiguity-detection threshold, achieving 87.5%, and identified two unsupported statements, failing the zero-unsupported-statement criterion. REV-011 reports improved results in a different test population, but does not independently establish that the earlier failure conditions have been comprehensively resolved. Independent reproduction, model transparency, recurring validation, and sustained post-deployment monitoring remain outstanding.
- **Recommended owner:** Business Process Owner, coordinating with the provider and IT/Security Lead.
- **Reassessment conclusion:** AI-specific validation and change governance are now documented and supported by simulated test results. Material test failures and limited verification prevent a conclusion of full effectiveness.

## 4. Control-to-risk mapping

| Control ID | R-001 | R-002 | R-003 | R-004 | R-005 | R-006 |
|---|---|---|---|---|---|---|
| C-001 | Primary | — | — | — | Supporting | — |
| C-002 | Primary | — | — | — | — | — |
| C-003 | — | Primary | — | Supporting | — | — |
| C-004 | — | — | Primary | — | — | — |
| C-005 | — | Supporting | — | Primary | — | — |
| C-006 | Supporting | — | — | — | Primary | — |
| C-007 | — | — | Supporting | — | — | Primary |

**Mapping interpretation:**

- Primary indicates the control directly addresses the main risk scenario.
- Supporting indicates the control contributes to reducing or managing the risk but is not its primary safeguard.
- A mapping does not establish control effectiveness or justify a risk-rating reduction.
- A control may support more than one remediation action or finding without changing its primary risk relationship.

## 5. Reassessment summary

| Control | Initial status | Reassessment status | Reassessment outcome |
|---|---|---|---|
| C-001 | Partially Demonstrated | Partially Demonstrated | Improved contractual and technical evidence; production verification outstanding. |
| C-002 | Partially Demonstrated | Partially Demonstrated | Improved data-use restrictions; production enforcement unverified. |
| C-003 | Partially Demonstrated | Partially Demonstrated | Improved access review and testing; independent production verification outstanding. |
| C-004 | Partially Demonstrated | Partially Demonstrated | Approved policy and QA evidence; training and sustained effectiveness gaps remain. |
| C-005 | Partially Demonstrated | Partially Demonstrated | Monitoring and incident response tested in simulation; production effectiveness outstanding. |
| C-006 | Partially Demonstrated | Partially Demonstrated | Better provider assurance and inventory; exceptions and independent evidence gaps remain. |
| C-007 | Not Demonstrated | Partially Demonstrated | AI validation and change process documented; failed criteria and verification gaps remain. |

**Overall assessment:** All seven control objectives now have additional supporting remediation evidence. C-007 has moved from Not Demonstrated to Partially Demonstrated. The remaining controls retain their Partially Demonstrated status because the new evidence strengthens their support without establishing sustained, independently verified effectiveness.

## 6. Assessment limitations

- Control status reflects available synthetic evidence, not independent verification of a real service.
- A documented policy or provider statement does not establish operating effectiveness.
- Provider-generated configuration summaries and testing records have inherent verification limitations.
- Simulated test results do not establish production performance.
- A successful test does not establish sustained operation over time.
- Proposed improvements must be implemented and supported by evidence before they can justify a reduction in residual risk.
- Control effectiveness must be evaluated in relation to the specific risk being treated.
- Controls may influence likelihood, impact, or both, but any rating change requires documented justification.
- Multiple controls addressing the same risk must be evaluated for overlapping dependencies to avoid double-counting their effectiveness.

## 7. Document status

**Status:** Draft — Initial control assessments preserved; reassessment evidence reviewed for all seven control objectives.

**Next activity:** Reassess the six findings, determine their remediation status, and evaluate whether the available evidence supports changes to residual risk ratings.