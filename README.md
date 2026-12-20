# AI Risk Assessment & Governance Engagement

A simulated GRC consulting engagement assessing the cybersecurity, privacy, operational, and AI governance risks of a third-party AI document-processing service.

**Project Type:** AI Risk Assessment / Governance, Risk & Compliance (GRC)  
**Assessment Organization:** Rio Grande Freight Solutions (Fictional)  
**AI System:** FreightDoc AI (Fictional)  
**AI Service Provider:** Northstar AI Solutions (Fictional)  
**Framework References:** NIST AI RMF 1.0 and NIST CSF 2.0  
**Project Status:** Assessment and reassessment documentation completed

---

## 1. Project Overview

This project simulates a GRC assessment of a proposed third-party AI service used by a fictional logistics company to process freight and customs-related documents.

FreightDoc AI is designed to extract information, summarize content, and classify document types from commercial invoices, bills of lading, and packing lists.

The assessment evaluates whether the proposed service has sufficient governance, security, privacy, human oversight, and operational safeguards to support its intended use.

The engagement follows a consulting-style assessment lifecycle:

1. Define the engagement and assessment scope.
2. Document the AI system, architecture, and business use case.
3. Review and evaluate supporting evidence.
4. Identify findings and assess associated risks.
5. Map risks to controls and recommend remediation.
6. Document management's response and deployment decision.
7. Review simulated remediation evidence.
8. Reassess findings, controls, and residual risks.

All organizations, personnel, systems, records, and evidence in this project are fictional.

---

## 2. Assessment Scenario

### Organization

Rio Grande Freight Solutions is a fictional mid-sized freight and logistics company operating in the Laredo, Texas region.

The organization is considering adopting FreightDoc AI to improve the processing of freight and customs-related documents.

### AI system

FreightDoc AI is a fictional third-party SaaS application operated by Northstar AI Solutions.

The proposed service:

- Extracts selected fields from shipping documents.
- Summarizes document contents.
- Classifies document types and selected shipment information.
- Returns AI-generated outputs for employee review.

### Human oversight and limitations

AI outputs are advisory and must be verified against original documents by employees before downstream business use.

The proposed workflow does not authorize the AI system to independently:

- Submit customs declarations.
- Make legally binding customs classifications.
- Approve payments.
- Release shipments.
- Modify authoritative business records.

The assessment treats these boundaries as proposed design requirements, not independently verified production controls.

---

## 3. Assessment Frameworks and Methodology

The assessment uses the following frameworks as reference points:

| Framework | Purpose |
|---|---|
| NIST AI RMF 1.0 | Organizes AI governance and risk assessment across Govern, Map, Measure, and Manage |
| NIST CSF 2.0 | Provides supporting cybersecurity risk and control references |

A project-defined 5×5 risk methodology evaluates likelihood and impact.

### Risk classification

| Score | Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Risk scores are calculated by multiplying likelihood by impact.

The methodology distinguishes inherent risk from residual risk and requires evidence-based justification before reducing risk ratings.

These thresholds are project-defined assessment criteria, not regulatory or industry-mandated thresholds.

---

## 4. Key Assessment Activities

### Scope and system understanding
- Developed an engagement charter and assessment scope.
- Documented system architecture, trust boundaries, and data flows.
- Identified stakeholders, responsibilities, assumptions, and limitations.

### Evidence evaluation
- Created an evidence plan and evidence register.
- Developed ten simulated initial evidence artifacts.
- Evaluated evidence relevance, completeness, specificity, and verification limitations.
- Established traceability between evidence, findings, risks, and controls.

### Risk and control assessment
- Developed a risk register.
- Created control mappings.
- Evaluated governance, access management, data handling, monitoring, incident response, provider assurance, and AI output validation.

### Findings and management response
- Documented six formal assessment findings.
- Developed remediation actions with owners, required evidence, and completion criteria.
- Documented management's response and initial deployment recommendation.

### Reassessment
- Developed eleven simulated remediation evidence artifacts.
- Evaluated remediation progress.
- Reassessed control implementation and evidence strength.
- Updated findings and residual risk ratings.
- Issued a separate reassessment decision addendum.

---

## 5. Assessment Results

The initial assessment identified six High residual risks.

