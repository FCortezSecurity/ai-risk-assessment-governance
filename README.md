# AI Risk Assessment & Governance Engagement

**A simulated GRC consulting engagement evaluating the security, governance, and operational risks of an AI-enabled business process.**

| Project detail | Description |
|---|---|
| Organization | Rio Grande Freight Solutions (fictional) |
| AI system | FreightDoc AI (fictional) |
| AI service provider | Northstar AI Solutions (fictional) |
| Assessment type | AI risk assessment and governance |
| Primary framework | NIST AI Risk Management Framework 1.0 |
| Supporting framework | NIST Cybersecurity Framework 2.0 |
| Methodology | Project-defined 5×5 likelihood and impact model |
| Project status | Assessment and reassessment documentation completed |

> **PORTFOLIO PROJECT — ALL ORGANIZATIONS, PEOPLE, SYSTEMS, EVENTS, AND EVIDENCE ARE FICTIONAL.**
>
> All assessment artifacts are simulations. They do not represent verified controls, real provider assurances, actual audit results, or production system configurations.

## 1. Project overview

This project simulates a small consulting engagement assessing the risks of introducing an AI-enabled document-processing service into a freight and customs business workflow.

The objective is to demonstrate how a GRC professional can evaluate an AI-enabled business process, review supporting evidence, identify control weaknesses, assess business risk, recommend remediation, and communicate a deployment decision to management.

Rather than focusing on building an AI application, this project focuses on the governance and risk assessment activities surrounding its proposed use.

The engagement follows an evidence-based approach and maintains traceability between:

**Evidence → Findings → Risks → Controls → Remediation Actions → Reassessment**

## 2. Business scenario

Rio Grande Freight Solutions is a fictional mid-sized cross-border freight and logistics company operating in the Laredo, Texas region.

The organization is considering FreightDoc AI, a third-party SaaS platform provided by Northstar AI Solutions.

The proposed system assists employees with:

- Extracting information from commercial invoices.
- Summarizing bills of lading and packing lists.
- Classifying shipping and customs-related document types.
- Preparing information for employee review.

AI-generated outputs are advisory only. Employees must verify results against original documents before downstream business use.

The proposed workflow does not authorize autonomous customs declarations, legal customs classifications, payments, shipment releases, or changes to authoritative business systems.

### Architecture and trust boundaries

The scenario assumes that Northstar operates and manages its own underlying AI model and SaaS processing environment.

The assessment considers three primary trust zones:

1. Rio Grande Freight Solutions' business environment.
2. The external FreightDoc AI SaaS application.
3. Northstar's provider-managed AI processing environment.

External hosting, storage, monitoring, and support subprocessors are also considered.

These are documented design assumptions, not verified production architecture.

## 3. Assessment methodology

The engagement uses the following framework references:

### NIST AI Risk Management Framework 1.0

The AI RMF provides the primary structure for evaluating:

- **Govern:** Roles, accountability, policies, and oversight.
- **Map:** Business context, intended use, stakeholders, and potential impacts.
- **Measure:** Evidence evaluation, control assessment, and risk analysis.
- **Manage:** Risk treatment, remediation, and ongoing monitoring.

### NIST Cybersecurity Framework 2.0

The CSF provides supporting cybersecurity control references for areas such as:

- Governance and accountability.
- Identity and access management.
- Data security.
- Monitoring and detection.
- Incident response.
- Third-party risk management.

Framework mappings are used as assessment references. This project does not claim compliance, certification, or independent conformity with either framework.

### Risk rating model

A project-defined 5×5 likelihood and impact methodology is used.

| Score | Risk rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Inherent and residual risk are documented separately.

Risk reductions require supporting evidence and a defensible rationale. Missing evidence does not automatically establish that a control is absent.

## 4. Assessment activities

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

## 5. Key assessment results

The initial assessment identified six findings involving material AI governance, security, and operational weaknesses.

### Findings

| Finding | Assessment area | Initial severity |
|---|---|---|
| F-001 | Customer data lifecycle and AI data use | High |
| F-002 | Privileged and provider support access | High |
| F-003 | Human oversight and acceptable use | High |
| F-004 | Security monitoring and incident response | High |
| F-005 | Provider assurance and subprocessor oversight | High |
| F-006 | AI validation and change management | High |

