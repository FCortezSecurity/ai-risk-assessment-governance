# AI Risk Assessment & Governance Engagement

A simulated GRC consulting engagement assessing the security, privacy, governance, and operational risks of introducing a third-party AI document-processing service into a freight and logistics business workflow.

| Project Detail | Description |
|---|---|
| Organization | Rio Grande Freight Solutions (Fictional) |
| AI System | FreightDoc AI (Fictional) |
| AI Service Provider | Northstar AI Solutions (Fictional) |
| Assessment Type | AI Risk Assessment and Governance |
| Primary Framework | NIST AI Risk Management Framework 1.0 |
| Supporting Framework | NIST Cybersecurity Framework 2.0 |
| Risk Methodology | Project-defined 5×5 likelihood and impact model |
| Project Status | Assessment and reassessment documentation completed |

> **PORTFOLIO PROJECT — ALL ORGANIZATIONS, PEOPLE, SYSTEMS, EVENTS, AND EVIDENCE ARE FICTIONAL.**
>
> All assessment artifacts and test results are simulated. They do not represent verified controls, actual provider assurances, real audit results, or production system configurations.

---

## Executive Summary

This project simulates a GRC consulting engagement evaluating a proposed third-party AI document-processing service for a fictional freight and logistics company.

The assessment identified six High-severity findings involving data governance, privileged access, human oversight, security monitoring, provider assurance, and AI output validation.

The reassessment evaluated eleven simulated remediation evidence artifacts and seven mapped controls. One risk score was reduced based on demonstrated improvement in human-review performance. The other five risk scores remained unchanged.

**Final recommendation: Do not authorize pilot or production use of FreightDoc AI at this time.**

All six risks remain High, all six findings remain open and partially remediated, and no High residual risk has been accepted.

### Key assessment documents

- [Findings Report](04-findings/findings-report.md)
- [Risk Register](03-risk/risk-register.md)
- [Control Mapping](03-risk/control-mapping.md)
- [Initial Decision Memo](05-decision/decision-memo.md)
- [Management Response](05-decision/management-response.md)
- [Reassessment Decision Addendum](06-reassessment/reassessment-decision-addendum.md)

## 1. Project Overview

This project simulates a GRC consulting engagement assessing the risks of introducing an AI-enabled document-processing service into a freight and customs business workflow.

The objective is to demonstrate how a GRC professional can:

- Understand an AI-enabled business process and its risks.
- Define assessment scope and evaluation criteria.
- Collect and evaluate supporting evidence.
- Identify control weaknesses and document formal findings.
- Assess inherent and residual risk.
- Recommend remediation and communicate risk to management.
- Reassess controls and determine whether remediation justifies risk reduction.

The engagement maintains traceability throughout the assessment lifecycle:

**Evidence → Findings → Risks → Controls → Remediation Actions → Reassessment**

Rather than focusing on building an AI application, this project focuses on the governance and risk assessment activities surrounding its proposed use.

## 2. Business Scenario

### Organization

Rio Grande Freight Solutions is a fictional mid-sized cross-border freight and logistics company operating in the Laredo, Texas region.

The organization is considering adopting FreightDoc AI, a third-party SaaS application provided by Northstar AI Solutions.

### Proposed AI Use Case

FreightDoc AI assists employees with:

- Extracting information from commercial invoices.
- Summarizing bills of lading and packing lists.
- Classifying shipping and customs-related document types.
- Preparing information for employee review.

AI-generated outputs are advisory only. Employees must verify results against original documents before downstream business use.

The proposed workflow does not authorize the AI system to independently:

- Submit customs declarations.
- Make legally binding customs classifications.
- Approve payments.
- Release shipments.
- Modify authoritative business records.

### Architecture and Trust Boundaries

The scenario assumes Northstar operates and manages its own underlying AI model and SaaS processing environment.

The assessment considers three primary trust zones:

1. Rio Grande Freight Solutions' business environment.
2. The external FreightDoc AI SaaS application.
3. Northstar's provider-managed AI processing environment.

External hosting, storage, monitoring, and support subprocessors are also considered.

These are documented design assumptions, not independently verified production architecture.

