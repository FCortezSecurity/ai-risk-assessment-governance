# Evidence Register

**Document ID:** ER-001  
**Version:** 0.2 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI (fictional)  
**Assessment Provider:** Northstar AI Solutions (fictional)

> **SYNTHETIC — SIMULATED EVIDENCE**  
> This register tracks fictional evidence artifacts created for a portfolio-based AI risk assessment. It does not represent actual evidence received from a real organization or provider.

## 1. Purpose

This register serves as the central inventory of evidence identified and reviewed during the FreightDoc AI risk assessment.

It records evidence identifiers, descriptions, sources, status, relevance, and known limitations.

The register supports traceability between evidence, assessment findings, risks, controls, and remediation actions.

## 2. Evidence Inventory

| Evidence ID | Artifact | Source | Status | Assessment Relevance | Known Limitations |
|---|---|---|---|---|---|
| EV-001 | Provider Security Overview | Northstar Information Security Team | Reviewed | Security governance, access management, infrastructure safeguards, monitoring, third-party oversight | Provider-reported practices; no supporting configurations, operating records, or independent assurance supplied. |
| EV-002 | Data Processing and Retention Statement | Northstar Privacy and Data Protection Team | Reviewed | Customer information handling, retention, deletion, data residency, model data use | Backup deletion, geographic processing, and secondary data use remain unclear. |
| EV-003 | Access Control Configuration | Northstar Identity and Access Management Team | Reviewed | Authentication, MFA, role-based access, privileged access, support access | Configuration summary is not independently verified; privileged access review is outdated and support access details are incomplete. |
| EV-004 | Employee AI Acceptable-Use Policy | Rio Grande IT and Security Lead | Reviewed | Employee AI governance, acceptable use, information handling, human oversight | Draft policy; formal approval, training, acknowledgment, and enforcement evidence are outstanding. |
| EV-005 | Human Review and Verification Procedure | Rio Grande Freight Operations Manager | Reviewed | Human oversight, AI output verification, error escalation, downstream use restrictions | Draft procedure; no completed review records, quality testing, or effectiveness evidence supplied. |
| EV-006 | AI Processing Activity Log Extract | Northstar Security Operations Team | Reviewed | Processing traceability, authentication events, support access, suspicious document activity, monitoring | Simulated sample only; monitoring effectiveness, complete event capture, alerting, and investigation are unverified. |
| EV-007 | Incident Response Procedure | Northstar Security Operations Team | Reviewed | Security incident response, escalation, customer notification, recovery | Draft procedure; notification deadlines, exercises, incident records, and AI-specific response processes are missing. |
| EV-008 | Provider Assurance Summary | Northstar Compliance and Assurance Team | Reviewed | Independent security assurance, assessment coverage, control validation | Summary only; no underlying independent report, scope, exceptions, or certification evidence supplied. |
| EV-009 | Subprocessor Disclosure | Northstar Vendor Management Team | Reviewed | Fourth-party risk, external dependencies, data access, geographic processing | No legal provider names, processing locations, security assessments, or contractual flow-down evidence supplied. |
| EV-010 | AI Model Data-Use Statement | Northstar AI Governance Team | Reviewed | Model training, evaluation, service improvement, human access, data separation | Provider-reported restrictions; technical enforcement and contractual data-use restrictions are unverified. |

## 3. Evidence Status Definitions

| Status | Definition |
|---|---|
| Planned | Evidence is identified but has not been created or collected. |
| Received | An artifact is available for assessment. |
| Reviewed | The artifact has been evaluated and its relevance and limitations documented. |
| Incomplete | The artifact is available but does not provide sufficient information. |
| Not Provided | Requested evidence is unavailable in the simulated assessment. |
| Not Applicable | The evidence item does not apply to the assessed workflow, with justification. |

**Important:** An artifact can have a status of Reviewed while still containing significant gaps or limitations. Reviewed means it has been assessed, not that the associated controls are effective.

## 4. Evidence Quality Considerations

The assessment will consider the following evidence limitations:

- Provider statements are not equivalent to technical verification.
- Policies and procedures demonstrate intended control design, not necessarily implementation.
- Configuration summaries require supporting technical evidence where appropriate.
- Sample logs demonstrate recorded activity but do not establish effective monitoring.
- Independent assurance summaries cannot replace review of the underlying report.
- Missing evidence limits the conclusions that can be drawn.
- Evidence quality and control effectiveness will be evaluated separately.

## 5. Traceability Requirements

Evidence identifiers will follow the format `EV-###`.

The assessment will use the following traceability structure:

**Evidence → Finding → Risk → Control → Remediation Action**

| Identifier | Purpose |
|---|---|
| EV-### | Evidence artifact |
| F-### | Assessment finding |
| R-### | Risk register entry |
| C-### | Control or safeguard |
| RA-### | Remediation action |

One evidence artifact may support multiple findings. Findings may also rely on multiple evidence artifacts.

## 6. Synthetic Evidence Notice

All ten artifacts currently listed in this register are fictional materials created for this portfolio assessment.

Their Reviewed status means the artifacts have been reviewed as simulated assessment inputs. It does not mean that the described provider or organizational controls have been independently verified.

No real provider assurance, certification, implementation, or operating effectiveness claim is made.

## 7. Current Assessment Status

The initial planned evidence package contains ten artifacts.

The artifacts have been reviewed for relevance and documented limitations. Additional evidence requests may be developed if the risk assessment identifies material information gaps.

**Document Status:** Draft — Initial evidence inventory populated.