Seven controls were mapped to the findings and associated risks.

### Risk assessment results

| Risk ID | Risk area | Initial residual risk | Reassessed residual risk |
|---|---|---:|---:|
| R-001 | Customer data handling and AI data use | 12 — High | 12 — High |
| R-002 | Privileged and provider support access | 12 — High | 12 — High |
| R-003 | AI-generated output errors | 16 — High | 16 — High |
| R-004 | AI-related security events | 12 — High | 12 — High |
| R-005 | Third-party and subprocessor risk | 12 — High | 12 — High |
| R-006 | AI validation and change management | 12 — High | 12 — High |

## 6. Remediation and reassessment

Six remediation actions were developed to address the original findings.

The simulated remediation package includes 11 evidence artifacts covering:

- Data processing, retention, and AI data-use restrictions.
- Privileged access and provider support controls.
- Employee acceptable use and human-review quality assurance.
- AI security monitoring and incident response.
- Independent provider assurance and subprocessor oversight.
- AI output validation and change management.

### Notable reassessment results

**Human oversight:** A simulated QA exercise detected 19 of 20 planted discrepancies during primary review. The remaining discrepancy was detected during secondary review before downstream use.

**AI output validation:** A 40-document test achieved 97% critical field extraction accuracy and 97.5% document classification accuracy. However, ambiguity detection achieved only 87.5%, below the project's 100% acceptance criterion. Two unsupported statements also failed the zero-tolerance criterion.

**Security monitoring:** Seven simulated monitoring tests produced their expected alert outcomes. Production monitoring effectiveness remains unverified.

**Provider assurance:** A simulated independent assessment summary identified four exceptions, demonstrating why receipt of assurance documentation does not automatically establish effective controls.

### Final reassessment outcome

- Six findings remain open and partially remediated.
- Seven controls were reassessed.
- All six residual risk ratings remain High.
- No residual risk reduction was justified by the available simulated evidence.
- No High residual risk was accepted.

The reassessment distinguishes documented remediation progress from verified production effectiveness.

## 7. Management recommendation

**Recommendation: Do not approve production deployment at this time.**

The available evidence demonstrates improvements in governance, documentation, testing, and control design. However, material gaps remain in production verification, independent assurance, recurring control effectiveness, and AI output reliability.

Before reconsidering deployment, management should require:

1. Stronger evidence of production data-use restrictions and deletion controls.
2. Independent verification of privileged and provider support access.
3. Completion of employee training and recurring human-review QA.
4. Production monitoring validation and completion of incident-response improvements.
5. Resolution of provider assurance exceptions and stronger subprocessor oversight.
6. Successful AI validation against documented acceptance criteria, with independent testing and sustained monitoring.

The fictional COO retains final deployment approval authority under the project's decision framework.

## 8. Repository structure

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
│
├── 07-governance/
│   └── acceptable-use-policy-outline.md
│
└── references/
    └── framework-mappings.md
```

## 9. Professional skills demonstrated

This project is intended to demonstrate practical GRC capabilities, including:

- AI governance and risk assessment.
- Risk identification, analysis, and prioritization.
- Evidence collection and evaluation.
- Control mapping and effectiveness assessment.
- Third-party AI provider risk management.
- Data governance and retention assessment.
- Human oversight and AI output validation.
- Findings development and remediation tracking.
- Residual risk reassessment.
- Management reporting and deployment recommendations.

## 10. Limitations and transparency

This is an educational portfolio simulation.

All organizations, personnel, systems, providers, configurations, assessment activities, and evidence artifacts are fictional.

The project does not constitute:

- A real security assessment or audit opinion.
- A penetration test or technical security certification.
- Legal, regulatory, or compliance advice.
- An independent assessment of a real AI provider.
- Proof of production control implementation or effectiveness.
- A claim of NIST or ISO certification.

All simulated evidence is explicitly identified as such. Assessment conclusions are limited to the fictional scenario and the evidence constructed for this exercise.

## 11. Project objective

The objective is to demonstrate that effective AI governance requires more than evaluating model behavior or implementing technical safeguards.

It also requires understanding business context, evaluating evidence, assigning accountability, managing third-party dependencies, measuring operational effectiveness, and communicating risk to decision-makers.

**The central lesson of this engagement: remediation activity is not the same as demonstrated risk reduction.**