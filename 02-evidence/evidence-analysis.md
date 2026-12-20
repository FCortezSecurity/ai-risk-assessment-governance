# AI Assessment Evidence Analysis

**Document ID:** EA-001  
**Version:** 0.2 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI  
**Assessment:** AI Risk Assessment & Governance Engagement

> **SYNTHETIC — SIMULATED ASSESSMENT DOCUMENT**  
> This analysis evaluates fictional evidence artifacts created for this portfolio project. It does not represent verification of a real organization's controls.

## 1. Purpose

This document evaluates the evidence collected for the FreightDoc AI assessment.

The objective is to determine:

- What each artifact indicates about the system or its safeguards.
- Whether the evidence supports a conclusion about control design or implementation.
- What limitations prevent stronger conclusions.
- Which control gaps require further investigation or risk assessment.
- How the evidence supports formal findings and associated risks.

Reviewing an artifact does not establish that the control it describes is implemented or operating effectively.

## 2. Evidence evaluation

### EV-001 — Provider Security Overview

**Subject:** Northstar's general security practices.

**Evidence observations:**
- The provider describes security governance, access management, encryption, monitoring, incident response, third-party oversight, and vulnerability management.
- Supporting policies, configuration records, access reviews, and independent assurance evidence are not included.

**Assessment:** The artifact provides a high-level description of the provider's claimed security practices. It does not establish that the described safeguards are implemented or effective.

**Evidence limitation:** Provider statements are not independently corroborated. General change-management statements do not establish AI-specific validation or controlled evaluation of model behavior.

**Related finding:** F-006 — Insufficient Evidence of AI System Validation and Change Management.

**Follow-up needed:** Obtain supporting security documentation, control descriptions, AI-specific validation results, and evidence of implementation and oversight.

### EV-002 — Data Processing and Retention

**Subject:** Customer document handling, retention, and deletion.

**Evidence observations:**
- Customer documents and outputs may be retained for up to 30 days.
- Service logs may be retained for 90 days.
- Backup and security-log retention details are unclear.
- Data residency is unspecified.
- Deletion requests are submitted through support, but completion timelines and deletion evidence are not provided.
- Evaluation, service-improvement, and potential human-review uses remain ambiguous.

**Assessment:** The artifact identifies potentially material data-governance and privacy risks. The full lifecycle of customer information cannot be established from the available statement.

**Evidence limitation:** Retention, deletion, location, and secondary-use practices lack sufficient specificity and supporting evidence.

**Related finding:** F-001 — Insufficient Assurance Over Customer Data Handling and AI Model Data Use.

**Follow-up needed:** Obtain documented data-flow and retention details, deletion commitments, processing locations, and restrictions on secondary data use.

### EV-003 — Access Control Configuration

**Subject:** Customer authentication and provider access.

**Evidence observations:**
- Individual customer accounts and MFA are described.
- Role-based access control, password requirements, account lockout, and session timeout are documented in a configuration summary.
- Privileged-access review is approximately eight months old.
- Provider support access approval, duration, notification, session logging, and revocation procedures remain unclear.

**Assessment:** The artifact describes several access-control safeguards, but the configuration summary does not independently demonstrate their implementation. Privileged and support access require additional scrutiny.

**Evidence limitation:** No configuration exports, access-review records, or support-session evidence are provided.

**Related finding:** F-002 — Insufficient Oversight of Privileged and Provider Support Access.

**Follow-up needed:** Obtain current access-review records, privileged-access procedures, configuration evidence, and support-access audit records.

### EV-004 — Employee AI Acceptable-Use Policy

**Subject:** Internal employee governance.

**Evidence observations:**
- The draft limits use to the approved freight-document workflow.
- Employees are instructed not to submit unrelated confidential information or credentials.
- Employees must verify AI outputs.
- Autonomous payments, customs declarations, legal classifications, and shipment releases are prohibited.
- COO approval, employee acknowledgements, training records, and enforcement evidence are missing.

**Assessment:** The draft establishes intended use restrictions and employee responsibilities. Its approval, communication, and enforcement have not been demonstrated.

**Evidence limitation:** The document is a draft policy rather than evidence of an approved and operating governance program.

**Related finding:** F-003 — Human Oversight Effectiveness Not Demonstrated.

