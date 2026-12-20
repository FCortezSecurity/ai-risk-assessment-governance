# Evidence Register

**Document ID:** ER-001  
**Version:** 0.3 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI (fictional)  
**Assessment Provider:** Northstar AI Solutions (fictional)

> **SYNTHETIC — SIMULATED EVIDENCE**  
> This register tracks fictional evidence artifacts created for a portfolio-based AI risk assessment. It does not represent actual evidence received from a real organization or provider.

## 1. Purpose

This register serves as the central inventory of evidence identified and reviewed during the initial FreightDoc AI risk assessment.

It records evidence identifiers, descriptions, sources, review status, relevance, associated findings, and known limitations.

The register supports traceability between evidence, assessment findings, risks, controls, and remediation actions.

## 2. Evidence Inventory

| Evidence ID | Artifact | Source | Status | Related Finding(s) | Assessment Relevance | Known Limitations |
|---|---|---|---|---|---|---|
| EV-001 | Provider Security Overview | Northstar Information Security Team | Reviewed | F-006 | Security governance, access management, infrastructure safeguards, monitoring, third-party oversight, general change management | Provider-reported practices; no supporting configurations, operating records, AI-specific validation results, or independent assurance supplied. |
| EV-002 | Data Processing and Retention Statement | Northstar Privacy and Data Protection Team | Reviewed | F-001 | Customer information handling, retention, deletion, data residency, model data use | Backup deletion, geographic processing, and secondary data use remain unclear. |
| EV-003 | Access Control Configuration | Northstar Identity and Access Management Team | Reviewed | F-002 | Authentication, MFA, role-based access, privileged access, support access | Configuration summary is not independently verified; privileged access review is outdated and support access details are incomplete. |
| EV-004 | Employee AI Acceptable-Use Policy | Rio Grande IT and Security Lead | Reviewed | F-003 | Employee AI governance, acceptable use, information handling, human oversight | Draft policy; formal approval, training, acknowledgment, and enforcement evidence are outstanding. |
| EV-005 | Human Review and Verification Procedure | Rio Grande Freight Operations Manager | Reviewed | F-003 | Human oversight, AI output verification, error escalation, downstream use restrictions | Draft procedure; no completed review records, quality testing, or effectiveness evidence supplied. |
| EV-006 | AI Processing Activity Log Extract | Northstar Security Operations Team | Reviewed | F-002, F-004 | Processing traceability, authentication events, support access, suspicious document activity, monitoring | Simulated sample only; monitoring effectiveness, complete event capture, alerting, and investigation are unverified. |
| EV-007 | Incident Response Procedure | Northstar Security Operations Team | Reviewed | F-004 | Security incident response, escalation, customer notification, recovery | Draft procedure; notification deadlines, exercises, incident records, and AI-specific response processes are missing. |
| EV-008 | Provider Assurance Summary | Northstar Compliance and Assurance Team | Reviewed | F-005, F-006 | Independent security assurance, assessment coverage, control validation, AI-specific assurance | Summary only; no underlying independent report, scope, exceptions, or certification evidence supplied. |
| EV-009 | Subprocessor Disclosure | Northstar Vendor Management Team | Reviewed | F-005 | Subprocessor risk, external dependencies, data access, geographic processing | No legal provider names, processing locations, security assessments, or contractual flow-down evidence supplied. |
| EV-010 | AI Model Data-Use Statement | Northstar AI Governance Team | Reviewed | F-001 | Model training, evaluation, service improvement, human access, data separation | Provider-reported restrictions; technical enforcement and contractual data-use restrictions are unverified. |

## 3. Evidence Status Definitions

| Status | Definition |
|---|---|
| Planned | Evidence is identified but has not been created or collected. |
| Received | An artifact is available for assessment. |
| Reviewed | The artifact has been evaluated and its relevance and limitations documented. |
| Incomplete | The artifact is available but does not provide sufficient information for its intended assessment purpose. |
| Not Provided | Requested evidence is unavailable in the simulated assessment. |
| Not Applicable | The evidence item does not apply to the assessed workflow, with justification. |

**Important:** An artifact can have a status of Reviewed while still containing significant gaps or limitations. Reviewed means it has been assessed, not that the associated controls are effective or independently verified.

The Reviewed status in this register refers to the assessment team's review of the synthetic artifact, not verification of the fictional source organization's claims.

## 4. Evidence Quality Considerations

The assessment considers the following evidence limitations:

- Provider statements are not equivalent to technical verification.
- Policies and procedures demonstrate intended control design, not necessarily implementation.
- Configuration summaries require supporting technical evidence where appropriate.
- Sample logs demonstrate recorded activity but do not establish complete event capture or effective monitoring.
- Independent assurance summaries cannot replace review of the underlying report.
- Missing evidence limits the conclusions that can be drawn.
- Evidence quality and control effectiveness are evaluated separately.
- A provider's general security or change-management statements do not establish AI-specific validation.
- Synthetic evidence supports a simulated assessment exercise and must not be represented as actual provider documentation.

## 5. Traceability Requirements

Evidence identifiers follow the format `EV-###`.

The assessment uses the following traceability structure:

**Evidence → Finding → Risk → Control → Remediation Action**

| Identifier | Purpose |
|---|---|
| EV-### | Evidence artifact |
| F-### | Assessment finding |
| R-### | Risk register entry |
| C-### | Control or safeguard |
| RA-### | Remediation action |

One evidence artifact may support multiple findings. Findings may also rely on multiple evidence artifacts.

The Related Finding(s) column identifies direct evidence-to-finding relationships. Risk, control, and remediation relationships are maintained in the findings report, risk register, and control mapping.

## 6. Initial Evidence Baseline and Future Evidence

The ten artifacts listed in this register form the initial assessment evidence baseline.

They must be preserved as the basis for the initial findings and risk ratings.

Any simulated evidence developed to demonstrate remediation or reassessment must receive separate identifiers and be documented in a separate reassessment evidence inventory or clearly distinguished supplemental section.

New evidence must not overwrite or retroactively alter the original assessment baseline.

Reassessment should evaluate whether new evidence demonstrates that remediation actions have been implemented and whether the related risks and controls warrant revised conclusions.

## 7. Synthetic Evidence Notice

All ten artifacts currently listed in this register are fictional materials created for this portfolio assessment.

Their Reviewed status means the artifacts have been reviewed as simulated assessment inputs. It does not mean that the described provider or organizational controls have been independently verified.

No real provider assurance, certification, implementation, or operating-effectiveness claim is made.

## 8. Current Assessment Status

The initial planned evidence package contains ten artifacts.

All ten artifacts have been reviewed for relevance and documented limitations. Their contents support six formal findings documented in `04-findings/findings-report.md`.

Additional evidence requests may be developed during remediation and reassessment. Any such evidence will be separately identified and preserved without changing the initial assessment baseline.

**Document Status:** Draft — Initial evidence inventory populated and mapped to formal findings.