## 3. Assessment Frameworks and Methodology

### NIST AI Risk Management Framework 1.0

The NIST AI RMF provides the primary structure for evaluating:

| Function | Assessment Focus |
|---|---|
| Govern | Roles, accountability, policies, and oversight |
| Map | Business context, intended use, stakeholders, and potential impacts |
| Measure | Evidence evaluation, control assessment, and risk analysis |
| Manage | Risk treatment, remediation, and ongoing monitoring |

### NIST Cybersecurity Framework 2.0

The NIST CSF provides supporting cybersecurity control references for areas including:

- Governance and accountability.
- Identity and access management.
- Data security.
- Monitoring and detection.
- Incident response.
- Third-party risk management.

Framework mappings are used as assessment references. This project does not claim compliance, certification, or independent conformity with either framework.

### Risk Rating Methodology

A project-defined 5×5 likelihood and impact methodology is used.

| Score | Risk Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Inherent risk represents exposure before considering relevant safeguards. Initial residual risk reflects the initial assessment of existing controls. Reassessed residual risk reflects the subsequent evaluation of remediation evidence.

**Baseline scoring explanation:** FreightDoc AI is a proposed system that has not entered production. At the initial assessment baseline, documented procedures, provider statements, and proposed safeguards existed, but sufficient evidence of effective implementation and operation in the intended production environment was unavailable. Consequently, no control-related risk reduction was credited, and initial residual scores equal inherent scores for all six risks. This does not mean that no safeguards or policies existed.

Risk reductions require supporting evidence and a defensible rationale. Missing evidence does not automatically establish that a control is absent.

The thresholds are project-defined assessment criteria, not regulatory or industry-mandated thresholds.

### Risk Acceptance and Decision Authority

The project uses the following risk acceptance criteria:

| Risk Rating | Decision Criteria |
|---|---|
| Critical | Unacceptable. Deployment must not proceed. |
| High | Requires an assigned owner, documented treatment plan and deadline, and explicit COO acceptance of each High risk before deployment can be considered. |
| Moderate | May be accepted with monitoring within delegated management authority. |
| Low | May proceed with normal monitoring. |

The fictional COO retains final deployment approval and risk-acceptance authority. The IT/Security Lead coordinates assessment and remediation but cannot independently accept organizational risk.

## 4. Assessment Activities

The engagement includes the following work products:

| Activity | Deliverable |
|---|---|
| Engagement definition | Engagement charter and assessment scope |
| System understanding | Architecture and system profile |
| Evidence planning | Evidence plan, register, and synthetic artifacts |
| Evidence evaluation | Evidence analysis and traceability |
| Risk assessment | Risk register and rating rationale |
| Control evaluation | Control mapping and effectiveness assessments |
| Findings development | Findings report with business impact and recommendations |
| Management communication | Initial decision memo and management response |
| Remediation planning | Six remediation actions with evidence requirements |
| Reassessment | Eleven simulated remediation evidence artifacts and reassessment records |
| Final recommendation | Separate reassessment decision addendum |

## 5. Key Assessment Results

The initial assessment identified six findings involving material AI governance, security, and operational weaknesses.

### Findings

| Finding ID | Assessment Area | Initial Severity | Current Status |
|---|---|---|---|
| F-001 | Customer data lifecycle and AI data use | High | Open — Partially Remediated |
| F-002 | Privileged and provider support access | High | Open — Partially Remediated |
| F-003 | Human oversight and acceptable use | High | Open — Partially Remediated |
| F-004 | Security monitoring and incident response | High | Open — Partially Remediated |
| F-005 | Provider assurance and subprocessor oversight | High | Open — Partially Remediated |
| F-006 | AI validation and change management | High | Open — Partially Remediated |

Seven controls were mapped to the findings and associated risks. All seven were assessed as Partially Demonstrated during reassessment. None was considered fully demonstrated.

### Risk Assessment Results

The table distinguishes inherent risk, initial residual risk, and reassessed residual risk.

