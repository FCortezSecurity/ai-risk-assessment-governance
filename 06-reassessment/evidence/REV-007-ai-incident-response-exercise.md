# Updated AI Incident Response Procedure and Tabletop Exercise

**Evidence ID:** REV-007  
**Version:** 1.0 — Simulated Approved Procedure and Exercise Record  
**Related Remediation:** RA-004 — Security Monitoring and AI Incident Response  
**Related Finding:** F-004 — Insufficient Security Monitoring and AI Incident Response  
**Related Risk:** R-004 — AI Service Security Incident Detection and Response Failure  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI  
**Provider:** Northstar AI Solutions (fictional)  
**Effective Date:** December 1, 2026  
**Exercise Date:** December 3, 2026

> **SYNTHETIC — SIMULATED REMEDIATION EVIDENCE**  
> All procedures, personnel, incident scenarios, decisions, and exercise results are fictional. This artifact represents a simulated incident response exercise, not a real security incident or executed response.

## 1. Purpose

This document establishes the incident response requirements for security and operational incidents involving FreightDoc AI.

It supplements EV-007, the provider's original incident response procedure, by defining customer-provider responsibilities, notification requirements, escalation criteria, and AI-specific response considerations.

It also records a simulated tabletop exercise evaluating whether the organization can coordinate an appropriate response.

## 2. Scope

This procedure applies to incidents involving:

- Unauthorized access to customer documents.
- Exposure or misuse of customer information.
- Compromised privileged or support accounts.
- Unauthorized changes to AI data-use restrictions.
- AI-generated outputs that could materially affect freight or customs operations.
- Suspicious document content or suspected prompt injection.
- AI service disruption or processing failures.
- Loss of confidentiality, integrity, or availability involving FreightDoc AI.

## 3. Incident response roles

| Role | Responsibility |
|---|---|
| COO | Executive escalation and business decisions, including suspension of the workflow where necessary. |
| IT/Security Lead | Coordinates organizational security response, evaluates impact, maintains incident records, and coordinates with the provider. |
| Business Process Owner | Identifies operational impact, coordinates employee communications, and verifies workflow recovery. |
| Northstar Security Operations | Investigates provider-side security events, supports containment, and provides technical updates. |
| Northstar Security Leadership | Oversees provider incident escalation and customer notification. |

The IT/Security Lead coordinates the organizational response but does not independently approve deployment or accept High residual risks.

## 4. Incident severity classification

| Severity | Description | Example |
|---|---|---|
| Critical | Confirmed or highly credible compromise with major customer-data exposure, significant service disruption, or material business impact. | Confirmed unauthorized access to sensitive customer documents at scale. |
| High | Significant security or operational incident requiring urgent containment and management involvement. | Compromised privileged account or confirmed unauthorized document disclosure. |
| Medium | Limited incident with contained impact and no evidence of widespread compromise. | Repeated suspicious authentication attempts without confirmed unauthorized access. |
| Low | Minor event with limited impact and no indication of material compromise. | Isolated processing error handled through normal operational support. |

Severity must be reassessed as new information becomes available.

## 5. Incident response lifecycle

### 5.1 Identification

Potential incidents may be identified through:

- Provider security alerts.
- Employee reports.
- System processing anomalies.
- Access review exceptions.
- Customer complaints.
- Security investigations.
- Monitoring and log analysis.

### 5.2 Reporting and escalation

Employees must report suspected incidents promptly to the IT/Security Lead.

Provider security incidents affecting customer information or service security must be communicated through the designated security contact channel.

High and Critical incidents require immediate escalation to organizational management.

### 5.3 Containment

Depending on the incident, containment may include:

- Suspending affected user accounts.
- Revoking privileged or support access.
- Disabling affected document-processing functionality.
- Suspending FreightDoc AI use.
- Preventing affected AI outputs from entering downstream workflows.
- Restricting access to potentially exposed information.

The COO or designated incident authority may suspend the workflow when continued operation presents unacceptable risk.

### 5.4 Investigation

The IT/Security Lead and provider security team must coordinate to determine:

- What happened.
- Which systems and information were affected.
- Whether unauthorized access occurred.
- Whether AI outputs were manipulated or unreliable.
- Whether any downstream business process was affected.
- Whether additional containment is necessary.

Available logs, support records, and evidence must be preserved.

### 5.5 Recovery

The workflow may resume only after:

- The immediate threat is contained.
- Required security controls are restored.
- Affected AI outputs are reviewed where necessary.
- The Business Process Owner confirms operational readiness.
- Management approves resumption when the incident warrants executive oversight.

### 5.6 Lessons learned

Following a material incident, the response team must document:

- Root cause, where established.
- Impact and affected information.
- Effectiveness of detection and containment.
- Communication and escalation issues.
- Corrective actions and assigned owners.
- Required changes to risk assessments and controls.

## 6. Provider notification requirements

Under REV-001, Northstar must notify Rio Grande Freight Solutions within 24 hours after confirming a security incident that materially affects customer information or the confidentiality, integrity, or availability of FreightDoc AI.

The notification must include available information about:

- Incident nature and known scope.
- Potentially affected data and services.
- Relevant dates and duration.
- Containment and investigation activities.
- Recommended customer actions.