| Risk ID | Risk Area | Initial Residual Risk | Reassessed Residual Risk |
|---|---|---:|---:|
| R-001 | Customer data handling and AI data use | 12 – High | 12 – High |
| R-002 | Privileged and support access | 12 – High | 12 – High |
| R-003 | Human oversight and AI output reliability | 16 – High | 16 – High |
| R-004 | AI security monitoring and incident response | 12 – High | 12 – High |
| R-005 | Provider assurance and subprocessor oversight | 12 – High | 12 – High |
| R-006 | AI validation and change management | 12 – High | 12 – High |

### Reassessment outcome

The reassessment identified meaningful remediation progress, including:

- Improved contractual data-handling requirements.
- Simulated technical restrictions on AI training and data use.
- Privileged access review and support-access testing.
- An updated employee AI acceptable-use policy.
- Human-review quality assurance testing.
- AI security monitoring tests and an incident-response exercise.
- An independent provider assurance summary.
- Improved subprocessor transparency.
- AI output validation and change-management testing.

However, the evidence did not establish sufficient production implementation, independent verification, or sustained operating effectiveness to justify reducing residual risk scores.

All six findings remain partially remediated and open.

---

## 6. Management Decision

The assessment recommends:

**Do not approve production deployment at this time.**

The reassessment maintains the same recommendation because all six residual risks remain High.

Management selected mitigation for all six findings and did not accept any High risks at this stage.

The fictional COO retains final deployment approval and risk-acceptance authority.

This demonstrates an important GRC principle: documenting remediation activity does not automatically establish that risk has been reduced.

---

## 7. Repository Structure

```text
ai-risk-assessment-governance/
│
├── README.md
│
├── 01-scope/
│   ├── engagement-charter.md
│   ├── assessment-scope.md
│   ├── rating-methodology.md
│   └── system-architecture.md
│
├── 02-evidence/
│   ├── evidence-plan.md
│   ├── evidence-register.md
│   ├── evidence-analysis.md
│   ├── synthetic-evidence-index.md
│   └── artifacts/
│       └── EV-001 through EV-010
│
├── 03-risk/
│   ├── system-profile.md
│   ├── risk-register.md
│   └── control-mapping.md
│
├── 04-findings/
│   └── findings-report.md
│
├── 05-decision/
│   ├── management-response.md
│   ├── decision-memo-outline.md
│   └── remediation-plan.md
│
├── 06-reassessment/
│   ├── reassessment-plan.md
│   ├── remediation-evidence-register.md
│   ├── reassessment-decision-addendum.md
│   └── evidence/
│       └── REV-001 through REV-011
│
├── 07-governance/
│   └── acceptable-use-policy-outline.md
│
└── references/
    └── framework-mappings.md
```

---

## 8. Skills Demonstrated

This project demonstrates practical experience with:

- GRC assessment planning and scoping.
- AI governance and risk management.
- NIST AI RMF and NIST CSF framework mapping.
- Third-party AI provider risk assessment.
- Evidence collection, evaluation, and traceability.
- Risk identification and 5×5 risk scoring.
- Control assessment and gap analysis.
- Findings development and severity determination.
- Remediation planning and tracking.
- Management reporting and risk-based decision support.
- Reassessment and residual risk evaluation.
- Technical and business risk communication.

---

## 9. Important Project Limitations

This is a fictional, educational portfolio engagement.

All evidence artifacts, provider statements, test results, assessment records, and remediation outcomes are simulated.

The project does not represent:

- An actual assessment of a real AI provider.
- Independently verified production security controls.
- A real SOC 2 audit or ISO/IEC 42001 certification.
- A legal or regulatory compliance opinion.
- Authorization to deploy or assess a real third-party system.

Simulated evidence is clearly identified throughout the repository. Assessment conclusions are limited to the fictional scenario and documented evidence.

---

## 10. Project Objective

The objective was to demonstrate how a GRC professional can assess a third-party AI system, evaluate supporting evidence, communicate risk to management, recommend remediation, and determine whether remediation provides sufficient support for a deployment decision.

The project emphasizes evidence-based risk decisions, transparent limitations, and the relationship between technical safeguards and business governance.

**Author:** FCortezSecurity  
**Repository:** [AI Risk Assessment & Governance Engagement](https://github.com/FCortezSecurity/ai-risk-assessment-governance)