| Risk ID | Risk Area | Inherent | Initial Residual | Reassessed Residual |
|---|---|---:|---:|---:|
| R-001 | Customer data handling and AI data use | 12 — High | 12 — High | 12 — High |
| R-002 | Privileged and provider support access | 12 — High | 12 — High | 12 — High |
| R-003 | AI-generated output errors | 16 — High | 16 — High | 12 — High |
| R-004 | AI-related security events | 12 — High | 12 — High | 12 — High |
| R-005 | Third-party and subprocessor risk | 12 — High | 12 — High | 12 — High |
| R-006 | AI validation and change management | 12 — High | 12 — High | 12 — High |

R-003 received a limited score reduction from 16 to 12. Its likelihood decreased from 4 (Likely) to 3 (Possible), while impact remained 4 (Major).

The reduction was supported by the simulated human-review exercise, which demonstrated that all planted discrepancies were identified before downstream use.

The risk remains High. Remaining limitations in AI output validation, employee training, sample size, and sustained effectiveness did not justify a lower score.

### Risk Heat Maps

The following matrices show the initial and reassessed risk positions.

The heat maps use the project-defined risk bands:

- 🟩 Low: 1–4
- 🟨 Moderate: 5–9
- 🟧 High: 10–16
- 🟥 Critical: 17–25

**Initial residual risk**

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 — Almost Certain | | | | | |
| 4 — Likely | | | | 🟧 R-003 (16) | |
| 3 — Possible | | | | 🟧 R-001, R-002, R-004, R-005, R-006 (12) | |
| 2 — Unlikely | | | | | |
| 1 — Rare | | | | | |

**Reassessed residual risk**

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 — Almost Certain | | | | | |
| 4 — Likely | | | | | |
| 3 — Possible | | | | 🟧 R-001, R-002, R-003, R-004, R-005, R-006 (12) | |
| 2 — Unlikely | | | | | |
| 1 — Rare | | | | | |

R-003 moved from likelihood 4 × impact 4 (16 — High) to likelihood 3 × impact 4 (12 — High).

The other five risks remained at likelihood 3 × impact 4 (12 — High).

The reassessment changed one risk score but did not change its overall risk category or the deployment recommendation.

## 6. Remediation and Reassessment

Six remediation actions were developed to address the original findings.

The simulated remediation package includes eleven evidence artifacts covering:

- Data processing, retention, and AI data-use restrictions.
- Privileged access and provider support controls.
- Employee acceptable use and human-review quality assurance.
- AI security monitoring and incident response.
- Independent provider assurance and subprocessor oversight.
- AI output validation and change management.

### Notable Reassessment Results

**Human oversight**

A simulated quality assurance exercise tested 20 documents containing planted discrepancies.

- Primary review detected 19 of 20 discrepancies.
- The remaining discrepancy was detected during secondary review.
- All 20 discrepancies were identified before downstream use.
- Four of five employees had completed training and acknowledgment.

This supported a limited reduction in R-003 likelihood. The exercise was small, synthetic, and not evidence of sustained production effectiveness.

**AI output validation**

A 40-document test achieved:

- 97% critical field extraction accuracy.
- 97.5% document classification accuracy.
- 95% summary factual accuracy.
- 87.5% ambiguity detection, below the project's 100% acceptance criterion.
- Two unsupported statements, failing the project's zero-tolerance criterion.

These results did not support a reduction in R-006.

**Security monitoring**

Seven simulated monitoring tests produced their expected alert outcomes. Production monitoring effectiveness remains unverified.

**Provider assurance**

A simulated independent security assessment summary identified four exceptions. This demonstrates why receiving assurance documentation does not automatically establish effective controls.

### Final Reassessment Outcome

- Six findings remain open and partially remediated.
- Seven controls were reassessed as Partially Demonstrated.
- Five of six residual risk scores remained unchanged.
- R-003 decreased from 16 to 12, but remained High.
- All six residual risk ratings remain High.
- No High residual risk was accepted.
- Pilot and production use remain unauthorized.

The reassessment distinguishes documented remediation progress from verified production effectiveness.

For the detailed evidence and scoring rationale, see the [Reassessment Decision Addendum](06-reassessment/reassessment-decision-addendum.md).

## 7. Management Recommendation and Remediation Priorities

