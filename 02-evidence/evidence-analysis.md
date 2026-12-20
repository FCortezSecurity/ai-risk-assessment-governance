# AI Assessment Evidence Analysis

**Document ID:** EA-001  
**Version:** 0.1 — Draft  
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

Reviewing an artifact does not establish that the control it describes is implemented or operating effectively.

## 2. Evidence evaluation

### EV-001 — Provider Security Overview

**Subject:** Northstar's general security practices.

**Evidence observations:**
- The provider describes security governance, access management, encryption, monitoring, incident response, third-party oversight, and vulnerability management.
- Supporting policies, configuration records, access reviews, and independent assurance evidence are not included.

**Assessment:** The artifact provides a high-level description of the provider's claimed security practices. It does not establish that the described safeguards are implemented or effective.

**Evidence limitation:** Provider statements are not independently corroborated.

**Follow-up needed:** Obtain supporting security documentation, control descriptions, and evidence of implementation and oversight.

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

**Follow-up needed:** Obtain completed review samples, quality-assurance results, escalation records, and employee training evidence.

### EV-006 — AI Processing Activity Logs

**Subject:** Processing activity, user actions, and monitoring.

**Evidence observations:**
- The simulated log sample records document submission, processing, employee correction, failed login, support-admin access, and employee review.
- A document containing instruction-like text was processed without an automated security alert.
- Complete log capture, retention, integrity, and monitoring effectiveness are not established.

**Assessment:** The sample demonstrates that some activity records may be available. It also raises questions about detection of potentially malicious document content and oversight of provider support access.

**Evidence limitation:** A limited sample does not establish complete logging coverage, effective alerting, or successful incident detection.

**Follow-up needed:** Obtain logging specifications, monitoring rules, alert records, support-session details, and evidence of log integrity and retention.

### EV-007 — Incident Response Procedure

**Subject:** Provider incident response.

**Evidence observations:**
- The provider describes identification, classification, containment, investigation, recovery, and lessons learned.
- Customer notification is described for material incidents.
- Notification deadlines, communication channels, severity criteria, exercise records, and AI-specific response procedures are missing.

**Assessment:** A general incident response process is described, but its operational readiness and suitability for AI-related incidents are not established.

**Evidence limitation:** The draft procedure lacks measurable notification commitments and supporting exercise or operational evidence.

**Follow-up needed:** Obtain customer notification commitments, incident severity criteria, response exercise results, and AI-specific incident handling procedures.

### EV-008 — Provider Assurance Summary

**Subject:** Independent provider security assurance.

**Evidence observations:**
- The provider states that external security professionals review selected controls.
- The summary does not provide the complete report, review scope, assessment period, exceptions, or reviewer qualifications.
- AI model security and AI data governance are not specifically addressed.

**Assessment:** The summary suggests that some external assurance activity may occur. It does not establish the scope, quality, or results of that work, nor does it demonstrate assurance over the AI-specific risks in this assessment.

**Evidence limitation:** The underlying assurance report and supporting details are unavailable.

**Follow-up needed:** Obtain the complete report or an appropriately detailed assurance package, including scope, period, exceptions, and relevant AI control coverage.

### EV-009 — Subprocessor Disclosure

**Subject:** Third-party dependencies.

**Evidence observations:**
- The provider identifies general categories of subprocessors, including cloud infrastructure, storage, security monitoring, and customer support.
- Legal names, processing regions, access details, contractual safeguards, and change-notification arrangements are not provided.

**Assessment:** The artifact establishes that external dependencies may be involved, but it does not provide enough information to evaluate their individual security and data-handling risks.

**Evidence limitation:** The subprocessor chain and associated contractual safeguards cannot be adequately assessed.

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

**Follow-up needed:** Obtain explicit data-use commitments, technical safeguards, human-access restrictions, and evidence of enforcement.

## 3. Cross-cutting observations

The evidence review identifies several recurring themes:

1. **Provider claims versus verified controls:** Several artifacts describe safeguards without supporting implementation or operating-effectiveness evidence.
2. **Data governance uncertainty:** Retention, deletion, residency, and secondary data use require greater clarity.
3. **Privileged access oversight:** Provider support access and privileged-access reviews need stronger evidence.
4. **Human oversight assurance:** A documented review procedure exists, but its effectiveness has not been demonstrated.
5. **Monitoring and detection:** The available log sample raises questions about detection of malicious document content and oversight of sensitive activity.
6. **Third-party transparency:** Subprocessor identities, locations, and contractual protections remain insufficiently documented.
7. **AI-specific assurance:** Available provider assurance material does not adequately address AI model security and data governance.

## 4. Evidence limitations and interpretation

The following principles apply to subsequent risk assessment:

- Missing evidence is not automatically proof that a control does not exist.
- A provider statement is not equivalent to independent verification.
- A draft policy is not proof of an approved or enforced policy.
- A configuration summary is not equivalent to validated technical configuration.
- A sample log is not proof of complete monitoring coverage.
- A documented human-review procedure is not proof of effective human oversight.
- Uncertainty must be reflected in assessment limitations and risk reasoning rather than concealed.

Where a control cannot be sufficiently established, its effectiveness must not be assumed.

## 5. Preliminary areas requiring risk assessment

The evidence review identifies the following areas for further risk analysis:

| Assessment area | Primary concern |
|---|---|
| Data protection | Unclear retention, deletion, residency, and secondary data use |
| Access control | Insufficient evidence of privileged and support-access oversight |
| Human oversight | Unverified effectiveness of employee review |
| AI security | Potential malicious instructions embedded in submitted documents |
| Monitoring | Unverified detection and investigation capabilities |
| Incident response | Unclear notification commitments and AI-specific readiness |
| Third-party risk | Incomplete subprocessor transparency |
| Provider assurance | Insufficient detail to establish independent control assurance |
| Internal governance | Draft policy approval, training, and enforcement not demonstrated |

These are preliminary assessment areas, not yet formally approved findings or scored risks.

## 6. Conclusion

The evidence package provides enough information to identify meaningful control concerns and develop a preliminary risk assessment.

However, several important safeguards remain supported only by provider statements, draft procedures, or limited simulated records.

The next assessment stage will translate these observations into formal findings, map findings to risk events, and evaluate inherent and residual risk using the approved rating methodology.

**Status:** Draft — Initial evidence analysis completed.