**Follow-up needed:** Obtain approval records, employee acknowledgements, training evidence, and policy enforcement procedures.

### EV-005 — Human Review Procedure

**Subject:** Employee verification of AI-generated outputs.

**Evidence observations:**
- Employees are expected to compare extracted fields, summaries, and classifications against original documents.
- Employees may correct or reject inaccurate outputs.
- Discrepancies are expected to be escalated.
- The procedure calls for recording review information.
- No completed review records, quality-assurance sampling, accuracy thresholds, or effectiveness testing are provided.

**Assessment:** A human-review process is described, but its actual effectiveness cannot be established. The existence of a review procedure does not demonstrate that employees consistently identify material errors.

**Evidence limitation:** No operational records or testing results establish review quality or consistency.

**Related finding:** F-003 — Human Oversight Effectiveness Not Demonstrated.

**Follow-up needed:** Obtain completed review samples, quality-assurance results, escalation records, and employee training evidence.

### EV-006 — AI Processing Activity Logs

**Subject:** Processing activity, user actions, and monitoring.

**Evidence observations:**
- The simulated log sample records document submission, processing, employee correction, failed login, support-admin access, and employee review.
- A document containing instruction-like text was processed without an automated security alert.
- Complete log capture, retention, integrity, and monitoring effectiveness are not established.

**Assessment:** The sample demonstrates that some activity records may be available. It also raises questions about detection of potentially malicious document content and oversight of provider support access.

**Evidence limitation:** A limited sample does not establish complete logging coverage, effective alerting, or successful incident detection. The instruction-like text does not establish a successful prompt injection or system compromise.

**Related findings:**
- F-002 — Insufficient Oversight of Privileged and Provider Support Access.
- F-004 — Insufficient Monitoring and Detection of AI-Related Security Events.

**Follow-up needed:** Obtain logging specifications, monitoring rules, alert records, support-session details, and evidence of log integrity and retention.

### EV-007 — Incident Response Procedure

**Subject:** Provider incident response.

**Evidence observations:**
- The provider describes identification, classification, containment, investigation, recovery, and lessons learned.
- Customer notification is described for material incidents.
- Notification deadlines, communication channels, severity criteria, exercise records, and AI-specific response procedures are missing.

**Assessment:** A general incident response process is described, but its operational readiness and suitability for AI-related incidents are not established.

**Evidence limitation:** The draft procedure lacks measurable notification commitments and supporting exercise or operational evidence.

**Related finding:** F-004 — Insufficient Monitoring and Detection of AI-Related Security Events.

**Follow-up needed:** Obtain customer notification commitments, incident severity criteria, response exercise results, and AI-specific incident handling procedures.

### EV-008 — Provider Assurance Summary

**Subject:** Independent provider security assurance.

**Evidence observations:**
- The provider states that external security professionals review selected controls.
- The summary does not provide the complete report, review scope, assessment period, exceptions, or reviewer qualifications.
- AI model security and AI data governance are not specifically addressed.

**Assessment:** The summary suggests that some external assurance activity may occur. It does not establish the scope, quality, or results of that work, nor does it demonstrate assurance over the AI-specific risks in this assessment.

**Evidence limitation:** The underlying assurance report and supporting details are unavailable.

**Related findings:**
- F-005 — Insufficient Third-Party Transparency and Independent Assurance.
- F-006 — Insufficient Evidence of AI System Validation and Change Management.

**Follow-up needed:** Obtain the complete report or an appropriately detailed assurance package, including scope, period, exceptions, reviewer qualifications, and relevant AI control coverage.

### EV-009 — Subprocessor Disclosure

**Subject:** Third-party dependencies.

**Evidence observations:**
- The provider identifies general categories of subprocessors, including cloud infrastructure, storage, security monitoring, and customer support.
- Legal names, processing regions, access details, contractual safeguards, and change-notification arrangements are not provided.

**Assessment:** The artifact establishes that external dependencies may be involved, but it does not provide enough information to evaluate their individual security and data-handling risks.

**Evidence limitation:** The subprocessor chain and associated contractual safeguards cannot be adequately assessed.

**Related finding:** F-005 — Insufficient Third-Party Transparency and Independent Assurance.

**Follow-up needed:** Obtain a current subprocessor list, processing locations, service responsibilities, and relevant contractual and assurance information.