**Recommendation: Do not authorize pilot or production use of FreightDoc AI at this time.**

The available evidence demonstrates improvements in governance, documentation, testing, and control design. However, material gaps remain in production verification, independent assurance, recurring control effectiveness, and AI output reliability.

### Recommended remediation priority

The following sequence is a proposed management prioritization, not a change to finding severity or risk scores. Workstreams may proceed in parallel where resources permit.

| Priority | Findings | Remediation Focus | Reason for Priority |
|---|---|---|---|
| 1 — Data and provider governance | F-001, F-005 | Verify data-use restrictions, retention and deletion controls, provider assurance exceptions, and subprocessor oversight. | Sensitive customer information and third-party dependencies create material confidentiality and service-continuity exposure. |
| 2 — Access and security response | F-002, F-004 | Obtain production access evidence, validate privileged support controls, verify monitoring, and complete incident-response improvements. | Privileged access and delayed detection could enable or prolong a material security event. |
| 3 — AI reliability and human oversight | F-003, F-006 | Complete employee training, strengthen human-review QA, resolve AI validation failures, and establish independent testing and change revalidation. | Unreliable AI outputs can affect downstream freight processing, while human oversight and validation remain incompletely demonstrated. |

Before reconsidering deployment, management should require:

1. Stronger evidence of production data-use restrictions and deletion controls.
2. Independent verification of privileged and provider support access.
3. Completion of employee training and recurring human-review quality assurance.
4. Production monitoring validation and completion of incident-response improvements.
5. Resolution of provider assurance exceptions and stronger subprocessor oversight.
6. Successful AI validation against documented acceptance criteria, with independent testing and sustained monitoring.

Any proposed acceptance of a High residual risk requires explicit COO approval for that individual risk. No such acceptance has been documented in this simulated engagement.

## 8. Repository Structure

The repository is organized into seven assessment phases and a references directory.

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
│       ├── EV-001 through EV-010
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
│   ├── decision-memo.md
│   ├── management-response.md
│   └── remediation-plan.md
│
├── 06-reassessment/
│   ├── reassessment-plan.md
│   ├── remediation-evidence-register.md
│   ├── reassessment-decision-addendum.md
│   └── evidence/
│       ├── REV-001 through REV-011
│
├── 07-governance/
│   └── acceptable-use-policy.md
│
└── references/
    └── framework-mappings.md
```

The decision memo is a completed initial decision document.

The `acceptable-use-policy.md` file is a complete proposed governance policy, not an approved or implemented organizational policy. REV-004 represents the separate simulated updated policy evidence used in reassessment.

## 9. Professional Skills Demonstrated

This project demonstrates practical GRC capabilities, including:

- AI governance and risk assessment.
- Risk identification, analysis, and prioritization.
- Evidence evaluation, documentation, and traceability.
- Control mapping and effectiveness assessment.
- Third-party AI provider risk management.
- Data governance and retention assessment.
- Human oversight and AI output validation.
- Findings development and remediation tracking.
- Residual risk reassessment.
- Management reporting and deployment recommendations.

## 10. Limitations and Transparency

This is an educational portfolio simulation.

All organizations, personnel, systems, providers, configurations, assessment activities, test results, and evidence artifacts are fictional.

The project does not constitute:

- A real security assessment or audit opinion.
- A penetration test or technical security certification.
- Legal, regulatory, or compliance advice.
- An independent assessment of a real AI provider.
- Proof of production control implementation or effectiveness.
- A claim of NIST or ISO certification.

All simulated evidence is explicitly identified as such. Assessment conclusions are limited to the fictional scenario and the evidence constructed for this exercise.

## 11. Project Objective

The objective is to demonstrate that effective AI governance requires more than evaluating model behavior or implementing technical safeguards.

It also requires understanding business context, evaluating evidence, assigning accountability, managing third-party dependencies, measuring operational effectiveness, and communicating risk to decision-makers.

**The central lesson of this engagement: remediation activity is not the same as demonstrated risk reduction.**

---

**Author:** FCortezSecurity  
**Repository:** [AI Risk Assessment & Governance Engagement](https://github.com/FCortezSecurity/ai-risk-assessment-governance)