The provider must provide updates as the investigation progresses.

Rio Grande Freight Solutions must maintain a designated security contact and an escalation path for receiving notifications.

## 7. Evidence preservation and documentation

Incident records must include:

- Unique incident identifier.
- Detection and notification timestamps.
- Initial severity and subsequent changes.
- Affected systems and information.
- Actions taken and responsible personnel.
- Provider communications.
- Investigation findings.
- Recovery authorization.
- Lessons learned and corrective actions.

Evidence must be retained according to applicable organizational and contractual requirements.

## 8. Simulated tabletop exercise

**Exercise reference:** IR-TTX-2026-12-03

**Scenario:** Northstar Security Operations identifies suspicious access to FreightDoc AI customer document storage. The provider reports a potentially compromised support account and uncertainty about whether customer documents were accessed.

The exercise tested communication, escalation, containment, and business continuity decisions.

### Exercise injects and responses

| Inject | Scenario development | Expected response | Simulated outcome |
|---|---|---|---|
| 1 | Provider reports suspicious support account activity. | IT/Security Lead opens incident record and contacts provider. | Completed |
| 2 | Provider confirms unauthorized support account use but cannot yet establish data access. | Escalate severity and request scope, logs, and containment details. | Completed |
| 3 | Provider cannot immediately confirm whether customer documents were accessed. | Suspend affected access and evaluate temporary FreightDoc AI suspension. | Completed |
| 4 | Business Process Owner identifies pending document processing tasks. | Prevent unverified AI outputs from entering downstream workflows. | Completed |
| 5 | Provider reports account revocation and ongoing investigation. | Preserve evidence, maintain monitoring, and assess recovery conditions. | Completed |
| 6 | Initial investigation identifies no confirmed customer document disclosure, but log coverage is incomplete. | Keep incident under review and document unresolved uncertainty. | Completed |

### Exercise outcome

The participants:

- Established an incident owner.
- Escalated the incident to management.
- Requested provider investigation evidence.
- Supported suspension of affected access.
- Prevented unverified AI outputs from being used.
- Preserved the uncertainty surrounding possible document access.

No simulated participant treated the absence of confirmed data disclosure as proof that no exposure occurred.

## 9. Exercise findings and improvement actions

| Observation | Improvement action | Owner |
|---|---|---|
| Initial provider notification did not include a complete affected-document list. | Require follow-up scope reporting and documented status updates. | IT/Security Lead |
| Log coverage was incomplete, limiting confidence about possible document access. | Track log completeness as a provider assurance requirement. | IT/Security Lead |
| Business operations required clarification about which pending outputs could be used. | Add a clear hold-and-review procedure for affected AI outputs. | Business Process Owner |
| Provider escalation contacts were not included in the initial customer contact directory. | Maintain and periodically validate provider escalation contacts. | IT/Security Lead |

These actions are recorded as exercise improvements. They do not establish that every improvement has already been completed.

## 10. Simulated approval and exercise participation

| Role | Responsibility | Simulated participation |
|---|---|---|
| COO | Executive escalation | Participated |
| IT/Security Lead | Incident coordination | Participated |
| Business Process Owner | Operational response | Participated |
| Northstar Security Operations | Provider investigation | Participated |

**Procedure approval date:** December 1, 2026  
**Tabletop exercise date:** December 3, 2026

## 11. Evidence assessment

| Assessment criterion | Result | Rationale |
|---|---|---|
| Documented incident response procedure | Demonstrated | Roles, lifecycle, severity, and response requirements defined. |
| AI-specific incident scenarios | Demonstrated | Document exposure, suspicious instructions, compromised accounts, and output integrity addressed. |
| Customer-provider escalation | Demonstrated | Notification requirement and communication responsibilities documented. |
| Tabletop exercise | Demonstrated | Simulated exercise completed with documented responses. |
| Exercise improvement tracking | Partially Demonstrated | Improvement actions identified, but completion evidence not supplied. |
| Actual incident response effectiveness | Not Demonstrated | No real operational incident history is available in this simulation. |
| Recurring exercise effectiveness | Not Demonstrated | Only one tabletop exercise is available. |

## 12. Related remediation and risk assessment

**Remediation action:** RA-004 — Security Monitoring and AI Incident Response

**Related finding:** F-004

**Related risk:** R-004

**Related controls:**
- C-003 — Privileged and Provider Support Access Management
- C-005 — Security Monitoring and AI Incident Response

REV-007 complements REV-006 by addressing organizational response and provider coordination after a security event is identified.

Together, the artifacts provide evidence of documented monitoring, incident escalation, containment responsibilities, and an initial tabletop exercise.

## 13. Evidence limitations

The assessment did not receive:

- Evidence from an actual security incident.
- Independent verification of provider notification performance.
- Completed records for all tabletop improvement actions.
- Evidence of recurring exercises.
- Complete provider incident investigation and log preservation records.

A tabletop exercise demonstrates preparedness within a simulated scenario; it does not prove successful response to a real incident.

**Assessment conclusion:** REV-007 demonstrates improved incident response governance and initial exercise participation. The procedure and coordination process are established in the simulation, but recurring exercise results and sustained operating effectiveness remain outstanding.