### EV-010 — AI Model Data-Use Statement

**Subject:** Customer data use by the provider-managed AI model.

**Evidence observations:**
- Northstar states that it operates its own underlying model.
- Customer documents are reportedly not intentionally used to train a general-purpose model.
- Evaluation, service improvement, and human-access practices remain unclear.
- Technical enforcement and contractual restrictions are not demonstrated.

**Assessment:** The statement provides an important description of intended model-data use, but it does not sufficiently establish how customer information is protected from unauthorized or unintended secondary use.

**Evidence limitation:** The statement is not supported by technical enforcement evidence or detailed contractual restrictions.

**Related finding:** F-001 — Insufficient Assurance Over Customer Data Handling and AI Model Data Use.

**Follow-up needed:** Obtain explicit data-use commitments, technical safeguards, human-access restrictions, and evidence of enforcement.

## 3. Cross-cutting observations

The evidence review identifies several recurring themes:

1. **Provider claims versus verified controls:** Several artifacts describe safeguards without supporting implementation or operating-effectiveness evidence.
2. **Data governance uncertainty:** Retention, deletion, residency, and secondary data use require greater clarity.
3. **Privileged access oversight:** Provider support access and privileged-access reviews need stronger evidence.
4. **Human oversight assurance:** A documented review procedure exists, but its effectiveness has not been demonstrated.
5. **Monitoring and detection:** The available log sample raises questions about detection of malicious document content and oversight of sensitive activity.
6. **Third-party transparency:** Subprocessor identities, locations, and contractual protections remain insufficiently documented.
7. **AI-specific assurance:** Available provider assurance material does not adequately address AI model security, validation, and data governance.

These observations form the evidentiary basis for the six formal findings documented in `04-findings/findings-report.md`.

## 4. Evidence limitations and interpretation

The following principles apply to the assessment:

- Missing evidence is not automatically proof that a control does not exist.
- A provider statement is not equivalent to independent verification.
- A draft policy is not proof of an approved or enforced policy.
- A configuration summary is not equivalent to validated technical configuration.
- A sample log is not proof of complete monitoring coverage.
- A documented human-review procedure is not proof of effective human oversight.
- General provider change-management statements do not establish AI-specific validation.
- Uncertainty must be reflected in assessment limitations and risk reasoning rather than concealed.

Where a control cannot be sufficiently established, its effectiveness must not be assumed.

The assessment distinguishes between:

- **Documented condition:** What the available artifact actually states or demonstrates.
- **Evidence limitation:** What cannot be established from the available material.
- **Assessment conclusion:** The control or governance concern supported by the evidence.
- **Risk implication:** The credible business consequence evaluated in the risk register.

## 5. Formal finding and evidence traceability

The following table records the direct evidence-to-finding relationships established during the initial assessment.

| Finding ID | Finding | Supporting Evidence |
|---|---|---|
| F-001 | Insufficient Assurance Over Customer Data Handling and AI Model Data Use | EV-002, EV-010 |
| F-002 | Insufficient Oversight of Privileged and Provider Support Access | EV-003, EV-006 |
| F-003 | Human Oversight Effectiveness Not Demonstrated | EV-004, EV-005 |
| F-004 | Insufficient Monitoring and Detection of AI-Related Security Events | EV-006, EV-007 |
| F-005 | Insufficient Third-Party Transparency and Independent Assurance | EV-008, EV-009 |
| F-006 | Insufficient Evidence of AI System Validation and Change Management | EV-001, EV-008 |

These relationships are maintained in the findings report and evidence register. Related risks, controls, and remediation actions are documented in the risk register and control mapping.

## 6. Conclusion

The initial evidence package provides enough information to identify meaningful control and governance concerns and support a structured risk assessment.

The evidence review resulted in six formal findings. Each finding is linked to supporting evidence, associated risks, relevant controls, and proposed remediation actions.

The initial risk assessment identified six High residual risks. Available evidence did not justify a reduction from inherent to residual risk ratings.

The findings and risk ratings are based on synthetic evidence and the project-defined assessment methodology. They do not represent verified deficiencies in a real provider or organization.

The next stage is to evaluate the proposed remediation actions through a separate simulated evidence package and reassess whether the new evidence supports changes to control status and residual risk.

**Status:** Draft — Initial evidence analysis completed and mapped to formal findings.